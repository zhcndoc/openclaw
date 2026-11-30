---
summary: "捕获、重用、刷新和恢复准备好的云工作人员映像"
title: "云工作者温馨画面"
read_when: "您希望稍后的云调度从准备好的图像开始，或者您正在恢复暂停的捕获。"
doc-schema-version: 1
---

OpenClaw 将准备好的存储库保存为快照，以便以后的云会话可以重用其依赖项和工具。第一个会话准备自己的机器；稍后的会话分叉快照或采用已经运行的就绪工作线程。

## <a id="warm-images"></a> 温馨画面

当配置文件或会话选择计算机类别时，默认情况下会为 Linux 启用快照。设置机密不会禁用它们。如果没有班级，自动​​选择就会变得冷淡；显式 `settings.warmImage: true` 需要一个类。设置 `false` 以禁用捕获和重用。 macOS 和 Windows 总是冷启动。快照会产生提供商存储费用并保留存储库内容和计算机缓存，因此仅在相互信任的工作负载之间共享它们。

### <a id="first-session-for-a-repository"></a> 存储库的第一个会话

对于具有已提交内容的合格存储库，OpenClaw：

1. 配置会话的计算机并运行可选的配置文件设置。
2. 使用经过验证的 Node 工具链和当前的 OpenClaw 运行时，准备选定的提交及其 [ 存储库环境配方 ](/gateway/cloud-workers/environment-file)。
3. 删除工作线程身份和会话状态，然后在节点注册之前修复快照捕获点。
4. 登记节点，绑定会话工作空间，运行create/start后命令，并开始第一回合。

对于 Crabbox 0.79.0 或 AWS 上的更新版本，一旦 Crabbox 确认捕获点已修复，第一个会话就会继续注册。快照上传在后台完成；稍后的会话开始冷，直到可用。较旧的 Crabbox、刷新捕获、储备和其他后端仍在等待完成。 Daytona 可能会在捕获期间停止并恢复源计算机。

这适用于网关签出和仅存储库的 GitHub 会话。只有提交的存储库内容才进入准备阶段。会话编辑和注册凭据在捕获点修复后到达。私有存储库准备传输 Git 内容，无需将 GitHub 凭证放入工作文件或快照中；它需要临时网关磁盘空间，并且传出包仅限于 4 个 GiB。

安装程序生成的依赖项和构建输出会保留到会话中。会话更改将应用​​于准备好的内容，会话编辑优先。显式检查点恢复和接受的协调快照保留其确切内容，包括删除。

空的已提交工作区使用配置文件的共享运行时映像而不是存储库快照。如果没有准备好项目，捕获就会发生在合格的工人拆卸时。检测到失败的依赖项安装会跳过捕获并让会话冷启动；声明失败的配方会停止发送。显式跳过的设置具有单独的快照标识。

Before capture, scrubbing tolerates recorded node processes that have exited or whose process metadata is no longer accessible. A readable live process whose working directory, environment, or process group does not match the worker still blocks capture.

Environment status reports `stopping` while teardown is pending. Stop cloud worker can finish after session shutdown and a claimed warm-image capture, while the environment remains `destroying`. Capture and confirmed lease release continue under the environment lifecycle owner; only confirmed release changes the environment to `destroyed`. Failures remain visible and retryable. If the Gateway exits mid-capture, Crabbox's idle timeout or TTL can reap the lease, and the next Gateway reconciles the retained cleanup request.

### <a id="later-sessions-and-refresh"></a> 稍后的会话和刷新

A matching ready worker skips provisioning, even when the repository has advanced. Exact-commit workers are preferred; otherwise, OpenClaw refreshes the unbound workspace to the requested commit before session binding, using the same content preparation as snapshot forks. When no ready worker is available, a compatible snapshot starts a new machine and New Session shows **Starting from snapshot…**. The fork updates its checkout to the requested commit and installs the current runtime when needed before enrollment. Profile setup is already captured; post-create/start commands run after session binding.

Workspace verification reuses content hashes saved with the snapshot when file identity, size, and timestamps still match. Registration and first binding still check the complete manifest, and changed files are hashed again. Missing or unreadable hash memos, or providers that change filesystem identities when restoring a snapshot, fall back to hashing. The memo contains filesystem metadata and hashes, not file contents or setup secrets. It shares the node's trusted OS/user boundary; it does not protect against code that can rewrite the node's own state.

快照兼容性涵盖存储库和源访问范围、后端、确切的机器类别、操作系统、桌面设置、配置文件设置命令、设置秘密名称和存储引用、存储库配方以及是否跳过设置。一个本地存储库的链接工作树共享快照；单独的克隆则不然。仅存储库源还绑定其存储库实例、代理和选定的 GitHub 身份。更改的配方、机器配置或源访问范围需要兼容的准备，通常是冷构建。秘密值和临时哨兵从不参与密钥。

The OpenClaw runtime is separate from snapshot compatibility. Gateway updates, runtime archives, enabled plugins, execution mode, profile names, lease durations, and reserve limits do not invalidate an otherwise compatible snapshot. Ready workers must match the current runtime, profile, repository identity, and setup recipe. A different commit alone does not invalidate a ready worker.

Content refresh reuses a pristine retained Git seed and transfers the changed objects. Public repositories combine inspection, transfer, and setup in one provider command; private repositories inspect first, then combine the uploaded pack and setup. Repository setup keeps the provisioning owner’s command budget and setup environment. It preserves unchanged files and reuses their verified hashes. A missing or unusable seed falls back to fresh preparation. Matching Node requirements and package-manager identity reuse the captured toolchain when its executable links are intact; older images prepare it once before reuse.

Detected dependency installation is skipped when no package manifest, lockfile, package-manager configuration, tracked Yarn plugin or release, Node declaration, or `patches/` path changes, including nested packages. The preparation note records this skip. A root install lifecycle script that depends on other tracked content will not rerun for those content-only refreshes. Declared scripts and devcontainer content-update commands keep running as before. Devcontainer `onCreateCommand` outputs are retained; dependencies installed only there can remain stale unless `updateContentCommand` refreshes them. If a ready-worker refresh fails, OpenClaw retires that reserve, logs the cause, and provisions normally. Cancellation and revoked request authority still stop dispatch.

前台分叉可以刷新更改的提交或补充其运行时，而无需仅捕获该更改的替换。后台保留和显式构建可以发布刷新的快照。初始捕获、中断捕获恢复、所需的设置修复和时限刷新仍使用捕获边界。取消固定的图像在 `refreshAfter` 后（默认 24 小时）即可刷新；仅运行时图像在符合条件的拆卸时刷新。禁用保留也会禁用自动后台刷新。

Retries and Gateway restarts keep the originally selected cold allocation or checkpoint. A failed fork reports an error rather than silently allocating another machine. Missing, retiring, or incompatible snapshots cause new allocations to start cold. A failed fork that finds its snapshot missing retires it, so later allocations start cold.

如果后端明确拒绝本机捕获，OpenClaw 会记录原因并继续在准备好的计算机上注册。现有的兼容快照仍然可用。 `refreshAfter`后重试捕获；成功捕获即可清除拒绝。不确定的捕获会暂停进一步捕获并阻止在其源上注册，直到 [recovery](/gateway/cloud-workers/warm-images#recover-a-paused-capture)。

### <a id="capture-lifetime"></a> 捕获寿命

45 分钟的检查点等待是操作预算，而不是额外的租约寿命。在源相关捕获之前，OpenClaw 检查有效的剩余总生命周期，并在提供者需要源时保持现有源心跳处于活动状态。心跳仅保护空闲时间。如果源需要更长的总生命周期，OpenClaw 会在配置的持续时间和有效最大值内请求有界的 `crabbox extend <lease-id> --ttl <desired-total> --json`。扩展不会重置空闲时间。在支持的非阻塞 AWS 路径上，修复捕获点允许在继续上传的同时进行注册；生命周期检查不会将该上传变成阻塞等待。更新在源释放之前停止，并且分配保持不变，直到确认清理为止。

Crabbox 拥有推广权限、政策和预算。 `lease_extension_denied`和`lease_extension_budget_exceeded`不给予额外时间； `lease_extension_not_advancing` 表示目标或上限无法提前，且 `lease_not_active` 无法恢复租赁。创建固定的提供程序（包括 Daytona）返回 `lease_extension_unsupported_provider`，并且在创建时需要足够的 TTL。当无法保护源窗口时，OpenClaw 明显跳过可选捕获；由于这个原因，所需的项目捕获无法进行准备。它不会无限期地绕过政策、切换提供商或链式租赁。

直接延期可以承诺更长的提供商期限，但无法刷新来宾到期防护。在协调之前，这是一个失败的准备结果：客户端仍然可以在原来的截止日期前关闭。仅在同一 Crabbox 状态下重试相同的固定总数 TTL，以修复挂起的刷新；不要盲目地增加另一个持续时间。请参阅 [Crabbox 扩展 ](https://crabbox.sh/commands/extend.html)。

### <a id="retention-policy"></a> 保留政策

Set the plugin-wide policy under `plugins.entries.crabbox.config.warmImages`, or
use **Advanced → Snapshot retention** under **Cloud environments**. These controls
apply to all repositories. Saving reloads the Crabbox plugin without restarting
the Gateway. Worker lease lifetimes and the 128-profile capacity limit stay
unchanged. Unused, unpinned images expire after `retainUnused`; images held by allocations wait for those workers to stop. Replaced snapshots retire after allocations release them unless retained as a previous generation or pinned. Failed deletion stays pending and retries during the Gateway's periodic maintenance (every 60 seconds by default). Pending retirements run before capture reconciliation so a slow capture cannot block their retries. Each failed deletion attempt logs the provider error in the Gateway log; successful deletion clears the pending retirement. Maintenance checks allocation leases that hold a pending retirement and releases their holds only after confirming the lease is gone. Live dispatches keep their holds even before the provider creates the lease. Live or unconfirmed holding leases remain protected and are named in the Gateway log and Doctor finding.

| 键            | 默认值 | 接受的值                                                   |
| -------------- | ------- | ----------------------------------------------------------------- |
| `refreshAfter` | `24h`   | 整分钟、整小时或整天（`m`、`h`、`d`），至少为 `1h`。     |
| `retainUnused` | `14d`   | 整分钟、整小时或整天（`m`、`h`、`d`），至少为 `1d`。     |
| `keepPrevious` | `0`     | `0` 废弃替换图像； `1`保留了上一代产品。 |

持续时间值接受一到八位数字后跟一个单位，例如 `90m` 或 `14d`；复合持续时间和分数持续时间无效。

```json5
{
  plugins: {
    entries: {
      crabbox: {
        config: {
          warmImages: {
            refreshAfter: "24h",
            retainUnused: "14d",
            keepPrevious: 1,
          },
        },
      },
    },
  },
}
```

固定检查点不受年龄刷新、未使用到期、容量驱逐和替换报废的影响。对于准备好的项目映像，引脚可以在运行时更新期间保持检查点可用；工作人员在分叉后补充运行时。在兼容的捕获发布之前，配方更改仍然会让工作人员感到冷淡。其他分配兼容性规则也保持不变。对同一配置文件记录的更新捕获会将固定的当前检查点移动到 **Previous**，即使使用 `keepPrevious: 0` 也是如此；回滚可以恢复它。取消固定会在下一个维护通道或捕获边界处恢复普通策略。前几代在未使用时可能会过期，并且将 `keepPrevious` 降低到 `0` 允许它们退役，除非固定或仍由分配持有。

### <a id="ready-workers"></a> 准备工人

After a successful session activation, OpenClaw can prepare an unassigned worker in the background for the next matching session. Defaults are one worker per repository and profile, with a Gateway-wide cap of four. A ready worker is consumed once and then refilled. Repository updates alone do not retire compatible reserves: their checkout is refreshed before binding, without allocating another machine. Adoption logs report elapsed milliseconds and whether the hit was exact or refreshed; dispatch phase timings include `reserveExact` or `reserveRefresh`. If none is ready, the session provisions normally, using a compatible snapshot when available. Paired devices do not use this pool.

When the repository integration prepares repository-specific capacity, an authorized Control UI browser also keeps the configured default repository's reserve target prepared. Read-only browsers do not allocate workers. After the last eligible browser disconnects, presence-driven refill stops and unused reserves retire after 15 minutes. Repository access and identity are checked again before reuse; changed visibility or lost access prevents reuse of earlier capacity.

空工作区为每个提供程序和配置文件共享一个单独的仅运行时保留，不包含会话文件或凭据。第一个空会话正常设置；激活可以补充其储备。仅浏览器的存在并不能温暖空的工作空间。

A repository integration can select image-only capacity for repository dispatch. These workers contain the runtime, not a repository checkout or GitHub credentials, and have a different identity from empty-workspace reserves. Dispatch claims matching image capacity before resolving repository credentials, then restores the repository through normal startup under the current request's authority. Without a matching reserve, it provisions the runtime first and uses the same repository startup path. This requires a profile that supports runtime image preparation; integrations that select repository capacity retain repository-specific preparation. Image-capacity policy keeps the configured default profile's target prepared without browser presence, refills after claims, and reconstructs demand on Gateway restart using the existing environment inventory. While reconstruction is pending, unchanged-policy reserves keep their identities without allocating replacements; expiry and explicitly requested cleanup still run. A stored reserve is not itself a session activation or permission to allocate after policy withdrawal.

将 `cloudWorkers.profiles.<id>.readyWorkers` 设置为每个项目目标，将 `cloudWorkers.preparedPool.maxTotal` 设置为共享上限。零会耗尽未使用的储备并禁用相应的重新填充，从而保留活动会话和快照重用。准备工作和未经确认的清理工作都计入这两个限制。储备需要符合条件的专用 Linux 配置文件，具有温暖的图像和已知的机器类别。

Ready workers incur running-machine charges until deletion is confirmed. Activation-driven demand expires using the provider's idle timeout; refill and Gateway restart do not extend it. Standing runtime-image demand remains while its policy is enabled, but never extends an existing worker's finite reserve deadline. Expired, incompatible, disabled, and surplus workers retire. Temporary provider or artifact-observation failures defer maintenance, retaining existing capacity and its expiry. Check the pool limits and Gateway's refill diagnostic if no reserve appears after activation.

**按需构建：** `environments.prepare` 接受 `{ profileId, projectPath }` 和 `operator.admin`，准备本地 Git 签出的已提交 `HEAD`，并授权其设置配方。它返回 `{ environmentId, preparationKey, reused }`，重用已经正在进行的匹配工作。它需要合格的个人资料和池上限下的房间。构建可以以 `readyWorkers: 0` 完成，然后普通储备政策可能会将其作为盈余退休。 `environments.destroy` 取消未使用的构建或保留，并等待提供程序工作和清理完成。

已承认的捕获可以在其安全源生命周期和提供商预算内的储备需求到期后完成，而其工作人员仍被计算在内。储备需求到期不会授予更长的提供者生命周期或允许以后注册、准备或消费；确定捕获监管后进行清理工作。

### <a id="inspect-snapshots-in-the-control-ui"></a> 检查 Control UI 中的快照

Open **Settings → Connections → Cloud environments**. Each repository has one row showing **Ready**, **Building**, **Cold only**, or **Needs attention**. Select it to inspect its snapshots, recorded setup source, step timings, and failures. **Cloud device → Change** sets the repository's default profile. Inventory refreshes while builds, captures, or ready workers are present, and after deferred plugin activation.

Preparation timings include retained Git identity and manifest checks, inspection, seed path preparation, object import,
seed verification and checkout, seed manifests, workspace copy or Git update, toolchain preparation,
recipe commands, and prepared-manifest capture. Skipped steps are absent; repeated steps are summed.
These timings measure work inside the preparation scripts, excluding provider boot and transport
round trips. Completed worker-owned Git stores are not scanned again with `git fsck`; incoming
packs still require size, SHA-256, object and connectivity verification. Reuse still verifies the
completed workspace manifest and its Git identity. Lazy snapshot storage must still read directory
and file metadata, changed content, newly transferred objects, and files used by setup or tools.

**Rebuild** prepares the recorded local project's committed `HEAD` without a session. It requires admin access, a local project root, an eligible profile, and pool capacity. Repository-only sources cannot use this action. Rebuild follows normal refresh policy and may reuse a matching build or reserve; it does not force snapshot replacement. Active builds offer **Cancel**, which opens **Cancel this snapshot build?** and waits for provider work and cloud device cleanup. Failed builds offer **Dismiss**, which opens **Dismiss this failed build?** and hides the row until reload while the terminal record remains retained. Orphaned builds still awaiting cleanup cannot be dismissed.

Snapshot overflow actions offer **Pin**, **Unpin**, **Delete**, and, when a previous generation exists, **Roll back**. Pinning protects an image from automatic retirement. Delete opens **Delete this snapshot?** and is unavailable for pinned, held, or capturing images. Roll back opens **Roll back this snapshot?** before restoring the previous snapshot. Pin changes and rollback are unavailable during capture or retirement. Failed deletion remains pending and retries during maintenance.

Paused snapshots offer **Recover**, which opens **Recover this paused snapshot?** and requires confirmation that the active capture and cloud device have stopped and remaining provider resources are resolved. Recovery only clears the capture reservation; it doesn’t stop cloud devices or delete provider resources. **Capture reservation cleared** confirms that limited effect, not a new capture.

回滚将先前的检查点恢复为当前检查点。固定或 `keepPrevious: 1` 时，保留降级的当前图像；否则它会在分配释放后退出。将 `keepPrevious` 降低到 `0` 后，保留的先前检查点仍然可以回滚。如果两代都已固定，请在发布另一代替代品之前取消固定其中一代。

The collapsed **Advanced** section contains **Cloud devices**, **Pool**, **Snapshot retention**, and **Machine images**. Cloud devices manages profiles; Pool shows reserve counts and limits; Snapshot retention applies to all repositories. Machine images holds snapshots and builds without repository metadata, including uncertain captures. Saving machine settings refreshes eligibility without leaving the page.

快照检查和操作需要 `operator.admin` 和启用的 Crabbox 提供程序。仅当其方法被公布时，操作才会出现。 API 客户端使用 `crabbox.images.list` 获取本地快照状态，使用 `environments.list` 或 `environments.status` 上的 `includePreparedDetails: true` 获取池详细信息。列出快照不会联系提供商或公开设置命令或秘密值。

**Recover** 仅在不确定的捕获时出现。其确认与 CLI 的 `--acknowledge-provider-cleanup` 的含义相同：首先执行以下清理步骤。恢复清除保留；它不会停止工作人员或删除提供程序工件。

### <a id="recover-a-paused-capture"></a> 恢复暂停的捕获

检查本地所有权而不联系云：

```bash
openclaw crabbox warm-images --json
```

状态可识别捕获选择器、源租约、检查点引用和记录的设置诊断，而无需公开设置命令或环境值。医生报告待捕获和退役，但未使用 `doctor --fix` 清除它们。超过 20 分钟的捕获仍然有效；仅仅流逝的时间并不是恢复它的理由。只有明确不确定的结果才需要恢复。如果状态要求迁移，请先按照[升级热映像状态](/gateway/cloud-workers/warm-images#upgrade-warm-image-state)。

暂停的捕获不会阻止源租约清理，但对其不确定源的注册仍会被阻止，直到恢复清除保留为止。

Gateway warm-image maintenance runs at startup and during the periodic worker
environment sweep (every minute by default), including when the prepared pool is
disabled and no worker sessions are active. Maintenance follows the configured
provider's plugin activation policy. It retries uncertain captures until
their source lease is absent, stopped, released, or expired. Released and expired
leases cannot start another checkpoint; lease teardown still owns physical resource
cleanup. Maintenance matches the exact recorded lease ID in Crabbox's checkpoint
catalog. If no checkpoint exists, it
clears the capture reservation. If exactly one exists, it deletes that unvalidated
checkpoint before clearing the reservation, and logs the outcome. It never adopts
an interrupted capture's snapshot.

Multiple matching checkpoints, checkpoints already referenced by a published image
or allocation, failed lookups or deletions, unexpected responses,
and sources that are still running or unconfirmed keep the capture paused for
manual recovery. Doctor and warm-image inspection include the candidate checkpoint
IDs discovered during maintenance; warnings explain why automatic recovery stopped.

Before manual recovery, stop the owning Gateway, any original capture processes, and the recovered worker. Inspect the reported candidate checkpoint IDs, or use the source lease and capture time to reconcile the uncertain operation in Crabbox's checkpoint catalog, and resolve any untracked provider artifact. Only after those steps, copy the exact capture selector from status:

```bash
openclaw crabbox warm-images --recover <capture-selector> --acknowledge-provider-cleanup
```

The acknowledgement attests that the original capture and worker are stopped and untracked artifacts are resolved; elapsed time alone does not establish those facts. Recovery clears that capture reservation and its source lease's allocation, preserves known checkpoint references and all other allocation choices, and rejects a replaced selector. It does not stop processes, run provider commands, delete snapshots, or allocate a worker. Restart the Gateway afterward; the next eligible worker can capture again. Failed checkpoint retirements retry during periodic maintenance or that profile's later capture or warm-image-enabled worker teardown after provider deletion errors are resolved; they do not use capture recovery.

### <a id="upgrade-warm-image-state"></a> 升级暖图像状态

如果热图像状态请求迁移，请停止所属网关和原始捕获进程，然后运行：

```bash
openclaw doctor --fix
```

Doctor 在独占维护锁下迁移状态，保留检查点、分配选择和清理义务。较旧的空捕获标记将成为其原始恢复选择器的不确定捕获。不支持的记录保持不变并带有警告；配置等待所需的迁移。

较旧的 `warm-leases` 行记录已注册的类别，但无法确定租约是最初冷启动还是从检查点开始。这些行会阻止新的热图像分配，直到解决为止。医生报告他们的计数和准确的恢复命令。通过其原始网关或提供者解决每个租约，停止其工作进程和拥有进程，并在使用报告的选择器之前协调提供者工件：

```bash
openclaw crabbox warm-images --recover <legacy-allocation-selector> --acknowledge-provider-cleanup
openclaw doctor --fix
```

此恢复仅删除与该选择器匹配的未更改的旧行。它不会确定提供商缺席或为您清理机器。当清理不确定时保留该行。已被旧代码遗忘的检查点不会被重新发现；通过 Crabbox 手动协调这些内容。当分配、捕获或退出仍未解决时，不要针对相同状态运行旧的和新的编写器或降级。
