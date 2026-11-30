---
summary: "为错误报告创建可共享的 Gateway 诊断包"
title: "诊断导出"
read_when:
  - "准备错误报告或支持请求时"
  - "调试 Gateway 崩溃、重启、内存压力或超大负载时"
  - "查看记录了哪些诊断数据或哪些数据被遮蔽时"
---

OpenClaw 可以为错误报告生成本地诊断 `.zip`：经过净化的 Gateway 状态、健康状况、日志、配置结构，以及最近的无载荷稳定性事件。

在审查之前，请将诊断包视为机密。有效载荷和凭据会按设计被遮蔽，但该包仍会汇总本地 Gateway 日志和主机级运行时状态。

## <a id="quick-start"></a> 快速开始

```bash
openclaw gateway diagnostics export
```

打印已写入的 zip 路径。选择输出路径：

```bash
openclaw gateway diagnostics export --output openclaw-diagnostics.zip
```

用于自动化：

```bash
openclaw gateway diagnostics export --json
```

## <a id="chat-command"></a> 聊天命令

所有者可以在任何对话中运行 `/diagnostics [note]`，以请求一个本地 Gateway 导出，作为一份可直接复制粘贴的支持报告：

1. 发送 `/diagnostics`，也可以附上一段简短备注（`/diagnostics bad tool choice`）。
2. OpenClaw 会发送一段前言，并请求一次明确的执行批准，随后运行 `openclaw gateway diagnostics export --json`。不要通过允许全部的规则来批准 diagnostics。
3. 批准后，OpenClaw 回复本地捆绑路径、清单摘要、隐私说明和相关会话 ID。

在群聊中，所有者仍然可以运行 `/diagnostics`，但 OpenClaw 会将导出结果、审批提示和 Codex session/thread 明细私下发送给所有者。该组只能看到简短的状态通知：待批准、已确认私人交付、待交付或禁止交付。待发送不会触发另一个私人发送。如果不存在私有所有者路由，则该命令会要求所有者从 DM 运行它。

当活动会话使用本机 OpenAI Codex harness时，相同的执行批准还涵盖 Codex 线程 OpenClaw 知道的 OpenAI 反馈上传。该上传与本地网关 zip 分开，并且仅发生在 Codex harness会话中。批准提示指出批准还会发送 Codex 反馈，而不列出 Codex 会话或线程 ID。批准后，回复会列出通道、OpenClaw 会话 ID、Codex 线程 ID 以及发送到 OpenAI 的线程的本地恢复命令。拒绝或忽略批准会跳过导出、Codex 反馈上传和 Codex ID 列表。

这使得 Codex 调试循环很短：注意通道中的不良行为，运行 `/diagnostics`，批准一次，共享报告，然后如果您想自己检查线程，则在本地运行打印的 `codex resume <thread-id>` 命令。请参阅 [Codex harness](/plugins/codex-harness/commands#inspect-codex-threads-locally)。

## <a id="what-the-export-contains"></a> 导出内容

- `summary.md`：供支持使用的人类可读概览。
- `diagnostics.json`：配置、日志、状态、健康状况、 以及稳定性数据的机器可读摘要。
- `manifest.json`：导出元数据和文件列表。
- 已清理的配置结构和非敏感配置详情。
- 已清理的日志摘要和最近的已脱敏日志行。
- 尽力获取的 Gateway 状态和健康状况快照。
- `stability/latest.json`：最新持久化的稳定性数据包（如可用）。

当网关不健康时，导出仍然有用：如果 status/health 请求失败，仍会收集本地日志、配置形状和最新的稳定性包（如果可用）。

## <a id="privacy-model"></a> 隐私模型

保留：子系统名称、插件 ID、提供程序 ID、通道 ID、配置模式、状态代码、持续时间、字节计数、队列状态、内存读数、清理的日志元数据、编辑的操作消息、配置形状和非秘密功能设置。

省略或编辑：聊天文本、提示、说明、webhook 主体、工具输出、凭证、API 密钥、令牌、cookie、秘密值、原始 request/response 主体、帐户 ID、消息 ID、原始会话 ID、主机名和本地用户名。

当日志消息看起来像用户、聊天、提示词或工具负载文本时， 导出内容只保留已省略消息这一事实以及其字节计数。

## <a id="websocket-disconnect-logs"></a> WebSocket 断开日志

连接的网络聊天和经过身份验证的用户断开连接在默认信息级文件日志中包括 `durationMs`（连接生命周期以毫秒为单位）。 `cause` 字段包含网关记录的关闭原因（如果已知）；否则将被省略。 `heartbeat-timeout` 记录了网关错过乒乓球的决定。它不能证明 ping 已到达远程对等点或对等点导致传输失败。

心跳超时记录还在终止前捕获这些事实：

- `pingWriteState`：未观察到写入回调时的 `pending`、本地写入完成后的 `completed` 或写入错误后的 `failed`。待处理并不能证明 ping 未发送；已完成并不能证明同行已收到。
- `lastPongAgeMs`：自上次观察到 pong 以来单调经过的毫秒数，当没有观察到 pong 时省略。
- `bufferedBytes`：超时决策时聚合本地 WebSocket 缓冲，而不是单个 ping 的传送状态。

## <a id="command-lane-diagnostics"></a> 命令通道诊断

当排队任务在等待至少其警告阈值（通常为 2 秒）后启动时，会发出 `[diagnostic] lane wait exceeded`。 `waitedMs` 等待测量； `queueAhead` 和 `activeAhead` 描述排队时间争用，而 `activeNow` 和 `queueBehind` 描述任务启动时的通道。

当调用者提供它们时，此警告和 `lane task error` 都包括排队时间 `taskKind`、`sessionKey`、`runId` 和 `requesterSessionKey`。这些是结构化日志字段，并显示在同一控制台行上，允许在无需单独的注册表查找的情况下对子代理队列争用进行归因。嵌入式运行提供 `spawn`、`turn` 或 `cron` 作为任务类型；它们的会话密钥标识正在等待或失败的会话，并且它们的请求者密钥是生成父级（如果存在）。排队的手动 cron 运行提供其接受的运行 ID。未知字段被省略。身份是诊断来源，而不是权威，并且不会改变准入、排序或警告阈值。

## <a id="stability-recorder"></a> 稳定性记录器

当启用诊断时，Gateway 默认会记录一个有边界、无负载的稳定性流。它捕获的是运行事实，而不是内容。

Child-process spawn samples use bounded command families and operation labels.
Known owners distinguish agent exec launches (`agent.exec`), shell environment
snapshots (`shell.snapshot`), and service relay helpers (`service.relay`).
Additional owners distinguish CLI backends (`agent.cli`), isolated file reads
(`agent.file-read`), service-manager commands (`service.manager`), native worktree
writes (`worktree.filesystem`), retired checkout deletion (`worktree.cleanup`),
and temporary pack cleanup (`worktree.maintenance`).
Relays launched for agent exec retain `agent.exec` as their owner.
Native PTY exec launches use the same counter after successful admission.
Windows PTYs publish their PID asynchronously, so attribution waits for the first
output or exit without delaying the terminal.
Unscoped launches use fixed classifications such as `unscoped.shell-command`,
`unscoped.runtime`, or `unscoped.gh`; arguments, script text,
and paths never become labels. Linux OOM-protection exec wrappers report the
logical target command, since the spawn broker can omit the wrapper shell.
Counts represent successful admitted launches, not a census of grandchildren.
Shared command launches also report a bounded `transport` label: `broker`,
`native.no-broker`, `native.ipc`, `native.independent`, `native.descriptor`,
`native.inherit`, or `native.stdio`. These distinguish missing broker context
from the option class requiring in-process spawning; native-process API stdio
fallbacks use `native.stdio`. `thread` is `main` or `worker`. The Prometheus
`openclaw_child_process_spawn_total` counter retains these labels alongside the
operation and command family above, without recording arguments or paths.
This diagnostic does not change spawn routing.

网关RPC诊断保留准确的核心和注册插件方法名称，包括`node.invoke.result`和`workboard.cards.list`；未注册的请求名称折叠为 `other`（专用工作线程入口使用 `unknown`）。方法标签集受注册目录加上这些后备标签的限制，而不是由调用者提供的名称限制。 Prometheus 导出器保留其在计数器、仪表和直方图中共享的 2,048 个样本上限；充分观察的方法最多使用五个样本。请观看 `openclaw_prometheus_series_dropped_total` 以了解不完整的覆盖范围。有关计时语义，请参阅 [Prometheus 指标 ](/gateway/prometheus)。

Requester completion warnings include the underlying error name and message.
`requester settle wake failed`, `failed to persist requester settle wake rejection`,
and `failed to publish requester settle dispatch` report failures at the lifecycle
owner on each failed attempt. These replace the former sustained requester-wake
commit warning; retained settlement receipts retry through the existing sweep
without redelivering a completed result.

现有的诊断心跳调试日志包括 `nextWakeAtMs`，网关调度程序中最早的挂起唤醒时间，以毫秒为单位的 Unix 时间戳（或 `none`，当没有挂起唤醒时）。睡眠后逾期诊断心跳运行一次；调度程序不会重播错过的滴答声。

尽力维护共享一个十秒的阶段。它的第一次通过可能会提前十秒；后面的传递停留在名义插槽上，而不是随着回调持续时间而漂移。健康空闲事件循环采样加入此阶段，而活动或降级采样保持一秒的节奏。到期、重试、租赁和传输活跃期限保留各自的时间安排。

健康的本机目录监视对错过的事件使用五分钟的恢复扫描。丢失目录、祖先监视和失败的监视将在 30 秒内重试。身份验证、数据库身份和会话源观察者保留其 30 秒恢复限制；交付的本机事件仍然立即失效。

当事件循环或 CPU 看起来饱和时，相同的心跳还会对活跃度进行采样，发出 `diagnostic.liveness.warning` 事件，其中包含事件循环延迟、事件循环利用率、CPU- 核心比率、active/waiting/queued 会话计数、当前 startup/runtime 阶段（已知时）、最近阶段跨度和有界工作标签。当工作正在等待或排队时，当活动工作与持续的事件循环延迟重叠时，或者当网关报告至少 60 秒的持续降级时，这些日志行将成为网关 `warn`- 级别的日志行；否则，他们会登录 `debug`。即使没有活动的跟踪工作，持久网关降级也会发出警告。其他空闲活动样本仍然是诊断事件，不会升级为警告。

The Gateway also emits an always-on `main-thread stall` warning after a synchronous
callback blocks for at least 250 milliseconds. Each line names the longest-running
known task segment from RPC handlers, scheduled jobs, diagnostic phases, timeline spans, or
worker message handling, with elapsed and task milliseconds. Time awaiting I/O
does not count as task execution. Prepared session-row reads carry the enclosing
operation across waits and append `session-rows:select`, `session-rows:prepare`, or
`session-rows:consume`; roster fact batches preserve their caller's task label. For example,
`gateway:rpc:sessions.list:session-rows:select` identifies list selection, and
scheduled work retains its `scheduler:<lane>:<task>` prefix. Labels contain only
code-owned operation names, never session keys or request content. Host exec
preparation uses `exec:spawn-prepare`; detached terminal-upload expiration uses
`terminal-upload:cleanup`. Labels cover the synchronous portion of explicit task
scopes. Other asynchronous continuations
and unknown callbacks use best-effort unattributed
delay warnings from the event-loop sampler; the Gateway does not install
process-wide async hooks to time every promise continuation. During healthy idle
windows, the native histogram is disabled: an unscoped stall that finishes before
the next sampling deadline can go unreported. Explicit task scopes and overdue
idle wakes remain observable. Process suspension
can also produce an unattributed delay. Reporting is bounded to eight pending
named stalls per sampling window, with an omitted count if that limit is exceeded.
With the Prometheus plugin enabled, `openclaw_gateway_main_thread_stall_seconds`
records these callback durations by `task`; its `_count` counts observed stalls.
`openclaw_gateway_main_thread_stalls_dropped_total` counts observations omitted
by the pending limit. Unattributed event-loop window delays remain a separate
metric because a delayed window can contain several short callbacks rather than
one blocking task. RPC labels remain available even with diagnostics disabled.
These warnings
require neither an inspector connection nor a sampling profiler.

启动阶段发出带有挂钟和全进程 CPU 计时的 `diagnostic.phase.completed` 事件，包括工作线程和本机线程。阶段 CPU 可以包括该阶段之外的并发工作；这不是排他性的归属。相位和活动事件中的 `cpuCoreRatio` 以核心等效值进行测量，可以超过 `1`。请参见 [CPU 压力和事件循环延迟](/gateway/health#cpu-pressure-and-event-loop-delay)。

`sessions.patch` and `sessions.patchMany` calls lasting at least one second add
an info-level `slow session patch` record even when diagnostics are disabled.
The message includes total elapsed milliseconds, the method, target count (at most
100), up to eight sorted mutation field names (plus an omitted-field count), and fixed phase
durations, for example `slow session patch 1176ms method=sessions.patch targets=1 fields=unread catalog=1100ms response=20ms`.
Replacement snapshots use the metadata reader for bounded exact-key selections
and the maintenance reader for larger or label-owner selections, independently of
the transcript-history reader. Snapshot time includes worker preparation and reads.
Phases distinguish lifecycle admission, snapshot reads, catalog preparation,
projection, commit, runtime acknowledgements, effects, and response work. Keeping
timings in the message makes them visible in transports that omit structured
fields. Records inherit the request's diagnostic trace when available and contain
no patch values or session keys. Repeated stage visits add to each phase's total.
Parallel and nested stages can overlap, so their totals are neither an exclusive
breakdown of request time nor CPU measurements.

会话协作读取将排队的 `diagnostic.phase.completed` 事件发送给感兴趣的诊断侦听器。 `session.members.list`和`session.members.listEvidence`分别为`profiles`、`evidence`和`projection`等待； `session.discussion.info` 和 `session.discussion.open` 报告 `provider` 时间，包括远程提供商请求。阶段名称使用方法作为前缀，并且不包含会话密钥或响应数据。会员证据使用现有的投影工作通道，因此完整的成绩单读取不会阻塞它。成员资格 `projection` 阶段准备创建者选择元数据，而无需等待不相关的会话显示行或工作人员放置详细信息。 `evidence` 阶段在一个快照中读取成员资格和当前管理元数据。

启用诊断和警告日志后，持续至少一秒的 `sessions.create` 调用会发出 `slow session create`。它的 `elapsedMs` 和 `phaseDurationsMs` 独立的请求准备、准入、目标发现、工作树准备、行快照和投影、转录本初始化、编写器准入、提交、发布、初始轮调度和响应工作。这些是经过的时间，包括等待，具有固定的阶段名称，没有会话密钥或请求值。工作树准备仅测量响应之前所需的工作；已推迟到初始回合的配置将保留在该回合的生命周期内。

Slow chat startup diagnostics break `detail.attempt.system-prompt`
into sandbox policy,
tool catalog text, session entry, runtime facts, reference paths, provider
contributions, memory and watched-session context, project memory, TTS preferences,
rendering, and reporting. These `detail.attempt.system-prompt.*` phases measure
elapsed preparation time, including awaited work, without recording prompt content.
The parent and nested phase totals overlap; do not add them together as CPU time.

`detail.attempt.bundle-tools.*` separates core normalization, MCP configuration,
runtime acquisition and materialization, LSP startup, policy filtering, bundled
normalization, final projection, and cleanup after failure. These fixed phases
appear in the existing `slow chat send` record without trace logging or timeline
configuration. Workspace bootstrap reads and skill preparation belong to the
separate `attempt.bootstrap` and `attempt.skills` stages; plugin tool factories
run in `attempt.tool-base`.

Dependency builder retirement appears under
`detail.attempt.setup.sandbox.workspace_selection.prepare.reconcile.dependency.retire`.
Its fixed sub-stages separate registry lookup, builder processing, lock acquisition,
retirement claim, engine target validation, identity inspection, `kill`, `wait`,
and terminal-state `verify`. Physical `remove` belongs to housekeeping.
`verify.attempts` counts verification calls in that report window; it is a count,
not milliseconds. Each call performs one inspect, with no OpenClaw polling or
backoff. Engine-internal polling and cleanup waits remain inside their command's
elapsed time. These fields use the existing slow-send line without enabling
timeline logging; parent and child durations overlap.

托管工作树准备在返回或失败时发出一条信息级 `managed worktree preparation` 记录。 `kind=managed` 涵盖结账创建； `kind=sandbox` 涵盖了通过后端准备情况进行的托管来宾投影，包括 workspace/skill 布局和容器配置。 `durationMs` 测量整个操作。 `phaseDurationsMs` 将存储库和源准备、分配和检出租用等待和释放、插槽预留、基本解析、检出注册、磁盘准入、忽略文件配置、源托管释放和注册表发布分开。基本分辨率区分共享远程刷新、对象水合、本地快进以及每个调用者等待该准备。模板准备和应用、索引刷新、设置执行、快照捕获、各个方向的同步、工作区布局和容器启动都有自己的阶段。阶段包括嵌套工作和异步等待，因此不要将它们添加到总数中。 `unattributedMs` 测量所有记录阶段之外的经过时间，无需重复计算重叠。不存在未进入的阶段。对于现有投影，`template` 是 `warm`、`cold`、`unavailable` 或 `reused`；记录不包含存储库路径、会话密钥或设置输出。启用诊断后，相同的观察结果将输入 [worktree 准备直方图 ](/gateway/prometheus#worktree-preparation)。

两个相关的信息级记录有助于归因缓慢的工作树清理：`slow managed worktree removal` 将分配准入、回调工作和最终结算分开，并在回调内进行准备、快照、结帐删除和主体最终确定计时； `slow Git ref mutation` 将目录解析、队列等待和排队工作分开。两者都需要诊断和信息级日志记录，仅在持续至少一秒的操作稳定后发出，并且每个运行时隔离具有每分钟 60 条记录的单独固定预算，计数为 `omittedObservations`。它们保留固定的标量字段和现有跟踪，而不添加私有路径或新身份。它们的经过时间间隔可以嵌套在 `worktreeCleanup` 内并包括异步等待；它们不是 CPU 或单独的子命令计时。有关字段和缺失记录限制，请参阅 [Slow worktree cleanup](/logging#slow-worktree-cleanup)。

SQLite 会话写入警告也将 `queueWaitMs`、`writerExecutionMs` 和 `completionDelayMs` 分开。这些测量了写入器开始、在写入器通道内工作和等待之前的时间，以及调用者在执行后恢复之前的时间。 Writer 执行不是 SQLite 事务锁保持时间；本机事务锁定等待和保持警告保持独立。在输入写入者之前拒绝的写入会省略这三个字段。此细分位于文件日志中，而不是聚合网关 RPC Prometheus 直方图中。

这些警告包括作者的 `pid`、Node、`threadId` 和 `isMainThread`。回收回调还记录它们的 `reclamationKind`，并且当创建 Worker 时，捕获它的 `workerThreadId`。在同一进程生命周期内，将警告的 `pid` 和 `workerThreadId` 与代理数据库打开警告的 `pid` 和 `threadId` 进行匹配，以识别等待的 Worker。这建立了关联，而不是 CPU 归属或工人生命周期的细分。丢失的 Worker ID 无法确定该工作在主线程上运行。

从源签出中，汇总现有的 JSONL 文件，而无需联系网关或打开其数据库：

```bash
node scripts/diagnostic-writer-occupancy.mts gateway.log --json \
  --from 2026-10-13T14:10:00Z --until 2026-10-13T15:50:00Z
```

The report splits observed reservation and queue-wait intervals into UTC minutes,
ranks operation categories, and lists the longest observed reservations. Native
transaction phases appear separately. `hostAdmissionWaitMs` measures waits for
transaction authority, while `databaseAdmissionWaitMs` measures database metadata
exchanges with the host. `sqlMs` is the remaining execution time, including
JavaScript processing. Do not add transaction time to enclosing reservation time.

这是一次警告性普查，并非完整的作家利用率。缺乏快速操作，`direct` 保留不识别其底层命令，并且日志不记录物理队列深度。观察到的等待的最大重叠范围为 process/thread，但可以跨越不同的数据库；它无法识别哪个持有者阻止了特定的服务员。可重入和会话生命周期队列记录不包括在预留总数中。间隔重建使用日志发射时间作为完成代理并剪辑到请求的窗口，因此也包括在窗口之后发出的记录。从一台主机提供每个事件一次，包括在需要时通过 stdin 轮换文件。输出仅保留固定操作类别和数字计时，没有路径、会话标识或内容。

当最后一个桥接进度看起来已结束（例如原始响应项或响应完成事件）但网关仍认为嵌入式运行处于活动状态时，停滞的嵌入式运行诊断标记为 `terminalProgressStale=true`。

A stalled-session warning is an observation, not permission to stop a run.
Recovery events follow the captured session controller's decision; diagnostic
thresholds cannot shorten its provider, tool, retry, backend, or cleanup allowances.

查看实时记录器：

```bash
openclaw gateway stability
openclaw gateway stability --type payload.large
openclaw gateway stability --json
```

在致命退出、关闭超时或重启启动失败后，检查最新持久化包：

```bash
openclaw gateway stability --bundle latest
```

从最新持久化包创建诊断 zip：

```bash
openclaw gateway stability --bundle latest --export
```

当存在事件时，持久化包位于 `~/.openclaw/logs/stability/` 下。

## Runtime capabilities

Doctor displays a **Runtime capabilities (Doctor process)** note and exposes the
corresponding structured lint finding. To inspect the serving Gateway's
process instead of the Doctor process, an operator with `operator.read` can use:

```bash
openclaw gateway call diagnostics.capabilities --params '{}' --json
```

The report identifies Node/Bun, JIT/AOT flavor, platform and architecture, and
standalone build ID, source commit, compiler, and embedded plugin selection when
available. It separates executable-memory policy, code generation from strings,
interpreter availability, debugger breakpoints, CPU profiling, heap allocation
sampling, native snapshots, and target-selected native packages/backends.

`unknown` means the capability has not been established. Diagnostics does not
execute generated native code, evaluate strings, load optional addons, attach a
debugger, or start profiling as a probe. Those probes can change AOT reachability,
disturb an existing profiler, or terminate a hardened process. AOT's default Linux
MDWE policy and macOS signing requirements are reported as declared policy, not
as verification of the current kernel, signature, or sandbox. External child
programs have their own policy; workers that re-execute the same AOT image use its
restrictions again.

CPU, heap sampling, and snapshot entries retain the outcome of their latest
explicit capture in that process. A missing inspector method reports
`unsupported` for that operation; transient admission failures such as `busy` or
`conflict` remain distinct. Bun's local CPU profiler can work even when debugger
breakpoints or heap sampling do not. Native snapshots use the native snapshot
API without requiring the allocation-sampling inspector domain.

Support exports include an egress-redacted `runtime/capabilities.json` for the
exporting process and `runtime/gateway-capabilities.json` for the serving Gateway.
An unreachable Gateway records a failed snapshot while preserving local diagnostics.
No source maps, environment values, heap contents, or profiles
are included. Use the matched JIT support artifact described in
[Standalone builds](/install/standalone#matched-jit-support-build) when an AOT issue
requires breakpoints. AOT inspector environment flags can fail before OpenClaw
starts, so do not add them to the AOT launch configuration.

## <a id="cpu-profile"></a> CPU 简介

An operator with `operator.admin` can request a CPU profile of the Gateway's
main JavaScript isolate:

```bash
openclaw gateway call diagnostics.cpuProfile --params '{}' --timeout 30000 --json
```

To collect consecutive windows with one profiler start and stop, request a batch:

```bash
openclaw gateway call diagnostics.cpuProfile --params '{"windows":12,"windowMs":5000}' --timeout 90000 --json
```

The optional integer `windows` is 1–30 (default 1); `windowMs` is 100–5000
(default 5000), so the maximum requested duration is 150 seconds. Empty params
keep the existing five-second capture and inline response for small profiles. A batch returns only after
all windows finish; set the RPC timeout above the total duration plus startup and
cleanup overhead. The same busy refusal, disconnect cancellation, and shutdown
cleanup apply to the whole batch. No profiler stays warm between requests.

A batch writes the full, redacted V8 profile to
`<state>/diagnostics/cpu-<timestamp>.cpuprofile` and returns `path`, `sizeBytes`,
`summary` (`nodeCount` and `sampleCount`), and `windowBoundariesMicros`, an array of
`windows + 1` timestamps in the profile's monotonic microsecond clock. The first
boundary is `profile.startTime`; interior boundaries are spaced by `windowMs`;
the final boundary is `profile.endTime`, including any startup, stop, or timer
overrun. Windows are start-inclusive/end-exclusive, except the last includes its
end. Reconstruct each sample timestamp by accumulating `timeDeltas` from
`profile.startTime`, then assign it to its window. Preserve signed deltas:
timestamps can move backward across a boundary. The node graph and its hit
counts describe the entire capture; count selected samples for per-window work.
The file preserves the timeline intact, without duplicated graphs or rebased samples.

Artifacts are limited to 64 MiB; the RPC response remains within 1 MiB. Batch
admission checks the requested duration, writable destination, and 64 MiB of
available disk space before starting the profiler. Invalid duration or a failed
file preflight therefore costs no profiler-start pause. Disk space can change
during capture, and the future call graph cannot be sized before sampling:
an artifact exceeding 64 MiB still returns `profile-too-large` after capture.
Encoding and writes yield in chunks instead of serializing the whole file at once.
Node 24 batches use the inspector's 10 ms
interval because its native profiling API ignores interval options. This
amortizes the initial heap scan over the batch; it does not remove that first
main-thread pause. Node 26 retains its shared native profiler.

The RPC supports Node and OpenClaw's Bun runtime. With empty params it requests
five seconds of sampling at a 10 ms interval. It opens no debugger port and sends
no process signal. A disconnected caller or Gateway
shutdown cancels the capture and runs profiler cleanup. Overlapping requests fail
instead of queuing. Profiles are not included in diagnostics exports.

Small inline results contain `profile` in V8 CPU-profile format, `requestedDurationMs`,
`actualDurationMs`, `startBlockedMs`, `samplingIntervalMicros`, `redactedNodeCount`, and
`sampleLossCount: null` because the native profilers do not expose an explicit lost-sample count.
Node samples V8; Bun samples JavaScriptCore and returns the same profile format.
Single profiles exceeding 1 MiB, 16,384 nodes, or 65,536 samples use the same file
response as batches, including two window boundaries, instead of losing the full
timeline to a summary or refusal. File responses retain the capture measurements
listed above. Files have owner-only permissions and share heap snapshots' manual
retention: successful files remain until deleted after analysis. Failed captures
remove partial files when possible; `cleanupFailed` reports cleanup failures.
Code locations inside the OpenClaw package use `openclaw:` paths;
Node builtin locations use `node:` paths. External paths, eval labels, and other
unrecognized names are redacted. Bounded code-symbol names at recognized locations
are retained; their syntax does not prove that a computed name is public. Review
the profile before sharing it. Full profiles retain graph edges, native signed script IDs, and sample order. V8 can
emit samples out of timestamp order, so signed time deltas are preserved for profile
viewers to reconstruct timestamps and order samples.

`actualDurationMs` uses a monotonic clock from requesting profiler startup until
profiler stop completes. It includes `startBlockedMs` and asynchronous startup and
stop overhead. Native `profile.startTime` and `profile.endTime` remain unchanged
and can describe a shorter sampling interval.

当事件循环被阻塞时，采样可能会超出请求的时间间隔。响应限制不会限制该延迟期间运行时的内部分配。配置文件示例描述了此隔离，而不是所有进程线程，并且不是精确的每个函数 CPU 统计。

在 Node 上，CPU 捕获与网关的失速飞行记录器共享本机分析器。当该记录器在 Node 26 上处于活动状态时，启动操作符捕获将重用其代码图，而无需再次扫描堆。如果没有本机配置文件已处于活动状态，则启动 CPU 配置文件会同步扫描 V8 的堆以构建代码映射。在大型网关上，这可能会阻塞主事件循环数秒（在 3 GB 堆中观察到大约 3.5 秒）。 Bun 使用其检查分析器。保持检查器域启用或从工作人员发送请求并不能避免 V8 的主隔离扫描。 `startBlockedMs` 使用单调时钟测量同步启动调用，不包括承诺等待、设置、采样时间，并且 stop/cleanup. 在分析单个捕获时使用它来归因捕获引起的停顿；它不能从聚合事件循环最大值或百分位数中减去。测量报告成本；它不会阻止或中断本机停顿。

For a full `profile` result, a source checkout can attribute native self samples
to their nearest JavaScript parent with:

```bash
node scripts/diagnostic-cpu-native-parents.mts cpu-1.json cpu-2.json
```

This analyzer requires a full profile. For a truncated result, inspect its
`summary` rows directly: each `stack` starts at the sampled function and continues
through its nearest callers, with `sampleCount` recording how often it was sampled.

该脚本接受保存的 RPC 结果或原始 V8 配置文件，并打印每次捕获的前 20 个父级。为所有父行添加 `--json`。百分比使用经过的配置文件时间，包括空闲和垃圾收集，而不是活动 CPU 时间。签名的样本增量保持不变。对于 RPC 结果，它在诊断分析器的检查器启动调用下单独报告第一个本机样本，并显示排除该样本及其持续时间的工作负载百分比。这可以防止大型分析器启动样本被误认为是稳定的应用程序工作；它不会删除实际的停顿或更改保存的配置文件。原始配置文件缺少 `startBlockedMs` 元数据，并保留工作负载百分比中的每个样本。

这RPC拒绝已知的活动检查器侦听器、分析标志、覆盖范围收集或任何活动Node追踪，包括非CPU类别。在请求配置文件之前停止跟踪，并且在捕获期间不要启用它：V8可以在此之前将原始配置文件块发送到现有的跟踪编写器RPC净化结果。在Bun这RPC也拒绝非空`BUN_INSPECT` or `BUN_INSPECT_CONNECT_TO`设置，可以激活调试而不会出现在`inspector.url()`。这RPC无法发现任意第三方进程内检查员会话；不要将其与其他调试器、分析器、跟踪器或覆盖范围所有者一起运行。不可用的响应会列出原因以及清理是否失败。如果清理工作仍不确定，则拒绝进一步捕获；这RPC永远不会自动重新启动网关。

## <a id="full-heap-snapshot"></a> 完整堆快照

使用 `operator.admin` 的操作员可以显式捕获网关的主 JavaScript 隔离，包括在请求之前分配的对象：

```bash
openclaw gateway call diagnostics.heapSnapshot --params '{"reason":"retention baseline"}' --timeout 180000 --json
```

RPC 支持 Node 和 OpenClaw 的 Bun 运行时，并写入 V8- 兼容快照 JSON。它仅接受可选的 `reason`（最多 256 个字符），记录在捕获前的警告中。不需要配置开关。它使用仅限所有者的文件权限写入 `<state>/diagnostics/heap-<timestamp>.heapsnapshot`，并返回 `path`、`sizeBytes`、`heapUsedBefore`、`heapUsedAfter`（字节）和 `elapsedMs`（本机捕获挂起时间）。快照内容绝不会通过 WebSocket 传输或进入诊断导出。工人隔离被排除在外。

**Take snapshots in a quiet window.** A 3 GB heap snapshot can block the main
thread for tens of seconds. V8 may need roughly twice the heap's memory while
capturing; sufficient memory and disk headroom remain the operator's responsibility.
The RPC refuses heaps above 6 GiB, overlapping CPU/heap captures, and another snapshot within
60 seconds of a native attempt finishing. It also shares the profiling RPCs' refusal
of known debuggers, profiling flags, coverage, and active Node tracing. These admission guards do not impose a
hard duration, output-size, or memory limit: synchronous `writeHeapSnapshot()`
cannot be interrupted by a timeout, disconnection, or shutdown once started.
A client timeout does not mean capture stopped; inspect the host directory before
retrying. On Node, the diagnostic owner disables the heap profiler and disconnects
its inspector session after capture. This releases V8's object-ID map and
object-move tracking, so later garbage collections do not keep paying snapshot
tracking costs. Bun uses the native snapshot API without opening a heap-sampling
inspector session.
Failed captures remove partial files when possible; `cleanupFailed`
reports whether profiler cleanup or file removal failed.

快照为 **unredacted**，可以包含凭据、提示和私人消息。将它们保留在主机上，单独检查任何传输，并在分析后手动删除它们。成功的快照将保留直至删除；没有自动快照收集或保留作业。

RPC 快照会在每次捕获后重置对象 ID。将独立 RPC 快照与独立对象 ID 空间进行比较：

```bash
node scripts/heap-snapshot-diff.mjs before.heapsnapshot after.heapsnapshot --independent-ids
```

此模式按 constructor/class 比较保留字节，并分别报告每个快照的最大保留对象及其路径。对象 ID 属于一个快照：相同的 ID 并不能证明对象在两次捕获之间仍然存在。对于 `--json`、`before` 和 `after` 各包含自己的 `dominators` 和 `retainers`； `classes` 包含跨快照总计。

对于在隔离分析过程中从同一连续连接的调试器进行的两次捕获，请省略 `--independent-ids`。这保留了对象 ID 匹配并报告各个支配者的更改。支配者是所有强根路径都经过的对象。此比较需要同一分离株的对象 ID 图在捕获之间保持活动状态。

该工具流输入并需要与对象图成比例的内存；在具有足够内存的分析主机上运行大型比较。弱边和快捷边被排除在外。类总计对同一类的嵌套实例进行一次计数；不同类别的总数可能会重叠。使用 Chrome DevTools 进行交互式保留路径和 V8- 特定的 weak/ephemeron 语义；该脚本是强边图摘要。将输出视为敏感：它包含未编辑的堆名称。

使用 `--top 40 --max-depth 60` 调整报告对象的数量和路径深度。 `--node <id>` 在任一模式下都会在后续快照中选择特定对象。最短的根路径表明可达性；单独的支配链标识该图中的独占保留。

从构建的源签出中，隔离的合成工作负载可以收集一对独立的 RPC 快照，而无需连接到现有网关：

```bash
node --import ./scripts/tsx.mjs scripts/gateway-heap-rig.mjs \
  --root ../heap-rig/baseline --minutes 180 --snapshot-minutes 60,180 \
  --rpc-interval-ms 440 --turn-interval-ms 5000
```

Run this on a dedicated host with enough memory for snapshots. It starts the
dist Gateway and local mock model servers on loopback ports 41673–41675,
seeds 2,000 sessions with 32 KiB histories across two agents, and drives ten
reconnecting Control UI WebSocket clients. The workload polls session, history,
model, and cron APIs and sends mock `chat.send` turns with 8 KiB replies, Code
Mode calls, subagents, uploaded artifact previews, and manually triggered cron
jobs. Terminal receipts, persisted replies, artifact previews, and cron history
must match the synthetic fixtures. A synthetic catalog plugin exercises Gateway
projection and publication ownership; it does not emulate a native provider's
caches or remote-node transport.

八个文本会话保留对话历史记录。工具会话通过 32 个槽轮换，存档群组最多保留 64 个流失会话。生命周期突变使用观察到的会话 ID。证据记录了这些人口和轮次计数，因此可以将故意的历史增长与泄露的状态区分开来。快照等待承认的轮次和 RPC 来解决并保持相同的客户端连接以进行两次捕获。

根必须是新的。每个合成工作区都有自己的空 Git 存储库，使 Git 基线发现远离设备的实时 SQLite 文件。状态、日志、十秒样本、十分钟堆最小值和快照保留在根目录下。该设备记录成功的 RPC 计数，并在完成、中断或失败的工作负载检查时停止其子项。证据仍有待分析。

使用与另一个 Node 二进制文件相同的脚本和设置来进行运行时控制；为每次运行选择另一个根和三端口模块。原始样本包括分配流失；比较快照 `heapUsedAfter` 锚点的 GC 后的增长。分析装备的 RPC 快照对时使用 `--independent-ids`。

## <a id="sampling-heap-profile"></a> 采样堆概要文件

使用 `operator.admin` 的操作员可以对网关的主 JavaScript 隔离中的分配进行采样，而无需拍摄整个堆快照：

```bash
openclaw gateway call diagnostics.heapProfile --params '{}' --timeout 30000 --json
openclaw gateway call diagnostics.heapProfile --params '{"durationMs":10000,"samplingIntervalBytes":32768}' --timeout 45000 --json
openclaw gateway call diagnostics.heapProfile --params '{"includeCollected":true}' --timeout 30000 --json
```

RPC 支持 Node 和 OpenClaw 的 Bun 运行时。默认为 5 秒，平均采样间隔为 32 KiB。 `durationMs` 和 `samplingIntervalBytes` 必须是正整数。如果两个收集标志都为 false，则持续时间上限为 15 分钟（900,000 毫秒）。启用任一收集标志都会将持续时间上限保持在 30 秒；低于 4 KiB 的间隔被钳位到 4 KiB。较小的间隔会以更高的 CPU 和内存成本收集更多样本。选择比请求的捕获更长的 CLI 超时。关键内存警告指向此 RPC；压力永远不会自动开始捕获。

The response reports `requestedDurationMs`, `effectiveDurationMs` (the clamped
sampling window), and `actualDurationMs`. `durationLimitReason` is
`"collected-samples"` when the 30-second cap shortened the request,
`"maximum-duration"` when the 15-minute cap shortened it, and `null` otherwise.
The collected-sample cap limits profiler memory growth; sampled allocation bytes
do not end a capture early. Actual duration includes native start and stop work
and can exceed the effective window when the event loop is busy. Setup, cleanup,
and sanitization can add further RPC latency.

`includeCollected: true` 启用两个收集对象标志。显式的 per-GC 标志会覆盖简写。可选布尔值 `includeObjectsCollectedByMajorGC` 和 `includeObjectsCollectedByMinorGC` 均默认为 `false`。使两者都能够保留在窗口期间收集的对象样本和属性瞬态分配搅动。保留收集的样本可能会增加探查器内存使用量。

对于保留归因，请将两个收集标志保留为 false（默认值）并使用较长的窗口和较粗的采样间隔：

```bash
openclaw gateway call diagnostics.heapProfile --json --timeout 930000 --params '{"durationMs":900000,"samplingIntervalBytes":262144}'
```

读取 `profile.head` 中每个节点的 `selfSize` 作为在窗口期间分配的估计字节 **，并且在 stop** 时仍然活动。这些是分配站点，不保留捕获之前分配的路径或对象。 930,000 ms CLI 超时允许超出请求的窗口 30 秒进行设置和清理；事件循环停顿可能需要更多时间。断开连接、权限撤销或网关关闭会取消采样并在清理后丢弃部分配置文件。

The result includes actual elapsed `durationMs` (an alias of `actualDurationMs`), `samplingIntervalBytes`,
`includeObjectsCollectedByMajorGC`, `includeObjectsCollectedByMinorGC`,
`heapUsedBefore`, `heapUsedAfter`, `rssBefore`, `rssAfter` (all memory values in
bytes), `redactedNodeCount`, `unattributedSampleCount`, `unattributedSampleBytes`,
and `truncated`. When present, `profile` contains the sanitized V8-format sampling tree
and samples. Each node's `selfSize` is the estimated allocation bytes at that call
site; sum its descendants for inclusive
bytes. Samples link to nodes by `nodeId`.

`heapSpacesBefore` 和 `heapSpacesAfter` 包含主隔离区的 `node:v8` 堆空间统计信息，其边界与内存读取相同：`space_name`、`space_used_size`、`space_size`、`space_available_size` 和 `physical_space_size` （大小以字节为单位）。按名称比较条目以查找 Node 上旧的、大型对象、代码或其他空间中的增长。 Bun 在 `old_space` 中报告其 JavaScriptCore 堆；其他 V8- 命名空间为零，而不是单独的 JavaScriptCore 区域。在 Node 上，[Prometheus 导出器 ](/gateway/prometheus) 还从现有的 30 秒诊断内存心跳中暴露 `openclaw_heap_space_bytes{space="<space_name>",stat="used|size|available|physical"}`，具有相同的空闲样本抑制，从不每次抓取。名称来自V8的有限空间集，包括未来V8版本添加的空格；在出口商现有的系列上限下，每个空间贡献四个仪表。

Heap and CPU profiles preserve safe function names for OpenClaw code under the
installation root, with URLs such as `openclaw:src/...`, `openclaw:dist/...`, and
`openclaw:packages/<name>/src/...` or `openclaw:packages/<name>/dist/...` for
workspace packages. Paths outside the installation root are not OpenClaw code.
Profiles label dependency frames as `[dep:<pkg>]` with URL
`node_modules/<pkg>`, including scoped packages and pnpm layouts. First-party
`@openclaw/*` packages retain safe function symbols, including private method
names such as `#prepare`; third-party symbols stay hidden. Versions, filenames,
and absolute paths stay hidden for all dependencies. URLs with query or fragment
markers remain redacted. Frames with script ID `0`,
an empty URL, and a negative line number use `[native]`, except for known V8
engine labels such as `(root)`, `(V8 API)`, `(GC)`, and `(PARSER)`. Preserving those
VM states distinguishes no-stack engine work without exposing private symbols.
The `[native]` bucket identifies missing JavaScript source
attribution, not a specific native allocator or external Buffer bytes. Other
unrecognized frames remain `[redacted]`; `redactedNodeCount` excludes dependency
and native labels (CPU nodes with hidden deoptimization reasons still count).

在调用站点已转换为返回的树之后，V8 可以对构建其自己的配置文件时进行的分配进行采样。没有匹配树节点的样本被省略并报告在 `unattributedSampleCount` 和 `unattributedSampleBytes` 中；原生树的大小保持不变。当省略此类引用或用大小限制的摘要替换树时，`truncated` 为真。

The complete result is capped at 1 MiB. When the tree and samples exceed that cap,
`truncated` is true and `summary` replaces `profile`. The same sanitized tree and
samples are also saved as a Chrome DevTools-loadable `.heapprofile` under
`<stateDir>/diagnostics/`; the response includes its `path` and `sizeBytes`.
The file preserves all attributed samples and native node sizes, even when their
rows do not fit in the inline summary. The existing omission of samples without a
matching node still applies. Files are capped at 64 MiB, created with owner-only
permissions, and retained until manually removed, like CPU profiles and heap
snapshots. Insufficient disk space, write failure, cancellation, or an over-cap
profile fails the capture; partial files are removed and cleanup failures are
reported. Copy the file from the Gateway host to load it in DevTools' Memory panel.

Summary entries combine
identical call stacks and retain up to 32 frames in leaf-first order. Repeated
recursive runs that fit those slots are collapsed, with `×N` on the last frame of
the repeated run. Longer stacks retain the allocating leaf, the nearest omitted
OpenClaw caller, and its outermost OpenClaw owner; `[...]` marks skipped frames.
Entries contain `selfBytes`, inclusive `totalBytes`, and `count` (the number of sampled allocations
at those sites, not an exact object count). Entries are ordered by `totalBytes`,
then `selfBytes`; lower-ranked entries are omitted to fit the cap. Inclusive totals
overlap across callers, so do not add them together. Start with large `selfBytes`
and inspect the stack to identify the allocating code.

采样比全堆快照便宜，但仍然是近似值。默认采样模式不包括捕获结束前收集的对象；启用两个收集标志以包含这些样本。这两种模式都不是每次分配的精确清单，也不包括捕获之前分配的对象。本机分配、外部缓冲区、其他隔离和其他进程线程没有属性，因此采样字节不需要解释完整的 RSS 更改。

堆和 CPU 捕获共享一个检查器所有者：重叠调用失败而不是排队。两者都使用上述相同的编辑、运行时冲突检查、取消和清理规则。没有打开侦听器，也没有写入文件。事件循环停顿可以延长捕获持续时间，并且响应上限不会限制运行时的内部采样内存。在共享之前查看保留的代码符号名称。

## <a id="useful-options"></a> 有用的选项

```bash
openclaw gateway diagnostics export \
  --output openclaw-diagnostics.zip \
  --log-lines 5000 \
  --log-bytes 1000000
```

| 标志                    | 默认值                                                                       | 描述                                        |
| ----------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------- |
| `--output <path>`       | `$OPENCLAW_STATE_DIR/logs/support/openclaw-diagnostics-<timestamp>-<pid>.zip` | 写入到指定的 zip 路径（或目录）。       |
| `--log-lines <count>`   | `5000`                                                                        | 要包含的最大清理日志行数。            |
| `--log-bytes <bytes>`   | `1000000`                                                                     | 要检查的最大日志字节数。                      |
| `--url <url>`           | -                                                                             | 用于 status/health 快照的网关 WebSocket URL。 |
| `--token <token>`       | -                                                                             | status/health 快照的网关令牌。         |
| `--password <password>` | -                                                                             | status/health 快照的网关密码。      |
| `--timeout <ms>`        | `3000`                                                                        | Status/health 快照超时。                    |
| `--no-stability-bundle` | 关闭                                                                           | 跳过持久稳定性包查找。            |
| `--json`                | 关闭                                                                           | 输出可供机器读取的导出元数据。            |

## <a id="disable-diagnostics"></a> 禁用诊断

诊断默认启用。要禁用稳定性记录器和诊断事件收集：

```json5
{
  diagnostics: {
    enabled: false,
  },
}
```

禁用诊断会减少 bug 报告的详细程度；它不会影响正常的 Gateway 日志记录。

Memory pressure warnings start at 80% of a measured limit; critical pressure starts
at 90%. The main thread's V8 `heap_size_limit` is the primary signal
(`heap_threshold`). Each fresh worker sample is compared with that worker's own V8
limit (`worker_heap_threshold`), including process-wide heap flag overrides. RSS
includes every worker and native allocation, so `rss_threshold` uses the smaller of
physical RAM and the process/cgroup memory constraint, independently of V8 heap
limits. On Node/Linux with a positive process constraint below physical RAM,
`process_memory_threshold` also checks the remaining constrained allowance using
`process.availableMemory()`. Its `usedBytes` is the constraint minus that remaining
allowance, not process RSS: cgroup charges can exhaust headroom before RSS reaches
the same 80%/90% thresholds. This signal follows heap and RSS priority within each
severity. Unknown limits are omitted; Bun's compatibility heap metadata is not
treated as a V8 limit. RSS growth alone does not indicate pressure.

警告和严重日志行以及诊断事件保留测量的 `usedBytes`、`limitBytes` 和 `thresholdBytes`；工人压力也标识为`workerThreadId`。检测器不执行文件系统扫描、强制主线程 GC 或 OOM 之前的快照。 `openclaw_memory_bytes` 保持不变。

当持久数据库工作线程自上次空闲收集以来使用的堆已增长 32 MiB 时，会在完成操作后收集垃圾。这使用了运行时的本地检查器集合支持；将方法报告为不可用的运行时会跳过空闲收集。在Node、SQLite上，历史记录、成绩单和回收工人请求512个MiB V8老年代限制；显式进程范围的 `--max-old-space-size` 会覆盖 Node 的工作线程资源限制。这些限制不包括本机分配或传输的缓冲区。内存诊断通过脚本和线程 ID 报告每个采样的直接工作线程，包括其堆、测量的堆限制和外部内存。任务工作人员还从其隔离内部发布 ArrayBuffer 字节； ArrayBuffers 已包含在外部存储器中，因此请勿将这些值相加。其他直接工作人员使用本机堆统计信息并使 ArrayBuffer 字节不可用。嵌套工人不在父注册表的覆盖范围内。

Worker script labels come from the runtime entrypoint manifest. Source and sealed
entrypoints use their canonical built names; unknown dependency workers and eval
sources remain `other`. Knowledge registry and storage workers participate in the
same census, labeled `registry-worker.js` and `storage-worker.js`.

The prepared-model catalog worker also reports `workerHeaps[].retainedData`: bounded, size-only
censuses with fixed structure labels, entry counts, approximate bytes, and
aggregate generation, provider, and account counts where applicable. They never
include catalog contents, object keys, provider or account identities, or secrets.
The census uses the existing worker-memory sampling channel; it does not take a
heap snapshot. Unchanged immutable metadata and remote catalog publications reuse their
size estimates; replacing, adding, or removing a publication refreshes its census on
the next worker sample. Mutable data is measured on each sample.
Byte counts estimate owner-held data, not V8 retained size; shared
objects are counted once within each structure, and structures can overlap.
`stringBytes` estimates string payload bytes, while `objects` counts traversed
objects. Coverage includes the named structures, not module runtime or closure roots.
`truncated: true` means the estimator reached its work bound or skipped opaque
values (proxies, accessors, or custom instances), so that estimate is partial.
Only plain records and arrays are traversed; plugin iterators and accessors never run. Native-only fallback samples omit the census until the worker responds.
`catalog-static` counts retained provider records without reading plugin-owned model arrays.
`catalog-source` covers shared cached provider payloads, which may already be
normalized. `catalog-request` rows count pending cache loads and active worker
tasks separately. Pending loads have zero-byte estimates because their state is
opaque; active task inputs are measured.
Read the latest sampled census through the existing diagnostics CLI:

```bash
openclaw gateway stability --type diagnostic.memory.sample --limit 1 --json
```

`workerHeapSampledCount` 和 `workerArrayBuffersSampledCount` 显示针对 `workerCount` 的覆盖范围。对于直接工人，`workerMemoryCoverage` 是 `complete`、`partial` 或 `unavailable`。在第一个样本之前或样本过期之后，丢失的字节将被忽略，而不是报告为零； `workerMemoryMissing` 识别待处理、过时或不可用的工作线程。样品在 60 秒后过期。采样永远不会等待忙碌的工作人员，并且每次传输最多保留一个未完成的请求。如果工作线程无法处理端口消息，本机 V8 中断仍会刷新其堆和外部计数器；在工作人员做出响应之前，ArrayBuffer 覆盖范围将保持不可用。内存压力警告包括这些计数器和外部内存限制警告； Node 不为 external/native 分配提供工作人员限制。

`postgresBridgeCount` separately counts live PostgreSQL bridge isolates, including
bridges inside registered worker parents. The count updates when a bridge exits,
without waiting for a heap sample, and drops the parent's bridges when that parent
exits. It includes direct bridges already present in `workerCount`; do not add the
two counts together. Worker heap totals and coverage still describe the registered
workers, so this count does not imply heap coverage for nested bridges.

Linux samples add anonymous-page counters asynchronously. Worker sample ages
include that delay; coverage and heap counters describe acquisition. These fields
are not an atomic process snapshot.

Critical memory pressure retires idle workers through their existing cleanup owners,
including when diagnostic event collection is disabled. On constrained Node/Linux
hosts, process memory usage at 80% of the limit also triggers retirement without
changing diagnostic severity. Other warnings do not retire workers.
Retirement requests are asynchronous, skip active work, and keep native
close/checkpoint operations off the main thread. Active operations keep their
custody and the usual 30-minute database retention window resumes after use.
No stored data, database schema, or update procedure changes.

Transcript history and search lanes retain one warm reader for up to five idle
minutes. Other transcript lanes retire after 90 idle seconds to span minute-spaced
bursts, keeping their independent request ordering and growing again on demand. Whole-lane idle cleanup
uses the existing rotation path, so its retirement reason is `rotation`.

When a task pool recreates an idle-retired Worker within five minutes, it keeps
one replacement warm for five minutes of inactivity. Other slots retain their
normal idle timeout. Git content and workspace-computation pools instead keep their
most recently used idle worker warm after their first task. Git metadata, summary,
worktree preparation, and maintenance pools keep their existing expiry because they
retain repository observations. All surplus Git workers keep their existing timeout.
Node Code Mode keeps one compatible completed worker warm for each host,
runtime entry, and heap limit within its eight-worker warm-cache budget; surplus
workers expire after 30 seconds. Neither owner starts workers before use.
Critical memory pressure can evict these warm floors, and normal health,
rotation, drain, and shutdown cleanup still retires them.
Code Mode relies on V8's normal garbage collection rather than inspector
collection at idle task boundaries. Other warm task workers still collect released payloads in place; critical
pressure, cancellation, rotation, and shutdown retain their existing cleanup
paths. No configuration setting is needed.

## <a id="garbage-collection-metrics"></a> 垃圾收集指标

The [GC histogram](/gateway/prometheus#garbage-collection-duration) separates minor
scavenges, major mark/sweep/compact collections, incremental work, and weak-reference
processing. Counts and elapsed durations are grouped by main thread or bounded
worker script kind, without per-GC log lines. Instrumented workers use their
existing memory telemetry port and observe GC only while an exporter is interested.
One native `GCProfiler` per isolate supplies batches on a one-second timer on both
main and worker threads, shared with the Code Mode thrash guard. Worker drains no
longer restart Node's native profiler every 100 milliseconds. Orderly retirement
explicitly flushes pending collections without waiting for the timer. It does not schedule JavaScript after each GC:
per-collection `PerformanceObserver` delivery can keep an idle worker collecting.
Native counts and durations remain exact; callback flags are unavailable, so the
`reason` label is `other`.
Worker GC batches ride the next heap sample (normally every 30 seconds), with a
flush after 256 pending samples or on orderly worker shutdown. Individual collection counts and durations
are preserved; worker histogram updates can lag by one sampling interval.
Workers without that port are not covered; a missing series does not mean zero GC.

Node 代码模式还会在至少 10 秒的观察窗口内每分钟超过 600 个主要收集时发出警告，每个工作人员每分钟最多一次。 `Code Mode worker GC storm` 记录可重用指标 `workerSlot`、本机 `workerThreadId`、池 `workerId`、当前代码模式 `runId`、16 个字符 SHA-256 `sessionKeyHash`、生命周期 `cellCount`、 `activeCellCount`，以及不同的待决 `bridgeMethods`。停放的单元格保留归属；完成的细胞将其清除。空闲警告没有当前运行。超过 64 个工作线程指标界限的槽位将被忽略。该记录包括窗口计数和持续时间以及隔离本地 `heapUsed`、`heapTotal`、`external`、`arrayBuffers` 和 `heapSizeLimitBytes`。 ArrayBuffers 包含在外部存储器中。这些警告使用现有的内存端口，不需要导出器；它们不包含来宾来源、参数或结果。归因描述了采样器交付批次时处于活动状态的单元格，而不是证明该单元格导致了窗口中的每次收集。当同步来宾执行阻止其事件循环时，采样器无法报告。

第一个风暴在受影响的工作线程中启动五秒分配和 CPU 捕获，每个工作线程每小时最多一次（失败的尝试也会消耗一小时）。堆采样使用 256 KiB 间隔，并包括主要和次要 GC 收集的对象，因此短期分配流失仍然可见。 CPU 采样在同一窗口内使用 10 ms 间隔。 CPU 和分配分析仅在风暴之后启动；定期 GC 采样保持活动状态。主动跟踪、调试或分析可能会导致捕获不可用。

网关将清理后的结果写入 `<state>/diagnostics/code-mode-gc-*`，如 `.heapprofile.json` 和 `.cpuprofile.json`。完成警告列出`profileFiles`；故障报告 `captureStatus: "unavailable"` 和已修复的 `captureReason`。文件包含采样的堆栈、计数器和计时，而不是来宾源、参数、结果或堆对象。 Unknown/guest 框架名称和 URL 使用分析 RPC 策略进行编辑。每个结果限制为 1 MiB；网关在全球范围内最多保留 20 个风暴剖面文件，仅具有所有者权限。其他诊断工件未受影响。这些文件不会自动包含在支持导出中。现有的分析 RPC 仍然以主要隔离为目标。如果同步来宾工作阻塞了工作线程的事件循环，捕获持续时间可能会超过五秒；退休工人可以中断捕获。

## Outbound WebSocket event traffic

The [Prometheus exporter](/gateway/prometheus) records
`openclaw_gateway_ws_events_total{event}` and
`openclaw_gateway_ws_event_bytes_total{event}` for outbound event frames accepted
by the WebSocket sender. Each receiving socket contributes one frame and its full
encoded JSON size, so fan-out is visible. Bytes are UTF-8 payload bytes before
WebSocket framing or compression; acceptance does not prove delivery to the client.
`openclaw_gateway_ws_event_wire_bytes_total{event}` records payload bytes handed
to the socket after the codec: deflated bytes when compressed, raw bytes otherwise.
It excludes WebSocket, TLS, and TCP headers. Compression completion can report
these bytes after the corresponding raw-frame observation. Direct local delivery
contributes its raw payload size.
`openclaw_gateway_ws_event_frame_bytes{event,le}` counts accepted raw frames in
cumulative byte-size buckets: `256`, `512`, `1024`, `2048`, `4096`, `8192`,
`16384`, `65536`, and `+Inf`. Each frame contributes to every matching upper
bound, so the buckets support p50/p90 estimates with `histogram_quantile`.
The event label contains only known protocol names, with `other` for unknown
names. Payload content and session, user, and connection identifiers are excluded.
The sender batches observations by event name within one event-loop turn,
preserving the per-socket frame and byte totals without exporting every send
as a separate diagnostic event. Counters are reused across turns; diagnostic
snapshots and cumulative bucket objects are created only at flush. Disabled
diagnostics or no interested internal listener skips all per-frame accounting.
`openclaw_gateway_ws_operator_connections` reports the current authenticated
operator socket count without labels, updating on connect/disconnect and every
30 seconds to refresh late-starting exporters or recover dropped snapshots.
OpenTelemetry exports the corresponding
`openclaw.gateway.ws.events`, `openclaw.gateway.ws.event_bytes`,
`openclaw.gateway.ws.event_wire_bytes`, `openclaw.gateway.ws.event_frame_bytes`, and
`openclaw.gateway.ws.operator_connections` metrics.

`openclaw_gateway_ws_presence_frames_total{mode}` and
`openclaw_gateway_ws_presence_bytes_total{mode}` split presence traffic into
`delta`, `reset` (full snapshots for capable clients), and `legacy` (full frames
without delta negotiation). OpenTelemetry exports
`openclaw.gateway.ws.presence_frames` and `openclaw.gateway.ws.presence_bytes`
with the `openclaw.gateway.ws.mode` attribute. Counts and bytes use the same
per-socket send acceptance and batching as the aggregate counters.

`openclaw_gateway_ws_session_event_frames_total{event,reason,delivery}` and
`openclaw_gateway_ws_session_event_bytes_total{event,reason,delivery}` add session
traffic attribution. OpenTelemetry exports
`openclaw.gateway.ws.session_event_frames` and
`openclaw.gateway.ws.session_event_bytes` with `openclaw.gateway.ws.event`,
`openclaw.gateway.ws.reason`, and `openclaw.gateway.ws.delivery` attributes.

The session counters use `event`, `reason`, and `delivery`. `event` is only
`sessions.changed` or `session.message`. For `sessions.changed`, `reason` is the
producer's reason (or lifecycle phase when no reason is present):
`abort`, `activity-summary`, `agent.input.settled`, `agent.run.started`,
`archive`, `board`, `branch-switch`, `chat.dispatch-error`, `chat.title`,
`cleanup`, `compact`, `create`, `cron-continuation`, `delete`, `dispatch`,
`fork`, `github-publication`, `goal`, `groups`, `involvement`, `move`, `new`,
`owner`, `participants`, `patch`, `placement`, `plugin-patch`, `progress-card-reset`,
`project`, `reclaim`, `recovery`, `reset`, `rewind`, `run-capacity`, `send`,
`sharing`, `steer`, `subagent-status`, `swarm-note`, `title`, `unarchive`,
`update`, `updated`, `worker-disk-space`, and `worker-runtime-install`.
Lifecycle phases are `start`, `model`, `end`, `error`, and `message`.
For `session.message`, `reason` is the message role: `user`, `assistant`, `system`,
`developer`, `tool`, or `toolResult`; an absent role uses `message`.
Unknown reasons, phases, and roles use `other`.
`delivery="subscribed"` means the recipient holds an exact
`sessions.messages.subscribe` subscription for that session, including its
producer-resolved alias; all other recipients use `delivery="roster"`.
This describes subscription membership, not whether a tab is visible or a peer
acknowledged receipt. Keyless roster invalidations use `roster`.
The counters reuse the existing encoded byte length without serializing again,
and batch by label set within the same event-loop turn. No message content,
IDs, or session keys enter the labels. Existing event counter labels stay unchanged.

## <a id="rpc-response-size-and-heap-changes"></a> RPC 响应大小和堆更改

[Prometheus 导出器](/gateway/prometheus) 记录 WebSocket 发送方接受的每个编码的 JSON 响应帧的 `openclaw_gateway_rpc_response_bytes`（UTF-8 字节，不包括传输 framing/compression），具有从 1 开始的 2 次方存储桶KiB 至 64 MiB。慢响应日志行包括同一帧的`bytes=`；它始终意味着编码的响应字节，而不是堆分配或独占窗口样本。

For `sessions.list`, response journal lines and `slow session list` records also
include `source`, `rowMode` (`compact` or `full`), `limit`, `offset`, and
`filterKind`. The caller source is a bounded Control UI tag or `unspecified`;
filter kinds contain parameter names, never search text, identities, or paths.
The optimized WebSocket journal also records fast `sessions.list` responses of
at least 200 KiB. `openclaw_sessions_list_requests_total` counts requests by
`client_kind`, `source`, `caller_source`, `row_mode`, and `filter`;
`openclaw_sessions_list_response_bytes_total` attributes successful response
bytes to the same dimensions plus `rows_outcome` (`unchanged`, `delta`,
`full-no-base`, `full-with-base`, or `not-sidebar`). Sidebar replies and other
row modes that opt into conditional replies use `full-no-base` when the request
omits `ifRowsRevision` or sends an empty initial token; `full-with-base` covers
stale or evicted bases and the rare case where every row changed. Attribution
uses the request and existing response fields without changing the protocol payload.
`not-sidebar` covers non-sidebar calls that omit the conditional parameter.

`openclaw_sessions_list_baseline_retirements_total{cause}` counts one event per
view-cache clear or eviction that retires conditional rows or history, not rows or
views removed. Selection-only views and non-sidebar views without conditional
reads do not count; an empty conditional row list is still a baseline. Its bounded
causes are `projection-revision`, `config`, `identity`, `selection-reset`,
`view-evicted`, and `history-evicted`. Views are evicted in least-recently-used
order at 512 cache slots or 32 MiB estimated retention per projection; each view
retains at most 32 prior row generations. Under byte pressure, older generations
are retired before whole views, preserving each view's newest comparison baseline
where the budget permits. Retention gauges report the coalesced state after these
retirements, so samples can remain below the cap while evictions occur.
For invalidations observed together on a read, config wins over identity, then
projection revision; selection resets count where they clear the cache.

`openclaw_sessions_list_base_misses_total{reason}` separates successful
`full-with-base` conditional replies into `unknown-base` (no eligible base in history)
and `all-rows-changed` (base found, delta not smaller, including an empty list).
Unknown bases can follow a restart, eviction, or a non-delta revision token;
correlate them with retirement counters and `openclaw_gateway_build_info` rather
than treating every miss as a restart. The reason is carried out-of-band through
shared responses, without adding wire fields or inspecting rows again. Both
counters use the existing bounded asynchronous diagnostics path. OpenTelemetry
names are `openclaw.sessions.list.baseline_retirements` and
`openclaw.sessions.list.base_misses`, with the same labels.

`openclaw_session_projection_rows_retained_entries` counts the actual resident
entries in the Gateway's session-row projection maps. This inventory supports
session selection, sharing, and display; it is separate from connection event
baselines and diagnostic session activity states. `openclaw_session_projection_owners`
counts live projection owners. Both gauges have no labels or session identities.

`openclaw_session_projection_rows_retained_bytes` estimates plain data reachable
from those rows, deduplicating shared objects within each projection. Entry counts
follow existing memory samples (normally every 30 seconds during diagnostic
activity). Byte and truncation estimates refresh on the first sample and at most
once every five minutes afterward, with a fixed 100,000-visit and 64-depth budget
per projection; between refreshes they retain the last estimate. The estimator
never serializes contents, invokes getters, reads SQLite, or walks data on writes
or Prometheus scrapes. `openclaw_session_projection_rows_estimate_truncated`
counts owners whose estimate hit that budget or unsupported data; a nonzero value
means the byte estimate covers only part of the graph. Even an untruncated estimate
excludes closure captures and native storage and is not V8 retained-size attribution.
Use exact entry counts to distinguish inventory growth from increasing bytes per
row; use heap snapshots to attribute references hidden inside closures.

Owners unregister on disposal and subtract their last sample, returning these
gauges to zero when the last projection closes. OpenTelemetry uses the same names
with the `openclaw.` prefix in place of `openclaw_`. The diagnostic event is
`sessions.projection.retention`, carrying only aggregate numeric fields.

`openclaw_session_event_rows_retained_entries` and
`openclaw_session_event_rows_retained_bytes` report aggregate count and estimated
memory for the field-hash vectors retained by session-event connections. Both
gauges have no labels and return to zero when the last retained connection state
is cleared. OpenTelemetry names are `openclaw.session_event_rows_retained_entries`
and `openclaw.session_event_rows_retained_bytes`. Charges cover vectors and their
identities; they do not retain or charge copies of the presented session rows.

`openclaw_session_event_rows_reset_total{cause}` counts retained wire baselines
retired, including each baseline in a connection-wide reset. Its bounded causes
are `close`, `delivery-lost`, `generation`, `evicted`, and `projection`. Empty
resets do not increment it. Ordinary session-fact changes and list reads invalidate
ancestor certification without retiring wire baselines, so they do not increment
this counter. The OpenTelemetry name is `openclaw.session_event_rows_reset`, with
the same `cause` label. Like the retention gauges, it uses the existing bounded
asynchronous diagnostics path and records no session or connection identifiers.

`openclaw_chat_history_requests_total` and
`openclaw_chat_history_response_bytes_total` attribute successful `chat.history`
responses by `client_kind`, `source`, `shape`, `limit_bucket`, and `outcome`.
Shapes distinguish receipt recovery, pending-input paging, older pages, cursor
reads, message-anchored windows, and tail reads; outcomes are `delta`, `reset`, or
`page`. Both byte counters
reuse the encoded frame size above without serializing again or inspecting rows.
Only bounded labels are recorded, never parameter values, identifiers, or text.
See [Prometheus metrics](/gateway/prometheus) for bucket and precedence rules.

`openclaw_gateway_rpc_handler_heap_delta_bytes` 在处理程序执行前后立即对主线程 `process.memoryUsage().heapUsed` 进行采样。仅当该处理程序是其整个生命周期（包括等待）中唯一活动的 RPC 处理程序时，才会发出样本。即使其他处理程序先完成，任何重叠都会丢弃整个样本。普通、专用工作连接和进程内 RPC 处理程序共享此边界。准入、排队、拒绝的请求和工作线程堆被排除在外。

`openclaw_gateway_rpc_handler_heap_delta_exclusive_total{method}` 对采样的处理程序进行计数。用同样的方法将其增加量与`openclaw_gateway_rpc_handler_seconds_count`进行比较，看看覆盖率。重叠处理程序不提供堆样本，而不是零；持续并发可能会导致方法没有样本。采样的子集有利于短处理程序和安静期。

这些是经过签名的堆更改，而不是每个处理程序的分配总数。后台工作、响应编码和 GC 仍然影响独占窗口。 GC 通知是异步的，因此样本未经过 GC- 过滤并且可能为负数。使用桶计数或分位数；签名的 `_sum` 可以减少，因此该总和上的 `rate()` 无效。不要通过各种方法求和来估计分配吞吐量。两个直方图都使用注册的方法标签和现有的导出器上限，无需新配置；禁用或不感兴趣的诊断会跳过堆采样。

## <a id="related"></a> 相关内容

- [健康检查](/gateway/health)
- [网关 CLI](/cli/gateway#gateway-diagnostics-export)
- [网关协议](/gateway/protocol/rpc-methods#rpc-method-families)
- [日志](/logging)
- [OpenTelemetry 导出](/gateway/opentelemetry) - 用于将诊断流式传输到收集器的独立流程
- [Codex harness运行时](/plugins/codex-harness-runtime) - Codex harness的运行时边界、权限和诊断
- [Diagnostics flags](/diagnostics/flags) - 为一个子系统打开额外日志记录而无需全局提升 `logging.level` 的命名标志
