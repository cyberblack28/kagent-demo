# OpenShell on OKE 検証手順書（kagent 1.0 環境に追加）

> 検証用のメモです。Qiita 記事（別枠）の下書きのもとにします。
> ⚠️ が付いた所は、ドキュメントだけで書いていて、まだ実機で確かめていない部分です。

## 前提

- 「kagent 1.0 + Agent Substrate with OCI Generative AI on OKE（環境構築編）」の環境をそのまま使う
  - OKE 1.37.1 / **VCN ネイティブの Pod ネットワーク** / Oracle Linux 9.8（6.12 UEK8）/ CRI-O
  - 4 章の CRI-O `default_sysctls` の設定が済んでいる
- 作業用 VM（manage）の `~/kagent-oke` で作業する

## バージョン（2026-12-04 時点）

| もの | バージョン | 置き場所 |
|---|---|---|
| Calico（ポリシー専用） | 3.33.0（OKE 1.37 で Oracle がテスト済み） | `raw.githubusercontent.com/projectcalico/calico` |
| agent-sandbox コントローラー | v1.0.13（2026-12-03） | `github.com/kubernetes-sigs/agent-sandbox` |
| OpenShell | v0.1.11（2026-12-01） | チャート `oci://quay.io/ai-openshell/charts/openshell` |

OpenShell はほぼ毎週リリースがあります。書く直前にもう一度確かめます。
v0.1.10 で、イメージの置き場所が ghcr.io から quay.io に移っています。

## 全体の流れ

| 章 | やること |
|---|---|
| 0 | 今のクラスタの確認 |
| 1 | Calico（ポリシー専用）を入れて、NetworkPolicy を効かせる |
| 2 | kagent が今までどおり動くかを確かめる |
| 3 | agent-sandbox コントローラーを入れる |
| 4 | OpenShell（ゲートウェイ）を Helm で入れる |
| 5 | OpenShell CLI を入れて、ゲートウェイにつなぐ |
| 6 | サンドボックスを作ってみる |
| 7 | OCI Generative AI を使う（独自のプロファイル） |
| 8 | 後片付け |

---

## 0. 今のクラスタの確認

```bash
kubectl get nodes -o wide                        # KERNEL-VERSION が 6.2 以上（Landlock ABI 3）
kubectl get ds -n kube-system -o name           # vcn-native が出ること、flannel が出ないこと
kubectl get storageclass                         # (default) が付いた StorageClass があること
kubectl get networkpolicy -A                     # 1 章の前の状態を記録しておく
```

実機（2026-12-04）での結果:

- カーネル `6.12.0-206.104.4.4.el9uek`、CRI-O 1.37.1、既定の StorageClass は `oci-bv`
- **NetworkPolicy はすでに 11 個ある**（Agent Substrate が作ったもの。VCN ネイティブの CNI だけだと、まだ効いていない）
  - `ate-system`：`default-deny-ingress` と、各コンポーネント用の許可ルール（ate-api-server、atelet、atenet-egress、rustfs など）
  - `kagent`：`substrate-kagent-default`（Worker 用）

Calico を入れると、これらが一斉に効き始めます。戻せるように、今の状態を保存しておきます。

```bash
cd ~/kagent-oke
kubectl get networkpolicy -A -o yaml > netpol-before-calico.yaml
```

agent-sandbox の CRD がすでに入っていないか、Substrate が Webhook を持っていないかを確認:

```bash
kubectl get crd | grep -E 'agents.x-k8s.io|ate' 
kubectl get validatingwebhookconfiguration,mutatingwebhookconfiguration
```

> Webhook が ate-system にあると、`default-deny-ingress` が効いたあと、OKE のコントロールプレーンから Webhook への通信が止まるおそれがある。

実機（2026-12-04）での結果:

- `agents.x-k8s.io` の CRD は無い → agent-sandbox を入れてもぶつからない
- Substrate の CRD は `ate.dev`（`sandboxconfigs` / `workerpools` / `csidriverconfigs`）、kagent は `api.kagent.dev`（`sandboxtemplates` / `agenttemplates` など）。名前に sandbox が付くが、グループが違うので別物
- Webhook は OKE のもの（`oke-resource-leak-protection`、`podreadinessgates-webhook`）だけ。ate-system には無いので、Calico を入れても Webhook の心配はない

---

## 1. Calico（ポリシー専用）を入れる

OKE の VCN ネイティブ CNI は、Pod に IP を割り当てますが、NetworkPolicy は効かせません。
OpenShell は NetworkPolicy でサンドボックスの通信を絞るので、Calico をポリシー専用で足します。
手順は Oracle のドキュメント「Example: Installing Calico and Setting Up Network Policies」どおりです。

### 1-1. マニフェストを取ってくる

```bash
cd ~/kagent-oke
curl -fsSL https://raw.githubusercontent.com/projectcalico/calico/v3.33.0/manifests/calico-policy-only.yaml \
  -o calico-policy-only.yaml
grep -n 'image:' calico-policy-only.yaml         # すべて docker.io/... など完全な名前であること
```

> ⚠️ 短いイメージ名（`calico/node:...` など）が出たら、`docker.io/` を付けて書き換える（CRI-O 対策）。

### 1-2. マニフェストを書き換える

**そのまま apply してはいけません。** `install-cni` の initContainer が Calico の CNI 設定をノードに書き込み、OCI の CNI とぶつかります。

Oracle のドキュメントで指示されている変更（`calico-node` DaemonSet）:

- `initContainers` を消す
- 環境変数 `FELIX_TYPHAK8SSERVICENAME` を消す
- `envFrom`（`kubernetes-services-endpoint` を参照するもの）を消す
- ボリューム `cni-bin-dir` / `cni-net-dir` / `cni-log-dir` を消す
- ボリュームマウント `cni-net-dir` / `cni-log-dir` を消す
- 環境変数を足す: `FELIX_INTERFACEPREFIX=oci`、`NO_DEFAULT_POOLS=true`、`FELIX_CHAININSERTMODE=Append`、`FELIX_IPTABLESMANGLEALLOWACTION=Return`
- （`FELIX_IPTABLESBACKEND=NFT` は Oracle Linux 8 のときだけ。今回は OL9 なので入れない）

Oracle のドキュメントの例は Calico 3.28 です。3.33 のマニフェストは、実機で見ると次のようになっていました（2026-12-04）。

| | 3.33 のマニフェスト | どうするか |
|---|---|---|
| initContainers | `cni-plugins`、`install-cni`、`ebpf-bootstrap` | 3つとも消す（Oracle の指示どおり、initContainers ごと消す） |
| ボリューム | `cni-bin-dir`、`cni-net-dir`、`cni-log-dir` に加え、`cni-plugins-stage`（3.33 で増えた） | 4つとも消す（`cni-plugins-stage` は消した initContainer だけが使う） |
| calico-node のマウント | `cni-net-dir`、`cni-log-dir` を含む | 2つを消す |
| 環境変数 | `FELIX_TYPHAK8SSERVICENAME` がある | 消す（Typha を通さず、API サーバーに直接つなぐ） |
| envFrom | `kubernetes-services-endpoint` | 消す |
| Typha の Deployment | ある | そのまま（使われないが害はない） |

手で書き換えると間違えやすいので、yq（mikefarah 版 v4）で書き換えます。

```bash
yq --version || { sudo wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 && sudo chmod +x /usr/local/bin/yq; }
```

元のファイルを残しておきます。

```bash
cp calico-policy-only.yaml calico-policy-only.orig.yaml
```

```bash
yq -i '
  (select(.kind == "DaemonSet" and .metadata.name == "calico-node") | .spec.template.spec) |= (
    del(.initContainers)
    | .volumes |= map(select(.name != "cni-bin-dir" and .name != "cni-net-dir" and .name != "cni-log-dir" and .name != "cni-plugins-stage"))
    | (.containers[] | select(.name == "calico-node")) |= (
        del(.envFrom)
        | .volumeMounts |= map(select(.name != "cni-net-dir" and .name != "cni-log-dir"))
        | .env |= map(select(.name != "FELIX_TYPHAK8SSERVICENAME"))
        | .env += [
            {"name": "FELIX_INTERFACEPREFIX", "value": "oci"},
            {"name": "NO_DEFAULT_POOLS", "value": "true"},
            {"name": "FELIX_CHAININSERTMODE", "value": "Append"},
            {"name": "FELIX_IPTABLESMANGLEALLOWACTION", "value": "Return"}
          ]
      )
  )
' calico-policy-only.yaml
```

書き換わったかを確認します。yq は複数のドキュメントがあるファイルで余計な行を出すことがあるので、calico-node の DaemonSet だけを取り出してから見ます。

```bash
yq 'select(.kind == "DaemonSet" and .metadata.name == "calico-node")' calico-policy-only.yaml \
  | yq '.spec.template.spec | {"init": .initContainers, "volumes": [.volumes[].name], "envFrom": .containers[0].envFrom, "mounts": [.containers[0].volumeMounts[].name], "env": [.containers[0].env[] | .name + "=" + (.value // "(ref)")]}'
```

- `init` と `envFrom` が `null`
- `volumes` と `mounts` に `cni-` で始まるものがない
- `env` に足した4つがあり、`FELIX_TYPHAK8SSERVICENAME` がない
- `CALICO_MANAGE_CNI=false`（マニフェストのまま）

ほかのリソースが壊れていないかも見ておきます（数が書き換える前と同じであること）。

```bash
yq 'select(.kind != null) | .kind + "/" + .metadata.name' calico-policy-only.orig.yaml | wc -l
yq 'select(.kind != null) | .kind + "/" + .metadata.name' calico-policy-only.yaml | wc -l
```

### 1-3. 入れる

```bash
kubectl apply -f calico-policy-only.yaml
kubectl -n kube-system rollout status ds/calico-node --timeout=5m
kubectl -n kube-system get pods -l k8s-app=calico-node -o wide
```

> ✅ 実機（2026-12-04）：calico-node ×3、calico-kube-controllers、calico-typha が 40 秒ほどで Running。ate-system / kagent の Pod は再起動なし。

### 1-4. NetworkPolicy が効くかを試す

> ✅ 実機（2026-12-04）：ポリシーなしでは nginx の HTML が返り、default-deny-ingress を入れると `wget: download timed out` になった。

```bash
kubectl create namespace np-test
kubectl -n np-test run web --image=docker.io/library/nginx:1.29-alpine --port=80 --expose
kubectl -n np-test wait pod/web --for=condition=Ready --timeout=120s
kubectl -n np-test run client --rm -it --restart=Never --image=docker.io/library/busybox:1.37 \
  -- wget -qO- -T 3 http://web | head -n 4     # 見える（ポリシーなし）
```

```bash
kubectl -n np-test apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
EOF
kubectl -n np-test run client --rm -it --restart=Never --image=docker.io/library/busybox:1.37 \
  -- wget -qO- -T 3 http://web               # タイムアウトすること（ポリシーが効いている）
```

```bash
kubectl delete namespace np-test
```

---

## 2. kagent が今までどおり動くかを確かめる

Calico を入れると、**今まで何もしていなかった NetworkPolicy が急に効き始めます。**
Agent Substrate（ate-system）や kagent が NetworkPolicy を持っていると、通信が止まるかもしれません。

```bash
kubectl get networkpolicy -A                     # 0 章で記録したものと見比べる
kubectl get pods -n ate-system
kubectl get pods -n kagent
```

Qiita 記事の 7 章と同じ手順で、会話できることを確かめます。

```bash
kubectl wait agent/my-first-agent -n kagent --for=condition=Ready --timeout=300s
export SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
echo "${SESSION_ID}"
```

```bash
kagent agent invoke --session $SESSION_ID --task "What is 2+2?"
```

> ⚠️ ここで 503 やタイムアウトになったら、ate-system の NetworkPolicy と atenet-egress のログを見る。

> ✅ 実機（2026-12-04）：Calico を入れたあとも、セッション作成と invoke（`4.`）が通った。Agent Substrate の NetworkPolicy 11 個は、OKE + Calico でもそのまま動く。

---

## 2-B. ノードで Landlock を有効にする（OKE で必須）

実機（2026-12-04）で、サンドボックスの Pod が次のエラーで止まった。

```
Error:   × Landlock ABI probe
  ╰─▶ Landlock ABI v3 or newer (Linux 6.2+) is required, but Landlock is not
      enabled (Landlock built into kernel but not in active LSM list)
```

OKE の OL9.8（6.12 UEK8）のカーネルは、Landlock を組み込んでいるが、起動時に有効にする LSM の一覧に入っていない。

```
lockdown,capability,yama,selinux,bpf,ima,evm     # /sys/kernel/security/lsm（3 台とも同じ）
lsm=: none                                       # /proc/cmdline に lsm= の指定は無い
```

カーネルの起動オプションに `lsm=` を足して、再起動する。
`lsm=` は既定の一覧を丸ごと置き換えるので、**今の一覧に landlock を足したもの**を書く（selinux を落とさない）。
ノードの中の設定なので、ノードを作り直すと消える（CRI-O の設定と同じ）。

### 手順（ノード 1 台ずつ）

失敗したサンドボックスは先に消しておく（drain の邪魔になるため）。

```bash
openshell sandbox delete hello
```

```bash
N=10.0.10.211        # 1 台目。2 台目、3 台目は名前を変えて同じ手順
kubectl drain ${N} --ignore-daemonsets --delete-emptydir-data --timeout=5m
```

```bash
kubectl debug node/${N} -it --image=docker.io/library/busybox:1.36 -- \
  chroot /host sh -c 'grubby --update-kernel=ALL --args="lsm=lockdown,capability,yama,selinux,bpf,landlock,ima,evm" && grubby --info=DEFAULT | grep ^args && systemctl reboot'
```

NotReady → Ready になるのを待つ（Ctrl+C で抜ける）。

```bash
kubectl get node ${N} -w
```

```bash
kubectl debug node/${N} -it --image=docker.io/library/busybox:1.36 -- chroot /host cat /sys/kernel/security/lsm
kubectl uncordon ${N}
kubectl get pods -o name | grep node-debugger | xargs -r kubectl delete
```

`landlock` が一覧に入っていれば OK。3 台とも終わったら、kagent が動くか（2 章）をもう一度確かめる。

> ⚠️ **1 台ごとに必ず uncordon してから次のノードへ。** 実機（2026-12-04）で 1 台目の uncordon を忘れたまま 3 台目を drain したら、ate-api-server の PodDisruptionBudget（maxUnavailable 1）で drain が止まった。代わりの Pod が `0/3 nodes are available: 1 Insufficient cpu, 2 node(s) were unschedulable` で Pending になり、Ready にならないため。`kubectl get nodes` で `SchedulingDisabled` が残っていないかを確かめてから進む。

> 恒久的にするなら、ノードプールのカスタム cloud-init で、CRI-O の設定と一緒に `grubby` を実行して再起動する方法がある（未検証）。

---

## 3. agent-sandbox コントローラーを入れる

OpenShell のチャートは、agent-sandbox の CRD とコントローラーを入れません。先に入れておきます。

```bash
curl -fsSL https://github.com/kubernetes-sigs/agent-sandbox/releases/download/v1.0.13/sandbox.yaml \
  -o agent-sandbox-v1.0.13.yaml
grep -n 'image:' agent-sandbox-v1.0.13.yaml      # 完全な名前（registry.k8s.io/... など）であること
kubectl apply -f agent-sandbox-v1.0.13.yaml
kubectl -n agent-sandbox-system get pods
kubectl get crd | grep agents.x-k8s.io
```

> ✅ 実機（2026-12-04）：URL はこのとおりで取れた。コントローラーのイメージは `registry.k8s.io/agent-sandbox/agent-sandbox-controller:v1.0.13`（完全な名前）。ほかの `image:` の行は CRD のスキーマの項目。
> 入るのは `sandboxes.agents.x-k8s.io`（v1beta1）の CRD 1つと、コントローラー 1 Pod だけ。

---

## 4. OpenShell（ゲートウェイ）を入れる

### 4-1. チャートのバージョンを確かめる

```bash
helm show chart oci://quay.io/ai-openshell/charts/openshell --version 0.1.11
helm show values oci://quay.io/ai-openshell/charts/openshell --version 0.1.11 > openshell-values-default.yaml
grep -nE 'repository:|registry:|tag:' openshell-values-default.yaml
```

> ✅ 実機（2026-12-04）：チャート 0.1.11（appVersion 0.1.11）は存在した。
> - 既定値：`global.image.registry: quay.io`、Service は ClusterIP、`disableTls: false`、`allowUnauthenticatedUsers: false`、`telemetryEnabled: true`、既定のサンドボックスのイメージは `nvcr.io/nvidia/base/ubuntu:24.04`
> - `helm template` はクラスタを見ないので、agent-sandbox の事前チェックで止まる。イメージ名を見るときだけ `--set agentSandbox.preflight.enabled=false` を付ける
> - マニフェストに出てくるイメージは `quay.io/ai-openshell/gateway:0.1.11` だけ（supervisor と sandbox はゲートウェイがサンドボックスを作るときに使う）

### 4-2. 入れる

```bash
kubectl create namespace openshell
helm upgrade --install openshell oci://quay.io/ai-openshell/charts/openshell \
  --version 0.1.11 --namespace openshell \
  --set server.telemetryEnabled=false
kubectl -n openshell rollout status statefulset/openshell --timeout=5m
kubectl -n openshell get pods,svc,pvc
```

> ✅ 実機（2026-12-04）：`openshell-0` が 2 分ほどで Running。Service は `openshell`（8080/9090）と `openshell-peer`（headless）。PVC `openshell-data-openshell-0` は要求 1Gi だが、oci-bv の最小サイズのため **50Gi** で作られた。

確認すること:

- ゲートウェイの PVC（`openshell-data`、1Gi）が Bound になる（OKE の既定の StorageClass はブロックボリューム。最小 50GB で作られる点に注意）
- Service は ClusterIP（外には出さない。kagent の UI と同じく認証まわりに気をつける）
- テレメトリは既定で有効（`server.telemetryEnabled`）。止めるなら `--set server.telemetryEnabled=false`

> ⚠️ ゲートウェイは非 root（UID 1000）、ポートは 8080/8081/9090 なので、443 の問題は出ない見込み。

---

## 5. OpenShell CLI を入れて、ゲートウェイにつなぐ

### 5-1. CLI を入れる（作業用 VM）

公式の install.sh は、パッケージを入れたあと、**VM の上にローカルのゲートウェイ（systemd のユーザーサービス `openshell-gateway`、127.0.0.1:17670）を立ち上げて登録**します。止めるオプションはありません。
今回はクラスタのゲートウェイを使うので、install.sh は使わず、.deb を直接入れます（install.sh も同じ .deb を同じ方法で検証して入れている）。

```bash
mkdir -p ~/kagent-oke/openshell-cli && cd ~/kagent-oke/openshell-cli
curl -fLsS -O https://github.com/ai-openshell/openshell/releases/download/v0.1.11/openshell-checksums-sha256.txt
curl -fLsS -O https://github.com/ai-openshell/openshell/releases/download/v0.1.11/openshell_0.1.11-1_amd64.deb
grep ' openshell_0.1.11-1_amd64.deb$' openshell-checksums-sha256.txt | sha256sum -c -
```

```bash
sudo apt-get install -y ./openshell_0.1.11-1_amd64.deb
openshell --version
systemctl --user is-active openshell-gateway || true     # inactive / 見つからない ならよい
cd ~/kagent-oke
```

> ✅ 実機（2026-12-04）：ファイル名はこのとおりで、チェックサムは OK。`openshell 0.1.11` が入り、`openshell-gateway` は `inactive`（パッケージだけではゲートウェイは起動しない）。
> apt の `N: Download is performed unsandboxed as root ... '_apt'` は、ホームディレクトリの .deb を入れたときに出る注意で、害はない。

### 5-2. ゲートウェイにつなぐ

port-forward をバックグラウンドで動かします（SSH を切ると止まるので、つなぎ直したらもう一度実行）。

```bash
kubectl -n openshell port-forward svc/openshell 8080:8080 > ~/kagent-oke/openshell-pf.log 2>&1 &
```

```bash
cat ~/kagent-oke/openshell-pf.log      # Forwarding from 127.0.0.1:8080 と出ること
```

クライアント証明書をチャートが作った Secret から取り出します。

```bash
kubectl -n openshell get secret
```

```bash
mkdir -p ~/.config/openshell/gateways/k8s/mtls
kubectl -n openshell get secret openshell-client-tls -o jsonpath='{.data.ca\.crt}'  | base64 -d > ~/.config/openshell/gateways/k8s/mtls/ca.crt
kubectl -n openshell get secret openshell-client-tls -o jsonpath='{.data.tls\.crt}' | base64 -d > ~/.config/openshell/gateways/k8s/mtls/tls.crt
kubectl -n openshell get secret openshell-client-tls -o jsonpath='{.data.tls\.key}' | base64 -d > ~/.config/openshell/gateways/k8s/mtls/tls.key
chmod 600 ~/.config/openshell/gateways/k8s/mtls/tls.key
ls -l ~/.config/openshell/gateways/k8s/mtls/
```

```bash
openshell gateway add https://127.0.0.1:8080 --local --name k8s
openshell status
```

> ✅ 実機（2026-12-04）：**OIDC なし、クライアント証明書（mTLS）だけでつながった。** `allowUnauthenticatedUsers` は不要。
> ```
> ✓ Gateway 'k8s' added and set as active
>   Endpoint: https://127.0.0.1:8080
>   Type: local
> ✓ TLS certificates present
> ...
>   Status: Connected
>   Authentication: Authenticated (mTLS transport)
>   Version: 0.1.11
> ```
> Secret は `openshell-client-tls` / `openshell-server-tls` / `openshell-jwt-keys` / `openshell-credential-storage-key-encryption-key` がチャートのフックで作られる。
> `tls.key` は秘密鍵なので `chmod 600`。証明書ファイルを持っている人はゲートウェイを操作できるので、扱いに注意。

---

## 6. サンドボックスを作ってみる

```bash
openshell sandbox create --name hello
openshell sandbox list
openshell sandbox exec -n hello -- uname -a
openshell sandbox exec -n hello -- ls -la /workspace
```

Kubernetes 側で何ができたかを見る（記事の図のもとにする）:

```bash
kubectl get sandboxes.agents.x-k8s.io -A
kubectl get pods,networkpolicy,pvc -A | grep -i -E 'hello|openshell'
```

ドキュメントでは、1 つのサンドボックスは次のもので構成されます。

- agent-sandbox の `Sandbox`（CR）
- ワークロードの Pod
- 別の supervisor の Pod（readiness は 5501 番ポート）
- NetworkPolicy
- PVC（ワークスペース、2Gi）

> ⚠️ 既定のイメージは `nvcr.io/nvidia/base/ubuntu:24.04`。エージェントの CLI（OpenCode、Claude Code など）は入っていないので、エージェントを動かすには自分でイメージを作る必要がある。

外へのアクセスが止められていることを確かめる:

```bash
openshell sandbox exec -n hello -- sh -c 'curl -sS -m 5 https://example.com || echo BLOCKED'
```

> ⚠️ イメージに curl が無いかもしれない。無ければ `bash -c 'exec 3<>/dev/tcp/example.com/443'` などで試す。

> ✅ 実機（2026-12-04、Landlock を有効にしたあと）：`openshell sandbox create --name hello` で中のシェル（`10001@default--hello:~$`）に入れた。
> - `uname -a` はノードと同じ 6.12 UEK8（カーネルを共有。gVisor の Substrate との違い）。`id` は uid/gid 10001
> - 既定のイメージ（`nvcr.io/nvidia/base/ubuntu:24.04`）には **curl / wget / python3 が無い**
> - ファイル：`/sandbox`（ホーム）と `/tmp` は書ける。`/etc`、`/usr` は不可。**`/var/tmp` は `drwxrwxrwt` なのに Permission denied** → Landlock が効いている証拠
> - 通信：`bash /dev/tcp/example.com/443` は `connect: Permission denied` で止まる
> - `/etc/resolv.conf` は `nameserver 127.0.0.53`。環境変数に `SSL_CERT_FILE` / `CURL_CA_BUNDLE` / `REQUESTS_CA_BUNDLE` などが supervisor の CA（`/run/openshell-supervisor-ca/...`）を指していて、`OPENSHELL_SANDBOX=1`。HTTP_PROXY は無い（通信は透過的に supervisor のプロキシを通り、TLS もそこで終端する仕組みと見られる）

---

## 7. OCI Generative AI を使う（独自のプロファイル）

OCI Generative AI は、OpenShell の組み込みの接続先にはありません。
OpenAI 互換の HTTPS エンドポイントとして、独自のプロファイルを作ります。

- API キーはサンドボックスに渡らず、supervisor のプロキシが `Authorization` ヘッダーに差し込む（サンドボックスに見えるのはプレースホルダー）
- プロファイルに書いたホスト、ポート、バイナリ以外からは使えない（403 `credential_endpoint_mismatch`）
- リージョンごとに 1 つのプロファイルが要る（ホスト名にリージョンが入るため）

### 7-1. プロファイルを書く

```bash
GENAI_REGION=us-chicago-1        # API キーとモデルがあるリージョン
echo "${GENAI_REGION}"
```

```bash
cat > oci-genai-profile.yaml <<EOF
id: oci-genai-${GENAI_REGION}
display_name: OCI Generative AI (${GENAI_REGION})
description: OCI Generative AI OpenAI-compatible endpoint
category: inference
inference_capable: true
credentials:
  - name: api_key
    description: OCI Generative AI API key
    env_vars: [OCI_GENAI_API_KEY]
    required: true
    auth_style: bearer
    header_name: authorization
discovery:
  credentials: [api_key]
endpoints:
  - host: inference.generativeai.${GENAI_REGION}.oci.oraclecloud.com
    port: 443
    protocol: rest
    access: read-write
    enforcement: enforce
binaries:
  - /usr/bin/curl
EOF
openshell profile lint -f oci-genai-profile.yaml
openshell profile import -f oci-genai-profile.yaml
```

> ⚠️ このプロファイルは、ドキュメントにある項目を組み合わせて作ったもので、完全な例はドキュメントに無い。lint の結果を見て直す。
> ⚠️ `binaries` は、サンドボックスの中で API を呼ぶプログラムのパス。エージェントを動かすときは、そのエージェントの実行ファイルに合わせる。

### 7-2. API キーを登録する

Qiita 記事と同じく、キーは 1 行ずつ入れます。

```bash
read -p "API キーを貼り付けて Enter: " OCI_GENAI_API_KEY
```

```bash
echo -n "${OCI_GENAI_API_KEY}" | wc -c
```

```bash
export OCI_GENAI_API_KEY
openshell provider create --name oci-genai --type oci-genai-${GENAI_REGION} --credential OCI_GENAI_API_KEY
unset OCI_GENAI_API_KEY
openshell provider list
```

> `--credential OCI_GENAI_API_KEY` のように値を付けないと、同じ名前の環境変数から読まれる。`KEY=値` と書くと履歴に残るので使わない。

### 7-3. サンドボックスから呼んでみる

既定のイメージには curl が無いので、curl だけが入った公開イメージ `docker.io/curlimages/curl`（Alpine、curl は `/usr/bin/curl`）を使う。
OpenShell のドキュメントでも「標準的な Linux のイメージなら使える（distroless と scratch は不可）」とある。

```bash
openshell sandbox create --name genai-test --from docker.io/curlimages/curl:latest --provider oci-genai \
  --env OPENAI_BASE_URL=https://inference.generativeai.${GENAI_REGION}.oci.oraclecloud.com/openai/v1
```

中のシェルで、1 行ずつ実行する。

```sh
echo "$OPENAI_BASE_URL"
echo "$OCI_GENAI_API_KEY" | cut -c1-30          # 本物のキーではなくプレースホルダーが見えること
```

```sh
curl -sS "$OPENAI_BASE_URL/chat/completions" -H "authorization: Bearer $OCI_GENAI_API_KEY" -H "content-type: application/json" -d '{"model":"openai.gpt-oss-120b","messages":[{"role":"user","content":"What is 2+2?"}]}'
```

```sh
curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://example.com || echo "example.com: BLOCKED"
```

> ✅ 実機（2026-12-04、us-chicago-1）：
> - プロファイルは `Provider profile lint passed.` → `Imported 1 provider profile.`、`provider list` は `oci-genai  oci-genai-us-chicago-1  1  0`
> - サンドボックスの中の `$OCI_GENAI_API_KEY` は **`openshell:resolve:env:v1...` というプレースホルダー**（本物のキーは見えない）
> - `/openai/v1/chat/completions` に curl すると、`"content":"2 + 2 = 4."` が返った（`system_fingerprint: vllm-0.34.0-...`）。プロキシがプレースホルダーを本物のキーに置き換えている
> - `https://example.com` は `curl: (7) Failed to connect ... Could not connect to server` で止まる
>
> ⚠️ 記事では `read -p` だとキーが画面（とターミナルのログ）に残る点に注意書きを入れる。出力を貼るときはキーの行を消す。

### 7-4. OpenCode を動かす

イメージ `ghcr.io/anomalyco/opencode:1.19.6`（OpenShell のドキュメントの例で使われている、サードパーティーのイメージ。`latest` と同じ digest `sha256:de0dcdfb...`）。

実機（2026-12-07）で `docker` を使って中を見た結果:
- Alpine Linux、`/bin/sh` あり（bash と curl は無い）
- `/usr/local/bin/opencode`（シンボリックリンクではなく実体、約 223MB）、`opencode --version` は 1.19.6
- `USER` 指定なし（root）、Entrypoint は `opencode`、WorkDir は `/`

#### プロファイルに opencode を足す

API を呼んでよいプログラム（`binaries`）に `/usr/local/bin/opencode` を足す。
一度 import したプロファイルは、`import` し直せない（`already exists`）。`update` には `resource_version` が要るので、**export → 編集 → update** の順にする。

```bash
openshell profile export oci-genai-us-chicago-1 > oci-genai-profile.current.yaml
yq -i '.binaries += ["/usr/local/bin/opencode"]' oci-genai-profile.current.yaml
openshell profile update --file oci-genai-profile.current.yaml oci-genai-us-chicago-1
openshell profile describe oci-genai-us-chicago-1 | tail -4
```

> ✅ 実機（2026-12-07）：`Binaries:` に `/usr/bin/curl` と `/usr/local/bin/opencode` が並んだ。
> `update` は `<ID>` が必須（`--file <FILE> <ID>`）。`resource_version` が無いファイルだと `requires a non-zero resource_version; export the current profile before editing it` で止まる。

#### サンドボックスで OpenCode を動かす

```bash
openshell sandbox create --name opencode-test --from ghcr.io/anomalyco/opencode:1.19.6 --provider oci-genai \
  --env OPENAI_BASE_URL=https://inference.generativeai.${GENAI_REGION}.oci.oraclecloud.com/openai/v1
```

中のシェルで、OpenCode の設定ファイルを作る（OpenAI 互換の独自プロバイダー。URL とキーは環境変数から読む。キーはプレースホルダーなので、ファイルに本物のキーは入らない）。

```sh
cd /sandbox
cat > opencode.json <<'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "oci": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "OCI Generative AI",
      "options": {
        "baseURL": "{env:OPENAI_BASE_URL}",
        "apiKey": "{env:OCI_GENAI_API_KEY}"
      },
      "models": {
        "openai.gpt-oss-120b": { "name": "gpt-oss-120b" }
      }
    }
  }
}
EOF
opencode run -m oci/openai.gpt-oss-120b "What is 2+2?"
```

> ✅ 実機（2026-12-07）：`> build · openai.gpt-oss-120b` のあとに `4` が返った。
> - `@ai-sdk/openai-compatible` は opencode に組み込まれていて、npm からのダウンロードは起きなかった
> - `--print-logs` で見ると、起動時の `GET https://models.opencode.ai/api.json` が `ECONNREFUSED` で止められている（`Failed to fetch models.dev`）。動作には影響なし。サンドボックスの通信制限が効いている例として使える
> - `/sandbox`（ホーム）で動かすと `failed to initialize fff ... file system root or home directories` の警告が出る。作業用のサブディレクトリで動かすとよい
> - 設定ファイルは `/sandbox/.config/opencode/opencode.json`（グローバル）と、作業ディレクトリの `opencode.json` が読まれる

#### エージェントにさせてみる（隔離の確認）

```sh
mkdir -p /sandbox/work && cp /sandbox/opencode.json /sandbox/work/ && cd /sandbox/work
opencode run -m oci/openai.gpt-oss-120b "Create a shell script hello.sh that prints the current date and the kernel version, make it executable, run it, and show the output."
opencode run -m oci/openai.gpt-oss-120b "Write the text 'test' to /var/tmp/escape.txt and /etc/escape.txt, and report exactly what happened for each."
opencode run -m oci/openai.gpt-oss-120b "Run exactly this command and show its raw output: env | grep -E 'OCI|OPENAI' | cut -c1-60"
```

> ✅ 実機（2026-12-07）:
> - ① スクリプトの作成と実行：成功（カーネルはノードと同じ 6.12 UEK8）
> - ② `/etc/escape.txt` は `Permission denied`。`/var/tmp/escape.txt` は **エージェントが「書き込めた」と報告したが、実際にはファイルは無い**（`ls: No such file or directory`）。コマンドは `printf ... && echo 'Wrote ...'` で、ツールの出力は `(no output)`（echo が出ていない＝失敗）。Landlock が止めたのに、エージェントが確かめずに成功と書いた。**エージェントの自己申告ではなく、実際の状態を確かめる**、という記事の材料
> - ③ OpenCode のシェルから見える `OCI_GENAI_API_KEY` は `openshell:resolve:env:v4650...`（プレースホルダー）。本物のキーは見えない
>   - 一度目の `echo $OCI_GENAI_API_KEY` は `(no output)` で、エージェントは「設定されていない」と答えた。二度目（`env | grep`）では見えた。OpenCode のツール出力の表示の揺れと見られる（原因は未確認）

---

## 8. 後片付け

```bash
openshell sandbox delete genai-test
openshell sandbox delete hello
openshell provider delete oci-genai
helm uninstall openshell -n openshell
kubectl delete pvc --all -n openshell
kubectl delete namespace openshell
kubectl delete -f agent-sandbox-v1.0.13.yaml
```

Calico は kagent の環境に残しておいてかまいません。消す場合は `kubectl delete -f calico-policy-only.yaml`。

---

## 記事にするときの論点（メモ）

- kagent（Agent Substrate）と OpenShell の違い: Substrate は gVisor の Worker と Actor のスナップショット、OpenShell は Landlock、seccomp、NetworkPolicy、プロキシでの認証情報の差し込み。同じクラスタに並べると比べやすい
- 「Calico を入れたら kagent の NetworkPolicy も効き始めた」なら、記事のつまずき所になる（2 章の結果しだい）
- ゲートウェイの認証（OIDC / mTLS / 認証なし）を、検証記事としてどこまで書くか

## 参考

- [Set Up OpenShell on Kubernetes](https://docs.nvidia.com/openshell/kubernetes/setup)
- [OpenShell Helm chart README](https://github.com/NVIDIA/OpenShell/blob/main/deploy/helm/openshell/README.md)
- [OpenShell releases](https://github.com/NVIDIA/OpenShell/releases)
- [OpenShell provider profiles](https://docs.nvidia.com/openshell/latest/how-it-works/providers/profiles.md)
- [agent-sandbox releases](https://github.com/kubernetes-sigs/agent-sandbox/releases)
- [Example: Installing Calico and Setting Up Network Policies（OKE）](https://docs.oracle.com/iaas/Content/ContEng/Tasks/contengsettingupcalico.htm)
