---
summary: "`plugins uninstall` 删除了什么，`plugins update` 如何解决源、通道、引脚和完整性漂移，以及重新加载已编辑的插件"
title: "卸载和更新插件"
read_when:
  - "您想要删除插件并确切地知道卸载会涉及什么"
  - "您想要更新插件并了解引脚、通道和完整性规则"
  - "您想要重新加载已编辑的插件而不重新启动网关"
---

本页面涵盖删除和更新已安装的插件，以及在不重新启动网关的情况下重新加载已编辑的插件代码。

对于正在运行的网关，普通卸载会等待程序包运行时所有者停止，然后再删除文件。插件更新需要停止网关；他们不会与跑步的老板一起写作。如果没有正在运行的网关，这些命令将保存更改以供下次启动使用。有关安装源和网关主机路径要求，请参阅 [Install plugins](/cli/plugins/install#install)。

如果网关因另一个操作仍在运行而拒绝生命周期请求，则 CLI 在现有请求超时内尊重其重试延迟。连接失败和突变启动后的失败仍然会停止该命令。

## <a id="uninstall"></a> 卸载

```bash
openclaw plugins uninstall <ids...>
openclaw plugins uninstall <ids...> --dry-run
openclaw plugins uninstall <ids...> --keep-files
openclaw plugins uninstall <ids...> --force
```

`uninstall` removes plugin settings from `plugins.entries`, the persisted plugin index, plugin allow/deny list entries, and any `plugins.load.paths` entry that exactly resolves to the recorded install path. It leaves only an exact `enabled: false` entry for each removed plugin id. This marker records the explicit uninstall choice so remaining model, provider, or channel selections do not automatically reinstall the package during startup repair. Reinstalling does not silently re-enable it; enabling the plugin again replaces the marker. For a package with multiple child entries, any child id resolves to the package owner; uninstall removes every sibling's policy and slot/channel references, the one package install record, and the managed directory once. Linked path installs also remove an exact entry for their recorded source path. Parent directories, child paths, prefix matches, and unrelated load paths are preserved. Unless `--keep-files` is set, uninstall also removes the tracked managed install directory, but only when it resolves inside OpenClaw's plugin extensions root. If the plugin currently owns the `memory` or `contextEngine` slot, that slot resets to its default (`memory-core` for memory, `legacy` for context engine). Saved OAuth sign-ins for the plugin's HTTP MCP servers are removed too, so reinstalling the plugin starts signed out; a server under `mcp.servers` with the same name and URL keeps its credentials. If a sign-in cannot be removed, uninstall still completes and prints a warning.

插件条目和 allow/deny 清理使用不区分大小写的策略 ID。混合大小写的清单 ID 会留下一个小写禁用标记，不会与具有不同拼写的条目发生冲突。软件包安装记录保留其确切所有者 ID。

匹配的加载路径引用在包文件之前被删除，因此符号链接别名不能留下无效的配置。对于正在运行的网关，运行时耗尽也会先于删除安装记录，包括 `--keep-files` 或链接安装。如果运行时耗尽或文件删除失败，插件将保持禁用状态并被跟踪，以便您可以重试卸载。

如果在运行时耗尽时再次添加匹配的加载路径引用，则卸载会保留文件并要求您在重试之前删除该引用。配置写入通过 OpenClaw 等待文件清理完成，包括写入共享配置包含。 Cleanup 在每次删除之前都会重新检查其权限，如果操作被撤销，则 Cleanup 会停止。

`uninstall` 会打印将要移除内容的预览。多条目包会在提示前列出包所有者和所有受影响的子条目。传入 `--force` 可跳过确认提示（适用于脚本和非交互式运行）；不传入时，卸载要求交互式 TTY。`--dry-run` 会打印相同的预览，并在不提示或更改任何内容的情况下退出。

Manifest display names and plugin ids in the preview escape line breaks and
strip terminal control sequences. The stored manifest and plugin selection keep
their original values.

当提供多个 ID 时，卸载会在删除任何内容之前解析整个选择。同一包的重复 ID 和子项选择该包一次。包按照首先请求的顺序进行处理，每个包都有单独的预览和确认。取消或失败会导致剩余的移除停止；早期成功的删除仍将继续。在删除任何包之前，无效目标会拒绝选择。

如果跟踪的软件包没有发现的插件条目，则卸载可以删除其确切的安装记录和同一所有者策略，包括没有其他发现的插件声明的所有者密钥通道配置。仅当没有其他安装记录共享其包路径并且没有发现的插件与其 ID 或记录的路径匹配时，才允许进行此恢复。无关政策保持不变。注册表刷新重建发现元数据；它不会删除这些孤立的安装记录。

在不更改包文件、配置或已安装索引的情况下，发现的所有权缺失、不明确或冲突的包仍会被拒绝。运行 `openclaw plugins registry --refresh`，检查 `openclaw plugins doctor`，并使用 `openclaw doctor --fix` 来修复可修复的旧索引状态。如果所有权仍然不明确，请在重试更新或卸载之前重新安装该软件包。

<Note>
`--keep-config` 作为已弃用的 `--keep-files` 别名仍受支持。
</Note>

## <a id="update"></a> 更新

```bash
openclaw plugins update <ids-or-npm-specs...>
openclaw plugins update --all
openclaw plugins update <ids-or-npm-specs...> --dry-run
openclaw plugins update @openclaw/voice-call
openclaw plugins update @acme/demo
openclaw plugins update openclaw-codex-app-server --acknowledge-install-policy-warning
```

更新会应用于托管插件索引中已跟踪的插件安装，以及共享 SQLite 状态中已跟踪的 hook-pack 安装。它们会复用用户在安装插件时已经选择的源，因此不需要第二次来源确认。

当记录的选择器是裸露的、`latest` 或较旧的 OpenClaw 版本时，合格的官方 OpenClaw npm 插件会遵循正在运行的主机的版本队列。这适用于命名更新和 `--all`，因此恢复过时的插件使用与 `openclaw update` 和 `openclaw update repair` 相同的目标。当前命令中提供的显式版本或标签仍然优先。

提供多个 ID 或 npm 规格来更新选择，或使用不带 ID 的 `--all`。重复的目标和同级插件 ID 更新其包一次。显式的 npm 规范会覆盖同一包的 ID-only 选择；一个包的两个不同的显式规格将被拒绝。未知目标和冲突选择在更新开始之前失败，包括 `--dry-run`。现有的批量更新程序处理插件包，然后挂钩包，在另一个包失败时保留成功的更新，并保存更改以供下一次网关启动。更新之前通过其服务所有者停止网关。

Before activating a replacement, plugin updates apply its Doctor config repairs
through the normal backed-up config writer. This preserves settings such as a
previously configured webhook endpoint. Retrying an already-current package also
finishes pending config-only repairs. Replacement installs (`plugins install
--force`) use the same repair owner. If a required Doctor artifact cannot load or
a recorded data migration still needs maintenance, the command fails before
activation and names the repair to complete. Follow the reported repair guidance
before retrying; data migrations require `openclaw doctor --fix`. Disabled plugins
keep their pending inputs without running state migrations; unrelated pending
migrations remain preserved.

When a repair moves a setting, updates retain authored environment references
such as `${LISTENER_HOST}`, including settings in a single owned `$include` file.
The replacement plugin's Doctor contract handles both the resolved value and the
authored reference before the config is saved. Values already saved as literals
stay literals; the updater cannot recover a reference that an earlier update lost.

当配置回滚未确认时，恢复会保留已发布的包生成。该命令报告失败，但不声明运行时激活。

如果更新完成失败，错误会首先报告原始原因，并保留任何回滚失败作为附加诊断上下文。失败的回滚仍然可以重试；清理期间不会再次应用成功提交或回滚的安装。

If another process holds plugin files during replacement, the updater restores
any removed files from its backup without overwriting the held files. Stop the
Gateway and any other process holding those files, then retry. If restoration
cannot finish, the error names the retained backup recovery path; keep that
backup until recovery is complete. Uninstalling the plugin is not required.

在源安装中，使用主机构建的选定插件将保持使用状态。命名更新、`--all` 和 stable/beta 核心更新报告注册表副本未被接纳的原因并保持其休眠安装记录不变。包所有权检查仍然适用于正在更新的插件；显式插件路径保留其选择优先级。

在 `openclaw update` 期间，即使 OpenClaw 捆绑相同的插件 ID，具有显式加载路径的本地链接插件也会保持其选择。更新将保留的插件和路径报告为警告；从源头更新该插件。链接路径记录被排除在包更新所有权协调之外，因此过时的包元数据不会将链接保留变成更新失败。

`update --all` 报告并跳过孤立的路径源安装记录，以便剩余的插件可以更新。当不再需要文件时，使用 `openclaw plugins uninstall <id>` 删除孤立记录。

通过 `plugins.load.paths` 选择的插件由操作员管理。命名更新和 `update --all` 报告 `plugin-operator-managed` 警告并跳过它，以便其余插件可以更新；所选副本及其影子的任何安装记录保持不变。在源处更新该副本，或从 `plugins.load.paths` 中删除其路径以再次使用托管安装。

<AccordionGroup>
  <Accordion id="resolving-plugin-id-vs-npm-spec" title="解析插件 ID 与 npm 规范">
    When you pass a plugin id, OpenClaw starts from its recorded install source. For a multi-entry package, a child id resolves to its package owner and updates every sibling together. If the new package version removes or renames children, OpenClaw removes the retired children's entries, allow/deny policy, exact child load paths, channel config, and memory/context slot selections while preserving retained/new children and unrelated plugins.

    On the stable update channel, trusted official plugins with saved prerelease channel tags (`@alpha`, `@beta`, `@next`, `@rc`, `@canary`, `@nightly`, or `@dev`) follow core's stable release. Updates prefer the version matching core, or `latest` when that version is unavailable, and warn before saving `latest` after success. The saved `@latest` selector keeps this core preference and version floor on every subsequent stable update. A compatible replacement must be stable and at least core's release cohort; otherwise the installed plugin and selector stay in place with a warning. This applies to named updates, `--all`, and managed core-update convergence. Older records do not distinguish automatically saved channel tags from user-selected tags, so both follow this policy. Use an exact version or an explicit selector in the current command to retain a deliberate selection.

    Third-party plugins, custom dist-tags, and an explicit beta update channel keep their selected release line. This channel-tag recovery does not change exact-version or range selectors; the separate managed release-pin recovery below still applies.

    唯一的狭义例外是：受信任的官方包正在完成目录声明的插件 id 替换。此更新会从目录中的包选择器开始，因此重命名后的清单可以替换旧版 id。

    已验证的 OpenClaw- 拥有的 npm 和官方 ClawHub 插件在其记录的确切 OpenClaw 版本不更新于核心并且其目录源遵循默认版本行时恢复自动更新。该更新使用现有的通道和兼容性规则，保留记录的注册表，并仅在成功安装或未更改的工件验证后才保存默认选择器。对于 npm 安装，当现有版本和记录的工件标识已与目标匹配时，恢复可以保存默认选择器，而无需下载或重新安装。

    当前命令中提供的显式 npm 版本或标签仍然具有权威性。较新的发布引脚、独立版本控制包、第三方包、本地、Git、市场和自定义 ClawHub 源保留其现有选择器。当符合资格的官方 npm 软件包接收恢复时，npm 注册表镜像将保持使用状态。如果保留的引脚有更新的可用版本，OpenClaw 将打印显式替换命令。 ClawHub 选择器替换使用 `plugins install clawhub:<package> --force`，因为 `plugins update` 仅接受 npm 记录的显式选择器覆盖。

    较旧的官方插件同步可以在无需用户请求的情况下保存确切的版本。这些记录不区分自动引脚和手动引脚，因此合格的较旧 OpenClaw 发布引脚在这两种情况下都会恢复自动更新。相同的恢复适用于目标更新 `--all`、`openclaw update` 和 `openclaw update repair`。失败的替换会保留以前的安装记录以供重试。

    对于 npm 安装，你也可以传入带 dist-tag 或精确版本的显式 npm 包 spec。OpenClaw 会将该包名解析回已跟踪的插件记录，更新该已安装插件，并记录新的 npm spec，以便将来基于 id 的更新使用。

    只传入不带版本或标签的 npm 包名也会解析回已跟踪的插件记录。当某个插件曾被锁定到精确版本，而你想把它切回 registry 的默认发布线时，可以使用这种方式。

  </Accordion>
  <Accordion id="beta-channel-updates" title="Beta 频道更新">
    目标 `openclaw plugins update <id-or-npm-spec>` 使用配置的更新通道（如果存在）。否则，公认的官方插件继承OpenClaw的注册表通道。 Bulk `openclaw plugins update --all` 对官方插件使用相同的注册表通道解析器。即使下载的工件具有精确的版本，移动选择器也会保持移动；恢复的 OpenClaw 释放销遵循相同的政策。

    `openclaw update` 从新安装的核心解析插件目标。 Beta 通道上的 npm 更新选择软件包的 `beta` 和 `latest` 版本中较新的版本； ClawHub 默认行更新尝试 `@beta`，并且当该版本不可用时可以回退到记录的 default/latest 选择器。完整性、兼容性、信任、安装策略和功能同意失败不会触发源回退。不可用的插件更新会留下通知，而不会导致其他成功的核心更新失败。通过上述托管 OpenClaw 释放销恢复，显式选择器保留其含义。

  </Accordion>
  <Accordion id="existing-plugin-source-choices" title="现有插件源选择">
    更新保留记录的 npm 或 ClawHub 源。较旧的安装记录无法区分自动 ClawHub 选择和显式 `clawhub:` 请求，因此 OpenClaw 不会默默地将这些记录切换到 npm。要有意更改现有插件，请查看并运行 `openclaw plugins install npm:<package> --force`。图像拥有的捆绑插件的自动外部化首先使用 npm，然后使用其声明的 ClawHub 源。

    版本检查报告来自该记录源的可用兼容更新。 ClawHub 和 npm 可以在不同时间发布，因此报告的目标可能早于核心或最新的 npm 包。更新核心不需要切换注册表。

  </Accordion>
  <Accordion id="version-checks-and-integrity-drift" title="版本检查和完整性漂移">
    在进行实时 npm 更新之前，OpenClaw 会根据 npm 注册表元数据检查已安装的软件包版本。如果安装的版本和记录的工件标识已经与解析的目标匹配，则可以避免下载或重新安装。请求的选择器更改或托管释放销恢复仍然可以更新插件索引，而无需重写 `openclaw.json`。

    ClawHub updates also retain an unchanged installation when the verified artifact digest, package, version, and archive kind match the install record. ClawHub compatibility and release-trust checks still run, and the installed package must pass the normal package validation and host-link audit. The archive is still downloaded and verified; damaged installs or changed artifacts use the normal replacement path. File-list-only releases without an attested archive digest are reinstalled.

    当存储的完整性哈希存在并且获取的工件哈希发生更改时，OpenClaw 会将其视为 npm 工件漂移。交互式 `openclaw plugins update` 命令打印预期的和实际的哈希值，并在继续之前要求确认。非交互式更新助手拒绝更新，除非调用者提供明确的继续策略。

  </Accordion>
  <Accordion id="acknowledge-install-policy-warning-on-update" title="--acknowledge-install-policy-warning 更新">
    `plugins update` 使用与安装相同的警告确认，在交互式终端中使用 `type: '<plugin>' to update anyway`。重新评估策略，`block` 或策略失败仍然是最终状态。
  </Accordion>
  <Accordion id="clawhub-security-audit-on-update" title="ClawHub 更新安全审核">
    社区 ClawHub- 支持的插件更新在下载替换包之前运行与安装相同的确切版本信任检查。审核结果以信息形式打印并继续；被阻止的版本仍然不可安装。官方 ClawHub 软件包和捆绑的 OpenClaw 插件源绕过此发布信任检查。
  </Accordion>
</AccordionGroup>

## <a id="reload"></a> 重新加载

```bash
openclaw plugins reload <ids...>
openclaw plugins reload <ids...> --json
openclaw plugins reload <ids...> --wait
```

编辑 TypeScript 源、导入的帮助程序或清单后重新加载发现的插件，包括通过 `plugins.load.paths` 选择的插件。该命令需要一个正在运行的网关，并等待替换完成而不重新启动它。配置的启用将被保留，未更改的插件将保留其运行时实例。 JSON 输出包括 `pluginIds`、`restartRequired` 以及应用的运行时收据及其生成和源摘要（如果可用）。收据的 `selectedEntries` 命名加载程序选择的文件。 CLI 和工具输出提醒您在编辑其源代码后重建编译输出；重新加载不会运行构建。多个 ID 使用一个网关重新加载请求和一个应用的运行时生成。重复的 ID 会被折叠，网关会一起解析同级包。该请求最多支持 64 个不同的 ID。

If the Gateway is offline, the command reports that it must be started before
reloading a plugin and exits with code 1 without changing configuration.

If startup quarantined an installed plugin, repair its files first, then reload
it. Reload checks the repaired installation even when its path hasn't changed.
A plugin that still fails verification stays unloaded.

Bundled plugins share the running Gateway's code. Reload refreshes their
registrations and returns `restartRequired: true`, even if their files have not
changed. Restart the Gateway to load updated bundled code; rebuild first for
compiled installations. Updating code embedded in an executable requires a new
executable. External plugins loaded from disk pick up their captured source changes
without restarting the Gateway.

AOT hosts admit embedded plugins only. See
[Runtime execution profiles](/concepts/runtime-profiles#plugins-fetched-after-the-build).

Busy plugins admit replacement and fence new retained work on the old instance.
Existing agent runs keep their original callbacks while new runs wait for the
replacement. Before stopping services or channels, replacement waits up to
60 seconds for retained work and in-flight calls to finish. The previous generation
keeps serving during this drain, so a pending reload does not make `/readyz` fail.
Gateway status and logs show the queued work count and deadline; the command waits
for the final applied receipt. Successful publication emits `plugins.changed` and
logs the applied replacement. If work exceeds the budget, the reload fails once
and the previous generation resumes serving; unfinished runs are not forcibly
disposed. Retry `openclaw plugins reload <id>` after that work finishes, or use
`openclaw plugins reload <id> --wait` for a longer, ten-minute drain budget.
New agent runs across the Gateway wait behind either reload until it finishes
or rolls back; with `--wait`, admitted-work draining alone can delay scheduled
work for ten minutes. Later cleanup and recovery have their own deadlines.

Plugins that declare `reload.turnHandover` in their manifest don't hold the
reload for whole turns: running turns stop at their next model step and continue
on the new version, so the reload finishes in seconds. Reload status says which
plugins' turns hand over and which plugins keep turns waiting. See
[Reload-safe plugins](/plugins/sdk-runtime#reload-safe-plugins).

`--wait` keeps new runs behind the same replacement gate. Press Ctrl+C to cancel
the wait; disconnecting its Gateway request also cancels it. Before publication,
cancellation restores the previous generation when recovery succeeds, without
cancelling admitted runs. Once publication commits, cancellation does not undo it.
Service shutdown, resource cleanup, and recovery keep their existing deadlines.
`openclaw status` and `status --json` (`pluginReload`) expose the pending reload,
its drain deadline, and why new runs are waiting.
The ten-minute budget is shared across drain stages. On expiry, the reload fails
and restores the previous generation without cancelling its admitted work.
Incoming messages retain their channel's existing queue and replay
contract; this option does not add durable ingress to channels that lack it.
Run this maintenance command outside a turn that itself holds the target plugin:
waiting for that turn while it waits for reload cannot make progress. Agents can
use the `plugins` tool with `action: "reloadAndResume"` and `pluginId` instead.
This explicit handoff ends the active turn (not the conversation), lets normal
cleanup release its plugin leases, then runs the ordinary authorized reload and
wakes the same session with the result, including failures and cleanup warnings.
It requires a Gateway-hosted conversation with turn-yield support. Stop cancels
a pending handoff; it never force-releases leases or rolls back a committed reload.
The handoff is process-local: if the Gateway exits before delivery, inspect the
plugin state before retrying. Plain CLI reloads are not intercepted or deferred.

### Development: reload edited bundled code

When you work on bundled plugin code in a source checkout or a Node/Bun install,
start the Gateway with `OPENCLAW_DEV_RELOAD_BUNDLED_PLUGINS=1`. Then
`openclaw plugins reload <id>` loads the plugin's edited code from disk and returns
`restartRequired: false` with a warning. The plugin's code includes its package
directory and the compiled chunks used only by plugins, including chunks it shares
with other plugins. Chunks that core or the SDK also use keep their loaded code.
Rebuild first when
the installation loads compiled output; reload doesn't run the build.

This mode is for development only:

- It applies only to plugins named in an explicit reload. Startup, config-driven
  reloads, and setup keep using the Gateway's code. A later config-driven reload
  of the same plugin returns it to the code the Gateway started with.
- Host, SDK, and build chunks shared with core keep their loaded code. Changes to
  them still require a restart.
- JavaScript modules can't be unloaded, so each reload keeps the previous code in
  memory until the Gateway restarts.
- Standalone executables ignore the variable, and reload reports the usual
  `restartRequired: true` with a warning.

Set the variable before the Gateway starts. Without it, bundled reload behaves as
described above.

### Inspect retained references

To inspect live holders without requesting a reload, use an administrator Gateway
connection:

```bash
openclaw gateway call plugins.inspect --params '{"pluginId":"example-plugin"}' --json
```

The `runtimeRetention` field describes the selected live instance (or is `null`
when none is loaded). It includes an opaque instance ID, its current published
registry generation when available, and up to 64 live reference records. Each
record has an ID, kind, acquisition reason and time, age, cleanup state, and
host-attributed agent/session/run/service fields when available. Missing attribution
is explicitly `unknown`. Derived consumers can name their parent reference.
Gateway turn preparation attributes its leases to the run ID and the
`gateway-agent-turn` service, including before embedded execution starts.
Model catalog work (provider and native catalog lookups, catalog auth refreshes,
and native login checks) holds a plugin only while a call into it is running, and
attributes those calls to the agent ID and the `model-catalog-discovery` service,
even when an agent run started it.
The `omitted` count reports truncation. These are acquisition facts, not proof
that a holder is currently executing or exclusively owns shared resources.

Explicit work and executable consumers block the retained-work drain; idle
`custody` does not. Ordinary calls and cleanup are reported separately.
`pending` means host cleanup has started; `failed` on retained work means
physical cleanup failed without releasing the hold. Released references disappear;
this is not a history or payload capture. Read-only operators do not receive the
cross-session diagnostic field. Queued-drain and timeout logs include bounded
reference summaries without owner identifiers; correlate their instance/reference
IDs with administrator inspection. A count alone never identifies a blocking turn
or proves a plugin leak. Run reload outside a turn whose own references it must
wait for, including when using `--wait`.

替换需要在其后继者获取这些资源之前完成先前注册的资源清理。失败的清理可以阻止替换和自动恢复；在重试之前检查报告的失败。收据还可以包含清理警告。模块和本机库在其注册被删除后可能仍会保持加载状态。

Bundled plugins can reload while preserving their enabled or disabled policy.
Reload follows the selected bundled copy even when a dormant registry install
record remains after a source update; that record stays unchanged.
Unselected plugins keep their registrations. Changes to host or SDK code also
require a Gateway restart.
Reloading a discovered source does not create an
install record or grant permission to install, replace, or remove its files.

Reload 还适用于外部管理的配置 （`OPENCLAW_CONFIG_READONLY=1`） 和 Nix 模式 （`OPENCLAW_NIX_MODE=1`），包括由 `$include` 组成的配置。它保留配置和安装状态。如果更改的功能需要新的同意，请在重新加载之前通过部署所有者记录该接受情况。

更改的声明功能可能需要再次审查。交互式文本输出提示同意； `--json` 从不提示。仅在检查更改后才使用 `--accept-capabilities`，包括与 `--json` 组合时。如果准备失败，错误会报告是否已发布替换内容。发布后的失败可以让新一代保持活跃；在重试之前检查报告的状态。
