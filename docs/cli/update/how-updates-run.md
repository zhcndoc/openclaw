---
doc-schema-version: 1
summary: "`openclaw update` 如何切换频道、检查新版本、关闭重启以及更新 Git 签出"
read_when:
  - "在运行更新之前您想知道更新的作用"
  - "您正在调试重启切换或控制平面更新响应"
  - "您维护源签出并需要 Git 更新和插件同步步骤"
title: "更新如何运行"
---

通道切换、更新验证、重启切换和 Git 签出流程。 [`openclaw update`](/cli/update) 参考的一部分。

## <a id="what-it-does"></a> 它的作用

显式切换通道（`--channel ...`）也会保持安装方式一致：

- `dev` -> creates or reuses a git checkout (default `~/openclaw`, or
  `$OPENCLAW_HOME/openclaw` when `OPENCLAW_HOME` is set; override with
  `OPENCLAW_GIT_DIR`) and builds its first release. The checkout stays the
  source. The CLI runs the release link; the service starts through the release launcher.
- `stable` -> 使用 `latest` 从 npm 安装。
- `extended-stable` -> 解析公开的 npm `extended-stable` 选择器，验证所选中的确切包，并安装该精确版本。它不会回退到其他选择器，也不允许用于 Git 检出版本。
- `beta` -> 优先使用 npm dist-tag `beta`，当 beta 缺失或比当前稳定版更旧时回退到 `latest`。

新的克隆在发表前经过验证。如果在验证过程中替换了目标或暂存文件夹，更新将停止而不更改替换。选择一个空的 `OPENCLAW_GIT_DIR` 并重试。

### <a id="validation-and-activation"></a> 验证和激活

Git updates check exact candidates' Node requirements before runtime retention,
snapshot staging, or candidate checkout. Incompatible development candidates are
skipped so an older compatible commit can still be selected. Local rebases and
reference build inputs can change the manifest; their resulting Node requirements
are checked before installation and building.

Git `--dry-run` reports the selected target's Node requirement when its manifest
is available locally, or explains why compatibility could not be checked. It does
not fetch missing objects or predict the result of local rebases and build-tested
fallbacks. These checks require the installed updater to contain the fix; they do
not install or activate another Node runtime.

就绪检查在本机服务检查、侦听器检查、经过身份验证的 RPC 和 HTTP 就绪情况方面共享总体截止日期。网络探测器的每个请求限制不会缩短本机检查。缓慢的检查仍然会消耗共享的截止日期，因此无法延长更新的总体预算。这些检查属于已安装的更新程序；候选者无法更改旧更新程序已经运行的就绪等待。

On Windows, Doctor restoration uses the same cold-start readiness allowance as
Gateway start and restart, including when Doctor runs as part of update repair.

在替换相同的安装之前，更新程序会观察现有网关一次。准备失败会产生警告并阻止自动回滚重新启动；更新程序不会等待现任者恢复后再进行替换。替代品仍会收到完整的启动和就绪验证。验证植根于不同安装的服务，或验证重新启动后恢复的服务，仍需在现有准备预算范围内等待。

On Windows, candidate commands verify their recorded handoff lease and their own
PID/start identity even when the launcher process tree changes. A different
immediate parent no longer causes a valid candidate to fail with `Candidate
executor binding does not match its parent`. The update owner must remain live,
and changed or revoked leases still refuse mutation. This check runs in the
candidate, so it also accepts valid handoffs from older installed updaters.

如果服务刷新在写入其定义之前被拒绝，则候选者会将原始拒绝保留在其输出中。然后更新程序可以重新验证并重新启动保留的服务定义。本地服务权限的实际损失仍然使恢复悬而未决，直到可以验证所有权和恢复为止。

在 Linux 上，服务刷新修复 group/other-writable 单元文件和旧安装程序创建的旧备份，前提是它们是安全目录中服务帐户拥有的常规文件。它备份先前的定义并使用仅限所有者的权限重新生成单元和备份。不安全的目录、外国所有权、符号链接和受保护的安装仍然拒绝替换。此修复在候选安装程序中运行，包括当旧安装的更新程序调用它时。

负载会减慢更新而不是造成故障：启动检查和恢复积压使安装所有者的有限准备预算内的验收保持待定状态。托管发布控制器等待标记代理的准入和响应网关，并仅在证明所选进程正常后才使用其原始幂等性密钥重试超时标记调度。恢复的前任使用相同的接受规则。错误的身份、物理损坏、错误的标记回复或耗尽准备预算仍然需要故障恢复。

Channel probe failures, stopped channels, and health collection timeouts are
warnings during post-update verification.
The Gateway must still answer, report the expected version and build, pass HTTP
readiness, and pass the normal health checks. A channel fault that also
makes HTTP readiness fail still fails verification. Timeout warnings remain in the update report even
if a later probe completes; run `openclaw health` to check the affected channels.
The seven-second collection budget is unchanged. Updated Gateways also avoid
reporting collection timeouts as negative probes to older updaters, although those
updaters cannot add the new warning to their update reports.

If the resolved registry package version equals the installed version without changing the selected channel or installation method, or the Git release is already current and its runtime passes artifact verification, plugin convergence still runs; if plugins and runtime artifacts remain unchanged, the run finishes `skipped` with reason `already-current`. Git currentness checks compare the selected source with the running release, not just the checkout's `HEAD`.
Runtime maintenance can therefore succeed without changing the Git revision.
A same-version explicit `--channel` or installation-method change finishes successfully.
Changed plugins restart a running managed Gateway unless `--no-restart` is set; retained exact pins produce the same advisories as a core update without requiring a restart. Plugin record rewrites that change only resolution, installation, or capability acceptance timestamps are not plugin changes: they do not reload plugins or restart the Gateway.

If a Git runtime has missing or unverified artifacts, matching source alone does not make it current.
Verification checks the build commit, both build stamps, runtime entry, Control UI assets, version, and build identity.
OpenClaw builds and validates a separate release without replacing the checkout's runtime.
The running Gateway keeps its release. The next start uses the release selected by the launcher.
With `--no-restart`, the new release stays pending until the next service start.
The update does not rewrite a managed service that still starts the checkout's
`dist/index.js` or `openclaw.mjs`. It leaves a forwarding marker in the checkout
(`.git/openclaw-launcher`, or `.openclaw-launcher` in a linked worktree), so that
entry starts the release launcher. `openclaw gateway status`, `openclaw doctor --fix`
and `openclaw update repair` treat that service as this installation's, serving the
release the launcher selects, and leave its definition unchanged.
A package install's managed service that still starts the old package is staged
onto the release launcher without starting or restarting the Gateway. Linux reloads
systemd's unit metadata without restarting the unit; macOS reloads the staged plist
on the next OpenClaw restart or login; Windows runs the updated task script on its
next start. If staging fails, update history records the service-definition refresh
as owed.

停止共享此安装的另一个网关可以保护其运行代码；它不会迁移该网关的单独状态。如果其旧状态需要迁移，请在该服务自己的帐户、配置文件和环境下运行更新后的 CLI 的 `doctor --fix`，然后再恢复。 Doctor 可能会自行恢复服务，因此请在通过服务管理器再次启动之前检查其状态。

当该安装的网关正在运行时，使用 `pnpm openclaw` 启动的源命令也会拒绝自动重建。使用结账时安装的 `openclaw update` 或 `node openclaw.mjs update` 来达到更新程序的托管切换，而无需首先重建源包装器。手册 `pnpm build` 仍然是操作员操作：在重建其安装之前停止网关。

该决定在已安装的更新程序中运行。返回 `already-current` 和 `runtime-verification-failed` 的较旧更新程序无法从它从未构建的候选程序中获取修复程序。通过其实际的服务管理器停止网关，重建结帐，并在重试之前通过该管理器启动网关。当旧网关仍在运行时，请勿重建其安装。

当核心已经是最新的或设置了 `--no-restart` 时，Linux 更新还会刷新过时的 OpenClaw- 管理的 systemd 策略。此仅策略刷新确认 `daemon-reload`，无需停止网关并保留操作员插入。 launchd、计划任务和 systemd 上的本机定义协调通过建议保留自定义策略值，同时刷新已识别的旧默认值。例如，`TimeoutStartSec=45` 保持不变，而旧安装程序值 `TimeoutStopSec=30` 变为 `330`。现有的身份和命令检查仍然适用。维护停止还会读取驻留网关记录的关闭预算。如果回滚发现服务已经停止，无法到达网关，并且其本地端口空闲，则直接通过受保护的本机停止进行恢复，而不是等待耗尽期限。正在运行的网关和未经验证的服务或端口状态保持正常的排水检查。发布 2026.9.5 的居民即使在 `daemon-reload` 之后仍保留其启动预算；因此，他们的第一站使用 short/unknown-budget 路径。网关的生命周期所有者会限制准入并报告耗尽进度，直到空闲或现有更新步骤截止日期（默认为 30 分钟，自动更新为 45 分钟）。在该截止日期之前，剩余的回合可能会被中断，并在更新历史记录中发出警告；报告的写入保管拒绝停止并指定其所有者阶段。没有可选的`writeCustody`观察的居民无法区分备份或迁移保管与普通root/cron工作。在截止日期前，他们会发出警告，指出这些计数；丢失监护信息永远不会阻止更新。下一个网关以刷新的服务策略开始。仍然缩短本机超时的操作员插入被保留并报告。

由于运行时文件不可用而拒绝连接的已替换网关将通过其服务所有者停止并发出警告，而不是等待它无法提供服务的 RPC。对于已发布的 June 网关发出的较旧错误，这还需要与拥有的服务 PID 匹配的实时旧锁和本地侦听器。在停止之前会重新检查侦听器所有权、锁定和本机服务身份。缺少侦听器属性或不相关的连接错误会保持正常的排出路径。

Two layouts run the Gateway as the direct child of a launcher that is the
service's main process: a release install, whose service runs
`~/.openclaw/git-install/openclaw-launcher.mjs`, and a service whose Node fails
the Gateway's runtime check, which OpenClaw reruns under a compatible Node it
finds, such as its private runtime in `~/.openclaw/tools/cli-node`. Maintenance
drain, which Doctor and `openclaw update repair` also use, accepts the child as
the service's Gateway only when every listener on the Gateway port is that
process and its parent is the service's main process. When no listener names
its process, for example on a Linux host without `lsof` or `ss` or when `ss`
cannot see the owner, the drain instead requires the kernel parent of the
process the Gateway reports to be the service's main process. Stopping the
service stops both.

With `--no-restart`, the package is replaced under a running Gateway, and that
Gateway restarts itself when its installation check sees the new files. On a
Linux systemd service the restart can land while a maintenance stop, such as
update Doctor's, is draining and stopping the Gateway. The stop then finds a
different process than the one it inspected. If the latest shutdown the Gateway
recorded belongs to the inspected process and names the replaced installation,
the stop inspects the service once more, rechecks its ownership and definition,
records a warning in update history, and drains and stops the restarted process.
The update continues. A process change without that record is still refused with
`Gateway process changed during maintenance drain`, and so is a second change.
A stop that inspects the service during systemd's restart delay (`RestartSec=5`
in the managed unit), while neither process is running, is also still refused. Its
service ownership check then reports the service as unavailable.

This handling is part of the new version's maintenance stop, which the installed
updater runs from the replaced package. It applies to the first update to a
release that contains it, provided the running Gateway records its
installation-replacement restart.

维护消耗使用服务的本地凭据，包括在未配置共享令牌或密码时的现有配对操作员身份。它不会创建身份或请求新的配对。忽略此标识的较旧安装的更新程序可以报告 `device identity required` 并等到其现有的耗尽截止日期，然后再停止并发出警告。新的候选者无法更改已经运行的更新程序；后续更新在安装后使用更正的本地控制客户端。

显式包工件（例如 tarball 路径和 URL）会在相同版本无操作之前比较已知的构建 ID。匹配已知身份使包裹保持不变；不同或缺失的标识会在正常的更新验证和安装过程中继续存在，因为仅匹配版本并不能建立工件相等性。注册表请求保留其基于版本的相同版本无操作。即使其构建标识匹配，安装方法切换和新配置文件初始化仍会保留并验证新版本。

当一次性验证副本清理、停用的派生缓存清理或 Git 上游跟踪设置失败时，更新会继续并记录警告。解决报告的原因，然后运行警告的确切清理命令或 `openclaw doctor --fix`。无效的所有权、不安全的状态迁移以及无法启动或通过就绪状态的网关仍然会阻止完成。请参阅 [ 状态和历史记录 ](/cli/update/status-and-history) 以检查记录的警告。

Linux 服务检查将隐式 systemd 设备名称及其显式安装名称视为相同的选择，包括带或不带 `.service` 后缀的名称。在停止网关之前，更新程序仍会重新检查服务所有权。

Linux 用户服务停止在更新和独立 `openclaw gateway stop` 期间使用相同的顺序：检查管理器路线，检查当前托管，然后停止所选单元。管理器检查有自己的 60 秒宽限，并会重试一次短暂超时并记录警告。第二次超时指定了停止的检查并让原始网关继续运行；所有权拒绝永远不会重试。安装的更新程序拥有此序列，因此候选者无法更改旧更新程序在首次更新期间的停止行为。

During finalization, an explicit update timeout includes Doctor preparation,
maintenance admission, and the fresh Doctor process. Nested service inspection
and stop attempts receive only the remaining allowance. An expired allowance
prevents new effects; an already admitted stop still settles and retains the
existing restoration path. This requires the running updater to contain the fix;
a new candidate cannot change an older updater’s parent deadline.

不可用的服务检查会生成记录的 `managed-service` 警告，包括手动重新启动操作。过时的、不可检查的服务记录无法选择更新的包根、Node 可执行文件或状态目录。暂存、验证、安装和 Doctor 最终确定在调用安装中继续。医生保留未经验证的服务记录不变并报告建议；状态协调员和数据库租约仍然保护活跃的写入者。

为了使用单独的、未更改的安装恢复托管服务，OpenClaw 会重新检查其服务定义、运行时 pin、包目录和版本、启动器、Node 可执行文件、构建标识和架构支持。它不会对安装的整个包树进行指纹识别；更新期间该树中其他位置的编辑将尽最大努力。保持修改任一安装的工具停止，直到更新完成。

为回滚而保留的包的基线指纹是尽力而为。如果其有界扫描超时或达到其字节或条目限制，则更新会记录警告并继续使用保留的包目录。然后回滚验证恢复的目录身份、软件包版本和受影响的启动器，并记录完整指纹验证不可用。仅扫描预算不会导致更新或回滚失败；不可用或更改的目录标识、无效的包元数据以及受影响的启动器故障仍然拒绝恢复。一旦获得完整的基线指纹，恢复检查必须与其匹配。这些检查使用调用者的每步限额，没有单独的三十秒扫描上限。如果保留或恢复的包发生更改，则故障会指定要在重试恢复之前检查的确切包路径。同级 `.openclaw.update-stage-*` 目录位于该包指纹之外；不要删除其他更新程序可能仍在使用的阶段。

启动器备份验证保存的文件字节或符号链接目标。重新创建等效的 npm 或 Homebrew 启动器不会使恢复无效，因为其 inode、时间戳或所有权元数据已更改。更改后的符号链接目标仍然拒绝交换并命名两个目标；文件系统突变所有权检查仍然有效。此修复属于已安装的更新程序，因此候选者无法在第一次更新期间更改旧更新程序的启动器检查。

在 POSIX npm 安装上，发布准入会在暂存之前检查现有包目录或源链接条目和标准启动器。源链接检查不需要外部结帐的所有权。在验证之前，将根据暂存的候选程序检查其他启动器目标；不相关的前缀文件将被保留。所有权拒绝会命名对象路径、其所有者 UID 以及预期的 UID。可写前缀父代如 `bin` 和 `lib/node_modules` 可能属于另一个 UID；它们的目录标识在发布和恢复期间仍然必须保持不变。已发布的对象和私有恢复工件保留其所有权检查。此准入行为属于已安装的更新程序，因此它无法修复已运行的旧更新程序中的检查。

日志拥有的发布和回滚还会比较启动程序字节或链接目标，而不需要非根更新程序无法恢复的 uid/gid 元数据。在更换之前，他们仍然需要记录的启动器身份。新的符号链接尽可能保留现有启动器的所有权；否则，他们将使用更新程序的有效用户和组，而不是继承不可用的 bin 目录组。所有权回退会产生警告。

包发布会验证激活前的候选包和发布后已安装的包。启动器发布会检查包身份，而无需重复对两代进行哈希处理。退役在删除过时的备份之前验证实时包；回滚仍然会在恢复之前对备份进行哈希处理并验证恢复的字节。这些改进属于已安装的更新程序，不会更改已运行的旧更新程序。

保留更新程序的运行时会跳过包恢复锚点、控制日志以及已安装包旁边的固定证据。即使硬链接未更改的恢复文件也会更改其元数据，并可能使旧的密封助手的指纹失效。拒绝那些恢复工件的显式运行时链接；对于其回收者来说，证据仍然没有受到影响。

Unchanged retained runtime files use hard links when the filesystem supports
them. The same-inode path does not rehash content. If linking changes file
identity, retention verifies size, mode, and a stable content hash against the
inventory, accepting equivalent filesystem copy-up. A failed check makes the
whole retained runtime unusable: the updater logs a warning naming the file and
check, leaves the tree unbound, and continues. Package rollback keeps its separate
verified backup; the warning makes clear that no verified retained rollback
runtime is available. Files requiring plugin-safety checks or relocation use
verified copies.

当其扫描达到资源限制时，候选验证使用相同的尽力而为合同：激活和发布继续进行目录标识、包版本和启动器验证，记录完整的包内容未经验证。阅读器允许 **500,000 个条目/8 GiB**；共享的截止日期仍然限制了扫描时间。扫描完成后，其指纹仍必须匹配。

当完全验证可用时，这些检查会遍历每个条目以验证身份、元数据、目录列表、链接和最终元数据扫描。仅当文件的完整元数据（包括 inode、链接计数、大小、修改时间和更改时间）未更改且其更改时间比先前读取的时间早至少五秒时，才会重用来自早期基线或暂存包扫描的文件内容摘要。在准备期间太新的文件在稍后成功验证观察到它们已解决后将变得合格；随后的出版物检查重复使用该观察结果，同时仍与原始包装指纹进行比较。恢复助手和后续命令重新读取文件内容。与元数据扫描一样，这些检查观察包而不是锁定它：通过已修改的共享内存映射进行写入可能不会更新文件时间。在更新期间保持其他修改安装的包管理器和工具停止。

未来安装的更新程序会在短期工作线程中对包文件进行哈希处理，并进行同步读取，一次最多四个文件。密封恢复助手使用相同的路径；如果工作线程不可用，则哈希在进程内运行。根据上述规则重用摘要的文件不会被重新读取；所有其他文件都会在工作人员中重新读取。异步目录遍历、串行最终元数据重新检查和截止日期均保持不变。较旧安装的更新程序保留其自己的扫描行为。

已发布的 2026.9.7 和 2026.9.8 更新程序仍然使用自己的 **50,000 条目/1 GiB** 候选上限；候选人无法更改已安装的驱动程序。对于 2026.9.8 或更早版本的主管版本（包括预发布），候选准入会拒绝具有超过 50,000 个条目的树，并指示您手动运行 `npm i -g openclaw@latest`（指定时保留请求的版本或标签）。这会计算包根目录和每个条目，包括隐藏的锁定文件，而不遵循符号链接。新主管不会收到这种尺寸的拒绝。

An older installed updater that stops with `Package rollback verification entry
limit exceeded` or `Package rollback verification byte limit exceeded` likewise
needs the installation's [manual package update method](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun),
with a verified backup and the managed Gateway stopped during replacement.

在激活记录失败的 `interrupted` 历史条目之前中断新的本地更新，同时其安装所有者仍被保留。预激活中断不是成功的更新或经过验证的回滚。未解决的影响在更新报告中仍然可见。不受支持的挂起检查点记录会阻止进一步的可变更新工作并保持不变。

在激活或验证期间，SIGINT、SIGTERM 和 SIGHUP 停止转发工作并保留更新程序，直到其现有恢复所有者尝试恢复网关并写入故障报告。恢复使用更新的现有预算和 package/state 安全检查。报告列出了中断的相位和信号；使用 `openclaw update status`，如果恢复仍处于待处理状态，则使用 `openclaw update repair`。这需要在已安装的更新程序中进行修复；新候选人无法改变老司机的信号处理方式。 SIGKILL 无法运行此清理，仍然需要显式恢复。

目标Doctor迁移共享状态后，安装的目标运行时拥有数据库验证、服务完成和更新历史记录写入，包括回滚结果。父更新程序保留其实时安装和请求者检查，而无需通过其旧架构重新打开迁移状态。成功的迁移将进入最终确定阶段；它仍然禁止仅代码回滚。

For versions that support checks before installation, the old Gateway keeps serving through `staging` and
`validating`. During `validating`, the updater runs the new version's recovery
worker once (`update-migrated-finalize --check`, recorded as `candidate-recovery`).
This loads the new version's complete recovery code and reports the database
schema versions and update contract it supports, without reading or copying
state. A candidate whose recovery code cannot load, or that does not report its
database versions, is refused with `runtime-verification-failed` before anything
changes. Candidates without this worker finish through the installed updater's
existing path and record a `candidate-runtime-unavailable` advisory.

The updater does not copy state, run Doctor, or start a test Gateway before
activation. Doctor, configuration validation, plugin loading, and Gateway startup
run once, on real state, after activation. Before activation the updater captures
a database baseline of every SQLite schema it may migrate. If activation Doctor or
the restarted Gateway fails, the updater restores the previous release and that
baseline. With `--no-restart`, the updater starts the activated release once on a
private loopback port (`activated-gateway-startup`) with channels, providers, cron,
and other side services disabled, and rolls back when it does not become ready.
It skips this boot when another Gateway still owns the state, for remote-only
profiles, and for TLS Gateways; the result records why.

Before staging changes anything, `snapshot-space-preflight` measures the known
SQLite families and refuses only when the activation database backup or rollback
cannot fit. When recovery copies from earlier updates could free that space, the
cleanup offer described below applies.

#### Private rehearsal by older installed updaters

Installed updaters released before this change rehearse the candidate on private
copies of state while the old Gateway serves. They run the new version's health
checks (`doctor --lint --json --severity-min error`), config validation,
read-only plugin resolution, and a repair Doctor, then boot a test Gateway in an
isolated temporary state directory. The new version keeps the candidate-side
support those updaters call: its state-copy worker, rehearsal-aware Doctor, and
`--update-canary` startup progress. The rest of this subsection describes that
rehearsal. "The updater" means the older installed updater running it.

The copied database registry points to the copied agent databases. Installed
plugin payloads and their dependencies are also copied, including plugins
discovered in the global `extensions` directory without install records or
explicit load paths. The copied install records point to those copies, and their
OpenClaw host links target the staged installation. Literal imports, `require()`
calls, and literal dynamic imports to shared source modules include those modules
and their package metadata in the private copy. Unrelated repository files remain
outside the snapshot.

Plugin snapshots verify inventoried bytes with SHA-256. Native companion captures
may add or remove hard links while the old Gateway serves; link-only metadata
changes do not invalidate unchanged files on Windows or POSIX, including
Android/Termux when libuv derives birthtime from ctime without statx. Content, file
identity, type, permissions, ownership, size, and modification-time changes still
refuse the snapshot.

此检查属于已安装的更新程序。在本机捕获期间报告 `Plugin entry changed after snapshot inventory` 的较旧更新程序无法从已验证的候选程序中获取此修复。使用安装的 [ 手动更新方法](/install/updating/update-methods)，并使用经过验证的备份，并且托管网关在软件包替换期间停止。

在每个候选检查开始之前，更新程序都会命名检查和命令。这些进度消息通过 `--json` 发送到 stderr，将 JSON 结果留在 stdout。安装的更新程序拥有这些公告，因此较旧的更新程序在安装此版本后的下一次更新中会获得这些公告。

Plugin dependency inventory skips incidental Git runtime transaction directories
left by older in-place updaters, named `<destination>.openclaw-update-<UUID>.tmp`. Their candidate and rollback
contents stay untouched; explicitly referenced dependencies still undergo normal
validation. Other temporary directories remain plugin inputs. This prevents an
abandoned transaction's relocated links from blocking an unrelated update.

此清单在已安装的更新程序中运行。在这些事务目录之一内出现 `Cannot privately copy plugin dependency` 失败的旧更新程序需要安装的 [ 手动更新方法 ](/install/updating/update-methods) 才能使用修复程序。保留事务内容，直到任何活动更新或回滚得到协调。

当已发布的更新程序从外部插件副本中省略共享模块时，新版本的Doctor可以在加载插件修复挂钩之前完成私有副本。恢复需要该更新程序保留的原始路径和匹配的 source/manifest 字节；它永远不会替换现有的私有文件或更改服务插件。完整快照不需要原始源保持可用。一些较旧的托管状态或跨卷投影不保留可恢复的原始路径，Doctor 在更新诊断中报告了这一点。

解析为正在运行的包的捆绑插件的路径别名使用具有相同 ID 的分阶段捆绑插件（如果可用），从而保留捆绑信任。外部路径安装保留其现有分类。实时插件文件和主机链接保持不变。通道、cron、自动更新和其他辅助服务在此金丝雀中被抑制。复制的数据库会经历相同的架构检查和迁移，而不会恢复已删除的任务注册表。金丝雀还将会话目录水合、子代理和工作线程恢复以及启动维护推迟到激活，并记录警告。在准备就绪之前，所需的配置、数据库所有权、架构和迁移检查仍会运行；插件运行时加载仍然是验证的一部分。服务网关在激活后正常准备其会话目录和维护。

在复制状态之前，更新程序承认其现有模式进度编写器并通过验证保留该连接。因此，进度写入使共享数据库的 WAL 文件保持可用，同时 SQLite 获取一致的快照。连接重用其承认的模式事实，而每次写入仍检查当前权限、源身份和模式更改。这可以防止进度记录本身中断复制；完整性和替换检查保持启用状态。安装的更新程序必须包含此修复程序。新候选人无法更改旧驱动程序的初始快照行为。

初始进度接收拒绝会在状态复制或子启动之前停止验证。如果保存已完成的检查失败，更新程序将保留报告错误；该检查保留其成功结果并且不会再次报告。更新程序仍然解决拥有的子进程和临时副本清理问题。当阶段处于活动状态时，进度错误会保留该阶段的现有故障和清理处理。

After the canary passes, the updater records temporary-copy cleanup and previous-Gateway
readiness verification as active steps. `openclaw update status`, including `--json`,
shows the recorded operation, wait reason, start time, and budget. Readiness observations
refresh at most every 30 seconds within each check stage. Verification checks the managed
service, listener identity, installed version/build, health RPC, and HTTP readiness.
Older updaters allow ten times the canary startup duration, with a five-minute minimum
and one-hour ceiling. Current updaters allow five minutes (90 minutes on Windows);
an explicit `--timeout` takes precedence.
Expiry records a warning and continues with previous-Gateway readiness unverified;
automatic rollback cannot restart an unverified previous Gateway. Run
`openclaw gateway status --deep --require-rpc` to inspect it.

每次清理一次性副本有五分钟的时间。如果删除时间较长，更新会记录警告并继续；删除可能仍会在后台完成。该警告命名了临时路径并解释了更新程序退出后的清理工作。这些进度改进需要在下一个更新跃点上修复更新程序。已经运行的 2026.9.5 更新程序保留其原始静默验证窗口；独立的 `openclaw gateway status --deep --require-rpc` 和 `/readyz` 检查可以显示旧网关是否仍在服务，但不能确定更新程序的等待原因。

The update result, `openclaw update` output, and the run history record timed steps
for the private state copy (`candidate-state-snapshot`), the rehearsal Doctor
(`candidate-doctor`), the test Gateway startup (`candidate-gateway-startup`), and
temporary-copy removal (`candidate-state-cleanup`), including Git updates. Activation
also records `post-stop-checks` (the schema, artifact, and configuration checks after the
Gateway stops). Each Doctor the updater launches adds one
`Doctor sections: …` diagnostic with its database preflight, configuration, and
contribution times, plus the slowest contributions. Run history keeps these rows when
older diagnostics are trimmed. The updater that is already installed records these
steps, so they first appear on the update after the one that installs this version.

该报告还保留了 `updater-runtime-retention`，它衡量在突变之前保留正在运行的更新程序的包、构建的运行时和依赖关系树。这与私有状态快照是分开的，并且可以在以前的网关仍在服务时运行。本机服务工作记录 `managed-service-executor-check` 与成功的 `managed-service-install` 或 `managed-service-restart` 子项分开。 `update-driver-handoff` 测量从前一个驱动程序上次完成的接收到新驱动程序恢复完成的时间间隔。切换计时器可以出现在安装更新上；保留和服务计时器要求执行这些操作的更新程序包含此检测。

更新构建和验证过程从分阶段安装根解析源链接的插件 SDK，即使服务源启动器通过了自己的签出根。这使得分阶段资产和验证独立于旧的结帐。

Doctor warnings do not block update checks or readiness after plugin updates.
The updater retains them in the run report shown by `openclaw update status`,
including when an intentional open channel policy requires no configuration change.
Required config, state-safety, and readiness failures still refuse the update.
After the package is installed, a failed post-plugin Doctor process is a recorded
warning when it has no explicit writer or migration refusal. The updater still
validates the final config and readiness, then starts the Gateway. A child whose
termination cannot be confirmed remains blocking because it may still write state.
A plugin convergence failure, or an updater failure around a started Doctor, can
instead be recorded as an [owed step](#owed-steps), under the conditions listed
there.

离线 Doctor cron 检查在备份边界后重用其承认的维护读取器，而不是创建另一个一次性 SQLite 快照。如果可选的内存梦想 cron 所有权检查不可用，Doctor 会保留现有行和挂起的插件修复，记录警告，并继续核心恢复。运行 `openclaw doctor --fix` 重试该检查。 Cron 重写和所需的状态迁移失败保留了现有的安全检查。

Doctor 的一次性数据库迁移和修复连接使用 64 MiB SQLite 页面缓存余量来减少重建大型存储时的重复读取。当每个连接关闭时，津贴结束；服务连接保留其现有的缓存策略。转录转换还在准备导航元数据时重用解析后的 JSON，保留原始转录字节。当较旧的更新程序调用新的 Doctor 时，这些候选端改进将适用；它们不会更改更新程序的截止日期、完整性检查或回滚规则。

在私人迁移预演中，Doctor lint 将可选的核心检查推迟到激活后。这包括每个代理模型和工具架构诊断；当这些检查被推迟时，lint 不会准备其运行时元数据。每个省略的检查都会记录一个警告及其检查 ID 和更新后运行的命令。所需的迁移、配置、插件和网关准备情况检查仍在运行。独立 Doctor lint 和明确选择的 `--only` 检查保持其正常范围。候选者可以识别已发布的 2026.9.4 更新程序设置的私有副本标记，因此这也减少了第一跳的工作。当更新程序是 2026.10.1 或更高版本时，每个检查都有自己的时间预算，因此候选者从该检查开始时测量其可选检查窗口；慢速状态快照或 Repair Doctor 不会导致 lint 推迟检查。对于较旧的更新程序，该窗口仍会在验证开始时启动。

排练修复医生还推迟了纯粹的咨询检查，包括安全性、提供程序目录和运行时工具模式诊断，并在其输出中记录它们的 ID，而不消耗修复警告槽。还进行修复的贡献仍在排练中，包括身份验证配置文件、插件运行状况修复、技能、记忆回忆和会话记录。实时交换后医生和最终准备情况检查保持其现有范围。此节省适用于提供私有副本标记的已发布 2026.9.3–2026.9.6 更新程序；老司机保持现有的行为。

这些检查不会运行代理轮次或需要可用的模型身份验证路由。 OAuth-仅安装和没有提供商凭据的安装可以更新。 Auth 诊断是建议性的；仅在失败的更新解决后，可选的推理修复才会通过分类运行。它使用正常的运行时凭证解析器，包括共享配置文件和 OAuth 刷新。

新版本在加载配置或初始化调试捕获之前回答了更新程序的本机服务能力检查。检查功能不会打开或迁移共享状态，因此旧网关可以在其数据库模式比新版本旧的情况下继续提供服务。首先运行已安装的更新程序；当它检查的版本包含修复程序时，此修复生效。

调用更新程序提供功能检查的每步时间预算。该检查不会强制规定单独的启动期限。

快照准备预算 SQLite 数据库和日志字节的时间，包括复制和验证过程，启动时间为五分钟。它使用该限额和配置的每步超时中的较大者。截止日期延长，而私人文件继续发生变化。停滞的快照报告其大小和应用的预算。快照时间不消耗单独的运行时验证预算。每个验证过程都会收到一个新的配额，该配额会根据测量的数据库和插件字节进行扩展。明确的每步超时取代了派生的限额。在保留其自己的运行时的同时，更新程序直接报告已完成的文件操作，而不是重复扫描不断增长的副本。如果这些操作停止完成，隔离文件系统检查仍会跟踪缓慢的单个副本。当安装的更新程序包含修复程序时，此改进适用。自动和聊天更新留下了从状态派生的运行时间津贴。他们的请求和恢复看门狗不会成为更新验证的最后期限。启动和准备响应共享自己的津贴，包括读取响应正文。从一组固定的启动事件中完成候选 CLI 和 Gateway 启动里程碑后，各更新该津贴一次；超过最初的截止日期会记录一条警告，而启动仍在继续进行。未知名称将被忽略并在调试级别记录。检查回复不会更新津贴。即使里程碑提前，总的就绪等待时间也不能超过初始限额的四倍。达到该上限会拒绝候选人并记录经过的时间和达到的里程碑，而之前的网关保持不变。退出或停止前进的候选者无法通过其最后的启动证据进行验证。没有启动证据的无法访问的检查和配置的代理失败仍然是警告。这种进度感知等待属于已安装的更新程序。已发布的 2026.9.4 更新程序在检查较新的候选者时保留其固定的五分钟上限。

在复制更新演练期间，候选 Doctor 在进行插件检查之前发布其 lint 报告。其私有状态保持所有权，直到处置完成或拥有的检查员进程树被确认停止为止。处置津贴遵循测量的检查时间和剩余的已发布驱动程序窗口；超限记录警告及其持续时间。这还允许需要零进程退出的 2026.9.4 驱动程序在仅处理速度较慢时完成。主管发起的处置终止保留对 Windows 以及 macOS 和 Linux 的已完成检查。呼叫者取消和独立失败退出仍然是失败。

当候选 Doctor 完成检查但其流程或输出管道在超出限额后仍保持打开状态时，更新程序会记录退出阶段警告并继续处理已完成的结果。 Lint 完成需要孩子完整的 JSON 报告；先前修复的 `Doctor complete.` 行无法证明 lint 成功。错误结果仍然拒绝验证。没有完成结果的孩子会报告 `candidate-checks-timeout`、检查阶段和已用时间。

这些截止日期属于调用更新程序。已发布的 2026.9.3 和 2026.9.4 更新程序将其完整排练（包括快照）限制在五分钟内，而随后的模式检查则限制在三十秒内，即使使用 `--timeout 900` 也是如此。安装较新的候选者无法延长第一次更新时的父进程截止日期。后续更新将使用上述较新更新程序的配额。检查无法在 2026.9.4 排练的五分钟窗口内完成的主机仍需要 [ 手动升级恢复路径](/install/updating#alternative-re-run-the-installer)。

在复制之前，更新程序会测量共享和代理 SQLite 数据库系列以及更新检查所需的已安装插件有效负载和依赖关系树。入场费包括临时副本和新版本的 Doctor 备份的空间。活动插件有效负载保留在快照中，以便配置和启动验证可以加载它们；未引用的插件生成不会被复制。

更新程序选择第一个具有足够测量可用空间的可用目标：

1. 设置时为显式 `TMPDIR`。
2. `<state-dir>.update-captures/` 下的私有目录，位于其文件系统上选定的状态目录旁边。
3. 系统临时目录。

The update report records the measured SQLite and plugin sizes, the total
required space, the checked destinations and their available space, and the
selected location and reason. If none fits, snapshot preparation refuses before
copying with `snapshot-capacity-insufficient` and explains how to free space or
set `TMPDIR`.

When space is short and [`update cleanup`](/cli/update/repair-and-recovery#update-cleanup)
already counts some recovery copies from earlier updates as retirable, an
interactive `openclaw update` lists them with their sizes and asks whether to
remove them permanently, defaulting to no. On yes, the running Gateway, or the
updater itself when no Gateway runs, retires them and the update checks space
again before it changes anything. `--yes`, `--json`, updates without a terminal,
and Control UI updates never remove them; their refusal names the reclaimable
size and the next step instead. Git updates make this offer before they start;
their later pre-staging check still decides whether to refuse.

A path that cannot be allocated is recorded and skipped; if all
fitting paths are unusable, `snapshot-location-unavailable` names their path or
permission errors. Capacity checks do not reserve space against concurrent writes.
The copy worker uses the inventoried plugin plan. If an install record, plugin
owner, or database registration changes before its copy, preparation refuses
that unmeasured state so the next update can inventory it again.
These copies remain disposable validation state; rollback does not restore them.
If even the initial SQLite inspection copy cannot fit, the refusal reports that
required lower bound and marks plugin size as not yet inspected.

快照放置属于已运行的更新程序。已发布的 2026.9.3 和 2026.9.4 更新程序在新版本代码运行之前准备快照，因此更新到此修复程序无法更改第一跳。如果系统临时文件系统太小，请选择另一个有足够空间的文件系统：

```bash
TMPDIR=/var/tmp openclaw update --yes
```

后续更新使用新更新程序的测量目标选择。

快照创建会检查源和最终转换输出的完整 SQLite 完整性和外键一致性。它在私有发布暂存中验证转换后的输出一次，并在使快照可用之前验证其确切字节。相同的检查涵盖恢复备份。这可以避免重复的全数据库扫描，而无需更改备份或回滚合同。已发布的 2026.9.7 更新程序选择自己的快照工作程序，因此其初始快照不会从第一次升级时的此更改中受益。选择暂存候选者工作线程的更新程序可以使用候选者的快照实现。

Live snapshots use SQLite read transactions and private backups while writers
continue. Artifact-preserving planning and Doctor checks retain byte-neutral
copies that leave source SHM unchanged. WAL copies capture a bounded prefix
within one verified WAL generation, so appended commits do not require a quiet database.
When a live writer checkpoints during every copy attempt, the WAL family takes
one read transaction instead of refusing: that writer keeps the WAL index current,
so SQLite may update reader slots but not the commit header that update captures
compare. Families without a live index never churn and stay byte-neutral.
Incomplete WAL families and crash journals are recovered privately without
creating missing source sidecars. Inspection budgets include database
and journal sizes, cold startup, and repeated IO passes for every discovered
store. Metadata checks remain cancellable. Copy progress renews the watchdog,
and larger caller allowances are preserved. Workers stop before their private
staging is removed; cleanup failures preserve the original error. If compatibility
cannot be verified, rollback is refused.
Inspection failures report the database or known scope, inspection phase, elapsed
time, and the next action. Check access to the named path, concurrent writers,
and storage performance before retrying. Older candidate workers that cannot
report their current database identify the known scope instead.

#### Inspection before staging

如果初始配置检查遇到 SQLite 锁争用或更改快照源，更新程序将重复读取一次。成功读取会记录警告并让目标选择继续。腐败和其他检查错误仍然是失败。一旦新的数据库准入成功，预登台故障将在更新历史记录中保留其原始诊断和下一步操作；未解决的恢复所有权仍然会阻止终端发布。

此检查行为属于调用更新程序。已发布的 2026.9.4 更新程序在暂存候选程序之前仍然可能会失败。在这种情况下，请使用安装的 [ 手动更新方法](/install/updating/update-methods)，然后从更新的安装运行 `openclaw update repair`。

Before stopping the previous Gateway, the updater waits for affirmative readiness.
Its observation window is five minutes (90 minutes on Windows), or the explicit per-step timeout. A transient readiness miss does
not discard the previous generation's rollback eligibility. Native service and
Gateway boot identities must still match through the final observation.

An older updater's test Gateway binds a free loopback port and must report `/startupz` as `started`,
then `/readyz` as ready within the runtime validation allowance. Plugin-resolution
errors attributed to a named plugin are recorded without rejecting the update.
An invalid plugin inventory, an unattributed registry error, or failure to meet
the required core startup or readiness checks still fails validation. Failure
records the phase, elapsed time, and bounded diagnostics. The updater attempts
process-tree termination and temporary-state cleanup. If bounded teardown does
not confirm both termination-request completion and child closure, it records a
maintenance warning separately from the validation result. Readiness, child
closure, and temporary-copy cleanup do not prove that every descendant stopped.
Temporary-copy cleanup remains best effort. This reporting belongs to the invoking
updater; the new version cannot change an older updater's teardown behavior.
The startup check proves the new version’s core startup on copied state; live channel and provider
behavior are checked after activation.
Targets that predate migration continuation record runtime validation as
unavailable and use the current updater's existing finalization path. A present
continuation entry with an invalid schema contract still refuses activation.
The database-schema preflight still refuses incompatible downgrades. These older
targets do not support automatic schema-neutral rollback; see
[Downgrade finalization](/install/updating#roll-back-a-package-install).

阻止验证失败会丢弃分阶段更新，而不停止服务网关。更新程序不会运行推理或修复一次性验证副本。在失败的更新解决并释放其所有权后，符合条件的失败可以进入失败后分类。分类保留最初的失败结果；修复的安装不会使更新成功。参见[无人值守维修](/install/updating#unattended-repair-on-your-own-inference)。

已发布的 2026.9.4 更新程序仍然可以向候选程序请求推理修复工作程序。候选者保留该线路协议并返回修复不可用，而无需加载推理或更改操作员状态。安装的更新程序仍然拥有第一跳及其失败报告。

For mutable package updates, `activating` stops the managed service. Its offline
work includes package replacement, required `doctor --fix` migrations, and state
compatibility inspection, followed by service start
in `restarting`. Update verification does not use model inference. In `verifying`,
the updater checks that the managed service is running and owns its port, requires
successful health checks and a Gateway hello handshake matching the
expected version and Git build identity, and verifies HTTP liveness and core readiness.
A channel-only HTTP 503 can complete with a warning when the detailed `/readyz`
response explicitly reports `coreReady: true`; ordinary service-start checks
still require full readiness.
Plugin activation or load failures remain named warnings
when these core checks pass; they do not turn a successful core update into an error.
Channel probe errors, timeouts, and stopped or suppressed channels become named
warnings after core verification succeeds. Run `openclaw channels status --probe`
or `openclaw health --json` to diagnose them; they do not prevent verified package
backup retirement.

来自 2026.9.3 的托管更新可以通过新运行时完成迁移，同时原始更新程序保留安装所有权。在完成 Git 或 npm 安装之前，新的运行时会根据其实时父级检查捕获的更新身份。此延续不会改变下面的恢复限制。

验证失败时新版本可以运行。恢复指导使用最新观察到的服务状态，并在已知时命名正在运行的版本；较早的激活停止并不意味着服务保持停止状态。

If update recovery finds its managed service still stopped, an unverified service
definition or installer backup receipt does not prohibit starting the installed
runtime. The updater preserves the existing definition, revalidates service
ownership, restarts through the service owner, and verifies normal readiness.
Successful recovery completes with a warning and retains package backups for
`openclaw update repair`. Failed startup reports its concrete error and directs
you to `openclaw update repair` and `openclaw gateway status --deep`.
A named data risk, such as unverified migrated state, is reported as unverified:
the report states whether the Gateway is running or stopped and which version is
installed, and names `openclaw update repair`, which checks the state before it
starts the Gateway (see
[Recorded data risk](/cli/update/repair-and-recovery#recorded-data-risk)).
Unsettled Doctor writers still require you to stop the recorded processes first.

On Windows, recovery re-enables the Scheduled Task before starting the Gateway
and retains that recovery handle until final readiness verification completes.
Re-enabling autostart alone does not count as a Gateway start. This also applies
when post-update verification fails during a same-version npm reinstall. The
running updater must contain this fix; installing a newer candidate cannot
change an older updater's recovery orchestration.

重生和更新验证使用与网关重新启动相同的进度感知就绪等待。持续取得进展的初创公司可以使用现有的五分钟启动租约。如果该租约结束时同一网关仍在进行中，则验证结束时会出现警告和原因 `still-starting`。该进程保持运行，恢复备份仍然可用，并且更新程序不会再次重新启动它、回滚它或指示您使其保持停止状态。直接更新程序验证报告 `skipped`，因为准备情况尚未验证。对于前台 RPC 切换，替换网关保留最终验证：运行保持待定状态，并保留其继续，直到启动验证解决。尚未观察到的版本是未知的；版本不匹配需要观察到的服务版本与安装的目标不一致。

When the readiness allowance expires for a running Gateway while the restart
owner reports waiting for a listener or startup migration, the updater records
the elapsed wait and startup phase as a warning. It leaves the process starting, keeps readiness
unconfirmed, and retains recovery backups. The run ends `skipped` with reason
`gateway-readiness-unverified`, recording an intentional unverified outcome rather
than success or an indefinite pending run. A PID or boot-generation change alone
does not fail this wait; current health, version, build, and listener checks still
apply. Check `openclaw gateway status --deep`
before retiring those backups. A timeout alone does not authorize a recovery
restart or rollback; a refused rollback also leaves the candidate untouched.
A running status alone, a failed check on an established listener, or an HTTP
`/readyz` failure does not establish startup progress. Those unhealthy-service
observations and concrete version, build, or stopped-service failures
remain failures with their own diagnostics. Doctor reports a qualifying startup
timeout explicitly as `gateway-readiness-unverified`, including after migrated
finalization, and tells the operator that readiness remains unconfirmed.

此警告处理属于已运行的更新程序。完成迁移更新时，已发布的 2026.9.3 和 2026.9.4 父级无法区分挂起的就绪状态和已验证的成功，因此仅候选更新无法更改其备份停用和 Windows 自动启动决策。已发布的 2026.9.4 运行时在验证其启动的子进程时还保留了自己的十秒重生运行状况等待。安装新版本无法更改已经运行的等待。当新的运行时拥有重生时，包括由其驱动的后续升级，共享重生准备等待适用；当旧更新程序将工作交给已安装的运行时时，候选端重新启动验证将使用新所有者。

在托管网关重新启动之前，插件包会下载并与已安装的目标同步。通过 channel/config 写入、插件聚合以及任何所需的完​​整 Doctor 迁移，服务仍保持停止状态。因此，下载次数计入停机时间。未更改的插件使用只读验证和就绪检查，无需另一个完整的 Doctor pass。服务所有权在收敛后重新验证，最终运行时验证检查生成的快照。

在 Windows 上，计划任务自动启动保持暂停状态，直到候选终结器激活更新的网关。迁移后，保留的更新程序检查其实时执行程序租约，而无需重新打开较新的状态数据库。当候选者完成激活时，插件版本漂移仍然是一个警告。当更新的驱动程序运行下一次升级时，此切换修复适用；它无法更改已运行的 2026.9.5 更新程序。如果旧驱动程序因恢复挂起而停止，请使用已安装版本的 `openclaw update repair`。

如果在 Windows 任务自动启动最初暂停时中断，更新程序将在退出之前恢复其先前的自动启动设置。恢复仍需要原始实时更新所有者和任务身份。该中断处理属于已经运行的更新程序；正在进行的旧更新程序会保留其现有行为。

当 Doctor 在修复写入开始之前无法获得维护时，最终确定会恢复其停止的任何服务，并成功退出并记录警告。这包括来自未知或非服务进程的锁争用。医生和插件的融合仍悬而未决；解决指定的拒绝并再次运行 `openclaw update repair`。延迟完成不会确认之前中断的更新或将挂起的迁移标记为完成。实时或未经验证的网关、主动迁移写入、不可读状态、不完整迁移和未解决的清理仍然会失败，而不是释放其恢复义务。

此行为存在于已安装的终结器中，因此已发布的更新程序在调用新版本的 `update finalize` 时可以使用它。年长的父母可能会在自己的总结中忽略警告；终结器打印它并将其记录在更新历史记录中。

#### Owed steps

Some follow-up steps are not needed for the new version to run. When one of them
fails and the update otherwise succeeds, the update records the step as owed,
with its reason, prints it as a warning, and exits 0. In `--json` output the
warning is an advisory step, and the `run` record lists the owed step. Four steps
can be owed:

- **Shell completion refresh** (`shell-completion`): the completion cache or the
  shell profile could not be refreshed after a core update.
- **Gateway service definition refresh** (`service-definition`): the service
  installer failed and the update continued on the previous definition, or the
  definition still points outside the updated installation after the refresh.
- **Plugin convergence** (`plugin-convergence`): during a core update, plugin
  sync, update, or repair threw before it published any plugin record or config
  change. The updater restores every plugin package it replaced in that pass, so
  plugins stay on their previous versions and records. The update then validates
  the final config, runs readiness checks, and starts the Gateway as usual.
- **Post-plugin Doctor** (`post-plugin-doctor`): Doctor started after plugin
  convergence, and the updater then failed around it for a reason Doctor did not
  report, such as a state read that failed after Doctor finished. Config
  validation and readiness checks still run before the Gateway starts.

Required database migrations, refused or invalid configuration, Doctor refusals,
and Gateway readiness are never owed. They still block completion. A failed or
rolled-back update owes nothing, including a step recorded before it failed.

When plugin convergence changes no config, the updater publishes the plugin
install records without writing the config file. The file keeps its bytes,
including its `meta.lastTouchedVersion` stamp, and a config file the update
cannot replace, such as a link to a provisioned read-only file, cannot fail
that publication. Other writes in the same update, such as a requested channel
change or a Doctor repair, still need a writable config. Plugin convergence
that does change config needs a config write too, and a refused write still
fails the update.

A plugin or Doctor failure is owed only when the updater can show what it left
behind. These failures still fail the command, and roll back a replaced core:

- plugin convergence that throws where plugin installs are not restored
  together: on an already-current core, in `openclaw update repair`, and in an
  update whose updater did not retain the plugin set before activation
- plugin convergence that throws while it must also restore channel config that
  Doctor dropped during this update
- a refused config write, or an unexpected failure while plugin records and
  config are being published
- a package that could not be restored after a failed plugin install
- a post-core update process that exits nonzero, is terminated, or times out
- a Doctor refusal: a migration or config-write refusal, a cancelled Doctor, and
  any refusal that names data at risk
- a missing updated entrypoint, a Gateway that could not be parked for Doctor,
  or a state read that fails before Doctor starts
- a command whose termination cannot be confirmed, and lost update authority

Later commands settle what is owed:

- The next `openclaw update` refreshes shell completion again, including when the
  core is already current, where it does not prompt. A shell profile that still
  loads completion the slow way keeps the step owed until an interactive update or
  `openclaw completion --install` upgrades it.
- An update settles an owed service definition refresh only when it refreshes the
  service definition itself, as a core update with a restart does. Otherwise the
  step stays owed and the update repeats the warning.
- The next `openclaw update` runs plugin convergence again, including when the
  core is already current, and settles the step when convergence completes.
  Individual plugins that fail to update are reported as plugin warnings, as
  before, and do not keep the step owed. Convergence that is deferred because
  config changed during the update settles nothing: every plugin step stays
  owed. Convergence that throws again during a core update is owed again for the
  new reason. On an already-current core it fails the command as before, and the
  step stays owed.
- An update settles an owed post-plugin Doctor only when it changes plugins and
  its own Doctor then completes. An update that leaves plugins unchanged does not
  run full Doctor, so the step stays owed and the update repeats the warning.
- `openclaw update repair` refreshes the completion cache when it runs
  finalization. It does not run the service installer. After its Doctor
  maintenance, it settles the service definition step when the managed definition
  targets the active installation, or when no managed service remains. Repair
  runs full Doctor and then plugin convergence, so it settles the post-plugin
  Doctor step, and settles plugin convergence when its own convergence completes.
  A repair that finds a healthy Gateway and skips finalization leaves owed steps
  unchanged.

A retry that fails keeps the step owed and warns again. It does not fail the
command, except for the plugin convergence cases above. The command that retried
it then holds the step in its own run. Gateway startup does not retry owed steps.
With automatic updates on, a Gateway whose core is current can retry owed plugin
convergence once through an update campaign; see
[Automatic updates](/install/updating/automatic-updates#owed-plugin-steps). See
[Status and history](/cli/update/status-and-history#update-status) to inspect them.

An updater records and retries owed steps only when its own version supports
them. On the first update to a version that does, the previously installed
updater runs these steps and still drops a failed shell completion refresh
without a record. It records no plugin step either. Plugin convergence runs in
the new version's own process, which keeps that first update only when the
previously installed updater retained the plugin set before activation, and
otherwise fails as before. A convergence that changes no config writes no
config file, so its plugin publication does not fail on a config the update
cannot write. The post-plugin Doctor pass behaves as it did in the previously
installed updater whenever that updater runs the pass itself.

<a id="durable-serving-recovery" />

### <a id="recovery-limits"></a> 恢复限制

Package updates capture verified SQLite backups before live Doctor migrations.
The shared database and every discovered agent database are saved beside the
retained package in `<package-backup>.databases`. To identify a copy after detailed
run history is compacted, look up its relative filename (for example, `payload/0.sqlite`)
in that directory's `sources.json`. The value is the original absolute database path.
Older backups encode that path in the snapshot's directory names. The report retains the directory location;
per-file paths, schema versions, and digests appear in bounded diagnostics. Committed WAL data is included in each
standalone snapshot. The snapshot needs what it writes: the total SQLite family
bytes, plus the larger of one family of private staging during capture and, on
the database volume, room for the migration that follows (the largest database
plus 64 MiB). Restoration checks its own space when it runs, before it moves any
live database, so the snapshot reserves nothing for it.

A snapshot that the backup measures as not fitting never stops the update. The
updater skips it before copying anything, records a `database snapshot` warning
that names the space needed and free, and continues. Each schema migration
commits in one SQLite transaction with its version bump, so an interrupted or
failed migration loses nothing. What a skipped snapshot gives up is going back:
once the new version's migration commits, the previous version refuses the newer
schema, so a failed update stays on the new version and is fixed forward. Any
other snapshot failure, including a disk that fills while a copy is running,
still fails the update before migration. Unknown free space produces a warning
and the snapshot is attempted.

The update refuses before it changes anything only when the database volume
cannot hold the migration itself: the largest database plus 64 MiB, because a
schema migration's write-ahead log holds about one copy of each rewritten page
(measured: 685 MB of log for a shared database of about 0.7 GB). The refusal
names how much to free. Git release updates take no database snapshot; an install
already serving from a release runs no snapshot check, and its databases migrate
when the new Gateway starts.
Hard-linked database or journal files refuse before migration because restoring
one pathname cannot safely restore every alias.

备份元数据重用快照发布者经过验证的 SHA-256 和字节计数，避免再次完整数据库读取。在替换任何实时数据库之前，恢复仍会根据该收据验证存储的字节，因此稍后的快照更改将被拒绝。此保存需要安装的更新程序包含修复程序；较旧的更新程序保留其原始备份路径。

本机管理程序的 `update migrate --backup-root` 捕获在网关停止的情况下运行。检查点数据库文件在可用时使用文件系统克隆（包括 APFS 和具有 reflink 功能的 Linux 文件系统），并在其他文件系统上具有独立的字节副本。该捕获检查 SQLite header/schema，记录现有恢复合同的一个 SHA-256 摘要，并验证源文件和日志状态是否保持不变。克隆创建避免了复制有效负载页面，但所需的摘要仍会读取每个快照一次。保留的 WAL 或回滚日志使用现有的一致的、经过充分验证的快照路径。

即使在仅共享状态模式升级期间，每个发现的代理数据库仍然被覆盖：医生可以编写代理簿记，而无需升级其模式。更新时间 Doctor 推迟对模式已经是最新的数据库的媒体内容维护；显式 `openclaw doctor --fix` 仍执行该维护。需要架构修复或记录损坏的数据库保留修复路径。这避免了服务停止时重复的备份完整性审核和不必要的可写打开；启动验证保留其自己的策略。

Settled, verified successful activation removes the current update's database
snapshots only while automatic restoration remains available, together with the old
package backup. Rollback, failed or unverified completion, and restore refusal
(including refusal recorded after Doctor runs) keep the snapshots. Cleanup failures produce a maintenance warning with
the retained path. Older snapshot directories remain untouched because their
ownership and successful outcome cannot be proven from existing receipts;
Doctor reports older npm snapshot directories with their size and removal command.
Confirm no update is in progress and inspect their update reports and recovery
state before removing them manually.

如果在捕获期间确认网关已停止，并且在允许候选启动之前更新失败，则恢复还需要匹配数据库写入证据。 Doctor 在迁移之前检查捕获的文件代，并在释放维护所有权之前记录其最后几代。维护期间的任何指纹更改（包括新创建的数据库）都会拒绝自动恢复。网关维护所有权不排除独立的 SQLite 编写者，这些观察结果无法区分 Doctor 自己的写入和外部提交。更改的数据库需要手动恢复。回滚会再次检查这些事实，同时保留数据库文件排除。指纹涵盖数据库身份、提交的页面内容以及保留的 WAL 事务计数器和提交校验和；他们重复使用快照库存。在同一数据库中对已捕获的 WAL 页面进行检查点不会使回滚无效，同时写入证据仍然可用。新的提交、数据库的替换或捕获的 WAL 写入证据的丢失仍然拒绝恢复。允许精确的写入反转，使已提交的字节和保留的写入证据均保持不变：它不会留下稍后要回滚丢弃的数据。

When that evidence matches, the updater restores the databases before restoring
the package. It holds the
Gateway lifecycle and database file exclusions, moves migrated files to
`<database>.migrated-<runId>` (with matching WAL/SHM/journal suffixes), and publishes
the verified snapshots to the vacant paths. Both snapshots and displaced files
remain available for manual recovery; their locations appear in the report.
If package or config restoration is then refused, the Gateway stays stopped and
both database generations remain available for manual recovery.
An attempted candidate start, uncertain child termination, unavailable file
exclusion, or delegated Windows autostart custody prevents silent restoration.
Those cases retain the existing recovery refusal and its next action.
Unaccounted changes report `state-migrated-no-rollback`, preserve
the current databases, and name the retained snapshot directory and `openclaw doctor`
recovery step. A change before Doctor starts also prevents restoration. The
comparison cannot identify the writer: later update-history writes can also
invalidate the evidence. Continuous custody across Doctor subprocesses is not
provided by this check.
If Doctor cannot provide write evidence, rollback requires the last verified
database generations to remain unchanged.
Snapshots taken while a Gateway may still be writing, including with
`--no-restart`, remain available for manual recovery with a warning even after verified
successful activation. They never
become eligible for automatic restoration just because that Gateway later exits.

此保护属于已运行的更新程序。安装它不会改造 2026.9.1 或 2026.9.5 驱动程序；它可以保护修复后的驱动程序运行的后续软件包更新。它不会重播较旧的全状态检查点记录或替换独立备份。用于验证的私人快照是一次性排练副本。在重大更新之前，创建 [ 独立验证的备份 ](/install/updating#before-updating-create-a-verified-backup)。

未知或已更改 schema/configuration 不授权恢复。当无法建立兼容性时，更新程序拒绝回滚，保留状态和保留的包材料，并报告失败的操作。仅恢复旧包并不能证明服务可以安全启动。

Existing pending records that require checkpoint replay are unsupported by this
update path. `openclaw update` reports them before ordinary mutable update work;
it does not replay, rewrite, retire, or clear their retained state. `update
finalize` does not bypass that refusal. Preserve the records and any named
recovery artifacts for recovery with a compatible implementation or a verified
backup. A later invocation must not label an unresolved interrupted run successful.

<a id="legacy-package-rollback" />

### <a id="compatibility-checked-package-rollback"></a> 兼容性检查包回滚

在验证激活或包恢复之前，之前的包树仍然可用。如果在确认工作包之前激活失败并且无法验证回滚，则最终化将保留备份并报告其位置。在重新启动之前保留该备份并修复安装，包括对于不继续迁移的较旧目标。自动回滚需要保留的包、其预更新验证、自激活Doctor pass以来未更改的配置内容以及兼容的预先存在的共享和受影响的每个代理SQLite `user_version`值，包括通过上述预启动恢复恢复的数据库。在激活或验证期间首次创建的数据库仅在该数据库类型的新安装支持的架构版本上是架构中立的；缺少预先存在的数据库或外部版本中的新数据库会阻止回滚。新创建的数据库也必须能够被之前的包读取；未知或不兼容的支持拒绝使用 `rollback-state-unverified` 进行回滚。更新程序恢复上一代并在完成 `rolled-back` 之前验证其运行，保留失败检查作为其原因。有关恢复和包管理器防护，请参阅 [ 自动回滚 ](/install/updating#automatic-schema-neutral-rollback)。新版本主配置文件中自己的 Doctor 迁移不会阻止回滚，包括全新安装的第一次更新。单独的 `$include` 文件必须保留其预激活配置内容。 Doctor 必须已使用捕获的更新前配置，并且当前文件必须与其报告的输出匹配。恢复会保留正常的配置写入器锁，并在写入之前重新检查捕获的哈希值。需要时，回滚会使用 Doctor 和所有者权限 （`0600`） 之前捕获的确切字节替换主配置，包括之前的写入者标记。操作员在激活块恢复后进行的编辑，包括Doctor读取配置之前或最后一次写入之后的编辑；下一个操作命名更改的配置文件。仅发生故障并不能授权重新启动新版本。

If the config file changed after the activation Doctor pass or migrated databases
cannot be safely restored before candidate startup, automatic rollback is refused with
`state-migrated-no-rollback`. The updater preserves the failed outcome and migrated state. If rollback
itself fails, it retains the package and service recovery diagnostics. Optional
post-failure [Triage](/cli/triage) starts only after update ownership and service
compensation settle; it does not rewrite the failed update or grant new restart
authority. These temporary validation snapshots are not a full-state backup;
see [Rollback](/install/updating#rollback).
If schema state cannot be verified after a new-version Doctor or boot check may have
written it, rollback is refused with `rollback-state-unverified`; unknown state never
counts as schema-neutral. Before any new-version process opened state (for example a Git
release switch, where the previous Gateway keeps serving), an unreadable store is a
recorded warning, not data at risk, and the update continues.

如果更新在激活之前失败，恢复会观察现有网关一次，而无需等待启动或重新启动它。本机服务和侦听器检查共享更新的现有观察限额；它们的运行时间不会消耗单独的短健康请求超时。明确的较短支票津贴和总期限仍然适用。当已安装的更新程序包含此更正时，此更正才会生效，而不是在已运行的旧更新程序中。

### <a id="restart-handoff"></a> 重启交接

服务管理器命令和帮助器确认共享激活或恢复限额。缓慢的检查或拆卸不会强制执行单独的五秒或三十秒命令截止。服务安装还通过安装和激活转发一位呼叫者预算；家长拥有取消权。

当代理在 systemd 用户服务或 macOS LaunchAgent 网关内运行 `openclaw update` 时，CLI 在停止网关之前将更新交给同一托管服务帮助程序。它打印帮助程序日志路径以及更新状态和网关运行状况的后续命令，然后退出；这确认了切换，而不是完成的更新。确认 CLI 会以代码 `75` （`EX_TEMPFAIL`） 退出，因此脚本不会将已接受的后台工作误认为是已完成的更新。脱离的帮助者仍然是解决当局；使用打印的状态和运行状况命令来检索其最终结果。在候选人准入期间接受的移交在本地暂存清理后保留此待定结果；它不会创建更新失败报告。帮助程序在网关的服务边界之外启动暂存和验证，而旧网关继续提供服务。仅当协调器到达 `activating` 时，它才会停放网关，然后完成现有的提交或取消切换。保持 stdout 连接到代理：停止服务可以终止周围的 exec shell（SIGTERM 或 exit 143），包括更新后链接的命令。交接结果后，使用打印的后续命令得出最终结果。普通终端更新保持同步，并且 `--no-restart` 不授权停止代理的网关。

核心后步骤遵循已验证的替换包，包括更改全局包链接目标的 pnpm 更新。帮助器保留原始安装标识以供恢复；从不同安装运行的子进程仍然被拒绝。

来自稳定版 2026.9.2 和 2026.9.3 的更新保留了对其服务移交记录的支持，这些记录早于记录的 Linux 服务管理器 UID。新版本仍然重新验证服务所有权、配置文件、单元和受保护的启动器数据。当切换记录管理器UID时，不同的UID会阻止服务突变。

网关核心自动更新程序需要托管服务重新启动路径。它在激活之前将 CLI 更新交给独立的助手。前台网关保留更新提示，但将安装和激活留给操作员：停止它，运行 `openclaw update`，然后再次启动它。

Control-plane `update.run` uses the same detached CLI update owner for
package-manager and Git installations, including a verified foreground Gateway.
The Gateway stays available during validation. Before replacing its installed
code, the updater asks that exact Gateway to drain work and close its services,
databases, and listener. A foreground Gateway launches a fresh process only after
the updater settles; it does not reopen its old module graph after replacement.
Managed services restart through their existing service manager. Android
(Termux) verifies a foreground Gateway with the same Linux kernel process and
boot identities as Linux.

在暂存和验证运行时，聊天更新会保留请求者的原始人员访问权限。撤销该授权将停止挂起的更新并让网关继续服务；发放新的拨款不会恢复原来的请求。在停车之前，网关必须确认原来的授权和当前的管理权限仍然允许更新。缺失、失败或超时确认并不授权停止网关。

授权停放后，本机更新程序拥有同一更新的完成或恢复，包括医生和重新启动验证。在关机期间关闭原始网关的访问策略服务不会取消此已接受的操作。原始配置文件链接、角色、配置权限、安装所有权和配置写入检查仍然适用。新的更新或分类请求需要新的授权。

启用 `OPENCLAW_NO_RESPAWN` 后，前台网关在启动更新程序之前会拒绝 `update.run`。停止网关，运行 `openclaw update`，然后再次启动它，或者在没有 `OPENCLAW_NO_RESPAWN` 的情况下重新启动它以允许控制平面更新。

Each requested update checks the current local installation and Git upstream
before accepting its target. Git updates build a detached release worktree;
they do not detach the source checkout. Startup status discovery does not freeze
later update requests.

当初始准备情况观察结束时，前台替换仍然可以开始。 OpenClaw 使该进程保持运行并报告准备情况为未经验证。使用 `openclaw gateway status --deep` 检查其进度。成功的更新将保持挂起状态，直到替换验证启动为止。

如果就绪状态拒绝前台替换，OpenClaw 会请求正常关闭，并将关闭报告为等待替换 PID。旧的网关进程等待该替换进程关闭。如果关闭未完成，请在手动停止之前检查替代设备的启动日志和活动更新。

在帮助程序启动、包暂存或激活期间停止前台网关，等待拥有的更新工作完成，然后让网关停止。新的更新和不相关的重新启动无法绕过该等待。如果清理所有权不确定，网关仍然会耗尽；检查更新程序后，再次发送“停止”以重新检查相同的工作。已经开始的替换也被停止。待启动验证将在下次网关启动时运行。在验证挂起期间，之前的包备份仍然可用。

当启用 `update.checkOnStart` 时，存储的扩展稳定选择会收到只读启动和 24 小时更新提示。这些检查从不应用更新、启动切换、重新启动网关、使用稳定的 delay/jitter 或使用 beta 轮询节奏。仍支持显式前台更新、使用存储的 `update.channel: "extended-stable"` 的裸前台更新、按需状态及其托管网关切换。

<a id="candidate-validation-and-service-definitions" />

#### <a id="update-validation-and-service-definitions"></a> 更新验证和服务定义

在重新启动可写托管服务之前，更新完成会使用共享服务审核和本机安装程序来修复已识别的过时策略。它备份定义，保留支持的自定义设置，并在更新警告中记录更改的密钥和备份路径。未知操作员编辑保持不变。更新时医生报告偏差并将此重写留待最终确定。

候选者拥有的回滚会在运行先前安装程序的恢复之前恢复已验证的定义备份。当较旧的已发布更新程序拥有回滚功能时，该版本的安装程序会使用其支持的设置重新生成定义；保留的备份记录原始字节。

启用本地托管服务并重新启动后，更新验证会在停止之前进行，如上所述。仅当重新启动的服务通过验证后，更新程序才会报告 `Gateway: restarted and verified.`。插件拥有的准备情况检查针对隔离状态快照运行，并且不运行交互式设置、下载模型或更改配置。准备就绪所有者是在其健康 API 加载之前选择的，因此不相关的可选医生检查不能中断大门。选定的检查仍然是强制性的，包括缺少所需工件的情况。

代码更新不需要重写本机服务定义的权限。在 Linux 上，密封或未经验证的定义写入权限会跳过元数据刷新，即使元数据已过时也是如此。更新安装所拥有的可检查服务仍使用其本机管理器进行重新启动和 health/version 验证。激活会使用 `gateway restart --preserve-definition` 运行更新的 CLI，因此应用其自己的版本防护，并且自动修复保持禁用状态。如果目标 CLI 不支持该选项，它将在修复之前拒绝激活。代码更新保持安装状态，但命令以非零值退出并出现激活错误（在 JSON 模式下的 stderr 上）。因更新而停止的服务可能会保持停止状态。运行 `openclaw gateway status --deep` 并要求部署所有者通过其本机管理器重新启动它或修复过时的元数据；除非打算修复定义，否则不要在没有保留选项的情况下重试。

#### <a id="shell-installers"></a> Shell 安装程序

Shell 安装程序不会建立相同的服务所有权证明。如果他们的服务刷新被拒绝，他们会报告代码安装成功，保持服务不变，并打印指导以检查所有权并手动重新启动。

#### <a id="linux-without-a-service-manager"></a> Linux 无服务管理器

在没有服务管理器的 Linux 上，当本机检查证明服务不存在并且所选网关没有活动锁或侦听器时，更新将继续。该命令报告没有要重新启动的网关。

如果服务检查不可用或安装所有权未解决，更新将继续并发出警告，并保持记录的服务不变。未经验证的记录无法选择更新的包、Node 运行时、配置或状态目录。更新后重新启动手动启动的网关，并使用 `openclaw gateway status --deep` 检查记录。已验证的服务仍然选择自己的安装和状态目录；所有权冲突、待恢复和活动状态写入者保留其现有的准入检查。另一个安装所拥有的服务保持不变。

已发布的 2026.8.2 CLI 还拒绝无服务 Linux 安装的更新。确认没有网关正在运行后，使用 `openclaw update --no-restart` 进行升级；新的CLI无法修复旧的CLI的更新前检查。

#### <a id="node-runtime-for-package-manager-updates"></a> Node 用于包管理器更新的运行时

Package-manager updates normally keep using the Node binary recorded in the
managed service. If that Node cannot run the target release, the update refuses
before staging the package or migrating state, even when the current CLI Node
is compatible and restart is enabled. The diagnostic names the service Node
path, its version, the required range, and the recovery steps. Changing the
shell's Node alone does not change an absolute Node path in the service unit.

For an installation already updated with an unsupported service Node, run
`openclaw doctor --fix` under a supported Node. Doctor can refresh the runtime
of a verified owned service, keeping a backup and preserving native settings
and unrelated systemd drop-ins. This includes a drop-in whose
`EnvironmentFile=-%t/...` supplies unrelated environment variables. A drop-in
that overrides the launcher or PATH must be repaired by its owner; Doctor
leaves it unchanged and identifies the unit to inspect with `systemctl --user cat`.

Explicit saved runtime pins remain operator choices. To replace an unsupported
pin, run `openclaw gateway install --force --runtime node --runtime-path /path/to/supported/node`
from the intended installation and profile. Preserve operator overrides; the
installer cannot repair a conflicting drop-in by rewriting the base unit.

#### <a id="macos-launchagent-verification"></a> macOS LaunchAgent 验证

On macOS，更新后检查还验证LaunchAgent is loaded/running对于活动配置文件并且配置的环回端口运行状况良好。如果 plist 已安装但launchd并没有对其进行监督，OpenClaw重新引导LaunchAgent自动并重新运行health/version/ 通道准备情况检查（新的引导程序加载`RunAtLoad`直接工作，所以恢复不会立即`kickstart -k`新生成的网关）。保留定义时，本机restart/bootstrap无需文件修复即可运行；失败的本机激活或运行状况检查不会触发稍后的 plist 重写。如果网关仍未恢复正常，该命令将以非零值退出并打印重新启动日志路径以及重新启动、重新安装和程序包回滚说明。

#### <a id="when-restart-is-skipped-or-fails"></a> 当重启被跳过或失败时

If restart cannot run, the command prints `Gateway: restart skipped (...)` or
`Gateway: restart failed: ...` with guidance to inspect the service and restart manually.
With `--no-restart`, package replacement still runs, but the updater does not
stop or restart the Gateway. A package Gateway can still exit when it detects
that its installation was replaced; restart it through its service or foreground
process owner afterward. Git updates build a release and leave it pending for
the next service start. The serving release stays unchanged.

When updater-owned Doctor reaches maintenance before that foreground Gateway
finishes shutting down, it waits for exclusive state ownership, up to
the installation-check interval plus the existing restart-drain and service-stop
allowances. Doctor retains the updater's live authority and still acquires its
normal maintenance locks before repairing state.
The same bounded wait applies if the owner exits or changes while Doctor waits;
only acquiring the physical maintenance lock permits repair. Lost update
authority or unresolved contention stops maintenance with recovery guidance.
Ordinary Doctor commands and older update
drivers without delegated Doctor authority retain their immediate refusal for a
Gateway holder.

If another OpenClaw process that is not a Gateway holds state ownership when
updater-run Doctor enters maintenance (for example a CLI or plugin command, an
embedded agent run, or another Doctor), Doctor waits for it, with or without
delegated Doctor authority. It prints which process and database it is waiting
on and how long it will wait, repeats progress every 30 seconds, and continues
once ownership is released. The wait holds no OpenClaw lock, so the other process
can finish.

The wait leaves Doctor time to finish within the default 30-minute update step
allowance, counted from Doctor's own start. Installed updaters run activation
Doctor without a step timeout unless the update was started with `--timeout`, and
they don't pass that value to Doctor, so Doctor applies the default instead. It
reserves twice the time an older updater's migration rehearsal (`candidate-doctor` in
the update run) took, when one ran,
and at least 10 minutes (about twice the slowest measured update Doctor, 258 s on
1 CPU with 10 MB/s disk), and waits only until the rest is used. By default that
is up to 20 minutes, less the time Doctor already spent. All of Doctor's waits for
other processes draw from this one deadline, so an earlier wait shortens later
ones. An update started with a shorter `--timeout` can still time out while
Doctor waits.
If the holder is still running afterward, maintenance stops with the holder's PID
and the usual deferred-maintenance warning: let that process finish or stop it,
then run `openclaw update repair`. A holder whose role was not recorded is treated
as a Gateway. The wait is part of the new version's Doctor, so it applies to any
update to a release that contains it, regardless of the installed updater's
version. Manual `openclaw doctor --fix` keeps failing immediately so the operator
can decide.

The same wait covers another OpenClaw process that has an agent database open
without holding state ownership, such as a plugin command run while the Gateway is
stopped. Doctor releases state ownership while it waits, because that process must
write shared state to close its database. It prints the holder's PID and progress
every 30 seconds, then rechecks under maintenance ownership before repairing.
This includes activation Doctor run by published updaters, which select the
external service policy after stopping the Gateway themselves. A lease held by
Doctor's own process, or any lease while a Gateway still owns the state, still
refuses immediately. This wait ends at the same deadline as the state wait, so
time spent waiting for state ownership shortens it. If the database is still open
at the deadline, maintenance stops with the holder's PID and the usual
deferred-maintenance warning (`agent-database-lease-active`).

An unused agent database stays open only briefly in a CLI process: a CLI
command, including a plugin command, closes it about 30 seconds after its last
use, so Doctor's wait ends soon after that process goes idle. The
Gateway keeps unused databases open for up to 30 minutes and closes them when it
stops. A process that is still reading or writing keeps its database open until
the work finishes. Processes started from a release without this change keep
their unused databases open for up to 30 minutes, which can outlast the wait;
stop them before updating.

主动网关暂停将安装更改保持在其主机操作的控制之下。当暂停正在准备、排空或准备时，安装观察程序不会独立重新启动网关。恢复或租用到期后，其下一次检查会再次读取当前安装；回滚期间恢复的指针不会留下过时的替换判决。显式停止和重新启动请求保留其现有行为。

已发布的 2026.9.5 网关没有安装替换观察程序。安装较新的候选者无法将该行为添加到已经运行的进程中。对于第一个前台更新，通过其前台进程所有者停止网关并等待其退出，运行 `openclaw update`，然后再次启动网关。保持相同的安装、配置文件和 state/config 覆盖。 `--no-restart` 未授权 Doctor 停止该进程或跳过所需的状态维护。

如果软件包已被替换并且 Doctor 在实时网关锁定上失败，请等待更新程序退出，通过其所有者停止前台网关，然后从更新的安装运行 `openclaw update repair --yes --no-restart --json`。再次启动网关之前请验证修复结果。保留现有状态和恢复备份；仅替换文件并不能完成维护。

### <a id="control-plane-response-shape"></a> Control-平面响应形状

当 `update.run` 在包管理器安装或受监督的 git checkout 上通过网关控制平面运行时，处理程序将与在分离帮助程序中继续的 CLI 更新分开报告切换启动：

- `ok: true`、`result.status: "skipped"`、`result.reason: "managed-service-handoff-started"` 和 `handoff.status: "started"`：网关创建托管服务切换，以便分离的帮助程序可以在实时服务进程之外运行 `openclaw update --yes --json`。旧网关在验证期间保持可用；此响应并不意味着服务已停止或更新已完成。
- `ok: false`, `result.reason: "managed-service-handoff-unavailable"`，以及 `handoff.status: "unavailable"`：OpenClaw 无法找到用于安全交接的监管服务边界和持久服务身份（例如，systemd 交接需要 `OPENCLAW_SYSTEMD_UNIT` 单元身份，而不仅仅是环境中的 systemd 进程标记）。响应会包含 `handoff.command`，即需要从 Gateway 外部运行的 shell 命令。
- `ok: false`, `result.reason: "managed-service-handoff-failed"`：Gateway 尝试创建交接，但无法启动分离的辅助进程。

`sentinel` 有效负载在网关退出之前写入，并且在托管服务重新启动运行状况检查完成后，CLI 切换会更新相同的重新启动标记。切换过程中，哨兵可以携带`stats.reason: "restart-health-pending"`，但没有成功延续；仅在 CLI 验证服务运行状况并使用最终的 `ok` 结果重写哨兵后，重新启动的网关才会对其进行轮询并触发延续。当该哨兵挂起或失败时，`openclaw status` 和 `openclaw status --all` 显示 `Update restart` 行。 `update.status`保留最新的哨兵，同时返回持久运行记录。哨兵携带`stats.runId`；通知传递消耗哨兵后，运行记录仍然可用。

## <a id="git-checkout-flow"></a> Git 检出流程

### <a id="channel-selection"></a> 渠道选择

- `stable`：选择最新的非测试版标签。
- `beta`: 优先选择最新的 `-beta` 标签；如果 beta 缺失或更旧，则回退到最新的稳定标签。
- `dev`：获取 `main` 并重新设定分阶段结帐的基础。
- `extended-stable`: 不支持 Git 检出；不会发生任何 checkout 变更。

### <a id="update-steps"></a> 更新步骤

<Steps>
  <Step id="verify-clean-worktree" title="Inspect the source and serving release">
    Resolves the source repository, checkout `HEAD`, and serving release's commit and runtime identity. It does not require a clean source checkout or overwrite its local edits. Candidate validation checks that the release worktree still matches its selected commit.
  </Step>
  <Step id="resolve-the-target" title="解决目标">
    Selects the channel's tag or branch and fetches upstream as needed.
    A verified running release can report `skipped` with reason `already-current` when its source already matches the target. After a build, the runner also compares the candidate and running commit trees. Equal trees are already current only when the running runtime verifies. This handles local commit replay that changes commit IDs without changing source. Conversion to releases first builds the currently serving commit as a fallback, even when the target is current.

    开发更新仅获取 `main` 的已配置跟踪遥控器，或由显式跟踪目标标识的遥控器。不相关的遥控器保持不变，更新历史记录中会出现范围警告；它们的可用性不会导致更新失败。当不存在本地 `main` 时，或者需要发现显式提交或标签时，可以尝试候选远程。失败的可选尝试是警告，并且来自失败提取的陈旧引用无法选择分支。从配置的权限获取失败仍会在激活前报告 `fetch-failed`。抓取不会重写 Git 配置。

    Update Git fetches and transactional clones retry transient transport failures (including EOF, connection resets, timeouts, and HTTP 5xx) after 1, 5, and 15 seconds, for at most four attempts. Remote-ref probes and dry runs retain one retry. All attempts share the original explicit timeout budget; omitted fetch deadlines remain unbounded. A failed clone is cleaned before a new attempt; uncertain cleanup stops retries with a warning. Cancellation, authentication, certificate, integrity, and ref-lock failures are not retried. Each retry logs a warning. This behavior belongs to the installed updater, so an older updater may still need a manual retry to obtain the fix.

    本地已存在的显式分离完整提交 ID 会跳过可选的远程发现。这不会跳过候选验证或承诺离线更新：部分克隆中丢失的 tree/blob 对象在激活之前仍会私下进行水合。象征性和跟踪目标保留其远程新鲜度和血统检查。

    获取行为属于已运行的更新程序。在候选代码执行之前，较旧的更新程序可能仍会失败。对于第一跳，对不相关的远程使用 Git 的仅进程 `remote.<name>.skipFetchAll=true` 覆盖，或通过安装的 [ 手动方法 ](/install/updating/update-methods) 进行更新；不需要持久的 Git 配置更改。

    浅层和部分源检出在目标检查期间保留其已安装的引用、浅层边界和对象数据库。丢失的对象通过结帐配置的遥控器提取到私有检查存储库中。此行为属于已安装的更新程序；因 `Git target inspection clone failed` 失败的旧更新程序需要在重试之前获取其签出的丢失对象。

  </Step>
  <Step id="build-a-candidate" title="构建更新">
    Stable, beta, and dev updates install dependencies and build a detached release worktree while the old Gateway serves. Dev rebases the candidate first so local commits are preserved in the release. The source checkout's branch, files, and built runtime stay unchanged. Only dev updates walk back through earlier commits; stable and beta validate their selected tag.

    Dev skips local commit replay with a warning when shallow boundaries or unrelated history hide a shared ancestor with the target. Optional local checkout and rebase each have a ten-minute deadline, shortened by an explicit `--timeout`. If replay times out, that candidate is validated without local replay; conflicts retain the existing walk back through older candidates, and interruption stops the attempt.

    Releases live at `<state>/git-install/releases/<id>/openclaw`. Each release is built and checked at that path, so the update validates the tree the Gateway serves from. The updater does not import a candidate pack into the checkout or copy the built runtime over its files.

    When switching a package installation to Git, the updater clones the source checkout and builds its first release from it. The global npm package's `openclaw.mjs` then starts the release link's CLI.

    On Windows, the release link is an NTFS junction, which needs no administrator rights.

    开发人员最多可以回溯 10 个提交来查找最新的可构建版本。确认 ENOSPC 存储故障立即停止并显示 `preflight-insufficient-space`；重试之前，预检暂存和包管理器存储文件系统上的可用空间。共享包管理器存储不会被删除。更新版本默认跳过 TypeScript 声明生成。设置 `OPENCLAW_RUN_NODE_SKIP_DTS_BUILD=0` 以显式请求声明。设置 `OPENCLAW_UPDATE_PREFLIGHT_LINT=1` 在此预检期间也运行源 lint； lint 在受限串行模式下运行，因为用户更新主机通常小于 CI 运行程序。

    The installed updater owns this flow. Installing candidate code cannot change an older updater's staging or activation behavior on that first update.

    使用 repo 包管理器。对于 pnpm 签出，更新程序按需引导 `pnpm`（首先通过 `corepack`，然后临时安装目标签出的确切 pnpm 版本的 npm），而不是在 pnpm 工作区中运行 `npm run build`。如果 pnpm 引导程序仍然失败，则更新程序会提前停止并出现包管理器特定的错误，而不是在结帐中尝试 `npm run build`。

  </Step>
  <Step id="validate-the-candidate" title="检查更新情况">
    运行 Doctor 运行状况检查、配置和插件规划以及上述隔离迁移和测试网关检查。验证失败使旧网关继续服务。如果验证将源编辑留在临时工作树中，进度会报告失败的候选清理检查。
  </Step>
  <Step id="activate-and-verify" title="激活并验证">
    Checks that the service's Node can load the completed release with `--version`, then publishes it through `<state>/git-install/openclaw`. This is a symlink on POSIX and a junction on Windows. The service and the `openclaw` command on PATH both run through `<state>/git-install/openclaw-launcher.mjs`.

    Windows cannot rename onto a junction, so a switch removes the old junction and then renames the new one into place. A process killed between those two steps leaves no `git-install\openclaw`; the temporary `.openclaw.release-link-*` junction beside it still names the new release. The next start through the launcher renames it into place, and the next `openclaw update` recreates a missing link.

    Publication selects a release; it does not replace the running Gateway's files. The next Gateway start loads the selected release and upgrades state at boot. With `--no-restart`, publication leaves the old link selected and records the new release as pending for the next service start.

    A normal release trial records Gateway starts. If the release fails to become ready twice, the launcher restores state files preserved by that trial's upgrade and switches the link back before the next start. A ready Gateway ends the trial. A deferred `--no-restart` start selects the pending release without this two-start fallback.

    Activation captures the built commit and runtime content digest. At convergence completion, the update compares the runtime with that identity, including when finalization runs in the migrated candidate worker. A changed identity is a verification failure.

    Recovery switches the release link. It does not restore checkout files, rewrite branch refs, or retain in-place runtime transaction directories.

  </Step>
  <Step id="sync-plugins" title="同步插件">
    针对已安装的目标，在重新启动托管服务之前将插件同步到活动通道。开发使用捆绑插件；稳定版和测试版使用 npm 或 ClawHub，同时保留记录的源选择。更改的插件快照、挂起的插件 data/settings 升级或此更新记录的延迟模型报废将运行新的 Doctor 修复。没有待修复的未更改插件不会运行另一个完整的 Doctor pass。然后，更新程序重新验证服务所有者、启动网关并验证最终快照。

    如果插件 data/settings 升级在 Doctor 后仍处于挂起状态，则更新会记录一条警告，命名每个插件及其恢复命令，例如 `openclaw doctor --fix`。仅限医生和会后维修保留其现有的离线所有权要求；挂起的工作本身不会导致核心更新失败。跳过的插件更新还会打印插件名称和跳过原因以及摘要计数。

    执行插件收敛的更新程序拥有此延迟修复决策。将这项工作委托给新版本的软件包更新可以立即使用其修复。如果较旧的更新程序延迟模型停用，请运行新安装的 `openclaw doctor --fix` 一次来完成它。后面的更新使用自己的运行历史来完成后续；他们不使用另一个更新的待处理标记。

    支持运行时完成的源目标还会在加载插件配置之前检查其生成的插件运行时覆盖和 SDK 别名。这完成了较旧的更新程序在第一次更新此类目标时遗漏的工件； `update repair` 在Doctor之前执行相同的检查。确切的工件保持不变，包括在网关运行时。替换丢失或过时的工件需要证明所选网关的受影响运行时处于离线状态。在发布和每次后续写入之前，完成还会检查发现的托管网关，并拒绝使用重叠输出路径的任何观察到的活动同级。在重试之前，通过其自己的服务管理器或启动进程停止该同级。服务于物理上独立的运行时的网关不会阻止完成。如果无法验证所选服务的所有权或脱机状态，则完成将失败并显示恢复指导，而不是报告成功的更新。较旧的目标保留其现有的生成行为。清洁源和分阶段构建验证仍然适用。

  </Step>
</Steps>

### Git checkouts that run from releases

On every platform, a Git checkout runs from releases instead of being rebuilt in place,
with or without a Gateway service. Each release is a detached worktree of the
checkout under `<stateDir>/git-install/releases/`, and the link
`<stateDir>/git-install/openclaw` names the selected one. An update
builds the target as a new release, switches the link, and arms a trial in
`releases/.trial`. The service and the `openclaw` command on PATH start through
`<stateDir>/git-install/openclaw-launcher.mjs`. Only a Gateway run (`openclaw gateway` or
`openclaw gateway run`, without `--help` or `--version`) counts as a start: after two failed
starts the launcher switches the link back to the trial's previous release. With `--no-restart`,
the new release stays pending and the next Gateway run selects it. A service that still starts the
source checkout (the first update to releases) gets a definition that starts the launcher, written
without starting or restarting the Gateway, so its next start selects the release too. Only if that
write fails does the update record an owed `service-definition` step. The trial ends once the
Gateway on the new release is ready.

The launcher knows only its own state directory. A Gateway run for another profile started
through the same `openclaw` on PATH (`openclaw --profile work gateway`) also counts as a start of
this install: it selects this install's pending release, and two such failed runs during this
install's trial switch it back to its previous release.

If the old Gateway is still serving after its next maintenance check, the updater can
request a cooperative restart. A busy Gateway can defer that request for five minutes.
When the running Gateway records that it accepted a restart, the updater waits for
that deferral and process replacement before verifying. A signal alone does not extend
the wait. Older Gateways without this receipt keep the original bounded wait; an
explicit overall update timeout still applies. Only serving-build and readiness checks
confirm the update. This behavior requires the updated updater and, for the extended
wait, a running Gateway that records acceptance. If restart signals are disabled, an updater in an
independent terminal can still use the native restart of its verified, owned service.
A managed handoff never selects that route to restart a running incumbent. On macOS,
if a loaded KeepAlive job has no listener when verification times out, the updater
leaves the trial unconfirmed rather than restarting the job a second time: launchd
may still bring it up. Inspect `openclaw gateway status --deep` before taking action.

The link alone does not show what serves. An update can fail after the link switched
but before any Gateway started the new release. That leaves the link on a release that
never started, with its trial still armed. When the trial's previous release is shown to
serve (see below), the next plain `openclaw update` builds on it:

- If the target is the release the link already names, and that release's build still
  verifies, the update reuses it instead of rebuilding. It still admits the target and
  runs the normal candidate checks on it, and checks the match only after local commits
  are replayed. It then restarts the Gateway into the release, verifies it, and ends the
  trial.
- If the target is newer, the link goes back to the serving release. The new release
  goes on trial with the serving release as its fallback. The superseded release stays
  on disk, because an `openclaw` started through the link may be running from it; release
  collection in a later update that publishes a release removes it once it has been
  deselected for 24 hours.
- If the serving release is the target, the update runs the candidate checks on it and the
  caller's mutation check, puts the link back on the serving release, and reports that the
  installation is current. If the placed release started or ended its trial meanwhile, the
  link stays on it and the update fails with `git-release-selection-changed` instead. It
  does not call a restart safe, because the next start runs that other release.

Only a release the launcher never started and no process holds counts as never started.
A trial that started stays under the launcher, which owns its state rollback. If the
release starts, or its trial ends, while the update builds, the update does not reconcile
them: it publishes the target with the release the link names as its fallback. An update
with `--no-restart` does not repair a placed release, because moving the link would
restart a launcher-backed Gateway. It handles the link and trial as an earlier updater
would. A trial never falls back to its own target, and arming a trial for the release
the link already names keeps that release's existing trial.

The trial's previous release is used as the fallback, or its commit rebuilt, only on
evidence that this commit is what the Gateway serves. The only such evidence on disk is
the state a conversion leaves before its first restart: no Gateway has ever run from a
release, so the service still runs the checkout, and the checkout's own build reports
that commit. Every Gateway that runs from a release first takes a lease under
`releases/.leases/`, and that directory stays, so any lease directory there means the
checkout's build no longer shows what serves. Nothing on disk records that a release's
trial passed, and a lease is taken before the Gateway is ready, so neither shows which
release served. With that evidence, a fallback must be present, its build must verify
against its commit, and it must have the `dist/index.js` the launcher loads. If it is incomplete, the update rebuilds that commit as a new
release. It switches to the rebuilt release only at the normal switch point, after the
target passed its checks. A later attempt reuses that rebuild instead of building another
copy.

Without that evidence, or when the fallback is gone or no longer readable as a Git
release, the commit that serves is not known. The update then changes nothing and fails
with `git-release-fallback-unavailable`. Do not restart the Gateway into the release
link. Run `openclaw triage` so an agent can rebuild a fallback from the
serving commit, then run `openclaw update` again.

The link text is computed between real paths and must resolve to the chosen release before
the old link is replaced, so a state directory reached through a symlink (macOS `/tmp` is
`/private/tmp`) never gets a dangling link.

The update result includes a `git-release-placement` note that names the releases
involved and says what the update did. This runs in the installed updater, the
checkout's own build. An updater built before this change still treats the link's
release as the serving one.

## <a id="plugin-sync-details"></a> 插件同步详情

在稳定更新中，将从选定的核心版本队列中修复已配置的没有安装记录的 OpenClaw- 官方插件。这也适用于早期升级丢失以前捆绑的插件后的 `doctor --fix`。核心后协调会在重新启动之前尝试安装；当核心更新继续时，不可用的目标仍然是命名警告。现有记录保留其注册表和来源选择。已验证的官方软件包使用现有的 [ 能力同意豁免 ](/plugins/manage-plugins#capability-consent)。

成功更新后，npm 的合格托管发布引脚和 `@openclaw/*` 软件包的可信官方 ClawHub 安装将恢复目录的默认选择器。记录的选择器必须是精确的 OpenClaw 版本，不得比已安装的核心更新，并且同一包必须具有经过验证的默认目录目标。这包括之前记录的自动和手动引脚。提供给当前插件更新命令的显式选择器优先。资格之外的 Pin 图、范围、显式标签和其他来源将保留其现有政策。

Beta 通道上的托管 npm 插件按语义版本顺序从 `beta` 和 `latest` dist 标签中选择最新版本，使用与核心更新程序相同的策略。这包括具有 default/latest 目录目标和托管 `@beta` 选择器的官方插件。 OpenClaw 安装精确检查的版本，同时保留所选标签或恢复的目录默认值以供将来更新。

Npm 插件更新重复使用已为同一安装尝试选择的注册表元数据，从而避免在下载前进行第二次查找。兼容性、完整性、安装策略和功能同意检查仍然适用于所选软件包。回退到另一个目标会单独解决该目标。

Beta 通道上的 ClawHub 插件尝试使用自己的 `@beta` 标签。如果该版本不可用，OpenClaw 会回退到 default/latest 规范，并报告命名所请求和使用的目标的警告。完整性、兼容性、信任、安装策略和功能同意失败不会触发回退。可用性回退警告不会导致核心更新失败。上述托管释放引脚恢复之外的引脚、范围和 `beta` 之外的显式标签保留其选择器。 Doctor 可以刷新与当前 OpenClaw 版本队列绑定的过时的官方运行时插件。该修复保留在记录的注册表中并验证替换工件。现有的运行时插件保留在适当的位置；无操作启动修复不会重新安装软件包或使迁移检查点失效。

当后核融合在自动释放引脚恢复之外保留官方引脚并且 npm 检查发现更新版本时，更新会打印引脚建议并在 JSON 中报告 `postUpdate.plugins.status: "warning"`。该警告包括观察到的已安装和可用版本以及更换引脚的明确命令。如果有意的话请保留该别针。此通报不会造成不兼容性、更改引脚或使其他成功的核心更新失败。

不可用的 npm 目标或无法访问的注册表不会导致其他成功的核心更新失败。当安装了兼容的、可运行的插件时，插件同步会保留该安装的版本及其记录的选择器。摘要、警告日志和运行历史记录为插件命名、请求的目标、解决失败和 `openclaw plugins update <id>` 下一步操作。 JSON 保留顶级 `status: "ok"`，并在 `postUpdate.plugins.warnings` 下提供 `plugin-target-unavailable` 咨询。

在突变之前，OpenClaw 检查已安装的兼容性元数据并跳过兼容插件的注册表查询。如果插件声明的 `openclaw.compat.pluginApi` 范围或 `openclaw.install.minHostVersion` 排除了目标核心并且无法解析兼容的替换，它会记录指定通知并继续核心更新。在安装兼容版本之前，该插件可能会保持不可用状态。配置、所有权、模式和核心准备情况检查仍然必须通过。

在新版本的代码运行之前，较旧的更新程序可能仍会拒绝 `plugin-target-unavailable`。使用安装的 [ 手动更新方法](/install/updating/update-methods)，然后从更新的安装运行 `openclaw update repair`。

<Warning>
如果某个精确固定的 npm 插件更新解析到一个其完整性与存储的安装记录不同的制品，`openclaw update` 会中止该插件制品更新，而不是安装它。仅在确认你信任新的制品之后，再显式重新安装或更新该插件。
</Warning>

<Note>
在成功的核心更新后，仅插件的可用性、安装和加载失败将报告为命名的可操作警告。 JSON 保留顶级 `status: "ok"` 并报告 `postUpdate.plugins.status: "warning"`。按照 `postUpdate.plugins.warnings[].guidance` 中的命令进行操作。对于指定插件，请使用 `openclaw plugins update <id>` 重试失败的安装或更新；使用 `openclaw doctor --fix` 解决负载问题。失败的插件操作会尽可能保留以前的有效负载和安装记录，并保留注册表选择、插件设置、enable/disable 选择和活动插槽。插件在修复之前可能会一直不可用。

Plugin finalization re-reads config under the config write lock and retries
publication up to five times. It preserves unrelated edits and accepts changes
that are already applied. If a field being finalized conflicts with another edit,
or publication keeps racing another writer, finalization rolls back its pending
plugin transaction and records a warning with `openclaw plugins doctor` and
`openclaw doctor --fix` follow-up guidance. That warning does not fail the core
update or prevent Gateway recovery. The candidate must contain this repair;
older candidates retain their previous finalization behavior.

安装核心后并重新启动受管网关之前，`openclaw update` 运行强制 **post-core fusion**：它修复丢失的配置插件有效负载，验证磁盘上的每个 _active_ 跟踪安装记录，并静态验证其 `package.json` 包含 JSON 对象及其声明`openclaw.extensions` 条目是可加载的。当包未声明 OpenClaw 扩展时，检查会验证任何显式声明的 npm `main`。无效的包清单和丢失或不可加载的插件有效负载会添加每个插件的警告，同时继续验证其余插件和核心更新。无效的配置快照仍返回 `postUpdate.plugins.status: "error"`，使顶层更新为 `status` `"error"`，并以非零值退出。无效状态、所有权错误、未通过所需的医生或准备检查也仍然是错误。禁用的插件将被跳过，除非它们的记录是受信任的官方同步目标。更改的插件快照会尝试新鲜的 Doctor，并且当请求重新启动时，网关会重新启动并在运行成功之前进行上述核心运行时验证。

插件后 Doctor 执行失败保留其退出原因和可用插件诊断作为运行记录和 `openclaw update status` 中的警告。如果稍后的另一个步骤失败，生成的故障报告将包含经过清理的 **Warnings** 部分。抛出插件配置修复挂钩保留其输入并报告插件名称和修复命令。核心更新可以成功并出现这些警告；所需的状态迁移、拒绝配置写入和未解决的 Doctor 写入保管仍然会阻止完成。

当更新后的 Gateway 启动时，插件加载仅进行验证：启动过程不会运行包管理器，也不会修改依赖树。包管理器的 `update.run` 重启会交给 CLI 托管服务路径处理，因此包替换发生在旧 Gateway 进程之外，而服务健康检查会决定该更新是否可以被报告为完成。
</Note>

扩展稳定核心更新成功后，后核心插件完整性和收敛目标是在确切安装的核心版本上符合资格的官方 npm 和受信任的官方 ClawHub 插件。对于 default/`latest` 意图，OpenClaw 不会查询插件 `@extended-stable` 或回退到 npm `latest`；它从已安装的核心中派生出软件包版本。符合条件的托管释放引脚根据上述恢复规则恢复目录默认值。超出该资格的引脚、显式非 `latest` 标签、第三方软件包、自定义 ClawHub 注册表和其他来源保留其现有意图。为当前插件操作提供的显式选择器优先。

## <a id="package-manager-installs"></a> 包管理器安装

对于包管理器安装，`openclaw update` 在调用包管理器之前解析目标包版本。 npm 全局安装使用分阶段安装：OpenClaw 将新软件包安装到临时 npm 前缀中，让分阶段软件包在 `preinstall` 期间验证主机 Node 版本，并验证其中打包的 `dist` 清单。打包的完成防护将保留在该清单之外，直到 `preinstall` 成功，因此跳过生命周期脚本的包管理器也会在激活之前停止。在 npm 12 及更高版本上，更新程序仅批准分阶段的 OpenClaw 包的生命周期；传递依赖脚本仍然被阻止。然后 OpenClaw 将干净的包树交换为真正的全局前缀。如果验证失败，则更新后医生、插件同步和重新启动工作不会从可疑树运行。

暂存在目标全局 `node_modules` 内使用唯一的 `.openclaw.update-stage-*` 目录，与一次性 npm 重命名剩余内容分开。每次尝试仅尝试删除自己的暂存前缀；剩余的清理不会回收这些阶段。如果中断的更新留下了一个目录，请在删除该目录之前确认没有更新程序仍在使用它。这种分离并不能使同时包交换变得安全。

### Replacing the package directory

The swap publishes the staged package with or without a
[package-publication journal](/install/updating#package-publication-recovery).
On macOS and Linux both ways publish with one atomic exchange (`renameat2` with
`RENAME_EXCHANGE` on Linux, `renamex_np` with `RENAME_SWAP` on macOS), so the
package path names a complete package at every instant, also when the updater,
its managed helper, or the machine dies. The tools that make the call are the
ones the release-directory conversion below uses. The `package-swap` step of the
update result reads `published by an atomic exchange (<tool>)`.

A POSIX npm update that prepared a journal records a publish intent, gives the
candidate the name `previous` inside the journal's recovery directory, and
exchanges that name with the package path. The new package is then installed and
the old one is under `previous`, which is where every recovery reader expects it
after a publication.

An updater killed between those two steps leaves the old package serving and the
candidate waiting under `previous`, with the publish intent still in the
journal. The next `openclaw update`, and `openclaw update repair`, settle that
leftover before anything else. They claim the installation in the recorded
update lease store, which succeeds only once the killed updater's processes are
gone, return the candidate to its own name, abort the publication, and remove
its recovery directory. The old package and its launchers are not touched. The
update prints what it settled and continues, and its result and run history
carry a `package-publication-recovery` warning. The journal's printed recovery
command does the same by hand: `repair` aborts the publication and `retire`
removes the recovery directory.

A killed update usually also leaves the plugin recovery it reserved, which is a
separate check from the publication. `openclaw update repair` settles it and
then finishes what the killed update left: it runs Doctor and plugin convergence
for the installed version and restarts a Gateway the update had stopped.

The next `openclaw update` settles that recovery itself, after the publication,
when nothing needs an operator:

- the installation is a package install, or a source checkout that still holds
  exactly the build the killed update installed (see below);
- the killed update was a command-line `openclaw update`, not one the Gateway
  started, whose recorded process is no longer running;
- the update lease store still holds that process's lease, so claiming the
  installation shows its child processes are gone too. When a restart emptied
  that store, the update instead checks the boot each of that update's
  processes recorded. If every one ran on this same Linux or macOS machine in an
  earlier boot, none of them can still be running, and the update claims the
  installation as usual before it settles anything. When the store exists but no
  longer holds that lease, the update settles the recovery only if that update
  recorded its candidate verified serving and that same version and build is
  still installed. An updater releases its lease only after its own processes
  have ended, and any command that claimed the installation since then proved the
  same. This is how 2026.11.10 ends an update after it loses its plugin lifecycle
  lease: the new version is installed and serving, but the run stays recorded as
  running with its recovery reserved.

It settles the plugin and configuration changes the way repair does. When the
version from before that update is still installed they are rolled back, and
when the Gateway was verified on the version it installed they are kept. The
update prints what it settled, continues, and records an
`interrupted-update-recovery` warning in its run history.

Older in-place Git updaters can leave recovery records tied to a checkout build.
Its version alone does not identify that build. Such an updater records the
commit and build it activates before reserving plugin recovery. The next update
settles that recovery only when all of these still hold:

- the killed update recorded that activation, for the same build its plugin
  recovery targets;
- the checkout is still at that commit and has no local changes;
- its build is complete, was made from that commit, and is that same build.

Then the checkout runs the killed update's build, and the update treats it like
a package install that has the candidate installed. A checkout that was pulled,
edited or rebuilt by hand, or a run recorded by an older updater, keeps the
refusal below. Updates through the Git release layout never reserve plugin
recovery, so they are unaffected.

Some killed updates also leave work that repair finishes and an update that
finds its core already current would skip:

- the killed update replaced the installed version and was not confirmed
  finished;
- it had begun rolling its plugin changes back on the version it installed;
- it stopped the Gateway and never started it again.

In those cases the update then finishes the installed version the way
`openclaw update repair` does: it runs Doctor and plugin convergence for that
version, and restarts and verifies a Gateway the killed update had stopped. This
happens before the update checks for a newer version. That work is recorded on a
separate repair run, exactly as repair records it, because the update's own run
does not exist yet at that point. The update adds an
`interrupted-update-finalization` warning that names that run, prints no
separate result, and then continues. A stopped Gateway is restarted only when
the update would restart it anyway. With `--no-restart` the update refuses,
because the history cannot show whether the killed update or an operator
stopped it. If Doctor, plugin convergence or the Gateway restart fails, or Doctor
maintenance has to wait, the update stops. It names `openclaw update repair` and
leaves the installation as repair would leave it.

Otherwise the update stops with `Update <id> has unfinished recovery`. When
repair can settle the recovery, the message adds the reason and the command:

- **The killed update stopped the Gateway and this update was run with
  `--no-restart`.** Run `openclaw update repair`, which settles the recovery,
  then restarts and verifies the Gateway.
- **The Gateway started the update**, or a managed helper adopted it. Wait if
  the Gateway is still finishing it; otherwise run `openclaw update repair`.
- **An update is still recorded as running** and its process is not known to
  have exited, or another updater holds the installation. Wait for it; run
  `openclaw update repair` if it has stopped.
- **The update lease store no longer holds the killed update's lease**, and
  the store itself is missing or the version and build that update verified
  serving is not the one installed. The store was removed or replaced, or
  another command already claimed the installation. That includes an earlier
  `openclaw update` that claimed it and then refused for one of the reasons above, so a second attempt reports this
  reason. After a restart the update also refuses this way when the boot record
  cannot show the killed update's processes gone: the killed update ran an
  older version that did not record its boot, the machine has no stable
  identity, it runs on Windows or inside a container, or one of that update's
  processes recorded no boot. Run `openclaw update repair`.
- **The recovery could not be settled.** The message includes the cause. Run
  `openclaw update repair`.
- **The installation is a source checkout that cannot show the killed update's
  build.** The message names the reason: no recorded activation, a commit or
  build that differs from it, or local changes. Run `openclaw update repair`.
- **The recovery belongs to another installation.** Run `openclaw update repair`
  from that installation. A pnpm install whose package directory was replaced is the exception below.
- **A dry run** changes nothing. Run `openclaw update`.

Recovery that `openclaw update repair` cannot settle either keeps the plain
refusal without a command.

pnpm gives each OpenClaw version its own package directory, and activation
moves the previous one away. Plugin recovery left by an update that died after
activating therefore names a directory that no longer exists. Both
`openclaw update repair` and the next `openclaw update` settle it from the
installation that replaced it when all of these hold:

- the directory that update recorded no longer exists;
- that update ran from this installation's path, which now resolves here;
- every process that update recorded has exited;
- that update recorded its candidate version serving.

The plugin and configuration changes are then settled as for any verified
candidate: usually kept, but a rollback that had already restored something is
finished instead. A commit that update had already begun is finished even when
a later build is installed, but not when the version from before that update
was installed again. That update's run records a
`warning:plugin-cohort:replaced-installation` entry naming both directories.
The next update still needs the lease proof above. An updater that exited on its
own, rather than being killed, released its lease, so that update stops and
names `openclaw update repair`; run it once, then update again. When any of the
four facts is missing, both commands refuse and say which one; while that
update's process may still be running they say to wait for it.

The updater does not settle the leftover when another updater still holds the
installation, when the lease store is missing or was replaced, when the
installed package or a launcher no longer matches the journal, or when a
different OpenClaw build wrote the journal. It then refuses with the reason and
a next step: wait for the other updater, reinstall, or run the recovery command.
See
[Unfinished publication and rollback](/install/updating#unfinished-publication-and-rollback).

That state is read only with the recorded intent and the recorded identities of all
three directories. A reader that finds the layout without that intent, and the
recovery code of earlier releases, refuses it by its identity check instead of
taking the candidate for the previous package. An updater killed after the
exchange leaves the new package installed, as a killed publication always did
from that point. The exchange tool is a separate short-lived process: when the
updater is killed while it runs, it can still complete the exchange a moment
later, and recovery then reads the publication as published.

Without a journal, the same exchange covers pnpm and Bun, where the directory is
the manager's whole global project, and npm when the journal is not used, for
example with `--reapply-local-overrides`, for a release replaced in place behind
its package link, or for a target without delegated post-core execution. The
staged
directory first takes the backup name `.openclaw.package-backup-<pid>-<time>`
beside the directory it replaces. One exchange then puts the new directory in
place and the old one under the backup name.

An updater killed after the staged directory took the backup name and before the
exchange leaves the old package serving and the new, unpublished one under that
backup name. Nothing needs recovery, and that directory must not be moved into
place. A later update that swaps the package in place removes it with the other
historical package backups once that update is verified. The exchange tool is a
separate short-lived process: when the updater is killed while the tool runs,
the tool can still complete the exchange a moment later, which leaves the new
package in place and the old one under the backup name.

When the exchange is unavailable (a system without the tool, a filesystem that
refuses the call, or a stage on another filesystem), the update still installs
with two moves, and the step reads `published by two moves (atomic exchange
unavailable: <reason>)`. Between the two moves the package path is missing and
`openclaw` cannot start.

With a journal, the candidate returns to its own name, the old package moves to
`previous`, and the candidate moves into place. An updater killed before the old
package moves is settled by the next update as above. If it dies between those
moves, the package path is missing and `openclaw` cannot start from that
installation, so neither `openclaw update` nor `openclaw update repair` can run
there. The managed update helper, when it is still alive, or the journal's
printed recovery command, run with the recorded external runtime, finishes the
publication. An update or repair of the same build that still reaches admission
for that installation publishes the recorded candidate into the gap.

Without a journal, the staged directory returns to its stage, the old one moves
to the backup name, and the staged one moves into place. If the updater dies
between those moves, the old directory is intact under the backup name. Check
the `version` in its
`package.json` first (for pnpm and Bun, in the `openclaw` package inside it):
the backup that holds the previous version is the one to restore. Rename it back
to the directory it was taken from, the package path for npm or the global
project directory for pnpm and Bun, then run the update again. No journal
records this swap, and `openclaw update repair` cannot run while the package is
missing.

Windows, FreeBSD, an npm package link to a checkout, and a staged package that
is itself a link to a checkout keep the two moves and do not attempt the
exchange. The next update from that checkout restores a package link that a
killed update left under the backup name.

After the new package is verified, the updater removes that backup link without
following it. If the filesystem refuses the removal and the link is unchanged,
the update keeps the new package and exits 0. It records a
`package-backup-retention` warning that names the link and any launcher backups
or database snapshots left beside it, because cleanup stops at the link.
Historical package backups from earlier updates also wait for a later update.
A database snapshot left this way is removed by update cleanup after a later
update is verified successful.
The link still names your checkout, which the updater does not modify. After
checking the installation, remove the link itself and not what it names: use
`rm <link>` without a trailing slash, or `rmdir <link>` on Windows, and never a
recursive delete. The other named paths are ordinary directories. A later update
that swaps the package in place also removes the link with the other historical
package backups once that update is verified, unless the filesystem refuses
again. A backup link that was replaced or cannot be read still fails the update,
because the updater can no longer show that the entry is the link it moved
aside.

Rollback after a failed verification still restores with two moves. A restore
killed between them leaves the package path missing and the previous package
under the backup name; rename it back to the directory it was taken from.

### Release directories on OpenClaw-owned prefixes

On macOS and Linux, the prefix that `install-cli.sh` creates
(`<prefix>/tools/node-v<version>`) and the durable service copy at
`<state dir>/npm` keep each release in its own directory. The package path
`lib/node_modules/openclaw` is a link to
`releases/<release>/lib/node_modules/openclaw` in the same prefix. The service
definition, `bin/openclaw`, and the `install-cli.sh` wrapper keep naming the
package path, so none of them changes during an update.

An update installs the new release into a fresh `releases/<release>` directory
and verifies it while the old Gateway serves. After the Gateway stops, it
records both releases on the update run and replaces the link with one rename.
The previous release is not modified. Rollback renames a link to the previous
release back into place, after checking that its version, build, and directory
identity still match the record. A release that another updater rewrote in
place is refused as a rollback target.

The first update with this layout support converts a plain package directory:
the existing directory becomes the previous release in `releases/` and a link
takes its place, then the update switches the link to the new release. The
conversion is one atomic exchange of the directory and a prepared link
(`renameat2` with `RENAME_EXCHANGE` on Linux, `renamex_np` with `RENAME_SWAP`
on macOS), so the package path names a complete package at every instant, also
when the updater is killed. Node has no API for that call. The update makes it
through Node's built-in FFI when the running Node has it (Node 26), and
otherwise through `/usr/bin/osascript` on macOS or `/usr/bin/perl` on Linux
x64 and arm64. The `package-swap` step of the update result says which one ran.

An updater killed before the exchange leaves an unused directory in
`releases/` that holds only a link naming nothing. It is not a release:
`openclaw update status` does not list it, the next update converts the
package directory again, and a successful update removes it once it is a day
old.

When no exchange is available (another platform or architecture without Node
FFI, a system without that perl such as Alpine, or a filesystem that refuses
the call), the update still converts the directory, with two renames: the
directory moves into `releases/`, then a link takes its place. Between those
two renames the package path is briefly missing. If the updater dies there,
`openclaw` cannot start, the old package is intact under `releases/`, and a
leftover `lib/node_modules/.openclaw.release-link-*` link names it. Rename that
link onto `lib/node_modules/openclaw` to restore the installation, then run
the update again.

The release layout is an optimisation, and an update never fails because it
cannot be used. When the new release's `openclaw` launcher is not the link the
prefix already has, when `releases/` cannot be created or is on another
filesystem than the package path, or when the installed package cannot be read
as a release, the update finds this before it stops the Gateway and replaces
the package path with the swap described above instead. The update result
carries a warning that names the reason, and the next update tries the release
layout again.

When the Gateway service starts a path inside a release instead of the package
path (an older OpenClaw writes that when it reinstalls the service through the
link), switching releases would leave the service on the old one. The update
replaces the selected release in place instead, so the Gateway starts the new
version, and its restart reinstalls the service from the package path when the
service definition can be rewritten. The update warns with the
`openclaw gateway install --force` command that binds the service to the package
path if the restart does not. Once the service names the package path, the next
update switches releases. npm global prefixes you
manage yourself, pnpm, Bun, Git checkouts, and Windows keep the swap described
above. A link to a checkout made with `npm link` is not a release and stays on
the swap. A manual `npm install -g` into an owned prefix replaces the link with
a plain directory; the next update converts it again.

A successful update removes an unselected release only when no open update run
names it, no running Gateway holds its lease under `releases/.leases`, and
neither the release nor the link changed in the last 24 hours. `openclaw update
status` lists the active and retained releases.

匹配的安装版本会跳过核心替换，但仍然会聚插件。核心更新还刷新了核心命令完成；完整的插件命令完成重建仍然显式 `openclaw completion --write-state` 运行。

pnpm 和 Bun 在 macOS/Linux 上部署自己的全局项目和启动器，保留管理器的清单、锁和同级包以供回滚。对该全局项目的并发更改将停止激活。 Windows Bun 更新在服务停止之前被拒绝，因为分阶段更新程序无法重新定位其二进制启动器；使用拥有的 Bun 管理器进行 [ 手动更新 ](/install/updating#alternative-manual-npm-pnpm-or-bun)。在激活之前，使用 `--channel dev` 将 pnpm 或 Bun- 拥有的软件包安装切换到 Git 也会被拒绝。分阶段源代码检查暴露当前需要 npm- 拥有的包符号链接；包到包的更新仍然通过所属管理器支持。

The reverse switch is refused the same way when `openclaw` is a pnpm or Bun
global link to the Git checkout (for example after
`pnpm add -g openclaw@link:<checkout>`). Replacing that link changes what the
Gateway's installation path means, so the updater refuses before stopping or
changing anything; the CLI and Gateway keep running the checkout. To stay on the
checkout and follow the channel through its release tags, set `update.channel`
and run `openclaw update` without `--channel`. To switch anyway, run
`openclaw triage` or ask the instance's agent, which can check database, runtime
and Gateway service compatibility before moving the install. This check belongs
to the installed updater; an older updater can still start the switch.

当 npm 包链接指向构建的 Git 签出时，回滚会在恢复链接和启动器之前验证相同的签出和构建。本地源编辑被保留。在更新期间替换签出或重建它可以防止自动回滚；单独恢复链接并不能证明运行时安全。

### <a id="local-packaged-overrides"></a> 本地打包覆盖

Package updates preserve local `dist` edits in a recovery bundle before replacing
the old package. Capture happens after service drain, so edits made while the new
version installs are included. A macOS or Linux swap of a package directory
reads the old package at its path immediately before publication. A swap on
another platform, or of a staged link, captures after the old-tree move, and a
release switch reads the previous release in place. The report names the bundle
under the selected state directory's `update-recovery/` directory. Keep it until
you have checked the updated installation; removal is manual.

默认情况下，更新会安装新包而不重播本地代码。要重播您在更新期间信任的编辑：

```bash
openclaw update --reapply-local-overrides
```

公布内容清单的包记录了文件哈希值和可执行状态。重放需要新包对应的基线和实际字节匹配；上游更改、不安全路径和硬链接目标会阻止重播。冲突会将整个覆盖集保留在恢复包中。未引用的内容散列添加也需要手动恢复。在替换实时包之前，重播会针对私有暂存包运行。发布和恢复拒绝覆盖同时创建的目标。重放并不能确定本地代码仍然与新版本兼容。

没有内容清单的旧包无法区分本地编辑和供应商文件。他们的常规 `dist` 文件将被保留以供手动检查，即使设置了标志，也不会自动重播。为该副本保留足够的可用空间；恢复包不会自动修剪。依赖树和清单元数据不是本地覆盖有效负载。符号链接和其他不受支持的条目可以拒绝更新，包括否则排除的 `dist` 子树中的条目；在重试之前修复这些条目。正常的包管理器权限更改（例如应用安装程序的 umask）不会被视为本地编辑。

保留的覆盖与自动包回滚是分开的。失败的更新仍遵循现有所有权、配置、架构和保留包检查。如果后期编辑使回滚验证无效，请保留指定包备份和覆盖包；该报告不授权重新启动未经验证的安装。

此行为属于已运行的更新程序。在第一次从不包含本地编辑的旧更新程序升级之前备份本地编辑。 Git 签出继续使用现有的 clean-worktree 和 Git 更新规则。
