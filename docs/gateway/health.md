---
doc-schema-version: 1
summary: "健康检查命令与网关健康监控"
read_when:
  - "诊断通道连接或网关健康状态"
  - "了解健康检查 CLI 命令和选项"
title: "健康检查"
---

无需猜测即可验证网关和通道运行状况的简短指南。它涵盖 CLI 运行状况检查、HTTP 检查端点、专用 `health` 命令和正常运行时间监控。

## <a id="quick-checks"></a> 快速检查

- `openclaw status` - 本地摘要：网关 reachability/mode、更新提示、链接通道身份验证期限、会话 + 最近活动。
- `openclaw status --all` - 完整的本地诊断（只读、带颜色，可安全粘贴用于调试）。
- `openclaw status --deep` - 请求正在运行的网关进行实时检查（`health` 和 `probe:true`），包括每帐户通道检查（如果支持）。
- `openclaw status --usage` - 显示模型提供者 usage/quota 快照。
- `openclaw health` - 向正在运行的网关询问其运行状况快照（仅限 WS-；没有来自 CLI 的直接通道套接字）。
- `openclaw health --verbose`（别名 `--debug`） - 强制进行实时运行状况检查并打印网关连接详细信息。
- `openclaw health --json` - 输出机器可读的健康状态快照。
- 在任何频道中发送独立的 `/status` 聊天命令，即可获取状态回复，而无需调用代理。
- 日志：运行 `openclaw logs --follow`（或 `openclaw --profile <profile> logs --follow`），并筛选 `web-heartbeat`、`web-reconnect`、`web-auto-reply`、`web-inbound`。

对于 Discord 和其他聊天提供商，会话行不代表套接字的存活状态。 `openclaw sessions`、网关的 `sessions.list` 以及代理的 `sessions_list` 工具读取已存储的会话状态。提供商可能会重新连接，并在生成任何新的会话行之前显示频道状态正常。请使用上述频道状态和健康检查命令来检查实时连接情况。

Per-agent session counts and recent activity include only that agent's sessions,
even when agents share a session store. Status counts each physical store
once in its aggregate. The top-level health session summary represents the
default agent, or the first configured agent when there is no default; it is not
a fleet total. A running Gateway serves clean health and status session summaries
from its resident session-row projection. Store hydration and exact dirty-row
refreshes retain the existing read-only store fallback.
These summaries wait for current selection metadata. Display preparation and
background model catalog discovery can continue independently, so a large fleet's
catalog warmup does not hold session counts and recent-activity summaries open.
Startup prepares selection and database facts for the roster; full display rows
for up to 100 recent unarchived sessions warm in the background while the remaining
startup work continues. Connect does not wait for that page, and each client still
selects and authorizes its current visible rows. Other display rows and optional
transcript previews are prepared when a page or session recipient first requests
them. Those rows stay resident for subsequent reads and refresh
from committed changes. Unrequested rows do not repeat display enrichment when
the startup model catalog becomes available.
Cold pages share bounded enrichment batches. Each requested row becomes available
when its own preparation finishes, with event-loop yields between slices; pages
do not repeatedly select the roster while their accepted rows are still preparing.

## <a id="deep-diagnostics"></a> 深度诊断

当大型车队的模型准备超出启动预算时，`openclaw health --json` 会报告 `modelRuntime.degraded: true`。 `pendingAgents` 列出了仍在准备的智能体，`stage` 指出了当前的收购阶段。网关保持运行，完成的代理仍然可用。当所有运行时准备就绪时，后台准备会清除降级状态。

If a newer model-runtime refresh replaces preparation in progress, startup
follows the admitted replacement through preparation and publication. Cancelling
the retired acquisition does not stop the Gateway; genuine replacement failures
still propagate. A config reload that retires the plugins behind that preparation
follows the same bounded retry. If replacements outlast those retries, the agent's
refusal asks for a Gateway restart; it does not require database repair.

Transcript projection repair runs after readiness in yielding worker-backed work.
Pending GitHub publication recovery runs in the background and does not delay
readiness or agent dispatch while Git or GitHub responds. Placement authority
recovery still completes before dispatch opens; shutdown joins publication work
already in progress, and failures retain their recorded effects for retry.
An agent deferred by database inspection becomes usable after its session,
credentials, and model preparation finish; rebuilding its transcript projections
does not hold agent admission or another agent's preparation. Shutdown still joins
accepted repair work, and repair failures are logged without withdrawing admission.

When `agents.defaults.authInheritance.agentId` names an owner whose PostgreSQL
database is still preparing, admitted agents start with their own credentials.
Inherited credentials become available automatically when the owner's admission
completes. Failed owner inspections remain visible and do not use this pending
fallback. The Gateway stays running during preparation. After initial recovery,
admitted agents can chat while a different agent's store is still preparing.
Each pending agent remains gated until its saved inputs have been replayed into
the ordered session queue. Its inherited credentials and fresh-chat admission
become available through the existing preparation completion signal.

运行状况和状态收集将快速会话存储读取分组到较短的工作片中，从而避免繁忙的后台准备延迟每个单独的读取。慢速读取在让步给其他网关工作之前完成其事务。

The `health` RPC includes live `coreReady` status, independent of cached health
data and optional channel availability. The macOS app waits for this flag before
reporting its Gateway ready. Older Gateways omit the flag; the app retains its
successful-health-response compatibility behavior for those versions.

- 磁盘上的凭据：`ls -l ~/.openclaw/credentials/whatsapp/<accountId>/creds.json`（mtime 应为最近时间）。
- 会话存储：`ls -l ~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite`。`status` 会显示计数和最近的接收方。
- 重新链接流程：日志中出现状态代码 409-515 或 `loggedOut` 时 `openclaw channels logout && openclaw channels login --verbose`。配对后，QR 登录流程会自动重新启动一次，状态为 515。
- 默认情况下启用诊断（`diagnostics.enabled: false` 禁用它们）。内存事件记录 RSS/heap 字节数和 threshold/growth 压力。当进程正在运行但饱和时，活动警告会记录事件循环 delay/utilization、CPU- 核心比率和 active/waiting/queued 会话计数。超大有效负载事件记录 rejected/truncated/chunked 加上大小和限制，而不是消息文本、附件内容、Webhook 正文、原始 request/response 正文、令牌、cookie 或秘密值。
- 同一个心跳机制还会驱动有界稳定性记录器：`openclaw gateway stability`（或 `diagnostics.stability` Gateway RPC）。Gateway 致命退出、关闭超时以及重启启动失败会将最新快照持久化到 `~/.openclaw/logs/stability/`。使用 `openclaw gateway stability --bundle latest` 检查最新的捆绑包。
- 对于错误报告，请运行 `openclaw gateway diagnostics export` 并附加生成的 zip：Markdown 摘要、最新的稳定性捆绑包、清理的日志元数据、清理的网关 status/health 快照和配置形状。聊天文本、webhook 正文、工具输出、凭据、cookie、account/message 标识符和秘密值被省略或编辑。请参阅 [ 诊断 Export](/gateway/diagnostics)。

## <a id="health-monitor-config"></a> 健康监控配置

- `channels.<provider>.healthMonitor.enabled`：在保持全局监控启用的同时，禁用特定频道的健康监控重启。
- `channels.<provider>.accounts.<accountId>.healthMonitor.enabled`：多账户覆盖设置，其优先级高于频道级设置。
- 这些频道级覆盖设置目前适用于支持它们的频道：Discord、Google Chat、iMessage、IRC、Microsoft Teams、Signal、Slack、Telegram 和 WhatsApp。
- 崩溃的频道首先由其自身的自动重启退避机制恢复（日志中的 `auto-restart attempt N/10`）。在该重启阶梯以 `giving up after 10 restart attempts` 结束之前，健康监控不会介入；之后健康监控才会作为最后的重启负责方接管。
- During slow startup, health-monitor recovery waits for the same channel-startup barrier as initial startup; expiry of the 60-second monitor grace does not launch providers early. Stopping a waiting account cancels that start.

## <a id="inbound-ingress-health"></a> 入站接入健康状态

通道连接性和入站接纳属于相互独立的故障域。通道可以保持健康的传输连接——正常发送回复——同时其持久化入站队列不可用，导致一个入站消息也无法被接纳。

- 当通道无法打开其持久入口队列时，其启动失败，网关将帐户记录为无法接收。 `openclaw channels status` 报告 `Channel cannot admit inbound events; its durable ingress queue is unavailable. Outbound may still work.`
- 无论传输状态如何，此类账户均属于**不健康**状态，就绪检查也会将其报告为失败。此前它会报告 `health: healthy`，健康监控器也从未处理过它。
- 恢复过程仍会自动进行。入站判定描述的是该账户最近一次启动尝试的结果，并会在下一次启动时清除，因此普通的重启流程同样可以恢复临时性的队列打开失败。这些重启会记录为 `health-monitor: restarting (reason: ingress-unavailable)`，而不是通用的 `stuck`。
- 如果重启持续重复发生，原因就不是临时性的。请检查日志中记录的入站失败原因：例如，插件拒绝了 `openChannelIngressQueue` 能力，这种情况需要操作员采取措施，而不是再次重启。
- 从未报告入站状态的通道不受影响：缺少状态意味着“无信号”，绝不意味着“已损坏”。不存在流量陈旧度启发式判断，因此一个确实安静的通道不会因为没有收到任何消息而被标记为不健康。

<a id="http-probes" />

## <a id="http-checks"></a> HTTP 检查

网关公开了三个未经身份验证的 `GET`/`HEAD` 检查对：

| 端点               | 含义                                                                                                                                                                                     | 用途                                               |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `/health`, `/healthz`   | HTTP 服务器处于运行状态。                                                                                                                                                                    | 进程存活性和重启决策。           |
| `/startup`, `/startupz` | 启动 sidecar 和代理数据库 inspection/preparation 已解决，并且网关未耗尽。不咨询通道健康状况。                                                  | 启动阶段监控和更新验证。 |
| `/ready`, `/readyz`     | Startup sidecars and fresh-chat admission are ready, the Gateway is not draining, required agent databases have completed admission without failures, and configured channel accounts pass deep readiness checks. | Traffic admission and operator monitoring.        |

All three check pairs share the Gateway HTTP transport; there is no separate
always-on check listener. Connection refusal is expected before the initial bind
and after transport closure. An in-process restart can close and reopen the
listener while the same PID stays alive; requests racing closure can also reset.

While the listener is available, the normal Control UI document and static app
assets remain available during core startup or draining. A fresh browser loads
the real application shell and shows its connection state while waiting for the
Gateway. Existing conversations keep their mounted route, transcript and draft.
Authentication failures still use the normal sign-in flow.

When the app assets are unavailable, a self-contained `503` availability page
retries automatically with bounded request timeouts and backoff. It does not require
the app bundle or a WebSocket connection. APIs and authenticated dynamic routes
keep their normal admission and authorization checks. Optional startup sidecars
do not block the normal UI once core request preparation is ready.

An HTTP document is not a completed WebSocket handshake: the loaded app still owns
connection recovery and reload-required states. If the document loads but the app
cannot mount after three recovery navigations, its fallback offers manual reload
and wait actions. A fresh browser with no cached
app cannot receive a Gateway page while its listener is fully stopped. An existing
ingress can provide a retryable HTML error page for that interval; keep API and
WebSocket handling intact, and do not label an unknown connection failure an update.

Supervisors should combine HTTP checks with process and exit information, allow
bounded startup/restart grace, and honor the process owner's shutdown budget.
One refusal or reset during these transitions does not prove a wedged Gateway.
Choose deployment-specific budgets and investigate persistent unavailability
after they expire; a living PID does not justify indefinite grace. Use `/readyz`
and normal admission for traffic; neither `/healthz` `200` nor `/startupz` `200`
certifies readiness.

The HTTP listener opens before the initial session projection is complete. During
that build, `/healthz` can return `200`, while `/startupz` and `/readyz` remain
pending. Other HTTP requests and WebSocket upgrades wait for the complete
roster metadata before authentication and routing; they never see a partial roster.
Discovery and remote-skill listeners run alongside projection preparation. The
initial fleet-wide skills scan runs in tracked maintenance after readiness;
on-demand skill reads still prepare the requested workspace. Readiness
also waits for the reply and WebSocket connection modules to load, so immediate
connections and first turns reuse the prepared runtime.
Update verification still waits for startup completion before checking readiness.
The later `http server listening` startup summary is not the actual bind
timestamp.

即使设置了 `gateway.controlUi.basePath`，这些探测路径仍保留在服务器根目录中。 UI 基本路径（例如 `/health`）不会将其子路由转变为探测：它们仍然等待初始化并保留其正常身份验证。

当启动 sidecar 或代理数据库 inspection/preparation 处于挂起状态时，`/startupz` 返回 `503` 和 `status: "starting"`，`503` 在耗尽期间返回 `status: "draining"`，否则返回 `200` 和 `status: "started"`。边车安定后，等待对任何代理（包括可选代理）进行检查，报告 `pendingReason: "agent-database-inspection"`。这使得 `openclaw update` 候选验证在检查准备情况之前在其启动预算内等待。已解决的检查失败不会使启动处于等待状态；准备情况和每个代理的准入报告失败。

A direct loopback `GET /startupz` with the header `X-OpenClaw-Startup-Boot-Id: 1`
can read `gatewayBootId` after startup settles. This is the Gateway boot ID in
WebSocket hello and can correlate observations from one Gateway lifetime. Use the
loopback listener and a loopback Host without credentials or an Origin header.
Requests from an address already listed in `gateway.trustedProxies` omit the ID,
including local probes from that address. A same-host reverse proxy should
preserve forwarding evidence on relayed requests.

Startup admits one resume input for each eligible session marked at graceful
shutdown or retaining a persisted unfinished run from the immediately preceding
Gateway lifetime with no live owner. Older orphaned runs are settled without
resuming them. Captured
queued user messages then use ordinary admission. Fresh chat does not wait behind
a per-agent recovery predecessor. Database and model/plugin preparation still
gate their own consumers.

A default or system agent database with pending startup inspection/preparation or a confirmed admission failure keeps readiness false, with `failing: ["agent-database:<id>"]` and the exact admission reason and repair hint in `agentDatabases`. Pending startup inspection is reported there with code `agent-database-inspection-pending`. The HTTP listener, Control UI, and admitted agents remain available while readiness is false; pending optional agents do not hold readiness. Readiness does not wait for transcript maintenance or resumed agent work to finish. Agent-scoped `sessions.list`, plus `sessions.resolve`, `sessions.describe`, and `models.list`, wait up to 20 seconds for their selected agents to finish startup preparation, then recheck request authorization before reading. Requests targeting healthy agents proceed independently. Unscoped session lists continue returning admitted agents while other stores prepare. Writes still require completed admission. RPC requests refused for pending inspection return `UNAVAILABLE` with `retryable: true` and `retryAfterMs: 250`; callers can retry the same request after that delay. Inspection failures and ownership mismatches remain non-retryable. A refused optional agent can remain isolated while healthy agents serve requests. Gateway ready announcements use the same readiness decision.

Agents whose admission is closed by deletion appear separately in `agentDeletions`
with code `agent-deletion`. Pending or completed deletion does not fail `ready` or
`coreReady`, including after the agent is removed from configuration. Ordinary
requests remain refused; pending cleanup follows the deletion journal.

如果较新的模型运行时发布取代了延迟的代理准备，则准入会等待该发布一次，然后根据当前配置和机密重试准备。恢复使用现有的四次尝试启动发布预算，无需重新打开或再次迁移数据库。失败的发布或耗尽的预算使代理无法使用，并记录其原因并准备修复提示。

Temporary SQLite worker-capacity refusals during an agent's database open share
the existing four-attempt startup lock-retry budget. Releasing capacity can let
that agent recover without restarting the Gateway. Persistent pressure or a
non-retryable database failure still leaves it unavailable; opening retries do
not replay migration or publication.

If Node.js is upgraded or removed while the Gateway is running, its retained
runtime may stop launching child workers even though the Gateway process is
still alive. A confirmed missing executable or runtime loader failure marks
`childRuntime.available` as `false` in health/status and makes `/readyz` return
`503` with `failing: ["child-runtime"]`. Worker requests explain which runtime
failed and ask you to restart the Gateway. The diagnosis is logged once and
further worker launches fail immediately; ordinary worker crashes do not mark
the runtime unavailable. An explicit health check that finds the executable
missing publishes the same diagnosis, even when resident workers still serve reads.
Clients without `operator.admin` see `[redacted]` in `childRuntime.execPath` while
the availability flag remains visible.

HTTP readiness reads the runtime owner's recorded diagnosis; it does not launch a
child, stat the executable, ping a database worker, or attempt a commit. A slow
SQLite commit or filesystem operation alone does not make the Gateway unready
while its admitted traffic can still be served. Startup and explicit health
diagnostics retain executable verification, and actual child-launch failures
publish the same diagnosis. Until one of those owners observes a broken runtime,
readiness can remain green. Known failures still return `503` with their named
`failing` owner; there is no elapsed-write-time threshold or new timeout verdict.
`/healthz` remains HTTP liveness, and `/startupz` reads recorded startup state.

For a service-managed Gateway, the lifecycle owner checks the effective service
command's Node with a bounded `--version` probe. On macOS, the loaded launchd
job must also match the service definition on disk. If the probe succeeds, the
Gateway requests one graceful restart: new work is fenced, active work drains,
and the supervisor starts a fresh process. An in-process restart cannot repair
a missing runtime and is never used for this recovery.

The Gateway stays up in report-only mode if the service Node is also unusable,
the command or recent restart history cannot be verified, or runtime recovery
was the most recent shutdown within five minutes. Unmanaged foreground and
embedded Gateways, external supervisors without a verifiable native service
command, and `OPENCLAW_NO_RESPAWN=1` also remain report-only. Repair the service
runtime, then use `openclaw gateway restart` (or your process owner's restart).

The existing `childRuntime.available: false` health field and `child-runtime`
readiness reason remain visible. The runtime log records `restart-requested` or
`report-only` with the decision reason. Repeated worker failures do not request
another restart. If a prepared supervisor handoff later fails, the old
Gateway completes shutdown instead of attempting an in-process restart; inspect
the logs and restart through the service owner.

损坏的 Telegram 或其他通道帐户也可以使 `/readyz` 返回 `503`，同时 `/startupz` 仍保持启动状态。两种检查都不能替代另一种检查：仅启动完成并不能证明代理或通道的可用性。

Detailed readiness responses also include `coreReady`, which excludes channel
availability while retaining startup, fresh-chat admission, drain, database
admission, child-runtime, and plugin-replacement checks. Updates can complete with channel warnings when
the core is ready. HTTP status and `ready` still include channel health, including
for ordinary service start and traffic admission.

已禁用、未配置和通常未链接的帐户不会导致通道准备失败。已启用、已配置且记录有终端断开连接、生命周期被阻止或入口不可用的帐户即使已取消链接，仍无法通过运行状况检查。例如，终端 WhatsApp 注销使 `/readyz` 在详细响应中返回 `503` 和 `failing: ["whatsapp"]`。终端断开连接和帐户被阻止需要操作员采取行动；运行状况监视器不会重新启动它们。

Unexpected channel exits use automatic restart backoff. Intentional stops cancel a pending retry; failed restart waits leave a stopped account with `restartPending: false` and the failure recorded in `lastError`.

A previously connected channel can recover its transport without failing the
whole Gateway. During the existing two-minute reconnect grace, `/readyz` stays
`200` when all other readiness checks pass, and detailed responses include
`degraded: ["discord"]` (or the affected channel IDs). Channel status retains
`connected: false`, `lifecycle: "recovering"`, `healthState: "reconnect-grace"`,
and the disconnect timestamp; transport logs record the reconnect attempts.
The window starts at the first disconnect and retries do not renew it. Recovery
clears degradation. An unrecovered channel fails readiness after the window,
including while an agent run is active. Blocked or terminal failures bypass
reconnect grace. Initial connection still uses the existing startup readiness
rules; an account that has never connected is not a reconnecting account.

远程未经过身份验证的启动响应只包含 `ok` 和 `status`。本地直接调用方和经过身份验证的调用方还会在启动等待期间收到 `version`、`uptimeMs` 和 `pendingReason`。就绪状态详情遵循相同的本地或经过身份验证的访问控制，因为其中可能会指出发生故障的子系统。

Proxies listed in `gateway.trustedProxies` can request aggregate readiness and
startup checks without forwarded client headers. Diagnostic details still require
client attribution and authorization. Proxy attribution remains required for
non-probe routes; untrusted proxy sources do not receive this exception.

### <a id="shared-state-integrity-failure"></a> 共享状态完整性失败

终端共享状态准入失败会立即导致 `/ready` 和 `/readyz` 返回 `503`，包括 SQLite Worker 在启动后发现的失败。详细回复包括 `failing: ["state-database"]` 和 `stateDatabase.reason` 以及记录的拒绝。这会绕过缓存的通道运行状况；检查读取准入所有者的记录结果而不查询SQLite。

`/healthz` 仍报告 HTTP 活跃度。需要检测正在运行但无法承认工作的网关的主管必须监视 `/readyz`。

### <a id="plugin-replacement-recovery"></a> 插件替换恢复

在插件替换或恢复期间，`/readyz` 返回 `503`。详细响应包括 `failing: ["plugin-reload"]` 和 `pluginReload` 对象以及受影响的 `pluginIds`、当前 `phase`（`reloading`、`recovering` 或 `failed`）以及任何恢复 `deadlineAtMs` 和可操作`reason`。这些所有者报告的事实绕过通道就绪缓存，因此失败的替换不能仅显示为一般通道中断或陈旧的健康结果。

当替换使通道准入暂停时，运行状况监视器不会花费通道重新启动尝试。成功回滚后，之前的插件配置将重新启动其通道，并恢复普通的准备情况检查。如果自动恢复达到期限，`phase: "failed"` 保留失败原因和下一步操作。准入暂停被释放，允许监视器重新启动可调用通道；其承认的工作或清理仍然拥有资源的插件需要报告的修复或重试才能重新启动。恢复合约参见[配置热重载](/gateway/configuration/hot-reload)。

### <a id="cpu-pressure-and-event-loop-delay"></a> CPU 压力和事件循环延迟

详细的准备情况可以包括最新完成的 `eventLoop` 诊断快照。采样器设有观察窗；运行状况读取不会重置待处理的测量。在活动工作、降级或诊断样本导出期间，本机事件循环延迟采样以 20 毫秒分辨率运行，并且网关每秒发布一次完整的观察结果。健康的空闲网关每十秒发布一次并暂停本机直方图。空闲窗口仍然跟踪阻塞回调和逾期采样期限；当直方图暂停时，`delayP99Ms` 为零。工作变得活跃会在下一个空闲截止日期（十秒内）恢复完整采样。新感兴趣的导出器将挂起的样本推进到当前窗口的一秒边界，或者如果该边界已经过去，则立即调度它，而不重置窗口。即使延迟了发布者，长阻塞回调仍然是观察的一部分。在第一个窗口完成之前，没有可用的快照。它的 `cpuCoreRatio` 测量整个网关进程（包括工作线程和本机线程）中的用户和系统 CPU 时间，除以经过的挂起时间。该单位是核心当量：`1` 表示一个 CPU 核心在该时间间隔内被完全占用，并行工作可以产生高于 `1` 的值。它不是主机 CPU 总容量的百分比。

当返回缓存的摘要或发布新收集的摘要时，`health` RPC 还会读取最新完成的样本。慢速通道检查不会冻结其 CPU 和延迟读数。如果采样器重置，运行状况响应将忽略 `eventLoop`，直到新窗口完成，而不是恢复缓存的样本。

可选的 `cpuBreakdown` 分隔独立的本机计数器：

- `hostUtilization` is the busy fraction of the host CPU time reported by
  the aggregate `/proc/stat` counters on Linux and `os.cpus()` elsewhere, from
  `0` to `1` across `hostCpuCount` online logical CPUs. Linux counts user, nice,
  system, idle, and hard IRQ time, matching `os.cpus()`; iowait, softirq, and
  steal are excluded, and guest time is not counted twice. This includes
  other processes and is not the Gateway's CPU quota or container allowance.
- `mainThreadCoreRatio` 使用 `process.threadCpuUsage()` 测量网关主线程，而不是事件循环利用率。
- `workerCoreRatio` 对任务池和 SQLite 代理拥有的工作线程的 `Worker.cpuUsage()` 计数器进行求和。它不包括子流程、远程工作人员或在这些所有者之外创建的工作人员。
- `otherThreadsCoreRatio` 是 **估计残差**：过程 CPU 减去测量的主和跟踪工人 CPU，钳位为零。它包括未跟踪的工作线程和本机线程，而不是测量的工作线程类别。

Thread values use the same core-equivalent unit as `cpuCoreRatio`. Linux host
reads and worker reads are asynchronous and must complete within 100 ms of each
sampling boundary; these are not atomic measurements. The residual can vary
with measurement skew. A timed-out request never delays the event-loop sample.
At most one host filesystem sample per monitor and one native request per
tracked worker remain outstanding, even across monitor resets. Startup, worker creation/exit, host CPU topology changes, counter
resets, and collection failures require fresh baselines before publishing the
affected rates. Missing fields mean unavailable, not zero.

主线程和主机计数器在 Node 和 Bun 上独立收集。跟踪的工作线程 CPU 和 Bun 上的残差被省略：当本机计数器收集失败时，其工作线程 API 可以报告零。任何平台上不受支持或失败的本机 API 都会导致相应字段缺失。

Control UI 的 **Gateway CPU** 盒通过 `system.info.eventLoop` 读取相同的采样器。其标题显示了等效的进程核心：`2.58 cores` 表示大约两个半完全占用的逻辑 CPU。构建和工具子流程被排除在外。单独的 **Host** 读取包括所有主机进程，并对所有报告的逻辑 CPU 使用 `100%`。在详细覆盖中，进程和线程百分比使用 `100%` 表示一个完全占用的核心。在第一次完成测量或不可用时，值会显示破折号。

事件循环延迟和利用率分别描述主线程。 `cpu` 降级原因报告过程 CPU 压力，具有延迟共证；它无法识别消耗 CPU 的线程或证明主线程挂起。检查延迟测量值和 CPU 压力。 `eventLoop` 诊断本身不会更改就绪结果。

Instrumented synchronous work lasting at least 250 ms and unattributed event-loop
gaps longer than one second produce a `main-thread stall` log with a code-owned
task label where available. Native launches through the process and command
runners and PTY helper have fixed task labels; these measure
the synchronous launch, not the child's running time. During active event-loop
sampling on Node, Promise continuations retain their inherited code-owned task
labels; their synchronous execution is measured without charging time awaiting I/O.
On Node 26, a bounded CPU flight
recorder writes one additional bounded `main-thread stall profile` line with a
stall interval's top inclusive frames, sample count, and truncation status.
Several stalls can finish before reporting; only the longest interval is profiled.
It samples every 25 ms and rotates five-second windows without
stopping the sampler. At most two windows are retained; no profile files are
written. Symbols and locations use the same redaction policy as on-demand
diagnostic profiles. Inclusive counts overlap when a sampled stack contains
several listed frames; they are not independent durations.
The `deepest` stacks preserve the sampled leaf and up to three OpenClaw frames,
including across dependency frames. `[...]` marks omitted intermediate
frames. If a continuation has no recorded OpenClaw frame, its captured task
appears as `[async task:...]`, distinct from a sampled call frame. Unnamed work
remains unattributed. Lower-ranked entries are dropped first to keep each report within 2 KiB;
`reportTruncated=true` identifies this log-size trimming.

On Node 24, the observer instead captures up to three interrupted JavaScript
stacks, 250 ms apart, after 500 ms without a heartbeat. It opens no debugger
listener and starts no CPU profiler. Each stack contains at most 16 frames,
with bounded symbol/location lengths; at most three stack payloads can wait
for the main thread. Reports use `sampleMode=interrupt`, `truncated=true`, and
`null` self times: these are point observations, not sampled CPU durations.
Source maps and user-defined stack formatting hooks are not invoked. Native
calls may defer inspector interrupts until unrelated JavaScript resumes;
captures dispatched more than 100 ms late are discarded. Such calls can still
produce kernel-only evidence.

The recorder skips Bun and processes already started with conflicting
profiling, tracing, or debugger options. Callback labels still work on those
runtimes. Native blocking work can
remain unsymbolized, and an unusually long stall can exhaust the sample cap;
`truncated=true` identifies incomplete evidence. Recorder failures are logged
once and disable recording for that monitor's lifetime.

Linux kernel observations remain available when CPU recording is unsupported,
conflicting, or fails. These reports use `cpuProfile=unavailable` instead of CPU
sample counts and intervals; they retain the stall bounds and `kernel` evidence.

`samples=0` means neither retained profile contains a timestamped sample in that
stall interval. It does not prove the entire process stopped or identify the
blocking operation. For example, Linux libuv blocks the sampling signal on the
calling thread around `fork()`, including allocator fork hooks. The synchronous
task labels remain available during such sampling gaps.

On Linux, the recorder also watches a shared main-thread heartbeat from a worker.
After one second without a heartbeat it asynchronously reads the main thread's
`/proc/self/task/<pid>` state, wait channel, syscall number, kernel stack (when
permitted), I/O counters, and scheduler counters. It takes at most three snapshots,
one second apart, while the stall is still ongoing. The `kernel` field on the
same profile line contains only snapshots inside the reported stall interval.
No syscall arguments, memory addresses, or user data are recorded. Other
platforms skip procfs sampling; no configuration is needed.

`state=D` with `folio_wait` or `filemap_fault` in `wchan`/`stack` points to page
or file-backed waits; `compact_zone` or `try_to_compact_pages` points to compaction.
Writeback/fsync symbols and the architecture-specific `syscall` number distinguish
write waits; futex symbols identify a lock or `Atomics.wait`. `state=R` means
runnable, including currently running: compare `sched` (CPU runtime and run-queue
wait, in nanoseconds) across snapshots before concluding scheduling starvation.
These observations narrow the cause; they do not prove why a page or lock was needed.

Snapshot `at` is milliseconds from the stall start. Counter arrays follow procfs
order: `io` is rchar, wchar, syscr, syscw, read_bytes, write_bytes,
cancelled_write_bytes; `ctxt` is voluntary/nonvoluntary switches from process
status; `rssKb` is VmRSS. `psi` contains system-wide I/O, memory, and CPU pressure,
each as some/full cumulative microseconds. Permission errors appear as `?EACCES`
or `?EPERM`; unavailable counter arrays are empty. Snapshots are best-effort,
non-atomic reads: delayed observer scheduling or I/O may miss a stall entirely.
Counter and stack fields may be omitted to keep kernel evidence within 1,400 bytes
and the complete profile within 2 KiB; state, wait channel, and syscall remain.

## <a id="uptime-monitoring"></a> 运行时间监控

外部正常运行时间监控服务应使用专用的 `/health` 端点，而不是 `/v1/chat/completions`。

- **DO 使用：** `GET /health` - 即时响应，没有创建会话，没有 LLM 调用，返回 `{"ok":true,"status":"live"}`
- **DON'T 使用：** `/v1/chat/completions` 进行运行状况检查 - 每个请求都会创建一个包含技能快照、上下文组装和 LLM 调用的完整代理会话

当未提供 `x-openclaw-session-key` 标头或 `user` 字段时，`/v1/chat/completions` 会为每个请求生成新的随机会话。每 15 分钟 ping 一次的监控服务会创建约 96 个 sessions/day，每个消耗 4-22KB。随着时间的推移，这会导致会话存储膨胀，并可能导致上下文窗口溢出。

### <a id="monitoring-service-setup-examples"></a> 监控服务配置示例

- **BetterStack：** 将健康检查 URL 设置为 `https://<your-gateway-host>:<port>/health`
- **UptimeRobot：** 添加一个新的 HTTP 监控，URL 为 `https://<your-gateway-host>:<port>/health`
- **Generic：** 任何 HTTP GET 到 `/health` 在网关的 HTTP 服务器处于活动状态时返回 200 和 `{"ok":true,"status":"live"}`

## <a id="when-something-fails"></a> 当出现故障时

- `logged out` 或状态 409-515 -> 与 `openclaw channels logout` 重新链接，然后与 `openclaw channels login` 重新链接。
- 网关无法访问 -> 启动网关：`openclaw gateway --port 18789`（如果端口被占用，请使用 `--force`）。
- 无入站消息 -> 确认链接手机在线且允许发送者 （`channels.whatsapp.allowFrom`）；对于群聊，检查白名单 + 提及规则是否匹配（`channels.whatsapp.groups`、`agents.entries.*.groupChat.mentionPatterns`）。

## <a id="dedicated-%22health%22-command"></a><a id="dedicated-health-command"></a> 专用“health”命令

`openclaw health` asks the running gateway for its health snapshot (no direct channel
sockets from the CLI). By default it returns a fresh cached gateway snapshot and the
gateway refreshes that cache in the background; `--verbose` forces a live check instead.
Connections and cached health reads share a one-minute background refresh cadence, so
repeated diagnostic connections do not each rebuild the health snapshot. Explicit live
checks and refreshes for missing or stale health still run immediately.
The passive WebSocket `health` event sends a snapshot only when health changes.
Clients advertising `health-summary` receive it without agent heartbeat configuration
and session activity summaries; request the `health` RPC for those details. Other
clients retain the full event payload.
Refresh timestamps, check duration, session activity summaries, channel traffic
timestamps, busy/run counters, run start times, auth age, and event-loop sample
readings alone do not trigger an event. Event-loop degradation triggers an event
only after the sampler observes it continuously for at least one minute; recovery
and channel lifecycle, error, and other health status changes publish on the next
refresh. Full snapshots still include current diagnostic samples, even when those
samples do not independently trigger an event. Use `tick` for connection liveness and the
`health` RPC for current diagnostic readings; hello snapshots retain their health field.
Snapshots describe loaded and configured channels. Stored credentials alone do not
activate a channel or add it to Gateway health; use channel setup to enable it.
The command reports linked creds/auth age when available, per-channel check summaries,
session-store summary, and check duration. Live checks use bounded account concurrency
and a Gateway-owned deadline, so one slow account returns a structured timeout while
completed sibling results remain available. The command exits non-zero if the gateway is
unreachable or the Gateway call itself times out.

Cron heartbeat summaries reuse the running scheduler's last successful read until
jobs or configuration change. Failed reads are retried on the next refresh. Before
the scheduler loads, health reads the selected cron store directly.

### <a id="queue-warnings"></a> 队列警告

成功的运行状况 RPC 会报告顶级 `ok: true`。该值意味着网关生成了快照；这并不意味着每个交付队列都是畅通的。检查 `deliveryQueues.ingressPressure` 是否有可能阻塞后续活动的持久入站通道。当未找到受压车道时，该字段将被省略。

For outbound and session queues, `deliveryQueues.failed` keeps the total count and oldest failure time, including receipts. When a queue has retained failure receipts, `retainedCount` is their share of the total and `oldestUnresolvedAt` is the oldest remaining failure time, if known. Health and status report receipts as history, not as work queued for retry. A receipt prevents a duplicate send; it does not confirm that the original message arrived.

入口压力使用保守的内置诊断阈值，而不是任何插件的权威重试或声明策略。仅当活动待处理或已声明的行已达到至少八次尝试并记录了传递错误，或者已声明的行在 30 分钟内未刷新其声明时，才会出现持久通道。不存在普通重试 1-7。没有记录错误的索赔恢复增量也不存在，而实时索赔则由于索赔时间戳被刷新而保持不存在。没有持久车道键的行被忽略，因为它们无法证明后面的事件被阻塞；在真正的派生通道重试后，运行时会保留派生通道。

每个结果均按通道帐户分组，并报告压力通道、待处理、已声明和阻止的计数以及最旧的受影响接收时间。受压通道中的所有活动行都会计入这些计数。快照从不包含通道 ID、事件 ID、有效负载、声明所有者或令牌、记录的错误或会话和目标标识符。

选项：

- `--json`：机器可读的 JSON 输出
- `--timeout <ms>`：覆盖默认的10s网关连接超时；它不会延长网关的内部实时检查期限
- `--verbose`：强制实时检查并打印网关连接详细信息
- `--debug`：`--verbose` 的别名

运行状况快照包括：`ok`（布尔值）、`ts`（时间戳）、`durationMs`（检查时间）、每通道状态、代理可用性、会话存储摘要和可选的传递队列警告。

## <a id="related"></a> 相关内容

- [Gateway 运行手册](/gateway)
- [诊断导出](/gateway/diagnostics)
- [网关故障排查](/gateway/troubleshooting)
- [`openclaw health`](/cli/health) — 通过 RPC 从 CLI 请求此快照
