---
summary: "在隔离的 git 检出中运行代理任务，并自动进行快照和清理"
read_when:
  - "你想要为代理任务使用隔离的分支和检出"
  - "你正在为 Workboard 卡片配置 worktree 工作区"
  - "您想要将托管工作树存储在另一个磁盘或自定义文件夹中"
  - "您需要恢复或清理 OpenClaw- 托管工作树"
title: "受管 worktree"
---

Managed worktrees give an agent task its own git branch and checkout without placing temporary directories inside the source repository. OpenClaw records them in the shared state database and snapshots their tracked and non-ignored untracked contents before ordinary removal. [Capacity eviction](#capacity-and-eviction) also preserves the checkout if its recovery snapshot cannot be completed.

Projects cloned by OpenClaw always start new sessions in managed worktrees,
including when a saved folder points to the clone root. Omitting `worktree` or
setting it to `false` does not opt out. The shared clone is
the maintenance-owned source for refreshes, Git objects, and templates. The
project picker offers **New worktree** for these clones; explicitly registered
folders and agent workspaces can still use **Current checkout**. Opening a
repository URL also allocates a managed worktree.

Keep disposable builds and temporary clones in the session's `.openclaw/tmp/`,
which follows the [scratch cleanup policy](#snapshots-cleanup-and-restore). Save durable
outputs outside that directory. Do not create task worktrees inside a shared
project clone. Existing sessions retain their accepted working directories;
start a new project session to leave a previously selected shared checkout.
Unregistered nested Git worktrees are preserved because OpenClaw cannot prove
their ownership or lossless removal from their path names alone.

Agent shell commands receive `TMPDIR`, `TMP`, and `TEMP` pointing to the
checkout's `.openclaw/tmp/`. Changing a command's working directory does not move
its scratch root. Local native Codex shells (including Code Mode) and local CLI
agent processes use the same policy. This puts default temporary files on the
workspace filesystem instead of a host `/tmp` tmpfs. Keep workspaces on disk and
use the provided variables (for example, `mktemp -d "$TMPDIR/validation.XXXXXXXX"`).
Explicit command or sandbox environment overrides remain supported.

When scratch creation fails with `EACCES` or `EROFS`, OpenClaw uses its private
temporary directory if a safe one is available. Other workspace validation
failures still stop execution. This fallback leaves workspace permissions
unchanged and is outside the checkout's snapshots and workspace scratch cleanup.

Unix-domain sockets have much shorter path limits than ordinary files. A deeply
nested workspace can therefore fail socket creation with `AF_UNIX path too long`.
For those tools, select a short workspace path or explicitly override the temp
variables with a short directory and remove it when the command finishes. Such
overrides do not gain workspace scratch retention automatically. OpenClaw's test
runner already owns a short, process-scoped temp directory for native socket tests.

Docker and Podman have private `/tmp`, `/var/tmp`, and `/run` tmpfs mounts by
default; they do not bind the host's `/tmp`. Their agent commands instead default
to `.openclaw/tmp/` in the writable workspace mount. If the sandbox user cannot
create or write that directory, or the workspace is read-only, commands use
the container's `/tmp` without changing workspace permissions. By default,
that scratch stays in private tmpfs until the
container lifecycle releases it. Maintenance expires workspace scratch
in registered local sandbox workspaces, with the same live/queued-session guard.
Container retirement also releases the private tmpfs mounts. Remote execution
uses the remote host's environment and lifecycle; Gateway-local paths are never
forwarded to it. Programs that explicitly select `/tmp` bypass this policy;
OpenClaw does not sweep arbitrary host temp entries based on their names.

Branch pickers display the last recorded local refs while discovery refreshes in
background. A refreshing indicator stays visible until the Gateway sends the
updated options; slow Git keeps cached choices available. Discovery never fetches
from a remote or scans checkout contents. Ref changes and Git initialization in
the selected folder or an intermediate parent invalidate the suggestions, so a
new nested repository supplies its own branches. Session creation validates the
selected base before changing a checkout.
Failed or non-Git discovery becomes eligible for another user-requested read after
five seconds of elapsed time, even if the system wall clock moves backward.

When the selected source is a folder inside a Git repository, **Recents** keeps
that folder rather than replacing it with the repository root or the managed
checkout. Choosing the recent source again starts the next session in the same
selected folder.

When a new chat starts a managed worktree, OpenClaw can begin the first model
turn while the checkout finishes. It first prepares the project instructions,
workspace skills, and other prompt files from the selected Git commit in the
final worktree directory. The initial prompt therefore uses the same paths and
contents as a completed checkout. Workspace tools, including PDF analysis,
local message attachments, and generation tools reading local references, wait for checkout and the session's
initial diff baseline. Tools that do not use the workspace can run immediately,
including generation with inline or remote references. Completion also waits
for preparation, and a preparation failure ends the turn with a retryable error.
If workspace ownership expires or is lost, retry the operation. Caller access
revocation is separate: restore access before retrying. Preparation diagnostics
retain the failing phase when a lease error wraps the original failure.
Accelerated clones can start prompt preparation once their files are complete,
while Git index preparation finishes behind the same workspace-tool gate.

Repositories with setup scripts, included files, unsupported checkout transforms,
or project configuration whose required files are not yet available finish preparation before
the first turn starts. Active bootstrap hooks, including `bootstrap-extra-files`,
also retain complete preparation so configured instructions remain available.
Sandboxed projections require a fully published worktree before startup, as do
required remote-worker placements. Codex configurations without native tool-hook
admission and plugins that read workspace files while constructing tools wait for
preparation before starting their model turn. An explicitly
requested worktree name or existing session title can name the checkout.
Otherwise, allocation chooses a short generated name while display-title
generation runs in the background.

Worktree registration waits at most 30 seconds for a shared repository Git
operation, including object repair. After one second it logs the wait; if the
operation remains busy, creation reports a retryable error naming the repository
wait. A timed-out registration cannot create a checkout later. Git operations
that have already started retain their normal execution and cleanup budgets.

拉取请求统计信息可能会刷新托管结账中 Git 的缓存文件时间戳；他们不暂存内容或更改提交。用户管理的结帐统计数据保持其索引不变。

## <a id="existing-folders-on-devices"></a> 设备上的现有文件夹

An existing folder on a device is separate from a managed worktree. A compatible
paired session host can run a session directly in an absolute folder on that
specific device. OpenClaw does not clone, snapshot, transfer, reconcile, or remove
that folder as a managed worktree. Choose **New workspace** or a repository source
when you want an isolated, OpenClaw-managed workspace instead. See
[session hosting](/nodes/session-hosting#work-in-an-existing-device-folder).

## <a id="sandboxed-sessions"></a> 沙盒会话

Sandboxed project sessions use a private Git checkout for execution,
while the managed worktree remains the source of truth for accepted changes.
Docker and Podman support this local projection. The host repository's shared Git
metadata and ignored-file provisioning are not mounted or copied into it.

Changed local checkpoints report `Local workspace checkpoint capture` in the
`agents/worktrees` log, with the worktree ID and selected `path=snapshot` or `path=paused`.
The rendered `reason` distinguishes adaptive direct capture, a non-subvolume root,
an unavailable Btrfs clone backend, clone failure, and a nested-subvolume fallback.
`attemptedSnapshot=true` also identifies a snapshot attempt that fell back to
paused capture; `cloneError` names an expected clone failure code.
`preCopyMs` measures from completed pause preparation to the copy attempt,
including settlement of an earlier checkpoint. `copyMs` covers the complete
native copy helper, and `postCopyBeforeResumeMs` covers the interval from its
completion to the resume call. `resumeMs` sums resume calls, including container
inspection, unpause, and receipt persistence. Missing measurements appear as `-`.
These are owner-operation timings, not syscall or writeback timings, and their
sum is not the container's frozen duration. The record follows finalization
attempts, including failures that retain a pause. `accepted=true` means
synchronization returned successfully; it does not certify that resume succeeded.

Managed source checkouts also prepare new default-branch tips in the existing idle
pass after a successful accelerated create. The Gateway remembers up to 32 active
checkout recipes in memory for 24 hours, including source-only checkouts used by
sandboxes. It discovers repositories serially, at most once per repository every
two minutes, and defers for foreground work or host I/O pressure. Background
preparation uses the ordinary template single flight and generation retention;
requests for the same new commit join that build. A startup send whose accepted
base already has a ready generation uses that generation, even while a different
commit is building. This applies to both managed and sandbox templates and keeps
the session’s HEAD, index, and dependencies on its accepted base. Linux Git and native clone
children use idle I/O priority, and macOS children use background task policy.
Restarting the Gateway clears these recipes; the next successful create registers
the repository again. Background work does not extend the 24-hour window.

On Btrfs, APFS, and ReFS, new private checkouts with a committed `pnpm-lock.yaml`
can reuse installed dependencies. OpenClaw prepares the dependencies once in a
disposable sandbox, then clones the prepared checkout for each session. After the
Gateway is ready, the same idle pass prepares dependency templates for the recent
source-only checkout recipes described above, even before their first sandbox use.
It reuses the managed pass's resolved default tip and fetch cooldown. Matching
sandbox policies include creator-role-required sandboxes when the agent's sandbox
mode is `off`. After each completed pass, the Gateway checks again after one idle
minute. Background preparation does not renew the 24-hour eligibility window;
template generations keep the existing cleanup policy. Background dependency installs
use `ionice -c 3` inside the Linux guest. Images without `ionice` defer dependency
installation to the foreground, which keeps normal priority. Background passes
run serially and defer for foreground work or host I/O pressure; each build keeps
the existing disk admission and generation retention. Each pass selects the newest
default base rather than queuing intervening commits. If the base owner publishes
a newer commit during a build, that obsolete background build is cancelled and
settled before another pass. A session arriving during preparation
waits for the same build; later checkouts reuse `node_modules` and the default
projection manifest. Other selected commits
still run dependency installation on first use. When Git attributes are unchanged, OpenClaw clones a prepared template into a separate generation,
imports only the new Git objects, and checks out the source delta before reinstalling
into its retained dependencies against the selected frozen lockfile.
A lockfile change updates dependencies without rematerializing unchanged source files.
Repeat installation still runs repository lifecycle scripts when manifests and
lockfiles are unchanged. Refresh reuses compressed Git objects without searching
the entire snapshot for new deltas; obsolete source objects are still removed.
Ready sandbox generations are immutable and reuse their publication-time validation.
Installation output is still validated after the builder stops, before publication.
Preparation logs distinguish native snapshot cloning (`templateClone`), installer
shutdown (`templateRetire`), and publication validation (`templateValidateOutput`).
`templateDetails.identity` identifies the template backend, cache key, and content
key; the dependency-builder message carries the same `identity`. The `sandbox-`
backend prefix identifies dependency templates, separately from source checkouts.
Preparation summaries are emitted at completion: subtract `durationMs` from the
log timestamp to find their start. A builder message inside that interval is not
evidence of a template that was ready before the request began.
The `snapshot` phase measures the content manifest, not the native filesystem clone.
Nested phase durations are inclusive; do not add them to their parent duration.
Concurrent requests for that commit share the refresh. Attribute changes
build a fresh template so checkout transforms also apply to unchanged blobs. Refresh never changes the source generation, including while
another session is cloning it. Each
clone still receives only the selected source snapshot in its private Git object
store. Shutdown cancels preparation and
drains accepted installer cleanup. Validation leaves the last-good generation published;
refreshes and replacement builds publish atomically after preparation succeeds. An
interrupted build leaves that previous generation available for requests with matching
inputs. Before publishing a template, OpenClaw fences
the disposable installer against restart and verifies that it has stopped. Container
removal runs serially in the background, so a slow Docker or Podman removal does
not delay the prepared workspace. Failed removals remain registered, log a warning,
and retry during housekeeping, including after a Gateway restart. This cleanup
also runs when ordinary sandbox idle and age pruning are disabled.
The private checkout storage must support filesystem acceleration, and
`worktreeAcceleration: false` disables this preparation too.

Sandbox preparation retains up to four recently used generations per repository
and private template root, across runtime identities. Returning to a retained
commit reuses its prepared dependencies instead of refreshing the shared template
back and forth. Every build still passes disk admission. Live clone and installer
readers can temporarily retain additional generations; cleanup never removes
their files before those readers settle.

The template registry keeps compressed content manifests in a process-local LRU
bounded to 64 MiB, keyed by generation, selected commit and build-cache path policy.
A matching preparation uses that manifest instead of hashing the cloned source again. Commit refreshes reuse
unchanged file hashes from the previous generation using Git's source delta;
metadata discovery still records empty directories and changed input markers.
Missing manifests or changed checkout attributes use a full capture. Canonical
workspace edits are reconciled separately, so cached template contents never
replace authored changes. Retirement deletes the cached manifest. After a Gateway
restart or cache eviction, the first preparation rebuilds it; the template registry
does not persist manifests.

Older runtime identities become eligible for cleanup after six unused hours.
The most recently used identity keeps the ordinary idle retention window, subject
to the four-generation limit. Hourly maintenance shares the existing deletion
spacing and IO-pressure limits without holding the template publication lock while
waiting. Completed projections have independent Git metadata and COW file references,
so retiring their original template does not remove their files or dependencies.

依赖项准备使用选定的沙箱映像、网络限制和来宾工作目录，无需配置凭据、自定义绑定挂载或设置命令。 Git 元数据在安装期间保持只读状态。无论 Git 忽略拼写如何，仅保留 `node_modules` 目录作为附加输出；生成的本机协议文件和其他设置工件不共享。作为此准备工作的一部分，存储库代码永远不会在主机上运行。非沙盒存储库设置的现有权限要求保持不变。对于 `network: "none"`，pnpm 使用离线模式，因此丢失的包或元数据缓存会立即回退，而不是通过网络重试等待。

The reusable generation binds the source commit, frozen lockfile, immutable image
(including its Node and pnpm versions), guest path, and sandbox policy. A changed
generation uses a distinct builder identity, including incremental refreshes.
Exact commit identity remains necessary because repository lifecycle scripts and
local packages can consume source files outside the lockfile and manifests.
Background housekeeping recovers interrupted builders independently of template expiration. Installation failure or changed tracked source
records a warning with a bounded, redacted tail of the installer output and keeps
a source-only template for that generation. Repeated preparations with the same
inputs reuse that source-only template without rerunning the failed install. Missing
lockfiles, unsupported filesystems, and unavailable images use source-only
checkout. The agent can install normally in that private checkout. Dependency
preparation does not update an already-used session when its lockfile changes.
Layouts whose pnpm virtual store is outside `node_modules` also use the
source-only fallback, preserving their ordinary installation contract.

See [Workspace access](/gateway/sandboxing/workspace-access#managed-project-workspaces)
for write policy, reconciliation, and conflict recovery. To update an existing
local sandbox workspace from its selected repository base, use `github_publish`
action `refresh_base` before tests and Auto Review.
For an open PR originally published from this conversation, refresh uses that
PR's current destination, including an externally changed base branch. It keeps
the original PR selected for subsequent publication; the earlier publication
receipt remains unchanged.
Publication and base refresh reuse exact commits already stored locally instead
of fetching them again. Partial clones still fetch missing contents when the
operation needs those files. Missing publication commits use the cached target
and default base tips for fetch negotiation when available, avoiding unrelated
session histories while retaining commit ancestry and trees. When a cached base
and an existing promisor registration for the publication URL are available,
acquisition uses temporary Git metadata and writes directly to the existing
object store. This avoids scanning every session ref before negotiation; local
refs and shallow boundaries stay unchanged. The first filtered fetch for a URL
uses the original repository so Git can register it for later content hydration.
Managed worktree default-branch refresh uses the same isolated object-store
transport regardless of origin's configured fetch mappings. It fetches only the
default branch and publishes its tracking ref; additional PR refspecs and custom
destinations do not broaden that operation. The shared repository's ref-mutation
queue is held only for ref publication, so other worktrees can register while
transport runs. Origin's effective transport settings, other branches, and the
source `FETCH_HEAD` remain unchanged. An unavailable cached base is fetched through
the same isolated transport; ordinary explicit fetches still own broader ref
refresh and repository repair.
Isolated fetches snapshot the selected remote and effective transport policy in
a private temporary Git config file. Branch settings and unrelated remotes stay
out of that snapshot, so large shared-clone configs do not exceed process-launch
environment limits. Conditional includes resolve against the source checkout;
the isolated fetch does not reread user or system config.
Only sessions with a writable managed sandbox are offered this action; direct
host sessions merge the base with git in their workspace before publishing.
Resolve reported conflicts and repeat it with `conflictsResolved: true` and the
returned `baseCommit`. Completion stages current source inside the sandbox while
retaining its HEAD and commit
history; use the returned local/base Auto Review target before publishing. The host retains the integrated base ancestry; guest Git metadata,
host credentials, and unrelated ignored host files remain separate.

Local sandbox baselines share immutable directory packs and compressed source path
sets in the existing shared-state database. Sessions on the same source tree
reuse those records. Compact file fingerprints let a restarted Gateway reuse
unchanged hashes while detecting same-size edits and files moved by directory
renames. Initialization retains the identities and timestamp eligibility observed
while hashing its private checkout, so the first reuse can use those same facts.
Fresh sandbox projections also include producer-created protected skill directories
in that initial baseline. A prepared template supplies the unchanged file inventory;
adding the mount directories does not require another whole-workspace checkpoint.
Filesystem discovery still checks for additions and deletions on every
scan. Existing projections convert one at a time during reconciliation; database
open does not rewrite their inventories. Local checkpoint acceptance reuses the
prepared tree and checks the affected target paths for conflicts. It does not
build another target manifest that the checkpoint would discard; rollback
journals and pending-conflict recovery retain their existing ownership.

Reconciliation journals contain the old bytes of changed paths needed for rollback,
not a history of accepted checkpoints. Acceptance clears the journal together with
publication of the accepted baseline. Large local rollback packs use a separate
worker-prepared publication buffer transferred to the database worker; the original
remains available for recovery. Oversized-mutation diagnostics inspect payloads in
that worker, keeping pack serialization and diagnostic parsing off the Gateway thread.

The hourly maintenance job owns manifest cleanup; archive-triggered passes do
not repeat the global scan. Cleanup records pending work in the existing
machine-state table when the workspace writer prepares content or changes a
manifest reference. Two sweep epochs retain the preparation grace period; a
completed sweep settles that work only if no later write needs another epoch. Unchanged maintenance passes skip the
reachability scan, including after restart. Interrupted sweeps remain pending,
and databases without the marker receive an initial sweep cycle.

Archive preparation compares live sandbox files with that accepted tree in the
filesystem worker. If Git already preserves every accepted file and directory,
cleanup needs no separate workspace overlay. Ignored files and empty directories
still retain their restore receipt, and owner protection gates removal.

This storage format requires [shared-state schema 35](/reference/database-schemas/state-schema-history#state-schema-35).
Let pending workspace operations settle before downgrading. Older builds refuse
the newer schema; rollback requires the verified pre-upgrade backup and its
matching build. Keep private projection files and pending recovery data intact
when returning to a supporting version.
Versions that support projections but predate `refresh_base` reject a retained
result from an interrupted base transfer. After both copies accept, that result is
cleaned and native merge state owns any remaining conflict resolution. Complete
refresh and conflict resolution on a supporting version before downgrading.

## <a id="choose-where-worktrees-are-stored"></a> 选择工作树的存储位置

默认情况下，OpenClaw 将托管结账存储在 `<openclaw-state-dir>/worktrees` 下。在 `openclaw.json` 中设置全局 `worktreeRoot` 选项以使用其他文件夹或磁盘：

```json5
{
  worktreeRoot: "/mnt/workspaces/openclaw-worktrees",
}
```

使用网关主机上的绝对路径，`~` 作为网关用户的主目录，或以 `~/` 开头的路径作为其中的文件夹。相对路径被拒绝。网关用户必须能够创建和写入该目录。

此设置适用于所有托管工作树，包括会话、手动和工作板工作树；没有每个代理的覆盖。它仅更改结帐存储。共享状态数据库、已配置的忽略文件的快照、分配限制和清理生命周期仍与同一 OpenClaw 状态目录关联。

更改 `worktreeRoot` 会影响新的分配。现有注册的工作树保留其记录的路径以供重用和清理，而删除的工作树则恢复到其原始路径。当此设置更改时，OpenClaw 不会移动现有结账或快照。保持其原始存储可用，直到不再需要这些工作树为止。

在默认的国有工作树目录之外，清理仅作用于已注册的工作树和加速模板。它将不相关的、未注册的文件夹单独留在您的自定义位置。

有关该选项的默认值和范围，请参阅 [ 配置参考](/gateway/config-runtime#worktreeroot)。

## <a id="capacity-and-eviction"></a> 容量和驱逐

`worktreeMaxCount` 为共享状态目录的所有代理、存储库和所有者之间的实时管理工作树和挂起创建设置了一项限制。默认为 **4096**。没有单独的每个代理或每个存储库的计数上限。要允许在更大的磁盘上进行更多签出，请在 `openclaw.json` 中增加它：

```json5
{
  worktreeMaxCount: 8192,
}
```

The policy is: **squashed/merged first, then by age including unsaved data**. Cleanup prefers branches merged into the repository's default branch, then branches detected as squash-landed, then idle checkouts ordered from oldest to newest by last use. Manual worktrees and moved branches remain capacity candidates. A failed recovery snapshot preserves the checkout, including nested repositories and unreadable contents; recorded retry and preservation receipts also protect it from capacity eviction. Commit or otherwise back up work you need to retain.

Creation and snapshot restore reserve a persisted slot before preparing files. Name and owner checks happen at that reservation; materialization, ignored-file provisioning, and setup then run independently of other creates. Publication atomically replaces the pending slot with a live record. Concurrent requests for the same owner wait and reuse its completed checkout. Capacity admission waits for an in-progress creation when its slot prevents admission; pending checkouts are never eviction candidates. The global allocation lease covers reservation and count checks only. Snapshot capture, hydration, restoration, rollback, and recursive deletion retain checkout custody outside that lease, so slow maintenance does not block unrelated allocations. Eviction claims the selected checkout against run admission and checks its authoritative binding before destructive work.

Sandbox projection preparation uses its existing worktree's mutation lease, so a cold
dependency build does not hold global creation capacity. Preparations of the same
template still share one build. Disk reservations account for concurrent writes;
a preparation waiting for disk capacity releases its worktree and projection leases
before retrying.

Full Git checkout materialization can continue beyond five minutes while Git
reports progress. Five minutes without output stops the checkout with a retryable
error; cancellation still stops it immediately. A single large file or a silent
object lookup can still reach the idle timeout. Registration and other Git
operations retain their existing execution deadlines.

The `managed worktree preparation` log reports `errorClass` and `errorPhase`
when preparation throws, including the innermost failed timed phase. Failures
outside a timed phase use `unattributed`. The receipt omits error messages and
command output.

Lease acquisition appears separately as `allocationWait` for global slot admission,
`mutationWait` for checkout custody, and `capacityWait` for disk reservations.
These durations also appear in slow-chat diagnostics under `worktree.<kind>`.
`reservation` measures the protected allocation work after acquisition. Phases
can overlap, so their sum is not the total preparation duration.

`provisionEstimate` measures included-file discovery and byte estimation before checkout;
`provisionInspect` measures fresh selection before copying, after source custody is reacquired.

Linux provisioning records `clonedFiles`/`clonedBytes` and
`copiedFiles`/`copiedBytes` in `copyDetails` when GNU coreutils 9.2 or newer
reports the transfer method. `reflinkFallbackReason` records the first reported
clone fallback. `reflinkFallbackRootHash` and `reflinkFallbackPrefixHash` identify
the resolved source checkout and the first fallback file’s top-level path component,
respectively (first 16 hexadecimal characters of SHA-256; no literal paths).
`reflinkFallbackErrno` classifies the report as `EOPNOTSUPP`, `EINVAL`, `EXDEV`,
or `unknown`. When older coreutils reports only `unsupported`, one clone-only
probe of the still-pinned source writes into private staging. Its separate
`reflinkFallbackProbeErrno` records the error class, `unknown`, or
`clone-succeeded`; a probe cannot establish the original attempt’s errno and
never retries byte copying. Older tools or incomplete reports use
`unreportedFiles`/`unreportedBytes`; they are never counted as confirmed clones.
Byte counts are admitted logical source sizes for completed copy batches, not physical
storage writes. Cross-filesystem and incompatible filesystem-policy copies may
still fall back to copying bytes. These counters describe included-file
provisioning, separately from native template snapshots.

Native template copies record `nativeCloneCount` in `templateDetails`. On Linux,
`nativeCloneWriteBytes` sums the worker's `/proc/self/io` `write_bytes` increase
during completed clone calls. This is kernel IO accounting at page-dirtying time,
not measured device traffic, logical tree size, or evidence of a byte-copy fallback. It excludes
worker startup, Git checkout/index writes, and failed clone calls. A Btrfs snapshot
can incur metadata writes while sharing file contents. Operations without IO
accounting, including macOS clones, increment `nativeCloneUnmeasuredCount` instead
of reporting zero. Native copies require cloning; unsupported clones fail rather
than silently copying the tree.

Bulk template cleanup and interrupted projection replacement run in a bounded
child process, leaving the Gateway's shared filesystem threadpool available for
session reads and writes. Cleanup still finishes before the path is reused.

存储库支持的创建在等待容量接纳之前发现非托管的 Git 分支和签出路径。预留仍会检查分配租约下当前的托管名称、所有者和待处理插槽。 Git 在创建签出时强制执行分支和路径冲突，包括发现后的外部更改。每次准入重试都会刷新其 Git 库存。

If a registered project's checkout is busy, creation releases allocation before waiting for that project. Other repositories can continue reserving and creating workspaces. Once project access is available, creation releases it and retries the reservation with current source, owner, name, and capacity checks. Registered-source waits share the existing 30-minute creation contention budget, including source checks before checkout and before final session binding. The accepted request stays pending and cancellable while waiting; it continues when access becomes available without another request. Source contention after checkout or setup waits at that stage without repeating completed work.

Source custody inspects managed checkout and Git storage ownership once per operation. Destination protection reuses that inventory while reserving a slot, so ordinary repository creation does not rescan every managed repository under the allocation lease. Unchanged inspected paths reuse the database owner's prepared ancestry index; changed paths update it while in-flight operations retain their original snapshot. Filesystem aliases and external Git metadata are still inspected for each operation, and cleanup checks live dependencies before deleting a checkout.

失败的创建在确认清理后会释放其插槽。如果调用者崩溃或本机操作具有不确定的结果，则在证明调用者已死亡后，下一个分配或 `openclaw worktrees gc` 会回收计数容量。它保留未完成的结帐及其名称并报告其路径。在手动恢复这些文件之前检查 Git 注册和任何幸存的本机进程； cleanup 并不假设父进程死亡停止了本机写入。恢复托管不会将不完整的签出发布为就绪，也不会阻止使用未使用的名称进行新的签出。 Creation 在准入重试和租用等待期间共享一个 30 分钟的争用预算。成功的结帐、配置、设置和发布不会消耗该预算；等待预算用完后，仍然可以获得可用的租约。进一步的争用会报告检查和清理命令，而不是开始另一次等待。现有记录不需要架构迁移。在降级到不理解这些保留的版本之前，先解决挂起的操作。

有效的业主租赁可以保护活跃的运行。如果创建需要驱逐活动运行，则 OpenClaw 会拒绝它并指定上限和活动所有者。让这些运行完成或提高 `worktreeMaxCount`，然后重试。后台清理和创建准入共享相同的容量所有者，包括并发创建和快照恢复。删除的签出及其保留的快照不再占用实时工作树槽。

驱逐会保留其他托管签出所需的源存储库和 Git 存储，包括通过 `git clone --shared` 借用的对象。创建和快照恢复也保留源托管，因此释放它们的槽不能清除它们需要的对象捐赠者。

降低设置会将逐出策略应用于现有结账。磁盘空间检查仍然独立应用：增加计数不会绕过测量的分配和快照保留。参见 [`worktreeMaxCount`](/gateway/config-runtime#worktreemaxcount)。

Creation hydrates only the selected commit's missing contents. Its object census
returns only missing IDs, keeping preparation responses small for large checkouts.
The batch fetch uses that commit as its only negotiation tip, avoiding reads of
unrelated session branch tips even though object negotiation is disabled.
Neither creation nor snapshot removal scans every promisor pack to classify missing
objects. Removal fetches missing contents first and requires an offline census with
no missing objects before snapshot capture. Unrecoverable locally authored data
still preserves the checkout. Successful
default-base hydration is already shared by commit while the Git worker remains
active. Hydration failures are not cached.

## <a id="filesystem-acceleration"></a> 文件系统加速

OpenClaw automatically uses filesystem acceleration for new managed worktrees when supported. Linux uses native Btrfs snapshots without requiring the `btrfs` command, or per-file reflinks on XFS. macOS uses a native APFS directory clone, preserving independent file contents, executable modes, and symbolic links. Windows uses ReFS block clones, including on Dev Drive volumes. OpenClaw keeps the template on the same writable filesystem as the new checkout; the source repository can be on another filesystem. Effective checkout filters, sparse checkout, or external attributes in the target or template use normal Git checkout. Enabling Git's `extensions.worktreeConfig` or configuring sparse checkout in another worktree does not disable acceleration for full checkouts. Template reuse includes the effective per-worktree configuration, so changing a template's checkout settings invalidates it.

要选择退出，请设置：

```json5
{
  worktreeAcceleration: false,
}
```

省略该选项或将其设置为 `true` 可启用自动选择。将其设置为 `false` 对新工作树使用正常的 Git 签出和文件复制。现有工作树保留其内容和生命周期。 NTFS、ext4、HFS+ 和其他不受支持的文件系统使用正常的 Git 路径。不可用的本机绑定或失败的克隆也会回退到 Git； APFS 和 ReFS 文件数据克隆绝不会默默地替换加速路径内的普通文件副本。

APFS 和 Btrfs 操作使用隔离的本机助手，无需更改网关进程的文件系统配置。 APFS 加速也可以在 Rosetta 下使用匹配的 x64 本机帮助程序运行。 ACL 检查在元数据工作器中运行；未知的 ACL 状态或可继承的父 ACL 选择正常的 Git 签出。网关和这些帮助程序保留 fs-safe 的 `auto` 本机默认值。显式的 `FS_SAFE_NATIVE_MODE=off` 或 `OPENCLAW_FS_SAFE_NATIVE_MODE=off` 也会禁用这些帮助程序。只读元数据工作人员可以在取消时停止；恢复在触及其目标之前等待写助手退出。

在 Windows 上，将 `worktreeRoot` 指向 ReFS 卷上的目录，例如 `D:\worktrees`。 ReFS 提供文件块克隆而不是可写目录快照：OpenClaw 创建目录树并克隆每个文件的数据。全集群可以共享存储；部分文件尾部和文件系统元数据仍然消耗空间。网关需要普通文件访问权限（而不是管理员访问权限）才能在现有卷上克隆工作树。

OpenClaw retains up to four recently used source-template generations per repository, destination root, and checkout mode. Returning to a retained commit reuses its generation without refreshing or rebuilding it; live readers can temporarily keep additional generations until cleanup can retire them. Concurrent creates share one cold build and retain the ready template while cloning independently. While that ready generation has readers, further creates acquire reader custody atomically without waiting for the template mutation lease. An idle template is validated under that lease before reuse. Concurrent callers in the same process share the pending preparation wait, then each acquires its own reader custody instead of queuing another mutation lease. Once all readers settle, the next reuse validates the idle template again. Template retirement stops new readers before touching files and waits for accepted readers to settle. Replacing an unusable generation unpublishes it under a separate registry key; background housekeeping or `openclaw worktrees gc` removes its files and Git registration. New requests wait for the replacement build, but do not wait for deletion of the old tree. The old generation continues to occupy disk space until cleanup runs. A changed commit clones a valid source template into a separate generation and advances that clone through Git, writing only changed files. Checkout policy or `.gitattributes` changes rebuild it so transforms apply even to unchanged blobs. The previous generation stays available to readers while its replacement is built; the new commit and content identity become available together after Git finishes. Existing cleanup retires idle generations beyond the four-generation bound. Cleanup retires templates unused for seven days once their readers have settled. Uncertain native operations retain template custody while their process owner is live or unknown. The next template acquisition or cleanup reclaims readers whose process owner is definitely dead, without requiring an OS reboot. Allocation and template mutation leases retain their existing expiry-based recovery. Git continues to own worktree registration, indexes, and branches; the filesystem backend supplies the shared file contents.

Sandboxed source-only sessions also reuse templates. Template creation, validation, and index refresh use the same isolated Git configuration as ordinary source-only materialization, so repository filters never run on the host. Ordinary and source-only checkouts have separate template and prepared-checkout slots per repository and destination root. Alternating between them preserves both templates while their content identities still prevent reuse across checkout policies.

The Gateway keeps one prepared checkout per active repository, destination root, and checkout mode. After a successful accelerated creation, the existing maintenance owner refills that slot asynchronously and serially, subject to normal disk admission. A matching ready slot is consumed once by moving its files and transferring its prepared index into the request's normal Git registration. The request validates only the independent slot it will consume; unused source-template validation stays with refill or a pool miss. It does not clone the template again. Empty, unfinished, modified, or stale slots use the normal checkout path; a changed commit, template generation, or checkout policy cannot reuse the old slot. Setup scripts and included files still run through normal per-request preparation. Hourly cleanup releases slots idle for an hour, and interrupted preparation uses the existing template recovery path. No additional configuration is needed.

准备日志包括 `templateDetails` 以及后端、选择或失败原因、克隆字节估计以及错误代码（如果可用）。原因区分禁用加速、空或配置文件签出、本机探测、ACL 拒绝、签出策略、丢失或过时的模板、模板创建和磁盘准入。

When a managed or sandbox refresh selects a cold rebuild, `refreshRejectReason`
distinguishes a missing template directory, failed old-generation validation,
changed `.gitattributes`, incompatible checkout policy, or a failed Git diff probe.
`validationFailure` identifies checkout policy, status-probe failure, malformed
status output, dirty files, or a mismatched HEAD. Failed probes include the bounded
`refreshErrorClass`: `exit-nonzero`, `timeout`, `no-output-timeout`, `signal`, or
`output-truncated`. These facts survive through the final preparation outcome;
they contain no command output or paths. `missReason=commit-changed` still describes
why selection missed, separately from why incremental refresh was rejected.

Preparation phases are inclusive. For sandbox dependency preparation, `checkout`,
`setup`, and a concurrent caller's `mutationWait` are inside `templatePrepare`;
`templateApply` measures each private clone separately. A warm caller waiting
for a build therefore reports preparation time without running a second install.
For managed source checkouts, `checkout` includes its child phases; do not add it
to `templateApply`. Sub-phases separate registration metadata and inspection, commit preparation, clone admission estimates, destination preparation, marker replacement, index location/copy/refresh, prompt publication, template release, and warm-slot acquisition/application. The clone-byte estimate is a disk-admission allowance, not measured bytes written.

The `workspaceWait` phase records waits for private sandbox workspace reconciliation custody and for an already-running preparation. It includes waits behind another caller's dependency-template build, even when the waiting caller ultimately reuses the prepared workspace without selecting a template itself.

Slow chat startup details under `attempt.setup.sandbox.workspace_selection.prepare.reconcile` also name source admission, reservation, initialization, baseline persistence, and checkpoint synchronization. Checkpoint children separate directory validation, rejected-result repair, canonical export, and projection import; warm reuse reports these children under `reuse.reconcile`. These fixed, cumulative phase names appear on the existing slow chat line, including preparation during media staging. Initial projection custody waits precede `prepare.reconcile` in `prepare.acquire`; nested template selection and cloning remain inclusive, so do not add parent and child durations.

Under `attempt.setup.sandbox`, `layout.skills_sync` measures skill synchronization,
while `layout.mount_sources` and `layout.checkpoint` identify subsequent mount preparation
and reconciliation. `workspace_selection.owner.session`, `.owner.registry`, and
`.owner.handoff` distinguish owner-resolution waits; `workspace_selection.baseline.prepare`
and `.baseline.accept` separate manifest preparation from accepted baseline publication.

The `provision` phase includes ignored-file selection (`provisionInspect`), copy admission and worker preparation (`provisionCopyWait`), safe file copying (`provisionCopy`), and repository script execution (`setup`). Selection includes the Git worker queue. `provisionCopyWait` includes filesystem worker queueing, startup, and eligibility checks before the first authorized mutation; `provisionCopy` covers the remaining copy work and safety checks. Copying runs in a filesystem worker so other sessions remain responsive; the new worktree waits for copying to finish before becoming ready. `provisionCopy` starts at the first authorized copy-directory or file admission. Safe copying requests copy-on-write cloning when supported and falls back to ordinary copying otherwise; destination files remain independent of their source. On Linux with procfs and GNU `cp`, selected directories are admitted once and retained by descriptor; batches of up to 128 pinned files are reflinked through private staging while preserving nanosecond timestamps. One small helper runs those batches, so each batch does not fork the Gateway's resident address space. Other systems retain the portable guarded copier. `copyDetails` records the selected copier and fallback reason, admitted source bytes, batch and Gateway-child counts, synchronous spawn time, child wait time, and live-authority check count/time. Source bytes describe selected content, not exclusive disk usage; reflinks can share those bytes. These bounded diagnostics include no file paths. Creation records the provisioned file paths; later recovery snapshots may replace that ledger with file modes and chunk counts. Those snapshot fields describe recovery storage, not whether initial provisioning used a reflink. Source custody waits and disk admission also occur inside `provision`; `diskAdmission` accumulates space checks across the entire preparation, so it is not exclusively a provisioning sub-phase. These timings do not log paths or setup output.

用于模板签出的私有 Git 索引副本更喜欢本机写入时复制（包括在 APFS 上），并在克隆不可用时回退到独立字节副本。安全快照使用 Git 的只读状态和缓存的文件元数据来识别更改。干净的签出重用已提交的树，无需构建私有快照索引；更改结帐仅散列选定的路径。隐藏索引标志不排除对快照的编辑。

Supported filesystems keep using copy-on-write templates even when an isolated Git checkout is faster. Avoiding repeated file-data writes protects other work sharing the volume during concurrent creation. Unsupported filesystems and failed clone operations retain normal Git checkout; no calibration checkout is needed after restart.

没有文件数据的新签出（包括空会话工作区）使用正常的 Git 签出，无需准备或克隆模板。

如果模板清理无法获取其模板租约或读取其缓存，OpenClaw 会记录警告并继续普通工作树和快照清理。稍后的清理过程会重试模板停用。

共享工作树模板仅包含签出的源。 `.worktreeinclude` 配置和 `.openclaw/worktree-setup.sh` 仍然在其现有权限下为每个新工作树单独运行。私有沙箱依赖模板遵循上面单独的准备合同；他们从不从主机存储库复制被忽略的文件。写时复制快照共享存储，直到文件发生更改；它们的实际节省取决于存储库和后续写入。

第一个加速工作树包括通过 Git 准备模板的成本。后来的 APFS 工作树在一次本机操作中克隆整个目录。 OpenClaw 在更新 Git 的缓存文件元数据之前以有限的本机批次读取共享数据流身份，从而避免重新读取已证明未更改的文件的内容。 Git 元数据准备计入时间戳安全延迟，因此在克隆的时间戳边界之后完成它不会增加另一个等待。 Git 仍然会验证生成的索引并检测后续编辑；不支持的索引格式和未经验证的文件会接受普通的 Git 验证。

Apple 不鼓励通过 `clonefile` 进行一般目录克隆，但未发布其完整原理。一项经过验证的限制是目录克隆不会将目标继承的 ACL 权限应用于后代。当目标父级具有可继承的 ACL 条目、模板根携带 ACL 或 ACL 检查失败时，OpenClaw 使用正常的 Git 签出。它会再次检查克隆以捕获准备期间的策略更改。仅目标父级上的不可继承 ACL 不会禁用加速。 Git拥有权限继承； OpenClaw 克隆后不会重写 ACL。

快速路径仅限于OpenClaw的私有源模板；不要在模板缓存内自定义 ACL。取消会等待已启动的本机克隆完成，然后恢复才能到达其目标。

对于包含许多小文件的存储库，ReFS 克隆可能比本机 Git 签出需要更长的时间，因为每个文件都需要独立的元数据，并且 Git 会刷新其索引。如果结帐延迟比源存储节省更重要，请使用 `worktreeAcceleration: false`。

## <a id="repository-source-profiles"></a> 存储库源配置文件

完整源仍然是默认值。要在创建 **new** 工作树时选择存储库拥有的稀疏源配置文件：

```bash
openclaw worktrees create /path/to/repo --name gateway-task --source-profile gateway
openclaw worktrees create /path/to/repo --name combined-task --source-profile gateway --source-profile tooling
```

跟踪 `.openclaw/worktree-profiles/<name>` 中的普通 UTF-8 圆锥目录列表。名称使用小写字母、数字和连字符（最多 64 个字符，以字母或数字开头）。每个非空行命名一个跟踪的存储库相对目录；不要使用注释、通配符、绝对路径或父遍历。选定的列表组成一个排序并集。 Git Cone 模式还保留根目录和祖先目录中的文件。 OpenClaw 包括定义目录，因此选择仍然可以检查。

定义是从不可变的签出提交中读取的，而不是从未提交的源文件中读取的。默认远程重试从其后备提交中再次加载定义。选择在忽略文件配置和设置之前完成。它不请求依赖项安装或构建，并且现有存储库设置脚本保留其独立策略。配置文件无法重新缩小重复使用或恢复的工作树；选择一个新名称。

现有的`--profile`选项仍然选择运行时状态； `--source-profile` 只选择存储库源：

```bash
openclaw --profile work worktrees create /path/to/repo --name task --source-profile gateway
```

在本机工作或整个存储库检查之前有意扩展：

```bash
git -C /path/to/worktree sparse-checkout disable
```

如果注册后稀疏物化失败，请保留部分签出和 Git 注册以进行恢复。使用相同名称重试不会缩小该部分状态；在选择新的工作树名称之前检查它。

选定的配置文件当前使用普通的 Git 签出。 Git 在设置稀疏规则时启用每个工作树的共享配置，因此该存储库的后续完整检出也使用 Git 回退，包括在本机完整扩展之后。现有的结账保留自己的来源和索引。

然后运行单独请求的 dependency/build 准备工作。 PR 整个存储库门仍然需要完整源代码。稀疏签出更改源具体化，而不是共享 Git 对象或历史记录；它不是浅克隆。

## <a id="layout-and-names"></a> 布局和名称

每个工作树位于：

```text
<worktreeRoot>/<repo-fingerprint>/<name>
```

The repository fingerprint is the first 16 hexadecimal characters of a SHA-256 hash over the resolved Git common directory and origin URL. A supplied name must match `[a-z0-9][a-z0-9-]{0,63}`. Without a name, OpenClaw generates a readable crustacean-themed name such as `brisk-lobster-3f9a1c`. A generated or title-derived name first gets the first six characters of the new worktree's random ID, which makes its `openclaw/<name>` branch very unlikely to match a branch left on GitHub by earlier work, without a network lookup. A supplied name is used exactly as given. If that candidate is still occupied locally by a registered worktree (including the caller's own removed checkout), local branch, or unmanaged path, it also gets a numeric suffix; only a supplied name reuses or restores the caller's existing record.

OpenClaw creates branch `openclaw/<name>` at the requested base ref. Without a base ref, repositories with an `origin` remote discover and fetch its default branch, reusing a successful preparation for up to 30 seconds across nearby creates. When `origin` still advertises the commit already tracked by the remote default ref, OpenClaw uses it without fetching. To use a freshly fetched commit immediately, fetch it and select its explicit base ref. If the fetch fails, it uses the last-fetched remote default and logs a warning with the Git failure reason. When `origin` is configured, OpenClaw never substitutes local `HEAD`; if no remote default is available, repair `origin` or choose an explicit base ref. When no `origin` remote is configured, OpenClaw instead uses the primary checkout's current `HEAD` commit, including a detached `HEAD`, without remote discovery, fetching, or local fast-forwarding. Remote options such as `remote.origin.prune` alone do not prevent this local-HEAD path. Concurrent creates share that local base decision, record `HEAD` as the base ref, and log `local HEAD (no origin remote)` with the chosen SHA and commit age. A local default branch is fast-forwarded when it is a strict ancestor of the selected remote commit and the clean primary checkout is on that branch. Dirty, diverged, sparse, locked, separately checked-out, and detached checkouts are preserved. An active Git rebase, am, or bisect in the primary checkout also defers local advancement. Linked-checkout operations defer advancement only when they reserve the default branch, including a rebase that names it in `--update-refs`; unrelated operations do not block it. Creation logs identify the worktree and session owner, chosen base SHA, commit age, and fetch outcome; commits older than seven days produce a warning. An explicitly requested base must resolve to a commit; OpenClaw never substitutes another base for it. Git first registers the branch without materializing files, preserving its normal upstream-tracking rules. OpenClaw then captures that branch's commit and uses it for the size estimate, source template, and checkout. Later changes to the source ref cannot switch the files being written or reuse a smaller commit's allowance.

When refreshing a changed default branch, OpenClaw negotiates from its previous
remote-tracking commit to avoid advertising unrelated session histories. A new
default branch without a tracked commit uses ordinary Git negotiation.

When a session starts from a GitHub URL and its explicit base is missing locally,
OpenClaw refreshes the managed clone from its recorded remote before resolving
the base again. This refresh accepts complete ref inventories up to 8 MiB, both
before and after fetching. Truncated inventories are rejected instead of being
used to prune tracking refs. If this limit is exceeded, choose a base already
available in the checkout or ask the Gateway administrator for help; a large
inventory alone does not mean branches are obsolete. Ordinary default-branch
creation and bounded branch suggestions keep their separate behavior.

Concurrent creations from the same source checkout share remote-default preparation and the local-default advancement decision, including creations waiting for allocation. Existing callers retain their prepared result until their group finishes. New callers reuse a successful preparation for up to 30 seconds; callers arriving after expiry start a new refresh even while an older group is still active. If the initiating caller is canceled, loses authority, or closes preparation, still-authorized callers share a replacement after the native attempt safely settles. This also covers callers that joined before waiting for source access. Recovery uses the remaining creation waiting budget without resetting it. Retry workspace creation if that budget is exhausted. Canceling a follower does not cancel another caller's fetch. Each replacement retains its initiating caller's current authority, and a caller that only reads the base cannot authorize local branch advancement. Other failed preparation is discarded when its group finishes. Preserving a busy local default does not fail a Git ref mutation. Branch registration uses the repository's shared Git mutation queue so upstream tracking cannot race another registration; file materialization remains concurrent. A fetch that loses a ref-lock race retries once within its original timeout. Creation reports unconfirmed Git cleanup without starting another fetch.

Git 工作树注册、普通签出删除以及创建或快照还原期间的源实现均具有五分钟的超时。获取丢失的对象以进行大小估计使用相同的五分钟预算。远程默认发现的预算为 30 秒，其获取的预算为 60 秒。其他托管工作树 Git 命令保留两分钟的超时时间，但自动 Git 维护除外，该命令的超时时间为 30 分钟。显式中断删除恢复加入删除，没有截止日期。单独的 `.openclaw/worktree-setup.sh` 步骤也保留其自己的两分钟超时。

Background Git maintenance and pack-index repair use only locally available objects. Removal snapshots inspect objects offline, then fetch missing contents from the clone's configured promisor remote in one batch under the removal operation's authority and five-minute fetch budget. A second offline census requires all HEAD contents to be present locally, avoiding a scan of every promisor pack to classify the missing objects. Snapshot capture also runs offline before recording the capture or removing the checkout. A missing promisor remote, failed fetch, remaining missing object, or lost removal authority preserves the checkout; restore remote access or repair the repository before retrying cleanup. Locally authored contents can be recovered when the selected remote serves their exact object IDs; remote configuration or a successful fetch alone never proves local object custody.

Local agent shells, including worker-local execution and Codex shells in app-server processes started by OpenClaw on the Gateway host, disable Git's automatic maintenance and legacy auto-GC. Execution adapters append these settings to the effective Git parameters, preserving unrelated author and transport settings. This also covers Git child processes such as promisor fetches and applies to the next run in existing worktrees after an update. The Gateway cleanup owner remains responsible for managed-repository maintenance; explicit maintenance commands remain available. Sandboxes, node transports, and externally started app-server peers keep their own policy.

Gateway-cloned projects also persist `maintenance.auto=false` and `gc.auto=0` in
the repository's shared local Git configuration. Linked worktrees inherit this
policy even when a command clears the agent environment. The clone owner applies
it at creation and reapplies it under the checkout lifecycle lease when reusing
or refreshing an existing managed project. This lazy adoption needs no Doctor
migration or immediate repack. Operator-registered repositories keep their own
configuration. Managed clones additionally set `pack.threads=1` and
`pack.windowMemory=64m`; the latter limits delta-search memory per thread, not
total process RSS. Gateway maintenance performs bounded pack consolidation independently of checkout
cleanup and agent commands, as described below.

Internal worktree and publication Git commands also disable automatic maintenance and GC for operator-registered repositories without changing their saved configuration; scheduled maintenance remains owned by `src/agents/worktrees/git-maintenance.ts`.

## <a id="capacity-and-disk-space"></a> 容量和磁盘空间

创建和恢复在分配文件之前强制执行 [ 计数和逐出策略 ](#capacity-and-eviction)。磁盘接纳独立测量每个受影响的卷。

Before allocating a checkout, OpenClaw checks its destination, Git metadata, source checkout, and state volumes. It keeps a fixed 4 GiB operational reserve on each volume, plus twice the estimated Git checkout and provisioned-file size. A validated reusable source template replaces the full Git checkout allowance with an estimate for clone metadata and Git index writes. Btrfs snapshots share directory metadata; APFS, XFS, and ReFS clones budget metadata per tracked entry, with the ReFS volume allocation size included. Cold templates and every native Git fallback require the full checkout allowance again immediately before allocation. Provisioned files retain their separate full-copy allowance. An executable setup script requires additional room equal to the larger of 4 GiB or the current source checkout footprint excluding Git metadata. Space is checked again before provisioning/setup and after setup. An unavailable capacity reading stops allocation with an actionable error.

For partial clones, OpenClaw inventories missing objects before estimating checkout size and fetches them from the clone's promisor remote in one batch. Default-base creations share that preparation by captured commit while the Git worker remains active, including across later creation groups, before advancing local main. Explicit refs without shared preparation recheck object availability. If the selected ref moves before worktree registration, the registered commit gets its own preparation. The batch requests only the missing objects without treating shared commits as proof that their contents are available locally. Hydration uses no-op negotiation rather than forced refetch, so a batch completed by another preparation can return without downloading it again. Partially satisfied batches may still transfer some already-present objects. Neither size inventory nor checkout can trigger per-object lazy fetches. A failed prefetch logs the missing-object count and stops preparation. Allocation fetches skip Git auto-maintenance; the Git maintenance owner repairs pack lookup and consolidates small packs before running threshold-gated commit-graph and loose-object packing tasks hourly per shared repository with live managed worktrees or retained snapshots. The Gateway checks independently every five minutes, so a cleanup sweep paused for storage pressure or paced checkout removal cannot block repository maintenance. Between hourly passes, a group of at least 512 eligible small promisor or ordinary packs triggers bounded consolidation. Small means at most 16 MiB of pack data and 128 KiB of index data, derived from the existing batch budgets. If the retirement budget leaves duplicate inputs, the next five-minute check continues that work even below the backlog threshold. This check does not require an idle Gateway or repeat commit-graph and loose-object work. `openclaw worktrees gc` also uses this owner. Archive-triggered cleanup still removes eligible checkouts and orphans immediately; it does not repeat repository housekeeping within that hour. Newly registered repositories are maintained on their first cleanup pass, and `--retry-deferred` bypasses the hourly limit. Removing an individual checkout never rebuilds the shared pack index or consolidates packs. These tasks preserve unique objects and worktree reflogs; cleanup does not run full Git GC or expire reflog history. If pack repair fails, OpenClaw logs the Git error once and suspends maintenance for that repository for the service lifetime. A later commit-graph or loose-object task failure suspends only those tasks; bounded pack consolidation continues on subsequent hourly maintenance passes. After repairing the repository, run `openclaw worktrees gc --retry-deferred` or restart the Gateway to retry. Other repositories and worktree cleanup continue. Partial clones are supported, but full clones are recommended for registry-owned projects to keep checkout and restore independent of missing remote objects. If objects are missing without a promisor remote, fetch or repair the clone before retrying. A Git timeout reports its budget and suggests checking remote reachability, repository locks, and partial-clone behavior.

Empty pack directories skip pack mutation admission; threshold-gated commit-graph and loose-object maintenance still runs. Packs arriving after that inventory are handled by the next maintenance pass.

Pack consolidation keeps promisor and ordinary packs separate. Each group selects up to 1,024 eligible packs, capped at 16 GiB of pack data and 128 MiB of index data per pass. The index budget admits multiple large fetch indexes; a budget smaller than two ordinary indexes would leave their packs permanently fragmented. Consolidation keeps packs in a factor-two size progression: each larger pack should be at least twice the size of the next smaller pack. It finds the smallest adjacent pair that breaks this progression and fits the batch limits, then walks upward until the next adjacent pair is geometrically stable or a batch limit is reached. This folds the cheap small-pack tail before larger history peers; it never reaches past a stable size gap just to absorb small arrivals. A continuous stream of small packs can defer larger history folds until the tail drains. The next pass uses the actual replacement size; summing overlapping inputs does not predict their unique content. A bounded roll-up can temporarily break the progression and need another pass. The index budget bounds object metadata even for highly compressed inputs. Git verifies each selected pack and index, then streams all their objects into a replacement without fetching missing partial-clone objects. The writer retains compact offset delta references instead of expanding them to full object IDs, which can inflate packs containing many small deltas. Before publication, Git indexes an owned staging file with its maximum input size set to the selected pack bytes. If recompression would exceed that size, OpenClaw logs the skipped fold, removes its staging files, and retains every input. Successful folds copy the bounded staging pack through Git’s normal publication path; this adds one temporary pack write, and the staging files are removed after the command settles. The single-threaded writer searches for deltas across separately fetched revisions with a 10-object window and an 8 MiB window-memory budget, so historical blob reads do not permanently retain every revision at full size. This budget bounds the delta-search window, not total process RSS; unrelated objects can cost more background CPU without shrinking. Inputs retire only after Git publishes the verified replacement. Kept packs, cruft packs, hardlinked packs, and packs outside the batch remain untouched. Only single-link pack bytes participate in geometric selection: unlinking a hardlinked pack would reclaim no data while its replacement consumes new storage. Logs report published replacement pack bytes and single-link pack bytes removed per pass; these exclude staging writes and sidecars and are not filesystem extent accounting. Deferred retirement can free bytes in a later pass. Once the progression is restored, small additions roll up below the dominant history pack. A Gateway restart re-arms the hourly pass; it can advance a remaining bounded roll-up, but an unchanged geometric inventory requires no pack rewrite. Maintenance removes optional multi-pack-index lookup metadata, including stale indexes, so Git uses individual pack indexes without a repository-wide rebuild. Verification and rewriting each have a 30-minute subprocess budget. Backlogs drain over successive passes; consolidation does not guarantee a fixed pack count for arbitrary repository growth or impose an operating-system RSS limit. Consolidation uses low-priority Git subprocesses, one thread per pack process, and idle I/O priority where `ionice` is available. On delegated Linux services, maintenance runs in the resource-limited `agent-exec` group. Foreground Git retains its Gateway placement. A separate project Git maintenance lease serializes background passes. Verification and rewriting do not hold the project checkout lease, so foreground preparation and fetch can proceed during pack writing. Only optional pack-index invalidation and retirement take the checkout lease without waiting; a busy checkout defers maintenance without consuming its hourly slot and logs the lease reason. Retirement joins the ref-mutation queue before acquiring the checkout lease and stops starting pack deletions after 250 ms, leaving valid duplicates for a later sweep. Losing maintenance ownership defers the pass instead of suspending the repository. Lease-wait logs include the holder's operation as well as its unique identity.

A fresh clone is not a replacement for a managed project's object store: remote
history does not include its unpublished commits, local branches, snapshots, or
worktree reflogs. Replacing the store requires preserving those objects and all
linked-worktree administrative metadata, plus a quiet window for the directory
swap. Prefer the existing online, promisor-aware compactor for fragmentation.
Do not substitute native `maintenance run --task=incremental-repack` on partial
clones: Git versions including 2.56 can combine promisor and ordinary packs
without retaining the promisor marker, then expire the original promisor pack.

On Linux, maintenance also removes up to 256 abandoned temporary pack files (`tmp_pack_*`, `tmp_idx_*`, other `tmp_*_` files, and repack’s `.tmp-<pid>-pack-*` files with `.pack`, `.idx`, `.rev`, `.bitmap`, or `.mtimes` extensions) per pass once they are older than 24 hours. An isolated native helper must obtain an exclusive Linux file lease, which detects open users across user IDs and blocks new opens through deletion. It rechecks each file's identity, size, and timestamps before unlinking it. A live user, unsupported filesystem lease, or changed file preserves that temporary file. Repack files also require a definitely exited PID; a live or unobservable PID preserves all its sidecars, including closed files awaiting publication. Cleanup logs removed file counts and apparent bytes; hardlinked bytes may remain pinned elsewhere. Other platforms retain temporary packs. Installing an update requires no migration or immediate repack; the next ordinary maintenance pass applies these bounds.

An interrupted fetch can leave a temporary pack even after graceful termination.
Exec cleanup stops the process tree but does not delete unidentified packs from
an object store that other fetches may still be using. The maintenance policy
above also covers registered empty-workspace sources; cleanup is deferred,
not part of the fetch timeout.

瞬时提取失败，包括不完整的对象传输，在原始提取超时内一秒后重试一次。取消和过期的工作区权限停止恢复；第二次失败会导致 Git 错误。请参见[重试策略](/concepts/retry#managed-git-operations)。

If a fetch finds a ref tip in the commit graph but not in the object store,
OpenClaw attempts one bounded repair before retrying. It prunes only origin
tracking branches confirmed deleted upstream (unless the fetch explicitly uses
`--no-prune`), preserving tracking refs required by local symbolic refs or
worktree HEADs, then fetches missing ref and
worktree-HEAD objects by ID with commit-graph lookup and automatic maintenance
disabled. Repair negotiates from a physically present commit when available,
including in isolated transport metadata, to reuse local history. If requested
objects remain missing, it retries once without negotiation: a resident descendant
can otherwise hide a missing ancestor. Local branches, tags, and worktree HEADs
are never deleted. Repair is
limited to 50,000 refs, 4,096 missing tips, and five minutes; healthy fetches do
not scan repository health. Managed project refresh retains its isolated,
URL-pinned transport during recovery.

修复可能会清除支持的本地上的空源跟踪引用锁Linux当文件系统未更改的 inode 时间戳证明它们比当前启动早至少一小时时。仅凭年龄无法确定本机 Git 锁没有实时所有者，因此相同启动、非空、符号链接和其他不确定的锁保持不变。如果丢失对象或锁仍然阻止获取，恢复会记录其结果和可操作的警告。无需配置或状态迁移。

Git 工作线程在保持活动状态时重用一组有界的成功提交大小估计。当工作线程保持活动状态时，默认基础对象水合作用由不可变提交共享；没有共享准备的显式引用重新检查对象可用性。每次分配时都会检查可用磁盘空间。 Git 替换参考禁止重用受影响的大小估计，并且工作进程关闭会丢弃它们。

Missing-object hydration uses isolated Git metadata and does not wait behind shared
repository ref writes, including recovery-ref publication during removal. Actual
shared ref changes still use the repository's ordered writer queue.

Creation, restore, orphan cleanup, and snapshot expiry share an allocation owner across repositories and processes using the same state directory. Registered worktree removal holds custody of its own checkout, so an unrelated creation can proceed while background removal runs. Every allocation reserves its estimated pending writes on each volume. If another operation’s reservations leave insufficient space, creation waits for that operation to settle before retrying. A peer with no pending bytes and no stronger safety reserve does not block admission; insufficient disk space then fails immediately instead of waiting for that peer. Reserved bytes remain accounted for until native work settles, including after cancellation or lease loss. Managed sources stay protected while a creation copies them. Slot admission and orphan cleanup share allocation custody. Template preparation serializes per template while independent checkouts materialize concurrently. A dedicated heartbeat thread renews operation leases, and contention waits are bounded to 30 minutes, allowing a dependency install's 15-minute budget plus checkout and cleanup. Caller cancellation and overall request limits can stop the wait earlier. The separate Git and setup timeouts described above still apply. Costs on the same volume are added together. These checks are conservative estimates, not a disk quota: other OpenClaw state directories, shell commands, deployment tools, and arbitrary setup/build output can still consume space. Reusing an existing valid checkout does not allocate another checkout. Worktrees created directly through Git are outside the managed cleanup lifecycle.

Git inventories and directory-size calculations run on bounded background workers. Branch and checkout-context reads use a dedicated worker, separate from diff and snapshot processing. Session diffs, baseline capture, pull-request statistics, removal snapshots, checkout deletion, and Git maintenance share a limit of two Git subprocesses and run at a lower CPU priority on POSIX systems.

网关保留 Git 子进程、取消、操作租赁和注册表写入的所有权。取消操作会等待其子进程和临时索引清理完成，然后再释放该所有权。仍在等待另一个 writer 的 ref 突变可以取消，而无需等待该 writer；已经运行的突变在取消返回之前完成清理工作。准备工作可以取消。一旦破坏性签出删除开始，它要么完成并记录删除的签出，要么耗尽其五分钟预算，加入其子进程，并保留已完成的快照以供恢复。即使维护停止或其配置发生变化，运营租赁和拆除索赔仍保留最终确定权。引用清理失败会保留已删除的记录和快照以供恢复。

快照重用其操作的路径清单，并在构建其临时索引时固定源 HEAD。等待其他引用突变后，发布以原子方式验证 HEAD。如果 HEAD 在准备过程中发生更改，清理会保留结帐并要求您重试。由于忽略规则和源索引可以独立更改，因此在捕获时会再次检查预配置文件成员资格。并发操作保留独立的签出保管和共享磁盘准入，而不会削弱快照保护。

Snapshot removal uses a smaller reserve of 128 MiB plus estimated snapshot writes, so safe cleanup remains possible below the operational reserve. If a required snapshot cannot fit, ordinary removal and cap eviction preserve the checkout and report the capacity failure.

## <a id="provision-ignored-files"></a> 提供被忽略的文件

在源仓库根目录添加 `.worktreeinclude`，以将选定的被忽略、未跟踪文件复制到新的 worktree 中。该文件使用 gitignore 模式语法，每行一个模式，并支持 `#` 注释：

```gitignore
.env.local
fixtures/generated/**
```

The manifest is read from the actual source checkout and does not need to be committed. Without it, provisioning copies no ignored files; there are no default include patterns. Broad patterns can select build outputs and caches, so include only files the new checkout needs.

Only files reported by git as both ignored and untracked are eligible. Tracked files are already present through git and are never copied by this step. OpenClaw does not overwrite or change destination files that already exist, does not follow symlinked directories, and preserves copied file modes and access/modification times at the filesystem’s supported precision. This keeps the timestamp ordering of prepared build inputs and outputs instead of making every copied file look newly written. It records only paths it actually creates, so later manifest edits cannot make those files disappear from cleanup protection.

Ordinary removal snapshots omit provisioned files inside `node_modules` directories,
including nested package dependencies. Reinstall those dependencies after restoring
the worktree. Other provisioned files, including edited local configuration, remain
recoverable. Tracked files and non-ignored untracked files keep their normal snapshot
protection, including files inside `node_modules`. Existing snapshots still restore
their recorded dependencies; explicit exact-state retirement retains its complete
provisioned-file capture.

## <a id="run-repository-setup"></a> 运行仓库设置

即使启用了 `submodule.recurse`，Git 源实现也会使子模块保持未填充状态，从而与本机工作树创建相匹配。存储库设置脚本可以初始化它需要的子模块。

如果 `.openclaw/worktree-setup.sh` 在源仓库中存在并且可执行，OpenClaw 会以新的工作树作为当前目录来运行它。该脚本接收：

```text
OPENCLAW_SOURCE_TREE_PATH=<source checkout>
OPENCLAW_WORKTREE_PATH=<managed worktree>
```

非零退出码会中止创建，并移除新的工作树和分支。这是一个仓库本地约定；没有用于此的 OpenClaw 配置键。

设置失败报告退出代码或终止信号，或 120 秒后的实际超时，并带有最近输出的有限摘录，而不是完整的设置日志。如果安装超时，请检查 `.openclaw/worktree-setup.sh` 及其依赖项是否下载缓慢、服务不可用或等待交互式输入的命令。

## <a id="session-worktrees"></a> 会话工作树

本机 `sessions_spawn` 子级可以使用托管工作树，同时保持隐藏状态：

```json
{
  "runtime": "subagent",
  "visible": false,
  "context": "isolated",
  "projectId": "example-project",
  "worktree": true,
  "worktreeName": "review-api",
  "worktreeBaseRef": "origin/main",
  "completionTarget": "parent",
  "cleanup": "keep",
  "task": "Review the API change and report findings to the parent."
}
```

隐藏的子级使用与可见会话相同的会话工作树准备和持久绑定。验收不等待结帐和设置；第一个代理轮流等待，直到托管工作区准备就绪。子代理仍然是本机子代理，保留其完成路由、沙箱策略、运行超时和清理选择。 `cleanup: "delete"` 在删除之前使用会话删除来快照结账； `"keep"` 在正常空闲和归档生命周期下保留它。会话列表和工作树页面可以检查记录的工作树，而无需将子项设置为侧边栏会话。

对于隐藏子项，`projectId` 需要 `worktree: true`。工作树名称和基本引用也需要 `worktree: true`。 `projectId` 和 `cwd` 是互斥的。 `group`、`projectGitUrl` 和云放置配置文件保持仅可见状态； ACP 不接受托管工作树参数。参见[子代理工具参数](/tools/subagents/tool-reference#tool-parameters)。

对于没有源存储库的全新隔离会话，请使用 `worktree: true` 和 `worktreeSource: "empty"` 调用 `sessions.create`。这不会复制代理工作区或任何选定的文件夹。它不能与 `cwd`、项目或存储库选择、外部目录、`execNode` 或 `worktreeBaseRef` 结合使用。 Control UI 将此模式用于配对设备和云目标上的 **New 工作区**。

每个新会话在 `<openclaw-state-dir>/worktree-sources/empty` 下都有自己的 OpenClaw- 拥有的后备存储库，因此 Git 远程和历史记录在会话之间保持隔离。现有的托管工作树注册表拥有分配、快照、恢复和清理功能；无需数据库迁移。当实时工作树或保留的快照引用它时，后备源仍然可用，并在收集其最终过期快照后被删除。内部仍然需要 Git。现有安装仅针对新的显式空工作空间请求才采用此模式；现有会话及其快照保留其原始来源。

如果工作树准备在第一个模型回复之前失败，会话会记录失败原因。 Control UI 在聊天中显示失败的会话，并且记录中保留了失败通知。命令失败可识别命令及其退出或超时原因，因此 Git 设置超时与模型提供程序超时是有区别的。

使用工作树会话从 Git 支持的文件夹启动隔离聊天：在 Control UI 的新会话页面上，使用 **Place** 选择器选择网关源文件夹，然后选择 **Worktree**（带有可选的基本分支和工作树名称）。选择已选择网关文件夹的配对设备或云配置文件会使用此托管工作树路径；远程放置从不浏览或绑定任意节点工作目录。当省略名称时，OpenClaw 从显式会话标签或第一条消息生成的简洁标题中派生出该名称，然后回退到以甲壳类动物为主题的名称。当活动代理工作区由 Git 支持时，iOS 会在聊天操作中公开相同的选择，而 Android 会在新聊天旁边公开它。

从网关文件夹启动的远程会话保留持久的托管工作树镜像，用于工作区协调、恢复和发布。相同的磁盘空间检查也适用于该镜像。要在没有网关签出的情况下开始，请选择 GitHub 存储库和远程目标：[ 存储库云会话](/gateway/cloud-workers#dispatching-a-session) 在节点上获取并保留网关上接受的检查点。它们的检查点具有与托管工作树快照不同的生命周期。

仅在通过至少一次提交确认可用的 Git 签出后，或者当选定的远程 Git 存储库正在等待克隆时，Control UI 才会提供 **Worktree**。没有提交的普通文件夹和新初始化的存储库可以直接在网关上运行。如果文件夹可访问，则失败的 Git 检查也可以直接执行；仅 `.git` 条目或保存的项目无法启用隔离。如果您已选择 **Worktree** 并且稍后的检查失败，则该选择保持可见并且启动被阻止。清除**Worktree**直接运行，或者重新选择文件夹再次检查。

The base-ref field suggests up to 100 local and 100 remote refs, plus the default and current branches. When suggestions share a short branch name, the picker shows just one: it prefers the local branch, then `origin`. The current branch comes from the selected checkout, including linked worktrees; a detached checkout has no current branch. Branch discovery reads that checkout directly without inventorying sibling worktrees. Repeated lookups reuse the completed branch list, including bounded suggestions from large repositories, for up to 30 seconds without checking ref or HEAD metadata or starting another Git process. Repository changes can leave suggestions and repository status stale until that refresh; they never bypass validation of the selected ref during creation. You can enter any branch or commit even when it is not suggested. If branch suggestions cannot be loaded, the Control UI explains that you can enter a ref manually; a verified Git checkout remains available for worktrees. The selected ref must still resolve to a commit before session creation.

组 **新会话默认值** 以与自定义文件夹相同的方式检查代理工作区。如果验证失败，请在保存组默认值之前重试。记住的云目标无法阻止普通文件夹中的新本地草稿；短暂的 Git 检查失败会使保存的目标完好无损地供下次访问。

地点选取器的 **Projects** 部分可以从注册项目 ID 启动相同的工作树流程。网关解析记录的结帐路径，因此该路径在 [`operator.write`](/gateway/operator-scopes) 处仍然可用；选择任意主机文件夹仍然需要 `operator.admin`。

Agents can also call `suggest_task` when they discover confirmed follow-up work outside the current task. The Gateway-backed TUI offers **Start in a new session**. This starts the task directly in the suggested folder without creating a worktree or requiring Git. The new session is instructed to explain the need and ask the user before creating or switching to a worktree later. Dismissing a suggestion starts nothing. Suggestions and their IDs are ephemeral and do not survive a Gateway restart.

The TUI calls `taskSuggestions.accept` with `mode: "local"`. RPC clients can also request `worktree`, `session`, or `cloud` mode. Omitting the mode defaults to `worktree`.

OpenClaw exposes `suggest_task` and `dismiss_task` only to operator sessions whose client supports task suggestions. Channel sessions and local/embedded TUI sessions do not receive them, because those surfaces have no portable typed task-action contract.

生成的托管工作树由会话拥有，并且在该会话中运行的每个代理都使用其签出。当工作区是存储库子目录时，工作树锚定在存储库根目录，并且会话从其中的匹配子目录运行。会话工作树创建使用该方法的 `operator.write` 范围。存储库 checkout/ref 挂钩和文件系统监视器始终处于禁用状态。 `.openclaw/worktree-setup.sh` 步骤仅针对 `operator.admin` 调用者运行；重试评估当前调用者的范围，而不是保留原始调用者的权限。 `.worktreeinclude` 配置仍然适用于每个呼叫者。删除会话尝试快照并删除其托管工作树，包括脏工作树和具有未推送提交的分支。每小时清理还会在 7 个空闲天后对会话工作树进行快照，将最近的会话活动视为工作树活动。已删除的工作树仍然可以从其快照中恢复，如下所述。

回复命令 `/new` 和 `/reset` 以及自动空闲重置，启动新的对话上下文，同时保留会话的托管工作树、项目和工作目录。 Control UI 中的普通 **New Chat** 故意通过正常的清理流程离开先前的工作树。

If an earlier local publication adopted a conversation into a managed worktree,
create a linked ordinary conversation to continue in its original workspace.
Call `sessions.create` with the old conversation's key as `parentSessionKey`, the
absolute original workspace as `cwd`, `worktree: false`, and
`emitCommandHooks: false`; leave `key` unset. Continue using the returned key.
The new conversation starts fresh at that folder under the normal workspace-path
permissions. The old conversation keeps its history, file links, managed checkout,
and publication receipts. Recover any pending publication there using its original
request identity. This also keeps each conversation's historical file references
associated with the source that produced them.

Archiving a session returns after its archive state and publication are committed, preserving the conversation and worktree binding. After sending the response, a newly archived session with a bound checkout wakes background maintenance to snapshot and remove it. Repeating an archive or archiving a session without a checkout does not start another worktree pass. The response does not wait for Git or the worktree allocation lease. A failed metadata write leaves the checkout untouched. If cleanup cannot finish safely, the session stays archived and its files remain available for a later cleanup pass. Hourly garbage collection also picks up automatically archived sessions. Cleanup holds the session lifecycle mutation only while admitting its registry claim and publishing the removed checkout. Git runs outside that mutation. Unarchiving before cleanup starts keeps the existing checkout; during cleanup, unarchive reports that removal is in progress and asks you to retry after it settles. An incomplete deletion requires recovery of its preserved snapshot before unarchive.

慢归档请求记录请求拥有的阶段持续时间，包括快照读取、投影、运行时选择、归档放置检查、提交、cron 效果和响应准备。这些时间安排将前台元数据工作与后台 Git 清理分开；嵌套阶段可以重叠。

存档准备会读取选定的会话，而不保留其数据库的写入器，因此不相关的排队写入不会延迟停止该会话。承诺的策略更改会使准备好的源失效。存档突变仍然会加入写入队列并在提交之前重新检查当前会话和权限。

Explicit unarchiving restores the original branch HEAD plus saved dirty and untracked files before admitting work. A restore failure leaves the session archived. An incoming message can reopen an archived session only while its workspace is available; a removed workspace requires explicit restoration first. If the original repository or its snapshot is missing, or the 30-day snapshot retention has expired, recover the original repository/snapshot or start a new task; OpenClaw does not substitute an empty checkout for saved work during unarchiving.

If a conversation's worktree was removed by cleanup or deletion, the Control UI
shows a restore prompt in place of the message composer. Your chat history stays
visible, and your draft returns with the composer. Choose **Restore workspace**
to recover its snapshot, including saved uncommitted work. If the registry record
has no snapshot, **Restore fresh checkout** recreates its recorded branch, or its
recorded base if that branch is gone. Invalid saved snapshots report an error;
they never silently fall back to a fresh checkout.

The button uses the `worktrees.restore` operation. Administrators and the person
who started the conversation see it; everyone else is asked to have an
administrator restore the workspace or to start a new conversation.
**Settings > Worktrees** offers the same restore to administrators. Progress stays visible during restore;
failure includes a typed reason and recovery guidance. Restore has a five-minute
budget, including lease waits, and joins started Git cleanup before returning.
Concurrent restores serialize through the worktree lifecycle. An expired registry
record or unavailable source repository requires recovery or a new conversation.

Channels, API callers, task sessions, subagents, and Review (`sessions.diff`)
receive the same Restore guidance until explicit restoration completes. Sending
a prompt never restores a removed workspace or starts the agent there.

`sessions.create` 可能包含一个绝对值 `cwd`，以便直接在另一个网关文件夹中运行或与 `worktree: true` 一起选择源签出。与 `operator.write` 的连接可以使用任何配置的代理工作区中包含的网关 `cwd`；真实路径包含可防止符号链接逃离该边界。这些工作区之外的网关路径需要 `operator.admin`。普通工作树聊天创建仍然是 `operator.write` 并保持锚定到配置的工作区。对于网关源，新会话将完成的工作树会话分派到配对设备或云配置文件，而不是将配对节点工作目录传递给创建。单独的 `repository: { url, ref? }` 创建输入启动远程拥有的存储库会话，而无需网关路径或 `worktree: true`。

`sessions.create` also accepts `worktreeBaseRef` and `worktreeName` alongside `worktree: true` to pick the base ref and the worktree name (the branch becomes `openclaw/<name>`); both stay at `operator.write`. If `worktreeName` is omitted, the session label or generated first-message title supplies the readable branch name, followed by a six-character worktree ID suffix, with a two-word, crustacean-themed fallback if naming fails or exceeds the 30-second wait. Raw first-message text is never a branch-name fallback. A title that arrives later updates the session without renaming its existing branch. For a new session with an initial message or task, creation returns the admitted session and run before worktree preparation finishes. The chat shows the submitted message and repository-update, checkout, and setup progress, including after reopening the session; failures remain visible and retryable in the same session. The agent starts only after the finalized worktree is bound. Creation without an initial turn still waits for preparation and returns the worktree in the create result. The bound checkout is persisted on the session row as `worktree: { id, branch, repoRoot }`, so session lists can show its checkout and branch. Ordinary session deletion waits for cleanup; if it cannot finish, `worktreePreserved` identifies the active worktree record that needs attention and reports one bounded reason: owner mismatch, active use or competing cleanup, a foreign Git lock, snapshot failure, or another cleanup failure. These reasons describe cleanup and ownership, not whether the checkout is dirty or has unpushed commits.

For `sessions.delete` with `archivedOnly: true`, the response confirms durable session deletion and transcript export before worktree cleanup finishes. The Gateway retains the cleanup operation and blocks same-key successors until it settles. Inspect `worktrees.list` for the retained worktree and its `runEndCleanup` outcome; a snapshot failure preserves the checkout and records the failure there. A crash leaves the registry binding available to lossless garbage collection, which also runs hourly or through `worktrees.gc`. Removal still requires a completed snapshot; the early response does not authorize discarding unsaved work. Incognito deletion keeps its existing synchronous cleanup behavior.

显式会话库必须解析为提交。在保存会话之前检查本地参考；克隆后检查远程项目引用。丢失的远程引用将从记录的项目 URL 中刷新，并仅在网关管理的克隆中重试，而不会在操作员注册的签出中重试。一旦被接受，提交将在设置失败时保持固定状态并重试，而原始引用仍保留发布元数据。无效的显式引用永远不会默默地切换到存储库默认值。托管克隆刷新使用隔离的 Git 存储库进行网络传输，因此签出本地 URL 重写，并且挂钩在获取期间无法重定向或执行。固定提交存在检查禁用延迟获取；缺失的提交使用显式增量获取，而不是通过承诺者远程再次下载其祖先。刷新保留现有克隆的部分克隆过滤器；结账准备在需要时获取所选提交的缺失内容。

对于具有 `worktree: true` 的同一代理 `sessions_spawn`，省略 `cwd` 将使用父级的实时托管存储库或其直接选择的注册项目。孩子有自己的托管工作树。明确的源选择优先；其他生成点使用目标代理工作区。父工作目录本身并不授权在该工作空间之外进行继承。

父会话及其托管工作树或注册项目绑定必须保持当前状态，直到子会话被接受。接受的子会话在父存档、替换或工作树更改中保留其保存的存储库选择。重试仍必须获得当前子会话的授权，并使用当前调用者的设置权限。

## <a id="troubleshoot-creation"></a> 创建疑难解答

如果创建报告 `git checkout has no commits`，请在源存储库中创建初始提交，然后重试。单独运行 `git init` 不会为新工作树提供提交。

如果 **New session** 报告 `git worktree add failed`，请阅读终止原因和最终的 Git 错误行。 `Preparing worktree`和`Updating files`是进步，而不是失败的原因。错误消息折叠回车进度重绘并绑定诊断尾部，使其无法淹没横幅。

`timed out after 300 seconds` 表示工作树签出已达到五分钟限制。其他 Git 命令在两分钟限制时报告 `timed out after 120 seconds`。检查网关主机上的存储库访问和可用磁盘空间。单独的信号或非零退出状态不会建立超时；使用任何随附的 `fatal:` 或 `error:` 详细信息进行调查。输出限制错误意味着命令超出了其输出捕获限制。

如果分配所有权在创建过程中丢失，则尽最大努力进行清理。没有清理权限，OpenClaw 保留结帐和分支；可能需要手动清理或其他工作树名称。在清理失败后尝试再次创建之前，请检查 `git -C <repo-root> worktree list` 和 `git -C <repo-root> branch --list 'openclaw/*'` 的部分状态。失败的创建并不能保证其签出和分支已被删除。在未检查结帐或分支是否包含您需要的工作的情况下，请勿删除它。

如果结帐的 `.git` 链接指向丢失的管理文件，则 OpenClaw 会保留其文件并拒绝重新使用它。在使用该存储库中的 `git worktree repair` 之前恢复原始存储库元数据。具有相同远程 URL 的不同克隆不会恢复丢失的索引或未推送的历史记录；在未验证原始元数据的情况下，请勿替换链接或重建索引。

## <a id="snapshots%2C-cleanup%2C-and-restore"></a><a id="snapshots-cleanup-and-restore"></a> 快照、清理和恢复

Registry lookups, pending-slot inspection, and template listings use read-only
workers so they do not wait in the shared SQLite writer queue. Creation, activity,
and removal still await their durable writes; an unchanged registry update does
not rewrite the row. Inspecting an empty registry does not create its database.

Ordinary removal retains a recovery point before deleting the checkout. Dirty worktrees use a synthetic commit containing tracked and non-ignored untracked files at `refs/openclaw/snapshots/<id>`. Clean worktrees pin their original HEAD directly at `refs/openclaw/snapshots/clean-v1/<id>`. Both use the same 30-day recovery retention. Host-provisioned ignored files do not enter the Git snapshot or repository object database. OpenClaw stores the ignored files it actually provisioned, except files inside `node_modules` directories, in chunked shared-state database rows; the recorded path set remains authoritative even if `.worktreeinclude` later changes or disappears. Restore reads those bytes from the immutable snapshot and reapplies their complete modes. Idle cleanup preserves a live worktree when a recorded path can no longer be snapshotted safely. If snapshot creation fails, ordinary removal stops unless `--force` explicitly permits snapshot loss. Cap eviction is best effort and can purge the checkout without a snapshot.

For an ordinary clean checkout, one read-only Git status scan uses the existing index stat cache. The owner also checks untracked and ignored paths for recoverable staged inputs and nested repositories. Hidden index flags require the full capture path so they cannot conceal edits. Clean recovery skips the private snapshot index, full tree inventory, second object-availability scan, and synthetic commit. HEAD object availability is still checked before deletion, including in partial clones; missing objects preserve the checkout with a repository-repair error. Provisioned ignored files retain their separate byte capture even when tracked files are clean. Dirty capture starts a private index at HEAD and hashes only selected changed/new paths; it does not add every tracked file again. Exact-state snapshots continue capturing their complete recorded state.

The removal diagnostic's `snapshotMs` measures this Git recovery capture, not a
Btrfs subvolume snapshot. A retry before checkout deletion replaces the same
worktree snapshot ref. Once deletion starts, its pending removal ref preserves
the completed recovery point for explicit recovery. The bounded `recovery` field reports `head`, `capture`, or `none` after completed removals; `tracked` counts all indexed files, not modified files. Slow failed removals include a
bounded error class and message with paths removed; the worktree ID identifies
the affected checkout. A pending workspace integration is rejected before Git
snapshot capture; finish the original `github_publish prepare_pr` or
`refresh_base` action before retrying removal.

沙箱创建的忽略文件（包括符号链接）和协调已接受的空目录仍由现有投影所有者保管。在删除之前，OpenClaw 在其待处理结果收据和私有恢复引用中保留其丢失的快照增量。在另一轮之前恢复重播该收据可以同步工作区。这不会强制将忽略的路径发布或导入不相关的忽略的主机文件。收据遵循相同的快照保留期，并且未接受的私人编辑会延迟清理。旧版配置文件分类帐仍然仅包含常规文件。旧版本可以恢复该账本和 Git 快照，但不应用投影收据；返回支持版本以恢复接受的访客数据。

普通删除是归档：成功快照后，它使用 Git 的强制签出删除功能，以便稍后可以恢复脏文件。 CLI 的 `--force` 选项允许快照丢失；省略它会 **not** 选择非强制 Git 删除。当删除必须是非强制时，请使用 `openclaw worktrees remove <id> --if-lossless`。这使用与运行端清理相同的所有者，保留脏的或未发布的工作，并且从不重试 Git 强制拒绝。它不能与 `--force` 组合使用。

普通删除需要 HEAD 保留在记录的托管分支上。切换分支或分离 HEAD 会在普通删除和空闲清理期间保留签出和记录分支，但不会免除签出上限驱逐。分支删除针对已完成的快照使用本机 `git branch -d`，因此超出该快照的高级提示保持不变。如果没有快照，分支将保持保留。删除仅删除其自己的 Git 工作树注册，并且从不运行存储库范围的 `git worktree prune`。

Idle cleanup preserves an outer worktree containing a user nested Git repository or linked worktree, even when it shares the same Git common directory. Untracked or ignored clones under the checkout’s `.openclaw/tmp/` are disposable scratch: they are excluded from nested-repository inspection and snapshots, and leave with an eligible checkout. Existing stopped nested-repository records are re-evaluated once per maintenance-owner lifetime and after their checkout fingerprint changes; real user repositories remain protected. Re-armed removals use the ordinary pacing and leases. Cap eviction can purge unmanaged nested repositories. Nested OpenClaw-managed checkouts retire individually through their own claims and snapshots; a live nested checkout also protects its enclosing checkout. Capacity admission holds live custody of managed source and destination containers needed by creation or restoration.

OpenClaw 应用以下清理规则：

- Before processing the worktree-removal backlog, each maintenance pass spends its separate bounded scratch budget deleting disposable entries in each managed worktree, project checkout, configured agent workspace, and registered local sandbox workspace's `.openclaw/tmp/` after **24 hours**, measured from the newest file's modification time (or the entry's modification time when it contains no files). The same pass expires `node-coverage-*` directories in the runtime temp root. There is no configuration option. Live or queued runs protect their checkout. A changing session binding retains its known paths and session-owned worktrees; it does not defer unrelated roots. An execution without a resolvable checkout owner protects roots created since its admission (and roots whose creation time is unavailable), alongside its known agent directories. Unrelated runs do not protect shared runtime coverage. Idle sessions and recorded artifact references do **not** protect scratch. Save durable outputs outside these roots. Missing scratch artifacts display `file expired (scratch cleaned after 24 h)` when listed or opened.
- Scratch cleanup never follows symlinks: a symlinked scratch root is refused, while expired links inside scratch are unlinked without touching their targets. Nested clone object files with multiple hardlinks use their containing Git object directory's modification time for expiry; Git refreshing a shared pack elsewhere does not renew the scratch clone's lifetime. New links still update the directory's age. Removing scratch entries also invalidates the parent worktree's nested-repository deferral so idle cleanup can retry. Each pass enumerates at most 4,096 top-level names and inspects at most 256 candidates, with separate limits of 2 million filesystem entries for age scanning and removal, to depth 64. Recursive scratch scans and deletion run in a filesystem worker. The Gateway decides expiry and custody, then atomically renames each expired directory within scratch before handing its device/inode identity to the worker for rechecking. New runs can use the original path while the worker deletes the claimed tree. Interrupted claims remain discoverable by ordinary scratch cleanup after restart; no separate journal is needed. Pressure is checked at each pause. Deletion streams through the tree and pauses 100 milliseconds after every 128 removals. An incomplete scan retains the entry and reports a deferral. The next pass resumes the directory iterator; an entry exceeding the full scan or depth limit is deferred so later entries remain reachable. The cleanup receipt and health log include scratch entries and bytes removed, live-run skips, and deferred inspections; `openclaw worktrees gc --job <id>` shows the latest receipt.
- 在运行结束时，仅当 `git status --porcelain` 为空并且 `git log HEAD --not --remotes --oneline` 发现没有未推送的提交时，它才会在没有 Git 强制的情况下删除工作树。它还检查捕获的内容是否有被索引标志隐藏的编辑。否则，它会保留结帐并记录原因。
- Background cleanup snapshots and removes unlocked idle Workboard- and session-owned worktrees, even when dirty. Workboard age-based expiry waits 7 days plus a stable delay of up to one hour. Present, unarchived session owners retain the same 7-day window plus stable delay, including completed, failed, killed, and timed-out runs. Session idle age starts at the later of the worktree registry activity stamp and the owning session’s last interaction or activity timestamp. If no usable session timestamp is available, cleanup uses the registry stamp. Live or queued work continues to protect the checkout. Archived or absent owners are eligible without waiting 7 days. Interrupted and cancelled input history is not queued work. Failed owner lookups defer idle cleanup. Run `openclaw worktrees gc` to request cleanup and see its progress.
- Run workspace preparation and run-lease acquisition/release record worktree activity. Writes are coalesced over five minutes using the persisted timestamp, so Workboard idle expiry and capacity ordering reflect recent use rather than only creation time.
- 同一后台所有者强制执行`worktreeMaxCount`，默认`4096`，使用[容量驱逐策略](#capacity-and-eviction)。强制执行上限时，手动工作树和未保存的数据符合条件。
- 快照记录在 30 天内仍可恢复。之后清理会删除快照引用和注册表行。
- Live 所有者租约可保护活跃运行免遭驱逐。普通的空闲清理还会保留外部或无法识别的 Git 工作树锁。

Maintenance works in small batches with a time budget, yields between batches, and resumes from its previous position until the sweep finishes; the batch size is not an hourly removal limit. Filesystem scans, lossless checks, and nested-repository inspection run in the Git worker. The Gateway request starts or observes the same background job instead of waiting for the entire fleet to be inspected; `openclaw worktrees gc` reports that owner's progress. Health summaries include each eviction reason and any live-owner refusal. Scratch entry deferrals are counted in the cleanup receipt and completion summary, with up to 16 sampled reasons. Host IO pressure is recorded as the optional `scratchDeferred: "io-pressure"` reason and formatted as a scratch deferral. These summaries use info level unless the worktree cleanup outcome is partial; exceptions that prevent the scratch phase from running still report a failure.

The first cleanup pass starts with post-ready maintenance, after deferred startup
settles and its grace period expires; later passes remain hourly. Restarting drops
the in-memory directory cursor, but completed scratch deletions remain completed.
Scratch visits the oldest-created managed worktrees first so a restarted pass does
not spend its candidate budget repeatedly inspecting the newest, fresh scratch.
The new owner evaluates only entries still present, with fresh custody and expiry
checks and the same bounded budgets; no cleanup checkpoint file is needed.
The 256-candidate limit counts files and directories inspected, not clones removed;
large clones can instead exhaust the filesystem-entry budget.

Scratch expiry applies only to the declared scratch roots. Clones placed directly
under `.openclaw/<name>` or under a workspace path such as
`loops/contributor-prs/worktrees/pr-*-native` are outside this policy. Their
creating task or maintainer workflow owns closeout: use that workflow's cleanup
for its registered worktrees, and retain unregistered clones until their owner
has verified that no live work or required changes remain. The broader
`.openclaw` directory can contain durable files; a clone's location or name does
not establish disposal authority. Put future disposable landing clones under
`.openclaw/tmp/` to opt into automatic expiry.

Gateway idle cleanup starts at most one removal attempt per minute, including
across archive-triggered sweeps. On Linux, btrfs commits totaling at least one second
between samples (or a single current or fresh last commit taking that long), a one-second delay in the
Gateway’s own asynchronous kernel-counter reads (including event-loop and IO-pool
wait), or IO PSI `some avg60` of at least 50% pause admission for five minutes
before checking again. These derive distress from filesystem latency, local
responsiveness, and sustained host stalls; background PSI-full and short spikes
alone do not stop reclaim. Scratch checks the same brake before its pass and
after each paced deletion batch, deferring its remaining slice under pressure so
capacity eviction can still proceed. Missing kernel
counters retain the minute pacing. Waiting releases no snapshots and holds no
checkout or session mutation custody; the existing live checks still run after
the wait. Capacity eviction and explicit single-worktree removal retain their
existing policies.

清理进度和 JSON 输出报告 `eligibleCount`（通过初始策略和结账检查的删除候选项）、`deferredCount` 和 `failedCount`。这些是当前扫描的运行总计，而不是对下一次扫描的预测：最终权限检查仍然可以推迟符合条件的删除。即使 64 条目的问题详细信息列表已满，延迟和失败的总数也会计算所有清理阶段的处置情况。受保护的结帐会导致延迟总计。 `orphansRetired` 和 `retiredCheckoutPaths` 中分别报告了在保留其文件的同时停用孤立记录的情况；它不算是成功的签出删除。

空闲收集在请求 Git 库存之前检查注册表资格、记住的处置、所有者活动和运行租约。它按顺序对候选者进行分类，并为每个存储库共享一个初步锁定和分支库存。已知的配置账本使用文件系统检查而无需设置 Git。普通删除会重新读取当前锁和 HEAD 并验证其分配租约下的工作树活动。 Cap eviction 对 Git Worker 中的分支历史记录进行排名，并在删除之前再次检查实时删除权限。初步清查从未授权拆除。如果清理无法获取租约，它会保留孤立候选者和过期快照以供以后使用。

每个清理过程都会对数据库工作人员中的会话所有者活动和工作人员放置读取进行批处理，而无需加载已保存的提示或完整会话条目。批次之间的所有者分类产量。清理仍然会在突变之前重新检查当前会话身份、活动、存档状态、工作树绑定和工作器放置。不可读或不确定的所有者状态保留结账。

Cleanup remembers protected checkouts' deferral reasons and fingerprints instead of repeating unchanged inspections. Managed activity, registry lifecycle changes, and observed checkout or HEAD changes invalidate those decisions. Run `openclaw worktrees gc --retry-deferred` to force another inspection after repairing files or Git metadata. Preservation backoff and terminal receipts also protect checkouts from cap eviction. The nullable derived-state column is added on database admission without a schema-version change; older builds ignore these dispositions and resume their previous inspection behavior. Snapshot retention remains 30 days. Expiration removes empty leftover checkout directories with non-recursive directory removal. A non-empty directory, symlink, or filesystem refusal preserves recovery refs and the branch, and records a hold in the existing cleanup disposition. Later automatic passes report the held path in `retiredCheckoutPaths` without retrying removal or repeating its warning, including after restart. Recover the remaining files or repair access, then run `openclaw worktrees gc --retry-deferred`; retry never recursively deletes those files.

Git 超时记录其删除阶段、经过的毫秒数、尝试计数以及现有修订绑定清理配置中的下一次重试时间。自动重试最初会等待两个小时，然后加倍直至 24 小时；在该窗口内通过跳过结帐库存工作。此退避在网关重新启动后仍然存在。显式的 `--retry-deferred` 会绕过等待，而所有者活动或新的注册表生命周期会使旧的处置无效。现有行不需要迁移；仅了解延迟原因的构建保留其现有的保护行为。慢速删除日志行包括结账路径、阶段持续时间、跟踪和不可忽略的未跟踪计数（如果可用）以及延期决定。删除期间超时会保留挂起的快照，并防止新的运行使用潜在的部分签出；使用下面的恢复过程。

When cleanup recaptures a workspace created by an older build, current Git eligibility excludes ignored `dist/` and `.cache/openclaw-bun/` output even if an older capture accepted those paths. This retires capture membership without deleting files; tracked or explicitly admitted inputs remain eligible.

A rejected local workspace checkpoint or archive overlay is terminal for automatic application. Accepted checkpoints can accumulate more data than one archive overlay permits; that rejection also preserves the checkout and records the byte count, limit, and largest new paths. Idle cleanup preserves its result reservation, any saved Git ref, and guest files, and records a cleanup deferral instead of retrying removal on a timer. The cleanup summary (`openclaw worktrees gc --json` or `worktrees.gc`) names the reserved result and guest path. Reduce the change and checkpoint the corrected workspace, or recover the files manually, then run `openclaw worktrees gc --retry-deferred`. The existing result byte and path limits remain enforced; an explicit retry does not reapply the rejected result.

Missing or corrupt Git objects and permission failures retry after two hours, then four hours, and stop after the third failed attempt. Nested Git repositories stop automatic retries immediately: the outer snapshot cannot preserve the inner repository losslessly. The checkout remains on disk, with its typed refusal reason and attempt count in the existing cleanup receipt. Terminal preservation survives restarts and skips further snapshot work. It does not reclaim the retained disk space.

Administrators can inspect the preservation reason with `openclaw worktrees list` (or `--json`) and in cleanup job results. Repair missing objects or permissions, or inspect and preserve the inner repository manually, then run `openclaw worktrees gc --retry-deferred`. Explicit retry still requires a complete recovery snapshot; it does not authorize data loss. `worktrees remove --force` also refuses these preservation failures. Owner activity or a new registry lifecycle invalidates the prior receipt.

One missing-object failure pauses further idle snapshots for the shared repository, including sibling checkouts in the same sweep. Pack consolidation independently verifies only the bounded batch it may retire; missing snapshot objects do not force a full repository integrity scan or block healthy packs. Capacity eviction honors recorded backoff and terminal preservation, and refuses removal when snapshot capture fails. No database migration is required.

仅当其记录的路径、活动和存储库标识仍与先前的检查匹配时，列表和清理才会将丢失的签出标记为已删除。在该检查期间完成的恢复或存储库修复会保留较新的实时记录。

Idle cleanup retains a checkout whose HEAD has detached or switched away from its registered branch as `branch-moved`. If a linked checkout's Git metadata directory is gone but its source repository remains available, idle cleanup retires the orphan record while preserving checkout files and the normal snapshot retention period. These dispositions do not fail `openclaw worktrees gc`; genuine inspection or cleanup failures still return a nonzero exit status. The summary and JSON output include orphan retirement counts and totals for every protection reason, even when individual details are truncated. Capacity eviction also requires a successful recovery snapshot.

Permission-denied idle inspections (`EACCES` or `EPERM`) retain the checkout, with bounded error detail including the offending path in the persisted disposition. Later sweeps report that detail without repeating the inspection during backoff or after the third failed attempt. If a registered path cannot be resolved, orphan deletion also waits. Repair access for the Gateway user, then run `openclaw worktrees gc --retry-deferred`. Capacity eviction honors the same preservation receipt and requires a successful recovery snapshot.

缺少签出或具有本地工作区投影的 gitdir 仍注册为 `local-workspace-projection`。仅投影文件可能仍需要恢复；清理会推迟退休，直到投影所有者释放监护权，包括在以后的保留期间。

没有快照的孤儿不再出现在 `worktrees list` 中，并且无法使用 `worktrees restore`。 GC 验证记录的存储库身份并报告 `retiredCheckoutPaths` 中手动恢复的每个保留的签出路径，与有限的问题详细信息无关。这些情况是延迟清理：CLI 退出 0，并且网关现有的延迟清理响应包括所有恢复详细信息，而不更改其成功响应合约。文本摘要也保留了每个恢复路径。保留这些文件和保留的源分支；将工作恢复到单独的签出中，而不是删除或覆盖保留的文件。停用不会重建丢失的 Git 元数据或创建替换快照。

运行结束时，清理操作会在 worktree 记录中记录其结果：无损移除；由于检出内容繁忙、存在未提交更改、存在未推送提交或存在已配置文件漂移而保留；或因错误原因而失败。使用 `openclaw worktrees list --json` 或 `worktrees.list` 查看记录的结果。

普通的强制签出删除首先会重命名捕获的文件树，然后让 Git 删除原来的注册。文件删除在后台连续运行，因此清理可以释放签出名称，而无需等待每个文件都被取消链接。删除失败会记录保留的目录以供手动清理；在后台删除开始之前发生崩溃可能会留下同级 `.openclaw-removing-*` 目录以供检查。非强制无损删除和显式中断删除恢复保留了Git的最终检查和连接文件删除。

Retired-tree deletion pauses for 100 ms between batches of at most 128 entries
or 8 MiB of apparent file bytes. An individual larger file occupies its own batch;
file sizes do not measure physical space reclaimed from shared extents. Between
batches, the existing host pressure probe checks sustained I/O stalls and current
or recent slow btrfs commits. On Linux, a current or newly observed commit taking
at least 500 ms yields the pass even when PSI is low. Deletion also checks the retired
root's btrfs metadata reservation counter: it pauses at 40 GiB and resumes below
20 GiB, allowing delayed-reference work to drain even when commits remain fast.
Missing or inaccessible counters leave ordinary pacing in place. Linux removal
passes yield after 30 seconds or observed pressure. The serialized deletion owner
then leaves the queue quiet for 30 seconds and resumes the remaining files behind
already queued siblings. Resumed passes wait below the 20 GiB reservation watermark;
completed historical commit samples do not repeatedly block them. Pending ownership
protects unfinished trees from orphan GC across passes. Each child retains a separate
30-minute timeout for stalled operations; a single filesystem call can exceed the
pass budget. Pacing bounds unlink bursts, but does not guarantee the latency of a filesystem transaction shared with other writers.

Orphan cleanup shares the serialized, paced deletion worker and leaves queued or active background deletions with their owner. Interrupted deletion can be reclaimed by a later orphan sweep. Orphan cleanup retries permission-denied deletion once after restoring owner write permission on directories owned by the Gateway user. It never changes file permissions or follows symlink targets. If deletion still fails, cleanup reports the orphan and warns once while continuing with other orphans. Automatic passes skip that directory until the Gateway restarts, the directory is replaced, or you run `openclaw worktrees gc --retry-deferred` after repairing access.

Idle artifact sweeps skip the allocation lease when all observed checkout directories are already registered and no pending creation or expired snapshot needs work. Unknown paths still take the lease and receive the full cleanup checks. A checkout that becomes unregistered during this read-only inspection is reconsidered on a later sweep.

如果检出删除失败或中断，OpenClaw 会将已完成的捕获保留在 `refs/openclaw/removals/<id>` 处。后来的删除拒绝用可能部分签出的文件替换该捕获。保留剩余文件、记录的分支、快照引用和共享状态数据库以供恢复。在尝试清理之前检查原始删除错误和 Git 工作树注册；不要反复强行删除或删除注册。正常完成的删除、成功的还原或快照到期都会清除此恢复引用。签出删除后发生的故障可能会保留其分支，并且需要操作员进行协调，然后才能重新创建该分支。

快照到期会在一个 Git 事务中停用快照及其关联的恢复引用。如果 Git 无法锁定引用或观察到的快照或恢复收据已更改，则事务会保留所有这些引用，并且清理会报告失败以供稍后重试。现有快照在更新后使用此行为而不进行迁移。

对于中断的 **普通干净快照** 删除，请使用确切的挂起提交：

```bash
openclaw worktrees recover-removal <id> --snapshot <pending-commit> --json
```

恢复保留原始捕获，验证保留的索引和所有剩余文件，仅修复签出丢失的 Git 链接，并仅重新创建丢失的捕获文件而不覆盖现有路径。然后，本机非强制 Git 删除完成签出和分支清理。这可能会暂时需要磁盘空间来存储丢失的文件。快照仍然可用于恢复；此命令不会停用快照或在存储库范围内运行 repair/prune.

在恢复之前停止外部编辑器、终端和其他非托管编写器。在最终确定之前，受管理的消费者将被排除在外；同步 byte/mode 检查允许本机删除，无需干预异步检查。

更改的文件、外部路径、实时使用者、更改的 refs/registry 所有权、丢失原始元数据以及与捕获停止恢复不同的索引。脏捕获、配置的忽略文件、预计工作空间和精确状态停用会保留其现有的恢复所有者。保留这些来源以供检查；此命令不会将它们重新解释为干净的删除。在解决其阻止程序后，可以使用相同的 ID 和快照重复中断恢复。一旦允许签出删除，就会在没有普通 Git 命令截止时间的情况下加入，这样超时就不会再次中断删除。

Restore recreates `openclaw/<name>` at the original pre-snapshot commit (or the directly retained HEAD for clean recovery), reusing its clean source template when available. Git applies the saved differences as unstaged modifications and untracked files without replacing the template with snapshot contents. Without a reusable template, Git materializes the snapshot directly. Disk admission includes space for changed and added files alongside clone metadata, or the full snapshot for an ordinary checkout. If the snapshot changes `.gitattributes` or its diff exceeds the bounded inventory size, Git rematerializes all snapshot files with a full-copy space allowance. This applies the snapshot's line endings and filters even to unchanged blobs. The synthetic snapshot stays out of branch history; its ref remains recorded as provenance.

处于浅历史边界的分支仍然可以被快照和恢复。如果稍后的深度限制获取使快照提交本身变浅，Git 可能不再解析其父级。然后，恢复会保留快照并根据 `git fetch --unshallow` 指导报告存储库和快照提交。 OpenClaw 不会自动加深：origin 可能不包含本地快照，因此即使成功提取也不能保证恢复。如果提取后快照仍然很浅，请在重试之前从原始存储库恢复其父级。

## <a id="retire-an-already-removed-snapshot-early"></a> 提前撤销已删除的快照

仅当删除的快照与保留的本地分支或远程跟踪提交冗余时，才使用 `openclaw worktrees retire-snapshot`。此 CLI 操作需要精确的工作树 ID、快照引用和提交、记录的 `removedAt` 毫秒以及保留的源引用和提交。在调用之前从已删除的记录和存储库中读取这些身份：

```bash
openclaw worktrees retire-snapshot <id> \
  --expected-ref refs/openclaw/snapshots/<id> --expected-oid <snapshot-commit> \
  --removed-at <milliseconds> \
  --retained-ref refs/heads/<retained-branch> --retained-oid <source-commit> --json
```

The retained source must be an ordinary branch outside `openclaw/*` or a
remote-tracking ref. Managed branches expire with their worktrees and cannot
serve as durable source custody after the snapshot's registry row is retired.

停用仅适用于普通快照，不适用于精确状态恢复快照或其保留的签出。它需要相同的源树和保留的快照父历史记录。它拒绝实时或重新出现的签出、Git 注册、更改的身份、待删除、run/removal 消费者、未知或非空的配置文件库存或任何保留的本地工作区投影。 Git 相等并不能证明接受的忽略投影数据是多余的。它使用现有的分配租约和投影所有者，然后自动验证保留的引用并仅删除预期的快照引用。它不会创建备份、删除保留的源或 PR 结果引用、运行全局垃圾收集或报告回收的磁盘字节。 Git 对象存储在 ref 失效后仍可以保持共享。

成功的 JSON 结果是 `{ "retired": true, "id": "<id>" }`；删除的注册表项将不存在且无法恢复。拒绝并不意味着清理成功。如果裁判退役后发生中断，请检查剩余记录和投影保管情况，然后再进行进一步清理；此命令不会从丢失的参考中推断出安全退休。 CLI 在实时同根网关上使用 `worktrees.retireSnapshot`； Control UI 不公开此操作。

## <a id="exact-state-detached-retirement"></a> 精确状态独立退休

普通拆除、强制拆除、`--if-lossless`仍拒绝分离的HEAD。要停用故意分离的托管签出而不更改其记录的分支或暂存状态，请使用显式的所有者防护请求：

```bash
openclaw worktrees remove <id> --exact-state /path/to/retirement.json --json
openclaw worktrees restore <id> --json
```

该请求包含来自 `worktrees list --json` 的当前注册表所有者和生命周期时间戳、分离的 `HEAD` 提交、记录的分支的提交以及原始 Git 索引字节的 SHA-256。例如：

```json
{
  "ownerKind": "session",
  "ownerId": "example-session",
  "createdAt": 1800000000000,
  "lastActiveAt": 1800000000001,
  "head": "1111111111111111111111111111111111111111",
  "branchHead": "2222222222222222222222222222222222222222",
  "indexSha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

使用实际观察到的值，而不是示例。对于没有所有者 ID 的手动记录，省略 `ownerId`。该选项不能与 `--force` 或 `--if-lossless` 组合使用。实时运行租约、外部 Git 锁定、更改的 owner/lifecycle 或更改的 HEAD、分支、索引或捕获的文件会保留签出。它不授权删除另一个会话的活动工作。

版本化快照保留分离的提交和单独记录的分支提示、原始索引字节和拆分索引依赖项，以及仅由暂存、缓存树或解析撤消状态引用的对象。它保存原始跟踪和非忽略的未跟踪字节、符号链接、权限模式位和修改时间。此快照中的忽略文件选择保持不变：只有本机配置文件分类帐和暂存输入合约保留符合条件的忽略文件。仅对象恢复不会重现文件系统标识，例如索引节点号或更改时间。记录的分支保持其原始提交。

**Exact retirement is archival, not immediate disk reclamation.** It moves the
original checkout through native Git to a private recovery name and removes the
live managed-worktree binding. The original checkout and its native registration
remain under the same 30-day recovery retention as the immutable snapshot. The
result includes `recoveryPath` and `recoveryRetainedUntil`. This retains writes
from processes that already held a working directory or open file descriptor;
Git index/ref locks alone cannot make deleting those bytes safe. The recovery
path is not an active workspace. Snapshot expiration deletes this retained
checkout and retires its managed branch once no other checkout or recovery owner
needs it, so do not continue working there or treat it as permanent storage.
If branch deletion fails, cleanup records the failure and keeps the registry entry
for retry. A checkout retired because its Git metadata is missing keeps its branch
and registry recovery ownership while source files remain, even after the normal
snapshot retention period.

精确状态停用需要使用 Git 文件引用和支持的 Git 索引扩展进行完整、非稀疏的签出。它持有本机 Git 索引和引用锁，同时在归档最终确定之前重新验证其索引、引用、文件和权限。当其原始路径仍然可用时，验证失败会将完整的结帐移回原处。这两种移动都不会覆盖重新创建的源路径。

恢复通常会将保留的原始签出移回原处，保留其索引、元数据、忽略的缓存，甚至在捕获后通过旧句柄进行的工作文件写入。如果其 HEAD 或索引发生更改，则恢复会拒绝并保留两个恢复源。如果保留的签出及其注册均不可用，则恢复直接从 Git 对象具体化不可变快照，无需过滤器、行结束转换或工作树编码。该回退仅恢复快照的合格忽略文件，而不恢复不相关的缓存。两条路由都恢复分离的 HEAD 而不替换记录的分支。如果恢复在其本机移动后被中断，请重试恢复：它仅识别实时路径中捕获的原始目录实体，并且从不采用重新创建的替换目录。

仅对象恢复还为新分配的目录实例保留版本化的本机 Git 恢复收据。它以原子方式发布完整的文件和原始索引，而本机 Git 锁则通过注册表最终确定排除暂存和 HEAD 编写器。中断后重试相同的恢复命令；它仅恢复收据拥有的目录并保留更改或替换的源。发布确切的索引是恢复提交点：该点之后重试将保留后续工作文件编辑，并且仅完成注册表清理。成功完成后，收据将被清除。在中断的快照过期后重试可以完成过期的注册表项，而无需猜测未知保留目录的身份。

快照使用 `refs/openclaw/snapshots/exact-v1/<id>` 和现有的 30 天保留所有者。将存储库对象、保留恢复签出和共享状态数据库放在一起。使用支持此选项的运行时；旧的恢复实现无法保留额外的索引状态。普通快照保留其现有行为。

如果本机归档移动完成但注册表最终确定被中断，请与原始请求进行协调和恢复：

```bash
openclaw worktrees restore <id> --recover-exact-state /path/to/retirement.json --json
```

恢复需要匹配已完成的捕获和未更改的所有者和记录的分支。恢复保留现有的删除声明，同时注册表仍然显示活动行，拒绝活动运行和新的运行准入，直到解决为止。重试识别出捕获的原始目录已经移回；它从不采用未知的占用路径。不一致的 source/registration 会保留所有恢复材料并拒绝覆盖它。列表和垃圾收集不会从丢失的原始路径中推断出已完全退出。保存未完成的来源和回收物以供检查；不要强制再次删除、重置索引、重新附加 HEAD 或删除注册。

## CLI

Human-readable worktree reports escape control characters in displayed values. The records and paths returned by `--json` are unchanged.

Worktree CLI 突变使用经过身份验证的网关，该网关在运行时拥有选定的本地状态目录。这包括创建、普通、无损和精确状态删除、恢复、垃圾收集、中断删除恢复和快照退役。该路由需要 `operator.admin`，保留源配置文件和存储库设置，并且从不将本地路径重定向到已配置的远程网关。创建绑定捕获的repository目录；每个突变都会将请求与当前所有者的化身绑定在一起。

当网关拥有本地状态时，`worktrees list` 通过只读工作程序检查注册表并保持其行不变。缺失的结帐在表中显示为退休候选人，并在 `retirementCandidates` 和 `--json` 中显示为 ID；这些意见并不授权删除。离线列表保留了专有的国家所有权，因为它可以消除丢失的结帐。协调会等待每个结帐的突变租约，并在记录退休之前重新读取其注册表记录和路径，因此在列表等待期间恢复的结帐仍保持活动状态。

每个操作都需要其自己支持的参数和结果契约。支持路由创建的网关仍然可能缺少路由删除或恢复。所有者变更、能力缺失、身份验证失败或不确定的回复永远不会触发本地突变。升级较旧的网关或通过其服务所有者停止它并离线重试。收到不确定的答复后，请在重试之前检查 `worktrees list --json`、源存储库以及任何报告的恢复路径。确切状态 JSON 文件由 CLI 验证并作为请求数据发送，而不是作为客户端本地文件名发送。

离线突变通过 Git 工作、数据库结算和清理（包括中断）拥有唯一的状态目录生命周期所有权。在该操作期间启动的网关等待或报告所有权争用。 SDK 工作区和工作树功能保留其现有的所有权边界；这并不排除任意直接编写者或共享外部文件的不同状态根。更新程序和医生保留其现有所有者，并且不需要此路由功能来升级旧安装。不需要架构或配置迁移。

[本地状态所有者合约](/gateway/protocol/versioning#local-state-owner-routing)列出了每个所需的能力、拒绝状态和保留的写入者边界。

```bash
openclaw worktrees list [--json]
openclaw worktrees create <repo-root> [--name <name>] [--base-ref <ref>] [--source-profile <name>]... [--json]
openclaw worktrees remove <id> [--force | --if-lossless | --exact-state <file>] [--retry-preserved] [--json]
openclaw worktrees restore <id> [--recover-exact-state <file>] [--json]
openclaw worktrees gc [--retry-deferred] [--json]
openclaw worktrees gc --job <id> [--json]
openclaw worktrees recover-removal <id> --snapshot <oid> [--json]
openclaw worktrees retire-snapshot <id> --expected-ref <ref> --expected-oid <oid> --removed-at <milliseconds> --retained-ref <ref> --retained-oid <oid> [--json]
```

设置下的 Control UI **Worktrees** 页面提供了带有基本分支选择器的创建、普通删除和恢复以及垃圾收集。它显示每个工作树的所有者（手册、工作板或带有聊天链接的拥有会话），并在删除报告失败的快照时提供强制重试。

In **Worktrees → New worktree**, choose a repository from existing managed-worktree records or enter another path. **Base branch** offers discovered branches and custom branch, tag, or commit references. Changing repositories clears the previous branch selection and its suggestions; choosing either field does not create a checkout until you click **Create**.

Choose **Automatic base** to fetch and use the remote default branch, or the primary checkout's current `HEAD` commit when no `origin` remote is configured. Branch suggestions do not select a base; choosing or entering a branch or commit uses that exact ref without fetching. Clearing the field restores automatic selection. Automatic selection also fast-forwards a clean, strictly older local default branch. For repositories with `origin`, failed fetches use the cached remote default with a warning; unavailable remote defaults require repairing `origin` or choosing an explicit ref.

`worktrees list --json` includes optional `cleanup` metadata for a recorded removal
failure: `state` is `preserved` (automatic retries stopped) or `retrying` (retry
scheduled), `reason` explains the refusal, `attempts` counts failed attempts, and
`nextAttemptAt` is Unix milliseconds or `null` for terminal preservation. An absent
`cleanup` means no current removal retry receipt. Automated sweeps can skip rows
where `cleanup.state === "preserved"`.

Removing a preserved worktree exits with code 1 immediately, without snapshot or
object hydration work. JSON output is `{ "removed": false, "preserved": { ... } }`,
where `preserved` carries the same metadata as the list's `cleanup`. After repairing
the cause, run `openclaw worktrees remove <id> --retry-preserved` to explicitly retry.
The flag also works with `--force` or `--exact-state`, but not `--if-lossless`.
It does not bypass preservation checks or authorize deleting unpreserved content.
`gc --retry-deferred` remains the explicit retry for a cleanup sweep.
On the Worktrees page, **Cleanup stopped** shows why the checkout was kept. After repairing the cause, select **Retry cleanup** and confirm to try again with snapshot safety enabled. If cleanup will retry automatically, the row shows the earliest retry time instead.

`--if-lossless --json` 返回 `removed` 加上记录的 `cleanup` 结果。保留结帐返回 `removed: false`；这不是一个成功的删除。合格的网关移除合同保留了这一结果。

通过正在运行的本地网关，`openclaw worktrees gc` 将后台清理排队并打印其收据以及检查进度的命令：

```bash
openclaw worktrees gc
openclaw worktrees gc --job <id>
```

`--json` 打印收据，包括作业状态和当前清理摘要。轮询会观察作业，而无需启动另一遍。当作业排队或运行时发出的入队请求返回同一作业；仅保留最新的作业，并且重新启动网关会丢弃其收据。要强制重新检查未更改的延迟签出，请在任何当前作业完成后使用 `--retry-deferred` 启动新作业。

Ordinary GC also removes orphaned local `openclaw/*` branches in repositories
recorded by the worktree registry or pending creation. It preserves branches
attached to any Git worktree, referenced by a live or retained registry record, or
reserved by pending creation. Recovery refs without a matching registry record
preserve all branch candidates in that repository. Other local branches and
remote-tracking refs are outside this cleanup's scope.

Cleanup holds the existing allocation lease and revalidates its live authority
immediately before each native Git deletion. Successful deletion counts appear in
the worktree log; failures appear in the GC receipt and are retried on a later pass.
No new persisted cleanup flag is required: existing recovery records protect their
branches until their recovery obligations expire. Repositories with no remaining
registry or pending records are not discovered by this sweep.

For partial clones, `openclaw worktrees gc --retry-deferred` also checks the
objects needed by all Git-registered worktree indexes and current HEAD trees
during repository maintenance.
It fetches missing objects from the existing promisor remote in bounded batches,
preserving staged and working files. Historical commits remain filtered, and
ordinary background maintenance does not fetch. Repair has a five-minute budget
and a 4,096-object limit per pass; completed fetches survive interruption.
Each checkout is inspected separately. The shared state database records the
last attempted checkout, so the next explicit retry starts with its successor
even after a Gateway restart. A slow or unreadable checkout cannot keep later
linked indexes from being repaired. This position only schedules work; it never
certifies object availability or permits checkout removal. Failed checkouts are
revisited on later sweeps, and a completed sweep clears the position.
If repair cannot finish, maintenance logs a warning. Restore remote access and
run the command again to continue. A checkout whose own inventory exceeds the
budget still needs repository repair; locally created objects unavailable from
the remote require recovery from another copy.

网关 Git 检查也仅使用本地可用的对象。在部分克隆中，丢失的对象可能会使可选的签出、分支或差异事实不可用，而不是在读取期间下载包。显式获取、检出准备和请求的对象修复保留其传输行为。

UI 首选项和其他不相关的配置写入不会中断清理。对清理输入（例如工作树根或容量、代理工作区、会话存储或所有权以及沙箱模式）的更改会在下一次突变之前取消当前作业。开始新作业以使用更新的设置。

如果没有正在运行的本地网关，`openclaw worktrees gc` 将在独占本地状态所有权下运行清理直至完成，并返回完整的摘要。离线模式无法使用 `--job` 轮询网关作业。 CLI 在其输出中包含部分结果和恢复位置，并退出非零以进行部分清理。

An empty or offline `--job` selector and an unreadable exact-state request report
their specific input error and exit with code 1 before cleanup or removal.

## <a id="gateway-methods"></a> Gateway 方法

| 方法                     | 用途                                                                 |
| -------------------------- | ---------------------------------------------------------------------------- |
| `worktrees.list`           | 列出活动的以及可恢复的 worktree 记录。                            |
| `worktrees.branches`       | 列出仓库的本地和远程分支，用于 base-ref 选择器。    |
| `worktrees.create`         | 创建或复用一个命名的受管 worktree。                               |
| `worktrees.remove`         | 为 worktree 生成快照并将其移除。强制移除会报告 `snapshotError`。 |
| `worktrees.restore`        | Restore a snapshot, or a fresh recorded branch/base when no snapshot exists. |
| `worktrees.gc`             | Queue cleanup and read progress.                                             |
| `worktrees.recoverRemoval` | 从确切的挂起快照中完成中断的删除。        |
| `worktrees.retireSnapshot` | 使用精确的保留源防护来淘汰一个冗余快照。        |

`worktrees.list` requires `operator.write` because it returns every session's worktree paths, repository roots, and branches. `worktrees.create` and `worktrees.branches` require `operator.write` for configured agent workspaces and registered projects; arbitrary host paths still require `operator.admin`. All creation disables repository Git hooks; write-scoped creation also skips `.openclaw/worktree-setup.sh`. Removing and garbage-collecting worktrees remain admin-only. Restoring is admin-only, except that a caller with `operator.sessions.write` may restore the worktree of a conversation they started. Branch listing reads existing refs only and never fetches. Unchanged inventories are reused after checking checkout, ref, configuration, and object-storage metadata, including repositories with large pack directories; changed metadata refreshes the inventory. Remote-only branches come back remote-qualified (`origin/feature-a`) so every returned name resolves as a base ref. New Session can also request a typed repository status from this method; a plain directory or unavailable checkout returns no branches instead of forcing the UI to infer Git capability from an error string.

所有者路由的请求需要 `operator.admin` 和相应的 [capability](/gateway/protocol/versioning#local-state-owner-routing)。他们的线场和结果是：

| 方法                     | 请求超出 `expectedOwnerId`                                                                                          | 结果                                                                                                                 |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `worktrees.create`         | `repoRoot`；可选 `name`、`baseRef`、`profiles`、`expectedRepoIdentity`                                                | 完整的工作树记录，包括任何 `gcProtection`。 CLI 在调度前捕获物理存储库身份。 |
| `worktrees.remove`         | `id`; optional `retryPreserved` (incompatible with `ifLossless`); mutually exclusive `force`, `ifLossless`, or `exactState` | `removed`, optional `snapshotRef`, `snapshotError`, `recoveryPath`, `recoveryRetainedUntil`, lossless `cleanup`, and terminal `preserved` metadata. |
| `worktrees.restore`        | `id`；可选`recoverExactState`                                                                                        | 完整恢复的工作树记录。                                                                                         |
| `worktrees.gc`             | Optional `jobId` to poll; `retryDeferred: true` when queuing                                                                | Job receipt.                                                                                                                                        |
| `worktrees.recoverRemoval` | `id`、`snapshot`（预期待处理快照 OID）                                                                      | `removed: true`，可选`snapshotRef`。                                                                               |
| `worktrees.retireSnapshot` | `id`, `expectedSnapshotRef`, `expectedSnapshotOid`, `expectedRemovedAt`, `retainedSourceRef`, `expectedRetainedSourceOid`   | `retired: true`, `id`.                                                                                                                              |

`exactState`和`recoverExactState`携带经过验证的JSON对象，而不是文件路径：`ownerKind`（`manual`、`session`或`workboard`），可选`ownerId`， `createdAt`、`lastActiveAt`、`head`、`branchHead` 和 `indexSha256`。快照和头 OID 接受 40 或 64 个小写十六进制字符； `indexSha256` 为 64。快照停用还需要精确的删除时间戳以及 `refs/heads/` 或 `refs/remotes/` 下的保留引用。

`worktrees.gc` 立即返回 `jobId`、`state`（`queued`、`running`、`completed` 或 `failed`）、`startedAt` 和 `completedAt`（Unix 毫秒）或 `null`）和 `error`（失败消息或 `null`）。同一对象携带清理摘要：`removed`、`orphansDeleted`、`orphansRetired`、`retiredCheckoutPaths`、`snapshotsPruned`、`outcome`、`issues`、`issueCount`、`protectedCount`、 `protectionReasons`、`evictions` 和 `limitsSatisfied`。在排队或运行时，这些字段描述到目前为止的进度；检查 `state` 以确定作业是否完成。 `outcome` 描述清理结果（`completed`、`deferred` 或 `partial`），而不描述后台工作是否仍在运行。

在存储库管理期间，`gitMaintenance` 命名当前或最后一个 `repoRoot` 和 `stage`（`packs`、`objects`、`maintenance`、`completed`、`suspended` 或`throttled`）。当库存准备好时，它包括 `packsBefore`；当存储库的有界传递完成时，它包括 `packsAfter`。 `packsRemoved` 累积整个作业中已完成的包装减少量。这些计数与结账资格和移除计数是分开的。维修故障出现在`issues`，阶段为`git-maintenance`；正在运行的作业的初始 `outcome` 并不是完成的证明。

使用 `worktrees.gc` 和 `{ jobId: "<id>" }` 进行轮询。丢失或替换的作业会返回错误；仅保留最新的职位。省略 `jobId` 会将新作业排队或返回当前的 queued/running 作业。 `retryDeferred: true` 开始新工作时要求重新检查；它不会重新启动正在进行的作业。

Old RPC clients that omit `expectedOwnerId` retain the public record without
`gcProtection`, the original removal fields (`removed`, `snapshotRef`,
`snapshotError`), plus terminal `preserved` metadata. For those clients, a snapshot failure returns `removed: false`
and `snapshotError`. Owner-routed removal instead reports a snapshot failure as
an error. Garbage collection uses the background receipt for **all** clients,
including clients that omit `expectedOwnerId`; it no longer holds a request until
cleanup completes. Clients that relied on the completed-GC response must poll
`jobId` and check `state`. Recovery and retirement methods always require the owner
field. A partial or lost result is not permission to replay the mutation.

## <a id="workboard-workspaces"></a> Workboard 工作区

捆绑的 [Workboard 插件](/plugins/workboard) 可以将卡片工作区实例化为受管理的工作树：

```json
{
  "kind": "worktree",
  "path": "/absolute/path/to/source-checkout",
  "branch": "main"
}
```

`path` 标识源 git 检出目录。`branch` 是可选的，并会成为基础引用。对于完整主机调用方，Workboard 会创建或复用 `wb-<card-id>`，以受管理的检出目录作为其工作目录运行子代理，并将解析后的路径和分支写回卡片。网关客户端需要 `operator.admin` 才能进行完整主机实例化。运行结束时，只有在可证明无损的情况下，Workboard 才会移除该检出目录；有未清理的工作内容或未推送的提交则会继续保留可用。

卡在调度中重复使用其保留的结帐，包括其原始基本参考和本地工作。如果您在签出仍然存在的情况下使用不同的显式基本引用重新指定卡，则调度会在启动工作程序之前报告不匹配并保留签出。即使结帐干净，它也不会重置或重新调整现有工作。使用原始的基础参考继续该工作，或创建一张新卡以从不同的基础开始。当分支名称前进时，重复使用或省略相同的引用不会刷新结帐。

对于工作区绑定的调用方，`path` 和存储库根必须与目标代理工作区完全匹配。然后，Workboard 直接在该目录中运行并记录目录工作区，而不是主机具体化托管工作树。目标必须为同一工作区使用可写、非共享的 Docker 沙箱，其实时容器哈希必须与请求的安装和策略匹配，并且不得公开提升的执行、主机控制、主机范围会话、持久的 host/node 执行或未分类的插件和 MCP 工具。如果目标策略或活动容器更广泛，则调度会使卡无人认领并报告不兼容状态。

## Shared clone history

Managed project preparation, clone reuse, and refresh warn when the base has
shallow history and continue without automatic repair. The same condition is
visible in `openclaw doctor`. Run `openclaw doctor --fix` during a maintenance
window: fetching full history retains `blob:none` and existing objects, but can
take minutes while holding the project checkout lifecycle lease. Ordinary
preparation never starts that repair. Operator-registered repositories keep
their own history policy.

Doctor fetches the registry's recorded repository URL through the same isolated
transport as managed refresh, ignoring checkout `origin`, URL rewrites, and
credential helpers. It has no admitted Control UI/Gateway credential context and
does not borrow tokens from configuration or the environment. Authentication
failure leaves history shallow and reports that the operator must use an approved
authenticated unshallow under the checkout lifecycle lease. Git cannot prompt;
the explicit maintenance fetch has a 30-minute timeout. The shallow boundary is
removed only after complete history arrives, with Git's shallow lock held for
the maintenance operation. A shallow upstream leaves the original boundary intact.

Linked worktrees share the base's shallow boundary. Do not run `git fetch` or
`git pull` with `--depth`, `--shallow-since`, or `--shallow-exclude` in a managed
base or its linked worktrees. Fetch the required ref without a depth limit;
Git retains the configured blob filter. Git has no repository setting that
prevents an explicit depth fetch, so an already-running agent can still make
the shared clone shallow until an operator repairs it.

## <a id="related"></a> 相关内容

- [工作板插件](/plugins/workboard) — 实现托管工作树的卡
- [配置参考](/gateway/config-runtime#worktreeroot) — 其中设置`worktreeRoot`
