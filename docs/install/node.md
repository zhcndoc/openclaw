---
summary: "为 OpenClaw 安装和配置 Node.js - 版本要求、安装选项和 PATH 故障排除"
title: "Node.js"
read_when:
  - "安装OpenClaw之前需要先安装Node.js"
  - "你已经安装了 OpenClaw，但 `openclaw` 命令未找到"
  - "npm install -g 因权限或 PATH 问题而失败"
---

OpenClaw 需要 **Node 24.16.0+（24.x 系列）或 Node 26.1.0+**，且其链接的 SQLite 库必须包含 WAL 重置修复。**推荐使用 Node 26**，它比 Node 24 启动 Gateway 明显更快，内存占用也更低。如果系统没有安装 Node，安装程序会在 macOS 上安装 Node 26，在 Linux 上安装受支持的 Node 24 LTS。CI 和发布工作流也固定使用 Node 24。在使用 RPM 的 Linux 上，假如发行版提供的 Node 软件包版本受支持，但链接了不安全的 SQLite，安装程序会保留该软件包，并让 OpenClaw 使用用户空间的 Node 运行时。支持范围不包括 Node 22、23 和 25。[安装脚本](/install#recommended-installer-script)会自动检测并安装 Node。需要自行管理 Node 版本、PATH 或全局安装时，请参阅本页。

## <a id="check-your-version"></a> 检查你的版本

```bash
node -v
```

建议默认使用 `v26.12.1` 或更高版本。`v24.22.1` 或更高的 24.x 版本也受支持，是 CI 使用的 LTS 系列。这些版本会拒绝 2026 年 10 月 eMudhra 事件中泄露的密钥。低于建议补丁版本的 Node 24.16.0+ 和 26.1.0+ 仍可在满足兼容性要求时使用。启动时优先使用已安装且打过补丁的 Node。如果没有这样的版本，OpenClaw 会向标准错误输出一次安全警告并继续启动，证书方面的建议本身不会触发运行时下载。Doctor、更新流程和安全审计也会报告此风险。支持范围不包括 Node 22、23、25、低于 24.16.0 的 Node 24 和低于 26.1.0 的 Node 26。若未安装 Node 或版本不在支持范围内，请选择下方的安装方式。

接受 Node 27，包括 `v27.0.0-head` 和 `27.0.0-nightly20261018f88a1d25e9` 等格式正确的开发版本标签。对于高于 Node 26 的主版本，安装和更新检查会使用预发布版本的数字版本号。Node 24 和 26 仅接受正式版本。开发版本必须通过与正式版本相同的 SQLite 安全检查。仍建议默认使用 Node 26。

在更新 OpenClaw 之前先升级 Node，以避免 SQLite TEXT 截断。有关 SQLite 安全地板和 macOS/ARMv7 支持限制，请参阅 [Node.js 兼容性 ](/install/node-compatibility)。

### <a id="update-from-the-cli"></a> 来自 CLI 的更新

如果您使用不兼容的 Node.js 运行 `openclaw`，则启动时首先检查是否有可用的兼容运行时：私有 OpenClaw 运行时、托管网关服务中记录的 Node、PATH 上的 Node，然后是 nvm、fnm、Volta 和默认为 Homebrew。每个候选者必须通过与正常启动相同的 SQLite 能力检查。第一个通过的运行时会在没有提示的情况下重试原始命令，包括旧更新程序启动的非交互式 Doctor 命令。保留参数、工作目录、标准流和退出状态。所选的 Node 目录会添加到子进程的 PATH 之前，因此包管理器和生命周期脚本也使用兼容的运行时。其他环境设置（包括 `npm_config_node`）均被保留。具有精确进程身份要求的命令无法使用此恢复。

在 OpenClaw 加载任何 `.env` 文件之前，运行时发现使用 CLI 启动时继承的环境。在 shell 环境中配置版本管理器根目录；工作区 `.env` 值无法选择 Node 可执行文件进行恢复。

在 Windows 上，Node 搜索可以识别 PATH 内以双引号包围的绝对目录，例如 `"C:\Program Files\nodejs"`，也接受末尾的分号。恢复 CLI 或在 Bun 下查找 Node 时可保留这些引号。

相对于主目录的服务和版本管理器路径针对继承的 `HOME` 或 `USERPROFILE` 扩展了 `~`。即使 `OPENCLAW_HOME` 选择不同的私有运行时主目录，服务路径也会使用该主目录。当前工作目录内的裸相对路径和服务或管理器元数据将被拒绝。

恢复过程会忽略 PATH 中的相对路径。解析到当前工作目录内的运行时也会被跳过，除非 PATH 中有一条绝对路径明确指向其目录。OpenClaw 自有的私有恢复目录也在允许范围内，因此从主目录启动时可以复用缓存的运行时，也可以获得安装提示。主目录下的其他可执行文件或版本管理器根目录仍受常规检查约束。POSIX 根目录（`/`，通常是 launchd 任务和系统服务的启动目录）不视为工作区。Windows 驱动器和共享根目录仍执行工作区检查。在 Windows 上，服务读取器会遵循已记录的代码页和 Unicode 字节顺序标记。如果当前 Node 无法安全解码服务脚本，OpenClaw 会输出代码页并继续搜索其他来源。不支持的 OEM 代码页（如 CP850）会被跳过。CP949 也会跳过，因为 Node 的 ICU `euc-kr` 解码器会错误解码 UHC 扩展字符且不会报错。这两种情况下，恢复都会继续从 PATH 和其他可用来源寻找运行时，跳过服务可执行文件。

如果没有可用的并且您位于交互式终端中，则 CLI 提供：

```text
Update NodeJS: Y/N [N]:
```

输入 **Y** 下载 OpenClaw 的兼容 Node.js 并重试相同的命令。下载的内容经过校验和验证并存储在 `~/.openclaw/tools/cli-node` 下（或 `OPENCLAW_HOME` 选择的主目录）。 Node.js 安装不会替换系统 Node.js、更改 shell 设置、重新安装 OpenClaw 或 repair/restart 网关服务。重试的命令保持其正常行为。

当活动 Node.js 不兼容时，稍后的 CLI 调用将重用该运行时。支持的活动 Node.js 仍然优先。输入 **N**，按 Enter，或取消以保持安装不变并查看手动升级说明。

自动安装在x64/ARM64. Alpine/musl上支持macOS、Windows和基于glibc的Linux，其他架构需要手动安装。非交互式、CI、JSON 和 `--yes` 调用中的启动恢复从不提示或安装 Node.js。需要精确进程标识的命令（例如 `hooks relay` 和 `webhooks gmail run`）还需要在其现有执行路径上有兼容的 Node.js。

### <a id="node-requirements-during-an-update"></a> 更新期间的 Node 要求

`openclaw update` 启动后，它会在替换软件包之前检查所请求版本的 Node 要求。如果当前运行时无法运行该版本，则更新程序会选择兼容的已安装 Node 或在上述支持的平台上悄悄提供经过验证的专用运行时。这种目标感知恢复也适用于 `--yes` 和 `--json`；它不会更改系统 Node 或 shell 设置。仅当更新程序确认原始请求和安装所有权仍然有效后，安装程序才会启动。在该检查之前撤销的请求不会安装专用运行时。

版本管理器切换后，重新启动更新会将调用的 OpenClaw 安装保留为其目标，并将其拥有的网关服务重新绑定到该安装。当 CLI 软件包已与请求的版本匹配时，这也适用。在 Windows 上，或者当托管服务定义无法更改或具有无法恢复的操作员覆盖时，更新程序会将现有服务安装作为其目标；它不会将服务重新绑定到调用 CLI。此回退路径上的成功更新不会对齐不同的 CLI 和网关安装前缀。 `--no-restart` 也不重新绑定服务。外部调度程序和固定的 crontab 路径仍然由操作员管理。

## <a id="install-node"></a> 安装 Node

<Tabs>
  <Tab title="macOS">
    **Homebrew**（推荐）：

    ```bash
    brew install node
    ```

    或者从 [nodejs.org](https://nodejs.org/). 下载 macOS 安装程序

  </Tab>
  <Tab title="Linux">
    **Ubuntu / Debian:**

    ```bash
    curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
    sudo apt-get install -y nodejs
    ```

    **Fedora / RHEL:**

    ```bash
    sudo dnf install nodejs
    ```

    一些发行版 Node 软件包链接系统 SQLite 库。推荐的 OpenClaw 安装程序检查有效的 Node 和 SQLite 组合，并在发行版构建不安全时自动使用用户空间 Node 运行时；它不会删除发行版包。

    或使用版本管理器（见下文）。

  </Tab>
  <Tab title="Windows">
    **winget**（推荐）：

    ```powershell
    winget install OpenJS.NodeJS.LTS
    ```

    **巧克力：**

    ```powershell
    choco install nodejs-lts
    ```

    或者从 [nodejs.org](https://nodejs.org/). 下载 Windows 安装程序

  </Tab>
</Tabs>

<Accordion id="using-a-version-manager-nvm-fnm-mise-asdf" title="使用版本管理器（nvm、fnm、mise、asdf）">
  版本管理器可以让你轻松在不同 Node 版本之间切换。常见选项：

- [**fnm**](https://github.com/Schniz/fnm) - 快速、跨平台
- [**nvm**](https://github.com/nvm-sh/nvm) - 在 macOS/Linux 上广泛使用
- [**mise**](https://mise.jdx.dev/) - 多语言（Node、Python、Ruby 等）

使用 fnm 的示例：

```bash
fnm install 26
fnm use 26
```

  <Warning>
  在 shell 启动文件中初始化版本管理器（zsh 使用 `${ZDOTDIR:-$HOME}/.zshrc`，Bash 使用 `~/.bashrc`）。跳过这一步时，新终端会话的 PATH 可能缺少 Node 的 bin 目录，导致找不到 `openclaw`。
  </Warning>
</Accordion>

## <a id="troubleshooting"></a> 故障排查

### <a id="homebrew-upgrades-while-the-gateway-is-running"></a> Homebrew 在网关运行时升级

如果 Homebrew 移除了正在运行的 Gateway 所用的 Node 可执行文件，命令中继、进程组锚点和受管理的 Codex JavaScript 启动器会改用该 formula 可用的稳定 Homebrew 路径来启动新进程，跳过 `PATH` 搜索。原可执行文件仍存在时会继续使用它。Gateway 生成的智能体 CLI 启动器会在稳定 Homebrew 路径可用时记录它，从而使智能体在 Node 升级后仍可通过 Gateway 本地 `PATH` 项找到 `openclaw` 命令。共享原生模块或 V8 消息的 Worker（包括 spawn broker）会绑定到原运行时，找不到时会提示重启。升级 Node 后重启 Gateway，即可让 Gateway 本身使用新运行时。

### `openclaw: command not found`

这几乎总是意味着 npm 的全局 bin 目录没有加入你的 PATH。

<Steps>
  <Step id="find-your-global-npm-prefix" title="查找您的全球 npm 前缀">
    ```bash
    npm prefix -g
    ```
  </Step>
  <Step id="check-if-its-on-your-path" title="检查它是否在您的 PATH 上">
    ```bash
    echo "$PATH"
    ```

    在输出中查找 `<npm-prefix>/bin`（macOS/Linux）或 `<npm-prefix>`（Windows）。

  </Step>
  <Step id="add-it-to-your-shell-startup-file" title="将其添加到您的 shell 启动文件中">
    <Tabs>
      <Tab title="macOS / Linux">
        zsh 请添加到 `${ZDOTDIR:-$HOME}/.zshrc`，Bash 请添加到 `~/.bashrc`。

        ```bash
        export PATH="$(npm prefix -g)/bin:$PATH"
        ```

        然后打开一个新的终端（或在 zsh 中运行 `rehash` / 在 bash 中运行 `hash -r`）。
      </Tab>
      <Tab title="Windows">
        通过“设置”→“系统”→“环境变量”，将 `npm prefix -g` 的输出添加到系统 PATH 中。
      </Tab>
    </Tabs>

  </Step>
</Steps>

### <a id="permission-errors-on-npm-install--g-(linux)"></a><a id="permission-errors-on-npm-install-g-linux"></a> `npm install -g` 的权限错误（Linux）

如果你看到 `EACCES` 错误，请将 npm 的全局前缀切换到一个用户可写的目录：

```bash
mkdir -p "$HOME/.npm-global"
npm config set prefix "$HOME/.npm-global"
export PATH="$HOME/.npm-global/bin:$PATH"
```

要长期生效，请将 `export PATH=...` 添加到 Bash 的 `~/.bashrc` 或 zsh 的 `${ZDOTDIR:-$HOME}/.zshrc`。

## <a id="related"></a> 相关内容

- [安装Overview](/install) - 所有安装方法
- [更新](/install/updating) - 保持 OpenClaw 为最新版本
- [获取 Started](/start/getting-started) - 安装后的第一步
