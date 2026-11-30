---
doc-schema-version: 1
summary: "`openclaw update` 的 CLI 参考（更新、修复和恢复清理）"
read_when:
  - "你想安全地更新一个源码检出"
  - "你正在排查 `openclaw update` 的输出或选项"
  - "您想要在更新后检查或废弃迁移恢复原始文件"
  - "你需要了解 `--update` 简写行为"
title: "更新"
---

# `openclaw update`

更新 OpenClaw，并在 stable/extended-stable/beta/dev 频道之间切换。

Git checkouts and **npm/pnpm/Bun global installs** use the same release updater:
prepare beside the serving version, check with the new code, maintain plugins,
then start a trial under a resident launcher. A candidate that cannot start rolls
back automatically. See [Updating](/install/updating).

PostgreSQL stores whose copy-time estimate exceeds the update window keep
in-place migration, with a recorded warning and without automatic data rollback.
See the [database protection policy](/install/updating).

`--no-restart` leaves the Gateway running and activates the trial at its next
start, using the same database protection policy. The new Gateway performs state
migrations at boot; plugin failures are reported without failing the core update.

The older admission, in-place replacement, and recovery details on this page
remain relevant to the first hop performed by an older installed updater.

Temporary workspaces require a private root and safe ancestor permissions. If the
selected system temp root has a group- or world-writable ancestor without sticky
protection, OpenClaw warns with that ancestor's path and uses private scratch
under the selected state directory instead. The fallback uses the same private-root
checks and does not change shared directory permissions. If both locations are
unsafe, the error names the directory whose owner must restore sticky protection
(`chmod +t` for shared temp directories) or remove group/other write access
(`chmod go-w` for private ancestors) before retrying.
The installed updater must contain this fix; an older release may still need its
temp hierarchy repaired before updating. Shared coordination databases and service
locks keep their existing per-user locations across profiles.

Update checks, activation Doctor, and verification inherit
the managed Gateway's Node heap controls from its effective service command and
`NODE_OPTIONS`. Command-line heap controls take precedence. An empty service
`NODE_OPTIONS` preserves heap controls supplied by the invoking shell while still
clearing inherited preload and debugger flags. This requires the fix in the
installed updater; an older updater cannot inherit it from the candidate it stages.

在 Windows 上，更新会在暂存或更改状态之前检查网关计划任务的主体和运行级别。当前帐户的每用户 `LeastPrivilege` 任务可以从非提升的终端（包括 UAC-filtered 管理员终端）进行更新。即使网关已停止，另一个帐户（包括 SYSTEM）的任务、需要最高权限的任务或真正的任务计划程序查询拒绝也需要 **提升的终端**（以管理员身份运行）。未解决的或组主体遵循本机权限检查。任务查找有自己的 60 秒冷启动限制，每个 `schtasks` 命令有 15 秒限制；停止的操作命名检查或命令，而不是使用更新的完整超时。

如果任务计划程序拒绝在更新准备期间禁用自动启动，则 OpenClaw 会使用相同的提升终端和手动更新指南报告 `windows-task-elevation-required`。明确拒绝会使任务保持不变，因此不会尝试自动启动恢复；在更换安装之前仍然需要禁用防护装置。

服务定义刷新可识别解析为相同 SID 的 Windows 帐户别名。不同的或未解决的帐户仍然受到保护，不会被自动修复。

If service inspection is unavailable, package updates refuse before replacement
when a live Gateway lock identifies the same installation. On Windows, a live lock
PID is enough when its command-line package identity cannot be read.
The public reason is `gateway-stop-unverified`. Stop the Gateway through its
systemd user/system unit on Linux, launchd on macOS, Task Scheduler on Windows,
or its original terminal, then rerun `openclaw update`. For a managed service,
try `openclaw gateway stop`. Run `openclaw gateway status --deep --json` to inspect
the native failure: a missing systemd user bus (often over SSH or in a container),
missing service-manager tools, denied access, and inspection timeouts retain their
specific reason and recovery guidance. Updates without a live lock still continue
on all platforms; an unverified live owner remains protected.

An already-current registry target skips core package replacement and does not
require a Gateway stop for replacement. The registry artifact's schema limits do
not apply when that artifact will not be installed. Plugin, runtime, and service maintenance
still follow their own checks. Explicit package artifacts and installation
rebinding can still require replacement even when version strings match.
These admission checks require an updated installed updater.

Already-current updates also preview supported legacy config repairs through
Doctor, even without `--channel`. After admission, the normal config writer saves
the repair with a backup before plugin maintenance. Unknown fields and repairs
that cannot produce a valid config still refuse with Doctor guidance.

For a global npm installation, OpenClaw prints a short manual alternative
(`npm i -g openclaw@<target> --allow-scripts=openclaw`, then
`openclaw doctor --fix`, then `openclaw gateway restart`); it does not run it
automatically. Follow the complete
[manual update procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)
with the intended release as the target, and run the service commands from an
elevated terminal if Task Scheduler denies access. Per-user Startup-folder installations do not require
elevation for this check. An older installed updater keeps its previous behavior
until replaced; use the elevated or manual path for that first upgrade.

Installations owned by a system package manager skip OpenClaw-managed updates
before npm staging or Gateway shutdown. If ownership inspection fails, the
update continues with a warning; only a confirmed ownership match skips replacement.
A missing package-manager executable is reported as unavailable, without database
recovery instructions. For pacman (including Arch-based distributions), update
with `sudo pacman -Syu` or your AUR helper. For FreeBSD,
use the owning pkg or Ports deployment. Then restart the Gateway through its
service owner. For other service managers, run `openclaw doctor --fix` first.
On Linux, an OpenClaw-managed systemd Gateway backs up and migrates
supported older databases during activation, including after an OS image update
or an `ExecStart` drop-in selects a new source build. Healthy restarts skip this
repair and read cleanly closed agent databases in place instead of copying them;
the shared state database, and a read that fails in place, can still use a
private copy. The running service keeps its existing account, environment, and
state selection; Doctor does not stop or restart the unit from inside it.

Newer, unreadable, or foreign-owned databases remain protected. If activation
refuses state, stop the service and run `openclaw doctor --fix` to inspect the
reported problem before starting it again. Ordinary foreground Gateway commands
continue to require explicit Doctor repair. See
[System-package and image-based installs](/install/updating/update-methods#system-package-and-image-based-installs).
Older updaters must receive this fix through that system package manager first;
a candidate cannot repair an updater that fails before staging it.

自定义 npm 前缀（例如 `~/.npm-global`）可从 npm 的配置前缀和安装的 OpenClaw 启动器中识别。 `~/.npmrc` 中配置的前缀不需要匹配的 `NPM_CONFIG_PREFIX` 环境变量。如果无法识别所有者，CLI 会在其指南中包含检查的包、前缀和启动器路径以及包管理器检查结果。安装检查还报告根、Git 元数据、`node_modules` 布局和服务单元目标（或未检查的原因）。无法识别的根目录会跳过目标预检并发出命令来定位所属安装。

在暂存之前停止的旧更新程序无法使用此修复。对于已知的 npm 安装，请明确为该更新提供其配置的前缀：`NPM_CONFIG_PREFIX="$(npm prefix -g)" openclaw update`。

未检测到程序包管理器所有者的安装会记录 **skipped** 更新，成功退出，并使网关保持运行状态。对于 Docker/container 映像，拉取或构建新映像并使用相同的 state/config 挂载重新创建容器。对于独立或提取的 tarball 安装，请使用原始方法重新安装； Yarn 全局安装必须使用 Yarn 进行更新。 CLI 显示下一步操作。现有配置文件也会将其记录在更新历史记录中，并将其作为 `run.origin.nextAction` 包含在 JSON 中。使用 `--json`，新的配置文件会向 stderr 发出指导，并且不会为跳过的更新创建状态数据库。这些非结果不会运行回滚验证或提供更新失败报告。

After durable success, updates automatically retire eligible superseded recovery
copies through the state owner. Once the update's Gateway health verification is
recorded, this includes the update's own original-state capture and the Doctor
migration originals it produced; without that verification, for example after
`--no-restart`, the current update's rollback generation stays until a later
update. Create a [verified backup](/install/updating/rollback-and-recovery#before-updating-create-a-verified-backup)
first if you want a downgrade path.
A failed update that stopped before repair or activation does the same and also
retires its own original-state capture if it took one, since nothing it captured
changed. An update refused before its first state change took none.
Cleanup warnings never fail or roll back the successful update. Manual
`openclaw update cleanup` remains available for inspection and retry; see
[recovery retirement](/cli/update/repair-and-recovery#update-cleanup).

Compatible Node 24.16.0+ on 24.x and 26.1.0+ remain accepted. If the updater or selected service Node is below the recommended security patches (24.22.1/26.12.1), update prints a prominent warning and continues; this recommendation alone does not reject the update. SQLite capability and target-package compatibility checks still apply. Run `openclaw security audit` to review the local Node security-patch warning.

## <a id="usage"></a> 用法

```bash
openclaw update
openclaw update status
openclaw update repair
openclaw update cleanup --dry-run
openclaw update wizard
openclaw update --channel extended-stable
openclaw update --channel beta
openclaw update --channel dev
openclaw update --tag beta
openclaw update --dry-run
openclaw update --no-restart
openclaw update --yes
openclaw update --accept-capabilities
openclaw update --json
openclaw --update
```

`openclaw --update` 会重写为 `openclaw update`（对 shell 和启动器脚本很有用）。

Invalid configuration reports `invalid-config` before database schema inspection.
An unreadable configuration file or failed configuration loading step instead
reports `config-read-failed`, with a recognized filesystem error code when available.
An ownership refusal during loading includes the `gateway-ownership-unverified`
failure fact and advises stopping the recorded Gateway before retrying. Active
maintenance instead reports `gateway-maintenance-busy` with wait or stop guidance.
Neither diagnostic includes the recorded holder's private details.
For supported package targets, the candidate makes that
decision after private staging; see [Candidate-owned admission](#candidate-owned-admission).
The local diagnostic identifies invalid fields and recommends
`openclaw doctor --fix`, followed by correcting any remaining errors. A dry run
keeps this guidance in its JSON `notes` without changing the configuration, even
when the authored file cannot be parsed. In that case, preview leaves the database
engine unresolved instead of assuming a backend; actual updates still refuse admission.
For malformed source, text and JSON previews do not inspect runtime databases or
create profile, cache, or scratch artifacts. They do not save diagnostic reports.
Package-manager probes that create caches wait until the source is readable.
Native ownership and recovery refusals still apply. Previews with readable
configuration retain their existing diagnostics.
Public failure reports retain the rejected schema area, such as `gateway.*`,
while hiding operator-defined keys and rejected values. Admission still runs
when the selected package version matches the installed version; the no-op
decision follows validation of the selected artifact and live installation.
When switching channels, Doctor can prepare a read-only projection of supported
legacy fields for database checks. Each projection stays bound to its original
config bytes and include files. If the managed service uses another profile,
caller and service projections remain separate; inspecting the caller does not
rewrite its configuration.
Guided recovery recognizes the saved config failure after a later successful
update and still verifies the installed runtime and Gateway readiness.

2026.9.4 更新程序将此情况报告为 `database-schema-preflight`，并且即使在解析 npm 目标后也可以显示 `mode: unknown`。在另一次更新或试运行替换最新历史记录之前，运行 `openclaw update status --json` 并检查 `lastRun.origin.nextAction` 和 `lastRun.target` 记录的原因和目标。候选版本无法修复在暂存之前拒绝的已安装更新程序；重试之前更正配置。

没有准入修复的更新程序首先在 2026.7.2-beta.5（包括 2026.6.34–2026.6.35 和 2026.7.33–2026.7.35 扩展稳定产品线）中发布，在使用 `plugins.load.paths: plugin path not found` 进行暂存之前也会拒绝；恢复丢失的自定义插件目录或在重试之前删除其配置的路径。 `openclaw doctor --fix` 可以修复已识别的捆绑路径别名并保留不相关的自定义路径。

更新准入将其父任务丢失的孤立 `task_delivery_state` 行识别为可修复。当它可以获得Doctor的所有权围栏时，它会在创建更新历史记录之前运行相同的[保留优先恢复](/reference/database-schemas/integrity-and-recovery#doctor-reports-orphan-task-delivery-rows)。恢复及其账本条目一起提交；该条目记录行数和恢复目录。实时网关所有者、只读存储或失败的保存会阻止修复并报告 `openclaw doctor --fix` 作为下一步操作。其他外键违规和结构损坏仍拒绝入场。 `--dry-run` 报告可修复情况，但不恢复行或为拒绝的预览创建更新分类帐条目。

安装的 2026.9.4 更新程序在更新自身之前无法使用此恢复。如果它因数据库完整性错误而拒绝，请手动安装纠正版本并运行 `openclaw doctor --fix`。

服务恢复和清理完成后，失败的更新和修复尝试进入 [ 恢复分类 ](/cli/update#recover-a-failed-update)。在移交所有权或报告完成之前，预检和最终确定会加入承认的命令清理。如果清理无法确认工作已停止，则更新程序将保留任何获得的所有权和恢复工件，并跳过自动服务补偿和修复。检查 `openclaw update status` 并在重试之前解决挂起的执行。修复仅解决属于其医生的本机命令。另一位博士保留的命令被记录为外国监护，其博士 PID，不会使完整的博士感到不安。当任何实时命令声明存在时，安装替换仍然被阻止。如果保留生成的命令的保管失败，Doctor 会保留其进程标识并在解决其保留之前停止该命令。没有记录身份的保留仍然会阻止恢复；重复修复并不能证明它已停止。经过验证的回滚不会自动启动分类：上一代再次运行，并且报告将失败的检查保留为原因。交互式更新提供了 diagnose/report 菜单，默认选择 **Exit**。拒绝或取消会保留失败更新的非零退出状态。 JSON、非交互式、`--yes` 和托管服务切换调用在回滚后不会提示。

The release-update run settles once after required plugin maintenance. Its CLI,
status and final notice use the same summary: the version serving, any failed
plugin step, and its exact recovery command. Plugin failures do not change a
successful core update into a failure or trigger rollback.

当另一个进程持有状态数据库写入器时，更新驱动程序会提供其工作支持的阶段和进度写入最多两分钟以获取写入器。当事务开始时，这种延长的等待就结束了；网关和其他呼叫者保留正常的五秒预算。仅进度收据最多等待一秒，然后发出警告并继续，而不声明已保存的收据。如果预算到期，则需要编写报告可操作的争用。此修复程序必须存在于已安装的更新程序中，以保护其运行的下一个更新。

Exit 始终等待已接受的状态操作、挂起的数据库打开以及实时工作线程引用的解决。结算后，retained-worker 本机关闭和线程终止有 10 秒的报告宽限期。 Expiration 记录警告并继续等待实际的 Native 退休；它不会放弃工人或强制进程退出。保留的运行时将保持所有权，直到退休解决，然后仍然可用于以后的清理。命令的记录结果将被保留。此保护属于已安装的更新程序：安装包含修复程序的版本可使其执行该版本的下一次更新。

在更新替换这些文件之前，可执行文件 CLI 会保留其共享状态和工作清理代码。较早安装的开发版本可以成功完成更新，然后在 CLI 清理期间以 `ERR_MODULE_NOT_FOUND` 退出。将`openclaw update status`与新安装的CLI进行检查，以区分退出失败和记录的更新结果；安装的驱动程序在执行下一次更新之前需要修复。

较新的软件包保留已发布的 2026.10.1 更新程序的清理入口点，包括其原始的待处理队列，以便第一次升级可以正常完成。这种兼容性涵盖已发布的包，而不是任意的开发构建文件名。

在替换包时，从安装内部进行更新会使捕获的路径锚定到调用目录。更新程序为后台工作人员保留有效的工作目录，并在原始目录仍然存在时恢复原始目录。此保护也属于已安装的更新程序；新候选人无法更改旧驱动程序的工作目录。

当网关处理请求时仪表板更新失败时，网关会记录一条警告，其中包含公开原因和安全错误摘要。成功和有意的无操作更新日志保持不变。这仅影响网关日志记录，而不影响已安装的更新程序、回滚或仪表板 RPC 响应。

After a final interactive update failure, **Diagnose update failure** and
**Report update failure** are separate choices. Reporting first shows the exact
sanitized issue body and defaults confirmation to **No**. After confirmation,
OpenClaw checks the GitHub CLI's active `github.com` account with a silent,
read-only request, then searches for the exact report before creating an issue.
If a matching issue is found, OpenClaw returns its URL instead.
The report is prepared from the failed
update's recorded outcome and steps; no separate report file or publication receipt
is saved. If the CLI is missing, authentication is unavailable, or GitHub rejects
the upload, OpenClaw returns to the previous action menu.
Fix the problem, then choose **Report update failure** and confirm
again to retry the same report, or choose **Report in browser** to review and
submit it with your browser's GitHub account. The browser choice is available
when the prepared report fits a prefilled link and no uncertain upload is pending;
it does not require the GitHub CLI. Completed update and Doctor checks are not
rerun. Preparation or submission errors also return to the menu. An uncertain
upload stays pending: **Check report status** looks for the existing issue without
creating another one, and no browser handoff is offered.
Successful submission, explicit exit, and cancellation retain their normal
behavior; Diagnose runs only when selected explicitly.
The Control UI uses the same recorded run and requires confirmation before
submission. After an uncertain creation result, OpenClaw checks for an issue
matching the exact report. If neither a verified issue URL nor a definitive
rejection is available, the report stays pending with no replay link because an
issue may already exist.
`--yes`, `--json`, non-interactive runs, and managed-service handoffs never
submit a report.

For admitted updates, unexpected exceptions retain a bounded, redacted error identity and source location
in update history, along with the operation reached and the installation and target
facts resolved so far. Failure reports include the initiating action and the owner's
recorded rollback outcome. Failed steps use stable identifiers such as
`candidate-recovery`, `activated-gateway-startup`, and `post-install-verify` in
the report body and issue title; command arguments and private paths remain redacted.
Snapshot errors identify the active database, execution approvals, or plugin phase.
Snapshot watchdog failures also retain the last progress event, its age, and the
last database's page count, copied bytes, and copy time in saved stderr and
`openclaw update status`. The watchdog's byte estimate describes the total snapshot
input, including plugins; it is not the size of the database active at timeout.
Phase-only progress, such as plugin inventory after the shared database copy,
replaces the active phase without losing the last database's copy counters.
Schema inspection failures put recognized worker error codes and causes before private
source context, including causes after warning lines, so they survive redaction. Saved
diagnostic lines omit a path and its trailing text, including quoted paths whose filenames
may themselves contain spaces or quotes.
A completed database snapshot does not establish that later plugin paths are readable;
inspect the source path and filesystem error named by the failing phase.
A failure during installation or target resolution keeps
that resolution step visible. Older updater processes cannot recover details they
already discarded; a report generated by newer code only includes facts that were
recorded by the updater that handled the failure.

托管更新会在更新历史记录中保留已完成的子项的拒绝原因和失败详细信息，即使其通知已被使用。设置→更新读取相同的记录事实。对于 `update-recovery-pending`，检查保留的激活诊断并遵循其准确的恢复命令；最初的回收所有者仍然决定修复或报废是否安全。未产生可用结果的子项将报告为 `managed-service-handoff-failed`。服务停车前的拒绝不会影响服务网关。

Npm 安装失败会在更新历史记录和审阅的报告中记录已识别的错误代码（或 `unknown`）以及经过清理的 `npm ERR!` / `npm error` 行摘录。现有历史格式最多保留5行，每行200 UTF-8字节；权限指南保留其中一项。在记录摘录之前，会对主路径、凭据和经过身份验证的注册表 URL 进行编辑。对于 `EACCES` 或 `EPERM`，选中 `npm prefix -g` 并以对该前缀具有写入权限的安装帐户运行更新。对于 `ENOSPC`，前缀和 npm 缓存卷上的可用空间。对于 `E404` 或 `ETARGET`，检查配置的注册表和请求的版本或标签。生成的报告包括适用的下一步。已经运行的旧更新程序无法从其候选包中获取此诊断捕获。

在 Windows 上，临时锁定的实时包可以阻止更新程序将其重命名到其备份位置。更新程序以有限回退方式重试 `EPERM`、`EBUSY` 和 `EACCES`（16 次尝试，最多等待 57.75 秒），将每次重试记录为警告。如果重命名仍然失败，则失败会命名两个路径并将已安装的包保留在原处。关闭保存该安装的进程并在重试之前检查其权限。此保护属于已安装的更新程序；新的候选者无法将其添加到已经运行的旧更新程序中。

## <a id="immutable-release-installations"></a> 不可变的发布安装

明确采用的 Linux 安装可以使用 `openclaw update` 准备和激活密封释放。它的根包含 `releases/<full-commit-sha>` 和选择运行代的 `current` 符号链接。仅匹配的目录布局并不授予更新所有权。

Preparation resolves official `main` once, or accepts an exact
`--sha <40-hex-commit>`, builds off-path, verifies and seals the candidate, and
records its preparation. Preparation failure leaves the serving generation in
place; an already-current target skips the build. Default update builds include
the Plugin SDK declarations required by the sealed generation's package exports.
Existing adoption records remain preparation-only. Native activation requires explicit
`adopt-immutable --enable-activation` consent recorded in the installation's
control database. No `openclaw.json` option enables it. `--no-restart` keeps an
enabled installation preparation-only for that invocation.

Preparation reuses Git objects from the verified current release while fetching
official `main`, so the network transfer contains only missing objects. A failed
fetch retries once in the same staging repository, with a separate five-minute
budget per attempt. Interrupted pack transfers restart the missing pack, not the
installed history. Before building, preparation copies the reused objects into
its own store; the prepared release retains independent Git objects.

When a separate build account and toolchain are adopted, immutable preparation uses them.
The build account must differ from the runtime account, have no supplementary
groups, and match the recorded numeric identity. The updater runs dependency
installation and builds in a restricted systemd service with a private home,
temporary directory, memory limit, and task limit. Its environment excludes the
runtime account's credentials and its filesystem view protects runtime state,
service definitions, and existing releases. The updater waits for the entire
build cgroup to stop before copying and sealing the new generation as root.

Build storage admission and the runtime account's write/quota probe run
separately. A failed admission, installation, build, or process-settlement check
leaves the existing service and `current` pointer unchanged. Uncertain process
settlement retains the build scratch for inspection. Installations without an
adopted build identity use a non-root operator account in the same private staging
area and restricted systemd service. A non-root caller uses its own account and
toolchain search path. A root updater resolves the installation's non-root service
account or recorded directory owner and uses the verified service toolchain path.
It never runs candidate dependency installation or build scripts as root. If no
non-root owner can be resolved, preparation refuses before changing the installation;
run `openclaw update` as the service user or provision the isolated build account.

At account selection, each fallback build warns that the isolated build account is
missing and names the account, UID, and GID it will use. The sealed
`dist/build-info.json` records `immutableBuild` with `builtBy: "operator"`,
`isolation: "none"`, `account`, `uid`, and `gid`; status and Doctor report these
recorded facts. The build uses a clean environment and private home and temporary
directories. Exact-SHA verification, process settlement, materialization, and
sealing still apply. Malformed or unreadable build-account descriptors refuse
preparation rather than silently selecting the fallback.

Build-account provisioning remains staged and has no supported CLI command or
`openclaw.json` setting yet. Updates can use the non-root fallback; this section will carry
provisioning instructions when that workflow becomes available.

`--drain-timeout <seconds>` sets the immutable drain budget independently of
`--timeout`, which retains the candidate check and readiness phase budgets. The default drain
budget comes from the existing restart deferral policy (300 seconds). Drain
completes immediately when ready; after its budget,
the native suspension owner can interrupt ordinary work while preserving
unresolved write custody. For a 30-second drain, use `--drain-timeout 30`.
The flag is rejected on mutable installations.
After native service inspection, the updater asks the Gateway to commit shutdown
under the original suspension. An expired or resumed suspension refuses that
handoff. Once committed, the host owns one-way shutdown; resume and lease expiry
cannot reopen admission while native stop waits for dispatch.
The stable launcher reads the same activation record before starting a Gateway.
Stop and pointer-publication phases block supervisor replacements from admitting
work; the native owner explicitly authorizes startup after publication.

When enabled, the native updater drains through the Gateway suspension owner,
stops the old service, publishes `current` under a fenced activation record,
starts the selected generation, and verifies its process, build, authenticated
health, core HTTP readiness, and plugins. Channel-only outages remain named
warnings while `/readyz` retains its actual HTTP status. Build and install work stay outside
cutover. Startup responses with `status: "starting"`, including agent database
inspection, keep the readiness wait open within its bounded budget. An
inconclusive check retains the recovery record; it does not establish failure.
Candidate-authored additive startup config migrations require matching config
audit evidence and preserved policy. Other config or state identity changes
refuse completion.

负载减慢更新速度；它不会建立激活失败。对于使用捆绑的托管发布控制器的部署，在运行隔离模型标记之前，接受会等待代理数据库准入、关键启动 sidecar 和响应主线程。可配置的验证预算默认为十分钟。在选定的网关证明准备就绪、响应能力和未更改的进程身份后，标记分派超时可以在该预算内重试相同的幂等性密钥。回滚接受需要同样的耐心。崩溃、错误的构建或身份、腐败、错误的标记回复、失败的健康检查或在预算到期之前从未解决的准备情况仍然是真正的失败。

Verified activation retires the operation record. A real activation failure may
restore the sealed predecessor when the protected state remains compatible;
rollback retains a resumable record. This slice does not rewind migrated
databases or collect release directories. It supports matching database schema
contracts only; incompatible migration requirements refuse activation before
drain. Before drain, the updater loads the candidate's recovery runtime
(`update-migrated-finalize --check`) and refuses a candidate that cannot load it.
Gateway startup is proven live: the selected Gateway must reach readiness with the
expected generation, or the updater restores the predecessor. No live Doctor or
optional NOCOW rewrite runs inside this activation. Readiness verification does
not dispatch a model marker turn.
JSON distinguishes preparation
(`prepared`) from activation (`succeeded`, `rolled-back`, `pending`, or `error`).
`pending`, `rolled-back`, and `error` return a nonzero exit status.

`openclaw update --dry-run` 报告不可变目标，无需采用、准备或发布。 `openclaw update status` 包括当前和准备好的生成身份和激活启用。其不可变收据字段也可在 `--json` 中的 `update.immutable` 下使用：

- `prepared` 标识密封的候选者，而不是接受的激活。
- `activation` 识别保留恢复：操作 ID、阶段、前一个和候选 SHA、可选 `failure` 以及使用记录的外部 Node 和保留助手的确切 `recoveryCommand`。显示已知的故障原因代码；其他存储的错误文本替换为 `details-withheld`。
- `lastActivation` 为历史验证：操作 ID、`outcome`、`selectedSha` 和 `verifiedAtMs`。文本状态标签 `succeeded` 为 **accepted**，`rolled-back` 为 **restored**；恢复可用性并不代表候选人成功。其可选的`gateway`包含经过验证的`version`、`buildId`、`pid`和`bootId`。没有这些字段的旧收据仍然可读。

这些事实来自安装记录，因此新的 CLI 观察者可以在更新程序退出后读取它们。他们不会探测当前进程或授予激活权限。即使 `lastActivation` 记录已恢复的可用性或较旧的已接受更新，保留的 `activation` 仍处于等待恢复状态。

不可变准备不会切换存储的通道并拒绝 `--tag` 等包目标。 `--sha` 仅适用于采用的不可变安装。网关 `update.run` 仍需要 root 安装所有者在网关服务 cgroup 之外运行 CLI；它不会提升聊天请求。 `update repair` 将不可变恢复定向到 `update recover`。

Before an immutable activation stops the serving Gateway, the updater prewarms
the candidate's Node compile cache as the service account at its final release
path. This imports the Gateway graph without starting a server. The existing
build-ID cache namespace and disabled-cache setting still apply; a failed
prewarm is advisory and ordinary cold startup remains available. Mutable package
updates do not prewarm: staging paths change during activation, and compiling
again at the final path would add work during downtime.

不可变状态和试运行也解释了迁移覆盖范围。 JSON 在状态中暴露 `immutableCoverage`，在试运行中暴露 `coverage`。报告清单默认、配置的外部和注册的代理存储，包括缺少的路径和注册表的原始路径别名。它报告已声明的插件迁移资源以及未声明资源的警告。外部路径被识别；他们的存在并不能建立候选人移民支持。

对于已准备好的目标，检查会比较当前包、候选包和准备收据架构合同，并根据该目标显示每个商店的架构版本。诸如代理模式 24 → 25 之类的交叉指出了不可变激活在耗尽之前拒绝它的原因。未准备好的 SHA 具有 **unknown** 目标覆盖率：检查不会获取、构建或引导它。匹配的模式版本不是物理模式、备份、迁移或激活就绪证明；插件迁移覆盖范围仍然未知。

实时库存使用所采用服务的有效环境和配置。如果无法读取这些内容，报告将保留可用的准备事实并解释库存缺口。作为安装所有者运行检查以获得完整的服务可见性。数据库检查使用私有草稿副本保留实时 SQLite 工件，这些副本随后会被处理；大型商店可能会使这种只读检查变得昂贵。它不会迁移数据、写入配置、启用激活或停止服务网关。

服务网关必须支持承诺的暂停切换。新的 CLI 无法将该功能添加到旧的正在运行的进程中。对于第一次本机激活，请让现有安装所有者准备并激活包含此功能的一个桥接版本。仅在过渡期间保留其采用准备。桥接正常且之前的更新程序已稳定并停止调度后，从服务版本启用本机激活：

```bash
sudo /usr/bin/node /opt/example/current/dist/index.js update adopt-immutable \
  --root /opt/example \
  --service example.service \
  --account openclaw \
  --state-dir /var/lib/example \
  --config /etc/example/openclaw.json \
  --runtime /usr/bin/node \
  --previous-updater-stopped \
  --enable-activation
```

仅在前一个更新程序已解决并停止调度后才以 root 身份运行采用。该确认不会为您停止另一个更新程序。采用验证现有的 systemd 单元、固定的非 root 服务帐户、显式有效的 state/configuration 路径和可选的 `--profile`、外部 Node 可执行文件，并在记录所有权之前密封当前一代。现有的 systemd 环境文件通过本机服务读取器读取。不支持具有不同文件系统根、动态帐户或命令行配置文件覆盖的服务。本机激活需要 cgroup v2，以便更新程序可以验证旧服务及其后代是否已停止。采用永远不会编辑或重新启动服务。省略`--enable-activation` 仅用于准备采用。要启用早期仅准备采用，请使用标记重新运行原始采用命令；安装和服务标识仍然必须匹配。对于现有所有者激活桥接的仅准备采用，显式启用会在验证密封代和实时桥接过程后协调所选代。它保留了前身并保留了所有其他安装绑定。精确打包的 v1 启动器以原子方式备份和升级；自定义或修改的启动器将被保留并被拒绝。已启用的记录从不接受外部指针更改。

在服务 cgroup 之外，以 root 身份准备并激活下一代经过审核的一代。它必须与执行本机切换的桥接版本不同：

```bash
sudo /usr/bin/node /opt/example/current/dist/index.js update --sha <candidate-sha> --no-restart
sudo /usr/bin/node /opt/example/current/dist/index.js update --sha <candidate-sha> --drain-timeout 30
sudo /usr/bin/node /opt/example/current/dist/index.js update recover --root /opt/example
```

在耗尽之前，激活会在安装同级控制目录的 `recovery-<sha>` 路径下为每个源 SHA 准备一份其调用运行时的独立密封副本。其`recovery.mjs`启动器使用采用的外部Node和相同的本机恢复所有者。在没有候选者或私有部署检查的情况下，它仍然可以执行。切换期间没有运行时复制或构建。

`update recover --root <installation-root>` 在继续之前协调保留的指针和服务效果。它验证健康的选定候选者或恢复的前任者，并废弃该记录而无需再次重新启动。如果 `current` 需要恢复，请从保留的不可变能力生成中运行它。待处理和回滚结果还会打印精确的 `Recovery:` 命令，并在 JSON 中包含 `recoveryCommand`。当发布目录不可用时使用该独立助手；保留其控制目录和密封运行时。 `--timeout <seconds>` 边界准备状态观察； `--json` 返回结果和收据行，而不将散文混合到标准输出中。恢复也接受`--drain-timeout`；它仅适用于必须停止不健康服务的情况。健康的恢复永远不会耗尽或重新启动服务过程。在恢复等待期间保留记录和保留的版本。如果恢复重试已停止的候选并确认另一个启动失败，它将使用与激活相同的受保护前置回滚。候选人仍在开始或不确定的检查仍悬而未决。如果更新程序在关闭提交后中断，网关仍会完成关闭。保持独立的恢复命令可用：恢复会观察supervisor是否重新启动前任或服务停止，然后再采取其他操作。丢失的切换回复永远不会授权盲目的本机停止或回退到旧的可逆切换。

更新程序崩溃后，恢复可以修复安装控制或其本机执行程序租约中的热 SQLite 回滚日志。它首先验证私有恢复副本并获取当前所有权，然后再允许 SQLite 修复源。普通更新和状态读取不会执行该修复。修复仅准备的元数据永远不会启用激活。

[不可变更新设计](/reference/team-immutable-update-design#three-proposed-prs)记录了准备、激活和恢复合同。安装不可变版本后，现有已发布的更新程序需要明确采用；候选代码无法更改较旧安装的更新程序的行为。

## Build a local update tarball

To test a source checkout with an installed copy of OpenClaw, run these commands
from the checkout root:

```sh
pnpm install --frozen-lockfile
node scripts/package-openclaw-for-docker.mjs --allow-unreleased-changelog \
  --output-dir "$HOME/openclaw-local-update" --output-name openclaw.tgz
```

The helper builds OpenClaw and bundles its workspace dependency, `@openclaw/ai`.
Don't use plain `npm pack` from the checkout: a `workspace:*` dependency in a
source archive won't resolve when npm installs it outside the workspace.

Run the installed CLI from the directory containing the finished tarball:

```sh
cd "$HOME/openclaw-local-update"
openclaw update --tag ./openclaw.tgz
```

## <a id="candidate-owned-admission"></a> 考生自有入场

For package-manager updates, `openclaw update` privately stages the selected
package once, then lets that candidate decide whether the live installation can
be updated. Registry targets and [local update tarballs](#build-a-local-update-tarball)
use the same flow. The stage is reused for verification, the candidate check, and
activation; a refusal or pre-mutation failure removes it and leaves the installed
package and serving Gateway in place. After admission and package verification,
a matching installed version and artifact build identity remain a no-op unless
the update needs to replace the installation method or a separate serving root.
The temporary candidate is removed without activating it.

When replacement is needed, the updater retains its running worker files before
changing the installed package. Ordinary files use hard links, with a copy
fallback when linking is unavailable. If a linked file's identity changes, its
size, mode, and content must match the inventory. A mismatch discards that runtime
as a rollback source and logs the path and failed check; the update continues
without using the unverified tree. Writes through the same inode remain best effort.

When the filesystem refuses a hard link, the updater warns once with the number
of affected files and the first error code, and the `updater-runtime-retention`
diagnostics carry the same `linkFallback` count and code. `EXDEV` means the
updater temporary directory and the installation are on different filesystems
or subvolumes, which an explicit `TMPDIR` can cause. `copied` counts every file
published without a hard link; it does not separate clones from byte copies.

SQLite 只读工作线程通过安装后验证使用保留的生成，即使在包管理器删除了以前的包路径之后也是如此。更新程序在返回之前加入这些工作人员。它记录已完成的运行时预测，以便由下一个符合条件的更新或 `openclaw doctor --fix` 进行清理，因此递归删除不会延迟最终结果后的命令退出。清理会保留投影，而另一个 OpenClaw 进程可能仍会使用它们。已安装的较旧更新程序（包括 2026.9.6）仍运行其原始工作启动代码；安装更正的候选者无法修复第一跳。

当仅保留被忽略的 `node_modules` 目录时，源更新会保留已停用的工作区依赖项链接。旧版安装的更新程序在 `updater-runtime-retention` 处失败，需要在重试之前在其运行代码中进行此更正；新的候选人无法修复之前的步骤。

Installed updaters up to 2026.10.7 and the 2026.10.10 betas retain their runtime in the update process
and, after any second without a completed entry, rescan the whole retained tree
to measure progress. On a busy or slow disk, `updater-runtime-retention` can take
several minutes for a global install of about 45,000 files while still advancing;
let it finish instead of interrupting the update. Newer updaters retain in a
private worker bounded by the update deadline. The candidate does not take part in
this step, so a newer target cannot speed it up.

运行时保留不包括全局模块目录中更新程序拥有的包备份，包括指向源签出的备份符号链接。较旧安装的更新程序（例如 `2026.9.6`）仍然可以遵循保留的 `.openclaw.package-backup-*` 链接，并因主机拥有的插件链接错误而拒绝更新。在重试之前，将该历史链接保留在全局模块目录之外，保持其已解析的目标不变。不要删除其源签出或移动属于活动或未解决的更新的备份。

安装的更新程序会在运行其挂起的生命周期脚本之前读取候选者的 `package.json`。 `openclaw.updateAdmissionProtocol: 1`发布内部准入命令。读取此标记不会执行候选代码。在候选准入过程开始之前，托管服务预检仍会在已安装的更新程序中运行。

The same release metadata can declare
`openclaw.databaseEngines: ["sqlite", "postgres"]`. This optional field does not
change `updateAdmissionProtocol: 1` or its comparison rules. An absent field means
`["sqlite"]`. When physical anchors show that any installed store uses PostgreSQL,
the installed driver checks the selected package or Git target for `postgres`
before mutation. A target that lacks it is refused with `database-engine-preflight`:
reverse-port to SQLite with the current compatible binary before updating, or
stay on the current version. See [Database engines](/reference/database-engines).
SQLite-only installations keep the existing admission path and do not require
the field. Candidate admission cannot override this installed-driver protection.

Targets also declare supported PostgreSQL families in
`openclaw.postgresFamilies`. Mixed installations and explicit family overrides
require the candidate's existing admission checks to accept the complete family
selection before mutation; `databaseEngines: ["postgres"]` alone is insufficient.
Preflight uses the effective shared-state engine for registry and plugin facts,
and each agent store's physical engine for its schema inspection, including
retained stores and disabled plugins. Updates preserve the default and family
overrides; they never implicitly port a family. `openclaw update --dry-run`
previews the flow using installed checks; it does not stage a package or run
candidate admission, so candidate family compatibility remains pending.

| 所有者                                | 检查和操作                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 候选人拥有（通过 `update admit`） | 使用候选架构配置 read/validation（候选 Doctor preserves/handles 的缺失路径样式问题为 `admit` + 警告）、针对显式安装根的数据库架构预检、插件可用性预检。 Node 发动机比较仅供参考（`ok` 或 `warn`），不能拒绝入场。 |
| Installed-owned (unchanged)          | Run admission/ledger, executor lease, managed-service preflight (ownership/ancestry), Node runtime selection/provisioning, directory permissions, npm/pnpm lifecycle policy, staging/verify/candidate check/swap/post-core.                                                                                                              |

候选人使用相同的选定配置文件、状态目录、配置路径和环境以只读方式检查实时安装。它不获取租约、写入历史记录、运行 Doctor 修复、启动网关或接收更新执行权限。因此，丢失的自定义 `plugins.load.paths` 条目可能会产生准入警告，同时保留配置的路径和插件配置字节。入场并不承诺修复这条道路。

当候选人的 Doctor planner 生成完全有效的配置时，旧插件配置（例如 Discord 的嵌套 `dm.policy` 和 `dm.allowFrom`）会被承认并带有警告。准入检查预计的数据库目标，同时保留原始配置和状态字节。正常的更新时间Doctor仍然拥有保存修复、备份和回滚的权利。

有效的 `admit` 判决仅替换其报告的候选人拥有的检查。已安装的 Node 预检始终运行以进行软件包更新，包括在出现信息性 Node 警告后选择或私有配置兼容运行时。有效的 `refuse` 判决通过通常的突变前错误和 JSON 输出来报告候选人的原因和下一步行动。历史记录在 `candidate-admission` 步骤中记录检查。安装的更新程序在接纳后继续拥有更新，包括每个变更。

Without `--timeout`, the candidate's allowance grows with the measured size of the
SQLite state it inspects, capped by the update step deadline, so a large state
database does not fall back merely because admission took longer than a small one.

If the marker is absent or invalid, the updater uses its installed admission
checks and records `update-admission-unsupported-target`. If the candidate times
out, crashes, or returns no valid protocol-1 verdict, it records
`update-admission-fallback` and uses those same installed checks. When stdout is
not one JSON document (`malformed-json`), the warning ends with a bounded,
redacted excerpt of the first stdout line. These warnings
are informational; the installed checks determine whether the update proceeds.
Both warning steps retain their identity, status, and timestamps when history
compacts at its 128-step or 16 KiB limit. Warning text can be compacted to fit
that limit. This requires no migration and does not change admission decisions.

使用 `--admission installed` 强制安装检查。默认选项为`--admission auto`；该选项没有环境变量形式。 `--dry-run` 始终使用已安装的检查，并且不会暂存包或调用候选人准入。 Git/source 更新保持现有流程。

`openclaw update admit` is an internal command, hidden from help. The supervisor
passes `--context <absolute-path>` to a private mode-0600 context file; this command
path and required argument select admission child mode. The command emits
one JSON document with `protocol`, `verdict`, `reasons`, `warnings`, and `facts`
containing candidate/installed versions, the candidate's `nodeEngines` requirement
when declared, and named check results. Console logs from admission and its
private inspection workers go to stderr at every console level, so stdout carries
only that document. Candidates up to 2026.10.7 and the 2026.10.10 betas wrote debug
diagnostics to stdout when the console level was raised (for example
`logging.consoleLevel: "debug"`), so their admission fell back with `malformed-json`
to the installed checks. It exits `0`
for admission, `3` for refusal, or `2` for an internal error without a valid
verdict. It rejects inherited update authority variables with exit `2`, allowing
the supervisor to fall back. It does not perform managed-service ancestry checks.
The default admission budget is 120 seconds and follows the candidate check
timeout budget resolution.

### External supervisor readiness

Candidates that declare `openclaw.updatePreflightProtocol: 1` in `package.json`
support the hidden `openclaw update preflight --json` command. An external
supervisor can run this candidate before stopping its serving Gateway, using the
serving profile's environment. It still accepts an absolute
`--source-root <absolute-package-root>` from supervisors that pass one; the check
does not use it. `--timeout <seconds>` controls the candidate check budget.
The command rejects inherited update and service continuation authority.

Preflight reads the serving profile's config and loads the candidate's recovery
runtime (`update-migrated-finalize --check`), which reports the database versions
it supports. It does not copy state, run Doctor, or start a Gateway. It does not
repair the live profile, stop its service, or admit an update run.
Stdout contains one JSON receipt with `protocol: 1`, `mode: "preflight"`,
`candidateVersion`, `status`, `phase`, and `coverage: "candidate-runtime"`. Exit `0`
means `ready`, `3` means `blocked`, and `2` means `unverified`. Missing runtime
support, cancellation, and execution failures never mean ready. Diagnostic output
goes to stderr; the receipt follows child cleanup.

Earlier candidates reported `coverage: "isolated-core-startup"` after booting a
private Gateway on copied state. `candidate-runtime` proves less: Doctor,
plugins, and Gateway startup are not exercised. The supervisor must verify the
activated release's readiness and own its rollback. A ready receipt does not
guarantee finalization or production service readiness.
Candidates without this capability retain their supervisor's legacy upgrade
and rollback flow.

运行 JSON 包括 `run.admission` 和 `owner: "candidate"` 或 `"installed"`，以及可选的 `protocol`、`candidateVersion`、`checks` 和 `fallbackReason`。账本将此元数据存储在其现有来源 JSON 中； `run.origin.candidateAdmission` 保留有限制的、经过编辑的判决，包括所有记录的原因和警告。较旧的历史记录可以省略准入元数据。

准入元数据是诊断性的，当恢复收据使用完整的历史预算时，可以从历史记录中省略。

仅当安装的更新程序已支持此切换时，此切换才有效。在登台之前拒绝的旧更新者不能使用新候选者的判断；首先遵循该已安装版本的恢复指南。

## <a id="database-capture-and-recovery"></a> 数据库捕获和恢复

Prepared-release updates protect state and agent schema upgrades at candidate
startup. PostgreSQL migrations run against a private server-side copy before its
anchor is published; SQLite inputs stay private in the same upgrade tree, including
mixed-engine installations. On failure, the launcher restores the previous release
and anchors, selecting the unchanged original PostgreSQL namespaces without a
database restore. Trial-only writes are discarded.

The release path has no portable-export or in-place migration fallback, regardless
of `database.postgres.recoveryCaptures`. A protection failure, including missing
`CREATE` privileges, uses the existing configuration-refusal exit (78). Each
schema-changing update changes the affected namespace name and adds copy time
to the restart. Budget server space for both copies plus indexes, WAL, temporary
work, and retained generations. See
[PostgreSQL update recovery](/gateway/postgresql#updates-and-schema-migrations)
for retention, cleanup warnings, and legacy recovery distinctions.

Candidate SQLite migrations use whole-database `quick_check`, full integrity
checks of rewritten or re-indexed tables, and foreign-key checks by default. Agent
database version steps check only the schema catalog and the tables they declare.
Prepared-release updates (Git and npm, pnpm or Bun installs) refuse
`--full-integrity-check` before creating a run; they do not support this selection.
Run `openclaw doctor --fix --full-integrity-check` separately for full checks
during Doctor migrations, then update without the flag. This does not scan an
already-current database as a separate verification job. See
[migration integrity checks](/install/updating/implementation-background#migration-integrity-checks).

Legacy in-place updates also preserve each store's physical engine. Before
database mutation, their installed updater keeps exact SQLite captures and
captures each PostgreSQL store as an unsanitized SQLite export image plus its matching anchor
and format-2 manifest. With `database.postgres.recoveryCaptures: "server"`,
non-state PostgreSQL stores keep their rows in a `restore_<uuid>` schema on the
same server instead; see
[server recovery captures](/reference/database-engines#server-recovery-captures).
These private recovery captures preserve canonical data,
transient rows, and allocation facts; ordinary sanitized user backups cannot
replace them. Recovery receipts record the physical engine and store identity.

On that legacy path, PostgreSQL capture runs under exclusive maintenance ownership.
Rollback verifies the capture, restores a fresh owned PostgreSQL namespace, and
publishes the matching anchor through the existing recovery owner. It retains the
migrated namespace until recovery is confirmed. If state has changed since the
capture or ownership or commit outcome is uncertain, automatic restore stops and
retains both for recovery. Partial restoration keeps the Gateway stopped.
SQLite capture and restore retain their existing behavior; updates never
reverse-port or silently change engines. These protections must already exist in
the installed updater: installing a candidate does not retrofit its parent driver.

## <a id="runtime-retention-failures"></a> 运行时保留失败

Rollback after activation runs code from the updater's retained runtime. When
the updater cannot retain its running runtime, for example because of a
`host-owned-plugin-link`, a changed source file, or a failed retention worker,
the update stops before staging or activation and leaves the installation and
state unchanged. The error names the reason. Retry the update; a changed source
file or a busy disk usually succeeds on the next attempt, and the guidance below
covers a host-owned link. Updaters released between late October 2026 and this change continued
without a retained runtime instead, which could leave a failed update unable to
roll back.

**Fix now:** `host-owned-plugin-link` means a dependency symlink reaches
OpenClaw-owned files that the updater cannot safely retain as an independent
plugin dependency. Retention protects the running updater and recovery workers
when package replacement removes the old files.

检查本地故障输出中的链接和目标。保留源文件和恢复备份。对于当前安装，请要求插件维护者将私有主机文件依赖项替换为 `openclaw/plugin-sdk/*` 导入或单独打包的依赖项。如果链接是意外的，请使用相同的配置文件、服务帐户、状态和配置运行 `openclaw triage`，以在移动或删除任何内容之前诊断其所有者。

较旧安装的更新程序可能会遇到上述历史包备份或退役工作区情况。安装的更新程序在替换之前执行保留：选择正确的候选更新程序无法修复第一步。仅移动已识别的非活动历史备份链接；不要移动活动或未解决的更新的备份或删除其源签出。

修复链接后，重试更新。使用报告的验证和恢复结果来确定之前的网关是否仍在服务；仅拒绝保留并不能确定服务健康或恢复。

## <a id="gateway-recovery-verification-failures"></a> 网关恢复验证失败

**立即修复：** 服务停止或就绪检查失败意味着更新未验证服务网关。使用相同的配置文件和帐户检查 `openclaw gateway status --deep`。该报告标识了观察到的服务状态、版本不匹配、准备失败以及可用的插件诊断。没有这些事实的准备期限并不能确定启动原因。

一旦目标版本和构建正在运行且 HTTP 就绪情况良好，通道连接或探测错误就会发出警告。更新成功并且包备份保留正常进行。每个警告都会命名通道；运行`openclaw channels status --probe`或`openclaw health --json`进行诊断。仅通道警告并不会使重新启动变得不安全。

保留恢复备份并检查更新程序打印的重新启动日志。请遵循其恢复说明；如果它说重新启动不安全，请保持网关停止并运行 `openclaw triage` 来修复安装。状态迁移后不要单独恢复代码。如果报告显示网关仍在启动，请检查其进度，而不是重复重新启动它。

## <a id="automation-and-ssh"></a> 自动化和SSH

对于另一台主机上的授权更新，请使用目标安装的所属帐户和非交互式 SSH 命令：

```bash
ssh -T user@gateway-host 'openclaw update --yes' </dev/null
```

检查 `openclaw` 是否解析为该帐户的 SSH 环境中的预期安装。当定位命名配置文件时，在 `update` 之前添加现有的全局 `--profile <name>`。

单独的活动聊天会话并不能阻止显式更新。 `--yes` 跳过确认和可选的 shell 完成提示。如果没有它，普通升级仍然可以通过管道输入运行，但需要确认的操作（例如降级）会立即失败。当 stdin 不是终端时，故障报告菜单和分类同意提示不会等待输入。 `--yes` 不授予执行批准或接受更改的插件功能。

更新托管其自己会话的网关的代理应使用 `gateway` 工具的 `update.run` 操作（如果可用）。 SSH 配方适用于另一台主机；验证目标不是同一个网关。正常的执行批准和部署所有权仍然适用。

## <a id="native-service-commands-during-updates"></a> 更新期间的本机服务命令

更新程序通过目标 CLI 启动的本机服务安装、重新启动和停止命令在其子进程稳定下来时保留原始更新所有者。其所有者退出或失去租约的命令无法启动另一个本机突变或提交其挂起的配置更改。当注册的子进程或其进程组仍处于活动状态时，新的更新仍会被排除。

目标运行时必须支持这种所有权切换。在停止网关或激活其替代品之前，候选验证会检查支持情况。缺少目标 CLI 或没有支持的较旧目标将被拒绝；更新程序不会调用旧的运行时安装程序作为替代。授权安装根更改单独绑定目标 CLI，同时保留原始更新所有者。更新拥有的命令还拒绝非托管 restart/stop 和分离重新启动或无法保留此所有权的 Windows 启动文件夹后备。普通用户调用的 `openclaw gateway` 命令保留其现有行为。

在 Windows 上，功能检查保持活动状态，直到更新程序完成绑定其进程身份。如果 Windows 无法提供进程创建时间戳，则更新程序将保留由实时父级建立的标识或使用子级记录的启动器标识，并在运行历史记录和诊断日志中发出警告。不同的观察到的身份仍然拒绝切换。仍然支持使用 `InteractiveToken` 的计划任务；这不需要存储任务密码。

此目标-CLI 保护并不涵盖每个 Doctor 或插件子项或包突变之前的进程内服务准备。

计划任务自动启动暂停后，在安装突变之前取消会在退出前恢复它，同时保留对原始更新所有者和任务身份的检查。此保护属于已安装的更新程序；安装包含修复程序的版本可以使其执行该版本的下一次更新。

## <a id="options"></a> 选项

Post-core repair Doctor uses the supplied step allowance when `--timeout` is
omitted. An explicit `--timeout` takes precedence, and the overall update budget
still bounds the Doctor process. On expiry, the updater stops the worker tree
before continuing through its existing maintenance-warning or recovery path.
Older targets retain their existing allowance and deadline behavior.

当省略 `--timeout` 时，当前的 CLI 和 RPC 最终确定不会添加聚合激活期限。明确的运营商限制和继承的激活津贴仍然适用；旧的或未被识别的切换保留其现有的有限期限行为。检查、所有权许可、准备情况、恢复和清理保留其自身的界限。显式 `--timeout <seconds>` 提供从更新准入到激活、准备和恢复的总体预算，包括本机服务命令。过期报告 `update-activation-timeout` 或待恢复；它不会启动另一个恢复阶段。杰出作家保留所有权，直至达成和解。

Candidate checks compute an automatic allowance from the copied SQLite and
plugin state. A shorter update deadline limits that allowance; the update report
and history warn with both values because checks may time out early. Increase
`--timeout` to allow more time. This warning comes from the installed updater and
protects subsequent updates after installation.

The same deadline cancels runtime-retention inventory, its file-hashing workers,
and materialization before activation. Retention makes one attempt and stops if
dependency discovery cannot make progress; it does not repeatedly copy a changing
tree. If retention fails, the serving installation stays untouched. Retry after
addressing the reported storage or dependency problem. This protection belongs
to the installed updater, so selecting a newer candidate cannot fix an older
updater that is already stuck in retention.

验证激活或回滚后，过时的包和启动器备份树共享五分钟的清理预算。过期会保留剩余的备份并记录其路径作为警告，而不会撤消已验证的安装。清理会检查文件系统操作之间的预算，并等待已在进行的操作解决，因此停滞的存储可以延长清理等待时间。所有权和路径身份失败与清理到期仍然不同。

稍后验证的程序包激活还会废弃在更新开始之前捕获的历史程序包备份。符号链接停用仅删除链接；源结帐保持不变。失败的更新和回滚会保留这些历史备份，并且单独保留的数据库快照会保留其自己的恢复生命周期。

For legacy in-place updates, optional Doctor inspections that have matching lint
checks can run after the restarted Gateway is ready. The target Doctor reports the checks it actually
deferred; the updater runs those checks against the updated installation and
current configuration. Older update parents or targets keep these inspections
inside Doctor. If the target does not provide a usable report, the updater records
an advisory rather than claiming that the post-restart inspections completed.
On the first upgrade from an older updater, that retained parent can still report
its own post-restart inspection warning even though the target ran checks inline.

插件后配置验证和准备情况检查使用 Doctor 完成后测量的共享和代理数据库大小，包括 WAL 文件。当省略 `--timeout` 时，核心后插件安装和更新工作没有默认截止日期；明确的操作员限制和老年呼叫者津贴仍然适用。明确的 `--timeout` 仍然是这些检查和迁移最终确定的总体预算。较旧的继承激活限额使用测量的数据库大小、观察到的候选启动和插件计数。汇总到期报告 `update-activation-timeout` 并保留所有权直至作者和解；它不授权回滚或重新启动。使用 `openclaw update status` 和 Doctor 进行康复指导。

| 标志                                             | 描述                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--no-restart`                                   | Prepare the new release without restarting the running Gateway. Its next start activates the pending trial with automatic rollback protection.                                                                                                                                                                                                                                                   |
| `--channel <stable\|extended-stable\|beta\|dev>` | Set and save the update channel after any required downgrade confirmation, before preparing the release. Extended-stable is package-only.                                                                                                                                                                                                                                                        |
| `--tag <dist-tag\|version\|spec>`                | Override the package target for this update only. On `extended-stable`, an explicit target overrides the default verified selection without replacing the saved channel; normal compatibility checks still apply. Package installs reject the `main` shorthand; use `--channel dev` for the supported checkout and build flow. Other explicit package specs keep their package-manager behavior. |
| `--dry-run`                                      | 预览计划的操作（channel/tag/target/restart 流程），无需编写配置、安装、同步插件或重新启动。                                                                                                                                                                                                                                     |
| `--admission <auto\|installed>`                  | 在支持时选择候选人准入（`auto`，默认值），或强制安装准入检查。该选项没有环境变量形式。试运行始终使用已安装的检查。                                                                                                                                                                         |
| `--json`                                         | Print the durable run record as JSON, including steps, outcome, and plugin-maintenance notes.                                                                                                                                                                                                                                                                                                    |
| `--timeout <seconds>`                            | Overall update budget in seconds, including target resolution, preparation, and following the restart. Without it, release preparation has a 45-minute deadline; checks and the launcher trial retain their own bounds.                                                                                                                                                                          |
| `--drain-timeout <seconds>`                      | Immutable installations only: override the drain budget before interruption, independently of candidate check and readiness deadlines. Also accepted by `update recover`; healthy recovery never stops the process.                                                                                                                                                                              |
| `--yes`                                          | 跳过确认提示（例如降级确认）。                                                                                                                                                                                                                                                                                                   |
| `--reapply-local-overrides`                      | Currently refused by prepared-release updates. Save edits, update without the flag, then [reapply overrides manually](/install/updating#local-packaged-code-overrides).                                                                                                                                                                                                                          |
| `--accept-capabilities`                          | 在更新后同步期间接受每个插件经过审核的功能更改。这确认了确切的分阶段能力面；它不会禁用能力检查或建立未来的信任。                                                                                                                                                                 |
| `--full-integrity-check`                         | Refused by prepared-release updates. Use `openclaw doctor --fix --full-integrity-check` separately for full migration checks. Still accepted by `update repair`; `update wizard` follows the selected update path.                                                                                                                                                                               |

Invalid `--channel` values are quoted as JSON strings in diagnostics, including
escaped quotes, newlines, and control characters. This applies to `update`,
`update repair`, and `update finalize`, in both human and `--json` output.

没有 `--verbose` 标志。使用 `--dry-run` 预览计划的操作，使用 `--json` 预览机器可读的结果，使用 `openclaw update status --json` 预览通道、可用性和最新的持久更新报告。网关控制台详细程度（`--verbose`）和文件日志级别（`logging.level: "debug"`/`"trace"`）是独立的旋钮；请参阅 [ 网关日志记录 ](/gateway/logging)。

For Git checkouts and global npm, pnpm, or Bun installs, `--no-restart` leaves the
serving release selected. The next Gateway start selects the pending release,
and the launcher rolls back if it cannot become ready. Existing package files
are not replaced under the running Gateway.

During the first conversion, existing package entry points forward to the
launcher and an owned user service's definition is staged with its existing
arguments, environment, runtime pin, and a definition backup. Staging does not
start or restart the Gateway. System-owned definitions continue through the
forwarding entries.

Interactive updates show phase transitions, the current step, and elapsed time.
The phases match the Control UI: requested, staging, validating, activating,
restarting, verifying, and finished. When output is piped or captured in a log,
progress prints without animation and reports elapsed time every 30 seconds while
a step is running. Updates, verification, and rollback do not
require inference or model authentication. Model-auth findings remain warnings.
Unattended updates (`--yes`, `--json`, or no TTY) never start a repair agent.
After a failed outcome and update cleanup, they save triage diagnostics and print
`openclaw triage --run --update-result <path>` for explicit opt-in repair. Managed
handoffs and foreground `gateway run` startup failures also collect diagnostics
only. Interactive updates retain the **Diagnose update failure** menu and consent
prompt. Triage does not change the recorded update outcome. Reports from older updaters can still contain a `repairing` phase.
Failed steps include the final diagnostics from both output streams; timeouts
are labeled explicitly. The final report includes the outcome, recorded phase durations, failed steps,
verification facts, and recovery guidance. `--json` keeps stdout machine-readable and does not
print progress steps or run the progress observer. Progress observes committed
ledger rows through a reusable read-only worker connection instead of repeatedly
copying shared state. This applies to updates launched by the fixed updater; a
published older updater keeps its own progress reader until it is replaced.
During activation and pre/post-plugin checks, the updater also prints bounded core
Doctor phase messages to stderr before the child finishes, including with `--json`. These informational
messages respect the console log level and JSON console style. Plugin labels and
arbitrary child diagnostics stay in the captured output. Phase notices do not
resume ledger observation while Doctor changes schemas, and do not indicate a
successful outcome; the final result still owns that outcome. The pre/post-plugin
Doctor's terminal diagnostic replay can include phases already shown live.
State inspection and snapshot progress is advisory: a temporarily full progress
pipe can omit an update without interrupting the underlying work. Other output
errors still fail the affected operation and retain its diagnostic report.

当没有更新活动时，`openclaw update status` 使用记录的开始时间标记保存的结果 `Last recorded update`，因此历史结果与当前更新活动不同。

从开发签出切换到软件包时，更新程序会替换 npm 的安装链接，并保持外部签出不变。如果激活失败，恢复该链接及其启动器不会验证可变签出的运行时。恢复未经验证且不授权自动重启；在重新启动之前检查检查和恢复报告。

A directory cannot replace a link in one step, so the package path is briefly
empty during that replacement. If the updater is killed at that moment, the link
remains beside it as `.openclaw.package-backup-<pid>-<time>` and the `openclaw`
launcher no longer resolves. Run the same update again from the checkout, with
the same `--channel`. The updater puts the link back when it names the checkout
running the update, then continues. `--dry-run` reports the link it would
restore and moves nothing. To return to the dev install without updating, move
that entry back to the package name.

对于没有运行时数据库的配置文件，较旧的 npm 目标会在更新程序记录历史记录之前初始化其兼容状态。所选版本的 Doctor 在激活之前运行，包括 npm 的安装挂钩已创建数据库时。现有数据库保留降级保护。当更新程序可以读取共享状态时，目标发布预检还会检查已配置、停用和注册的自定义代理存储，并在更改安装或停止网关之前命名每个不兼容的存储。比更新程序可以读取的更新的状态保留单个安装兼容构建或恢复备份拒绝。

During an older updater's private rehearsal, Doctor leaves bookkeeping-only version, wizard, and
migration stamps out of the copied config so those updaters do not mistake them
for required config repairs. Webhook completion without endpoint changes is
recorded in the rehearsal state. Real config migrations still run; normal config
writes after activation record the candidate's version and migration metadata.

如果数据库模式预检由于配置无效而无法检查配置的路径，则其拒绝列出配置文件和无效字段。运行 `openclaw doctor --fix` 以修复已失效或无法识别的字段，更正任何剩余错误，然后重试更新。预检保持配置不变。

带有临时 OpenClaw 配置文件的新配置文件第一阶段的显式封装规格。更新程序在承认对所选配置文件进行更改之前，会检查分阶段运行时声明的架构和 Node 要求。没有声明模式支持的工件将被拒绝，而不创建配置文件的运行时数据库。准备工作使用原始包规范和拥有的包管理器。

A fresh-profile `--dry-run` leaves the database absent and does not record a run.
For package targets, it checks the exact target's Node requirements using the same
runtime planner as a real update. Text output and JSON `notes` report `Would refuse
update` when no usable runtime is available, or `Would replace` when the updater can
refresh its owned managed service to a compatible Node. The preview still exits
successfully and does not install a package or change the service.
If package metadata cannot be resolved, retry with an exact published `--tag`;
failed target selection does not initialize the profile with the updater's schema.
Metadata failures retain the detected update mode and a specific failure fact for
registry lookup, dist-tag resolution, version mismatch, schema declarations, or
Git target inspection. The summary and `openclaw update status --json` include
the reason and next step; the bounded failure report includes the same public
description without publishing local paths or registry response text. Existing
updaters cannot gain these diagnostics until the candidate has been installed.

`--dry-run --json` 报告 `currentVersion` 中包和 Git 安装的已知安装版本，包括选择转换为 Git 的已保存开发通道。如果目标版本未解析，`targetVersion` 仍为 `null`，并且附加 `targetVersionReason` 字段解释了原因。已解决的目标忽略此字段。文本预览还显示已安装的版本并解释未解决的目标。

`--yes` 还会跳过可选的 shell 完成设置提示。现有的完成配置文件和缓存仍会在需要时进行修复；在新的 shell 配置文件中安装完成仍然是一个交互式选择。

`--tag` 仅更改此软件包更新。即使在一次性测试版安装之后，保存的 `update.channel` 仍会继续管理以后的前台和自动更新。使用 `--channel` 更改该策略。

For explicit package artifacts, configured plugin availability is checked against the privately staged package version before activation. `--dry-run` does not stage the artifact and reports that this check remains pending.

托管更新切换会保留选定的工件，包括当前的重复项，因此目标检查会使用该工件的数据库架构和运行时要求。

For source checkouts, `--dry-run` previews the update flow without fetching Git
refs or building a release. A real update builds and validates a separate release
worktree. It leaves the source checkout's files and `HEAD` unchanged.
Use `openclaw update status` to inspect the current branch, version, and update availability.

<Note>
在 Nix 模式 （`OPENCLAW_NIX_MODE=1`） 下，禁用变异 `openclaw update` 运行。更新此安装的 Nix 源或 flake 输入；对于 nix-openclaw，请使用代理优先 [Quick Start](https://github.com/openclaw/nix-openclaw#quick-start)。 `openclaw update status` 保持只读。 `openclaw update --dry-run` 无需更改安装即可预览流程。仅当配置文件已具有运行时数据库时，它才会记录跳过的运行。
</Note>

<Warning>
降级需要确认，因为旧版本可能会破坏配置。 如果安装已经将会话迁移到 SQLite，请在启动旧的基于文件版本之前恢复已归档的旧版转录工件。请参见 [Doctor：在会话 SQLite 迁移后降级](/cli/doctor#downgrading-after-session-sqlite-migration)。
</Warning>

## `update wizard`

交互式流程，用于选择更新通道并确认之后是否重启 Gateway（默认会重启）。在没有 git 检出版本的情况下选择 `dev` 会提供创建一个的选项。

通道选择器读取本地安装标识，而不检查 Git 新鲜度或依赖项。当您应用更新时，这些检查就会运行；首先使用 `openclaw update status` 检查可用性。

| 标志                    | 默认值 | 描述                                                  |
| ----------------------- | ------- | ------------------------------------------------------------ |
| `--timeout <seconds>`   | 取消设置   | 可选的总体更新预算（以秒为单位）。                   |
| `--accept-capabilities` | `false` | 在更新期间接受经过审查的插件功能更改。 |

## `update plugins`

Plugin maintenance for the release this command runs from: channel sync, plugin
updates and repair, the same work `openclaw update` does after a core update.
For Git and global package installs, `openclaw update` runs it from the new
release before the restart, so the new core chooses its plugins, and from the
serving release when the core is already current. A plugin problem is reported
as a warning and never fails the update; `openclaw plugins update` retries it.
You do not normally run this command yourself.

| 标志                    | 默认值 | 描述                                                  |
| ----------------------- | -------- | ------------------------------------------ |
| `--channel <channel>`   | Required | Update channel the plugins follow.         |
| `--timeout <seconds>`   | Required | Budget for plugin maintenance in seconds.  |
| `--accept-capabilities` | `false`  | Accept reviewed plugin capability changes. |
| `--json`                | `false`  | Print the result as JSON.                  |

## <a id="detailed-topics"></a> 详细主题

<CardGroup cols={3}>
  <Card title="状态和运行历史记录" href="/cli/update/status-and-history" icon="list">
    `update status`，持久运行分类账，以及每次运行写入的报告。
  </Card>
  <Card title="修复和恢复" href="/cli/update/repair-and-recovery" icon="wrench">
    更新失败后进行分类，`update repair` 和 `update cleanup`。
  </Card>
  <Card title="更新如何运行" href="/cli/update/how-updates-run" icon="gear">
    通道切换、验证、重启切换和 Git 签出流程。
  </Card>
</CardGroup>

- <a id="recover-a-failed-update"></a>[恢复失败的更新](/cli/update/repair-and-recovery#recover-a-failed-update)
- <a id="update-status"></a>[`update status`](/cli/update/status-and-history#update-status)
- <a id="run-history-and-reports"></a>[运行历史记录和报告](/cli/update/status-and-history#run-history-and-reports)
- <a id="update-repair"></a>[`update repair`](/cli/update/repair-and-recovery#update-repair)
- <a id="update-cleanup"></a>[`update cleanup`](/cli/update/repair-and-recovery#update-cleanup)
- <a id="what-it-does"></a>[它的作用](/cli/update/how-updates-run#what-it-does)
- <a id="validation-and-activation"></a>[验证和激活](/cli/update/how-updates-run#validation-and-activation)
- <a id="durable-serving-recovery"></a>[恢复极限](/cli/update/how-updates-run#durable-serving-recovery)
- <a id="legacy-package-rollback"></a>[兼容性检查包回滚](/cli/update/how-updates-run#legacy-package-rollback)
- <a id="restart-handoff"></a>[重启切换](/cli/update/how-updates-run#restart-handoff)
- <a id="control-plane-response-shape"></a>[控制平面响应形状](/cli/update/how-updates-run#control-plane-response-shape)
- <a id="git-checkout-flow"></a>[Git结账流程](/cli/update/how-updates-run#git-checkout-flow)
- <a id="channel-selection"></a>[频道选择](/cli/update/how-updates-run#channel-selection)
- <a id="update-steps"></a>[更新步骤](/cli/update/how-updates-run#update-steps)
  - <a id="verify-clean-worktree"></a>[Inspect the source and serving release](/cli/update/how-updates-run#verify-clean-worktree)
  - <a id="resolve-the-target"></a>[解析目标](/cli/update/how-updates-run#resolve-the-target)
  - <a id="build-a-candidate"></a>[建立候选人](/cli/update/how-updates-run#build-a-candidate)
  - <a id="validate-the-candidate"></a>[验证候选人](/cli/update/how-updates-run#validate-the-candidate)
  - <a id="activate-and-verify"></a>[激活并验证](/cli/update/how-updates-run#activate-and-verify)
  - <a id="sync-plugins"></a>[同步插件](/cli/update/how-updates-run#sync-plugins)
- <a id="plugin-sync-details"></a>[插件同步详情](/cli/update/how-updates-run#plugin-sync-details)

## <a id="related"></a> 相关内容

- `openclaw doctor`（在 git 检出上会提示先运行更新）
- [开发渠道](/install/development-channels)
- [更新](/install/updating)
- [CLI 参考](/cli)
