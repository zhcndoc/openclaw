---
summary: "使用类型化操作、本机页面和可替换的 Control UI 视图构建插件"
title: "功能插件"
read_when:
  - "您想要一个插件来添加本机 Control UI 页面或自定义工作区"
  - "您希望 UI 和代理工具具有相同的功能操作"
  - "您希望代理构建并提出本地插件工件"
---

功能插件可以拥有其后端操作及其 Control UI。它可以添加页面、导航、会话操作、面板、仪表板小部件和标题附件，或提供工作区、会话列表、编辑器、脚本和工具结果的替代品。

所有插件 API 均为 [experimental](/plugins/sdk-overview#api-stability)，包括此页面上的后端和浏览器合约。固定并测试您的 OpenClaw 主机版本。

本机 UI 在 Control UI 源中运行受信任的 JavaScript。仅从您信任的作者处安装它。本机模块共享登录操作员的网关权限：`host.request` 可以调用连接范围允许的任何方法，包括管理员的管理方法。当内容应与主机应用程序隔离时，请使用现有的沙盒仪表板小部件或 MCP 应用程序界面。

打开由连接的网关提供服务的 Control UI。原生插件资源需要相同的来源；连接到另一个网关的单独托管的 UI 无法加载它们，并解释要打开哪个 Control UI。

经过身份验证的本机 UI 还需要 HTTPS 或浏览器信任的环回 URL，例如 `http://127.0.0.1:18789/`。 LAN 地址上的普通 HTTP 可以配对和使用仪表板，但无法发送用于本机资产的安全 cookie。插件页面解释了如何切换到 HTTPS/Tailscale Serve 或 localhost；后端操作仍然可用。

## <a id="enable-custom-plugin-ui"></a> 启用自定义插件 UI

Native browser UI is available by default for enabled plugins, including
user-installed and local development plugins. There is no Custom plugin UI
Labs switch. Install and enable only plugins you trust: their browser code runs
inside the Control UI with each signed-in viewer's Gateway permissions.
Plugin details list declared UI contributions under **Extensions**, with a short
description of what each adds and where it appears. Existing enable reviews
disclose a native UI entry when the inspected manifest declares one. Catalog
install surfaces explain that plugin code may include native UI when that
metadata is not available yet.

The existing config key remains an advanced opt-out. To disable native browser
code from user-installed plugins, set:

```json5
{
  gateway: {
    controlUi: {
      experimental: { customPlugins: false },
    },
  },
}
```

The historical `experimental` path is retained for configuration compatibility,
not as a Labs requirement. On upgrade, an existing explicit `false` stays off;
`true` and an omitted key allow native UI. No migration or config rewrite is
required. Remove the explicit `false` or set `true` to restore the default.

Changes apply without restarting the Gateway, and connected Control UI pages
refresh their plugin views automatically. Disabling native UI prevents new
loading and removes its views. Reload browser tabs to clear JavaScript that
already ran. This does not uninstall plugins or disable their backend
operations, tools, or services. Ordinary plugin APIs, sandboxed dashboard
widgets, and MCP Apps are unaffected.

Native UI shipped with OpenClaw remains available for enabled bundled plugins,
including Workboard, even with the advanced opt-out. OpenClaw determines bundled
status from the loaded plugin's origin, not its name or a manifest claim. A
separately installed copy follows the user-installed plugin policy.

## <a id="create-a-feature-plugin"></a> 创建功能插件

The generated plugin’s native browser views are available once it is installed
and enabled; no Labs opt-in is needed.

```bash
openclaw plugins init draft-review --name "Draft Review" --type feature
cd draft-review
npm install
npm run build
npm run validate
openclaw plugins install .
```

入门插件包括草稿分析操作、代理工具、本机页面和作曲家替换。从 Control UI 侧边栏打开草稿审阅，或打开 **Plugins → 高级 → 自定义 UI** 并选择草稿编辑器。选择内置来恢复视图。替换选择属于当前浏览器运行时；它不是持久性配置设置。

自定义控件是 **Plugins → Advanced** 中的第一部分。如果工作区替换隐藏了导航，请打开 Control UI 底座 URL 下的 `/settings/plugins?tab=advanced` 选择内置；插件设置始终使用内置工作区。

该项目有3个公共SDK导入：

| 导入                                 | 用途                                                                                          |
| -------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `openclaw/plugin-sdk/feature-contract` | 共享操作模式、类型化客户端和事件订阅；浏览器安全。                  |
| `openclaw/plugin-sdk/feature-plugin`   | 将后端实现注册为会话操作、可选代理工具和命令适配器。 |
| `openclaw/plugin-sdk/control-ui`       | 本机浏览器激活、主机功能、贡献类型和组件安装。          |

浏览器代码拥有其 DOM 并捆绑其框架依赖项。它不导入 Control UI 内部结构或返回主机框架的模板。

For plugin-owned messages, `translateControlUiMessage(messages, locale, key, params?)`
from `openclaw/plugin-sdk/control-ui` performs synchronous dotted-key lookup and
string interpolation. The `messages` callback returns the plugin's nested string
dictionary for a locale, or `undefined`. Missing keys fall back to `en`; empty
strings stay empty, and non-string results return the key. Word placeholders such
as `{name}` use the optional string parameters; unresolved placeholders stay intact.
The helper does not load catalogs, select a locale, or retain state. Keep those
responsibilities, including reactive reads and lazy translation assets, in the plugin.

## <a id="define-operations-once"></a> 定义操作一次

`defineFeatureContract` 使用 TypeBox 输入和输出模式声明命名查询和操作。 `defineFeaturePlugin` 通过 `setup(api, events)` 实现它们，并在现有插件会话操作传输上注册每个操作。查询需要`operator.read`；操作需要 `operator.write`。

具有 `tool` 声明的操作还会注册代理工具。可选的命令适配器解析实际的命令上下文并格式化结果。处理程序接收可区分的调用上下文：`source` 是 `session-action`、`tool` 或 `command`，以及该表面的原始上下文。工具策略、经过身份验证的命令处理和网关范围检查仍归其现有执行路径所有。

Operation count is not tool count: a custom UI can use many typed session
actions without exposing them to the agent. Contracts have no operation-count,
tool-count, or declared event-type cap. Operation and event IDs, schemas, bounded
JSON payloads, and authorization checks still apply.

OpenClaw logs advisory warnings when plugin registration or an embedded turn's
tool preparation takes more than five seconds, and when a session's effective tool
catalog exceeds 64 tools. These are diagnostic thresholds, not capacity limits.
Catalog warnings are deduplicated by session and catalog; Code Mode and deferred
discovery can expose fewer tool definitions to the model than the catalog holds.

For session actions, thrown handler errors return `ok: false` with code
`OPERATION_FAILED` and the error's message (or stringified thrown value), limited
to 2,000 UTF-16 code units without splitting surrogate pairs. Blank messages use
`Feature operation failed`. Validation failures retain `INVALID_INPUT` or
`INVALID_OUTPUT`. `createFeatureClient.invoke` rejects with the returned message.
Use caller-safe error messages: stacks, causes, and other error fields are not
included. Tools and commands retain their existing error handling; the Gateway
still masks uncaught errors from directly registered session actions.

在浏览器视图中使用 `createFeatureClient(contract, context.host)`：

```typescript
const feature = createFeatureClient(contract, context.host);
const report = await feature.invoke("analyze", { text: "A draft to inspect" });
context.signal.throwIfAborted();
output.textContent = `${report.words} words`;
```

For a large contract, keep schemas out of the browser bundle with a small
descriptor checked against `FeatureClientContract<typeof contract>`. Import the
canonical contract as a type, include its `pluginId` and every operation's
`kind`, and pass the canonical type explicitly:

```typescript
import type { FeatureClientContract } from "openclaw/plugin-sdk/feature-contract";
import type { contract } from "./contract.js";

const browserContract = {
  pluginId: "writing",
  operations: { analyze: { kind: "query" } },
} satisfies FeatureClientContract<typeof contract>;

const feature = createFeatureClient<typeof contract>(browserContract, context.host);
```

The canonical contract still supplies input, output, and event types. The
backend continues validating schemas and authorizing operations; the browser
descriptor only supplies routing and query-watch metadata.

后端输入、输出和事件被验证为有界 JSON。也在模式中定义有意义的限制。使用插件现有的运行时和存储 API 来实现持久状态和服务。

对于更改数据，请在合约中声明事件，并在插件服务启动后通过 `events` 参数发出它们。客户端可以使用 `feature.on(...)` 订阅或使用 `feature.watch(query, input, options)` 最初、指定事件之后以及重新连接之后请求最新快照。 `watch` 需要 `onChange` 和 `onError`，返回处置器，并在较新的刷新或视图处置后拒绝过时的结果。它不进行轮询。

## <a id="contribute-and-replace-views"></a> 贡献和替换视图

从浏览器条目导出 `defineControlUiPlugin({ id, activate(host) })`。它的 id 必须与插件清单匹配。通过`host.ui`注册捐款；每个注册都会返回一个处理程序。

| 登记                            | 主机安置                                                                                                                          |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `registerPage` 和 `registerNavigation` | 插件拥有的路线和侧边栏目标。                                                                                           |
| `registerAction`                        | Composer、标题或会话菜单操作。可选的 `resolve` 函数提供当前标签、隐藏状态和禁用状态。 |
| `registerPanel`                         | 会话面板。                                                                                                                         |
| `registerAccessory`                     | 会话标头内容。                                                                                                                 |
| `registerInlineView`                    | Data-populated native views in the chat transcript.                                                                                     |
| `registerWidget`                        | 本机仪表板小部件视图。                                                                                                          |
| `registerReplacement`                   | `workspace`, `session-list`, `composer`, `transcript`, `tool-result`, or `run-failure-feedback`.                                        |

The `run-failure-feedback` replacement occupies only the feedback action beside
an existing terminal run failure. Its props are `{ sessionKey, agentId, runId,
repeatCount }`; `runId` identifies the displayed failed run, not the currently
running reply. The host preserves the original error details, copying, and
recovery controls. The built-in failure row has no feedback action, so no
replacement, a disabled plugin, or a failed mount shows nothing there, and
`context.mountDefault(container)` mounts nothing.

Plugins can render their own feedback actions and status receipts in this slot
without appending a transcript message or starting a model turn. Rendering the
slot does not establish reporting eligibility or authorize a report: keep
classification, privacy checks, durable idempotency, delivery state, and any
report submission in the plugin's backend. Changing the agent, session, or
failed run retires the view and its host handles. Check `context.signal` before
publishing an asynchronous result, and retain only verified report identifiers
and links.

Panels can supply an optional `icon` with a fixed host icon-registry name, such as
`bookOpenText`, `barChart`, `activity`, or `terminal`:

```typescript
host.ui.registerPanel({
  id: "activity",
  label: "Activity",
  icon: "activity",
  mount(container) {
    // Mount the plugin's panel content.
  },
});
```

The same icon appears in panel pickers and tabs, including mobile launchers.
Omitted or unknown names fall back to `plug`; URLs, raw SVG, and emoji are not
accepted as registry names. A plugin's [manifest-provided SVG](/plugins/manifest/surfaces#controlui-reference)
takes precedence over this per-panel choice. If that artwork cannot render, the
host uses the registered icon, or `plug` when no known icon was selected.

将导航项的 `parent` 设置为同一插件中的另一个导航项 ID，以在父目标或子目标处于活动状态时显示其嵌套；子项仅在固定时显示为顶级条目。设置`defaultVisible: false`在**Customize**中提供一个项目，并在注册后调用`host.ui.pinNavigation(id)`以附加普通保存的侧边栏引脚。对于未知或已固定的 ID，固定是无操作的；为用户操作（例如创建）调用它，而不是在每次目录刷新时调用它，因此稍后的手动删除将保持删除状态。

导航项可以为 `actions` 提供 `id`、`label`、可选的 `icon` 和 `destructive` 标志以及 `run` 回调。侧边栏可通过右键单击、**Shift+F10** 或焦点链接上的上下文菜单键打开这些操作，包括嵌套和固定条目。选择一个操作会关闭菜单； **Escape** 或外部单击可将其关闭。使用 `host.ui.isNavigationPinned(id)` 读取已保存的引脚，使用 `host.ui.unpinNavigation(id)` 将其删除；重复调用没有额外效果。插件选择提供哪些操作并拥有对破坏性操作的确认。

对于仪表板小部件，还要使用 `surface: "widget"` 注册后端 `api.session.controls.registerControlUiDescriptor`、相同的小部件 `id` 及其 `requiredScopes`。网关为当前连接的范围通告小部件类型；仅当通告其匹配的后端描述符时，本机视图才会呈现。

使用 `host.ui.openPanel("editor", { sessionKey, agentId })` 在会话旁边打开您注册的面板之一。省略会话将使用当前选定的会话。主机拥有导航和侧边栏演示，包括在安装会话窗格之前从插件页面打开。只能打开同一个插件注册的面板；保留的句柄随着其视图或激活而过期。

对于文档链接，请使用 `host.navigation.pageHref(...)` 构建指向已注册插件页面的链接。该页面可以解析其文档并通过目标会话调用 `openPanel`。这不会拦截普通文件链接或更改文件插件的所有权。

当插件拥有的状态更改操作或其他贡献的表示时，请使用 `host.ui.invalidate()`。命名空间自定义元素和带有插件 ID 的 CSS，因此独立捆绑的插件可以共存。

视图安装到 `HTMLElement` 中并接收 `context.host`、`props`、`signal`、`presented` 和 `mountDefault`。根据需要返回 `update`、`focus` 和 `dispose` 的对象。表面道具和演示更改通过 `update` 到达；使用`context.host.subscribe(...)`观察主机快照变化。当 `presented` 为 false 时，保持挂载状态的视图将保留其主机生命周期；用它来暂停视觉工作，同时保留状态。删除或处置视图会中止其信号并收回其主机句柄。异步工作后检查信号并释放`dispose`中的插件资源。

会话绑定视图和操作接收 `sessionKey` 和 `agentId`。发出会话请求时同时携带两者：应用程序选择的代理可以与视图的代理不同。更改该标识的任何一部分都会停用旧视图的句柄，包括保留的作曲家操作。当标题和编辑器操作的窗格停止显示时，它们也会退出。稍后返回该窗格可以执行新操作；它不会恢复先前调用的句柄。

A composer action's `run` context also receives `composer`, bound to the pane
that invoked it. `composer.draft` returns that pane's draft when read, and
`composer.setDraft(text)` replaces it. Both throw once the action's `signal`
aborts, so a retained handle never reads or edits the draft of a later session.
Header and session actions receive no `composer`.

```typescript
host.ui.registerAction({
  id: "shout",
  label: "Uppercase draft",
  placement: "composer",
  run({ composer }) {
    composer?.setDraft(composer.draft.toUpperCase());
  },
});
```

A composer action with a host icon-registry `icon` renders as a compact button in
the composer toolbar, after the attachment menu, with `label` as its accessible
name and tooltip. On mobile, open **+** and choose the plugin by name to see
its icon actions. The menu shows the [plugin icon](/plugins/manifest/surfaces#plugin-icon)
beside its name, or a plug if the artwork is unavailable. Composer actions
without an icon keep the text button above
the composer, as do icon actions beside a replacement composer. A composer
action's `resolve` receives the pane's current `draft`, so an action that needs
text can return `{ disabled: !draft.trim() }`; the host re-resolves as the user
types.

For work that produces a draft, such as rewriting, translating or shortening it,
call `composer.startTask({ title })`. The host shows one card above the input
that changes in place, so the composer never moves:

- **Working:** the title, an elapsed clock, **Cancel**, and the steps you report
  with `task.update({ steps, summary })`. The invoking action shows as pressed;
  clicking it again cancels. Cancel, a chat switch, or the action retiring aborts
  `task.signal`; stop your work when it aborts.
- **Proposal:** `task.propose(text, { title })` shows the text with **Use** (Tab)
  and **Dismiss** (Escape). Nothing changes and nothing is sent until the user
  accepts. Accepting replaces the draft as one editor step, so undo, or the
  receipt's **Undo**, restores the previous draft with its mentions. The promise
  resolves `"accepted"` or `"dismissed"`. Pass `insert: true` to replace the draft
  at once instead, with the same single undo step and **Undo** receipt; while
  dictation or a pending goal locks the editor, the proposal waits for **Use**.
  Pass `send: true` to insert and then send it as if the user pressed Enter, with
  the same admission and follow-up queueing; when the composer cannot send yet,
  the inserted draft stays unsent with its **Undo** receipt.
- **Failure:** `task.fail(message)` shows the message with **Dismiss** and **Try
  again**, which runs the action again.

`composer.propose(text, { title })` offers a draft without a working phase. A
replacement composer has no task card, so `startTask` throws and `propose`
rejects there; fall back to `setDraft` or report the error.

Work that outlives the card, such as a Gateway run, can show itself again when
the user returns to the chat. Give the action an `attach` handler: the host
calls it, with the same context as `run`, each time a built-in composer shows the
chat. Start a task again there (pass `startedAt` to keep the clock) and follow
the work, or return at once when there is none. Leaving the chat aborts the
action's `signal` and retires the card; keep the work going then, and stop it
only when the task's own signal aborts while `signal` has not, which is the user
pressing **Cancel**.

```typescript
host.ui.registerAction({
  id: "rewrite",
  label: "Rewrite",
  icon: "pencilSparkles",
  placement: "composer",
  async run({ composer }) {
    if (!composer) return;
    const task = composer.startTask({ title: "Rewriting your draft" });
    try {
      const text = await rewrite(composer.draft, task.signal, (steps) => task.update({ steps }));
      await task.propose(text, { title: "Rewritten draft" });
    } catch (error) {
      if (!task.signal.aborted) task.fail(error instanceof Error ? error.message : String(error));
    }
  },
});
```

替换可以通过调用`context.mountDefault(container)`来组成内置视图。当工作区替换想要保留内置聊天状态和会话所有者时，应使用此选项。 SDK 不会为完全独立的工作区公开单独的无头聊天服务。

作曲家替换接收当前草稿、准入状态、禁用原因以及标准 `setDraft`、`send` 和可选 `abort` 操作。使用这些操作而不是发出原始聊天 RPC。 `send()` 被接纳时解析为 `true`，被拒绝时解析为 `false`，或者本地命令或不提交时解析为 `undefined`。显示被拒绝的提交而不是清除草稿。当视图停止呈现时，Composer 操作就会退出，即使其 DOM 和主机生命周期仍然存在。再次呈现视图时，使用 `update` 提供的新操作；先前捕获的行动仍然退役。

### <a id="host-capabilities"></a> 主机能力

使用主机来共享应用程序行为：

| 能力              | 用途                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `agents`                | 代理快照、选择、范围和刷新。                                                               |
| `components`            | 主持人拥有的对话框、选择器和会话仪表板。                                                          |
| `connection`            | 当前连接和操作员能力。                                                                 |
| `dock`（可选）       | 使用 `openSession` 在当前页面旁边打开对话，关闭扩展坞，然后观察 `openSessionKey`。 |
| `navigation`            | 打开插件页面并构建其 URL。                                                                       |
| `request` 和 `onEvent` | 经过身份验证的网关请求和事件订阅。                                                       |
| `recoveryStorage` (optional) | Account-bound, tab-local recovery data for this plugin.                                                       |
| `sessions`              | 会话快照、独立查询、导航、创建和更新。                                    |
| `subscribe`             | 观察主机快照更改，包括停靠的会话密钥。                                              |
| `ui`                    | 注册、选择和使插件贡献失效。                                                        |

Use `host.recoveryStorage` for private retry drafts that must survive a view
remount. Version 1 provides `getItem`, `setItem`, `removeItem`, and
`assertCurrent`. It is absent or null until the Gateway resolves the authenticated
recovery owner. Include the agent and session identity in your local key. Storage
errors throw; an unavailable read does not mean no previous operation exists.
Captured handles stop working when the account, connection, plugin activation,
or view changes. Credential replacement, rejection, or forgetting an account
retires its stored data. Reconnect, acquire a new handle, and reauthorize the
server resource before restoring private content. Do not fall back to an
account-independent browser storage key.

`onEvent("session.message", listener)` listeners receive complete messages;
delivery begins once the Gateway confirms full-body delivery for this connection.
The host requests complete roster bodies when the first such listener registers
and releases that preference when the last listener is removed. Listeners
registered before connect include the preference in the initial handshake.
During runtime registration, bodyless roster frames already in flight still
update core UI consumers but are never delivered to plugin listeners. Other
event subscriptions are unchanged, and no reconnect is required.

会话和代理 `refresh()` 操作获取新快照并在失败时拒绝，因此插件可以显示错误并提供重试。 `host.sessions.rows` 是当前已过滤、分页的会话列表。 `host.sessions.refresh()` 保留该列表的过滤器。使用`host.sessions.observe(query, onChange)`维护独立的会话查询，无需替换。查询接受 `agentId`、`search`、`archived`（`true`、`false` 或 `"all"`）、`limit`、`configuredAgentsOnly`、`includeGlobal`、 `includeUnknown`、`excludeDock`、`includeDerivedTitles` 和 `includeLastMessage`。回调接收`{ result, loading, error }`，从当前快照开始；在数据可用之前，`result` 为空。结果包含 `sessions` 以及网关的 `hasMore`、`nextOffset` 和 `totalCount` 分页元数据。

Create a conversation with `host.sessions.create({ agentId, displayName?, label?,
surface? })`. `displayName` is a reusable display title; `label` is a unique
session label. For a conversation owned by a plugin page's dock, pass
`surface: "plugin-dock"`. This immutable creation-surface marker hides the
conversation from ordinary session lists without changing its human creator,
access, sharing, or sandbox rules. Rows expose `isDock` and `createdSurface`;
`createdVia` retains its ordinary operator provenance.
Independent host list queries exclude dock conversations by default; pass
`excludeDock: false` when deliberately including them.
The session key remains usable with `host.dock.openSession` and direct reads.

主机获取查询并通过会话事件、观察者恢复及其正常删除处理使其保持最新。 `observe` 返回 `{ refresh, dispose }`：调用 `refresh()` 进行显式重试，并在不再需要查询时调用 `dispose()`。快照中会出现错误，并且失败时显式刷新将被拒绝。查看处置也释放其查询；保留的句柄和未完成的刷新在生命周期结束后会被拒绝。

已过滤或不完整的列表中缺少行并不能证明会话已被删除。待删除还可以在分页元数据更改之前隐藏行。将 `{ sessionKey: row.key, agentId: row.agentId }` 传递到 `host.sessions.open`、`host.sessions.patch` 以及仪表板的 `session` 属性。携带返回行中的身份：原始 `global` 密钥属于其查询的代理，而不是当前选择或卡的指定代理。将未解决或不明确的搜索视为未知。当花名册更改时，会话操作演示会更新，并且操作在调用时会再次检查当前行。动作可以检查`session.hasActiveRun`；缺失值意味着活动尚不清楚。 `host.components` 从普通道具和 DOM 内容安装主机拥有的对话框、代理选择器、可搜索选择器和会话仪表板。每个组件返回`update`和`dispose`方法；主机保留权限检查、焦点处理和仪表板提供程序所有权。使用 `mountSelectPicker` 获取 `{ value, label, description? }` 选项、选定的 `value`、`accessibleLabel` 和 `onSelect` 回调的列表。对于 `searchable: true`，超过八个选项的列表会显示搜索字段。选择器匹配选项标签、值和描述。

### <a id="dock-a-conversation"></a> 对接对话

在提供停靠操作之前检查 `host.dock`。从安装视图中，使用 `context.host.dock.openSession({ sessionKey, agentId, label, context })` 打开插件页面旁边的命名对话。 `label` 提供停靠选项卡标题；可选的 `context` 是 `{ page, detail? }`，其中 `page` 可以是您的插件页面 ID，`detail` 包含字符串引用字段。

主持人重复使用主扩展坞的放置控件、聊天窗格、草稿和附件。页面导航使对话底座保持打开状态；结束插件激活会关闭激活仍然拥有的扩展坞。当 `host.dock.openSessionKey` 更改时，使用 `host.subscribe(...)` 刷新您的操作。有关替换、可见性、访问和上下文限制，请参阅 [dock 合约 ](/plugins/sdk-subpaths#control-ui-conversation-dock)。

## Inline views from tools

A native plugin can register a predefined inline component and return **data** for
it from a tool. The agent selects the tool and its arguments; it does not author
HTML, JavaScript, templates, or a component. This is native plugin UI, not a
sandboxed widget or MCP App.

Register the backend display contract and return its descriptor:

```typescript
api.session.controls.registerControlUiDescriptor({
  id: "incident-dashboard",
  surface: "inline",
  label: "Incident dashboard",
  requiredScopes: ["operator.read"],
  version: 1,
});

api.registerTool({
  name: "show_incident",
  label: "Show incident",
  description: "Show an incident dashboard.",
  parameters: {
    type: "object",
    properties: { incidentId: { type: "string" } },
    required: ["incidentId"],
  },
  async execute(_toolCallId, args: { incidentId: string }) {
    return api.inlineView(
      "incident-dashboard",
      { incidentId: args.incidentId },
      {
        version: 1,
        summary: `Showing incident ${args.incidentId}.`,
      },
    );
  },
});
```

The helper binds the canonical manifest plugin id (not the display name). It
returns ordinary text content containing the required nonblank summary, plus
`details: { pluginInlineView: { pluginId, viewId, version, payload, summary } }`.

Payloads must be plain JSON, at most **16 KiB of serialized UTF-8**. Summaries
are at most **4 KiB of serialized UTF-8 JSON**, keeping the complete result within nested tool
history limits. Store larger data in the plugin and pass an ordinary resource
id. The helper requires an explicit integer interface version from **1 to 65535**.
The native tool host binds the record to its originating invocation; model text,
arbitrary MCP results, and imported external JSON cannot claim that association.
Core checks bounded JSON, not plugin data semantics. Plugin code owns semantic
validation, and HTML-looking strings are not inspected or blocked by core.

In the browser entry, register the matching installed component:

```typescript
export default defineControlUiPlugin({
  id: "incident-tools",
  activate(host) {
    host.ui.registerInlineView({
      id: "incident-dashboard",
      version: 1,
      mount(element, context) {
        const heading = document.createElement("h3");
        heading.textContent = "Incident dashboard";
        element.append(heading);
        // Read context.props.payload and fetch the resource through context.host.
        return { dispose: () => heading.remove() };
      },
    });
  },
});
```

The host supplies `payload`, `toolCallId`, `toolName`, `sessionKey`, and
`agentId`. Payload fields cannot override that context. Each tool call owns
an independent view, keyed by its owning run and tool-call id; repeated receipt of the same
result does not add another instance. There is no in-place tool-driven update
protocol in this version. Use plugin-owned state and `host.ui.invalidate()`
for interactive state shared with another view.

- **Live:** the view appears as soon as its successful tool result arrives,
  after its summary, without waiting for the agent final reply or expanding
  tool details. Direct and nested Tool Search calls use their actual call identity.
- **History:** reload reconstructs the display from the stored descriptor,
  never by rerunning the agent or tool. Only rows near the scroll viewport mount
  components. Offscreen instances are disposed/aborted; a measured-height
  placeholder preserves scrolling while the row remains present. Virtualization
  can remove the entire row, and scrolling back may mount a new instance.
- **Availability:** the backend descriptor, browser registration, current viewer
  scopes, plugin enablement, and Custom plugin UI lab must still permit the view.
  Missing plugins/views, unsupported interface versions, loading, and activation
  failures preserve the saved summary. Availability is derived at presentation
  time; it is not stored or transferred in the record and never discards payload.
  Reinstalling a compatible renderer can display the same saved data without
  rerunning tools. No original caller privilege is inherited by a later viewer.
- **Errors:** a thrown mount/update error or `context.reportError?.(error)`
  retires that instance and offers **Retry plugin view**. A stale instance cannot
  report an error against its replacement. Handle ordinary action errors inside
  your component when a full remount is not appropriate.
- **Versioning:** the backend declaration, browser registration, and saved record
  must match exactly on plugin id, view id, and interface version. This version is
  independent of the plugin package version. Register versions 1 and 2 alongside
  each other to keep both histories displayable; each can reuse or adapt plugin
  code. Core never guesses the newest renderer from a schema, archives renderer
  bundles, or migrates payloads. Unversioned records do not mount native views.
- **Other surfaces:** text-only clients/model context receive the tool normal
  summary content; this feature does not force channel tool-progress delivery.
  Inline views are not dashboard pins or hosted/embed dispatch targets.

### Persistence and transfer

The canonical durable record is { pluginId, viewId, version, payload, summary }.
Native transcript storage and the native HTML session export retain it and its
host-bound invocation metadata, including when the plugin is absent. The HTML
export embeds the full session data, not executable plugin renderer bundles; it
does not mount native plugins itself or provide a general rich-session importer.

Control UI Markdown export and the native session-catalog/Beam mirror are
**minimal text exports**: they deliberately emit the saved summary, without the
component payload or mounting authority. Beam's current closed text protocol
and catalog text imports do **not** implement full-fidelity inline-view transfer.
External imports remain untrusted text and do not become authorized native views.

Both historical data policies are valid and plugin-owned:

- **Dynamic reference:** save an ordinary resource id and read fresh data when
  mounted. The incident example follows this policy. Historical loss, deleted
  resources, and changed server state are the plugin's responsibility.
- **Snapshot:** save self-contained bounded data for a historical display.

Core restores the saved reference/data with an explicitly compatible installed
renderer; it does not promise identical historical pixels or prohibit network
reads. Mounting may hydrate through plugin Gateway methods, but never reruns the
original tool or model.

### Inline plugin author responsibilities

Mounting must be repeatable display/read work. Do not acknowledge an incident,
submit a payment, or mutate a resource just because history was scrolled into
view. Mutations belong to an explicit click or the original authorized tool.
Release subscriptions, observers, and framework roots in `dispose`, and honor
`context.signal` after asynchronous work.

Native plugins run with the existing installation trust boundary and current
connection authority. The host does not add a sandbox, per-plugin RPC allowlist,
or generic HTML policing. Plugin authors own safe rendering: prefer
`textContent`/framework text interpolation for data. If your component uses
HTML, URL, script, or other executable sinks, validate/sanitize for that sink.
Never persist credentials, secrets, or bearer-capability references in a payload
or summary. On every backend request, authorize the **current viewer** against
resource/session ACLs; a saved resource id is not authorization.

See the runnable [incident example](https://github.com/openclaw/openclaw/tree/main/examples/inline-incident):
it reads current status, acknowledges through a scope-checked plugin Gateway
method on an explicit button click, and shares plugin state with a session panel
opened using both `sessionKey` and `agentId`.

## <a id="build-and-reload"></a> 构建并重新加载

`package.json` 将浏览器命名为 **source**：

```json
{
  "openclaw": {
    "extensions": ["./dist/index.js"],
    "controlUi": "./src/control-ui.ts"
  }
}
```

`openclaw plugins build` 将该源及其浏览器依赖项与插件的 `esbuild` 开发依赖项捆绑在一起。它在`dist/control-ui/<content-hash>/`下写入不可变的JavaScript和CSS，然后在`openclaw.plugin.json.controlUi`中发布它们的路径。失败的构建会使之前的清单和资产可用。 `plugins validate` 和 `plugins build --check` 检测过时的源、资产或生成的元数据。

主机运行时构建保持编写的根清单不变，并在 `dist/openclaw.plugin.json` 中发布其浏览器声明。生成的声明仅替换 `controlUi`；配置模式和激活仍然来自根清单。显式 `plugins build` 发布根声明并收回先前生成的指针。两种布局都保留相对于插件根目录的资源路径。

### <a id="solid-views"></a> 立体视图

本机插件视图支持 Solid 2。使用 `.tsx` 浏览器条目并将 `solid-js` 和 `@solidjs/web` 声明为插件的运行时依赖项，并具有匹配的版本。将 `@solidjs/compiler` 和 `esbuild` 添加到其开发依赖项中。将 `/** @jsxImportSource @solidjs/web */` 放在每个 Solid `.tsx` 文件中的导入之前。这个标准JSX pragma选择插件自己的Solid编译器；其他 JSX 文件保留 esbuild 现有的渲染器语义。构建器捆绑渲染器，主机不提供共享运行时。对于类型检查，设置 `jsx: "preserve"` 和 `jsxImportSource: "@solidjs/web"`。

框架中立视图合约保持不变：

```tsx
import { render } from "@solidjs/web";
import type { ControlUiView } from "openclaw/plugin-sdk/control-ui";
/** @jsxImportSource @solidjs/web */
import { createSignal } from "solid-js";

const mount: ControlUiView = (container, context) => {
  const [label, setLabel] = createSignal(context.props.label ?? "Ready");
  const dispose = render(() => <p>{label()}</p>, container);
  return {
    update(next) {
      setLabel(next.props.label ?? "Ready");
    },
    dispose,
  };
};
```

让一个渲染器负责每个容器的子级，并在视图结束时处理其根。 Solid 2 批次反应式写入；与现有所有者保持同步请求权限和突变防护。

### Packaged Settings presentations

A bundled presentation can render a host-owned Settings placement without
activating the plugin's runtime UI. Memory Core uses this for the Memory overview and indexed-search panel,
including when memory is off, another engine is selected, or the Gateway is offline.
Declare the placement alongside the built entry:

```json
{
  "controlUi": {
    "entry": "dist/control-ui/<content-hash>/index.js",
    "activation": "settings-only",
    "settingsViews": [
      {
        "section": "memory",
        "panel": "overview",
        "settings": {
          "plugin.memory-core.dreamingSchedule": { "label": "Dreaming schedule" },
          "plugin.memory-core.dreamingPhase.*": { "label": "Dreaming phase" }
        }
      },
      { "section": "memory", "panel": "memories", "settings": {} }
    ]
  }
}
```

#### Setting IDs

Each Settings view lists, in `settings`, every setting it draws: the setting ID and the
row's English title. A view that draws no setting may omit `settings`. A link to
`/settings/<page>#<setting-id>` then opens the page, scrolls to the row, and marks it, as it
does for core settings. Memory views live on `/settings/memory` and
`/settings/memory/memories`; a channel detail opens from
`/settings/channels?channel=<channel-id>`, for example
`/settings/channels?channel=whatsapp#plugin.whatsapp.linkedPhone`.

A setting ID continues a namespace the plugin owns:

- `channels.<channel-id>.` for a channel listed in the manifest's `channels`
- `plugins.entries.<plugin-id>.` for the plugin's own config
- `plugin.<plugin-id>.` for a UI-only name, such as a status the plugin shows as a setting

Use a config path when the row edits that config value and no other Settings row draws it.
A key ending in `.*` names one row per item: `plugin.nostr.profile.*` covers
`plugin.nostr.profile.about`. Labels are plain ASCII, at most 80 characters. An ID may
belong to only one view. Manifest loading rejects any other ID with an error that names it.

Rows drawn with the host components take the ID as a prop:
`context.components.mountRow(container, { setting: "plugin.memory-core.dreamingSchedule", title })`.
Rows that show a fact, a status, or an action instead pass `info: true`. `mountNavigation`
takes the same two props. The host throws when a row names a setting ID the manifest does
not declare for that view, so a plugin cannot draw another owner's setting. Rows drawn
with the plugin's own markup carry the ID as the row element's `id` and the
`data-settings-info` attribute for an information row. For bundled plugins,
`pnpm check:control-ui-setting-ids` requires every row to do one of the two and every
declared ID to be drawn exactly once.

The browser module exports `pluginId` and a `settingsViews` array of
`ControlUiSettingsView` from `openclaw/plugin-sdk/control-ui`. Each view declares
its `placement` and a `mount(container, context)` that returns `update(snapshot)`
and `dispose()`. Memory views support the overview and Memories panel. A channel plugin can instead declare
`{ "section": "channels", "panel": "detail", "channelId": "<owned-channel>" }` and export a
`ControlUiChannelSettingsView`. The channel must appear in the declaring manifest's `channels`.
These placements do not register arbitrary Settings routes.

The host supplies the selected Settings agent, engine ID, availability, optional installed-engine display label, connection
state, advertised Gateway methods, locale, shared Settings components, and bounded navigation. Authenticated
operator RPC remains trusted native UI authority, bound to the mounted view's
lifetime. A memory view stays mounted through a same-client reconnect: `connected` and
`connectionEpoch` arrive through `update(snapshot)`, and a reply to a request sent in an earlier
epoch rejects. Agent, engine, route, advertised method catalog, Gateway client, account or
recovery identity, and operator-access changes end the view; retained callbacks then reject.
An absent method catalog means the method is unavailable. The host keeps
routing, agent selection, engine decisions, and config writes; the plugin owns
its presentation, status requests, and indexed-memory search. Search and full-file
reads remain agent-scoped through the existing Gateway methods. Only an explicit
user action searches memory or probes embedding readiness.

A channel view receives status/account metadata, locale, connection state, and a
`presented` flag. Its draft belongs to the Channels page: closing or switching the
detail modal detaches its DOM without disposing the view. Same-client reconnects
retain the draft but retire in-flight requests. Gateway/client, channel owner,
plugin runtime, config owner, or administrator-access replacement ends the view.
Keep pending-operation identity synchronous and stop rendering hidden updates
until the view is presented again.

`context.mountConfig(container)` mounts the real host-owned channel schema editor;
its returned disposer releases that slot. `context.refresh(probe)` refreshes channel
status. The channel context's `request` accepts an account ID, relative path
segments, `PUT` or `POST`, a JSON body, and a caller cancellation signal. The host
encodes the path once under `/api/channels/<owned-channel>/<account>/`, retains
credentials, and checks connected administrator authority before dispatch, before
credential retry, and after consuming the response body. Plugins never receive
arbitrary credentialed URLs, headers, or tokens. A plugin may add its own operation
deadline, which also covers retries and response-body consumption. The context
returns parsed JSON plus HTTP status and a sanitized error message; backend route
validation and mutation authority remain unchanged.

The optional `login` capability connects a channel presentation to an existing
application-owned login flow shared with setup. Its snapshot exposes the current
message, QR image, connected state, and busy state; opaque login session keys stay
with the host. `start(force)` and `wait()` retain the setup account selection.
`captureLogout()` returns the selected account and a guarded logout callback;
capture it before awaiting the host's `confirm` dialog. Account or linked-state
changes, lost administrator access, replaced owners, and ended connection epochs
invalidate that callback. Closing the detail does not reset the shared login flow.
The host confirmation retains normal dialog admission and cancels when its view
or transport lifetime ends. Optional phone and duration formatters preserve the
host's locale conventions.

The normal plugin builder preserves this declaration. The Control UI build
loads it from the completed bundled distribution with the same package identity,
asset revision, and immutable JavaScript/CSS generation. A Settings-only entry
is excluded from runtime UI activation; existing `defineControlUiPlugin` entries
keep their required `activate(host)` contract.

Source-checkout `pnpm ui:build` and `pnpm ui:dev` prepare declared Settings
presentations through the same plugin builder before reading that distribution.
The dev server serves the validated generated JavaScript and CSS without runtime
plugin activation. Restart the dev server after editing plugin presentation
sources to rebuild their immutable generation.

### <a id="bundle-boundaries"></a> 束边界

该构建会发出 JavaScript 条目、可选的 CSS 和 JavaScript 块以用于延迟导入。内容哈希涵盖了整个生成过程，包括其块。 CSS 仍附在条目上；加载 JavaScript 块不会附加样式表。经过身份验证的引导程序会通告条目、样式表和静态 JavaScript 依赖项，以便浏览器可以在网关连接完成之前将它们一起预加载。激活仍然等待当前目录、资产授权和所有样式表；动态导入仍然是惰性的。在捆绑包中嵌入其他静态资源；任意文件都在此构建合同之外。导入必须可由 esbuild 分析：文字路径和支持的 glob 导入有效；未解析的动态导入、间接 `require` 调用和 `require.resolve` 被拒绝。导入验证检查树摇动后发出的块：可以删除未使用的依赖项加载器，但每个保留的浏览器导入必须解析为捆绑的块。每个资产限制为 4 MiB，整个插件浏览器版本的资产限制为 8 MiB 和 128 个资产。

具有预构建浏览器捆绑包的插件可以省略 `package.json.openclaw.controlUi` 并在 `openclaw.plugin.json.controlUi` 中声明构建的条目和样式。打包和服务包括该条目目录下的 JavaScript 和 CSS 依赖项，包括嵌套块和导入的样式表，具有相同的字节限制。 TypeScript 源、源映射和隐藏文件被排除。将所有浏览器依赖项保留在该目录中；遍历仅限于 8 个嵌套目录级别和 128 个条目（包括文件和目录）。

仅浏览器编辑后，重建已安装的插件并以管理员身份打开 **Plugins → 高级 → 自定义 UI → 重新加载插件 UI**。网关捕获新的资产修订并通知连接的浏览器。 UI 自定义控件中报告资产加载或激活失败；如果可能的话，会保留之前的工作激活。更正插件后重试，或选择内置以恢复替换的视图。

公布的资产修订在其后端插件的生命周期内仍然可用，包括旧选项卡或保留的工作视图所需的导入。共享缓存最多可容纳所有本机插件的 256 个修订版和 64 个 MiB。当它填满时，重新加载会拒绝新构建并保留广告资产。重新启动网关，然后重试重新加载。

首次激活时，插件页面和仪表板小部件显示加载状态，同时目录、资产授权和初始化程序完成。每个插件都可以独立于仍在加载的其他插件而可用。断开连接的视图在检查可用性之前等待网关连接。小部件通过重试操作显示初始化失败。

初始化成功后，激活过程中进行的注册和替换选择会一起发布。在该点之前处理注册也会取消其待处理的选择。无效的选择会拒绝新的激活，而不会使之前的工作 UI 失效。

当该表面的贡献仍然存在时，选定的替代品在成功修订后仍然存在。取消注册贡献、删除其插件或重新连接会清除选择；重复使用 ID 并不能恢复它。

自定义元素定义属于浏览器文档。如果插件更改了现有的自定义元素类，请重新加载浏览器选项卡，或使用新的版本化标签名称。

后端更改使用 [ 插件更新或 Reload](/cli/plugins/uninstall-and-update) 来替换正在运行的插件，而无需重新启动网关。浏览器重新加载不会替换后端服务或更改已运行代理的工具目录。

## <a id="approve-an-agent-built-artifact"></a> 批准代理构建的工件

构建并验证后，生成导入存档：

```bash
openclaw plugins pack --root . --out ./draft-review.tgz --json
```

收据包含绝对存档路径、SHA-256 摘要、插件 ID 和 `plugin_activate_artifact` 请求。打包捆绑后端依赖项，保持主机 `openclaw` 导入外部，并包含清单和编译后的 UI。该存档不包含安装脚本或运行时包依赖项。它必须有一个后端条目；需要单独运行时文件的功能需要正常审查的包安装流程。打包会拒绝对 `import.meta`、`__dirname`、`__filename` 和 `require.resolve` 的后端引用，包括捆绑依赖项中的引用，因为它们的原始文件和位置不会随工件一起移动。导入 JSON 或在后端构建中嵌入其他资源。

后端导入也必须可由 esbuild 分析。直接CommonJS导入工作，包括Node内置和主机SDK。未解析的动态导入、间接 `require` 调用以及具有不透明运行时加载器的预捆绑包将被拒绝。提供一个在没有这些加载器的情况下编译的条目，以便打包可以捆绑其依赖项，或使用正常的包安装流程。

系统代理可以建议使用该路径和摘要进行激活。在批准之前，OpenClaw 会验证并保留确切的存档，并检查其声明的功能和本机 UI 的存在，而无需执行插件。批准的应用程序通过托管插件安装程序使用这些保留的字节。在等待批准期间更改源文件无法更改已安装的内容。现有的安装策略和功能检查仍然适用。

Artifact approval includes trusted backend code and native UI. Browser views
are available by default after the plugin is enabled, unless the Gateway’s
advanced native UI opt-out is explicitly false. Backend activation and observed
browser activation remain separate outcomes.

待处理的导入在一小时后到期。 OpenClaw 最多保留 8 个待处理档案，每个档案最多 32 个 MiB，并在准备另一个提案时修剪过期或最旧的导入。过期或被逐出的审核需要新的提案。批准的存档将作为安装源单独保留，包括当安装程序错误导致最终安装结果不确定时。

工件激活当前需要在根配置文件中进行插件配置，而无需根级别 `$include`。对于仅包含 `$include: "plugins.json5"` 的 `plugins` 部分（config 目录下的单个文件，没有嵌套包含），请从受信任的 shell 使用 `openclaw plugins install <archive>`。常规安装程序还拒绝根级、嵌套和外部包含布局；安装前调整这些布局。

工件激活也拒绝替换支持 OpenClaw 主动推理路线的插件。停止 OpenClaw 并从受信任的 shell 安装该工件。

Gateway-hosted artifact activation waits for backend runtime application. Terminal
or other hosts without a live Gateway lifecycle callback save the install and
report the writer's follow-up; that result is not a runtime application receipt.
Once the Gateway has applied the plugin, inspect `plugins.controlUi.status` to see
activation reports from currently connected Control UI clients. A report names the plugin
revision and either `activated` or `failed`; it is a browser activation receipt,
not proof that every feature operation has been exercised. No connected browser
means no browser activation receipt yet.
Each catalog refresh sends its activation receipts together after the plugins
finish initializing or reach their activation deadline. Healthy plugins become
available immediately while other plugins are still initializing.

有关底层清单字段，请参阅 [Plugin 清单](/plugins/manifest)。有关安装、更新和删除的信息，请参阅 [管理插件](/plugins/manage-plugins)。
