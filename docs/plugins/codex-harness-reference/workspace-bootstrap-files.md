---
summary: "哪些工作区引导文件到达 Codex 转，以及它们是如何携带的"
read_when:
  - "您需要知道AGENTS.md如何到达Codex"
  - "您正在 Codex 轮次中调试角色或内存上下文"
  - "您达到了准备好的上下文大小限制"
title: "Codex 工作区引导文件"
sidebarTitle: "工作区引导文件"
---

`AGENTS.md`、角色、技能和记忆文件如何到达本机 Codex 回合。 [Codex harness参考 ](/plugins/codex-harness-reference) 的一部分； [ 每个部分移动的位置](/plugins/codex-harness-reference#where-each-section-moved) 列出每个部分。

## <a id="workspace-bootstrap-files"></a> 工作区引导文件

Ordinary threads replace Codex's model prompt with OpenClaw's own policy through
`thread/start.baseInstructions`, the same execution, tool-call, care, control, and
documentation sections the regular engine renders, plus a short Codex runtime
section covering its channels, steering, compaction, and native tools. The text
renders from thread-stable facts only, so turn, channel, workspace, and skill
facts keep their existing carriers below. A changed base prompt reaches an
existing thread on its next cold resume; restricted threads rotate instead, and
incognito threads reject the change like any other generic policy change.
Side-question forks carry the parent's current base, so they match a parent
whose base changed on a cold resume. When Codex configuration sets
`model_instructions_file` or `instructions` (for example in `~/.codex/config.toml`
with `appServer.homeScope: "user"`), that operator policy stays the base and
OpenClaw sends its policy at the start of the developer instructions instead.
Ring-zero threads keep empty base instructions, and app-server tool declarations
are unchanged. Supervised threads, including canonical forks, have no outer
OpenClaw runtime plan, so their provider guidance resolves from the thread's
native provider and model. Their authentication and routing stay native.

完整的通用开发人员策略（包括 `before_prompt_build.systemPrompt` 替换）仍然保留用于压缩和本机子继承的本机会话配置。普通的持久冷或更改配置恢复需要不间断的应用程序服务器客户端，并在 OpenClaw 注入完整的当前策略之前观察本机卸载。 OpenClaw 必须是本机对话的唯一生命周期所有者，包括其应用程序服务器远程运行时。可以在切换期间重新加载相同对话的独立客户端不在本合同范围内；观察卸载不会针对竞争简历保留对话。本地和远程传输通过取消订阅和恢复使用相同的会话 ID。仅在 `thread/resume` 上发送 `developerInstructions` 不会刷新库存 Codex 上的模型可见策略。显式 `systemPrompt: ""` 发送撤回，而不是回退到旧指令。

A `systemPrompt` replacement, including an empty one, replaces the base instructions
too, as the replacement replaces the whole prompt on the default engine. OpenClaw sends
an empty base and does not move its policy into the developer instructions, so the
replacement is the only OpenClaw-supplied policy. An existing thread keeps its ID and
history: the changed base takes the cold-resume path, which settles and unloads the
thread before `thread/resume` replaces its saved base in place. Every cold resume sends
the intended base. When Codex configuration authors `model_instructions_file` or
`instructions`, that operator base stays.

普通的隐身转向可以重用未更改的通用策略，但更改或清空的策略将被拒绝，而不发送另一个本机转向或丢弃实时对话。父本地模型请求指令仍然是一个单独的表面。请参阅 [Hook 边界 ](/plugins/codex-harness-runtime#hook-boundaries) 进行恢复。

Codex 通常通过本机项目文档发现来处理 `AGENTS.md` 本身。 OpenClaw 不会编写合成的 Codex 项目文档文件，也不依赖于角色文件的 Codex 后备文件名，因为 Codex 后备仅在 `AGENTS.md` 缺失时适用。普通的策略限制轮流没有本机文件系统环境，因此 OpenClaw 而是将有界工作区 `AGENTS.md` 快照作为线程级开发人员指令发送。零环、轻量级、仅消息和工具禁用的内部转弯会抑制该载体。

对于 OpenClaw 工作区奇偶校验，本地工具注释位于 `AGENTS.md` 的 `## Tools` 部分，并且通常使用 Codex 的本机项目文档发现。 Codex harness按照开发人员的指示转发其他引导程序文件：

- `SOUL.md`, `IDENTITY.md`, and workspace-root `USER.md` share a refreshable
  thread developer section on every connection, including managed direct stdio
  app-servers and Desktop executables launched by OpenClaw for Computer Use.
  It stays in the cached native prompt prefix, and native Codex subagents can
  inherit it.
- The compact loaded OpenClaw skills list uses the same thread section.
- The selected memory plugin's prompt builder receives the complete available
  tool set, including deferred plugin tools. Its guidance uses the same
  thread section independently of `MEMORY.md` file routing.
- On managed connections, the private relay adds only parent-only text to each
  model request's instructions: a selected personal `users/<profile-id>/USER.md`
  overlay, cron policy, plugin system context, and per-turn conversation context.
  The relay leaves native base/catalog instructions and history intact, so this
  text is not inherited by native Codex subagents.
- 心跳回合会通过协作模式获得通用的主动性指导。监控 cron 临时内容会追加到心跳提示中，而不是注入为工作区上下文。
- `MEMORY.md` content from the configured agent workspace is not pasted into
  native Codex turn input when memory tools are available for that
  workspace; when it exists, the harness adds a small workspace-memory
  pointer to the same thread section and Codex
  should use `memory_search` or `memory_get` when durable memory is relevant.
  If tools are disabled, memory search is unavailable, or the active
  workspace differs from the agent memory workspace, `MEMORY.md` uses the
  bounded turn input reference path instead.
- `BOOTSTRAP.md`（如果存在）使用相同的匝数输入参考路径。这些引用是在新的本机线程的第一轮、冷恢复（包括网关重新启动）之后、本机压缩之后或它们的渲染内容发生更改时引入的。一旦提交了完整的参考块，在后续的热转中将省略未更改的参考。如果快速拟合丢弃或截断了该块，则稍后会再次引入它。跟踪是进程本地的；参考内容仍然是本机历史中的普通用户输入。

托管中继支持标准 OpenAI 端点上的本机 API-key 和 ChatGPT 帐户，并且还可以与网关拥有的推理以及 `remote-exec` 配合使用。其 HTTP 和 WebSocket 跃点遵循网关的 HTTP（S） 代理和 TLS 配置。本机登录、令牌刷新、后端路由和审批审核者检查仍由本机拥有。它拒绝过大的准备上下文而不是截断它（最大 256 KiB）；模型请求主体和 WebSocket 帧的边界为 32 MiB。当超出这些限制时，减少 bootstrap/skills 预算或附加上下文。中继在转发之前会验证每个本机请求及其当前的父注册。不需要父本地指令的请求保留其本机 JSON 字节，包括 HTTP 上现有的 zstd 压缩。具有父本地指令的请求仍然接收相同的有界指令注入。

桌面可执行文件选择和计算机使用权限保持不变。中继属于直接 stdio 进程 OpenClaw 启动，而不属于桌面应用程序的其他对话。

Custom commands, Desktop proxy attachments, external Unix/WebSocket connections,
non-OpenAI native providers, custom upstream endpoints, unsupported native account
modes, locked upstream configuration, and native `features.respect_system_proxy` profiles
run without the relay and use only the thread developer section below. OpenClaw does not reroute their inference
or change their native account configuration.
Previously embedded persona, conversation text, and explicit task handoffs are
not removed from existing histories or full-history forks.

<a id="skill-catalogs-without-a-managed-relay" />
<a id="skills-persona-and-memory-without-a-managed-relay" />

### Skills, persona, and memory on the thread

On every connection, eligible skills, shared persona (`SOUL.md`, `IDENTITY.md`,
workspace-root `USER.md`), and memory guidance share a refreshable thread developer
section. Model-owned collaboration instructions cannot replace this section, and it
stays in the cached prompt prefix: Codex sends it as a developer input item, and later
requests in the same turn only append to it. Native children can inherit it.
Managed threads created before this layout receive the section once on their next
turn, after the Gateway restart that installs it, through the cold resume below.

Selected personal `users/<profile-id>/USER.md` overlays are excluded from this
section. Thread configuration and history can both be inherited by native
children, so neither is a parent-only carrier. Managed relay connections deliver
the selected personal overlay to the parent only, in request instructions; that
overlay is not cached on models that never cache `instructions`. Connections without
a relay use shared user preferences only, log a warning when a personal overlay is
omitted, and report zero injected characters for it.

A changed or removed section reaches an idle persistent thread through a cold resume,
which sends the complete current developer instructions; they also survive native
compaction. While background work (a running native command or child) protects a
persistent thread, the thread is not cold-resumed for a section change: it receives an
injected developer message holding the complete current section, so the next turn is
not blocked, and the first later turn without protected work cold-resumes it. A live
incognito thread has no resume source and always receives the injected message.
Missing sections are explicitly withdrawn, and earlier history stays unchanged.
Changing other generic policy still cold-resumes an ordinary persistent thread; a live
incognito thread rejects that change.

An injected section (incognito threads, and persistent threads until their protected
work ends) has two limitations. First, automatic compaction can restore the thread's
section from its last start or resume for the immediate continuation before OpenClaw
re-delivers the current section; restoration applies to the following request. On
managed relay connections the relay also sends the current section in request
instructions while it differs from the thread's native copy, so the continuation
still sees it; connections without a relay keep this one-request window. Second, a
fresh native child without inherited history can receive that earlier section
rather than subsequent injected edits. A full-history child can inherit the later
handoff. Standalone compaction invalidates recorded delivery so the next turn
refreshes it, including after a failed restore. These refreshes do not erase older
instructions from history.

Lightweight cron turns omit skills. When such a turn shares a thread with ordinary
turns, that omission withdraws the thread-level catalog until the next ordinary turn.
