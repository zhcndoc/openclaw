---
doc-schema-version: 1
summary: "侧边栏区域、会话菜单和新会话页面"
read_when:
  - "查找、分组或重命名会话"
  - "与队友或通过公共只读链接共享会话"
  - "在设备、工作树或云配置文件上启动会话"
  - "启动本机 Codex 或 Claude Code 终端"
title: "会话和侧边栏"
sidebarTitle: "会话和侧边栏"
---

侧边栏将导航分为 **Pages**、**Sessions** 和 **Users**。新会话页面开始新对话。

Session-list failures appear in the sidebar while that list is active and clear
when it recovers or you change filters. A failed session action, such as a
rename, keeps its error with that action instead of adding a list error.

On phones, swipe right from the chat’s left edge to open navigation, or tap
**Expand sidebar** in the header. On Android, start a little in from the screen
edge to leave the system Back gesture alone: the first 80 CSS pixels of ordinary
chat text or empty transcript space accept the swipe. Other mobile browsers keep
their 32 CSS-pixel opening strip. Both are measured after any device safe-area
inset, including in landscape. The wider Android strip does not extend over
interactive content such as a 3D viewer or a code block.
A deliberate edge swipe opens the full drawer while your finger is still down,
rather than holding a partly clipped sidebar over the conversation. Short drags
and vertical scrolling leave navigation closed. In the mobile browser, opening
**Automations**, **Customize**, **Systems**, or **Workboard** from the rail or
**Pages** keeps the drawer open so you can use that section's list. Tap outside
the drawer to close it and see the page underneath.

To work directly in a folder on a paired device, select that specific device,
then choose **Existing folder on** _device_ in the workspace picker. Browse to
the folder, or enter its absolute path if browsing is unavailable, then select
**Use this folder**. The picker shows the folder name; reopen it to change the
folder. Only admins can browse device folders. The option appears only when the
connected session host advertises support; **Auto** cannot select an existing
device folder.
The session stays bound to that device and displays its folder path. Files stay
on the device rather than being copied to or reconciled with the Gateway. See
[session hosting](/nodes/session-hosting#work-in-an-existing-device-folder).

## <a id="navigation-rail"></a> 导航导轨

The icon rail stays separate from the selected navigation list. **Pages** opens
available built-in pages, dashboards, and plugin destinations, **Sessions** opens conversations,
and **Users** opens the people list. Its header selects **Online** (the default)
or **All users**, including offline profiles from the authorized user directory.
The header is a filter, not a collapse control. Right-click a person, or focus their
row and press Shift+F10, to open their actions. The **⋯** button appears beside
their name on hover or keyboard focus and stays visible on touch screens. Use
**Pin to sidebar** or **Unpin from sidebar** to manage your personal shortcut,
**View activity** to open their feed, or copy/open their activity link in a new tab.
Pages always hides dashboards from
archived sessions and has no archive toggle. To find archived sessions in the
sidebar, use the **Sessions** filter instead. Hover or focus an icon for its name.
The active agent's avatar sits at the top of the rail and only opens the agent menu,
from any page and with the list open or collapsed; in team mode it opens the workspace
menu. **Sessions** sits directly below the avatar and opens the session list; its icon
fills while that list is open. **New session** (**+**) sits in the Sessions list header,
beside **Filter & sort**, and opens New session for the selected agent; in team mode,
choose an agent from its menu first. Command-palette search sits below the three view buttons.
Search failures show **Couldn’t search sessions. Try again.**, rather than an empty result.
Choose a message excerpt in **Search chats** or in the command palette to open its original message, even when it’s older than the current chat window. Choosing a chat by title still opens its preferred view.
If message search is unavailable, the palette still shows matching session titles and details.
Middle-click a search result, or use Cmd+click on Mac or Ctrl+click on Windows and Linux, to open its destination in a new browser tab without closing the palette.
Use the list's collapse button to hide it, or press ⌘B on
Mac or Ctrl+B on Windows/Linux. Clicks use the normal sidebar animation; the
keyboard shortcut opens or closes navigation immediately. Reduced-motion preferences
also keep clicks immediate. While the list is hidden, none of the three view
buttons is selected; click any view to open its list. Selecting a different view
while the list is open switches directly to that view. Clicking Sessions or Users again
keeps its list open.
Home, Inbox, and your account controls stay together at the bottom of the rail.
When gateway switching is available, the account menu shows one current-gateway row.
Open it to switch gateways or open **Gateway settings**; **Set as primary** appears
when the current gateway supports it. In the Mac app, Command-click or Control-click
a gateway to open a new window. **Get the apps** remains available in the browser,
but is omitted in the Mac app.
Open your account menu and choose **Updates** to go directly to **Settings → Updates**.
This opens the update settings page without starting an update. For the `stable` and
`beta` update channels, an **Available** badge appears beside **Updates** when a new
release is ready. The Inbox also shows an update notice; dismissing it does not hide
the account-menu badge. The `dev` channel never shows new-update notifications.
Home toggles the Home panel. The button shows an activity ring while Home or a child session it tracks is running. Otherwise, it shows an unread dot if Home is unread. Queued work, drafts, and unsent-message warnings do not appear on this button.
Home navigation and agent switching remain available before a Home session has loaded.
For roles with `sessions.others: "none"`, opening Home first checks whether the
Gateway can resolve that conversation. An unavailable Home offers **New session**
without repeatedly requesting its transcript or sidebar ancestry. Home sessions
that the caller can access still open normally; session visibility does not change.
Home stays a navigation root regardless of its stored session ancestry.
On desktop, opening Home or a rail shortcut for a session, page, plugin, or person collapses
the list while leaving the rail available. The mobile drawer keeps its normal
navigation behavior.

铁路开始时没有个人捷径，包括从旧侧边栏升级之后。旧的侧边栏顺序和图钉不会保留。将页面、仪表板、会话或人员拖到其空白区域中以添加；拖动时会出现一个放置目标。直接拖动快捷方式即可对其重新排序。右键单击或触摸并按住快捷方式，或者将其聚焦并按上下文菜单键或 Shift+F10，无需拖动即可移动或取消固定它。取消固定会删除快捷方式，而不是会话、仪表板或人员。固定会话不会更改其所有者、共享、存档状态或其他人的侧边栏。

**Pin session** keeps a full session row in the **Pinned** section at the top of
Sessions, in saved pin order. Existing personal session pins appear there too.
Drag a row above or below another pin to change that order. Personal pinning,
reordering, and rail shortcuts do not require shared-group write access.
To add an icon to the rail, drag the session onto the rail explicitly. Sidebar
pins and rail shortcuts are independent: removing one leaves the other intact.
Archived pins leave Pinned until restored.

人员快捷方式可打开该人员的可访问工作。离线不会删除已保存的快捷方式。 PIN 码不会授予访问权限：目标仍会应用其正常权限，并且暂时不可用的资源会保留其保存的位置，而不是从您的首选项中删除。卸载的会话快捷方式在后台解析并显示其会话名称和图标。待处理、丢失或不可用的快捷方式将保持隐藏状态，而其保存的参考仍然保留。在会话加载到列表中或连接发生更改之前，解析的名称和图标可能会稍微过时。当未设置图标时，会话快捷方式会显示自己的表情符号或图像，或标题缩写。只有运行环和未读点装饰这些快捷方式。

### <a id="session-owner-filter"></a> 会话所有者过滤器

Each view has one header row. In Sessions, the title is the owner-filter chip:
**My sessions**, **Involving me**, **All owners**, or the selected person's name.
Open the chip to choose whose sessions appear. **Involving me** also includes
participation and mentions. External catalog entries appear in **Involving me**
only when their adopted OpenClaw conversation is in the Gateway-filtered list.
Shared or imported catalog access alone does not establish involvement; use
**All owners** to browse those sources. **Hide from Involving me** removes the row
from your personal list immediately. If the change fails, the row returns. The session
remains in **All owners**, where **Advanced → Show in Involving me** reverses the choice.
The separate filter button controls the
remaining session filters. On mobile chat, open navigation and choose **Sessions**
to reach **New session** in the list header. The conversation header keeps its
two right-hand controls for **Session actions** and **Panels**. Other mobile pages
also offer **New session** (**+**) in the page topbar while the drawer is closed.
In team mode, **New session** first opens an agent picker. Native apps keep their
native creation controls.

**My sessions** and named owner filters apply to **Pinned** too. Pins that don't
match are hidden, not removed. The section disappears when none match, and
clearing the owner filter restores their saved order within the selected agent.
Rail shortcuts remain available regardless of the owner filter.

The agent picker sets the sidebar's agent scope. **My sessions**, a named owner,
**Involving me**, and **All owners** stay within the selected agent; changing the
owner never expands the list to other agents. Sidebar pins
also follow that agent scope without removing their saved references. Choose
**Show all** in the agent picker to browse across agents. Explicit rail shortcuts
remain available across agent selections.

Session activity and unread indicators stay in the leading column across owner
filters, grouping modes, pinned sessions, and child rows. Idle rows reserve the
same column so titles stay aligned when status changes or hover and keyboard
focus reveal row actions. Shared-owner activity traces around the avatar pair;
team mode keeps its compact status layout.

A ring around a session's leading icon means its turn is running or hidden
subagents are working. When only hidden subagents are running, the ring is
labeled **Subagents working**. Background processes left running after a turn
ends do not count as sidebar activity; they appear in the chat under
**Details → Processes** and in the **Processes** panel. Collapsed sections and
child toggles summarize hidden persistent rows on the right.

The owner filter is the only control for this selection. Its saved value belongs
to the current Gateway and your profile in this browser. A signed-in profile
without a saved choice starts with **All owners**, except guests: a role that can
only view other people's sessions and has no general read access (the role
[Visitor Access](/start/multiplayer#invite-guests) requires) starts with **Involving me**.
A saved choice stays selected across reconnects and permission changes. The owner
picker lists owners from sessions you can read, not everyone in Users or Online.
Selecting an owner only narrows those readable sessions; it never grants access
to that person's other conversations or private profile. People with no readable
owned sessions do not appear as owner choices. If a selected owner no longer has
matching sessions, the list stays empty instead of switching to **All owners**.
Before a profile is identified,
or when the connection has no durable profile, the list shows **All owners**.
Identifying the profile restores its saved choice or the default for that role.
During reconnection, a known profile's title and filter stay in place until identity
resolves or the connection changes.
The filtered session list loads before custom group metadata, so a slow group
catalog does not hold up session rows. Group names and ordering update when that catalog arrives.
On a single-user installation without ownership filters, the header is a plain
**Sessions** title and the list includes sessions without owner metadata.

### <a id="personal-navigation-storage"></a> 个人导航存储

For authenticated profiles with write access, pin references and their order
use the existing Gateway user-preference store and
follow the profile across devices. Navigation is not a shared server setting.
A profile without saved shortcuts starts empty. Reading its preferences does not
import shared navigation or pinned sessions, and writes nothing until you edit
your pins or the rail. Both use the existing `ui.railShortcuts` preference; older
`ui.sidebarEntries` values remain stored but are ignored. Shortcuts saved under
the new preference, including an empty list, remain unchanged.
Concurrent saves use conflict checks and preserve unrelated pin edits. Older native apps and direct RPC
integrations that do not advertise `personal-session-pins` keep their shared pin list;
they never receive the profile's private pin list to write back to shared configuration.
After upgrading, pin the chats you want on your own sidebar. Historical shared pins
have no recorded pinner and are not copied into anyone's profile. Calls without a
verified person can still list visible sessions without a pin filter; sign in to
filter by pins or change them. Admitted session tools always use their requester’s pins. Direct integrations
opt in on their connection and verify Gateway support before writing a personal pin.
Updated macOS clients show legacy pins read-only when an older Gateway does not
advertise `personal-session-pins`; update the Gateway to edit personal pins. A Mac
undoing an archive on an older Gateway can restore the legacy pin that the same
archive just cleared.

The Control UI ships with its Gateway. For a writable signed-in profile, the
Sessions table and sidebar use each list response's Gateway time to decide when
a snoozed pin returns. Editing pin order takes effect immediately. On read-only
connections or without a durable profile, the browser keeps its own layout and
uses device time. The Gateway selects those windows in ordinary session order:
a pin saved on another device cannot displace a newer session. The browser orders
its own pins among the loaded rows and does not upload them. Sidebar width and
scroll position also stay on the device.

While New session loads agent defaults, restores saved choices, or checks the
workspace, **Start session** stays disabled. Trying Enter or pressing the disabled
button shows the current reason below the composer until preparation finishes.
Your draft stays editable; press Enter or **Start session** again when it is ready.

New session previews the first prompt immediately while the Gateway accepts it.
A temporary selected row appears at the top of the sidebar session list
immediately, clearing the previous chat’s highlight without changing the saved
session until creation is accepted. The agent roster (**Show all**) lists agents
rather than sessions, so it shows no temporary row.
The temporary row has no session actions; a failed creation restores the draft.
Sessions created by another client or an agent appear through the sidebar's batched
refresh, normally within five seconds. A busy Gateway can extend the refresh interval
to fifteen seconds after the previous refresh finishes. Creating a conversation here
still updates its list immediately when accepted.
As soon as creation is accepted, the submitted prompt and attachments are cleared
from the New session composer, without waiting for its chat preview to load. The
submitted browser draft is retired before the confirmed conversation URL is
committed, so closing the tab does not restore a sent prompt. A failed creation or
a newer unsent draft stays available. Saved worktree-name preferences can finish
clearing alongside navigation.

## <a id="move-an-existing-session"></a> 移动现有会话

Right-click one session in the sidebar or Sessions page, or open its chat-header
actions. **Move to cloud…** appears for a local session only when you have a configured cloud profile you can use. It opens the destination picker;
**Move session…** does the same for an active cloud or device session. Choose a
configured cloud profile or eligible paired device. Active remote sessions can
also move back to the **Gateway**. The conversation keeps its session identity.

移动需要会话拥有的工作树或存储库工作区。具有活动回合的本地会话必须首先完成该回合；繁忙的拒绝不会中断它或开始配置。移动活动远程会话会在中断其轮次之前发出警告，并且不会重播它。从离线设备继续需要明确确认，因为未同步的文件和正在进行的工作可能会丢失。

If an accepted move fails with a draining source,
**Retry move** resumes its saved destination and original source. It does not
open another destination picker or replay the interrupted turn. The same retry
is available from the **Move failed** chip and the failure banner above the composer. The composer stays blocked until the move recovers; a failed move shows its error rather than an ongoing progress indicator. An offline-device abandonment retry
requires the destructive confirmation again. Wait for that move to finish before
choosing a different destination.

设备移动需要写访问权限；配置的云配置文件需要管理员访问权限。不可用或运行时不兼容的目标仍处于禁用状态。此菜单无法覆盖 [ 部署所需的工作线程配置文件 ](/gateway/cloud-workers/placement-and-machine-selection#a-deployment-required-openclaw-destination)：只能选择没有操作系统或机器级覆盖的配置文件。如果在选取器打开时放置或连接发生变化，请重新打开操作，而不是应用过时的选择。

## <a id="new-session-names"></a> 新会话名称

在 **New session** 中，暂停键入一秒钟即可仅使用所选代理的实用程序模型在后台准备会话名称。准备工作在提交之前将未发送的草稿文本发送给该提供者。它在至少 12 个字符之后开始，最多发送前 1,000 个字符；它不发送附件。

准备工作在隐身模式和斜线命令中被禁用。编辑会替换陈旧的准备名称，并且一次仅运行一个请求。丢失或失败的实用模型不会回退到主模型或阻止您启动会话。

明确的个人帐户选择在准备标题之前等待帐户确认。同一提供者上的实用程序模型使用该帐户，除非实用程序模型指定其自己的身份验证配置文件。更改模型或帐户会放弃旧的建议；这两个操作都不会更改您保存的帐户默认值。对于 **Automatic**，标题准备使用代理的实用模型身份验证，这可能与实际聊天开始时选择的个人默认值不同。

**Start session** uses a matching prepared name if it is ready. Otherwise, normal
initial naming runs after submission; Start never waits for the speculative call.
The sidebar adds no placeholder row while a session is being created: the row
appears once the Gateway lists the session and fades in. While the initial name
is pending, the chat header shows a subtle loading bar instead of "New session",
and the sidebar shows a short, still bar in the title slot. The title fades in
when it is ready. Reduced-motion preferences skip the fades and keep the header
placeholder still.
Explicit worktree names are preserved, and typing never creates a worktree or
runs setup.

If automatic naming fails, no title is saved. The sidebar and chat header show a
shortened version of the first message. If it has no text, they show the worktree
checkout or "New session" instead. That fallback stays visible while the next
message triggers another attempt. Once a title is saved or you set a custom name,
later messages do not regenerate it. Sending a message updates the **Last
updated** order; automatic naming does not.

New worktree branches use the saved session title when available, or a two-word
crustacean-themed name if naming fails or has not finished. They never use the
first message as a branch name. A title that arrives later updates the session
without renaming an existing branch.

## <a id="new-session-preferences-and-recents"></a> 新会话偏好和最近项目

更改代理或将草稿交给新会话会关闭草稿的打开菜单。在命令选项板的会话设置中，Escape 首先关闭嵌套代理菜单并将焦点返回到其触发器。

在 **Project → Browse** 中，键盘焦点移至文件夹路径。 Escape 将焦点返回到 **Browse**。在不将焦点从路径字段移开的情况下，会宣布加载和文件夹错误。 Enter 打开输入的路径；首先使用向上或向下打开突出显示的文件夹。 Tab 完成文件夹名称。如果起始工作区尚不存在，“浏览”将打开主文件夹。您输入的路径的错误仍然可见。

For connections with a durable user profile, the Gateway stores each agent's latest folder, worktree, model, thinking, and fast-mode choices. New sessions restore the last fast-mode choice, including an explicit off choice, for supported providers. The new-session picker also shows up to five recent places, including the agent workspace, derived only from sessions created by that profile. Helper sessions that an agent spawns are left out, so their task checkouts do not appear as recents. These conveniences follow the person across browsers; they do not grant access to a project or path.

对于选定的项目，**Checkout** 使用网关对选定代理的可用性决策。如果当前结帐不可用并且允许托管结帐，则新会话在提交之前会选择 **New worktree**。 **当前结帐** 保持可见，但已禁用并带有说明。允许保存的选择保持选中状态；不可用的已保存选项将得到纠正，而无需清除您的提示、模型或工作。创建会话时，网关会再次检查访问权限。

When failed Git discovery blocks a selected or restored **New worktree** choice,
New session keeps that choice. A permission denial names the required access when
the Gateway provides it and directs you to the person who manages OpenClaw;
retrying alone cannot grant it. Other discovery failures retain the retry guidance.
Your unsent draft stays available.

具有会话访问权限的来宾可以将这些选择保存在自己的配置文件中，而无需更广泛的网关写入权限。这不允许更改他人的偏好或私人背景资源。

自定义工作树 **Name** 适用于提交的会话。一旦其启动被接受，新会话将清除该名称，同时记住存储库、签出模式和基本分支。后台启动也做同样的事情。失败的准入会留下可重试的名字；接受的放置会保留其原始会话和工作树请求以进行恢复，即使工作区准备稍后失败也是如此。如果无法确认清除已保存的名称，则UI会警告您在启动另一个工作树之前检查名称；已接受的会话继续进行。清理保留由另一个草稿或浏览器保存的较新的签出选择，并保留并发模型更改。恢复的开始，其原始碱基选择无法与后来的编辑区分开来，也会使保存的名称保持不变并显示该警告。如果无法确认保存新的草稿选择，则会出现单独的警告，要求您在开始之前检查选择；首选项清理永远不会重试会话创建。

在第一个识别的连接上，仅当网关尚无此类首选项时，Control UI 才会上传现有的浏览器本地新会话首选项。并发的第一个连接会保留另一个浏览器已保存的选择，包括清除的工作树名称。以后的更改首先写入网关，然后更新浏览器镜像。没有持久身份的连接将继续使用浏览器本地首选项和加载的最近会话名册。

当远程项目会话在其存储库完成克隆之前启动时，聊天会显示工作区准备进度。如果准备失败，打开或重新加载聊天将恢复会话的失败摘要。更正报告的问题，然后在同一会话中发送新消息以重试准备。

An unrecognized Git clone or refresh failure includes a **Diagnostic ID**. Give
that ID to the Gateway operator to find the matching `projects/clone` file-log
entry, which retains Git's exit status and process output. Raw Git output stays
out of the shared conversation; the diagnostic ID does not grant log access.
Refresh preparation and branch-update failures ask you to retry first by sending
your message again; if they persist, give the diagnostic ID to the Gateway operator.

Accepted browser messages, including initial prompts waiting for workspace
preparation and follow-ups during a run, remain visible as normal message bubbles
until their own turn starts, without an additional receipt notice. Inputs accepted through `sessions_send` or the
Gateway `agent` method use the same display. They are stored separately from the active model transcript. If
cancellation or a Gateway restart interrupts that wait,
the message stays readable with its recorded disposition and is never resent
automatically. Stopped messages stay at their original time in the conversation,
before messages sent later; only inputs still waiting to run stay at the live edge.
Copy a stopped message into the composer to start a new attempt. When there are
more of these messages than fit on one page, **Show earlier unsent messages**
appears at the top of the conversation once all earlier history has loaded; it
pages through messages that are still waiting or were stopped before processing,
and **Show latest unsent messages** returns to the newest page. Incoming activity
refreshes the page you are reading without changing your selection. A long message
uses the normal full-message reader without becoming a transcript reply, fork,
or rewind target.

当新的聊天开始时，作曲家仍然可用。您可以继续输入并排队后续消息；他们在最初的提示后等待并保留订单。在网关确认新会话之前，这些后续操作将保留在当前选项卡中，因此请保持其打开状态。如果创建失败，原始提示、排队的后续和未完成的后续草稿仍可重试。创建成功后，后续人员将使用已确认对话的正常发件箱。失败的初始提示会使其后续提示暂停以供审核，而不是提前发送它们。

浏览器草稿和未发送的消息保留在本地队列中。一旦网关接受普通浏览器消息，它就拥有持久保管的批准输入。收集模式使用已接受的源及其组合的转录条目。接受并不意味着转录本行已经存在；接受的输入将替换其本地待处理副本，并随后成为一封已保存的消息，包括其附件。消息通过提交、接受、重新连接和存储恢复来保持其队列位置。更改交货状态不会重新订购；显式队列重新排序和转向保留其正常行为。

## <a id="systems-workspace"></a> 系统工作区

Open **Pages → Systems**, or visit `/systems`, to inspect this computer, cloud
devices, and paired devices available to your connection. Use the pin button
beside Systems in Pages, or drag it into the rail, to keep a personal shortcut.

While Systems is open, select **Sessions** in the rail to show its contextual
device list in place of conversations. Pages and Users remain separate views.
The middle list scrolls independently of the rail; the sidebar header and the
rail’s bottom controls stay fixed. Returning to conversations restores their
sidebar scroll position. Navigation changes this context; background device or
session activity does not switch your workspace.

Use **Filter & sort devices** beside the search field to sort each group
alphabetically, online first (the default), or offline first. Choose **All**,
**Online**, or **Offline** to filter by reported status; search narrows that
selection further. Starting, stopping, and error states remain visible under
**All**. Filtering does not change the device open in the workspace. These
choices stay in place when you leave Systems and return on the same connection.

The device list excludes cloud workers whose teardown is complete, including
retained records from archived sessions and failed starts with no allocated
device. Workers awaiting cleanup remain visible. Archiving stops running cloud
workers through the normal workspace-reconciliation flow; failed placements keep
their existing cleanup retries and recovery history.

Select a desktop-capable system to open the existing Desktop viewer in the main
workspace. It uses the same connection, control, sizing, and fullscreen behavior
as the Desktop panel. Headless and offline entries remain inspectable instead
of opening an empty desktop. Pairing, desktop enablement, and access permissions
still apply; opening Systems does not grant additional access.

The device list loads independently of host measurements. You can select a
device or open its details while telemetry is pending. Missing measurements
show a loading state or their read error. Periodic polling failures keep
last-known measurements visible with a stale indication. Refreshing the device
list clears previous measurements from a source that fails to refresh, while
keeping the device list and healthy readings available.

System details use reported facts. A connected device is not necessarily the
device running a session, and unavailable measurements are not shown as zero.
The telemetry and backup overview reserves its space while those readings load,
so the desktop and Backups stay in place. It summarizes the three volumes with
the highest used percentage and reserves unused rows for devices with fewer
volumes. **+N more volumes in Details** opens every volume and its history.
**Backup details** opens the complete backup outcomes, schedules, and storage
locations, even when no device is selected. The overview does not scroll;
turning off statistics keeps a compact backup area.
See [Cloud Worker Desktop](/gateway/cloud-workers/desktop) for worker desktop
enablement and sizing.

## <a id="sidebar-navigation"></a> 侧边栏导航

The **Filter & sort** popover keeps **Filters** and **Display** in one panel.
**Filters** controls status, automation, and system sessions. **Display**
controls grouping, sorting, message previews, and empty groups. Choices take
effect immediately. The filter button names the current **Status**, including the
default **Active**. Choose **All** under **Status** to include archived and snoozed
conversations without clearing the current owner or agent selection. The button
also shows a dot when Status differs from Active. **Reset** appears at the right of the Filters header
whenever any visible Filters or Display setting differs from its default. It restores
all visible panel settings: Active status, automation and system sessions off,
Custom groups, Last updated sort, When filtering for empty groups, and message previews off.
Last updated is also the initial sort when no valid saved choice exists; an explicit
saved Created, Last updated, or Owners sort is preserved.
Reset preserves the owner choice in the title. Display choices never add a filter dot. Tab moves between rows; Left and Right choose within a segmented
status control. The title chip opens a picker with owner avatars and a search field;
type to filter owners by name, and Escape clears the search before closing.
The selected owner keeps its known display name when a status filter leaves no sessions.
**Group by**, **Sort by**, and **Hide empty groups** show their current choices
and open submenus on hover or click. Right opens a submenu and Left closes it (reversed in RTL);
Up and Down move between choices, and Enter selects. Automation, system sessions,
and message previews use consistent on/off toggles. Escape closes an open picker first, then the popover and returns
focus to the filter button. **Session sources** opens its Settings destination. In **Show all agents**
mode, Display omits grouping and empty-group controls because the sidebar always
groups by agent. Reset leaves those hidden preferences unchanged. Person grouping
stays available with one owner or an empty list and remains selected while owner data refreshes.

In **Show all agents**, compact agent rows show a muted preview of the agent's
most recent available agent reply across its visible, non-archived sessions.
A newer user message does not replace that preview. Agents without an available
agent reply keep a name-only row. The top-level roster does not show the
session list's empty-filter hint.

Choose **Pin** in an agent's options menu to move it into the icon section above
the roster. Hover or focus its avatar to read the full name and a short preview
of its latest agent reply. Select the avatar to open its main session, or use
**Sessions** in its options menu to browse its sessions. The menu also
offers **Settings** and a confirmed **Delete** action when permitted. Create a
new session from the Sessions page. **Unpin** returns
the agent to the roster. Agent pins are saved in this browser profile.

Switching to the all-agents roster or another navigation view, or closing
navigation releases background sidebar activity streams. Open conversation panes
keep their live messages. The active agent's session list retains critical observer
headlines even when ambient message previews are off.

On phone-width layouts the panel opens as a bottom sheet, like the issues sheet:
swipe its grabber down, tap the backdrop, or press Escape to close it. The sheet has no hover or flyouts:
tapping **Group by**, **Sort by**, or **Hide empty groups** opens its
choices as a page inside the sheet, with **Back** and the current choice checked.
Choosing applies it and returns to the main page. The title chip opens a separate
owner sheet with search above the scrolling owner list. Status and the toggles
stay on the filter panel’s main page.

聊天标题链接到可访问的父会话，即使它位于当前会话列表之外，包括隐身父会话。

当您将指针移到其上并暂停时，导轨中的座席切换器和工作区按钮会预览其菜单。单击该按钮使菜单保持打开状态。从“设置”返回后，菜单会在固定指针下关闭。

拖动轨道快捷方式，包括插件提供的目标，将它们重新排序在一起。个人订单在重新加载后仍然有效。暂时不可用的插件会在返回时保留其保存的位置。主页、收件箱和帐户控件固定在底部；取消固定目标不会将其从 Pages 中删除。

当您重新加载对话时，保存的图钉标签在加载所选聊天时仍然可见。加载的会话列表之外的引脚随后会在后台刷新。

要在不拖动的情况下对轨道快捷方式重新排序，请右键单击它，触摸并按住它半秒钟，或者将其聚焦并按 Shift+F10 或上下文菜单键。选择 **向上移动**、**向下移动** 或 **取消固定**。存储的会话部分标题保留其 **Reorder** 夹点菜单。键盘焦点保留在移动的项目上，并且顺序使用与拖动相同的已保存首选项或网关组顺序。来自人员、项目或代理的主页和部分保持其现有的固定顺序。

使用 **Pages** 中每个目标的固定按钮来添加或删除其铁路快捷方式。导轨的快捷菜单还提供 **Unpin**。 Pages 是一个资源目录，而不是收藏夹的第二个有序列表。

要检查 Home 的子代理，请打开 **Home** 并选择 **Subagents**。侧面板列出了普通的子跑步并打开其仅供查看的成绩单，而无需替换主页。 Swarm 成员保留在并行任务视图中。您还可以使用 `/subagents list`、`/subagents info <id|#>` 或 `/subagents log <id|#>`。参见[子代理斜线命令](/tools/subagents/slash-command)。

即使原始任务完成后，现有子代理会话中的后续轮次也会使父代理的活动环保持运行。打开父级会刷新其隐藏的子代理活动，而不会将子代理行添加到侧边栏。当没有工作处于活动状态时，环就会消失。

Child failures and attention requests stay in **Subagents**, where you can open the child’s details. They do not add banners above the parent composer. The parent’s own errors, approvals, and input requests remain in the parent chat. Opening the parent or sending another prompt does not acknowledge a child’s failure or active attention request.

Hover a session to see its project and branch. Repository details and the working directory stay in the hovercard and tooltip, leaving sidebar rows clear for session titles and activity indicators. Associated pull requests appear in the same hovercard, with titles, repository references, state, available diff totals, and CI status. Open and draft PRs appear before merged and closed history. The sidebar also counts pull requests published by the session and its accessible descendants, including delegated work on other branches. The hovercard combines those recorded publications with up to three PRs for the current branch, deduplicates links, and identifies each task branch. Recorded links remain available after a checkout changes or the Gateway restarts; unavailable GitHub metadata is labeled **Status unavailable**, never guessed from a publication receipt. The preview shows up to 20 recorded publications and indicates when more exist. Merely mentioning a PR in chat does not associate it with the task. Keyboard users can focus the session row and Tab into its PR links. A warning identifies retained GitHub data that could not be refreshed. An open hovercard refreshes its channel avatar after the Gateway reconnects, without requiring you to close and reopen it.

将鼠标悬停在已启用自动化的会话上即可检查其附加作业，而无需离开对话。时钟行显示一项作业的自动化名称或多项作业的计数。悬停或聚焦该行以打开只读弹出窗口；单击使其保持打开状态。弹出按钮列出了附加作业，包括暂停的作业，并显示所选作业的计划、下一次运行、当前状态、最后结果和说明。展开 **完整说明** 以阅读长提示、命令或脚本。加载、空和不可用状态是明确的；读取失败提供 **Retry**。 **开放自动化** 在现有编辑器中打开选定的作业，并具有设置、历史记录和更改的常用权限。 Escape 会关闭会话悬停卡之前的弹出窗口。 Cmd/Ctrl-click 保留正常的新标签导航。 **显示所有自动化“自动化”页面上的** 清除会话过滤器。

Inside the **Sessions** view, the default chip mode organizes conversations around the active agent. The identity at the top of the rail is that agent. Pages and Users have their own navigation views instead of appearing above the conversation list. The session list splits into zones: **Other** for the agent's ungrouped chat sessions (the main session is represented by Home rather than an ordinary session row, including when it is pinned or has subagents; independent conversations it spawned appear here as top-level threads, and named threads show without a type prefix), **Groups** for group and room conversations, and **Coding** for sessions bound to a managed worktree or exec node (rows show a `repo ⎇ branch` line plus the node host), ACP-backed harness sessions, and external CLI catalogs. The **Other** heading is omitted when it is the only section. Coding starts collapsed on first run and remembers your choice; its collapsed header keeps the true count and shows a running indicator while contained sessions work. Custom groups (the session `category`) sit above Other, while personal pins live in Pinned, and assigning an independent session to a custom group wins over the automatic zone classification. The single session toolbar shows the owner-filter title, **Filter & sort**, and the **+** that opens the New session page. On mobile web, a second **+** above Home in the side rail opens the same page for the selected agent. Inside **Filter & sort**, **Display** contains sorting (Created, Updated, or Owners when the loaded session roster contains multiple owners) and **Group by** — **Custom groups** (the default zone layout above), **Project** to bucket sessions by their repo or workspace checkout (sessions without one keep their zones), **Person** to bucket readable sessions by their stable owner identity, or **None** for a single flat list with no zone headers. **Filters** contains the persisted **Status** filter for Active, Snoozed, Archived, or All. The Updated sort mode orders sessions by their latest conversation activity, such as a message you send or an agent reply or run result, so renaming, pinning, archiving, snoozing, changing chat settings, or marking a session read or unread keeps its position; sessions without recorded activity fall back to their last metadata change. The Owners sort mode orders owner groups by name and keeps Created order within each group. On multi-user gateways the title chip selects **All owners**, one specific person or agent, or **Involving me** — sessions you own, have prompted, or have been explicitly mentioned in, excluding sessions you personally hid with **Hide from Involving me**. A new explicit mention brings a hidden session back. **Show in Involving me** restores it from **All owners**. The personal Hide/Show menu entry appears only when the Gateway has more than one identity. These personal choices do not archive sessions or alter access, and the Gateway evaluates the filter before pagination (see [Multi-user mode](/concepts/multi-user#finding-sessions-by-owner)). Archived rows stay inline, dimmed with an archive glyph; they do not contribute unread or attention state and stay outside lineage promotion. Opening a session moves the selection highlight without reordering rows. Parents with nested persistent sessions or forks keep a disclosure and child count visible on the right so you can collapse or reopen the group without leaving the sidebar. Background changes update the child count without opening a collapsed parent. Nested chats look like ordinary session rows, indented under their parent. They use the same owner, unread, and activity indicators, without a separate completion check or elapsed timer. Nested sessions follow the selected sort within their parent, so with Updated the most recently active children lead the list. Selecting a nested session opens its chat and reveals its ancestor path. If a persistent session has subagent runs between it and its nearest loaded non-subagent ancestor, it nests under that ancestor. If no such ancestor is loaded, it keeps its normal top-level placement. Nested rows stay outside root pinning, multi-select, and pagination until promoted. Drag a child onto **Move to top level**, the session list or a custom group, or choose **Move to top level** from its menu. Promotion preserves the conversation URL, transcript, workspace, origin link, and active execution relationships; the conversation then supports ordinary root organization. Moving it to a group also keeps it independent if that group is later removed; collapsed zones do not consume the visible page budget. Personal pinning remains separate: promote a child first, then pin it in the sidebar or drag it into the rail. Subagent runs never appear as sidebar rows, even when selected or assigned a custom group, and do not add a disclosure to a parent with no nested persistent sessions. Inspect them through their session transcripts. Sessions with new activity since they were last read show an unread dot, and opening one marks it read. Accepted work immediately shows an activity ring around the row’s own icon for sessions, child sessions, and catalog rows; a row without an icon shows a compact ring in the icon slot. Subagent runs still contribute to their ancestors’ running and queued counts, unread activity, and actionable attention. Terminal child failures stay in the child transcript instead of adding failure warnings to ancestors; a conversation’s own failures remain visible. Opening that ancestor, or choosing **Mark as read** on it, also acknowledges the unread subagent runs it summarizes, even when the ancestor itself was already read. Failed runs, manual unread marks on a run, and run activity after the read stay unread; nested persistent sessions keep their own unread state. A session’s ring stays active while its subagents work. When only delegated work is executing, the ring is labeled **Subagents working**. Collapsed groups and collapsed child toggles summarize hidden running rows on the right. It spins during startup and execution, pauses with **Queued** only during a scheduler-confirmed concurrency-slot wait, and resumes when a slot is granted. With reduced motion enabled, the ring stays still. A session holding composer text you typed but never sent shows a pencil badge until the draft is sent or cleared; the active session hides it because its composer is already in view. An agent can also publish a short expiring status line and optionally request attention with a curated amber icon; that declaration clears when you open the session, send the next message, clear it explicitly, or its TTL expires. Cloud-worker lifecycle states use a globe badge; local and reclaimed sessions omit a placement badge because local execution is the default. Each session row offers a direct **Archive** button alongside **Pin**; archived rows offer **Restore**. Archive affects that conversation only. Unarchived persistent children remain available at the top level while their parent is archived. **Archive session and children…** in the session menu collects the accessible nested conversations, including collapsed descendants, and confirms the affected count. Promoted or separately grouped conversations and already archived branches are excluded. Running work is called out before confirmation. Concurrent promotion, grouping, or archival rejects that target instead of archiving a newly independent conversation; partial failures are reported, and **Undo** restores only successful targets from the action. Right-click a row, or focus its link and press **Shift+F10** or the **Menu** key, to open the full [session menu](#session-menu). Touch layouts keep Pin, Archive, and a separate menu button visible so every action remains available without right-click. The chat header also provides the session menu. The chat header composes the same single-session management actions with its pane-specific **View** actions; panel and split controls live in the header's **Layout** menu on desktop. Mobile chat uses the rightmost **Panels** icon instead, including **Details** for progress and session information; the adjacent ellipsis retains session management actions. Cmd/Ctrl-click opens a session in a new browser tab. Alt/Option-click toggles root rows into a multi-select and Shift-click extends it across the visible order; opening the menu on a selected row then offers batch actions (Mark N as unread/read, Move N to group, Archive N, Delete N) that apply to every selected session, with a single confirmation for batch delete. Drag a root session into the rail to add a personal shortcut, or onto a custom group to move it. Custom group headers can be collapsed, expanded, or dragged to reorder them; group names, order, and New Session defaults live in the gateway (`sessions.groups.*`), so they follow you across browsers, while collapsed state stays in the browser profile. Each custom group header has a **+** that opens the normal New Session page and assigns the created session to that group. When the **Other** header is visible, its **+** opens an ungrouped draft without inheriting the current named group. **New session defaults** in the group menu sets its working directory and Local or Worktree preference; the page prefills those values but leaves them editable. Leaving the directory empty uses the selected agent's workspace. A Git repository without an initial commit can use Current checkout; creating a Worktree requires an initial commit. The menu also has Rename group, New group, and Delete group; renaming or deleting a group updates every member session server-side, including archived ones, and deleting a group keeps its sessions and moves them back to Other.

当较早的目录刷新完成较晚时，已确认的组重命名将保留新名称及其当前的新会话默认值。重叠的后台刷新无需重新连接即可完成加载最新的组目录。

持久子对话和分叉在轮次结束后保持嵌套状态，包括重新加载或网关重新启动后。归档将它们从 **Active** 列表中隐藏；恢复它们使它们回到父级之下。

GitHub publication keeps internal records for its checkout, retries, and recovery.
These stay out of the conversation tree and child counts by default, including
records created before an update. Enable **Show system sessions** to inspect them.
Publication results and pull requests remain attached to the original conversation;
this display filter does not change permissions or publication authority.

Choose **Show all** in the agent switcher to open the **Sessions** page across all agents and expand the compact agent roster. This clears any agent filter, even when the roster is already selected. The browser remembers the roster mode. Selecting an agent row opens its main conversation; use **Sessions** in that agent's options menu to browse only its conversations.

当登录用户和会话名册识别出多个人时，会话行所有者头像会自动出现。由于只有一个人，即使代理拥有或参与会话，所有者的化身也会保持隐藏状态。代理参与者和未显示的参与者计数不会启用归因。会话图标、频道头像和活动指示器保持其通常的行为。

观察者评估（例如 **stuck** 或 **waiting on user**）会保留在其会话中，而不是在另一个对话上打开全局 toast。这不会更改明确的问题、批准请求、操作反馈（例如 **Archive → Undo**）或您在后台明确启动的会话的完成通知。

Pending questions and approvals show their specific request when you tap, hover, or keyboard-focus the attention icon. Tapping the icon keeps the sidebar open; tap again or press Escape to dismiss the preview. The tooltip includes the oldest question, compact command, or approval title, plus a count of additional questions or approvals. This works in the regular session list and Home, including collapsed parents. Questions and approvals take priority over agent attention notes and failed runs; requests at the same priority show the oldest first. Answering, approving, cancelling, or expiry clears that request and reveals the next one. Previews wrap and truncate without adding another line to session rows. Secret questions show only the question text, never entered answers.

The top rail button becomes a neutral workspace identity with the configured Gateway display name, or **OpenClaw**, in its accessible label, and a small static OpenClaw mark in place of the agent avatar. Both modes use the same menu. The **Show all** tile groups the configured agents’ own avatars and appears only with multiple agents. Each compact agent row has a settings gear that opens its settings without selecting it. The menu starts with **Create new agent**, followed by **Show all** and the agent rows. **Create new agent** opens a dialog to name the agent and choose or generate its avatar. Submitting immediately opens the named agent’s chat and selects its row at the top of the list. OpenClaw verifies inference before saving the agent and its greeting (“Hi, I’m Scout. Happy to help.”) or enabling replies; a failed check explains the problem without creating an agent. The agent then asks you to choose one of four roles and, after your selection, asks for more detail about what you want to achieve. Messages remain in that chat when you leave and return, and the latest created agent stays first after a reload. Help stays in the account menu. Choose an agent row to leave team mode with that agent selected. The session header keeps the owner-filter title, **Filter & sort**, and one **+** control; search and the view buttons stay in the rail.

Agent avatars use the same precedence throughout the dashboard: an identity image (a data or same-origin URL), then the identity emoji, then a generated face. The face is stable for the agent ID, including after a rename, and uses crisp vector artwork in the sidebar, switcher, New session menu, identity chips, and chat. Configured workspace images also appear beside assistant replies after authenticated loading. A missing or failed image reveals the emoji or generated face. System agents always use the OpenClaw product mark, including in onboarding and custodian conversations; they never use a generated face. People keep their own profile images and initials.

In both sidebar modes, **Home** stays at the bottom of the rail, not in Pages. Click a group header's avatar or name to open that agent's main chat; its separate expand/collapse control folds the group without navigating. The top **+**, labeled **New session**, opens a small agent menu with each agent's avatar and name, in the same order as the groups. Choosing an agent opens `/new?agent=<id>`. Each group's **+** opens that link directly. It appears when the header is hovered or contains keyboard focus, and stays available on touch devices. Turning team mode off restores chip mode and its direct **New session** button; Home remains in the rail.

选择 **显示全部** 默认共享页面范围为 **所有代理**。选择指定的代理磁贴会离开团队模式并将页面范围分配给该代理。当模式更改时，这会设置默认值：您可以随后选择单个代理，页面导航会保留您的选择。自动化、仪表板、会话和使用情况支持所有代理视图。混合座席列表在需要时使用头像和名称来标识每一行上的座席。每个身份芯片在其工具提示和屏幕阅读器标签中都包含代理 ID，例如 `Molty (agent:main)`，因此具有相同显示名称的代理仍然可以区分。如果没有可用名称，则标签使用 `agent:<id>`。在“设置”中，侧边栏标题下方的代理选择器在代理、模型、内存和技能中保持相同的目标；全局设置仍然是全局的。技能工坊使用通过聊天选择的代理。从组标题中打开客服人员的主聊天，将其选择用于技能研讨会。聊天操作仍然以对话代理为目标。

Personal session pins stay in the Pinned section in both sidebar modes. Explicit
rail shortcuts stay mixed with page, dashboard, and person shortcuts in your saved order. Agent pins are
separate, larger avatar tiles above the agent roster; pinning an agent does not
move or duplicate its conversations. In **Show all agents**, each roster row
represents one agent rather than an expandable session tree. Its latest
available assistant reply appears beneath the name, and an activity ring
surrounds the avatar while the agent or one of its sessions is working. Select
an agent to open its main chat. The agent menu offers **Pin/Unpin**, **Sessions**,
**Settings**, and a confirmed **Delete** action when permitted. **Sessions**
opens the Sessions page filtered to that agent, where you can browse and create
conversations. Select the separate **Users** view in the rail to see who is
online. Category, person, and project grouping controls remain in chip mode;
team mode keeps empty agent rows visible.

The sidebar uses a window of at most 300 sessions across agents for activity and previews. For a writable signed-in profile, eligible saved pins take priority before the Gateway cuts the page. Browser-local pins do not reserve a place in that window. The window does not limit saved rail shortcuts, and the open conversation can remain visible outside it. **Involving me** loads the same bounded window filtered by the Gateway; the other filters apply to the loaded sessions.

With **Group by → None**, scrolling to the end of the flat list reveals more of
the sessions already loaded. **Collapse** returns to the first page without
revealing more rows. Scroll to the end again or select **Show more** to continue.

标题尚未加载的已保存会话快捷方式标记为 **Open session**。选择它即可按需查找该会话。缺少会话显示 **Session not found**；查找失败会要求您重试。

活动会话列表将网关生命周期行快照应用于现有成员，而无需重新加载整个列表。成员资格更改、行快照丢失或不完整以及网关拥有的过滤器仍然需要权威列表读取。自动花名册刷新会在随机的四到五秒窗口中收集事件，以后的事件无法推迟，从而在浏览器之间传播读取。自动刷新完成后，下一个刷新将等待其持续时间的三倍，时间范围为 5 到 15 秒。显式刷新、过滤器或代理更改、重新连接和前台替换可以绕过该延迟。

当浏览器选项卡隐藏时，活动刷新会暂停，并在您返回时刷新一次，遵守自动刷新延迟。在名册读取期间到达的更改共享一次后续刷新；切换过滤器永远不会组合来自不同过滤器的页面。

**Users** 列表打开人员的活动卡及其报告的设备、平台和连接类型：**Web**、**App**、**Terminal** TUI 或 **命令行**。重命名设备不会更改其连接类型。重复的设备和平台标签被合并。 **ARM** 等架构标签仅在显式报告时出现；浏览器的 `MacIntel` 值无法识别 Intel CPU，因为 Apple 芯片 Mac 和桌面模式 iPad 也会报告该值。

在 Mac 上使用 **⌘B** 或在 Windows/Linux. 上使用 **Ctrl+B** 切换侧边栏使用 **⌘K** 打开命令面板， **⌘P**，或 **⌘Shift+P**（Mac 上），或 **Ctrl+K**、**Ctrl+P**，或Windows/Linux. 上的 **Ctrl+Shift+P** 这些快捷键在键入时以及在嵌入式小部件内也可以使用； P 快捷键打开调色板而不是浏览器打印。 Mac **Ctrl+B** 和 **Ctrl+K** 仍可用于本机文本编辑。

搜索字段会立即更新，而命令过滤和会话搜索会等到您暂停键入 200 毫秒后更新。之前的结果在暂停期间保留在原处，但在应用新查询之前无法选择。按 Enter 键立即应用待处理的查询并选择可用的匹配结果。清除该字段会立即恢复默认命令。

Session metadata filtering and command-palette metadata matches are case-insensitive,
including the Greek sigma forms **Σ**, **σ**, and **ς**. Title matching also treats
equivalent Unicode spellings and punctuation-separated words alike. Literal fields,
such as session keys and model references, retain their punctuation. These rules do
not change transcript search or which conversations you can access.

在文本编写过程中，命令选项板会暂停搜索并将 Enter、Escape 和箭头键留给输入法。

在令牌或设备令牌身份验证之后，仅当浏览器显示验证先前连接的网关令牌或从该连接保留的配对设备令牌时，侧边栏才能在重新加载时显示其缓存的会话名册。缓存的名册没有实时运行状态，连接后将被实时列表替换。其他认证方式等待连接；请参阅 [ 热重载 ](/web/control-ui/offline-and-reconnect#warm-reload)。

即使其他对话处于活动状态，切换代理也会刷新会话列表。另一个客服人员的会话操作完成后，所选客服人员的已过滤侧边栏和分页将保持活动状态。如果后续列表刷新失败，已确认的权限更改仍然可见。已知会话的读取确认会更新其提交的收据中的未读和关注状态，而无需重新加载名册。较旧的响应无法撤消已确认的读取状态；新的活动或稍后的手动未读标记仍然有效。

A session becomes unread when something you can see is added to it: a run ends with a new visible reply, a channel message arrives, or a background or scheduled result is delivered into it. A run that adds no visible reply does not mark it unread, for example one that ends in `NO_REPLY`, a quiet heartbeat, an internal wake, or a parent answering its child's `sessions_send` message.

Reading a parent acknowledges its hidden subagent runs in sequential batches of up to 100. Failed and timed-out hidden runs keep their failure on the child card and do not count toward the parent's unread state. Each run keeps its conditional unread guard, so a manual reminder added during acknowledgement survives. Pending reads clear optimistically and settle from acknowledgement outcomes and admitted Gateway row events. Failed implicit hidden-run reads stay silent; an explicit **Mark as read** action reports its hidden-run failures together.

**加载更多会话**在侧边栏列表刷新或加载另一个页面时保持禁用状态。当读取完成并且剩余更多会话时，它再次可用。

较旧的列表响应会保留已加载到另一个打开的会话列表中的较新的会话名称和运行状态。

Loaded persistent child-session rows stay visible while an expanded or selected parent fetches updated child data after a session-list refresh. Child loads preserve newer names and run status already observed in other session lists. A selected child also adopts its refreshed name and run status as soon as its details arrive, including while its ancestors are still loading. Its ancestor path refreshes when the session is replaced or its parent changes, including in filtered lists. Collapsed, unselected parents drop stale child snapshots on refresh and reload when reopened; the selected session's ancestry stays available. While children load, the disclosure reports that it is busy without inserting a temporary row. Child-load errors remain visible until you choose **Retry** or collapse and reopen the parent. In **Active**, archived children stop contributing to the parent’s child count. A completed child load also removes links to absent children after a reload; unloaded or failed child reads keep their discovery controls.

**Archived** hides active sessions even when their conversation remains open. In **Active**, a directly opened archived session can retain its selected row. Archiving a visible session hides its row immediately while keeping its conversation open, and offers **Undo** while the notification stays open; hovering or focusing the notification pauses it. The archive is sent only when that window closes: the notification times out, is dismissed, or is replaced by the next archive, or you leave the page. Until then nothing has changed on the Gateway and any active work keeps running, so **Undo** brings the row back instantly. An open conversation shows as archived right away and keeps its unsent draft; its **Unarchive** button cancels the pending archive the same way, and shows progress once the archive is already being sent. The window continues when you leave the Sessions page or navigate away from the archived chat. A Gateway reconnect during the window drops the pending archive and the row returns; archive it again. Repeated archive actions stay disabled while the Gateway confirms the request. If the request fails, the row returns with an error explaining what prevented archiving. Confirmed archive and restore changes remain applied to loaded rows if the follow-up refresh fails. The refresh error is shown separately; it does not undo a successful archive or restore. Refresh the session list to recover missing rows.

Archiving a session with live nested sessions opens **Also archive nested sessions?** from the sidebar, chat header, or Sessions page. The red primary action, **Archive all (N)**, archives the whole eligible tree with Undo; the count includes the parent. Choose the secondary **Archive only this session** to archive only the parent: its directly nested sessions move to the top level, while deeper sessions stay beneath those children. Sessions already moved to the top level or a separate group are not included. On mobile, the archive choices stay together when they fit, with **Cancel** below; desktop keeps its existing layout. Cancel remains initially focused. The dialog warns when the selection contains active work; sessions without nested sessions keep their existing active-work confirmation.

**Snooze** 在 **Active** 侧栏中隐藏符合条件的会话，直到其唤醒时间、直到您向其发送消息或直到代理在其上运行完成。会话保持活动状态：暂停不会停止运行、阻止消息或代理工具、禁用自动化或更改其工作树。保留会话可见状态的系统事件和运行不会唤醒它。 Snooze 由网关保存，因此连接的客户端共享相同的唤醒时间。

Choose **Snoozed** in the Status filter to find snoozed sessions, or **All** to see
them alongside awake and archived sessions. Snoozed root rows show **Wakes** and
the local wake time. The row menu's **Wake session**
item also shows the scheduled time; choose it to bring the session back early.
The sidebar updates as soon as you choose **Snooze** or **Wake session**. If the
Gateway rejects the change, the row returns to its previous state and an error
appears. After the Gateway confirms a snooze, the confirmation offers **Undo**.
Snoozing a session keeps its personal
rail shortcut. Adding or removing that shortcut does not wake the session or
change its snooze time. Archiving clears its snooze.

对于紧凑的单行行，会话预览默认隐藏。启用 **在**Sessions**过滤器菜单中显示消息预览** 以恢复常规状态文本和消息预览。浏览器会记住您的选择。关闭预览后，错误和注意请求仍然可见。团队模式将所有会话行保留在一行上。右侧的三个紧凑槽显示孩子数、未读状态（一个点表示一个，一个计数表示更多）以及活动或注意力。输入和错误请求优先于状态槽中的活动；展开家长或小组来检查每个对话。折叠的代理组使用相同的插槽。嵌套扩展控件是右侧现有指示器旁边的持久插入符。

**H在同一菜单中隐藏空组**会显示您当前的选择并打开三个选项：

- **When filtering** (default): hide native session sections with no matching sessions while **Active**, **Snoozed**, or **Archived** status, a specific owner, or **Involving me** is selected.
- **Always**：还隐藏未过滤视图中的空本机部分。
- **Never**：过滤时保持空组可用。会话仍然遵循活动过滤器。

这是个人显示首选项，针对每个登录用户和网关单独存储在此浏览器中。它不会更改其他人的视图、组成员身份、顺序或会话访问权限，并且不会跨设备同步。没有识别用户的连接保留单独的仅浏览器选择。现有的 on/off 浏览器选择被第一个解析的查看器采用一次：on 变为 **Always**，而 off 变为 **当过滤时**。后来的观看者不会继承迁移后的选择。

Changing or clearing an owner or status filter never changes the saved preference.
**Reset** in the popover restores **When filtering** when the empty-group control is visible. Groups awaiting their initial session list stay visible. Populated groups stay visible even when collapsed, and hidden custom groups remain available in **Move to group**. Choose **Never** to recover their headers as drag targets. Catalog sections and empty agent groups in team mode retain their existing behavior. On phone-width layouts, the choices open as a page inside the filter sheet, with **Back**. Escape returns focus to the setting without closing the filter panel.

Native CLI catalogs appear when they contain sessions matching the current owner filter. Healthy empty catalogs stay hidden, including when the CLI can start new sessions. A genuine discovery failure can show an empty catalog with an error indicator; healthy pending discovery is not an error. Catalogs whose sessions are excluded by the owner filter stay hidden. Catalogs load on connection, then refresh every two minutes while the tab is visible. Returning to a hidden tab refreshes its catalog after a short coalescing delay; explicit refreshes and catalog actions do not wait for the periodic refresh. If more pages remain, discovery follows their cursors until a matching session appears, the catalog is exhausted, or a host reports an error, without repeating the first-page request. Discovery preserves its progress and pauses while the browser tab is hidden. A later refresh checks the first page for new sessions and restarts completed empty scans so older sessions that become visible are still discovered. Expanded catalogs preserve their loaded pages across refreshes. Populated catalogs remain visible when another host fails, with discovery details in their status indicator. Hidden catalogs do not keep the **Other** heading visible when it is the only remaining section. Native CLI starts remain available from **New session**.

**Mark as unread** creates a reminder that remains unread while the current chat stays open, including while a run streams or completes. Marking a session read or unread is not session activity, so the row keeps its **Last updated** position. Leave and reopen the session, or choose **Mark as read**, to clear it.

New activity arriving during a pending read is acknowledged after that read succeeds. Automatic reads wait until the chat is visible and its history is ready, including after reconnecting or returning to a hidden tab.

以查看者身份打开会话会保留其未读标记，包括共享会话。草稿会话仅确认其所有者或管理员自动读取。如果网关因会话状态无效或缺少访问而拒绝自动读取确认，则 UI 会针对该未读剧集报告一次错误，并等待新剧集或您重新打开会话。暂时失败可以在稍后的会话更新时重试。手动未读提醒仍然保留，直到您重新打开会话或选择 **标记为已读**。

**Delete** 立即从加载的会话列表中删除已确认的选择，并保留任何打开的已删除对话。网关在后台完成删除，首先安全地停止并回收附加的云工作线程。如果删除失败，受影响的会话可能会重新出现并出现错误；其他成功的删除以及您在此期间进行的任何导航都会保留。浏览器草稿仅在确认删除后才会停用，而不是在请求挂起时停用。内存中的草稿交接在确认后立即停用。在存储清理期间切换网关会保留其他网关的草稿和排队消息。如果在存储清理开始之前连接或登录所有者发生更改，或者恢复准备时间超过十秒，则存储的草稿保持不变，并且 UI 报告清理失败。

删除嵌套会话使剩余的子列表在请求挂起时可用。通过挂起删除隐藏的会话不会使原本完整的子列表变得不完整。如果网关在有限重试后无法返回完整的子列表，侧边栏仍会显示列表错误并提供 **Retry**。

在“会话”页面上，复选框选择在加载列表中分页后仍然存在。当列表刷新时，已消失、离开当前过滤器或被替换的会话将被取消选择。替换者永远不会继承旧会话的选择。批量删除仍然与您选择的会话绑定，包括在其确认对话框打开时。如果您在之前的删除尚未完成时选择了替换项，则其较晚的确认会保留您的新选择和替换项的详细信息。它不会将当前对话从替换对话中切换出来。同样，延迟重命名、存档或恢复确认只会清除原始会话的复选框，同时保留您选择的替换项。

**Rename** in the sidebar, chat header, and Sessions page starts with your custom name, the generated dashboard title, or the first-message excerpt after a failed attempt. While the initial name is pending, the field starts blank. You can still click the title area in the header or use **Rename** in the sidebar or on the Sessions page. Edit the text, then save or press Enter. Saving without changes leaves automatic naming intact. Clearing a custom name restores the generated title or fallback. Channel and account decorations stay outside the editable name. Rename targets the session you started editing. If that session is deleted and recreated at the same key before you save, the edit is rejected instead of renaming the replacement. Reopen Rename on the current session to try again. Resetting the conversation keeps the same session identity and does not invalidate the edit.

While you edit a title inline, existing rows in that sidebar section keep their order. Status changes still appear, removed sessions leave the list, and new sessions appear after the existing rows. The selected sort resumes when you save or cancel.

Automatic titles follow the language of the first message, including short instructions with quoted literals. Titles are capped at 60 characters and unmatched quotation marks are removed after truncation. If the model returns empty or quote-only output, no title is saved and the session shows a shortened version of the first message when it has text.

**侧边栏、聊天标题或会话页面中的新组** 在对话框打开且保存组时保留原始会话选择。已删除或替换的会话不会被移动；将显示错误，但新组仍然可用。对于侧边栏多项选择，即使另一个目标失败，仍然存在的会话也可以移动。将选定会话调出可见列表不会取消其移动。

您保存的自定义名称始终优先于自动标题，即使它类似于 Android 设备标签（例如 `OpenClaw App · Phone · abc123`）。保存为自定义名称的旧设备标签将保持该优先级，直到您明确清除或替换它们。新的 Android 设备标签单独存储，因此生成的对话标题可以替换设备标签，而无需更改您的自定义名称。

In team mode, the chat header shows the conversation's agent avatar and name.
Select the agent to open its session and workspace context: rename the session,
open its parent conversation, or use the workspace actions. **Details** also
keeps workspace information available. The regular session view and external
CLI catalog headers keep their workspace/session breadcrumbs.
An ordinary **New Session** chat starts without a parent. When you explicitly
create a child session or fork a conversation, the header links to its parent.

### <a id="session-menu"></a> 会话菜单

可以固定根会话和普通的主页链接仪表板会话。生成的会话和嵌套子会话拒绝 pin 请求，包括当它们显示为顶级线程时。子代理运行还会拒绝 pin 请求并保留在侧边栏导航之外。

An ordinary conversation's **Actions** menu also offers **Move to group**.
Existing ordinary chats that still link to Home remain top-level sessions.

Pinning a session in **Pinned** is personal. With a writable signed-in profile, the `sessions_list` tool reads that same list in sidebar order, and a `sessions` pin or unpin updates it for the requester only. Read-only tools can still list the requester's saved pins; they do not read a browser's device-local layout. Dragging a session to the rail creates a separate shortcut; removing either does not remove the other. A parent dragged to the rail is a single shortcut. Its indented child tree and expand/collapse controls remain in the Sessions list, subject to the current filters.

The root menu keeps everyday actions together: **Pin/Unpin**, **Rename**, **Mark as unread/read**, **Copy link**, **Open in**, **Assign to…**, **Move to group**, and **Archive/Restore**. Assignment appears only when the eligible directory contains more than one person or agent, including yourself; online presence does not determine eligibility. The sidebar also offers **Snooze/Wake session** beside Archive. A session with children has one **Archive session** submenu with **Session only** and **Archive session and children…**; the latter still confirms the affected conversations.

**Advanced** contains **Icon & color**, **Fork session**, **Copy details**, the **Send messages** and **Receive messages** preferences, and **Delete** at the bottom. Personal **Hide/Show in Involving me** is prominent only when opening the menu from an **Involving me** list; elsewhere it stays in Advanced, subject to the same multi-user availability. On phones, submenus replace the current menu page and **Back** returns to their parent. From **Open in**, **Back** returns to the root menu.

- 在侧边栏会话菜单中，**Snooze**提供**在1小时内**，**在3小时内**，**这个晚上**（当地时间18：00，当距离超过一小时时）、**明天**（当地时间09：00）和**下周**（当地时间下周一09：00）。在星期日，下周被省略，因为它与明天匹配。每个预设都会显示您所在区域的唤醒时间。可以暂停符合固定条件的活动会话，受保护的主会话和哨兵会话除外；存档和嵌套子会话不能。移至顶层的孩子可以小睡一下。暂停的会话提供 **唤醒会话**。
- **图标和颜色** 打开一个带有色样、图标网格的选取器，并将 **重置为默认值**。当您更改两者时，它会保持打开状态；侧边栏反映了您的更改。
- **Move to group** includes **New group** and **Remove from group**. **Assign to** stays on the root menu when more than one eligible owner is available ([session ownership](/concepts/multi-user#assigning-an-owner)).
  **Search groups** matches canonically equivalent accented names without
  changing the stored group name; an unaccented query remains distinct.
- **Fork session** creates a separate session; while the agent is replying, it forks from the last completed message. With the built-in OpenClaw API runner, you can fork a conversation that is longer than the model window. Older messages remain searchable in the fork even when they do not fit in the next model request. Forks of local folder and project sessions keep that workspace, so existing file references continue to open. **Fork from here** keeps the same local workspace as well.
- **复制链接** 一步复制会话链接。 **高级 → 复制详细信息** 提供预览链接、对话文本 Markdown 和会话 ID，无需复制公共会话链接。该链路需要正常的网关认证和会话访问；复制它并不授予访问权限。 Markdown 加载可用的对话历史记录，而不仅仅是当前可见的消息。复制的 Markdown 和 `/export` 下载都保留了对话的发件人标签，因此来自不同参与者的消息仍然可以区分。没有可导出文本的记录（例如没有文本输出的工具调用）将被忽略。
- In the Control UI, `/export` and `/export-session` load the available conversation history before downloading Markdown through your browser, even when older messages have not been scrolled into view. If history cannot be read completely or the conversation changes while paging, the export fails instead of downloading a partial file; retry the command. These commands take no file path. An argument leaves the draft intact and shows how to retry. The server-side HTML export available through other clients keeps its separate workspace-path behavior.
- 聊天标头的 **会话共享** 控件管理经过身份验证的队友可见性和成员身份。对于已保存的非隐身会话，其创建者或网关管理员还可以启用全球可读的只读公共访问。
- The root **Open in** submenu offers **New tab** and **New window**, preserving your current conversation and draft, plus **Split right** and **Split below** when split view is available. When the same conversation is open in multiple splits, each pane restores its transcript after a page reload and catches up independently when another pane is further ahead. After an upgrade, older cached transcripts are refreshed from the Gateway before incremental updates resume. Eligible local workspaces expose native editor destinations, and the chat header includes **Continue in terminal** in this submenu.

If an owner assignment fails on the Sessions page, the page keeps the session and
shows the Gateway's error. Resolve the reported problem, then reopen **Assign to**
to retry. A late failure from a previous connection does not replace the current page's state.
The **Assign to** menu marks the session's current owner and disables that choice,
including while the team directory is loading or unavailable. Once its submenu is open,
typing filters people and agents without first clicking the search field. Escape clears
the search; Arrow Down and Enter let you select a matching owner.

### <a id="share-a-session-publicly"></a> 公开分享会话

1. 打开保存的会话并在聊天标题中选择**会话共享**。在紧凑标题菜单中，选择 **Sessionsharing** 。
2. Under **Link sharing**, enable **Anyone with the link**, review **Make this session public?**, then select **Make public**.
3. Select **Copy public link** to copy the normal thread URL, or scan the QR code in the sharing menu to open that same URL on another device. The sharing menu and mobile sharing page show the claw QR automatically. If the panel is too narrow or the artwork can’t load, a plain QR appears instead. The **Public** badge in the chat header remains visible while the transcript is published and updates when another window changes public access.
4. Open that same URL in a signed-out browser to verify the read-only conversation and **Log in** button. Signing in returns to the thread with your existing permissions. New user and assistant text, including progress updates, becomes visible to public readers automatically.
5. 返回**会话共享**并选择**禁用公共访问**以停止匿名读取。然后，同一 URL 将不可用页​​面返回给已注销的读者。再次启用访问使 URL 再次公开；禁用访问无法调用已保存的副本。

Alongside visible conversation text, the public page can show eligible shared
images (including tool-result images), saved inline widgets, and collapsed
tool-step summaries.
Other attachments appear as filename chips without download links. Raw tool-result
text, reasoning, hidden messages, internal metadata, and pinned dashboard widgets
remain excluded. Included text is not secret-masked, so review the conversation
for credentials and other sensitive content before publishing. Public access does
not let visitors send messages or grant authenticated Control UI permissions. For
image and widget checks, content limits, link lifecycle, pagination, backup behavior,
and login-proxy configuration, see
[Public session transcripts](/web/urls#public-session-transcripts).

### <a id="session-placement"></a> 会话放置

将云会话悬停在侧边栏中可查看其提供商和配置文件。已知后，它们下面的紧凑行会显示 GB 中的操作系统、机器类别、vCPU 数量和内存。放置徽章工具提示包含相同的机器详细信息；不可用的字段被省略。

A selected session running on a worker shows a quiet **Runs on Cloud** chip in the **Chat** header. Connections with `operator.write` can choose **Move session…** to continue on the Gateway or an eligible paired device, and can use **Stop cloud device…** through the write-scoped `sessions.reclaim` lifecycle. Moving to a configured cloud profile requires `operator.admin`. Cloud rows are filtered against all execution modes advertised by each profile: the same bundled Crabbox profile is selectable for OpenClaw `worker-turn` and Codex `remote-exec`, while a genuinely single-mode profile stays disabled for the other runtime. Profiles with multiple device classes show a device picker. Leaving the Move session picker untouched omits a size override; explicitly selecting a class, including the displayed default, sends that class. Choosing a different class on the current profile resizes the session. The confirmation explains that an active turn is interrupted and never replayed; OpenClaw reconciles the workspace before activating the destination. While the durable operation is in progress, the chip shows **Moving to…**. If recovery is blocked, the chip exposes the bounded error after reconnect so the action never fails silently.

You can send a message while an existing worker session is provisioning or preparing its workspace. The accepted message shows **Received · setting up device** and starts automatically once that worker is ready. Stop, Move, and Restart keep their own admission controls; cancelled or interrupted input is not silently started on a different destination. The unsent draft in the New Session flow remains separate from accepted input.

During the initial handoff, the placement menu on **Chat** and stop confirmation use the selected destination: **Stop device worker…** for explicit or automatic paired-device placement, **Stop cloud device…** for a cloud profile, or neutral **Stop worker…** when the target is unknown; all use `sessions.reclaim`. A destination retained for retry after a failed startup does not label a later restart.

### <a id="session-icons"></a> 会话图标

从单个会话的上下文菜单中选择 **高级 → 图标和颜色**，为其侧边栏行提供持久的表情符号、单色图标或自定义 SVG。该选择器包括常见的表情符号和六个命名图标：`braces`、`book`、`monitor`、`bot`、`kanban` 和 `coins`。选择 **自定义图标...** 输入单个表情符号，粘贴 SVG 标记，或粘贴 SVG 数据 URL（百分比编码或 base64）。 SVG 必须是独立的，并且最多可解码 16 个 KiB；脚本、嵌入文档和外部引用将被拒绝。包括 `xmlns="http://www.w3.org/2000/svg"` 和 `viewBox`。自定义 SVG 渲染为图像，保留其自己的颜色。对于表情符号，请按 macOS 上的 Control-Command-Space 或 Windows 上的 Windows-period 打开系统选择器。 `sessions` 代理工具可以设置相同的 `icon` 字段。空值会将其删除。此装饰取代了前导字形槽中的所有者头像，但临时注意状态始终优先，因此无法隐藏操作员请求。

通过 **Person** 分组，打开所有者筛选器标题以显示一位所有者，包括您自己。选择 **所有所有者** 仅清除所有者过滤器。标题显示当前所有者或**涉及我**选择； **Filter & sort** 保留状态过滤器和 **Reset** 操作，用于恢复所有可见面板设置而不更改所有者。

## <a id="session-colors"></a> 会话颜色

Choose **Advanced → Icon & color** from a session menu and select a color swatch to add a soft full-row tint, a narrow color stripe, and a matching dot beside the chat title. Sidebar titles and metadata stay neutral and readable in light and dark mode. Pinned rows use the same tint; the open conversation keeps a distinct neutral fill and stronger title, while multi-selected rows use the selection fill instead of the session tint. Pick one of eight colors, or choose **Default** to clear only the color. **Reset to default** clears both the icon and color. The colors match Claude Code’s `/color` names, so imported Claude Code sessions keep the same color. Imported catalog rows show their color without offering color editing. Changing only the icon or color is not session activity, so the row keeps its **Last updated** position.

## <a id="direct-session-shortcuts"></a> Direct 会话快捷方式

- In desktop apps, **⌘N** on Mac or **Ctrl+N** on Windows/Linux opens **New Session**.
  Web browsers keep **⌘⇧O** on Mac or **Ctrl+Shift+O** on Windows/Linux.
  The shortcut opens **New Session**
  and focuses its composer. It opens a draft, without creating an empty session
  or sending a message. In web browsers, **⌘N / Ctrl+N** remains **New Window**.
- Mac 上的 **⌘⇧A** 或 Windows/Linux 上的 **Ctrl+Shift+A** 仅针对当前聊天窗格请求 **Archive**，不适用于所选的其他会话在侧边栏中。它使用与聊天标题菜单相同的权限、受保护会话检查、存档生命周期和 **Undo**。存档的对话保持打开状态；这不是单独的停止或删除操作。

这两个快捷键都可以在聊天编辑器中使用，忽略按键重复和文本合成，并保持打开的模式对话框处于控制状态。键盘快捷键帮助对话框是新会话的例外：快捷键会在打开并聚焦草稿之前关闭帮助。再次按 **⌘/** 或 **Ctrl+/** 可关闭帮助而不导航。当帮助打开时，存档仍处于锁定状态。新会话通过正常导航保留现有对话的草稿。存档不会清除该草稿或导航到另一个对话。

浏览器快捷方式处理可能因浏览器版本和配置而异。如果您的浏览器本身处理和弦，请使用当前聊天标题菜单中相应的“新建会话”控件或 **Archive**。当菜单打开时，菜单的 **A** 快捷方式仍然有效。

In the macOS app, these additional shortcuts apply while the Dashboard web view
has keyboard focus. A separate native reading pane does not forward Archive to
the Dashboard or another window. **⌘N** opens **New Thread** in the selected
experience. **File → New Gateway Window…** has no keyboard shortcut.

这些直接快捷键不会更改命令选项板的 **⌘K / Ctrl+K**，然后是 **⌘Enter / Ctrl+Enter** 在后台启动任务的工作流程。

## <a id="command-palette"></a> 命令调色板

命令选项板可以启动独立任务，而无需离开当前对话或设置页面。照常搜索会话、设置和命令，或在同一字段中编写提示。多行文本或 60 个或更多字符的提示会暂停调色板搜索并轻轻隐藏搜索选项卡、结果和提示。输入保持固定到位。当文本为单行且缩短至 50 个字符或更少或已清除时，搜索将返回。在 51 到 59 个字符之间，调色板保持其当前模式以避免编辑时闪烁。计数不包括前导和尾随空格。会话创建错误和恢复操作在任一模式下仍然可见。

The palette leaves your text as typed: it turns off automatic corrections,
capitalization, and writing suggestions. Compose still marks possible spelling
mistakes when the browser supports it; Search does not.

粘贴的图像在文本下方显示为可移动的小缩略图。粘贴或删除它们会保留输入、**New session** 操作和设置控制；调色板向下生长。图像可以单独启动会话或伴随文本。调色板中没有附件选择器。

Type **@** to search eligible people by name or verified GitHub handle, just as
in the chat composer. Use **↑/↓** or **Home/End**, then **Enter** or **Tab** to
select a person; **Escape** dismisses the people picker before the palette.
The compact **Notify or invite** row shows selected people once each, with **+N**
when space is tight. You can select up to ten mention references. Editing or
deleting a selected name removes that reference; **Remove mention** clears all
recipient selections without deleting the text. Pasted names and email addresses
remain ordinary text. The picker replaces search results while open, and selected
mentions keep the palette in composer mode. Mentions travel with the first message
of the new session. For roles with `sessions.others: "invited"`, a selected
mention from the creator or an admin grants membership when that message commits.
It does not change session visibility or the recipient's operator scopes.

- **Enter** 在人物选择器打开时选择一个人；否则，它将打开或运行选定的搜索结果。如果没有结果，则 Enter 不发送。
- **Shift+Enter** 添加一行。该字段向下增长到三行，然后滚动而不移动调色板或其右上角的控件。
- **命令+输入** on macOS or **Ctrl+Enter** on Windows/Linux在后台启动一个新会话。您还可以选择**新会话**在输入旁边。

选择已安装的插件搜索结果将打开该插件的概述，包括禁用的插件。带有目录条目的已卸载插件会直接打开其目录页面。搜索结果会显示可用的插件图稿。 **Plugins** 导航命令可打开目录中心。

Open the project field beside **New session settings** to choose a workspace and
machine or turn on **New worktree**. These controls follow the same placement rules
as the full New session page. Choose the agent in Settings and the model beside Send.

调色板以您通常的默认设置开始。打开 **记住设置** 以重复使用 Cmd/Ctrl+K 的不同选择，而不更改这些默认值。清除该复选框会立即恢复您通常的选择，并使提示保持不变。一次性选择不会在下一次调色板会话中被记住。

接受的创建将关闭调色板并提供 **打开会话** 而不更改前景视图或其草稿。仅当原始网关和帐户保持选中状态时，创建和完成通知才能打开会话；重新连接到同一帐户可使操作保持可用。失败的提交会保留提示、选定的提及、图像和有错误的选择。这些设置不会影响从搜索打开的会话，并且现有对话编辑器保留其自己的发送和 steer/queue 快捷方式。长提示在会话创建时保持不变，并且永远不会作为搜索查询发送。

## <a id="new-session-page"></a> 新会话页面

新建会话 **+** 控件是链接：单击以在当前浏览器选项卡中打开草稿，按住 Command 键单击（macOS）或按住 Ctrl 键单击（Windows/Linux）以打开另一个选项卡，或者右键单击浏览器的 **在新建中打开链接Tab/Window** 菜单。中键单击也有效。组和目录部分上较小的加号控件将其目标保留在新选项卡中；您当前的对话保持开放。

侧边栏的 **+** 中的 **Sessions** 工具栏会在 `/new` 处打开整页草稿：在发送第一条消息之前不会创建任何内容。单独的目标和项目控件选择会话运行的位置以及它使用的项目或文件夹。与`operator.write`的连接可以选择**Local**（网关主机）、**Auto**（最不繁忙的设备）或`environments.list`返回的任何配对设备；管理员还可以查看配置的云配置文件，并且在没有连接设备时，**连接设备**。当其公布的执行模式包括所选运行时时，云配置文件是可选的，因此 **Cloud** 部分中的一个 Crabbox 配置文件行同时支持 OpenClaw 和 Codex。对于消耗工作线程槽的运行时，自动选择首先优先选择相对于工作线程容量而言承认工作较少的合格主机，然后在考虑待处理调度后比较空闲槽位，并按设备 ID 中断剩余关系。不消耗工作插槽的运行时使用设备 ID 顺序。设备资格对环境目录和所选运行时仍然具有权威性： OpenClaw `worker-turn` 需要一台可用的当前会话主机，该主机具有有效的工作线程容量和至少一个空闲插槽； Codex `remote-exec` 需要其当前可调用的、显式授权的 exec-server 命令，并且不占用工作槽。当该命令不可用时，选择器会区分未声明它的节点、等待配对批准的声明以及被网关命令策略阻止的声明。离线的已知主机、已连接的非主机、不兼容或饱和的主机、缺少所需功能的主机、过时的主机和不可用的主机仍然可见，并附有原因和下一步。

目标选择器打开，并以 **搜索环境** 为重点。其紧凑的单行结果分组在 **Local**、**Your devices** 和 **Cloud** 下。仅环境列表滚动。本地使用网关的名称（如果可用），并带有房屋图标；它意味着网关主机，不一定是运行浏览器的计算机。名为 MacBook、Mac mini 或 Mac Studio 的联网 Mac 使用匹配的硬件轮廓；未知设备使用监视器。 macOS 应用程序外壳为这三种形状提供本机 SF 符号；其他客户保留网络轮廓。这是显示名称提示，而不是硬件检测，并且永远不会更改放置资格。搜索匹配目标名称、类型、ID 和设备事实，包括功能和不可用原因。可用设备出现在不可用设备之前。悬停或键盘焦点可显示设备详细信息和可用容量；被阻止的设备会解释其原因和下一步，而离线设备则在没有详细信息卡的情况下保持静音。

**Auto** 是 **Your devices** 下的第一个可选行，当已知多个设备时显示。其信息图标解释了如何选择设备。选择本地、设备或云配置文件会关闭“自动”。当没有已知设备时，管理员会在该部分看到 **连接设备**。关闭并重新打开选择器会清除其搜索。

将鼠标悬停在可配置的云配置文件上或将焦点放在其行上以打开其操作系统和计算机选项。不可用的操作系统被省略。在选择配置文件之前，虚线轮廓标识默认值；选择任何选项都会选择该配置文件并激活其他设置的默认值。选定的配置文件将其操作系统和计算机显示为菜单中其名称旁边的静音文本。关闭的选择器仅保留配置文件名称。选项使用等宽图块，最多四列，长目录可滚动。

**托管工作区** 列出了网关模型目录公布的提供商管理的环境，包括 **OpenAI（代理 API）**（配置后）。选择其中之一即同时选择其符合条件的模型和运行时间；模型选择器和环境选择器显示相同的选择。托管工作区不会挂载或克隆本地文件夹、项目或工作树。当选择托管执行时，这些控件将被隐藏，并且在切换回来时它们的草稿选择仍然可用。使用文件的聊天附件。不可用的选项解释了它们的设置要求；代理 API 需要 OpenAI API 密钥，而不是 ChatGPT 订阅。请参阅 [ 代理 API 设置 ](/plugins/agentsapi)。

该文件夹默认为代理工作区。写范围连接可以浏览、恢复最近的网关文件夹，并在配置的代理工作区中的任何位置启动会话；另一种绝对网关路径需要`operator.admin`，但可以直接运行，无需Git checkout。本地放置保留可选的 **Worktree** 控件，并带有由 `worktrees.branches`（无提取）支持的基本分支选择器和可选的工作树名称（分支变为 `openclaw/<name>`）。选择带有所选网关文件夹的设备或云配置文件会使用托管工作树。选择 GitHub 存储库后，**Remote checkout** 会将其 URL 和可选引用直接发送到运行器，而无需创建网关签出。

将 **From** 留空以在创建工作树时获取 `origin` 并使用其默认分支。占位符是一个建议，而不是保存的分支选择。显式选择或保存的分支和提交按输入方式使用，无需提取；选择本地 `main` 使用该本地分支，该分支可能落后于 `origin/main`。如果获取或解析远程默认值失败，网关将回退到源签出的 `HEAD`。

### <a id="start-a-native-coding-cli"></a> 开始本机编码 CLI

The actions beside **Codex** and **Claude Code** appear on hover or keyboard
focus, and stay visible on touch screens. The main **Filter & sort** button
stays visible independently of these catalog actions.

**+** 旁边的 **Codex** 或 **Claude Code** 打开本机 CLI 草稿，而不是OpenClaw 聊天。选择计算机和文件夹，可以选择输入第一个提示，然后在终端中按 **Start** 或 Enter（或您配置的提交快捷方式）。终端以键盘焦点打开。 CLI 使用该机器的本机帐户、模型和配置； OpenClaw 不会转换模型或身份验证设置，也不会自动采用本机会话。本机草稿文本不会发送到 OpenClaw 以进行自动标题准备。普通 **New Chat** 和显式目录延续保持独立的流程。

本机启动需要 `operator.admin`、`gateway.cliAgents.enabled`、启用的目录插件及其安装的 CLI。终端默认开启； `gateway.terminal.enabled: false` 阻止本机启动。无需匹配 OpenClaw 模型路线。每台机器都有一个启动目标。仅当有选择或先前选择的机器不可用时，才会出现 **Where** 选择器。它列出了网关的本机 CLI 和连接的节点以及当前可调用的确切的全新启动命令；仅恢复节点不符合条件。网关重新连接以及节点连接或功能更改后可用性会更新。安装CLI后，重新连接网关；批准节点功能更改后，重新连接该节点。

新的网关本地 Codex 会话使用为其目录配置的主要本机 Codex 配置文件，通常是网关用户的 `CODEX_HOME` 或 `~/.codex`。选择一个文件夹可以让 Codex 加载该项目的可信配置；它不会选择其他帐户或 Codex 主目录。其他 Codex 家庭仍然可以使用其原始配置文件浏览和恢复现有会话。 OpenClaw 代理的临时应用程序服务器登录与本机 CLI 登录是分开的。

在网关上，folder/worktree 控件仍会在启动前配置选定的托管工作树。在节点上，输入该节点上现有的绝对目录；如果需要的话，首先在那里创建一个工作树。本机启动不使用 OpenClaw 工作器放置、cloud/Auto 选择、附件提交、模型控制或隐身模式。在终端中添加文件并更改本机 CLI 设置。丢失目录、禁用功能或断开主机会产生错误； OpenClaw 从不启动聊天或替换另一个主机或主目录。如果CLI在启动过程中退出，终端将保留其输出和退出状态。如果启动被拒绝，草稿仍可进行更正并重试。

### <a id="openclaw-chat-workspace-startup"></a> OpenClaw 聊天工作区启动

On an OpenClaw Chat send, the submitted text and attachments appear immediately with a **Starting** indicator while the Gateway creates or adopts the session. This is a pending submission, not a Gateway acknowledgment. If creation is rejected, your prompt and attachments remain available to correct and retry. Once creation succeeds, the UI opens the session's chat. If navigation fails, the submitted message stays visible with an **Open session** action that retries navigation without creating or sending again. A background start leaves the normal New session screen in place. The composer keeps its prompt until creation is accepted, then clears and regains focus for the next prompt. The same Session started notice as the command palette links to the created session; failures keep their existing recovery action instead of adding a transcript to New session.

On desktop, press **⌘Enter** on Mac or **Ctrl+Enter** on Windows/Linux in the New session composer to start in the background, the same chord the command palette uses. New session stays open for your next prompt, and the started session appears in the sidebar. With the **Cmd/Ctrl+Enter** send shortcut selected, that chord remains the normal start; add **Shift** to start in the background. **Draft** sessions and native coding CLI starts always open the session they create.

如果模型目录仍在加载，会话创建将在共享的 20 秒目录截止时间后停止等待，并报告会话尚未创建。稍后重试；您的草稿仍然可用。关闭请求连接或失去其权限也会结束挂起的目录等待。

Skill Workshop revisions carry their submitted instructions into chat while history loads.

归因提交会立即显示您的头像，位置与聊天记录相同。打开创建的会话，作曲家安静地集中注意力；注意提示是为预填写草稿的导航保留的。

项目选择器会在登录、重新连接和网关配置更改后刷新。远程存储库选项保留在登录者的网关范围首选项中，并从共享浏览器中排除 fallback/migration. 从先前的 GitHub 主机保存的远程存储库将被丢弃；新会话使用当前配置的存储库或代理工作区。网关重新连接和 Git 验证重试会保留您编辑的基本分支和工作树名称。选择另一个文件夹或项目会清除这些存储库特定的详细信息。

对于本地工作树会话，在命名、签出和设置完成之前发送第一条消息将打开已承认的会话。聊天显示提交的消息和准备阶段。命名完成后，生成的标题将立即保存，与结帐和设置无关。设置失败在该会话中仍然可见；纠正问题后发送重试。重试将重新使​​用已保存的标题。如果命名本身失败，则另一次尝试将使用原始的第一个提示，包括文本附件。在设置过程中停止会取消准备，而不启动代理。引导活动运行可使其进度可见，并且延迟的历史记录无法替换较新的启动阶段或在活动开始后恢复启动标签。

对于设备和云会话，一旦创建会话，提交的提示也会启动后台命名。当工作人员仍在配置时，侧边栏可以显示其主题；第一个任务轮次等待，直到放置准备就绪。准备好的标题或自定义会话名称保持优先。隐身会话会跳过这个早期命名步骤。

对于远程目标，Control UI 创建具有空初始消息且没有 `execNode` 的存储库或托管工作树会话，通过精确的 `deviceId`、`autoDevice: true` 或 `profileId`（加上可选的云计算机类）分派它，等待主动放置，然后使用与恢复以防止重复发送。显式自动设备调度需要`operator.write`；云配置文件调度需要 `operator.admin`。作曲家页脚选择新会话的模型和推理级别。

Model and **Effort** are separate adjacent composer controls in chat and New session, on desktop and mobile. The model picker never contains Effort or Speed controls. Long model labels ellipsize to leave room for the other controls; the full name remains in the open picker and accessible label. Narrow composers, including split panes in wider windows, use compact controls so each picker stays independently clickable. The Effort control and its menu show the effective level without a default badge. While the chat inherits that level, the control's accessible name reads, for example, "Effort: Default (High)". Effort uses a gauge in these layouts whose needle reflects the current level, with a lightning badge when Fast or Ultrafast speed is active. In chat, **Speed** stays in the Effort menu, or appears as the adjacent control when reasoning is unavailable. Models with neither available control omit it.

The model picker initially opens with the selected model’s provider section expanded and other provider sections collapsed. Closing and reopening the same picker preserves your provider expansion choices and clears the search. Reloading the page initializes provider sections from the selected model again. The model menu is wider on desktop and stays within the screen on phones; row text keeps its original inline spacing and alignment. Token counts round to whole thousands; when the active context limit is lower than the maximum, both limits remain visible. Search the model picker by model name, model ID, provider, runtime, or provider/model reference. Your search stays applied as the model catalog refreshes. Press **Escape** to clear a nonempty search while keeping the picker open; press it again to close the picker and return focus to its trigger.

当您切换会话时，Composer 会保持会话的已知模型名称可见，同时刷新该会话可用的模型选项。如果模型尚不清楚，控件将显示加载占位符。锁定的聊天还会显示所选模型，或 **会话模型**（当未知时）。该锁可防止模型选择发生变化；它并不表明本机运行时拥有该模型。

When Draft sessions are available, the **Draft** toggle sits beside **Incognito** in the new-session page's top-right control rail (in the header on phones); it keeps the new session to yourself until you publish it. The attachment (**+**) menu offers the same choice. If you select **Draft** and an administrator disables new Draft creation while the form is open, your selection, message, and attachments stay in place. The form explains that Draft creation is disabled. Turn off **Draft** only if you want to create a Shared session, or ask an administrator to enable Draft creation. Existing Draft conversations remain usable.

创建会话后，聊天将立即打开。远程启动使用与 GitHub 工作区准备相同的脚本进度指示器和已用计时器，显示配置、工作区准备、启动和第一条消息传递。编辑器保持可编辑状态，当第一条消息未解析时，普通后续消息可以进入本地队列。他们的交付会等到初始消息得到解决。正常启动不会出现错误。启动失败在会话中仍然可见，当恢复可用时，会显示 **Retry**。

如果页面重新加载后无法加载启动恢复，则会话会在会话切换时保持加载错误和 **Retry** 可用。切换会话不会重新启动恢复或重置其已用时间。保存的第一条消息继续阻塞排队的后续消息的传递，直到恢复加载并确认其传递状态。虽然此页面具有响应能力并且未保存的启动等待恢复代码，但自动应用内重新加载将被阻止，并且 **Retry** 会被警告替换。这包括隐身启动和无法保存恢复的暂停启动。应用程序其他地方的重新加载控件解释了相同的限制。选择 **放弃未保存的开始并重新加载** 以恢复保存的开始并放弃未保存的开始。其他被阻止的重新加载控件显示的警告中也可以执行相同的操作。这种保护仅限于开放的、响应式的页面；关闭它或浏览器管理的导航仍然可以丢弃未保存的输入。隐身输入永远不会保存到浏览器存储中。

If remote startup fails before the first message is sent, chat retains the submitted text, attachments, selected destination, and a bounded error in the same browser tab and Gateway credential scope. Reloading shows the paused submission without provisioning another worker. **Retry** retains the repository URL/ref or Gateway worktree choice and uses the already-created session and the original profile and machine class, device, or Auto selection; it waits for active placement before sending. The session keeps its model and reasoning settings, including any later changes you make in that session. This tab-local startup recovery uses the tab's existing session-storage lifetime, separately from the ordinary browser draft limits below. Incognito startup recovery remains in memory only. An ordinary reconnect keeps the already-submitted prompt visible with **Reconnecting** and automatically resends an attempted first message with its original submission key after the same account and recovery scope are accepted. **Retry** waits for a ready connection. Changing the Gateway, credentials, or authenticated owner clears private presentation. While disconnected, ordinary follow-up messages can enter the local queue. During the brief account-recovery check after reconnect, submitted input stays in the composer. Once that check finishes, queue admission resumes, but delivery still waits until the initial message is resolved.

If the Gateway explicitly rejects the first send, the message shows **Not sent** and offers **Retry** on that same session and destination. A missing acknowledgment instead keeps the message pending for automatic resend; it does not provision another worker or create another session. The Gateway's recorded submission check prevents a duplicate turn or transcript append, including after a restart. An acknowledgment or duplicate response clears the browser startup hold without implying that the run has finished. The prompt stays visible until chat receives the corresponding Gateway-owned input or transcript message, then switches to that authoritative copy without duplication. Retained inputs keep their Gateway-owned status, including interrupted or cancelled inputs. You can continue drafting or queuing ordinary messages while waiting. See [Offline and reconnect](/web/control-ui/offline-and-reconnect) for delivery and discard behavior. If browser storage rejects a recovery update, keep the current page open to preserve its in-memory input.

When an interrupted remote-placement draft needs deletion, cleanup reclaims the placement by session key, archives it with its expected session identity, then uses the write-scoped archived-only delete contract. Cleanup errors remain visible. If an interrupted Incognito startup is successfully cleaned up, the current pane keeps a read-only copy of its prompt and an interruption notice. It does not recreate the session or resend the message; the copy lasts only in the current browser tab and credential scope. Restoring paused or pending recovery does not itself request deletion.

未发送的文本和暂存的附件只能在相同的浏览器配置文件和网关凭证范围内恢复；它们永远不会存储在网关上或跨设备同步。浏览器会将每个网关凭据范围的 20 个最近编辑的草稿范围保留最多 7 天，每个草稿最多包含 25 个 MiB 附件数据，但它可以更快地清除浏览器存储。成功发送或创建新会话、显式附件删除或确认会话删除都会停用相应的浏览器草稿。如果删除后清理失败，请清除 Control UI 源站的站点数据以将其删除。清除站点数据还会删除所有其他浏览器草稿。如果草稿的附件超出上限，当前选项卡将保留它们并显示现有存储警告，但只有文本是可重新启动恢复的。 OpenClaw **Incognito** 草稿永远不会持久。关闭隐身模式会恢复当前文本和附件的浏览器自动保存，无需再次编辑。切换新会话目标，或将现有的隐身聊天保留为“设置”并按“后退”返回，会将未发送的文本和附件保留在当前选项卡中。重新加载或关闭选项卡会丢弃未发送的输入。当未发送的隐身草稿保留在聊天窗格、新会话或其导航切换中时，自动 UI 更新会暂停。如果更新需要新页面，则发送仍然不可用；选择 **Refresh** 和 **Review private Draft** 来复制文本或下载暂存文件、保持选项卡打开或明确放弃该草稿并重试刷新。其他未保存的工作防护仍然适用。此保护需要运行更新的 UI 的文档；服务器更新无法将其改装到已打开的旧页面中。手动浏览器重新加载或关闭选项卡仍然会丢弃仅内存草稿。在仅限选项卡的内联发件箱中提交的隐身消息保留其单独的重新加载行为。在私有浏览器窗口中，IndexedDB 的可用性和生命周期由浏览器控制，并且存储的数据通常在私有会话结束时被清除。新会话页面右上角控制栏中的 **Incognito** 切换会停用浏览器草稿并创建一个仅 Web 线程，其会话条目、转录和压缩状态在创建后或直到网关重新启动（以先到者为准）在内存中保留 24 小时； OpenClaw 还跳过其自动内存刷新。代理保留其正常工具，因此显式保存请求或工具驱动的文件写入仍然可以保留数据。模型提供者仍然处理消息，并且仍然记录与内容无关的审计元数据。远程放置在将会话分派给其工作人员之前开始保留其模型和推理选择。

An explicit execution permission choice on New Session is saved with that unsent
browser draft and restored after a reload. **Default** remains the agent's current
configured default, rather than a saved permission override. Successful creation
clears the draft's choice; it does not become a default for unrelated new tasks.
Restoring a choice does not grant access: creation still checks the current user's
permissions, including the admin requirement for an explicit **Full access** choice.

<a id="register-an-existing-repository" />

**Projects.** The Place picker lists configured agent workspaces and repositories recorded with `projects.register`. Read-only connections receive project names and IDs; checkout paths and origin URLs are included only at `operator.write`. An admin can browse to a Git checkout and choose **Register as project**; write-only operators see a hint directing them to that flow. Choosing a project sends its ID through `sessions.create`, so it can run directly or supply the source for optional Worktree isolation without submitting a raw path. Connections without `operator.write` see public GitHub projects plus projects their role grants; a project reached only through a [role grant](/gateway/operator-scopes#project-grants) always opens in a new Worktree. If an agent workspace was moved or removed, update that agent's configured workspace path. If a recorded checkout was moved or removed, re-register it before starting another session there.

<a id="projects-tab" />

**Projects tab.** The Sessions page's **Projects** tab, between **Sessions** and **Worktrees**, lists every project the connection can see, with its type, checkout location (at `operator.write`), and the named roles it is shared with. Admins register projects from **Register project**: **Browse folders on this computer** registers a Git checkout on the Gateway host, and **Clone from GitHub** clones a repository URL into the Gateway-managed projects area. Select a project to see its source, rename it, or remove it; removing a Gateway-managed clone can also delete its checkout, which the Gateway refuses while a session or managed worktree still references it. **Shared with roles** shows one switch per role in `gateway.roles.definitions`. Admin roles and roles with `operator.write` can use every project and stay on; roles that cannot start sessions stay off; a role whose `projects` is `"*"` uses all projects. Other switches add or remove the project ID in that role's [`projects` grant](/gateway/operator-scopes#project-grants) through the same configuration write as Settings, so they are disabled when the Gateway configuration is read-only; turning off a role's last project removes its `projects` field. The switches show explicit shares only: roles without `operator.write` can also use public GitHub repositories, and a project they can use only through a share always opens in a new Worktree. Agent workspaces follow each role's `agents` list instead. Writers see the tab read-only, and the New Session project picker offers admins **Manage projects** to open it. When a restricted role has no shared projects, the picker says so; connections without `operator.write` do not see **Browse folders**, because browsing Gateway folders requires that scope.

您还可以通过 [Gateway CLI](/cli/gateway/query#gateway-call-%3Cmethod%3E) 注册现有结账。注册需要`operator.admin`；列表需要 `operator.read`。

```bash
openclaw gateway call projects.register \
  --params '{"path":"/srv/projects/example","name":"example"}' --json
openclaw gateway call projects.list --json
```

即使 CLI 在另一台计算机上运行，​​也请在运行网关的计算机上使用绝对路径。网关服务帐户必须能够访问 Git 签出，并且其 `HEAD` 必须解析为提交。注册记录现有的结账，而不是克隆它。 `name` 是可选的，默认为签出目录的名称。

Registering the same resolved repository root again returns its existing project ID and
display name. Passing a different `name` does not rename an existing project; an
administrator can rename it with `projects.rename`, which keeps its project ID:

```bash
openclaw gateway call projects.rename \
  --params '{"projectId":"example","name":"Example"}' --json
```

`projects.list` 通过只读工作线程读取已提交的注册表行，而无需检查 Git 或加入不相关的状态写入。注册时需要时初始化注册表；列出空注册表并不会创建它。最近的项目和文件夹不会等待会话显示详细信息刷新。具有 `operator.write` 的操作员可以请求 `{"includeObserved":true}` 从可见会话和托管工作树中发现其他签出。列表立即返回最后一个 Git 发现快照，同时一个有界后台通道刷新相同的签出集。冷集最初仅包括记录的工作树事实；发现完成后，将出现仅会话签出。快照一分钟后，外部远程更改以及移动或删除的结账会在第一个列表的后台刷新。更改的签出集会启动新的发现，网关关闭会取消挂起的刷新并清除快照。列表在发现期间保留会话快照，并在回复之前重新检查贡献会话。不相关的会话创建和活动不会使正在进行的列表无效；更改对贡献会话的访问权限仍需要重试。

Host-session discovery uses the session's explicit task working directory.
Repeated sessions in one checkout retain only its newest representative before
the candidate limit, so they do not crowd out other visible checkouts.

GitHub.**中的** 项目搜索相同的选择器或粘贴 GitHub HTTPS 或 `git@github.com` 存储库 URL。对于远程目标，创建记录该源，并且运行器在调度期间获取它；不需要网关项目克隆。对于网关执行，选择器克隆到网关管理的项目区域。最近的存储库源保留其 URL，而不创建本地路径。公共存储库搜索和克隆以匿名方式进行。私密远程结账使用有效共享`tools.github`身份；下面的发现凭证仅授予选择器访问权限。对于附属存储库和私有存储库，首选显式 `gateway.controlUi.github.token` SecretRef，以便此服务访问具有明确的运行时所有者。将`gateway.controlUi.github.host`设置为所选的Enterprise主机；省略的凭证主机表示 `github.com`。发货的 `GH_TOKEN` 和 `GITHUB_TOKEN` 后备仅适用于 `github.com`。设置 `gateway.projects.nativeGitHubSearch: true` 的可信主机会为每次搜索准备当前本机系统 GitHub 身份；这适用于受保护的 `gh` 包装器或主机登录，并保留本机身份的 60 秒缓存和旋转栅栏。 Ambient `GH_ENTERPRISE_TOKEN` 或 `GITHUB_ENTERPRISE_TOKEN` 需要 `GH_HOST` 来匹配所选的 Enterprise 主机；仍支持特定于主机的本机登录。当 Control UI SecretRef 是显式的时，其确切环境或存储名称将从代理执行中排除，而不清除不相关的本机 GitHub CLI 变量。搜索将 GitHub 响应页面缓存 60 秒，在同一凭证的查询之间共享附属存储库。过期页面返回 `stale: true`，同时每页运行一次有界后台刷新，在 GitHub 提供 ETag 时使用 ETag。每个响应都会重新检查请求连接和当前的 GitHub 身份；撤销或取消将停止交付。每个出站请求还会重新检查发起请求者的权限。刷新属于网关并在其生命周期内停止。搜索需要 `operator.read`，克隆需要 `operator.write`，删除网关管理的克隆结帐需要 `operator.admin`。当实时会话或托管工作树仍然引用签出时，克隆删除会被拒绝。 SecretRef 所有权不是 OS- 用户安全边界；当同一帐户进程不受信任时，使用沙箱、专用主机或专用 OS 用户。

对于 GitHub 企业部署，配置 `gateway.github.host` 和 `gateway.github.apiBaseUrl`。 GitHub 企业服务器使用`https://HOSTNAME/api/v3`；其 GraphQL 请求使用 `/api/graphql`。要在新会话上预选存储库，请设置 `gateway.projects.defaultRepository.url` 和（可选）其 `ref`。 OpenClaw 从 URL 派生存储库身份，并通过现有 `cloudWorkers.projectProfiles` 映射选择工作人员配置文件。该配置文件可以使用任何配置的提供程序，包括通过 Crabbox 插件使用 Azure。默认值仅返回给 `sessions.create` 授权的客户，并且仅在用户没有保存项目选择时适用；选择一个文件夹或另一个项目会覆盖它。

```json5
{
  gateway: {
    github: { host: "ghe.example.test", apiBaseUrl: "https://ghe.example.test/api/v3" },
    controlUi: {
      github: {
        host: "ghe.example.test",
        token: { source: "store", provider: "default", id: "example-enterprise-service-token" },
      },
    },
    projects: {
      defaultRepository: { url: "https://ghe.example.test/acme/private-repo.git", ref: "main" },
    },
  },
  cloudWorkers: {
    projectProfiles: { "ghe.example.test/acme/private-repo": "example-worker" },
  },
}
```

Use the Effort menu to choose a **Speed** before creating a session. New Session persists that choice before the first local or remote turn starts.

初始 `/think` 命令完成后刷新会话会更新聊天的“工作量”设置。

有关代理 GitHub CLI 身份和 Git 作者设置，请参阅 [`tools.github`](/gateway/config-tools#tools-github)。

过期的隐身链接会显示过期通知，而不是普通的新对话。 **新的隐身会话** 打开一个新的私人对话，并在当前选项卡中保留未发送的作曲家文本和附件；它不会自动发送它们。以前提交的未发送的消息保留在过期的会话中以供复制或丢弃，而无需重试操作。

在多用户 Gateway 上，只有管理员作用域的连接才能创建或查看隐身线程，其他会话无法通过代理会话工具或转录搜索访问它们。隐身功能可以防止存储层和其他由 Gateway 中介的用户访问，但无法防止 Gateway 所有者或进程操作员访问；后者始终可以观察实时会话。

**浏览文件夹** 通过 `fs.listDir` 打开地点选择器的内联网关目录浏览器。在路径字段中键入内容会在键入时过滤当前文件夹的子文件夹（精确匹配和前缀首先匹配，隐藏文件夹仅在文本以点开头时匹配）；输入新的目录前缀会列出该目录。 Up/Down 突出显示一个文件夹，按 Enter 键打开它，按 Tab 补全其名称。写入范围浏览从配置的代理工作区开始，无法在其上方导航； realpath 检查还拒绝逃离工作区的符号链接。管理员连接可以浏览任意网关路径。最近的地方仅恢复当前连接可以提交的网关文件夹；新会话不会浏览或记住节点文件系统路径。本地提交可以使用同一往返中的第一条消息调用`sessions.create`。远程提交使用上述创建、分派、然后发送顺序。如果网关创建会话但拒绝第一次发送，则聊天会在重新加载时保留提示和错误； **Retry** 通过已创建的会话发送它，而不是创建另一个会话。

### <a id="github-read-freshness"></a> GitHub 阅读新鲜度

GitHub 悬停预览、存储库搜索和帐户显示事实会重用上次成功的结果，而有界后台请求会刷新过期的元数据。他们的 RPC 响应将结果标记为 `stale: true`。冷读和显式预览刷新仍然等待GitHub。失败的刷新丢弃旧的结果；下一个请求报告失败或重试。

每个请求仍会检查当前访问、身份选择和令牌轮换。发布获得自己经过验证的凭据。详细的 PR 读取在显示内容或作业数据之前保留其实时公共存储库和精确头部检查。
