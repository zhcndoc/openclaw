---
summary: "网关配置：绑定、身份验证、角色、Control UI、终端、远程、节点、TLS 和重新加载"
read_when:
  - "绑定或验证网关"
  - "分配网关角色或节点配对"
  - "配置网关 TLS 或重新加载行为"
title: "配置——网关"
---

`gateway.*` 下的网关运行时密钥。

完整密钥索引和其他顶级配置域，请参见[配置参考](/gateway/configuration-reference)。

## <a id="gateway"></a> 网关

```json5
{
  gateway: {
    mode: "local", // local | remote
    port: 18789,
    bind: "loopback",
    publicOrigin: "https://gateway.example.com",
    auth: {
      mode: "token", // none | token | password | trusted-proxy
      token: "your-token",
      // password: "your-password", // or OPENCLAW_GATEWAY_PASSWORD
      // trustedProxy: { userHeader: "x-forwarded-user" }, // for mode=trusted-proxy; see /gateway/trusted-proxy-auth
      allowTailscale: true,
      identityScopes: {
        "admin@example.com": ["operator.admin"],
      },
      rateLimit: {
        maxAttempts: 10,
        windowMs: 60000,
        lockoutMs: 300000,
        exemptLoopback: true,
      },
    },
    // Optional person-level access policy for team Gateway deployments.
    roles: {
      default: "guest",
      assignments: {
        byGithubLogin: { octocat: "maintainer" },
      },
      definitions: {
        maintainer: {
          sessions: { others: "write" }, // none | view | suggest | write
          agents: ["roboclaw"],
          scopes: ["operator.read", "operator.write", "operator.approvals"],
          workerProfiles: ["development"], // optional: explicit dispatch of own sessions only
        },
        guest: {
          sessions: { others: "view" },
          agents: ["roboclaw"],
          scopes: ["operator.read", "operator.write"],
          sandbox: "required", // inherit (default) | required
        },
      },
    },
    tailscale: {
      mode: "off", // off | serve | funnel
    },
    controlUi: {
      enabled: true,
      basePath: "/openclaw",
      // experimental: { customPlugins: false }, // Advanced opt-out: native UI from user-installed plugins
      // environment: { label: "edge", color: "amber" },
      // communityInvite: true, // show the dismissible sidebar Community card
      // root: "dist/control-ui",
      // github: { token: { source: "store", provider: "default", id: "CONTROL_UI_GITHUB" } },
      // embedSandbox: "scripts", // strict | scripts | trusted
      // allowExternalEmbedUrls: false, // dangerous: allow absolute external http(s) embed URLs
      // automaticallyFetchFavicons: true, // SSRF-guarded link favicon fetches
      // allowedOrigins: ["https://control.example.com"], // optional override of publicOrigin
      // dangerouslyAllowHostHeaderOriginFallback: false, // dangerous Host-header origin fallback mode
    },
    uploads: {
      enabled: true, // set false to reject client file/image uploads
    },
    cliAgents: {
      enabled: true, // show create-capable CLI session targets in the model picker
    },
    terminal: {
      enabled: false,
      // shell: "/bin/zsh",
    },
    remote: {
      url: "ws://127.0.0.1:18789",
      transport: "ssh", // ssh | direct
      token: "your-token",
      // password: "your-password",
    },
    trustedProxies: ["10.0.0.1"],
    // Optional. Default false.
    allowRealIpFallback: false,
    nodes: {
      pairing: {
        // Silent same-host pairing and access upgrades. Default: enabled.
        // Set false to require explicit approval for every device.
        autoApproveLocal: true,
        // Optional. Default unset/disabled.
        autoApproveCidrs: ["192.168.1.0/24", "fd00:1234:5678::/64"],
        // SSH-verified auto-approval. Default: enabled (true).
        // Set false to disable SSH verification only; this does not affect
        // autoApproveCidrs above. For manual-only node pairing, set false AND
        // unset autoApproveCidrs. Pass an object to tune: { user, identity,
        // timeoutMs, cidrs }.
        sshVerify: true,
      },
      commands: {
        allow: ["canvas.navigate"],
        deny: ["system.run"],
      },
    },
    tools: {
      // Additional /tools/invoke HTTP denies
      deny: ["browser"],
      // Remove tools from the default HTTP deny list for owner/admin callers
      allow: ["gateway"],
    },
    push: {
      apns: {
        relay: {
          baseUrl: "https://relay.example.com",
          timeoutMs: 10000,
        },
      },
    },
  },
}
```

<Accordion id="gateway-field-details" title="网关字段详细信息">

- `mode`：`local`（运行网关）或 `remote`（连接到远程网关）。除非为 `local`，否则网关不会启动
- `port`: local Gateway bind port, multiplexing WS + HTTP. It does not select the macOS SSH tunnel port. Precedence: `--port` > `OPENCLAW_GATEWAY_PORT` > `gateway.port` > named-profile default (`19001` for `dev`, otherwise derived from the profile name) > `18789`. When `--profile dev` selects the profile and `OPENCLAW_GATEWAY_PORT` is unset, the CLI sets `OPENCLAW_GATEWAY_PORT=19001`, so `19001` takes precedence over `gateway.port`.
- `publicOrigin`：网关的可选外部可访问 HTTPS 源，没有路径、查询或凭据。在本地开发期间，HTTP 仅适用于文字环回主机（`localhost`、`127.0.0.1` 或 `[::1]`）。每个请求者 MCP OAuth 需要此值并使用 `<publicOrigin>/oauth/mcp/callback` 作为其回调 URL。 Slack 会话卡操作、插件生成的查看器链接以及到 Control UI 的聊天深层链接也使用此来源。当 `gateway.controlUi.allowedOrigins` 被省略时，它提供浏览器源允许列表。当 Control UI 在反向代理路径前缀下提供服务时，单独设置 `gateway.controlUi.basePath`。
- `bind`: `auto`, `loopback` (default on regular hosts), `lan` (`0.0.0.0`), `tailnet` (Tailscale IPv4 when available, otherwise loopback), or `custom` (one IPv4 address). With `gateway.bind` unset, a detected container defaults to `auto`, which resolves to `0.0.0.0`; Tailscale Serve/Funnel still forces loopback. A resolved `tailnet` address and any `custom` address other than `127.0.0.1` or `0.0.0.0` require `127.0.0.1` on the same port for same-host clients; startup fails if either listener cannot bind. Non-loopback exposure remains limited to the selected interface.
- **旧版 bind 别名**：请在 `gateway.bind` 中使用绑定模式值（`auto`、`loopback`、`lan`、`tailnet`、`custom`），不要使用主机别名（`0.0.0.0`、`127.0.0.1`、`localhost`、`::`、`::1`）
- **Docker note**: with Tailscale off, the standalone image leaves `gateway.bind` unset, so detected-container startup uses `auto` and listens on `0.0.0.0`; Tailscale Serve/Funnel instead forces loopback. Non-loopback startup still requires configured auth. The image defines no host port publication; actual reachability depends on the runtime and network topology. Peers on the same container network and hosts with a route to the container address can reach the wildcard listener. Set `bind: "loopback"` explicitly for a loopback-only listener; host networking changes what that interface represents.
- **Auth**：默认必填。非环回绑定需要网关身份验证。实际上，这意味着共享 token/password 或具有 `gateway.auth.mode: "trusted-proxy"` 的身份感知反向代理。默认情况下，设置向导会生成一个令牌。
- 如果两者都`gateway.auth.token`和`gateway.auth.password`已配置（包括SecretRefs）， 放`gateway.auth.mode`明确地`token` or `password`。启动和服务install/repair当两者均已配置且模式未设置时，流会失败。
- `gateway.auth.mode: "none"`：显式的无认证模式。仅用于受信任的本地回环设置；引导提示会有意不提供此选项
- `gateway.auth.mode: "trusted-proxy"`：将 browser/user 身份验证委托给身份感知反向代理并信任来自 `gateway.trustedProxies` 的身份标头（请参阅 [ 受信任代理 Auth](/gateway/trusted-proxy-auth)）。该模式默认需要 **non-loopback** 代理源；同主机环回反向代理需要显式 `gateway.auth.trustedProxy.allowLoopback = true`。内部同主机调用者可以使用 `gateway.auth.password` 作为本地直接后备； `gateway.auth.token` 与可信代理模式保持互斥。
- `gateway.auth.allowTailscale`：当`true`、Tailscale服务身份标头可以满足Control UI/WebSocket身份验证时（通过`tailscale whois`验证）。 HTTP API 端点执行 **not** 使用 Tailscale 标头身份验证；它们遵循网关的正常 HTTP 身份验证模式。此无令牌流假设网关主机是可信的。当 `tailscale.mode = "serve"` 时默认为 `true`。
- `gateway.auth.identityScopes`：将经过验证的 trusted-proxy 用户或 Tailscale WhoIs 登录映射到仅限连接的操作员权限范围。电子邮件键不区分大小写；其他身份则必须完全匹配。对于 trusted-proxy Control UI 连接，`x-openclaw-scopes` 会限制设备注册或升级请求，以及最终的设备加身份会话权限范围。授权不会创建或修改配对记录。令牌、密码和无认证连接没有经过验证的身份，因此不会获得授权
- `gateway.roles`: a catalog of named operator roles. Setting `default` enables named-role enforcement for authenticated user profiles on team Gateways. Every definition specifies `sessions.others` (`none`, `view`, `suggest`, or `write`), allowed session-creation and agent-run `agents` (`"*"` or an array of agent IDs), and a closed `scopes` ceiling that also applies to identity-authenticated HTTP requests and signed Control UI plugin grants. Optional `sandbox` is `"inherit"` by default or `"required"` to sandbox the exec and file tools of sessions created under that role even when the agent's sandbox mode is `"off"`. This requirement is recorded once from the authenticated creator, cannot be changed through role updates or session mutation, and does not affect existing sessions. A sandbox-required person cannot start a host-execution session, including through an invitation; unavailable sandbox backends block session execution, and elevated or host-target exec overrides cannot escape that tool policy. This is not whole-host isolation; review the [sandbox exclusions](/gateway/operator-scopes#sandbox-exclusions). The administrator-scoped `users.setRole` Gateway method assigns or clears a profile's role and immediately disconnects its active clients so they reconnect with current authority. Identity-authenticated operator sessions do not receive reusable, person-unbound device/bootstrap tokens when their profile is role-enforced, and setting `gateway.roles.default` rejects identity-less device-token or bootstrap-token operator authentication; reconnect through trusted-proxy or other supported verified identity instead. `assignments.byGithubLogin` maps case-insensitive GitHub logins to defined roles before a person first signs in; a valid explicit profile assignment wins, then a matching cached GitHub identity, then `default`. Invalid or duplicate normalized logins and unknown role names are rejected; profiles without a cached GitHub identity do not match. `default` is optional and must name a configured definition when set. `assignments.byGithubLogin` requires a default, even for an empty mapping. Without a default, definitions enforce roles only for current OpenClaw ID members through their canonical linked profile, including ordinary trusted-proxy, HTTP, channel, and background access by that same person. A stored identity link without current membership is insufficient. Nonmembers retain device-token and setup-code sign-in, browser-code pairing, owner ingress, identity scopes, profile requirements, and session access as if `gateway.roles` were absent. In that state `users.setRole` accepts named member assignments but rejects named nonmember assignments; clearing with `role: null` remains allowed. Nonmembers have no effective role. `users.list` preserves the explicit `role` and adds `effectiveRole` and `roleSource` (`assigned`, `githubLogin`, or `default`). `sessions.others: "none"` also denies Gateway-wide `usage.cost`; audit diagnostics and other `operator.write` control-plane capabilities remain shared-domain surfaces, not hostile-tenant isolation. Omitting `roles` leaves existing solo and shared-secret deployments unchanged. See [Operator scopes](/gateway/operator-scopes#named-operator-roles).
- OpenClaw ID members use their canonical linked profile's effective role from `gateway.roles.definitions` with or without `default`, independently of sign-in transport. Invite approval assigns that profile role; the membership role is a display label, not a separate grant. Enabling OpenClaw ID installs missing `operator`, `viewer`, and sandbox-required `guest` presets without changing existing definitions, `default`, or `assignments`. Manage membership roles on **Access**; definitions are config-only. Missing definitions block member connections. See [Member roles](/gateway/operator-scopes#openclaw-id-member-roles) for preset scopes and Doctor checks.
- `gateway.roles.definitions.<role>.projects`: optional registry project IDs, or `"*"` for every registered project, that a role without `operator.write` may discover and open in addition to public GitHub repositories. Sessions and spawns reach a project granted only this way through an isolated managed worktree. Unknown IDs are ignored; omitting the field leaves project access unchanged. Grant edits apply to the next request without reconnecting clients or stopping runs. See [Project grants](/gateway/operator-scopes#project-grants).
- `gateway.roles.definitions.<role>.accessPolicyPlugin`：可选的精确插件 ID，其注册的网关访问策略必须授权受此角色管理的人员。例如，默认访客角色可能需要 `"visitor-access"`，而独立分配的员工角色则省略该字段。当插件丢失或禁用、其清单丢失或格式错误、加载失败或策略不提供当前权限时，网关会拒绝此角色的访问。当插件不可用时，参考仍然有效配置，因此独立工作人员和网关所有者可以修复它。省略该字段不会添加任何插件依赖项。

Access denials include a bounded `accessCause` in handshake error details and an
`[access-cause=...]` marker in post-connect WebSocket 4001 reasons and logs.
The Control UI displays the denial and pauses automatic reconnect for inactive
records, revoked grants, invalidated profiles, and unclassified check failures.
Use **Connect** after an administrator restores access. Known policy transitions
(`policy-unavailable`, `policy-set-changed`, and `plugin-lifetime-retired`)
allow fresh admission retries after at least 30 seconds, with backoff and jitter.
No retry preserves a revoked run's authority or bypasses admission.
Ingress and unknown-owner failures remain fail closed; the non-Gateway owner
isolation rules in [Secrets runtime model](/gateway/secrets/runtime-model) do
not grant access during a policy failure.

- `gateway.roles.definitions.<name>.modelPolicy`: optional model ceiling for a role's requests, queued work, and children. With `{}`, permitted models follow the designated source agent's primary and fallbacks. `sourceAgent` chooses that agent; `allow` replaces membership and `deny` excludes resolved model references, aliases, or trailing family patterns such as `provider/restricted-*`. An empty `allow` denies all models. With config reload enabled, edits confined to existing roles' model policies or project grants apply when committed without restarting the Gateway: requests using removed models are canceled while permitted models and unrelated work continue. Other role changes hot-apply and reconnect clients with current authority, including when combined with a model-policy edit. Existing manual model rules still apply; omitted role model policy and System access are unchanged. See [Named operator roles](/gateway/operator-scopes#named-operator-roles).
- `gateway.roles.definitions.<name>.accessPrograms.cyber`: optional Access ceiling: `"daybreak_blue"`, `"daybreak_red"`, both, or `[]` for Standard only. An explicit list binds every operator, including administrators. When omitted, admitted `operator.admin` authority includes all eligible programs; restricted operators receive Standard only. Model wildcards and retired model aliases do not grant programs. The selected model must independently be permitted, and the account/runtime must advertise the program. Changes retire current source authority and require fresh admission, including queued work and restart recovery. System/shared-secret use and Gateways without named-role enforcement keep their existing behavior. See [Access program grants](/gateway/operator-scopes#access-program-grants).
- 角色定义、代理信任、身份范围、Tailscale 身份验证和受信任代理策略热应用。模型策略之外的更改会使用当前权限重新连接现有客户端，但经过验证的 WebSocket 登录名会保留其连接并在仅另一个登录名的身份授予更改或仅重新排序其自己的范围集时接受运行。对自己已解决的拨款的更改将撤销保留和委派的工作；恢复拨款并不会恢复该权力。挂起的握手和写入不能保留已撤销的访问权限。身份验证模式更改仍然需要重新启动网关。
- `gateway.auth.rateLimit`：可选的失败验证限制器。适用于每个客户端 IP 和每个身份验证范围（共享密钥和设备令牌是独立跟踪的）。被阻止的尝试返回 `429` + `Retry-After`。更改热应用到现有的限制器：记录的故障、赢得的锁定期限和未决的环回延迟仍然存在。新的限制和豁免适用于后续尝试；删除该部分将恢复默认值。
  - 在异步 Tailscale Serve Control UI 路径上，同一 `{scope, clientIp}` 的失败尝试会在写入失败前串行化。因此，来自同一客户端的并发错误尝试可能会在第二个请求时触发限制器，而不是两个请求都作为普通不匹配竞争通过
  - `gateway.auth.rateLimit.exemptLoopback` 默认为 `true`；当你有意希望本地主机流量也受到速率限制时设置为 `false`（适用于测试设置或严格代理部署）
- 浏览器源 WS 认证尝试始终会受到限制，并禁用回环豁免（纵深防御浏览器发起的本地主机暴力破解）
- 在回环地址上，这些浏览器源锁定会按规范化的 `Origin` 值隔离，因此一个本地主机源的重复失败不会自动锁定另一个源
- `tailscale.mode`：`serve`（仅限尾网，环回绑定）或`funnel`（公共，需要身份验证）。 OpenClaw 将路由保留为前台声明，因此除非该路由处于活动状态并且在网关停止时释放该路由，否则启动会失败。不支持名为 Tailscale 的服务，因为 Tailscale CLI 只允许它们作为持久后台路由。
- `tailscale.preserveFunnel`：已弃用的迁移防护。当`true`和`tailscale.mode = "serve"`时，OpenClaw在启动时重新应用Serve之前检查`tailscale funnel status`。如果无法检查该状态，则在普通网关侦听器打开之前启动会失败。仍然以普通网关端口为目标的外部漏斗不会接收受管理入口来源。 OpenClaw 保持外部路由不变并发出警告。该路由只能通过具有有效转发客户端地址的显式配置 `gateway.trustedProxies` 源来使用通用代理归因；受网关保护的路由需要配置身份验证，而聚合检查和插件身份验证的 Webhook 则保留其自己的响应和身份验证策略。首先配置`gateway.auth.password`（最好是SecretRef）或`OPENCLAW_GATEWAY_PASSWORD`，并将`gateway.auth.mode`设置为`password`。然后运行 ​​`openclaw config set gateway.tailscale.mode funnel`，然后运行 ​​`openclaw config unset gateway.tailscale.preserveFunnel`。默认`false`。
- `controlUi.experimental.customPlugins`: allow native browser UI from enabled user-installed plugins, including local development plugins. Default: `true`, with no Labs switch. This existing key remains an advanced opt-out: explicit `false` values stay off on upgrade; omission and `true` allow native UI. Native UI runs with each signed-in viewer’s Gateway authority, so install only trusted plugins. Enabled bundled views, backend operations, sandboxed dashboard widgets, and MCP Apps are unaffected by the opt-out. Changes hot-apply and refresh connected browser tabs. After disabling, reload tabs to clear JavaScript that already ran. See [Feature plugins](/plugins/feature-plugins#enable-custom-plugin-ui).
- `controlUi.experimental.templates`: enable official ClawHub starter discovery and Add in Templates, Gateway catalog/Add methods, and local CLI Add. Default: `true`, with no Labs or replacement settings switch. This historical key remains an advanced opt-out: explicit `false` stays off on upgrade, and unset or `true` permits discovery and Add. Add creates an ordinary agent and installs its requirements; repeating Add creates another agent. Setting it to `false` blocks new Add operations, while existing agents keep running. An Add already admitted before the switch changes can finish safely. See [Templates](/cli/templates).
- `controlUi.allowedOrigins`：网关浏览器连接的显式浏览器来源允许列表。省略时，如果已配置，则默认为 `gateway.publicOrigin`。包括 `[]` 在内的显式列表将取代此默认值。私有同源 LAN/Tailnet UI 从环回、RFC1918/link-local、`.local`、`.ts.net` 或 Tailscale CGNAT 主机加载，无需启用主机标头回退即可接受。
- `controlUi.environment`：用​​于区分网关环境的可选视觉标识。设置 `{ label: "edge", color: "amber" }` 以显示匹配的顶部条纹、特工头像环、环境药丸、浏览器标题后缀和有色图标。 `label` 已被修剪，并且必须包含 1–24 个字符。 `color` 必须是 `teal`、`amber`、`purple`、`coral`、`pink`、`blue`、`green`、`red` 或`gray`。登录前标签和颜色可见；省略该设置以保持默认外观不变。
- `controlUi.newSessionModelDefaults`：`"last-used"`（默认）恢复记住的新会话模型、运行时和推理选择。设置 `"configured"` 以使用所选代理的配置默认值启动新草稿。在浏览器刷新或重新连接后，适用于 `/new` 以及由该网关提供服务的 UI 中的命令选项板。显式选择仍然可编辑，并且可以在当前未发送的草稿中重新加载；提交该草稿会取消其选择，因此下一个新草稿将使用配置的默认值。现有对话未受影响。保留工作空间、放置和快速模式首选项；存储的首选项不会被删除。在代理（或`agents.defaults`）上配置所需的模型和`thinkingDefault`；此设置不强制特定的模型或推理级别。
- `controlUi.communityInvite`: show a dismissible **Community** card at the bottom of the expanded sidebar, with links to Discord, Reddit, and X. On phones, the card uses a compact layout in the navigation drawer. Default: `true`. Set `false` on the Gateway serving the UI to hide the card for every browser using that deployment, including browsers connected to a different remote Gateway. The setting hot-reloads; existing pages pick it up after browser refresh or reconnect. Browser-local dismissals remain honored when this setting is re-enabled.
- `controlUi.github.token`：可选的 SecretRef 支持的服务凭证，用于 GitHub- 支持的配置文件验证、Control UI 项目发现和 GitHub 悬停预览，无需托管代理身份。将 `controlUi.github.host` 设置为选定的 `gateway.github.host` 以进行企业存储库服务访问。省略的凭证主机表示 `github.com`；不匹配的主机在请求之前被拒绝。公共档案元数据验证保留在公共发行者身上，并且仅使用符合条件的公共凭证；登录提供商拥有该人的身份。元数据缓存和配额冷却是自动的；请参阅 [Gateway 配置文件和 GitHub 信用值 ](/concepts/user-model#gateway-profile-and-github-credit)。悬停预览更喜欢所选代理的有效 `tools.github` 身份（包括继承的系统身份），并且仍然仅限于公共存储库。当网关应拥有独立于其共享进程环境的服务访问权限时，首选此显式设置。省略时，共享 `GH_TOKEN` 和 `GITHUB_TOKEN` 回退仅适用于 `github.com`，因此企业服务访问需要显式主机绑定凭据。显式配置但不可用的凭据会阻止请求，而不是允许不相关的凭据。其确切的环境或商店名称被排除在代理执行之外；自定义名称不会清除不相关的本机 `GH_TOKEN` 或 `GITHUB_TOKEN` 值。此凭证与 `tools.github` 代理身份分开，并且不会创建 OS-user 安全边界。会话 PR 摘要和 CI 详细信息使用存储库或签出记录的主机。公共 GitHub 会话保留在公共 API 上，并在选择企业主机时使用匿名访问；企业凭据和缓存的私人结果永远不会交叉到这些会话中。

- Tool活动描述由代理代理提供时自动出现；查看工具调用不请求实用模型完成。以前的 `controlUi.toolTitles` 设置已停用。运行 `openclaw doctor --fix` 将其从现有配置中删除。
- `controlUi.automaticallyFetchFavicons`: link favicons and external-link page previews in Control UI chat. Default: `true`. The authenticated browser asks its same-origin Gateway for each hostname. For inline link favicons, the Gateway requests `https://<hostname>/favicon.ico`, rejects IP literals and private/internal destinations, pins public DNS results, revalidates every redirect under the same strict SSRF policy, limits redirects/time/bytes/concurrency, validates the image, and returns a private-cacheable image blob. OpenClaw does not use Google or another favicon service for this flow. This discloses linked hostnames and the Gateway's network address to those destination sites. External-link page previews additionally request the public page title, declared favicon, and Open Graph or Twitter image through the Gateway, with the same public-network restrictions and bounded HTML/image processing. No browser cookies or site credentials are forwarded. These previews disclose the page URL and the Gateway’s network address to the destination and its declared image hosts. Set `false` to disable both automatic favicon and page-preview fetches; existing live browser screenshot previews are unaffected.
- `controlUi.dangerouslyAllowHostHeaderOriginFallback`：危险模式，为有意依赖 Host 标头源策略的部署启用 Host 标头源回退
- `cliAgents.enabled`：在 Control UI 新会话模型选取器中显示 **CLI 代理** 组。默认：`true`；设置 `false` 以禁用 CLI 代理和本机 CLI 会话创建。该组仅在网关通告 `sessions.catalog.list` 时出现，并且仅包含支持创建会话的目录提供程序。选择其中一个将打开侧边栏目录操作所使用的相同目录目标新会话流程。

  在 **设置 → 基础设施 → 网关** 中配置 CLI 代理。

  目录提供商还可以宣传基于终端的会话创建。仅当 `cliAgents.enabled` 打开、网关终端可用且所选提供商公开该功能时，该方法才可用。来电供应`cwd`；需要时，首先使用 `worktrees.create` 创建一个新的工作树，因为终端启动不提供工作树。

- `terminal.enabled`：管理范围的操作员终端。默认：`true`；设置 `false` 选择退出。终端在选定的代理工作区中启动主机PTY，继承网关进程环境，并且对于具有`sandbox.mode: "all"`的代理被拒绝。更改热应用：禁用关闭附加、分离和会话拥有的会话并取消挂起的打开；重新启用允许新的会话。重新加载打开的 Control UI 页面以获取更新的内容安全策略。
- `terminal.shell`：可选的 shell 可执行文件。未设置时，OpenClaw 在 Unix 上使用 `$SHELL`，在 Windows 上使用 `%ComSpec%`。更改热应用到新开通的终端；现有终端继续运行其原始外壳。
- `terminal.detachedSessionTimeoutSeconds`：终端会话在连接断开（页面重新加载、笔记本电脑睡眠）后存活的时间，通过 `terminal.attach` 保持可重新连接并重播最近的输出。默认值：`300`。设置 `0` 以在连接断开时终止会话。使用原始断开连接时间将更改热应用到现有的分离会话；过期的会话立即关闭，而连接的终端继续运行。分离的会话继续运行其命令，因此在共享或公开的主机上缩短此时间。
- `openclawId`: experimental [OpenClaw ID remote access](/concepts/experimental-features#openclaw-id-remote-access). `enabled` is the Labs switch (default `false`); `relayUrl` is the only iroh relay the tunnel uses; `issuerUrl`, `discoveryUrl` and `loaderDomain` are needed to turn on remote access for a claw; `clientId` (a public PKCE client) enables Sign in with OpenClaw ID in the Control UI account menu; `ownerDeviceInactivityDays` (default 90) and `memberDeviceInactivityDays` (default 30) set how long an owner device or a member's browser may go unused before the claw removes it. Off means inert: no tunnel child, no tunnel sockets and no calls to OpenClaw ID, Discovery or relays. Changes hot-apply.
- `remote.transport`：`ssh`（默认）或 `direct` （ws/wss）。对于`direct`，`remote.url`对于公共主机必须是`wss://`；仅环回、LAN、链路本地、`.local`、`.ts.net` 和 Tailscale CGNAT 主机接受明文 `ws://`。
- `remote.url`：远程客户端端点。在macOS SSH模式下，其环回端口独立于`gateway.port`选择本地隧道端口。
- `remote.remotePort`：远程 SSH 主机上的网关端口。 macOS隧道回落到`remote.url`中的端口，然后回落到`18789`；当隧道和目标端口不同时，请明确设置此项。
- `remote.tlsFingerprint`：远程 `wss://` 网关的预期 SHA-256 证书指纹。 macOS 应用程序将其应用于 operator/control 和同伴节点连接。如果没有明确的值，macOS 仅在正常系统信任成功后才记录首次使用的 PIN。
- `remote.sshHostKeyPolicy`：macOS SSH 隧道主机密钥策略。默认值 `strict` 要求密钥已受信任。`openssh` 是对受管别名使用有效 OpenSSH 配置的显式选择；使用前请检查匹配的用户级和系统级 SSH 设置。macOS 应用和 `configure-remote` 在更改目标时会将此策略重置为 `strict`，除非再次显式选择加入
- `gateway.remote.token`／`.password` 是远程客户端凭据字段。它们不会单独配置网关认证
- `gateway.push.apns.relay.baseUrl`：基本 HTTPS URL 用于中继支持的 iOS 构建到网关的发布注册后使用的外部 APNs 中继。公共应用商店构建使用托管的 OpenClaw 中继。自定义中继 URL 必须与故意单独的 iOS build/deployment 路径匹配，该路径的中继 URL 指向该中继。
- `gateway.push.apns.relay.timeoutMs`：网关向中继发送请求的超时时间，单位为毫秒。默认为 `10000`
- 中继支持的注册信息会委托给特定的网关身份。配对的 iOS 应用会获取 `gateway.identity.get`，在中继注册中包含该身份，并将注册范围的发送授权转发给网关。其他网关无法复用该存储的注册信息
- `OPENCLAW_APNS_RELAY_BASE_URL`／`OPENCLAW_APNS_RELAY_TIMEOUT_MS`：上述中继配置的临时环境变量覆盖项
- `OPENCLAW_APNS_RELAY_ALLOW_HTTP=true`：仅用于环回 HTTP 中继 URL 的开发逃生口。生产中继 URL 应保留在 HTTPS 上。
- `OPENCLAW_HANDSHAKE_TIMEOUT_MS`：内置预认证网关 WebSocket 握手超时的可选环境变量覆盖项
- `channels.<provider>.healthMonitor.enabled`：按频道选择退出健康监视器重启，同时保持全局监视器启用
- `channels.<provider>.accounts.<accountId>.healthMonitor.enabled`：多账户频道的按账户覆盖项。设置后，其优先级高于频道级覆盖项
- 仅当 `gateway.auth.*` 未设置时，本地网关调用路径才能使用 `gateway.remote.*` 作为后备。
- 如果通过 SecretRef 显式配置 `gateway.auth.token` / `gateway.auth.password` 并且未解析，则解析会因错误而停止，而不是回退到远程凭据。
- `trustedProxies`：终止 TLS 或注入转发客户端标头的反向代理 IP。仅列出您控制的代理。环回条目对于同一主机 proxy/local-detection 设置（例如 Tailscale Serve 或本地反向代理）仍然有效，但它们会使 **not** 使环回请求符合 `gateway.auth.mode: "trusted-proxy"` 的条件。
- `allowRealIpFallback`：当 `true` 时，如果 `X-Forwarded-For` 缺失，网关接受 `X-Real-IP`。默认`false`：忽略`X-Real-IP`。
- `gateway.nodes.pairing.autoApproveLocal`：静默批准来自受信任本地连接的配对、角色升级和范围升级（默认值：`true`）。范围升级还需要连接本身证明本地级凭据（身份验证模式 `none` 或共享 token/password）； Tailscale、可信代理和设备令牌连接将其配对范围保持为耐用的盖子。设置 `false` 以要求每个设备均获得明确批准；仅元数据重新连接刷新保持自动。
- `gateway.nodes.pairing.autoApproveCidrs`：可选的 CIDR/IP 白名单，用于自动批准没有请求范围的首次节点设备配对。未设置时将被禁用。这不会自动批准 operator/browser/Control UI/WebChat 配对，也不会自动批准角色、范围、元数据或公钥升级。
- `gateway.nodes.pairing.sshVerify`：SSH- 已验证首次节点设备配对的自动批准（默认：启用）。网关通过 SSH 返回到配对主机（BatchMode，严格主机密钥），并且仅在 `openclaw node identity` 设备密钥完全匹配时才批准。资格下限与`autoApproveCidrs`相同；检查仅限于 private/CGNAT 源地址，除非 `cidrs` 覆盖它们。将 `false` 设置为禁用，或将 `{ user, identity, timeoutMs, cidrs }` 设置为调谐。请参阅 [ 节点配对 ](/gateway/pairing#ssh-verified-device-auto-approval-default)。
- `gateway.nodes.commands.allow` / `gateway.nodes.commands.deny`：配对和平台白名单评估后声明的节点命令的全局 allow/deny 整形。 `commands.allow`为`camera.snap`、`camera.clip`、`codex.exec-server.stdio.v1`、`screen.record`、`health.summary`、`sms.search`、`sms.send`等分类命令的持久使能； `commands.deny` 会删除命令，即使平台默认或显式允许会包含该命令。 Codex 在配对设备或注册的云节点上远程执行还需要对每次执行服务器尝试进行单独的关键允许一次批准；持久的许可名单永远不会授予该批准。桌面共享 （`desktop.stream`）、计算机 Control 和移动 UI 控制改为依赖节点本地启用和配对。桌面共享开始在桌面节点上启用，并且仍然受到显式拒绝条目的影响。 iOS健康权限、Android SMS权限、网关命令授权是独立的。网关命令策略更改在默认重新加载模式下热应用到连接的节点，而无需授予额外的配对批准。当节点更改其声明的命令列表时，重新连接它并批准新的命令请求，以便网关存储加宽的表面。
- `gateway.tools.deny`：对 HTTP `POST /tools/invoke` 禁止的额外工具名称（扩展默认拒绝列表）
- `gateway.tools.allow`：从默认 HTTP 拒绝列表中移除工具名称，适用于 owner/admin 调用者。此项不会将带有身份的 `operator.write` 调用者升级为 owner/admin 权限；即使列入允许列表，`cron`、`gateway` 和 `nodes` 对非 owner 调用者仍不可用

</Accordion>

### <a id="disable-file-and-image-uploads"></a> 禁用文件和图像上传

将 `gateway.uploads.enabled` 设置为 `false` 以禁用客户端文件和图片上传：

```json5
{
  gateway: {
    uploads: { enabled: false },
  },
}
```

默认值为 `true`。更改热应用，无需重新启动网关。即使来自过时的浏览器或直接的 API 客户端，网关也会拒绝上传；隐藏 Control UI 控件不是强制边界。拒绝返回 `FORBIDDEN` 以及详细代码 `UPLOADS_DISABLED`（OpenAI- 兼容 HTTP API 返回状态 `403` 和错误代码 `UPLOADS_DISABLED`）。工具调用端点保留其现有的阻止工具信封以及相同的禁用上传消息。

该开关涵盖聊天和新会话附件、同伴附件、终端上传、内联 user/agent 头像、技能存档和文件夹上传以及工作板附件。携带新上传字节的直接节点和工具调用也会被拒绝；现有媒体传输仍然可用。在获取或解码之前，包含图像或文件内容部分（包括 URL- 支持的部分）的 OpenAI- 兼容请求将被拒绝。纯文本请求仍然有效。禁用的上传会被整体拒绝；它的附件不会被悄悄删除。已接受的写入完成稳定：例如，在交换机更改之前持续存在的化身仍会获得其匹配的代理配置更新。禁用上传不会撤消现有字节或将已完成的上传转变为拒绝。已接受的聊天、会话创建和出站消息请求的授权重试会重播其现有收据，而无需再次上传；新的幂等性密钥仍然需要启用上传。

下载、现有媒体、代理生成的 images/files、普通文本编辑、服务器本地内存迁移、通道入站媒体和内部工作人员文件传输仍然可用。此开关不是沙箱或数据丢失防护策略：它不会删除授权的 shell 访问、代理文件系统工具、配置管理或任意第三方插件功能。使用相应的工具、终端、渠道和插件策略。

### <a id="openai-compatible-endpoints"></a> OpenAI- 兼容端点

- 管理员 HTTP RPC：默认作为 `admin-http-rpc` 插件关闭。启用该插件以注册 `POST /api/v1/admin/rpc`。参见 [管理员 HTTP RPC](/plugins/admin-http-rpc)。
- Chat Completions：默认禁用。使用 `gateway.http.endpoints.chatCompletions.enabled: true` 启用。
- 响应API：`gateway.http.endpoints.responses.enabled`。
- 响应URL-输入强化：
  - `gateway.http.endpoints.responses.maxUrlParts`
  - `gateway.http.endpoints.responses.files.urlAllowlist`
  - `gateway.http.endpoints.responses.images.urlAllowlist` 空允许列表被视为未设置；使用 `gateway.http.endpoints.responses.files.allowUrl=false` and/or `gateway.http.endpoints.responses.images.allowUrl=false` 禁用 URL 获取。
- 可选的响应加固头：
  - `gateway.http.securityHeaders.strictTransportSecurity` 热适用于后续响应，包括健康检查。仅针对您控制的HTTPS 始发地设置；使用 `false` 或删除该值以停止发送标头。请参阅 [ 受信任代理 Auth](/gateway/trusted-proxy-auth#tls-termination-and-hsts)。

### <a id="multi-instance-isolation"></a> 多实例隔离

Run multiple gateways on one host with unique ports and state dirs. Keep base ports at least 120 apart for the normal derived-port ranges. Explicit sandbox/browser/CDP port overrides and high-base-port fallbacks can still overlap, so check those ports separately:

```bash
OPENCLAW_CONFIG_PATH=~/.openclaw/a.json \
OPENCLAW_STATE_DIR=~/.openclaw-a \
openclaw gateway --port 19001
```

便捷标志：`--dev`（使用 `~/.openclaw-dev` + 端口 `19001`）、`--profile <name>`（使用 `~/.openclaw-<name>`）。

请参阅 [ 多个 Gateways](/gateway/multiple-gateways)。

### `gateway.tls`

```json5
{
  gateway: {
    tls: {
      enabled: false,
      autoGenerate: false,
      certPath: "/etc/openclaw/tls/server.crt",
      keyPath: "/etc/openclaw/tls/server.key",
      caPath: "/etc/openclaw/tls/ca-bundle.crt",
    },
  },
}
```

- `enabled`：在网关监听器上启用 TLS 终止（HTTPS/WSS）（默认：`false`）。
- `autoGenerate`：默认为 `true`。仅当两个文件都丢失时（包括配置的路径），网关启动才会生成本地自签名 cert/key 对；仅供 local/dev 使用。现有的部分对保持不变，启动失败。生成的文件在不覆盖现有路径的情况下发布，并且当文件系统支持时同步其父目录；不支持的目录刷新会发出结构化的持久性降级警告。
- `certPath`：TLS 证书文件的文件系统路径。
- `keyPath`：TLS 私钥文件的文件系统路径；请限制其访问权限。
- `caPath`：可选的 CA 证书包路径，用于客户端验证或自定义信任链。

启用自动重新加载后，网关会在其接受的路径上监视证书、密钥和 CA 文件。替换其内容会更新所有网关 HTTPS 侦听器，而无需断开现有连接。首先验证完整的材料；丢失、不可读或不匹配的对会保留先前的证书服务并记录失败。续订永远不会生成丢失的文件。背景观察也遵循原子符号链接和投影目录替换。更改 TLS 配置或文件路径仍需要重新启动网关。

`gateway.reload.mode: "off"` 也暂停证书更新。重新启用重新加载会检查当前文件，包括暂停时进行的续订。发现和新的配对有效负载使用所提供的指纹。保存的远程证书引脚仍由操作员控制：在使用更新的证书重新连接之前更新它们。

`triage`、`gateway status` 和 `gateway probe` 等客户端命令仅读取公共证书以确定本地 TLS 引脚。他们从不生成或修复 TLS 文件，也不需要服务器私钥或 CA 捆绑包。如果没有 `certPath`，他们会检查 state 目录下的 `gateway/tls/gateway-cert.pem`。丢失或无法读取的证书不提供隐式密码；正常的连接信任检查仍然适用。启动网关生成缺失的对，或在连接之前提供配置的证书文件。

长期本地运行状况检查会记住其端点的上次验证证书，从而在替换文件不完整或重新加载暂停时保留运行状况检查。他们仅在验证连接后才采用替代品。新的检查或错过中间续订的检查无法信任不再位于配置文件中并且从未经过验证的服务证书。完成或重新启用续订，以便侦听器和配置的证书一致。

### `gateway.reload`

```json5
{
  gateway: {
    reload: {
      mode: "hybrid", // off | hybrid
    },
  },
}
```

- `mode`：控制配置编辑在运行时的应用方式。
  - `"off"`：忽略实时编辑；更改需要显式重启。
  - `"hybrid"`（默认）：在进程内应用可热更新的更改，然后在更改需要重启时执行重启。

此前的 `"restart"` 和 `"hot"` 值已弃用；[`openclaw doctor --fix`](/cli/doctor) 会将二者都映射为 `"hybrid"`。

重新加载防抖和运行中操作的延后处理不再可配置，并使用内置默认值运行。[`openclaw doctor --fix`](/cli/doctor) 会从旧配置文件中移除已弃用的 `debounceMs` 和 `deferralTimeoutMs` 键。

---

## `gateway.resources.profile`

```json5
{ gateway: { resources: { profile: "auto" } } }
```

- `auto` (default): choose `lean` when effective memory is **below 8 GiB**;
  exactly 8 GiB or more selects `standard`. Automatic selection is enabled by default
  and depends only on memory, not CPU count.
- `standard` or `lean`: explicitly override automatic selection.
- Memory is the smallest visible cgroup v2 `memory.max` across the process's cgroup
  and ancestors, bounded by total host RAM. Without a finite readable limit,
  total host RAM is used. Cgroup v1 limits are not detected and fall back to host RAM.
  `memory.high`, swap and current free memory do not select
  the profile. The Gateway reports the runtime's available parallelism as the CPU count.
  On Linux, Node.js can account for both CPU affinity and the cgroup CPU quota.
- Changing the setting requires a Gateway restart.

`standard` keeps the existing worker layout. `lean` runs the first worker of each core
kind (SQLite store per carrier class, session transcript, state reader and plugin model
catalog reader) as a logical endpoint inside one shared host worker. The endpoints load
their common code once but keep their own ports, queues and task state; extra workers of
the same kind, CPU-heavy kinds, external databases, Postgres-engine installs and plugins
such as Knowledge keep their own workers. Runtimes where closing a SQLite database is not
qualified to release its native resources (such as Bun on Windows) also keep dedicated
workers, because their cleanup relies on worker exit. A failed, cancelled or timed-out hosted task
replaces the whole shared host: every hosted endpoint's in-flight work fails with an
explicit error, and the next request starts a new host. Neither profile is a memory cap or
OOM guarantee. One-shot CLI commands outside the Gateway, such as `openclaw agent --local`,
always run every worker of these core kinds, not only the first, in the shared host, whatever
this setting is.

### Lean startup

Lean also lowers memory use while the Gateway starts:

- **Post-ready work waits for a quiet Gateway.** Standard starts post-ready maintenance
  500 ms after startup settles. That covers session reconcile, disk-budget and archive
  sweeps, worktree maintenance, the skills refresh, cron start, prewarming and the
  restart-sentinel wake. Lean first checks 2 seconds after startup settles. If requests
  are still running, such as a first agent turn, it checks again every second until
  they finish. After 60 seconds it starts the work anyway, so a busy Gateway can't
  postpone maintenance indefinitely. Requests never wait for this work.
- **Command children spawn directly.** Lean doesn't start the Linux spawn broker, the
  same as hosts with 1 GiB or less. Commands and SQLite readers spawn from the
  Gateway, trading some fork latency for the broker's memory. The plugin
  native-resource broker still starts when plugins first need it.

### Lean worker memory admission

In `lean`, the Gateway admits extra workers only while they fit a memory budget.
Lean trades latency for staying inside it; work waits rather than starting a worker
that would exceed the budget.

```json5
{ gateway: { resources: { profile: "lean", memoryBudgetMiB: 1024 } } }
```

| Limit source                  | Default budget   | Memory use compared with it                      |
| ----------------------------- | ---------------- | ------------------------------------------------ |
| cgroup v2 `memory.max`        | 85% of the limit | The limiting cgroup's working set                |
| Host RAM (no container limit) | 40% of host RAM  | The Gateway process RSS, not its child processes |
| `memoryBudgetMiB` set         | That many MiB    | As above, by limit source                        |

A container limit is usually sized for OpenClaw alone, so the budget keeps a 15%
margin. Without one, the Gateway shares the machine with everything else and keeps
to 40%. `memoryBudgetMiB` (positive integer, lean only, ignored by `standard`)
overrides both. The shares are provisional. Changing the budget requires a Gateway
restart.

- **Floors always run.** Each worker pool has a floor of one worker (two for
  shared-state reads, so a held settlement read cannot block a fresh one), plus a
  point-read lane once a pool uses point reads. Fixed direct workers (native lifecycle
  supervisor, state heartbeats, SQLite broker carriers, Knowledge registry and
  storage, PostgreSQL bridges, the shared core host) keep their normal counts. Floors
  are reserved and never refused, so admission cannot deadlock.
- **Growth waits.** A pool worker beyond its floor starts only if current memory use,
  plus reservations not yet running, plus that worker's estimated cost stays under the
  budget. Otherwise the task waits in the same pool queue for an existing worker. It
  is never dropped; existing deadlines and cancellation still apply.
- **Nested pools** created inside worker threads stay at their floor in lean.
- **Measurement.** Inside a cgroup v2 limit, memory use is the limiting cgroup's
  `memory.current` minus `inactive_file`. Active file cache still counts, so this can
  overstate process memory. Without a cgroup limit, it is the Gateway process RSS,
  which includes its worker threads but not subprocesses. Either is read at each
  admission decision, not continuously.
- **Estimates** are per worker kind heap measurements, not marginal RSS.
- **Not covered:** memory already admitted (including floors, the main thread and
  growth inside running workers), subprocesses, and plugin workers created directly
  rather than through a worker pool. These are measured once running but not refused.

The floor estimate is the memory measured when the lean budget starts (the main
thread and any workers already running) plus every floor's estimate. The Gateway logs
a warning once if that estimate exceeds the budget, and once if measured memory
exceeds the budget while only floor workers run. In either case, mandatory workers
still run and no growth is admitted.

`openclaw status` (also `--json` and `--all`) and the `diagnostics.lanes` Gateway RPC
report the active profile, selection reason, effective memory limit/source and CPU
count. Their live census reports direct worker kind, count, retained idle floor,
normal cap, point-read cap, idle policy and sampled heap usage. Floors are retained
after first use, not eager startup counts. A zero idle timeout means until-close;
warm-worker grace can extend configured timeouts. Workers remain counted until
native exit, including pending retirement.

Heap samples reuse the existing diagnostic sampler; unavailable or partial samples
are labeled rather than reported as zero. Workers outside task pools have unknown
policy fields. The census covers directly registered workers, not subprocesses or
nested workers; it is not a process RSS breakdown. In lean, the shared host is one
worker whose row also reports its live hosted endpoints. Offline status does not substitute
the CLI's own resource profile for the Gateway's.

In `lean`, status and `diagnostics.lanes` also report `memoryBudget`: the budget, its
basis (`cgroup-85`, `host-40` or `configured`), the limit and its source, last measured use, the startup baseline and estimated floor bytes, reservations not yet running, growth
admissions and refusals, and waits (count, currently waiting, total and longest
wait), in total and per worker kind.
