---
summary: "将 MCP 服务器从 Control UI、CLI 或配置连接到 OpenClaw"
title: "连接 MCP 服务器"
read_when:
  - "为 OpenClaw 代理添加 MCP 服务器"
  - "在设置和 `openclaw mcp` 之间进行选择"
  - "排查 MCP 传输、OAuth 或工具发现问题"
---

模型上下文协议（MCP）是一种让智能体借用其他程序工具的方式：MCP 服务器会公开工具、资源和提示，OpenClaw 连接到它后，即可将这些工具提供给你的智能体。服务器定义位于配置中的 `mcp.servers` 下，而它们公开的工具会遵循与其他所有内容相同的工具配置文件和工具策略控制——连接服务器不会绕过你的策略。

When a server publishes usage instructions during initialization, the embedded
agent receives them alongside its available tools. Direct tools include the
guidance in the system prompt; tools deferred behind Tool Search or Code Mode
provide it through discovery. If discovery shows an `instructionsHint`, load
the server guidance with `tool_describe` or the Code Mode handle's `describe()`
before calling the tool. To bound embedded prompt cost, OpenClaw keeps at most
the first 2,000 characters per server, followed by a truncation marker when needed.
The system prompt, Tool Search, and Code Mode share that capped text. Native
Claude CLI loopback connections continue to receive the complete server guidance.

<Note>
本指南介绍的是将第三方 MCP 服务器连接**到 OpenClaw**。反过来，如果要将 OpenClaw 频道中的对话公开给另一个 MCP 客户端，请使用 [`openclaw mcp serve`](/cli/mcp#openclaw-as-an-mcp-server)。
</Note>

## <a id="add-a-server-from-settings"></a> 从设置中添加服务器

1. 打开Control UI并进入**设置→MCP**。
2. 在 **已配置的服务器** 下，选择 **添加服务器**。
3. 为其指定一个唯一名称，并选择传输方式：**可流式传输的 HTTP**、**SSE** 或 **Stdio**。
4. 对于 HTTP 传输方式，输入服务器的 `http://` 或 `https://` URL。对于 stdio，输入命令及其参数。
5. 选择 **添加服务器**。

这会通过 Gateway 写入新的 `mcp.servers` 条目。对于超出基本配置的内容——请求头、环境值、OAuth 元数据、TLS 设置、超时、并行工具调用提示、工具过滤器——请使用页面下方的作用域配置编辑器。服务器行还允许你启用、禁用或移除定义。

服务器保存后，请验证它确实能够响应：

```bash
openclaw mcp doctor <name> --probe
```

保存定义并不能证明可达性——检查可以证明这一点。启用网关热重载后，更改或删除的服务器将立即退出，下一回合的发现将使用新定义。未更改的服务器保留其连接和缓存的工具，包括已经正在进行的运行。请求者登录工具在运行时替换后刷新下一条消息。

For a server configuration and authentication scope already listed in this Gateway,
a new session uses the last successfully listed catalog while its own connection
refreshes in the background. Later turns receive the refreshed catalog. Only
first-time discovery waits for listing, with the existing 10-second default
catalog deadline (or the server’s explicit request timeout). If it fails, the
turn receives a server-unavailable notice with a recovery step, and the tool
inventory shows the diagnostic. Catalogs are bounded in memory and survive reload
for unchanged server identities; Gateway restart clears them. They never grant execution access.

如果连接的服务器退出或其连接必须更换，OpenClaw 会将其最后成功列出的工具和实用程序保留在会话的面向模型的目录中，同时恢复在后台运行。连接诊断和工具调用错误仍然报告不可用；保留的模式不授予执行访问权限。成功的列表会替换目录，包括服务器删除的工具。显式配置更改、删除和插件重新加载会立即停用更改后的运行时；未更改的服务器保留其目录。

对于旧版 SSE 服务器，重新连接到同一会话端点会保留会话。如果服务器宣布新端点，OpenClaw 会在发送进一步的工具调用之前重新连接并初始化新会话。

If a Streamable HTTP server does not confirm its session DELETE, OpenClaw logs a
warning and continues local cleanup. Once the local transport and client close,
the next turn can replace the runtime. Failed local cleanup still blocks
replacement. The remote server may retain the abandoned session until it expires it.

When OpenClaw's built-in MCP client cannot start a server, it retries with exponential backoff: 30 seconds, doubling up to 10 minutes. The runtime that encountered the first failure can retry once on its normal five-second catalog schedule, using a fresh connection after retiring the failed one. A server configuration and requester without a retained successful catalog still waits for bounded initialization and catalog listing. After a startup failure, turns never wait for retries: recovery runs in the background, and recovered tools become available at the next turn boundary. If that recovery attempt also fails, the same exponential backoff applies to it. Failure state survives ordinary session cleanup and is scoped to the server configuration and requester. The effective tool inventory keeps one unavailable notice per server while the failure persists, with that runtime's next retry time and a reachability check as the next step; recovery removes the notice without adding chat or transcript messages. Each failed retry logs once; skipped runs do not repeat the warning. A successful connection, config publication, or explicit MCP reload clears the backoff. Reload the process that owns the connection; a CLI reload does not reset a separate Gateway.

Native OAuth authorization failures wait for a credential change instead of a
timer. The Gateway remembers the failure across sessions, logs it once, and hides
that server's tools while retaining the sign-in guidance in its catalog diagnostic.
Signing in, updating that credential, changing the server configuration, or
explicitly reloading MCP allows discovery again. Other users' credential changes
do not clear the failure. Inspect `openclaw mcp status --verbose` or
`openclaw mcp doctor <name>` for authorization status and sign-in instructions.

## <a id="add-a-server-from-the-composer"></a> 从编写器添加服务器

In a Control UI chat, select **+** → **Plugins** → **Add MCP server…**. The dialog uses the same server fields as Settings and requires administrator access.

选择 **This session** 进行仅会话启用，或选择 **Everywhere** 进行全局启用。任一范围都保存全局服务器定义；会话策略是每个会话层。有关完整范围和工具访问行为，请参阅 [Composer 功能菜单](/web/control-ui/chat#composer-capability-menu)。

From an active conversation, open **+ → Plugins → Tool access** to inspect
or deny individual tools for that session. The view follows the session's
actual runtime owner: built-in OpenClaw sessions read the in-process MCP
catalog, while native agent harnesses can contribute their thread-owned
catalog. Session server and tool denials are enforced by either runtime before
the next turn starts.

## <a id="add-a-server-from-the-cli"></a> 从 CLI 添加服务器

本地 stdio 服务器：

```bash
openclaw mcp add local-tools \
  --command node \
  --arg ./dist/mcp-server.js \
  --cwd /srv/openclaw-tools
openclaw mcp doctor local-tools --probe
```

远程 Streamable HTTP 服务器，仅公开其中一部分工具：

```bash
openclaw mcp add docs \
  --url https://mcp.example.com/mcp \
  --transport streamable-http \
  --include 'search,read_*'
openclaw mcp doctor docs --probe
```

Useful companions: `openclaw mcp status --verbose` for a config-only summary, `openclaw mcp probe <name>` for live capabilities, and `openclaw mcp login <name>` when an HTTP server uses OAuth. Login works while the Gateway runs. You can also ask the agent to connect in a direct chat; it returns a sign-in link in the same turn. After approval, send another message to use the server. The [MCP CLI reference](/cli/mcp) documents every command, flag, and output shape, plus the separate `mcp serve` bridge.

## <a id="configure-a-server-directly"></a> 直接配置服务器

同一个 `docs` 服务器，直接写入配置：

```json5
{
  mcp: {
    servers: {
      docs: {
        url: "https://mcp.example.com/mcp",
        transport: "streamable-http",
        enabled: true,
        connectionTimeoutMs: 5000,
        requestTimeoutMs: 20000,
        toolFilter: {
          include: ["search", "read_*"],
        },
      },
    },
  },
}
```

An enabled server needs either a command (stdio) or a URL (SSE or Streamable HTTP). Config validation rejects definitions containing both, and writes reject new or edited mixed definitions. Existing mixed definitions keep their prior runtime behavior with a warning so upgrades can start. Doctor can normalize aliases but leaves the transport choice and authentication settings unchanged. For HTTP, remove the command, arguments, environment, and working directory; for stdio, remove the URL and HTTP transport, headers, OAuth, and TLS options. Updates can still record their channel before this explicit repair. The exact server name `__proto__` is reserved; choose a different name. Setting `enabled: false` keeps the definition around without connecting it. Keep credentials out of config literals — store sensitive headers and environment values through the supported secret mechanisms.

Local `claude-cli` turns receive configured server tools through the Gateway's
MCP bridge as `<server>__<tool>`, including when `tools.exec.host` is `"node"`.
The Gateway owns the server connections, so Claude does not start duplicate
stdio servers. Node execution does not change that mode's native Bash or user
settings. See [CLI backend MCP overlays](/gateway/cli-backends#bundle-mcp-overlays).

## <a id="interactive-apps-and-plugin-extensions"></a> 交互式应用程序和插件扩展

MCP 服务器还可以提供沙盒交互式视图。启用选择加入的 [MCP 应用程序主机](/cli/mcp/apps) 以使用这些视图和支持的 [ 插件扩展](/cli/mcp/apps#plugin-extensions)，包括应用程序入口点、设置、编写器资源和工作区文件查看器。连接服务器不会自动启用其 UI 代码或绕过会话工具权限。

## <a id="approvals"></a> 审批

Codex MCP工具审批遵循会话权限姿势：默认全权限姿势不提示，而更严格模式检查工具没有安全注释（`workspace`可以使用自动审核；`guarded`和`read-only`可以提示操作员）。

当提供持久持久性时，**Allow Always** 会为确切配置的服务器和工具保存每个代理的授权，即使其参数发生变化也是如此。这适用于网关托管的 Codex，当 OpenClaw 可以明确地将批准与网关拥有的实时工具调用相匹配时；缺失或不明确的匹配保留 Codex 的 native/session 行为。 Codex 应用程序、本机插件服务器和计算机使用服务器不包括在内。授予在重新启动后存活并在下一个线程配置和钩子注册时应用，例如新会话或重新启动；当前会话使用 Codex 记住的决策。

覆盖服务器`openclaw mcp configure <server> --approval approve|prompt|auto`；显式模式优先于基于姿势的默认模式。存储的补助金仅适用于`auto`或未指定的服务器模式；明确的`prompt`一直问。通过以下方式检查或撤销补助金[MCP工具补助金](/tools/exec-approvals#mcp-tool-grants)。看[法典工具批准](/cli/mcp#codex-tool-approvals)欲了解详情和[本地批准Slack](/channels/slack/rich-messages#native-approvals-in-slack)为了Slack按钮交付。

## <a id="troubleshooting"></a> 故障排查

### A tool returns an error

When an MCP tool returns `isError: true`, OpenClaw passes its error content to
the agent so it can follow the server's recovery guidance. The tool's
`outputSchema` validates successful structured results only; structured error
details do not need to match that schema.

### JSON Schema validation

MCP schemas use draft-07 unless they declare draft-2020-12. Draft-07 checks known
formats such as `email`; draft-2020-12 treats formats as annotations. Schema URLs
identify resources; validation does not fetch them from the network. Local
references and resources already registered by the same MCP client are supported.

Node, Bun, and JIT standalone hosts retain compiled validators. AOT standalone
hosts evaluate cached schemas without generating JavaScript. In AOT hosts,
`__proto__`, `constructor`, and `prototype` must be actual input properties when
a schema requires them; inherited JavaScript prototype members do not satisfy
those requirements.

### <a id="the-server-appears-in-settings-but-exposes-no-tools"></a> 服务器出现在设置中，但未提供任何工具

运行 `openclaw mcp doctor <name> --probe`。Doctor 会先验证已保存的定义，然后建立实时连接，并报告服务器公布的工具及其他功能。如果连接成功但缺少预期工具，请检查 `toolFilter.include` 和 `toolFilter.exclude`。

### <a id="a-stdio-server-does-not-start"></a> stdio 服务器无法启动

确认 `command` 能够在 Gateway 进程环境中解析，并且 `cwd` 存在。参数应放在 `args` 中，显式指定 `transport: "stdio"` 时必须提供非空的 command。

For servers launched by OpenClaw's built-in MCP client, debug logs report stderr activity once per connection as `bundle-mcp:<name>: stderr output omitted`. Server output is not copied into ordinary logs because it can contain message text or tool content. Stderr is still drained through shutdown. Startup and connection failures retain their normal diagnostics. Explicit SDK stderr collectors and their returned failure tails are unchanged.

### <a id="an-http-server-needs-authorization"></a> HTTP 服务器需要授权

如果 Streamable HTTP 服务器拒绝使用 HTTP 401 进行初始化，则其启动日志和目录诊断报告 `authentication refused (401)` 以及配置的服务器名称。检查 `mcp.servers` 下该条目的凭据，或者如果使用 OAuth 则重新登录。响应正文和标头值保持编辑状态；诊断不会公开服务器的原始错误消息。

设置 `auth: "oauth"` 以及任何所需的 `oauth` 元数据。在 **设置 → MCP** 中，管理员可以为使用共享本机 OAuth 凭证的已启用 HTTP 服务器选择 **登录**。在浏览器中批准访问，然后返回“设置”。如果浏览器阻止新选项卡，请使用对话框中的登录链接。

Agents sharing a native OAuth credential can reuse a fresh stored access token concurrently. Token refreshes, authorization challenges, sign-in, and sign-out still use the credential's exclusive flow lease. An expired or rejected token may wait for another refresh; the existing lease wait limit still applies.

**Authentication saved** means credentials were saved on the Gateway selected when sign-in started. It does not prove the server is reachable or its tools work; run a check or use the server next. Changing the selected Gateway or agent closes the dialog. A Gateway restart ends an unfinished browser sign-in, but does not remove saved credentials.

浏览器登录需要在网关自己的 HTTPS 地址（包括运营商管理的反向代理或 Tailscale 服务路由）、其本地环回地址或其发布的 Tailscale 地址上进行设置。单独托管的 UI 无法接收网关的回调。较旧的网关和不受支持的地址保留终端指令。具有现有身份验证配置文件映射或每个请求者身份的服务器将使用该帐户的登录路径；设置不会为他们创建第二个凭据。

未完成的 CLI 尝试可能会留下 CLI 回调的客户端注册。当未保存凭据时，浏览器登录会自动注册自己的回调。与保存的凭据关联的注册将被保留，因此刷新令牌仍然可用。

You can also sign in from the terminal of the installation that owns the server. The running Gateway owns the shared sign-in; no stop or restart is needed:

```bash
openclaw mcp login <name>
```

Follow the printed authorization URL. With a running Gateway, the provider redirects to `<gateway.publicOrigin>/oauth/mcp/callback`, or the Gateway's own loopback address without a public origin. If a browser on another device cannot load that address, paste the complete failed redirect URL into the direct chat that started sign-in, or run `openclaw mcp login <name> --callback-url '<url>'`. Keep `state` and any `iss` value intact.

Online CLI login supports both configured and plugin-declared shared OAuth servers. With the Gateway stopped, the CLI keeps its local loopback flow for `mcp.servers` entries; use its printed `--code` instructions if that callback cannot reach the terminal.

To sign out of a plugin-declared server, open the plugin's page and select **Accounts** → **Sign out**. OpenClaw removes the saved credentials on the Gateway; the plugin's tools need a new sign-in before their next call. Uninstalling the plugin also removes the saved sign-ins for its servers, so a reinstall starts signed out. A server under `mcp.servers` with the same name and URL keeps its credentials.

### A stdio server needs a new sign-in

A server that manages its own credentials, such as a local stdio server, can ask for a new sign-in through MCP URL-mode elicitation. OpenClaw declares URL mode on every connection. When a tool call sends a URL request, or fails with a URL elicitation error (`-32042`), the owner sees a sign-in button for that address in a direct chat: **Sign in** on a card below the reply in the Control UI, with the destination domain shown on the card, or a `Connect <server>` button on the reply in other channels. OpenClaw never opens the address itself, and the address stays out of the model's text. The request is answered `cancel` at once because the button arrives with the reply. After signing in, ask again. Group chats, other senders, and turns that have handled untrusted content get no link. Form-mode requests still need the [MCP Apps host](/cli/mcp/apps).

### <a id="changes-do-not-reach-an-active-agent"></a> 更改未传达到活动代理

`openclaw mcp reload` 会刷新当前 CLI 进程拥有的运行时。运行在其他位置的 Gateway 或代理需要单独执行重新加载、发布配置或重启。

## <a id="related"></a> 相关内容

- [控制 UI](/web/control-ui/chat#composer-capability-menu)
- [MCP CLI 参考](/cli/mcp)
- [管理插件](/plugins/manage-plugins)
- [工具策略](/tools)
