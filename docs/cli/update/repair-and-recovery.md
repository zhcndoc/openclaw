---
summary: "从失败的 `openclaw update` 以及 `update repair` 和 `update cleanup` 子命令中恢复"
read_when:
  - "更新或修复失败，您需要恢复正常安装"
  - "您正在运行 `openclaw update repair` 并需要其标志或退出代码"
  - "您想要在更新后检查或废弃迁移恢复原始文件"
title: "更新修复和恢复"
sidebarTitle: "修复和恢复"
---

更新失败时会发生什么，以及完成作业的子命令。 [`openclaw update`](/cli/update) 参考的一部分。

## <a id="recover-a-failed-update"></a> 恢复失败的更新

交互式更新或修复失败后，OpenClaw 完成清理并提供 **诊断更新失败**、**报告更新失败** 或 **退出**。报告预览已清理的问题正文，并需要单独确认。

意外异常保留已知的更新模式、已解决的目标、失败的步骤以及任何记录的恢复结果。报告包括经过与失败命令相同的诊断的有界的、经过编辑的错误代码或名称以及第一条消息行；无法识别的私有文本和堆栈跟踪被排除在公共预览之外。如果无法记录其进度历史记录，Git 预检清理将继续。直接结果保留举报警告；如果更新已经失败，则其异常将保留原始失败和报告失败。仅报告警告并不意味着运行时验证失败。不确定的命令清理仍然会保留临时工件并阻止恢复。

选择 **Diagnose update failure** 打开 [Triage](/cli/triage)，它在 `PATH` 上启动第一个可直接启动的编码代理，按以下顺序：Claude Code、Codex、OpenCode、然后是 Pi。它直接传递捕获的更新失败，并将新的 Doctor 检查和诊断收集留给代理，因此损坏的安装不会延迟切换。代理保留其现有的身份验证、沙箱和批准设置。

代理在操作员的原始工作目录中启动，如果该目录不再可访问，则在其 OS 主目录中启动。失败安装的已解决状态、配置和默认工作空间路径仍处于固定状态以进行修复。

经过验证的回滚将使上一代继续运行。交互菜单默认选择**Exit**；拒绝或取消会保留失败更新的非零退出状态。经过验证的回滚后，`--json`、`--yes`、非交互式和托管服务切换运行不会提示或收集自动诊断信息。

对于没有经过验证的回滚的故障，请使用 `--yes`、`--json` 或非交互式会话（包括管道输入或输出）进行更新，收集诊断并打印切换命令，而无需启动外部编码代理。更新所有权和服务补偿结算后，符合条件的故障可以在配置的推理上启动 [ 故障后分类 ](/install/updating#unattended-repair-on-your-own-inference)。对于 `--json`，分类输出将转到 stderr，因此 stdout 保留原始更新结果。诊断收集失败永远不会隐藏更新失败。

对于后台或 Control UI 故障，请使用网关主机上打印的安装特定命令。打印的命令在 Windows 上使用 PowerShell，在 macOS、Linux 和 WSL 上使用 POSIX shell。手动运行分类时，保持相同的配置文件并覆盖 state/config：

```bash
openclaw triage
openclaw triage --agent codex
```

使用 `openclaw triage --non-interactive` 无需启动代理即可收集诊断信息。添加 `--update-result <path>` 以包含已保存的更新失败工件。

OpenClaw 保留选择的更新目标和候选准入结果。对配置、包含文件或存储的更新通道的并发编辑不会重新选择目标或重新启动候选验证。激活时配置和架构检查以及配置写入冲突检查仍然适用。避免在更新期间编辑配置；如果稍后的编辑导致启动失败，请更正它或在重新启动之前运行 `openclaw doctor`。拒绝所选配置的候选者仍然无法通过验证。

验证失败不会影响服务网关。如果停止托管服务将其卸载，然后在激活之前失败，则 OpenClaw 在重新检查服务所有权后尝试恢复已验证的原始运行时。激活后，当数据库架构未更改且配置文件仍与候选者的激活 Doctor 输出匹配时，失败的验证可以 [ 恢复之前的包 ](/cli/update/how-updates-run#validation-and-activation)。保护迁移状态和历史；仅替换代码无法撤消迁移。即使修复成功，原始失败的更新在代理完成后仍会以非零值存在。

在 Linux 上，systemd 可以在更新程序停止后卸载不活动的单元。拥有的更新程序在重新检查准入时重新加载该单元的元数据，保留原始管理器和服务身份。这不会启动服务或重写其定义。后来的拒绝仍然使用记录的停止来恢复之前的网关；已停止的服务仍保持停止状态。

If service inspection times out, repair names the stalled probe or inspection
phase. An unavailable manager does not mean the Gateway was started manually.
Repair reports any verified Gateway owner and known service definition, leaves
that definition unchanged, and keeps Doctor and plugin maintenance pending when
the Gateway still owns the state. Stop the managed Gateway with
`openclaw gateway stop --force` (or `systemctl --user stop openclaw-gateway` for the default
systemd user service), then run `openclaw update repair` again. Keep the same
profile and state-directory overrides for both commands.

Run `openclaw update repair` from a terminal outside the Gateway process tree,
not through the Gateway agent's exec tool: stopping that service would kill the
repair command. A refused repair keeps its managed-service reason (for example,
`inside-gateway-process-tree`) in update history, failure reports, and
`openclaw update status --json`. Update-failure notices remind the agent that
stop-requiring repair needs an external terminal. The refusal still exits nonzero;
it does not mean Doctor attempted a repair or stopped the Gateway.

在 macOS 上，失败的 LaunchAgent 状态探测将记录为失败的恢复尝试及其原因。 OpenClaw 保持服务定义不变并打印 `LaunchAgent state could not be inspected`。在重试恢复之前，运行 `openclaw gateway status --deep` 检查服务。

An already-current installation can still need plugin maintenance. If the update
parks its Gateway for Doctor and a maintenance step is refused, recovery uses
the current run's latest stop and restarts the installed package after Doctor's
writers settle. It records the observed recovery outcome while preserving the
failed update result. Earlier runs' stop receipts never authorize that restart;
operator-stopped services and explicit data-risk refusals remain stopped.
After finalization, `openclaw update repair` starts and verifies a managed Gateway
whose pending stop is recorded by the update. A Gateway stopped by the operator
stays stopped. If recovery is refused or fails, repair names the reason and
`openclaw gateway start` as the manual next step after resolving it; a successful
automatic restart does not emit that warning. A recorded data risk is verified
first; see [Recorded data risk](#recorded-data-risk).
If finalization succeeds but the service is absent or its ownership cannot be
verified, repair completes with manual-start guidance instead of failing the
completed maintenance. Interrupted handoff recovery checks the pending stop
before recovery and again before starting the service, preserving a later
operator stop. If post-core repair migrates state and then fails, the verified
installed runtime records the terminal failure rather than the staged old writer.
Normal Doctor exits do not require a separate process-settlement receipt. On
Windows, recovery restores the suspended Scheduled Task before restarting the
Gateway, while preserving the failed Doctor check IDs in the update report.
This recovery behavior requires the installed updater to contain the fix.

激活成功后，如果无法读取或发布更新报告，则更新的安装会保留在原处。报告失败不会触发包回滚。当所需的最终确定无法完成时，该命令仍以非零值退出；在所属更新程序退出后遵循其恢复指南。如果更新历史记录已成功记录，则稍后的结果发布错误将是一个警告，并且该命令将成功退出而不提供恢复。

当配置的频道帐户保持停止或抑制状态（包括默认帐户以外的帐户）时，修复会发出警告。运行 `openclaw health --json` 来检查它们。这些警告不会使经过验证的网关恢复失败、启动已停止的通道或禁用崩溃循环断路器。

激活医生在其自己的实时维护范围内重新检查聊天请求者的权限。这使得它可以在状态数据库离线修复时读取授权策略，而无需授予对不相关操作的访问权限。即使较旧的更新程序启动了 Doctor，候选者也会提供此修复。

具有数据库回滚支持的 Git 更新程序在激活 Doctor 之前对已停止安装的数据库进行快照。如果 Doctor 失败，经过验证的快照会在恢复之前的源、运行时、配置和托管网关之前恢复迁移前的状态。 Doctor 根据该备份记录其已承认和已解决的数据库代，因此其自身的迁移不会阻止回滚。稍后的操作员或运行时写入可防止破坏性恢复：更新程序会保留它们，重新启动并验证迁移安装上的网关，并使用下一个 Doctor 命令报告拒绝情况。失去所有权仍然可以防止未经授权的影响并保留恢复工件。此回滚支持属于已安装的更新程序；新候选者无法将其添加到已运行的旧更新程序中。

试运行和被初始参数、外部主管、状态存储所有权、切换身份或不可变配置检查拒绝的命令不会收集诊断信息或启动代理。一旦这些检查通过，失败的元数据、架构、运行时和托管服务检查将使用上述失败操作，即使安装被阻止也是如此。这包括无法安全停止其父网关进程的更新。诊断会保留这种拒绝：它不会停止网关、重试更新或绕过安全检查。请参阅 [ 更新故障排除](/install/update-troubleshooting)。

### <a id="original-state-captures"></a> 原始状态捕获

At a fresh direct CLI update's first state change, the installed updater attempts to
retain the original config, its includes, local databases, and declared plugin
migration resources. For a real update that point is activation, or a handoff of the
update to the running Gateway. An already-current core copies only when it repairs
something: before a legacy config repair, before writing a changed update channel,
before handing post-core work to a fresh process, or before the fresh Doctor that follows
a changed plugin. An already-current update that changes none of these, and an update
refused before it changes anything, copy nothing. A profile without a state database yet
records that absence before its first update writes history. The capture stays beside the selected state directory in
`<state-directory>.update-captures/<run-id>`. Doctor continuations keep the same
capture; they do not replace it with already migrated state. State-directory
relocation leaves its original location and recorded paths intact.
Each database copy is one coherent SQLite image, so a Gateway that keeps committing
during capture, as its owner lease does every 30 seconds, leaves the copy valid.
Continuation verifies the recorded live updater's process identity and ancestry;
unreadable supervisors above that updater do not prevent its Doctor from reusing the capture.
If ancestry cannot be verified through the live updater, Doctor defers maintenance
with a warning and directs you to `openclaw update repair`. A verified update
stays installed; this process-inspection failure does not trigger rollback.
Inherited control-plane and managed-helper runs retain their existing capture
behavior. Standalone `doctor --fix` preserves a separate pre-repair copy; that
copy does not replace an earlier update's originals. Before allocating another
standalone copy, Doctor can reuse its newest sealed standalone capture after
verifying every retained file and comparing the complete current config/includes,
database ownership and discovery, declared plugin resources, directory contents,
links, missing paths, permissions, and file digests. It first compares the recorded
kinds, permissions and sizes with the current files, then every SQLite page after the
first with the retained image (except FULL auto-vacuum databases, whose image may differ
there). A difference, such as rows the Gateway wrote since the capture, skips that
verification and takes a fresh capture directly. Timestamps alone never prove
that the source is unchanged. SQLite reuse requires exact consolidated bytes and
no nonempty WAL or rollback journal. Doctor uses the same private snapshot producer
as fresh capture and compares each image's complete digest, including normalized
WAL-mode headers; it never ignores header fields or compares only rows. The temporary
images are removed after comparison. PostgreSQL, unknown plugin coverage, incomplete
inventories, and failed comparisons fall back to the existing fresh-capture path.
Large payloads are streamed with a size-aware comparison allowance; an exhausted
comparison budget is not an update failure. `--full-integrity-check` takes a fresh
capture rather than substituting prior integrity evidence.

The capture boundary still precedes repair discovery. A run with no reported
repairs can still create a capture, because discovery and repair bookkeeping can
change persisted state. When a fresh copy is needed, standalone `doctor --fix`
snapshots databases under its own maintenance custody with a single isolated backup worker.
Shared database families larger than 64 MiB keep discovery copies in an isolated process
so a slow copy does not block Doctor's main thread from processing cancellation.
Standalone Doctor keeps only its newest sealed capture, whatever its age. Each
successful standalone `doctor --fix` capture retires older eligible copies and names
each removal in the debug log (`openclaw --log-level debug doctor --fix`). Manual
recovery from an earlier Doctor repair can therefore start only from that newest copy.
Incomplete captures, active recovery references, and real update captures stay protected;
unreadable role or recovery records also prevent retirement. Take a verified backup
when you need a long-term copy. Review and retire superseded captures with
[`openclaw update cleanup`](#update-cleanup).

If a fresh standalone capture fails before publishing its final manifest, Doctor
removes that attempt's incomplete copy after owned work settles, while it retains
live maintenance custody. Existing sealed copies and attempts with uncertain work,
publication, or ownership remain protected.

在拒绝本机无替换重命名的 Linux 文件系统上，fs-safe 使用独占硬链接发布，然后在本机 `auto` 模式下删除源代码。现有的捕获永远不会被覆盖；本机 `require` 模式仍然拒绝不支持的发布。如果发布因两个名字都存在而停止，OpenClaw 会将捕获保留为不完整的证据。即使 `manifest.json` 包含完整的 JSON，剩余的 `manifest.json.partial` 也会防止重复使用或自动报废。保留两个名字以供人工检查；他们的存在并不授权恢复。

These captures are evidence for manual recovery. A verified database image may be
older than its live source by the time the capture is sealed; later writes do not
invalidate those chosen bytes or authorize restoring them over current data.
The backup's existing database warnings remain available when a stable source
generation could not be recorded. Unsafe source acquisition or file changes during
copying can still leave a capture incomplete. Capture is best effort: when it fails,
the update reports **NO ORIGINAL-STATE SNAPSHOT** in its warning, retains the
warning in JSON and the update run record, names the step and source paths that
failed, and proceeds.
If measured free space is insufficient, the warning explicitly says **this update
has no original-state snapshot to restore from**, with needed and available bytes.
The same warning is retained in JSON and the update run record. The update does
not delete older copies to make room and does not fail solely because this
optional capture could not be made.
Database rollback uses the pre-migration snapshots the update takes after the
Gateway stops, described in
[Recovery limits](/cli/update/how-updates-run#recovery-limits).
The set is not an atomic snapshot across active stores. Missing,
unreadable, or incomplete captures do not establish a safe
rollback point. The updater process keeps optional debug-proxy persistence
disabled because its update history can use an older database schema. Doctor
can resume capture after preserving the originals and admitting the repaired
schema. A successful update that skips Doctor can therefore leave local HTTP
tracing disabled for that invocation.
Direct updates, including `--dry-run`, report this limitation when debug capture
is enabled.

Use `openclaw update status --json` to inspect retained evidence. Runtime rollback
does not prove that an earlier original capture was restored. Status reports that
capture as restored only when the restoration evidence identifies its manifest.
Standalone Doctor copies appear as `manual`; their presence does not record a
successful or failed repair. An unfinished capture appears as `incomplete`
alongside valid captures, with its directory and no sealed manifest reference.
Discovery recognizes capture directories by their `.openclaw-private-update-capture`
marker; unrelated files and unmarked directories do not hide retained captures.
Keep current data and inspect the originals before attempting restoration.
Older installed updaters may not preserve or forward an original capture; a
newer Doctor reports that limitation instead of treating current bytes as the
pre-update state. If capture discovery cannot verify an older driver's history,
Doctor warns and continues repairs under its existing maintenance and update
ownership. Required migration backups still apply.
Take a [verified backup](/install/updating/rollback-and-recovery#before-updating-create-a-verified-backup)
before an upgrade when you need a complete recovery copy.

#### <a id="inspect-migration-preservation"></a> 检查迁移保存

当原始状态和迁移后状态都已密封恢复捕获时，无需打开实时数据库即可对它们进行比较：

```bash
openclaw database verify-preservation /path/to/original/manifest.json /path/to/candidate/manifest.json \
  --original-sha256 <recorded-original-manifest-sha256> \
  --candidate-sha256 <candidate-manifest-sha256> --json
```

使用迁移前记录的原始摘要。该命令验证每个捕获的清单和有效负载哈希，然后从原始清单中导出版本化的语义见证。新的捕捉不能取代原始参考。保留的捕获必须保留在其记录位置。

第一个投影支持代理模式 24 和 25、当前共享状态模式以及未更改的声明插件 SQLite 存储。 24 到 25 的转变允许迁移所有者的验证队列、规范收据和模式元数据更改；会话生成、保留的转录字节、快照和插件行必须保留。包括保留的架构对象、行标识、SQLite 应用程序 ID 和文件模式。其他转换因不受支持而失败。共享注册表版本和观察字段只能在验证其内容和目标模式后刷新那些确切的代理存储；注册身份和不相关的行保持准确。记录的文件符号链接是从密封清单中解析的。现有的捕获格式不保留外部父目录别名映射；检查拒绝这些绑定，而不是根据当今的文件系统进行猜测。受保护的文件保持字节精确。未改变的缺失资源和分类历史间隙产生`preserved-with-warnings`；已更改或不可读的证据存在非零值。

这是显式冷检查，每个数据库最多 4096 个资源和 512 个表。它流式传输所有保留的行，并且可能需要时间进行大型捕获。它不会创建新的备份或见证存储，也不会授权迁移、回滚、启动或激活。更新保留现有的安全门；自动迁移接受是一个单独的集成。

### Interrupted during an update

A signal such as Ctrl-C or `SIGTERM` during `activating`, `restarting` or
`verifying` stops the updater's forward work right away, including its readiness
wait. The updater then recovers and reports the interruption before it exits. An
update that has not finished activating rolls back and restarts the previous
Gateway; a Gateway that already came up on the new version stays running.

If the updater itself is killed, `openclaw update repair` restarts the Gateway the
update stopped. It may first report that state is undergoing offline maintenance
while a surviving Doctor process finishes; retry when that process exits. Run
`openclaw update status`, then `openclaw update repair` for any recovery that
remains pending.

The next `openclaw update` settles the plugin recovery a killed command-line
update reserved, and continues without a repair. On a source checkout this
needs the checkout unchanged since that update installed its build: the same
commit, no local changes, and the same build. When the killed update had
replaced the installed version without confirming it, had begun rolling back on
it, or left the Gateway stopped, the update first finishes that version the way
`openclaw update repair` does: Doctor, plugin convergence, and a Gateway restart.
That work is recorded on its own repair run, and the update's history names it.
A stopped Gateway is restarted only when the update would restart it anyway.
The update refuses and names the command to run, in most cases
`openclaw update repair`, when the update ran with `--no-restart` and the
Gateway is still stopped, when finishing the installed version fails, when the
Gateway started that update, when an update may still be running, or when the
update lease store no longer holds that update's lease. A source checkout also
refuses when the build that update installed has the same version and build ID
as the build it replaced. After a restart cleared that store, the update still
settles the recovery on Linux and macOS hosts when the killed update recorded
that it ran in an earlier boot of the same machine. Windows, containers, and
updates killed while running an older version keep the refusal. See
[how updates run](/cli/update/how-updates-run#replacing-the-package-directory).

### Agent schema markers disagree

`Agent schema markers disagree for <path>` means the agent database's SQLite
`user_version` and its ownership metadata's `schema_version` disagree. OpenClaw
refuses migration because neither marker alone proves which data conversions ran.
`openclaw doctor --fix` cannot safely reconcile this state.

Do not edit either marker by hand to bypass the refusal.

1. Stop the Gateway through its service owner. Preserve the whole state directory,
   including the database at the reported path and its SQLite sidecars (`-wal`,
   `-shm`, and `-journal`, if present); keep the original files untouched.
2. If you have a verified backup from before the disagreement, restore it into a
   fresh directory:

   ```bash
   openclaw backup restore <archive.tar.gz> --target <fresh-directory>
   ```

   Follow [Restore a full archive](/install/backups#restore-a-full-archive)
   before activating the restored state. Restoring an older backup does not
   preserve changes made after that backup.

3. Without a verified backup, [get support](/help/support). Collect the reported
   database path, the full refusal text, and the output (or failure) of
   `openclaw status --json` using the same profile and state/config overrides.
   Keep the database file untouched for recovery; do not upload it publicly.
   Review status output for private details before sharing it.

### Interrupted state restore

Update commands, including `update repair`, refuse with
`Interrupted shared-database publication left <path>` when a
`.openclaw-restore-<id>-<n>` directory sits beside the shared state database. A
state restore moved the original database into that directory and stopped before
publishing its replacement, so the directory may hold the only copy of your
original state. OpenClaw does not resume or finish this restore automatically,
and every update command stays read-only so nothing replaces or retires that copy.

Do not delete, rename, or move the directory. To continue:

1. Stop the Gateway through its service owner and copy the whole state directory,
   including the `.openclaw-restore-*` directory, to a safe location.
2. If you have a verified backup, restore it into a fresh directory with
   `openclaw backup restore <archive.tar.gz> --target <fresh-directory>` and
   activate it as described in [Restore a full archive](/install/backups#restore-a-full-archive).
3. Without a verified backup, keep the copy and [get support](/help/support).
   Include the refusal text and a listing of the directory, not database contents.

### <a id="retained-updater-runtime"></a> 保留更新程序运行时

An update can retain its running code in an `openclaw-update-runtime-*` directory
beside the installation or in the system temporary directory. The updater settles
its workers after success, failure, an exception, or `SIGINT`/`SIGTERM`, including
failures while reporting the outcome. Complete projections record
`Runtime retained at <path>: <reason>` for the next eligible update or Doctor
cleanup, so recursive deletion does not delay command exit. Each runtime records
the update process that created it in `owner.json`; cleanup removes the runtime
once that process has exited and no running process points into the directory
([Doctor checks](/cli/doctor/checks)). On a prepared-release install,
`openclaw update` runs this cleanup in its own process before the update starts, and its
outcome never changes the update's. With a `--timeout` under 20 minutes it skips the
cleanup, because the process census cannot be interrupted. The Gateway's `update.run` and automatic updates do
not run it: the process census would block the serving Gateway, and for a runtime without
`owner.json` it cannot tell the requesting `openclaw update` from an older updater still
using it. Inside a container, cleanup keeps runtimes and says so, because host processes
are not visible. Updaters through 2026.11.10 write no `owner.json`. Their runtime holds
exactly `retained-files.json`, `tree/` and `update-native-gate.mjs`, and the file list
starts with the retained `package.json`. Cleanup recognizes it by that projected
OpenClaw package, also after the installation moved to a new path (a pnpm global install
directory or a Git release folder), and removes it under the same process checks. Without a
recorded creator, any running OpenClaw command that could be an updater keeps it. A
directory with this name that matches neither shape is kept and reported as not matching a
runtime an OpenClaw updater created; OpenClaw never deletes it. Run
`openclaw doctor --fix` before uninstalling; manual removal on Windows needs the
extended-length path prefix ([Uninstall](/install/uninstall#remove-the-cli)). Incomplete preparation
keeps immediate best-effort cleanup. Unsettled workers retain their runtime with
the failure reason. A cleanup warning does not replace the original update
outcome. An earlier nonzero exit remains nonzero while workers are draining.
Mutation and recovery owners must still drain; their failures produce a nonzero
exit even if the printed command result was successful.

保留副本插件清单和由插件安全检查检查的文件，因此保留更新程序不会使签出的插件无法通过硬链接验证。其他运行时文件在受支持时仍保持硬链接。

当容器或文件系统拒绝文件克隆时，使用 `@openclaw/fs-safe` 0.23.1 或更高版本的更新程序依赖其受保护的字节复制回退。本机文件系统保护、源身份检查、文件模式、快照验证和 SQLite 字节复制空间准入保持活动状态。 Genuine I/O errors still fail the copy.这包括其 seccomp 策略拒绝 `FICLONE` ioctl 的 Proxmox LXC 容器；对于使用此依赖项的更新程序来说，无需更改该策略。不要全局禁用本机文件系统支持以绕过克隆：医生的状态迁移需要本机保护措施。

当安装的更新程序支持时，这些生命周期和复制更改将适用；安装较新的候选程序无法更改已经运行的更新程序。对于受影响容器中 2026.9.7 的第一跳，请使用 npm 手动安装包含此修复的版本。随后的 `openclaw update` 运行会继承已安装更新程序的 fs 安全依赖项的回退。

在 Windows 上，激活前的中断仍然允许承认的恢复所有者在挂起的任务操作解决后恢复任务自动启动。取消围栏新的更新工作；恢复仍然需要原始实时安装所有者和经过验证的任务所有权。该更新程序退出后，从原始签出运行较新的 `openclaw doctor --fix` 以找到其同级运行时目录。 Doctor 还会检查已知的临时目录，包括托管服务的 `TMPDIR`、`TMP` 和 `TEMP`。相对服务路径需要其记录的绝对工作目录。在同一商店内进行版本化包根更改后，旧版 pnpm 投影仍然可识别；查找仅限于 4,096 个直接预计存储条目。公认的运行时间预测是一次性的；当没有工人仍在使用它们时，医生会将它们移除。如果无法验证所有权或进程活跃性，Doctor 会保留目录并报告原因。

## <a id="candidate-doctor-stack-overflow"></a> 候选医生堆栈溢出

Chat-triggered updates to 2026.9.6 can fail with `authority-check-failed: Maximum
call stack size exceeded`, sometimes preceded by `Update history reconciliation
could not complete`. This is a candidate Doctor authority-check defect; it can
happen on the first update, without migrated state or earlier failed runs.
The corrective candidate can run through the installed updater with retained
history intact. Running the older installation's standalone Doctor cannot fix
code in the candidate package.

不支持重置保留的更新历史记录的命令。 `update repair`完成中断定稿，`update cleanup`废弃符合条件的恢复原件；两者都不会清除运行分类帐。保留历史记录和备份而不是删除数据库行来解决此故障。

## <a id="docker-image-layer-package-updates"></a> Docker 镜像层包更新

Docker OverlayFS 可以拒绝移动安装在具有 `EXDEV` 的映像层中的 npm 软件包，即使该软件包及其备份位于同一安装上也是如此。具有副本回退功能的更新者会立即保留并验证独立副本，记录其身份以进行恢复，并在发布候选版本之前删除原始副本。不匹配的副本会使原始包装完好无损。在确认激活之前，已验证的副本仍可用于回滚。

来自 **2026.9.7 或 2026.9.8** 的第一个更新仍然需要手动安装跃点：那些已安装的更新程序运行自己的发布代码，因此候选者无法提供此后备。首选使用所需的 OpenClaw 版本重建 Docker 映像。对于容器内更换，请遵循 [ 手动更新预防措施](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)，包括经过验证的备份并停止托管网关，然后运行 ​​`npm install -g openclaw@<version>`。在通过服务管理器重新启动之前，从新安装中运行 Doctor 和 `openclaw update repair`（如果需要）。

## `update repair`

If the managed update helper is still alive after its updater dies, it recovers
the Gateway automatically when either the helper or the updater stopped it.
Both the helper and `update repair` use the same unfinished-stop evidence from
update history: the helper's stop step, or a recorded managed handoff followed
by the updater's activation phase while the Gateway is currently stopped. Target
selection may record a package-manager method without losing the handoff evidence.
It restores a verified original installation
when activation never started, or completes an interrupted package publication
and runs post-core repair before restarting the verified candidate. Post-core
repair first settles a plugin cohort that the killed updater reserved for the
same update; a restored original runtime settles it the same way before its
Gateway restarts. Its private
staged runtime survives a missing installed package and records a terminal result
in `openclaw update status`. This requires the helper that started the update to
contain the recovery fix. `update repair` remains the backstop if the helper also
dies, such as after a reboot or a process-group kill. After finalization, repair
starts and verifies a Gateway that the update left stopped. A later recorded
start, running observation, completed managed restart, or settled run retires
that stop intent, so a subsequent operator stop stays stopped. Lost ownership or
failed identity checks still require operator attention; inspect
`openclaw update status` and `openclaw gateway status --deep` before restarting.
Repair verifies a recorded data risk before it acts on it, as described below.

If state ownership or a maintenance lock is held, repair refuses before that
maintenance and reports `Stop the Gateway first (openclaw gateway stop --force)`.
Stop the Gateway for the same profile/state directory before retrying; `--force`
is required when the command runs from a non-interactive shell.

### Recorded data risk

An update records a data-at-risk mark (for example `rollback-state-unverified` or
`state-migrated-no-rollback`) when a step fails after it may have changed state.
Many such marks come from a failed read or timeout rather than evidence of damage,
and published updaters, including 2026.10.33 and 2026.11.5, keep writing them.
The update's report says the mark has not been verified, states whether the
Gateway was running or stopped and which version is installed, and names
`openclaw update repair`.

When recent update history carries a mark that no repair has verified, repair
finishes Doctor and plugin maintenance, then checks the state on disk against the
installed version before it touches the Gateway. This covers the update that
stopped the Gateway and a marked update that never stopped it, such as a refusal
before any change. The check is read-only and runs beside a live Gateway without
copying a database:

- the shared and agent database schemas are not newer than the installed version
  supports
- no database is behind the installed version, so no migration is unfinished
- no interrupted state restore directory and no unfinished update recovery remain

If the state is consistent, repair prints
`Update <run> recorded data at risk (<mark>); verification found ... so that mark is resolved.`,
records the step `finalize:data-at-risk-verified:<run>` on its own run, and then
starts and verifies a Gateway the marked update stopped, or verifies one that is
already running. The original run keeps its recorded mark; the repair step is what
resolves it, and later repairs do not check it again. The managed update helper
reads the same step before it restarts a Gateway after an interrupted update.

The next plain `openclaw update`, including an automatic update and one that finds
the installation already current, runs the same check before it creates its own run.
Consistent state prints the same `... so that mark is resolved.` line, records the
same step on the new run, and the update continues; you do not need to run repair
first. A database newer than the installed version, or one that cannot be read, is
reported as a warning and the update continues, because the update's own schema
checks still guard activation and updating is the fix for newer state. Any other
finding refuses the update before it changes anything and records the finding on the
refused run.

An `active-mutation` mark records Doctor processes that may still have been
writing, which a schema check cannot rule out. Repair, and an update whose
finalization runs Doctor maintenance, check it only after that maintenance has held
exclusive ownership of the state, so no earlier writer can still be active. Before
that point the mark is reported as a warning, not resolved.

Before anything else, the check looks for `<database>.migrated-<run>` files that
the marked update's database rollback left beside the shared database and every
registered agent database. If the agent database registry cannot be read, those
files cannot be ruled out. Both the next update and repair then refuse instead of
continuing, name `openclaw triage`, and keep any other finding beside that one.

A rollback that completed keeps the displaced `<database>.migrated-<run>` files
for manual recovery. Those files do not count against that run's mark. If a
mark is still refused after repair's Doctor maintenance has run, repair exits
nonzero, leaves the interrupted update open, and the next repair checks it again.

If the state is inconsistent or cannot be read, repair leaves the Gateway and
state as they were and reports the finding and the Gateway's current state. Both
repair and a refused update name `openclaw triage` first, which opens a coding agent
with the facts recorded on the run, and then the manual next step:

| Finding                                                 | Manual next step                                                                  |
| ------------------------------------------------------- | --------------------------------------------------------------------------------- |
| A database is newer than the installed version supports | `openclaw update` to a version that supports it, or restore the pre-update backup |
| A database is behind the installed version              | `openclaw doctor --fix` to finish the migration                                   |
| An earlier update's state recovery is unfinished        | `openclaw update status` for that recovery's next step                            |
| An interrupted state restore directory exists           | Keep it and follow [Interrupted state restore](#interrupted-state-restore)        |
| A database could not be read                            | Retry `openclaw update repair` once the named reason is cleared                   |

当较旧的包日志保持挂起并且当前的 CLI 无法解决它时，修复会使用原始恢复命令退出非零。在该记录保留期间，它不会报告成功修复或继续更新后维护。

After an interrupted npm-to-Git update, the package directory can be a link to
the new checkout while plugin recovery still names the original package path.
Run `openclaw update repair` with a CLI containing this fix and the same state
and configuration paths. Repair claims both the original package path and the
checkout before settling that recovery. A changed link or occupied path keeps
recovery intact; this path does not reclaim cancelled update custody through
the link.

For retained package contents, recovery ignores group/other permission drift
while verifying the package. It clears group/other write access, including
POSIX ACL write masks, but preserves read/execute access so a non-root service
can still run a root-owned global npm installation after rollback. Private
activation anchors, controls, helpers, and journals remain owner-only.
File contents, ownership, identity, owner permissions, and symlink targets must
still match. If the filesystem prevents tightening permissions, recovery warns
and continues with the verified package. Older fingerprints that included public
package permissions still match those original permissions; recovery preserves
them so the same receipt remains valid on the next run.

For a record written by the published 2026.9.8 package recovery helper, repair
can settle an aborted operation after rollback or finish publication into a
missing installation when ctime or link-count drift invalidates the previous
package's historical seal. It requires the recorded directory identity and package version,
verifies launchers, and records: `legacy package record settled by identity and
version; content could not be re-verified`. The original journal, helper, and
remaining package evidence are preserved. This accepts unverified contents of
reinstallable legacy package code; records written by current versions retain
their existing verification rules. Use a CLI containing this fix: the original sealed helper
cannot acquire newer recovery behavior.

较旧的更新者在发布之前拒绝更新后，可以将包激活保留在 `prepared` 处。从包含此修复程序的安装中运行 `openclaw update repair`。修复验证原始包和启动器是否未更改，中止未使用的准备工作，并废弃其恢复工件，以便下一次更新可以继续。它不会公布已上演的候选人。活动更新程序、更改的程序包或启动程序或未完成的状态恢复会保留其现有的恢复检查。候选者无法修补已经运行的旧更新程序；如果安装的 CLI 缺少此修复，请使用下面的手动安装步骤。

对于在外部写入后滞留在 `publishing` 的发布，当已安装的构建信息报告确切的候选版本、包自己的 dist 内容清单中的每个文件仍然匹配并且没有更新者拥有该安装时，修复可以将其关闭为 `publication-settled-external-change`。即使旧的租赁商店已被移除或更换，修复也会使用新的执行者所有权。它永远不会执行旧的助手；更改或丢失的辅助字节以及替换的保留目录不需要作为实时候选者的证明。根 `package.json` 必须使用名称 `openclaw`、候选版本进行解析，并输入 `module`；每个 `main`、`exports` 和 `bin` 目标必须解析为包中的文件。必须对 `dist/` 内的目标进行盘点；检查 `openclaw.mjs` 等顶级目标的分辨率，而不进行内容验证。 `dist/` 下的额外 `package.json` 文件拒绝结算，因为它们可以更改库存代码的加载方式。 `node_modules/` 下的依赖项清单是预期的并被忽略。其他额外的 dist 文件仍然是警告。在重试之前将任何已更改的清单文件恢复为其打包字节；单独工作的网关并不能免除库存故障。修复会保留以前的软件包和任何剩余的帮助程序，将已安装的软件包和启动器保留在适当的位置，并在更新历史记录中记录警告和额外路径。警告和收据将根清单标识为经过现场验证，而不是经过内容验证。密封树摘要无法识别旧的每个文件元数据差异。使用包含此修复程序的 CLI；原始密封助手保留其原始恢复检查。

记录结算后，修复将完整的控制日志完好无损地移动到报告的恢复证据目录中的 `control/` 中。它不再显示为活动的 `packageActivation` 状态或因不熟悉的解决原因阻止较旧的更新程序。如果报告在该移动之前停止，请从兼容的 CLI 重新运行修复。持久完成后归档失败是一个警告：证据将保留，并且不会阻止修复完成或以后的更新。保留的证据不会被删除或用作以后更新的依据。未完成的操作仍然需要兼容的恢复所有者。此行为不会向已阻止的旧 CLI 提供更新的修复实施。对于完整的 `anchor-retired` 历史记录，请使用 [ 独立帮助程序恢复 ](/install/updating#recover-a-completed-receipt-with-an-older-updater) 保留收据并解锁原始更新程序，而无需替换其安装。对于经过严格验证的重装`publishing`案例，[独立结算修复](/install/updating#recover-an-unfinished-publication-after-a-remount)也可以在不更换软件包的情况下清除旧更新程序的第一跳块。其他未完成的回收仍需要其原主人。

For a package update stranded by an older updater's launcher ownership checks,
follow the [manual update procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)
and run `openclaw update repair` from the new CLI at the same root right after
`openclaw doctor --fix`, before refreshing and starting the Gateway service.
When the installed package directory matches neither recorded generation, repair
closes the previous package operation as `superseded-by-manual-install`, warns with
its operation ID, and preserves any remaining staged files and helper beside the installation.
Changed or missing historical artifacts and archive collisions become maintenance
warnings after the durable close; they do not prevent finalization.
The original failed history entry remains intact. The pending package-recovery
gate then clears, so another update can proceed. Unfinished restoration keeps
its original recovery checks; missing packages, active update owners, and pending
database or configuration restoration still require their existing recovery path.

如果恢复报告 `managed handoff lease database identity changed`，请从包含此修复的 CLI 运行 `openclaw update repair`。修复获取当前租赁数据库的新更新所有权。仍在安装的已发布候选者必须通过上述验证才能关闭其操作。未受影响的过时版本可以作为 `recovery-lease-identity-changed` 关闭。它会使用旧操作 ID 和保留的工件路径发出警告，将已安装的软件包和启动器保留在适当的位置，并清除下一次更新的软件包准入。原始帮助程序无法针对替换的租用数据库进行恢复。匹配的租赁身份保留原始恢复检查；另一个实时更新所有者仍然阻止结算。不会删除任何恢复工件。较旧安装的 CLI 无法从尚未上演的候选版本获得此修复；使用上面的手动安装步骤。

当记录的切换租用数据库丢失时（例如，在重新启动后清除临时文件系统），相同的修复会处理 `ENOENT`。其存储所有者重新创建租赁数据库，并且修复在关闭未触及的过时准备（如 `recovery-lease-missing`）之前获取新的更新所有权。现在由另一个本地用户拥有的记录租赁目录也被视为丢失。修复获取当前用户的私有临时目录的所有权，而无需读取、创建或更改其他用户目录中的文件。新的托管更新租约始终使用每用户临时根目录，因此它们的位置不取决于谁首先创建共享 `/tmp/openclaw` 目录。丢失或更改的租约决不允许丢弃未完成的回滚。安装的软件包、启动器和保留的恢复证据保留相同的保护。然后通过 Doctor 和插件融合继续修复；仅当其迁移所有者完成所需的工作时，插件 data/settings 警告才会清除。其余警告指定下一个修复操作。

在核心包已经更改，但后续修复工作未能顺利完成后，重新运行更新收尾流程。这是受支持的恢复路径：当 `openclaw update` 已安装新核心包，但核心包后的插件同步、受管 npm 插件元数据、注册表刷新或 doctor 修复未能收敛时，可使用此命令。

```bash
openclaw update repair
openclaw update repair --channel beta
openclaw update repair --json
openclaw update repair --accept-capabilities
```

An interrupted automatic triage can leave an uncertain installation handoff after
its updater and helper exit. Explicit `openclaw update repair` can reclaim that
handoff when both recorded PID/start identities are provably dead, a complete
host census finds no remaining references to its run or retained paths. Proven
death of every recorded owner permits immediate repair. Unknown or missing
owner identities retain the 45-minute grace since the lease's last activity;
a recoverable larger recorded timeout extends it. Grace expiration never
substitutes for the required process-identity and descendant checks. Gateway startup
and borrowed update processes do not reclaim these leases. The census matches
process arguments and working directories. On macOS it does not read process
environments, which some macOS releases report without a bounded end; a process
whose arguments cannot be read still leaves the census incomplete. Processes
started by the repair itself are never handoff work, so they do not block it.
The census also counts OpenClaw processes, such as a running Gateway and its
workers, unless their whole process ancestry started after the handoff's last
activity plus that grace. A Gateway started inside that window, for example
right after a [manual installation hop](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun),
keeps repair refusing with `Handoff descendants remain alive or unverified` and
its PIDs. Run `openclaw gateway stop`, rerun `openclaw update repair`, then
`openclaw gateway start`; repair does not restart a Gateway that you stopped.

When a package journal pins an existing historical lease store, repair checks
that store before settling publication, even if the current per-user store is
empty. Publication settlement and finalization reuse the admitted repair claim.
If recovery refuses, repair preserves the evidence and reports the specific
ownership, descendant, history, grace, or restoration reason. The repairing CLI
must contain this fix; an older blocked CLI cannot obtain it from a candidate.

修复还会检查手动安装跳跃后留下的遗留更新子沿袭租约，即使安装根租约不存在也是如此。失效的 PID 和不同启动标识重用的 PID 可以被回收。未绑定的血统保留指定相同的执行者和帮助者；具有该数字 ID 的不相关进程组不会使其保持活动状态。绑定子进程组仍然需要经过证明的灭绝。修复在声明安装时保留原始租赁证据，并将回收的密钥记录在更新历史记录中。当仍有多个子租约时，修复会在声明安装之前检查每个子租约的原始运行和回滚证据；一个孩子的历史记录不能授权收回另一个孩子的租约。活着的或无法检查的所有者​​仍然受到保护。在 `/proc` 可见性受限的 Linux 上，从具有进程检查权限的原始 OS 帐户重试；权限错误永远无法证明所有者已死亡。

An updater that is cancelled, for example by its activation deadline, and then
exits before releasing the installation leaves cancelled update custody (lease
version 4). `openclaw update` refuses with `Another update executor owns this
installation` and names the custody owner, lease version, and last activity.
Gateway startup and normal update admission never reclaim this custody.
Explicit `openclaw update repair` settles the whole cancelled family: the
installation root, a retained service root cancelled by the same updater, the
occupied-slot and candidate roots bound to that generation, and every child
lease beneath them. Repair requires the evidence it uses for triage handoffs:
every recorded updater, child, and command process and process group has exited;
the update run is identifiable in the selected state and has no unverified
rollback or restoration; and the host census finds no
process referencing the run, its retained paths, or any family key, including the
installation and service roots. A process that matches only because it runs from
the installation or service root, or is an OpenClaw process, does not block repair
when it and every live ancestor below the service manager started after that grace
ended: the cancelled family could not have started it. References to the run, its
retained paths, or a candidate root still block regardless of start time.
Repair then replaces the custody with
its own claim in one transaction, records the settled keys in the
`finalize:handoff-settlement` step, and releases its claim after finalization.
Package publication recovery left by the cancelled updater settles under that
claim, so it does not need fresh update admission.
A failed or deferred repair keeps the original custody record in its claim and
reports it as retained custody. A later repair resumes that claim once the
interrupted repair process has exited. Proven-dead owners need no grace; any
remaining grace counts from the cancelled custody's activity, not from the claim.

When any condition fails, or the family contains custody repair cannot inspect,
repair leaves every row unchanged and still finishes its other maintenance.
JSON output reports `status: "warning"`, a `nextAction`, and
`retainedUpdateCustody` with `key`, `owner`, `leaseVersion`, `lastActivityAt`,
and `reason`. Standalone repair exits with code **2**. Act on the reason: wait
for or stop the named processes through their owning terminal or service, retry
after the stated grace period, or complete the recorded restoration. A census
match can name an OpenClaw process on the host that may have started while the
family was active, such as a Gateway launched from the installation before the
grace ended; stop it through its service owner before retrying. An installed CLI without this repair cannot
settle cancelled custody, and its update refuses before staging a candidate.
Install a version containing this repair manually (the package hop above, or
[updating a source checkout](/install/updating/update-methods#source-checkout-servers-reference-script)),
then run `openclaw update repair` from the updated CLI.

普通的安装根更新租约并不是遗留托管，因为它没有突变协议标记。维修租赁给当前所有者的叶子；一旦其所有者和后代安顿下来，正常的更新准入可以收回它。

原始运行必须可以从其保留的帮助程序、更新历史记录或世代限制的修复元数据中识别出来，并且在选定的状态数据库中可读。修复需要该记录来检查回滚和恢复证据。使用与失败更新相同的配置文件和状态覆盖；修复不会用租赁所有者 ID 来代替缺失的运行。

拒绝指明流程、检查间隙或剩余宽限期。通过其所属的终端或服务停止指定的工作，然后重试；不要删除租赁数据库。修复在其普查中保留不可读的帮助程序路径，而不是假设他们的工作已停止。

在 Windows 上，以启动更新的同一 Windows 帐户运行修复并保留其配置文件和状态覆盖。新的切换会在更新历史记录中记录启动帐户的 SID。当 SID 匹配时，完全拒绝访问的进程不能成为切换的子进程，这永远不会提升其子进程；不相关的受保护进程不会阻止修复。积极的进程祖先或保留的工件引用仍然会阻碍修复。没有记录 SID 的旧交接，或者来自不同或未经验证的帐户的修复，保留对不可读进程的保守拒绝。

当未记录回滚步骤时，修复将使用普通的当前安装完成，并在释放所有权之前在更新历史记录中记录移交结算。它保留了保留的工件，并且不会发明所有者死亡时间或之前的网关状态。未解决的状态恢复保留其现有的恢复保障措施。失败的修复保留其原始证据，绑定到新的租赁生成，以供以后的显式修复。每次修复尝试在开始完成工作之前都会记录其自己的运行，因此稍后的修复还会检查中断的修复尝试的后代。

未完成的包或配置回滚可以保持切换及其工件完好无损。检查 `openclaw update status --json` 并完成记录的恢复，然后重试修复。经验证已完成的回滚和结算收据允许修复，包括在没有运行网关的情况下进行安装。仅跳过回滚步骤和诊断警告并不能阻止修复。

当更新、核心后延续或修复在 Bun 下运行时，其 OpenClaw 维护子项使用相同的 Bun 可执行文件，包括新的 Doctor、配置验证、准备情况、完成和非交互式故障诊断。托管服务运行时选择取决于服务定义及其运行时引脚。

如果较旧的更新程序发布新核心，但随后报告 `update-executor-settlement-failed` 为 `Parent executor is suspended for its candidate.`，请等待该更新程序退出并从更新的安装运行 `openclaw update repair --yes --json`，保留其配置文件和 state/config 覆盖。这通过新的所有者完成了Doctor和post-core的融合。在通过服务所有者重新启动已停止的网关之前检查修复结果。更新候选程序无法更改内存中已有的旧更新程序。

When update history records that the recovered update's managed handoff stopped
the Gateway and never successfully started or verified it again, successful
standalone repair starts it through its service manager and verifies readiness.
The existing helper `service-stop` step, or a recorded managed handoff followed
by activation, provides this evidence together with current service state and
verification facts; the service merely being stopped does not. A recorded data risk
prevents startup only when verification finds the state inconsistent or cannot read
it; see [Recorded data risk](#recorded-data-risk). Successful restoration reports `restart: true` and verified health in
JSON and update history, and a startup or health failure names
`openclaw gateway status --deep`.
If startup succeeded but readiness failed, a later repair retries verification
while the Gateway is running. If it was subsequently stopped, repair leaves it
stopped and reports a warning. Repair retains successful native starts and
observations of a running service as steps in its own run history before waiting
for readiness. Failed, cancelled, or stopped readiness results cannot erase them.

When a managed Gateway was stopped by its operator without this update stop
record, repair leaves it offline and warns that you must run
`openclaw gateway start` to bring it online.
If its service definition points to a different installation, repair instead reports
the installation repair command. These maintenance warnings also appear in
`postUpdate.doctor.warnings`; otherwise successful finalization reports
`status: "warning"` and exits successfully.

| 标志                                             | 描述                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--channel <stable\|extended-stable\|beta\|dev>` | 修复前保留核心更新通道。对于扩展稳定、符合条件的官方 npm 和受信任的官方 ClawHub 插件，遵循 bare/default 或 `latest` 意图，以确切安装的核心版本为目标。在不更改配置的情况下，Git 签出时的扩展稳定修复会被拒绝。 |
| `--json`                                         | 打印可供机器读取的收尾 JSON。                                                                                                                                                                                                                                                        |
| `--timeout <seconds>`                            | 覆盖每个修复阶段的截止时间（以秒为单位）。默认值因阶段而异（见下文）。                                                                                                                                                                                                              |
| `--yes`                                          | 跳过确认提示。                                                                                                                                                                                                                                                                       |
| `--accept-capabilities`                          | 在修复插件状态时接受每个插件经过审核的功能更改。                                                                                                                                                                                                                   |
| `--no-restart`                                   | Accepted for parity; repair does not request update activation. The repair parent restores a Gateway stopped for maintenance or by the recovered update's managed handoff.                                                                                                                       |

An invalid `--channel` exits with status 1 without changing the configured channel.
With `--json`, stdout contains a JSON error object (`ok: false`, `error.type: "cli_error"`)
and stderr retains the diagnostic. You can place `--json` before or after `repair`.

未受影响、无身份的 2026.9.2-era 更新入场会在超过 24 小时后自动愈合。网关启动、`openclaw update status` 和 `openclaw status` 将该行保留为已放弃的故障，原因为 `legacy-driver-expired` 以及运行 `openclaw update` 进行重试的建议。 Control UI 在拒绝挂起的配置写入之前刷新网关的恢复分类，因此过期的孤立项不会阻止设置或提供商登录。实时更新和待定恢复仍然受到保护。此形状不需要显式修复。

`update repair` first inspects stale update history. When the installed Gateway
generation is healthy and the only remaining problem is an inactive ledger row,
repair records `failed` / `abandoned` and exits successfully without Doctor,
maintenance, or a service stop. `openclaw status` and the Control UI then report the abandoned run as reconciled, without a failure warning or retry prompt; its historical failure record remains intact. It also acknowledges a Gateway-reconciled row
once within 30 minutes of reconciliation. Later repair invocations use full
finalization, so historical recovery cannot suppress plugin convergence.
Successful repair acknowledges every outstanding abandoned run in Doctor's
latest 100 history records, regardless of age or whether a newer update exists.
The original failed outcome remains recorded, including when its target build
is unknown; Doctor stops repeating the repair instruction after acknowledgement.
Explicit recovery does not wait 30 minutes when every recorded updater process
is provably dead (its PID is gone or its process-start identity has changed).
Identityless rows and runs with an unrecorded adopter still require more than
30 minutes of inactivity. Standalone repair can also retire recorded drivers
from historical hostnames when it acquires both exclusive update executor and
SQLite state ownership. Local custody cannot establish abandonment for a shared
PostgreSQL ledger; check its recorded hosts or supervisors. SQLite repair evaluates
each run independently, retains its failed history,
and warns with the run ID, recorded hostname, and age. Age or hostname alone
never authorizes abandonment. A live driver or ownership held elsewhere still
blocks package recovery: wait for that update or stop it through its owning host
or supervisor, then retry `openclaw update repair`. Proven abandonment progress
is preserved even when another run remains unresolved.
JSON output identifies reconciled run IDs in
`reconciledRuns`, with `status: "ok"`, `mode: "repair"`, and `restart: false`.

一旦安装的版本达到或超过解析的目标，修复还会确认未受影响的软件包安装，其更新因其软件包管理器所有者未知而被拒绝。这包括旧的更新程序错误地将拒绝记录为失败的更新。最初的拒绝细节留在了历史中； Repair 无需Doctor 维护或重新启动服务即可清除故障提示。达到安装或完成的运行仍需要正常修复。

Fresh Doctor 子项使用现有的外部服务修复策略运行，因为更新程序拥有服务更改。它们保留运营商的 `OPENCLAW_SERVICE_REPAIR_POLICY=external` 选择并保留 Gateway/state 协调器和代理数据库租约检查。外部部署所有者仍然拥有停止和重新启动其网关的权利。

自动修复会完成其嵌入式代理轮次并释放该轮次的数据库和进程资源，然后要求更新所有者运行 Doctor 或更新修复。这可以防止修复代理自己的凭据写入阻止维护。其他现场代理租赁仍然阻碍修复。维护保留原始网关激活意图，包括 `--no-restart` 和有意停止。仅成功的维护命令并不能验证原始症状。

Repair invoked within the owning update can continue when its inherited run ID
and live process identity match that owner. Standalone repair records the same
continuation for its new run and passes that run ID to its Doctor children.
The repair parent uses Doctor's maintenance lifecycle to stop the owned Gateway,
then releases its database locks before running the Doctor children. The children
repair state without stopping or restarting the service. The parent restores and
verifies the same service after convergence, including when a Doctor child fails.
An operator-stopped service stays stopped. Service ownership and the invoking
run are revalidated before every native operation. A restoration failure names
the cause and the commands to inspect and restart the Gateway. Normal update
finalization continues to leave activation with its outer updater.

如果 Doctor 报告更新父级必须停止托管网关，请等待该更新退出，然后运行 ​​`openclaw gateway stop` 并从具有相同配置文件和 state/config 覆盖的独立 shell 重试 `openclaw update repair`。在 macOS 上，stop 卸载 LaunchAgent 并验证其进程是否已退出。仍然加载的服务或成功停止后仍然存在的 PID 是服务关闭失败。如果 stop 无法卸载服务，请使用在拥有用户的登录 macOS GUI 会话的拒绝中打印的确切 `launchctl bootout` 命令。

即使在很长一段时间没有活动之后，其驱动程序处于活动状态或无法检查的不相关更新仍然会阻止修复。手册 `doctor --fix` 也拒绝在更新处于活动状态时停止服务。拒绝标识所属运行、阶段、驱动程序 PID、主机、开始和最后活动时间和年龄以及观察到的活动（`alive` 或 `not observed`）。等待更新完成，或停止其主机上的指定驱动程序并在退出后重新运行 `openclaw update repair`。仅仅经过一段时间的不活动并不能授权接管实时更新程序。

显式的渠道或功能更改以及已知的不完整的核心后工作使用完全最终确定。即使网关已经协调了运行，记录的激活、重新启动、验证或完成步骤也需要收敛。修复检查较新的失败后核心历史记录以及活动行，包括故障原因为空的较旧的最终确定尝试；较旧的陈旧行无法隐藏较新更新中未完成的工作。如果有界历史检查不完整，修复也使用完全终结。在 Doctor 进入维护之前，Parent 停放其拥有的服务； Doctor 子级无法从更新父级获取服务激活。成功的完全最终确定会协调选定的陈旧行，并确认修复准入时捕获的 100 个最新历史行中未确认的放弃结果。这些结果不必是最新的运行结果或少于 30 分钟的结果；时间限制仅适用于跳过完全最终确定的情况。即使最新行符合轻量级修复的条件，其他历史结果也需要完全确定。历史上的失败及其细节仍然完好无损；确认会清除其 Doctor 修复提示，而不是其失败状态。该调用不会确认捕获的历史记录窗口之外的行和修复期间承认的新运行。收敛失败会使选定的行保持不变。如果任何选定的运行在协调之前恢复，则整个选择将被保留。完全终止 JSON 包括选择行进行恢复时的 `reconciledRuns`，列出该调用新确认的 ID，包括已经终止的废弃行。与非致命警告的成功融合也承认了这些争议。延迟维护会保留选定的历史记录和待处理的迁移义务。

For full finalization, `update repair` runs `openclaw doctor --fix`, reloads the repaired config and
install records, syncs tracked plugins for the active update channel, updates
managed npm plugin installs, repairs missing configured plugin payloads,
refreshes the plugin registry, and writes converged install-record metadata.
If plugin migrations remain deferred, finalization runs another fresh Doctor after
releasing install-record ownership, even when no plugin package changed. This lets
a corrected local plugin finish its pending confirmation in the same repair run.
Doctor preserves the plugin's configuration when compatibility checks prevent
discovery, so correcting the plugin does not require recreating its allowlist or
enabled entry.
Configured runtime plugins whose versions follow OpenClaw are checked against
the newly installed core during post-update repair, even when the updater process
started on the previous version.
It does not install a new core package or request update activation. The repair
parent restores a service it stopped for maintenance or that the recovered
update's managed handoff stopped, as described above.
Human output ends with a finalization result that distinguishes completion,
completion with warnings, and failure.

Repair JSON reports `coreUpdate: "completed"` only after required finalization,
service restoration, and recovery reconciliation finish. Nonfatal advisories
can still produce `status: "warning"` with completed core work. Deferred
maintenance or retained recovery reports `coreUpdate: "pending"`, including
when an inherited update driver requires a successful process exit.
The Mac app uses this completion fact to settle its repair receipt before
reconnecting, so advisories or a failed reconnect do not repeat completed repair
on the next launch. Failed processes and results without completion proof leave
the repair pending.

当修复找到配置的 npm 插件有效负载但无法恢复其安装记录时，它将使用活动通道或确切版本 pin 从选定的注册表源重新安装。这需要注册表访问权限；如果验证失败，修复将保留现有有效负载并且不会发布新的安装记录。注册表验证和任何所需的功能审查在修复的安装记录发布之前完成。

当捆绑插件移动到外部包时，失败的重定位会报告未安装替换有效负载并保留底层错误。使用 `openclaw update repair` 重试之前解决该错误。医生和更新修复重新安装已配置的有效负载，但缺少软件包文件或报告缺少运行时条目；空目录并不代表安装成功。清理暂存文件后，回滚将删除空的托管 npm 项目。即使源签出还包含同一插件的捆绑发现副本，Doctor 也会保留外部配套包及其安装记录。修复诊断必须识别记录的包根；损坏的 Same-ID 源副本不会触发健康受管软件包的替换。

With `--json`, stdout contains one JSON document. Doctor panels and other
diagnostics go to stderr, so stdout can be parsed directly. Plugin-only
availability, installation, or load failures appear in
`postUpdate.plugins.warnings`; finalization reports `status: "warning"` and exits
successfully when required checks pass. Doctor maintenance admission refusals
also report a warning when no data is at risk. Repair restores any service
it stopped and leaves migrations pending. A standalone `update repair` exits
with code **2** when Doctor maintenance is deferred or cancelled update custody
remains (see above); delegated finalization for
an existing update keeps exit code **0**, so an older updater can finish with
warnings. When Doctor could not run, the saved standalone run is `skipped` with
reason `doctor-maintenance-pending`, and the report leads with the next action:
stop the Gateway through its service owner (`openclaw gateway stop --force` for
the managed service), stop other OpenClaw processes using that state, then rerun
`openclaw update repair` with the same profile and state overrides. The stop
command also needs the same profile and state overrides; `--force` confirms the
intentional stop in a non-interactive shell. A standalone
repair's generic failure is recorded as `repair-failed`; specific failure codes
and failures belonging to an existing update keep their original reasons. Errors
after repair writes begin, a live or unverified Gateway, unreadable state, active migration writes, unsettled
cleanup, invalid configuration, and failed required readiness checks still exit nonzero.

如果所需的修复阶段超过其截止日期，修复将退出并显示代码 1，并且 JSON 报告 `status: "failed"` 和 `stuckPhase`。该结果在服务恢复后仍然可用，包括当网关仍在启动或恢复也失败时。 Doctor 修复成功后的启动警告不会清除修复阶段超时。

当插件在迁移所有者的当前状态下不再处于待处理状态时，记录的待迁移警告将停止出现，包括由 Doctor 子项完成后发出的警告。不相关的警告和重新引入的待决义务仍然可见；保留原始更新历史记录。

更新后或完成工作失败且其子进程稳定后，OpenClaw 使用正常启动和准备预算检查已安装的网关。如果维护未发现网关服务或侦听器，恢复会记录跳过准备情况观察，而不是等待网关出现。包和数据库恢复检查仍然适用，并且原始故障仍然被记录。更新历史记录和故障报告记录了观察到的服务版本和准备情况。 Doctor 维护开始之前的独立修复故障使用一个有界观察，因为该修复未请求网关启动。观察还涵盖前景网关。因此，失败的最终确定步骤可以报告 **verifiedserving**，同时保留其原始故障和修复指南。观察不会重新启动网关或授予维护权限。失败的检查保留其特定的诊断；仍在启动的网关会保留该结果而不是重新启动。如果命令清理仍然不确定，运行将保持打开状态并保留其恢复工件，而不是发布完成或开始另一次修复。

Doctor Repair 使用与普通 Doctor lint 相同的启用插件和默认检查选择。选择加入检查（包括托管 Codex 版本检查）在例程最终确定期间不会运行。当使用 `doctor --lint --only codex/managed-app-server` 请求时，显式候选检查仍会运行。版本检查有五秒的截止时间，在支持的情况下终止其进程组，并在后代保留管道时限制输出耗尽。超时检查不能仅仅因为其直接子项成功退出而被接受。非致命医生警告出现在 `postUpdate.doctor.warnings` 中；最终化报告 `status: "warning"` 并在没有其他步骤失败时成功退出。重新启动后，Codex 运行时就绪状态仍由其插件拥有。

最终确定（包括面向主管的 `update finalize` 命令）立即在 stderr 和更新运行分类帐中记录阶段开始和完成。预检准入、配置验证、配置备份和核心完成缓存预算可通过共享 SQLite 数据库及其 sidecar 进行扩展，并具有五分钟的启动时间和保守的磁盘吞吐量。修复医生及其封闭的收敛阶段没有自动挂钟截止日期。 Doctor 完成后，插件后配置和准备情况检查共享从现有共享和发现的代理数据库系列派生的预算，包括 WAL 增长。插件更新保留命令所有者的 20 分钟津贴；缺失插件修复保留其安装程序默认值。串行插件阶段和外部终结器进程不会添加竞争的默认截止日期。显式 `--timeout` 仍会覆盖每个阶段及其子命令。

阶段截止时间会生成退出代码 1 和 JSON 以及 `status: "failed"`、`stuckPhase`、`elapsedMs`、`error` 和现有的 `phaseTimings` 阵列。终结器取消该阶段，隔离进一步写入，并等待相同的预算来解决其工作。修复会恢复并验证在报告故障并退出之前停止的网关。服务托管获取和恢复在阶段取消之外保留自己的本地运营预算。账本记录一条警告，指出超时阶段和预算。报告停滞的更新时保留阶段诊断。

当新的 Doctor 在超时阶段运行时，`doctorOutput` 包括其 `phase`（`pre-plugin` 或 `post-plugin`）以及单独的 `stdout` 和 `stderr` 诊断。每个流报告 `receivedBytes`、`lastOutputAgeMs`（静默时为 `null`）以及上限为 256 UTF-8 字节的经过编辑的 `excerpt`。失败阶段的账本详细信息和 stderr 在退出前保留相同的摘录。每个流的捕获限制为 64 KiB；超过该上限会将文本替换为 `omitted: "capture-limit"`。不完整的私钥或编辑错误也会忽略流文本。最近的输出年龄表示输出接收；它并不能证明迁移已经进行。输出和心跳不会延长阶段期限。这些诊断并不能确定每个后代都已停止，并且不能用作回滚授权。

共享 CLI 处理器有单独的五秒截止时间。故障诊断和任何交互式恢复在十秒​​退出宽限期开始之前完成。如果终结器在该宽限后仍然处于活动状态，stderr 和分类帐会记录活动资源类型和未解决的处置程序名称，则该进程将以其记录的结果退出。保留的句柄不能无限期地保留主管的结果。两种停顿诊断还包括 `childProcesses`：最多 8 个带有 `pid`、`parentPid` 和可执行文件名称 （`command`） 的后代进程。省略参数、环境值和可执行路径。 `childProcessesTruncated` 表示省略的条目； `childProcessInspection: "unavailable"`表示无法读取进程列表。空 `command` 表示该进程的可执行文件名称不可用。检查仅在停顿后运行，并且最多向出口边界增加一秒。相故障 JSON 包括相同的字段。报告被阻止的子项时，保留这些诊断信息和阶段收据。当其子级可以在阶段预算内停止时，完成缓存刷新仍会尽力而为。超过总体截止日期的阶段仍然无法最终确定。

如果没有交互式审查或明确的 `--accept-capabilities`，则不会安装需要功能同意的插件工件。 `--yes`单独不接受能力变更，JSON模式不提示。未解决的审核会保留之前的插件有效负载，并显示在 `postUpdate.plugins.warnings` 中，结果为 `PLUGIN_CAPABILITY_CONSENT_REQUIRED`。当要求的检查通过后，`openclaw update`可以完成核心更新，并用`status: "ok"`请求网关重启； `update repair` 报告 `status: "warning"`，而不请求更新激活。两个命令都成功退出。当捆绑的插件移动到外部包或缺少配置的插件尚未安装记录时，这也适用；未安装未经审查的替代品。当可用的、启用的工件仍然安装时，自动修复可以将延迟替换报告为通知；保留的工件仍在接受有效负载验证。

如果核心包已更改，请在交互式终端中运行 `openclaw update repair` 以检查插件功能。检查更改后，自动化可以使用 `openclaw update repair --accept-capabilities`。在此调用期间，接受适用于每个工件重新计算的声明表面；它不批准未来的功能添加。

### <a id="skipped-legacy-audit-recovery"></a> 跳过旧审计恢复

在 Linux 上的本机 `auto` 模式下，fs-safe 通过发布独占硬链接，然后删除旧名称来处理拒绝无替换重命名的文件系统上的遗留审核移动。当本机助手丢失或禁用时，Doctor 会保留其单独的兼容性发布者。本机 `require` 模式拒绝不支持的移动。这会保留原始 inode，包括后来从较旧的 CLI 的打开文件描述符中追加的内容。现有目标永远不会被覆盖。 Doctor 在导入前恢复中断的链接对；备份捕获一份经过清理的副本，而不更改任何一个实时名称。

如果文件系统也拒绝硬链接，Doctor 会保留审核文件并报告可恢复的警告，其中包含受影响的文件名和针对该状态目录的命令。其他修复和更新完成工作仍在继续。恢复硬链接支持，或在将完整状态目录移动到兼容文件系统之前停止网关和所有 CLI 编写器，然后运行报告的 `openclaw doctor --fix` 命令。如果目录已移动，请更新该命令中的 `OPENCLAW_STATE_DIR`。 Doctor 从不替换文件副本：这样做可能会丢失以后的审核附加。

当旧审计原始存档发生更改而不是通过追加时，Doctor 会将其保留在其自身旁边并带有 `.quarantined-<date>-<id>` 后缀。该警告命名了隔离路径并解释了预期的仅附加增长和观察到的变化。当经过清理的同伴仍包含历史记录时，没有检查点的空原始存档也会被隔离。 Doctor 保留已清理的记录和现有的 SQLite 行，继续以后的修复，并且不会在后续运行中重复警告。隔离区不会导入更改的字节或删除存档或备份。隔离的原始存档保留在本地，并且不包括在便携式备份中；已清理的同伴和保留的 SQLite 审核历史记录均正常备份。

当原始存档没有检查点并且以不明确的空格开头，或者无法获取另一个持久的原始存档检查点时，Doctor 可以保留其他遗留审计源。这些情况会生成带有警告的 `skipped` 迁移收据。其他修复仍在继续，更新完成可能会在出现警告的情况下完成。不安全的恢复失败，例如无法恢复的中断存档，仍然会阻止 Doctor。

A checkpointed raw archive whose sanitized companion is missing also produces a
warning-bearing skip when its raw prefix still matches the checkpoint and it has
no records, or every record is already in SQLite. Doctor preserves the raw file
and checkpoint, records the skip, and continues later repairs and update
finalization. If any record is still unimported, Doctor preserves the archive and
refuses recovery. Restore the named sanitized companion from a verified backup,
then rerun `openclaw doctor --fix` against the same state directory. A truncated
or modified companion still requires reconciliation; Doctor does not recreate
missing historical bytes from checkpoint hashes.

保留报告的源、其已清理的同伴（例如，`logs/config-audit.jsonl.migrated.raw` 旁边的 `logs/config-audit.jsonl.migrated`）以及任何恢复日志或备份。在尝试恢复之前，请遵循 [ 备份指南](/install/backups)，并在请求帮助时包含警告和存档文件名。不要删除或重写存档或检查点来抑制警告。

对于留在原处的源的警告会在稍后运行 Doctor 或 `openclaw update repair` 时重复，直到存档得到解决。成功完成并不意味着该历史审计数据已导入。当原始存档不可用时，当前不支持仅清理导入：接受同伴作为恢复源需要一个明确的协调过程，以保留重复事件、保留的历史记录和检查点证据。

## `update cleanup`

Successful updates automatically attempt this same recovery retirement after their
successful outcome is durably recorded. The updater acquires the selected state's
exclusive offline ownership, or asks the running Gateway to perform retirement
under its own live ownership. It does not stop or restart the Gateway for cleanup.
This also applies to the macOS app's CLI updates and `--no-restart`; that flag does
not bypass state ownership. Gateway-owned restart completion performs the same
retirement after it records success. A failed update attempts the same retirement
after its failure is recorded when no update recovery is pending. One that never
reached repair or activation also retires its own capture.

External supervisors using `update migrate` and `update finish` attempt the same
cleanup when they finish an accepted update, after retiring their rollback journal.
The recorded migration start time keeps that update's own migration originals
protected until a later accepted update supersedes them. This includes verified
originals produced by standalone Doctor or startup migration. `update finish`
returns the cleanup summary in `diagnostics` and any cleanup warning without
changing the accepted update's outcome. Receipts without a migration start time
cannot establish this ordering and do not trigger automatic cleanup.

Once the update's Gateway health verification is recorded (service running, version
match, readiness, settled channels, and no plugin errors), that update retires its
own original-state capture and the Doctor migration originals it produced. Without that
verification, for example after `--no-restart`, the just-finished update's capture
stays until a **later successful update** supersedes it, unless that update failed
before repair or activation. To keep a downgrade path, create a
[verified backup](/install/updating/rollback-and-recovery#before-updating-create-a-verified-backup) before
updating. Identity checks are unchanged. Unfinished runs, pending
recovery, unresolved failed or rolled-back captures, orphaned/unmanifested copies,
and blocked artifacts remain. Standalone Doctor captures follow the Doctor rule:
the newest sealed capture stays and older eligible ones are retired. Historical
originals requiring additional import verification are left for manual cleanup.
When that verification is deferred, migration originals are retained together:
a historical index may reference an original in another manifest. Independently
eligible update and Doctor captures can still be retired.
There is no age-only expiration of update captures or migration originals, no
total-size cap, and no byte-budget-driven deletion.

<a id="what-automatic-cleanup-deletes" />

### What automatic cleanup deletes

Automatic cleanup deletes a file only when it can prove the updater made it: the
name and location match what the updater writes, a record links it to an update
run, and the file still matches that record. Run order, not file times, decides
what is old.

After an update is verified successful (the new version is serving and its health
check passed), cleanup deletes at once:

- the Doctor pre-migration backups that update's Doctor took
  (`<database>.pre-startup-migration-<id>.bak`). Their manifest in
  `session-sqlite-migration-runs/` records the update's run id (`updateRunId`), and
  that run's outcome releases them. The live database keeping its inode is not
  required: the updater's own rollback and the startup swap replace that file.
- the restorable pre-migration database snapshots that update took
  (`<package-backup>.databases`, or `.artifacts/<name>.databases` for Git
  checkouts), as before.
- an already-current run's own original-state capture, when that run ends.
- the same Doctor backups, `<database>.migrated-<runId>` files, and failed or
  rolled-back original-state captures of every earlier update that finished
  before the verified one started. A database rollback writes
  `<database>.migrated-<runId>.receipt.json` before it moves the migrated files
  aside; cleanup deletes only the files that receipt lists, with the recorded
  device, inode, size, and modification time, then the receipt.
- the pre-migration database snapshot directories that earlier updates kept
  (failed or rolled-back updates, and successful ones whose automatic restoration
  was unavailable), once those updates finished before the verified one started.
  The snapshot directory's name carries a transaction id, not a run id, so the
  link is the `database snapshot` location that update recorded in update
  history. Cleanup deletes only a real directory at that recorded path, under a
  name the updater gives snapshots, and only if it is still the same directory it
  listed. This reaches a snapshot under a previous install root when the update
  that took it recorded that path. Update history records the location relative
  to the home directory, or in full for a package backup outside it. Updaters
  that rebuilt a Git checkout in place kept their snapshots in the checkout's
  `.artifacts` directory, and cleanup finds those the same way. Update history
  records no usable location for a checkout outside the home directory, so
  cleanup does not find that checkout's snapshots.
- superseded original-state captures, by the rules above.

Doctor backups whose manifest predates `updateRunId` keep their previous rules: they
are removed only after Doctor marked them complete and a later successful update
superseded them; otherwise they stay and are listed.

A cleanup that ran before the update's health verification was recorded runs again
at the next cleanup point once verification lands.

Without a later verified update, cleanup decides per database, not per run: an older
backup of a database is deleted only when a newer run left a Doctor backup of that same
database whose recorded content still verifies, and only while no update recovery is
pending and no update run is unfinished. A newer run whose backup of a database is
damaged or missing stands in for nothing, and moved-aside `.migrated-<runId>` files never
stand in for an older backup (their receipt records no checksum). Backups taken by one
Doctor run are kept or deleted together. So every database with an intact backup and no
verified update after it keeps at least one intact backup. No Doctor backup or
moved-aside copy is deleted while the live database it belongs to is missing.

Cleanup never deletes:

- Doctor cron repair backups (`openclaw.sqlite.doctor-cron-*.bak`).
- backups without a manifest or receipt, including Doctor backups written before
  manifests existed and `.migrated-*` files from before receipts existed.
- a backup whose manifest names an update run with no record.
- anything a pending recovery or an unfinished update run references.
- the `.databases` snapshot the latest verified update kept because its automatic
  restoration was unavailable, and snapshots of any update after it. They wait
  for the next verified update.
- `.databases` snapshot directories that no listed update recorded with a usable
  location: cleanup reads the newest 100 updates, and only file times could order
  such a directory against a verified update. Cleanup lists those beside a recorded
  snapshot as `orphan-database-snapshot` with their size; it does not search
  other locations. Doctor reports npm snapshot directories with their size.
- files outside the state directory, the install root, and the release prefix, or
  any name the updater does not write, such as your own `openclaw.sqlite.bak`.

The update result's `recovery-artifact-cleanup` step lists what was removed with its
logical size and the total (file lengths; sparse or cloned files can release less disk
space), what was kept and why, and each file kept as
`Kept: not provably ours` with its size. To decide about those, ask your agent with
`openclaw triage`; an unmanifested backup can also be removed by stopping the Gateway
(`openclaw gateway stop`) and running
`openclaw update cleanup --include-unmanifested <path>`. A deletion that fails is a
warning on the update and never changes its outcome; the next update retries it.
The run record keeps the summary line and any warning; a cleanup that runs again after
late verification replaces them.
These rules apply when the installed updater or Gateway that finishes the update
includes them; manifests and receipts written by older builds stay protected.

`openclaw status` (including `--json`) and read-only Doctor report local recovery
copy logical bytes and counts by kind: update captures, standalone Doctor
captures, and migration originals. Recorded database snapshots count as update
captures. Each kind separates retirable, protected,
and unmanifested/orphan copies. Status uses a bounded metadata/file-size scan,
not payload hashing. An incomplete estimate reports observed bytes only;
unverified eligibility stays protected. Entry, metadata-byte, and time limits
only mark the result incomplete and never fail status, Doctor, update, or rollback.
Run `openclaw update cleanup --dry-run` for the full per-path inventory.
Logical bytes are not allocated disk blocks or a promise of reclaimed space.

Retirement is best effort. A partial removal, verification/resource limit, or
ownership refusal leaves the update successful and reports a recovery-cleanup
warning in the update output (including JSON) and, when writable, update history.
Inspect `openclaw update status` and use the manual preview below to see what
remains. Retrying cleanup never bypasses identity or dependency checks. This
behavior requires the completing updater or Gateway to include the fix; an older
running updater does not gain it merely by staging a new package.

验证升级和会话历史记录有效后，停用迁移恢复原始数据和取代的原始状态更新捕获。从预览开始，预览可以在网关处于活动状态时运行：

```bash
openclaw update cleanup --dry-run
openclaw --profile work update cleanup --dry-run --json
```

Cleanup targets the selected profile and `OPENCLAW_STATE_DIR` / `OPENCLAW_CONFIG_PATH`
overrides. It displays that state directory and does not redirect to a managed
service. Confirm the displayed directory is the installation you intend to clean.
`--dry-run` reads configuration and recovery metadata, including existing update
history for startup-migration backups, without taking a maintenance lock, loading
plugins, or creating state.
Candidate bytes still require identity verification; historical artifacts are
listed separately as requiring verification. Protected and blocked artifacts
include reason codes.
Missing originals referenced by recovery manifests appear only as one aggregate
count, without contributing recorded sizes to byte totals. Their recovery
receipts remain available to Doctor. Interrupted disposal still appears so
cleanup can finish it.

Before applying, stop the Gateway for that same profile/state directory and wait
for other SQLite maintenance commands to finish. Stop database readers too,
including watchers that repeatedly run `openclaw sessions --all-agents --json`,
and keep them stopped until cleanup exits. Cleanup tolerates timestamp changes
from read-only WAL/SHM bookkeeping, but still rejects replaced files, size changes,
and changed database, WAL, or rollback-journal contents. A reboot can give the
same volume a new device number. When the recorded device differs, cleanup accepts
the original stored beside the destination, or its interrupted `.cleanup-*` claim,
as proof of a remount: it must be on the destination's current device with its
recorded inode, modification time, and size, and the destination must keep its
recorded inode. Cleanup then restamps the device in the existing manifest without
recording a new fingerprint, so destinations written since the migration still
qualify. A destination with a different inode always keeps its originals. Without
remount proof, for example when the original is on another device, cleanup needs
independent content evidence: it can re-verify a closed destination against a
producer-verified full original or an earlier verified destination fingerprint.
That check restamps the device and records an optional `databaseIdentity.sha256`
fingerprint. Older manifests remain readable. Scoped backups and destinations with
data-bearing WAL or rollback journals cannot supply this full-image proof.
If the contents differ or proof is unavailable, cleanup retains the originals
with `destination-verification-failed` and names the device change. Run
`openclaw doctor --fix` to check current state; Doctor does not automatically
re-certify an old backup's destination identity. Preserve those originals for
manual verification. If cleanup reports `Recovery destination
database changed; preview cleanup again.`, stop those readers, preview again,
and retry. Manual cleanup requires exclusive offline state ownership and never stops
or restarts a service itself. On owner or maintenance-lock contention, cleanup
reports `Stop the Gateway first (openclaw gateway stop --force)` before any removal.

<Warning>
Cleanup permanently removes the selected rollback originals, including branches
and metadata intentionally removed by a verified repair. Doctor restore cannot
recreate them afterward. Preserve an independent backup containing them if you
need that rollback path beyond a verified or later successful update. Current SQLite history
stays in place.
</Warning>

```bash
openclaw update cleanup
openclaw update cleanup --yes --json
```

交互式确认默认为**No**。 JSON模式从不提示或授予同意；无人值守删除需要 `--yes`。同意不会覆盖所有权、文件身份或依赖性检查。适用标志（`--dry-run`、`--yes` 和 `--json`）在 `cleanup` 之前或之后工作；仅更新标志 `--channel`、`--tag`、`--timeout`、`--no-restart` 和 `--accept-capabilities` 被拒绝。

### Explicitly retire an unmanifested original

For an old `.pre-startup-migration-*.bak` original that predates manifest
registration, or an orphan update capture without a matching update run, opt in
by exact path. Repeat the option for each path; it is never a wildcard or an
automatic retention rule:

```bash
openclaw update cleanup --dry-run --include-unmanifested /path/to/state/state/openclaw.sqlite.pre-startup-migration-old.bak
openclaw update cleanup --yes --include-unmanifested /path/to/state/state/openclaw.sqlite.pre-startup-migration-old.bak
```

Review the path, size, and irreversible rollback loss in the preview. Stop the
Gateway for the selected state before applying. Opt-in does not override pending
recovery references, active databases or their WAL/SHM files, file identity,
owner custody, or symlink/hardlink checks. Paths outside known recovery locations
are refused. Unmanifested copies are never added to automatic retirement. A
filename alone does not authorize deletion; the exact path and normal consent
are both required.

Cleanup compares file contents again before removal. An in-place edit is retained
even when the file's size and modification time match the confirmed selection;
preview cleanup again before retrying.

While applying cleanup, stderr reports each original being verified or retired
and each capture being removed, with its path, logical bytes, and position in the
selection. Large files can take time between these messages. With `--json`,
stdout still contains only the final result.

By default, only owner-recorded recovery artifacts with complete import evidence are
eligible. Unknown or unimported history, malformed inputs, trajectories,
forensic corrupt databases, operator backups, and unmanifested artifacts stay
protected by default. Old manifests are verified offline where possible; missing evidence
is a reason to retain an artifact. Automatic post-update retirement uses these
same eligibility rules, without adopting historical originals.
Immutable release-retention inspection is separate from this migration-backup
cleanup and remains gated on a compatible serving bridge. Its descriptor policy
and release-generation inventory record ownership without deleting directories
or snapshots. They do not make immutable releases eligible for `update cleanup`; see the
[immutable release-retention inventory](/reference/database-schemas/layout#immutable-release-retention-inventory).
Doctor's `<database>.pre-startup-migration-<id>.bak` groups, including their
`.scoped.bak` members, become eligible only
after Doctor verifies migration completion and update history records a successful
update that started later. Until then they appear as protected. An external
supervisor's native update counts once the supervisor accepts it with `update finish`.
Releases it swaps without `update migrate` are not recorded. Changed backups remain blocked; unrecorded backups remain protected unless
explicitly selected as described below; cleanup never infers permission
to delete from their filenames. Keep these files with your pre-upgrade backups
while you still need to restore the matching database generation.
`openclaw backup create` includes them by default; `--exclude-migration-backups`
omits them from that archive without removing them. The same flag also omits
Doctor's PostgreSQL backup directories (`.pre-startup-migration-<id>.postgres.bak`)
and restart-recovery originals (`.pre-startup-migration-restart-recovery-<id>.bak`);
see [`openclaw backup`](/cli/backup).
Private package, command-shim, and Git runtime backups remain owned by the update
transaction and are outside this migration cleanup. An interrupted entry in update
history does not block cleanup of otherwise eligible migration archives.

Original-state update captures in `<state-directory>.update-captures/` are listed
as well, including captures retained beside the previous default state directory
after migration. Each capture directory reports its logical bytes. The text
summary adds an `Update captures:` line with their total, candidate, and protected
bytes. Cleanup attributes update captures through update history and standalone Doctor
captures through their sealed manifests; it never reads the captured payload:

- `candidate` / `verified-update-capture`: the capture of a successful update
  whose Gateway health verification is recorded. That update retires it
  automatically when it finishes.
- `candidate` / `superseded-update-capture`：当后续更新成功时，已完成更新的密封捕获。
- `candidate` / `unsealed-update-capture`: a capture that never sealed (the
  update reported `Original update capture failed`) from a finished update, when a
  later update succeeded with recorded Gateway readiness verification. The
  incomplete copy may still contain useful pre-failure bytes until then.
- `protected` / `awaiting-later-completed-update`: the capture of the latest
  successful update without recorded Gateway health verification, or of any
  update that finished after it. Migration originals use the same reason until a
  later update starts or a verified update finishes after their migration.
- `protected` / `awaiting-later-verified-update`: an unsealed capture without
  a later successful update's recorded Gateway readiness verification.
- `protected` / `unfinished-update-run` 或 `pending-update-recovery`：更新仍在运行，或其记录的回滚尚未解决。
- `candidate` / `never-activated-update-capture`: a capture from a failed update
  that stopped before repair or activation, so neither the installation nor its
  state changed. The failed update retires it automatically when it finishes;
  cleanup retires any that remain without waiting for a later successful update.
- `protected` / `unresolved-failed-update`: a sealed capture from a failed update
  that reached repair or activation and is neither restored nor repaired forward.
  It remains that update's manual recovery source.
- `candidate` / `superseded-doctor-capture`: a sealed standalone `doctor-<id>`
  capture older than the newest one. The newest sealed copy is always retained.
- `protected` / `retained-doctor-capture`: a standalone Doctor copy kept by that
  retention rule. Active recovery references remain `pending-update-recovery`.
- `protected` / `superseded-unsealed-capture`: a marked historical incomplete
  capture with no matching update run, including an unsealed standalone Doctor
  attempt, superseded by a later successful update with recorded Gateway readiness
  verification. The successor must have started after the capture was written,
  and no update recovery may remain pending. Select its exact path with
  `--include-unmanifested <path>` to preview or retire it. Missing run history
  alone never establishes that the original is safe to retire.
- `protected` / `orphan-update-capture`: a sealed update capture with no matching
  update run, outside the Doctor namespace. Its creation time appears in the
  detail. Only an explicit `--include-unmanifested <path>` can select it.
- `protected` / `unmanifested-update-capture`: an incomplete or unreadable capture,
  a directory without the capture marker or a matching manifest, and any other
  file in the capture directory. `unreadable-update-history` also
  keeps every capture protected.

Pre-migration database snapshot directories that update history records are
listed with `kind: "database-snapshot"`, their run id, and logical bytes:

- `candidate` / `superseded-by-verified-update`: the update finished, and a later
  update that started after it succeeded with recorded Gateway health
  verification.
- `protected` / `awaiting-later-verified-update`: no verified successful update
  started after this update finished. This includes the latest verified update's
  own snapshot.
- `protected` / `unfinished-update-run` or `pending-update-recovery`: the update
  is still running, or its recorded recovery has not settled.
- `protected` / `orphan-database-snapshot`: a directory with a snapshot name
  beside a recorded snapshot that no listed update recorded.
  `--include-unmanifested` does not select it.
- `failed` / `database-snapshot-retirement-failed`: removal did not finish. With
  `database.postgres.recoveryCaptures: "server"`, a snapshot's export manifests name
  capture schemas on the PostgreSQL server. Cleanup drops those schemas first, through
  the configured connection, and keeps the snapshot directory when the drop fails. Fix
  the connection, then run cleanup again.

Older `doctor-*` directories classified as `candidate` are also safe to delete by
hand while OpenClaw is stopped. Keep the newest retained copies and never manually
delete protected incomplete, unreadable, or active-recovery-referenced captures. Prefer cleanup
so the same protection checks run again under exclusive ownership.

`openclaw update status` consumes this same capture inventory and directs retained
sets to `openclaw update cleanup --dry-run`, including an exact per-path command
when explicit orphan selection is required. Preview first; remove `--dry-run`
to retire eligible sets after confirmation (or use `--yes`). Protected entries
explain why they remain retained. The candidate CLI must contain this fix;
upgrading does not change the older installed updater's cleanup behavior.

Retiring a capture deletes its whole directory, including any `candidate` and
`prepared` recovery generations inside it, under the same exclusive ownership as
the rest of cleanup. An interrupted removal leaves the remainder attributed to the
same run, so rerunning cleanup finishes it. Database snapshot directories are
removed the same way.

The JSON result contains `stateDir`, `status`, `artifacts`, `missingOriginals`, and `totals`. Each
artifact reports its path, run ids, logical bytes, outcome, and reason; update
captures also carry `kind: "update-capture"` and database snapshots
`kind: "database-snapshot"`. Totals separate candidates,
verification-required, protected, blocked, and removed bytes, including update
captures. Removal failures exit nonzero. Keep the recovery manifests and rerun
cleanup to finish recorded interrupted work; a retry does not delete a recreated
file. Removed logical bytes do not promise
equivalent physical space reclamation on cloned or snapshotted filesystems.
Only present files contribute logical bytes; absent originals and disposal
claims contribute zero. Cleanup records durable intent before removal and uses
exclusive no-copy publication. Failures are reported; retries reconcile file
operations that already completed. Manifest files are synchronized before removal;
parent directories are synchronized where supported. Windows does not provide the
same parent-directory durability guarantee.

Doctor restore reports intentionally disposed originals and pending cleanup
explicitly. Neither update nor cleanup creates an automatic full-state backup;
these recovery originals are **not a full pre-upgrade backup**. See
[Before updating: create a verified backup](/install/updating/rollback-and-recovery#before-updating-create-a-verified-backup)
for backup coverage and [Doctor recovery](/cli/doctor#session-sqlite-migration)
for restoring retained originals.
