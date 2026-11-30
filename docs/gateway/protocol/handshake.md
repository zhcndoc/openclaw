---
summary: "连接框架、hello-ok 有效负载、客户端功能、角色和范围"
read_when:
  - "为新客户端编写连接帧"
  - "调试被拒绝或降级的握手"
  - "选择客户应要求的角色和范围"
title: "网关协议握手"
sidebarTitle: "握手和角色"
doc-schema-version: 1
---

Connect a client, read the Gateway response, and negotiate capabilities.
For authentication setup, see [Gateway authentication](/gateway/authentication);
for permissions, see [Operator scopes](/gateway/operator-scopes).

## <a id="handshake"></a> 握手

Gateway 发送预连接挑战：

```json
{
  "type": "event",
  "event": "connect.challenge",
  "payload": { "nonce": "…", "ts": 1737264000000 }
}
```

设备认证客户端将挑战中的 `ts` 用作 `connect.params.device.signedAt`。 对于 WebSocket 挑战，`ts` 必须是非负整数。明确支持 `connect.challenge` 尚不存在的旧版 Gateway 的客户端，仅在未收到挑战时才能使用本地时间；如果收到的挑战缺少 `ts` 或其格式错误，则该挑战无效。

客户端使用 `connect` 回复：

```json
{
  "type": "req",
  "id": "…",
  "method": "connect",
  "params": {
    "minProtocol": 4,
    "maxProtocol": 4,
    "client": {
      "id": "cli",
      "version": "1.2.3",
      "platform": "macos",
      "mode": "operator"
    },
    "role": "operator",
    "scopes": ["operator.read", "operator.write"],
    "caps": [],
    "commands": [],
    "permissions": {},
    "auth": { "token": "…" },
    "locale": "en-US",
    "userAgent": "openclaw-cli/1.2.3",
    "device": {
      "id": "device_fingerprint",
      "publicKey": "…",
      "signature": "…",
      "signedAt": 1737264000000,
      "nonce": "…"
    }
  }
}
```

Clients may send small requests immediately after `connect` when their parameters
do not depend on `hello-ok`. The Gateway queues up to 15 following frames, each at
most 64 KiB, until hello delivery completes. It then dispatches them in receipt
order under the connection's current authorization; responses may complete out of
order. Authentication rejection closes the connection and discards queued frames.
Clients must retire pending requests with that connection and wait for an accepted
hello before enabling authenticated UI actions.

This queue is existing protocol behavior. Using it changes neither the wire schema
nor protocol version 4; clients that wait for hello continue to work. Protocol
changes remain additive first, with an explicit version decision required for an
incompatible change.

### Hello response

默认连接截止时间为 30 秒，允许在繁忙或速度较慢的主机上完成身份验证和配置文件准备。这是一个总期限，而不是空闲超时：进度不会延长期限。客户端连接看门狗和服务器预身份验证超时共享此默认值。运营商可以使用`OPENCLAW_HANDSHAKE_TIMEOUT_MS`来覆盖服务器预算；配置具有相同预算的连接客户端。

当网关已经拥有指定的规范所有者及其本地所有者绑定时，初始连接和重新连接将重用这些配置文件事实。提交的配置文件写入更新保留的目录；创建所有者、采用缺失的名称或恢复缺失的绑定仍然使用配置文件编写器。合并或错误绑定的所有者在重新连接之前需要 `openclaw doctor --fix`。每个连接都会保留其身份验证、设备授权、角色和可见性检查。

```json
{
  "type": "res",
  "id": "…",
  "ok": true,
  "payload": {
    "type": "hello-ok",
    "protocol": 4,
    "server": { "version": "…", "connId": "…" },
    "features": { "methods": ["…"], "events": ["…"] },
    "snapshot": { "…": "…" },
    "auth": {
      "role": "operator",
      "scopes": ["operator.read", "operator.write"]
    },
    "policy": {
      "maxPayload": 26214400,
      "maxBufferedBytes": 52428800,
      "tickIntervalMs": 15000,
      "attachments": { "maxBytes": 20971520, "maxImageBytes": 6291456 }
    }
  }
}
```

`server`, `features`, `snapshot`, `policy`, and `auth` are all required by
`HelloOkSchema` (`packages/gateway-protocol/src/schema/frames.ts`). `auth`
reports the negotiated role and the current socket's effective authorization
scopes even when no device token is issued (shape above). `deviceToken`, when
present, is the primary reusable credential for the same device and role.

The `session-approval-recipients-v1` hello capability allows authenticated people
without global `operator.approvals` scope to request session approval replay with
`includeApprovals: true`. The Gateway selects the creator, reviewer, and own-turn
status recipients; this opt-in grants no review authority. Without that advertised
capability, clients must keep approval opt-in limited to approvals-scoped operators
and subscribe to the plain transcript for other readers.

Optional hello fields:

| Field                             | Client use                                                                                                                                                                                                                                                                                   |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server.commit`, `server.builtAt` | Running Gateway build provenance, captured at startup and omitted when unavailable. Visible to authenticated members; the Control UI shows it in **Settings → About**, separately from frontend details. Diagnostic/update RPC scopes are unchanged.                                         |
| `controlUiUrl`                    | Credential-free public Control UI origin/base path for shareable links, independent of tunnels or dev servers. Omitted when `gateway.publicOrigin` is unset or the UI is disabled; grants no access.                                                                                         |
| `snapshot.appliedConfigHash`      | Active runtime's accepted config revision. Compare with `config.get.configRevisionHash` to detect unapplied saved changes. `config.get.hash` instead guards authored root/include-file writes.                                                                                               |
| `snapshot.controlUiIdentityUrl`   | HTTPS dashboard sign-in URL for trusted-proxy/Tailscale Serve identity. Use normal HTTPS trust, not native TLS pins; never send native connection tokens/passwords. Refresh on reconnect and discard on disconnect. Serve-route removal/replacement closes affected connections with `1012`. |
| `pluginSurfaceUrls`               | Map of surface names to scoped, potentially expiring URLs. Renew with `{ surface: "canvas" }` through `node.pluginSurface.refresh` (nodes) or `plugin.surface.refresh` (Control UI with `operator.read`, including write/admin). Stop automatic renewal on `FORBIDDEN` until reconnect.      |

Clients with `operator.admin` also receive the running Gateway's `authMode`,
`bindHost`, and `tailscaleMode`. These include startup flags such as `--bind`
and `--tailscale`, which the config file can't show. Older Gateways omit
`bindHost` and `tailscaleMode`, so clients must not infer exposure from their
absence.

### Attachment limits

`policy.attachments` is optional (older gateways omit it) and advertises
the decoded-size ceilings chat attachments face on `chat.send`, `sessions.send`,
and session-creation initial turns:

| 字段           | 含义                                                                                             |
| --------------- | --------------------------------------------------------------------------------------------------- |
| `maxBytes`      | 单个附件可接受的最大解码后大小（`agents.defaults.mediaMaxMb`，默认 20 MB） |
| `maxImageBytes` | 单个图像可接受的最大解码后大小：`min(maxBytes, 6 MB agent-hydration cap)`         |

发送前进行验证：

1. 检查每个文件的解码后大小：图像对照 `maxImageBytes`，其他内容对照 `maxBytes`。
2. 序列化整个请求，并检查其编码后大小是否不超过 `policy.maxPayload`。 `policy.attachments` 是每个附件的上限，绝不意味着整个帧一定能够容纳该附件： 附件会以 base64 传输，因此一个 20 MB 的文件在线上传输时约为 26.7 MB， 单独就会超过默认的 25 MiB 帧上限。
3. 其他所有事项以服务器为准。可接受的 MIME 类型和每条消息的处理方式不会被主动公布， 因为它们取决于入口点、解析后的模型和载荷嗅探。Gateway 可以返回类型化拒绝； 而纯文本模型运行可能会在达到其卸载上限后省略额外图像，但仍然完成请求。
4. 每次重新连接时重新读取这些值。它们是连接时快照，因此对正在运行的 `mediaMaxMb` 编辑，只有在重新连接后才会传达到现有连接。

### Connection lifecycle and credentials

`openclaw.setup.verify` checks active config/restart state before and after live
inference. It returns `{ ok: false, status: "unavailable", error }` while saved
settings are unapplied, restart work remains, or the verified runtime changes.
Preserve the selected model and retry after application/restart. Standalone CLI
verification tests saved configuration without requiring a running Gateway.

Retired APIs: use plugin surfaces instead of `canvasHostUrl`, `canvasCapability`,
or `node.canvas.capability.refresh`; use `sessions.companion.ask` instead of
`sessions.observer.ask`.

For a complete client flow after a timeout or disconnect, see
[config-write reconciliation](/gateway/protocol/rpc-talk-config-and-agents#reconcile-a-config-write-after-a-lost-response).

While the Gateway is preparing authentication and request state, `connect` can return a
retryable `UNAVAILABLE` error with `details.reason: "startup-sidecars"` and
`retryAfterMs`. Retry within your connection budget instead of treating it as
a terminal handshake failure. Once that state is ready, authenticated clients can
connect and read available sessions while background recovery continues. Writes
retain their startup and per-agent recovery gates; node enrollment retains its
startup-specific admission checks.

签发设备令牌时，`hello-ok.auth` 会添加该令牌：

```json validate=false
{
  "auth": {
    "deviceToken": "…",
    "role": "operator",
    "scopes": ["operator.read"]
  }
}
```

内置QR/setup-code引导程序是移动切换路径。成功的基线设置代码连接会返回一个主节点令牌以及一个有界操作员令牌：

```json validate=false
{
  "auth": {
    "deviceToken": "…",
    "role": "node",
    "scopes": [],
    "deviceTokens": [
      {
        "deviceToken": "…",
        "role": "operator",
        "scopes": ["operator.approvals", "operator.read", "operator.talk.secrets", "operator.write"]
      }
    ]
  }
}
```

此操作员切换是有目的的：足以启动移动操作员循环和本机设置，`operator.write` 满足 Talk 会话，`operator.talk.secrets` 覆盖 Talk 配置读取，但没有配对突变范围，也没有 `operator.admin`。更广泛的 pairing/admin 访问需要单独批准的配对或令牌流。仅当引导程序身份验证通过可信传输（`wss://` 或 loopback/local 配对）运行时，才保留 `hello-ok.auth.deviceTokens`。

当使用共享网关 token/password. 进行身份验证时，受信任的本地后端客户端（`client.id: "gateway-client"`、`client.mode: "backend"`）可能会在直接环回连接上省略 `device` 该路径为内部控制平面 RPC（e.g. 子代理会话更新）保留，并避免过时的 CLI/device 配对阻止本地后端工作的基线。当后端提供签名的设备身份时，该例外也适用：它不会创建配对记录，因此未配对的身份不会收到设备令牌。远程、浏览器源、节点和非后端客户端遵循正常的配对和范围升级策略。在出现任何本地后端配对异常之前，设备令牌身份验证仍会验证现有令牌的角色和范围。

### <a id="worker-role-and-closed-protocol"></a> Worker 角色与封闭协议

Gateway 拥有的启动器通过 [`openclaw worker`](/cli/worker) 启动工作进程；它不是手动注册命令。工作人员通过主 TLS 端点上的公共 `/__openclaw__/worker` WebSocket 路径或通过网关拥有的、主机密钥固定的 SSH 隧道到达的专用环回入口使用封闭协议。该路由在读取帧之前选择工作模式，因此它从不调度常规身份验证、节点事件、操作员 RPC 或插件方法。公共准入共享主要的每个客户端预认证预算和认证速率限制器；其线路错误将凭证和环境详细信息折叠为 `admission-rejected`，而可信网关诊断则保留内部原因。严格的 `connect` 验证静态散列、绑定到环境的短期凭证、捆绑散列、所有者纪元、RPC-set 版本、到期日和一个可为 null 的会话；它分别检查当前版本和功能集。成功返回最小值`worker-hello-ok`；功能协商独立于通用协议版本。帧保持在 64 KiB 以下，但协商的 `worker.inference.start` 帧可能最多为 25 MiB。关闭的白名单包含 `worker.heartbeat`、`worker.transcript.commit`、`worker.live-event`、`worker.inference.start` 和 `worker.inference.cancel`。

`worker.transcript.commit`中的助理消息可以携带直播事件的`itemId`。网关将其绑定到其生成的提交密钥，在存储之前将其删除，并仅在行提交后发布相关性。它不是提供商重播数据。这个仅限工作人员的字段在上述捆绑包、版本和功能检查所允许的确切构建之间移动。

Historical assistant messages in launch history, inference context, and transcript
commits may omit `usage.cost` when no price was recorded. Missing cost remains
unknown, not zero. Fresh inference terminal messages retain required cost fields;
this history distinction does not enable older worker builds.

对于身份审核的附加运行，实时转向功能可以将凭证、构建、所有者时代和放置检查记录为一张强制准入收据。收据不包含任何凭证、构建哈希、令牌、环境 ID 或会话 ID。 Worker操作行和放置状态仍然是其权威所有者；成功连接并不是操作成功的收据。

成绩单提交使用所有者纪元防护、网关拥有的会话绑定、基叶比较和交换以及持久序列重放；网关通过普通会话编写器生成记录条目和父 ID。对每个 RPC 重新检查所有权和到期时间。

<a id="chat-input-custody-capability" />

### Server capabilities

`hello-ok.features.capabilities` advertises supported contracts, not permissions.
If a marker is absent, support is unknown: retain existing behavior rather than
infer support from the protocol version or method list. Examples:

- `chat-input-custody-v1`: chat queue modes and exact input receipts; see
  [Chat input reconciliation](/gateway/protocol/rpc-session-control#chat-input-reconciliation).
- `chat-send-routing-contract`: chat send routing; see
  [Session control](/gateway/protocol/rpc-session-control).
- `control-ui-browser-focus`: bundled Control UI focus routing; omitted for
  configured UI roots or a disabled Control UI.

### <a id="client-capabilities"></a> 客户端能力

Declare optional capabilities in `connect.params.caps`. Older Gateways ignore
unsupported capability declarations.

| Capability                 | Effect                                                                                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hello-health-on-demand`   | Sends `snapshot.health: {}` instead of cached health; required snapshot fields, version counters, health RPCs, and events remain.                                               |
| `health-summary`           | Omits `agents` and `sessions` from health events and cached hello health. Other health fields remain; the `health` RPC retains full diagnostics.                                |
| `hello-presence-self`      | Sends only the connecting client's hello presence row. The presence event stream supplies the full roster, including the initial reset for `presence-deltas` clients.           |
| `tool-events`              | Accepts structured tool lifecycle events.                                                                                                                                       |
| `inline-widgets`           | Renders hosted inline widget tool results.                                                                                                                                      |
| `no-question-input`        | Cannot collect structured answers; turns omit `ask_user` and ask in ordinary text (used by the ACP bridge).                                                                     |
| `ultrafast`                | Accepts the explicit `"ultrafast"` value. Without it, session responses/events project it as Fast (`true`) for released decoders; stored selection and execution are unchanged. |
| `chat-only-assistant-text` | Renders assistant text from `chat`, omitting redundant assistant-text `agent` events. See [event families](/gateway/protocol/rpc-bootstrap-and-events#common-event-families).   |
| `chat-queue-status`        | Displays authoritative pending-input receipts instead of transient successful queue acknowledgments. Refusals, drops, and errors remain visible.                                |

Advertise `chat-history-queue-observation` to receive the queue-wide
[pending-input observation](/gateway/protocol/rpc-session-control#chat-input-reconciliation)
with chat history and startup.

Without the health/presence options, clients retain full cached hello health and
presence. The Control UI advertises `hello-health-on-demand` and
`hello-presence-self`; the presence stream avoids caching a roster across
connections. Keep the `ultrafast` legacy projection while released decoders need it.

Clients that negotiate `model-catalog-snapshot` and send `modelCatalog` receive an
initial `models.snapshot` event after hello. This works for native apps and other
operator clients as well as the browser Control UI; the Gateway uses the same
`models.list` scope and session-access checks for each client. Clients that do not
request a snapshot continue to load the catalog through `models.list`.

Capabilities do not grant authorization. For tools that require client capabilities:

- The session records the operator declaration on each operator turn. Empty
  declarations or channel turns clear it; internal wakes and restart resumes
  retain it. Existing sessions acquire it on their next operator turn; reset or
  deletion removes it.
- Tool listing uses that session fact. Execution still checks current client
  capabilities and, for attached-client tools, the bound recipient's connection.
  For example, `screen` requires its requesting Control UI to remain connected.

### <a id="node-connect-example"></a> Node 连接示例

```json
{
  "type": "req",
  "id": "…",
  "method": "connect",
  "params": {
    "minProtocol": 4,
    "maxProtocol": 4,
    "client": {
      "id": "ios-node",
      "version": "1.2.3",
      "platform": "ios",
      "mode": "node"
    },
    "role": "node",
    "scopes": [],
    "caps": ["camera", "canvas", "screen", "location", "voice"],
    "commands": ["camera.snap", "canvas.navigate", "screen.record", "location.get"],
    "permissions": { "camera.capture": true, "screen.record": false },
    "auth": { "token": "…" },
    "locale": "en-US",
    "userAgent": "openclaw-ios/1.2.3",
    "device": {
      "id": "device_fingerprint",
      "publicKey": "…",
      "signature": "…",
      "signedAt": 1737264000000,
      "nonce": "…"
    }
  }
}
```

## <a id="roles-and-scopes"></a> 角色和作用域

有关完整的 operator scope 模型、审批时检查以及共享密钥语义，请参见 [Operator scopes](/gateway/operator-scopes)。

角色：

- `operator`：控制平面客户端（CLI/UI/automation）。
- `node`：能力主机（camera/screen/canvas/system.run）。
- `worker`：在专用、封闭的 worker protocol 上运行的云执行主机。

Request the least privilege needed; `hello-ok.auth.scopes` reports the effective
grants. Use the canonical [scope table](/gateway/operator-scopes#scope-levels)
and [method-level checks](/gateway/operator-scopes#method-scope-is-only-the-first-gate).
In particular:

- `operator.write` also satisfies `operator.talk`; Talk secret reads require
  `operator.talk.secrets` or admin. Use `talk.resolved.config.apiKey` for the
  resolved secret, not source-shaped `talk.providers.<id>.apiKey`.
- Reserved plugin RPC prefixes (`config.*`, `exec.approvals.*`, `wizard.*`,
  `update.*`) require admin. Persistent `/config set` and `/config unset` also
  require admin even when reached through lower-scoped `chat.send`.
- [Pairing](/gateway/operator-scopes#node-pairing-approvals)
  require additional scopes based on the declared commands.
- Gateway `fs.listDir` needs write for workspace-contained host browsing and admin
  when `nodeId` is present. Pass returned paths verbatim, including whitespace.

### <a id="caps%2Fcommands%2Fpermissions-(node)"></a><a id="caps/commands/permissions-node"></a> Caps/commands/permissions（节点）

节点在连接时声明能力声明：

- `caps`：高层能力类别，例如 `camera`、`canvas`、`screen`、 `location`、`voice` 和 `talk`。
- `commands`：用于 invoke 的命令允许列表。
- `permissions`：颗粒状开关（e.g. `screen.record`、`camera.capture`）。

Gateway 将这些视为**声明**，并在服务器端强制执行允许列表。 已连接的节点可以在成功连接或重新连接后，通过 `node.pluginTools.update` 发布可选的 agent 可见插件或 MCP 工具描述符。无头节点主机会重启，以应用声明式 MCP 清单变更。此更新方法是唯一的发布路径；插件工具描述符不接受在 `connect` 参数中传入。每个描述符必须使用对提供商安全的工具 `name`，并指定节点当前命令允许列表中的一个 `command`。Gateway 信任已配对节点提供的描述符元数据，过滤掉超出已批准命令范围的描述符，在节点断开连接时移除它们，并拒绝 operator 试图修改其他节点目录的操作。设置 `gateway.nodes.pluginTools.enabled: false` 可忽略节点发布的描述符。

已连接的节点主机会通过 `node.skills.update` 发布其完整的技能替换目录。此 node 角色方法是唯一的节点技能发布路径；技能不接受在 `connect` 参数中传入。每个描述符都包含安全名称、描述以及有界的 `SKILL.md` 内容。Gateway 使用常规技能加载器解析该内容，在节点连接期间将其包含在 agent 技能快照中，并在断开连接时将其移除。设置 `gateway.nodes.allowSkills: false` 可忽略节点发布的技能。
