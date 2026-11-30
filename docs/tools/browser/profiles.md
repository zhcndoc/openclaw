---
summary: "The built-in openclaw, user, and chrome profiles, the Control UI Browser panel, and Browser handoff (Take control)"
title: "浏览器配置文件"
read_when:
  - "您正在托管浏览器和登录的 Chrome 会话之间进行选择"
  - "您需要一个无需任何人使用计算机的配置文件"
  - You are using the Browser panel in the Control UI or taking manual control from the agent
---

- `openclaw`：受管理、隔离的浏览器（无需扩展）。
- `user`：内置的 Chrome DevTools MCP 附加配置文件，用于你的 **真实已登录 Chrome** 会话。Chrome 在 OpenClaw 首次附加时会显示一个阻塞性的“允许远程调试？”提示，因此此时必须有人在电脑前。
- `chrome`：内置的 [Chrome 扩展](/tools/chrome-extension) 配置文件，用于你的 **真实已登录 Chrome** 会话。即使电脑前无人，只要通过手机也能使用，因为它是通过 OpenClaw 浏览器扩展而不是远程调试端口来驱动标签页，因此不会出现“允许远程调试？”提示。

对于代理浏览器工具调用：

- 默认：使用隔离的 `openclaw` 浏览器。
- 当现有登录会话很重要且用户 **不在电脑前**（Telegram、WhatsApp 等）时，优先使用 `profile="chrome"`（扩展）。
- 当现有登录会话很重要且用户 **在电脑前** 以批准附加提示时，优先使用 `profile="user"`（Chrome MCP）。
- `profile` 是你想要特定浏览器模式时的显式覆盖选项。

如果你希望默认使用受管理模式，请设置 `browser.defaultProfile: "openclaw"`。

Status and profile listing are passive: they never start a browser, attach Chrome
MCP, or open a CDP WebSocket. Use `browser start` or an explicit browser action
to attach. Chrome MCP and shared extension-relay tab counts reflect the last
explicit tab enumeration; locally owned relays report their current tab metadata.
Live readiness and graphics inspection are available through `browser doctor --deep`.

## <a id="browser-panel-in-the-control-ui"></a> Control UI 中的浏览器面板

The Browser panel follows the current session's latest successful browser tab,
including its profile and host or node. This does not change
`browser.defaultProfile` or another session's selection. Without a session browser target, the panel uses
the configured default routing.

聊天侧面板仅显示此会话的选项卡：其代理或面板打开的选项卡，以及其对话使用的选项卡。其他会话的选项卡和在 OpenClaw 外部打开的选项卡保持隐藏。聊天会话外部的浏览器底座列出了每个选项卡。从会话面板打开的选项卡属于该会话，并遵循现有会话选项卡清理：重置或删除会话时它们关闭，空闲和每个会话限制由 `browser.tabCleanup` 控制。在该所有权存在之前从面板打开的选项卡没有记录的会话，因此它们保持打开状态，但仅显示在聊天会话之外的浏览器底座中。

该面板适合隔离的、本地管理的浏览器的视口的大小。对于现有会话 Chrome、附加扩展的浏览器、仅附加 CDP 和远程浏览器，预览会在本地缩放，而无需调整浏览器窗口或页面视口的大小。显式浏览器调整大小操作仍然可用。

当页面重新绘制时，面板实时流式传输活动选项卡。它会退回到节点路由浏览器、Chrome MCP 现有会话配置文件、缺少 Playwright 或流连接失败的屏幕截图。导航规则适用于流：导航到被阻止的地址会停止它并清除视图。

## Browser handoff

The Browser panel and the agent can view the same browser at the same time. When
a workflow hits a step you want to handle yourself, use **Take control** to
pause agent input on that browser profile without losing the session or closing
the tab.

### When to use it

- **Sign-ins and 2FA:** Log into an account, complete a passkey or one-time
  code challenge, or approve an OAuth consent screen.
- **CAPTCHAs and human checks:** Solve interactive verification steps that the
  agent should not attempt blindly.
- **Sensitive forms and payments:** Enter payment details, manage saved
  passwords, or review a final checkout/submission screen before handing back.

### Taking and releasing control

1. Open the **Browser** panel in the Control UI (from the chat side panel's
   **+** menu, or by asking your agent to show the browser panel).
2. Click **Take control** in the panel toolbar.
3. Complete your sign-in, CAPTCHA, or form step directly in the live browser
   view.
4. Click **Release control** when you are ready for the agent to continue.

Control also releases automatically if you close the Control UI window, if the
connection drops, if the browser runtime stops, or after **5 minutes without
input** from you. **Take control** is available for browsers running on the
Gateway host; it is not available for node-routed browsers.

### What happens while you have control

- **Agent actions pause cleanly:** While your Control UI connection holds
  control of that browser, browser input from anyone else (the agent's browser
  tool, the `openclaw browser` CLI, and other Control UI windows) is refused at
  the route boundary. The agent's browser tool reports that browser input is
  paused while you have control, and its turn continues instead of crashing.
- **In-flight actions and observation continue:** An input action that had
  already started may finish. Read-only observation (such as snapshots,
  screenshots, and PDFs) stays available so the agent can still see the page
  state when you ask it to resume.
- **Other browsers stay unaffected:** Control is scoped to the browser behind
  that profile; other separate browser profiles are unaffected.

### Chrome settings and passwords

You can open `chrome://settings` (for example `chrome://settings/payments`) and
`chrome://password-manager` from the panel's address bar to add a payment card
or manage saved passwords yourself. They always open in a new tab, and only
your authenticated Control UI connection can list, view, or use them. The
agent's browser tool, the `openclaw browser` CLI, and other Gateway clients
cannot open, list, read, capture, or interact with these pages, including while
you have one open. Other `chrome://` pages stay blocked for everyone.

This works for locally managed and CDP-attached Chromium profiles on the Gateway
host. It is not available for node-routed browsers, Chrome MCP existing-session
profiles, or the browser extension, and a profile that runs Chrome's headless
shell has no settings pages to open. Chrome may ask for your device password
before showing a saved password; that prompt appears on the computer running the
browser, not in the panel.

已建立的流断开连接后，面板会刷新其屏幕截图，并在短暂延迟后自动重试流。注释和检查会保留捕获的图像，直到您返回交互模式。

Browser tool calls appear in chat as ordinary expandable tool results; they do
not add page-preview cards. Tab actions without a page URL still update the
Browser panel's selection. Sandbox browser results remain available to the agent
but do not select a host browser. Expand the tool activity to inspect every
original call and result.

The panel's address bar opens web addresses and searches everything else.
An `http(s)://` URL, or a host with a dot, a port, `localhost` or an IPv6
address, opens as an address, even when its path or query contains spaces.
Other text, such as words with spaces or a single word like `openclaw`,
opens a Google search. For a single name such as `devbox`, the address bar
also offers **Go to `https://devbox/`** to open it as an address instead. None
of the browsers the panel drives exposes its own default search engine to
OpenClaw. Addresses without a scheme open over
`https://`; other schemes such as `javascript:` or `file:` are not opened,
and the address bar says so.

如果无法访问列出的选项卡，面板会说明导航规则是否阻止了该选项卡或其地址无法验证。选择另一个选项卡、输入允许的地址或在临时查找失败后刷新。被阻止的 URL 保持隐藏状态；显示选项卡标题并不授予对其内容的访问权限。

Following a historical tab never starts a stopped managed browser: a fresh
launch cannot contain that tab. The panel shows **Start browser** instead.
Click **Start browser** to launch the browser and show its current tabs.

对于 macOS 和 Linux 上的本地 `attachOnly` CDP 配置文件，当 OpenClaw 可以验证附加的浏览器是否正在使用可见窗口运行时，直接预览屏幕截图会保留活动的 Chrome 选项卡。无头浏览器和无法验证模式的浏览器保留现有的激活行为，因此屏幕截图仍然可靠。显式选项卡焦点操作仍会激活请求的选项卡。
