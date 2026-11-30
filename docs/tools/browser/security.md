---
summary: "用于浏览器控制 API 和远程 CDP 凭证处理的环回身份验证"
title: "浏览器安全"
read_when:
  - "您正在查看浏览器控件 API 如何进行身份验证"
  - "您正在处理远程 CDP 令牌"
---

核心要点：

- 浏览器控制仅限本地回环访问；访问通过 Gateway 的认证或节点配对来完成。
- 独立的回环浏览器 HTTP API 仅使用 **共享密钥认证**： Gateway token bearer auth、`x-openclaw-password`，或使用已配置的 Gateway 密码进行 HTTP Basic auth。
- Tailscale Serve 身份头和 `gateway.auth.mode: "trusted-proxy"` **不会**对这个独立的回环浏览器 API 进行认证。
- If an HTTP listener (the standalone browser server or a sandbox browser bridge)
  starts and no shared-secret auth is configured, OpenClaw generates a
  browser-control credential for it:
  - When `gateway.auth.mode` is `none`, it generates a token and persists it as
    `gateway.auth.token`.
  - When `gateway.auth.mode` is `trusted-proxy`, it generates a password that
    stays in the Gateway process and is never written to config. Under
    trusted-proxy auth, `gateway.auth.password` is also a local Gateway login,
    and changing it restarts the Gateway.

  Out-of-process clients of the standalone loopback API under trusted-proxy
  therefore need an explicit `gateway.auth.password`.

  Auto-generation is skipped when an explicit string credential is already
  configured for that mode, or when `gateway.auth.mode` is `password`.

- The Gateway's in-process browser service has no HTTP listener. Starting it on
  first browser use never generates a credential or writes config.
- 如果你想使用自己控制的稳定密钥，而不是自动生成的密钥，请显式配置 `gateway.auth.token`、`gateway.auth.password`、`OPENCLAW_GATEWAY_TOKEN` 或 `OPENCLAW_GATEWAY_PASSWORD`。

远程 CDP 提示：

- 尽量优先使用加密端点（HTTPS 或 WSS）和短期令牌。
- 避免在配置文件中直接嵌入长期有效的令牌。
- 将 Gateway 和任何节点主机放在私有网络（Tailscale）中；避免公开暴露。
- 将远程CDP URLs/tokens视为秘密；更喜欢环境变量或秘密管理器。

## Local preview access

When `browser.ssrfPolicy` is absent, agents with unrestricted execution on the
Gateway host can navigate to `localhost`, `127.0.0.1`, and `::1` on any port in
OpenClaw's own live, managed local Chrome. This includes unrelated services bound
to loopback, consistent with that agent's existing host execution access.
For Gateway-managed execution, `tools.gatewayPolicy` must also permit `exec`;
independently authorized native harness execution keeps its own authority.

Any explicit `browser.ssrfPolicy`, including `{}`, disables this automatic
exception. Restricted or sandboxed agents, remote browser targets, externally
managed profiles, and browsers reached through a tunnel do not qualify. A live
OpenClaw-owned process is required; a loopback CDP address alone is insufficient.

The exception belongs to one tool invocation. OpenClaw checks its authority again
before navigation and before continuing each intercepted redirect hop, including
out-of-process iframe documents. It does not widen stored policy or grant private
network access to other tools. After the invocation ends, the tab is back under the
configured policy: a loopback page the exception opened stays open and can reload
itself or follow links within its own origin, but a document it requests from another
loopback origin between tool calls (a different port, for example) is stopped. Playwright is required for the exception; without
it, the existing browser policy applies.

A runtime config reload retires the current automatic grant. A fresh assistant
turn prepares it again; ordinary policy-controlled browser access is unaffected.
