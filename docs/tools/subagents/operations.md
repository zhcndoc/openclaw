---
doc-schema-version: 1
summary: "子代理队列通道、重新启动恢复、停止范围和站立限制"
title: "子代理并发、恢复和停止"
read_when:
  - "您正在调整子代理并发性或调查交付积压"
  - "网关重新启动中断了子代理运行"
  - "您需要 Stop 和 /stop 的确切范围"
---

## <a id="concurrency"></a> 并发

每个生成会话都有自己的普通子代理的进程内队列。设置 `agents.defaults.subagents.maxConcurrent` 限制该会话的并发子运行（默认 `8`）。独立会话具有独立的预算，因此一个繁忙的会话不会占用另一会话的子代理插槽。嵌套协调器的子级使用该协调器的预算，而不是其父级的预算。

该预算属于孩子的直接 spawning/controller 会话。更改子项的完成位置不会将其执行转移到另一个会话的预算中。接受的运行在执行限制队列之上，直到有可用槽为止。

[Swarm](/tools/swarm) 收集器子级 （`collect: true`） 使用专用的 `subagent:swarm:<schedulerGroupKey>` 通道。它的上限是组的已解析 `tools.swarm.maxConcurrent`（默认 `32`），独立于父级的普通 `subagent:<immediate session>` 通道。来自同一父代的普通生成可以在其群体通道已满时开始。由收集器生成的普通子级使用该收集器自己的会话通道。每个运行的收集器需要一个模型流和一个代码模式工作隔离；调整网关资源的 Swarm 上限。

`maxChildrenPerAgent` 是每个会话中活跃儿童的单独入场限制（默认 `5`）；增加执行并发度不会提高该限制。收集器准入改为使用 Swarm 的 `maxChildrenPerGroup`（默认 `50`）和 `maxTotalPerGroup`（默认 `200`）；提高执行并发度不会提高任一组限制。 [Codex 原生子代理](/plugins/codex-harness) 使用 Codex 自己的调度程序并独立于这些 OpenClaw 队列进行限制。

When a session reaches its active subagent limit, web chat shows the count on
the launch row and tells you to wait for a subagent to finish before retrying.

暂停的完成交付不会阻碍新的工作。本机子代理、ACP 会话和可见会话保留其正常的活动运行限制和授权检查，与交付积压无关。

If a completed child's ownership changes while a reply reactivates it, that
continuation ends with a normal error before the model starts. Your message stays
in the child session's history, and the current child owner remains unchanged.
Inspect the session before sending another instruction.

当交付积压达到 25 时，OpenClaw 会发出警告。在网关进程中，未更改的积压计数不会在每次扫描时重复发出警告。计数变化等于或高于 25，或者恢复后返回到该阈值，会产生新的警告。待办事项大小不会丢弃结果或改变其保留。

When completion delivery expires while the requester is busy, OpenClaw hands
the result to a later requester wake. If that wake also ends without delivering
it, the delivery is recorded as failed right away instead of staying suspended;
the result and the earlier blocked-delivery notice are kept.

A suspended delivery expires after seven days. The warning records its run and
session identifiers, original delivery error, and suspension time. Expiry ends
automatic delivery; it does not turn a successful child execution into a failure.
A required parent completion that expires also records the visible failure notice
in the requester conversation, so ending delivery is never silent.
For a retained run, `/subagents info <runId>` shows the captured result, discarded
delivery status, and original error, even after the run leaves the recent list.
Inspect that result or available child session history and ask the requester to
continue. Cleanup and retention still apply: `cleanup: "delete"` can remove the
run, and hidden session cleanup can remove its transcript. Expiry does not promise
that deleted results remain recoverable.

## <a id="liveness-and-recovery"></a> 活跃性与恢复

OpenClaw 不会将 `endedAt` 缺席视为子代理仍然活着的永久证据。当读取进程可以验证当前执行所有者或确切的排队收集器预留时，无论年龄如何，未结束的运行都会继续计数。仅保留元数据并不能在另一个进程中建立所有权。在过时运行窗口（2 小时，或配置的运行超时加上较短的宽限期，以较长者为准）之后，其他未结束的运行将停止计数为 active/pending。这些保留的计数管理 `/subagents list`、状态摘要、后代完成门控和每个会话并发检查；它们并不能证明执行者还活着。

Normal completion uses that execution's wait or lifecycle result, then follows
completion delivery and retry. A collector that yields retains its terminal timing
and reply even if a later turn advances the child session. Retained routing
metadata does not keep the child running.

When a hidden sub-agent's task ends (it finishes, fails, times out or is stopped),
OpenClaw stops the processes it still runs: `yieldMs` commands, `background: true`
services and processes its commands left running. A sub-agent waiting in
`sessions_yield` keeps the commands it waits on. Use `durable: true`, or start the
service from the parent session, to keep a service after the sub-agent ends.
Visible spawned sessions keep their processes until reset, delete or archive.

A graceful Gateway shutdown records the top-level requesters of running children,
then cancels the children through the ordinary abort path. Children that owe a
completion retain their error outcome for delivery after startup, including when
their requester has already finished its turn. Shutdown alone is not a requester
cancellation. Shutdown clears a live child's pending Stop and records the child as
killed, unless its run deadline expired before Stop. In that case it records a timeout.
Root requesters with interrupted work receive the standard resume input; children
are not independently resumed.
Recorded spawn ancestry includes visible spawned coordinators and workers: their
running descendants contribute to the original root even after its own turn ends.
An ordinary conversation contacted through `sessions_send` keeps its own restart
recovery; receiving a message does not make it a spawned child.

Startup also repairs pending `Gateway stopped` completions written by older
Gateways as quiet kills. These interrupted runs retain an error notice for the
requester; an explicit Stop or an already delivered outcome is not reopened.

Completion turns retain processing receipts so a transient failure before the
requester consumes the outcome can retry. An intentional Stop or a completed
receipt still prevents replay.

The parent uses its transcript and the existing sub-agent tools to inspect prior
work, then can send a fresh instruction to a retained child or spawn a replacement.
Check whether files or external actions already changed before repeating work.
New execution uses current authority and the session's current tool policy.

Finished results route to the current requester agent and session key, even if the
recorded session store path changed. Delivery retains live same-source operator
custody when available; missing, revoked, or mixed custody uses the System
write-only baseline instead of refusing the result. A temporary Gateway
access-policy outage still leaves delivery owed for retry. Explicit Stop and
requester deletion still retire the selected completion obligations.

If a requester wake is refused because the child's completion owner changed,
that attempt yields to the current owner. The completion stays owed and the registry
re-evaluates its retained wake. The same requester and wake generation can still
record a result already delivered after child cleanup. A yielded
child's pause notice also settles if a resumed sibling changes the batch's run IDs;
the notice belongs to that child, while the batch still waits for final results.
The registry owns recovery of unconsumed requester-settle results, including markers
for an earlier cohort or retry. Startup clears those restart markers instead of
starting a competing requester turn under the old run's operator authority. Once
the result is committed to the requester transcript, the Gateway owns restarting
that interrupted turn from its saved conversation; the registry does not replay
the completion input.
Completions from different operator invocations use separate settle wakes, each
with its own retained authority. Sandbox setup failures and an unavailable Gateway
leave uncommitted results owed for retry. Results already committed to the
requester transcript are not replayed.

A crash or `SIGKILL` cannot write a shutdown marker. Startup can still resume an
eligible root requester from its persisted run identity in the immediately preceding
Gateway lifetime. Children do not resume independently. If the worker marked a
saved answer as final for that run before the crash, the Gateway marks the run
complete and delivers the answer to its waiting parent. If reading the child's
transcript fails, the Gateway retries the read once.

Without a confirmed answer, the Gateway closes its local run and wakes the parent
with an interruption notice. The parent's status line shows
`status=interrupted; execution=unknown`. For a collector, `agents_wait` returns
`interrupted`. The parent chat identifies the affected child even when the tool
output is truncated.

The retry does not rerun the child, send a second completion, or deliver partial
output. Recovery preserves the visible transcript it checked. An explicit
`cleanup: "delete"` still applies to the child session. An ordinary steer still
cleans up the previous run's recorded transcript target when the replacement no
longer uses it.
The terminal notice waits for fresh requester authority after startup; it cannot
use the previous Gateway's retired custody.

An external worker can keep running or finish while the Gateway is down.
In the parent chat, check `/subagents info <runId>` and
`/subagents log <runId> 20`. If the result is missing, check the original
worker and any changes it made before repeating the task. A stopped
execution is not a yielded pause, and a replacement does not inherit workspace or
publication ownership. If the root cannot resume, send a new message to continue.
Reversible suspension does not mark or cancel children.
See [Restart recovery](/gateway/restart-recovery).

Registry hydration, resource cleanup, and normal retention remain separate from
execution resumption. Persisted records alone do not prove a live executor, grant
permissions, or launch another model turn. Already-produced outbound messages and
media keep their delivery queue.

When shutdown begins, an active retention sweep finishes its current cleanup
instead of draining the entire expired backlog. Remaining run records stay saved
for cleanup after restart, including partially cleaned collector groups.

Large eligible backlogs yield to other Gateway work between batches of runs.
Each run's ownership is rechecked before acting; completion, cancellation, and
retention decisions keep their normal order and deadlines.

当分离清理尝试记录 `subagent cleanup finalize failed` 时，其重试在当前网关进程中使用有界退避。如果这些重试已用尽，则运行仍会被记录，但清理不完整；检查警告以确定失败的操作。不相关的子代理完成不会重新启动失败的清理或重置其重试预算。后代完成仍然会唤醒当前等待该工作的请求者祖先。这些清理重试与 [ 完成交付 ](/tools/subagents/announce) 是分开的。

When required registration has an unknown outcome or retained registry state
forbids deleting the child session, a Gateway-hosted ordinary spawn's error keeps
the child's session and run identifiers. If the first cancellation attempt also
fails, the error reports unconfirmed termination and whether Gateway cleanup was
scheduled. The Gateway makes at most one tracked follow-up cancellation attempt,
rechecking the exact run owner before dispatch. If termination still cannot be
confirmed, it logs a warning and keeps the child's admission slot until the
child controller retires or Gateway shutdown takes over. The child session stays
intact. Provisional cleanup runs once; a failed collector launch keeps its FIFO
slot when its failure cannot be settled, until shutdown.
Cleanup already in progress remains joined. Inspect the retained child and
cleanup error before retrying the spawn.

<Note>
如果子代理生成失败且网关 `PAIRING_REQUIRED` / `scope-upgrade`，请在编辑配对状态之前检查 RPC 调用方。当调用者已经在网关请求上下文中运行时，内部 `sessions_spawn` 协调正在调度，因此它不会打开环回 WebSocket 或依赖于 CLI 的配对设备范围基线。网关进程外部的调用者仍然使用 WebSocket 回退作为 `client.id: "gateway-client"` 和 `client.mode: "backend"` 通过直接环回共享 token/password 身份验证。远程调用方、显式 `deviceIdentity`、显式设备令牌路径和 browser/node 客户端仍然需要正常的设备批准才能进行范围升级。
</Note>

## <a id="stopping"></a> 停止

An explicit Stop targeting a parent run cancels the children associated with that
run and their descendants, including ordinary sub-agents and [Swarm](/tools/swarm)
collectors. Successful cancellation keeps selected queued collectors from
starting while running children stop. Exact-run cancellation does not cancel
unrelated turns or clear unrelated session-wide queues. A stopped child keeps the
text it had streamed in its own session history, like any stopped reply (see
[Stop semantics](/concepts/session-controller#stop-semantics)).

The caller's authority to stop is checked once, while the Stop selects its runs.
A caller who loses control before then is refused and nothing stops. After that
the Stop finishes, even if the caller loses control or the Stop itself ends the
parent turn that started it. The revocation applies to the caller's next request.
Cancelling a queued follow-up by its `runId` removes only that follow-up; the
active run and other queued follow-ups in the same session continue.

Once Stop records its kill claim, a session reset, rotation, or removal does not cancel that
Stop or require a retry. Stop finishes the claimed original run and joins its
captured execution. It does not stop a successor run or update the replacement
session's status or abort marker. A new Stop selects its own current target.

每个新注册都会将其选择的所属代理记录为 `childAgentId`，包括代理限定的子密钥和原始子会话身份。如果可见生成的创建收据省略了该标识，则生成将报告子项错误并运行标识符，而不是接受无法交付的子项。在重试之前检查保留的子项；不要产生替代品。

After a completed task, an ordinary human turn in the same retained child starts
a new task using the child identity admitted for that execution, including after
an administrator resets the session. Input acknowledgement alone does not replace the task owner.
Previous tasks retain their original identity; paused and interrupted task
continuations keep their existing task custody.

具有有效代理资格密钥的历史记录保留记录的所有权，无需迁移。显式所有者必须同意密钥的命名空间。当前的默认设置和请求者的代理从不提供缺失的子所有权。

Child-session mutation requires both recorded ownership and the original child
session incarnation. An explicitly selected run whose owner is unresolved or whose
recorded incarnation conflicts with the current session
returns `found: true`, `killed: false`, and an explanation without touching child
work. Bulk cancellation reports unresolved members and continues independently
authorized siblings. Inspect the retained run and original execution evidence;
do not bind it to whichever session currently occupies the same key. Unresolved
child-session cleanup obligations are not guessed after ordinary cleanup deadlines.
Child authority has three states: verified, legacy-unverified, or mismatch.
Legacy-unverified records have resolvable child and requester owners but lack the
original session identity or lifecycle revision. They can settle, deliver,
finish cleanup bookkeeping, resume, and stop under the authorized requester.
Legacy Stop cancels the exact task and its registered execution, when available;
it does not guess which current session or successor to interrupt.
OpenClaw suppresses child-session mutations, including
deletion, reset, and transcript cleanup. Missing historical identity is never
backfilled. A conflicting recorded identity remains a mismatch, not a legacy exception.

当代理共享原始密钥时，注册表子查找将使用记录的所有权。终端事件和会话计时更新使用相同的子所有者。原始密钥查找需要明确的所有者。未知记录仍然可以通过运行 ID 检查，但不能取代拥有的运行或授权子操作。

明确拥有的原始密钥子级仍然会完成并唤醒其请求者。他们记录的代理还负责浏览器清理，因此成功的清理可以完成与代理合格的子密钥相同的簿记工作。

停止还会取消所选工作的待完成继续，即使子项已经完成也是如此。取消完成轮次会停用其匹配的子批次，因此自动交付重试无法在新运行 ID 下再次启动它。捕获的子结果及其执行结果保持不变；您可以检查它们或随后发送新的指令。

父 Stop 还会耗尽其选定的本机子级保留的普通命令，即使在模型执行完成后也是如此。已完成的子成绩仍保持完整状态；命令清理不会将取消的模型运行添加到结果中。故意以 `background: true` 开头的命令保持独立。当实时命令延续在另一个会话中运行时，它会保留原始请求的子所有权。 Stop 仅选择该请求所绑定的本地子代，而不会影响新的人类工作和替代子代。在延续完成并且其通知已被消耗之后，新的会话停止仍然可以选择那些子级。它使用当前原始会话的权限和生成；在该请求的活动、进程和事件所有权结束后，历史精确运行停止不会重新获得权限。

对于网关调用方，带有 `runId` 的 `chat.abort` 使用此精确父范围。 `sessions.abort` 和 `runId` 也以运行为目标。当它在没有聊天控制器的情况下解析恢复的本机运行时，仅当捕获的活动父级接受“停止”时，它才会取消子级；拒绝或不活跃的运行结果，包括已经最终确定的父母，会让这些孩子独自一人。

Sending `/stop` in the requester chat has broader scope: it aborts requester
session work, clears its queues, and cancels its active child tree. Session-wide
`sessions.abort` also requests descendant cancellation; clearing queued follow-ups
requires `clearQueued: true`. A `chat.abort` without a `runId` cancels the children of
the runs it stops, including an invited participant's own runs. Children that an
earlier, finished turn started keep running; `sessions.abort` and `/stop` stop those
too. These operations retain their normal authorization checks.

A typed `/stop` sent through `chat.send` stops the work of the chat as it is
when the Gateway receives it. It does not compare the sender's leaf or session id.
Work that starts after the Stop, including a replacement conversation and its
children, is not cancelled and needs its own Stop request.
The cancellation result waits for pending child-session metadata writes before
checking that the original session still owns the outcome.

Stopped children never deliver their own completion, so an explicit Stop that
cancels running children (`/stop`, a session-wide `sessions.abort`, or an
exact-run `chat.abort` / `sessions.abort`) queues one system notice for the
parent session. The notice names the canceled sub-agents and the kind of Stop
that ended them. It does not start a turn; the parent reads it on its next turn,
so the agent knows those sub-agents will not report back and can inspect their
sessions before continuing.

不完全取消会被报告为错误，而不是完全成功。 `/stop` 报告实际停止和失败的子项计数。如果稍后清理失败或替换父级，则已提交的子级取消仍保留在停止计数中。清理错误仍然可见；替换运行需要其自己的停止请求。检查剩余的本机子代理运行 `subagents` 并重试取消它们；请求确认并不意味着所有运行时清理都是即时的。

在普通父级完成、屈服或超时后，接受的子级保持独立。这些事件不会自动取消。

## <a id="limitations"></a> 限制

- Direct announce attempts are best-effort. Stored task records and results survive, but an execution or completion turn is not replayed after restart; the root requester reconciles them.
- 子代理仍然共享相同的网关进程资源；并发上限适用于每个生成会话或 Swarm 组，而不是总网关并发数。
- 当接受启动时，`sessions_spawn` 返回 `{ status: "accepted", runId, childSessionKey }`，而不等待子任务完成。云工作者生成可以在返回此收据之前等待配置。
- OpenClaw sub-agent context only injects `AGENTS.md` (no `SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md`, or `BOOTSTRAP.md`). Its `## Tools` section carries environment-specific notes. Codex-native subagents can inherit the parent thread's developer instructions, which include shared persona, skills, and memory guidance; a selected personal `users/<profile-id>/USER.md` overlay stays parent-only and is not inherited.
- 默认情况下，通过深度 `5` 启用递归生成。设置 `maxSpawnDepth` 从 `1` 到 `5` 以降低边界。
- `maxChildrenPerAgent` 限制每个会话的活动子级（默认 `5`，范围 `1-20`）。

子代理生命周期警告在文件日志中保留错误名称、消息、代码和完整堆栈；控制台输出包括前六个堆栈行。直接公告和请求者解决重试警告还包括请求者和传递幂等密钥，因此可以在不记录消息内容的情况下跟踪重试。
