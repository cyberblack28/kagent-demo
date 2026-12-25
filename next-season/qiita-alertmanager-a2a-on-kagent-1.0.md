# kagent with OCI Generative AI on OKE（SRE 編：Alertmanager と A2A で、アラートから始まるエージェントのループを作る）

## はじめに

[Prometheus 編](https://qiita.com/cyberblack28/items/286d6c860c4ae1472c00)では、SRE エージェント（sre-agent）に、エラーバジェットの残りや障害の原因を**人がチャットで聞いて**調べさせました。

ただ、実際の障害対応は、たいてい**アラート**から始まります。アラートが鳴ったら、人が気づいて、チャットを開いて、エージェントに聞く。これでは、エージェントが動き出すのは人が気づいてからになります。

そこで今回は、**アラートが発火したら、エージェントが自分で調べ始める**ようにします。

- Prometheus のアラートを、Alertmanager の webhook で受ける
- 小さな中継役（bridge）が、kagent の **A2A** で sre-agent を呼ぶ
- sre-agent が実測して原因を調べ、人は kagent の UI で報告を読む

:::note warn
**この記事で作るのは、ループの「入口」までです**

エージェントの自動化は、次のようなループで語られることがあります。

```text
検知 → 調査 → 報告 → 判断・対応 → 回復の確認 → （また検知へ）
```

この記事で自動にするのは、**検知 → 調査 → 報告**までです。
- エージェントには**読み取り用のツールだけ**を渡します。原因を直すのも、直ったかを確かめるのも人です。
- ループを最後まで自動で回す（エージェントが直し、回復を確かめる）ところまでは、やっていません。

「アラートをきっかけに、人が呼ばなくてもエージェントが動き出す」ところを作って確かめる記事として読んでください。
:::

先に結論を書くと、

- 本物のアラートで、**発火から約 2 分で、エージェントの報告がそろいました**。人は何も操作していません
- 報告の数字は、同じ時刻で測り直した値と**全桁一致**し、原因（悪いカナリアリリース）も特定しました。2 回試して、2 回ともです
- 偽のアラートを送ると、「**Prometheus ではアラートが発火していない。誤作動を疑う**」と答えました
- 一方で、**原因でないものを候補に挙げる**（2 回とも）、**リリースを止める条件を逆に書く**（1 回目だけ）といった間違いも混ざりました。報告は人が確かめる前提です

環境は「[kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)」で作り、[Prometheus 編](https://qiita.com/cyberblack28/items/286d6c860c4ae1472c00)の SRE エージェントを、そのまま使います。

### 環境

| 項目 | 内容 |
|---|---|
| OKE | Kubernetes 1.37.1、VCN ネイティブの Pod ネットワーク |
| kagent / Agent Substrate | v1.0.0 / v1.0.0 |
| kagent-tools | 0.3.0（kagent に同梱） |
| モデル | OCI Generative AI、`openai.gpt-oss-120b` |
| 監視 | kube-prometheus-stack 96.2.1（Prometheus と Alertmanager v0.35.1） |
| 中継役（bridge） | Python 3.13（標準ライブラリだけ） |
| 題材のアプリ | podinfo 7.0.0 |
| 作業環境 | 作業用 VM（Ubuntu 24.04、OKE と同じ VCN）と、kagent の UI を開くブラウザ |

:::note warn
この記事は 2026年12月18日時点の動作確認です。
LLM の答えは毎回変わり、使うモデルによっても、ツールの呼び方や報告の正確さが変わります。この記事の結果は、`openai.gpt-oss-120b` で試した一例として読んでください。
:::

---

## なぜ bridge が必要か

kagent 1.0 には、エージェントを動かすきっかけとして、**決まった時刻に動かす Schedules** があります。一方で、**外からのイベント（webhook）で動かす仕組みは、まだありません**（[kagent-dev/kagent#2185](https://github.com/kagent-dev/kagent/issues/2185) で提案されています）。

そこで、外から呼べる **A2A**（Agent2Agent）を使います。kagent 1.0 のエージェントは、A2A のサーバーとして呼び出せます。

Alertmanager の webhook は、決まった形の JSON を POST するだけなので、そのままでは A2A を呼べません。間に小さな **bridge** を置いて、形を変えます。

```text
PrometheusRule（バーンレート 2 超が 1 分続いたら発火）
  → Prometheus
  → Alertmanager（webhook）
  → am-a2a-bridge（今回作る中継役）
  → kagent の A2A（POST /agents/kagent/sre-agent）
  → sre-agent が実測して報告する（読み取り用のツールだけ）
  → 人が kagent の UI で報告を読む
```

kagent 1.0 の A2A の呼び方は、次のとおりです（kagent v1.0.0 のドキュメントとソースで確認しました）。

| 項目 | 内容 |
|---|---|
| 呼び出し先 | `POST http://kagent-controller.kagent.svc.cluster.local:8083/agents/<namespace>/<name>` |
| エージェントの情報（カード） | `GET .../agents/<namespace>/<name>/.well-known/agent-card.json` |
| 必須のヘッダー | `A2A-Version: 1.0` |
| メソッド | JSON-RPC の `SendMessage` |
| 会話 | 同じ `messageId` の最初のメッセージを送り直すと、**新しい会話は作られず、前の結果が返る** |
| 答えを待たない | `params.configuration.returnImmediately: true` |

最後の 2 つがポイントです。

- Alertmanager は、同じアラートを送り直すことがあります。`messageId` をアラートごとに決まる値にしておけば、**同じアラートで会話が増えません**。
- エージェントの調査には数分かかります。答えを待たずに戻れば、bridge は次の通知をすぐ受けられます。答えは UI で読みます。

---

## 全体の流れ

| # | やること |
|---|---|
| 0 | 前提を確認する |
| 1 | Alertmanager を有効にする |
| 2 | 手で A2A を呼んでみる |
| 3 | bridge を作る |
| 4 | 偽のアラートで試す |
| 5 | 本物のアラートで通す |
| 6 | 報告を確かめる |
| 7 | 後片付け |

:::note info
**コマンドの実行について**
- コードブロックは、**1つずつ**貼り付けて実行し、結果を確認してから次に進んでください。
- 5 章と 6 章は、続けて進めてください（20 分ほどかかります）。
:::

---

## 0. 前提を確認する

[Prometheus 編](https://qiita.com/cyberblack28/items/286d6c860c4ae1472c00)の 1〜4 章が済んでいる状態から始めます（Prometheus、podinfo と負荷、SLO のルール、sre-agent）。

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

`kps`、`sre-agent`（Ready が `True`）、`podinfo` と `loadgen` があれば OK です。Prometheus 編で作った `kps-values.yaml` も使います。

```bash
ls kps-values.yaml
```

A2A の呼び出し先になる、kagent の API の Service を確かめます。

```bash
kubectl -n kagent get svc kagent-controller
```

`8083` 番が出れば OK です。

:::note warn
kagent の API（8083 番）には認証がありません。**クラスタの外には出さないでください。** この記事でも、クラスタの中からだけ呼びます。
:::

---

## 1. Alertmanager を有効にする

Prometheus 編では Alertmanager を入れていないので、有効にします。

通知先は、3 章で作る bridge です。今回のアラート `PodinfoErrorBudgetBurnFast` だけを bridge に送り、ほかのアラート（常に鳴っている `Watchdog` など）は捨てます。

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

| 設定 | 意味 |
|---|---|
| `group_wait: 30s` | 発火してから、30 秒待って送る |
| `repeat_interval: 4h` | 発火が続いても、同じアラートは 4 時間送り直さない |
| `send_resolved: false` | 解消したときは送らない（今回は発火だけをきっかけにする） |

OKE の CRI-O は短いイメージ名を受け付けないので、入れる前にイメージ名を確認します。

```bash
helm template kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml -f kps-am-values.yaml | grep -E '^\s+image:' | sed -E 's/^\s+image:\s*//; s/"//g' | sort -u
```

`quay.io/prometheus/alertmanager:v0.35.1-distroless` を含め、すべてレジストリから始まっていれば大丈夫です。

2 つの values を指定して、`helm upgrade` します。

```bash
helm upgrade kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml -f kps-am-values.yaml --wait --timeout 15m
```

:::note info
Prometheus 編の環境を消していた場合は、`helm upgrade` の代わりに、2 つの values で新しく入れます。そのあと、Prometheus 編の 1 章の port-forward と、2〜4 章（podinfo と負荷、SLO のルール、sre-agent）を進めてください。

```bash
helm install kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability --create-namespace -f kps-values.yaml -f kps-am-values.yaml --wait --timeout 15m
```
:::

```bash
kubectl -n observability get pods
```

`alertmanager-kps-alertmanager-0` が `2/2 Running` になれば OK です。Prometheus の Pod は作り直されないので（AGE がほかの Pod と同じまま）、それまでのデータも残ります。

Prometheus が Alertmanager を見つけたかを確かめます。port-forward が止まっていたら、動かし直します。

```bash
curl -s http://127.0.0.1:9090/-/ready || (kubectl -n observability port-forward svc/kps-prometheus 9090:9090 > ~/kagent-oke/prom-pf.log 2>&1 &)
```

```bash
curl -s http://127.0.0.1:9090/api/v1/alertmanagers | jq '.data.activeAlertmanagers'
```

`http://<Pod の IP>:9093/api/v2/alerts` が 1 つ出れば OK です。

---

## 2. 手で A2A を呼んでみる

bridge を作る前に、A2A の呼び方が合っているかを、一時的な Pod から確かめます。

### 2-1. エージェントのカードを読む

```bash
kubectl -n observability run a2a-card --rm -i --quiet --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s -H 'A2A-Version: 1.0' http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent/.well-known/agent-card.json | jq '{name, description}'
```

`"name": "sre_agent"` が返れば、A2A でつながっています（名前は `_` 区切りになります）。

:::note info
`warning: couldn't attach to pod ... falling back to streaming logs` と出ることがあります。Pod がすぐ終わるために出るもので、結果は取れています。
:::

### 2-2. メッセージを送る

答えが返るまで待つ形で、短い質問を送ります。

メッセージの ID（`messageId`）は、送るたびに新しくする必要があります。kagent は、**会話を消したあとも、使った `messageId` を覚えています**。消した会話の `messageId` で送ると、`request_id belongs to a deleted Session` というエラーになります。ここでは、時刻から ID を作ります。

```bash
MSG_ID="manual-$(date +%Y%m%d%H%M%S)"
```

返ってくるまで 1〜2 分かかります。

```bash
kubectl -n observability run a2a-send --rm -i --quiet --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s -X POST http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent -H 'Content-Type: application/json' -H 'A2A-Version: 1.0' --data-binary @- > a2a-send.json <<EOF
{
  "jsonrpc": "2.0",
  "id": "manual-1",
  "method": "SendMessage",
  "params": {
    "message": {
      "messageId": "${MSG_ID}",
      "role": "ROLE_USER",
      "parts": [{"text": "podinfo のエラーバジェットの残りとバーンレートを、実測して短く教えてください。"}]
    }
  }
}
EOF
```

エラーになっていないか、返ってきた形を見ます。

```bash
jq 'if .error then .error else (.result | keys) end' a2a-send.json
```

```console
[
  "task"
]
```

会話の ID（`contextId`）と、答えの文を見ます。

```bash
jq -r '.. | .contextId? // empty' a2a-send.json | sort -u
```

```bash
jq -r '.. | .text? // empty' a2a-send.json | tail -20
```

`contextId` が 1 つ出て、エラーバジェットの残り（100%）とバーンレート（0）の答えが入っていれば OK です。最後に、自分が送った質問文も出ます。

### 2-3. UI で会話を見る

kagent の UI で、Agents → `sre-agent` を開きます。左の CHATS に、いま A2A で送った質問の会話が出ます。

ツールの呼び出しと答えも、UI で普通にチャットしたときと同じように読めます。A2A で `X-User-Id` ヘッダーを付けないと、会話は `admin@kagent.dev` のものとして作られ、UI の利用者と同じ扱いになるためです。

**bridge が作る会話も、ここで読めます。**

### 2-4. 同じ messageId で送り直す

2-2 の送るコマンドを、`MSG_ID` を変えずに、もう一度実行します。そのあと、`contextId` を見ます。

```bash
jq -r '.. | .contextId? // empty' a2a-send.json | sort -u
```

1 回目と同じ `contextId` が返り、状態は `TASK_STATE_COMPLETED` のままです。**新しい会話は作られず、エージェントも動き直しません。** bridge は、この動きを使って、同じアラートで会話が増えないようにします。

---

## 3. bridge を作る

Alertmanager の webhook を受けて、発火中（`firing`）のアラートごとに、sre-agent へ `SendMessage` を送ります。

- Python の**標準ライブラリだけ**で書き、イメージは公式の `python` をそのまま使います（ビルドしません）
- Alertmanager には、すぐ 200 を返します。A2A の呼び出しは別のスレッドで行います
- `returnImmediately: true` で送り、エージェントの答えは待ちません
- `messageId` は、アラートの `fingerprint` と `startsAt` から作ります。同じアラートの送り直しで、会話が増えないようにするためです
- エージェントには「**クラスタは変更せず**、推奨する対応を書いてください」と頼みます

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

:::note info
エラーかどうかは、JSON-RPC の**一番外側の `error`** だけで判断しています。返ってくる task には、エージェントの途中経過（失敗したツール呼び出しなど）も入るため、文のどこかに `error` という文字があるかで判断すると、成功していてもエラーと誤って記録してしまいます。
:::

コードを ConfigMap にして、公式の `python` イメージで動かします。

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

```console
listening on :8080, a2a = http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent
```

:::note warn
bridge の Service は、クラスタの中だけに置きます。クラスタの中の Pod なら誰でも `/alert` に POST でき、エージェントを動かせます（Alertmanager からの通知かどうかは確かめていません）。検証用のクラスタで試してください。
:::

---

## 4. 偽のアラートで試す

Alertmanager が送ってくるのと同じ形の JSON を、手で bridge に送ります。いまはエラーが出ていないので、**アラートの内容と、実際の状態が食い違っています**。エージェントがそれに気づくかも見ます。

bridge は `fingerprint` と `startsAt` から `messageId` を作るので、2-2 と同じ理由で、`startsAt` は今の時刻にします。

```bash
FAKE_AT=$(date -u +%Y-%m-%dT%H:%M:%SZ)
```

```bash
kubectl -n observability run am-fake --rm -i --quiet --restart=Never --image=docker.io/curlimages/curl:8.10.1 -- curl -s -o /dev/null -w '%{http_code}\n' -X POST http://am-a2a-bridge.observability.svc.cluster.local:8080/alert -H 'Content-Type: application/json' --data-binary @- <<EOF
{
  "version": "4",
  "status": "firing",
  "receiver": "kagent-sre-agent",
  "alerts": [
    {
      "status": "firing",
      "labels": { "alertname": "PodinfoErrorBudgetBurnFast", "severity": "page" },
      "annotations": { "summary": "podinfo is burning its error budget fast" },
      "startsAt": "${FAKE_AT}",
      "fingerprint": "fake0001"
    }
  ]
}
EOF
```

`200` が返れば、bridge が受け取っています。ログを見ます。

```bash
kubectl -n observability logs deploy/am-a2a-bridge --tail=20
```

```console
listening on :8080, a2a = http://kagent-controller.kagent.svc.cluster.local:8083/agents/kagent/sre-agent
received firing alerts= 1 firing= 1
send am-fake000120261218T000000Z PodinfoErrorBudgetBurnFast
sent am-fake000120261218T000000Z contextId= ['01a28709-67f6-7927-bbe5-646dd1d5633e'] state= ['TASK_STATE_SUBMITTED']
```

`am-` のあとの ID と `contextId` は、実行するたびに変わります。`TASK_STATE_SUBMITTED` は「受け付けて、これから動く」という状態です。エージェントの答えを待たずに、すぐ戻っています。

UI の CHATS に、「Alertmanager からアラートが届きました」で始まる会話ができます。エージェントは、Prometheus の値と推移、アラートの状態、Deployment、Pod、イベントを調べ（ツールの呼び出しは、2 回試して 13 回と 27 回）、2 回とも次のように結論づけました。

- エラーバジェットは 100% 残っていて、バーンレートは 0
- **Prometheus では、このアラートは発火していない**
- アラートの誤作動を疑い、ルールとデータの集め方を点検することを勧める

偽のアラートであることを、実測から見抜いた形です。

`FAKE_AT` を変えずに、**`am-fake` のコマンド（アラートを送る方）を、もう一度実行します**。`200` が返ったら、ログを見ます。

```bash
kubectl -n observability logs deploy/am-a2a-bridge --tail=20
```

```console
received firing alerts= 1 firing= 1
send am-fake000120261218T000000Z PodinfoErrorBudgetBurnFast
sent am-fake000120261218T000000Z contextId= ['01a28709-67f6-7927-bbe5-646dd1d5633e'] state= ['TASK_STATE_COMPLETED']
```

2 回目も同じ `contextId` で、状態は `TASK_STATE_COMPLETED` です。終わったタスクがそのまま返っただけで、**会話は増えず、エージェントも動き直していません**。

---

## 5. 本物のアラートで通す

Prometheus 編の 6 章と同じ、ときどき 500 を返すカナリアを出して、本物のアラートを起こします。

**別の SSH** を開いて、bridge のログを流しておきます。

```bash
kubectl -n observability logs deploy/am-a2a-bridge -f
```

元の SSH に戻り、カナリアを出します。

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

作った時刻を控えます。

```bash
kubectl -n sre-demo get deploy podinfo-canary -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
```

2〜3 分おきに、アラートの状態とバーンレートを見ます。

```bash
curl -s http://127.0.0.1:9090/api/v1/alerts | jq -c '.data.alerts[] | select(.labels.alertname=="PodinfoErrorBudgetBurnFast") | {state, activeAt, value}'
```

```bash
curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=slo:podinfo_burn_rate:5m' | jq -c '.data.result[].value'
```

バーンレートが 2 を超えると `pending` になり、1 分続くと `firing` になります。`firing` になると、流しておいた bridge のログに、次のように出ます。

```console
received firing alerts= 1 firing= 1
send am-9018069f64c8589e20261218T025645902Z PodinfoErrorBudgetBurnFast
sent am-9018069f64c8589e20261218T025645902Z contextId= ['01a28715-16a3-71f1-80de-351ad6946c4d'] state= ['TASK_STATE_SUBMITTED']
```

偽のアラートとは `fingerprint` と `startsAt` が違うので、`messageId` も違い、新しい会話ができています。

今回の時刻は、次のとおりでした（UTC）。

| できごと | 時刻 |
|---|---|
| カナリアを作った | 02:51:48 |
| `pending` になった（Prometheus の `activeAt`） | 02:55:45 |
| `firing` になった（Alertmanager に届いた `startsAt`） | 02:56:45 |
| エージェントが最初に値を取った | 02:57:27 |
| エージェントが最後に値を取った | 02:58:21 |

カナリアを出してから発火まで約 5 分、**発火から報告がそろうまで約 2 分**でした（もう一度試したときも、発火まで約 4 分 50 秒でした）。発火までに時間がかかるのは、バーンレートを 5 分間の平均で計算しているためです。

UI で sre-agent を開くと、bridge が送った文から始まる会話ができています。人が打った文ではありません。

![bridge が送った文から始まる会話](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/am-a2a-conversation-top.png)

:::note info
UI の左の CHATS が表示されていないときは、左上のアイコンで開けます。
:::

---

## 6. 報告を確かめる

### 6-1. 報告の中身

エージェントは 26 回ツールを呼び、Prometheus の値と推移、Deployment、Pod とそのログ、イベントを調べました。報告の前半です。

![エージェントの報告（数字と原因の候補）](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/am-a2a-report-1.png)

後半のまとめと、推奨する対応です。

![エージェントの報告（まとめと推奨する対応）](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/am-a2a-report-2.png)

| 項目 | 報告 |
|---|---|
| エラーバジェットの残り | 0.4522（45%） |
| バーンレート（5 分 / 1 時間） | 3.13 / 0.55 |
| エラー率（5 分） | 2.86% |
| 悪くなり始めた時刻 | 02:53:10 ごろ |
| 原因 | `podinfo-canary`（02:51:48 に作成）の `--random-error` が最も有力 |
| 推奨する対応 | カナリアを 0 にする、バーンレートが 1 を下回るまでリリースを止める |

カナリアのログにはエラーが出ていないことにも触れ、「`--random-error` は、ログを出さずに 500 を返すことがある」と補っていました。対策のコマンドは示しましたが、**クラスタは変えていません**。

### 6-2. 数字を実測と照らし合わせる

報告の数字が正しいかを、**エージェントが値を取ったのと同じ時刻**で測り直します。Prometheus の API に `time=` を付けると、その時刻の値が取れます。時刻（Unix 時刻）は、報告に添えられていたものです。

```bash
for q in "slo:podinfo_error_budget_remaining:ratio 1797562647" "slo:podinfo_burn_rate:5m 1797562650" "slo:podinfo_burn_rate:1h 1797562651" "sli:podinfo_errors:ratio_rate5m 1797562701"; do set -- $q; echo "== $1"; curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$1" --data-urlencode "time=$2" | jq -c '.data.result[].value'; done
```

```console
== slo:podinfo_error_budget_remaining:ratio
[1797562647,"0.4522130556827666"]
== slo:podinfo_burn_rate:5m
[1797562650,"3.1265078999842792"]
== slo:podinfo_burn_rate:1h
[1797562651,"0.5477869443172335"]
== sli:podinfo_errors:ratio_rate5m
[1797562701,"0.028646814926498305"]
```

4 つとも、報告の数字と**全桁一致**しました。もう一度試したときも、報告にあった 3 つの値（エラーバジェットの残り 2 つと、バーンレート）が全桁一致しました。エージェントは、数字を推測で書かず、実際に取った値を報告しています。

:::note info
自分で試すときは、時刻を報告に書かれている Unix 時刻に置き換えてください。
:::

### 6-3. 間違えたところ

数字と原因は正しかった一方で、次の間違いが混ざりました。同じ手順をもう一度試したときの結果も、並べておきます。

| 間違い | 正しくは | もう一度試したとき |
|---|---|---|
| 負荷をかけているだけの `loadgen` も原因の候補に挙げ、「リクエストを減らす」案を出した | `loadgen` は Prometheus 編で用意した、一定の負荷です。減らしてもエラー率は変わらず、症状が見えにくくなるだけです | **同じ間違い**をした（「主因はカナリア」と順位はつけた） |
| 結論で「エラーバジェットが 25% 以下になるまで、次のリリースを保留」と書いた | 逆です。Prometheus 編のポリシーでは、**25% を下回ったら**急ぎでないリリースを止めます | 正しく書いた（残り 44% なので凍結は必須ではない、ただしバーンレートが高いので保留が安全） |

同じ間違いが毎回出るとは限らず、毎回出る間違いもあります。ほかにも、時刻の指定（`now-1h` など）を誤ってツールが失敗したり、時刻の変換に `bash` を何度も使ったりと、遠回りもありました。

報告の数字は正しくても、**判断の部分は人が確かめる**必要があります。読み取り用のツールだけを渡しているので、間違った案が出ても、クラスタが勝手に変更されることはありません。

### 6-4. 発火が続いても、会話は増えない

カナリアはまだ消さずに、発火から 10 分以上たってから、bridge のログとアラートを見ます。

```bash
kubectl -n observability logs deploy/am-a2a-bridge
```

```bash
curl -s http://127.0.0.1:9090/api/v1/alerts | jq -c '.data.alerts[] | select(.labels.alertname=="PodinfoErrorBudgetBurnFast") | {state, activeAt}'
```

アラートは `firing` のままですが、bridge の `received` は 1 回だけでした。Alertmanager は、`repeat_interval`（4 時間）の間は、同じアラートを送り直しません。UI の CHATS でも、「Alertmanager から…」で始まる会話は、偽のアラートと本物のアラートの 2 つだけです（一番下は、2 章で手で送った会話です）。

![CHATS に並んだ、アラートから始まった会話](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/am-a2a-chats.png)

### 6-5. カナリアを取り下げる

エージェントの推奨を見て、**人が**カナリアを取り下げます。

```bash
kubectl -n sre-demo delete deploy podinfo-canary
```

5 分ほど待って、アラートが消えたかを見ます。何も出なければ解消しています。

```bash
curl -s http://127.0.0.1:9090/api/v1/alerts | jq -c '.data.alerts[] | select(.labels.alertname=="PodinfoErrorBudgetBurnFast") | {state, activeAt}'
```

```bash
kubectl -n observability logs deploy/am-a2a-bridge
```

`send_resolved: false` にしているので、解消しても bridge には何も届きません。ログは `received` が 1 回のままです。**直ったかを確かめるのも、今回は人です。**

---

## 7. 後片付け

bridge を消します。

```bash
kubectl -n observability delete deploy,svc,configmap am-a2a-bridge
```

Alertmanager を無効に戻します（Prometheus 編の状態に戻ります）。

```bash
helm upgrade kps prometheus-community/kube-prometheus-stack --version "${KPS_VERSION}" -n observability -f kps-values.yaml --wait --timeout 15m
```

```bash
kubectl -n observability get pods
```

`alertmanager-kps-alertmanager-0` がなくなっていれば OK です。Prometheus の Pod は再起動しません。

A2A と bridge で作った会話は、Agent を消しても残ります。会話を消したい場合は、次のコマンドで消します。

```bash
kagent agent session list -o json | jq -r '.sessions[] | select(.agent.ref.namespace == "kagent" and .agent.ref.name == "sre-agent") | .id' | xargs -r -n1 kagent agent session delete
```

Prometheus 編の環境ごと消す場合は、[Prometheus 編](https://qiita.com/cyberblack28/items/286d6c860c4ae1472c00)の 11 章を見てください。

---

## おわりに

Alertmanager の webhook と kagent 1.0 の A2A をつないで、**アラートが発火したら、エージェントが自分で調べ始める**形を作ってみました。

やってみてわかったのは、次の 3 つです。

- **A2A があれば、きっかけは何でもよい**。kagent 1.0 には webhook のトリガーがまだありませんが、100 行ほどの bridge で、アラートをエージェントへの依頼に変えられた
- **同じ依頼を何度も送っても大丈夫な作りにする**。`messageId` をアラートごとに決めておけば、送り直しで会話が増えない
- **自動で動き出しても、報告を確かめるのは人**。数字は全桁一致したが、原因の候補や判断には間違いが混ざった

はじめに書いたとおり、今回作ったのは、ループの**入口**までです。

```text
検知 → 調査 → 報告 → 判断・対応 → 回復の確認
└──── 今回、自動にした ────┘   └──── 人 ────┘
```

ループを閉じるには、次のような段階が考えられます。

- **直す**：変更するツールに `requireApproval` を付けて渡し、承認付きで直させる（[Argo Rollouts 編](https://qiita.com/cyberblack28/items/0542af01e8ae5dc93abd)の仕組みです。承認は UI でしかできませんが、bridge が作った会話も UI で開けます）
- **直ったかを確かめる**：`send_resolved: true` にして、解消の通知でもエージェントを呼び、回復を実測させる
- **呼びすぎない**：アラートが多いときに、同じ種類のアラートでは一定時間呼ばないようにする

どこまでをエージェントに任せ、どこで人が確かめるか。ループを広げるほど、その線引きが大事になりそうです。

---

## 参考

- [kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)
- [kagent 公式ドキュメント](https://kagent.dev/docs/kagent/latest/)
- [kagent（GitHub）](https://github.com/kagent-dev/kagent)
- [kagent-dev/kagent#2185（webhook トリガーの提案）](https://github.com/kagent-dev/kagent/issues/2185)
- [A2A Protocol](https://a2a-protocol.org/)
- [Alertmanager の設定（webhook_config）](https://prometheus.io/docs/alerting/latest/configuration/#webhook_config)
- [kube-prometheus-stack（GitHub）](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [podinfo（GitHub）](https://github.com/stefanprodan/podinfo)
- [Site Reliability Workbook：Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
