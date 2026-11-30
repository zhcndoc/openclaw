---
summary: "安全地更新 OpenClaw（全局安装或源码安装），以及回滚策略"
read_when:
  - "更新 OpenClaw"
  - "更新后出现问题"
title: "更新"
---

使 OpenClaw 保持最新。

For Git checkouts and npm, pnpm, or Bun global installs, run:

```bash
openclaw update
openclaw update status
```

The next version is prepared beside the serving installation, not over it.
Git installs build a detached worktree; package installs download and extract the
package outside `node_modules`, then install its production dependencies.
When OpenClaw runs under Bun, preparation uses Bun's production installer and
keeps Bun for release checks and plugin maintenance. Bun is admitted through its
WAL-reset-safe `node:sqlite` requirement, not the package's Node engine range.
The new release checks its own configuration and plugin surfaces with
`update check-release` and maintains plugins with `update plugins`.
Targets that predate the release-update commands and launcher readiness contract
are refused without changing the serving release. The error gives an exact manual
install command. Targets supporting older database schemas are refused by the
existing schema compatibility check before release preparation.

A resident launcher selects the pending release when the Gateway next starts.
Under the existing exclusive database custody, boot runs each store's canonical
schema steps in place, then confirms readiness. It does not migrate a private
state tree, run a Doctor chain, rebuild databases generically, or swap database
files to publish the upgrade.

Outside an update trial, startup's ACP metadata scan skips agents whose stores
are already refused. The affected agent remains unavailable, with its name and
repair command in the agent list and `openclaw status --all`; healthy agents
keep serving. Trial startup retains its existing refusal and rollback behavior.

A compatible schema step that preserves the derived minimum reader version
needs no recovery image. Before a step raises that floor, boot records an
independent preimage for the affected database. If the trial fails, the launcher
restores the previous release and only the recorded raised-floor images;
compatible databases stay in place. Writes made only to a raised-floor database
during the failed trial are discarded when its image is restored.
See [PostgreSQL update recovery](/gateway/postgresql#updates-and-schema-migrations)
for server-backed storage requirements.

`--no-restart` prepares the release but leaves the running Gateway alone; its next
start still receives the same automatic trial and rollback protection.
Running `openclaw --container <name> gateway run` targets the container, not the
host Gateway, so it leaves the host release pending even if the lookup fails.
The first conversion keeps existing PATH shims working through forwarding
entries and stages an owned user service's launcher definition with a backup.
System-owned service definitions keep their forwarding entries.

Installing a newer package with `npm i -g openclaw@<version>` after conversion
replaces the npm package, not a running Gateway. Run `openclaw update`, or use
your next managed `openclaw gateway start` or `openclaw gateway restart`, to apply
that installed package through the same release checks and trial. The old
Gateway keeps serving during preparation. The npm entry then follows the
resident launcher's selected release, including automatic rollback.
If the Gateway is already running, `gateway start` leaves it running and reports
the old serving version and the prepared new version. Run
`openclaw gateway restart` to apply the prepared release.

`openclaw update status` shows the invoking CLI, selected release, pending
trial, and observed Gateway separately. An unavailable or remote Gateway is
not treated as a verified local release. Saved update results are historical,
not a current health check.

An older npm package does not silently downgrade a newer managed Gateway.
Managed start/restart keeps the selected release. Use
`openclaw update --tag <version>` for an explicit downgrade. An explicit
`--tag` or `--channel` remains your target selection instead of the npm package.

Plugin maintenance failures are warnings, not failed core updates. The final
summary names the failed step and its recovery command. An already-current
installation still maintains plugins and restarts only when needed and requested.

Older installed updaters still perform their first hop with their shipped update
flow. The compatibility and recovery details below also cover those older
updaters; they do not describe in-place replacement by the release updater.

Failed-update recovery on Linux restarts an installed Gateway through systemd.
If a foreground OpenClaw process owns that service's state directory, recovery
checks native restart permission and live identity, requests graceful shutdown, and waits for it to exit
before starting the unit. Processes belonging to another supervisor are preserved.
An inconclusive readiness check is reported separately from current serving health.
This recovery repair is supplied by the candidate CLI; older updaters using
`gateway restart --preserve-definition` can use it without an updater upgrade.

For a Linux system service, run maintenance as the account in its `User=` setting
with the service's existing `HOME`, `OPENCLAW_HOME`, `OPENCLAW_STATE_DIR`,
`OPENCLAW_CONFIG_PATH`, and profile selectors. When that account differs from
the one running `openclaw update`, the update is refused before anything changes;
see [Linux system service run by another account](#linux-system-service-run-by-another-account).

App-owned packages declare their update owner in `openclaw-install-owner.json`
at the package root. For `owner: "macos-app"`, update OpenClaw.app through its
app updater to update the bundled Gateway and runtime together. The official
container image declares `owner: "container-image"`: pull the new image and
recreate the container. `openclaw update`, `openclaw update repair`, and Gateway
update requests return the marker's update hint without changing the package or
stopping the Gateway; background checks skip package-registry updates. Missing
or invalid markers retain normal install behavior, with a warning for an invalid
marker. An npm, pnpm, Bun or Git install that you set up yourself inside a
container, devcontainer or LXC host has no marker and updates normally.

After a Mac app update, recovery checks the service selected by the connection
mode: the local Gateway or, with a remote primary, the Mac node service. If a
custom node launcher cannot be inspected, check its node LaunchAgent before
retrying. This node inspection failure does not invalidate an already verified
local Gateway. Recovery keeps the update receipt for retry, verifies the node
after its launcher is repaired, and leaves the custom launcher unchanged.

对于 [ 独立版本 ](/install/standalone#update-the-complete-artifact)，更新所属桌面应用程序或替换完整的可执行文件和运行时目录。独立的 CLI 拒绝包管理器和 git 更新，并提供可见的下一步；不支持混合来自不同版本的工件。

For Docker, Podman, and Kubernetes image replacements, see
[Upgrading container images](/install/docker#upgrading-container-images). The
entrypoint starts the Gateway directly; boot migrates supported state in place.

For distro packages and image-based systems (bootc, rpm-ostree), see
[System-package and image-based installs](/install/updating/update-methods#system-package-and-image-based-installs).
Nothing OpenClaw-managed runs Doctor for these, and an image-based host starts the
Gateway on the new release before anyone can.

升级之前，请遵循 [ 预检清单 ](/install/updating/rollback-and-recovery#before-you-upgrade)。在重大更新之前，[ 创建经过验证的备份](#before-updating-create-a-verified-backup)。自动配置副本和迁移恢复原始文件不是全状态备份。

## Linux system service run by another account

A common Linux layout has an administrator-managed global npm package owned by
root and a systemd system unit whose `User=` is a service account, with the
service's state in that account's `HOME` or in the unit's `OPENCLAW_STATE_DIR`.
For this layout, run the update as root:

```bash
sudo openclaw update --yes
```

When the installed system unit can be identified as running this package under
another account, root replaces only the package and restarts that unit. This
package-only branch does not open OpenClaw databases, run Doctor, create a state
snapshot, or record an update run. CLI bootstrap can still load the selected
state directory's `.env` before this branch runs.
The service's own boot, running as `User=`, migrates its state and converges plugins.
The unit's environment, profile, state selectors, and file ownership stay unchanged.

Before replacing the package, the CLI runs only the unit's recorded runtime's
`--version` through `runuser` as the service account, without its loader environment.
An incompatible runtime or failed probe refuses before replacement, with the
cause and the runtime change needed. `runuser` from util-linux must be installed.

The CLI checks that systemd reports the unit active and prints the commands to
inspect the service. It does not assume HTTP when TLS is configured only in the
service's state: active does not prove that startup migration has completed.

```bash
sudo systemctl status openclaw-gateway.service
sudo journalctl -u openclaw-gateway.service
```

Use the installed unit's name if it differs. With `--no-restart`, only the
package is replaced; the CLI tells you to restart and check the unit yourself.
This package-only path does not change the service's saved update channel.
Older installed updaters can still refuse this layout and print manual recovery
guidance. Non-root cross-account updates remain refused.

Before a significant update, create a verified backup as the service account
with its existing selectors (see [Before updating](#before-updating-create-a-verified-backup)).

### Older installed updaters

If an older updater refuses this layout before installing the new package, do
not repeat the same update command. Replace the package manually:

1. If that run explicitly selected the service's state, its log or report may
   now belong to root. Give those files back to the service account before
   making the backup:

   ```bash
   sudo find /var/lib/openclaw/.openclaw -xdev -user 0 -exec chown openclaw {} +
   ```

2. Create a verified backup as the service account, preserving the unit's home,
   state, config and profile selectors:

   ```bash
   sudo -u openclaw env HOME=/var/lib/openclaw OPENCLAW_STATE_DIR=/var/lib/openclaw/.openclaw \
     openclaw backup create --verify --output /var/lib/openclaw
   ```

3. Replace the package with its owning package manager, then restart and inspect
   the existing unit. For npm (omit `--allow-scripts=openclaw` on npm 11.15 and earlier):

   ```bash
   sudo npm install -g openclaw@latest --allow-scripts=openclaw && {
     sudo systemctl reset-failed openclaw-gateway.service || true
     sudo systemctl restart openclaw-gateway.service
   }
   sudo systemctl status openclaw-gateway.service
   sudo journalctl -u openclaw-gateway.service
   ```

   Under npm 12's default script policy, `--allow-scripts=openclaw` is required:
   without it, npm exits 0 but leaves the install incomplete. While npm replaces
   the package, the running Gateway can notice the change and restart into the
   partly written package, which fails to start until npm finishes. On a slow
   install the unit can reach systemd's start limit, and a plain `restart` is
   then refused; `reset-failed` clears that. The unit is reset and restarted
   only after the install succeeds, and the restart runs even if `reset-failed`
   reports an error. Expect the Gateway to be unavailable for part of the
   install; how long depends on how long the install takes. In test runs it was
   about 10 seconds with a fast install and 59 seconds with a 3-minute install.
   If the install is interrupted, run the same commands again.

Substitute the actual account, paths, package manager, and unit name. Retain the
verified backup until the updated service is healthy.

Gateway startup migrates configuration and database schemas in the selected state
directory, so no separate state copy, Doctor run, or account adoption is needed.
Do not run `openclaw doctor` or `openclaw update repair` as root against the
service's state. Reinstalling the previous package alone does not undo a schema
migration made by the new Gateway; to go back, restore the verified backup with
it (see [Rollback and recovery](/install/updating/rollback-and-recovery)).

## Local packaged-code overrides

Prepared-release updates currently refuse `--reapply-local-overrides` instead of
silently discarding trusted local `dist` edits or using a second activation path.
Save your edits outside the installation, run `openclaw update` without the flag,
then reapply the overrides by hand to the selected release. Keep the saved edits
until you have verified the updated Gateway; automatic rollback restores the
previous release, not manual edits made to the new one.

## <a id="update-implementation-contract"></a> 更新执行合约

Update, Doctor, service lifecycle, migration, and plugin-loading changes must
keep these invariants. Implementation details and rationale are
[optional background](/install/updating/implementation-background), not required reading.

- **One update owner.** `src/update/` owns Git and global npm, pnpm, and Bun
  release updates; Gateway `update.run` and `openclaw update` use that owner.
  Keep one owner per responsibility, and ask before new config options or
  intentional schema, durability, retention, or permission changes, as required
  by `AGENTS.md`. Owners: `AGENTS.md`, `src/update/AGENTS.md`,
  `src/update/run.ts`, `src/update/store.ts`.
- **Prepare while the old Gateway serves.** Prepare the candidate separately
  and check it at its serving path with its own loader; candidate checks must
  not write live state the running build still reads.
  Do no update work in the stopped-Gateway window: work needing the new build
  runs in that release. Owners: `src/update/run.ts`,
  `src/update/check-release.ts`, `src/update/check-release.test.ts`.
- **Keep service ownership.** Revalidate the selected installation and native
  service before activation, keep a resident-launcher-owned service on that
  owner, and leave node-only package installs on their existing update route.
  Owners: `src/update/convert-service.ts`, `src/update/convert-service.test.ts`,
  `src/update/cli.system-service.test.ts`.
- **Preserve the launcher boundary.** The launcher's frozen fields and trial IPC
  are pinned by `src/update/frozen-contract.test.ts`; launcher format or IPC
  changes are protocol/version bumps and need explicit approval under `AGENTS.md`.
  The IPC listener must not keep a stopped Gateway alive.
  Owners: `src/update/launcher.ts`, `src/update/gateway-trial.ts`.
- **Let the launcher settle trials.** Commit only when the selected target
  reports ready with its recorded build identity; exit 78 during a trial,
  two failed starts, or an exhausted trial budget triggers launcher rollback.
  State preparation and startup share the twenty-minute ceiling, with at most
  ten minutes after state preparation. Owners: `src/update/launcher.ts`,
  `src/update/launcher.test.ts`.
- **Migrate only after exclusive handoff.** The old Gateway must stop and close
  its state readers, writers, and identity descriptors before the successor
  mutates live state; ordinary starts and trials use canonical in-place migration
  owners, not a new private-tree Doctor or file-swap flow.
  Owners: `src/state/state-upgrade.ts`, `src/state/state-upgrade-databases.ts`,
  `src/gateway/server-close.ts`.
- **Publish recovery before mutation.** Before a reader-floor increase or
  repaired config write, durably record independent original images and the
  complete target-owned `.restore` manifest; retries reuse originals, and
  compatible schema steps need no database image.
  Refuse an uncovered raised-floor path before stopping the old Gateway and
  retain recovery for published targets without a manifest.
  Owners: `src/state/state-upgrade-restore.ts`,
  `src/state/state-upgrade-restore.test.ts`,
  `src/state/state-upgrade-databases.test.ts`, `src/update/rollback-source.ts`.
- **Restore only recorded state.** Keep the restore manifest's existing
  `{v:1,runId,files:[{live,preimage}]}` contract: absolute paths, null preimages
  removed before image renames, and interrupted renames replayed from the same
  record; malformed records fail visibly.
  Never restore a stale backup over newer data.
  Owners: `src/update/rollback-source.ts`,
  `src/update/frozen-contract.test.ts`, `src/infra/update-doctor-result.ts`.
- **Keep database admission honest.** Preserve exclusive custody, source-change
  checks, scoped migration integrity and foreign-key checks, full recovery-image
  verification, and each store's own schema admission.
  A quick or schema-only check is not full verification, and held or
  plugin-owned stores must not be checked as active agent databases.
  Owners: `src/state/state-upgrade.ts`,
  `src/state/openclaw-agent-db-schema.ts`,
  `src/infra/sqlite-index-schema.ts`, `src/cli/update-cli/schema-preflight.ts`.
- **Keep core and plugin results separate.** Settle the core run at core
  readiness through the launcher's acknowledgment and the serving Gateway;
  run normal plugin maintenance only after core readiness and trial settlement.
  Plugin work uses its existing lifecycle and capability consent, reports its own
  warnings, and must not delay or rewrite core success, send a second notice,
  or trigger core rollback. Owners: `src/update/gateway-trial.ts`,
  `src/gateway/stale-install.ts`, `src/update/plugins.test.ts`.
- **Updates always work.** Treat operator state as input, record recoverable
  failures as warnings, and refuse destructive work only for a named data risk
  with a visible next step; add no prompts.
  Every run must reach a recorded outcome naming the serving version, without
  claiming that restored files, a run ID, or an unavailable health probe prove
  a serving Gateway. Owners: `src/update/run.ts`,
  `src/update/gateway-trial.ts`, `src/update/cli.ts`.
- **Keep shipped-updater contracts.** The installed updater runs first and
  cannot gain fixes from its candidate; preserve its candidate entry points,
  serialized command contracts, and existing execution authority.
  Fix a shared release-path defect in its current owner too.
  Owners: `src/cli/update-cli/AGENTS.md`,
  `scripts/lib/update-compat-inventory.json`,
  `src/cli/update-cli/update-command-migrated-input.ts`.
- **Prove the real upgrade.** Behavior changes need an upgrade from latest stable
  through `update-restart-auth` or `published-upgrade-survivor`, plus one or two
  regression tests red on the base and green with the fix.
  The source-built `release-update-survivor` lane supplements, not replaces,
  published-driver proof; schema changes also need real launcher rollback,
  preserved seeded data, and the migration bulk-access gate.
  Owners: `AGENTS.md`, `scripts/lib/docker-e2e-scenarios.mts`,
  `scripts/e2e/upgrade-survivor-docker.sh`, `.github/workflows/ci.yml`.
- **Keep proof attributable.** Record the tested commit, published baseline,
  route, native service definition, serving build, trial outcome, schema,
  and seeded data; installed-updater changes need `T → T+1 → T+2`.
  Cover Linux systemd and container, macOS LaunchAgent, and Windows Scheduled
  Task paths; missing proof is unproven and blocks stable release.
  Owners: `scripts/e2e/lib/upgrade-survivor/release-update.mjs`,
  `scripts/e2e/lib/upgrade-survivor/schema-downgrade-run.mjs`,
  `.github/workflows/ci.yml`.

## Moved sections

### Release updates

See [Release updates](/install/updating/implementation-background#release-updates) in the optional background.

### Uncovered database paths

See [Uncovered database paths](/install/updating/implementation-background#uncovered-database-paths) in the optional background.

### Proof for update changes

See [Proof for update changes](/install/updating/implementation-background#proof-for-update-changes) in the optional background.

### Recorded contract notes

See [Recorded contract notes](/install/updating/implementation-background#recorded-contract-notes) in the optional background.

### Migration integrity checks

For migration integrity coverage and the installed-updater boundary, see
[migration integrity checks](/install/updating/implementation-background#migration-integrity-checks).

## <a id="retired-tenant-container-management"></a> 退休租户-集装箱管理

实验性的 `openclaw fleet` 命令已被删除。更新主机 CLI 不会影响现有租户容器、网络、挂载数据和注册表记录；它不会更新其容器映像。

更新之前，请备份每个租户并记录其容器身份、运行时、镜像、端口、挂载、资源限制和环境。将该记录作为凭据进行保护：容器环境可以包含网关令牌。将生命周期、映像更新、备份和清理传输到 Docker 或 Podman 部署工具。在停用恢复副本或删除资源之前，通过其现有端点验证每个租户。为每个 [ 信任边界 ](/gateway/security/trust-model) 保留单独的状态和凭证。

在更改映像或恢复较旧的 OpenClaw 版本之前，请参阅 [ 容器映像更新](/install/docker#upgrading-container-images)、[备份](/install/backups) 和 [ 降级限制](/install/updating/rollback-and-recovery#downgrade)。

## Upgrading after a legacy Linux Gateway crash

A namespace-less Linux Gateway lock remains an explicit-recovery case. Candidate Doctor may report that it cannot verify Gateway ownership, even when the lock's matching SQLite lease is missing or expired, because lease expiry and host-local PID observations do not prove that a holder in another PID namespace stopped. Follow the [explicit recovery guidance](/gateway/gateway-lock#recovering-an-older-legacy-record) from a current OpenClaw CLI using the same state and profile, then retry the update.

If the old updater rolls back before the fixed CLI is available, keep the restored installation healthy and use the candidate or next installed CLI only for the inspected `gateway recover-lock` command. Do not remove the record while any container or host process might still be using that state.

## <a id="upgrading-very-old-versions"></a> 升级非常旧的版本

Current Doctor can migrate pre-July cron jobs, Voice Wake settings, conversation
bindings, and OAuth credentials directly. It archives obsolete delivery queues,
plugin indexes, sandbox registries, and runtime notifications, preserving original
bytes and reporting recovery instructions. Run `openclaw doctor --fix`; these JSON
formats do not require an intermediate release. See [Doctor state migrations](/cli/doctor/state-migrations).

The following bridge instructions apply to other retired formats and config keys.

For installations older than July 2026, upgrade to **`2026.9.5` first**, run its
Doctor migrations, and then upgrade to `latest`. The bridge release still
imports the old `tasks/runs.sqlite`, `flows/registry.sqlite`, and
`plugin-state/state.sqlite` databases and pre-June plugin JSON state, repairs retired agent and channel
config keys, and
includes the old runtime aliases. The retired plugin imports cover Telegram,
iMessage, Active Memory, Nostr, and Microsoft Teams; see
[legacy state migration](/cli/doctor/state-migrations). Current releases leave
those retired state files untouched.
If you already installed the latest version, Doctor stops before rewriting config
that still contains these retired keys and directs you through the same bridge.

在创建当前表之前，也会拒绝已停用的同文件内存索引（`meta`、`files` 和 `chunks`）。保留原始状态和配置，然后使用 **`2026.9.7`** 迁移该索引的兼容副本，然后重试。具有这些通用名称的不相关表保持不变。

如果较新版本已升级您的 SQLite 数据库，请为桥使用兼容的更新前备份。旧版本无法打开新数据库模式；在针对该状态运行任一桥接版本之前，请按照 [ 降级恢复 ](/reference/database-schemas/integrity-and-recovery#downgrade-recovery) 进行操作。

Back up the state first and use a [supported Node version](/install/node):
Node 24.16.0+ on the 24.x line, or Node 26.1.0+. Node 24.22.1+/26.12.1+ is strongly recommended for security; older compatible releases warn without blocking the update. Keep the same owning account,
installation prefix, profile, and state/configuration paths throughout.

对于具有 OpenClaw- 托管网关服务的 npm 安装，请从终端运行第一阶段：

```bash
openclaw gateway stop &&
  npm install -g openclaw@2026.9.5 --allow-scripts=openclaw &&
  openclaw --version &&
  openclaw doctor --fix
```

Confirm that the version output is `2026.9.5` and that Doctor imported the old
task, flow, plugin, and channel state you need. Resolve any failed or conflicting
imports before continuing. Doctor imports channel state only for enabled channels
and accounts. If needed, temporarily enable those channels while the Gateway is
stopped, rerun the bridge Doctor, then restore their previous enabled settings.
Install the affected plugins before running their migrations.
Then install the current release with the
[manual update procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun).
The Gateway is already stopped, and the backup above covers its first step.

The npm command above is for npm 12 or npm 11.16+; on npm 11.15 and earlier, omit
`--allow-scripts=openclaw`. For a pnpm-owned installation, replace the bridge
install command with `pnpm add -g --allow-build=openclaw openclaw@2026.9.5`. For
Bun, use `bun add -g --trust openclaw@2026.9.5`.
Keep any normal `--profile` selector on every `openclaw` command. For a custom
service or foreground Gateway, stop and start it through its actual owner
instead of the managed-service commands above.

## <a id="recommended%3A-openclaw-update"></a><a id="recommended-openclaw-update"></a> 推荐：`openclaw update`

Detects your install type (npm, pnpm, Bun, or Git), prepares and checks a separate
release while the old Gateway serves, then starts a rollback-protected trial.

Use `openclaw update` for an OpenClaw-managed installation. A configured local
Gateway updates its own installation; without one, the CLI prepares the release
itself. Externally managed installations retain their deployment owner.

A bare `npm install -g openclaw@<version>` uses the global prefix of the Node/npm
selected by your shell. Switching Node versions can install a second OpenClaw
without changing the service's entrypoint. `openclaw --version` then reports only
the shell's CLI version. Check `openclaw status`, `openclaw doctor`, or
`openclaw gateway status` for both install roots and versions, then run
`openclaw update` or use the CLI from the service's install root. Changing only
the Node executable in a service definition does not update its OpenClaw package.

```bash
openclaw update
```

### Host prerequisites

Before preparing a release, the updater checks that Node satisfies the target's
requirements, required tools are available (Git for source builds, npm for
packages), and the installation filesystem has at least 1.4 GB free.
Refusals name what to install or free.

On macOS, if the updater selects `/usr/bin/git` and there is no active
developer directory, run `xcode-select --install` to install the Command Line
Tools or select an installed Xcode, then retry `openclaw update`.

The old Gateway keeps serving during preparation. State migration happens when
the new Gateway starts, through the canonical in-place schema owners, not through
a private rehearsal or an in-place package swap.

Updates stop Gateways, not node services. The update Doctor needs exclusive
access to `state/openclaw.sqlite`, and a running node host service using the
same state directory keeps that database open. The update then refuses before
it stops the Gateway or changes anything, naming the database and the node
service PID. Run `openclaw node stop`, rerun `openclaw update`, then run
`openclaw node start`. The installed updater must contain this check. Older
updaters fail in Doctor with `database is locked` and refuse rollback; run
`openclaw node stop`, then `openclaw update repair`, then `openclaw node start`.

Every attempt ends with one update run record. Its `cause` is one of `none`,
`node-unsupported`, `git-unsupported`, `disk-full`, `permission-denied`,
`network`, `config-invalid`, `install-failed`, `state-migration-failed`,
`plugin-failed`, `service-failed`, `interrupted`, `refused` or `unknown`.
Reports print it as `Cause:`. It is a closed set, so redaction never hides it.
`openclaw update status --json` shows it as `lastRun.origin.cause`.

从添加 [ 候选者拥有的准入 ](/cli/update#candidate-owned-admission) 的版本开始，软件包更新私下暂存目标，并让其代码在激活之前判断配置、数据库架构、Node 要求和插件可用性。因此，后续版本可以为已经使用支持更新程序的用户纠正这些准入决策。安装的更新程序保留托管服务所有权和祖先检查以及每个突变。较旧安装的更新程序保留其预部署拒绝；新的候选者无法修复第一跳。没有功能标记的目标会回退到已安装的检查，`--admission installed` 和 `--dry-run`（从不暂存包）也是如此。准入选择为 CLI-only：`--admission auto` 是默认值，并且没有环境变量覆盖。

即使 NTFS 文件 ID 超出 JavaScript 的确切数字范围，Windows 候选者也会接受来自 `2026.9.6` 更新程序的租用身份。验证切换后，候选者保留准确的文件和父目录身份；后来更换仍然停止更新。租约读取失败报告其根本原因，而不是父绑定不匹配。

服务备份和中断的代理清理也保留准确的文件标识。旧的圆形收据在下次写入验证后仍然可读并升级。

安装后 Doctor 还接受较旧的更新程序，包括 `2026.8.2`，但不提供更新运行 ID。它的命令保留特定于调用的保管，而不需要环境变量的解决方法。

医生通过本地监护权绑定保留指挥官捕获的出生身份。如果命令在捕获该身份之前完成，则其原始生成所有者仍会加入该命令并在释放保留之前确认其进程组已退出。实时或不可读的命令仍然受到保护。

当安装的 `2026.9.2` 更新程序运行候选者的早期 Doctor 检查时，共享状态和代理架构更改将在专用副本上演练。在此检查期间，插件检查无法将本机准入元数据发布到实时状态。拒绝的演练会使实时数据库模式保持不变以进行包回滚；成功的检查会推迟迁移到新的核心后更新程序。

托管服务检查是尽最大努力。如果服务管理器不可用，包括没有 systemd 的 Linux 主机，更新将继续并记录警告。它使未经验证的服务定义保持不变并跳过其自动重新启动。更新后重新启动手动启动的网关，或使用其实际管理程序。医生仍在迁移前检查活跃的状态作家。

Git updates also check persisted Gateway ownership before replacing checkout or
runtime files. When native service discovery misses a live or unverifiable owner,
the update continues with a warning in the terminal, JSON result, and update
history. The warning names the PID and installation root when known: the Gateway
keeps running the previous runtime and may fail to load lazily loaded chunks until
restarted. A Gateway that detects replacement of its runtime may stop itself and
require relaunch. Restart it through its actual service manager, or press Ctrl+C
in its original terminal and rerun its Gateway command. Positively identified
disjoint installations stay silent. Existing managed-service and database-capture
refusals still apply. The installed update driver must contain this warning behavior; a
newer candidate cannot change an older driver's publication behavior.

在 Linux 上，更新之前取消屏蔽受管 systemd 单元。屏蔽单元（`masked` 或 `masked-runtime`）、`RefuseManualStart=yes` 或没有启动路径的禁用和非活动单元会导致在替换文件或运行迁移之前预检被拒绝。对于默认用户服务：

```bash
systemctl --user unmask openclaw-gateway.service
openclaw update
```

将 `openclaw gateway status --deep` 报告的单位和范围用于自定义配置文件或系统服务。如果操作员在更新期间应用掩码或其他启动限制，OpenClaw 会保留激活的候选者并报告服务定义警告，而不是回滚，因为 systemd 拒绝启动它。网关准备情况尚未得到验证；删除报告的限制，运行`openclaw gateway start`，然后检查`openclaw gateway status --deep`。这些检查属于已安装的更新程序；在从旧版本更新之前也取消屏蔽。参见[Linux维护持有](/cli/gateway/service#linux-maintenance-holds)。

服务成员身份使用正在运行的网关的进程祖先和本机主管事实。继承服务环境标记的外部终端在本机成员资格被验证为外部后仍然可以更新。当共享网关的 macOS 进程组或 launchd 作业或其 systemd 单元 cgroup 时，重设父级的子级仍保留在内部。在 macOS 上，即使根拥有的 `login` 进程阻止完整的祖先行走（包括在集成终端中），经过验证的外部 launchd 成员身份也足够了。已经存在的核心更新永远不会拒绝服务成员资格。当无法将成员资格验证为外部时，会以 `already-current` 完成，并发出一条警告，说明插件、运行时和服务维护已推迟，然后维护才能更改文件或停止网关。显式频道更改也不会应用并在警告中命名，以便可以重试。真正的更新保留了遏制检查。当前但不可读的本机成员资格拒绝 `service-membership-unverified`；已确认的本机成员身份使用 `inside-gateway-service`。 Windows 当前使用经过验证的祖先和继承标记回退，因为作业对象成员资格对运行时不可用。真正的网关后代必须使用托管更新切换或独立终端。

Linux supports both cgroup v2 and the named systemd v1 hierarchy. When readable
native observations establish that this host has no service containment tree or
launchd job, a complete external ancestry walk and a distinct process group allow
the updater to stop, update, and start the managed service itself. The service
definition must still belong to this installation. The report and
`openclaw update status --json` record a warning: `Service membership unverifiable
on this host; using managed stop/update/start.`

权限失败、冲突、不完整或格式错误的观察以及已知的服务成员不使用此后备。即使没有本机单元树，网关进程组中重新设置父级的调用者仍保留在内部。当本机事实存在但无法读取时，请在安装的所属帐户下从不是由网关服务启动的交互式外部 shell 运行此序列：

```bash
openclaw gateway stop && openclaw update --yes && openclaw gateway start
```

停止网关可以消除实时遏制的模糊性。始终保持相同的帐户、配置文件和 state/configuration 路径，并在更新命令上重复任何请求的 `--channel` 或 `--tag`。如果更新报告错误，请在启动网关之前按照其恢复指南进行操作。借助本机帮助程序支持，`openclaw gateway call update.run --params '{}'`、网关工具的 `update.run` 操作和 `/update` 可以执行托管切换。 Linux 瞬时用户切换需要 `systemd-run`；没有它的模拟管理器无法使用该路由。请参阅 [ 自动化和 SSH](/cli/update#automation-and-ssh)。

托管服务拒绝会在故障报告和 `openclaw update status --json` 中保留特定代码，例如 `inside-gateway-process-tree` 或 `service-definition-changed`。共享报告保留代码和恢复指南，同时删除私有路径和进程 ID。这些检查在已安装的更新程序中运行：新候选者无法在包替换之前修复旧驱动程序的拒绝，也无法恢复已丢弃的旧报告的详细信息。

包交换报告区分 `package-recovery-permissions-unsafe`（恢复工件权限或链接计数）和 `managed-handoff-lease-identity-changed`（记录的租赁数据库路径、文件或父目录已更改）。共享报告保留这些封闭原因代码，同时编辑私人诊断。其他包失败保留 `global-install-failed` 原因。这些诊断不会更改拒绝、备份或回滚行为，并且需要更新的驱动程序。

Generated failure reports name recognized candidate startup causes, including
plugin loading, port conflicts, schema migration, native-module compatibility,
readiness timeouts, and process signals. Plugin names appear only when they belong
to the shipped public catalog. Config errors retain schema field names and fixed
validation kinds; user-defined map keys become `<id>` and unknown keys become
`<key>`. Arbitrary error text and rejected values stay out of public reports.

Control UI 更新使用经过验证的帮助程序来停止和重新启动托管网关。在macOS上，助手将其实时更新所有权带入LaunchAgent激活中； Gateway内部的普通命令仍然无法停止自己的服务。如果较旧安装的更新程序在激活前报告 `managed-service-stop-failed`，则候选者尚未更换该更新程序。使用同一安装所有者从外部终端进行更新，然后重试 Control UI 更新。

替换软件包后，兼容性配置会使用更新的软件包及其依赖项从在新进程中运行的旧更新程序中读取数据。这也适用于由 2026.9.4. 驱动的更新。如果可选读取失败，更新程序将打印 `candidate-config-read-failed` 以及读取器的错误或退出原因，并保持服务定义不变。读者的 stderr 没有得到回显。回滚后，读取会跟随恢复的包。更新完成后，使用更新的 CLI 检查报告的问题，然后使用与更新相同的 `--profile` 或 `--dev` 选项运行 `openclaw gateway install --force` 以刷新服务定义。 Node 和 Bun 读取器每次读取仅运行一个子项。尝试的嵌套读取器在生成之前停止并记录 `candidate-config-read-recursion`。两个运行时使用相同的结果通道进行同步和异步读取；配置诊断与结果分开。

Bun- 来自 2026.9.7 的托管更新可以完成候选 Doctor 并在软件包替换后重新启动网关。空闲的候选工作人员在本机工作关闭后释放其 IPC 引用，因此完成的 Doctor 不会让已安装的更新程序无限期地等待其退出。此修复程序在更新的包中运行；已发布的更新程序及其切换标记未更改。

本机服务启动后，重新启动准备允许其经过验证的进程在正常启动截止日期之前替换丢失或失效的网关所有权，然后再向其发送信号。当较旧的更新程序在要求新安装重新启动之前启动更新的服务时，这可以避免出现间歇性的 `restart-unhealthy` 结果。该修复程序在新安装中运行，因此它也适用于 2026.8.35. 的下一个更新。在截止日期后缺少所有权，并且不相关的进程锁仍然拒绝重新启动。

The running Gateway retains its shutdown code before an in-place update can
replace the package's bundled files. Transcript shutdown drains captures and
persists rule-based notes without starting optional model inference. This
protection applies to updates **from** a release containing the shutdown fix.
Older running Gateways, including 2026.9.6, can still fail their first shutdown
with `ERR_MODULE_NOT_FOUND` after package replacement; installing a fixed
candidate cannot change code already running in that process. Start the updated
Gateway with its installation owner if the old process exits without restarting.
The retained shutdown code includes restart-marker persistence and subagent
settlement. Running 2026.11.5 and 2026.11.6 Gateways load both only at shutdown,
so after an in-place replacement such as `openclaw update --no-restart` they can
fail that shutdown without recording which interrupted sessions to resume.

When a writable managed Node Gateway service points at another global installation,
the update keeps the active CLI's installation as its target and refreshes the
service through `gateway install --force` before verifying the restarted Gateway.
The old service command remains the recovery identity until that handoff succeeds.
Reconciliation failures are recorded as warnings with a manual repair command.
The code update can report success while service reconciliation remains pending;
a stopped service stays stopped until repaired. On Linux, regeneration preserves
the order of retained `PATH` entries and prepends newly added managed entries.
Paths carried over solely from the old definition still pass the existing safety
filters. If the definition cannot be preserved, reconciliation requires manual repair.
Named environment-only overrides do not prevent this convergence: the updater
rewrites the managed base definition and leaves the operator's drop-ins in place,
including when restoring the original service after a failed update. Launcher
overrides, environment resets, and overrides that cannot be fully inspected keep
the service-root update route. The installed updater must contain this selection
fix; downloading a newer candidate cannot change an older updater's initial target.
Deployment-owned definitions retain their existing installation owner.

If a service override keeps the Gateway on a different installation, only that
installation is updated. Your shell CLI stays unchanged and may no longer support
the shared config or plugins. Use the Gateway's CLI, or update your shell CLI to
the same version.

Reinstalling cannot replace a custom launcher override. Doctor reports this even
when it cannot begin repairs. To change a systemd `ExecStart` override:

1. Run `openclaw gateway status --deep` to find the service.
2. Inspect it with `systemctl --user cat openclaw-gateway.service`.
3. Update or remove the launcher override, keeping unrelated settings.
4. Run `systemctl --user daemon-reload`. If needed, reinstall from the CLI you
   want the Gateway to use, then check its launcher and health with `openclaw gateway status --deep`.

For system services, omit `--user`; for profiles, use the reported unit name.
These warnings require an updated CLI; an older updater still uses its old routing.

An owned managed **Bun** Gateway at a different package root uses the existing
service-root update route: only the Gateway installation advances, and the
invoking CLI installation stays unchanged. The updater validates the service's
actual Bun executable against the Bun 1.4.4+ and WAL-safe `node:sqlite` requirements;
Bun's emulated Node version is not checked against `engines.node`. If the updater
runs on Node, its Node must also satisfy the target package's engine and SQLite
requirements before package replacement, because finalization uses that runtime.
Bun-owned package-manager checks and installs use that verified executable, and the
existing install/restart path retains the recorded runtime pin. A path under
`~/.openclaw` alone does not establish Bun package-manager ownership. See
[Bun-only installs](/install/bun-compatibility#bun-only-installs).

Doctor 和 `openclaw update repair` 不会将 Bun 网关移动到不同的 CLI 安装上。从其他安装调用的修复会报告漂移并在停止网关之前拒绝服务维护。从网关自己的安装（例如 `<bun> <service-root>/openclaw.mjs update repair`）运行修复，或使用 `openclaw update` 推进其安装到位。

首先运行已安装的更新程序。在 Linux 分根夹具中，当 Bun 不在 PATH 中时，发布的 2026.9.6 会提前拒绝 `ENOENT`，从而使网关和两个安装保持不变。通过在 PATH 上分叉 Bun，该发布的驱动程序更新了网关安装并正常重新启动，同时保持调用 CLI 不变。仅当驱动更新的更新程序包含此修复时，上述路由和显式 Bun 选择才适用。安装较新的候选者无法更改第一跳。

Pending package-publication recovery in either the CLI or selected service
installation is checked before writable preparation. The updater settles a
leftover operation itself when that is safe (see
[Unfinished publication and rollback](#unfinished-publication-and-rollback));
other unfinished operations still require the reported recovery command. Doctor
does not clear those artifacts.

在不间断的软件包更新期间，通过目录标识、软件包版本和启动器检查新安装的私有候选者，而不是重复的全树扫描。不会检测到发布期间该私人候选人内部的内容更改。保留其完整指纹以供恢复；恢复发布和修复仍然验证包内容。当安装的更新程序包含此优化时，此优化适用；老更新者保留他们的检查。

pnpm updates use the installation's own pnpm home and bin directory, even when
macOS service PATH excludes pnpm or a version manager puts another pnpm first.
Both pnpm 10's home-level shim and pnpm 11's `bin/` shim are supported, and the
child PATH includes both locations. The installed updater must contain this fix;
installing a newer candidate cannot repair an older updater's preflight.

Native pnpm updates also relocate pnpm launcher paths before publishing them.
Each shell word is rewritten by value, so every quoting form pnpm writes is
covered, including the quoted `"$basedir_abs"/'<target>'` form and paths that
contain `'`, `"`, `$`, spaces or backslashes. A staged launcher that still points
into the update stage stops the update before the Gateway is stopped; the
message names the direct pnpm reinstall and `openclaw triage`. After
activation, a published launcher whose target does not exist fails the update,
and the package transaction restores the previous launchers. A launcher format
the updater cannot read only produces a warning with repair guidance. A pnpm
package update also restarts the Gateway on the new version even though pnpm
moved the package to a new versioned store directory. The updater that is already
installed runs these steps, so updates driven by 2026.11.4 through 2026.11.9
do not get them.

When 2026.11.4 through 2026.11.9 updates a pnpm install with a managed
Gateway service to a release with this fix, it still publishes a launcher that points into its removed stage. The
new package's Doctor, which runs during that update, repairs the launcher, so the
`openclaw` command keeps working. These updaters hand the later update steps,
including the Gateway restart, to the new package only when the update migrates
the database schema. Otherwise they refuse the restart
(`service-revalidation-failed`) and leave the Gateway stopped. When the service
is this installation's own and still names the previous version's package, Doctor
reports the recovery during that update, and `openclaw update status` and
`openclaw gateway status --deep` name it afterwards: run
`openclaw gateway install --force`, then `openclaw gateway restart`.
`openclaw gateway restart` alone fails in that state, because the service still
names the previous version's store directory.

If `openclaw` still points into a missing `.openclaw-update-native-*` directory,
the new package's Doctor and Gateway startup repair it. They rewrite a launcher
whose `cmd-shim-target` names this installation and whose stage directory is
gone. Only a launcher owned by the account running the repair is rewritten, and
set-ID bits are not kept; another account's launcher is left unchanged and
reported with the reinstall command. This automatic repair runs on macOS and Linux only; on Windows, use the
reinstall steps below. If the Gateway is also down and no new code has run yet, reinstall the same version
with `pnpm add -g --allow-build=openclaw openclaw@<installed-version>` using the same account and global
directories, then run `openclaw gateway install --force` and
`openclaw gateway restart`. Back up first and follow the
[manual package-manager procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun).

如果 pnpm-owned 安装失败并显示 `IO error: not a terminal`，则安装的更新程序可能会在捕获其输出时触发交互式 pnpm 构建批准提示。新的候选者无法修复第一个更新。遵循 [ 手动包管理器程序 ](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)，保留所属帐户、前缀和 state/configuration. 在替换包之前通过其实际所有者备份并停止网关。对于 POSIX shell 中的安装步骤，提供非交互式输入：

```bash
pnpm add -g --allow-build=openclaw openclaw@VERSION </dev/null
```

将 `VERSION` 替换为包含此修复的版本。然后运行 ​​Doctor 并按照手动过程中所述通过同一所有者重新启动。由固定版本驱动的更新为 pnpm 本身提供非交互式输入。恢复命令允许 OpenClaw 自己的安装脚本，而无需批准其他依赖项。

The installed 2026.9.4 updater can refuse with `managed-service-preflight` before
the target code runs. To reach a release containing this repair, use the
[manual package-manager procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)
with the same owning package manager, prefix, and state/configuration. Back up
first, stop the Gateway through its actual supervisor or foreground process owner,
replace the package, run Doctor, and restart through that same owner.
`--no-restart` cannot repair the old admission check.

没有准入修复的更新程序首先在 2026.7.2-beta.5 中发布，包括 2026.6.34–2026.6.35 和 2026.7.33–2026.7.35 扩展稳定产品线，当配置的插件路径丢失时，在使用 `plugins.load.paths: plugin path not found` 进行暂存之前会拒绝。恢复自定义插件目录或删除其配置的路径，然后更新。 `openclaw doctor --fix` 修复已识别的捆绑路径别名，但保留不相关的自定义路径。

<Note>
在 macOS 上，2026.9.4 网关的 `update.run` 操作或 `/update` 可以成功切换，然后在 `managed-service-preflight` 激活时失败，并且“此命令正在网关进程树内运行”。安装的更新程序在交换软件包之前拒绝其自己的托管帮助程序，因此较新的候选者无法修复第一个更新。

对于此祖先拒绝，所有者应从网关进程树外部的独立终端运行一次 `openclaw update`，使用相同的拥有帐户、安装和 state/configuration. 安装包含托管帮助程序权限修复的版本后，通过 `update.run` 或 `/update` 启动的后续更新使用更正的更新程序。该修复适用于从**修复版本更新**；它不会修复 2026.9.4 macOS 切换到位。
</Note>

Registry package updates inspect the exact target's Node requirement before
staging or running package lifecycle scripts. An incompatible Gateway runtime
produces `preflight-node-runtime-incompatible`, with the target version, required
engine range, selected Node version, and an upgrade command. The updater prefers
the inspected managed service's Node executable. A compatible service Node is
retained even when a different Node on `PATH` cannot run the target. If the
service's runtime has changed (for example, a Homebrew symlink now selects another
version), an owned, writable service can use a compatible updater or `PATH` Node
when the update will refresh its definition. Refusals name the service and updater
runtimes, the `PATH` executable, and the inspected Gateway installation root. A protected
definition or `--no-restart` still requires its pinned runtime to be compatible;
changing the shell's Node alone does not change that service. The updater keeps the
requested OpenClaw target and does not select another release automatically.
Later runtime capability checks can still produce `node-runtime-preflight`.
This selection repair must be present in the installed updater. A 2026.10.7
driver that refuses before staging cannot obtain it from a newer candidate;
use the [manual package-manager update](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)
once, preserving the installation owner and service account/state selectors.
If the managed helper exits before acknowledging startup, the update report includes
a bounded, redacted tail of its startup errors. The Gateway keeps serving. This
diagnostic capture must be present in the installed updater; a newer candidate
cannot repair an older updater's missing startup diagnostics.
npm directory permission failures produce `global-install-permission-denied`,
naming the directory, its owner when available, and the next action. Dry-run JSON
includes these outcomes in `failures`; the update report and Doctor's update
history retain recorded failures. The serving Gateway stays in place during
these preflight checks.

After an external reinstall changes the OpenClaw installation root, such as
installing a newer Node version with nvm, mise, or Homebrew and reinstalling
OpenClaw, Gateway startup repairs managed plugin host links before checking
plugin availability. Stale or dangling links are rebound to the current
installation, with a warning showing the old and new targets. Developer-owned
path installs and links outside the plugin system's owned locations are left
unchanged. If filesystem permissions prevent repair, startup reports the
affected plugin and keeps it unavailable until the links can be repaired with
`openclaw doctor --fix`.

System-package ownership inspection treats missing package-manager executables as
inapplicable without warning. Unavailable backend results are reused across update
phases of one update run and command search path; other query failures warn once
per run. The next update always probes again, including in a long-lived Gateway.
Successful inventories stay fresh before installation effects to protect files
claimed by a system package manager. This behavior requires the updated updater.

目录权限检查保留在 **安装的更新程序** 中。较老的更新者无法从他们尚未上演的候选者那里获得新的准入行为。如果从旧版本升级，请先检查[节点要求](/install/node)和npm前缀的权限；请参阅 [ 更新故障排除](/install/update-troubleshooting#node-and-global-install-permissions)。

<Note>
在 FreeBSD 上，OpenClaw 2026.9.4 可以在使用 `managed handoff process start identity is unavailable` 进行更新之前停止。更改目标或添加 `--no-restart` 无法修复已安装的更新程序。

对于 pkg 或 Ports 安装，请通过 pkg 或 Ports 进行更新；不要用 npm 覆盖其文件。对于 npm- 拥有的安装，请从单独的 shell 使用 [ 手动包管理器过程 ](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)，具有相同的拥有 npm、安装前缀和网关 state/configuration. 选择发布版本，其发行说明包括 FreeBSD 修复； `main` 上的更改不是已发布的版本。

通过其实际主管或前台进程所有者围绕手动替换停止和启动网关。此恢复不会添加 CLI- 托管 FreeBSD rc.d 服务更新。

升级后，请在启动代理轮流之前检查 [FreeBSD 模型运行时限制 ](/install/installer#install-clish)。
</Note>

已安装的注册表包版本或 Git 目标 SHA 仍会运行插件维护，修复符合条件的旧 OpenClaw 释放引脚，并在插件更改或其服务点在另一个安装时重新启动正在运行的托管网关，除非设置了 `--no-restart`。未更改的运行结果为 `skipped` / `already-current`。

Plugin failures never fail an update. If a plugin cannot be updated, OpenClaw
continues with the remaining plugins, keeps the previous installation where possible,
and prints a short next action. A plugin that cannot load (for example, one built
against an older plugin SDK) stays off for that Gateway boot while the Gateway
serves; its config and data are kept, and the next start or update retries it.
`openclaw status` shows it in a **Plugins not loaded** row and `openclaw doctor`
names the load error. Gateway restart and readiness checks, including the
`gateway restart` an updater runs, never count plugin load errors as unhealthy, and
plugin-owned Doctor checks do not gate the post-plugin readiness pass. Pending plugin
data migrations stay warnings. Individual plugin outcomes remain available in
`--json` output.
When ClawHub has not published a version-matched official runtime plugin, the
updater tries its declared trusted npm source for that same version, honoring
catalog pins. Security and integrity refusals do not permit a source fallback.
If neither source can serve the release, a
compatible working installation stays in place with a version-skew warning and
an `openclaw plugins update <id>` retry instruction.

未完成的插件迁移保留其设置和状态输入，而 `plugins install`、`plugins update`、`doctor --fix` 和 `update repair` 修复包。可以在剩余数据迁移完成之前安装经过验证的替代品；挂起的迁移仍然保护运行时激活。显式 `config unset plugins.entries.<id>` 可以删除该条目，并保留正常的配置备份。删除该条目并不会解决其挂起的数据迁移问题。

安装核心、修复所需配置或状态或启动更新的网关失败仍然是更新失败，上述服务定义拒绝除外。通过 `plugins.load.paths` 选择的本地副本由操作员管理。更新和 `openclaw update repair` 保留选定的副本，并且任何 npm 安装它的影子，并在结果和更新历史记录中记录 `plugin-operator-managed` 警告。根据更新的 OpenClaw 版本验证该副本，或从 `plugins.load.paths` 中删除其路径以再次使用托管安装。这不会授予本地副本受信任插件权限。即使版本匹配，也会验证并安装显式包工件（例如 tarball 路径或 URL）；匹配版本并不能证明两个工件包含相同的代码。显式的 `--channel` 选择仍会成为保存的更新通道。对于支持安装前检查的版本，运行状况检查、配置和插件规划以及复制状态下的测试网关启动在服务停止之前完成。停止的时间间隔包含交换、所需的迁移、插件下载和收敛以及服务启动。插件工作使用已安装的目标，无需服务网关。更改的插件、挂起的插件迁移或延迟的模型退役在重新启动之前运行新的 Doctor 修复；所需的修复失败仍然会阻止启动。在候选人获得最终确定权后，可以在验证就绪后运行具有完整 lint 覆盖的可选诊断。当网关服务时，它们的警告和重试命令保留在更新报告中。缺少诊断选择器会导致检查在启动之前运行。如果插件后 lint 执行由于锁争用、超时或检查失败而无法完成，则经过验证的核心更新将继续，并记录警告和原始 lint 诊断。运行 `openclaw update repair` 重试这些检查，当修复要求独占状态访问时首先停止网关。具体的准备情况调查结果和未经验证的流程清理仍然阻碍完成。最终报告通过收敛和最终验证记录停机时间，以及验证结果。请参阅 [ 验证和激活](/cli/update#validation-and-activation) 进行检查。

更新后配置和结算读取等待现有更新限额内的临时 SQLite 维护保管。如果等待到期，仅通过争用即可保留自动网关恢复；实际的有风险数据拒绝仍然会阻碍恢复。 Doctor只有在维护资源释放后才会发布完成结果。

Gateway process respawn and launchd restart scheduling respect active offline
maintenance ownership. During Doctor restoration, a busy port still refuses an
unverified listener, but the preserved LaunchAgent is reloaded so launchd can
retry after that listener exits. This requires the Gateway and restoring CLI to
contain the fix; an already scheduled restart helper is not cancelled by it.

源更新还允许在停止网关之前在已安装的结账中构建工件所有权和运行时暂存访问权限。当服务网关保持运行时，保留的 `.artifacts/dist-artifacts.lock` 拒绝使用记录的所有者、时间戳和精确恢复命令进行更新。在释放该锁之前，验证所有关联的 build/check 进程（包括分离的后代进程）是否已停止；仅凭一个死去的主人 PID 是不够的。更新程序保留该所有权，直到其工作完成并完成准备好的运行时结果。目前已经进行的维修会重复使用已承认的所有权；提升的运行时输出不需要重新生成。通过源构建缓存位置的已发布更新程序（包括 2026.9.6）也会在候选构建期间接收已安装的签出检查。

Git updates support a `.artifacts` directory redirected by a symlink, including
to another volume. Database snapshots use its physical directory so the backup's
parent-directory durability check can complete. The installed updater must
contain this fix; a newer candidate cannot repair an older updater's capture.

Current updaters do not boot a candidate canary before activation; they load
the candidate's recovery runtime and prove Doctor and Gateway startup after
activation, with rollback (see [How updates run](/cli/update/how-updates-run#validation-and-activation)).
Older installed updaters still run the canary described here against this
version. The canary uses a temporary loopback Gateway port and suppresses background
listeners, including the MCP Apps sandbox, browser control, and channel services.
This lets validation run while the serving Gateway keeps its configured ports.
Doctor and policy checks use the copied deployment settings, so an accepted
policy attestation remains valid for an unchanged deployment. Only after these
checks finish does the canary apply its temporary token, disable Tailscale and
Control UI, and suppress background services for Gateway startup. Genuine policy
drift still fails validation; no attestation pin is changed or skipped. The updater
running the rehearsal must contain this fix; a newer candidate cannot undo
configuration overrides already applied by an older updater.
Doctor omits the onboarding URL warning derived from that temporary loopback
binding during rehearsal; other findings remain visible.
The activated Gateway retains your normal listener settings. Candidate startup
progress is emitted only when the driving updater announces support, so older
updaters, including 2026.9.5 and 2026.9.6, retain actual startup errors instead of
mistaking a progress marker for the failure reason.
While waiting for canary HTTP readiness, the updater observes live update
authority about once per second. Cancellation, process exit, and startup deadlines
remain checked at every poll. Authority is checked again before accepting each
ready endpoint or recording a startup warning. Revocation may therefore take
about one second to stop an idle wait, without authorizing an intervening effect.
The updater running the canary must contain this change; a newer candidate does
not change an older installed updater's polling.

The internal progress-capable launch repeats the existing `--update-canary`
boolean marker; legacy launches contain it once. This is an internal
updater-to-candidate contract, with no operator configuration setting.
Startup failure reports retain the last meaningful stderr diagnostic and the end
of bounded log lines, with secrets redacted. Canary progress markers do not
replace the failure reason. The installed updater owns this reporting, so an
older updater can retain its earlier diagnostic behavior on the first update.
During private rehearsal, exec SecretRef providers are deferred and their owners
start cold with a recorded warning. Provider prerequisites such as a 1Password
service-account token stay in the serving state directory; rehearsal does not
copy them or run a resolver against that directory. SecretRefs remain references
in the copied configuration. Credential availability is checked by the normally
activated Gateway. This repair must be present in the candidate; it also applies
to older updaters that supply the complete private-rehearsal environment.

The canary verifies the copied plugin payloads without downloading replacements.
It warns when plugin refresh is deferred; live update finalization owns that
refresh, so a slow registry cannot consume the canary's startup budget.
This candidate-side behavior also applies when the installed updater is 2026.9.3.
That older updater still caps the entire validation sequence at five minutes;
its `--timeout` option cannot increase this cap.

Plugin rehearsal copies are temporary and rebuilt after interruption. Copying
uses up to four concurrent file copies and avoids a disk flush for every file.
Failures to remove private candidate copies or Git inspection worktrees are
warnings that identify the cleanup path and error class. They preserve the
original candidate result and the installed runtime's recovery verdict.
Unverified process cleanup still requires its recovery owner.
If a copy fails, active copies finish before cleanup; link publication and
verification run only after all file copies succeed. Each private copy or inspection
uses one generous absolute allowance derived from its inventoried size, with the
caller's larger allowance preserved. Progress remains diagnostic and does not renew
the allowance. Exceptionally slow storage may require another update attempt after
a visible timeout. Stored state and recovery backups retain their existing
durability guarantees. An older installed updater keeps
its initial snapshot behavior until you launch an update from the newer version.

Candidate Doctor accepts plugin dependencies inside the private rehearsal copy
or the staged OpenClaw package, including its nested `node_modules`. Private host
links deliberately target that staged package; on Windows these are junctions.
Containment applies to references from the private plugin copy. The trusted
candidate's own dependencies retain their package-manager resolution, including
hoisted dependencies and installation-local stores. Plugin entries and repair
writes remain private-only, and private dependency links into the serving
installation or user directories remain rejected. The candidate must contain
this fix; older installed updaters need no new marker or protocol.

Candidate validation uses separate size-aware allowances for snapshots and each
runtime check. Slow snapshots and Doctor no longer consume the next check's
allowance or trigger an additional 30-minute limit for the whole validation.
An explicit `--timeout` still bounds the overall update from admission; phases
do not reset it. Cancellation settles accepted child processes and writers before
recovery. This correction must be present in the installed updater; staging a
newer candidate cannot change the older driver's validation deadline.
Update-history writes retry a timed-out commit admission at most three times,
releasing the SQLite writer between attempts. Ordinary progress that still cannot
be recorded, including a worker queue-capacity refusal before dispatch, produces
a warning and validation continues. Snapshot progress keeps one write in flight
and coalesces pending observations to the latest progress. Required recovery and
terminal records report a failure instead of retrying forever. These limits apply
when the newer installed updater runs; staging it cannot change an older driver's
already-running progress writer.

If the `2026.10.4` updater stops with `candidate-snapshot-failed` and
`SQLite worker queue capacity reached`, staging a newer candidate does not replace
that progress writer. Preserve a verified state backup and follow the
[manual package-manager procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)
to install a release containing the fix, stopping and starting the Gateway through
its actual service owner. Keep the same account, installation prefix, profile,
and state paths; do not delete databases or disable consistency checks.

运行时保留会查找包管理器所属安装中提升的依赖项。缺少可选对等点不会导致它复制不相关的祖先安装。显式链接的依赖项保留其自己的解决方案。此改进在安装较新的更新程序后适用；它无法缩短旧更新程序中已运行的保留阶段。

Post-activation schema inspection preserves captured SQLite database, WAL, and shared-memory
artifacts so the final Doctor can verify the same migration source.
A Git checkout update that switches the release link runs no Doctor before activation.
Its schema inspection reads each agent and local store's schema version directly, in
milliseconds and without a copy, even while the serving Gateway writes. The shared
state database keeps its consistent online-backup read.

Release-managed Gateway startup applies supported SQLite and PostgreSQL state
and agent migrations in place through the existing canonical owners. A step
that preserves the derived minimum reader floor needs no image; one that raises
it requires its recorded preimage before mutation. These same custody and
migration owners apply outside a release trial.
See [PostgreSQL updates and schema migrations](/gateway/postgresql#updates-and-schema-migrations).

A Git checkout that runs from releases keeps each release at
`<state dir>/git-install/releases/<release>/openclaw`, behind the link
`<state dir>/git-install/openclaw` that the service's launcher starts. Each release is
built and checked at that path, so the update proves the release loads from where it
serves. Dev-channel installs on `main` builds from 2026-11-17 until this change (they report
version 2026.11.5; no published release has the release layout) keep the link and releases under
`git-install/lib/node_modules/openclaw`, where Node refuses to load a bundled plugin's
TypeScript sources ([#201874](https://github.com/openclaw/openclaw/issues/201874)). When a
web search provider is configured, their Gateway fails at startup.

The updater in a checkout built from `main` between 2026-11-17 and 2026-11-19 (it builds
releases under `git-install/releases/<release>/build`) never rebuilds the checkout, so after a
database migration neither it nor the checkout's `openclaw` command can open the migrated data.
That updater runs first and cannot be patched. When the new release would migrate state, its own
check stops that updater before the release is switched and finishes the update itself, on
Linux with a systemd user Gateway service and on macOS with a launchd Gateway LaunchAgent:

1. The check keeps the release the updater just built (it moves to `git-install/recovery`) and
   starts a recovery job that outlives the updater and the Gateway restarts: a transient systemd
   user service (`openclaw-update-recovery`) or a separate launchd job in your login session
   (`ai.openclaw.update-recovery`). The updater then reports this one update as failed; its
   output says the new release is finishing the update and how to follow it.
2. The recovery waits for the updater to exit, fast-forwards the checkout's branch to the
   release's commit, and restarts the Gateway on the release the updater built, which migrates
   state at startup.
3. It rebuilds the checkout (`pnpm install --frozen-lockfile` and `pnpm build`) while that
   release serves, then restarts the Gateway on the rebuilt checkout.
4. It removes the older updater's link `git-install/lib/node_modules/openclaw`, its releases
   and the kept release, and records the outcome for `openclaw update status`.

The Gateway is down only for the two restarts: the first lasts as long as the boot migration, the
second a few seconds. Until the rebuild finishes, the checkout's `openclaw` command may fail or
refuse the migrated data. Follow the job with `systemctl --user status openclaw-update-recovery`
and `journalctl --user -u openclaw-update-recovery` on Linux, or in
`<state dir>/logs/update-recovery.log` on macOS. The definition of the Gateway service from
before the recovery stays beside it with the suffix `.before-update-recovery`.

If the release fails to start before it migrated anything, the recovery puts the previous build
back and it serves. If something fails after the migration (for example `pnpm build` in the
checkout), the Gateway keeps serving the release, and the recorded outcome and the job's log name
the one command that finishes the update, run from the checkout:

```sh
pnpm install --frozen-lockfile && pnpm build && openclaw gateway install --force
```

Nothing in the checkout is reset, stashed or forced. The check prints the reason and the
by-hand rebuild below instead, and changes nothing, when the recovery cannot run: another
platform, no systemd user manager or no launchd login session, a Gateway service that is stopped
or runs another installation, a dirty checkout or one that cannot fast-forward to the release,
an `openclaw` command on `PATH` from another installation, less than 4 GiB free, no `pnpm`, or
unreadable schema versions. Running `openclaw update` again stops at the same point with the same
message until the checkout is rebuilt. Run the printed line once from the checkout. With the
default state directory it reads:

```sh
oc_link= && git pull --ff-only && openclaw gateway stop --force && pnpm install --frozen-lockfile && pnpm build && oc_link=$(readlink "$HOME/.openclaw/git-install/lib/node_modules/openclaw" || true) && rm -f "$HOME/.openclaw/git-install/lib/node_modules/openclaw" && openclaw gateway install --force || { [ -z "$oc_link" ] || [ -L "$HOME/.openclaw/git-install/lib/node_modules/openclaw" ] || ln -s "$oc_link" "$HOME/.openclaw/git-install/lib/node_modules/openclaw"; openclaw gateway start; false; }
```

The printed line names your state directory relative to `$HOME`. For a state directory outside
it, the line starts by requiring `OPENCLAW_STATE_DIR` in the shell and changes nothing without it.
On Windows the update prints the same steps to run one at a time.

With the printed line, the Gateway is down while the checkout builds. The older updater's release link
(`git-install/lib/node_modules/openclaw`) is removed after the build, because while it exists
`openclaw gateway install` binds the service to that updater's launcher, which keeps serving the
old release. The reinstalled service then starts the rebuilt Gateway, which migrates state at
boot. If a step fails, the command puts the link back if it had removed it, starts the previous
service again and exits non-zero; a failed `pnpm build` can leave the checkout's build incomplete, so fix the reported
error and run the line again. For this rebuild, PostgreSQL-backed stores still require the
stopped-writer Doctor procedure in
[PostgreSQL updates and schema migrations](/gateway/postgresql#updates-and-schema-migrations).
Later `openclaw update` runs use the rebuilt checkout's updater. The release the removed link
named stays on disk (about 4.4 GiB under `git-install/releases`) and is no longer used. To free
that space, remove that release directory, then run `git worktree prune` in the checkout. Updates that change no schema still
go through the older updater; when its Gateway fails at startup (the web search case above), run
them from a terminal with the checkout's `openclaw`, not from the Control UI. The check and the
automatic recovery stay until there is evidence that no installed updater from that range still
needs them; a published release does not replace the updater these checkouts run.

The inspection reports data at risk only on evidence: a schema that moved, or a store it
cannot read after a new-version Doctor or boot check may have written it. When no
new-version process has opened state yet, an unreadable store is a recorded warning
(`state-schema-verification`), not data at risk, and the update continues or fails for its
own recorded reason. A Git release trial switches back if the candidate fails to start.
The Git release inspection does not require the new schema before that start.
"Migration did not finish" applies only to installs whose updater runs Doctor
before restarting. Installed updaters that run Git
releases without this change (main builds since the release layout landed) fail
every Git update that changes a schema in their own process, before the new release runs;
rebuild the checkout once to get an updater with the fix.

The updater releases its shared-state readers before restarting the Gateway so
the successor can migrate `state/openclaw.sqlite` in place under exclusive
custody. It retires admissions after restart settles, including on failure, and
reopens by path for plugin convergence, owed steps, and the final run record.
History written before restart remains in that canonical database.

Earlier copy-and-swap targets could instead replace `state/openclaw.sqlite`,
retaining `openclaw.sqlite.pre-<buildId>`. Installed updaters with the inspection
fix above but without reader handoff reported `post-update-failed` ("SQLite
database pathname changed while its worker owner is active") after such an
upgrade even though the target was serving. If that historical first hop says
the target is serving, the next plain `openclaw update` reports `already-current`
and converges plugins. Updaters without the inspection fix still fail before the
new release starts, as described above.

For shipped updaters that still rehearse databases, rehearsal avoids a second
full backup of each private snapshot.
Candidate inventory reads database registrations and the installed plugin index
in one read-only transaction instead of copying the whole shared database just
for metadata. Sources requiring private recovery keep the snapshot path. The
candidate worker must contain this improvement; snapshot publication, integrity
checks, and rollback verification are unchanged.
Update schema inspection and rehearsal use SQLite online backup with a pinned
read transaction, so a busy Gateway can keep writing while the copy includes
committed WAL data. Each acquisition makes one copy instead of retrying until
the database becomes quiet. On rollback-journal volumes, SQLite can delay writer
commits until the consistent read finishes. Rehearsal records copied pages, bytes, and elapsed
time in the update ledger, then checks and publishes the private copy with row IDs
preserved for validation. Source databases and recovery backups retain their existing
protection; the faster preparation takes effect when the newer updater runs.

在停止服务网关或更换已安装的核心之前，软件包更新还会检查 npm 启用的已配置插件的可用性。尽早检查注册表目标；在私有验证、实时状态准备或激活之前，使用私有暂存的包版本检查显式包工件。该检查使用与更新后同步相同的插件版本规则，包括发布队列跟踪、测试版选择和扩展稳定目标。缺少插件版本或注册表错误会产生一条警告，命名受影响的插件；核心更新可以继续。注册表目标 `--dry-run` 包含这些警告。对于显式工件，`--dry-run` 不会暂存包并报告插件可用性检查仍处于待处理状态。扩展稳定版不接受 `--tag`。捆绑和路径安装的插件不需要注册表请求。

此元数据检查不保留下载。在成功进行核心更新后，仅限插件的下载、安装或加载失败仍然是可操作的警告。快照清单从暂存的候选包运行，因此它使用目标版本的插件检查器。快照库存和候选Doctor共享插件源检查。无法解析的条目会产生一个警告，其中包含插件 ID、源路径和解析器错误，同时其文件将被原封不动地复制并检查其他条目。有效的 ESM 插件可以在依赖项检查期间使用 `import.meta`。更新程序会保留记录的选择，并尽可能保留以前的插件有效负载。对于失败的安装或更新，请按照报告的 `openclaw plugins update <id>` 命令进行操作；对于加载问题，请按照报告的 `openclaw doctor --fix` 命令进行操作。无效的配置或状态、所有权错误以及失败的核心启动或就绪检查仍然会阻止完成。

Shell 完成缓存刷新是尽力而为。如果超时并且验证了其进程清理，则最终确定会记录失败的缓存阶段和截止时间警告，同时允许更新完成。运行`openclaw completion --write-state`手动刷新。未经验证的进程清理仍然会阻止最终确定；更新程序不会报告成功，而拥有的工作可能仍处于活动状态。

### npm plugin rollback

Updaters with plugin-cohort recovery keep the previous npm plugin artifacts,
installation records, and matching settings until candidate activation is verified.
If activation fails, rollback restores that cohort before restarting the previous
Gateway. Backups precede plugin maintenance. After an interrupted update,
`openclaw update repair` resumes the recorded plugin settlement under current
ownership. It preserves later independent changes. When a plugin's install
record, data/settings upgrade obligation, package files, source snapshot, or a
config file the update wrote changed after the update, rollback keeps that later
change, restores everything that still matches, and completes. It records the
kept items in an update warning that repair prints and `openclaw doctor` shows.
Recovery still stops for a config file whose path was replaced, for config that
fails validation or secret resolution, and for a corrupt recovery journal. The updater performing the operation must contain
this support; installing a newer candidate does not add it to an older parent.
When recovery stays pending, the update prints the first failure below the
unfinished-recovery refusal and names `openclaw update repair` when it can settle
that plugin cohort.
When a legacy Doctor fails or is interrupted, package rollback leaves compatible
databases in place. Database restoration still requires the existing schema and
write-generation checks; later independent changes prevent an unsafe restore.

### <a id="package-publication-recovery"></a> 包-发布恢复

支持的 POSIX npm 更新在将暂存包转移到恢复保管之前，使用选定的外部 Node 或 Bun 可执行文件打印恢复命令。保留打印的命令；每个操作都使用所需的 `--anchor` 和 `--operation` 参数来命名一个操作。仅当初始日志和辅助程序都完成后，它们才会一起发布在私有控制目录中。稍后的更新首先打印临时暂存命令，然后在助手移动后打印稳定命令。暂存命令仅在该移动之前有效；较早操作的命令无法选择较晚操作。助手在使用该日志之前会验证自己记录的路径、身份和内容。它位于活动包和一次性恢复目录之外。 `status` 读取操作，`repair` 仅恢复其记录的包发布，`retire` 仅删除其记录的过时对象。这些命令不会取代更新后插件、迁移或服务恢复。在恢复操作时保持其他包管理器停止。

If an updater-owned recovery directory, helper, or journal gains group or other
permissions, the updater restores owner-only access and warns with the path,
observed mode, and link count. On Linux, this also clears the effective POSIX ACL
mask; named ACL entries can remain but no longer grant access. When `getfacl` is
available, the warning identifies detected ACL entries. Foreign ownership,
symlinks, unexpected object types, multiply linked files, and permissions that
cannot be repaired still require intervention. Repairing these private objects
does not change package-content fingerprints or authorize recovery of modified
package files.
If recovery still refuses, automatic update and managed-service handoff reports
retain its reason code and diagnostic message in the failed phase.

在 FreeBSD 上，`repair` 和 `retire` 通过记录的安装自己的 `@openclaw/proc-safe` 依赖项及其 FreeBSD 平台插件读取进程标识：实时包或操作在发布期间保留在其旁边的副本。由较旧的更新程序编写的帮助程序无法在 FreeBSD 上修复或失效； `status` 仍报告该操作。

Bun 恢复需要受支持的 Bun 运行时以及 WAL- 重置安全 SQLite，并且可以在不安装 Node 的情况下运行。安装的更新程序控制第一次升级：旧版本可能会忽略 Bun 上的恢复命令或拒绝 Bun 恢复运行时。安装更新的候选者不会改变第一跳行为；后续更新使用候选人的恢复支持。

退出记录在记录帮助者的最终取消链接意图之前删除一次性目录。然后助手被移除。有界的最后一个收据保留在控制目录中，并且可以通过 `openclaw update status --json` 读取为 `packageActivation`，即使在删除辅助程序之后也是如此。已完成的收据仅会被当前所有权下新承认的更新所取代；没有权力改变安装。历史文件系统或执行程序存储身份不必与今天的身份匹配。重新启动、重新安装或删除已保留的证据不会重新打开已关闭的操作。读取已完成的收据并不会重写它。新的更新在准备自己的操作之前存档已完成的收据，保留日志和任何剩余的帮助程序或恢复目录作为证据。

Explicit repair preserves settled evidence, including the entire control journal,
inside the operation's retained recovery directory. The completed journal leaves
the active admission path, so an older updater does not need to understand a newer
settlement reason. Ordinary successful retirement retains the last receipt until the next update
archives it.
Explicit repair verifies an installed candidate under current executor ownership,
even when the old lease store disappeared or was replaced. It does not execute
the old helper, so a changed or missing helper and changed retained directories
are preserved as evidence rather than required as proof of the live package.
An unfinished rollback still requires recovery while its package or published
launchers remain installed.

If an external install replaced both recorded package generations and every
published launcher, the next update retires the stale publication journal with
a warning. It preserves the journal, helper, and retained package trees for
diagnostics, including when the control directory or journal was copied. It does
not restore or delete the current installation. Recorded generation inodes are
excluded even across device-number changes, so a remount alone cannot qualify.
The updater performing admission must contain this fix; an already-blocked older
updater needs a manual package install first. Recovery runtime compatibility is
checked before creating a publication journal.

`openclaw update` uses the same settlement before admission
when the recorded lease database is missing or its identity has changed and the
live installation is still the recorded previous or candidate package. Candidate
content and launchers must pass verification. Settlement preserves recovery
evidence, reports a warning, and does not restart the Gateway or install a package.
`--dry-run` verifies and reports the planned settlement without changing the
journal, lease database, or recovery evidence. The lease database stays at its
existing location.

A publication that was still moving its files into the recovery directory, or
had recorded its publish intent, cannot be settled without that lease database:
nothing else proves that the original updater has exited. `openclaw update`,
`openclaw update repair`, and the recorded recovery command all refuse with
`managed handoff lease database identity changed`. Reinstall OpenClaw with the
[manual procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun),
then run `openclaw update`: the reinstall replaces the recorded package, and the
update retires the superseded operation as described above.

If a reboot or temporary-directory cleanup removes the lease database before
publication starts, recovery can retire a `prepared` journal with no publication
intent or published launchers. It first checks that the live package, launcher
directory, and every launcher still have their recorded previous identities.
Update admission, repair, and a separately staged recovery helper share this
settlement. They warn and rename the journal, control directory, candidate, and
the operation's remaining npm update stage into retained evidence; they do not
delete them. Other stages are left with their owners. Changed identities,
publication intent, or another phase do not qualify for this recovery path.
Recovery `status` is read-only and can report an unfinished operation even when
the lease database is missing or replaced.

The managed-update lease store still uses the shared per-user temporary location.
Moving it to a state directory requires a coordinated migration: older updaters
continue acquiring leases in the temporary location, and separate profiles can
update the same installation. Copying the database would create competing lease
owners; file symlinks and hard links do not satisfy the existing store contract.
Durable placement remains follow-up work. These recovery changes must be present
in the updater or separately staged helper that executes them; an older sealed
helper does not gain the new behavior.

事务验证其选定的安装后，清理失败将发出警告。更改的旧包树、旧帮助程序和意外的备份内容将被保留，而不是恢复或删除。更新程序永久关闭其恢复操作并尝试存档证据。如果无法归档已完成的证据，则稍后的更新将保留它并使用普通的包交换路径，而无需独立的发布恢复。它的警告命名了该限制。

These rules do not mark an unverified publication as a successful update. Missing,
legacy, corrupt, or still-applicable identity-mismatched **unfinished** recovery artifacts still
require their recovery owner. Live ownership conflicts, changed selected packages
or launchers, and pending restoration remain refusals. Preserve those artifacts;
do not recreate the journal or remove them to bypass recovery.

这些准入和清理修复程序必须存在于执行它们的更新程序中。在已被阻止的旧更新程序下载之前，较新的候选程序无法运行。然而，候选者的依赖项清单可以避免在已通过准入的更新期间修改旧的恢复工件。

### <a id="recover-an-unfinished-publication-after-a-remount"></a> 重新安装后恢复未完成的出版物

An older updater can reject an unfinished journal before downloading a fix when
filesystem device numbers change after a reboot or remount. With a version containing
this fix installed, run `openclaw update repair` from an independent terminal. Repair
can settle `prepared`, `publishing`, `publication-complete`, and superseded operations
when the journal's inodes still match under a consistent device-number mapping.
Ordinary update admission stays strict, but an updater containing
[#201057](https://github.com/openclaw/openclaw/issues/201057)'s fix first applies
the same verified settlement automatically, so the next `openclaw update` (or
Control UI update) proceeds without a separate repair. Earlier updaters decline
it and refuse with `device number changed only`; run `openclaw update repair`,
then update again.

This settlement first shipped in 2026.10.5. Earlier releases, including the
2026.9 extended-stable line, refuse with `Package publication journal does not
match its installation` and cannot settle the change themselves; starting with
2026.10.7, the message also names the changed bindings. From an earlier
release, install 2026.10.5 or newer with the
[manual npm procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun),
then run `openclaw update repair --yes` from the new installation. See
[#170031](https://github.com/openclaw/openclaw/issues/170031).

如果安装的更新程序无法读取日志，则包含此修复程序的单独安装的 OpenClaw 版本将提供相同的仅结算路径：

```bash
node /path/to/recovery-openclaw/dist/package-update-activation-recovery.mjs \
  --anchor '/absolute/path/to/.openclaw.package-activation-<key>' \
  --operation '<recorded-operation-id>' repair
```

将原始锚点和操作 ID 与受支持的外部 Node 或 Bun 运行时结合使用。停止其他更新程序和包管理器。对于未完成的身份不匹配的期刊，普通 `status` 和更新准入仍然严格。

On Homebrew Node installs, `brew cleanup` (which Homebrew also runs periodically
after `brew install` and `brew upgrade`) removes dangling symlinks and empty
directories below its prefix. That deletes the relative launcher copies retained
in `<anchor>/launchers` and `<anchor>/previous-launchers`, leaving an anchor that
holds only `previous`. Older updaters and helpers refuse that layout with
`ENOENT` on `<anchor>/launchers` ([#197910](https://github.com/openclaw/openclaw/issues/197910)).
Repair now settles it: settlement never republishes those copies, so an absent
launcher root is accepted, while a present one must still match its recorded
identity. The live launchers and all other checks below are still required.

如果发布从未开始并且仍然安装了以前的软件包，则修复会在同一设备映射下验证其完整树指纹和未更改的启动器，然后将操作设置为 `publication-not-started`。候选人被保留作为证据；安装的包没有变化。具有未完成的发布意图或启动器收据的先前包仍需要其原始恢复所有者，并且不会进行静默存档。

对于已安装的候选者，修复需要不存在暂存路径、与匹配的对象 inode 一致的设备号更改、原始完整的帮助程序和保留的上一代、匹配的完整候选树指纹、有效的包库存和清单以及未更改的启动器。设备投影仅适用于摘要验证：日志中的历史身份不会被重写。仅版本或索引节点匹配不符合条件；更改的内容、不安全的日志权限或链接、主动更新所有权以及未完成的回滚仍然会被拒绝。

Symlink launchers may have different recorded permission modes (for example,
`0755` and `0700`) if their targets and required identities still match. Regular-file
launcher modes and package-tree integrity checks remain enforced.

如果手动安装已将候选版本替换为较新版本，则修复会在将旧操作存档为 `superseded-by-manual-install` 之前验证该安装的清单、dist 库存、条目目标和启动器。旧的包树和助手仍然被保留下来作为证据；他们不必通过旧候选人的指纹检查。

对于已记录的候选者，在新的执行者所有权下，修复记录 `publication-settled-external-change` 并在报告的存档中保留整个日志和恢复证据。从活动准入路径中删除该关闭的收据可以让旧的更新程序继续而不解释新的收据类型。如果归档失败而活动收据仍然存在，请解决报告的错误并重新运行相同的命令。如果助手在移动控制目录后报告未确认的存档，请保留并检查报告的存档；原始命令不再具有可重新打开的活动日志。帮助程序不会重新发布或回滚包、删除保留的代、或重新启动或验证网关。它不执行原始的帮助程序。其他未完成的布局仍需要其原始回收所有者。

### <a id="recover-a-completed-receipt-with-an-older-updater"></a> 使用较旧的更新程序恢复完整的收据

当保存的文件系统设备编号发生更改时，已安装的 2026.9.8 或 2026.9.9 更新程序可以在下载修复程序之前拒绝已完成的 `anchor-retired` 收据。使用单独安装的包含已完成收据恢复修复的 OpenClaw 版本。它的独立帮助程序可以存档原始安装的完整历史记录，同时该安装的网关保持运行：

```bash
node /path/to/recovery-openclaw/dist/package-update-activation-recovery.mjs \
  --anchor '/absolute/path/to/.openclaw.package-activation-<key>' \
  --operation '<recorded-operation-id>' status
node /path/to/recovery-openclaw/dist/package-update-activation-recovery.mjs \
  --anchor '/absolute/path/to/.openclaw.package-activation-<key>' \
  --operation '<recorded-operation-id>' retire
```

使用原始日志中的锚点和操作 ID 以及受支持的外部 Node 或 Bun 运行时。停止其他更新程序和包管理器。 `status` 必须报告`complete`；它不会修改收据。 `retire` 获取新的更新所有权，验证已检查的已完成收据仍然是最新的，并将其控制目录移动到打印的 `.superseded-<id>` 存档中。它保留日志字节和保存的身份、安装的包、启动器和应用程序状态。它不运行 Doctor 或插件迁移。成功存档后，使用原始安装重试 `openclaw update`。

如果归档失败并且保留活动收据，则该命令将失败退出并指定下一步。解决该错误时，请保留收据和任何现有存档。未完成的、外部的或无效的操作仍需要其原始恢复所有者；独立帮助者不能授权发布或回滚它。不要重写身份或删除恢复工件。

### <a id="unfinished-publication-and-rollback"></a> 未完成的发布和回滚

`openclaw update` and `openclaw update repair` settle a leftover operation before
they continue, so a killed publication no longer needs its printed recovery
command. A killed update usually also leaves the plugin recovery it reserved,
which is a separate check. The next `openclaw update` settles that as well when
no operator is needed: on a package install, or a source checkout that still
holds exactly the build the killed update installed, the killed update was a
command-line `openclaw update` whose process has exited, and the update lease
store still holds its lease. On Linux and macOS hosts, outside containers, a
restart that cleared that store does not block it: the killed update recorded the boot it ran in,
which shows its processes gone. It reports an `interrupted-update-recovery` warning.
If the killed update had replaced the installed version without confirming it,
had begun rolling back on it, or left the Gateway stopped, the update first
finishes that version as `openclaw update repair` does (Doctor, plugin
convergence, Gateway restart). That work is recorded on its own repair run,
named by an `interrupted-update-finalization` warning. Then the update
continues. A stopped Gateway is restarted only when the update would restart it
anyway. When that Gateway is still stopped and the update runs with
`--no-restart`, or when finishing fails, the update stops and names
`openclaw update repair`.
Otherwise it stops with `Update <id> has unfinished recovery` and, when repair
can settle it, the reason and the command to run; see
[how a killed update is settled](/cli/update/how-updates-run#replacing-the-package-directory).
Both commands settle a leftover publication:

- **Untouched preparation.** It is retired after the original package and
  launchers are verified.
- **Interrupted before the candidate was installed.** The publication was still
  moving its files into the recovery directory, or had recorded its publish
  intent, and the previous package is installed. The updater resumes it with the
  recovery that the printed command runs, which aborts it: the candidate returns
  to its own name, the operation is recorded as aborted, and its recovery
  directory is removed. The installed package and launchers are not touched.
- **Candidate installed.** A `prepared`, `publishing`, or `publication-complete`
  operation is settled when the live candidate passes the same verification as
  repair, even when the update lease is unchanged. Its recovery evidence is
  retained.
- **No package installed.** A publication without an atomic exchange was killed
  between its two moves. An update or repair that reaches admission for that
  installation publishes the recorded candidate into the gap and then verifies
  it as above. `openclaw` cannot start from that installation, so the printed
  recovery command is the usual way to finish this one.

Resuming needs proof that the original updater is gone. The updater claims the
installation in the recorded update lease store, which succeeds only after the
recorded updater and helper processes have exited. It resumes only a journal
that its own build wrote, so the code that resumes is the code of the recorded
recovery helper. An installed package is never replaced or changed by this
step. When the update reaches target preparation, its result and run history
record a `package-publication-recovery` warning that names the operation and
what was done; before that it is printed. `openclaw update repair` records a
settlement entry under the operation ID. A dry run previews the settlement
without changing recovery artifacts, and cannot check that the original updater
has exited.

The updater refuses, keeps the recovery artifacts, and reports the reason when:

- Another updater or its helper still holds the installation. Wait for it, or
  run `openclaw update repair` once it has exited.
- `openclaw update repair` already holds a reclaimed handoff or cancelled-update
  claim for the installation. Repair does not resume an interrupted publication
  under that claim; it reports the publication's recovery command.
- The update lease store is missing or was replaced, for example after a reboot
  cleared the temporary directory, and the publication had started moving files
  but had not installed its candidate. The recovery command refuses too.
  Reinstall OpenClaw with the
  [manual procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun),
  then run `openclaw update`, which retires the superseded operation.
- The installed package, a launcher, or the recovery directory no longer matches
  what the journal recorded. The refusal names the mismatch; a reinstall with
  the manual procedure supersedes the operation.
- A rollback is in progress, or candidate verification fails.
- A different OpenClaw build wrote the journal. Use the reported recovery
  command, which runs that build's recovery helper.

After a managed-service update fails before stopping the original Gateway,
the handoff checks whether that original version is still serving and records
the outcome. A stopped Gateway or unavailable health check is reported with
its reason. This observation does not restart the service or mark the attempted
update successful.

To explicitly settle an external-helper operation stuck at `prepared`, `publishing`, or
`publication-complete` whose live package already serves the candidate, run
`openclaw update repair` from an independent terminal. Repair verifies the
installed candidate's dist content inventory, manifest, launchers,
and current update ownership before settling the operation. It archives the
remaining helper and retained package evidence, including a changed previous
tree, without restoring or deleting that tree. Failed verification leaves
recovery armed and blocks the next update. Older updater versions without this
settlement path still require their original recovery owner.

SQLite 恢复和回滚托管验证文件身份、大小和内容。验证相同字节后，仅接受时间戳更改；替换的文件或更改的数据库或日志字节仍需要其所有者进行恢复。快照发布使用相同的检查，包括在较旧的 Linux 内核上，其中报告的文件创建时间在普通写入或硬链接删除后发生变化。

对于较旧的目录内激活日志，`openclaw update status --json` 报告记录的阶段和原始帮助程序的 `status` 命令。当前的更新程序仅检查这些期刊；在开始另一次更新之前，使用其原始助手来恢复或退出操作。

包恢复不会重播全状态检查点或反向数据库迁移。自动回滚可将兼容的数据库保持在适当的位置，从而保留较新的写入。如果以前的运行时无法读取当前数据库，更新程序将保留候选和恢复工件并报告回滚被拒绝的原因。

After migration, recovery checks the installed candidate's schemas before
restarting a Gateway stopped by the update, even when normal Doctor completion
did not need a process-settlement receipt. A later verification error does not
make the previous package compatible with migrated state. Obsolete package
backup cleanup is best effort: locked files or denied renames produce warnings
with the retained path and filesystem cause, without failing verified activation.

回滚快照在捕获之前将本地 SQLite 写入器置于维护所有权之下，因此回滚期间写入器关闭不会被误认为是干预写入。安装的更新程序拥有快照捕获；暂存较新的候选者无法更改已运行的较旧更新程序中的该行为。

切换通道或指定某个版本：

```bash
openclaw update --channel beta
openclaw update --channel extended-stable
openclaw update --channel dev
openclaw update --dry-run   # preview without applying
```

`openclaw update` 没有 `--verbose` 标志（安装器有）。如需诊断，请使用 `--dry-run` 预览计划执行的操作，使用 `--json` 获取结构化结果，或使用 `openclaw update status --json` 查看通道和可用性状态。

`--channel beta` 按语义版本顺序从 beta 和最新的 npm dist 标签中选择最新版本。使用 `--tag beta` 进行一次性包更新，固定到原始 npm beta dist-tag。

保存的 `update.channel` 保留为将来更新、自动检查和更新状态的通道。例如，保存的稳定频道上的一次性测试版包随后会继续检查稳定状态。使用 `--channel beta` 订阅 Beta 更新。如果需要兼容性，插件仍遵循已安装的核心版本。

`--channel extended-stable` 仅是软件包，并且安装仍然仅在前台进行。 OpenClaw 读取公共 npm `extended-stable` 选择器，验证所选的确切包，并安装该确切版本。注册表数据丢失或不一致会导致更新停止；它永远不会回落到 `latest`。如果所选版本比安装的版本旧，则正常降级确认仍然适用。 CLI 在核心更新成功后保留该通道；直接的 `npm install -g openclaw@extended-stable --allow-scripts=openclaw` 不会更新 `update.channel`，但最终的扩展稳定包版本仍然仅检查经过验证的 `extended-stable` 选择器的更新可用性。该直接命令适用于 npm 12 或 npm 11.16+。在 npm 11.15 及更早版本上，省略 `--allow-scripts=openclaw`。核心交换后，符合条件的官方 npm 和具有 bare/default 或 `latest` 意图的可信官方 ClawHub 插件将收敛到该确切的核心版本。符合条件的较旧 OpenClaw 释放引脚恢复默认更新策略。显式非 `latest` 标签、独立版本引脚、第三方插件、自定义 ClawHub 注册表和其他源保留其现有行为。当核心是修正版本时，版本绑定的运行时插件会收敛到基本版本组（例如，`YYYY.M.P-2` 使用插件 `YYYY.M.P`）。 `openclaw plugins update` 使用相同的主机匹配目标。已知不兼容的官方运行时版本（例如 2026.9.7 之前的 Codex 版本）在注册或服务轮次之前会被报告为不可用。即使兼容版本比主机旧，也仍然可以加载。运行 `openclaw update repair` 或 `openclaw plugins update codex`，然后重新启动网关。较新的显式引脚和独立版本的插件保留其现有的兼容性行为。当前 OpenClaw 版本创建的目录安装保留该默认意图。在成功更新后，在不更新于核心的确切 OpenClaw 版本中记录的经过验证的 OpenClaw- 拥有的软件包将恢复其目录的默认选择器。这包括旧的自动和手动销钉。他们记录的注册表和插件设置将被保留，后续更新将继续遵循所选频道。明确提供给插件更新命令的版本仍然适用于该操作。

`--channel dev` gives a persistent moving GitHub `main` checkout for npm-owned
package installs and existing Git checkouts. Package
installs reject the `--tag main` shorthand because the workspace checkout is
not a self-contained package artifact. Use `openclaw update --channel dev` to
switch to the supported checkout and build flow. Other explicit package specs
keep their package-manager behavior. Dev target inspection fetches only the selected
upstream source, respecting the repository's ref mappings and exclusions. It does
not download unrelated branches or change the repository's shallow boundary.
Stable and beta target inspection fetches release tags only, without refreshing
remote branches.
An implicit dev-channel switch from a detached release-tag checkout can use the
fetched `main` commit even when the configured fetch refspecs only map tags. The
updater leaves those mappings unchanged and still honors explicit branch exclusions.
When it creates `main`, it records the selected remote and merge source so later
dev updates remain managed. It does not take over an existing unmanaged `main`.

在源安装上，Doctor 和插件更新会保留使用主机构建的插件。具有相同版本字符串的注册表插件可以针对不同的 SDK，因此它不会替换没有匹配 SDK 构建证据的源构建。现有的注册表生成保留在磁盘上；收敛报告捆绑的选择并跳过它们的刷新。 `OPENCLAW_DEV_SOURCE_ROOT` 不是必需的。

Beta 通道上的托管 npm 插件使用相同的最新 beta/latest 选择，包括 `@openclaw/codex` 等官方插件。较旧的测试版标签无法容纳当前稳定版本后面的插件。启动修复会将当前的软件包保留在适当的位置，因此无操作刷新不需要再次重新启动。

有关通道语义，请参阅 [发布通道](/install/development-channels)。

### <a id="updating-from-2026.9.2-across-a-schema-bump"></a><a id="updating-from-2026-9-2-across-a-schema-bump"></a> 通过架构碰撞从 2026.9.2 更新

由 OpenClaw 2026.9.2 驱动的更新可以正常跨越共享状态架构碰撞。目标应用迁移内容，同时保留旧的已发布架构版本，以便旧的更新程序可以完成其分类帐写入和最终报告。医生解释说，架构内容已应用，版本发布已推迟。在此时间间隔内，新网关将在迁移的内容上运行。

发布会等待每个受影响的更新运行终止至少五分钟。超过 30 分钟没有更改的运行行仅被视为出于发布目的而放弃；这不会终止无身份的更新历史记录行。 Gateway 观察者在截止日期后发布；稍后打开数据库也可以发布它。请参阅 [ 数据库模式](/reference/database-schemas#schema-bumps-and-older-updaters) 中的精确计时和残余旧 CLI 限制。

当代理数据库也需要迁移时，候选者首先在私有副本上演练Doctor，而发布的更新程序仍然可以回滚其包。包提交后，新的核心后进程获得当前执行者权限并委托 Doctor。在迁移实时状态之前，Doctor 会验证覆盖每个代理数据库的保留恢复存档。然后更新程序会重新启动网关。

丢失状态元数据或未经验证的备份覆盖范围仍可能产生带有数据库版本和恢复指令的 `update-schema-bump-unfenced`。如果 npm postinstall 发出此类型的拒绝，则更新程序会报告该情况，而不会重试安装并省略可选依赖项。其他安装失败保留其现有的重试行为。在包提交之前，让失败的更新完成恢复之前的包。 OpenClaw 2026.9.2 在安装后验证失败后使网关服务停止。包提交后，旧的包备份消失了：使用已安装的兼容版本完成 `openclaw doctor --fix`，然后运行 ​​`openclaw gateway start`。包回滚无法撤消迁移的状态。

If the compatible package still needs installation, follow the
[manual update procedure](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun) from a shell
outside the Gateway, using the exact target version from the refusal instead of
`latest`.

相同架构更新、早期的无账本更新程序（例如 2026.9.1）以及从 2026.9.3 开始的隔离事务更新程序将保留其现有行为。回退不会撤消之前的迁移；如果数据库已经比恢复的包更新，请安装兼容的目标并在启动网关之前完成 Doctor。

对于 2026.9.2 更新的 Git 签出，当签出的引用日志明确识别先前的提交时，状态写入之前的 Doctor 拒绝会打印源恢复命令。等待更新程序退出，然后按照打印的结账、`pnpm install`、`pnpm build` 和独立 shell 中的服务启动指南进行操作。如果无法验证之前的提交，Doctor 会指示您查看引用日志。状态修复后的拒绝保留迁移所有者的指示：单独恢复源并不能恢复状态。这些诊断也会进入警告日志，并遵循正常的日志记录设置和轮换。解决拒绝原因后，重试更新。升级成功后，后续更新会在激活前检查新版本。

### <a id="from-chat"></a> 来自聊天

在 Control UI 中，展开收件箱中的 **Update available** 以检查最新的 Dev Git 目标。在打开更新确认之前，卡会再次检查。检查时，它会隐藏之前的 SHA 并禁用更新操作。失败的检查显示错误；重试该操作以再次检查。打开卡不会开始更新。

Update confirmation belongs to the Gateway and profile that opened it. Switching
Gateways or profiles retires the pending confirmation; open it again on the
intended Gateway. Native updates also check current administrator access when you
confirm and show an access error if it was revoked. Once an update starts, its
progress report remains available through that Gateway's restart. The dialog shows
"Starting update…" until the progress report arrives and "Reconnecting…" during
a temporary disconnect.

After reconnecting, Settings → Updates reads the saved result and releases checks
started by the previous connection. Administrators can close the completed report
and change update settings or start another update.

Ask the agent to update OpenClaw, or send `/update` from Discord or another
connected chat. For natural-language owner requests on standard installations,
the agent uses the built-in updater through the `gateway` tool’s `update.run`
action. If the running Gateway is served directly from a Git checkout, the
agent can use the host’s documented in-place procedure without an exact
revision, but only if the host independently authorizes maintenance for that
caller. Otherwise, Git on a source install still requires an explicitly
requested exact revision and host maintenance authorization. If the agent
can’t identify the serving installation or confirm an authorized procedure,
it reports the blocker instead of guessing. A request to update does not by
itself authorize switching installation methods.

The `gateway` tool also exposes `restart` for a runtime-coordinated safe restart
and `update.cleanup` for explicit recovery cleanup without stopping the Gateway.
The minimal, coding, and messaging profiles expose these maintenance actions
without granting configuration reads. Explicit tool restrictions still apply.

On an explicit owner request, the agent performs the supported, authorized
action itself when available. Restart requests can be
deferred until active work settles; an accepted schedule is not a completed restart.
Cleanup uses the serving Gateway's owner-bound worker and the existing manual
verification, eligibility, and dependency checks. It permanently removes eligible
rollback copies, so it requires a cleanup request. Set `dryRun: true` to preview.
It does not select unmanifested paths or stop/restart the Gateway.

操作员创建的计划自动化也可以在没有聊天所有者身份的情况下调用 `gateway` → `update.run`。网关使用主动调度运行的权限；通知目标不会成为其请求者。由外部聊天用户和 Webhook 轮流创建的作业不会获得此权限。外部聊天更新请求仍然需要当前的命令所有者权限。

`/update` is the model-independent fallback: it works without a functioning model
or access to the `gateway` tool. The tool’s `update.run` action, the slash
command, and the Control UI all use the same built-in update handler and
current authorization checks; they don’t choose a host-specific procedure.

在旧网关服务时检查新版本。当插件更改或其服务点位于不同的安装时，当前更新会重新启动正在运行的网关。当网关观察记录的里程碑时，更新运行可以在该聊天中发送这些通知：

1. 接受更新时的确认。
2. `⏳ Preparing to restart OpenClaw… The update is not complete yet.` before the managed Gateway stops.
3. `🔁 Checking that OpenClaw is ready…` during Gateway verification.
4. 最终报告，包括成功更新。

外部更新和重新启动通知将发送至 `commands.ownerAllowFrom` 中列出的目标或链接的管理员的直接对话。在检查管理员链接之前，通道将直接接收者解析为其稳定的发送者身份；组和频道目标不会继承个人的管理员权限。在 Control UI 中选择非所有者聊天并不授权向该联系人发送通知。如果没有所有者目标解析，则 OpenClaw 记录跳过的通知并将更新结果保留在运行记录和 Control UI 中；它不会将通知重定向到另一个聊天或通过诊断唤醒被拒绝的会话。

更新生命周期通知还遵守目标帐户的 `actions.sendMessage` 策略。明确的帐户设置会覆盖通道默认值；当两者都没有设置标志时，允许发出通知。禁用的发送将记录为跳过的通知，而不会阻止更新或其 Control UI 报告。

托管 systemd 或 launchd 更新可以在发出中间通知之前停止网关。对于这些安装，不保证完整的四消息序列；重新连接后，持久运行报告仍然可用。

For updates requested from a Control UI or desktop conversation, the app shows
progress and the result in a persistent top-right notification instead of
appending update messages to the conversation. The notification reconnects to the
existing run after a Gateway restart. Dismiss the result or open Settings → Updates
for the full report. Native mobile and other chat clients keep their current delivery.

Other runs with an internal origin session receive these notices in that session’s
transcript. Passing only `sessionKey` is enough; the caller does not need to
supply `deliveryContext`.
Before stopping the managed service, the updater waits for the serving Gateway
to finish its restart notice attempt. That wait is capped at 10 seconds so a
stalled notice cannot block activation.

The report includes the outcome, recorded phase durations, failed steps,
verification facts, and the next action when needed. Failed-step summaries preserve
the initiating cause ahead of trailing recovery advice, using recorded failure
facts when available. Local run history retains verification findings and backup
recovery paths separately from the excerpt. A run sends each notice at most once;
an update that stops before restart sends only the notices for phases it reached.
Restart recovery reuses an already-recorded completion notice even if later
verification changes the outcome. The run report remains the current source for
that outcome. A milestone with no eligible delivery target is recorded as skipped
instead of retried on every recovery check.

If the update cannot start, the bot records and explains why and provides the manual command when available.
A missing owner permission requires owner setup, and an externally supervised installation
uses its deployment owner's update workflow.

对于由 OpenClaw 本身更新的安装，聊天、CLI、Control UI 和自动更新共享持久运行 ID。使用 `openclaw update status` 读取活动或最新报告，包括重新启动后的报告； `--json` 公开 `activeRun` 和 `lastRun` 记录。有关网关历史查询，请参阅 [ 运行历史记录和报告 ](/cli/update#run-history-and-reports)。

The sender must be in [`commands.ownerAllowFrom`](/tools/slash-commands#configuration)
or have a [verified channel link to a current Gateway administrator](/concepts/user-model#channel-identity-links).
Being allowed to chat does not grant owner permissions. If your account is not
an owner, the reply explains how the Gateway operator can connect it. Channel
setup and [pairing](/channels/pairing) distinguish owner access from chat access;
existing allowed users are not automatically promoted.
Chat updates retain the original authorization source across managed handoffs,
repair workers, and Doctor runs. Each worker checks the original installation's
current policy and profile state before acting. A repair worker's inference turn
checks them before each model attempt, each tool call and its effects, and
before it reports a result; its run-preparation checks verify update ownership,
the updater connection, and cancellation. Reassigning a channel account to
another administrator does not transfer an update already in progress; a current
owner must start a new update. Older updater handoffs without a captured profile
source retain their configured-owner checks and cannot acquire linked-profile
authority during recovery.
External-chat updates through `/update` or the tool require `commands.restart`
(enabled by default), including managed installations. The slash command also
follows command-access restrictions; tool calls follow tool policy. Chat updates use the hosting installation's
configured update channel and install method.
The runtime retains restart ownership
before stopping the Gateway. Non-owner requests remain refused, and chat restarts
honor `commands.restart` just like chat updates. Cleanup does not depend on that
flag because it does not restart the Gateway.

## <a id="inspect-freebsd-service-discovery"></a> Inspect FreeBSD 服务发现

独立的 `scripts/freebsd-service-inspect.mjs` 诊断报告本机配置选择的 `openclaw` rc.d 定义。它需要 root 拥有的 Node 安装、脚本和共享发现帮助程序。它不需要 OpenClaw 端口服务包。

从现有的 root shell 中，从受信任的 OpenClaw 包安装脚本：

```sh
install -d -o root -g wheel -m 0755 /usr/local/libexec/lib
install -o root -g wheel -m 0644 /path/to/openclaw/scripts/freebsd-service-inspect.mjs /usr/local/libexec/openclaw-service-inspect.mjs
install -o root -g wheel -m 0644 /path/to/openclaw/scripts/lib/freebsd-service-discovery.mjs /usr/local/libexec/lib/freebsd-service-discovery.mjs
(cd / && /usr/bin/env -i HOME=/ PATH=/sbin:/bin:/usr/sbin:/usr/bin LC_ALL=C /usr/local/bin/node /usr/local/libexec/openclaw-service-inspect.mjs)
```

如果不同，请使用 root 拥有的 Node 路径。在 Node 启动之前清除环境，如图所示，以排除 Node 预加载选项。该命令不接受任何参数。它以 root 身份读取本机管理员 shell 配置，并且不请求任何服务生命周期操作。管理员配置是受信任的 shell 代码，而不是沙盒数据格式。

结果包括用于发现的确切干净环境和工作目录。它对应于使用相同上下文调用的 `service`。依赖于另一个环境或目录的配置可以选择不同的服务。

单个 JSON 结果报告 `absent`、`present` 或 `unknown`。当前结果包括可执行和不可执行的定义、它们的本机搜索顺序以及第一个可执行定义。符号链接、不安全的所有权、不完整的检查或意外的配置输出会生成 `unknown` 并退出 1。结果中不包含配置内容和子进程错误。

这是一个诊断性观察。它不会建立进程或包所有权、授权更新或启用 CLI- 托管的 rc.d 服务更新。继续使用上面安装所有者的更新过程。

## <a id="stale-update-history"></a> Stale 更新历史

未受影响的、无身份的遗产招生年龄超过24小时可以[自动过期](/cli/update/status-and-history#run-history-and-reports)在网关启动或状态检查期间。该行保留为`failed`合理`legacy-driver-expired`并重试建议；该形状不需要显式修复。

如果网关运行状况良好时更新状态保持进行中，请检查是否没有更新仍在运行。在更新的安装上，运行：

```bash
openclaw update repair
openclaw update status
```

Standalone repair reports the `repairing` phase while Doctor and plugin maintenance
run. Its `finalize:*` history steps identify the current operation.
Before maintenance, repair marks confirmed dead drivers as abandoned while
preserving their history. Completing maintenance is acknowledged separately, so a
later repair failure does not leave those exited drivers recorded as running.
Runs with retained recovery custody stay with their recovery owner.

对于超过 30 分钟的非活动旧行，修复会验证正在运行的网关是否与已安装的版本和版本匹配，然后清除过时的运行，而无需维护或重新启动服务。新的显式 `openclaw update` 也可以取代单个陈旧的无标识行。最近的行数和记录的实时驾驶员受到保护。遗留到期形状之外的无身份行需要显式恢复； Control UI 的配置写入暂停在协调后清除。

在拥有的更新中启动的修复可以继续使用匹配的继承运行 ID 和实时进程标识；运行记录了该延续。修复仍然拒绝不相关的实时或停滞的更新程序。该错误标识了其运行、阶段、驱动程序 PID、主机、启动和最后活动年龄以及观察到的活动。等待更新完成，或者停止其主机上的指定驱动程序并在退出后重新运行修复。有关维护和恢复行为，请参阅 [ 更新修复 ](/cli/update/repair-and-recovery#update-repair)。

An empty update history does not mean the installation is free. If
`openclaw update` reports that another update executor owns the installation and
names cancelled update custody, an earlier cancelled updater exited without
releasing it. Run `openclaw update repair`; it settles that custody once the
updater and its descendants are proven gone, and otherwise reports the blocker,
exits with code 2, and leaves the next update blocked. See
[Update repair](/cli/update/repair-and-recovery#update-repair).

OpenClaw 2026.9.2 不会拒绝新的 CLI 更新，因为存在较旧的运行行：其 [ 准入路径 ](https://github.com/openclaw/openclaw/blob/v2026.9.2/src/cli/update-cli/update-command-run.ts#L77) 创建新运行，其 [ledger](https://github.com/openclaw/openclaw/blob/v2026.9.2/src/infra/update-run-ledger.ts#L250) 仅检查重复运行ID。正常升级，如果旧历史记录仍然存在，则使用更新后的 `openclaw update repair`。此分类帐缺陷不需要包管理器转义。请参阅 [ 更新运行历史记录 ](/cli/update#run-history-and-reports)。

## <a id="retire-update-recovery-data"></a> 退出更新恢复数据

Once you have verified the update and your conversations, ask the agent to clean
up update recovery copies. The `gateway` tool's `update.cleanup` action runs under
the serving Gateway's ownership; no stop is needed. It also accepts `dryRun: true`
for a preview. The standalone CLI keeps its offline apply requirement below.

To preview retained migration originals from a terminal:

```bash
openclaw update cleanup --dry-run
```

使用相同的配置文件和 state/config 覆盖作为更新，并检查报告中打印的状态目录。仅元数据预览可以在网关处于活动状态时运行。要申请，请自行停止该网关，等待其他 SQLite 维护完成，并停止数据库读取器（例如会话列表观察程序）。让它们停止，直到 `openclaw update cleanup` 退出；只读连接可以更改 WAL/SHM sidecar 并使验证无效。清理永远不会停止或重新启动网关。确认默认为**No**；自动化必须显式传递 `--yes`，包括使用 `--json` 时。

Cleanup permanently gives up rollback to eligible originals, including repaired
branches and old provider metadata. Current SQLite history, operator backups,
and protected or unknown artifacts remain. It is not a substitute for a
[pre-update backup](#before-updating-create-a-verified-backup). See
[Update cleanup](/cli/update#update-cleanup) for eligibility, JSON output, and
resuming interrupted deletion.
Private package, command-shim, and Git runtime backups remain owned by the update
transaction and are outside this migration cleanup. Their pre-migration database
snapshot directories are retired once a later update is verified successful. An interrupted entry in update
history does not block cleanup of otherwise eligible migration archives.

## <a id="after-updating"></a> 更新后

成功管理的 `openclaw update` 运行已经重新启动并验证网关。手动安装后或检查报告的问题时请使用这些步骤。

<Steps>

### <a id="run-doctor"></a> 运行 doctor

```bash
openclaw doctor
```

迁移配置、审核 DM 策略并检查网关运行状况。 Doctor 还将活动的官方插件与托管服务在重新启动后加载的 OpenClaw 包进行了比较。在继续之前解决任何插件重新启动准备警告。详细信息： [医生](/gateway/doctor)

Standalone repair allows up to twenty minutes for its pre-repair original-state capture.
If that capture times out, Doctor waits for its workers to settle and reports a
warning with backup and retry instructions; repair-specific migration backups still apply.
Doctor restores a managed Gateway it stopped, including after SIGINT, SIGTERM,
or SIGHUP interrupts repair. If restoration fails, it prints the failure and the
command to start the Gateway after resolving it.

On startup, the Gateway can confirm an unfinished plugin data/settings upgrade
when every plugin migration phase reports no remaining work and its settings
validate. It does not run offline repairs. A remaining migration stays pending
with its phase named in the Gateway log. An explicit state-migration obligation
also stays pending if the installed plugin no longer supplies its detector.
Doctor settles an unused or disabled unavailable plugin's pending upgrade when
there are no retained settings to migrate, even if an earlier update recorded a
required migration. It keeps existing plugin state and defers required migration
or inspection until the plugin is active. Installing or enabling that plugin
does not bypass its migration: runtime admission holds it until Doctor migrates
the state or confirms it is already ready. This deferral clears the inactive
plugin's repair warning without claiming its state was migrated.
For an installed inactive plugin with retained settings, Doctor can inspect both
migration phases without enabling the plugin or registering its runtime or tools.
If its detectors confirm no remaining work and the retained settings validate,
Doctor completes the obligation with a warning and keeps those settings, including
`config.enabled: false`. Detected source data, failed inspection, or settings that
still need repair keep the obligation pending. Missing migration owners still
require the install or enable step named by Doctor.
For a systemd system unit, Doctor
checks stop permission before draining the Gateway; an unprivileged run names
the `sudo systemctl stop <unit>` command for the service owner. Run Doctor as the
state-owning account after that stop, then have the service owner start the unit.

On Linux, `openclaw doctor --fix` can reclaim abandoned updater runtimes even
after a systemd user-manager re-exec. The manager's `--deserialize` argument and
its protected `(sd-pam)` child do not count as runtime holders. Actual runtime
references and unverified same-account processes still preserve the affected
artifacts. An unreadable service-marker environment from a known foreign account,
including root, does not block cleanup without positive OpenClaw or runtime-path
evidence. Unknown process ownership stays conservative. The Doctor performing
cleanup must contain this fix; it can reclaim runtimes left by older updaters
without changing their markers or requiring privileged process inspection.

Running node hosts (`openclaw node run`, including the CLI process their
launcher starts), the macOS app, and its node worker never create updater
runtimes, so they do not block reclamation on any platform unless they reference
a runtime. On macOS, helpers that inherit the Gateway's service environment,
such as credential agents or `adb`, are not OpenClaw processes. A CLI process
whose title hides its command still preserves runtimes unless its launcher shows
a command that never updates.

On Windows, the same reclamation reads native process command lines and working
directories. Processes owned by another account and protected system processes
do not hold runtimes, matching unreadable foreign processes on macOS. A process
of the same account whose command line is hidden still preserves runtimes when
its image is Node.js, Bun, or OpenClaw, and Doctor names its PID.

On Windows, `openclaw doctor --fix` can also retry abandoned backup scratch
cleanup after an older release reported `EPERM` while renaming to an
`openclaw-backup-retired-*` directory. Active backup scratch and published
archives remain protected. See [Backup scratch cleanup](/cli/backup).

如果您使用解压后的 Chrome 扩展，还需运行 `openclaw browser doctor --browser-profile chrome`。对于版本不匹配警告，请从 `chrome://extensions` 重新加载扩展；如果警告仍然存在，请完全重新启动 Chrome。

### <a id="restart-the-gateway"></a> 重启网关

```bash
openclaw gateway restart
```

### <a id="verify"></a> 验证

```bash
openclaw health
```

</Steps>

### <a id="background-exec-notifications-after-an-update"></a> 更新后后台执行通知

Background-command completions can trigger follow-up turns in their originating
session even when recurring automations are disabled. To keep background exec
without these extra model calls, set `tools.exec.notifyOnExit: false` and check per-agent
overrides at `agents.entries.<id>.tools.exec.notifyOnExit`. Use `process poll` to
collect results. See [Background exec notifications](/gateway/background-process#disable-automatic-completion-turns)
for when the setting takes effect.

<a id="rollback" />
<a id="roll-back-a-package-install" />
<a id="roll-back-a-source-checkout" />
<a id="downgrading-across-the-session-sqlite-migration" />
<a id="restore-state-only-when-necessary" />
<a id="verify-the-rollback" />

## <a id="detailed-topics"></a> 详细主题

<CardGroup cols={3}>
  <Card title="其他更新方法" href="/install/updating/update-methods" icon="shuffle">
    在 npm 和 git 安装、源服务器、安装程序和手动包管理器之间切换。
  </Card>
  <Card title="自动更新" href="/install/updating/automatic-updates" icon="clock">
    自动更新程序、每个频道的行为和更新活动。
  </Card>
  <Card title="回滚和恢复" href="/install/updating/rollback-and-recovery" icon="rotate-left">
    降级、自动回滚、更新前备份和分类。
  </Card>
</CardGroup>

- <a id="switch-between-npm-and-git-installs" />[在npm和git安装之间切换](/install/updating/update-methods#switch-between-npm-and-git-installs)
- <a id="source-checkout-servers-(reference-script)" /><a id="source-checkout-servers-reference-script" />[源结帐服务器（参考脚本）](/install/updating/update-methods#source-checkout-servers-reference-script)
- <a id="alternative%3A-re-run-the-installer" /><a id="alternative-re-run-the-installer" />[替代方案：重新运行安装程序](/install/updating/update-methods#alternative-re-run-the-installer)
- <a id="alternative%3A-manual-npm%2C-pnpm%2C-or-bun" /><a id="alternative-manual-npm-pnpm-or-bun" />[替代：手动npm、pnpm或bun](/install/updating/update-methods#alternative-manual-npm-pnpm-or-bun)
  - <a id="package-lifecycle-and-operator-state" />[包生命周期和操作状态](/install/updating/update-methods#package-lifecycle-and-operator-state)
  - <a id="advanced-npm-install-topics" />[高级 npm 安装主题](/install/updating/update-methods#advanced-npm-install-topics)
    - <a id="read-only-package-tree" />[只读包树](/install/updating/update-methods#read-only-package-tree)
    - <a id="hardened-systemd-units" />[硬化 systemd 单元](/install/updating/update-methods#hardened-systemd-units)
    - <a id="disk-space-preflight" />[磁盘空间预检](/install/updating/update-methods#disk-space-preflight)
- <a id="auto-updater" />[自动更新程序](/install/updating/automatic-updates#auto-updater)
  - <a id="update-campaigns" />[更新活动](/install/updating/automatic-updates#update-campaigns)
- <a id="downgrade" />[降级](/install/updating/rollback-and-recovery#downgrade)
  - <a id="automatic-checkpoint-recovery" />[全状态恢复需要备份](/install/updating/rollback-and-recovery#automatic-checkpoint-recovery)
  - <a id="automatic-schema-neutral-rollback" />[自动架构中性回滚](/install/updating/rollback-and-recovery#automatic-schema-neutral-rollback)
  - <a id="before-updating%3A-create-a-verified-backup" /><a id="before-updating-create-a-verified-backup" />[更新前：创建经过验证的备份](/install/updating/rollback-and-recovery#before-updating-create-a-verified-backup)
- <a id="if-you-are-stuck" />[如果你被卡住](/install/updating/rollback-and-recovery#if-you-are-stuck)
  - <a id="unattended-repair-on-your-own-inference" />[无人值守维修自行推断](/install/updating/rollback-and-recovery#unattended-repair-on-your-own-inference)

## <a id="related"></a> 相关内容

- [安装概述](/install)：所有安装方法。
- [Doctor](/gateway/doctor)：更新后的健康检查。
- [迁移](/install/migrating)：主要版本迁移指南。
