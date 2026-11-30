---
summary: "使用 Kustomize 将 OpenClaw Gateway 部署到 Kubernetes 集群"
read_when:
  - "您想要在 Kubernetes 集群上运行 OpenClaw"
  - "您想要在 Kubernetes 环境中测试 OpenClaw"
title: "Kubernetes"
---

在 Kubernetes 上运行 OpenClaw 的最低起点，而不是生产就绪部署。它涵盖了核心资源，旨在适应您的环境。

## <a id="why-not-helm"></a> 为什么不用 Helm

OpenClaw 是一个包含一些配置文件的单容器。真正有意思的定制在于代理内容（Markdown 文件、技能、配置覆盖），而不是基础设施模板。Kustomize 可以处理覆盖层，而无需 Helm chart 的开销。如果你的部署变得更复杂，可以在这些清单之上再叠加一个 Helm chart。

## <a id="what-you-need"></a> 准备工作

- 一个正在运行的 Kubernetes 集群（AKS、EKS、GKE、k3s、kind、OpenShift 等）
- 已连接到你的集群的 `kubectl`
- 至少一个模型提供商的 API key。

## <a id="quick-start"></a> 快速开始

```bash
# Export the key for the provider you configured. Use ANTHROPIC_API_KEY,
# GEMINI_API_KEY, OPENAI_API_KEY, or OPENROUTER_API_KEY.
export ANTHROPIC_API_KEY="..."
./scripts/k8s/deploy.sh

kubectl port-forward svc/openclaw 18789:18789 -n openclaw
open http://127.0.0.1:18789
```

`deploy.sh` 默认会创建 token 认证。为 Control UI 获取生成的 gateway token：

```bash
kubectl get secret openclaw-secrets -n openclaw -o jsonpath='{.data.OPENCLAW_GATEWAY_TOKEN}' | base64 -d
```

对于本地调试，`./scripts/k8s/deploy.sh --show-token` 会在部署后打印 token。

## <a id="local-testing-with-kind"></a> 使用 Kind 在本地测试

如果你没有集群，可以使用 [Kind](https://kind.sigs.k8s.io/) 在本地创建一个：

```bash
./scripts/k8s/create-kind.sh           # auto-detects docker or podman
./scripts/k8s/create-kind.sh --delete  # tear down
```

然后像往常一样使用 `./scripts/k8s/deploy.sh` 进行部署。

## <a id="step-by-step"></a> 逐步说明

### <a id="1)-deploy"></a><a id="1-deploy"></a> 1) 部署

**选项 A：在环境中提供 API key（一步完成）**

```bash
# Export the key for the provider you configured. Use ANTHROPIC_API_KEY,
# GEMINI_API_KEY, OPENAI_API_KEY, or OPENROUTER_API_KEY.
export ANTHROPIC_API_KEY="..."
./scripts/k8s/deploy.sh
```

该脚本使用 API 密钥和自动生成的网关令牌创建 Kubernetes Secret，然后进行部署。如果 Secret 已存在，它将保留当前网关令牌和任何未更改的提供商密钥。

**选项 B：单独创建 secret**

```bash
export <PROVIDER>_API_KEY="..."
./scripts/k8s/deploy.sh --create-secret
./scripts/k8s/deploy.sh
```

在任一命令中添加 `--show-token`，即可将 token 输出到 stdout，便于本地测试。

### <a id="2)-access-the-gateway"></a><a id="2-access-the-gateway"></a> 2) 访问 gateway

```bash
kubectl port-forward svc/openclaw 18789:18789 -n openclaw
open http://127.0.0.1:18789
```

## <a id="what-gets-deployed"></a> 部署了什么

```text
Namespace: openclaw (configurable via OPENCLAW_NAMESPACE)
├── Deployment/openclaw        # Single pod, init container + gateway
├── Service/openclaw           # ClusterIP on port 18789
├── PersistentVolumeClaim      # 10Gi for agent state and config
├── ConfigMap/openclaw-config  # openclaw.json + AGENTS.md
└── Secret/openclaw-secrets    # Gateway token + API keys
```

Keep `replicas: 1` and the provided `Recreate` strategy so replacements stop the
old pod before starting another Gateway against the same state. The PVC must
use persistent local or block storage with a local filesystem, not an NFS, SMB,
or CIFS share. `ReadWriteOnce` alone guarantees neither that storage choice nor
one pod at a time. See [SQLite storage requirements](/install/docker/networking-and-storage#storage-and-persistence).

该部署以五分钟的启动预算检查 `/readyz` 的启动和流量准备情况，并检查 `/healthz` 的活跃度。每次检查都断言 JSON 检查合约，而不是单独的状态代码，因为 Control UI 通过包罗万象的 `200` 回答未知路径；对于检查路径尚不存在的图像，仅状态检查将永远通过。

`/startupz` 是更好的流量准入检查，因为它忽略通道运行状况，因此一个失败的通道帐户无法从服务端点中驱逐原本运行良好的网关。它需要从 `2026.8.1` 或更新版本（引入它的版本）构建的映像，该映像比上面固定的标签更新。固定此类映像后，将启动和就绪检查切换到 `/startupz` 并保留 `/readyz` 进行监控，其中应包括通道帐户运行状况。

## <a id="customization"></a> 定制

### <a id="agent-instructions"></a> Agent 指令

编辑`scripts/k8s/manifests/configmap.yaml`中的`AGENTS.md`并重新部署：

```bash
./scripts/k8s/deploy.sh
```

### <a id="gateway-config"></a> 网关配置

在`scripts/k8s/manifests/configmap.yaml`中编辑`openclaw.json`。请参阅 [ 网关配置](/gateway/configuration) 以获取完整参考。

init 容器仅在 PVC 中缺少 `openclaw.json` 和工作区 `AGENTS.md` 时，才会分别为其写入初始内容。首次启动后，持久化副本就是事实来源：通过 OpenClaw（`onboard`、`channels add`、`doctor --fix`、Control UI）所做的更改会在 Pod 重启后保留，而更新 ConfigMap 不会覆盖现有的 PVC 副本。若要根据更新后的 ConfigMap 有意重新写入某个文件，请删除持久化副本并重启：

```bash
kubectl exec -n openclaw deploy/openclaw -- rm /home/node/.openclaw/openclaw.json
kubectl rollout restart -n openclaw deploy/openclaw
```

Keep `openclaw.json.last-good` and the `openclaw.json.bak*` backups when reseeding.
A valid replacement does not need a `meta` block: `openclaw doctor --fix` keeps
it, and the Gateway promotes it to last-good after it starts successfully.
Truncated or invalid configs still use backup recovery. If recovery replaces a
file, the warning names the saved `openclaw.json.clobbered.*` original and explains
how to copy it back after correcting the reported problem.

根据之前模板创建的 Deployment 会在每次 Pod 启动时应用 ConfigMap 编辑内容（并丢弃通过 OpenClaw 所做的任何配置更改）。如果你依赖这种流程，请在编辑 ConfigMap 后使用上述重新写入命令。

### Temporary storage

The init container prepares a sticky-protected `gateway-tmp` directory (mode `1777`) on the `emptyDir` volume and mounts it at `/tmp` with `subPath`. Keep this layout when customizing the temp volume: filesystem safety checks reject group- or world-writable ancestors without sticky protection, even when `/tmp/openclaw` itself is private. Setting `fsGroup` alone does not add the sticky bit.

The volume must be writable by the init container, which must share the Gateway's effective UID to create and chmod the directory. The recipe uses UID/GID and `fsGroup` 1000. On platforms that assign arbitrary UIDs, adapt these security contexts together. Preparation failures stop initialization and appear in `kubectl logs -n openclaw deploy/openclaw -c init-config`.

### Private storage after a PVC remount

Kubernetes can widen existing volume permissions when applying `fsGroup` on
mount. The template requests `fsGroupChangePolicy: OnRootMismatch` so kubelet
can skip recursive permission changes when the volume root already matches.
This preserves private child modes only while that condition holds; it neither
repairs existing widened paths nor establishes that the contents are safe.
If the root stops matching, kubelet can walk the volume again. CSI drivers that
advertise `VOLUME_MOUNT_GROUP` handle permissions themselves, so this policy
does not apply to them. See [Kubernetes volume permission policy](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#configure-volume-permission-and-ownership-change-policy-for-pods).

Gateway startup and admitted Doctor repair restore the private modes of the
stores this installation owns before credential admission and Doctor's recovery
capture, so a remount
that widens them no longer blocks startup. The restore covers the client
credential store, the daemon runtime pin store, their SQLite sidecars, and the
sibling `<stateDir>.update-captures` directory.
Ordinary state writes harden their own database and sidecars without repeating
this startup repair across the other private stores.

The state directory itself is left as it is found. A shared, group-accessible
state root is a supported layout — config publication preserves its mode while
keeping the files inside private — so only the private stores under and beside
it are restored.

The restore is deliberately narrow. It repairs an enumerated path list rather
than walking the state tree, changes no ownership, skips symlinks instead of
following them, leaves paths owned by another UID alone, and leaves any path
carrying world permission bits for its owner to refuse, because `fsGroup` never
sets those. Every downstream admission check stays as strict as before:
membership in the volume's group still does not grant private credential
authority.

Two cases still need the storage owner.

A kubelet-created mount point stays owned by another UID, and `fsGroup` leaves it
group-writable. Doctor's pre-repair recovery copy refuses a staging ancestor that
another user could replace, and it walks the whole ancestor chain, so it names the
mount point itself. Placing the state directory deeper under that mount does not
help. Restoring modes is not ownership transfer and an unprivileged container
cannot chown a foreign-owned mount point, so recovery capture needs a mount point
provisioned with the Gateway's ownership before startup, as described below. The
Gateway still starts and Doctor still completes; only the pre-repair recovery copy
is unavailable.

Sharing the same private state stores between workloads through group membership
is not supported: the stores must remain private to their Gateway UID. A
group-accessible PVC root can still contain separate UID-owned private subpaths
for different workloads; sharing the PVC does not grant access to those stores.

If startup still reports `Client credential directory is unsafe`, keep the
Gateway stopped and have the storage owner inspect the state directory, its
`client/credentials.sqlite` store, and the sibling `<stateDir>.update-captures`
directory. Credential directories and files must remain private to the Gateway
UID (`0700` and `0600`, respectively). Recovery storage also needs trusted
ancestors that prevent other users from replacing its directories.

The shipped PVC mount covers `/home/node/.openclaw`, while retained update
captures resolve to `/home/node/.openclaw.update-captures`. That sibling needs a
writable, persistent location when adapting this template for recovery capture.

For a new or explicitly migrated layout, the storage owner can provision separate
private child directories on the PVC and expose them through `subPath` mounts at
`/home/node/.openclaw` and `/home/node/.openclaw.update-captures`. This keeps the
PVC root out of the Gateway's path ancestry. Both children must be owned by the
Gateway UID, with trusted ancestors at their container mount points. Their source
entries on the volume also need protection from replacement before they are
mounted. `subPath` alone does not establish ownership or protect private modes
from volume-wide permission changes.

This is an operator-provisioned layout, not an automatic upgrade of the supplied
mount. Deployments using the supplied mount store state at the PVC root.
Switching them to an empty child would hide that state and can initialize a different installation.
Before such a cutover, the storage owner must stop all state users, retain a
verified backup, and preserve the complete state and matching recovery data in
the selected children. Include config, credentials, databases and their sidecars,
and retained migration/backup artifacts. Preserve the old data until the new
mounts and recovery have been verified. Do not infer that the existing `state/`
directory is a suitable child: it contains the shared database, not the complete
OpenClaw state tree.

If a customized deployment instead mounts its PVC at `/home/node` and already
has complete `.openclaw` and `.openclaw.update-captures` children, those existing
directories can be selected as the subpaths without relocating their data. The
storage owner must still verify ownership, private modes, source-entry protection,
and the target mount ancestry before changing the mounts. Do not automatically
create missing children or reseed config as a substitute for existing data.

The Gateway performs this restore for its own enumerated paths. A
deployment-specific preparation step is still what establishes ownership of a
foreign-owned mount root, and can restore modes on exact, authorized, UID-owned
private paths after mounting and before Gateway or Doctor admission.
It must refuse symlinks, hardlinked files, foreign owners, unsafe ancestors, and
unsupported recovery states, and leave source/schema/backup validation intact.
Pathname `chmod` after a separate check is not a validated implementation of
these requirements. The unprivileged init container cannot make a foreign-owned
mount root private. Avoid recursive `chmod` or `chown` over the state tree.
Verify both the initial boot and a subsequent PVC remount with the selected
storage driver before relying on restart recovery.

### <a id="add-providers"></a> 添加提供商

重新运行并导出额外的 key：

```bash
export ANTHROPIC_API_KEY="..."
export OPENAI_API_KEY="..."
./scripts/k8s/deploy.sh --create-secret
./scripts/k8s/deploy.sh
```

现有的提供商 key 会保留在 Secret 中，除非你覆盖它们。

或者直接 patch Secret：

```bash
kubectl patch secret openclaw-secrets -n openclaw \
  -p '{"stringData":{"<PROVIDER>_API_KEY":"..."}}'
kubectl rollout restart deployment/openclaw -n openclaw
```

### <a id="custom-namespace"></a> 自定义命名空间

```bash
OPENCLAW_NAMESPACE=my-namespace ./scripts/k8s/deploy.sh
```

### <a id="custom-image"></a> 自定义镜像

编辑 `scripts/k8s/manifests/deployment.yaml` 中的 `image` 字段：

```yaml
# Bump this immutable versioned tag when upgrading OpenClaw.
image: ghcr.io/openclaw/openclaw:2026.7.1-2-slim
```

从`2026.8.1`开始的图像需要[可写缓存位置](/install/kubernetes#architecture-notes)；发货清单通过 `XDG_CACHE_HOME` 提供。升级较旧的部署时，请应用该环境条目以及映像更改。

Before upgrading an existing PVC, back up its state, scale the Deployment to zero,
and wait for its pods to terminate. Replace the image and restore one replica.
The Gateway migrates supported state during boot; installed plugins converge
after readiness. See [container upgrades](/install/docker#upgrading-container-images).

### <a id="expose-beyond-port-forward"></a> 超出 port-forward 的暴露方式

默认的 manifests 会将 gateway 绑定到 pod 内的 loopback。这适用于 `kubectl port-forward`，但不适用于需要直接访问 pod IP 的 Kubernetes `Service` 或 Ingress 路径。

要通过 Ingress 或负载均衡器暴露 gateway：

- 将 `scripts/k8s/manifests/configmap.yaml` 中的 gateway 绑定从 `loopback` 改为与你的部署模型匹配的非 loopback 绑定。
- 保持网关身份验证启用并使用正确的 TLS- 终止入口点。
- 使用支持的 Web 安全模型为远程访问配置 Control UI（例如 HTTPS/Tailscale Serve，以及在需要时显式允许的来源）。

## <a id="re-deploy"></a> 重新部署

```bash
./scripts/k8s/deploy.sh
```

这会应用所有清单并重启 Pod，以获取任何配置或 secret 更改。

## <a id="teardown"></a> 删除部署

```bash
./scripts/k8s/deploy.sh --delete
```

对于默认的 `openclaw` 命名空间，此操作会删除该命名空间及其中的所有内容，包括 PVC。

对于自定义命名空间，`--delete` 仅删除 OpenClaw 资源，并保留该命名空间及其中无关的工作负载：

```bash
OPENCLAW_NAMESPACE=my-namespace ./scripts/k8s/deploy.sh --delete
```

在任何命名空间中，使用 `--delete-resources` 可显式请求执行此范围限定的清理操作。这两种范围限定模式都会删除 OpenClaw Deployment、Service、PVC、ConfigMap 以及生成的 Secret。删除 PVC 会移除 OpenClaw 的存储声明以及对其持久化数据的访问；底层卷和数据是否被删除，取决于 PersistentVolume 或 StorageClass 的回收策略（`Delete` 或 `Retain`）。

要删除自定义命名空间及其中的所有工作负载，请显式选择加入：

```bash
OPENCLAW_NAMESPACE=my-namespace ./scripts/k8s/deploy.sh --delete-namespace
```

此操作也会删除无关的工作负载和 PVC。

## <a id="architecture-notes"></a> 架构说明

- 默认情况下，gateway 绑定到 Pod 内部的 loopback，因此所包含的设置适用于 `kubectl port-forward`。
- 没有集群级资源；所有内容都位于单个命名空间中。
- 安全加固：`readOnlyRootFilesystem`、`drop: ALL` capabilities、非 root 用户（UID 1000）。
- 可写缓存：网关在 `XDG_CACHE_HOME`（默认 `~/.cache`）下暂存私有 SQLite 快照。清单将其指向 PVC 上的 `/home/node/.openclaw/.cache`，因为根文件系统是只读的。如果您自定义安装，请保留等效的可写缓存位置。
- 默认配置将 Control UI 保持在更安全的本地访问路径上：loopback 绑定，再通过 `kubectl port-forward` 访问 `http://127.0.0.1:18789`。
- 如果你要超出 localhost 访问，请使用受支持的远程模式：HTTPS/Tailscale，以及相应的 gateway 绑定和 Control UI origin 设置。
- Secret 会在临时目录中生成，并直接应用到集群；不会将任何 secret 内容写入仓库检出目录。

## <a id="file-structure"></a> 文件结构

```text
scripts/k8s/
├── deploy.sh                   # Creates namespace + secret, deploys via kustomize
├── create-kind.sh              # Local Kind cluster (auto-detects docker/podman)
└── manifests/
    ├── kustomization.yaml      # Kustomize base
    ├── configmap.yaml          # openclaw.json + AGENTS.md
    ├── deployment.yaml         # Pod spec with security hardening
    ├── pvc.yaml                # 10Gi persistent storage
    └── service.yaml            # ClusterIP on 18789
```

## <a id="related"></a> 相关内容

- [Docker](/install/docker)
- [Docker VM 运行时](/install/docker-vm-runtime)
- [安装概览](/install)
