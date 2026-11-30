---
summary: "操作员帮助方法、执行批准和代理交付回退"
read_when:
  - "在网关顶部构建操作员界面"
  - "解决客户的执行批准问题"
  - "请求代理运行外向交货"
title: "网关协议操作方法"
sidebarTitle: "操作方法"
doc-schema-version: 1
---

操作员客户端代表人员调用的方法：帮助程序读取、执行批准决议以及代理运行的交付行为。

## <a id="operator-helper-methods"></a> Operator 辅助方法

- `commands.list`（`operator.read`）获取某个 agent 的运行时命令清单。
  - `agentId` 可选；省略后读取默认 agent 工作区。
  - `projectId` is optional and only valid without `sessionKey`. It previews
    the skills of a registered project selected before a session exists. The
    Gateway reads that project's `skills/` and `.agents/skills/` only when the
    client could create a session there for the agent, including sandbox
    containment; otherwise the agent catalog is returned unchanged.
  - `scope` 控制主 `name` 所指向的界面：`text` 返回不带前导 `/` 的主文本命令令牌；`native` 和默认的 `both` 路径在可用时返回 provider 感知的原生命令名称。
  - `textAliases` 携带准确的斜杠别名，例如 `/model` 和 `/m`。
  - `nativeName` 携带 provider 感知的原生命令名称（如果存在）。
  - `provider` 可选，仅影响原生命名以及原生插件命令的可用性。
  - `includeArgs=false` 会从响应中省略序列化的参数元数据。
- `tools.catalog`（`operator.read`）获取某个 agent 的运行时工具目录。响应包括分组工具和来源元数据：
  - `source`：`core` 或 `plugin`
  - `pluginId`：当 `source="plugin"` 时的插件所有者
  - `optional`：插件工具是否为可选工具

  A tool provided by a plugin can stay in a built-in section, such as Memory. Its `pluginId` identifies the plugin that provides it; the section does not determine ownership.

  Plugin discovery yields between registrations so other Gateway requests can
  progress while the catalog loads. An individual synchronous plugin callback
  still blocks for its own duration.

- `tools.effective` （`operator.read`） 获取会话的预期工具预览。
  - 必须提供 `sessionKey`。
  - 网关在服务端从会话中派生可信的运行时上下文，而不是接受调用方提供的身份验证或传递上下文。
  - The response is a session-scoped server-derived projection from saved
    settings, including core, plugin, channel, and already-discovered MCP
    server tools. It is not the exact tool inventory of an active run: run
    authority, credentials, discovery, and final run policy can change which
    tools are offered. Absence from this preview does not establish that a tool
    is disabled, and inclusion does not guarantee execution access.
    See [Codex pre-turn verification](/plugins/codex-harness/commands#verify-tool-access-before-a-codex-turn)
    for supported checks and their limits.
  - 投影可以在刷新时使用缓存的库存。未保存的 UI 编辑不是输入，并且保存的或运行时的更改可能不会立即显示。
  - Managed sessions using an OpenClaw tool runtime can include the GitHub
    identity and publication tools when saved tool policy permits, without
    waiting for credential discovery. ACP and unsupported runtimes do not
    acquire them. GitHub action descriptions mark
    sandbox-dependent actions as conditional: the preview does not prepare a
    workspace, inspect credentials, or grant publication or merge authority.
    Codex-specific exclusions apply when Codex is the selected runtime; switching
    runtimes selects the matching GitHub preview instead of reusing the other one.
    Older Codex plugins without preview metadata omit these two rows with an
    update notice; other tools remain visible and execution access is unchanged.
  - A 保存的 `toolOverrides.webSearch=false` 不包括核心 `web_search`。更改此覆盖会选择匹配的预览，而不是重用其他状态的缓存库存。
  - Saved sandbox policy filters both core tools and warm MCP catalogs. A session
    that requires a sandbox keeps that policy even when local sandbox mode is
    off. A matching active remote-exec placement also applies sandbox policy.
    Previewing tools does not provision a sandbox or grant execution authority.
  - 对 MCP 而言，`tools.effective` 是只读的：它可以通过最终工具策略投影温会话 MCP 目录，但不会创建 MCP 运行时、连接传输层或发出 `tools/list`。如果不存在匹配的温目录，响应可能会包含诸如 `mcp-not-yet-connected`、`mcp-not-yet-listed` 或 `mcp-stale-catalog` 之类的通知。
  - 有效工具条目使用 `source="core"`、`source="plugin"`、`source="channel"` 或 `source="mcp"`。
- `tools.invoke`（`operator.write`）通过与 `/tools/invoke` 相同的网关策略路径调用一个可用工具。
  - 必须提供 `name`。`args`、`sessionKey`、`agentId`、`confirm` 和 `idempotencyKey` 可选。
  - 如果同时提供了 `sessionKey` 和 `agentId`，解析出的会话 agent 必须与 `agentId` 匹配。
  - Owner-only 核心包装器（例如 `cron`、`gateway` 和 `nodes`）需要 owner/admin 标识 （`operator.admin`），即使 `tools.invoke` 本身是 `operator.write`。
  - Configured MCP tools are invocable by their `<server>__<tool>` name on a
    private per-call MCP runtime, with `source="mcp"` in the response; see
    [Configured MCP tools](/gateway/tools-invoke-http-api#configured-mcp-tools).
  - 响应是一个面向 SDK- 的信封，其中包含 `ok`、`toolName`、可选的 `output` 和键入的 `error` 字段。批准或策略拒绝会在有效负载中返回 `ok:false`，而不是绕过网关工具策略管道。
- `skills.status`（`operator.read`）获取某个 agent 可见的技能清单。
  - An agent-prefixed `sessionKey` selects that agent's workspace. If you also
    pass `agentId`, it must match. Omit both to read the ambient agent's workspace.
  - 响应包括资格、缺失要求、配置检查以及经过清理的安装选项，不会暴露原始机密值。
- `skills.files.get({ agentId?, path })` (`operator.read`) reads the current
  `SKILL.md` of an installed skill. `path` is absolute, home-relative, or relative
  to the selected agent's workspace; it must match a discovered skill. The
  response contains `path`, `name`, and full UTF-8 `content`. Reads stay inside
  that skill's directory and use the configured skill-file byte limit. Unknown
  agents, unavailable files, paths outside the installed inventory, and oversized
  files return `INVALID_REQUEST`. The method does not read arbitrary host files.
- `skills.categories`, `skills.search`, and `skills.detail` (`operator.read`) return ClawHub
  discovery metadata. `skills.detail({ slug, version? })` accepts the publisher-qualified
  `installRef` from search and reads that release's card and scan summary. See
  [Skill registry details](/gateway/protocol/operator-methods#skill-registry-details).
- `skills.upload.begin`、`skills.upload.chunk` 和 `skills.upload.commit`（`operator.admin`）会在安装私有技能归档之前暂存它。这是面向受信任客户端的独立管理员上传路径，不是常规的 ClawHub 技能安装流程；除非启用 `skills.install.allowUploadedArchives`，否则默认禁用。
  - `skills.upload.begin({ kind: "skill-archive", slug, sizeBytes, sha256?, force?, idempotencyKey? })` 创建一个绑定到该 slug 和 force 值的上传。
  - `skills.upload.chunk({ uploadId, offset, dataBase64 })` 在准确的解码偏移处追加字节。
  - `skills.upload.commit({ uploadId, sha256? })` 验证最终大小和 SHA-256。提交只会完成上传，不会安装技能。
  - 上传的技能归档是包含根目录 `SKILL.md` 的 zip 归档。归档的内部目录名称不会选择安装目标。
- `skills.install`（`operator.admin`）有三种模式：
  - ClawHub 模式：`{ source: "clawhub", slug, version?, force? }` 将技能文件夹安装到默认 agent 工作区的 `skills/` 目录中。
  - 上传模式：`{ source: "upload", uploadId, slug, force?, sha256?, timeoutMs? }` 将已提交的上传内容安装到默认 agent 工作区的 `skills/<slug>` 目录中。slug 和 force 值必须与原始的 `skills.upload.begin` 请求匹配。除非启用 `skills.install.allowUploadedArchives`，否则会被拒绝；此设置不影响 ClawHub 安装。
  - 网关安装器模式：`{ name, installId, timeoutMs? }` 在网关主机上运行声明的 `metadata.openclaw.install` 操作。旧版客户端可能仍会发送 `dangerouslyForceUnsafeInstall`；此字段已弃用，仅为协议兼容而接受，并会被忽略。请使用 `security.installPolicy` 处理由 Operator 所有的安装决策。
- `skills.update`（`operator.admin`）有两种模式：
  - ClawHub 模式会更新默认代理工作区中安装的一个跟踪的 slug 或所有跟踪的 ClawHub。替换技能目录（其安装的文件不再与记录的安装摘要匹配）的更新将被拒绝； `details.results` 中的每项技能失败带有 `code: "force_required"`。无论如何，使用可选的 `force: true` 参数重试以替换此类技能。
  - 配置模式修改 `skills.entries.<skillKey>` 值，例如 `enabled`、`apiKey` 和 `env`。

### <a id="models.list-views"></a><a id="models-list-views"></a> `models.list` 视图

`models.list` 接受可选的 `view` 参数 （`src/agents/model-catalog-visibility.ts`）：

- 省略或使用 `"default"`：如果配置了 `agents.defaults.modelPolicy.allow`，响应就是允许的目录，其中包括针对 `provider/*` 条目的动态发现模型。否则，响应就是完整的网关目录。
- `"configured"`：一个紧凑的目录，还保留当前模型控件的配置默认值和回退。这些元数据行不一定允许手动选择。与 `provider/*` 匹配的已发布行仍包含在内。如果没有允许列表，已配置和经过身份验证的行仍然可见。
- `"provider-config"`：由来源编写的 `models.providers.*.models` 清单，独立于选择器允许列表。行中包括公开的模型能力和路由感知的可用性，但省略 provider 端点、身份验证材料以及运行时请求配置。
- `"all"`：完整网关目录，绕过`agents.defaults.modelPolicy.allow`。用于 diagnostics/discovery UI，而不是普通模型选择器。

在 `"provider-config"` 视图之外，[ 推荐模型为其提供者列出 ](/concepts/recommended-models) 名称的行带有 `recommended: true`。每个提供程序的推荐行按列表顺序排列在其他行之前，在会话选定的模型之后。选择器可以折叠“所有模型”控件后面的剩余行。

在连接 `caps` 中通告 `model-selection-policy` 的客户端会在每个 `models.list` 行上收到 `manualSelectionAllowed`。同样的事实也出现在其最初的 `models.snapshot` 中。仅在导出手动选择时使用 `false` 过滤行；保留当前模型功能和准备情况的完整目录。范围内配置的读取还保留当前会话模型的已知元数据，而不更改其选择或授予权限。

该事实与 `available` 无关，并且不授权会话写入。当选择模型时，服务器会再次检查当前策略。无盖连接保留了之前的行形状。通用客户端库不选择加入：转发有能力的连接的代理必须支持其协商的行形状，或者为较旧的封闭模式使用者使用无上限上下文。

Ordinary requests read the published catalog while the owner acquires native
inventory in the background. If the owner is not
published yet, the request reports that the model catalog is not ready. A result
whose owner becomes stale during projection is rejected with `UNAVAILABLE`,
`retryable: true`, and `retryAfterMs: 0`. The Control UI shares one retry across
catalog consumers, retaining cancellation and any explicit request deadline.

- `preparedOnly: true` and the `"provider-config"` view do not request native
  inventory acquisition.
- `refresh: true` 在读取新发布的一代之前请求提供者获取。并发刷新共享所有者构建。失败的采集保留兼容行并报告其 `providerOutcomes`；成功的空收购仍然是空的。
- `provider: "<id>"` 通过捕获的提供者别名过滤发布的结果。未知提供商 ID 返回 `INVALID_REQUEST` 以及被拒绝的 ID。忽略过滤器或运行 `openclaw models list --all` 以列出模型及其提供商 ID。
- Rows include `contextWindow` (the model's maximum) and the effective
  `contextTokens` budget when those values are known, so pickers can show the
  active budget without session metadata.
- `includeDetails: true` also includes available input modalities and a `local`
  endpoint classification. It does not expose endpoint URLs, headers,
  credentials, costs or runtime request parameters.

An unchanged catalog renewal emits `chat.metadata.changed` with
`modelCatalogChanged: false` and `modelCatalogStatusChanged: true`. The Control UI
refreshes only cached receipts that still contain `pendingProviders`; settled
catalogs remain reusable. Inventory, availability, and account changes still
invalidate affected catalogs. Agent-specific metadata publications include
`agentId`, so other agents retain their catalog and auth receipts. Configuration,
plugin, and owner replacement changes still invalidate all agents. Discovery
settlements can accompany scoped changes as a separate pending-only notification.

The Control UI shares the initial `models.snapshot` with matching configured
catalog readers. If bootstrap does not deliver it within one second, readers
fall back to `models.list`. A late bootstrap snapshot can still settle a pending
read, but cannot overwrite a completed fallback result. This wait precedes
the ordinary per-RPC timeout; explicit refreshes and sub-second timeout budgets
bypass it. Cached catalogs, including pending discovery results,
remain reusable until a catalog or session-model change invalidates their scope
or a reported cooldown expires. A different session or account requires its own
projection; returning to a cached scope does not fetch it again.

对于对话选择器，传递 `sessionKey` 来读取会话的已保存代理和已保存帐户选择。冲突的 `agentId` 被拒绝。查看者的当前帐户默认值不会替换已保存会话的选择。对于新草稿，`authProfileId` 预览由具有 `operator.read` 访问权限的已识别调用者拥有的保留帐户。它不保存帐户默认值。 `sessionKey` 和 `authProfileId` 是互斥的。

已保存的会话元数据和草稿预览在不相关的会话创建和写入中保持最新状态。在发布之前，网关会重新检查所选会话的身份和保存的元数据、运行时配置和当前访问权限。重新创建具有相同会话事实的行不会使读取无效。当元数据输入和访问事实保持不变时，`chat.metadata` 还允许对所选行进行标题、活动和普通首选项更新。帐户、模型、运行时、生命周期和访问权限更改仍然会使正在进行的元数据读取无效。

Session and identified-account results include `accountSelection` display facts
with the models. Collaborators do not receive another person's private account
locator. The `provider-config` view remains shared authored inventory and omits
account selection. `refreshFailures` identifies failed discovery scopes with
`acquisition: "provider" | "native"` and an optional `provider` identifier. The
provider is omitted when the acquisition scope is unknown or outside the requested
catalog view. These diagnostics never include raw errors, endpoints, credentials,
or account/profile identifiers and do not replace authentication outcomes. Clients
should retain usable model choices and distinguish a partially available catalog
from an empty one; older responses may have `refreshFailed` without diagnostics.
`refreshFailed: true` reports a failed acquisition while
compatible rows remain usable; recovery clears it. A successful empty catalog
remains empty.

The Gateway advertises `session-scoped-model-catalog` for this contract.
Before the first prepared metadata publication, `chat.metadata` and passive
`models.list` reads return `UNAVAILABLE` with `retryable: true` and a starting
message. Retry after startup progresses. Publication failures and retired metadata
owners remain errors; conversation startup still omits unavailable optional metadata.
`chat.metadata` remains available to legacy clients. Clients that read models
directly can pass `includeModels: false` to skip the duplicate catalog, account
selection, and runtime-selection projection. Commands and swarm availability
remain available. Compact responses include an opaque `revision`; pass it as
`ifRevision` on a later compact read to receive `unchanged: true` instead of
another command list. The revision describes prepared command and swarm facts.
The bundled Control UI reads these agent-scoped facts without a session or
account selection and retains them across session activity. Session-scoped model
results and full session rows can carry `sessionModelRevision`, an opaque token
for the saved model, account, runtime, and lifecycle inputs. The UI keeps its
catalog when that token matches; missing tokens and explicit `catalogChanged`
notifications retain an authoritative read. Shared catalog, auth, config, and
connection changes invalidate independently. Harness-owned, model-locked sessions
omit this token because their native owner can replace a private model binding
independently of the saved row. Native clients that also support older Gateways retain the default
request shape. Opening a conversation picker
performs a passive read, without a model-cache timer or implicit provider refresh.
Metadata refresh publishes model-owner facts without preparing every agent's
commands and model projections. Requests prepare their agent's metadata on demand;
a slow agent does not delay other agents. Retained commands and projections are
bounded and do not retain completed requests' session documents. Account selection
is projected for the current session even when its model catalog is shared.
Provider renewal with unchanged inventory and auth metadata preserves cached metadata
without broadcasting `chat.metadata.changed`. Discovery progress alone does not
invalidate metadata; catalog changes and `refreshFailed` transitions still do.
Discovery progress retires shared RPC response bytes without rebuilding metadata
or sending another client broadcast.
Shared model or account replacement still gates these reads, and history
uses only already-prepared catalogs without starting or waiting for preparation.
The Models settings page uses `preparedOnly: true` for its initial load, then
requests `refresh: true` the first time a primary, utility, or fallback model
picker opens for the current core-data snapshot. Pending opens share that page's request; completed reopens read the
current published catalog without acquiring providers again. Explicit **Retry**
requests a new acquisition. Replacing core settings data, the page, agent, or
Gateway resets this request state. Core data reloads after configuration changes,
so the next picker open can discover models from newly configured providers.
Usable choices remain available when refresh fails.
This replaces the former five-minute automatic refresh policy; elapsed time alone
does not make a reopened Settings picker refresh. The Gateway shares concurrent
provider acquisition.

`preparedOnly: true` 和 `refresh: true` 保持互斥。

WebSocket 调度程序在合格的人员连接之间共享相同的 `cron.list`、`cron.status`、`sessions.list`、`models.list` 和 `chat.metadata` 响应。每个请求仍然检查自己当前的权限。共享密钥将用户和配置文件身份、范围、客户端功能和请求参数（包括代理、会话和帐户选择）分开。显式模型刷新、合成调用者和会话可见性受限的 cron 读取不会共享。会话、cron 和模型元数据广播会在客户端重新获取之前取消相关响应。配置、访问和会话行修订也可以避免重用。这些方法目前使用一秒绝对上限；这限制了不发布广播的个人模型元数据更改。这不会添加客户端轮询或提供程序刷新。会话目录和工作板读取不使用此响应共享所有者。

正在运行的 cron 所有者保留不可变的作业读取视图和聚合状态，直到提交的修订、加载的存储替换或调度程序突变更改它们。每个列表请求仍然应用其当前的可见性过滤器。交付预览保留其会话和配置依赖性；单独的 cron 修订并不能使它们可重用。被动 cron 读取器保留其存储刷新行为。

网关将这些已发布的读取和详细信息控件通告为 `published-model-catalog`。需要此合同的客户必须在发送新字段之前检查能力；较旧的网关需要更新或重新启动，而不是静默本地回退。模型 CLI 对 `models list` 和 `models list --refresh` 使用此合同。

## <a id="skill-registry-details"></a> 技能注册表详细信息

`skills.categories({})` reads `GET /api/v1/skills/-/categories` from the configured
ClawHub registry. It returns `{ categories: [{ slug, label, description?, icon? }] }` in registry order.
A registry without this endpoint (HTTP 404) returns an empty category list; other
registry failures are errors. Clients can check whether the Gateway advertises
`skills.categories` before offering category filters.

`skills.search({ query?, category?, cursor?, limit? })` returns
`{ results, nextCursor? }`. The optional `limit` is 1–100.

| Request                          | Registry read                                                        |
| -------------------------------- | -------------------------------------------------------------------- |
| No query or category             | Existing cross-source trending feed (`/api/v1/trending?kind=skills`) |
| Category only                    | Native skills listed by `/api/v1/skills?category=<slug>`             |
| Text, optionally with a category | `/api/v1/search?q=<text>` with the selected `category`, if any       |

Trending results can include `categories`, an array of registry category slugs.
Use `skills.categories` for their display labels. When a row has no membership
metadata, keep it in the ranked feed without assigning it a category.

Pass the returned opaque `nextCursor` back as `cursor` with the same browse filter
for the next page. No cursor means there is no next page. Text search is not
paginated. A failed or unavailable category filter never retries as unfiltered
discovery.

请求详细信息时，请使用 `skills.search` 中的确切 `installRef`。例如：

```json
{ "slug": "@example-publisher/example-skill", "version": "1.2.0" }
```

省略 `version` 将选择最新发布的版本。响应保留`skill`、`latestVersion`、`metadata`和`owner`，并添加`registry`、`source`、`installRef`和`selectedRelease`。 `latestVersion` 和 `metadata` 始终描述列表的最新版本； `selectedRelease`、`card` 和 `security` 描述了请求的版本。发行商和版本不匹配永远不会替代其他技能或版本。

当 `status` 为 `available` 时，`card` 包含完整的卡片文本。否则它有 `status: "unavailable"` 和 `reason`。 `security` 报告 `scanStatus`、`hasWarnings`、`hasScanResult` 以及任何扫描时间、摘要或 VirusTotal URL。丢失的扫描显然不可用。可选的释放或卡故障使基本列表元数据可读并显示在受影响的部分或 `warnings` 中。

`requirements` 报告最新版本的注册表设置项、操作系统和系统（如果可用）。其 `scope: "registry-setup"` 和 `note` 解释说设置密钥结合了环境和配置要求，不包括二进制要求。旧版本的结构化要求不可用，因为 ClawHub 仅发布最新的这些事实。这些是注册声明，而不是对当地代理资格的检查；使用 `skills.status` 进行本地要求和配置检查。

`downloadability` 与卡可用性、列表可见性和扫描结果无关。缺失或删除的版本为 `unavailable`；其他技能版本是 `unknown`，因为 ClawHub 未发布确切版本工件可用性断言。这两种状态都有一个原因。安装仍然执行自己的解析、完整性和策略检查。

外部 `skills-sh:` 参考仍然仅供安装。 `skills.detail` 拒绝它们，而不是返回具有相同 slug 的本机注册表技能。

## <a id="exec-approvals"></a> Exec 批准

- 当 Exec 请求需要审批时，网关会广播 `exec.approval.requested`。
- Operator 客户端通过调用 `exec.approval.resolve`（需要 `operator.approvals`）来完成处理。
- 对于`host=node`，`exec.approval.request`必须包括`systemRunPlan`（准备好的`argv`/`cwd`/`rawCommand`/session元数据）。缺少 `systemRunPlan` 的请求将被拒绝。
- 批准后，转发`node.invoke system.run`调用重用，存储`systemRunPlan`作为权威command/cwd/session上下文。
- 如果调用者在准备和最终批准的 `system.run` 转发之间对 `command`、`rawCommand`、`cwd`、`agentId` 或 `sessionKey` 进行变异，则网关将拒绝运行，而不是信任变异的有效负载。

## <a id="agent-delivery-fallback"></a> Agent 投递回退

- `agent` 请求可以包含 `deliver=true`，以请求出站投递。
- `bestEffortDeliver=false`（默认值）保持严格行为：无法解析的或仅限内部的投递目标会返回 `INVALID_REQUEST`。
- 当无法解析外部可交付路由时（例如 internal/webchat 会话或不明确的多通道配置），`bestEffortDeliver=true` 允许回退到仅会话执行。
- 最终 `agent` 结果可能包括请求交付时的 `result.deliveryStatus`，使用为 [`openclaw agent --json --deliver`](/cli/agent#json-delivery-status) 记录的相同 `sent`、`suppressed`、`partial_failed` 和 `failed` 状态。
