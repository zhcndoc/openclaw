---
summary: "运行时配置：工作树存储、容量和加速、模型路由、发现、更新、ACP 和向导"
read_when:
  - "选择代理工作树所在的位置"
  - "设置模型路由或发现默认值"
  - "审核更新、ACP 或向导配置"
title: "配置——运行时基础知识"
---

Top-level runtime keys: `worktreeRoot`, `worktreeAcceleration`, `worktreeMaxCount`, `repositoryBranchPrefix`, `models.*`, `discovery.*`, `update.*`, `acp.*`, and `wizard.*`.

完整密钥索引和其他顶级配置域，请参见[配置参考](/gateway/configuration-reference)。

## `worktreeRoot`

[ 管理的工作树](/concepts/managed-worktrees) 结账的可选全局根目录。默认为 `<openclaw-state-dir>/worktrees`。

```json5
{
  worktreeRoot: "/mnt/workspaces/openclaw-worktrees",
}
```

使用绝对网关主机路径，`~` 表示网关用户的主目录，或 `~/` 后跟其中的文件夹；相对路径被拒绝。 OpenClaw 在 `<worktreeRoot>/<repo-fingerprint>/<name>` 创建结账。此设置适用于所有代理和所有托管工作树所有者，没有每个代理覆盖。共享状态数据库和分配限制保留在现有状态目录下。

更改仅影响新的分配。注册的工作树保留其原始路径以供重用、清理和快照恢复；现有的结帐不会自动移动。在仍然需要这些记录时，保持原始存储可用。

## `repositoryBranchPrefix`

Sets the prefix for new remote repository session branches, including forks. The default is `openclaw`; branches use `<prefix>/<workspace GUID>`. For example, `repositoryBranchPrefix: "clawson"` creates `clawson/<workspace GUID>`.

The prefix must be one ASCII component of 1–64 characters: start with a letter or digit, then use letters, digits, underscores, or hyphens. Changing it leaves existing saved branches unchanged. This root setting does not change local worktree branch names.

## `worktreeAcceleration`

用于 [ 托管工作树文件系统加速的可选全局布尔值 ](/concepts/managed-worktrees#filesystem-acceleration)。默认为 `true`，它自动选择可用的文件系统后端，否则使用正常的 Git 签出。

```json5
{
  worktreeAcceleration: false,
}
```

设置 `false` 以对新工作树使用正常的 Git 签出和文件复制。此选项适用于代理和托管工作树所有者；现有的结账方式不变。支持的后端是 Linux 上的 Btrfs 快照、macOS 上的 APFS 目录克隆以及 Windows 上的 ReFS 块克隆。存储库设置和依赖关系保留在每个工作树中。

## `worktreeMaxCount`

可选正整数限制同一 OpenClaw 状态目录中所有代理、存储库和所有者的实时 [ 托管工作树](/concepts/managed-worktrees#capacity-and-eviction)。默认为 `4096`。使用保留的恢复快照删除的签出不计入此限制。

```json5
{
  worktreeMaxCount: 4096,
}
```

The cap is enforced: cleanup purges merged or squashed branches first, then idle worktrees by last-used age, including manual checkouts and unsaved data. Cap eviction requires a successful recovery snapshot; a failed snapshot preserves the checkout, and recorded retry or terminal preservation receipts protect it from automatic eviction. Lowering the cap can therefore remove existing checkouts. Live runs remain protected; if no other checkout can be evicted, creation fails with the cap and live owners in the error. Raise `worktreeMaxCount` or let those runs finish before retrying.

后台维护和创建使用同一个驱逐所有者。并发创建不能每个都声明最后的槽位。即使配置的计数留有空间，磁盘空间准入仍然是一个单独的保护。

## <a id="models"></a> 模型

提供程序定义、模型允许列表和自定义提供程序设置位于 [Configuration - 工具和自定义提供程序](/gateway/config-tools#custom-providers-and-base-urls) 中。 `models` 根还拥有全局模型目录行为。

```json5
{
  models: {
    // Optional. Hosted catalog updates default on.
    catalogRefresh: {
      enabled: true,
      // url: "https://catalog.example.com/openclaw/catalog.json",
    },
  },
}
```

- `models.mode`：提供商目录行为（`merge` 或 `replace`）。
- `models.providers`：按 provider id 键入的自定义 provider 映射。
- `models.providers.*.localService`：本地模型服务器的可选按需流程管理器。 OpenClaw 检查配置的运行状况端点，在需要时启动绝对 `command`，等待就绪，然后发送模型请求。请参阅 [ 本地模型服务](/gateway/local-model-services)。
- `models.catalogRefresh.enabled`：控制托管模型目录刷新（默认值：`true`）。将其设置为`false`以阻止所有远程目录请求；模型元数据和定价将保持在已安装版本中提供的值或在 `models.providers.*.models[].cost` 下声明的值。
- `models.catalogRefresh.url`: optional HTTPS mirror override (plain HTTP is
  accepted only for explicit localhost testing). The default is
  `https://catalog.openclaw.ai/models/v3/catalog.json`. Mirrors can serve v1, v2, or v3.
  After an upgrade, a catalog downloaded from the earlier v1 or v2 default keeps
  serving, including offline, until the first v3 download succeeds.
  The Gateway checks in the background at startup, every six hours, and when this
  setting changes. On constrained hosts, automatic checks wait for more than 20%
  available process memory and retry once per minute; manual `openclaw models refresh` remains immediate. A compatible
  download is prepared and published as one model-and-pricing generation without a
  Gateway restart. Readers retain the current generation until preparation
  succeeds; a release whose bundled catalog is newer always wins.

Unknown input modalities are dropped from individual remote model rows with a
warning naming the row. Malformed model rows are skipped without rejecting the
other models; required bundle and provider fields remain strictly validated.
If no valid model rows remain, the download is rejected and the previous catalog
stays active. Pricing-only v1 catalogs without model providers remain supported.
The v1 and v2 publisher outputs keep the `text`, `image`, and `document` input
modalities accepted by released clients. They omit native-only decision models
and inference capabilities. Chat defaults and recommendations exclude native-only models.
Rows with only unsupported input modalities are omitted rather than exposed as
text models; defaults and recommendations do not reference omitted hosted rows.

Downloads use a separate SQLite cache key; existing v1 and v2 cache entries
remain intact for older clients. Catalog publishers write both wires with
`--out <v1-file> --out-v2 <v2-file>` when running
`scripts/publish-model-catalog.mts`.

Add `--out-v3 <v3-file>` to publish the default task-capable catalog. V3 retains
canonical `inference` facts for native Decision models and models that support
both chat and Decisions. Native-only rows never become chat defaults or
recommendations. The v1 and v2 outputs stay unchanged for released clients that
still read them. The v3 wire version is
independent of the Decision provider SDK version. Installed plugins still own
route eligibility, authentication, and execution; catalog metadata grants none
of those capabilities.

V3 changes only by adding fields. Readers ignore fields they do not know, at any
level, so a newer publisher never needs a v4 for an additive change. The
publisher still rejects unknown row, provider, pricing, and `inference` fields, so
typos there fail before publication. Never
rename, retype, remove, or reuse a v3 field. Mark every non-chat row with
`inference.chat: false` so older readers keep it out of chat.

V3 readers also tolerate values they do not know, degrading only the affected
field and warning with the row: `null` is treated as absent, pricing with an
unknown status, unit, or currency (or invalid rates) becomes unknown pricing, an
unknown row status is read as `deprecated`, and invalid context window options
or an invalid `inference.decision` are dropped while the row stays. An unknown provider
`api` is ignored, and invalid standalone pricing entries or recommendations are
skipped. A row whose own `api` is unknown is skipped, since the client cannot
call that transport; the installed release's bundled row, if any, stays in use.

V2 包括每个模型行中的定价。未知或不可用的定价并不意味着模型是免费的。目录之外的模型（例如较旧的模型 ID 或通过网关路由的模型）在同一文件中使用独立费率：向供应商收取价格的网关会读取该供应商的费率一次，而不需要每个网关的副本。显式模型成本仍然优先。

Native decision usage keeps the provider's reported USD cost, including zero.
Without a reported cost, estimation uses token rates captured from the prepared
provider route. Missing rates or billable counters, request-based billing, and
native non-token units leave the cost unknown.

Pricing updates ship in the same hosted catalog file as model metadata. The
retired `models.pricing` toggle is removed automatically by `openclaw doctor
--fix`; use `models.catalogRefresh.enabled: false` when OpenClaw must avoid all
hosted catalog traffic.

## <a id="discovery"></a> 发现

### <a id="mdns-(bonjour)"></a><a id="mdns-bonjour"></a> mDNS（卓悦）

```json5
{
  discovery: {
    mdns: {
      mode: "minimal", // minimal | full | off
    },
  },
}
```

- `minimal`（默认）：从 TXT 记录中省略 `cliPath` + `sshPort`。
- `full`：包括`cliPath` + `sshPort`； LAN 多播广告仍需要启用捆绑的 `bonjour` 插件。
- `off`：抑制 LAN 多播广告而不更改插件启用。
- 捆绑的 `bonjour` 插件会在 macOS 主机上自动启动，在 Linux、Windows 和容器化 Gateway 部署中则需要选择启用。
- 当系统主机名是有效的 DNS 标签时，默认使用该主机名，否则回退为 `openclaw`。可通过 `OPENCLAW_MDNS_HOSTNAME` 覆盖。
- `OPENCLAW_DISABLE_BONJOUR=1` 将直接禁用 mDNS 广播，并覆盖 `discovery.mdns.mode`。

### <a id="wide-area-(dns-sd)"></a><a id="wide-area-dns-sd"></a> 广域（DNS-SD）

```json5
{
  discovery: {
    wideArea: { domain: "openclaw.internal" },
  },
}
```

设置 `discovery.wideArea.domain` 可启用广域发现，并在 `~/.openclaw/dns/` 下写入单播 DNS-SD 区域。要进行跨网络发现，请搭配 DNS 服务器（推荐使用 CoreDNS）和 Tailscale split DNS。

设置：`openclaw dns setup --apply`。

---

## <a id="update"></a> 更新

```json5
{
  update: {
    channel: "stable", // stable | extended-stable | beta | dev
    checkOnStart: true,

    auto: {
      enabled: false,
    },
  },
}
```

- `channel`：发布渠道——`"stable"`、`"extended-stable"`、`"beta"` 或 `"dev"`。扩展稳定版仅适用于软件包：前台命令负责安装，而网关可以发出只读更新提示。
- `checkOnStart`：网关启动时通过 `https://telemetry.openclaw.ai/api/latest-version` 检查更新，此后最多每 24 小时检查一次（默认：`true`）。默认请求仅共享其`User-Agent`中的OpenClaw版本和平台信息；仅当 `telemetry.enabled` 为 `true` 时，才会包含匿名特征统计信息。将其设置为 `false` 或设置 `OPENCLAW_NO_AUTO_UPDATE=1` 会阻止所有自动更新请求、功能统计和更新通知，即使 `auto.enabled` 为 `true` 时也是如此。存储的扩展稳定选择使用相同的只读提示和 24 小时提示计划。
- `auto.enabled`：当 `checkOnStart` 也启用时，为稳定版和 Beta 版软件包安装以及开发 git 安装启用后台自动更新活动（默认值：`false`）。扩展稳定永远不会自动应用。

无头节点具有单独的默认开启 `nodeHost.autoUpdate.enabled` 策略，具有每小时检查和仅空闲激活功能。 `update.checkOnStart: false` 和 `OPENCLAW_NO_AUTO_UPDATE=1` 也禁用该策略。请参阅 [ 无头节点更新 ](/install/updating/automatic-updates#headless-node-updates)。

---

## ACP

```json5
{
  acp: {
    enabled: true,
    dispatch: { enabled: true },
    backend: "acpx",
    fallbacks: ["acpx-secondary"],
    defaultAgent: "main",
    allowedAgents: ["main", "ops"],
    stream: {
      repeatSuppression: true,
      deliveryMode: "live", // live | final_only
    },
  },
}
```

- `enabled`：全局 ACP 功能开关（默认值：`true`；设置为 `false` 可隐藏 ACP 调度和生成入口）。
- `dispatch.enabled`：ACP 会话轮次调度的独立开关（默认值：`true`）。设置为 `false` 可保留 ACP 命令，同时阻止执行。
- `backend`：默认 ACP 运行时后端 ID（必须与注册的 ACP 运行时插件匹配）。首先安装后端插件，如果设置了 `plugins.allow`，请包含后端插件 ID（例如 `acpx`），否则 ACP 后端将不会加载。
- `fallbacks`：当主后端在产生任何输出之前因暂时性错误（不可用、速率受限、配额耗尽或过载）而早期失败时，会尝试回退 ACP 后端 id 的有序列表。每个条目必须与注册的 ACP 运行时插件后端匹配。
- `defaultAgent`：当生成未指定显式目标时，后备 ACP 目标代理 ID。
- `allowedAgents`：ACP 运行时会话允许的代理 ID 白名单；空表示没有附加限制。
- `stream.repeatSuppression`：抑制每圈重复的 status/tool 线（默认值：`true`）。
- `stream.deliveryMode`：`"live"` 逐步流式传输；`"final_only"` 缓冲内容，直到轮次终止事件发生。
- `stream.tagVisibility`：流式事件中各标签名称对应布尔可见性覆盖设置的记录。
- `runtime.installCommand`：可选的安装命令，用于在引导 ACP 运行时环境时执行。

---

## <a id="wizard"></a> 向导

CLI 引导式设置流程（`onboard`、`configure`、`doctor`）的行为和元数据：

```json5
{
  wizard: {
    accessMode: "full",
    appRecommendations: true,
    lastRunAt: "2026-01-01T00:00:00.000Z",
    lastRunVersion: "2026.1.4",
    lastRunCommit: "abc1234",
    lastRunCommand: "configure",
    lastRunMode: "local",
    securityAcknowledgedAt: "2026-01-01T00:00:00.000Z",
  },
}
```

- `wizard.accessMode`：在引导式入门开始时选择的发现授权。`"full"`（推荐）允许设置流程自动查找 AI 应用、密钥和本地运行时；`"guarded"` 会让设置流程在查找周边信息前先询问一次，并提供手动配置选项。

- `wizard.appRecommendations` 默认为 `true`。将其设置为 `false`，可在引导式或经典入门过程中禁用已安装应用推荐，并阻止 Gateway 访问 `device.apps`。Node 主机仍需启用单独的、默认关闭的已安装应用共享标志，之后才会发布该命令。

---

## <a id="bridge-(legacy%2C-removed)"></a><a id="bridge-legacy-removed"></a> 桥接（旧版，已移除）

当前版本不再包含 TCP 桥接。节点现在通过网关 WebSocket 连接。`bridge.*` 键不再属于配置模式（在移除之前校验会失败；`openclaw doctor --fix` 可清除未知键）。

<Accordion id="legacy-bridge-config-historical-reference" title="旧版桥接配置（历史参考）">

```json
{
  "bridge": {
    "enabled": true,
    "port": 18790,
    "bind": "tailnet",
    "tls": {
      "enabled": true,
      "autoGenerate": true
    }
  }
}
```

</Accordion>

---
