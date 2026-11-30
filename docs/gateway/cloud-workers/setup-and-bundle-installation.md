---
summary: "设置命令（可以安全重复）、网关准备的运行时存档以及构建自定义节点包"
title: "Worker 设置和捆绑包安装"
doc-schema-version: 1
read_when: "您正在编写配置文件设置命令，或者您需要自定义节点分发。"
---

OpenClaw 自动从正在运行的网关安装其运行时。配置文件只需要可选的机器先决条件；存储库依赖项和启动命令属于 [cloud 环境文件 ](/gateway/cloud-workers/environment-file)。

## <a id="automatic-linux-node-toolchains"></a> 自动 Linux Node 工具链

Linux x64 and arm64 workers need no Node installation in `settings.setup`. OpenClaw preserves a supported Node on `PATH`; otherwise it installs its pinned official release after SHA-256 verification. Explicit npm profiles and repository seed/setup preparation require npm, npx, and Corepack before reusing the existing toolchain. Only bundle runtime enrollment uses the Node-only prerequisite. Installing a toolchain needs compatible glibc, `curl`, `tar`, and `sha256sum`, plus HTTPS access to nodejs.org; a supported bundle-mode Node installation needs no download.

准备好的存储库从 `.nvmrc`、`.node-version`、`.tool-versions`（`nodejs` 或 `node`）、`mise.toml`（`[tools] node`）中选择其 Node 要求，然后`package.json` `engines.node`。版本、专业、SemVer 范围、`node`/`latest` 和 LTS 别名解析为匹配的官方 Linux 版本； `system` 保留引导程序 Node。无效声明或缺失版本失败并显示修复提示。

Verified toolchains survive snapshot forks. Repository commands use the prepared HOME's `.local/bin` shims first. A declared `packageManager` gets user-writable Corepack shims without sudo. The OpenClaw runtime uses its own supported Node, independently of the repository's version. Custom profile Node installs remain supported. macOS and Windows need image- or setup-provided Node (and npm for explicit npm profiles); OpenClaw does not install them there.

## Platform certificate trust

Linux node enrollment refreshes the system certificate bundle with
`/usr/sbin/update-ca-certificates` when available, including on snapshot forks.
Non-root images need noninteractive sudo for that command. A failed refresh stops
enrollment with repair guidance; runtime-only preparation does not change system
trust. Bootstrap credentials are not passed to the certificate-update command.

## <a id="the-setup-command"></a> 设置命令

`settings.setup` 在准备就绪后、存储库准备和注册之前在冷机器上运行。配置重放可以重复它，因此使其幂等。快照分叉会跳过它，因为它们的兼容映像已经包含其文件系统结果。将存储库 `postStartCommand` 用于必须在每个新工作线程上启动的进程。

不要全局安装 OpenClaw 或在安装程序中维护版本化的 runtime/plugin URL。 Bootstrap 提供网关的运行时和所需的插件。对于其他包，请考虑映像初始化：等待 cloud-init 并使用包管理器的锁定等待选项以避免在持有的锁定上第一次调度失败。设置或注册失败会报告错误并停止不完整的租用。

### <a id="protected-setup-secrets"></a> 受保护的设置秘密

私有包访问通过受保护的出口使用 [setup Secrets](/gateway/config-cloud-workers#setup-secrets)，包括禁用快照时。将原始凭据保留在安装命令和文件之外。

### <a id="native-windows-prerequisites"></a> Native Windows 先决条件

For `windows/normal`, Crabbox executes `settings.setup` with Windows PowerShell. Write setup commands for PowerShell; Linux, macOS, and Windows (WSL2) continue to use POSIX scripts. A profile with setup cannot override its OS across that interpreter boundary: OpenClaw rejects the request before allocation and omits incompatible OS and machine choices. Use a separate profile with `settings.target: "windows/normal"` and PowerShell setup for native Windows. Profiles without setup retain all backend-supported OS choices. OpenClaw does not inspect or translate scripts; you remain responsible for compatibility between POSIX targets.

For example, this prerequisite check uses the machine's existing Node installation:

```powershell
$ErrorActionPreference = 'Stop'
& (Get-Command node.exe -CommandType Application -ErrorAction Stop).Source --version
exit $LASTEXITCODE
```

Use a Crabbox bootstrap or image that supplies a supported Node.js release and tar.exe on the machine PATH. Bundle profiles extract the verified, preassembled runtime without npm. Explicit npm profiles additionally require npm's CLI beside node.exe under node_modules/npm. OpenClaw reports missing prerequisites rather than installing Node there. Worker bundles use the Node archive library.

Headless Windows 来宾必须包含 Crabbox 的托管启动器 `C:\Program Files\Crabbox\bin\Start-CrabboxDetachedProcess.ps1`。在 Crabbox 关闭其 SSH 命令后，它使节点保持活动状态。如果启动器不存在，注册将失败并带有指导。隐藏的 PowerShell 父级将节点输出重定向到其隔离状态目录下的 `node.log`，因为启动器不继承 SSH 输出句柄。

New native Windows workers use a short, account- and lease-specific state directory on the profile's drive, leaving more path-length headroom for tools launched from their workspaces. Existing workers keep their original state directory across enrollment retries and recovery; reprovision a worker to use the shorter layout. Linux and macOS paths are unchanged.

Each worker turn's GitHub profile lives in temporary runtime state. OpenClaw creates that profile with a protected Windows ACL for the worker account, SYSTEM, and Administrators before writing credentials, independently of the temporary directory's inherited permissions. Shell launches still reject profiles whose ownership or privacy cannot be verified.

支持桌面的 Windows 工作人员使用 Crabbox 的交互式桌面服务；请参阅 [native 桌面先决条件 ](/gateway/cloud-workers/desktop#native-windows-prerequisites)。

## <a id="bundle-installation"></a> 捆绑安装

在注册之前，网关会从当前构建的安装中准备可重用的存档，包括所选执行模式所需的节点主机和受信任插件。 Codex 的插件和托管二进制引脚随之移动。存档包含运行时代码和包元数据，而不是网关配置、身份验证配置文件、会话或进程环境。

The worker bundle and its standalone GitHub launcher include the pinned Windows permission-inspection helper and the package metadata needed for fallback inspection. These assets are covered by the same archive manifest and content verification.

Archives and fresh installations are verified by content digest, rather than version alone. A snapshot fork tops up an older runtime before enrollment. For `install: "bundle"`, the node bootstrap archive includes the preassembled production dependency closure for each prepared OS and CPU. Workers verify the archive size and SHA-256, reject unsafe archive paths and links, extract into private staging, check the manifest pin and target/build identity, then atomically publish the runtime. Cold bundle-mode node-bootstrap caches and cache misses never invoke npm, resolve dependencies, or run package lifecycle scripts. Missing target dependencies fail with a Gateway preparation hint. Enrollment and archive-download credentials are not passed to extraction tools or the node process.

Node-backed profiles using `install: "npm"` retain target-native node bootstrap,
including exact registry pins, bundled JavaScript, package lifecycle hooks, and
installation verification. Their worker loop still uses the pinned Gateway
bundle. SSH-backed npm worker installation retains its exact released-package
proof. Npm bootstrap can provision a different OS or CPU without preassembled
dependencies for that target. Its archive and producer cache remain distinct from bundle mode.
Startup of an already installed bundle runtime checks the SHA-256 of `node-runtime.manifest.json` against the Gateway's expected manifest pin, along with package/build/platform compatibility and the CLI version probe. It does not enumerate, stat, or hash the installed payload inventory. Missing or mismatched manifest pins refuse startup. This check proves manifest identity, not the integrity of every installed file: payload changes that leave the manifest unchanged are not detected by it. Fresh installations still verify archive size and SHA-256 and reject unsafe tar paths and entry types before extracting into private staging and publishing the runtime. Worker archive integrity and current worker, credential, and session ownership checks remain unchanged.

Each explicit npm runtime archive also gets a best-effort npm project lock, generated once by the Gateway and transferred separately from the lockless runtime tarball. Fresh workers use `npm ci --omit=dev` with that lock, while npm still selects and installs native optional packages for the worker's OS and CPU. A missing lock, failed download, or rejected locked install falls back to the ordinary unlocked install with a warning. Lock-generation failures are cached with the prepared archive, so each worker does not retry generation.

Successful worker starts log the `openclaw-bootstrap-*` phase durations at info level in the Gateway log, including download, installation, and verification. The installation phase can overlap the independent worker-bundle download. Unlocked-install fallback warnings also appear in the Gateway log.

Concurrent workspace installs on the same node share an in-progress integrity scan of the same already prewarmed bundle. Later requests scan the installed files again, so edits or damage still trigger repair. Retention and replacement separate scans; each request keeps its own cancellation and download credentials.

For source builds, run `pnpm build` and restart the Gateway before dispatching. Bootstrap does not compile an unbuilt checkout or copy arbitrary source files. Missing or mismatched build metadata gives a rebuild-and-restart error. Runtime modules and installation scripts come from the package's published file list; custom distributions must declare their launcher helpers there. Private QA-only build chunks are excluded only when build metadata verifies their ownership; incomplete metadata or imports fail preparation.

OpenClaw 工作程序轮流安装匹配的工作程序包，重用准备好的映像中保留的经过验证的存档（如果可用）。 Codex 远程执行直接启动其托管执行服务器。 Node- 命令允许列表和调用批准仍然适用。请参阅[运行时支持](/gateway/cloud-workers/dispatching-a-session#runtime-support)和[安全模型](/gateway/cloud-workers/security-model)。

Cross-platform Gateway installations prepare additional dependency inputs under `node-runtime-dependencies/<platform>-<arch>/` inside the immutable package (for example, `linux-x64`). Each input contains the exact root `package.json`, its complete installed production `node_modules`, linked workspace packages, and selected plugins' installed dependency directories under `extensions/`, and a `runtime-input.json` receipt with `platform`, `arch`, `packageJsonSha256`, and `lockfileSha256`. The hashes must match the Gateway's `package.json` and `pnpm-lock.yaml`. Build/install dependencies and native addons on the target platform using the frozen lockfile; copy compiled workspace distributions from the same source build. Keep all links within that input. The canonical producer materializes regular archive files from these installed dependencies; it never resolves or downloads packages. Qualify the resulting runtime with a real cold launch on each target. A macOS dependency tree alone does not qualify Linux.

### <a id="reuse-a-node-runtime-archive-after-gateway-restart"></a> 网关重启后重用节点运行时存档

Linux 和 macOS 部署映像可以在正在运行的 OpenClaw 包根中（`package.json` 旁边）保留已准备好的节点运行时存档作为 `node-runtime.tgz`。在图像准备期间，在关闭生产者之前将生产者的档案复制到那里：

```bash
cp /path/to/prepared/node-runtime.tgz /path/to/openclaw/node-runtime.tgz
```

在 Linux 和 macOS 网关上，重新启动后的第一次准备会根据正在运行的发行版、选定的插件、依赖项引脚和导入来验证保留的存档。匹配跳过压缩；丢失、不安全、损坏或不匹配的存档使用正常的构建器。不同的执行模式可能需要不同的存档。 Windows 网关使用普通构建器。

当发行版或插件发生更改时，替换保留的文件，或将其删除以恢复正常准备。这节省了档案建设，而不是注册或工人安装。活跃消费者安定后，网关关闭会删除其临时副本。

## <a id="build-a-complete-custom-node-package"></a> 构建完整的自定义节点包

自动云引导不需要手动发布包。对于单独的部署或包验证工作流程，标准包构建器仍然可以生成完整的自定义发行版，并显式包含普通核心包排除的源拥有的插件：

```bash
source_sha="$(git rev-parse HEAD)"
node scripts/package-openclaw-for-docker.mjs \
  --bundle-plugin codex \
  --pnpm-pack \
  --allow-unreleased-changelog \
  --output-dir .artifacts/cloud-node \
  --output-name "openclaw-cloud-${source_sha}.tgz"
shasum -a 256 ".artifacts/cloud-node/openclaw-cloud-${source_sha}.tgz"
```

在安装了依赖项的干净、可信的结账中运行它。构建器编译运行时，包括所选插件的构建入口点和导入闭包，并重新生成安装清单。它临时将插件的确切运行时依赖项引脚添加到发行版清单中，拒绝冲突或未固定的依赖项，并将所选插件标记为发行版拥有的。包装后恢复来源清单和库存。对于其他源插件，请重复 `--bundle-plugin <id>`。如果没有该选项，普通核心包和外部插件发布合同将保持不变。

在更新期间，Doctor 会删除符合条件的托管 npm 副本，这些副本会影响此发行版中包含的插件，即使它们的版本字符串匹配也是如此。其他操作保留的副本保留其现有保护。插件设置和数据保留在状态目录中。包含必须与同一自定义包中未发布的主机 SDK 匹配的运行时插件；仅核心存档无法更新其单独发布的代码。

通过现有的不可变工件路径交付生成的存档，并在启用正常 npm 生命周期脚本的情况下安装它之前验证其 SHA-256。记录源 SHA 和存档摘要：不同的未发布版本可以共享一个版本。不要将插件复制到已安装的版本中，也不要将此发行版替换为独立的 `npm-pack:` 插件存档。云配置文件不消耗此URL；他们的注册工件来自正在运行的网关。

验证下载的存档后，使用 root 命令范围内的掩码进行安装，然后以运行它的用户身份验证版本：

```bash
sudo sh -c 'umask 022 && npm install -g /tmp/openclaw-cloud.tgz'
openclaw --version
```

使用已验证存档的路径代替 `/tmp/openclaw-cloud.tgz`。更改安装掩码不会修复现有的仅限根目录的父目录；如果无法访问较早的安装，请在重试注册之前正确访问该包及其父目录。

本机依赖项在发行版根目录中声明并为目标操作系统和 CPU 安装；存档不会复制构建主机的插件 `node_modules`。目标安装仍然需要注册表访问，并且不是离线依赖包。验证您部署的每个目标架构。仅当重用同一源版本的完整构建且所有选定的插件输出都存在时，才使用 `--skip-build`。
