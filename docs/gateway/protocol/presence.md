---
summary: "存在快照、节点主机统计信息和广播事件范围"
read_when:
  - "在客户端中呈现节点存在或主机统计信息"
  - "确定会话接收哪些广播事件"
title: "网关协议存在和事件"
sidebarTitle: "出席和活动"
doc-schema-version: 1
---

网关如何报告哪些节点已连接，以及哪些服务器推送的事件到达给定会话。

## <a id="presence"></a> 在线状态

- `system-presence` returns one row per live operator connection, including
  `deviceId`, `roles`, and `scopes` for operator readers (see
  [broadcast event scoping](#broadcast-event-scoping) for session-only readers). Separate tabs keep their own watched-session
  facts. Reconnecting removes offline rows for the same identity: device ID,
  then client instance ID, then connection ID. When the last connection closes,
  at most one offline row for that identity remains until the five-minute TTL.
  Node connections retain device-keyed rows. UIs can group rows by device or person.
- `node.list` 包含可选的 `lastSeenAtMs` 和 `lastSeenReason`。已连接的节点会以 `connect` 作为原因，报告当前连接时间；已配对的节点还可以通过受信任的节点事件报告持久的后台在线状态。

### Opt-in presence deltas

Operator clients can advertise `presence-deltas` in connect `caps`. The Control
UI and current macOS, iOS, and Android operator connections do so. Older app
versions and clients without the capability retain the existing `presence` event
payload `{ presence: [...] }`. Ordinary `system-presence` calls still return an array.

For opted-in readers, the same `presence` event carries one of two payloads:

```json
{
  "reset": true,
  "version": 12,
  "presence": [{ "connectionId": "connection-a", "ts": 1000 }],
  "keys": ["1"]
}
```

```json
{
  "base": 12,
  "version": 13,
  "upsert": [{ "key": "1", "set": { "ts": 2000 }, "unset": ["watchedSessions"] }],
  "remove": [],
  "order": ["1"]
}
```

Keys are opaque, stable identities assigned by the presence owner, independent
of display names and recipient visibility. A reset replaces the complete roster;
keys are compact identifiers, not connection or device IDs, and are never reused
within a Gateway process after a row expires or is removed. Do not persist or parse them.
`keys` parallels `presence`. For an existing row, an upsert's `set` contains only
changed top-level fields and `unset` names removed fields. Nested objects and arrays
are replaced as fields, not merged. A new row uses `{ key, presence }` with its
complete contents. A field patch requires an existing row; otherwise recover with
a snapshot. Apply removals and upserts, then select rows in the complete `order` array.
This preserves the full snapshot's ordering even when only one row changes.
All rows are projected for that recipient before comparison, including watched
session visibility changes.

Heartbeat and activity timestamps are included in patches, so freshness remains
identical to a full snapshot without retransmitting each connection's metadata.

`version` uses `stateVersion.presence`. Apply a delta only when `base` matches
the last accepted version. On mismatch, request `system-presence` with
`{ "snapshot": true }`; an opted-in client receives the reset shape above.
Ordinary calls still return the existing array. The Control UI reconciles these
updates in its Gateway store so downstream consumers receive full rosters.
The shared macOS/iOS channel reconstructs rosters before bounded subscriber
queues, and reconnects to resynchronize if a version or transport sequence gap
occurs. It also accepts full snapshots from older Gateways. Android currently
ignores roster events, so its operator sockets opt in without maintaining a roster.
Node-only connections do not receive presence events. Native changes take effect
with app updates; a Gateway restart does not upgrade connected app code.

The hello snapshot remains `snapshot.presence` with `snapshot.stateVersion.presence`.
This implementation sends a reset on the first post-hello presence event instead
of assuming the hello roster is a recorded delivery baseline. Reconnects start
the same way. A reset is also sent when there is no baseline, after a recovery
RPC, or when encoding a delta would not save bytes.

Presence remains best effort with `dropIfSlow`. Each connection retains only
references to its last sent projected rows and their version. A dropped frame
invalidates that baseline, so the next presence event is a reset. The baseline
advances only after the socket accepts a frame; send failures and disconnects
clear it. Ordered WebSocket delivery makes successfully sent deltas composable;
this is not a peer acknowledgment or a durable delivery guarantee.

本机 macOS 节点还可以发送经过身份验证的 `node.presence.activity` 事件，具有有限的输入空闲时间和可选的 `source`：`app`，用于与 OpenClaw 或 `system` 进行交互，以进行系统范围的物理活动。应用程序本地报告不需要辅助功能；全系统报告确实如此。省略的源保留了遗留的系统范围权限要求。网关根据自己的时钟获取活动时间戳，通过 `node.list` 和 `node.describe` 公开最新连接的 Mac，并向读取范围的客户端广播 `node.presence` 更新。

当禁用系统范围的检测时，应用程序会发送 `{ "action": "clear" }`，然后报告任何观察到的应用程序本地活动。当可访问性丢失时，它会回退到应用程序本地活动，或者如果未观察到任何情况，则会清除样本。网关仅清除经过确切身份验证的节点连接的时间戳。在此确认操作之前的网关将其返回为未处理，因此 Mac 节点重新连接一次，并让断开连接清理删除旧的连接状态。有关选择、隐私、模型上下文和通知路由行为，请参阅 [ 活动计算机状态 ](/nodes/presence)。

### <a id="node-host-stats"></a> Node 主机统计信息

连接的 CLI 节点主机和 macOS 应用程序的共享节点主机工作线程在连接后立即发送资源快照，然后每 60 秒发送一次。他们用 `event: "node.host.stats"` 和一个对象 `payload`（或其 `payloadJSON` 中的 JSON 编码）调用 `node.event`：

```json
{
  "event": "node.host.stats",
  "payload": {
    "cpuCount": 8,
    "loadAverage": [1.25, 1.1, 0.9],
    "memoryTotalBytes": 17179869184,
    "memoryFreeBytes": 4294967296,
    "diskTotalBytes": 1000000000000,
    "diskAvailableBytes": 250000000000
  }
}
```

`cpuCount` 是 1 到 4096 之间的整数。可选 `loadAverage` 包含 1 分钟、5 分钟和 15 分钟平均值，每个平均值均有限且介于 0 到 100000 之间。Windows 没有负载平均值；当所有三个读数都为零时，主机忽略该字段。内存和磁盘值是非负整数字节，空闲或可用字节不大于其总数。在 macOS 上，`memoryFreeBytes` 包含可回收的主机内存，因此空闲文件缓存不会报告为已使用；其他平台保留主机范围的可用内存读数。仅当主机可以读取包含其主目录的卷的容量时，磁盘字段才会一起出现，而与工作线程的当前目录无关。

The Gateway accepts updates only from the current node connection and stamps
`updatedAtMs` with its own receipt time; nodes never send a timestamp. Successful
updates appear as `hostStats` in `node.list` and `node.describe` and broadcast
`node.hostStats` with `{ nodeId, hostStats }` to read-scoped operators, using
`dropIfSlow: true`. Stats are operator-facing and do not update model-visible
node context. The first accepted snapshot is persisted immediately as
`lastHostStats` on the paired node record. Later snapshots stay in the live
session without periodic persistence. Disconnect folds the final snapshot into
its connection-history write, and orderly Gateway shutdown drains pending
snapshots before closing storage. Disconnecting or reconnecting without a new
snapshot leaves the previous value intact. Pairing identity, approval, revocation,
token, name, and consent changes remain immediately durable.

`node.list` and `node.describe` use live session stats while connected and project
the saved snapshot as `hostStats` while offline, keeping its original `updatedAtMs`
so clients can show the last-known age. The offline view can briefly show the
previous saved snapshot while the disconnect write completes. After a Gateway
crash, the offline view shows the connection's first successfully saved snapshot,
or an older snapshot if that save never completed. Failed writes are logged and
retried on a later report or final drain, without an immediate retry loop. Sensor
silence can leave the saved sample arbitrarily old.

The structured `node.event` result uses `reason: "updated"`, `"stale_connection"`,
or `"invalid_payload"`. An older Gateway may return `handled: false`; the node
continues at the normal cadence without an immediate retry. An accepted result
and live broadcast do not wait for persistence.

### <a id="node-background-alive-event"></a> Node 后台活动事件

节点通过 `event: "node.presence.alive"` 调用 `node.event` 来记录配对节点在后台唤醒期间处于活动状态，而不将其标记为已连接：

```json
{
  "event": "node.presence.alive",
  "payloadJSON": "{\"trigger\":\"silent_push\",\"sentAtMs\":1737264000000,\"displayName\":\"Peter's iPhone\",\"version\":\"2026.4.28\",\"platform\":\"iOS 18.4.0\",\"deviceFamily\":\"iPhone\",\"modelIdentifier\":\"iPhone17,1\",\"pushTransport\":\"relay\"}"
}
```

`trigger` 是一个封闭枚举：`background`、`silent_push`、`bg_app_refresh`、 `significant_location`、`manual`、`connect`。未知值会规范化为 `background`（`src/shared/node-presence.ts`）。该事件仅会为经过身份验证的节点设备会话持久化；无设备或未配对的会话会返回 `handled: false`。

成功的网关会返回结构化结果：

```json
{
  "ok": true,
  "event": "node.presence.alive",
  "handled": true,
  "reason": "persisted"
}
```

对于 `node.event`，较旧的网关可能仅返回 `{ "ok": true }`；将其视为公认的 RPC，而不是持久存在。

## <a id="broadcast-event-scoping"></a> 广播事件作用域

服务器推送的广播事件受作用域限制，因此配对作用域或仅限节点的会话不会被动接收会话内容 （`src/gateway/server-broadcast.ts`）：

- 聊天、代理和工具结果帧（流式传输的 `agent` 事件、工具结果事件）至少需要 `operator.read`。不具备该作用域的会话会完全跳过这些帧。
- 默认情况下，插件定义的 `plugin.*` 广播受限于 `operator.write` 或 `operator.admin`；`plugin.approval.requested` / `plugin.approval.resolved` 等显式条目则使用 `operator.approvals`。
- Presence events require operator read access (`operator.read`, also satisfied
  by `operator.write` or `operator.admin`) or session read access
  (`operator.sessions.read`, also satisfied by `operator.sessions.write`).
  Watched-session references are filtered for each recipient, including in hello
  snapshots and `system-presence` replies.
- Session-only readers, such as guests, receive a person-only view: `ts`,
  `lastActivityAt`, the profile's `id`, `identity`, `name`, and `avatarUrl`,
  a `disconnect` reason, and their visible watched sessions. Device, network,
  connection, scope, and email fields are omitted, and rows without a resolved
  profile carry no person. `presence.query` remains `operator.read` only.
- Transport 事件（例如 `heartbeat` 和 `tick`）对每个经过身份验证的会话仍然可用。
- 未知的广播事件系列将被阻止，除非调用者具有所需的范围，除非已注册的处理程序显式放宽它们。

每个客户端连接都维护自己的客户端序列号，因此即使不同客户端看到的事件流子集因作用域过滤而不同，广播在各自的套接字上仍会保持单调有序。

### Optional live tool output

`sessions.messages.subscribe` accepts `includeLiveToolOutput: true` to request
the cumulative live stdout updates produced by the Codex harness. These updates
use `stream: "tool"`, `data.phase: "update"`, and `data.outputOnly: true` on
`agent` or `session.tool` events. Omitting the option declines only this marked
stream. Tool starts, input deltas, reviews, results, and legacy unmarked updates
keep their existing delivery rules. Channel verbosity remains independent.

Interest belongs to the existing session-message subscription. Independent
`subscriptionId` owners on one connection combine their interests; removing one
owner does not withdraw another owner's request. Every delivery still requires
current session disclosure authority, including run-targeted and hidden-session
delivery. A client with multiple presentation modes on one connection must also
filter marked updates locally for views that did not request live stdout.

The Gateway still processes every admitted producer update and maintains its
existing bounded in-flight snapshot without live-output subscribers. Full
recovery snapshots may include output bodies; summary snapshots omit bodies.
Both retain `outputOnly` so clients can apply the same presentation policy after
recovery. Opting in mid-run should be followed by history/in-flight recovery to
adopt the current invocation state. This contract does not add durable output
history, change capture limits or the wire publication cadence, or guarantee
display of every transient output state. The WebUI schedules its existing 80 ms
publication window from the previous publication; this does not change the wire
contract.

`hello-ok.features.capabilities` 宣传附加线合同。仅当 `session-scoped-chat-metadata` 存在时，本机客户端才在 `chat.metadata` 中发送 `sessionKey`；否则，他们保留稳定版 `v2026.7.1-2` 支持的仅代理请求。该较旧的响应描述了代理范围内的可用性，而不是会话的选定配置文件。仅当支持的最低网关合约保证会话范围的元数据时，才取消此协商。仅存在方法或事件是不够的。
