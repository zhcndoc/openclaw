---
summary: "CLI 后端：运行代理通过本地 AI CLI，以及可选的 MCP 工具桥"
read_when:
  - "你想要在 API 提供商失败时有一个可靠的回退"
  - "您正在运行本地 AI CLI 并希望重用它们"
  - "您想了解MCP环回桥用于CLI后端工具访问"
title: "CLI 后端"
---

OpenClaw 可以通过本地 AI CLI 运行代理轮流，例如 Claude Code 或 Gemini CLI，而不是调用提供者 API 本身：

- A 后端与 `bundleMcp: true` 通过环回 MCP 桥接收网关工具。 OpenClaw 不会直接将工具调用注入到 CLI 协议中。
- JSONL 支持 CLI 的流式传输。
- Sessions are supported, so follow-up turns stay coherent. During a Claude CLI session turn, the context meter updates when the parent model call reports usage. It does not count a subagent’s context or use the whole turn’s billing total. Backends that report usage only at the end do not show a new measurement mid-turn.
- 如果 CLI 接受图片路径，则图片会被透传。

With Claude CLI, a successful `sessions_yield` closes the current subprocess after
its tool result is consumed and suppresses later reply text. A confirmed final
`message` reply to the current conversation ends the turn the same way, so the chat
shows that reply without a second native conclusion. The next turn resumes the same
saved Claude session in a new subprocess. This avoids recording the yield or final
reply as a user interruption; it adds process startup time to the next turn.
An intentional yield is not a failed completion and does not trigger model fallback,
even when it has no final answer. Genuine CLI failures remain eligible for fallback.

CLI 后端可以是代理的主要运行时或后备运行时。在入门引导期间选择 **Claude CLI** 会保留 `anthropic/*` 模型参考并通过 Claude Code 运行它们。对于 ACP 会话控制、后台任务、thread/conversation 绑定和持久外部编码会话，请改用 [ACP Agents](/tools/acp-agents)。 CLI 后端不是 ACP。

<Tip>
  要构建新的后端插件吗？请参阅 [CLI 后端插件](/plugins/cli-backend-plugins)。本页介绍的是如何配置和操作一个已经注册的后端。
</Tip>

## <a id="quick-start"></a> 快速开始

捆绑的 Anthropic 插件注册 `claude-cli` 后端。在网关主机上安装并登录 Claude Code 后，为 Anthropic 模型选择它：

```bash
openclaw models auth login --provider anthropic --method cli --set-default
openclaw agent --agent main --message "hi"
```

登录保留标准 `anthropic/*` 模型引用，并在尚未命名运行时的 Claude 模型条目上设置 `agentRuntime: { id: "claude-cli" }`，因此 `--model anthropic/claude-sonnet-5` 也通过 Claude Code 运行。它还添加了具有相同运行时的 `"anthropic/*"` 条目，因此登录后发布或由 ID 键入的 Claude 模型也可以通过 Claude Code 运行。命名另一个运行时的特定模型的条目仍然获胜。在 `openclaw onboard` 中选择 **Claude CLI** 会写入相同的配置。旧版 `claude-cli/*` 引用仍可用作兼容性输入，并且 `openclaw doctor --fix` 将持久引用重写为此标准形式。

登录时不会添加已弃用的目录模型；保留现有条目并通过 Claude CLI 运行。早期 Claude CLI 登录的配置缺少 `"anthropic/*"` 条目，因此登录未添加的 Claude 模型会因缺少 Anthropic API 密钥而失败。 `openclaw doctor --fix` 和 `openclaw update` 当默认模型是固定到 `claude-cli` 的 Anthropic 模型、不存在 `"anthropic/*"` 条目且未配置 Anthropic 凭证（Anthropic 身份验证配置文件、提供程序）时添加它API 密钥或 `ANTHROPIC_API_KEY`/`ANTHROPIC_OAUTH_TOKEN`）。使用凭证或 API 默认模型，其他 Claude 模型将保留其当前路由。

`main` 是未配置显式座席列表时的默认座席 ID。否则请交换您自己的代理 ID。

When the same native CLI session resumes, its next turn includes bounded conversation updates committed by OpenClaw since its previous input. These include cron results, Talk utterances and consult replies, and completion announcements. The updates prefix that turn's message; the system prompt and stored user text stay unchanged. A new or replacement native session still follows the [history account boundary](#history-account-boundaries).

When an account change starts a fresh native Claude session in an existing chat, its first turn receives the same kind of note about earlier messages in the chat. Claude can read that history on demand through `sessions_history` when tool policy allows it; OpenClaw never automatically replays raw transcript content or durable context to a different account than the one recorded for the session. A brand-new chat has no earlier-message note.

网关服务的 `PATH` 上必须有 CLI。如果部署需要非标准可执行路径或参数，请在 [CLI 后端插件 ](/plugins/cli-backend-plugins) 中注册该适配器，而不是将启动机制放入 `openclaw.json` 中。

当模型选择或模型范围的 `agentRuntime.id` 引用了某个后端时，OpenClaw 会自动加载拥有该后端的捆绑插件。

活动回顾、会话标题、对话标签、进度旁白和工具调用标题的实用程序完成使用所选模型的运行时。 Claude CLI 运行全新、免工具的完成方式，并具有自己的身份验证。

当 `agents.defaults.utilityModel` 未设置时，OpenClaw 使用主要提供商声明的小模型。 Claude CLI 主要使用推荐的 Haiku 模型到 Claude CLI，即使 Anthropic API 凭证也可用。它不会自动将公用事业工作切换到 Anthropic API。

显式配置的实用程序模型保留其自己的运行时。为会话显式选择的兼容运行时或固定在派生模型自己的条目上的运行时也胜过继承的路由。对于其他运行时，自动实用程序路由可以在借用主模型的固定运行时之前首选可用的提供者凭证。

Utility completions require an exact, empty tool cap. Config validation, Doctor,
and status warn when a selected CLI backend cannot enforce that contract. The
warning preserves your explicit route; choose a capable utility model or configure
capable `utilityModel.fallbacks`.
Read-only status output, including `status --json`, keeps a generic warning while
omitting model and configuration details.

要显式使用 Anthropic API 进行实用程序工作，请在实用程序模型上配置其运行时：

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-5": { agentRuntime: { id: "claude-cli" } },
        // Always HTTP, even with no provider credential configured.
        "anthropic/claude-haiku-4-5": { agentRuntime: { id: "openclaw" } },
      },
    },
  },
}
```

## <a id="using-it-as-a-fallback"></a> 作为回退使用

为了保持API作为主要途径和用途Claude Code仅当失败时，才固定CLI后备模型上的运行时：

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["anthropic/claude-sonnet-5"],
      },
      models: {
        "anthropic/claude-opus-4-6": { alias: "Opus" },
        "anthropic/claude-sonnet-5": { agentRuntime: { id: "claude-cli" } },
      },
    },
  },
}
```

当主模型失败（身份验证、速率限制、超时）时，配置的后备仍然有效，即使它们不在 `agents.defaults.modelPolicy.allow` 中。仅当人们也应该能够直接选择它时，才将后备模型添加到该策略中。直接选择意味着 `/model`、会话覆盖或 `--model`。 `agents.defaults.models` 仅拥有每个模型的别名、参数、运行时和元数据。

The runtime pin applies to the model, not to one position in the list, so an `anthropic/*` primary and fallback cannot name the same model on two routes. Existing configs that use a `claude-cli/<model>` fallback for the API primary's own model keep that ref after an update; see [Claude CLI model routing](/gateway/doctor/config-migrations#claude-cli-model-routing).

## <a id="configuration"></a> 配置

用户通过模型和运行时策略选择注册的后端。保持模型引用的标准形式，并为每个模型选择 CLI 运行时：

```json5
{
  agents: {
    defaults: {
      model: "anthropic/claude-opus-5-5",
      models: {
        "anthropic/claude-opus-5-5": {
          agentRuntime: { id: "claude-cli" },
        },
      },
    },
  },
}
```

凭据仍保留在 OpenClaw 认证配置文件或所属插件的配置中。命令、argv、环境、解析、会话、图像和看门狗机制均属于通过 `api.registerCliBackend(...)` 注册的插件代码。

## <a id="how-it-works"></a> 工作原理

1. 从模型的运行时策略 （`agentRuntime.id`） 或独立后端模型引用的提供程序前缀 （`acme-cli/...`） 中选择后端。
2. 使用相同的 OpenClaw 提示词和工作区上下文构建系统提示。
3. 使用会话 ID（如果支持）执行 CLI，以便历史记录保持一致。捆绑的 `claude-cli` 后端直接与安装的 Claude Code 可执行文件通信，并在兼容的代理轮次中保持其经过身份验证的子进程的温暖。
4. 解析输出（JSON 或纯文本）并返回最终文本。
5. 按后端持久化会话 id，以便后续跟进复用同一个 CLI 会话。

Claude CLI 启动钩子事件在初始化完成时按顺序消耗，因此 `SessionStart` 钩子的突发不会在第一轮停止。受限运行继续禁用本机挂钩。

With `tools.fs.workspaceOnly: true`, agent turns use OpenClaw tools through the
MCP bridge so file access follows the workspace policy. The backend must support
bundled MCP and exact tool selection; otherwise OpenClaw refuses to start the
turn. An agent's `tools.fs.workspaceOnly` setting overrides the global setting.

Claude 流 json 后端还会在 `write`、`edit` 和 `apply_patch` 参数流时发出实时行计数进度。进度仅包含工具 ID、名称和 added/removed 行计数，每次调用每秒最多更新四次。执行开始事件仍然等待完整的参数；输入进度并不意味着该工具已经开始执行。如果输入生成被中断，则后面的文本块不会将废弃的工具标记为已启动。

Direct agent calls, child-completion updates, and cron wakes targeting an existing
chat share the same session reply policy. Announce wakes still require an explicit
message target for that turn; isolated cron runs keep their own delivery policy.
A completion turn's delivery override does not by itself start a fresh CLI session;
authentication, workspace, and tool compatibility checks still apply.
Each turn receives delivery instructions for its current mode and available tools,
while the stored user message and reusable system prompt remain unchanged.

Local bundled Claude agent turns use OpenClaw's policy-filtered MCP tools for both
ordinary messages and verified child completions. They do not alternate between
Claude-native file tools and OpenClaw replacements, so their tool names stay the
same; a narrower per-turn cap refuses the call instead of removing the definition.
The first turn of an existing session after this switch starts one fresh native
session, because the tool names changed. Explicit native-tool selections, node
execution, side questions, and isolated tool-free completions retain their own
tool contracts.

### Keeping Claude Code orchestration tools on managed turns

Managed turns keep Claude's read-only `ToolSearch` available by default. OpenClaw
passes only the authorized MCP catalog, and Claude loads full tool definitions
when it discovers them instead of placing every schema in the initial prompt.
`tools.toolSearch: false` (or `{ enabled: false }`) keeps definitions upfront.
On this native route the setting controls deferral; OpenClaw's search modes and
catalog selectors apply to the embedded Tool Search surface, not Claude's search.

Changing only this loading hint preserves the stored native Claude conversation.
Prompt changes can still restart a warm process and resume that conversation;
real MCP configuration or policy changes retain their reset boundary.

Discovery grants no tool execution authority. Discovered calls still pass through
OpenClaw's MCP policy and approvals. Tool-free turns do not receive `ToolSearch`.
Reading a schema does not require permission to execute a shell command.

Managed turns keep Claude Code's native `WebSearch` by default, so a Claude login
without an OpenClaw search provider can still search the web. Operators choose the
kept Claude Code tools per agent, or for every agent, through the Anthropic plugin
config. A list replaces the default, so include `WebSearch` to keep it:

```json5
{
  plugins: {
    entries: {
      anthropic: {
        config: {
          managedNativeTools: {
            default: ["Agent", "Workflow", "WebSearch"], // unset means ["WebSearch"]
            agents: { ops: [] }, // per-agent list replaces the default
          },
        },
      },
    },
  },
}
```

To turn native web search off, set `default: []` (or a list without `WebSearch`),
or `agents.<id>: []` for one agent.

Only `Agent`, `Workflow`, and `WebSearch` are accepted. `Agent` and
`Workflow` add orchestration without granting file, shell, or network authority, so
descendants act through the same policy-filtered OpenClaw tools as the parent.
`WebSearch` is Claude Code's server-side search, billed to the Claude login; it gives the agent the `web_search` capability without an OpenClaw search
provider. File and shell tools stay with OpenClaw. `WebFetch` is not offered: it
fetches URLs from the Gateway host, outside `web_fetch`'s network guards. `Skill` is
not offered because managed turns load no Claude skills.
Managed turns also load no user or project settings, so `Agent` offers Claude
Code's built-in subagent types only; custom subagents in `~/.claude/agents/` or
a project's `.claude/agents/` are not loaded.

- The same list applies to ordinary turns, verified child completions, and cron
  turns in a session, so the tool definitions and cached prefix stay stable.
  Changing the list keeps the native session; its next turn rebuilds the
  cached prefix once. Upgrading from a release before `WebSearch` became the
  default changes the launch tool list, so each existing `claude-cli`
  conversation starts one fresh Claude Code session on its next turn
  (`cli session reset: reason=prompt-tools`). OpenClaw keeps the chat history;
  earlier turns reach the new session as a history notice rather than being
  replayed, and that first turn pays a full prompt-cache write.
- Managed isolation stays in force: Claude settings, hooks, plugins, slash
  commands, Chrome, and Claude-only MCP servers remain excluded, and scheduled
  wake-ups, cron creation, background shell commands, and monitors stay blocked.
- Restricted senders, delegated execution, turns with an explicit tool cap, and
  `tools.fs.workspaceOnly` still receive no native execution tools. Read-only
  discovery can remain available for their authorized MCP tools. A capped turn in a
  session that keeps native tools therefore launches with different tool definitions.
- `WebSearch` is kept only while the agent's tool policy allows `web_search`
  (tool profiles, `tools.allow`/`tools.deny` including `group:web`, per-agent,
  group, sender, and sandbox policy), `tools.web.search` is enabled, and no
  OpenClaw search provider is pinned (`tools.web.search.provider`) or configured
  (credentials that make OpenClaw list `web_search`). A configured provider keeps
  priority, so the agent sees one search tool: OpenClaw's `web_search`. A session
  that turns web search off drops it from its next turn.
  Verified child completions keep the definition but refuse `WebSearch` calls,
  because a completion's requester cap is checked per OpenClaw tool call and a
  native call has no such check. `before_tool_call` sees these calls as
  `web_search`.
- Each native call still passes `before_tool_call`. OpenClaw's exec policy and
  approvals do not apply to Claude's own tools: a call that is available to the
  run and passes `before_tool_call` is allowed without an approval prompt.
- Descendants see the managed turn's tool list: the selected orchestration
  tools plus OpenClaw's policy-filtered tools, never Claude-native file or
  shell tools. Their OpenClaw tool calls pass the same grant and hooks as the
  parent's.
- Known limitations: native calls made by descendants (nested `Agent` or
  `Workflow`) reach `before_tool_call` but do not emit `after_tool_call`, and the
  parent sees only the descendant's result. OpenClaw does not track native
  descendants as tasks, so `sessions_yield` does not wait for them. If an
  `Agent` or `Workflow` descendant is still running when the turn ends,
  OpenClaw closes the warm Claude Code process instead of reusing it, so that
  descendant stops and can never act under a later turn's authority; the next
  turn resumes the stored session in a fresh process. A
  `Workflow` call can read its script from a workspace path through
  `scriptPath`; the script itself can only orchestrate agents.

Managed turns also exclude Claude's user settings, instruction files, auto-memory,
user hooks, plugins, Chrome, and MCP servers configured only in Claude. OpenClaw supplies
the instructions, selected skills, and policy-filtered tools for these turns.
Native-only features are not substitutes for that managed tool surface.

MCP servers configured in OpenClaw (`mcp.servers` and enabled bundle-MCP servers)
remain available on managed turns. The CLI does not connect to them directly;
OpenClaw serves their tools through its loopback bridge as `<safe-server>__<safe-tool>`,
so ordinary and completion turns list the same tools. `tools.allow` and
`tools.deny` decide what is listed; a turn's narrower cap, such as a completion's
requester cap, refuses the call before it reaches the server. Every request to a
configured server (tool calls, resource reads, prompt fetches) rechecks the turn's
grant just before it is sent. Each listed server's `initialize` instructions are
passed to the CLI whole, in server-name order.
Requester-scoped servers (per-requester OAuth or a plugin connection resolver) are
listed on every turn once the session has seen their tools. Before that, a
per-requester OAuth server is listed as its sign-in tool; a resolver-based server
appears after the first turn whose verified sender the plugin resolves. Each call
uses the current turn's verified sender. A turn without one, such as a completion,
an automation or a subagent run, refuses the call with an explicit error and never
uses another account. A call also stops before any request to the server if the
turn's grant ends while it waits, for example during an OAuth token refresh.

存储隐式自动策略的现有会话也保持连续性。 OpenClaw 下一轮完成时记录当前策略。

## <a id="timeouts-and-long-running-work"></a> 超时和长时间运行的工作

CLI 后端有两个独立的限制：

- `agents.defaults.timeoutSeconds` 限制整个代理转动。普通网关轮流继承 48 小时默认值。 `0` 使转弯预算不受限制。存储的覆盖（例如 `600`）会替换该默认值。
- CLI 无输出看门狗停止保持静默的子进程。每个后端插件都拥有单独的 fresh/resume 配置文件，即使总体回合预算不受限制，看门狗仍保持活动状态。

Cancellation also reaches `before_agent_reply` hooks that run before the CLI
subprocess starts. When a cron deadline aborts the turn, the hook's next admission
check rejects further work. This is cooperative cancellation; it does not interrupt
an already-dispatched operation that has no cancellation checkpoint.

移除较短的总体超时覆盖设置，以恢复 48 小时默认值；或者设置一个明确的预算，例如 12 小时：

```bash
# Return to the 48-hour default:
openclaw config unset agents.defaults.timeoutSeconds

# Or choose an explicit 12-hour limit:
openclaw config set agents.defaults.timeoutSeconds 43200
```

CLI 内部启动的后台工作仍然是该 CLI 子进程的一部分。如果父进程达到其总体限制，OpenClaw 会一起停止子进程及其 CLI- 内部后台任务。为了实现持久的长时间工作，请使用分离式 OpenClaw [ 子代理 ](/tools/subagents) 或 [ACP 代理 ](/tools/acp-agents)。默认情况下，分离的子代理没有运行超时。

Local Claude CLI turns with bundled Gateway MCP use OpenClaw's `exec` and `process`
for shell work. Native `Bash` is disabled for those turns. A command still running
after the default 10-second yield window returns a managed process handle instead
of holding the tool call until it finishes. When completion notifications are
enabled, the result wakes the originating conversation; a busy conversation handles
it after its current turn. The continuation retains the originating turn’s tool
policy, including native and other MCP tools, subject to current session policy.
Session bookkeeping updates that preserve identity and permissions do not interrupt
completion wakes. If session storage is unavailable, the Gateway records the failed
wake with retry guidance; use `process poll` to collect the command result.
Restricted turns keep their original limits. If only waiting remains, the agent
reports that the job is running and ends its turn instead of repeatedly polling. Exec policy, configured
yield windows, command deadlines, and explicit notification settings still apply.

精确的工具选择、无工具的附带问题、无需网关 MCP 的独立 CLI 运行以及配对节点 Claude 运行保留其现有的工具合同。远程 SSH 等插件工具不会自动成为后台作业。

When Claude Code moves a foreground Bash command to the background after its tool timeout,
OpenClaw keeps the turn active until Claude processes the completion and returns its final answer.
Stopping a native task releases that task's hold. Completions belonging to an earlier
input do not hold or settle a newer input. Nested Agent and Workflow completions stay
within their running parent; if that background parent ends first, the turn waits for
the forwarded result.
Follow-up tools still require the current turn's host permissions. Commands started explicitly
in the background do not hold the turn open. If the turn fails or is cancelled while one of these
commands still needs a follow-up, OpenClaw closes that subprocess and starts a fresh one for the next turn.

当本机后台代理或工作流程继续时，完整的 Claude 答案可以通过正常回复管道到达通道，而无需等待继续完成。这也适用于原始预览和禁用块流。已发送的答案段在最终结算时不会再次发送；失败的交付仍有资格重试。提供答案并不结束已承认的回合或授予其后台工作另一个回合的权限。

The `openclaw agent` command uses the same turn deadline unless you pass `--timeout`. See [`openclaw agent`](/cli/agent).

### <a id="claude-cli-specifics"></a> Claude CLI 特定说明

对于每轮传送一个最终回复的通道，Claude Code Stop-hook 拒绝会丢弃被拒绝的回复段，包括当 Claude 在重写之前运行工具时。 `NO_REPLY` 重写保持沉默。普通的工具分割回复仍然保留实质性的工具前文本。

中断的转折可以保留普通的部分散文。如果未完成的回复包含代码示例之外的独立工具协议标记，则 OpenClaw 会丢弃该部分回复，而不是将其保存在对话历史记录中。完成的回复保留其现有验证，包括对讨论不完整标记的支持。停止转弯不会让网关保存 CLI 跑步者拒绝的部分回复的缓冲副本。

The bundled Anthropic plugin communicates directly with the installed Claude Code
executable over its structured stdio protocol. Claude Code owns its existing local login and
subscription. OpenClaw uses a non-secret route marker. Agent turns never read, persist,
refresh, or forward native tokens, or send synthesized Anthropic API
requests (on-demand usage polling is separate; see
[Usage tracking](/concepts/usage-tracking)). Compatible agent turns share one warm Claude Code subprocess.
Agent turns send OpenClaw's system prompt as Claude Code's replacement system
prompt, so they run under OpenClaw's prompt and workspace identity instead of
Claude Code's default coding-CLI prompt. Claude Code still adds its short SDK
identity line. One-shot side completions, such as
session recaps, keep the `--append-system-prompt-file` argv.
Gateway shutdown closes these warm subprocesses and waits for their process trees
and retained runtime resources to finish cleanup.
A changed model, system prompt, or configured tool surface starts a
new subprocess. Persisted Claude session IDs still provide
conversation continuity when the Gateway or subprocess restarts.
Per-turn owner-only and completion requester restrictions gate bridged tool calls
without removing their definitions from the session's MCP catalog.

For local plugin-managed turns, prompt-build hook context stays private: Claude
receives it as a native hook attachment, while OpenClaw history preserves the original user message. The
native session retains the context for resume. Imported visible history and
cross-provider fallback preludes do not copy private hook attachments.
Claude Code saves a single hook value above 10,000 characters to a file and
shows the model only a preview, which message-only turns cannot open. OpenClaw
splits longer private context, such as a long subagent result in a completion
turn, across 128 prompt hooks of at most 10,000 UTF-16 code units each. Claude
renders these as separate reminders, so each segment is a labeled, complete
JSON string. The labels describe how to concatenate decoded segments without
separators, preserving the original instruction/data boundaries. Cuts preserve
JSON escapes and surrogate pairs. This bounded allowance covers a
160,000-code-unit result even when runtime-context and transport JSON escaping
expand it sevenfold, with room for framing. Larger context can still spill to
Claude Code's file fallback.

Local plugin-managed Claude turns also receive the renderer-owned Runtime facts
through this private hook context on every turn. Session identity stays out of the
system prompt, so otherwise identical conversations can share its stable
prefix. Policy and workspace instructions remain in the system prompt; process
and paired-node transports keep their existing Runtime delivery.
A hook that replaces the entire system prompt still replaces its Runtime facts;
those removed facts are not restored through private context.

保存的会话笔记也可以作为引用的参考数据达到新的和恢复的目的。 OpenClaw 从活动的 reset/compaction 窗口重播符合条件的音符，包括框架在内的总重量限制为 2,000 个字符。较新的笔记优先。省略或截断的注释均已标记。注释可能会重复，因为 CLI 绑定不跟踪本机会话已消耗的 OpenClaw 注释。瞬态运行时上下文和从模型上下文中排除的注释不会重播。

Claude Code 将 OpenClaw MCP 工具注册为 `mcp__openclaw__<name>`，并且可以将它们推迟到 ToolSearch 后面。仅当 OpenClaw MCP 工具暴露于调用时，Claude CLI 后端才会在系统提示符中解释此映射。仅当 `message` 公开时才包含消息传递指南：它使用 `mcp__openclaw__message`，并且可以使用 `select:mcp__openclaw__<name>` 加载延迟工具。当对话需要仅消息工具回复时，这有助于新会话发现传送工具。

保持 Claude Code 更新，特别是如果 OpenClaw 报告安装的可执行文件不兼容：

```bash
claude --version
claude update
# Restart the OpenClaw Gateway after updating.
```

Managed local Claude turns keep selected skills in OpenClaw's system prompt and do not load a native skill plugin. For paths that retain native plugin execution, the bundled `claude-cli` backend prefers Claude Code's native skill resolver: when the current skills snapshot has at least one selected skill with a materialized path, OpenClaw passes a temporary Claude Code plugin via `--plugin-dir` and omits the duplicate prompt catalog. Without a materialized plugin skill, those paths keep the prompt catalog as a fallback. Skill env/API key overrides still apply to the child process environment for the run.

OpenClaw 禁用 Claude Code 的内置 Git 工作流程指令并使用 `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=1` 启动 Git 状态快照。当进程恢复时，Claude Code 会重建该快照，因此工作区编辑或提交将使缓存的对话历史记录无效。 Git 工具和工作区说明仍然可用。这并不能防止提示更改、压缩、模型或思维更改或缓存过期后发生缓存未命中。

OpenClaw 禁用 Claude Code 保存的系统提示快照，以便恢复的轮次接收当前附加指令，包括每轮插件上下文。提示不变，保持流程温暖和前缀稳定；更改后的提示将重新启动进程并恢复相同的对话，而不重写其历史记录。更改提示字节可能会使更改的缓存前缀无效。

OpenClaw always launches Claude Code with its default permission mode.
OpenClaw's permission responses and `PreToolUse` hook check that a native tool
is available to the run, including when user or enterprise settings would
otherwise preapprove a call. Native requests pass through standard
`before_tool_call` policy, with native tool names and file arguments projected
into their OpenClaw equivalents. Per-agent and session restrictions on which
tools a run keeps still apply. OpenClaw's exec policy and approvals do not
gate Claude's own tools or third-party MCP tools Claude calls: a call that
passes `before_tool_call` runs without an approval prompt. OpenClaw-owned MCP
tools remain authorized by the Gateway.

Claude's native `AskUserQuestion` uses OpenClaw's structured question flow and
the canonical `ask_user` tool capability. Long option descriptions are shortened
for display; question text and option labels keep their exact limits. When
OpenClaw rejects malformed questions, it reports the failed field and
constraint without repeating the submitted text, and asks Claude to correct
the field and retry. Invalid questions do not prompt the user. If the user
skips a valid question, Claude instead continues with its best judgment.

### <a id="claude-browser-tools-and-1password-sign-in"></a> Claude 浏览器工具和 1Password 登录

Claude Code can drive a Chrome browser through the [Claude in Chrome extension](https://code.claude.com/docs/en/chrome), including [1Password for Claude](/gateway/1password#browser-sign-in-with-1password-for-claude) credential autofill. The bundled backend does not enable it. Register a [CLI backend plugin](/plugins/cli-backend-plugins) that appends `--chrome` to the launch args of a `claude-stream-json`-dialect backend. OpenClaw preserves a configured `--chrome` on normal runs and always forces `--no-chrome` on runs with a restricted tool policy, such as side questions. OpenClaw's exec policy does not gate the browser tools; use a `before_tool_call` plugin to restrict them. The Chrome window, the extension, and any 1Password approval prompts live on the Gateway host. Someone must be at that machine to approve credential use.

The backend maps OpenClaw `/think` levels to Claude Code's native `--effort` flag: `minimal`/`low` -> `low`, `medium` -> `medium`, and `high`/`xhigh`/`max` pass through directly. For models that allow fixed thinking budgets, it also launches Claude Code with `MAX_THINKING_TOKENS`: `off=0`, `minimal=1024`, `low=2048`, `medium=8192`, `high`/`xhigh=16384`, and `max=32768`. Positive fixed budgets disable adaptive thinking. Claude Code decides per model whether those budgets apply; models that only support adaptive thinking ignore them and use `--effort`. When fast mode is on, the backend also passes `--fast-mode on`; Claude Code ignores it for models without fast mode. `adaptive` removes configured effort flags and fixed-budget environment overrides, so Claude Code resolves effective thinking from its own environment, settings, and model defaults. Other CLI backends need their owning plugin to map the selected level before `/think` affects the spawned CLI.

对于本机登录，请登录网关主机上的 Claude Code：

```bash
claude auth login
claude auth status --text
openclaw models auth login --provider anthropic --method cli --set-default
```

普通代理轮流也可以使用保存的订阅令牌，而无需本机登录：

```bash
openclaw models auth paste-token --provider anthropic
```

A native login alone is unidentified for saved-history recovery: OpenClaw sees no account identity for it, and `--method cli` saves no auth profile. A chat that only ever runs on it still recovers its saved history in a fresh Claude session. If another identified account ran the chat first, OpenClaw logs `cli session history refused across auth boundary: reason=auth-unknown` and the new session receives only the metadata notice about earlier messages. Native resume of the same Claude session is unaffected. See [History account boundaries](#history-account-boundaries).

`auth-unknown` describes saved-history recovery, not a failed native login or a tool denial.

Native login makes the Claude CLI route available; it does not supply an Anthropic HTTP API key. If an HTTP caller selects that login, OpenClaw refuses the request before sending its discovery marker and reports that native authentication belongs to the `claude-cli` runtime. Select that runtime or configure an API credential for HTTP access.

New sessions select saved subscription credentials through the configured account
order and forward them to the CLI through a protected file descriptor. Existing
sessions keep their account until you select another or remove its saved profile.
Saved accounts are checked again before starting a CLI process and sending its first input.
If the account was removed during preparation, the reply and saved history explain that the turn was not submitted. Select a connected account or sign in again under **Models**, then retry. Group replies omit account identifiers; personal account storage identifiers are never included in this notice.
Explicit account selections and empty account orders remain authoritative. API keys saved
for the `anthropic` provider require an explicit selection; they do not replace
native subscription login automatically.

Model catalog readiness honors the effective primary model's `@profile` pin,
including inherited defaults and agent overrides. An explicit session account or
personal provider default takes precedence. The pin applies only to that primary;
other models retain their own account selection. An invalid pin remains unavailable
even when native Claude login is ready.

新的插件完成，包括记忆梦想，使用相同的帐户顺序。所请求模型的明确配置文件保持权威；空帐户订单保留本机 Claude 登录。

Docker 安装需要 Claude Code 和持久容器主目录中所选的凭据，而不仅仅是在主机上。请参阅 Docker](/install/docker#claude-cli-backend-in-docker) 中的 [Claude CLI 后端。

网关服务必须解析 `PATH` 上的 `claude`。对于非标准路径，请注册一个小型包装后端插件。

## <a id="sessions"></a> 会话

- 如果CLI支持会话，请使用`{sessionId}`占位符设置`sessionArgs`（例如`["--session-id", "{sessionId}"]`）。
- 如果 CLI 使用带有不同标志的恢复子命令，请设置 `resumeArgs`（恢复时替换 `args`），并可选择为非 JSON 恢复设置 `resumeOutput`。
- `sessionMode`:
  - `always`：始终发送会话 ID（如果未存储，则发送新的 UUID）。
  - `existing`：如果之前存储过会话 ID，则仅发送会话 ID。
  - `none`：从不发送会话 ID。
- `claude-cli` 默认为 `liveSession: "claude-stdio"`、`output: "jsonl"` 和 `input: "stdin"`。拥有的 Anthropic 插件使一个 Claude Code 子进程保持温暖，以便通过其直接 CLI 传输兼容连续代理轮流。如果网关重新启动或空闲进程退出，OpenClaw 将从存储的 Claude 会话 ID 恢复。在恢复之前，将根据可读的项目记录来验证存储的会话 ID。丢失的转录本会清除绑定（记录为 `reason=transcript-missing`），而不是在 `--resume` 下默默地启动新会话。
- Forking a session (Control UI "Fork conversation", `sessions.create` with `fork: true`, `sessions_spawn` with `context: "fork"`) branches the stored CLI session with the transcript. The child's first turn (including `/compact` before a regular message) resumes the parent's native session with the backend's fork flag (`--fork-session` for `claude-cli`), pinned to the parent's last recorded checkpoint, then keeps the new native id. If the Gateway stops before that id is saved, the next compatible child turn forks from the same checkpoint instead of writing to the parent's native session. The copied binding is validated like any other before it is resumed, so a changed auth profile or environment starts the child fresh instead. If a Claude fork selects a different account, manual compaction does not run on either account. Send a regular message in the fork to start its own native session, then run `/compact` again. After a manual Claude Code compaction, a new fork starts from the compacted summary when Claude reports its checkpoint. If the fork has only that summary, Claude can skip another compaction because there are not enough messages. The next message continues in the child. The parent's binding is unchanged by the fork. Backends without fork and checkpoint-resume support, or bindings without a recorded checkpoint, start a fresh native session in the child. Per-message forks from the chat pane start a fresh CLI session because they cut the transcript at an earlier point.
- 停止或超时恢复的轮次会保留其现有的本机会话，包括当它已经通过网关工具发送进度消息时。下一轮可以恢复该历史记录，而无需重播中断的请求。提供商报告的过期会话或中止的分叉替换仍然会清除绑定；正常帐户、工作区和工具兼容性检查仍然适用。
- 存储的 CLI 会话是提供商拥有的连续性。默认情况下禁用自动重置。 `/reset` 和明确的日常或闲置 `session.reset` 保单仍然会削减它们。
- Fresh CLI sessions can recover OpenClaw history from the session SQLite database unless another account already ran the session ([History account boundaries](#history-account-boundaries)). Compacted recovery includes the latest summary, retained messages, and subsequent turns on the active branch. A backend can opt in to bounded recovery before compaction with `reseedFromRawTranscriptWhenUncompacted: true`, including after its native session binding is cleared and on every turn of a `sessionMode: "none"` backend. Recovery includes saved tool-result text and error markers. It does not execute past tools. The current user turn is sent once, outside the recovered history.
- Compaction preserves that account boundary only when it covers the entire source transcript. The next fresh CLI turn receives the compacted view once: the summary and retained recent messages, not a second copy of the pre-compaction conversation. Compaction does not make unknown or mixed-account history eligible for recovery.
- Helper 与调用者拥有的内存中记录一起运行，使用该历史记录进行挂钩、有界会话注释和新会话重新播种，包括压缩之前有意义的历史记录。即使运行携带另一个会话的存储标识，空内存也会保持为空。即使引擎请求后台维护，上下文引擎维护也会在助手返回之前重写相同的内存。持久的成绩单保留其后台维护路径。显式拥有的本机 CLI 绑定仍然可以恢复。恢复轮流发送当前提示和有界会话注释，而不重播对话历史记录。

温暖的过程属于对话，包括轮流在频道和 `chat.send` 之间交替的过程。不同的入站帐户或身份验证配置文件会退出先前的进程，并等待清理后再开始替换。账户私人身份批准不影响更换。

当提示内容更改时，兼容的 CLI 会话可以在当前用户提示之前恢复 OpenClaw 上下文注释。聊天历史记录首先匹配导入的 Claude 用户转向完整的本地文本，包括注释的任何文字引用。如果不匹配，它会忽略一个精确的上下文注释进行比较，因此相同的回合会出现一次。即使在生成对话元数据和最近的聊天历史记录之后，排队的系统事件（包括模型切换通知）也会被忽略进行匹配。存储的 OpenClaw 和本机转录文本保持不变。对于不匹配的导入用户轮次，聊天历史记录仅从显示副本中删除生成的简历注释、历史请求者指南和排队的系统事件前缀。历史请求者指导通过其完整生成的前缀进行识别；匹配的规范用户文本和后来引用的指南保持不变。可识别的运行时提示（例如默认心跳、执行完成、重新启动恢复和本机压缩提示）是隐藏的，而不是显示为人工消息。后续内容块中匹配的规范用户转向和引用文本保持不变。本机和 OpenClaw 历史记录共享有界页面和消息锚点查找。历史工作者准备一个临时合并索引，而不修改存储的记录。冷索引扫描有界源页面以保留全局重复数据删除；后续读取仅选择其请求的窗口。当脚本更改或其数据库所有者关闭时，索引将被丢弃。重置归档回退会根据请求重建索引，因为它们的源文件具有与活动数据库不同的修订版本。隐身历史记录使用请求范围的内存索引，并且从不将该索引写入磁盘。无需迁移或更新修复。

Claude CLI and Gemini CLI resume their own conversation histories. OpenClaw therefore
hands the same resumed native session new conversation rows it did not receive:
scheduled results, Talk speech and consult replies, and completion announcements.
One bounded history renderer supplies the newest eight user/assistant records,
with each string capped at 2,000 characters and labeled as quoted history.
Hidden consult instructions remain excluded.

The native binding records the input snapshot and the turn's own transcript identities.
Successful settlement advances this checkpoint, so a later turn does not repeat the
handoff. Results committed while the CLI is running remain eligible for the next turn.
A failed turn or failed binding settlement may repeat the handoff on retry. Existing
bindings without a checkpoint start from their last ordinary backend reply. A missing
anchor after reset or bounded history truncation withholds the handoff.

This handoff applies only to an actual resume of the same native session, including
opaque native logins. It never accompanies a fresh recovery attempt or a fork.
The resumed session already holds this conversation; supplying its newly committed
rows does not grant permission to seed another native session with older history.
Fresh-session seeding, saved notes, and interrupted-input recovery retain the
[history account boundary](#history-account-boundaries). Tool restrictions are unchanged.

### <a id="history-account-boundaries"></a> H历史账户边界

Native session compatibility and permission to replay saved OpenClaw history are separate. Clearing or replacing a native binding does not change which account a session's history belongs to.

Each session records the first identified CLI account that runs it, as a private fingerprint on the session entry. It never stores credential values. An identified account is a resolved static credential (API key or subscription token), a named OAuth account, or, for the bundled Claude CLI running on the Gateway host with no forwarded credential, the native Claude login once the operator opts in with `plugins.entries.anthropic.config.historyRecovery.attestNativeLogin: true`. Identity-less OAuth credentials and other native logins are unidentified.

A fresh CLI session receives the saved history unless the session already recorded a different account:

- No account recorded yet: history replays, including turns written by other runtimes such as Gemini or Codex and turns from an unidentified login. The first identified account is recorded.
- Same account as recorded: history replays.
- A different or unidentified account after one was recorded: that turn runs without saved history, the session is marked mixed, and every later CLI turn in it runs without saved history, including a switch back to the original account. `/new` starts a new session id with no recorded account. A fork copies its parent's history, so it keeps the parent's recorded account or mixed state.

The account is checked once, when the turn is prepared. A token the CLI rotates during the turn applies to the next turn. A plan or token change for the same account does not change the account. Moving the same account between the native login and a forwarded credential changes it. When saved history is withheld, the transcript stays intact and Claude can still read it through `sessions_history` when tool policy allows.

With the `attestNativeLogin` opt-in on, the native login's account is the one Anthropic attests for its credential, not the account record in `.claude.json`. When a turn is prepared, OpenClaw reads the access token the Claude process would use (Keychain first, then `.credentials.json`) from the environment that process receives, including backend, prepared and skill env overrides such as `CLAUDE_CONFIG_DIR`. It sends the token, with a 3 second timeout, only to `https://api.anthropic.com/api/oauth/profile`, the endpoint Claude CLI itself uses. Any failure leaves the login unidentified. OpenClaw never refreshes, writes, logs, or stores the token; it keeps only, in process memory, which account it attested for a keyed hash of each token. While the opt-in is off, history recovery never reads or sends the native token.

Older releases recorded transcript coverage instead of an account. Their `known` records keep their account fingerprint. Their `unknown` records can hide an account switch, so those chats keep refusing saved history until `/new`. No SQLite schema migration or transcript deletion occurs.

Explicit caller-owned in-memory context remains caller-supplied input, not permission to read a durable conversation carrying the same identifiers. Authentication invalidations still refuse its recovery prompt and saved session notes. When automatic recovery is refused, the saved transcript remains intact. A fresh CLI process receives the current request without saved history or notes; the same native resume may also receive the bounded conversation handoff described above.

When the handoff is unavailable, an admitted native Claude resume can still receive the count, time range, and models of intervening messages, plus a `sessions_history` call for the current chat when that tool is available. A fresh native Claude session after an authentication-profile, epoch, or account boundary can receive the same metadata about earlier recorded messages in its existing OpenClaw chat. This notice contains no transcript text or saved notes and does not authorize automatic replay; reading history remains an on-demand tool action subject to the current tool policy.

该通知仅在本机用户轮流中添加前缀。 OpenClaw 保留原始用户文本；本机历史导入将前缀转弯与其现有的本地行相关联，而不是添加重复项。

序列化：`serialize: true` 保持同通道运行有序（大多数 CLI 在一个提供程序通道上进行序列化）。当选定的身份验证身份更改时，OpenClaw 还会删除存储的 CLI 会话重用。当 CLI 公开时，已更改的身份验证配置文件 ID、静态 API 密钥、静态令牌或 OAuth 帐户身份均有效。 OAuth 单独的访问和刷新令牌轮换不会中断会话。如果 CLI 没有稳定的 OAuth 帐户 ID，则 OpenClaw 允许该 CLI 强制执行其自己的恢复权限。

When the resolved MCP tool names change, OpenClaw starts a fresh native CLI session
and logs `cli session reset: provider=<backend> reason=prompt-tools`. This refreshes
the CLI's cached tool catalog; resending prompt text alone cannot refresh it.
Tools that follow the calling client (`screen`, `show_widget`, `suggest_task`,
`dismiss_task`) do not count: subagent-completion and channel turns drop them, and
resetting on each change would discard the session's context. Their change still
alters the system prompt, so a warm process restarts and the resumed CLI lists the
current tools.
The OpenClaw chat remains intact, and saved-history recovery follows the
[history account boundaries](#history-account-boundaries) above. System-prompt-only
changes continue to reuse the native session when the backend can resend the prompt.

## <a id="fallback-prelude-from-claude-cli-sessions"></a> claude-cli 会话中的回退前导

`claude-cli` 尝试可以故障转移到 [`agents.defaults.model.fallbacks`](/concepts/model-failover) 中的非 CLI 候选者。然后，OpenClaw 使用从 Claude Code 的本地 JSONL 转录本中获取的上下文前奏来播种下一次尝试。该转录本位于 `~/.claude/projects/` 下，按工作区键入。这提供了 CLI- 拥有的上下文，该上下文可能不存在于 OpenClaw 的 SQLite 会话记录中。

- 该前导优先使用最新的 `/compact` 摘要或 `compact_boundary` 标记，然后再附加边界之后最近的对话轮次，直到达到字符预算。边界之前的轮次会被丢弃，因为摘要已经代表了它们。
- 工具块合并为紧凑的`(tool call: name)`和`(tool result: …)`提示，以保持即时预算的真实性。过大的摘要被截断并标记为 `(truncated)`。
- 同提供方的 `claude-cli` 到 `claude-cli` 回退依赖 Claude 自身的 `--resume`，并会跳过前导。
- 该种子会复用现有的 Claude 会话文件路径校验，因此无法读取任意路径。
- A turn that called a tool and then exceeded the stream output limit (`CLI JSONL output exceeded …`) does not fall back. Another model would run the user message again and repeat the completed tool calls, so the run fails with that error instead.

## <a id="images"></a> 图片

插件作者通过 `imageArg` 声明图片路径支持：

```json5
imageArg: "--image",
imageMode: "repeat"
```

OpenClaw 将 Base64 图像写入临时文件。如果设置了 `imageArg`，这些路径将作为 CLI 参数传递。如果没有，OpenClaw 会将文件路径附加到提示符中（路径注入），这适用于从普通路径自动加载本地文件的 CLI。

Images come from the current turn's attachments and explicit image references, including reply-to media supplied by the channel. Image paths in injected conversation history or runtime context do not become new attachments on later text-only turns. Starting a new session with `/new` still clears the native conversation binding.

## <a id="inputs-and-outputs"></a> 输入和输出

- `output: "text"`（默认）将 stdout 视为最终响应。
- `output: "json"` 尝试解析 JSON 并提取文本和会话 ID。
- `output: "jsonl"` 解析 JSONL 流，并提取最终代理消息以及（如有）会话标识符。
- 对于 Gemini CLI JSON 输出，当 `usage` 丢失或为空时，OpenClaw 读取来自 `response` 的回复文本和 `stats` 的用法。捆绑的 Gemini CLI 适配器使用 `stream-json`。

双引号横幅文本内的 JSON 示例不被视为响应或错误记录。对于 JSONL，横幅扫描在每行上都重新开始。

Claude streaming limits count what the parser keeps: text, thinking, and
tool-input payloads, assistant content blocks, block headers, and tool ids. Frames
whose content the parser discards (tool-result payloads, message and request
metadata, block and message stops, thinking signatures and progress ticks) pay a
fixed allowance each, so the 8 MiB output limit also bounds how many frames a turn
can stream. Mixed user records still count in full. Forwarded subagent assistant
messages and tool-result messages that the parser discards are charged a fixed
allowance for their parent progress id. Child attribution alone does not earn
that discount: retained stream-event text still counts toward the same 8 MiB
output limit. The 20,000-frame limit counts only frames that leave more than
1 KiB of their raw line uncharged, such as large tool results. Single-line limits
remain active.

输入模式：

- `input: "arg"`（默认）将提示作为最后一个 CLI 参数传递。
- `input: "stdin"` 通过 stdin 发送提示。
- 如果提示非常长，并且设置了 `maxPromptArgChars`，则会改用 stdin。

## <a id="plugin-owned-defaults"></a> 插件的所有默认值

CLI 后端默认值是插件接口的一部分：

- 插件通过 `api.registerCliBackend(...)` 注册这些默认值。
- 后端 `id` 会成为模型引用中的提供商前缀。
- 命令、argv、环境、解析器、会话和 watchdog 行为均保留在插件代码中。
- 特定于后端的规范化仍由插件通过可选的 `normalizeConfig` 钩子负责。

Anthropic 拥有 `claude-cli`，Google 拥有 `google-gemini-cli`。 OpenAI Codex 代理通过 `openai/*` 运行使用 Codex 应用程序服务器工具。没有捆绑的 `codex-cli` 后端。

内置的 Anthropic 插件为 `claude-cli` 注册：

| 键                   | 值                                                                                                                                                                                                         |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `command`             | `claude`                                                                                                                                                                                                               |
| `args`                | `-p --output-format stream-json --include-partial-messages --verbose --setting-sources user --allowedTools mcp__openclaw__* --disallowedTools ScheduleWakeup,CronCreate,CronList,Bash(run_in_background:true),Monitor` |
| `output`              | `jsonl`                                                                                                                                                                                                                |
| `input`               | `stdin`                                                                                                                                                                                                                |
| `modelArg`            | `--model`                                                                                                                                                                                                              |
| `sessionArgs`         | `["--session-id", "{sessionId}"]`                                                                                                                                                                                      |
| `sessionMode`         | `always`                                                                                                                                                                                                               |
| 代理运行时         | 将 stdio 直接传输到温暖的会话范围 Claude Code 子进程                                                                                                                                       |
| `imageArg`            | `@`                                                                                                                                                                                                                    |
| `imagePathScope`      | `workspace`                                                                                                                                                                                                            |
| `systemPromptFileArg` | `--append-system-prompt-file`                                                                                                                                                                                          |
| `systemPromptMode`    | `append`                                                                                                                                                                                                               |

在 Claude Code 2.1.98 或更新版本上，捆绑后端在第一次执行 CLI 时进行有界版本检查后添加 `--exclude-dynamic-system-prompt-sections`。并发执行共享检查。 API 目录发现不会启动它。较旧的、未知的或失败的检查保留已建立的 argv。

内置的 Google 插件为 `google-gemini-cli` 注册：

| 键                       | 值                                                                                  |
| ------------------------- | -------------------------------------------------------------------------------------- |
| `command`                 | `gemini`                                                                               |
| `args`                    | `--skip-trust --approval-mode auto_edit --output-format stream-json --prompt {prompt}` |
| `resumeArgs`              | 相同，但加上 `--resume {sessionId}`                                                      |
| `output` / `resumeOutput` | `jsonl`                                                                                |
| `jsonlDialect`            | `gemini-stream-json`                                                                   |
| `imageArg`                | `@`                                                                                    |
| `imagePathScope`          | `workspace`                                                                            |
| `modelArg`                | `--model`                                                                              |
| `sessionMode`             | `existing`                                                                             |
| `sessionIdFields`         | `["session_id", "sessionId"]`                                                          |

Prerequisites: the local Gemini CLI must be installed and on `PATH` as `gemini`
(`brew install gemini-cli` or `npm install -g @google/gemini-cli`), and the
selected model must have a supported Gemini API key profile. Existing
valid legacy Gemini CLI OAuth profiles remain runtime-compatible, but OpenClaw
does not create or repair them.

Gemini CLI 输出说明：

- 默认的 `stream-json` 解析器会读取 assistant `message` 事件、工具事件、最终 `result` 使用量以及致命的 Gemini 错误事件。
- 当 `usage` 不存在或为空时，Usage 回落到 `stats`。 `stats.cached` 标准化为 OpenClaw `cacheRead`，如果 `stats.input` 缺失，则输入令牌源自 `stats.input_tokens - stats.cached`。

<a id="text-transform-overlays" />

## Backend text transforms

Declare bidirectional `textTransforms` on the CLI backend that owns the compatibility rewrite:

```typescript
api.registerCliBackend({
  id: "my-cli",
  config: { command: "my-cli" },
  textTransforms: {
    input: [{ from: /red basket/g, to: "blue basket" }],
    output: [{ from: /blue basket/g, to: "red basket" }],
  },
});
```

These transforms apply only to this backend. The removed global
`api.registerTextTransforms(...)` overlay has no equivalent replacement.
Provider plugins can declare their own `textTransforms` on `registerProvider`.

`input` 重写传递给 CLI 的系统提示符和用户提示符。在 OpenClaw 处理其自己的控制标记和通道传递之前，`output` 重写流式助理文本并解析最终文本。对于提供程序支持的模型调用，它还会在流修复之后和工具执行之前恢复结构化工具调用参数内的字符串值。原始提供者 JSON 片段保持不变。消费者应该使用结构化的部分、最终或结果有效负载。

对于发出特定于提供程序的 JSONL 事件的 CLI，请在该后端的配置上设置 `jsonlDialect`：`claude-stream-json` 用于 Claude Code- 兼容流，`gemini-stream-json` 用于 Gemini CLI `stream-json` 事件。声明`claude-stream-json`是一个合约：后端的`result`记录携带Claude Code的终端语义，包括`terminal_reason`。无回复的 `result` 可以携带 `terminal_reason`，表示 CLI 在工作可能已运行后有意结束开启。这些原因是 `hook_stopped`、`stop_hook_prevented`、`aborted_tools`、`aborted_streaming`、`budget_exhausted` 和 `max_turns`。 OpenClaw 将其视为记录的转弯停止。它向用户报告原因，并且不会在后备模型上重放回合，因为后端的工具操作可能已经运行。

## <a id="native-compaction-ownership"></a> 原生压缩所有权

一些 CLI 后端运行一个压缩其自己的转录本的代理。 OpenClaw 不得针对它们运行其防护摘要程序。这样做会对抗后端自身的压缩，并且可能导致转弯失败。

`claude-cli` has no harness endpoint (Claude Code compacts internally), so it declares `ownsNativeCompaction: true`. Automatic OpenClaw compaction defers to Claude Code, while an explicit `/compact` resumes the bound Claude Code session and sends its native `/compact` command. OpenClaw passes the run's effective context budget through Claude Code's documented [`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://code.claude.com/docs/en/env-vars), keeping native auto-compaction aligned with configured Anthropic `contextTokens` limits. Each Claude Code `compact_boundary` record ends one native compaction: it advances the session's `compactionCount` (shown as Compactions in `/status`), and the `compaction` agent event's `end` phase carries its `trigger` (`auto` or `manual`) plus `tokensBefore` and `tokensAfter`. A manual `/compact` reply reports the same sizes. Native-harness sessions such as Codex keep routing to their harness compaction endpoint instead.

Manual `/compact` omits policy-derived bypass permissions so root-run Gateways can compact. Explicit `--permission-mode` arguments are preserved; ordinary turns continue to follow the configured OpenClaw exec policy.

`google-gemini-cli`还拥有自动压缩功能，并保留其压缩会话以进行恢复。 OpenClaw 遵循 Gemini CLI，而不是运行第二个摘要生成器。此后端不支持显式 `/compact`，因为它未声明手动压缩功能。

```typescript
api.registerCliBackend({
  id: "my-cli",
  ownsNativeCompaction: true,
  manualCompaction: {
    buildPrompt: (instructions) => (instructions ? `/compact ${instructions}` : "/compact"),
    input: "arg",
    validateOutput: (rawOutput) =>
      rawOutput.includes('"type":"compaction_complete"')
        ? { ok: true }
        : { ok: false, reason: "CLI did not confirm compaction." },
  },
  // ...
});
```

仅为真正拥有压缩的后端声明 `ownsNativeCompaction`。它必须可靠地将自己的转录本绑定到上下文窗口附近，并保留可恢复的会话，例如 `--resume` 或 `--session-id`。否则，推迟的会话可能会超出预算。

仅当其命令将恢复的会话压缩到位时才添加原子 `manualCompaction` 功能。它的 `input` 选择后端命令实际识别的传输，而 `validateOutput` 必须要求后端肯定确认，而不是将零退出视为成功。 OpenClaw 将其作为内部控制操作运行：它不是作为用户轮次编写的，并且不运行代理或上下文引擎轮次挂钩。

## <a id="bundle-mcp-overlays"></a> Bundle MCP 覆盖层

CLI 后端不会直接接收 OpenClaw 工具调用，但后端可以通过 `bundleMcp: true` 选择启用生成的 MCP 配置覆盖层。当前捆绑行为如下：

- `claude-cli`：生成严格的 MCP 配置文件。
- `google-gemini-cli`：生成 Gemini 系统设置文件。

If Claude Code reports the `openclaw` MCP server as not connected during startup,
OpenClaw fails the current CLI turn and retires that process. A later turn starts
a fresh process instead of reusing one without the Gateway tools. Failed optional
MCP servers do not trigger this check.

启用 bundle MCP 后，OpenClaw 会：

- 生成环回 HTTP MCP 服务器，该服务器向 CLI 进程公开网关工具，并使用仅针对当前执行尝试有效的每次运行上下文授予 （`OPENCLAW_MCP_TOKEN`） 进行身份验证
- 绑定工具访问网关选择的会话、帐户和通道上下文，而不是信任子进程标头
- 为当前工作区启用捆绑 MCP 服务器，并将它们与任何现有后端 MCP 配置或设置形状合并
- 使用所属插件中的后端所有集成模式重写启动配置。

The tool catalog cache has a 30-second elapsed-time lifetime; wall-clock
corrections do not shorten or extend it. Cached catalogs do not bypass current
grant, session, or tool-access checks.

环回桥在工具响应或通知流空闲时发送保活字节，因此 HTTP 空闲超时不会中断长时间运行的工具。这些字节不是工具结果或代理进度；客户端请求截止时间和当前模型尝试的超时仍然适用。

每个环回响应都使用 `Connection: close`，因此客户端无法重用池化套接字，因为服务器会在空闲超时后将其关闭。仅当响应结束时连接才会关闭；长时间运行的工具响应和 SSE 通知流保持打开状态，直到完成或关闭。后面的每个请求都会打开一个新的环回 TCP 连接。

The shared listener remains available after the turn that first started it completes.
Later calls use their own run's permissions and caller liveness, without retaining
the starting turn's transcript read fence or request scope.
If the listener closes unexpectedly, its grants are retired and the next CLI run
starts a replacement. A warning records the closure in the Gateway log.
The listener retains the Gateway's process broker and database-reader lifecycle.
After plugin replacement, new CLI turns resolve bridge tools against the current
plugin generation without restarting the listener. Retired plugin instances remain
unavailable, and each turn still needs its own active context grant.

通过网关的 MCP 桥接器，通道源 CLI 轮流可以使用 `message` 工具进行允许的读取和相同对话操作，包括反应。网桥保留已承认的发件人、帐户和对话；通道访问和写入权限仍然适用。该权限随着轮次或取消而结束，包括当热 CLI 进程被重用于稍后的轮次时。

Automations created through the bridge without a finite `toolsAllow` list follow the
owner session's tool policy at run time. A finite list is capped to the bridge's final
permitted tools and supported native capabilities. When a run retains native `Bash` for `exec`,
the saved automation retains its Gateway host target, including with an explicit
`toolsAllow: ["exec"]` cap. Current account, tool, sandbox, and approval restrictions
still apply; capturing the target does not grant broader execution permission.
Exec calls that request another host or a node fail with an error naming the
Gateway pin before the command runs. Calls without an explicit target keep using
the pin. To change a scheduled job's target, an operator can set an explicit tool
list with `openclaw cron edit <id> --tools exec`; this replaces the job's tool list
and clears the captured pin, while current exec policy still applies.

保留其本机 shell 的后端还可以接收仅节点 `exec` 工具，仅在策略允许且连接的节点通告 `system.run` 时才提供。离线配对的设备和仅限批准的电话不支持远程执行。配置的节点绑定必须标识合格的节点。它永远不会重定向到另一个设备。当连接多个符合条件的节点时，明确选择一个。当策略允许本地执行时，本地 Claude MCP 轮转使用托管 `exec`，或者后端保留时使用本机 shell。

Local bundled `claude-cli` turns serve configured MCP servers through the
Gateway's existing bridge as `<server>__<tool>` tools. This includes local turns
with effective `tools.exec.host: "node"`: Claude does not spawn another copy of
each configured server. Without an exact or restricted tool selection, that mode
keeps native Bash on the Gateway host, Claude's native tools, user settings, and
native permission handling. The separate bridge `exec` capability still targets
the selected node. Changing the configured MCP surface starts one fresh Claude
session for an affected existing conversation; OpenClaw history is preserved.

When another backend passes configured MCP servers to its harness natively,
`tools.allow` and `tools.deny` also constrain those servers.
OpenClaw lists each server through its session-scoped runtime, assigns the same
provider-safe `<safe-server>__<safe-tool>` identities used by embedded tools,
and applies the complete layered policy before process spawn or Codex
`thread/start`/`thread/resume`. It then projects exact raw names into each
backend's enforcement contract: Claude receives server omission plus bare
`--disallowedTools` entries, Codex receives `enabled_tools` and
`disabled_tools`, and Gemini receives `includeTools` and `excludeTools`.
Configured server filters and session overrides remain additional
restrictions. These backend fields are generated implementation details. Keep
operator policy in OpenClaw configuration.

例如，`agents.entries.research.tools.allow: ["docs__read_docs"]` 仅公开安全 `docs` 命名空间中的该工具，而 `deny: ["docs__delete_*"]` 则删除匹配的同级工具。空交集会忽略受影响的 MCP 服务器。无法建立限制性目录的服务器也会被忽略并报告，而不是未经过滤地通过。

受限运行（例如使用 `toolsAllow` 的 cron 作业）需要精确的后端拥有的转换。捆绑的 `claude-cli` 后端禁用 Claude 的本机工具以及用户、项目和本地自定义，包括挂钩、插件、代理、技能和 `CLAUDE.md`。然后，它通过授权范围的 MCP 服务器公开每个允许的 OpenClaw 工具。这将文件系统、进程、执行、批准和沙箱策略保留在 OpenClaw 内部，而不是将权限扩大到 Claude 的本机工具或自定义进程。相同的 MCP 列表在 Claude 生成的配置中强制执行，并由网关在工具列表和执行时再次执行。在授予授权之前，核心会拒绝在原始允许列表之外命名任何 MCP 权限的后端翻译。没有精确翻译的后端仍然拒绝运行。

如果没有启用 MCP 服务器，当后端选择捆绑 MCP 时，OpenClaw 仍然会注入严格的配置，因此后台运行保持隔离。

Session-scoped bundled MCP runtimes stay alive between turns. Idle TTL eviction is
opt-in: `mcp.sessionIdleTtlMs` unset or `0` keeps the session lifetime unless
capacity eviction or explicit cleanup retires the runtime. A positive value enables
idle TTL eviction. Detached one-shot runs without a surviving runtime session
retire their MCP runtimes at run end; a retained transcript alone does not extend
that lifetime. See [MCP configuration](/gateway/config-extensions#mcp) for cleanup
triggers, capacity limits, and idle-sweep behavior.

A fresh CLI session must wait for its predecessor's cleanup. If cleanup fails or
exceeds its deadline, the run waiting for it fails with the cleanup error. The
next run starts a new process; check `openclaw logs` and the backend's remaining
processes if the error repeats.
Command output and process exit alone do not confirm that descendants stopped.

For `claude-cli`, the installed Claude Code process reads and refreshes its own native
login. By default, OpenClaw uses a non-secret route marker rather than copying its tokens.
Explicit OpenClaw-managed API-key and token profiles continue to use the
protected, per-invocation credential-forwarding CLI path.

### Separate Claude configuration

Set `CLAUDE_CONFIG_DIR` in the Gateway's environment to give its local `claude-cli`
runs a dedicated Claude configuration directory. OpenClaw passes this variable
through to the installed `claude` process. Use absolute paths and restart the
Gateway after changing its environment.

For a separate login, run these commands as the Gateway's OS user, then set the
same `CLAUDE_CONFIG_DIR` on the Gateway:

```bash
CLAUDE_CONFIG_DIR=/home/me/.openclaw/claude-home claude auth login
CLAUDE_CONFIG_DIR=/home/me/.openclaw/claude-home claude auth status --text
```

On Linux and Windows, you can instead keep the existing file-backed login while
using separate settings. Set `CLAUDE_SECURESTORAGE_CONFIG_DIR` to the directory
containing the existing `.credentials.json` file (usually `~/.claude`). For example,
in `openclaw.json` on Linux:

```json5
{
  env: {
    vars: {
      CLAUDE_CONFIG_DIR: "/home/me/.openclaw/claude-home",
      CLAUDE_SECURESTORAGE_CONFIG_DIR: "/home/me/.claude",
    },
  },
}
```

On macOS, a nonempty secure-storage directory selects a directory-specific
Keychain entry; it does not reuse the default login. Set only `CLAUDE_CONFIG_DIR`
and log in for that directory. An empty `env.vars` value is ignored by OpenClaw,
so it cannot select the default Keychain entry through this config example.

When the credential directory differs from the configuration directory,
OpenClaw cannot attest the native login's account for
[automatic history recovery](/gateway/cli-backends#history-account-boundaries),
even with `historyRecovery.attestNativeLogin` enabled. Native Claude resume remains available.

## <a id="reseed-history-cap"></a> 重设历史上限

新的 CLI 会话可以从先前的 OpenClaw 转录本中播种，例如在 `session_expired` 重试之后。然后，渲染的 `<conversation_history>` 块被限制，以防止重新播种提示无限制地增长。默认值为 12,288 个字符（约 3,000 个标记）。

Claude CLI 后端通过解析的 Claude 上下文窗口来缩放此上限。更大的上下文窗口会获得更大的先验历史切片，直到固定的上限。其他 CLI 后端保留保守的默认值。此上限仅管理重新播种提示的先前历史块。

## <a id="limitations"></a> 限制

- OpenClaw 不会将工具调用注入到 CLI 后端协议中。后端仅在选择 `bundleMcp: true` 时才能看到网关工具。
- 流式传输取决于后端：某些后端以 JSONL 形式进行流式传输，其他后端则会缓冲内容直到退出。
- 结构化输出取决于 CLI 自身的 JSON 格式。

## <a id="troubleshooting"></a> 故障排查

If JSONL output exceeds the parser's turn, line-size, or line-count limit, OpenClaw
stops the local CLI turn and reports the output-limit error. Further CLI work is
interrupted because OpenClaw can no longer observe its results. An established
Claude session binding is kept so the next turn can resume it.

一旦最终的 CLI 回复提交到 OpenClaw 转录本，以后的清理、连续性或授权失败将被记录为警告，并且不会将已完成的运行转变为失败的请求。最终回复提交之前的失败仍然会导致运行失败；中断或暂停的回复不是完整的答案。

当本地 Claude Code 子进程失败时，其运行错误包括有限的、经过编辑的 stderr 诊断（如果可用）。检查运行错误或 `openclaw logs` 是否存在底层启动、权限或运行时故障。成功的转向不会将 stderr 转发到日志中。每个实时进程都有自己的诊断缓冲区。由于 stderr 没有轮次标识符，因此热进程的失败可能包括较早的轮次。该错误将输出标记为进程范围的输出，而不是将其归因于失败的回合。过大的不完整行被省略，因此截断不会暴露凭证片段。本机标准输出和 MCP 输入不包含在这些诊断中。 Stderr 只是补充显示文本。它不会更改本机错误的重试、身份验证、超时或后备分类。

在 macOS 和 Linux 上，当子进程在正常关闭期间退出时，损坏的输入管道会保留进程的退出错误。如果 OpenClaw 必须终止子进程，则原始管道错误仍然是失败；取消保留其自身的原因。

| 症状               | 修复                                                                                            |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| 找不到 CLI         | 将 CLI 放在网关服务的 `PATH` 上，或者更新所属插件的注册命令。 |
| 模型名称错误      | 更新插件的 `modelAliases` 映射。                                                    |
| 会话无法保持连续性 | 检查插件的 `sessionArgs` 和 `sessionMode`。                                            |
| 图片被忽略        | 检查插件的 `imageArg` 以及 CLI 对文件路径的支持情况。                                 |

## <a id="related"></a> 相关内容

- [Gateway 运行手册](/gateway)
- [本地模型](/gateway/local-models)
- [思维水平](/tools/thinking) — 推理预算如何映射到 CLI 后端
