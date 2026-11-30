---
summary: "api.runtime -- 可注入给插件的运行时辅助工具"
title: "插件运行时辅助工具"
sidebarTitle: "运行时辅助工具"
read_when:
  - "你需要从插件中调用核心辅助工具（TTS、STT、image gen、web search、Gateway、subagent、nodes）"
  - "你想了解 api.runtime 暴露的内容"
  - "你正在从插件代码中访问 config、agent 或 media 辅助工具"
  - "你正在 channel 插件中实现 model-picker 持久化"
---

`"full"`、`"discovery"`、`"tool-discovery"` 和 `"setup-runtime"` 注册期间可用的实时 `api.runtime` 对象的参考。在 `"cli-metadata"` 和 `"setup-only"` 注册期间，运行时功能故意不可用：访问该功能会引发命名插件和模式的错误。推迟 `register()` 的运行时访问，或者对于根 CLI 命令，在插件清单中声明 `cliCommands`。使用运行时助手而不是直接导入主机内部。

<CardGroup cols={2}>
  <Card title="频道插件" href="/plugins/sdk-channel-plugins">
    在 channel 插件上下文中使用这些辅助工具的分步指南。
  </Card>
  <Card title="提供方插件" href="/plugins/sdk-provider-plugins">
    在 provider 插件上下文中使用这些辅助工具的分步指南。
  </Card>
</CardGroup>

```typescript
register(api) {
  const runtime = api.runtime;
}
```

`api.runtime.version` 是当前的 OpenClaw 产品版本，来源于共享版本解析器，因此插件看到的值与 CLI 报告的值相同。

`api.runtime.capabilities` 是主机行为保证的可选只读列表。较老的主机可能会忽略它。在启用依赖于记录的功能 ID 的行为之前，检查该功能；相同的产品版本和工具名称不建立支持。这些进程稳定的事实不会授予调用者权限，并且在仅元数据注册期间它们仍然不可用。

Versioned APIs use string tokens in that list. For example,
`api.runtime.capabilities?.includes("requester-model-catalog-v1")` advertises the
[requester-admitted model catalog](/plugins/sdk-runtime/models#requester-admitted-model-catalog).
An absent token is unsupported; do not substitute a product-version check or
attach capability properties to the array.

`sender-restricted-hidden-helpers-v1` 保证发送者限制的请求者只能启动同一代理的隐藏助手，保留其受限工具表面和会话根。通道可以使用此功能来为受限制的发送者启用帮助工具。核心仍然负责授权和遏制。网关 `hello-ok.features.capabilities` 中通告了相同的 ID。

## Resource profile

`openclaw/plugin-sdk/resource-profile` exposes the host's read-only resource
policy as `ResourceProfile` (`"standard" | "lean"`):

```typescript
import { getResourceProfile, onResourceProfileChange } from "openclaw/plugin-sdk/resource-profile";

const profile = getResourceProfile();
const unsubscribe = onResourceProfileChange((nextProfile) => {
  // Update plugin-owned resource policy; let admitted work settle first.
  applyResourcePolicy(nextProfile);
});
api.lifecycle.onDispose(unsubscribe);
```

Reads return the Gateway owner's resolved decision, without inspecting config,
memory or CPUs again. Before Gateway initialization and in standalone commands,
the default is `standard`. The subscription observes future changes only; it
does not immediately call the listener. Listeners run synchronously after the
new value is visible, and one listener throwing does not stop the others.
Unsubscribe on plugin disposal; Gateway shutdown also clears subscriptions.

`gateway.resources.profile` still requires a Gateway restart. This signal does
not enable hot configuration changes or grant execution authority. Plugins own
their policy: lean can defer optional startup and retire idle resources, but
must preserve watches, accepted operations and durable maintenance obligations.

## Settled agent lifecycle events

Use `api.agent.events.registerAgentEventSubscription` with `streams: ["lifecycle"]`
and `phases: ["end", "error"]` to observe run outcomes. A publication with
`data.executionSettled === true` records the execution owner's final decision
across fallback attempts; `agent_end` is an attempt hook, not that guarantee.
This fact does not imply source-reply delivery or completion of a yielded parent.
Events without it can still require session-state reconciliation.

`openclaw/plugin-sdk/agent-lifecycle` exposes the same stateless classifiers used
by the host: `isAgentLifecycleYieldedWaiting(data)` identifies a parent still
waiting, and `resolveAgentRunLifecycleTerminalFacts({ phase, data })` classifies
success, failure, cancellation, and timeout. Match the event's session and run
identity before updating plugin state. These helpers grant no execution authority.

## Reply session initialization conflicts

Use `isReplySessionInitConflictError(error)` from
`openclaw/plugin-sdk/reply-runtime` to recognize an exhausted reply-session
initialization conflict. Core owns classification, including errors serialized
across runtime boundaries; plugins should not match the error text themselves.
Channels can send a terminal busy notice or record intentional delivery-policy
suppression before completing the inbound event. If notice delivery fails, keep
the event retryable through the channel's durable ingress owner.

## Module loading and host identity

Declare plugin entries in `package.json` under `openclaw.extensions`, import
documented `openclaw/plugin-sdk/*` subpaths, and declare `openclaw` as a peer
dependency. The running host owns SDK classes, registries, and lifecycle state;
do not bundle a second SDK copy. Installation and Doctor repair the peer link.
Loading retains the existing peer-identity, captured-source, and instance
disposal checks and never installs dependencies.

[Standalone builds](/install/standalone) validate an explicit map of package SDK
runtime exports and bundled runtime/setup entries. Those modules execute from the
image and cannot be replaced through cache deletion or export mutation.
Replacing bundled code requires restarting its owner. JIT and bytecode standalone
builds, including a matched JIT companion, lazily load a host-owned Jiti package
when a plugin needs transformation. The host supplies its native SDK namespace
directly. This preserves SDK identity
without evaluating another SDK copy. Native JavaScript loading retains its
existing behavior.

Use `api.logger` for plugin logs, owned fetch wrappers and the declared provider
`createStreamFn`/`wrapStreamFn` hooks for transport behavior, and `onDiagnosticEvent` from
`openclaw/plugin-sdk/diagnostic-runtime` for observability. Local wrappers,
owned subclasses, and metadata on individual response objects avoid competing
process-wide `console`, `fetch`, process-method, or prototype patches. Loader
interception cannot observe every import in a compiled host. Qualify a plugin's
transitive dependencies and activation/shutdown behavior against the actual host
runtime; the compiled entry map is not a compatibility certificate.

## <a id="what-each-page-covers"></a> 每页涵盖的内容

- [配置和实用程序](/plugins/sdk-runtime/config-and-utilities) - 运行时配置读取和写入，以及共享进程、错误和模型选择器实用程序。
- [代理和会话](/plugins/sdk-runtime/agent) — 代理身份、目录、会话存储、记录和沙箱权限。
- [模型助手](/plugins/sdk-runtime/models) - 主机拥有的完成、模型选择策略和提供者身份验证解析。
- [后台工作](/plugins/sdk-runtime/background-work) — 挂钩代理轮流、子代理运行和本机harness完成交付。
- [Gateway and nodes](/plugins/sdk-runtime/gateway-and-nodes) — in-process Gateway requests, bounded session facts through `gateway.readSessionFacts`, plugin-written agent messages through `gateway.appendAgentMessage`, paired node invocation, and Gateway service events.
- [媒体助手](/plugins/sdk-runtime/media) — 语音、媒体理解、image/video/music 生成、网络搜索和媒体实用程序。
- [State and system](/plugins/sdk-runtime/state-and-system) — config snapshot, shared plugin state, system utilities, events, and logging.
- [Channel helpers](/plugins/sdk-runtime/channel) — 用于分块、路由、配对、媒体和提及的特定于通道的运行时帮助程序组。

## <a id="runtime-namespaces"></a> 运行时命名空间

每个 `api.runtime` 命名空间以及记录它的页面。

| 命名空间                        | 页面                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------- |
| `api.runtime.agent`              | [代理和会话](/plugins/sdk-runtime/agent#api-runtime-agent)              |
| `api.runtime.agent.defaults`     | [代理和会话](/plugins/sdk-runtime/agent#api-runtime-agent-defaults)     |
| `api.runtime.llm`                | [模型助手](/plugins/sdk-runtime/models#api-runtime-llm)                    |
| `api.runtime.gateway`            | [网关和节点](/plugins/sdk-runtime/gateway-and-nodes#api-runtime-gateway) |
| `api.runtime.hooks`              | [后台工作](/plugins/sdk-runtime/background-work#api-runtime-hooks)       |
| `api.runtime.subagent`           | [后台工作](/plugins/sdk-runtime/background-work#api-runtime-subagent)    |
| `api.runtime.sandbox`            | [代理和会话](/plugins/sdk-runtime/agent#api-runtime-sandbox)            |
| `api.runtime.nodes`              | [网关和节点](/plugins/sdk-runtime/gateway-and-nodes#api-runtime-nodes)   |
| `api.runtime.tts`                | [媒体助手](/plugins/sdk-runtime/media#api-runtime-tts)                     |
| `api.runtime.mediaUnderstanding` | [媒体助手](/plugins/sdk-runtime/media#api-runtime-mediaunderstanding)      |
| `api.runtime.imageGeneration`    | [媒体助手](/plugins/sdk-runtime/media#api-runtime-imagegeneration)         |
| `api.runtime.videoGeneration`    | [媒体助手](/plugins/sdk-runtime/media#api-runtime-videogeneration)         |
| `api.runtime.musicGeneration`    | [媒体助手](/plugins/sdk-runtime/media#api-runtime-musicgeneration)         |
| `api.runtime.webSearch`          | [媒体助手](/plugins/sdk-runtime/media#api-runtime-websearch)               |
| `api.runtime.media`              | [媒体助手](/plugins/sdk-runtime/media#api-runtime-media)                   |
| `api.runtime.config`             | [状态和系统](/plugins/sdk-runtime/state-and-system#api-runtime-config)    |
| `api.runtime.system`             | [状态和系统](/plugins/sdk-runtime/state-and-system#api-runtime-system)    |
| `api.runtime.events`             | [状态和系统](/plugins/sdk-runtime/state-and-system#api-runtime-events)    |
| `api.runtime.logging`            | [状态和系统](/plugins/sdk-runtime/state-and-system#api-runtime-logging)   |
| `api.runtime.modelConfig`        | [模型助手](/plugins/sdk-runtime/models#api-runtime-modelconfig)            |
| `api.runtime.modelAuth`          | [模型助手](/plugins/sdk-runtime/models#api-runtime-modelauth)              |
| `api.runtime.state`              | [状态和系统](/plugins/sdk-runtime/state-and-system#api-runtime-state)     |
| `api.runtime.channel`            | [渠道助手](/plugins/sdk-runtime/channel#api-runtime-channel)             |
| `api.runtime.skills`             | [Skill usage](#skill-usage)                                                     |

### Session forks

`forkSession` and `runForkedTurn` both run through one core owner. A fork is a
hidden agent run on a copy of a session's conversation. It sends the session's
own provider request (system prompt, tool definitions, prompt-cache key,
thinking setting and history) and appends its own prompt, so the provider serves
the session's cached prefix:

- While the session's run is live, the fork replays that run's last prepared
  request byte for byte, then appends its own items. Rebuilt history can differ
  from what the parent sent (runtime-context order, rewritten tool-call IDs);
  the replay keeps the fork on the parent's bytes.
- After the run settles, the fork rebuilds the request from the transcript with
  the session's pinned system prompt and tool definitions.
- The fork sends its rebuilt request instead of the replay when the parent sent
  an item the rebuilt context lacks, the parent request is a continuation that
  carries only its delta, or the fork may run a tool the parent request never
  listed.

Every tool the session lists stays in the request, including provider-hosted
tools such as web search, so the fork shares the session's cached tool list. The
fork runs only the client tools it was given; a call to any other client tool
returns a normal result such as `exec is not available in this background
run.` A fork that runs tools may also use the session's provider-hosted tools,
because the provider runs those before the fork's tool gate. A tool-free fork
sets tool choice to `none` on OpenAI Responses (including native ChatGPT), Chat
Completions and Anthropic Messages, so no tool runs. Other APIs keep the
parent's tool choice; a tool-free fork whose request carries a provider-hosted
tool on those APIs fails before it is sent.

A fork uses the session's full model context with the model's own context
window and compaction, not an excerpt. Thinking follows the session, because
Anthropic and OpenAI serve a cached prefix only at the same thinking setting.
Output tokens follow the session unless the caller sets its own limit. The model
is locked: no fallbacks and no transient retries. A fork stops when the caller's
signal or timeout fires, when a Gateway restart drains, or when the source
session is reset, replaced or deleted. Runs in other sessions, including cron
runs, do not stop it. A fork never writes the source transcript, never appears in
the Control UI and never delivers a reply. Cache reuse is not guaranteed:
compaction, images and one-shot payload hooks can still change bytes, so use the
returned cache-read usage to measure actual reuse.

Conversation access is required: approved through the plugin's capability review
when its manifest declares `contracts.conversationAccess: ["read"]`, or set with
`plugins.entries.<id>.hooks.allowConversationAccess` (enabled by default only for
bundled plugins). The caller must also have the target session's `sessions.get`
read access. That authority, the Gateway binding and conversation access remain
live through the run and its settlement. Tool policy is checked as the anchored
turn's requester: the sender, group and channel that the turn's stored user
message recorded. The owner flag is the caller's admitted authority, never the
turn's. Plugins cannot supply requester facts.

A session whose model runs on a subscription login that a CLI backend owns (for
example `claude-cli` with a Claude login or Claude subscription token) forks
through that CLI, so the fork stays within the plan. The CLI starts a fresh
session with the conversation as context, so the session's prompt cache is not
reused, and only the fork's own tools are available to it. A fork that grants
the plugin's own tools or sets `maxTokens` cannot run on the CLI and uses the
direct provider route instead. API-key sessions keep the request replay above.

Sandboxed managed-worktree forks prepare the same private workspace and selected
working directory as an ordinary turn of the source session. The durable project
workspace remains the transcript cwd. Host-executed forks retain their durable
workspace behavior.

#### Tool-free forks

Use `api.runtime.subagent.forkSession({ sessionKey, message, signal?, timeoutMs? })`
to ask a question against an existing session's current conversation. It
returns `{ text, usage? }`; usage uses the completion fields `inputTokens`,
`outputTokens`, `cacheReadTokens`, `cacheWriteTokens`, `totalTokens`, and
`costUsd`. The timeout defaults to 30 seconds. The fork uses the session's model,
with no model override, and runs no tools.

On the Codex harness, the fork is an ephemeral `thread/fork` that inherits the
conversation and tool definitions, denies local tool calls at dispatch and
disables provider-hosted web search. The native hook relay must be enabled and
available; otherwise the request fails closed. Requests share the subagent
command lane and the `agents.defaults.subagents.maxConcurrent` cap with
`subagent.complete`, and are cancelled when their runtime is retired.

#### Forked turns with plugin tools

Use `api.runtime.subagent.runForkedTurn(...)` when background work must act on a
stored session's conversation with tools, for example a reviewer that records
what it learned. The fork reads through one transcript entry: the one `through`
names, or the session's latest message when `through` is omitted. In an
`agent_end` hook, `ctx.sessionKey` and `ctx.completedTurn` name the finished
turn to fork.

```typescript
const result = await api.runtime.subagent.runForkedTurn({
  sessionKey,
  through: { sessionId, entryId }, // optional; the latest message when omitted
  prompt: "Review this conversation and record one reusable note.",
  tools: ["my_plugin_note", "read"], // this plugin's tools, plus read, ls or exec
  runId: `my-plugin-review:${reviewId}`, // optional; unique per run
  timeoutMs: 120_000, // optional; defaults to 120 seconds, no upper bound
  maxTokens: 4_096, // optional; defaults to the session's output limit
  signal, // optional cancellation
  onSettled: async (outcome) => {
    // Runs inside the fork's Gateway work admission: a graceful restart waits for it.
    if (!outcome.ok && outcome.cancelled) return "cancelled";
    return outcome.ok ? outcome.text : "failed";
  },
});
if (result.status === "refused") {
  // The session's tool policy does not allow every requested tool; nothing ran.
}
```

- `tools` names the tools the fork may run: exact tools the calling plugin
  uniquely registered, plus `read`, `ls` and `exec`. Other core tools and tools
  another plugin registered are rejected, the same rule as
  `subagent.run({ toolsAlsoAllow })`. Every tool the session lists stays in the
  request, so the provider serves its cached prefix; a call to any other tool
  returns "not available in this background run" as a normal tool result.
- The source session's tool policy is still checked, including explicit denies;
  a denied tool returns `{ status: "refused", reason: "tool_policy" }` before any
  model call. `read`, `ls` and `exec` are never added to that policy: the session
  must already allow them. Pass `[]` for a tool-free fork.
- Called from a Gateway method that declares
  [`sessionAccess`](/plugins/sdk-runtime/gateway-and-nodes#session-resource-methods),
  the fork runs as a run of the session that request admitted, so a caller
  with only `operator.sessions.write` can fork their own session. `sessionKey`
  must name that same session. Without `sessionAccess`, the fork needs the
  caller's permission to run the agent.
- A request for `exec` returns `{ status: "refused", reason: "tool_policy" }`
  unless the caller holds owner authority (the `operator.admin` scope), decided
  once when the fork starts. Who sent the anchored turn does not matter: an
  owner may fork a turn whose latest input is an internal wake, such as a
  subagent or exec completion. A fork with no admitted operator caller, such as
  background work no Gateway request started, never gets `exec`; request only
  `read` and `ls` there. A fork never asks for approval: a command the agent's
  exec approvals would ask about is denied, and nothing is queued for approval.
  Allowlist entries and full-permission exec apply as they do for the session's
  own turns.
- A manifest's `contracts.tools` may claim a core catalog id only when the
  catalog marks it plugin-built (as `browser` and `skill_workshop`); claiming
  `exec`, `read` or another core-built tool grants nothing.
- `through.sessionId` must still be the session's current id, and the entry must
  be on its active transcript; otherwise the call fails. A reset that keeps the
  session id does not refuse the fork. `outcome.source` reports the
  `sessionId` and `lifecycleRevision` the fork read, so a follow-up notice can
  target that same generation.
- The fork runs on the model the anchored turn ran on. An explicit `provider`
  and `model` that name the turn's or the session's own model need no extra
  trust; any other override uses the subagent override policy above.
- Lane, admission and diagnostics belong to the plugin (`plugin:<id>`); callers
  do not choose an owner label. Forks of the same plugin run one at a time.
- `onSettled` receives `{ runId, source?, ok: true, text? }` or
  `{ runId, source?, ok: false, error, cancelled }`. `cancelled` marks an
  expected stop: the caller's signal, a Gateway restart drain, or the source
  session changing during the fork. Its return value is the call's `value` in
  `{ status: "settled", runId, value }`.
- Tools running inside the fork see `toolContext.backgroundRun`
  (`{ sourceSessionKey, ownerPluginId }`); compare `ownerPluginId` with your own
  plugin id before applying fork-only behavior.
- The fork belongs to the plugin registration that started it. That
  registration is checked again before admission, before each tool runs, and
  before `onSettled`; once it is no longer live, the call rejects and
  `onSettled` does not run. A plugin reload waits for in-flight forks and their
  `onSettled` to finish before it replaces the registration.

## Skill usage

Core records one use per demonstrated skill read, keyed by the canonical
`SKILL.md` path. `api.runtime.skills` reads those counters and lets a plugin
tool report a skill read that core cannot see, such as a tool that shows a
skill's instructions itself.

```ts
const { tracked, usage } = await api.runtime.skills.readUsage({
  skillFiles: ["/home/me/.openclaw/workspace/skills/deploy/SKILL.md"],
});
const deploy = usage.get("/home/me/.openclaw/workspace/skills/deploy/SKILL.md");
// deploy?.useCount, deploy?.lastUsedAtMs
```

- `readUsage` keys results by the paths you pass; core canonicalizes them for
  the lookup. A file without recorded use has no entry.
- `tracked` is `false` when this process does not persist skill use (for
  example, outside the Gateway). Treat a missing entry as unknown, not unused.
- `recordUsed({ skillFile, skillName, skillSource? })` records one read of an
  absolute `SKILL.md` path from inside a tool's `execute`. Core takes run,
  session, and agent attribution from the executing tool call, so a plugin
  cannot attribute use to another run. It returns `false` outside a live tool
  execution, including from work that continues after the call settled, and
  throws for a relative or non-`SKILL.md` path.

## <a id="storing-runtime-references"></a> 存储运行时引用

同步存储兼容性调用保留其同步返回约定。托管提交在公开更改通知之前安装可用的事实；通知失败不会回滚存储的更改。私有 [receipt/completeness 合约 ](/reference/database-schemas/worker-access#committed-facts-and-completeness) 未添加公共功能或弃用。插件仍然必须使用拥有的运行时操作及其实时权限检查：先前的接收或缓存的行不能证明原始句柄写入者、外部更改或后续效果。

网关上下文的 GitHub 发布服务具有 V2 请求方法，具有所需的主机拥有的请求者功能，以及等待的延迟和报告方法。在释放请求资源之前，完整转发这些功能并等待提交的结果。已发布的不透明请求者和同步生命周期方法仍然是已弃用的兼容性路线；实际使用情况为每个插件和出版物系列共享一份警告预算。有关方法映射、回调排序和普通稳定移除合约，请参阅 [GitHub 发布迁移](/plugins/sdk-migration/how-to-migrate#await-github-publication-operations)。

使用 `createPluginRuntimeStore` 在 `register` 回调之外存储运行时引用：

<Steps>
  <Step id="create-the-store" title="创建商店">
    ```typescript
    import { createPluginRuntimeStore } from "openclaw/plugin-sdk/runtime-store";
    import type { PluginRuntime } from "openclaw/plugin-sdk/runtime-store";

    const store = createPluginRuntimeStore<PluginRuntime>({
      pluginId: "my-plugin",
      errorMessage: "my-plugin runtime not initialized",
    });
    ```

  </Step>
  <Step id="wire-into-the-entry-point" title="连接到入口点">
    ```typescript
    import { defineChannelPluginEntry } from "openclaw/plugin-sdk/channel-core";

    // `myPlugin` is your own `ChannelPlugin` object and `store` is the store
    // created in the previous step; neither is an SDK export.
    export default defineChannelPluginEntry({
      id: "my-plugin",
      name: "My Plugin",
      description: "Example",
      plugin: myPlugin,
      setRuntime: store.setRuntime,
    });
    ```

  </Step>
  <Step id="access-from-other-files" title="从其他文件访问">
    ```typescript
    export function getRuntime() {
      return store.getRuntime(); // throws if not initialized
    }

    export function tryGetRuntime() {
      return store.tryGetRuntime(); // returns null if not initialized
    }
    ```

  </Step>
</Steps>

<Note>
在 runtime-store 标识中优先使用 `pluginId`。较低层级的 `key` 形式适用于少数场景，即某个插件有意需要多个运行时槽位。
</Note>

## <a id="plugin-lifecycle-and-cleanup"></a> 插件生命周期和清理

托管插件实例拥有其注册的可调用对象、运行时存储槽和加载的源生成。停用实例会停止通过其托管句柄进行新调用。已经承认的呼叫和流在处理之前完成的机会有限；保留旧函数不会使其成为当前运行时句柄。

### Reload-safe plugins

By default, `openclaw plugins reload` waits for running turns that resolved or
invoked the plugin's capabilities. Loading a plugin with no used capability does
not retain it for every turn. A long retaining turn can make an explicit reload
wait out its drain budget and roll back.

Two capability classes retain their captured instance when a turn is admitted:
registered hooks, which may first run during finalization, and model providers,
which may first resolve during fallback. These callbacks cannot safely switch
generations between paired hooks or model attempts. Plugins declaring
`generationOverlap` also keep their existing admitted consumer custody, so their
old generation remains callable during replacement. Tool factories retain their
instance when the turn resolves the tool, before its execution callback runs.

A plugin that declares `reload.turnHandover` in `openclaw.plugin.json` lets
the reload hand those turns over instead: each running turn stops at its next
model step, the swap happens, and the same turn continues on the new plugin
version. The reload usually completes in seconds.

```json
{
  "id": "my-plugin",
  "reload": { "turnHandover": true },
  "configSchema": { "type": "object" }
}
```

We recommend declaring it for new plugins and for any plugin that already meets
these rules:

- **No in-memory state that a later call in the same turn depends on.** Keep
  cross-call state in `api.runtime.state` or the plugin's own database.
- **Disposal releases everything the plugin started.** Register cleanup with
  `api.lifecycle.onDispose` and wait for your own workers and timers there.
- **A context engine keeps turn state durable.** At handover OpenClaw disposes
  the old version's engine and creates one from the new version for the rest
  of the turn. The new engine finishes the turn: it receives `commitTurn` for
  the whole turn and runs its maintenance once.

In return, OpenClaw never runs calls on two versions of the plugin at once,
stops and disposes the old version only after its admitted calls finish, and
makes calls that arrive during the swap wait for the new version instead of
failing.

Handover happens only between model steps. A long-running tool call keeps the
reload waiting until it returns. A turn hands over only when every plugin the
reload replaces and the turn retains declares the field; one undeclared retained plugin keeps the whole turn
waiting. If the new version no longer registers the turn's context engine, the
turn ends with an error instead of switching engines mid-turn. Reload status and
logs name the plugins that kept a turn waiting.

### <a id="plugin-value-boundary"></a> 插件值边界

OpenClaw 在加载和注册本机插件时承认它们，使用现有的 [ 清单验证 ](/plugins/manifest) 和 [ 加载策略 ](/plugins/architecture-internals/load-pipeline)。每个加载的本机插件都使用相同的值契约：挂钩结果、工具结果和流事件通过引用交叉。插件边界不会复制、冻结、深度检查或将惰性读取器附加到这些值。

Plugin authors must not mutate values after handing them to the host, including
nested objects and byte buffers. Produce a new value for a later update.
Registered callables retain their instance scope, receiver binding, and lifecycle
fencing. Plugin code runs inside a Gateway request scope established for its
invocation. When that scope is released, later calls into a registered instance,
such as post-turn hooks, Gateway access-policy checks, and deferred deliveries,
take ordinary counted admission on the instance: they run while it accepts
calls and are refused only while it is quiesced, replaced, or retired. Callbacks
explicitly bound to a closed consumer remain unavailable. A policy evaluation
error means unavailable access and never grants permission.

工具工厂和提供者模式规范化器保留相同的工具对象 API。主机将其定义数据与可执行回调分开：模式和元数据保留其身份，而执行和准备回调保留原始接收者和确切的插件调用范围。可重用描述符快照不包含运行权限或取消信号。退役的插件或关闭的调用仍然拒绝保留的回调，包括重建工具的挂钩后到达的回调。定义访问器保持惰性且有范围，因此可以在不调用该工具的情况下隔离不可读的模式。可调用工具和代理支持的对象保留其承认的可调用和实时属性契约，包括 `get` 陷阱提供的执行方法。

Realtime voice bridge requests likewise keep configuration, provider options,
audio formats, and tools as plain data. Their callbacks retain the originating
transport plugin's invocation scope.

`before_tool_call` 输入和批准参数保留分离的快照，因此插件突变无法更改调用者参数或批准的请求。这些快照拒绝克隆图中的共享内存；结构化克隆省略的属性不会跨越此边界。

`before_prompt_build` and `agent_turn_prepare` receive fresh message arrays and
envelopes with shared, frozen transcript payload leaves. Treat nested history as
read-only and return contribution fields instead of mutating message content.
Values without an immutability proof receive detached snapshots with shared-memory checks.
See the [prompt-hook migration](/plugins/sdk-migration#prompt-hook-history-is-read-only).

Host-created request scopes borrow their plugin registry. A direct registry-scope
callback keeps its registry until its returned operation settles; detached async
resources do not extend that lifetime. Access to a released registry fails instead
of silently selecting the current generation. Admitted turns and explicitly
retained consumers keep their selected generation until they settle.
Queued channel replies retain their delivery and run-observer callbacks until
source settlement, independently of the inbound turn's adoption lifecycle.
An internal delivery-recovery turn takes its own callback hold; completing the
original turn does not close the recovery's callbacks or reuse its cancellation identity.
Registry-dependent runtime APIs re-enter their live plugin owner after adoption
and preserve an explicitly prepared registry, including an empty selection.

提交 SessionManager 附加会通过引用将其普通 JSON 有效负载传输给管理器。将有效负载视为提交后不可变的，包括在异步追加挂起时；嵌套对象和数组被冻结。附加收据和记录视图共享该不可变的负载。创建一个新值以供以后更新。自定义 JSON 表示在持久化之前已标准化。工具参数、工具结果和转录文本未被秘密屏蔽；图像和提供者重播元数据仍然接受结构标准化。

已承认的迭代器在其生命周期内拥有其调用范围和调用租约。前进或关闭它会在该范围内执行插件代码，而无需为每个事件创建新范围。完成、取消和流清理都会解决相同的租约。如果 `return()` 从发电机的 `finally` 区块中产生，则稍后的恢复将通过原始所有者和范围获得新的租约。保留的迭代器在其所有者关闭后无法获得新的权限。

本机插件在网关进程中执行，并且没有沙箱化。来源诊断和特定于功能的信任要求（例如挂钩代理轮换和网关范围提升）仍然适用。每个加载的插件都可以使用自己的 [ 状态和入口队列](/plugins/sdk-runtime/state-and-system#api-runtime-state)，无论出处如何。 `plugins.allow` 允许在不验证源出处的情况下加载。这些加载时事实属于该实例，直到插件所有者通过重新启动或显式重新加载或安装操作替换它为止。

Context engines selected by an admitted turn remain owned through that turn's
commit and engine disposal. Serialized replacement waits for those consumers
to close before registering its successor. Disabling or removing a plugin can
report their cleanup as deferred; starting engine disposal closes normal engine
callbacks while cleanup finishes.

Automatic config edits defer while a serialized plugin has retained work or calls,
without closing admission or making the Gateway unready. The saved edit reports
why application is deferred and retries after the work settles; restart also applies it.

An explicit reload validates metadata and configuration first, then closes admission to
the old instance and waits for in-flight work while its services and channels
keep running. If that work does not finish in time, the reload fails once and
resumes admission. Otherwise, replacement stops services and channels, drains
remaining admitted work, runs `gateway_stop`, and disposes the old instance
before invoking the new registration. Session-extension and runtime-lifecycle
`cleanup` callbacks receive `reason: "restart"` before the replacement registers,
so they can unsubscribe observers and release in-memory buffers. Persistent
session-state and scheduler reconciliation remain part of registry retirement.
Once services and channels begin stopping, a pre-publication failure triggers automatic
recovery by registering the captured previous code with its previous config;
a stopped instance is not assumed to be restartable. A plugin cannot synchronously
replace itself from its own active call: the operation rejects before shutdown
and can be retried after that call finishes. Cleanup that cannot finish within
its budget can prevent safe replacement or recovery. Unaffected instances remain
active, and the Gateway process stays running.

Native plugins can declare
[`generationOverlap: true`](/plugins/manifest#generation-overlap) when each
generation owns its registration, services, runtime state, and cleanup
independently. Both generations must opt in, and the Gateway keeps channel and
exclusive-resource replacements serialized. A declaration does not make shared
module globals, exclusive ports, or predecessor-affecting service startup safe.

For eligible overlap, successor preparation leaves the predecessor active. Once
preparation succeeds, publication selects the successor for new admissions.
Admitted old turns keep their original tools, hooks, end hooks, and services
until their last holder releases; only then does predecessor cleanup run. A
failed unpublished successor is cleaned up without switching the active
generation. Authors must ensure that this cleanup cannot affect the predecessor.
Rapid replacements may retain multiple predecessors while their admitted work
finishes. Process shutdown still closes every retained generation. Current
credential, approval, and external-effect checks remain in force throughout.

托管实例公开 `api.lifecycle.signal` 和 `api.lifecycle.onDispose(cleanup)`。当处置达到显式清理时，信号中止。 `onDispose` 接受同步或异步回调并返回注销它的函数。回调在共享清理预算内以相反的注册顺序运行一次。当尝试进行剩余的清理时，抛出或未完成的回调将被记录为清理失败。这些字段在 SDK 类型中是可选的，因为没有托管实例的 API 主机可能会忽略它们；在依赖实例清理之前对它们进行功能检测。现有的 `api.lifecycle.registerRuntimeLifecycle(...)` 合约仍然可用于插件拥有的主机状态。

托管插件加载、注册或运行时进行的诊断订阅属于该实例。当实例被处置时，包括在加载或替换失败后，OpenClaw 会自动取消订阅它们。取消订阅句柄仍然提前释放订阅并删除其清理注册。这涵盖了 `openclaw/plugin-sdk/diagnostic-runtime` 中的 `onDiagnosticEvent` 和 `onInternalDiagnosticEvent`，以及代表插件创建的主机拥有的诊断订阅。

### Handle native client errors

Attach an `error` listener before connecting any long-lived native client that
emits error events, including `pg.Client` and `pg.Pool`. A `try`/`catch` around
queries does not handle an error emitted after the call returns or while the
connection is idle. An unhandled emitter error can become an uncaught exception
and terminate the Gateway.

Handle the event without throwing or leaving an unhandled recovery promise.
Log the failure and mark affected functionality unavailable so dependent tools
report a useful error. Replace unusable clients and invalidate cached
initialization as part of the plugin's recovery path. Registered services can
report the failure through `ctx.serviceHealth?.reportFailure(error)` and call
`clearFailure()` after successful recovery; see
[service health reporting](/plugins/sdk-runtime/gateway-and-nodes#gateway-service-events).

Keep the listener attached until the client has closed, and release the client
in `api.lifecycle.onDispose(...)` or the service's `stop()` method. A PostgreSQL
server disconnect can emit `57P01` followed by an uncoded connection-termination
error. Suppressing a SQLSTATE in a process-wide exception handler neither handles
all these events nor restores the failed connection. This guidance concerns
plugin-owned clients; OpenClaw's state database remains managed by its own owner.

Test idle disconnects against a disposable database by terminating only the
plugin client's own backend. Verify that the Gateway stays responsive, affected
tools report unavailability, and those tools work again after the plugin's
connection recovery succeeds.

### <a id="instance-bound-background-context"></a> 实例绑定后台上下文

Managed instances also expose the additive
`api.lifecycle.runInBackgroundContext<T>(run: () => T): T` capability. It runs
immediately and returns the callback's value or promise. It detaches the calling
turn, request, and unrelated async-local context while preserving the instance's
host resource bindings. Each call selects that exact instance's current adopted
registry, so a retained plugin sees replacement providers after a reload.
Background SQLite readers belong to the instance, independently of the temporary
scope that loaded it or invoked the callback. They stay available through admitted
work and cleanup, and close with the instance's module resources.

Use it when installing timers, watchers, and listeners, and again when delivering
each background callback. Keep the runner with the resource that owns it; an old
manager must not look up a replacement plugin instance. Return asynchronous work
from the callback so the instance retains it until it settles. Disposal does not
wait for this work before running `onDispose`, so cleanup can stop the work and
safely await it; module teardown still waits for it to settle, and work that
outlives the cleanup budget is force-retired like other calls. By default, new calls
reject after admission closes. With `generationOverlap: true`, the instance's
background owner remains callable during supersession, including callbacks needed
by an admitted turn that opens a resource for the first time. Terminal revocation
still rejects new background work; already admitted host cleanup retains its
teardown authority. The runner
does not schedule work or cancel native resources: release those in the existing
cleanup owner. Like the other instance lifecycle fields, it can be absent on an
API host without a managed instance.

Inspection release reports settled disposal failures without marking the managed
resources as still retained. It joins physical cleanup even when an earlier
bounded retirement report timed out, so that timeout does not poison later
Gateway closes. Prepared-model shutdown records callback failures and can finish
after cleanup settles. Unfinished disposal and failed host cleanup
prerequisites still prevent shutdown from reporting a completed resource release.

停止或重新启动网关会保留持久插件会话状态并运行主机清理挂钩，原因为 `restart`。禁用或删除插件相当于删除该状态。承认的清理工作完成后，将报告插件回调失败，并以插件和挂钩名称作为关闭警告；它们不会将正常停止变成失败的进程退出。失败的会话状态清理和未完成的可写工作仍然会阻止干净关闭。

清理是尽最大努力。插件必须在 `onDispose` 或其服务的 `stop()` 方法中显式释放自己的计时器、侦听器、套接字、观察程序和子进程。 OpenClaw 不会拦截这些本机资源或证明它们在托管退役完成时已停止。本机插件仍然是受信任的进程内代码。普通数据和本机字节缓冲区保留其正常身份；生命周期防护适用于托管可调用表面，而不是插件可以保留的每个对象。

释放存储的句柄并取消计时器。在 Node 上，取消的计时器对象仍然可以保留创建它的异步上下文：

```ts
clearInterval(timer);
timer = undefined;
```

这对于本机 ESM 插件中的模块级状态很重要：Node 可以在替换后保留评估的模块。删除捕获的文件并关闭其托管回调不会卸载该本机模块或清除其变量。在清理过程中删除对已停止资源和其他一次性状态的引用。

插件返回的不透明值可以直接传回，也可以在纯数据记录和数组中传回。具有方法或访问器的调用者拥有的对象会原封不动地传递，包括其中的任何句柄。

`createPluginRuntimeStore` resolves its slot from the invoking managed instance.
Preparing another instance does not overwrite that instance's runtime. Calls
outside managed instance scope retain the store's existing standalone behavior.
Gateway-hosted agent turns use the admitting Gateway's own instance for each
unchanged plugin: same source, install, manifest, activation, entry policy, and
configuration, in the Gateway's workspace and environment. The lender comes from
the admitting Gateway owner, never another Gateway that happens to be process-active.
Without an unambiguous live owner, preparation loads separate instances. Borrowing
turns run the Gateway's `registrationMode: "full"` registrations and share its
services and runtime store; only plugins the Gateway lacks or configures
differently load a separate discovery instance. After `openclaw plugins reload`,
later turns use the reloaded Gateway instance. Serialized reload waits for turns
that still hold the previous one; eligible generation overlap lets those turns
finish on their predecessor after publication. Borrowed channel methods and read-authority grants
expire with the borrowing runtime or invocation scope; retiring the borrower does
not retire the Gateway's instance.

分别加载插件的轮次从接纳网关的当前注册表借用其工具注册，因此工厂和执行共享其服务初始化运行时的实例。采用需要相同的插件源、配置、声明的工具名称的非空集和可选性。它保留了发现工具的成员身份和顺序。如果没有明确承认网关所有者，轮流将保留其发现注册。

返回裸结果的 SDK 帮助程序将保留其资源，直到所属主机关闭。调用者不需要处理这些结果；请参阅 [ 准备的简单补全 ](/plugins/sdk-runtime/models#prepared-simple-completions)。

第一方有界持久性序列在异步准备之前保留其原始代理执行器，并在发布清理后释放它。私人 `sqlite-runtime` 外观暴露了现有所有者及其记录的本地身份；每个工作命令都保留自己的 FIFO 轮次和实时权限检查。本地维护和私人影子商店保留了现有的所有者。

Doctor migrations can use `withSqliteReadOnlyInspection(path, inspect)` from
`openclaw/plugin-sdk/sqlite-runtime`. The synchronous callback borrows a read-only
connection in one transaction snapshot. For a shared-state path already admitted
by Doctor after backup, the maintenance scope owns the reader. Other sources use
an artifact-preserving private copy with the existing unstable-source refusal.
The helper owns cleanup; callbacks must not retain or close the connection.

Optional metadata checks can use `isSqliteSnapshotCapacityError(error)` from the
same facade to report an unavailable inspection when disposable snapshot storage
runs out of space or quota. This classification excludes source-open failures and
unsettled cleanup. It does not establish source corruption or authorize skipping
backup, migration, schema, or write-admission checks.

First-party imports of an external SQLite database can use
`startSqliteReadOnlyLocationAsync(path, { signal })` from the private
`sqlite-runtime` facade. Snapshot preparation, native flushes, and staging
retirement run outside the Gateway thread. Await `preparation.result` to read
its private `location`, and always await `preparation.startClose().result` in
`finally`, including when preparation fails. Keep readers closed before disposal;
cleanup failure rejects instead of reporting a successful import.

Use `openSqliteWorkerStore({ ..., isolation: "external" })` for externally managed
databases such as Messages `chat.db`. These opens share a separate admission queue
and worker pool, so a blocked external open or read cannot pin ordinary storage
workers. Physical database ownership and input budgets stay with the same broker;
the backend still determines read-only or writable access.

SQLite 工作后端使用 `openclaw/plugin-sdk/sqlite-worker-runtime` 中的 `setSqliteBusyTimeout` 设置连接锁定等待策略，包括临时更改。连接所有者保留当前超时，跳过未更改的分配，并在关闭时将其丢弃；拥有的连接上的原始超时 PRAGMA 将绕过该策略。

连接绑定后端使用来自同一入口点的 `bindSqliteWorkerDatabase(db, backend)` 进行范围关闭和同步事务结算检查。后端提供其命令实现和可选的准备或范围清理；它永远不会关闭借用的数据库。事务和提交许可仍由执行器和存储的写入操作保留。

在不更改任何会话事实的情况下写入派生数据的工作内核将其同步 DML 包装在同一子路径中的 `withSqliteDatabaseWriteScope(db, [], write)` 中。这会保留常驻会话缓存，同时数据库范围的写接收仍然会前进。只验证内核自己的写入；将用户回调和权限准入保留在范围之外。架构更改继续使所有范围失效。

Built-in engine-aware stores consume their boot-selected family through
`getDatabaseEngineInput(family)` from
`openclaw/plugin-sdk/database-engine-runtime`. The host resolves the shared
PostgreSQL secret once; plugin openers and reopens use this immutable choice.
The experimental mixed-mode configuration is described in
[Database engines](/reference/database-engines).

External stores continue using `resolveDatabaseEngineInput(config)`, which follows
`database.engine` independently of the built-in family overrides.
For PostgreSQL stores, `openclaw database port` and the built-in backup and restore
commands cover only the registered database families listed in the
[PostgreSQL operator guide](/gateway/postgresql#support-matrix). Plugins using
private PostgreSQL stores need their own migration, backup, and restore procedures.

引擎感知存储在`openclaw/plugin-sdk/database-engine-runtime`中保存主机秘密解析和操作结算，在worker/admission-only `openclaw/plugin-sdk/database-engine-worker-runtime`中保存物理打开和交易配方。现有的 `sqlite-worker-runtime` 入口点保留 SQLite 帮助程序； PostgreSQL 连接通过 `openEngineStore` 打开，无需公共连接构造函数。有关契约和边界，请参阅 [ 数据库引擎适配器](/plugins/sdk-overview/infrastructure#database-engine-adapters-experimental)。

Core worker transports carry PostgreSQL I/O pool endpoints into their children.
An externally constructed worker, including one created with `createCpuTrackedWorker`,
can still open PostgreSQL without that private capability: on first use it starts
its own four I/O services through the same pool owner. This emits a once-per-thread
warning and `openclaw.postgres.pool.self-root` diagnostic (`threadId`, `owner`), and
increments `postgresPoolSelfRootCount` in worker diagnostics. The public worker
constructor and connection ownership contracts are unchanged. Prefer the existing
core worker transports when available to share the process pool.

`readSqliteDatabaseWriteTokenForPath` 从 `openclaw/plugin-sdk/sqlite-runtime` 读取现有物理数据库身份和进程内写入器收据，而不发出 SQL 或工作程序请求。仅当令牌已定义并且在读取前后未更改时，保留的行缓存才可以重用结果。未定义的令牌意味着缓存重用未经证实，包括在写入未解决时；它不否认普通读取或授予有效权限。更改的令牌会使依赖于该数据库的每个派生缓存失效，包括同级插件实例中的缓存。帮助程序不会观察其他进程的写入。

对于一个数据库中的独立数据所有者，`readSqliteDatabaseScopedWriteTokenForPath(path, scope)` 保留不相关范围写入的事实。工人从`sqlite-worker-runtime`导出`readSqliteDatabaseScopedWriteToken`和`readSqliteDatabasePendingScopedWriteToken`；使用后者将提交的范围收据附加到事务结果。每个参与的作者都将其受影响的范围命名为 `withSqliteDatabaseWriteScope`。无范围写入和架构更改使所有范围收据无效。这些令牌描述提交的数据，从不影响权限。

The process keeps one identity descriptor open per admitted database file, because
closing it can release SQLite's POSIX locks. An owner that deletes a private database
file it created calls `retireSqliteDatabaseAdmissionForPath(path)` from
`sqlite-runtime` first, after every connection and worker using that file has closed.
Otherwise the deleted file keeps its disk space until the process exits.

`readSqliteDatabaseWriteRevision` from `sqlite-worker-runtime` reads the in-process
write revision without SQL. PostgreSQL owners retaining a snapshot across their own
commit capture this revision under the writer lock and accept only that commit's
advance afterward. Another advance invalidates the snapshot, including during
post-commit reads. Read the scope token before the final revision check.

第一方运行时调用方使用同一子路径中的 `openOpenClawAgentSqliteWorkerStoreV2` 来接纳冷代理存储，而无需接收可写的本机句柄。其所需的实时权限在工作人员授予内运行，并且不得读取相同的数据库或执行阻塞工作。将相同数据库谓词放入配对的工作事务中。显式`prepare()`拥有创作； `executeExisting` 保持丢失的存储不存在。 `terminalSignal` 在接受的出版物解决后以终端故障原因中止。保留的消费者必须停止重复使用该商店并通过其正常的入场所有者购买。空闲退出和显式 `close()` 不会中止信号；中止的信号永远不会授权重放已确认或未知结果的写入。已弃用的 `withOpenClawAgentDatabaseRuntime` 和 `withOpenClawAgentDatabaseAsync` 保留其本机回调和准入顺序，包括后者的完整性后、修复前检查点，直至 2026 年 12 月 31 日。 2027 年 1 月第一个稳定版本中移除船舶；请参阅 [SQLite 迁移指南](/plugins/sdk-migration/sqlite-async#debug-proxy-capture-and-raw-sqlite)。等待这些回调不会将 SQL 移出线程。

转录断言组合保留准备好的源代码检查，独立于不透明的 SDK 回调。冷恢复可以重新检查那些准备好的组件及其存储的谓词，同时保留本机提交的完整同步断言。自定义 SDK 断言包装器不会在恢复工作授予中执行；现有的写入器适配器选择保持不变。

`await api.runtime.agent.session.createSessionEntryListReader({ agentId, storePath, env? })` 为持久会话存储创建只读元数据清单读取器。等待返回的函数读取`{ entries, assertCurrent }`。它重用条目，而工作人员的数据库化身、进程内写入器收据和会话行生成保持不变。通过同级句柄写入并重新打开数据库会使快照失效；它不会轮询外部作者。外部编写者必须使用网关或在网关停止时拥有独占所有权。条目不包括已保存的提示快照和派生参与者。将它们视为不可变的。返回的断言检查物理源身份，不共享权限或行新鲜度；等待后发布数据之前重新验证访问。将读取器保留在其使用者的生命周期内，并在配置更改时丢弃它。

### Background session notices

A plugin that finishes background work can post a notice into the session that
started it. Capture the session generation before the work starts, then post to
that generation when the work ends:

```ts
const generation = await api.runtime.system.captureSessionGeneration({ agentId, sessionKey });
// ... background work ...
const result = await api.runtime.system.postSessionNotice({
  generation,
  notice: { type: "job-done", text: "Report ready.", data: { jobId }, presentation },
  idempotencyKey: `my-plugin:${jobId}`,
  systemEvent: "The report job finished; the file is in reports/.",
  deliver: {},
});
```

- `captureSessionGeneration` returns `{ agentId, storePath, sessionKey, sessionId, lifecycleRevision }`,
  or `undefined` when the session has no active conversation. It is plain data that
  you can keep with the job.
- `postSessionNotice` posts nothing when the session was reset or replaced after the
  capture and returns `{ status: "skipped", reason: "session-changed" }`.
- Otherwise it appends one transcript-only row with the
  `{ kind: "plugin-notice", pluginId, type, data }` marker. The host sets
  `pluginId` to the calling plugin. The model never sees the row; `systemEvent`
  is the optional context for the next turn.
- With `deliver`, the host also sends the text and `presentation` to the session's
  channel when that channel can deliver. `deliver.skipChannels` excludes channels
  where the notice is unwanted. Without `deliver`, the notice stays in the
  transcript.
- The result is `{ status: "posted", delivered }` or
  `{ status: "failed", stage: "delivery" | "transcript", error }`. A failed
  channel send does not write the transcript row. Reuse the same
  `idempotencyKey` to retry safely.
- The host checks that the calling plugin is still loaded before the system
  event, right before the channel send, and before the transcript commit. If the
  plugin was unloaded, the call throws and makes no further change. A channel
  message that was already sent stays sent.
- A channel send still queued when the Gateway restarts is sent after the restart
  only if the plugin is still loaded and enabled; otherwise it is dropped with a
  logged reason.

`openclaw/plugin-sdk/session-store-runtime` 中的 `cleanupSessionLifecycleArtifacts` 在捕获其物理身份之前加入所选数据库所有者的挂起启动准备。准备好的代理无需等待。通过正常的数据库准入检查，失败的准备仍然会出现；网关关闭会取消等待。

### <a id="memory-runtime-replacement"></a> 内存运行时更换

Memory runtimes may implement `prepareReload({ retireRuntime, retiringEmbeddingProviders })`
and return `drain()` and `resume()`. Preparation synchronously fences affected
manager acquisition, including lazy and fallback work. Match the exact acquired
adapter objects rather than provider IDs. Managers whose lazy embedding
dependency is not known yet drain conservatively when any embedding adapter
retires; managers with known, unaffected adapters stay live. Drain removes
affected managers from reuse before attempting to close them. It may return `{ errors }` to report
cleanup failures. Resume reopens admission after cancellation, or after publication
when the runtime is retained, even if old cleanup remains unfinished. Retiring
managers must not publish late results into a replacement manager's caches.

准备未使用的运行时必须卸载其管理器引擎。对于没有此挂钩的运行时，如果运行时或嵌入适配器停用，OpenClaw 会调用现有的 `closeAllMemorySearchManagers` 方法（如果提供）。这将关闭所有该运行时的管理器作为尽力清理；它无法识别依赖的管理者或阻止并发管理者收购。

## <a id="browser-meeting-transport-builders"></a> 浏览器会议运输建设者

Use `MeetingPlatformAdapter.defineBrowserMeetingPlugin` from
`openclaw/plugin-sdk/meeting-runtime` for browser-only meeting plugins. A plugin
that also supports dial-in can extend `MeetingSessionRuntime` and delegate its
`releaseBrowserTab` callback to the protected `releaseTrackedBrowserTab` method.
Supply the platform's leave operation and operator messages. The runtime checks
for another active session on the same tab. After a confirmed leave, status reports
the final audio state without searching for a replacement tab.

Official plugins with a custom meeting entry can use `registerMeetingPluginRuntime`
from `openclaw/plugin-sdk/meeting-plugin-entry`. Gateway handlers and the registered
live-caption source share one runtime and wait for its initial transcript policy.

`MeetingPlatformAdapter.createBrowserAdapterOptions` 根据平台页面脚本、权限来源、显示名称、手动操作前缀和重试策略为 `MeetingPlatformAdapter.create` 构建 `browser` 和 `parsing` 选项。 `MeetingPlatformAdapter.createPageScripts` 组装状态、转录、音频捕获和离开脚本，同时插件提供身份和控制源。其 `statusPrelude` 和 `statusCall` 描述符共享工厂的 `platform` 元数据，包括页面全局变量和 audio/manual-action 前缀。

`createStatusPreludeSource` 接受 `lifecycleSource` 和 `manualActionSource` 的源字符串或回调。回调接收来宾姓名、保留身份、虚拟音频输入、麦克风控制和手动操作的共享片段。现有的基于字符串的调用者保留其生成的源。

## Browser meeting configuration

Use `resolveMeetingChromeConfig` and `resolveMeetingRealtimeConfig` from
the production-private `openclaw/plugin-sdk/meeting-config` subpath when sharing browser-meeting settings.
This lightweight entry point parses common Chrome, audio, realtime, and provider-map
fields without loading meeting engines or transports. Pass object records for
each section; the adapter retains its format aliases, in-call timeout default,
realtime instructions, and transcription-provider default. The same subpath exposes
`buildMeetingConfigAudioCommands` for default audio command pairs; command construction
uses the shared audio backend owner without starting it.

## <a id="browser-meeting-status-ownership"></a> 浏览器会议状态所有权

`MeetingPlatformAdapter.createStatusCallSource` 接受可选的 `liveOwnershipSource`：在生成的状态脚本的页面范围中计算的 JavaScript 布尔表达式。当设备枚举、扬声器路由或播放等待完成时呼叫所有权可能发生变化时，请使用它。错误结果会停止路由传递，通过会话的音频清理助手恢复匹配源，退役拥有的网桥，并将输出报告为未路由且可重试。省略该选项会使生成的状态源保持不变。

## <a id="browser-meeting-participation"></a> 浏览器会议参与

现有的 `openclaw/plugin-sdk/meeting-runtime` 入口点公开了 `MeetingSessionRuntime` 上的可选参与方法。为其 `participation` 选项提供 SQLite 插件密钥存储、当前功能、操作验证和提供程序执行器。提供者通过 `observeParticipationSource` 观察已解析的源身份、纪元、修订和最终性；永远不要接受模型参数中的这些字段。 `inspectParticipationSource` 针对跨越异步边界的工作返回快照和实时防护。

参与特定的命名导出为 `runMeetingParticipationWithBrowser`、`MeetingBrowserParticipationAdapter`、`MeetingParticipationRequest`、`MeetingParticipationSource` 和 `MeetingParticipationAttempt`。其他有效负载和选项形状仍然是类型化运行时和适配器签名的一部分，而不是单独的顶级 SDK 别名。

每个会话最多保留 1,024 个实时源，持续时间为首次观察后的两分钟。容量接纳和驱逐使用原始观察顺序，而不是快照重放或校正时间。重复快照保留未更改的保留引用和防护；旧的重播源无法取代完整实时源窗口中的新源。

保留的转录行带有单独的 `provenance` 信封：观察者、可选的 observation/session/document 标识符和观察时间、观察到的说话者标签以及本机 `self`、`other` 或 `unknown` 归属。演讲者标签不是参与者身份。缺失或畸形的归属仍然未知；出处记录永远不会授予参与权。临时行、历史行、自身回显行和其他不可操作行保留独立于 `source` 的出处。

这是保留快照合同，而不是修订日志。未改变的民意调查保持观察标识符不变；无需保留民意调查之间的中间状态。根据现有的保留策略，现有的转录存储将其已存储的话语封装在 `metadata.meetingObservationProvenance` 中。没有单独的观察档案。删除一份 DOM 副本不得最终确定仍具有 Live 副本的源。

浏览器适配器可以实现 `MeetingBrowserParticipationAdapter` 并通过 `runMeetingParticipationWithBrowser` 进行调度。帮助器使用现有的选项卡锁、固定路由和会话防护。可选的准备脚本可以打开控件并等待准备就绪，但不得执行请求的操作。准备完毕后，主机重新验证权限。最终脚本检查页面会话和 URL 并在第一次等待之前同步执行其效果；稍后的等待可能会观察到结果，但不得产生其他效果。只有证明没有发生所要求的效果的拒绝结果才可以设置`correctable: true`。其他会议平台无需更改适配器，并继续报告不受支持的参与。

浏览器分派后取消是尽力而为：效果可能会在主机检测到源过期、更正或会话撤销之前发生。运行时将该结果报告为 `uncertain`；不得将其视为取消或允许重试新请求 ID 的证据。预调度权限检查以及适配器的最终页面会话和 URL 检查仍然需要。

## <a id="worker-provider-allocation-authority"></a> Worker提供者分配权限

工作线程运行时和注册授权可能包括 `nodeBootstrap.linuxToolchainSetup`，这是一个核心拥有的 POSIX 脚本，该脚本在调用引导程序 JavaScript 之前准备受支持的 Node。提供者仅针对 Linux 目标执行它，使用与 bootstrap 相同的操作权限和命令预算。它没有任何凭证。 macOS 和 Windows 提供商保留其提供图像的 Node 合同。

网关在传递给工作器提供者的 `provision` 和 `prepareProvision` 方法的选项中提供 `assertCurrent()`。此所需的运行时回调将操作绑定到实时环境所有者和任何请求的运行。在等待准备之后并在分配、检查点分叉或采用之前调用它。未中止的 `signal` 并不能证明调用者仍然具有权限。进行项目准备的提供商必须使用 `project.assertCurrent()` 编写此回调，以便两个所有者保持当前状态。

该回调属于提供尝试。将其带入返回的准备好的分配闭包中，但切勿将其序列化或将其保留在持久或可重用的准备记录中。尝试结束后，回调将拒绝保留的工作。 Teardown 保留其现有的清理权限，并且在请求运行结束时仍必须解决自有租约。

项目准备可以返回可选的 `recipePreparation` 诊断，其中包含配方源、忽略属性注释、阶段持续时间和故障原因以及最多 16 个 KiB 的输出尾部。可选的传输回调 `recordRecipePreparation` 在声明的配方拒绝之前记录诊断。这些记录既不包含命令定义，也不包含环境值。可选的 `captureSkipped` 原因意味着检测到的设置失败，尽力而为：继续注册，但抑制该分配的检查点捕获，包括稍后的拆卸。将这些记录的事实保存在同一实时供应机构之下；他们不授予新的分配或执行权限。

旧版可选参数形状保持源兼容，直到下一个声明的破坏性插件 SDK 版本为止。它不是一个无能力的运行时路径：当前主机提供此断言，并且捆绑的提供程序在执行工作之前拒绝缺少分配权限。旧主机必须更新才能使用这些提供程序。

## Harness request-policy denials

A native harness that confirms a deployment model-request gate refusal can return
`AgentHarnessModelRequestPolicyError` from `openclaw/plugin-sdk/agent-harness-runtime`
as its prompt error. This host-owned error stops credential and model fallback and
carries fixed operator guidance into lifecycle events and assistant history.
Preserve the Error object through terminal emission; do not replace it with its
message before the lifecycle owner receives it.

Do not use this error for an ordinary upstream 401/403 or an unverified diagnostic
code. Those remain provider failures. A code string alone does not establish a
deployment-policy denial.

## Harness runtime updates

A native harness whose own runtime is too old for the requested model can return
`AgentHarnessRuntimeUpdateRequiredError` from
`openclaw/plugin-sdk/agent-harness-runtime` as its prompt error. Its message must
name the update. The host records the code `harness_update_required` in the
run's failure notice, and Control UI then offers **Start a new session**, which
starts a session on the OpenClaw harness that asks the agent to perform the
update. OpenClaw never installs or updates the runtime itself. Preserve the
Error object through terminal emission, as for request-policy denials.

## <a id="harness-execution-identity"></a> harness执行标识

harness主机的闭包绑定 `preparedEnvironment()` 返回非秘密执行事实。当 `hostExecutionRequired` 为 true 时，使用主机的 `createToolSurfaceAsync()` 执行工具而不是本机运行时 shell 环境覆盖。主机在插件切换之前捕获凭证选择，并在子启动时将其私下绑定。工具构造覆盖不能替代该选择。该工具保留主机现有的批准、来源权限、流程生命周期和故障处理；这一事实不授予任何凭证导出或远程委派权限。没有托管选择的主机会忽略可选事实并保留本机执行默认值。

## <a id="other-top-level-api-fields"></a> 其他顶层 `api` 字段

除了 `api.runtime` 之外，API 对象还提供：

<ParamField path="api.id" type="string">
  插件 id。
</ParamField>
<ParamField path="api.name" type="string">
  插件显示名称。
</ParamField>
<ParamField path="api.config" type="OpenClawConfig">
  此实例注册时提供的只读配置快照。使用默认的混合重新加载模式，对此插件的 `plugins.entries.<id>` 的更改会默认替换其实例并重新运行注册。保留实例在不相关的配置更改中保留其快照。在长期回调中，首选提供的 `cfg`，或者在未传递配置时使用 `api.runtime.config.current()`。
</ParamField>
<ParamField path="api.pluginConfig" type="Record<string, unknown>">
  来自 `plugins.entries.<id>.config` 的插件特定配置，在注册时捕获。对此配置的普通编辑会自动替换混合模式下的实例，除非应用更窄的插件重新加载策略。源或清单编辑仍然需要 [plugin Reload](/cli/plugins#reload)。
</ParamField>
<ParamField path="api.logger" type="PluginLogger">
  作用域日志记录器（`debug`、`info`、`warn`、`error`）。
</ParamField>
<ParamField path="api.registrationMode" type="PluginRegistrationMode">
  Current load mode: `"full"` (live activation), `"discovery"` / `"tool-discovery"` (read-only capability discovery), `"setup-only"` (lightweight setup entry), `"setup-runtime"` (setup flow that also needs the runtime channel entry), `"cli-metadata"` (CLI command metadata collection), or `"memory-backend"` (passive memory backend for the slot owner).
</ParamField>
<ParamField path="api.resolvePath(input)" type="(string) => string">
  解析相对于插件根目录的路径。
</ParamField>

## <a id="where-each-section-moved"></a> 各部分移动的地方

先前单页版本中的每个节标题和命名空间锚点都保留其锚点，因此现有链接（例如 `/plugins/sdk-runtime#api-runtime-subagent`）仍然可以解析。每个条目都指向现在保存内容的页面。

- <a id="config-loading-and-writes" />[配置加载和写入](/plugins/sdk-runtime/config-and-utilities#config-loading-and-writes)
- <a id="reusable-runtime-utilities" />[可重复使用的运行时实用程序](/plugins/sdk-runtime/config-and-utilities#reusable-runtime-utilities)
- <a id="stage-timing-diagnostics" />[阶段定时诊断](/plugins/sdk-runtime/config-and-utilities#stage-timing-diagnostics)
- <a id="plugin-command-runtime-helpers" />[插件命令运行时帮助程序](/plugins/sdk-runtime/agent#plugin-command-runtime-helpers)
- <a id="gateway-service-events" />[网关服务事件](/plugins/sdk-runtime/gateway-and-nodes#gateway-service-events)
- <a id="api-runtime-agent" />[`api.runtime.agent`](/plugins/sdk-runtime/agent#api-runtime-agent)
- <a id="api-runtime-agent-defaults" />[`api.runtime.agent.defaults`](/plugins/sdk-runtime/agent#api-runtime-agent-defaults)
- <a id="api-runtime-llm" />[`api.runtime.llm`](/plugins/sdk-runtime/models#api-runtime-llm)
- <a id="api-runtime-gateway" />[`api.runtime.gateway`](/plugins/sdk-runtime/gateway-and-nodes#api-runtime-gateway)
- <a id="api-runtime-hooks" />[`api.runtime.hooks`](/plugins/sdk-runtime/background-work#api-runtime-hooks)
- <a id="api-runtime-subagent" />[`api.runtime.subagent`](/plugins/sdk-runtime/background-work#api-runtime-subagent)
- <a id="api-runtime-sandbox" />[`api.runtime.sandbox`](/plugins/sdk-runtime/agent#api-runtime-sandbox)
- <a id="api-runtime-nodes" />[`api.runtime.nodes`](/plugins/sdk-runtime/gateway-and-nodes#api-runtime-nodes)
- <a id="api-runtime-tts" />[`api.runtime.tts`](/plugins/sdk-runtime/media#api-runtime-tts)
- <a id="api-runtime-mediaunderstanding" />[`api.runtime.mediaUnderstanding`](/plugins/sdk-runtime/media#api-runtime-mediaunderstanding)
- <a id="api-runtime-imagegeneration" />[`api.runtime.imageGeneration`](/plugins/sdk-runtime/media#api-runtime-imagegeneration)
- <a id="api-runtime-videogeneration" />[`api.runtime.videoGeneration`](/plugins/sdk-runtime/media#api-runtime-videogeneration)
- <a id="api-runtime-musicgeneration" />[`api.runtime.musicGeneration`](/plugins/sdk-runtime/media#api-runtime-musicgeneration)
- <a id="api-runtime-websearch" />[`api.runtime.webSearch`](/plugins/sdk-runtime/media#api-runtime-websearch)
- <a id="api-runtime-media" />[`api.runtime.media`](/plugins/sdk-runtime/media#api-runtime-media)
- <a id="api-runtime-config" />[`api.runtime.config`](/plugins/sdk-runtime/state-and-system#api-runtime-config)
- <a id="api-runtime-system" />[`api.runtime.system`](/plugins/sdk-runtime/state-and-system#api-runtime-system)
- <a id="api-runtime-events" />[`api.runtime.events`](/plugins/sdk-runtime/state-and-system#api-runtime-events)
- <a id="api-runtime-logging" />[`api.runtime.logging`](/plugins/sdk-runtime/state-and-system#api-runtime-logging)
- <a id="api-runtime-modelconfig" />[`api.runtime.modelConfig`](/plugins/sdk-runtime/models#api-runtime-modelconfig)
- <a id="api-runtime-modelauth" />[`api.runtime.modelAuth`](/plugins/sdk-runtime/models#api-runtime-modelauth)
- <a id="api-runtime-state" />[`api.runtime.state`](/plugins/sdk-runtime/state-and-system#api-runtime-state)
- <a id="api-runtime-channel" />[`api.runtime.channel`](/plugins/sdk-runtime/channel#api-runtime-channel)

## <a id="related"></a> 相关内容

- [插件内部机制](/plugins/architecture) — 能力模型和注册表
- [SDK 入口点](/plugins/sdk-entrypoints) — `definePluginEntry` 选项
- [SDK 概览](/plugins/sdk-overview) — 子路径参考

## <a id="decision-model-runtime"></a> 决策模型运行时

`api.runtime.decisions` 是针对小型类型 Choice、有序 Score 和布尔概率批次的闭包绑定可选功能。保留的句柄在消费者退休后拒绝。有关提供商选择、生命周期、故障处理、限制和诊断的信息，请参阅 [ 决策模型](/plugins/sdk-overview/capabilities#decision-models-contract-version-1)。

## <a id="setup-secret-egress"></a> 设置秘密出口

工作线程提供者可以选择实现 `runSetupCommand`，以通过其拥有的租赁传输运行存储库绑定生命周期命令。主机提供准备好的工作区和 HOME、仅接受有界远程环境的脚本工厂以及实时附加的 environment/repository 权限防护。提供商在等待之后和启动之前重新检查该防护。返回`undefined`保留正常节点隧道；受保护的传输错误必须拒绝而不是回退。项目准备的脚本工厂接受相同的有界准备环境。秘密和主机代理凭据仍然由下面的设置出口功能拥有。

私有官方插件入口点 `openclaw/plugin-sdk/secret-egress-runtime` 与 `withConfiguredModelEgress` 一起导出 `withSetupSecretEgress(options, run)`。两者都使用相同的工人拥有的、可撤销的工作授予生命周期。设置选项需要作业拥有的 `AbortSignal` 以及环境名称到共享存储 SecretRefs 的显式映射：

```ts
const { withSetupSecretEgress } = await import("openclaw/plugin-sdk/secret-egress-runtime");
await withSetupSecretEgress(
  {
    signal: job.signal,
    secrets: {
      REGISTRY_TOKEN: { source: "store", provider: "default", id: "REGISTRY_TOKEN" },
    },
  },
  async ({ remoteEnv, caBundle, hostEnv, revoke }) => {
    await bridge.run({ remoteEnv, caBundle, hostEnv, revoke });
  },
);
```

主桥必须将 `hostEnv` 保留在拥有凭证的主机上。它包含经过身份验证的上游代理 URL 和本地 CA 路径。只有`remoteEnv`（密封哨兵）和`caBundle`（公信内容）可以交叉到远程作业；网桥自行安装远程代理和 CA 设置。存储值及其允许的主机通过共享状态读取工作程序一起选择，并且仅注册选定的受保护机密。丢失和代理可读的条目在回调运行之前失败。

安装授权的撤销侦听器后，在回调内注册进程终止侦听器。终止前先中止作业信号，或者先同步调用`revoke()`。保留的凭据在取消、显式撤销、回调结算或工作人员故障后停止授权外出。回调必须在返回之前加入其进程并桥接清理。然后帮助程序停止工作程序并删除临时 CA 文件；它本身不管理远程进程。此功能不添加配置文件密钥或存储数据迁移。

<a id="api-runtime-tasks" />

以前的任务运行时不再可用。请参阅 [removed Tasks 和 TaskFlow APIs](/plugins/sdk-migration/removed-surfaces#tasks-and-taskflow-apis-removed) 了解本机所有者的替代方案。

### <a id="bounded-stale-reads"></a> Bounded 陈旧读取

`openclaw/plugin-sdk/collection-runtime` 为元数据读取器导出 `createStaleWhileRevalidateCache`。它合并刷新、限制保留条目和活动负载，并返回 `{ value, stale }`。负载在外部请求之前保留其凭证和服务权限检查。在提供任何结果之前重新验证每个调用者。 `allowStale: false` 等待新鲜感； `refresh: true` 替换旧负载。 `clear()` 废弃待处理的缓存发布。缓存密钥必须包含所属身份或修订版本；缓存从不提供授权。

`createStaleWhileRevalidateCache` 来自 `openclaw/plugin-sdk/collection-runtime` 将先前成功的值（或 `undefined`）传递给其加载回调，包括显式刷新。将 HTTP 验证器保留为该值，以便逐出、清除和失败的刷新一起淘汰表示及其验证器。加载器必须将先前的值视为不可变的。

### <a id="worker-provisioning-status"></a> Worker配置状态

工作线程提供者可以在配置期间调用 `options.reportStartStatus` 来发布尝试范围的快照或冷启动事实。环境状态和会话放置将这些事实暴露为 `startStatus`；当尝试完成或失去权限时，主机关闭回调。仅在声明捕获时报告捕获进度。这些显示事实不会改变分配或注册所有权。

## Runtime schema validation

`openclaw/plugin-sdk/runtime-profile` exports `getRuntimeExecutionProfile()` and
`RuntimeExecutionProfile` for choosing an implementation appropriate to the host.
The profile is a process-stable build fact, not execution authorization.

`openclaw/plugin-sdk/json-schema-validator` exports
`createJsonSchemaValidatorProvider({ dialect, formats, validateSchema?, duplicateIds? })`
for codegen-free JSON Schema checks. The provider owns schema preparation, reference
registration, and cached checks. `formats` defines assertion formats; an empty map
keeps formats as annotations. Set `validateSchema: true` when a consumer requires
metaschema admission, and `duplicateIds: "reject"` when a new schema cannot reuse a
registered root ID. The defaults preserve MCP's existing schema-admission behavior.
Keep one provider per reference namespace; use a new provider when schemas must not
retain references to previously registered IDs.
