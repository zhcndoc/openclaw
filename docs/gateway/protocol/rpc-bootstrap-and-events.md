---
summary: "会话列表引导程序、常见事件系列以及节点帮助程序和执行生命周期合约"
read_when:
  - "在一次订阅调用中引导会话列表"
  - Subscribing to a gateway event family
  - "实现节点帮助器方法或 exec 生命周期处理"
title: "网关协议会话引导和事件"
sidebarTitle: "引导程序和事件"
doc-schema-version: 1
---

客户端如何在一次调用中引导会话列表、公共网关事件系列以及节点帮助程序和执行生命周期合约。

## <a id="session-list-bootstrap"></a> 会话列表引导程序

使用非空 `sessions.list` 参数对象（例如 `{ limit: 60, ownerFirst: true }`）调用 `sessions.subscribe`，以在一个请求中订阅并加载初始名单。成功的 WebSocket 响应具有有效负载 `{ subscribed: true, list }`，其中 `list` 是正常的 `SessionsListResult`。使用 `{}` 进行调用会保留仅确认响应 `{ subscribed: true }` 并且不会读取快照。列表参数选择快照；它们不会过滤连接的会话事件订阅。

`sessions.subscribe` also accepts `includeMessageBodies: true` to retain complete
roster `session.message` bodies on that connection, or `false` to release that
preference. Omitting the option preserves the current preference. This option
alone returns the acknowledgment without reading a list. Clients can set the
initial preference with `includeSessionMessageBodies: true` in `connect`.

The web Control UI advertises the additive `roster-message-bodies-optional`
connect capability. For these clients, the Gateway omits only `message` from a
visible `session.message` when the connection has no exact subscription for the
resolved session and agent, and has not requested `includeMessageBodies`.
Every exact subscription counts, including narration, approvals, and any
`subscriptionId`. The event name, routing, message ID and sequence, run and
ownership receipts, clocks, full session row, and ancestor coverage remain
unchanged. Rows still use the connection's negotiated row codec. Clients without
the capability, including native apps, continue receiving complete messages.
Diagnostic event logs on opted-in roster-only clients consequently omit bodies.

The Control UI plugin host retains complete roster bodies while any plugin has
an `onEvent("session.message", ...)` listener. Listeners present before connect
set the initial preference; runtime registration requests it with
`sessions.subscribe`. Plugin delivery begins once the Gateway confirms full-body
delivery for the connection. Bodyless frames already in flight are delivered to
core UI consumers but never to plugin listeners. Removing the last listener
releases the preference without reconnecting. Pending shared-reader canvas
widgets retain their own exact subscription, including while parked, until their
document loads or their lifetime ends.

列表视图可以传递 `rowMode: "compact"` 以省略重复的仅详细元数据：`contextWindows`、`contextWindowDefault`、`thinkingLevels`、`thinkingOptions`、`thinkingDefault`、`toolOverrides`、`providerReview`、 `nativeRuntimeConsent`、`contextBudgetStatus`、`agentRuntime` 和 `pluginExtensions`。返回的每一行都带有`rowMode: "compact"`；这些遗漏意味着未要求提供详细信息，并且不得清除先前承认的详细信息字段。使用 `sessions.describe` 或完整的 `chat.history.sessionInfo` 了解详细信息。省略 `rowMode` 将保留完整的行合同。标题、预览和活动回顾丰富内容仍然由其现有的包含标志控制。

侧边栏请求 `rowMode: "sidebar"` 保留导航、身份、未读、运行、放置和成员身份事实，同时省略执行设置和使用。重复显示对象在响应的 `sharedFacts` 数组中发送一次。行的可选 `sharedFacts` 包含该响应本地数组的索引；在将其与缓存状态协调之前，将这些部分对象合并到行中。该行自己的字段优先。侧边栏投影之外的字段是未请求的，而不是删除收据，就像紧凑行一样。其他客户端可以继续请求紧凑或完整的行，而无需解码共享事实。

侧边栏回复包括不透明的 `rowsRevision`。当授权行未更改时，客户端可以在同一查询上将其作为 `ifRowsRevision` 发送，以接收 `rowsUnchanged: true` 和空 `sessions` 数组。计数、默认值和构面仍然描述当前的完整窗口。

Compact and dashboard callers can opt into the same shared-fact and conditional
row contract by sending `ifRowsRevision: ""` on the initial read. Subsequent reads
send the returned revision, scoped to the same query and connection. Omitting
`ifRowsRevision` preserves their ordinary full row arrays without shared facts.

Clients that also accept row deltas send `ifRowsRevision: "delta:<revision>"`.
When that query's previous row identities are still retained, `sessions` contains only
changed or inserted rows, and `rowsDelta` contains `baseRevision` and `order`.
Expand response-local shared facts, concatenate the cached base rows with those
changed rows, then select the complete window by the integer indexes in `order`.
Omitted base rows are removed; repeated raw keys across agents remain distinct. `count`
still counts the complete window, including owner-first rows. Require a matching
base revision before applying a delta. Revision misses, retired views, and reads
without a useful delta return the normal full row array. Current authorization
and selection always precede this comparison. The Gateway retains up to 32 prior
identity vectors per bounded query view, including across runtime activity and selection
revision updates such as membership changes. A selection revision refreshes the
current selection without discarding previously served comparison identities.
Each historical vector stores its revision and eight-byte numeric row identities;
it does not retain the old row objects or their encoded JSON.
Configuration, identity, and explicit selection resets retire the view and its history.
Views are retained in least-recently-used order, with limits of 512 cache slots
(selection and row presentation use separate slots) and 32 MiB of estimated
retention per projection. The estimate counts history identities, current row
references and cached row/fact encodings, serialized array buffers, selection and
partition entries, query keys, and view overhead. Shared current row encodings are
counted once per projection, while packed replies are charged per view. Selection
vectors charge eight bytes per reference to an upstream-owned entry pair;
facet and map records retain a larger per-record estimate. Selection
refreshes remove superseded filtered partitions and their byte charges together;
unchanged partitions remain reusable. This accounting does not depend on garbage
collection. This is a
retention estimate rather than whole-heap
attribution. A response exceeding the budget is
served without retaining its baseline. Eviction does not change authorization
or selection; a later read can return full rows to establish a new baseline.

此模式是可选的：裸修订令牌永远不会接收增量，较旧的网关将前缀令牌视为未命中并返回完整行。

Control UI 列表请求使用有界诊断 `source`：`sidebar`、`dashboard`、`activity`、`sessions-page`、`chat-pane`、`agent-roster`、`command-palette` 或`skill-workshop`。源不会改变选择或访问。列表和事件行包括 `hasBoard`（准备好的仪表板成员身份事实），因此仪表板库可以应用行更新，而无需再次枚举其页面。展开会话页面上的紧凑行可通过 `sessions.describe` 读取其完整详细信息。行还包含 `childOwnerSessionKeys`，这是网关的 `spawnedBy` 过滤器使用的当前保留所有者。这些收据包括运行时控制器和导航所有权，通过同一所有者过期，并让子窗口应用事件，而无需在浏览器中重新实现保留规则。

网关在投影列表之前注册订阅。客户端在发出请求之前必须侦听 `sessions.changed`：事件可以在构建快照时到达。将这些事件与响应进行协调，并在需要时发出尾随 `sessions.list` 刷新，包括当事件仅使缓存列表无效时。重新连接需要新的订阅和快照。

网关将持久会话元数据保留在内存中，并在正常启动完成之前完成其初始行具体化。一旦网关准备好，重新连接的客户端就可以读取初始名册。提交的所有者更改会增量刷新受影响的行；响应消耗当前行事实，没有过时窗口。键控描述、解决方案和聊天启动会准备其请求的行，而无需等待批量刷新。新接纳或替换的存储加载其元数据一次，并且当其存储离开当前拓扑时行消失。每个响应都会应用当前查看者的可见性和当前活动时间。等效的查看器共享不可变的行表示和编码的行字节，直到他们的投影事实发生变化； `snapshotAt` 保留行的采样时间。在重用之前会检查运行时权限、权限更改和时钟到期事实。相同身份、共享策略和查询的 WebSocket 视图还共享当前行发布中的选择和构面。依赖于实时运行、时钟窗口、子保留或搜索的查询会为每次读取再次选择。每次读取都会呈现当前行；未更改的行共享其数组和组装的 JSON 字节。进程内调用者保留自己的选择和行包装器以进行授权丰富。

常驻行使用存储的标题和用法。可选的消息预览和终端后备模型元数据通过有界只读后台记录读取进行填充；他们可能会缺席早期响应。前台请求优先。这些读取不会恢复冷存档、解析超大消息、调用模型或更改存储的元数据或会话活动顺序。丢失的历史标题和旧版 ACP 密钥只能由 `openclaw doctor --fix` 修复。在正常使用记录器记录之前，丢失的使用情况将一直不存在。

两种方法都接受 `activeOnly: true` 在分页之前选择当前正在运行或排队的会话。活动来自实时运行时所有者，而不是存储的状态标志。当选项被省略或为 false 时，普通列表行为不会改变。仅活动结果包括每个可见代理拥有的 `global` 和 `unknown` 会话及其原始密钥和捕获的 `agentId`；呼叫者通过代理、密钥和 `sessionId` 一起识别行。文字 `agent:<id>:global` 和 `agent:<id>:unknown` 会话保持不同的行。仅活动的原始哨兵行省略了可选的 `childSessions` 和 `hasActiveSubagentRun` 字段；使用 `hasActiveRun` 进行直接活动。正常权限、archive/inclusion 过滤器和页面限制仍然适用。 Sessionless/internal 运行在会话索引之外。

Subagent child rows carry an optional `subagentRunState` from the subagent
registry's current run for that child: `active` (running or queued), `paused`
(the run called `sessions_yield` and waits for a continuation, either a message
or its own children's results), `interrupted`, or `historical` (ended). A paused
row keeps the `status` and `endedAt` its yielded turn recorded, usually
`done`, so clients that do not know `paused` keep their current presentation.
Clients that show a paused child should check `subagentRunState` before
`status`, and should still let `hasActiveRun` win: a separate follow-up turn can
run in a child whose delegated task stays paused. A continuation, completion,
kill, or settlement replaces or clears the pause and publishes the row through
`sessions.changed`; the pause survives a Gateway restart because the task can
still be continued. The row exposes no acknowledgment text or other child
content. `sessions.changed` events carry the same field. Rows without a
subagent run omit it, and the `dashboard` row mode does not include it.

两种方法都接受 `ownerFirst: true` 将最多 60 个匹配的查看者拥有的行（或 `limit`，当较小时）添加到正常的首页，并通过会话密钥进行重复数据删除。这仅适用于 `offset` 为零或省略时；后面的页面使用正常的分页。拥有的行必须通过与共享页面相同的可见性和列表过滤器。网关从经过身份验证的连接解析查看器；客户端提供的身份不会选择这些行。如果没有经过身份验证的查看者身份，或者当 `ownerFirst` 为 false 或省略时，列表将使用正常排序。

共享页面仍确定 `limitApplied`、`offset`、`nextOffset`、`hasMore` 和 `totalCount`。预置行可能会使 `sessions.length` 和 `count` 超出共享页大小。使用`nextOffset`通过会话密钥跨页推进和去重行；不要从显示的行数中得出下一个偏移量。

## <a id="session-message-subscriptions-and-narration"></a> Session消息订阅和旁白

`sessions.messages.subscribe` 订阅会话实时消息的一个连接。其`key`和可选的`agentId`选择会话；这与上面的广泛名册订阅是分开的。对于完整的 `chat` 和 `agent` 流，请省略 `mode`，包括前台脚本和由另一个客户端启动的运行的被动视图。重复请求会替换该观察者的订阅模式。 `sessions.messages.unsubscribe` 删除由相同可选 `subscriptionId` 标识的观察者；省略选择遗留观察者。订阅确认包括标准化的 `key` 和解析的 `agentId`。客户端为以后的 `global` 请求保留已解析的所有者，其密钥本身并不能识别代理。 SDK 为每个有线观察者发送一个稳定的不透明 `subscriptionId` 并将其包含在重新订阅和取消订阅请求中。对于一个连接和会话上的多个 ID，全流兴趣优先，直到其最后一个所有者释放；当任何所有者请求时，批准仍保持启用状态。取消订阅观察者会重置连接的文本基线；剩余的观察者在仅附加传递恢复之前收到完整的快照。省略 ID 会保留旧的单观察者行为。旧版客户端仍与更新后的网关兼容；更新的 SDK 的所有权字段需要更新的网关。

Foreground readers can include `initialHistory` to receive the first `chat.startup`
snapshot in the same acknowledgment. It accepts `cursor`, `knownState`, `limit`,
`maxBytes`, `toolResultMaxChars`, and `inputRunIds`; the subscription's normalized
session and agent select the transcript. The Gateway admits the observer before
reading history, so subsequent live events cover activity after the snapshot.
The response adds `initialHistory: { ok: true, payload }` or
`initialHistory: { ok: false, error }`. A history error leaves the successful
subscription active: retry the history read or release the returned observer.
Clients that omit `initialHistory` keep the existing acknowledgment shape. This
optional request requires a Gateway that supports it; it does not change wire
protocol v4.

背景叙述消费者声明`mode: "narration"`。网关用 `session.narration` 快照替换其令牌级 `chat` 增量和原始 `agent` 助理事件。每个快照包含`sessionKey`，可选`agentId`，`runId`和`text`：当前可见助手尾部最多16,384个字符。在尾部有界之前，隐藏的推理和内部上下文被删除。空的 `text` 撤回了之前的叙述。消费者可以从该文本中得出紧凑的一行，而无需重建令牌增量。

The first text update can arrive immediately. Subsequent snapshots arrive at
most once every two seconds per session per connection, using the latest text
without postponing the pending deadline. Terminal chat events flush the last
snapshot immediately before the terminal event, including final text corrections
or retractions; this final flush is exempt from the two-second interval.
Newer tool activity or a change of run discards pending older text, so a delayed
snapshot cannot replace a newer tool line or switch the sidebar back to an older run.
Lifecycle, status, tool, final, abort, and error events retain their existing
delivery. Narration-only tool events retain identity, phase, error and visibility
metadata, but omit `args`, input `diff`, `partialResult`, and `result` bodies.
Tool progress still arrives through activity items. Opening the session admits
full streams before fetching history; persisted tool cards retrieve complete
output on demand through `chat.message.get`. Full subscribers and clients that
omit narration mode retain the existing tool payloads.
Raw thinking streams and in-progress preamble or answer-candidate text
are omitted; item completion and answer selection still arrive. Approval events
still require `includeApprovals: true` and the normal
approval authority. Queued narration is discarded on unsubscribe, mode changes,
connection retirement, or run retirement, and delivery rechecks current access.

网关客户端 SDK 在本地所有者之间共享匹配的会话地址。网关还结合了独立识别的观察者，这些观察者解析为相同的订阅密钥。如果任何业主要求全流，则交付保持全流；只有在最后一个完整所有者释放它之后，它才会返回叙述。共享前台订阅的旁白使用者还必须接受完整的流事件。 Control UI 在获取历史记录之前等待前台准入，因此快照涵盖启用完整流之前发出的活动。

捆绑的 Control UI 声明侧边栏兴趣的叙述意图。它的版本锁定到其网关并在升级时重新加载。共享 Apple 聊天客户端使用默认的完整模式进行前台会话； Android 和 TUI 保留了广泛的事件交付功能。现有的 SDK 呼叫者和省略 `mode` 的旧客户端保留完整的流。因此，免于构建许可的自定义 UI 根、开发 UI 和跨源 UI 可以保留完整的流叙述，直到更新。这是一个附加协议 v4 合约，没有功能协商或协议版本更改。

## <a id="common-event-families"></a> 常见事件族

- `socket.drain`：会话列表和匹配消息订阅者的会话重置（`reset`或`new`）或删除（`delete`）通知。有效负载包括 `sessionKey`、`reason`、`ts` 以及 `agentId` 和 `sessionId`（如果可用）。它遵循与其他会话事件相同的会话访问检查；具有 `session-scoped-events` 的客户端仅在其订阅的会话中收到它。这是尽力而为的缓存失效，而不是任务完成、WebSocket 传输消耗或持久交付收据。重新连接后协调状态。

- `chat`：UI 聊天更新，例如 `chat.inject` 和其他仅转录聊天事件。 `state: "delta"`负载携带`deltaText`中的附加。交付给运行接收者的第一个文本框架还包括完整的 `message` 快照，包括接收者在运行中附加或重新连接的时间。稍后附加帧省略 `message`。提供的快照是权威的，并且已经包含`deltaText`；不要将增量追加两次。无前缀替换设置 `replace=true` 并使用 `deltaText` 作为整个替换文本，包括一个空字符串以将其清除。需要新基线的替换以及画布或介质更改包括完整的快照。客户端在普通文本附加中保留非文本消息块。最终事件、中止事件和错误事件保留其现有的完整消息和有意消息省略语义。待处理的追加按顺序连接；工具和终端边界在结算前刷新待处理文本。失败的运行 （`state: "error"`） 可能包括 `errorDetail` 以及粗略的 `errorKind` 和人类可读的 `errorMessage`。该封闭对象有七个可选字段：`provider`、`model`、`failoverReason`、`providerRuntimeFailureKind`、`providerErrorType`、`httpStatus` 和 `providerErrorMessagePreview`。字符串的上限为 300 个字符； `httpStatus` 是一个从 100 到 599 的整数。详细信息来自失败尝试的经过清理的提供程序观察，而不是来自重新解析面向用户的消息。预览经过凭据编辑，并且可能比协议上限短。 `errorDetail` 中绝不会包含原始主体、原始预览和诊断哈希值。在没有提供者观察的情况下运行省略它；成功和取消的事件不包含它。这是一个附加协议 v4 字段。
- `agent`: assistant text events use `data.delta` for appends. Optional `data.text`
  is an authoritative snapshot of that assistant item and already includes the
  delta. The first delivered text event, replacement/item boundaries, and media
  updates retain snapshots where needed. Honor `data.replace`, including empty
  replacements, and keep assistant item text separate from the display-projected
  `chat` stream. Subscribe to one text projection for a display; consuming both
  streams into one accumulator duplicates output. In-process agent observers
  retain their cumulative-text contract.
  Non-tool agent events carry run/session identity and stream data, without a
  session-row snapshot. Use `sessions.changed` and `session.message` for roster
  metadata, including when observing channel-routed runs through an exact
  session subscription.
  A client that renders assistant text solely from `chat` can advertise
  `chat-only-assistant-text` in its connect `caps`. The Gateway then omits
  text-bearing `agent` events with `stream: "assistant"` from that connection,
  including foreground and background narration subscriptions. Other agent
  streams (tools, items, usage, run status, lifecycle, plans, and approvals),
  assistant events without text, and the `chat` stream are unchanged. Filtered
  frames do not consume connection sequence numbers. Clients without the
  capability keep both projections; native clients that display current-item
  agent text separately from cumulative chat text should not advertise it.
- `session.message`, `session.operation`, `session.tool`: transcript, in-flight
  session operation, and event-stream updates for a subscribed session.
  `session.tool` carries the tool event's run identity, session address, sequence,
  timestamp, and `data`; session-row metadata arrives through `session.message`
  and `sessions.changed`. Exec tool results and updates retain their bounded
  text in `content`, omitting the redundant `details.aggregated` output when text
  content is present. Results with no text content retain bounded aggregated
  output. Live `dispatch_action` results omit the raw target-result and tool
  mirrors from `details`, keeping the existing bounded display content and
  other details. Stored transcripts and internal tool-result callbacks keep the full
  output; recipient subscription and native delivery rules are unchanged.
- `session.narration`：用​​于具有叙述意图的订阅的有界助理文本快照，如上所述的节奏和设置。
- `session.approval`：针对明确选择加入的精确会话订阅者，提供经过清理的待处理和终止审批事实。子审批使用持久化的祖先受众；事件不会修改聊天记录或唤醒代理。
- `session.observer`：安全实时会话标题和状态摘要。模型编写的序言可以立即更新标题；实用新型评估稍后会在可用时取代它。 Web、iOS 和 Android 使用相同的运行范围摘要。实用新型答复可以将 JSON 摘要包装在一个普通或 `json` Markdown 围栏中；周围的散文和无效的摘要字段将被拒绝。如果重复的无效回复使观察者无法运行，则警告会包含最后拒绝的回复的经过编辑的、空格折叠的前缀，上限为 160 个字符。可选的`sessionId`和不透明的`lifecycleRevision`标识会话生命周期； `lifecycleRevision` 在第一次复位之前可以不存在。在该生命周期内，修订会随着运行而增加，但可以在重置后重新启动。 `/clear` 保留 `sessionId` 并更改 `lifecycleRevision`。仅当摘要的确切 `runId` 出现在 `activeRunIds` 中时，客户端才会显示其标题或检查器链接。
- Committed transcript presentation is bounded per exact session/store/lifecycle.
  If one publication is still executing, queued message notifications for the same
  known lifecycle can collapse into one `sessions.changed` event with
  `phase: "message"` and no `messageId` or `messageSeq`. Refetch history on that
  invalidation; the durable transcript still contains every committed message.
  Executing publication, other sessions, and live-source completion obligations
  remain independent. Unknown legacy ownership and pending assistant errors are
  not coalesced. A collapsed notification does not claim individual message
  delivery, so unpublished assistant text retains its existing live fallback.
- `sessions.changed`: session index or metadata changed. Keyed changes carry the
  affected row in `session`, presented for that connection. Nested rows in
  `sessions.changed` and `session.message` use the same full prepared metadata,
  viewer permissions, and clock as `sessions.list` with title, last-message,
  and activity-summary enrichment enabled. This adds catalog-backed fields such
  as thinking options and replaces legacy model aliases with standard model IDs
  in event rows. The Control UI applies these rows locally to existing roster
  members, so their values match the list. An explicit model, account, or runtime
  selection can also mark the event with `catalogChanged: true`.
  Full rows can include `sessionModelRevision`, which changes with saved model,
  account, runtime, and lifecycle inputs, independently of title and activity.
  Visible Control UI panes retain matching model catalogs and refresh changed
  selections immediately. Missing revisions and explicit `catalogChanged` hints
  still invalidate the catalog. Session events retain the agent's command list;
  `chat.metadata.changed` invalidates commands unless `commandsChanged: false`.
  Usage-only and model-only publications leave commands available without another
  metadata RPC.
  Successful usage-cache refreshes publish the latest `usageUpdatedAt` for each
  agent at most once per 500 ms collection window. The underlying commits and
  usage reads remain immediate. A refresh failure first publishes that agent's
  pending success, then its failure receipt, so clients retain the last successful commit.
  Model, authentication, and command invalidations do not use this window.
  Top-level lifecycle and capacity fields
  remain event receipts, including explicit clearing values. When a nested row
  omits an optional field, honor its top-level clearing tombstone; nested values
  take precedence when present. Merge an existing
  roster member's snapshot locally when the query's membership and pagination
  window remain valid. The Control UI reuses lifecycle and ordinary `patch`,
  `participants`, `placement`, `send`, `steer`, `agent.run.started`, `agent.input.settled`, `run-capacity`, and
  `chat.title` snapshots for held rows with unchanged identity, archive,
  pin, owner, and parent facts and nondecreasing recency. Keyed `sessions.changed`
  and `session.message` publications also carry `ancestorSessions`, an array of
  full rows for the affected navigation, control, requester, and swarm ancestors,
  and may carry `ancestorSessionRefs` for unchanged ancestor presentations already
  delivered on that connection. References never appear inside `ancestorSessions`.
  The projection walks existing parent references up to the roots,
  deduplicates physical row identities, and stops cycles. Each ancestor passes
  the same per-viewer visibility filter and presentation as `sessions.list`;
  invisible intermediates do not prevent delivery of visible ancestors above them.
  The two arrays together contain at most 64 ancestors. If an ancestor cannot be
  resolved or the traversal exceeds that bound, both fields are omitted so clients
  retain authoritative refresh behavior. The presence of `ancestorSessions`
  certifies complete visible ancestor coverage across both arrays; an empty array
  certifies no visible ancestors only when `ancestorSessionRefs` is also absent or
  empty. These are additive protocol-v4 fields; they do not change subscription
  scope or list membership and require no capability negotiation.
  Full ancestor rows carry an opaque `ancestorRevision`; each reference contains
  `key`, `revision`, and `snapshotAt`, with `sessionId` and `agentId` when present
  on the full row. Before adding the revision tag, the Gateway compares the exact
  connection-specific presented row, excluding only `snapshotAt`. A reference
  certifies that the presentation identified by `revision` remains unchanged.
  Clients retain a referenced row only when they still hold that exact admitted
  presentation with matching identity, then advance its clock without changing
  its other facts. The Control UI binds the revision to the immutable admitted
  row only after confirming that its facts match the full presented row. A list
  replacement or local row change loses that proof, even if its sampling clock
  happens to match. Missing rows, generation or revision mismatches, and uncertain
  presentation ownership require the existing authoritative refresh path.
  The Gateway bounds this per-connection record and sends full rows after first
  delivery, a successful legacy list read, reconnect, resubscribe, reset/delete, changed presentation or visibility,
  eviction, or uncertain delivery. Unsubscribe and disconnect clear the record;
  session deletion invalidates remembered ancestors.
  Recap-only (`reason: "activity-summary"`) events keep their ancestor payloads,
  but full rows in those events retire the corresponding reference records:
  shared rosters may skip recap admission. The next ordinary event supplies full
  rows again; unchanged references already held by the client remain reusable.
  Older web clients ignore the additive reference field. Because `ancestorSessions`
  contains full rows only, they cannot apply a reference as a partial row and erase
  held fields. Missing ancestor snapshots cause their existing authoritative
  `sessions.list` refresh. Bundled same-origin Control UI build admission prevents
  version skew; custom roots, development UIs, and cross-origin clients can use
  this correct but slower path. Native Apple and Android clients, the TUI, and
  the SDK do not reconcile ancestor rows and retain their existing behavior.
  Clients apply the child and held full ancestor rows together, honoring each row's
  identity and clock. In full snapshots, omitted optional row facts
  clear previously held values, including child links, swarm summaries, and
  descendant-running flags. Non-null legacy top-level row fields do not fill
  omissions in a complete, viewer-filtered row. Explicit null clearing receipts
  and separate lifecycle receipts remain effective. The existing optional title/preview enrichment and
  thinking-metadata preservation rules still apply.
  The Control UI coalesces an authoritative
  refresh for missing rows or snapshots, broad/keyless changes, `catalogChanged`,
  filters whose membership cannot be established from row facts, incomplete ancestor snapshots, and uncertain boundaries (including owner-first rows
  promoted into the shared page). Events overlapping a roster read retain a
  trailing refresh so its response cannot lose an update. A retained list with a
  read error also refreshes on the next relevant event. Profile identity, runner
  availability, and loaded cron bindings can produce broad invalidations.
  Activity-summary-only publications update opted-in Activity consumers; shared
  session and agent rosters do not refetch for those recap-only changes.
  Ensuring an already-current recap does not announce an updating/current cycle.
  Held row updates preserve unfiltered and dashboard-filtered windows without
  refetching; title and preview enrichment flags do not change membership.
  Healthy row traffic retains one fallback read after at least 60 seconds.
  Dashboard pagination belongs to the shared roster window, which keeps loaded
  pages across row updates and coalesces simultaneous reads for the same query.
  Child windows use the Gateway's ownership receipts and complete parent child
  lists. Certified excluded ancestor rows can be skipped; references require an
  admitted current row from the connection's shared provenance owner.
  The sidebar owner-count facet also retains its aggregate when admitted old and
  new row facts prove unchanged contributions. Running state, ownership, sharing,
  archive, or uncertain filter changes still require an authoritative count read.
  Prepared row publications yield between bounded slices during bursts. Pending
  activity-summary updates for the same session generation share the latest
  snapshot within a 750 ms window, leaving headroom for delivery within one second.
  The deadline stays fixed during continuous
  activity; lifecycle, capacity, transcript, deletion, and clearing receipts remain
  immediate and distinct. Live activity indicators use those separate events,
  not recap delivery. Publication rechecks row readiness after each yield. Accepted recap
  notifications outlive the compaction or scheduler work that triggered them.
  Queued session-change notifications also survive completion or cancellation of
  the request that committed the change, so connected clients still receive the row.
  Shutdown stops new notifications and joins admitted publications before closing
  clients and disposing their projection.
  Authorized incognito descriptions and events use the same row presentation from
  transient process-local state. Incognito rows remain excluded from the session
  roster, and queued events cannot cross a reset or database replacement.
  Tool/progress events keep delivering while rows refresh; their optional row
  metadata can be absent until ready. Full roster rows remain guaranteed on
  keyed `sessions.changed` and `session.message` snapshots.
  Active-run fields use the
  same aggregate and complete-exact semantics as `sessions.list`; `activeRunIds: null`
  clears cached exact identities to unavailable, omission leaves the cache unchanged,
  and an array replaces it. Delete notifications from `sessions.delete` and incognito
  reset carry the removed generation's `sessionId`, without a current-row snapshot.
  Clients must not delete a replacement with a different ID. A key-only delete event
  or a rowless global notification invalidates the saved session list; it does
  not identify the current generation as deleted.
- `presence`: system presence snapshot updates, or keyed resets/deltas for clients
  advertising `presence-deltas`. See [presence deltas](/gateway/protocol/presence#opt-in-presence-deltas)
  for version matching, ordering, and full-snapshot recovery.
- `tick`：周期性 keepalive/liveness 事件。
- `health`：网关健康状态快照更新。
- `heartbeat`：心跳事件流更新。
- `cron`: cron run/job change event with the changed job's identity and attention
  state. The optional `job` contains `id`, `name`, `agentId`, `enabled`,
  `updatedAtMs`, and the next/last run, running, and auto-disable fields in `state`.
  Job definitions, run summaries, diagnostics, and delivery traces are omitted;
  use `cron.get`, `cron.list`, or `cron.runs` when displaying those details.
  Internal `cron_changed` plugin hooks still receive the full job snapshot.
  A `finished` event already carries the next-run time; clients should not expect
  a duplicate `scheduled` event for that same schedule. Quiet trigger evaluations
  still publish `scheduled` when they advance the schedule without a completion.
- `cron.inventory.changed`: payload-free notice after a committed cron definition
  change, including add, update, retarget, remove, and enable/disable changes.
  It reaches every operator connection admitted to read cron, including readers
  who can no longer see a retargeted job. It contains no job ID, session, or job
  content; clients refresh only their own authorized inventory. Normal runtime
  `started`, `finished`, and `scheduled` events do not invalidate inventory.
  State-only `updated` publications and unchanged declarative saves also stay
  quiet. A run that actually disables a job publishes a definition invalidation;
  completing an already-disabled job does not. The same committed-definition
  comparison gates `sessions.changed` with reason `cron-binding`, including
  both old and new bound sessions on retarget. Known jobs consume runtime facts
  locally; unrelated unknown job IDs do not require a list read.
  Support is advertised in `hello-ok.features.events`. Clients using this
  contract debounce invalidations, share inventory reads by connection and query,
  and defer hidden views until they become visible. When the event is absent
  from the catalog, retain the older `cron`-event refresh behavior. The notice
  uses the ordinary per-connection sequence and slow-client gap recovery.
- `shutdown`：网关关闭通知。
- `node.pair.requested`／`node.pair.resolved`：节点配对生命周期。
- `node.invoke.request`：节点调用请求广播。
- `device.pair.requested` / `device.pair.resolved`：配对设备审批生命周期。
- `device.pair.setup.completed`：精确的设置代码切换完成，范围为`operator.pairing`。
- `device.pair.setup.deliveryUncertain`：重放安全设置代码退役，其凭证响应传送无法确认，范围为 `operator.pairing`。
- `voicewake.changed`：唤醒词触发配置已更改。
- `plugins.changed`：插件运行时发布已完成。负载为`{ generation }`；刷新 `plugins.list` 以协调安装状态和运行时状态。
- `config.changed`：配置写入已持久化（负载携带配置路径、新快照哈希和时间戳——从不携带配置内容）。按操作员读取范围限定；客户端通过 `config.get` 刷新。
- `skills.changed`：网关使其技能快照失效后，连接、技能目录、配置或资格发生更改。负载的`reason`为`watch`、`watch-unavailable`、`manual`、`remote-node`、`config-change`或`workshop`。被动磁盘更改在后台发现传递后发布（大约每分钟一次）；刷新后立即发布明确的技能更改。操作员读取范围；客户端通过`skills.status`刷新。
- `exec.approval.requested`／`exec.approval.resolved`：exec 审批生命周期。
- `plugin.approval.requested`／`plugin.approval.resolved`：plugin 审批生命周期。

## Session event row deltas

The web Control UI advertises `session-row-deltas` in connect `caps`. For that
connection, full `session` and `ancestorSessions` row slots in `sessions.changed`
and `session.message` use either `{ key, agentId?, version, full }` or
`{ key, agentId?, base, version, set, remove }`. Other clients retain the existing
payloads. Ancestor references, top-level receipts, and message bodies are unchanged.

Web clients also advertise `session-event-field-refs`. Together with
`session-row-deltas`, this allows duplicate envelope values to be replaced by
`sessionFieldRefs`: an array of zero-based indexes into the decoded `session`
row's own field names sorted in JavaScript's default string order. Undefined
fields are omitted, just as in JSON. Each index restores the matching field and
value to the envelope; only equal values are referenced. Fields with different
values, including clearing receipts absent from the row, remain explicit.
Routing keys remain explicit too. The decoder restores these fields and removes
`sessionFieldRefs` before dispatch, preserving the same complete payload for all
listeners. Invalid indexes or conflicts with explicit envelope fields discard
the frame and use the same reconnect recovery as an invalid row patch. Clients
without this additive capability continue receiving explicit envelope fields;
the protocol version is unchanged.

The decoder replaces changed top-level fields from `set` and deletes fields named
by `remove`; nested objects and arrays replace whole. A patch requires the same
agent/key identity and exact held `base` version. The browser reconstructs full
legacy payloads once before dispatching any event listener. A missing or invalid
base discards the event and reconnects through the normal subscription recovery.

First delivery, changed generation, eviction, or a patch no smaller than its full
wrapper sends `full`. Both ends retain at most 1,024 rows in delivery-order LRU.
The server also bounds its field-hash vectors to 2 MiB per connection; `retain:
false` on a full wrapper instructs both ends to discard that baseline. No row-byte
charge is sent. Subscription changes, ordinary fact updates (including broad
notifications) and hidden ancestors invalidate ancestor certification but preserve
wire baselines. For clients negotiating row deltas, list reads preserve ancestor
certification too: replies cannot replace the socket's retained event rows. Before
referencing an unchanged ancestor, the server checks that its wire baseline is
still retained; eviction or `retain: false` requires a full ancestor again.
Legacy clients keep the list-read reset because their ancestor receipts belong
to admitted roster rows. Wire baselines describe the last row delivered to
the socket; current authorized fields still determine every patch. A response can
follow a newly delivered row on the same socket.
Connection retirement clears the state. A dropped event invalidates server
baselines; subsequent rows are full, and sequence gaps trigger the existing
reconnect behavior. List/describe replies
do not establish event baselines or overwrite the decoder's held rows. Projection
detach/attach also resets the server baselines.

The Control UI's swarm roster consumes the reconstructed nested rows, including
their authorized `swarm.groups[].children`. The outer event envelope can contain
only aggregate swarm counts; it is not the source for member details. A complete
nested row updates the roster without another `sessions.describe`. Summary-only
rows and unknown ancestry still require detail reads. Explicit placement and
goal recovery reads also remain fresh because they validate current state before
continuing an operation. Shared descriptor reads retain their existing
connection-scoped reuse, event invalidation, and explicit refresh behavior.

## <a id="node-helper-methods"></a> Node 帮助方法

节点可以调用 `skills.bins`，以获取当前技能可执行文件列表，用于自动允许检查。

## <a id="node-exec-lifecycle-events"></a> Node 执行生命周期事件

节点通过节点角色 `node.event` RPC 和 `event: "exec.started"`、`"exec.finished"` 或 `"exec.denied"` 报告 `system.run` 生命周期。这些不是运营商 `exec.approval.*` 广播，也不使用已退役的 TCP 桥。

RPC 接受 `payloadJSON` 中的 JSON 字符串或 `payload` 中的对象。当两者都提供时，字符串 `payloadJSON` 优先。例如：

```json
{
  "event": "exec.finished",
  "payload": {
    "sessionKey": "agent:main:main",
    "runId": "<exec-run-id>",
    "host": "node",
    "exitCode": 0,
    "timedOut": false,
    "success": true,
    "output": "done"
  }
}
```

目前的无头节点包括`sessionKey`、`runId`和`host: "node"`。附加字段有：

| 字段                  | 含义                                                      |
| ---------------------- | ------------------------------------------------------------ |
| `command`              | 原始或格式化的命令文本。                               |
| `exitCode`, `timedOut` | 处理完成代码和超时标志。                    |
| `success`              | 生产者结果标志，而不是通知门控谓词。 |
| `output`               | 有界组合的标准输出、标准错误和错误文本。             |
| `reason`               | 拒绝原因为 `exec.denied`。                             |
| `suppressNotifyOnExit` | 抑制此调用的系统通知。              |

回显`system.run`转发的相关字段； ID 和有效负载的 `host` 字段均不授予权限。网关匹配经过身份验证的节点和连接，运行 ID 以及调用绑定时的会话密钥。不匹配的事件返回 `handled: false` 和 `reason: "unmatched_exec_event"`，并且不产生系统通知。狭窄的遗留 macOS-client 路径可能仅将丢失或不匹配的运行 ID 与该 connection/session 上的一次明确调用相匹配；新客户必须发送发出的运行ID。

`exec.started` retains the authorization record; `exec.finished` and
`exec.denied` consume it before notification filtering. `tools.exec.notifyOnExit:
false` or `suppressNotifyOnExit: true` suppresses notifications. Denied events
never enqueue a system event or wake agent work. Finished events notify only for
timeout, nonzero or unknown exit code, or nonempty compacted output; successful
exit 0 with no output stays quiet. Finished notifications with a run ID are
deduplicated by resolved session and run ID. While the `system.run` invocation
that started the run still waits for its result, the Gateway holds the finished
notification: the caller receives the output inline, and the notification is queued
only if that invocation then fails (timeout, cancellation or disconnect). A
started, finished, or denied event that arrives after the caller already received
a successful result inline produces no notification; a terminal event consumes
the retained authorization. A
heartbeat wake is requested only after a system event is queued.

Node 事件交付是尽力而为的，而不是持久的完成分类账。
