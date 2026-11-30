---
doc-schema-version: 1
summary: "Composer 控件、脚本渲染、侧聊和托管嵌入"
read_when:
  - Using the composer, tool cards, or session panels
  - "从聊天中查找并安装功能"
  - "渲染表、美人鱼图或托管嵌入"
  - "调整转录布局或消息宽度"
title: "聊天"
sidebarTitle: "聊天"
---

How the chat pane behaves: session controls, the composer, and how the transcript renders.

Session sharing distinguishes owners, members, and viewers. A read-only session does not grant permission to send messages. Public sharing asks **Make this session public?** before publishing. Review the conversation and images for private information: disabling public access cannot recall downloaded copies.

## Goals, questions, and recovery

A goal belongs to a session. Saving an edited goal does not start a reply. Replacing
its objective during a reply interrupts that reply, updates the objective, and
resumes the goal. If you switch sessions while entering a goal, cancel the entry
and select **Goal** again in the session you want to use.

If an answer cannot be sent, its draft stays saved so you can retry. If browser
storage fails, keep the tab open or copy the draft before reloading. A goal update
that cannot save its recovery request is not sent; free browser storage and try
again. For an unconfirmed goal update, use **Check outcome** before changing it.

**Session paused as a precaution** means the provider has findings to review
before the session can continue. Queued messages stay held; review and retry each
message separately after continuation is accepted. A session stopped without
reviewable findings cannot continue.

An existing session with an empty transcript shows **No messages yet** and keeps
the composer available. The agent welcome and recent sessions appear only on the
**New session** page. If no model is configured, the existing session's composer
banner still offers **Set up a model**.

Click a session-menu submenu, such as **Assign to…**, to open it immediately.
Hovering still uses a short delay so moving across the menu does not open every submenu.

当可见对话未填满聊天窗格时，包括最新历史记录页面为空或隐藏工具活动时，布局稳定后会自动加载较早的历史记录。一旦预取余量被填满、每次打开三个自动页面后、历史记录结束或请求失败时，填充就会停止。已填充视口的第一页不会启动此自动加载。向上滚动或选择 **更早显示** 以加载更多或重试。隐藏窗格、背景选项卡以及编程或维护滚动不会触发自动加载。不完整的历史记录页面不会显示新聊天欢迎屏幕。

Hidden history rows do not end pagination while older source rows remain. The
Gateway continues from the consumed source boundary, including hidden rows, and
stops offering earlier history when that source is exhausted.

启用 **设置 → 实验室 → 语音气泡** 来尝试实验视图（默认关闭）。启用后，主页默认使用气泡。会话菜单的 **View → Speech bubbles** 选项仅更改该对话。对于该网关，显式选择保留在该浏览器中；禁用实验室会恢复标准视图而不清除它们。重新启用实验室会恢复这些选择，包括明确的主页选择退出。每组中的第一条消息指向其现有的头像；后面的消息保持圆角。评论保留在记录中，而标记的活动行会展开以显示常用的工具卡和输出。动画点标记当前工作状态，而不是已完成的工作。启动、批准、问题和子代理等待控件保持其独特的外观。文本在到达时出现，包括工具调用或最终响应之前的短片段。

If an inactive run's saved history ends during tool use and has no terminal
assistant message, Chat keeps its commentary and tool activity visible. It marks
the run **Interrupted** only when the Gateway recorded that run as aborted; a run
that ended while its background command keeps working is not marked. This
presentation does not resume the run or recover an answer that was never saved.

Archived sessions keep earlier messages and recorded failures readable in the
transcript. Past run failures do not show a recovery banner above the archived
composer; unarchive the session to continue the conversation.
Before you archive or delete a session with enabled linked automations, the
confirmation shows their names and any available schedules in read-only cards.

Commentary written alongside tool calls stays in place as its own row, and those
calls join the activity group that follows it instead of appearing as separate rows.

Tool activity names the recorded action and its target, such as a file, command,
or conversation. Consecutive eligible actions share a factual summary such as
**Read files, ran commands**. Expand the group to inspect individual inputs,
outputs, and outcomes. Narration and events with their own placement separate
activity groups.

Recorded actions inside Code Mode follow the same presentation rules. Their
execution title and source remain available in the call details. An execution
without representative child actions keeps its descriptive title in the activity
row, including when it fails. Starting another Code Mode execution does not by
itself start another visual group. Activity
summaries stay dimmed until hover or keyboard focus brightens their text, without
an icon tooltip; screen readers retain the exact tool identity. The **Worked for**
header shows elapsed time without adding a tool-call counter when expanded.
When a run finishes while you are reading earlier work, that work stays open
and your reading position is preserved. If you are following the end of the
conversation, completed work folds above the answer. Opening saved history keeps
completed work folded until you expand it.
The **Worked for** summary and reply metadata use the same saved elapsed time,
from the initiating message to the last recorded output for that run. This includes
request preparation and waiting, not just model execution. Starting another turn
or reloading the same complete history does not switch the timing source. If either
saved endpoint is unavailable, the elapsed duration is omitted.
Tool Search calls use the called tool's name, icon, and input details in tool rows
and activity summaries. Built-in tools use semantic icons, including an envelope
for messages, a calendar clock for scheduled jobs, and an image for image generation.
Shared tools keep their semantic icons regardless of the provider. Tools owned by
installed third-party plugins may show the plugin logo when the Gateway has
confirmed a non-OpenClaw ClawHub publisher. Bundled and OpenClaw-published plugins
keep their monochrome activity icons. When an installed, non-bundled plugin
owns an MCP tool but provides no activity artwork for it, chat can use the
plugin's icon instead, even for an OpenClaw-published service wrapper. Missing
or unreadable artwork falls back to the normal tool glyph; unknown tools use a
puzzle icon.

Choose **View → Inline command trail (this browser)** in the session menu to show
compact command, read, and search rows in conversation order while work is running.
Command output advances in place; expand a row for captured output and details.
Grouped tool activity remains the default. This preference does not change which
completed dashboard turns show **Worked for…**. This preference stays in this browser for this Gateway.
If the trail cannot load, grouped commands remain available. Turn the option off
and on to retry; the error’s details retain the technical failure.

A tool stops showing **Running** when its completion arrives, even while the
parent turn continues. If that completion does not establish success or failure,
the row keeps the tool's known purpose and shows **Outcome unknown** separately.
Reloading history preserves the recorded purpose. In imported Claude CLI history,
a tool result without an error flag counts as completed, just as it does live.
A saved call without a loaded result shows **No result available** rather than
counting as an unknown outcome.
Live execution facts and the active run’s replay snapshot establish **Running**;
the run being active alone does not. Refreshing the same session retains those
facts until history records an outcome. Partial output alone does not finish a
tool.

当回合仍在工作并且有子代理运行时，其工作指示器以其计数结束，例如 **3 子代理正在运行**，并在完成时倒计时。选择计数会在其列表中打开 **Subagents** 面板。启动或发现子代理不会自动打开面板或更改您选择的面板。不是子代理的子会话不计入该计数。

在回复下，每个未完成的子代理都有自己的行，显示其名称和当前活动标题。当活动发生变化时，行保持启动顺序，并在子代理完成时消失。在当前运行的标题可用之前，该行会显示 **Running**、**Queued** 或 **当子代理已委托其自己的工作时在子代理上等待**。选择一行以在 **Subagents** 面板中打开该子代理，或者在面板未列出该子代理时打开其会话。这些行重复使用聊天加载的子代理列表；他们不会加载每个孩子的成绩单。

When a direct child session, such as a visible session started with
`sessions_spawn`, asks with `ask_user`, its pending question also docks above
this chat's composer, marked **Asked by** with a link to the child's session.
The composer remains available without interrupting typing or removing
attachments. Collapsing the panel does not cancel the question. Answering from
either session resolves the same question; the child continues and the answered
question stays in its transcript. Only the immediate parent receives this panel;
Home's implicit links to other sessions do not count as delegation.

When a turn hands off with `sessions_yield`, an acknowledgment it recorded is
the agent speaking: it appears as ordinary assistant text at the end of that
reply, with Markdown, and stays there after the agent resumes. Put answers in
normal assistant text; the acknowledgment is meant as a brief waiting status.

While a confirmed handoff waits on child sessions, its status reads **Wait for
subagents**. This status belongs to the turn that actually handed off; it has no
parent-idle elapsed clock. Child activity by itself does not create a waiting
status on a completed parent turn.

When the parent resumes, the handoff records a **Resumed** rule with the duration
of that completed handoff. Its duration stays the same after reload. Expanding
the rule lists the child sessions it waited on and their current status, such as
**Running**, **Paused**, **Needs your input**, **Failed**, **Stopped**, or **Done**.
Each name links to the child's session when the chat's own access-scoped child
list includes it and this pane can open sessions; otherwise it stays plain text.
Cmd-, Ctrl-, or middle-click opens a linked child in a new tab.

A parent update that receives `already_pending` from `sessions_yield` has not
created another handoff. After that update settles, it does not leave a stale
waiting status or start a new idle clock, even while an earlier child continues.
The intervening user message starts a request of its own, so it does not mark
the original handoff as resumed. A later automatic child completion gets an activity row
with the agent completion and when it happened, rather than inventing a new
confirmed handoff or child list. Its settled duration and the completed reply remain
after reload.

The parent’s own working indicator remains visible while the parent is actively
working. There is no additional waiting-status line above the composer. Tool rows
you opened stay open through the handoff. A `sessions_yield` waiting for an
incoming message without an acknowledgment shows the centered status **Waiting
for a message** until it resumes. Private continuation context stays hidden.
Turns with only tool calls use the usual activity rows; entries with nothing
displayable do not leave an empty assistant reply.

When everything it waited on has finished, the block stays as it is, without a
working indicator, until the turn resumes. Its answer then continues in that
same block, with one footer at the end. Below a spoken acknowledgment, a thin
**Resumed · 9m 32s later · 3 sessions** rule marks where it picked up again;
select it to see the children it waited on and their current status. Until the
chat's own subagent list has loaded, the rule shows the wait time alone. Tool activity that
resumes with nothing written in between joins the activity row from before the
handoff, unless a **Resumed** rule marks the resume.

Work the agent picks up again on its own continues the block it belongs to, with
or without a handoff: when a background command finishes, when the Gateway
restarts during a run, or when a subagent of this session finishes. An activity row
such as **A background command finished · 3m later** marks where work picked up
again. A subagent completion shows its outcome once in the existing agent
activity row, with the elapsed time alongside it. An earlier answer stays in
place above the activity. A
heartbeat, a scheduled automation, or a message from another person or session
still starts a block of its own. In dashboard sessions, tool activity recorded after the resumed
answer, such as the step that sent it, joins the activity before that answer,
so the answer stays last; a step that failed there stays where it happened. The
working indicator
and the closing **Done in…** line then
describe the whole request: time since you asked, including the wait, and
output tokens from the runs in that block. The token count is left out when the
pane did not see all of those runs, for example after a reload during the wait.
When the loaded transcript does not show your request leading straight into that
block, for example when the request is older than the loaded history, both
lines describe the resumed run alone. A message you send after the handoff
starts a block of its own, with that run's own clock and closing line.

In the tool activity, a subagent's launch row records the launch itself, such
as **Launched Atlas**, using the label its launch gave it rather than its
instructions. Consecutive launches share one row. A later row reports how each
subagent ended: **Atlas finished**, **Atlas timed out**, **Atlas failed** or
**Atlas stopped**, placed when that result arrived. Stopping a subagent and
listing subagents read **Stopped** and **Listed subagents**. Selecting a name
opens that subagent in the **Subagents** panel; the rest of the row still
expands the call's details. The panel labels elapsed
work as **Duration** and shows **No subagents yet.** before any are listed. Collapsed activity counts subagents on
their own, such as **1 other operation · 3 subagents**. A launch that was
refused started no subagent and is counted with the other operations. While the
step in progress has no title of its own, the collapsed row keeps showing that
count. A launch that opens a
child session in its own right, such as one asked for with `visible`, is not a
subagent: its row and its place in that count stay those of an ordinary
operation.

The running count, the wait's count and name, and a launch row's state and link
come from the session's subagent list. Until the pane has loaded it, the working
indicator shows no count and a wait names no children; a launch
row whose subagent is not in the list shows its name alone. The pane does not
load that list when
[Swarm is turned off](/tools/swarm) with `tools.swarm: false`.

The running count and launch-row names lead to the **Subagents** panel only for subagents that
panel lists, including swarm workers, and only in a pane that has the panel. A
subagent on the ACP runtime is not in that list, so its name opens its session
instead, and a count that includes one is plain text. A pane without a side
panel of its own, such as the transcript the **Subagents** panel shows or a
session embedded in Home, opens the subagent's session as well. Names on a
handoff's waiting line link to the child's session instead, and with several
children **Waiting on 2 sessions** opens and closes its list.

当您的角色或会话策略阻止消息时，编写器将被禁用，并在您尝试发送之前显示原因。这包括沙箱要求、共享会话写入限制和只读操作员访问。当访问权限发生变化时，您现有的草稿将保持不变。

In an expanded optional question, focus the panel or an answer option and use its
displayed number shortcuts to select an answer. The displayed **Other** shortcut
focuses the free-form answer instead. These keys preserve any unrelated composer
draft. Other printable keys still type into the composer; editing an answer field,
collapsed questions, and disabled controls keep their existing keyboard behavior.

Saved split panes keep their conversation and arrangement. If an older saved pane
does not identify its agent, it shows **Choose a session** instead of opening
another agent's history. Select that pane, then choose **Home** or a session
in the sidebar. Home works even when you are already on its route; the other
panes stay unchanged.

当 macOS 应用程序在其本机侧边栏旁边嵌入单个对话时，聊天标题会填充窗口的标题栏行。在 macOS Web 体验和 macOS、Linux 和 Windows 上的 Tauri 桌面应用程序中，导航面板标题和内容标题共享 52 像素标题栏行，back/forward 位于对话标题之前，并在持久栏中进行搜索。折叠面板仅在栏杆旁边留下展开侧边栏，从而保留新会话和搜索；内容标题仍然以 back/forward. 开头拖动标题栏行的空白区域来移动窗口；它的按钮保持正常操作。

## Inline command trail

In the conversation menu, choose **View → Inline command trail (this browser)**
to show commands, file reads, and searches in the conversation as they run.
Each row keeps its status and a preview of its latest output; expand it
for tool details and more captured output. The preview shows at most three visual
rows, keeping the newest text visible when lines wrap. Truncated capture has its
own notice. Inline commands start compact even with Full
verbosity, and your manual expand or collapse choices take precedence. Finished
commands stay visible while the turn continues.
Turning the trail off restores ordinary disclosure defaults and keeps your manual choices.
Edits and other tools keep their existing views.
Compact previews keep the captured text's line structure, including JSON.
Expanded output retains its usual formatting.

For running Codex commands, the preview continues following recent stdout after
the 10,000-character capture limit. This live tail is bounded to 600 characters
and three visible rows. **View captured beginning** opens the retained prefix,
which can differ from the recent output shown in the live tail.
Completion and Stop retire the live tail. Completed output and saved history
keep their existing capture limits. If an interrupted command has no saved tool
result, its partial output may be unavailable after terminal reconciliation or
reload.

Completed OpenAI turns can fold their intermediate work into **Worked for…**.
Open that disclosure to inspect the trail again. Other models keep it inline. Channel sessions
and speech bubbles keep their existing completion behavior. The preference
persists in this browser for this Gateway; grouped activity remains the default.
Live Codex stdout is delivered to panes that enable the inline trail. Switching
it on during a running command recovers the latest bounded output, including
when the command has stopped producing new text. The default grouped view does
not subscribe to this live stdout stream. Channel verbosity stays independent.
If the inline trail cannot load, the conversation stays available in grouped
view and reports an error. Turn the option off and back on to retry.

## Slash-command feedback

Type `/` to open the command menu. `/steer` guides the agent’s current reply;
`/redirect` restarts the agent’s reply with a new message. `/clear` clears the
conversation. The `/help` result uses the heading **Available commands**.

While `/steer` or `/redirect` is in progress, the status reads **Steering…** or
**Redirecting…**. A finished action shows **Steered.** or **Redirected.**

Command failures explain what could not be done and what to try next. For example,
`/model` shows “Couldn’t load model details. Try again.” when model details cannot
be loaded, followed by the diagnostic in a separate paragraph.

## Command approvals

When a command needs your approval, the session shows **Command approval needed**.
Review the command and **Request details**, then choose **Allow once**, **Always allow**
when offered, or **Deny**. A standalone approval link shows **Admin approval** above
the request. You need approval access to record a decision; viewing a request does
not grant that access. If disconnected, reconnect before deciding.

## Desktop message input

Choose **Settings → Appearance → Chat → Send shortcut** to control how you submit
a message from the chat composer on Windows, macOS, or Linux:

| Send shortcut      | Submit a message                                | Add a line break     |
| ------------------ | ----------------------------------------------- | -------------------- |
| **Enter**          | Enter                                           | Shift+Enter          |
| **Cmd/Ctrl+Enter** | Cmd+Enter on macOS; Ctrl+Enter on Windows/Linux | Enter or Shift+Enter |

These shortcuts apply to an ordinary draft when no suggestion menu is handling
the key. If the agent is already working, submission follows the conversation's
follow-up mode. With **Enter** selected, Cmd/Ctrl+Enter can switch between queuing
and steering for that message; see [Stop and abort](/web/control-ui/chat#stop-and-abort).

When using a Chinese, Japanese, or Korean input method, Enter that confirms a
composition stays with the input method instead of sending the draft. For example,
type `zhongwen` with a Chinese Pinyin input method and confirm `中文`: the text
should remain in the composer. Finish composing, then use the configured send
shortcut or the send button to submit. Choose **Cmd/Ctrl+Enter** if you prefer
plain Enter to add a line after composition has finished.

## Mobile message input

On iPhone, iPad (including desktop mode), and Android, Return adds a line break;
use the **Send**, **Start**, **Ask**, or queued-edit save button to submit.
Keyboard modifiers do not submit either, including while suggestion menus are open.

**Settings → Appearance → Chat → Send shortcut** stays visible and synced on all
devices, but only controls desktop submission. Narrow windows and touchscreen
computers retain desktop shortcuts. Android browsers identifying as desktop Linux
also retain desktop behavior; touch and window size alone cannot distinguish them.

## Context breakdown

Open the context ring beside the composer's model picker to see current usage and
an estimated breakdown of messages and other context, workspace memory, tool schemas,
skills, and the remaining system prompt. The popover also shows latest-run tokens
and provider plan limits, or estimated cost for API-billed sessions. Select
**View context** to open one native Context panel. Open a category to inspect its entries below the fixed usage header. Only one
category opens at a time. Lists longer than 20 entries initially show eight;
**Show all** reveals the complete list and local search. The report loads only while its surface is visible;
**Refresh** reloads the saved report without starting an agent turn.

Contributor sizes use character-based token estimates from the last matching
run report, not the provider's tokenizer. Workspace memory and skills are
subtracted from the system prompt so they are not counted twice. **Messages &
other** is the estimated remainder, including context the report does not track
separately. Unverified injection sizes stay unknown rather than showing zero.
MCP tools remain grouped by source. The secondary **Tools loaded on use** section
shows potential schema sizes for catalog tools outside the direct tool surface,
not current usage; it does not add those sizes to the breakdown.

When a matching last-run prompt budget is available, the Context panel shows
remaining space and the reserve outside the budget. These are estimates, not a promise
of the exact auto-compaction point. **Compact** uses the existing
compaction command and appears only with the required permissions; it is
disabled while a run is active. Latest input/output token counts appear in the
same panel. Compaction preserves the composer draft.

## <a id="image-viewing"></a> 图片查看

上传和管理的聊天图像使用压缩的、有尺寸限制的预览，而不是下载原始照片进行显示。浏览器为签名图像 URL 选择适当的像素密度；经过身份验证的图像请求为视口选择有界的呈现。离屏图像会等待直至接近视口。当网关位于另一个源或其 HTTP 媒体路由不可用时，工件图像还会通过经过身份验证的 WebSocket 接收有限预览。失败的预览永远不会默默地退回到下载原始字节。

Tap an image to open the zoomable viewer. The existing preview stays visible
while a sharper, screen-sized rendition loads. If that request fails, **Retry**
loads it again without replacing the preview or opening another tab. Swiping to
a gallery image loads that selection, not the rest of the gallery in advance.
Hover over a managed image, or focus it with the keyboard, to reveal **Copy image**
and **Download image** inside its lower-right corner. Devices without hover keep
these controls visible. Selecting the image itself still opens the viewer.
**Download image** fetches the original only when selected. A failed preview can
still have an accessible original, so its action menu retains copy and download.
For an SVG attachment, the viewer saves the original SVG bytes and filename.
The download remains a file; it does not open the SVG as an active document.
When the Gateway confirms that the source is unavailable, the card omits these
file actions and keeps its applicable recovery action, such as **Retry**.
Third-party image URLs retain a secondary browser link because their servers
may allow image display but block cross-origin downloads; this is not a recovery
action for uploaded or managed previews.

## <a id="collaborator-drafts"></a> 协作者草稿

In a shared session, another person’s in-progress message stays visible when they pause typing. Draft previews update up to four times per second, keeping the latest text when input arrives faster. After 10 seconds without typing, its label changes from **is typing…** to **Draft** without removing the bubble or shifting the transcript. Typing again updates the same bubble. Sending, clearing the draft, leaving the composer, or leaving the session removes it. An idle preview fades out and smoothly closes its space during the final 300 milliseconds before its 30-second expiry, so an abandoned tab cannot leave it visible indefinitely. Typing again cancels the exit. With reduced motion enabled, the preview stays still and disappears at the same deadline without animation. Draft previews are temporary browser state, not saved messages; changing sessions or reconnecting clears them.

繁忙的会话使前两个人的预览气泡按到达顺序排列，包括他们单独的 **Draft** 生命周期。只有这两个之外的积极打字的人才会出现在溢出行中：其有限堆栈最多显示五个头像和一个句子。自然地命名一个、两个或三个活跃的溢出协作者；四到五个使用前两个名字和其他名字。如果活跃溢出人数超过 5 人，则句子变为 **几个人正在打字…**。停止、暂停、发送或离开会立即将人员从该行中删除；当没有人在那里保持活动状态时，即使前两个预览气泡保留草稿，该行也会消失。长名字仍然是句子的明显一部分，带有响应式省略号和完整的可访问名称；放大的文字可以换行。该小组保留两行文本。它的第一个头像与预览头像对齐，并且句子遵循实际堆栈宽度，但有一个小间隙。主动打字文本使用微妙的共享闪光；预览 **Draft** 标签、减少的运动和强制颜色保留了清晰的静态文本。编辑或暂停不会对两个预览槽重新排序；仅当其人员发送、离开、清除或过期时，槽位才会打开。

## <a id="reactions"></a> 反应

将鼠标悬停在已保存的提示或助理回复上，然后选择消息操作旁边的 **添加反应**，或现有反应行末尾的 **+** 芯片。快速调色板提供 **👍**、**❤️**、**🎉**、**👀**、 **🚀**，和**😂**；您已放置的表情符号显示已按下，再次选择它会将其删除。箭头键在调色板中移动，Esc 键将其关闭。

对于任何其他表情符号，请选择 **…**。输入或粘贴一个表情符号，或者在 macOS 上使用 **⌃⌘Space** 或 **Win+.** 在 Windows 上打开系统表情符号选择器：完整的表情符号一落地就会应用，因此系统选择器不需要额外的按键。任何不是单一表情符号的内容都会保留在字段中并带有提示。空白字段中的退格键返回到调色板。

反应片直接出现在每条消息下方，并带有计数，并在计数变化时以动画形式显示。将鼠标悬停在一个筹码上，看看谁做出了反应，您首先列出。选择一个芯片来添加您的反应，或再次选择一个按下的芯片来删除您的反应。观众可以阅读筹码；添加或切换需要在该会话中发送或建议的权限。请参阅 [ 多用户反应 ](/concepts/multi-user#reactions) 了解代理和通道行为。

## <a id="session-rail-and-side-chat"></a> 会话导轨和侧聊

While you watch a running session, the Gateway shows the model's latest safe preamble immediately as the session headline. When a utility model is available, it can replace that headline with a richer compact status digest after enough activity accumulates. Open **Side chat** from **Panels** to ask about that session. Side chat uses the shared panel layout on desktop and the shared sheet on mobile.

Side chat answers questions about the selected session and its project without entering or interrupting the main agent run. On the first question, the Gateway lazily loads a bounded visible snapshot of the selected session before starting the utility model. If history is temporarily unavailable, the question stays visible with **Retry** instead of being treated as an empty session. Side chat uses read-only access to the target session's history/search and agent workspace. Each person has their own Side chat thread for a session: other people viewing the same session cannot see your questions or answers, and clearing your thread does not affect theirs. Connections without a personal identity, such as those using a shared Gateway token, act as one person and share one thread. Your bounded thread is held in Gateway memory, is restored when you switch sessions in the Control UI, and is cleared when you close its desktop side-panel tab, use **Clear side chat** in the main panel or on mobile, restart the Gateway, or reach idle expiry. Resetting or deleting the session clears every person's thread. It never enters `chat.history`, and private reference context is not stored as operator dialogue. Open it with Shift-Command-S on Apple platforms or Ctrl-Shift-S elsewhere, or type `/btw` or `/side` in the main Control UI composer and press Enter to open Side chat and focus its question box. Selecting `/btw` from the slash menu does the same. Add a question after either command to send it to Side chat; focus moves to its question box when the request finishes. Other clients keep their existing BTW behavior.

When the selected session's primary model runs on a CLI runtime such as `claude-cli`, no utility model is set explicitly, and direct provider authentication is unavailable, Side chat answers through that same CLI runtime. Subscription-only installs need no provider API key. On that route each answer is a tool-free, one-shot side question that uses the bounded session snapshot and observer notes instead of the read-only session tools, and image questions are not supported. Installs with working direct provider authentication keep the direct route, including read-only tools and image support.

恢复侧聊天线程会检查当前会话可见性，而无需等待不相关的会话写入。打开侧聊、重新打开其面板或选择其选项卡会聚焦问题框。如果您在侧聊天加载或回答时聚焦另一个输入或继续键入，则新的输入将保持焦点。

Confirming text with an input method does not send the Side chat question. Finish composition, then use the Ask button (or your configured send shortcut on desktop).

Editing a Side chat draft does not interrupt loading its earlier answers. On desktop, closing the Side chat tab waits for the Gateway to confirm the reset; a failed reset leaves the tab and its content open. Hiding the panel or switching tabs preserves the thread and draft. When Side chat occupies the main panel, or on mobile, **Clear side chat** remains available. It removes the earlier content after the Gateway confirms it; drafts, images, and questions added after the click remain.

After a minute, Side chat shows **Still waiting for an answer** instead of cutting off a running answer. The runner detects stalled model requests, and each question has a five-minute upper limit. **Stop side chat answer** stops just that question, without clearing earlier answers, your next draft, or the main session. A stopped or timed-out question offers **Retry** after cleanup; a late answer is not added to the thread.

Side chat returns complete answers, including lists of links, within the thread’s 48 KiB text budget. If a single exchange exceeds that budget, the answer ends at a word boundary with an explicit notice instead of a broken link.

Control UI 保留最新的 24 个侧面聊天回合，包括失败的问题。发送后续消息可以使之前的失败保持有序； **Retry** 重新发送该问题。失败的问题通过重新连接保留在当前窗格中，但在页面重新加载时不会保留。

The question box wraps and grows like the main composer. On desktop, Enter (or your configured send shortcut) asks the question, and Shift+Enter adds a line. On mobile, Return adds a line and the Ask button sends. Its toolbar matches the main composer where the control applies to a read-only question: **+** attaches images, `:shortcode:` suggests emoji, the microphone dictates, and the model and effort pickers choose the model, reasoning level, and speed for Side chat's own answers. **Default** uses the agent's utility setting and its fallbacks. In Auto, Side chat follows the selected session's provider, but does not borrow the session owner's account pin. A chosen model answers alone, must be allowed for the agent and your operator role, and never changes the main session's model. Side chat choices apply to that agent's sessions for as long as the page stays open. Slash commands, permissions, and Talk stay in the main composer. Highlighting text in a chat message offers **Ask in side chat**. Add an optional comment in the selection editor, then save it to stage an editable comment in Side chat. The question box and main composer stay unchanged. You can send the saved selection and comment on their own, or add a question. The full selection and comment accompany that question as bounded, temporary context. After the answer, the restored thread keeps the question text, but not the attached context. Reselect the passage for a later question.

If the selection alone exceeds the context limit, the editor stays open so you can shorten the selection. An existing draft stays intact. If a comment or the combined selections exceed the limit, the editor stays open so you can shorten the comment or adjust the pending selections.

Drop an image onto Side chat or paste one into its question box. You can send it
with a written question or on its own. Side chat accepts image attachments, not
other file types; its previews never add attachments to the main composer.
Image questions require an image-capable Side chat model. A text-only
model produces a visible error instead of answering without the image; choose
an image-capable model in Side chat's model picker (or utility model) before
retrying.
Images are available only for the current question and are not retained in the
restored text thread. Reattach an image when asking a later question about it.
A failed question keeps its image for **Retry** while the current pane is retained;
reloading the page discards that failed input.

Double-click selections stay inside the message where they started, including
when you drag on the second click. Ordinary drag selection and Select All can
still span multiple messages.

突出显示文本并选择 **添加到聊天** 以向主要作曲家附加评论。可选的注释字段从一行开始，增长到五行，然后在内部滚动。确认或回车保存； Shift+Enter 添加一行。保存会保留现有草稿并且不会发送消息。

**Ask in side chat** asks about the passage in Side chat. While the Home agent
sidebar is open alongside another chat, that action becomes **Add to Home
agent**. Choosing it attaches the passage to Home's work context and focuses
the Home composer. Closing the sidebar or switching to **Ask OpenClaw**
restores **Ask in side chat**. **New session**
opens the new-session launcher with the passage attached as a
comment; starting the session sends it as a quote ahead of your prompt,
followed by a link to the session it came from. The launcher's comment preview can delete the passage but not edit it, and your
current chat draft is left unchanged.

保存后，所选段落旁边会留下一个小的、填充的注释标记。单击该标记或评论计数悬停预览中的铅笔，以重新打开其旁边的同一编辑器。 **Save** 或 Enter 保存更改； **Cancel** 或 Escape 放弃编辑；垃圾按钮会删除评论。将鼠标悬停、键盘焦点或单击作曲家的评论计数即可打开其预览。删除一条评论会使剩余的列表保持打开状态；退出、在外部单击或将指针移开可将其关闭。计数的 **删除所有评论** 操作可一键清除待处理评论，并将焦点返回给作曲家，而不显示通知。已清除的评论无法撤消。清晰的操作出现在悬停或键盘焦点上，并在触摸时保持可见。清除待处理评论会保留普通附件、消息草稿和对话中已发送的评论。归档另一个拆分窗格会保留当前评论编辑器和键盘焦点。保存的注释及其源标记遵循作曲家现有的草稿和队列恢复行为。当您发送时，每条评论都会作为文本文件附加，其中包含选择、评论和源消息参考；其草稿标记已被删除。将鼠标悬停、键盘焦点或点击已发送的评论计数，即可在紧凑的可滚动预览中阅读其选择和评论。已发送的评论保持只读状态。按 Esc 键或点击预览外部以将其关闭。

该标题拥有该运行的侧边栏副标题，而不是依赖启发式的实时活动。它会与官方 iOS 和 Android 会话列表共享。最终完成或失败的摘要在会话未读期间仍会可见，之后该行会恢复为其正常的工作副标题。

Session observation is enabled by default. Safe preamble headlines do not require a utility model. In Auto, richer assessments and terminal summaries use the observed session's provider and account, subject to the session owner's model policy. In **Settings > Appearance > Sidebar**, you can turn observation off gateway-wide, inspect the resolved small model and its provenance, or choose automatic routing, disable utility tasks, or select an explicit `agents.defaults.utilityModel`. The equivalent config controls are `gateway.controlUi.sessionObserver: false` and `agents.defaults.utilityModel: ""`.

## <a id="session-links-in-messages"></a> 消息中的会话链接

Session links in messages open inside the Control UI. This includes `agent:` keys,
root-relative chat URLs, and URLs on the current origin or the Gateway's public origin
when its applied configuration is loaded. Links show the session's title, and hovering
one shows its session card. Session URLs that are not in the loaded sidebar are
resolved through the Gateway, including shortened IDs, using the same access rules as
opening them. Missing, inaccessible, or ambiguous references stay plain navigable links
without a card; links to other origins keep normal browser behavior.
Forwarded-message and “update from” links retain their last resolved title with
the cached transcript, so reconnecting does not briefly replace it with a session key.
Document-relative hrefs are never session links; file references such as
`src/utils/foo.ts` and `qa-café/index.md` retain workspace file handling, including
Unicode names and percent-encoded Markdown link destinations. Explicit Markdown
file links also support spaces, emoji, and punctuation in filenames; for example,
`[Read notes](notes/caf%C3%A9%20note.md)` opens the workspace file. Bare CSV
filenames in authored links, such as `[Read inventory](inventory.csv)`, and code
spans also open the file preview. Plain-text and inline-code file detection stays
conservative to avoid turning prose into links. Unprefixed paths such as
`src/index.ts` require a recognized file extension, so repository names such as
`openclaw/openclaw.ai` remain text. For uncommon file extensions, use an explicit
path such as `./assets/logo.ai` or an authored Markdown link.

In a workspace Markdown file's **Preview**, authored relative file links resolve
from the document's folder. For example, a report in `reports/review.md` can open
`[Evidence](evidence/log.md#details)` as `reports/evidence/log.md` in Files.
This also works for extensionless files such as `../LICENSE` and in
repository-backed workspaces that do not expose a Gateway filesystem path.
Files that exceed the inline preview limit retain their metadata and download action.
The link opens the file without selecting a Markdown heading. Fragment-only links, external URLs, and
conversation links retain their existing behavior. File access still uses the
source session's current permissions. If the document's workspace has changed,
reopen the document before following its links; retained unsaved drafts stay intact.

转发的消息中的文件链接针对发送会话的工作区打开，包括折叠的更新组内的链接和消息详细信息。他们的文件名选项卡保留在当前聊天窗格中。会话根外部的文件遵循该会话的文件工具读取边界，并且还需要权限才能在该会话中启动轮次。这些根外预览是只读的。

In Chat and New session, the model picker reopens on **Favorites** if that was the last tab you chose and it is still available, even if your current model is not starred. Otherwise, the picker opens on the current model’s provider. Closing the picker clears the search text without resetting which provider lists you expanded.

Provider lists with fewer than ten choices show every option, including models outside the recommendations. Larger lists without recommendations initially show up to nine choices, keeping the current model and **Default** first when available. Choose **All models** to browse the rest, or search the complete catalog directly.

In Chat, New session, and the command palette composer, an exact model name, ID, or `provider/model` reference beats a partial match. When the text matches equally well, selectable favorites come first, followed by selectable catalog recommendations. A dated snapshot follows ordinary matches when its provider also offers the undated ID. Other ties keep the existing catalog order.

On desktop, hover a model row to reveal its favorite star in the trailing column. On the selected row, the star replaces the check while hovered. Arrow-key navigation does not reveal stars. Favorites become available in the provider rail immediately, without closing the picker; model order within each provider stays stable until reopening. Removing the last favorite removes **Favorites** and returns to the selected model’s provider without changing the model. To reorder models in **Favorites**, drag a model row, or focus the row and press **Alt+Up Arrow** or **Alt+Down Arrow**. The new order is saved with your favorites for that agent.

Drag provider icons to reorder the rail, or focus an icon and press **Alt+Arrow**. The order is saved in this browser and survives reloading. While the picker is open and search is not focused, **/** focuses search and **1–9** selects the corresponding available option. The number labels stay hidden; context-window values remain visible.

在模型搜索中使用输入法编写文本时，Enter、Escape 和箭头键保留在输入法中。在合成完成之前，他们不会选择模型、清除搜索或移动突出显示的模型。打开工具提示也会将 Escape 留给输入法。

当身份验证状态可用时，聊天模型选择器中的每个提供商标题都会显示该提供商的登录方式：API 密钥（或明确选择的 API-key 帐户）的 **API**、具有一项订阅的提供商的计划名称，以及**订阅** 对于具有多个的提供商。对于多个订阅，标题会在网关提供时添加明确选择的帐户的电子邮件，并且 **Account** 行显示每个帐户的电子邮件；自动选择不显示帐户身份。将鼠标悬停在截断的标题上即可阅读全文。

## <a id="suggested-tasks"></a> 建议的任务

Discuss follow-up work in Chat, then use **New session** when you want to start a
separate conversation. The Control UI does not display agent-generated task cards.
The TUI supports task suggestions separately.

## Mobile composer

Only phone-sized layouts collapse an empty, unfocused composer to one line.
Wider windows keep the editor and its controls expanded, even when navigation
uses a drawer. Clicking or focusing the compact composer expands it; on phones,
tapping also opens the keyboard in the same gesture. The expanded editor keeps
your draft and selection while you use its controls, and stays open when you
leave a typed draft.

## <a id="composer-predictions"></a> 作曲家预测

Enable **Settings → Labs → Composer predictions** to try optional next-message
suggestions. The experiment is off by default. After a reply finishes in the
active conversation, OpenClaw can make one additional model request and show a
possible follow-up as muted text in an empty composer. The suggestion is written
as your reply: when the assistant asks a question or offers options, it answers
with the recommended choice. It may show no suggestion, for example while the
assistant is still working or after an error.
It does not predict on every keystroke. Each active browser tab can make its own
prediction request. Read-only, imported, and incognito conversations do not show
predictions.

The small **Tab to complete** badge follows the suggestion without wrapping within the badge.
Press **Tab** to copy the suggestion into your draft.
This never sends it: you can edit or undo it before sending normally. **Escape**
or typing your own message dismisses it. Suggestions are
not saved as messages or collaborator drafts until you accept them. Switching
conversations, hiding the page, or starting another turn discards pending results.

Labs 模型选择器提供：

- **实用模型**（默认）：使用代理配置的实用模型。快速、廉价的模型通常最适合这项简短的可选任务。
- **Session model**: use the model selected for this session.
- **默认模型**：使用代理配置的默认模型，忽略对话的模型覆盖。

Predictions use your recent messages in the current conversation (up to 16) and
the assistant's final reply, in an isolated, tool-free request with low
reasoning. Tool calls, tool results and the assistant's progress updates are
skipped, and long messages keep their endings. They cannot run tools, retrieve memory, or send messages. An
unavailable selected model skips the suggestion rather than silently switching
to another model. Enabling the experiment can add model usage and cost; existing
model configuration, provider credentials, and session access rules still apply.

## <a id="composer-capability-menu"></a> Composer 能力菜单

Select **+** beside the chat composer to open attachments and session capabilities in one menu. Available attachment choices appear first, above the session capability controls:

- **技能** 可为此会话启用或禁用单个技能。
- **Plugins** enables or disables configured MCP servers for this session.
- **网页搜索** 可为此会话启用或禁用托管网页搜索，以及原生 OpenAI 和 Codex 搜索。
- **Plugins → Manage plugins** opens the Plugins page.

These controls are sparse session overrides, like the model and thinking settings in the chat header. A capability with no override inherits the current agent or global configuration, and OpenClaw applies the resolved values when the next run materializes its tools and skills. When overrides are set, open **+** and select **Reset** at the bottom of the menu to clear all capability overrides for this session and return to inherited settings.

When `tools.web.search.enabled` is `false`, **Web search** stays off in Chat and New session. The disabled control explains the global setting. If a session has an older enable override, selecting the control clears that override while search stays off. An explicit session disable remains saved.

Choose **Media** in Chat or New session to select existing images and videos together where the browser supports mixed selection. On iPhone and iPad Safari, choose the single **Add attachment…** row instead; Safari’s native source menu offers library, camera, and file access. Image-only composers keep their image-only picker and reject video attachments. Selecting media stages it in the draft; it does not send the message.

Camera and general-file behavior are unchanged: Android Chrome, Edge, Firefox, and Samsung Internet send **Camera** straight to the device capture input, without opening a web-camera preview first. Desktop browsers keep the preview, capture, and retake flow. iPhone and iPad Safari use their native source menu without a duplicate **Media** choice. Embedded native hosts keep their existing capture behavior. Canceling capture leaves the message draft unchanged.

Video files selected in Chat or New session show a small local frame preview with a play badge beside the filename. The slot keeps its size while loading. If the browser cannot decode the video promptly, the play icon remains. Removing the attachment releases its preview; generating the preview does not upload the video.

当选定的视频超出附件限制或剩余批次预算时，选择 **压缩以适合** 以在设备上准备较小的副本。压缩仅在您选择后才开始；已经适合的普通文件和视频保持不变。编码器按需加载并在后台工作程序中运行，在您继续输入时显示每个文件的进度。删除要取消的文件。在准备完成并发送消息之前，不会上传任何内容。

Compression re-encodes a copy, targets the displayed orientation, and limits the
longest edge to 1920 pixels and frame rate to 30 fps. The original file is never
changed. The final bytes must fit the advertised per-file and batch limits. A
compression failure keeps the card with **Retry compression**; removing it cancels
preparation. Retrying does not add codec support. Trim the video, choose a smaller
file, or try another browser if preparation still fails. See
[Video preparation compatibility](/web/control-ui/chat#video-preparation-compatibility) for output
formats, evidence, and remaining gaps.

In **Plugins**, administrators can select **Add MCP server** and choose a scope. **This session** saves the server definition globally but disabled by default, then enables it only for the current session. **Everywhere** saves the definition enabled globally. Transport, authentication, and other server-definition fields are always global. Session policy can override server enablement and deny individual tools.

Select an MCP server's row to expand its tools inline; its switch enables or disables the server. Toggle individual tools in the expanded list once a run has discovered them. Before that, the list explains why it is empty rather than reporting zero tools: a newly added server has not connected yet, a connected server has not finished listing its tools, or the runtime catalog predates a config change. Sessions that run on the Codex harness keep their MCP connections inside Codex, so their tools do not appear here.

If a server's tools are already expanded, the list refreshes when the current session's run finishes; you do not need to collapse and expand it to see newly discovered tools.

Capability toggles stay disabled until the Gateway, session, and runtime config are loaded, and read-only operators cannot change them. If your account cannot read plugin configuration, **Plugins** explains that its settings are unavailable instead of showing an empty server list. Adding a server requires administrator access. See [Connect MCP servers](/tools/mcp) for the Settings, CLI, and config paths.

Switching capability views focuses the first menu item after the new view renders, while preserving any newer focus choice you make.

## Video preparation compatibility

**Compress to fit** is local, pre-upload preparation in the Control UI's Chat
and New session composers. It is separate from the Gateway's post-upload
[playback renditions](/nodes/media-playback#lazy-playback-renditions). A playable
original, a visible thumbnail, or successful Gateway playback does not prove
that this browser can compress the recording. Native composers need their own
transport and lifecycle proof; a shared worker or embedded WKWebView result is
not native-app qualification.

### Output and input boundaries

The worker prefers MP4 when its H.264 and, for inputs with audio, AAC encoder
checks succeed. Otherwise it checks VP9 and Opus for WebM. These are candidate
paths, not a browser support table:

| Output | Video | Audio, when present | MIME         | Extension |
| ------ | ----- | ------------------- | ------------ | --------- |
| MP4    | H.264 | AAC                 | `video/mp4`  | `.mp4`    |
| WebM   | VP9   | Opus                | `video/webm` | `.webm`   |

Source AAC may be transcoded to Opus on the WebM path. Neither path is lossless
by default. Usable audio does not establish APAC or spatial-audio preservation;
HDR/color preservation also needs separate evidence.

A container such as MOV can hold several different tracks. Container recognition
alone does not establish decoder availability. At the baseline below, the worker
requires exactly one video track, a finite positive duration, available output
encoders, and a valid conversion with **no discarded tracks**. A decodable video
and AAC track can therefore still be refused if another track is unsupported.
Do not classify every MOV, HEVC recording, or Apple device as unsupported from
that refusal. See [Mediabunny's format/codec guide](https://mediabunny.dev/guide/supported-formats-and-codecs)
for the distinction between containers, codecs, and browser capabilities.

### Evidence baseline

Source inspected at OpenClaw
[`068f9a75733f9f55b8393077729550f3b87d99a3`](https://github.com/openclaw/openclaw/commit/068f9a75733f9f55b8393077729550f3b87d99a3),
with UI Mediabunny **1.61.4**:

- The [worker](https://github.com/openclaw/openclaw/blob/068f9a75733f9f55b8393077729550f3b87d99a3/ui/src/pages/chat/components/chat-attachment-video.worker.ts)
  selects the output paths above and rejects discarded tracks. This is source
  inspection, not a physical-device or current-candidate conversion run.
- The [existing browser test](https://github.com/openclaw/openclaw/blob/068f9a75733f9f55b8393077729550f3b87d99a3/ui/src/e2e/chat-video-compression.e2e.test.ts)
  uses a repository MP4 fixture with 256 KiB of padding and a 128 KiB test budget. It
  exercises real preparation, bounded nonempty output, playback dimensions and
  duration, draft/IME behavior, retry, and cancellation through a mock Gateway.
  Playback is **muted**. It does not establish audible audio, A/V synchronization,
  physical Apple behavior, or a particular output codec merely by accepting
  either extension. Controlled missing-encoder coverage is not a browser
  capability measurement. These tests were inspected, not rerun for this baseline.
- [#172844](https://github.com/openclaw/openclaw/pull/172844) reports a
  3,091,704-byte input converted to 752,337 bytes under a 1 MiB budget with
  VP9/Opus, and a rotated case producing 540 × 960 output. Its final head is
  `8d14e2b5e47fe89a50b5c5304c857f89753f8ca1`, with Mediabunny **1.61.0**.
  The report does not bind those earlier size/rotation measurements to an exact
  run revision. These are author-reported historical results, not independently
  executed qualification here. Exact recording/processing versions, fixture provenance,
  and listening/sync evidence are incomplete; do not transfer them to current main.
- The H.264/AAC/additional-APAC rejection reported in
  [#180550](https://github.com/openclaw/openclaw/issues/180550) used a beta.3-based
  backport and Mediabunny **1.61.0** in isolated Chromium. Its exact candidate
  revision was not supplied there. It is a reported **REFUSAL**, not a current-main
  APAC reproduction, physical-Apple run, or successful compatible copy.

### Qualification outcomes

Use these outcomes separately for each executed input/surface pair:

| Outcome                   | Meaning                                                                          |
| ------------------------- | -------------------------------------------------------------------------------- |
| PASS-THROUGH              | Input bytes are unchanged; not compression proof.                                |
| SUCCESSFUL CONVERSION     | Encoding occurred and the agreed checks passed.                                  |
| DISCLOSED-LOSS CONVERSION | Encoding and checks passed after accepted, specific loss disclosure and consent. |
| REFUSAL                   | Preparation actually rejected the input; not compatibility success.              |
| UNTESTED                  | No qualifying execution exists. Unknown is not unsupported.                      |
| BLOCKED                   | A named prerequisite is missing; record it and the next owner/action.            |

### Proposed successful-conversion minimum

The following is a **proposal for agreement**, not an accepted support promise
or completed matrix. No operator/device booking or WKWebView-host access is
confirmed in this baseline. Input descriptions are targets, not probed track
facts. Every row still needs the evidence record below; actual versions,
capabilities, budgets, sizes, and outputs are unmeasured. A pass-through or refusal
cannot satisfy a row once successful conversion is agreed as required.

| ID  | Recording target → processing surface                                                            | Current outcome and missing prerequisite                                                                  |
| --- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| C1  | iPhone H.264/AAC portrait and HEVC/AAC SDR landscape camera inputs → physical iPhone Safari      | BLOCKED: consenting device operator and fixtures.                                                         |
| C2  | Audible iPad screen recording, with orientation coverage → physical iPad Safari                  | BLOCKED: consenting device operator and fixture.                                                          |
| C3  | Apple H.264 and HEVC camera/screen fixtures → macOS Safari                                       | BLOCKED: macOS/browser operator and fixtures.                                                             |
| C4  | Identified fixture → existing macOS WKWebView host's actual Control UI preparation path          | BLOCKED: identify host, access owner, operator, and fixture.                                              |
| C5  | Apple camera fixture → Windows Chrome                                                            | BLOCKED: Windows/browser operator and fixture.                                                            |
| C6  | Apple screen-recording fixture → Windows Edge                                                    | BLOCKED: Windows/browser operator and fixture.                                                            |
| O1  | Actual MP4/H.264/AAC output in a capable browser; may reuse C1–C6                                | UNTESTED: verify capabilities and execute with audible content.                                           |
| O2  | Actual WebM/VP9/Opus output, including AAC-source audio, in a capable browser                    | UNTESTED: verify capabilities and execute; existing Linux Chromium infrastructure is only a candidate.    |
| M1  | Genuine redistributable AAC/APAC input → physical Apple Safari and a qualified WebM-path browser | BLOCKED: mixed-track policy, fixture, and operators; only if that policy is accepted.                     |
| H1  | Apple HEVC/HDR → physical Apple Safari and macOS Safari                                          | BLOCKED: HDR fixture/operators and preservation proof or separate acceptance of disclosed SDR conversion. |

This is not an exhaustive cross-product. Android, other desktop, VP8/VP9/Opus,
and native-client qualification remain subsequent umbrella slices, not erased
requirements. Proposed ownership: Vitor or a maintainer nominates consenting
physical-device/browser operators; device/access owners approve hands-on tests.
The preparation
implementation owner prepares the device runbook and reconciles conversion
evidence. A documented remote-test route is not an allocated environment.

### Evidence record and runbook

For **each row**, retain one record with:

- Recording device/model and recording OS/version, or synthetic/public provenance
  and redistribution license; camera versus screen recording.
- Actual input container and all video/audio tracks, including AAC/APAC where
  present; orientation/rotation, aspect ratio, and SDR/HDR facts.
- Separate processing OS, browser/app version, and surface; exact OpenClaw,
  dependency, and candidate revisions; measured decoder/encoder availability.
- Applicable budget and input/output byte counts; actual output container, codecs,
  MIME, and extension. Do not fill these from the requested encoder alone.
- Exercised boundary, outcome, public-safe evidence link and fixture hash,
  remaining limitation, operator/access owner, and next action. Label evidence
  author-reported, independently inspected, or actually executed. Unavailable
  fields stay unknown with a reason, not an inferred pass.

Use an over-budget recording or the existing controlled test budget. Never raise
production upload limits to obtain a pass. Padding can exercise admission, but
does not establish realistic audible content or prove that encoding occurred.

1. Confirm nonempty output within the applicable budget, unchanged admission
   safeguards, and the actual container/codecs/MIME/extension.
2. Play the copy on the named target. Listen **unmuted** to known expected content;
   automated audio checks support, but do not replace, listening. Use beginning
   and end synchronization markers. Proposed tolerances are at most **100 ms**
   A/V offset/drift and **250 ms** duration difference; record acceptance or a
   justified fixture-specific tolerance before declaring success.
3. Check duration, upright orientation, aspect ratio, no unintended crop, and
   explicit HDR/color/spatial findings. Keep the original bytes unchanged and
   recoverable; usable stereo audio does not prove spatial preservation.
4. Exercise cancellation, removal, retry, failed preparation, draft/session
   replacement, and the ready-result lifecycle. Preserve text/other attachments
   and prevent a removed or stale result from being sent.

Synthetic unknown-codec tracks are not genuine APAC reproduction. Publish only
redistributable fixtures and safe hashes/evidence. Do not publish credentials or
private originals, recordings, paths, configuration, conversations, screenshots,
or runtime logs. Keep the checkpoint's source/candidate revisions, evidence
provenance, proposed/accepted decisions, row outcomes, gaps, owners/access, and
next action current.

### Outstanding compatibility decisions

[#180550](https://github.com/openclaw/openclaw/issues/180550) still needs an agreed
mixed-track policy and qualification matrix. Diagnostics and this documentation
do not make rejected recordings convertible. If maintainers reject an AAC/APAC
compatible-copy fallback, record that decision and the unresolved compatibility
gap. All-track preservation through supported capabilities, dependency support,
or another accepted remedy still require investigation. Missing hardware or a
fixture does not make that outcome optional. A real platform limitation leaves
a failed/blocked cell and an outstanding support/scope decision, not a pass.

The [compression foundation](https://github.com/openclaw/openclaw/pull/172844),
[card/progress/retry flow](https://github.com/openclaw/openclaw/pull/179007),
[named-error proposal](https://github.com/openclaw/openclaw/pull/180319),
[picker discovery](https://github.com/openclaw/openclaw/issues/180298), and
[M4V playback policy](https://github.com/openclaw/openclaw/pull/172163) have distinct
owners. The closed [cross-client playback foundation](https://github.com/openclaw/openclaw/issues/115590)
does not qualify pre-upload conversion. Initial diagnostic, compatible-copy, and
documentation PRs only advance the umbrella. Completion requires the agreed
compatibility outcomes and successful-conversion cells, or an explicit maintainer
scope change; implementation gaps, hardware gaps, and optional follow-ups remain
separate.

## <a id="emoji-shortcodes"></a> Emoji 短代码

In Chat and New session, type a colon followed by an emoji name, such as
`:smi`, to see a compact list above the shortcode. The list sizes to its matches
and stays inside the viewport. Use the up and down arrows
to choose a match, then press Enter or Tab to insert it. You can also click a
match. Escape dismisses the suggestions without changing your draft. Selecting
an emoji does not send the message.

输入可识别的完整短代码（例如 `:smile:`），会将其 Unicode 表情符号直接插入到您的草稿中。代码跨度和代码块、URL、转义短代码和未知名称保持原义。现有消息不会被重写。您仍然可以粘贴表情符号或使用操作系统的表情符号键盘；作曲家中没有单独的表情符号选择器。

## <a id="json-in-chat"></a> JSON 聊天中

Completed JSON objects and arrays in assistant messages and code fences share a
**Tree** view with expandable nested values and a **Raw** view of the original
source. **Copy** copies the source in either view, preserving duplicate keys,
large numbers, and escape sequences. Raw keeps the usual long-code preview,
reveal control, and word wrapping. Chat find matches both the original source
and key/value pairs as shown in Tree, such as `"status": "ready"`.

Unfinished streaming fences, invalid JSON, and JSON beyond the tree rendering
budget stay readable as source. User-message fences remain plain code that wraps
long lines; when a line wraps, a toggle in the block's corner switches to
horizontal scrolling and back. Passive previews have no interactive controls.

## <a id="chat-behavior"></a> 聊天行为

Active-run progress stays in the transcript rather than repeating a **Working…**
row inside the composer. The composer keeps its **Stop** control and
screen-reader run announcements; subagent-wait details remain above it.

即使在发送、准备或流式传输回复时，模型选择器也会显示您选择的首选项。您可以更改模型和推理工作，而无需中断该回复。成功保存的选择适用于尚未开始的普通排队消息；显式的每条消息覆盖保持其现有的优先级。当前回合保留其执行设置，并且其记录的模型（包括任何后备）不会替换选择器标签。

在模型更改期间，模型和工作量控件会等待新模型支持的设置。在主动回复期间，快速模式和上下文窗口更改仍然不可用。只读、断开连接和不可用后端保护仍然适用。发送时不会重新加载缓存的模型目录；目录加载和刷新反馈保留在选择器中。

New session shows the agent's known default model while the model catalog loads.
Model choices are cached in memory for the current connection, agent, session,
and account, so reopening a picker or returning to a draft can show them
immediately. Catalog and account changes invalidate these copies; reconnecting
loads current choices again. Reopening a picker after a reported cooldown expires
checks readiness again. A catalog refresh keeps existing controls visible,
and the Gateway still validates the model and account when starting a run.
Native session activity reuses the same choices until its model or account binding changes.
Repeated changes while a model lookup is pending are collected into one
follow-up lookup for the latest choices.

加载聊天历史记录不会禁用模型选择器。在 **设置 > 模型** 中，一旦模型行已知，主模型选择器就会打开；选择新的默认值仍然等待配置准备就绪和突变访问。

目录刷新会更新打开对话的模型和上下文事实，而无需重新加载不相关的会话列表。共享会话存储将生命周期行快照应用于本地现有的活动成员。成员资格或配置更改以及没有行快照的事件通过其定速事件调度程序刷新受影响的列表。

技能选择或会话设置更改后，聊天会刷新其可用命令。重复的更改在每个对话和连接中共享一个挂起的刷新；如果读取已在运行，则后续读取将获取最新更改。较旧的结果无法替换当前的命令列表。

If a New session model lookup does not finish within 30 seconds, the controls
show **Models unavailable**. Open the model picker to retry; your draft stays
in place. A retry waits for the earlier lookup to finish before starting more
work, and its 30-second deadline includes that wait. Reconnecting clears pending
lookups from the previous connection.

当您打开现有会话时，对话会在支持面板和拉取请求详细信息加载之前出现。一旦其身份被解析，您就可以开始输入，而转录本仍然显示其加载骨架。当对话出现时，同一个作曲家会保留您的草稿和焦点。您可以在历史记录加载时发送普通消息和附件：消息立即进入发件箱，让作曲家为您的下一个草稿做好准备。在自动继续传送之前，打开的聊天会确认其当前会话和对话分支。切换聊天可以使排队的消息与其原始对话相关联。如果历史记录加载失败，在您解决历史记录错误时，排队的消息将保持可用。目标和其他斜杠命令等待历史记录； `/stop` 和 `/approve` 仍然可用。初始任务进度读取只保留其卡槽；文字记录和作曲家仍然可用。

当您打开一个简短的聊天链接时，在当前连接期间准备的身份可以使作曲家更快准备好。原始链接将保持不变，直到会话查找确认相同的对话及其当前标题。

只有在可见的文字记录准备好后，将鼠标悬停或聚焦在其导航条目上时，其他对话才会变得温暖。简单的连接不会获取未打开的对话。

Background refreshes for saved sidebar filters, groups, automation status, and the
Inbox wait until the conversation appears. The progress card refreshes after
the transcript paints. Changing a filter or opening a
group-targeted New session remains immediate.

Panes share outbox recovery for the same conversation. Activity in another
conversation does not restart that recovery; reconnecting checks every saved outbox.
Messages refused while an agent prepares after a Gateway restart stay queued and
retry automatically, including after the five-minute request deadline. Retries
keep the original conversation and message identity. Remove the queued message
to cancel delivery.
Memory-only messages retained after a storage failure share that conversation queue
and remain available when you leave and reopen the conversation in the same tab.
They also hold automatic update reloads until sent, saved, or discarded. If Refresh
is blocked, choose **Review pending input** to copy its text or download its
attachments, even while the chat is locked for an update. **Keep in this tab**
leaves the message protected. **Discard local copy and refresh** removes only
the reviewed copy; other pending input still blocks refreshing. Manually closing or reloading the browser tab can still lose memory-only
messages.

当提交的消息等待附件存储时，文件保留在编辑器中。如果您在等待期间开始另一份草稿，则保存第一条消息会删除其未更改的文件，除非另一个待处理的提交仍然拥有它们。您的新文本以及添加或替换的文件保留在编辑器中。存储故障使这些文件可用于重试。

On wide desktop panes, a compact rail of horizontal marks sits in the transcript's left gutter only when the conversation exceeds the visible height. It gently fades in as the conversation grows and hides again if the whole conversation fits after a resize; reduced motion disables the fade. Hover for a short message preview, or click a mark to jump to that message. Tab focuses the rail; arrow keys move between marks, Enter or Space jumps, Home and End select the endpoints, and Escape dismisses the preview. At rest, all marks are identical 8 × 2px strokes at 10px spacing. They stay faint; marks for messages currently visible in the transcript light up together as you scroll. Hovering a mark grows it to 32px and lights only that mark in text color, with progressively shorter strokes across three neighbors on either side. The wave and highlighted mark stay in place while the pointer moves onto the preview card. Leaving the rail and card, or pressing Escape, clears the wave. The other marks keep their resting colors. Outside that hover range, widths stay fixed. An empty message preview shows “Preview unavailable.” Each visible user message has a mark, and assistant messages from the same run share one mark. Tool calls, results, and progress alone do not create marks. An assistant mark jumps to the first currently displayed response in its run and previews the latest displayed response. Its identity stays stable as streaming output becomes persisted history, and its current-position highlight follows later response content in the same run. The rail covers loaded history; messages without run identity retain their transcript grouping. Long rails scroll internally within 45% of the viewport height, with fades only at ends that hide more messages. Scrolling the transcript keeps the current mark visible; you can also scroll the rail to explore other messages. The rail stays hidden on mobile, in narrow or short panes, and when your saved message width leaves too little gutter space. A jump briefly tints the target message with a soft background, fading over 1.2 seconds without a border or ring. Reduced motion disables mark transitions and shows the target tint statically for one second.

会话仪表板遵循所选对话的代理，包括当多个代理各自使用 `global` 会话时。分割窗格将其所有者分开；显示相同代理和对话的窗格共享仪表板更新。

Automatic session titles describe the topic or intended task in your first message.
The naming model is asked for a plain-text label of that message, not of injected
harness or project instructions, and not a copy of the input's JSON wrapper.
They are generated separately from the agent's work, so a title is not a completion
status or a report of tool access. Existing titles and manual names are left
unchanged; click a title to rename it. A connected conversation without a saved
session record keeps its ordinary title. Renaming requires that record and the
appropriate access.

Worktree creation waits up to 30 seconds for a title, then proceeds while naming
finishes in the background. A late title still updates the session without
renaming its existing Git branch. Concurrent naming requests share the same work;
if that request fails, a waiting dashboard request retries once. Naming starts
when the first reply begins; if it fails while that reply is still running, as on
a model server that handles one request at a time, it retries once after the turn
ends. If naming still fails, OpenClaw does not save a title. The session shows a
shortened version of the first message if it has text. The next message triggers
another naming attempt unless you set a custom name first.
The Gateway logs a warning when chat naming fails.

折叠的工具行使工具标签保持可见，并用省略号截断长摘要。已完成的答案在折叠的工作之外仍然可见，包括当稍后的网关通知到达时。当重新加载后恢复早期工具活动时，已完成的响应页脚会保留最终答案的时间戳。展开工具行以检查其命令、路径或查询。使用 `/subagents list` 和 `/subagents info <id|#>` 检查父对话的子代理状态，或使用 `/subagents log <id|#>` 读取最近的子消息。参见[子代理斜线命令](/tools/subagents/slash-command)。

当代理工作时，其最新的工具活动披露显示当前操作的目的而不是操作计数。在该披露中，每个标题在新标题取代之前有三秒钟的时间阅读；快速调用仅保留最新的待处理更新。最后一个目的在工具之间保持可见，操作结束后不会出现省略号。该行始终保持可扩展状态。失败或阻止的操作以及运行结束将绕过保留，并且已解决的活动将返回到计数或单个工作流自己的行，如下所述。内嵌旁白之后的新披露以其当前的目的开始，而不是在旁白中移动旧的操作。减少运动会禁用标题转换。

工具活动摘要对工作流内的操作进行计数，而不是再次对其包装器进行计数。如果工作流的记录呼叫都是例行公事（例如计划或进度更新），则将其本身计算在内。一旦不再是实时活动，包含一个此类成功完成的工作流的活动将显示该工作流自己的标题行而不是计数；将其扩展为例程调用和**工具输入**。失败、被阻止、没有记录结果或经过审批审核的工作流程会保留计数行及其状态。执行调用显示代理提供的目的（如果可用）；标题描述了预期的工作，而结果决定了成功或失败。录制的子呼叫显示在其操作下方，而不是作为单独的对等行。展开操作以检查其子项，然后展开子项以获取其命令、完整输出和报告的退出状态。 **工具输入**保留包装器的源和输出。崩溃的操作包括子操作的失败，即使包装器或稍后的调用成功。错误消息和诊断路径保留在可扩展工具详细信息中。嵌套关系使用来自同一运行的记录的调用元数据，并在重新加载后继续存在；没有可用的、明确的父级的调用保持独立。无标题命令预览展平换行符和截断长命令；扩展的细节保留了原始来源。

当没有可用的目的时，本机 Codex 代码模式调用显示 **run JavaScript**。展开**工具输入**读取源码。捕获的文本块响应直接显示其文本，完成的命令信封显示可读输出，非零退出代码保持可见。 JSON 输出缩进，而不更改数字或字符串值。 **原始详细信息**保留原始响应，包括执行元数据。对于长结果，选择 **显示完整输出** 以检查完整响应；复制和下载保留那些捕获的字节。

文件系统路径和凭证形状的值在工具活动和对话文本中保持可读。日志和诊断导出保留秘密屏蔽。紧凑工具标签将 macOS、Linux 和 Windows 主目录前缀缩短为 `~`，同时保留目录和文件名。

重试停留在工作爪行中：**正在重试...**、**当运行时提供截止时间时在...s**中重试，或**正在尝试后备模型...**。当自动恢复继续进行时，尝试失败不会出现在对话中。终端故障会在线程中留下一个图标支持的通知，保留任何部分输出。最新失败的运​​行提供了 **Try Again**（检查已完成工作而不是重播原始提示的延续）和 **Change model**。您未发送的草稿保持不变。如果您在运行期间重新加载或重新连接，其终端错误会自动刷新对话，以便故障通知和恢复操作可用。 **详细信息** 公开安全故障诊断，而无需启动另一个请求。

失败和超时轮流还会在侧边栏的紧凑摘要和运行错误工具提示中显示可用的失败原因，包括在会话刷新仍在进行时。当持久线程通知尚未加载时，运行错误横幅仍然可用；一旦出现该通知，重复的横幅就会被隐藏。

Other chat error banners, including cloud runner startup failures, show short messages in full. Use **Copy error** beside **Details** in the header to copy the complete diagnostic received by the UI, even while collapsed. **Details** appears only when the complete diagnostic adds information beyond the preview, such as additional lines or text shortened for the preview; repeated lines and whitespace-only differences do not add details. Open it to read and select the complete diagnostic. The disclosure works with Enter or Space; the expanded text wraps long lines and can be scrolled with the keyboard. Copying does not open or close the details, and neither copying nor expanding an error retries the failed operation. Retry and other recovery actions remain separate from the disclosure.

当正在准备下一条消息时主动运行压缩对话时，OpenClaw 会自动遵循已验证的延续，即使先前的运行在准备之前完成也是如此。这会保留原始消息和发送身份，而不显示重试错误。

When a reply fails and its thread notice is unavailable, the card above the composer shows the redacted error on one line, cut off with an ellipsis when it does not fit. It has no details or expansion control. **Refresh** reloads the conversation without resending a message or replacing your draft; **X** dismisses the card. Sign-in failures offer **Open Models**, and busy-state failures offer **Check status**. Reporting a bug remains available from Help. If the conversation changes before a message can run, OpenClaw does not automatically redirect that message into a replacement conversation.

<AccordionGroup>
  <Accordion id="send-and-history-semantics" title="发送和历史语义">
    - With the composer caret at the start, ArrowUp recalls earlier prompts and ArrowDown returns to your draft. Reloading a regular chat while browsing earlier prompts restores your unsent draft, not the prompt on display. Each new traversal includes newly loaded history; an active traversal keeps its order. Recall keeps the latest 100 loaded user inputs; assistant replies and tool activity do not count toward that limit.
    - `chat.send` 是 **非阻塞**：它通过 `{ runId, status: "started" }` 确认准入并通过 `chat` 事件确认响应流。可选的 `messageSeq` 标识已提交的转录本位置；当输入仅处于可接受的保管状态时，它被省略。受信任的 Control UI 客户端还可以接收可选的 ACK 定时元数据以进行本地诊断。
    - A submitted message stays pending until the Gateway acknowledges it or returns a duplicate response. While disconnected, it shows **Waiting for reconnect**, not a delivery-review state. After reconnecting with the same identity and recovery scope, attempted pending messages resend in queue order with their original submission keys, including the first message of a new session. A rejection shows **Not sent** with **Retry** and **Discard**. Discarding a pending copy does not undo or cancel accepted Gateway work. See [Offline and reconnect](/web/control-ui/offline-and-reconnect).
    - Chat uploads accept images, videos, and other files. Images keep the native image path; other files are stored as managed media and shown in history as attachment links. Files appear in their final composer slots as soon as preparation starts, with a per-file progress fill and an in-place error icon if reading fails. Before sending, use **Remove attachment** at the corner of a staged attachment, including one still being prepared; the control supports touch and keyboard input in both Chat and New session.
    - 在侧面板中打开 Markdown 附件（`.md`、`.markdown` 或 Markdown MIME 类型）会显示格式化的标题、列表、表格和代码块。 HTML 附件打开带有 **Source** 开关的沙盒页面；其他文本附件保持原样。 HTML 附件预览最多接受 2 个 MiB 的 UTF-8 内容；其他文本预览保留 256 KiB 限制。全部保留原下载链接； Markdown 不执行嵌入的 HTML 或自动加载远程图像。
    - 同源 PDF 附件最多可在填充侧面板的本机阅读器中打开 16 个 MiB。当文档未更改时，后台下载链接更新可保持读者的页面和缩放。不可用或过大的预览会提供原始下载；外部 PDF 和 Office 文档仍然仅供下载。
    - 暂存附件在不再适合时会水平滚动。褪色的边缘显示了更多附件的剩余位置，包括添加文件或调整编辑器大小之后。
    - Re-sending with the same `idempotencyKey` returns the cached acknowledgment when available, or `{ runId, status: "in_flight" }` for an active submission and `{ runId, status: "ok" }` for a recorded submission without a live owner. A recorded user message or durable input receipt prevents another dispatch or transcript append even after a Gateway restart or cache expiry; attachments, commands through `chat.send`, and per-message overrides follow the same rule. Reusing that key with different content returns `chat-request-conflict`. A duplicate acknowledgment confirms acceptance, not successful completion, and preserves any other active response, tool activity, and Stop target in the same conversation.
    - `chat.history` 响应的大小受到限制，以确保 UI 安全。当会话记录条目过大时，Gateway 可能会截断较长的文本字段、省略占用空间较大的元数据块，并将超大的消息替换为占位符（`[chat.history omitted: message too large]`）。
    - Long工具输出使用历史上2000个字符的文本预览。完整的结构化结果保留了现有的显示限制，因此源卡和嵌入视图仍然可用。选择**显示完整输出**按需加载捕获的结果；从该视图复制或下载会使用完整结果。用户和助理文本保持各自的显示限制。
    - 当 `chat.history` 中可见的助理消息被截断时，Control UI 自动通过 `chat.message.get` 和 `sessionKey` 获取完整的显示标准化转录条目，在需要时激活 `agentId`，并获取转录 `messageId`。条目加载时预览仍然可见；恢复的文本将替换它内联。
    - Image previews reserve their space while loading. New uploaded images retain their pixel dimensions in saved messages. Previews without dimensions use a temporary 3:2 placeholder, then adopt the decoded image’s aspect ratio without letterboxing; uploaded dimensions also update an already-visible preview. Single images retain that ratio when returning from Settings or reloading the conversation. Open an image to view its full size.
    - Assistant/generated images are persisted as managed media references. New clients resolve their stable artifact ids through authenticated `artifacts.download` and receive short-lived, exact-resource media URLs, so reloads do not depend on raw base64 payloads or reusable credentials in image URLs. The chat uses bounded thumbnails for still images. When an opaque photo exceeds the preview byte limit, the Gateway tries stronger compression before reducing its dimensions. GIF attachments load their original bytes inline so they animate without opening the image viewer. Opening uses a screen-sized rendition; Download and Copy explicitly request the full image. These actions share the browser's bounded in-memory image cache, avoiding repeated downloads while a rendition remains cached.
    - The Gateway prepares `chat.history` for display, stripping inline directive tags (for example `[[reply_to_*]]` and `[[audio_as_voice]]`), plain-text tool-call XML payloads (`<tool_call>`, `<function_call>`, `<tool_calls>`, `<function_calls>`, and truncated blocks), and leaked ASCII/full-width model control tokens. Stored assistant history honors explicit visibility, phase, and delivery facts first. Otherwise, an answer consisting solely of `NO_REPLY` is hidden regardless of casing, including inside `<final>` tags with or without preceding inline reasoning. User text is never classified as silence. Heartbeat acknowledgments retain their separate display rules. The Control UI renders prepared history and live output without parsing silence tokens.
    - When a native tool call follows an unphased text group containing only an unfinished tool marker (such as `<` or `<tool_`), live chat and history hide that group. A marker fragment without a following native call remains a terminal literal. Prose and inline or fenced examples keep their existing rendering. Stored message text and tool arguments do not change.
    - 在主动发送和最终历史记录刷新期间，如果 `chat.history` 短暂返回较旧的快照，则聊天视图会保持本地乐观 user/assistant 消息可见；一旦网关历史记录赶上，保存的文字记录将替换那些本地消息。共享会话中的待处理发送仍然是一个气泡，而增量历史记录会赶上，即使另一个参与者的回复首先到达也是如此。当增量历史记录在完成、取消或失败后到达时，保存的注释也会替换其匹配的实时项目，从而将进度文本保留在其原始位置。
    - 即使在重新连接后历史记录恢复完成之前回复到达，您的待处理提示仍保留在其自己保存的助手回复之前；现有保存的消息保持其转录顺序。
    - Live `chat` 事件是交付状态，而 `chat.history` 是从持久会话记录重建的。在工具最终事件之后，Control UI 重新加载历史记录并仅合并一个小的乐观尾部；转录本边界记录在 [WebChat](/web/webchat) 中。在就地 `/clear` 或 `/reset` 后，新的轮流在实时更新、增量历史记录追赶和重新加载中保持用户回复之前的顺序。
    - `chat.inject` 将助理注释附加到会话记录中，并广播 UI-only 更新的 `chat` 事件（无代理运行，无通道传送）。
    - Root 会话和普通的主页链接仪表板会话可以固定。生成的会话和嵌套子会话保留其侧边栏嵌套并拒绝 pin 请求。子代理运行也会拒绝 pin 请求，并且不会出现在侧边栏导航中。
    - The sidebar lists every loaded active session by agent section and pinned/channel/work/custom/Chats buckets with a single New session action that opens the draft dialog. Opening a visible row moves only the highlight. Sessions can be dropped onto Pinned to pin them, or onto a custom group or Chats to move them; custom groups are collapsible and drag-reorderable, group names and order sync through the gateway, and collapsed state stays in the browser. A new dashboard session asynchronously gets a concise generated title from its first non-command message; explicit names and authenticated sender identity remain separate, so account names are never used as generated titles. When New session creates a worktree without an explicit worktree name, OpenClaw also uses the session label or generated title for its branch name, falling back to a readable crustacean-themed name. Set `agents.defaults.utilityModel` (or `agents.entries.*.utilityModel`) to route this separate model call to a lower-cost model or `{ primary, fallbacks }` chain; if that distinct utility chain is exhausted, title generation retries once with the primary model. Expanding another agent section browses that agent's sessions without leaving the open chat.
    - 在 Mac 上使用 **⌘F** 或在 Windows/Linux 上使用 **Ctrl+F** 搜索活动转录本； Mac **Ctrl+F** 仍可用于本机文本导航。搜索包括恢复的完整消息文本以及正在进行的恢复完成时的更新。在搜索获得焦点时按 **Escape** 可将其关闭、清除查询并将焦点返回到打开它的控件。清除搜索可使恢复的文本在线程中可用。
    - 命令面板中的线程搜索（Mac 上的 ⌘K、Windows/Linux 上的 Ctrl+K 或左上角控制簇中的搜索按钮）在网关上配置的代理中搜索授权活动会话范围，在结果限制之前过滤内部 child/cron/system 行，并在导航命令旁边列出最佳可见匹配。结果限制不限制哪些会话可以匹配。仅实际索引、不可用的转录历史记录或搜索失败显示状态消息；匹配数超过显示限制是正常的。在位于 `/sessions` 的 **Sessions** 页面上，快速过滤器在分页之前搜索网关上的可见会话元数据，包括名称、代理身份、model/runtime 标签、运行状态以及目标文本和使用情况。所选代理（或 **所有代理**）和 **活动/已存档/所有** 过滤器仍然适用。 **Limit** 设置服务器页面大小（默认50）； **加载更多会话** 附加下一个匹配页面。表排序、分组、概览计数和 **每页行数** 对加载的行进行操作，而不是全局排序的结果。 **搜索记录** 在网关上的整个选定会话范围内搜索消息内容，与快速过滤器和名册页面大小分开。即使会话位于过滤表之外，可用的会话标题也会保留在成绩单匹配项中。当会话标识符共享前缀时，包括从会话和工作树重新加载链接后，打开会话链接会保留其完整的 UUID 身份。
    - E每个侧边栏行保留直接引脚访问以及用于未读状态、重命名、分叉、分组、存档和删除的完整上下文菜单。 Cmd/Ctrl-click 在新的浏览器选项卡中打开会话。多选行（Alt/Option-click，按住 Shift 键单击范围）可获得涵盖未读状态、分组、存档和删除的批处理菜单；当选择包含活动工作时，批量归档会要求确认，然后在归档符合条件的行时报告每个会话的失败，而批量删除则保留其单独的空闲或已归档资格。对于代理主会话（包括全局范围内的 `global`）和 `unknown` 哨兵，存档保持禁用状态。对于任何其他会话，包括具有活动工作的会话，网关会在归档之前停止并完全耗尽该会话的工作。选定的存档会话保持打开状态，并带有存档通知和 **Unarchive** 操作；删除所选会话会将 Chat 切换回该客服人员的主会话。如果您在重命名、存档、删除或批量更新完成时切换代理，则其完成将保留新选择的代理的会话列表、分页和正在进行的更新，包括在“已存档”和“所有”视图中。
    - 频道链接的会话在侧边栏中显示其消息服务。将鼠标悬停或键盘聚焦于会话即可查看其链接的对话、聊天类型以及可用的联系人或帐户详细信息。直接聊天可以显示电话号码、电子邮件地址或 Matrix 句柄；频道对话保留其记录的名称，线程或 Telegram 主题单独标识。 **在此会话中**人员芯片描述了会话贡献者，而不是当前的外部组成员身份。主会话和仪表板会话不会仅仅因为它们最后通过消息传递服务传递回复而成为通道链接。
    - 在 macOS 应用中，OpenClaw 标志会使用窗口控件旁原本空置的原生标题栏区域，而不是占用一个侧边栏行。
    - 在桌面宽度下，聊天控件保持在一行紧凑布局中，并在向下滚动会话记录时折叠；向上滚动、回到顶部或到达底部时会恢复控件。
    - The session header shows a small facepile beside the workspace chip when other people are viewing the same session; it lists up to three viewer avatars with an overflow count and disappears when you are alone. On multi-user gateways the header also carries the permanent session owner chip and a facepile of up to four participants who have prompted the session (owner excluded); sidebar rows compress the same information into a pair-stack — owner in front, one peeking participant or a +N count behind (see [Multi-user mode](/concepts/multi-user#reading-the-avatars)).
    - 连续重复的纯文本消息会合并为一个气泡，并带有数量徽章。包含图像、附件、工具输出或 Canvas 预览的消息不会折叠。
    - User-message bubbles carry transcript actions: a hover rewind button (confirm popover with a "Don't ask again" option) plus right-click **Rewind to here** and **Fork from here**. Rewind repoints the session to the state just before that message and returns its text to the composer for edit and resend (`sessions.rewind`, `operator.admin`). Files still loading for a draft that rewind replaces are discarded, so they cannot attach to the restored prompt. If you edit the composer or select another file while rewind is pending, your newer draft and attachments stay in place, even if that file is still loading. Fork creates a new session from the active-path prefix before the message, opens it, and seeds its composer with the same text (`sessions.fork`, `operator.write`). A local **Fork from here** on a Draft conversation keeps the copy in Draft. If Draft creation is disabled, the fork is refused without changing the original; you can continue working in the existing Draft conversation. Both actions disable with an explanatory tooltip while the agent is working, apply only to persisted user messages, and are rejected for sessions whose conversation is owned by an external agent harness. Rewind moves chat context only — files and other tool side effects are not reverted — and the pre-rewind transcript remains preserved in the append-only session store. When that store contains multiple transcript branches, open **Versions** from the session **⋯** menu in the active desktop chat header, or from **Details → Versions** on mobile. Each version shows a plain-text preview of its latest message, message count, and recency. A checkmark on the right identifies the current version. A note at the top of the list explains that rewinds or repairs preserve conversation copies. Long histories scroll inside the submenu, and navigating away closes it, including with browser Back. Selecting an inactive version switches the current session back to that preserved path (`sessions.branches.list`, `operator.read`; `sessions.branches.switch`, `operator.admin`). Generated images and files on preserved branches are kept with their messages, so they load again after you switch back. The branch menu refreshes as messages are saved, including replies after a rewind, without a page reload. Branch switching is also unavailable while the agent is working, and selecting the already-active branch is a typed no-op error at the RPC boundary. Open chats follow rewinds and branch switches from other tabs without losing their unsent drafts.
    - For GitHub sessions, **Details → Pull requests** lists pull requests associated with the session’s working branch instead of placing separate bars above the composer. Mentioning or linking a PR in conversation does not create a banner. The sidebar and session hovercard separately include recorded PR publications from the session and its accessible descendants; these task results do not change which branch the publishing controls target. Branch-based PR rows stop appearing when the checkout becomes detached or returns to the default branch; the publication flow separately retains its applicable recorded result. Compact rows show the PR title and status. Open a row’s actions menu for its repository and number, code changes, **Checks**, and **CI monitoring**. The section lists every returned PR, with live (open/draft) PRs first. **Checks** shows passed/failed/running/skipped totals and named checks, with failed and running work first. Expand a GitHub Actions job to inspect its ordered steps, statuses, and durations; skipped checks stay in a collapsed group. Check details load on demand rather than on every background summary refresh. CI details follow the commit shown on the row until the session PR snapshot refreshes. Job links open GitHub for full logs. Checks from other CI services remain visible without invented step details. Use **Back** to return from Checks or CI monitoring to the PR actions. The Gateway polls only sessions visible in a connected Control UI and pushes changed snapshots through `controlUi.sessionPullRequests.changed`; it uses the explicit Control UI GitHub credential or the shared process-environment fallback for this read-only preview. When the GitHub API rate limit is hit, rows keep the last known status and show a warning that the status may be out of date; dismissing a row hides it for that session in the current browser profile. On desktop, **Environment** keeps the branch and Worktree badge on the first line, with available diff counts and **Create PR** below. Its ellipsis menu shows eligible publishers under **Publish as**, with a checkmark on the selected account, plus **Hide**. When counters are unavailable, **Create PR** stays available without invented counts. A sole personal account still requires the explicit **Publish as @account** action in the menu. The menu preserves confirmation details, errors, and recovery for the original request; **Retry** opens those recovery controls rather than creating a new publication. **Review** opens the existing publication details when applicable. After publication succeeds, Environment returns to its branch row and the receipt and detected PR appear in **Pull requests**. Mobile keeps its separate publication page with its account selector and publication controls. Connection setup stays in Settings. The controller records read, publish, and confirmation activity separately. Publication only begins after an explicit request. Shared publication status reads the existing receipt instead of replaying Publish. Reconnect restores the latest applicable shared receipt, and a lost acknowledgement can be looked up by its original invocation key. Committed receipt changes refresh that scoped view through session events, without another polling loop. If GitHub cannot refresh a cached PR snapshot, the row marks that state unavailable instead of presenting it as current. Automatic PR refresh hints wait for five seconds of quiet per session; explicit refresh requests are sent immediately. The Gateway coalesces forced refreshes for each watched session within a ten-second window, with one trailing refresh, while switching sessions or hiding the tab updates the watched set immediately. Local Git facts are shared by checkout across sessions and clients; refresh revalidates the relevant refs and staged index instead of discarding unchanged facts. Unstaged-only diff counts update on the five-minute fallback. Recovery keeps an unfinished Git transaction pending without blocking settlement of publication receipts for independent workspaces. The Gateway-owned broker derives the repository and branch from session ownership, verifies the selected connection rather than using the preview credential, and returns the pull request URL or an actionable typed failure. Personal publication requires an idle, reconciled workspace and current write access to the session. Repository-only sessions publish an accepted Git-normalized checkpoint while their worker is idle or after Stop, without creating a Gateway checkout. Remote sessions sourced from a Gateway worktree still require **Stop cloud device…** first. It never follows another participant’s later turn or falls back to another account; unfinished personal publication needs same-owner confirmation after a Gateway restart. See [Publish with your account](/concepts/user-model#publish-with-your-account). The unpublished controls are hidden while an open or draft PR exists for that branch. For Gateway-source checkouts, they also stay hidden once the branch’s PR is merged and the pushed tip still matches the merged head. The branch row comes from local Git or the repository session’s recorded URL and branch, so it stays available while GitHub is rate limited and carries the same stale-status warning, since “no PR found” cannot be trusted until the limit resets.
    - Screen-reader announcements for **Pull requests** use separate count and per-PR CI summaries, outside the interactive rows. Unchanged CI polls and row reordering leave those summaries unchanged. Changes to a PR's CI state or check totals update its summary, including progress while checks are still pending and two PRs exchanging failing and passing states.
    - The **CI monitoring** page provides **Auto-fix CI & address comments**, **Auto-merge when ready**, and **Auto-archive on merge or close**. Each opt-in creates a separate, durable agent automation for the PR whose monitoring page you opened, checked every five minutes while the Gateway runs. Additional PRs in the session are not included and do not block that PR’s auto-merge. They continue when the browser is closed and survive Gateway restarts. Auto-fix reads current GitHub feedback and failing checks before starting the session agent; unchanged resolved feedback stays quiet without a model turn. Successful agent completion or a new commit does not by itself mark unresolved feedback handled. After a successful turn leaves the same observation unhandled, Auto-fix reports a blocker instead of repeatedly spending model usage; new feedback, checks, or a new head are still observed. Read failures retain the previous observation for retry. Exact feedback and failing-check receipts persist independently of expiring run history once the settled payload has been observed. If that payload outcome expires or is unavailable before observation, Auto-fix pauses for manual review without replacing the original attempt. If its bounded recipe state fills up, Auto-fix pauses model work and reports that manual review is needed rather than replaying forgotten feedback or claiming it resolved. Repair, merge, and archive agent turns consume model usage. Repair and merge runs use the named session and normal repository workflow, verifying the selected PR’s checkout without disturbing unrelated work. A conversation reset does not change their PR target. Merge readiness includes required reviews and checks—not just the green CI total—and never grants an approval or bypass. Archive runs independently, verifies the PR is merged or closed, uses the archive API’s exact-session-ID guard, and defers if the session has other active work or PRs; normal archive behavior can clean up its managed worktree. Changing a toggle requires automation administration permission. Turning one off requests cancellation of its current run and prevents future runs, but does not undo effects already accepted by GitHub. Toggles update immediately while saving in the background, without adding status rows or reloading the panel. Other toggles remain usable while one saves. The monitoring page reports only errors and blockers, including scheduler pauses and run failures. After an uncertain save, use **Try again** to refresh the saved state before making another change.
    - The session diff panel shows what a session's checkout actually changed: **Changes** in **Details → Environment**, or **Code changes** in a pull request’s actions, opens a per-file viewer with normalized added/deleted/modified counts, collapsible files, wrapping and unified/split layouts with source syntax highlighting, file copy/open/editor actions, and "N unmodified lines" markers between hunks. In a narrow desktop Review panel, selecting a file in the tree keeps its full filename above the diff. The scope controls switch between all changes, uncommitted work, and individual commits while showing how far the branch is ahead of its merge base; committed branches also provide a copyable local sync command. For a local managed workspace with an accepted source base, all changes and branch history use that base, including after a base refresh when shared default-branch refs lag. Uncommitted work remains relative to HEAD, and an individual commit shows its actual changes against its first parent. Diffs are computed server-side through the `sessions.diff` Gateway method; binary and oversized files degrade to stats-only entries, and the button only appears when the connected Gateway advertises `sessions.diff`. Incomplete results show a warning even when no files could be displayed; only a complete empty result reports no changes. Review follows the session checkout once a new worktree is prepared and shows no changes before then. It keeps the current diff visible while refreshing. Cold checkouts keep the loading state visible while the Gateway computes one shared diff; reads that exceed two seconds return a pending response and the panel polls for the completed result. API clients can request this behavior with `poll: true` and retry responses marked `computing: true`; those responses do not indicate an empty diff. Poll callers share completed cold responses for up to one second. Once a versioned diff is cached, subsequent polls use the normal blocking freshness check, as do requests without `poll`.
    - Every Chat pane has a title bar. On desktop, click the session title to rename it. On mobile, the title opens Details; use the session actions to rename the conversation. The workspace control copies the checkout path or branch and can reveal local Gateway workspaces in the host file manager. Remote and exec-node sessions keep copy actions but hide reveal.
    - The **Files** tab in each Chat pane's unified side panel lists thread files, project files, and artifacts. Search at the top covers session files, artifacts, and the project tree. Searches are bounded and may be incomplete even when no matches appear; **Browse files** clears the search and returns to the file browser so you can open folders directly. Surrounding whitespace is ignored while spaces inside the query remain literal; filter chips show changed files, read files, or artifacts, and collapsible groups share one scroll region. **Show in files** from Review clears search and filters so the destination project directory is visible. For an active repository-only session it reads the node checkout. After Stop it exposes retained changed-file previews; unchanged upstream files, editing, and full diffs require the worker to run again. The stopped diff panel explains this limitation. Reopen it with ⇧⌘B or choose **Files** from the **Panels** launcher or its **+** menu.
    - 在聊天消息中识别的文件路径读取为它们的基本名称，前面带有一个小字形表示文件类型 - Markdown 页面、`package.json` 清单、TypeScript 源、`.tsx` 组件、配置或数据文件、shell 脚本和图像每个都有自己的标记，其他任何内容都会回退到一个普通的文档。当同一消息中的两个链接共享基本名称时，每个链接都会保留足够的尾随路径以保持不同。完整路径保留在链接上：它是工具提示显示的内容、文件面板中打开的内容以及消息的 **Copy** 操作返回的内容，因为复制交还了原始 Markdown。将鼠标悬停或键盘聚焦文件链接，即可使用工具提示的复制按钮复制其路径。单击或点击文件名仍会直接打开文件面板； touch 不需要先打开工具提示。您自己在 `[label](path)` 链接中编写的标签永远不会被重写。该字形是从捆绑的图标集中绘制的，从未从网络中获取，并且仅具有装饰性：屏幕阅读器不会读取它，也不是复制文本的一部分。不是可识别路径的文本（任何带有空格、括号、`#` 片段或 `?` 查询的文本）仍然是简单的散文。
    - Clicking a file reference in chat, a file path in an expanded read/edit/write tool card, or a file row in **Files** opens its own filename tab in the shared side-panel header. Reopening the same file from the same owning session selects its existing tab and rereads its content when there is no unsaved draft. Selecting a filename tab keeps its current preview; unsaved drafts are never replaced by a file reopen. On desktop, **Toggle file tree** shows or hides the catalog beside the reader. Choose **Show in files** from the file actions menu to reveal the file without closing its preview. The last opened file stays highlighted in both session and project lists, including after refreshing the file list. A pending listing cannot clear a newer file selection or replace results and errors for a different folder or search. If a folder becomes unavailable, use the remaining desktop tree or the parent-folder control on mobile to continue browsing without reloading or changing sessions. Session file labels show the filename and enough parent folders to distinguish matching names; hovering or copying a path keeps the full path. Closing a filename tab closes only its preview, never the underlying file. Closing or replacing a file preview cancels a delayed copy fallback; an already issued native clipboard write may still finish. Open previews are scoped to the current pane, session, agent, and connection, and are not persisted across reconnects. A forwarded file retains its sending session as its read and edit target; identical paths from different sessions have separate tabs and drafts. HTML files open a sandboxed **Preview**, with **Source** in the same filename tab. Other UTF-8 text files use a CodeMirror-based source view with line numbers, jump-to-line, in-file search, copy actions, and an open-in-external-editor menu. Markdown also offers a formatted preview. On desktop, UTF-8 `.svg` files offer a passive image **Preview**, with the original source and download preserved. On desktop, **Reading mode** or **More file actions** offers **Preview**, **Highlighted source**, and **Plain source** where available; other text files use the **Syntax highlighting** toggle. On mobile, use **Source** or **Preview** where available. The source view includes line-wrapping controls, including in HTML **Source** view. On desktop, code and plain-text previews start with wrapping on; HTML, Markdown, and SVG source views start with it off. Each open desktop preview keeps its own setting. On mobile, wrapping starts off and the browser remembers your choice across files and reloads. Wrapping never changes file contents. Search follows the displayed line numbers for LF, CRLF, and CR line endings; editing preserves the original line endings, including when pasted text uses different line endings. Read-only previews, including files with mixed line endings, do not create unsaved drafts or block interface reloads. Escape closes in-file search and returns keyboard focus to **Search in file** in the toolbar. AVIF, GIF, JPEG, PNG, and WebP images no larger than 256 KiB render inline; other binary files show metadata without lossy text decoding. When the Gateway advertises `sessions.files.set` to an `operator.admin` connection, the text panel provides **Edit file** in its toolbar or, on a narrow desktop panel, **More file actions**, with dirty tracking and Cmd/Ctrl-S save; unsaved drafts survive file, panel, and session navigation in the current browser tab until explicitly saved or discarded. If a server update blocks editing and reloading, choose **Review file drafts** in the reload notification to copy or download the retained edits, then explicitly discard each resolved draft and try **Refresh** again. **Keep drafts** leaves them protected in this tab; recovery never writes files on the disconnected or updated Gateway. An editor opened in a managed or repository workspace also retains that workspace’s identity and any file lookup roots. If a reset replaces the workspace or changes its working directory, saving refuses the changed target even when the filename and bytes match. The old draft stays recoverable; close and reopen the file to edit the current workspace. Older API clients that omit the optional source precondition retain their existing behavior. Saves are compare-and-swap on a content hash returned by `sessions.files.get`: if the file changed on disk since it was loaded (for example because the agent kept working), the panel shows a conflict notice with Reload (take the latest content) and Overwrite (keep the local edit) actions. Writes retain fs-safe workspace guards — path containment, symlink/hardlink rejection, and a 256 KiB UTF-8 cap — and only overwrite existing files; the editor never creates or deletes them. If the editor cannot load, use **Retry**. A missing editor chunk after an update offers **Reload**, which waits for the Gateway to become reachable.
    - In **Review file drafts**, discarding a draft whose row has keyboard focus moves focus to **Keep drafts** when other drafts remain. Focus already in another draft stays there.
    - Open the side panel and select **Subagents** from its **+** menu to follow child sessions, including swarm workers, or select the subagent count or a subagent's name in the transcript. Long names stay compact in the list, keeping the ending visible so you can distinguish children with a shared prefix. Open the child to read its full name above the transcript. If the title needs more room, scroll it without moving Back or Stop. On desktop, a pane too narrow to show the side panel beside the conversation shows **Subagents** in place of the conversation instead of under it, however the panel was opened; closing the panel returns to the conversation, and a wider pane shows the two side by side again. Keyboard focus moves to the panel's tab when it takes the conversation's place, and returns to the control that had it once the panel is closed, or to the first control in the pane's header when that control is gone. On mobile, Subagents opens in the shared sheet. Its docked state keeps the conversation and composer visible; expand the sheet when you need more room. **Running** and **Finished** keep the list compact: titles and Stop controls sit above available call counts and public activity text, with elapsed time on the right. Activity falls back to the tool’s display name when no public description is available; a count is omitted when the bounded history cannot establish an exact total. All child pages load automatically so older running workers remain visible. Follow delegated work in this panel rather than a separate inline task tracker. Selecting a child opens its existing view-only transcript in the panel. **Back to Subagents**, the task title, and the existing **Stop** action appear above the transcript; there is no elapsed-time row, composer, or parent notice in that embedded view. Opening the child directly keeps a compact **View-only subagent** notice naming its parent and an **Open parent session** button. Subagents remain outside left-sidebar navigation. Saved-draft recovery stays in the parent or another ordinary conversation; neither the embedded nor direct subagent view shows its Restore or Delete actions. Message input, reply actions, model and access pickers, microphone, and attachment controls remain unavailable; copy and fork keep their existing behavior. Persistent sessions created with `visible: true` remain ordinary conversations that you can type in and steer.
    - **Processes** is a separate side-panel tab for the conversation's background exec commands. Open it through **Panels → Processes** or the side-panel **+** menu. On desktop, a narrow pane shows it in place of the conversation, as it does **Subagents**. On mobile, it uses the shared sheet, whose docked state keeps the conversation and composer visible. Its **Running** and **Finished** lists show derived command names, status, elapsed time, and available exit codes. Select a row to inspect the retained output tail without consuming the agent's pending output. **Stop** requests termination of that exact process; **Stopping…** remains until the process owner reports completion. Finished records expire under the normal process retention limits. An unavailable worker or failed read is shown as an error, not an empty process list. The panel refreshes only while visible and preserves the parent draft.
    - If a desktop file preview cannot open, choose **Browse files** in the error message to return to the current conversation’s Files catalog and select a file explicitly. Other open readers and unsaved drafts stay intact.
    - Switching to another conversation retires the previous conversation’s file previews. Returning to **Files** shows its catalog with the saved folder, search, and filter; saved files and unsaved drafts remain intact.
    - **Review** and file tabs retain their own content. A pending file or artifact updates only its own open tab: it cannot select itself over a newer tab, reopen a closed preview, or return after you leave the chat page. Switching tabs or hiding the whole side panel preserves the pending preview without changing your chosen layout when it finishes. Text attachments retain their Preview or View raw text mode while switching between open files. Background download-link refreshes keep an unchanged attachment's reader in place, including keyboard focus and code-block controls.
    - Each chat pane has a main view and a unified side panel. When Chat and Desktop are both present, the panel’s **Panel position** menu offers a **Swap** action that exchanges them; Dashboard keeps its own view controls. Expanding or restoring a panel preserves live content and drafts. The header’s **Panels** control hides or reopens the side panel without clearing its tabs, and the browser remembers each session’s arrangement.
    - On desktop, the **Panel position** menu in the panel header places it left, right, or below the main area. Use the adjacent expand/restore control to change how much of the pane it occupies. On mobile, **Panels** opens the shared sheet; its expand/restore control changes the sheet height without changing the saved desktop docking arrangement. Drag the grabber or empty header space to resize it: a slow release keeps the height you chose, a flick moves to the next height (docked, expanded, or full), and a downward flick or a pull past half its minimum height closes it.
    - In **Processes**, **Finished** starts collapsed; click its heading to expand or collapse the list. In the mobile output reader, the process name, status, output, and retention notes scroll together. **Back** and the available **Stop** action stay in view.
    - **Details → Processes** previews only running commands, with their elapsed time and available **Stop** action. Its count includes every running process; the preview shows up to three on desktop and two on mobile. Select a command to open its output, or **View all processes** to open the full list, including finished commands. The Details section disappears when no processes are running; **Panels → Processes** remains available.
    - A 新的浏览器侧​​面板使用聊天窗格的可用宽度和渲染的聊天列来回收未使用的聊天边距。此默认值适用于 Web、macOS 和 Tauri；保存的宽度和手动分隔线调整优先。
    - 聊天头模型和思维选择器通过`sessions.patch`立即修补活动会话；它们是持久会话覆盖，而不是仅一回合的发送选项。如果后续会话刷新失败，已确认的模型选择将保持可见；以后的网关更新仍然可以改变它。对于目录支持的 OpenAI 模型，工作量选择器仅在模型通告禁用推理时才提供 **Off**。继承模型的默认工作不会关闭推理。
    - Diff 语法突出显示使用每个文件的语言和当前主题；未知的文件类型和超大的预览仍然是纯文本。内联和会话差异不需要可选的 [Diffs 插件 ](/tools/diffs)，该插件创建独立的查看器链接和 PNG/PDF 附件。
    - **Split view:** open the session actions menu (**⋯**) and select **Open split view**. For an existing pane, use the menu's **View** group to split it right or down for as many panes as fit. Each pane has its own session title, thread, transcript, composer, and tool stream. Titles stay with their conversations when you focus a pane belonging to another agent.
    - 使用 `screen` 工具的代理可以在请求转向的功能强大的 Control UI 浏览器中请求窗格、侧边栏、终端、浏览器、桌面、门户、焦点和导航更改。其他连接的浏览器保留自己的布局；请参见 [Screen](/tools/screen)。
    - 将会话从侧边栏拖入聊天即可在窗格中打开。动态放置预览会在区域之间滑动，并标记结果——新窗格将占据的精确半区上显示“拆分”，整个窗格上显示“在此打开”；单窗格模式同样支持拖放。
    - The active split pane drives the sidebar selection and URL. Selecting another pane or closing the active pane uses the surviving conversation's Chat or Dashboard preference; it does not copy the previous pane's view. Closing a pane that holds keyboard focus returns focus to the surviving pane's header, which is labeled with the session title for assistive technology. On desktop, every split pane has an always-visible **Close pane** (×) button at the right edge of its header, including inactive panes. It closes only that view, without deleting the session or stopping its work, and disappears when one pane remains. The session menu’s **View → Close pane** action remains available. Dividers resize columns and stacked panes, and the browser stores the layout locally across reloads.
    - 在窄屏幕上，分割视图保留布局，但仅以完整的可用宽度和高度渲染活动窗格，包括带有关闭控件的标题。加宽窗口可恢复保存的列和行比例，而不会丢失草稿。
    - 如果你在同一会话的模型选择器更改仍在保存时发送消息，编辑器会等待该会话补丁完成，然后再调用 `chat.send`，以确保发送使用所选模型。
    - On the New session page, submitting opens the created conversation automatically. On desktop, **Cmd+Enter** on macOS or **Ctrl+Enter** elsewhere is ordinary submit with either send preference. Use **Cmd/Ctrl+Shift+Enter** to explicitly start in the background without leaving the page; a completion notice offers to open that session. The selected local, cloud-profile, or paired-device placement is preserved. Explicit Draft visibility uses ordinary submission, which opens the conversation instead of starting it in the background. Your opening message is still sent to the agent.
    - 输入 `/new` 会创建并切换到与 New Chat 相同的新 dashboard 会话，但当配置了 `session.dmScope: "main"` 且当前父会话是 agent 的主会话时除外；此时它会原地重置主会话。输入 `/reset` 会保留 Gateway 对当前会话执行的显式原地重置。
    - The chat model picker requests the Gateway's configured model view. If `agents.defaults.modelPolicy.allow` is non-empty, that policy drives the picker, including `provider/*` entries that keep provider-scoped catalogs dynamic. Otherwise the picker shows the selected primary, fallback, utility and tool models plus providers with usable auth; aliases and settings under `agents.defaults.models` neither restrict nor add picker entries. The full catalog stays available through the debug `models.list` RPC with `view: "all"`.
    - Expand the **Account** category in the model menu to choose a saved account for the selected provider in Chat or **New session**, even when **Automatic** has no eligible models. Opening the model picker starts loading saved accounts without holding up the model list. While the first page loads, the **Account** control keeps the current selection visible and temporarily disables the dropdown. Scroll to the end of the saved accounts to load more automatically. If loading fails, choose **Retry** in **Account**. A New session choice previews eligible models and is attached when the session is created; it does not change the personal new-chat default or saved model preference. See [Per-person model accounts](/concepts/multi-user#per-person-model-accounts).
    - In an existing chat, account choices stay available while its accepted session history refreshes in the background. Initial history loading, active runs, pending model changes, and access restrictions still block account changes.
    - Chat and New session block sending when the Gateway reports missing provider credentials or a confirmed authentication failure. Missing credentials point to **Models → Connect provider**; authentication failures ask you to review the credential or sign-in. An explicit account choice in New session also waits for a successful preview confirming that account and an eligible model; pending or failed previews show why Start is blocked. Otherwise, temporary credential cooldowns and unknown model availability do not block sending or show an authentication banner; run errors remain visible in the transcript. Unavailable model choices stay disabled in the picker.
    - After a config change or a published credential update, connected Chat and New session views re-read model readiness automatically; no page reload or picker action is needed. Chat also re-reads its session projection after a model or auth-profile selection changes. An existing missing-credential or authentication-failure block stays in place while that read is pending or fails, until replacement metadata changes it. Existing chats keep their session's selected auth profile; New session readiness reflects its draft account choice when one is set. This refresh is event-driven, not a timed polling guarantee.
    - 聊天编辑器使用环遵循选定的会话和代理，包括全局会话。打开它以获取当前上下文窗口、最新运行的令牌计数以及报告时的当前提供商的帐户、计划和配额。认购配额取代了美元预估；其他会话可以显示估计的总成本和最新提供商响应的 input/output/cache 成本明细。新用法在高上下文压力下切换为警告样式；过时的令牌快照在没有该警告的情况下仍然可见，作为近似使用情况。在智能体切换期间，前一个智能体的会话行不会重新用于环。

  </Accordion>
  <Accordion title="Voice dictation">
    Once dictation starts, it keeps recording when you move the pointer away, switch browser tabs or applications, or minimize the browser. You can read reference material while speaking without splitting the recording. Use **Stop and keep text** to finish and keep the transcript in your draft, or **Escape** to discard it. Switching away does not send a message.

    The microphone stays active while the page is in the background. Closing or reloading the page, changing the conversation or draft, and microphone or connection failures can still end capture. Browsers and operating systems may suspend background capture, especially on mobile or when the device locks; OpenClaw does not keep the device awake or restart recording automatically.

  </Accordion>
  <Accordion id="talk-mode-browser-realtime" title="谈话模式（浏览器实时）">
    通话模式使用注册的实时语音提供商。使用 `talk.realtime.provider: "openai"` 配置 OpenAI。 GA `gpt-realtime-*` 浏览器 WebRTC 按以下顺序使用平台身份验证：`talk.realtime.providers.openai.apiKey`、`openai`、API-key 配置文件，然后是 `OPENAI_API_KEY`。已发布的 GPT-Live 浏览器和网关中继 WebRTC 路由首先尝试 ChatGPT OAuth 订阅配置文件，然后回退到平台 API-key 访问。未列出或私有 GPT-Live 浏览器会话和直接网关中继传输需要平台 API-key 访问。两者都在网关上保留经过身份验证的 GPT-Live 控制路径。 GPT-Live 有自己的语音选择，由模型感知的谈话选择器显示； GA 实时语音不适用。有关设置和传输详细信息，请参阅 [ 通话模式](/nodes/talk)。使用 `talk.realtime.provider: "google"` 加 `talk.realtime.providers.google.apiKey` 配置 Google。浏览器永远不会收到标准提供商 API 密钥或 ChatGPT OAuth 令牌：平台 GA OpenAI 接收临时实时客户端密钥，本机 GPT-Live WebRTC 接收一次性网关预留，并且Google Live 接收浏览器 WebSocket 会话的一次性受限 Live API 身份验证令牌。网关中继将提供商凭据和供应商套接字保留在服务器端，而浏览器音频则通过经过身份验证的网关 RPC 移动。平台 GA 会话使用网关的直接工具提示，而 GPT-Live 使用提供程序委托。 `talk.client.create` 不接受调用者提供的指令覆盖。

    持久提供者、模型、语音、传输、推理工作、精确的 VAD 阈值、静音持续时间和前缀填充默认值位于 **Settings → Communications → Talk** 中；更改它们需要 `operator.admin` 访问权限。配置网关中继强制后端中继路径；配置 WebRTC 会使会话保持为客户端所有，并且如果提供程序无法创建浏览器会话，则会失败，而不是默默地回退到中继。

    Talk 控件本身是编写器工具栏中的麦克风按钮。其插入符号列出了 **系统默认值** 以及浏览器公开的每个麦克风，包括 USB、蓝牙和虚拟输入。所选设备 ID 保持浏览器本地状态，并且永远不会发送到网关；如果该设备消失或浏览器无法打开它，Talk 会要求您选择另一个输入，而不是从另一个麦克风静默录音。

    如果 Talk 不可用或其提供商仍在检查中，则即使正在加载聊天历史记录，单击麦克风也会通过 **Configure** 操作打开其选择器。启动 Talk 会话仍需等待历史记录加载。

    对于所选麦克风约束失败，请单击 **此呼叫使用系统默认值** 以使用系统默认值显式重试。这不会更改您保存的麦克风首选项。在您单击之前，不会打开任何其他麦克风，也不会分配任何提供商会话。消除错误、离开聊天、断开连接或开始另一个通话都会取消该恢复操作。对于听写，请从现有麦克风选择器中选择另一个输入或 **系统默认**，然后重新开始；听写永远不会自动切换麦克风。

    While Talk is live, the microphone button becomes a pill showing the live input-level meter; clicking it stops voice input, and hovering it reveals the stop glyph. Screen readers announce `Connecting voice input…`, `Listening…`, or `Asking OpenClaw…` while a realtime tool call is consulting the configured larger model through `talk.client.toolCall`. Stopping a running agent response stays a separate square **Stop** control next to the pill.

    **Video Talk** 适用于 OpenAI 平台实时 WebRTC 和 Google 实时浏览器会话； GPT-Live 仅限音频。单击相机按钮，允许访问相机和麦克风，并确认本地预览。当 `describe_view` 请求视觉上下文时，OpenAI 通过其浏览器数据通道发送一个有界 JPEG 帧。 Google Live 以支持的每秒一帧的最大速度直接从浏览器向提供商发送有界 JPEG 帧，并使用摄像机流状态应答 `describe_view` 函数调用。相机帧永远不会通过网关。停止谈话会关闭预览并释放两个媒体轨道。有关提供商电汇合同，请参阅 Google 的 [Live API 功能 ](https://ai.google.dev/gemini-api/docs/live-api/capabilities#video) 和 [ 函数调用指南 ](https://ai.google.dev/gemini-api/docs/live-api/tools)。

  </Accordion>
  <Accordion id="stop-and-abort" title="停止并中止">
    - A signed-in person can stop work they started from another browser or device while they still have permission to control that conversation. Each accepted turn keeps its initiating person, including queued follow-ups. Owning or joining a conversation does not grant Stop over another person's work. Administrator access and existing device-bound, internal-tool, and legacy cancellation rules remain unchanged; work without a retained initiating-person identity uses those existing rules.
    - 单击**停止**。使用精确的本地运行 ID 调用 `chat.abort` 来运行；当选定会话状态报告活动工作但 Control UI 没有本地运行 ID 时，它会调用 `sessions.abort`。在准备请求时，参与者显示更新不会中断停止。对于非全局会话，该选定会话路径还会丢弃排队的后续会话，因此它们无法在停止后重新启动工作。
    - Stopping a run pauses the messages waiting in the composer queue, so the next one does not start on its own. A **Queue paused** row above the queue offers **Resume**, which sends the paused messages in order, and **Clear**, which removes them. Messages you send after stopping are not paused: they go out as usual, ahead of the paused ones. Retrying, steering, or saving an edit of a paused message sends it. The pause lasts until you resume or clear it or the paused messages are gone; reloading the page or opening the conversation in another tab does not keep it. Follow-ups the Gateway already holds follow its own Stop rules.
    - Exact-run Stop 取消该父级的关联子代理和 Swarm 收集器，包括其后代。成功取消可防止选定的排队子级在运行兄弟级停止时启动；它只留下不相关的父轮流和会话范围的队列。
    - 如果 Stop 报告不完整的后代取消，请检查使用 `/subagents list` 运行的剩余本机子代理，并要求代理使用 `subagents` 重试取消。不要将父级的停止状态视为每个子级都已停止或运行时清理是即时的确认。有关范围详细信息，请参阅 [ 子代理停止 ](/tools/subagents#stopping)。
    - While a run is active, normal follow-ups use the Gateway's effective `messages.queue` mode. `steer` injects into the running turn; other modes keep the browser's durable queued delivery. If the Gateway queues an input instead of steering it, the message appears above the composer until consumed or canceled. Reconnecting also recovers queued inputs from older history pages without changing the page you are viewing. Once the Gateway accepts input for an existing session, its database owns the approved input until it reaches the transcript. Collected messages are retired together with their combined transcript entry. At a graceful Gateway restart, accepted queued user inputs follow the session’s single resume input in FIFO order under each sender’s current authority. A sender that cannot be admitted gets an ordinary failed send that can be resent. Crash-left interrupted and ownerless queued rows stay inert and do not add notices or pending counts. An input canceled by an explicit Control UI **Stop** keeps its message without an additional cancellation notice or **Dismiss** button. Other cancelled inputs retain their individual **Dismiss** action; there is no bulk restart dismissal. Dismissing needs permission to send in the conversation and never touches queued or running work. Click **Steer** on a browser-owned queued message to inject it manually; removing a server-owned queued message requests its cancellation. A message you steer moves once from the queue to the bottom of the transcript when delivery starts. It stays there while acknowledgment and history catch up, until its saved copy replaces it. Accepted messages keep their saved transcript positions: earlier saved output stays above the steer and later output appears below it. This order survives history refreshes, reconnects, and reloading a finished run. Unsaved assistant text remains a single live tail after saved rows until its own transcript entries arrive.
    - Type `/steer <message>` to steer explicitly. Once consumed, the message belongs in the transcript, with no separate command chip waiting for the entire run to finish. If the Gateway defers the input, its queued message remains above the composer until consumed or canceled.
    - On desktop, with **Settings → Appearance → Send shortcut** set to **Enter**, **Cmd/Ctrl+Enter** submits the opposite follow-up action while connected to an active run: queue when Enter steers, or steer when Enter queues (including inherited `collect` and `followup` modes). The send button tooltip shows both actions for the current follow-up setting. This affects only that message, not your saved preference. With the **Cmd/Ctrl+Enter** send shortcut selected, modified Enter remains the normal send action and plain Enter inserts a newline. Interrupt mode keeps its normal behavior.
    - Reorder the queue from the handle on the left of a queued message: drag it, or focus it and press the up and down arrow keys. The position is stored with the message, so it survives a reload and decides delivery order, not just what the list looks like. Rows already handed to a run — sending, steering, running a command, awaiting settings, or awaiting acknowledgment — hold their place and split the queue: a message moves only among the rows between two of them, so it can never reach the Gateway ahead of work already handed over.
    - 使用铅笔在其行上编辑排队消息，或双击该行。该行成为其自己的文本区域并保持在原位，而主要作曲家保持独立，包括任何单独的草稿和附件。提交会替换同一槽中的行并保留其附件和交付选择，即使作曲家当前默认为“引导”或“中断”； Cancel 或 Escape 会丢弃行本地草稿并恢复排队的消息。即使行编辑打开，普通的编写器发送仍保留为单独的排队项目。已编辑行后面的队列会等待，而不是传递您仍在重写的消息，因此该行会像正在运行的行一样分割队列以进行重新排序。排队的斜杠命令保持丢弃并重新输入流程。
    - **设置 → 外观 → 聊天 → 代理工作时的跟进** 可以覆盖当前浏览器的服务器默认值。该页面显式标记覆盖，并向服务器默认值 **提供**Reset。 `Steer into the active run` 立即发送后续数据，而 `Queue until the run ends` 保留它们直到运行完成。
    - Type `/stop`（或独立中止短语，如 `stop`、`stop action`、`stop run`、`stop openclaw`、`please stop`）以在带外中止。键入 `/stop` 通过 `sessions.abort` 停止整个选定的会话：它会中止活动运行，并且对于非全局会话，会丢弃排队的后续操作，例如后台命令和子代理完成，因此代理不会在停止后立即再次启动。 **Stop** 按钮保持其精确运行范围。离线时，键入 `/stop` 会将与按钮相同的精确运行停止排队。
    - `chat.abort` supports `{ sessionKey }` (no `runId`) to abort authorized active runs for that session, including runs admitted or queued without a Gateway chat controller before their runner starts (such as OpenAI-compatible HTTP requests), as well as active channel replies, and cancels the children of the runs it stops. Children that earlier, finished turns started keep running. The Control UI uses the broader `sessions.abort` path when it has no local run ID.

  </Accordion>
  <Accordion id="abort-partial-retention" title="中止部分保留">
    - 运行中止时，保留的部分助手回复会在文本下方显示 **Interrupted**。保存回复时重新加载后，标记仍然存在，并且还将记录的回复标记为超时或取消。
    - 当缓冲输出存在时，Gateway 将中止的部分助理文本保留到转录历史记录中。
    - Persisted 条目包括中止元数据，因此转录使用者可以区分中止部分和正常完成输出。
    - 如果无法保存回复，停止仍然成功，并且聊天显示保存警告。在离开聊天之前复制您想要保留的任何可见文本；当您重新打开对话时，它可能不可用。

  </Accordion>
</AccordionGroup>

### <a id="clawhub-recommendation-cards"></a> ClawHub推荐卡

要求查找或安装插件或技能，例如“查找 WhatsApp 插件”，让代理搜索 ClawHub。代理首先使用可用的工具和技能；它会针对显式发现或安装请求或缺少所需功能时建议使用卡片。日常任务、工具错误和权限修复不需要目录搜索。当 `message` 工具可用时，它可以在对话中显示最多三张匹配的卡片。

如果使用 `coding` 工具配置文件，请将 `"message"` 包含在 `tools.alsoAllow` 中（例如，`tools: { profile: "coding", alsoAllow: ["message"] }`）。现有的拒绝规则仍然适用。参见[工具访问配置](/gateway/config-tools)。

Select a card to open its listing inside the Control UI: plugins open in
**Plugins**, and skills open in **Skills**. On an official plugin card,
**Install** starts the installation in the conversation: the card shows
**Installing**, then the result, and you stay in the chat. On community plugin
and skill cards, **Install** opens the capability details; select **Install**
on the plugin overview to start installation. Configured install-policy
warnings still require an explicit acknowledgment. When an official plugin has
one, the card opens the plugin overview, where you review and acknowledge it;
see [Manage plugins](/web/control-ui/settings#manage-plugins).
**Dismiss** dismisses the card from the current view.

已安装的功能显示绿色复选标记和 **Installed**。这意味着存在插件包或链接的技能。插件可能仍需要启用、配置或连接到帐户，然后代理才能使用它。该卡检查当前安装状态；选择 **Status unavailable · 如果检查失败，请重试**。

代理通过 `message` 请求卡并进行能力查询：

```json
{
  "action": "send",
  "clawhub": { "query": "whatsapp", "kind": "plugin" }
}
```

`query` 为必填项； `kind` 可以是 `plugin` 或 `skill`。省略`kind`，先检查插件，如果没有官方插件匹配，再检查技能。省略 `channel` 和 `target` 以回复当前 Control UI 对话。 ClawHub提供官方指定，网关检查安装状态；代理无法分配这些徽章。没有官方匹配或不可用目录的搜索会在聊天中返回解释。

When the agent already knows the exact plugin, for example one that a Template
declares, it names the ClawHub package instead of searching:

```json
{
  "action": "send",
  "clawhub": { "plugin": "@expediagroup/expedia-openclaw" }
}
```

`plugin` is the exact package name and cannot be combined with `query` or
`kind`. The chat shows only that plugin's card, never a similar search result.
A community plugin is shown without the official badge, and its button reads
**View details** instead of **Install**; install it from the plugin overview.
A name that ClawHub does not know, or that is not a plugin, shows no card and
returns an explanation. Searches still return official plugins and skills only.

### <a id="source-previews-and-copying-code"></a> 源预览和复制代码

Hover over a `SKILL.md` link in chat to preview the installed skill's current
source, with syntax colors and line numbers. Focus the link to use the keyboard,
or tap/click to keep the card open. Copy the source or choose **Open full file**
to read it in **Review**. The card shows up to 400 lines and rereads the file
each time it opens; the full-file view includes all lines. Press Escape to
dismiss it.

A paste longer than 1,000 characters into a draft that already has text appears
as a file-sized card in the composer. The card is only a composer view: when you
send, its exact text is appended to your message, as **Show in text field**
would, so the model receives it as your own words with no file upload.

The card label shows the first 30 characters of a plain-text excerpt, with HTML
and Markdown formatting removed. Pasted-text attachments sent by earlier clients
appear as a compact chip in the transcript with the same label. Empty or unavailable excerpts
show **Pasted text**. In the transcript, chips sit above the text bubble alongside
other attachments; multiple chips share a row and wrap when needed. Click the
composer excerpt or icon, or a transcript chip, to open the existing attachment
side panel and copy the original text, preserving markup, line breaks, and
indentation. The excerpt and chip also support keyboard activation. Select
**Show in text field** on the second row inside the composer card to return its
text to the draft without opening the side panel.
Use the **X** at the card's top-right corner to discard the pasted text without
changing your draft or other attachments. The composer side panel also offers
the same action and removal. Messages
containing only comment or pasted-text chips
use a transparent shell.
Newly uploaded text files remain file cards, even when their names resemble
pasted-text attachments. Older history without origin metadata recognizes
`text/plain` attachments named `pasted-text-<digits>.txt` as pasted text.

Uploaded attachments keep their original filenames on download, including spaces and Unicode characters.
Inbound file cards also show readable fallback names when the stored reference
uses percent encoding or a generated UUID suffix. Explicit filenames and the
underlying file links are unchanged.
Document cards show a labeled **Download** action without hovering, both in the
transcript and in the **Files** panel when no preview is available.
Uploaded images also retain their names in accessible transcript image and image-viewer labels after sending and reloading; descriptive alt text takes precedence when provided.
Select **Open** on an uploaded text attachment to read it directly in the **Files** side
panel. Plain-text attachments, CSV, and JSON preserve line breaks and indentation.
CSV attachments open as tables with the first record as column headers. If the
file declares `text/csv; header=absent`, every record appears as a data row.
Use **View raw text** to see the original CSV. Files with malformed quoting or
more than 10,000 cells open directly as raw text.

Markdown attachments render as documents with interactive code blocks. When an
open attachment refreshes with unchanged text, its code blocks keep your
expansion and wrapping choices after loading.
A different attachment or changed text starts with fresh controls. Long previews
scroll inside their file tab; switching tabs preserves your reading position. HTML files
(`.html`, `.htm`, or `text/html`, including MIME parameters) render as a sandboxed
page by default. **Source** and **Preview** share the same filename tab and slim
toolbar. Same-origin HTML attachment previews accept UTF-8 content up to 2 MiB;
other text attachment previews remain limited to 256 KiB. Unsupported, external,
oversized, or unavailable attachments keep their original **Download** action. Cross-origin HTML attachments are download-only.

Relative file links in a chat attachment offer **Browse files** so you can explicitly
choose an accessible file from **Files**. The conversation and attachment tab stay
open. Attachment links do not identify an original folder or automatically select
a matching file; current workspace contents may differ from the delivered attachment.
**Cancel** keeps you in the attachment.

自包含的HTML可以在默认`scripts`沙箱设置下使用内联CSS和JavaScript。该页面运行在现有的独立源沙箱主机上，而不是在 Control UI 文档中。它不接收代理提示、工具或仪表板 API。全局 `strict` 设置禁用文档 JavaScript，同时保留相同的沙箱资源策略和后代框架限制； `trusted` 不允许普通 HTML 文件访问 Control UI 原点。外部资源仍然受沙箱默认内容安全策略的约束。

会话文件 HTML 预览通过同一会话读取边界从文件文件夹加载相关图像、媒体、样式表和脚本。这也适用于未保存的 HTML 草稿。每个资产请求最多接受 64 个引用，每个资产限制为 1 MiB，在进行 Base64 编码之前总共限制为 4 MiB。样式表获得一项针对相关 CSS `url(...)` 资源的额外资源请求；内联样式使用相同的资源处理。云存储库资产保留现有的 256 KiB 预览限制；停止的存储库仅公开保留的已更改的工件。字体和 CSS `@import` 保持不变，因此不会加载本地字体。作者为 `<base href>` 的文档保留其所有原始参考文献。丢失、被拒绝、不受支持或过大的资源保持不变，并在预览工具栏中生成一个紧凑的通知。附件 HTML 预览没有会话文件夹，并且不加载相关资源。使用 `defer` 加载经典脚本，在解析后运行，按文档顺序与非异步模块脚本一起运行，同时保留经典脚本全局变量。

Documents with an authored Content Security Policy use a separate, conservative
relative-resource preview path. Supported documents have one CSP meta element in
an explicit HTML head, before scripts and resource references, with these declarations:

```text
default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'none'; font-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'
```

`img-src` and `media-src` may additionally be `'none'`, `'self'`, or `'self' data:`.
The authored policy is preserved, and **Source** and **Download** retain the
original file bytes. The existing isolated sandbox loads permitted classic
scripts and stylesheets as unchanged external resources, retaining native
`defer` ordering. Its opaque origin still prevents
access to Control UI data and browser storage such as `localStorage`; an app that
requires that storage must use its original downloaded files.

This path admits at most 64 distinct relative resources, including the single
stylesheet resource round, under the same file-read and byte limits above.
Resource URLs belong to the issuing connection and selected preview, expire,
and stop serving bytes when the preview is closed or replaced, the source loses
read authority, or the resource content changes. Reopen Preview if a later load
needs a fresh URL. They provide no general filesystem or network access.

Modules, `crossorigin` or integrity-bearing resources, CSS imports and fonts,
authored base URLs, multiple or ambiguous policies, and other CSP directives or
source expressions are outside this first supported subset. Such documents keep
an explicit preview limitation and their original **Source** and **Download**
recovery; their relative assets are not silently converted to inline content.
The browser enforces CSP at the generated preview URLs. Apps whose behavior or
later policies depend on their original URL or origin should use the downloaded
files. Ordinary documents without an authored CSP retain their existing preview
behavior.

Authored in-page HTML links such as `href="#section"` scroll within the preview, including
in `strict` mode. Fragment navigation does not depend on the relative-resource CSP
subset above. This leaves the original file and **Source** unchanged; authored
base URLs, links targeting another window, and download links keep their behavior.

工作区文件读取和编辑保留其现有的256 KiB限制。成功保存后，“文件”会刷新其元数据，“审阅”会刷新其差异，而无需切换活动面板或清除当前的“文件”搜索。代码预览和编辑器按文件名命名，可通过 Tab 访问，包括只读预览。文件内搜索公布其结果计数。对于工作空间HTML， **编辑**、文件内搜索和显式`file:line`导航打开**来源**。切换回**预览**渲染最新未保存的编辑器文本而不保存它。切换视图可以保留编辑器、撤消历史记录和草稿；切换文件选项卡会保留每个文件的模式和未更改的页面状态。重新打开的未保存草稿可以直接保存**预览**，包括相同的冲突检测和**重新加载**/**覆盖**行动如**来源**。预览传输失败显示**重试**无需循环重试，并且**来源**仍然可用，包括当可选预览无法加载时。

**View raw text** opens a **Source** view that keeps Markdown notation literal,
including nested code fences. The raw-text action disappears while that view is open.
Decoded text artifacts use the same literal preview. **Copy code** preserves the
code's leading whitespace and final newline when present. Indented Markdown code
blocks also work at the start of a message and remain literal while streaming,
including blank lines within the block.

当关闭栅栏到达并且后面的段落流入相同的助理回复时，代码块会保留您的扩展和换行选择。替换消息、更正较早的内容或更改呈现选项会启动全新视图。先前更改 Markdown 的引用也可以重置视图。当后面的块到达时，完成的列表也会保留在缓存中；松散或嵌套的列表延续保持在一起，直到列表结束。

Browser tool calls keep their normal expandable results without automatic page-preview cards. Visiting a page, including an X or Twitter post, does not add a card to the conversation. Links, media, and widgets deliberately included in the assistant’s reply remain visible.

如果浏览器拒绝文本剪贴板写入，则启动另一个文本或图像副本会取消其延迟回退。在流式处理和美人鱼图期间替换了代码块，其源更改也取消了回退。这不会取消浏览器已接受的本机剪贴板写入。

### <a id="markdown-tables"></a> Markdown 表

Markdown tables wrap headings and cell text to fit the conversation. On wide desktop
panes, top-level assistant tables stay at the reading width when their content fits
and use extra space only as needed, without widening the surrounding prose or
borrowing the space reserved for an open Details panel. Long
cells wrap within the pane limit; genuinely dense tables still scroll horizontally.
Short values such as byte counts stay intact beside long filenames or hashes, including on mobile.
Faded edges indicate hidden columns on that physical side, including in right-to-left locales.
Table controls appear below the table. Wide desktop tables use compact icon-only
controls; mobile and phone-landscape views retain larger touch controls and a visible
**Expand table** label.
Ordinary inline tables grow vertically instead of adding a vertical scrollbar.
**Copy table** copies tab-separated cells, and **Expand table** opens a larger view
with a sticky header. If copying fails, the button clears any earlier success checkmark. In Chat, workspace
file and session links work in either view, including Enter and Space keyboard
activation. Following a link closes the expanded view so you can use its destination.

**Ask OpenClaw** 面板支持表格滚动、复制、扩展和 Web 链接。单击或 Enter 键即可打开其会话链接。空间不会激活这些链接，工作区文件引用也不会打开预览。

### <a id="mermaid-diagrams"></a> 美人鱼图

在聊天中使用 `mermaid` 隔离代码块。 Control UI 自动将其呈现为图表：

````markdown
```mermaid
flowchart LR
  accTitle: Message delivery
  accDescr {
    The Gateway sends each accepted message to a Worker.
    The Worker saves the result in State before delivering the reply.
  }
  Gateway --> Worker
  Worker --> State
```
````

When writing diagrams, including agent-authored replies, include a short `accTitle`
and a plain-language `accDescr` explaining the relationships or outcome. Mermaid
supports both `accDescr: A one-line description` and the multiline form above.
The Control UI uses the title as image alternative text and associates the
longer description with both the inline image and expanded image through an
invisible text alternative. No caption is added below the diagram. Metadata is
treated as text, not HTML.

Describe the meaning, not just the shapes. Source code is not a substitute for a
text equivalent. Without `accDescr`, the image keeps its title without an added
notice. For diagram types that do not support Mermaid
accessibility metadata, include the equivalent explanation in the surrounding
message as well.

Click or tap the diagram to open the image viewer with zoom. With keyboard
focus on the diagram, press **Enter** or **Space**. The **Diagram options** menu
in the top-right corner still lets you switch between the diagram and source
or choose **Expand diagram**.
The copy button appears on hover or keyboard focus and stays visible on touch
screens. It copies the original Mermaid text.
Diagram colors and fonts follow the current UI theme. Mermaid source is rendered
by Pele in the Control UI and native apps; its layout can differ from Mermaid.js.

未完成的流栅栏仍作为代码可读。当关闭栅栏到达或响应完成时，渲染开始。无效或过于复杂的图表会使其源代码可见并出现错误；更正语法或简化图表。图表源无法运行脚本或单击处理程序、加载外部图像或将自定义 CSS 添加到 Control UI。

Renderer loading or timeout errors instead suggest reloading the dashboard and
checking proxy authentication. The renderer runs in an isolated frame, so its
`assets/pele.min-*.js` and `assets/frame-*.js` requests do not send `SameSite=Lax`
or `SameSite=Strict` cookies. Behind a cookie-authenticated reverse proxy, those
static asset URLs must be reachable without those cookies, including under any
configured `gateway.controlUi.basePath`. Check the browser Network panel for
blocked requests or redirects to a login page. Keep authentication on the
dashboard and Gateway APIs; any proxy exception should cover only these static
renderer assets. Reload after correcting the asset access rules.

## <a id="hosted-embeds"></a> 托管嵌入

助手消息可以通过 `[embed ...]` 短代码以内联方式渲染托管的网页内容。iframe 沙箱策略由 `gateway.controlUi.embedSandbox` 控制：

<Tabs>
  <Tab id="strict" title="严格的">
    禁用托管嵌入中的脚本执行。
  </Tab>
  <Tab id="scripts-default" title="脚本（默认）">
    允许交互式嵌入，同时保持源隔离；对于独立浏览器来说通常足够了 games/widgets.
  </Tab>
  <Tab id="trusted" title="值得信赖的">
    在 `allow-scripts` 之上添加 `allow-same-origin`，用于有意需要更强权限的同站点文档。
  </Tab>
</Tabs>

```json5
{
  gateway: {
    controlUi: {
      embedSandbox: "scripts",
    },
  },
}
```

<Warning>
仅当嵌入文档确实需要同源行为时才使用 `trusted`。对于大多数 agent 生成的游戏和交互式画布，`scripts` 是更安全的选择。
</Warning>

默认情况下，绝对外部 `http(s)` 嵌入 URL 会被阻止，专用 [YouTube 视频卡 ](/web/control-ui/chat#youtube-videos) 除外。如需让`[embed url="https://..."]`加载其他第三方页面，请设置`gateway.controlUi.allowExternalEmbedUrls: true`。

Widgets created by `show_widget` load through the authenticated Gateway connection in every sandbox mode, including while settings are loading. In `strict` mode, their content remains visible but scripted interactions are disabled. Authenticated conversation readers, including guests, receive the configured sandbox policy without needing general operator read access. Bootstrap does not grant access to plugin modules or configuration settings that their scopes do not allow.

Widgets that are no longer available keep their error visible instead of reloading on later chat
activity or when their chat row remounts. Reload the page or ask the agent to
recreate the widget. Temporary loading failures retry up to five times with exponential
backoff; after that, the error offers a manual **Retry**.

当实时小部件进入助理的最终回复时，Chrome 和 Edge 133+ 和 Firefox 144+ 保留其播放和本地交互状态。没有原子 DOM 移动的浏览器（包括 Safari）会在该移动期间重新加载小部件。

当小部件加载时，微妙的闪光会保留其空间，而不显示加载文本。启用减少运动后，占位符保持静止。

核心 [`show_widget`](/tools/show-widget) 工具直接通过工具调用呈现独立的 SVG 或 HTML。浏览器和支持的本机聊天客户端宣传 `inline-widgets` 网关功能，并且生成的 Canvas 文档在聊天历史记录重新加载时仍然可用。 Discord 活动等频道插件可以在同一工具后面注册上下文演示者。没有合格演示者或内联客户端的渠道发起的运行不会收到它。

### <a id="youtube-videos"></a> YouTube 视频

助手可以直接在回复中嵌入 YouTube 视频：

```text
[embed url="https://www.youtube.com/watch?v=VIDEO_ID" title="Trailer" /]
```

Control UI 显示缩略图和 **Play** 按钮。仅在用户按下 **Play** 后才加载播放器；不需要 HTML 小部件或媒体下载。当视频无法内嵌播放时，YouTube**链接上的**Open 仍然可用。

支持的 HTTPS 链接包括 `youtube.com/watch?v=...`、`youtu.be/...`、YouTube、`shorts`、`live` 和 `embed` URL 以及 `youtube-nocookie.com/embed/...`。保留 `start`、`t` 或 `#t` 中的开始时间；不相关的 URL 参数将被丢弃。

The dedicated card recognizes YouTube video URLs independently of
`gateway.controlUi.allowExternalEmbedUrls`. It does not enable arbitrary nested
iframes in `show_widget`. With `gateway.controlUi.embedSandbox: "strict"`, the card
offers the watch link without loading a player. Other chat surfaces should use a
regular YouTube link; the card is a Control UI feature, separate from native inline
widgets. [Public conversation links](/web/urls#public-session-transcripts) show the
video as a plain link without loading the player or thumbnail.

缩略图从 `i.ytimg.com` 加载，在播放前与 Google 联系。激活后，播放器从 `www.youtube-nocookie.com` 加载。它的帧仅发送 Control UI 来源作为引用者，从不发送聊天 URL 或查询字符串； YouTube 要求该源允许嵌入播放。直接视频附件和 HTML 小部件媒体保留其现有行为。

## <a id="session-details"></a> 会话详情

Use the header’s **Panels** control to open session tools such as Files, Terminal,
Browser, and Side chat. Switching panels preserves the conversation and its draft.
Session actions remain in the **⋯** menu.

On desktop, **Details** opens session information beside the current content.
On mobile, tap the conversation title to open **Details**. Details and Panels share
one sheet: use its **Details** and **Panels** controls to switch areas, and **Back**
to return from a nested page. Expand or restore the sheet to change its height.
Closing the sheet hides it without clearing the conversation or its draft.

**Details** brings session context and task progress together beside the conversation.
On wide chat panes it opens automatically as a docked right-hand column, with
the transcript and composer centered in the remaining space. Docking uses the
space left after navigation, split panes, and other panels—not the window width
alone. Details and the Home agent sidebar can both stay open if the remaining
chat pane fits its default reading column and Details. The column scrolls
independently and never covers the conversation. On desktop, when a session has
no details to show, the **Details** button and column stay hidden, leaving the
full chat pane for the conversation.

当窗格变得太窄时，自动打开的详细信息会折叠。选择 **Details** 将其作为较窄屏幕上的覆盖层打开。明确关闭它会使其保持关闭状态，同时对话保持打开状态，包括通过进度更新、调整大小和暂时隐藏其窗格。选择 **Details** 重新打开它。

Details groups the available environment, context, people, pull requests,
subagents, automations, outputs, and task progress. Expandable sections keep
independent disclosure choices and use the same actions and data as their panels.
Attached automations appear only when the connected account can read automations;
accounts with session-only access do not request that inventory.
Running and scheduled states update from automation events. If an inventory
refresh is already running, later changes share one follow-up refresh.
Compact activity controls can open related details without duplicating the full
lists above the composer. The mobile **Publish PR** control appears only for an
undismissed branch with publishable work or a retained publication result or
recovery state. An empty workspace or account discovery alone does not show it.

Subagent rows in the panel show elapsed time once the child starts.
Queued rows have no elapsed label; finished work stops at its recorded end time.

The progress header shows the current step, not a completed-step total. On desktop,
its options menu stays available when the card is expanded or collapsed and contains
**Refresh task progress** and **Hide this card**. Hiding the card does not stop
the task. Clearing saved progress for everyone is a separate menu action.

The desktop options also include **Don’t show task progress again**.
This turns off the existing browser-local **Show task progress cards** preference
and offers **Undo**. It hides the chat card without stopping work or deleting saved
progress. The saved progress remains available in Details, dashboard progress
widgets, and session hover previews.
On mobile, open **Details → Task progress**, then use **Show in chat** in the
bottom-right **⋯** menu beside Refresh to hide or restore progress in chat. This
controls the same preference as **Settings → Appearance → Chat → Show task progress
cards**. Hiding it keeps the saved progress available in Details; new activity,
refreshing, and navigation do not turn it back on.

## <a id="chat-transcript-layout"></a> 聊天记录布局

在页脚保持固定的情况下，在编辑器或其周围空间上使用鼠标滚轮或触控板滚动对话。持续的通知和作曲家在文字记录下方保留自己的空间；会话上下文和任务进度可在 **Details** 中找到。当内容溢出时，长草稿、详细信息部分和菜单会保持自己的滚动。在页脚的边缘，轮子继续进行对话。在触摸设备上，滑动脚本或页脚即可滚动该区域。

当图像或其他消息内容完成调整大小时，最后向下滚动会将最终回复保留在编辑器上方。向上滚动会保持您的阅读位置。

Task progress cards are enabled by default. Toggle **Show task progress cards** in
**Settings → Appearance → Chat** to hide or show the card in chat in this browser.
Saved progress remains available in Details. Hiding the chat card does not stop agent work or clear saved progress.

开放细节并不耦合两个部分的披露状态。发送消息、运行完成和进度更新在显式关闭详细信息或重新打开用户折叠的卡片后不会重新打开详细信息。请参阅 [ 任务进度卡](/tools/progress-card#where-the-card-appears) 了解卡的生命周期和首选项行为。

流式输出和布局调整保持阅读模式完好无损。当您结束或接近结束时，新消息和回复会将文字记录固定到最新内容，包括从其他浏览器、设备、频道或自动化启动的回合。键入预览会保留此跟随状态。随着传入内容的增加，向上滚动会暂停跟随并保留您的阅读位置。滚动回到末尾，选择 **Latest**，或从此窗格发送消息以继续关注。助理文本在流式传输并成为保存的历史记录时保持可见，没有回复条目淡入淡出或滑动。提交的提示向上滑动一次，不淡出；在作曲家和新行确定其布局后，平滑的发送滚动开始。减少运动会禁用提示滑动和平滑滚动。

将鼠标悬停在外部 Web 链接上，或使用键盘将其聚焦，即可查看其页面标题、描述和社交图像（如果有）。 GitHub 存储库和公共登陆页面链接使用相同的卡；问题和拉取请求链接保留其专用预览。该卡使用 OpenClaw 的主题，并包含 **在浏览器中打开**。按 Esc 键将其关闭。没有元数据的页面保留链接标签和目标。触摸点击可以正常打开链接。 GitHub 登录、帐户和个人资料链接不会触发页面预览。这些匿名预览尊重 **自动获取链接 Favicons** ；请参阅 [ 请求和隐私详细信息 ](/web/control-ui/security-model#content-security-policy)。

当完成的回复的 Web 链接与同一运行中记录的 `web_search` 或 `web_fetch` 结果匹配时，可以显示紧凑的 **Sources** 条带。选择标题和域名卡片预览其**搜索片段**或**页面摘录**，然后使用**开源**打开录制的页面。预览重复使用检索到的内容，而无需再次获取页面。站点图标使用现有的 **自动获取链接 Favicons** 首选项和网关图标加载器，在禁用或不可用时显示地球仪。会话链接和 GitHub 问题或拉取请求链接保留其专用预览，而不是再次出现在源条中。仅引文结果保留链接并显示 **无可用摘录**。未引用的结果、失败的工具和其他运行的结果不包括在内。源卡需要在记录中运行标识并遵循工具活动可见性。当运行处于活动状态或转录搜索正在过滤消息时，它们会被隐藏。

In completed dashboard turns answered by OpenAI models, commentary the model labels as
such, reasoning-only messages, and tool activity can share one **Worked for…** disclosure
above the answers. Assistant text without a commentary label, such as text before a
tool call on Chat Completions transports, stays visible below the disclosure.
For other models, mixed-model work, or history that does not identify the model,
there is no turn-wide disclosure: text and tools stay inline. Switching the selected
model does not change earlier turns. Tool names and tool grouping are unchanged.

Expanding **Worked for…** shows the activity in its original order; explicit answer segments and delivered visual
results stay visible below it. Images returned for tool inspection remain inside
that tool's activity instead of splitting the completed response. Browser tab
previews keep their execution order relative to those visible results, so a page
opened after an inline widget appears after that widget.
Speech bubble view keeps commentary in place; contiguous tool activity uses its own
activity disclosure instead of the **Worked for…** rollup.
Failed tool results after the last answer stay visible outside
the disclosure until a later answer follows them. This is display grouping, not a
change to stored history. Live turns, search results, and turns without an answer
stay expanded. So does a turn that handed off with `sessions_yield`, whether it
is waiting, has resumed, or never did: its activity stays in place, and once it
resumes the closing line reports the request. User messages,
forwarded inputs, and structural markers remain boundaries for grouping.
Selecting the author's name on a reply's **Replying to** line scrolls to the
original message and briefly highlights it, first opening its containing
**Worked for…** group when the original sits inside one.

在宽桌面窗格上，对话位置栏提供消息的键盘快捷键。在从右到左的界面语言中，导轨使用右侧装订线，其预览向对话打开。 Tab 在当前消息处输入，如果当前没有消息，则在第一个标记处输入。 ArrowUp和ArrowDown移动焦点； Home 和 End 转到第一个和最后一个标记。按 Enter 或空格键跳转到焦点消息。 Tab 或 Shift+Tab 一步离开导轨，Escape 关闭预览并将焦点返回到记录。在拆分视图中，Escape 会先处理聚焦窗格，然后再处理另一个窗格中的悬停预览。聚焦标记也会显示其预览，而无需跳转到消息。更改拔模高度或进入目标模式可以保持导轨的滚动位置稳定。导航和键盘焦点仍然显示所选标记。

The chat transcript uses a centered readable frame aligned with the composer. Assistant and tool output stay left-aligned while your own messages stay right-aligned inside that frame. In multi-user sessions (for example a group chat relayed from a channel plugin), messages from other attributed participants render left-aligned with the author's avatar, name, and a stable per-identity color, so only the signed-in viewer's messages read as "mine". A reply can carry one "Replying to" line with the author's avatar and name, and no message excerpt. Assistant replies show it when they answer an older message, or when the conversation is shared: two or more people appear in the session participants or anywhere in the transcript, including messages hidden by search or not yet loaded. A reply in a one-to-one conversation that answers the prompt of its own turn shows no line. The line appears only once its origin and author are known, from a loaded message, a fetched original, or a reply snapshot that names its sender; until then, or when the author stays unknown, it is omitted rather than guessed. A reply to the current message resolves only through the run that prompt started, so legacy, mirrored, or ambiguous replies without that link show no line. When the original is confirmed deleted or inaccessible, the line shows "Original message unavailable" without an avatar or link, after the sender's name when the snapshot names it. A line whose row is reserved while the original is fetched never changes height: it fills in place, and a lookup that cannot reach the Gateway keeps the row reserved until a new connection retries. One exception is a shared conversation where the fetched original has no sender metadata and no reply snapshot names its sender: the author stays unknown, so the line ends hidden and its reserved row is released when the answer arrives. On desktop, the agent avatar stays at the top of attributed reply groups, with a short curved connector running from behind it to that line. On narrow screens, agent and participant avatars beside messages stay hidden to preserve content width; a small reply arrow introduces the line instead of the connector, while the author's avatar remains visible. Your own replies keep the line inside the bubble. Select the author to scroll to and briefly highlight the original. System entries such as local slash-command output render as centered notice rows without an avatar. A graceful restart appears as the ordinary resume input and resulting turn. It adds no restart-recovery banner or interrupted-input notice. Ordinary failed sends and cancelled delivery keep their explanations.

Images and video previews in your own messages appear above any accompanying text, without a surrounding bubble background. Select **Play** on a video attachment to watch it in chat, or download the original from the attachment card. Compatible QuickTime recordings play from a streaming MP4 copy without re-encoding. Chat shows a preparation status only when the Gateway still needs time to make the video playable. If a preview cannot load, the attachment card remains available. Hovering media leaves that layout unchanged, and the text keeps its normal bubble color, including any per-identity tint. Assistant videos retain their inline player. Expand a video to sweep through assistant videos in the same turn with the previous/next buttons or Left/Right arrow keys. On touch screens, swipe the video picture or surrounding space left/right; the bottom native control strip remains available for seeking. When the video player itself has keyboard focus, its native playback shortcuts take precedence. Navigation stops the previous clip, and closing the viewer stops playback and returns focus to the original control. Videos from another turn or session are not included.

图像在可用或预览加载时使用普通的浅色微光。需要明确许可的图像会保留一张紧凑的 **Allow image** 卡，直到您选择允许为止；不可用的图像保留其状态并重试控制。

托管图像预览为高密度显示保留了足够的细节。打开图像图块以立即在图像查看器中检查它；加载原始预览时，缓存的预览保持可见，并在原始预览准备好后立即替换。重新打开图像会重复使用缓存的原始图像。如果加载失败，预览仍然可见。当邮件包含多个图像时，请使用 **上一张图像** / **下一张图像**、左右箭头键或水平滑动来浏览该邮件的图像。导航在任一端停止并在从右到左的布局中反转方向。捏合或使用缩放控件来检查细节；拖动或按住 Shift 键的同时按箭头键可平移缩放的图像。键盘快捷键对话框列出了这些控件。按 Esc 键，选择 **关闭图像预览**，或单击图像外部以关闭并将焦点返回到您打开的图块。

内联音频播放器支持使用箭头键进行五秒搜索，包括当搜索滑块具有焦点时。滑块宣布当前时间和持续时间。

当任务继续时，附加到助理进度消息的图像会内嵌显示，并在重新加载对话后保持可见。任何网关所有者启动的运行都会保留进度附件，包括聊天发送、重新启动恢复和内部调度。远程附件 URL 不需要文件扩展名：网关检测媒体类型并通过用于最终回复的相同经过身份验证的媒体路径提供预览。文件保留其文件卡。

会话记录中保留的计算机屏幕截图也会作为图像预览加载，包括重新加载后。打开预览会在图像查看器中显示保存的屏幕截图。 Control UI 通过经过身份验证的工件访问检索像素；计算机观察结果不会自动作为传出附件发送。仅包含遗漏元数据的历史条目将 **O 保留在历史记录** 卡中。

在自动可见回复模式下，这包括模型撰写的评论中提交给转录本的独立 `MEDIA:` 行，而不仅仅是最终回复。只有在转录挂钩之前捕获并保留在该评论中的参考文献才符合资格；添加钩子的引用仍然是文本，正常的媒体访问和实时 run/session 检查仍然适用。仅消息工具传递使用带有结构化附件字段的 `message(action=send)`。 Tool/plugin 输出和流式块有效负载还必须使用结构化字段。请参阅 [WebChat 注释兼容性 ](/reference/rich-output-protocol#webchat-commentary-compatibility)。

`sessions_send` 转发的消息呈现为左对齐语音气泡，消息上方有 **From** 属性行。已知发件人（包括当前代理）保留其代理身份。未知或未列出的发件人在气泡旁边或归因行中不会显示头像，并且不会保留空的内联头像空间。消息列与相邻消息保持对齐。选择链接源以打开其会话；将其悬停以查看会话进度。每个源会话都有稳定的气泡色调。没有已知源会话的转发消息会显示源代理（如果可用）或通用转发消息标签。接收代理自己的回复仍然是平面文本。

当会话中没有其他人类参与者时，您的名字会隐藏在您自己的消息下方。共享对话会保留发件人姓名，包括在搜索记录时也是如此。网络消息不显示“通过网络”标签；其他记录的客户来源仍然可见。

## <a id="run-transcripts"></a> 运行成绩单

打开会话以检查其记录的消息和工具调用。

自动化运行脚本与记录的运行保持关联，包括在删除其临时连续会话或自动化再次运行之后。如果记录的脚本不可用，查看器会报告错误，而不是显示较新的运行。在 **Automations 下选择** 查看记录 **→ 运行历史记录** 以读取确切的运行，而无需打开其临时会话。选择 **所有自动化**、打开另一个自动化或启动新的自动化将关闭运行查看器；刷新同一面板使其保持打开状态。

自动化运行查看器显示提供的脚本。核心会话记录目前每个文本块的字符数上限为 8,000 个字符；加载较早的消息不会恢复上限回复的丢失文本。

## <a id="conversations-stopped-for-review"></a> 对话已停止以进行审查

当提供商停止对话作为错位预防措施时，聊天将保留普通发送、排队输入和对话。 **审查结果** 打开可用的解释。如果提供程序和运行时支持继续，该对话框将显示确切的继续消息，并要求您 **确认结果并继续**。发送该请求会使聊天暂停，直到提供商接受该请求为止；刷新、另一次会话或较新的发现无法确认较旧的评论。

排队的消息在继续后仍保留。如果仍然需要，请单独查看并重试每一项。如果没有支持的继续，对话将保持停止状态。有关运行时支持和恢复限制，请参阅 [ 错位预防措施](/concepts/model-failover#misalignment-precautions)。

## <a id="chat-message-width"></a> 聊天消息宽度

宽屏显示器用户可以在 **设置→外观→聊天→消息宽度** 下覆盖文字记录宽度。该首选项保留在该浏览器的本地存储中。支持的形式包括普通长度和百分比，例如 `960px` 或 `82%`，以及浏览器支持的约束 `min(...)`、`max(...)`、`clamp(...)`、`calc(...)` 和 `fit-content(...)` 宽度表达式。无效输入显示错误并保留上次保存的宽度。清除该字段以恢复默认值。
