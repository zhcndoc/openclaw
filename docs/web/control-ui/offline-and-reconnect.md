---
doc-schema-version: 1
summary: "当网关连接断开时，Control UI 保留什么以及如何恢复"
read_when:
  - "Control UI 显示重新连接或丢弃消息"
  - "了解离线时排队输入会发生什么情况"
title: "离线并重新连接"
sidebarTitle: "离线并重新连接"
---

连接断开后什么会继续存在，以及 Control UI 在恢复时如何恢复。

An initial connection has a two-second grace period before connection feedback
appears. A failed or closed connection shows feedback immediately, and retries
keep it visible until the Gateway connects. Cached conversations retain their
header controls; on desktop the connection indicator floats centered below the
pane header, for example **Reconnecting… · Saved conversation**, without moving
header controls or the transcript. Resolving a session link or loading
history does not imply a lost connection.

In an already connected tab, the sidebar's agent switcher can still open the
selected agent's conversation while the Gateway reconnects.

返回暂停的选项卡或重新获得网络连接可以恢复失效的连接。这些信号不会重试需要重新加载页面、更正凭据或新的配对请求的连接。按照显示的恢复说明进行操作；更新后自动文档刷新仍然可用。

While a visible tab is connecting or reconnecting, it checks same-origin Gateway
reachability at randomized intervals. A fresh response can resume a retry sooner
or replace an opening attempt stuck for at least eight seconds, even when airplane
Wi-Fi never reports an offline/online change. Young opening attempts and opened
sockets keep their normal handshake. Announced startup, restart, suspension, and
busy-Gateway waits keep their existing retry pacing; hidden tabs do not poll.
Expected reachability failures do not trigger sign-in recovery notifications.

After connecting, requests refused because the Gateway is still starting stay
pending. The shared client honors the server's retry delay and doubles the wait
after repeated startup refusals, up to eight seconds (or a longer server hint).
Requests load their data on the next successful retry; their original timeout
and cancellation still apply. Other requests can proceed independently while an
agent or method is starting.

An unanswered send starts a liveness check after about five seconds. Any inbound
frame proves the connection is alive; otherwise, ten more seconds without a
response moves the UI into reconnecting so queued input can recover. Idle
connections keep their longer heartbeat window.

If an update or rollback leaves a tab using an incompatible connection protocol,
the Control UI stops reconnecting and reloads the document served by the same
Gateway. The tab records the attempt in session storage: it reloads once for a
given server build and never more than once in 60 seconds, even if the build changes.
If the refreshed page still cannot connect, it keeps the compatibility error and
**Refresh** action visible. Open the Gateway's dashboard again or update and
restart the Gateway so its served UI matches its protocol. Automatic reloads wait
for unsaved-work protection and require working session storage; a separately
hosted UI must be refreshed or updated at its own host.

当身份刷新失败时，代理名称和头像将保留其上次加载的值。对同一代理的读取在侧边栏和聊天中共享一个请求，包括失败：后续读取从 500 毫秒回退到 5 秒，并接受更长的网关重试提示。重新连接会清除重试等待，以便身份读取可以在新连接上恢复。

The sidebar also keeps its display-only account identity during reconnects.
Solo-owned sessions in **Involving me** or **My sessions** keep redundant owner
avatars hidden when the live profile becomes temporarily unavailable;
shared-session attribution remains visible. This retained identity does not
authorize Gateway requests.

## Queued session changes

While the same Gateway connection is recovering, changes to a session's name,
icon, color, or existing category, archive/unarchive and delete actions, and
message reaction additions or removals appear immediately. Archived sessions move
out of the active list, unarchived sessions return, and deleted sessions disappear.
Archive and delete keep their confirmation dialogs while offline. Multi-select
archive and delete queue one change per selected session.
Deletion requires a known session identity. If it is unavailable, the UI shows an
error and asks you to refresh after reconnecting; other selected sessions still queue.
The connection status in the sidebar footer counts these
changes together with queued chat messages. Repeated changes to the same fields
or reaction replace the earlier queued change and move to the end of the queue,
so overlapping edits finish with the latest choice.
Archive, unarchive, and delete share one queued lifecycle change per session:
the latest choice wins without changing its place in line. A queued delete also
discards that session's unsent metadata and reaction changes and rolls back their
optimistic values.

These changes send in order after reconnecting with unchanged credentials and the
same account recovery scope, including Retry and automatic socket replacement.
New eligible session changes join the queue until its final request settles,
so older queued values cannot overwrite newer choices. The queued count includes
unsent changes, not the request already in flight.
The Gateway still checks current permissions and the
session identity. Rejected changes roll back and show an error; a delete whose
target is already gone succeeds. A change already
sent when the connection drops is not automatically replayed by this queue;
its existing uncertain-outcome handling still applies.

This session-change queue is memory-only. Closing or reloading the tab loses unsent
changes; the browser prompts before leaving, and automatic update reloads wait
while changes are queued. Switching Gateway or account, signing out, or retiring
offline access discards the queue and shows how many changes were discarded.
Chat drafts and chat messages retain their separate storage and recovery rules.

Other actions do not use this queue: creating categories, moving sessions between
projects or workspaces, shared pins, sharing or visibility changes, approvals, settings
or model changes, and terminal actions still need their existing live connection
and authority. Discovering and archiving a complete nested subtree also requires
a connection; offline archive targets only the selected rows. Workspace recovery
and removal of preserved worktrees are not queued.
Personal sidebar pins remain usable offline without this queue.

## <a id="busy-initial-connection"></a> 初始连接忙

如果 WebSocket 升级失败，但同源网关仍回答其 `/healthz` 活动检查，则登录屏幕会显示 **Gateway busy， retrying…** 并显示下一次自动尝试的倒计时。当容量可用时，无需单击或更改凭据。当许多访问者共享一个场地 IP 并耗尽 [preauth 连接预算 ](/gateway/security/rate-limiting#unauthenticated-websocket-connections) 时，就会发生这种情况。

该检查不发送网关令牌，也不遵循重定向。无法访问或未经验证的端点使 **Gateway 无法访问** 指导；不检查跨源网关连接。身份验证和配对拒绝保留其特定的恢复指令。

## <a id="warm-reload"></a> 热重载

成功登录后，当网关无法访问时，浏览器可以重新打开其缓存的 shell、侧边栏、对话和草稿。令牌和设备令牌登录保留其凭据检查。当网关提供稳定的恢复身份时，可信代理、Tailscale 和密码登录也支持热重新加载。一次性引导凭证绝不会保留用于离线入场；成功的配对可以使用浏览器客户端已发出并存储的可重用设备授权。

The cached agent roster supplies the conversation's agent name and text avatar
on the first render, including when the offline shell cannot fetch bootstrap
config. Reconnecting keeps the displayed identity until a live refresh replaces it.

保留的身份用于本地显示和存储，而不是调用网关的权限。阅读、起草和排队输入仍然可以离线使用；发送和同步等待网关重新验证帐户。不会为此功能保存密码或新的持有者凭据。任何有权访问浏览器配置文件的人都可以访问其本地保留的数据。

普通网络故障会在继续重试时使已承认的本地 shell 保持可见。身份验证或配对拒绝会废弃缓存的准入，而不是在稍后出现网络错误后静默恢复它。 **忘记这个浏览器** 和显式凭证替换也退出准入。断开连接时无法观察到在 OpenClaw 之外执行的代理注销；当联系恢复时，网关的下一个身份验证结果适用。

Transcripts, roster data, text drafts, and queued input are separated by Gateway
and account. Switching accounts cannot send or overwrite the previous account's
input. Changing identity or recovery scope, or retiring offline access, clears
active local pending copies with the existing discard notice. Persisted drafts
and queued input remain under their original storage owner; they are not
reassigned or sent under the replacement identity. Live state replaces cached
roster data on connect, and chat resumes from its saved transcript cursor. The
cached transcript opens at its latest messages without an initial scroll animation.
It retains participant and completed-work timing information and the last task
progress card for display while connecting; live Gateway results replace those
cached facts in place. Cached progress does not authorize offline actions. The
Details panel also retains its last child-activity preview while reconnecting.
The default desktop preview shows up to three ordinary child sessions in both
the saved and live presentation. **Show more** reveals the remaining live rows.
Child navigation becomes available only after the complete live child query returns;
an empty or unavailable result removes the saved preview. The
header also retains its last three viewer avatars and overflow count for that
conversation while connecting. The reconnect indicator describes connection
state; the full live presence roster replaces these last-known viewers when it
arrives. The identity-only hello does not clear them. The header retains the
sharing control's displayed mode and geometry while connecting, without enabling
its menu or membership actions until live authority is available.

The cached window also retains resolved link labels, image dimensions, archive
attribution, and avatar source identities. Previously displayed inline thumbnails
can paint with their rows while reconnecting, without a new network read. These
display copies do not authorize opening originals or other Gateway actions.

Thumbnail storage shares the transcript's Gateway and account scope. It holds at
most 32 thumbnails and 8 MiB total, with a 256 KiB limit per image; animated and
full-size originals are excluded. Display facts cover up to eight links and eight
images per retained row, across 80 rows. Thumbnails leave the cache with their
rows, and scope retirement, session reset, or forgetting the browser clears the
affected copies. Missing, evicted, or incompatible data keeps the usual loader.
Media tickets and credentials are never added to these display facts.

The first chat request uses the saved cursor if the cached transcript is ready when
the live message subscription finishes connecting. Otherwise, the live read and
cache restoration run in parallel. Agent switches and stale asynchronous reads
retain their own identity checks. When the cached conversation also has the exact
pending-input page and session metadata, the Gateway confirms unchanged fields
with receipts instead of sending them again. Changed or consumed inputs still
refresh their display, and a missing cache or expired transcript cursor fetches
complete state. These receipts do not grant access; the Gateway checks the current
session and account before confirming any retained data.

Agent pickers and the agent directory wait for a live roster;
stored agent lists cannot establish the current role’s discovery permissions. Short
conversation links use cached routing defaults and session rows before agent
discovery; the Gateway revalidates the established session after connecting.
Unique display-name links use the same cached route resolution, including the
`/dashboard` namespace. Missing or ambiguous names still wait for the Gateway.

Exact conversation links can restore their scoped transcript without waiting for
the sidebar roster or the socket to open. A prepared snapshot supplies the header,
transcript, and composer in the first pane frame, including the selected context-window
badge and last run action. Stop stays disabled until the live connection confirms
permission to stop the run. Cached content stays visible while live history and route
confirmation finish; those checks do not show the header connection indicator.
Dashboard layouts restore before the pane renders, and embedded
HTML widgets restore their last board metadata from the same scoped conversation
cache and start loading the isolated sandbox while connecting. Document requests
still require the current Gateway connection and overlap the live board refresh.
Unchanged widgets keep their iframe; changed, removed, or forbidden boards replace
or clear the cached view. Pending or rejected MCP apps wait for live board data.

加载更多会话可以使侧边栏的热重载快照保持可用。路由名册保留其第一页；侧边栏单独保留其可见行、固定目标以及连接时显示的选定视图。页面视图可以保存和恢复其仪表板目录，而无需等待非活动会话名册。

Boot and roster records retain the existing 30-day expiry, and transcripts keep
up to 80 recent rows (plus rows from the same history entry) for a warm reload.
The snapshot also retains the slash-command catalog and its revision. Warm
startup reuses that list when the Gateway confirms it is unchanged; config,
plugin, and skill changes refresh it through the existing metadata owner.
Saved dashboards restore independently of transcript validation, so a slow
transcript download does not delay their layout. The Gateway still revalidates
the board, its grants, and document tickets on connection.
Older history loads from the Gateway as you scroll up. Cache upgrades discard
older, unbounded transcript records; a connected visit fills the new cache.
The first upward scroll or **Show earlier** refills the Gateway's current history
window before continuing to older pages. Automatic viewport filling does not
trigger this refill. Overlapping cached rows are deduplicated.
Deleting a session removes its transcript and prunes its rows from the saved sidebar without clearing unrelated conversations or sidebar content. An unchanged live handoff reuses the saved sidebar; roster read receipts alone do not trigger another write. Tabs sharing the same saved sidebar write each changed presentation once. A malformed individual transcript snapshot discards only that conversation.
Clearing site data removes local recovery data.
If browser storage is unavailable or no usable record exists, the connection
screen appears as usual.

批准、问题和焦点文档不会读取或发布工作区的温暖状态。独立登录尝试不能仅仅因为其凭据不同或其配对链接被拒绝而删除另一个选项卡的有效许可。退休的范围仍然限于被承认的所有者；实际帐户更换，**忘记此浏览器**，或者清除站点数据仍然会取消受影响的许可。

### <a id="upgrading-existing-browser-data"></a> 升级现有浏览器数据

The account-scoped transcript cache replaces older unscoped derived snapshots;
those old transcripts are discarded rather than attributed to the next account.
A connected visit fills the new cache. Existing unowned drafts and queued input
are preserved for explicit recovery and review, not automatically assigned or
sent. Draft and queued-input attachment stores keep their existing storage limits;
warm transcript thumbnails use the separate bounds above. An older
UI cannot read the new account-qualified outbox keys; rolling back does not
convert that retained input back into an unowned queue.

## <a id="offline-page-reload"></a> 离线页面重新加载

Production builds prepare a generic offline shell and the critical Chat and New
Session interface files, plus the signed-out fallback, through the service worker.
Static asset preparation can use the browser’s existing same-origin proxy sign-in;
only integrity-matched build bytes with cacheable responses are admitted. After preparation
completes, a failed navigation to a built-in app route can use the cached shell,
including when the browser still reports itself online. Network navigation waits
up to 10 seconds before falling back; HTTP authentication responses are not replaced.
Interrupted preparation resumes on the
existing startup/resume checks when the browser returns online, reusing verified
downloads instead of starting over. Preparation is bounded so a stalled download
cannot hold a UI update indefinitely. The existing warm-reload credential and
account checks still decide whether cached conversations may appear. No
Gateway-rendered private HTML, API responses, or authorization tickets are
added to this shell cache.

Once the shell is ready and the browser is online and idle, the service worker
downloads the remaining built-in JavaScript and styles in the background. After
this first download, offline-capable menus and actions can open even if you have
not used them since the update. This includes the interface code for drafts,
queued chat sends, session changes, and reactions; each action keeps its existing
connection and authorization requirements. Downloading the interface does not
make live-only actions or uncached conversation data available offline.

Each update downloads only missing or changed files. Background downloads yield
to page requests, check file integrity, and retain completed files if interrupted;
startup and resume checks can continue the download. Save-Data and slow-2g/2g
connections skip this background download and record the reason in the service
worker console. The critical shell still prepares normally, and files opened
online still cache on use. Connection-speed and Save-Data changes automatically
recheck the background download policy. English interface code is included; other language
catalogs, the isolated Mermaid diagram renderer, and plugin-hosted assets are
excluded from the background inventory and keep their existing loading behavior.

Reloads reuse cached fonts, themes, and the web manifest without contacting the
Gateway. Their URLs follow the combined public asset content rather than the release ID,
so updates that leave the public asset set unchanged keep the same cache entries. An
update from an older release switches to these URLs once. The service worker keeps the current complete build and
one complete previous generation, so older open documents can still load their
cached chunks. An incomplete replacement does not discard the last complete shell.
Unchanged files referenced by the new inventory are retained before older caches
are removed, so an update does not need to download those files again.
After an update, open tabs reload automatically unless unsaved-work protection
blocks recovery; then save or discard the protected work and use the **Reload**
banner. Uploaded profile avatars use private browser caching only when the URL
matches the image's content revision; unversioned URLs and external avatar
fallbacks still revalidate.
Content-addressed plugin interface assets stay in the private browser HTTP cache
across grant renewal; requests reaching the Gateway still require current plugin
authorization, and plugin data remains subject to per-call RPC authorization.

Navigations try the network first. API, download, and standalone
authentication paths do not receive the offline shell. Plugin catalog detail
links under `/plugins/` remain network-dependent because that namespace also
hosts plugin HTTP endpoints. An open tab remains the
most reliable way to keep working through intermittent service.
Until the background download finishes, unvisited views may still need a
connection. Excluded optional assets and uncached external resources may also
need a connection.

## Fresh visits during Gateway downtime

A stopped Gateway cannot serve a page or answer health requests. A prepared
browser can still use the [cached shell](#offline-page-reload), including after
an HTTP `503`. A first visit, cleared cache, or unavailable browser storage needs
a response from a server that remains running.

If your deployment already uses a reverse proxy, it can serve a small holding
page while the Gateway is unavailable. A proxy on the same host covers Gateway
process restarts, but not a host reboot. Covering a host reboot requires ingress
on another host. Direct Gateway connections still fail while its listener is down.

### Example: an existing Caddy proxy

Merge this example into your existing Caddy site. Keep authentication before
`vars` in the same `route`, and retain your upstream address, identity headers,
and other `reverse_proxy` options. Do not replace your authentication configuration.
See [trusted proxy auth](/gateway/trusted-proxy-auth) for that boundary.

```caddy
route {
    # Keep your existing authentication directives here.
    vars openclaw_gateway_proxy true
    reverse_proxy 127.0.0.1:18789 {
        # Keep your existing proxy options and identity headers here.
    }
}

handle_errors 502 503 504 {
    @gatewayProxy vars openclaw_gateway_proxy true
    handle @gatewayProxy {
        header {
            Cache-Control "no-store"
            Retry-After "5"
        }
        @uiNavigation {
            method GET HEAD
            path / /dashboard /dashboard/* /chat /chat/*
            header Sec-Fetch-Mode navigate
            header Sec-Fetch-Dest document
        }
        handle @uiNavigation {
            header Content-Type "text/html; charset=utf-8"
            respond `<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>OpenClaw temporarily unavailable</title>
<h1>OpenClaw is temporarily unavailable</h1>
<p>The Gateway is not responding. It may be restarting or offline.</p>
<p><a href="">Try again</a> in a few seconds.</p>
</html>` 503
        }
        handle {
            header Content-Type "application/json"
            respond `{"error":{"type":"service_unavailable","message":"Gateway temporarily unavailable"}}` 503
        }
    }
    respond "{err.status_text}" {err.status_code}
}
```

The request marker limits this response to failures after authentication.
Authentication failures keep their status. Caddy's
[`handle_errors`](https://caddyserver.com/docs/caddyfile/directives/handle_errors)
handles proxy transport failures, not responses received from the Gateway.
Gateway `401`, `403`, and `503` responses therefore retain their bodies and headers.
The proxy reports unavailability, not an inferred upgrade or successful operation.

The HTML matcher covers only the listed Control UI routes and browser document
requests. Other requests receive JSON with HTTP `503`, `Retry-After: 5`, and
`Cache-Control: no-store`. If you use `gateway.controlUi.basePath`, prefix each
listed UI path with that value. For `/openclaw`, include both `/openclaw` and
`/openclaw/` for the root page. Add other UI paths explicitly, without matching
API, health, download, or plugin endpoints. Keep existing proxy path rewrites.

Validate the merged configuration before reloading your existing proxy:

```bash
caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

Test with a disposable Gateway and your existing proxy authentication. With its
Gateway stopped, an authenticated request can exercise the document matcher:

```bash
curl -i https://openclaw.example.com/ \
  -H 'Sec-Fetch-Mode: navigate' -H 'Sec-Fetch-Dest: document'
curl -i https://openclaw.example.com/healthz
curl -I https://openclaw.example.com/ \
  -H 'Sec-Fetch-Mode: navigate' -H 'Sec-Fetch-Dest: document'
```

Expect HTML `503`, JSON `503`, and a bodyless `503`, respectively. Check the retry
and cache headers on each response. Unauthenticated requests must still follow
your proxy's sign-in policy. After starting the test Gateway, check that its
normal responses pass through. A retry hint does not authorize replaying writes
whose outcome is unknown.

## <a id="gateway-updates-and-suspended-tabs"></a> Gateway 更新和暂停的选项卡

打开的选项卡会检查活动的UI当它返回前台、重新上线或从浏览器历史记录中恢复时构建。如果更新在选项卡暂停时完成，它可以在不接收原始更新通知或打开新选项卡的情况下恢复。

Automatic build-recovery reloads spread their first page check over up to two seconds
and reload at most once per target build every 30 seconds. Reloads wait for the page to be reachable
and respect unsaved-work protection.
The current route and stored drafts survive the reload. If browser storage is unavailable
or reload protection blocks recovery, reload the tab after saving your work;
do not clear site data while drafts or queued messages still need recovery.
Unsent highlighted-text comments in Side chat also restore after a Gateway restart
or page reload, including their quoted text and source anchors. They use the same
Gateway- and account-scoped browser draft storage, not shared session history.
Editing or removing a comment updates that saved draft; sending the Side chat
question or clearing Side chat retires its unsent comments. Incognito comments
remain memory-only. Clearing browser site data removes saved comments too.
While a Side chat comment autosave is pending, the composer shows **Saving…**.
Automatic and in-app reloads are blocked, and a browser reload or close warns
before discarding that unsaved input. Wait for saving to finish before refreshing;
a forced exit can still discard a write that has not committed. Storage failures
keep the comment available in memory with the existing browser-storage warning.

If a view or stylesheet download fails during a network interruption, the open
page keeps checking reachability with a backoff capped at 15 seconds. Coming
back online or returning to the tab wakes that check early. Once the document
is reachable, a cold route retries its import without replacing the page. The
previous page stays visible while the route is pending. A persistent import
failure can still require a guarded reload because browsers can retain failed
module downloads. Failed Vite CSS preloads also require guarded recovery to avoid
opening a view without its styles. Optional font and theme stylesheet failures do not trigger
document recovery. Unsaved-work protection still applies, and the manual
**Reload** action remains available.

During startup, slow app downloads keep the **Control UI is still loading**
notice without interrupting the download. After the document finishes loading,
the app gets another 12 seconds to render before recovery starts. If the
Gateway is unreachable, startup recovery keeps probing with a backoff capped
at 15 seconds. It allows up to three automatic recovery navigations; if fresh
pages still cannot start, use **Try again** or the troubleshooting guide.
Network failures and **Try again** preserve service-worker registrations and
their offline caches.

Unsaved file edits block automatic and in-app reloads, even after you close their
previews or switch conversations. Reopen each edited file and save or discard its
changes, then retry the reload. If a server update makes the editor unavailable,
choose **Review file drafts** in the reload notification. You can copy or download
each retained draft without connecting to the Gateway, explicitly discard resolved
drafts, then try **Refresh** again. **Keep drafts** leaves them protected in this tab.
Each draft shows the session title, session key, and pane position captured when
the file was opened, so matching filenames remain distinguishable. Newer edits
remain protected if they change while you review an older draft.
File edits stay in memory in the current page. After editing a file, the browser
asks for confirmation before an ordinary reload or tab close, including when the
file preview is closed. Cancel keeps your edits available. Saving or explicitly
discarding the last draft removes this protection. Confirming the reload or tab
close discards the unsaved edits; it does not save them to the file.

## <a id="visualizations-during-a-connection-loss"></a> 连接丢失期间的可视化

当与同一网关和帐户的连接暂时断开时，已渲染的内联可视化将保持其 iframe 和本地交互状态，包括唤醒恢复和 **立即重试**。他们不需要再次下载其内容即可保持可见。重新连接时，客户端重新验证文档；更改的内容或更改的帐户、网关或授权范围将替换旧视图。依赖于服务器的小部件操作在其当前权限建立之前保持不可用。

小部件加载缓慢会在 10 秒后显示等待通知，但不会立即取消工作。它们的 30 秒硬性截止时间和有节奏的瞬态重试允许在不重复出现终端错误的情况下进行恢复。最终的访问失败和脚本错误仍然显示可操作的反馈。外部小部件资源无法通过保留 iframe 来离线使用，并且整页重新加载不会保留小部件未保存的本地交互状态。

## <a id="connection-loss-and-reconnect"></a> 连接丢失和重新连接

An open Control UI keeps its last accepted Gateway capabilities through a temporary
disconnect. Navigation, plugin tabs, attachment limits, and the displayed Gateway
version do not disappear simply because the socket closes. Pages remain interactive
for reading, copying, filtering, and local drafting; actions that require a live
Gateway remain unavailable. Some pages still reload their own data on reconnect,
and unvisited views or external resources may need a connection.

Retained capabilities describe the current client identity; they do not authorize
requests. A new handshake replaces them. Replacing the client or credentials,
stopping the connection, authentication or pairing rejection, and protocol/build
rejection clear that presentation. Canvas capability URLs retain their separate
live-connection lease and are not kept by this policy.

Model Providers, Plugins, Devices, Skills, Profile, Channels, Cloud Workers,
GitHub connection editors, and Session Storage keep loaded data
and unsaved in-memory drafts through a temporary loss of the same Gateway
connection. Editors stay open; actions that require the Gateway remain unavailable
until it is connected. Reconnect refreshes the loaded data without
discarding your edits. Switching identities or losing access still clears the
affected settings. These drafts are not persisted by this behavior: reloading
or closing the tab can discard them, including entered credentials.

Plugin Settings panels, including the Memory overview and memory search, stay open
through the same kind of reconnect. Search results, the typed query, and opened
memory files remain visible; searching waits for the connection, and replies to
requests sent before the drop are discarded. Reopening a file whose read was
interrupted retries it. Changing the Settings agent, account, or access starts a
fresh panel.

Rejected model-default saves return the pickers to the saved configuration.
**Retry** keeps the rejected change with the configuration write owner. Model
edits that have not been sent still survive a temporary disconnect. After
reconnecting, defaults remain unavailable until the current configuration loads;
a failed read does not present the previous connection's defaults as current.

Unsent configuration form edits resume autosave after reconnect only when a
fresh read confirms that their base revision is unchanged. If a submission was
in flight or the revision changed, autosave stays paused for explicit recovery.
Raw configuration edits remain manual-save-only. Reconnect does not replay
plugin installations, setup answers, or other arbitrary actions.

Once a session is established, a dropped Gateway connection does not log you out. The dashboard
stays visible. The sidebar avatar has a green connection dot when healthy, amber during recovery
or suspension, and red when disconnected or a refresh is required. The sidebar footer
explains the interruption without moving the page and briefly shows **Connected** after recovery.
With the sidebar collapsed, a flag beside the avatar appears for four seconds on status changes.
Hover or focus the avatar to reopen it. If the flag would cover a composer or other writing
controls, the avatar tooltip shows only the connection status. Hovering or focusing the avatar
shows no tooltip during normal operation or while the flag is visible.
On mobile, status replaces the header breadcrumb and badges the menu button; opening the drawer
shows the full footer row. Initial connection attempts use the two-second grace;
an observed connection close shows status immediately.

The status includes the total queued messages and session changes, plus **Retry** when an immediate connection
attempt is available. Hover or focus for the redacted connection error. Settings keeps its save feedback
visible alongside connection status. One persistent shell region announces connection changes,
even while the mobile drawer is closed. Native embedded views keep their own connection
chrome, including the status in the embedded Settings header. Connection status does not replace
the Gateway name in the account menu.

The client retries ordinary connection loss automatically with randomized backoff: the first
retry waits 800–960 ms, and sustained failures spread retries across 12.5–15 seconds.
Server retry hints remain minimum waits and can extend beyond that normal cap, with up to
20% additional spread. The Gateway's WebSocket ping/pong keepalive detects dead
peers on the server, but browsers cannot observe those frames or receive a close
over a silently dead link. A connected, visible tab checks inbound silence every
five seconds. After two advertised heartbeat intervals (60 seconds by default),
or 15 seconds after the first request sent since the last inbound frame, it sends
one read-only `health` request without active integration probing. Sent requests
still count after they time out; any inbound event or response resets that clock.
It reconnects only if no event or response
arrives during the next 10 seconds. A locally closed socket is retired immediately;
recovery does not wait for an unreachable peer to finish the WebSocket closing handshake.
Any inbound traffic proves the link is alive;
a responsive but busy Gateway is not reconnected just because application ticks
are delayed. Hidden tabs do not probe; returning to a suspended tab uses the
existing wake recovery after two advertised heartbeat intervals of silence.
An individual request timeout does not reset a socket that is receiving traffic.
Reconnecting does not replay
arbitrary requests; read owners retry their reads, and write owners reconcile
uncertain outcomes. Gateway startup hints keep their separate bounded timing
(100–2000 ms), with up to 20% additional spread across reconnecting tabs.
If a dropped connection interrupts a Usage export, the export shows an error. Once
the connection returns, choose **Export** again; exports are not replayed automatically.
If the browser provides no reason for the disconnect, the connection tooltip explains that
the connection was interrupted and whether automatic reconnection is underway. It retains
the WebSocket close code for troubleshooting; specific Gateway errors keep their explanation.
Open the account menu and use **Retry now** to request an immediate attempt when offered.
Sign-in failures use the sign-in flow, and a required dashboard refresh uses its reload flow;
retrying the connection does not replace either action. Live updates and realtime/session actions pause until the connection
returns. Chat remains editable without a pre-queue helper. The conversation-specific outbox
summary appears only after a message is queued, alongside the actual queued message.

Ordinary text and attachment sends require successful admission to the current tab's
Gateway/session-scoped browser outbox. Eligible messages resume automatically after connection
and account recovery, but an active run or an open queued-message edit can keep
new sends waiting. **Inbox → System** shows local submissions that failed or
need recovery, with **Review** opening their conversation and its existing recovery
controls. Ordinary queued messages stay in the chat queue; they do not raise Inbox attention.
The account and connection indicators describe identity and connectivity, not message delivery.
The composer count covers only its conversation and does not promise automatic sending.
Draft text and saved messages awaiting destination recovery are separate.

Send stays unavailable while the browser is making its first Gateway connection
or the connected chat is finishing account recovery. Your draft stays in the
composer. Once recovery finishes, ordinary messages can enter the queue even if
chat history is still loading. If the browser already knows the account for this
Gateway, you can still queue messages during a disconnect. Stop and approval
controls keep their existing availability.

这些收件箱条目是当前帐户浏览器 tab/Gateway 发件箱的只读视图，而不是新的服务器端或跨设备收件箱。它们显示可用的对话标签，而不是消息文本、附件名称或私人错误详细信息。审核不会重试或丢弃任何内容，并且条目不能独立于其待处理副本而被驳回。断开连接时，本地审核仍然可用；依赖于服务器的收件箱操作仍然不可用。从“设置”返回到工作区以打开“收件箱”。如果存储失败，Composer 会保留未发送的输入并显示恢复指南。

需要实时连接的控件在离线时保持不可用。 **Stop** 可以对精确的本地运行 ID 进行排队以进行重播。仅会话停止不会重播，因为在连接返回之前，较新的工作可能会在该会话中开始。

排队的消息遵循队列中显示的顺序，包括重新连接后加载附件字节时进行的移动。已发送的消息保留其位置。如果另一个窗格正在编辑消息，请先完成或取消该编辑，然后再在其中移动消息。成功重试会清除该编辑冲突通知。在其他窗格释放其编辑后打开排队消息编辑器会清除先前的编辑冲突通知。

如果连接在编辑过程中中断，编辑未发送的排队消息仍然是安全的。使用输入法确认文本可以使排队消息编辑器保持打开状态；合成完成后再次按 Enter 键以保存编辑。当您切换对话时，打开的排队消息编辑仍然可用，即使在访问足够多的聊天以替换旧的缓存视图之后也是如此。完成或取消编辑以释放保留的对话。开放的排队消息编辑还会阻止网关更新后自动重新加载 UI。即使在切换到另一个页面后，在重新加载通知中使用 **Review edit** 也可以返回其对话并拆分。保存或取消编辑，然后使用 **Refresh 获取完整功能** 继续。显式浏览器重新加载不会保留未保存的排队消息更正。如果另一个窗格更改或删除该消息，编辑将保持打开状态：复制您的更正，取消编辑，并在重试之前查看队列。已满的队列要求您等待或删除消息。如果浏览器存储阻止保存编辑，请保持选项卡打开并在释放存储之前复制更正内容。成功保存会清除之前的错误。

由于网关挂起、重新启动、启动或无法访问而失败的页面和侧边栏刷新不会显示内联错误：页脚连接指示器拥有该状态。每个面板都会保留其最后的数据，并在网关再次接受工作后自动刷新。代理选择器和代理目录在重新连接时会清除其名册，并等待新的授权列表，包括同一用户的角色发生更改时。重新连接到同一网关和帐户时，已建立的对话名称在浏览器选项卡和聊天标题（包括拆分视图）中仍然可见。其他刷新失败与其消息一起保持可见，并在网关再次可用时自动重试。这些刷新标注没有手动 **Retry** 按钮。

当代理身份保存中断时，其编辑器会在重新连接时保留保存状态。如果仍然选择同一代理，则草稿仍可供再次审阅和保存；中断请求产生的延迟结果无法清除较新的编辑。

重新连接后，将根据网关检查打开的对话链接。如果网关确认对话不再存在，例如网关重新启动后的隐身对话，页面将显示 **Session not found** 以及打开主会话或浏览会话的操作。连接失败或当前侧边栏页面中丢失的对话不算作删除。

Offline cache downloads yield while conversations, routes, and plugin interfaces
load, including during the service worker's first installation. Downloads run in
bounded batches at low priority. Interrupted downloads retain completed assets
and resume after foreground imports and Gateway requests settle.

Menu bodies load when opened instead of downloading speculatively while the page
is idle. First open can briefly show a loading row; later opens reuse the loaded
body. Declared next-route preloads still run after the current page is ready.

When reconnecting to the same Gateway and account, the existing conversation
history requests changes since its last cursor. The sidebar refresh runs alongside
that history recovery instead of waiting for it. Its retained labels stay visible
until the fresh authorized roster arrives; first loads still prioritize the open
conversation before loading the roster.

Opening a view for the first time can fail if its interface files cannot be downloaded.
This also covers the workspace shell in source-backed development previews.
If the shell fails to load, text entered in its loading screen stays editable below
the error and blocks automatic and in-app reloads. Copy it somewhere safe, clear
it, then use **Reload**. Once the chat pane opens, normal draft handling takes over.
If the conversation cannot open, the same early text stays editable below the
route result. Copy it before opening another conversation; navigation discards
that input and never sends it to the replacement conversation.
The UI waits for reachability and reloads automatically, subject to reload protection
and the 30-second loop guard. You can also use **Reload**. The same error can occur after an update;
it does not by itself mean a new version was installed. If unsaved work blocks the
reload, follow the displayed save or cancel guidance, then try again.

延迟的历史记录刷新会保留任何较新的运行及其实时输出。运行完成后，新的空闲响应可以清除陈旧的忙碌指示器。

瞬时历史记录和实时订阅读取会在对话和连接保持当前状态的情况下重试并进行回退。当打开的对话恢复时，左下角的连接指示器显示 **Restoring…**。聊天上方不会出现额外的恢复通知；缓存的文字记录和草稿仍然可用。在现有的 60 秒消费者恢复窗口内，每个历史记录尝试都有 30 秒的截止时间。仅在其先前的观察者安全协调后，订阅获取才会重试。如果恢复仍然不成功，一条历史记录通知会提供 **Retry**，它会重新加载对话并恢复其实时订阅，包括批准更新。权限和其他终端故障仍然可见，而不是默默地重试。

After a graceful Gateway restart, each marked running root conversation receives
one standard resume input. Accepted user messages captured in that shutdown's
marker follow it in FIFO order, even while this browser is closed. Each sender must still
have current authority; an unavailable or revoked sender gets an ordinary failed
send that can be resent. New input uses normal steering and queue rules while the
resumed run works.

A crash or forced kill does not resume work automatically. Stored conversations
remain available for a new message. At startup, accepted queued input without a
live owner or graceful-restart marker becomes a cancelled send with its text intact,
so you can review and resend it. It does not count as pending work. Legacy interrupted
input remains inert. The browser preserves submission IDs when reconciling uncertain sends.

When the Gateway acknowledges a send, including a duplicate submission, the
Control UI marks it sent. The browser keeps any payload needed to display
server-held input until consumption or cancellation is confirmed.
Confirmed server custody does not block later browser-queued
chat sends.
Local commands such as `/compact` and `/reset` in the same browser outbox wait
for live accepted work. Legacy interrupted input without a live owner is inert and does not block later commands. An independent
authorized reset from another client can cancel pending work, as with other session resets.
If the Gateway is holding that input for a later turn, it appears in the queue
above the composer. Removing that row withdraws the exact queued message without
stopping the active turn. Once cancellation is confirmed, the removed prompt and
its attachments disappear from the queue and conversation, including after a
reconnect or reload. Server-held messages cannot be edited or reordered.
If the message has already started, Remove leaves the active run alone; use Stop
to interrupt it.
Stopping a turn or an unsuccessful send can still leave a cancelled prompt with
recovery guidance; those actions do not remove the prompt.
Incognito chats keep their existing cancellation behavior: Remove cancels queued
work, but the cancelled-message notice remains until the private session ends.

Acknowledging a duplicate submission retires its pending browser copy even when
the original message is outside the latest history page. Reconnect does not need
to scan old history to establish delivery. Loading older history shows the saved
message in its original position without adding a second copy.

停用已交付的附件不会放弃运行的完成情况。如果浏览器错过了该完成，则确认同一会话和运行已完成的队列恢复读取会清除陈旧的运行指示器并恢复排队输入。

排队附件使用浏览器的 IndexedDB 中的二进制 Blob；发件箱仅在会话存储中保留传送元数据和有效负载引用。附件字节保留在排队的输入中；即使配置的主会话默认值发生更改，捕获的队列元数据也拥有其目标。所有附件必须在消息被接受之前存储，并且所有附件在发送之前必须可读。失败的录取导致草稿未发送。丢失或无法读取的排队有效负载会留下可见的行并提供恢复指导；浏览器绝不会只发送剩余的附件。二进制发件箱存储需要浏览器存储访问。在普通 HTTP 上，每个页面加载都使用新的有效负载所有者，因为 Web Locks 不可用；重新加载和重复选项卡在发送之前复制有效负载，并保留旧的有界有效负载以进行浏览器存储清理。网关连接限制仍然适用。

发件箱为每封邮件保留最多 25 MiB 附件，并在该浏览器源中保留 250 MiB，具体取决于浏览器自身的配额。排队的有效负载没有基于年龄的到期时间。交付或丢弃释放它们；关闭选项卡或中断选项卡复制或清理可能会在该范围内留下孤立的有效负载。如果在发送或丢弃队列后容量仍然已满，请在清除此站点的浏览器存储之前保存所有需要的草稿。这还会清除浏览器本地草稿和登录状态。发件箱队列属于浏览器选项卡；它们与可重新启动恢复的作曲家草稿不同。隐身会话保留其现有的仅选项卡内联发件箱及其较小的浏览器存储限制；它们从不在 IndexedDB 中存储排队的附件 Blob。

Duplicating a tab copies the same submission IDs. Once opened, the duplicate claims its own
payload copies and resumes pending sends with their original IDs after account
recovery. The Gateway recognizes recorded submissions instead of starting them again.
A duplicate first opened after the source discarded or delivered a message may
instead report missing attachments. Independent tabs do not share newly authored outbox messages.

After connecting, chat waits for account-scoped recovery before accepting or sending ordinary
messages. During this brief check, submitted text and attachments stay in the composer. Offline
queues resume once recovery is ready, unless the session still owns an unresolved initial turn;
that first message also retries automatically with its original submission ID.
An explicit rejection keeps **Retry** available. While disconnected, a
notice above the composer says the initial message is unresolved; the composer still accepts
queued messages.
If the initial message is waiting for recovery, its chat shows a loading placeholder
until the message can be restored, rather than the empty new-chat welcome screen.
Recovery notices appear below the composer and clear when the blocking condition resolves.

Until the Gateway acknowledges a chat send, it stays pending, including when
the frame was written but its acknowledgment times out or the socket closes.
If the connection stays healthy, an acknowledgment timeout or retryable rejection
automatically retries the same submission, honoring the Gateway's retry delay.
This also applies to the first message and memory-only sends.
While disconnected, it shows **Waiting for reconnect**. On the first accepted
connection with the same identity and recovery scope, the browser resends
attempted pending messages in queue order, preserving each original `runId` and
`idempotencyKey` and their original conversation identity. Replacing or deleting
the conversation cannot redirect the retained input. A stored attempt without
its original conversation identity stays in **Needs review** until an explicit
Retry binds it to the conversation you are viewing.
An acknowledgment or duplicate response marks the message sent;
it does not mean the agent has finished its reply.

The Gateway checks the recorded submission before dispatch. A matching user
transcript row or durable input receipt prevents another turn or transcript
append, including after the in-memory deduplication cache expires or the Gateway
restarts. This also covers attachments, commands sent through `chat.send`, and
per-message overrides. Reusing a recorded key with different content is rejected.
The guarantee applies while that submission record remains in the same session;
it does not restore deleted sessions or resume interrupted agent work.
Queued input captured in the graceful-shutdown marker follows the session's resume
input under each sender's current authority. A crash does not trigger queued-input
reconstruction; later graceful restarts do not adopt those older rows.

**Discard** stays available while a message is pending. It removes only this
browser's outbox copy, not work the Gateway already accepted. It does not undo or
cancel a delivered message. Local commands that use other RPC methods retain
their own recovery behavior; reconnect does not blindly replay arbitrary actions.

被网关拒绝的普通消息将保留在带有 **Not sent** 页脚的会话中。使用 **Retry** 重试或使用 **Discard** 删除其挂起的浏览器副本。重新加载选项卡后丢弃仍然有效；它不会取消网关工作或删除对话历史记录中已有的消息。

如果网关报告`/steer`或`/redirect`消息启动失败，Control UI会在composer仍为空时恢复提交的草稿。它保留较新的文本、回复和附件。如果您切换了对话，恢复仍保留原来的对话。如果在命令挂起时在页面及其停靠栏之间移动主页，则恢复将遵循当前的主页编辑器并保留在其中输入的任何较新的草稿。

排队的消息和草稿使对话和代理在创建时保持选中状态。切换代理、打开分割窗格或重新加载不会将它们移动到另一个目标。当拆分窗格显示相同的对话时，访问其他对话后返回到较旧的窗格不会替换较新的保存的草稿。文本、选定的收件人、引用的回复、目标模式和附件遵循相同的草稿修订版。即使在您输入文本之前，选定的回复也可以通过预览和原始消息目标重新加载。取消回复会清除该选择，而不丢弃文本。发送传输对已提交消息的回复；仅当您尚未开始更新的草稿时，失败的接纳才会恢复它。在分割窗格之间快速切换可以使最后选择的对话保持活动状态，包括在缩小窗口时。字面上的 `global` 对话会保留其捕获的代理；除非网关配置了全局会话范围，否则代理的主要对话保持独立。

Older browser state may have combined several destinations into one bucket. The Control UI uses
metadata version 4 (`openclaw.control.chatComposer.v4:`), migrating version 1, 2, and 3 records
directly when their destination is still identifiable. It verifies the new metadata before
removing an older source, retaining complete sources when storage or recovery capacity blocks
migration. This metadata change does not change the IndexedDB schema or durable-draft keys. Saved
input awaiting review appears as compact **Unsent** or **Draft** rows directly above the composer.
Open the intended non-Incognito conversation with an empty composer and queue, choose **Restore**,
and confirm the displayed conversation. **Delete** asks before removing a saved copy. Recovered queued messages stay paused: check for
previous delivery before using **Retry**. Recovered attachment drafts return to the composer
without sending. Reconnect, a replacement session, or enabling Incognito while confirmation is
open cancels the transfer; confirm again in the intended conversation. Older attachment drafts
whose destination is known stay cleared when that destination has a newer clear. Ambiguous saved
data remains available for review. Queued Blob references and original submission IDs survive
both automatic migration and explicit destination recovery. Credential-bound messages are shown
only under their original Gateway credential scope, including when an older bucket contains
messages from several scopes. Moving a message into or out of recovery does not delete its bytes;
cleanup follows verified delivery or discard and accounts for retained recovery messages too.
When the original conversation's loaded history proves a saved queued submission was delivered,
its recovery copy is removed automatically. Proof requires the exact submission ID on a durable
user message in the same conversation and, when recorded, the same physical session. Matching
text or a local display copy is not proof. Any draft or other unresolved input in the row stays
available; recovery never sends a message automatically.
If the destination changes, a newer draft appears, or storage fails, recovery keeps the source
available rather than overwriting newer input. Do not clear browser site data
while you still have saved messages or attachment drafts to recover.

如果浏览器关闭其草稿数据库连接，下一个存储操作会自动打开一个新连接。恢复存储错误出现在composer上方；它们并不意味着消息已丢失目标或浏览器存储空间已满。如果错误仍然存​​在，请重新加载以重试，从而保持站点数据完整。

在网关解析初始连接时，在没有可用热状态的情况下首次打开和重新加载会显示一个小的动画 OpenClaw 标记，包括当身份验证来自可信代理或 Tailscale 而不是浏览器存储的凭据时。仅在初始连接失败或网关主动拒绝身份验证（错误的 token/password、缺少可信身份、撤销配对）后才会出现登录门。瞬时连接失败自动重试；身份验证失败说明了需要您输入的内容。

## <a id="reloading-a-session-link"></a> 重新加载会话链接

经过身份验证的应用程序文档具有与 `control-ui-config.json` 相同的表示和功能配置，因此第一个渲染可以使用配置的助理身份，而无需等待 WebSocket。这些文档使用私有的、无存储的缓存。公开和未经身份验证的文档不携带受保护的引导程序数据；应用程序在连接启动的同时启动其配置请求。重新连接和配置更改事件会刷新服务网关的配置。
