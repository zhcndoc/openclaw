---
summary: "使用 Nix 声明式安装 OpenClaw"
read_when:
  - "你希望安装过程可复现、可回滚"
  - "你已经在使用 Nix/NixOS/Home Manager"
  - "你希望所有内容都被固定版本并以声明式方式管理"
title: "尼克斯"
---

使用 **[nix-openclaw](https://github.com/openclaw/nix-openclaw)** 声明式安装 OpenClaw，这是官方提供、开箱即用的 Home Manager 模块。

<Info>
[nix-openclaw](https://github.com/openclaw/nix-openclaw) 仓库是 Nix 安装的唯一事实来源。本页仅作快速概览。
</Info>

## <a id="what-you-get"></a> 你将获得什么

- Gateway + macOS 应用 + 工具（whisper、spotify、cameras），全部固定版本
- Launchd 服务在重新启动后仍然存在
- 具备声明式配置的插件系统
- 即时回滚：`home-manager switch --rollback`

## <a id="quick-start"></a> 快速开始

<Steps>
  <Step id="install-determinate-nix" title="安装确定的 Nix">
    如果尚未安装 Nix，请按照 [Determinate Nix installer](https://github.com/DeterminateSystems/nix-installer) 的说明进行操作。
  </Step>
  <Step id="create-a-local-flake" title="创建本地薄片">
    使用 nix-openclaw 仓库中的 agent-first 模板：
    ```bash
    mkdir -p ~/code/openclaw-local
    git clone https://github.com/openclaw/nix-openclaw.git /tmp/nix-openclaw
    cp /tmp/nix-openclaw/templates/agent-first/flake.nix ~/code/openclaw-local/flake.nix
    ```
  </Step>
  <Step id="configure-secrets" title="配置机密">
    配置你的消息机器人令牌和模型提供商 API 密钥。放在 `~/.secrets/` 下的普通文件也可以正常使用。
  </Step>
  <Step id="fill-in-template-placeholders-and-switch" title="填写模板占位符并切换">
    ```bash
    home-manager switch
    ```
  </Step>
  <Step id="verify" title="验证">
    确认 launchd 服务正在运行，并且你的机器人可以响应消息。
  </Step>
</Steps>

有关完整的模块选项和示例，请参阅 [nix-openclaw README](https://github.com/openclaw/nix-openclaw)。

## <a id="nix-mode-runtime-behavior"></a> Nix 模式运行时行为

当设置 `OPENCLAW_NIX_MODE=1` 时（使用 nix-openclaw 自动），OpenClaw 使用 Nix 管理的安装模式。其他Nix软件包可以设置相同的模式； nix-openclaw 是第一方参考。

对于没有 Nix 的外部管理配置，请使用 [`OPENCLAW_CONFIG_READONLY=1`](/cli/config#externally-managed-config)。它对通用消息传递应用相同的不可变配置强制，而不启用 Nix 特定的行为。现有的 `OPENCLAW_NIX_MODE=1` 安装无需更改。

你也可以手动设置：

```bash
export OPENCLAW_NIX_MODE=1
```

在 macOS 上，GUI 应用不会继承 shell 环境变量。请改用 `defaults` 启用 Nix 模式：

```bash
defaults write ai.openclaw.mac openclaw.nixMode -bool true
```

### <a id="what-changes-in-nix-mode"></a> Nix 模式下会有什么变化

- 自动安装和自我修改流程将被禁用。
- `openclaw.json` 会被视为不可变。启动时派生的默认值仅保留在运行时，而配置写入器（setup、onboarding、会修改配置的 `openclaw update`、插件 install/update/uninstall/enable、`doctor --fix`、`doctor --generate-gateway-token`、`openclaw config set`）会拒绝编辑该文件。
- 请直接修改 Nix 源。对于 nix-openclaw，请使用以 agent 为先的 [Quick Start](https://github.com/openclaw/nix-openclaw#quick-start)，并将配置放在 `programs.openclaw.config` 或 `instances.<name>.config` 下。
- 缺失依赖会显示 Nix 特定的修复提示。
- UI 会显示只读的 Nix 模式横幅。

### Telemetry

First-party `nix-openclaw` sets `OPENCLAW_NIX_MODE=1`, which suppresses daily
update checks, feature statistics, installation counts, and update outcomes. If
your Nix package does not enable Nix mode, set `update.checkOnStart = false` in
your declarative OpenClaw config or `OPENCLAW_NO_AUTO_UPDATE=1` in the service
environment to stop the same requests.

ClawHub reporting is separate. For `nix-openclaw`, set
`programs.openclaw.environment.CLAWHUB_DISABLE_TELEMETRY = "1";` in Home Manager
and apply it with `home-manager switch`. Set `CLAWHUB_DISABLE_TELEMETRY=1` in the
environment of any standalone CLI you use with ClawHub, too. See
[Telemetry controls](/gateway/telemetry#telemetry-controls) for what each switch disables.

### <a id="config-and-state-paths"></a> 配置和状态路径

OpenClaw 会从 `OPENCLAW_CONFIG_PATH` 读取 JSON5 配置，并将可变数据存储在 `OPENCLAW_STATE_DIR` 中。在 Nix 下，请显式将它们设置为由 Nix 管理的位置，以便运行时状态和配置都不进入不可变 store。

| 变量               | 默认值                                 |
| ---------------------- | --------------------------------------- |
| `OPENCLAW_HOME`        | `HOME` / `USERPROFILE` / `os.homedir()` |
| `OPENCLAW_STATE_DIR`   | `~/.openclaw`                           |
| `OPENCLAW_CONFIG_PATH` | `$OPENCLAW_STATE_DIR/openclaw.json`     |

### <a id="service-path-discovery"></a> 服务 PATH 发现

On Linux, the systemd Gateway service auto-discovers Nix-profile binaries so plugins and tools that shell out to `nix`-installed executables work without manual PATH setup:

- 当设置了 `NIX_PROFILES` 时，每个条目都会按从右到左的优先级添加到服务 PATH 中（与 Nix shell 的优先级一致：最右侧优先）。
- 当未设置 `NIX_PROFILES` 时，会回退添加 `~/.nix-profile/bin`。

These profile directories follow the trusted system directories in the service PATH.

On macOS, the launchd Gateway service intentionally uses a system-only PATH and does not add Nix profiles or inherit your shell's PATH:

```text
/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

If a CLI backend, stdio MCP server, or skill needs a Nix-installed executable, use one of these approaches:

- **CLI-managed service:** install an executable wrapper that adds the required Nix bin directories to `PATH`, then execs OpenClaw with `"$@"`. Adjust the profile directories below to match your own profiles, and replace `/absolute/path/to/openclaw` with your OpenClaw executable's absolute path:

  ```bash
  mkdir -p ~/.local/bin
  cat > ~/.local/bin/openclaw-nix-wrapper <<'EOF'
  #!/bin/sh
  set -eu
  export PATH="$HOME/.nix-profile/bin:/nix/var/nix/profiles/default/bin:$PATH"
  exec /absolute/path/to/openclaw "$@"
  EOF
  chmod +x ~/.local/bin/openclaw-nix-wrapper
  ```

  Register it with the persistent [`--wrapper` option](/cli/gateway/service#install-with-a-wrapper):

  ```bash
  openclaw gateway install --wrapper ~/.local/bin/openclaw-nix-wrapper --force
  openclaw gateway restart
  ```

  OpenClaw persists the wrapper for later reinstalls, updates, and Doctor repairs; do not edit the generated LaunchAgent.

- **Per-command configuration:** use the executable's absolute path wherever the integration accepts a command path, rather than relying on a bare command name.
- **nix-openclaw-managed service:** add the tools to `programs.openclaw.runtimePackages` (or `programs.openclaw.instances.<name>.runtimePackages`) in your Home Manager configuration, then run `home-manager switch`. The module adds these packages to the Gateway's runtime PATH without changing your shell's PATH. For example:

  ```nix
  programs.openclaw.runtimePackages = [ pkgs.jq ];
  ```

## <a id="related"></a> 相关内容

<CardGroup cols={2}>
  <Card title="尼克斯张爪" href="https://github.com/openclaw/nix-openclaw" icon="arrow-up-right-from-square">
    事实来源的 Home Manager 模块和完整设置指南。
  </Card>
  <Card title="设置向导" href="/start/wizard" icon="wand-magic-sparkles">
    非 Nix CLI 设置流程。
  </Card>
  <Card title="Docker" href="/install/docker" icon="docker">
    容器化安装，作为非 Nix 替代方案。
  </Card>
  <Card title="更新" href="/install/updating" icon="arrow-up-right-from-square">
    将 Home Manager 管理的安装与包一起更新。
  </Card>
</CardGroup>
