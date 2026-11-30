---
doc-schema-version: 1
summary: "请求者让步时子代理完成和进度的所有权"
read_when:
  - "更改嵌套子代理完成或 sessions_yield 行为"
  - "设计比请求者轮流更持久的进度交付"
title: "子代理产量切换"
---

# <a id="subagent-yield-handoff"></a> 子代理产量切换

子代理注册表拥有跨 `sessions_yield` 的完成权。产生的执行结束；委派的任务及其完成受众仍然存在。登记处的请求者结算批次在子级结算后开始后续轮次。必要时，网关准入会将该后继者附加到暂停的子代理，从而保留其原始请求者。

这种设计同样适用于从交互式会话生成的协调器和从隔离的 cron 运行生成的协调器。 Cron 拥有计划结果的交付，而注册表拥有嵌套编排器的延续。

An accepted yield stops new steering immediately. Tool calls in the same model
response settle before the execution ends, preserving each call's own result.
Stop, timeouts, and permission revocation can still cancel those calls while
they settle. The handoff does not start another model request.

Without a registered wake source, `sessions_yield` returns `nothing_pending`
and keeps the model turn open. The model should reply to the user or start the
work it intended to await. Keeping a spawned session does not keep its completed
task alive: a new human message in that session needs its own continuation source.
The tool stays available because the turn can start children or background work
later; its availability does not imply that a wait has been registered.

An empty model stop after tool results is not intentional silence. A direct human
turn in a kept child follows the ordinary human reply policy: an explicit
`NO_REPLY` stays silent, while a missing answer receives the existing recovery or
missing-reply notice. Historical asynchronous tool activity alone cannot suppress
that notice once the work has settled. A retained tool handoff still owns its
continuation even after its tool call completes: the current turn releases
ownership, then the handoff result resumes the conversation.

Completion inputs already committed to the requester transcript remain consumed
when its announcing turn produces no reply; they are not recorded as failed child
deliveries or replayed. Results not yet consumed remain owed to the requester.
A descendant whose delivery has settled cannot hold a later completion behind
unfinished cleanup. Session deletion still waits for that cleanup.
Committed child-row removal also retires its accepted completion receipt, so a
later requester yield transfers the remaining cohort without requiring deleted
rows. An unknown missing child still fails the complete-cohort check. Tracking
the spawning turn for receipt cleanup does not claim a session-bound message wait;
only an explicit watched continuation binds that wait to requester completion.
This does not claim that a channel received an answer: ambiguous outbound delivery
keeps its separate outcome, and private child input stays private.

Gateway maintenance settles older unreachable yielded session lifecycles with a
recorded failure, including runs absent from the subagent registry. It preserves active
execution, queued input, retained continuations and wake-armed process completion.
Restart recovery reports the missing continuation without attributing its loss to
the restart.

## <a id="ownership-through-the-handoff"></a> 通过交接的所有权

| 阶段                | 所有者                                         | 需要交接                                                                                                                               |
| -------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 执行请求者  | 承认代理转                           | 孩子们用 `requesterTurnRunId` 来识别产卵轮次。进度回调使用本回合的实时权限。                              |
| 显式收益率       | 登记请求者-收益结算           | 保留收益意图，冻结子运行 ID，推进批次生成，并清除旧的请求者轮次绑定。                        |
| 等待孩子们 | 注册表生命周期和 `requesterSettleWake`  | 保留捕获的完成结果并安排欠批次。个别公告不得启动竞争性延续。              |
| Settlement dispatch  | Requester session mailbox and delivery owner  | Validate the current batch and Gateway owner, reserve one controller input for the nested requester, and record its outcome. The mailbox decides when that input runs. |
| 继任者入场  | 网关任务跟踪和暂停运行采用 | 在新承认的运行 ID 下继续暂停的任务，保留请求者血统及其未完成的结算义务。              |
| 后继者完成 | 登记完成交付                  | 将协调器的结果交付给其原始请求者。 Cron 现有的延续和交付策略拥有预定的输出。        |

The implementation owners are `subagent-registry-requester-yield.ts`,
`subagent-announce.requester-settle-wake.ts`, and
`agent-task-tracking.ts`. `adoptPausedSubagentRunForFollowUp` uses the existing
registry replacement operation; it does not create a second delegated task.
Adoption clears a child-only pause notice instead of carrying it into completion.
Actual requester completion batches keep their frozen membership and generation.
Each ready member wakes the requester without waiting for siblings that are still
working; those siblings keep the same generation and wake it again later. A
followup caller that awaits one reply, and a Goal return, continue on the
partition that leaves no member pending; earlier partitions are ordinary settle turns.

Background commands belong to the session that started them, not to a run. A
yield awaits every wake-armed command that is still running in the session,
including commands that an earlier run started. A command exit becomes an
ordinary exec wake turn in the child session. Like a tool handoff result, the
wake continues the task that is paused in that session, whichever run paused it.
A hidden child's wake reply is not sent to the requester's chat; it reaches the
requester through the child's completion.
Without a paused task, the wake stays a separate follow-up, and a hidden child
that did not yield gets only a passive notice.

在允许屈服请求者再次轮流之前，恢复所有者将其结束执行的栅栏转移到当前的持久子批次。在写入提交之前，批处理会被重新验证；缺少或采用的批次、不相关的运行围栏以及未完成的回收或交付工作仍然受到围栏限制。然后，后继者接收自己的执行栅栏，因此完成它后，后续的用户输入就可以接受，而不会丢弃待处理的子结果。

在注册机构接受等待后，显式的 `waitFor: "message"` 将被视为继续证据。该尝试将该事实带入终端回复呈现中，因此注册的消息等待不会产生丢失继续警告。被拒绝或未登记的等待不能提供该证据。

`resolveYieldedRunContinuation` owns whether a paused run can still be continued.
A collector without a recorded result never can, because an explicit wait reads a
collector and no continuation resumes it. The registry sweeper settles that run
through the existing completion owner and keeps the end time the yield recorded.
An outcome the yield already recorded stays: a collector an earlier version left at
`ok` settles as done with the reply its yielded turn ended on, the same result a
collector that yields now gets. Only a run with no recorded outcome settles as an
`error` that says why, and its collector completion carries
`reason: "yielded_without_result"`. A declared message wait belongs to its
requester session across turns until a watched continuation claims it. A claimed
wait closes with a recorded error when its requester task finishes. Completion
follows an adopted execution of that task and retains its committed end when a
later turn replaces the session row. Unrelated pause notices and tool-handoff
turns do not abandon the waiting child. Missing or archived requester sessions
close both claimed and unclaimed waits, including restored waits. The sweeper
also reconciles claims whose requester finished before the child parked.
Waiting for a live requester or owned descendants has no elapsed-time limit.
The yielded batch retains the original requester run ID after releasing its
execution binding. If completion delivery permanently fails without admitting a
successor, settlement closes that exact parked lifecycle with a recorded error.
A newer turn, Stop, or reset rejects the stale terminal write.
Older batches without that run ID record the same delivery-failure notice without
changing the current lifecycle: a replacement turn may already own it. Their
failure notice identifies the batch, rather than guessing its original writer.
A leaf that an earlier version left paused without a recorded wait keeps its
existing continuation behavior. A kill
claim on a paused run is never settled over; cancellation stays with the kill path.

Session rows show a continuable paused run as `subagentRunState: "paused"`
while its recorded `status` stays unchanged, so the parent's lists can tell it
from a finished child. `isSubagentRunPausedForContinuation` owns that test for
both the session row and the `/subagents` waiting label. See
[sessions.list rows](/gateway/protocol/rpc-bootstrap-and-events) for the client
contract.

私人孩子的结果等待其产卵轮次确定，然后再单独宣布入场。即使兄弟姐妹仍在奔跑，每个完成的私人孩子仍会恢复正常的结算。显式yield首先分配冻结的批次，然后恢复该所有者下的子清理。迟到的公告失败不能替代该批次的交货状态；已承诺的交付证据仍然有效。重新启动激活会在恢复子完成之前协调保留的请求者轮次绑定。

Restart restores ready completion reservations in requester FIFO order. A cohort
still waiting for a child or descendant stays with the registry without reserving
the requester's mailbox, so ordinary user input can run in FIFO order while it
waits. The existing settlement events make its continuation eligible when ready.
Interrupted terminal deliveries also wait for their recovery owner to reconcile
them before reserving the mailbox. Retained recovery records from an older child
execution must not block a ready continuation after another Gateway restart.
When a restored wave needs no further delivery, the registry releases its unclaimed
mailbox reservations after its settlement commits. Already delivered waves must
not hold later yielded cohorts behind an unprepared input. Claimed turns keep
their existing execution owner.

For retired cancellation records, recovery reconciles a late kill marker against
the terminal run's current generation before resuming its pending completion.
A kill request recorded after execution ended does not reopen execution or prevent
completion from settling. A newer child run keeps its own completion ownership.

Restored delivery preparation uses the bounded background budget only until the
Gateway accepts the input. Waiting for mailbox dispatch or requester completion
does not hold a preparation slot: earlier FIFO inputs may need that same budget
to become ready. The registry retains the delivery lifetime and records its
outcome after the requester finishes.

对于嵌套请求者，结算在安排继续之前将其暂停的运行与子唤醒批次一起保留。这还涵盖了在请求者屈服之前完成的子级：后继者准入不得依赖于稍后的生命周期结束通知。后继者保留相同的任务，并且来自前任者的延迟通知无法重新打开它。

While the requester executes a settle-wake continuation, its own completion
batch can still be marked dispatching. The yield tool excludes that exact batch
from older pending children: it must not promise another wake for the results
already being processed. Unrelated pending batches and newly spawned work keep
their existing completion ownership. Newly spawned announcing children can
steer their results into the active continuation. Settlement uses those confirmed
delivery receipts: it does not repeat results the requester already consumed.

结算调度使用 `subagent_settle` 输入来源。单独的公告和旧的后代唤醒路径保留 `subagent_announce`：后者在调度后已经拥有其运行替换，并且不得在准入时触发暂停运行采用。来源对切换进行分类；实时网关准入和注册表所有权仍然对其进行授权。

完成所有者还选择继任者是否欠另一答复。网关准入将该选择付诸执行，而无需再次从内部渠道或私人交付模式中派生。当没有更多工作或新答案时，可选的结果处理可以静默完成；出色的必需决赛仍然不能。对等方返回的 `sessions_send` 结果同样不需要生成确认。这些内部选择不是公共 RPC 选项，并且不相关的早期答案永远不会发出新请求。

显式产量批次必须符合任何请求者深度。普通的嵌套波排除仍然存在：没有生成批次的嵌套运行使用现有的后代解决路径。顶级 cron 排除也仍然存在；为 cron 会话启动独立的请求者-解决轮流将与其调度程序拥有的延续竞争。

## <a id="invariants"></a> 不变量

注册表持久性所有者对每次运行的突变进行序列化，按排序顺序接纳多运行批次。同步计划在准入后读取当前不可变的已发布行并返回替换行或删除。首先进行异步准备；该计划在提交之前会重新检查执行、取消、请求者和队列所有权。回调保留其观察到的所有权并唤醒等待过程中的进度。他们仅从自己承认的出版物中提出这些观察结果。

SQLite 工作线程在写入之前比较行版本摘要。外部更改通过读取工作线程刷新受影响的行并重新运行计划，最多尝试三次。只有确认的提交才会发布常驻行并通知读者。未知的写入结果会隔离这些行，直到从存储中恢复为止。终端行及其符合条件的会话状态事件一起提交；等效的重复终端回调保留进行中的清理权限。这不会更改架构或更新格式。

进程本地回调所有权在元数据发布后仍然存在。替换网关下的恢复通过同一行所有者获取新的运行时化身，因此来自关闭网关的回调无法解决恢复的唤醒问题。

- **一个完成所有者。** Yield 在关闭旧执行之前转移所有权。确切的轮次和子批次的现有可见最终收据可以防止重新装备已履行的义务。批量结算成功，该代人退休；重复的回调无法再次完成它。
- **没有恢复权限。** 存储的运行 ID 和出处都不会恢复关闭的执行。继任者通过正常的网关准入并获得新的执行权限。采用保留任务沿袭，而不是旧工具、批准、渠道或工作人员回调。取消、重置和业主更换保留现有的入场和清理门。
- **Scoped automation management.** An authenticated Control UI administrator's
  explicit yield can transfer automation management to its verified requester
  continuation. The registry captures the live authority before yield, promotes
  it after the whole batch persists, and binds fresh management grants to the
  admitted successor. It never transfers automation creation, old grants, or
  direct-user identity. The handoff stays process-local and is revoked by a new
  direct user turn, cancellation, session reset or archive, and Gateway restart.
  After the successor binds its run scope, that scope owns the entitlement until
  it closes. Retiring the delivered child batch cannot revoke a still-running
  requester. A new direct user turn retires the automation entitlement, not the
  child batch’s separately retained completion source. Valid results can still
  return under live original custody or the System baseline; they never borrow
  the new turn’s identity or permissions.
- **Completion-source custody.** Registration retains the live operator source
  separately from execution. Individual delivery uses that live custody when
  available, not the async caller that later schedules cleanup. A settlement batch
  retains custody only when every member has the same live operator source and
  permission ceiling. Missing, revoked, or mixed custody uses the System write-only
  baseline; it does not refuse delivery or borrow a sibling's permissions.
  Committed settlement, retirement, or source/Gateway revocation releases custody;
  provisional writes and same-task replacement cannot drop it. Cancellation-only
  notices without retained custody keep the independently admitted cancellation
  caller. An explicit delivery redrive captures its newly admitted caller while live
  and transfers custody only after the new delivery generation commits; it does not reopen the
  expired source. Restart still admits a
  fresh recovery owner rather than reviving the previous process capability.
  Settlement cohorts use the host-only binding to the current requester agent and
  session key, regardless of the recorded store path, also after a reset or a
  compaction successor. This lets a guest's own
  yielded session resume under its existing session-write scope without granting
  `operator.write`. Copied request fields cannot supply the host-only binding.
- **稳定的受众。** 嵌套唤醒使用内部传递。针对实时 `sessions_yield`-paused 行的结算延续采用该行；不相关的会话间消息不采用该行。从控制父级到其暂停的本机子级的普通 `sessions_send` 通过与显式 `mode: "resume"` 相同的确切代准入所有者来恢复现有任务。任务拥有的完成仍然是唯一的结果交付路径。显式的 `mode: "followup"` 保持单独的活动跟踪，并保持子项的原始结果或待处理的产量不变。指定新请求者的显式插件后续程序将继续创建自己的交付义务。暂停发布前承认的默认交付后续在暂停发布时接收暂停行的请求者、完成托管和结算义务；受请求者约束的后续人员保留自己的交付。
- **固定批次排序。** 冻结运行 ID 已排序。调查结果使用创建时间、完成时间和子会话身份作为决定因素。被取代的子行被排除在外。批次身份包括请求者身份、子 ID 和产量生成。
- **One input per obligation.** An individual completion, a settled batch, and a
  pause notice each reserve exactly one input on the requester session, keyed by a
  stable reservation ID. The mailbox orders it behind the requester's current
  turn and other waiting input; the registry never waits for the requester to be
  idle. `requesterTurnRunId` identifies the spawning cohort. Whether that turn
  still owns its children is read from the session controller, so a turn that
  ended without transferring them no longer holds their completions.
  Failed announcement preparation retains only the durable obligation; prompt
  assembly does not drain those records into a separate steering queue. Recovery
  retries the same controller reservation, whose confirmed consumption settles
  delivery. An unconsumed input remains owed across requester or Gateway failure.
- **Retirement is an event.** Kill, Stop of a paused or queued child, child
  session deletion, and requester reset or deletion retire the child's owed
  inputs. A retired member is terminal, so it never holds its siblings'
  continuation. The parent hears of a retired child exactly once. A yielded
  cohort resolves into exactly one continuation: when its last member settles or
  retires, the parent is woken once, and the continuation names each child that
  ended without a result. Any other child reports its stopped outcome through
  its own completion, with no output. A kill is confirmed once the killed run's
  operation settles and its kill owner finishes. A yield claims only children
  that still owe a completion; with none left, `sessions_yield` reports nothing
  pending.
- **The requester that already knows is not woken.** A non-yielded wave whose
  results were all confirmed delivered retires without another continuation,
  regardless of its size. A mixed wave delivers only its undelivered results;
  already delivered children are referenced in one short line without their
  payloads. An explicit `sessions_yield` still owes one continuation, using the
  same rule even when every result was already delivered, but that continuation may finish silently without missing-answer recovery when no member still needs delivery or restart reconciliation.
  Restart-interrupted children still need reconciliation: their retained partial
  results remain in the continuation if delivery predates the interruption. A
  confirmed delivery of the interruption notice satisfies that obligation.
  The unfinished-child roster is independent of result delivery and includes
  only children whose captured requester identity still matches.
  A Stop, reset, or deletion
  of the parent itself retires its children without a report. So does a kill
  that lands while the parent's own turn still holds the child. Descendants of a
  stopped child are retired without a report to that child. The registry does not
  record who issued a Stop, so a user Stop of a child while its parent's turn still
  holds it is not reported to that turn either.
- **Descendant settlement.** Active descendants resume settlement through
  completion events, without periodic wake retries or retry-state writes.
  A wave that owes no requester continuation retires before waiting on other
  descendants. In particular, an entirely delivered wave without a yielded
  continuation does not retain a wake behind running siblings. Delivered members
  remain owned by a mixed or yielded batch until it settles, but their payloads
  are not delivered again.
  A frozen batch with terminal descendants whose delivery remains unresolved
  gets one fallback timer, five minutes after the latest recorded completion
  in the batch's descendant tree. Settlement events can release the wait
  earlier; restart does not recharge it. The fallback delivers the finished
  batch with an explicit notice that a descendant result remains undelivered.
  Historical failure records remain available. This deadline bounds waiting
  for descendant delivery, not the lifetime of the batch's controller input.
- **Retained delivery outcome.** A waiting controller input has no separate
  announcement expiry or retry counter. An unavailable requester, preparation
  that cannot yet run, or unsettled descendants leave the durable obligation
  owed; owner lifecycle and readiness events re-evaluate it. Once an attempt has
  an observed terminal delivery outcome, the registry settles that outcome
  without resending an ambiguously committed result. If persistence fails, it
  retains the observed receipt and retries bookkeeping, not the send. The
  same rule covers private parent completions resumed by restart recovery:
  their captured successful result settles the original input, including a
  silent result, without starting another requester turn. Failed or missing
  recovery evidence does not establish successful consumption.
  Before that result exists, the original private completion owner resumes its
  interrupted input; its own pending recovery claim does not block the replay.
  The outbound durable delivery queue keeps its own transport retry policy.
  Delivery bookkeeping for executions that ended before the current batch's
  earliest child was created cannot block its continuation.
  After a restart, saved interrupted results finish their own cleanup even if
  the child session has since run a newer task. That cleanup releases the older
  mailbox reservation without changing the newer task's session or execution.
  A private handoff's observation timeout does not cancel the underlying Gateway
  turn. When the Gateway reports that turn as
  in flight, settlement observes the same request without spending failure
  attempts or discarding the child results. Gateway admission and execution
  retain their own timeouts; explicit cancellation still stops the turn.
  Findings are capped at 4,096 characters, individual
  results at 512, and route notices at 1,024. The continuation's idempotency key
  is stable, so a restart re-reserves the same input; it does not assert global
  exactly-once delivery across Gateway restarts.

## <a id="progress-after-yield"></a> 良率后进度

Yield 关闭旧的执行，而不是委托的工作。当回合将保持沉默时，共享回复管道可以发送等待确认。本机子代理注册表保留完成义务并通过其接受的完成路径唤醒请求者；进度文本并不能证明孩子已完成或其结果已交付。

A later turn can supply an explicit waiting acknowledgment while an earlier
turn's active child completion is already armed. The acknowledgment ends only
the current turn; it does not claim the child again or rearm its completion.
Without an acknowledgment, or when the earlier children are paused or have no
armed wake, `sessions_yield` reports the pending work and leaves the turn active.
If that turn already delivered its reply through the message tool and at least
one earlier child is active with an armed wake, the runtime ends the turn at the
`already_pending` result instead, because that wake resumes the session. Paused
or unarmed children resume nothing, so their result always leaves the turn
active for the model to act on.

当结算通过自动通道传递恢复顶级父级时，OpenClaw 在继续执行时保持通道的输入指示器处于活动状态。该指示器在执行开始后启动，而不是在准入排队时启动，并在调用解决、取消或失去其所有者时停止。它遵循 `typingMode: "never"`，使用 `agents.defaults.typingIntervalSeconds` 刷新节奏，并且需要通道类型支持。私有和嵌套延续不会将活动发送到外部通道。此活动信号不会更改配置的消息队列模式或恢复单个工具进度消息。

On Telegram and Discord, a confirmed `progress` draft can stay with the yielding
turn's announcing children instead of the waiting acknowledgment. The channel keeps
rendering, throttling and deleting it; the native registry only forwards child
status and prepared operation names (never child prose, commands, arguments or
results). Telegram keeps public task state visible with the detailed tool log
disabled. Discord retains the human-readable work message without lifecycle
rows unless `streaming.progress.toolProgress` is enabled. A resumed parent that
yields again keeps the same draft for its new children. The draft is deleted when
the settle wake completes the last tracked cohort (final, `NO_REPLY` or terminal
failure) or when stop or reset cancels the children. It is process-local: a
Gateway restart does not revive it. Other channels keep the waiting
acknowledgment. A yielded turn still does not start a separate task or flow
projection.

[进度卡](/tools/progress-card)保持持久会话状态。随着工作的进展和孩子结果返回，家长会更新自己的卡。通过 [ 子代理命令 ](/tools/subagents/slash-command) 和会话历史记录检查本机子状态或保留的消息。保存的卡片和存储的消息 ID 均不授权新的执行或传送。

Cron 在开始有界合成宽限期之前会观察注册表的后代结算边界。在最后一个工人结束和后继者进入之间，产生的任务仍然处于待处理状态；在 cron 选择最终结果之前，后继者及其完成交付必须得到解决。执行等待、结算观察和综合共享现有的后续截止日期并在 cron 取消时停止。挂起或永久失败的子传递保留了注册表的终端语义，允许 cron 的现有回退策略解决计划结果，而无需重试该传递。

有关工具行为，请参阅 [Subagents](/tools/subagents#tool-sessions_yield)；有关通道演示，请参阅 [Progress Drafts](/concepts/progress-drafts)。
