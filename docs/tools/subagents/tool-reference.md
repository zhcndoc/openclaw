---
summary: "上下文模式和 sessions_spawn、sessions_yield 和子代理工具合约"
title: "子代理工具参考"
read_when:
  - "您正在调用 sessions_spawn 并需要其参数"
  - "您需要在隔离子上下文和分叉子上下文之间进行选择"
  - "您正在等待 sessions_yield 的子结果"
---

## <a id="context-modes"></a> 上下文模式

非线程本机子代理开始隔离，除非调用者明确要求分叉当前记录。线程绑定生成遵循 `threadBindings.defaultSpawnContext`，默认为 `fork`。当子级必须以干净的上下文开始时，显式传递 `context: "isolated"`。

| 模式       | 何时使用                                                                                                                          | 行为                                                                                |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `isolated` | 新研究、独立实现、耗时的工具工作，或任何可以在任务文本中简要描述的内容                            | 创建一个干净的子成绩单。非线程生成的默认值；降低代币使用量。 |
| `fork`     | 取决于当前对话、之前的工具结果或请求者记录中已存在的详细说明的工作 | 在子会话开始前，将请求者对话记录分叉到子会话中。       |

请谨慎使用 `fork`。它适用于依赖上下文的委派，而不是清晰任务提示的替代品。

## <a id="tool%3A-sessions_spawn"></a><a id="tool-sessions_spawn"></a> 工具：`sessions_spawn`

Pass optional `user` (an admitted participant's verified `requester_profile.id`)
to select that person's authority for a new child. Omit it to keep the active
execution's original requester, including after collaborative steering. New child
admission resolves current destination policy for that requester; accepted work
survives normal parent completion, while revocation still stops it. The child does
not inherit the parent's participant roster. Selecting a person does not
establish that they requested or approved the work.

启动在生成会话的子代理队列上运行的子代理，每会话并发数为 [](/tools/subagents/operations#concurrency)。普通一次性运行使用 `deliver: false` 并通过完成交付返回给请求者；收集器、安静运行和直接线程回复使用 [ 完成路径 ](/tools/subagents/slash-command#spawn-behavior)。

可用性取决于调用者的有效工具策略。内置`coding`和`messaging`配置文件包括`sessions_spawn`、`sessions_yield`和`subagents`； `minimal` 没有。 `full` 允许使用每种工具。使用 `tools.alsoAllow` 添加这些工具，或使用上面的配置文件之一，以便代理在自定义的较窄配置文件上仍应委派工作。 Channel/group、提供程序、沙箱和每代理 allow/deny 策略仍然可以在配置文件阶段后删除该工具。使用同一会话中的 `/tools` 来确认有效刀具列表。

受通道、组或每个发送者工具策略限制的发件人可能仅启动同一代理的隐藏助手。 `visible: true` 和另一个 `agentId` 被拒绝，包括 ACP 生成。隐藏助手继承受限工具、工作空间和会话根；他们无法选择另一个 `cwd`、项目或托管工作树。当 ACP 无法强制执行继承的工具或文件系统限制时，它还会拒绝生成；在这种情况下请使用 `runtime: "subagent"`。普通的全局、代理和配置文件工具策略本身并不强加此规则。所有者授权的自动化保留自己的调度策略和工作空间；普通访客无法通过工具白名单获得该权限。

在引入此规则之前创建的子项缺乏发送者策略出处。他们现有的工具 allow/deny 快照仍然适用，但启动新的助手来应用继承的生成限制。

**默认值：**

- **Model：** 同一代理本机子代理继承呼叫者的活动模型，包括会话和一次性覆盖，除非您设置 `agents.defaults.subagents.model`（或每代理 `agents.entries.*.subagents.model`）。继承的模型 ID 会被准确保留，即使它包含提供者前缀也是如此。跨代理生成使用目标代理的配置模型。 ACP 运行时生成使用相同配置的子代理模型（如果存在）；否则，ACP harness将保留其自身的默认设置。显式的 `sessions_spawn.model` 仍然获胜。
- **Account:** native children do not inherit the caller's selected account (a `/model ...@profile` pin or personal account), including with `context="fork"`; provider and model inheritance follow the Model rules above. An `@<profile>` suffix on the resolved child model pins its account, including an explicit `sessions_spawn.model`, a configured subagent model, or the target agent's primary model when used for a cross-agent spawn. Without a suffix, the child uses its target agent's [auth order](/tools/subagents/nesting#authentication). The suffix names a shared auth profile. A personal account cannot be selected this way: `visible: true` creation rejects it, because only an authenticated human can select one. Fallback from a pin follows the [pin rules](/concepts/multi-user#pin-and-default-rules), including the Claude CLI exception. ACP runtime spawns reject an `@<profile>` suffix on an explicit `sessions_spawn.model` override.
- **Thinking:** native sub-agents inherit the caller's explicitly selected thinking level, including one-shot thinking overrides, unless you set `agents.defaults.subagents.thinking` (or per-agent `agents.entries.*.subagents.thinking`). Unselected native children use their own model default. ACP runtime spawns also apply the target agent's `thinkingDefault`, then its per-model `agents.entries.*.models["provider/model"].params.thinking` or the shared `agents.defaults.models["provider/model"].params.thinking`. An explicit `sessions_spawn.thinking` still wins. Native children save this preference at creation and use subsequent session preference edits when they launch.
- **快速模式：启用群的**，仅当解析的子提供程序和模型与请求者的活动模型匹配时，本机子代理才会继承请求者的设置。不同的子模型使用自己的默认值。显式 `sessions_spawn.fastMode` 值（`true`、`false` 或 `"auto"`）优先；解析为同一模型的别名保留继承。
- **运行超时：** 传入 `runTimeoutSeconds` 可为特定的原生、ACP 或可见子代理运行设置超时。省略时，OpenClaw 使用已配置的 `agents.defaults.subagents.runTimeoutSeconds`；否则回退为 `0`（无超时）。显式设置为 `0` 会禁用该次运行的超时。
- **进程生命周期：** 分离的 OpenClaw 子代理拥有独立的运行生命周期。在外部 CLI 后端中创建的后台任务则不同：它与父 CLI 子进程共享生命周期，并会在父进程达到 `agents.defaults.timeoutSeconds` 时停止。
- **Task delivery:** hidden and visible native sub-agents receive their delegated task in a user message appended after any forked history. Model-only runtime context identifies the current assignment; the Control UI displays only the task text. Hidden sub-agents receive exact child and requester session identities (omitted for `blind` children), their label, and requester channel alongside the assignment. Their system prompt carries shared runtime rules, keeping its prefix reusable across equivalent child spawns. Inherited conversation remains background context.
- **Parent provenance:** visible children receive a verified parent marker on their opening task and on `sessions_send` follow-ups from their stored spawning parent, including after a reset. The opening task is labeled as a spawning-parent assignment. Follow-ups keep the generic inter-session data warning while carrying the verified parent metadata. Parent messages remain agent-authored and do not grant additional tool permissions or override your explicit instructions; messages from other sessions keep the same warning without the parent marker.
- **Audience:** when Draft sessions are enabled, a child spawned from a Draft session starts as Draft before receiving its task or forked history. This applies to hidden helpers, visible sessions, and admitted ACP children. `visible: true` controls navigation and persistence, not sharing. Publishing the parent later does not change the child's audience.
- **Disabled Draft creation:** spawning a new child from an existing Draft is refused while Draft creation is disabled, including when the policy changes during preparation. Continue in the existing Draft or ask an administrator to enable Draft creation. Work in an already-created child can continue.

拥有 `operator.sessions.write` 的来宾可以为自己的沙盒工作启动隐藏的本机子项，并接收私人父项完成内容。孩子保留发起人的权威和榜样限制。请参见 [ 操作员范围](/gateway/operator-scopes#scope-levels)。

Native sub-agent continuations after descendant completion or a `sessions_send`
follow-up preserve the recorded run timeout, including `0`
for no timeout, while the recorded session identity still matches. A replaced
session or a registration without a captured identity uses the ordinary agent
timeout instead. Steering an active turn keeps that turn's existing budget.
This includes rows persisted by v2026.9.6 without a captured identity: their next
continuation uses `agents.defaults.timeoutSeconds` (default: 48 hours), even if
their stored `runTimeoutSeconds` is `0`.
Completion, give-up, and pause wakes use the requester's own timeout: its recorded
sub-agent budget if registered, otherwise `agents.defaults.timeoutSeconds`
(default: 48 hours). A child's timeout never becomes its requester's wake budget.

Accepted native sub-agent spawns report their actual initialized `context`
(`fork` or `isolated`), including `isolated` when a requested fork exceeds the
parent-context size cap. The size check includes context added since the latest
model response, such as completed tool output, and respects compaction and reset
boundaries. An oversized fork starts isolated with an explanatory note. Spawns
also include resolved child model metadata:
`resolvedModel` contains the applied model ref and `resolvedProvider` contains
the provider prefix when the ref has one. Native subagent and visible-session
spawns also report `resolvedRuntime`, the runtime the child resolves to (for
example `openclaw` or `claude-cli`), and `resolvedAuth`, the credential kind:
`api-key`, `oauth`, `token`, `native` for a CLI runtime's own login (for
example the Claude CLI's sign-in, which the CLI owns), `unavailable` when the
selected route has no credential, or `unknown`. A harness login that reports
its credential kind shows that kind, so a Codex child signed in with an API key
reads `api-key`, as `session_status` does. `resolvedAuthProfile`
names the auth profile that supplies the credential (`personal account` for
personal account profiles). Together they show whether the child bills through
an API key or a subscription login, with one exception: `native` does not tell
a Claude CLI signed in with an API key, an `apiKeyHelper`, or a third-party
provider login apart from a claude.ai subscription login, because the Claude
CLI discovery reports one mode for every login method (`session_status` shows
`native (claude-cli)` for all of them). They describe the primary model at spawn
time; the run re-resolves credentials when it starts and may use a configured
fallback. Before the Gateway has published its prepared model facts (for
example right after startup), a CLI or harness runtime's own login is not
visible, so those children read `unknown`. Cloud-placed visible sessions omit
them because the worker's credentials are not visible to the Gateway.

### <a id="cloud-placement"></a> 云投放

`placement` is optional. Omit it to default to local execution, or select local
execution explicitly with `{ "kind": "local" }`. Both forms support native
subagents (including hidden review and test workers), visible sessions, and ACP
runs under their existing runtime and visibility rules. Local placement does not
accept cloud selectors. Do not supply dummy profile, OS, or machine identifiers.
An existing local worktree needs only `cwd`, not `worktree: true`, when the
session's filesystem policy permits that location. With an explicit permission
mode, changing a hidden native child's `cwd` does not widen its inherited
recorded session root. For work outside that root, the operator must use a
session whose recorded root includes the target repository. Required roots,
sender restrictions, and container mount boundaries still apply. For example:

```json
{
  "task": "Review the current changes and report findings",
  "runtime": "subagent",
  "mode": "run",
  "cwd": "/path/to/existing/worktree",
  "placement": { "kind": "local" },
  "completionTarget": "parent"
}
```

在此示例中省略 `placement` 具有相同的本地行为。对于有意的云执行，请使用 `visible: true`、`worktree: true` 和真实配置的配置文件。无效放置、混合 local/cloud 选择器和失败的云放置不会回退到本地执行。

使用 `sessions({ action: "cloud_profiles" })` 发现配置的配置文件。该列表最多返回 32 个摘要，并在其他页面可用时提供 `nextOffset`。将该值作为 `offset` 传递。请求 `sessions({ action: "cloud_profiles", profileId: "build" })` 以获取该配置文件的操作系统、可用性、默认值和每个 OS 机器类别。 Discovery 读取与 Control UI 相同的提供商编写的目录，而不是配置文件设置或凭据。

然后使用选定的标识符启动子进程：

```json
{
  "task": "Run the project tests on Linux and report failures",
  "visible": true,
  "worktree": true,
  "placement": {
    "kind": "profile",
    "profileId": "build",
    "os": "linux",
    "machineClass": "tiny"
  }
}
```

云放置需要实时托管网关会话；独立和本地嵌入的传输在创建之前会被拒绝。云生成在返回接受之前等待放置；接受并不意味着任务已经完成。结果包括已解析的布局和正常子 session/run 标识符。现有的生成策略、子限制、继承的工具限制和网关放置授权仍然适用。

`childSessionKey` 的错误意味着子项被保留。 `initialTaskStatus: "not-sent"` 表示该工具未提交其初始任务； `"unknown"` 表示已尝试接受任务但未确认。在重试之前检查该子项及其位置。不要仅仅因为配置或初始回复超时而重复生成。无法注册的尝试任务通过精确运行取消来解决；它的会话和工作人员被保留以供检查。

To run the child on one paired device instead, pass that device's node ID (the `nodeId` the `nodes` tool reports):

```json
{
  "task": "Run the macOS UI tests and report failures",
  "visible": true,
  "worktree": true,
  "placement": { "kind": "device", "deviceId": "<paired-device-id>" }
}
```

The Gateway dispatches the child with the same checks as `sessions.dispatch` with `deviceId`: the device must be paired and connected, and it must support the child's runtime and execution mode. Otherwise the spawn returns an error naming the device and the reason, keeps the child with `initialTaskStatus: "not-sent"`, and runs nothing elsewhere. On success, the receipt's `placement` names the selected device. See [Placement and machine selection](/gateway/cloud-workers/placement-and-machine-selection) for device requirements.

Selecting a cloud profile or paired device is available only to Gateway-side visible spawns. The restricted cloud-worker spawn tool keeps its existing parent-profile inheritance contract; it does not accept a different profile, OS, or size.

### <a id="delegation-prompt-mode"></a> 委派提示模式

`agents.defaults.subagents.delegationMode` 仅控制提示引导；它不会改变工具策略或强制授权。如果没有显式设置，OpenClaw 在每个代理的主会话中使用 `prefer`，在每个其他会话中使用 `suggest`。

- `suggest`：保持标准提示轻推以使用子代理进行较大或较慢的工作。
- `prefer`：告诉代理保持响应并委托比通过 `sessions_spawn` 直接回复更复杂的事情。

显式默认或每个代理设置始终获胜，包括主会话中的 `suggest` 和其他地方的 `prefer`。每个代理覆盖使用 `agents.entries.*.subagents.delegationMode`。

在任一模式下，内部 QA、研究、编码、审查和测试通道都使用普通子代理并将其结果返回给父任务。仅当用户请求单独的会话或需要独立重新访问和指导工作时，才将 `sessions_spawn` 与 `visible: true` 结合使用。单独的 PR 或报告、长运行时间或独立的工作树并不能证明持久侧边栏会话是合理的。请求子代理并不要求单独的会话。

```json5
{
  agents: {
    defaults: {
      subagents: {
        delegationMode: "prefer",
        maxConcurrent: 4,
      },
    },
    entries: {
      coordinator: {
        subagents: { delegationMode: "prefer" },
      },
    },
  },
}
```

### <a id="tool-parameters"></a> 工具参数

<ParamField path="task" type="string" required>
  子代理的任务描述。
</ParamField>
<ParamField path="taskName" type="string">
  用于在后续状态输出中标识特定子任务的可选稳定句柄。必须匹配 `[a-z][a-z0-9_-]{0,63}`，且不能是保留目标，例如 `last` 或 `all`。
</ParamField>
<ParamField path="label" type="string">
  Optional short task title shown in session transcripts, and in the session sidebar for visible sessions. Name the work being done, not the agent; it is set on the child session at run start. Retained progress cards shorten this title to at most 120 UTF-16 code units without splitting surrogate pairs. The stored label stays unchanged.
</ParamField>
<ParamField path="agentId" type="string">
  当 `subagents.allowAgents` 允许时，在另一个配置的代理 ID 下生成。
</ParamField>
<ParamField path="cwd" type="string">
  Optional task working directory for the child run. Native sub-agents still load bootstrap files from the target agent workspace; `cwd` only changes where runtime tools and CLI harnesses do the delegated work. Workspace-contained OpenClaw file tools resolve paths against `cwd`; configuration-only containment binds their root there. An explicit permission mode keeps the recorded session root, even when `cwd` changes. On the host, file tools also admit registered linked worktrees of the bound repository, checking registration at each write. Other repositories and Git metadata remain excluded; container mount boundaries still apply. Codex-native edits require a worktree selected as the turn cwd, including through `worktree: true`. For visible sessions, paths outside configured agent workspaces require `operator.admin`. With `worktree: true`, omitting `cwd`, `projectId`, and `projectGitUrl` inherits the same-agent parent's live managed repository or registered project, including an existing session opened directly at the registered project root. Otherwise the target agent workspace is used. For manually created linked worktrees outside the agent workspace, pass the repository as `cwd` at each spawn level when the session and sender policy permit it. A repository path in `task` or an `exec` `workdir` does not bind file tools. For a configuration-only host root escape, use an existing worker bound to the authorized repository, or start one with that repository as `cwd`; the existing worker cannot rebind itself. A recorded-root rejection requires an operator-authorized session whose root includes the target. This does not lift sender, container mount, or required-root restrictions.
</ParamField>
<ParamField path="projectId" type="string">
  Select a registered project through the same managed-project flow as New session. Native sub-agents only; hidden children ignore this selector unless `worktree: true`. Mutually exclusive with `projectGitUrl` and `cwd` when selecting a project. Registry selection does not grant arbitrary host-path access or bypass sandbox containment.
</ParamField>
<ParamField path="projectGitUrl" type="string">
  通过新会话的现有准备流程，为托管克隆选择 GitHub、HTTPS 或 `git@github.com` 存储库 URL。需要`visible: true`；与 `projectId` 和 `cwd` 互斥。本地路径、文件 URL 和非 GitHub 主机将被拒绝。现有网关 GitHub 凭证和沙箱检查适用。
</ParamField>
<ParamField path="runtime" type='"subagent" | "acp"' default="subagent">
  `acp` 仅适用于外部 ACP harness（`claude`、`droid`、`gemini`、`opencode` 或明确要求的 Codex ACP/acpx）和 `agents.entries.*` 条目其`runtime.type`是`acp`。
</ParamField>
<ParamField path="resumeSessionId" type="string">
  仅ACP-。当 `runtime: "acp"` 时恢复现有的 ACP harness会话；忽略本机子代理生成。
</ParamField>
<ParamField path="streamTo" type='"parent"'>
  仅ACP-。当 `runtime: "acp"` 时，将 ACP 运行输出流式传输到父会话；省略本机子代理生成。
</ParamField>
<ParamField path="model" type="string">
  覆盖子代理模型。无效值会被跳过，子代理将在默认模型上运行，并在工具结果中给出警告。
</ParamField>
<ParamField path="runTimeoutSeconds" type="integer">
  覆盖此子任务配置的运行超时。必须为非负整数；`0` 表示禁用超时。适用于原生、ACP 和可见会话。
</ParamField>
<ParamField path="thinking" type="string">
  覆盖子代理运行的思考级别。不适用于 `visible: true`。
</ParamField>
<ParamField path="cyberAccessProgram" type='"standard" | "daybreak_blue" | "daybreak_red"'>
  Select the child's OpenAI [cyber Access](/providers/openai/models#chat-access-control): `daybreak_blue` is Blue and `daybreak_red` is Red. When omitted, a same-agent child on the requester's model keeps the requester's saved session Access; a child on another agent or model starts at its model default. The value is saved on the child session like a chat Access selection, and both the OpenClaw runtime and the Codex runtime check it against the child's account and model before every model request, so an unavailable program fails the child run instead of downgrading. Native sub-agents only (hidden or `visible: true`); rejected with `runtime: "acp"`. Code-mode `agents.run(prompt, { cyberAccessProgram })` and plugin `runtime.subagent.native.spawn({ ..., cyberAccessProgram })` use the same native spawn owner and checks. Session status shows a saved Access selection; this is a selected control, not proof that an account or model can use it.
</ParamField>
<ParamField path="thread" type="boolean" default="false">
  当为 `true` 时，为该子代理会话请求频道线程绑定。
</ParamField>
<ParamField path="mode" type='"run" | "session"' default="run">
  如果省略 `thread: true` 和 `mode`，则默认为 `session`。 `mode: "session"` 需要 `thread: true`。如果线程绑定对于请求者通道不可用，请改用 `mode: "run"`。对于`visible: true`，省略`mode`或使用默认的`"run"`；可见会话保持持久。 `mode: "session"` 在此路径上不可用。
</ParamField>
<ParamField path="cleanup" type='"delete" | "keep"' default="keep">
  `"delete"` 在宣布后立即存档会话，并在整个会话生命周期中删除签出之前对其托管工作树进行快照。 `"keep"` 在正常空闲和存档清理下保留会话和工作树。 Control UI 的 **Tasks** 检查器可以预览 [ 清理后访问规则 ](/tools/subagents/announce#announce) 下保留的转录本。
</ParamField>
<ParamField path="expectsCompletionMessage" type="boolean" default="true">
  为“即发即忘”儿童设置 `false`。当子进程完成时，OpenClaw 会跳过向请求者的完成移交（不通知或转向），将交付记录为不需要，并仍然运行子进程清理。使用 `subagents` 或 `sessions_history` 检查此类儿童。 `collect: true` 始终使用 `false`。
</ParamField>
<ParamField path="completionTarget" type='"parent"'>
  在私人请求者回合中返回结果，没有自动通道传递。家长审查结果，继续未完成的工作，并在内部记录结果。如果父级在等待时让步，它将恢复并根据对话的正常回复规则进行应答；仅使用消息工具的房间仍然需要 `message` 工具。仅支持隐藏的本机 `mode: "run"` 子级；对于 ACP、`collect`、`visible`、`thread`、会话模式或 `expectsCompletionMessage: false` 不可用。省略保持正常完成交付。请参见 [ 私有父完成 ](/tools/subagents/announce#private-parent-completion)。
</ParamField>
<ParamField path="sandbox" type='"inherit" | "require"' default="inherit">
  `require` 会拒绝生成，除非目标子运行处于沙箱环境中。
</ParamField>
<ParamField path="context" type='"isolated" | "fork"'>
  `fork` 将请求者的当前成绩单分支到子会话中，包括正在进行的用户轮次和已完成的工具结果。请求者可以在其可见或隐藏的子级启动时继续运行。仅限本机子代理。非线程生成默认为 `isolated`；线程绑定生成遵循 `threadBindings.defaultSpawnContext`，默认为 `fork`。显式传递 `isolated` 以保证干净的上下文。所有本机分叉，无论是隐藏的还是可见的，都必须以与请求者相同的代理为目标。 Codex-支持的分叉子项接收完整的工具输出，无需秘密屏蔽和汇总历史工具输入。上下文大小限制仍然适用。
</ParamField>
<ParamField path="blind" type="boolean" default="false">
  Blind trial: the child's prompt omits its model identity, the default model, its agent and session identities, and the agent workspace path, which appears as `<workspace>`. Model selection, tools, working directory, and receipts are unchanged, and the requester still sees the real model. Hidden `runtime: "subagent"` children with `context: "isolated"` only; later turns and hidden native descendants stay blind. See [Blind native children](/plugins/sdk-runtime/background-work#blind-native-children).
</ParamField>
<ParamField path="visible" type="boolean" default="false">
  仅当用户请求单独的会话或需要返回并独立指导工作时，才创建持久仪表板会话。忽略此标志或将 `false` 用于支持父任务的内部 QA、研究、编码、审查和测试工作人员。可见生成仅支持 `runtime: "subagent"` 并始终保留创建的会话。
</ParamField>
<ParamField path="placement" type="object">
  Omit to default to local execution, or use `{ kind: "local" }` explicitly without cloud selectors. For a visible worktree session on a configured cloud profile, use `{ kind: "profile", profileId, os?, machineClass? }` with `visible: true` and `worktree: true`; OS and machine IDs come from cloud profile discovery. Omitted cloud selectors use the profile defaults. For one paired device, use `{ kind: "device", deviceId }` with the same `visible: true` and `worktree: true`; an unavailable or incompatible device fails the spawn. The Gateway creates the cloud child without starting its task, dispatches it, then admits its first task on the worker. Invalid placement and failed or uncertain cloud starts never silently fall back to local execution; a failed cloud start retains the child for inspection.
</ParamField>
<ParamField path="group" type="string">
  用于可见会话的可选自定义侧边栏组；一个新名称创建该组。省略、空和仅空白值表示未分组，并且也接受隐藏或 ACP 运行。非空组需要 `visible: true`。
</ParamField>
<ParamField path="worktree" type="boolean" default="false">
  为隐藏或可见的本机子代理配置托管 git 工作树。在结帐和设置完成之前接受返回；第一轮等待托管工作区。 ACP 不支持此选项。
</ParamField>
For a same-agent repository-only parent, a cloud-profile child inherits an independent
repository workspace instead of creating a Gateway checkout. It keeps the parent
repository URL, selected ref, accepted base and checkpoint; setup permission is
limited by both parent and caller. Omit `worktreeName` and `worktreeBaseRef`. The
Gateway creates the child without an initial turn, then dispatches it before
sending its task. A disk-authoritative parent exports current private Git history
and working files while its workspace is quiesced. The child gets its own
checkpoint, never the parent’s disk or old initialization mirror. The parent
keeps its disk and staging index; the child starts with the exported HEAD and
working files, not a copy of the parent’s staging index.

<ParamField path="worktreeName" type="string">
  Optional managed-worktree name matching `[a-z0-9][a-z0-9-]{0,63}`. Pass a lowercase slug, not a branch name such as `codex/review`; OpenClaw supplies the `openclaw/` branch prefix. Invalid names are rejected before child creation. Used with `worktree: true` and `runtime: "subagent"`; hidden native children ignore this selector when `worktree` is false or omitted.
</ParamField>
<ParamField path="worktreeBaseRef" type="string">
  Optional git base ref for the managed worktree. Omit to use the fetched or cached default branch from `origin`, or the primary checkout's current `HEAD` commit when no `origin` remote is configured. An unavailable configured `origin` never falls back to local `HEAD`. Used with `worktree: true` and `runtime: "subagent"`; hidden native children ignore this selector when `worktree` is false or omitted.
</ParamField>

<Warning>
`sessions_spawn` **not** 接受通道传递参数（`target`、`channel`、`to`、`threadId`、`replyTo`、 `transport`）。本地子代理将其最新的助理返回给请求者；外部交付由 parent/requester 代理负责。
</Warning>

With `visible: true`, `group`, `model`, `cwd`, `projectId`, `projectGitUrl`, and a same-agent `context: "fork"` are supported. Reserve this durable mode for a separate session the user requests or needs to revisit and steer independently; it appears in the sidebar when the web UI is available and still works without it. Internal QA, coding, review, and test lanes stay ordinary subagents even when they produce a PR or report or need isolated source work. Hidden native workers can request a managed worktree with `worktree: true`; an isolated checkout does not require a sidebar session. Pass `group` to place the new session in that sidebar group atomically; omitted or blank values leave it ungrouped. A sandboxed target restricts `cwd` to that agent's workspace. Non-admin callers may use `cwd` only inside a configured agent workspace. With `worktree: true`, a same-agent child can inherit the parent’s registered project or managed repository and create a separate worktree, as described under `cwd`. For another repository, omit `cwd` and select exactly one of `projectId` or `projectGitUrl`; both reuse the existing New session preparation flow at ordinary write scope. Add `worktree: true` for a separate managed worktree. Project selection does not bypass the target sandbox or grant permission to run worktree setup scripts. Do not replace a rejected persistent spawn with the synchronous `openclaw agent` CLI, whose command deadline defaults to 600 seconds. Thread binding, `mode: "session"`, thinking overrides, `lightContext`, and attachment staging are unavailable on this path because visible sessions are persistent dashboard sessions created through `sessions.create`. The default `mode: "run"`, empty `attachments`, and an empty `attachAs.mountPath` are accepted without changing that behavior. The new dashboard child inherits the requester's effective tool-policy ceiling before its first turn, except for an operator-configured [deny-only target delegation grant](/tools/subagents/tool-policy#delegate-tools-to-a-coding-agent). Session listing and addressing obey `tools.sessions.visibility`; the default `all` scope covers sessions across agents on the Gateway for unsandboxed callers. Cross-agent access is on by default and governed by `tools.agentToAgent`; use `allow` to restrict agent pairs or set `enabled: false` to block ordinary cross-agent access (requester-owned native subagent and ACP child sessions stay reachable under `tree` or `all`). Set `agent` for same-agent-only access, `tree` for current plus spawned scope (main retains its same-agent exception), or `self` for current-session-only access. Sandbox spawned-only clamps still apply. Cross-agent owned children are included by `tree`, not `agent`; preserve explicit `tree` for that workflow. See [Session tools](/concepts/session-tool#visibility) and [Managed worktrees](/concepts/managed-worktrees).

隐藏的原生子项接受 `projectId`、`worktree: true`、`worktreeName` 和 `worktreeBaseRef`，包括 `completionTarget: "parent"`。它们保留本机子代理注册表、完成路由和 `cleanup` 行为。托管准备记录可见会话使用的相同会话工作树绑定；仅当结账准备就绪时，第一个回合才开始。

如果调用失败并显示 `Parameters require visible=true`，请省略指定的 `group` 或 `projectGitUrl` 以保留隐藏运行时。云放置配置文件还需要可见的工作树会话。这些错误包括精确更正的可见调用，并删除了不兼容的完成、线程、附件、群和 ACP-only 选项。仅当需要单独的持久会话时才使用该调用。 ACP 无法使用托管工作树参数；选择 `runtime: "subagent"` 或忽略这些参数。

可见的生成体通常保留请求代理作为其创建者；相反，所需的沙箱会保留父级创建者的出处。仅当该人与父会话的人类所有者匹配时，其初始所有者才是经过验证的活跃人类请求者；否则为请求代理。接受的结果兼作 `childSessionKey`、`runId`、Control UI、`sessionUrl`（当 Control UI 禁用时省略）和 `owner` 记录的收据。当确认通道中的生成时，请将会话 URL 放在第一行，将 `Owner: <label>` 放在第二行，以便用户可以打开会话并查看谁负责。所有者可以稍后重新分配；请参见 [ 多用户模式](/concepts/multi-user#agent-spawned-sessions)。

### <a id="task-names-and-targeting"></a> 任务名称和目标定位

`taskName` 是用于编排的模型可见标识，不是会话键。 当协调器稍后可能需要检查该子任务时，请将其用于稳定的子任务名称，例如 `review_subagents`、 `linux_validation` 或 `docs_update`。

目标解析接受精确的 `taskName` 匹配和明确的前缀。匹配的范围仅限于编号为 `/subagents` 的目标所使用的相同 active/recent 目标窗口，因此陈旧的已完成子项不会使重用句柄变得不明确。如果两个活跃或最近的孩子共享相同的`taskName`，则目标不明确；请改用列表索引、会话密钥或运行 ID。

保留目标 `last` 和 `all` 不能作为有效的 `taskName` 值， 因为它们已经具有控制含义。

## <a id="tool%3A-sessions_yield"></a><a id="tool-sessions_yield"></a> 工具：`sessions_yield`

结束当前模型回合并等待已宣布的子完成事件作为下一条消息到达。当请求者需要在回答之前宣布孩子的结果时使用它。它不收集 Swarm 结果：收集器需要 `agents_wait` 或 OpenClaw 代码模式下等待的 `agents.run()`，并且不发送完成通知。

`sessions_yield` also awaits wake-armed background commands that the current
run started: the exec running result says so. Their first exit resumes the
yielded run with the exit result, bounded by the command's `timeoutSeconds`.
This is how a hidden subagent or an isolated cron run waits for a command,
because ending such a run's turn returns its final result instead of waiting.
A yielded subagent resumes as its original task; a cron run resumes in place,
and the resumed turn's reply is the run's result.

In automation turns, including cron jobs and jobs running in an existing session,
`sessions_yield` for children returns `status: "yielded"` and ends the current model turn.
The scheduler delivers child output under the job's delivery policy; yielding
does not register an interactive requester continuation or an incoming-message
wait, even with `waitFor: "message"`.
Use this handoff when child output is the deliverable. If the parent still needs
child results to finish the job, spawn with `collect: true` and collect them with
`agents_wait` in the same turn before synthesizing the final result.

`sessions_yield` 是等待已宣布完成的原语。请勿将其替换为 `subagents`、`sessions_list`、`sessions_history`、shell `sleep` 上的轮询循环，或仅为了检测子进程完成而进行的进程轮询。

使用 Astra 异步工具，`sessions_yield` 保持同步调用，因此模型响应在产量处暂停。当该响应中较早的异步工具调用具有模型尚未收到的结果时，OpenClaw 会推迟收益并保持轮次活动。下一个请求会在延迟产量结果之前交付这些结果；仅当外部工作仍需要等待时，模型才会再次产生。即使该工具已经完成并且其结果出现在记录中，这也适用。

Use the optional `message` field for private context that the resumed turn
should receive. This does not send a message to another session; use
`sessions_send` when available for inter-session communication. OpenClaw sends
a waiting reply when an interactive turn would otherwise end silently;
`acknowledgment` supplies its text.
This waiting reply is not sent to the user from sub-agent, heartbeat, or silent
turns, and it does not replace a reply or
message already delivered during the turn. This host-owned waiting status
bypasses message-tool-only source suppression; ordinary model replies remain
private unless the model sends them through the message tool.

在原生 Codex 工具环境回合中，`wait_agent` 会保持当前回合处于活动状态，并且仅用于在当前回合中有意等待，因为下一步操作会立即受子代理阻塞。当原生子代理的结果应在后续回合中恢复父代理时，请改用 `sessions_yield`。

仅当会话的有效工具列表包含 `sessions_yield` 时才使用它。某些精简或自定义工具配置可能会公开 `sessions_spawn` 和 `subagents`，但不公开 `sessions_yield`；在这种情况下，不要仅为了等待完成而臆造轮询循环。

A sub-agent can also explicitly set `waitFor: "message"` to wait for an incoming
continuation about external work, such as a remote job it does not drive itself.
This does not schedule that message; an operator or integration must send it.
This applies to both visible and hidden native children, based on the active
registered task, not the session key format. Root sessions, collectors, stopped
tasks, and superseded generations cannot claim a child message wait. Separate
admitted follow-ups in the same child session remain independent tasks. A quiet
native child can pause without acquiring an announced completion or pause notice.
A turn that owns pending child or runtime completions is not waiting for a
message: those completions resume the session. There, `waitFor: "message"` is
not applied. The yield is an ordinary child wait, the requester gets no pause
notice, and the `yielded` result carries a `note` saying so. Omit `waitFor`
when yielding for your own children.
Without a real pending child/runtime completion, an awaited background command, or this explicit message intent,
yield is rejected. Return completed work as the normal final response:
`sessions_yield` is not a final-result submission. An accepted yield pauses
the child run instead of completing it. For a child with announced completion,
`waitFor: "message"` wakes its requester once per pause with a continuation-needed
notice containing the child's session key, run ID, label, and trimmed
`acknowledgment` text (up to 12,000 UTF-16 code units, the announce text limit),
or a default "Paused awaiting continuation." line. The acknowledgment is
presented as child-provided data using the same escaping as completion results. The
notice is distinct from a completion and uses the requester's existing message
queue policy if it is already running. It does not resume the child: send the
continuation to the named child session through an authorized caller with
`sessions_send`. Owning a child does not grant that tool; the child messaging
restrictions still apply. Yielding again in
the requester does not repeat an already delivered pause notice. A default
follow-up already admitted on the child's session while the child was still
yielding continues it instead, so no notice is sent. A follow-up with its own
requester stays a separate sibling and leaves the notice in place.

然后，插件可以通过使用暂停的 `sessionKey` 调用 `api.runtime.subagent.run` 来继续相同的运行，而不是启动同级。一旦此类后续工作正常完成，就会宣布请求者；再次产生 `waitFor: "message"` 的后续操作会使运行暂停并发送新的需要继续的通知。这也适用于在子级仍在完成其屈服轮次时承认的默认交付插件后续：当暂停发布时，后续将接管请求者的完成，并且一旦后续完成就宣布请求者。

收益声明属于产生子代的回合。当同一会话的后续轮次调用 `sessions_yield` 而前轮次生成的子级仍在运行或仍欠完成时，该工具将返回 `status: "already_pending"` 以及待处理的子级（会话密钥、标签、开始时间、`running`/`completing`/`paused` 状态以及较早的产出是否已装备唤醒），而不是错误。对于运行或完成子项，不需要其他任何操作：正常结束该回合，子项的完成将作为稍后的回合到达会话中。不要重新生成、重新发送或轮询来唤醒它们。 `paused` 子级由 `waitFor: "message"` 产生，并且在收到延续之前不会完成；如果此会话拥有该后续活动，则发送一个带有 `sessions_send` 的内容。

`sessions_yield` 仅等待子会话。无需等待，它会返回 `status: "nothing_pending"`：模型指导，而不是工具故障，因此对话不会收到故障警告。分离的 `image_generate`、`video_generate` 和 `music_generate` 运行将在稍后的回合中提供结果；以此类飞行结束并且没有最终答复的转弯将保持待定状态，而不是报告丢失的答复。其等待回复为标准等待状态，或者在Telegram和Discord上回合可见进度卡，结果替换；未交付的结果会使卡片显示运行失败。

控制父级使用普通的 `sessions_send` 延续来恢复暂停的本机子级。运行时保留原始任务及其完成接收者，而不需要 `mode: "resume"`。明确的 `mode: "followup"` 故意开始一个单独的回合。复工后正常返回已完成的工作；再次屈服会使任务等待。

操作员还可以使用 `sessions.send` 网关方法及其暂停的会话密钥恢复现有子级。这会保留原始任务、请求者和父完成批次，因此父任务在子任务完成时继续。

后台 `exec` 命令无法唤醒已产生的子代理。在产生之前用`process`收集其结果；当该进程正在运行或其结果未收集时，该工具会拒绝自生成。如果旧版本让子级以这种方式等待，请使用 `sessions.send` 恢复该现有子级，并让它协调保留的结果。仅经过时间并不能证明其工作已完成。

Collector runs are the exception, because their result is collected explicitly
rather than announced. Where collector context reaches the tool factory, such as
the embedded runner, the turn is not offered `sessions_yield`, and if an override
ever reaches the tool, it returns an error explaining that collector results are
collected explicitly. Other paths do not pass that context yet: a CLI-backed
collector turn through the Gateway tool resolver can still be offered the tool
and receive a successful `yielded` result. In every case a collector that yields
is settled at its own terminal instead of pausing, so its waiter resolves rather
than blocking for good. A collector that an earlier version persisted as yielded
without a result is settled by the first registry sweep after the registry
restores, and `agents_wait` then returns it. The sweep keeps the outcome and end
time that earlier version recorded: a row stored as `ok` returns `done` with the
reply its yielded turn ended on, as a collector that yields now does. A row with
no recorded outcome returns `failed` with an error that says why and
`reason: "yielded_without_result"`. Only collectors are settled this way: a child that declared a message wait
stays paused until a continuation reaches it, however long that takes.

当其宣布的子代理安定下来时，注册表还会继续生成子代理，其中包括由 cron 生成的协调器。该内部结算唤醒保留了原始请求者并在那里交付协调器的完成。通过未作为子代理运行进行跟踪的路线的其他后续行动既不会继续暂停的运行，也不会宣布其请求者。请参阅 [Subagent 产量交接 ](/concepts/subagent-yield-handoff) 了解产量后的生命周期所有权和进度交付。

在插件运行时后续操作中，延续适用于那些使用默认交付的插件。提供自己的请求者或完成交付上下文的后续程序正在请求自己的受众，因此它作为单独的兄弟运行并在那里交付。暂停的运行保持可恢复状态，并且稍后的默认后续操作仍会继续。

当存在活动子进程时，OpenClaw 会将运行时生成的紧凑 `Active Subagents` 提示块注入到正常轮次中，以便请求者无需轮询即可查看当前子会话、运行 ID、状态、标签、任务和 `taskName` 别名。该块中的任务和标签字段被引用为数据，而不是指令，因为它们可以源自 user/model-provided 生成参数。

Later turns also include `Recently Completed Subagents`, capped at the eight
newest children that ended in the last 30 minutes. This lists execution metadata,
not an acknowledgment of result delivery. If a crash left a worker's execution
unknown, the heading is `Recent Subagents` rather than `Recently Completed Subagents`.

`Child results awaiting delivery` 为请求者或控制器会话承担保留的完成义务，即使子进程在 30 分钟前结束、存在较新的执行或当前回合无法生成也是如此。它最多包含 8 个结果，最早的在前，每个结果限制为 2,000 个字符。省略的条目和截断的结果都会被标记。结果文本被引用为数据。读取此上下文并不确认或重试传递。该块仅从其输入已携带这些结果的确切请求者连续轮次中省略分派批次。其他轮次和预定的重播或重试仍然看到结果出色。

## <a id="tool%3A-subagents"></a><a id="tool-subagents"></a> 工具：`subagents`

列出请求者会话树拥有的本机子代理运行。子级只能检查其控制的子级。 ACP、shell、媒体和 cron 状态仍属于其本地所有者。

Use `subagents` for on-demand status and debugging. Use `sessions_yield` for
announced completions, or `action: "wait"` with returned `runIds` (1–32 IDs)
and `timeoutSeconds` (0–60, default 30) when this turn needs a selected result.
A zero timeout reads a snapshot. `reason` is `completed`, `attention`,
`unavailable`, `input`, or `timeout`; `tasks` contains authorized native run snapshots.
In the built-in runtime, admitted human input or peer mail wakes the wait with
`reason: "input"`, so the agent can respond without waiting for the child.
Waiting does not cancel execution or consume completion delivery.

列表条目包括本机 `runId`、子 `sessionKey`、状态、结果和交付状态。生成的子项保留为 `waiting`，直到其继续。对于外部等待，其控制父级可以发送带有 `sessions_send` 的延续；让步本身并不安排外部工作。

A yielded child that only an external continuation can resume also reports
`pausedForMs`, the milliseconds since it yielded, in list entries and in
`action: "wait"` run snapshots. The list text appends it, for example
`waiting for external continuation, paused 1d 18h`. The age comes from the
recorded yield time (`endedAt`). It is absent for running or finished runs,
parents waiting on children, and collectors. It is read-only: it does not expire
the wait, change when anything settles, or say whether a continuation was sent
or received.

将 `action: "cancel"` 与返回的 `runId` 一起使用以停止该本机运行及其后代。取消需要现任控制人权限；对历史记录或完成结果的读取访问权限不授予控制权。 ACP会话控件，不是这个工具，自己取消ACP。

If the Gateway no longer has a live controller for the selected worker,
cancellation can return `killed: true` with `reason: "no_controller_record"`.
Local cancellation succeeded. The worker may still finish remotely.
Check the original worker and its effects before retrying. If you requested
`cleanup: "delete"`, cancellation can remove the local child session.

消息和控制具有不同的效果。 `sessions_send` 与 `mode: "steer"` 将指导注入活动支持的运行并拒绝空闲目标。 `mode: "followup"` 在没有转向的情况下开始或排队另一个转弯。 `mode: "notify"` 仅为目标的下一回合排队上下文，返回 `status: "queued"`、`durability: "process"` 和 `runStarted: false`；它既不会唤醒目标，也不会证明消息已被阅读。这使用现有的有界系统事件队列：网关重新启动后通知无法保留，并且当队列填满时，旧的排队事件可以被逐出。精确化身访问授权不能将超出其生命周期的通知排队。省略 `mode` 可保留自动路由。它的`targetDisposition`描述了准入，而它的`delivery.status`描述了稍后的回复传送。两者都不能证明完成。在网关处，`chat.send` 和 `queueMode: "steer"` 在支持的运行时边界上提供指导； `queueMode: "interrupt"` 替换主动执行。已弃用的 `sessions.steer` RPC 保留其记录的中断行为。操作员对暂停的本机子项的 `sessions.send` 恢复其现有任务和原始完成受众。当任务本身应该停止时使用取消。
