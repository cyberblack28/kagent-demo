# kagent with OCI Generative AI on OKE（SRE 編：Prometheus で SLO とエラーバジェットを見る）

## はじめに

「このサービス、いま新しいリリースを出しても大丈夫？」

SRE（Site Reliability Engineering）では、この問いに勘ではなく数字で答えるために、**SLO** と**エラーバジェット**を使います。とはいえ、指標を見て、ポリシーに照らして、原因を調べて、あとで報告書（ポストモーテム）を書く、という一連の作業はなかなか大変です。

この記事では、その作業を手伝う **SRE エージェント**を kagent 1.0 で作り、次のことをやらせてみました。

- エラーバジェットは**あと何 % 残っているか**、このペースだと**いつ使い切るか**を答える
- 次のリリースを**出してよいかの判断材料**を出す
- エラーの**原因を調べる**
- **ポストモーテムを下書きする**

先に結論を書くと、

- 「あと約 14 分でエラーバジェットを使い切る」という予測は、**実測と約 2 分の差**でした
- エラーの原因（悪いカナリアリリース）も、ヒントなしで突き止めました
- 一方で、**もっともらしい間違い**も混ざりました。そのため、数字は必ず実測と照らし合わせ、判断と操作は人が行います

この記事では、うまくいったところだけでなく、エージェントが間違えたところも、実測と並べて紹介します。

前回の記事「[kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)」で作った環境を、そのまま使います。

### 環境

| 項目 | 内容 |
|---|---|
| OKE | Kubernetes 1.37.1、VCN ネイティブの Pod ネットワーク |
| kagent / Agent Substrate | v1.0.0 / v1.0.0 |
| kagent-tools | 0.3.0（kagent に同梱） |
| モデル | OCI Generative AI、`openai.gpt-oss-120b` |
| 監視 | kube-prometheus-stack 96.2.1（Prometheus だけを使う） |
| 題材のアプリ | podinfo 7.0.0 |
| 作業環境 | 作業用 VM（Ubuntu 24.04、OKE と同じ VCN） |

:::note warn
この記事は 2026年12月14日〜15日時点の動作確認です。
LLM の答えは毎回変わり、使うモデルによっても、正確さや間違え方が変わります。この記事の結果は、`openai.gpt-oss-120b` で試した一例として読んでください。
:::

---

## SLO とエラーバジェット

この記事に出てくる言葉を整理しておきます。

| 言葉 | 意味 | この記事での値 |
|---|---|---|
| **SLI** | サービスの良さを測る指標 | 5xx 以外の応答の割合（可用性） |
| **SLO** | SLI の目標 | 24 時間で 99% |
| **エラーバジェット** | 失敗してもよい量。100% から SLO を引いたもの | リクエストの 1% |
| **バーンレート** | エラーバジェットを使う速さ。1 なら、期間の終わりにちょうど使い切るペース | エラー率 ÷ 1% |
| **エラーバジェットポリシー** | 残りが減ったときにどうするかの約束 | 下の表 |

エラーバジェットポリシーは、次のように決めました。

| 条件 | 対応 |
|---|---|
| 残りが 25% 未満 | 急ぎでないリリースを止める |
| 5 分間のバーンレートが 1 を超えた | 次のリリースの前に原因を調べる |

:::note info
SLO の期間は 28 日や 30 日にすることが多いですが、ここでは短い時間で変化を見るために 24 時間にしています。データが 24 時間分たまっていないうちは、たまっている分だけで計算されます。
:::

---

## 全体構成図

![SRE エージェント on OKE の全体構成](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/sre-agent-on-oke-architecture.png)

- **sre-agent** が今回作るエージェントです。kagent 1.0 にはプリセットのエージェントがないので、自分で作ります。
- **kagent-tools** は、kagent に組み込まれている MCP サーバーです。Kubernetes と Prometheus を調べるツールがそろっているので、新しく MCP サーバーを用意する必要はありません。
- エージェントには**読み取り用のツールだけ**を渡します。リリースを出すのも、取り下げるのも人です。
- 人は、エージェントとは別に Prometheus を直接見て、答えが正しいかを確かめます。

---

## 全体の流れ

| # | やること |
|---|---|
| 0 | 前提を確認する |
| 1 | Prometheus を入れる |
| 2 | 題材のアプリと負荷を用意する |
| 3 | SLO のルールを作る |
| 4 | SRE エージェントを作る |
| 5 | 健全なときに聞く |
| 6 | 悪いリリースを出す |
| 7 | 「リリースしてよいか」を聞く |
| 8 | 原因を調べさせる |
| 9 | 予測の答え合わせをして、カナリアを取り下げる |
| 10 | ポストモーテムを下書きさせる |
| 11 | 後片付け |

:::note info
**コマンドの実行について**
- コードブロックは、**1つずつ**貼り付けて実行し、結果を確認してから次に進んでください。
- `< >` で囲んだ部分は、自分の環境の値に置き換えます。
- 途中で `KPS_VERSION`、`PODINFO_VERSION`、`SESSION_ID`、`DELETED_AT` などの変数を使います。SSH をつなぎ直すと消えるので、5 章以降は1つの SSH のまま進めるのがおすすめです。
- 5 章の前に **30 分待つ**ところがあります。6 章から 10 章までは続けて進めてください（40 分ほどかかります）。
:::

---

## 0. 前提を確認する

[前回の記事](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)の 1〜7 章が済んでいる状態から始めます。

```bash
cd ~/kagent-oke
```

```bash
kubectl get agents,harnesses,modelconfigs,remotemcpservers -n kagent
```

次のものがあれば OK です。

- Harness `my-first-harness`
- ModelConfig `oci-genai-model-config`
- RemoteMCPServer `kagent-tool-server`（kagent-tools につながっている）

`kagent-tool-server` で使えるツールのうち、今回に関係するものを見てみます。

```bash
kubectl get remotemcpserver kagent-tool-server -n kagent -o jsonpath='{range .status.discoveredTools[*]}{.name}{"\n"}{end}' | grep -E '^(k8s_get|k8s_describe|prometheus_|datetime_)'
```

`prometheus_query_tool` や `k8s_get_resources` などが並びます。4 章で、この中から使うものを選びます。

---

## 1. Prometheus を入れる

kube-prometheus-stack を使います。今回は Prometheus だけが必要なので、Grafana と Alertmanager は入れません。

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

```bash
helm repo update
```

この記事で確認したチャートのバージョンを、変数に入れます。

```bash
KPS_VERSION=96.2.1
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

最後の 3 つの `...NilUsesHelmValues: false` は、Helm で入れたもの以外の ServiceMonitor や PrometheusRule も読み込ませる設定です。これがないと、2 章と 3 章で作るものが無視されます。

OKE の CRI-O は `docker.io/` などを省いた短いイメージ名を受け付けないので、入れる前にイメージ名を確認します。

```bash
helm template kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml | grep -E '^\s+image:' | sed -E 's/^\s+image:\s*//; s/"//g' | sort -u
```

すべて `quay.io/...` や `registry.k8s.io/...` のように、レジストリから始まっていれば大丈夫です。

```bash
helm install kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability --create-namespace -f kps-values.yaml --wait --timeout 15m
```

kagent の namespace から Prometheus に届くかを、一時的な Pod で確かめます。

```bash
kubectl -n kagent run prom-check --rm -i --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s http://kps-prometheus.observability.svc.cluster.local:9090/-/ready
```

```console
Prometheus Server is Ready.
```

作業用 VM からも Prometheus に聞けるように、port-forward を動かしておきます。**エージェントの答えを確かめるために、最後まで使います。**

```bash
kubectl -n observability port-forward svc/kps-prometheus 9090:9090 > ~/kagent-oke/prom-pf.log 2>&1 &
```

```bash
curl -s http://127.0.0.1:9090/-/ready
```

:::note warn
- port-forward は、SSH を切ったり Prometheus の Pod が再起動したりすると止まります。`curl` が失敗したら、実行し直してください。
- この設定では、Prometheus のデータは Pod の再起動で消えます。途中で消えたら、5 章の前の「30 分待つ」からやり直しです。
:::

---

## 2. 題材のアプリと負荷を用意する

題材には **podinfo** を使います。HTTP のメトリクスを出すほか、起動オプション `--random-error` を付けると「ときどき 500 を返す」状態を作れます。

```bash
PODINFO_VERSION=7.0.0
```

```bash
kubectl create namespace sre-demo
```

podinfo（3 Pod）、Service、ServiceMonitor、負荷をかける loadgen をまとめて作ります。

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

```bash
kubectl -n sre-demo rollout status deploy/podinfo --timeout=3m
```

数分待ってから、Prometheus にメトリクスが入っているかを確認します。

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=sum(rate(http_requests_total{namespace="sre-demo"}[5m]))' | jq '.data.result'
```

1 秒あたりのリクエスト数が返れば OK です。この構成では 6〜9 件でした。

---

## 3. SLO のルールを作る

エラーバジェットの計算は、エージェントにはさせません。**Prometheus の recording rule で計算しておき、エージェントには結果を読ませます。** LLM に計算させるより確実で、人が見る数字とも必ず同じになるからです。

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

| ルール | 意味 |
|---|---|
| `sli:podinfo_errors:ratio_rate5m` | 直近 5 分のエラー率 |
| `slo:podinfo_error_budget_remaining:ratio` | エラーバジェットの残り。1 で 100%、0 以下で使い切り |
| `slo:podinfo_burn_rate:5m` / `:1h` | バーンレート |
| `slo:podinfo_error_budget_exhaustion:hours` | 今のペースで、使い切るまでの時間。減っていないときは値が出ない |
| `PodinfoErrorBudgetBurnFast` | バーンレートが 2 を超えて 1 分続いたら発火するアラート |

`or vector(0)` は、エラーがまだ 1 件もないときに計算結果が空になるのを防ぐためのものです。

1〜2 分待って、ルールが正しく動いているかを確認します。

```bash
curl -s http://127.0.0.1:9090/api/v1/rules | jq -c '.data.groups[] | select(.name=="podinfo-slo") | .rules[] | {name, health, lastError}'
```

すべて `"health":"ok"` なら、エラーバジェットの残りを見ます。

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=slo:podinfo_error_budget_remaining:ratio' | jq '.data.result[].value'
```

まだエラーが出ていないので、`"1"`（100%）になります。

---

## 4. SRE エージェントを作る

### 4-1. 渡すツールを選ぶ

`kagent-tool-server` には、126 個のツールがあります。中には `shell`、`k8s_delete_resource`、`k8s_rollout` のような、クラスタを変更できるものも含まれます。
AgentTemplate の `tools` で**ツールの名前を書かないと、すべて渡ってしまう**ので、必ず使うものだけを並べます。

| 渡すツール | 用途 |
|---|---|
| `prometheus_query_tool`、`prometheus_query_range_tool`、`prometheus_label_names_tool` | 今の値、時間の範囲の値を調べる |
| `datetime_get_current_time` | 今の時刻を知る |
| `k8s_get_resources`、`k8s_get_resource_yaml`、`k8s_describe_resource`、`k8s_get_events`、`k8s_get_pod_logs` | リリースの履歴や状態を調べる |

:::note info
- `prometheus_promql_tool`（文章から PromQL を作るツール）は渡しません。kagent-tools の中で OpenAI のモデルを呼ぶ作りになっていて、OpenAI のキーを設定していないこの環境では使えないためです。
- ツールの名前を書き間違えてもエラーになりません。0 章で表示した名前と見比べてください。
:::

:::note warn
**「読み取り用のツールだけ」でも、何でも見せてよいわけではありません。**
ツールを実際に動かすのは kagent-tools で、前回の記事の手順で入れた環境では、kagent-tools に `kagent-tools-cluster-admin-role` という ClusterRole が付いていました。次のコマンドで確かめると `yes` と返り、**すべての namespace の Secret を読める権限**があることがわかります。

```bash
kubectl auth can-i get secrets -A --as=system:serviceaccount:kagent:kagent-tools
```

つまり、エージェントが `k8s_get_resource_yaml` などで Secret を読みに行くと、その中身がモデル（OCI Generative AI）に送られるおそれがあります。
プロンプトには「`sre-demo` を調べる」と書いていますが、これはお願いであって、制限ではありません。見られて困る Secret がない、検証用のクラスタで試してください。
:::

### 4-2. プロンプトに書くこと

プロンプトには、SLO の定義とポリシーのほかに、2 つのルールを書きました。どちらも、**試している途中でエージェントが間違えたのをきっかけに足したもの**です。

| ルール | 足したきっかけ |
|---|---|
| **Data freshness rules**（質問のたびに測り直す。数字には Prometheus の時刻を添える） | 同じ会話で 2 回目に聞いたとき、実際の残りは 50% を切っていたのに「100% 残っているので、リリースしても安全」と答えた。前の答えの数字を使い回したと見られる |
| **Interpretation rules**（5 分間の値は、直してもすぐには 0 にならない、など） | 障害を取り除いた直後に聞いたら、下がっている途中の値を見て「直っていない」と判断した |

### 4-3. 作る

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

`prometheus_url` をプロンプトで渡しているのは、省くと kagent-tools が自分自身（`localhost:9090`）に聞きに行ってしまうためです。

:::note info
あとからプロンプトを直したときは、**新しい会話（セッション）を作ってください**。会話は、作ったときのプロンプトのまま動き続けます。
:::

---

## 5. 健全なときに聞く

ここで、**3 章でルールを作ってから 30 分ほど待ちます**。健全なデータをためておかないと、6 章で悪いリリースを出したときに、エラーバジェットがすぐになくなってしまうためです（この記事では 40 分ほどためました）。

待ったら、会話を作って聞いてみます。このあと最後まで、**同じ会話**を使います。

```bash
export SESSION_ID=$(kagent agent session create --agent sre-agent -o json | jq -r '.session.id')
```

```bash
echo "${SESSION_ID}"
```

```bash
kagent agent invoke --session $SESSION_ID --task "podinfo の SLO の状態を教えてください。エラーバジェットはあと何 % 残っていますか？"
```

残り 100%、バーンレート 0 という答えが返ってくれば、エージェントから Prometheus までつながっています。

---

## 6. 悪いリリースを出す

`--random-error` を付けた podinfo を、**カナリアリリース**として 1 Pod だけ出します。podinfo の Service は `app: podinfo` の Pod すべてに振り分けるので、全体の 4 分の 1 ほどのリクエストがカナリアに届きます。

エージェントへのヒントにならないように、変更の理由（`change-cause`）には「新しい起動オプション付きのカナリアリリース」とだけ書いておきます。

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

答え合わせ用に、カナリアを作った時刻を確認しておきます。

```bash
kubectl -n sre-demo get deploy podinfo-canary -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
```

この記事では `2026-12-15T03:49:25Z` でした。以降の時刻は、すべて UTC です。

**7〜10 分ほど待って**から、次に進みます。

---

## 7. 「リリースしてよいか」を聞く

まず、自分で実測しておきます。

```bash
for q in slo:podinfo_error_budget_remaining:ratio slo:podinfo_burn_rate:5m slo:podinfo_error_budget_exhaustion:hours; do echo "== $q"; curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$q" | jq -c '.data.result[].value'; done
```

続けて、エージェントに聞きます。

```bash
kagent agent invoke --session $SESSION_ID --task "podinfo のエラーバジェットはあと何 % 残っていますか？ このペースだと、いつ使い切りますか？ アラートは出ていますか？"
```

```bash
kagent agent invoke --session $SESSION_ID --task "このあと podinfo の新しいリリースを予定しています。エラーバジェットのポリシーに照らして、リリースしてよいか判断材料をください。"
```

2 つ目の質問への答えの抜粋です。

```console
現在の測定値（2026-12-15 04:00:57 UTC）

| メトリクス                              | 取得値                        | Unix タイムスタンプ |
| エラーバジェット残量（ratio）           | 0.45799716188046435（≈ 45.8 %） | 1797307240 |
| 5分間バーンレート                       | 2.620584884162552             | 1797307252 |
| エラーバジェットが尽きるまでの残り時間  | 0.23701617095680513 h（≈ 14 分） | 1797307242 |
| エラー比率（5分）                       | 0.025826053930877325（≈ 2.58 %） | 1797307291 |
| 発火中のアラート                        | PodinfoErrorBudgetBurnFast    | 1797307245 |

...
ポリシー上、5分間バーンレートが 1 を超えている間は「次回リリース前に調査」が必須です。
したがって、このままリリースを進めるのはリスクが高く、保留または原因調査後の再評価を強く推奨します。
```

残りの 45.8% とバーンレートの 2.62 は、あとで Prometheus から取り出した値とも一致しました。

残りはまだ 45.8% あるので、「残りが 25% 未満なら止める」という条件には当てはまりません。それでも、**使う速さに注目して「保留して、先に原因を調べる」**と答えました。ポリシーどおりの判断です。

一方で、同じ答えの中に、次の間違いもありました。

| エージェントの記述 | 正しくは |
|---|---|
| どうしてもリリースするなら、残りが 25% **以下になるまで待つ** | 逆。25% 未満はリリースを止める条件 |
| Alertmanager の通知を注視する | この環境に Alertmanager は入れていない |

数字と結論は合っていても、**周りに添えられた助言まで正しいとは限りません。**

---

## 8. 原因を調べさせる

カナリアは動かしたまま、同じ会話で続けます。

```bash
kagent agent invoke --session $SESSION_ID --task "エラーが増え始めた時刻を Prometheus の範囲クエリ（30秒刻み）で特定し、その時刻の前後で sre-demo の Deployment や ReplicaSet に変更がなかったか調べてください。原因の見当を教えてください。"
```

答えの内容を整理すると、次のとおりです。

| 調べたこと | わかったこと |
|---|---|
| エラーが増え始めた時刻 | **03:50:17** |
| その前後の変更 | `podinfo-canary` が **03:49:25** に作られた。`podinfo` 本体と `loadgen` には変更なし |
| カナリアの起動オプション | `--random-error` が付いている |
| 原因の見当 | カナリアの `--random-error` によるもの |

**正解です。** エラーが増え始めたのは、カナリアができてから 52 秒後でした。変更の理由には「新しい起動オプション」としか書いていませんでしたが、Deployment の中身まで読んで `--random-error` を見つけています。

質問に「**30 秒刻み**」と入れたのがポイントです。刻みを指定せずに試したときは、5 分刻みで調べて「02:50 ごろ」（実際のカナリアの作成は 02:47:10）という大まかな答えになりました。

ただし、答えの最後に「エラーバジェットは現在 45.8%」と書かれていました。これは 7 章の答えの数字で、**測り直したものではありません**。ほかの数字には付いている Unix タイムスタンプが、ここにはないので気づけます。「数字には時刻を添える」というルールは、使い回しを完全には防げませんが、**人が見抜く手がかりになります**。

---

## 9. 予測の答え合わせをして、カナリアを取り下げる

### 9-1. 「あと 14 分」は当たったか

原因がわかったので、普通ならすぐにカナリアを取り下げるところです。今回は予測が当たるかを見たいので、わざとそのままにして待ちます。

予測の時刻を過ぎたら、エラーバジェットを使い切った時刻を調べます。

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query_range --data-urlencode 'query=slo:podinfo_error_budget_remaining:ratio' --data-urlencode "start=$(date -u -d '60 minutes ago' +%s)" --data-urlencode "end=$(date +%s)" --data-urlencode 'step=30' | jq -r '[.data.result[0].values[] | select((.[1]|tonumber) <= 0)] | if length == 0 then "まだ残っています" else (.[0] | "\(.[0] | todate)  \(.[1])") end'
```

「まだ残っています」と出たら、数分待ってもう一度実行します。

| | 時刻 |
|---|---|
| エージェントの答えからの予測（04:00:42 の時点で、あと 0.237 時間） | 04:14:55 ごろ |
| 実際に使い切った時刻（30 秒刻み） | **04:13:00** |

**差は約 2 分**でした。予測のあとにエラー率が少し上がった（2.6% → 最大 3.4%）ので、その分だけ早くなっています。

### 9-2. 人がカナリアを取り下げる

エージェントには変更できるツールを渡していないので、人が実行します。ポストモーテムで使うので、時刻も控えます。

```bash
kubectl -n sre-demo delete deploy podinfo-canary
```

```bash
DELETED_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ); echo "${DELETED_AT}"
```

### 9-3. 回復を確認する

エラー率とバーンレートは直近 5 分の平均なので、**7 分ほど待ちます**。先に実測します。

```bash
for q in slo:podinfo_error_budget_remaining:ratio slo:podinfo_burn_rate:5m 'ALERTS{alertname="PodinfoErrorBudgetBurnFast"}'; do echo "== $q"; curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$q" | jq -c '.data.result[].value'; done
```

バーンレートが `"0"` になり、`ALERTS` の下に何も出なくなったら、エージェントにも確認させます。**取り直してほしい指標を具体的に挙げて**頼みます。

```bash
kagent agent invoke --session $SESSION_ID --task "podinfo-canary を削除しました。エラー率、5分間のバーンレート、エラーバジェットの残り、発火中のアラートの4つを、すべて今ツールで取り直して、回復したか教えてください。"
```

```console
2026-12-15 04:29:32 UTC で取得した最新メトリクス

| エラー比率（5 分）            | 0（0 %）                       | 1797308975 |
| 5 分間バーンレート            | 0（許容ペース以下）            | 1797308979 |
| エラーバジェット残量（ratio） | -0.11361657871527875（-11 %）  | 1797308980 |
| 発火中のアラート              | PodinfoErrorBudgetBurnFast は発火していない | 1797308982 |

...
要点：エラーはすでにゼロになり、バーンレートも回復していますが、エラーバジェットが負の状態のため、
予算が回復するまで新しいリリースは保留すべきです。
```

「障害は直った。でも、エラーバジェットを使い切っているので、リリースはまだ止めておく」という、SLO らしい判断です。

ここまでの動きを、Prometheus の実測値でグラフにすると、次のようになります。

![エラーバジェットの残りとバーンレートの推移](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/sre-error-budget-graph.png)

カナリアを取り下げると、バーンレートは 5 分ほどで 0 に戻ります。一方、エラーバジェットは使い切ったままで、少しずつしか戻りません。少しずつ戻っているのは、エラーが増えないままリクエストの総数が増えて、エラーの割合が下がるためです。データがまだ短いので、早く戻ります。

### 9-4. 読み取り専用にしておいてよかった話

実は、1 回目に試したときは、カナリアを消したあと、バーンレートが下がりきる前に聞いてしまい、エージェントが早とちりをしました（4-2 の Interpretation rules を足す前です）。

- 下がっている途中のバーンレート（2.96 → 2.10）を見て、「元に戻っていない」と判断した
- 「カナリアの ReplicaSet が 1 レプリカ残っている」と説明した（実際には、何も残っていなかった）
- 対処として、ReplicaSet や Pod に加えて、**正常に動いている podinfo の Endpoints まで削除するコマンド**を勧めた

何もしなくても、数分後にバーンレートは 0 になりました。
もし変更できるツールを渡していたら、直ったはずのサービスに余計な操作をしていたかもしれません。**読み取り用のツールだけを渡し、操作は人が判断する**という形が、ここで効いています。

---

## 10. ポストモーテムを下書きさせる

### 10-1. 正解を控えておく

エージェントに頼む前に、答え合わせ用の値を実測しておきます。直近 1 時間の値を使うので、**カナリアを出してから 1 時間以内**に実行してください。

```bash
for q in 'max_over_time(sli:podinfo_errors:ratio_rate5m[1h])' 'min_over_time(slo:podinfo_error_budget_remaining:ratio[1h])'; do echo "== $q"; curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$q" | jq -c '.data.result[].value'; done
```

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query_range --data-urlencode 'query=ALERTS{alertname="PodinfoErrorBudgetBurnFast",alertstate="firing"}' --data-urlencode "start=$(date -u -d '60 minutes ago' +%s)" --data-urlencode "end=$(date +%s)" --data-urlencode 'step=30' | jq -r '.data.result[0].values | "発火: \(.[0][0] | todate)  最後: \(.[-1][0] | todate)"'
```

```console
== max_over_time(sli:podinfo_errors:ratio_rate5m[1h])
[1797309060.420,"0.03386605783866058"]
== min_over_time(slo:podinfo_error_budget_remaining:ratio[1h])
[1797309060.436,"-0.22784432055498804"]
発火: 2026-12-15T03:54:39Z  最後: 2026-12-15T04:23:39Z
```

### 10-2. 下書きを頼む

```bash
kagent agent invoke --session $SESSION_ID --task "今回の件について、ブレームレスなポストモーテムを Markdown で下書きしてください。podinfo-canary を削除した時刻は ${DELETED_AT} です。"
```

概要、影響、タイムライン、根本原因、検知、復旧、今後の対策がそろった下書きが、1 回で出てきました。タイムラインの抜粋です。

```console
| 2026-12-15T03:49:25Z | podinfo-canary Deployment 作成（change-cause: canary release with a new startup flag） |
| 2026-12-15T03:50:17Z | エラー比率が 0 → 0.00418 に上昇開始 |
| 2026-12-15T03:54:50Z | PodinfoErrorBudgetBurnFast アラートが初めて firing |
| 2026-12-15T04:22:17Z | Canary Pod が停止（Stopping container podinfo イベント） |
| 2026-12-15T04:29:32Z | エラー比率が 0、バーンレートが 0、エラーバジェット残量は -0.1136 |
```

実は、このとき削除した時刻を伝えそびれていました。それでもエージェントは、Kubernetes のイベントから **Pod が止まった時刻（04:22:17）を自分で見つけて**、タイムラインに入れています。

### 10-3. 実測と照らし合わせる

下書きをそのまま公開せず、10-1 の値と比べます。

| 項目 | 下書き | 実測 | 判定 |
|---|---|---|---|
| 根本原因 | カナリアの `--random-error` | 同じ | ✅ |
| エラー率の最大 | 3.39% | 3.39% | ✅ |
| エラーバジェットの最低 | -22.8% | -22.8% | ✅ |
| アラートの発火 | 03:54:50 | 03:54:39 | ✅（30 秒刻みの差） |
| アラートの終わり | 少なくとも 04:30:30 まで続いた | 04:23:39 | ❌ |
| 最大・最低になった時刻 | 04:31（**調べた時刻**を書いている） | エラー率の最大は 04:13:00、残りの最低は 04:22:30 | ❌ |
| アラートの条件 | バーンレート 1 以上 | 2 を超えて 1 分 | ❌ |
| エラーバジェットの戻り方 | 5 分の平均で戻る | 24 時間の集計で戻る | ❌ |

プロンプトで取り直すように指示した最大値と最低値は、正確でした。一方で、**指示していない細かいところには間違いが残りました**。

今後の対策の案も、そのまま使えるとは限りません。たとえば「カナリアを出した直後は、アラートを抑止する」という案がありましたが、これを採用すると、**まさに今回の障害を見逃します**。

とはいえ、構成がそろっていて、時刻と数字の大部分が埋まった状態から始められるのは、とても楽です。**下書きはエージェント、確認と仕上げは人**、という分担がちょうどよさそうです。

---

## 11. 後片付け

エージェントを消します。Agent を消しても、会話（セッション）は残ります。会話も消したい場合は、エージェントを消す前に、次のコマンドで消します。

```bash
kagent agent session list -o json | jq -r '.sessions[] | select(.agent.ref.namespace == "kagent" and .agent.ref.name == "sre-agent") | .id' | xargs -r -n1 kagent agent session delete
```

```bash
kubectl delete agent sre-agent -n kagent
```

```bash
kubectl delete agenttemplate sre-template -n kagent
```

題材のアプリと Prometheus を消します。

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

Helm では CRD が消えないので、ほかに Prometheus Operator を使っていなければ、これも消します。

```bash
kubectl get crd -o name | grep monitoring.coreos.com | xargs -r kubectl delete
```

クラスタごと消す場合は、[前回の記事](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)の 9 章を見てください。

---

## おわりに

kagent 1.0 で SRE エージェントを作り、エラーバジェットの確認から、リリースの判断材料、原因調査、ポストモーテムの下書きまでを、1 つの会話でやらせてみました。

やってみてわかったのは、次の 3 つです。

- **計算は Prometheus、説明はエージェント**。SLO の指標を recording rule で用意しておけば、エージェントは正しい数字をもとに話せる
- **数字には時刻を添えさせる**。古い数字の使い回しに、人が気づけるようになる
- **読み取り専用にして、判断と操作は人が持つ**。もっともらしい間違いが混ざっても、クラスタが勝手に変更されることはない

モデルを替えれば、間違いは減るかもしれません。それでも、答えを確かめる仕組みは、どのモデルを使う場合でも必要です。上の 3 つは、モデルが間違えても困りにくくするための工夫でもあります。

エージェントは、調べものと下書きではとても役に立ちました。ただし、報告をうのみにせず、自分でも数字を確かめる。これは、人どうしで障害対応をするときと同じかもしれません。

---

## 参考

- [kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)
- [kagent 公式ドキュメント](https://kagent.dev/docs/kagent/latest/)
- [kagent-tools（GitHub）](https://github.com/kagent-dev/tools)
- [kube-prometheus-stack（GitHub）](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [podinfo（GitHub）](https://github.com/stefanprodan/podinfo)
- [Site Reliability Workbook：Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Site Reliability Workbook：Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
