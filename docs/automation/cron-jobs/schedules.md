---
doc-schema-version: 1
summary: "调度类型、cron 表达式、流源、节奏和条件触发器"
read_when:
  - "在 at、every、cron、on-exit 和 Stream 计划之间进行选择"
  - "编写 cron 表达式或时区感知计划"
  - "添加一个条件脚本，在作业触发时进行控制"
title: "自动化时间表"
sidebarTitle: "时间表"
---

当作业触发时：五种调度类型、cron 表达式规则、动态节奏和条件观察器。 [Automations](/automation/cron-jobs) 指南的一部分。

## <a id="schedule-types"></a> 计划类型

| 类型      | CLI 标志           | 描述                                                                                              |
| --------- | ------------------ | -------------------------------------------------------------------------------------------------------- |
| `at`      | `--at`             | 一次性时间戳（ISO 8601，或类似 `20m` 的相对时间）                                                     |
| `every`   | `--every`          | 固定间隔（`10m`、`1h`、`1d`）                                                                       |
| `cron`    | `--cron`           | 5 字段或 6 字段的 cron 表达式，可选 `--tz`                                                  |
| `on-exit` | `--on-exit`        | 当被监视的命令退出时触发一次（事件触发；在 turn teardown 后仍然有效；可选 `--on-exit-cwd`） |
| `stream`  | `--stream-command` | 从受监督的长生命周期命令产生的批量行中触发                                      |

这些调度标志适用于 `openclaw automations add` 和 `openclaw automations edit <job-id>`。例如，`openclaw automations edit <job-id> --on-exit "./watch.sh" --on-exit-cwd /srv/app` 将现有作业转换为退出触发的计划。

没有时区的时间戳被视为UTC。添加`--tz America/New_York`解释无偏移`--at`日期时间，或者评估 cron 表达式，其中IANA时区。不带 Cron 表达式`--tz`使用网关主机时区。`--tz`无效于`--every` or `--on-exit`。

The Control UI's **Run at** field uses your browser's local timezone. A time skipped by a daylight-saving transition is invalid; choose a time before or after the gap. A newly entered repeated fall-back time uses its first occurrence. Editing other fields preserves the existing one-shot instant, including its original offset and timestamp precision.

每小时整点的重复表达式（分钟为 `0` 且小时字段为通配符）会自动错开最多 5 分钟，以减少负载峰值。使用 `--exact` 可强制精确时间，或使用 `--stagger 30s` 指定明确的窗口（仅适用于 cron 调度）。

在Control UI中，启用**Exacttiming**以禁用交错。对于重复出现的小时前表达式，请将其关闭并清除 **Stagger window** 以恢复最长 5 分钟的默认窗口。对于其他表达式，清除已保存的窗口而不更改表达式会禁用交错，并在启用 **E 精确计时** 的情况下重新打开。带有空白窗口的新时间表在其表达式更改时会保持默认计时。

当 `on-exit` 作业的有效负载排队等待运行时，它会自行禁用。重新启用作业即可再次观看；当之前的有效负载仍在完成时，这也可以工作。如果新命令在该有效负载完成之前退出，则其退出会等待上一次运行完成，然后再禁用该作业并开始下一个有效负载。这包括超时响应后仍在运行的清理操作。禁用或更改手表会取消其挂起的退出。重新启用时，您可以更改监视的命令或工作目录。

网关拥有监视命令的进程树，包括启动失败后的清理。清理必须在其有效负载触发或替换命令开始之前完成。如果无法确认清理，网关会报告故障，保留暂停阻止程序，并拒绝在同一过程中重新装备该手表。检查并停止任何剩余的命令进程，然后重新启动网关；禁用并重新启用该作业并不能清除不确定的清理。

Changing an `at` or `on-exit` job to an `every` or `cron` schedule clears its inherited `deleteAfterRun` setting. An explicit `deleteAfterRun` value in the same update takes precedence.

In the Control UI, **Hourly → Between hours** selects scheduled hours, including the last one. For example, 08:00–22:00 schedules a run at 22:00 and still lets you use **Run now** at 23:00. To limit manual runs as well, enable **Only run during set hours** below the schedule. This separate window closes at its end time and can use a different time zone from the schedule.

### <a id="heartbeat-task-migration"></a> 心跳任务迁移

Run `openclaw doctor --fix` to convert supported heartbeat configuration,
system-owned monitor jobs, and structured scratch tasks into ordinary editable
`agentTurn` jobs. Doctor supports July 2026 and later heartbeat shapes. See
[Heartbeat migration](/gateway/heartbeat) for the migration and older-version guidance.

Conversions preserve job IDs and history, scratch revisions, disabled state,
schedule anchors and pending occurrences, and tool authority. Doctor retires
legacy configuration or scratch task blocks only after verifying the destination.
If an import is ambiguous or incomplete, it keeps the source and reports what
needs attention rather than starting a partially migrated job.

The job becomes authoritative after migration. Use `openclaw automations list`,
`get`, `edit`, and `remove`, or the `automations` agent tool, to manage it. Config
reloads, restarts, and subsequent Doctor runs do not overwrite edits or recreate
a deleted migrated monitor. Runtime does not interpret scratch `tasks:` blocks
as schedules or read `HEARTBEAT.md`.

### <a id="monitoring-policies"></a> 监控策略

Use job-level policies for periodic checks that should respect quiet hours and
agent-wide activity. They apply through ordinary scheduler and session admission;
no separate heartbeat runner is involved.

| Field                                    | Behavior                                                                                                               |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `activeHours: { start, end, timezone? }` | Restricts execution to a timezone-aware window. Start is inclusive; end is exclusive. Overnight windows are supported. |
| `idleOnly: true`                         | Waits for agent-wide quiet, including other cron jobs and foreground sessions, without occupying a running slot.       |
| `payload.skipIfScratchEmpty: true`       | Skips an agent turn with explicitly empty scratch. Missing scratch still runs.                                         |

`idleOnly: true` checks the whole agent, not just the target session. On busy
shared agents, continuations may defer indefinitely. Set `idleOnly: false` or
leave it unset to use normal admission.

Omitting these fields keeps ordinary automation defaults. A manual force-run
bypasses cadence, but still respects active hours, authorization, lifecycle, and
delivery restrictions. Starting foreground work does not replay side effects
from an already-started run.

`activeHours.start` and `end` use `HH:MM`; only `end` accepts `24:00`.
Equal start and end define an empty window. `timezone` accepts `user` (the
default, using the configured user timezone), `local` (Gateway host), or an IANA
timezone. The window uses local wall-clock time across daylight saving changes,
independently of the cron expression's schedule timezone.

A one-shot `at` job due outside its active hours stays pending until the window
opens. If you edit its active hours while it is waiting, the scheduler checks the
new window without waiting for the old retry time. Recurring `every` and `cron`
schedules skip an out-of-window occurrence and advance to the next scheduled time.

```bash
openclaw automations add \
  --name "Project monitor" \
  --every 30m \
  --session isolated \
  --message "Check the job scratch for newly blocked work. Report changes that need attention; otherwise reply NO_REPLY." \
  --active-hours-start 08:00 \
  --active-hours-end 22:00 \
  --active-hours-timezone user \
  --idle-only \
  --skip-if-scratch-empty \
  --no-deliver
```

The same flags work with `automations edit`. Supply both window endpoints when
adding a window; edits can change one field of an existing window. Use
`--clear-active-hours` to remove the window, `--no-idle-only` to turn off the
idle-only policy, or `--clear-idle-only` to remove that stored policy.

Keep instructions explicit: name the sources or checklist, do not infer old
tasks from past chats, and report changes that need attention. A human check-in
is a separate job with an intentional cadence. See
[Job scratch and quiet results](/automation/cron-jobs/payloads#job-scratch-and-quiet-results)
and [Owner delivery](/automation/cron-jobs/delivery#owner-delivery-and-direct-messages).

### <a id="stream-sources"></a> 流来源

A stream schedule keeps an operator-authored argv command running under the Gateway and fires the job from its stdout and stderr lines. Stream schedules are event-driven, never time-due, and are available by default.

The agent-facing `automations` tool requires the creator turn to expose `exec` for the stream’s execution location. With `ask: "always"`, creating a stream asks the user to approve that specific persistent watcher. The question identifies the command and execution location, describes output behavior and delivery, and explains that the watcher continues after the conversation and automatically restarts after interruptions and Gateway restarts until disabled or deleted. Approval authorizes that saved watcher, not other commands or additional watchers. Time spent awaiting approval does not require another approval for the same proposal.

```json
{
  "tools": {
    "exec": {
      "host": "gateway",
      "security": "allowlist",
      "ask": "always"
    }
  }
}
```

Source changes (`command`, `cwd`, matching, or batching), setting `enabled: true`, and clearing restart exhaustion require fresh approval when exec asks. Disabling or deleting a watcher, equivalent schedule resaves, and unrelated payload or delivery edits do not ask for execution approval. Account-owned streams remain manageable by their creator; operator-created streams retain operator management.

When exec asks, the Gateway saves no runnable job without affirmative approval. Denial, expiry, cancellation, or unavailable approval delivery leaves the job unchanged, regardless of `askFallback`. A declined, expired, or canceled approval request is closed and cannot later be approved; ask the agent for a new proposal if you want another attempt under the existing permissions and approval settings. It rechecks current policy and the exact proposal when saving: newly required approval opens a question, a changed proposal or policy requires a fresh decision, and `security: "deny"` still refuses execution. Sandbox exec authorizes a stream in a dedicated container under that sandbox's policy; it cannot authorize a Gateway stream. Node-only exec cannot create streams. Full unattended Gateway exec remains available without a question; explicit full-permission sessions retain their existing host-policy exemption. Changing the approval setting alone does not prompt again for an already approved watcher.

A successful `automations` add or update includes `streamExecutionApproval` when that save consumed a native user approval. It reports the `approvalId`, `decision: "allow-once"`, `source: "operator"`, and a human-readable approval message. This confirms the question was already approved, even when the reply is not visible in chat. The field is absent for unattended saves and unchanged declarations; it does not grant permission to future agent actions or report whether the watcher is still running.

When a native approval ends without permission, `automations` returns `saved: false` with an `outcome` of `operator-denied`, `expired`, or `cancelled`. This is a terminal outcome for that proposal, not invalid parameters. A refused update leaves the existing watcher unchanged. The refusal applies to that proposal. Later actions, including actions from the same request, must independently satisfy their current permissions and approval settings. Automations saved earlier continue under their configured lifecycle. A generic operator receipt does not establish that the current viewer approved it.

In Control UI, a stream proposal shows **Start watching** or **Save watcher change** alongside **Cancel**. Reopening the conversation restores pending approvals.

For current saved watcher state, ask the agent to inspect the known job with `automations get`. The result includes `enabled` and `state.streamStatus`. Assistant prose, an earlier observation, and the `enabled` flag alone do not confirm source termination.

Watcher tool results distinguish the saved configuration from the runtime's observed state, such as starting, running, stopped, or error. A disabled watcher whose stop is unconfirmed means automatic restart is disabled; it does not mean the source has exited. Chat history preserves the observation made for that operation, not a fresh status check or permission grant. Removing a saved record alone also does not prove physical termination.

To stop a saved watcher, ask the agent to disable it with `update` and `job: { enabled: false }`, or open it on the **Automations** page and turn off its **Active** switch. The switch then shows **Paused**; the saved record remains. Disabling a watcher does not stop separate ordinary background processes. Those require their own process IDs and confirmed cleanup.

Conversational requests can disable or delete an authorized automation by its exact ID without another confirmation. The owner checks its captured configuration revision before applying the change; a changed definition requires a fresh inspection. If the intended target is unclear, the agent should clarify it before acting. The Automations switch remains a single action. Required execution approval for creating or restarting a watcher is unchanged.

Approval covers the saved command and paths for the watcher's lifetime. Gateway streams check executable, script, and working-directory identity across the approval wait. Sandbox streams recheck the configured image and sandbox policy across that wait; guest paths resolve in the image and approved mounts. Approval does not permanently freeze image tags or files at those paths. Each sandbox start resolves the operator-configured image and pins its immutable Docker image ID for that attempt.

#### Sandboxed streams

An agent using a supported local Docker sandbox can create a stream in a dedicated container. Every start and restart creates a fresh container from the configured image, with the same approved workspace, mounts, user, filesystem access, and network restrictions. The configured `setupCommand` runs for each fresh container. Commands and working directories refer to guest paths. There is no host fallback.

The stream does not share the agent container's existing writable layer, temporary files, sockets, or running services. Install dependencies in the image or `setupCommand`, or keep them in approved mounted paths. Mounted workspace data persists; changes elsewhere in a stream container disappear when that attempt ends.

Each stream container receives the configured resource limits separately. Additional streams therefore add containers and can increase total memory, CPU, process, and disk use; they do not share one resource budget with the agent container.

Sandbox tool policy excludes `automations` by default. Enable it explicitly alongside `exec`; an existing explicit deny still takes precedence:

```json5
{
  agents: {
    defaults: {
      sandbox: { mode: "all", scope: "session", workspaceAccess: "ro" },
    },
  },
  tools: {
    allow: ["exec", "automations"],
    exec: { host: "sandbox", ask: "always" },
    sandbox: { tools: { alsoAllow: ["automations"] } },
  },
}
```

This support requires a supported local Docker Unix socket. Other sandbox backends and remote Docker endpoints retain ordinary exec support but cannot create persistent streams. The approval question identifies the dedicated Docker container behavior and explains the long-running command and automatic restarts.

OpenClaw checks current session, operator, exec, and sandbox authority before each start and while the stream is active. A revoked grant, removed session, explicit exec denial, or changed sandbox configuration cannot inherit the old approval. Active streams prevent idle pruning. Explicit sandbox removal or recreation removes the associated stream containers and settles workspace changes before retiring their workspace owner.

A stream can continue running after a controller crash or lost connection until OpenClaw recovers and cleans it up. There is no autonomous execution lease inside the container. Recovery removes the exact recorded stream container through its original Docker daemon and confirms its absence before settling the workspace, deleting cleanup records, or starting a replacement. An unreachable or changed Docker daemon blocks replacement; restore access to the original daemon so cleanup can finish.

Doctor lists configured, paused, and quarantined Docker streams by job ID. It
also identifies stored definitions the Gateway did not load. To see the inventory
in structured output, run
`openclaw doctor --lint --only core/doctor/legacy-cron-store --severity-min info --json`.
Doctor also reports container cleanup that the Gateway recorded as uncertain,
even after job deletion or a change of cron store. For a stream outside the
selected store, the warning includes its full cleanup reference. Doctor reads
these records without contacting Docker or changing any jobs.

After a Linux or macOS host reboot, recovery requires the same recorded machine identity before reclaiming a previous controller's cleanup work. Missing, changed, or unreadable machine identity keeps cleanup blocked; a hostname alone cannot establish that the previous controller is gone. OpenClaw retains only an application-specific hash of the OS machine identifier.

Before downgrading, stop and settle sandbox streams on the current version. Older versions quarantine these jobs instead of running them on the Gateway. After upgrading again, explicitly restore or recreate them under current policy and approval; they do not resume automatically from quarantine.

Set `cron.triggers.enabled: false` to disable streams together with condition-trigger scripts and script payloads. Disabling or removing the job stops the process; Gateway shutdown waits for process-tree teardown. Fast failures restart with the scheduler's built-in error backoff. Five consecutive runs shorter than 60 seconds leave the job in an error state and use the normal failure-alert path; manually re-enable the job to clear the restart cap.

On Linux, a separate native process owner retains the stream's descendants if its command anchor crashes. It stops and reaps those descendants before the stream can restart, including children that detached into another process group. Losing that final cleanup owner still leaves the stream in an error state: re-enabling does not override unconfirmed cleanup. Inspect and stop the original workload through its service or container manager before restarting the Gateway and re-enabling it.

```bash
openclaw automations add \
  --name "Build event stream" \
  --stream-command '["node","scripts/build-events.mjs"]' \
  --stream-mode match \
  --stream-match '^(failed|recovered):' \
  --stream-batch-ms 250 \
  --session isolated \
  --message "Investigate these build events."
```

For a simple log condition, use the existing match mode instead of writing a trigger program. Prepare the source with finite inspection, then create the saved watcher directly; a separate ordinary background watcher is unnecessary. For example, the agent tool can receive:

```json
{
  "action": "add",
  "job": {
    "name": "Application errors",
    "schedule": {
      "kind": "stream",
      "command": ["tail", "-n", "0", "-F", "/workspace/application.log"],
      "mode": "match",
      "match": "ERROR"
    },
    "sessionTarget": "current",
    "payload": { "kind": "agentTurn", "message": "Report the matching application errors." }
  }
}
```

`mode: "line"`（默认值）接受每一行。`mode: "match"` 仅接受与编译后的 `match` 正则表达式匹配的行。一个批次会在静默 `batchMs` 后关闭（默认 250 ms，限制在 50–5000 之间）或在达到 `maxBatchBytes` 时关闭（默认 16384，限制在 1024–65536 之间）。达到字节上限时，批次会以 `[truncated]` 结尾。匹配模式始终会将完整行与其完整文本进行比对，即使超过 `maxBatchBytes` 也是如此（只有传送出去的批次会被截断）；在受限的原始输入上限处被切断的行只有前缀，因此会被视为不匹配，而不会让一个以行尾锚定的模式在截断处触发。该批次会附加到系统事件文本或 agent-turn 消息中。由于来源命令与负载命令会产生歧义的进程所有权，因此流调度不接受命令负载。

匹配具有有限的处理预算和队列。如果超过任一限制，源将停止并记录错误；检查匹配表达式和网关负载，然后手动重新启用作业。

每个作业仅保留一次有效负载火力和一组有界待处理批次。在有效负载运行时或在内置的 30 秒触发间隔过去之前到达的线路将合并到待处理的批次中，而不是构建无界队列。一位序列化所有者在 `streamDroppedBatches` 中记录了门掉线、有效负载错误和未运行的调度；有界合并增量 `streamCoalescedBatches`。失败的有效负载不会重试，因为重复它们可能会重复它们的效果。逻辑源标识在受监督的子进程重新启动时保持稳定，但在源被禁用、删除或替换时会轮换，因此即使在 A-to-B-to-A 编辑之后，来自已停用源的排队批次也无法触发。停止完成后，来自老子进程的延迟回调是惰性的。没有原生的WebSocket源码；使用 argv 命令（例如 `websocat wss://example.invalid/events`）桥接一个。

作业繁忙时使用网关调度程序进行批处理截止日期和重试。睡眠后，每个已过的截止日期都会运行一次。停止源会取消其挂起的截止日期并等待已启动的回调解决。

当流作业还具有 `trigger.script` 时，门控会在每个关闭的批次上运行一次。当前批次可通过深度冻结的 `trigger.streamBatch` 字符串获取，并与 `trigger.state` 并列存在。`fire: false` 会在持久化门控状态后丢弃该批次。`fire: true` 会保留现有触发消息语义，然后将该批次追加到最终负载中。流作业也可以改为使用不带条件门控的脚本负载；该脚本会通过相同的 `trigger.streamBatch` 值接收批次。将脚本负载与条件门控组合会被拒绝，因为两者都会占用持久化的 `trigger.state` 槽位。

### <a id="dynamic-cadence-(pacing)"></a><a id="dynamic-cadence-pacing"></a> 动态节奏（pacing）

重复作业可以将 `pacing.min` and/or `pacing.max` 设置为持续时间字符串，例如 `15m` 或 `4h`；至少需要一个边界。将 `--pacing-min` 和 `--pacing-max` 与 `automations add|edit` 一起使用（`--clear-pacing` 删除两个边界）。

Control UI 在复制重复作业时保留节奏范围。将节奏作业或其副本更改为 **Once** 会删除节奏；其他编辑保留现有边界。

在代理轮流运行期间，定速作业可以使用 `action: "next_check"` 和 `in: "30m"` 调用 `automations` 工具。该建议仅适用于当前正在运行的作业，并根据成功运行完成情况进行衡量。 OpenClaw 默默地将其限制在配置的边界内。未来的节奏截止日期仍然是网关重新启动后的下一次计划检查。

Pacing without a proposal leaves the normal schedule unchanged. Failed, timed-out, and skipped runs discard any new proposal. A failed paced check retains its pending occurrence and retries with the existing error backoff, including after a Gateway restart; it does not fall back to the normal schedule until a check succeeds or the job is disabled. Manually forcing a recurring job is out-of-band and preserves its pending natural or paced slot. For condition-triggered jobs, the built-in minimum interval remains a lower bound even when a proposal requests an earlier check.

### <a id="%2Floop-chat-shortcut"></a><a id="/loop-chat-shortcut"></a> `/loop` 聊天快捷方式

在聊天中，仅所有者可用的 `/loop [interval] <prompt>` 命令会创建一个绑定到该对话的周期性 agent-turn 作业。提供一个间隔，例如 `5m`，用于固定节奏；或者省略它，让 loop 在 1 分钟到 1 小时之间通过 `next_check` 自行节奏控制。使用 `/loop status` 列出绑定到对话的 loops，使用 `/loop stop [name]` 将其移除。

### <a id="day-of-month-and-day-of-week-use-or-logic"></a> 月内日期和星期几使用 OR 逻辑

Cron 表达式由 [croner](https://github.com/Hexagon/croner) 解析。当月中的日期字段和星期字段都不是通配符时，croner 会在**任一**字段匹配时触发，而不是两者都匹配。这是标准的 Vixie cron 行为。

```bash
# Intended: "9 AM on the 15th, only if it's a Monday"
# Actual:   "9 AM on every 15th, AND 9 AM on every Monday"
0 9 15 * 1
```

这每月大约会触发 5-6 次，而不是 0-1 次。若要同时满足两个条件，请使用 croner 的 `+` 星期字段修饰符（`0 9 15 * +1`），或者只按一个字段进行调度，并在作业的 prompt 或命令中对另一个条件进行检查。

## <a id="event-triggers-(condition-watchers)"></a><a id="event-triggers-condition-watchers"></a> 事件触发器（条件监视器）

事件触发器会将无头条件脚本添加到 `every`、`cron` 或 `stream` 调度中。时间调度在到期时对其进行评估；流调度则会针对每个已关闭的批次进行评估。只有当脚本返回 `fire: true` 时，调度器才会运行正常负载：

For example, save this read-only PR CI gate as `watch-pr-ci.js`, then use
`--trigger-script ./watch-pr-ci.js` with an agent-turn payload that investigates
the changed checks. It compares the exact PR head and individual check/status
identities, not an aggregate pass/fail string:

```js
const repo = "owner/repo";
const pr = 123;
async function readJson(command) {
  const response = await exec({ command });
  if (response.status !== "completed" || response.exitCode !== 0) {
    // A failed evaluation records only this message, so say what failed in it.
    const output = String(response.message || response.aggregated || "").slice(-200);
    throw new Error("CI observation failed (exit " + response.exitCode + "): " + output);
  }
  return JSON.parse(response.aggregated);
}
const { headRefOid: head } = await readJson(
  "gh pr view " + pr + " --repo " + repo + " --json headRefOid",
);
const pages = await readJson(
  "gh api repos/" + repo + "/commits/" + head + "/check-runs --paginate --slurp",
);
const checks = pages
  .flatMap((page) => page.check_runs)
  .map((check) => ({
    id: check.id,
    name: check.name,
    appId: check.app.id,
    head: check.head_sha,
    status: check.status,
    conclusion: check.conclusion,
  }))
  .sort((a, b) => a.id - b.id);
const commitStatus = await readJson("gh api repos/" + repo + "/commits/" + head + "/status");
const contexts = commitStatus.statuses
  .map((status) => ({
    id: status.id,
    context: status.context,
    state: status.state,
  }))
  .sort((a, b) => a.context.localeCompare(b.context));
const observed = { head, checks, contexts };
const changed = JSON.stringify(observed) !== JSON.stringify(trigger.state);
return {
  fire: changed,
  ...(changed
    ? { message: "PR " + pr + " CI observation changed: " + JSON.stringify(observed) }
    : {}),
  state: observed,
};
```

A new head, a rerun with a new check identity, or a check/status transition fires
the payload even when the aggregate status is unchanged. An unchanged observation
returns `fire: false`, so no model turn or visible update is produced. Observation
errors throw and remain actionable scheduler failures; do not convert them to
`fire: false`. A failed evaluation records the thrown message as the run's error
and keeps no command output, so the message must carry what you need to diagnose
it. A trigger's `exec` always waits for its command to finish within the
trigger's time limit and returns `status: "completed"` or `"failed"`, never a
running process; `yieldMs` and `background` have no effect there. A successful
command's `aggregated` is exactly what the command wrote. When a command leaves a
process running (`gh`, for example, can start a helper that outlives it),
OpenClaw reports that in `response.warningText`, not in the output. Keep this example within the 16 KiB state limit by scoping large
repositories to the checks the watcher owns. Do not use a change-only gate for an
explicitly requested recurring report or digest: that job should deliver at its
requested cadence even if the observations are unchanged.

Manual runs evaluate this gate like a scheduled run: `openclaw automations run <job-id>` and the `automations` tool with `action: "run"` run `trigger.script` first and execute the payload only when it returns `fire: true`. A quiet result is recorded as a skipped run (`trigger condition not met`). `runMode: "force"` runs the check now; the default `runMode: "due"` runs it only when the job is due.

`openclaw doctor --fix` 转换调用 `tools.call('exec', args)` 并读取 `.result.details` 信封的持久触发器脚本。 Doctor 保留自定义或不明确的脚本不变，并识别每个受影响的作业以进行手动转换；独立脚本负载不会被转换。

The script must return `{ fire, message?, state? }`. The previous JSON state is available as the deeply frozen `trigger.state`; stream gates also receive the current batch as `trigger.streamBatch`. Return a new `state` value to persist it. State is capped at 16 KB. When a firing result includes `message`, the scheduler appends it to the system-event text or agent-turn message before execution. `once: true` disables the watcher after its first fired run completes successfully. If required delivery fails, the watcher stays armed and keeps its previous condition state. A later scheduled check can fire the payload again; it does not just resend the previous output.

更改正在运行的观察程序的条件或保存的状态可以保护旧评估状态更新和 `once` 完成的编辑，包括在网关重新启动后。完成的有效负载仍保留其运行历史记录。未更改的观察者保持其通常的 `once` 行为；重命名它不会重置其条件。

`fire: false` 保留评估状态和计数器，然后重新安排而不创建运行历史记录。这些安静的评估算作重新启动追赶期间已完成的事件。如果触发的有效负载运行失败，则返回的 `state` 是 **not** 持续存在 - 下一次评估会看到之前的状态并可以再次触发，因此将脚本编写为只读检查并将操作保留在有效负载中。触发计划具有 30 秒的内置最小间隔，通过维护和网关重新启动保留。每个评估都有 30 秒的挂钟预算和最多 5 次工具调用。

Up to three conditions evaluate at once. Further checks stay queued, earliest due
time first, and start as soon as a running check finishes or its condition fires.
A queued check is not deferred or retried later, holds no run slot, spends none of
its time budget, and keeps its occurrence across a Gateway restart.

A scheduled check does not use one of the scheduler's run slots, so checks keep running
while every run slot holds a long run. Only the payload of a fired condition needs a run
slot. If a condition fires while every slot is busy, the run waits for a free slot and
then runs its payload on the result of that one check; the wait does not count against
the run's time budget. A cron config change keeps the wait; a Gateway stop or restart
ends it without running the payload. Freed slots go to waiting payloads and queued runs in due-time
order, so a run due before the condition's check still starts first. A check started by a manual or stream
run, and the check of a job with a script payload, takes a run slot first.

Cold runtime preparation can continue after an evaluation times out, so a later
tick can reuse it. Preparation is limited to two minutes, or the script payload's
budget when longer; cancelling the evaluation that started it still cancels preparation.

脚本通过交互式代码模式使用的相同 `MCP.<server>.<tool>({ ...input })` 命名空间调用配置的 MCP 服务器工具。 MCP 是按服务器选择加入的：脚本只能访问其作业的带有服务器前缀的 `toolsAllow` （`--tools`） 名称的服务器，可以是 `wispr-flow__search_meetings` 等精确工具，也可以是 `wispr-flow__*` 等服务器范围的 glob。通配符 `*`、缺少的 `toolsAllow` 或没有服务器前缀的 glob 不会为脚本提供 `MCP` 命名空间，并且不会启动任何服务器，因为评估可以每 30 秒运行一次。来源从未提及 `MCP` 的脚本也不会启动服务器，即使 `toolsAllow` 为有效负载指定一个服务器也是如此。在指定服务器内，所属代理的工具策略仍然适用，就像在交互式运行中一样。 MCP 调用经过相同的工具调用前挂钩和批准，并返回相同的不受信任内容结果。每个评估仅针对指定服务器启动自己的运行时，并在评估结束时退出；缓慢的服务器关闭在 1 秒宽限期后在后台完成。连接和列出工具计入 30 秒预算，每个 MCP 调用计入 5 次调用限制。 `MCP` 中不存在无法启动的命名服务器；如果脚本失败，则运行错误以 `MCP server "<name>" is unavailable: <reason>` 结束。

从 MCP- 支持的检查返回 `fire: false` 会在安静的滴答声中跳过有效负载及其模型调用：

```js
const { structuredContent } = await MCP.wisprFlow.searchMeetings({
  since: trigger.state?.cursor,
});
const meetings = structuredContent?.meetings ?? [];
if (meetings.length === 0) return { fire: false };
return {
  fire: true,
  message: `${meetings.length} new meetings`,
  state: { cursor: meetings.at(-1).id },
};
```

Removing or disabling a job during condition evaluation cancels that evaluation before its payload can start. Main-session payloads use ordinary session admission and retain the job’s cancellation and authority checks.

编写 watcher 时应围绕**可操作状态**，而不仅仅是成功状态：如果某个 watcher 在检查失败或超时时就悄然停止，它看起来会是健康的，但实际上已经坏了。将观察结果与 `trigger.state` 进行比较并返回新的状态以去重；不要依赖模型或进程内存。触发时，`message` 应保持自包含，因为它会成为已触发运行的完整事件上下文。

<Warning>
默认情况下，条件触发脚本和 `script` 有效负载使用所属代理的 **full 工具策略（包括 `exec`**）在无人值守的情况下运行。流调度还可以使操作员编写的命令在无人值守的情况下运行。将这些表面视为具有该代理权限的无人值守代码执行。需要硬停车的操作人员可以设置`cron.triggers.enabled: false`；删除它或将其设置为 `true` 以重新启用它们。
</Warning>

从本地脚本文件创建观察程序（`-` 从标准输入读取脚本）。 CLI 保留文件路径中的前导和尾随空格；将路径引用为一个 shell 参数：

```bash
openclaw automations add \
  --name "PR CI watcher" \
  --every 30s \
  --trigger-script ./watch-pr-ci.js \
  --message "Respond to the CI status change" \
  --session isolated
```
