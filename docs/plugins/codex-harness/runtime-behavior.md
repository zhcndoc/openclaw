---
summary: "动态工具、网络搜索、图像加载、转向活跃度和运行时边界"
read_when:
  - "您想知道哪些 OpenClaw 工具达到了 Codex 转弯"
  - "您正在调试轮流活跃度或并行聊天"
  - "您需要 OpenClaw 和 Codex 之间的所有权分割"
title: "Codex 运行时行为"
sidebarTitle: "运行时行为"
---

Codex harness在转弯时拥有什么，以及 OpenClaw 保留什么。 [Codex harness](/plugins/codex-harness) 指南的一部分； [ 每个部分移动的位置](/plugins/codex-harness#where-each-section-moved) 列出每个部分。

## <a id="dynamic-tools-and-web-search"></a> 动态工具和网络搜索

当符合条件的安装技能和工具策略允许时，OpenClaw 将 `skills_search` 和 `skills_read` 公开为主机拥有的动态工具。搜索包括 OpenClaw 的有界提示目录中省略的技能。读取使用精确的安装名称并返回完整的指令，或者如果回合的动态工具输出预算无法容纳它们，则明确拒绝。这些工具不会更改 Codex 的本机 `skills` 命名空间或安装市场技能。参见[安装技能搜索](/tools/skills#search-installed-skills)。

Codex dynamic tools default to `searchable` loading when the native surface is
enabled. When it is disabled, OpenClaw publishes allowed dynamic tools directly,
including session UI tools and managed shell paths. Tool policy, argument
validation, session authority, and effect ownership still apply. Dashboard and
widget actions use these session-bound tools; a shell CLI connection and device
pairing do not replace them. OpenClaw normally does
not expose dynamic tools that duplicate Codex-native workspace operations:
`read`, `write`, `edit`, `apply_patch`, `exec`, `process`,
`get_goal`, `create_goal`, `update_goal`, `dispatch_action`, `tool_describe`,
and `tool_search`. Goal operations stay native to Codex,
so OpenClaw does not project a second goal store into Codex turns. Most
remaining OpenClaw integration tools, such as messaging, media, cron,
browser, nodes, gateway, and `progress_card` are available through
Codex tool search under the `openclaw` namespace, keeping the initial model
context smaller. The restricted-turn shell fallback is the exception for
`exec` and `process` when a finite allowlist disables native Code Mode;
runtime allowlists and `codexDynamicToolsExclude` still apply.
Strict [`agent exec`](/cli/agent#agent-exec) runs also use OpenClaw's tools so
their process cleanup stays with the one-shot run owner.
When native shell remains active and Gateway access is policy-eligible,
OpenClaw instead publishes the distinct `gateway_exec` and `gateway_process`
names so native shell and the OpenClaw-managed environment path cannot be
confused.

标记为 `catalogMode: "direct-only"` 的工具，包括 OpenClaw 的 `computer` 工具， 应改用 `openclaw_direct` 命名空间。Codex 将该命名空间视为 `DirectModelOnly`， 因此这些工具在普通线程和仅代码线程中仍会直接对模型可见，而不会通过嵌套的代码模式 `tools.*` 调用进行路由。

Web search uses Codex's hosted `web_search` tool by default when search is
enabled and no managed provider is selected. Native hosted search and
OpenClaw's managed `web_search` dynamic tool are mutually exclusive so
managed search cannot bypass native domain restrictions. OpenClaw uses the
managed tool when hosted search is unavailable, explicitly disabled, or
replaced by a selected managed provider. A custom provider can use Codex's
standalone `web.run` extension when it is the app-server's configured provider,
its native `model_providers.<id>.supports_standalone_web_search` setting is
`true`, and the capability RPC permits search. OpenClaw enables standalone
search only for that verified provider; ordinary OpenAI traffic keeps hosted
search. The provider must implement the standalone search endpoint as well as
inference; Responses compatibility alone does not establish support.
`tools.web.search.enabled: false`
disables both paths, as do tool-disabled LLM-only runs. Codex treats
`"cached"` as a preference and resolves it to live external access for
unrestricted app-server turns. Automatic managed fallback is blocked when
native `allowedDomains` are set so the allowlist cannot be bypassed.
Persistent effective search-policy changes rotate the bound Codex thread
before the next turn; transient per-turn restrictions use a temporary
restricted thread and preserve the existing binding for later resume.
Requester policy and parent lineage remain bound to preparation: revoking or
reassigning the requester before native thread or turn dispatch rejects the
operation before that request reaches Codex. This also applies to `/btw`. Hosted
search runs inside Codex; OpenClaw validates admission of the search-enabled
native turn, rather than receiving a separate callback for each hosted search.
Pending native supervision without a selected model has no hosted search tool.
Retry after the native session selects a model to prepare its search policy.
Missing prepared policy also disables hosted search; Codex does not resolve it
later while building native tools.

When a binding preserves its native model, `/btw` prepares model, credentials,
and search policy for that bound provider and model, even if the chat's outer
model differs. A native model change after preparation rejects the side question
before dispatch; retry to prepare for the current model.
Supervised native models use Codex's model and authentication ownership, including
models configured only in Codex; they do not require a host catalog entry or host
credentials. Side questions use reasoning capabilities from their selected model.

`sessions_yield`, `sessions_spawn`, and message-tool-only source replies stay
direct because they are turn-control or delegation contracts. `sessions_spawn`
is the only delegation route: OpenClaw turns off Codex native multi-agent on
the threads it starts or resumes.
See [dynamic tools](/plugins/codex-harness-reference/dynamic-tools) for runtime
selection. In Codex Code Mode, generic OpenClaw
dynamic-tool results are JSON text rather than JavaScript objects, so parse
JSON-looking results before reading fields. Codex also serializes nested
dynamic calls; submit several `sessions_spawn` calls in a bounded loop rather
than expecting `Promise.all` to launch them concurrently. Already-accepted
children can still overlap while later calls are submitted. See
[Swarm](/tools/swarm#use-swarm-from-other-harnesses) for a complete pattern.
Migrated heartbeat monitors use ordinary scheduled automation turns and their
configured delivery policy. The retired `heartbeat_respond` tool is not exposed.

仅当连接到无法搜索延迟动态工具的自定义 Codex 应用程序服务器或调试完整工具有效负载时，才设置 `codexDynamicToolsLoading: "direct"`。

## <a id="inspecting-tool-output"></a> 检查工具输出

长工具结果在 Control UI 中具有折叠预览。 **显示完整输出**以纯文本形式打开保存的结果；复制和下载使用该文本，而不是预览。重新加载对话会读取相同的保存结果。检查受到网关的消息大小限制。工具结果文本未经过秘密屏蔽。工具输出检查要求每个文本字段支持最多 2,000,000 个字符；保持上限的结果被明确标记为不可用。预览限制并不意味着 Codex 截断了模型的输入。

OpenClaw 保留 Codex 的 `rawResponseItem/completed` 通知公开的完整工具响应文本，包括空格和 Codex 自己的截断通知。结构化响应将其文本块保留为 JSON；非文本有效负载被标记为省略，而不是复制到文本检查器中。在对结果进行检查点之前，OpenClaw 将响应与其工具调用 ID 相关联。如果只有执行事件可用，则结果将被标记为执行输出。代码模式响应 ID 与嵌套命令 ID 不同。

如果本机补丁或命令在 Codex 发出其本机项目之前失败，则镜像可以从具有文字输入和未修改的 `text` 输出（包括本地输入变量）的单次调用代码模式包装器恢复失败的 `apply_patch` 或 `bash` 接收。完成的脚本仍然可以包含失败的命令：其结构化非零退出代码拥有该结果。现有的原生项目保留自己的 ID；不受支持的包装和未知的响应仍然是 `exec` 的外部证据。

这两个事件都不能证明准确的最终模型输入。 Codex 可以在构建响应后应用额外的历史截断和上下文规范化；它的应用程序服务器不会在这里公开最终的请求表示。 OpenClaw 标记了此限制，而不是将原始标准输出视为模型可见输出。

带有 `OpenClaw truncated Codex native tool output` 通知的较旧记录在持久性之前丢失了省略的文本。它们明确表明完整输出不可用。当仅接收到有界执行流并且没有完整响应或完成输出到达时，同样的限制也适用。打开、复制或下载此类记录无法恢复其丢失的文本。

## <a id="background-text-completions"></a> 背景文本完成

通过本地 stdio 传输和默认的 `appServer.homeScope: "agent"`，Codex 完成内存叙述和会话标题，在全新的私人 Codex 家庭和工作区中运行。它们保留选定的模型和范围身份验证，具有只读沙箱，没有模型可调用工具、应用程序或 MCP 服务器。普通用户和项目钩子无法进入该私有进程；管理员管理的挂钩保持活动状态。

私有完成支持直接可执行启动器和 Node 脚本包装器。内联 shell/eval 命令和不明确的启动器参数失败并出现隔离错误；对这些自定义启动使用可直接执行的包装器。

即使 OpenClaw 身份验证配置文件也存在，用户主模式也会保留本机 Codex 帐户。 Stdio 代理和远程传输保留其配置的服务器。这些连接保留其现有的受限完成行为，并在无法验证其隔离时拒绝托管挂钩。强制冲突工具功能的托管需求仍然会拒绝完成。

## <a id="image-loader-ownership"></a> 图像加载器所有权

对于启用了 Codex 本机工具的支持图像的模型，Codex 拥有 `view_image`，而 OpenClaw 会抑制其重复加载程序。本机 Codex 模式接受一个本地文件系统 `path`。对于纯文本模型，或者当禁用本机工具界面时，OpenClaw 为 `view_image` 提供其 `path`/`paths` 架构和委派视觉路线。调用者必须使用为活动运行通告的架构。

When OpenClaw restores conversation history into a Codex thread, saved images
stay beside their original messages inside the quoted history. This includes
managed images saved with assistant answers when the selected model accepts
image input. Restoration verifies the owning agent, physical session, and
assistant source before reading the saved original. The current
request and its attachments follow that history, so a later text or voice turn
does not present old screenshots as newly attached images. If context limits
remove an image's original message, its image input is omitted too; the saved
transcript and attachment remain unchanged.

发送另一个附件不会抑制最终回复中生成的图像。仅当 OpenClaw 能够与已确认的图像传送到回复目标相匹配时，才会忽略生成的图像。附件结果不确定的部分传送可能会留下重复的图像，而不是丢失未发送的图像。

## <a id="turn-liveness-and-timeouts"></a> Turn 活跃度和超时

Codex 拥有提供商流活跃性和本机回合完成。 OpenClaw 等待确切的 `turn/completed` 结果，而不是中断安静转弯或将辅助输出视为完成。格式错误的完成有效负载不会结束运行：OpenClaw 等待有效的本机结果，而不是发明丢失的项目、工具参数或完成状态。现有的 `agents.defaults.timeoutSeconds` 限制是每次尝试已用的执行预算：进度不会重置它，而 `0` 表示无限制执行。 OpenClaw 仍然约束自己的请求、动态工具、取消和本地结算。请参阅 [Timeouts](/plugins/codex-harness-reference#timeouts) 了解这些预算、停止和重播行为以及已停用闲置设置的医生迁移。

如果应用程序与服务器的连接在回合完成之前丢失，则即使 Codex 已发送注释或部分输出，对话也会保留可见的失败结果。重新加载 Control UI 或在另一个客户端上打开对话会保留该结果。实时错误和保存的通知都说明任务可能仍在运行，并告诉您在重试之前检查对话。原始错误仍保留在诊断详细信息中。在重试之前检查任何命令的效果：丢失的连接并不能证明其工作已停止。稍后可以正常重新连接到应用程序服务器。

Failed app-server startup waits for child shutdown before returning its error.
If startup times out or is canceled during process registration, cleanup joins
that registration and closes any late child. Cleanup can extend beyond the
startup deadline. A registration failure keeps its specific error when it settles
during that cleanup, instead of becoming a generic initialization timeout.
Shared startup has its own deadline. Canceling a shared-client waiter leaves
service-owned startup running even if it was the only waiter. Later callers can
join it; once ready, an unused client retires after the idle grace. Isolated
startup remains caller-owned. See
[startup budgets](/plugins/codex-harness-reference/timeouts#timeouts).

Temporary capability, native-hook, and tool-catalog probes wait for their isolated
app-server to close before returning, including after a failed or timed-out read.
Probes using a shared connection release their lease so other work can continue.

即使 Codex 没有发送文本增量，OpenClaw 也会保留初始本机项目提供的辅助文本和完成项目提供的推理。已完成的项目（包括空消息）使抄本与 Codex 的最终内容保持一致。原始提供程序副本无法恢复 Codex 删除的文本。当 Codex 在回合完成摘要中重复标记为异步传递的消息时，它们与最终回复保持分离。

Reasoning streams to the Control UI as separate native items while a turn runs.
Completed items retain their place among commentary and tools in saved history;
OpenClaw does not combine the turn's reasoning into one message. The existing
`/reasoning on|off|stream` and **View → Reasoning** controls select visibility.
These are the reasoning summaries exposed by Codex, separate from assistant
commentary. Previously saved aggregate summaries remain in their original form.

## <a id="cyber-safety-notices"></a> 网络安全须知

当 Codex 报告网络安全缓冲、网络策略拒绝或高风险网络活动的提供商模型重新路由时，Control UI 会在编辑器上方显示通知。这些通知使用结构化的应用程序服务器事件； OpenClaw 不会从助手的措辞中推断分类器活动。

Terminal failure notices retain the provider refusal category when available and
ask you to revise the request. Precaution stops ask you to review the findings in
chat before continuing. Raw provider diagnostics and warnings stay out of these
notices.

缓冲意味着提供者仍在处理请求。当辅助输出开始或回合结束时，其通知会清除。被阻止的通知将保留到下一轮或会话重置为止。重新路由通知报告提供商选择的模型。

网关代理事件使用者在 `notice` 流上接收这些更新，包括 `phase: "provider_policy"`、`provider: "openai"`、`category: "cyber"` 和 `state` `buffering`、`blocked`、`fallback`、 `escalated`、`unavailable` 或 `cleared`。当上游事件提供模型字段时，模型字段就会出现。建议的后备模型仅供参考，并不证明该帐户可以使用它。

## <a id="automatic-daybreak-escalation"></a> 黎明自动升级

When OpenAI returns a structured cyber-policy refusal, the default automatic policy
retries once with **Blue Access on the same model**. It does not choose a replacement
model or use the retiring Blue/Red model aliases. The native request changes only the
turn-scoped `cyberAccessProgram` to `daybreakBlue`; provider, model, runtime, account,
effort, and speed stay selected. Exact model pins and empty model fallback lists do
not disable this Access configuration retry.

Escalation stays scoped to work that was actually refused:

- Only the current attempt's structured OpenAI cyber refusal qualifies. Other providers,
  policy categories, and historical refusals do not trigger a retry.
- At most one escalated attempt runs per turn. A turn already using Blue or Red is not
  retried or downgraded; a second refusal stops.
- The attempt must be replay-safe. Sent messages, scheduled work, spawned sessions,
  native continuations, generated media, cancellation, timeout, and later failures keep
  their existing no-replay behavior.
- Every new turn starts with the session's selected Access setting. Neither the model
  nor Access override is permanently changed, and the user prompt is not mirrored into
  the transcript a second time. The refused turn remains in the native Codex thread.
- `plugins.entries.codex.config.appServer.cyberFailover.mode: "off"` disables this
  automatic retry. Doctor removes the retired `cyberFailover.model` setting and keeps
  `mode` and `cooloffMs`; ordinary configured model fallbacks remain separate.

Before `turn/start`, OpenClaw checks the same native client's authenticated OpenAI
account and the selected model's `availableAccessPrograms`. Its account check accepts
ChatGPT and API-key accounts, but either still requires the native catalog to advertise
the requested Access program. Unknown or absent Blue capability leaves the original
refusal intact without sending a Blue request. Catalog metadata is a prerequisite, not
permission to ignore a later server denial or changed account.

A server authorization denial is remembered for the authenticated workspace/model for
`cooloffMs`, so sibling sessions do not repeat the failed Blue request. This process-local
record does not disable ordinary Standard requests. A separate workspace remains
independent, and expired records release automatically. If a failed retry has tool
activity, side effects, native continuation, or interruption, its own result and receipts
are retained rather than replaced with the original refusal.

## <a id="parallel-chats-and-thread-ownership"></a> 并行聊天和线程所有权

独立聊天可以共享 Codex 应用程序服务器并同时运行。恢复空闲聊天不需要不相关的聊天、模型发现或工具目录读取来完成。 OpenClaw 为每个本机线程协调其自己的生命周期操作，并在普通恢复中保留该线程的标识。关闭、替换或退休的客户端仍然无法完成陈旧的移交。当确认本机中断和订阅清理后，停止一个聊天将使其他聊天在共享客户端上运行。后续人员可以恢复已停止的线程，而无需等待这些聊天完成。

如果本机子级在其父级停止或调用 `sessions_yield` 时仍在运行，则 OpenClaw 会保留父级的订阅以观察其结果。在 Codex 确认确切的父回合已结束后，同一对话可以接受另一条消息。子结果保留在原始会话生命周期中；重置、替换的绑定或撤销的源不能继承其保留的权限。

当其重试预算耗尽或请求者恢复阻止它时，本机子完成交付将永久停止。 OpenClaw 将该子轮的待定分配和后续接收一起收回，因此以后的父注册和网关重新启动不会重新启动传递。父记录中的有界系统注释标识了子记录、其状态及其结果会话密钥；即使无法写成绩单，也会收到警告记录退休。同一个孩子的其他待处理轮次保持独立。普通完成重试期间的父订阅保留不变。

If a chat's previous client was retired while other chats still use it, the
next turn waits for its exact thread to close or for that client to exit before
resuming. If a plugin reload missed the thread's closure notification, OpenClaw
reads the exact old client's thread status once. A matching `notLoaded` status
allows the handoff; a still-loaded thread keeps waiting. Native resume retains
its exclusive persistence writer lock. Stopping the waiting turn cancels its
read and wait without closing sibling sessions or a healthy new client. A
startup deadline also ends the wait, but retires the startup client.

托管本地连接共享有界推理中继。最多同时运行 16 个请求准备和上传，另外 16 个请求按到达顺序等待。上传容量释放后，响应会继续流式传输，因此较长的响应不会阻止第十七个聊天或本机子进程的开始。

The relay allows up to 80 combined HTTP operations and WebSocket connections,
with room for 16 pending or closing admissions. It retains up to 64 usable
WebSockets and reclaims the oldest completed idle connection when either
transport needs room. Active responses and newly opened connections awaiting
their first request are not evicted. HTTP connections close after each response;
native WebSocket reuse remains intact. Separately, each inference relay admits at
most 64 active root contexts. Additional turns wait in arrival order for a root
to be released; cancellation removes a waiting turn, and relay shutdown rejects
its waiters. Admission rechecks the turn and transport ownership before starting.
Debug logs identify the root limit and waiting count. A completed, failed,
aborted, or yielded turn releases its root; retained parent subscriptions and
prepared context do not occupy active roots. Transport capacity is not a count
of saved conversations.

新的 WebSocket 在打开其上游连接之前等待；入场和握手有 10 秒的截止时间。 HTTP 准入和排队的 WebSocket 上传最多等待 30 秒。取消或取代的排队工作不会到达提供者。已经开始的准备和运输清理工作将保持其产能，直到其所属业务稳定下来。

这些限制适用于共享中继的聊天和本机子代理。队列容量或截止时间耗尽会返回可重试的繁忙响应。 Codex 用尽重试次数后，持续过载仍可能导致转弯失败。

如果已接纳的WebSocket无法连接上行，则中继返回HTTP `502`；上游握手截止时间返回 `504`。这些错误使用没有凭据或模型内容的固定消息。本机 Codex 保持对重试和 HTTPS 回退的控制。提供商 HTTP 故障保留其原始状态和正文。

提供程序完全失败后，您可以使用其现有配置继续进行同一聊天。 OpenClaw 保留配置的本机线程，包括该聊天已绑定线程的 `/codex resume`。本机提供程序策略拒绝会结束当前尝试，而无需本机重试。上述 OpenClaw 配置的网络后备是一次单独的尝试。稍后的用户消息是一个单独的回合；它不提供本机策略覆盖或用户确认。

对于 Codex 应用程序服务器 `0.153.4`，首次采用或更改已加载失败线程的配置仍然需要本机卸载。 OpenClaw 保留线程并报告缺少配置确认，而不是假设更改已生效。现有的主动轮换和父控制线程检查仍然适用。

这种协调不会使本机配置替换针对 Codex- 内部控制器成为原子。本机子代理重新加载或另一个本机控制器可以在 OpenClaw 的线程队列之外进行操作。避免通过多个控制器同时重新配置同一个本机线程；仅观察本机拆卸并不能将其保留以防止随后的本机重新加载。

## <a id="runtime-boundaries"></a> 运行时边界

无论 Codex 拒绝轮次启动还是报告轮次失败，本机提供程序限制和过载都会保留其结构化状态。两条路径都使用 OpenClaw 在频道聊天和 Control UI 中的共享重试和失败指导。临时限制不会继承订阅使用限制重置冷却时间。

Codex harness 只会改变底层嵌入式 agent 执行器。

- 支持 OpenClaw 动态工具。Codex 会请求 OpenClaw 执行这些工具，因此 OpenClaw 仍然处于执行路径中。
- Codex-native shell, patch, MCP, and native app tools are owned by Codex.
  OpenClaw can observe or block selected native events through the
  supported relay. A `before_tool_call` rewrite reaches Codex only for the
  `command` of native shell and `apply_patch` calls and for MCP arguments;
  any other rewrite blocks the call.
- `gateway_exec` 和 `gateway_process` 是 OpenClaw- 拥有的动态工具。他们故意重新进入网关执行准备代理可读的秘密存储环境和受保护的出口；这些值永远不会流入 Codex 本机 shell。
- Codex 拥有本机压缩。 OpenClaw 保留通道历史记录、搜索、`/new`、`/reset` 和未来模型或harness切换的转录镜像，但不会用 OpenClaw 或上下文引擎摘要器替换 Codex 压缩。完成的评论和工具活动在回合期间保存，而不是等待其最终答案，从而在网关中断时保留已完成的工作。
- 媒体生成、媒体理解、TTS、批准和消息传递工具输出继续通过匹配的 OpenClaw provider/model 设置进行。
- `tool_result_persist` 适用于 OpenClaw- 拥有的转录工具结果，而不是 Codex-native 工具结果记录。

关于 hook 层、受支持的 V1 接口、原生权限处理、队列引导、Codex 反馈上传机制以及压缩细节，请参见 [Codex harness 运行时](/plugins/codex-harness-runtime)。
