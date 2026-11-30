---
doc-schema-version: 1
summary: "有效负载类型、代理轮流标志、命令和脚本有效负载以及会话执行样式"
read_when:
  - "选择系统事件、代理轮转、命令或脚本负载"
  - "设置每个工作的模型、思维水平或工具策略"
  - "在主要会话、当前会话、隔离会话和自定义会话之间做出决定"
title: "自动化有效负载"
sidebarTitle: "有效载荷"
---

作业运行什么以及在哪里运行：四种有效负载类型、它们的标志以及四种会话执行样式。 [Automations](/automation/cron-jobs) 指南的一部分。

## <a id="payloads"></a> 载荷

每个作业都恰好携带一种载荷类型，由标志位决定：

| 有效载荷       | 标志                                           | 跑步                                                       |
| ------------- | ---------------------------------------------- | ---------------------------------------------------------- |
| System event  | `--system-event <text>`                        | An ordinary turn in the owning agent’s main session        |
| 代理消息 | `--message <text>`                             | 一个由模型支持的代理轮次                                  |
| 命令       | `--command <shell>` 或 `--command-argv <json>` | Gateway 主机上的 shell/process，不调用模型         |
| 脚本        | `--script <file\|->`                           | 使用所属 agent 工具的无头代码模式脚本 |

Doctor converts former heartbeat monitors into ordinary editable `agentTurn` jobs. Gateway startup no longer reconciles a system-owned monitor from config. Use `openclaw automations list --all` to inspect both enabled and disabled jobs. See [Heartbeat migration](/gateway/heartbeat).

每周技能研讨会馆长（声明密钥 `skill-collection-review:<agentId>` 和较旧的 `skillCollectionReview` 有效负载类型）已退休。网关在加载 cron 存储时删除这些存储的行并且不创建替换；声明键命名空间保持保留。习得技能清理现在无需时间表即可运行；请参阅 [ 未使用技能清理 ](/tools/skill-workshop#unused-skill-cleanup)。

### <a id="agent-turn-options"></a> 代理轮次选项

<ParamField path="--message" type="string" required>
  Prompt text for an agent-turn job, including main, isolated, current, and custom sessions.
  Creation preserves leading and trailing whitespace in nonblank prompts and treats a whitespace-only message input as missing.
</ParamField>
<ParamField path="--model" type="string">
  模型覆盖；必须解析为允许的模型，否则运行将因校验错误而失败。
</ParamField>
<ParamField path="--fallbacks" type="string">
  Per-job fallback model list, for example `--fallbacks openai/gpt-5.6-sol,openrouter/meta-llama/llama-3.3-70b-instruct:free`. Pass `--fallbacks ""` for a strict run with no fallbacks.
</ParamField>
<ParamField path="--clear-fallbacks" type="boolean">
  在 `automations edit` 中，移除每个作业的回退覆盖，使作业遵循已配置的回退优先级。不能与 `--fallbacks` 组合使用。
</ParamField>
<ParamField path="--clear-model" type="boolean">
  在 `automations edit` 上，删除每个作业模型覆盖，以便作业遵循正常的自动化模型优先级（存储的自动化会话覆盖，否则 agent/default 模型）。不能与 `--model` 结合。
</ParamField>
<ParamField path="--thinking" type="string">
  Thinking level override (`off|minimal|low|medium|high|xhigh|adaptive|max|ultra`). Available levels still depend on the selected model and agent runtime.
  When the model catalog lists supported levels, the Control UI asks you to choose one before saving a new model and level combination. If an existing job has a level the model no longer offers, you can still pause it or edit other settings.
</ParamField>
<ParamField path="--clear-thinking" type="boolean">
  在 `automations edit` 中，移除每个作业的思考级别覆盖。不能与 `--thinking` 组合使用。
</ParamField>
<ParamField path="--light-context" type="boolean">
  跳过工作区引导文件注入。
</ParamField>
<ParamField path="--skip-if-scratch-empty" type="boolean">
  Skip an agent turn when its stored scratch is explicitly empty. Missing scratch still runs. Use `--no-skip-if-scratch-empty` to turn this off.
</ParamField>
<ParamField path="--include-reasoning" type="boolean">
  Include reasoning returned by the agent alongside a meaningful result. Reasoning alone does not turn a quiet check into a notification. Use `--no-include-reasoning` to keep it out of delivery. This is separate from the model's thinking level.
</ParamField>
<ParamField path="--tools" type="string">
  限制作业可以使用哪些工具，例如 `--tools exec,read`。传递 `--tools ""` 以获得空允许列表，该列表将禁用所有代理工具，包括条件触发器使用的工具。
</ParamField>

New jobs that can run tools always store an explicit tool policy. A job created without
`--tools` (or with `*`) stores `*`: each run uses the owner session's current tool policy,
including its group, agent, sandbox, and runtime restrictions. An agent that requests a
finite list is capped to the tools available to its creating turn and cannot widen the
stored list. If a requested name, group, or pattern matches no captured tool, agent-created
jobs and agent tool-cap edits fail with that entry in the error instead of saving a partial
list. This includes Codex app tools that the creator runtime cannot carry. Use a supported
tool name and runtime, or explicitly remove the unavailable entry.
`automations edit --clear-tools` restores `*`. Existing jobs that predate an
explicit tool policy retain their current behavior until their tool policy is explicitly
edited or the job is recreated. Agent-created script payloads, condition triggers, and jobs
whose creator captured Codex app authority store the creating turn's tools instead: scripts
reach MCP only through servers their list names, and app authority is bound to that list.

早期版本在代理创建的代理轮次上保存了创建轮次的工具列表的副本。该副本可能会缺少创建者拥有的工具，例如本机 shell。这些作业现在使用其所有者对话的工具运行，例如 `*` 作业；存储的副本保持原样。创建者获得了 Codex 应用程序权限的作业将继续使用其副本。

将帐户绑定作业更改为不运行工具的有效负载，然后再更改回代理轮流会保留其帐户限制。有效负载转换不会将该作业重新授权为操作员创建的作业。

Doctor 仅检查代理轮次、脚本有效负载和带有条件脚本的作业的计划工具权限。没有条件脚本的命令负载不需要代理工具出处；其保留账户限制保持不变。

管理编辑无法将丢失的策略元数据恢复为操作员权限。对于丢失策略的遗留作业，经过身份验证的操作员可以明确地重新授权它，或者经过身份验证的创建者可以使用新的工具上限重新创建它。

当创建者的 `exec` 功能固定到网关时，自动化也会保留该目标。对于 `tools.exec.host: "auto"`，保存的目标决定放置。冲突的当前显式主机设置或所需的沙箱隔离会阻止该命令，而不是将其移动到另一台主机。当前的工具和审批政策仍然适用。

With `message` in the tool cap, scheduled agent turns can read messages and channel
information on supported channel plugins without an inbound chat. Operator-created
jobs use the current operator read policy. Agent-created jobs retain their recorded
creator origin and account, and the channel's delegated read restrictions still
apply. Delivery settings do not grant read access. Script payloads and condition triggers
use the same recorded creator origin at message-action admission; the channel
still enforces its own restrictions on reads and mutations.

即使没有交互式发送者，预定的代理轮流也可以检查自己的作业并在完成后将其删除。此自我范围的 `automations` 工具不会授予管理员访问权限或对其他作业的控制权，并且明确的工具策略拒绝仍然适用。

An authenticated operator turn can schedule an `agentTurn` back into its exact
existing conversation with `sessionTarget: "session:<same session key>"`. New
jobs retain the original authenticated source privately, so the continuation can
finish authorized work, such as inspecting and merging that conversation's PR,
without another message from the operator. Each occurrence revalidates the
original operator scopes, role, device, access grant, and model restrictions under
current policy. The conversation is linked by key, so editing a message, switching a
branch, or resetting the conversation keeps the continuation. This preserves the original operator
scope ceiling; it is not a new PR-only permission or a blanket grant to automations.
The stored tool cap, sandbox, and current tool denials still apply. Scheduled
automation management remains self-scoped.

The same applies to a new `isolated` or `current` `agentTurn` job that an
authenticated operator turn links to its creating conversation. The job retains
the creator's source privately and runs in its own detached session. Each
occurrence checks the original operator scopes, role, device, access grant, and
model restrictions once when it starts. A later revocation or policy change
applies to the next occurrence, which is refused with a message asking you to
recreate the automation from an authenticated turn; the job is then disabled.
The already-started occurrence keeps its captured restriction until it finishes.
Rotating a shared Gateway token or password refuses jobs created through it. A job
created through [trusted-proxy authentication](/gateway/trusted-proxy-auth) follows
its proxy user's grant instead: changing `trustedProxies`, `userHeader`, or
`requiredHeaders` keeps it, while removing the user from `allowUsers`, changing
its identity scopes, or leaving trusted-proxy mode refuses it.

The link names the creating conversation by key. After a message edit, branch
switch, or reset, a linked detached job keeps that conversation's workspace,
memory, and sandbox requirement. A new occurrence checks the creator's device and grant.
A removed or archived conversation pauses the job.

An older detached job that names its creating conversation only by session key
reads that conversation's current memory: the owner's private memory when an
owner created it in their direct chat, otherwise only that conversation's
memory. A recorded requester is checked at each occurrence first. Its board,
workspace, and sandbox stay its own, and a removed or archived conversation
leaves it running without that memory instead of pausing it. Binding it is not
needed for memory. This includes the oldest jobs, which record that conversation
only as the job's top-level `sessionKey`.

An agent-created job cannot use another conversation’s saved workspace or
worktree, even when the same person owns both conversations. OpenClaw rejects
that target when you create, retarget, edit the execution, or enable the job.
Create the automation from an authenticated turn in the target conversation
with `sessionTarget: "session:<that conversation’s session key>"` instead.
Existing invalid jobs can still be paused, renamed, or removed; recreate them
from their intended conversation rather than changing workspace paths or
relaxing filesystem restrictions. Named sessions without a saved workspace
binding and operator-created jobs retain their existing behavior. The run-time
check remains in place if a target acquires a workspace binding after creation.

Stored jobs are unchanged: a source is never inferred for an existing job, so
jobs created before this behavior keep their recorded ownership check. Binding
an older job that names its conversation only by key from an authenticated
Control UI turn in that conversation stores that turn's source (see
[Binding older jobs](/cli/cron#binding-older-jobs-to-their-conversation)). A source
is also never captured for guests, scripts, unlinked jobs, jobs created without
an authenticated operator turn (such as `cron.add` from the CLI), or another
conversation. An authenticated owner update can bind it again
to the updated task. Executable edits without that authentication discard it.
Display-only edits and disabling or re-enabling the job preserve its stored
source. Definition edits apply to the next occurrence, not one already running.
A fresh owner capture applies only to the definition captured, even if another
manager edits the job before the update commits. Disabling or removing a job still
cancels its active occurrence; re-enabling it does not revive that cancelled
occurrence. A turn the occurrence already started in another session, for
example with `sessions_send`, belongs to that session: it keeps running when the
occurrence ends or the job is removed. Queued or replayed work checks current
authority when it starts.

A continuation waits for its current conversation turn to finish before reading
the current job and checking its source at launch. Trigger-supplied context does
not change that stored definition. Existing stored sources remain valid after an
upgrade, including jobs the scheduler disabled. A rejected source is recorded as
a terminal failure instead of repeatedly retrying the same authority error.

While an `at` agent-turn continuation in an explicitly named conversation waits
for a result, it can call `automations` with `action: "next_check"` and `in: "3m"`
to rearm that same job. It does not create a new job or change its task, target,
or permissions. Without a next-check proposal, ordinary one-shot completion and
`deleteAfterRun` behavior are unchanged.

请求通过准入后，手动运行使用与计时器触发运行相同的计划执行上下文。结束开始运行的聊天回合或工具调用不会使作业的工具访问权限过期。该作业仍使用其存储的权限和当前的工具限制；手动启动它不会授予调用者对该作业的额外权限。

当每个新的计划消息调用开始时，将检查当前的全局、代理、配置文件和提供程序工具策略。配置更改适用于以后的调用；已接受的调用保留其配置。禁用或删除作业、撤销其 `message` 功能或撤销其调用者或插件权限会阻止该事件进一步受影响的读取，包括在另一个提供程序请求或结果交付之前的待处理读取。重新启用作业不会恢复事件被撤销的访问权限。

A new account-bound job created by a verified local administrator retains that
authenticated local source, allowing provider-permitted reads through its saved
creator account. Editing its `toolsAllow` cap from the same local source explicitly
reauthorizes an existing job. Description, display-label, and exact no-op edits
preserve the recorded source. Changes to model-facing names, prompts, tools, schedules,
or other executable behavior need fresh source authorization and clear the old source
when none is present. Remote management alone cannot supply local-source authorization,
and older jobs without a provable origin remain blocked until reauthorized or recreated
from a fresh authorized source. Blocked jobs are discoverable: `openclaw automations status`
reports a `reauthorizationRequired` count, and each affected job's details and list entries
carry a `reauthorizationRequired` flag. Re-saving the job's tool cap from the creator's
authenticated turn records a fresh origin and unblocks the job without changing its
account-scoped authority; recreating it from the intended account is the fallback when the
creator turn is unavailable.

计划轮次还可以发送 `edit`、`delete`、`pin` 和 `unpin` Discord 消息。代理创建的作业使用其记录的创建者帐户和 Discord 的委派目标限制。操作员创建的作业使用 Discord 的操作员目标策略。可信操作员作业还可以使用 `channel-edit`，包括现有的通道和线程编辑选项；帐户创建的作业不继承操作员管理。

对于这些写入，作业的工具策略中需要 `message`、启用的帐户和操作以及机器人所需的 Discord 权限。使用更新的 Discord 插件和 [ 计划写入支持 ](/plugins/sdk-channel-plugins#scheduled-channel-administration)。

当经过身份验证的 Discord 轮流授权其当前定义时，帐户绑定作业可以使用 Discord `channel-edit`。 OpenClaw 私下保留该请求者的 Discord 帐户和发送者身份，并且 Discord 的当前频道或线程权限必须允许编辑。原始会话创建者和配置的 OpenClaw 所有者不能替代这些本机权限。

来自作业所属对话和帐户的可执行编辑将作业绑定到当前授权的编辑者。这包括提示、模型、名称、计划、交付和工具策略。没有匹配的经过身份验证的 Discord 请求者的可执行编辑会清除此权限并停止旧事件中的进一步本机操作。描述和显示标签的更改保留了它。

较旧的作业、由较早的作者编辑的作业以及请求者授权被清除的作业需要新的授权才能运行 `channel-edit`。从原始 Discord 对话和帐户中，要求代理使用包含 `message` 的显式有限 `toolsAllow` 列表编辑作业，或在那里重新创建它。如果其执行授权也丢失，则从该对话中重新创建它；管理访问本身并不能恢复丢失的授权。编辑者必须已经具有自动化管理访问权限。其他工作行为维持现有政策； CLI 编辑无法发明 Discord 请求者。这些请求者事实从公共作业结果中被省略，并且不需要新的设置。

通道名称查找和后续写入请求保留当前作业和插件权限。配置更改适用于下一次消息调用；禁用或缩小作业本身会停止以后的请求并在当前调用中重试。如果授权在响应挂起时结束，则已确认的写入仍会返回其结果。

### <a id="inference-account-continuity"></a> 推断账户连续性

Main-session system events use the main session’s model, not the scheduled subagent model. New reminders follow the chat’s current inference account on each run. Creating the reminder does not pin an account, and running Doctor later does not change that. For reminders saved by older releases, repairing Doctor adopts an eligible stored account so the original job can continue. An environment SecretRef needs no stored account. If Doctor imports a literal provider key into a stored account, it also adopts that account for the saved event. To record an account explicitly, run `openclaw automations edit <jobId> --model <current-session-model>@<profileId>`. This binds the account without pinning the model or changing the event text, schedule, or ID. Without a configured model, the event cannot complete.

New scheduled prompts, including `--session main --message`, privately retain their selected stored inference account and compatible authentication route. Converting an unbound reminder to a scheduled prompt records the account selected for the new prompt. A job created on a configured key has no stored account to record. If its route later requires a stored account, select that account explicitly on the job; changing the conversation alone does not authorize the switch. OAuth and API keys can remain enabled together:
changing interactive defaults, profile order, or the job’s plain model selection does
not switch the job’s account or billing route. Automatic ownership remains distinct
from an explicit user profile pin. Token refresh within the same authorization is
allowed. Deleting, replacing, or revoking that authorization refuses the job's models on
that provider instead of switching to another of its accounts. Model and route
compatibility still apply.

The recorded account governs only its own provider. Configured fallback models on other
providers select their credentials live, the same way an interactive run does, so a job
bound to one provider still fails over when that provider is out of quota or down. This
also applies when the recorded account was replaced or removed: its provider is refused,
and the rest of the fallback chain still runs. If a job has no model of its own and the
default model moves to another provider, the job follows it with live credentials.

At creation, account capture follows scheduled-model selection, including an
allowed `model@profile` value in per-agent or global `subagents.model`. A disallowed
scheduled model falls back without retaining that model's account.

To change an account deliberately, update the job with a model/profile selection,
for example `--model "openai/gpt-4.1@work"`. This captures a fresh authorization.
To list accounts while the Gateway runs, use `openclaw gateway call models.authStatus`.

A run that reaches a removed, signed-out or replaced recorded account, and that no
fallback on another provider could finish, auto-disables the job once with reason
`account-unavailable`. A fallback that failed for a reason that can pass keeps the
normal retry schedule. The notice names the repair: sign in again if needed, record
the account with `model@profile`, then run `openclaw automations enable <jobId>`. The
notice does not name the account; run history keeps the full refusal.

If the recorded account was removed or signed out, an explicit plain-model edit
such as `openclaw automations edit <jobId> --model openai/gpt-4.1` can release the
dead binding when that model selects a key in the environment or provider config.
The edit preserves the job and its history, and cannot change its recorded runtime
on the same provider. A remaining stored account still requires an explicit
`model@profile` selection. Valid bindings, unrelated edits, and
`--clear-model` keep the recorded account.

For legacy jobs without a recorded inference owner, `openclaw doctor --fix` records
the account the job's next unbound run would use: an explicit selection, or else the
first account in the run's normal account order, ignoring temporary rate-limit
cooldowns. With `auth.order` set, that is the account every earlier run used; without
it, runs rotated between accounts of the same type by last use, and Doctor records one
of them. When several accounts are eligible, Doctor names the others and the command
to change the choice.
Doctor can also adopt host-managed accounts on an explicitly selected Codex runtime; it records that runtime with the account. Native-owned or model-locked sessions remain unchanged.
Doctor uses normal automation model selection, preserves inherited defaults and
fallback lists, leaves existing bindings unchanged, and backs up cron state before
committing. Missing accounts, and personal accounts needing their owner's
authorization, are left unchanged with job-specific adoption instructions.
Run `openclaw doctor --lint` to preview missing bindings. Add `--all` to inspect
unavailable profiles referenced by saved account order. An empty per-agent credential store
can be valid when credentials are inherited from the shared store; Doctor checks
effective credentials before reporting a missing profile. It does not remove a
missing profile from account order or recreate its credentials automatically.

Gateway boot and `openclaw doctor --fix` use the same account-adoption owner for
legacy host-account jobs, including after a container image replacement.
Startup checks potentially unmigrated host-account jobs in the background without
delaying cron readiness or operations. The scan has a five-second aggregate budget;
if it expires, one warning reports how many jobs were not checked and points to
`openclaw doctor --lint` for a complete check. Startup does not capture credentials
or rewrite jobs.

Keys in the environment or provider config have no stored account to record. A job
on such a route stays unbound and runs on that key; once a stored account becomes eligible for its route, the
job stops with the adoption instructions instead of switching to that account. Job
creation follows the same rule. An account refusal ends the run; it never falls back
to another model or provider. Credentialless models remain usable without an account.

Unbound CLI-runtime automations need no inference binding when the CLI account
selector chooses native login. If it selects a stored profile, scheduled runs refuse
to borrow that account. For an agent-turn job, Doctor, lint, and startup give the
explicit `openclaw automations edit <jobId> --model <provider/model>@<profileId>`
recovery command. This edit also sets the primary model. For a system event, keep
the reminder as-is: select a model with an eligible host-managed account in the
owning agent’s main session, then run `openclaw doctor --fix`. Other turns in that
session also use the selected model. Doctor never adopts CLI accounts automatically. To explicitly choose Claude CLI's native login for an agent-turn job, use
`anthropic/<model>@anthropic:claude-cli` with the same edit command.
OpenClaw does not forward a stored inference profile on the native-only path.
Jobs with a saved inference binding keep using that account.
Known provider-auth environment variables and the backend's credential exclusions
are removed after environment overrides, even when the live-test preserve-env
option is set. Runtime settings, such as the context window, are retained.
For paired-node runs, the Gateway withholds host credentials on every node. Nodes
advertising native-only auth support also use their own provider inventory to
remove credentials. Older nodes retain their existing local environment behavior
and receive no new invocation parameter. Update the node and approve its new
capability to apply node-side filtering.

Native runtime-owned jobs retain their runtime’s existing authorization checks, and a
native connection cannot silently replace a job’s recorded host-managed inference account.
An explicit update from an authorized native creator can adopt its runtime authority.
An authorized `--model anthropic/<model>@anthropic:claude-cli` edit can replace a
stored account with Claude CLI’s native login when the job’s execution route uses
that CLI. This preserves the job’s identity, history and tool cap; ordinary
model or default changes never clear an available stored account.
Moving a job to an agent with a different credential owner requires explicit account adoption.
Tool and delivery accounts remain separate from the inference account.

`--model` selects the job's primary model ahead of any carried session preference. It does not erase the session's saved `/model` preference; that preference can apply again after the job's model is cleared. Configured fallback chains still apply. An unresolved or disallowed model fails the run with an explicit validation error rather than silently falling back to the default. If a job has `--model` but no explicit or configured fallback list, OpenClaw passes an empty fallback override instead of silently appending the agent primary as a hidden retry target.

提供者超时后的回退将继续相同的计划轮次并重用其保存的用户输入。失败的尝试不会完成转弯或重复预定的提示。

选择适合工作难度的模型，而不是代理的默认模型。例行自动化（摘要、分类、分类、状态检查）在较轻的模型上运行良好，每次运行更便宜、更快，并且在整个计划中累计。为需要深度推理的作业保留默认模型，并在轻型主节点因故障而升级时使用 `--fallbacks`。

孤立作业的模型选择优先级，从高到低：

1. 每个作业载荷中的 `model`（显式配置；不允许的模型会使运行失败）
2. Gmail hook 模型覆盖（仅当运行来自 Gmail 且该覆盖被允许时）
3. 用户选择的已存储自动化会话模型覆盖
4. Agent/default模型选择

A user-selected stored session model is an exact selection, as described in [selection source policy](/concepts/model-failover#selection-source-policy): if it fails, the run reports the failure instead of answering from configured fallbacks. The same applies to an agent turn in a main or custom (`session:<key>`) session and to a main-session system event when the session's model was selected by the user. Per-job `--fallbacks` still apply.

Fast 模式遵循解析后的实时选择。孤立自动化按以下顺序解析：已存储会话中的 `fastMode`、每个 agent 的 `agents.entries.*.fastModeDefault`、全局的 `agents.defaults.fastModeDefault`，然后是所选模型的 `params.fastMode`。自动模式使用模型的 `params.fastAutoOnSeconds` 截止时间，默认为 60 秒。

当运行时报告令牌使用情况而不产生成本时，自动化估算将使用所选代理的本地 `models.json` 价格以及为该运行保留的模型元数据。

如果运行遇到实时模型切换切换，调度程序会使用切换后的 provider/model 重试，并为活动运行保留该模型选择。具有记录的推理帐户的作业保留该帐户及其兼容的身份验证路由；交换机不能采用不同的帐户。重试次数是有限的：在初始尝试加上 2 次切换重试后，调度程序将中止而不是循环。

Before an isolated run starts, OpenClaw checks reachable local endpoints for configured `api: "ollama"` and `api: "openai-completions"` providers whose `baseUrl` is loopback, private-network, or `.local`. This preflight walks the job's configured fallback chain and only marks the run `skipped` once every candidate is unreachable; `--fallbacks ""` keeps that walk strict to just the primary model, and a user-selected stored session model keeps it strict to that model. A down endpoint records the run as `skipped` with a clear error instead of starting a model call. The result is cached for 5 minutes per endpoint (not per job or model), so many due jobs sharing a dead local Ollama/vLLM/SGLang/LM Studio server cost one check instead of a request storm. Skipped preflight runs do not increment execution-error backoff. They use the existing [failure-alert policy](/automation/cron-jobs/delivery#failure-notifications) without requiring `failureAlert.includeSkipped`; recurring jobs remain enabled and recover automatically when a later preflight finds the provider reachable.

客户端预检超时不会被缓存。下一次计划的运行会再次检查端点，而不是从另一次运行继承超时。

本地检查打开和关闭 TCP 连接，而不发送 HTTP 请求或提供者凭据，因此经过身份验证的本地服务器不会记录虚假的 `/models` 授权失败。 TLS，认证和模型错误通过推理处理。通过托管代理路由的端点将连接检查推迟到推理，而不是测试直接连接。

### Job scratch and quiet results

Each job can keep private task context in scratch stored in the shared state
database, capped at 256 KiB. Present scratch is injected into the job's bounded
run context. It is omitted from job lists, full job definitions, and run-history
responses.

<Warning>
Do not put API keys, tokens, or other secrets in scratch. It becomes model prompt
context even though it is omitted from job-list and history responses.
</Warning>

```bash
openclaw automations scratch <job-id> --set "Check only for newly blocked work."
openclaw automations scratch <job-id> --json
```

Scratch updates use revision compare-and-swap. The CLI reads the current revision
before writing; `--expected-revision <n>` pins a known revision. During an
automation turn, the `automations` tool exposes self-scoped `scratch_get`,
`scratch_set`, and `record_result` actions. They do not grant access to another
job's scratch or settings.

`scratch_get` returns content and the current revision. `scratch_set` replaces
the complete content, or clears it with `null`, and requires `expectedRevision`
from that read. If the prompt says scratch was shortened, reread the complete
content before replacing it. On a revision conflict, read again and reconcile
the content instead of overwriting another edit.

Use a normal final reply for a visible result and `NO_REPLY` for silence.
`record_result` accepts one outcome (`no_change`, `progress`, `done`, `blocked`,
or `needs_attention`). `no_change` needs no summary; every other outcome requires
a trimmed summary of 1–2000 characters. Repeating the accepted result returns it
again; a different second result is rejected. It records the result without
sending a notification by itself. In the Control UI, run history shows each recorded outcome.
An enabled job that reports `blocked` or `needs_attention` keeps its summary visible in
Automations through quiet checks. Reporting `progress` or `done` clears that notice. After a
successful run, the last meaningful result is saved with the job and included as
bounded context in its next prompt, even when the final reply is silent. Quiet
checks and execution failures do not overwrite that result or append result
boilerplate to the conversation. This is not a delivery retry queue. `no_change`
keeps runner delivery silent without hiding execution failures. A `progress`,
`done`, `blocked`, or `needs_attention` summary is the run's authored outcome:
an earlier tool failure the run moved past no longer adds a generic
`⚠️ <tool> failed` notice to an otherwise silent run. The notice names the
called tool, not the Tool Search dispatcher. The failure stays visible
in the transcript and progress lane. A failed tool call counts as recovered
once the same tool later succeeds. A call to a tool the run does not have never
runs, so the next tool call that runs and succeeds recovers it. A run that only
made that call and then ended silently is still a failure. Adaptive scheduling still uses `next_check` on a paced
job. Scratch is context, not another scheduler:
runtime does not parse `tasks:` blocks or read `HEARTBEAT.md`.

With `payload.skipIfScratchEmpty: true` (`--skip-if-scratch-empty`), blank text,
comments, headings, fence markers, and empty checklist stubs count as an empty
checklist. An empty checklist completes the run without a model call: history
records `status: "ok"` and `completionStatus: "succeeded"` with the summary
`Automation scratch is explicitly empty`, with no "did not start" notice or
skipped-run alert. Removing scratch with `--unset` is different: missing scratch does
not suppress a run. Disable the job when it should stop regardless of scratch.

### <a id="command-payloads"></a> 命令载荷

命令有效负载在网关调度程序内运行脚本，而无需启动模型支持的轮次。它们在网关主机上执行，捕获 stdout/stderr，在作业的运行历史记录中记录运行，并重用相同的 `announce`、`webhook` 和 `none` 交付模式作为代理轮流作业。

<Note>
当代理轮流自动化的执行人员需要批准时，卡片将被传送到连接的批准界面，并且运行等待决策；回答 **Alwaysallow** 会铸造一个范围内的常设补助金，以便以后的事件在没有提示的情况下运行。请参阅 [ 自动化常备赠款 ](/tools/exec-approvals#standing-grants-for-automations) 的生命周期、列表和撤销。

命令载荷是面向操作员管理员的 Gateway 自动化接口，而不是 agent 的 `tools.exec` 调用。创建、更新、移除或手动运行自动化作业都需要 `operator.admin`；之后按计划运行的命令会在 Gateway 进程内执行，并作为由该管理员创建的自动化运行。Agent 执行策略（`tools.exec.mode`、审批提示、每个 agent 的工具允许列表）约束的是模型可见的执行工具，而不是命令载荷。
</Note>

```bash
openclaw automations create "*/15 * * * *" \
  --name "Queue depth check" \
  --command "scripts/check-queue.sh" \
  --command-cwd "/srv/app" \
  --announce \
  --channel telegram \
  --to "-1001234567890"
```

`--command <shell>` stores the Gateway host's shell: `argv: ["sh", "-lc", <shell>]` on macOS and Linux, or `argv: ["cmd.exe", "/d", "/s", "/c", <shell>]` on Windows, where the command uses `cmd.exe` syntax such as `%VAR%`. The CLI asks the Gateway for its platform; when the Gateway cannot report it, the command fails and asks for `--command-argv` instead. Jobs created before this rule on a Windows Gateway keep their stored `sh -lc` argv and fail with `spawn sh ENOENT`; rerun `openclaw cron edit <job-id> --command <shell>` to store the Windows shell. Use `--command-argv '["node","scripts/report.mjs"]'` for exact argv execution without shell parsing. Optional `--command-env KEY=VALUE` (repeatable), `--command-input`, `--timeout-seconds` (default 10 minutes), `--no-output-timeout-seconds`, and `--output-max-bytes` control the process environment, stdin, and output bounds.

On `automations edit`, `--command-env` replaces all stored environment overrides; repeat every variable you want to keep. After a successful edit, the CLI warns on stderr with the dropped key names, never their values. This warning is best effort if the stored job cannot be read.

投递的文本源自进程输出：非空 stdout 优先；如果 stdout 为空而 stderr 非空，则投递 stderr；如果两者都存在，调度器会发送一个简短的 `stdout:`／`stderr:` 区块。退出代码为 `0` 时，运行记录为 `ok`；非零退出、信号中断、超时或无输出超时会记录为 `error`，并可能触发失败告警。仅打印 `NO_REPLY` 的命令会使用常规自动化静默标记抑制机制，不会向聊天发送任何内容。

当运行截止时间停止命令时，运行历史记录在有界进程清理后保留其捕获的输出和命令超时原因。该截止日期后不会开始完成交付。

### <a id="script-payloads"></a> 脚本载荷

脚本有效负载在与触发脚本相同的代码模式执行器中无头运行，无需启动会话代理轮次。它们默认可用；设置 `cron.triggers.enabled: false` 将禁用脚本有效负载以及条件触发脚本和流计划的创建和执行。脚本作业仅支持 `main` 和 `isolated` 会话目标。

脚本仅获取自作用域的 `automations` 操作（状态、列表、获取、删除、运行和 next_check），而没有添加、更新、运行或唤醒。要稍后恢复对话，请改为安排 `agentTurn`。

```bash
openclaw automations create "0 * * * *" \
  --name "Hourly queue check" \
  --script ./automation/check-queue.js \
  --script-timeout-seconds 300 \
  --script-tool-budget 50 \
  --session isolated \
  --announce
```

使用 `--script <file|->` 从文件或标准输入读取 JavaScript。 CLI 保留文件路径中的前导和尾随空格；将路径引用为一个 shell 参数。超时默认为 300 秒，上限为 900；工具预算默认为 50 次调用，上限为 200 次。这些有效负载预算与较小的触发门评估预算是分开的。

脚本有效负载可以将配置的 MCP 服务器工具调用为 `MCP.<server>.<tool>({ ...input })`，就像交互式代码模式一样。 MCP 是按服务器选择加入的：使用精确工具（例如 `wispr-flow__search_meetings`）或服务器范围的 glob（例如 `wispr-flow__*`）来命名作业 `toolsAllow` （`--tools`） 中的每个服务器。通配符 `*`、缺失的 `toolsAllow`、没有服务器前缀的 glob 或从未提及 `MCP` 的脚本不会启动服务器。在指定服务器内，拥有代理的工具策略仍然适用。每次运行都会为指定服务器启动自己的运行时，根据脚本超时计算连接时间，根据工具预算计算每次调用，并在运行结束时退出运行时。 `MCP` 中不存在无法启动的命名服务器；如果脚本失败，则运行错误以 `MCP server "<name>" is unavailable: <reason>` 结束。有关共享详细信息，请参阅 [ 事件触发器](/automation/cron-jobs/schedules#event-triggers-condition-watchers)。

脚本可以返回一个包含以下可选字段的对象：

- `notify`：通过作业的 `announce`、`webhook` 或 `none` 投递模式发送的文本。若省略，则不发送任何内容。对于 `main` 作业，该文本会变成一个系统事件。
- `wake`: `"now"` requests immediate session processing of `notify` (or a compact completion event). The legacy `"next-heartbeat"` value assigns the notice to an eligible scheduled automation; a missing target is reported.
- `state`: JSON state, capped at 16 KB and persisted only after a successful run. If required delivery fails or is unconfirmed, the previous state is kept. The next run receives a frozen copy as `trigger.state`, matching trigger scripts. Because that namespace has one persisted owner, a script payload cannot be combined with a condition trigger on the same job.
- `nextCheck`：例如 `"15m"` 这样的持续时间。它仅对启用了 pacing 的作业有效，并使用与代理轮次提议相同的 pacing 限制。

抛出异常、超时、工具预算耗尽、结果无效，以及未启用 pacing 却使用 `nextCheck`，都属于正常的自动化运行错误：它们会进入运行历史，触发退避和失败告警处理，但不会持久化返回的状态。

Before starting a script or condition check that reuses a prepared Docker sandbox,
OpenClaw checks the container's state. If it has stopped, sandbox provisioning starts
the existing container before the evaluation begins. A stop during an evaluation
can still fail that run. Recovery happens before the next evaluation begins.

插件重新加载会使缓存的脚本准备无效。如果插件在安装过程中退出，OpenClaw 在启动脚本之前会在原始截止日期内刷新工具一次。脚本启动后的失败永远不会触发此设置重试。如果刷新失败，运行历史记录和失败警报将说明自动安装恢复失败并且脚本未运行。

更改正在运行的作业的脚本有效负载或保存的状态可以保护旧脚本返回状态的编辑，包括网关重新启动后恢复完成时的情况。完整的运行仍然保留着它的历史。

## <a id="authoring-recurring-jobs"></a> 创作重复作业

重复作业会在每次火灾时重新运行相同的指令，因此模型从头开始计算的任何内容每次运行都会花费相同的时间和令牌。保留模型进行判断，将可重复的部分移入代码中：

- 将列表和比较、重复数据删除以及检查点或水印放入有效负载在单个 `exec` 调用中运行的工作区脚本中。
- 将详细说明保留在脚本旁边的工作区文件中，并让消息引用它（例如，“遵循 `scripts/<job>.md`”），因此大多数修复只需要编辑工作区文件，而不需要更新作业。
- 让消息名称包含运行应使用的确切工具 ID 和参数形状，而不是要求模型发现它们。
- Cap `toolsAllow` 运行实际需要的工具。
- 当脚本可以决定无事可做时，请使用条件触发器、[命令有效负载](#command-payloads)或[脚本有效负载](#script-payloads)，以便安静的火灾跳过模型。仅当 `toolsAllow` 命名（`<server>__<tool>` 或 `<server>__*`）时，脚本才能调用已配置的 MCP 服务器。当 `cron.triggers.enabled` 为 `false` 时，触发器和脚本负载不可用。
- 当运行失败时，使其失败，而不是自己发布错误：从触发器或脚本有效负载 JavaScript 抛出，或从命令有效负载退出非零值。返回错误字段的脚本仍然会成功。调度器拥有失败统计：只有[失败警报](/automation/cron-jobs/delivery#failure-notifications)等待连续失败的运行；运行自己的输出仍然遵循作业的交付设置。

## <a id="execution-styles"></a> 执行样式

### <a id="codex-apps-in-scheduled-automations"></a> 计划自动化中的 Codex apps

Codex-created 自动化可以保留经过身份验证的创建者线程可用的应用程序 ID 和权限上限。在执行时，OpenClaw 需要相同准备的 Codex 配置文件和帐户，然后根据当前应用程序策略缩小存储的上限。撤销的应用程序、account/runtime 更改和交互式审批要求停止执行并显示恢复消息；他们永远不会退回到更广泛或不同的凭据。没有捕获的应用程序信封的旧作业将继续其普通的非应用程序行为；仅当需要 Codex 应用程序访问权限时才重新创建或重新授权。请参阅 [Native Codex 插件](/plugins/codex-native-plugins#scheduled-automations)。

| 样式           | `--session` 值   | 运行于                                              | 最适合                        |
| --------------- | ------------------- | -------------------------------------- | ------------------------------- |
| 主会话    | `main`              | 业主智能体主要会话                          | 提醒、系统事件        |
| 隔离会话        | `isolated`          | 专用 `cron:<jobId>`                             | 报告、后台例行任务      |
| Current session | `current`           | Child run of the creating conversation | Context-aware recurring work    |
| 自定义会话  | `session:custom-id` | 持久化的命名会话                             | 基于历史记录构建的工作流 |

Agent-turn jobs default to the creating conversation when the create request carries session context. Callers without a session key, including CLI and API callers that do not supply one, fall back to `isolated`. System events default to `main`; command and script payloads still default to `isolated`.

对于 `announce`，代理、命令和脚本结果属于接收它们的聊天或主题。不同的传递目标得到结果而不是创建对话；如果没有外部路由，则创建会话会接收它。孤立的运行仍然不会读取该对话的历史记录。请参阅 [ 自动化交付 ](/automation/cron-jobs/delivery) 以进行生成检查和重复预防。

<AccordionGroup>
  <Accordion id="main-session-vs-current-vs-isolated-vs-custom" title="主会话、当前会话、独立会话、自定义会话">
    **Main session** jobs run their system event or agent-turn payload through the owning agent’s ordinary session queue, with that session’s existing context and delivery context. The automation remains running until the turn settles; queue acceptance alone is not success. Internal automation turns do not extend daily or idle reset freshness; only visible user activity updates session freshness. **Current-session** jobs run as a child of the conversation that created them: each run has its own `cron:<jobId>` run session, works with that conversation's resources and authority, reads a bounded tail of the conversation, and delivers the final visible assistant result to the resolved destination (the creating conversation when no external route is configured). **Isolated** jobs run a dedicated agent turn with a fresh session. **Custom sessions** (`session:xxx`) persist context across runs, enabling workflows like daily standups that build on previous summaries.

    `current` binds conversation context, not the original agent execution; announce results belong to the resolved delivery destination. The child run has its own session identity and captured tool restrictions, and the conversation's own session row is not changed by it. While the conversation is current, a linked `current` job uses that conversation's dashboard and memory. It runs on its own scheduled model (its `--model`, or the agent's default) with the runtime and inference account recorded when the job was created, so switching the conversation's model or runtime later does not change the job's runs. A job with no recorded account, such as one on a CLI backend that uses its own login, keeps following the conversation's model selection. So does a job whose account was recorded before OpenClaw recorded runtimes, until its account is selected again with `--model <provider/model>@<profile>`. A `current` or `isolated` job linked to the conversation that created it works in that conversation's saved workspace and working directory while the conversation is current, at the workspace root rather than a subdirectory, and keeps the conversation's required sandbox. An unlinked job, or one whose conversation was reset, uses the scheduled agent's workspace. A job whose conversation was removed or archived, or whose bound worktree is gone, pauses instead of running. Resetting the conversation during a run ends the run: OpenClaw tools refuse further effects, and a CLI backend's process is stopped so its own file tools cannot keep writing to the workspace. It does not inherit the conversation's cloud worker placement. Messages sent to the job's cron session address its latest run, independently of the bound conversation. In-flight turns sent through that stable cron key are canceled if the key is reassigned. A task-specific checkout path in the prompt does not grant access to it. Before using a job to continue repository work, verify that its execution environment can access the required checkout and tools; otherwise keep the work with its existing execution owner. A result committed to the conversation does not itself resume the original agent.

    Custom-session agent turns enter the session's ordinary turn queue and wait for active work before preparing context, so a scheduled tick cannot invalidate an in-progress compaction. The automation remains running until that turn settles; queue acceptance alone does not count as success. Saved authenticated continuations retain their original source and its current permissions through execution and delivery.

    要稍后返回此对话（例如，重新检查 CI），请使用 `payload: { kind: "agentTurn", message: "Instructions for your next turn" }` 和 `sessionTarget: "session:<your session key from Runtime>"` 添加一次性 `at` 作业。它在具有相同历史记录的现有对话中运行并保存了 workspace/worktree.

    With `session.scope: "global"`, `session:global` targets the selected agent's existing global conversation, just like its main-session alias. Keep the literal `global` key; an explicitly agent-qualified named key remains a separate target.

    Custom-session agent turns use the existing session’s saved workspace and working directory, including its managed worktree. Requester-scoped jobs may use a saved workspace only for their owning conversation; trusted operator-scheduled jobs can target another conversation’s saved workspace. A missing, retired, or mismatched worktree stops the run instead of falling back to the agent’s default workspace. Filesystem containment and the job’s tool restrictions still apply; a path in the job prompt does not grant access. Persistent-session rollover keeps the saved workspace binding, permission mode, containment root, and inherited tool restrictions; other detached runs inherit it only from a current creating conversation, as described for `current` jobs above. A new `session:custom-id` without an existing session starts in the configured agent workspace. Use `delivery: { mode: "none" }` without an external target for quiet named-session work that needs no runner fallback announcement.

    Main-session automation events are self-contained reminders. They include their own job scratch and notices assigned to that occurrence, not another monitor’s checklist or unrelated queued events. Put required instructions in the job payload or scratch.

    Main-session agent-turn jobs support ordinary announce delivery, including an owner target. Main-session system-event and script jobs cannot use a separate chat announce target; edits that enable it are rejected without changing the job. Primary webhook delivery remains supported for main-session jobs.

  </Accordion>
  <Accordion id="what-fresh-session-means-for-isolated-jobs" title="“新会话”对于孤立的作业意味着什么">
    A new transcript/session id per run. OpenClaw carries safe preferences (thinking/fast/verbose settings, labels, display names, sidebar placement, custom categories, icons and colors, dashboard face and presentation, explicit user-selected model/auth overrides), but does not inherit ambient conversation context from an older automation session row: channel/group routing, send or queue policy, elevation, origin, or ACP runtime binding. Use `current` or `session:<id>` when a recurring job should deliberately build on the same conversation context.

    Messages sent to the job's `cron:<jobId>` session, for example with `sessions_send`, address its latest run. A message still queued when that run ends can fail, and the next run reassigns the key, so later runs start without it. Put information that later runs need in the job payload or [scratch](#job-scratch-and-quiet-results).

  </Accordion>
  <Accordion id="unattended-run-contract" title="无人值守运行合同">
    A started scheduled turn finishes under the configuration it started with; configuration edits apply to the next run. The MCP owner still retires changed server connections; retained calls cannot use a retired connection. Unstarted work can re-admit automatically after a relevant policy change.

    Isolated automation and hook agent turns are explicitly unattended: no one is present to clarify or approve. The final reply must be the deliverable rather than a plan, acknowledgement, or request for input. If the job asks for a status or digest every run, the agent returns it as the final reply even if nothing changed. It does not record `no_change` or return `NO_REPLY` for a required report. An intentionally quiet check returns `NO_REPLY` and can optionally record `{"action":"record_result","outcome":"no_change"}` without a summary. New blockers and changes that need action get a concise result. Execution failures remain visible rather than being treated as no change. For machine-checkable conditions, use an existing deterministic condition trigger or script to skip inference when nothing changed, instead of paying for a model turn to rediscover that fact.

    完成的模型运行并不能证明所请求的任务成功。调度程序不会将助理散文归类为执行错误：阻止程序报告仍然是普通输出，包括子代理确定的最终答案。它遵循作业的交付策略，并且本身不会触发重试、错误回退、故障警报或所有者对话修复。运行时故障（例如提供程序错误或执行超时）仍然会使运行失败并使用正常的调度程序故障策略。所需的交付失败单独跟踪；请参阅 [ 故障通知 ](/automation/cron-jobs/delivery#failure-notifications)。

    对于受信任的计划作业，如果作业自身的指令明确要求提出问题或制定计划，则以作业指令为准；如果某个作业已不再需要，Agent 可以将其删除。外部钩子回合只会接收通用的无人值守契约；跨越外部内容边界时，它们不会接收该覆盖规则或自行删除指导。

  </Accordion>
  <Accordion id="subagent-and-discord-delivery" title="分代理及Discord发货">
    Child completion does not resume an isolated automation turn. If the orchestrator must act on child results (for example, integrate or verify their work), it must spawn with `collect: true` and collect the results with `agents_wait` before ending its turn; fire-and-forget delegation is valid when the child output itself is the deliverable.

    当隔离自动化运行编排子代理时，交付更喜欢最终的后代输出而不是陈旧的父临时文本。如果后代任务仍在运行或解决，OpenClaw 会抑制部分父级更新而不是宣布它。这包括等待其后继者启动的已生成协调器以及其结果交付仍待处理的已完成后代。等待共享现有的运行截止日期并在取消时停止。一个 `delivery.mode: "none"` 运行，其轮流只将工作交给子进程，在相同的截止日期内等待子进程，并将子进程的最终答复记录为运行输出，而不发送它。即使交付是 `none`，子代理也必须返回有意义的结果或具体的阻止程序。仅返回 `NO_REPLY` 的子项进入 [missing-answer recovery](/tools/subagents/announce#announce)；如果仍然没有产生结果或超时，则自动化失败。

    For successful children, spawn-only handoffs use the complete final answer
    while it is still retained, not the 4,096-character lifecycle preview. If the
    complete answer is no longer available, delivery keeps the existing preview,
    including its trailing `…`.

    对于纯文本 Discord 宣布目标，OpenClaw 发送最终助理文本一次，而不是重播 streamed/intermediate 文本和最终答案。媒体和结构化 Discord 有效负载仍单独交付，因此附件和组件不会丢失。

  </Accordion>
</AccordionGroup>
