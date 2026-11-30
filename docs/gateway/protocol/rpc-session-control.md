---
summary: "会话控制 RPC 系列：列出、发送、流式传输、分叉和生命周期方法"
read_when:
  - "列出、过滤或分页会话"
  - "发送、流式传输或中断代理运行"
  - "分叉、存档或删除会话"
title: "网关协议会话控制"
sidebarTitle: "会话控制"
doc-schema-version: 1
---

会话控制 RPC 系列：会话列表和过滤、消息发送和流式传输、运行生命周期以及会话维护。

`chat.send` 拒绝格式错误的会话密钥、`agentId` 和代理限定密钥冲突以及与 `INVALID_REQUEST` 不明确的不限定目标。当密钥无法识别代理时，显式选择代理。

`chat.send.timeoutMs` overrides the agent run deadline. Omit it to use
`agents.defaults.timeoutSeconds`; keep a client's acknowledgment or reply wait
budget separate. Ending a client-side wait does not abort accepted work.

`chat.send.idempotencyKey` identifies one submission in the current session.
Retry the same content with the original key after a lost acknowledgment.
Before dispatch, the Gateway checks the recorded user message (`<key>:user`)
or durable input receipt through an indexed submission lookup, not a history
scan. A recorded submission cannot dispatch another turn or append another row,
even after the in-memory deduplication cache expires or the Gateway restarts.
Attachments, commands through `chat.send`, and per-message overrides use the same
check. Reusing a recorded key with different content returns `INVALID_REQUEST`
with `details.reason: "chat-request-conflict"`.

A duplicate returns the cached acknowledgment when available, otherwise
`{ runId, status: "in_flight" }` for accepted or recorded input with a live owner, or
`{ runId, status: "ok" }` for a recorded submission without a live owner.
An admission reservation without accepted or recorded input returns a retryable
error so the sender retains its pending payload.
This confirms acceptance, not completion or automatic restart recovery. The
guarantee lasts while the user row or input receipt remains in that session;
it does not cross a deleted or replaced session. RPC methods other than
`chat.send` retain their own retry contracts.
A same-key retry reconciles the recorded submission without appending another
user message. It does not revive legacy interrupted input or grant new execution
authority. Only queued user input IDs captured in the graceful-shutdown marker
follow the session’s resume input under each sender’s current authority. Older
crash-left queued rows remain inert. Structured Goal requests retain their own operation
receipts and conflict checks, including retries after preparation fails.
Retain the original `sessionId` when replaying a submission; a missing or different
current physical session rejects that retry. The Control UI also keeps its
transcript-root guard for non-steering sends.

会话行包括 `snapshotAt`，即自 Unix 纪元以来网关的采样时间（以毫秒为单位）。缓存的行保留其原始采样时间。客户端使用它来订购读取快照，包括仅运行时的更改，这些更改不会提前持久化 `updatedAt`；请求顺序打破了同等时间的关系。在不采样元数据的情况下读取观察结果保留请求顺序协调。此读取时间戳不会取代事件排序或会话身份检查。

一旦会话存储被允许，直接会话目标的授权仅准备所请求的行。脏目标在授权之前必须通过存储数据验证；不相关的行继续在后台验证。准备后再次检查方法范围、配置文件绑定和启动可用性。 `sessions.list` 首先授权调用者的范围，并将行有效性和可见性过滤留给会话读取器。

`sessions.describe` 和 `sessions.get` 是连接绑定的观测值。断开连接会取消进一步的行准备重试，包括授权期间的准备、运行中准备完成后的准备。重新连接并发出新的读取以获得当前结果。接受的会话突变保留其现有的完成生命周期。

Session rows include `modelDisplayName` when the Gateway already has the selected model's catalog name. Clients can show it before loading the model catalog. The name does not grant model access or identify the model serving a run.

更改会话的模型或本机运行时同意可以等待运行时准备。在此等待期间，仍然可以创建或更新其他会话。对同一会话的更改保持有序，并且如果捕获的会话状态在提交之前发生更改，则准备好的更改将被拒绝。

模型目录读取 `sessions.create`、`sessions.patch`、`sessions.patchMany`，并且通过 `sessions.catalog.continue` 的网关副本共享每个请求 20 秒的预算。在受影响的会话更改提交之前，停滞的目录或取消的调用者返回可重试的 `UNAVAILABLE`。 `sessions.patchMany` 保留有序的每个目标结果；独立的成功目标仍然坚定不移。

会话列表顺序随着提交的会话元数据的变化而增量更新。每个请求在分页之前仍然应用当前的可见性、活动和时间过滤器。当存档会话的显示行从内存中释放时，它们会保留其列表位置。

Participant `sessions.changed` events report changes to participant identities or
their ordering. Repeated contributions that update only internal counts and
prompt timestamps do not emit another participant notice.

项目最近使用所选会话的物理代理所有者批量读取存储库工作区。项目和会话目录列表使用提交的会话元数据，而无需等待不相关的运行时所有权或显示行准备。不确定的会话元数据和成员资格在选择之前仍然会进行协调，并且响应会在传递之前重新检查当前调用者和贡献会话身份。

Session member listing and recipient selection also use committed metadata and
the resident creator index. Adding a member does not wait for unrelated session
display or worker-placement refreshes; sharing management permissions are still
checked after preparation and at the write boundary.

GitHub publication options read independent account status and publication receipts concurrently. Cold receipt reads load the publication reader without initializing unrelated shared-state commands. The response still checks current session access and personal account authority after those reads settle. A publication that failed before capturing its workspace snapshot remains visible without waiting for pull-request discovery; there is no accepted snapshot to compare with published work. Recovery reads branch-list facts without waiting for pull-request diff statistics or check rollups. Successful commit/tree coverage proofs are reused for up to 90 seconds for the same repository, head, accepted snapshot, and credential scope; each read still checks current session access and the current pull-request candidates.

Automatic publication recovery for the shared agent account stops after three failed attempts
in one Gateway process.
A publication older than one hour gets one final recovery attempt, including
after a Gateway restart. If the outcome remains unconfirmed, the Gateway records
a failed status and an ordinary message in the owning conversation. Saved work
and recorded GitHub effects are retained. Inspect the original target, branch,
and pull request before requesting a new publication: the earlier request may
already have succeeded. Pending requests continue to block overtaking recovery;
a terminal result no longer blocks a new request.

## <a id="session-control"></a> 会话控制

- `sessions.catalog.list` lists external session catalogs. Pass `metadataOnly: true` when a client needs catalog IDs, labels, capabilities, and share-route metadata without enumerating hosts or sessions. This mode returns the normal catalog objects with `hosts: []`; it retains agent and catalog selection, skips row filtering/pagination, and emits no host progress events. Omit the flag for full listing, including the host availability needed for terminal selection. With no registered catalogs, the result is empty without waiting for session storage readiness. Catalog reads can pass parked reconnect subscriptions; mutation ordering is unchanged. The Control UI uses metadata-only discovery for the new-session picker and hidden-source labels in Settings.
- `sessions.catalog.import` （`operator.write`） 在普通网关会话中保留可读的目录记录。通过`{ catalogId, hostId, threadId, agentId?, sourceHomeId?, displayName? }`；调用者可见性和提供者解析匹配目录读取。可选 `displayName`（1–500 个字符）仅设置新创建的导入的演示文稿标题；现有的导入保留其标题。 Control UI 和 CLI `--all` 提供目录行名称（如果可用）；没有标题的导入使用 `Imported <catalog label> session`。关闭结果为 `{ sessionKey, importedItems, totalItems, complete, created }`，具有非负整数项目计数。 `importedItems` 统计新追加的源项目，`totalItems` 统计读取的源项目，`created` 报告目标会话是否已创建。为同一代理重新导入相同的定位器会重用其会话并仅附加未见过的项目。导入保留最多 50,000 个项目或 64 MiB 的最新历史记录，并具有现有的每个项目文本限制； `complete: false` 表示较旧的历史记录被一定程度地省略。它记录源出处并将内容标记为不受信任的参考材料，无需本机延续、模型锁定或节点运行绑定。请参阅 [ 导入成绩单 ](/nodes/session-catalogs#import-transcripts)。
- `sessions.list` 返回当前会话索引，包括配置代理运行时后端时的每行 `agentRuntime` 元数据。 `hasActiveRun` 是权威的聚合直接会话活动事实。投影时，`activeRunIds` 是完整的精确活动集；空数组证明会话空闲。如果聚合活动为 true，而省略该字段，则另一个运行时所有者处于活动状态，但其确切身份不可用。快照遗漏意味着身份不可用。对于增量事件，省略意味着没有变化，`null` 是仅事件逻辑删除，可将缓存的确切 ID 清除为不可用，并用数组替换缓存。客户端仅关联他们在本地拥有的或从请求、历史记录或事件接收到的确切 ID，并且从不选择第一个列表条目作为所有者。当启用云工作线程放置或存在持久恢复状态时，会话行还包括关闭的 `placement` 状态（`local`、`requested`、`provisioning`、`syncing`、`starting`、`active`、`draining`、 `reconciling`、`reclaimed` 或 `failed`）以及特定于状态的环境、所有者纪元、工作区、捆绑包、ACK- 游标或恢复字段。工作器和终端放置可能包括 `providerId`、`profileId` 和可选的封闭 `machine` 对象：`class`（1–128 个字符）、`os` 和 `osLabel`（每个 1–64 个字符）以及整数 `cpu` 和`memoryGb`（每个 1–65,536）。每个机器字段都是可选的；未知字段和空机器摘要被省略。类和 OS 使用选定的覆盖或提供者目录默认值，标签和容量来自该目录。在目录可用之前，仅显示已知类别和 OS 覆盖。本地和请求的展示位置从不携带机器身份。活跃展示位置可能包括带有 `status`（`ok`、`warning` 或 `critical`）、`availableBytes`、`totalBytes` 和 `observedAtMs` 的咨询 `diskSpace` 示例。当网关正在传输或节点正在安装新的运行时时，配置和活动放置可能包括 `workerRuntimeInstall`：`phase`（`transferring` 或 `installing`）、`transferredBytes`、`totalBytes`、`startedAtMs` 和`updatedAtMs`。安装完成后，该进程本地进度就会清除；进度更改会发出 `sessions.changed`。活动配对设备放置还包括 `runner: { kind: "device", status: "available" | "offline", deviceId? }`； `deviceId` 命名托管放置的配对设备（用于 `autoDevice` 调度的选定主机），非设备放置省略该字段。此可用性是进程当前的，源自精确的活动环境绑定和重新连接范围的节点运行程序证明，并在网关重新启动后开始离线，直到运行程序重新连接。运行器可用性更改仅针对受影响的活动设备放置发出带键的 `sessions.changed` 快照，因此客户端无需重新加载会话列表即可更新保留的行。仅容量库存更改不会使会话行失效。行包含所有权投影 - 一次性写入 `createdActor`、可变 `owner`（参与者加上 `assignedBy`/`assignedAt`）、有界 `participants` 列表（所有者除外，最多 4 个参与者）以及完整的 `participantCount`；演员显示标签和头像是在读取时根据当前配置文件和代理身份解析的。通过 `creatorId` 通过不可变的 `createdActor.id` 进行过滤；通过 `ownerId` 按当前可分配所有者进行过滤，当未分配所有者时回退到 `createdActor`。完整的 `owners` 方面独立于分页，并且不会被任何查询过滤，因此客户端可以呈现完整的所有者选择器。经过身份验证的呼叫者可以传递 `involvingMe: true` 来仅保留呼叫者拥有或已提示的会话，并根据完整的参与者历史记录（仅限配置文件支持的人类参与者）进行评估。
- `sessions.list` 接受 `excludeDock: true` 以忽略在所有权和人员方面、计数和分页之前使用 `surface: "plugin-dock"` 创建的对话。行将 `isDock` 与 `createdSurface: "plugin-dock"` 一起公开。普通 Control UI 发现和 Workboard 名册使用此过滤器；精确会话读取和深层链接保留其正常访问检查。 `sessions.search.scope` 接受相同的过滤器。
- `sessions.list` 接受 `includeOwnerSessionCounts: true`，为有效的人性化所有者返回 `{ profileId, open, running }` 的完整 `ownerSessionCounts` 数组。计数在分页之前使用呼叫者可见的匹配会话，并将合并的配置文件解析为其主要身份。 `open` 统计未归档会话；当 `running` 具有直接执行代理轮流工作或活动委托子代理后代时，使用与会话行相同的后代活动投影，对每个对话进行一次计数。它包括仅后代工作和稍后转入保留的子会话，但不包括排队的仅直接工作和过时的存储运行状态。所有列表过滤器仍然适用。对于侧边栏范围的摘要，请省略 `agentId` 和 time/search/owner 过滤器，排除 global/unknown 标记，并使用 `excludeSubagents`、`excludeCron`、`excludeSystem` 和 `excludeDock`；小的 `limit` 不会截断计数。与基于有界关联的 `people` 方面不同，此数组不受人员选择器限制。仅当响应包含 `ownerSessionCounts` 时，不存在的配置文件才意味着零；省略的字段不会建立计数。客户端在 `sessions.changed` 上刷新此摘要，包括无密钥 visibility/profile 失效，而不是根据分页会话行或人员存在来重建它。
- `sessions.list` 首先接受 `sortBy: "activity"` 最新活动，无引脚优先级。其时间戳是最后一次完成的运行 （`lastActivityAt`） 和最后一次 user/channel 输入 （`lastInteractionAt`） 中较晚的一个。没有有效活动时间戳的会话回退到 `updatedAt`，然后是 `createdAt`；缺少时间戳则排在最后。在这种模式下，`activeMinutes` 使用相同的时间戳。过滤和排序发生在分页之前，会话键打破了时间戳关系。默认的 `updatedAt` 顺序将 pin 放在第一位，并按元数据更新年龄进行过滤； `lastInteractionAt` 保留其仅输入排序。
- For a negotiated Control UI connection without general write access, `sessions.list` returns ordinary `compact` and `sidebar` windows when no `pinned` filter is requested. Neither personal nor legacy pin metadata ranks those pages or appears on their rows. Owner, visibility, search, sort and offset rules still apply. An explicit `pinned` filter and signed requester tools still use the caller's saved pins; the diagnostic `source` never selects the caller or layout.
- `sessions.list` returns `activityExpiresAt` when a visible candidate can age out of `activeMinutes` or a saved personal pin used by the query can wake from snooze. This epoch-ms deadline can come from a session outside the returned page. The boundary is inclusive: use the response `ts` as the Gateway clock and reread after `activityExpiresAt`. Without a pending boundary the field is absent. This does not replace session-change invalidation.
- `sessions.list` 接受 `activityPulseBoundaries`，在调用方本地时区计算的 2–64 个严格升序纪元-毫秒边界。返回的`activityPulse.buckets`统计每个半开区间的活动；会话、运行和可选的不同人员计数涵盖了分页之前的完整过滤结果。 `started` 对 `activeMinutes` 内创建的会话进行计数，并且当该时间过滤器不存在时被忽略。
- `sessions.subscribe` 为当前 WebSocket 客户端启用会话更改事件，并接受与 `sessions.list` 相同的参数以在同一响应中返回初始列表。空 `{}` 参数仅返回订阅确认。当该客户端断开连接时订阅结束。请参阅 [ 会话列表 bootstrap](/gateway/protocol/rpc-bootstrap-and-events#session-list-bootstrap)。
- `sessions.messages.subscribe` and `sessions.messages.unsubscribe` toggle transcript/message event subscriptions for one session. Pass `includeApprovals: true` to also receive sanitized `session.approval` lifecycle events for approvals whose persisted audience includes that exact session and whose reviewer binding authorizes the subscribing client. The subscribe response then includes a bounded pending `approvalReplay`; it is authoritative when `truncated` is false. Reconnect requests for the same session and reviewer share a bounded, revision-checked replay, including successive groups in a burst. The approval store indexes pending records by session and updates that view from committed receipts, so warm replay selects only that session’s approvals. Queued approval writes, expiry deadlines, visible changes, and database closure or replacement prevent reuse; due expirations and corrupt pending rows still settle through the approval writer before the reply. Expired approvals are reconciled before selecting the pending replay. Approval activity outside that session and reviewer does not invalidate the replay. If visible approval state changes during preparation, the Gateway returns `UNAVAILABLE` and rolls back the provisional subscription so the client can retry. The opt-in is per subscribe call, not sticky: re-subscribing to the same session without `includeApprovals: true` removes an existing approval subscription. In addition to normal session-read authority, this opt-in requires `operator.admin`, or `operator.approvals` on a paired device.
- `sessions.preview` 返回特定会话密钥的有界转录预览。冷记录返回 `status: "cold"` 和空 `items` 数组。批量预览请求将存档的有效负载保存在冷存储中；打开聊天或请求历史记录可以恢复它们。客户端应显示此状态的存档历史占位符。
- `sessions.storage.status` 返回每个代理的脚本计数、数据库和存档大小以及后台维护状态 （`operator.admin`）。
- `sessions.storage.run` 使用应用的策略启动或加入后台归档批处理并立即返回 （`operator.admin`）。当 `maintenance.running` 为真时，请遵循 `sessions.storage.status`。如果请求客户端断开连接，批处理将继续。请参见 [ 冷转录本存储 ](/reference/session-management-compaction/maintenance#cold-transcript-storage)。
- `sessions.describe` 返回一个网关会话行以获取确切的会话密钥，包括会话列表和聊天历史记录中报告的当前呼叫者的 `sharingRole`。
- `sessions.branches.list` 列出持久的转录分支，与结帐可用性无关。标签和活动同时更新不会使列表失效；对会话标识或读取访问权限的更改仍然会拒绝读取。
- `sessions.github.options`, `sessions.github.publish`, `sessions.github.status`, and `sessions.github.confirm` accept optional `agentId` alongside `sessionKey`. Carry the selected session's agent through all four calls, especially for the shared key `global`, which does not identify its owner. An explicit agent must be configured and match any agent-qualified session key; malformed, unknown, or conflicting owners return `INVALID_REQUEST` before publication. Tool-originated publication remains bound to the tool caller's session and agent. Publication and confirmation report lease acquisition through `error.details.leaseAcquisition`: `held` returns `FORBIDDEN` with the recorded holder and lease epoch; `store-unavailable` returns retryable `UNAVAILABLE` with a closed `reason` code (`sqlite-busy`, `lifecycle-busy`, or `storage-error`); caller cancellation returns non-retryable `UNAVAILABLE` with `aborted`, the caller-signal reason, and elapsed time. SQLite owns bounded write admission. Retry the same publication idempotency key or confirmation request after a reported store failure clears; acquisition failure does not start publication effects. A workspace already occupied by a turn or reconciliation remains retryable `UNAVAILABLE`. `sessions.github.options` may return `stale: true` with cached account display facts while native authentication or credential verification refreshes in the background. Failed native refreshes retire the cached account; publication and API-read token rotation checks still require current authentication. Concurrent `sessions.github.options` requests for worktrees in the same registered repository share Git discovery. Positive repository facts expire after 15 seconds; a different database or registered repository identity uses a separate cache entry. Options qualify the repository origin, while publication still resolves the selected checkout live, and each options reader rechecks its own session, worktree registration, and connection before delivery. `sessions.github.options` has a five-second handler deadline and returns retryable `UNAVAILABLE` on timeout. Retry options discovery; expiration prevents late delivery and further read steps without cancelling an OAuth token rotation already owned by the lifecycle service.
- `sessions.resolve` 通过密钥、原始会话 ID、标签、Control UI 短 ID 或 `reference: { key, slug? }` 解析或规范化会话目标。参考搜索可见的活动和存档会话：其精确的规范化密钥获胜，然后将可选的显示名称段与 UUID- 支持的会话进行匹配。参考发现保留会话列表可见性规则；单独的 `key` 选择器保留精确键读取语义。不明确的参考文献和短 ID 最多返回 10 个候选者作为成功的 RPC 结果。设置 `allowMissing: true` 以在没有会话匹配时接收 `{ ok: false }`。
- `sessions.create` 创建一个新的会话条目。在具有 `agents.ownership: "explicit"` 的队列中，具有代理资格 `parentSessionKey` 且没有 `key` 或 `agentId` 的请求会在父代理下创建子代理。显式子密钥或 `agentId` 保持优先级，旧队列保持其现有的默认位置。当应用沙箱遏制时，将根据所选代理的已解析工作区检查本地 `cwd` 和项目路径：接受其中的别名，并拒绝在其外部解析的符号链接。可选的 `model`、`contextWindow` 和 `thinkingLevel` 值以原子方式保留初始模型、通告的上下文窗口选择和推理覆盖；可选 `category` 将会话分配给自定义组并在首次使用时注册该组。 `worktree: true` 提供托管工作树；可选 `worktreeBaseRef`/`worktreeName` 选择基本引用和分支名称，`execNode` （`operator.admin`） 将会话 exec 绑定到节点主机。如果没有 `worktreeName`，OpenClaw 会从会话标签或生成的第一条消息标题中派生出一个可读的名称，然后回退到甲壳类主题的名称；已被其他所有者、本地分支或非托管路径占用的名称会收到数字后缀。创建的工作树在结果中回显并保留在会话行 （`worktree: { id, branch, repoRoot }`） 中。当条目创建但其嵌套首字母`chat.send`被拒绝时，成功结果包括`runStarted: false`和`runError`；客户端可以保留提示并根据返回的会话密钥重试。使用 `emitCommandHooks: true` 传递 `parentSessionKey` 的调用者还应该声明不同子级的生命周期处置：`succeedsParent: true` 以 `session_end` 结束父级，而 `false` 保持父级活动并仅发出子级的 `session_start`。省略 `succeedsParent` 会保留现有客户端的旧父级翻转行为。该配置需要父链接和命令挂钩；分叉无法继承其父级。主会话重置行为未更改，因为没有创建不同的子会话。新行标记有来自可信创建路径的一次写入创建来源（`createdVia`、`createdActor`、`createdAt`）；采用现有密钥永远不会重新标记它。对于人类配置文件参与者，当投影行时，`createdActor.label` 是从当前用户配置文件解析的，并且永远不会存储在会话条目中，因此配置文件重命名不会漂移。会话行还携带 `parentSessionKey`（导航父级，持久化）、`controlOwnerSessionKey`（实时运行时控制器）、`forkSource`（精确的源密钥 + 分叉的转录本生成）和 `previousSessionId`（同一密钥下的先前转录本生成）。
- `sessions.dispatch` moves an authorized local OpenClaw or Codex session with a live, registry-owned session managed worktree to a paired device or configured cloud profile. Pass `{ key, deviceId, agentId? }` for an explicit device, `{ key, autoDevice: true, agentId? }` for automatic paired-device selection, `{ key, profileId, machineClass?, agentId? }` for an explicit profile, or `{ key, agentId? }` to look up the managed worktree's normalized origin in `cloudWorkers.projectProfiles`. These target modes are mutually exclusive and explicit targets take precedence over project-profile lookup. Automatic selection first ranks worker-slot runtimes by admitted work relative to worker capacity, then by free slots after accounting for pending dispatches, and finally by device ID; runtimes without worker slots use device ID order. Only host eligibility failures detected before workspace preparation begins are retried, after any failed allocation is cleaned up, with up to three ranked candidates total. Other errors are returned immediately; workspace preparation and work already started are never replayed. Explicit and automatic device dispatch and explicit-profile dispatch require `operator.write`. Explicit-profile dispatch additionally requires administrator authority or a current role’s `workerProfiles` grant for the session’s verified creator. Setup and target-less project-profile lookup remain `operator.admin`-only. A missing origin, unmatched mapping, or mapping to an unconfigured profile returns a typed `INVALID_REQUEST` without provisioning or falling back to another target. Malformed params use the write scope before schema validation. A missing cloud profile hides only cloud targets; eligible paired-device dispatch remains available. Dispatch closes local turn admission before draining active work and returns only after placement reaches `active`, with worker-child ownership for `worker-turn` or Gateway-owned harness execution for `remote-exec`. Arbitrary plain directories are not dispatchable; after admission, the workspace transport may use manifest mirroring if the managed worktree's Git metadata later becomes unavailable. SSH fallback candidates rotate only for checks safe to repeat, content-addressed transfers, receipt/lock-guarded artifact installation, convergent managed-worktree mirroring, and tunnel reconnects. Ambiguous unguarded stateful commands are rejected and are not replayed. Dispatch is one-way; worker-to-local pull-back is not part of this RPC.
- `sessions.reclaim` （`operator.write`） 通过密钥安全地停止会话放置。它等待正在进行的调度，排出已承认的工作，协调活动工作区更改，并通过布置所有者重试挂起的失败环境拆卸。调用者永远不需要原始环境破坏权限。
- `sessions.move` 将授权的活动会话移动到网关、配对设备或配置的配置文件。网关和设备目标需要 `operator.write`；配置文件目标需要 `operator.admin`；格式错误的目标在模式验证之前使用写入范围。调用者提供准确的观察到的世代、环境和所有者时代；会话授权和这些源事实在移动提交之前重新验证。平常举动总能调和源头。只有网关目标可以添加 `abandonSource: true`，并且仅当确切源是当前离线配对设备放置时。该持久决策强制隔离并破坏远程所有者，跳过远程工作区协调，并从最后一个网关同步状态继续，无需重播；未同步的文件和正在进行的工作可能会丢失。可用的、未知的、个人资料和其他工人来源拒绝明确放弃。
- `sessions.groups.list`, `sessions.groups.create`, `sessions.groups.put`, `sessions.groups.rename`, and `sessions.groups.delete` manage the gateway-owned custom session group catalog (names + display order). The read-scoped list result is intentionally path-free. `sessions.groups.defaults` and `sessions.groups.update` require `operator.write` and read or replace one custom group's optional working-directory and worktree defaults. Non-admin callers can save only directories inside a configured agent workspace; other absolute Gateway paths require `operator.admin`. Membership stays on each session's `category` field; rename and delete update member sessions server-side. `sessions.groups.put` replaces only the name list and order, and rejects dropping a group that still has member sessions — delete it explicitly first. Dropping a group participates in the same member-session authorization as delete.
- `sessions.groups.create` requires `operator.write` and accepts only `{ name }`: a 1–512-character name containing a non-whitespace character, trimmed before registration. It atomically appends a missing name while preserving all existing groups, defaults, and sidebar section order; an existing name succeeds without changing it. The result is `{ ok: true, groups: [{ name, position }], sectionOrder? }`, and a successful request emits a catalog-only `sessions.changed` notification with `reason: "groups"`. Clients should check the advertised method list before using it; do not emulate additive creation by replacing a cached catalog. Malformed parameters return `INVALID_REQUEST`; storage failures return `UNAVAILABLE`.
- `sessions.send` 向现有会话发送消息。
- `sessions.files.list` 和 `sessions.files.get` 列出并预览可见会话的文件。根内文件需要会话读取访问权限。根外读取需要该会话的网关主机文件工具访问权限以及在此处开始轮次的当前权限；成功的根外预览会忽略 `hash` 并保持只读状态。 `sessions.files.set` 保留现有文件的工作空间包含和基于散列的比较和交换。
- `sessions.files.assets` 接受 `{ sessionKey, agentId?, path, refs }`，其中 `path` 是 HTML 文件返回的 `workspacePath` 或 `path`，而 `refs` 包含从其文件夹解析的相关资源 URL。它使用与 `sessions.files.get` 相同的当前会话读取边界。每个调用最多接受 64 个引用，最多 4,096 个字符，每个资产有 1 个 MiB，在 Base64 编码之前有 4 个 MiB 聚合字节上限。云存储库检查保留了更严格的 256 KiB 每个文件预览上限和已停止的存储库工件可用性。它返回 `{ assets }`，每个条目要么是包含 base64 字节的 `{ ref, mimeType, content }` 要么是 `{ ref, error }`，其中 `error` 是 `not_found`、`too_large`、`outside_session_boundary` 或 `unsupported`。不支持方案、协议相关和仅片段引用。 `canvas.document.preview` 接受调用者提供的 HTML 和隔离沙箱元数据的会话读取访问权限；它不读取会话数据。
- `sessions.steer` 是 `chat.send` 和 `queueMode: "interrupt"` 的已弃用别名；删除遵循协议弃用政策。
- `chat.abort` accepts an optional `sessionId` together with an exact `runId`. Use the physical session ID observed when selecting that run to reject a stale cancellation after the conversation is replaced. The fence must match both the current session and the selected local or worker run; it does not grant permission to cancel another caller's work. Omitting `sessionId` preserves existing exact-run and session-wide Stop behavior.
- `sessions.abort` aborts active work for a session, including runs admitted or queued without a Gateway chat controller before their runner starts (such as OpenAI-compatible HTTP requests), as well as active channel replies. Session-scoped `chat.abort { sessionKey }` covers those runs too and cancels the children of the runs it stops; `sessions.abort` additionally stops all session work, including children that earlier, finished turns started. When that run has a known run ID, `chat.abort` returns it in `runIds` and `sessions.abort` returns it as `abortedRunId`. Pass `key` plus optional `runId`, or `runId` alone for active runs the gateway can resolve to a session. Supplying `runId` keeps cancellation scoped to that run. When the selected run has already finished and no matching work remains, the call succeeds with `status: "no-active-run"` and `abortedRunId: null`. Set `clearQueued: true` on a key-only non-global request to also discard followup and lane queues owned by that session. Existing callers that omit `clearQueued` preserve those queues. The literal `global` key keeps the existing agent-qualified `chat.abort` ownership rules and does not perform non-global followup or lane cleanup.
- `sessions.patch` updates session metadata and overrides. `contextWindow` accepts only an id advertised by the selected model's `contextWindows` array; `null` restores `contextWindowDefault`. Session organization fields and the per-session `model`, `thinkingLevel`, and `fastMode` overrides require `operator.write`, including clearing an override with `null`. The same field policy applies to `sessions.patchMany`. Context-window, verbose, trace, reasoning-visibility, tool, and other privileged overrides still require `operator.admin`; combining them with write-scoped fields does not lower that requirement. Only an admin model selection can persist as the configured agent default. On multi-user gateways, archive and restore additionally require the session creator or `operator.admin`; membership and assigned ownership do not grant archive access. Archive, restore, snooze, and wake patches require the caller-observed `sessionId` from `sessions.list` or `sessions.describe` as `expectedSessionId`; missing or changed targets fail without materializing or mutating a replacement. With `archived: true`, the Gateway protects agent main sessions (including `global` when global scope is configured) and the `unknown` sentinel; for every other real session it first fences new admission, cancels exact-session active, pending, queued, reply, embedded, and worker work, and waits for admission and runtime terminal-persistence drains before committing `archivedAt`. A cancellation, drain, or persistence failure returns retryable `UNAVAILABLE` and leaves the session unarchived. `sessions.patchMany` carries `expectedSessionId` per target, prepares archive targets in input order inside the same batch lifecycle fence, and returns ordered per-target outcomes. Spawn lineage (`spawnedBy`, `spawnedWorkspaceDir`, `spawnedCwd`, `spawnDepth`, `subagentRole`, `subagentControlScope`) is no longer publicly patchable; those facts are written once by trusted creation paths, and requests that still send them are rejected.
- A shared metadata `sessions.patch` returns session metadata. When the Gateway can resolve a model, the receipt also includes its model/runtime facts in `resolved`. Its `entry` omits the saved `skillsSnapshot` and `systemPromptReport`; both snapshots remain persisted unchanged by display-metadata patches. For clients using personal pins, shared metadata receipts also omit the legacy `pinnedAt`; they do not report or change the requester’s pin. A negotiated personal pin-only patch instead returns `{ ok: true, key, path, entry: { sessionId, updatedAt, pinned } }` with no `resolved` block. Match the session identity and update its displayed pin; do not replace the cached session row with this receipt. Personal `sessions.patchMany` returns ordered per-target outcomes, not replacement rows.
- Automatic read acknowledgements use `unread: false` with `expectedMarkedUnreadAt` (`null` asserts no manual marker). `sessions.patchMany` carries this expectation on each target; a newer manual unread marker makes that target a successful no-op. A guarded acknowledgement cannot include another mutation.
- Direct operators opt in to requester-scoped `sessions.list`, scoped `sessions.search`, `sessions.describe`, `sessions.patch` and `sessions.patchMany` pins by advertising `personal-session-pins` in `connect.caps`. Confirm the same capability in `hello-ok.features.capabilities` before writing a personal pin; send `pinned` separately from shared settings. Older integrations that do not opt in retain their already-authorized shared pin behavior, including mixed patches; a durable profile is required only for personal pins. Admitted agent tools use the current turn requester. Shared flags are never imported into personal preferences.
- On a personal-pin connection advertising `session-archive-undo-v1`, the Mac can request Undo for a durable SQLite session. Send `archived: true`, `requestArchiveUndo: true`, and the target’s `expectedSessionId`. Only a committed Archive returns an opaque `archiveUndoToken`, on the single response or its successful batch outcome. Keep each token with its originating connection, agent, key and session ID. To undo, send a single `sessions.patch` with the same target, `archived: false`, and that token. Do not send `pinned`. If that Archive cleared a shared pin, Undo creates a fresh one; it never restores the old timestamp or edits anyone’s personal order.
- A later shared pin/unpin (even an already-clear unpin), Restore, replacement, or re-Archive invalidates the old Undo. The token cannot be used from another connection and expires after one hour. Never retry a refused Undo as a shared pin write. If Undo would have to recreate a removed Git checkout, use ordinary **Restore** instead. Ordinary Restore does not re-pin. Without the Undo capability a personal-pin client can still archive and restore, but must not infer a shared pin from its personal list.
- `sessions.patch { snoozedUntil }` sets a future positive integer wake time in epoch milliseconds; `null` clears snooze. The Gateway stamps `snoozedAt` when the wake time changes, preserving it for an identical value. Snooze accepts active sessions eligible for pinning and rejects the same protected targets as archive, plus archived and child sessions. It keeps the session active and its pin intact, without lifecycle drains, automation disabling, worktree transitions, or work-admission changes. Archiving clears snooze. Wake a snoozed session before adding a personal pin; saving a private preference does not wake the session for everyone. Older clients using shared pins retain their original wake-on-pin behavior. Real user/channel interaction and a completed run that updates user-facing activity also clear it; system events and preserved-state runs do not. Session rows expose `snoozedUntil` and `snoozedAt`. For requester-scoped pins, use the Gateway clock: a list response is valid through its inclusive `activityExpiresAt` relative to its `ts`. Refresh the same query after that instant rather than reclassifying a signed row with the device clock. Time expiry emits no event and leaves stale fields until a later write clears them; explicit snooze and wake patches publish the normal `sessions.changed` event with reason `patch`. `sessions.list` does not filter by snooze.
- `sessions.assignOwner` （`operator.write`） 将会话的可变所有者重新分配给人员或配置的代理 （`{ key, owner: { type, id } }`）。它需要已识别的调用者（经过身份验证的配置文件或受信任的代理身份），通过会话可见性进行授权，并在该行的 `owner` 字段中记录 `assignedBy`/`assignedAt`。一次写入`createdActor`和创建者锚定共享权限不变；请参见 [ 多用户模式](/concepts/multi-user#assigning-an-owner)。
- `sessions.reset`, `sessions.delete`, and `sessions.compact` perform session maintenance. Explicit `agentId` values that cannot identify an agent are rejected before reset cleanup or mutation; they never fall back to the default agent. Manual transcript trimming streams stored events, retaining the requested tail and any background-result payloads it references rather than loading the entire transcript into memory. `sessions.reset` accepts an optional `expectedSessionId` from `sessions.list` or `sessions.describe`. If that session ID is no longer current when the reset enters its lifecycle fence, the Gateway rejects the request before interrupting work with `INVALID_REQUEST` and `error.details.reason: "session-changed"`; re-read the session before deciding whether to retry. Omitting the field preserves unconditional reset behavior. The guard does not reject changes that keep the same session ID, including metadata edits or another reset-in-place.
- `sessions.delete` with `archivedOnly: true` requires an existing session to be archived, including when deletion enters its lifecycle fence. For an otherwise deletable key, a missing session succeeds with `deleted: false`, just as deletion without `archivedOnly` does. Explicit `expectedSessionId`, `expectedLifecycleRevision`, or `expectedSessionUpdatedAt` preconditions still reject a missing or changed session with `INVALID_REQUEST` and `error.details.reason: "session-changed"`; re-read the session before retrying.
- `sessions.get` 返回 `{ messages }`，其中包含来自 OpenClaw- 拥有的所选会话的存储记录的最新消息。它不导入外部 CLI 成绩单。使用 `sessions.describe` 作为会话元数据，使用 `chat.history` 作为显示标准化对话。
- Chat execution still uses `chat.history`, `chat.send`, `chat.abort`, and `chat.inject`. Its `sessionInfo` uses the same aggregate `hasActiveRun` and optional complete-exact `activeRunIds` semantics as `sessions.list`. `chat.history` is display-normalized for UI clients: inline directive tags, plain-text tool-call XML payloads (`<tool_call>...</tool_call>`, `<function_call>...</function_call>`, `<tool_calls>...</tool_calls>`, `<function_calls>...</function_calls>`, and truncated tool-call blocks), and leaked ASCII/full-width model control tokens are stripped. Stored assistant history honors explicit visibility, phase, and delivery facts first. Otherwise, an answer consisting solely of `NO_REPLY` is hidden regardless of casing, including inside `<final>` tags with or without preceding inline reasoning. User text is never classified as silence. Oversized rows can be replaced with placeholders.
  For eligible Claude CLI bindings, `chat.history` merges external transcript messages with local messages. These merged snapshots remain byte-bounded; a terminal snapshot does not guarantee complete conversation history.
  Tail responses can include an opaque `deltaCursor`. Pass it back as `cursor` to `chat.history` or `chat.startup` instead of `offset` or `messageId`. A successful catch-up returns `{ kind: "delta", messages, deltaCursor, sessionInfo, inFlightRun? }`; replay each `messages` entry through the same reducer as a live `session.message` payload, then reconcile the optional bounded `inFlightRun` snapshot just like a normal tail response. Unchanged history returns an empty `messages` array with current session metadata and requested input receipts. `{ kind: "reset" }` means the cursor is invalid, stale, belongs to another session, crossed a reset, compaction, or branch selection, or is too far behind; fetch a normal tail page. Catch-up never returns a partial page or continuation: more than 200 raw events or its byte budget resets to a tail fetch. All history pages use a 512 KiB message budget; `maxBytes` can lower it. Oversized source rows, including indivisible display groups, become references with their original `__openclaw.id` and `truncated: true`. Read them through `chat.message.get`; stored transcript bytes stay unchanged.
  Tail, numeric-offset, and anchored `messageId` reads can return opaque `olderCursor` and `newerCursor` values. Pass either back as `cursor` with the same `sessionKey` and optional `agentId` to continue in that direction. These responses use the full-page shape, not the delta shape. Continue through empty pages while the directional cursor is present; hidden rows still advance the cursor. Cursors retain the selected physical session and transcript source; `windowReset: true` means that source is no longer available and the caller must reopen the history window. The response budget does not shorten error-recovery lookahead. Anchored reads and their continuations require current sharing access. After deletion removes the logical session entry but retains its transcript, direct history reads require `operator.admin`. `cron.history` separately validates access to its recorded automation run and transcript. Access is checked before loading history and again before publishing it.
- `chat.startup` opens a conversation without waiting for model-catalog recovery or an in-progress catalog projection. It includes command metadata and exact session model facts when available; otherwise clients can load metadata and `models.list` independently while displaying history. The Control UI keeps the model picker in its existing loading or error state until that read settles. Cold command preparation can still wait for skill discovery. Pending-input projection and current sharing authorization remain part of the startup read.
- `chat.message.get` 是单个可见转录本条目的附加有界完整消息阅读器。传递 `sessionKey`、可选的 `agentId`（当会话选择是代理范围时）以及之前通过 `chat.history` 出现的文字记录 `messageId`；当存储的条目仍然可用且尺寸未过大时，网关将返回相同的显示标准化投影，而无需轻量级历史截断上限。从保留的物理会话中获取引用时，传递历史页面的 `sessionId`；相同的会话所有权和当前共享检查适用。 `maxChars` 每个文本字段最多接受 8,000,000 个字符，以实现大型引用输出；序列化响应必须仍然符合 WebSocket 有效负载限制。
- `chat.toolTitles` 已弃用。它验证现有的有界请求形状并返回 `{ titles: {}, disabled: true }`，以便旧客户端停止请求标题。它不进行模型调用，也不访问旧的标题缓存。当前的 Control UI 客户端自动显示工具调用提供的描述。
- `chat.send` accepts one-turn `fastMode: "auto"` to use fast mode for model calls started before the auto cutoff, then start later retry, fallback, tool-result, or continuation calls without fast mode. The cutoff defaults to 60 seconds (`DEFAULT_FAST_MODE_AUTO_ON_SECONDS`) and can be configured per model with `agents.defaults.models["<provider>/<model>"].params.fastAutoOnSeconds`. A `chat.send` caller can pass one-turn `fastAutoOnSeconds` to override the cutoff for that request. Pass `queueMode` (`steer`, `followup`, `collect`, or `interrupt`) to override the stored queue mode for this request only; explicit Control UI steer actions use `queueMode: "steer"`. Interrupt mode captures and aborts the session's current admitted turn, waits for that exact owner to settle, then starts the new turn; an idle session starts normally. A steer send targets the selected session's current state: the Gateway atomically injects the message into that session's direct active run, or starts a new turn when the session is idle. Activity in descendant subagent sessions never makes the selected session busy for this decision. `expectedLeafEntryId` is an independent transcript-branch precondition for non-steer interactive sends: pass the displayed branch leaf (or `null` for an empty view). The send is admitted while that leaf is still on the active branch, also after later appends such as the reply to the current turn. It rejects with `details.reason: "active-leaf-changed"` only when a rewind, branch switch or reset moved the active branch away from that leaf; steer sends ignore it.

- `chat.send`、`sessions.send` 和初始转 `sessions.create` 确认报告与成绩单持久性分开。可选的 `messageSeq` 是来自实际承诺的用户回合收据的基于 1 的位置；它不存在，而输入仅存在于待决监管中。 `status: "started"` 和 `runStarted: true` 单独不建立转录本行。通过其提交身份与接受的保管或存储的转录本身份来协调临时输入，而不是预测的位置或匹配的内容。
- `chat.pendingInputs.dismiss` (`operator.write`, or `operator.sessions.write` for the caller's own session, the same gate as `chat.predict`) hides retained pending inputs that ended `cancelled`. Pass `sessionKey`, optional `agentId`, the `sessionId` from `chat.history`, and `inputIds` (1 to 100). Nothing is deleted: like a queued-input withdrawal, each input stays retained as `cancelled` with its content and attachments, `chat.history` returns it as a content-less `display: false` row, and its `inputReceipts` entry reports `cancelled: true`, so clients retire their copies instead of resending them. Legacy interrupted rows are inert and excluded from this presentation. Queued inputs and inputs held by a settling turn are never touched: the request then changes nothing and returns `INVALID_REQUEST` with `details.code: "PENDING_INPUT_NOT_RETIRED"` and the affected `inputIds`. A replaced session returns `INVALID_REQUEST` without changing anything. Success returns `{ dismissedIds, runIds, missingIds }`: `runIds` lists the submission run IDs of every dismissed input (including ones dismissed earlier, so a retry is safe) for retiring local copies, and `missingIds` lists requested inputs that are no longer retained, which callers treat as already gone. Incognito sessions are rejected.
  Run-admission failures emit a terminal `chat` error only for classified storage failures or unknown persistence outcomes. All other admission failures return an RPC error without publishing a failed-turn terminal. Transcript-write failures continue through the normal terminal error lifecycle. A committed `sessions.create` still returns its session key, with `runStarted: false` and `runError` when the initial turn could not start. A disk-full error asks the operator to free space; an unknown write outcome does not attest that the message was saved.

- An explicit chat fork (`sessions.create` with `fork: true`) on the built-in OpenClaw API runner copies the selected history into an independent child. The copied history remains searchable in the child even when it exceeds the model window. The child budgets its working context when it makes a model request; it does not shorten the parent transcript. Spawned forks and native runtimes keep their existing fork-size checks. For those checks, native runtimes do not borrow API capacity, and an unknown capacity falls back to 100,000 tokens.
- If `sessions.create` reuses a key with a run in progress, its message follows the same queue policy as `chat.send`. Accepting the message does not transfer the active run’s transcript writer.
- `sessions.create.fastMode` 接受 `true`、`false` 或 `"auto"` 并在初始转弯开始前保持该速度覆盖。
- `sessions.create.idempotencyKey` binds one creation request to its authenticated principal or device in the selected agent store for five minutes after commit. Retries with the same parameters replay the original session, including after a Gateway restart; changed parameters are rejected. Replay checks current access and refuses a deleted or reset session incarnation, even when reset retained its session ID. Renaming the original label does not change this binding. Replay does not prepare a workspace, allocate a worker, or send the initial message again. A restarted Gateway returns `creationReplayed: true` and `runStarted: false`: this means the replay started no new turn, not that the original turn never started. Inspect the returned session before retrying its work; worker recovery uses the existing dispatch/recovery operations. Incognito remains memory-only. After retention expires, reuse is a new request; retries should retain their original agent/store selection.
- `sessions.create.label` 声明物理会话存储中的显式标签，包括存档会话。标签经过修剪且区分大小写。具有不同密钥的并发创建不能声明相同的标签：失败的请求收到 `INVALID_REQUEST` 和 `label already in use: <label>`，并且必须选择另一个标签。被拒绝的分叉不会保留复制的历史记录。配置为共享存储的代理共享其标签命名空间；单独的商店没有。
- `sessions.title.prepare`（`{ agentId, message, model?, catalogId?, incognito? }`、`operator.write`，作为控制平面写入进行速率限制）仅从所选代理的实用模型返回 `{ title }`，而不创建或重命名会话；对于隐身、空、斜杠命令或不可用实用程序输入，它返回 `title: null`，并且永远不会回退到主模型。客户端将准备好的结果作为 `sessions.create.displayName` 传递：像生成的第一条消息标题一样存储的演示标题，因此它不是唯一的，从不声明 `label`，并且在采用现有密钥时会被忽略。
- `sessions.activitySummary.ensure` (`{ sessions: [{ key, agentId? }] }`, 1–20 entries, `operator.write`) requests bounded background recap generation for sessions the caller may modify. The entire batch is authorized before any generation is queued. It returns `{ sessions: [{ key, agentId, activitySummary }] }` immediately, with `activitySummary.state` set to `current`, `stale`, `updating`, or `unavailable` and optional cached `text` and `updatedAt`. Generation uses the owning agent's utility route under the session owner's committed operator model policy, independently of the caller's policy. Denied or revoked work is skipped with a logged reason and retains the previous recap, as do other generation failures. Sessions without an assigned human owner or authenticated profile creator retain service authority. `sessions.changed` invalidates the row as work completes. `sessions.list` includes these read-only projections only with `includeActivitySummary: true`, adding caller-specific `activitySummary.canEnsure`. Clients require that flag and `operator.write` before requesting generation; accepted generation responses return `canEnsure: true`. This permission flag is not persisted in the recap cache. Ordinary listings do not request model generation. See [Activity session recaps](/reference/database-schemas/layout#activity-session-recaps) for persistence and lifecycle semantics.
- 当第一轮单独发送时（例如在云调度之后），`sessions.create.titleSource` 可以选择提供最多 1,000 个已提交主题的字符。在没有初始回合的新交互会话中，它会开始普通的后台标题生成，而不会延迟创建或启动任务。现有名称保持优先；隐身会话和采用现有会话会忽略此输入。完成时发出 `sessions.changed`，原因为 `chat.title`。

- `sessions.create.surface` 可以选择接受 `"plugin-dock"` 来进行由插件坞拥有的操作员创建的对话。它保留了不可变的 `createdSurface` 标记； `createdVia`，经过身份验证的人类创建者、共享和沙箱策略保留其普通操作员行为。省略它会保留现有的创建行为。受信任的衍生合约和其他内部创建合约不能被此选项取代。采用现有会话可以保留其原始创建表面和出处。

### Active-only human steering

This surface is disabled by default. Set `gateway.sessionControl.steeringEnabled`
to `true` to admit authenticated human steering. Publication-reader access does
not enable it. The opt-in is checked when each request starts. Disabling the
setting denies new requests; it does not revoke a request already admitted.
Retries pass through the same admission check and retain the original message ID.

If a hook redacts accepted input and no keyed request fingerprint is available,
the original delivery cannot be established. Keep the original message ID; a
new ID could deliver the correction twice.

`sessions.steerTarget` accepts `{ sessionKey, agentId? }` under the same genuine
person and current session-write policy as steering. It returns
`{ target: { sessionId, runId } }` for the exact steerable physical backend, or
`{ target: null }` when none is available. Catalog status and projected activity
are not target identities. Discovery does not reserve a run: submit both returned
IDs to `sessions.steerActive`, which rejects a replaced target rather than
retargeting a successor.

`sessions.steerActive` accepts
`{ sessionKey, agentId?, sessionId, runId, message, idempotencyKey }`.
It requires a source-authenticated personal operator with current session write
access, through a registered connection or a host-bound person ingress grant.
Agent callers, synthetic attribution, shared-owner fallback, and read-only
Session Share reader credentials do not qualify.

Use the exact physical `sessionId` and the active backend `runId`, not another
input's submission ID. The Gateway captures that backend once. Idle, replaced,
unsupported, and unauthorized targets do not start a turn, enqueue a follow-up,
interrupt an existing run, or retarget a successor. `message` is literal human
text, including a leading slash; it is not executed as a chat command.

The result is `{ inputId, runId, status, receiptPersisted, messageSeq?, reason? }`.
`inputId` identifies this submission; `runId` remains the requested target.
`accepted` means native delivery was confirmed, not that the run completed.
`rejected` means no delivery was accepted. `indeterminate` means acceptance
cannot be established safely; `in_flight` means the original input still has a
live owner. `messageSeq` is present only for a committed transcript row.
`receiptPersisted` reports a durable delivery outcome, not merely saved text.

After a lost response, retry the same request with the same idempotency key.
The retained request binds the person, physical session, target run, and text;
changed requests conflict. A retained active-only input is never injected again,
even when its native outcome is unknown or the Gateway restarted. This guarantee
lasts while its source or receipt remains in that session. Reconciliation still
requires current access. Original text comparison uses the existing keyed request
fingerprint without retaining a plaintext copy that could undo message-hook
redaction. If that fingerprint is unavailable, reconciliation requires retained
proof that the approved text was unchanged and an exact text match; otherwise the
retry fails closed. Do not generate a new key to recover an uncertain result.
This host method does not add remote writer authentication or grant write access
to a Session Share reader.

### Restricted Session Share writer transport

A separately approved paired device with the exact singleton scope
`operator.session-share.steer` can connect as a restricted writer transport.
It is not a human identity, an upgrade of `operator.session-share.read`, or an
`operator.write` grant. Mixed scopes, role changes, shared-token impersonation,
and omission of the stored restricted scope are rejected.

Like a publication reader, this connection receives only a minimal hello and
transport ticks. The only eligible methods are `session-share.steer.target` and
`session-share.steer.send`, registered by the Session Share plugin with the exact
writer scope and independent-profile policy. Without those source handlers,
neither method is advertised or admitted. In particular, the device cannot call
`sessions.steerTarget`, `sessions.steerActive`, ordinary chat, or administration.
Token replacement, revocation, and issuer rotation retire the transport through
the existing device lifecycle.

This transport does not implement source grants or remote steering. Future source
handlers must supply a source-approved genuine person grant through ingress v2
and enforce current publication selection before calling the host operations.
A device ID, catalog row, or display identity does not supply that authority.

### Chat input reconciliation

`chat.steerNow` accelerates an already accepted steer without stopping its run.
Pass `{ sessionKey, sessionId, runId, agentId? }`, using the pending input's
submission `runId`. The method requires current session write access
(`operator.write`, or `operator.sessions.write` for the caller's own session).
It targets the exact run that accepted that input; a replaced session is rejected.

The result is `{ status, tools }`. `interrupted` means safe tool cancellation was
requested; tool cleanup and the recorded interruption result still precede
steering delivery. `idle` means no running tool needed cancellation. `blocked`
lists running tools that cannot safely be interrupted, and changes nothing.
`unavailable` means the selected runtime cannot perform the action. `settled`
means this input no longer has pending steering work. Repeated requests cannot
interrupt later tools. Confirm consumption through the normal input receipts.

Pending `chat.history` items expose `steerNow: { status: "available" | "blocked",
tools: string[] }` only while the captured runtime owns the steer. An empty
blocked tool list indicates an unsupported runtime. Clients offer **Send now**
only for `available`; blocked state should explain why the input must wait.
`sessions.changed` with reason `agent.input.steering` refreshes this projection.

For a send that must reach a previously resolved physical session, pass its
`sessionKey` and `expectedSessionId` to `chat.send`. The Gateway checks the ID
before preparation can create a session and again at send admission. A missing
or replaced target returns `INVALID_REQUEST` with
`details.reason: "session-incarnation-changed"`. Resolve the destination again
before deciding whether to send a new request. Ordinary sends can keep using
the logical session key across a reset.

The `chat-input-custody-v1` server capability advertises `chat.send.queueMode`
(`steer`, `followup`, `collect`, `interrupt`) and exact input receipts. It does not
promise active-backend injection or mid-response model steering: input that
cannot join an active run may wait for a later turn.

Query `chat.history.inputRunIds` for the selected current session:

| Result                                                              | Meaning                                                         |
| ------------------------------------------------------------------- | --------------------------------------------------------------- |
| `inputReceipts: [{ runId, state: "pending", queued?, cancelled? }]` | Retained input not yet consumed.                                |
| `inputReceipts: [{ runId, state: "consumed", consumedByEventId }]`  | Input consumed by the identified event.                         |
| `inputConsumptions`                                                 | Consumed-only compatibility projection for existing v4 clients. |

Pending display pages are separate from the transcript and exact receipt query.
For `chat.history` and `chat.startup`, clients can advertise
`chat-history-queue-observation` in `connect.params.caps` to receive
`pendingInputs.hasQueuedInput`. When present, it says whether any retained,
unconsumed input in the current physical session and audience was queued in
the same storage snapshot as the persisted run state. It covers all pages,
not just the returned items. Live run activity takes precedence over persisted
terminal state. If the terminal run and queue snapshots disagree, the Gateway
reads the selected session again. If they still disagree, the Gateway returns
retryable `UNAVAILABLE`.
Older Gateways and clients without the capability omit the field; absence does
not mean the queue is empty. `queuedCount` still describes live queue custody.
A `started` acknowledgment is not consumption. Keep uncertain input and its
original idempotency key until reconciled; a missing receipt does not prove
consumption or justify a new send identity. Idempotency retention is bounded.
On RPC rejection, preserve the input and show the error rather than silently
changing the requested queue policy.

### <a id="existing-folders-on-paired-devices"></a> 配对设备上的现有文件夹

`sessions.create` 接受 `deviceFolder: { deviceId, path }` 和 `operator.write`。所选设备必须作为会话主机进行连接并通告 `workerHost.deviceFolders: true`。节点验证现有目录是否满足节点本地 `nodeHost.workerRuns.folders` 策略：取消设置允许任何现有目录，非空列表将其限制为这些根，而 `[]` 禁用此功能。它在返回规范路径或创建会话行之前在本地解析符号链接并拒绝文件系统根和私有工作存储重叠。返回的条目和会话 list/describe 行保留相同的 `deviceFolder`。

此模式在用户的目录中就地工作：它不会创建托管工作树、将文件同步到网关或在删除会话时删除文件夹。它不能与 `worktree`（包括 fork-with-worktree）、`worktreeSource`、`worktreeBaseRef`、`worktreeName`、`cwd`、`projectId`、`projectGitUrl`、`repository` 组合使用， `execNode`，或`catalogId`。现有的密钥会话只能与其原始设备和规范文件夹一起重复使用。所需的云工作人员配置文件不能与设备文件夹组合。如果设备离线或其文件夹同意发生变化，请重新连接或恢复同意；不允许本地回退。

### Restricted writer opt-in

`gateway.sessionControl.publicationWriteEnabled` defaults to off. Enable it to
admit a paired singleton `operator.session-share.steer` transport. This switch
does not enable host steering or publication reads; each has its own opt-in.
Source plugins must separately enable their writer handlers and grant access.
The switch is checked at each request admission. Disabling denies new requests
but does not revoke admitted work, which may still deliver. Retries pass admission
and keep their original message ID.

Session Share keeps the legacy list/read contracts unchanged. Optional node
catalog commands are `openclaw.sessions.catalog.list.v1` and
`openclaw.sessions.catalog.read.v1`, explicitly allowed on the receiver and
advertised/approved on the source. Node list accepts `profileRelation` and
`includeOriginalPath`; read accepts `profileRelation`. The only source target is
`{ type: "github-account", id: "123" }`, with relationship `owned` or `involving`.
The outbound Gateway pair is `session-share.catalog.list/read`, advertised in
`features.methods`. Its list accepts `profileRelation`, but never `includeOriginalPath`;
Gateway sources cannot supply original links. Receivers use the advertised catalog
pair for every list/read, and the legacy pair only when the catalog pair is absent.
These selectors narrow publication, not reader authority.
See [Session Share](/plugins/session-share) for numbered setup and disclosure.
