---
summary: "切换安装类型、源服务器脚本、重新运行安装程序以及手动 npm/pnpm/bun 更新"
read_when:
  - "您想要在包管理器和 git checkout 之间切换安装"
  - "您直接从服务器上的 git checkout 运行网关"
  - "您需要使用npm、pnpm或bun直接更新或恢复OpenClaw"
title: "其他更新方法"
sidebarTitle: "更新方法"
---

安装类型切换、源服务器参考脚本、安装程序和手动包管理器更新。 [Updating](/install/updating) 指南的一部分。

For [updates requested in chat](/install/updating#from-chat), the agent uses the
built-in updater on standard installations. A directly served Git checkout can
use its documented, host-authorized in-place procedure without an exact revision.
An update request alone does not authorize switching installation methods.

## <a id="switch-between-npm-and-git-installs"></a> 在 npm 和 git 安装之间切换

安装人员驱动的开关在工作所有者退休之前验证更换情况。源包装器以原子方式发布； Same-path npm shim 转换使用经过身份检查的备份，该备份会在失败时恢复，因此失败的候选者会使先前的命令保持可运行状态。在淘汰旧的源包装器之前，更新程序会重新检查其身份和内容，并确认它仍然拥有更新。 `openclaw update` 命令仅在核心后收敛和请求的重新启动运行状况检查成功后才打印其最终成功结果。

On Linux and macOS, when `openclaw update --channel stable` or
`openclaw update --channel beta` switches a Git release installation back to npm,
the update also moves its managed Gateway to the npm package if the update can
verify and rewrite the service definition. A switch with `--no-restart` leaves
the service definition alone. Git-to-Git release updates keep the Git launcher.

候选验证失败后，旧网关将继续服务。激活后，仅当共享和受影响的预先存在的每代理数据库架构版本未更改且配置自候选人激活 Doctor pass 以来未更改时，包恢复才能恢复保留的先前包。候选人首先创建的数据库仅在该数据库类型的受支持架构版本上是中立的。恢复的网关必须通过相同的运行时检查才能报告恢复已完成。架构迁移可防止包自动回滚；替换代码无法撤消迁移的状态。不完整的文件回滚会保留其备份以供检查。参见[自动回滚](/install/updating#automatic-schema-neutral-rollback)。如果较旧的目标不支持保留服务定义，自动恢复将停止并报告错误，而不会使用较弱的选项重试。修复报告的故障，重新运行`openclaw update`，并检查`openclaw gateway status --deep`。请参阅 [ 更新恢复失败 ](/gateway/restart-recovery#recovery-after-a-failed-update)。

在 macOS 上，如果 Doctor 在更新中断后报告已安装但已卸载且禁用的网关 LaunchAgent，请先完成更新验证或 Doctor 和分类。然后使用打印的 `openclaw gateway start` 命令，保留其配置文件和 state/config 或自定义标签覆盖。 `doctor --fix` 诊断禁用的标签，但使已停止的网关保持停止状态。

使用频道更改安装类型。更新程序将您的状态、配置、凭据和工作区保存在 `~/.openclaw` 中；它仅更改安装 CLI 和网关使用的 OpenClaw 代码。

```bash
# npm package install -> Git source checkout and built release
openclaw update --channel dev

# git checkout -> npm package install
openclaw update --channel stable
```

先预览安装模式切换：

```bash
openclaw update --channel dev --dry-run
openclaw update --channel stable --dry-run
```

`dev` creates or reuses a Git source checkout and builds its first release.
The checkout stays the source. The CLI runs the release link; the service starts
through the release launcher. The `stable`, `extended-stable`, and `beta` channels use package
installs. Extended-stable is rejected on a Git checkout without converting it.
If the Gateway is installed, `openclaw update` refreshes the service metadata
and restarts it unless you pass `--no-restart`. Git `--no-restart` builds the
release and leaves it pending for the next service start.

自动包到 Git 的转换当前需要 npm- 拥有的包符号链接。 pnpm 或 Bun- 拥有的安装在停止网关之前拒绝 `--channel dev`；更改该安装的所有者时，请使用 [Git 安装程序](/install/installer)。正常的包到包更新继续使用 pnpm 或 Bun。

Git updates build the complete runtime, including plugins and the Control UI,
in a detached release worktree at the path it serves from. Dev updates preserve local
commits by rebasing the candidate before its build. After validation, the updater
publishes a release link.
It does not move the source checkout's `HEAD` or replace its built runtime.
The running Gateway keeps its release; the next start loads the selected one.
Candidate installs and nested build commands use a private pnpm virtual store,
so preparing an update cannot prune dependencies used by the serving Gateway.
The target's `pnpm-workspace.yaml` pins pnpm's project virtual store, so a
user-level `virtualStoreType: global` setting does not stop the candidate build.
The candidate's temporary workspace settings are restored before checking for
source changes; the source checkout's workspace settings are preserved.
Candidate commands keep the qualified Node first among Node providers on `PATH`,
while preserving launcher-only prefixes such as scoped pnpm shims ahead of it.
This also applies when the selected Node directory was already on `PATH`; its
package-manager executables do not displace those scoped launchers.

在激活软件包或 Git 更新之前，更新程序还会检查共享物理安装的可发现的托管网关。在所选网关停止之前，观察到的活动同级会阻止更新；更新程序在发布时再次检查。通过其自己的服务管理器或确切的启动条目停止同级，然后重试。更新程序不会停止或重新启动同级服务。包 `--no-restart` 仍然允许所选服务继续运行，但该例外不包括使用相同文件的其他服务或启动条目。网关的安装更改观察程序仍然可以重新启动它。如果更新 Doctor 维护停止选定的服务，最终确定将恢复匹配的服务并报告维护重新启动，包括 `--no-restart`。如果无法检查其当前身份，则恢复仍悬而未决。这是对观察到的消费者的检查，而不是对新服务启动的锁定；无法进行检查并不能证明该装置没有消费者。已经运行的旧更新程序保留其自己的激活和最终化行为。

对于在不同根处使用自有托管 Bun 网关进行的软件包安装，`openclaw update` 以网关的软件包根为目标，并保持调用 CLI 安装不变。它验证 Bun 1.4.4+ 和 WAL-safe `node:sqlite` 的服务的实际 Bun 可执行文件，并通过服务安装和重新启动保留其记录的运行时 pin。 Bun 的模拟 Node 版本从未与目标的 `engines.node` 要求进行比较。当更新程序在 Node 上运行时，其 Node 还必须在包替换之前通过目标的引擎和 SQLite 检查，因为最终确定在更新程序运行时运行。

Node 服务保留现有路由：可写的拥有定义通常会移动到调用 CLI 安装； Windows、覆盖或不可写的定义和 `--no-restart` 保留服务根路由。所选的 Node 必须满足目标版本的 `engines.node` 要求。有关所有权检查和旧更新程序限制，请参阅 [ 托管服务更新](/install/updating#recommended-openclaw-update)。

## <a id="source-checkout-servers-(reference-script)"></a><a id="source-checkout-servers-reference-script"></a> 源码检出服务器（参考脚本）

Before manually rebuilding a source checkout, stop every Gateway serving its
`dist` files. Build entry points inspect discoverable managed Gateways, including
sibling profiles, and refuse when a live service shares that output. On systemd,
this includes processes remaining in the service cgroup after its main PID exits.
Follow the reported service/profile stop commands, rebuild, then start those same services.
For the default profile, run these commands from the source checkout:

```bash
openclaw gateway stop &&
git pull --ff-only &&
pnpm install --frozen-lockfile &&
pnpm build &&
openclaw doctor --fix &&
openclaw gateway start
```

The `git pull` and `pnpm install` steps move the checkout to new upstream source
and its dependencies. Omit them when rebuilding local source changes only.

Stop every listed sibling before building and start each one afterward. Preserve
its profile and custom service overrides, or use the matching native service
commands. For a listed launchd job, use its named domain, job, and loaded plist
to select those controls; the profile name alone can identify a different definition.
A Startup-only sibling must be stopped using the exact Startup-file
guidance and restarted through that same Startup entry; updating the selected
service cannot stop that sibling. Start services only after the build succeeds.
If this checkout's built runtime is missing and the CLI cannot run, use those
native controls before rebuilding.
By default, source-runner `gateway stop` and `gateway restart` use the existing
built CLI so recovery does not rebuild first. To apply source changes, use the
stop, build, and start sequence above.
`openclaw update` builds a separate release. It does not rebuild this checkout's
`dist`. Use the stop, rebuild, and start sequence to run local source changes
directly from this checkout.

当安装的网关继续服务时，可以构建具有独立输出的单独候选结帐。该检查观察当前服务；它不会阻止服务在编译期间启动，并且不可用检查不能证明没有网关正在运行。

发现使用已安装的服务定义和调用服务选择器。检查当前 OS 帐户的裸 systemd 模板。不枚举没有安装实例定义或显式选择器的其他活动模板实例。在构建之前使用其本机服务命令停止这些实例。在`system`域中检查发现macOS LaunchDaemons；全局 LaunchAgents 保留在调用用户的 GUI 域中。此观察结果不会授予更新程序对系统 LaunchDaemon 的控制权。

Teams running a gateway directly from a git checkout on a server can update it
with `scripts/update-gateway.sh` from inside that checkout. It is the reference
for a source-server update: it refuses tracked local changes, including build
outputs, and prepares the fetched target in a private checkout. It checks that
`main` can fast-forward, or rebases the local server branch with `--rebase-merges`.
Dependencies install with a frozen lockfile and the candidate builds before the
serving checkout changes. The built candidate checks the selected profile's
configuration and migration inputs through `openclaw update admit` before the
service stops. A refusal or unavailable admission leaves the existing service
running; resolve the reported conflict and retry. After preparation, the script stops its selected service and checks for
other observed managed consumers before publishing source, dependencies, and
generated output together. Stop any shared-install siblings through their own
service owners first; this script does not stop or restart them for you.
The consumer check precedes the first source change; it does not lock out new
service starts during source and runtime publication.

与 `openclaw update` 一样，该脚本默认构建运行时 JavaScript、插件资源和 Control UI，而不生成 TypeScript 声明。如果此签出还需要插件开发的新声明，则在调用脚本时设置 `OPENCLAW_RUN_NODE_SKIP_DTS_BUILD=0`。

此参考脚本需要 **Corepack** 并在获取之前创建临时垫片而无需全局激活。获取后，它会冻结目标提交并检查其确切的 pnpm 引脚是否可以通过私有检查工作区中的这些垫片运行。检查仅包含包管理器元数据，而不包含目标的依赖项、挂钩或配置。元数据丢失或无效、配置失败或版本不匹配在签出更新或重新启动之前停止；修复目标引脚或安装兼容的 Corepack，然后重试。

相同的获取提交用于快进或变基。单独检查生成的候选 pnpm 引脚，因此本地分支覆盖仍然有效。相同作用域的 shim 目录引导嵌套命令的 `PATH`，并且每个操作都使用自己的工作区和锁定文件根。接受的未跟踪构建输入将复制到候选版本中，并在发布前再次检查。结帐内解析的参考资料遵循候选人的相应文件。真正的外部链接仍然是操作员拥有的引用：检查它们的目标身份，但外部目录内容不会递归冻结。保留的运行时事务目录仍然是恢复材料，并且在重试时被排除在候选构建输入之外。

如果停止服务后发布失败，脚本将恢复并验证以前的 Git 修订版并在重新启动之前保留 dependencies/output。它保留了原来的失败。配置和外部操作员数据在此运行时事务之外。更改源或未经验证的子清理会阻止破坏性恢复；报告保留的路径以供检查。如果重新启动经过验证的新运行时失败，该运行时将保持在原位置，因为新进程可能已经在使用它，并且以前的工件仍然可用于操作员恢复。失败的自动调用也会保留其小范围的 pnpm 启动器目录；仅在所有更新子项停止后才删除报告的目录。当 Corepack 不可用时，托管的 [installers](/install/installer) 还支持 npm- 拥有的临时配置；该服务器脚本故意需要 Corepack。

<Warning>
正在运行的旧更新程序或服务器脚本会保留其旧引导代码，即使它检出包含此修复的文件也是如此。如果该较旧的入口点调用环境 pnpm，则操作员必须在引脚更改的第一次更新之前选择与目标兼容的 pnpm 启动器。在开始更新之前，根据预期目标和已知良好的回滚引用验证该启动器。单独更新目标文件并不能修复较旧的运行二进制文件。
</Warning>

调用旧的三参数构建适配器的已运行源服务器脚本仍然拥有其早期的 Git 和依赖项更改。该兼容性路径保留其仅输出恢复；加载较新的适配器无法将旧 shell 的已完成安装移动到停止边界后面。

已发布的 2026.9.4 源服务器脚本也在最终重新启动之前构建。仅当选定的本地拥有的网关为此结帐的物理 `dist` 提供服务时，候选构建入口点才会识别其现有更新标记。现有的源构建事务在写入之前停止该网关。在解决的构建失败时，它会恢复以前的输出并通过其本机所有者重新启动所选服务，保留其定义并重新检查其绑定。原始构建失败仍然可见；自定义 shell 重新启动命令仅在旧调用方成功构建后运行。单独的候选者结帐或仅兄弟匹配永远不会授予停止其他服务的权限。如果该本机停止部分成功然后失败，候选服务将通过其本机所有者重新验证并重新启动原始服务，而无需运行自定义 shell 命令或启动构建。仍然报告原始停止故障，包括任何无法完成恢复的故障。

对于第一跳，旧脚本仍然拥有一次成功的重启，包括编写的自定义重启命令。其空或仅空白重新启动设置仍然是手动的，并且不会触发自动停止。旧脚本无法接收候选进程的恢复状态：成功构建后，候选进程会解决本机自动启动并在返回之前取消其构建备份。因此，随后的旧脚本重启失败需要操作员恢复；它不会获得较新脚本的保留备份保证。未加入的构建编写器或失败的输出恢复会使网关停止并保留恢复材料。

诸如 `dist`、`dist-runtime` 以及包本地的 `dist` 目录等生成输出根目录必须是真实目录。构建会在读取或修改其内容之前拒绝符号链接根目录， 因此清理操作不会影响链接目标。在更新或构建源码检出目录之前，请将输出根目录符号链接替换为真实目录。

```bash
ssh you@server 'cd /path/to/openclaw && scripts/update-gateway.sh'
```

默认停止命令为 `openclaw gateway stop --force`，因此非交互式 SSH 更新可以停止服务。覆盖自定义服务单元的两个命令：

```bash
OPENCLAW_UPDATE_STOP_CMD='systemctl --user stop openclaw-gateway.service' \
OPENCLAW_UPDATE_RESTART_CMD='systemctl --user restart openclaw-gateway.service' \
  scripts/update-gateway.sh
```

自定义自动命令必须一起提供，并且不能为空。完全空的重新启动命令保留操作员拥有的手动生命周期：在调用脚本之前自行停止网关，然后在解决任何故障后自行重新启动。请勿在此模式下设置停止覆盖。该脚本不执行自动停止、重新启动或构建输出回滚：

```bash
OPENCLAW_UPDATE_RESTART_CMD='' scripts/update-gateway.sh
```

对于普通的单用户源码安装，建议改用 `openclaw update --channel dev` — 它会为你管理检出目录、构建和网关重启。

## <a id="alternative%3A-re-run-the-installer"></a><a id="alternative-re-run-the-installer"></a> 替代方案：重新运行安装器

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

添加 `--no-onboard` 可跳过引导流程。若要强制指定安装类型，请传入 `--install-method git --no-onboard` 或 `--install-method npm --no-onboard`。

如果 npm 软件包替换失败后 `openclaw triage` 无法启动，请重新运行安装程序。它直接运行全局包安装，并且可以恢复部分更新的 npm 安装。修复未经验证的网关时，使其停止。

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method npm
```

可使用 `--version` 将恢复固定到特定版本或 dist-tag：

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method npm --version <version-or-dist-tag>
```

## <a id="homebrew-formula-installs"></a> Homebrew 式安装

对于`brew install openclaw-cli`，通过Homebrew更新：

```bash
brew upgrade openclaw-cli
openclaw gateway restart
```

`openclaw update` 保持公式不变并打印这些命令。现有配置文件保留 `openclaw update status --json` 和更新报告中跳过的结果和指导。在手动升级之前停止正在运行的网关，以避免从已删除的桶中加载文件；重启前先备份并运行`openclaw doctor --fix`。

新的或刷新的服务定义使用 Homebrew 的稳定 `opt/openclaw-cli` 路径。要修复仍指向版本化 `Cellar` 路径的服务，请从升级后的 CLI 运行 `openclaw gateway install --force`。 Homebrew 前缀下的全局 npm 软件包继续使用 npm。

## System-package and image-based installs

When your operating system owns the OpenClaw package, nothing OpenClaw-managed runs
Doctor. `openclaw update` skips only installs it verifies as owned by pacman or
FreeBSD pkg. It does not detect bootc or rpm-ostree images, so update those through
the image and do not run `openclaw update` on them. After the system replaces the
package, run `openclaw doctor --fix`. Before staging the new package or image,
[create a verified backup](/install/updating/rollback-and-recovery#before-updating-create-a-verified-backup).

An image-based system swaps the package and reboots, so the Gateway service starts
with the new release already in place; there is no window to stop it and run Doctor
first. If the release needs a state migration, the Gateway refuses to start and exits
with status 78. The generated systemd unit sets `RestartPreventExitStatus=78`, so
systemd does not retry: the unit stays `failed` and the Gateway stays down until you
run Doctor. The service log names the cause, for example:

```text
OpenClaw agent database /home/user/.openclaw/agents/main/agent/openclaw-agent.sqlite uses schema version 24; stop active agents and run openclaw doctor --fix to upgrade it to schema version 38 before using it.
```

After each image upgrade, check the unit and recover if it failed:

```bash
# Is the unit failed? The log tail names the cause.
systemctl --user status openclaw-gateway.service
# Migrate state and restart the Gateway.
openclaw doctor --fix --non-interactive
```

Doctor backs up the database beside it before migrating, then restarts the managed
Gateway. For a system service, run `systemctl status` with `sudo` on its unit, and run
Doctor as the service account with the service's profile and `OPENCLAW_STATE_DIR` or
`OPENCLAW_CONFIG_PATH`. From another account Doctor refuses the mismatched selection or
inspects unrelated state. If Doctor does not restart the unit, restart it with
`sudo systemctl restart`.

Rolling the image back (`bootc rollback`, `rpm-ostree rollback`) swaps the package but
not migrated state. After a migration, restore a verified backup with its matching
release; see [Downgrade](/install/updating/rollback-and-recovery#downgrade).

A failed unit is silent on a host nobody watches. To be notified, add an
operator-owned drop-in; `openclaw gateway install --force` never removes it:

```ini
# ~/.config/systemd/user/openclaw-gateway.service.d/10-on-failure.conf
[Unit]
OnFailure=openclaw-gateway-failed@%n.service
```

```ini
# ~/.config/systemd/user/openclaw-gateway-failed@.service
[Unit]
Description=Notify that %i failed

[Service]
Type=oneshot
ExecStart=/path/to/notify-script "%i failed"
```

Run `systemctl --user daemon-reload` after adding both files. systemd starts the
notifier when the Gateway unit enters `failed`, including after exit 78. For a system
service, use the matching `/etc/systemd/system` paths and drop `--user`.

## <a id="alternative%3A-manual-npm%2C-pnpm%2C-or-bun"></a><a id="alternative-manual-npm-pnpm-or-bun"></a> 备选方案：手动使用 npm、pnpm 或 bun

Prefer `openclaw update` for supervised installs: it can coordinate the package
swap with the running Gateway service. When a manual installation is required,
for example to bypass an older installed updater once, use this procedure for an
OpenClaw-managed Gateway service. Other pages link here instead of repeating it.

1. Create a [verified backup](/install/updating/rollback-and-recovery#before-updating-create-a-verified-backup).
2. Stop the Gateway. Package managers replace files in place, and a running
   Gateway can otherwise try to load core or plugin files mid-swap.
3. Install the target with the package manager that owns the installation.
4. Run `openclaw doctor --fix` so the new build applies canonical config and
   migrated state before the Gateway starts.
5. Refresh the service definition with `openclaw gateway install --force`.
   Installation starts the service.
6. Run `openclaw gateway start` to confirm readiness, then verify with
   `openclaw gateway status --deep`.

For an npm installation:

```bash
openclaw gateway stop
npm i -g openclaw@latest --allow-scripts=openclaw
openclaw doctor --fix
openclaw gateway install --force
openclaw gateway start
openclaw gateway status --deep
```

Run each command only after the previous one succeeds. The install command is
for npm 12 or npm 11.16+; on npm 11.15 and earlier, omit
`--allow-scripts=openclaw`. For pnpm or Bun, replace the install command with
the matching command below. Replace `latest` with an exact version or tag when
a refusal or recovery message names one. Keep the same service account, package
manager, installation prefix, profile, and state/config overrides throughout.
In a non-interactive shell, such as a script, `openclaw gateway stop` requires
`--force`. For a custom supervisor or foreground Gateway, stop and start it
through its owner instead of the `openclaw gateway` service commands.

When a refusal or recovery message sends you here so that a newer CLI can run
`openclaw update repair`, run that repair while the Gateway is still stopped:
right after `openclaw doctor --fix`, before refreshing and starting the service.
Recovering an interrupted update handoff counts a Gateway and its workers
started within that handoff's recovery grace as possible handoff work, so repair
can refuse with `Handoff descendants remain alive or unverified` and their PIDs.
If you already started the Gateway, run `openclaw gateway stop`, then
`openclaw update repair`, then `openclaw gateway start`; repair does not restart
a Gateway that you stopped. See [`update repair`](/cli/update/repair-and-recovery#update-repair).

Check `openclaw update status` for unfinished plugin upgrades and their repair
commands. Normal CLI commands and Gateway startup do not apply deferred plugin
migrations.

OpenClaw 2026.10.10 through 2026.11.2 can report `spawnSync node ETIMEDOUT` while
probing SQLite headers in a large state directory, because they check every path
in one child with a 10-second deadline. When the path list is too large to send to
that child, the same probe instead fails with `Could not determine whether backup
files are SQLite databases` and `Invalid string length`; warming the file cache does
not help that form, so remove regenerable directories or go straight to the manual
first hop described below. Candidate safety checks do not replace the
installed updater's backup implementation: its original-state capture and update
backup discovery still use the installed code, including its retained runtime.
Selecting a candidate with the batched probe does not repair that running updater.

A cold file cache makes this timeout much more likely. Read each file once, then run
the update again straight away, adding any workspace directories outside the state
directory:

```bash
find "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}" -type f -exec head -c 16 {} + > /dev/null
openclaw update
```

This needs no file changes, but it only helps when the cached probe fits inside
10 seconds, which depends on the path count and the host. Regenerable directories
such as `node_modules` in a workspace count too, so removing them can also help.
If the update still times out, use the manual procedure above for the first hop. Its backup step can
use `openclaw backup create --no-include-workspace --verify`, which keeps database
coverage and skips workspace files; preserve your workspaces separately. If that
also times out, stop the Gateway and other state writers and take a verified
filesystem or volume snapshot covering the state, config, credentials, and
configured agent and workspace directories before replacing the package. Do not
copy only the main file of a live SQLite database or edit installed distribution
files to bypass the probe.

The batched probe first shipped in 2026.11.5-beta.1 and stable 2026.11.3. A release
without it, including 2026.11.1 and 2026.11.2, can hit this failure again on its own
next update.

On any platform, the published OpenClaw 2026.9.3 and 2026.9.4 updaters can exhaust
their fixed 30-second baseline package-fingerprint budget before replacing any
files. They then report `Installation recovery is unverified`,
`Package rollback verification timed out`, or `retained package tree changed`
even when the installed tree is unchanged.
A newer candidate cannot repair the updater already running. Install the target
release once with the manual procedure above. Published OpenClaw 2026.9.5 and
later include the baseline-timeout fallback.

The published OpenClaw 2026.9.7 and 2026.9.8 updaters can fail at `package-swap`
with `Package publication recovery permissions are unsafe` once
`.openclaw.package-activation-<key>.control` exists beside the package. An earlier
update or failed attempt leaves that receipt, so each retry fails the same way.
These updaters hard-link its `operation.sqlite` journal into their retained runtime
during the update and remove the extra link when that runtime is cleaned up.
Afterward the journal shows owner-only permissions and one link, so tightening
permissions, `openclaw doctor --fix`, and `openclaw update repair` do not prevent
the next attempt from failing. A newer candidate cannot repair the updater already
running. Install the target release once with the manual
procedure above and keep the receipt; later updaters replace it themselves.
Published OpenClaw 2026.9.9 and later keep the receipt out of their retained runtime.

具有安装替换检测功能的网关还会在其维护标记上检查已安装的版本。如果正在运行的版本和已安装的版本不同，则网关会记录替换，停止接受新工作，并在移交给其服务管理器之前为活动工作提供现有的有界关闭窗口。前台网关退出并带有再次运行 `openclaw gateway run` 的指令。状态和医生在网关排空时报告更换情况。随后，`openclaw gateway status --deep`、`openclaw update status` 和 Doctor 将记录的替换显示为历史信息，直到下一次网关关闭。该记录本身并不能确认新网关是否正常。如果回复的传送模块在发送开始之前消失，则回复仍符合恢复条件，而不是被视为不确定的发送。此恢复无法防止包管理器就地交换期间的每次失败，并且较旧的正在运行的网关无法从安装在其下方的文件中获取它。 `openclaw update` 仍然是协调替换的受支持路径。

发行包包括生成的兼容性文件，用于在支持的升级窗口中从更新程序延迟导入，包括 2026.9.1 服务重新启动路径。这些文件让旧的更新程序在其安装被替换后完成。它们不会保留正在运行的网关的旧模块状态，不会覆盖任意插件导入，也不会在不重新启动的情况下安全地回滚到旧的已发布包。

For a root-owned Linux system-global install, if `openclaw update` fails with
`EACCES`, follow the manual procedure above with the system npm that owns the
root-owned global prefix as the install step. Use the same profile
flags/environment you normally use for that Gateway. Replace `/usr/bin/npm` with
that npm on your host; the same npm version rule applies to
`--allow-scripts=openclaw`:

```bash
sudo /usr/bin/npm i -g openclaw@latest --allow-scripts=openclaw
```

For a deeper check after the Gateway starts:

```bash
openclaw --version
curl -fsS http://127.0.0.1:18789/readyz
openclaw plugins list --json
openclaw gateway status --deep --json
openclaw doctor --lint --json
```

When `openclaw update` manages a global npm install, it installs the target
into a temporary npm prefix first. The candidate package validates the host
Node version during `preinstall`; OpenClaw verifies the packaged `dist` inventory
before swapping the clean package tree into the real global prefix. Pending
lifecycle work is recorded in `.openclaw-lifecycle-pending` at the package root,
outside the `dist` inventory. `postinstall` removes that marker after completion.
If package scripts were skipped, the CLI completes the pending lifecycle before
running any command, including `--version`; failure stops the command with
reinstall guidance. The updater checks the owning npm before mutation. On npm
11.15 and earlier it omits the unsupported lifecycle-policy flag. On npm 12 and
npm 11.16+, it approves only the candidate OpenClaw lifecycle; transitive
dependency scripts remain unapproved.
This avoids npm overlaying a new package onto stale files from the old one. If
the install command fails, OpenClaw retries once with `--omit=optional`, which
helps hosts where native optional dependencies cannot compile.
The packaged lifecycle restores the matching precompiled fs-safe dependency
when that retry omitted it. It uses the version declared by the installed
fs-safe package and does not run dependency build scripts. Repair works on Node
and Bun and preserves any existing native package. A working native binding
needs no extra download. Unsupported hosts or failed downloads produce
a warning and allow installation to finish; explicitly disabling fs-safe native
support also skips this repair.

对于 npm 12 上的本地 tarball 目标，存档文件名和每个父目录必须不含逗号。请参阅 [ 安装程序路径要求 ](/install/installer)。

OpenClaw- 托管的 npm 更新和插件更新命令还会清除子 npm 进程的 npm 的 `min-release-age` 供应链隔离（或较旧的 `before` 配置密钥）。该策略的存在是为了提供一般保护，但明确的 OpenClaw 更新意味着“立即安装所选版本”

```bash
pnpm add -g --allow-build=openclaw openclaw@latest
```

如果 pnpm 11 安装了 OpenClaw 2026.7.1，请运行该手动命令一次。该版本早于 pnpm 11 的独立全局包布局，因此其更新程序可能会将另一个 npm 安装误认为是正在运行的 CLI。更高版本保留 pnpm 所有权并在更新期间遵循替换包根。它们还使用所属管理器报告的全局 bin 目录，并在可用的 pnpm 命令报告另一个全局根目录时，或者当调用包是孤立的或不是唯一活动的 OpenClaw 安装时在突变之前停止。

pnpm 12保留了`global/v11`布局；布局编号不需要与 pnpm CLI 主要版本匹配。新的或修复的网关服务定义使用活动项目哈希链接，因此保存的命令在 pnpm 替换其版本化项目目录后仍然存在。所有权检测还可以识别已指向项目 `.pnpm` 目录内部的命令。分阶段的 pnpm 更新隔离了全球项目及其启动器。 OpenClaw 通过 pnpm 10/11 的 CLI 配置和 pnpm 12 的子进程环境配置来设置暂存 bin，然后在安装前验证两个目标。仍然报告实时目标的管理器会在激活之前停止更新。

如果 OpenClaw 与另一个软件包共享 pnpm 全局安装组，则自动更新程序会在更改组之前停止。手动更新原始的逗号分隔组，以便其同级包和构建策略保持不变。

```bash
bun add -g --trust openclaw@latest
```

`--trust` allows OpenClaw's lifecycle scripts. The standard `openclaw update`
path applies the same OpenClaw-only Bun trust when it owns the install.
For Bun-owned updates, package-manager checks and installs use the verified
service Bun when updating a managed service root. Otherwise they use
`process.execPath` when the updater runs under Bun, with bare `bun` from PATH
only as the final fallback. A missing or different PATH Bun does not replace
an explicitly selected executable. Package-manager ownership detection is
unchanged; locating an installation under `~/.openclaw` does not make it Bun-owned.
On Windows, the staged updater rejects Bun installs before stopping the Gateway
because it cannot relocate Bun's binary launchers. Follow the manual procedure
above with `bun add -g --trust openclaw@<resolved-target-version>` as the
install step; verify with `openclaw update status`.

### <a id="package-lifecycle-and-operator-state"></a> 包生命周期和操作员状态

包生命周期挂钩验证 Node 运行时并仅更新包本地工件：已安装的 `dist` 树和生命周期标记。插件注册表和操作员状态迁移属于Doctor，而不是软件包安装。 Doctor 还删除了真正悬空的全局插件运行时链接，但保留了共享和版本化的运行时缓存以及指向它们的有效链接：其他安装或配置文件可能仍然使用它们。 `openclaw update`安装候选后仍然运行Doctor；手动更换软件包后，请在重新启动网关之前运行 `openclaw doctor --fix`。

在标记的 Windows 2026.9.4 更新期间，程序包生命周期还会要求 Doctor 的只读模式预检在激活之前拒绝不兼容的共享状态升级。它不会迁移操作员状态。独立软件包安装不会运行此遗留更新程序检查。

新的后核心延续在插件收敛之前运行修复 Doctor，包括当较旧的更新程序已经在没有 `--fix` 的情况下运行 Doctor 时。即使配置本身不需要修复，这也会完成挂起的遗留状态。

Doctor 还将漂移的活跃官方 npm 插件引入到已安装的 OpenClaw 版本中，尊重记录的非默认标签和比其插件队列更新的引脚。它使用与 `openclaw update` 相同的插件更新程序，并保持第三方插件不变。不可用的插件会产生警告并说明原因；它不会阻止其他修复的完成。恢复注册表访问或等待丢失的包，然后重新运行 `openclaw doctor --fix`。

`OPENCLAW_DISABLE_BUNDLED_PLUGIN_POSTINSTALL=1` 跳过程序包本地安装后清理，但仍完成生命周期标记。医生迁移仍然启用。

<Warning>
较旧的软件包（包括 `2026.8.1`）可以在安装过程中迁移状态数据库，即使设置了安装后选择退出。升级前备份。要在不更改工作网关的情况下评估受影响的包，请使用具有单独的主目录、配置目录和状态目录的一次性环境。仅使用不同的 npm 前缀并不能隔离操作员状态。
</Warning>

### Stuck on 2026.9.3

The published 2026.9.3 updater has a fixed five-minute limit that can stop an
upgrade before it finishes. A timeout fix in the target release cannot replace
the updater already running. Bypass that older updater once with the
[manual procedure](#alternative-manual-npm-pnpm-or-bun).

Automatic official-plugin drift repair was added after 2026.9.5. If the installed
release still prints **Fix each drifted plugin** after `openclaw doctor --fix`,
run its printed `openclaw plugins update` commands before refreshing and
starting the Gateway service. Once installed, a build
with automatic drift repair performs those official-plugin updates during
`doctor --fix`; any remaining readiness warning names the plugin that still
needs attention.

### <a id="advanced-npm-install-topics"></a> 高级 npm 安装主题

<AccordionGroup>
  <Accordion id="read-only-package-tree" title="只读包树">
    包生命周期完成后，OpenClaw 在运行时将打包的全局安装视为只读，即使全局包目录可由当前用户写入。插件包实时安装在用户配置目录下的 OpenClaw- 拥有的 npm/git 根目录中，并且网关启动不会改变 OpenClaw 包树。

    某些 Linux npm 设置将全局包安装在 root 拥有的目录下，例如 `/usr/lib/node_modules/openclaw`。 OpenClaw 支持该布局，因为插件 install/update 命令在该全局包目录之外写入。

  </Accordion>
  <Accordion id="hardened-systemd-units" title="硬化 systemd 单元">
    授予 OpenClaw 对其 config/state 根的写入权限，以便显式插件安装、插件更新和医生清理可以保留其更改：

    ```ini
    ReadWritePaths=/var/lib/openclaw /home/openclaw/.openclaw /tmp
    ```

  </Accordion>
  <Accordion id="disk-space-preflight" title="磁盘空间预检">
    在包更新和显式插件安装之前，OpenClaw 会尽力对目标卷执行磁盘空间检查。空间不足会产生一条带有已检查路径的警告，但不会阻止更新，因为文件系统配额、快照和网络卷可能会在检查后发生变化。实际的包管理器安装和安装后验证仍然具有最终决定权。

    对于包更新，检查在注册表查找和数据库架构验证之前运行。托管更新运行会在更新历史记录中保留警告，因此它也会显示在 Control UI 中。

    Before staging a replacement, a read-only snapshot check measures the known SQLite database families, including WAL, SHM, and journal files. Its non-warning diagnostic entries in `openclaw update status --json` record each family's size, largest first. Current candidate copies need the total family bytes plus the largest family and 64 MiB for metadata. Separately, the pre-migration database snapshot uses the same calculation as activation: the total family bytes, plus the larger of one family for staging and room for the migration (the largest database and 64 MiB) when the snapshot shares the database volume. A snapshot that does not fit is skipped with a warning and the update continues; without it, the previous version cannot be restored once the new version's migration commits, so a failed update is fixed forward. The update refuses only when the database volume lacks room for the migration itself, and names how much to free. An install already serving from a Git release runs no snapshot check. Plugin copies and registered external databases remain unknown until the complete check after staging.

    Snapshot space is checked at the existing destinations: `TMPDIR`, the capture directory beside the state directory, and the system temporary directory. Git and package updates refuse before staging when every candidate destination has known free space below the snapshot requirement, or when the database volume has known insufficient room for the migration. A pre-migration snapshot that does not fit is reported and skipped, not refused. Refusals report the required and free bytes and the database families that dominate the requirement. When recovery copies from earlier updates are already retirable, an interactive update offers to remove them and checks again; other updates name their size in the refusal ([details](/cli/update/how-updates-run)). Free space on the reported backup or source volume; changing `TMPDIR` only helps a candidate-copy shortfall. Database sizes are inventory for the temporary snapshot, not database-health or growth warnings. A successful check needs no database cleanup. If measurement fails, the updater warns that it will check again after staging. A usable candidate alternative or unknown free-space reading does not itself stop the update. This is an early check of known database sizes, not a reservation: builds, retained runtimes, plugin copies, and concurrent disk use can consume space afterward, so activation still checks its complete inventory before migration. Package and Git targets that are already current need no candidate snapshot. The updater preserves a config copy, not a full-state backup.

    对于直接 CLI 更新，调用操作员设置的暂存变量（`TMPDIR`、`TMP` 和 `TEMP`）优先于托管服务默认值。例如，`TMPDIR="$HOME/.cache" openclaw update` 首先检查该目录，并在快照容量报告中将其标记为 `explicit-tmpdir`。该服务仍然拥有安装、配置文件、状态和运行时路径选择。此优先修复属于已安装的更新程序，并对其在安装后执行的更新生效；新的候选者无法更改旧的更新者的环境合并。

    `TMPDIR` is scratch placement, not a relocation of the installation or durable state. Large update writes have these owners:

    | Data | Location |
    | --- | --- |
    | Retained updater runtime | Explicit `TMPDIR`, otherwise a sibling of the installation when possible so unchanged files can be hard-linked; system temp is the fallback. |
    | Disposable candidate state and plugin rehearsal | A capacity-checked directory, preferring explicit `TMPDIR`. |
    | Plugin source captures during update finalization | Explicit `TMPDIR`; ordinary Gateway captures remain under the state directory. |
    | SQLite read-only inspection snapshots | Explicit `XDG_CACHE_HOME`, then `TMPDIR` during updates; ordinary inspection retains its platform cache default. |
    | Original-state captures | `<state-dir>.update-captures`, retained there so later recovery and cleanup can discover them. These are durable recovery artifacts, not disposable temp files. Known payload space is checked before capture; an unavailable optional capture produces a warning. |
    | Doctor migration backups | Beside the database being migrated, retained for recovery rather than moved with temporary scratch. |
    | Package candidates and rollback images | Beside the package-manager installation, so activation and rollback can rename on the same filesystem. Database backup admission checks the backup and restore volumes before migration. |
    | Installed plugin projects | The selected state directory's npm/git roots; these are the installed plugins. |
    | npm cache | npm's configured cache, independently of `TMPDIR`. Set npm's existing `npm_config_cache` variable to move it. |

    A large temp volume does not supply free space to these durable destinations. Preserve recovery artifacts when freeing space. After a failed update, retry the reported recovery command or `openclaw update repair`; do not delete journals or captures to clear a pending recovery hold.

    此检查在已安装的更新程序中运行；已安装的 2026.9.3 更新程序会为其自己的第一个升级跃点保留其先前的行为。

  </Accordion>
</AccordionGroup>
