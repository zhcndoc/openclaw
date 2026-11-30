---
summary: "构建默认、通用和浏览器沙箱映像以及网络和证书默认值"
title: "图像和设置"
read_when: "您需要构建或自定义沙箱映像。"
---

从源签出或 npm 安装构建沙盒映像，以及塑造映像必须已包含的内容的网络和证书默认值。

## <a id="images-and-setup"></a> 镜像与设置

Default Docker image: `openclaw-sandbox:trixie-slim`

The bundled images use Debian 13 (trixie). After upgrading from the previous
Bookworm defaults, build the trixie images before starting new sandboxes. Explicit
custom image settings stay unchanged; update them only when you want to switch
images, then [recreate the affected sandboxes](/cli/sandbox#openclaw-sandbox-recreate).

<Note>
**源码检出 vs npm install**

The npm package includes the standalone `scripts/sandbox-image-build.sh` builder
and the default Dockerfile. `openclaw doctor --fix` locates this builder in the
installed package, so you can run it from any directory with Docker available.
Doctor skips image checks when sandbox mode is `off` (the default).

The common and browser image builders still require a [source checkout](https://github.com/openclaw/openclaw)
or the manual build instructions below.
</Note>

<Steps>
  <Step id="build-the-default-image" title="构建默认镜像">
    从源码检出：

    ```bash
    scripts/sandbox-setup.sh
    ```

    From an npm install with Docker sandboxing already enabled (no source checkout needed):

    ```bash
    openclaw doctor --fix
    ```

    For a fresh install, first configure the Docker backend and enable sandboxing
    by setting `agents.defaults.sandbox.mode` to `non-main` or `all`, then run
    Doctor and accept the image build. See [Sandboxing](/gateway/sandboxing) for
    mode selection.

    To provision the image before enabling sandboxing, run the packaged builder
    directly. For a global npm install:

    ```bash
    bash "$(npm root -g)/openclaw/scripts/sandbox-image-build.sh"
    ```

    For a local npm install, use that installation's
    `node_modules/openclaw/scripts/sandbox-image-build.sh` path instead.

    默认镜像**不**包含 Node。如果某个技能需要 Node（或其他运行时），请构建自定义镜像，或通过 `sandbox.docker.setupCommand` 安装（需要网络外连 + 可写根目录 + root 用户）。

    OpenClaw does not silently substitute plain `debian:trixie-slim` when `openclaw-sandbox:trixie-slim` is missing. Sandbox runs that target the default image fail fast with a build instruction until you build it, because the bundled image carries `python3` for the sandbox write/edit helpers.

    Doctor reports a missing default image as an update warning. Updates continue;
    image builds remain a separate runtime repair. OpenClaw also does not silently
    reuse a previous Bookworm image: its operating system and installed tools differ
    from this version's default. An explicit `sandbox.docker.image` setting remains
    the operator's choice.

  </Step>
  <Step id="optional%3A-build-the-common-image" title="可选：构建通用镜像">
    为获得一个带有常用工具（例如 `curl`、`jq`、Node 24、pnpm、`python3` 和 `git`）的功能更完整的沙箱镜像：

    With `INSTALL_NODE=1` (the default), the image also provisions Chromium's Linux system libraries and fonts through the Playwright version pinned in `package.json`. Projects install their own matching browser executables in a writable workspace or cache. `INSTALL_NODE=0` skips this browser dependency step.

    从源码检出：

    ```bash
    scripts/sandbox-common-setup.sh
    ```

    从 npm 安装中，首先构建默认映像（见上文）。将 [`scripts/docker/sandbox/Dockerfile.common`](https://github.com/openclaw/openclaw/blob/main/scripts/docker/sandbox/Dockerfile.common) 和根 [`package.json`](https://github.com/openclaw/openclaw/blob/main/package.json) 从同一 OpenClaw 提交或标记下载到空目录中。保留它们的文件名，然后从该目录运行：

    ```bash
    docker build -t openclaw-sandbox-common:trixie-slim -f Dockerfile.common .
    ```

    `package.json` supplies the pinned pnpm and Playwright versions and must be in the build context, even with `--build-arg INSTALL_PNPM=0`. It is a read-only build input; you do not need a source checkout or a host pnpm installation.

    Then set `agents.defaults.sandbox.docker.image` to `openclaw-sandbox-common:trixie-slim`.

  </Step>
  <Step id="optional%3A-build-the-sandbox-browser-image" title="可选：构建沙盒浏览器映像">
    从源码检出：

    ```bash
    scripts/sandbox-browser-setup.sh
    ```

    npm 包不包含浏览器 Dockerfile 或入口点。请使用源码检出构建此镜像。

  </Step>
</Steps>

默认情况下，本地容器沙箱运行时**不使用网络**。通过 `agents.defaults.sandbox.docker.network` 覆盖此设置。

Dependency-template builders keep `HOME` and XDG configuration, data, state, and
cache directories in a private writable tmpfs outside the workspace. Package-manager
state is discarded with the builder and is not staged as workspace content. This
does not supply registry metadata or packages for offline installs. Runtime tool
containers retain the image and `sandbox.docker.env` settings; custom images with a
missing or read-only home need writable HOME/XDG paths for tools that write there.

默认关闭的 [ 秘密出口代理](/gateway/secrets#secret-egress-proxy) 仅是网关环回。沙盒执行程序既不接收其 proxy/CA 环境，也不接收受保护的哨兵。 Sandbox/container 代理可达性未实现；不要启用期望秘密替换在此版本中工作的沙盒网络。

<Note>
系统包安装和证书存储更改是映像配置，而不是正常的沙箱转换行为。默认设置故意结合了无网络、只读根文件系统和非根映像用户，因此依次系统包安装应该会失败。当操作员启用网络出口时，可以将项目本地依赖项安装在可写工作区中。首选已包含系统包和私有证书根的自定义映像。如果 Node 进程需要私有 CA，还可以通过自定义映像或 `sandbox.docker.env` 配置 Node 的 CA 路径，例如使用 `NODE_EXTRA_CA_CERTS`。
</Note>

<AccordionGroup>
  <Accordion id="sandbox-browser-chromium-defaults" title="沙盒浏览器 Chromium 默认值">
    内置沙箱浏览器镜像会为容器化工作负载应用保守的 Chromium 启动标志：

    - `--remote-debugging-address=127.0.0.1`
    - `--remote-debugging-port=<derived from OPENCLAW_BROWSER_CDP_PORT>`
    - `--user-data-dir=${HOME}/.chrome`
    - `--no-first-run`
    - `--no-default-browser-check`
    - `--disable-dev-shm-usage`
    - `--disable-background-networking`
    - `--disable-breakpad`
    - `--disable-crash-reporter`
    - `--no-zygote`
    - `--metrics-recording-only`
    - `--password-store=basic`
    - `--use-mock-keychain`
    - `--headless=new`（当 `browser.headless` 启用时）。
    - `--no-sandbox --disable-setuid-sandbox`（在沙箱浏览器容器中始终启用）。
    - 默认使用 `--disable-3d-apis`、`--disable-gpu`、`--disable-software-rasterizer`；这些图形强化标志有助于在不支持 GPU 的容器中运行。若工作负载需要 WebGL 或其他 3D 功能，请设置 `OPENCLAW_BROWSER_DISABLE_GRAPHICS_FLAGS=0`。
    - 默认使用 `--disable-extensions`；对于依赖扩展的流程，请设置 `OPENCLAW_BROWSER_DISABLE_EXTENSIONS=0`。
    - 默认使用 `--renderer-process-limit=2`；由 `OPENCLAW_BROWSER_RENDERER_PROCESS_LIMIT=<N>` 控制，其中 `0` 保留 Chromium 的默认值。

    如果你需要不同的运行时配置，请使用自定义浏览器镜像并提供自己的入口点。对于本地（非容器）Chromium 配置文件，请使用 `browser.extraArgs` 追加额外的启动标志。

  </Accordion>
  <Accordion id="network-security-defaults" title="网络安全默认值">
    - `network: "host"` 被阻止。
    - `network: "container:<id>"` 默认被阻止（存在命名空间加入绕过风险）。
    - 紧急放行覆盖：`agents.defaults.sandbox.docker.dangerouslyAllowContainerNamespaceJoin: true`。

  </Accordion>
</AccordionGroup>

Docker 安装和容器化网关位于此处：[Docker](/install/docker)

对于 Docker 网关部署，`scripts/docker/setup.sh` 可以引导沙箱配置。设置 `OPENCLAW_SANDBOX=1`（或 `true`/`yes`/`on`）以启用该路径。可通过 `OPENCLAW_DOCKER_SOCKET` 覆盖套接字位置。完整的设置和环境变量参考：[Docker](/install/docker#agent-sandbox)。
