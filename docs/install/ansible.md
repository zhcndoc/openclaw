---
summary: "Automated, hardened OpenClaw host installation with Ansible, firewall isolation, and optional Tailscale VPN"
read_when:
  - "你希望通过自动化方式部署服务器并进行安全加固"
  - "你需要带有防火墙隔离和 VPN 访问的部署方案"
  - "你正在部署到远程 Debian/Ubuntu 服务器"
title: "安西布尔"
---

使用 **[openclaw-ansible](https://github.com/openclaw/openclaw-ansible)** 将 OpenClaw 部署到生产服务器，这是一个采用安全优先架构的自动化安装程序。

<Info>
[openclaw-ansible](https://github.com/openclaw/openclaw-ansible) 仓库是 Ansible 部署的唯一可信来源。本页面仅作快速概览。
</Info>

## <a id="prerequisites"></a> 先决条件

| 要求 | 细节                                                   |
| ----------- | --------------------------------------------------------- |
| OS          | Debian 11+ or Ubuntu 20.04+                               |
| 使用权      | Root 或 sudo 权限                                   |
| 网络     | 用于安装软件包的互联网连接              |
| 安西布尔     | 2.14+（由快速入门脚本自动安装） |

## <a id="what-you-get"></a> 你将获得什么

- Firewall-first security: UFW + Docker isolation (only SSH reachable, plus Tailscale when enabled)
- Optional Tailscale VPN for remote access without exposing services publicly
- 使用 Docker 创建仅绑定到 localhost 的隔离沙箱容器
- A dedicated unprivileged `openclaw` user with scoped sudo, ready for `openclaw onboard --install-daemon`
- 一条命令完成设置

## <a id="quick-start"></a> 快速开始

```bash
curl -fsSL https://raw.githubusercontent.com/openclaw/openclaw-ansible/main/install.sh | bash
```

## <a id="what-gets-installed"></a> 将安装什么

1. Tailscale (mesh VPN), only when `tailscale_enabled=true`
2. UFW firewall (SSH only, plus Tailscale when enabled), fail2ban for SSH, and unattended security upgrades
3. Docker CE + Compose V2（默认代理沙箱后端）
4. Node.js from NodeSource (major version set by `nodejs_version`) and pnpm. OpenClaw accepts Node 24.16.0+ on 24.x or 26.1.0+; 24.22.1+/26.12.1+ is strongly recommended for security. Check `node --version` after the install.
5. OpenClaw, installed host-based with pnpm as the `openclaw` user, not containerized

The playbook does not create `openclaw.json` or a Gateway service. Onboarding does both: it installs the Gateway as the systemd **user** service `openclaw-gateway.service` of the `openclaw` user. The installer does not add systemd sandboxing directives (such as `NoNewPrivileges` or `PrivateTmp`) to that unit.

<Note>
The gateway runs directly on the host, not in Docker. Agent sandboxing is
optional; this playbook installs Docker because it is the default sandbox
backend. The `openclaw` user is not added to the root-equivalent `docker`
group, so giving the Gateway Docker access is an administrator decision. See
[Sandboxing](/gateway/sandboxing) for other backends.
</Note>

## <a id="post-install-setup"></a> 安装后设置

<Steps>
  <Step id="switch-to-the-openclaw-user" title="切换到openclaw用户">
    ```bash
    sudo -i -u openclaw
    ```
  </Step>
  <Step title="Run onboarding and install the Gateway service">
    ```bash
    openclaw onboard --install-daemon
    ```
  </Step>
  <Step id="connect-messaging-channels" title="连接消息传递渠道">
    登录 WhatsApp、Telegram、Discord 或 Signal：
    ```bash
    openclaw channels login --channel <name>
    ```
  </Step>
  <Step id="verify-the-installation" title="验证安装">
    ```bash
    openclaw gateway status
    openclaw security audit
    ```
  </Step>
  <Step title="Connect to Tailscale (optional)">
    If you installed with `tailscale_enabled=true`, join your VPN mesh for secure remote access.
  </Step>
</Steps>

### <a id="quick-commands"></a> 快速命令

Run these as the `openclaw` user (`sudo -i -u openclaw`):

```bash
# Check service status
openclaw gateway status
systemctl --user status openclaw-gateway.service

# View live logs
openclaw logs --follow

# Restart gateway
openclaw gateway restart

# Channel login
openclaw channels login --channel <name>
```

`openclaw gateway restart` 记录托管重启意图。对于系统范围的服务，请遵循其打印的确切 `sudo systemctl restart <unit>` 命令。

## <a id="security-architecture"></a> 安全架构

四层防御模型：

1. Firewall (UFW): only SSH (22) exposed publicly, plus Tailscale (41641/udp) when enabled
2. Loopback Gateway: the installer does not change OpenClaw's default loopback bind; reach it through an SSH tunnel or [Tailscale Serve](/gateway/tailscale)
3. Docker 隔离：`DOCKER-USER` iptables 链阻止外部端口暴露
4. Unprivileged user: the Gateway runs as `openclaw` with scoped sudo and without membership in the root-equivalent `docker` group

The installer does not harden the Gateway's systemd unit. Inspect it as the `openclaw` user with `systemctl --user show openclaw-gateway.service -p NoNewPrivileges -p PrivateTmp -p ProtectSystem`.

检查哪些端口可公开访问：

```bash
nmap -p- YOUR_SERVER_IP
```

只有 22 端口（SSH）应该是开放的。网关和 Docker 都应保持锁定。

Docker 是为了代理沙箱（隔离工具执行）而安装的，而不是为了运行网关。请参阅[多代理沙箱和工具](/tools/multi-agent-sandbox-tools)了解沙箱配置。

## <a id="manual-installation"></a> 手动安装

<Steps>
  <Step id="install-prerequisites" title="安装先决条件">
    ```bash
    sudo apt update && sudo apt install -y ansible git
    ```
  </Step>
  <Step id="clone-the-repository" title="克隆存储库">
    ```bash
    git clone https://github.com/openclaw/openclaw-ansible.git
    cd openclaw-ansible
    ```
  </Step>
  <Step id="install-ansible-collections" title="安装 Ansible 集合">
    ```bash
    ansible-galaxy collection install -r requirements.yml
    ```
  </Step>
  <Step id="run-the-playbook" title="运行剧本">
    ```bash
    ./run-playbook.sh
    ```

    Or run the playbook directly, then continue with [Post-install setup](#post-install-setup):
    ```bash
    ansible-playbook playbook.yml --ask-become-pass
    ```

  </Step>
</Steps>

## <a id="updating"></a> 更新

Ansible 安装程序会为手动更新设置 OpenClaw；有关标准流程，请参阅[更新](/install/updating)。

要重新运行 playbook（例如，在配置更改之后）：

```bash
cd openclaw-ansible
./run-playbook.sh
```

您可以多次运行此命令，而不会重复其效果。

## <a id="troubleshooting"></a> 故障排查

<AccordionGroup>
  <Accordion id="firewall-blocks-my-connection" title="防火墙阻止我的连接">
    - SSH (port 22) is always allowed. The Gateway listens on loopback; use an SSH tunnel or [Tailscale Serve](/gateway/tailscale).

  </Accordion>
  <Accordion id="service-will-not-start" title="服务将无法启动">
    Run these as the `openclaw` user (`sudo -i -u openclaw`):
    ```bash
    # Check service state and logs
    openclaw gateway status
    systemctl --user status openclaw-gateway.service
    openclaw logs

    # Verify permissions
    ls -la ~/.openclaw ~/.config/systemd/user

    # Test manual start
    openclaw gateway run
    ```

  </Accordion>
  <Accordion id="docker-sandbox-issues" title="Docker 沙箱问题">
    Run these from your administrator account, not as `openclaw`: the
    `openclaw` user has neither Docker access nor general sudo rights.
    ```bash
    # Verify Docker is running
    sudo systemctl status docker

    # Check sandbox image
    sudo docker images | grep openclaw-sandbox
    ```

    If the image is missing, build it from a source checkout that your administrator account owns, not from a checkout the `openclaw` user can write to. See [Images and setup](/gateway/sandboxing/images-and-setup).

  </Accordion>
  <Accordion id="channel-login-fails" title="频道登录失败">
    请确保你正在以 `openclaw` 用户身份运行：
    ```bash
    sudo -i -u openclaw
    openclaw channels login --channel <name>
    ```
  </Accordion>
</AccordionGroup>

## <a id="advanced-configuration"></a> 高级配置

有关详细的安全架构和故障排查，请参见 openclaw-ansible 仓库：

- [安全 Architecture](https://github.com/openclaw/openclaw-ansible/blob/main/docs/security.md)
- [技术 Details](https://github.com/openclaw/openclaw-ansible/blob/main/docs/architecture.md)
- [故障排除 Guide](https://github.com/openclaw/openclaw-ansible/blob/main/docs/troubleshooting.md)

## <a id="related"></a> 相关内容

- [openclaw-ansible](https://github.com/openclaw/openclaw-ansible): 完整部署指南
- [Docker](/install/docker): 容器化网关设置
- [Sandboxing](/gateway/sandboxing): 代理沙盒配置
- [多代理沙箱和工具](/tools/multi-agent-sandbox-tools)：每个代理隔离
