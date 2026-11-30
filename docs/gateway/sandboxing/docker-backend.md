---
summary: "Docker 后端默认值、受限运行时姿势、DooD 约束和沙盒浏览器"
title: "Docker 后端"
read_when: "您正在运行默认的本地沙箱后端或启用沙箱浏览器。"
---

默认本地后端：其受限制的默认值、GPU 和 Docker-out-of-Docker 约束以及沙盒浏览器容器。

## <a id="docker-backend"></a> Docker 后端

Docker 后端通过 `docker` CLI 在本地运行工具。它的选择和错误行为不变；它不会检查或回退到 Podman。

Defaults: `network: "none"` (no egress), `readOnlyRoot: true`, `capDrop: ["ALL"]`, image `openclaw-sandbox:trixie-slim`.

The agent Git wrapper records a stable absolute native Git path when prepared.
It validates the target with realpath and skips script shims and their symlink
aliases. Calls use that stored path without searching PATH. Replacing Git behind
a stable package-manager symlink keeps working; if the recorded path disappears,
the wrapper repeats the same validation once to find an available native Git.
Docker/Podman prepare their own script in writable temporary storage, including
private persistent-execution containers. An executable launcher on the read-only
resource mount sources that script, preserving the default `noexec` protection
on `/tmp` even with read-only workspaces. Host launchers are prepared at Gateway
startup. Git credentials, egress, identity, and maintenance settings are unchanged.
If no native Git is available, Git calls report an error; other sandbox tools
remain available.

Tmpfs mounts without an explicit `size=` option are capped at 1 GiB for `/tmp`,
4 GiB for the managed dependency store at `/tmp/openclaw-deps`, and 256 MiB for
other paths. Existing explicit sizes are preserved. These are capacity limits,
not reserved memory; writes beyond a mount's limit fail with no space left.
Keep durable output in the disk-backed workspace. Dependency builders stop after
setup, releasing their temporary HOME, caches, and pnpm store; prepared
`node_modules` remains in the workspace template. Runtime containers use the same
pnpm store path so warm dependencies remain reusable without a reinstall.
Podman's automatic writable `/tmp`, `/var/tmp`, and `/run` mounts receive these
same caps, while its nested init mount remains available.

此显式配置使代理工作区保持只读，并保留默认的受限运行时状态：

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        backend: "docker",
        scope: "session",
        workspaceAccess: "ro",
        docker: {
          image: "openclaw-sandbox:trixie-slim",
          readOnlyRoot: true,
          tmpfs: ["/tmp", "/var/tmp", "/run"],
          network: "none",
          capDrop: ["ALL"],
        },
      },
    },
  },
}
```

OpenClaw 还会为 Docker 沙箱容器创建 init 进程，并启用 `no-new-privileges`。使用 `workspaceAccess: "ro"` 时，代理工作区会以只读方式挂载到 `/agent`；对代理工作区的写入操作会被拒绝，而配置的 tmpfs 路径仍保持可写。

文件工具需要主机支持的绑定安装。 tmpfs 或镜像卷可以隐藏工作空间绑定下的文件；文件工具将这些路径报告为仅容器路径，而不是读取隐藏的主机文件。使用 `exec` 访问该存储。当文件工具在容器中可见时，更深层次的显式绑定会恢复文件工具访问权限。当无法从容器的挂载表建立主机投影时，通过符号链接到达的挂载目标或具有不同后备存储的堆叠挂载也需要 `exec`。

对于最近使用的容器，对绑定源或访问模式的更改，或者对绑定下的 tmpfs 目标或只读模式的更改，需要范围内的重新创建。其他 tmpfs 选项（例如大小、模式和 uid）保持正常的配置更改行为：热容器保持运行并发出重新通知，而停止或过期的容器将被替换。显式重新创建以立即应用这些选项。

After a Gateway restart, Docker and Podman tool containers can be replaced on
their first use when an upgrade adds Gateway-managed read-only skill or resource
mounts. Every existing mount must still match; replaced sources do not qualify. The
old container must have a read-only root, no image volumes, and no retained
persistent-exec custody; its last successful use must predate this Gateway
process. Workspace and user bind sources and access modes must still match.
Workspace files remain on the host, but replacement discards temporary container
state and untracked background processes. Writable roots, user mount changes,
restricted dispatch requiring current config, and hot browser containers still
require explicit recreation.

要公开主机 GPU，请将 `agents.defaults.sandbox.docker.gpus`（或每个代理覆盖）设置为 `"all"` 或 `"device=GPU-uuid"` 等值。这将传递到所选容器引擎的 Docker- 兼容 `--gpus` 标志，并需要兼容的主机 GPU 设置。对于此选项，Podman 需要 5.0 或更高版本。

<Warning>
**Docker-out-of-Docker（DooD）限制**

如果网关在 Docker 中运行，它将通过主机的 Docker 套接字创建同级沙箱容器。将工作空间路径保留在相对于网关文件系统的 `openclaw.json` 中，例如 `/home/node/.openclaw/workspace`。 OpenClaw 自动将托管工作区、代理工作区和技能安装转换为 Docker 主机的路径。 Shell 和浏览器容器使用相同的映射规则。嵌套网关绑定也会被投影，并保留其只读权限。

- 将工作区和 OpenClaw 状态目录绑定挂载到网关中。它们的主机和网关路径可以不同。
- 使用运行网关的 Docker 守护程序。 OpenClaw 在信任守护进程的挂载表之前验证其容器身份。
- 托管源及其可见嵌套安装必须来自绑定安装。网关映像中的命名卷、tmpfs 和文件是同级沙箱挂载不受支持的源。
- A 可写沙箱需要可写网关绑定。使用 `workspaceAccess: "ro"` 作为只读网关源。
- 显式 `sandbox.docker.binds` 和 `sandbox.browser.binds` 保留其主机路径合同。 OpenClaw 不会翻译这些运营商提供的源。
- 更改安装后重新启动网关或Docker联系。如果现有沙箱有不同的安装座，OpenClaw报告范围`sandbox recreate`命令。最近使用的容器将保持运行状态，直到您重新创建它们，但是OpenClaw拒绝重复使用他们陈旧的坐骑。

- **Codex 代码模式**：当 OpenClaw 沙箱处于活动状态时，OpenClaw 会在该轮禁用 Codex app-server 原生 Code Mode、用户 MCP 服务器以及由应用托管的插件执行（这些功能运行在 Gateway 所在主机上的 app-server 进程中，而不是 OpenClaw 沙箱后端），除非沙箱工具策略暴露了所需工具，并且你选择了实验性的 sandbox exec-server 路径。此时 Shell 访问会通过 OpenClaw 沙箱支持的工具路由，例如 `sandbox_exec` 和 `sandbox_process`。不要将主机 Docker socket 挂载到代理沙箱容器或自定义 Codex 沙箱中。完整行为请参见 [Codex Harness](/plugins/codex-harness)。

在启用了 Docker 沙箱模式的 Ubuntu/AppArmor 主机上，Codex 应用服务器 `workspace-write` shell 执行需要沙箱容器内的非特权用户命名空间，并且当服务用户无法创建它们时，这可能会在 shell 启动之前失败。当 Docker 沙箱出口被禁用（`network: "none"`，默认值）时，这也需要非特权网络命名空间。常见症状：`bwrap: setting up uid map: Permission denied` 和 `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted`。

这些 Codex bwrap 检查在独立的 `openclaw doctor` 中运行，并在 `openclaw update` 期间被省略；更新后运行`openclaw doctor`。 Doctor 使用 `unshare` 检查用户命名空间。当禁用 Docker 沙箱出口并配置本地 Codex 运行时时，它还会运行已配置的 Codex 二进制文件自己的 `workspace-write` 沙箱，并禁用网络访问，从而执行 Bubblewrap 的环回设置。无法识别的检查失败将报告为未经验证，而不是命名空间诊断。如果 doctor 报告 Codex bwrap 命名空间检查失败，请首选 AppArmor 配置文件，该配置文件向 OpenClaw 服务进程授予所需的命名空间。 `kernel.apparmor_restrict_unprivileged_userns=0` 是一个主机范围的后备方案，需要进行安全权衡；仅当宿主姿势可接受时才使用它。不要仅仅为了满足嵌套的 `bwrap` 而授予更广泛的 Docker 容器权限。
</Warning>

### Idle containers

Docker and Podman tool containers stop after 15 minutes without a new sandbox
admission, on the Gateway's five-minute housekeeping sweep. Active turns, retained
background commands, and persistent executions prevent idle stopping. Each pass
attempts at most 32 idle stops, sequentially; failed attempts count toward the
limit. Each sweep resumes after the last attempted container, so repeated failures
cannot starve later containers. Backlogs drain over multiple sweeps. Dependency-builder cleanup can request
earlier sweeps. Existing age-based removal is separate from this idle-stop limit.
A long turn becomes eligible for stopping as soon as it finishes.
Stopping frees tmpfs contents and ends
untracked background processes; workspace bind mounts and the container's
writable layer persist. The next turn starts the same container without rerunning
one-time setup. Prepared dependency templates remain available for warm reuse.
The existing `sandbox.prune` policy separately removes old containers; disabling
removal does not disable idle stopping.

Container creation-policy changes are checked on the next use of each sandbox,
not by recreating the inventory at startup. A cold container may be replaced on
that first use; its host workspace and prepared dependency templates persist.

Dependency installation that exhausts storage fails preparation with an actionable
error rather than publishing a partial dependency template. Check free bytes and
inodes in the workspace and `/tmp/openclaw-deps`. For a full temporary pnpm store,
the existing `sandbox.docker.env.PNPM_CONFIG_STORE_DIR` setting can place the store
on a disk-backed path inside the workspace before retrying.

### Container user

When `agents.defaults.sandbox.docker.user` is unset, Docker uses the mounted
workspace owner's numeric `uid:gid`: the agent workspace for
`workspaceAccess: "rw"`, otherwise the sandbox workspace. A root-owned workspace can therefore
run as root; if ownership cannot be read, the image's default user applies.
Set `docker.user` explicitly to override this. `setupCommand` runs as the same
container user. See [Podman backend](/gateway/sandboxing/podman-backend) for its
user-namespace and root-user restrictions.

### Shell environment

Sandboxed `exec` commands default `HOME` to the sandbox workspace root, even when
`workdir` selects a task subdirectory. Home-based configuration
therefore persists across commands in that workspace. Explicit `sandbox.docker.env`
or command `env` values can override `HOME` and XDG paths. The host user's home and
package stores are not mounted or inherited by this default; separate sandbox
workspaces keep separate stores.

Managed task workspaces default XDG, npm, pip, uv, and Bun caches to
`/tmp/openclaw-deps/cache`; pnpm uses `/tmp/openclaw-deps/data/pnpm/store`.
These share the existing 4 GiB dependency tmpfs limit, not separate quotas.
Explicit sandbox and command environment settings still override these defaults.
Cache exhaustion reports no space left; remove disposable cache contents or use
an explicitly mounted, non-projected disk path through the existing environment
settings. Increasing a workspace result limit does not fix cache exhaustion.

Workspace capture and transfer omit exact tool-owned cache roots left by older
sandboxes: `.npm/_cacache`, `.npm/_logs`, `.cache/pip`, `.cache/uv`, `.pnpm-store`,
`.bun/install/cache`, `.cargo/registry`, `.cargo/git`, `.gradle/caches`,
`.local/share/NuGet/http-cache`, `.local/share/NuGet/v3-cache`, `.nuget/packages`,
and `.cache/convex/binaries`. NuGet HTTP caches can be relocated with
`NUGET_HTTP_CACHE_PATH`, and its global packages with `NUGET_PACKAGES`.
Cargo and Gradle retain their workspace configuration; their cache subdirectories
use this exclusion policy. Files elsewhere in `.npm`, `.cache`, `.cargo`, and
`.gradle`, nested project fixtures, and staged inputs remain workspace data.
Caches already on disk are not deleted. Large user files still hit the result
size guard; a recognized cache in a nested project names its cache class and the
environment setting for moving it outside the workspace before recovery.

Android Gradle Plugin output under `build/intermediates`, `build/outputs/apk`,
and `build/outputs/bundle` is also omitted at any module depth. Other `build/`
paths, including source files and reports, remain workspace data.

.NET output under `bin/Debug`, `bin/Release`, `obj/Debug`, and `obj/Release` is
also omitted at any project depth. Other `bin/` and `obj/` paths remain workspace
data, including authored scripts, custom configurations such as `bin/Staging`,
and platform layouts such as `bin/x64/Debug`.

### Docker daemon

The Docker CLI inherits the Gateway process environment except `MALLOC_CONF` and
jemalloc entries in `LD_PRELOAD`. Docker and Podman host launches remove those
Gateway allocator settings so their subprocesses do not inherit background
threads or profiling; other preload libraries are preserved. Choose the daemon with
`DOCKER_HOST` or `DOCKER_CONTEXT` (set only one), or the CLI's current context;
there is no `sandbox.docker` daemon-selection config key. For rootless Docker,
set `DOCKER_HOST=unix:///run/user/<uid>/docker.sock` in the
[Gateway service environment](/help/environment), then restart the Gateway.
This differs from `sandbox.docker.env`, which configures the container environment.

For local Unix sockets, OpenClaw records the endpoint and daemon ID per runtime
and refuses reuse if the selected daemon changes. Restore the original connection
or recreate the runtime while its recorded daemon is reachable.

### <a id="sandboxed-browser"></a> 沙箱浏览器

- 沙盒浏览器会自动启动，并在浏览器工具需要时等待 CDP 变得可访问。通过`agents.defaults.sandbox.browser.autoStart`（默认`true`）和`autoStartTimeoutMs`（默认12秒）进行配置。
- 沙箱浏览器容器使用专用 Docker 网络（`openclaw-sandbox-browser`），而不是全局的 `bridge` 网络。通过 `agents.defaults.sandbox.browser.network` 进行配置。
- 不支持沙箱浏览器网络模式 `"none"`，因为浏览器控制需要主机发布 CDP 端口。请使用专用默认网络、`bridge` 或其他自定义 bridge 网络。`openclaw doctor --fix` 会禁用受影响的持久化 sidecar，并恢复专用网络，不会在不提示的情况下启用出站访问。
- `agents.defaults.sandbox.browser.cdpSourceRange` 使用 CIDR 允许列表（例如 `172.21.0.1/32`）限制容器边缘 CDP 入口。
- noVNC观察者访问默认受密码保护； OpenClaw 发出一个短期令牌 URL，该令牌服务于本地引导页面，并使用 URL 片段（不是查询字符串或标头日志）中的密码打开 noVNC。
- `agents.defaults.sandbox.browser.allowHostControl`（默认值为 `false`）允许沙箱会话显式指定主机浏览器作为目标。
- 可选的允许列表会限制 `target: "custom"`：`allowedControlUrls`、`allowedControlHosts`、`allowedControlPorts`。
