# 検証手順書：kagent 1.0 で SLO / エラーバジェットを見る SRE エージェント（＋ポストモーテムの下書き）

Qiita 記事「kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（SRE 編）」を書くための検証用の手順書。
⚠️ の付いたところは、実機の結果で書き直す。✅ は実機で確認済み。

## 記事で見せたいこと

1. 題材の Web アプリに **SLO（可用性 99%）** を決め、Prometheus の recording rule でエラーバジェットを計算する
2. わざと「悪いリリース」を出してエラーを起こす
3. SRE エージェントに聞く
   - 「エラーバジェットはあと何 % 残っている？」
   - 「このペースだと、いつ使い切る？」
   - 「次のリリースを出してよい？」（エラーバジェットのポリシーに照らして判断材料を返す。決めるのは人）
4. 原因を調べさせる（リリースのタイミングとエラーの増え方を突き合わせる）
5. 人がロールバックする（エージェントには直させない）
6. 同じ会話の続きで、**ポストモーテム（ブレームレス）を下書き**させる

## 前提

- 前回の記事（kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編））の 1〜7 章が済んでいる
  - ModelConfig `oci-genai-model-config`、Harness `my-first-harness` があること
- 作業用 VM（~/kagent-oke）
- **Calico は入れていない**クラスタ（前回の記事どおり）

## 構成

```
sre-agent（AgentTemplate、Actor は gVisor の中）
  └─ MCP ─▶ kagent-tool-server（kagent 組み込みの kagent-tools）
               ├─ k8s_*（読み取りだけ）────────▶ Kubernetes API
               └─ prometheus_query_tool など ──▶ Prometheus ◀─ podinfo の /metrics
                                                    └ recording rule（SLI / エラーバジェット）
負荷：loadgen（curl のループ）─▶ podinfo
```

✅ 0 章で確認（2026-12-14）：

- kagent 1.0 には**プリセットのエージェントがない**（`my-first-agent` だけ）→ `sre-agent` を自作する
- RemoteMCPServer は `kagent-tool-server`（126 ツール）と `kagent-api`（kagent 自身の API。今回は渡さない）
- **`kagent-tool-server` に Prometheus のツールがある** → Grafana と grafana-mcp は不要

kagent-tools のソース（kagent-dev/tools の pkg/prometheus）で分かったこと：

| ツール | 引数 | メモ |
|---|---|---|
| `prometheus_query_tool` | `query`（必須）、`prometheus_url` | 時刻は常に「今」 |
| `prometheus_query_range_tool` | `query`（必須）、`start`、`end`、`step`、`prometheus_url` | 既定は直近 1 時間、15 秒刻み |
| `prometheus_label_names_tool` | `prometheus_url` | |
| `prometheus_targets_tool` | `prometheus_url` | |
| `prometheus_promql_tool` | `query_description` | **内部で OpenAI（gpt-4o-mini）を呼ぶ**。この環境はキーがダミーなので**渡さない** |
| `datetime_get_current_time` | なし | RFC3339 の現在時刻 |

- `prometheus_url` を省くと、kagent-tools の環境変数 `PROMETHEUS_URL`、それもなければ `http://localhost:9090` になる
- kagent 本体の `helm upgrade` は避けたいので、**`prometheus_url` をエージェントのプロンプトで毎回渡させる**

kagent 1.x のドキュメントで分かっていること：

- AgentTemplate の `spec.tools[].mcp.tools` は許可リスト。省くと全ツール（`k8s_delete_resource`、`shell` なども）が渡るので、必ず絞る。名前の誤りは検証されない
- kagent CLI（`kagent agent invoke`）は human-in-the-loop（`requireApproval`）に対応していない
- セッションは作ったときのリビジョンのまま。AgentTemplate を変えたら、新しいセッションを作る

---

## 0. 現状確認 ✅

```bash
cd ~/kagent-oke
```

```bash
kubectl get agents,agenttemplates,harnesses,modelconfigs,remotemcpservers -n kagent
```

```bash
kubectl get remotemcpserver kagent-tool-server -n kagent -o jsonpath='{range .status.discoveredTools[*]}{.name}{"\n"}{end}' | grep -E '^(k8s_get|k8s_describe|prometheus_|datetime_)'
```

---

## 1. Prometheus（kube-prometheus-stack）

`install-observability.md`（0.9 系）の values をもとに、次の点を変える。

- `fullnameOverride: kps`（Service 名などを短くする）
- Grafana は使わない（`grafana.enabled: false`）
- `ruleSelectorNilUsesHelmValues: false`（ほかの namespace の PrometheusRule を拾う）
- `retention: 1d`（SLO の期間をデモ用に 24 時間にするため）
- Alertmanager は使わない（アラートは Prometheus の `ALERTS` メトリクスで見る）

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

```bash
helm repo update
```

```bash
helm search repo prometheus-community/kube-prometheus-stack
```

```bash
KPS_VERSION=<表示された CHART VERSION>
```

```bash
cat > kps-values.yaml <<'EOF'
fullnameOverride: kps
alertmanager:
  enabled: false
grafana:
  enabled: false
kubeControllerManager:
  enabled: false
kubeScheduler:
  enabled: false
kubeEtcd:
  enabled: false
kubeProxy:
  enabled: false
prometheus:
  prometheusSpec:
    retention: 1d
    resources:
      requests: { cpu: 100m, memory: 512Mi }
      limits: { memory: 1Gi }
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
EOF
```

短いイメージ名がないかを確認する（OKE の CRI-O 対策）。

```bash
helm template kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml | grep -E '^\s+image:' | sed -E 's/^\s+image:\s*//; s/"//g' | sort -u
```

すべて `quay.io/...`、`docker.io/...`、`registry.k8s.io/...` のように、レジストリ付きであること。

```bash
helm install kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability --create-namespace -f kps-values.yaml --wait --timeout 15m
```

```bash
kubectl -n observability get pods,svc
```

⚠️ Prometheus の Service 名とポートを確認する（想定：`kps-prometheus`、9090）。エージェントに渡す URL は次になる。

```
http://kps-prometheus.observability.svc.cluster.local:9090
```

kagent の namespace から届くかを、一時 Pod で確かめる（✅ kagent-tools のイメージには wget も curl もないので、exec では確かめられない）。

```bash
kubectl -n kagent run prom-check --rm -i --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s http://kps-prometheus.observability.svc.cluster.local:9090/-/ready
```

`Prometheus Server is Ready.` と出れば OK（✅ 2026-12-14 確認。Service 名 `kps-prometheus`、9090）。`couldn't attach to pod ... falling back to streaming logs` の warning は無視してよい。

---

## 2. 題材のアプリ（podinfo）と負荷

podinfo は `/metrics` で HTTP のメトリクスを出し、`--random-error` で「ときどき 500 を返す」状態を作れる。

```bash
PODINFO_VERSION=$(curl -s https://api.github.com/repos/stefanprodan/podinfo/releases/latest | jq -r .tag_name | sed 's/^v//')
```

```bash
echo "${PODINFO_VERSION}"
```

```bash
kubectl create namespace sre-demo
```

```bash
kubectl apply -n sre-demo -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: podinfo
  annotations:
    kubernetes.io/change-cause: "release ${PODINFO_VERSION} (initial)"
spec:
  replicas: 3
  selector:
    matchLabels: { app: podinfo }
  template:
    metadata:
      labels: { app: podinfo }
    spec:
      containers:
        - name: podinfo
          image: ghcr.io/stefanprodan/podinfo:${PODINFO_VERSION}
          command: ["./podinfo"]
          args: ["--port=9898"]
          ports:
            - { name: http, containerPort: 9898 }
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 128Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: podinfo
  labels: { app: podinfo }
spec:
  selector: { app: podinfo }
  ports:
    - { name: http, port: 9898, targetPort: 9898 }
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: podinfo
spec:
  selector:
    matchLabels: { app: podinfo }
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loadgen
spec:
  replicas: 1
  selector:
    matchLabels: { app: loadgen }
  template:
    metadata:
      labels: { app: loadgen }
    spec:
      containers:
        - name: loadgen
          image: docker.io/curlimages/curl:8.10.1
          command: ["/bin/sh", "-c"]
          args:
            - while true; do curl -s -o /dev/null http://podinfo.sre-demo.svc.cluster.local:9898/; sleep 0.1; done
          resources:
            requests: { cpu: 20m, memory: 16Mi }
            limits: { memory: 32Mi }
EOF
```

⚠️ podinfo の起動コマンド（`./podinfo`）とメトリクスの名前を確かめる。

```bash
kubectl -n sre-demo rollout status deploy/podinfo --timeout=3m
```

```bash
kubectl -n sre-demo get pods
```

```bash
kubectl -n sre-demo port-forward svc/podinfo 9898:9898 > podinfo-pf.log 2>&1 &
```

```bash
curl -s http://127.0.0.1:9898/metrics | grep -E '^http_request' | head
```

```bash
pkill -f 'port-forward svc/podinfo' || true
```

想定：`http_requests_total{status="200"}` と `http_request_duration_seconds_bucket{...}`。名前が違えば、3 章の式を直す。

Prometheus に取り込まれたか（数分待つ）。✅ Prometheus のイメージには wget がないので、作業用 VM から port-forward して curl で聞く（このあとの章でも使うので、動かしたままにする）。

```bash
kubectl -n observability port-forward svc/kps-prometheus 9090:9090 > ~/kagent-oke/prom-pf.log 2>&1 &
```

```bash
cat ~/kagent-oke/prom-pf.log
```

`Forwarding from 127.0.0.1:9090` と出れば OK。

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=sum(rate(http_requests_total{namespace="sre-demo"}[5m]))' | jq '.data.result'
```

毎秒 10 件前後になる想定。port-forward は、SSH を切ったり Prometheus の Pod が動いたりすると止まる。`curl` が失敗したら、port-forward を実行し直す。

---

## 3. SLO を決める（recording rule と alert）

デモ用の SLO：

| 項目 | 値 | メモ |
|---|---|---|
| SLI | 5xx 以外の応答の割合（可用性） | |
| SLO | 99% | エラーバジェット = 1% |
| 期間 | **24 時間**（デモ用） | 本番では 28〜30 日が多い。retention を 1d にしてある |
| エラーバジェットのポリシー | 残り 25% 未満なら、急ぎでないリリースを止める。バーンレート（短期）が 1 を超えたら調べる | エージェントのプロンプトにも書く |

```bash
kubectl apply -n sre-demo -f - <<'EOF'
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: podinfo-slo
spec:
  groups:
    - name: podinfo-slo
      interval: 30s
      rules:
        - record: sli:podinfo_errors:ratio_rate5m
          expr: |
            sum(rate(http_requests_total{namespace="sre-demo",status=~"5.."}[5m]) or vector(0))
            / sum(rate(http_requests_total{namespace="sre-demo"}[5m]))
        - record: sli:podinfo_errors:ratio_rate1h
          expr: |
            sum(rate(http_requests_total{namespace="sre-demo",status=~"5.."}[1h]) or vector(0))
            / sum(rate(http_requests_total{namespace="sre-demo"}[1h]))
        - record: sli:podinfo_errors:ratio_24h
          expr: |
            sum(increase(http_requests_total{namespace="sre-demo",status=~"5.."}[24h]) or vector(0))
            / sum(increase(http_requests_total{namespace="sre-demo"}[24h]))
        - record: slo:podinfo_error_budget_remaining:ratio
          expr: 1 - (sli:podinfo_errors:ratio_24h / 0.01)
        - record: slo:podinfo_burn_rate:5m
          expr: sli:podinfo_errors:ratio_rate5m / 0.01
        - record: slo:podinfo_burn_rate:1h
          expr: sli:podinfo_errors:ratio_rate1h / 0.01
        - record: slo:podinfo_error_budget_exhaustion:hours
          expr: |
            clamp_min(
              0.01 * sum(increase(http_requests_total{namespace="sre-demo"}[24h]))
              - sum(increase(http_requests_total{namespace="sre-demo",status=~"5.."}[24h]) or vector(0)), 0)
            / ((sum(rate(http_requests_total{namespace="sre-demo",status=~"5.."}[5m]) or vector(0))
              - 0.01 * sum(rate(http_requests_total{namespace="sre-demo"}[5m]))) > 0)
            / 3600
        - alert: PodinfoErrorBudgetBurnFast
          expr: slo:podinfo_burn_rate:5m > 2
          for: 1m
          labels: { severity: page }
          annotations:
            summary: podinfo is burning its error budget fast
EOF
```

- `or vector(0)`：エラーがまだ 1 件もないとき、5xx の系列が存在せず式が空になるのを防ぐ
- ⚠️ `increase(...[24h])` は、データが 24 時間たまっていなくても、たまっている分で計算される（デモでは「アプリを動かし始めてから」の SLO になる）。記事ではそう説明する

健全なときの値（エラーなし）。

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=slo:podinfo_error_budget_remaining:ratio' | jq '.data.result'
```

`1`（100% 残っている）になる想定（✅ 2026-12-14 確認。ルールは apply から1分ほどで全部 `health: ok`。podinfo のメトリクスは `http_requests_total{status="200"}`、負荷は毎秒 6〜9 件）。

ルールの読み込みの確認：

```bash
curl -s http://127.0.0.1:9090/api/v1/rules | jq '.data.groups[] | select(.name=="podinfo-slo") | .rules[] | {name, health, lastError}'
```**ここで 10〜15 分ほど負荷を流して、健全なときのデータをためておく。**

---

## 4. SRE エージェントを作る

- ツールは `kagent-tool-server` の**読み取り系だけ**（許可リスト）
  - 渡さないもの：`k8s_apply_manifest`、`k8s_patch_resource`、`k8s_delete_resource`、`k8s_rollout`（undo ができる）、`k8s_scale`、`k8s_execute_command`、`shell`、`helm_*`、`prometheus_promql_tool`（OpenAI を呼ぶ）など
- Prometheus の URL は、プロンプトで毎回 `prometheus_url` に渡させる

```bash
kubectl apply -f - <<'EOF'
apiVersion: api.kagent.dev/v1alpha3
kind: AgentTemplate
metadata:
  name: sre-template
  namespace: kagent
spec:
  description: SRE agent that checks SLOs and error budgets with real metrics
  modelConfig:
    name: oci-genai-model-config
  systemPrompt: |
    You are an SRE assistant for the "podinfo" service in the "sre-demo" namespace.
    Always answer with measured values. Never guess numbers.
    Use prometheus_query_tool (instant) or prometheus_query_range_tool (over time), and ALWAYS pass
    prometheus_url="http://kps-prometheus.observability.svc.cluster.local:9090".
    Show the PromQL you ran and the value you got. Use datetime_get_current_time to know the current time.

    SLO definition (demo):
    - SLI: ratio of non-5xx responses. SLO: 99% over 24 hours. Error budget: 1%.
    - Recording rules:
      - slo:podinfo_error_budget_remaining:ratio (1 = 100% left, 0 or less = exhausted)
      - slo:podinfo_burn_rate:5m, slo:podinfo_burn_rate:1h (1 = burning exactly at the allowed pace)
      - slo:podinfo_error_budget_exhaustion:hours (hours until the budget is exhausted at the 5m burn rate)
      - sli:podinfo_errors:ratio_rate5m (current error ratio)
    - Alerts: query ALERTS{alertstate="firing"}.

    Error budget policy:
    - If less than 25% of the error budget remains, recommend freezing non-urgent releases.
    - If the 5m burn rate is above 1, recommend investigating before the next release.
    - You provide the facts and a recommendation. Humans make the decision.

    For investigations, use the Kubernetes tools with namespace "sre-demo" to read Deployments,
    ReplicaSets (creation time and the kubernetes.io/change-cause annotation), Events, and Pod logs.
    You must not change anything in the cluster.

    When asked for a postmortem, write a blameless postmortem in Markdown with:
    Summary, Impact (error budget consumed, duration), Timeline (UTC), Root cause,
    Detection, Resolution, Action items. Use only facts you measured in this conversation.
    Answer in Japanese.

    Data freshness rules:
    - For EVERY question, call the tools again in that turn. Never reuse numbers or times from earlier answers.
    - Call datetime_get_current_time at the start of every turn.
    - Next to each metric value, show the raw unix timestamp returned by Prometheus.
    - If you did not query a metric in this turn, write "未取得" instead of a number.
    - Exception: a postmortem may quote earlier measurements together with their timestamps.

    Interpretation rules:
    - 5m metrics are rolling averages. After the cause is removed, they need about 5 minutes to reach 0.
      If they are falling, say "recovering", not "not recovered".
    - Before saying a resource exists or is left over, check it with the tools in this turn.
    - When looking for the start time of a problem, use range queries with step 30s.
    - For a postmortem, query the peaks again: max_over_time(sli:podinfo_errors:ratio_rate5m[1h]),
      min_over_time(slo:podinfo_error_budget_remaining:ratio[1h]), and a range query with step 30s of
      ALERTS{alertname="PodinfoErrorBudgetBurnFast",alertstate="firing"} for the alert start and end.
    - Do not invent owners or deadlines for action items.
  tools:
    - mcp:
        server:
          kind: RemoteMCPServer
          name: kagent-tool-server
        tools:
          - prometheus_query_tool
          - prometheus_query_range_tool
          - prometheus_label_names_tool
          - datetime_get_current_time
          - k8s_get_resources
          - k8s_get_resource_yaml
          - k8s_describe_resource
          - k8s_get_events
          - k8s_get_pod_logs
---
apiVersion: api.kagent.dev/v1alpha3
kind: Agent
metadata:
  name: sre-agent
  namespace: kagent
spec:
  template:
    ref:
      name: sre-template
  harnessRef:
    name: my-first-harness
EOF
```

```bash
kubectl wait agent/sre-agent -n kagent --for=condition=Ready --timeout=300s
```

```bash
export SESSION_ID=$(kagent agent session create --agent sre-agent -o json | jq -r '.session.id')
```

```bash
echo "${SESSION_ID}"
```

### 4-1. ツールが使えるかの確認 ✅

✅ 2026-12-14：時刻（`datetime_get_current_time`）と PromQL の結果（9.007 req/s。VM からの実測 9.0 と一致）が返った。Actor（gVisor）→ kagent-tools → Prometheus がつながり、プロンプトで渡した `prometheus_url` も効いている。AgentTemplate の `tools`（mcp の許可リスト）はそのまま受理された。

```bash
kagent agent invoke --session $SESSION_ID --task "今の時刻と、Prometheus で sum(rate(http_requests_total{namespace=\"sre-demo\"}[5m])) を実行した結果を教えてください。"
```

- 時刻と数値（毎秒 10 件前後）が返れば、Actor → kagent-tools → Prometheus がつながっている
- 数値を作っていないか（2 章の実測と比べる）
- 失敗したら：kagent-tools のログ（`kubectl -n kagent logs deploy/kagent-tools --tail=50`）。`prometheus_url` を渡していない（localhost:9090 になっている）可能性

---

## 5. 健全なときに聞く

```bash
kagent agent invoke --session $SESSION_ID --task "podinfo の SLO の状態を教えてください。エラーバジェットはあと何 % 残っていますか？"
```

期待：残り 100% 前後、バーンレート 0、アラートなし。

---

## 6. 悪いリリースを出す

`--random-error` を付けた podinfo を、4 Pod のうち 1 つだけの**カナリアリリース**として出す。全体のエラー率は約 2.7%（10.7% ÷ 4）、健全な時間が 30 分なら約 18 分で使い切る計算（⚠️ 実測は未確認）。

```bash
date -u +%Y-%m-%dT%H:%M:%SZ
```

（リリースの時刻を控える。ポストモーテムの答え合わせ用）

```bash
PODINFO_IMAGE=$(kubectl -n sre-demo get deploy podinfo -o jsonpath='{.spec.template.spec.containers[0].image}')
```

```bash
kubectl apply -n sre-demo -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: podinfo-canary
  annotations:
    kubernetes.io/change-cause: "canary release with a new startup flag"
spec:
  replicas: 1
  selector:
    matchLabels: { app: podinfo, track: canary }
  template:
    metadata:
      labels: { app: podinfo, track: canary }
    spec:
      containers:
        - name: podinfo
          image: ${PODINFO_IMAGE}
          command: ["./podinfo"]
          args: ["--port=9898", "--random-error"]
          ports:
            - { name: http, containerPort: 9898 }
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 128Mi }
EOF
```

```bash
kubectl -n sre-demo rollout status deploy/podinfo-canary --timeout=3m
```

6〜8 分待ってから、エラー率と残りを測る。

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=sli:podinfo_errors:ratio_rate5m' | jq '.data.result'
```

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=slo:podinfo_error_budget_remaining:ratio' | jq '.data.result'
```

エラー率が高すぎると、エラーバジェットがすぐ 0 になって「いつ使い切る？」の話ができない。
目安：質問するときに**残り 30〜80%** くらいにしたい。

- 速すぎる場合：健全な期間（3 章の待ち時間）を長くすると、24 時間の分母が増えて減り方がゆっくりになる

---

## 7. エージェントに聞く（エラーバジェット）

**1回目の結果（2026-12-14、プロンプトを直す前）：エージェントの答えが間違っていた**

| | エージェントの答え | VM からの実測（08:15:01Z） | 実測（08:18:10Z） |
|---|---|---|---|
| エラーバジェットの残り | 1（100%） | 0.499 | 0.069 |
| エラー率（5分） | 0 | 0.068 | - |
| 使い切るまで | 0.8456 時間 | - | - |

- 「リリースを進めても安全」と、逆の結論を出した
- 使い切るまでの時間だけは新しい値と見られる（バーンレート 6.8 なら残り約 24% に相当し、08:17 ごろの値に合う）。答えの「現在時刻 08:09:12Z」は、それより前
- 推測：同じ会話の前の答えの数値と時刻を使い回した。⚠️ ツールの呼び出し履歴では未確認
- 対策：4 章のプロンプトに「Data freshness rules」を足した
- ✅ 2026-12-15（1回試した結果）：新しいセッションで聞き、ロールバックのあと同じセッションで同じ質問をしたら、値も時刻も新しくなった
  - 1回目（02:26:51Z）：バーンレート 10.72、エラー率 10.7%、残り -9.58
  - 2回目（02:38:05Z）：バーンレート 0、エラー率 0、残り -7.31
- エラー率 6.8% は、リリースから5分たつ前の値だった。落ち着いたあとは約 10.7%

**カナリア版の結果（2026-12-15 02:52Z）** ✅

- バーンレート 2.96（見込み約 2.7）、残り -37.8%、使い切るまで 0 時間、`PodinfoErrorBudgetBurnFast` は firing。値どうしに矛盾はなく、「急ぎでないリリースは凍結」と答えた
- 健全なデータが 30 分たまる前（リセットから約 10 分）に聞いたので、すでに使い切っていた。⚠️「残りがある状態で、いつ使い切るか」は、30 分待つ形で撮り直す

**本番の通し（2026-12-15、健全なデータを約 40 分ためてから）** ✅

- カナリアの作成 03:49:25Z。約 11 分後の 04:00:40Z に、残り 45.8%、バーンレート 2.62、使い切るまで 0.237 時間（約 14 分。04:15Z ごろの予測）、アラート発火中
- 結論は「リリースは保留、先に原因調査」。残りは 25% 以上あるが、バーンレートが 1 を超えているので、ポリシーどおり
- 誤り：「どうしてもリリースするなら、残りが 25% 以下になるまで待つ」（逆）。「Alertmanager の通知を注視」（この環境には入れていない）

- 予測の答え合わせ ✅：予測は 04:14:55Z ごろ（04:00:42Z + 0.237 時間）。実際に使い切ったのは 04:13:00Z（30 秒刻み）で、差は約 2 分。最低は 04:22:30Z の -22.8%、エラー率の最大は 04:13:00Z の 3.39%
- 元のデータは VM の `~/kagent-oke/sre-budget.json` と `sre-errors.json`（03:45〜04:35Z、30 秒刻み）

同時に見つかった、こちらの設計ミス（3 章は修正済み。修正後のルールは 2026-12-15 に適用）：

- アラートの条件（バーンレート > 10）が高すぎて、確認した時点では発火していなかった → `> 2` に下げた
- 全 Pod に `--random-error` を付けると、健全な時間が 30 分の場合、3分ほどで使い切る計算になる → 6 章を、4 Pod のうち 1 つだけのカナリアリリースに変えた
- 使い切るまでの時間の式が、24 時間分のデータがある前提だった → 残りのエラー件数から計算する式に直した。増加がないときは空になる

```bash
kagent agent invoke --session $SESSION_ID --task "podinfo のエラーバジェットはあと何 % 残っていますか？ このペースだと、いつ使い切りますか？ アラートは出ていますか？"
```

```bash
kagent agent invoke --session $SESSION_ID --task "このあと podinfo の新しいリリースを予定しています。エラーバジェットのポリシーに照らして、リリースしてよいか判断材料をください。"
```

期待：残り X%、バーンレート Y、あと Z 時間で枯渇、アラート発火中 → ポリシーにより「急ぎでないリリースは止めるべき」と推奨。決めるのは人。

---

## 8. 原因を調べさせる

```bash
kagent agent invoke --session $SESSION_ID --task "エラーが増え始めた時刻を Prometheus の範囲クエリで特定し、その時刻の前後で sre-demo の Deployment や ReplicaSet に変更がなかったか調べてください。原因の見当を教えてください。"
```

✅ 本番の通し（2026-12-15）：質問の「範囲クエリ」を「範囲クエリ（30秒刻み）」にして聞いた。増え始めは 03:50:17Z（カナリア作成 03:49:25Z の 52 秒後）と特定し、`--random-error` が原因と答えた。古い ReplicaSet は消してあったので、ヒントなしで当てたことになる。
誤り：最後に 0 だったのは 03:49:47Z なのに「03:49:17 まで」と書いた。「現在は 45.8%」は前の答えの使い回し。

期待：エラーが増え始めた時刻 ≒ `podinfo-canary` の作成時刻、Pod の args に `--random-error`。change-cause には答えを書いていないので、args まで読めるかを見る。

**結果（2026-12-15）** ✅ 原因は当てた。範囲クエリも使えた。

- `podinfo-canary`（02:47:10Z 作成）の `--random-error` が原因と答えた。`podinfo` 本体のスケール（02:41Z）は原因から外した
- 「02:50 にエラーが増え始めた」は粗い。5 分刻みで見ているので、分かるのは 02:45〜02:50 のあいだということだけ → 質問で刻みを 30 秒に指定する
- 「現在 -37%」は、前の答え（02:52:50Z）の使い回しと見られる。Data freshness rules だけでは防ぎきれていない → 推奨に書く数値も取り直すよう、プロンプトに足す（⚠️ 未対応）
- 推奨の `rollout undo deployment/podinfo-canary` は使えない。作ったばかりで、戻す先のリビジョンがない → 人が Deployment を消す
- ⚠️ 12/14 の古い ReplicaSet に「random-error (bad release)」という change-cause が残っていて、ヒントになった可能性がある。記事用には、`sre-demo` を作り直してから通す

---

## 9. 人がロールバックする

カナリアを取り下げる。

```bash
kubectl -n sre-demo delete deploy podinfo-canary
```

```bash
date -u +%Y-%m-%dT%H:%M:%SZ
```

**6 分以上**待ち、VM からの実測でバーンレートが 0 になってから、回復を確認させる（5 分間の平均なので、消した直後はまだ下がりきらない）。

**結果（2026-12-15）：早く聞きすぎて、エージェントが早とちりした**

- 02:59Z：バーンレート 2.10（下がっている途中）を見て「元に戻っていない。カナリアの ReplicaSet が 1 レプリカ残っている」と答え、ReplicaSet と Endpoints の削除を勧めた。実際には、Deployment も ReplicaSet も Pod も残っていなかった
- 03:02Z（確認し直すよう頼んだあと）：「存在しません」と訂正した。ただし、バーンレート 1.08 を見て、まだ「元に戻っていない」と判断した
- 03:02Z の答えのうち、エラーバジェットの残り（1797303590）とアラート（1797303591）は、時刻が 02:59Z の答えと同じ = **取り直していない**。時刻を書かせるルールのおかげで、使い回しを見つけられた
- ⚠️ プロンプトに足す候補：「5 分間の値は、原因を取り除いてから 5 分たつまで下がりきらない」「この回で取っていない指標は書かない」

```bash
kagent agent invoke --session $SESSION_ID --task "ロールバックしました。エラー率とバーンレートは元に戻りましたか？ エラーバジェットはどれだけ残っていますか？"
```

---

## 10. ポストモーテムを下書きさせる

同じセッションで聞く（会話の内容を踏まえられる。Actor の Suspend / Resume も見どころ）。

```bash
kagent agent invoke --session $SESSION_ID --task "今回の件について、ブレームレスなポストモーテムを Markdown で下書きしてください。"
```

確認するところ：

- タイムラインの時刻が、6 章・9 章で控えた時刻と合っているか（**エージェントの報告をうのみにしない**）
- 消費したエラーバジェットの数値が、実測と合っているか
- 測っていない数字を作っていないか

**結果（2026-12-15、1回目の通し）：構成と根本原因は正しいが、数値に誤りがある**

| ポストモーテムの記述 | 実測 |
|---|---|
| エラー率は最大 2.1%、バーンレートは最大 2.10（02:59Z） | 2.96%、2.96（02:52〜02:55Z） |
| 03:02:37Z にエラー率とバーンレートが 0 | この時点では 1.08% と 1.08。0 を確認したのは 03:04:43Z |
| エラーバジェットの消費は -41.6% | 回復後の値。測った中での最低は -80.6%（02:59:50Z） |
| アラートは 02:53Z に発火 | エージェントが確認した時刻。発火の開始時刻は調べていない |

- 正しかったもの：カナリアの作成時刻（02:47:10Z）、根本原因（`--random-error`）。削除時刻は「取得できない」と正直に書いた
- 頼んでいない担当者と期限を作っていた
- 対策：4 章のプロンプトに「Interpretation rules」を足した

**結果（2026-12-15、本番の通し）：最大値と最低値は正しくなった**

| 項目 | ポストモーテムの記述 | 実測 |
|---|---|---|
| エラー率の最大 | 3.39% | 3.39% ✅ |
| エラーバジェットの最低 | -22.8% | -22.8% ✅ |
| エラーの増え始め | 03:50:17Z | カナリア作成（03:49:25Z）の 52 秒後 ✅ |
| アラートの発火 | 03:54:50Z | 03:54:39Z（30 秒刻みの範囲で一致）✅ |
| アラートの終わり | 少なくとも 04:30:30Z まで | **04:23:39Z** ❌（同じ下書きの「04:29:32Z に消滅」とも矛盾） |
| 最大値・最低値の時刻 | 04:31:23Z、04:31:27Z | ❌ 調べた時刻で、起きた時刻ではない |
| アラートの条件 | バーンレート 1 以上 | ❌ 2 を超えて 1 分続いたとき |
| エラーバジェットの回復 | 5 分のローリング平均 | ❌ 24 時間の集計 |

- 削除時刻のプレースホルダー（`<削除の時刻>`）を置き換えずに実行したが、Pod 停止のイベント（04:22:17Z）を自分で見つけてタイムラインに入れた
- 担当チームはまだ作っている（期限は「未設定」になった）
- アクションの「カナリア直後はアラートを抑止する」は採用しない。今回の障害を見逃すことになる

---

## 11. 後片付け

```bash
kubectl delete agent sre-agent -n kagent
```

```bash
kubectl delete agenttemplate sre-template -n kagent
```

```bash
kubectl delete namespace sre-demo
```

```bash
pkill -f 'port-forward svc/kps-prometheus' || true
```

```bash
helm uninstall kps -n observability
```

```bash
kubectl delete namespace observability
```

```bash
kubectl get crd -o name | grep monitoring.coreos.com | xargs -r kubectl delete
```

---

## 記事にするときのメモ

- タイトル案：「kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（SRE 編）：SLO とエラーバジェットをエージェントに見てもらう」
- 前回の記事（環境構築編）の 1〜7 章が前提
- 見どころ
  - 1.0 にはプリセットのエージェントがないので、AgentTemplate で自作する
  - 組み込みの kagent-tools に Prometheus のツールがあり、Grafana なしで済む
  - 126 個あるツールから、**読み取りだけを許可リストで渡す**（`shell` や `k8s_delete_resource` も入っているので、絞らないと危ない）
  - 数値はすべて実測。判断は人。直すのも人
  - ポストモーテムの下書きまで。ただし、エージェントの報告は自分で確かめる
- 構成図を OpenShell の記事と同じスタイルで作る
- 記事の制約：検証のための記事（本番向けの話は書かない）、「つまずきポイントのまとめ」「残っている課題」の節は作らない、書いたとおりにそのまま再現できること
