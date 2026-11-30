---
doc-schema-version: 1
summary: "钩子代理转动并且子代理运行"
read_when:
  - "您正在为不受信任的外部内容派遣代理"
  - "您正在启动或等待后台子代理运行"
title: "插件运行时后台工作"
sidebarTitle: "后台工作"
---

在后台启动代理工作：钩子调度轮流用于外部内容和子代理运行。 [Plugin 运行时助手](/plugins/sdk-runtime) 参考的一部分。

## Requester-bound native children

Use optional `api.runtime.subagent.native` inside an eligible `reply_dispatch` handler when a plugin controller needs the same native children as `sessions_spawn`, rather than a separate agent turn. The Gateway supplies the actual current request; plugins cannot choose a parent session, requester, credentials, or permission scope.

`spawn` returns native accepted IDs and always uses collector completion. Reuse a nonempty `requestId` within the same plugin and parent turn to replay the same request. Reusing it with different arguments fails instead of creating another child. Normal tool hooks still run; incompatible rewrites of the native runtime, run mode, collector completion, or replay identity are rejected before creating a child.

`collect({ ids, timeoutSeconds: 0 })` reads current status. A bounded wait returns when a result is available or the timeout expires. `collect({ ids, awaitResults: true })` joins all requested results without polling; do not combine it with `timeoutSeconds`. Pending IDs are not failures. Completion states are `done`, `failed`, `killed`, or `timeout`, with native result, structured output, and error fields when available. `result` is the child's complete final answer up to 100 KB, not the 4,096-character lifecycle preview; `resultTruncated: true` marks a result that exceeded that bound or whose complete answer was no longer available. Native children are one-shot: they accept no follow-up input, so spawn another child to continue the work.

`model`, `thinking`, and `fastMode` select native child overrides, subject to the existing model and requester policies. `context` selects `fork` or `isolated`; native defaults apply when omitted. No ACP runtime is exposed by this facade.

```typescript
const native = api.runtime.subagent.native;
if (!native) throw new Error("Native children are unavailable in this runtime");

const child = await native.spawn({
  requestId: "review-implementation",
  task: "Review the implementation and report actionable findings.",
  context: "isolated",
  thinking: "high",
  fastMode: "auto",
});
const results = await native.collect({ ids: [child.runId], awaitResults: true });
// The claiming handler decides how to present results and completes its reply.
```

Supported ingress is the Gateway's normal reply-dispatch path with an existing admitted requester session, current operator authority, and the host's user-turn transcript recorder. Before spawning, the host adopts the turn when necessary and commits its actual input through that recorder. Existing restricted-ingress hook exclusions remain unchanged. Direct embedded/CLI `before_agent_reply` hooks, direct ACP dispatch, services, timers, and detached callbacks do not acquire this capability merely by holding its object. Custom runtimes may omit `native`; absence or an unsupported invocation fails explicitly.

Both calls recheck the invoking plugin's full-runtime lifetime and request authority after asynchronous preparation and at effect. The requester's effective native tool policy must allow both `sessions_spawn` and a callable native `agents_wait` for spawn, and `agents_wait` for collection; disabled Swarm/collector support, denied tools, revoked authority, or a retired hook cannot fall back to an administrator or system actor. Collection checks the exact parent session incarnation and native ownership; unrelated or reset parents cannot read a result.

A handler owns its calls only until it settles or times out. Accepted children transfer to native execution custody and do not automatically send a chat reply. A controller can await results while its handler remains active, or retain accepted IDs in its existing plugin store and collect during a later eligible invocation for the same parent incarnation. Persist controller decisions in the plugin's own store; this facade does not add a task engine, scheduler, or model-memory protocol. Existing `subagent.run`, `complete`, and `waitForRun` behavior is unchanged.

## Blind native children

Hosts advertising `native-subagent-blind-v1` in `api.runtime.capabilities` accept optional `blind: true` on `spawn`; the model-facing `sessions_spawn` tool accepts the same field. Use it for evaluation trials whose instructions must not tell the child which model runs it or where it runs.

A blind child's prompt omits:

- the current model identity line;
- the Runtime line's `model`, `default_model`, `agent`, `name`, `session`, `sessionUrl`, and `repo` fields;
- the agent workspace path, which appears as `<workspace>` everywhere it would be printed, including workspace file headings;
- the requester and child session keys in the task's session context.

Nothing else changes: model selection, tools, working directory and file containment, acceptance and collection `selection` receipts, and the parent's session list still use and report the real model. The setting is stored on the child session, so its later turns and the hidden native children it spawns stay blind. It grants no authority.

`blind` requires `context: "isolated"`: a forked transcript carries the requester's conversation, so `context: "fork"` is refused, including for any child a blind child spawns. `sessions_spawn` also refuses it with `runtime: "acp"` or `visible: true`. A tool hook that removes it from a native spawn is rejected like any other incompatible rewrite.

Blinding covers prompts OpenClaw renders: the built-in runtime, CLI backends, and compaction. It does not change a CLI's own built-in instructions or a plugin agent harness that writes its own instructions. A child can still learn its model from tools that report it, such as `session_status`. Host, OS, Node, and shell facts remain, and provider-specific prompt guidance or tool schemas can still hint at a model family.

```typescript
if (!api.runtime.capabilities?.includes("native-subagent-blind-v1")) {
  // Report blinding as unavailable rather than claiming a blind trial.
}
const trial = await native.spawn({
  requestId: "trial-a",
  task: "Apply the frozen rubric to the attached change.",
  model: "anthropic/claude-opus-5-5",
  context: "isolated",
  blind: true,
});
```

## Plugin-local subagent profiles

A profile adds package-owned instructions and can **only remove tools** from a
native child's inherited policy. It cannot select a model, identity, credentials,
authentication, or sandbox. Declare local profile IDs in the plugin manifest:

```json
{
  "contracts": {
    "subagentProfiles": ["reviewer"],
    "commandRuntimeCapabilities": ["subagents"]
  }
}
```

Probe both the optional registration method and the string capability before
registering. Undeclared plugins do not receive either surface; older hosts do not
advertise support. Existing spawns without a profile are unchanged.

```typescript
if (
  api.runtime.capabilities?.includes("native-subagent-profiles-v1") &&
  api.agent.registerSubagentProfile
) {
  api.agent.registerSubagentProfile({
    id: "reviewer",
    description: "Review a change without editing files",
    instructionsFile: "agents/reviewer.md",
    tools: { deny: ["group:fs", "group:runtime"] },
    outputSchema: {
      type: "object",
      properties: { findings: { type: "array", items: { type: "string" } } },
      required: ["findings"],
      additionalProperties: false,
    },
  });
}

// Inside an eligible command or reply_dispatch invocation:
const child = await native.spawn({
  requestId: "review-change",
  task: "Review the requested change.",
  profile: "reviewer",
});
```

Use the deny list appropriate to the tools the reviewer needs; the example
removes file reads as well as writes. Tool policy names, aliases, and groups have
the same meaning as ordinary tool denies. An omitted or empty deny list grants
nothing: the requester ceiling and current host policy still apply. A read-only
reviewer should deny **every** write-capable tool it could inherit, including
plugin tools. A profile is not a sandbox for trusted in-process plugin code.

`id` is a local lowercase identifier (letter first, then letters, digits, `_` or
`-`, at most 64 characters). `description` and `instructionsFile` are required.
`instructionsFile` must be relative to the plugin package; missing files,
traversal, symlink escapes, hard links, invalid UTF-8, and files larger than
256 KiB are rejected. The host captures the whole file at registration. Edits on
disk do not change already registered instructions; reload the plugin to adopt
new bytes. Each child run records `subagentProfile` with `pluginId`, `id`,
`instructionsFile`, and the hex SHA-256 `instructionsSha256` of those exact bytes.
Existing queued-launch persistence retains the captured instructions.

`tools` accepts only `{ deny: string[] }`; `allow` and other widening fields are
rejected. Profiles are scoped to their registering plugin and invocation's
registry generation. Another plugin cannot select a profile by its local ID or
by prefixing the owner's ID. Every spawn retains the native requester's binding,
parent incarnation, and per-call authority rechecks; profile capture adds no
fallback authority.

`outputSchema`, when present, uses the existing native collector's structured
output enforcement. A caller cannot replace a profile schema with a spawn
`outputSchema`, and a tool hook cannot remove it. Without a profile schema, the
ordinary optional spawn `outputSchema` still works. Collection reports schema
failures normally; text alone is not a successful structured result.

Profiles are available only through the plugin's requester-bound native runtime,
including command-scoped native children. The model-facing `sessions_spawn`
schema does not expose `profile`: it has no registering-plugin identity. The
host carries the selected profile privately through that same native spawn path,
so model arguments or tool hooks cannot forge or replace its restrictions.

## Recover plugin-owned native children

Hosts advertising the string capability `native-subagent-list-v1` support optional
`native.list({ status? })` on both eligible reply-dispatch and command runtimes.
Probe the optional method before calling it; older hosts and custom runtimes may
omit it. An older record without host-captured ownership is not inferred to belong
to a plugin, even if its label, request key, or parent looks familiar.

Listing recovers native acceptance when the plugin did not persist its receipt.
It returns at most 200 entries, newest first (the returned run ID, in code-unit order, breaks equal-time ties):
`{ runId, childSessionKey, requestId, label?, status }`. The status filter is
applied before the bound, and an unknown status value is rejected. There is no pagination or completeness claim beyond
that bounded window. A known collector completion has status `done`, `failed`,
`killed`, or `timeout`; otherwise the native execution state is `queued`,
`running`, `interrupted`, or `terminal`. Terminal execution alone is not a
completed result; use `collect` for result/error data.

Only children accepted through this facade by the exact current plugin,
requester’s profile, and parent session incarnation are returned. Plugins cannot
supply those identities. A reset parent, another requester, or another plugin
cannot enumerate them. Listing rechecks request/plugin lifetime, native currency,
and the current `agents_wait` tool policy; revocation never falls back to an
administrator. This uses existing native custody and retention, not a separate
plugin index. If the runtime config changes during preparation or reading, listing
rejects with a policy-changed error; retry from the still-active invocation. Spawn,
collection, and reply dispatch signatures remain unchanged.

## Command-scoped native children

A registered slash command can request the same native spawn/collect runtime
without registering a `reply_dispatch` hook. Declare
`contracts.commandRuntimeCapabilities: ["subagents"]` in the manifest, then:

```typescript
api.registerCommand({
  name: "review-pr",
  description: "Launch a native review",
  requireAuth: true,
  runtimeCapabilities: ["subagents"],
  async handler(ctx) {
    const native = ctx.runtimeContext?.subagents;
    if (!native) return { text: "Native review is unavailable for this request." };
    const child = await native.spawn({
      requestId: "review",
      task: "Review the requested change and report actionable findings.",
    });
    const results = await native.collect({ ids: [child.runId], timeoutSeconds: 30 });
    // Persist pending IDs in the plugin store and offer a resume command.
    return {
      text: results.pending.length ? "Review started; resume to collect it." : "Review complete.",
    };
  },
});
```

The host advertises `command-native-subagents-v1` in the optional
`api.runtime.capabilities` array. Probe `ctx.runtimeContext?.subagents` at
invocation time: undeclared commands, unsupported hosts, denied native tool
surfaces, and non-requester command paths see `undefined`. Both
`sessions_spawn` and `agents_wait` must be allowed. Subsequent spawn denial
throws an explicit native error; it never launches an administrator fallback.

Only an authorized sender’s actual external command with current operator
authority is eligible. Quoted text, foreign commands, internal suggestions,
services, and timers cannot obtain the capability. Before exposing it, the host
adopts and commits the actual command text as a user turn and admits its current
requester under `auto-reply.plugin-command`. Children inherit that requester’s
lineage and effective tool ceiling. No new hook is registered, so Goal
start/resume and ordinary chat admission keep their existing rules.

Gateway chat and channel text commands are both eligible. Messages without explicit
provenance use the ingress's ordinary sender authorization. On Gateway chat, an
authorized operator who is not an owner can spend child-model budget only under
that requester's tool ceiling. A channel message carries operator authority only
when its verified sender has a
[channel identity link](/concepts/user-model#channel-identity-links) to a
person whose current role grants `operator.admin`. That sender must also pass the
channel's command authorization. Unlinked, unverified, or demoted senders see
`undefined`, even when the channel lets them run the command, and every native
call rechecks the link and role. Demoting that person, removing their role, or
unlinking the identity revokes the requester's retained work as it does for a
Gateway operator: a child still waiting for a Swarm slot fails at once with a
visible error, and work that missed the change refuses at its next admission
check. The host records the channel command text once,
as that message's input: a reply adds only the response, and a continuing agent
turn reuses the same input. A native slash surface targeting a different
`CommandTargetSessionKey` than the current dispatch session gets no capability.
The deprecated direct command registrar cannot grant runtime capabilities; use
the managed `api.registerCommand` path with its reviewed manifest declaration.

The facade expires when the command settles; retained references fail closed.
`/stop` aborts in-flight command calls. Accepted children retain native custody;
store their IDs and collect in a later eligible invocation for the same parent
incarnation. After reset, old children return `not_owner`. Bounded waits and
resume/handoff behavior belong to the plugin, not a new host task engine.

Acceptance and completed collection results may include optional
`selection: { requested, resolved?, observed? }`. `requested` describes
explicit spawn controls (it can be empty on later collection). `resolved`
comes from the exact child’s host session controls, not the requested model or
a tool-result echo. `observed` is absent without independent host execution
evidence. Unknown facts remain absent; these receipts do not prove that a
provider honored a control.

## Requester-admitted scheduled commands

An eligible external command can request bounded, unattended command turns using
optional `ctx.runtimeContext?.scheduledTurns`. This is not a timer or a general
Gateway capability: registration, services, and retained invocation references
cannot create these schedules.

Declare both manifest contracts:

```json
{
  "contracts": {
    "commandRuntimeCapabilities": ["subagents", "scheduledTurns"],
    "sessionScheduledTurns": ["requester-command"]
  }
}
```

The scheduling command must set `requireAuth: true` and
`runtimeCapabilities: ["subagents", "scheduledTurns"]`. The target command must
belong to the same plugin, require authentication, support the current channel,
and declare `subagents`.

Feature-detect twice. Before registering the command, check that
`api.runtime.capabilities` includes `command-scheduled-turns-v1`; hosts without
it reject a command that requests `scheduledTurns`, so register a variant
without it instead. At invocation time, probe `ctx.runtimeContext?.scheduledTurns`.
An absent capability must not fall back to a system or administrator schedule.

```typescript
const schedules = ctx.runtimeContext?.scheduledTurns;
if (!schedules) return { text: "Scheduled continuation is unavailable." };
const accepted = await schedules.schedule({
  requestId: "review-resume",
  command: "review-pr", // registered command name, without a slash
  args: "resume",
  schedule: { kind: "every", everyMs: 60_000 },
  deadlineAtMs: Date.now() + 30 * 60_000,
  maxRuns: 10,
});
return {
  text:
    "Continuation scheduled: " +
    accepted.jobId +
    (accepted.survivesRestart ? "" : " (ends if the Gateway restarts)"),
};
```

Use an `at` schedule with an ISO `at` value for a single occurrence, or
`every` with `everyMs >= 1000`. Every occurrence must precede the deadline,
which can be at most seven days from invocation preparation. `maxRuns` is an
integer from 1 to 100. An activated native launch spends an attempt even if
subsequent authorization fails or execution is interrupted; queued preparation
and capacity deferral do not. Restart recovery never refunds attempts.

The schedule is retired (disabled, with no next run) in the same scheduler
transaction that launches its final allowed attempt, or that finds its deadline
passed, its attempts exhausted, or, after a Gateway restart, no matching loaded
plugin. A retired schedule never wakes again, including after later restarts,
and stays visible for inspection. One invocation can create at most 4
schedules, and each plugin can keep at most 8 active schedules per parent
session. Enabled schedules bound to the loaded plugin instance count toward that
cap, as do unexpired schedules of the same plugin code that a restart can
re-arm. Schedules bound to a replaced plugin instance or to different code can
never run plugin code again, so they do not block re-enrollment; each one
retires at its next occurrence.

The stored ceiling is the requester's whole native tool surface, at most 256
plain tool names. A larger surface refuses scheduling with an explicit error.

Identical calls with one `requestId` within the invocation join the same native
job. Changed input refuses rather than replacing or rearming it. A refused call
can be retried with the same `requestId`; if an earlier attempt was committed,
the retry returns that job rather than creating another. The native cron store
owns persistence, receipts, and recovery. Normal authorized cron management can
disable or remove a schedule; editing or rearming it is not supported. Disabling
also refuses manual force runs, so a disabled schedule cannot spend attempts.

Each run restores the original requester and revalidates current operator,
provider-account, session, plugin, and native tool authority. It reuses the
command-scoped native-child eligibility producer. Reset, deletion, revocation,
expired budgets, and unloaded plugins fail closed. Revoking a channel requester
also fails a child that an earlier occurrence queued, without waiting for its
Swarm slot. Stored source facts are not execution authority. No caller can
choose a different parent or delivery route.

Within one Gateway process, schedules bind the exact managed plugin instance,
not just its ID, version, or source path. Registry adoption of that same
instance preserves the binding. After an in-process plugin reload, the first
occurrence that finds another live instance of the plugin is refused without
running plugin code and retires the schedule; it does not wait for generic
repeated-failure auto-disable. That refusal spends one attempt. A transient gap,
such as a registry swap that keeps the same instance or a plugin that is still
unloading, is an ordinary refusal that retries at the next occurrence.

Accepted schedules survive a Gateway restart on hosts advertising
`command-scheduled-turns-restart-v1` in `api.runtime.capabilities`. The accepted
result's `survivesRestart` reports this for each schedule; when it is true, do
not re-enroll that schedule after a restart. When it is false, or absent on
hosts without the capability, the schedule ends with the Gateway process and a
plugin must re-enroll from a later eligible requester command. That happens only
when the loaded plugin code has no sound identity, described below. After a
restart, each schedule keeps its original deadline, `maxRuns` and spent attempts, and a missed
occurrence follows the scheduler's normal startup deferral. Its next
occurrence re-arms it onto the newly loaded instance of the same plugin code, in
the same scheduler transaction that claims the occurrence. Matching metadata is
not enough: the instance must have the same plugin ID, source, root and version,
must still register the target command, and must have loaded exactly the code
identity captured when the schedule was accepted. That
occurrence then restores the original requester and rechecks it, the parent
session and the plugin exactly as any other occurrence does. A demoted or
removed requester is refused before the command runs. If the plugin is disabled,
uninstalled, or its code changed, the occurrence retires the schedule without
running plugin code or spending an attempt; re-enabling or restoring the plugin
later does not revive it. An expired or exhausted schedule is never re-armed. Disabled,
removed and completed schedules stay ended. An occurrence interrupted by the
restart is not replayed once its command may have started, so a restart never
runs one occurrence twice. Neither persisted jobs nor restart continuity restore
execution authority on their own.

The code identity of an installed or configured plugin is the digest of its
captured source. A core-bundled plugin loads host-owned modules instead, so its
identity is the exact OpenClaw build the Gateway process loaded: the record in
that build's `dist/build-info.json` (build ID, version, commit and build time),
read once when the process starts, together with the plugin's ID and the real
paths of its root and entry inside that build's own `dist` or `dist-runtime`
extensions. Every build records a new build time, even under an explicit build
ID, so after a host upgrade, downgrade or rebuild a bundled plugin's schedule
ends exactly as a changed installed plugin's does, even at the same paths and
plugin version, and returning to the original build later does not revive it. A Gateway run from
source has no build record, and a bundled plugin loaded from outside its build's
output (a source checkout or an override directory) has no identity, so those
schedules report `survivesRestart: false` and end with the process.

Schedules are stored under a dedicated `pluginCommand` payload kind. An older
Gateway that does not support scheduled command turns treats that row as an
invalid job and never runs it as an ordinary model prompt. Restart continuity is
stored privately in the job's runtime state and leaves the stored schedule
unchanged. After a rollback, a Gateway that supports scheduled turns but not
restart continuity ignores it and ends each schedule at its next occurrence, as
it ends its own schedules after a restart. A Gateway with restart continuity
that predates bundled-plugin build identities finds no matching code for a
bundled plugin's schedule and ends it the same way. That ended schedule stays
ended after upgrading again.

Scheduled invocations expose native spawn/collect, not another scheduling
capability. Direct command `llm.complete` and `continueAgent` are refused:
model work must use admitted native children. Text/media output is recorded only
in the exact original parent transcript, without channel announcement. Retained
runtime callbacks and late results cannot create effects after their invocation
closes. This does not sandbox trusted in-process plugin code.

## <a id="background-work-namespaces"></a> 后台工作命名空间

<AccordionGroup>
  <Accordion title="api.runtime.hooks">
    调度隔离代理轮流寻找不受信任的外部内容触发器，例如电子邮件观察程序。与 `api.runtime.subagent.run(...)` 不同，挂钩调度包装外部内容，序列化同一会话的运行，并通过网关报告完成情况。插件轮流共享 cron 执行预算，而不需要 HTTP 挂钩端点。启用 HTTP 挂钩后，该共享预算中的一个槽位仍保留用于 HTTP 工作。

    ```typescript
    const result = await api.runtime.hooks.dispatchHookAgentTurn({
      name: "IMAP inbox",
      agentId: "mail",
      sessionKey: "hook:imap:account:123:456",
      message: "Summarize the new email and identify any requested actions.",
      externalContentSource: "email",
      deliver: true,
      thinking: "low", // optional
      timeoutSeconds: 60, // optional
      idempotencyKey: "account:123:456", // optional
    });

    if (!result.ok) {
      api.logger.warn(`Hook agent turn was rejected: ${result.reason}`);
    }
    ```

    `agentId` 是必需的，并且 `sessionKey` 必须以 `hook:` 开头，并且不包含空格或控制字符。 `externalContentSource` 目前仅接受 `"email"`；无法禁用外部内容换行。将 `deliver` 设置为 `false` 以记录完成而不通知。成功入场返回`{ ok: true, runId }`；拒绝录取返回`{ ok: false, reason }`。

    此功能仅适用于捆绑插件和受信任的官方插件安装。它不需要启用或配置 HTTP 挂钩端点。

  </Accordion>
  <Accordion title="api.runtime.subagent">
    启动并管理后台 subagent 运行。

    对于无需保留会话或回复传送的免工具完成，请使用 `complete(...)`：

    ```typescript
    const { text } = await api.runtime.subagent.complete({
      agentId: "research", // required configured agent that owns this work
      message: "Summarize these notes.",
      extraSystemPrompt: "Return a concise summary.", // optional
      timeoutMs: 30_000, // optional; defaults to 30 seconds
      // model: "openai/gpt-5.6-luna", // optional authorized override
      // signal: abortController.signal, // optional cancellation
    });
    ```

    需要 `agentId` 和 `message`。 `extraSystemPrompt`、`model`、`timeoutMs` 和 `signal` 是可选的。当省略 `model` 时，所选代理将提供其配置的默认模型和凭证所有者。结果是`{ text: string }`；不需要会话创建、消息轮询、删除或完成传递。配置的运行时必须支持新鲜的、免工具的隔离推理；不受支持的运行时在推理之前失败。

    完成在后台优先级使用 [ 子代理队列](/concepts/queue#background-work)，跨插件和工作区共享 `agents.defaults.subagents.maxConcurrent`。将此现有限制设置为 `1` 以序列化它们。取消会立即删除排队的工作。正在运行的工作会保留其插槽，直到底层运行时清理完成，然后拒绝；取消、超时或运行时退出后，不会返回延迟输出。调用需要实时网关绑定和插件身份。请求范围的调用保留调用者的操作员范围和代理访问权限；当调用结束时，在操作员工具调用内启动的完成将被取消。模型覆盖保留现有的子代理授权和下面的 `allowedModels` 策略。

    当您需要会话或代理工具界面时，请使用 `run(...)`：

    ```typescript
    // Start a subagent run
    const { runId, sessionKey } = await api.runtime.subagent.run({
      sessionKey: "agent:main:subagent:search-helper",
      message: "Expand this query into focused follow-up searches.",
      toolsAlsoAllow: ["my_plugin_progress"],
      promptMode: "minimal", // optional bounded subagent prompt
      provider: "openai", // optional override
      model: "gpt-6-astra", // optional override
      deliver: false,
      completionDelivery: "current-requester", // optional, before_dispatch hooks only
    });

    // Wait for completion
    const result = await api.runtime.subagent.waitForRun({ runId, timeoutMs: 30000 });

    // Read session messages
    const { messages } = await api.runtime.subagent.getSessionMessages({
      sessionKey: "agent:main:subagent:search-helper",
      limit: 10,
    });

    // Delete a session
    await api.runtime.subagent.deleteSession({
      sessionKey: "agent:main:subagent:search-helper",
    });
    ```

    网关支持的运行返回标准化接受的 `sessionKey` 以及 `runId`。该字段在 TypeScript 结果中是可选的，只是为了使显式自定义运行时保持兼容。

    `waitForRun(...)` 返回标准网关等待结果。 `status` 是 `"ok"`、`"error"`、`"timeout"` 或 `"pending"`；待定是正常的非终止观察，而不是例外。可选 `error`、`startedAt`、`endedAt`、`stopReason`、`livenessState`、`yielded`、`pendingError`、`timeoutPhase`、`providerStarted` 和`terminalReply` 元数据被保留，以便调用者可以区分观察超时和终端结果。 `timeoutMs` 限制等待调用；它不会取消运行。

    <Warning>
    在授权网关请求之外，模型覆盖需要操作员通过配置中的 `plugins.entries.<id>.subagent.allowModelOverride: true` 选择加入。没有选择加入的插件可以使用配置的模型，但覆盖请求会被拒绝。
    </Warning>

    `plugins.entries.<id>.subagent.allowedModels` 可以限制对标准化 `provider/model` 目标的覆盖。 `complete` 也适用同样的政策；请求范围的调用保留其经过身份验证的客户端的覆盖权限。检查使用目标代理的模型配置，包括精确配置的模型 ID，并应用于插件的初始覆盖。配置的默认值、操作员安装的模型路由挂钩和自动模型回退保留其自己的选择策略。

    `toolsAlsoAllow` 会将由调用插件注册且由其唯一拥有的工具，按精确名称添加到 worker 的常规工具接口中。运行时会拒绝 Core 工具以及与其他插件共享的名称。Profile 和操作员工具策略仍然适用，包括显式允许列表和拒绝列表。

    所有者授权的命令启动可以将其捕获的断言传递为 `subagent.run({ ..., assertCurrent })`；网关在运行准入时应用它。托管 `worktrees.create({ ..., commitGuard })` 通过其现有创建所有者接受相同的断言。撤销可以防止挂起的启动或工作树写入，而接受的工作保留其清理和完成责任。

    `promptMode: "minimal"` 选择有界子代理提示而不是完整对话提示。插件运行时仅公开此模式；省略保留完整提示。当运行必须具有精确的空工具表面时，也可以使用 `disableTools: true`。

    `completionDelivery: "current-requester"` 默认关闭，仅在 `before_dispatch` 挂钩处理经过身份验证的入站请求时可用。 OpenClaw 在调用插件之前捕获已解析的请求者会话和传递路由，然后通过正常的公告路径传递子代理完成。插件无法提供或覆盖请求者沿袭或目标字段。请求者绑定的钩子上下文之外的调用将被拒绝。

    `deleteSession(...)` 可以删除同一插件通过 `api.runtime.subagent.run(...)` 创建的会话。删除任意用户或操作员会话仍然需要具有 admin 作用域的 Gateway 请求。

  </Accordion>
</AccordionGroup>

## Native harness continuation retry settings

`AgentHarnessHostCapabilities.prepareContinuationRetryCount?.({ cwd })` prepares
the host's continuation retry count from the native owner's admitted **Gateway-local**
execution directory. Call it after permission and workspace resolution, before tools
or inference, inside the attempt's cleanup owner. Do not pass a remote or container
path, infer a Gateway mirror, or call it from isolated finalization.

The host freezes `retry.provider.maxRetries`, including absence, and applies an
explicit count over the harness result's `providerRetryMaxRetries`. Repeated calls
with the same cwd reuse that prepared value; changing cwd throws. Retained callbacks
reject after their host or admission closes. Native request retries, delay policy,
and timeouts remain harness-owned.

The capability is additive and optional. Harnesses that do not participate retain
their result budget/default. Local Codex, Copilot, and Muse participate; ACP and
remote/provider-hosted settings projection require a separate owner contract.

## <a id="native-harness-completion-delivery"></a> Nativeharness完成交付

捆绑的harness使用 `openclaw/plugin-sdk/agent-harness-completion` 通过现有请求者完成交付所有者路由本机子结果。 `deliverAgentHarnessCompletion` 需要主机发出的 `AgentHarnessCompletionScope` 和实时 `isSourceSessionAdmissionAllowed` 回调。保持回调绑定到确切的本机分配及其当前父级。在等待路由之后和新效果之前，将重新检查请求者的身份和准入。本机运行时历史记录、取消和提交收据仍归该工具所有；没有通用任务注册表或受管理流 API。

Use `registerAgentHarnessCompletion` once per native assignment to report its
completion and consumed receipt. Keep native protocol parsing in the harness.
The returned handle's `complete`, `consume`, and `release` operations
delegate deduplication, retries, consumption, and retirement to the shared
completion obligation owner. `waitForDelivery` waits for an accepted attempt; `isConsumed`
and `isRetiring` expose that owner's recorded facts. Readiness and persistence
callbacks adapt native execution and storage; they do not choose retry policy.
Registration grants no authority: its delivery callback must still use
`deliverAgentHarnessCompletion` with the admitting scope and custody.
Native assignments keep their existing six retry delays. Persisted registry
completions retain their separate expiry policy under the same policy owner.

对于分离的本机工作，在发布注册或启动本机子工作之前，在接纳父级注册期间等待 `captureAgentHarnessCompletionCustody(scope)`。准备保留原始请求者生命周期，并在返回托管之前拒绝替换或撤销。每个接受的子分配都保留其自己的 `retain()` 保留，并在传递其结果时将其作为 `completionCustody` 传递。当其注册或分配结束时，释放每个保留。保留保留了原始操作员上限和请求者生命周期；它不授予一般工具访问权限，也不会在撤销或网关关闭后继续存在。

将 `createAgentHarnessCompletionEventSink(...)` 绑定到相同的完成托管和 `isSourceCurrent` 回调以进行精确的本机分配。在本机终端持久化和第一次完成切换解决后，在休眠传递重试之前调用 `completionCustody.settleExecution()`。这释放了执行消耗义务，同时保留了完成交付权限。重新启动后，恢复必须从实时注册中获取新的托管权并验证其请求者；存储的历史永远不会授予权威。
