---
summary: "OpenClaw 入门选项和流程概览"
read_when:
  - "选择入门路径"
  - "设置新环境"
title: "入门概览"
sidebarTitle: "入门概览"
---

OpenClaw 支持从终端、macOS 应用程序和 Linux 桌面伴侣进行登录。每一条路径都首先建立推理。在 macOS 上，新网关会自动选择可用的 AI 访问并在配置其余设置之前验证实际完成情况。保留现有的配置模型。终端流程还提供完整的经典向导以进行详细设置。

## <a id="which-path-should-i-use%3F"></a><a id="which-path-should-i-use"></a> 我应该使用哪种路径？

|                | CLI 上手                         | macOS 应用上手                                | Linux 应用程序入门                      |
| -------------- | -------------------------------------- | --------------------------------------------------- | ----------------------------------------- |
| **平台**  | macOS、Linux、Windows（原生或 WSL2） | macOS                                               | Linux                                     |
| **界面**  | 终端或引导设置               | 自动首次运行，带引导回退            | 本机桌面设置                      |
| **网关**    | 本地或远程                        | 本地、直接远程或 SSH                        | 本地、直接远程或 SSH              |
| **最适合**   | 服务器、无头环境、完全控制        | 桌面 Mac、可视化设置                           | Linux 桌面、可视化设置               |
| **自动化** | 脚本使用 `--non-interactive`        | 自动进行全新本地安装                  | 仅手动                               |
| **开始**      | `openclaw onboard`                     | [下载 macOS 应用程序](/platforms/macos#download) | [安装Linux应用程序](/platforms/linux) |

大多数用户应该从 **CLI 入门** 开始——它几乎处处可用，并且能让你拥有最大的控制权。

## <a id="what-onboarding-configures"></a> 入门会配置什么

引导式推理阶段只建立以下内容：

1. **模型提供方和身份验证** — 已检测到的访问权限或已验证的提供方登录， API 密钥或令牌
2. **已验证推理** — 在默认代理的有效模型上完成一次真实补全

在该补全过程通过后，OpenClaw 可以配置工作区、Gateway、 Gateway 服务、频道、代理、插件以及其他可选功能。

经典 CLI 向导还可以额外配置：

1. **Channels**（可选） - 内置和捆绑的聊天频道，例如 Discord、Feishu、Google Chat、iMessage、Mattermost、 Microsoft Teams、Telegram、WhatsApp 等
2. **高级 Gateway 控制**——远程模式、网络设置和守护进程选项。

## <a id="cli-onboarding"></a> CLI 入门

在任意终端中运行：

```bash
openclaw onboard
```

全新安装时，引导流程会提供 **Quick start** 和 **Custom setup**，检测已有的 AI 访问方式，并用一次实际模型请求验证你选定的连接，然后才继续配置其余选项。[入门引导（CLI）](/start/wizard#guided-default)逐步介绍了这两种流程、提供商选择器、**Skip for now** 和让 Gateway 在后台运行的选项。

推理通过后，OpenClaw 可以将通道设置交给屏蔽终端向导。它不会打开引导或经典的提供商设置。退出 OpenClaw 并运行 `openclaw onboard` 以更改模型提供程序或其身份验证。

Use `openclaw onboard --classic` for detailed model/auth, channel, skill,
remote Gateway, or import setup. Adding `--install-daemon` also selects the
classic flow and installs the background service in one step. Use `openclaw
setup` for conversational non-inference setup and repair. `openclaw
onboard --modern` is a compatibility alias that uses the same live-inference
gate.

完整参考：[入门（CLI）](/start/wizard) CLI 命令文档：[`openclaw onboard`](/cli/onboard)。

## <a id="macos-app-onboarding"></a> macOS 应用入门

[下载macOS应用程序](/platforms/macos#download)，然后打开它。在没有现有连接或配置的全新安装中，进度窗口会显示应用程序准备其本地运行时、启动其自己的网关以及在仪表板中打开引导引导。 **手动设置** 改为打开本机设置。它不会自动连接到已发现的网关。现有的本地和远程设置保留其连接和本机登录行为。

仪表板显示 **在自动设置运行时连接您的 AI…**，然后显示所选提供商、模型和网关的摘要。您可以选择其他可用的提供商、使用不同的网关或查看设备权限。如果需要登录，请选择 **使用 ChatGPT** 登录，然后按照内联步骤操作。如果自动设置不可用，摘要会解释失败的尝试，并在 Mac 应用程序中提供本机 AI 设置，或在浏览器中提供 `openclaw onboard`。

自动设置会保留现有的配置模型。否则它会按以下顺序尝试可用连接：

1. 已保存 OpenClaw 身份验证配置文件。
2. Codex，在网关主机上存储了凭据。
3. A Claude CLI 登录。
4. `OPENAI_API_KEY`，然后 `ANTHROPIC_API_KEY`。
5. EOllama、LM Studio 或 llama.cpp. 中的合格加载模型

第一个通过实际模型请求验证的连接会成为主模型。如果 Codex 检测或运行时检查失败，自动设置会显示错误并停止。请修复所报告的问题后重试，或手动选择其他可用的提供商。缺少 Codex 可执行文件或登录状态时，仍可尝试其他连接。如果所有连接均不可用，OpenClaw 会安装或启用官方 Codex 插件并使用现有登录状态，或提供 ChatGPT 登录选项。若连接因凭据以外的原因失败，设置会显示 **Couldn’t connect your AI** 并列出失败的尝试。此时仍可选择用 ChatGPT 登录作为另一种连接方式。若问题仅为缺少凭据或凭据过期，界面仍会提示登录。Apple Foundation Models 用于辅助任务，自动设置会从其他模型中选择主模型。

自动设置复用 Codex 时，会使用 Gateway 用户的 `CODEX_HOME`（或 `~/.codex`），包括登录状态、线程和 `config.toml`。身份验证和令牌刷新由 Codex 负责，OAuth 令牌保留在 Codex 中。即使已复用原生登录状态，你仍可在设置卡片上选择 **Sign in separately**，或通过 **Models** 使用 ChatGPT 登录或 OpenAI API 密钥，以使用独立的 OpenClaw 智能体主目录。有关切换方式，请参阅 [Codex 登录和隔离](/start/onboarding#codex-login-and-isolation)。

推理工作后，OpenClaw 继续其现有的引导对话以进行可选设置，包括内存导入和通道。您可以忽略该摘要；对于该网关，它仍然被忽略。全新安装会关闭本机 Claude/Codex 对话发现。需要时请求权限，并在 **设置 → 权限** 中保持可用。

如果运行时准备、网关启动、身份验证或仪表板加载失败，本机载入将在相关步骤中打开，并显示错误。应用程序菜单还使本机入门可用于手动设置。没有自动设置的网关使用现有的本机 AI 设置流程。

设置完成后，可显式将 Gemini CLI 配置为运行时。引导设置中可选择 Gemini API 密钥或 Vertex AI，Gemini CLI 和 Antigravity 不会作为自动检测到的推理连接出现。可选的 Gemini CLI 运行时需要 Gemini API 密钥配置文件。

完整参考：[入门（macOS 应用）](/start/onboarding)。

## <a id="linux-app-onboarding"></a> Linux 应用程序入门

[安装Linux桌面伴侣](/platforms/linux)，然后将其打开。欢迎屏幕允许您在 **这台计算机** 或 **另一台计算机** 上选择网关。本地安装程序会在私有托管运行时中安装任何缺少的 CLI 和 Node，然后启动 systemd 用户服务。远程设置连接到已发现的网关、手动输入的网关 URL 或通过 SSH 隧道到达的网关；支持令牌和密码身份验证。

**Models** 会检查已有的提供商访问方式，并在需要时提供登录或 API 密钥输入选项。所选 Gateway 会在引导开始前验证实际的模型响应。如果 Gateway 已配置，验证后会打开常规智能体界面。重启或重新打开应用时，会使用与 Gateway、智能体和身份验证绑定的临时记录恢复设置。如果已确定模型，会验证该模型并跳过重复激活。如果结果未知，则需要手动选择 **Verify & use selected model**。记录过期、浏览器存储被清除或不可用、连接归属发生变化，都可能阻止恢复。有关详情，请参阅[首次运行设置](/platforms/linux#first-run-setup)。

平台和远程访问详细信息：[Linux 应用程序](/platforms/linux) 和 [ 远程访问](/gateway/remote)。

## <a id="custom-or-unlisted-providers"></a> 自定义或未列出的提供商

如果您的提供商未列出，请在网关主机上的终端中运行 `openclaw onboard`，选择 **Custom Provider**（显示时位于 **More...** 下），然后输入：

- 端点兼容性：OpenAI-兼容（`/chat/completions`）、OpenAI响应兼容（`/responses`）、Anthropic-兼容（`/messages`）或未知（检查所有三个并自动检测）
- 基础 URL 和 API 密钥（如果端点不要求 API 密钥，则可选）
- 模型 ID 和可选的模型别名

多个自定义端点可以共存 - 每个端点都有自己的端点 ID。引导设置会在保存提供程序并激活其模型之前验证真实模型回复。失败或取消的检查会保留以前的配置。经典向导还保留了其自定义提供程序设置。

如果端点拒绝连接或找不到主机名，设置会立即报告连接失败，跳过常规聊天重试。请启动服务器，或在 Gateway 主机上更正 URL 和网络设置，然后重试。服务器错误、速率限制和过载响应也会在首次尝试后报告，可等提供商恢复后重试设置。普通智能体会话仍按现有规则重试。

检查期间，对话框会显示已等待的时间。你可以随时取消，原有配置会保留。远程 API 在 30 秒内未响应时，检查会失败。本地模型服务器、CLI 运行时和原生 harness 最多有 90 秒，因为它们可能需要先启动或加载模型。

## <a id="related"></a> 相关内容

- [入门](/start/getting-started)
- [CLI 设置参考](/start/wizard-cli-reference)
