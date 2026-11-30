---
summary: "身份、外观、插件、更新、MCP、活动和会议"
read_when:
  - "更改外观、语言或强调色"
  - "管理插件、MCP 服务器或更新"
  - "编辑您的个人资料或导入助手内存"
title: "设置"
sidebarTitle: "设置"
---

设置下的所有内容，以及侧边栏链接到的设置所属页面。

浏览器设置升级支持 2026 年 7 月 1 日或之后发布的版本编写的形状。旧的顶级会话选择将被忽略；在侧栏中再次选择一个会话。保存的对话保留在网关上。

**Back to app**, beside the **Settings** title, returns to the workspace page you were using before opening Settings, including its selected session and URL filters. On macOS, Settings leaves navigation to the title bar when its **Back** button is available. Escape does the same when an editor or dialog is not using that key. Moving between Settings pages does not change the return destination.

在**搜索设置**中，Escape会在离开设置之前清除搜索。当输入法正在撰写文本时，Escape 会保留该输入法，而不是清除搜索或导航离开。

使用**搜索设置**查找页面和配置字段。搜索 **Typography**、**font** 或 **Chat prose** 以跳转到外观中的界面和聊天散文字体控件。创作的架构标签仍然可以使用 `tag:<name>` 进行搜索，但不会显示为字段徽章。标签不是根据设置名称、敏感性或复杂性推断的。对于使用 `storage` 标签创作的字段，请将其与 `Log tag:storage File` 等文本组合。多个标签需要一个字段来匹配每个标签。

Page-name matches remain available while configuration-field search loads. **Loading…** means field search is still incomplete. If it fails, page navigation remains available; choose **Retry** to load field results again.

Configuration field text and `tag:` comparisons ignore case and match canonically equivalent composed and decomposed Unicode text. Search normalizes only comparison copies; field values, labels, and stored tags keep their original text.

People search in **Session access**, the **New Session → Where** picker, and provider
search also match equivalent composed and decomposed Unicode text without changing
the original labels or identifiers. Filtering does not change sharing permissions.
The **Add account** search and command palette session-settings workspace
search use the same comparison-only matching. Filtering does not start sign-in or
change the selected provider, device, or project.

Choosing **Set up a model** from a chat or a new session opens **Models** for that agent. You can switch agents in Settings before connecting an account.

In **Models**, choose **Add account** to save a provider sign-in or API key for an agent.
**Accounts** lists saved access; keys supplied by config or the environment stay
managed at their source. **Sign out** removes a saved sign-in. When a provider
plugin supports it, the account shows **Sign out on this device** (removes the
saved sign-in from this Gateway only; the provider grant and other devices keep
working) and **Disconnect account** (asks the provider to revoke the grant, then
removes the saved sign-in; if the provider refuses, the sign-in stays saved and
you can try again). The plugin may name the disconnect action and add a link to
the provider's connected-apps page. Removing a provider
also removes its saved accounts and may stop active replies; the confirmation
explains whether shared accounts and other agents are affected.

Model menus with more than eight choices include search. Filter by model name or provider/model reference, then choose a result to apply it. Typing or dismissing the menu leaves the current selection unchanged. Short menus stay compact. Where custom entry is supported, choose **Custom model…** to enter a provider/model reference.

Custom model text stays in the field while background data refreshes, without
saving before the field's normal commit event. A newly committed model value
still replaces the displayed value.

When the Gateway rejects an invalid setting, **Couldn’t apply settings. Review your changes.** keeps your draft, shows the rejection reason, and offers **Retry** and **Discard changes**. Discard removes all unsaved configuration edits and reloads the saved settings. Edits entered while Discard waits for an earlier save remain pending; newer Form edits resume autosaving, and newer Raw edits remain available to save. Clearing a text field is an edit, not a discard: settings that accept an empty string keep that explicit value.

Typing in Form fields copies the edited path instead of cloning and formatting the full configuration on every keystroke. Full JSON formatting happens when saving or opening **Advanced → Raw**. The Raw editor still shows the current draft, including newer edits made while an earlier save is in flight.

全局模型默认值适用于每个代理。保存时切换设置代理不会更改保存目标。如果保存失败，**Retry** 重新提交该更改；恢复后，控件将遵循保存的配置，包括来自另一个客户端的后续更新。

In **Models**, thinking choices follow the primary model's reported reasoning levels, including provider-specific levels. Fast-mode choices follow its reported speed capabilities, with **Ultrafast** shown separately from **On**. A saved preference that is no longer supported stays visible but cannot be selected anew. A saved account-pinned model does not borrow speed capabilities from another account's catalog; unverified speed preferences remain visible but unavailable for new selections. Switching models does not rewrite a saved preference; choose another supported value or **Default** to return to model policy. **Auto** is a timed fast-mode preference, not inheritance.

Configuration edits, including reverting a value while a save is pending, survive configuration refreshes and reconnects. If a save's outcome is unknown, the UI keeps your draft and pauses unrelated settings writes until a refresh confirms the saved revision or you explicitly retry the save or discard the draft. Even when a reverted draft looks unchanged, the save indicator keeps **Retry** available and prevents managed UI reloads from losing the unresolved draft. **Retry** repeats the failed Save or Apply operation. Seeing the old saved value after reconnect does not confirm that an earlier write has stopped; the UI keeps the uncertainty visible so a later commit cannot erase your revert. Changes from another writer retain the original draft and report a conflict instead of silently replacing your edits. Raw-editor drafts remain manual-save-only. Unsaved configuration edits live only in the open page: while an edit is unsaved or a save is still in flight, the browser asks for confirmation before an ordinary reload or tab close. Cancel keeps the draft; confirming discards it without saving.

未解决的“保存”或“应用”仍与其原始网关绑定。切换网关不会传输待处理的更改：重新连接到原始网关以重试，或在编辑新网关之前放弃保留的草稿。

In Memory's **Settings** tab, unfinished number text such as `1e` restores the last accepted value when you leave the field, without removing its override. Deliberately clearing the field still removes the override, and valid edits save normally.

In **Models**, **Add account** offers the credential-only sign-in methods declared by installed provider plugins. Connecting saves the credential without selecting its starter model. If model restrictions hide every model of the provider, saving its API key or sign-in adds `<provider>/*` to them so its models appear in the model picker; restrictions that already name some of its models stay unchanged. Choose **Models → Add account → On this Gateway** to find existing connections or open [setup and explicit model activation](/start/onboarding). Saving credentials does not activate a model; testing and using a model remains a separate choice for the selected agent. If saving has already started, cancellation keeps the dialog open until the saved result arrives. Leaving the page closes pending sign-in input and lets an active save finish, so a later sign-in can start without losing saved accounts.

Model pickers show the authentication methods available to the selected agent. In **Models** settings, this muted information appears on the right of each open option row; the closed control shows only the model name and icon. A single subscription or an explicitly selected account includes its email when available; multiple accounts and mixed API/subscription credentials are shown without guessing which account will run. **Utility Model → Auto** also shows the recommended small model derived from the global primary model, including an explicit account selection inherited from that model. Providers without a recommended small model say so. Agent-specific overrides still take precedence when the agent runs; **Utility Model** lists each override by model name and links to the agent that uses it. If two models share a name, the list also shows the configured reference. If no exact catalog match has a name, the reference appears instead. If a linked agent is no longer available to you, its settings link does not open another agent. Choose **Open Agents settings** to return to the current selection.

**Settings → Agents → Overview → Model selection** uses the same **Model**, **Effort**, and **Speed** rows as **Models**. Each choice applies only to the selected agent, including the default agent. **Inherit default** removes an override; selecting the same value as the shared default pins that value. **Off** is an explicit speed preference, not inheritance.

Expand **More settings** for the fallback model, subagent model, utility model, utility fallback model, and decision model. On either fallback row, the picker changes the first fallback and keeps the rest in order. **Edit fallback chain** opens the full ordered list. **No fallback model** sets an empty chain; restoring the default removes the chain override. An agent with its own primary model and no configured fallbacks uses no fallbacks for that model.

To set one agent's utility model, open **Settings → Agents → Overview → More settings → Utility model**. **Inherit default** removes the agent's own primary, **Disabled for this agent** saves an empty primary, and a model choice saves that model. The agent's own utility fallbacks are kept, in order, for every choice. A configured model that is currently unavailable stays shown and selected.

**Models → More settings → Subagent model** sets `agents.defaults.subagents.model`, the model for subagents and for sessions that agents start. **Not set** clears it: a child of the same agent then keeps the model of the session that started it, and a child started under another agent uses that agent's own model. To set it for one agent, open **Settings → Agents → Overview → More settings → Subagent model**. That choice applies to children that run as that agent, and **Inherit default** removes it. A saved fallback chain is kept as written for every choice. A model named in the request still takes priority, and ACP runtime spawns follow their own rule; see [sub-agent defaults](/tools/subagents/tool-reference).

Inbox account alerts distinguish **Sign in** from **Update API key**. Accounts without a known recovery method show **Review account**. These actions open **Models** so you can repair the saved account.

打开面板共享提供商登录状态。配置编辑会保持该状态，直到网关发布更新的身份验证信息；凭证更改、重新连接和到期期限仍然会刷新它。

A Gateway without a model opens first-run **Models** (`/settings/model-providers?firstRun=1`), the same page as **Settings → Models** for the agent the app is using. Models found on the Gateway's computer, such as an on-device model or a saved sign-in, appear above **Connect a provider**; nothing is tested or used until you choose it. **Find local models** checks local model servers such as Ollama, LM Studio and llama.cpp. A model activated from these first-run choices opens guided setup when it answers; an already configured model offers **Check model**, then **Continue setup**.

During first-run **Models**, reloading the browser resumes an unfinished provider wizard on the same running Gateway without repeating your answers. Continue from its current question, or choose **Cancel** to release provider choices once the Gateway confirms cancellation. Unsubmitted input is not saved. If the Gateway restarted or no longer has the wizard, **Check again** refreshes the current setup without starting another provider attempt; the recovery guard remains until a model can be verified or the pending attempt expires.

If a provider rejects a text reply, the wizard returns keyboard focus to that field so you can correct it without clicking back. Your draft is kept, and sensitive replies remain masked.

Channel setup also restores focus to a rejected text field while preserving its draft and masking, unless you have moved focus to another control while the reply was pending.

## <a id="environment-identity"></a> 环境标识

当您运行多个网关时，设置 `gateway.controlUi.environment` 以区分它们的浏览器选项卡和窗口：

```json5
{
  gateway: {
    controlUi: {
      environment: { label: "edge", color: "amber" },
    },
  },
}
```

该环境添加了 2 px 顶部条纹、代理头像环、侧边栏和窄顶栏中的标签药丸、浏览器标题后缀以及匹配的图标。标签经过修剪，必须包含 1-24 个字符。可用颜色有 `teal`、`amber`、`purple`、`coral`、`pink`、`blue`、`green`、`red` 和 `gray`。标签和颜色在登录前故意可见；保留 `environment` 未设置以保持标准外观不变。

## Appearance preferences

Personal Appearance preferences remain available when you cannot read Gateway-wide settings. Session observer and session-source settings require Gateway read access; unavailable reads do not stay marked as loading. A missing observer status does not mean that no utility model is configured.

## <a id="browser-tab-icon"></a> 浏览器选项卡图标

In **Settings → Appearance → Browser tab icon**, choose **Default**, **Agent avatar**, or **Lobsterdex**. Default keeps the theme and Gateway environment icon. Agent avatar follows the explicitly selected agent, using a centered circular crop and falling back to Default when it is unavailable. Earlier saved avatar shapes remain valid preferences and use the same circular crop. Lobsterdex lets you choose a fixed lobster from those already unlocked in this browser. Activity and attention dots remain visible in every mode.

Lobsterdex 解锁保持浏览器本地；此设置不会同步您的收藏。在您选择的龙虾未解锁的另一个浏览器上，OpenClaw 会保留选择，但显示“默认”，直到该龙虾解锁或您选择其他来源。没有自定义上传、每个选项卡选择或特定于代理的覆盖。

此设置仅更改您的选项卡图标。要自定义代理的映像，请使用 **Agent 设置 → 概述 → Identity**；编辑该图像会更改共享代理身份，而不仅仅是您的网站图标。

该选择将保存到已连接网关上的经过身份验证的配置文件中，并具有浏览器本地镜像。如果没有可写的配置文件，它会保留在浏览器本地。此设置不会更改其他人的选项卡图标。

## <a id="community-invitation"></a> 社区邀请

The **Community** card at the bottom of the expanded sidebar links to Discord, Reddit, and X in new tabs. On phones, a compact card sits at the bottom of the navigation drawer without covering the session list.

The card stays hidden during setup and throughout the first visit, including after a reload. It can appear on a later visit in a new tab or window.

Select **Dismiss and don't show again** to hide the card in that browser. Existing saved dismissals continue to apply across navigation, reloads, and interface updates. Dismissal is browser-local and does not sync to other browsers. If a dismissal cannot be saved, the card stays hidden for the current page and a message explains that the preference could not be saved.

To hide Community for everyone using a Control UI deployment, run this on the Gateway serving that UI:

```bash
openclaw config set gateway.controlUi.communityInvite false
```

After the Gateway applies the change, reload the browser page or reconnect to pick it up. The setting belongs to the Gateway serving the UI, including when that UI connects to a different remote Gateway. Re-enabling it with `true` shows the card only in browsers that have not dismissed it.

## <a id="personal-identity"></a> 个人身份

For Discord linking, Profile initially selects an already-linked Gateway account, even if it is unavailable for new links. Otherwise, it selects an available account when one exists. Refreshing account status preserves your selection while that account is still listed, even if it becomes unavailable.

A session writer can set or reset **Symbol & Color** for a session they own from the sidebar, Chat header, or Sessions page without Gateway-wide write access. Read-only access or access to someone else’s session does not grant this permission.

**Settings → Profile → Your access** shows your current permissions. To request broader access, use **Admin access**; an admin must approve this device separately.

**Personal instructions** keeps your preferences in your personal `USER.md`, separate from the shared workspace file. A missing profile asks you to sign in. If you’re already signed in but lack permission to view your own sessions, ask an admin for access instead. Your unsaved draft stays private when your profile or access changes.

经过身份验证的人员拥有持久的网关配置文件，其中包含显示名称、头像、链接电子邮件和可选的经过验证的 GitHub 身份。打开 **设置 → 配置文件 → Identity** 以更新可编辑字段。该个人资料会跨浏览器跟踪经过身份验证的人员；清除浏览器站点数据并不会删除它。

个人资料照片通过在线名册、人员卡片和聊天中经过身份验证的网关路由加载。配对的浏览器使用其批准的读取范围。当 Mac 应用程序通过 SSH 隧道连接到可信代理网关时，如果其配对凭据被拒绝，图像请求可以使用连接的已保存密码。凭证保留在请求标头中；没有可用图像的个人资料显示姓名缩写。

在单用户网关上，身份不明的运营商跨设备共享一份持久的所有者配置文件，包括设备令牌重新连接。其未设置的显示名称源自网关主机帐户的全名，而不是其登录名；保存的名称永远不会被覆盖。如果没有全名，侧边栏将显示 **Owner**。配置 `gateway.roles` 后，仅 token/password 连接接收此所有者配置文件；其他未识别的连接会在“身份”中看到解释，而不是编辑控件。所有者配置文件没有电子邮件并且不授予任何其他权限。

在macOS上，当没有保存OpenClaw头像时，所有者头像默认为网关主机帐户的用户图片。这使用运行网关的 Mac，包括当您从其他设备连接时。已保存的头像始终优先。 OpenClaw 在本地读取图片并通过认证的头像路由提供调整大小的副本；其他人的个人资料永远不会继承它。重新启动网关以获取更改后的 macOS 图片。如果无法读取图片，缩写字母仍然可见。

**Settings → Profile → Saved accounts** shows the selected **Gateway**, saved **Person**, and **Scope: Personal**. Choose **Add account**, then a provider and sign-in method from the Gateway’s catalog. Browser/device sign-in, protected sign-in inputs, progress, and cancellation use one guided flow. These are the same personal accounts managed by `openclaw models accounts login`, not the machine-local system/agent credentials managed by `models auth`. Account controls follow the Gateway-assigned profile, including the shared owner profile on a single-user Gateway. Sign-in needs a verified Gateway identity and `operator.write` access, not admin access. The section distinguishes a missing identity, insufficient permission, a profile that hasn’t loaded, and a disconnected Gateway. It offers **Connection settings** when there’s no account profile, without showing provider sign-in inputs. Shared Gateway tokens and device pairing alone do not distinguish people on a multi-user Gateway. See [Per-person model accounts](/concepts/multi-user#per-person-model-accounts).

Choose **Use for new sessions** to set a **New session default**. Existing sessions keep their account choice. **Use shared default** clears only this personal default; saved accounts and existing sessions stay unchanged. Shared fallback rules still apply, so an account preference isn’t a billing guarantee.

**Linked emails** shows email addresses, not opaque trusted-proxy sign-in subjects. Issuer-qualified subjects remain bound to the same profile for authentication without becoming a default display name. Set a human-readable **Display name** to replace the generic profile label.

GitHub-backed sign-in through Cloudflare Access or Tailscale Serve fills the read-only **GitHub account** row with the verified public avatar and account link without replacing a custom OpenClaw avatar. **Git co-author credit** is a separate profile-wide toggle, on by default for verified accounts, that controls future commits from shared sessions. It stays editable for personal profiles without a single display account, including merged accounts on multiple enterprise hosts. See [User model](/concepts/user-model#gateway-profile-and-github-credit) for verification, retry, account-change, noreply privacy, and eligibility rules.

**Settings → Profile → GitHub accounts** shows **My GitHub** separately from the agents' accounts: the **Shared agent account**, used by every agent without its own account, and one row per agent showing the account it uses and whether it is shared or its own. An agent's account, own or shared, serves its commands, its authenticated dashboard data, and **Publish PR** unless you choose My GitHub. Identified people, including read-scoped operators, can connect and disconnect only their own account; administrators can also change the shared agent account and give any agent its own account, inline beneath that agent. Connecting My GitHub never changes sign-in identity, co-author preference, or agent accounts. Personal credentials support explicit Gateway-brokered **Publish PR** actions, not ordinary agent shell commands. See [GitHub connections](/concepts/user-model#github-connections).

Each agent's row shows its account, where that account comes from, and its verification status; **Agent settings → Tools → GitHub account** shows the same facts read-only, with credential type, OAuth expiry, and refresh state. Authenticated [GitHub Actions widgets](/tools/show-widget#read-github-actions-runs) use the agent's account. **Verified** confirms the account with GitHub; repository permissions are checked on each data request.

为 Control UI 链接预览保留的凭证不包括在代理身份验证及其显示状态中，包括当预览凭证使用 SecretRef 时。

在 **代理设置 → 概述 → Identity** 下设置代理的显示名称、表情符号和头像。该身份由该代理存储并由 Control UI 客户端共享。如果文字记录显示头像，则保存和流式传输助理回复将使用配置的代理图像或文本头像。没有配置头像的代理会忽略重复的后备图标。

2026 年 7 月之前的浏览器范围头像覆盖不再迁移；而是为每个代理设置头像。

In **Agent settings → Files**, an unread file stays unavailable for editing and preview until its content loads. If the initial read fails, choose **Refresh** to retry. Files already loaded and retained drafts stay editable during refresh; **Reset** becomes available once the current file content loads. Unsaved edits stay with their agent when you switch file tabs or select another agent and return. Returning reads the current file from disk while preserving your edits. If the file or the agent’s workspace changed, saving reports a conflict and keeps the draft: **Reload** adopts the current workspace file, while **Overwrite** explicitly saves your draft there. These drafts live only in the open Agents settings page: save before leaving the page, reloading the browser, or changing Gateway connections. An ordinary reconnect preserves them.

在其他地方，没有自定义图像或表情符号的代理使用生成的面孔来填充圆形头像。它的颜色、眼睛、嘴巴和纯色或柔和的背景来自代理 ID，因此同一代理在重新加载和客户端时保持相同的面孔。重命名代理的显示名称不会改变其外观。生成的面孔是装饰性的，并不表示活动或模型选择。

<a id="gateway-host-status" />

## Gateway connection

The **Connection** page shows the Gateway connection and this tab’s saved sign-in.
It uses one **Gateway secret** field for the configured
token or password. The Gateway accepts either wire field; its auth mode selects
the configured secret. After a successful token-mode connection, the UI remembers
the secret in session storage for the current browser tab and Gateway only.
Passwords stay in memory and are never persisted.

当连接正常且未更改时，**Settings → Gateway** 显示 **Connected**，而没有连接操作。编辑 URL 或秘密会显示 **应用并重新连接** 和 **放弃更改**。当连接尝试运行时，未更改的设置会显示禁用的 **Connecting…** 或 **Reconnecting…** 操作。编辑 URL 或机密可启用 **Apply 和重新连接**，因此您可以替换卡住重试的连接。断开的连接提供 **Connect** 或 **重试连接**。打开 **连接详细信息** 以获取身份验证和心跳信息，或使用其 **Reconnect** 操作对当前连接进行故障排除。

单独的 **Session** 部分在此浏览器中保存当前网关的 **Default session**，而无需重新连接。会话编辑和连接编辑具有独立的 Save/Apply 和丢弃操作。切换网关会恢复该网关保存的会话选择。

Open **Settings → Gateway** to see the **This computer** card with the Gateway machine, LAN address, operating system, runtime, uptime, CPU load, memory, and space for each mounted local disk. Linux EFI boot partitions mounted at `/boot/efi` or `/efi` are omitted. The card shares a ten-second `system.info` refresh with the activity graphs while visible; mounted-disk discovery and state-directory disk space reuse thirty-second snapshots. Machine name, CPU count, and CPU model are sampled once when the Gateway process starts; restart the Gateway to reflect CPU topology changes. Process counters, load averages, and event-loop health stay live on every request. Linux disk sampling reads filesystem statistics directly and does not require the `df` utility. The RPC requires the `operator.read` scope. If mounted-disk discovery is unavailable, the card retains the state-directory disk reading when available. Disk paths, including the state directory, are returned only to `operator.admin` connections; read-only connections receive the state volume's total and free space without a path, so the card shows no per-disk meters. Connections without the required scope omit the card. Shimmer placeholders appear while the first stats are being fetched and remain still with reduced motion enabled; refreshes keep the previous readings and uptime visible. Disk paths appear in their labels without duplicate tooltips.

The **Connection** card also shows average ping and p50, p95, and p99 round-trip
times in milliseconds. It samples every ten seconds while the page is visible
and summarizes the last 100 successful samples from the current connection.
The sample count makes small sets visible; p95 and p99 become more useful as
samples accumulate. Reconnecting, switching Gateways, or leaving the page resets
the readings. Transient failures are excluded and shown as a retry notice.
Ping and host activity require `operator.read` and their advertised Gateway
methods. When either diagnostic is unavailable or denied, it settles as unavailable
instead of repeatedly requesting access or claiming to retry. The connection can
remain healthy, and browser-local connection settings remain usable. A fresh
connection or refreshed capabilities can make the diagnostics available again.

The ping graph shows individual round trips. **Gateway activity** uses the same
CPU, process memory, and event-loop delay graphs as the debug overlay, with up to
100 snapshots sampled every ten seconds while visible. CPU includes event-loop
utilization, memory shows process RSS and used heap, and delay shows the Gateway's
event-loop p99 and maximum delay. These are Gateway process measurements, separate
from connection ping and the machine-wide **This computer** readings below.
Gateway, Appearance, Devices, Systems, and System busyness share status reads for the same connection,
so opening the tray alongside Settings does not multiply `system.info` traffic.
Hidden tabs pause these reads and resume when visible. Cached samples retain their
original timestamp and measured round-trip time.
Activity polling reads process counters through `system.info`, without running
the full task and session inspection used by the operator `status` report.

Ping 通过现有的 WebSocket 测量轻量级 `last-heartbeat` 请求，包括网关请求处理。它不是 ICMP ping 或模型响应时间。

## <a id="language-support"></a> 语言支持

Control UI 在首次加载时根据您的浏览器区域设置进行本地化。要稍后覆盖它，请打开 **设置 → 外观 → 语言**。

- Supported locales: `en`, `ar`, `ca`, `de`, `es`, `fa`, `fr`, `hi`, `id`, `it`, `ja-JP`, `ko`, `nl`, `pl`, `pt-BR`, `ru`, `sv`, `th`, `tr`, `uk`, `vi`, `zh-CN`, `zh-TW`
- 非英语翻译会在浏览器中按需加载。
- The selected locale is saved in browser storage and reused on future visits. When you create an agent, its saved greeting and first role question use the language selected at creation. Changing the language does not translate existing messages.
- Missing translation keys fall back to English. Catalan (`ca`) uses English until its first post-merge locale refresh completes.

Docs translations are generated for the same non-English locale set except Catalan, including Swedish (`sv`) once its first translation refresh completes. The custom docs website supports these locales, including Thai (`th`) and Persian (`fa`).

## <a id="appearance-themes"></a> 外观主题

要求代理列出主题，按名称或描述选择一个主题，或者设计并应用新主题。 `theme` 工具使用与外观相同的目录和配置文件选择。插件主题和代理创建的个人主题与内置主题及其名称和描述一起显示。个人资料主题更改可实时到达连接的浏览器；插件主题添加、更新和删除在插件热重新加载后生效，无需重新启动网关或重新加载浏览器。如果选定的插件主题不可用，Claw 会暂时渲染，并在主题再次可用时返回选择。外观中的加载错误提供 **Retry** 来刷新目录和调色板。

Custom and inherited accent colors keep the selected theme’s new-session and send icon colors. Their button fills adjust only when needed for contrast; the selected accent remains unchanged for other surfaces.

个人主题定义将保存到您经过身份验证的网关配置文件中。现有的浏览器本地tweakcn 导入仍保留在本地，并且永远不会自动上传。代理报告选择已保存；离线的浏览器在下次连接时应用它。重新连接会保留您待定的本地选择，同时刷新您的个人资料中的其他外观首选项。即使首选项为“系统”，仅提供一种颜色模式的主题也会使用该模式。明确的重音和字体覆盖继续优先于主题。

外观面板具有内置的 Claw、Knot、Dash、Absolutely、Tide、Beacon、Phosphor、CRT、Manuscript、Rosé 和 Miami 主题（Claw 为默认主题），以及由启用的插件贡献的主题、通过代理保存的个人主题以及一个浏览器本地调整cn 导入插槽。每个主题都有自己的自托管字体，仅在选择或预览时加载：Claw 使用 Instrument Sans，Knot 使用 Geist，Dash 将 DM Sans 与 Fraunces 配对用于聊天散文，Absolutely 将 Space Grotesk 与 Lora 配对用于聊天散文，Tide 使用 IBM Plex Sans，Rosé 使用 DM Sans，Miami 使用 Space格罗泰斯克。 Beacon 的目标是 WCAG AAA （7：1） 与 Atkinson Hyperlegible Next 字体的对比度，适用于低视力、明亮的阳光、投影仪和低质量面板。 Phosphor 和 CRT 将整个表面（包括聊天散文）设置在 JetBrains Mono 中 — Phosphor 为绿色玻璃，CRT 为带有方角的黑底白字控制台。 Manuscript 是一个以光为先的主题：羊皮纸和带有青金石口音的铁胆墨水，完全采用 Lora 衬线，采用烛光黑暗模式。要导入主题，请打开[tweakcn编辑器](https://tweakcn.com/editor/theme)，选择或创建主题，单击**Share**，然后将复制的链接粘贴到外观中。导入器还接受 `https://tweakcn.com/r/themes/<id>` 注册表 URL、编辑器 URL（如 `https://tweakcn.com/editor/theme?theme=amethyst-haze`）、相对 `/themes/<id>` 路径、原始主题 ID 和默认主题名称（如 `amethyst-haze`）。

Theme stylesheets can set `--chat-composer-corner-shape` (default `superellipse(1.5)`; `round` in Safari and other WebKit browsers) to give the chat composer a different corner family, such as `scoop scoop round round`, in browsers that draw `corner-shape`; other browsers keep the circular corners.

主题可以选择中性提示标记而不是龙虾吉祥物，并提供自己的长期等待状态词汇。他们还可以在作曲家壁架上偶尔添加企鹅或软呢帽访客，并在 `fedora`、`crown`、`santa`、`party` 和 `pumpkin` 目录中的特工头像上添加偶尔的帽子。没有吉祥物的主题隐藏了常驻龙虾和来访的龙虾陌生人，而普通的壁架流量在不变的 **Lobster 访问** 切换下继续。主题还可以隐藏 **Lobsterdex**，包括其访问和声音控件以及收集的龙虾选项卡图标。这会保留您的收藏、保存的选项卡图标和访问首选项；切换回显示 Lobsterdex 的主题即可恢复它们。单独隐藏 Lobsterdex 不会改变吉祥物或小动物的行为。有关可移植设置和限制，请参阅 [ 主题定义字段](/tools/theme#create-and-apply-a-personal-theme)。

Theme cards preview each theme’s own background and accent colors in the current color mode, independently of the selected theme or accent override. A theme with only one color mode uses that palette in both previews.

插件主题还可以通过 [ 声明的艺术品 ](/plugins/manifest/surfaces#themes) 带来自己的 SVG 帽子和作曲家访客。

Background artwork defaults to **None**: changing themes applies the palette without adding decoration. Choose **Theme** under **Appearance → Background → Artwork** to show the theme’s artwork on the enabled surfaces. Every built-in theme includes matching light and dark artwork, which follows the selected mode, including System. Plugin themes can [declare their own light and dark backgrounds](/plugins/manifest/surfaces#themes), which are dimmed like a custom image; personal and imported palettes, and plugin themes without artwork for the current mode, use neutral artwork. Saved artwork choices are preserved when you switch themes.

In **Appearance → Background**, choose **None**, **Theme artwork**, or **Custom image**. **New session page** and **Sessions** are independent: hiding a background does not delete your image. Choosing a custom image for the first time starts with **Sessions** turned off. Later edits preserve your placement choices. Changing themes, fonts, accent, or color mode does not replace an explicit image or re-enable **None**. Without a personal profile, None, theme artwork, placement, presentation, and visibility are saved only in this browser for the selected Gateway. You can opt out without signing in; private uploads still require a profile.

自定义图像属于您经过身份验证的个人资料，而不是共享对话。上传静态 JPEG、PNG 或 WebP，最多 8 MiB 和 25 兆像素。网关将其大小调整为最长边最多 2560 像素，剥离元数据，并保存最多 2 MiB 的标准化 JPEG。不保留原始文件。您可以保留一张图像； **Replace image** 替换它，**Remove image** 删除它。选择“无”或主题图稿会保留图像以供以后使用。上传需要配置文件写入权限； Control UI 解释了个人资料或权限何时不可用。

选择 **Faded** 将图稿淡入画布中，或选择 **全出血** 将其保留在整个画布上。两者都使用活动调色板来保护文本对比度；这些模式改变了覆盖范围，而不是可读性。即使在最大强度下，自定义图像的可见性也是有限的，并且全出血始终保留主题颜色的覆盖。未保存演示模式时，默认为淡入淡出。两种模式都会使作曲家和用户消息气泡保持稳定，并淡化顶部栏附近的艺术作品。 **图像可视性**调节装饰强度；移动滑块可在“设置”中短暂预览背景。插件主题图稿将其调色板安全强度保持在默认值或以下；在其上方，滑块将图稿提升到相同的固定上限自定义图像停止处，达到 100%。源和演示是独立的，因此更改或删除图像不会重置所选模式。

缺失的图像会留下正常的主题色画布。禁用表面不请求私有图像。增加对比度和强制颜色抑制装饰图像；降低透明度会抑制自定义艺术品并恢复不透明的书写表面。不联系外部图像主机。

从tweakcn导入的主题仅存储在当前浏览器配置文件中；它们不会写入网关配置，也不会跨设备同步。替换导入的主题会更新一个本地插槽；如果导入的主题处于活动状态，则清除它会切换回 Claw。

在外观中选择 **不同主题** 将应用其完整的默认外观，清除界面和聊天字体覆盖并选择其自己的口音调色板。您可以随后自定义字体和重音。选择相同主题、重新加载、重新连接、接收同步首选项或更改 light/dark 模式不会重置这些自定义设置。语言、文字大小、聊天显示和其他不相关的首选项均保持不变。

安装的 UI 为其连接的网关保留实时显示首选项快照。本地更改和同一网关浏览器选项卡编辑会更新打开的作曲家，而无需重新加载。侧边栏宽度、个人铁路快捷方式和固定代理也会跨选项卡更新；折叠侧边栏保留在每个选项卡本地。调整侧边栏的大小会保留在另一个选项卡中更改的快捷方式。在另一个选项卡中选择不同的网关不会重新定位当前选项卡。凭据仍归连接所有，与此显示快照分开。

Personal rail shortcuts start with **Automations**, **Customize**, and **Usage**, and their order syncs across devices for an authenticated Gateway profile with write access. Add shortcuts by dragging sessions, pages, plugins, or people into the rail. After upgrading, older sidebar order and pins are not carried over: the rail uses the new `ui.railShortcuts` preference and browser-local `railShortcuts` field. Old values remain stored but are ignored. Shortcuts saved under the new identity remain unchanged; profiles without a saved list do not import shared navigation or pinned sessions. On read-only connections or connections without a durable profile, navigation changes stay browser-local and never write shared Gateway configuration. The Sessions owner filter is stored in the browser per Gateway and profile; its default is **All owners**, except guests, who start with **Involving me**. Sidebar width and scroll position remain browser-specific. Agent-switcher pins are a separate browser-profile preference. See [Navigation rail](/web/control-ui/sessions-and-sidebar#navigation-rail).

在“外观”中选择 **强调色** 预设或自定义颜色以覆盖活动主题的强调色。对于经过身份验证的网关配置文件，重音优先级是配置文件的 `ui.accent` 首选项、网关范围的 `ui.prefs.accent` 设置、操作员配置的 `ui.seamColor` 以及最后活动主题的默认值。主题选择存储显式的 `"theme"` 重音首选项，它在浅色和深色模式下使用所选主题的完整调色板，而不是继承网关范围的颜色覆盖。 **恢复默认值** 仅清除该配置文件的首选项，使网关范围的设置保持不变。没有经过身份验证的配置文件的连接将保留现有的网关范围的首选项行为。

现有的未设置和十六进制重音保留其含义；升级不会迁移或重置已保存的首选项。无法识别配置文件值 `"theme"` 的较旧 Control UI 读卡器会回退到继承的颜色。在降级到 `ui.prefs.accent` 仅接受十六进制颜色的网关之前，请删除配置的 `"theme"` 值或将其替换为 `#RRGGBB`。这不会添加数据库架构版本或首选项键。

**Typography** 块允许您选择 **Interface** 界面和单独的 **Chat prose** 界面。 **主题默认**界面和聊天散文都恢复了主题的排版； Dash 和 Absolute 保留自己的衬线聊天默认设置。 **System** 使用系统无衬线堆栈而不加载网络字体。代码保留其等宽堆栈。打开任一选取器都会按需加载自托管样本；启动时仅加载活动面。字体覆盖遵循经过身份验证的网关配置文件，并带有用于即时启动的浏览器本地镜像。如果没有配置文件，它们会保留在该浏览器中，并且永远不会写入 `openclaw.json`。

外观面板还提供了文本大小设置。它适用于聊天文本、消息编辑器文本、工具卡片和聊天侧边栏，并会将文本输入框至少保持为 16px，以免移动端 Safari 在聚焦时自动缩放。

模态对话框遵循操作系统的简化运动首选项，在启用时打开和关闭而无需进入或退出动画。

外观还带有 **Lobster 访问** 和 **Lobster 声音** 开关和 Lobsterdex。两个切换都是浏览器本地的。请参阅 [Lobster](/web/lobster) 了解作曲家访客的功能以及如何永久关闭它们。

当您的连接绑定到经过身份验证的网关配置文件时，主题、主题模式和强调色将保存到该配置文件而不是网关配置中。它们会跨设备跟踪您，而不会改变其他任何人的外观，覆盖网关范围内的 `ui.prefs` 值，并实时更新您连接的客户端。没有经过身份验证的配置文件的连接将像以前一样通过网关配置继续同步这些首选项。语言和聊天显示首选项仍然是每个连接的网关配置首选项。每个浏览器都保留一个本地镜像以供即时启动，并且文本大小保持浏览器本地大小。显式只读连接仅在该浏览器中应用首选项更改。离线时所做的更改将保持排队状态，直到稍后的连接可以写入其适用的首选项；在只读重新连接时，它们继续表现为浏览器本地首选项。参见[配置参考](/gateway/configuration-reference#ui)。

## <a id="opening-links"></a> 打开链接

Under **Settings → Appearance → Chat**, enable **Open links outside OpenClaw**
to open web links outside OpenClaw instead of in built-in readers or browser panels.
In a web browser, links use ordinary browser navigation; in a native app, they open
in the system's default browser. The switch is off by default, preserving current
behavior. Turning it off restores built-in readers and any existing **Open links
in Control UI browser** preference. Explicit context-menu choices still work.

此首选项仅存储在当前浏览器或应用程序 Web 视图中，针对每个网关单独存储。它不会更改共享网关配置或跨设备同步。清除站点数据会将其重置。内部OpenClaw导航和下载不变。

## <a id="session-sources"></a> 会话源

Open the sidebar's **Filter & sort** menu and choose **Session sources…** to
control automatic discovery of **Claude Code**, **Codex**, **OpenCode**, and **Pi** sessions
on this Gateway and paired devices.
The same controls live in **Settings → Appearance → Session sources**; searching
Settings for the coding app's name and **sessions** opens them directly.

仅显示其所属插件已安装的源：Claude Code、**Codex**、**Anthropic**、 **OpenCode**，以及 Pi 的 **ACPX**。已安装但已禁用的插件仍然会暴露其发现首选项；必须启用该插件才能运行发现。

**Show … 会话** 交换机控制网关和符合条件的配对计算机上的发现。它们使用每个插件的现有发现首选项，并应用于该网关上的每个人。更改会自动保存并需要重新启动网关。 **管理插件** 打开安装和启用控件。 Pi 使用 ACPX 的 `piSessionCatalog.enabled` 偏好；其他来源使用其插件的 `sessionCatalog.enabled` 首选项。禁用发现会使提供程序和harness设置保持不变。

全新安装将启动 Claude Code 和 Codex 发现。 OpenCode 和 Pi 当前默认为打开。现有安装保留其以前的设置，包括旧的隐式默认设置。 **H 从目录菜单中的侧边栏隐藏** 仍然是单独的仅浏览器呈现首选项。

## <a id="manage-plugins"></a> 管理插件

在侧边栏中打开 **插件**，或者使用相对于已配置 Control UI 基础路径的 `/settings/plugins`，即可在不离开 Control UI 的情况下浏览和管理插件。例如，基础路径为 `/openclaw` 时，会使用 `/openclaw/settings/plugins`。即使所有可选插件都被禁用，该页面也始终可用。

The **Plugins** hub at `/plugins` browses the catalog. Its **Skills** and
**Skill workshop** tabs open the per-agent skill manager at `/skills` and Skill
Workshop at `/skills/workshop`. **Settings → Plugins** at `/settings/plugins`
shows the searchable local inventory. Select a plugin to open its overview.
Catalog browsing and search load independently of that inventory. Installation
stays disabled until the Gateway confirms the current inventory and permissions.
If the Gateway disconnects while the catalog is open, search and filter choices
are kept and results reload when it reconnects.

Opening a plugin shows its description, publisher when available, skills, tools,
MCP servers, and full README on one overview. Installed tools use their display
names when available. Tools with the same name also show their identifiers so
you can tell them apart. Select a tool with details to see its identifier and full
description. Expand an MCP server to see its published endpoint, transport,
authentication method, requested permissions, and setup notes when available.
These describe the connection; account connection status is shown separately.
Plugins can bundle multiple MCP servers. The metadata rail shows available release details, categories, repository, and
documentation. Security audits link to ClawHub.

Installed, disabled plugins put **Enable** first as the primary action, followed
by **Ask OpenClaw**. Enabled plugins put primary **Ask OpenClaw** first, followed
by **Disable**. Both rows then offer **Uninstall** when removable and an icon
button for **Settings**. Uninstalled plugins put **Install** first. **Install**
starts installation immediately and accepts the staged plugin’s declared
capabilities without changing your hook and model permissions. Configured
install-policy warnings still require an explicit acknowledgment. Installing from
a catalog overview keeps the same URL. Its progress popover shows the reported
steps and elapsed time, including runtime application. Installed actions appear
only after the Gateway returns the final result.
Ready new plugins become enabled; missing required configuration or an existing
disabled choice keeps them disabled. **Settings** opens an addressable
editor with plugin configuration and editable **Permissions** controls; Back returns
to the overview.
Existing `#configuration` links still open the editor. Local controls and the
installed README remain available when optional ClawHub metadata cannot load.
The **Featured** shelf and its **View all** list keep ClawHub’s curated order.
Plugins already on this Gateway show **Installed** instead of **Install**, even
when disabled. Within each category,
ClawHub's selected priorities appear first, followed by remaining plugins in
download order. **View all** preserves that order. Computer use groups interactive
desktop and browser control. Other and uncategorized plugins remain available
through search and installed-plugin management instead of homepage sections.
Search queries
[ClawHub](https://clawhub.ai/plugins) without leaving the page. Catalog detail
links use `/plugins/<catalog-id>`; installed-only links use
`/settings/plugins/<plugin-id>`. Both show the same overview and actions.
When you open an entry from browse or search, the overview shows the artwork,
name, description, and publisher already available in the catalog while the
remaining details load.

Open a skill on a plugin detail page to read its `SKILL.md` in a dialog without
leaving the page. Installed and catalog plugins use the same read-only viewer.
Catalog previews stay pinned to the selected release and do not install or
execute the plugin. Reading a preview requires `operator.read`.

The **Skills** tab keeps the skill status report, enable/disable toggles, API
key entry, and inline ClawHub skill search, scoped to the selected agent. The
filter remains available while the installed inventory loads; inventory status
and installation wait for the inventory and destination checks to finish. The
**Skill workshop** tab shows [learned skills](/tools/skill-workshop) with their
use counts and recent changes with **Undo**. **Learn from past conversations** opens
a normal session with the selected agent's configured model and permitted tools.
The agent chooses which history and skills to inspect, following the current
Workshop mode. Chat shows progress, results, and normal stop and follow-up controls.

内置插件已经存在于 Gateway 上，并显示 **启用** 或 **禁用**，而不是 **安装**。例如，Workboard 已随 OpenClaw 包含但默认禁用，因此其操作是 **启用**。捆绑插件不能被移除，只能被禁用。

读取目录和搜索 ClawHub 需要 `operator.read`。安装、启用、禁用或移除插件，以及更改 MCP 服务器，需要 `operator.admin`；对于只读操作者，这些操作会保持禁用状态。

插件声明的凭据字段支持屏蔽密钥输入和内联密钥注册链接。眼睛会显示您正在输入的密钥。如果没有输入新密钥，管理员可以选择 **Show API key** 来检索该字段和当前配置修订的存储文字。当字段、配置修订或网关连接发生更改时，显示的已保存值将再次隐藏。秘密引用和环境值永远不会被解析或泄露。保持空输入不变会保留其现有凭证。

管理员可以检查和编辑已声明凭据的秘密引用：其来源（`env`、`file`、`exec` 或 `store`）、提供者别名和标识符。网关仅返回所选字段和当前配置修订的元数据，而不解析机密。 **Cancel** 删除此字段的未保存的参考更改（包括在拒绝保存之后），同时保留其他编辑。如果“取消”无法重新加载已保存的配置，该对话框将保留草稿并显示读取错误；后台刷新无法取代挂起的取消读取。 **Save** 等待现有设置写入被确认；当写入处于挂起状态时，无法关闭该对话框。如果无法确认保存的值，对话框将保留草稿并显示恢复错误。失败的写入会保留草稿，陈旧的修订需要重新阅读。只读配置允许检查但禁用更改。环境回退仅用于检查：在其源处更改变量。保存引用不会轮换机密或验证提供者连接。没有声明凭证元数据的字段保留普通模式编辑器。

ClawHub installs run through the Gateway and keep the same trust, integrity,
and plugin-install policy checks as other Gateway-mediated installs. Install,
enable, disable, and remove actions wait for runtime application without
restarting the Gateway. Ordinary plugin config edits also apply automatically
in the default hybrid reload mode. See
[Apply changes and inspect](/plugins/manage-plugins#apply-changes-and-inspect)
for application failures, cleanup warnings, and source-edit reloads.
Plugins that declare OAuth-backed MCP servers list them under **Accounts** on
the plugin's page; an administrator selects **Sign in** to sign in once after
the plugin is added. Until then, the plugin page and the chat install card show
**Sign in** where the Install button was. `openclaw mcp login <name>` signs in only to servers
defined under `mcp.servers`, not to servers a plugin declares.

该页面有意聚焦于清单、发现、安装、启用和移除。对于任意 npm、git 或本地路径来源、更新以及高级插件配置，请使用 [`openclaw plugins`](/cli/plugins)。

## <a id="updates"></a> 更新

Open **Settings → Updates** (`/settings/updates`) to check the installed version,
update policy, and active or most recent update. **Update Gateway…** opens a
confirmation showing the target and restart impact. Choose **Update and restart**
to start; canceling leaves the Gateway untouched.

In the Mac app, **This Mac → Check for Updates…** checks for app updates.
The separate Gateway action updates the connected Gateway. When no update target
is known, its description and confirmation warn that it may reinstall the current
version and restart the Gateway.

New-update notifications in the Inbox and account menu appear only for the
`stable` and `beta` channels. The `dev` channel can still check and start updates
here manually, and active update progress and recovery messages remain visible.
Expand a recorded update in **Inbox → System** and choose **View update details**
to open its report without starting another update.

对于 `dev` git 更新，确认、运行报告和可用更新状态在提交计数下方的单独行上显示已安装→目标短提交 SHA。当跟踪的上游是 GitHub 存储库时，**Compare 在 GitHub** 上打开比较；其他安装显示简单的修订。这可以区分共享版本号的修订版。签出刷新后，计数、修订和比较链接描述相同的已检查上游。自动更新活动保持其宣布的目标；其显示的比较仍然与该目标绑定。如果安装的版本已更改，活动将显示其目标，而不会显示过时的计数或链接。来自不同比较的提交详细信息保持隐藏。

确认后，一个更新视图会显示已排序的阶段、当前或最后一步的详细信息以及服务、版本、插件、通道和推理的验证结果。详细信息区域将换行，直到向上滚动。该对话框保持打开状态，**Gateway 重新启动…**，而连接断开。重新连接后，它从网关读取相同的运行；重新加载页面还会恢复“设置”中的活动或最新运行。

每次完成的运行都会保留一份报告，包括成功情况。失败的运行保留 **检查状态**、**重试更新** 和分类恢复操作。侧边栏更新卡显示活动阶段并打开相同的视图。已完成的运行可能会在其中显示长达 24 小时，直到您在该浏览器中确认为止。

该报告通过聊天和 CLI 共享。请参阅 [Updating](/install/updating) 以了解特定于安装的行为，并参阅 [ 运行历史记录和报告 ](/cli/update#run-history-and-reports) 以检查网关主机的运行情况。在签名的 macOS 应用程序中，应用程序拥有的本地网关仍使用 **Update Mac 应用程序 + Gateway** 和本机更新流程。

## <a id="apps-and-extensions"></a> 应用和扩展

从侧边栏的 **Pages** 视图、命令面板或侧边栏代理菜单（**获取应用程序**）打开 **Apps**，或使用相对于配置的 `/apps` Control UI 基本路径。该页面收集每个 OpenClaw 配套表面的安装链接：[iOS](/platforms/ios) 和 [Android](/platforms/android) 应用程序、与其捆绑的 Apple 手表和穿戴 OS 配套产品、 [macOS](/platforms/macos)、[Windows](/platforms/windows) 和 [Linux](/platforms/linux) 桌面应用程序、[Chrome 扩展 ](/tools/chrome-extension)、应用程序内插件中心[ClawHub](https://clawhub.ai)，以及 Discord 社区和文档。

Plugin apps appear directly in the sidebar’s **Pages** view, not in this
companion-app directory. Opening a plugin app still uses its dedicated app
conversation. If it needs a backing session while its agent is still starting,
closing the app or changing its agent or conversation cancels that pending
creation. Keeping the app open lets creation finish when the agent is ready.

## <a id="settings"></a> 设置

Inside **Settings**, the dedicated sidebar puts the **Settings** title, agent picker, and any back arrow on one row, followed by a **Search settings** field for quickly finding settings sections. **Ask OpenClaw** sits above the **Preferences** group.

To check an error in a ready **Ask OpenClaw** chat, send `explain error:` followed
by the error text with private values removed. OpenClaw explains recognized
errors and suggests one next step without running it or asking the configured
model. If the panel can't start, use the [terminal command](/cli/openclaw#explain-an-error-without-a-model).

Form edits save automatically. If the connection changes while edits are pending,
autosave pauses until you choose **Save** to keep them or **Reload Config** to
discard them and load the current configuration. A successful reload resumes
autosave for new edits; an offline reload keeps the pending draft.

**Channels** are the exception: channel settings save only when you select
**Save**. They hold connection settings such as bot tokens, and writing a
half-typed value can restart the channel against it, so they don't autosave.
While a channel has edits, its dialog footer shows **Unsaved changes** with
**Discard** and **Save**. Closing the dialog with Escape, a click outside it,
or the close button asks whether to save, discard, or keep editing; **Run
setup** asks the same before setup starts. Leaving the page keeps the edits
without saving them: a notice names every channel with edits, and each of those
channels shows **Unsaved changes** in the list until you save or discard.
If a field you edited was changed elsewhere in the meantime, Save writes
nothing and names the field: **Reload** takes the newer value, **Overwrite**
keeps yours. If the connection drops during Save, the dialog checks the saved
configuration once reconnected and shows whether the change was saved.

**Settings → Team → Roles** manages [named operator roles](/gateway/operator-scopes#named-operator-roles)
for administrators (`operator.admin`). The list shows the role for people without
one, how many GitHub logins are mapped, and each role with the people who
currently resolve to it. Opening a role shows what it allows in the person's own
sessions and in sessions they're invited to, then its settings: other people's
sessions, sandboxing, agents, invited access, the agent's permission and tools
on invited turns, and Gateway permissions. Role edits save only when you select
**Save**; if someone else changed the role after you started editing, Save
writes nothing and **Reload** shows their version. **New role** starts from a
preset, **Duplicate** copies a role (optionally moving some of its people to the
copy), **Assign people** changes each chosen person's role, and **Delete** first
moves the role's people and GitHub mappings to another role. The default role
can't be deleted. People whose role changes reconnect. This is the only place
in the Control UI to change an existing person's role; Remote access shows each
member's role and picks one only when inviting.

Devices node-binding controls also pause while configuration reloads, so a pending
read cannot overwrite a new selection.

当高级设置重新连接时，具有已加载架构的表单在架构刷新时在您的阅读位置保持可见。在刷新完成之前，无法编辑表单和设置控件。第一次加载仍显示 **Loading schema…**，直到 schema 可用。

In an agent's **Tools** tab, expand a tool group to browse its tools and policy
details. Browser Find searches group summaries and tools in expanded groups.
Selecting a tool in **Tool preview** opens its group and focuses its details.
**Link to this tool** opens the same details in a new tab or from a saved URL,
without changing the tool's access. Collapsing a group closes its tool details.

在代理的 **Files** 编辑器中，**Add file** 打开缺少的可选工作区文档。仅当它仍然丢失时，保存才会创建它。如果另一个编辑者或进程首先创建它，则该编辑者会保留您的草稿并报告冲突。 **Reload** 取当前文件； **Overwrite** 重新加载其当前版本，然后根据该版本保存草稿。当您切换代理或刷新时，草稿将保留其原始文件版本。如果远程工作空间提供商无法独占地创建文件，则保存会解释如何更新它或在该主机上创建文件并重新加载它；它不会默默地覆盖文件。

**Native 嵌入模式。** 本机主机可以在文档开始处注入 `window.__OPENCLAW_NATIVE_EMBED__ = { platform: "ios", formFactor: "phone" }` 以显示设置，而无需仪表板导航镶边。支持的平台有`ios`、`macos`、`android`；外形尺寸为 `phone`、`pad` 和 `desktop`。在此模式下，`/settings` 列出与设置侧边栏相同的可见组和目标。设置根目录之外的每个嵌入路由都提供“后退”按钮和标题，包括通过链接或选项卡访问的页面，例如“内存导入”、“插件”和“技能研讨会”。返回遵循应用程序导航历史记录；直接链接回退到最近的设置父项（用于内存导入的内存）或 `/settings`。布局尊重设备安全区域，并在手机宽​​度上使用触摸控制。该标志仅更改表示形式：网关范围和现有的本机设备设置功能仍然确定哪些设置可用。普通浏览器加载会保留其现有的导航。

**本机对话界面。** 通过在受信任的主框架中的文档开头注入这些全局变量，本机聊天窗口可以选择加入单个 Web 对话：

```js
window.__OPENCLAW_NATIVE_EMBED__ = {
  platform: "macos",
  formFactor: "desktop",
  surface: "conversation",
};
window.__OPENCLAW_NATIVE_CONVERSATION__ = { contract: 1 };
```

Chat 保留其窗格标题、文字记录、编辑器、侧面板和叠加层。嵌入的 Back/title 标题和代理选择器将被省略，并且不会恢复已保存的分割窗格。网络拥有发送、草稿和对话交互；本机窗口拥有其周围的导航。省略 `surface` 将保留上述设置嵌入。

主机安装 `window.webkit.messageHandlers.openclawConversation.postMessage`，Promise 回复 `{ ok: true }` 或 `{ ok: false, error }`。惰性桥在发送 `ready` 之前先发布 `__OPENCLAW_NATIVE_CONVERSATION_DOCUMENT__ = { contract: 1, documentId }`。消息携带合同和文档 ID。命令结果回显原始请求的文档 ID，包括 `stale-document` 拒绝，因此它们无法匹配其他文档的请求。主机必须在采用就绪状态之前验证当前文档的 ID，并清除其对导航、重新加载或进程终止的绑定。

Native commands use the `openclaw:native-conversation-command` window event with
`detail: { contract: 1, documentId, requestId, type, payload }`. Supported commands
are `navigate { agentId, sessionKey }`, `presentation { visible, active }`, and
`focus-composer {}`. Each request receives one `command-result`; stale document
IDs return `stale-document`, and unknown commands return `unsupported`. Navigation
switches sessions in place and reports success after the target state reaches the
host. It settles within 15 seconds of receipt, including queued commands and host
acknowledgements; failures return `navigate-timeout` or `navigate-rejected`.
The deadline measures elapsed time, so system-clock corrections do not consume or renew it.
The `visible` flag controls pane presentation. A visible, inactive window keeps
rendering and accepting navigation; `active` only gates composer focus requests.
Change-only `state` messages carry a monotonic revision,
agent/session context, title, run activity, and connection state. Web session changes
send `route-changed`; non-chat destinations send `open-dashboard { path, search? }`
and leave the current conversation in place. Existing transcript file links,
session links, and side-panel actions keep their in-pane handlers. A failed
Dashboard handoff shows a toast without leaving the conversation.
The shared wire types and validation
live in `ui/src/app/native-conversation-bridge.ts`.

接受显式 `null` 值的选择字段将其显示为下拉选项。对于可选字段，`null` 与清除设置或选择其默认值仍然不同。拒绝的选择（例如唯一值列表中的重复项）会将先前的选择保留在原处。

对于没有默认值的空整数字段，步进按钮会在允许的端点处初始化仅正值或仅负值范围，匹配键盘箭头。例如，最小值为 1 的字段在第一个增量时从 1 开始。

当您删除较早的行或编辑其他设置时，不完整的数组行编辑将保留在其项目中。更正该字段以保存其新值。

当您使用键盘删除列表项或映射条目时，焦点会移至下一个剩余行、删除最后一行后移至上一行，或者在集合为空时移至集合的添加按钮。被拒绝的删除会将焦点保留在其删除按钮上。

On desktop web, the active agent’s avatar appears at the top of the icon rail. Clicking it opens the agent menu; in team mode the identity opens the workspace menu. Command-palette search (⌘K) sits below the Pages, Sessions, and Online buttons. Each view has one header row. In Sessions, its title is the owner-filter chip (**My sessions**, **Involving me**, **All owners**, or a person’s name), followed by the remaining filters and a collapse button. The rail owns **New session**, which opens the team new-session menu in team mode; **Home** at the bottom of the icon rail toggles the Home panel and reflects the active agent’s Home activity and attention state. The rail’s **Inbox** badge flags items that need attention, such as model accounts that need sign-in. Open Inbox to inspect those items. A red dot on the **Automations** clock means at least one automation in the current agent view has failed. Open Automations to inspect its runs. The rail identity shows the agent's avatar (identity image or emoji), with its name in the accessible label and no hover tooltip; active-run status appears on the owning session row. Its menu starts with **Create new agent**, followed by **Show all** when multiple agents are configured, then compact agent rows. **Show all** opens Sessions across agents; choosing a named row opens that agent's main conversation. Hover or keyboard-focus an agent row to reveal its settings gear, which opens that agent's settings without selecting the row. The selector has no pin controls, search field, or separate active-agent actions. Creation requires administrator access and starts with a dialog to name the agent and choose or generate its avatar. Submitting immediately opens the named agent’s chat and selects its row at the top. OpenClaw verifies inference before saving the agent and its named greeting or enabling replies; a failed check explains the problem without creating an agent. The agent asks you to choose one of four roles, then asks for more detail about what you want to achieve. The conversation remains available when you leave and return. Choosing an agent scopes Chat plus Usage, Automations, Workboard, and Sessions to that agent. Each scoped page exposes an **Agent** control with **All agents** as an escape; this widens the shared page scope without changing the concrete chat agent, while direct session links still open their target. The Agents settings page keeps its own [URL selection](/web/urls#route-table) and does not follow the shared page scope. The profile icon at the bottom of the navigation rail remains available offline, with connection state in its accessible label and tooltip. It opens the app/account menu, whose profile identity header is followed by **Settings**, **Updates**, **Usage**, mobile pairing, **Get the apps**, **Help** (**Get support** for official OpenClaw support, Discord for social chat, Docs for self-service help, and the changelog), an offline retry action when needed, the version/build chip, and the color-mode toggle. The build chip opens the About page. When the gateway runs from a source checkout on a branch other than `main`, the footer also shows that branch name in red so a non-release gateway is obvious at a glance (release installs never show it). Shift-Command-Comma on Apple platforms or Ctrl-Shift-Comma elsewhere opens **Settings** without overriding the browser's plain Command-Comma shortcut. Collapsing the sidebar (⌘B) hides the navigation list while keeping the icon rail and its personal shortcuts available. Clicking the active rail view toggles its list; selecting another view opens that list. Opening Home or a pinned session, page, plugin, or person collapses the list on desktop while keeping the rail available. The rail keeps its own width instead of reducing the saved list width. The sidebar is the only navigation chrome on desktop, with no top bar. Narrow viewports swap the sidebar for a slide-over drawer behind a compact header row holding the drawer toggle, brand, and command-palette search; on phones, Chat absorbs that navigation row into its title bar, with the menu and search controls beside the session title.

The macOS Web experience and Tauri desktop app on macOS, Linux, and Windows share the desktop web rail and panel layout, with panel and content headers centered in the 52px titlebar row.
On desktop web and in these apps, Sessions, Pages, and Online have a trailing **Collapse sidebar** button; the Sessions title is followed by its filter control. **New session** stays in the rail and opens the team new-session menu in team mode. Collapsing leaves only **Expand sidebar** beside the persistent rail.
Search stays in the rail, and native back/forward buttons precede the content title in both expanded and collapsed layouts.
On macOS, the panel title clears the traffic lights and the rail retains a draggable top inset; Linux/Windows align the rail with the top row and reserve the top-right caption buttons.
Navigation uses regular browser history; the macOS app also supports trackpad swipe gestures.

左下角的帐户页脚（包括“设置”侧边栏）显示 **Suspending…**（当网关准备或耗尽工作时），以及 **Suspished**（一旦暂停准备就绪）。重新启动状态优先。重新连接期间，来自网关的最新暂停报告使该状态保持可见；无法解释的断开连接显示 **Offline**。当网关再次接受工作或其上次暂停报告到期时，暂停指示器会清除。

侧边栏可见性属于当前选项卡，不会跨选项卡、窗口或重新加载而被记住；侧边栏的宽度仍然被记住。在桌面上，新选项卡、直接链接、书签和重新加载均以展开的侧边栏开始。中键单击或 Cmd/Ctrl-click 会话可在新选项卡中打开它，而无需更改原始选项卡。在 Mac 上按 ⌘B 或在 Windows/Linux 上按 Ctrl+B 可折叠或展开当前选项卡中的侧边栏。

Pending approvals also contribute to the rail’s **Inbox** attention badge.
Open Inbox to inspect them and navigate to the Approvals page. Command approvals
show **Runs on** with **This computer** for the Gateway’s computer or the paired
device’s name. Approval history keeps the recorded decision and resolution reason,
including decisions made elsewhere.

当批准内联显示在不同的会话中时，会话 **请求的**Approval 使用请求会话的已加载标题，而不是打开的对话的标题。如果该元数据不可用，则将保留正常的会话名称回退，直到加载为止。此标签不会更改批准按钮解决的请求。

### <a id="side-panel-keyboard-shortcuts"></a> 侧面板键盘快捷键

侧面板 **+** 菜单和键盘快捷键概述（在 Apple 平台上为 ⌘/，在其他地方为 Ctrl+/）显示相同的面板快捷键。快捷方式可打开其面板、激活现有的隐藏选项卡或在面板可见时关闭面板。只有活动的、呈现的聊天窗格才会响应，包括当作曲家获得焦点时。可用性遵循菜单：终端、浏览器、桌面和讨论需要相应的功能；仪表板需要可用的会话板，并且在紧凑窗格中被省略。对话没有捷径。

| 控制板      | macOS | Windows / Linux  |
| ---------- | ----- | ---------------- |
| 终端   | ⌃\`   | Ctrl+\`          |
| 浏览器    | ⌘⌥⇧U  | Ctrl+Alt+Shift+U |
| 文件数      | ⌘⇧B   | Ctrl+Shift+B     |
| 边聊  | ⌘⇧S   | Ctrl+Shift+S     |
| 桌面    | ⌘⌥⇧D  | Ctrl+Alt+Shift+D |
| 讨论 | ⌘⌥⇧J  | Ctrl+Alt+Shift+J |
| 仪表板  | ⌘⌥⇧G  | Ctrl+Alt+Shift+G |
| 审阅     | ⌘⌥⇧E  | Ctrl+Alt+Shift+E |

Command+Option 和弦通过物理键接受 Option 符号； Ctrl+Alt 和弦需要匹配的 ASCII 字母才能保留非 ASCII AltGr 文本。死键和合成将被忽略。

新的面板和弦包括 Option/Alt 以避免浏览器操作，例如开发人员工具、朗读和查找上一个，以及 OpenClaw 现有的调试覆盖快捷方式。现有的终端、文件和侧聊天绑定保持不变。

<a id="this-mac-macos-app" />

### <a id="this-device-(macos-and-ios-apps)"></a><a id="this-device-macos-and-ios-apps"></a> 此设备（macOS 和 iOS 应用程序）

在 [macOS 应用程序 ](/platforms/macos) 中，“设置”包括一个 **此 Mac** 组，用于该 Mac 上的设置。 **此 Mac** （`/settings/device`） 包含应用程序行为、设备功能、浏览器登录导入和 cookie 同步以及开发人员工具。 **功能 → 桌面共享** 默认启用，并在配对批准后在 **Systems** 中提供此 Mac 的现有屏幕共享服务。它独立于代理 **计算机 Control** 和 **保持计算机唤醒**。更改它会自动重新连接这台 Mac；它不会更改远程网关主机的桌面设置或启用 macOS 屏幕共享。 **Permissions** （`/settings/device/permissions`） 显示 macOS 权限状态和操作、位置首选项以及活动计算机状态。

**Talk** 添加了一个 **Mac** 部分，用于语音唤醒、一键通、声音、麦克风和语言。 **Updates** 添加了应用程序版本、自动更新首选项和 **检查更新**。这些设备设置仅出现在 OpenClaw 应用程序内；普通浏览器保留网关设置。对话触发词是网关设置，并且在每个浏览器中都可用。

在 iOS 上，该组是 **This iPhone** 或 **This iPad**。设备页面显示外观、通知、摄像头、保持唤醒和运行状况摘要（如果有），以及打开诊断、许可证、关于和 Apple 观看的操作。仅显示应用程序发布的设置； iOS 不显示 Mac 浏览器或应用程序更新控件。权限包括设备发布的访问权限，包括对联系人或照片的有限访问权限。 iOS 上的精确位置是只读的； **打开设置**打开系统设置。通话显示设备的语音唤醒、通话模式、通话按钮、背景通话和扬声器控件。

<a id="templates-labs" />

## Templates

Open **Customize → Templates** to browse official Template packages from
ClawHub on the **Templates** page. Search the catalog, review the files and
capabilities a Template will install, then select **Add** to create its agent.
Opening a catalog entry keeps the selected published version in its detail link,
so the files you review and the agent you add use the same release. A detail link
without a version opens the latest published release.
Add creates an ordinary agent and opens its chat. It does not create a separate
installed Template to update or remove. Delete the agent through normal agent
controls; shared plugins and MCP servers remain installed. See
[Templates](/cli/templates) for the package contract and local-source CLI commands.

Templates are available by default without a settings switch. An existing
`gateway.controlUi.experimental.templates: false` remains an advanced opt-out
that hides discovery and blocks new Add operations. Set it to `true` or remove it
to restore availability. Existing agents keep running.

## <a id="speech-bubbles"></a> 语音气泡

**设置→实验室→语音气泡**控制`gateway.controlUi.experimental.chatBubbles`（默认关闭）。启用它会使主页默认使用气泡并公开每个对话的视图菜单切换。浏览器本地 on/off 选择优先于主页默认设置。关闭实验室会隐藏开关并恢复各处的标准视图，而不会清除这些选择；重新打开它可以恢复它们。更改适用于打开的 Control UI 页面，无需重新启动网关。

## <a id="custom-plugin-ui"></a> 自定义插件 UI

Enabled plugins can add native pages, widgets, actions, and view replacements
by default. Custom plugin UI is no longer a Labs setting. Installed plugin
details and existing enable reviews disclose native UI from the inspected
manifest; catalog install surfaces explain that plugin code may also include
native UI when the catalog does not provide that information.

Only install plugins from authors you trust: native UI runs in the Control UI
origin with each signed-in viewer's Gateway authority. It is not sandboxed.
All plugin APIs remain experimental; see
[Feature plugins](/plugins/feature-plugins) for authoring and the trust model.

The existing `gateway.controlUi.experimental.customPlugins: false` remains an
advanced opt-out for user-installed native UI. Existing explicit `false` values
stay off on upgrade; omission and `true` allow native UI. Changes hot-apply and
refresh connected pages without a Gateway restart. After disabling, reload
browser tabs to clear JavaScript that already ran. Enabled bundled plugin views,
backend operations, sandboxed dashboard widgets, and MCP Apps are unaffected.

经过身份验证的本机 UI 需要 HTTPS 或浏览器信任的环回 URL。在非本地普通 HTTP 上，插件页面解释了如何打开支持的 URL；仪表板配对和后端插件操作仍然可用。

<a id="import-assistant-memory" />

## Import agent memory

Open **Settings** → **Import memory** to bring local Codex, Claude Code, or Hermes memory
into an OpenClaw agent. The Gateway discovers supported local memory on its own
host, so a remote Control UI imports from the Gateway computer rather than the
browser computer.

如果代理列表加载失败，页面会显示网关错误。选择**Refresh**重试； **设置→内存**针对相同故障提供**Retry**。

1. 选择目标代理。
2. 审阅检测到的源集合和 Markdown 文件名。文件内容不会在计划响应中发送，也不会显示在页面上。
3. 选择要导入的集合并确认。应用会在写入前重新构建计划，因此过时的选择会安全失败。
4. 如果文件已存在，启用 **替换现有导入**，刷新预览，然后确认替换。

Codex 仅导入其汇总后的 `MEMORY.md` 和 `memory_summary.md`。Claude Code 会从项目自动记忆目录以及已配置的 `autoMemoryDirectory` 导入 Markdown；它不会通过此页面导入会话、设置、指令或凭据。文件会被复制到所选工作区下的 `memory/imports/` 中，活动记忆插件可在此对其进行索引。源文件不会被更改。

如需更简便的对话路径，请打开 **设置 → 询问 OpenClaw** 并说 `import memory`。聊天向导只会将新检测到的记忆复制到现有的默认代理工作区；它不会选择其他目标代理，也不会替换冲突项。它会报告每个源已确认的复制数量，并在可能于部分复制后发生失败时发出警告。当你需要选择目标、预览文件或进行替换时，请使用专用的导入记忆页面。

如果错误表明应用已完成但无法返回其结果，请在开始另一次导入之前检查迁移报告和目标文件。重试相同的待处理请求会重用其记录的结果，而网关会保留它。插件清理警告不会撤消已完成的副本。

规划和应用需要 `operator.admin` 权限。每次应用都会在状态存在时创建经过验证的 OpenClaw 备份，写入已脱敏的迁移报告，并在替换现有目标文件前保留项目级备份。有关路径和召回行为，请参阅[记忆概览](/concepts/memory#import-from-coding-assistants)。

## <a id="mcp-page"></a> MCP 页面

专用 MCP 页面是 `mcp.servers` 下的 OpenClaw- 托管 MCP 服务器的操作员视图。它本身不会启动 MCP 传输；使用它来检查和编辑保存的配置，然后在需要实时服务器证明时使用 `openclaw mcp doctor --probe`。

典型工作流：

1. 从侧边栏打开 **MCP**。
2. 检查汇总卡片，了解总数、已启用、OAuth 和已过滤服务器数量。
3. 查看每一行服务器的传输方式、启用状态、认证、过滤器、超时和命令提示。
4. Add, enable, disable, or remove servers directly on the MCP page. Choose Streamable HTTP, SSE, or stdio explicitly; stdio command lines accept quoted arguments such as paths with spaces. Use the **Plugins** page for one-click plugin installs and discovery.
5. 编辑作用域内的 `mcp` 配置部分，以配置高级服务器字段，例如环境变量、工作目录、请求头、TLS/mTLS 路径、OAuth 元数据、工具过滤器和 Codex 投影元数据。
6. 使用 **保存** 进行配置写入，或使用 **保存并发布** 让正在运行的 Gateway 应用更改后的配置。
7. 在终端中运行 `openclaw mcp status --verbose`、`openclaw mcp doctor --probe` 或 `openclaw mcp reload`，用于静态诊断、实时验证或清除缓存运行时。

该页面在渲染之前会编辑带有凭据的 URL- 之类的值，并在命令片段中引用服务器名称，因此复制的命令仍然可以使用空格或 shell 元字符。完整的 CLI 和配置参考：[MCP](/cli/mcp)。

## <a id="activity-tab"></a> Activity 标签页

从侧边栏的 **Activity** 视图中打开 **Pages** 视图，或者在 Control UI 的基本路径下访问 `/activity`。它有两个选项卡和一个深层链接检查器：

- **Sessions** shows recent session activity grouped by day, with search, time, and people filters. Sessions sort newest first by their latest input or completed run, using the same time as the row's age and day group. Internal completion-delivery attempts do not advance the latest-input time. Pins do not affect this order. While you read farther down the feed, session details still update without reordering the list. The feed catches up automatically when you return to the top and stop scrolling. Each row shows the human attribution and configured agent avatar/name. The feed, search results, and counts exclude subagent runs and internal system sessions, such as the records used to publish GitHub pull requests. Active rows offer **Inspect run** when the Gateway has recorded a run reference.
- The pulse card above the list describes the selected time window: hourly bars for **Last 24 hours**, daily bars for **Last 7 days** and **Last 30 days**, and monthly bars for the last 12 months under **All time**, using local time. Its counts of active sessions, sessions started in the window (omitted for All time), associated people, and sessions running now follow the current filters and include matches beyond the 100-row window; All time counts every match even though its bars cover 12 months. Each session contributes once, to the bar of its latest activity; the chart is labeled **Sessions by last activity**, not a count of messages or completed tasks. Peak bars show their session count. **All time** keeps all matching sessions in its summary but labels the chart **Last 12 months**; the chart’s accessible description counts only the sessions in those bars. An empty chart says that no activity was recorded in the period.
- Each 会话可以用一到三句话进行滚动回顾：做了什么以及工作进展如何。回顾使用代理的 [ 实用程序模型 ](/gateway/config-agents/models#agents-defaults-model) 并在客户端和网关重新启动之间共享。初始加载使用微光占位符；现有的回顾令人耳目一新。刷新失败会保留最后的回顾并识别刷新失败。 **Retry recap** 在网关冷却后请求再次尝试。只读查看者可以读取缓存的摘要，但无法请求生成。在具有混合权限的页面上，仅查看会话不会阻止可写会话的回顾生成。
- 具有 GitHub 结帐的会话显示关联的分支 PR 及其 added/removed 行计数。将鼠标悬停在 PR 上或通过键盘聚焦以预览其详细信息，或选择它以打开 GitHub。在打开的 PR 存在之前，分支会显示其与默认分支的差异，包括未提交的工作。这些是 checkout/PR 统计数据，而不是累计会话编辑计数；不可用的计数保持隐藏，保留的陈旧数据带有警告。
- Branch PR cache and quota-backoff windows use elapsed time, so wall-clock corrections do not shorten or extend them.
- **Current work** shows running and queued sessions from the Gateway. Rows show the agent’s name when available. Agents with the same name include their IDs so you can tell them apart. Open a session to inspect its tool activity in Chat.
- **Run inspector** is deep-link only and reads the Gateway's durable, immutable `audit.run.inspect` safe-only projection. The RPC contains required `decisionDisplays` and never a raw `decisions` field. Use **Inspect run** on an active session or open `/activity?view=run&run=<percent-encoded-run-id>` directly. Reloading or revisiting the link queries the Gateway again; it never reconstructs identity from browser-local events.

会话视图拥有独立于侧边栏的查询。它的人员过滤器在分页之前使用网关的完整可见会话关联，而不是四头像参与者预览。 `sessions.list` 接受 `involvingProfileId` 和 `includePeople`；响应报告已解析的选定配置文件 ID、有限人数和 `peopleIncomplete`。只有网关配置文件显示为人。远程、代理和未解析的身份无法通过同等的原始 ID 获取配置文件名称或链接。计数和日期描述相关的会话，而不是一个人的最后输入；记录的参与、验证的创建和分配的责任仍然与查看会话的权限不同。旧的个人资料链接遵循个人资料合并。人员弹出窗口记录了不完整的参与者历史记录；页脚标识被截断的结果。

会话视图在随机的四到五秒窗口中收集会话更改事件，以后的事件无法推迟。自动刷新完成后，下一个刷新将等待其持续时间的三倍，时间范围为 5 到 15 秒。事件驱动的刷新会在浏览器选项卡隐藏时暂停，并在您返回时追上一次，尊重冷却时间。更改过滤器或重试失败的请求仍会立即加载。侧边栏的会话功能还 [ 重用行快照和步数列表读取 ](/web/control-ui/sessions-and-sidebar#sidebar-navigation)。活动链接在初始加载和导航期间保留其搜索和人员过滤器。

The Gateway refreshes recaps after a run ends, not when a turn starts or new input arrives. A shared queue runs at most two recap calls at once and retries temporary overload or rate-limit failures up to three times with increasing delays, honoring provider retry timing. Without a usable Gateway credential for the utility model, the recap becomes unavailable immediately and the Gateway records “recap unavailable: no Gateway model credential” without attempting a provider call or scheduling retries. Authentication, configuration, and exhausted subscription failures require correction before retrying. Idle sessions make no repeated model calls, including when concurrent recap requests carry an older cached recap. Archiving retains the recap and requests catch-up; an agent still running in an archived session can update it when work finishes. Reopening requests a freshness check; new work is recapped after its run ends. Older sessions backfill in bounded chronological chunks when requested from Activity. Recaps read user and assistant conversation text, preferring final answers and skipping tool calls/results. Existing cached recaps gradually adopt the shorter format through the same queue while retaining their previous coverage. Incognito sessions and subagent sessions do not generate recaps. Recaps are generated text and do not determine whether a task is complete or grant access to a session.

由代理创建的可见对话也会收到回顾，包括生成的仪表板聊天和分配给侧边栏组的对话。他们的家长会话链接并不会将他们排除在回顾生成之外；隐藏的背景子代理仍被排除在外。

Recap generation honors the session's assigned human owner's model policy, or its authenticated profile creator's policy when no human owner is assigned. Denying or revoking that policy stops new provider calls, including retries and fallbacks; the Gateway logs the reason and keeps the previous recap. Refreshes use the session owner's policy even when another viewer requests them. Assigning a task to an agent or the system does not remove its authenticated creator's policy. Sessions without an assigned human owner or authenticated profile creator retain Gateway service authority. To stop all recap generation for an agent, disable its utility routing with `utilityModel: ""`; this also disables its other utility routing. Session access still controls who can read recaps or request refreshes. See [operator model policy](/gateway/operator-scopes#named-operator-roles).

超大消息通知仅适用于省略的用户或助理消息。过大的工具结果（包括屏幕截图）不会触发它。较旧的缓存通知在下一次回顾刷新之前保持可见，这将清除仅屏幕截图的通知，同时保留早期超大对话消息的通知。旧的遗漏标志会重新检查一次并用当前缓存修订版进行标记。纠正当前的回顾不会调用模型。

要查找较旧的存档对话，请在人员筛选器中选择 **Sessions**、**All time** 和 **Everyone**，然后在 **Search 会话中输入其名称或标签标题…**。此元数据搜索包括存档会话，并适用于 100 个结果窗口之前的整个呼叫者可见存储。如果结果被截断，请缩小查询范围。打开存档的比赛以读取其保留的历史记录，然后选择 **Unarchive** 继续相同的对话。

**Active sessions** loads when you open Current work and refreshes after reconnecting, so sessions already running or queued appear before new tool events arrive. It shows up to 100 sessions you are allowed to see, including work on other agents and agent-owned global sessions. A limit notice appears when more sessions match. Select a linked row to open that session. Reserved `unknown` sessions show status without a conversation link; raw `global` sessions do the same outside global session scope, where the Home URL addresses a different session. Changes update this snapshot while the view is open; disconnected or failed reads show a visible status instead of claiming that sessions are idle.

运行检查器显示保留的信任域、入口、调用者、代表主体、发起人、代理定义和委托人、运行时实例、适用的授权、保证证据、沿袭和有界决策接收列表。每个事实都有一个文本证据状态。 **Absent**表示所属边界明确记录没有值； **unattributed** 表示受支持的路径没有可用的调用程序； **unknown**表示预期证据缺失或不可读； **unsupported** 表示该路径没有阶段 0 证据合约。颜色仅作为补充。

选择一个收据以查看网关的有界安全显示投影：结构操作和结果字段、证据限制和经过验证的显示出处。仅当网关从拥有的调用路径知道生产者合约时，才会出现固定的核心摘要和后续步骤。通用或未经验证的收据显示结构 `unknown` 分类，并省略其摘要、补救措施和自称所有者元数据。活动直接使用安全结果：它不执行 UI-side 推理、接收后剥离或原始接收回退。 **Enforced** 表示记录的所有者在验证确切的上下文、执行和运行元组后更改了结果。 **仅归属**记录未经声明授权而发生的事情。 **Unsupported** 表示观察没有阶段 0 执行合同。检查员将这些状态显示为文本标记和颜色，并且从不从其他字段推断原因。

收据请求仅限 50 条记录。 **加载更多收据**跟随网关的不透明光标并保持较早的页面可见。稍后页面错误不会丢弃已显示的收据。每个收据链接都会将 `receipt=<opaque-display-selector>` 以及后面的页面中的 `decision=<opaque-cursor>` 添加到所选运行或执行 URL 中。网关拥有的选择器选择投影显示行，而不暴露 URL 中存储的收据标识符或作为页面文本。重新加载该链接会请求相同的有界页面并选择相同的投影行。过期或无效的页面光标是显式检查错误；选择**重新启动检查**保留选择的运行或执行并从首页重新启动。

批准和消息传递链接使用 `approval-decision:` 和 `message-decision:` 选择器命名空间。所有者查询从与显示的收据相同的快照中的行元数据中创建每个选择器；私人收据、解决方案和事件标识符永远不会成为 URL 参数。

运行检查需要 `operator.read` 权限，以及通告 `audit.run.inspect` 的 Gateway。执行身份收集默认关闭；启用 `logging.audit.executionIdentity`，重启 Gateway，并在需要此证据时记录新的运行。保留的上下文限制为 30 天和 100,000 行。因此，已知运行可能报告身份证据不可用或已过期；当一个运行引用关联多个执行时，该运行引用也可能不明确。UI 不会在多个执行之间猜测：请选择返回的候选项，以导航到 `/activity?view=run&execution=<percent-encoded-execution-id>`，并查询该确切执行。

审计账本是尽力而为的运行证据，而不是无损的合规档案。记录缺失或过期并不能证明某次运行或操作未发生。检查器绝不会显示提示词或消息文本、命令正文、参数、文件路径、凭据、环境值、原始源标识符或任意插件数据。有关收集、隐私、保留期限和 CLI 检查详情，请参阅[审计历史](/gateway/audit)。

## <a id="meetings-page"></a> 会议页面

打开 **Pages → Meetings** 以阅读在 `/meetings` 中保存的会议记录。使用 Pages 文稿中的固定按钮，或将其拖动到导轨中，创建个人快捷方式。会议不是默认固定项目。会议记录与 **Sessions** 中的座席聊天历史记录搜索是分开的。

每个页面最多包含 50 个会议，按当地时间分组，最新的会议在前。行显示参与者预览、持续时间、可用概述以及不同的 **进行中** 和 **未捕获语音** 状态。按标题或 session/source ID 搜索，然后选择会议。现有的 `/meetings?selector=...` 链接默认打开 **Summary**，包括在捕获处于活动状态时。不搜索会议 URL。打开 **Filters** 进行提供商、帐户、代理和日期控制；当这些过滤器处于活动状态时，该披露会自动打开。提供商、帐户和代理 ID 完全匹配。日期过滤器使用 UTC 会话开始时间，具有包含下限和排除上限。 **下一页**继续排序结果； **首页**，过滤器更改，或**刷新**开始新的分页过程。读者打开正在进行的会议和已完成的会议的 **Summary**。选择 **Transcript** 读取带时间戳的语音。显式选择的选项卡保持选中状态，包括捕获结束时。带有转录搜索且没有显式选项卡的 URL 将打开 **Transcript**。带时间戳的演讲者文本显示在桌面上的列表旁边或移动设备上的单列中。其 URL 保留选定的会议和选项卡。

当页面可见并已连接时，库和活动会议每三秒自动刷新一次。 **实时捕捉**显示经过的时间；空的活动记录显示 **等待语音**。更新显示已保存的语音，因此提供商捕获和转录可能会增加延迟。后台读取保留过滤器草稿、当前转录本页面和加载的历史记录，而无需加载闪存。阅读器会自动加载每一页并保留较早的文本。隐藏的选项卡会暂停自动读取，并在再次可见时赶上。一旦注释可用，已完成的会议刷新频率就会降低；没有笔记的会议在捕获停止后会继续检查存储的摘要。

使用拥有代理的实用模型保存新语音时，主动捕获大约每五分钟生成一个摘要。汇总工作不重叠；安静的时间保留现有的笔记。配置的主要模型和文本启发式在需要时提供后备注释。 **到目前为止的摘要** 标记临时注释并显示它们的生成时间。摘要生成过程中会继续捕获，停止会议会保存新的最终摘要。

**在此转录本中搜索** 在自动加载的有界服务器页面中搜索完整存储的转录本，直到完整转录本或所有匹配项可见。 **Summary** 渲染存储的 Markdown 注释，并将转录部分保存在单独的 **Transcript** 选项卡中，并标记模型生成的或启发式出处（如果可用）。通过演讲开始会议但没有保存摘要，会自动请求生成具有写入权限的操作员。在音符到达之前，生成状态保持可见；失败提供重试。缺失的摘要和空的成绩单具有明显的空状态。保存的摘要独立于语音页面加载。如果成绩单页面超出其传输限制，您仍然可以阅读已保存的笔记并在下面的导出限制内下载导出内容。

**下载 Markdown** 下载文字记录和任何存储的摘要； **Download JSONL** 下载读者的公共话语投影，包括全文、序列、话语和说话者身份、源时间戳和最终性（如果有）。排除提供商私有元数据和本地文件系统路径；本地 CLI 导出保留其现有的原始格式。浏览器导出限制为 4 MiB，并且会明显失败，而不是下载部分文件。对于较大的导出，请使用 [ 转录本 CLI](/cli/transcripts)。存档访问需要 `operator.read` 或其 write/admin 含义以及允许读取共享存档的配置文件；代理过滤器不会绕过该限制。

如果图书馆读取或下载报告被拒绝访问，浏览器将清除其缓存的图书馆和读者页面。 **Retry** 会隐藏这些注释，直到收到新的授权响应为止，并从第一页开始阅读，无论选择的是 **Summary** 还是 **Transcript**。仅临时网络错误不会删除已加载的阅读器页面。已下载的文件仍归您所有。

在 **设置 → 通信 → 会议 capture** 中配置捕获，它也链接回库。从会议打开时，**返回应用程序** 返回到相同的会议和库过滤器。管理员可以更改现有的 `transcripts.enabled` 设置并添加、编辑或删除 `transcripts.autoStart` 源。编辑通过共享配置草稿保留帐户和源定位器、标题和自定义会话 ID。表单更改通过标准设置协调器自动保存，包括验证和冲突处理。如果重新启动中断了待处理的草稿，页脚将显示 **Autosave 在重新连接后暂停**；查看保留的草稿并选择 **Save** 以在新连接上提交它。 **Messages** 保留默认的通信部分。完整的记录模式编辑器可在 **会议捕获 → 高级设置** 下找到。

仅标题编辑可保持当前捕获运行并将新标题应用于将来的捕获；当前和保存的笔记不会被重命名。连续捕获支持可选的自定义会话 ID。将生成的 ID 保留为空，并避免重复使用同一天的 ID，这可能会与现有存档条目发生冲突。占用模式自动选择会话 ID，并忽略自定义 ID 字段。编辑器在占用模式下禁用该字段，同时保留其保存的值。运行状况将启动重试与无法安全重试的捕获尝试区分开来。请参见 [ 捕获配置 ](/cli/transcripts#configuration)。

即使在运行时加载之前，也会为新源提供具有显式自动启动设置元数据的已启用插件清单。观察到的运行时间 `canStart: false` 会阻止新的设置。清单声明了支持和必需的定位器字段。当元数据不可用时，现有条目仍然可编辑，不会丢失字段。仅附加到已处于活动状态的会议机器人的提供程序不会作为引导自动启动源提供。

捕获是语音通道的选择加入：加入语音不会录制，录制参与者不会授予命令或代理权限。 **Enabled** 允许捕获； **Armed** 报告已注册订阅，未确认录制。 **未激活** 和 **Unknown** 保持不同。当保留的清理后的 URL 无法证明原始邀请身份时，配置的 URL 源仍然未知。保存的话语计数来自持久行。最新保存的文字记录是最近更新的包含话语的会话，而不是确切的最后摄取顺序。源语音时间被明确标记；不记录摄取时间戳。连续源可能跨越多个房间。启用占用模式后，捕获会在房间清空时保存注释，并且当已知生成其存储的 ID 源时，可以在十分钟内继续从同一源和代理最近停止的捕获。提供的或未知的来源开始新的捕获，使现有的注释保持不变。语音转文本可能会使用您配置的提供商并导致提供商使用。 UI 不会播放原始音频、按需生成摘要或删除文字记录。

会议读取与 `openclaw transcripts` 相同的共享 SQLite 记录。 Discord 语音和 Google Meet、Microsoft Teams 和 Zoom 会议插件填充此商店。有关捕获设置、代理读取和导出的信息，请参阅 [ 脚本 CLI](/cli/transcripts)。
