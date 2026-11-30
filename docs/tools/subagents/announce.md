---
summary: "子代理如何报告其结果、公告上下文块以及为什么首选 sessions_history"
title: "分代理公告"
read_when:
  - "您正在调试缺失或重复的完成"
  - "您需要公告上下文块中的字段"
  - "您正在从代理轮流中读取子记录"
---

## <a id="announce"></a> 通知

子代理通过完成交付进行报告：

- 将完成的孩子成绩交给请求者；交付不会要求孩子生成单独的公告。
- Runs 与 `expectsCompletionMessage: false` 一起生成，完全跳过完成交付；运行注册表将其交付记录为不需要的。
- 子代理必须返回有意义的结果或具体的阻止程序。精确的子 `NO_REPLY` 响应或无输出无法满足丢失子结果并触发正常的丢失答案恢复。没有可见结果的保留完成将作为 `(no output)` 传递给请求者，包括当多个子结果收集在一起时。
- 通过记录完成和源消息传递事实来抑制重复传递。子代理和内部父级审核轮次不使用静默令牌进行重复数据删除。

While a completion waits for its requester, its delivery record carries
`requesterDelivery.state: "waiting"`, the continuation `runId` once assigned, and
`blockingRunId` when another requester turn holds the mailbox. Pending handoffs
have no terminal non-delivery disposition. Once the transcript owner commits the
input, it immediately records `state: "consumed"` and the consuming run in the
registry, before the requester source settles. Registry readers use that stored
fact directly.
A result waiting behind its recorded blocker stays pending while that execution
still belongs to the live requester. When the turn ends or yields, normal
completion admission resumes.
An ordinary requester run ending or a later follow-up taking over does not discard
the waiting results. An accepted completion turn keeps its delivery; findings not
yet accepted remain pending for the requester's next turn.
Public completion delivery resolves the requester's current session admission.
If that turn is still preparing its backend after recovery, delivery waits for
readiness before steering, rather than queuing the result behind the waiting parent.
An idle requester receives a fresh completion input.
Consumption is distinct from sending a reply to the user. A later cancellation
does not turn a consumed private result into failed delivery; restart recovery
and the existing completion retention window remain unchanged.
Public settle turns also preserve the accepted input's sender attribution across
restart. A matching restart-interrupted processing receipt resumes that same input
and run, using its committed bytes without repeating transcript hooks or appending
the child result again. Completed and intentionally stopped processing receipts
remain final.

A requester completion turn may finish with `NO_REPLY` or no visible text. That
settles the child's completion without a retry, an extra model turn, or a notice.
The parent decides whether to tell the user; later parent turns own any
outstanding answer. A child task itself still owes its result; this quiet
settlement applies to the parent reviewing it.

A requester completion turn commits the child results to the requester transcript
before it calls the model. A committed result is never dispatched again, even if
the turn later fails, is aborted by Gateway shutdown, or its reply does not reach
the channel.

### Child status in requester history

When the completion turn cannot run or does not consume the result (the wake is
refused, aborted before admission, or the requester's delivery path fails),
OpenClaw appends the child's end state to the requester transcript once, as
model-visible history, and settles the delivery. This applies on the first
failure to every child that owes a completion, including legacy rows without an
explicit completion mode. There is no retry ladder, suspension, expiry or
user-visible delivery error. The entry is not shown as a chat row; the user sees
the parent's own reply and the child card.

The entry names the child label, session and run, and its status:

- `completed`, with the child's result (at most 8,000 characters per child and
  32,000 per entry; a truncated result from a kept child says to ask the child for
  the rest with `sessions_send`);
- `failed: <error>`, `timed out` or `interrupted by Gateway restart`, followed by
  "If you still need this work, resume it with sessions_send or start a new child
  with sessions_spawn.";
- `killed`.

The parent reads the entry on its next turn and decides whether to tell the user,
resume the child, start a new child or ignore it. A yielded requester whose
continuation never ran ends as an ordinary run; the entry is in its history.
Stopping the parent's turn does not discard a finished child's entry; a deleted
requester receives nothing.

A completion turn that fails before it starts still gives the user a visible
outcome. When the turn delivers to the requester's channel, OpenClaw sends one
failure notice there. A direct-message completion that owes the user a reply
sends the child's result as text instead; it does the same when the model ends
without a usable response. A turn that started and then failed gets neither,
because its reply may already have been sent.

Completion rows that older builds parked as suspended are settled the same way
once, on the next registry sweep, without a wake.

默认情况下，交付取决于请求者深度：

- 顶级请求者会话使用后续 `agent` 调用。外部对话使用`deliver=true`； WebChat 对话与 `deliver=false` 保持会话状态。
- 嵌套的请求者子代理会话接收内部后续注入（`deliver=false`），这样编排器就可以在会话内综合子级结果。
- 如果嵌套的请求者子代理会话已消失，OpenClaw 会在可用时回退到该会话的请求者。

Completion follow-up turns retain live operator-source custody when available.
A batch uses that custody only when every member has the same live source and
permission ceiling. Missing, revoked, or mixed custody uses the System write-only
baseline instead; it does not refuse the result or borrow a sibling's permissions.
Gateway admission still checks access to the selected requester session.

Model fallback and other model-routing updates do not invalidate prepared
completion or child follow-up authority. Changes to session identity, lifecycle,
spawn lineage, tool policy, sandbox, or execution host still reject stale work.

New-turn capability preparation refreshes stale inherited session metadata once
per affected lookup before evaluating current policy again. This lets ordinary
metadata updates coexist with child follow-ups and completion turns. It does not
renew an active turn's retained authority: session replacement, policy revocation,
and closed owners still fail their existing checks.

请求者回合的捕获源拥有完成路由，包括 `sessions_yield` 之后和子暂停通知。 WebChat 源不会从会话继承先前的外部目标。如果没有捕获的来源，则存储的交付路线仍然是后备；显式外部路由仍受支持，而无需清除该历史记录。

对于顶级请求者会话，完成模式直接传递首先解析任何绑定的 conversation/thread 路由和挂钩覆盖，然后从请求者的来源和兼容的存储路由中填充缺失的通道目标字段。即使完成源仅标识通道，这也会使完成保持在正确的 chat/topic 上。当覆盖选择不同的聊天或主题时，它不会继承先前路由的线程。保留来自绑定或钩子的显式线程。

在构建嵌套完成结果时，子完成聚合的范围仅限于当前请求者运行，从而防止过时的先前运行的子输出泄漏到当前公告中。当通道适配器上可用时，公告回复会保留 thread/topic 路由。

When a completion or settle turn has only a source-bound `message` grant, it can
send the completed work's photos and files using `media`, `attachments`, or media
directives, with or without text. Normal outbound media validation still applies,
including local-file roots. The grant cannot change the destination, channel,
account, or thread, or perform actions other than `send`. Explicit `replyTo` stays
limited to the current message or thread; inline reply and audio directives remain
restricted. See [message tool access](/tools#configure-access-and-approvals).

After `sessions_yield`, each finished child result in the frozen batch wakes the
parent as soon as it and its descendants settle. Siblings that are still running,
or paused on their own `sessions_yield`, keep their completion wake and wake the
parent again when they finish; a result is delivered once. The wake names the
siblings that are still working, so the parent can act on the ready results or
call `sessions_yield` again to wait for the rest. A still-running child from an
earlier requester turn does not delay that batch's result; the earlier batch
retains its own completion wake.

Private results are addressed to the current requester chat by its recorded agent
and session key, regardless of the session store path recorded at spawn. If a new
session, a reset or a compaction successor replaces the chat's session before the
batch can deliver, the results go to the chat as it is now, as private input.
A deleted chat drops them. A full reset also cancels the chat's unfinished children
(see [Reset a conversation](/tools/subagents/nesting#reset-a-conversation)).

Completion and settle run IDs stay within the 256-character execution-identity
admission limit, including nested completions. IDs that fit remain unchanged;
longer IDs retain their routing prefix and continuation markers with a SHA-256
digest of the full identity. Batch size and nesting therefore do not prevent
completion admission when execution-identity collection is enabled.

Completion inputs retain their own turn identity across compaction and runtime
context messages.

直接子结果传送会在请求者会话上排队的工作之后记录其副本镜像。发送无需等待该附加即可完成，因此等待其子级的请求者可以恢复。这些标记的镜子记录历史，而无需关闭打开的键控输入；普通的最后回复仍然结束了。成功发送后，镜像仍会尽力记录。

A completion steered into the requester's active run counts as delivered once the
steer commits, even if its delivery owner changes afterward. A confirmed handoff
remains delivered even if its receipt callback fails; cleanup must not replay an
already consumed result.

Restart checkpoint reconciliation retains the confirmed delivery evidence before
clearing the active recovery claim. A terminal run ID alone is not proof that the
requester received its result.

If a chunk in a direct-message text fallback fails or is aborted after earlier
chunks were sent, OpenClaw does not resend the chunks the recipient already
received.

### <a id="private-parent-completion"></a> 私人父完成

Set `completionTarget: "parent"` on `sessions_spawn` to return the result in a
private turn of the original requester session. The parent reviews the result,
continues unfinished work, and settles the reviewed input. Private processing
may finish silently; it does not by itself satisfy
an outstanding user reply.
OpenClaw does not automatically send the child result, parent final, or
generated media to a channel. The parent can still choose to send a message
through its permitted tools. When the requester has no current conversation or
delivery target, the private completion guidance tells it to record its final
reply in the session for the requester; no messaging send is needed.

If the parent called `sessions_yield` while waiting for private children, the
yield hands the conversation back to it. When those children settle, the parent
resumes and answers the original conversation under its normal reply rules: with
automatic replies its final text is delivered; with `visibleReplies:
"message_tool"` it must send the answer with the `message` tool, and plain final
text stays internal. Child results stay internal input, and nothing is sent
automatically on the child's behalf. The resumed turn goes to the parent chat
by its session key: if the session is replaced (for example by compaction) before
the parent resumes, the current session receives the results as private input.

此选项仅支持隐藏、本机、一次性运行。它不能与 ACP、`collect: true`、`visible: true`、`thread: true`、`mode: "session"` 或 `expectsCompletionMessage: false` 组合使用。它不会更改默认完成模式。

Finished private results remain in the registry until the spawning parent turn
settles. A normal parent finish releases each ready result for private review;
`sessions_yield` hands the results to its existing child batch instead. A removed
parent drops the result; any other chat never receives it. When a settled
batch contains a private result, the child findings stay private input to the
parent's review or yielded continuation; ordinary siblings retain their individual
completion delivery.

在产生之前检查已完成子级的状态不会消耗或使其私有结果无效。

Waiting for the spawning parent turn does not settle a private result. A normal
parent finish releases it for delivery. After `sessions_yield`, the yielded batch
owns delivery; individual child cleanup does not settle that batch's result.

会话控制仍然需要当前调用者的权限。完成报告不会转让原始人员的权限。与原始请求者轮次保持授权清理，并在适当时使用轮次后自存档，而不是请求仅通知轮次来获取所有者权限。将 `sessions_send` 与 `mode: "notify"` 结合使用以进行仅上下文更新；正常的对等后续仍然遵循目标对话的回复要求。

Child follow-up results retain access to the same requester session when its
lifecycle revision advances. Each delivery attempt still checks current session
access and requester authority; revoked authority cannot receive the continuation.
Private completions continue to wait behind an active requester turn.

使用在整个运行过程中支持此选项的构建。较旧的版本无法恢复私人完成交接，并且可能会在降级后丢弃它们；现有的会话记录保持独立。

### <a id="announce-context"></a> 通知上下文

announce 上下文会被规范化为稳定的内部事件块：

| 字段          | 来源                                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| 来源         | `subagent` 或 `cron`                                                                                     |
| 会话 ID    | 子会话 key/id                                                                                     |
| 类型           | announce 类型 + 任务标签                                                                               |
| 状态         | 根据运行时结果推导（`ok`、`error`、`timeout` 或 `unknown`）——**不是**根据模型文本推断 |
| 结果内容 | 子代理最新的可见 assistant 文本                                                             |
| 后续操作      | 指示审查结果、继续未完成的工作并报告结果                       |

The result is the child's complete visible final answer for the completed run,
including ACP-backed runs and CLI fallback transcripts. A later turn in the same
child session does not replace that run's answer. Native answers preserve the same
text-block boundaries as terminal results. Already displayed replies retain their
recorded display text, and media references remain available for parent review.
Once cleanup and requester obligations
have settled, the in-memory registry keeps a short task preview and lifecycle
metadata. Full task and result text remain in SQLite and are loaded for selected
reads or later mutations. Pending delivery, cancellation, and yielded work keep
their payloads until those obligations settle.

Restart recovery includes finished results whose requester has already settled,
even when that requester has no interrupted-run marker. Lost process-local custody
does not block delivery: recovery uses the System baseline when no live same-source
custody remains. Pending delivery is not eligible for completed-run retention
cleanup. Existing wakes resume through startup recovery.

Registry removal records a `child_delivery_removed` session-state event in the
same transaction. It identifies the run, its delivered, suspended, or discarded
outcome, and the removal reason without copying result text. These receipts use
the existing session-state history retention (30 days, at most 50,000 events);
removing the short-lived registry row does not erase the delivery evidence.

如果同一运行的完成收据未按顺序到达，则具有较新生产者结束时间的收据拥有回复。相同的结束时间保留第一个接受的回复；具有较新结束时间的更正可以取代它。

OpenClaw keeps each child result's own characters inside its prompt-data block, so
a requester can quote it exactly: markup, entities, ampersands and tabs arrive as
the child wrote them. Only a `<` that would open or close a data block, an
OpenClaw prompt-region marker or an OpenClaw `<<<…>>>` delimiter is escaped as
`&lt;`. Task titles stay fully escaped. Several results keep a stable order, and
completion findings have a strict shared 160,000-character cap, including
escaping and framing. Small answers stay intact; larger answers keep
their beginning and an explicit truncation marker pointing to `sessions_history`
with the child session key. `sessions_history` truncates text fields to 4,000
characters; this pointer does not provide lossless retrieval of an omitted tail.
Each shown child keeps its task and status, with result heads sharing the remaining
space above a small floor. If even floor-sized blocks would exceed the cap, the
remaining children become one bounded summary line with their count, the first few
session keys, and guidance to inspect them with the session tools. Ordering stays
deterministic. The bounded lifecycle snapshot and retained complete transcript
stay separate from these prompt limits.

最终回复为空的成功子级将保留在批次中，并包含其任务标识、`ok` 状态和 `(no output)` 结果。其成功执行状态不满足要求的结果。

对于嵌套工作，后代的发现可以帮助孩子形成答案。孩子自己的最终答案会传给父母。通过消息工具传递的最终答案通过其记录的源传递仍然具有权威性，即使后来的终端响应是空的或无声的。

当子级清理在父级恢复之前完成时，完成传递可以读取现有的注册存档。 Control UI 的 **Tasks** 检查器还会在清理删除其实时会话后读取已完成运行的保留转录本。即使重复使用会话密钥，分页仍会绑定到该运行的存档。删除后，特定于儿童的共享元数据不再可用。因此，存档预览需要不依赖于该元数据的现有会话访问权限，例如网关管理员访问权限。配置文件范围的读者无法恢复已删除的子任务对其父任务的访问权限。保留子会话会保留其正常的共享检查。超大文本记录使用正常历史记录大小通知。超过 8 MiB 的单个存档记录会使任务历史记录在读取器解码之前不可用，以绑定每条记录的解码内存。此限制也适用于具有相同会话密钥的其他保留代：运行成员资格存储在转录记录内，因此不可读的候选者会阻止读者建立唯一的匹配，即使所请求的运行自己的存档很小。读者报告不可用，而不是跳过未分类的一代。此读取限制不会更改保留的存档或完成交付的最终答案扫描仪。任务将此报告为不可重试的预览限制；刷新无法解决。

终端运行失败会报告失败状态，而不重播捕获的回复文本。当从子级存储的会话中恢复完成时，将为父级保留其记录的故障或超时诊断。 Tool/toolResult 输出不会提升为子结果文本。

### <a id="stats-line"></a> 统计行

默认公告有效负载在末尾包含一个统计行（即使在包装时）。私有父完成忽略可变的使用统计信息，因此重试的切换保持相同的输入：

- 运行时（e.g. `runtime 5m12s`）。
- 代币使用情况（input/output/total）。
- 当已配置模型定价时的估算成本（`models.providers.*.models[].cost`）。
- `sessionKey`、`sessionId` 和转录路径，以便主代理可通过 `sessions_history` 获取历史或在磁盘上检查文件。

内部元数据仅用于编排；面向用户的回复应改写为正常的 assistant 语气。

孩子安定下来后，阅读一次用法。如果尚未记录使用情况，则统计行显示 `tokens unknown`；完成交付不等待它。

### <a id="why-prefer-sessions_history"></a> 为什么优先使用 `sessions_history`

`sessions_history` 是在 agent 回合中从子级读取转录内容时更安全的编排路径：

- 保留文本（包括凭据），无需秘密屏蔽。
- 会截断长文本块（每块 4000 字符），并丢弃思考签名、推理回放载荷以及行内图片数据。
- Caps 在 80 KB 返回消息；可以删除较旧的行或将过大的行替换为 `[sessions_history omitted: message too large]`。
- 当存在 `nextOffset` 时，使用它向后分页读取更早的转录窗口。
- 返回结构化历史记录，而不是 `/subagents log` 的简单聊天行。推理标签、`<relevant-memories>` / `<relevant_memories>` 包装器和工具调用 XML 可以保留在消息文本中：`sessions_history` 不应用日志命令的辅助散文清理程序。有关召回保证，请参阅 [ 会话工具](/concepts/session-tool#listing-and-reading-sessions)。
- 当你需要逐字节的完整转录时，原始磁盘上的转录检查是后备方案。
