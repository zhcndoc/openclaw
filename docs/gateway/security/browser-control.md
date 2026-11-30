---
summary: "为模型提供真正的浏览器会暴露什么，以及限制它的 SSRF 策略"
read_when:
  - "启用浏览器控制或 Chrome 扩展中继"
  - "决定代理可以驱动哪个浏览器配置文件"
  - "调整浏览器 SSRF 允许和阻止列表"
title: "浏览器控制风险"
sidebarTitle: "浏览器控制"
---

## <a id="browser-control-risks"></a> 浏览器控制风险

启用浏览器控制会让模型获得一个真实浏览器。如果该配置文件已经有登录会话，模型就可以访问那些账户和数据——请将浏览器配置文件视为敏感状态。

- 优先为 agent 使用专用配置文件（默认的 `openclaw` 配置文件）；避免使用你个人日常使用的配置文件。
- 除非你信任沙箱 agent，否则请保持对其禁用主机浏览器控制。
- 独立的 loopback 浏览器控制 API 仅支持 shared-secret 认证（Gateway token bearer 认证或 Gateway password）——它不会使用 trusted-proxy 或 Tailscale Serve 身份标头。
- 将浏览器下载内容视为不受信任的输入；优先使用隔离的下载目录。
- 如果可能，请在代理配置文件中禁用浏览器 sync/password 管理器。
- Snapshots replace password, one-time-code, and card number/security code field values with `[redacted]` across managed and Chrome MCP existing-session profiles; other field values stay readable. Masking reduces accidental exposure; it does not replace a dedicated profile.
- 对于远程 Gateway，“浏览器控制”等同于对该配置文件能够访问的任何内容拥有“操作者访问权限”。
- 保持 Gateway 和 node 主机仅限 tailnet 访问；避免将浏览器控制端口暴露给 LAN 或公共互联网。
- 不需要时禁用浏览器代理路由（`gateway.nodes.browser.mode="off"`）。
- Chrome MCP existing-session 模式并不“更安全”——它可以代表你操作该主机上的 Chrome 配置文件能够访问的任何内容。
- Browser Relay Authentication v2 永远不会发送持久化的扩展 relay key。扩展和外部 CDP 客户端会在返回短期、一次性、与连接绑定的 HMAC proof 之前，验证带签名的服务器 challenge。Proof 会绑定 protocol version、role、transport、method、resource、flow、profile 和 relay instance；在同一或其他 socket 上重放都会失败。
- `browser.extensionRelay.allowLegacyAuth` 默认设为 `true`，用于一个迁移窗口期。这会临时接受旧版 Bearer、Basic 和 token-subprotocol relay 客户端。更新所有 relay 客户端后，将其设为 `false`。V2 客户端在 proof 失败或收到不支持的响应后永远不会降级。
- Chrome 扩展配对会将其访问模式存储在扩展自有的 Chrome 存储中，而不是 Gateway 配置中。**All tabs** 会暴露该 Chrome 配置文件中所有符合条件的普通标签页，但会排除已暂停会话的标签页；**Selected tabs** 使用 OpenClaw 标签页组作为其 ACL。现有配对会迁移到 **Selected tabs**，而新的个人浏览器配对推荐使用 **All tabs**。无论哪种模式，Incognito 和 Chrome 内部页面都会被排除。
- 自动 Chrome 扩展设置使用从 Chrome 配置文件元数据中的确切解压扩展路径发现的源锁定本机消息传递清单。一次性主机仅接受带有新随机数的版本化请求，将输入上限设置为 4 KiB，验证 Chrome- 提供的源，并仅返回本地拥有的配对。它从不传输远程网关密钥。
- Native 主机清单、启动器和状态输出不包含配对密钥。 OpenClaw 拒绝符号链接、不安全的 ownership/modes、通配符来源以及使用相同主机名的外部注册。 Windows 使用手动配对回退，直到支持可执行的本机主机路径。
- 在浏览器机器上运行**节点主机**，并让网关在网关远离浏览器时代理浏览器操作（请参阅[浏览器工具](/tools/browser)）；将节点配对视为管理员访问，将网关和节点主机保持在同一尾网上，并避免通过 LAN、公共互联网或 Tailscale 漏斗公开 relay/control 端口。

### <a id="browser-ssrf-policy-(strict-by-default)"></a><a id="browser-ssrf-policy-strict-by-default"></a> 浏览器 SSRF 策略（默认严格）

Direct navigation to private/internal destinations stays blocked unless you explicitly opt in or configure a destination exception.

- Default: `browser.ssrfPolicy.dangerouslyAllowPrivateNetwork` unset, so direct navigation to private/internal/special-use destinations stays blocked. Legacy alias `allowPrivateNetwork` still accepted.
- **Default-mode redirect limitation:** Chrome MCP (`existing-session`) and raw CDP fallback check the requested and final URLs, without inspecting intermediate redirects. A permitted public URL can redirect to a private destination before the final-URL check rejects the result. That rejection cannot undo a request already sent.
- Explicit strict mode: set `browser.ssrfPolicy.dangerouslyAllowPrivateNetwork: false` to require redirect-hop inspection. Chrome MCP refuses `http(s)` navigation and tab opens before dispatch because it cannot provide that inspection; raw CDP fallback likewise refuses network tab creation. Use the managed browser with driver `openclaw` for strict navigation. See [Browser configuration](/tools/browser/configuration#configuration) for the additional strict-mode URL requirements.
- 选择性启用：将 `dangerouslyAllowPrivateNetwork: true` 设为允许这些目标。
- `browser.ssrfPolicy.blockedHostnames` 拒绝 DNS 之前的确切主机和通配符子域以及任何允许规则，包括专用网络例外。 `*.example.com`不遮挡顶点`example.com`；添加两者以阻止整个域。空列表或不存在的列表不会添加任何拒绝。 `tools.web.fetch.ssrfPolicy.blockedHostnames` 为受保护的获取（包括重定向）提供相同的策略。
- 在严格模式下，对 `*.example.com` 等模式和精确主机异常使用通配符感知 `allowedHostnames` 条目，包括 `localhost` 等其他被阻止的名称。
- Direct navigation requests are preflight checked. During the action and bounded post-action grace, guarded Playwright interactions (click, coordinate click, hover, drag, scroll, select, press, type, form fill, and evaluate) intercept policy-denied top-level and subframe document loads before HTTP request bytes, then best-effort re-check the final `http(s)` URL. Document interception stays on a tab after the first guarded navigation or interaction, so a document the page requests between actions is checked against the configured policy and stopped when denied. Documents from the origin the tab or frame is already on stay allowed, so a page can reload itself and follow its own links. A denied navigation that a page script requested is cancelled and the tab keeps its page; one the page did not request (address bar, reload or back) shows the browser's blocked page (`ERR_BLOCKED_BY_CLIENT`). Either way the request does not leave the browser. This lasts while the Gateway's connection to that browser is up; after a reconnect, a tab is covered again from its next guarded navigation or interaction.
- Before each fresh managed Chrome launch, OpenClaw best-effort disables network prediction, suppressing Chromium's observed speculative preconnect for those denied loads. This is defense in depth, not a policy boundary: a browser reused across a control-service restart and other browser backends may not share the hardening. Page routing remains request-level interception, not a network firewall: a popup's first request, Service Worker traffic, `fetch`/XHR and other subresource requests, and documents in tabs OpenClaw has not navigated or acted on can bypass it. On browsers OpenClaw did not launch with that preference (attach-only, extension relay and existing-session profiles), a speculation-rules prefetch of a denied URL that is same-site with the current page reaches the denied server, and a later navigation to it commits the denied document from the prefetch cache without any intercepted request. Final-URL checks remain detection/quarantine defense; complete prevention requires owner-side egress isolation or a policy-enforcing proxy.

```json5
{
  browser: {
    ssrfPolicy: {
      dangerouslyAllowPrivateNetwork: false,
      allowedHostnames: ["*.example.com", "example.com", "localhost"],
    },
  },
}
```
