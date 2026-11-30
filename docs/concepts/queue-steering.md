---
summary: "运行时边界处的主动运行 steering 队列如何发送消息"
read_when:
  - "解释代理使用工具时 steer 的行为"
  - "解释为什么 steering 不会取消已经在运行的工具"
  - "更改活动运行队列行为或运行时 steering 集成"
  - "比较 steering 与 followup、collect 和 interrupt 队列模式"
title: "Steering 队列"
---

When a prompt arrives in the same conversation and the queue mode is `steer` (the default, no config needed), OpenClaw tries to send that prompt into the active runtime, including during tool execution. Collaborative steering is enabled by default; operators can disable it explicitly. OpenClaw and the native Codex app-server harness implement the delivery details differently.

Discord guild channels and threads keep ordinary messages from different authenticated requesters as separate followup turns. Same-requester corrections can still steer, and explicit `/steer` or `/tell` retain their existing authorization and collaboration rules. This scheduling exception does not classify message topics: use `/followup` for an independent request from the same person.

本页介绍在 `steer` 模式下，普通入站消息的队列模式 steering。对于 `followup` 或 `collect` 模式，普通消息会跳过此路径，并等待当前活动运行完成。关于显式的 `/steer <message>` 命令，请参见 [Steer](/tools/steer)。

An older followup does not disable steering for later input. OpenClaw tries each new steer against the active run after earlier steering attempts settle. When the runtime cannot accept steering, messages remain queued in their original order; accepted steering goes to the active turn. When collaborative steering is disabled, another requester’s input queues quietly as their own turn. An explicit `collaborativeSteeringFallback: "reject"` instead refuses it.

## <a id="runtime-boundary"></a> 运行时边界

Ordinary steering does not interrupt a tool call that is already running. An assistant message's tool calls are a committed plan until one of them starts executing:

1. 助手请求工具调用。
2. 在顺序模式下，OpenClaw 启动第一个可执行调用而不检查转向。从该助理消息开始调用后，OpenClaw 在以后的每个调用之前进行检查，包括异步解析、验证和预执行挂钩之后。
3. 正在运行的调用完成。如果此后有待处理的 steer，则会跳过尚未开始的顺序尾部调用。
4. 在并行模式下，OpenClaw 一起准备和发起呼叫，无需转向检查点。等待转向永远不会跳过并行批次。
5. 每个跳过的调用都会按照助理源顺序接收配对工具 start/end 事件和合成结果 （`Skipped to process an incoming message.`）。结果告诉模型该工具未运行，Control UI 将其标记为 **Skipped**。
6. 在任一批次稳定后，OpenClaw 在停止挂钩或下一个模型调用之前检查转向。它会在工具结果之后、下一次 LLM 调用之前附加精确的耗尽转向消息。

这使得每个请求的工具调用与结果配对，而不会在任何工具执行之前丢弃新请求的计划。

Input accepted during continuation preparation or background-result placement is
checked before model dispatch, including after a failed Code Mode cell. It does not wait for an
extra model response. One-at-a-time steering still delivers one queued input per
request.

In the Control UI, a waiting steer has a small **Send now** link below its normal
user bubble. A session writer can use it to interrupt supported running tools
without aborting the run. Each interrupted tool records that the user interrupted
it; the steer then reaches the next model decision after those results. Repeated
clicks do not reinject the message or interrupt later work. When a running tool
cannot safely stop, or the runtime does not support tool-only interruption, the
UI shows the steer as **Steering…** instead of offering the link, and its hover
text explains the wait.

Foreground local `exec` waits for process cleanup before delivery. Interrupting a
`process` poll only stops that wait; its independently owned background command
keeps running, and the tool result tells the model how to poll or stop it. Node,
durable, and explicitly backgrounded execution do not offer this shortcut.
Code Mode aggregate tools and native or remote backends do not support tool-only
interruption. A required Code Mode cell waiting solely on shell commands or
`process` polls can yield its wait to a pending steer without stopping the commands.
The correction reaches the next model decision, and `wait` collects the original
cell's result.
Other unsupported calls keep waiting for their normal runtime boundary.

内部更新（包括子代理完成报告）也使用此引导边界。这些更新可以从聊天记录中隐藏，并且不会出现在用户消息队列中。因此，跳过的工具并不一定意味着用户消息正在等待；代理在决定下一步调用哪些工具之前处理传入的更新。

在内置运行时中，每个引导的用户输入都会按顺序获得自己交付的答案。即使转向跳过了待处理的工具，后来的答案也不会取代先前输入的完整答案。

在保留另一个输入的同时记录转向接收可以保持活动转弯的运行。接受的输入保持顺序并到达下一个可用的模型边界。

The built-in runtime keeps accepted steering queued until the next runtime boundary, even when a tool runs longer than two minutes. There is no implicit transcript-delivery deadline. Cancellation, turn closure, and handoff still settle the waiting input through the receiving run's lifecycle.

If a caller explicitly requests a delivery deadline and the runtime proves that it removed the exact queued message before submission, that input returns to followup custody in its original queue position. Younger steers already accepted by the active run stay there and are not replayed. A timeout without proven withdrawal remains non-replayable because the runtime may still consume the input; this also applies to the native Codex confirmation timeout.

Rejection logs preserve the owner’s `reason` and, when known, a closed
`runtimeReason`. `tool_boundary_timeout` means a tool was still active at an explicit
transcript deadline; `transcript_commit_timeout` means the receipt was missing
without an active tool. Other codes distinguish turn end, handoff, closed
steering, source cancellation, unavailable compaction state, unsupported
compaction steering, a non-steerable turn, and a missing injection capability.
A non-interruptible tool still has a steering boundary after completion, so it
does not trigger immediate followup fallback. Provider token-stream state alone
does not determine whether the local steering queue can accept input.

After that fallback, **Send now** stays below the waiting message while the
original run still has supported, interruptible tools running. Clicking it stops
those tool calls through the same cleanup path. The queued message keeps its
place and is delivered once when the run can accept it or the next turn starts.
The action never targets a later run. Unsupported tools keep the wait explanation.

Queued follow-ups show **Queued behind the current turn** in the Control UI,
including messages whose steering attempt fell back to the queue. Use **Stop**
to stop the current turn, or the available **Steer** / **Send now** action to
redirect it. Slow-send logs distinguish admission waits with
`detail.reply.admission.active_run_wait`, `mailbox_wait`, `inputs_wait`,
`followup_barrier_wait`, and `successor_barrier_wait` timings under the same prefix.

引导通道回复将该消息的引用或转发上下文携带到模型输入中。引用的内容仍然是对话数据；命令和待决问题的答案使用传入的文字文本。纯文本转录条目也保留文字输入。

本机 Codex 应用程序服务器harness公开 `turn/steer` 而不是 OpenClaw 运行时的内部转向队列。 OpenClaw 对配置的安静窗口进行批处理排队提示，然后发送单个 `turn/steer` 请求，其中包含按到达顺序收集的所有用户输入。 Codex 的上游轮次调度程序拥有其工具调度并在模型边界排出待处理的输入； OpenClaw 不会向该运行时添加每个工具的抢占。副本提交确认持久性，而不是稍后的模型请求已读取输入。

A plugin-owned CLI runtime accepts steering when it offers an input sink through `registerMessageInjection` (see [CLI backend plugins](/plugins/cli-backend-plugins)). The local Claude backend accepts text and image input through its persistent stream-JSON process; images reach the model as native image blocks in the running turn. This applies to `messages.queue.mode: "steer"`, channel queue overrides, per-session `/queue steer`, and explicit `/steer` (`/tell`) regardless of the stored queue mode. Session settings take precedence over channel settings, which take precedence over the global mode; the default is `steer`.

OpenClaw waits for Claude's input lifecycle acknowledgement before recording acceptance and the user transcript. Native scheduling determines whether steered input joins the current answer or starts another native answer inside the same attached OpenClaw run; steering does not promise a single answer or interrupt a running tool. Before initial prompt submission, after finalization, on runtimes without input lifecycle support, or when native refuses unconsumed input, normal queue fallback remains available. Already-consumed input is not replayed. Input with incompatible permissions waits for a followup turn. Images also wait when the runtime does not support image steering or a `before_agent_run` hook needs to inspect the new input. Node/process alternatives do not gain steering from this plugin capability.

Codex review 和手动压缩回合会拒绝同回合 steering。当运行时无法在 `steer` 模式下接受 steering 时，OpenClaw 会等待当前运行完成后再开始提示。

一旦 OpenClaw 回合完成或移交，即使清理仍在运行，新提示也会等待下一个回合。当前回合内的重试和压实仍然可以接收转向。当模型请求失败而受控消息仍在等待时，该消息不会接管轮次：OpenClaw 重试或回退原始消息，并且受控消息随后按自己的顺序运行。

## <a id="tool-launch-boundaries"></a> 工具启动边界

OpenClaw 在整个助手消息中跟踪工具是否实际启动：

- 在助理消息中的任何工具启动之前，转向不能跳过顺序调用。仅验证或策略拒绝并不算作执行开始。
- 已运行的顺序调用完成。等待转向可以跳过未启动的顺序尾部，让模型在转向可见的情况下重新考虑。
- 并行批次永远不会跳过转向调用。准备好的呼叫一起启动，并在批次稳定后检查转向。
- Streamed 工具批次和同一助手消息结束时的任何剩余调用共享此启动状态。在较早的调用开始后，可以跳过后面的顺序批处理；稍后的并行批次仍在运行。
- 记录保持仅追加且结构成对：助手工具调用、真实或合成的工具结果，然后是引导用户消息。

跳过转向的工具不会触发故障警告。即使跳过稍后的调用，真正的工具故障仍然可以报告。

停止已经在运行的工作，与重定向未来的工作是不同的意图。当最新消息应中止当前运行而不是对其进行引导时，请使用 `/queue interrupt`（或 `/stop`）。

## <a id="modes"></a> 模式

| 模式        | 活跃运行行为                                    | 后续行为                                                                      |
| ----------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| `steer`     | 在可以的时候将提示 steer 到活跃运行时。 | 如果 steering 不可用，则等待活跃运行结束。                      |
| `followup`  | 不 steer。                                        | 在活跃运行结束后稍后运行已排队的消息。                               |
| `collect`   | 不 steer。                                        | 在去抖窗口之后，将兼容的已排队消息合并为一次后续回合。 |
| `interrupt` | 中止活跃运行，而不是 steering 它。          | 在中止后开始处理最新消息。                                           |

具有单独持久入口准入的消息（包括 Discord 和 Telegram 消息）与批处理不兼容：`collect` 将它们保留为单独的后续回合。兼容网关 `chat.send` 输入仍然可以组合。请参见 [ 队列模式](/concepts/queue#queue-modes)。

## <a id="burst-example"></a> 突发示例

If several messages arrive while the agent is executing a tool call:

- With collaborative steering enabled, messages from another admitted participant can join the active turn under its original requester and prepared permissions, except ordinary Discord guild messages, which keep separate turns. With an explicit `messages.queue.allowCollaborativeSteering: false`, another person’s input queues quietly for their own turn.
- For accepted steering, OpenClaw preserves the runtime's configured steering drain mode and FIFO order. One-at-a-time consumers keep later messages for later boundaries; `all` consumers inject the queued FIFO batch together. Codex receives messages collected during its quiet window as one batched `turn/steer`.
- 与`/queue collect`一起，OpenClaw不转向。它会等到活动运行结束，然后在去抖窗口之后创建后续轮次，仅组合兼容的排队消息。
- 使用 `/queue interrupt` 时，OpenClaw 会中止活动运行，并启动最新消息，而不是进行引导。

## <a id="scope"></a> 范围

`messages.queue.allowCollaborativeSteering` defaults to `true`. Operators can set it to `false` to keep participants’ executions separate. Ordinary Discord guild messages from Bob instead wait for their own turn; this exception also applies when collaboration is enabled. When eligible admitted human input from Bob joins Alice's active turn in the same conversation, the execution keeps Alice's identity and prepared permissions. Bob can influence actions using permissions Alice has that Bob does not. Bob remains identified as the message author; steering does not switch the execution to Bob, combine their permissions, or attribute subsequent actions to individual messages.

With the option set to `false` and quiet fallback selected, another person’s input queues for a separate execution under their identity and current policy. The active turn is unchanged. No warning or queue status message is sent for this expected fallback. Ordinary guidance from the same authenticated requester in the same conversation retains the active execution’s prepared permissions, regardless of this option. Reconnecting with different client capabilities or caller tool bindings does not replace that execution or its permissions. Unidentified input cannot borrow the active execution's authority. Current conversation access, the original execution’s live authority, backend compatibility, cancellation, and current-owner checks always apply.

For strict opt-in refusal, set `messages.queue.collaborativeSteeringFallback: "reject"`. Only this mode sends the following refusal without invoking the model:

> Someone else’s turn is still running, and collaborative steering is disabled. Your message wasn’t queued. Resend it as `/followup <message>` to run it afterward.
>
> Admins can enable collaborative steering with messages.queue.allowCollaborativeSteering: true.

The refused message is settled without executable queue or recovery custody. It does not run after the active turn ends, and redelivery does not turn it into new work. This does not require removing conversation history. `/followup <message>` is a fresh, one-message request for a new execution under its submitter’s identity. It respects existing queued work and resolves current policy at admission, without changing the persistent queue mode.

This option permits steering only when the queue mode attempts it. `followup`, `collect`, and `interrupt` keep their existing behavior. If steering is unavailable, Bob's input remains Bob's when it starts a new execution. Conversation history stays shared; queueing does not isolate future turns from that history.

Automatic queue fallback is quiet, including when steering is unavailable or permissions differ. The runtime acknowledges queueing only when the user explicitly requests `/followup`:

> Your message is queued for a new turn after the current turn finishes. It hasn’t changed the work already in progress.

A queued or steered natural-language request to stop work does not confirm that the active turn stopped. Authorized stop commands use the separate cancellation path and report its actual outcome. Approval responses and explicit control commands retain their existing authorization; collaboration does not let another requester answer or cancel a pending question.

Visible user turns started through the `agent` RPC can also receive compatible
steering. A visible subagent announcement in a Control UI conversation requires a
result (`result-required`), so compatible human input can join that announcement's
active execution. The execution keeps its existing permissions and required result;
steering does not cancel the announcement. The human input keeps its author and
must be answered without duplicating the announcement. Use `/followup <message>`
for a separate turn instead.

Visible optional completion turns, including subagent completion and command
announcements, can accept compatible human input in a supporting embedded runtime.
Only runtime acceptance promotes that turn to require a visible reply. Hidden
turns, unsupported backends, and input requiring a different execution route leave
new human messages queued for a followup turn that can provide the required answer.
When steering is unavailable, the message runs automatically after the announcement
and its cleanup finish. The input remains queued and can still be canceled while
it waits.

The same signed-in person can steer after reconnecting without reproducing the original connection’s policy snapshot. Browser connections and display names do not define a new requester. The turn keeps its original authority, tool bindings, capabilities, approval destination, and reply routing; incoming caller differences do not expand or retarget them.

A verified personal requester can also guide that exact active session from another transport when an administrator has [linked their channel identity](/concepts/user-model#channel-identity-links). This works even if the arriving channel has fewer permissions or collaborative steering is disabled. Normal channel admission and session access still apply, and the incoming identity link must remain current through admission. Shared token/password ownership, display names, and contributor attribution do not establish that two senders are the same person.

Shared-credential WebUI/WebChat access has a separate owner-authorized continuation rule. In the exact same authorized active session, a channel participant can guide a turn started by Shared Owner, and Shared Owner can guide a channel turn. With collaborative steering enabled, ordinary channel admission suffices. With it disabled, the shared WebUI principal must have current `operator.admin` authority and the channel participant must be a current owner through `commands.ownerAllowFrom` or a linked personal identity with effective `operator.admin` and any required access grant. Pairing or channel allowlisting alone does not grant this exception. Owner or grant revocation before final admission blocks injection.

This does not link identities or identify the human behind a shared credential. Message authors stay distinct, and the active execution keeps its original requester, permissions, personal context, and delegation rules. Two different personal administrators do not gain this exception. Other different-person collaboration remains limited to the same channel, account, conversation, and thread.

Authorized cross-transport continuation also retains the active execution's task-suggestion tools and delivery setting. Steering from another transport neither adds nor removes those tools. A queued new execution uses its submitting transport's setting.

This continuation rule applies to ordinary human guidance. It does not change questions, approvals, cancellation, or explicit cross-session `sessions_send` authorization. It does not bypass access revocation or authorize a new execution configuration. Explicit execution-setting changes, including a different workspace, execution policy, or selected model, can require a followup.

This also applies when a subagent completion resumes the conversation: compatible guidance from the same person joins that completion without changing its capabilities, rather than waiting for a separate turn.

An authenticated Gateway owner with `operator.admin` can steer an active automation,
loop, or visible subagent turn in the same authorized session, even when collaborative
steering is disabled. The incoming message keeps the owner's provenance and live
authorization; the running turn keeps its existing permissions and tool bindings.
This guidance does not answer pending questions under the automation's authority.
The owner-guidance exception does not apply to system-authored direct commands in
a parent conversation, including subagent completion reports. Those commands keep
normal requester-compatibility checks, so a browser correction to a system-owned
direct command stays a followup. A child's active execution is distinct from its
completion report to the parent.

Configured permissions are resolved when each new execution is admitted and remain stable for that execution. Human messages waiting for admission use current policy. Already admitted native work retains its prepared policy while waiting to run. A new delegation resolves current destination policy for the original requester, or for an explicitly selected authenticated participant on a tool that supports `user`. Native delegation retains the original requester. A delegation may intentionally use a more capable agent; selecting a participant does not establish that person’s intent or approval. Cancellation and current-owner checks still apply, and accepted asynchronous work survives normal source-turn completion.

This setting does not broaden cross-session authorization. Explicit `sessions_send(mode="steer")` keeps its requested operation: incompatible steering is refused with guidance to use `mode="followup"`, rather than silently queueing a different operation.

Automatic credential rotation and model fallback also retain the active turn.
New input can steer that turn while the selected model remains unchanged, fallback
is still allowed, and the applicable steering policy permits it. Selecting or locking a model
or pinning a different account can require a followup turn. Answers to a pending question still go to the question's original owner.

[Personal `USER.md` context](/concepts/user-model#personal-user-files-on-a-shared-gateway)
follows the session's assigned human owner, otherwise its authenticated human
creator. Collaboratively steered input retains the active turn's personal instructions; queued or collected messages keep the same session selection. Reassignment
takes effect on the next new turn; it does not replace the running turn's personal
instructions. Personal context selection does not grant tool permissions or
change the approval destination.

发送轮次完成后，接受的跨会话引导会保留所选发送者的源权限。访问撤销仍然可以在提交副本之前阻止输入。

A visible message or send acknowledgment does not mean the active runtime has
consumed it. Gateway chat sends acknowledge saved input custody without waiting
for steering admission behind older queued messages or for the active turn to end.
The built-in runtime keeps an accepted steer pending until its transcript boundary
or receiving-run cleanup. Only an explicitly requested delivery deadline can expire
while the run remains open. If the runtime can withdraw the still-pending input,
it returns to the followup queue. Rejection logs include the runtime's reason, capped
at 512 characters; an explicit delivery timeout is distinct from an initial refusal
to accept input.
Steering and followup delivery retain their original order, and later events report
the input's outcome. The Control UI shows specific notices when an accepted message is
waiting for worker setup or workspace sync.
A steer sent while a turn is creating its worktree or preparing its runtime stays
pending for that turn. Once the runtime is ready, OpenClaw checks whether it can
accept the input. If the turn ends or cannot accept it, the message stays queued
for a followup.
An input already accepted by an embedded run is settled promptly if preparation
ends before it can be consumed, such as when a policy hook blocks the run. Saved
interrupted input follows the existing recovery rules.
Messages waiting for a followup turn appear in the queue above the composer,
including when the Gateway queues a message that could not be steered. They stay
there across reconnects until consumed or canceled, without being sent again.
This also covers messages waiting for a turn during reply initialization, including
command-bearing messages. Slow-send diagnostics attribute these admission waits to `queued`.

当转向回落到后续时，由 `chat.send` 返回的 `runId` 仍然是该输入的公共标识。队列接纳并没有完成它。当后续执行完成时，其终止事件到达，并包含该执行的成功、失败或取消结果。 `collect` 批次使用该批次的结果来完成每个消耗的输入的 `runId`。在消费之前被拒绝、取消或丢弃的输入（包括队列溢出）会立即收到其最终结果。接受到活动转弯的转向在收到其抄本后仍会完成输入的 `runId`，但不会完成活动转弯。

当你希望消息默认进入队列而不是引导当前活动运行时，请使用 `followup` 或 `collect`。当最新提示应替换活动运行时，请使用 `interrupt`。

## <a id="canceling-a-pending-steer"></a> 取消待处理的转向

An authorized Gateway client can withdraw a message still waiting in the OpenClaw
runtime's steering queue or the followup queue, before delivery starts, with `chat.abort({ sessionKey,
runId })`. Use the `runId` returned by that message's `chat.send`. This withdraws
that message without stopping the active run or retrying it as a followup.
After withdrawing a steer from the runtime's queue, sending the same message ID
returns a cancellation error. To send the message again, use a new message ID.

一旦交付开始，取消不能保证撤回或撤消已完成的工作。如果无法确认交付，OpenClaw 会报告不确定性并保留输入而不重播。不确定的转向接收不会停止活动运行或其运行工具。使用 `/stop` 显式停止该工作。

## <a id="debounce"></a> 去抖

内置的队列去抖适用于排队的 `followup` 和 `collect` 投递。在使用原生 Codex harness 的 `steer` 模式下，它还会设置发送批量 `turn/steer` 之前的静默窗口。OpenClaw 的主动转向不使用去抖计时器；在工具启动和模型边界处，它会根据运行时配置的转向排空模式按 FIFO 顺序排空。

## <a id="related"></a> 相关内容

- [命令队列](/concepts/queue)
- [转向](/tools/steer)
- [消息](/concepts/messages)
- [代理回路](/concepts/agent-loop)
- [Codex harness运行时](/plugins/codex-harness-runtime) - 本机 Codex harness上的 `turn/steer` 行为
