---
summary: "OpenClaw 动态工具如何暴露于 Codex 应用程序服务器轮流"
read_when:
  - "您需要知道Codex可以调用哪些OpenClaw工具"
  - "您正在更改动态工具加载或排除"
  - "您正在调试 Codex 工具负载"
title: "Codex 动态工具"
sidebarTitle: "动态工具"
---

哪些 OpenClaw 动态工具达到 Codex 转弯，以及如何加载它们。 [Codex harness参考 ](/plugins/codex-harness-reference) 的一部分； [ 每个部分移动的位置](/plugins/codex-harness-reference#where-each-section-moved) 列出每个部分。

## <a id="dynamic-tools"></a> 动态工具

Codex 动态工具默认加载 `searchable`，与 `deferLoading: true` 一起暴露在 `openclaw` 命名空间下。 OpenClaw 通常不会公开重复 Codex-native 工作区操作或 Codex 自己的工具搜索界面的动态工具：

- `read`
- `write`
- `edit`
- `apply_patch`
- `exec`
- `process`
- `dispatch_action`
- `tool_describe`
- `tool_search`

`progress_card` 未使用这些本机工作区工具进行过滤。它仍然可以通过 OpenClaw 动态工具桥作为持久会话状态表面。

When the native surface is disabled, OpenClaw publishes allowed dynamic tools
directly instead of requiring unavailable native discovery. This includes managed
GitHub identity and sandbox-backed execution. Native-enabled threads retain
searchable, direct, and code-mode-only loading. In native JavaScript `exec`,
`ALL_TOOLS` and `tools` are JavaScript globals, never shell environment variables.
OpenClaw shell tools execute operating-system commands.

当有限的运行时允许列表禁用原生 Code Mode 时，OpenClaw 会发送一个空的执行环境选择。在这种直接、无沙箱的情况下， OpenClaw 会保留经过策略过滤的 `exec` 和 `process` 工具，作为 Shell 后备方案。运行时允许列表和 `codexDynamicToolsExclude` 仍然适用。

`tools.gatewayPolicy` adds a required allowlist for Gateway-supplied tools and
their actions. The adapter applies it after tool additions and exclusions, to
both declarations and executable callbacks. It does not restrict Codex-native
coding tools or subagents. Existing ordinary restrictions and
`codexDynamicToolsExclude` can narrow access further.

Callbacks check the deployment policy captured when their tools are constructed,
including calls from restored threads. Policy changes require a Gateway restart
or replacement after affected old work ends. Reconstructed callbacks use the new
policy; saved native declarations retain their fingerprint, so a previously
advertised tool can return a policy denial. Direct human Gateway administration
keeps its existing permissions.

While native children protect a managed parent thread, OpenClaw retains the
declarations accepted by that thread. Each turn still uses fresh executable
bindings and current authority; removed tools and changed definitions remain
unavailable until the thread can accept new declarations. Conversation context
travels through the existing parent-local inference relay on each request, while
configured policy stays in the native thread. Connections without that relay
retain their existing creation-policy checks.

Most remaining OpenClaw integration tools, such as messaging, media, cron,
browser, nodes, gateway, and `web_search`, are available
through Codex tool search under that namespace. This keeps the initial model
context smaller. A small set of tools stay directly callable regardless of
`codexDynamicToolsLoading`, because Codex tool search can be unavailable or
resolve a connector-only universe: `agents_list`, `sessions_spawn`, and
`sessions_yield`. `sessions_spawn` is the only subagent tool: OpenClaw turns off
Codex native multi-agent (`agents.enabled`, `features.multi_agent`,
`features.multi_agent_v2`) on every thread it starts or resumes, because native
children cannot run OpenClaw tools and the native tools would duplicate
`sessions_spawn` in every request. A parent resumed this way no longer has
native collaboration tools; OpenClaw still observes native children that were
already running and routes their results to the parent.
Message-tool-only source replies also stay direct, since that is a
turn-control contract.

Codex Code Mode 会将通用的 OpenClaw 动态工具结果投影为文本。在读取字段之前，请先解析 JSON 结果。 嵌套的动态调用由 Codex 运行时串行化，因此 `Promise.all` 不会并发提交这些调用；启动收集器子任务时，请使用有界的顺序启动循环。

标记为 `catalogMode: "direct-only"` 的工具（包括 OpenClaw `computer` 工具和常规代理 `openclaw` 委派）分组在 `openclaw_direct` 下。 OpenClaw 将该名称空间添加到 Codex 的 `features.code_mode.direct_only_tool_namespaces` 列表中，而不替换操作员提供的条目。因此，Codex 在普通线程和仅代码模式线程中将这些工具公开为 `DirectModelOnly`，而不是通过嵌套代码模式 `tools.*` 调用路由它们。这保留了带有图像的结果，否则嵌套的代码模式会展平为文本。它还保留对直接模型调用的委派人工批准：生成的脚本单元不得让模型在批准仍在等待时完成其轮次。

仅当连接到无法搜索延迟动态工具的自定义 Codex 应用程序服务器或调试完整工具有效负载时，才设置 `codexDynamicToolsLoading: "direct"`。

For supported checks before inference, see
[Codex pre-turn verification](/plugins/codex-harness/commands#verify-tool-access-before-a-codex-turn).

## Protected conversation continuity

While native work protects a thread, OpenClaw retains its accepted tool declarations.
Those declarations do not grant execution: current tools and fallback executors must
still match the accepted description and canonical JSON schema after preparation.
Changing object-key order is compatible; changing the declaration is not. Invalid
saved catalog receipts stop reuse without replacing the thread or repairing its receipt.

Inbound and private-completion producers identify their exact transient conversation
context within `extraSystemPrompt`. Codex delivers the complete current snapshot,
together with current tool bindings, through the existing parent-local inference
and native developer-handoff paths. Managed inference receives it on every admitted
parent request, including immediate post-compaction continuation; native
additional-context deduplication is not used.

Without a parent-local inference relay, OpenClaw also keeps the initial conversation
snapshot in creation policy because native compaction can discard injected history
before the host can refresh it. Reused threads receive a full handoff before each
turn and after compaction, but a protected thread still refuses a changed creation
snapshot instead of replacing or borrowing that thread. As with the existing native
refresh handoff, an immediate native continuation can precede the host callback and
therefore lack fresh turn context. No new durable cache is added.
Configured conversation policy, execution hints, and caller-added instructions
remain part of persistent thread identity. Invalid or stale annotations leave the
full prompt persistent. Other harnesses still receive the complete prompt unchanged.
