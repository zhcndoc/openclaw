---
summary: "iOS 节点应用程序：连接到网关、配对、设备功能和故障排除"
read_when:
  - "配对或重新连接 iOS 节点"
  - "使用 Siri 或快捷方式启动实时语音"
  - "在 Apple 手表上使用语音输入和语音回复"
  - "设置独立 Apple 观看语音"
  - "启用或排查直接 Apple Watch 节点"
  - "从源码运行 iOS 应用"
  - "调试网关发现或 iOS 节点命令"
  - "选择本机聊天会话的颜色"
  - "暂停或唤醒会话"
title: "iOS 应用"
---

可用性：官方 iPhone 应用程序可在 [App Store](https://apps.apple.com/app/openclaw-ai-that-does-things/id6780396132) 上获取。本地开发构建也可以从源代码运行。

该应用程序需要 iOS 26.2 或 iPadOS 26.2 或更高版本。

## <a id="what-it-does"></a> 它的作用

- 通过 WebSocket 连接到网关（LAN 或 tailnet）。
- 公开节点功能：屏幕快照、相机捕获、位置、通话模式、语音唤醒和选择加入健康摘要。
- 接收 `node.invoke` 命令并报告节点状态事件。
- 从代理表面（文件）以只读方式浏览所选代理的工作区：目录深入、语法突出显示的文本预览、图像预览和共享表导出。无写操作；预览的大小受到网关的限制。
- 为每个配对网关保留最近聊天会话和记录的小型只读离线缓存：冷打开立即绘制最后已知的记录，并在网关响应后刷新，最近的聊天在断开连接时保持可浏览，并且 reset/forget 清除受保护的本地缓存。
- 将在持久的每个网关发件箱中断开连接时发送的文本消息排队（最多 50 个）：在记录中显示排队的气泡，在重新连接时按顺序刷新，而不会在重试时重复发送，保持持久性，直到保存的历史记录确认发送，在显示 retry/delete 操作之前通过退避重试，并在离线 48 小时后过期而不是发送； reset/forget 使用缓存清除队列。
- Long-press a queued or **Not sent** message and choose **Edit** to move its text and attachments back into the composer, below anything you already typed. Edit is unavailable while the message is sending or confirming, or when delivery is unknown, because the Gateway may already have it. If the Gateway rejects a message on its final attempt, or it expires before it was ever sent, and chat history loaded afterward on the same connection does not contain it, the message returns to an empty, visible composer automatically with a **Not sent: … Your message is back in the composer.** note; otherwise it stays **Not sent** with Edit.
- Send text while a reply is running: tapping Send uses the Gateway's configured queue mode, and `/steer` works as a normal slash command. Touch and hold Send to use the opposite action for that message: **Steer now** when the default is Queue, or **Queue next** when it is Steer. Both choices appear if the Gateway uses another mode or does not report its default. The follow-up appears immediately with its delivery status while the current reply keeps streaming. A menu choice survives reconnect and does not change the session default. Attachments and local session reset/compact commands still wait for the current reply to finish.
- Chat is the single text-and-voice surface. Chat actions can open the full Sessions screen without leaving Chat. In **Settings → Chat**, choose whether to show assistant reasoning and tool activity. Tap the microphone for draft dictation, open its menu to record a voice note, or use the inline Talk control for realtime voice; the Talk control animates from live microphone or playback level while listening or speaking.
- Assistant reasoning is visible only with `/reasoning on` and the local **Show reasoning & tool activity** setting enabled. `/reasoning off` hides it after history reload and relaunch. Tool activity follows the local setting independently.
- Sessions has **Active**, **Snoozed**, **Automations**, and **Archived** scopes. **All Sessions** includes the current agent’s existing main conversation alongside other chats; **Home** remains its permanent sidebar shortcut. Snoozed sessions stay out of the active sidebar and Overview until they wake.
- Agent narration appears inline as each segment finishes, including after reconnect. Narration, tool activity, and the reply stay grouped in one response. Compact-width layouts hide the assistant avatar to leave more room for text; regular-width layouts keep a single top-aligned avatar. Completed standalone bubbles use sender-side tails where the avatar is hidden, and accessible reply containers retain the assistant’s name. Completed chat turns keep all assistant text and media visible in place on iPhone and iPad. Contiguous tool activity and reasoning fold into separate **Worked** disclosures between the visible parts. Collapsed headings list operation kinds and failed, blocked, skipped, or unknown outcomes; expanding a section also shows its total tool-call count. Tap one to inspect that stretch of work; loading older history keeps expanded sections open. Active or unanswered work stays expanded.
- Chat accepts images from the photo picker, camera, Files, paste, and the iOS share sheet. Assistant-generated images render inline from short-lived Gateway artifact URLs, open in a full-screen preview, and remain available after reconnect or history reload without storing image bytes in the transcript cache. Each image's space is reserved at its final size before it loads, so the transcript does not move when it arrives, and an image already shown since the app launched draws again at once from memory. On iPhone, attachments you send sit above your message bubble, aligned to the right, as in the Control UI: one image at its own size, several as square tiles, other files as cards. Photos you sent show from the phone's copy while sending and from the Gateway's thumbnail afterward, including after a relaunch; opened full screen, each one sharpens to the original you sent. The full-screen bar shows a sent photo's file name only when it has one you chose, not a name the app made up when you picked it. A message with only attachments has no bubble. While a message is on its way it is dimmed and shows no time, and an attachment that is uploading shows a ring; when the Gateway confirms it, the time appears in the space kept for it. A message waiting behind a reply or for the connection says **Queued**; one that could not be sent says **Not sent** (tap to try again; touch and hold for Edit or Delete). The composer shows no sending line.
- Choose **+ → File** to attach audio, video, PDFs, text/code, CSV, JSON, Markdown, ZIP archives, and Office documents from Files. Removable chips show filenames and sizes. Files use the Gateway’s advertised attachment size limits and preserve their original bytes through the durable outbox. The file limit also caps the total attachment bytes per message, counting images after resizing; attachments already in an oversized draft stay in the composer when Send rejects their combined size. For older Gateways that do not advertise limits, native chat caps non-image files and the combined attachment budget at 19,464,192 bytes (the decoded budget for a 25 MiB frame), and processed images at 5 MB after resizing. Image source reads have a separate 64 MiB cap to bound resize-input memory; a larger source photo within that cap can be sent when its resized JPEG fits the image and batch budgets. Empty or unreadable files show **Could not attach**; oversized files show **Too large to send**. Sent uploads remain visible after history refresh; sent photos load as thumbnails, while downloading other inbound uploads from native history is not supported yet. Recorded voice notes keep their separate recording flow.
- If a file or video selected in native chat shows **Too large to send** while loading, it has not been attached. Check for its filename chip or thumbnail before sending any accompanying text; a later Send can send the text without the rejected selection. Reduce the file size or choose a smaller file, then select it again. Draft preservation on Send applies to attachments that were successfully added to the composer.
- 助理文件附件具有 **下载文件** 操作。点击它以获取托管文件并打开系统共享表，您可以在其中选择**保存到文件**或其他应用程序。下载使用当前网关连接及其范围内的工件访问；过期或删除的文件必须重新发送。文档数量限制为 100 MB。
- 听写显示何时开始和收听、实时麦克风波形以及到目前为止识别的单词。点击 **Done** 将转录添加到草稿中，或点击 **Cancel** 将其丢弃。附件显示 **正在加载附件…** 和 **正在发送附件…** 交付过程中；失败的照片加载会显示错误，以便您可以再次选择它们。
- 保留 Markdown 段落分隔符，包括列表之前和响应流式传输时。
- 将完整的美人鱼代码栅栏渲染为内联图，并具有 source/copy 控件和全屏可缩放预览。图表渲染使用捆绑资源并离线工作。
- Press and hold any message for its actions: **Add Reaction**, **Copy Message**, **Select Text**, **Reply**, **Listen** (assistant replies), and **Open Full Message** for a shortened reply. A held reply shows its opening lines above the menu, not a shrunken copy of the whole reply. **Select Text** opens the message in a native text view to select any span. Under a reply there is only its time, and its reactions when it has some. Code fences show a copy button that copies the raw code.
- Press and hold an earlier message you sent and choose **Rewind to Here** to edit and resend it. Rewind restores that message’s text and images together. If you edit the text while waiting, the conversation still rewinds, but your draft stays in the composer. Adding an image without editing the text does not cancel the restore.
- **Settings** in the sidebar opens native app settings. **Advanced** opens the Dashboard settings with full Gateway access.
- Speaks assistant messages on demand: press and hold a reply and choose **Listen**. The app plays supported Gateway `tts.speak` clips with the configured TTS provider and falls back to on-device speech when Gateway audio is unavailable or unplayable. Playback stops on session switch or backgrounding.

Open **Automations** in the sidebar to schedule a task for the selected agent. When the agent has none yet, the list offers a few examples, such as a morning briefing or a weekly review; tapping one opens **New automation** already filled in, and examples that need a tool the agent lacks are hidden. Describe what the agent should do, choose when it runs and the chat to run in, then tap **Create**; the Gateway names the automation from its prompt. Open an existing automation from this list, the agent profile, chat details, or an automation link in a chat to edit it, pause it, run it now, see its run history, or delete it. **Open in Dashboard** opens advanced settings for options such as delivery and event triggers.

## Chat text size

Chat text follows the system text styles, like Messages: message text is 17
points at the default text size and follows your system or per-app Dynamic Type
setting in both directions, including accessibility text sizes. Chat keeps its
Inter typeface, which iOS scales on its curve for custom fonts, so message text
is 15 points at the smallest setting and 37 points at the third accessibility
size, where the system font would be 14 and 40. Timestamps, captions and other
secondary chat text never render under 11 points.

At accessibility text sizes, the composer shows a model icon instead of a cramped
model name. Its accessibility label and value still identify the selected model.
Icon glyphs stay within their controls while chat text continues to scale.

## Model sign-in

Open the model menu in the chat composer and choose **Model sign-in**. The menu
remains available during a response, while session settings are saving, and when
no models are listed. Model choices still respect their existing permission and
busy-state restrictions; opening sign-in does not grant permission to change them.

When the selected model cannot send because its credentials are missing or invalid,
a **Model sign-in** link also appears beside the composer. The link stays available
when camera or voice-note capture replaces the model menu. Provider authentication
and Gateway permissions are unchanged.

## <a id="settings"></a> 设置

Open **Settings** in the sidebar to adjust this iPhone or iPad. **Appearance**,
**Voice & Talk**, **Permissions**, **Accessories**, and **Keep screen awake**
are available without a Dashboard connection. To choose which pages to pin,
open **Sidebar** in Settings or tap the edit button next to **Pages** in the
sidebar.

**Storage** shows the size of the local chat cache. **Clear Cache** removes
saved copies of conversations from this device without deleting messages on
the Gateway or clearing local drafts.

**Advanced** opens the Dashboard settings when the current connection has
full access (`operator.admin`). In the **OpenClaw** section, tap the Gateway
name or **Connection** to manage saved Gateways. **Connection details** has
manual and advanced connection options.
The sidebar footer also provides Gateway access: **Add Gateway** when none are
saved, a direct connection-settings button when one is saved, and a quick picker
when multiple Gateways are saved. The picker keeps saved Gateways available even
when they are offline and includes a management action for setup and pairing.
Selection identifies the focused Gateway, not whether it is connected.
Finish recording or delivering attachments and send or clear the current draft
before using the quick picker. It does not move drafts to another Gateway.
**Approvals** opens the native approval inbox and shows the pending count.

**Needs approval** marks sessions with an approval waiting. A dot on the
sidebar button signals that another session needs approval. Open that session
to review the card above the composer. Requests without a known session are
available in **Settings → Approvals**. Gateway administration approvals still
open their Dashboard review page.

A question icon opens a preview without switching chats. The agent and section
headings summarize questions from their sessions, including those outside the
recent list. Completed, cancelled, and expired requests disappear from these
indicators. Answer and credential drafts never appear in previews.

The Gateway must serve Dashboard pages that support the companion iOS app.
If a loaded Settings page does not report that support, a native banner asks you
to update the Gateway. **Open Gateway settings** opens the native connection
screen. Gateway setup and native Settings remain available without Dashboard
support.

Embedded Dashboard pages request native signatures instead of receiving the
app's private device key or a stored device grant in their startup script. The
connection response can carry a device token in memory, as required by the
Gateway protocol; the native authentication path does not persist it in page storage.

QR scanning requests camera permission on first use. If access was denied, the
scanner offers **Open Settings**; allow **Camera** for OpenClaw, then return to
the scanner. Screen Time or device-management restrictions must be changed by
the person who manages those restrictions.

The **Permissions** page shows notification, camera, microphone, speech, location,
contacts, calendars, reminders, and photo access. Permission requests use native
iOS prompts; Precise Location shows the system's current state and links to iOS
Settings. **Voice & Talk** contains this device's Voice Wake, Talk,
Talk control, background listening, and speakerphone settings. Enabling Voice
Wake, camera access, Health summaries, or Always location first asks for native
confirmation.

网关的 Talk 配置拥有提供商、语音和语音语言。保存的 iOS 覆盖不再适用；已停用的应用程序语音语言首选项在启动时会被清除。默认共享指令也会在启动时停用并清除。共享消息仅包含为该共享明确提供的指令。这些更改不会删除网关的 `talk.speechLocale` 选项。

**Accessories** opens Apple Watch and ESP setup. **About** includes build
information, **Diagnostics**, and third-party licenses. **Diagnostics** is
also available on the Gateway connection screen. Channels (`/settings/channels`), Skills
(`/skills`), providers, Talk configuration, and credential management remain
in the Dashboard. **Advanced** opens the Dashboard settings.

侧边栏在嵌入式仪表板中打开这些网关页面，无需 Web 导航镶边：

| 侧边栏目标 | 仪表板路径            |
| ------------------- | ------------------------- |
| 活动            | `/activity`               |
| Systems             | `/systems`                |
| 工作看板           | `/workboard`              |
| 技能工作坊      | `/skills/workshop`        |
| 实例           | `/settings/devices`       |
| 做梦            | `/settings/memory/dreams` |
| 用量               | `/usage`                  |

这些页面需要与“设置”相同的已连接 `operator.admin` 会话。如果没有该访问权限，它们将显示本机网关连接指南。实例打开 **Devices**，它是配对节点和连接的客户端的仪表板所有者。

If the Gateway answers Settings or one of these pages with a plain-text or JSON
HTTP error (for example `gateway.controlUi.enabled: false`, or while Control UI
assets are being prepared), the app shows **Dashboard unavailable** with the
HTTP status and **Reload** instead of the raw response. HTML error pages, such
as a proxy's sign-in page, still load in the Dashboard.

一旦名册到达，本机 **New Thread** 代理选择器就会显示配置的名称或代理 ID。已解决的身份会更新每个选择，而不会延迟选择；配置的名称保持优先，网关的默认身份是 **Assistant**。当选取器打开并保持绑定到所选网关时，目录会刷新。

## <a id="cloudflare-access-sign-in"></a> Cloudflare 访问登录

当网关 URL 或设置代码达到 Cloudflare 访问登录挑战时，点击 **Connect** 以在 OpenClaw 内的系统浏览器中登录网关网站。完成 Access 登录，然后点击 **Done**。选择 **Continue** 以授权应用程序连接并完成任何访问审批。仅在您选择继续后，应用程序才会开始其加密会话传输。应用程序验证返回的会话后，浏览器将关闭，然后继续正常的网关配对。当连接检查已成功时，现有网关凭据、服务标头和 WARP 连接将继续工作，而不会出现额外提示。

该浏览器有自己的应用程序会话。使用 Safari 登录并不能保证您已经在此处登录。仅网站登录并不授权本机连接。点击**取消**停止；使用**在本机网关设置中登录**重试。从后台返回永远不会自动启动浏览器。

如果访问权限过期或被撤销，连接会暂停，网关设置会要求您重新登录。您的网关配对和设备密钥仍会保存。注销 Access 将删除该主机的共享授权并关闭使用该 Access 会话的连接。注销控件遵循重点保存的网关，而不是手动凭据编辑器。按钮上方的 **Access Host** 显示将删除的共享会话的完整、可选来源。访问状态和登录指导也遵循重点配置文件，因此另一个配置文件的注销消息不会出现在其有效会话旁边。使用自己的服务标头的网关保持连接。浏览器可能会保留您的身份提供商会话；这不会让您退出该提供商。 **Forget Gateway** 删除一个配置文件及其活动工作。同一主机上的其他配置文件保留其访问会话；忘记最后一个配置文件也会删除该授权。如果您登录时设置代码过期，请扫描新代码。无效或已使用的设置代码是网关配对错误，不需要新的 Access 登录。

Native pairing, chat, and authenticated media use the Access session. When the
native Gateway is connected with operator admin access, embedded Dashboard pages
reuse the current Access session and native Gateway authorization. The Gateway's
Control UI must support native app sign-in; update the Gateway if the Dashboard
cannot connect, or open native Gateway settings to recover the connection. Access
sign-in alone does not grant operator admin access or replace Gateway pairing.
The share extension asks you to send from OpenClaw for an Access-protected
Gateway. Access credentials are not exported to Apple Watch or cloud workers.

The share extension reuses the connected Gateway's approved TLS certificate pin
and saved custom service headers. Header values stay in the shared Keychain,
not App Group preferences. Reconnect the app after upgrading to refresh the
extension's saved connection. The extension cannot approve a new certificate or
complete browser sign-in; open OpenClaw to review changed trust or use Access.

## Share request admission

The share extension shows **Sent** only after the Gateway explicitly accepts the
request for agent dispatch, not after the agent finishes. Rejected messages and
attachments leave the draft in the sheet with an error so you can correct it.
The Gateway limits share message text to 20,000 UTF-16 code units.

Older Gateways return an acknowledgement without confirming admission. The
extension keeps the draft and asks you to check OpenClaw before retrying and
update the Gateway. That request might already have been accepted: retries are
not deduplicated, so do not resend it without checking the destination session.

## <a id="sessions"></a> 会话

Choose **All Sessions…** in the sidebar to browse **Active**, **Snoozed**,
**Automations**, or **Archived** sessions. Automation-created sessions stay out of
ordinary browsing, including pinned rows, unless selected. Open **Automations**
to find their transcripts; sidebar search also includes matching automation sessions.
Archived and snoozed chats stay out of the sidebar even when pinned or selected;
their open conversations stay open. Saved pins are preserved.

Long-press an eligible session and choose **Snooze**:
**In 1 hour**, **In 3 hours**, **This evening** (18:00 local, only when more than
one hour away), **Tomorrow** (09:00 on the next calendar day), or **Next week**
(next Monday at 09:00). On Sundays, Next week is omitted because it matches
Tomorrow. Each preset shows its local wake time.

**Snoozed** 范围显示 **Wakes** 和预定时间。长按暂停的行并选择 **唤醒会话** 将其提前恢复。当会话的截止时间到达、真正的入站消息到达或代理运行完成时，会话也会被唤醒。固定或存档可清除其暂停状态。受保护的主会话、child/subagent 会话和存档会话无法暂停。

缓存的暂停会话在 **Snoozed** 范围内仍可离线浏览。

暂停仅隐藏活动列表中的会话。它永远不会停止运行、阻止消息或禁用自动化。网关存储唤醒时间，因此可以在连接的客户端之间共享；开放的对话保持开放。

## <a id="session-colors"></a> 会话颜色

长按边栏或“会话”屏幕中的会话以打开其会话操作，然后选取“**Color**”。选择红色、蓝色、绿色、黄色、紫色、橙色、粉色或青色。 **Default** 清除颜色。

彩色会话在会话列表中具有狭窄的前导条纹，并且在聊天中其标题旁边有一个小点。未设置的颜色不显示任何标记。网关存储颜色名称，而不是十六进制值；该应用程序会根据浅色和深色外观调整其色调。

## <a id="reactions"></a> 反应

Saved prompts and assistant replies show their reactions in one pill: up to three
emoji, most used first, and the total once there is more than one reaction. On
your own message the pill sits on the bubble's lower-left corner; under an
assistant reply it sits before the time. VoiceOver reads who reacted with what. Tap the pill to see
each reaction with its count and toggle yours, or choose **Add Reaction** in the
message's long-press menu for the quick palette. **More…** accepts one typed or pasted emoji. Reactions update live while the session is open and do
not create notifications. Reaction controls follow the Gateway's advertised
methods, operator scopes, session cap, and current sharing role; sessions you
can only view show the chips without reaction controls. Archived and catalog
sessions do not offer reaction controls.

## <a id="message-times-and-models"></a> 留言次数及模型

完成的消息组显示过去一周的相对时间和旧消息的紧凑本地日期，以及可用时的使用情况。 VoiceOver 读取准确的日期、时间和时区。助理回复会在已知时显示其记录的原始模型；选择另一个模型不会更改旧的回复。流文本、评论和工具活动不会获得这些页脚。

## <a id="sources-in-chat"></a> 聊天来源

完成的答案最多显示八个紧凑的 **Sources** 卡，用于在答案运行期间由网络搜索或网络获取返回的引用页面。点击卡片读取记录的**搜索片段**或**页面摘录**，然后选择**开源**访问该页面。当没有可用的录制摘录时，会有一张卡片显示。打开预览不会再次检索页面。

源图标遵循网关的自动图标偏好并使用网关的经过身份验证的图标服务。当图标被禁用或不可用时，会出现一个地球仪。会话链接和 GitHub 问题或拉取请求链接保留其现有链接卡。

## <a id="diagrams-in-chat"></a> 聊天图

使用围栏 `mermaid` 块来显示图表。当其关闭栅栏到达或响应完成时，将呈现图表；不完整的流栅栏仍然可以作为代码读取。普通的代码围栏保持其通常的外观。

点击图表可通过捏合缩放打开全屏预览。角菜单可让您在图表及其源之间切换，复制按钮可复制完整的源。如果渲染失败，源仍然可用；临时故障提供**重试图**。

本地源构建在 `pnpm ios:gen` 期间生成捆绑渲染器。在生成 Xcode 项目之前从存储库根运行 `pnpm install`，以便固定的渲染器依赖项可用。

## <a id="requirements"></a> 要求

- Gateway 在另一台设备上运行（macOS、Linux 或通过 WSL2 的 Windows）。
- 网络路径：
  - 相同 LAN，通过 Bonjour、**或**
  - 通过单播 DNS-SD 的 tailnet（示例域名：`openclaw.internal.`），**或**
  - 手动host/port（后备）。

## <a id="quick-start-(pair-%2B-connect)"></a><a id="quick-start-pair-+-connect"></a> Quick start（配对+连接）

On first launch the app walks through a short pairing explainer, then Gateway
setup. It does not present an aggregate permissions page. Optional access is
requested when you use the related feature, or from **Settings → Permissions**.
A permission request presents the native iOS authorization prompt. You can
change granted access later in the iOS Settings app.

1. 使用手机能够访问的路由启动一个已认证的 Gateway。推荐的远程路径是 Tailscale Serve：

```bash
openclaw gateway --port 18789 --tailscale serve
```

对于可信的同一局域网（same-LAN）设置，也可以改用已认证的 `gateway.bind: "lan"` 。默认的 loopback 绑定无法被手机访问。如果 Gateway 还没有完成配置，请先运行 `openclaw onboard`，这样在创建 setup-code 时会有 token 或 password 认证路径。

2. Open the [Control UI](/web/control-ui), select **Nodes**, and click
   **Connect a device** on the **Devices** page. Full access is recommended
   and selected by default; choose Limited access only when you want to omit
   administrative Gateway controls, then click **Create setup code**.

3. 在iOS应用程序中，打开**Settings** -> **Gateway**，扫描QR代码（或粘贴设置代码），然后连接。使用来自 Control UI 或 [`openclaw qr`](/cli/qr) 的移动设置代码 — 不是从 [`openclaw devices join-code`](/cli/devices#openclaw-devices-join-code) 加入 URL 的网关。

   配对网关保留在 **Gateways** 列表中。复选标记标识关注的网关；使用另一行上的螺栓控件以同时保持其操作员会话连接。切换焦点不会断开其他启用的网关。只有聚焦的网关才能接收 iPhone 的承载节点会话，因此相机、屏幕、位置和其他设备命令始终有一个明确的所有者。 iOS 可能会在应用程序进入后台后暂停这些前台连接。

4. 官方应用会自动连接。如果 **Pending approval** 显示有一条请求，请在批准前先查看其角色和权限范围。

   **Settings → Gateway** 会显示已保存的 operator 连接是 **Full** 还是 **Limited** 访问。明文 LAN `ws://` setup 会因 bearer-token 安全性而自动受限。如果它是受限的，请配置 `wss://` 或 Tailscale Serve，从 Control UI 或 `openclaw qr` 扫描一个新的 full-access code，然后重新连接以启用设置和升级。

   Full-access connections also prepare the **OpenClaw Share** extension
   automatically, so sharing a photo or link does not require a second device
   approval. The extension keeps its own Gateway-scoped, node-only credential;
   it does not receive the app's administrative credential. Existing Share
   credentials are not automatically replaced, including after revocation.
   After upgrading, reconnecting an already full-access app also prepares Share
   if it has no credential yet. Existing identities and credentials are reused;
   reconnecting does not restore revoked or removed Share access. To restore it,
   set up the app again with a new full-access code; a revoked Share identity
   then needs `openclaw devices approve`.
   Limited connections still require separate Share approval. Cloudflare Access
   Gateways continue to require sending from the foreground app.

Control UI 按钮需要已与 `operator.admin` 配对的会话。作为终端回退，在 iOS 应用程序中选择一个已发现的网关（或启用手动主机并输入 host/port），然后在网关主机上批准请求：

```bash
openclaw devices list
openclaw devices approve <requestId>
```

如果应用程序重试与更改的身份验证详细信息（role/scopes/public 密钥）配对，则先前的待处理请求将被取代，并创建新的 `requestId`。审批前再次运行`openclaw devices list`。

可选：如果 iOS 节点始终从严格控制的子网连接，您可以选择使用显式 CIDR 或确切 IP 进行首次节点自动批准：

```json5
{
  gateway: {
    nodes: {
      pairing: {
        autoApproveCidrs: ["192.168.1.0/24"],
      },
    },
  },
}
```

默认情况下禁用此功能。它仅适用于没有要求范围的新 `role: node` 配对。 Operator/browser 配对以及任何角色、范围、元数据或公钥更改仍然需要手动批准。

5. 验证连接：

```bash
openclaw nodes status
openclaw gateway call node.list --params "{}"
```

## <a id="health-summaries"></a> 健康摘要

iOS 节点可以返回一份针对当前日历日期的、需用户主动选择加入且只读的 HealthKit 汇总数据。iOS 设备授权和显式的 Gateway 命令授权是彼此独立的门槛。有关设置、调用、载荷字段、隐私行为和故障排除，请参阅 [HealthKit 摘要](/platforms/ios-healthkit)。

## <a id="apple-watch-voice-and-chat"></a> Apple 观看语音和聊天

OpenClaw 有两个独立的手表语音路径：

- **Talk to Claw** 使用 watchOS 听写、通过配对 iPhone 转发的文本以及 Watch 上的系统语音回读，一次一圈。
- Watch 上的 **Talk** 在 iPhone 设置中连接手表后，开始从手表进行实时音频通话。 iPhone 不是它的音频或聊天中继站。

这两条路径都在手表上运行完整的代理或库存 Codex 运行时。网关拥有代理执行和工具策略；手表提供输入、播放和通话控制。

在 Apple 的手表应用程序中将手表与 iPhone 配对，从 **Watch 应用程序 -> 我的手表 -> 可用应用程序** 安装 OpenClaw，然后在两个设备上打开 OpenClaw 一次。

### <a id="talk-to-claw-with-the-iphone"></a> 用 iPhone 与 Claw 对话

此伴随路径不需要单独的 Watch Gateway 配对。它的 Talk 控件可以在配对的 iPhone 上操作 Talk；他们不启用独立的 Watch 通话。

1. 将 iPhone 连接到您的网关并选择您要使用的聊天。
2. 在手表上，打开**与Claw**对话，然后点击**消息OpenClaw**旁边的语音按钮。
3. 使用本机输入表听写并提交您的消息。在手表上保持聊天处于打开状态以听到回复。消息丸还打开本地输入，但不要求口头回复。

iPhone 必须保持可用状态以转发消息。如果其网关连接处于睡眠状态，Watch 消息将使用与 Watch 快速回复相同的有界后台重新连接，并尊重 iPhone 的自动连接设置。在两台设备上更新 OpenClaw。没有所有权信息的同伴聊天负载无法证明安全传递，因此手机会拒绝它并显示需要更新的错误。在所有权检查之前的 Watch 应用程序仍然可以将后台传输标记为已排队。该标签并不意味着手机接受它。检查手机的递送警告并更新两个应用程序，然后再次发送。

两个应用程序都会在确认之前保存交付状态。手表会在等待手机接受时保留原始命令，手机会保存接受的运行及其回复，然后再将结果发回。因此，重新打开应用程序或丢失结果确认可以重新发送保存的回复，而无需再次提交相同的聊天。排队的消息仍然是 **not** 确认网关已处理它。

永久拒绝（例如过期的消息或停用的网关路由）并不意味着电话接受了该消息。手表会记录该结果，而无需重试该命令。重新连接手表或请求刷新还会重试保存的结果传送，而无需提交其他聊天。

If delivery stalls, open **Settings → Accessories → Apple Watch → Message Delivery** on
iPhone. **Delivery uncertain** means the phone cannot prove whether a send
reached the Gateway; check the original conversation before resending. It does
not automatically repeat that send. Saved messages that lack delivery context
appear as **Needs review**. Copy their text to Chat if you still want to send
it, or use **Discard** to delete that text. Completed
cards offer **Dismiss**, which hides the card while preserving its original
receipt for the Watch. Active deliveries offer neither action. Dismiss does
not cancel a Gateway run or extend the reply's expiry.

如果网关接受消息但电话无法保存该接受，则稍后刷新或重新连接会重试本地保存，而不会再次发送。如果应用程序在保存之前退出，则重新打开时发送将被视为不确定。

新命令及其保存的应用程序本地副本将在 48 小时后过期（从原始提交开始计算，而不是最近的重试开始计算）。过期停止自动投递和回复重播；它不会取消远程工作或删除网关对话。过期的应用程序本地副本将在下一次传送操作或打开传送列表时删除，而不是通过后台计时器删除。之前保存的标记为 **需要审核** 的消息将保留在 iPhone 上，直到您丢弃它们或忘记其网关。

手机在“丢弃”或“忘记”后保留仅哈希导入标记，因此旧应用程序的保存队列无法在以后的升级中恢复相同的已删除文本。如果较旧的消息与保存的传送数据或忘记的网关冲突，应用程序将保留其来源并显示恢复错误。请联系支持人员以恢复这些消息。 **Reset Onboarding** 故意擦除所有本地客户端状态，包括旧队列及其导入标记；这不是有针对性的消息删除。

仅大声朗读属于已提交轮次的回复。在 iPhone 上切换网关或聊天会取消待处理的语音回复并清除旧的 Watch 预览。离开 Watch Chat 或将应用程序置于后台会停止播放；如果等待尚未过期，则在返回时可以读取在离开时收到的回复。

语音回复等待时间结束后90秒数和显示**语音回复超时。检查 iPhone 上的聊天。**，包括重新打开 Watch 应用后。取消等待或停止讲话确实可以**不是**取消网关聊天运行或删除排队的消息。如果没有人回复，请刷新聊天或在 iPhone 上检查对话，然后再重新发送。长时间运行和中断的回件交付仍可能需要手动回读。保持网关更新，以便在稍后运行时收集消息时获得可靠的回复归因。

当电话提供聊天或快速回复操作时，它会捕获网关、代理和确切的会话。稍后对所选聊天的更改无法重新定位排队消息，包括共享 `main` 或 `global` 会话。如果该交付上下文不可用，请从 iPhone 重新连接并刷新，而不是猜测目标。

忘记网关会删除其电话传送记录并使旧命令无效，即使您再次配对同一网关也是如此。断开连接的手表无法立即远程擦除；当它收到手机的拒绝时，它会清除陈旧的命令。手表的 **Forget direct setup** 操作仅影响其单独的直接连接，而不影响 iPhone 继电器。

这些是 [app-local SQLite 期刊](/reference/database-schemas#apple-companion-delivery-journals)。它们会在应用程序打开时迁移，并且不需要网关数据库升级或 `openclaw doctor` 运行。

### <a id="standalone-voice"></a> 独立语音

独立语音需要具有网关控制的 WebRTC Talk 的当前网关、与 `operator.admin` 进行设置的 iPhone 连接以及手表可以独立访问的安全网关 URL。使用与 [direct Watch 节点设置 ](/platforms/ios#optional-direct-apple-watch-node) 相同的安全端点和初始配对要求：watchOS 必须信任 HTTPS 证书，并且当 Watch 远离手机时，仅 iPhone 或仅 tailnet 路由是不够的。

1. 在具有 `webrtc` 传输的网关上配置实时 [ 通话模式 ](/nodes/talk) 和支持 `gateway-control-v1` 的 provider/authentication 组合，并返回带有 UDP 候选的 ICE-lite 答案。提供商凭据保留在网关上。
2. On iPhone, open **Settings → Accessories → Apple Watch → Connect Apple Watch**.
   Voice access is included in normal Watch setup; there is no separate
   voice enable setting.
3. 在设置代码过期之前在手表上打开 OpenClaw。在 Watch**上打开**Talk 并等待 **Ready to talk**。
4. 点击 **Start**，允许麦克风访问，并在出现提示时选择代理。将 OpenClaw 保持在屏幕上，直到显示 **Connected**。单独打开语音屏幕并不会启动麦克风。
5. 说话，根据需要使用**Mute**或**Unmute**，然后点击**End**结束。屏幕显示最新的用户和助理成绩单；网关保留对话历史记录。

一次性设置为手表提供了自己的节点凭证和操作员凭证，其中包含 `operator.read` 和 `operator.talk`。它不会授予管理员访问权限或复制 iPhone 保存的网关令牌或密码。设置配置存储在手表钥匙串中；颁发的设备凭据存储在其受保护的本机状态 SQLite 数据库中，范围仅限于该网关。如果设置不完整或过期，请从 iPhone 设置重新发送。与较旧的仅节点设置配对的手表再次需要 **Connect Apple Watch** 来授权语音。现有的授权不会悄悄扩大，被撤销的访问权限也不会自动恢复。配对不会开始通话或打开麦克风。

音频在手表和提供商之间使用本机 WebRTC 和 Opus 而非 UDP。安全网关 WebSocket 承载呼叫控制和转录事件，而不是麦克风音频。网关控制提供商工具和代理咨询；手表不会打开提供商数据通道或接收永久提供商 API 密钥。不支持的 provider/authentication 或传输选择明显失败，而不是切换到不同的语音路径。原生Watch传输需要ICE-lite；单独支持网关控制的 WebRTC 是不够的。

提供商错误通知会显示在手表上，而不会结束其他活动的通话。你可以再尝试一下；显式会话关闭或不可恢复的连接失败仍然会结束呼叫。

每个新呼叫都为其选定的座席使用单独的会话。网络恢复是有限的，并保持代理和聊天会话； **Try Again** 终端错误后开始新的呼叫。这不会恢复 iPhone 当前选择的聊天，并且同伴聊天和批准功能仍使用 iPhone 中继。

对于 OpenAI 网关控制的 WebRTC 呼叫，网关在设置期间安排 30 分钟的活动会话租用；音频活动不会更新它。当手表收到租约到期的会话结束事件时，它会显示 **Call unavailable** 并且不会自动重试。将 OpenClaw 带到前台并点击 **Try Again** 开始新呼叫。租赁不保证提供 30 分钟的可用音频，并且通话可能会提前结束。

已建立的通话使用背景音频，不会仅仅因为显示屏变暗或应用程序背景而有意结束。连接之前启动后台会停止，并显示一条消息，要求您将 OpenClaw 保留在屏幕上。返回、点击 **End**、禁用、更改或忘记手表的网关连接、音频中断或不可恢复的故障都会结束通话。

物理手表 microphone/speaker 路由、腕式操作、Wi-Fi/cellular 切换、电池使用和多小时可靠性仍需要设备验证。模拟器测试和本机 macOS 提供商音频检查不会建立这些行为。这不是任意始终在线的网关连接：watchOS 低级网络依赖于活动的音频会话。 UDP 必须可达； Watch 传输不配置 TURN 中继或 TCP/WebSocket 媒体回退。

## <a id="review-command-approvals"></a> 审查命令批准

与 `operator.admin` 的操作员连接或网关明确定位的配对 `operator.approvals` 连接可以查看 iPhone 上待处理的执行请求。批准卡显示网关经过清理的命令预览、警告、主机上下文、过期以及仅由该请求提供的决策。配对的 Apple 手表通过现有的 iPhone 继电器接收相同的审阅者安全提示，并提供紧凑的允许 once/deny 决策子集。 Direct Watch Gateway 模式不带有批准提示。

Approval push alerts require current `operator.approvals` and `operator.read`
access, plus visibility of the request. Devices paired through OpenClaw ID use
current ID membership and role permissions, even when their linked local profile
has a broader role. Removing that membership or narrowing its permissions stops
new approval alerts. Cleanup notifications may still clear an earlier prompt.
Separately paired local devices retain their local permissions.

批准状态与 Control UI 和支持的聊天界面共享。第一个提交的答案获胜。在另一个表面解析请求后、在远程解析通知后以及每当解析确认可能丢失时，iPhone 和 Watch 都会获取网关保存的终端记录。在回读确认请求是否仍处于待处理状态之前，操作将保持不可用。

批准所有权绑定到所选网关。切换网关无法将旧提示应用于替换连接。早于统一批准方法的网关会回退到已发布的 exec 特定方法；保留的终端状态和更丰富的跨表面结果需要更新的网关。

## <a id="answer-agent-questions"></a> 回答代理问题

聊天将待处理的网关问题显示为与 `operator.questions`（或 `operator.admin`）的操作员连接的本机卡。卡片支持单选和多选选项、选项说明、自由文本 **Other** 答案以及到期倒计时。重新连接从网关重新加载待处理的问题。当此设备应答、另一个表面首先应答或者问题过期或被取消时，卡将锁定。

## <a id="optional-direct-apple-watch-node"></a> 可选的直接 Apple Watch 节点

直接模式会为手表提供其自己的已签名节点身份和 Gateway 连接。 当 OpenClaw 处于活动状态时，即使配对的 iPhone 不可用，支持的节点命令仍可通过手表的 Wi-Fi 或蜂窝网络工作。

要求：

- iPhone 已连接到 Gateway，并具有 `operator.admin` 权限范围。
- 安装代码会公布一个 `wss://` 的 Gateway 端点，该端点使用 watchOS 信任的证书；手表会轮询对应的 `https://` 源。普通 HTTP 以及仅自签名或仅指纹信任都不受支持。有关端点配置，请参见 [Gateway 拥有的配对](/gateway/pairing)。手表无法独立访问回环、仅 iPhone 和仅 tailnet 路由。
- 蜂窝网络使用需要一款支持蜂窝网络的 Apple Watch，并且已开通有效服务。
- OpenClaw 在手表上处于活动状态。非语音直接节点使用短HTTPS轮询，并在应用程序返回前台时重新连接；它不维护通用后台连接。独立语音使用单独的活动音频网络路径。请参阅 Apple 的 [watchOS 低级网络指南](https://developer.apple.com/documentation/technotes/tn3135-low-level-networking-on-watchos)。

设置：

1. On iPhone, open **Settings → Accessories → Apple Watch**.
2. 点击**连接Apple手表**。
3. 在短期安装代码过期之前，先在手表上打开 OpenClaw。
4. 使用 `openclaw nodes status` 验证独立的 Apple Watch 行。

设置代码包含 Watch 节点的短期引导凭证和有限的 read/Talk 角色；将其视为密码直至其过期。它从不包含 iPhone 保存的网关密码或令牌。配对后，手表会存储自己的设备凭据并删除引导凭据。相同的设置涵盖以下命令和 [ 独立语音 ](/platforms/ios#standalone-voice) ；呼叫仍需要 **Start** 和麦克风权限。同伴聊天、iPhone Talk 控制、批准和现有的 `watch.*` 通知流程仍然是 iPhone 中继功能。

`watch.notify` 收据报告手表运输交付或排队，未完成尽力 iPhone 通知镜像。在开始新的手表传输或手机镜像之前检查取消；它无法召回已交给 WatchConnectivity 的工作。一旦手机镜像被移交，它就会独立于调用而继续进行。

watchOS 直接节点命令：

| 表面       | 命令                       | 笔记                                                   |
| ------------- | ------------------------------ | ------------------------------------------------------- |
| 设备        | `device.info`, `device.status` | 手表身份、电池、温度、存储和网络。 |
| 通知 | `system.notify`                | 在应用处于活动状态时可用；需要手表权限。     |

## <a id="relay-backed-push-for-official-builds"></a> 官方构建的 relay 支持推送

官方分布式 iOS 构建使用外部推送中继，而不是将原始 APNs 令牌发布到网关。官方应用商店从公共发布通道构建，使用 `https://ios-push-relay.openclaw.ai` 上的托管中继；此基础 URL 是针对 App Store 分发进行硬编码的，并且不会读取任何覆盖。

自定义中继部署需要特意单独的 iOS build/deployment 路径，其中继 URL 与网关中继 URL 匹配。 App Store 发布通道从不接受自定义继电器 URL。如果您使用自定义继电器版本，请设置匹配的网关继电器 URL：

```json5
{
  gateway: {
    push: {
      apns: {
        relay: {
          baseUrl: "https://relay.example.com",
        },
      },
    },
  },
}
```

流程如下：

- iOS 应用使用 App Attest 和 StoreKit 应用事务 JWS 向 relay 注册。
- relay 返回一个不透明的 relay handle 以及一个注册范围内的发送授权。
- iOS 应用程序获取配对的网关身份 （`gateway.identity.get`） 并将其包含在中继注册中，因此中继支持的注册将委托给该特定网关。
- 该应用程序将该中继支持的注册转发到与 `push.apns.register` 配对的网关。
- 网关使用存储的中继句柄进行`push.test`、后台唤醒和唤醒微移。
- 如果应用程序稍后连接到不同的网关或具有不同中继基础 URL 的构建，它将刷新中继注册而不是重用旧绑定。

**not** 在此路径中网关需要什么：没有部署范围的中继令牌，没有官方 App Store 中继支持的发送的直接 APNs 密钥。

预期的操作流程：

1. 安装官方 iOS 应用。
2. 可选：仅当使用故意单独的自定义中继构建时，才在网关上设置 `gateway.push.apns.relay.baseUrl`。
3. 将应用程序与网关配对并让它完成连接。
4. 当应用获得 APNs token、操作者会话已连接且 relay 注册成功后，应用会发布 `push.apns.register`。
5. 之后，`push.test`、重新连接唤醒以及唤醒提醒都可以使用已存储的 relay 支持注册。

## <a id="background-alive-beacons"></a> 后台存活信标

当 iOS 唤醒应用程序进行静默推送、后台刷新或重要位置事件时，应用程序会尝试短节点重新连接，然后使用 `event: "node.presence.alive"` 调用 `node.event`。仅当已知经过身份验证的节点设备身份后，网关才会在配对的 node/device 元数据上将此记录为 `lastSeenAtMs`/`lastSeenReason`。

When chat messages are waiting in the offline outbox, a silent push or background refresh wake then stays open for up to 8 seconds while they send, in order and with the usual retry backoff; a slow reconnect leaves less of that time, and a wake that does not reach the Gateway does not wait.

A wake that finds the node still connected skips the beacon while the last recorded beacon is less than 10 minutes old, so `lastSeenAtMs`/`lastSeenReason` keep their earlier values. A wake that finds the node disconnected reconnects and sends regardless of that window. Significant-location wakes run only while the node is disconnected, at most once every 3 minutes.

仅当网关响应包含 `handled: true` 时，应用程序才会将后台唤醒视为已成功记录。较旧的网关可能会用 `{ "ok": true }` 确认 `node.event`；该响应是兼容的，但不算作持久的上次看到的更新。

每当应用程序移至后台、无法应用的静默推送后以及每次刷新运行后再次请求后台刷新唤醒时，系统 BackgroundTasks 调度程序都会请求后台刷新唤醒； iOS 决定它们何时实际执行。如果在 iOS 设置中关闭 OpenClaw 的后台应用程序刷新，它们就会停止，留下推送和重要位置唤醒。

兼容性说明：

- `OPENCLAW_APNS_RELAY_BASE_URL` 仍然用作网关的临时环境覆盖（`gateway.push.apns.relay.baseUrl` 是配置优先路径）。
- App Store 发布版本的推送模式对托管中继主机进行硬编码，并且从不读取中继 URL 覆盖 — `OPENCLAW_PUSH_RELAY_BASE_URL` 构建时环境变量仅影响 local/sandbox iOS 构建模式。

## <a id="authentication-and-trust-flow"></a> 认证与信任流程

relay 的存在是为了强制执行两个约束，这是直接在网关上使用 APNs 无法为官方 iOS 构建提供的：

- 只有通过 Apple 分发的正版 OpenClaw iOS 构建才能使用托管中继。
- A 网关只能为与该特定网关配对的 iOS 设备发送中继支持的推送。

逐跳说明：

1. `iOS app -> gateway`：应用程序通过正常的网关身份验证流程与网关配对，为其提供经过身份验证的节点会话和经过身份验证的操作员会话。操作员会话调用 `gateway.identity.get`。
2. `iOS app -> relay`：应用程序通过 HTTPS 调用中继注册端点，并使用应用程序证明证明加上 StoreKit 应用程序交易 JWS。中继验证捆绑包 ID、应用程序证明证明和 Apple 分发证明，并需要 official/production 分发路径 - 这就是阻止本地 Xcode/dev 构建使用托管中继的原因，因为本地构建无法满足官方 Apple 分发证明。
3. `gateway identity delegation`：在中继注册之前，应用程序从 `gateway.identity.get` 获取配对的网关身份并将其包含在中继注册负载中。中继返回中继句柄和委托给该网关身份的注册范围发送授权。
4. `gateway -> relay`：网关存储中继句柄并从 `push.apns.register` 发送授权。在 `push.test` 上，重新连接唤醒和唤醒轻推，网关使用自己的设备身份对发送请求进行签名；中继根据注册中委托的网关身份验证存储的发送授权和网关签名。另一个网关无法重用该存储的注册，即使它以某种方式获得了句柄。
5. `relay -> APNs`：中继拥有正式构建的生产 APNs 凭证和原始 APNs 令牌。网关从不存储用于中继支持的官方构建的原始 APNs 令牌；中继代表配对网关将最终推送发送到 APN。

创建此设计的原因：为了将生产 APN 凭证排除在用户网关之外，避免在网关上存储原始官方构建的 APN 令牌，仅允许官方 OpenClaw iOS 构建使用托管中继，并防止一个网关向另一网关拥有的 iOS 设备发送唤醒推送。

Local/manual 构建仍然基于直接 APN。如果您在没有中继的情况下测试这些版本，网关仍然需要直接 APNs 凭据：

```bash
export OPENCLAW_APNS_TEAM_ID="TEAMID"
export OPENCLAW_APNS_KEY_ID="KEYID"
export OPENCLAW_APNS_PRIVATE_KEY_P8="$(cat /path/to/AuthKey_KEYID.p8)"
```

这些是网关主机运行时环境变量，不是 Fastlane 设置。`apps/ios/fastlane/.env` 只存储 App Store Connect 认证信息，例如 `APP_STORE_CONNECT_KEY_ID` 和 `APP_STORE_CONNECT_ISSUER_ID`；它不会为本地 iOS 构建配置直接 APNs 投递。

建议在网关主机上按 `~/.openclaw/credentials/` 下其他提供方凭据的方式进行存储：

```bash
mkdir -p ~/.openclaw/credentials/apns
chmod 700 ~/.openclaw/credentials/apns
mv /path/to/AuthKey_KEYID.p8 ~/.openclaw/credentials/apns/AuthKey_KEYID.p8
chmod 600 ~/.openclaw/credentials/apns/AuthKey_KEYID.p8
export OPENCLAW_APNS_PRIVATE_KEY_PATH="$HOME/.openclaw/credentials/apns/AuthKey_KEYID.p8"
```

不要提交 `.p8` 文件，也不要将其放在仓库检出目录下。

## <a id="discovery-paths"></a> 发现路径

### <a id="bonjour-(lan)"></a><a id="bonjour-lan"></a> 卓悦 （LAN）

iOS 应用程序在 `local.` 上浏览 `_openclaw-gw._tcp`，并且在配置后，浏览相同的广域 DNS-SD 发现域。 Same-LAN 网关自动从`local.`出现；跨网络发现可以使用配置的广域域，而无需更改信标类型。

### <a id="tailnet-(cross-network)"></a><a id="tailnet-cross-network"></a> Tailnet（跨网络）

如果 mDNS 被阻止，请使用单播 DNS-SD 区域（选择一个域名；示例：`openclaw.internal.`）和 Tailscale 分割 DNS。有关 CoreDNS 示例，请参见 [Bonjour](/gateway/bonjour)。

### <a id="manual-host%2Fport"></a><a id="manual-host/port"></a> 手动 host/port

打开**设置→网关**，启用**使用手动网关**，并输入网关主机+端口（默认`18789`）。

A Tailscale Serve name (ending in `.ts.net`) with no port uses `443` with TLS. A
loopback-only Gateway behind Serve refuses connections on its own port, even
over Tailscale. When a connection is refused or times out, the error names the
address the app tried; for a refused tailnet address, connect to the `.ts.net`
name without a port or scan a new code from `openclaw qr`.

IPv6 host fields accept raw addresses such as `fd00::1` and bracketed addresses
such as `[fd00::1]`. Full Gateway URLs require brackets around the address,
for example `wss://[fd00::1]:18789`.

## <a id="multiple-gateways"></a> 多个网关

该应用程序保留与其配对的每个网关的注册表，因此您可以在它们之间切换而无需再次配对：

- **设置 → 网关** 显示 **配对网关** 列表，其中标记了活动网关。点击条目进行切换；该应用程序会断开当前会话并重新连接到选定的网关。
- Credentials、TLS 信任决策、每个网关首选项和缓存的聊天历史记录均存储在每个网关中。切换永远不会混合网关之间的状态，并且推送注册遵循活动网关。
- 滑动配对网关（或使用其上下文菜单）以 **Forget** 它，这将删除其凭据、设备令牌、TLS 引脚和缓存的聊天记录。
- Discovered Gateway 必须在网络上可见才能切换到它们；手动网关通过保存的主机和端口重新连接。
- 演示和屏幕截图模式隐藏已保存的网关：侧栏选择器和 **Settings → Gateway** 仅显示夹具连接，而不显示 **配对网关** 列表或手动网关、凭据和自定义标头设置。扫描 QR 代码或粘贴设置代码以连接真实网关。

## <a id="computer-use-relationship"></a> 与 Computer Use 的关系

iOS 应用程序是移动节点表面，而不是 Codex 计算机使用后端。 Codex计算机使用和`cua-driver mcp`通过MCP工具控制本地macOS桌面； iOS 应用程序通过 OpenClaw 节点命令（例如 `camera.*`、`screen.*`、`location.*` 和 `talk.*`）公开 iPhone 功能。

代理仍然可以通过调用节点命令通过 OpenClaw 操作 iOS 应用程序，但这些调用将通过网关节点协议并遵循 iOS foreground/background 限制。使用 [Codex 计算机 Use](/plugins/codex-computer-use) 进行本地桌面控制，使用此页面了解 iOS 节点功能。

## <a id="voice-wake-%2B-talk-mode"></a><a id="voice-wake-+-talk-mode"></a> 语音唤醒 + 对话模式

- Voice Wake and Talk mode are available under **Settings → Voice & Talk**.
- 语音唤醒将识别的命令发送到活动会话；使用对话模式进行语音助理回复。
- Switching chats or Gateways cancels pending Voice Wake commands and discards buffered recognition from the previous capture.
- 当 `talk.realtime.transport` 为 `webrtc` 时，OpenAI 实时对话使用由客户端拥有的 WebRTC；明确配置的 `gateway-relay` 仍然属于 Gateway 拥有。参见 [对话模式](/nodes/talk)。
- 支持对话的 iOS 节点会声明 `talk` 能力，并且可以声明 `talk.ptt.start`、`talk.ptt.stop`、`talk.ptt.cancel` 和 `talk.ptt.once`；对于受信任的、支持对话的节点，Gateway 默认允许这些按住说话命令。
- iOS 可能会暂停后台音频；当应用未处于活动状态时，请将语音功能视为尽力而为。

### <a id="start-live-voice-with-siri-or-shortcuts"></a> 使用 Siri 或快捷方式启动实时语音

**Start Live Voice** 应用程序快捷方式将 OpenClaw 打开到当前聊天，并启动与内联 Talk 控件相同的 Talk 路径。

1. 首先打开OpenClaw和[配对并连接到您的Gateway](/platforms/ios#quick-start-pair-+-connect)。实时语音使用您现有的 [Talk 模式语音提供商配置 ](/nodes/talk)；该快捷方式不配置提供商或旁路配对。
2. 在**快捷方式→应用程序→OpenClaw**中，选择**启动实时语音**。您还可以询问 Siri：**“用 OpenClaw 开始实时语音”**。
3. 当 iOS 提示时允许麦克风访问。如果出现提示，请解锁您的 iPhone，并在 Talk 开始时将 OpenClaw 保持在前台。该快捷方式不会绕过 iOS 解锁或前台限制。

要快速访问，请保存包含 **Start Live Voice** 的快捷方式，然后在支持的 iPhone 上的 **设置 → 操作按钮 → 快捷方式** 下进行分配，或使用快捷方式中的 **添加到主屏幕**。背景语音仍然受到与应用程序内启动 Talk 相同的 iOS 限制。

## <a id="common-errors"></a> 常见错误

- `NODE_BACKGROUND_UNAVAILABLE`：将 iOS 应用程序带到前台（camera/screen 命令需要它）。
- 配对提示从未出现：运行 `openclaw devices list` 并手动批准。
- `Gateway setup incomplete`: the Gateway did not provide both node and operator credentials. Generate a new iPhone setup code from **Devices -> Connect a device** in the Control UI or `openclaw qr`, then scan it in **Settings -> Gateway**. Automatic reconnect stays paused until you retry setup; this is not a device-storage error.
- 如果安装程序无法安全地替换网关的脱机数据，它将在应用替换凭据之前停止。设置代码和手动端点保持可用。解决设备存储问题，然后重试。
- Watch 显示没有 iPhone 状态：确认 iPhone 在 `watch.status` 中报告 `watchPaired: true` 和 `watchAppInstalled: true`。如果配对失败，请在 Apple 的手表应用程序中配对手表。如果安装失败，请从 **My Watch -> 可用应用程序** 安装配套件。任一更改后，在手表上打开 OpenClaw 一次；即时可达性仍然需要两个应用程序都在运行，而排队的更新可以稍后在后台到达。
- 重新安装后重连失败：Keychain 配对令牌已被清除；请重新为该节点配对。

## <a id="related-docs"></a> 相关文档

- [配对](/channels/pairing)
- [发现](/gateway/discovery)
- [卓悦](/gateway/bonjour)
- [Stable HTTPS URL](/gateway/stable-https-url) — 为仅环回网关提供稳定的、仅尾网的 HTTPS URL 和 Tailscale 服务
