---
summary: "Run, update, and troubleshoot the Gateway included with the macOS app"
doc-schema-version: 1
read_when:
  - Running the Gateway included with OpenClaw.app
  - "调试 macOS 网关 launchd 服务"
  - "为macOS安装网关CLI"
title: "macOS 上的网关"
---

OpenClaw.app includes everything needed to run a Gateway on your Mac. You do
not need to install Node, Bun, or a global CLI.

On a fresh setup, the Gateway starts and stops with the app. You can also
[keep it running in the background](/platforms/mac/bundled-gateway#launchd-gateway-as-launchagent). If a Gateway
already runs on the configured port, the app connects to it instead of starting
another one. Independently managed Gateways keep their existing lifecycle.

For first-time setup, start with [Onboarding (macOS app)](/start/onboarding).
This page covers local hosting, updates, recovery, and runtime details.

## <a id="automatic-setup"></a> 自动设置

On a fresh local setup with no configuration or saved connections, opening the
app shows **Setting up OpenClaw on this Mac**. The app prepares its runtime,
starts the Gateway, and opens automatic setup in the dashboard.

- Choose **Set up manually** to use native setup. Its **Getting things ready**
  page prepares the same runtime when needed.
- Existing configurations keep their connection.
- Setup needs no runtime download, Terminal, Homebrew, or administrator access.
  Connecting an AI provider may still need internet access.
- Setup waits while Gateway startup retries. If startup fails, the relevant
  native setup step opens. Failure or cancellation leaves onboarding unfinished.

See [Onboarding (macOS app)](/start/onboarding) for eligibility and fallbacks.

### Terminal commands

The app creates `<state>/bin/openclaw` to run its bundled CLI with Bun and SQLite,
unless that would replace an existing operator-selected terminal default.
By default, `<state>` is `~/.openclaw` or `~/.openclaw-<profile>`.

When the app runs from a persistent location, it also links `openclaw-mac` beside
that command. The first persistent installation adds `~/.openclaw/bin` to the
usual Bash, zsh, fish, or POSIX sh startup files, respecting `ZDOTDIR` and
`XDG_CONFIG_HOME` without overriding an existing PATH-selected command. A fresh named-profile install
links its profile command there, so plain `openclaw qr` selects that installation.
Open a new terminal after installation.

Later installations preserve that terminal default, even when its Gateway is
offline. Existing configuration for another profile prevents a later install
from claiming the default. No configuration or Gateway state is moved or merged.
For a different installation, use its full command path, for example
`~/.openclaw-<profile>/bin/openclaw qr`. Explicit `--profile` flags and inherited
`OPENCLAW_PROFILE` override the launcher default.

Apps running from Downloads, Desktop, a disk image, or a temporary directory
such as `/tmp` do not change shell profiles. The app preserves operator-created
`openclaw` files and links, and reports shell integration failures in its logs.

### Existing and development Gateways

Remote connections and independently managed local Gateways skip runtime
installation. Attach-only mode does not prompt for a CLI to run the app's node.

Pausing does not change who manages the Gateway, even if stopping an app-managed
service removes its LaunchAgent record. If an independent endpoint is unavailable
when reconnecting, local setup becomes available again. If the service ownership
record cannot be read, installation stops: check the LaunchAgent and retry.

Unbundled DEBUG builds use a separate installer and channel chooser. See
[macOS development setup](/platforms/mac/dev-setup).

### Set up Chrome

In the dashboard, choose **Settings → This Mac → Set up Chrome on this device**.
This also works on remote-only and attach-only Macs. Use the same action to retry.

You approve Chrome's permissions. Opening OpenClaw alone does not inspect or
change Chrome data. For setup and troubleshooting, see
[Chrome extension](/tools/chrome-extension).

## <a id="manual-recovery"></a> 手动恢复

Use **Retry setup** after a failed bundled setup. If the bundled runtime is
missing or incompatible, reinstall OpenClaw.app. Installing a global CLI does
not repair the app's runtime.

The app automatically restarts a crashed Gateway, including an illegal instruction
(`SIGILL`), after 1, 2, 4, then 8 seconds. It stops after five fast failures and
preserves the crash output in the Gateway log. A minute of healthy operation resets
that limit. Update or reinstall the app if failures persist, and include the log
when reporting them. The app does not automatically switch to Node.

For an app-managed Gateway with an exact-version policy, **Retry setup** updates
an older package through its installed CLI before starting it. Failed updates
can be retried. Channel policies and operator runtime pins keep their existing
update path.

### Install an independent Node Gateway

An independently managed [Node Gateway](/install/node) is an alternative to the
bundled Gateway. Connect the app to it after installation. This is also an option
for unbundled development setups.

1. Find the app version in **About OpenClaw**, or run
   `openclaw-mac status --json` to see its version and build.
2. Use Node 26.12.1+ (recommended) or Node 24.22.1+.
3. Install the matching OpenClaw version:

   ```bash
   npm install -g openclaw@<version> --allow-scripts=openclaw
   ```

   This command requires npm 12 or npm 11.16+. On npm 11.15 and earlier, omit
   `--allow-scripts=openclaw`.

## <a id="launchd-(gateway-as-launchagent)"></a><a id="launchd-gateway-as-launchagent"></a> Launchd（网关为 LaunchAgent）

macOS 应用程序可以将网关作为后台服务而不是子进程进行管理。打开 **在应用程序关闭时保持 OpenClaw 运行** 旁边的 **在登录时启动** 在仪表板设备设置中或在捆绑入门期间。全新设置已关闭。启用它会停止子进程并启动后台服务；禁用它会删除该服务并启动应用程序拥有的子项。该控制对于独立管理的网关和不托管本地网关的连接不可用。当此首选项更改时，暂停的网关将保持暂停状态。

### Switch hosting modes

如果替换网关无法启动，应用程序将恢复之前的托管模式并在报告故障之前验证其运行状况。操作员更改服务，或在切换过程中暂停或退出，将停止自动恢复；该应用程序保留较新的选择并报告无法完成的内容。

If switching to app hosting would lose service settings, the app leaves the
service unchanged. Move the reported settings into the profile's persistent
configuration or `.env` file, run `openclaw gateway install --force`, then retry.
Do not rely on temporary shell variables surviving service reinstallation.

### Manage the service from the CLI

标签：`ai.openclaw.gateway`（默认配置文件），或 `ai.openclaw.<profile>` 用于指定名称的配置文件。

Plist 位置（每用户）：`~/Library/LaunchAgents/ai.openclaw.gateway.plist` （或 `ai.openclaw.<profile>.plist`）。

CLI 也可以直接安装：`openclaw gateway install`（命名配置文件通过 `OPENCLAW_PROFILE` 环境变量选择）。从应用程序启用现有服务会保留其保存的运行时 pin。如果该引脚无效，则使能失败，错误CLI；使用 `--runtime` 或 `--runtime-path` 显式重新安装以替换保存的引脚。禁用它会卸载 LaunchAgent，从而删除该引脚。

In service mode:

- **OpenClaw Active** enables or disables the LaunchAgent.
- Quitting the app does **not** stop the Gateway; launchd keeps it alive.
- Other listeners are left running. Resolve port conflicts through the process
  or service that owns them. If the app cannot determine service ownership, it
  defers installation.

使用 CLI 进行生命周期检查和恢复：

```bash
openclaw gateway status --deep
openclaw gateway restart
```

To keep a local Gateway alongside a remote primary, enable **Also run a Gateway
on this Mac**. See [local hosting alongside a remote primary](/platforms/mac/remote#run-a-local-gateway-alongside-a-remote-primary).

### Runtime pins and migration state

For bundled services, an app update replaces only app-managed runtimes under
`<state>/runtime/`. Other executables stay unchanged. If you see **Gateway service uses an
operator-pinned runtime; update it yourself**, update that installation through
its owner.

If status reports `migrationPending`, run `openclaw doctor` or complete a CLI
start/repair. The current runtime stays selected until migration completes.
For storage and migration details, see
[local service runtime state](/reference/database-schemas/layout#local-daemon-service-intent).

### <a id="unexpected-repeated-restarts"></a> 意外重复重启

如果网关在更新后重复重新启动，请运行以下命令：

```bash
openclaw gateway status
openclaw doctor
```

Look for unexpected `ai.openclaw.*` jobs, especially ones with KeepAlive or
commands that start, stop, or restart the Gateway. Status lists their labels
and programs; JSON output uses `service.foreignLaunchdJobs`. Restart warnings
can identify likely jobs, but a restart count alone does not prove the cause.

要删除已确认的杂散网关生命周期作业并验证恢复：

```bash
openclaw doctor --fix
openclaw gateway status
openclaw health
```

Doctor removes only jobs it can verify as stray Gateway lifecycle commands.
It reports each removal and preserves managed LaunchAgents, unrelated jobs, and
jobs it cannot identify. Service repair is disabled during updates, under
external supervision, and for isolated install identities.

Do not use `launchctl submit` or an ad-hoc KeepAlive job to run updates or
Gateway lifecycle commands: they can create restart loops. Use the managed
update workflow, then verify status and health. See [Doctor](/gateway/doctor).

### <a id="attach-only-development"></a> 仅附加开发

当另一个进程已经占用本地 Gateway 时，运行开发应用，而不安装或更改其 LaunchAgent：

```bash
scripts/restart-mac.sh --attach-only
```

直接使用 `--attach-only` 或 `--no-launchd` 启动应用会产生相同的效果。此覆盖设置会持久化到 `~/.openclaw/disable-launchagent`；删除该文件即可恢复由应用管理的 launchd 行为。

命名配置文件仍然要求侦听器属于该配置文件的网关服务。仅附加模式不允许附加其他进程或配置文件。如果发生端口所有权冲突，自动恢复会保留故障，而不是重复重新打开仪表板。解决冲突，然后重新启动应用程序。

### Logs and installation identity

- Gateway 标准输出：`~/Library/Logs/openclaw/gateway.log`（配置文件使用 `gateway-<profile>.log`）
- Gateway stderr：合并到同一个`gateway.log`文件中，因此记录器启动之前发生的启动失败仍然被记录
- 如果主机循环并重复 `EADDRINUSE` 或快速重启，请检查 `ai.openclaw.gateway` / `ai.openclaw.node` LaunchAgents 和 [ 网关故障排除 ](/gateway/troubleshooting#macos-launchd-supervisor-loop-with-duplicate-gateway%2Fnode-launchagents) 中的 launchd- 标记解决方法是否重复。

The shell CLI and running Gateway can belong to different installations even
when their versions match. Use `openclaw gateway status --deep` and
`openclaw health` to check the service command and runtime. For an app-managed
Gateway, choose **Retry** in the app. A healthy process is not enough if the app
still reports unfinished repair work.

## <a id="app-hosted-lifecycle-and-updates"></a> App 托管的生命周期和更新

Update OpenClaw.app to update its bundled Gateway. Bundled installations do not
run npm self-update. Rebuilds with the same public version also replace the
runtime.

### Startup and crash recovery

After a child process crashes, the app retries after 1, 2, 4, and 8 seconds.
The failure count resets after 60 healthy seconds. A fifth rapid failure stops
restarts and displays the error with the Gateway log tail.

Pausing or quitting allows graceful shutdown before forcing an unresponsive
app-hosted Gateway to exit.

### What an app update does

1. Prepares the new runtime.
2. Runs Doctor for migrations and required plugin repairs.
3. Restarts the Gateway in its selected hosting mode.
4. Verifies health before removing old builds.

A paused Gateway stays paused. External services and channel policies keep their
existing ownership rules.

If required repair cannot finish, recovery stays pending. The app restores the
previous service when possible. If Doctor cleanup cannot be confirmed, the
Gateway stays stopped. Keep the reported diagnostics before retrying; plugin
warnings remain visible.

### Legacy and remote installations

Existing app-managed Node services update through their installed CLI and retain
their runtime pin. If that runtime cannot be verified, the app offers a retry
instead of replacing it with a fresh installation.

With a remote primary, a legacy Mac node service and the local companion Gateway
update separately. Both must be healthy before the update completes. The
bundled private worker is not a Node LaunchAgent.

### Replace a release app with a local build

Package the rebuild with the release identity. A default debug package has
separate permissions, default-profile preferences, and saved Gateway profiles.
It also prompts for login-keychain access to the release app's Keychain items.
See [Replace an installed release app](/platforms/mac/dev-setup#replace-an-installed-release-app).

### <a id="existing-app-managed-node-services"></a> 现有应用管理的 Node 服务

<Accordion title="Migration steps, exclusions, and recovery">

For the default profile, migration happens after onboarding in two attempts:

1. **Update Node first.** An older installation uses its managed updater to
   reach the app's version. The core updater handles backups, rollback, and
   database migrations. Failure leaves Node in place and shows the existing
   update error and Retry window.
2. **Switch on the next launch or Retry.** Once update or repair is complete
   and versions match, the app prepares bundled Bun and reinstalls the service
   with matching Bun, package, and SQLite paths. It checks health before
   completing migration.

If the second step fails, the app reinstalls and verifies the retained
same-version Node command, then shows the error with Retry. Old Node tools and
the npm package stay available for recovery. Pausing and relaunching preserves
this Node recovery path; it does not skip the version update or enable the
hosting toggle early.

#### Checks before replacing a service

The app checks service ownership and the saved runtime choice before replacement
or rollback. Uncertain state stops installation. A runtime or service change
made by the operator is preserved and reported, not overwritten or retried.

Rollback restores the retained runtime and does not require the failed Gateway
to be running. If the app's bundled runtime is missing or incompatible,
reinstall OpenClaw.app before retrying recovery.

#### Installations that stay on their current runtime

Automatic registered-service migration excludes:

- Channel-policy installations.
- Independently managed services.
- Services with operator runtime pins, including pins to the app's Node tools.
- Named profiles.

#### Resume a paused legacy installation

A paused legacy Node installation keeps background-service hosting even if an
older app removed its LaunchAgent. This applies to default and named profiles
with an exact or unset install policy. Pausing does not install or update a
runtime.

On **Resume**, an older installation updates to the app's version, then switches
to Bun and verifies health in the same attempt. If the switch fails, the app
restores the same-version Node service and offers Retry. Fresh profiles keep
app hosting. Attach-only, channel-policy, and independently managed installations
are not adopted.

A compatible newer Node installation resumes without being downgraded or
switched to an older bundled runtime. Recovery completes only after health
checks and required migrations finish.

</Accordion>

## <a id="version-compatibility"></a> 版本兼容性

私人工作人员必须匹配应用程序的构建来源，而不仅仅是其版本号。缺失或不兼容的工作负载会产生可见的工作错误；重建或重新安装应用程序。更改 CLI 通道或更新全局 CLI 不会修复此私有有效负载。未捆绑的 Swift 开发版本可以使用 checkout 的新鲜度感知源运行程序。

如果网关更新将共享状态数据库架构提升到超出私有工作人员支持的版本，则也更新并重新启动 OpenClaw.app。重新启动外部网关不会替换应用程序拥有的工作线程。来自较旧读取器的架构版本错误并不意味着升级后的网关数据库已损坏。

对于捆绑的本地网关，应用程序会根据其自己的构建来源来验证种子运行时； Node版本要求没有门设置。非捆绑开发版本根据其安装策略检查外部 CLI。连接的网关使用连接和运行状况检查，而不是本地 CLI 安装诊断。设置失败后使用**重试设置**，或者从菜单栏打开**连接…→连接**，修复后选择**重新检查**。当仪表板无法到达网关时，连接窗口仍然可用。

For a bundled app, Connection reports the connected local Gateway's version,
or the installed service's version when disconnected—not just the app's bundled
version. An older Gateway exposes **Update Gateway…**; unfinished preparation or
recovery exposes **Repair Gateway…**, including when the Gateway is newer than
the app. A healthy compatible newer Gateway does not offer a downgrade.

## <a id="state-directory-on-macos"></a> macOS 上的状态目录

将 OpenClaw 状态保存在本地、不同步的磁盘上。避免使用 iCloud Drive 和其他云同步文件夹；同步延迟和文件锁可能会影响会话、凭据和 Gateway 状态。

仅在需要覆盖默认设置时，才将 `OPENCLAW_STATE_DIR` 设置为本地路径。 `openclaw doctor` 会警告常见的云同步状态路径，并建议迁回本地存储。请参阅 [环境变量](/help/environment#path-related-env-vars) 和 [Doctor](/gateway/doctor)。

## <a id="debug-app-connectivity"></a> 调试应用连接性

使用捆绑的 macOS CLI 检查正在运行的应用程序：

```bash
openclaw-mac status --json
openclaw-mac primary show --json
openclaw-mac gateway list --json
```

应用程序的 CLI 安装程序在其配置文件管理的 `openclaw` 命令旁边链接 `openclaw-mac`。 You can also run `/Applications/OpenClaw.app/Contents/MacOS/openclaw-mac` directly.有关 `primary set`、保存的网关命令、配置文件和凭证输入，请参阅 [ 远程控制 ](/platforms/mac/remote#macos-app-setup)。

对于独立网关 WebSocket 握手和来自源签出的发现检查，现有的调试命令仍然可用：

```bash
cd apps/macos
swift run openclaw-mac connect --json
swift run openclaw-mac discover --timeout 3000 --json
```

`connect` 接受 `--url`、`--token`、`--timeout`、`--probe` 和 `--json` （以及客户端标识覆盖；运行 `--help` 查看完整列表）。 `discover` 接受 `--timeout`、`--json` 和 `--include-local`。需要将发现输出与 `openclaw gateway discover --json` 进行比较时，可借此区分 CLI 发现问题和应用端连接问题。

## <a id="smoke-check"></a> 冒烟检查

```bash
openclaw --version

OPENCLAW_SKIP_CHANNELS=1 \
OPENCLAW_SKIP_CANVAS_HOST=1 \
openclaw gateway --port 18999 --bind loopback
```

然后：

```bash
openclaw gateway call health --port 18999 --timeout 3000
```

## Runtime and credential details

The app includes matching Bun, SQLite, CLI, Gateway, and Control UI components.
Its private worker uses that runtime too. Update the app to replace these
components; changing a global CLI does not update them.

For troubleshooting, runtime builds live under
`<state>/runtime/<runtimeBuildId>/`; `runtime/current` selects the terminal CLI.
The app retains the current and previous builds for recovery and removes older
unused builds only after a successful health check.

### Service permissions after an update

App-managed Bun services use a stable executable path,
`<state>/runtime/service/bun`, to preserve Messages Automation permission across
updates. The first move to this path, including migration from Node, requires
Automation approval once.

Replacing an ad-hoc or source-built Bun can also reset Full Disk Access, even
if System Settings still shows it enabled. Grant access again for
`<state>/runtime/service/bun`.

### Local authentication

Local connections prefer configured `gateway.auth.token` or
`gateway.auth.password` credentials over the app's environment variables,
matching Gateway startup. Environment credentials are fallbacks when no
configured credential resolves. Remote connections keep environment overrides.

If token authentication is selected or implicit and no credentials exist in
config or the child environment, the app saves a token before starting its
Gateway. Failure to save stops setup with a retryable error. Existing credentials,
SecretRefs, and other auth modes stay unchanged; unreadable credential sources
are not overwritten. This also applies to a local Gateway alongside a remote
primary. See [Gateway configuration](/gateway/config-gateway).

### Credential recovery

Credential and local runtime-pin migrations run before the app selects its
Gateway runtime. Existing private keys and explicit pins are preserved;
a migration conflict stops startup and shows recovery guidance.

After an in-place app update, the app stops a previous build's app-managed
Gateway before preparing credentials and installing the updated service.
If the app’s separate identity directory contains an older OpenClaw shared SQLite
database, the bundled Doctor verifies and migrates that database before the app
opens its control socket. Native credential-only databases keep their read-only
import path. Unsupported or inconsistent state still requires recovery.

For storage, migration, and rollback details, see
[local client credentials](/reference/database-schemas/versioning#local-client-credentials).

## <a id="related"></a> 相关内容

- [macOS 应用](/platforms/macos)
- [Gateway 运行手册](/gateway)
