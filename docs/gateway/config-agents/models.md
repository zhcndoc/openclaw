---
summary: "默认模型、后备链、按用途的模型槽和模型选择范围"
read_when:
  - "设置默认模型或其后备链"
  - "指向图像，TTS，或不同模型的总结工作"
  - "选择模型更改的应用范围"
title: "配置——代理模型"
---

`agents.defaults.model` 和 `agents.defaults.modelSelectionScope`：代理使用哪个模型、它回退到什么以及模型更改应用的程度。

## `agents.defaults.model`

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": { alias: "opus" },
        "minimax/MiniMax-M3": { alias: "minimax" },
      },
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["minimax/MiniMax-M3"],
      },
      utilityModel: {
        primary: "openai/gpt-5.4-mini",
        fallbacks: ["ollama/qwen3:4b"],
      },
      imageModel: {
        primary: "openrouter/qwen/qwen-2.5-vl-72b-instruct:free",
        fallbacks: ["openrouter/google/gemini-2.0-flash-vision:free"],
      },
      mediaModels: {
        image: {
          primary: "openai/gpt-image-2",
          fallbacks: ["google/gemini-nano-banana-2.1"],
        },
        video: {
          primary: "qwen/wan2.6-t2v",
          fallbacks: ["qwen/wan2.6-i2v"],
        },
      },
      pdfModel: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["openai/gpt-5.4-mini"],
      },
      params: { cacheRetention: "long" }, // global default provider params
      pdfMaxMb: 10,
      pdfMaxPages: 20,
      thinkingDefault: "low",
      fastModeDefault: false,
      verboseDefault: "off",
      toolProgressDetail: "explain",
      reasoningDefault: "off",
      elevatedDefault: "on",
      mediaMaxMb: 5,
      maxConcurrent: 4,
    },
  },
}
```

如果不设置 `agents.defaults.timeoutSeconds`，则每个模型尝试的默认时间为 48 小时。每个配置的回退都会收到新的预算，因此使用回退的运行可能需要比此设置更长的时间。设置`0`为无限制执行；用户取消仍然会停止整个运行。请参阅 [Agent 运行时](/concepts/agent-loop#timeouts)。

- `model`：接受字符串（`"provider/model"`）或对象（`{ primary, fallbacks }`）。
  - 字符串形式仅设置主模型。
  - 对象形式设置主模型以及按顺序排列的故障转移模型。
- `utilityModel`: optional `provider/model` ref, alias, or `{ primary, fallbacks }` object for short internal tasks. It currently powers generated Control UI session titles, Telegram DM topic titles, Discord auto-thread titles, rolling [Activity recaps](/web/control-ui/settings#activity-tab), [progress-draft narration](/concepts/progress-drafts#status-headline), Side chat, and saved transcript summaries. Utility fallbacks run in order under the same retry policy as regular model fallbacks, independently of `model.fallbacks`. Utility fallbacks use the same alias resolution and model-selection policy as configured model fallbacks. Explicit utility fallbacks remain reachable even when `modelPolicy.allow` narrows model overrides; operator model policy still applies to utility tasks performed under an operator's authority. Activity recaps honor the session owner's [operator model policy](/gateway/operator-scopes#named-operator-roles), including revocation; sessions without an assigned human owner or authenticated profile creator retain service authority. With no explicit or inherited primary, OpenClaw uses automatic utility selection; if that yields no route, the first utility fallback starts the chain. When unset, OpenClaw derives the primary provider's declared small-model default when one exists. A multi-vendor router such as ClawRouter declares one per vendor of the primary model (for example `clawrouter/openai/gpt-6-luna` for `clawrouter/openai/gpt-6.1-sol`), used only when the router's current model catalog lists it. Otherwise title tasks use the agent's primary model, and narration stays off. If a distinct utility chain cannot prepare or complete a generated title, OpenClaw retries that title once with the primary model. For dashboard titles, automatic utility derivation and the regular fallback use the effective session provider and auth profile; an explicit utility model keeps its configured provider/auth. Set `utilityModel: ""` to skip the alternate utility route; dashboard title generation still proceeds directly to the regular session model. Per-agent `agents.entries.*.utilityModel` follows the same inheritance rules as `model`: an omitted setting inherits the default chain, a fallback-only object inherits the primary, and an explicit primary without `fallbacks` clears the inherited list. Use `fallbacks: []` to clear inherited utility fallbacks explicitly. An operation-specific model override wins over both. Utility tasks make separate model calls and send task-specific content to the selected model provider. Dashboard title generation sends at most the first 1,000 characters of the first non-command message; narration sends the inbound request plus compact tool summaries without secret masking. Activity recaps send the previous recap and bounded excerpts of new transcript messages. Recaps stay on the utility route, retain cached text when the chain is exhausted, and stop generating when utility routing is disabled. Choose providers that match your cost and data-handling requirements.
  Each operation retains its existing timeout and cancellation behavior. A retryable
  provider timeout may advance to the next candidate while the caller remains active;
  cancellation of the operation does not start another candidate.
  During fresh setup, an explicit nonempty `utilityModel` can power the OpenClaw
  setup assistant before a regular primary model is configured. Selecting the
  utility role leaves regular agent chat unconfigured. Automatic provider-derived utility
  models are not used to bootstrap setup. Once a primary model is configured, the
  system assistant uses it, while short utility tasks retain their utility route.
  Older configs retain their previous implicit primary, even when it matches the
  utility model or alias. Doctor and normal config writes preserve that route as
  an explicit primary before recording the utility-separation migration. Setup
  uses the config from before provider preparation, so a newly added utility
  provider cannot become the preserved primary. After migration, implicit fallback
  to a configured provider skips the explicit utility model;
  an explicit primary or fallback selection remains authoritative.
  Dynamic catalog IDs and ambiguous auth-profile suffixes keep their legacy
  routing until you choose an explicit primary; migration does not freeze those values.
  If utility setup encounters an unconverted legacy primary, it asks you to run
  `openclaw doctor --fix` or choose an explicit primary before authenticating the
  utility provider. Existing model routing stays available during that repair.

- `imageModel`：接受字符串（`"provider/model"`）或对象（`{ primary, fallbacks }`）。
  - 当活动模型无法接受图像时，`view_image` 刀具路径用作其视觉模型配置。本机视觉模型直接接收加载的图像字节。
  - 当selected/default模型无法接受图像输入时也用作后备路由。
  - 更喜欢明确的 `provider/model` 参考。为了兼容性，接受裸 ID；如果裸 ID 唯一匹配 `models.providers.*.models` 中配置的支持图像的条目，则 OpenClaw 将其限定为该提供者。不明确的配置匹配需要显式的提供商前缀。
- `mediaModels.image`：接受字符串（`"provider/model"`）或对象（`{ primary, fallbacks }`）。
  - 由共享图像生成功能和任何未来生成图像的 tool/plugin 表面使用。
  - 典型值包括：用于原生 Gemini 图像生成的 `google/gemini-3.1-flash-image`，用于 fal 的 `fal/fal-ai/flux/dev`，用于 OpenAI Images 的 `openai/gpt-image-2`，或用于透明背景 OpenAI PNG/WebP 输出的 `openai/gpt-image-1.5`。
  - 如果直接选择 provider/model，也请配置匹配的提供商身份验证（例如 `google/*` 的 `GEMINI_API_KEY` 或 `GOOGLE_API_KEY`、`OPENAI_API_KEY` 或 OpenAI Codex OAuth `openai/gpt-image-2` / `openai/gpt-image-1.5`、`FAL_KEY` 为 `fal/*`）。
  - 如果省略，`image_generate` 仍然可以推断出支持身份验证的提供程序默认值。它首先尝试当前的默认提供程序，然后按照提供程序 ID 的顺序尝试其余已注册的图像生成提供程序。
- `mediaModels.music`：接受字符串（`"provider/model"`）或对象（`{ primary, fallbacks }`）。
  - 由共享的音乐生成能力和内置的 `music_generate` 工具使用。
  - 典型值包括：`google/lyria-3-clip-preview`、`google/lyria-3-pro-preview` 或 `minimax/music-2.6`。
  - 如果省略，`music_generate` 仍然可以推断出支持身份验证的提供程序默认值。它首先尝试当前的默认提供程序，然后按照提供程序 ID 的顺序尝试其余已注册的音乐生成提供程序。
  - 如果直接选择provider/model，则还要配置匹配的提供商auth/API密钥。
- `mediaModels.video`：接受字符串（`"provider/model"`）或对象（`{ primary, fallbacks }`）。
  - 由共享的视频生成能力和内置的 `video_generate` 工具使用。
  - 典型值包括：`qwen/wan2.6-t2v`、`qwen/wan2.6-i2v`、`qwen/wan2.6-r2v`、`qwen/wan2.6-r2v-flash` 或 `qwen/wan2.7-r2v`。
  - 如果省略，`video_generate` 仍然可以推断出支持身份验证的提供程序默认值。它首先尝试当前的默认提供程序，然后按照提供程序 ID 的顺序尝试其余已注册的视频生成提供程序。
  - 如果直接选择provider/model，则还要配置匹配的提供商auth/API密钥。
  - 官方 Qwen 视频生成插件支持最多 1 个输出视频、1 张输入图像、4 个输入视频、10 秒时长，以及提供商级别的 `size`、`aspectRatio`、`resolution`、`audio` 和 `watermark` 选项。
- `pdfModel`：接受字符串（`"provider/model"`）或对象（`{ primary, fallbacks }`）。
  - 由 `pdf` 工具用于模型路由。
  - 如果省略，PDF 工具将回退到 `imageModel`，然后回退到已解析的 session/default 模型。
- `pdfMaxMb`：当调用时未传递 `maxBytesMb` 时，`pdf` 工具的默认 PDF 大小限制。
- `pdfMaxPages`：`pdf` 工具在提取回退模式下考虑的默认最大页数。
- `fastModeDefault`：代理的默认快速模式。取值：`"auto"`、`true`、`false`。当未设置每条消息或会话级快速模式覆盖项时，每个代理的 `agents.entries.*.fastModeDefault` 会覆盖此设置。
- `verboseDefault`: default verbose level for agents. Values: `"off"`, `"on"`, `"full"`. Default: `"off"`. Per-agent `agents.entries.*.verboseDefault` overrides it when no per-message or session verbose override is set.
- `toolProgressDetail`：`/verbose` 工具摘要和进度草稿工具行的详细模式。值：`"explain"`（默认、紧凑的人类标签）或 `"raw"`（附加原始 command/detail（如果可用））。每个代理 `agents.entries.*.toolProgressDetail` 会覆盖此默认值。
- `reasoningDefault`：代理的默认推理可见性。取值：`"off"`、`"on"`、`"stream"`。每个代理的 `agents.entries.*.reasoningDefault` 会覆盖此默认值。当未设置每条消息或会话级推理覆盖项时，配置的推理默认值仅会应用于所有者、已授权发送者或操作员管理员网关上下文。
- `elevatedDefault`：代理的默认提升输出级别。取值：`"off"`、`"on"`、`"ask"`、`"full"`。默认值：`"on"`。
- `model.primary`: format `provider/model` (e.g. `openai/gpt-6-astra` for Codex OAuth access). If you omit the provider, OpenClaw tries an alias first, then a unique configured-provider match for that exact model id, and only then falls back to the `openai` provider (deprecated compatibility behavior, so prefer explicit `provider/model`). With no primary, OpenClaw uses the first configured provider/model; if no provider lists a model, the agent has no model and turns ask you to choose one (see [No model configured](/concepts/models#no-model-configured)).
- 为限制某一模型的有源输入，设置 `models.providers.<provider>.models[].contextTokens`；在其本机窗口的同一条目上使用 `contextWindow`。请参阅 [OpenAI 上下文窗口默认值 ](/providers/openai/setup#context-window-defaults-and-long-context-opt-in)。
- `models`: configured aliases and per-model settings. Each entry can include `alias` (shortcut) and `params` (provider-specific, for example `temperature`, `maxTokens`, `cacheRetention`, `promptCacheTtl`, `context1m`, `anthropicServerCompaction`, `anthropicCompactThreshold`, `responsesServerCompaction`, `responsesCompactThreshold`, OpenRouter `provider` routing, `chat_template_kwargs`, `extra_body`/`extraBody`). Adding entries does not restrict model overrides.
  - 使用 `provider/*` 条目（例如 `"openai/*": {}` 或 `"vllm/*": {}`）显示所选提供商的所有已发现模型，而无需手动列出每个模型 ID。
  - 如果某提供商动态发现的每个模型都应使用相同的运行时，请将 `agentRuntime` 添加到 `provider/*` 条目。确切的 `provider/model` 运行时策略仍优先于通配符。
  - 将 `codeMode: true` 或 `codeMode: false` 添加到确切的 `provider/model` 条目以覆盖 OpenClaw 代码模式激活。省略则继承全局`tools.codeMode`默认值，包括`"auto"`；代理特定的激活设置优先。这既不会改变运行时选择，也不会改变 Codex 本机代码模式。 Control UI 模型编辑器提供 **Default**、**On** 和 **Off** 以及运行时设置。请参阅 [ 每模型代码 Mode](/tools/code-mode/quickstart#override-one-model) 了解优先级和示例。
  - 安全元数据编辑：使用`openclaw config set agents.defaults.models '<json>' --strict-json --merge`添加条目。 `config set` 拒绝会删除现有条目的替换，除非您通过 `--replace`。
- `modelPolicy.allow`：显式覆盖允许列表。接受别名、确切的 `provider/model` 引用，以及尾部前缀通配符，例如 `openai/*` 或 `clawrouter/anthropic/*`。省略它或使用 `[]` 可允许任何模型。`agents.entries.*.modelPolicy.allow` 会替换该代理的默认策略；显式的空列表会让该代理允许任何模型。
  - Provider 范围的 configure/onboarding 流将选定的提供程序模型合并到此映射中，并保留已配置的不相关提供程序。
  - For direct Anthropic models using API-key auth, server-side compaction is enabled automatically on the models Anthropic documents for threshold compaction. Its default trigger equals the client compaction trigger; an explicit `params.anthropicServerCompaction: true` also delays the outer pre-run compaction check to its trigger, though checkpoint safety guards can still compact locally first. Set `params.anthropicServerCompaction: false` to disable it, or `true` to opt in another direct Claude model. Use `params.anthropicCompactThreshold` to override the input-token trigger; the default is `max(50000, floor(budget * 0.85))`, where the budget is `contextTokens` when set and `contextWindow` otherwise, and lower configured values clamp to `50000`. OAuth/subscription and non-direct endpoints are excluded. See [Anthropic server-side compaction](/providers/anthropic#advanced-configuration).
  - For store-capable direct OpenAI Responses models, server-side compaction is enabled automatically and the same effective threshold delays local preflight compaction. Use `params.responsesServerCompaction: false` to stop injecting `context_management`, or `params.responsesCompactThreshold` to override the default of 85% of the resolved context window (80,000 when unavailable). ChatGPT OAuth, custom proxies, and routes with `compat.supportsStore: false` do not enable this path. See [OpenAI server-side compaction](/providers/openai/advanced#advanced-configuration).
- `params`：应用于所有模型的全局默认提供程序参数。设置为 `agents.defaults.params` （e.g. `{ cacheRetention: "long" }`）。
- `params` 合并优先级（配置）：`agents.defaults.params`（全局基础），然后 `agents.defaults.models["provider/model"].params`（每个模型共享），然后 `agents.entries.*.models["provider/model"].params`（特定于代理的每个模型），然后 `agents.entries.*.params`（代理范围）。后面的层通过键覆盖。详细信息请参见 [ 提示 Caching](/reference/prompt-caching)。
- Nucleus sampling accepts `params.topP` or `params.top_p`. If both are present after config merging, `topP` wins; a per-request `topP` overrides either spelling. Google forwards the value on Interactions, GenerateContent, and Vertex routes. Provider-specific sampling restrictions still apply.
- `params.seed` requests reproducible sampling where the provider supports it. Google forwards it on Interactions, GenerateContent, and Vertex routes, and Mistral receives it as `random_seed`. Google does not forward `presencePenalty` or `frequencyPenalty`.
- Model `params.thinking` 设置该模型的思维默认值；特定于代理的模型条目会覆盖共享条目。每条消息和会话的选择（后跟代理的 `thinkingDefault`）优先于任一模型设置。参见[思维解析顺序](/tools/thinking#resolution-order)。
- `models.providers.openrouter.params.provider`：OpenRouter- 范围内的默认提供商路由策略。 OpenClaw将此转发给OpenRouter的请求`provider`对象；每个模型 `agents.defaults.models["openrouter/<model>"].params.provider` 和代理参数通过密钥覆盖。请参阅 [OpenRouter 提供者路由](/providers/openrouter#advanced-configuration)。
- `params.extra_body`/`params.extraBody`: advanced pass-through JSON merged into `api: "openai-completions"` request bodies for native OpenAI and OpenAI-compatible proxies. For example, `extraBody: { safety_identifier: "<stable-user-id-hash>" }` sends an explicitly configured [safety identifier](/providers/openai/advanced#native-vs-openai-compatible-routes). If it collides with generated request keys, the extra body wins; non-native completions routes still strip OpenAI-only `store` afterward.
- `params.chat_template_kwargs`：vLLM/OpenAI-compatible 聊天模板参数合并到顶级 `api: "openai-completions"` 请求正文中。对于 `vllm/nemotron-3-*` withthinking off，捆绑的 vLLM 插件会自动发送 `enable_thinking: false` 和 `force_nonempty_content: true`；显式 `chat_template_kwargs` 覆盖生成的默认值，并且 `extra_body.chat_template_kwargs` 仍然具有最终优先级。配置的 vLLM Qwen 和 Nemotron 思维模型公开二进制 `/think` 选择（`off`、`on`），而不是多级工作阶梯。
- `compat.thinkingFormat`：OpenAI-兼容的思维有效负载风格。在 Qwen- 系列后端上，使用 `"together"` 表示 Together-style `reasoning.enabled`、`"qwen"` 表示 Qwen-style 顶级 `enable_thinking` 或 `"qwen-chat-template"` 表示 `chat_template_kwargs.enable_thinking`支持请求级聊天模板 kwargs，例如 vLLM。 OpenClaw 将禁用思维映射到 `false`，将启用思维映射到 `true`。对于 `"qwen-chat-template"`，当模型声明 `compat.supportedReasoningEfforts` 时，选定的启用级别也会发送 `chat_template_kwargs.reasoning_effort`。该级别根据该列表和 `compat.reasoningEffortMap` 进行解析。回合、会话、配置和继承的显式选择计数；如果没有选择，嵌套工作将被省略，因此模板保留其自己的默认值。逻辑回退仍然是 `medium`。配置的 vLLM Qwen 模型公开其插件拥有的思维控制。
- `compat.supportedReasoningEfforts`：每个模型OpenAI-兼容的推理工作列表。包括`"xhigh"`对于真正接受它的自定义端点；OpenClaw然后暴露`/think xhigh`在命令菜单、网关会话行、会话补丁验证、代理中CLI验证，以及`llm-task`验证配置的provider/model.使用`compat.reasoningEffortMap`当后端想要一个特定于提供者的值时OpenClaw等级。
- `params.preserveThinking`：Z.AI-仅选择保留思维。当启用且思考开启时，OpenClaw 发送 `thinking.clear_thinking: false` 并重放之前的 `reasoning_content`；参见[Z.AI思维和保留思维](/providers/zai#advanced-configuration)。
- `localService`：local/self-hosted 模型服务器的可选提供商级流程管理器。当所选模型属于该提供商时，OpenClaw 检查 `healthUrl`（或 `baseUrl + "/models"`），如果端点已关闭，则启动 `command` 和 `args`，等待 `readyTimeoutMs`，然后发送模型请求。 `command` 必须是绝对路径。 `idleStopMs: 0` 使进程保持活动状态，直到 OpenClaw 退出；正值会在空闲毫秒后停止 OpenClaw-spawned 进程。请参阅 [ 本地模型服务](/gateway/local-model-services)。
- `remote`: optional boolean that controls watchdog timing only. Set `models.providers.<id>.remote: true` for a local relay in front of a hosted API to use the hosted idle and first-event deadlines (120 seconds by default), including the earlier 60-second idle deadline for bounded cron runs. It overrides local `baseUrl`, provider ID, `localService`, and local auth-marker hints. Absent or `false` preserves locality detection; explicit `timeoutSeconds` and run or agent budgets keep their precedence.
  Locality detection includes IPv4-mapped IPv6 addresses across the full `127/8`
  loopback range, such as `[::ffff:127.0.0.2]`; this match excludes mapped non-loopback addresses.
- 运行时策略属于提供者或模型，而不是`agents.defaults`。使用 `models.providers.<provider>.agentRuntime` 表示提供商范围的规则，或使用 `agents.defaults.models["provider/model"].agentRuntime` / `agents.entries.*.models["provider/model"].agentRuntime` 表示特定于模型的规则。仅 provider/model 前缀永远不会选择harness。在未设置运行时或 `auto` 的情况下，OpenAI 可能仅针对确切的官方 HTTPS 平台响应或 ChatGPT 响应路由隐式选择 Codex，而无需编写请求覆盖。请参阅 [OpenAI 隐式代理运行时](/providers/openai/runtimes#implicit-agent-runtime)。
- 改变这些字段的 Config 编写器（例如 `/models set`、`/models set-image` 和后备 add/remove 命令）会保存当前对象形式并在可能时保留现有后备列表。
- `maxConcurrent`：最大并行代理跨会话运行（每个会话仍串行化）。默认情况下，OpenClaw 使用 `max(8, available CPU parallelism * 4)`，基于 `os.availableParallelism()`，并以 `os.cpus().length` 作为后备。这允许在 8 个可用 CPU 上运行 32 个，在 48 个可用 CPU 上运行 192 个。显式值会覆盖 CPU- 派生的默认值，包括升级后。

<a id="agentsdefaultsmodelselectionscope" />

## `agents.defaults.modelSelectionScope`

没有明确范围的聊天命令和网关会话模型更新的范围。默认值为 `"session"`：在一个聊天中更改模型不会更改其他聊天或配置的默认值，包括当呼叫者是 owner/admin. 时

```json5
{
  agents: { defaults: { modelSelectionScope: "session" } },
}
```

| 值       | 作用                                                                                                                                                          |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"session"` | 仅更改当前会话的模型选择。                                                                                                              |
| `"agent"`   | 还要更新当前代理在 `agents.entries.<agent>.model` 的显式主节点，并在需要时创建该主节点。永远不要改变共享的全局后备。 |
| `"global"`  | 同时更新共享的 `agents.defaults.model` 后备。请勿替换其他代理的显式初选或其他会话的 pin。                               |
| 取消设置       | 仅更改当前会话，与`"session"`相同。                                                                                                       |

Agent/global 写入需要显式范围标志或配置选择。显式 `/model` 标志 `-s`/`--session`、`-a`/`--agent` 和 `-g`/`--global` 优先于设置。如果没有 owner/admin 权限，裸命令将保持仅会话状态，并且显式 `-a` 或 `-g` 请求将被拒绝。即使配置了此设置，Telegram 回调选择器和嵌入式本地 TUI 仍保持仅会话状态。没有针对每个代理或每个通道的此设置覆盖。

代理和全局更新可能会影响新的和现有的未固定会话以及在下次运行时继承更改后的默认值的 cron 作业。他们不会重写其他会话的显式模型选择。 `/model default -s` 仅清除当前会话的选择，因此它继承当前配置的默认值。选择有效的配置默认值会清除会话模型引脚，但 agent/global 范围仍请求写入配置的目标。请参阅 chat](/concepts/models#model-in-chat) 中的 [ 模型选择，了解持久性、权限和选择器行为。
