# kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）

## はじめに

Kubernetes 上で AI エージェントを動かす OSS「**kagent**」（CNCF Sandbox）が、2026年11月に **v1.0.0** になりました。
1.0 では、エージェントの実行基盤が **Agent Substrate** に変わり、

- エージェントの会話（セッション）ごとに **Actor** という軽量な実行単位が割り当てられる
- 承認待ちなどで止まっている Actor は **Suspend** され、続きから **Resume** できる
- 1つの Worker Pod の中で、たくさんの Actor が gVisor のサンドボックスで動く

といった、「エージェントのための Kubernetes 実行基盤」らしい仕組みになっています。

Agent Substrate は Kubernetes 1.37 で入った **PodCertificateRequest / ClusterTrustBundle** を使うため、**Kubernetes 1.37 以上が必須**です。
OKE は 2026年11月17日に 1.37.1 を正式にサポートしたので、さっそく OKE で動かしてみました。

結論から言うと、**OKE でも動きます**。ただし、OKE のノードのコンテナランタイム（CRI-O）まわりで2つほどつまずくポイントがあったので、その対処もあわせて紹介します。

### この記事でやること

- OKE（1.37.1）のクラスタをクイック作成で作る
- 作業用 VM から、kagent 1.0 と Agent Substrate を入れる
- モデルは **OCI Generative AI**（OpenAI 互換のエンドポイント）を使う
- 最初のエージェントを作り、UI から会話する

### 環境

| 項目 | 内容 |
|---|---|
| OKE | Kubernetes 1.37.1、VCN ネイティブの Pod ネットワーク |
| ワーカーノード | Oracle Linux 9.8（カーネル 6.12 / UEK 8）、cgroup v2、CRI-O 1.37.1 |
| kagent | v1.0.0 |
| Agent Substrate | v1.0.0 |
| モデル | OCI Generative AI、`openai.gpt-oss-120b` |
| 作業環境 | 作業用 VM（Ubuntu 24.04、OKE と同じ VCN） |

:::note warn
kagent 1.0 と Agent Substrate はリリースされたばかりで、変化が速いプロジェクトです。
この記事は 2026年11月27日時点の動作確認です。試すときは公式ドキュメントの最新の手順もあわせて確認してください。
:::

---

## kagent 1.0 と Agent Substrate のざっくり構成

手を動かす前に、登場人物を整理しておきます。

### kagent 側（エージェントの定義）

kagent 1.0 では、エージェントの定義が3つのリソースに分かれました（`api.kagent.dev/v1alpha3`）。

| リソース | 役割 |
|---|---|
| **AgentTemplate** | 何をするエージェントか（システムプロンプト、モデル、ツールなど） |
| **Harness** | どう動かすか（実行イメージ、使う WorkerPool、スナップショットの置き場所など） |
| **Agent** | AgentTemplate と Harness の組み合わせを決める |

モデルの接続先は、これまでどおり **ModelConfig** で定義します。

### Agent Substrate 側（エージェントの実行基盤）

| コンポーネント | 役割 |
|---|---|
| ate-api-server / ate-controller | Substrate の制御プレーン（状態は PostgreSQL に保存） |
| atelet（DaemonSet） | 各ノードで Worker を管理する |
| WorkerPool / Worker | Actor を動かす Pod のプール。kagent は `kagent-default` を作る |
| Actor | 会話（セッション）ごとの実行単位。Worker の中の gVisor サンドボックスで動く |
| atenet-router / atenet-egress | Actor への通信と、Actor から外への通信を中継する |
| RustFS | スナップショット（Suspend した Actor の状態）の置き場所（S3 互換） |

ポイントは、**会話が増えても Pod が増えるわけではない**ことです。Actor は Worker Pod の中のプロセスのような単位で、止まっている Actor はスナップショットとして保存され、必要になったら Resume されます。

---

## 全体の流れ

| # | やること |
|---|---|
| 1 | OKE クラスタを作る |
| 2 | 作業用 VM の準備 |
| 3 | 前提を確認する |
| 4 | OKE 向けの下ごしらえ（CRI-O の設定） |
| 5 | kagent 1.0 と Agent Substrate を入れる |
| 6 | OCI Generative AI をつなぐ |
| 7 | 最初のエージェントを動かす |
| 8 | UI を LoadBalancer で開く |
| 9 | 後片付け |

---

:::note info
**コマンドの実行について**
- コードブロックは、**1つずつ**貼り付けて実行し、結果を確認してから次に進んでください。
- `<クラスタの OCID>` のように `< >` で囲んだ部分は、自分の環境の値に置き換えます。
- 途中で `NODE`、`OPENAI_API_KEY`、`GENAI_REGION`、`MYIP`、`SESSION_ID` などの変数を使います。SSH をつなぎ直すと消えるので、その場合は変数を設定するコマンドから実行し直してください。
:::

## 1. OKE クラスタを作る

コンソールの「クラスタの作成」→「**クイック作成**」で作ります。

| 項目 | 設定 | 理由 |
|---|---|---|
| Kubernetes バージョン | **1.37.1** | Agent Substrate は 1.37 以上が必須 |
| Kubernetes API エンドポイント | パブリック | 作業用 VM から kubectl を打つため |
| ワーカーノード | プライベート | |
| シェイプ | VM.Standard.E5.Flex、4 OCPU / 32GB × 3台 | エージェント1つあたり既定で CPU 1 / メモリ 1Gi を使う |
| イメージ | **Oracle Linux 9.8**（OKE 1.37.1 用） | カーネルが新しい（6.12）。Substrate は新しいカーネルの機能を使う |

クイック作成では、次のものが自動で用意されます。

- Pod のネットワークは **VCN ネイティブ**（クイック作成には CNI を選ぶ項目がありません）
- **NAT ゲートウェイ**（ghcr.io からのイメージ取得や、OCI Generative AI への通信に使う）

:::note info
OKE 1.37 からの変更点として、LoadBalancer の Service は既定で帯域 100Mbps の **flexible LB** になります。
後で UI を公開するときに関係します。
:::

---

## 2. 作業用 VM の準備

コマンドは、OKE と同じ VCN に置いた作業用 VM（Ubuntu 24.04）から実行します。
VM の作り方と、基本的なツールのインストール手順は省略します。次のものが使える状態にしておいてください。

| ツール | バージョン・状態 |
|---|---|
| OCI CLI | 認証の設定まで済んでいること |
| kubectl | 1.37 |
| Helm | 3 |
| jq | |

作業用のディレクトリを作っておきます。

```bash
mkdir -p ~/kagent-oke && cd ~/kagent-oke
```

### kubeconfig

クラスタの詳細画面の「**クラスタへのアクセス**」→「ローカル・アクセス」に表示されるコマンドで、kubeconfig を取得します。

```bash
oci ce cluster create-kubeconfig \
  --cluster-id <クラスタの OCID> \
  --file $HOME/.kube/config \
  --region <リージョン> \
  --token-version 2.0.0 \
  --kube-endpoint PUBLIC_ENDPOINT

kubectl get nodes -o wide
```

### kagent CLI と kubectl-ate

kagent CLI を v1.0.0 に固定して入れます。

```bash
curl -fsSL https://raw.githubusercontent.com/kagent-dev/kagent/refs/heads/main/scripts/get-kagent \
  | bash -s -- --version v1.0.0
kagent version
```

Substrate を操作する kubectl プラグイン（`kubectl ate`）も入れておきます。

```bash
curl -fsSL -o kubectl-ate \
  https://github.com/kagent-dev/substrate/releases/download/v1.0.0/kubectl-ate-linux-amd64
chmod +x kubectl-ate && sudo mv kubectl-ate /usr/local/bin/
kubectl ate --help
```

:::note info
Arm（aarch64）の VM を使う場合は、`linux-amd64` を `linux-arm64` に読み替えてください。
:::

---

## 3. 前提を確認する

### 3-1. Substrate が使う API が有効か

```bash
kubectl api-resources --api-group=certificates.k8s.io
```

次の3つが出れば OK です。OKE 1.37.1 では、何も設定しなくても有効になっていました。

```console
certificatesigningrequests     csr   certificates.k8s.io/v1   false   CertificateSigningRequest
clustertrustbundles                  certificates.k8s.io/v1   false   ClusterTrustBundle
podcertificaterequests               certificates.k8s.io/v1   true    PodCertificateRequest
```

### 3-2. ノードのカーネルと cgroup

```bash
# KERNEL-VERSION 列を見る
kubectl get nodes -o wide

# cgroup v2 か（cgroup2fs と出れば v2）
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl debug node/${NODE} -it --image=docker.io/library/busybox:1.36 -- \
  chroot /host stat -fc %T /sys/fs/cgroup
```

:::note warn
`chroot /host` を付けないと、ノードではなくデバッグ用コンテナ側を見てしまい、`UNKNOWN` と出ます。
:::

Oracle Linux 9.8 のノードは、カーネル 6.12（UEK 8）、cgroup v2 でした。

確認が終わったら、デバッグ用の Pod を消しておきます。

```bash
kubectl get pods -o name | grep node-debugger | xargs -r kubectl delete
```

---

## 4. OKE 向けの下ごしらえ：CRI-O で低いポートを開けるようにする

ここが OKE ならではのポイントです。

### 何が起きるか

そのまま入れると、Substrate の次の2つが `CrashLoopBackOff` になります。

| Pod | ログ |
|---|---|
| `ate-api-server`（ate-system） | `listen tcp 0.0.0.0:443: bind: permission denied` |
| Worker `kagent-default-...`（kagent） | `while opening atunnel listener: listen tcp :443: bind: permission denied` |

どちらも、**コンテナの中で 443 番ポートを開こうとして失敗**しています。

- ate-api-server は root 以外のユーザーで動く
- Worker は root で動くが、capability をすべて外しているので `NET_BIND_SERVICE` がない

containerd（2.0 以降）は、Pod の中では 1024 番より小さいポートも開けるように、既定で `net.ipv4.ip_unprivileged_port_start=0` を設定します。
一方、OKE のノードで使われている **CRI-O にはこの既定がない**ため、このような違いが出ます。

ate-api-server は Deployment に sysctl を足すパッチで直せますが、Worker の Deployment は WorkerPool から自動で作られ、WorkerPool には securityContext を書く場所がないため、パッチでは直せません。
そこで、**ノードの CRI-O に既定の sysctl を設定して、containerd と同じ動きにします**。これで両方とも直ります。

:::note info
`net.ipv4.ip_unprivileged_port_start` は Pod ごとのネットワーク名前空間に対する設定なので、ノード自身のポートには影響しません。
:::

### 設定する

まず、既存の設定とぶつからないかを確認します（`default_sysctls: none` と出れば OK）。

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl debug node/${NODE} -it --image=docker.io/library/busybox:1.36 -- \
  chroot /host sh -c 'ls /etc/crio/crio.conf.d/; grep -rn default_sysctls /etc/crio/ || echo "default_sysctls: none"'
```

全ノードに設定ファイルを置いて、CRI-O を再起動します。

```bash
for N in $(kubectl get nodes -o jsonpath='{.items[*].metadata.name}'); do
  kubectl debug node/${N} -it --image=docker.io/library/busybox:1.36 -- \
    chroot /host sh -c 'printf "[crio.runtime]\ndefault_sysctls = [\n  \"net.ipv4.ip_unprivileged_port_start=0\",\n]\n" > /etc/crio/crio.conf.d/99-unprivileged-ports.conf && systemctl restart crio && systemctl is-active crio'
done
```

:::note warn
CRI-O を再起動すると、デバッグ用の Pod との接続が切れて出力が途中で止まることがあります。設定は入っているので、次のコマンドで確認してください。
:::

```bash
for N in $(kubectl get nodes -o jsonpath='{.items[*].metadata.name}'); do
  kubectl debug node/${N} -it --image=docker.io/library/busybox:1.36 -- \
    chroot /host sh -c 'cat /etc/crio/crio.conf.d/99-unprivileged-ports.conf; systemctl is-active crio'
done

kubectl get pods -o name | grep node-debugger | xargs -r kubectl delete
```

各ノードで設定ファイルの中身と `active` が出れば OK です。

:::note alert
**この設定はノードを入れ替えると消えます。** ノードプールのスケールやアップグレードで新しいノードができたら、もう一度実行してください。
恒久的にするなら、ノードプールのカスタム cloud-init に同じ設定を入れる方法があります。
:::

---

## 5. kagent 1.0 と Agent Substrate を入れる

手軽な方法として、kagent CLI の `kagent install` を使います。
CRD、Agent Substrate、PodCertificate のコントローラ、開発用の PostgreSQL、kagent 本体がまとめて入ります。

:::note warn
`kagent install` で入る PostgreSQL とオブジェクトストレージ（RustFS）は、手軽に試すための検証用の構成です。
:::

### もう1つのつまずき：短いイメージ名

OKE のノード（CRI-O）は、`postgres:18-alpine` のように **`docker.io/` を省いた短いイメージ名を受け付けません**。
Pod が `ImageInspectError` で止まります。

kagent 1.0 では、次のイメージが短い名前になっていました。

| どこで使うか | イメージ | 直し方 |
|---|---|---|
| 同梱の PostgreSQL | `postgres` | kagent CLI の設定ファイルで指定できる |
| Substrate の RustFS | `rustfs/rustfs` | Substrate の Helm チャートの値で上書きする |
| Substrate のバケット作成 Job | `amazon/aws-cli` | 同上 |
| Substrate の補助コンテナ | `busybox` | 同上（念のため） |

### 5-1. 設定ファイルを作る

```bash
cd ~/kagent-oke

cat > kagent-values.yaml <<EOF
config:
  server:
    grpcReflection: true
EOF

cat > kagent-config.yaml <<EOF
install:
  bundledPostgresImage: docker.io/library/postgres:18-alpine@sha256:9a8afca54e7861fd90fab5fdf4c42477a6b1cb7d293595148e674e0a3181de15
  kagent:
    valuesFiles: [kagent-values.yaml]
EOF

cat > substrate-images.yaml <<EOF
images:
  rustfs: docker.io/rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b
  awsCli: docker.io/amazon/aws-cli:2.38.5@sha256:c8156a0e74e13929a42d7e60f0d4e14e7d28d980cd21822505d4bff80e5460c1
  busybox: docker.io/library/busybox:1.36
EOF
```

### 5-2. `kagent install` を実行する

CLI はモデルプロバイダー（既定は OpenAI）の API キーを環境変数から読みます。
今回は OCI Generative AI だけを使うので、**ダミーの値**を入れておきます。

:::note warn
ここに OCI Generative AI のキーを入れないでください。既定で作られる `default-model-config` は OpenAI 向けなので、そのモデル設定を使ったときに OCI のキーが OpenAI に送られてしまいます。
:::

```bash
export OPENAI_API_KEY="dummy"
kagent --config kagent-config.yaml install --namespace kagent
```

kagent CLI からは Substrate のチャートに値を渡せないため、**RustFS などが `ImageInspectError` になり、install は Substrate のところで止まります**。
何も表示されないまま数分（今回の環境では5分ほど）待たされた後、次のようなエラーで終わります。失敗に見えますが、想定どおりなので次に進みます。

```console
Error: failed to install substrate: failed to run helm: exit status 1: Pulled: ghcr.io/kagent-dev/substrate/helm/substrate:1.0.0
Digest: sha256:2098ad8f79e8d00ffe5647286745ed1bf65531ce0b930175d83c8645345ac546
Error: context deadline exceeded: Release "substrate" does not exist. Installing it now.
```

`context deadline exceeded` は、Helm が Pod の起動を待ちきれずにタイムアウトしたという意味です。
Pod の状態を見ると、原因がイメージ名だと分かります。

```bash
kubectl get pods -n ate-system
```

```console
NAME                                       READY   STATUS              RESTARTS   AGE
ate-api-server-776cd6fb4c-b67lz            2/2     Running             0          5m57s
ate-api-server-776cd6fb4c-fjhtj            2/2     Running             0          5m58s
ate-controller-84d4d99bbb-6gkrs            1/1     Running             0          5m58s
ate-idp-server-85cfb75cfb-hnc8t            1/1     Running             0          5m58s
ate-idp-server-85cfb75cfb-rfm8h            1/1     Running             0          5m58s
atelet-6l57w                               2/2     Running             0          6m16s
atelet-bjz66                               2/2     Running             0          6m16s
atelet-r7bbp                               2/2     Running             0          6m17s
atenet-egress-787d98dc77-xjxg8             1/1     Running             0          5m58s
atenet-router-556c5ff957-zm2q6             1/1     Running             0          5m58s
k8s-credential-provider-6946fd687c-5rjsw   1/1     Running             0          5m58s
rustfs-545745bdf6-9jwgw                    0/1     ImageInspectError   0          5m58s
rustfs-bucket-init-b22b7                   0/1     ImageInspectError   0          5m58s
```

`rustfs` と `rustfs-bucket-init` だけが `ImageInspectError` で、ほかは `Running` になっていれば、ここまでは想定どおりです。
4 章で CRI-O の設定を入れてあるので、`ate-api-server` も 443 番ポートを開けて `Running` になっています。

### 5-3. Substrate のイメージ名を直す

`helm upgrade` で、Substrate のイメージ名を完全な名前に上書きします。手順は3つです。

**手順 1：バケットを作る Job を消す**

Job（`rustfs-bucket-init`）は中身を変更できないので、`helm upgrade` の前に消しておきます。

```bash
kubectl -n ate-system delete job rustfs-bucket-init --ignore-not-found
```

**手順 2：`helm upgrade` でイメージ名を上書きする**

```bash
cd ~/kagent-oke
helm upgrade substrate oci://ghcr.io/kagent-dev/substrate/helm/substrate \
  --version 1.0.0 --namespace ate-system \
  --reuse-values -f substrate-images.yaml
```

**手順 3：RustFS の更新方式を Recreate にする**

ここがもう1つのつまずきポイントです。

RustFS はデータの置き場所に PVC（OCI のブロックボリューム）を使います。ブロックボリュームは、同時に1つのノードにしかアタッチできません。
既定の更新方式（RollingUpdate）のままだと、新しい Pod が `Running` になるまで古い Pod（`ImageInspectError`）が残り続けます。
その古い Pod がボリュームを掴んだままなので、新しい Pod は `ContainerCreating` から進まず、お互いを待ち合う状態になります（古い Pod を消しても、すぐに作り直されます）。

更新方式を Recreate（古い Pod を先に止めてから新しい Pod を作る）に変えると、この状態から抜けられます。

```bash
kubectl -n ate-system patch deployment rustfs \
  -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
```

RustFS が起動するのを待ちます。

```bash
kubectl get pods -n ate-system -w | grep rustfs
```

次の状態になったら、`Ctrl+C` で止めます。ボリュームの付け替えがあるので、数分かかります。

- `rustfs-...` が **1つだけ**で、`1/1 Running`（`ImageInspectError` の古い Pod は消えている）
- `rustfs-bucket-init-...` が `Completed`

:::note warn
**RustFS が `Running` になるまで、次に進まないでください。**
RustFS が動いていなくても 5-4 の kagent 本体のインストールは成功してしまい、7 章でエージェントを作るときに初めて失敗します。
:::

手順 3 を忘れると、新しい Pod が `ContainerCreating` のまま止まり、Pod のイベントに次のように出ます。その場合も、手順 3 のパッチを当てれば起動します。

```console
Warning  FailedAttachVolume  2m36s  attachdetach-controller  Waiting for detach for volume "csi-..." Volume is already used by pod(s) rustfs-545745bdf6-9jwgw
```

### 5-4. kagent 本体を入れる

`kagent install` をもう一度実行すると、Substrate が既定の値で入れ直される可能性があります。
そこで、`--dry-run` で **実行される Helm コマンドを書き出し**、kagent 本体の部分だけを実行します。

```bash
cd ~/kagent-oke
export OPENAI_API_KEY="dummy"
kagent --config kagent-config.yaml install --namespace kagent \
  --dry-run --output-dir ./kagent-install
```

`./kagent-install/install.sh` に、チャートごとの `helm upgrade --install` が並んでいます。
最後の行（kagent のチャート）以外は導入済みなので、最後の行だけを実行します。
念のため、最後の行が次のコマンドと同じ内容か確認しておきます。

```bash
tail -n 3 ~/kagent-oke/kagent-install/install.sh
```

kagent の namespace に `ate.dev/api-access=true` のラベルが付いていることも確認します（`kagent install` が付けています）。

```bash
kubectl get namespace kagent --show-labels
```

kagent 本体を入れます。完了まで数分かかります。

```bash
cd ~/kagent-oke/kagent-install
export OPENAI_API_KEY="dummy"
helm upgrade --install kagent oci://ghcr.io/kagent-dev/kagent/helm/kagent \
  --version 1.0.0 --namespace kagent \
  --wait --wait-for-jobs --history-max 2 --timeout 12m \
  -f values/kagent.yaml \
  --set-string providers.openAI.apiKey="${OPENAI_API_KEY}"
cd ~/kagent-oke
```

`values/kagent.yaml` には、Substrate の接続先や、WorkerPool `kagent-default` を作る設定が入っています。

### 5-5. 確認する

```bash
kubectl get pods -n kagent         # kagent-controller / kagent-default-... / kagent-postgresql / kagent-tools / kagent-ui
kubectl get pods -n ate-system     # ate-api-server / ate-controller / atelet / atenet-egress / atenet-router / rustfs など
kubectl get workerpools -n kagent  # kagent-default が READY
kubectl get sandboxconfigs         # gvisor-default
```

Worker（`kagent-default-...`）が `Running`、WorkerPool が `READY` になっていれば、Substrate の準備は完了です。

:::note info
Worker のログに、カーネルの PSI（Pressure Stall Information）が使えないという警告が出ることがあります。
この場合、あるサンドボックスがメモリ不足になると Worker ごと再起動することがあるようです。検証用途では問題ありませんでした。
:::

---

## 6. OCI Generative AI をつなぐ

OCI Generative AI の **OpenAI 互換のエンドポイント**を使います。
API キーは、OCI コンソールの Generative AI の画面で発行しておきます。

:::note warn
OpenAI 互換の API で API キーを使えるリージョンは、公式ドキュメント（[API Keys](https://docs.oracle.com/en-us/iaas/Content/generative-ai/api-keys.htm)）では **フランクフルト、ハイデラバード、大阪、アッシュバーン、シカゴ、フェニックス** の6つと案内されています（2026年11月時点）。
API キーは使うモデルと同じリージョンで発行する必要があるので、試す前に最新のドキュメントとモデルの提供リージョンを確認してください。
:::

API キーを Secret にします。
キーがシェルの履歴に残らないよう、コマンドに直接書かず、`read` で入力します。

**手順 1：API キーを入力する**

次のコマンドを、**この1行だけ**貼り付けて実行します。

```bash
read -p "API キーを貼り付けて Enter: " OCI_GENAI_API_KEY
```

実行すると、次のように表示されて止まります。キーの入力を待っている状態です。

```console
ubuntu@manage:~/kagent-oke$ read -p "API キーを貼り付けて Enter: " OCI_GENAI_API_KEY
API キーを貼り付けて Enter: ← ここに API キーを貼り付けて Enter
```

コロンの後ろに API キーを貼り付けて、Enter を押します。いつものプロンプト（`ubuntu@manage:~$`）に戻れば入力完了です。

:::note warn
- **コマンドの中（`"..."` の中など）に API キーを書かないでください。** 表示が出て止まってから貼り付けます。コマンドに書くと、キーがシェルの履歴に残ります。
- このコマンドは、**次の手順と一緒に貼り付けないでください。** まとめて貼り付けると、次の行がキーとして読み込まれてしまいます。
- 貼り付けたキーは画面に表示されます。画面を人に見られたくない場合は、`read -s -p ...` にすると表示されなくなります（その場合、貼り付けても何も表示されませんが、入力はされています）。
:::

**手順 2：入力できたかを確認する**

キーの中身は表示せず、文字数だけを表示します。

```bash
echo -n "${OCI_GENAI_API_KEY}" | wc -c
```

`0` 以外の数字が出れば OK です。`0` の場合は入力できていないので、手順 1 からやり直します。

**手順 3：Secret を作る**

初めて作るときも、作り直すときも、同じコマンドで作れます（すでにあれば上書きします）。

```bash
kubectl create secret generic kagent-oci-genai -n kagent \
  --from-literal=OCI_GENAI_API_KEY="${OCI_GENAI_API_KEY}" \
  --dry-run=client -o yaml | kubectl apply -f -
unset OCI_GENAI_API_KEY
```

`secret/kagent-oci-genai created`（作り直したときは `configured`）と出れば OK です。
作り直したときに出る `missing the kubectl.kubernetes.io/last-applied-configuration annotation` という Warning は、自動で処理されるので問題ありません。

Secret に入ったキーの文字数を確認します。手順 2 と同じ数字になれば OK です。

```bash
kubectl get secret kagent-oci-genai -n kagent -o jsonpath='{.data.OCI_GENAI_API_KEY}' | base64 -d | wc -c
```

ModelConfig を作ります。`provider` は `OpenAI` にして、`baseUrl` を OCI のエンドポイントにします。

まず、API キーを発行したリージョンの識別子を変数に入れます。

```bash
GENAI_REGION="<リージョンの識別子>"    # 例：ap-osaka-1、us-chicago-1
echo "${GENAI_REGION}"                 # 空でないこと
```

ModelConfig を作ります。

```bash
kubectl apply -f - <<EOF
apiVersion: api.kagent.dev/v1alpha3
kind: ModelConfig
metadata:
  name: oci-genai-model-config
  namespace: kagent
spec:
  provider: OpenAI
  model: openai.gpt-oss-120b
  apiKeySecret: kagent-oci-genai
  apiKeySecretKey: OCI_GENAI_API_KEY
  openAI:
    baseUrl: https://inference.generativeai.${GENAI_REGION}.oci.oraclecloud.com/openai/v1
EOF
```

`baseUrl` にリージョンの識別子が入っているかを確認します。

```bash
kubectl get modelconfig oci-genai-model-config -n kagent -o jsonpath='{.spec.openAI.baseUrl}{"\n"}'
```

`https://inference.generativeai.ap-osaka-1.oci.oraclecloud.com/openai/v1` のように表示されれば OK です。
`generativeai..oci` のようにリージョンが抜けていたら、`GENAI_REGION` を設定してから ModelConfig を作り直します。

kagent 1.0 では、エージェントからモデルへの通信は Substrate の出口（atenet-egress）を通ります。
OCI Generative AI への通信のために、追加の設定は必要ありませんでした。

---

## 7. 最初のエージェントを動かす

公式ドキュメントの「Your first agent」をもとに、モデルだけ OCI Generative AI に替えています。
Harness、AgentTemplate、Agent の3つを作ります。

```bash
kubectl apply -f - <<EOF
apiVersion: api.kagent.dev/v1alpha3
kind: Harness
metadata:
  name: my-first-harness
  namespace: kagent
spec:
  kagent: {}
  workload:
    # kagent 標準の実行イメージ。digest は公式ドキュメントの最新の値に合わせる
    image: ghcr.io/kagent-dev/kagent/golang-adk@sha256:f62e9f2820d3325ca147a5d39802dc3e9c914bee97b3e021bd38f6f5df10e3bf
  substrate:
    workerPoolRef:
      name: kagent-default
    snapshotPolicy:
      location: s3://ate-snapshots/kagent/
---
apiVersion: api.kagent.dev/v1alpha3
kind: AgentTemplate
metadata:
  name: my-first-template
  namespace: kagent
spec:
  description: My first kagent agent
  modelConfig:
    name: oci-genai-model-config
  systemPrompt: You are a concise, helpful assistant.
---
apiVersion: api.kagent.dev/v1alpha3
kind: Agent
metadata:
  name: my-first-agent
  namespace: kagent
spec:
  template:
    ref:
      name: my-first-template
  harnessRef:
    name: my-first-harness
EOF
```

作った直後は、最初のスナップショットを作るため、1分ほど準備中のままです。
準備ができるまで待ちます。

```bash
kubectl wait agent/my-first-agent -n kagent --for=condition=Ready --timeout=300s
```

`condition met` と出たら準備完了です。準備中に会話を作ろうとすると、次のエラーになります。

```console
Error: create Session: rpc error: code = FailedPrecondition desc = Agent does not have a ready prepared revision
```

:::note warn
しばらく待っても準備が終わらないときは、Agent の状態を見ます。

```bash
kubectl get agent my-first-agent -n kagent -o jsonpath='{.status.conditions}' | jq
```

`Ready` の `message` に `golden build failed (GoldenActorCrashed)` と出ていたら、スナップショットを RustFS に保存できていません。
`kubectl get pods -n ate-system | grep rustfs` で、RustFS が `Running` になっているかを確認してください（5-3）。
RustFS が動き出せば、コントローラが再試行を続けているので、Agent を作り直さなくても `Ready` になります。
:::

CLI から話しかけてみます。まず会話（セッション）を作ります。

```bash
export SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
echo "${SESSION_ID}"
```

`01a22b43-...` のような ID が表示されれば OK です。
何も表示されない場合は会話を作れていないので、話しかける前に Agent の準備ができているか（上の `kubectl wait`）を確認してください。
ID が空のまま次に進むと、`unknown command "What is 2+2?"` のような分かりにくいエラーになります。

話しかけます。

```bash
kagent agent invoke --session $SESSION_ID --task "What is 2+2?"
```

```bash
kagent agent invoke --session $SESSION_ID --task "What did I just ask you?"
```

```console
2 + 2 = 4.
You asked **“What is 2 + 2?”**
```

2回目の質問に、1回目の内容を踏まえて答えれば、会話（Actor）が続いています。

---

## 8. UI を LoadBalancer で開く

手元のブラウザから UI を見るために、UI の Service を LoadBalancer にします。
（作業用 VM で `kubectl port-forward` を動かし、SSH のポートフォワードで手元から見る方法もあります）

:::note alert
kagent の UI と API（`kagent-controller` の 8083 番）には、**既定で認証がありません**。

- 公開するのは UI（`kagent-ui`）だけにする
- `loadBalancerSourceRanges` で、接続元を自分の PC の IP に絞る
- 8083 番はクラスタの外に出さない
:::

接続元の IP は、**ブラウザを使う手元の PC のグローバル IP** にします。
作業用 VM の IP を指定すると、つながりません。

OKE では、LoadBalancer への変更を何回かに分けて当てると、LB の作成が `409 Token Collision` で止まることがありました。
**シェイプの指定と type の変更は、1回のパッチにまとめます。**

まず、手元の PC の IP を変数に入れます。

```bash
MYIP="<手元の PC のグローバル IP>"
echo "${MYIP}"    # 空でないこと
```

UI の Service を LoadBalancer にします。

```bash
kubectl -n kagent patch svc kagent-ui -p "{
  \"metadata\": {\"annotations\": {
    \"service.beta.kubernetes.io/oci-load-balancer-shape\": \"flexible\",
    \"service.beta.kubernetes.io/oci-load-balancer-shape-flex-min\": \"10\",
    \"service.beta.kubernetes.io/oci-load-balancer-shape-flex-max\": \"10\"
  }},
  \"spec\": {
    \"type\": \"LoadBalancer\",
    \"loadBalancerSourceRanges\": [\"${MYIP}/32\"]
  }
}"
```

LB ができるのを待ちます。1〜2分かかり、その間 `EXTERNAL-IP` は `<pending>` です。

```bash
kubectl -n kagent get svc kagent-ui -w
```

`EXTERNAL-IP` に IP が付いたら `Ctrl+C` で止め、ブラウザで `http://<EXTERNAL-IP>:8080` を開きます。
開けない場合は、`MYIP` が手元の PC の IP になっているか（VM の IP になっていないか）を確認してください。
左のメニューの「Agents」を開くと、次のような画面になります。

![kagent 1.0 の UI の Agents 画面](https://raw.githubusercontent.com/cyberblack28/kagent-demo/main/next-season/images/kagent-ui-agents.png)

1.0 の UI では、画面の上の「Overview」に、エージェントの構成が図で示されています。

- **AgentTemplate**（モデル、プロンプト、ツール）と **Harness**（実行環境、イメージ、WorkerPool）を組み合わせたものが **Agent**
- エージェントとの1つの会話が **Session** で、Agent Substrate の **Actor** として動く

この記事の最初に整理した構成が、そのまま UI にも表れています。
右上には「New Agent」「New Template」「New Harness」のボタンがあり、UI からもそれぞれを作れます。
左のメニューにも、Schedules（定期実行）、Policies、Substrate など、1.0 で増えた項目が並んでいます。

一覧には、7 章で作った `my-first-agent` が表示されています。
Template は `my-first-template`、Harness は `my-first-harness`、Status は `Ready` です。
「Visible conversations」が「1 conversation」になっているのは、7 章で CLI から作った会話です。

`my-first-agent` を選んで話しかけると、OCI Generative AI の gpt-oss-120b が答えてくれます。

接続元の IP だけを変えたいとき（LB は作り直しになりません）：

```bash
kubectl -n kagent patch svc kagent-ui -p "{\"spec\":{\"loadBalancerSourceRanges\":[\"${MYIP}/32\"]}}"
```

:::note info
`helm upgrade` で kagent を更新すると、`kagent-ui` の Service は ClusterIP に戻ります。そのときはパッチを当て直してください。
:::

---

## 9. 後片付け

エージェントを消します。Agent を消しても、会話（セッション）は残ります。会話も消したい場合は、エージェントを消す前に、次のコマンドで消します。

```bash
kagent agent session list -o json \
  | jq -r '.sessions[] | select(.agent.ref.namespace == "kagent" and .agent.ref.name == "my-first-agent") | .id' \
  | xargs -r -n1 kagent agent session delete
```

```bash
kubectl delete agent my-first-agent -n kagent
kubectl delete agenttemplate my-first-template -n kagent
kubectl delete harness my-first-harness -n kagent
```

クラスタごと消す場合は、**先に LoadBalancer の Service を ClusterIP に戻して**、OCI の LB を消しておきます。
Service が作った LB は、クラスタを消すときに残ってしまうことがあるためです。

```bash
kubectl -n kagent patch svc kagent-ui -p '{"spec":{"type":"ClusterIP","loadBalancerSourceRanges":null}}'
kubectl -n kagent get svc kagent-ui
```

同じ理由で、PVC も消しておきます。PVC を消すと、RustFS などが使っている OCI のブロックボリュームも削除されます。

```bash
kubectl delete pvc --all -n ate-system
kubectl delete pvc --all -n kagent
kubectl get pvc -A
```

コンソールで LB とブロックボリュームが消えたことを確認してから、OKE クラスタを削除します。

---

## おわりに

環境構築編として、OKE 1.37.1 の上に kagent 1.0 と Agent Substrate を入れ、OCI Generative AI とつないで、エージェントと会話できるところまで進めました。
OKE で試すときは、**短いイメージ名、443 番ポート、RustFS のボリュームの3点**を押さえておけば、あとは公式の手順どおりに進められます。

これで土台が整いました。Agent Substrate の面白いところはここからです。
次回は、この環境で実際にエージェントを動かしながら、Agent Substrate ならではの動きを見ていきます。

お楽しみに。

---

## 参考

- [kagent 公式ドキュメント](https://kagent.dev/docs/kagent/latest/)
- [kagent（GitHub）](https://github.com/kagent-dev/kagent)
- [Agent Substrate（GitHub）](https://github.com/kagent-dev/substrate)
- [Container Engine for Kubernetes（OKE）のドキュメント](https://docs.oracle.com/ja-jp/iaas/Content/ContEng/home.htm)
- [OCI Generative AI のドキュメント](https://docs.oracle.com/ja-jp/iaas/Content/generative-ai/home.htm)
