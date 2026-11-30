---
summary: "选择 OpenAI 模型参考，包括 GPT-6.1 Sol、GPT-6 Astra、Sol、Luna 和 GPT-5.6 层"
read_when:
  - "您正在选择要运行的 OpenAI 模型参考"
  - "您想要选择 GPT-6.1 Sol、GPT-6 Sol 或 Luna"
  - "您需要 Astra 异步工具、中途转向或缓存推理更改"
  - "您的帐户未公开 GPT-5.6 层"
title: "OpenAI模型"
sidebarTitle: "模型"
---

## GPT-6.2 Astra and Sol

Select `openai/gpt-6.2-astra` or `openai/gpt-6.2-sol` explicitly. Both support
OpenAI Platform API keys and eligible paid ChatGPT/Codex subscriptions (Plus,
Pro, Enterprise, and Edu); the selected account catalog decides availability.
Adding support does not change an existing model, auth order, or default.

Both accept text and images, with a 1,050,000-token physical context window,
922,000 maximum input tokens, and 128,000 maximum output tokens. OpenClaw keeps
the conservative 272,000-token default budget; opt into longer context as
described in [setup](/providers/openai/setup#context-window-defaults-and-long-context-opt-in).
Account-reported subscription budgets remain authoritative.

Reasoning cannot be disabled. Use `low`, `medium` (the starting default),
`high`, `xhigh`, or `max`; `minimal` maps to `low`. Tool-bearing turns require
the Responses API, including when an official Chat Completions adapter was
configured. Do not send temperature, top-p, or log-probability controls.
Standard, Fast, and Ultrafast use the existing speed controls; account and
workspace policy can restrict a tier. Ultrafast requires Pro 200 for Sol,
Pro 500 for both models, or eligible workspace access.

Standard API pricing per million tokens is $8 input / $0.40 cached input /
$40 output for Astra, and $2 / $0.10 / $10 for Sol. Thirty-minute cache writes
cost $10 and $2.50 respectively; 12-hour writes cost $20 and $5. Above 272,000
input tokens, input/cache rates double and output rates multiply by 1.5 for
the full request. Fast costs 2× Standard. Ultrafast costs 3× through February
28, 2027, then 6× beginning March 1, 2027 (Pacific time). Subscription usage
and API billing remain separate.

See the official [Astra reference](https://developers.openai.com/api/docs/models/gpt-6.2-astra),
[Sol reference](https://developers.openai.com/api/docs/models/gpt-6.2-sol), and
[migration guide](https://developers.openai.com/api/docs/guides/latest-model).

## <a id="quick-choice"></a> 快速选择

| 目标                                              | 用途                                                                | 笔记                                                               |
| ------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------- |
| ChatGPT/Codex 订阅，原生 Codex 运行时  | `openai/gpt-6-astra`                                               | 全新订阅设置；使用 Codex 身份验证登录。                  |
| 坐席轮次直接 API-key 计费            | `openai/gpt-6-astra` 加上订购的 API-key 身份验证配置文件          | 全新的 API-key 设置使用 Astra。                                     |
| GPT-6.2 Astra or Sol                              | `openai/gpt-6.2-astra` or `openai/gpt-6.2-sol`                     | Select explicitly with API-key or eligible subscription auth.       |
| GPT-6.1 Sol                                       | `openai/gpt-6.1-sol`                                               | Select explicitly; reasoning cannot be disabled.                    |
| GPT-6 索尔                                         | `openai/gpt-6-sol`                                                 | 明确选择；身份验证路由之间的帐户访问权限可能有所不同。   |
| 低成本 GPT-6 Luna                             | `openai/gpt-6-luna`                                                | 明确选择；检查帐户目录的可用性。      |
| 选择确切的 GPT-5.6 层级                      | `openai/gpt-5.6-sol`、`-terra` 或 `-luna`                         | 使用 `models list` 检查此账户可用的层级。        |
| 无法访问 GPT-5.6 的账户                    | `openai/gpt-5.5`                                                   | 明确的恢复选项；OpenClaw 不会静默降级。     |
| 直接API-key计费，显式OpenClaw运行时 | `openai/gpt-5.6` 加 provider/model `agentRuntime.id: "openclaw"` | 选择正常的 `openai` API-key 配置文件。                           |
| 最新 ChatGPT 即时模型别名                | `openai/chat-latest`                                               | 仅直接 API-key；移动别名，而不是稳定的默认值。          |
| 图像生成或编辑                       | `openai/gpt-image-2`                                               | 支持使用 `OPENAI_API_KEY` 或 Codex OAuth。                         |
| 透明背景图像                     | `openai/gpt-image-1.5`                                             | 将 `outputFormat` 设置为 `png` 或 `webp`，并将 `background=transparent`。 |

Codex 运行时上的隔离和实用完成使用与模型选择器相同的帐户路由。您的 ChatGPT 帐户列出的模型不需要 OpenAI API 密钥来完成这些操作。显式身份验证配置文件或实用程序模型覆盖仍然控制请求； OpenClaw 不会用其他帐户替换它。

### <a id="retired-subscription-model-references"></a> 退役订阅模型参考

GPT-5.4 和 GPT-5.4 Mini 已从 ChatGPT-account Codex 路线中退役。运行 `openclaw doctor --fix` 以将持久订阅引用替换为其记录的后继引用：分别为 `openai/gpt-5.6-terra` 和 `openai/gpt-5.6-luna`。这包括默认值、每个代理模型选择、自动化覆盖以及所选路由已知的解锁会话覆盖。平台API-key路由不受影响。当继任者不在代理的模型政策范围内时，或者当清除替代将保留相同的已退役模型和帐户时，Doctor 会保留固定的替代。 Doctor 还保留原始参考信息，并在其宣布的继任者退休或在所选帐户路线上明确不受支持时发出警告；未知的可用性和临时冷却时间不会阻止迁移。它报告所需的模型或策略更改，以及未解决或冲突的帐户路由。查看修复输出，重新启动网关，并重新启用在重复失败后禁用的任何自动化。

## <a id="models-your-api-key-lists"></a> 对您的 API 密钥列表进行建模

With an OpenAI API key, the model picker offers every chat model your account's
`/v1/models` lists that runs on the Responses API, including models newer than
your OpenClaw release. Models without a catalog row use conservative defaults:
text input, a 128k context window, and unknown cost. Models whose IDs name an
embedding, image, video, audio, realtime, speech, transcription, moderation, or
legacy completions family stay out of the default picker, as do live, cyber,
experiment, and alpha IDs, which often fail on Responses for the listing key.
`openclaw models list --provider openai` and `--all` list them, and a typed or
configured reference to one still runs; an account with access to a cyber model
such as `gpt-5.6-cyber` selects it that way. Models past their OpenAI shutdown
date are excluded, and search models are not listed because they run only on
Chat Completions.
GPT-3.5, GPT-4 (including GPT-4o and GPT-4.1), o1, o3, and o4 models stay hidden
from the list because their tool capabilities differ from the modern models.
You can still select one by its reference, for example as
`agents.defaults.model.primary` or a session model. OpenClaw automatically uses
its function-tool runtime instead of Codex's native custom tools; no manual
`agentRuntime.id` override is needed. GPT-5-family models keep the Codex runtime.
o1, o3-mini, GPT-3.5, GPT-4, GPT-4 Turbo, and GPT-4.1 nano also reject OpenAI's
hosted web search, which the OpenClaw runtime adds by default:
set `tools.web.search.provider` to a managed provider such as `brave`, or
`tools.web.search.enabled: false`, before using them (see
[Native OpenAI web search](/tools/web#native-openai-web-search)).

<a id="daybreak-blue-and-red" />

## Daybreak alias retirement

OpenAI retires `openai/gpt-daybreak-blue-latest` and
`openai/gpt-daybreak-red-latest` on **October 28, 2026**. Only the aliases
retire; the underlying models remain available to approved accounts. OpenClaw
marks the aliases deprecated and stops choosing Blue as an implicit cyber
failover target. Explicit alias references remain unchanged; this is not an
automatic switch to a different model.

Before the deadline:

1. Check your Daybreak settings and the specific model IDs available under your
   approved access. Do not infer a replacement from Blue/Red or another account's
   catalog. Listing a model is not proof of Daybreak entitlement.
2. Run `openclaw doctor --lint --only openai/daybreak-alias-retirement` to locate
   configured aliases, saved session overrides, and scheduled jobs. The scan is
   read-only and reports incomplete store reads. To migrate, supply an explicit
   model and Access choice with [Doctor's model replacement option](/cli/doctor/running#daybreak-alias-migration).
   Plain `doctor --fix` does not guess a successor or Access program. Locked
   sessions, unavailable pinned accounts, conflicting target Access settings,
   and disallowed successors are preserved for manual resolution. Rerun the
   lint check after repair to find remaining references.
3. For Responses API use, follow the
   [Daybreak guide](https://developers.openai.com/api/docs/guides/daybreak),
   including its account settings and request requirements. Preserve explicitly
   configured reasoning capabilities and service tiers for the specific model;
   the old aliases' capabilities are not a contract for every underlying model.
4. Select an explicit access program in the chat Access control, or use Codex's
   own Daybreak controls with an approved specific model. Selecting a model or
   access program does not grant account access.

When no explicit session Access choice is saved, automatic cyber recovery retries
a replay-safe cyber refusal once on the same model and account with authorized
Blue Access. An explicit choice, including Standard, is not escalated. It preserves the runtime, effort,
speed, and saved session settings; ordinary configured model fallback remains
separate. Run `openclaw doctor --fix` to remove the retired `cyberFailover.model`
field from `agents.defaults.embeddedAgent.cyberFailover` (OpenClaw runtime) or
`plugins.entries.codex.config.appServer.cyberFailover` (native Codex). Doctor
preserves `mode` and `cooloffMs`, including explicit `mode: "off"`. See
[model failover](/concepts/model-failover#automatic-cyber-policy-escalation)
and [Codex runtime behavior](/plugins/codex-harness/runtime-behavior#automatic-daybreak-escalation).

### Chat Access control

The chat and new-session model controls show a single **Daybreak** toggle when
the selected model and runtime advertise **Daybreak Blue** or **Daybreak Red**
for the account. Turning Daybreak off selects **Standard**. A model that requires Daybreak keeps the
toggle on and disables it once its program is selected. If a saved selection
needs a different Daybreak program, turn on Daybreak to apply the model's program
in the same chat. Switching models in the Control UI updates the saved choice
to the destination's advertised Daybreak program or clears it if the destination
advertises none. Before sending a turn, the Control UI also repairs a saved choice
when the catalog confirms it no longer applies. When discovery data is missing
and the model selection stays the same, the toggle is hidden and existing chat
and draft choices are preserved. Saved preferences remain scoped to the
authenticated user and agent.

An unset session choice follows the configured model/agent Access default. Without
a configured default, supported OpenAI routes use Standard, except that a model whose
advertised programs exclude Standard uses its one Daybreak program: cyber models
advertise only Daybreak Red, so they default to Red. An explicit session
choice overrides the default. An explicit empty model setting
`accessPrograms: {}` retains provider/native inheritance. A stale saved choice
can fail before submission. Follow the error's guidance for the selected model.

The session choice survives `/new` and session reset, and is inherited by a fork
unless replaced. Changes affect the next admitted turn, not an already-running
model call. A `sessions_spawn` child on the same agent and model keeps the
requester's saved Access; pass
[`cyberAccessProgram`](/tools/subagents/tool-reference#tool-parameters) to choose
a program for the child explicitly.

Daybreak applies only to OpenAI models. When a chat with a saved Blue or Red
choice runs a different provider, for example after a model change, a fallback,
or a Claude CLI turn, that turn uses Standard and the chat shows a one-time
notice. The saved choice is kept and applies again when the chat returns to an
OpenAI model. OpenAI models still fail visibly when their runtime or account
cannot use the selected program.

An operator admitted with `operator.admin` can use eligible programs when the role
omits `accessPrograms`. An explicit
`gateway.roles.definitions.<role>.accessPrograms.cyber` list is a ceiling for every
operator: `[]` permits Standard only, and Blue and Red are listed independently.
For restricted operators, omission also permits Standard only. The actual model
must separately be allowed by the role's model policy, and account access and
provider entitlement are still required. Configured and advertised defaults do not bypass
explicit ceilings or restricted-role grants. Server-side checks cover direct requests, creation,
execution, and retained or recovered authority after permissions change.

The OpenClaw runtime sends the program to its official Responses endpoint. Native
Codex uses its supported turn-scoped access-program parameter. This OpenClaw
integration supports explicit native programs with ChatGPT subscription and
Platform API-key authentication. The managed Codex runtime enables API-key access
programs by default; an explicitly disabled native feature remains authoritative.
Native Codex checks its authenticated `model/list` access-program metadata before
submitting a Daybreak turn. A stale saved selection fails visibly before submission.

Entitlement comes only from authenticated `available_access_programs.cyber`
metadata (or native Codex's `availableAccessPrograms.cyber`), scoped to the selected
account, model, route, and runtime. Model listing membership or subscription type
alone is not entitlement. For Platform API keys, OpenClaw reads explicit program
metadata from the same authenticated Codex model endpoint used by the official
Codex client. The public `/v1/models` response remains the model-availability
authority: a capability row cannot add an unlisted model. The same API key scopes
both reads to its organization and project. Configured API keys and environment
credentials use their own discovery result, never another saved account's grants;
custom endpoints and request-header overrides do not inherit these grants.

This discovery uses read-only requests, not billable Responses probes. Successful
Platform and ChatGPT HTTP observations are cached for up to 60 seconds by
credential and endpoint; explicit catalog refresh bypasses that cache. This HTTP
TTL does not periodically refresh an already published account catalog; its
normal refresh and credential-change lifecycle still applies. A replaced
credential, missing or empty program metadata, or a failed capability refresh
never reuses another account's grants. Unknown or unavailable programs stay
hidden, without removing ordinary model access. Provider-side access changes may
also have their own propagation delay. Native Codex owns its separate model-list
cache and account-change invalidation. Explicit model parameters remain available;
the provider enforces entitlement on every actual request.

### Responses access program and speed

For the OpenClaw runtime on an official OpenAI Platform or ChatGPT subscription
Responses endpoint, set the selected
model's `params.accessPrograms.cyber` to `standard`, `daybreak_blue`, or
`daybreak_red`. Omitting the setting defaults supported routes to Standard, or to
the model's one advertised Daybreak program when the account's metadata for that
model excludes Standard; use
`accessPrograms: {}` to retain OpenAI's model/account/project defaults. Neither `accessPrograms` nor `cyber` accepts
`null`. Native Codex also accepts this model setting on ChatGPT authentication,
with the session override taking precedence. This setting never grants access.
An explicit incompatible program or missing entitlement returns the provider
error; OpenClaw does not silently switch to standard safeguards.

Daybreak and speed are separate request settings. For example, an approved
account using the publicly documented GPT-6.1 Sol route can request:

```json5
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-6.1-sol": {
          agentRuntime: { id: "openclaw" },
          params: {
            accessPrograms: { cyber: "daybreak_blue" },
            serviceTier: "ultrafast", // "priority" for Fast
          },
        },
      },
    },
  },
}
```

GPT-6.1 Sol and GPT-6 Astra require **Daybreak Red approval** and project
access even though their request value is `daybreak_blue`; `daybreak_red` is not
the correct value for those models. Match the program to the selected model in
the [Daybreak guide](https://developers.openai.com/api/docs/guides/daybreak).
The model and account must independently support the requested
[Fast](https://developers.openai.com/api/docs/guides/fast-mode) or
[Ultrafast](https://developers.openai.com/api/docs/guides/ultrafast-mode) tier.
OpenClaw sends both settings without applying the retiring aliases' speed limits
to specific model IDs. Provider authorization and fulfillment remain server-owned.

Until retirement, explicitly selected aliases retain their existing Responses
metadata: Blue keeps reasoning enabled and supports Standard/Fast; Red also
supports reasoning off and uses Standard. Neither supports Ultrafast. Their
unknown cost estimates do not mean requests are free. These legacy rows stay
only to keep existing selections interpretable during migration, not to name a
replacement or grant access.

## <a id="gpt-6-astra"></a> GPT-6 阿斯特拉

选择具有 OpenAI API-key 配置文件的 `openai/gpt-6-astra` 或有权访问 Astra 的 ChatGPT/Codex 订阅。访问正在推出；成功的帐户目录仍然具有权威性，因此添加模型支持不会向尚未收到模型支持的帐户授予访问权限。如果 ChatGPT/Codex 目录发现不可用，脱机后备列表将忽略 Astra，直到帐户发现成功。

```bash
openclaw models set openai/gpt-6-astra
```

Astra 使用响应 API 进行代理工具调用。它支持文本和图像输入、1,050,000 个令牌上下文窗口以及多达 128,000 个输出令牌。 OpenClaw 默认保留其普通 272,000 代币主动输入预算。支持的推理工作有 `low`、`medium`、`high`、`xhigh` 和 `max`。当帐户支持该工作时，OpenClaw 在 OpenClaw 和 Codex 运行时上将 Astra 默认为 `medium`。 OpenAI 提供程序拥有此默认值，因此模型选择、Control UI 和 Codex 转弯请求共享它。显式代理、模型、全局和会话思维设置仍然优先；切换模型不会清除现有的 `high` 覆盖。使用 `/think default` 清除会话覆盖。现有的 `minimal` 设置映射到 `low`。阿斯特拉无法禁用推理； `off` 从不发送不受支持的 `none` 工作。不发送温度和 `top_p`。这些默认值也适用于配置的 Astra 模型条目，无需明确的推理或温度兼容性元数据。 Azure 响应部署继续使用其配置的功能。

`/think ultra` 也可用于 OpenClaw 和 Codex 运行时。 Ultra 支持主动的子代理编排；这不是原始响应 API 的成果。 OpenClaw 使用 `max`，而原生 Codex 选择 Astra 的模型定义工作 （`xhigh`）。

每百万代币的标准定价为 10 美元输入、1 美元缓存读取、$12.50 缓存写入和 50 美元输出。超过 272K 输入令牌的请求具有更高的速率。请参阅 [Astra 模型参考 ](https://developers.openai.com/api/docs/models/gpt-6-astra) 和 [ 迁移指南 ](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra)。

### <a id="async-tools%2C-steering%2C-and-reasoning-changes"></a><a id="async-tools-steering-and-reasoning-changes"></a> Async 工具、转向和推理更改

使用 OpenAI 平台 API-key 配置文件和内置 OpenClaw 运行时来实现这些 Astra 功能。它们需要官方 `https://api.openai.com/v1` 响应端点。配置现有模型设置：

```json5
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-6-astra": {
          agentRuntime: { id: "openclaw" },
          params: {
            transport: "auto",
            responsesServerCompaction: false,
          },
        },
      },
    },
  },
}
```

- **Async函数调用：** Astra可以在OpenClaw运行直接函数工具时继续推理。 OpenClaw 在主动响应完成后，在下一个模型请求中发送完成的结果。这适用于直接工具；代码模式工具保留其现有的执行流程。 `sessions_yield` 保持同步：这就是模型等待的方式，因此响应会在那里暂停，下一个请求会传递较早的异步结果。
- **中转转向：** [转向消息](/concepts/queue#queue-modes)可以在Astra推理时使用活动会话的缓存WebSocket到达Astra。使用`auto`或`websocket-cached`； SSE 在下一个可用运行时边界保持普通排队转向。每个实时批次拥有一个响应；稍后的消息可以引导其后继者。重写活动请求前缀的上下文或有效负载挂钩保持普通的排队传递。
- **在不重建缓存前缀的情况下推理更改：** 在下一个用户轮到之前更改 [ 思考级别 ](/tools/thinking)，例如使用 `/think high`。 OpenClaw 保留原始请求级别的工作，并将 `configuration_update` 放置在新的转弯处。此优化适用于 SSE 或缓存的 WebSockets 上的匹配会话历史记录，包括同一会话中的并发 SSE 请求。自动转向延续保留其继承的设置。如果转向等待工具结果或批准，则显式继续使用当前请求设置，包括输出限制和推理设置，而不重复接受的转向。早期的 `configuration_update` 物品保留其效果；更改的请求级别工作不会取代这些控制。当接受的转向等待工具结果或批准并且其历史记录包含工作量控制时，请在切换之前使用兼容的 Astra 模型和模式完成该输入。

该示例禁用自动服务器压缩，因为 OpenAI 无法将其与配置更新结合起来。缓存保留工作更改还排除自动截断、专业模式和 API 多代理模式。最初的努力和承认的控制在传输到期后仍然有效，并且网关在保存的提供者重放元数据中重新启动。匹配历史记录会重播相同的前缀，而不会延长套接字或提供程序缓存的生命周期。重写或压缩历史记录、不兼容的设置或更改的模型、路由、会话或身份验证配置文件会使用所选工作启动新请求。没有此元数据的较旧成绩单也会在传输到期后重新开始。

The native [Codex harness](/plugins/codex-harness) owns its own Responses loop.
OpenClaw enables its cache-preserving reasoning-effort updates for managed
threads, including when native code mode is disabled. Codex uses its model
catalog to decide eligibility and keeps unsupported models on ordinary
request-level effort. This does not enable the built-in-runtime async-tool or
steering implementation inside Codex.

## GPT-6.1 Sol

选择带有 OpenAI API-key 配置文件的 `openai/gpt-6.1-sol` 或公开它的 ChatGPT/Codex 订阅：

```bash
openclaw models set openai/gpt-6.1-sol
```

它使用响应 API 进行工具调用，接受文本和图像，并支持 1,050,000 个令牌上下文窗口，最多可输出 128,000 个令牌。默认情况下，直接 OpenAI API-key 流量保持其 272,000 个令牌的活动输入预算。 OpenClaw 工具默认为具有 ChatGPT/Codex 订阅身份验证的 500,000 个代币活动窗口；本机 Codex 拥有其上下文窗口和压缩。显式上下文预算、其他模型和 Astra 设置默认值均保持不变。成功的帐户目录仍然具有权威性，包括较小的帐户特定窗口；订阅离线提示并不意味着访问。

推理默认为 `medium`，并支持 `low`、`medium`、`high`、`xhigh` 和 `max`。与 GPT-6 Sol 不同，GPT-6.1 Sol 无法禁用推理：`off` 不发送 `none`，`minimal` 映射到 `low`。 OpenClaw通过其现有的编排模式提供`/think ultra`；本机 Codex 使用该帐户的广告成果。

每百万代币的标准 API 价格为 2 美元输入、$0.10 缓存读取、$2.50 缓存写入和 10 美元输出。超过 272K 输入令牌，输入和缓存速率加倍，输出成本 1.5 乘以完整请求的标准速率。请参阅 [GPT-6.1 Sol 模型参考](https://developers.openai.com/api/docs/models/gpt-6.1-sol)，了解当前功能、定价和区域可用性。

## <a id="gpt-6-sol-and-luna"></a> GPT-6 索尔和露娜

选择带有 OpenAI API-key 配置文件的 `openai/gpt-6-sol` 或 `openai/gpt-6-luna` 或公开模型的 ChatGPT/Codex 订阅。检查所选帐户的目录，然后选择模型：

```bash
openclaw models list --provider openai
openclaw models set openai/gpt-6-sol
```

使用 `openclaw models set openai/gpt-6-luna` 选择 Luna。 API 组织和 Codex 工作区访问权限可能不同。一个成功的账户目录具有权威性； OpenClaw 不会添加订阅访问权限或默默地替换其他模型。当订阅发现不可用时，离线后备列表将忽略这两种模型。现有模型选择保持不变，新的 OpenAI 设置继续使用 Astra。

两种模型都使用响应 API 进行代理工具调用，并支持文本和图像输入、1,050,000 个令牌上下文窗口以及最多 128,000 个输出令牌。 OpenClaw 默认为 272,000 代币的有效输入预算。本机 Codex 遵循所选帐户的公布的上下文限制。

API 推理工作为 `none`、`low`、`medium`、`high`、`xhigh` 和 `max`。 OpenClaw 在可用时默认为 `medium`；现有的显性思维设置仍然优先。 `/think off` 选择 `none`，并且 `/think default` 清除会话覆盖。本机 Codex 使用所选帐户报告的工作量级别。 OpenClaw的`/think ultra`模式使用`max`；本机 Codex 仅在帐户宣传时才提供 Ultra。

每百万代币的标准 API 定价：

| 模型      | 输入 | 缓存读取 | 缓存写入 | 输出 |
| ---------- | ----- | ----------- | ------------ | ------ |
| GPT-6 索尔  | $2    | $0.20       | $2.50        | $10    |
| GPT-6 露娜 | $0.10 | $0.01       | $0.125       | $0.50  |

有关当前功能和定价，请参阅 [GPT-6 Sol 模型参考](https://developers.openai.com/api/docs/models/gpt-6-sol) 和 [GPT-6 Luna 模型参考](https://developers.openai.com/api/docs/models/gpt-6-luna)。

## <a id="gpt-5.6-limited-preview"></a><a id="gpt-5-6-limited-preview"></a> GPT-5.6 有限预览

OpenClaw 识别精确的 `openai/gpt-5.6-sol`、 `openai/gpt-5.6-terra` 和 `openai/gpt-5.6-luna` 模型 id。这三者在当前目录中都提供 `xhigh` 和 `max` 推理。OpenAI 将 Sol 描述为旗舰层级，Terra 描述为均衡层级，Luna 描述为快速、 更低成本的层级。请参阅 [GPT-5.6 发布公告](https://openai.com/index/previewing-gpt-5-6-sol/) 和[访问指南](https://help.openai.com/en/articles/20001325-a-preview-of-gpt-5-6-sol-terra-and-luna)。

OpenAI 的 [GPT-5.6 Sol 模型页面](https://developers.openai.com/api/docs/models/gpt-5.6-sol) 将裸 `openai/gpt-5.6` id 记录为 Sol 支持的别名。新的 API-key 和 ChatGPT/Codex OAuth 设置使用 `openai/gpt-6-astra`。现有的 GPT-5.6 选择保留其完整的 Sol 身份。运行 `openclaw doctor --fix` 将持久的裸 OpenAI 引用重写为该完整身份。本机 Codex 目录可以根据工作空间访问显示准确的 Sol、Terra 和 Luna id。检查当前帐户：

```bash
openclaw models list --provider openai
```

API 组织和 Codex 工作区访问权限可能不同。如果 GPT-5.6 不可用，请显式选择 GPT-5.5：

```bash
openclaw models set openai/gpt-5.5
```

OpenClaw 会显示上游访问错误，并且不会默默地用 GPT-5.5. 替换 GPT-5.6 选择

<Note>
当运行时策略未设置或 `auto` 时，符合条件的确切官方 HTTPS 路由可以选择捆绑的 Codex 应用程序服务器插件；创作的完成路由、自定义端点和请求传输覆盖保留在 OpenClaw 上。明文官方 HTTP 端点被拒绝。显式 provider/model 运行时配置仍然具有权威性。运行 `openclaw doctor --fix` 来修复陈旧的 Codex 模型引用、`codex-cli/*` 引用或未通过显式运行时配置设置的旧运行时会话引脚。
</Note>
