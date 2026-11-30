---
summary: "Single ownership of transcript entries: every visible message is in its chat's model history once"
read_when:
  - "更改自动化结果、消息工具发送或警报写入会话记录的位置"
  - "添加将消息发布到聊天中的新路径"
  - "检查 cron 会话目标或传送路由"
title: "对话记录所有权"
---

# <a id="conversation-transcript-ownership"></a> 对话记录所有权

**Partly implemented.** A chat's model-visible transcript is the log of what that
chat showed. One owner writes that log for every outbound message. Scheduled jobs
either run inside a chat or run in the background; they never do both. Steps 1
and 2 are implemented; the job-mode migration remains.

## <a id="problem"></a> 问题

用户回复他们可以看到的消息。在 #168996 之前，聊天显示的许多消息并不在该聊天的模型历史记录中，并且模型历史记录中的某些条目从未显示：

- 发送到另一个聊天的 Cron 结果仅作为仅转录的镜像或 `System:` 意识注释到达收件人。发送到创建聊天的 Cron 结果使用了单独的规范编写器。
- 作业使用 `message` 工具发送的消息作为仅转录镜像存储在接收聊天中。提供程序重播会跳过它们 （[#168683](https://github.com/openclaw/openclaw/issues/168683)）。
- 故障警报已发送，但未写入任何记录 （[#168684](https://github.com/openclaw/openclaw/issues/168684)）。
- A 作业与 `sessionTarget: "session:<key>"` 传递到不同的聊天，将其整个运行添加到 `<key>` 对话中，但没有显示任何内容。

每条路径都有自己的规则，因此每种边缘情况都需要自己的修复。

## <a id="decision"></a> 决定

### <a id="rule-1%3A-the-transcript-matches-the-chat"></a><a id="rule-1-the-transcript-matches-the-chat"></a> 规则1：文字记录与聊天内容相符

当且仅当 C 显示消息时，该消息才处于对话 C 的模型可见历史记录中。在通道确认传送后，它会被写入一次，与显示的消息相同。

允许的异常，每个异常记录为 `warn` 运行诊断：

- 目标聊天绑定到不同的座席。消息已发送；没有智能体的成绩单得到它。
- 有效负载仅是本机的（例如，没有文本的 Discord 嵌入）。消息已发送；没有诚实的文字可写。
- A recovered receipt cannot prove the final delivered content.
- Route discovery lost its live lookup authority after delivery was accepted.

Some channel code sends directly through its platform client, outside core
delivery, so the writer never sees the send. Accepted classes:

- **A reply of the turn running in that chat.** The turn owns its own history:
  native command replies (Discord interaction replies, Telegram native command
  replies) and approval outcomes sent back to the requesting chat.
- **Access control before a conversation exists.** Pairing codes, "not
  allowed" and "not authorized" replies, and provider login device codes. These
  carry codes that must never enter a transcript.
- **Last-resort failure notices.** Telegram's "Something went wrong" after
  dispatch itself threw, and the unavailable ACP binding notice. They bypass
  core delivery so they still arrive when delivery is the failing part.

Approval prompts are not an exception. Telegram and Signal send them through
core delivery, so a prompt for another conversation's approval enters the
approver chat's history once. Approval prompts on Discord, Slack, Matrix,
WhatsApp, iMessage, Microsoft Teams and Google Chat, and Matrix's shared DM
notice, still send directly and are not yet recorded.

### <a id="rule-2%3A-a-job-runs-in-a-chat%2C-or-in-the-background"></a><a id="rule-2-a-job-runs-in-a-chat-or-in-the-background"></a> 规则 2：作业在聊天中或在后台运行

| 模式           | 用户意图                     | 运行住在                         | 结果显示在      |
| -------------- | ------------------------------- | ------------------------------------ | -------------------- |
| **在聊天**    | “每天都到我这里来查看”   | 聊天中的正常转折           | 仅限同一个聊天   |
| **背景** | “每天给我发送一份预算报告” | 它自己的作业会话（允许内存） | 一次目标聊天 |

聊天中的作业无法交付给另一个聊天。后台作业永远不会将其运行情况写入聊天记录中；只有其结果通过规则1到达目标。 今天的目标图如下： `main` 正在聊天； `isolated`和`current`是背景（`current`添加了创建聊天的快照）； `session:<key>` 在向 `<key>` 投递时处于聊天状态，而在向其他地方投递时必须成为具有自己会话的后台作业。

### <a id="one-owner"></a> 一位业主

The outbound delivery settlement writes the history entry for every confirmed visible
send: automation results, failure alerts, `message`-tool sends, and subagent
announcements. It skips a second write only when the producer and resolved
destination have the same canonical session store key. A delivery address or
routing hint never proves that two sessions are the same chat.
That skip prevents the duplicate replies described in
[#99470](https://github.com/openclaw/openclaw/issues/99470).
A same-session reply succeeds without another row. Other skipped writes report a diagnostic.
Cron keeps only generation custody and diagnostics.
The shared writer also owns internal-channel payload and media publication.
Recovery retains a small adapter (`src/infra/outbound/delivery-queue-transcript.ts`) because its receipts prove only normalized,
single-text output, not arbitrary delivered content.

Confirmed documents retain their caption and filename in model-visible text,
plus non-error attachment metadata (kind, label, and MIME type). They do not
grant access to local files or create download URLs. WebChat shows the filename
text when no downloadable reference exists; images retain managed references.
Media preparation must not turn successful document delivery into a delivery
failure merely because the local file is not trusted for embedding.

Same-conversation source-reply markers remain transcript-only: the UI and restart
recovery consume their source-turn and terminal-receipt identities. They do not
add model-visible conversation content. Dispatch's final-reply bookkeeping also
remains transcript-only for UI display when the runtime did not persist a final.

Destination lookup uses the carried route, then a caller-pinned session whose
delivery address matches, then an exact current local binding, and finally the
plugin resolver. The producer's delivery hint does not select the destination.
The local query includes account, address, and thread before detecting ambiguous
owners. Conversation-reference lookups and deduplicated listings cannot answer
that question. It uses existing tables and indexes.

## <a id="considered-options"></a> 考虑的选项

- **选择继续，如 Hermes Agent。** Hermes 在新会话中运行每个作业，并默认提供“即发即忘”功能。 `cron.mirror_delivery` 或每个作业 `attach_to_session` 将带标签的用户消息添加到目标会话。默认拒绝：对已传递消息的回复无需配置即可工作，并且每个作业的切换是用户必须发现的设置。
- **也始终写入创建聊天。** 已拒绝：创建聊天将保留从未显示的消息，因此代理可以引用用户没有看到的内容。运行历史记录已经回答“该作业发送了什么？”。
- **Keep recipient mirrors and awareness notes.** Rejected: several writers, best
  effort, no wait for an active turn, and no idempotency. The single writer keeps
  the delivered text itself. Model context shows that text as labelled user input
  ("you sent this from a separate background run"), not as an assistant turn:
  the conversation's model did not produce it, and a series of unprompted
  assistant turns led the model to continue the series with invented reports.

## <a id="status-and-order"></a> 状态和订单

1. **Done （[#168996](https://github.com/openclaw/openclaw/pull/168996)）.** Cron结果去目标聊天一次，通过规范编写器（`src/sessions/background-session-result.ts`），确认交付后。镜子和意识笔记被移除。
2. **Done.** The outbound send owner writes confirmed visible messages through
   `src/sessions/confirmed-visible-message.ts`, which commits through
   `src/sessions/background-session-result.ts`. Cron, the `message` tool, failure
   alerts, routed replies, Workshop notices, and subagent announcements use the
   same writer.
   A producing conversation keeps its own turn instead of a second delivery row;
   cross-conversation sends enter the destination's model history once. External
   awareness notes and the cron-specific delivery writer are removed.
   Closes #168683 and #168684.
3. **两种作业模式。** Doctor迁移现有作业。在其他地方交付的 `session:<key>` 作业将成为具有自己的会话的后台作业。该作业丢失了 `<key>` 对话作为上下文，因此 Doctor 报告了每个迁移的作业。
4. **向模型显示发布作业** （[#168685](https://github.com/openclaw/openclaw/issues/168685)），因此在已传递的消息上“停止此”不需要查找。

## Limits and risks

- **Repeated assistant turns.** Canonical results survive replay even when their
  text matches the previous assistant message. Transcript-only delivery mirrors
  remain excluded. See [#169369](https://github.com/openclaw/openclaw/pull/169369).
- **Native action settlement.** A plugin action can send through durable delivery
  and also return a native receipt. The two recording adapters can add duplicate
  destination rows. Consolidating them must preserve receipt-only plugin handlers.
- **Recovery.** A recovered send enters history only for a single accepted,
  normalized-text payload. Multi-payload batches and media, presentation, or
  native batches are skipped with a warning because the queue cannot confirm
  their final delivered content.
- **Native projections.** Polls are native-only and are not added to the
  conversation; see [#169297](https://github.com/openclaw/openclaw/issues/169297).
- **Session key parity.** 写入必须位于入站回复使用的确切会话中。 X 存在已知的不匹配 （[#168686](https://github.com/openclaw/openclaw/issues/168686)）。
- **创建聊天的重置。** 重置后隐式路由结果仍然无法关闭（[#169258](https://github.com/openclaw/openclaw/issues/169258)）。根据规则 1，重置聊天是相同的聊天；这需要一个产品决策。
- **Prompt 缓存。** 条目附加在末尾，并且不会重写早期历史记录，因此缓存的前缀保持有效。
