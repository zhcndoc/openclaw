---
doc-schema-version: 1
summary: "自动回复队列模式、共享后台容量和每会话覆盖"
read_when:
  - "更改自动回复执行或并发"
  - "解释 /queue 模式或消息引导行为"
  - "检查后台工作和命令通道诊断"
title: "命令队列"
---

OpenClaw 通过一个轻量级的进程内队列对传入的自动回复运行（所有渠道）进行串行化处理，以防止多个代理运行相互冲突，同时仍允许在不同会话之间安全并行。

## <a id="why"></a> 为什么

- 自动回复运行可能成本较高（LLM 调用），并且当多个传入消息几乎同时到达时可能发生冲突。
- 串行化可以避免对共享资源（会话状态、日志、CLI stdin）的竞争，并降低触发上游速率限制的可能性。

## <a id="how-it-works"></a> 工作原理

- A 通道感知 FIFO 队列通过可配置的并发上限耗尽每个通道（未配置的通道默认为 1；`main` 使用 `max(8, available CPU parallelism * 4)`，普通子代理队列默认为每个生成会话 8 个，Swarm 收集器队列默认为每组 32 个）。
- Priority 具有有限的领先优势：前台工作最多可以比正常工作快 15 秒，后台工作最多可以快 30 秒。此后，较新的前台人员无法继续超越较旧的工作。通道和共享容量组使用相同的顺序，在每个优先级中保留 FIFO。被占用的时隙和较早排队的工作仍然会延迟入场；跑步转弯永远不会被抢占。
- CLI, embedded, and Codex runs enter the same **session controller mailbox**. Its selector grants one turn for the physical session before global capacity or backend preparation, so changing runtimes cannot start a competing turn.
- Inbound messages can be persisted before their turn enters the mailbox. A running turn reads a consistent transcript prefix, so a later queued message does not invalidate its context read. Rewrites, compaction, deletion, and branch changes still invalidate that read.
- Queued replies and progress updates retain their submitting request's authority. Completing another turn does not invalidate that queued request.
- Inbound 会话运行，然后进入 **global `main` 通道**，其并行度受 `agents.defaults.maxConcurrent` 限制。普通子代理运行改为使用由 `agents.defaults.subagents.maxConcurrent` 设置的直接 spawning/controller 会话预算。群体收集者儿童使用由 `tools.swarm.maxConcurrent` 设置的小组单独预算。
- 嵌入式尝试准备在 16 个阶段启动或每个切片至少 8 毫秒的同步调度工作后屈服于事件循环，因此并发启动为网关请求留出空间。正在运行的阶段不会被抢占。异步阶段工作仍然可以重叠，并且不计入该时间预算；这不会降低运行并发限制或更改会话序列化。
- 启用详细日志记录后，如果排队运行在开始前等待超过 2 秒，则会发出简短通知。 `queueAhead` 记录入队时间积压，而不是优先级和老化后的准入顺序的预测。
- Admission records phase transitions and queue position without formatting diagnostics on the queue path. Stuck-session diagnostics read current lane/group capacity and up to 64 current holder identities only when reporting a live wait. Slow chat-send lines include `admission` timings (`laneMs`, `writerMs`, `placementMs`) and enqueue-time backlog; completed waits do not claim historical holder identities. A session can have `queueDepth=0` while waiting here: session mailbox depth and global lane occupancy are different counts. Writer and placement preparation already hold a lane slot and report their own progress reasons.
- 在入队时，输入中指示器仍会立即触发（当通道支持时），因此在运行等待轮到它时，用户体验不会改变。

## <a id="defaults"></a> 默认值

未设置时，所有传入渠道表面使用：

- `mode: "steer"`
- `allowCollaborativeSteering: true`
- 内置的 500ms 防抖，用于 steer、followup 和 collect 批处理
- `cap: 20`
- `drop: "summarize"`

In Discord guild channels and threads, ordinary messages from a different authenticated requester stay queued as separate turns, even when collaborative steering is enabled. Same-requester guidance can still steer; explicit `/steer` and `/tell` keep their existing authorization and collaboration rules. This avoids consuming an independent request into someone else’s active task. Unrelated requests from the same requester are not classified automatically; use `/followup` to keep those separate.

Same-conversation collaborative steering is enabled by default on other inbound surfaces, including [Shared Owner WebUI/channel continuation](/concepts/queue-steering#scope) in the exact same active session. When collaboration is disabled, that continuation requires current administrative authority on the shared WebUI side and current channel-owner authority on the channel side. A compatible prompt can be injected into the active runtime, so no second session run is started. The active execution keeps its original authority; steering does not give each message its own tool policy. If the active run cannot accept steering, OpenClaw waits for the active run to finish before starting the prompt.

## <a id="queue-modes"></a> 队列模式

`/queue` 控制在会话已经有一个活跃运行时，普通传入消息应如何处理：

- `steer`：将消息注入活动运行时，包括在执行工具时。 OpenClaw 让辅助消息的第一个可执行调用在转向可以跳过其未启动的顺序尾部之前启动。运行工具完成，并行批次永远不会跳过转向调用。每个批次稳定后，OpenClaw 在停止挂钩之前检查转向，并在工具结果后、下一个模型决策之前使其可见。 Codex 应用程序服务器接收一个批处理的 `turn/steer` 并将其应用于下一个模型边界。如果转向不可用，OpenClaw 会等到活动运行结束后再启动提示。
- `followup`：不进行 steer。将每条消息排队，待当前运行结束后再开启一次后续代理轮次。
- `collect`：不转向。将兼容的排队消息合并到安静窗口后的 **single** 后续轮流中。消息必须共享路由、授权和执行设置，并且不得具有不同的独占准入生命周期。
- `interrupt`：中止该会话的活动运行，然后运行最新消息。此取消不会通过网关重新启动恢复来恢复旧的轮次。

来自使用持久入口准入的通道（包括 Discord 和 Telegram）的消息保持单独的后续轮次：`collect` 的行为与 `followup` 类似。每条消息都拥有独占的准入生命周期，因此一个源无法在另一个源拒绝组合轮次之前提交。兼容网关 `chat.send` 输入使用非独占生命周期，仍然可以收集。

有关运行时特定的时序和依赖行为，请参见 [Steering queue](/concepts/queue-steering)。关于显式的 `/steer <message>` 命令，请参见 [Steer](/tools/steer)。

After a graceful restart, a marked running root session receives one ordinary
resume input. Accepted, unconsumed user inputs follow in FIFO order under their
recorded senders' current authority. Their durable rows also retain custody after
a crash, without needing a shutdown marker. New messages use the normal steering
and queue rules while the resumed run works; there is no special
recovery-predecessor admission wait. Explicit Stop and `interrupt` remain terminal.
See [Restart recovery](/gateway/restart-recovery#automatic-resume).

Queued Gateway input retains its authenticated requester. Each new execution resolves current applicable policy. Collecting messages requires compatible operator sources and tool permissions.

When `messages.queue.allowCollaborativeSteering: false` is explicitly set, another person’s input queues quietly for a new turn under that person’s identity and current policy. It does not interrupt the current turn, and no resend or status notice is needed. Set `messages.queue.collaborativeSteeringFallback: "reject"` to require an explicit `/followup <message>` instead. Set `messages.queue.allowCollaborativeSteering: true` to let admitted human input in the same conversation steer an active turn under that turn's unchanged identity and prepared permissions. This lets Bob influence actions using permissions Alice has that Bob does not. Ordinary guidance from the same authenticated requester retains the active execution’s prepared permissions without substituting incoming caller capabilities or tool bindings. Verified personal profiles with administrator-attested channel identity links can continue the same active session across transports. Current access and the original execution’s live authority still apply. The option does not change queue modes or explicit cross-session `sessions_send(mode="steer")` authorization. See [Steering scope](/concepts/queue-steering#scope).

已接受的轮次可以在请求返回或客户端断开连接后继续。这不会延长已撤销的设备权限或由当前 [ 操作员角色 ](/gateway/operator-scopes#named-operator-roles) 删除的权限。后续操作仍然会检查原始来源，包括被接受的孩子所持有的作品。

通过 `messages.queue` 全局配置或按渠道配置：

```json5
{
  messages: {
    queue: {
      mode: "steer",
      allowCollaborativeSteering: false,
      cap: 20,
      drop: "summarize",
      byChannel: { discord: "collect", x: "followup" },
      debounceMsByChannel: { discord: 1000, x: 500 },
    },
  },
}
```

两个地图都接受来自捆绑和安装的插件的通道 ID。例如，`messages.queue.byChannel.x` 设置X插件的队列模式。配置验证会针对通道注册表中缺少的 ID 发出警告；安装相应的插件或者修改密钥。队列模式和非负整数去抖值仍然经过验证。

## <a id="queue-options"></a> 队列选项

每个会话的 `/queue` 选项适用于排队传送。`debounce` 选项还会设置 `steer` 模式下的 Codex 引导静默窗口：

- `debounce`：在排空排队的后续消息或收集批次之前的静默窗口；在 Codex `steer` 模式下，是发送批量 `turn/steer` 之前的静默窗口。纯数字表示毫秒；接受的单位包括 `ms`、`s`、`m`、`h` 和 `d`。
- `cap`: max queued messages per session that run as their own turns. Values below `1` are ignored.
- `drop: "summarize"` (default): move the oldest queued messages out of the cap and run them together as one combined turn, under the same `[Queued messages while agent was busy]` header that `collect` uses. Each message keeps its full text and its own sender and conversation context. The cap decides how many turns a backlog gets, never which text the model reads. A large flood therefore enters one large turn; compaction bounds the context.
- `drop: "old"`: drop the oldest queued entries as needed. The model never reads their text. The agent is told instead: OpenClaw queues one system notice per session, such as `Dropped 2 queued messages because the session queue was full (drop: old). Latest sender: "Ana".` The next turn that runs, including the next queued message, receives it. Later drops before that turn update the count. The notice contains no message text and is lost if the Gateway restarts before the next turn.
- `drop: "new"`：当队列已满时，拒绝最新消息。

Messages discarded by `old` or `new` reach a terminal queue-policy outcome.
Durable channel ingress records that outcome and does not replay the discarded
message. If every queued entry is protected, capacity rejection remains retryable
backpressure. Messages moved by `summarize` keep their source receipts until the
combined turn is adopted or discarded.

At capacity, optional ambient room events yield to user requests before these drop
policies apply; incoming room events cannot evict user requests. With `summarize`,
OpenClaw preserves short previews as background context on an eligible pending
turn in the same channel, account, room, thread, and Gateway. This creates no
extra model turns. Each recipient keeps the newest `min(cap, 20)` previews in
arrival order, with message text capped at 160 characters and sender/message ID
fields capped at 80 characters each. Previews are untrusted context, not requests
or sender authority. Input text awaiting its write hook is replaced by an omission
notice; approved text is used without restoring redacted content.

Context is attached once when the recipient executes, including across retries.
It expires if that recipient is canceled or discarded; if no eligible pending
recipient exists, the ambient event is discarded without a preview. `old` and
`new` discard overflow ambient events without previews. Among ambient
events, `drop: "new"` keeps the existing events, while the other policies keep the
newest. Surviving messages retain FIFO order. Active turns, protected recovery
work, and events requiring a reply are not eligible for ambient shedding. Each
discard is logged without message content, and its channel receipt is settled so
durable ingress does not retry it. Recent room history remains subject to the
channel's configured history window.

Gateway followup and collect debounce windows measure elapsed time, so wall-clock corrections do not shorten or extend them.

队列使用内置的 500ms 防抖。`cap` 默认为 `20`，`drop` 默认为 `summarize`。

## <a id="steer-and-streaming"></a> 引导与流式输出

当 channel streaming 为 `partial` 或 `block` 时，steering 可能表现为几段短的可见回复，而当前运行会到达运行时边界：

- `partial`：预览可能会提前完成，然后在接受 steering 后启动新的预览。
- `block`：草稿大小的分块也可能产生相同的连续外观。
- 在没有流式输出时，当运行时无法接受同轮 steering，steering 会回退为在当前运行结束后的后续消息。

Ordinary `steer` does not abort in-flight tools. The Control UI's **Send now** link
explicitly interrupts supported tools for a waiting steer while keeping the run
alive; unsupported tools show why they must finish. Skipped OpenClaw tool calls
receive synthetic paired error results so the transcript remains valid. Use
`/queue interrupt` when the newest message should abort the current run.

## <a id="answering-a-pending-question"></a> 回答待决问题

在普通队列处理之前，包括当本机 CLI 无法接受转向时，对待处理代理问题的纯文本答案会转到该问题。 OpenClaw 根据问题创建者的权限和活动运行检查答案，而不是为下一轮选择的模型。更改的权限或关闭的创建者会产生明确的拒绝，而不是开始另一个回合。

如果答案可能已提交但确认丢失，OpenClaw 会报告该不确定性，并且不会将其作为指导或后续内容重新发送。重试之前请检查对话。稍后的交付或源清理失败并不会使答案可重播，而且不确定性本身并不会取消原始代理的运行。

## <a id="precedence"></a> 优先级

对于模式选择，OpenClaw 的解析顺序是：

1. 内联或已存储的按会话 `/queue` 覆盖。
2. `messages.queue.byChannel.<channel>`.
3. `messages.queue.mode`.
4. 默认 `steer`。

对于选项，内联或存储的 `/queue` 选项胜过配置。然后按顺序应用特定于通道的去抖 （`messages.queue.debounceMsByChannel`）、插件去抖默认值和内置默认值。 `cap` 和 `drop` 是 global/session 选项，而不是每通道配置键。

## One-message followup

`/followup <message>` sends just that message as a new turn without changing the
stored queue mode. It waits behind active and already-queued work, stays separate
from collect batches, and bypasses pending-question answering. If the session has
no active or queued work, it starts through normal admission. The turn retains
its submitter and resolves current policy when admitted.

Queue acceptance appears only after enqueue succeeds. The Control UI shows it in
the input queue, without adding an agent reply. Other clients and channels retain
a textual acknowledgment. If the message starts
immediately, its start notice appears when execution starts, before the answer.
Rejected outcomes are reported separately, including when `drop:new` refuses a
`/followup`. Ordinary overflow drops stay silent to the sender on durable channels,
where the ingress ledger records the outcome; surfaces without that ledger retain
their queue-full feedback. A refused `/followup` reports that it was not queued, without
asking the sender to retry. Queue capacity, overflow, and cancellation rules still
apply. Gateway-backed chat and the local embedded TUI support this
command. See [Steer](/tools/steer#one-message-as-a-new-turn) for the contrast with
steering the active run.

## <a id="per-session-overrides"></a> 按会话覆盖

- 发送 `/queue <steer|followup|collect|interrupt>` 作为独立命令，以存储当前会话的队列模式。
- 选项可以组合：`/queue collect debounce:0.5s cap:25 drop:summarize`
- `/queue default` 或 `/queue reset` 会清除会话覆盖。

## <a id="queued-turn-cancellation"></a> 排队轮次取消

Accepted personal browser input keeps its initiating identity while queued. The
same signed-in person can stop it from another device if they still have access
to control the conversation. Another person's queued input keeps its own
cancellation authority, even when the conversation's assigned owner changes.

While a prompt sits in the followup/collect queue (for example a TUI or
webchat `chat.send` arriving while another turn is active), Gateway keeps a
**Gateway-owned cancel identity** for that client `runId` until the queued
content runs or is dropped. The identity follows a message moved into a
combined overflow turn.

一旦兼容输入被接纳为一个集合回合，最新的可取消输入将拥有客户端取消。取消旧的输入不再停止组合回合。原始操作员访问权限仍然控制执行：撤销该访问权限会取消收集的回合并阻止进一步的影响。

- 如果请求方已获授权（与活动运行相同的所有权规则），`chat.abort` 携带特定 `runId` 时，会在该轮次仍处于排队状态时取消它。
- `chat.abort` for a session without `runId` cancels **authorized queued turns
  first**, then aborts authorized active runs, including turns
  admitted or queued before their runner starts (such as OpenAI-compatible HTTP
  requests), as well as active channel replies. That order prevents queue drain
  from promoting work into a half-stopped session.
- 不经过逐请求方检查而清空整个会话队列，并不是多所有者会话的停止路径。
- A session-wide Stop selects current pending input once at cancellation,
  including input queued during its preparation. New prompts accepted after that
  selection keep their own cancellation and queue custody. If the stopped turn
  is still settling, the new prompt waits for that owner to finish before running.
  A `/stop` sent as a message also holds the new prompt until its reply is
  delivered and recorded, so the Stop exchange comes first in session history.
- 排队等待不会在 `sessions.list` 中被投影为活动代理运行，也不适用活动运行的超时语义；只有活动阶段才适用。
- 在执行之前过期或取消的排队请求仅解决该请求。其保存的输入保持标记为已取消；它不会结束活动回合、暂停其目标或向对话添加活动运行失败。
- 删除 Control UI 中的特定排队消息还会隐藏该待处理提示及其附件。取消记录可防止重新连接后重播。停止和超时取消保留其恢复消息。

After a successful session reset, an unsent follow-up reply retained for retry
still belongs to the original session generation. Recovery does not replay it
into the reset session. Recovery without a reset and replies to new turns
continue normally.

由 Gateway 支持的客户端（包括 `openclaw tui`）会转发运行中的提示，并让 Gateway 应用队列模式。Esc/`/stop` 使用会话范围的 abort，因此丢失本地句柄也不会让仍处于队列中的提示继续运行。

`openclaw chat` 和 `openclaw tui --local` 在嵌入式运行时中应用相同的四种模式。本地 `steer` 会在该运行时接受 steering 时注入到一个活动的嵌入式运行中，否则会变成 followup；`followup` 和 `collect` 仍然是本地待处理工作；`interrupt` 会在启动最新消息之前中止活动的本地运行。显式的 `/steer <message>` 命令不是本地模式命令。

<a id="scope-and-guarantees" />

## <a id="input-durability"></a> 输入耐久性

在网关确认之前，通过 `chat.send` 发送到现有会话的普通用户输入将存储在每个代理数据库中。这包括 Control UI、TUI、CLI、本机应用程序和 RPC 客户端。其他连接的客户端可以在等待时显示接受的输入，而无需等待新的代理轮流。在 `collect` 模式下，附加组合回合并标记其消耗的源输入发生在一次事务中。浏览器重新连接可以协调这些源输入，即使它错过了最终事件。

An unrelated announcement does not consume another active request's accepted input or include it
in its model context. The original request keeps that input, including inputs combined by collect
mode, for its own continuation.

聊天显示与发送者分开的记录的非 Web 客户端源，例如 `Alice · via CLI`。这些标签中省略了 Web 源，包括在还包含来自另一个客户端的输入的收集消息中。报告的应用程序名称描述了提交客户端；他们不建立人类身份或授予权限。收集的消息保留其贡献的客户来源，而没有记录来源的旧消息保留其现有的归属。

The accepted row owns the input until transcript consumption or a recorded terminal
cause, even if the Gateway crashes before a turn claims it. Each row retains its
original recovery source; startup rechecks that sender's current authority before
replaying queued, unconsumed input in FIFO order. A graceful shutdown marker
requests resumption of a running root turn; it is not the owner of queued input.

An input already committed to the transcript is not executed again by queued-input
recovery or a same-key resend. Inputs without a recoverable original source end
with a recorded `restart-unrecoverable` cause rather than silently disappearing.
Temporary authority or dispatch outages leave recoverable inputs queued for retry.
A fresh input for that session first retries the older queued inputs once. If the
outage persists, the fresh input receives a retryable refusal instead of overtaking
them. Other sessions remain available; no timer or background retry loop is added.
This preserves input, not execution permissions: Stop, reset, deletion, revocation,
and queue-policy refusals retain their recorded terminal causes and do not replay.
A relinquished follow-up retries through its original input recorder, or through
startup replay of that exact durable input. Both revalidate current authority.
A failed terminal settlement does not authorize a fresh same-key send to take over
the still-queued row.
Host sleep that preserves the process can continue the existing queue normally.

当队列尝试在代理轮流采用之前被放弃时，由持久入口保留的通道消息仍然是可重试的。放弃会在入口重试之前释放该尝试的入站和队列重复数据删除条目。已经采用或消耗的消息会保留重复抑制，因此传输重新传递不会重复其效果。

Queued channel input is adopted only after the session owner accepts durable
input and recovery custody. Preparation failures before acceptance keep ingress retryable;
failures after acceptance produce a terminal error reply without replaying the
input. Entering the session controller alone does not complete ingress.
Repeated preparation errors stop renewing the waiting heartbeat, allowing the
existing ingress watchdog to apply its retry and dead-letter policy. Normal
capacity waits keep their heartbeat.

Transient session admission conflicts follow the same ingress retry policy as
other retryable failures: by default, a message becomes eligible for dead-lettering
only after both eight failed attempts and 24 hours, with capped retry backoff. The
oldest pending message keeps its place ahead of later messages in the same lane.

## <a id="lanes-and-scope"></a> 车道和范围

- 适用于通过网关回复管线的所有入站渠道中的自动回复代理运行（WhatsApp web、Telegram、Slack、Discord、Signal、iMessage、webchat 等）。
- 默认车道 （`main`） 是入站转弯的流程范围内的；设置 `agents.defaults.maxConcurrent` 以允许并行多个会话。
- Heartbeat embedded runs use the bounded `cron-nested` lane for global admission so slow background work does not block inbound replies, while the configured heartbeat session controller still serializes work for that session.
- 可能存在其他通道（e.g. `cron`、`cron-nested`、`nested`），因此后台作业可以并行运行，而不会阻止入站回复。隔离的 cron 代理轮流持有 `cron` 插槽，而其内部代理执行则使用 `cron-nested`。共享非 cron `nested` 流保持其自己的通道行为。这些分离的运行仍归其本机运行时所有。
- 普通子代理执行使用`subagent:<immediate session>`。 `agents.defaults.subagents.maxConcurrent` 每个会话默认为 `8`；独立会话和嵌套协调器不共享这些插槽。单独的 `maxChildrenPerAgent` 入场限制仍然适用。 [Codex 原生子代理](/plugins/codex-harness) 使用 Codex 自己的调度程序。
- [Swarm](/tools/swarm) collector children use `subagent:swarm:<schedulerGroupKey>`, capped by the group's resolved `tools.swarm.maxConcurrent` (default `32`). They do not occupy their parent's ordinary sub-agent lane. An ordinary child spawned by a collector uses that collector's own sub-agent lane. Swarm's `maxChildrenPerGroup` and `maxTotalPerGroup` remain separate admission limits. Lane diagnostics identify the swarm lane and its group key.
- The session controller selects one turn at a time; retained source, delivery, and writer settlement can continue to fence its successor.
- 不依赖外部库或后台工作线程；仅使用纯 TypeScript + promises。

## <a id="background-work"></a> 后台工作

插件后台完成（包括 [dreaming](/concepts/dreaming)）以后台优先级使用网关的 `subagent` 通道。其并发性在插件和工作区中遵循 `agents.defaults.subagents.maxConcurrent`（默认值：`8`）。将其设置为 `1` 以一次运行一个完成。普通生成的子代理队列保留其每个生成会话的预算。

技能研讨会审核使用单独的后台预算，一次最多运行一项审核。

等待后台工作的调度程序本身并不占用此预算。只有已分派的工作通过完成或取消清理来保留一个槽，因此调度程序无法阻止它正在等待的子项。取消的排队工作在开始之前被删除；网关重新启动或运行时停用可防止过时的完成启动或返回结果。

Control UI **系统繁忙度**覆盖和`diagnostics.lanes`报告`subagent`行中的插件完成情况和`background`行中的创意工坊评论。后台所有者通道不会再次计入动态会话通道总数中。

## <a id="troubleshooting"></a> 故障排查

- 如果命令看起来卡住了，请启用详细日志，并查找 “queued for ...ms” 行，以确认队列正在被清空。
- 在`lane wait exceeded`中，`activeAhead`在条目排队时对活动任务进行计数； `activeNow` 在开始之前立即对它们进行计数。 `activeAhead=1 activeNow=0` 可以表示前面的任务刚刚完成，即使经过很长时间的等待。它不会建立泄漏槽。即使诊断抛出异常，准入失败和已完成的任务也会释放其插槽并排出排队的后继任务； `lane task diagnostics failed after settlement` 标识在其调用者解决后其完成记录失败的任务。
- The operation-owned watchdog observes native progress and real wait deadlines independently of diagnostic logging. A stalled turn requests cancellation of its captured native attempt; unresolved cleanup continues to fence the next turn.
- 当启用诊断时，对于那些在内置警告阈值之后仍停留在 `processing` 状态、且未观察到回复、工具、状态、阻塞或 ACP 进度的会话，会根据当前活动分类：
  - Completing a message dispatch does not make an active run idle. A steer handed to a running tool leaves the session `processing`; the tool remains visible as `activeWorkKind=tool_call` until it finishes.
  - 有近期进度日志的活跃工作归类为 `session.long_running`。有所有权的静默模型调用也会保持为 `session.long_running`，直到内置中止阈值，因此不会过早将缓慢或非流式提供方报告为卡住。
  - 活动工作，没有最近的进度日志，如 `session.stalled`；拥有的模型调用、阻止的工具调用和停止的嵌入式运行在中止阈值或之后切换到 `session.stalled`。无所有者的陈旧 model/tool 活动不会像长期运行那样隐藏。
  - `session.stuck` 保留用于可恢复的过时会话簿记，包括具有过时无主 model/tool 活动的空闲排队会话。
  - Incoming messages waiting for admission are `waiting`, not `processing`. Diagnostics ask the controller to reconcile stale bookkeeping when no run owns it: runnable mailbox work is woken, while queued input or retained cleanup stays visibly `waiting`. Reconciliation preserves queue counts and never releases writer custody. The controller watchdog owns active-run recovery. A timeout requests cleanup but never proves that a writer has stopped.
  - 没有语义进展的重复模型请求共享一个停滞时钟，从第一次重试开始。因此，达到其输出限制的长初始响应会为纠正请求留下完整的恢复窗口。成功完成的嵌入式工具会在其当前运行所有者下重置时钟，即使封闭的响应稍后达到其输出限制也是如此。失败、被阻止或已退休的所有者工具不会重置它。新的传输字节或稍后的重试不能无限期地更新它。恢复在中止之前重新检查证据，尊重拥有的工具和提供者重试期限，并让现有的运行所有者在队列耗尽之前解决。
  - Repeated warning lines back off while the session remains unchanged. Watchdog progress, recovery deduplication, and cleanup remain owned by the exact operation, independent of the diagnostic heartbeat.
  - When recovery aborts an interactive turn before it replied and its request is already saved in the transcript, OpenClaw attempts one continuation instead of immediately asking the user to retry. When the next queued follow-up is from the same sender and route (for example a `chat.send` with `queueMode: "followup"`), it takes over the outstanding request; otherwise a recovery turn starts on the stalled turn's route. The recovery reply is delivered the same way as any queued follow-up from that source; a Web UI (`chat.send`) recovery arrives as its own run in the chat. Group-thread participant turns get the notice instead, because queued participant replies have no delivery owner. Both use the existing transcript and any newer message to finish and verify the outstanding request, reconciling pending actions without repeating completed work, or report a blocker. Other senders' queued messages and channel messages that arrived during the stalled turn run afterwards as their own turns. The "stopped making progress" notice is the last resort if that continuation also stalls or cannot be scheduled, including when the original request was not yet saved. Heartbeat and cron turns are unaffected.

## <a id="related"></a> 相关内容

- [Session controller](/concepts/session-controller) - scheduling ownership and lifecycle invariants
- [代理回路](/concepts/agent-loop)
- [会话管理](/concepts/session)
- [转向队列](/concepts/queue-steering)
- [转向](/tools/steer)
- [重试策略](/concepts/retry)
