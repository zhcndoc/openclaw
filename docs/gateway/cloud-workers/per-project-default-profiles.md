---
doc-schema-version: 1
summary: "Map a repository to a default cloud worker profile and retain resource identity for cleanup"
title: "每个项目的默认配置文件"
read_when: "您希望存储库选择自己的云配置文件，或者您正在协调中断的供应。"
---

Select a default profile from a managed worktree’s origin remote. Resource identity
and cleanup records remain durable when provisioning is interrupted.

## <a id="per-project-default-profiles"></a> 每项目默认配置文件

使用 `cloudWorkers.projectProfiles` 从受管会话工作树的 `origin` 远程选择默认配置文件。密钥使用规范化的小写存储库标识 `host/owner/repo`，没有尾随 `.git`：

```json5 validate=false
{
  cloudWorkers: {
    projectProfiles: {
      "github.com/acme/app": "aws",
    },
  },
}
```

In **Settings → Connections → Cloud environments**, select a repository and use **Cloud device → Change** to choose a configured profile. This writes its `cloudWorkers.projectProfiles` default. Repository identities are validated, and mappings to missing profiles are refused. Add defaults for repositories not yet listed, or remove a default, through configuration.

An explicit `profileId` or `deviceId` in `sessions.dispatch` always wins. A target-less project-profile lookup requires `operator.admin`. Deleting a profile from **Advanced → Cloud devices** in Cloud environments also removes project defaults that reference it. If a manually configured mapping names a profile that is not present in `cloudWorkers.profiles`, dispatch stops with an error naming both the repository key and missing profile. A worktree with no `origin` or no matching mapping returns a typed `INVALID_REQUEST` without provisioning or falling back to another target.

The enrolled node stores its identity, durable device token, endpoint, worker bundles, and workspaces under an isolated per-lease state directory on the disposable box. Allocation retries use the fixed Crabbox lease and existing setup identity; first-device redemption requires its enrollment to remain live. Cleanup can retain that resource identity after cancellation without restarting the old dispatch.

OpenClaw 从耐用准备业务中派生一份固定 `cbx_...` 租赁 ID 并将其传递给 `crabbox warmup --lease-id`；生成的 slug 仅显示元数据。如果预热提交但其响应丢失，网关协调会重复相同的固定 ID 操作，并且 Crabbox 返回或仅采用经过精确证明的租约。意图漂移、终端 ID 重用以及不明确的未经验证的资源将被拒绝，而不分配替代资源。

Graceful Gateway shutdown cancels in-flight provisioning and releases its resources.
Startup does not reconstruct or replay that dispatch. The root session’s resume
input can request provisioning again after checking current state. Durable resource
identity, leases, and cleanup intent still prevent lost allocations from being
blindly replaced; explicit **Stop cloud device…** keeps its destruction behavior.

An interrupted legacy dispatch may have allocated a random lease without recording its ID. OpenClaw cannot identify that allocation safely from the old operation alone. It refuses reconstruction and slug adoption, retaining the unresolved allocation and cleanup record across restarts instead of treating the resource as gone. Identify and clean up any prior lease before starting a new dispatch; do not guess by slug. Automatic identification or settlement of the old record is not supported. Legacy records already marked failed are not reopened automatically.
