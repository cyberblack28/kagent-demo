# kagent 1.0 を OKE で動かす（検証用の手順）

次回の OCHaCafe（テーマ：kagent 1.0・Agent Substrate・OpenShell）に向けて、
OKE 上で kagent 1.0 と Agent Substrate が動くかを確かめるための手順です。

- 作成日：2026-11-24
- 対象：kagent v1.0.0、Agent Substrate v1.0.0、OKE（Kubernetes 1.37.1）
- 出典：kagent 公式ドキュメント（https://kagent.dev/docs/kagent/latest/）の
  Installation / Your first agent / BYO OpenAI-compatible / Tune Agent Substrate、
  OKE 公式ドキュメント
- **この手順は、公式ドキュメントをもとに組み立てたもので、まだ実機では試していません。**
  「要確認」と書いた箇所は、ドキュメントに記載がないか、OKE で通るか分からない部分です。

---

## 0. 全体の流れ

| # | やること | ねらい |
|---|---|---|
| 1 | OKE クラスタを作る | 1.37.1 ＋ Oracle Linux 9 ＋ VCN ネイティブの Pod ネットワーク |
| 2 | 前提を確認する | API、カーネル、cgroup、トークンの発行者（issuer） |
| 3 | kagent 1.0 を入れる | まずは評価向けの CLI（`kagent install`）で入れる |
| 4 | OCI Generative AI をつなぐ | ModelConfig を作る |
| 5 | 最初のエージェントを動かす | Harness ＋ AgentTemplate ＋ Agent |
| 6 | Substrate の動きを見る | WorkerPool、Actor、Suspend / Resume |
| 7 | 後片付け | |

作業マシン：コマンドは bash 前提です。
OCI Cloud Shell は `kubectl port-forward` が使えないため（前回の経験）、
**OCI 上の作業用 VM（Ubuntu 24.04）** から実行します。準備は次の章のとおりです。

---

## 準備：作業用 VM（Ubuntu 24.04）

kubectl・helm・oci を打つための VM です。OpenShell をローカル（Docker）で試すのにも使います。

### VM を作る

| 項目 | 設定 | 理由 |
|---|---|---|
| イメージ | Canonical Ubuntu 24.04 | Docker を公式手順で入れられる。カーネルが 6.8 系で、OpenShell の前提（6.2 以上）を満たす見込み |
| シェイプ | VM.Standard.E5.Flex、2 OCPU / 16GB 程度（x86） | OpenShell の sandbox を数個動かせる余裕を持たせる |
| ネットワーク | OKE と同じ VCN のパブリックサブネット（SSH 用） | OKE の API エンドポイントに届けばよい |

ログインしたら、カーネルを確認します。

```bash
uname -r    # 6.2 以上か
```

注意：OCI の Ubuntu イメージは、OS の iptables で外からの通信をかなり絞っています。
VM で何かを公開するときは、セキュリティリストに加えて iptables も確認する。
UI などは SSH のポートフォワードで手元から見るのが簡単です（後述）。

### 基本ツール

```bash
sudo apt-get update
sudo apt-get install -y git jq curl unzip ca-certificates gnupg python3-venv postgresql-client
psql --version    # 15 以上か（Ubuntu 24.04 は 16 の見込み）。Helm でのインストールで使う
```

### OCI CLI

```bash
bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)"
exec -l $SHELL
oci --version
```

認証は次のどちらか。

- **インスタンス・プリンシパル（おすすめ）**：VM にキーを置かずに済む。
  動的グループで VM を指定し、OKE などを操作するポリシーを付ける（ポリシーの具体的な文は要確認）。
  使うときは環境変数を設定する。

  ```bash
  echo 'export OCI_CLI_AUTH=instance_principal' >> ~/.bashrc
  source ~/.bashrc
  oci iam region list --output table    # 認証が通るか
  ```

- **API キー**：`oci setup config` で設定する。

### kubectl（1.37）

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
kubectl version --client
```

### Helm 3

kagent 1.0 の手順は Helm 3 が前提です。

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

### Docker（OpenShell をローカルで試す用）

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
# 一度ログアウトして入り直してから
docker run --rm docker.io/library/hello-world
```

### kagent CLI と kubectl-ate

```bash
curl https://raw.githubusercontent.com/kagent-dev/kagent/refs/heads/main/scripts/get-kagent | bash -s -- --version v1.0.0
kagent version

curl -fsSL -o kubectl-ate \
  "https://github.com/kagent-dev/substrate/releases/download/v1.0.0/kubectl-ate-$(uname -s | tr '[:upper:]' '[:lower:]')-$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')"
chmod +x kubectl-ate && sudo mv kubectl-ate /usr/local/bin/
kubectl ate --help
```

OpenShell の CLI は、公式 README のインストール手順で入れる（ここでは未記載。リリースが頻繁なので、入れる時点の手順に従う）。

### OKE の kubeconfig（クラスタを作った後）

```bash
oci ce cluster create-kubeconfig \
  --cluster-id <クラスタの OCID> \
  --file $HOME/.kube/config \
  --region <リージョン> \
  --token-version 2.0.0 \
  --kube-endpoint PUBLIC_ENDPOINT
kubectl get nodes
```

インスタンス・プリンシパルで認証している場合、kubeconfig がトークンを取るときも
`OCI_CLI_AUTH=instance_principal` が効いている必要がある（要確認）。

### 手元のブラウザで UI を見る

VM で port-forward を動かし、手元の PC から SSH でつなぐ。

```bash
# VM で
kubectl port-forward -n kagent svc/kagent-ui 8082:8080

# 手元の PC で（別ターミナル）
ssh -L 8082:localhost:8082 ubuntu@<VM のパブリック IP>
# ブラウザで http://localhost:8082
```

---

## 1. OKE クラスタを作る

| 項目 | 設定 | 理由 |
|---|---|---|
| Kubernetes バージョン | **1.37.1** | Agent Substrate は 1.37 以上が必須（PodCertificateRequest / ClusterTrustBundle を使う） |
| ネットワークの種類（CNI） | **VCN ネイティブの Pod ネットワーク** | 後で OpenShell を入れるときに Calico（NetworkPolicy）が必要。OKE では flannel と Calico の併用はサポート外。CNI はクラスタ作成後に変えられない（公式ドキュメントに明記） |
| ノードのイメージ | **Oracle Linux 9.8 の OKE 1.37.1 用イメージ** | カーネルが新しい見込み（Substrate のイメージキャッシュは Linux 6.7 以上、OpenShell は 6.2 以上が目安） |
| ノードのシェイプ | VM.Standard.E5.Flex など、4 OCPU / 32GB × 3台 程度 | 1エージェントあたり既定で CPU 1 / メモリ 1Gi。Worker の数を増やして試すため余裕を持たせる |
| 外向き通信 | NAT ゲートウェイあり | ghcr.io からのイメージ取得、gVisor の取得（公開 GCS）、OCI Generative AI への通信に必要 |
| ノードの種類 | マネージドノード（仮想ノードは不可） | Calico は仮想ノードに非対応 |

CNI の既定値は、作り方によって違います。

| 作り方 | CNI | 補足 |
|---|---|---|
| コンソールのクイック作成 | VCN ネイティブ（の見込み） | CNI を選ぶ項目がない。コンソールの既定は 2022年7月以降 VCN ネイティブ |
| コンソールのカスタム作成 | 選べる（VCN ネイティブ / flannel） | 「ネットワークの種類」で VCN ネイティブを選ぶ |
| API / CLI / Terraform | **flannel が既定** | VCN ネイティブを明示的に指定する（CLI なら `--cluster-pod-network-options` で `OCI_VCN_IP_NATIVE`。要確認） |

クイック作成で作った場合も、作成後にコンソールのクラスタ詳細で CNI が VCN ネイティブになっているかを確認する。

補足：

- OKE 1.37 から、LoadBalancer の Service は既定で帯域 100Mbps の flexible LB になります。
  また、LB のアノテーションで参照する TLS の Secret は Service と同じ namespace に置く必要があります。
- OKE のノード（CRI-O）は、イメージ名を省略形で書くと失敗します（`docker.io/library/...` のように完全な名前で書く）。

kubeconfig を取得したら、つながることを確認します。

```bash
kubectl version
kubectl get nodes -o wide
```

---

## 2. 前提を確認する

### 2-1. Substrate が使う API が有効か

```bash
kubectl api-resources --api-group=certificates.k8s.io
```

次の3行が出れば OK です（公式ドキュメントの期待値）。

```console
certificatesigningrequests     csr   certificates.k8s.io/v1   false   CertificateSigningRequest
clustertrustbundles                  certificates.k8s.io/v1   false   ClusterTrustBundle
podcertificaterequests               certificates.k8s.io/v1   true    PodCertificateRequest
```

**要確認**：OKE 1.37.1 で既定で有効になっているか。出なければ、ここで止めて調べる。

### 2-2. ノードのカーネルと cgroup

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')

# カーネルのバージョン（6.7 以上か）：KERNEL-VERSION 列を見る
kubectl get nodes -o wide

# cgroup v2 か（cgroup2fs と出れば v2）
# chroot /host を付けないと、コンテナ側を見て UNKNOWN になる
kubectl debug node/${NODE} -it --image=docker.io/library/busybox:1.36 -- chroot /host stat -fc %T /sys/fs/cgroup
```

終わったら、debug 用の Pod をまとめて消しておきます。

```bash
kubectl get pods -o name | grep node-debugger | xargs -r kubectl delete
```

確認結果（2026-11-27）：OKE 1.37.1 のノード（Oracle Linux 9.8）は、カーネル 6.12（UEK 8）、cgroup v2、
CRI-O 1.37.1。certificates.k8s.io/v1 の ClusterTrustBundle と PodCertificateRequest は既定で有効。

### 2-3. トークンの発行者（issuer）

Helm で入れる場合（4 章の本番向けの手順）に、どちらの設定を使うかが変わります。CLI で入れる場合も、念のため控えておきます。

```bash
kubectl get --raw /.well-known/openid-configuration | jq -r .issuer
```

- `https://kubernetes.default.svc...` のようなクラスタ内の URL → 「クラスタ内の発行者」の設定
- インターネットから見える URL → 「外部の発行者」の設定

**要確認**：OKE がどちらを返すか。

---

## 3. kagent 1.0 を入れる（評価向け：`kagent install`）

CLI で入れると、CRD、Agent Substrate、PodCertificate のコントローラ、開発用の PostgreSQL、kagent がまとめて入ります。
開発用の PostgreSQL とオブジェクトストレージ（RustFS）は**永続性がない**ので、検証専用です。

### 3-1. CLI を入れる

```bash
curl https://raw.githubusercontent.com/kagent-dev/kagent/refs/heads/main/scripts/get-kagent | bash -s -- --version v1.0.0
kagent version
```

### 3-2. 設定ファイルを作る

```bash
cat > kagent-values.yaml <<EOF
config:
  server:
    grpcReflection: true
EOF

cat > kagent-config.yaml <<EOF
install:
  kagent:
    valuesFiles: [kagent-values.yaml]
EOF
```

クラスタの DNS ドメインが `cluster.local` 以外の場合だけ、`kagent-values.yaml` に次を足します（OKE は通常 `cluster.local`）。

```yaml
global:
  clusterDomain: <ドメイン>
```

### 3-3. インストール

CLI はモデルプロバイダーの API キーを環境変数から読みます。公式の例は OpenAI です。
今回は OpenAI を使わず OCI Generative AI（シカゴ）だけを使うので、**ダミーの値**で入れます。
OCI のキーを入れると、既定の `default-model-config`（OpenAI 向け）を使ったときに、OCI のキーが OpenAI に送られてしまうためです。

```bash
export OPENAI_API_KEY="dummy"
kagent --config kagent-config.yaml install --namespace kagent
kubectl rollout status deployment/kagent-controller -n kagent --timeout=300s
```

ダミーの値で install が失敗した場合は、エラーを見て対応を考える（要確認）。

### 3-3b. OKE で必要な対処（2026-11-27 に実機で確認）

OKE のノード（CRI-O）では、`kagent install` がそのままでは通らない。原因と対処は次の2つ。

**(1) 短いイメージ名が `ImageInspectError` になる**

同梱の PostgreSQL と、Substrate のチャートが使うイメージの一部が、`docker.io/` を省いた短い名前になっている。

- PostgreSQL：CLI の設定ファイルで完全な名前を指定する（install の前に入れておく）

  ```yaml
  # kagent-config.yaml
  install:
    bundledPostgresImage: docker.io/library/postgres:18-alpine@sha256:9a8afca54e7861fd90fab5fdf4c42477a6b1cb7d293595148e674e0a3181de15
    kagent:
      valuesFiles: [kagent-values.yaml]
  ```

- Substrate：CLI からは Substrate のチャートに値を渡せないので、install が止まった後に `helm upgrade` で上書きする。
  `rustfs-bucket-init` の Job は中身を変更できないので、先に消す。

  ```bash
  cat > substrate-images.yaml <<EOF
  images:
    rustfs: docker.io/rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b
    awsCli: docker.io/amazon/aws-cli:2.38.5@sha256:c8156a0e74e13929a42d7e60f0d4e14e7d28d980cd21822505d4bff80e5460c1
    busybox: docker.io/library/busybox:1.36
  EOF

  kubectl -n ate-system delete job rustfs-bucket-init --ignore-not-found
  helm upgrade substrate oci://ghcr.io/kagent-dev/substrate/helm/substrate \
    --version 1.0.0 --namespace ate-system \
    --reuse-values -f substrate-images.yaml
  ```

**(2) ate-api-server が 443 番ポートを開けず CrashLoopBackOff になる**

ログに `listen tcp 0.0.0.0:443: bind: permission denied` が出る。
Substrate 1.0 の制御プレーンは root 以外のユーザーで動くが、CRI-O では Pod の中で 1024 番より小さいポートを開けない。
チャートに設定がないので、Deployment に直接 sysctl を足す。

```bash
kubectl -n ate-system patch deployment ate-api-server -p \
  '{"spec":{"template":{"spec":{"securityContext":{"sysctls":[{"name":"net.ipv4.ip_unprivileged_port_start","value":"0"}]}}}}}'
kubectl -n ate-system rollout status deployment/ate-api-server --timeout=180s
```

このパッチは、その後の `helm upgrade`（`--reuse-values`）では消えなかった。念のため、upgrade の後に Pod が動いているか確認する。

**同じ問題が Worker（`kagent-default`）でも起きる。** ログは `while opening atunnel listener: listen tcp :443: bind: permission denied`。
Worker は root で動くが、capability を一度すべて外しているため `NET_BIND_SERVICE` がない。
Worker の Deployment は WorkerPool から自動で作られ、WorkerPool の `spec.template` には securityContext や sysctl を書けないので、パッチでは直せない。

**根本的な対処：全ノードの CRI-O に既定の sysctl を設定する**（containerd と同じ動きにする。これで ate-api-server のパッチも不要になる）

```bash
# 既存の設定とぶつからないか（default_sysctls: none と出ればよい）
kubectl debug node/<ノード名> -it --image=docker.io/library/busybox:1.36 -- \
  chroot /host sh -c 'ls /etc/crio/crio.conf.d/; grep -rn default_sysctls /etc/crio/ || echo "default_sysctls: none"'

# 全ノードに設定して CRI-O を再起動（再起動中に出力が切れることがあるが、設定は入る）
for N in $(kubectl get nodes -o jsonpath='{.items[*].metadata.name}'); do
  kubectl debug node/${N} -it --image=docker.io/library/busybox:1.36 -- \
    chroot /host sh -c 'printf "[crio.runtime]\ndefault_sysctls = [\n  \"net.ipv4.ip_unprivileged_port_start=0\",\n]\n" > /etc/crio/crio.conf.d/99-unprivileged-ports.conf && systemctl restart crio && systemctl is-active crio'
done

# 確認（各ノードで設定内容と active が出ること）
for N in $(kubectl get nodes -o jsonpath='{.items[*].metadata.name}'); do
  kubectl debug node/${N} -it --image=docker.io/library/busybox:1.36 -- \
    chroot /host sh -c 'cat /etc/crio/crio.conf.d/99-unprivileged-ports.conf; systemctl is-active crio'
done

# Worker を作り直す
kubectl delete pod -n kagent -l ate.dev/worker-pool=kagent-default
kubectl get pods -o name | grep node-debugger | xargs -r kubectl delete
```

注意：ノードが入れ替わる（スケール、アップグレード）と、新しいノードにはこの設定がない。
恒久的にするには、ノードプールの cloud-init に同じ設定を入れる（要対応）。

**注意**：Substrate をこの方法で直した後に `kagent install` を再実行すると、既定の値で入れ直される可能性がある。
kagent 本体は、`kagent install --dry-run` で書き出した Helm コマンドのうち、kagent の部分だけを実行する。

**(3) kagent 本体を入れる（2026-11-27 に成功）**

```bash
export OPENAI_API_KEY="dummy"
kagent --config kagent-config.yaml install --namespace kagent --dry-run --output-dir ./kagent-install
# install.sh の最後の行（kagent のチャート）だけを実行する。それより前は導入済み
kubectl get namespace kagent --show-labels    # ate.dev/api-access=true が付いていること
cd ~/kagent-install
helm upgrade --install kagent oci://ghcr.io/kagent-dev/kagent/helm/kagent \
  --version 1.0.0 --namespace kagent \
  --wait --wait-for-jobs --history-max 2 --timeout 12m \
  -f values/kagent.yaml \
  --set-string providers.openAI.apiKey="${OPENAI_API_KEY}"
```

`values/kagent.yaml` には、Substrate の接続先（`api.ate-system.svc:443`、`atenet-router`）と、
WorkerPool `kagent-default`（`ateworker-gvisor:v1.0.0`）を作る設定が入っている。

**要確認**：OCI Generative AI だけを使う場合、ここで何を渡すか。
既定の `default-model-config` は OpenAI 向けに作られる想定なので、
OCI Generative AI は 4 章で別の ModelConfig として作ります。
OpenAI のキーがない場合に、ダミーの値で install が通るかは試して確認する。

### 3-4. 入ったものを確認する

```bash
kubectl get pods -n kagent        # kagent-controller / kagent-default / kagent-postgresql / kagent-tools / kagent-ui
kubectl get pods -n ate-system    # ate-api-server / ate-controller / atelet / atenet-egress / atenet-router / rustfs など
kubectl get workerpools -n kagent # kagent-default が READY、SANDBOXCONFIG が gvisor-default
kubectl get sandboxconfigs        # gvisor-default
```

`rustfs-bucket-init` の Job は `Completed`、それ以外は `Running` になっていれば OK です。

うまくいかないときに見る場所：

- `atelet` が起動しない → ノードのカーネルや、gVisor の取得（公開 GCS への外向き通信）を疑う
- コントローラが `context deadline exceeded` → kagent の namespace に `ate.dev/api-access=true` のラベルがあるか
- エージェントが `RuntimePreparationFailed (PermissionDenied)` → Substrate 側の `bootstrapOwners` の設定

---

## 4. OCI Generative AI をつなぐ

前回のデモと同じく、OpenAI 互換のエンドポイントを使います。

```bash
export OCI_GENAI_API_KEY="<OCI Generative AI の API キー>"
kubectl create secret generic kagent-oci-genai -n kagent \
  --from-literal=OCI_GENAI_API_KEY="${OCI_GENAI_API_KEY}"
```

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
    baseUrl: https://inference.generativeai.us-chicago-1.oci.oraclecloud.com/openai/v1
EOF
```

OKE はロンドンですが、OCI Generative AI はシカゴを使います（API キーで使えるリージョンにロンドンは含まれないため）。

注意：

- OCI のドキュメントには、OpenAI 互換のベース URL が2通り書かれています
  （`/openai/v1` と `/20231130/actions/v1`）。通る方を使う。
- API キーで使えるのは、フランクフルト、ハイデラバード、大阪、アッシュバーン、シカゴ、フェニックスの6リージョンだけです。
- **要確認**：kagent 1.0 では、モデルへの通信は Substrate の出口（atenet-egress）を通り、
  認証情報は出口で差し込まれる仕組みです。ModelConfig の Secret がそのまま出口で使われるか、
  OCI のホストへの外向き通信に許可（EgressPolicy）が要るかを確認する。

---

## 5. 最初のエージェントを動かす

公式の「Your first agent」をもとに、モデルだけ OCI Generative AI に替えています。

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

準備ができたか確認します。作った直後は、snapshot を作るため1分ほど `False` のままです。

```bash
kagent agent get my-first-agent
kubectl get agent my-first-agent -n kagent -o jsonpath='{.status.conditions}' | jq
```

会話を作って話しかけます。

```bash
export SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
kagent agent invoke --session $SESSION_ID --task "What is 2+2?"
kagent agent invoke --session $SESSION_ID --task "What did I just ask you?"
```

2回目の質問に1回目の内容を踏まえて答えれば、会話が続いています。

---

## 6. Substrate の動きを見る（デモの下見）

### 6-1. 会話が増えても Pod は増えないこと

```bash
# 会話を10個作る
for i in $(seq 1 10); do
  kagent agent session create --agent my-first-agent -o json | jq -r '.session.id'
done

kubectl get pods -n kagent -l <WorkerPool の Pod のラベル>   # Worker Pod の数は変わらないはず
kubectl get workerpools -n kagent
```

**要確認**：Worker Pod を絞り込むラベルと、Actor の一覧や状態（RUNNING / SUSPENDED）を見る方法。
`kubectl ate` プラグイン（`kubectl-ate`）で見られる見込み。

```bash
curl -fsSL -o kubectl-ate \
  "https://github.com/kagent-dev/substrate/releases/download/v1.0.0/kubectl-ate-$(uname -s | tr '[:upper:]' '[:lower:]')-$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')"
chmod +x kubectl-ate && sudo mv kubectl-ate /usr/local/bin/
kubectl ate --help
```

### 6-2. 承認待ちで Suspend すること

`requireApproval` を付けたツールを持つエージェントを作り、承認待ちの間に Actor が SUSPENDED になること、
承認後に続きから動くことを確かめる（デモ D1 の下見）。
ツールの割り当て（`mcp` と `requireApproval`）と、承認の操作（UI または A2A の拡張）は別途手順を作る。

### 6-3. UI を開く

```bash
kubectl port-forward -n kagent svc/kagent-ui 8082:8080
# ブラウザで http://localhost:8082
```

注意：API（`kagent-controller` の 8083）は既定で認証なし（`insecure`）です。
LoadBalancer で公開するなら UI だけにし、接続元の IP を絞る。8083 はクラスタの外に出さない。

**LoadBalancer で UI を公開する（2026-11-27 に成功）**

```bash
# 手元の PC（ブラウザを使う側）のグローバル IP。VM で curl ifconfig.me をすると VM の IP になるので注意
MYIP="<手元の PC のグローバル IP>"
echo "${MYIP}"

# 変更は1回のパッチにまとめる（OKE で LB の Token Collision を避けるため）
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
kubectl -n kagent get svc kagent-ui -w
# ブラウザで http://<EXTERNAL-IP>:8080
```

接続元の IP だけ変えるとき（LB は作り直しにならない）：

```bash
kubectl -n kagent patch svc kagent-ui -p "{\"spec\":{\"loadBalancerSourceRanges\":[\"${MYIP}/32\"]}}"
```

`helm upgrade` で kagent を更新すると、Service は ClusterIP に戻るので、パッチを当て直す。

---

## 7. 後片付け

Agent を消しても、会話（セッション）は残る。会話も消したい場合は、エージェントを消す前に次のコマンドで消す。

```bash
kagent agent session list -o json \
  | jq -r '.sessions[] | select(.agent.ref.namespace == "kagent" and .agent.ref.name == "my-first-agent") | .id' \
  | xargs -r -n1 kagent agent session delete
```

```bash
kubectl delete agent my-first-agent -n kagent
kubectl delete agenttemplate my-first-template -n kagent
kubectl delete harness my-first-harness -n kagent

# kagent と Substrate を消す（要確認：何が消えるか）
kagent uninstall
```

最後に OKE クラスタを削除します。

---

## 参考：本番向け（Helm）で入れる場合

評価が終わって本番に近い構成を作るときは、Helm の手順に切り替えます。主な違いは次のとおりです。

- PostgreSQL は自前で用意する（15 以上、空のデータベース）。kagent 用と Substrate 用のロールとスキーマを
  公式のスクリプトで作り、接続文字列を Secret にする。OCI Database with PostgreSQL が候補（要確認）
- CA と JWT のプールを `kubectl ate admin` で作る（外向きの HTTPS 用の CA も必須）
- API 認証の設定は、2-3 で調べた issuer の種類で分岐する
- Helm チャートは5つ（`kagent-crds`、`substrate-crds`、`substrate-podcert`、`substrate-atelet`、`substrate`）と `kagent` の順に入れる
- snapshot は外部のバケットに置ける。OCI Object Storage の S3 互換 API が使えるかは要確認

詳細は公式の Installation ページの「Helm」の手順を参照。

---

## 要確認の一覧

1. ~~OKE 1.37.1 で PodCertificateRequest / ClusterTrustBundle が有効か（2-1）~~ → 有効（2026-11-27 確認）
2. ~~OL9 ノードのカーネルのバージョンと cgroup v2（2-2）~~ → 6.12 と cgroup v2（2026-11-27 確認）
3. ~~OKE のトークンの発行者の種類（2-3）~~ → `https://kubernetes.default.svc.cluster.local`（クラスタ内の発行者、2026-11-27 確認）
4. ~~OCI Generative AI だけで `kagent install` が通るか（3-3）~~ → `OPENAI_API_KEY=dummy` で可。ただし OKE では 3-3b の対処が必要（2026-11-27）
5. ~~ModelConfig の API キーと、Substrate の出口（atenet-egress）での認証情報の扱い、外向き通信の許可（4）~~ → 追加設定なしで OCI Generative AI（シカゴ、gpt-oss-120b）と会話できた。Agent の `EgressPoliciesApplied` も True（2026-11-27）
6. Worker Pod のラベルと、Actor の状態の見方（6-1）
7. `kagent uninstall` で何が消えるか（7）
8. クイック作成の CNI が実際に VCN ネイティブになるか、CLI でのフラグ名（1）
9. 作業用 VM のインスタンス・プリンシパル用のポリシーの文と、kubeconfig のトークン取得での認証（準備）
10. OpenShell の CLI のインストール手順（準備）
