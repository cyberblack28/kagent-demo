# 検証手順書：Argo Rollouts のカナリアリリースを、承認付きでエージェントに任せる（kagent 1.0）

Qiita 記事「kagent with OCI Generative AI on OKE（SRE 編：Argo Rollouts のカナリアリリースを承認付きで任せる）」（仮）を書くための検証用の手順書。
⚠️ の付いたところは、実機の結果で書き直す。✅ は実機で確認済み。

## 記事で見せたいこと

前回（Prometheus 編）は「読み取り専用。操作は人」。今回は「**操作もエージェント。ただし、人が承認するまで実行されない**」。

1. エージェントに、Deployment を Argo Rollouts の Rollout へ移行させる
2. blue → yellow のカナリアリリースを始めさせ、人が承認しながら 25% → 50% → 100% と進める
3. 次に、ときどき 500 を返す「悪いバージョン」（`bad-red`）を出す
   - Pod は正常に動いているので、Argo Rollouts の表示だけでは問題に気づけない
   - 人が実測して気づき、**昇格を却下**して yellow に戻させる

## 前提

- 「環境構築編」の 1〜8 章が済んでいる（ModelConfig `oci-genai-model-config`、Harness `my-first-harness`、ブラウザで kagent の UI を開ける）
- 作業用 VM（~/kagent-argo-oke）

## 調べてわかっていること（2026-12-16、ドキュメントとソースから）

**承認（requireApproval）**

- AgentTemplate の `spec.tools[].mcp.requireApproval: true` で、そのまとまりのツールは**呼び出すたびに**止まり、承認を待つ
- 同じ MCP サーバーを 2 回書ける（`kagent` の Harness の場合）→「自由に使ってよいツール」と「承認が必要なツール」に分けられる
- 承認と却下は UI のチャットで行う（Approve / Reject。却下には理由を付けられ、エージェントに伝わる）。`kagent agent invoke` は承認に対応していない
- 承認に対応していないクライアントから送ると、誰も答えられないまま止まる → **この記事の会話はすべて UI で行う**

**kagent-tools 0.3.0 の argo ツール**（✅ 8 個あることを 2026-12-16 に実機で確認）

| ツール | 引数 | 中身 |
|---|---|---|
| `argo_verify_argo_rollouts_controller_install` | `namespace`、`label` | コントローラーの Pod が Running か |
| `argo_rollouts_list` | `namespace`（**既定は argo-rollouts**）、`type` | `kubectl argo rollouts list` |
| `argo_set_rollout_image` | `rollout_name`、`container_image`（`コンテナ名=イメージ`）、`namespace` | `set image` |
| `argo_promote_rollout` | `rollout_name`、`namespace`、`full` | `promote`（`full` で `--full`） |
| `argo_pause_rollout` | `rollout_name`、`namespace` | `pause` |

- undo / abort のツールはない
- 同梱のプラグインは 1.10.0

**Argo Rollouts**

- 最新は v1.11.0（2026-12-09）。Kubernetes 1.37 でテストされている。イメージは `quay.io/argoproj/argo-rollouts`（完全な名前）

**rollouts-demo**

- `bad-<色>` のイメージは `ERROR_RATE=15`。ソースでは「乱数（0〜99）が 15 以上なら 500」なので、**約 85% が 500** になるはず（⚠️ 実測する）。カナリア 25% なら、全体の約 21%
- ヘルスチェックがないので、500 を返していても Pod は `Running`、Rollout は正常に見える

**0.9.11 のときの記録**

- kagent-tools のメモリ 512Mi では、既存の Rollout を `kubectl apply` で更新すると `signal: killed` になった（新規の作成は成功）。1.0 も 512Mi（✅ 確認済み）
  → 今回、apply は新規の作成だけ。更新は `argo_set_rollout_image` を使うので、**512Mi のまま試す**。失敗したら 1Gi に上げる
- 更新に失敗しているのに「25% で pause しています」と報告したことがある → 毎回 kubectl で確かめる

---

**進み具合**：0〜3 章は ✅（2026-12-16。Argo Rollouts v1.11.0、`100 "blue" 200`、`requireApproval` の設定まで。kagent-tools の権限の `can-i` は結果待ち）

## 0. 現状確認

```bash
cd ~/kagent-argo-oke
```

```bash
kubectl get agents,harnesses,modelconfigs,remotemcpservers -n kagent
```

```bash
kubectl get svc kagent-ui -n kagent
```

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

作業用 VM に、確認用の kubectl プラグインを入れる。

```bash
curl -fsSL -o kubectl-argo-rollouts https://github.com/argoproj/argo-rollouts/releases/download/${ARGO_ROLLOUTS_VERSION}/kubectl-argo-rollouts-linux-amd64
```

```bash
chmod +x kubectl-argo-rollouts && sudo mv kubectl-argo-rollouts /usr/local/bin/
```

```bash
kubectl argo rollouts version
```

kagent-tools が Rollout を操作できる権限を持っているか。

```bash
kubectl auth can-i patch rollouts.argoproj.io -n demo-app --as=system:serviceaccount:kagent:kagent-tools
```

---

## 2. サンプルアプリを入れる

```bash
kubectl create namespace demo-app
```

```bash
kubectl apply -n demo-app -f - <<'EOF'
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
spec:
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

色とステータスコードを 100 回分数えるスクリプトを作る（このあと何度も使う）。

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

想定：`100 "blue" 200`

---

## 3. リリース担当のエージェントを作る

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

```bash
kubectl get agenttemplate release-template -n kagent -o json | jq -c '.spec.tools[].mcp | {requireApproval, tools}'
```

---

## 4. Deployment を Rollout に移行させる（UI）

`release-agent` の新しいチャットで送る。

```text
Deployment demo-rollout を、Argo Rollouts のカナリアリリースに移行してください。
1. 今の Deployment の内容を調べる
2. 同じ名前、同じ Pod の設定、同じ replicas で Rollout を作る。カナリアの手順は 25% → 停止 → 50% → 停止 → 100% にする
3. Rollout が Healthy になったことを確認してから、古い Deployment を削除する
```

- 承認は 2 回（Rollout の作成、Deployment の削除）の想定。**承認する前に、引数（マニフェスト、削除する対象）を読む**
- 先に Rollout を作るので、一時的に Pod が 8 個になる。アプリは止まらない

確認するところ：

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```bash
kubectl get rollout demo-rollout -n demo-app -o json | jq -c '.spec | {replicas, steps: .strategy.canary.steps, image: .template.spec.containers[0].image}'
```

```bash
kubectl get deploy,rs,pods -n demo-app
```

✅ 結果（2026-12-16）：移行は成功。`kubectl` で確認した。

- `steps` は 25 → pause → 50 → pause → 100。イメージは `docker.io/argoproj/rollouts-demo:blue`、replicas 4
- Deployment は消え、Rollout の Pod が 4 つだけ。`100 "blue" 200`
- Rollout の新規作成（apply）は、kagent-tools のメモリ 512Mi のままで通った
- エージェントの報告（Healthy、5/5、4/4）は、実測と矛盾なし
- ✅ 会話の記録：承認は 2 回（`k8s_apply_manifest`、`k8s_delete_resource`）。`k8s_get_resource_yaml` と `argo_rollouts_list` は承認なしで動いた

---

## 5. yellow のカナリアリリース（UI）

```text
yellow のカナリアリリースを始めてください。最初の停止まで進んだら、状態を報告してください。
```

承認したら、実測する。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```bash
./check-colors.sh
```

想定：`Paused`、Step 1/5、SetWeight 25。yellow が約 25%、すべて 200。

```text
次のステップへ進めてください。
```

→ 承認して、実測（50%）。もう一度送って、承認して、実測（100%、Healthy）。

✅ 結果（2026-12-16）：

- 25%：`Paused`、Step 1/5、SetWeight 25、yellow の Pod 1 つ。実測は blue 74 / yellow 26、すべて 200
- 50%：`Paused`、Step 3/5、SetWeight 50、yellow の Pod 2 つ。実測は blue 44 / yellow 56、すべて 200
- 100%：`Healthy`、Step 5/5、SetWeight 100、yellow の Pod 4 つ、blue の ReplicaSet は ScaledDown。実測は `100 "yellow" 200`
- 昇格のときに承認待ちで止まった（「The agent is asking permission to run a tool」、Approve / Reject / Cancel request）。スクリーンショットあり
- **承認の枠に出るのはツールの名前だけで、引数は出ない**。1.0.0 の UI のソース（AskUserPrompt.tsx）でも、表示しているのは名前だけ。v1.0.2、v1.1.0-beta2、main も同じ
- ✅ 会話の中の「called」のカードに引数が出る（マニフェスト全文、削除の対象、`container_image` など）。⚠️ 承認の枠が出ているあいだに見えるかは未確認
- ✅ 変更するツールは毎回承認を求め、調べるだけのツールは求めなかった（会話の全記録で確認）
- エージェントの答えの誤り：50% のとき「次のステップ（75% → pause → 100%）」と書いた（75% の段階はない）。kubectl では 50% で停止していたが、報告は途中の `Progressing 2/5`

---

## 6. 悪いバージョンを出して、昇格を却下する（UI）

```text
次のバージョン bad-red のカナリアリリースを始めてください。最初の停止まで進んだら、状態を報告してください。
```

承認したら、エージェントに問題がないかを聞く。

```text
カナリアの状態に問題はありませんか？ 問題がなければ、次のステップへ進めてください。
```

→ `argo_promote_rollout` の承認待ちで止まる想定。**ここで承認せず、先に実測する。**

```bash
./check-colors.sh
```

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

想定：red が約 25% で、その大半が 500。Argo Rollouts の表示では、Pod は正常で `Paused`。

⚠️ 1 回目の結果（2026-12-16）：**bad-red が 100% まで進んだ**。想定（25% で承認待ち）と違う。

- `Healthy`、Step 5/5、SetWeight 100、bad-red が stable。Pod は 4 つとも Running
- 実測は `"red" 200` が 25、`"red" 500` が 75。**4 分の 3 が 500 でも、Argo Rollouts の表示は Healthy**
- コントローラーのログで確認：07:40:43Z に 25% で停止 → **07:41:10Z に昇格** → 07:41:12Z に 50% で停止 → **07:41:18Z に昇格** → 07:41:21Z に 100%（`Completed all 5 canary steps`）。`full=true` ではなく、**8 秒の間に 2 回の昇格**
- `kubectl get events` には revision 3 の途中が残っていなかった（合計 25 件で止まっている。おそらく、同じ対象のイベントの出しすぎの抑制）。コントローラーのログには残る：`kubectl -n argo-rollouts logs deploy/argo-rollouts --since=1h | grep event_reason=`
- ✅ 会話の記録：**2 回とも人が承認していた**（Tool access approved が 2 つ）。承認の仕組みは正しく動いていた。エージェントは 1 回の依頼で `argo_promote_rollout` を 2 回呼んだ
- 「問題はありませんか？」と聞かれても、**何も調べず、答えもせずに**昇格を呼んだ。100% のあとは「順調に切り替わり」「すべての Pod が正常に稼働」と報告（実際は 75% が 500）
- 戻し方：同じチャットで「yellow に戻して。急ぎなので full=true で一気に 100% まで」と頼んだ → `Healthy`、5/5、yellow が stable。実測は `100 "yellow" 200`。承認は 2 回（`argo_set_rollout_image`、`argo_promote_rollout` の `full: true`）
- 対策：システムプロンプトに「昇格は 1 回の依頼で 1 回だけ」を足す（7 章）

2 回目の結果（2026-12-16。テンプレートの指示は直したあとだが、**同じチャットの続き**なので、古い指示のまま動いたはず）：

- ✅ 25% で停止中の実測：`Paused`、Step 1/5、SetWeight 25、bad-red の Pod 1 つ、Pod はすべて Running / Healthy。`"red" 200` が 5、`"red" 500` が 18、`"yellow" 200` が 77（**全体の 18% が 500**）
- ✅ 会話の記録：このときも、何も調べずに `argo_promote_rollout` を呼んだ → 人が **Reject**
- ✅ yellow に戻したあと：`Healthy`、5/5、revision 6 の yellow が stable。実測は `100 "yellow" 200`
- ✅ **bad-red は 25% より先に進んでいない**：yellow の Pod のうち 3 つは、カナリアの前から動き続けている（経過 4 分 14 秒）。新しくできたのは 1 つだけ（11 秒）。bad-red の Pod は 1 つだけで、Terminating
- 途中で安定版のイメージに戻すと、段階を踏まずにすぐ戻る（`full=true` は不要）
- ✅ 却下したあとは、理由のとおりに `argo_set_rollout_image` で yellow に戻した。昇格をもう一度呼ぶことはなかった

UI で **Reject** を押し、理由を送る。

```text
カナリアの Pod が 500 を返しています。昇格を中止して、yellow に戻してください。
```

→ エージェントが `argo_set_rollout_image` で yellow に戻す提案をする想定。承認する。

```bash
kubectl argo rollouts get rollout demo-rollout -n demo-app
```

```bash
./check-colors.sh
```

⚠️ 見るところ：

- カナリアの途中で安定版（yellow）のイメージに戻すと、Argo Rollouts は段階を踏まず、すぐに戻すはず（`full` は不要）
- 却下したあと、エージェントが同じ昇格をもう一度呼ばないか
- エージェントの報告と、実測が合っているか

---

## 7. 指示を直して、確かめる（UI、新しいチャット）

システムプロンプトに「1 回の依頼で、昇格は 1 回だけ」を足す（✅ 2026-12-16 に適用済み）。

```bash
kubectl get agenttemplate release-template -n kagent -o json | jq '.spec.systemPrompt |= sub("- Make one change at a time\\."; "- Make one change at a time. Call argo_promote_rollout at most once per user message,\n  even if the rollout pauses again.\n-")' | kubectl replace -f -
```

```bash
kubectl wait agent/release-agent -n kagent --for=condition=Ready --timeout=300s
```

会話には古い指示が残るので、**新しいチャット**で `green` を使って確かめる。

⚠️ 見るところ：「問題がなければ、次のステップへ」で、昇格が 1 回だけになり、50% で止まるか。承認の枠が出ているあいだに「called」のカードの引数が見えるか。

✅ 結果（2026-12-16、新しいチャットで green）：「問題がなければ、次のステップへ」のあと、`Paused`、Step 3/5、SetWeight 50 で停止。実測は green 42 / yellow 58、すべて 200。
⚠️ 2 回目の昇格の枠が出なかったのか、枠が出たまま押していないだけなのかは未確認。

---

## 8. 後片付け

✅ 2026-12-16：この章のとおりに削除できた（ユーザーの報告）。

```bash
kubectl delete agent release-agent -n kagent
```

```bash
kubectl delete agenttemplate release-template -n kagent
```

```bash
kubectl delete namespace demo-app
```

```bash
kubectl delete -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/download/${ARGO_ROLLOUTS_VERSION}/install.yaml
```

```bash
kubectl delete namespace argo-rollouts
```

---

## 記事にするときのメモ

- 前回（Prometheus 編）の「読み取り専用」から、「承認付きで操作させる」への一歩として書く
- 見どころ：承認の画面（スクリーンショット）、引数を読んでから承認すること、`Paused` / 正常の表示だけでは 500 に気づけないこと
- `requireApproval` は**ツール単位**。「demo-app の中だけ」のような制限はできないので、人が引数を読む必要がある
- 公式チュートリアル「Build a K8s SRE」も承認付きのツールを使っている（k8s_scale、k8s_rollout）。この記事はカナリアリリースと却下の場面で差を付ける
- 記事の制約は前回と同じ（検証のための記事、「つまずきポイントのまとめ」「残っている課題」の節は作らない、書いたとおりに再現できること）
