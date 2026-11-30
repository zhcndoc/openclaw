---
doc-schema-version: 1
summary: "Gateway restart recovery for interrupted root executions and recorded yield waits"
read_when:
  - You want to know what happens to agent work when the Gateway restarts
  - A restart interrupted an agent, sub-agent, or background process
  - You are checking shutdown or post-update behavior
title: "重启恢复"
---

A graceful Gateway stop or restart records which sessions are working or waiting,
then aborts executing work promptly. This includes accepted turns still preparing
their runtime when shutdown begins. At the next startup, an interrupted root
execution gets one ordinary system input asking the agent to inspect current
state and continue. Recorded yield waits stay parked when their wake source
survives. A lost source settles a sub-agent with a visible failure; its registry
completion wakes the requester. A root with no remaining child settlement or
delivery receives the ordinary resume input to inspect and reconcile instead.
The transcript remains the agent's context; the Gateway does not reconstruct or
replay the old execution. For a captured interrupted turn, the shutdown marker
retains its original requester's bounded authentication source. Startup revalidates
that source and current session access before admitting the continuation; a shared
session's owner or another participant cannot replace it. A revoked or unavailable
source fails recovery rather than falling back to another person. Older markers
without a captured source keep the session-principal recovery policy.

Scheduled automation retains its cron owner, even when it runs in an ordinary
conversation. Shutdown does not turn an interrupted occurrence into an operator
resume request or an operator-authority failure notice. The cron scheduler owns
its retry and next-tick behavior. Accepted user work still keeps its resume path.

If the interrupted turn left a managed workspace pending, its recovery input waits
for the workspace owner to finish preparation before starting the turn. Setup
failures still produce the ordinary actionable error; pending setup alone does
not discard the resume input. Setup scripts require the recovered caller's current
administrator authority. The restart marker remains durable until the resumed
turn is admitted, so another restart during preparation can recover it again.

During graceful shutdown, interrupted embedded runs have a short abort-settle
budget (normally two seconds) to deliver their terminal partial reply before their
writers close. Already accepted transcript writes still drain. A provider that
ignores cancellation stops blocking the stream consumer after this grace, but
unsettled underlying work remains retained until it actually closes.

A supervisor can end resume at a boundary it chooses by setting
`OPENCLAW_GATEWAY_RESTART_RESUME_SCOPE` to an opaque token, for example one per
deployment. Shutdown records the token with each marker, and startup resumes only
markers recorded under the same token. When the supervisor stops work on purpose
and starts the next Gateway with a different token, the stopped work does not run
again: its marker is cleared, the session's queued input ends without running (its
sender sees that the Gateway restarted before it ran), and the startup summary
counts the session as `scope-changed`. When a token is set, a marker without one
counts as another scope's. Without the variable, every graceful restart resumes as
described above.

The token also covers work that has no shutdown marker. Each accepted run records
the token it started under. Startup compares the marker's token, or without a
marker the recorded one, before crash recovery of an orphaned run, a parked yield,
or a legacy upgrade cycle, and before it takes back custody of a child's
completion, which would wake the parent. Work from another token, or without a
token while one is set, is not resumed (the summary counts `scope-changed`) and
its child completions do not wake it. Queued input left by a crash replays only
when its session's token matches; otherwise it ends without running, as above,
including for a session that recorded no token. Recovered markers carry the
current token, so another restart under it still resumes them.

Upgrade: runs started before a build that records the token, or before the
supervisor first set one, carry no token. The first start with a token set
therefore does not crash-recover them, does not take back their child completion
custody, and ends their queued input.

The recovery input stays intact in the agent transcript but is hidden from the
Control UI chat feed, including queued, live, and reloaded history. The continued
answer remains visible as its own turn. This is not the separate update outcome
(`restart-sentinel`), which remains visible with any actionable failure guidance.

Control UI status summaries use source-owned copy, not recovery/workflow
instructions. Their complete summary (including its label) is one line of at most
64 characters; oversized summaries retain their details behind a disclosure.
This budget does not truncate agent prompts, ordinary messages, actionable update
outcomes, or the existing expandable context notices.

A crash or `SIGKILL` cannot write shutdown markers. Startup also recognizes the
existing persisted nonterminal run identity when it has no live execution owner
and its run started in a recorded, unrecovered Gateway crash lifetime. The existing
boot ledger supplies each lifetime's exact start and the next boot's start; session
update times and arbitrary freshness timeouts do not authorize recovery. A successfully
completed shutdown adds no crash interval; its own work uses shutdown markers. A forced
stop or incomplete shutdown also recovers unfinished runs from that predecessor, even
when other stores have markers.
Older orphaned runs are recorded as stopped for restart and are
not resumed. Missing boot history also prevents unmarked recovery. Files, external
actions, and tool effects may already have changed, so the agent checks them
before repeating work.

When an accepted queued input moves into the transcript for execution, the same
transaction records its nonterminal run identity. A crash between that append and
source adoption therefore uses root-session recovery, not queued-input replay.
Recovery rechecks current authority; if admission fails, it records a visible
failure in the conversation instead of silently dropping the turn.

Unmarked crash recovery has no requester source captured by graceful shutdown.
It follows the existing source-less session-principal policy; it does not
manufacture a captured running-root requester from queued-input provenance.

On upgrade from the retired restart-recovery subsystem (through 2026.10.9),
startup and `openclaw doctor --fix` also repair tombstoned root sessions, with or
without a recorded continuation. The repair backs up the original database,
clears obsolete execution claims, and warns with the session key. Pending final
delivery is retired with an unknown outcome rather than replayed under obsolete
sender authority; its original content remains in the backup. Existing transcript
content is unchanged. Eligible roots receive one ordinary resume input; manual
archives, provider review, and external harness ownership retain their normal gates.
Every retained fence and pending final must match the tombstone's recorded run or
generation before retirement. A different generation, missing ownership link, or
live execution leaves custody intact and prevents automatic resume of that row.
Doctor names the session and asks the operator to inspect its retained identities
and delivery outcome against the transcript before repairing custody. Legacy scalar
delivery fields can still be normalized without discarding the pending final, so
ordinary admission no longer depends on the retired tombstone gate.
For unmatched custody with no live execution owner, `openclaw doctor --fix` backs
up and retires the legacy recovery fields when the session is terminal or archived,
preserving its status, archive, current writer identities, and delivery notice
without resuming it or replaying a pending final; startup reports an aggregate
count per agent instead of repeating warnings for each such session.

After a clean shutdown, the Gateway waits for final cleanup and flushes file logs
and output pipes. Shared-state leases finish their cleanup before the SQLite worker
host closes. Completed orderly cleanup preserves exit status 0; cleanup failures
still produce a failed exit. On macOS and Linux, any remaining referenced handles get a
one-second final drain before the process logs remaining handle types and re-raises
`SIGTERM`. Failed or retained
cleanup keeps its existing deadline and exit-status handling.

## Unexpected exits

The Gateway records each run in its existing SQLite boot lifecycle. A graceful
stop, drained `SIGTERM`, deployment handoff, or planned update restart closes the
run. If the next startup finds that its predecessor did not close, it records
one unexpected exit and logs `previous Gateway run ended unexpectedly`.

The last ten crash records remain visible in `openclaw gateway status`, the
`health` and `status` RPC results, and local or authenticated `/readyz` details.
The Control UI's Debug health and status snapshots show these same records.
Doctor shows a **Fix now** warning about any crash detected in the last 24 hours,
or at least three detected in the last seven days, with a next step to inspect the
recorded exits. This diagnostic does not trigger a repair or restart: a healthy
successor remains ready. An unauthenticated remote readiness probe does not disclose it.

Records include the previous PID, start time, and available version, build,
runtime, and heartbeat facts. After startup, the Gateway performs bounded
supervisor inspection for exit evidence. On systemd an indexed query reads structured
exit records for the previous service run. A second query, limited to the final
30 seconds and the previous PID and unit, checks for the exact self-recovery
marker when a stalled main thread killed itself. Both queries share a one-second budget. On launchd it records the
daemon's explicit last exit status and reason; an integer status is not treated
as evidence of a signal. Missing evidence stays `cause unknown`;
an ordinary fresh start is not evidence of a clean previous exit. The shared
SQLite machine-state KV holds bounded diagnostic metadata alongside the existing
boot receipt; there is no crash sidecar file or agent-database scan.

Installed supervisors handle process restarts using their existing retry and
crash-loop limits. Foreground `openclaw gateway` does not acquire an automatic
restart loop. See [Gateway service and process troubleshooting](/gateway/troubleshooting/gateway-service-and-process#unexpected-gateway-exits)
when crashes repeat.

## A wedged main thread

If the Gateway main thread makes no progress for five continuous minutes, its
worker-thread stall observer writes `main-thread stall recovery:` to the service's
stderr log, including the PID, elapsed time, threshold, and `signal=SIGKILL`, then
kills the process. Five minutes leaves generous headroom over ordinary stalls
lasting tens of seconds. Every successful heartbeat resets the deadline; separate
stalls do not add up. If the observer itself was suspended (for example, during
laptop sleep), it starts a fresh observation window on wake. This bound is fixed, with no configuration option.

Systemd, launchd, and the macOS app's child supervisor restart the failed Gateway.
Eligible interrupted runs then follow the crash-recovery rules above. A foreground
Gateway or `gateway:watch` needs an external supervisor to restart automatically.
The observer uses `SIGKILL` because a wedged JavaScript thread cannot handle
`SIGTERM`; it avoids `SIGABRT` and its potentially large core dump.

Look for preceding `main-thread stall in progress:` lines for bounded JavaScript
profile evidence when the runtime supports it. Stack capture is best effort and
cannot hold up termination; Bun and uninterruptible native stalls may only have
the heartbeat diagnostic. These off-thread lines go directly to stderr: use the
systemd journal, launchd stderr log, or macOS app Gateway log rather than relying
only on `openclaw logs`.

Recovery is suppressed while an inspector is enabled, including debugger pauses,
and when startup profiling or coverage flags conflict with diagnostics. The
heartbeat observer works independently of the optional V8 flight recorder.

## <a id="what-survives-a-restart"></a> 重启后会保留什么

| State                                                             | Behavior                                                                                               |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Conversations and transcripts                                     | Remain in the per-agent SQLite database                                                                |
| Running root session at graceful shutdown                         | Receives one resume input at the next startup                                                          |
| Root session left unfinished in a pending crash-recovery interval | Receives the same single resume input at the next startup                                              |
| Accepted user input still queued when the process stops           | Runs after root resume admission, in FIFO order, with its original source limits and current authority |
| Running sub-agent                                                 | Stops quietly; its root requester receives the resume input                                            |
| Session parked in `sessions_yield` with a surviving wake source   | Keeps its recorded wait, including dashboard roots; no startup model request                           |
| Yielded requester whose descendants were stopped                  | Receives the root resume input to reconcile their work                                                 |
| Yielded sub-agent whose external continuation source is gone      | Closes with a recorded, visible failure; its requester receives the child settlement                   |
| Background process                                                | Interrupted root resumes; finished root gets a lost-process exit notice if notifications are enabled   |
| Already-produced outbound messages and media                      | Keep the existing delivery queue and delivery reconciliation                                           |
| Scheduled jobs                                                    | Keep cron's own scheduling, catch-up, and interruption policy                                          |
| ACP or external-harness session                                   | Keeps its harness owner's restart policy                                                               |
| Update outcome                                                    | Remains a passive report in the originating conversation                                               |
| Gateway terminal PTY                                              | Ends with the old process                                                                              |

A session counts as running when its own agent loop or a descendant sub-agent is
running. The Gateway reads these facts from their live in-memory owners during
shutdown. A child contributes to its top-level requester; the child does not receive
an independent resume input.
Idle and finished sessions are not marked. Cron occurrence sessions and
ACP/external-harness sessions are excluded.

The marker is a small private field on the existing session entry. It retains
the interrupted root turn's captured requester source when available; each queued
input's own durable row retains its original authenticated source separately.
These private limits are not included in chat history or model messages. The
Gateway writes one marker per running root session or recorded yield wait,
batched by session store, before aborting work. It uses the existing session-entry
JSON in SQLite and needs no schema migration.

Shutdown closes request admission and scheduled wakeups before writing markers.
Accepted ingress inputs retain their live source authority until the markers are
written and the session owner stops them for restart. Queued rows survive even
without a shutdown marker. A real grant revocation or permission change during
that interval still cancels the affected work. At startup, queued inputs must
regain current authority before they can execute.

Crash recovery uses the nonterminal run marker committed with accepted plain
chat input, before dispatch hooks or runtime start. The same commit records its
writer identity; terminal settlement clears the run marker. Queued input records
the run marker and its writer identity when its run starts. Recovery is bounded
by the recorded crash intervals. Command persistence
records activity only; commands gain recovery markers when their runs start.
Commands that become runs, such as `/goal` or skill rewrites, remain unprotected
between input persistence and runtime start. A plain message that a hook ends
without starting a run can retain its marker and be retried after a crash.
The same startup metadata read discovers both sources; recovery does not reconstruct execution.

Startup recovers ready stores independently. Each physical agent's database
admission owns its recovery pass, including delayed preparation and automatic
preparation retries. An unavailable database records `resume deferred: agent
database unavailable` with its agent ID; it does not suppress another agent's
recovery. Recovery runs after database preparation ends, under the session's
current authority, before the same session accepts fresh inputs. Another agent becoming
available does not revoke an already admitted session's authority.

Runtime status and automation-list notifications do not invalidate a resumed
turn's stored session generation. Compaction and subsequent tool calls retain the
same admitted owner; session replacement, revocation, and uncertain storage changes
still refuse stale authority. Model fallback does not retry a refused session
generation, because selecting another model cannot restore that authority.

The boot owner retains each agent's pending crash intervals in the existing shared
SQLite machine-state store until its recovery pass completes, including an empty
successful scan. An intermediate process that never admits that agent cannot erase
its recovery window, even if that process shuts down cleanly. Separate crash
intervals remain separate: clean intervening lifetimes never become eligible by
joining the oldest start to the newest end. Consecutive crash intervals coalesce.
The pending record survives boot-history pruning and is removed after recovery or
when the agent's database registrations are removed. There is no schema migration
or new configuration. Older binaries ignore this record and cannot provide delayed
cross-restart recovery; upgrading again does not replay run identities already
consumed by recovery.

Refused databases keep their normal admission safeguards. Shutdown cancels pending
recovery without consuming its markers or discarding its crash intervals. Recovery
consumes each eligible persisted run identity once; retrying a retained interval
cannot resume that same run again.

Startup opens external input after recovery discovery installs each session's
admission wait. Recovery admission continues in the background: a fresh turn for
a recovering session waits until its resume input and retained FIFO inputs own
their ordinary queue slots. Other sessions in the same agent can proceed.
Incoming session events wait before reserving their FIFO position, so they cannot
block the recovery input that must precede them. A shutdown marker still resumes
the interrupted work when shutdown left the session marked as killed, even when
no queued input remains.
Stores prepared later install these waits before publishing database admission.
This also applies when several logical agents share the same physical store. Database
reads and writes retain their normal admission rules; recovery does not borrow
startup's temporary database access or wait for model executions to finish.
Crash recovery waits for preparation to settle without an interactive request
deadline. Slow preparation does not disqualify interrupted work; failed preparation
still prevents unmarked adoption and reports the normal admission diagnostics.
This requires the updated Gateway, with no marker or schema migration.

Gateway readiness does not wait for recovered turns to enter their queues.
Catalog and read-only methods such as `models.list`, `mentions.list`, and
`sessions.github.options` use their own data owners' readiness. Startup retries
in the Control UI back off from 500 milliseconds to eight seconds.

<a id="graceful-restarts-drain-first" />

## Graceful shutdown

Once a stop or restart is committed, the Gateway fences new admission, snapshots
running sessions, writes their markers across independent stores in parallel, and aborts active runs. Marker persistence and subagent settlement each receive at most ten seconds within
the existing shutdown deadline. Root cancellation does not wait for subagent settlement.
If marker persistence times out, each eligible root's restart cancellation records
resume intent in its existing terminal write. Runs that never finish that write remain
eligible through the predecessor's persisted nonterminal identity. It joins accepted
persistence before retiring state and gives other resource cleanup a bounded
grace. A long model stream, tool call, or background process does not get
a full run-completion drain before shutdown.

Optional session preview backfill stops scheduling when restart drain begins.
Queued rows are dropped; an already-admitted database operation settles through
the existing database drain before retirement. The next Gateway rebuilds any
missing previews.

After marker persistence and cancellation, process-owned shutdown logs a warning
when required connection cleanup exceeds five seconds, then keeps joining its
accepted finalizers before releasing the Gateway lock and state admission. The
existing process shutdown deadline still bounds this join. Session admissions and
cron finalizers that settle after their grace warning still proceed through database
retirement; the warning does not permanently abandon the close operation. Resume
markers do not replace pending transcript or cron outcome writes. Embedded hosts
also join those resources before reusing the runtime.

Plugin-origin finalizers retain shared-state admission through this drain so
worktree run leases and subagent settle records can persist before SDK retirement.
Final cleanup failures are reported as shutdown failures, not startup failures.
The failure summary names the fatal cleanup error, including nested resource-owner
causes; earlier grace warnings are listed separately as `warnings`. An admissions
grace warning includes a bounded pending snapshot: effect count and the first
pending effect's phase, source phase, operation phase, interruption and settling
status. The same facts appear in the pending close span. Session and run identifiers
and session content are omitted; `none` means the observed owner has no such phase,
and `null` means its boolean status is unavailable. A zero effect count does not
mean the full admissions join has settled: it also waits for source, subagent, and
terminal-persistence cleanup.

Agent database native closes taking at least 500 ms append phase durations to the
existing clean-close receipt: WAL-maintenance stop, checkpoint, native close, and
lease release. A per-database resource drain taking at least 500 ms also emits one
`agent database close settled` line on the same logger, separating resource join,
native executor join, and remaining native-owner cleanup. Executor join includes
accepted work, native receipt phases, and subsequent shared-state cleanup; these durations overlap
and should not be added together. Native receipt totals also include preparation
and identity checks outside the named phases. Both lines carry the agent ID, thread ID, and a
short hash of the captured database path for correlation without printing the path.
Different aliases of a path can have different hashes. Fast closes retain their
existing logging. These diagnostics identify a slow owner without changing its
receipts, deadlines, checkpoints, or durability. For an updated Gateway, collect
them at the handoff **after** deployment: the outgoing release runs shutdown.

A plain stop (`SIGTERM` or `SIGINT`) arriving during an in-process restart makes
the Gateway finish its bounded shutdown and exit instead of starting again.
Managed update handoffs keep their own stop handling.

Failed startup uses the same cleanup grace when the CLI will exit. Usage backfill
cancels pending discovery reads and scans when its sidecar stops; a later startup
rebuilds any unfinished cache work. Embedded hosts and in-process startup recovery
still join cleanup before reusing the runtime.

An external stop or restart logs bounded-grace leftovers, such as a service-child
cleanup deadline, lifetime sidecar, or retained plugin runtime, and returns with
status `0` unless required persistence failed. A runtime that still owns resources
is never reused for an in-process restart. Node exits naturally after owned handles
close; the native shutdown watchdog kills the process if leaked handles keep it
alive two seconds past the shutdown deadline. Its worker and main-thread fallback
share one monotonic deadline, including worker startup time, and report retained
cleanup owners before forcing exit. Shutdown cleanup runs under the Gateway's
own plugin authority, so a completed requesting invocation cannot prevent memory
or channel transports from closing. After settled shutdown retires those
watchdogs, the Gateway command waits one second past its own final cleanup. If a
leaked handle still keeps the process alive, it prints active resource and handle
types to stderr, plus details for at most eight handles: stdout/stderr labels, TLS
servername and remote address, or a child executable (without arguments). Endpoint
names and executable strings are bounded to 255 characters and JSON escaped. On Linux and macOS, a stop with exit status `0` then ends with `SIGTERM`,
which supervisors count as a clean stop. A non-zero status, which can be a
supervisor restart instruction, and Windows keep the report only. A recorded
cleanup rejection with status `1` and no retained work uses `SIGUSR2` after one second,
so supervisors observe failure; logs and any stability bundle preserve the reason. Pending persistence or
retained resources still keep the hard deadline. A duplicate `SIGTERM` during shutdown is
logged once and ignored. That signal exit is accepted, and the supervisor starts
a fresh Gateway.

A previously recorded supervisor cleanup failure is reported as retained resources
with its original owner details; it does not fail a later external stop. The Gateway
still joins the supervisor before retiring database admission, read-only workers,
and the spawn broker, even when that join rejects.
A settled process-supervisor failure no longer prevents agent-database close;
supervisor cleanup still pending past its grace retains those databases.

Reversible suspension and host freeze preparation keep their own semantics. A
suspension does not mark sessions or abort them. Preparation with `drain: true`
can become ready once persistence is clear; the committed stop or restart performs
the snapshot and abort.

Requests the Gateway did not accept before admission closed receive the ordinary
retryable restart error. Clients retain their submission IDs and use normal
reconnect handling. A disconnected RPC may already have performed its work;
clients reconcile the existing receipt rather than replaying arbitrary RPCs.

### <a id="maintenance-custody-observations"></a> 维护保管观察

Gateway `status` reports its process-owned `shutdownBudget`, with `activeWork`
counts and a separate `writeCustody` array. Suspension preparation and status
responses can include `writeCustody` entries with `phase` and `count`, covering
migration, backup, coordinator writes, session lifecycle mutation, and terminal
persistence. Ordinary root requests and cron runs do not by themselves imply write
custody. Counts can overlap.

Older Gateways can omit this optional distinction. Their running code keeps its
old shutdown behavior until restarted; installing new files cannot shorten an
already-running Gateway's drain.

### <a id="systemd-stop-deadlines"></a> Systemd 停止期限

The Gateway inspects the running unit's effective `TimeoutStopUSec`, including
drop-ins, and caps cleanup to the supervisor's remaining stop budget. Inspection
and startup waits consume that same deadline. OpenClaw-managed units currently
request `TimeoutStopSec=330`; this is an outer safety allowance, not a request to
wait for agent work to finish.

Use `KillMode=mixed` so systemd's initial stop signal reaches the Gateway rather
than every child runtime. Systemd can still terminate remaining children after
the Gateway exits or its deadline expires. `openclaw doctor --fix` and updates
refresh outdated generated unit policy; operator-owned drop-ins remain the
operator's responsibility. Inspect them with:

```bash
systemctl --user cat openclaw-gateway.service
systemctl --user show openclaw-gateway.service -p TimeoutStopUSec
```

Use the system manager without `--user` for a system service. If inspection fails,
the Gateway logs a warning and uses its conservative fallback budget. A failed
shutdown reread does not grant a longer timeout. See [Linux services](/platforms/linux).

### <a id="launchd-stop-deadlines"></a> 启动停止期限

The macOS Gateway reads the loaded job's effective `exit timeout` with
`launchctl print`, binding it to the Gateway or its launcher PID. The loaded job,
not the plist on disk, determines the deadline. Editing a plist or using
`launchctl kickstart -k` does not reload it; service replacement does.

Generated LaunchAgents request `ExitTimeOut=330`. Doctor can migrate the retired
20-second generated template after backing it up, but preserves customized values.
A launcher can impose a shorter child-reap deadline. Inspect the loaded job rather
than assuming the plist value is effective. See [macOS Gateway](/platforms/macos).

## <a id="host-sleep-and-process-freezes"></a> 主机休眠与进程冻结

当网关主机从睡眠中唤醒、虚拟机恢复或进程在长时间暂停后继续运行时，网关会在大约 30 秒内检测到冻结。一旦跟踪的网关工作空闲，它就会重新启动通道连接，然后刷新缓存的运行状况和状态。当繁忙的网关仅延迟通道重新启动时，运行状况和状态刷新仍会运行。当繁忙的事件循环导致计时器间隙时，这可以防止过时的套接字等待其正常到期，而不会中断活动回复或代理启动。

睡眠和向后调整时钟本身并不取消国家所有权。经过心跳间隔后，网关会在更新锁之前验证其锁的物理身份和获取字节。移除或更换的锁，或者更新仍然失败，会隔离状态访问。当受防护的数据库无法提供存储的重启意图时，本地授权的恢复仍然会重新启动网关；原始未经授权的重启信号保留其现有策略。更新到此行为时无需配置或数据库迁移。

The macOS app and Linux companion cooperate with a local gateway by preparing a
short suspension lease before the host sleeps and resuming it after wake. Remote
gateways are not suspended when the app host sleeps. A deliberate suspension
through `gateway.suspend.*` is reversible: it neither writes restart markers nor
aborts running sessions. Work continues under the suspension owner after resume.

## <a id="recovery-after-a-failed-update"></a> 更新失败后恢复

交互式更新或修复失败后，OpenClaw 完成清理和任何服务恢复，然后打开 [`openclaw triage`](/cli/triage)。 Triage 立即按以下顺序启动第一个可直接启动的编码代理：Claude Code、Codex、OpenCode，然后是 Pi。它会在新的 Doctor 检查或归档收集之前传递捕获的故障，并要求代理诊断、修复和验证安装。代理接收捕获的安装路径并保留其正常的身份验证、沙箱和批准设置。

对于失败的 Control UI 或无人值守更新，请使用网关主机上打印的特定于安装的命令，或使用相同的 OpenClaw 配置文件和 state/config 路径在此处运行分类。使用 `--agent` 选择特定的编码代理：

```bash
openclaw triage
openclaw triage --agent codex
```

JSON、`--yes` 和非交互式更新调用无需启动外部编码代理即可收集诊断信息。 `openclaw triage --non-interactive` 还可以在不启动代理的情况下准备诊断。 `--update-result <path>` 包括更新程序保存的故障工件。打印的切换命令保留安装选择器，并在 Windows 上使用 PowerShell 或在 macOS、Linux 和 WSL 上使用 POSIX shell。

登台和验证在旧网关运行时运行。候选人运行 Doctor lint、配置和插件规划，以及针对复制的配置和经过验证的数据库快照的隔离金丝雀启动。这些副本上的迁移会演练升级而不更改实时状态。验证失败可以进入 [ 有界无人值守修复 ](/install/updating#unattended-repair-on-your-own-inference)，同时旧网关继续服务。激活需要通过失败的检查。否则该候选人将被丢弃。 `already-current` 无操作永远不会停止网关。迁移继续之前的较旧目标将运行时验证记录为不可用，并使用 [ 现有降级最终路径 ](/install/updating#roll-back-a-package-install)。分离的助手还在停放其父网关之前等待 `activating` 阶段。第一个激活窗口包含交换、所需的实时迁移和服务启动。插件包下载和同步在核心网关服务时运行。更改的插件快照需要第二个测量的激活窗口：在独家维护下进行完整的 Doctor 迁移，然后重新启动并验证。未更改的插件不会运行另一个完整的 Doctor pass。

After activation, the updater verifies that the managed service is running and
owns its port, the Gateway hello handshake matches the expected version/build
identity, health checks pass, plugins and channels are healthy, and
`/readyz` returns HTTP 200. Update verification does not use model inference.
Startup receives the update's existing per-step `--timeout` budget (1800 seconds
by default), including migration, listener initialization, and readiness checks.
On the first update from an older release, the old updater
invokes the newly installed CLI but does not pass that readiness budget. The
candidate recognizes the existing update marker and, once the managed process is
running, uses the five-minute startup watchdog instead of the standalone
60-second deadline. Migration, listener, and health transitions do not reset this
bound. The old updater's subprocess timeout also remains in force. An exhausted
wait reports the last observed startup phase. Standalone restarts use the [progress-gated readiness wait](/cli/gateway/restart-and-supervision#restart-the-gateway).
Verification facts and measured downtime are retained in the
[update run report](/cli/update#run-history-and-reports).

当包验证失败时，更新程序会比较共享的和受影响的每个代理SQLite `user_version`值和配置内容及其预激活值。如果它们未更改并且在激活之前验证了先前的运行时，则会恢复先前的包、命令填充程序、服务定义和配置编写器标记，然后启动该运行时并重复CLI验证检查。成功恢复使网关运行并完成`rolled-back`，将失败的检查保留为原因，并通过验证恢复来涵盖服务停止的停机时间。作者印章保护不会阻止这种有意的恢复。其允许范围仅限于回滚服务命令并且从不持久。看[自动回滚](/install/updating#automatic-schema-neutral-rollback)。如果配置内容或schema版本发生变化，则拒绝自动回滚（`state-migrated-no-rollback`）并且更新程序尝试对已安装的候选程序进行有限修复。当回滚本身失败时，可以运行相同的修复槽。代码回滚无法逆转状态迁移。不可用的模式比较也会阻止自动回滚（`rollback-state-unverified`）。迁移后，新的候选进程完成验证和相同的持久运行报告。旧的更新程序不会重新打开较新的数据库。实时迁移之前的 Git 激活失败可以恢复之前的源并保留构建的运行时。后来的 Git 故障保留了诊断的候选者。

更新失败本身并不授权候选重新启动。候选激活仍需要成功验证。阻止实时医生结果不会成为重新启动补助金。之前的运行时在更新之前已进行验证，因此回滚未更改的配置和架构可能会在之前的验证下重新启动它，并且必须在之后再次验证。分离的帮助程序或 Windows 任务自动启动无法绕过此决定。

在激活后修复期间，编排器每轮后启动或重新启动已停止或不正常的服务一次，然后重新运行验证。通过检查即可让运行成功。如果回滚已恢复到先前版本，则成功修复完成 `rolled-back` 并且该命令仍以非零值退出。否则会失败，并附有原始原因和修复摘要。代理无法发出服务生命周期命令。

在 Windows 上，捕获的计划任务自动启动通过 Doctor 终结保持暂停状态。如果最终验证失败（包括在迁移状态切换之后），更新程序将启用任务以进行激活并恢复暂停。本机任务控制故障出现在更新报告中。失败的暂停永远不会触发被拒绝的安装的自动重新启用。

在 macOS 上，终止的更新帮助程序可以使选定的网关 LaunchAgent 保持安装状态，但在登录时卸载并禁用。 `openclaw doctor` 和 `openclaw doctor --fix` 诊断此状态。成功独立修复后，`--fix` 启动并验证已停止的托管网关，其服务针对当前安装。更新时医生将激活留给更新程序。如果更新中断或安装安全性不确定，请重新运行 `openclaw update` 或在手动启动之前使用 Doctor 和 triage。验证后，运行 `openclaw gateway start`（或 `openclaw --profile <profile> gateway start`）以重新启用并启动该服务。保留相同的 state/config 和自定义标签覆盖。 Doctor 打印选定的标签和恢复命令。 Interactive Doctor 可以提供引导修复。

包突变之前的取消可以将原始服务恢复到其现有的切换所有权下。仅当网关通过正常的重新启动运行状况检查并报告经过验证的安装版本以及准确恢复的版本 ID（对于 Git 恢复）后，恢复才会成功。仅匹配的包版本无法区分两个 Git 版本。服务管理器接受启动请求或报告实时 PID 是不够的。一旦分离的助手启动更新程序，缺失、畸形、过大或中断的直接结果就会将激活留给操作员。这比在未分类故障后重新启动的旧帮助程序更严格。安装新目标不会更改已经运行的历史帮助程序。这些检查适用于启动更新的帮助程序版本。

激活前跳过的更新不会停放或重新启动网关。如果停车后发生中断，帮助者会使用孩子经过验证的恢复决策并保留原始原因。仅当所需的恢复成功或子级已验证它时，才会保留零退出。

仅当上一代无法安全恢复和验证时，更新程序退出代码 `79` 才会使网关处于停放状态。当更新程序在未更改的配置和模式中恢复上一代并提供经过验证的恢复决策时，帮助程序将启动并验证它，而不是让它停止。帮助程序恢复验证服务活跃度、version/build 身份、插件激活和通道运行状况。它不会重复单独的 `/readyz` 检查。该报告字段尚未得到验证。然后，运行使用先前版本完成 `rolled-back` 并测量停机时间。丢失恢复证明、迁移状态或恢复失败仍然需要在重新启动之前进行修复。观察到已停止的服务将被记录为已停止。该报告不会重复使用其激活前的运行状态。

当稍后的服务恢复或分类修复成功时，终端失败的更新仍然存在非零值。在恢复之前尝试错误和跳过通知。在恢复网关消耗它们后，助手不会重新创建它们。检查最终的 CLI 结果和恢复结果的切换日志。

重新启动之前修复失败的 Doctor 或安装检查。分类可以检查 `openclaw gateway status --deep` 和更新诊断。避免在新版本迁移配置或数据库后盲目安装旧代码。请参阅 [ 更新和恢复 ](/install/updating)。重新启动哨兵报告结果。复制一个服务并不授予重新启动服务的权限。

## <a id="automatic-resume"></a> 自动恢复

On the first upgrade from a version with legacy main-session recovery, startup
adopts an unsettled cycle only when the entry has `abortedLastRun: true`, status
`interrupted`, and an `updatedAt` within the six hours before this process started.
Old shutdown marking updated that timestamp. Startup clears the cycle and sends
the same single resume input under the current-authority rules below. Stale,
future-dated, settled, `done`, and `killed` entries do not resume through that bridge.
Legacy tombstones use the backed-up repair described above and do not require
a recent timestamp or a continuation session.
An installation stopped for longer than six hours before upgrading loses this
one-time resume; send a new message to continue. Old execution and authority
snapshots are not restored.

Startup consumes the shutdown marker and orphaned run identity together and sends
one resume input. It does not replay the request or tool call. The input stays
in history; external effects are not guaranteed exactly once.

Background commands that were waiting to wake the conversation are reported
separately, with a notice for each command, after any restart, including a crash.
A finished root receives this lost-process exit notice instead of a resume input.
Accepted edge case: an interrupted root with a notifying background command receives
both inputs and may reply twice. This rare, visible, recoverable case is intentionally
retained to keep restart recovery independent of process reporting. See
[lost background commands](/gateway/background-process#lost-background-commands).

For a captured interrupted turn, the input revalidates the original requester's
authentication source and current session access, bounded by that source's original
scopes, model limits, and current policy. Its accepted access-grant custody is
resumed rather than requested anew. A revoked or unavailable captured source
prevents resume; the session owner or a later participant cannot replace it.

For older markers without a captured source, a session with a human owner uses
that recorded principal's current role, scopes, and session access, narrowed by the
session's current permission mode and tool policy. When no owner is set, the human
creator is used. On a Gateway
without `gateway.roles`, a profile has no authority of its own: the input uses the
authenticated connection the person last sent from in that session (its device,
sign-in method and scopes), revalidated against current pairing, auth and profile
state, and never more than that connection had. A person who never sent from an
authenticated connection in that session cannot be resumed there. A removed
principal or lost access prevents automatic resume. An admission failure records
a visible interruption notice in the existing session, with a bounded, redacted
diagnostic. The warning identifies the session, interrupted run, and admission
stage. Resolve the reported error, then send a new message to continue. Archived
or deleted sessions remain skipped with a log entry. Settling an obsolete marker
without a recorded yield wait does not read or restore its cold transcript; the
cleared marker does not trigger recovery again on the next restart.
The Gateway never substitutes an administrator. A recorded connection is only a basis for
revalidation, never a saved grant.
Sessions with no human principal use ordinary system-event authority; if it lacks
a needed capability, the agent must ask for an authorized input.

WebChat keeps the original prompt and restart input as separate transcript entries.
Channel replies use the current route, except that an unresolved shell command’s
reply uses its recorded route and reply anchor or stays local. Recovery does not
replay a browser connection or pending approval. Captured sources are revalidated,
not portable grants; older markers use the principal policy above.
On a Gateway without roles, recovery still requires the current, revalidated
authority of the recorded device. A resumed Control UI task
can update pinned dashboard widgets under that admitted authority without a
connected browser. Inline widgets still require a connected capable client.

Accepted queued user messages replay from their own durable, unconsumed rows after
both graceful restarts and crashes. A running root's resume input is admitted first;
the queued inputs then follow in FIFO order. Each row retains its original app
grant, ID membership, and scope and model limits. The Gateway revalidates that
source against current policy before replay; a later sign-in cannot replace it.
Missing or unsupported sources end with `restart-unrecoverable`; revoked sources
end with `revoked`. The sender can see the recorded cause. Temporary authority
or dispatch outages leave the row queued for the next Gateway startup.
On upgrade, valid per-input sources in older shutdown markers migrate into their
rows before replay. A channel identity without a profile does not authorize replay.

New messages arriving during a resumed run use ordinary steering and queue rules.
Resumed turns execute on the bounded `restart-recovery` lane at
`agents.defaults.maxConcurrent`, independently of interactive and cron capacity.
A recovery backlog cannot queue ahead of new cron runs. Per-session input order
is unchanged; Stop, cancellation, archive, and reset keep their normal meanings.

### <a id="subagents"></a> 子代理

Graceful shutdown marks the root requester of a running child, then cancels the
child through the ordinary abort path. The child settles terminally without a
shutdown completion announcement or a "subagent failed" notice to its parent.
Children are not adopted or independently resumed at startup. If a graceful
restart interrupts a user’s request, the Gateway resumes it automatically.

Collector children retain their captured results. If shutdown recorded a terminal
child before its collector result finished publishing, startup completes that
record from the saved outcome. A resumed parent's `agents_wait` reads these
recorded results, including stopped children, without waiting for a new execution
or completion event. This does not restore the child's retired tool authority.

A child that already ended its execution with `sessions_yield waitFor:"message"`
keeps its paused task across restart. Shutdown marks that session directly;
startup consumes the marker while preserving the registry's exact paused task,
without replaying execution or restoring old tool authority.
The same registry fact protects a recorded message wait after an unclean stop.
A fresh continuation from its controlling requester goes through ordinary
admission and retains task-owned result delivery. If the requester finishes or
is released without continuing it, the wait closes with a recorded outcome.
Ordinary ownerless mid-turn runs still follow the orphan recovery rules above.

A root or nested requester already parked in `sessions_yield` retains its exact
yielded lifecycle when its recorded child dependency can still complete. This
includes dashboard/operator sessions; existing `sessions_yield` rules still
determine which completion they await. Startup
does not send a resume input or run the model for that wait. A fresh continuation
of the surviving child delivers its completion through the ordinary requester
handoff. Each parked session has one bounded startup log line with its agent,
session key, and `yield-waiting` reason. The restart summary's `parked` count
describes these retained waits, independently of conversation environment cleanup.

A requester yielded for children that restart stopped keeps the ordinary root
recovery path. Its single resume input reconciles the stopped children's work;
it is not re-parked waiting for their old executions. A stopped child also needs
reconciliation when other children still have reachable waits.

Startup admits pending completion custody against the requester's current
principal, session ID, and lifecycle revision. It never reuses the previous
process's authority. This covers nested yielded requesters and captured results
that were waiting for a busy or yielded requester. The whole outstanding cohort
keeps one requester authority, including when a paused child continues in a new
turn. Normal delivery records the receipt so another restart cannot deliver it
again. Archived, replaced, reset, or unauthorized requesters cannot acquire this
custody.

When the requester's access has ended (its saved grant or access record is gone,
or its profile was deleted), startup settles that child's delivery once instead of
retrying it at every restart. The run record keeps
the result with the delivery marked discarded. The requesting chat, and no other,
gets one notice: "I did not deliver a background task's result. The access of the
person who started it has ended. Ask them or a Gateway admin to restore that access,
then start the task again." Results whose latest recorded time (result capture,
end, or delivery attempt; creation time only when nothing later exists) is more
than 7 days old settle without a notice; the Gateway logs one count per recovery
pass. Any other failure, including other refusals, an unavailable access policy or
a busy database, leaves the delivery pending for the next restart.

If shutdown interrupts the requester after a captured child result was committed
to its transcript, that result is already delivered. The Gateway resumes the
interrupted requester turn under fresh authority with its normal restart input,
using the committed result in the saved conversation. The registry settles its
receipt without submitting the result again. Unconsumed results remain owned by
the registry. The transcript and completion receipt prevent duplicate handoffs
across later restarts. A requester that deliberately yielded remains parked for
its children. An intentional Stop still ends the obligation.

When an external continuation source is gone, such as a requester that finished
or was released without continuing its message-waiting child, the wait closes
with a visible recorded failure. Its transcript remains available. A permanently
failed completion handoff likewise closes its original parked requester with
classified guidance to inspect saved child work and retry or resend. It cannot
close a newer turn or undo Stop.

A parent's single resume input covers reconciliation of its children. It can
inspect their transcripts and results with the existing sub-agent tools, then
send a new instruction or spawn replacements after checking what already happened.
See [Sub-agent operations](/tools/subagents/operations).

### <a id="agent-requested-restarts"></a> 代理请求的重启

The restart sentinel keeps the update or restart outcome and its originating
route. It can append the passive outcome report or deliver already-produced bytes;
it does not launch another model turn or replay an update continuation. If the
requesting session was running at graceful shutdown, the generic marker sends its
one resume input.

Update sentinels retain their `stats.runId` link to `update_runs`. The new Gateway
records observed version/build and startup facts without replacing a terminal
outcome already written by the updater. The originating session keeps the report;
consuming a sentinel does not remove update history. See
[Update reports](/cli/update#run-history-and-reports).

The sentinel's SQLite columns remain authoritative. Retired `restart-sentinel.json`
and `.doctor-importing` files are not runtime inputs. Installations requiring that
old import must upgrade through `2026.9.7` and run `openclaw doctor --fix` first.
Legacy delivery-queue rows requesting inference remain inert; they do not grant
permission to run a model.

## <a id="safety-valves-and-observability"></a> 安全阀与可观测性

The crash-loop breaker still suppresses automatic side-service startup after
three unclean boots within five minutes. The control plane remains available for
inspection. A stable process rechecks after the full window drains and starts
eligible deferred channels; manually stopped channels remain stopped.

If the Gateway is reachable but channels stay down, inspect
`openclaw gateway status --deep` and `openclaw channels status --probe`, fix the
startup failure, and use `openclaw doctor` as needed. An authorized operator can
manually override suppression for one channel:

```bash
openclaw gateway call channels.start --params '{"channel":"<id>"}'
```

This override does not disable the breaker for other channels. Session resume
uses the ordinary input path and does not reconstruct the interrupted execution.

Startup migration warnings remain visible in status and Doctor. Unsafe required
state still prevents startup. Run `openclaw doctor --fix` against the same state
and configuration before restarting when the diagnostic asks for repair.

Marker persistence, skipped authority, and bounded shutdown leftovers are reported
in logs. A resume admission proves only that the new input was accepted; use the
session transcript and actual delivery outcome to check whether work finished.

Old restart claims, retired authority snapshots, and legacy interrupted input
records can remain in existing databases without being replayed. Normal retention
applies to those records. Accepted inputs still in `queued` state are different:
their unconsumed durable rows remain visible as pending and are re-admitted after
startup, or end with a recorded cause when recovery is impossible.

## <a id="verify-recovery-after-an-update"></a> 更新后验证恢复情况

Confirm the Gateway is ready, then inspect each previously running root session.
It should have one resume input and the resulting work or an actionable ordinary
error. Idle sessions should have no new model turn. Check queued user messages for
normal transcript consumption or a failed-send outcome. A healthy process alone
does not prove that a reply reached its channel.

## <a id="what-is-not-resumed"></a> 未恢复的内容

- Work that never persisted a run identity before a crash or `SIGKILL`.
- Idle or finished sessions.
- Sub-agent children independently of their root requester.
- Cron occurrences and ACP/external-harness work, which keep their own owners.
- Deleted or archived sessions, and human-owned sessions whose current principal
  cannot be admitted.
- Gateway terminal PTYs and background OS processes.
- Legacy inference queue entries or settled old execution-recovery records.

The stored conversation remains available after an unclean stop. If no resume
input was admitted, send a new message to continue and inspect uncertain effects
before repeating them.

## Automatic peer results

Ordinary live `sessions_send` communication and its current authorization remain
unchanged. Restart does not restore a peer sender, replay a requester-settle input,
or launch a new model turn from a saved completion. Already-produced outbound
messages and media retain their delivery owner. A running root session's resume
input is responsible for inspecting pending child or peer work.
