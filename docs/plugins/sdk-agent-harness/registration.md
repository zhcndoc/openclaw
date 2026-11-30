---
summary: "注册 AgentHarnessV2，以及可选的隔离完成和委托执行功能"
read_when:
  - "您正在编写调用 `api.registerAgentHarness` 的插件条目"
  - "您正在实施 `runIsolatedCompletionV2`"
  - "您需要让受信任的插件执行您的工具拥有的会话"
title: "注册代理harness"
sidebarTitle: "登记"
---

注册调用本身以及注册的工具可以添加的两个可选功能：一个新的免工具推理调用，以及同意受信任的委托执行现有的模型锁定会话。 [Agent harness插件 ](/plugins/sdk-agent-harness) 参考的一部分。

## <a id="register-a-harness"></a> 注册一个 harness

**导入：** `openclaw/plugin-sdk/agent-harness`

For an ephemeral `/btw` answer, a native `runSideQuestion` hook can call
`params.prepareIsolatedSideQuestion()`. The host supplies the sanitized conversation,
current images, system prompt, exact model credential, deadline, and a live authority
check for a fresh tool-free completion. Serialize the context, then call the returned
`prepareRequest` inside the completion deadline before sending it. This preserves
the host's final request policy. Send only its returned text and images, keeping
image order when converting them to native attachments. If the result has
`kind: "handled"`, return its `result`: the
host's session-fork owner has already answered the question. Do not persist either
result in the parent conversation or reuse the preparer after the hook returns.

```typescript
import type { AgentHarnessV2 } from "openclaw/plugin-sdk/agent-harness";
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";

const myHarness: AgentHarnessV2 = {
  id: "my-harness",
  label: "My native agent harness",

  supports(ctx) {
    const routeSupportsHarness =
      ctx.modelProvider?.runtimePolicy?.compatibleIds.includes("my-harness") === true;
    const canReproduceRequest = ctx.modelProvider?.requestTransportOverrides !== "present";
    return ctx.provider === "my-provider" && routeSupportsHarness && canReproduceRequest
      ? { supported: true, priority: 100 }
      : { supported: false, reason: "effective route is not harness-compatible" };
  },

  async runAttempt(params) {
    // Start or resume your native thread.
    // Use params.prompt, params.tools, params.images, params.onPartialReply,
    // params.onAgentEvent, and the other prepared attempt fields.
    return await runMyNativeTurn(params);
  },
};

export default definePluginEntry({
  id: "my-native-agent",
  name: "My Native Agent",
  description: "Runs selected models through a native agent daemon.",
  register(api) {
    api.registerAgentHarness(myHarness);
  },
});
```

此通用示例中故意没有 `authBootstrap`。仅当harness满足 [harness 拥有的身份验证引导合同 ](/plugins/sdk-agent-harness/core-ownership#harness-owned-auth-bootstrap) 时，才添加 `authBootstrap: "harness"`。

<a id="executor-controller-plugins" />

### Hosted workspaces and executor lifecycle

具有提供者管理的工作区的harness可以声明 `workspaceEnvironment: { kind: "provider-hosted", label: "Provider workspace" }`。网关将此元数据投影到配置的 model/runtime 选择上，以便 Control UI 可以区分托管工作区与本地文件夹和云工作人员。仅将其声明为活动托管配置，而不是自托管执行器。此演示元数据不授予可用性、身份验证、放置或文件同步功能；那些人留在他们现有的主人那里。

`api.registerAgentExecutorController` has been removed. For Agents API
self-hosted execution, configure an external lifecycle owner for session-scoped
startup, reconnection, and cleanup; see the
[self-hosted execution guide](/plugins/agentsapi#self-hosted-execution).
This does not automatically replace an existing controller plugin. Before
upgrading, retire its controlled sessions using the previous OpenClaw version
and original plugin, verify their executors stopped, then remove
`executorController` configuration. Saved controlled bindings are retained and
refused until that cleanup is complete.

The published `AgentExecutorController`, `AgentExecutorBinding`, and
`AgentExecutorContext` types remain available for compatibility.
`resolveAgentExecutorController(pluginId)` now reports that the capability has
been removed; it cannot resolve an active executor controller.

`reset` 无法解决所需本地工作的harness将从 `openclaw/plugin-sdk/agent-harness-runtime` 中抛出 `AgentHarnessSessionCleanupError`。主机等待其他清理回调，然后在替换本地会话之前拒绝重置。普通的重置挂钩错误仍然会尽力解决。回复驱动的重置在提交会话边界之前使用相同的必需清理检查。

### <a id="isolated-completion"></a> 隔离式完成

可选的 `runIsolatedCompletionV2(params)` 能力服务于这样的产品路径：它们需要一次全新的、仅提示词的推理调用，并使用字面意义上的空模型可调用工具界面。Core 会传入 provider 和 model id、提示词、截止时间控制，以及一个已准备好的 `authorization`：

- `owner: "host"` 包含精确的传输 `model` 和已解析的 `auth`
- `owner: "harness"` 包含准备好的运行时认证计划，以及限制为该调用所选单个 profile 的凭据快照。Core 负责自动回退顺序，并针对每个候选项分别调用 harness

提供后，`onRequestComplete(durationMs)` 通过结算报告推理调度，包括调度失败。在运行时的请求边界进行测量，而不是围绕其整个完成方法：凭证、模型、客户端以及会话准备和请求后清理被排除在外。准备失败不得报告请求时间。当harness未报告持续时间时，Core 不会发明持续时间。

代理 API 是字面上的空工具表面的记录例外：它创建一个没有执行程序、提供的函数、Web 搜索、保险库或子代理的新会话，但该服务可能保留内置帮助程序。默认情况下启用此限制模式。拒绝工具轴承输出不会阻止助手在推理过程中采取行动。需要字面零工具保证的调用者必须选择提供它的运行时。

每个新的隔离完成都使用其承认的运行时生成的配置和 agent/workspace 目录。在该生成准备期间，显式模型、身份验证配置文件和运行时选择保持固定。注册表准备选择提供者和工具所有者，包括其声明的工具依赖项。准备工作不会仅因为代理选择内存或上下文引擎插件而添加它们，也不会添加不相关的启动插件，并且不采用网关代理功能。

主机授权的调用必须使用提供的模型和凭证，不得替换。使用共享主机准备的完成帮助程序来保留准确的路线、截止日期、采样选项和空工具表面。当计划将授权留给harness时，harness授权的调用可能仅解析提供的准备好的路线和范围配置文件，或harness的本机帐户。harness不得切换路由、重用本机线程、附加工具、调用代理生命周期挂钩或传递输出。

要在实用模型设置中报告相同的执行路线，harness可以添加 `resolveIsolatedCompletionRuntime({ authorizationOwner })`，其中所有者是 `"host"` 或 `"harness"`。当授权所有者使用共享主机准备的完成帮助程序时，返回 `"openclaw"`；当工具执行调用时，返回 `"self"`。如果没有此挂钩，设置将报告harness本身。保持选择器同步且无副作用，并在隔离调度中重用它，以便报告的路由跟随执行。

提供后，在准备等待之后以及每次凭证移交、推理请求或流程开始（包括重试）之前立即调用 `params.assertCurrent()`。它重新验证调用者的实时权限，并在完成结束时过期。抛出的断言结束执行；不要将其视为凭据失败或使用其他配置文件重试。继续兑现`abortSignal`；授权到期后，清理工作必须保持可用。

Return `{ assistant: AssistantMessage }`. Core accepts only terminal text/thinking
content with a `stop` or `length` stop reason; tool calls, failed stops, and empty
output are rejected. Title requests set `outputTextPolicy: "strict-visible"`:
keep reasoning separate without recovering ambiguous reasoning as visible text;
an empty visible result is valid. The host-prepared helper maps this policy to
strict parsing before recovery. Omission preserves ordinary recovery behavior.
CLI-backed title calls also allow clean empty output without a silent-reply token;
ordinary CLI calls still reject empty responses.
Older external harnesses may ignore the policy; a final title filter cannot
restore provenance that a harness already discarded, so this is not a universal
reasoning-privacy guarantee. Except for the documented Agents API limitation,
if the harness cannot enforce isolation, omit the capability.
Callers that require isolated completion then reject the run before invoking that
harness; OpenClaw does not replay the request through another runtime.

`outputSchema`, when present, carries an advisory JSON Schema for native
final-output constraint. The host forwards the schema by reference only when
its JSON encoding fits within 1 KiB; otherwise it is not forwarded natively.
Callers must not mutate it after handoff. Harnesses may use the schema when
their transport supports structured output. A
harness may retry with a prompt-level constraint when its transport explicitly
rejects the schema dialect; callers remain responsible for validating the
returned value.

Plugin callers request isolated execution through
`api.runtime.llm.complete({ execution: { mode: "isolated-agent-runtime" } })`;
the harness callback is the provider-side enforcement SPI, not a second caller
API.

旧版仅支持宿主认证的 `runIsolatedCompletion(params)` 能力已弃用，但在 2026-10-12 之前仍可供外部插件使用。对于由 harness 负责或原生认证的场景，请实现 V2；当只有旧版能力存在时，OpenClaw 永远不会凭空创建宿主凭据。

即使 OpenClaw 发送空工具列表，本机代理服务器通常也具有环境内置工具。为新的转变禁用并证明这些本机功能，使用可以序列化真正的零工具请求的单独传输，或者不支持该功能。代理 API 保留上述记录的异常，直到其服务可以强制执行该边界。

审计证据遵循相同的界限。 OpenClaw 可以记录注册的插件所有权并运行许可，但它不能声明来自 ACP 更新或记录的外部本机副作用。完全在该运行时内的副作用是 `unsupported`，除非适配器在操作之前调用 OpenClaw-owned 回调。不要从本机工具状态事件重建回调。

### <a id="delegated-execution"></a> 委托执行

harness所有者可以将 `delegatedExecutionPluginIds` 设置为需要执行现有模型锁定会话的受信任插件的 ID，例如继续 Codex- 支持的对话的语音传输。这是静态所有者同意，而不是核心许可名单。保持狭窄。

Delegates receive only work admission and embedded execution. OpenClaw requires
the exact stored session key, store path, and session id; `modelSelectionLocked:
true`; and matching `agentHarnessId` and `agentHarnessRuntimeOverride` values.
The run is then scoped through the harness owner. Session creation, patching,
reset, deletion, archive, and Gateway mutation remain owner-only.
