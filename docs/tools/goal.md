---
doc-schema-version: 1
summary: "会话目标：持久的每会话目标、/goal 控制、模型目标工具、token 预算和 TUI 状态"
read_when:
  - "你希望 OpenClaw 在长会话中始终显示一个目标"
  - "你需要暂停、恢复、阻塞、完成或清除会话目标"
  - "你想了解 get_goal、create_goal 和 update_goal 工具"
  - "您想要使用 Control UI 中的目标编辑器或查看 TUI 中的目标"
title: "目标"
---

<a id="goal" />

A **goal** is one durable objective attached to the current OpenClaw session.
It gives the agent and the operator a shared target for long-running work.
In built-in chat runs and supported local or cloud-worker Codex sessions, OpenClaw continues
pursuing an active goal after a normal turn finishes, even when the model ends with a final reply instead of calling
another tool. A goal is not a reminder, cron job, or standing order.

A scheduled automation in the same conversation can work on an active goal, but completing that
automation does not start a separate Goal turn. Recurring jobs keep their schedule, and one-shot
jobs can explicitly [rearm themselves](/automation/cron-jobs/payloads). To continue in chat instead,
send a message or resume the Goal.

Background command completions from an automation also do not start a separate Goal turn when
handled without a Gateway restart. After a restart, stored completions still wake the conversation,
but because their records do not distinguish scheduled runs from chat, they can start a separate
Goal turn.

Local Codex sessions also support explicit Resume of an existing goal. Resume
retains the goal identity, objective, and conversation history. If current work is
still active, wait for it to settle before retrying Resume.

目标是会话状态：它会随会话键移动，跨进程重启保留， 并会出现在 `/goal`、面向模型的目标工具以及 TUI 页脚中。

分离的命令完成后会返回到其源用户可见线程，因此即使命令执行使用了单独的沙盒策略会话，下一轮仍会继续看到相同的目标。

## <a id="quick-start"></a> 快速开始

```text
/goal start get CI green for PR 87469 and push the fix
/goal
/goal edit get CI green for PR 87469, push the fix, and update docs
/goal pause waiting for CI
/goal resume
/goal complete pushed and verified
/goal clear
```

`start` 是可选的：`/goal get CI green for PR 87469` 还创建一个目标，OpenClaw 将 `/goal` 之后的任何非已知动作词的文本视为新目标。

`start` 和 `edit` 等显式操作会保留目标内部的换行符、缩进和重复空格。前导和尾随空白被修剪。

## <a id="what-goals-are-for"></a> 目标的用途

当一次会话有一个具体的结果，并且需要在多个回合中保持可见时，请使用目标：

- 一个 PR 收尾：修复、验证、自动审查、推送，并打开或更新 PR。
- 一次调试运行：复现 bug，确定所属的范围，打补丁，并证明修复有效。
- 一次文档处理：阅读相关文档，编写新页面，建立交叉链接，并验证文档构建。
- 一项维护任务：检查当前状态，进行有界更改，运行正确的检查，并报告发生了什么变化。

目标不是任务队列。当工作应分离运行、按计划重复、扇出到托管子工作或作为策略保留时，请使用 [subagents](/tools/subagents)、[cron 作业](/automation/cron-jobs) 或 [ 常规订单](/automation/standing-orders)。

## <a id="command-reference"></a> 命令参考

`/goal` 不带参数时会打印当前目标摘要：

```text
Goal
Status: active
Objective: get CI green for PR 87469 and push the fix
Tokens used: 12k
Token budget: 12k/50k
Settled automatic turns: 3

Commands: /goal edit <objective>, /goal pause, /goal complete, /goal clear
```

| 命令                                             | 作用                                                                   |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| `/goal` or `/goal status`                           | 显示当前目标。                                                   |
| `/goal start <objective>`                           | 为当前会话创建一个新目标。                               |
| `/goal set <objective>`, `/goal create <objective>` | `start` 的别名。                                                     |
| `/goal <objective>`                                 | 也会创建一个新目标（任何未被识别为动作词的文本）。 |
| `/goal edit <objective>`                            | 重新表述当前目标；状态和 token 统计保持不变。      |
| `/goal pause [note]`                                | 暂停一个活跃目标。                                                    |
| `/goal resume [note]`                               | 恢复暂停、受阻、受限或已完成的目标。                    |
| `/goal complete [note]`                             | 标记目标已完成。                                                  |
| `/goal done [note]`                                 | `complete` 的别名。                                                    |
| `/goal block [note]`                                | 标记目标被阻塞。                                                   |
| `/goal blocked [note]`                              | `block` 的别名。                                                       |
| `/goal clear`                                       | 从会话中移除该目标。                                        |

The count increases when an automatic turn settles. An unchanged count can mean
a worker is running or a turn is queued. The last status note can survive
a resume. If progress stops, check pending turns, worker results, and any
actions already taken before resuming the same goal.

Only one goal can exist on a session at a time. Starting a new goal after the
current goal is complete replaces it with a fresh active goal, a new identity,
and fresh token accounting. The conversation history stays intact; no manual
clear or resume is needed. This applies to the Goal composer, `/goal` creation
commands, and an explicitly requested `create_goal` call.

For an unfinished goal, submitting a new objective through `/goal <objective>`
or the Goal composer asks whether to replace the current objective. For an idle
or paused goal, confirming uses
**Edit** and preserves its status. For an executing active goal, confirming
interrupts that exact turn, waits for its work to settle, pauses and edits the
same goal, then resumes it through normal continuation admission. Its identity,
token accounting, budget, and history are retained; replacement does not reset
an exhausted budget. Canceling leaves running work untouched and keeps the
proposed objective in the composer. Completed goals cannot be edited.

The decision is bound to the displayed session, goal revision, and executing
turn. If those change before interruption, review the current goal and confirm
again; a stale decision never interrupts a newer turn. If a later stage fails,
replacement stops there without automatically resuming. The saved request can
reconcile or retry completed stages using their existing durable receipts.
Changing the goal with another control invalidates that recovery decision. If
interruption cannot be verified, review the stopped or running goal and use its
explicit controls; replacement never guesses that it is safe to resume. A warning
that interrupted output could not be saved also stops replacement before the
objective is edited or resumed; copy any visible text as the warning instructs.

In textual CLI/TUI commands, starting a second goal while the current one is
unfinished still fails with `Goal error: goal already exists`. Resume, edit, or
clear that goal explicitly; completion allows the next goal to start.

`/goal start` 不采用代币预算标志。只有面向模型的 `create_goal` 工具才能设置预算。

## <a id="statuses"></a> 状态

- `active`：会话正在追求目标。
- `paused`: the operator paused or stopped the goal, or its run ended with an error or
  timeout. `/goal resume` makes it active again. A failed run preserves the
  objective and records the error as a status note; sending an ordinary message
  does not automatically resume the goal. Errors that recover through a retry
  do not pause it.
- `blocked`：代理或运营商报告了真正的拦截者。当新信息或状态可用时，`/goal resume` 使其再次激活。
- `budget_limited`：已达到配置的代币预算。 `/goal resume` 以新的预算窗口从同一目标重新开始追求。
- `usage_limited`: reserved for a future usage-limit stop state. `/goal
  resume` restarts pursuit the same way.
- `complete`: the goal was achieved. It stays complete until you explicitly use
  `/goal resume` or **Resume** in the Control UI to pursue the same objective again.
  Resuming preserves its identity, creation time, and conversation history. Token
  accounting continues unless the budget was reached, in which case resume starts
  a fresh budget window. A later completion records a new completion time; repeating
  completion without resuming preserves the original time, including when you add
  a status note. Starting a new goal instead replaces the completed goal with a
  fresh objective and accounting; it does not resume the old one.

Inactive status stops automatic goal pursuit; it is not a permission gate on a
new user-requested turn. The agent can still do work authorized by that request
within its actual tool permissions, without changing or resuming the goal. Real
approval, sign-in, and access requirements still apply. The agent must not open a
blocking question asking you to resume a goal: native session controls may require
the current run to finish first.

`/new` 和 `/reset` 会清除当前会话目标，因为它们会刻意启动全新的会话上下文。

## <a id="token-budgets"></a> Token 预算

目标可以设置一个可选的正向 token 预算，通过 `create_goal` 工具的 `token_budget` 参数进行设置。该预算从目标创建时会话的最新 token 计数开始计算。如果目标开始时，会话只有过时或未知的 token 快照，OpenClaw 会等待下一次最新快照，并将其作为基线，因此在目标创建之前花费的 token 不会计入该目标。

除非您明确请求预算，否则模型应省略 `token_budget`。需要每个工具参数的传输无需预算即可通过 `null`。

当使用量达到预算时，目标将移至 `budget_limited`。这不会删除目标或消除目标。它告诉操作员和代理，在恢复或清除目标之前，不再主动追求目标。恢复以当前新代币计数启动新的预算窗口。

Token 预算是会话-目标级别的保护栏，而不是计费上限。提供方配额、成本报告以及上下文窗口行为仍然使用标准的 OpenClaw 用量和模型控制。

## <a id="model-tools"></a> 模型工具

OpenClaw 向代理运行环境暴露了三个目标工具：

| 工具          | 用途                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------ |
| `get_goal`    | 读取当前会话目标：状态、目标、token 使用量以及 token 预算。                                         |
| `create_goal` | Create a goal only when explicitly requested. Replaces a completed goal; fails if an unfinished goal exists. |
| `update_goal` | 将目标标记为 `complete` 或 `blocked`。                                                                                   |

The model cannot pause, resume, clear, or replace an unfinished goal. Those stay
operator/session controls through `/goal` and reset commands, so the agent
cannot quietly move an unfinished target. An explicitly requested `create_goal`
can replace a completed goal; it must not be used to invent more work after
achievement.

仅当针对完整目标验证目标且没有剩余所需工作时，`update_goal` 才应标记目标 `complete`。只有在至少连续三个进球回合重复出现相同的阻挡条件后，才应标记进球 `blocked`，而不是因为普通难度或缺少抛光。恢复被阻止的目标将开始新的连续三轮计数。较早被阻挡的转弯不计入其中。几乎耗尽的预算并不能成为将未完成的工作标记为完成的理由。更新目标状态不会发送聊天回复。代理仍必须提供用户请求的最终响应。

## <a id="goal-context-on-every-turn"></a> 每次回合的目标上下文

每个具有主动目标的 user/chat 回合都包含以下用户角色上下文行：

```text
Active goal: <objective> — advance; keep active until fully achieved; block only after the same blocker on 3 consecutive turns; after update_goal, provide the requested visible final.
```

OpenClaw 通过截断较长的目标来保持这一行的简洁。已暂停、已阻塞、受预算限制、受用量限制以及已完成的目标不会被注入，因此，操作员的停止指令会一直生效，直到该目标恢复为止。

## <a id="automatic-continuation"></a> 自动延续

内置聊天或自动回复轮正常完成后，OpenClaw 检查当前目标及其令牌使用情况。如果相同的目标仍然处于活动状态，则会将隐藏的内部微调排队：**Advance the active goal；保持其活动状态直到完全实现。** 每个成功结算的延续都会进行相同的检查；这不是一次性重试或固定次数的额外回合。

The normal follow-up queue owns these turns. They wait for the previous turn's
execution and delivery to settle, use normal session admission and permissions,
and do not appear as new human messages. Queued user input and existing
child/tool continuations take precedence; the nudge does not run alongside them.
Children collected within the turn do not block continuation merely because they
were spawned.
When a built-in chat Goal yields to children, their settled requester turn
receives the current Goal context. A normal final returns pursuit to the same
follow-up queue only after the child completion batch is committed; it does not
make independent command runs autonomous.
The goal and session are checked again at admission, so a stale queued nudge
cannot pursue a cleared, replaced, completed, blocked, paused, or limited goal.

**Stop** cancels the current work and pending follow-ups, and pauses an active
unfinished goal with a status note explaining the stop; it does not mark the goal
complete. Once the stopped work has fully settled, **Resume**
can pursue the same goal again without clearing its history. Pause prevents further
goal turns. Terminal errors and timeouts pause the goal as described above. Resuming a paused or limited
goal remains an explicit operator action, not something the continuation does.

Each settled automatic Goal turn increments `continuationTurns` once, including
the turn that completes the Goal. Human Start and Resume turns do not increment it.

Automatic nudges apply to built-in chat/auto-reply execution, including OpenClaw
cloud-worker turns, and supported local and cloud-worker Codex sessions. They use
the existing queue and run lifecycle rather than a periodic background scanner.
Other external runtimes, heartbeat turns, and independent scheduled work do not
start automatic Goal turns. A saved active goal alone does not start a new process or create a
schedule after shutdown; normal session recovery or another admitted turn
provides the next execution opportunity.

## Control UI

Select **Goal** from the command picker with Enter, Tab, or a click, then type
the objective and choose **Start goal**. Typing `/goal start` followed by a
space (also `set` or `create`), or submitting an empty creation
command, also opens Goal mode. Sending bare `/goal` opens the composer instead
of adding a command to the conversation. An empty objective cannot be submitted.

Shorthand typing opens Goal mode immediately once the objective cannot be a
supported subcommand: `/goal l` is enough. The command prefix is consumed, so
`/goal land it` shows only `land it` in the Goal box. Explicit creation starters
consume the action word too: `/goal start` followed by a space opens an initially
empty Goal box that stays open while you begin typing.

Deleting the entire command-origin objective returns to command mode with
`/goal` and a following space repopulated, with the caret at the end. Backspace or Delete in an
already-empty command-origin Goal box does the same. Valid command prefixes
such as `/goal sta` keep completion; typing an unambiguous objective enters Goal
mode again. Complete pasted creation commands follow the same path. Enter
submits the literal objective immediately, without a timer, and empty objectives
are never submitted. Explicit management commands such as `/goal status` remain
commands.

The composer shows a Goal label and an objective prompt so you can see what
Send will do. Once in Goal mode, the objective is literal text: words such as
`clear` and text such as `/stop` do not become commands. Picker-opened
creation and existing-Goal editing stay in their own modes when emptied.
Escape or Cancel leaves the current objective as a normal chat draft; canceling
an existing-Goal edit restores its borrowed conversation draft.

Starting a Goal saves the Goal and its user turn together with the operation
receipt before acknowledging Send. A failed admission leaves the draft intact and
does not create a Goal. A failed older chat send stays separate from a newly opened
Goal draft instead of filling its empty objective. Start and Resume require an idle
built-in OpenClaw session with recoverable history running locally or on a cloud
worker in `worker-turn` mode, or an idle existing Codex session running locally or
on a cloud worker with remote execution. Runtime-admitted input must pass the
selected runtime's admission before the Gateway commits the Goal, input turn, and
operation receipt together. Cloud-worker setup and the current placement claim
must admit that input; a setup failure leaves the Goal unchanged. Other external
runtimes remain unsupported. Goals are not queued or steered into another run.
The UI reports unsupported or busy sessions rather than creating an inactive Goal.

Visible spawned work sessions support Goal start, Resume, and replacement under
the same runtime and lifecycle requirements. Start and Resume still require an
idle session. Parent links and spawn depths stay intact. Hidden subagents remain
unsupported by these direct chat controls.

Codex worker Goals use the same OpenClaw Goal ID, history, budgets, accounting,
and continuation queue. Codex's separate autonomous Goal engine stays disabled;
the core `get_goal`, `create_goal`, and `update_goal` tools remain available when
native shell tools are enabled, subject to normal tool policy.
Continuation retains the operator's current authority; it does not replay old
input or recreate authority after a Gateway restart.

The web Control UI shows the goal as a compact pill above the chat composer:
a status icon, the status label (for example `Pursuing goal`), the truncated
objective, and a live elapsed timer. Seconds appear only below one minute;
longer durations use whole minutes (`4m`) or hours and minutes (`2h 5m`).
Day and week durations retain the remaining hours and minutes, including zeros
(for example `1d 0h 0m` or `1wk 5d 17h 15m`), so long-running goals stay precise
without a seconds counter.

主动目标使用绿色目标图标。暂停的目标使用中性暂停图标、正常的卡片表面和冻结的已用计时器。阻止或限制的目标使用琥珀色警告图标和有色卡片；已完成的目标使用绿色支票。状态标签不依赖颜色来识别每个状态。将鼠标悬停或聚焦于已暂停或已阻止目标的状态标签可读取其状态说明，包括错误暂停的原因。扩展的详细信息还显示完整的注释。

该胶囊带有内联控制：

- **Pencil** 打开具有当前目标的“编辑目标”编辑器。保存仅改变目标。取消会恢复之前的聊天草稿。
- **暂停/恢复** 更新当前目标，包括在需要更多工作时恢复已实现的目标。恢复也通过正常的聊天许可开始延续。其内部输入保留在模型历史记录中，而不显示为人类聊天消息。助理回复仍然可见。
- **Trash** 清除当前目标。
- **下拉箭头** 会展开胶囊，显示完整目标、最新状态注释、token 使用量和经过时间。

Resume stays visible in the collapsed pill, including on narrow mobile screens.
It is disabled while the session is sending, queued, or running another turn;
Pause, Edit, and Clear remain available. A saved Resume request can still be
checked to reconcile its outcome without starting another turn.
Expand the pill to reveal the other compact labeled controls above the full
objective. Token usage and elapsed time remain below the objective and status note.

编辑、暂停和清除不会发送斜杠命令或添加聊天回合。控件以显示的目标 ID 为目标，因此过时的按钮无法更改替换目标。如果请求被中断或其确认未在 30 秒内到达，UI 会报告未确认的结果。恢复将 **恢复目标...** 在等待时保留在药丸中，并在超时或不可用响应后使用相同的已保存请求重试一次。如果仍未确认，请在药丸中使用 **重试恢复**。其他操作或目标已更改或已清除的请求，请在恢复通知中使用 **检查结果**。这些控件会按原样重试已保存的操作，以将其与网关收据进行协调。在重新连接和重新加载时，原始请求仍保留在该浏览器选项卡中；恢复它永远不会自动发送它。如果连接没有帐户范围的恢复标识或无法保存恢复请求，则 UI 不会发送目标控制；它立即显示一个错误，解释为什么未发送操作。隐身请求仅保留在内存中。成功的重播会刷新当前状态，而不是恢复旧的目标快照或开始另一个延续。消除错误或取消编辑器不会取消已发送到网关的突变。 24 小时后，保存的请求将过期，其文字负载将被删除； **回顾当前目标**在做出另一个决定之前刷新状态。忘记此浏览器或切换经过身份验证的帐户会删除该网关以前的帐户恢复有效负载。

如果没有连接或加载初始聊天历史记录并确认会话身份，操作按钮将不可用。扩展 V 形继续工作。当操作挂起时，并发目标操作将被拒绝。这些控制需要一个网关来通告结构化目标功能。文本 `/goal` 命令仍然可用于 CLI 和其他支持命令的表面。

### <a id="gateway-requests-and-retries"></a> 网关请求和重试

目标启动使用`chat.send`，以普通`message`为目标，`intent: { kind: "session-goal-start", version: 1, issuedAtMs }`。它保留正常的 `idempotencyKey`、附件和回复字段。每个请求的运行时或传递路由覆盖都会被拒绝。目标工作使用会话设置和本地交付，因此恢复保持相同的合同。目标必须包含非空白文本，并且字符数不得超过 16,000 个。

`sessions.goal.update` accepts `replace` with `objective`, the session ID,
`expectedGoalUpdatedAt`, and `expectedRunId` for a confirmed executing-goal
replacement; `edit` with `objective`; or `pause`, `resume`,
`block`, and `complete` with an optional `note` of at most 2,000 characters.
`sessions.goal.clear` removes the Goal. Both methods require `sessionKey`,
`goalId`, `operationId`, and `issuedAtMs`. `agentId` and `sessionId` can pin the
target. They require normal session participation and `operator.write` scope.

保留原始操作 ID、时间戳、目标和负载以进行重试。收据自 `issuedAtMs` 起 24 小时内有效。比网关时钟早五分钟以上的时间戳将被拒绝。将 ID 重新用于不同的请求将被拒绝。过期的请求无法重新创建已清除的目标。每个会话的未过期收据限额为 4,096 份。点击它会拒绝新的操作，直到收据过期，而不是驱逐有效的重试状态。

结果包括 `operationId`、`action`、`sessionId`、`goalId` 和 `status`（`started`、`updated` 或 `cleared`），以及生成的 `goal`（如果存在） `runId` 为 start/resume. 重播添加了 `replayed: true`：这是原始运算结果，而不是当前的目标状态。重播后刷新会话。收据可防止重复的目标突变和输入轮次。他们不承诺一次性的外部工具或提供者效果。

## TUI

TUI 页脚使活动会话的目标在 token/mode 指示器之前的智能体、会话和模型字段旁边可见。

页脚示例：

- `Pursuing goal (12k/50k)` 表示带有 token 预算的活动目标。
- `Goal paused (/goal resume)` 表示已暂停的目标。
- `Goal blocked (/goal resume)` 表示已阻塞的目标。
- `Goal hit usage limits (/goal resume)` 表示受使用量限制的目标。
- `Goal unmet (50k/50k)` 表示受预算限制的目标。
- `Goal achieved (42k)` 表示已完成的目标。

页脚刻意保持紧凑。请使用 `/goal` 查看完整目标、 说明、token 预算以及可用命令。

## <a id="channel-behavior"></a> 频道行为

`/goal` 在支持命令的 OpenClaw 会话中工作，包括 TUI 和允许文本命令的聊天界面。目标状态附加到会话密钥，而不是传输，因此共享会话密钥的两个表面看到相同的目标。

目标状态不是交付指令：它不会强制通过渠道进行回复或批准工具。自动延续使用普通的后续队列及其传递、取消和接纳规则；它不会创建 cron 计划或绕过现有的延续所有者。

## <a id="troubleshooting"></a> 故障排查

| 消息                                | 含义                                                                                                                                      |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Goal error: goal already exists`      | The session has an unfinished goal. Inspect it with `/goal`, complete it if achieved, or explicitly clear it before starting a different objective. |
| `Goal error: goal not found`           | 会话中还没有目标。使用 `/goal start <objective>` 开始一个目标。                                                                       |
| `Goal error: goal is already complete` | The goal must be explicitly resumed before editing, pausing, or blocking it. Start a new goal to pursue a different objective.                      |

如果令牌用量显示为 `0` 或看起来是旧的，则当前活动会话可能还没有新的令牌快照。随着 OpenClaw 记录会话使用情况和基于转录的总计，使用量会刷新。

## <a id="related"></a> 相关内容

- [斜杠命令](/tools/slash-commands)
- [TUI](/web/tui)
- [会话工具](/concepts/session-tool)
- [压缩](/concepts/compaction)
- [常设命令](/automation/standing-orders)。
