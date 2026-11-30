---
summary: "`openclaw gateway` 运行选项、启动行为以及显示配置的令牌"
read_when:
  - "从 CLI 运行网关（开发或服务器）"
  - "调试网关身份验证、绑定模式和连接性"
  - "读取网关主机上配置的共享令牌"
title: "运行网关"
sidebarTitle: "跑步"
---

启动网关进程并读取其配置的令牌。 [`openclaw gateway`](/cli/gateway) 参考的一部分。

## <a id="run-the-gateway"></a> 运行 Gateway

```bash
openclaw gateway
openclaw gateway run   # equivalent, explicit form
```

<AccordionGroup>
  <Accordion id="startup-behavior" title="启动行为">
    - 意外启动失败会打印经过编辑的 `[openclaw] Reason:`，无需调试模式，包括在托管服务日志中。使用 `--debug` 或 `OPENCLAW_DEBUG=1` 包含堆栈跟踪。
    - Agent 请求等待当前启动模型运行时发布，包括当启动仍在准备身份验证时配置刷新替换初始发布。
    - Deferred agent database preparation retries publication after an overlapping config or secrets refresh or a transient schema-admission change before admitting sessions, up to four attempts. Opening and migration separately retry classified SQLite lock failures with bounded backoff and fresh deletion and file-identity checks. Exhausted locks retain a degraded refusal with guidance to close competing processes and restart; genuine database failures remain terminal. Publication retries do not repeat opening or migration.
    - Worker placement recovery waits through transient SQLite lock contention with up to five attempts and capped backoff (about 37 seconds including SQLite's busy waits). If the lock persists, startup fails with guidance to run `openclaw doctor` or `openclaw gateway status --deep`. Other recovery errors fail immediately.
    - 除非在 `~/.openclaw/openclaw.json` 中设置了 `gateway.mode=local`，否则拒绝启动。使用 `--allow-unconfigured` 进行 ad-hoc/dev 运行；它绕过防护，无需编写或修复配置。
    - Startup 自动将基于规则的、无提示的旧密钥迁移应用于符合条件的无效单文件配置，包括在非交互式服务运行中。它仅在完全验证（包括插件）之后才写入，并将先前的配置保留在 `.bak` 环中。使用 `$include` 的配置、Nix 管理的配置以及由较新版本编写的配置均被排除。请参阅 [ 旧版配置密钥迁移](/gateway/doctor#detailed-behavior-and-rationale)。
    - 如果自动迁移无法使配置生效，交互式终端可以提议运行`openclaw doctor --fix`并在同意后重试启动一次。非交互式运行改为打印命令。如果修复后的配置仍然无效，启动仍会停止。
    - 配置读取失败，包括 SQLite 检查期间存储不可用，停止启动并退出代码 `1`，以便服务监管可以重试。它们不会触发配置修复。无效配置和所需的离线迁移保留退出代码 `78`，这可以防止 systemd 重启循环；在重新启动之前解决报告的问题。
    - Startup hardens user-owned shared-state database files to mode `0600` before opening SQLite. A database that remains read-only, full, or I/O-failing is reported as a storage failure with its path and recovery guidance. Fix ownership and permissions for the reported path, remount a read-only volume writable, or free disk space as directed. These failures keep exit code `1` and do not trigger another-Gateway contention waits or port diagnostics.
    - 在读取其共享状态快照之前，启动会等待最多五分钟，以便另一个 OpenClaw 进程中的临时架构所有者完成。显式脱机维护仍然会阻止访问，并且耗尽争用仍然是读取失败，退出代码为 `1`。
    - Startup 不会加载插件 Doctor 模块，只是为了收集有效配置的建议修复规则。无效配置仍然包含插件修复指导；即使配置有效，`openclaw doctor` 也会检查修复规则。
    - Config 恢复、共享状态准备情况和挂起的插件迁移读取共享当前准入快照。注册表刷新会重新检查准入，同时保留迁移和插件生命周期租约，然后验证持久替换。修复仍会比较写入前的当前状态。这不会更改更新迁移或存储的数据。
    - `openclaw onboard --mode local` 和 `openclaw setup` 写入 `gateway.mode=local`。如果配置文件存在但缺少 `gateway.mode`，则会被视为 damaged/clobbered 配置，并且网关拒绝为您猜测 `local` — 重新运行载入、手动设置密钥或传递 `--allow-unconfigured`。
    - 未经认证而绑定到 loopback 之外的地址会被阻止。
    - `--bind` 值 `lan`、`tailnet` 和 `custom` 通过 IPv4-only 路径进行解析； IPv6-仅自带主机设置需要在网关前面有 IPv4 sidecar 或代理。
    - `SIGUSR2` triggers an in-process restart when authorized. `commands.restart` (default: enabled) gates externally-sent `SIGUSR2`; set it to `false` to block manual OS-signal restarts. The agent-facing `gateway` tool exposes owner-requested `restart`, `update.run`, and `update.cleanup`; cleanup keeps the Gateway serving. External-chat restarts and updates also honor `commands.restart`. These runtime-owned actions preserve owner/operator authorization and explicit tool restrictions. Other delegated setup changes follow effective permissions. See [Delegated setup and repair](/gateway/permission-modes#delegated-setup-and-repair).
    - `SIGUSR1` 是为 Node 的检查器保留的，因此附加调试器不会重新启动网关。优先选择 `openclaw gateway restart` 进行重启；更新手动重启脚本以发送 `SIGUSR2`。
    - `SIGINT`/`SIGTERM` 会停止进程，但不会恢复自定义终端状态——如果你把 CLI 包装在 TUI 或原始模式输入中，请在退出前自行恢复终端。
    - A foreground Gateway does not follow the lifetime of the process that started it. OpenClaw's own launchers, such as Node runtime recovery, forward stop signals and stop their Gateway when they exit. A shell or wrapper script that does not forward signals leaves the Gateway serving after the wrapper is killed. Signal the Gateway process itself (process title `openclaw-gateway`), or forward signals from the wrapper (for example `exec openclaw gateway run`).

  </Accordion>
</AccordionGroup>

### <a id="options"></a> 选项

<a id="param-port"></a>

<ParamField path="--port <port>" type="number">
  WebSocket 端口（默认来自 config/env；通常为 `18789`）。
</ParamField>
<a id="param-bind"></a>

<ParamField path="--bind <mode>" type="string">
  绑定模式：`loopback`（默认）、`lan`、`tailnet`、`auto`、`custom`。
</ParamField>
<a id="param-token"></a>

<ParamField path="--token <token>" type="string">
  `connect.params.auth.token` 的共享令牌。若已设置，默认为 `OPENCLAW_GATEWAY_TOKEN`。
</ParamField>
<a id="param-auth"></a>

<ParamField path="--auth <mode>" type="string">
  认证模式：`none`、`token`、`password`、`trusted-proxy`。
</ParamField>
<a id="param-password"></a>

<ParamField path="--password <password>" type="string">
  `--auth password` 的密码。
</ParamField>
<ParamField path="--password-file <path>" type="string">
  从文件中读取 Gateway 密码。
</ParamField>
<a id="param-tailscale"></a>

<ParamField path="--tailscale <mode>" type="string">
  Tailscale 暴露方式：`off`、`serve`、`funnel`。
</ParamField>
<a id="param-allow-unconfigured"></a>

<ParamField path="--allow-unconfigured" type="boolean">
  开始时不强制执行 `gateway.mode=local`。 Ad-hoc/dev 仅引导程序；不保留或修复配置。
</ParamField>
<a id="param-dev"></a>

<ParamField path="--dev" type="boolean">
  如果缺失，则创建开发配置和工作区（跳过 `BOOTSTRAP.md`）。
</ParamField>
<a id="param-ambient-channels"></a>

<ParamField path="--ambient-channels" type="boolean">
  允许网关为此过程从周围环境变量自动配置通道，包括配置重新加载。默认情况下，前台、开发和服务网关需要显式 `channels.<id>` 配置，例如 `channels.discord.enabled=true`。配置的通道仍然可以从环境变量中读取凭据。对于托管服务，添加通道配置块；服务安装不会保留此标志。
</ParamField>
<a id="param-dev-ambient-channels"></a>

<ParamField path="--dev-ambient-channels" type="boolean">
  已弃用 `--ambient-channels` 的别名。
</ParamField>
<a id="param-reset"></a>

<ParamField path="--reset" type="boolean">
  重置开发配置、凭据、会话和工作区。需要 `--dev`。
</ParamField>
<a id="param-force"></a>

<ParamField path="--force" type="boolean">
  在启动前终止目标端口上任何已存在的监听。在非交互式 shell 中，这会拒绝终止已验证的 Gateway 监听；请改用 `--dev` 或使用空闲端口的隔离 `--profile`。
</ParamField>
<a id="param-verbose"></a>

<ParamField path="--verbose" type="boolean">
  详细记录到 stdout/stderr.
</ParamField>
<a id="param-cli-backend-logs"></a>

<ParamField path="--cli-backend-logs" type="boolean">
  仅在控制台显示 CLI 后端日志（同时也会启用 stdout/stderr）。
</ParamField>
<a id="param-ws-log"></a>

<ParamField path="--ws-log <style>" type="string" default="auto">
  WebSocket 日志样式：`auto`、`full`、`compact`。
</ParamField>
<a id="param-compact"></a>

<ParamField path="--compact" type="boolean">
  `--ws-log compact` 的别名。
</ParamField>
<a id="param-raw-stream"></a>

<ParamField path="--raw-stream" type="boolean">
  将原始模型流事件记录为 JSONL。
</ParamField>
<ParamField path="--raw-stream-path <path>" type="string">
  原始流 JSONL 路径。
</ParamField>

`--claude-cli-logs` 是 `--cli-backend-logs` 的已弃用别名。

对于 `--bind custom`，将 `gateway.customBindHost` 设置为 IPv4 地址。对于同一主机客户端，除 `127.0.0.1` 或 `0.0.0.0` 之外的任何地址也需要在同一端口上使用 `127.0.0.1`；如果任一侦听器无法绑定，则启动失败。通配符 `0.0.0.0` 不添加单独的必需别名。 IPv6- 仅自带主机设置需要在网关前面有 IPv4 sidecar 或代理。

## <a id="reveal-the-configured-token"></a> 显示已配置的令牌

当客户端需要已配置的共享令牌时，在 Gateway 主机上运行：

```bash
openclaw gateway auth-token --show
```

该命令会解析 `gateway.auth.token`、`OPENCLAW_GATEWAY_TOKEN` 和已配置的 SecretRefs，然后仅输出令牌。它要求使用交互式终端，并拒绝重定向或管道输出，以避免凭据无意中进入命令日志。请将终端输出视为机密信息。

If no persistent token is configured, run `openclaw doctor --generate-gateway-token`, restart the Gateway, and then rerun the command. On Windows PowerShell, a Restricted execution policy blocks npm's `openclaw.ps1` shim before Doctor starts; use [npm's `openclaw.cmd`](/platforms/windows#powershell-execution-policy) instead of changing the execution policy. Generic `openclaw config get` output remains redacted, including `--json`.

<a id="recover-an-unverifiable-state-lock" />

## Wait for a previous container

A replacement Gateway waits for the previous Gateway to stop or for its
heartbeat to go stale. Stop the previous container through its service manager
if it is still running; do not remove the state lock. See [Container restarts
and replacements](/gateway/gateway-lock#container-restarts-and-replacements).
