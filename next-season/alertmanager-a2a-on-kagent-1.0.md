# Alertmanager から A2A で sre-agent を呼ぶ（検証手順）

Prometheus のアラートが発火したら、Alertmanager の webhook から小さな中継役（bridge）を通して、kagent の sre-agent を A2A で呼び出す。
人が質問しなくても、アラートをきっかけにエージェントが調べ始める形を確かめる。

⚠️ の付いたところは、実機で確かめて結果を書き込む。

```text
PrometheusRule（PodinfoErrorBudgetBurnFast：バーンレート 2 超が 1 分続く）
  → Prometheus
  → Alertmanager（webhook）
  → am-a2a-bridge（observability namespace、Python の標準ライブラリだけ）
  → POST http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent
     （A2A v1 の JSON-RPC、メソッド SendMessage、ヘッダー A2A-Version: 1.0）
  → sre-agent が実測して報告する（読み取り用のツールだけ）
  → 人が kagent の UI で報告を読む
```

## kagent v1.0.0 のソースで確かめたこと

| 項目 | 内容 | 出典 |
|---|---|---|
| 呼び出し先 | `POST /agents/{namespace}/{name}`。カードは `GET /agents/{namespace}/{name}/.well-known/agent-card.json` | docs/architecture/a2a-transports.md、go/core/internal/a2agateway/http.go |
| ポート | `kagent-controller` の API（8083） | a2a-transports.md |
| 必須のヘッダー | `A2A-Version: 1.0`。付けないとエラー | a2a-transports.md、go/core/internal/utils/a2a_version.go |
| メソッド名 | `SendMessage`（古い名前の `message/send` ではない） | a2a-transports.md |
| 会話 | `contextId` が Session の ID。省くと新しい会話になる。**同じ `messageId` の最初のメッセージを送り直すと、同じ会話が使われる** | a2a-transports.md |
| ユーザー | insecure モードでは `X-User-Id` ヘッダー（または `?user_id=`）。どちらもなければ `admin@kagent.dev` | go/core/internal/httpserver/auth/authn.go |
| すぐ戻す | `params.configuration.returnImmediately: true`（a2a-go v2.7.0 の `SendMessageConfig`） | a2a-go v2.7.0 a2a/core.go |

この手順では、bridge が `messageId` をアラートの `fingerprint` と `startsAt` から作る。Alertmanager が同じアラートを何度送ってきても、会話が増えないことをねらっている（⚠️ 実機で確かめる）。

## 前提

- Prometheus 編の 1〜4 章が済んでいる（kube-prometheus-stack、podinfo と loadgen、SLO のルール、sre-agent）
- 作業ディレクトリは Prometheus 編と同じ `~/kagent-oke`（`kps-values.yaml` がある）
- kagent の UI を開ける（Agents → sre-agent）

| # | やること |
|---|---|
| 0 | 前提を確認する |
| 1 | Alertmanager を有効にする |
| 2 | 手で A2A を呼んでみる |
| 3 | bridge を作る |
| 4 | 偽のアラートで bridge を試す |
| 5 | 本物のアラートで通す |
| 6 | 後片付け |

---

## 0. 前提を確認する

```bash
cd ~/kagent-oke
```

```bash
helm list -n observability
```

```bash
kubectl get agent sre-agent -n kagent
```

```bash
kubectl get deploy -n sre-demo
```

`kps`、`sre-agent`（Ready）、`podinfo` と `loadgen` があれば OK。どれかがなければ、Prometheus 編の 1〜4 章をやり直す。

```bash
ls kps-values.yaml
```

kagent の API の Service を確かめる。

```bash
kubectl -n kagent get svc kagent-controller
```

⚠️ 8083 番が出ること（結果：）

---

## 1. Alertmanager を有効にする

Prometheus 編では Alertmanager を入れていないので、`helm upgrade` で有効にする。
通知先は、3 章で作る bridge。`PodinfoErrorBudgetBurnFast` だけを bridge に送り、ほかのアラート（`Watchdog` など）は捨てる。

```bash
KPS_VERSION=96.2.1
```

```bash
cat > kps-am-values.yaml <<'EOF'
alertmanager:
  enabled: true
  alertmanagerSpec:
    resources:
      requests: { cpu: 20m, memory: 64Mi }
      limits: { memory: 128Mi }
  config:
    global:
      resolve_timeout: 5m
    route:
      receiver: "null"
      group_by: ["alertname"]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      routes:
        - receiver: kagent-sre-agent
          matchers:
            - alertname="PodinfoErrorBudgetBurnFast"
    receivers:
      - name: "null"
      - name: kagent-sre-agent
        webhook_configs:
          - url: http://am-a2a-bridge.observability.svc.cluster.local:8080/alert
            send_resolved: false
EOF
```

イメージ名が完全な名前かを確かめる（OKE の CRI-O は短い名前を受け付けない）。

```bash
helm template kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml -f kps-am-values.yaml | grep -E '^\s+image:' | sed -E 's/^\s+image:\s*//; s/"//g' | sort -u
```

✅ 2026-12-18：すべてレジストリから始まる（alertmanager は `quay.io/prometheus/alertmanager:v0.35.1-distroless`）

:::note info
Prometheus 編の環境を消していた場合（2026-12-18 はこちら）は、下の `helm upgrade` の代わりに、2 つの values で新しく入れる。そのあと、Prometheus 編の 2〜4 章（podinfo と loadgen、SLO のルール、sre-agent）を作る。アラートの発火はバーンレートだけで決まるので、30 分待つ必要はない。

```bash
helm install kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability --create-namespace -f kps-values.yaml -f kps-am-values.yaml --wait --timeout 15m
```
:::

upgrade の前に、Prometheus の Pod の作成時刻を控える。Prometheus のデータは Pod が作り直されると消えるため。

```bash
kubectl -n observability get pods -l app.kubernetes.io/name=prometheus -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp
```

```bash
helm upgrade kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml -f kps-am-values.yaml --wait --timeout 15m
```

```bash
kubectl -n observability get pods
```

```bash
kubectl -n observability get svc | grep alertmanager
```

✅ 2026-12-18（新規インストール）：`alertmanager-kps-alertmanager-0` が 2/2 Running。Service は `kps-alertmanager`（9093）

```bash
kubectl -n observability get pods -l app.kubernetes.io/name=prometheus -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp
```

⚠️ Prometheus の Pod が作り直されていないか（結果：）

Prometheus が Alertmanager を見つけたかを確かめる。port-forward が止まっていたら、動かし直す。

```bash
curl -s http://127.0.0.1:9090/-/ready || (kubectl -n observability port-forward svc/kps-prometheus 9090:9090 > ~/kagent-oke/prom-pf.log 2>&1 &)
```

```bash
curl -s http://127.0.0.1:9090/api/v1/alertmanagers | jq '.data.activeAlertmanagers'
```

✅ 2026-12-18：`http://<Pod IP>:9093/api/v2/alerts` が 1 つ出た

Alertmanager に設定が入ったかを確かめる。

```bash
kubectl -n observability exec sts/alertmanager-kps-alertmanager -c alertmanager -- amtool config routes --config.file=/etc/alertmanager/config_out/alertmanager.env.yaml
```

⚠️ StatefulSet の名前と設定ファイルの場所は想定。違ったら `kubectl -n observability get sts` で確かめる（結果：）

---

## 2. 手で A2A を呼んでみる

bridge を作る前に、A2A の呼び方が合っているかを、一時的な Pod から確かめる。

### 2-1. エージェントのカードを読む

```bash
kubectl -n observability run a2a-card --rm -i --quiet --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s -H 'A2A-Version: 1.0' http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent/.well-known/agent-card.json | jq '{name, description}'
```

✅ 2026-12-18：`{"name": "sre_agent", "description": "SRE agent that checks SLOs ..."}` が返った（名前は `_` 区切り）。`warning: couldn't attach to pod ... falling back to streaming logs` が出るが、結果は取れる（Pod がすぐ終わるため）

### 2-2. メッセージを送る

結果が返るまで待つ形（`returnImmediately` なし）で、短い質問を送る。返事まで 1 分ほどかかる。

```bash
kubectl -n observability run a2a-send --rm -i --quiet --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s -X POST http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent -H 'Content-Type: application/json' -H 'A2A-Version: 1.0' --data-binary @- > a2a-send.json <<'EOF'
{
  "jsonrpc": "2.0",
  "id": "manual-1",
  "method": "SendMessage",
  "params": {
    "message": {
      "messageId": "manual-check-1",
      "role": "ROLE_USER",
      "parts": [{"text": "podinfo のエラーバジェットの残りとバーンレートを、実測して短く教えてください。"}]
    }
  }
}
EOF
```

```bash
jq 'if .error then .error else (.result | keys) end' a2a-send.json
```

```bash
jq -r '.. | .contextId? // empty' a2a-send.json | sort -u
```

```bash
jq -r '.. | .text? // empty' a2a-send.json | tail -20
```

✅ 2026-12-18：エラーなし。`result` のキーは `task` だけ。`contextId` は 1 つ（`01a286fc-...`）。答えの文（実測の表、残り 100%、バーンレート 0）が入っていた。最後に自分の質問文も入る（task の history）。1〜2 分待って返った
- エラーにならないか
- `result` の形（`task` か `message` か）、`contextId`、タスクの状態
- 答えの文が入っているか

### 2-3. UI で会話が見えるか

kagent の UI で Agents → `sre-agent` を開き、左の CHATS に、いま送った質問の会話が出るかを見る。

✅ 2026-12-18：見えた。`X-User-Id` なし（= `admin@kagent.dev`）で作った会話が、UI の CHATS の一番上に出た。ツールの呼び出し（datetime、prometheus_query_tool 2 回）と答えも、UI で普通の会話と同じように読める
- 見える：`X-User-Id` を付けないと `admin@kagent.dev` として作られ、UI の利用者と同じ扱いになる、ということ
- 見えない：UI の利用者のユーザー ID を調べて、bridge の `KAGENT_USER_ID` に入れる

### 2-4. 同じ messageId で送り直す

2-2 とまったく同じコマンドをもう一度実行し、`contextId` を比べる。

```bash
jq -r '.. | .contextId? // empty' a2a-send.json | sort -u
```

✅ 2026-12-18：2 回目も同じ `contextId` と同じ task ID（`TASK_STATE_COMPLETED`）が返った。新しいタスクは作られず、前の結果が返る。⚠️ UI の会話の数（結果：）

---

## 3. bridge を作る

Alertmanager の webhook を受けて、発火中（`firing`）のアラートごとに sre-agent へ `SendMessage` を送る。
Python の標準ライブラリだけで書き、イメージは公式の `python` をそのまま使う（ビルドしない）。

- Alertmanager には、すぐ 200 を返す。A2A の呼び出しは別のスレッドで行う
- `returnImmediately: true` で送り、エージェントの答えは UI で読む
- `messageId` は `fingerprint` と `startsAt` から作る。同じアラートの再送で会話が増えないようにするため

```bash
cat > am-a2a-bridge.py <<'EOF'
import json
import os
import re
import threading
import urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

A2A_URL = os.environ["A2A_URL"]
USER_ID = os.environ.get("KAGENT_USER_ID", "admin@kagent.dev")


def log(*args):
    print(*args, flush=True)


def build_prompt(alert):
    labels = alert.get("labels", {})
    annotations = alert.get("annotations", {})
    return (
        "Alertmanager からアラートが届きました。\n"
        f"- alertname: {labels.get('alertname')}\n"
        f"- severity: {labels.get('severity')}\n"
        f"- summary: {annotations.get('summary')}\n"
        f"- startsAt (UTC): {alert.get('startsAt')}\n"
        "エラーバジェットの残りとバーンレートを実測し、いつから悪くなったか、原因の候補を調べて報告してください。"
        "クラスタは変更せず、推奨する対応を書いてください。"
    )


def send(alert):
    key = re.sub(r"[^A-Za-z0-9]", "", alert.get("fingerprint", "") + alert.get("startsAt", ""))
    message_id = "am-" + key
    body = {
        "jsonrpc": "2.0",
        "id": message_id,
        "method": "SendMessage",
        "params": {
            "message": {
                "messageId": message_id,
                "role": "ROLE_USER",
                "parts": [{"text": build_prompt(alert)}],
            },
            "configuration": {"returnImmediately": True},
        },
    }
    request = urllib.request.Request(
        A2A_URL,
        data=json.dumps(body).encode(),
        method="POST",
        headers={
            "Content-Type": "application/json",
            "A2A-Version": "1.0",
            "X-User-Id": USER_ID,
        },
    )
    log("send", message_id, alert.get("labels", {}).get("alertname"))
    try:
        with urllib.request.urlopen(request, timeout=600) as response:
            text = response.read().decode()
        context = re.findall(r'"contextId"\s*:\s*"([^"]+)"', text)
        state = re.findall(r'"state"\s*:\s*"([^"]+)"', text)
        log("sent", message_id, "contextId=", sorted(set(context)), "state=", state[:1])
        if "error" in json.loads(text):
            log("a2a error", text[:1000])
    except Exception as error:
        log("failed", message_id, repr(error))


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200 if self.path == "/healthz" else 404)
        self.end_headers()

    def do_POST(self):
        if self.path != "/alert":
            self.send_response(404)
            self.end_headers()
            return
        length = int(self.headers.get("Content-Length", "0"))
        try:
            payload = json.loads(self.rfile.read(length))
        except ValueError:
            self.send_response(400)
            self.end_headers()
            return
        alerts = [a for a in payload.get("alerts", []) if a.get("status") == "firing"]
        log("received", payload.get("status"), "alerts=", len(payload.get("alerts", [])), "firing=", len(alerts))
        for alert in alerts:
            threading.Thread(target=send, args=(alert,), daemon=True).start()
        self.send_response(200)
        self.end_headers()

    def log_message(self, *args):
        pass


log("listening on :8080, a2a =", A2A_URL)
ThreadingHTTPServer(("", 8080), Handler).serve_forever()
EOF
```

```bash
kubectl -n observability create configmap am-a2a-bridge --from-file=bridge.py=am-a2a-bridge.py
```

```bash
kubectl apply -n observability -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: am-a2a-bridge
spec:
  replicas: 1
  selector:
    matchLabels: { app: am-a2a-bridge }
  template:
    metadata:
      labels: { app: am-a2a-bridge }
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
      containers:
        - name: bridge
          image: docker.io/library/python:3.13-alpine
          command: ["python", "-u", "/app/bridge.py"]
          env:
            - name: A2A_URL
              value: http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent
            - name: KAGENT_USER_ID
              value: admin@kagent.dev
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
          resources:
            requests: { cpu: 10m, memory: 32Mi }
            limits: { memory: 64Mi }
          volumeMounts:
            - { name: app, mountPath: /app, readOnly: true }
      volumes:
        - name: app
          configMap: { name: am-a2a-bridge }
---
apiVersion: v1
kind: Service
metadata:
  name: am-a2a-bridge
spec:
  selector: { app: am-a2a-bridge }
  ports:
    - port: 8080
      targetPort: 8080
EOF
```

```bash
kubectl -n observability rollout status deploy/am-a2a-bridge --timeout=3m
```

```bash
kubectl -n observability logs deploy/am-a2a-bridge
```

✅ 2026-12-18：rollout 成功、`listening on :8080, a2a = http://kagent-controller.../agents/kagent/sre-agent` が出た（python:3.13-alpine、runAsUser 65534 で動く）

:::note warn
bridge の Service はクラスタの中だけに置く。クラスタの中の Pod なら誰でも `/alert` に POST でき、エージェントを動かせる（Alertmanager からの通知かどうかは確かめていない）。検証用のクラスタで試す。
:::

---

## 4. 偽のアラートで bridge を試す

Alertmanager の webhook と同じ形の JSON を、手で bridge に送る。

```bash
kubectl -n observability run am-fake --rm -i --quiet --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s -o /dev/null -w '%{http_code}\n' -X POST http://am-a2a-bridge.observability.svc.cluster.local:8080/alert -H 'Content-Type: application/json' --data-binary @- <<'EOF'
{
  "version": "4",
  "status": "firing",
  "receiver": "kagent-sre-agent",
  "alerts": [
    {
      "status": "firing",
      "labels": { "alertname": "PodinfoErrorBudgetBurnFast", "severity": "page" },
      "annotations": { "summary": "podinfo is burning its error budget fast" },
      "startsAt": "2026-12-18T00:00:00Z",
      "fingerprint": "fake0001"
    }
  ]
}
EOF
```

`200` が返ればよい。bridge のログを見る。

```bash
kubectl -n observability logs deploy/am-a2a-bridge --tail=20
```

✅ 2026-12-18：`200` が返り、ログは `received firing alerts= 1 firing= 1` → `send am-fake000120261218T000000Z` → `sent ... contextId= ['01a28709-...'] state= ['TASK_STATE_SUBMITTED']`。`returnImmediately: true` で、エージェントの答えを待たずに戻った（状態は SUBMITTED）
- `received` → `send` → `sent ... contextId=[...]` と並ぶか
- `returnImmediately` で、すぐ `sent` が出るか（待たされるなら、何秒か）
- `state=` の値

UI で sre-agent の CHATS を開き、新しい会話ができて、エージェントが調べ始めているかを見る。

✅ 2026-12-18：会話ができた（UI の共有リンクで確認）。ツールを 13 回呼んだ（Prometheus の値と範囲、ALERTS、Deployment、Pod、Events）。`prometheus_query_range_tool` に `start: "now-2h"` を渡して 1 回失敗したが、時刻を入れ直して続けた。結論は「エラーバジェット 100%、バーンレート 0、アラートは Prometheus では発火していない。アラートの誤作動を疑い、ルールとデータ収集を点検することを推奨」。偽のアラートだと見抜いた形。細かい誤り：結果が空のものを「未取得」と書いた

同じコマンドをもう一度実行し、会話が増えないかを見る（同じ `fingerprint` と `startsAt`）。

✅ 2026-12-18：2 回目も同じ `contextId`、状態は `TASK_STATE_COMPLETED`（終わったタスクがそのまま返り、エージェントは動かない）。このとき bridge が `a2a error` と誤って出した。答えの中の文字列 `"error"`（失敗したツール呼び出しなど）に反応したため。JSON-RPC の最上位の `error` だけを見るように直した

---

## 5. 本物のアラートで通す

Prometheus 編の 6 章と同じカナリアを出し、アラートの発火から、エージェントの報告までを通す。

### 5-1. カナリアを出す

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
kubectl -n sre-demo get deploy podinfo-canary -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
```

✅ 2026-12-18：`2026-12-18T02:51:48Z`（bridge は直したコードで再起動済み）

### 5-2. 発火を待つ

bridge のログを流しておく（別の SSH で開くか、確認が終わったら `Ctrl+C`）。

```bash
kubectl -n observability logs deploy/am-a2a-bridge -f
```

アラートの状態を見る。`pending` → `firing` になるまで、数分おきに実行する。

```bash
curl -s http://127.0.0.1:9090/api/v1/alerts | jq -c '.data.alerts[] | select(.labels.alertname=="PodinfoErrorBudgetBurnFast") | {state, activeAt, value}'
```

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=slo:podinfo_burn_rate:5m' | jq -c '.data.result[].value'
```

✅ 2026-12-18：下の表のとおり。pending の時刻は Prometheus の `activeAt`、firing の時刻は Alertmanager に届いた `startsAt`（`activeAt` に `for: 1m` を足した時刻）

| できごと | 時刻（UTC） |
|---|---|
| カナリアを作った | 02:51:48 |
| エラーバジェットが減り始めた（エージェントの調べ） | 02:53:10 ごろ |
| pending になった（`activeAt`） | 02:55:45 |
| firing になった（`startsAt`） | 02:56:45 |
| bridge が `received` を出した（group_wait 30s のあと） | ログに時刻がないので不明。アラートの `startsAt` は 02:56:45.902。`sent` まで SUBMITTED で、すぐ戻った |
| UI に会話ができた | `sent` のすぐあと（エージェントの最初の取得が 02:57:27） |
| エージェントの報告が終わった | 02:58:21 より後（最後の取得の時刻）。送ってから約 2 分 |

### 5-3. 報告を読む

UI で sre-agent の新しい会話を開く。

✅ 2026-12-18：
- ツールを 26 回呼んだ（Prometheus の値と推移、Deployment、Pod、Pod のログ、Events、`bash` で `date`）。`start: "now-1h"` でまた 1 回失敗した。時刻を Unix 時刻に直すのに `bash` を 8 回使った
- 報告の数字：エラーバジェット残り 45%、5 分のバーンレート 3.13、1 時間 0.55、エラー率 2.86%。エージェントが取った時刻（`time=` を付けて）で実測し直し、4 つとも全桁一致した
- 原因：`podinfo-canary`（02:51:48 作成）の `--random-error` を「最も有力」とした。カナリアのログにはエラーが出ないことにも触れた
- 推奨：カナリアを 0 にする（コマンドを示しただけで、クラスタは変えていない）、バーンレートが 1 を下回るまでリリースを止める
- 誤り：loadgen（負荷をかけているだけ）も原因の候補に挙げ、負荷を下げる案を出した。結論の「エラーバジェットが 25% 以下になるまで保留」は逆

確かめた項目：
- 呼び出したツール（Prometheus、Kubernetes）
- 報告の数字が、自分で測った値と合っているか（7 章と同じコマンドで実測する）
- 原因として `podinfo-canary` と `--random-error` にたどり着いたか
- 推奨した対応

```bash
for q in slo:podinfo_error_budget_remaining:ratio slo:podinfo_burn_rate:5m sli:podinfo_errors:ratio_rate5m; do echo "== $q"; curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$q" | jq -c '.data.result[].value'; done
```

### 5-4. 再送で会話が増えないか

`group_interval`（5 分）がたつと、Alertmanager は同じアラートを送り直すことがある（新しいアラートが加わったときなど）。`repeat_interval` は 4 時間なので、普通は送り直さない。

✅ 2026-12-18：発火から 10 分以上たっても、アラートは `firing` のまま、bridge の `received` は 1 回だけ。Alertmanager は送り直さなかった

### 5-5. カナリアを取り下げる

```bash
kubectl -n sre-demo delete deploy podinfo-canary
```

`send_resolved: false` なので、解消しても bridge には届かない。

✅ 2026-12-18：カナリアを消したあと、アラートは一覧から消えた（解消）。bridge のログは `received` 1 回のまま、解消は届かなかった

---

## 6. 後片付け

bridge を消す。

```bash
kubectl -n observability delete deploy,svc,configmap am-a2a-bridge
```

Alertmanager を元に戻す（Prometheus 編の状態に戻す）。

```bash
helm upgrade kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml --wait --timeout 15m
```

会話（手で送ったものと、bridge が作ったもの）を消したい場合は、次のコマンドで消す。残しておいても、ほかの手順には影響しない。

```bash
kagent agent session list -o json | jq -r '.sessions[] | select(.agent.ref.namespace == "kagent" and .agent.ref.name == "sre-agent") | .id' | xargs -r -n1 kagent agent session delete
```

✅ 2026-12-18：会話は 8 件消えた（`DELETED`）。最初は `.agent.name` で絞っていて 1 件も消えていなかった（エージェントの名前は `.agent.ref.name` に入る）。12-14、12-15 の古い会話が残っていたのも、このため

✅ 2026-12-18：bridge の Deployment、Service、ConfigMap を消した。`helm upgrade`（REVISION 2）のあと、`alertmanager-kps-alertmanager-0` はなくなり、Prometheus など 6 つの Pod は再起動せず Running のまま

Prometheus 編の環境ごと消す場合は、Prometheus 編の 11 章を見る。

---

## 2 回目の通し（2026-12-18、Qiita 記事の手順で）

Prometheus 編の環境を消して 1 章から作り直し、記事 `qiita-alertmanager-a2a-on-kagent-1.0.md` のとおりに 0〜7 章を通した。

- 1 章の `helm upgrade`（Alertmanager を足す）は動いた。Prometheus の Pod は作り直されず、`activeAlertmanagers` が 1 つ出た
- 消した会話の `messageId` で送ると `-32004 request_id belongs to a deleted Session` になった。kagent は、会話（とエージェント）を消しても `messageId` を覚えている。記事では 2-2 を `MSG_ID="manual-$(date +%Y%m%d%H%M%S)"`、4 章の `startsAt` を今の時刻（`FAKE_AT`）に変えた
- 偽のアラート：27 回のツール呼び出しで、1 回目と同じく「誤検知の可能性が高い」。送り直しは `TASK_STATE_COMPLETED`、`a2a error` は出なかった（判定の修正が効いた）
- 本物のアラート：カナリア 07:14:24 → pending 07:18:12 → firing 07:19:12（約 4 分 50 秒）。18 回のツール呼び出しで、主因をカナリアと特定。数字 3 つが全桁一致。loadgen の間違いは今回も出た。リリースを止める条件は正しく書いた
- 発火が続いても `received` は 1 回だけ。解消は届かなかった。後片付けの `helm upgrade` で Prometheus は再起動せず、会話 3 件が消えた

## このあとの候補

- 承認付きで戻させる：sre-agent に、`requireApproval: true` を付けた変更用のツール（例：`k8s_delete_resource`）を渡す。承認は UI でしかできないので、2-3 で「bridge が作った会話が UI に見える」ことが前提になる
- 解消（resolved）も送り、エージェントに「直ったか」を確かめさせる
- 呼び出しの回数を絞る：同じアラートで何度も呼ばないよう、bridge で一定時間は無視する
