---
summary: "OpenClaw 系统提示词包含的内容以及其组装方式"
read_when:
  - "编辑系统提示文本、工具列表或临时部分"
  - "更改工作区引导加载或技能注入行为"
title: "系统提示词"
---

OpenClaw 拥有每次代理运行的系统提示；没有运行时默认提示。运行时适配器可以在应用当前回合上下文和显式刷新时重用会话准备。

组装分为三层：

- `buildAgentSystemPrompt` 根据显式输入渲染提示词。它保持纯渲染器的特性，不直接读取全局配置。
- `buildConfiguredAgentSystemPrompt` 在渲染之前为特定代理应用配置支持的提示旋钮（所有者显示、TTS 提示、模型别名、内存引用模式、子代理委托模式）。
- 运行时适配器（嵌入式、CLI、command/export预览、压缩）收集实时事实（工具、沙箱状态、通道功能、上下文文件、提供者提示贡献）并调用配置的提示外观。

这使得 exported/debug 提示界面与实时运行保持一致，而无需将每个运行时细节转变为一个整体构建器。

Node- 托管 OpenClaw 会话使用与网关本地会话相同的提示和引导程序准备。网关根据会话的现有隐私和工具策略选择代理指令、角色文件、技能、记忆指导和对话上下文。该节点提供自己的工作空间路径、主机、OS、shell 和活动进程事实。将执行移至节点不会将代理切换到通用编码提示或使未选定的节点本地引导文件成为其上下文的一部分。

上下文引擎选择、历史记录准备和回合结算仍归 Gateway 所有。直接后转挂钩在节点的工作区结果被接受之后且其放置声明被释放之前运行。

提供程序插件可以提供缓存感知指导，而无需替换 OpenClaw-owned 提示。提供者运行时可以：

- 替换三个命名核心部分之一：`interaction_style`、`tool_call_style`、`execution_bias`
- 在提示词缓存边界之上注入一个 **稳定前缀**
- 在提示词缓存边界之下注入一个 **动态后缀**

使用提供商拥有的贡献进行特定于模型系列的调整；自 v2026.4.5. 以来，它们一直是推荐路径保留仍受支持的 `before_prompt_build` 挂钩，以实现兼容性或真正的全局提示更改。

内置的 GPT-5- 系列提示贡献 （`resolveGpt5SystemPromptContribution`） 使用此机制：`stablePrefix` 行为契约（执行策略、工具规则、输出契约、完成契约）加上可选的 `interaction_style` 覆盖，以获得更友好的语气。对于 OpenAI-family 路由，`plugins.entries.openai.config.personality` 控制该样式层：`"friendly"` 是默认值，`"on"` 别名 `"friendly"`，`"off"` 仅删除友好覆盖；稳定的行为契约仍然存在。

## <a id="structure"></a> 结构

提示词很紧凑，包含固定部分：

- **Tooling**：结构化工具真相来源提醒以及运行时工具使用指导。当 `progress_card` 启用时（`tools.updatePlan`，默认情况下打开），其自身的描述解释了如何维护一份持久计划和状态注释，最多保留一个步骤 `in_progress`，并跳过不改变图片的例行更新。
- **Execution Bias**: act in-turn on actionable requests, continue until done or blocked, recover from weak tool results, check mutable state live, and verify before finalizing. Explicit skill workflow gates take precedence over this generic bias; user instructions, prior authorization, safety, and tool policy remain authoritative. A requested action with an available tool is authorized: tool policy, sandboxing, and exec approvals gate risk at runtime, so the prompt does not ask the model to pre-refuse, warn, or seek extra permission.
- **Care**: inspect and merge before editing existing config or scheduler files, use or store credentials the user shares as asked, private delivery of short-lived login codes in groups, and a terminal setup route when no control tools are available. For security, permission, or authentication blocks, briefly explain what was blocked and why; offer only verified recovery steps with the exact UI path or configuration key and who can make the change. Prefer scoped access or approval, omit unverified remedies, and never invent settings or bypass restrictions. This shared safety guidance stays outside provider section overrides and is also used by native Codex, Copilot, and Agents API prompts. It does not change permissions or guarantee model behavior.
- **Runtime Context**: common guidance for all providers above the cache boundary; tool-specific instructions stay below it with the current tool capabilities. OpenClaw attaches a separate, typed runtime-context message for the current request. This includes the local date and time zone, compact facts about active exec sessions, active subagents, and media-generation progress, plus advisory approved-executable hints on Windows when `exec` is available. [Runtime context and provider roles](/concepts/context#runtime-context-and-provider-roles) explains the native operator channel, user-role compatibility carriers, and quoted-data boundary. Each current snapshot supersedes older snapshots of the same fact family and scope. An empty snapshot reports no items for its scope and time; it does not prove unqueried work is absent, establish global inactivity, or show whether earlier work ran. Use it without replying to or describing it, keep its internal details private, and continue without waiting for another message.
- **技能**（可用时）：告诉模型如何按需加载技能说明。
- **OpenClaw Control**: inspect config with `gateway` (`config.get` / `config.schema.lookup`) when exposed. The hosting Gateway's runtime-owned tool actions include `update.run`, `restart`, and `update.cleanup`. Cleanup permanently removes eligible rollback copies while serving and supports `dryRun`; restart retains authority through deferral and records a post-restart notice. Other config, channel, plugin, agent, and model/provider changes use `openclaw` delegation under [effective permissions](/gateway/permission-modes#delegated-setup-and-repair). For unsupported supervised maintenance, explain the unavailable capability; do not invent CLI commands or retry a denied operation through exec. See [Automation and SSH](/cli/update#automation-and-ssh).
- **Messaging**：使用 OpenClaw 路由进行连接的通道回复和操作，而不是 shell 或 HTTP 解决方法。这并不禁止用户授权CLI或API进行其他服务的操作，例如发送电子邮件；正常的工具权限和批准仍然适用。
- **工作区**：工作目录（`agents.defaults.workspace`）。
- **Documentation**：本地 docs/source 路径以及何时读取它们。
- **工作区文件（注入）**：说明引导文件已包含在下方。
- **沙箱**（启用时）：沙箱化运行时、沙箱路径、是否可用提升权限的执行。
- **助手输出指令**：紧凑附件、语音消息和回复标签语法。
- **UI 演示**（当演示工具可用时）：紧凑的小部件、仪表板和门户路由；验证实际交付的表面。
- **可折叠详情**（支持时）：教导模型在 `<details>` 披露内容中保留可选的深度，同时让主要回答和必需操作保持可见。
- **Runtime**：主机、OS、节点、模型、存储库根（检测到时）和会话身份（一行）。仅当共享会话有某人值得赞扬时，Git 共同作者预告片才会出现在此处。活动执行会话在运行时上下文载体中传播。推理工作通过提供商控制进行；其 Ultra 编排指导保持在缓存边界以下。使用 `/status` 检查所选工作。
- **推理**：当前可见性级别以及 `/reasoning` 切换提示。

大型稳定内容（**Project Context**、工作区指令、固定执行和提供程序策略以及常见的 **Runtime Context** 指令）保留在内部提示缓存边界之上。当前工具功能和目录（**Tooling**、**Skills**、**Memory Recall**、**Model Aliases**、工具特定运行时指南（**Care**、**Documentation** 和 **Sandbox**）在其下方呈现，旁边还有通道和每转指南。因此，刷新目录或更改授予的工具会使缓存的工作空间前缀字节相同，同时保留完整的当前指令。

其他易失部分包括 **UI 演示**、Control UI 嵌入指南、**Messaging**、**Collapsible Details**、 **语音**、**群聊上下文**、**反应**、**运行时**、**项目内存**事实、通道特定的ACP提示、delegation/orchestration模式和当前提升的级别。日期、时区、执行、子代理和媒体事实也使用后面的运行时上下文载体来保留对话历史记录前缀。边界是内部传输元数据：每个部分仍然是 CLI 后端的系统提示指导。当接受的模式已经携带该运行时详细信息时，工具描述应避免嵌入当前通道名称。

当尝试解决时，工具完成会准备不可变的特定于提供者的模式描述符。热轮会重用这些描述符，而启用的工具、插件清单、provider/model、配置和源模式保持不变。模式所有者通过替换模式对象来发布更改。为每次尝试创建执行回调、取消、挂钩和权限绑定；保留的描述符永远不会授予权限。

动态工具模式重用由其解析的功能和策略输入作为关键的有界的、不可变的变体。更改的操作集、生成策略、自动化模式或通道属性会选择新的变体。无法就地编辑已发布的嵌套架构；需要不同描述符的自定义挂钩必须用自己的副本替换它们。

在受支持的直接 Anthropic API-key 路由和本机 OpenAI 响应路由上，嵌入式会话固定此边界的两侧。刷新的部分在当前用户轮流后作为指令消息附加，保留早期的提示和历史字节。路线或选定的个人资料更改、重置和压缩开始新系列；技能和记忆刷新合同继续提供更新的指导。提示缓存诊断使用一组有界名称来识别更改的部分，而不记录其内容。

媒体任务事实仅包括启用的媒体工具和属于当前请求者的任务。没有记录请求者的恢复任务使用配置的会话所有者；已完成的任务被省略。

工具链还包含长期任务指导：

- 使用 cron 进行未来的后续工作（`check back later`、提醒、重复工作），而不是 `exec` 睡眠循环、`yieldMs` 延迟技巧或重复 `process` 轮询
- 仅对“现在开始并在后台继续”的命令使用 `exec` / `process`
- 当启用自动完成唤醒时，只启动一次命令并依赖推送式唤醒路径
- 使用 `process` 处理运行中命令的日志、状态、输入或干预
- 对于较大的任务，更喜欢 `sessions_spawn` 并遵循其可接受的完成模式：宣布子级返回完成事件；收集器需要明确的结果收集
- 将子完成视为该运行的结束，而不是证明委托用户目标已完成；当范围内的工作仍然存在时，继续持续会话
- 不要为了等待完成而循环轮询 `subagents list` / `sessions_list`

`agents.defaults.subagents.delegationMode`可以加强这一点。如果没有明确设置，OpenClaw 在每个代理的主会话中使用 `"prefer"`，在其他地方使用 `"suggest"`；明确的默认值或每个代理的覆盖总是获胜。 `"prefer"` 添加了专用的 **Delegation** 部分，告诉代理保持响应，使用隐藏的子代理进行内部跑腿工作，并使用可见的侧边栏会话来处理用户将跟踪或返回的工作。这只是提示；工具策略仍然控制 `sessions_spawn` 是否可用。

在 `ultra` 思考级别下，当 `sessions_spawn` 可用时，还会添加一个 **主动的子代理编排** 部分：它告诉模型通过子代理并行化独立的调查、实现和验证工作，将简单或紧密耦合的工作保留在本地，为每个子代理设定有边界的目标，并在回复前综合结果。

`secrets` 工具描述教导元数据优先发现、任务所需的屏蔽请求以及支持的配置字段的返回存储 SecretRefs。设置工具描述通过屏蔽流路由凭证收集。 **Care** 部分告诉代理使用或存储用户根据要求共享的凭据、完成任务，并在最终回复中简要确认如何使用或存储所提供的凭据，而无需重复其值。该承认仍然是事实且不令人担忧。它还将用户请求的登录或配对代码以及验证 URL 从群组对话私下发送给请求用户，然后在没有代码或 URL 的情况下进行群组确认。当 `openclaw` 和 `gateway` 都不可用时，它将通道、提供商和凭证设置定向到终端中的 `openclaw channels add <channel>` 或 `openclaw configure`，其中提示屏蔽机密。根据 Codex 和 Copilot 的可调用控制工具，此凭据指南也会出现在提示中。请参阅 [Secrets](/tools/secrets)。

Native Codex threads use this prompt's thread-stable policy sections as their base
instructions in place of Codex's model prompt. See
[Workspace bootstrap files](/plugins/codex-harness-reference/workspace-bootstrap-files).

UI 演示指南与本机 Codex 开发人员说明共享。它仅包括当前可调用工具，包括延迟工具和代码模式工具；最小提示省略它。工具资格遵循客户端和频道演示者的功能，而不是硬编码的频道列表。 [widget](/tools/show-widget) 可以内联渲染或使用通道演示器；其返回的演示文稿具有权威性。

该紧凑指南将小部件与 [dashboard](/web/dashboards) 布局、[portals](/gateway/portals) 和浏览器选项卡区分开来。缺少创作是会话限制，而不是平台限制。通过 **Control UI 打开门户 → Portals**，而不是裸露的 `publicUrl`；带有令牌的 URL 保持私密。代理必须验证所交付的交互或声明其未经验证。工具描述和链接文档拥有详细的沙箱、权限和服务器设置说明。

风险是在运行时强制执行的，而不是在即时散文中强制执行的。工具策略、执行批准、沙箱和通道白名单决定运行或需要确认的内容；提示告诉代理根据请求的工作采取行动，并让这些门来决定。

网关拥有的提示组件携带与消息文本分开的上下文来源。上下文生成器将运行时指令与对话数据和心跳结果区分开来。在新会话中，模型投影会转义入站文本中提到的内部上下文分隔符，并引用上下文数据，而不更改存储的用户记录。匹配文本永远不会将消息提升到运行时上下文中。这是即时强化，而不是授权边界或针对即时注入的保证。

转录本标题选择此投影：新会话使用版本 4；现有版本 3 会话在重新启动后保留其先前的投影。分支和恢复的历史记录保留源版本，重置边界和现有转录本中的压缩也是如此。采用后保留的历史未受影响； Doctor 使用版本 3 修复了遗留的无标头历史记录。在模型提交之前未知的投影版本将被拒绝。提供者消息角色保持不变，以保持保留思维前缀兼容性。云工作线程在启动前会使用相同的网关拥有的提示投影，并将受信任的运行时上下文单独传递给工作线程，从而添加其执行主机事实。

恢复的房间 CLI 会保留新的线程注释、系统事件和 MCP 应用程序上下文。

在具有本机批准 cards/buttons 的渠道上，提示会告诉代理首先依赖该 UI，并且仅当工具结果表明聊天批准不可用或手动批准是唯一路径时才包含手动 `/approve` 命令。

## <a id="prompt-modes"></a> 提示词模式

OpenClaw 会为子代理渲染更小的系统提示词。运行时会为每次运行设置一个 `promptMode`（不是面向用户的配置）：

- `full`（默认）：所有上述部分。
- `minimal`: used for sub-agents; omits the memory prompt section (bundled as **Memory Recall**), **Model Aliases**, **User Identity**, **Assistant Output Directives**, **Messaging**, **Collapsible Details**, and **Silent Replies**. Tooling, **Care** (including permission-block guidance), **Skills** (when supplied), Workspace, Sandbox, Runtime, and injected context stay available. The current date and time zone still arrive through turn context.
- `none`：仅返回基础身份行。

在 `promptMode=minimal` 下，额外注入的提示词会标记为 **子代理上下文**，而不是 **群聊上下文**。

**Silent Replies** 部分适用于外部消息通道，包括仅消息工具回复；直接消息提示省略它。即使需要答案，仅令牌 `NO_REPLY` 仍会默默地结束外转。该指南解释说，`NO_REPLY` 会丢弃未发送的文本，因此请先发送确认。子代理、私人完成、Control UI 和其他内部会话不会收到静默令牌指导：它们必须返回结果或继续未完成的工作。参见[无声回复](/concepts/messages#silent-replies)。

## <a id="prompt-snapshots"></a> 提示词快照

OpenClaw keeps committed prompt snapshots for the Codex runtime happy path under `test/fixtures/agents/prompt-snapshots/codex-runtime-happy-path/`. They render selected app-server thread/turn params plus a reconstructed model-bound prompt layer stack for Telegram direct, Discord group, and heartbeat turns: OpenClaw base instructions, the Codex happy-path permission developer text, parent-local request instructions, OpenClaw developer instructions, native collaboration-mode instructions, user turn input, and references to dynamic tool specs.

这些快照不是逐字节的原始 OpenAI 请求捕获。 Codex 可以在 OpenClaw 发送线程和转弯参数后添加运行时拥有的工作空间上下文（`AGENTS.md`、环境上下文、内存、app/plugin 指令、内置默认协作模式指令）。

使用 `pnpm prompt:snapshots:gen` 重新生成；使用 `pnpm prompt:snapshots:check` 验证漂移。CI 会将漂移检查与额外边界分片一并运行，因此提示词变更和快照更新会在同一个 PR 中落地。

## <a id="workspace-bootstrap-injection"></a> 工作区引导注入

Agent identity, instructions, and memory come from the configured agent workspace. When a session runs in another folder, such as a managed worktree of a project repository or a `workspaceOnly` execution workspace, that folder contributes only its `AGENTS.md` as project context after the agent's files; it does not supply `SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md`, or `BOOTSTRAP.md`. A cwd override alone does not select bootstrap files.

When the session's recorded root (or `workspaceOnly` execution workspace) is a checkout of the agent workspace's own Git repository, such as a managed worktree created from a Git-backed agent workspace, bootstrap files come from that checkout instead, except the selected [personal `USER.md`](/concepts/user-model#personal-user-files-on-a-shared-gateway): it is always loaded and provenance-checked in the configured agent workspace where the Profile editor saves it. OpenClaw's guarded reads stay inside that root; rejected symlink paths and escapes are treated as missing and logged. Other read failures retain their unreadable diagnostics. Missing files never fall back to the shared checkout or a packaged template. Skill discovery remains anchored to the configured agent workspace. Native Codex project-document discovery follows its own documented cwd and permission rules; this bootstrap selection does not change native discovery or configuration.

仅在配置的代理工作区中将启动种子缺少引导模板，而不要在单独的执行文件夹中。这也适用于生成的子会话和会话绑定的 cron 轮次。

- `AGENTS.md`
- `SOUL.md`
- `IDENTITY.md`
- `USER.md`
- `BOOTSTRAP.md` (仅在全新工作区中)
- `MEMORY.md`（如果存在）

On the native Codex harness, OpenClaw avoids repeating stable workspace files in every user turn. Codex loads the execution folder's `AGENTS.md`, including its `## Tools` section, through native project-doc discovery, so OpenClaw does not inject that file again. When execution uses another folder, OpenClaw adds the configured agent workspace's bounded `AGENTS.md` snapshot to the thread-level developer instructions so native Codex sub-agents inherit it. Shared persona (`SOUL.md`, `IDENTITY.md`, workspace-root `USER.md`) is delivered through refreshable thread developer instructions on every connection, so it stays in the cached prompt prefix and native children can inherit it. A selected personal `users/<profile-id>/USER.md` overlay is parent-only: the managed bundled stdio app-server appends it to the parent's model request instructions, and connections without that managed inference relay, including external and Desktop connections, omit it and log a warning. Older history is preserved. `MEMORY.md` content is not pasted into every native Codex turn either: when memory tools are available for the agent workspace, Codex turns get a small workspace-memory note directing the model to `memory_search` or `memory_get`. If tools are disabled or memory search is unavailable, `MEMORY.md` falls back to the normal bounded turn-context path. `BOOTSTRAP.md` keeps the normal turn-context role.

Automation scratch is not a bootstrap file. The ordinary automation owner includes the job's scratch with its scheduled input; unrelated turns do not receive it, and the system prompt contains no heartbeat-specific section.

在非 Codex harness 上，其余启动文件会按现有门控组合成 OpenClaw 提示。请保持注入文件简洁，尤其是非 Codex 的 `MEMORY.md`：它应保持为经过整理的长期摘要，详细的每日笔记则放在 `memory/*.md` 中，并可通过 `memory_search` / `memory_get` 按需检索。过大的非 Codex `MEMORY.md` 文件会增加提示占用，并可能在下方启动文件限制下被部分注入。

<Note>
`memory/*.md` 每日文件**不属于**正常的启动 Project Context。对于普通轮次，它们通过 `memory_search` / `memory_get` 按需访问，因此不会计入上下文窗口，除非模型显式读取它们。裸 `/new` 和 `/reset` 轮次是例外：运行时可以在第一个轮次中预先附加最近的每日记忆，作为一次性的启动上下文块。
</Note>

大文件会被截断，并带有标记：

| 限制                   | 配置键                               | 默认值 |
| ----------------------- | ---------------------------------------- | ------- |
| 每个文件的最大字符数 | `agents.defaults.bootstrapMaxChars`      | 20000   |
| 所有文件的总字符数  | `agents.defaults.bootstrapTotalMaxChars` | 60000   |

当发生截断时，OpenClaw 总是在系统提示符中注入一个简洁的通知，指出某些引导文件被截断，并直接读取受影响的文件；该通知是内置的且不可配置，并且故意省略每个文件的详细信息。丢失文件注入一个短的丢失文件标记。文件名和 raw/injected 计数保留在诊断中，例如 `/context`、`/status`、医生和日志。

对于记忆文件，截断并不意味着数据丢失：文件仍会完整保留在磁盘上。在原生 Codex 中，当记忆工具可用时，`MEMORY.md` 会通过记忆工具按需读取，否则回退到有界提示。对于其他 harness，模型只会看到被缩短后的注入副本，直到它直接读取或搜索记忆。如果 `MEMORY.md` 反复被截断，应将其提炼为更短的持久摘要，把详细历史移入 `memory/*.md`，或者有意提高启动限制。

子代理会话只注入 `AGENTS.md`（其他启动文件会被过滤，以保持子代理上下文较小）。

内部钩子可以通过 `agent:bootstrap` 事件拦截此步骤，以修改或替换注入的启动文件（例如用替代人格替换 `SOUL.md`）。

为了听起来不那么通用，请从 [SOUL.md 个性 Guide](/concepts/soul) 开始。

要查看每个注入文件的贡献大小（原始值 vs 注入值、截断、工具架构开销），请使用 `/context list` 或 `/context detail`。参见 [Context](/concepts/context)。

## <a id="time-handling"></a> 时间处理

**Temporal Context** 部分在系统提示符之外的当前运行时上下文中携带用户本地日历日期和时区。它会刷新每个回合，而不会重写之前的消息。因此，日翻转使完整的系统提示和先前的对话字节保持不变，从而保留本地和托管提供商的前缀缓存重用。原始模型探针忽略 OpenClaw 运行时上下文。

默认情况下，聊天完成和本机 Ollama 会保留这些隐藏的每轮消息，因此下一个请求会扩展上一个请求的前缀。提供者重放策略可以明确选择退出。保留的运行时事实包括用于清除早期活动状态的空快照，并计入正常历史记录和压缩预算；瞬态路由仍然忽略空的生产者快照。

当代理需要确切的当前时间且该工具可用时，请使用 `session_status`；其状态卡片包含时间戳行。同一工具还可以选择设置每个会话的模型覆盖（`model=default` 可清除该设置）。

通过以下项进行配置：

- `agents.defaults.userTimezone`

有关完整行为详细信息，请参阅 [Timezones](/concepts/timezone) 和 [Date & Time](/date-time)。

## <a id="skills"></a> 技能

When eligible skills exist, OpenClaw injects a compact `<available_skills>` list. When `skills_read` is available, the list holds skill names only: the agent loads an exact name with `skills_read`, and `skills_search` matches descriptions on demand for unfamiliar workflows. Without `skills_read`, the list keeps each skill's description and **file path**, and the prompt instructs the model to `read` the SKILL.md at the listed location (workspace, managed, or bundled). If no skills are eligible, the Skills section is omitted.

In Code Mode, when installed skill search and reading are both available, the
prompt keeps discovery instructions and omits the static catalog. The agent uses
`skills.search(query)` for an unfamiliar workflow or `skills.read(name)` for a
known skill. This preserves the eligible catalog and complete instruction reads
while avoiding repeated catalog text. Without search, Code Mode retains the
listing. Specialized or unfamiliar tasks and reusable workflows require discovery;
known names can be read directly. Fully specified simple local file work and
self-contained answers need no search unless another instruction requires it.
Repository, safety, and task-specific skill requirements still apply.
Existing pinned conversation prefixes remain intact; the full size reduction
appears when a new session or compaction starts a fresh prompt series.

Native Codex turns receive this list through thread developer instructions instead of per-turn user input, so it stays in the cached prompt prefix and model-owned collaboration instructions cannot replace it. Lightweight cron turns preserve the exact scheduled prompt. Other harnesses keep the normal prompt section.

该位置可以指向嵌套技能，例如 `skills/personal/foo/SKILL.md`。嵌套仅用于组织；提示使用的是来自 `SKILL.md` frontmatter 的扁平技能名称。

资格包括技能元数据门控、运行时 environment/config 检查以及配置 `agents.defaults.skills` 或 `agents.entries.*.skills` 时的有效座席技能允许列表。插件捆绑的技能仅在启用其所属插件时才有效，让工具插件公开更深入的操作指南，而无需将所有这些指南嵌入到每个工具描述中。

```xml
<available_skills>
  <skill>
    <name>...</name>
    <description>...</description>
    <location>...</location>
  </skill>
</available_skills>
```

这使得基本提示保持较小，同时仍然允许有针对性的技能使用。大小调整由技能子系统拥有，与通用运行时 read/injection 大小调整分开：

| 范围     | 技能提示预算                                 | 运行时摘录预算             |
| --------- | ---------------------------------------------------- | ---------------------------------- |
| 全球    | `skills.limits.maxSkillsPromptChars`                 | `agents.defaults.contextLimits.*`  |
| 每个代理 | `agents.entries.*.skillsLimits.maxSkillsPromptChars` | `agents.entries.*.contextLimits.*` |

运行时摘录预算涵盖 `memory_get`、实时工具结果以及压缩后 `AGENTS.md` 的刷新。

## <a id="documentation"></a> 文档

The **Documentation** section points to local docs when available (`docs/` in a Git checkout or the bundled npm package docs), falling back to [https://docs.openclaw.ai](https://docs.openclaw.ai) otherwise. It also lists the OpenClaw source location: Git checkouts expose the local source root, package installs get the GitHub source URL with instructions to review source there when docs are incomplete or stale. It also tells the agent that a missing tool or failed call reflects the current session, not OpenClaw, and to check [`session_status`](/concepts/session-tool#status-and-orchestration-helpers) with `capabilities: true` and the docs index (`https://docs.openclaw.ai/llms.txt`) before saying OpenClaw cannot do something. Each check is named only when the session can use it.

Sandboxed runs receive local references only through their existing mounts, using paths inside the sandbox (such as `/workspace/docs` or `/agent/docs`). Host-only paths fall back to the public URLs; OpenClaw does not add mounts for documentation. When neither local docs nor a web tool is available, the prompt tells the model to acknowledge that it could not check the docs and mark recalled behavior as unverified.

在模型理解 OpenClaw 的工作原理（memory/daily 注释、会话、工具、网关、配置、命令、项目上下文）之前，提示框将文档作为 OpenClaw 自我知识的权威，并告诉模型处理 `AGENTS.md`、项目上下文、workspace/profile/memory 注释和 `memory_search`作为指令上下文或用户内存而不是 OpenClaw design/implementation 知识。如果文档是沉默的或过时的，模型应该这样说并检查来源。它还告诉模型在可能的情况下自行运行 `openclaw status`，仅在缺乏访问权限时询问用户。

就配置而言，它会引导代理先使用 `gateway` 工具动作 `config.schema.lookup` 获取精确的字段级文档和约束，然后再查看 `docs/gateway/configuration.md` 和 `docs/gateway/configuration-reference.md` 以获得更全面的指导。

## <a id="related"></a> 相关内容

- [代理回路](/concepts/agent-loop)
- [代理运行时](/concepts/agent)
- [Agent 工作区](/concepts/agent-workspace)
- [上下文引擎](/concepts/context-engine)
