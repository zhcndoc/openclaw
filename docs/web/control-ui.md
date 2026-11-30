---
doc-schema-version: 1
summary: "Gateway 基于浏览器的控制 UI（聊天、活动、节点、配置）"
read_when:
  - "你想通过浏览器操作 Gateway"
  - "你想在不使用 SSH 隧道的情况下访问 Tailnet"
title: "Control UI"
sidebarTitle: "Control UI"
---

The Control UI is a small **Vite + Solid** single-page app served by the Gateway:

- 默认：`http://<host>:18789/`
- 可选前缀：设置`gateway.controlUi.basePath` （e.g. `/openclaw`）

`gateway.controlUi.enabled` 热门应用。禁用它以停止提供仪表板页面和资产，同时机器人和现有网关连接继续运行。重新启用以恢复服务；缺失的资产是在后台准备的。更改服务基本路径或资产根仍然需要重新启动网关。

During a Gateway restart, lazy views and background UI imports wait for the
server to return and retry in the open tab. Restarting the same build does not
require a page reload. If an update changes the UI build, the existing reload
recovery keeps unsaved work protected until it is safe to replace the page.

对于不匹配的 HTTP 路径，app-shell 回退将遵循请求的 `Accept` 标头。显式 HTML 拒绝（例如 `text/html;q=0, */*`）会覆盖更广泛的通配符，因此请求到达启动 `503` 或最终 `404` 响应。无标头和仅通配符请求保留浏览器导航回退。

它通过同一端口上**直接**连接到 Gateway WebSocket。

Chat portraits keep a fixed frame while images load. Previously verified
same-origin portrait URLs reuse the browser image cache within the admitted
operator's connection scope when using ambient authentication. Unknown URLs and
missing images share the avatar loader's requests and retry handling. Initials
remain beneath the image and are visible if it fails.

Transcript images reserve their preview space before loading. Remote images
without known dimensions keep a 3:2 frame while displayed, with the full image
fitted inside it. Previously learned dimensions size the next preview without
moving the surrounding messages when the image decodes.

Uploaded videos show a thumbnail or a compact Play card in chat. Choose **Play**
to load the player in place; scrolling past a video does not prepare or convert
it for playback. The player’s expand action opens the larger media viewer and
pauses inline playback. Leaving the conversation releases the player. If your
browser blocks automatic playback after conversion, use the player’s Play control.

Opening a transcript image or expanding a video shows a shared viewer for supported media in
the loaded thread, including inline Markdown images, your own attachments, and
earlier response turns.
When more than one item is available, use the visible previous/next buttons,
Left/Right arrow keys, or touch swipes to browse; the counter shows your position.
Older messages that have not been loaded are not fetched just to fill the viewer.

Optional surfaces follow the permissions granted to the current connection.
Session-only roles do not load the plugin UI catalog, Side Chat history, observer
visibility, or remote session-link titles. Side Chat is hidden, and session links
keep their locally available labels. MCP Apps discovery requires general write
access. The Gateway continues to authorize every request.

**Settings → Devices** displays the current device inventory while refreshing
configuration separately. Binding controls keep their own loading and error
state until configuration is available; a slow configuration read does not
hold the inventory page open. If a pairing request has no name, **Pending approval**
shows your saved device alias only when the device ID and public key match the
paired device. Otherwise it shows the device ID. You can copy the full ID from
the request in either case.

Device and command-approval panels build their contents when first opened, then
keep them mounted when closed so drafts survive reopening. Summary rows continue
to update while closed. Browser find-in-page searches panel contents only after
you have opened that panel.

Connections without general read access also skip CLI session catalogs, plugin
tool artwork, detailed usage reads, and the separate command catalog. Slash-command
menus retain permitted chat metadata or built-in commands without requesting a
catalog that the connection cannot read. Tool activities keep their standard
symbols and context meters keep the session's total token count. The context
breakdown and Usage page explain how to request access instead of offering a
retry that cannot succeed. Session creation and effective tool access still
follow their separate session scopes.

When a shared session's composer is disabled for your connection, it displays
the Gateway's reason and does not fetch a slash-command catalog. Owners and
other participants who can compose keep their session's command menu.

When the Gateway starts with `OPENCLAW_CONFIG_READONLY=1` or `OPENCLAW_NIX_MODE=1`,
its Control UI shows **Gateway configuration is read-only.** You can inspect the
configuration there. OpenClaw refuses changes to `openclaw.json` through the Gateway.
Use **Dismiss** to hide the banner in this browser for this Gateway. The choice
survives page reloads. A changed notice appears again. Dismissing the banner does
not enable configuration changes.

By default, the banner tells operators to update the configuration file or
deployment settings for this Gateway. To direct them to your own workflow, set
`OPENCLAW_CONFIG_READONLY_NOTICE` in the Gateway's startup environment. Its plain
text replaces the instructions after the read-only heading. End the notice with
a space and an absolute HTTP or HTTPS URL to add a **Learn more** link. For
example, `Edit the deployment manifest and redeploy. https://example.org/gateway`.

## Feedback and bug reports

Open **Help** from the sidebar account menu to **Report a bug** or **Suggest a feature**.
Connection and chat error notices also offer **Report a bug**. These links open the
matching public GitHub issue form; they do not submit an issue.

Only the issue template and a fixed **Control UI** title are prefilled. OpenClaw does
not attach error text, diagnostics, logs, conversations, configuration, identifiers,
credentials, or private URLs, and the links suppress the browser referrer. Review
anything you add before submitting publicly. Use [official support](https://community.openclaw.ai/)
for setup help and [private security reporting](https://github.com/openclaw/openclaw/security/policy) for security concerns.

## Answer an agent question

Agent questions appear above the message box. You can keep writing or queue a
follow-up while the question is expanded; sending a chat message does not answer
the question. Use its choices and **Submit**, or **Skip**, to resolve it.

<a id="edit-a-failed-message" />

## Rewind and fork

To edit a failed message, hover over your original message and choose **Rewind**,
or right-click it and choose **Rewind to here**. Confirm to load the message and
its attachments into the composer. Rewind replaces any draft already there.

Rewinding does not undo external actions. Rewinding and switching branches keep
the existing conversation and move only its active branch, so neither copies the
transcript. Both still read its history navigation, and a selection far from the
current branch is republished by background reconciliation, so their cost follows
the shape and size of that navigation rather than the stored message bytes.
Forking a conversation copies its history incrementally. If the selected message,
an individual event, or the history navigation metadata exceeds the safe memory
budget, that rewind or fork fails without changing the conversation; other
sessions remain available. Export the transcript to inspect it.

## Command palette file attachments

The command palette has **Search** and **Compose** modes, switched from the bar
along its bottom edge or with **Tab** from its main input, without losing text.
Search finds commands and sessions; Compose prepares a new background session.
While you are in Search, text of 60 characters or more, a second line, or a file
moves the palette to Compose; emptying that draft returns it to Search. Choosing
Search again keeps it for the current draft. An empty palette reopens in the
mode you last chose, not an automatic one. That choice is remembered in this
browser, including after a reload, when browser storage is available.
**Cmd/Ctrl+Enter** starts a new background session from either mode using the
current text and attachments; plain **Enter** still selects a search result.
**Shift+Tab** keeps normal focus navigation to the mode switch and session controls.

Open the command palette with **Cmd+K** on macOS or **Ctrl+K** elsewhere. Drop
images or files onto the palette, or paste images into its input, to prepare a
new background session without changing your current conversation or composer.

Each newly added attachment switches the palette to **Compose**, including after
you return to Search with an attachment still in the draft.
Add optional instructions, then send or press **Cmd/Ctrl+Enter**. The settings
button contains the agent and **Remember settings**. The adjacent project field shows
the current workspace; open it to choose a project or toggle **New worktree**.
A branch icon marks a new worktree. The model picker sits beside Send.
Dropping a file does not start the session by itself.
Files remain visible while preparing. If a file is rejected, an error toast
explains the failure and only that file is removed. You can manually start a
session with the remaining text and files; a rejected file cancels a pending
automatic start. File admission and size limits match the chat composer.

Closing the palette keeps unsent Compose text and attachments in memory for the
same Gateway and account. When files moved the palette to Compose, removing them
and clearing the instructions returns it to Search.
Reloading or leaving the app does not preserve this in-memory draft.

## Choose a session workspace

Open **Workspace** on New session to choose a saved project, a recent folder, or
a repository URL. The search/paste field opens immediately, even on short lists.

For a new worktree, type part of a branch name in **From** to filter the loaded
repository branches. The menu lists the default and current branches first,
then the most recently committed ones, and shows up to eight matches; names
that start with your text come first. You can still enter a custom branch, tag,
or commit, or leave it blank for the Gateway default.

Saved repositories show a repository icon and their `org/repo` identity when the
Gateway provides it. Search matches both that identity and the project display
name, so repositories from different organizations are easier to distinguish.
**Local projects** filters saved projects as you type. With GitHub search access,
type at least two characters and pause to see matching repositories. Use the arrow
keys and **Enter** to select a result, or paste a Git URL and press **Enter** to
select that repository directly.
When saved entries share a name and repository identity, the picker distinguishes
them by checkout path if the Gateway supplies it, or by project ID otherwise.
GitHub search results appear separately, without repeating repositories already
shown as local matches. If no local project matches,
the picker says so explicitly. Selecting a repository also shows its identity in
the workspace control.
Session-only connections receive the same read-safe repository identity for
projects they can already discover, without repository URLs, credentials, or host
checkout paths. This label does not grant access to private repository content.

Without `operator.write` (for example the `guest` and `contributor` roles), the
picker lists only agent workspaces and saved projects backed by public GitHub
repositories, and it hides GitHub search and repository URL entry. A saved
selection the Gateway no longer lists falls back to the agent workspace. See [Operator scopes](/gateway/operator-scopes) for the exact
rules.

## Create a nested session

Right-click a session in the sidebar and choose **New child session** to open an
empty, persistent child beneath it. The parent expands to show the new session,
and the Control UI opens the child conversation.

This does not copy the parent conversation or start an agent run. Use
**Advanced → Fork session** when you want a child with copied history. The
Gateway checks your write access to the parent before creating either kind of
child.

Imported conversations can remain grouped under their original session source,
such as Beam. After conversion, they use the normal session controls, including
rename, pin, and archive. Their child-session disclosure opens the normal nested
conversation tree; the source group does not require another import.

## Rename a session

On desktop, double-click a session name in the sidebar to edit it in place, or
click its name in the session header. The name is prefilled and selected. Press
**Enter** or move focus away to save, or **Escape** to cancel. Read-only sessions
cannot be renamed. A rejected sidebar rename keeps your text in place for correction.
The sidebar menu’s **Rename…** action still opens its dialog.

## Automatic session names

New Dashboard conversations receive a title from their opening task. Later messages
keep that title. Only an explicit rename by you or the agent through `sessions.patch`
changes it. The open conversation URL updates when its name arrives or changes,
without reloading the page or adding a browser-history entry.

## Temporary disconnections

When the connection drops, the Control UI keeps loaded catalogs, automation
editors, Memory Import selections, Activity history, Dreaming results, approval
queues, and open board and portal documents in memory. A transport interruption
does not reset those page-local drafts. The connection indicator at the bottom
left shows the connection state; retained data may be out of date until reconnect.
While automatic reconnection is running, the indicator shows **Reconnecting…**
with the sidebar's standard spinner and without a Retry button. **Retry** remains available when automatic recovery stops.
A required page refresh keeps its separate refresh action.

During an update, a protected conversation link waits for its selected agent's
read readiness before serving the refreshed app. Access is checked again after
that wait. If preparation outlasts the browser request or the connection fails,
the existing reload or login action remains available; the wait does not grant
access to an unavailable conversation.

A saved chat can restore its archived or read-only composer and parent breadcrumb
while reconnecting. These saved display facts never authorize actions; live session
state replaces them when the connection returns. If a temporary transcript or
live-message subscription failure exhausted its retries, returning to that chat
starts a fresh read attempt. Access denials are not retried automatically, and
returning to a chat does not resend messages.

If a chat side panel fails to load, its Close control remains available independently of the failed panel. Closing it keeps the conversation and its draft in place without reloading the page. Retry still respects unsaved work that blocks document reloads.

Gateway actions, including saving edits and approving requests, require a live
connection. Reconnecting refreshes retained data without automatically replaying
those actions. Memory Import keeps explicit deselections when refreshing its
plan. Session rename and new-group dialogs keep typed text across a temporary
disconnect; failed submissions stay open for review and retry.

Switching Gateway or account, signing out, or losing access clears the affected
data and drafts. This retention does not add offline persistence or guarantee
that page-local drafts survive a reload or closing the tab.

## <a id="browser-requirements"></a> 浏览器要求

在 Safari 26.2 或更高版本上使用 macOS 26.2、iOS 26.2 或 iPadOS 26.2 或更高版本，或者最近发布的 Chrome 或 Firefox六个月（截至 2026 年 10 月，Chrome 147+ 和 Firefox 150+）。嵌入式 Web 视图需要相同的浏览器功能。

缺少所需覆盖功能的浏览器会在仪表板启动之前显示更新屏幕。在本机应用程序中，**在浏览器中打开** 在默认浏览器中打开当前页面。如果浏览器或操作系统也显示更新屏幕，请更新该浏览器或操作系统。

In **Settings → Appearance → Browser tab icon**, choose **Agent avatar** to use
the selected agent’s image with a centered circular crop. Activity badges remain
visible. Earlier saved square or rounded-avatar choices now use the same circle;
you do not need to reset your preference.

网关重新启动后，代理可能需要几分钟来准备其数据库。聊天视图显示“正在启动”，并且侧边栏在准备等待期间保持安静。当代理准备好时，两者都会自动重新加载；实际准备失败仍显示其诊断和修复说明。

If the New Session page fails during its initial render, the UI attempts one automatic page reload per browser tab. A repeated failure shows **Retry** instead of starting a reload loop. Automatic recovery is skipped if session storage is unavailable, the serving document cannot be reached, or unsaved work blocks reloading. Errors after the composer has rendered use in-page retry instead.

Reloading a previously visited chat restores the last settled sidebar while the Gateway reconnects. Pinned sessions, plugin rows, roster order, filters, and your display identity keep their places until live data is ready. The handoff waits for the session list and expanded child-session reads to finish or report an error; elapsed reconnect time alone does not replace saved rows. The footer still reports the current connection status. This browser cache is scoped to the Gateway and profile, expires after 30 days, and excludes incognito sessions. The same snapshot provides the saved session rows and routing defaults for the first chat header. Cached rows never authorize session changes. New session becomes available once the connected Gateway grants session-creation access, without waiting for cached rows to be replaced. Sidebar snapshot capture coalesces live updates during idle time and flushes pending changes when the page is hidden or left.

On a warm chat reload, browsers that retain the previous page during navigation can reveal the cached sidebar and conversation together. If that cached page is slow to prepare, the usual loading layout appears instead. Missing cached content, sign-in, and route errors release the loading view immediately.

When opened through OpenClaw ID, the Control UI waits for the Loader's live connection instead of restoring a previous sign-in's startup snapshot.

After the connection and saved conversation are ready, chat fetches updates while the rest of the page loads. A slow or unavailable cache keeps the normal loading path.

The saved sidebar also retains the session rows for its initial viewport, along with unread marks, activity and attention glyphs, pull-request badges, and the Inbox count. Reload starts at the top of the sidebar. Live facts replace this display projection together with the rows; pins outside the roster retain their saved presentation until their own details arrive. The Inbox button reserves its place while connecting.

In the Inbox, select an approval's session title to open the chat that requested it. Opening the chat leaves the approval pending.

The Online sidebar loads people's open and running session counts when you open it. Switching to Sessions or Pages stops those count refreshes; opening Online again loads current counts. Restoring a Sessions sidebar does not wait for Online counts.

Message reactions appear in a compact tab on the message bubble. Flat agent replies have no bubble, so their tab leads the row under the reply and stays in place while the name, time and actions appear on hover. Open the tab to see each emoji count, including in read-only sessions. Desktop Chat Details lists automations after session information and task progress so arriving automation results keep those sections in place. The mobile composer reserves one activity row so arriving task and subagent status does not move the transcript.

The desktop **Subagents** tab places nested subagents beneath the subagent that started them. Each row keeps its own activity and controls. Floating **Details** and the mobile list remain compact, direct-child views.

When a conversation has a saved Details snapshot, desktop task progress keeps its saved runtime presentation while reconnecting. Live reads refresh those values in place after the progress and child reads settle; the saved presentation does not authorize actions.

Saved desktop Details also restores session attribution, participant counts, and the branch/worktree row before live session facts arrive. Automations keeps its position while those facts refresh.

The saved Details snapshot also retains the running-process preview while reconnecting, so Processes does not appear later and push Automations down. Saved process rows cannot stop processes. Live process reads refresh the preview, remove finished processes, and hide it if access is denied.

A chat without saved history opens with up to 24 messages. Scroll up or choose **Show earlier** to read older messages, even if the transcript fits on screen. Find also loads earlier pages as you type. Reopening a chat can reuse its saved messages.

If the opening page has no visible messages, or a restored transcript does not fill the screen, the chat can load one older page automatically. It does not fill the backscroll buffer. A reader action checks up to three consecutive pages when entries are empty, overlapping, or hidden by display preferences; longer hidden intervals remain available through another action. Transient read failures retry within the existing one-minute history-recovery budget, honoring the server’s backoff. Permission denials are not automatically retried. The touch-friendly history control keeps keyboard focus during loading and ignores repeated activation. Failed reads show **Retry earlier messages** at that same boundary without removing the loaded conversation. The **Show earlier** label stays steady while reconnecting or loading. The control exposes its busy and unavailable state to assistive technology and ignores activation until ready.

Earlier history is offered only when the Gateway provides a cursor or a loaded transcript entry can anchor the request. Tool activity summaries do not prevent loading older messages. If neither boundary exists, the control stays hidden and automatic loading stops without an error.

GitHub item URLs and repository-qualified references such as `owner/repo#126` render as compact links. Use `PR owner/repo#126` for a pull request or `issue owner/repo#126` for an issue. References identified by keywords, such as `PR #126`, remain plain text without a repository qualifier. Project display names, the checkout, the project catalog, and other messages do not supply a destination. A standalone hash token that is also a valid hexadecimal color, such as `#126`, retains its color preview without a GitHub link.

GitHub polling uses conditional requests when GitHub supplies an ETag. Unchanged responses reuse parsed metadata without downloading the body again. Reuse is bounded and isolated by API endpoint and credential; every refresh still checks GitHub and the current access rules. Authenticated `304 Not Modified` responses do not consume GitHub’s primary REST rate limit.

The Gateway measures link-preview and CI check-detail cache freshness using
elapsed time. Adjusting the host's wall clock does not shorten or extend those
cache windows; existing connection, credential, and session access scopes still apply.

The cached transcript also preserves its conversation title and selected model label when the conversation is outside the saved sidebar page. You can type in the restored draft while the Gateway reconnects. The saved model control shows “Refreshing models…” and stays disabled until live catalog data arrives. Live session metadata replaces that display projection when it arrives. Reloading a full-UUID chat link can show that scoped cache while the Gateway confirms the route. Sending and restored queued messages wait for confirmation; a deleted or moved conversation replaces the cached view with the Gateway's result.

经过身份验证的同源重新加载包括文档中的共享显示设置以及您的个人资料的外观和侧边栏首选项。聊天在连接时使用此显示投影，而不加载完整的可编辑配置。其他选项卡的首选项更改会通过网关的现有通知进行刷新；设置页面和配置写入仍会加载完整快照。

保存的图钉标签在其详细信息刷新时仍然可见，即使这些会话位于第一个列表页面之外也是如此。不可用的引脚会默默消失，而不会删除其保存的快捷方式。到达一个显示框架内的侧边栏会话更新一起绘制。侧边栏刷新重用未更改的会话行，同时仍然接收当前计数、默认值和过滤器。当同一客户端保留其修订版本时，重新连接可以重用这些行；对可见成员资格或行事实的更改会返回一个新页面。

当缓存的对话重新加载时，内联小部件和 MCP 应用程序会保留其最后呈现的高度，因此加载其内容不会移动周围的消息。新的小部件使用其声明的大小，直到内容报告其高度。更改内容或不同的窗口宽度仍然可以调整小部件的大小。

On a dashboard reload, a saved widget with an unexpired view ticket can load its document while the first Gateway connection is pending. Dashboard view code starts loading alongside the route, without holding the layout or transcript. Panels restored from a saved session show their background for up to 200 ms before displaying loading shimmers; first visits show shimmers immediately. Gateway-backed actions still wait for the connection, and loading pauses if the Gateway goes offline. Expired tickets require a fresh ticket from the Gateway.

Fixed-height Board reports render their content as you scroll near them, while reserving their full card size. Once loaded, reports stay mounted when you switch tabs. Auto-sized reports render immediately so their content determines their size.

脚本历史记录与浏览器缓存并行加载。未更改的历史响应将缓存的消息行和小部件大小保留在适当的位置。在显示其初始测量行之前，转录本会恢复其保存的阅读位置，或在末尾打开。一旦提交了所选的几何图形，测量的行就会变得可见，而无需额外的布局框架。

When saved row sizes match the current content, appearance, and pane width, the initial viewport and its nearby rows mount together. Rows without matching saved sizes are measured incrementally.

Consecutive informational system and model-fallback events appear as a collapsed **system events** row in chat. Expand it with a click, Enter, or Space to read the original events in order. An amber **Updates not delivered** summary stays visible when delivery needs attention; event counts do not imply a count of undelivered updates. Human and assistant messages, actionable notices, and search results remain separate. This changes presentation only, not retry or delivery behavior.

在连接恢复期间，Send 显示其繁忙状态，并解释为什么发送不可用，而无需在编辑器上方插入临时通知。

当网关报告重新启动或暂停时，自动读取确认和身份刷新暂停。待读确认在重复的会话更新之间共享。如果确认被拒绝，稍后的更新将尊重服务器的重试延迟并使用随​​机退避，而不是立即发送另一个补丁。

重新连接引导读取也会一起暂停：代理身份、会话订阅、会话组、待处理问题和会话列表。宣布的重新启动或暂停会保留这些读取，直到准备就绪或新连接恢复加载。如果在没有通知的情况下拒绝重新启动，则一次延迟探测会在至少一分钟后检查恢复情况，以防重新启动被取消。此机制永远不会重播写入操作。

代理身份在同一连接上的视图之间共享，并在配置或代理更改后刷新，包括通过网关保存的 `IDENTITY.md`，而不是在选项卡空闲时过期。重新加载选项卡以获取对工作区 `IDENTITY.md` 或头像图像文件的直接文件系统编辑。

如果网关的请求队列已满，自动侧边栏会话发现将保留当前行并重试最多 3 次，同时考虑服务器的重试延迟。持续失败显示“服务器正忙。请稍后再试。”其他操作可以立即显示此消息；稍等片刻，然后重试该操作。

当初始连接或路线加载时，微光占位符会保留聊天布局。主页和系统繁忙度直接在目标面板中打开，在内容加载时带有工作标题和关闭控件。短暂加载不会闪烁占位符；较慢的加载会在面板内显示占位符，加载错误会在同一位置提供重试。页面的其余部分仍然可用。拖动系统繁忙度标题栏可移动面板；该浏览器会记住它的位置。您还可以聚焦标题栏并使用箭头键（Shift 移动得更远）。 Compact/expanded 过渡动画短暂，尊重减少的运动，并将面板保留在窗口内。加载指示器尊重您的主题和简化动作偏好；网关启动进度在可用时仍然可见。

在自动侧边栏会话列表刷新之前加载选定的聊天。启动期间实时事件仍保持订阅状态，并且显式侧边栏操作仍然可用。后台列出了转录加载或报告错误后的恢复。接受的新会话立即刷新可见侧边栏，包括 **Involving me** 和所有者筛选器，无需等待聊天完成加载或客服人员完成工作。

A foreground create uses its reply to keep the confirmed title and an actionless current-session display row available independently of the sidebar refresh. This display row does not add the session to filtered membership or counts; those still come from the Gateway. The first message and run status appear from local submission facts and live events without waiting for the list refresh.

After the current page and transcript are ready, the browser can prepare code for
Pages, New Session, and common dialogs during idle time. In Chat, it first prepares
the effort picker, composer attachment menu, and side-panel launcher and layout menu.
Pointing at or focusing a navigation link, the Settings menu item, the command
palette button, the model picker, or a session or account menu button can prepare
that destination sooner. Warming Chat controls does not open panels or fetch their data.
Navigation preparation pauses while a page loads, the tab is hidden, or the
connection is offline, and respects the browser's Save-Data setting. Page data
still loads through its normal navigation flow. Hashed assets remain cached for
repeat visits without revalidation; an update uses new asset URLs.
The service worker owns [offline asset storage](/web/control-ui/offline-and-reconnect);
navigation hints also prepare modules for the open page. These hints take priority
over the worker's bulk download, which resumes after page requests settle.

If the selected session changes while its message subscription is being admitted, chat retries that read with fresh access checks for up to one minute. Saved replies load after the subscription succeeds, without resending your message. Switching chats or losing access stops recovery; a persistent failure leaves **Retry** available.

Opening a nested session from a **Waiting on** link, a direct URL, or browser history expands its owning sidebar group and session ancestors so you can see where the session belongs. Other branches keep their disclosure state, and ordinary refreshes do not undo a branch you collapse while staying in the same session.

On a page reload, the sidebar remembers branches you opened manually. Branches opened automatically for another chat start collapsed; the sidebar still reveals the path to the nested chat you're opening.

使用 **Snooze → 在会话菜单中选择另一个时间** 以选择浏览器本地时区中的未来日期和时间。成功暂停后，**Custom** 在其他会话菜单中显示确切的日期和时间一小时。选择另一个自定义时间来替换它；预设和撤消使记住的选择保持不变。浏览器为每个网关和登录帐户单独存储此选择，并在其过期或唤醒时间过去时将其删除。如果浏览器存储不可用，则该选择仅在当前页面中可重复使用。

Snoozing also hides pinned sessions from the Active sidebar until they wake. Their pins and relative order are preserved, and snoozed sessions remain discoverable with the **Snoozed** or **All** filter.

The chat header’s **Details** panel groups session information into collapsible sections separated by subtle dividers. **Environment** shows the workspace name, branch, worktree, execution device, and model. Absolute workspace paths stay out of the panel text and tooltips; use **Copy path** when you need the full path, copy the branch, or open **Show session files** to browse the workspace. The composer's context ring shows a compact usage breakdown, latest-run tokens, and provider plan limits. **View context** opens the complete report, Refresh, and compaction action in one side panel. Approximate usage keeps its `~` marker. **Changes** keeps pull requests, change totals, checks, and available publication actions together. Background tasks, automations, participants, and task progress retain their existing session-scoped actions. On wide conversations, Details docks beside the transcript; narrower conversations use a dismissible popover below the header. On desktop, use the **Details** toggle to open or close the panel; mobile keeps a close button inside the panel.

Session details share concurrent reads across the sidebar, chat, and resource panels. Returning to a session reuses its details on the same connection, including updates received through complete session snapshots. Incomplete updates, explicit refreshes, and reconnects fetch current details; failed reads remain retryable.

Sidebar pull-request indicators reuse the last known snapshot. Subscriptions acknowledge the requested sessions immediately; session preparation and fresh pull-request snapshots arrive through background updates. Recorded pull requests update when their receipts or session access and lineage change, without polling passive rows or rechecking unrelated audiences on owner-certified metadata-only updates. Delivery still checks each recipient’s current access. Opening a session, its progress card, or its Git activity requests current checkout facts; sidebar rows alone do not poll Git. Active panels detect branch and staged changes from Git metadata. Tool completion refreshes working-tree stats, with a five-minute fallback for edits made outside OpenClaw.

Successful GitHub publications appear in **Details → Changes** without an automatic assistant message. Publication failures and requests for confirmation appear as system notices in chat.

Changes summaries share identical concurrent polls and reuse unchanged checkout results when file metadata can establish freshness. Summary reads have a separate worker queue from full patches and PR statistics, with priority inside the shared Git child limit. Running Git commands still finish normally, and background work keeps making progress.

Environment change totals request counts without patches or branch history. Opening Review loads patches separately.

If session metadata takes more than two seconds to load, the Changes panel keeps waiting and polls again while that shared read finishes in the background. An empty pending response does not mean there are no changes. The completed diff still requires current session and workspace access.

When a checkout is too large or its Git layout cannot be validated cheaply, summaries reuse the last result for up to ten seconds before probing again. Missing or unavailable checkouts retry after one second. Full patches still require fresh revision validation.

Nested repositories remain separate from the parent checkout's file contents. Untracked repositories appear as directory entries, while tracked submodules report Git's change status. Unchanged results can be reused in both cases, including when the checkout uses an external `core.excludesFile`; editing that ignore file refreshes which files appear.

In the chat’s **Changes** panel, gutter chevrons fold complete functions, classes, and other language-supported multiline blocks within a file. Everything starts expanded, including edits. A folded placeholder shows the hidden line count and additions/deletions; click it to expand. Split and unified views share the same folds. The file menu offers **Collapse code**, **Collapse functions and classes**, and **Expand code**, separately from collapsing whole files. Incomplete source, omitted gaps, unsupported languages, and oversized previews stay expanded. Changing the patch resets code folds.

Session-start baselines omit SQLite databases and their WAL, SHM, and journal files, as well as hardlinked files. These files remain visible in checkout diffs even when unchanged since the session began; baseline capture never opens them in the Gateway process, preserving live database locks.

后台拉取请求比较使用本地 Git 对象，并且从不获取丢失的历史记录或 blob。如果部分克隆缺少比较所需的对象，则统计信息可能会保持不可用，直到获取这些对象为止。超时比较会跳过其相关检查，在没有统计信息或创建 PR 链接的情况下保持分支可见，并记录警告以获取存储库历史记录并重试。

侧边栏的 **Online** 列表显示带有头像存在指示器的紧凑人员行：纯绿色表示活动，琥珀色表示空闲，空心绿色环表示与活动不可用。名称保留在一行上，当空间紧张时，名称会在边缘消失。指示器、悬停卡和可访问的描述保留了活动的区别。每行末尾的一个紧凑组显示一个主题强调旋转器和运行计数，然后是一个小消息圈图标和静音打开计数。每个图标数字对都使用表格数字并保持其自然宽度，运行组和开放组之间的间隙更大。该小组位于右侧边缘；名称和计数共享文本基线，没有固定的数字列。静止时计数没有药丸背景，并带有解释性工具提示；悬停或键盘聚焦该行会显示出微妙的分组药丸，而不会改变内容。减少运动使旋转器保持静止。已知的零计数被省略。开放计数每个人拥有的、未存档的对话，您可以跨配置的代理访问这些对话，不包括隐藏的子代理、自动化、系统和 global/unknown 会话。当其自己的代理轮次执行或其委托的子代理保持活动状态（包括当父代理等待其结果时）时，运行会对每个对话进行一次计数。没有活动委派工作的排队直接轮次不计算在内。计数涵盖分页之前的匹配会话，并且不会随会话列表过滤器而改变。默认情况下，所有已连接的人员均保持可见，顺序依次为“活动”、“空闲”、“在线但活动不可用”。将鼠标悬停在 **Online** 块上或使用键盘将其聚焦以显示 **Filter & sort**；该操作在触摸设备上仍然可用。其紧凑的菜单使用现有的下拉控件：选择 **All** 或 **Running**，并按 **活跃人士优先**、**跑步会话** 进行排序， **会话总数**，或**名称**。鼠标悬停打开选择子菜单；选择一个选项会关闭菜单。计数排序将较大的值放在前面，将不可用的计数放在最后； **总会话数** 使用上面的打开计数，而不是生命周期历史记录。 **重置为默认值**仅在设置更改后出现在单个分隔符下方，并恢复默认视图。这些控制只能过滤或排序人员；它们不会更改会话列表查询或隐藏任一计数器。不可用计数显示没有占位符；行工具提示和可访问的描述将它们标识为不可用而不是零。刷新失败会保留最后的计数并发出重试通知。

人员悬停卡在打开时保持其 **最近会话** 选择和顺序稳定，因此后台活动不会移动指针或键盘焦点下的链接。重新打开该卡会选择最新的会话。时间戳保持有效，留下可见的、符合条件的名册的会话会消失，而不会用其他会话替换它们。 **正在查看**继续关注存在。

当浏览器选项卡隐藏时，侧边栏实时旁白会暂停，并在您返回时从当前活动恢复。选定的聊天和待处理的发件箱保留其单独拥有的订阅。

**我的会话** 和特定所有者选择列出了已配置代理之间的所有者会话，与您正在查看的聊天或工作区无关。当您切换代理时，即使所选聊天仍在加载，其他代理范围的侧边栏列表也会立即刷新。自动启动和重新连接刷新将继续等待该聊天准备就绪。

Sidebars apply live updates to loaded sessions without periodic list reads while ownership and list membership remain unchanged. Ownership changes, new sessions, incomplete event coverage, and broad invalidations still refresh the authoritative list. Matching views share the same managed query, and refreshes reuse retained row revisions when available.

在 **我的会话** 中，从切换器中选择一个座席会从列表中恢复该座席最新加载的活动对话，或者在未加载任何座席时打开其主页。代理未读指示器和主页活动使用相同的当前列表；家庭控件保持其单独的主会话行为。

侧边栏的 **未发送草稿** 铅笔覆盖已保存的文本、附件、回复和目标，包括在另一个选项卡中或重新加载之前保存的草稿，而无需重新打开对话。较新的编辑或清除始终会替换较旧的已保存草稿。隐身对话永远不会显示保存的铅笔草稿。发件箱注意标志还会对排队的邮件进行计数，其中包含连接完成恢复后需要查看的附件。

If this browser has saved drafts or messages that could not be restored to a chat, a **saved drafts** or **saved messages to review** notice shows their content and attachment names. Empty records are not counted. The original chat is named only when it can be identified from your available conversations. Choose **Review in this session** in a non-Incognito session with an empty message box and no pending messages; confirmation restores the saved copy without sending it. Messages with unconfirmed delivery stay paused—check the original chat before retrying. **Delete saved copy** asks for confirmation and removes only the saved draft, messages, and attachments shown together, not messages already sent to a chat.

启用侧边栏预览后，正在运行的会话会在会话名称下方第二行的进度文本旁边显示一个小的静态工具图标。标题行保持不变，工具名称仅在图标的工具提示和可访问标签中可用，而不是作为可见文本重复。紧凑的单行侧边栏和团队名册不添加工具图标或工具文本，因此工具更改不会移动列表。工具进度仅使用来自网关的显式公共进度文本，从不使用参数派生的元数据或原始命令输出。如果呼叫的进度被隐藏，则其显示的进度将被撤回。待决问题和其他关键状态保持现有优先级。现有会话指示器仍然是唯一的活动动画，并且当其实时订阅结束时，工具状态将清除。

实时旁白最多保留六个可见的正在运行的后台会话，加上打开的会话。最近的变化使该窗口保持稳定；当会话完成或离开可见行时，最近的合格会话将填充其槽位。重新连接会选择一个新窗口。

如果旁白订阅遇到可重试的失败或超时，它会使用随机指数退避自动重试，尊重服务器的重试延迟。侧边栏更新共享挂起的重试，而不是发送更多请求。当会话离开旁白窗口、选项卡隐藏或连接关闭时，重试停止；不可重试的错误等待新的订阅意图或连接。

失败的旁白版本使用相同的退避，包括隐藏选项卡时。如果再次需要会话，则会取消其排队的释放并安全地续订其订阅。关闭网关连接会取消释放重试。

关闭的终端、浏览器和桌面面板会在您打开它们时初始化，而不是在初始导航期间初始化。 Home/Ask OpenClaw 和系统繁忙使轻量级框架保持就绪状态，并推迟其对话或诊断内容直到打开。在整个加载过程中，Home 会保留其保存的停靠位置和大小。保存为打开状态的面板在重新加载后仍会恢复。设置不自动重新打开询问OpenClaw；它的控制和诊断操作仍然可以显式地打开它。

最小化并重新打开仪表板侧面板会保留已加载的 MCP 应用程序及其未保存的应用程序内输入，同时应用程序租用仍然有效。

MCP Apps and Canvas previews also retain their loaded frames through a connection
blip to the same Gateway. Gateway-backed actions pause until reconnection; they
are not queued for replay. MCP discovery keeps its last results while offline.
If an app times out during initialization, use **Retry** to load it again.
Changing Gateway, losing access, or selecting different content retires the old
frame and its local state.

Hidden retained chats defer command and model metadata refreshes until you return to them. Returning to a recently opened chat reuses its completed metadata on the same connection until a Gateway change invalidates it. Concurrent readers share the same request. Session events with an unchanged model-selection revision retain the model catalog, and session-only changes retain agent commands. Native sessions without a model-selection revision wait for a 2.5-second quiet period after ordinary patches before refreshing the catalog and session facts. Explicit model, account, and runtime selections refresh promptly. The Gateway publishes metadata changes when catalog or command inputs change; UI-only config changes retain both. Catalog and session lifecycle changes refresh affected model choices. Agent-specific catalog changes retain other agents’ cached choices and pending catalog requests. Repeated changes during a request share one trailing refresh instead of issuing overlapping requests.

Deleting a session refreshes the roster and invalidates that session's model choices without reloading metadata for unrelated chats. Session action menus build their contents when opened. Search keeps a pending model catalog read when its command cache expires; catalog change events still replace obsolete model reads.

Provider speed observations are tracked separately for each requested tier. Repeated identical responses retain the matching Fast or Ultrafast hint without refreshing every open chat's model choices. Recovery or expiry clears only the affected hint.

元数据刷新等待正在进行的模型运行时替换发布。模型运行时不可用的代理不会中断健康代理的命令或模型选择；当其所有者发布时，其元数据就可用。

The model picker searches across the full catalog, including models under collapsed
providers and **All models**. Use the Up and Down arrow keys in the search field to
move through results and Enter to select one. Large catalogs keep the same search
and keyboard behavior while rendering only the visible portion of the list.

新会话使先前获取的模型选择保持可选状态，同时其目录在后台刷新。在第一个目录到达之前，它不会将配置的默认值转换为模型选项。命令选项板模型结果使用相同的目录缓存，并且独立于较慢的搜索类别而显示。

提供商身份验证状态在视图之间共享，并在帐户更改后以及接近凭证警告或到期期限后刷新。没有过期的凭证不需要定期刷新。隐藏的选项卡推迟截止日期刷新，直到再次可见。

侧边栏每次连接都会加载一次自动化状态，并在自动化或配置更改后刷新。当选项卡可见时，失败的读取每分钟重试一次，并在成功后停止重试。侧边栏运行状况和自动化页面在宣布的重新启动或暂停期间刷新暂停，并在网关再次可用时进行更新。逾期警告会在当地截止日期之前提前发出，而无需轮询网关。隐藏的选项卡在可见时会赶上；返回到未更改的选项卡不会轮询自动化。命令选项板搜索在同一连接上重复使用其自动化清单，直到这些更改之一或重新连接为止。

In a session’s menu, open **View → Speech bubbles** to switch that conversation—including the main session—to two-sided bubbles. Your messages stay on the right and agent replies stream into bubbles on the left. The choice is saved per session in this browser; other sessions keep their own mode. Turn it off to restore the flat reply layout. In bubble mode, ordinary waiting appears only as **…**, without a status phrase or timer. Active work uses one compact bubble with its recorded purpose; parallel tasks share one bubble that expands into their current activity and session links. Click a work bubble to inspect its tool details. Approval and retry states remain visible, and finished work leaves an expandable receipt instead of animated dots. Agent reactions appear beneath the prompt they acknowledge, independently of the selected layout.

自动化输入显示为紧凑、折叠的活动行，而不是消息气泡。展开一行以阅读完整提示并访问其消息操作。即使多个作业在同一个对话中运行，每个自动化输入也保持独立。展开的 **From** 链接会打开该自动化的“历史记录”选项卡并突出显示原始运行；需要时从历史记录中打开运行记录。

思维、速度和上下文窗口变化在显示同一会话的窗格之间保持同步。当更改待定时，最新的选择仍然可见。被拒绝的更改将恢复最新确认的值。替换会话中的延迟事件会使当前记录和未发送的草稿保持不变。

While an agent works, completed commentary or preambles appear inline in the
conversation when the model and runtime provide them. Narration keeps its
formatting and position alongside tool activity; the working indicator remains
a separate status for execution, startup, or approval. After a session is idle,
a new run starts its own Working timer, including when it starts outside the
Dashboard; earlier tool activity remains in the conversation. **Keep commentary** in
the chat view menu controls whether commentary stays visible after the run,
not whether the active run’s narration survives a history refresh. Completed
dashboard turns collapse their narration and tool activity under **Worked for …**
above the answer, with durations such as **Worked for 2m 3s**.
Expanding it restores the sequence with the existing tool-call groups and shows
the total tool-call count. When no run duration is available, the heading reads
**Worked** rather than estimating from message timestamps. Failures and other
non-success outcomes remain visible even when collapsed, such as
**Worked for 2m 3s · 2 failed**.

仍在流式传输的助理文本保留在其运行的底部、保存的输出下方，并在保存后占据其转录位置。

While steering waits for a running tool, the message appears as an ordinary user
bubble. Waiting steers are delivered together, so one small **Send now** link
appears under the newest steer that can interrupt. Session writers can click it
to interrupt supported running tools and deliver the waiting steers sooner,
keeping the same agent run alive. The model receives a tool result explaining
the user interruption. The link sits in the slot the message's footer actions use
once it is delivered, so spacing stays the same. When nothing can interrupt, for
viewers without steer access, tools that cannot be interrupted safely, and
runtimes without tool interruption, the newest waiting message shows a muted
**Steering…** label instead; hovering it explains what the steer is waiting for.
A refused **Send now** returns the row to **Steering…** without a separate error.
Tools that cannot be interrupted safely include Code Mode aggregate tools and
native or remote backends, which do not support tool-only interruption.

接受的转向消息保留其保存的转录位置。较早保存的输出保留在消息上方；稍后的答案和实时输出出现在其下方，包括转向后继续进行相同的运行时。重新加载或重新连接不会将消息移至该运行的末尾。未保存的辅助文本仍然是一个活尾，直到保存的行替换它； UI 不会拆分或重写存储的助理消息。

连续的工具活动共享一个可扩展日志，包括在新的运行中恢复后台工作时。可见的消息、媒体和对话标记保留其位置并单独记录；实时响应文本和工作指示器保留在日志之外。分组仅更改演示文稿，而不更改文字记录。

会话间消息显示为来自 **活动行的紧凑** 更新，而不是聊天气泡。来自同一源的连续更新共享一行；其他消息和对话标记将它们分开。选择行以一步显示原始消息和时间戳，或选择源名称以打开该会话。搜索结果和回复导航会显示匹配的消息。这仅更改表示方式，而不更改存储的消息或运行所有权。

When an incoming message causes an unstarted tool call to be skipped, its card
and work summary show **Skipped**, including after reloading the conversation.
Approval blocks and tool failures keep their separate outcomes. A failed command
with a reported zero exit code still shows **failed** in its summary and expanded
result. Nonzero exit codes remain visible as diagnostics; captured output and
reported exit facts are unchanged.

Failed replies show one action at the right of the heading: **Open Models** when
the provider rejects the saved key or reports a billing problem, **Start a new
session** when the harness needs an update, and **Try again** otherwise. A compact
**Copy error** icon beside the title appears on hover or keyboard focus, and
stays visible on touch devices. **Details** appears only when the diagnostic
contains more than the visible summary. To change models, use the model picker
in the composer; retrying continues from the existing conversation without
replaying the original request. Internal updates that return no answer keep their
failed-run diagnostics without adding a retry notice to an already successful
conversation. User-requested missing replies and actual provider or storage
failures still show their failure notice.

Open **Panels**, then choose **Subagents** to inspect child runs, including swarm
workers. **Details** also lists the conversation's subagents and opens a selected
child. Both entry points support keyboard navigation. An empty conversation starts
with the panel closed. New running batches stay collapsed until you open the panel;
closing it keeps it closed for that batch.
Finished results stay open until you close them. While the parent waits on
subagents, the conversation keeps each child’s claw, name, and current activity
together in one clickable row. A single muted timer at the far right shows total
time since your message, including subagent waits, when that request is known.
There is no second status line above the composer. When the conversation uses
a fallback wait indicator instead of named child activity, its clock measures
the current idle interval from the parent’s latest recorded run end, independently
of loaded handoff history. Active children alone do not invent a wait for a
parent that has never run.
The panel loads all child pages automatically and groups running and finished
work, keeping children waiting on their own
descendants under **Running**. It shows elapsed time and available tool activity,
and opens each child's existing view-only transcript beside the parent. Running
rows show public tool progress when available, otherwise the current tool step's
purpose (such as an exec call's title) or the run's latest status summary, along
with the call count. When only part of a long history is loaded, the count is a
lower bound such as **40+ calls**. Avatar-free child transcripts do not reserve
empty avatar columns, and narrow panes use compact horizontal insets while wide
transcripts retain the reading-width limit. It does not add rows to the left
sidebar. Follow delegated work in the **Subagents** panel rather than a separate
inline task tracker. A directly
opened child page offers **Open parent session**. The `/subagents list`,
`/subagents info <id|#>`, and `/subagents log <id|#>` commands remain available.

Open **Processes** from the chat header's **Layout** menu or the side-panel **+**
menu to inspect the conversation's background exec commands. It is separate from
**Subagents**. Running and retained finished processes show status and elapsed
time. **Finished** starts collapsed; click its heading to expand or collapse the
list. Selecting a process opens its recent output. **Stop** targets that exact
process, not the parent conversation or another command with the same name.
Details and Processes panels viewing the same session share one observation and
refresh when its background processes change. Changes are batched over five seconds;
a safety refresh runs after a minute without an update. Hidden panels and browser
tabs stop refreshing. Output follows the process owner's temporary
retention limits; viewing it does not drain output waiting for the agent.

在聊天标题中选择会话的标题以对其进行重命名。输入保存名称； Escape 取消编辑。当输入法正在撰写文本时，Enter 和 Escape 会继续撰写。在保存或取消之前完成创作。一旦网关确认重命名，即使较旧的快照迟到，保存的名称在会话列表刷新时仍然可见。

Choose **Archive all** from a shared sidebar group’s options to archive its
unarchived sessions, including nested sessions that still belong to the group.
The confirmation shows how many sessions will be archived, even when the
sidebar hasn’t loaded them all. The group stays in place, and **Undo** cancels
the archive before it is saved.

打开组重命名和 **新会话默认值当网关重新连接或切换连接时，** 对话框将关闭。重新打开组的菜单以使用当前连接进行更改。

Personal sidebar sections have been retired. Their conversations are not deleted
or moved. If an older conversation is no longer visible in the sidebar, find it
in **Sessions** and use **Pin session** to keep it in view. **Move to group**
still changes shared group membership.

Dragging a session between shared sidebar groups updates its placement immediately. A successful
save keeps that placement even if the subsequent list refresh fails; the UI reports
the refresh error separately. If a connection failure leaves the save unconfirmed,
refresh and check the session's group before retrying. Other clients' newer group
changes still reconcile through session events.

侧边栏使未读的子失败在其祖先上可见。这些警告会指出失败的子会话，即使其父会话已完成或继续工作也是如此。选择警告以打开子会话并确认其失败；子代理聊天打开时不添加侧边栏行。

Choose **Create new agent** in the agent selector to open a name-and-avatar
dialog. Enter a name and choose or generate a Blobster avatar. On submission,
the agent appears first in the list and its own chat opens immediately while
OpenClaw checks that inference is usable. If the check fails, OpenClaw explains
the problem and does not create an agent. After verification, it saves the agent
and a greeting that uses its name, then asks you to choose one role. The agent
follows up by asking for more detail about your goal before helping. Every
message stays in that conversation; leaving and returning resumes the same
chat. Its stable internal ID can appear in the URL, but never as its display
name or subtitle. The latest created agent stays first after a reload.

The selector starts with **Create new agent**, using a plus-circle icon, followed
by **Show all** when multiple agents are available. Compact avatar-and-name rows
fill a bounded, scrollable list. Each row's settings gear opens that agent's
existing settings without switching the selected agent. Reopening the menu
brings the selected agent into view.

## <a id="download-files"></a> 下载文件

Files search is case-insensitive, including the Greek sigma forms `Σ`, `σ`, and
`ς`. Search comparison leaves saved filenames and file contents unchanged;
punctuation and spaces inside the query still match literally.

When a reply file in the current session is too large to attach, its card offers **Find in Files**.
This searches the current session's Files using the filename as a hint. Choose
the intended file by its folder, then use **Download file**. The search does not
select a same-named file automatically or grant access to a moved, deleted, or
restricted file. Existing attachment limits stay in effect.

Chat filename links first try the named path. If a bare filename is missing there,
the preview opens a nested file only when a complete workspace search finds exactly
one matching filename. Ambiguous or incomplete searches keep the missing-file error;
use an explicit path to select the intended file.

Viewing a shared conversation does not grant access to its host workspace files.
If your role requires a sandbox, those file links show a read-specific restriction.
Ask the owner to download and share the file, then attach it to your own session.
Creating a new session alone does not transfer the file or change access.

Links to managed attachments already delivered in the current chat open the saved
artifact in the file reader. Click the link or focus it and press **Enter** or
**Space**. The reader uses your current session access and the original retained
artifact, even when its attachment card is outside the loaded history window.
It does not recreate the file or read a same-named workspace file. If the artifact
is no longer available or your access has changed, the reader shows an error.
Reconnect and retry an offline link. If the attachment is unavailable in the chat,
ask the sender to share it again.

Opening a file collapses the file tree to make room for its preview. Use **Toggle
file tree** to browse another file, or **Show in Files** to reveal the current file
in its folder with the **All** filter.

The **Session files** group lists files the agent produced outside the project
tree together with the images and attachments in the loaded transcript. Use the
control beside its heading to switch between **List** and **Grid** and to sort by
**Default**, **Date**, **Name**, or **Type**. Default keeps the Gateway's file
order followed by attachments in transcript order. Date puts the most recently
modified files and most recently sent attachments first; entries without a
recorded time, such as artifacts, follow in default order. The grid shows image
previews once they load and large file icons for other files; untitled images
show their picture without a caption. The choice is remembered in this browser
for every session's Files panel. The project tree keeps its folder structure.

Use **Show in chat** beside an attachment to jump to the message that shared it.
If a transcript search is filtering the conversation, the jump clears the filter
so you can read the original message.

The **Review** file menu offers **Edit file** when the file reader confirms editing
is available. Readable files keep **Open file** and their supported Markdown and
source views when editing is unavailable; downloads remain available from the preview.

If the **Files** panel shows a listing error, select **Retry** to load the current
folder or search again. This keeps the session and query in place; access checks
still apply, and a failed retry displays its error.

在 **Files** 面板中，将鼠标悬停在文件上或将焦点放在其行上，以显示预览和复制路径旁边的 **下载文件**。文件预览工具栏中也提供相同的操作。它通过浏览器保存原始文件，无需打开其他页面；不包括未保存的编辑器更改。文件直接流式传输到浏览器的下载管理器，没有单独的下载大小上限。内联预览限制仍然适用，但文件太大而无法预览，但仍会保留其下载操作。文件夹不可下载。下载需要 Control UI 及其网关连接共享源（包括同源网关代理）。

Detected PDFs opened from chat file links or the Files panel use the same
browser-native preview as PDF attachments, up to 16 MiB. In browsers that support
these settings, the PDF fits the preview pane's width and opens with page
thumbnails collapsed. Preview failures and larger PDFs retain **Download file**.
The generic text and image inline-preview limit is unchanged.
Refreshing unchanged file metadata keeps the PDF reader's page and scroll
position. The preview still reads fresh bytes and checks file access; changed
contents reload the document, and selecting a different source replaces it.

下载使用会话的现有文件读取访问权限，包括托管存储库工作区。提供程序支持的节点工作区的桥仅支持整个文件读取，尚不支持下载。 UI出现授权错误；传输进度和失败会显示在浏览器的下载管理器中。

To add an open file to your next message, choose **Attach to session** from the
file toolbar's **⋯** menu. The file appears in the existing message draft; it is
sent only when you send that message. Clean files use their original bytes.
Text files with unsaved editor changes attach the current edited text without
saving the file. Existing upload permissions and attachment size limits apply.
Switching the file or session cancels a pending read.

## <a id="take-a-photo-in-chat"></a> 聊天中拍照

选择 **添加附件 → 在聊天或新会话中拍照** 打开相机预览。当浏览器询问时允许相机访问，然后选择 **Capture**、**Retake** 或 **使用照片**。所选照片成为草稿附件；它不发送消息。预览保留在您的浏览器中，并且不请求麦克风访问权限。

实时预览需要 HTTPS 或 localhost 以及支持相机访问的浏览器。在普通 HTTP LAN 地址或没有相机 API 的浏览器上，选择 **使用设备相机** 打开本机捕获选择器。这保留了移动相机的捕捉功能，而无需默默地用选择器代替预览；您的浏览器决定是否显示相机或文件选择器。如果访问被拒绝，请在浏览器和操作系统相机设置中允许该站点，然后重试。显式的 **使用设备相机** 选项在预览请求失败（包括权限拒绝）后仍然可用；它永远不会自动打开。如果没有可用的相机，请选择“**上传照片”**。

当您拍摄照片、关闭对话框或留下草稿时，相机会停止。文件和照片上传仍然可以通过现有的选择器进行，包括 iOS Safari 上的组合 **Attach…** 选择器。

## <a id="watch-a-desktop-in-picture-in-picture"></a> 以画中画方式观看桌面

连接桌面查看器，然后在其工具栏中的画中画 **中选择** 打开桌面。浏览器会打开一个仅供查看、始终位于顶部的窗口，以便您可以在使用其他选项卡或应用程序时观看远程计算机。在停靠面板、聊天侧面板和焦点桌面窗口中也可以执行相同的操作。

这需要安全上下文（HTTPS 或本地主机）和公开文档画中画 API 的桌面浏览器，包括受支持的 Chrome 和 Firefox 版本。当 API 不可用或桌面未连接时，该控件被禁用。浏览器权限仍然可以拒绝请求；检查这些权限并再次单击该控件以重试。 OpenClaw 不会用普通弹出窗口替换不受支持的 PiP。

PiP 镜像现有的实时连接，无需控制或打开第二个桌面连接。关闭 PiP 会使原始查看器和远程任务继续运行。断开连接、更改查看器的源或会话或关闭原始查看器将关闭 PiP；它不会停止远程任务。保持开启标签打开。休眠的计算机或暂停整个页面的浏览器无法继续流式传输。

## <a id="quick-open-(local)"></a><a id="quick-open-local"></a> 快速打开（本地）

如果网关在同一台计算机上运行，​​请打开 [http://127.0.0.1:18789/](http://127.0.0.1:18789/)（或 [http://localhost:18789/](http://localhost:18789/)）。

如果页面无法加载，请先启动 Gateway：`openclaw gateway`。

<Note>
在原生 Windows LAN 绑定中，即使 `127.0.0.1` 在 Gateway 主机上可用，Windows 防火墙或组织管理的组策略仍可能阻止所显示的 LAN URL。请在 Windows 主机上运行 `openclaw gateway status --deep`；它会报告可能被阻止的端口、配置文件不匹配以及本地防火墙规则，而这些规则可能会被策略忽略。
</Note>

认证会在 WebSocket 握手期间通过以下方式提供：

- `connect.params.auth.token` 或 `connect.params.auth.password` 中配置的共享密钥； `gateway.auth.mode` 选择配置的值（`gateway.auth.token` 或 `gateway.auth.password`）
- 当 `gateway.auth.allowTailscale: true` 时使用 Tailscale Serve 身份头
- 当 `gateway.auth.mode: "trusted-proxy"` 时使用受信任代理身份头

网关身份验证在设备配对之前运行。直接环回连接不会绕过令牌或密码身份验证。登录屏幕和 **Settings → Gateway** 使用一个 **Gateway Secret** 字段：粘贴令牌或输入密码。成功连接后，仅当网关报告令牌身份验证时，UI 才会在当前浏览器选项卡和网关源的会话存储中保留机密。密码保留在内存中并且永远不会保留。配对后，浏览器可以在以后的连接中使用其存储的每设备令牌。

当 [MCP Relay](/plugins/mcp-relay) 等插件通过 [ 远程入口 ](/plugins/sdk-gateway-ingress) 嵌入 Control UI 时，其实时授权会承认浏览器的签名设备身份，而无需共享凭据。访问权限受赠款主体的约束，并受其访问限制的限制。浏览器不存储设备令牌；每次重新连接都会再次被实时授权所承认。嵌入页面保持与服务网关的连接，隐藏网关 URL 和共享秘密控件，并且不注册服务工作人员。在没有 token/password 登录屏幕的情况下，连接失败在应用程序中仍然可见。

提供链接网关的嵌入器将它们添加到身份菜单的 **Gateway** 部分。选择一个网关来切换嵌入页面，选择 **设置为主**（如果可用），或者在主机中打开 **网关设置…**。主机拥有列表、主要选择和导航。本机窗口操作、本机网关键盘快捷键和本机重新连接操作在嵌入模式下不可用。

If you paste a setup code from **Devices → Connect a device → Copy setup code** into **Gateway secret**, the UI shows an inline hint before you connect. Paste that code into **Settings → Gateway** in the OpenClaw mobile app. For the Control UI, run `openclaw gateway auth-token --show` in an interactive terminal on the Gateway host and paste the shared token instead. If a connection with a setup code is rejected for a token or password mismatch, the login screen repeats this guidance.

Local onboarding generates a Gateway secret in token mode by default, without a token/password picker, and preserves existing password mode. Use `--gateway-auth password` or `--gateway-password <value>` for explicit password setup; Tailscale Funnel requires password mode. If the Gateway starts in token mode without a configured token, it generates an ephemeral runtime token for that process instead. The runtime token is not written to config, so it cannot be recovered and a loopback browser without that token is rejected. Run `openclaw doctor --generate-gateway-token`, restart the Gateway, then run `openclaw gateway auth-token --show` in an interactive terminal and paste the output into **Gateway secret**. If Windows PowerShell reports that running scripts is disabled, start those commands through [npm's `openclaw.cmd`](/platforms/windows#powershell-execution-policy) instead of changing the execution policy.

<a id="agents-home" />

## Agents and Templates

Use the agent selector to open an agent's chat or its settings gear to configure
that agent. Per-agent settings remain at `/settings/agents/<id>`.

The agent's **Automations** panel shows loading placeholders for its initial
scheduler and jobs reads independently, and an empty state only after its jobs
read succeeds. Failed summary reads show **Failed** instead of an unexplained
`n/a`, with the cause available on the value. Failed jobs reads show an error
with **Refresh** available; previously loaded jobs remain visible while a
refresh is pending or fails.

Open **Customize → Templates** (find **Customize** in **Pages** if it is not pinned),
or visit `/templates`, to discover official Templates.
Templates are available by default, without a Labs switch. An explicit
`gateway.controlUi.experimental.templates: false` hides the Templates entry and
direct visits to discovery or details. The former `/agents` overview is removed.

To browse sessions across agents, choose the **Show all** tile in the agent
switcher. It appears with two or more agents and groups their own avatars: two
overlap diagonally, three or four form a two-column grid, and five or more show
three avatars plus a remaining-agent count. This enables **team mode**, a browser
preference that is off by default. The top row becomes a workspace header with
the configured Gateway display name, or **OpenClaw**, and a small static OpenClaw mark.
Both modes use the same selector: **Create new agent**, **Show all**, then compact
agent rows with a settings gear on the right. Choosing a gear opens that agent's
configuration without selecting it. The selected row has an avatar ring. Help
and its links remain in the account menu. Pinned sessions stay in **Pages**, using
their agent's avatar as the icon.
Other sessions appear under collapsible agent headers in configured roster order,
which stays stable as activity changes. **Home** disappears from Pages: click an agent header's avatar or name to
open that agent's main chat. The separate collapse control only folds its sessions.
The accented rail **+** below the workspace mark, labeled **New session**, opens the New session composer directly with your last-selected agent.
The selection is remembered in this browser for each Gateway; you can choose a
different agent inside the composer.
Each group's **+** opens a composer for that specific agent, appearing on hover or keyboard focus and remaining visible on touch devices. Selecting a session switches the active
agent for chat. Choose a named agent tile in the workspace menu to leave team
mode with that agent selected, restoring the agent chip and Home row.

选择 **显示全部** 默认共享页面范围为 **所有代理**。该范围（包括显式 **所有代理** 选择）保存在每个网关的此浏览器中。即使您在团队模式下打开不同代理的聊天，它也能在重新加载和切换到另一个网关并返回后继续存在。选择指定的代理磁贴会离开团队模式并将页面范围分配给该代理。在团队模式下，您仍然可以选择更窄的页面范围；在页面之间导航不会重置该选择。自动化、仪表板、会话和使用情况支持所有座席视图，座席身份显示在混合座席行上。在“设置”中，在侧边栏标题下方选择一个代理，以在代理、模型、内存和技能中保持相同的目标。全局设置仍然是全局的。技能工坊使用通过聊天选择的代理；从组标题中打开客服人员的主聊天以选择它。聊天操作始终属于对话的代理。

Choose **All sessions** from an agent group’s options menu to open the Sessions
page filtered to that agent. See [Sidebar navigation](/web/control-ui/sessions-and-sidebar#sidebar-navigation)
for group controls and filtering.

Agent names and avatars follow agent and identity updates. While a configured avatar image loads,
the avatar keeps its tinted background with no face or text. The image appears when ready;
an emoji or generated face appears only when no image is configured or the image fails to load.
Agents without an advertised image use their fallback without probing an avatar route.
Repeated views reuse prepared avatar thumbnails; updating the avatar refreshes its thumbnail.
Profiles with an uploaded photo or a linked email (for a Gateway-proxied Gravatar) request the
versioned profile image; profiles with neither use initials without probing an image route. Authenticated
misses for current profile revisions, agent avatars, and resolved workspace icons can remain in
the browser cache for up to one minute. New profile and agent image revisions use a new URL.
This behavior is shared by the roster, agent switcher, identity chips, settings, and chat.

Current Work applies complete session events without a periodic list refresh.
Uncertain membership and reconnects still fetch an authoritative list. Activity
History retains its one-minute fallback for people counts and pulse aggregates.

Activity and previews in the sidebar roster refresh on session events
and Gateway reconnects. Reusing cached ancestry for the selected session does not
trigger another list read. Events collect in a randomized four-to-five-second window
that later events cannot postpone, spreading automatic reads across browsers.
After an automatic read, the next waits three times its duration,
bounded between five and 15 seconds. Navigation, reconnects, and explicit refreshes
bypass that delay. When both are visible, they share one activity window and
one refresh, so opening **Agents** while team mode is visible does not duplicate requests. Activity loading
stops when neither roster is visible. Team mode's owner and status filters reuse
this window instead of also loading a separate sidebar list; **Involving me**
still selects membership on the Gateway. Unchanged rows reuse the sidebar's
revision-based responses. Each refresh reads at most 300 sessions
across agents, loading pinned sessions first and then the most recent sessions.
Pinned sessions count toward that limit; sessions outside the window do not appear
in the grouped sidebar or contribute to activity summaries, except that the open
conversation remains visible so direct links keep a selected row. When a main session
is absent from the window, its agent's most recent session supplies the preview.

## <a id="what-each-page-covers"></a> 每页涵盖的内容

- [连接并配对](/web/control-ui/connect-and-pair) — 配对浏览器或手机，通过 Tailscale 到达 UI，并修复空白页面。
- [ 会话和侧边栏](/web/control-ui/sessions-and-sidebar) — 侧边栏区域、会话菜单和新会话页面。
- [系统工作区](/web/control-ui/sessions-and-sidebar#systems-workspace) — 上下文机器导航和桌面优先的工作区。
- [Chat](/web/control-ui/chat) — 作曲家控件、会话轨道、脚本渲染和托管嵌入。
- [面板和扩展坞](/web/control-ui/panels) — 询问 OpenClaw、Home Dock、操作员终端和浏览器面板。
- [Settings](/web/control-ui/settings) — 身份、外观、插件、更新、MCP、活动和会议。
- [ 功能和 RPC 参考 ](/web/control-ui/feature-reference) — 背后有网关 RPC 的所有功能。
- [ 离线并重新连接](/web/control-ui/offline-and-reconnect) — 连接断开后仍然存在的内容。
- [安全模型](/web/control-ui/security-model) — 内容安全策略、媒体路由身份验证和审批链接。
- [构建和开发](/web/control-ui/development) — 构建 UI 并针对网关运行开发服务器。

在 Docker 中运行网关？请参阅 [ 使用 Control UI 浏览器 ](/install/docker#using-the-control-ui-browser) 了解浏览器配备的图像和设置要求。

## <a id="where-each-section-moved"></a> 各部分移动的地方

先前单页版本的每个部分标题都保留其锚点，因此现有链接（例如 `/web/control-ui#chat-behavior`）仍然可以解析。每个条目都指向现在保存内容的页面。

- <a id="session-rail-and-side-chat" />[会话导轨和侧聊](/web/control-ui/chat#session-rail-and-side-chat)
- <a id="session-links-in-messages" />[ 消息中的会话链接](/web/control-ui/chat#session-links-in-messages)
- <a id="composer-capability-menu" />[作曲家能力菜单](/web/control-ui/chat#composer-capability-menu)
- <a id="chat-behavior" />[聊天行为](/web/control-ui/chat#chat-behavior)
- <a id="source-previews-and-copying-code" />[源码预览和复制代码](/web/control-ui/chat#source-previews-and-copying-code)
- <a id="markdown-tables" />[降价表](/web/control-ui/chat#markdown-tables)
- <a id="mermaid-diagrams" />[美人鱼图](/web/control-ui/chat#mermaid-diagrams)
- <a id="hosted-embeds" />[托管嵌入](/web/control-ui/chat#hosted-embeds)
- <a id="chat-transcript-layout" />[聊天记录布局](/web/control-ui/chat#chat-transcript-layout)
- <a id="chat-message-width" />[聊天消息宽度](/web/control-ui/chat#chat-message-width)
- <a id="send-and-history-semantics" />[发送和历史语义](/web/control-ui/chat#send-and-history-semantics)
- <a id="talk-mode-browser-realtime" />[talk模式浏览器实时](/web/control-ui/chat#talk-mode-browser-realtime)
- <a id="stop-and-abort" />[停止并中止](/web/control-ui/chat#stop-and-abort)
- <a id="abort-partial-retention" />[abort部分保留](/web/control-ui/chat#abort-partial-retention)
- <a id="strict" />[strict](/web/control-ui/chat#strict)
- <a id="scripts-default" />[脚本默认](/web/control-ui/chat#scripts-default)
- <a id="trusted" />[可信](/web/control-ui/chat#trusted)
- <a id="device-pairing-(first-connection)" />[设备配对（首次连接）](</web/control-ui/connect-and-pair#device-pairing-(first-connection)>）
- <a id="pair-a-mobile-device" />[配对移动设备](/web/control-ui/connect-and-pair#pair-a-mobile-device)
- <a id="runtime-config-endpoint" />[运行时配置端点](/web/control-ui/connect-and-pair#runtime-config-endpoint)
- <a id="pwa-install-and-web-push" />[PWA 安装和网络推送](/web/control-ui/connect-and-pair#pwa-install-and-web-push)
- <a id="tailnet-access-(recommended)" />[尾网接入（推荐）](</web/control-ui/connect-and-pair#tailnet-access-(recommended)>）
- <a id="insecure-http" />[不安全 HTTP](/web/control-ui/connect-and-pair#insecure-http)
- <a id="blank-control-ui-page" />[空白 Control UI 页](/web/control-ui/connect-and-pair#blank-control-ui-page)
- <a id="device-pairing-first-connection" />[设备配对（首次连接）](/web/control-ui/connect-and-pair#device-pairing-first-connection)
- <a id="tailnet-access-recommended" />[尾网接入（推荐）](/web/control-ui/connect-and-pair#tailnet-access-recommended)
- <a id="list-pending-requests" />[列出待处理请求](/web/control-ui/connect-and-pair#list-pending-requests)
- <a id="approve-by-request-id" />[按请求id批准](/web/control-ui/connect-and-pair#approve-by-request-id)
- <a id="open-mobile-pairing" />[开启手机配对](/web/control-ui/connect-and-pair#open-mobile-pairing)
- <a id="connect-the-phone" />[连接手机](/web/control-ui/connect-and-pair#connect-the-phone)
- <a id="confirm-the-connection" />[确认连接](/web/control-ui/connect-and-pair#confirm-the-connection)
- <a id="trusted-proxy-note" />[可信代理票据](/web/control-ui/connect-and-pair#trusted-proxy-note)
- <a id="build-and-develop-the-ui" />[构建和开发UI](/web/control-ui/development#build-and-develop-the-ui)
- <a id="debugging%2Ftesting%3A-dev-server-%2B-remote-gateway" />[调试%2F测试%3A开发服务器%2B远程网关](/web/control-ui/development#debugging%2Ftesting%3A-dev-server-%2B-remote-gateway)
- <a id="debugging/testing-dev-server-+-remote-gateway" />[debugging/testing 开发服务器+远程网关](/web/control-ui/development#debugging/testing-dev-server-+-remote-gateway)
- <a id="start-the-ui-dev-server" />[启动ui开发服务器](/web/control-ui/development#start-the-ui-dev-server)
- <a id="connect-the-remote-gateway" />[连接远程网关](/web/control-ui/development#connect-the-remote-gateway)
- <a id="origin-security-notes" />[origin安全说明](/web/control-ui/development#origin-security-notes)
- <a id="feature-and-rpc-reference" />[功能和RPC参考](/web/control-ui/feature-reference#feature-and-rpc-reference)
- <a id="chat-and-talk" />[聊天和交谈](/web/control-ui/feature-reference#chat-and-talk)
- <a id="channels-sessions-memory" />[通道会话内存](/web/control-ui/feature-reference#channels-sessions-memory)
- <a id="cron-tasks-plugins-skills-devices-exec-approvals" />[cron 插件技能设备执行批准](/web/control-ui/feature-reference#cron-tasks-plugins-skills-devices-exec-approvals)
- <a id="config" />[config](/web/control-ui/feature-reference#config)
- <a id="usage" />[usage](/web/control-ui/feature-reference#usage)
- <a id="debug-logs-update" />[调试日志更新](/web/control-ui/feature-reference#debug-logs-update)
- <a id="automations-panel-notes" />[自动化面板注释](/web/control-ui/feature-reference#automations-panel-notes)
- <a id="connection-loss-and-reconnect" />[连接丢失并重新连接](/web/control-ui/offline-and-reconnect#connection-loss-and-reconnect)
- <a id="openclaw-system-care" />[OpenClaw系统护理](/web/control-ui/panels#openclaw-system-care)
- <a id="home-dock" />[家庭扩展坞](/web/control-ui/panels#home-dock)
- <a id="operator-terminal" />[操作员终端](/web/control-ui/panels#operator-terminal)
- <a id="browser-panel" />[浏览器面板](/web/control-ui/panels#browser-panel)
- <a id="content-security-policy" />[内容安全政策](/web/control-ui/security-model#content-security-policy)
- <a id="avatar-route-auth" />[头像路线授权](/web/control-ui/security-model#avatar-route-auth)
- <a id="assistant-media-route-auth" />[助理媒体路由认证](/web/control-ui/security-model#assistant-media-route-auth)
- <a id="approval-links" />[审批链接](/web/control-ui/security-model#approval-links)
- <a id="new-session-names" />[新会话名称](/web/control-ui/sessions-and-sidebar#new-session-names)
- <a id="new-session-preferences-and-recents" />[新会话首选项和最近](/web/control-ui/sessions-and-sidebar#new-session-preferences-and-recents)
- <a id="sidebar-navigation" />[侧边栏导航](/web/control-ui/sessions-and-sidebar#sidebar-navigation)
- <a id="session-menu" />[会话菜单](/web/control-ui/sessions-and-sidebar#session-menu)
- <a id="session-placement" />[会话安排](/web/control-ui/sessions-and-sidebar#session-placement)
- <a id="session-icons" />[会话图标](/web/control-ui/sessions-and-sidebar#session-icons)
- <a id="session-colors" />[会话颜色](/web/control-ui/sessions-and-sidebar#session-colors)
- <a id="new-session-page" />[新会话页面](/web/control-ui/sessions-and-sidebar#new-session-page)
- <a id="start-a-native-coding-cli" />[开始本机编码 CLI](/web/control-ui/sessions-and-sidebar#start-a-native-coding-cli)
- <a id="openclaw-chat-workspace-startup" />[OpenClaw 聊天工作区启动](/web/control-ui/sessions-and-sidebar#openclaw-chat-workspace-startup)
- <a id="environment-identity" />[环境标识](/web/control-ui/settings#environment-identity)
- <a id="community-invitation" />[社区邀请](/web/control-ui/settings#community-invitation)
- <a id="personal-identity" />[个人身份](/web/control-ui/settings#personal-identity)
- <a id="gateway-host-status" />[网关主机状态](/web/control-ui/settings#gateway-host-status)
- <a id="language-support" />[语言支持](/web/control-ui/settings#language-support)
- <a id="appearance-themes" />[外观主题](/web/control-ui/settings#appearance-themes)
- <a id="manage-plugins" />[管理插件](/web/control-ui/settings#manage-plugins)
- <a id="updates" />[更新](/web/control-ui/settings#updates)
- <a id="apps-and-extensions" />[应用程序和扩展](/web/control-ui/settings#apps-and-extensions)
- <a id="side-panel-keyboard-shortcuts" />[侧面板键盘快捷键](/web/control-ui/settings#side-panel-keyboard-shortcuts)
- <a id="this-mac-(macos-app)" />[此设备（macOS 和 iOS 应用程序）](/web/control-ui/settings#this-mac-macos-app)
- <a id="custom-plugin-ui" />[自定义插件 UI](/web/control-ui/settings#custom-plugin-ui)
- <a id="import-assistant-memory" />[Import agent memory](/web/control-ui/settings#import-assistant-memory)
- <a id="mcp-page" />[MCP 页](/web/control-ui/settings#mcp-page)
- <a id="activity-tab" />[活动选项卡](/web/control-ui/settings#activity-tab)
- <a id="meetings-page" />[会议页面](/web/control-ui/settings#meetings-page)
- <a id="this-mac-macos-app" />[这台Mac（macOS应用程序）](/web/control-ui/settings#this-mac-macos-app)

## <a id="related"></a> 相关内容

- [仪表盘](/web/dashboard) — 网关仪表盘
- [Health Checks](/gateway/health) — 网关健康状况监控
- [TUI](/web/tui) — 终端用户界面
- [WebChat](/web/webchat) — 基于浏览器的聊天界面。
- [Codex 会话目录和监督](/plugins/codex-supervision) — 本机会话发现设置界面
