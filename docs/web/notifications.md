---
summary: "启用并测试来自 Control UI 的浏览器或 macOS 通知"
title: "通知"
read_when:
  - "从设置中启用通知"
  - "排查浏览器或 macOS 通知权限问题"
  - "将 Control UI 通知与移动推送进行比较"
  - "当其他人提到您时启用浏览器警报"
---

OpenClaw can ping you when something needs your attention, including an exec or plugin approval request. The ping arrives in the browser that runs the Control UI. It can also arrive through native macOS notifications when you use the OpenClaw macOS app. Your first chat send may request permission automatically. **Settings → Notifications** remains the place to enable or repair the current device. Use the same page to check its status and send a test.

本页涵盖了这两个表面。它不控制通道反应通知、Android通知转发或iOS后台推送。移动应用程序通过自己的节点路径注册推送。请参阅 [iOS](/platforms/ios) 和 [Nodes](/nodes)。

## <a id="which-surface-you-get"></a> 你获得的界面类型

“通知”页面的控制项取决于你从哪里打开它：

| 设置打开的位置                            | 传输方式                                          | 你可以执行的操作                                                                                         |
| ------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 支持的网络浏览器或已安装的 Control UI PWA | 浏览器通过 Control UI 服务工作者推送 API | 接收批准和启用的关注类别、管理此浏览器的订阅并发送测试 |
| OpenClaw macOS 应用                                | 原生 macOS 通知                         | 授予应用权限、被阻止时跳转到系统设置、发送本地测试通知                           |
| 不支持推送 API 的浏览器                  | 无                                               | 仅状态。启用和测试保持不可用                                                           |

macOS 应用程序故意使用本机权限流而不是浏览器推送。这是您的 Mac 已经遵循的通知系统。

## <a id="enable-browser-notifications"></a> 启用浏览器通知

The Control UI asks for notification permission automatically the first time you send a chat message when your current Gateway access permits browser notification setup. That includes sends from **New Session** or **Start in background**. The prompt appears once per browser and origin. **Settings → Notifications** remains the manual path for enabling or repairing notifications, including after you deny the automatic prompt.

1. 在支持 service worker、`PushManager` 和通知的浏览器中打开 Control UI。
2. 确保 Control UI 已连接到网关。
3. 打开 **设置 → 通知**，然后选择 **启用通知**。
4. 在浏览器询问时允许通知。
5. Select **Test all browsers** — this sends a test to every registered browser on the Gateway, including other people’s browsers.

在幕后，启用会在此浏览器中创建推送订阅，并向网关注册其端点和密钥。网关将订阅绑定到浏览器的配对设备，并且在启用操作员角色时，将其经过身份验证的用户配置文件绑定。网关将浏览器订阅及其 VAPID 签名密钥保留在 `state/openclaw.sqlite` 中 — 没有要编辑的 `openclaw.json` 密钥。当 Control UI 重新连接时，现有订阅将自动与网关进行协调。

浏览器注册和通知设置读取不会等待后台通知来加载对话访问数据。网关在发送每个通知之前仍会重新检查当前访问。

批准通知使用通用锁屏文本。命令、工作目录、提示和插件详细信息不包含在推送有效负载中。选择通知将打开经过身份验证的 `/approve/<approvalId>` 页面。每次发送之前，网关都会重新检查配对设备的当前批准范围、操作员角色、用户配置文件和批准可见性。被撤销或降级的浏览器将停止接收批准推送，无需先取消订阅。

### <a id="choose-what-reaches-each-device"></a> 选择到达每个设备的内容

订阅后，**Settings→Notifications** 公开两个首选项层：

- **帐户默认值** 遵循跨设备的持久的经过身份验证的用户配置文件。他们控制批准请求和更新、代理完成、代理问题和人工提及。它们还控制计划任务失败、后台任务失败、锁屏详细信息、安静时间、时区和可选的代理白名单。
- **此浏览器或应用程序** 可以将一个浏览器配置文件或已安装的主屏幕应用程序静音。它还可以添加源标签或覆盖单个类别。帐户默认值保持不变。本机 OpenClaw 应用程序通知是单独配置的。

Use **Agents** to choose from the Gateway’s available agents by name. Search the list when needed, then save the selection. The picker closes immediately. While **Saving…** is shown, the agent names are a preview. If the save cannot be confirmed, the row returns to the last confirmed scope. Reopen the picker to review your choices and retry. **All agents** includes agents added later; choosing every currently listed agent under **Specific agents** does not. Removing the last specific agent does not save an empty selection: choose another agent or explicitly switch to **All agents**. On a device, **Use account default** follows later account changes rather than copying today’s list. Saved agents that are not in the current list remain selected until you deliberately remove them. Cancel closes the picker without changing your preferences.

单用户网关使用其持久的所有者配置文件作为帐户默认值，因此这些首选项可以跨设备跟随所有者。没有配置文件的连接保留控件，但仅存储当前浏览器订阅的首选项。首选项从不授予访问权限：每次交付仍会重新检查配对设备、当前角色和范围、经过身份验证的配置文件以及会话可见性。没有权威会话所有者的多用户事件将被抑制，而不是广播给每个操作员。

Browsers managed through OpenClaw ID use their current membership role for notifications, even when their linked local profile has a different role. Removing the device or turning off OpenClaw ID stops its notifications. Signing in locally again in that same browser does not remove its ID device binding; a separate locally paired browser keeps its local role. If the Gateway cannot establish the ID binding during registration, reconnect before enabling notifications again.

默认情况下，批准请求和解决通知处于启用状态，并且所有其他关注类别都是选择加入的。安静的时间会抑制匹配的发送，而不是将过时的警报排队以供以后发送。

Selecting an attention notification opens its question, conversation, or automation run on the Gateway that produced it. **Agent finished** waits for completion. A parent waiting for child agents does not count as finished. The device currently showing that conversation does not receive its **Agent finished** push; other subscribed devices still do. Hiding the conversation or opening another one restores normal notification delivery for that device. Automation failures use **Scheduled task failures**, without also generating a **Background task failures** alert for the same run.

详细级别为：

- **Private** — 仅通用注意文本。
- **仅名称** — 可能包括已清理的人员、会话、设备、代理、任务或自动化标签。
- **Detailed** — 目前使用相同的有界、经过净化的生产者拥有的标签。消息摘录、原始提示、命令参数、输出、环境值和错误永远不会进入推送负载。

For browser **Agent finished** alerts, **Names only** and **Detailed** include the
current explicit session label when the event has exactly one authoritative
session target and the browser can read it. The label is sanitized and bounded
by the existing notification-label policy. Unnamed sessions, multiple targets,
and unavailable label metadata retain the agent-only fallback. Raw session keys,
generated titles, and message text are never used as label fallbacks. **Private**
remains generic. This does not change native macOS or mobile notifications.

在 iPhone 和 iPad 上，只需完成两步即可使用 Web Push。首先，安装 Control UI 和 **Share → 添加到主屏幕**。然后打开已安装的应用程序。普通的 Safari 选项卡仍然可用于 Control UI。在该选项卡中，“通知”页面报告安装要求。它不会尝试取消引用不可用的 `PushManager`。

**Test all browsers** asks the Gateway to push a test message to every registered browser subscription. Tests intentionally check transport only. Approval requests are targeted to authorized device bindings. **Unsubscribe** removes the current browser's endpoint from the Gateway only when its paired device and user profile still own the subscription. It then unsubscribes locally. Reconnecting under another profile can transfer the browser subscription only with its existing subscription keys. Knowing an endpoint alone cannot change its owner or remove it.

网关将 Web Push 直接发送到浏览器供应商的推送服务。这与自托管网关配合使用，不使用 OpenClaw- 托管的 iOS 中继。

### <a id="receive-human-mention-alerts"></a> 接收人工提及警报

在支持的浏览器中订阅或安装Control UI PWA后，打开****设置→通知**下有人提到我**。默认情况下，类别为**off**，并且需要登录的网关配置文件。帐户默认设置可以在您的设备上启用它。当前浏览器可以覆盖或静音它。这些类别控件针对订阅的 Web 客户端显示，而不针对本机 macOS 通知设置。

只有绑定到上述配置文件的浏览器才会收到警报。每次交付都会重新检查设备、当前配置文件和角色、读取范围和会话可见性。然后，它会应用类别设置、安静时间和代理过滤器。不需要在线。通过 **Private** 详细信息，警报仅表示有人在对话中提到了您。 **仅名称** 和 **Detailed** 可能包括已清理的发件人和会话标签，而不是消息摘录。选择它会通过正常的经过身份验证的 Control UI 路由打开会话。

您的 [ 提及 Inbox](/concepts/multi-user#temporary-mentions-inbox) 不依赖于 Web 推送权限或此设置。在 Gateway 重新启动后，其条目和删除将在 7 天的保留期内继续存在。打开收件箱、重新连接或重新启动网关不会将旧条目作为浏览器通知重新发送。 Service Worker 显示浏览器警报。实时收件箱更新不会创建第二个 OS 通知。人工提及警报不是通过本机 macOS 或 iOS/Android 推送路径实现的。

To check targeting, have another eligible signed-in person select you from the chat `@` picker and send a normal message. Check **Inbox → Mentions**, then check the enabled browser alert. **Test all browsers** only checks browser push transport and can reach every registered subscription. It does not prove that a human mention was selected, committed, or addressed to your profile. Delivery is best-effort, not an exactly-once guarantee.

### <a id="use-more-than-one-gateway-on-one-phone"></a> 在一部手机上使用多个网关

建议的自托管设置是每个网关一个 Control UI 服务工作线程范围。从其自己的 HTTPS 源或基本路径打开或安装每个网关的 PWA。在那里启用通知。升级后重新连接一次。然后，每个范围都拥有一个独立的浏览器订阅，并且批准链接返回到创建它们的网关。

单个安装的 PWA 也可以在远程网关之间切换。该 PWA 后面的每个网关都必须使用相同的 VAPID 密钥对。每个还必须将 `gateway.publicOrigin` 设置为其浏览器可访问的 HTTPS 原点。将 PWA 重新连接到每个网关一次，以便每个网关注册共享浏览器订阅和当前的 device/profile 绑定。批准通知链接保留在已安装的 PWA 范围内，并在其片段中携带所属网关 URL。 Control UI 在身份验证之前删除片段并使用正常的远程网关切换。

The browser Push API permits only one application-server key per service-worker registration. If a PWA subscription belongs to a different VAPID key, OpenClaw removes the unusable row from the current Gateway. OpenClaw also shows **Unavailable** and **Not subscribed**, with an error explaining the mismatch. To switch that PWA scope to the current Gateway, select **Unsubscribe**, then **Enable notifications** and **Test all browsers**. Unsubscribing deactivates the shared browser subscription for every Gateway registered through that scope. After re-enabling, reconnect to each Gateway once.

共享私有 VAPID 密钥和浏览器端点使这些网关成为一个推送签名信任域。仅对您同样信任的网关使用该布局。通过每个网关进程的安全环境或秘密管理器配置 VAPID 值。不要将私钥放在 URL 或命令参数中。

## <a id="enable-notifications-in-the-macos-app"></a> 在 macOS 应用中启用通知

macOS 应用程序还会在您第一次聊天发送时自动询问，但前提是权限为 **未请求**。拒绝后它永远不会自动打开系统设置。使用**设置→通知**手动管理权限。

1. 在 OpenClaw macOS 应用中打开 **设置 → 通知**。
2. 当权限显示为 **未请求** 时，选择 **启用通知**。
3. 批准 macOS 权限提示。
4. 选择 **发送测试** 以发布本地 OpenClaw 通知。

如果权限显示**Denied**，则macOS不会重新提示。选择**打开系统设置**。在那里允许 OpenClaw 的通知。然后切换回来。当应用程序重新获得焦点时，页面会重新检查权限。该权限属于macOS，不属于网关配置。

### <a id="background-session-completion"></a> 后台会话完成

您可以从 **New Session** 在后台启动会话。然后，macOS 应用程序会在运行完成后发布本机通知。这需要已授予通知权限。在运行时保持原始仪表板加载。您可以最小化其窗口或在其他应用程序中工作。还会显示应用程序内完成消息。在会话完成之前选择该会话会抑制其完成通知。

本机通知使用通用文本，没有会话标题、提示或响应。选择它可在其原始网关上打开会话，包括该窗口关闭后的时间。如果该网关连接发生更改，请从正确的网关会话列表中打开会话。如果通知在应用程序重新启动后过期，请执行相同的操作。

这是 **New Session** 后台启动流程，而不是每个聊天响应的本机通知。浏览器**代理完成**首选项保持独立。完成后台运行永远不会打开新的权限提示。首先在“设置”中启用通知。

## <a id="troubleshooting"></a> 故障排查

### <a id="enable-is-unavailable"></a> 启用不可用

Check **Browser support**, the Gateway connection, and **Gateway access** separately. Notification setup and preference changes require broad `operator.write` access; session-only guest scopes do not permit them. The page shows **Unavailable** and does not ask for browser permission when this access is missing.

A connection with only `operator.read` can read preferences for an existing subscription, but cannot change them or enable notifications. **Unsubscribe** still removes an existing local browser subscription when remote removal is denied. Browser permission is independent and remains unchanged.

### <a id="browser-permission-is-blocked"></a> 浏览器权限被阻止

无法从页面重新打开被拒绝的浏览器权限。在浏览器的站点设置中允许 Control UI 源的通知，然后重新加载设置。

### <a id="permission-is-granted-but-the-browser-is-not-subscribed"></a> 已授予权限但浏览器未订阅

浏览器权限和网关订阅是分开的。选择**启用通知**来注册此浏览器，然后启用您想要的类别，例如**有人提到我**。重新加载或发送另一条消息不会自动订阅已授予权限的浏览器。这保留了有意取消订阅。

### <a id="service-worker-is-not-ready"></a> Service Worker 尚未准备就绪

Control UI 等待其服务工作线程长达 10 秒。如果更新后立即超时，请硬刷新页面。如果旧工作人员留下来，请清除仪表板源的站点数据并重新连接。

### <a id="web-push-asks-for-a-doctor-migration"></a> Web Push 要求执行 Doctor 迁移

在网关停止的情况下运行 `openclaw doctor --fix`。在 Doctor 将已弃用的 JSON 存储导入 SQLite 之前，Web Push 会拒绝使用这些存储。

### <a id="an-enabled-notification-does-not-arrive"></a> 启用的通知未到达

检查网关的`gateway/web-push`日志。准备失败包括类别、阶段（`subscriptions`、`sender` 或 `authority`）、错误类别、原因和堆栈。推送服务失败包括订阅 ID、端点主机、HTTP 状态、响应正文以及订阅是否将被修剪或保留。这些诊断信息将原始写入本地日志；在分享之前先查看它们。

HTTP 404 和 410 响应会删除无效订阅，除非有较新的注册已替换它。在该浏览器中重新启用通知以再次订阅。其他失败保留订阅。失败的事件不会自动重试； `retry=false` 记录该决定。清理警告意味着删除失败，因此可以在下一个事件中尝试过时的订阅。在再次测试之前更正报告的存储问题。

### <a id="tests-arrive-but-approval-requests-do-not"></a> 测试已到达，但批准请求未到达

重新连接或重新加载 Control UI 一次，以便将旧订阅绑定到当前配对的设备。该设备仍必须具有 `operator.approvals` 和 `operator.read`。启用网关角色后，当前用户配置文件的角色也必须允许这些范围。批准可见性和会话共享规则可以有意排除同一网关发送给另一个操作员的请求。

对于在网关之间切换的单个 PWA，还要检查两件事。每个网关必须使用相同的 VAPID 密钥对。每个网关必须有一个可通过浏览器访问的 `gateway.publicOrigin`。单独的 PWA 源或基本路径范围不需要共享 VAPID 密钥。

### <a id="a-mention-is-missing-or-produces-no-browser-alert"></a> A 提及缺失或不产生浏览器警报

检查发件人是否从选择器中选择了您的个人资料，而不是仅输入您的姓名。检查原始消息是否已到达转录本。使用相同的配置文件登录并检查您是否仍然有权访问该会话。隐身、目标、目录、仅建议和命令发送模式不支持人工提及。

如果该条目位于 **Inbox → Mentions** 中，请检查此浏览器的订阅，并且 **有人提到了我**。还要检查安静时间、静音覆盖和代理过滤器。收件箱条目并不意味着有权显示浏览器通知。如果该条目消失，则可能已使用您的个人资料从另一个浏览器中将其关闭。它也可能已过期、被驱逐或在会话访问更改后变得无法访问。网关重新启动会保留保留的条目和解除。保留的聊天消息独立于收件箱条目。在引入持久存储之前已经丢失的条目不会从旧消息中恢复。

## <a id="related"></a> 相关内容

- [控制 UI PWA 和 Web Push](/web/control-ui/connect-and-pair#pwa-install-and-web-push)
- [iOS 推送投递](/platforms/ios)
- [节点通知命令](/nodes)
