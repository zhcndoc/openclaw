---
summary: "网关 WS 传输：包、帧形状、限制和 WebRTC 通话控制"
read_when:
  - "选择要安装的网关协议或客户端包"
  - "调整框架大小、有效负载限制或压缩行为"
  - "实现网关控制的WebRTC Talk"
title: "网关协议传输"
sidebarTitle: "运输和装框"
doc-schema-version: 1
---

在任何方法调用之前，线路是什么样的：已发布的包、框架形状、有效负载限制和网关控制的 WebRTC Talk 合约。

## <a id="npm-packages"></a> npm 软件包

按照 [ 安装软件包 ](/gateway/clients#install-the-packages) 以获得经过验证的稳定版本、确切版本命令和兼容性指南。软件包发行版与有线协议版本和根 `openclaw` CLI 发行版是分开的。

- [`@openclaw/gateway-protocol`](https://www.npmjs.com/package/@openclaw/gateway-protocol) 发布模式、验证器、TypeScript 类型、轻量级框架和错误帮助程序以及版本常量。其 tarball 包含生成的 [`protocol.schema.json`](https://unpkg.com/@openclaw/gateway-protocol@2026.8.1/protocol.schema.json) 机器可读合约作为可下载文件，而不是导出的导入子路径。
- [`@openclaw/gateway-client`](https://www.npmjs.com/package/@openclaw/gateway-client) 发布参考 Node 客户端，以及浏览器安全入口 `@openclaw/gateway-client/browser`。

有关应用程序生命周期指南，请参阅 [构建网关客户端](/gateway/clients)。对于将网关作为子进程进行监管的应用程序，请参阅 [Embedding OpenClaw](/gateway/embedding)。

## <a id="transport-and-framing"></a> 传输与帧

- WebSocket、文本帧、JSON 载荷。
- 第一帧**必须**是 `connect` 请求。
- 默认预算允许每个已解析客户端 IP 有 128 个未完成的未经身份验证的连接。成功的身份验证或关闭会释放该插槽。有关共享 NAT 行为和环境覆盖，请参阅 [ 预身份验证连接限制 ](/gateway/security/rate-limiting#unauthenticated-websocket-connections)。
- Pre-connect frames are capped at 64 KiB (`MAX_PREAUTH_PAYLOAD_BYTES`). After
  handshake, follow `hello-ok.policy.maxPayload` and
  `hello-ok.policy.maxBufferedBytes`. The reference SDK and Control UI reject
  oversized requests locally with the serialized UTF-8 size and limit, keeping
  the connection available for a smaller retry. With diagnostics enabled, oversized
  inbound frames and slow outbound buffers emit `payload.large` events before
  the gateway closes or drops the frame. These events carry `surface`, byte
  sizes, limits, and a safe reason code, never message bodies, attachment
  contents, raw frame bytes, tokens, cookies, or secrets.
- The Gateway offers `permessage-deflate` to remote clients, with context
  takeover disabled in both directions. Direct-local connections skip
  compression to avoid extra RPC latency. Trusted reverse proxies and managed
  Tailscale ingress retain compression even when their Gateway-side socket is
  loopback. Plain TCP tunnels without proxy attribution appear direct-local
  and also skip compression. Peers that negotiate it (browsers, `ws` clients,
  Foundation, OkHttp) receive frames of 1 KiB and up compressed; smaller session
  and tool updates stay raw. Browsers compress every request; the Gateway
  inflates and deflates synchronously instead of through background zlib
  streams, so request bursts reach handler scheduling together, as uncompressed
  frames do. Large shared payloads are compressed once and reused across
  recipients; worker-produced history is compressed off the Gateway thread.
  Peers that do not offer the extension are unaffected. Payload limits apply to
  the inflated size.

### Compression threshold

The 1 KiB threshold balances payload savings against synchronous deflate CPU at
observed event rates. A synthetic corpus of 1,805 current producer frames
(4,340,581 raw bytes), including session-row snapshots and deltas, presence resets
and deltas, and agent, tool, observer, and chat events, produced these results
with the shared-context level-1 codec and no context takeover:

| Threshold | Wire payload bytes | Median main-thread CPU ms / 1,000 frames |
| --------- | -----------------: | ---------------------------------------: |
| 256 B     |          1,357,907 |                                   21.884 |
| 512 B     |          1,402,623 |                                   18.019 |
| **1 KiB** |      **1,464,046** |                               **16.986** |
| 2 KiB     |          2,334,915 |                                    8.011 |
| 4 KiB     |          3,078,930 |                                    4.002 |

At 1 KiB, this mix uses 52.45% fewer payload bytes than at 4 KiB, compared with
24.16% fewer at 2 KiB. The extra 12.984 ms of CPU per 1,000 frames costs about
0.32 ms/s at the observed aggregate rate of 25 event frames/s (about 180,000 over
two hours), or 1.30 ms/s at a swarm peak of 100 frames/s: roughly 0.03–0.13% of
one core. Below 1 KiB, savings flatten: 512 B saves only another 61,423 bytes
(4.20%) because smaller frames compress less effectively without context
takeover. The threshold decision uses cost at these event rates rather than a
fixed CPU budget per 1,000 frames.

Measurements used an Apple M3 Ultra with Node 26.12.0, three warm-ups, and eight
rotating measured rounds. Fresh segment identities prevented compressed-segment
cache reuse from hiding deflate work. Corpus frequencies and text are synthetic;
these savings are not a production egress forecast. Wire payload bytes exclude
WebSocket, TLS, and TCP headers. See [Prometheus metrics](/gateway/prometheus) for
per-event wire-byte counters and raw frame-size distributions that can validate
the mix on a running Gateway.

帧结构：

- 请求：`{type:"req", id, method, params, traceparent?, expectedProfileId?}`
- 响应：`{type:"res", id, ok, payload|error}`
- 事件：`{type:"event", event, payload, seq?, stateVersion?, recipientProfileId?}`

处理程序失败会为受影响的请求返回类型化的 `UNAVAILABLE` 响应，并保持健康的套接字打开。这包括连接准备失败；连接失败的客户端在使用该连接作为已建立的会话之前仍必须完成成功的握手。即使 hello 快照失败，已承认的操作员连接也可以继续为恢复 RPC 提供服务。记录 hello 传递后的失败，而不发送第二个连接响应。格式错误的 JSON 关闭，代码为 `1007`，原因为 `invalid JSON`；握手和身份验证策略违规使用其显式策略关闭代码和原因。失败的 hello 传输写入以 `1011` 关闭，原因为 `gateway hello delivery failed`。

Live text uses append deltas after an initial recipient snapshot. The
`chat.history` field `inFlightRun.text` restores only the current run's unpersisted
assistant tail. After a transcript handoff, an optional snapshot field
`textThroughEventSeq` gives the connection's WebSocket event sequence when
the Gateway projects the complete tail. A pane can replace this run's live
text from a frame at or before that sequence. The Gateway sends any queued
frames for that run to the requesting connection before recording the
sequence. Later frames keep their text
even if an execution reuses the run ID, restarts its own sequence, and repeats
the same words.
If a pending send would exceed the connection's buffer budget, history omits
the sequence and the queued text waits for its normal delivery.
Silent-reply suppression uses the full available source; the tail keeps existing directive and media normalization without being classified as a silent reply again. If the cap evicts source context, retained tail text stays visible conservatively. Cumulative snapshots or replacements that restore text evicted by the live buffer cap may redisplay committed text when ownership is unknown, preserving unsaved output.
When durable history or a keyed
commentary item takes ownership of live text, the Gateway sends an existing
`replace: true` frame before subsequent append deltas. Terminal result snapshots
retain their complete result in `message.content`. A buffer-backed terminal can
also supply the existing `message.openclawDisplayContent` projection: the same
unpersisted tail finalized for display, including an explicitly empty tail and
any Canvas blocks. The Control UI applies that projection before storing its
live view; delivery consumers retain the complete content. An outer event
sequence gap means a client may have lost part of that baseline: retire the
connection and reconnect before applying more deltas. If the frame revealing the
gap is a `chat` final, aborted, or error event, deliver its authoritative terminal
outcome and supplied complete snapshot before gap callbacks retire the connection.
This lets completed runs settle even when there will be no more live text to replay.
Renew session subscriptions
after reconnect; the Gateway sends a complete snapshot with the next text frame
for each observed run. Run-local payload sequences can skip numbers because text
is paced and coalesced; they are not the outer connection sequence.

具有 `stream: "item"` 和 `data.kind: "preamble"` 的规范 `agent` 事件包括可选的 `preamble` 元数据。当该项目替换实时预览时，`preamble.retainedText` 提供制作者的剩余答案投影，包括当没有剩余答案前缀时的空字符串。空的 `preamble` 对象意味着此事件不包含新的退休预测。早期的预览信用仍然可以覆盖后来的项目 ID 和完成回显。仅附加客户端可以保留他们已经交付的预览，在这些身份之间保留其信用，并重新确定其最终答案状态。聊天和原始助手框架是独立调整的；它们的到达顺序和有效负载序列号不是重分类标识。较老的客户端可以忽略此附加元数据。 ACP 注释协调需要更新的网关和网桥。

退休使用助理出现身份，从不文本前缀匹配。生产者将实时事件与提交的转录本幂等性密钥或主机的确切源收据相关联。保留仍在流传输的项目的一部分的本机harness保留其文本合并 `itemId`，并使用 `occurrenceId` 单独标识每个捕获的间隔。未识别的文本保留在实时尾部中，直到获得带有身份的提交或运行终止；仅靠同等持久的文字无法隐藏它。

在多个视图之间共享一个连接的客户端必须与其本地流所有者保持重建。在线路快照传递到另一个视图后，新的本地侦听器可能会加入。从该所有者的当前状态为其播种，或提供重建的本地快照，并在其连接或运行退出时清除该状态。持久历史本身并不是有序的实时文本基线。

身份验证后，客户端可以在每个请求帧中包含 W3C `traceparent` 字符串。网关会将有效值作为该请求的子追踪上下文继续传递。缺失或语法格式错误的值（在 128 个字符的字段限制内）会保持默认的新请求追踪，并且不会导致 RPC 失败；更长的值会使请求帧无效。初始的 `connect` 请求不会为后续帧建立追踪上下文。在长连接上，为每个逻辑请求使用单独的 `traceparent`；不要将 WebSocket 本身视为一条追踪。

Response errors use `{ code, message, details?, retryable?, retryAfterMs? }`.
Authenticated operator requests share a bounded queue for starting RPC handlers.
Ordinary requests have both aggregate and per-connection waiting limits, so
concurrent Control UI setup can queue without giving one connection the entire
request allowance. The aggregate serialized-byte bound still applies.
Small `sessions.messages.subscribe` requests without approval replay or initial history and
`sessions.messages.unsubscribe` requests have separate bounded waiting capacity,
including a per-connection limit. All requests share the same yielding budget.
Roster subscriptions requesting a snapshot, catalog reads, and message subscriptions with approval
replay or initial history share four preparation slots. A slot remains occupied until its request
settles, and each start yields to ready socket I/O. A request waiting for a
preparation slot stays in the bounded queue while eligible requests start:
Event-only `sessions.subscribe` calls do not reserve preparation slots. A waiting
`models.list` read still needs a preparation slot, but does not block later
requests on its connection. Snapshot and approval subscriptions keep their
ordering barrier for later mutations and unsubscribe requests.
Independent reads such as `chat.history`, `sessions.list`, `sessions.resolve`,
`sessions.describe`, `board.get`, `users.list`, `agents.list`, `agent.identity.get`,
`plugins.controlUi.list`, and `workboard.boards.list` can pass waiting preparations,
as can ordinary requests on other connections. Other starts preserve FIFO order within
each connection, including subscriptions and their later unsubscribe requests.
WebSocket handshakes bypass the request queue, so reconnecting tabs cannot start
an unbounded replay wave ahead of other clients' handshakes.
When waiting capacity is exhausted, the Gateway returns retryable `UNAVAILABLE`
before the method runs; retry within the request's budget. Starts still waiting
after 30 seconds also return retryable `UNAVAILABLE`, with
`details.reason: "request-start-timeout"`. The deadline runs when the event loop
can next make progress; it does not interrupt an already-started handler.
Gateway RPC queue-wait diagnostics include the entire wait, including preparation
capacity and timed-out starts. Started requests complete concurrently, so
responses can arrive out of order.

在协作挂起期间，身份读取 （`agent.identity.get`） 在共享 browser/CLI 客户端中等待阶段为 `accepting` 的 `gateway.suspension`。具有 `details.reason: "gateway-suspending"` 的可重试 `UNAVAILABLE` 也会暂停读取，如果错过恢复事件，则使用 `retryAfterMs`（60 秒）作为后备。原来的请求截止日期和取消仍然适用。断开连接通常会解决挂起的读取并使用现有的重新连接退避。此身份读取策略既不会暂停也不会重放写入。

普通的 UI/SDK 请求可能会比套接字断开连接更长久，但无法在即将退休的网关实例中启动处理程序。关闭会隔离新的请求条目，并在释放其运行时之前加入挂起的处理程序加载和授权。已经启动的方法保留它们自己的关闭行为； shutdown 不会等待每个 RPC 完成。在节点清理期间，确切的待处理节点进度和结果回复仍然可用，直到传输关闭密封条目。

客户应在 `code` 和 `details.code` 上分支； `message` 仍然是人类可读的，并且可以更改，除非兼容性说明另有说明。方法级授权失败使用具有结构化缺失范围详细信息的顶级 `code: "FORBIDDEN"`：

- 缺失范围：`{ code: "MISSING_SCOPE", missingScope, requiredScopes }`。 `requiredScopes` 是请求操作的完整已知范围集合。 为兼容旧客户端，保留旧版 `missing scope: <scope>` 消息。

客户端应首先读取 `details`，仅将旧版消息作为兼容性回退。`readMissingScopeError` 和 `readMissingScopeErrorDetails` 从 `@openclaw/gateway-protocol/gateway-error-details` 导出；浏览器安全的网关客户端从 `@openclaw/gateway-client/browser` 重新导出它们。

架构从 `@openclaw/gateway-protocol/schema` 导出为 `GatewayErrorDetailsSchema`、`MissingScopeErrorDetailsSchema`。 HTTP 范围故障镜像 `error.details` 下的 `MISSING_SCOPE` 对象，并使用 HTTP 状态 `403`。

Side-effecting methods require idempotency keys (see schema).
For `chat.send`, reconnect retries preserve the original submission key;
recorded user messages and input receipts prevent duplicate dispatch even after
cache expiry or restart. See [chat submission idempotency](/gateway/protocol/rpc-session-control).

### <a id="profile-binding"></a> 配置文件绑定

仅当 `hello-ok.features.capabilities` 包含 `profile-binding-v1` 时才使用配置文件绑定。当功能不存在时，需要此合同的客户端必须将其报告为不可用，而不是默默地发送未绑定的操作。省略 `expectedProfileId` 的请求保留现有行为。

`expectedProfileId` 是经过身份验证的请求帧上的可选不透明字符串，长度为 1 到 128 个字符。网关将其与经过身份验证的主体的当前主要配置文件 ID 进行精确比较。它不会根据预期值修剪、折叠大小写或遵循合并别名。从`users.self`中获取ID；网关 URL、帐户标签、代理 ID 或会话密钥不是配置文件 ID。缺少经过身份验证的配置文件无法满足先决条件。

通告该功能的服务器在返回响应有效负载之前检查 RPC 条目的先决条件。提交时重新验证是特定于方法的；该功能不保证任意方法或插件内的原子性。异步工作之后的条目检查本身并不是提交保证。

结构化错误将 `error.details.reason` 设置为 `EXPECTED_PROFILE_MISMATCH`，并在 `error.details.execution` 中进行每次尝试分类：

- `not_started`：此尝试未启动任何执行。
- `may_have_executed`：该方法可能在检测到不匹配之前已经运行；该错误不是回滚的证据。

这两种分类都不会消除早期尝试的不确定性，也不会覆盖已知的确认 （ACK）。在重试不确定的工作之前，保留原始幂等性密钥并协调早期结果。普通套接字断开连接不会取消已接受的工作。

在经过身份验证的运营商广播中，可选的 `recipientProfileId` 在发布时标识接收者的主要配置文件。它是每个接收者的框架事实，而不是事件的起源、运行所有者身份或授权授予。现有的活动权限和订阅仍然控制着交付。将消费者绑定到其物理网关连接和选定的配置文件；如果收件人字段丢失或不同，请停止将事件应用于该绑定视图或操作并显示绑定失败。

本合同不涵盖预身份验证事件、节点事件传递、APN 通知或进程内发布。它不会撤销提供商直接媒体或已颁发的 WebRTC 凭证，也不承诺立即撤销保留的会话。

## <a id="connection-keepalives"></a> 连接保持活动

经过身份验证的控制连接使用 WebSocket ping/pong keepalive。这些与 [ 预定的代理心跳 ](/gateway/heartbeat) 是分开的；禁用代理心跳不会禁用连接监控。

排队在传出数据后面的 ping 受传输不活动状态的控制，包括部分写入进度和传入流量。一旦写入完成，对等方将获得完整的 25 秒 pong 窗口；不相关的传入消息不会扩展该窗口。定期检查会关闭过期的连接并释放其所有者。传输不活动不是独立的只写截止时间：发送流量的对等方可以保持排队的写入活动。现有的慢速消费者缓冲区限制仍然适用。流传输保留其流所有者生命周期策略。

## <a id="gateway-controlled-webrtc-talk"></a> Gateway 控制的 WebRTC 对话

`talk.client.create` 接受附加功能 `gateway-control-v1`。发布的browser/Gateway-owned WebRTC路由首先尝试OAuth，然后回退到平台API-key身份验证。直接后端套接字和未列出或私有实时路由需要平台 API-key 身份验证。成功结果包括 `clientControl: { owner: "gateway" }`、`clientSecret` 中的 60 秒一次性网关经纪代币以及相关的 `offerUrl: "/plugins/openai/realtime/calls"`。

客户端仅向该路由发送 `application/sdp`，并携带 broker token。客户端不得创建 provider control data channel。Gateway 会创建通话，在返回 answer SDP 之前附加 provider sideband，并负责工具、 转录、引导、取消和关闭生命周期。省略该能力的客户端将保留现有的浏览器会话行为。无法提供所请求所有者的 Gateway 或已配置的身份验证路径将返回 `UNAVAILABLE`；它绝不会将请求降级为由客户端拥有的控制。

如果网关连接丢失或当前 `voiceSessionId` 的 `talk.event` 包含 `talkEvent.type: "session.closed"`，则客户端必须关闭其本地媒体对等点。忽略其他调用的终端事件；单独的可恢复 `session.error` 并不是关闭通知。
