---
doc-schema-version: 1
summary: "自动化运行时模型、运行生命周期以及将重复作业提升到计划中"
read_when:
  - "决定自动化是否适合预定的工作负载"
  - "调试运行生命周期、追赶或任务协调"
  - "将重复的请求转化为存储的时间表"
title: "自动化如何工作"
sidebarTitle: "他们如何工作"
---

网关调度程序如何运行作业、在运行之间保留什么以及重复的请求如何成为存储的调度。 [Automations](/automation/cron-jobs) 指南的一部分。

## <a id="how-automations-work"></a> 自动化如何工作

- 自动化在 **Gateway 进程内部**运行，而不是在模型内部运行。Gateway 必须处于运行状态，计划任务才会触发。
- 任务定义、运行时状态和运行历史会持久化在 OpenClaw 的共享 SQLite 状态数据库中，因此重启不会丢失计划任务。
- 自动化运行记录在 cron 运行历史记录中。
- A run-now request is authorized when it is queued. If it targets the requesting conversation, it starts after that turn ends, using the job's current scheduled authority. Removing or disabling the job before launch still stops it. Skipped runs and failures before agent execution add a notice to the owning conversation with the reason and the next step.
- A scheduled job targeting `session:<key>` waits for that conversation to be idle before it starts, regardless of how the job was created.
- A started scheduled run finishes under the configuration it started with; configuration reloads apply to the next run. A relevant policy change before execution can re-admit the same occurrence up to twice with a short backoff and fresh authority. Cancellation and revoked job or source authority still end a run, and are not replayed by this policy retry. Registered bootstrap hooks count as the start of execution even when bootstrap is later skipped.
- Main-session system events use ordinary session admission and remain running until the exact turn settles. A restart before adoption records one interrupted failure; it does not report success or replay the reminder.
- A running automation can remove itself through its scoped automation tool and still finish its final reply. Removing or disabling it from another turn, or pressing Stop, still cancels the active run. Explicitly disabling an already-paused job also cancels a manually forced run; unrelated edits leave that run alone.
- Agent、命令和脚本作业将其结果写入接收它的聊天或主题，包括不创建对话的作业。不同的传递目标得到结果而不是创建聊天；如果没有外部路由，则创建会话会接收它。执行上下文保持独立。请参见 [ 自动化交付 ](/automation/cron-jobs/delivery)。
- 一次性作业 （`--at`） 在成功完成后自动删除：已确认交付、未请求、有意抑制或明确尽力而为。失败或未知的所需交付将保留禁用的作业以供检查，而无需重放有效负载。通过 `--keep-after-run` 也能保住成功的工作。
- Per-run runtime budget: `--timeout-seconds` when set. Otherwise, isolated/detached agent-turn jobs are bounded by the scheduler's own 60-minute watchdog; command jobs default to 10 minutes, and script payloads default to 5 minutes. This scheduler deadline is independent of the per-model-attempt budget (`agents.defaults.timeoutSeconds`, default 48 hours): starting a fallback does not reset it. Setup, execution, and delivery count toward this deadline, including stalls that never report runner startup. Explicit waits for session or execution lane capacity pause the budget; admission resumes the remaining time.
- On Gateway startup, overdue jobs that require agent execution are rescheduled instead of replayed immediately, keeping model/tool execution out of scheduler startup. This includes migrated monitors and main-session system events. Startup catch-up delays survive label or payload-content reconciliation and another restart; changing the schedule starts a new scheduling decision.
- Jobs whose agents are still preparing remain queued without blocking healthy agents. They resume when their Gateway's preparation finishes.
- Up to eight jobs run at once. While all eight are busy and more are due, each time the queue is drained (when a run ends or a job comes due) it starts one more job if at least 1 GiB of memory is free, up to 16. The reading is Node's available memory, which counts a container's memory limit. Running jobs are never stopped, and condition checks do not use these slots.
- A provider rate limit or overload can pause extra runs for that provider when automation and hook turns sharing its budget hold more than eight agent sessions. The eight default slots stay available. When a job resolves to a provider in backoff and needs an extra slot, its occurrence waits without holding a slot or repeating a completed condition check. Jobs using other providers and command or script jobs can use the free slot. Running jobs continue, and an extra run that falls back to another provider counts against that provider from then on. Running jobs fill freed default slots first, so only work above that floor uses extra slots. Each quiet minute restores one extra slot for the provider at the next queue drain. A Gateway warning records each reduction, and a restart clears the backoff.
- A scheduled occurrence of a job that runs inside the conversation that created it (`session:<key>`) waits until that conversation is idle. While it waits it stays queued and holds neither a run slot nor a condition check, so other jobs keep running.
- A timed job deferred before execution retains its pending occurrence and retries after 30 seconds, doubling the delay up to five minutes. Waiting does not occupy a running slot or change the previous run's outcome. Job state records the reason, when waiting began, the attempt count, and the next retry; the Automations page shows a warning after five deferred attempts. Retries replace the episode's unstarted receipt instead of appending skipped receipts. A restart preserves the wait, and completion (including a condition check that does not fire), cancellation, or a scheduling change clears it.
- 在成功或跳过的计划运行期间传递的 Cron 槽在重新启动时不会重播。该轮比赛结束后错过的位置仍然有资格追赶。强制运行仍然保留其预定发生的情况。
- On a normal scheduler tick, cron jobs can recover a missed slot even if their stored next-run time is in the future, unless `cron.skipMissedJobs` is enabled. This recovery does not wake an otherwise idle scheduler before its stored deadline.
- 当正在运行的网关在截止日期后唤醒时，cron 工作线程会使用其存储的截止日期和运行请求合并错过的计时器滴答声。 Worker拥有调度、队列容量和持久结果；网关启动已提交的请求并在关闭期间加入工作线程。
- 如果您从系统 cron 或其他外部调度程序驱动 `openclaw agent`，请用硬杀升级来包装它，即使 CLI 已经处理 `SIGTERM`/`SIGINT`. 网关支持的运行要求网关中止接受的运行； `--local` 运行时得到相同的中止信号。对于 GNU `timeout`，优先选择 `timeout -k 60 600 openclaw agent ...` 而不是普通的 `timeout 600 ...` — 如果过程无法及时排出，则 `-k` 值是后挡板。对于 systemd 设备，在最终终止之前使用带有宽限窗口 （`TimeoutStopSec`） 的 `SIGTERM` 停止信号。在原始网关运行仍处于活动状态时重复使用 `--run-id` 会将重复项报告为正在运行，而不是开始第二次运行。

<AccordionGroup>
  <Accordion id="isolated-run-hardening" title="隔离运行强化">
    - Scheduled runs have their own execution lifetime from admission through result persistence and cleanup. Timer ticks, startup catch-up, and event-source watchers do not inherit the request state of the conversation that created or updated them. Manual run requests require current caller authority through durable enqueue; accepted runs launch under the job's scheduled authority and final eligibility checks.
    - Isolated 在完成时为其 `cron:<jobId>` 会话运行尽力而为的密切跟踪浏览器 tabs/processes，并通过主会话和自定义会话运行使用的相同共享拆卸路径处置为作业创建的任何捆绑 MCP 运行时实例。清理失败将被忽略，因此运行结果仍然获胜。
    - 当后代子代理正在运行或其完成交付处于挂起状态（包括保留扫描期间）时，A 运行的连续会话保持可用，因此清理无法搁浅其结果。
    - An isolated run is one-shot. It waits for its spawned subagents, because their output is the run's output, and it receives a background command's result only when it calls `sessions_yield` on that command. The run does not wait for commands still running when it ends. The run history names them in its diagnostics, and their later exit starts no turn (use `process log` to read it). Deleting the run session after the run (`deleteAfterRun`) stops them. After the run ends, the Gateway refuses any new turn on its run session with `cron run has ended; inspect the result in its run record`.
    - 具有有限自动化自清理授权的隔离运行可以读取调度器状态、仅包含自身任务的经过自我筛选的列表，以及该任务的运行历史，并且只能移除自身任务。
    - Isolated 运行防范过时的确认回复：如果第一个结果只是临时状态更新（`on it`、`pulling everything together` 和类似提示）并且没有后代子代理仍负责最终答案，则 OpenClaw 会在交付前重新提示一次实际结果。运行总数包括两个已完成的提示，按各自的模型定价；会话上下文的使用仍然反映最终的模型请求。
    - 结构化执行拒绝元数据（包括节点主机`UNAVAILABLE`包装器，其嵌套错误以`SYSTEM_RUN_DENIED`或`INVALID_REQUEST`开头）被识别，因此被阻止的命令不会被报告为绿色运行，而普通的助理散文不会被误认为是拒绝。
    - 即使没有回复有效负载，Run 级代理故障也会被视为作业错误，因此 model/provider 故障会增加错误计数器并触发故障通知，而不是将作业清除为成功。
    - 当任务达到 `timeoutSeconds` 时，调度器会中止运行，并为其提供一个短暂的清理窗口。如果运行未能排空，Gateway 所有的清理机制会在调度器记录超时之前，强制清除该运行的会话所有权，从而避免排队的聊天工作被卡在过时的处理中会话之后。
    - Required preflight memory checkpoints and compaction count as active work, not stalled runner setup. They keep the same per-run wall-clock deadline.
    - Setup/startup 停止会获得特定于阶段的超时（例如 `cron: isolated agent setup timed out before runner start` 或 `cron: isolated agent run stalled before execution start (last phase: context-engine)`）。这些看门狗甚至在外部 CLI 进程启动之前就覆盖了嵌入式和 CLI- 支持的提供商，并且其上限独立于长 `timeoutSeconds` 值，因此冷 start/auth/context 故障很快就会出现。

  </Accordion>
  <Accordion id="run-reconciliation" title="运行对账">
    <a id="task-reconciliation" />

    Cron 拥有自己运行的恢复和历史记录；空的客户端进程并不表明网关运行已停止。

    cron 工作线程记录执行和初次交付结果以及作业状态和历史记录。运行后通知随后发生；通知失败无法撤消记录的结果。

    Restart recovery matches a recorded terminal result to the exact run identity and restores it without running the payload or delivery again. Without a recorded terminal result, an active run becomes interrupted with delivery **Unknown**. An enabled, unchanged, time-scheduled agent-turn job interrupted before delivery gets one fresh retry, including one-shot jobs. The retry restores current job authority and asks the agent to reconcile prior work before continuing; arbitrary interrupted tool effects are not guaranteed exactly once. Possible prior delivery, command/script payloads, and event or process-exit schedules are not automatically replayed. Inspect their history and recipient before retrying manually. An early manual run preserves its separate scheduled occurrence even if it waited past that deadline before starting. The interrupted manual run is still failed and is not retried. A separately rescheduled one-shot keeps its new occurrence.

    Recurring restart retries retain the existing error-backoff floor, and their saved next-run time includes that delay. The interruption does not increase the failure streak. One-shot restart retries retain their short refire delay.

    Stopping a running isolated job (Stop or `sessions.abort`), or deleting or resetting its session, cancels the run; it is not a restart. The run is recorded as an error that names the stop, does not increase the failure streak or send a failure alert, and is not retried. A recurring job keeps its next scheduled run; a one-shot job ends.

    排队的定时请求可以在重新启动后恢复。暂时有效负载丢失的排队手动或事件请求会记录跳过的结果，而不是重建有效负载。赶上限制和延误仍然影响着逾期的日程安排。仅当完成为 `succeeded` 时，最终结果为 `deleteAfterRun` 才会删除作业。

    如果保存了已完成运行的历史记录，但其作业更新失败，则稍后确认的计划或节奏编辑将通过恢复保留其下一次检查。恢复保留完整的历史记录并解决旧的运行，而无需再次执行其有效负载。保存未更改的计划不会改变恢复已完成运行的方式。

    中断的运行在运行历史记录中显示为失败。再次恢复相同的中断不会添加另一个历史条目。

  </Accordion>
</AccordionGroup>

## <a id="promoting-a-repeated-job-into-an-automation"></a> 将重复性工作提升为自动化

大多数自动化应该从代理已经完成的工作开始。当您多次要求基本相同的工作时，代理会提出将其转换为时间表，而不是仅再次运行一次。升级优于从头开始构建作业，因为提案继承了您已经阅读过的运行：您在输出开始按计划到达之前就知道输出是什么样子。

There is no repetition-detection engine and no new stored history. The agent
recognizes the repeat from the conversation itself and checks
`automations(action: "list")` for an existing job before proposing a new one,
so a routine you already created is not duplicated. The prompt includes this
guidance when the automations tool is available and tells the agent to offer
promotion only when its current actions include `list`, `add`, `run`, and
`remove`. Read-only recovery and other restricted tool variants do not support
this workflow. This is model guidance; tool policy and approvals still govern
the actions.

在创建任何内容之前，确认会用简单的文字重申时间表和任务，例如：“每个工作日 07：00 Europe/Vienna，我总结隔夜更新并将其发布在这里。”确认这句话，不是 cron 表达式。

智能体确认后：

1. 创建作业，默认交付到您请求的对话：其通道和线程，或者没有外部路由时的对话提交。
2. 立即在 `force` 模式下与 `run` 一起运行一次，作为可见测试，传递到同一对话，因此您可以在第一次计划发生之前看到真实的输出。
3. 删除作业并告诉您测试是否失败。

The job is created **enabled**, not disabled-pending-approval, and that is a
deliberate safety choice. The scheduler supervises enabled jobs: a failing one
stays scheduled, records the error, and notifies its owner. Nothing supervises a disabled job.
A job left disabled waiting for a confirmation that never arrives is invisible
to every guard, hidden from the default `automations list`, and will never fire
or explain itself — a silent non-outcome, which is a worse failure than a job
that runs and visibly complains.

您的确认仍然会影响创建，因此不会在您背后安排任何内容，并且测试运行是实际交付的真实运行，而不是渲染的预览：您批准的内容正是计划将产生的内容。
