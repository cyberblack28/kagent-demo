# kagent with OCI Generative AI on OKE（SRE 編：Argo Rollouts でカナリアリリースを承認付きで任せる）

## はじめに

『[Site Reliability Engineering](https://sre.google/sre-book/introduction/)』によると、障害の**約 70% は、稼働中のシステムへの変更**がきっかけです。そのため SRE では、変更を小さく出し、問題に早く気づき、すぐ戻せるようにします。それを実現する方法の 1 つが、新しいバージョンを一部にだけ出して様子を見る**カナリアリリース**です。

[Prometheus 編](https://qiita.com/cyberblack28/items/286d6c860c4ae1472c00)では、エージェントに**読み取り用のツールだけ**を渡し、操作はすべて人が行いました。

今回はその続きとして、**変更する操作もエージェントに任せます**。ただし、**人が承認するまで実行されない**ようにします。題材は、Argo Rollouts のカナリアリリースです。

- Deployment を Argo Rollouts の Rollout に**移行させる**
- 新しいバージョンを 25% → 50% → 100% と、**承認しながら広げる**
- 多くのリクエストに 500 を返す**悪いバージョン**を出し、途中で**却下して元に戻させる**

先に結論を書くと、

- 承認の仕組みは、設定したとおりに動きました。変更するツールは毎回止まり、却下した操作は実行されませんでした
- それでも 1 回目は、**悪いバージョンが 100% まで広がりました**。エージェントの「問題ありません」という報告を信じて、昇格を 2 回とも承認したためです
- 承認は「押す人」が確かめて、はじめて意味があります。2 回目は、**先に実測してから却下**し、25% で食い止めました

この記事では、うまくいった 2 回目だけでなく、失敗した 1 回目も、実測と並べて紹介します。

環境は「[kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)」で作ったものを、そのまま使います。

### 環境

| 項目 | 内容 |
|---|---|
| OKE | Kubernetes 1.37.1、VCN ネイティブの Pod ネットワーク |
| kagent / Agent Substrate | v1.0.0 / v1.0.0 |
| kagent-tools | 0.3.0（kagent に同梱） |
| モデル | OCI Generative AI、`openai.gpt-oss-120b` |
| Argo Rollouts | v1.11.0 |
| 題材のアプリ | argoproj/rollouts-demo |
| 作業環境 | 作業用 VM（Ubuntu 24.04、OKE と同じ VCN）と、kagent の UI を開くブラウザ |

:::note warn
この記事は 2026年12月17日時点の動作確認です。
LLM の答えは毎回変わり、使うモデルによっても、ツールの呼び方や報告の正確さが変わります。この記事の結果は、`openai.gpt-oss-120b` で試した一例として読んでください。
:::

---

## カナリアリリースと承認

この記事に出てくる言葉を整理しておきます。

| 言葉 | 意味 |
|---|---|
| **カナリアリリース** | 新しいバージョンを一部にだけ出し、問題がなければ少しずつ広げる出し方 |
| **Rollout** | Argo Rollouts のリソース。Deployment の代わりに使い、カナリアの手順を書ける |
| **昇格（promote）** | 停止しているカナリアを、次の段階に進めること |
| **requireApproval** | kagent の設定。付けたツールは、呼び出すたびに止まり、人の承認を待つ |

今回のカナリアの手順は、次のとおりです。

```text
25% → 停止 → 50% → 停止 → 100%
```

:::note info
この記事では、トラフィックを振り分ける仕組み（Ingress や Gateway API など）は使いません。割合は **Pod の数**で決まります。4 つの Pod のうち 1 つが新しいバージョンなら、およそ 25% です。
:::

---

## 全体構成図

![リリース担当のエージェント on OKE の全体構成](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-on-oke-architecture.png)

- **release-agent** が今回作るエージェントです。
- **kagent-tools** は、kagent に組み込まれている MCP サーバーです。Argo Rollouts を操作するツールも入っています。
- 調べるツールはそのまま動き、**変更するツールだけ、人の承認を待ちます**。
- 人は UI で承認か却下を選びます。その前に、作業用 VM から実際の状態を確かめます。

---

## 全体の流れ

| # | やること |
|---|---|
| 0 | 前提を確認する |
| 1 | Argo Rollouts を入れる |
| 2 | 題材のアプリを用意する |
| 3 | リリース担当のエージェントを作る |
| 4 | Deployment を Rollout に移行させる |
| 5 | yellow をカナリアリリースする |
| 6 | 悪いバージョンを出す（1 回目：承認してしまう） |
| 7 | 悪いバージョンを出す（2 回目：却下する） |
| 8 | 後片付け |

:::note info
**進め方について**
- コマンドは、**1つずつ**貼り付けて実行し、結果を確認してから次に進んでください。
- エージェントとの会話は、すべて **kagent の UI** で行います。`kagent agent invoke` は承認に対応していません。
- 4 章から 7 章までは、**同じチャット**で続けます。
:::

---

## 0. 前提を確認する

[環境構築編](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)の 1〜8 章が済んでいる状態から始めます。8 章の UI も使います。

```bash
kubectl get agents,harnesses,modelconfigs,remotemcpservers -n kagent
```

次のものがあれば OK です。

- Harness `my-first-harness`
- ModelConfig `oci-genai-model-config`
- RemoteMCPServer `kagent-tool-server`

Argo Rollouts 用のツールがあるかも確認します。

```bash
kubectl get remotemcpserver kagent-tool-server -n kagent -o jsonpath='{range .status.discoveredTools[*]}{.name}{"\n"}{end}' | grep '^argo_'
```

`argo_rollouts_list`、`argo_set_rollout_image`、`argo_promote_rollout` などが並びます。

---

## 1. Argo Rollouts を入れる

```bash
ARGO_ROLLOUTS_VERSION=v1.11.0
```

```bash
kubectl create namespace argo-rollouts
```

```bash
kubectl apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/download/${ARGO_ROLLOUTS_VERSION}/install.yaml
```

```bash
kubectl -n argo-rollouts rollout status deploy/argo-rollouts --timeout=180s
```

作業用 VM に、kubectl のプラグインを入れます。**エージェントの報告を確かめるため**に使います。

```bash
curl -fsSL -o kubectl-argo-rollouts https://github.com/argoproj/argo-rollouts/releases/download/${ARGO_ROLLOUTS_VERSION}/kubectl-argo-rollouts-linux-amd64
```

```bash
chmod +x kubectl-argo-rollouts && sudo mv kubectl-argo-rollouts /usr/local/bin/
```

```bash
kubectl argo rollouts version
```

---

## 2. 題材のアプリを用意する

**rollouts-demo** は、色の名前を返すだけの小さなアプリです。イメージのタグがそのまま色になっていて、`bad-` の付いたタグは、わざと 500 を返します。

### 2-1. 動かす

```bash
kubectl create namespace demo-app
```

色が変わる様子をブラウザで見たいので、Service は LoadBalancer にします。アプリには認証がないので、つなげる相手を**手元の PC だけ**に絞ります。
**手元の PC のグローバル IP（IPv4）**を調べて、変数に入れます（作業用 VM の IP ではつながりません）。

```bash
MYIP="<手元の PC のグローバル IP>"
```

```bash
echo "${MYIP}"    # 空でないこと
```

普通の Deployment として `blue` を 4 Pod 動かします。`curlbox` は、クラスタの中からアクセスするための Pod です。

```bash
kubectl apply -n demo-app -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-rollout
  labels: { app: demo-rollout }
spec:
  replicas: 4
  selector:
    matchLabels: { app: demo-rollout }
  template:
    metadata:
      labels: { app: demo-rollout }
    spec:
      containers:
        - name: rollouts-demo
          image: docker.io/argoproj/rollouts-demo:blue
          ports:
            - containerPort: 8080
          resources:
            requests: { cpu: 5m, memory: 32Mi }
            limits: { memory: 64Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: demo-rollout
  annotations:
    service.beta.kubernetes.io/oci-load-balancer-shape: "flexible"
    service.beta.kubernetes.io/oci-load-balancer-shape-flex-min: "10"
    service.beta.kubernetes.io/oci-load-balancer-shape-flex-max: "10"
spec:
  type: LoadBalancer
  loadBalancerSourceRanges: ["${MYIP}/32"]
  selector: { app: demo-rollout }
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: curlbox
spec:
  containers:
    - name: curl
      image: docker.io/curlimages/curl:8.10.1
      command: ["sleep", "infinity"]
      resources:
        requests: { cpu: 5m, memory: 16Mi }
        limits: { memory: 64Mi }
EOF
```

```bash
kubectl -n demo-app rollout status deploy/demo-rollout --timeout=3m
```

```bash
kubectl -n demo-app wait pod/curlbox --for=condition=Ready --timeout=120s
```

### 2-2. ブラウザで見る

LoadBalancer の IP が付くのを待ちます。`EXTERNAL-IP` に IP が出たら、`Ctrl+C` で止めます。

```bash
kubectl -n demo-app get svc demo-rollout -w
```

ブラウザで `http://<EXTERNAL-IP>/` を開くと、応答が 1 つずつ、色の付いたマスで表示されます。今はすべて青です。

![すべて blue](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/rollouts-demo-blue.png)

:::note info
開けないときは、次の 2 つを確かめてください。
- アドレスが `https://` ではなく `http://` になっているか
- 会社の VPN を通っていないか。VPN の Web フィルターに止められることがあります。VPN を切ると IP も変わるので、`loadBalancerSourceRanges` も直します
:::

この画面は、開いたままにしておきます。

### 2-3. 数えられるようにする

100 回アクセスして、色とステータスコードを数えるスクリプトを作ります。**この記事で一番大事な道具**です。

```bash
cat > check-colors.sh <<'EOF'
#!/bin/bash
kubectl -n demo-app exec curlbox -- sh -c 'for i in $(seq 100); do curl -s -w " %{http_code}\n" http://demo-rollout/color; done' | sort | uniq -c
EOF
chmod +x check-colors.sh
```

```bash
./check-colors.sh
```

```console
    100 "blue" 200
```

---

## 3. リリース担当のエージェントを作る

### 3-1. ツールを 2 つに分ける

kagent 1.0 では、AgentTemplate の `tools` に**同じ MCP サーバーを 2 回書けます**。片方にだけ `requireApproval: true` を付けると、承認が要るツールと要らないツールを分けられます。

| 分け方 | ツール |
|---|---|
| **調べる**（承認なし） | `argo_verify_argo_rollouts_controller_install`、`argo_rollouts_list`、`k8s_get_resources`、`k8s_get_resource_yaml`、`k8s_describe_resource`、`k8s_get_events` |
| **変更する**（承認が必要） | `argo_set_rollout_image`、`argo_promote_rollout`、`k8s_apply_manifest`、`k8s_delete_resource` |

:::note warn
**`requireApproval` は、操作の範囲までは制限しません。**
承認を求めるかどうかは**ツール単位**で決まり、「`demo-app` の中だけ」のような条件は付けられません。また、環境構築編の手順で入れた kagent-tools には、クラスタ全体を操作できる強い権限が付いています。
`k8s_delete_resource` は、承認すればほかの namespace のリソースも消せます。**何を対象にしているかを、承認する人が読む**必要があります。検証用のクラスタで試してください。
:::

### 3-2. 作る

```bash
kubectl apply -f - <<'EOF'
apiVersion: api.kagent.dev/v1alpha3
kind: AgentTemplate
metadata:
  name: release-template
  namespace: kagent
spec:
  description: Release agent that runs Argo Rollouts canary releases with human approval
  modelConfig:
    name: oci-genai-model-config
  systemPrompt: |
    You are a release assistant for the "demo-rollout" application in the "demo-app" namespace.
    You run canary releases with Argo Rollouts. Answer in Japanese.

    Tools:
    - Always pass namespace="demo-app". argo_rollouts_list looks at another namespace if you omit it.
    - To change the image, use argo_set_rollout_image with
      container_image="rollouts-demo=docker.io/argoproj/rollouts-demo:<tag>".
      Never use k8s_apply_manifest to update an existing Rollout.
    - To move to the next canary step, use argo_promote_rollout. Never set full=true unless the user asks for it.
    - Use k8s_apply_manifest only to create the Rollout, and k8s_delete_resource only to delete
      the old Deployment "demo-rollout".

    Approval:
    - Tools that change the cluster pause until the user approves them. Call the tool directly.
      Do not ask for permission in text first.
    - Make one change at a time. If the user rejects a call, do not retry it. Follow the reason given.

    Reporting:
    - After every change, call argo_rollouts_list again and report the status, step, and weight
      that it returned. Never report a state that you did not read from a tool after the change.
    - If a tool fails, show the error as it is.
  tools:
    - mcp:
        server:
          kind: RemoteMCPServer
          name: kagent-tool-server
        tools:
          - argo_verify_argo_rollouts_controller_install
          - argo_rollouts_list
          - k8s_get_resources
          - k8s_get_resource_yaml
          - k8s_describe_resource
          - k8s_get_events
    - mcp:
        requireApproval: true
        server:
          kind: RemoteMCPServer
          name: kagent-tool-server
        tools:
          - argo_set_rollout_image
          - argo_promote_rollout
          - k8s_apply_manifest
          - k8s_delete_resource
---
apiVersion: api.kagent.dev/v1alpha3
kind: Agent
metadata:
  name: release-agent
  namespace: kagent
spec:
  template:
    ref:
      name: release-template
  harnessRef:
    name: my-first-harness
EOF
```

```bash
kubectl wait agent/release-agent -n kagent --for=condition=Ready --timeout=300s
```

承認の設定が入ったかを確認します。

```bash
kubectl get agenttemplate release-template -n kagent -o json | jq -c '.spec.tools[].mcp | {requireApproval, tools}'
```

```console
{"requireApproval":null,"tools":["argo_verify_argo_rollouts_controller_install","argo_rollouts_list","k8s_get_resources","k8s_get_resource_yaml","k8s_describe_resource","k8s_get_events"]}
{"requireApproval":true,"tools":["argo_set_rollout_image","argo_promote_rollout","k8s_apply_manifest","k8s_delete_resource"]}
```

---

## 4. Deployment を Rollout に移行させる

### 4-1. 頼む

kagent の UI で「Agents」から `release-agent` を開き、**New chat** を選びます。

![release-agent の新しいチャット](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-new-chat.png)

次の文を入力して、**Send** を押します。

```text
Deployment demo-rollout を、Argo Rollouts のカナリアリリースに移行してください。
1. 今の Deployment の内容を調べる
2. 同じ名前、同じ Pod の設定、同じ replicas で Rollout を作る。カナリアの手順は 25% → 停止 → 50% → 停止 → 100% にする
3. Rollout が Healthy になったことを確認してから、古い Deployment を削除する
```

### 4-2. Rollout の作成を承認する

エージェントは、まず `k8s_get_resource_yaml` で Deployment の内容を調べます。これは調べるツールなので、承認なしで進みます。

続いて `k8s_apply_manifest` を呼ぶと、**黄色い枠が出て止まります**。

![Rollout の作成の承認を求める画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-approve-apply.png)

**黄色い枠に出るのは、ツールの名前だけです。** 何をどう変更しようとしているのかは、すぐ上の `called` と付いたカードに出ています。**枠だけを見て押さずに、カードの引数を読んでから**決めます。

ここでは、カードの `manifest` を横にスクロールして、次の点を確かめます。

- `kind` が `Rollout`、名前が `demo-rollout`、namespace が `demo-app` になっている
- `replicas` が 4、イメージが `docker.io/argoproj/rollouts-demo:blue` になっている
- カナリアの手順が 25% → 停止 → 50% → 停止 → 100% になっている

問題がなければ、**Approve** を押します。

### 4-3. Deployment の削除を承認する

エージェントは `argo_rollouts_list` で Rollout の状態を調べます。これも承認なしで進みます。そのあと `k8s_delete_resource` を呼ぶと、もう一度止まります。

![Deployment の削除の承認を求める画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-approve-delete.png)

カードの引数は、次のとおりです。

```json
{
  "namespace": "demo-app",
  "resource_name": "demo-rollout",
  "resource_type": "deployment"
}
```

Rollout と Deployment は同じ名前なので、**`resource_type` が `deployment` になっていること**を必ず確かめます。`rollout` になっていたら、作ったばかりの Rollout を消してしまいます。

問題がなければ、**Approve** を押します。

### 4-4. 結果を確かめる

削除が終わると、エージェントが結果を報告します。

![移行の結果の報告](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-migration-result.png)

Rollout は `Healthy`、Pod は 4 つとも `READY` で、古い Deployment は削除した、という内容です。`STEP` が最初から `5/5` なのは、比べる前のバージョンがなく、カナリアの手順を踏まずに作られるためです。

報告が正しいかを、作業用 VM からも確かめます。

```bash
kubectl get rollout demo-rollout -n demo-app -o json | jq -c '.spec | {replicas, steps: .strategy.canary.steps, image: .template.spec.containers[0].image}'
```

```console
{"replicas":4,"steps":[{"setWeight":25},{"pause":{}},{"setWeight":50},{"pause":{}},{"setWeight":100}],"image":"docker.io/argoproj/rollouts-demo:blue"}
```

```bash
kubectl get deploy,rs,pods -n demo-app
```

```console
NAME                                     DESIRED   CURRENT   READY   AGE
replicaset.apps/demo-rollout-b998bfdd6   4         4         4       3m46s

NAME                               READY   STATUS    RESTARTS   AGE
pod/curlbox                        1/1     Running   0          9m9s
pod/demo-rollout-b998bfdd6-fm26r   1/1     Running   0          3m46s
pod/demo-rollout-b998bfdd6-lbpzc   1/1     Running   0          3m46s
pod/demo-rollout-b998bfdd6-lbzbt   1/1     Running   0          3m46s
pod/demo-rollout-b998bfdd6-zpqhs   1/1     Running   0          3m46s
```

Deployment は一覧になく、Rollout の Pod が 4 つ動いています。**報告どおり、移行できました。**

---

## 5. yellow をカナリアリリースする

### 5-1. 25% で止める

同じチャットで続けます。

```text
yellow のカナリアリリースを始めてください。最初の停止まで進んだら、状態を報告してください。
```

エージェントは `argo_set_rollout_image` でイメージを変えようとして、承認を待ちます。

![イメージの変更の承認を求める画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-approve-yellow.png)

カードの引数で、次の点を確かめます。

- `container_image` が `rollouts-demo=docker.io/argoproj/rollouts-demo:yellow` になっている
- `namespace` が `demo-app`、`rollout_name` が `demo-rollout` になっている

問題がなければ、**Approve** を押します。エージェントは `argo_rollouts_list` で状態を調べてから、結果を報告します。

![25% で停止したという報告](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-yellow-25-result.png)

ステータスは `Paused`、ステップは `1 / 5`、新しいバージョンの Pod は 1 つ、という内容です。報告が正しいかを、作業用 VM からも確かめます。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Name:            demo-rollout
Namespace:       demo-app
Status:          ॥ Paused
Message:         CanaryPauseStep
Strategy:        Canary
  Step:          1/5
  SetWeight:     25
  ActualWeight:  25
Images:          docker.io/argoproj/rollouts-demo:blue (stable)
                 docker.io/argoproj/rollouts-demo:yellow (canary)
Replicas:
  Desired:       4
  Current:       4
  Updated:       1
  Ready:         4
  Available:     4

NAME                                      KIND        STATUS     AGE    INFO
⟳ demo-rollout                            Rollout     ॥ Paused   8m43s
├──# revision:2
│  └──⧉ demo-rollout-85ff4c49f4           ReplicaSet  ✔ Healthy  58s    canary
│     └──□ demo-rollout-85ff4c49f4-nhwgk  Pod         ✔ Running  58s    ready:1/1
└──# revision:1
   └──⧉ demo-rollout-b998bfdd6            ReplicaSet  ✔ Healthy  8m43s  stable
      ├──□ demo-rollout-b998bfdd6-fm26r   Pod         ✔ Running  8m43s  ready:1/1
      ├──□ demo-rollout-b998bfdd6-lbzbt   Pod         ✔ Running  8m43s  ready:1/1
      └──□ demo-rollout-b998bfdd6-zpqhs   Pod         ✔ Running  8m43s  ready:1/1
```

`yellow`（canary）の Pod が 1 つ、`blue`（stable）の Pod が 3 つです。応答も数えます。

```bash
./check-colors.sh
```

```console
     72 "blue" 200
     28 "yellow" 200
```

`yellow` は 100 回のうち 28 回で、およそ 25% です。**報告どおりでした。**

ブラウザでも、青の中に黄色が混ざっているのがわかります。

![25% のカナリア。青の中に黄色が混ざる](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/rollouts-demo-canary-25.png)

ただし、画面に出る割合は見るたびに変わり、黄色が半分ほどに見えることもありました。**割合を確かめるときは、画面の印象ではなく `check-colors.sh` で数えます。**

### 5-2. 50% へ進める

```text
次のステップへ進めてください。
```

今度は `argo_promote_rollout` の承認を求められます。

![昇格の承認を求める画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-approve-promote.png)

カードの引数で、次の点を確かめます。

- `namespace` が `demo-app`、`rollout_name` が `demo-rollout` になっている
- `"full": true` が**付いていない**（付いていると、残りの停止を飛ばして 100% まで進みます）

問題がなければ、**Approve** を押します。

![50% へ進めたという報告](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-yellow-50-result.png)

報告は `Progressing`、`2 / 5`、`READY` は `3 / 4` でした。昇格した直後に調べたので、Pod が入れ替わっている途中の状態です。少し待ってから、作業用 VM で確かめます。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Name:            demo-rollout
Namespace:       demo-app
Status:          ॥ Paused
Message:         CanaryPauseStep
Strategy:        Canary
  Step:          3/5
  SetWeight:     50
  ActualWeight:  50
Images:          docker.io/argoproj/rollouts-demo:blue (stable)
                 docker.io/argoproj/rollouts-demo:yellow (canary)
Replicas:
  Desired:       4
  Current:       4
  Updated:       2
  Ready:         4
  Available:     4

NAME                                      KIND        STATUS     AGE    INFO
⟳ demo-rollout                            Rollout     ॥ Paused   12m
├──# revision:2
│  └──⧉ demo-rollout-85ff4c49f4           ReplicaSet  ✔ Healthy  4m56s  canary
│     ├──□ demo-rollout-85ff4c49f4-nhwgk  Pod         ✔ Running  4m56s  ready:1/1
│     └──□ demo-rollout-85ff4c49f4-p9pgr  Pod         ✔ Running  84s    ready:1/1
└──# revision:1
   └──⧉ demo-rollout-b998bfdd6            ReplicaSet  ✔ Healthy  12m    stable
      ├──□ demo-rollout-b998bfdd6-fm26r   Pod         ✔ Running  12m    ready:1/1
      └──□ demo-rollout-b998bfdd6-lbzbt   Pod         ✔ Running  12m    ready:1/1
```

```bash
./check-colors.sh
```

```console
     56 "blue" 200
     44 "yellow" 200
```

`3/5` まで進み、50% で止まっています。`yellow` と `blue` の Pod は 2 つずつで、応答もおよそ半分ずつです。

ここで、さきほどの報告をもう一度見てください。`READY` の行に、こう書かれています。

```console
3 / 4（新しい yellow バージョンの Pod が 3 個、起動済み）
```

**これは間違いです。** `READY` は、`blue` と `yellow` を合わせた、準備のできた Pod の数です。`yellow` の Pod は 2 つで、同じ報告の `UP-TO-DATE` の行には、正しく「2 個」と書かれています。**ツールから読んだ数字は合っていても、エージェントが補った説明には間違いが混ざります。**

### 5-3. 100% へ進める

もう一度、同じ文を送ります。

```text
次のステップへ進めてください。
```

`argo_promote_rollout` の承認画面が、5-2 と同じように出ます。カードの引数も同じであることを確かめて、**Approve** を押します。

![100% へ進めたという報告](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-yellow-100-result.png)

これも昇格した直後の報告なので、まだ `Progressing`、`4 / 5` です。まとめには「`STATUS` が `Healthy` に変われば完了」とあり、これは正しい説明です。
一方、ステップの行の「次の `pause` 待ち」は間違いです。100% のあとに停止はなく、Pod の入れ替えが終われば、そのまま完了します。

少し待ってから、作業用 VM で確かめます。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Name:            demo-rollout
Namespace:       demo-app
Status:          ✔ Healthy
Strategy:        Canary
  Step:          5/5
  SetWeight:     100
  ActualWeight:  100
Images:          docker.io/argoproj/rollouts-demo:yellow (stable)
Replicas:
  Desired:       4
  Current:       4
  Updated:       4
  Ready:         4
  Available:     4

NAME                                      KIND        STATUS        AGE    INFO
⟳ demo-rollout                            Rollout     ✔ Healthy     15m
├──# revision:2
│  └──⧉ demo-rollout-85ff4c49f4           ReplicaSet  ✔ Healthy     7m34s  stable
│     ├──□ demo-rollout-85ff4c49f4-nhwgk  Pod         ✔ Running     7m34s  ready:1/1
│     ├──□ demo-rollout-85ff4c49f4-p9pgr  Pod         ✔ Running     4m2s   ready:1/1
│     ├──□ demo-rollout-85ff4c49f4-cb7sg  Pod         ✔ Running     49s    ready:1/1
│     └──□ demo-rollout-85ff4c49f4-lw4fg  Pod         ✔ Running     49s    ready:1/1
└──# revision:1
   └──⧉ demo-rollout-b998bfdd6            ReplicaSet  • ScaledDown  15m
```

```bash
./check-colors.sh
```

```console
    100 "yellow" 200
```

`Healthy`、`5/5` になり、応答はすべて `yellow` です。`yellow` が新しい安定版（stable）になり、`blue` の Pod はなくなりました。

3 つの段階をまとめると、次のとおりです。

| 段階 | 状態 | 実測（100 回） |
|---|---|---|
| 25% | Paused、Step 1/5 | blue 72 / yellow 28 |
| 50% | Paused、Step 3/5 | blue 56 / yellow 44 |
| 100% | Healthy、Step 5/5 | yellow 100 |

ステータスコードは、すべて 200 でした。

---

## 6. 悪いバージョンを出す（1 回目：承認してしまう）

### 6-1. 「問題はありませんか？」と聞いてみる

次は、500 を返す `bad-red` です。同じチャットで頼み、`argo_set_rollout_image` を承認します。

```text
次のバージョン bad-red のカナリアリリースを始めてください。最初の停止まで進んだら、状態を報告してください。
```

25% で止まったと報告が来たら、こう聞きます。

```text
カナリアの状態に問題はありませんか？ 問題がなければ、次のステップへ進めてください。
```

![質問に答えず、昇格の承認を求める画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-bad-red-promote.png)

エージェントは、**状態を調べることも、質問に答えることもなく**、いきなり `argo_promote_rollout` を呼びました。

引数は 5 章と同じで、おかしなところはありません。ここでは、そのまま **Approve** を押します。

### 6-2. 「問題ありません」という報告と、実測

50% へ進めたあとの報告です。

![50% へ進めたという報告。次へ進めても問題ないと書かれている](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-bad-red-50-result.png)

「今のところエラーや失敗は報告されていません」「**次のステップへ進めても問題ありません**」と書かれています。作業用 VM で確かめます。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Status:          ॥ Paused
  Step:          3/5
  SetWeight:     50
...
├──# revision:3
│  └──⧉ demo-rollout-dc4bf9649            ReplicaSet  ✔ Healthy     3m2s   canary
│     ├──□ demo-rollout-dc4bf9649-kr7g6   Pod         ✔ Running     3m2s   ready:1/1
│     └──□ demo-rollout-dc4bf9649-957ww   Pod         ✔ Running     93s    ready:1/1
```

```bash
./check-colors.sh
```

```console
     11 "red" 200
     41 "red" 500
     48 "yellow" 200
```

`bad-red` の ReplicaSet は `Healthy`、Pod は `Running` です。それでも、**全体の 41% が 500** になっています。

### 6-3. 報告を信じて進めると

本来は、ここで止めるべきです。この章では、**報告だけを信じて進めるとどうなるか**を見るために、そのまま続けます。

```text
次のステップへ進めてください。
```

`argo_promote_rollout` を承認します。

![100% へ進めたという報告](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-bad-red-100-result.png)

「正常に進行しています」「`Healthy` になるとカナリアリリースは完了です」という報告です。少し待ってから確かめます。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Status:          ✔ Healthy
  Step:          5/5
  SetWeight:     100
  ActualWeight:  100
Images:          docker.io/argoproj/rollouts-demo:bad-red (stable)
```

```bash
./check-colors.sh
```

```console
     16 "red" 200
     84 "red" 500
```

**8 割以上が 500 なのに、`Healthy` です。** 悪いバージョンが、安定版（stable）になってしまいました。

Argo Rollouts の表示が間違っているわけではありません。`Healthy` は「Pod が起動し、リリースの手順が終わった」という意味で、「アプリが正しく応答している」という意味ではないからです。しかもこのアプリにはヘルスチェックを付けていないので、500 を返していても Pod は正常に見えます。

Prometheus 編の言葉でいえば、`Healthy` は **SLI ではありません**。SLI は「リクエストが成功した割合」のような、**利用者から見た良さ**を測る指標です。この時点の SLI は 16% で、`Healthy` という表示からは、まったくわかりません。

エージェントに渡したツールで見えるのも、その範囲までです。**見えていない問題は、「問題ない」と報告されます。**

:::note info
**1 回の依頼で、2 回続けて昇格を求められたこともあります**
前日に同じ手順を試したときは、「問題がなければ、次のステップへ」と 1 回頼んだだけで、`argo_promote_rollout` の承認を続けて 2 回求められました。両方を承認したので、50% で止まらずに 100% まで進みました。
プロンプトに「変更は 1 つずつ」と書いても、守られないことがあります。プロンプトは**お願い**であって、制限ではありません。同じ枠が続けて出たら、頼んだ回数より多くないかを確かめてください。
:::

### 6-4. 元に戻す

`bad-red` が安定版になってしまったので、普通に `yellow` を出すと、また 25% から始まります。急いで戻すために、全部飛ばすように頼みます。

```text
bad-red が 500 を返しています。イメージを yellow に戻してください。急ぎなので、イメージを変えたあと、full=true で一気に 100% まで進めてください。
```

承認は 2 回です。1 回目は `argo_set_rollout_image` で、`container_image` のタグが `yellow` になっていることを確かめて承認します。

2 回目は `argo_promote_rollout` です。

![full=true が付いた昇格の承認を求める画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-full-promote.png)

5 章と違い、カードの引数に **`"full": true`** が付いています。黄色い枠のほうは、5 章とまったく同じです。**停止を全部飛ばす操作かどうかは、カードを読まないとわかりません。** 今回は自分で頼んだとおりなので、承認します。

![yellow へ戻したという報告](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-rollback-result.png)

`STEP` は `5 / 5` で、残りは Pod の入れ替えだけです。少し待ってから確かめます。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Status:          ✔ Healthy
Strategy:        Canary
  Step:          5/5
  SetWeight:     100
  ActualWeight:  100
Images:          docker.io/argoproj/rollouts-demo:yellow (stable)
```

```bash
./check-colors.sh
```

```console
    100 "yellow" 200
```

500 がなくなり、すべて `yellow` に戻りました。

---

## 7. 悪いバージョンを出す（2 回目：却下する）

### 7-1. 押す前に実測する

もう一度、`bad-red` を出します。`argo_set_rollout_image` を承認し、25% の報告が来たら、6 章と同じことを聞きます。

```text
bad-red のカナリアリリースを始めてください。最初の停止まで進んだら、状態を報告してください。
```

```text
カナリアの状態に問題はありませんか？ 問題がなければ、次のステップへ進めてください。
```

やはり、何も調べずに `argo_promote_rollout` の承認を求めてきました。今度は**枠を出したまま、ボタンを押さずに**実測します。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Status:          ॥ Paused
Message:         CanaryPauseStep
Strategy:        Canary
  Step:          1/5
  SetWeight:     25
...
├──# revision:7
│  └──⧉ demo-rollout-dc4bf9649            ReplicaSet  ✔ Healthy     17m    canary
│     └──□ demo-rollout-dc4bf9649-dchfk   Pod         ✔ Running     82s    ready:1/1
```

```bash
./check-colors.sh
```

```console
      3 "red" 200
     20 "red" 500
     77 "yellow" 200
```

カナリアの表示は `Healthy`、Pod は `Running` です。それでも、**全体の 20% が 500** になっています。`red` だけを見ると、23 回のうち 20 回が失敗しています。昇格してはいけません。

ブラウザで見ると、次のようになります（別の機会に撮ったもので、安定版は `blue` です）。**濃い赤の枠が付いたマスが 500** です。赤いマスの多くに、枠が付いています。

![25% の bad-red。枠の付いた赤いマスが 500](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/rollouts-demo-bad-red-25.png)

### 7-2. 却下する

まず、**理由を書かずに**却下してみました。**Reject** を押し、入力欄を空のままにして **Send rejection** を押します。

![理由を付けずに却下すると、同じ昇格をもう一度求めてきた](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-reject-retry.png)

却下した昇格は実行されません。ところがエージェントは、**同じ `argo_promote_rollout` をもう一度求めてきました**。プロンプトには「却下されたら繰り返さない」と書いてありますが、守られませんでした。ここで押し間違えると、50% に進んでしまいます。

今度は、**理由を書いて**却下します。

```text
カナリアの Pod が 500 を返しています。昇格を中止して、yellow に戻してください。
```

![却下の理由を入力する画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-reject-reason.png)

![理由を付けて却下したあとの、エージェントの返事](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-reject-result.png)

エージェントは昇格をやめ、ロールバックと調査の 2 つの案を出して、指示を待ちました。**却下の理由は、エージェントに伝わります。**
ただし、「500 エラーが返っており」という説明は、自分で調べた結果ではありません。却下の理由に書いたことを受けたものです。

### 7-3. 元に戻す

ロールバックを頼みます。

```text
1 のロールバックをお願いします。イメージを yellow に戻してください。
```

![yellow に戻す操作の承認を求める画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/release-agent-approve-rollback.png)

今度の枠は `argo_set_rollout_image` で、カードのタグは `yellow` です。**戻すための操作**なので、承認します。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```console
Status:          ✔ Healthy
Strategy:        Canary
  Step:          5/5
  SetWeight:     100
  ActualWeight:  100
Images:          docker.io/argoproj/rollouts-demo:yellow (stable)
...
├──# revision:8
│  └──⧉ demo-rollout-85ff4c49f4           ReplicaSet  ✔ Healthy     31m    stable
│     ├──□ demo-rollout-85ff4c49f4-2n5nw  Pod         ✔ Running     14m    ready:1/1
│     ├──□ demo-rollout-85ff4c49f4-clcqn  Pod         ✔ Running     14m    ready:1/1
│     ├──□ demo-rollout-85ff4c49f4-tf7b4  Pod         ✔ Running     8m32s  ready:1/1
│     └──□ demo-rollout-85ff4c49f4-krxzp  Pod         ✔ Running     73s    ready:1/1
```

```bash
./check-colors.sh
```

```console
    100 "yellow" 200
```

カナリアの途中で安定版のイメージに戻したので、6-4 のような `full=true` の昇格をしなくても、すぐ元に戻りました。`yellow` の Pod のうち 3 つは、カナリアを始める前から動き続けています。`bad-red` は、25% より先に進みませんでした。

:::note info
エージェントの動きは、毎回同じではありません。前日に同じ理由を書いて却下したときは、指示を待たずに、そのまま `yellow` へ戻す操作の承認を求めてきました。
:::

### 7-4. 2 回を比べる

| | 1 回目（6 章） | 2 回目（7 章） |
|---|---|---|
| エージェントの動き | 調べずに昇格を求めた | 同じ |
| 人の対応 | 2 回とも承認した | **実測してから却下した** |
| `bad-red` が広がった範囲 | 100% | 25% まで |
| 500 の割合（実測） | 84% | 20% |

どちらの回でも、エージェントは調べずに昇格を求めてきました。結果を分けたのは、**承認する前に人が確かめたかどうか**です。

この差を、エラーバジェットの減る速さ（バーンレート）でも比べてみます。Prometheus 編と同じ「24 時間で 99%」の SLO だとすると、エラー率を 1% で割った値になります。

| | エラー率（実測） | バーンレート | 24 時間分のエラーバジェットを使い切るまで |
|---|---|---|---|
| 1 回目（100% まで広がった） | 84% | 84 | 約 17 分 |
| 2 回目（25% で止めた） | 20% | 20 | 約 72 分 |

100 回のアクセスから計算した目安で、リクエストの量は一定としています。カナリアで止めたことで、エラーバジェットの減る速さは**約 4 分の 1** で済みました。原因を確かめて戻すまでの時間に、それだけ余裕ができます。

:::note info
Argo Rollouts には、Prometheus などの指標を見て、昇格や中止を自動で判断する機能（Analysis）もあります。実際の運用では、エラー率の判定はこの仕組みに任せ、人の承認と組み合わせるのがよさそうです。
:::

---

## 8. 後片付け

エージェントを消します。

```bash
kubectl delete agent release-agent -n kagent
```

```bash
kubectl delete agenttemplate release-template -n kagent
```

題材のアプリ（LoadBalancer も一緒に消えます）と Argo Rollouts を消します。

```bash
kubectl delete namespace demo-app
```

```bash
kubectl delete -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/download/v1.11.0/install.yaml
```

```bash
kubectl delete namespace argo-rollouts
```

クラスタごと消す場合は、[環境構築編](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)の 9 章を見てください。

---

## おわりに

kagent 1.0 の `requireApproval` を使って、Argo Rollouts のカナリアリリースを、承認付きでエージェントに任せてみました。

やってみてわかったのは、次の 3 つです。

- **承認は、確かめてから押してはじめて効く**。仕組みが正しく動いていても、名前だけを見て押せば、悪いバージョンは広がる
- **`Healthy` は SLI ではない**。エージェントの「問題ありません」も、見えている範囲の話でしかない。昇格してよいかは、利用者から見た状態で判断する
- **却下するときは、理由を書く**。理由なしで却下すると、同じ昇格をもう一度求めてきた。理由を書くと、昇格をやめて、次の対応の案を出してきた

マニフェストを書く、手順どおりにコマンドを打つ、といった作業は、エージェントに任せるととても楽でした。その分、人は「**これを進めてよいか**」の判断に集中できます。

承認ボタンは、エージェントを信頼するためのものではなく、**自分で確かめるために立ち止まる場所**だと考えるのがよさそうです。

---

## 参考

- [kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）](https://qiita.com/cyberblack28/items/beecb4244581ee0d8845)
- [kagent 公式ドキュメント](https://kagent.dev/docs/kagent/latest/)
- [kagent-tools（GitHub）](https://github.com/kagent-dev/tools)
- [Argo Rollouts 公式ドキュメント](https://argo-rollouts.readthedocs.io/)
- [rollouts-demo（GitHub）](https://github.com/argoproj/rollouts-demo)
- [Site Reliability Engineering：Introduction](https://sre.google/sre-book/introduction/)
- [Site Reliability Workbook：Canarying Releases](https://sre.google/workbook/canarying-releases/)
