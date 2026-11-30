---
summary: "后台 exec 执行和进程管理"
read_when:
  - "添加或修改后台 exec 行为"
  - "调试长时间运行的 exec 任务"
title: "后台 exec 和 process 工具"
---

OpenClaw runs shell commands through the `exec` tool. Ordinary long-running tasks stay in memory; opt-in [durable processes](/gateway/background-process#durable-processes) on a Linux or macOS Gateway retain ownership across Gateway restarts. The `process` tool manages background sessions from gateway, sandbox, and worker-local execution. Remote `host=node` calls use synchronous `system.run` and never create a process session, even when `process` is enabled.

## <a id="exec-tool"></a> exec 工具

参数：

| 参数        | 描述                                                                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `command`        | 必需。要运行的 Shell 命令。                                                                                                                                   |
| `workdir`        | 工作目录；省略则使用默认 cwd。                                                                                                                   |
| `env`            | 为命令设置的额外环境变量。                                                                                                                      |
| `yieldMs`        | 返回普通命令句柄之前的毫秒数（默认 10000）。                                                                                   |
| `background`     | 立即启动刻意独立的服务。                                                                                                             |
| `durable`        | Survive Gateway restarts as a systemd user service (Linux) or launchd job (macOS); requires explicit `background: true` or `yieldMs`.                                                                             |
| `timeoutSeconds` | Timeout in seconds (default `tools.exec.timeoutSeconds`; for `background: true`, none unless configured); kills the process on expiry. Set `timeoutSeconds: 0` to disable the exec process timeout for that call. |
| `pty`            | 如果可用，则在伪终端中运行（TTY- 需要 CLI、编码代理）。                                                                                       |
| `elevated`       | 如果提升模式为 enabled/allowed（默认情况下为 `gateway`，或者当执行目标为 `node` 时为 `node`），则在沙箱外部运行。                                     |
| `host`           | Exec 目标：`auto`、`sandbox`、`gateway` 或 `node`。                                                                                                             |
| `node`           | Node id/name，与`host: "node"`配合使用。                                                                                                                           |

行为：

- 前台运行会直接返回保留的输出，并在更早的输出超过聚合上限时予以说明。
- 放`awaitResults: true`当需要命令结果来完成任务时。它通过流程结算和终端收集来保持自有工具调用，而不是返回未收集的后台句柄。这适用于`notifyOnExit=false`；未启用完成通知。`awaitResults: true`不能与`background: true`，它显式选择一个独立运行的服务。运行、工具和流程的截止日期仍然适用。在OpenClaw代码模式，单元保留所需的呼叫并恢复其结算，而无需模型轮询。
- 当后台运行时（显式或通过 `yieldMs` 超时），该工具返回 `status: "running"` + `sessionId` 和一个短输出尾部。在网关及其沙箱中，生成的句柄不会使普通命令独立：浏览器的 **Stop** 按钮和键入的 `/stop` 会取消所选请求的命令。停止等待进程清理并在无法确认清理时报告。已完成的输出仍然可用，并且取消的命令不会发出新的完成通知。受管理的工作人员保留下述单独行为。
- One session can run at most 16 services, and the Gateway at most 64. Services are `background: true` sessions. At the limit, a new `background: true` start fails. Processes that a foreground command leaves running are always tracked, but they do not count toward the limit and OpenClaw never stops one for capacity. OpenClaw never stops an older process to make room. A `background: true` start holds its slot from admission until it is running, so concurrent starts cannot pass the limit. A process whose stop OpenClaw cannot confirm (for example, a signal is denied) stays tracked, and the result says so. Use `process list` and `process kill` to free a slot.
- Use `background: true` only for a deliberately independent service. Request Stop leaves that service running; use its process handle to stop it separately. Resetting, starting a new, deleting or archiving the session stops it, because nothing would manage it afterwards. A hidden subagent's services and leftover processes stop when the subagent finishes, fails or is stopped; use `durable: true` or start the service from the parent session to keep it. Normal turn completion also preserves ordinary commands that are still running. When a one-shot `openclaw agent --local` run ends, it hands its `background: true` services off without stopping them, and stops only work that is still in flight.
- Launch 失败会返回操作系统错误并释放工作线程清理，即使没有进程启动也是如此。
- Ordinary non-PTY Gateway-hosted exec on Linux and macOS completes when its root command exits, after up to 250 ms to drain output. Later descendant output is discarded. Completion does not terminate processes that the command deliberately left running (`cmd &`, `nohup`, `setsid`, `disown`, or a daemon that forks itself away, such as `nginx` or `sshd`). Each one, and each of its descendants, becomes a background session: the tool result names its process ID and session ID as a warning ahead of the command output (`warningText` for Code Mode callers), `process list` shows it, and `process kill` stops it by process identity. OpenClaw drops a session when its process exits (checked every 5 seconds), stops these processes when the session is reset, deleted or archived, or when the hidden subagent that started them ends, and stops them when the Gateway stops. Only a one-shot `openclaw agent --local` run leaves them running when it exits, and it prints them. OpenClaw discards their later output to the command's stdout and stderr, so send it to a file to keep it. While they keep those pipes open, one small OpenClaw process stays alive to drain them, and it exits when they close them. On macOS, a process that leaves the command's process group (`setsid`, double fork) is not visible to OpenClaw: it is not tracked, and it keeps running after session reset, subagent end and Gateway stop, as in other agent harnesses. Keep long-running work in the foreground of the shell when you need its eventual output.
- Native Windows 命令 shell 在使用替换环境（包括在 ARM64 上）启动时保留 `SystemRoot`。其他省略的变量不存在，并且显式提供的 `SystemRoot` 优先。
- 托管沙箱工作区最终确定将每个容器检查、暂停和恢复命令限制为 30 秒。失败或超时的操作会保留其恢复收据，而不是将不确定的暂停或恢复视为成功。
- `yieldMs` runs inherit `tools.exec.timeoutSeconds` unless the call passes an explicit `timeoutSeconds`. `background: true` services have no built-in timeout; an explicit `timeoutSeconds` or a configured `tools.exec.timeoutSeconds` still applies. In a subagent or cron run that can wait for the command with `sessions_yield`, the default still bounds that wait.
- With the [secret egress proxy](/gateway/secrets#secret-egress-proxy) enabled, each non-durable Gateway-hosted command retains its own proxy access across turns. Process exit, cancellation, timeout, or Gateway shutdown revokes that access and closes its connections. Use `process kill` to stop a background command and its proxy access together.
- Returning a background session ID does not stop an explicit process timeout. Stop a persistent service with `process` action `kill` when finished. Host and worker lifecycle limits still apply.
- 输出会一直保存在内存中，直到会话被轮询或清除，但受每个会话的聚合上限限制。
- Finished 会话在其配置的 TTL 后过期（从完成开始测量）。每个执行人员在被接纳时都会捕获其代理的保留设置；使用另一个代理的处理工具不会改变现有结果的生命周期。注册表还最多保留 50 个已完成的会话和总共 2,000,000 个保留的输出字符，首先驱逐最旧的记录。即使该记录本身就超过了全局限制，最新完成的会话仍会保留其上限的每会话总数。
- Remote `host=node` 执行会忽略 `background`/`yieldMs`. 显式 `background: true` 或 `yieldMs` 请求会在执行结果中生成警告，而不是在等待批准时生成警告。该调用返回没有进程的输出 `sessionId`。
- 如果不允许`process`工具，则本地`exec`也同步运行并忽略`yieldMs`/`background`.
- Spawned exec 命令接收上下文感知 shell/profile 规则的 `OPENCLAW_SHELL=exec`。
- For long-running work that starts now: start it once. Automatic completion wake (when enabled) happens after the command exits, including a success with no output. New output while it is still running does not start another turn. Ending the turn does not stop the command; use `process kill` when it is no longer needed. Completion and the configured timeout still apply; background exec is not a saved, restartable automation.
- To wait inside the current conversation for a condition or a time, run one background command that loops until it holds, exits non-zero on failure states and prints the result. To wait on a change you caused, pin the expected state, for example the exact commit you pushed, and exit non-zero if it moved. If only waiting remains and an exit wake is available, end the turn. The wake includes the exit code, duration, and last 2,000 characters of output.

- A completion wake lets the agent continue outstanding work; it does not require a new chat message. The agent is instructed to report requested results not yet delivered, meaningful outcome changes, or new actionable failures, and stay silent for routine, duplicate, superseded, or already-recovered results. A completion without captured output, such as a command that redirected its output to a file, continues the same way, so the agent can read that file and report. This is a model instruction, not a rule-based notification filter, and it does not disable the completion turn. A silent completion turn is valid in every conversation, including Control UI chats; subagent runs still require a final result.
- Raw 执行完成通知保留在代理的记录中，但隐藏在 Control UI 的聊天历史记录和实时消息更新中。代理面向用户的回复仍然可见。
- A 在聊天对话中启动的主机命令通过该对话中的普通执行来完成：完成轮及其会话历史记录运行，并且任何回复都会返回到捕获的帐户、聊天和主题。它在该会话中的现有工作之后等待，独立于心跳节奏、活动时间和交付设置。在自动静默运行中启动的命令在完成时会保留该限制。当前会话权限和工具限制可以收紧执行前捕获的权限。
- Completions that arrive while an earlier completion turn in the same conversation is still queued or running wait for it, plus about one second for close stragglers, then share one turn: the agent gets every waiting result (each with its process ID, status, exit code, duration and output tail) in one message instead of one turn per command. One shared turn carries at most about 8,000 characters of results; later results start the next turn. Only completions of commands started by the same request and the same agent run share a turn: a request Stop retires the whole shared turn, and the turn's input provenance names one launching run. A completion with no earlier completion turn in flight starts at once, as before. A waiting completion can start after a human message queued in `followup` or `collect` mode.
- Before a Gateway restart, when a channel owner started the command, its completion turn keeps that owner's owner-only tools, such as `openclaw` and `gateway`, so the agent can finish the task without a new message. OpenClaw rechecks owner status against the current config each time; if the sender is no longer an owner, the tools stay unavailable. Commands started by other senders do not inherit those owner-only tools. After restart, durable outcomes run as the requester who started the command, as described below.
- Isolated cron exec completions stay on the originating run's session, including jobs with `delivery.mode: "announce"`. They never wake the agent main session. A completion accepted while that run is active waits for it to finish before starting a follow-up turn. Completions not yet accepted when the originating run ends cannot start another turn; retained output remains available through `process poll` or `process log`. Jobs with `delivery.mode: "none"` keep automatic completion wakes disabled. The cron job's normal announcement delivery is unchanged.
- A 失败的后台命令会唤醒其原始会话，即使其他会话或自动化正忙。如果该会话仍在运行，则完成会等到它空闲为止。当观察者在其正在观察的工作完成之前退出时，这也适用。
- Ordinary Gateway-hosted background processes still end with the Gateway, and their in-memory handles and requester continuations are not restored after restart. A command whose exit would wake its conversation is reported after the restart instead; see [lost background commands](#lost-background-commands). Use `durable: true` on a supported Linux or macOS Gateway when the physical process must survive. A surviving durable process is not reported as lost. Check saved output and side effects before repeating work whose outcome is unknown.
- A completion that wakes its conversation is saved in that conversation when the command exits, before its turn starts, together with the requester who started the command. The turn appends it to the transcript once. If the Gateway restarts first, the completion turn runs after the restart as that requester, admitted again against current access: a requester who lost session write access gets the saved completion shown as not run, with its cause. A configured channel owner is admitted again against the current `commands.ownerAllowFrom`; a sender no longer listed gets the saved completion shown as not run. A completion saved by an older version runs with the session principal's current authority. If the completion turn cannot start, OpenClaw tries one more time from the saved completion; if that also fails, the saved completion shows as not run with its cause. An active Goal waits for a saved completion: the completion turn runs first, then the Goal continues.
- 当命令没有产生输出时，Timeouts 也会唤醒会话。完成包括重试安全指南：在重试之前验证任何外部副作用。
- 手动取消的命令不会触发完成通知，即使它们产生输出也是如此。保留的输出仍然可以通过 `process poll` 或 `process log` 获得。 `process kill` 的清理失败仍会通知；请求停止通过其错误响应报告清理失败，而不启动完成轮。
- Request Stop 还会停用普通命令的排队或运行完成轮次，包括在其保留的进程输出到期之后。已停止的延续无法提供迟到的回复或自行重试。不相关的排队事件和后来的人工请求仍然有资格运行。
- If automatic completion wake is unavailable, or `tools.exec.notifyOnExitEmptySuccess=false` keeps silent successes quiet, poll with `process`.
- Hidden subagent runs and isolated cron runs end with their final reply, so their running results say to call `sessions_yield` if only waiting remains. `sessions_yield` awaits the wake-armed commands this run started, bounded by each command's `timeoutSeconds`, and the first exit resumes the same run with the exit result. Without that yield, the subagent's final reply ends its task and OpenClaw stops the command. Visible spawned sessions are woken like other sessions.
- 具有未过期执行限额的安静前台命令被报告为长时间运行。一旦该限额到期，停滞的会话恢复就可以中止拥有运行。重复 `process poll` 或 `process log` 调用，且循环检测的输出计数不变；仅仅流逝的空闲时间并不是进步。
- Don't emulate saved reminders, recurring work or cross-session follow-ups with `sleep` loops or repeated polling; use cron for those. A one-time wait in the current conversation is one background command.

### <a id="env-overrides"></a> 环境变量覆盖

| 变量                                 | 作用                                                                                                           |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `OPENCLAW_BASH_YIELD_MS`                 | 后台运行前的默认等待时间（毫秒）。默认 10000，限制在 10–120000 之间。                                       |
| `OPENCLAW_BASH_MAX_OUTPUT_CHARS`         | 内存中的总输出字符上限。默认 200000，限制在 1000–200000 之间。                                      |
| `OPENCLAW_BASH_PENDING_MAX_OUTPUT_CHARS` | 每个流的待定 stdout/stderr 上限。默认30000，限制1000-200000，受总上限限制。       |
| `OPENCLAW_BASH_JOB_TTL_MS`               | TTL 表示已完成的会话（毫秒），限制为 1m-3h。                                                                |
| `OPENCLAW_PROCESS_INPUT_WAIT_IDLE_MS`    | 可写后台会话在被标记为可能正在等待输入前的无输出空闲阈值。默认 15000。 |

### <a id="config-(preferred-over-env-overrides)"></a><a id="config-preferred-over-env-overrides"></a> 配置（优先于环境变量覆盖）

| 键                                   | 默认值 | 作用                                                                                                              |
| ------------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| `tools.exec.backgroundMs`             | 10000   | 与 `OPENCLAW_BASH_YIELD_MS` 相同。                                                                                   |
| `tools.exec.timeoutSeconds`           | 1800    | 每次调用的默认超时时间。                                                                                           |
| `tools.exec.cleanupMs`                | 1800000 | 与 `OPENCLAW_BASH_JOB_TTL_MS` 相同。                                                                                 |
| `tools.exec.notifyOnExit`             | 真的    | 退出时，通过其原始会话中的普通轮流继续后台主机执行。                        |
| `tools.exec.notifyOnExitEmptySuccess` | true    | Also wake the session when a backgrounded run succeeds with no output. Set false to keep silent successes quiet. |

### Lost background commands

When the Gateway restarts while an ordinary background command is still running and its
exit would wake the conversation, the next Gateway start sends that conversation a
notice for each such command, which starts a turn. The notice names the command's process handle and start time, so
the agent can find the command in its transcript and decide whether to run it again.
This covers crashes too, not only graceful restarts. The notice runs as the requester who
started the command, admitted again against current access, like a durable completion. Reset, archived, hidden subagent and ended cron sessions
get no notice, incognito sessions are never recorded, and disabling
`tools.exec.notifyOnExit` suppresses the notice.
A command whose exit would not wake the conversation, such as a service started with
`notifyOnExit` off, gets no notice.

What happened to the command depends on how the Gateway stopped:

- A graceful stop or restart stops ordinary commands. The notice says the command was stopped.
- On Linux, a Gateway that crashes or is killed also takes its ordinary commands with it. The notice says the command was stopped.
- On macOS, a killed Gateway can leave a command running: it keeps going until it next writes output, then ends. The notice says the command may still be running but its result will not wake the conversation. Other platforms get the same cautious notice after a crash.
- A command that ran in a sandbox container gets the same cautious notice, because the Gateway cannot observe the container.

The stored row carries no command text or output. If the Gateway cannot record the
row, the command still runs normally; only the restart notice is missing. Use
`durable: true` when the command itself must survive a restart.

### <a id="disable-automatic-completion-turns"></a> 禁用自动完成转弯

Background exec completion notifications are enabled by default. They can run a
model turn marked `[OpenClaw exec completion]` even when recurring automation
jobs are disabled. A periodic schedule does not own completion follow-ups.

要保持后台命令运行而不自动完成轮流，请设置：

```bash
openclaw config set tools.exec.notifyOnExit false
```

An agent's `agents.entries.<id>.tools.exec.notifyOnExit` overrides the global
setting. Set that override to `false` too, or remove it to inherit the global
value. Newly started commands use the updated setting; commands already running
retain the setting they started with. Durable restart wakes also check the current setting,
so disabling notifications suppresses any pending durable completion or lost-process wake. Use `process poll` or `process log` to
collect their results on demand. This disables the completion event and its
automatic model call without disabling `background: true` or the `process` tool.

For an active process, a successful `process kill` result acknowledges the cancellation request. Its
`cancellationRequested: true` and `terminationConfirmed: false` fields mean that
exit and backend cleanup still need confirmation. Use `process poll` until the
terminal result arrives, and report any cleanup failure. `process remove` also
hides the process record immediately, so use `kill` followed by `poll` when you
need to verify a stop. Stopping a saved automation does not cancel separate
ordinary processes created while preparing it; stop related process IDs too,
while leaving unrelated work running.

### Durable processes

Set `durable: true` together with explicit `background: true` or `yieldMs` to keep
Gateway-hosted work alive across Gateway restarts:

```json
{ "tool": "exec", "command": "npm run build", "background": true, "durable": true }
```

This requires either Linux, systemd 250 or newer, and a reachable user manager for the
Gateway's user, with `XDG_RUNTIME_DIR` or `DBUS_SESSION_BUS_ADDRESS` available; or macOS
with the Gateway running in a logged-in user's GUI session (`launchctl managername`
reports `Aqua`; an SSH-only session does not qualify). The `process` tool
must be enabled. Sandbox, remote `host=node`, worker, and Windows execution
are unsupported. An unavailable requirement produces an error; durable execution
never silently falls back to ordinary background execution. OpenClaw does not
enable linger or keep the user manager alive after logout; on macOS, logging out
ends the GUI session and its durable jobs. A host reboot or user
manager shutdown still ends transient services; this is not a saved automation or
an automatic command-restart policy.

The existing background-process registry remains the owner. A durable command completes
when its root command exits, the same as ordinary exec: the registry records the exit
status at that moment and wakes the owning session. Completion does not stop processes
the command left running (`cmd &`, `nohup`). Each one becomes an ordinary background
session: the completion names its process ID and session ID, `process list` shows it,
and `process kill`, session reset and Gateway stop end it. These processes do not
survive a Gateway restart; only the root command does. `process kill` on a running
durable command and `timeoutSeconds` still stop the entire tree.

On Linux the registry launches a transient `openclaw-proc-<opaque id>` user service
outside the Gateway's cgroup. When the root command exits, the unit stays loaded
(`RemainAfterExit=yes`) with the real exit status, whatever that status is, so processes
the command left running keep running in the unit's cgroup. `KillMode=control-group`
lets `process kill` stop the entire tree through `systemctl --user stop` while the root
runs. The registry releases the unit once its cgroup is empty; if those processes outlive
the completed record, the empty unit stays loaded until the user manager restarts.
On macOS, each durable command is a transient `ai.openclaw.durable-proc.<opaque id>` launchd job
in the user's `gui/<uid>` domain, loaded from a plist under `$OPENCLAW_STATE_DIR/processes/`
rather than `~/Library/LaunchAgents`, so it is never reloaded at login. launchd starts a
small OpenClaw wrapper that runs the command in its own process group, records that
group, enforces `timeoutSeconds`, and records the exit status in a status file the
returning Gateway reads when the command exits. The registry reads job state from
`launchctl list`; a failed or unreadable listing is retried, never treated as a finished
or missing job. `process kill` signals the wrapper, which stops the group (SIGTERM, then
SIGKILL after 10 seconds). macOS has no cgroups: a descendant that leaves the process
group (for example `setsid`, `tmux new -d`, or a self-daemonizing program) is neither
tracked nor stopped. If the wrapper itself is killed, the registry checks the recorded
command and reports the outcome as unknown once it has exited; `process kill` can no longer
stop that group and reports the stop as unconfirmed. The job runs as its own
process for macOS privacy permissions, so access the Gateway or app was granted (for
example Full Disk Access) may not apply to a durable command.

Durable commands have no interactive input: `pty: true`
and `awaitResults: true` are refused, as are `process write`, `send-keys`, `submit`,
and `paste`. Exec security policy, approvals, managed environment preparation, cwd
restrictions, and process timeouts remain in effect. On Linux, `timeoutSeconds` maps to
`RuntimeMaxSec`; on macOS the wrapper enforces it. Like an ordinary timeout, it ends when
the root command exits. `timeoutSeconds: 0` disables that lifetime bound. On Linux, durable work shares the automatic
[host-exec memory budget](/tools/exec#host-memory-protection) with ordinary commands.
The shared sampler accounts the unit's cgroup usage, including descendants, while the
root command runs. Each new unit also has hard RAM and swap bounds equal to the
full shared allowance. Durable processes do not block safe Gateway
restart or cooperative suspension. Ordinary background processes retain their
existing restart and suspension behavior.

Durable commands launch without [secret-egress proxy](/gateway/secrets#secret-egress-proxy)
grants, secret-store sentinels, or proxy environment because those grants end with
the Gateway. The exec result reports how many credentials were omitted; no grant
or binding is persisted. For commands that need credentials, use the managed
GitHub identity, the command's own configuration, or non-durable background
execution. A [managed GitHub identity](/gateway/config-tools/github-identity) remains available:
its direct credential and Git author environment are bound at launch. Running
commands retain that token without refresh, so a very long process can outlive a
short-lived credential.

Stdout and stderr append to a per-process log under
`$OPENCLAW_STATE_DIR/processes/`. A small ownership row in the
[shared state database](/reference/database-schemas/layout#durable-background-processes)
records the process, owning agent and session generation, unit identity, cwd, log
path, start time, notification policy, terminal outcome, and the requester's saved
source (the same record a queued message keeps; never a grant). It contains no
environment values, credentials, command arguments, or output. After restart, the
displayed command is a generic summary rather than the original command text.
Logs are named local artifacts and can contain whatever the command prints. The
in-memory output caps do not limit a running command's log file size.

On Gateway startup, the registry adopts persisted records under the same process
IDs and session scope. Live units become tracked background sessions again, so
`process list`, `poll`, `log`, and `kill`, along with the Processes panel, use the
same registry observations. The registry reads a bounded log tail into its normal
output buffers and checks unit state through its existing observation owner. A
unit that exited while the Gateway was down retains its real exit status until
the registry records it and cleans up the unit. A missing unit is recorded as a
lost process with an unknown outcome; check saved output and side effects before
repeating work. Adoption never re-executes the command.

An adopted completion or lost-process outcome wakes the owning session as the
requester who started the command, admitted again against current access. If that
requester lost access, the saved outcome stays in the conversation, shown as not run
with its cause. A record written by an older version has no saved requester and
wakes under the session principal's current authority. Reset or archived
sessions, incognito sessions, subagents, ended cron runs, and disabled completion
notifications receive no restart wake. Empty successful outcomes follow the
captured `notifyOnExitEmptySuccess` policy. The registry checks these conditions
when it adopts the process and again when it exits. A still-running adopted
process whose exit will wake its session says so in `process poll`. Before
restart, ordinary live-requester completion behavior stays unchanged. Completed
durable records and their logs expire under the captured completion-relative
retention setting and normal registry limits; restarting does not renew
retention.

## <a id="worker-environments"></a> 工作环境

对于配对设备上的托管后台工作，请启用 [ 会话托管 ](/nodes/session-hosting) 并选择该设备进行 OpenClaw 会话。当会话工具和执行策略允许时，将工作线程的本地 `exec` 与 `background: true` 及其 `process` 工具一起使用。这会在设备上运行会话，而不是发送单独的远程 `host=node` 命令。

On a paired-node or node-backed cloud worker, background processes belong to the
session's environment. Finishing a turn leaves already-backgrounded commands running.
A later turn in the same environment can use `process` to poll, send input, or stop
them. Cancelling an active worker turn also stops its retained background commands
and releases the worker after process cleanup completes.

保留的worker占用一个节点worker槽位。重复使用它不需要额外的插槽。如果命令在回合之间完成，则其保留的输出仍可用于下一回合，但须遵守正常过程输出限制和 TTL。一旦轮次结束且没有实时后台命令，工作人员就会退出，除非协商的空闲保留使其为后续操作做好准备。有关空闲限制和驱逐，请参阅 [ 节点会话托管](/nodes/session-hosting)。移动或淘汰环境、更换其所有权或停止节点也会停止其进程。进程句柄在工作线程或节点重新启动后不会继续存在。

如果节点的配对被撤销或其提供者不再识别租约，则会话放置失败。物理清理可以保持待处理状态，直到 OpenClaw 确认确切的工作人员已停止；未经确认的止损不会释放其所有权记录。

Worker 完成当前不会自动唤醒 Gateway 会话；稍后使用 `process poll` 检查结果。关闭门户会关闭其代理，而不是开发服务器：使用 `process kill` 停止服务器。

## Control UI

聊天侧面板通过其 **+** 菜单和聊天标题的 **Panels** 菜单提供单独的 **Processes** 选项卡。 **Subagents** 保留其自己的选项卡。进程显示当前对话的后台执行命令和保留的完成记录，包括状态、持续时间、退出信息和最近的输出。读取输出不会耗尽挂起的代理输出或确认完成通知。 **Stop** 请求终止确切观察到的流程实例。

The list is bounded, prioritizes running processes, and follows the existing
in-memory retention limits. It refreshes while visible. A connected node returns
an empty list after confirming that the worker has fully retired and no launch
is still active for that environment. Disconnected workers and uncertain cleanup show
an error. It does not provide an interactive terminal or enumerate unrelated
operating-system processes.

## <a id="child-process-bridging"></a> 子进程桥接

An unreadable previously recorded process identity does not prove exit. OpenClaw keeps
that process tracked and reports its stop as unconfirmed instead of signaling an
unverified PID. Retry `process kill` when process inspection is available again.

After a host exec command exits normally, OpenClaw releases its process owner
before it reports completion. The owner exits without signalling the processes
that the command left running (shell backgrounding with `&`, `nohup`, `setsid`,
or a daemon), and the tool result lists them. Timeout, cancellation, request Stop,
`process kill` and a failed launch still stop the whole process tree. Scopes that
require full cleanup (the local TUI shell and managed workers) also still stop
everything when the command exits. To continue ordinary work across turns, let the
long-running command yield a handle with `yieldMs` and use `process` to collect its
result. Request Stop still cancels it on the Gateway or in its sandbox. Reserve
`background: true` for a deliberately independent service. Sandbox runtime
lifetimes remain with the sandbox backend.

当在 exec/process 工具外部生成长时间运行的子进程时（CLI 重生，网关帮助程序），请附加子进程桥帮助程序，以便转发终止信号并在 exit/close. 上分离侦听器，这可以避免 systemd 上的孤立进程并保持跨平台关闭一致。

For retained Linux process-group cleanup, adopted zombies are reaped after the
tracked root exits. Active groups share asynchronous direct-child discovery,
woken by child-exit signals with a one-second fallback while descendants remain.
Cleanup stops when the groups disappear or their cleanup budgets expire; it does
not periodically scan the host's process table.

On Linux with the default Node runtime, the Gateway starts a small spawn broker
before loading its main runtime. On hosts with 1 GiB of RAM or less, or a process
memory limit of 1 GiB or less, it uses in-process spawning instead. This leaves
more memory for requests but retains Linux's per-command fork cost. Commands
spawned in-process do not use the broker's optional agent-exec cgroup placement;
shared command memory monitoring still applies. Native database resource brokers
keep their separate ownership and cleanup.
If initial broker startup fails, the Gateway logs the failure reason and runtime
entry path, then uses in-process spawning for the rest of that Gateway process.
A new Gateway process tries the broker again.
When the broker is ready, exec commands, shell-snapshot capture and validation,
and helpers using the shared command runner spawn from it, so Linux does not copy
the Gateway's page tables for each command. The broker belongs to the Gateway's
lifetime, so detached work also uses it after leaving a request's async context.
Asynchronous child-runtime probes, including readiness and health observations,
also launch through the broker when available. Each observation still launches
the runtime to detect removed executables and shared-library loader failures.
Git workspace imports and file-backed media probes use the broker when available.
The broker verifies the input file's identity before handing its descriptor to
the child. If the file was replaced or can no longer be opened, the launch fails.
Explicit native-only scopes still keep their local transport. The existing process supervisors and
service relays still own cancellation, output, and cleanup. After the broker first
becomes ready, broker loss fails affected commands rather than rerunning them; later commands use the restarted
broker. One-shot CLI commands, native file-descriptor inputs, and independently
launched applications keep their local process transport, as do Bun, macOS, and Windows.
The broker has its own process group, which the Gateway terminates on broker loss;
service relays also retain their own parent-loss cleanup.
When the host denies group signals, the broker's own process group and the worker's retained
detached groups are signaled member by member, and their extinction is confirmed from the process
table. A detached child lost with the broker before its group identity was recorded can only be
confirmed, not signaled.
Broker cleanup grace periods use elapsed time and are unaffected by system-clock corrections.
A detached child can survive a broker crash before its PID is reported, matching
the existing residual for directly spawned children when the Gateway crashes.

存储凭证的读取者也使用代理。如果确认读取器从未启动，则读取会回退到具有原始环境和工作目录的本地进程。取消、超时、不确定的启动和清理失败不会触发重试。支持快照的凭证读取器保留其本地进程传输。

受监督命令的超时还涵盖启动，包括阻止私人输入传递。当清理继续时，超时结果可能会返回。范围退役和网关关闭分别等待清理所有者；当该所有者报告不确定性时，他们报告失败，而不是将超时视为命令已停止的证据。

Managed exec on Linux with Node or Bun uses a dedicated
child subreaper. It acquires kernel child ownership before launch, adopts orphaned
descendants, and stops and reaps them even if they create another process group
or session. Negotiated worker workspace commands use the same owner through their
Node host. Completion requires the kernel to report no remaining children, the
matching owner receipt, and output drain. It does not depend on group-directed
signals, a process-table census, or inherited-pipe closure alone.

Portable workers use the native helper supplied by their admitted Node host; the
portable archive does not acquire native dependencies. Use matching current host
and worker builds in environments that prohibit process-group signaling. An
unsupported ownership contract fails before launch instead of downgrading to
transport-only cleanup. A source loader with an independent child reaper cannot
share this ownership; source installations using one must build their process helpers.
Process helpers discard inherited instrumentation hooks (`--import`, `--require`,
`-r`, `--loader`, and `--experimental-loader`) from `NODE_OPTIONS`, while retaining
other options such as `--max-old-space-size`. The Gateway and executed commands
keep their instrumentation environment. An explicit source loader needed to run
an unbuilt helper still prevents it from claiming Linux child ownership.
Admission uses the runtime's standalone identity and startup hooks, including
`--import`, `--require`, and loader flags in argv or `NODE_OPTIONS`. A TypeScript
filename alone does not require a source loader: native TypeScript execution and
compiled helpers can retain their source filenames without installing one.

节点日志记录 Linux 后代灭绝与较早的谱系收据分开。幸存的所有者可以在其主机停止后发布该事实。重启后，证书丢失或所有者身份不确定会保留物理预留；重新开始并不能证明老子孙已经停止了。较旧的版本不会将新证书重新解释为沿袭完成。

macOS and retained Bun process-group owners still require kernel group
disappearance. Permission-denied checks never prove absence. A completed command
or closed output pipe alone does not establish that its descendants stopped.
When cleanup must stop the whole tree (cancellation or a strict scope), a
descendant that leaves the process group, such as a daemonized tmux server,
can outlive cleanup there. Exec then still reports the command's own exit, adds a
note that a detached process may still be running, and records the cleanup as
uncertain; a failed or canceled command keeps reporting the cleanup failure.
Local TUI shell shutdown uses the same cleanup owner for its own commands.
If the host was busy, cleanup processes queued native completion events before
reporting a timeout.

一次性工具清理将配置的沙箱运行时保留在其 [ 会话、代理或共享生命周期 ](/gateway/sandboxing#modes-scope-and-backend) 上。它加入了该命令的本地命令传输和后端清理。它不会停止共享沙箱或声明每个远程后代都已退出。主机命令，包括来自沙盒会话的提升命令，仍然需要清理拥有的进程树。

当主机命令需要清理进程树时，`pty` 请求会在启动本机 PTY 之前回退到子进程路径并报告警告。在该后备条件下，需要终端的命令可能会失败。清理失败仍然不确定，而不是被报告为干净关闭。

## <a id="process-tool"></a> process 工具

行动：

| 操作      | 作用                                                                        |
| ----------- | ----------------------------------------------------------------------------- |
| `list`      | 运行中 + 已完成的会话。                                                  |
| `poll`      | 提取某个会话的新输出（也会报告退出状态）。                    |
| `log`       | 读取汇总输出和输入恢复提示。支持 `offset` + `limit`。 |
| `write`     | 发送 stdin（`data`，可选 `eof`）。                                          |
| `send-keys` | 将显式密钥令牌或字节发送到 PTY- 支持的会话。                    |
| `submit`    | 将 Enter/carriage 返回到 PTY- 支持的会话。                           |
| `paste`     | 发送字面文本，可选择包裹在 bracketed paste 模式中。                |
| `kill`      | Request termination, or return retained terminal facts if already finished.   |
| `clear`     | Remove a finished retained session, including its durable record and log.     |
| `remove`    | 如果正在运行则终止，否则如果已完成则清除。                                 |

注意：

- Only backgrounded sessions are listed. Ordinary records stay in memory and are lost on process restart; durable records are adopted from SQLite. New handles include an opaque boot suffix so old handles cannot select a different process after restart. A durable process keeps its original handle when adopted. Looking up a lost ordinary handle advises checking saved output and side effects before rerunning. Older handles without a boot suffix cannot distinguish restart from expiry or removal.
- Graceful Gateway shutdown stops ordinary supervised process trees and waits for their cleanup; durable processes keep running under the systemd user manager (Linux) or launchd (macOS). Restart interruption signals active requests' ordinary commands after saving restart markers, so their cleanup grace overlaps request draining. Accepted finalizers still finish before database sealing. If earlier Gateway cleanup fails, the spawn broker remains available while command results, output, and process-tree cleanup settle. The shutdown caller still obeys its existing deadline and reports incomplete cleanup. After an abrupt crash, ordinary service-managed child processes have parent-loss cleanup; raw detached processes and native PTY descendants may survive. A lost handle does not establish that the process stopped.
- Resetting, starting a new, deleting or archiving a session stops everything that session still runs, and so does the end of a hidden subagent's task (it finishes, fails, times out or is stopped; a subagent waiting in `sessions_yield` keeps the commands it waits on): in-flight commands, `background: true` services and processes its commands left running (SIGTERM, then SIGKILL, by process identity). It also clears the session's completed records. Durable processes, other sessions and explicit shared scopes are not affected. Processes that OpenClaw never tracked, such as a daemon that left the process group on macOS, keep running.
- A live ordinary background session blocks cooperative host suspension and safe Gateway restart until the process owner confirms its actual exit. Durable processes do not block either operation.
- `process remove` can hide a running session immediately after requesting termination; ordinary processes keep suspension and restart blocked until exit confirmation.
- Process output enters chat history only when a `process poll`/`log` result is recorded. Durable commands also retain their local log artifact until the process record is retired.
- `process` sees its own session’s processes and processes started by ancestor sessions belonging to the same agent. It cannot access sibling sessions, unrelated session trees, or another agent’s processes. Visibility follows the recorded session tree; handles do not need to be copied. Participating turns are limited to listing, polling, and reading logs for the invited session itself; an invite does not grant access to ancestor processes.
- After an explicit `kill` or task cancellation, `list`, `poll`, `log`, and a repeated `kill` report a confirmed requested stop as a completed observation, retaining the process's signal and cancellation reason. Unexpected termination, timeouts, and cleanup failures remain errors; `finalizationFailed: true` identifies cleanup failure.
- A repeated `kill` of a retained finished session returns its terminal facts without sending another signal or consuming output. An unknown or cleared session ID does not confirm termination.
- Process context shown at turn start is a snapshot. Later `process` results supersede it; the snapshot is not refreshed during the turn.
- 当自动完成唤醒不可用时，使用 `poll`/`log` 获取状态、日志或完成确认。
- 恢复交互式 CLI 之前使用 `log`，以便同时查看当前记录、stdin 状态和输入等待提示。
- 需要输入或干预时，使用 `write`/`send-keys`/`submit`/`paste`/`kill`。
- `process list` 会包含一个派生的 `name`（命令动词 + 目标），便于快速扫描。
- 仅当会话仍具有可写 stdin 并且空闲时间超过输入等待阈值（默认 15000 毫秒，`OPENCLAW_PROCESS_INPUT_WAIT_IDLE_MS`）时，`process list`、`poll` 和 `log` 才报告 `waitingForInput`。
- `process log` 使用基于行的 `offset`/`limit`. 当两者都被省略时，它返回带有分页提示的最后 200 行。当 `offset` 已设置且 `limit` 未设置时，它从 `offset` 返回到末尾（不上限为 200）。
- `process poll` and `process log` distinguish output discarded at the aggregate retention cap from output merely omitted by the pending buffer or retained tail. Paged logs can inspect only the retained portion. A Gateway-host command's output file (named in the note, see [exec](/tools/exec)) and a durable command's separate local log artifact can still contain earlier output.
- `poll`'s `timeout` waits up to that many milliseconds before returning; values above 30000 are clamped to 30000. The wait ends as soon as the process owner records new output or completion.
- 轮询用于按需获取状态，而不是用于循环等待调度。如果工作应在稍后执行，请使用 cron。

Conversational requests can stop an authorized process or remove its retained status by its exact ID without another confirmation. The process owner checks the current record and scope immediately before acting. A stop request does not confirm termination; inspect the resulting process state before reporting it stopped.

Refusal applies to the individual operation. Every later action still requires its
own current authorization and policy checks, including actions from the same
request. Runtime observations describe recorded operation outcomes; they do not
guarantee that all assistant narration is consistent with those outcomes.

Stopping a process reports that termination was requested; use a later poll to
confirm exit and cleanup. Work already admitted follows its own lifecycle.

In [Code Mode](/tools/code-mode), `process` returns its structured details directly.
For `action: "log"`, `output` contains the requested log page, including paging,
retention, and input-recovery hints. Invalid actions and unknown session IDs include
an `error` message alongside `status: "failed"`. Terminal process failures retain
their exit facts, including `finalizationFailed: true` when cleanup failed.

## <a id="examples"></a> 示例

运行长于默认 10000 毫秒产量窗口的任务并稍后轮询：

```json
{ "tool": "exec", "command": "sleep 30 && echo done" }
```

```json
{ "tool": "process", "action": "poll", "sessionId": "<id>" }
```

在发送输入前检查一个交互式会话：

```json
{ "tool": "process", "action": "log", "sessionId": "<id>" }
```

一秒后生成普通构建：

```json
{ "tool": "exec", "command": "npm run build", "yieldMs": 1000 }
```

发送 stdin：

```json
{ "tool": "process", "action": "write", "sessionId": "<id>", "data": "y\n" }
```

发送 PTY 按键：

```json
{ "tool": "process", "action": "send-keys", "sessionId": "<id>", "keys": ["C-c"] }
```

提交当前行：

```json
{ "tool": "process", "action": "submit", "sessionId": "<id>" }
```

粘贴字面文本：

```json
{ "tool": "process", "action": "paste", "sessionId": "<id>", "text": "line1\nline2\n" }
```

## <a id="related"></a> 相关内容

- [Exec 工具](/tools/exec)
- [执行批准](/tools/exec-approvals)
