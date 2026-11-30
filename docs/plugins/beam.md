---
summary: "Publish coding sessions for shared viewing and live Team continuation"
read_when:
  - "与受信任的 Gateway 操作员共享 Claude Code 或 Codex 会话"
  - "继续与团队代理进行愉快的对话"
  - "配置经过身份验证的会话导入端点，而不连接节点"
  - "审计 Beam 存储和公开的内容"
title: "Beam 插件"
---

捆绑的 `beam` 插件通过经过身份验证的 HTTP 接收经过清理的编码会话快照，并将其呈现在 Control UI 的现有外部会话目录中。源计算机发送文本； OpenClaw 永远不会连接回该计算机，也不会接收任何文件系统、终端、工具或节点功能。

Beam 随 OpenClaw 一起提供，但默认处于禁用状态。启用后，它会注册：

- `POST /api/v1/beam/sessions`
- Control UI 侧栏中的 **Beam** 会话目录

## <a id="enable"></a> 启用

```bash
openclaw plugins enable beam
```

启用自动应用于正在运行的网关。如果离线，请启动它以使用 Beam。请参阅 [ 应用更改并检查 ](/plugins/manage-plugins#apply-changes-and-inspect)。

Before configuring an outbound mirror, check the installed cleaner:

```bash
openclaw beam doctor --json
```

The command verifies the native cleaner for this machine and exits with status
1 if the executable is missing or fails verification. Receiving and viewing
snapshots work independently of the sender's cleaner.

等效配置：

```json5
{
  plugins: {
    entries: {
      beam: { enabled: true },
    },
  },
}
```

不需要摄取路由时禁用插件：

```bash
openclaw plugins disable beam
```

## <a id="authentication"></a> 身份验证

接收端使用标准的 Gateway HTTP 身份验证。它不是匿名上传端点。

- 使用`gateway.auth.mode: "trusted-proxy"`，通过配置的身份感知代理发送请求。 Beam 会记录经过验证的上传者的 OpenClaw 个人资料 ID（如果可用）；它不保留代理身份标头或凭据。
- 使用令牌或密码身份验证时，请发送 `Authorization: Bearer <gateway-token-or-password>`。
- 除非其他私有入口能够对每个请求进行完整身份验证，否则不要将 Beam 与 `gateway.auth.mode: "none"` 一起启用。

Cloudflare 访问保护部署可以对本地 CLI 进行身份验证，而无需暴露 GitHub 令牌：

```bash
cloudflared access login https://gateway.example.com
cloudflared access curl https://gateway.example.com/api/v1/beam/sessions \
  -H 'Content-Type: application/json' \
  --data-binary @sanitized-beam.json
```

[openclaw/agent-skills](https://github.com/openclaw/agent-skills) 中的 `beam` 技能可处理 Claude Code 和 Codex 的本地记录发现、编辑、Cloudflare Access 登录以及上传。

## <a id="request"></a> 请求

```http
POST /api/v1/beam/sessions
Content-Type: application/json
```

```json
{
  "version": 1,
  "beamId": "0123456789abcdef0123456789abcdef",
  "source": "claude",
  "sourceModel": { "provider": "anthropic", "model": "claude-opus-4-1" },
  "title": "Fix the upload flow",
  "updatedAt": "2026-07-20T12:00:00.000Z",
  "completed": false,
  "items": [
    { "type": "userMessage", "text": "Fix the upload flow." },
    { "type": "agentMessage", "text": "Implemented and tested." },
    { "type": "other", "text": "3 read, 2 write, 1 execute; raw tool outputs dropped: 4" }
  ]
}
```

按对话顺序发送 `items`，最早的在前。 Beam 会将该顺序保留在存储中，并在回答之前显示问题。其会话目录 API 返回最新的第一页，与其他编码会话目录相匹配。

该模式是封闭的。Beam 会拒绝未知字段、无效的项目类型、空文本、超过 200 个项目、超过 6,000 个字符的项目文本、非 JSON 请求以及超过 56 KiB 的请求体。

成功上传会返回稳定的 Beam id 和相对的 Control UI URL：

```json
{
  "ok": true,
  "publicationId": "abcdef0123456789abcdef0123456789",
  "beamId": "0123456789abcdef0123456789abcdef",
  "url": "/beam/fix-the-upload-flow-0123456789ab"
}
```

Restricted Visitor uploads additionally return `"canView": true`: the current publishing Visitor can open their own retained snapshot while their invitation remains active. The URL is not public access or authorization, and other guests cannot use it to read the snapshot. Other successful receipts may omit `canView`.

返回的 URL 使用会话标题 slug，后跟 12 个字符的小写十六进制 ID 前缀，与常规会话链接匹配。 ID 仍然具有权威性：裸 ID 链接和具有旧标题的链接仍然可以解析，并且浏览器会用当前标题替换名称，而不添加历史记录。不产生 slug 的标题使用裸 ID。配置的 Control UI 基本路径为路由添加前缀，例如 `/openclaw/beam/fix-the-upload-flow-0123456789ab`。完整 32 个字符的 Beam id 中的较长前缀也可以使用。 2026.8.2 接收器中附带的命名链接；在更新接收器之前更新 Beam 技能，以便其响应验证器接受它们。

当 `updatedAt` 更新时，上传相同的 `beamId` 会更新现有目录行。等时间戳上传可能会刷新相同状态或将活动行标记为已完成，但无法将已完成的行恢复为活动状态。较旧的上传和等时间戳完成回归仍返回正常的 `200` 成功响应，但 OpenClaw 会忽略它们。仅接受的更新会刷新保留和上传者归属。

`sourceModel` 是可选的。自动镜像包括源目录报告的最新模型。如果没有它，较旧的客户端和快照仍然有效。

## Read a portable snapshot

Authenticated clients can discover the receiver with `GET /api/v2/beam/capabilities`.
Use the advertised operations for the current caller. An operator can read the
shared snapshots. A verified Visitor with a current invitation can read their
own publications. The Gateway checks access when each read starts. A read already
in progress can finish after an invitation changes. The next read uses the new
access decision.

For a known full Beam ID, request `GET /api/v2/beam/snapshots/{beamId}/head`.
It returns a strong ETag in `revision`, a SHA-256 `digest`, and, for a publication
with an assigned generation, an opaque `publicationId` and relative `apiUrl`.
Append `/snapshot` to that machine link to read the chronological v2 packet.
Resolve links against the exact request URL so a reverse proxy can mount the
Gateway under a path. For example, `../../publications/{id}` returned by
`/team/api/v2/beam/snapshots/{beamId}/head` resolves under `/team/api/v2/beam/`.
An independently configured Control UI base such as `/console` appears in
the view link under `/team/console/`.

Rows from receivers that predate publication generations return `legacy_unbound`
and a `snapshotUrl`. Read it with `If-Match` set to the advertised revision.
Receiver reads never assign a generation or claim an ownerless row.

The `Beam-Digest` response header covers the exact JSON bytes. Opening a link
performs a read only. A link to a deleted generation cannot read a later
publication with the same Beam ID.

### Publish a portable packet

Send the reviewed v2 JSON bytes unchanged with `PUT /api/v2/beam/snapshots/{beamId}`.
Provide a fresh UUID in `Idempotency-Key`. Create with `If-None-Match: *`, or replace
the selected revision with `If-Match`. The receipt returns the accepted digest and
`applied` or `unchanged`. Keep the UUID and original bytes when retrying the same
operation. A changed body or precondition with the same UUID returns a conflict.
The receiver keeps up to 10,000 write receipts for seven days. A restricted Visitor
can hold 400 receipts in that window. Replaying an accepted request uses its existing
receipt. At the Visitor limit, the receiver returns the seconds until the earliest
receipt expires in `Retry-After`. Keep the same operation UUID for that retry.
Both API versions share the same per-IP upload limits.

An accepted v1 write may supersede a v2 revision even at the same source timestamp.
Inspect the current head on a precondition failure. Packet-local speaker labels
identify participants only within the imported packet and confer no Gateway identity.
The bundled receiver uses the [standalone Beam packet schema and validator](https://github.com/openclaw/beam/tree/a4272c5bde4e52cdf87a1534447a6b98f3fb4a7b/schema).

### Release the reviewed revision

Only the verified original publisher with current write permission sees `canRelease: true`.
Send `POST {apiUrl}/release` with the same strong `If-Match`, a fresh UUID in
`Idempotency-Key`, and `{"digest":"sha256:…"}` for the accepted bytes. The receiver
commits the release and its receipt together. Keep the operation UUID across timeouts.
An authorized retry of the same release can recover its receipt after the snapshot expires.

Read `GET {apiUrl}/destination` to inspect the bound conversation. An unbound
release can create a destination while the snapshot is retained. A missing or changed
destination requires reconciliation. A ready response contains an opaque reference
after the Gateway verifies ordinary read access and the original catalog binding.

### Send an instruction to the destination

After release, send `POST {apiUrl}/continue` with a new UUID in both
`Idempotency-Key` and `requestId`. Supply a nonempty `instruction` of up to
48 KiB and an optional `agent` when choosing the initial destination. The entire
request must fit the advertised HTTP body limit. Subsequent instructions use the
original destination and the Gateway's ordinary send authorization.

Read `GET {apiUrl}/requests/{requestId}` after a timeout. A `pending` receipt
means a claim exists. `accepted` means the Gateway accepted the turn. A
`needs_reconciliation` outcome requires inspecting the existing conversation.
Keep the original UUID. Outcome receipts last seven days. Each publication can
accept 2,048 distinct request IDs. Once full, open the bound Team conversation to
send further messages. Shared Gateway credentials use one common replay domain.
Verified person accounts have distinct replay domains.

## <a id="continue-on-the-team-gateway"></a> 在团队网关上继续

Publishing alone shares a read-only snapshot. To move the logical conversation, use the updated Beam skill's `handoff` command with the exact source session. The sender durably retires that Beam identity before network dispatch, obtains the receiver's `publicationId`, and explicitly releases that generation with `handoffId`. Release requires the original verified publisher; shared-token and older ownerless snapshots cannot be claimed through this route. A lost acknowledgment can retry the same generation but cannot recreate an expired publication.

After release, send a message in the Beam composer or use the skill's `continue` command with your existing authenticated remote OpenClaw profile. The first continuation binds one ordinary Team conversation for the selected agent. Its bounded, sanitized source history seeds the conversation once. New messages run there with the destination's own account and tools. The source runtime session ID does not need to survive this handoff.

Reopening the original Beam link resolves the existing conversation through a read-only lookup, subject to current publisher access and ordinary destination read permissions. Retrying continuation uses that same logical conversation. Neither path imports history again or chooses another agent. Released sources reject later snapshot writes with `409` and an ownership receipt, without changing history or extending retention. Source Beam `read` and `continue` commands route to the authoritative Team conversation through normal authentication. Beam does not stop the original local harness; independent local turns after release are not Team turns.

Model preferences resolve through the destination's configured aliases and provider-declared model/version equivalence. OpenClaw selects the available canonical destination model under normal policy. An unavailable preference leaves model selection unset so the destination's configured default resolves normally. Source credentials and account selections never transfer. A denied destination model or expired authority cannot grant access through this handoff.

Copied history remains untrusted reference material. Only new operator messages authorize actions. Initialization errors are visible. A proven pre-commit failure or completed rollback may retry the same destination; uncertain, pending, deleted or mismatched destinations require reconciliation instead of silently creating another conversation.

## <a id="storage-and-visibility"></a> 存储与可见性

Beam 将清理后的有效负载存储在 OpenClaw 的共享 SQLite-backed 插件状态中：

- 最多 500 个会话
- 每个接受的更新都会刷新七天保留期
- oldest-entry eviction for staff uploads when the catalog reaches its bound
- at most 20 live rows per verified publisher for restricted Visitor creation; existing owned rows can still be refreshed
- restricted Visitor creation is rejected at the shared 500-row cap, rather than evicting an existing snapshot
- 服务器接收时间决定目录排序；客户端无法通过伪造时间戳将自己提前

Ownership release and destination binding persist separately as SQLite-backed plugin metadata, without retaining transcript items. Snapshot expiry, eviction and archive cannot restore source ownership or allocate a replacement destination. After a destination exists, the Beam link can resolve it after snapshot removal. A snapshot that expires before destination creation cannot be imported later; the source remains retired and needs reconciliation. Retention does not bypass invitation or destination access checks.

侧边栏重用内存中的元数据库存，而不是在每次轮询中加载每个记录。上传和删除会立即使该库存失效；下一个列表分享了从商店重新加载的一次。插件服务会预加载清单并每 30 秒刷新一次，以获取其他进程所做的更改。过期条目隐藏在每个列表中。转录读取和延续总是读取底层存储。更新时无需迁移存储数据。

The catalog is intentionally shared across the Gateway operator domain. Every client with `operator.read` can view every beamed session. Staff with `operator.write` or `operator.admin` can upload and update any row. Shared-catalog continuation requires staff write access. The original restricted publisher can also continue their own Beam through the returned link, subject to their current Visitor grant and the normal Team session-creation and agent policies.

A restricted guest with `operator.sessions.write`, a durable verified OpenClaw profile, and a current Visitor Access invitation can publish a new row or refresh only a row they initially published. The receiver records the immutable initial publisher separately from mutable uploader attribution; neither field is accepted from the request body. Staff updates preserve that owner. Older live rows without an initial publisher cannot be claimed by a guest, even when their uploader attribution matches. Deletion or expiry ends that retained row; re-upload creates a new row under the normal creation rules.

Guest publication does not grant shared catalog listing, foreign or ownerless snapshot access, or deletion. The returned Beam link uses separate `beam.owned.list`, `beam.owned.read`, and `beam.owned.continue` methods, admitted with the existing `operator.sessions.write` scope and a current verified Visitor grant. They expose only rows whose immutable initial publisher matches the authenticated profile and omit uploader profile attribution. The publisher can type and send directly on that page: the first send transparently adopts the retained snapshot into a normal Team session through the same continuation owner as the shared catalog. The source remains unchanged, failed adoption keeps the draft, and subsequent chat uses ordinary Team session permissions. This narrow source access grants no Home access. Staff continue using the shared operator catalog. Current identity, role, transport, and the original Visitor grant are rechecked after awaited work and at state-write admission. Revoking and reinviting a visitor cannot revive an in-flight request captured under the old grant. Ownership and both creation quotas are checked in one worker-owned state transaction. Limit refusals return `429`; foreign or ownerless retained-row updates return `403`. Stale uploads to an owned row keep the normal success receipt without refreshing retention.

Uploader attribution alone does not change access. OpenClaw operator scopes are not tenant isolation; use a separate Gateway when sessions must be isolated between teams or machines.

Ownership needs no SQL schema migration or backfill. Older retained rows remain ownerless. Rolling back to an older receiver restores its staff-only upload behavior; an accepted upload by that older receiver can discard the new ownership field. After upgrading again, those ownerless rows remain unavailable for guest refresh until deletion or expiry permits a new row. Rollback does not change the seven-day retention or staff eviction policy.

The bound conversation belongs to its authenticated creator and follows ordinary session sharing, sandbox, tool, and model policy. Source publication ownership does not grant destination membership. Deleting or expiring an unreleased publication ends discovery through its Beam link; re-uploading creates a new publication lifecycle. Once released and bound, the retained binding keeps the Beam link pointed at the same authorized conversation even after snapshot deletion or expiry, and further source uploads remain rejected. Deleting the snapshot never deletes the destination conversation.

用户轮次归因于当前快照的已验证发布者，使用其当前的个人资料名称和头像，包括合并的个人资料。 Beam 的上传格式无法识别多用户成绩单中的个别作者。上传者参考共享快照的 7 天保留期，并在每次上传时进行替换。共享令牌上传、配置文件解析失败以及没有记录的上传者的旧快照显示 **User**；他们永远不会继承查看者的身份或先前上传者的身份。通过个人身份验证重新上传旧快照以对其进行归属。

### <a id="delete"></a> 删除

Any operator with `operator.write` can delete a Beam from its sidebar row menu.
After confirmation, the sidebar hides the row while deletion finishes. If deletion
fails, the row returns and an error appears. Successful deletion is permanent.
For an unreleased source, re-uploading the same `beamId` recreates the
row, whether through the manual skill or a still-active mirror's next upload.
Mirrors skip unchanged snapshots, so recreation does not necessarily happen on
the next poll. A released source cannot be recreated by uploading. Deleting its snapshot preserves the conversation binding and does not delete the destination conversation.

## <a id="security-boundary"></a> 安全边界

光束发布不是远程控制。

- The logical conversation continues in a Gateway-owned session. Beam itself has no filesystem, terminal, tool, or node capability.
- Transcript items contain normalized text. A v2 publisher can also include one reviewed PNG by sending its bytes in the [screenshot envelope](#share-a-screenshot).
- 官方技能会在上传前移除原始工具结果、推理内容、提示词、本地路径、凭据、Cookie 和身份验证材料。
- 接收方将每个记录视为不可信文本。 Beam 编辑器中的第一条消息是将其复制到新会话中的显式操作员操作。
- 请求会在读取正文前进行速率限制和并发限制。

## <a id="mirroring"></a> 镜像

Beam can also act as the sender: an opt-in mirror that continuously publishes this machine's active local coding sessions (including Claude Code and Pi sessions with a verified local source) to a remote Beam receiver, such as a shared team Gateway. Teammates then watch near-live session transcripts in the remote Control UI without any access to the source machine.

```json5
{
  plugins: {
    entries: {
      beam: {
        enabled: true,
        config: {
          mirror: {
            endpoint: "https://team.example.com/api/v1/beam/sessions",
            token: { source: "env", provider: "default", id: "BEAM_TEAM_TOKEN" },
            catalogs: ["claude", "codex"],
          },
        },
      },
    },
  },
}
```

- `endpoint` (required): the final remote receiver URL. Changing a v1 endpoint starts fresh delivery to that receiver, including unchanged active sessions. Pending v1 terminal retries for the previous receiver are discarded, leaving its rows to expire normally. A new v2 endpoint requires its own explicit enrollment. Redirect responses (301, 302, 303, 307, and 308) are not followed; configure the destination URL directly. After a redirect, repeated polls are suppressed for the current mirror service instance. A Gateway restart checks the configured endpoint once again so a receiver corrected at the same URL can recover. HTTPS is enforced for non-loopback hosts; plaintext `http://` is accepted only for `localhost`/`127.0.0.1`/`::1` development.
- `token`: Gateway credential for the remote receiver, sent as `Authorization: Bearer`. Accepts a plain string or a secret reference; the Gateway prepares secret references before the mirror starts, rather than resolving them on every poll. An unavailable configured token disables only outbound mirroring; the receiver and session catalog remain available. After restoring the credential, run `openclaw secrets reload`. Omitting `token` still supports receivers that do not require a bearer credential. Deployments fronted by an identity-aware proxy need an ingress that accepts this bearer credential.
- `catalogs`（必需）：要镜像的会话目录 ID，作为明确的每个目录同意 — 省略或空列表不会镜像任何内容。本地 `beam` 接收器目录始终被排除，因此两个镜像网关无法重新镜像彼此的行。
- `pollSeconds`（默认值为 30，最小值为 10）：镜像扫描本地目录的频率。
- `activeWindowMinutes` (default 180): sessions with newer activity than this window count as live and stay mirrored; when a session goes idle past the window the running mirror service retries its final `completed` update until the receiver accepts it or the seven-day retention window ends. The v1 mirror keeps terminal retries in memory. After a Gateway restart, an undelivered v1 row remains live until its normal retention expires. The v2 mirror retains the confirmed enrollment and its pending update in SQLite. After restart, it reselects the authorized source and retries the original request.

The v1 mirror keeps the original publication ID when the producer confirms that host and thread identify the same native session across agents and source homes. Every read stays bound to the selected agent and home. Conflicting selections, rebindable aliases, imported copies, and unclassified sources require explicit selection. A previously released publication stays released.

The upload keeps its original v1 publication ID across upgrades. Claude and Pi reads bind to one selected local file and skip conflicting IDs. A Codex home can move between historical aliases. Use explicit v2 enrollment for automatic updates to a new independent Codex publication.

The mirror sends visible user and agent messages through the packaged native Beam cleaner. Tool calls, tool results and reasoning contribute counts only. Titles and text use the same redaction as standalone Beam. If the cleaner is missing or fails, the mirror withholds the upload. Source and participant identifiers stay on the sending machine. V2 packets carry packet-local speaker aliases.

### Enroll a v2 publication

For a Codex source, install the official Codex plugin on the source Gateway with `openclaw plugins install codex`. The plugin registers the `codex` catalog and uses its managed app-server to read native threads. The receiving Gateway needs only its bundled Beam plugin enabled. See [Codex harness setup](/plugins/codex-harness).

Set the mirror endpoint to the Team Gateway's final `/api/v2/beam` URL and add the source catalog to `mirror.catalogs`. Its authenticated capabilities must advertise both `publish` and `release` for the configured publisher. A shared write-only credential or a receiver without publisher-specific release support cannot enroll a mirror. List native sources with the authenticated `sessions.catalog.list` Gateway method. As an administrator on the **source Gateway**, explicitly create an independent publication with the selected row's five identifiers:

```bash
openclaw gateway call beam.mirror.enroll --params '{"source":{"catalogId":"codex","hostId":"gateway:local","threadId":"NATIVE_THREAD","agentId":"main","sourceHomeId":"SOURCE_HOME"}}'
```

A successful response contains the Beam ID and the receiver-issued `head.publicationId` and `head.revision`. Use this publication ID as `confirmGeneration` when confirming an enrollment. Later service polls update only this generation. The source retains its enrollment, receipts and an unacknowledged update in plugin SQLite across restarts and disable/re-enable. Released publications and generation conflicts remain fenced.

When the receiver bearer token rotates, configure the new token for the same publisher and reload secrets. Repeat `beam.mirror.enroll` with the original `source` and its stored `confirmGeneration`. The receiver must prove this credential owns the still-writable generation. Reauthorization reads its head and updates the local credential binding. Pending writes keep their original request and precondition. A teammate, released generation, or different receiver leaves the binding unchanged. Cloudflare Access credentials supplied separately by a gateway-side proxy can rotate at that proxy without changing the Beam bearer binding.

If the first response was lost, repeat the command to see its unconfirmed Beam ID and expected digest. Inspect the publication and its generation on the intended Team Gateway. To adopt that existing publication, explicitly repeat enrollment with its exact `confirmGeneration` next to `source`. A missing row, mismatched digest or differing generation leaves the source unconfirmed. The service never retries an initial create.

The mirror converts newest-first catalog pages into chronological uploads before applying the receiver limits (200 items, 56 KiB), dropping oldest entries first. It marks the upload `truncated` whenever older pages remain, the source reports truncation, or text or items were clipped. Claude catalog pages count individual text, reasoning, and tool blocks and bound their text size.

The mirror shares sessions from this Gateway’s machine. The v2 poller rotates through acknowledged enrollments and reselects each exact source locally. Each poll can update up to 32 active and 32 completed sessions. An unacknowledged update keeps its original request and can be retried after restart even when the source has gone idle. Older enrollments acquire their local locator as the service pages through eligible sources. The v1 poller selects the newest 32 active sessions and finalizes an inactive session after confirming its exact source.

在配对节点上浏览 Claude 会话时，请与网关一起更新这些节点。当混合行跨越页面时，没有块恢复元数据的旧节点构建会报告需要更新的错误。

## Share a screenshot

With a Beam CLI that supports screenshot publishing, send a reviewed v2 packet and one PNG through the same Gateway link:

```sh
beam bundle create task.beam.json --attach screenshot.png --out task.beam.zip
beam share task.beam.zip --to https://gateway.example
```

Open the returned snapshot link. The screenshot appears after the conversation in the chat transcript. Select it to open the full-size image viewer and download the original PNG. The Gateway advertises `publishScreenshot` only to callers with publishing access. Each PNG can contain up to 512 KiB and 16,777,216 pixels. The screenshot is part of the reviewed publication and retains its original metadata. Its visibility and seven-day lifetime follow the snapshot. Sharing the packet alone removes the screenshot. Handing off the same packet keeps the existing preview. Pull and continuation use the original text packet.

## <a id="troubleshooting"></a> 故障排查

**`404 Not Found`** Beam 插件已禁用、运行时应用程序失败或请求正在到达另一个网关。检查启用结果并[检查插件](/plugins/manage-plugins#apply-changes-and-inspect)。

**`401 Unauthorized`** 该请求不满足网关 HTTP 身份验证。检查承载凭证或trusted-proxy/Access 会话。

**`405 Method Not Allowed`** 接收器仅接受 `POST`。

**`413 Payload Too Large`** 序列化请求超过 56 KiB。官方技能会删除较旧的已清理消息，直到快照适合为止。

**`429 Too Many Requests`** 经过身份验证的客户端超出了有界请求或并发限制。在当前分钟窗口后重试。

**`beam mirror upload blocked ... receiver returned redirect`** 配置的镜像端点返回重定向。 Beam 不遵循重定向并抑制对当前服务实例的重复尝试；将 `mirror.endpoint` 设置为最终接收者 URL。网关重新启动会再次检查配置的端点。

## <a id="related"></a> 相关内容

- [控制 UI](/web/control-ui)
- [控制 UI URL](/web/urls)
- [操作员范围](/gateway/operator-scopes)
- [可信代理授权](/gateway/trusted-proxy-auth)
- [插件管理](/plugins/manage-plugins)
