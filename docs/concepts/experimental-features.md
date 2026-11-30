---
summary: "OpenClaw 中实验性标志的含义，以及当前已文档化的标志"
title: "实验性功能"
doc-schema-version: 1
read_when:
  - "你看到一个 `.experimental` 配置键，并想知道它是否稳定"
  - "你想尝试预览版运行时功能，而不把它们与普通默认值混淆"
  - "你想在一个地方找到当前已文档化的实验性标志"
---

实验功能是由配置标志控制的预览表面。在他们的形状和行为成为长期合同之前，他们需要更多的现实世界里程。

- 默认情况下为 Off，除非功能文档另有说明。
- 其形态和行为可能比稳定配置变化得更快。
- 如果已经存在稳定路径，优先使用稳定路径。
- 仅在先于较小环境中测试之后，再广泛推广。

All [plugin APIs](/plugins/sdk-overview#api-stability) are also experimental.
That stability label does not require a Labs switch. Native plugin UI is
available by default for enabled plugins; the existing config-only
[advanced opt-out](/plugins/feature-plugins#enable-custom-plugin-ui) remains
available for user-installed browser code.

## <a id="currently-documented-flags"></a> 当前已文档化的标志

| 表面          | 键                                                                     | 适用场景                                                                                                                       | 更多                                                                                   |
| ----------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Codexharness    | `plugins.entries.codex.config.appServer.experimental.sandboxExecServer` | 希望原生 Codex app-server 0.143.0 或更高版本将目标设为由 OpenClaw 沙箱支持的 exec-server，而不是禁用 Code Mode | [Codex harness 参考](/plugins/codex-harness-reference#sandboxed-native-execution) |
| Cloud workers           | `cloudWorkers.desktop`                                                  | You want to watch or control desktop-capable cloud worker environments from the Control UI                                        | [Cloud device desktop](/gateway/cloud-workers#desktop-interactive)                     |
| This computer’s desktop | `desktop.host.enabled`                                                  | You want to watch or control the Gateway host through its VNC or Screen Sharing server                                            | [Desktop](/gateway/configuration-reference#desktop)                                    |
| OpenClaw ID             | `gateway.openclawId.enabled`                                            | You want to open this claw from your other devices through OpenClaw ID, without opening a port                                    | [OpenClaw ID remote access](#openclaw-id-remote-access)                                |
| 语音气泡   | `gateway.controlUi.experimental.chatBubbles`                            | 你想尝试对话气泡和紧凑的活动；实验室启用时，主页默认打开                              | [聊天](/web/control-ui/chat)                                                           |
| Usage-ranked tool index | `agents.defaults.experimental.usageRankedToolIndex`                     | You want frequently and recently used tools to take priority in bounded prompt indexes                                            | [Usage-ranked tool index](#usage-ranked-tool-index)                                    |

## <a id="control-ui-labs"></a> Control UI 实验室

打开 **Settings → Labs** 以管理具有 Control UI 开关的实验。启用或禁用实验室会立即修补保存的网关配置，而无需重新启动网关。

Labs includes Speech bubbles, Decision assistance, Composer predictions,
Usage-ranked tool index,
This computer’s desktop, OpenClaw ID remote access, and Cloud device desktop. Under the default reload mode,
desktop availability updates in connected Control UI pages. The Cloud device desktop lab
controls access to existing desktop-capable workers; changing a profile’s
`settings.desktop` affects only newly provisioned workers.

<a id="advisor" />Advisor has graduated from Labs. It stays off by default;
turn it on in **Settings → Plugins → Advisor**. See
[Advisor](/plugins/reference/advisor).

Custom plugin UI has graduated from Labs. Enabled plugins can load native UI
by default, while an existing explicit
`gateway.controlUi.experimental.customPlugins: false` stays off. The historical
config path remains an advanced opt-out, not a Labs requirement. It does not
disable bundled views or backend operations.

<a id="templates" />Templates has graduated from Labs and is available by
default at **Customize → Templates**, with no replacement settings switch. The
historical `gateway.controlUi.experimental.templates` key remains an advanced
opt-out: existing explicit `false` stays off, while unset or `true` enables
discovery and Add. Existing agents are unaffected. Installation still requires
its normal authority, review, and consent. See [Templates](/cli/templates).

<a id="code-mode" />Code Mode has graduated from Labs. Its default is unchanged:
an absent `tools.codeMode` uses `"auto"` for catalog-preferred models only.
Manage it in **Settings → Agents → Agent defaults → Tools**; the switch selects
Auto or Off without forcing unsupported models on. Existing explicit settings,
including option-bearing objects without `enabled`, and agent/model overrides
keep their behavior. See [Code Mode](/tools/code-mode).

<a id="tool-search" />Tool Search has graduated from Labs and remains enabled
by default when `tools.toolSearch` is unset. Manage the global default in
**Settings → Agents → Agent defaults → Tools**. Existing explicit off/on, modes,
limits, and model-specific behavior are preserved. See [Tool Search](/tools/tool-search).

## Usage-ranked tool index

This opt-in prefers frequently and recently used tools when a bounded prompt
index cannot show every tool. Enable **Settings → Labs → Usage-ranked tool
index**, or set the Boolean in config:

```json5
{
  agents: {
    defaults: {
      experimental: { usageRankedToolIndex: true },
    },
  },
}
```

The default is **off**; only explicit `true` enables it. The embedded OpenClaw
runtime ranks the [Code Mode index](/tools/code-mode), the
[Tool Search deferred tool directory](/tools/tool-search), and the
[MCP tool directory](/tools/tool-search#mcp-tool-directory), including MCP
servers installed as plugins. Codex-native surfaces
are not ranked, and Claude CLI runs keep Claude's native `ToolSearch`. The lab
does not enable Code Mode or Tool Search, authorize any tool, or change search
results. Core coding tools retain their pinned places. Each surface reserves part
of its existing budget for new tools, and selected entries render in canonical
order. A tool counts as new for 14 days after the agent first offers it in a
ranked prompt; tools already available when the agent first ranks are not new.
Space new tools do not use goes to ranked tools.

Successful calls contribute to a score with a 14-day half-life. Failed,
cancelled, pending, client-delegated, and incognito calls do not count. Nested
calls count the target tool rather than the Tool Search or Code Mode wrapper.
MCP calls, including Code Mode `MCP` namespace calls, count under their exact
catalog ID, such as `mcp:granola:granola__list_meetings`, never under a
same-named OpenClaw or client tool. Scores follow that ID, so renaming an MCP
server produces new IDs that start without history; the old IDs expire with
normal retention.
Subagents inherit the parent's frozen preference, filtered to their own
available catalog; calls contribute to the agent that executes them.

Rankings stay frozen during a prompt series. Calls update stored scores without
rewriting the prompt prefix. A new session or reset, committed compaction, model
or route change, or harness/surface switch can refresh the snapshot. Config and
catalog refreshes still enforce current tool policy without re-ranking surviving
tools. Toggling the lab affects ranking at the next such boundary. Turning it
off does not erase saved scores; use reset below to clear them.

### Inspect, import, or reset

These commands require a running Gateway and `operator.admin` access. The agent
defaults to `main`; use `--agent <id>` for another configured agent. Import and
inspection are available even while the lab is off, so you can preview past
usage before opting in.

```bash
openclaw tools usage status --agent main
openclaw tools usage import --agent main --since 90 --dry-run --json
openclaw tools usage import --agent main --since 90
openclaw tools usage status --agent main --session agent:main:example --limit 20 --json
openclaw tools usage reset --agent main
```

- `status` reports the row count, current decayed top scores, retention, and last
  import time. `--limit` accepts 1–100 (default 20). `--session` additionally
  reports that session's frozen snapshot, which can differ from current scores.
- `import` scans retained transcripts from the last `--since` days (1–90,
  default 90), resolves names against the current authorized agent catalog, and
  imports only history not already covered by live recording or an earlier
  import. MCP calls are counted when history names their exact catalog ID, or
  when their recorded result identifies the MCP server that owns the name.
  Calls whose name also belongs to an OpenClaw tool, or to a server whose safe
  name needed a collision suffix, are reported as unknown tools. Repeating the same import does not count the same history twice.
  The report includes scanned and counted calls, exclusions, errors,
  cancellations, pending calls, wrappers, and top scores. Missing or archived
  history that cannot be scanned is reported rather than inferred. Nested results
  omitted by transcript size limits are reported as unknown outcomes, not guessed
  to be successful. `--dry-run` previews the import without writing scores or import metadata.
- `reset` clears learned scores and invalidates pending counts. It does not
  rewrite active frozen prompts, delete transcripts, or turn off the lab. New
  successful calls can start learning again while the lab remains enabled.
- `--json` returns the complete report. Standard Gateway connection flags such
  as `--url`, `--token`, and `--timeout` are available on every subcommand.

The corresponding admin-only Gateway methods are `toolUsage.status`
(`agentId?`, `limit?`, `sessionKey?`), `toolUsage.import` (`agentId?`,
`sinceDays?`, `dryRun?`), and `toolUsage.reset` (`agentId?`). There is no
model-facing management tool.

### Storage and privacy

Usage rows contain only tool IDs, decayed scores, and timestamps. They contain
no arguments, results, session IDs, or per-call history. Import bookkeeping
stores import coverage boundaries and a 90-day participation receipt for each
live-recorded run, using the run ID already stamped on transcript messages.
Receipts contain no calls or payloads. Imports fill gaps while recording was disabled
without adding live-recorded runs again. Unstamped results after live recording began
are reported as unknown provenance rather than guessed.
Rows expire 90 days after their last counted successful call, and agent removal
removes that agent's usage. Expired rows never affect ranking or status; physical
pruning happens on usage writes and the Gateway’s hourly maintenance sweep, even
while the lab is disabled. Calls accumulate in a run-local map; existing transcript
commits persist batches without a separate writer request. A custom/shared
transcript store cannot write another database's counters, so those runs and late
completions use the existing run-settlement writer. Orderly shutdown waits for it.
Selecting a new ranking snapshot still reads stored scores at the prompt-series
boundary. A crash or failed commit may lose unflushed counts. Imports exclude
active runs and committed live-run receipts; a foreign-store run that crashes
before its receipt commits can remain eligible for historical import.
Import reads existing transcripts from the configured session store, including
custom/shared stores, while counting only the selected agent’s sessions. It does
not retain another copy of their content.

This is **operator-owned storage**, not a promise of device-local storage: the
agent database may use operator-managed PostgreSQL. No usage data is sent to
Foundation telemetry or added to OpenTelemetry attributes. Selected tool names
still reach the model provider as part of the prompt.

## <a id="decision-assistance"></a> 决策辅助

此选择启用内置 OpenClaw 运行时中的实验性对话工具过滤。在符合条件的用户轮流之前，配置的决策提供程序会判断该请求是否需要工具。对话结果可以省略该回合的可选工具。其他harness保留其正常工具并且不执行自动预过滤器推理。交换机不会选择提供商、提供凭证、下载模型或启用不相关的消费者模式。

交换机和手动编写的配置使用相同的全局布尔值：

```json5
{
  agents: {
    defaults: {
      experimental: { decisionAssistance: true },
    },
  },
}
```

默认为 **off**。仅明确 `true` 选择加入；遗漏、`false` 或不相关的实验选项不会。 `decisionAssistance: { enabled: true }` 等对象无效。关闭实验室开关会删除其覆盖并恢复关闭，保留模型选择和同级设置。没有浏览器本地首选项。

保存的选择加入不属于每个代理的资格。自动消费者还需要一个有效的[决策模型](/concepts/decision-models)作为他们自己的代理。未设置的代理模型继承`agents.defaults.decisionModel`；显式空 `agents.entries.<id>.decisionModel` 会禁用该代理的资格。仅模型选择永远不会选择加入。全局切换并不意味着每个代理都符合资格，也不意味着配置的提供程序已准备就绪。如果没有模型，打开首选项仍会保存，并且无法运行自动决策推理。

根据其正常的模型选择和工具策略合同，显式 `decision_evaluate` 工具独立于实验室。 Labs 不会控制共享决策运行时或提供程序注册，也不会授予操作权限。

### <a id="core-consumer-contract"></a> 核心消费者合约

核心实现可以从 `src/agents/decision-assistance.ts` 导入 `isDecisionAssistanceEligible(config: OpenClawConfig, agentId: string): boolean`。提供准备好的配置和受信任的拥有代理 ID，而不是模型提供的 ID。助手返回的正是 `decisionAssistance === true && resolveDecisionModelSetting(config, agentId) !== undefined`。它不执行提供程序检查、秘密解析、文件读取、网络请求、模型加载或推理，并且不返回提供程序就绪诊断。这是内部基础边界，而不是新插件 SDK 曲面。

例如，在自动消费者边界：

```ts
import { isDecisionAssistanceEligible } from "./decision-assistance.js";

if (!isDecisionAssistanceEligible(preparedConfig, owningAgentId)) {
  return existingBaseline;
}
// Separately check this consumer’s explicit mode, harness support, and authority
// before loading its optional implementation or preparing evaluation evidence.
```

使用现有配置 publication/refresh 生命周期，而不是文件轮询。在等待准备后，消费者在决策提供商调度处再次检查选择加入。禁用援助会阻止后续评估的开始；已经发送的评估可能会完成，包括提供商准备和网络I/O，并且其结果仍然可以使用。模型选择、实时授权、取消、截止日期和 provider/credential 有效性仍保持独立检查。该助手不是权限令牌或取消所有者。

### <a id="conversational-tool-filtering"></a> 会话工具过滤

**升级行为：**现有保存的`decisionAssistance: true`是未来自动决策实验的选择加入意图。安装此消费者后，它可以在具有有效决策模型的代理的合格轮次上运行；该首选项不会选择新的提供程序或授予工具权限。不希望自动评估的操作员可以关闭首选项或清除该代理的决策模型。移交的证据和费用如下所述。

预过滤器将完整的当前请求和最近对话的基于规则的有界投影发送到所属代理配置的决策提供程序。它保留最近的完整 user/assistant 交换，并且在合适时按时间顺序保留一个附加交换。普通 `before_prompt_build` 挂钩的解析输出也会在标记字段中逐字发送（如果存在）：`prependContext`、`appendContext`、`systemPrompt`、`prependSystemContext` 和 `appendSystemContext`。适用两个内部文本边界：

- 最新请求加上保留的user/assistant交换文本仅限于**6,000个UTF-16代码单元**。只能省略整个较旧的交换。
- 该对话文本加上所有五个逐字挂钩字段值总共必须适合 **8,000 个 UTF-16 代码单元**。过大的钩子字段不会被截断。

这些是证据文本上的 JavaScript 字符串长度限制，而不是序列化 JSON、UTF-8 线路字节或令牌上的限制。字段名称、JSON 转义、遗漏事实、工具结果计数和固定标题会增加序列化开销。当前的请求和基本上下文永远不会被切入强制分类；过大、畸形、缺失或其他不合适的基本上下文保留正常工具。仅使用当前请求来评估真正新鲜的会话。现有的不完整历史记录不被视为新会话；缺少参照物和不确定性必须保留工具。

只有用户可见的文本、returned/failed 工具调用的计数以及列出的已解析普通挂钩字段是次要证据。不发送其他 system/developer 指令、隐藏推理、原始工具参数或结果、内部事件信封和媒体。工具返回计数并不表明操作成功。托管提供商收到此有限证据并可能产生费用；本地提供者将推理保持在本地。分类在主要模型请求之前增加了工作，并且不能保证延迟改进。

The current internal budget is 500 ms, not a configuration option. One existing
Decision batch asks two independent Boolean questions: whether the latest request
has an unresolved contextual reference, and whether fulfilling it requires tools
in the next response. Both probabilities must be below 0.35 to omit optional tools. The context question
checks for a referent needed to fulfill the current request, not merely for
additional background. A conversational acknowledgment of completed work that
requests nothing further does not itself require a missing referent.
Missing, affirmative, or uncertain answers preserve tools. These are probabilities
of yes, not degrees of tool use or separate confidence values.

结构化状态命名了最新请求、按时间顺序排列的最近交换以及有关省略的旧对话和原始工具有效负载的事实。每个问题都明确引用这些字段。前面提到的工具本身并不要求新的操作，并且仅省略旧的历史记录并不能否决过滤。这遵循 [TypeSafe 原子 Noul 指导 ](https://docs.typesafe.ai/primitives/noul)，同时使用提供者中立的决策合约；它不提出特定于提供商的请求或校准正确性保证。没有模型感知输入估计器、自动修剪重试或第二个提供程序。普通的不可用结果，包括截止日期或实际的提供商输入拒绝，保持正常的工具表面。调用者预算截止日期不算作提供程序中断或打开共享运行状况电路，因此重复的可选预过滤器超时不会禁用显式 `decision_evaluate` 请求。真正的提供商传输、身份验证和速率限制失败保留其共享的健康处理；进行中的工作仍然拥有其并发槽，直到解决为止。取消、关闭权限和合同错误仍然是错误，而不是开始后备工作。冷模型加载可能会超出预算。分类器估计并不能保证每个操作请求都将保留其可选工具。

Filtering skips raw checks, continuations, internal events, queued steering,
orphan repair, pending tool work, hook-set `toolsAllow` restrictions, and
authority-dependent prompt-build hooks that require finalized tools. Ordinary
prompt-build hooks run normally and their resolved fields can inform the Decision
evaluation without changing the public hook contract. It no longer rejects a
turn merely because prior assistant or tool messages exist. Complete contextual
approvals remain action requests, while a conversational acknowledgment can omit
optional tools on later turns. It uses the existing host tool policy, preserves
already-required tools without granting denied tools, and keeps submitted schemas,
discovery, and callability aligned.
Each subsequent turn starts from its own normal tool baseline. Opt-out or a changed
Decision model does not withdraw a restriction from an already-dispatched
evaluation. Those settings apply to the next evaluation; live permissions still
govern the current turn. No historical transcript is rewritten and no native
thread is recreated.

为嵌入式运行器启用 DEBUG 日志记录后，第一个前台主调度报告决策 status/reason、决策延迟、上下文计数和遗漏标志、可见工具计数、保留的所需工具以及 before/after 标准化工具定义 JSON UTF-16 字符差异的安全记录（`name`、`description` 和 `parameters`）。工具搜索和代码模式仅计算实际公开的 controls/direct 工具，包括它们的描述，而不是每个隐藏的目录模式。此仅模式指标不是提供商线路字节、完整提示节省、令牌、成本或提供商接受请求的证据。据报告，与工具相关的提示指导未进行衡量。未知的测量结果仍然未知，而不是零。 DEBUG-off 避免了额外的定义序列化。此记录不记录任何对话、工具负载、完整模式或凭据；现有的日志记录和跟踪关联控制适用。

## OpenClaw ID remote access

OpenClaw ID remote access is off by default (`gateway.openclawId.enabled`).
While it is off the Gateway starts no tunnel child, opens no tunnel sockets and
makes no calls to OpenClaw ID, Discovery or relays, and the `openclawId.*`
methods refuse every request. Turning it off also stops any Discovery request
that was still being prepared. Turn it on in **Settings → Labs → OpenClaw ID
remote access**, or in config:

```json5
{
  gateway: {
    openclawId: {
      enabled: true,
      relayUrl: "https://relay.example.com/",
      // Needed to turn on remote access for a claw from the account menu
      // (you sign in with OpenClaw ID first, which needs clientId):
      issuerUrl: "https://id.example.com/api/auth",
      clientId: "<public PKCE client id>",
      discoveryUrl: "https://discovery.example.com",
      loaderDomain: "claws.example.com",
    },
  },
}
```

No service URL has a production default yet; the Gateway reports
`unconfigured` until `relayUrl` is set. Changes apply without a restart. See the
[`openclawId` configuration keys](/gateway/config-gateway) for the full list.

### Member roles

OpenClaw ID members use their linked Gateway profile's effective role in
`gateway.roles.definitions`, through the same resolution as other sign-in routes.
Invite approval assigns the invite's role to that profile. The membership role
is a display label; the Gateway publishes the profile's current role to Discovery.
If the role catalog is unavailable while OpenClaw ID is enabled, identified
members are refused rather than receiving unrestricted scopes.
When OpenClaw ID turns on, and at Gateway start when it is already on, the Gateway
writes any missing presets without overwriting owner-edited definitions. Installing
presets uses the standard config writer: it rewrites the config file as JSON and
removes JSON5 comments. When plugin policy blocks the Access page, startup and
watcher reconciliation leave the config file unchanged; repair the plugin policy
with Doctor first.

The presets are:

- `operator`: other people's sessions are writable, all agents are allowed, and
  scopes are `operator.read`, `operator.write`, `operator.approvals`,
  `operator.questions`, and `operator.talk`.
- `guest`: other people's sessions are viewable, all agents are allowed, and
  `operator.sessions.write` allows starting and continuing their own work.
  `sandbox: "required"` runs their sessions' exec and file tools in a per-person
  sandbox.
- `viewer`: other people's sessions are viewable, all agents are allowed, and the
  only scope is `operator.sessions.read`. Viewers can read visible conversations,
  but not logs, the private user directory, or Gateway-wide diagnostic catalogs.

Operator remains the default invite role. A sandbox-required member's new sessions,
forks, checkpoint branches, delegated children, and authorized scheduled or
recovered work retain the sandbox requirement even without named-role enforcement.
For those sessions' exec and file tools, an unavailable sandbox backend or failed
provisioning is an error, not a fallback to a host or node target. The **Access**
invite form warns when the selected role requires a sandbox and the configured
Docker or Podman backend is unavailable. See [Sandboxing](/gateway/sandboxing)
for setup. With OpenClaw ID enabled and a role catalog present, `openclaw doctor`
also checks members and the named default for an unavailable container backend.
This checks engine availability, not whether every agent image will provision.

The sandbox requirement does not contain every execution path. Before inviting
someone you do not trust with the machine, review the
[sandbox exclusions](/gateway/operator-scopes#sandbox-exclusions):

- Select the [QuickJS Code Mode executor](/tools/code-mode/executors#choose-an-executor);
  the default Node executor runs cells in the Gateway process.
- Exclude [CLI backends](/gateway/cli-backends) with the role's
  [modelPolicy](/gateway/operator-scopes#model-policy); their native tools and
  sandboxing are separate from session exec and file tools.
- Keep such roles off worker profiles, which can receive the agent's shared
  GitHub identity independently of the session sandbox setting.
- Do not add `operator.write` or `operator.admin` if the person must not invoke
  commands directly on paired nodes outside a session. The stock guest preset
  has neither scope; node command policy and approvals still apply.

Also review shared transcripts and Gateway-brokered GitHub publication in that
exclusions list: a session sandbox does not limit what shared conversations reveal
or what the shared publication account can do.

Presets are ordinary editable definitions, not reserved names or a hardcoded
permission ceiling. Custom definitions may include `operator.admin`. A member
whose role has no definition cannot connect or start retained/recovered work.
Editing a definition reconnects affected members with current permissions;
removing one denies that role. Missing presets are installed again on the next
activation or Gateway start. Manage membership on **Access**. Owners and `operator.admin` administrators can
assign or clear profile roles with `users.setRole`, including member profiles. With a role catalog
present, Doctor reads membership locally while the Gateway is stopped, reports
undefined member roles, and offers to restore missing presets. Accepting that
repair rewrites JSON and removes comments, just like activation; it preserves
existing definitions, `default`, and `assignments`. Unreadable membership is
reported rather than treated as an empty member list.

On **Access**, choose an invite's role from the claw's defined roles. **Operator**
is selected when it is defined; otherwise the first role alphabetically is selected.
Each option describes access to other people's sessions, sandbox requirements, and
administrator access. Roles with `operator.admin` are marked **Administrator access**
and require confirmation before creating an invite. With no roles defined, add a
definition in config before inviting anyone; there is no role-definition editor here.
Member role names use 1–64 lowercase letters, digits, `-`, or `_`, starting with a
letter. Other configured names are shown as unavailable rather than renamed.
Approving a request grants exactly the role named in its invite.

To change a member's role later, an administrator uses **Settings → Team → Roles**,
which assigns the role to the linked profile with `users.setRole`. The member's
connections and active work are cut off; reconnects use the new profile limits. A raised role reaches browsers
that were already approved without a new device approval. Members whose
role was deleted are marked **Blocked** with the missing role's name; assign another
role in **Settings → Team → Roles** to restore access. Members who can load the Access plugin see their own role,
not other people's access or owner controls. The plugin currently requires
`operator.read`; session-read-only members, including the Viewer preset, cannot
open it.

Preset installation never sets or changes `gateway.roles.default` or
`gateway.roles.assignments`. Without a default, explicit assignments govern only
current members linked to their canonical Gateway profile, on every identified route.
Nonmembers keep their existing authentication, attribution, scopes, and session access;
a stored account link without current membership does not activate role enforcement.
A default enables enforcement for other identified profiles too. An enforced profile
with no resolvable role, or a zero-scope role, cannot connect. An empty device or header
scope ceiling alone does not refuse an otherwise permitted connection. Clearing a role
with `null` exposes a configured GitHub mapping or default, if present. Owner devices
and nodes are unchanged.

On upgrade while OpenClaw ID is enabled, an existing member with no explicit profile
assignment receives their current membership role once. Disabled startup still loads
token-origin bindings, but leaves role assignments, saved sources, and migration
markers unchanged. Re-enabling completes pending imports without another membership
write. Existing explicit assignments are preserved. Saved
automation and recovery sources receive the imported assignment only when their
captured membership policy matches the role definition; their grants and restrictions
are unchanged. Mismatched sources remain refused. The Gateway persists that migration
per member, so clearing an assignment is not undone on restart or reconnect. A fresh
invitation assigns its selected role again.

A preset-write failure is logged and reported in OpenClaw ID service status;
undefined member roles remain refused and owners retain access. Nothing is written
while OpenClaw ID is off. Startup finishes installing presets before publishing
its runtime policy, including when `gateway.reload.mode` is `"off"`. If runtime
reload policy prevents a saved activation from applying, service status asks you
to restart the Gateway to finish turning on member roles. See [Named operator roles](/gateway/operator-scopes#named-operator-roles).

### Managing remote access

Labs only switches the feature on or off. Everything else lives outside Labs:

- **Account menu** (your avatar, bottom left of the sidebar): **Sign in with
  OpenClaw ID**, **Turn on remote access**, **Your devices**, **Copy claw link**,
  **Unlink from OpenClaw ID** and **Sign out of OpenClaw ID**, depending on your
  connection and setup state.
- **Access**, under **Pages**: the **Remote access** page from the bundled
  `openclaw-id-access` plugin (enabled by default). Turning OpenClaw ID on through
  Labs, the config CLI, or setup adds this plugin to an existing nonempty
  `plugins.allow` in the same config write. Empty or absent allowlists are unchanged.
  Explicit `plugins.deny`, `plugins.entries["openclaw-id-access"].enabled: false`,
  and `plugins.enabled: false` still win: activation warns that the Access page
  stays off and leaves those settings unchanged. Turning OpenClaw ID off does not
  remove the allowlist entry.

  Hand-edited or read-only configurations are not automatically repaired when
  the allowlist blocks Access. The Gateway warns; run `openclaw doctor` and
  accept the repair to add only `openclaw-id-access` to `plugins.allow`. Doctor
  does not override explicit denies or disables, and declining preserves the file.
  A read-only config must be made writable by its owner before repair.

  The page shows who may reach this
  claw through OpenClaw ID; its **People** section lets you invite someone,
  approve or deny their request, change a member's role, and remove members. Use an approved owner
  browser to change access. Opening a named member or node join request in the Inbox,
  or choosing **Review** in its prompt, shows that request without approving it.
  If it is no longer available, the page does not select another request.
  Devices paired with this Gateway are in
  **Settings → Devices**.

- **Member names**: an approved member is named from their OpenClaw ID account,
  or from the part of their email before the `@` when the account reports no
  name. Their first visit opens a new session, which asks for a name and photo
  before it offers a composer; they can skip it and set both later in
  **Settings → Profile**. Both are stored only in this Gateway's profile.
- **Your devices**, in the account menu: view approved owner browsers and choose
  **Remove access** for a browser. The confirmation lists any other devices that
  will also lose access. They disconnect immediately; use another approved owner
  browser or your recovery kit to restore access.
- **Sign out of OpenClaw ID** on a remote browser ends its account session and
  revokes the Gateway tokens issued to it, but the browser stays approved.
  Signing back in on the same browser reconnects with the access it was
  approved for, without a new device approval. Asking for more access than
  that still needs approval. If the claw can't confirm the sign-out (for
  example, it is offline), the browser still disconnects and shows that it is
  signed out. With a current OpenClaw ID loader it also goes on to end its
  account session; an older loader leaves the account session signed in. The
  tokens issued to the browser may stay valid on the claw until it can process
  the sign-out.
- **Settings → Devices** and `openclaw devices list` mark browsers that connect
  through OpenClaw ID and link to **Access**. They can't be removed or have
  their tokens revoked as devices. To end someone's access, remove them on
  **Access**; to remove one of your own owner browsers, use **Your devices** in
  the account menu. Nodes and other devices are managed as before.
- There is no owner reset in this version: a claw keeps the recovery kit it was
  linked with, so store the kit safely.
- **Unlink from OpenClaw ID**, in the account menu on the computer that runs the
  claw (never over the tunnel), or `openclaw id unlink`, takes the claw off
  OpenClaw ID for good. The confirmation shows how many people and devices lose
  access, and warns that the address stops working at once and that the claw's
  name can never be used again, by any account. Every member and device is
  removed; conversations and everything else on the computer stay. If Discovery
  can't be reached, the claw is unlinked on the computer anyway and the Gateway
  sends the unlink when Discovery answers ([CLI](/cli/id#unlink)).
- To move a claw to new connection keys (a lost or leaked key file, a new computer
  without the key files, or routine rotation), run `openclaw id rebind` on the
  computer that runs it, with its recovery kit. Devices, people, nodes and invites
  stay ([CLI](/cli/id)).

### Sign in with OpenClaw ID

Sign-in uses the public client `clientId`. Where it works depends on how the
Control UI reaches the Gateway:

- **On the Gateway machine (direct loopback):** an OpenID Connect authorization
  code flow with PKCE, in a popup. The Gateway builds the authorization URL and
  redeems the code, because the issuer does not serve CORS; it keeps nothing but
  the short-lived pending sign-in. The popup returns to
  `<Control UI origin>/openclaw-id/callback`, so register that redirect for the
  client (`http://127.0.0.1/openclaw-id/callback` matches any loopback port).
- **Through a personal sign-in** (Tailscale Serve, Cloudflare Access or another
  trusted proxy, an enterprise principal: any connection whose profile comes from
  a verified identity of its own): the issuer cannot redirect to that origin, so the
  Gateway runs a device sign-in (RFC 8628). The Control UI shows a code; you open
  OpenClaw ID, sign in and confirm it, and the Gateway polls until you do. The
  issuer must offer the device grant to the client.
- Shared token or password connections, members and owner devices over the
  OpenClaw ID tunnel, and connections without a personal profile cannot sign in.

The browser keeps the account and its ID token until the token expires or you sign
out. Signing in only proves which OpenClaw ID account the browser holds; on its own
it grants nothing.

In the Mac app, local sign-in opens an app-owned login window and returns to the
original Control UI. The app keeps its own account; signing in in Safari or Chrome
does not automatically sign the app in. The Gateway still verifies and redeems
the authorization code.

### Link OpenClaw ID to your profile

Through a personal sign-in, **Settings → Profile → Identity → OpenClaw ID → Link**
runs the same device sign-in and records the account on your profile. Both sides are
proven on one connection, so there is no "who are you?" picker. Owner devices of the
claw's OpenClaw ID owner account then arrive as you (your name, sessions, personal
instructions and My GitHub) instead of the shared owner. Their owner authority still
comes from each device's certificate, and linking grants or removes nothing.

If this browser already signed in with OpenClaw ID through the same personal sign-in,
**Link** uses that sign-in and asks for no second code. The Gateway reuses only an ID
token it received from the issuer itself for your profile and that has not expired.
Without one, for example after the sign-in expired or the Gateway restarted, **Link**
shows one device code as before.

- One profile per account: linking an account already linked to another profile, or to
  a member's profile, is refused. Merging profiles in **Users** carries the link.
- **Unlink** returns owner devices to the shared owner on their next connection.
  Sessions they already created are not rewritten. While signed in, **Turn on remote access**
  gets its link code from your account instead of asking you to paste one.

### Invite someone who already has a profile

On **Access → Invite someone**, optionally choose **Existing person on this claw**.
The picker lists personal profiles that have no OpenClaw ID linked yet, such as a
teammate's Tailscale profile. It never offers the shared owner profile.

The approval card says **Will join as** the selected person. Your selection and
approval are enough: the member does not need to confirm the profile or match its
email. Approval links their OpenClaw ID to that profile, so their name and existing
conversations stay together. The selection alone gives no access, and the member's
profile receives the role selected in the approved invitation.

The selection stays on this Gateway; it is not in the invite link or signed invite.
If the selected profile was deleted, merged away, or linked to another account
before approval, the Gateway uses the normal member-profile path and shows why on
Access. Leave **Create a new person** selected for the usual invite behavior.
This option is hidden while the OpenClaw ID lab is off.

### How the tunnel reaches the Gateway

- The Gateway supervises one **tunnel child** process. The child owns the iroh
  endpoint key (`<state dir>/openclaw-id/endpoint.key`, mode 0600, created on
  first start). It runs
  at a lower CPU priority, restarts with a 1 to 30 second backoff, is restarted
  gracefully above 512 MB RSS, and stops with SIGTERM then SIGKILL after 2
  seconds. If the iroh binding cannot load on this platform, the Gateway reports
  remote access unavailable and keeps running.
- Once a claw is linked, its server binding names the endpoint key and the
  Gateway key (`<state dir>/openclaw-id/gateway.key`), and neither is ever
  created again. If either file is missing or holds another key, for example
  after a restore that skipped the key files, remote access is off and status
  reports `keys_missing` or `key_mismatch`. Nothing is published or dialed with
  another key. The Gateway itself keeps running, so everything on this computer
  works as before. To bring remote access back, restore the original key files,
  then restart the Gateway, or move the claw to new keys with its recovery kit
  on this computer: `openclaw id rebind` ([CLI](/cli/id)).
- The child admits a device only if the Gateway's membership lists the
  device's endpoint key, and checks that before accepting any stream. Until a
  claw is linked, nobody is admitted.
- The child proxies each stream to a private Gateway ingress: a Unix socket
  only the Gateway's user can open, plus a per-boot proxy token it receives over
  the supervisor's IPC channel. It strips client forwarding and identity headers
  and passes the device key it authenticated in the QUIC handshake.
- Requests that come through this ingress are always treated as relayed, never
  as direct loopback, even though they arrive on the local host. Root
  ceremonies never run over the tunnel: linking a claw needs direct loopback or
  an admin's personal sign-in, and moving to new keys needs direct loopback.

<a id="make-a-claw-reachable" />

### Turn on remote access

With the lab on, sign in with OpenClaw ID from the account menu, then choose
**Turn on remote access**. It works in OpenClaw on the computer that runs this
claw (direct loopback), or for an **admin** signed in through a personal sign-in
(Tailscale Serve, Cloudflare Access or another trusted proxy, an enterprise
principal), so a remote claw needs no SSH tunnel. It is refused for shared token
or password connections over the network, members, people whose role is not an
administrator, and anything over the OpenClaw ID tunnel. If setup asks for a
**Link code**, get one from the **Add a claw** page at
`https://claws.<loaderDomain>/link` and paste it into setup:

1. The Gateway creates the claw id and its signing key, and reports the tunnel's
   endpoint key.
2. The browser creates a recovery kit (`OCK1-…`) and derives the owner root key
   from it. You must confirm that you saved the kit before you can continue.
3. The browser creates an owner device key for this origin, and the owner root
   signs that device's certificate and the server binding (claw id, hostname
   `<name>-<account tag>.<loaderDomain>` as Discovery assigned it, endpoint key,
   Gateway key).
4. The Gateway pins the owner root's fingerprint and admits the owner device.
   The kit secret and root key never leave the browser and are dropped as soon
   as the statements are signed.
5. With a link code, the Gateway registers the claw with
   Discovery and publishes its descriptor and membership snapshot. Without one,
   the claw is linked locally and can be published later.

Through a personal sign-in, setup also links the OpenClaw ID you signed in with to
your profile, as **Link OpenClaw ID to your profile** does, so your owner devices
arrive as you. If that link is refused (for example, the account is already linked
to another profile), remote access stays on and you can link from
**Settings → Profile**. The Gateway log records who ran each step and over which
identity (`openclaw-id: remote access …` with the route, auth method, profile and
verified user), and emits a matching `security.event`.

**Move to new keys** (`openclaw id rebind`) stays on the computer that runs the
claw: it is a recovery path, including after remote access was misused, and it
works with remote access off.

### Membership

The Gateway is the membership authority. It stores the pinned owner root, the allowlist
of owner devices and members, invites and a sequence number in its state
database. Owner devices send membership changes directly to the Gateway
(over the tunnel or loopback); Discovery only mirrors signed snapshots and
carries invite redemption requests, root-signed statements and revocations.
When a member or device is removed, the tunnel child closes its connections,
the Gateway closes its sessions and invalidates device tokens bound to its key,
cancels its active runs (transcripts are kept up to the cut), and publishes a
new snapshot.

## <a id="local-model-lean-mode"></a> 本地模型精简模式

精益模式是一种高级故障排除替代方法，在实验室外部配置。其现有的 `experimental.localModelLean` 密钥仍受支持。有关功能限制、配置示例和恢复指南，请参阅 [ 本地模型精益模式](/gateway/local-models#local-model-lean-mode)。

- <a id="why-these-tools" />[为什么使用这些工具](/gateway/local-models#why-these-tools)
- <a id="when-to-turn-it-on" />[何时开启](/gateway/local-models#when-to-turn-it-on)
- <a id="when-to-leave-it-off" />[何时将其关闭](/gateway/local-models#when-to-leave-it-off)
- <a id="enable" />[启用](/gateway/local-models#enable)

## <a id="experimental-does-not-mean-hidden"></a> 实验性并不意味着隐藏

实验性功能应在文档中以及配置路径本身明确说明，而不是隐藏在一个看起来像稳定默认设置的选项背后。

## <a id="related"></a> 相关内容

- [功能](/concepts/features)
- [发布渠道](/install/development-channels)
