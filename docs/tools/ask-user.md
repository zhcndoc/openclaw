---
summary: "Pause for a human decision or a required manual step without losing the task"
read_when:
  - "你希望代理向用户提出一个结构化问题"
  - "你正在回答或调试一个 ask_user 提示"
  - "你需要了解 ask_user 的 schema、超时或通道行为"
title: "询问用户"
---

`ask_user` lets the agent ask the human one to three structured questions and
wait for the answers. It is for decisions that genuinely belong to the user,
not routine confirmation or information the agent can derive from the request,
code, or a sensible default. Alternatively, `requiredAction` waits for a necessary
human-only step before the agent rechecks its prerequisite and continues the
original task.

The tool is available in primary sessions, including visible sessions created
with `sessions_spawn`, on a surface that supports question input: Discord,
Slack, Telegram, and WebChat (including the Control UI and native OpenClaw
clients). Hidden subagents, ACP sessions, and other non-primary runs do not
receive it, and an explicit tool denial still takes precedence.

On the ACP bridge, iMessage, Mattermost, Signal, WhatsApp, and other surfaces without
question input, the agent asks in ordinary plain text instead of calling
`ask_user`. Approval reactions are separate and remain available. Native agent
runtimes can have their own question tools; this availability rule applies to
OpenClaw's built-in `ask_user` tool.

## <a id="answer-a-question"></a> 回答问题

您可以从任何受支持的对话界面进行回答：

- The web Control UI docks a question panel directly above the composer. For
  multi-question prompts, the panel shows one question at a time and advances
  through a short stepper. After resolution, the panel closes and the chat
  keeps the full question alongside your answer in a compact summary. Skipped
  or expired questions keep their wording alongside the outcome. When you reply
  in the main composer instead, your text stays visible as a user message and
  the resolved question disappears without a summary or **Skipped** rows.
  A pending question from a direct child session also docks in the parent
  chat, marked **Asked by** with a link to the child's session. The parent's
  composer stays available, including its draft and attachments. Collapsing the
  panel does not cancel the question. Answering in either session resolves the
  same question; its history stays in the child's transcript.
  Switching between pending questions preserves both selected choices and typed
  answers, even when typed text matches an option label.
  Use number keys to choose an option and Ctrl+Enter (Cmd+Enter on macOS) to
  continue while the panel, a choice, or an answer field is focused. Plain Enter
  adds a line in **Other**; links, file pickers, and action buttons keep their
  native keyboard behavior.
- TUI 在网关和本地模式下都会显示问题提示。使用箭头键或数字键选择选项，使用 **Other…** 输入答案，或使用 **Skip**。多选提示可让您在确认之前切换选择；多问题提示一次提出一个问题。按 Esc 键返回到作曲家而不应答，然后按 `/question` 重新打开提示。
- Telegram 将每个选项呈现为一个单选问题的全角本机按钮。 **其他…**切换到Telegram的回复输入，但没有解决问题。
- Discord and Slack render native buttons for a single-choice, single-question
  prompt.
- On a supported messaging channel, a plain-text reply can answer a question
  created by an active OpenClaw run when your current permissions match the
  creator's. Reply with a number, an option label, or your own answer. For
  multi-select questions, separate choices with commas.

来自独立 [ 连接的 MCP 客户端 ](/cli/attach) 的问题不携带 OpenClaw 运行的创建者绑定。使用 Control UI、TUI 或本机应用程序中的问题控件回答那些问题，而不是普通的频道消息。

使用 `operator.sessions.write` 的来宾可以回答在他们创建的会话中运行的自己的授权代理的普通问题。 Control UI 在重新连接后恢复这些悬而未决的问题。访问他人的会话不会暴露他们的问题或让他们回答。秘密、管理和无会话问题保留其现有的特权访问要求。回答问题并不授予代理额外的权限。

接受的答案属于等待座席轮次，该轮次可以保存其工具结果并在答案进入对话历史记录后继续。不相关的新用户轮次、更改的转录分支或撤销的运行权限仍然会阻止旧轮次附加响应。

如果独立问题链接在重新连接后无法刷新，请使用 **Retry** 再次加载它，而不会丢失您在该页面中输入的答案。不再可用的问题仍然不可用。

For ordinary decision questions, OpenClaw enables a free-text **Other** answer. The agent must not add an
`Other` option to the authored option list.

切勿使用凭据回答 `ask_user`。当代理需要 API 密钥时，它会使用 [`secrets` 工具 ](/tools/secrets)，其屏蔽提示会存储该值，而无需输入聊天、记录或模型的上下文。

## Required manual steps

If a tool fails to start, try supported recovery within the task's permissions
and finish independent work. Use `requiredAction` instead of `questions` for an
observed step only the human can perform, such as a browser sign-in. The panel
shows the reason, instructions, and optional **Open link** while the run waits.
Code Mode includes this guidance when `ask_user` is available, even if full tool
descriptions are deferred.

Do not invent an approval or manual prerequisite for work the user has already
authorized. An inactive [Goal](/tools/goal) stops automatic pursuit, not the
current user-requested turn: executable work can continue within its actual
permissions without Goal Resume. Do not wait in `ask_user` for Goal Resume or
any native session control that requires an idle session. If such a control is
genuinely needed, explain it and finish the current turn so the user can use it.

Opening the link does not answer the question. **Ready to recheck** returns
`status: "ready_to_verify"`: the agent must re-observe the original target through
its owning tool. The OpenClaw agent runtime refreshes its tool catalog before
continuing so a completed sign-in can make its tools available. The answer is not proof of authentication, permission, or
successful completion, and it grants no additional authority. The agent
continues from the conversation's recorded progress only when the prerequisite
is actually satisfied, without repeating completed or uncertain side effects.

For `status: "action_unresolved"`, follow `nextAction`: **Stop this task**
(`declined`) ends the task; **Skip** (`cancelled`) or expiry (`expired`) leaves
dependent work blocked but allows independent work on an active request. A new
composer message replaces the request without satisfying the step. Do not
repeat the handoff. Manual steps do not accept free-text answers.

Reuse existing approval and native permission cards when they already own the
interruption; this is not another approval prompt. An incorrect denial must be
fixed at its gate. An unavailable capability must be described honestly rather
than offering an unsupported action. The tool does not seize or arbitrate browser
or desktop control; their existing ownership rules still apply.

The wait is attributed to the original run and retains its cancellation and
current-authority checks. It uses the existing process-local question lifecycle,
not a durable recovery ledger. A Gateway restart or an aborted/replaced run does
not turn an unresolved step into success.

## <a id="platform-behavior"></a> 平台行为

Answers work on the surfaces listed above. The web Control UI and TUI show one
question at a time; collapsing the prompt restores the composer
with a slim pending-question indicator. The TUI's `/question` command reopens
it, and a plain reply still answers an eligible pending question. iOS, macOS, and Android show
inline cards; multiple questions stay stacked as an intentional touch-friendly
idiom. The TUI keeps a compact resolution notice in the chat; other platforms
keep the question-to-answer summary without timed eviction. **Skip** is
available everywhere and declines the entire prompt.

Multi-question and multi-select prompts use readable text on Discord, Slack,
and Telegram; reply in text to answer them. The Control UI and TUI keep the
full structured stepper. The TUI shows the time remaining, dismisses expired
prompts, and restores pending questions
for the selected session after reconnecting or switching sessions. Local mode
keeps questions in the running process; they do not survive exiting the TUI.

A turn started through the `agent` Gateway method with a supported messaging
channel target also delivers its question to that conversation. The question is
an explicit tool message; automatic final-reply delivery is configured separately.

## <a id="async-questions"></a> 异步问题

Codex async questions use the same panel above the Control UI composer. They open
without taking keyboard focus and leave the message box available while the agent
continues working. Collapse the panel to keep a compact unanswered-question count
and the current question visible. New messages, the question's own completed
turn, and collapsed work history do not dismiss the question or reopen a minimized
panel. When a later run completes successfully, older reminders leave the dock.
Overlapping runs, commentary, interruptions, and failed runs do not retire a
question. A later successful turn can move older reminders into history; restarting alone
does not.
The transcript keeps the question with **No longer pending** and an **Answer**
button to reopen it. Reopening preserves the draft until you submit, skip, or a
later run completes. Moving a reminder into history never answers it, grants
permission, or marks its underlying task complete.
The question dock also stays available when a plugin replaces the composer.

使用面板的请求箭头在待处理的请求之间切换，而不会丢失答案草稿。新的阻塞问题优先；通过相同的导航仍然可以使用异步问题。提交异步答案会使用现有的发件箱和重试控件发送普通聊天消息。跳过会从 Dock 中删除该请求而不发送答案。成绩单保留摘要。单独最小化既不能回答也不能跳过问题。

问题摘要显示您的答案是否已在保存的对话历史记录中排队、发送、失败或确认。如果重新连接后传送失败或变得不确定，**Retry answer** 会重试现有的发件箱消息，而不是提交第二个答案。 **Discard** 删除该排队的答案，并在该对话当前打开的窗格中重新打开其保留的草稿。重新加载后，保存的回复仍保持确认状态，包括在发件箱中编辑的答案或包含引用的问题标题。当这些标题使各个答案不明确时，摘要会显示已保存的回复文本而不将其拆分。

## <a id="timeout-and-no-answer"></a> 超时和无答案

默认超时为 900 秒。 `timeoutSeconds` 被限制在 30 到 3600 秒的范围内。这是最长的人工等待时间，受早期代理运行取消或当前模型尝试超时的影响。待决问题不会暂停或延长该尝试的执行预算。

For an ordinary decision question, if it expires or is cancelled before an answer arrives, the tool
returns `status: "no_answer"`. The agent then continues with its best judgment.
An aborted agent run cancels its pending Gateway question.

In the Control UI, a reply from the main composer can answer one ordinary
question in the active turn, including an answer outside its options. It appears
as a user message without starting another turn. For a multi-question prompt,
the Gateway passes the text to that same turn as a new instruction instead of
guessing which question it answers. The question panel and its summary disappear.

The same replacement behavior applies to required manual steps and credential
requests, but does not complete the step or store a credential. The manual step
remains `action_unresolved` and dependent actions remain blocked; credentials
belong in the protected question input, never the chat composer. Child-session
questions, MCP forms, commands, and explicitly queued messages keep their existing
input handling. A rejected message does not dismiss the pending question.

Gateway 问题记录包含可选的来源 `runId`。客户端可以使用它将提示及其最终答案摘要与正确的代理轮次保持关联， 包括在重新连接并通过 `question.list` 或 `question.get` 恢复问题之后。

## <a id="tool-schema"></a> 工具 schema

```ts
{
  questions?: Array<{
    id: string; // unique snake_case answer key
    header: string; // short label; truncated to 12 characters
    question: string; // one sentence
    options: Array<{
      label: string;
      description?: string;
    }>; // 2-4 options
    multiSelect?: boolean;
  }>; // 1-3 questions
  requiredAction?: { // use instead of questions
    reason: string; // specific observed blocker
    instructions: string; // supported human-only step
    url?: string; // verified HTTP(S), no embedded credentials
  };
  timeoutSeconds?: number; // integer; default 900, clamped to 30-3600
}
```

当 `multiSelect: true` 时，用户可以选择多个选项。每个问题的答案值都以数组形式返回。

示例已回答结果：

```json
{
  "status": "answered",
  "answers": {
    "answers": {
      "deploy_target": ["Staging (Recommended)"]
    }
  }
}
```

外层`answers`是协议的`QuestionAnswers`信封；其内部 `answers` 映射由 `questionId` 键入，每个问题都有一组选定的值。

## <a id="model-guidance"></a> 模型指导

面向模型的契约告诉代理要：

- use ordinary questions only for genuinely user-owned decisions;
- use `requiredAction` only for a specific, supported human-only step;
- ask 每次调用只询问一个问题，除非必须一起提交多个答案，因为单问题提示可以使用本机消息传递控件；
- 将每一个可选择的选择都放在`options`中，而不仅仅是在问题散文中；
- 仅当可以同时选择多个选项时才使用 `multiSelect`；
- 将推荐选项放在第一位，并在其标签后加上 `(Recommended)`；
- 省略手动编写的 `Other` 选项，因为自由文本会自动添加；
- continue with best judgment after ordinary decision `no_answer`;
- verify the actual prerequisite after `ready_to_verify`;
- keep dependent work blocked after `action_unresolved`.

代理不应使用 `ask_user` 来询问是否可以继续，或用于确认其自身的计划。

## <a id="related"></a> 相关内容

- [Secrets](/tools/secrets) — 当答案是秘密时的凭证安全路径
- [Control UI](/web/control-ui) — 停靠答案面板出现的位置
- [工具概述](/tools) — 内置工具表面的其余部分
