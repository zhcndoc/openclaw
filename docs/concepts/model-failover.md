---
summary: "OpenClaw 如何轮换认证配置文件并在不同模型之间回退"
read_when:
  - "诊断身份验证配置文件轮换、冷却时间或模型回退行为"
  - "更新认证配置文件或模型的故障转移规则"
  - "了解会话模型覆盖如何与回退重试交互"
title: "模型故障转移"
sidebarTitle: "模型故障转移"
---

OpenClaw 分两个阶段处理失败：

1. **Auth-配置文件轮换** 在当前提供商内。
2. **模型回退**到`agents.defaults.model.fallbacks`中的下一个模型。

When an assistant failure explicitly identifies an unknown, missing, or retired
model, OpenClaw skips other credentials and advances to the configured fallback.
Without a fallback, it surfaces the error. Account-access and plan restrictions,
authentication failures, quota errors, and ambiguous not-found responses still
allow profile rotation.

Turn usage includes completed model candidates even when their answer is discarded
during fallback. Costs retain each candidate's price; if any completed candidate's
price is unavailable, the total cost stays unknown. The final selected model and
its last-call usage still determine the reported model and context-window usage.

在轮换配置文件或更改模型之前，运行程序会尝试针对临时速率限制和提供程序故障进行有限的相同模型恢复。它延续现有的记录，保留部分输出和已完成的工作。指示代理在决定是否重复之前检查中断的操作。重试状态显示等待和尝试计数。仍然可以取消。无需额外配置。

Explicit organization tokens-per-minute (TPM) exhaustion is tracked per model.
Embedded model calls and direct completions share a process-local admission gate:
requests using the affected provider endpoint, account, and model wait for
the provider's retry floor before being sent. This includes streamed rate-limit
errors. `Retry-After` and exhausted quota reset headers are honored by the provider
error parser. A full-refill reset is not a minimum wait when the bucket still has
tokens and the provider supplies a shorter retry hint.

A timed 429 with a retry delay longer than one minute also uses this shared
route/account gate, even without organization-TPM wording. When the remaining
wait exceeds `retry.provider.maxRetryDelayMs`, later turns fail fast without
sending another request to that route. The terminal notice names the limited
model, gives the provider's reset time as a relative wait and an absolute date,
and points to the model picker or `agents.defaults.model.fallbacks` in Settings.
Dates use the configured UI locale and `agents.defaults.userTimezone` when
available, otherwise the host's locale and timezone. Short or unknown waits
retain the brief retry notice. These in-memory gates do not survive a Gateway
restart; saved auth-profile cooldowns retain their existing persistence.

During recovery, interactive turns take priority over subagents and background
work such as reviews and titles. Queued requests resume one at a time with
100–250 ms of jitter between admissions. The status reads **Waiting for rate
limit**; cancellation, run deadlines, retry budgets, and configured delay caps
still apply. The gate does not retry requests itself. A different fallback model
using the same account has its own gate.

Accounts share a gate when their explicit organization header or observed provider
error identifies the same organization. Until then, credentials are scoped
separately; requests without an account identity cannot be coordinated. State is
in memory and expires one minute after the latest retry floor. Successful traffic
does not extend recovery pacing. This does not coordinate other Gateway
processes or native harness transports such as the Codex app-server, which retain
their own transport and retry policies.

When a replay-safe embedded turn has an eligible model fallback, shared TPM
exhaustion allows at most two same-model retries within a 15-second recovery
window before advancing to that fallback. Without a fallback, the longer
rate-limit retry budget remains available. New turns route around a model with
an active gate when a later eligible candidate is available. If every eligible
candidate is saturated, the candidate with the earliest retry time enters its
shared gate. These switches use the existing rate-limit fallback notices,
status, and session stickiness. Once the gate expires, new sessions can start on
the primary again; sessions already using a sticky fallback keep that preference.

输出令牌限制与暂时的提供商中断无关。嵌入式运行时最多允许对截断的响应工具调用进行一次延续或仍需要答案的空长度停止。它记录输出限制通知并继续保存的记录，保留已完成的操作。第二个输出限制显示了未完成的结果。原始模型运行，`promptMode: "none"` 无法承载该历史记录，因此它们会在不重放原始请求的情况下显示输出限制。可见的部分答案仍然可见。

对于响应，`max_output_tokens` 包括推理和可见输出。该请求使用配置的`maxTokens`覆盖或模型的输出上限；服务层不会独立更改该上限。正在进行的长生成可能会超过流的空闲超时。单独运行的截止日期仍然适用；请参阅 [ 代理循环超时](/concepts/agent-loop#timeouts)。

ChatGPT 响应 WebSocket 连接到期和终端事件之前的正常关闭即使在流开始后也遵循此恢复策略。失效的socket被退役；恢复会继续保存的记录，而不是在传输内重放请求。

Anthropic 流错误保留其结构化错误类型，因此即使提供者的消息是通用的，速率限制、过载和身份验证失败也遵循相同的恢复策略。

Local worker deadlines and capacity refusals stop model fallback because another
provider cannot repair local saturation. Capacity errors ask you to check for
completed work before trying again. Genuine provider HTTP errors keep the normal
fallback policy.

本地脚本写入冲突不会重试模型、轮换帐户或触发模型回退。成绩单所有者重新读取当前修订版本并重试符合条件的追加一次。重复冲突会报告为本地错误；较旧的回复无法覆盖或绕过较新的用户回合。

Session-state changes before prompt admission also stop model fallback. If the
persisted user turn changes or the session reader is no longer current, OpenClaw
preserves the session-state error for the session's retry owner or reports it to
the caller. These errors do not produce an `unknown` provider-failure notice.
This includes a session entry changing during a read. Existing bounded recovery
stays with the reader; a read that still cannot be accepted surfaces the local
failure. Check the conversation for saved work before trying again with the
selected model.

Losing the canonical user turn during prompt projection also stops unchanged
retries and model fallback. If MCP cleanup cannot confirm closure, OpenClaw
preserves that cleanup failure instead of starting another model. Session and
cleanup recovery remain with their respective owners; changing providers cannot
repair these local faults.

仅当提供者确定推理或思维参数时，思维水平恢复才适用。 Model/account 限制和不相关的不受支持的选项保留其原始故障分类并遵循配置的回退策略。 OpenClaw 不会在思维禁用的情况下重试它们。

## <a id="runtime-flow"></a> 运行流程

<Steps>
  <Step id="resolve-session-state" title="解析会话状态">
    解析当前会话模型和认证配置文件偏好。
  </Step>
  <Step id="build-candidate-chain" title="构建候选链">
    Build the model candidate chain from the current model selection and the fallback policy for that selection source. Configured defaults, cron job primaries, and auto-selected fallback models can use configured fallbacks. A user selection that matches the configured primary keeps that chain; a different user-selected model is strict.
  </Step>
  <Step id="try-the-current-provider" title="尝试当前的提供商">
    尝试使用 auth-profile rotation/cooldown 规则的当前提供程序。在旋转配置文件或推进模型回退之前，运行将有限恢复应用于符合条件的瞬态故障。
  </Step>
  <Step id="advance-on-failover-worthy-errors" title="解决值得故障转移的错误">
    如果该提供方因可故障转移错误而用尽，移动到下一个模型候选项。
  </Step>
  <Step id="use-fallback-for-the-current-turn" title="对当前回合使用后备">
    运行获胜的后备候选者而不更改会话的选定 provider/model.
  </Step>
  <Step id="report-failure-if-exhausted" title="如果耗尽则报告失败">
    如果每个候选人都失败了，那么就要指出最终的失败。抛出的耗尽摘要包括结构化的每次尝试详细信息以及已知的最快冷却时间。
  </Step>
</Steps>

Fallback execution does not change the session's selected model. Most fallbacks apply only to the current turn; eligible rate-limit fallbacks can stay first for later turns through in-memory [session stickiness](#rate-limit-fallback-stickiness). The reply runner persists only fallback notice state so `/status` and transition notices can distinguish the selected model from the model that answered. It does not persist the fallback as the next turn's model selection.

A fallback that only relays a completed task result cannot start new delegated work.
A verified requester continuation after its child tasks settle is different: on
the built-in and plugin harness paths, it retains the requester's authorized
session tools so unfinished work can continue. The live settlement owner and
persisted child lineage must still match; an active Goal or completion message
alone does not grant that exception. The exception is host-mediated: native
collaboration stays disabled because it does not carry the settlement owner’s
final-effect authority check. Existing tool restrictions and Stop still apply.
CLI backends that cannot enforce settlement authority keep the report-only restriction.

当自动模型选择前进到回退时，放置在 OpenClaw 云工作线程上的会话将保留 OpenClaw 运行时。配置的提供程序、模型和身份验证配置文件后备规则仍然适用。显式会话或配置的运行时选择仍然严格：不兼容的运行时报告放置错误，并在重试之前需要兼容的目标。

When a failed cloud-worker candidate has already committed output, its fallback
continues from that output, including completed tool results. The worker starts
from the matching transcript leaf. Unrelated transcript changes still retain the
admission fence and can reject the worker's commit rather than overwrite history.

当配置的回退因代理运行达到最终超时或空闲超时成本失控断路器返回终端错误而停止时，`model-fallback/decision` 记录器会记录 `model_fallback_chain_stopped`，原因为 `agent_run_terminal_timeout` 或 `idle_timeout_circuit_breaker`。这些是终端停止，而不是提供商失败或尝试其他模型的请求。现有的运行截止日期和成本限制仍然适用。

Local session-coordination errors also stop fallback. For example, when prepared
session capability metadata changes, or another write changes the session entry
while a turn prepares its own write, OpenClaw surfaces that error without trying
another model. Changing providers cannot repair stale session state.
The `model-fallback/decision` logger records `local_runtime_coordination` for
these stops and `transcript_not_continuable` when the transcript cannot continue.

Fallback requests reuse the original user turn and its attachments exactly once.
Fresh plugin context for the fallback model is added separately, preserving the
user turn and the prompt prefix already sent to the primary model.

## <a id="automatic-cyber-policy-escalation"></a> 自动网络策略升级

A structured OpenAI cyber-policy refusal can trigger one **Access configuration retry**:
OpenClaw keeps the same model, provider, runtime, account, effort, and speed, and retries
with `access_programs: { cyber: "daybreak_blue" }`. This is not model failover and does
not require a different model or a nonempty model fallback list. An exact model pin
therefore remains in force.

The default `cyberFailover.mode: "auto"` applies only to a replay-safe refusal from the
current attempt. Generic refusal text, other policy categories, cancellation, and
attempts with committed side effects do not qualify. The selected account must advertise
Blue for this model and runtime on its current route; an unknown or missing grant does
not authorize a request. A turn already using Blue or Red is never retried or downgraded.
Model names and retiring aliases are not evidence of entitlement.

The embedded Responses transport recognizes structured cyber refusals from HTTP error
bodies, streamed `error` events, and `response.failed` events. Native Codex uses its
[plugin-owned retry](/plugins/codex-harness/runtime-behavior#automatic-daybreak-escalation)
and validates the same account's native capabilities before `turn/start`.

The retry is turn-local and does not save a new session model or Access setting. If it
fails without committing work, the original refusal is preserved. If the retry commits
work or is cancelled, its own result and receipts are retained. Recorded terminal stops
and unclassified errors are not swallowed. An authorization denial temporarily suppresses
further Blue attempts for that session/model/account without cooling down ordinary
Standard requests.

To disable automatic Access escalation:

```json5
{
  agents: {
    defaults: {
      embeddedAgent: {
        cyberFailover: {
          mode: "off", // "auto" is the default
          cooloffMs: 600000,
        },
      },
    },
  },
}
```

The retired `cyberFailover.model` setting is removed by `openclaw doctor --fix`,
which preserves `mode` and `cooloffMs`. Ordinary configured cross-model fallback remains
separate and unchanged. The Blue/Red model aliases retire on October 28, 2026; choose an
actual available model and let Access select the program rather than inventing an alias
successor.

## <a id="selection-source-policy"></a> 选择来源策略

选择来源决定是否允许回退链：

- **已配置默认值**: `agents.defaults.model.primary` 使用 `agents.defaults.model.fallbacks`。
- **本机代理primary**：`agents.entries.*.model` 是严格的，除非该代理的模型对象包含其自己的`fallbacks`。使用 `fallbacks: []` 使严格行为明确，或使用非空列表来选择该代理进入模型后备。
- **ACP 代理主**：对于 `runtime.type: "acp"`，代理主选择其外部harness模型。原生 OpenClaw 调用继承 `agents.defaults.model` 的主要和备用；显式代理 `model.fallbacks` 替换本机回退列表，包括 `[]` 以禁用它。显式的本机会话和子代理选择保留其正常的优先级和严格性。这不会为仅运行所选模型的命令（例如 `/btw`）添加后备。
- **Runtime fallback**: the next turn normally starts from the selected primary again. Eligible rate-limit fallbacks temporarily stay first through session stickiness without changing that selection. OpenClaw still recognizes `modelOverrideSource: "auto"` entries stored by v2026.4.26 through v2026.6.0. It checks their configured origin every 5 minutes, and clears them once the origin recovers. Automatic clearing shipped in v2026.6.1. `/new`, `/reset`, and `sessions.reset` also clear those entries.
- **Configured or inherited child selection**: a child can store an automatic selection whose provider/model match its own recorded origin. Ordinary replies preserve that selection; it is not legacy fallback residue.
- **User session override**: deliberately selecting a different model with `/model`, the model picker, `session_status(model=...)`, or `sessions.patch` creates a strict selection. If it fails before producing a reply, OpenClaw reports the failure instead of answering from an unrelated fallback. Selecting the agent's configured primary keeps its configured fallback chain. Explicit empty fallback lists and model-selection locks still disable fallback.
- **显式配置的默认值**：通过相同的表面选择**Default**写入`modelOverrideSource: "default"`而不存储provider/model覆盖。这可以防止子会话继承父模型引脚，同时保留配置的默认值的正常回退策略。
- **Legacy session override**: session entries written before v2026.4.26 may have `modelOverride` without `modelOverrideSource`. OpenClaw treats those as user overrides so an explicit old selection is not silently converted into fallback behavior.
- **Cron 负载模型**：cron 作业 `payload.model` / `--model` 是主要作业，而不是用户会话覆盖。除非作业提供 `payload.fallbacks`，否则它将使用配置的后备。 `payload.fallbacks: []` 使 cron 运行严格。

Creating a session with the agent's effective configured primary, including a
remembered new-session default, stores no provider/model override. A different
requested model remains an explicit selection.
Existing saved `user` overrides equal to the current configured primary also
keep the configured chain. They remain readable without a Doctor migration or
database rewrite. To clear an existing override explicitly, use `sessions.patch`
with `model: null`, rather than writing the displayed default back as a model.

代理只能使用 `model: { fallbacks: [...] }` 覆盖其后备链，并继续继承共享主链。设置 `fallbacks: []` 显式禁用回退，而不固定该主节点。在 **设置 → 代理 → 概述** 中，编辑后备芯片保留主继承。移除每个芯片会保存一个空链，而不是恢复共享的后备。

## <a id="auth-storage-(keys-%2B-oauth)"></a><a id="auth-storage-keys-+-oauth"></a> 认证存储（密钥 + OAuth）

OpenClaw 对 API 密钥和 OAuth 令牌都使用**认证配置文件**。

- 密钥和运行时认证路由状态存储在 `~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite` 中。
- 配置中的 `auth.profiles` / `auth.order` 仅用于**元数据和路由**（不包含密钥）。
- 旧版 `credentials/oauth.json`、`auth-profiles.json`、`auth-state.json` 和每个代理 `auth.json` 文件仅由 `openclaw doctor --fix` 导入。受影响代理的运行时执行将被阻止，直到迁移带有凭据的旧文件为止。它永远不会默默地导入或回退到它们。

更多详情：[OAuth](/concepts/oauth)

凭据类型：

- `type: "api_key"` → `{ provider, key }`
- `type: "oauth"` → `{ provider, access, refresh, expires, email? }`（某些提供商还适用 `projectId`/`enterpriseUrl`）
- `type: "token"` → 静态不记名式令牌，可选择过期。 OpenClaw 不刷新它（用于 `aws-sdk` 和其他凭证链身份验证模式）

## <a id="profile-ids"></a> 配置文件 ID

OAuth 登录会创建不同的配置文件，以便多个账户可以共存。

- 默认：`provider:default`（无可用电子邮件地址时）。
- 带电子邮件地址的 OAuth：`provider:<email>`（例如 `openai:user@example.com`）。

配置文件保存在每个 agent 的 `openclaw-agent.sqlite` 身份验证配置文件存储中。

## <a id="rotation-order"></a> 轮换顺序

当一个提供方有多个配置文件时，OpenClaw 会按如下顺序选择：

<Steps>
  <Step id="stored-order-override" title="存储订单覆盖">
    每个代理订单设置为 `openclaw models auth order set --provider <id> <profileIds...>`。
  </Step>
  <Step id="explicit-config" title="显式配置">
    `auth.order[provider]`（如果已设置）。
  </Step>
  <Step id="configured-profiles" title="配置的配置文件">
    按 provider 过滤后的 `auth.profiles`。
  </Step>
  <Step id="stored-profiles" title="存储的配置文件">
    每个 agent 的 SQLite 认证配置文件条目。
  </Step>
</Steps>

With multiple Codex subscriptions, **Settings → Models → Provider access → OpenAI** shows one bar per quota window. Each segment shows what is left on that account, not a share of a combined allowance. The Credits row shows each account’s reported balance separately: zero is a reported balance; a dash means no balance was reported. Select an account name for its plan and account actions, or a quota segment for its reset time. When the order is editable, drag a segment left or right (or focus it and use the arrow keys) to change the selected agent’s stored priority. This does not change a session’s explicitly selected account.

如果没有配置显式顺序，OpenClaw 会使用轮询顺序：

- **主键：** 配置文件类型（**OAuth，然后是静态 token，最后是 API key**）。
- **OAuth 的次键：** 当前可用访问令牌的配置文件优先于访问令牌已过期的配置文件。已过期的 OAuth 配置文件仍保留资格， 这样当没有可用的同类配置文件时，运行时可以刷新它们。
- **下一个键：** `usageStats.lastUsed`（最旧的第一个，在每个 type/state 层内）。
- **Cooldown/disabled型材**移至最后，按最快到期时间订购。

### <a id="session-stickiness-(cache-friendly)"></a><a id="session-stickiness-cache-friendly"></a> 会话粘性（缓存友好）

清除或轮换身份验证 pin 仅影响所选代理的会话，包括自定义会话存储以及保留的 `global` 和 `unknown` 会话密钥。

OpenClaw **会为每个会话固定自动选择的认证配置文件**，以保持提供方缓存处于预热状态。它**不会在每次请求时轮换**。自动固定的配置文件可能会在以下情况下轮换或清除：

- 会话已重置 （`/new` / `/reset`）
- 配置文件位于cooldown/disabled

上下文压缩不会更改所选的身份验证配置文件。在压实过程中保持健康的形象；身份验证失败和不可用的配置文件仍使用正常的后备顺序。

通过 `/model …@<profileId> -s` 手动选择设置 **用户覆盖**。有效的用户 pin 可以在 `/new`、`/reset`、会话翻转、压缩和冷却窗口中保留。当符合条件时，它仍然是第一选择。当该确切的配置文件处于冷却或禁用状态时，OpenClaw 会尝试下一个符合条件的同一提供商配置文件，而不替换存储的 pin。显式删除已保存的凭据会清除其受影响的代理模型和对话帐户选择，同时保留选定的模型。其他帐户（包括另一个代理拥有的独立凭证）保留其选择。暂时丢失或过期的凭证不会清除用户 PIN；刷新可以恢复访问。如果较旧的配置仍命名已删除的帐户，请在模型中选择一个可用帐户。当所选提供商更改时，OpenClaw 还会清除不兼容的 pin，或者当用户选择另一个帐户时替换它。 `/model default -s` 清除模型覆盖，同时保留兼容的验证引脚并清除不兼容的验证引脚。

<Note>
Auto-pinned and user-pinned auth profiles are both retry preferences. OpenClaw tries the selected profile first while it is eligible. It may then rotate to another same-provider profile on auth failures, rate limits, billing limits, or timeouts. A user pin stays persisted during that temporary rotation. New runs prefer it again after its cooldown expires, without changing the selected model or runtime. This auth rotation does not loosen model selection: a different explicit user provider/model selection remains strict and reports failure after its same-provider auth profiles are exhausted.
</Note>

### <a id="openai-codex-subscription-plus-api-key-backup"></a> OpenAI Codex订阅加API-密钥备份

对于 OpenAI 代理模型，身份验证和运行时是分开的。 `openai/gpt-*` 保留在 Codex harness上，而身份验证可以在 Codex 订阅配置文件和 OpenAI API-key 备份之间轮换。

对于面向用户的顺序，使用 `auth.order.openai`：

```json5
{
  auth: {
    order: {
      openai: ["openai:user@example.com", "openai:api-key-backup"],
    },
  },
}
```

Use `openai:*` for both ChatGPT/Codex OAuth profiles and OpenAI API-key profiles. When the subscription hits a Codex usage limit, OpenClaw records the exact reset time when Codex provides one. It tries the next ordered auth profile, and keeps the run inside the Codex harness. Once the reset time passes, the subscription profile is eligible again and the next automatic selection can return to it. Purchased credits on the same ChatGPT account and user cover exhausted included usage. Separate quota limits and spending caps still apply.

使用用户固定的配置文件使 account/key 成为该会话的持久第一偏好。如果变得不可用，OpenClaw 会暂时轮换剩余的符合条件的 `auth.order.openai` 配置文件，并在恢复后返回到固定配置文件。

## <a id="cooldowns"></a> 冷却

When a profile fails due to auth or rate-limit errors, OpenClaw moves to the next profile. Auth failures put the profile in cooldown. A timeout that looks like rate limiting counts as a rate-limit failure.

OpenClaw does not invent rate-limit cooldowns. A rate-limited profile enters cooldown only when the provider says how long to wait, and the cooldown lasts exactly that long. Provider timing comes from `retry-after-ms`, `Retry-After` (seconds or an HTTP date), retry text such as OpenAI's `Please try again in 6s` or Gemini's `Please retry in 32s`, or Google `RetryInfo.retryDelay`, read from the full error body. When the provider sends no explicit retry instruction, the reset time of an exhausted bucket applies instead: OpenAI `x-ratelimit-reset-*` or Anthropic `anthropic-ratelimit-*-reset`. Without any provider timing, the profile stays available for the next turn; the current turn still rotates to another profile or model. Repeated or concurrent rate limits never lengthen a cooldown. A later provider deadline extends it, and an earlier one cannot shorten it. Provider-reported usage-window resets, such as Codex subscription limits, remain separate blocks. Rate-limit cooldowns left by older releases' local backoff are released on upgrade.

Same-model rate-limit retries also record the failed profile before waiting, using the same provider timing. Later runs see that cooldown through normal profile selection and status. A quota probe that finds capacity available adds no delay of its own. Model-scoped cooldowns still allow other models on the same profile. After a rate limit, an automatic session fallback returns to an earlier profile in an explicit `auth.order` as soon as that profile is usable again; a successful request clears its rate-limit record.

After bounded recovery, a model-silent or request timeout records profile cooldown only when an authorized replacement profile is selected or a model fallback is configured; otherwise the profile stays available for the next turn.

A provider plugin can declare `managesOwnAvailability: true` in `openclaw.plugin.json` when its upstream gateway owns capacity recovery. This applies to the plugin's declared providers and skips only rate-limit and overload cooldowns (`rate_limit` and `overloaded`). ClawRouter, OpenRouter, and Kilo Gateway use this declaration. Billing, authentication, permanent credential failures, and provider-reported subscription blocks remain enforced. Routing and auth status use the same policy, including before the provider runtime loads. A rate-limit or overload window stored before the declaration is ignored, and a later failure of another kind starts its own window. Its failure count restarts too, unless another active restriction, such as a billing disable or subscription block, keeps the count. There is no user configuration setting.

CLI- 支持的运行时仅在恢复、分叉和新会话恢复尝试完成后才解决配置文件运行状况。终端凭证故障会在模型回退之前冷却确切选定的配置文件。成功的运行会清除陈旧的故障状态。没有选定配置文件的转录本、格式、上下文、预提供程序超时和环境 CLI 故障不会更改共享配置文件的运行状况。

A successful authenticated ChatGPT quota check replaces the saved subscription reset with the provider's current reset, including an earlier one. The profile stays blocked until that reset; an unavailable or invalid quota response leaves the saved block intact. A delayed WHAM failure check cannot reinstate an exhaustion block after a newer successful request with the same credential.

<AccordionGroup>
  <Accordion id="what-lands-in-the-rate-limit-timeout-bucket" title="什么落在速率限制/超时桶中">
    That rate-limit bucket is broader than plain `429`: it also includes provider messages such as `Too many concurrent requests`, `ThrottlingException`, `concurrency limit reached`, `workers_ai ... quota limit exceeded`, `throttled`, `resource exhausted`, and periodic usage-window limits such as `weekly limit reached`, `monthly limit exhausted`, or Claude Code's `You've hit your session limit · resets 3pm`.

    Format/invalid-request 错误通常是终端错误，因为重试相同的有效负载会以同样的方式失败，因此 OpenClaw 会显示它们而不是旋转身份验证配置文件。已知的重试修复路径可以显式选择加入：例如，云代码辅助工具调用 ID 验证失败将通过 `allowFormatRetry` 策略进行清理并重试一次。

    HTTP 400/422 responses with no body or only a whole-body redaction placeholder stay unclassified because they contain no surviving evidence of a format failure.

    OpenAI-兼容**提供商完成** stop/finish原因，例如`Unhandled stop reason: error`、`stop reason: error`、`reason: error`和`Provider finish_reason: error`被分类为**`server_error`**（HTTP-类似状态500），不超时。对于模型或身份验证配置文件轮换，它们仍然具有故障转移价值，但诊断会保留提供程序完成原因文本，而不是将用户副本重写为“LLM 请求超时”。运输型完成原因（例如 `Provider finish_reason: abort`、`network_error` 和 `malformed_response`）保留在 timeout/failover 存储桶中（状态 408）。

    HTTP 状态映射使用 **`server_error`** 来表示未分类的非定时 `5xx` 故障，包括 `502` 和 `503`。 HTTP `529` 保留 **`overloaded`**。计时状态保留**`timeout`**：请求超时`408`，网关超时`504`，`522`和`524`，以及nginx客户端中止`499`。更具体的提供者错误和上下文分类保持其现有的优先级。

    纯文本提供程序信封（例如 `Google Generative AI API error (503): ...`）使用相同的状态映射，因此配置的回退仍然会前进，而无需单独的数字状态。显式数字状态字段优先；包含数字的不相关文本不提供 HTTP 状态。

    当源与已知的瞬态模式匹配时，通用服务器文本也可以落在该超时桶中。例如，裸模型运行时流包装器消息 `An unknown error occurred` 被视为对于每个提供程序都具有故障转移价值。当提供者流以 `stopReason: "aborted"` 或 `stopReason: "error"` 结尾而没有具体细节时，共享模型运行时会发出它。具有瞬时服务器文本的 JSON `api_error` 有效负载（例如 `internal server error`、`unknown error, 520`、`upstream error` 或 `backend error`）也被视为值得故障转移的超时。

    仅当提供者上下文实际上是 OpenRouter 时，OpenRouter- 特定通用上游文本（例如裸 `Provider returned error`）才会被视为超时。通用内部后备文本（例如 `LLM request failed with an unknown error.`）保持保守，不会自行触发故障转移。

  </Accordion>
  <Accordion id="sdk-retry-after-caps" title="SDK 上限后重试">
    否则，某些提供商 SDK 可能会在将控制权返回到 OpenClaw 之前休眠较长的 `Retry-After` 窗口。对于基于不锈钢的 SDK（例如 Anthropic 和 OpenAI），OpenClaw 默认情况下会限制 SDK-internal `retry-after-ms` 和 `retry-after` 等待 60 秒。它会立即显示更长的可重试响应，因此该故障转移路径可以运行。使用 `OPENCLAW_SDK_RETRY_MAX_WAIT_SECONDS` 调整或禁用上限。请参阅 [ 重试行为 ](/concepts/retry)。
  </Accordion>
  <Accordion id="model-scoped-cooldowns" title="模型范围内的冷却时间">
    速率限制冷却也可以按模型范围生效：

    - 当失败模型 ID 已知时，OpenClaw 记录速率限制失败的 `cooldownModel`。
    - 当冷却范围限定在不同模型上时，同一提供方上的兄弟模型仍可尝试。
    - Billing/disabled 窗户仍然遮挡模型的整个轮廓。

  </Accordion>
</AccordionGroup>

Other cooldowns, apart from rate limits, billing and permanent auth failures, scale with the profile's recent error count:

- 第一次故障：30秒
- 第二次故障：1分钟
- 3rd+ 故障：5 分钟（上限）

一旦配置文件的内置失败窗口结束，计数器就会重置。

状态存储在每个代理的 SQLite 认证状态中的 `usageStats` 下：

```json
{
  "usageStats": {
    "provider:profile": {
      "lastUsed": 1736160000000,
      "cooldownUntil": 1736160600000,
      "errorCount": 2
    }
  }
}
```

### Rate-limit fallback stickiness

Switching models mid-session discards the provider prompt cache, so bouncing between the selected model and its fallback on every turn re-sends the whole prompt uncached each time. After a normal agent turn falls back because the selected model hit a rate limit, that session's next turns try the successful fallback first. Each successful use extends a 10-minute idle window, up to a 30-minute cap from the first fallback; after that, turns start from the selected model again. The selected model stays next in the chain, so a failing fallback still reaches it within the same turn.

This preference is per session and in memory. Restarting, a fallback failure, changing the selected model, or removing the fallback from the allowed chain clears it. It never applies to strict selections with no fallbacks, turns whose model a `before_model_resolve` hook rerouted, or other sessions, and it adds no auth-profile cooldown. Compaction and other internal model calls keep turn-local fallback. Sticky turns are still fallback turns: `/status` shows the active fallback, and completion reports on them follow the fallback delegation rule above.

## <a id="auth-failure-skip-cache"></a> 认证失败跳过缓存

默认情况下，每个新回合都会保留现有的后备重试行为。 OpenClaw 再次重试每个配置的后备候选。这包括最近因 `auth` 或 `auth_permanent` 失败的非主要候选人。

可通过以下方式启用跳过重复认证失败：

```bash
OPENCLAW_FALLBACK_SKIP_TTL_MS=60000
```

启用后，OpenClaw 会在某个非主回退候选项发生认证类失败后，记录一个会话范围内、存储于内存中的跳过标记。该键包含会话、提供商、模型以及所选的自动或显式配置文件 ID。切换配置文件不会继承其他配置文件的失败标记。主候选项永远不会被跳过，因此显式选择模型时仍会显示实际的认证错误。缓存仅限当前进程，Gateway 重启后会清除。

该值是以毫秒为单位的 TTL。`0` 或未设置会禁用该缓存。正值会被限制在 1 秒到 10 分钟之间。

## <a id="billing-disables"></a> 计费禁用

Billing/credit 故障（例如“信用不足”/“信用余额太低”）被视为值得进行故障转移。 OpenClaw 最初将凭证标记为 **disabled** 十分钟，然后轮换到下一个符合条件的 profile/provider.

When a provider says a request requires more credits or fewer `max_tokens`, the
reply preserves the option to reduce the maximum output tokens. This means the
requested budget exceeds the available credit or spending allowance, not
necessarily that the account has no credit. Explicit key spending limits receive
key-limit guidance; other billing failures retain balance and usage-limit guidance.
These messages do not reduce token limits or add retries automatically.

配置的内联 API 键无法在活动禁用窗口期间重试。窗口期满后，他们将再次获得资格。另一个计费失败会启动一个新的十分钟窗口。存储的身份验证配置文件还可以在禁用窗口期间通过有限的主要提供商检查来恢复。充电本身并不会清除持久状态，升级会在现有截止日期留下一个已经活动的窗口。

<Note>
并非每个帐单形状的响应都是 `402`，也不是每个 HTTP `402` 都会到达这里。即使提供商返回 `401` 或 `403`，OpenClaw 也会在计费存储桶中保留显式计费文本。特定于提供商的匹配器的范围仅限于拥有它们的提供商，例如 OpenRouter `403 Key limit exceeded`。

同时，当消息看起来可重试时，临时 `402` 使用窗口和 organization/workspace 支出限制错误将被分类为 `rate_limit`（例如 `weekly usage limit exhausted`、`daily limit reached, resets tomorrow` 或 `organization spending limit exceeded`）。它们停留在短 cooldown/failover 路径上，而不是长计费禁用路径上。
</Note>

高可信度永久身份验证失败（revoked/deactivated 密钥、停用的工作区）使用相同的十分钟初始禁用窗口，因为某些提供商在事件期间会短暂显示看似身份验证的有效负载。

状态存储在每个 agent 的 SQLite auth state 中：

```json
{
  "usageStats": {
    "provider:profile": {
      "disabledUntil": 1736178000000,
      "disabledReason": "billing"
    }
  }
}
```

Overloaded and rate-limit errors allow one same-provider auth-profile rotation by default before advancing to the next configured model fallback. The active runtime first uses its eligible same-model recovery budget. Auth-profile rotation and model fallback still require evidence that replaying the original attempt is safe. One exception continues instead of replaying: when a rate limit the same model cannot wait out arrives after every tool in the attempt has settled, the next configured model fallback continues the turn from the recorded tool results without resending the request or rerunning tools.

Confirmed pre-execution tool rejections do not by themselves make an attempt
replay-unsafe. Non-replay-safe operations that started, or may have started,
still block replay. A completed Code Mode `exec` can qualify after file or skill
reads when every host call has a completed read receipt. A suspended cell, a
store write, or an action without that evidence still blocks fallback.

## <a id="model-fallback"></a> 模型回退

如果某个提供程序的所有配置文件均失败，则当失败与下列故障转移原因之一匹配时，OpenClaw 会移至 `agents.defaults.model.fallbacks` 中的下一个模型。这包括 HTTP 404 响应的 `model_not_found`。它不包括 404，其响应正文标识更具体的条件，例如上下文溢出、会话到期、计费、身份验证或请求格式。未公开足够详细信息的提供程序错误仍会在后备状态下精确标记。 `empty_response` 表示提供者未返回可用的消息或状态。 `no_error_details` 表示提供者显式返回 `Unknown error (no error details in response)`。 `unclassified` 表示 OpenClaw 保留了原始预览，但还没有分类器与之匹配。

诸如 `ModelNotReadyException` 之类的提供商繁忙信号落在过载桶中，并遵循与速率限制相同的一轮转后回退策略。

`agents.defaults.timeoutSeconds` 和特定于运行的模型超时适用于每个模型候选尝试。当尝试超时时，下一个配置的回退将收到其自己的完整预算，因此总运行时间可能会超过设置。进展不会更新尝试的预算。用户取消会停止整个回退链，并且独立的外部截止日期（例如 cron 调度程序的截止日期）仍然适用。请参阅 [ 代理超时](/concepts/agent-loop#timeouts)。

The failover controller owns OpenClaw's transient recovery budget. Rate limits normally receive up to **16 total attempts (15 retries) per consecutive outage** before auth-profile rotation or model fallback. Shared TPM exhaustion with a replay-safe model fallback uses the shorter two-retry, 15-second window described above. Backoff starts around one second, grows exponentially with jitter, and caps at 60 seconds for rate limits and 30 seconds for other transient failures. Provider timing sets the minimum wait; a longer provider floor is still honored, subject to `retry.provider.maxRetryDelayMs`. Other transient failures retain eight retries and a 90-second window for consecutive outages. A completed successful model response resets that window, the retry count, and backoff; partial output and tool activity alone do not. Existing per-attempt timeouts and any independent outer deadline remain authoritative. Once that budget or window is exhausted, recovery proceeds to eligible auth-profile rotation, configured model fallback, or a visible error. Continuations preserve the transcript instead of replaying the original user request. Recovery remains turn-local; an eligible rate-limit fallback winner can stay first through session stickiness.

The existing session setting `retry.provider.maxRetries` overrides OpenClaw's continuation retry count for the embedded runtime and participating local Codex, Copilot, and Muse runs. `0` disables these retries, and rate limits remain capped at 16 total attempts (15 retries) per consecutive outage. An omitted setting preserves the harness's existing retry count or OpenClaw's default. Remote/container execution and harnesses without an admitted local settings scope keep their existing budgets. This is not an `openclaw.json` key; it does not change native request retries, delays, or timeouts. The embedded-only `retry.provider.maxRetryDelayMs` and `timeoutMs` settings keep their existing scope. Native harnesses may finish their own request retries before OpenClaw starts continuation recovery. The reply runner does not add another whole-turn replay loop, and a zero retry count still permits tool-free finalization of completed work. See [Retry policy](/concepts/retry) for settings precedence, pacing, and exclusions.

While waiting, the Control UI shows one transient **Retrying… n/16** indicator for rate limits. Retried failures do not become persisted assistant messages. Terminal failure retains one error. History hides recovered empty or reasoning-only errors without rewriting stored transcripts.

可见的失败消息保留提供者的 HTTP 状态，与重试分类无关。提供者 HTTP 500 在最终回复中仍然是服务器错误，恢复将其分类为 `server_error`，而不是将其与超时型故障分组。原始提供商响应详细信息不包含在该回复中。

网关转录验证失败是本地格式错误。它们不会轮换或冷却健康的凭据，并且助理错误和抛出的运行故障都会通过恢复指导来识别被拒绝的会话记录条目。真正的提供者会话到期会保留其现有的凭证运行状况行为。

提供程序过载和 HTTP 5xx 故障使用瞬态恢复指导。仅表明模型“不可用”的消息并不表明该模型已停用或您的配置需要更改。配置指南需要缺失模型响应或明确的 account/model 限制。即使在 Codex 停止重试转弯后，Codex 转弯错误仍会保留其过载和 HTTP- 状态信息。

When a run starts from the configured default primary, a cron job primary, an agent primary with explicit fallbacks, or an auto-selected fallback override, OpenClaw can walk the matching configured fallback chain. Agent primaries without explicit fallbacks are strict. Explicit user selections of a different model are also strict: `/model ollama/qwen3.5:27b`, the model picker, `sessions.patch`, and one-off CLI provider/model overrides. Selecting the configured primary retains its configured chain. If that provider or model is unreachable, or fails before producing a reply, OpenClaw reports the failure instead of answering from an unrelated fallback.

### <a id="candidate-chain-rules"></a> 候选链规则

OpenClaw 会根据当前请求的 `provider/model` 以及已配置的回退构建候选列表。

<AccordionGroup>
  <Accordion id="rules" title="规则">
    - The requested model is first unless rate-limit session stickiness temporarily tries a fallback ahead of it.
    - 显式配置的回退会去重，但不会按模型允许列表过滤。它们被视为明确的操作员意图。
    - 如果当前运行已经在同一提供商家族中的某个已配置回退上，OpenClaw 会继续使用完整的已配置链。
    - 当未提供显式回退覆盖时，即使请求的模型使用的是不同提供商，已配置的回退也会在已配置主项之前尝试。
    - 当没有向回退运行器提供显式回退覆盖时，配置的主要会附加在末尾。一旦早期候选者耗尽，该链就可以恢复正常默认状态。
    - 当调用方提供 `fallbacksOverride` 时，运行器会精确使用请求的模型加上该覆盖列表。空列表会禁用模型回退，并阻止将已配置主项作为隐藏重试目标追加。
    - Plugins 可以从 `before_model_resolve` 返回 `fallbacksOverride` 以选择运行范围的链，包括 `[]` 在所选模型上失败，而不是尝试配置的后备。请参见 [ 本地模型路由 ](/plugins/hooks/prompt-and-session#restrict-a-run-to-local-models)。
    - 上下文溢出恢复耗尽后，优先考虑具有已知足够上下文的剩余候选者，保留每个组内的配置顺序。适用有效的 `contextTokens` 上限。如果提供商不提供令牌计数，则首选较大的已知窗口；元数据是一个提示，每个候选者仍然执行自己的上下文检查。未知或较小窗口的候选人之后仍然有资格。

  </Accordion>
</AccordionGroup>

### <a id="which-errors-advance-fallback"></a> 哪些错误会推进回退

<Tabs>
  <Tab id="continues-on" title="继续">
    - 认证失败
    - 速率限制和冷却耗尽
    - overloaded/provider-busy 错误
    - 超时形态的故障转移错误
    - 计费禁用
    - `model_not_found`，包括符合条件的 HTTP 404 响应
    - 在活动模型压缩和超大工具结果恢复后模型上下文溢出无法使请求适合，包括压缩无法收缩的单个消息。回合必须仍然安全才能重玩。现有模型锁、显式空回退覆盖和操作员限制继续适用
    - `LiveSessionModelSwitchError` 表示过时的当前或早期候选者。后来配置的目标直接重定向，而链外的目标返回到有界会话模型重试所有者
    - a 提供程序请求大小上限达到回退边界，当传输拥有的插件harness绕过嵌入式恢复时会发生这种情况。上限属于拒绝提供者的配额，而不是任何模型的上下文窗口，因此不同配置的候选者仍可能接受该请求
    - 当仍有剩余候选项时，其他无法识别的错误

  </Tab>
  <Tab id="does-not-continue-on" title="不再继续">
    - 不是 timeout/failover-shaped 的显式中止
    - an 在有界同模型恢复后以正常 `stop` 结尾的不完整嵌入回复，除非该工具明确将结果分类为回退故障。如果主机需要答案，则 OpenClaw 会显示未完成转弯错误；可选的内部转弯可以安静地完成。重放安全并不能确定不同的模型会回答
    - 提交工具效果或交付无法安全重播的回复后上下文溢出
    - a 嵌入式运行中的提供程序请求大小上限（例如 Groq 的 `413 ... on tokens per minute (TPM): Limit 8000, Requested 8098`），它仍然是终端而不是压缩
    - 非超时/非故障转移形态的显式中止
    - 最终提供商拒绝。符合条件的 Anthropic 直接 API-key 请求会在提供者请求中处理拒绝回退（请参阅 [Anthropic](/providers/anthropic#safety-refusal-fallback-claude-opus-5-and-fable-5)）

  </Tab>
</Tabs>

成功的上下文溢出回退会在回退诊断中记录应答模型和溢出原因，并发出可见警告。如果没有候选人成功，则保留原始溢出指导。

最终提供者拒绝会结束当前回合。 OpenClaw 将其浮出水面，无需自动恢复转弯、压实重试或切换到不相关的模型。除了错位预防措施外，排队的或稍后的用户消息仍然会开始自己的轮次。

### <a id="misalignment-precautions"></a> 不对中注意事项

OpenAI `misalignment_policy_violation` 停止受影响对话中的进一步工作。这意味着代理对任务的解释需要审查；它并不能确定用户违反了政策。 OpenClaw 保留可用的提供者发现并保留排队的消息，而不是重试对话。已经接受的结果仍然可以完成记录。

即使没有较新的拒绝诊断，保留策略代码的较早保存的错误也会显示安全预防措施。显示历史错误并不构成审查结果或授权继续。

在 Control UI 中，选择 **审核结果**。当受支持的 Codex 或 ChatGPT 响应运行时提供延续时，对话框会在提供 **确认结果和继续** 之前显示其确切消息。确认仅适用于显示的会话和结果。它保留运行时、模型、沙箱和审批设置；更改后的审核需要做出另一项决定。只有在提供者接受继续后，预防措施才会清除。先前排队的消息仍保留以供单独查看和重试。

当下一个用户轮流时，Continue 会恰好发送一次已确认的消息。运行时上下文保持独立，现有的转录消息保持不变。

普通 API-key 响应和隐身对话不提供延续。缺失或不完整的调查结果也不能授权一项。停止的对话不会撤消已经完成的操作。请参阅 [OpenAI 的不对中监控指南](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring)。

<a id="cooldown-skip-vs-probe-behavior" />

### <a id="cooldown-skip-vs-check-behavior"></a> 冷却跳过与检查行为

当某个提供方的所有认证配置文件都已经处于冷却中时，OpenClaw 不会自动永远跳过该提供方。它会按每个候选项做决策：

<AccordionGroup>
  <Accordion id="per-candidate-decisions" title="每个候选人的决定">
    - 持久性认证失败会立即跳过整个提供商。
    - Billing 通常会禁用跳过，但仍然可以在节流阀上检查主要候选者，因此无需重新启动即可恢复。
    - 主要候选者可以在冷却时间到期时通过每个提供商的限制进行检查。
    - 即使处于冷却中，只要失败看起来是瞬时性的（`rate_limit`、`overloaded` 或未知），仍可尝试同提供商的回退兄弟项。这在速率限制是模型范围、而兄弟模型可能仍可立即恢复时尤其相关。
    - 瞬态冷却时间检查仅限于每个提供程序每次回退运行一次，因此单个提供程序不会停止跨提供程序回退。

  </Accordion>
</AccordionGroup>

## <a id="session-overrides-and-live-model-switching"></a> 会话覆盖与实时模型切换

会话模型的更改是共享状态。活动运行程序、`/model` 命令、compaction/session 更新和实时会话协调同一会话条目的所有读取或写入部分。回退执行不会写入模型选择字段，因此在重试时无法替换较新的手动选择。

实时模型切换遵循以下规则：

- 只有用户显式驱动的模型变更才会标记待处理的实时切换。其中包括 `/model`、`session_status(model=...)` 和 `sessions.patch`。
- 由系统驱动的模型变更，例如回退轮换、心跳覆盖或压缩，绝不会自行标记待处理的实时切换。
- 用户驱动的模型覆盖被视为后备策略的精确选择。因此，无法访问的所选提供商会显示为故障，而不是被 `agents.defaults.model.fallbacks` 掩盖。
- Runtime fallback candidates do not change the selected model. The next turn starts from the current selection unless rate-limit session stickiness temporarily tries a fallback first. A manual selection that arrived during the previous run takes precedence.
- 仍然支持先前存储的自动回退覆盖：OpenClaw 定期检查其配置的来源，并在恢复时清除覆盖。 `/new`、`/reset` 和 `sessions.reset` 立即清除自动源覆盖。
- 在组和频道对话之外，用户回复会在每次状态更改时宣布回退转换和回退清除恢复。使用相同的 selected/active 对重复转动不会重复通知。组和频道对话保留相同的后备状态和生命周期事件，而不发布它。
- `/status` 会显示所选模型，以及在回退状态不同时，显示活动的回退模型和原因。
- 实时会话协调优先使用持久化的会话覆盖，而不是过时的运行时模型字段。
- 如果实时切换错误指向活动后备链中较晚的候选模型，则 OpenClaw 会直接跳转到该选定模型。它不会首先遍历不相关的候选者。
- A 实时开关可以选择主动回退链之外的模型。 OpenClaw 然后将原始切换返回给代理、回复或独立 cron 重试所有者。所选模型可以完成同一回合。

活动运行会直接携带其选定的候选。实时协调仅在存在显式待处理的用户切换时才改变该候选，因此不需要临时回退覆盖或回滚。

当记录的回退通知属于不同的选定模型时，状态和会话列表会跳过其可选的记录查找。该过时通知路径不再显示仅记录错误或启动投影协调。匹配通知使用只读转录本查找，既不创建存储也不启动投影协调。如果可选存储或投影不可用，则查找将忽略转录本派生的详细信息。意外的读取错误仍然会传播。

## <a id="user-visible-fallback-notices"></a> 面向用户的回退通知

在组和频道对话之外，当会话移至自动选择的回退时，OpenClaw 在同一回复表面中发送状态通知：

```text
↪️ Model Fallback: <fallback> (selected <primary>; <reason>)
```

当稍后的检查成功并且会话返回到选定的主数据库时，OpenClaw 发送：

```text
↪️ Model Fallback cleared: <primary> (was <fallback>)
```

这些通知是操作消息，而不是辅助内容。它们在组和频道对话之外传递一次状态变化，包括可行时的仅副作用转向，但重复的转向本地回退转换不会重复它们。组和频道对话会抑制可见通知，同时保留相同的后备状态和生命周期事件。传递绕过正常的源回复抑制，不消耗线程通道的第一个辅助回复时隙，并且被排除在文本到语音转换之外。

当连续轮次使用相同的 selected/active 对时，持久通知状态可防止重复通知，而模型选择本身保持不变。

When a fallback or recovery transcript event was recorded for the active model, the Control UI uses its divider instead of an additional assistant status message. When unavailable profiles skip the selected model before runtime admission, a successful fallback records the transition after it obtains the same admitted writer authority. If no matching event can be persisted, the ordinary status notice is not suppressed. Channel and native-client status delivery remains unchanged. The Control UI records attempted fallback switches using the same presentation as compaction events. It shows the previous model, the fallback being tried, and the reason for the switch while that candidate is still working. The event remains in history after reload and does not claim the fallback succeeded. When a later turn successfully returns to the selected model, a matching **Returned to selected model** divider records the fallback and selected model. Starting a new attempt or failing on the selected model does not record a successful return.

在恢复过程中，Control UI 使用 **Retrying…**（运行时报告重试截止时间时的倒计时）或 **Trying 后备模型…** 更新工作爪。个别失败的尝试不会成为警告消息，包括在历史记录重新加载之后。当运行恢复时，状态恢复正常并显示成功答案，而不会出现失败通知。隐藏的内部继续提示不会启动新用户轮次进行恢复匹配。

如果在其可用的恢复尝试后运行最终失败，Control UI 将显示一个终端故障通知，而不是每次尝试一个警告。部分输出和媒体仍然可见，原始记录保留尝试诊断以进行故障排除。最近一次失败的运行提供了 **Try Again** 来发送继续操作，在重试操作之前检查已完成的工作，并且 **Change model** 打开现有模型选择器。这两个操作都不会默默地重播原始提示或清除未发送的草稿。

## <a id="observability-and-failure-summaries"></a> 可观测性与失败摘要

每个承认的重试或回退请求都会获得其自己的启动相关诊断恢复限额。早期失败的尝试仍保留在累积无进展证据中，但该证据无法在其记录的配额到期之前取消新的请求。用户取消、重试限制和总体运行预算仍然适用。

`runWithModelFallback(...)` 会记录每次尝试的详细信息，这些信息会显示在日志和面向用户的冷却提示中：

- provider/model 尝试
- 原因（`rate_limit`、`overloaded`、`billing`、`auth`、`model_not_found` 以及类似的回退原因）
- 可选status/code
- 人类可读的错误摘要

当候选者失败、被跳过或稍后回退成功时，结构化 `model_fallback_decision` 日志还包含平面 `fallbackStep*` 字段。这些字段使尝试的转换变得明确：`fallbackStepFromModel`、`fallbackStepToModel`、`fallbackStepFromFailureReason`、`fallbackStepFromFailureDetail` 和 `fallbackStepFinalOutcome`。即使终端回退也失败，日志和诊断导出器也可以重建主要故障。

对于缺失模型后备，请查找 `reason` 或 `fallbackStepFromFailureReason` 为 `model_not_found` 的 `model_fallback_decision` 事件。

穷举摘要保留结构化尝试记录。后备运行程序可以返回分类的耗尽结果或抛出 `FailoverError`。外部回复运行器可以使用这些详细信息来构建更具体的消息，例如“所有模型都暂时受到速率限制”。它可以包括已知的最快冷却时间。

此冷却摘要会感知模型：

- 对于尝试的 provider/model 链，将忽略不相关的模型范围的速率限制
- 如果剩余阻止因素是匹配的模型范围速率限制，OpenClaw 会报告仍在阻止该模型的最后一个匹配到期时间。

When chat skips its only model, it shows a provider reset date if the stored
provider deadline matches the cooldown for that account and model. Older
cooldowns without a recorded provider deadline still enforce their saved wait.

## <a id="related-config"></a> 相关配置

有关以下内容，请参见[网关配置](/gateway/configuration)：

- `auth.profiles` / `auth.order`
- `agents.defaults.model.primary` / `agents.defaults.model.fallbacks`
- `agents.defaults.imageModel` 路由
- [`openclaw models`](/cli/models) — 检查已解决的默认值和回退

有关更广泛的模型选择和回退概览，请参见[模型](/concepts/models)。

请参阅 [ 模型提供商](/concepts/model-providers) 了解提供商设置、凭证和每个提供商的模型目录。
