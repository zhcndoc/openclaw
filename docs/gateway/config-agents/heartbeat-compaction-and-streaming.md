---
summary: "Heartbeat migration, system agent, compaction, context pruning, block streaming, and typing indicators"
read_when:
  - Migrating heartbeat settings or configuring the system agent
  - "调整自动压缩或上下文修剪"
  - "更改部分回复和打字指示符的发送方式"
title: "配置 — 代理心跳、压缩和流式传输"
---

`agents.defaults.*` 密钥控制代理何时独立运行、如何压缩和修剪其记录以及部分输出如何到达聊天。

## `agents.defaults.heartbeat`

Heartbeat configuration has moved to ordinary automation jobs. Run
`openclaw doctor --fix` to migrate supported `agents.defaults.heartbeat` and
`agents.entries.<id>.heartbeat` settings before starting the upgraded Gateway.
Doctor preserves the job's schedule, scratch, model policy, and delivery settings;
edit or disable the resulting job in Automations instead of restoring this key.

Use each job's `activeHours`, `idleOnly`, `payload.skipIfScratchEmpty`, and
delivery policies for monitoring. Fresh setup creates a disabled **Proactive
check** for the ambient owner; reloads and restarts do not recreate deleted jobs.
See [Heartbeat migration](/gateway/heartbeat) and
[Monitoring policies](/automation/cron-jobs/schedules#monitoring-policies).

## `agents.defaults.systemAgent`

选择其模型和凭证拥有环境 OpenClaw 系统工作的代理：系统代理和托管人协商，以及当环境路径省略 `agentId` 时后备所有者。其中包括 `models.list`、`models.authStatus`、`skills.status` 和 `doctor.memory.status`、身份验证背后的默认代理目录和工作区、模型目录和医生解析、出站通道引导和排队交付恢复、无范围主会话路由、Talk 中继所有权和首次运行载入：

```json5
{
  agents: {
    defaults: {
      systemAgent: { agentId: "ops" },
    },
  },
}
```

显式请求 `agentId` 总是获胜，其次是 `systemAgent.agentId`，所有权不明确时的旧默认所有者，最后是唯一配置的代理。仅保留的迁移来源永远不会指定显式队列的运行时默认值。与请求代理的委托咨询使该请求者成为其所有者。

对于 `agents.ownership: "explicit"`，此设置还为支持默认代理选择的操作提供记录的默认值，包括代理列表标记、未绑定通道路由、无范围网关读取、`openclaw sessions`、`openclaw hooks` 状态和 TUI 启动。 Doctor 在此记录迁移的默认值，以便这些操作在重新启动后保持相同的所有者。显式绑定、请求和会话存储所有者优先。使用 `--agent <id>` 选择不同的代理或 `openclaw sessions --all-agents` 检查整个车队。需要显式选择的操作（例如 `openclaw models`）保留该要求。

无主多代理车队没有默认徽章。使用 `openclaw config set agents.defaults.systemAgent.agentId <id>` 设置配置的 id。单独配置的代理仍然可以拥有不合格的网关会话请求，而无需保存默认指定。没有所有者的环境工作会失败并出现可操作的错误，但排队传递恢复除外，它会记录失败的传递并不断耗尽队列的其余部分。更改运行时默认值不会重新定位现有工作区或旧数据。仅升级所有权位于 `agents.defaults.authInheritance.agentId`（对于继承的凭证）和 `agents.defaults.sessionStore.agentId`（对于已停用的 `main` 会话行或固定 `session.store` 中的无作用域行）。

## `agents.defaults.compaction`

```json5
{
  agents: {
    defaults: {
      compaction: {
        enabled: false, // disable embedded proactive auto-compaction (default: true)
        mode: "safeguard", // default | safeguard
        provider: "my-provider", // id of a registered compaction provider plugin (optional)
        thinkingLevel: "low", // optional override; omit for the provider default
        timeoutSeconds: 180,
        keepRecentTokens: 50000,
        recentTurnsPreserve: 3,
        identifierPolicy: "strict", // strict | off
        qualityGuard: { enabled: true, maxRetries: 1 },
        midTurnPrecheck: { enabled: false }, // optional tool-loop pressure check
        postIndexSync: "async", // off | async | await
        postCompactionSections: ["Session Startup", "Red Lines"],
        model: "openrouter/anthropic/claude-sonnet-4-6", // optional compaction-only model override
        maxActiveTranscriptBytes: "20mb", // built-in preflight / Codex fresh-seed limit
        notifyUser: true, // notices when compaction starts/completes and on memory-flush degradation (default: false)
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 6000,
          forceFlushTranscriptBytes: "2mb",
        },
      },
    },
  },
}
```

- `enabled`：当为 `false` 时，禁用嵌入式代理运行时中由阈值驱动的自动压缩。OpenClaw 的预检和溢出恢复压缩路径，以及手动执行的 `/compact` 仍然可用。默认值：`true`。
- `mode`：`default` 或 `safeguard`（摘要质量审核和近期保存）。请参见 [Compaction](/concepts/compaction)。
- `provider`：已注册压缩提供程序插件的 ID。设置后，将调用提供程序的 `summarize()`，而不是内置的 LLM 摘要。失败时回退到内置。设置提供程序强制 `mode: "safeguard"`。请参见 [Compaction](/concepts/compaction)。
- `thinkingLevel`：仅用于嵌入式 OpenClaw 压缩摘要的思维级别（`off`、`minimal`、`low`、`medium`、`high`、 `xhigh`、`adaptive`、`max`、`ultra` 或 `inherit`）。当省略时，提供者可以提供压缩首选项；否则默认为 `low`。本地本地 Ollama 更喜欢 `off`，因此摘要不会将其请求预算花费在思考上。设置 `inherit` 以重用会话的当前思维级别，或选择显式级别来覆盖提供程序默认值。所选级别被限制为压缩 model/runtime. 本机 Codex 应用程序服务器压缩会忽略此设置，因为本机压缩请求没有每操作思考覆盖； OpenClaw 配置时会记录警告。
- `timeoutSeconds`: how long a built-in compaction model request may go without progress. Each request start and each streamed output token (text, reasoning or tool-call deltas; not keepalives) refreshes the window, so a slow request that keeps streaming finishes while a silent one is aborted after one window. The complete compaction stops after 10 windows (30 minutes by default) even if it keeps streaming. This also applies when a plugin context engine calls `delegateCompactionToRuntime`. Plugin-owned compaction keeps one window unless the engine explicitly declares `"onProgress"` in `info.acceptedHostParams` and reports progress through the supplied callback; that opt-in uses the same 10-window ceiling. Default: `180`.
- `keepRecentTokens`：代理截断点预算，用于逐字保留最近的 transcript 尾部。默认值：`20000`。
- `maxSummaryChars`: persisted client-side summary ceiling, including its context sections. Default: `16000`; integer range: `1000`–`200000`. `agents.entries.<id>.compaction.maxSummaryChars` overrides it for one agent. The active model token budget can require a smaller summary. Larger values increase replay cost; provider-native compaction is unchanged. The deterministic record appended after a generated summary has its own budget of up to 6,000 characters and does not count against this ceiling. See [Summary size](/concepts/compaction#summary-size).
- `recentTurnsPreserve`：最近的user/assistant轮数逐字保存在维护汇总之外。默认值：`3`。
- `identifierPolicy`：`strict`（默认）或 `off`。`strict` 会在压缩摘要过程中加入内置的不透明标识符保留指导。
- `qualityGuard`：内置防护摘要的有限验证。在保护模式下默认启用。检查最终摘要的结构、待处理的询问和确切的标识符，最多进行 `maxRetries` 纠正尝试。如果审核已用尽或所需事实无法满足，OpenClaw 会存储标记为 `details.qualityDegraded` 的最佳可用摘要，以便会话可以继续。失败的纠正生成可以重用早期的摘要。在这条道路上，我们会尽最大努力留住人才； `/status` 显示性能下降，即使 `notifyUser` 是 `false`，用户也会收到警告。有关损失和单独的自动超时回退，请参阅 [Compaction](/concepts/compaction#how-it-works)。设置`enabled: false`跳过审核。配置的压缩提供程序输出保留其提供程序拥有的验证行为。
- `midTurnPrecheck`: optional estimated-pressure threshold between tool rounds, disabled by default. Enabling it reserves configured compaction headroom against the prepared request estimate. Independently, provider-measured usage triggers client maintenance at the smaller of 85% of the window and the reserve-based threshold, and every embedded request is checked against the full window. Matching prior provider usage accounts for the covered prefix; only pending items are estimated. Text uses CJK-aware sizing, and dense encoded data receives separate density accounting. Over-window requests stop before submission and reuse safe truncation or compaction recovery. Works with `default` and `safeguard` modes; unsettled tools and unsafe replay still prevent forced compaction.
- `postIndexSync`：压缩后会话内存重新索引模式。默认值：`"async"`。使用 `"await"` 可获得最强的新鲜度，使用 `"async"` 获得较低的压缩延迟，或仅当会话内存同步在其他地方处理时使用 `"off"`。异步模式在压缩返回之前开始索引，但不等待它完成；冷内存初始化仍然会增加延迟。
- `postCompactionSections`：可选的 AGENTS.md H2/H3 压缩后重新注入的节名称。 Safeguard 摘要从有效代理工作区读取这些部分，如果无法读取文件或配置的部分丢失，则会记录警告。保持未设置或使用 `[]` 禁用。
- `model`：可选的 `provider/model-id` 或 `agents.defaults.models` 的裸别名仅用于压缩汇总。裸别名在分派之前解析；配置的文字模型 ID 保留冲突的优先级。当主会话应保留一个模型但压缩摘要应在另一个模型上运行时使用此选项；未设置时，压缩使用会话的主要模型。
- `maxActiveTranscriptBytes`: optional positive bytes or a size string such as `"20mb"`. For the built-in runtime, triggers preflight compaction when the active transcript window (since the last compaction/reset, including its kept tail) reaches the limit. Direct Anthropic API-key routes discount cleared temporary runtime-context contents; raw storage and history hydration limits remain unchanged. For [Codex app-server](/plugins/codex-harness-runtime/compaction), bounds fresh-thread seeds instead of triggering ordinary-turn host compaction. Unset or `0` disables the guard. Owning engines can return a compacted successor identity; the built-in SQLite compactor keeps the current identity.
- `notifyUser`：当 `true` 时，向用户发送简短的上下文维护通知：压缩开始和完成时（例如，“压缩 context...”和“压缩完成”），以及当预压缩内存刷新耗尽时，回复将继续处于降级状态（例如，“暂时内存维护”）失败；继续您的回复。”）。默认禁用。无论此设置如何，始终显示降级摘要警告。
- `memoryFlush`: silent agentic turn before auto-compaction to store durable memories. The host resolves these settings with the active context window and fills timing fields that the selected memory provider omits from its plan. The flush uses the active session model and its normal fallback chain. `forceFlushTranscriptBytes` forces the flush when the model-visible transcript window reaches the threshold even if token counters are stale; after compaction, that window includes the retained tail and subsequent turns rather than discarded history. File-arm providers require writable workspace access; tools-arm providers do not.

自定义压缩指令是代码拥有的。使用 `summarize()` 实现压缩提供程序插件以进行自定义摘要构建，并在必须将压缩后上下文注入后续模型提示时使用 `before_prompt_build`。医生剥离了退休的指令字段并指向这些钩子。

## `agents.defaults.contextPruning`

在发送到 LLM 之前，从内存上下文中修剪 **old 工具结果**。 **not** 是否修改磁盘上的会话历史记录。默认禁用；设置 `mode: "cache-ttl"` 启用。

```json5
{
  agents: {
    defaults: {
      contextPruning: {
        mode: "cache-ttl", // off (default) | cache-ttl
        ttl: "1h", // duration string; bare numbers are minutes (default 5m)
        tools: { allow: [], deny: [] }, // tool names eligible for / excluded from pruning
        hardClear: {
          enabled: true, // false skips the hard-clear step
          placeholder: "[Old tool result content cleared]",
        },
      },
    },
  },
}
```

<Accordion id="cache-ttl-mode-behavior" title="缓存 ttl 模式行为">

- `mode: "cache-ttl"` 会启用清理过程。
- `ttl` 设置在新一轮修剪开始之前缓存条目被视为新鲜的时间。它是一个持续时间字符串，其裸数字是分钟；内置默认值为 5 分钟，捆绑的 Anthropic 插件种子 `1h`。
- `tools.allow` 和 `tools.deny` 工具名称可修剪的范围。
- `hardClear.enabled: false` 跳过硬清除步骤，`hardClear.placeholder` 替换默认的 `[Old tool result content cleared]` 文本。
- 清理会先对过大的工具结果进行软裁剪，然后在需要时硬清除较早的工具结果。

**软裁剪**会保留开头 + 结尾，并在中间插入 `...`。

**硬清除**会用占位符替换整个工具结果。

注意：

- 图像块永远不是trimmed/cleared.
- 比例按字符数计算（近似值），并非精确的令牌数量。
- 最近的助手消息会被保留。

</Accordion>

有关行为详细信息，请参阅 [Session Pruning](/concepts/session-pruning)。

## `agents.defaults.promptCacheKeepWarm`

Keeps the prompt cache of an idle interactive session warm. Shortly before the
provider's known cache lifetime ends, the Gateway sends one read-only prewarm
request that reads the session's cached prefix and generates no output, so the
next turn reads the cache instead of rewriting the whole prompt. On by default.

```json5
{
  agents: {
    defaults: {
      promptCacheKeepWarm: false, // default true
    },
  },
}
```

See [Prompt caching](/reference/prompt-caching#idle-keep-warm) for which routes
and sessions it covers and what each prewarm costs.

## <a id="block-streaming"></a> 块流

```json5
{
  agents: {
    defaults: {
      blockStreamingDefault: "off", // on | off
      blockStreamingBreak: "text_end", // text_end | message_end
      blockStreamingChunk: { minChars: 800, maxChars: 1200, breakPreference: "paragraph" },
      blockStreamingCoalesce: { idleMs: 1000 },
      humanDelay: { mode: "natural" }, // off (default) | natural | custom (use minMs/maxMs)
    },
  },
}
```

- 非 Telegram 渠道需要显式设置 `*.streaming.block.enabled: true` 才能启用分块回复。QQ Bot 是例外：它没有 `streaming.block` 相关键，并且只要 `channels.qqbot.streaming.mode` 不为 `"off"`，就会进行分块回复。
- 渠道覆盖项：`channels.<channel>.streaming.block.coalesce`（以及各账户对应的配置）。Discord、Google Chat、Mattermost、MS Teams、Signal 和 Slack 默认使用 `minChars: 1500` / `idleMs: 1000`。
- `blockStreamingChunk.breakPreference`：首选的分块边界（`"paragraph" | "newline" | "sentence"`）。
- `humanDelay`：块回复之间的随机暂停。默认值：`off`。 `natural` = 800-2500ms。 `custom` 使用 `minMs`/`maxMs`（对于任何未设置的边界，回落到自然范围）。每个代理覆盖：`agents.entries.*.humanDelay`。

行为和分块细节请参见 [流式输出](/concepts/streaming)。

## <a id="typing-indicators"></a> 打字指标

```json5
{
  agents: {
    defaults: {
      typingMode: "instant", // never | instant | thinking | message
      typingIntervalSeconds: 6,
    },
  },
}
```

- 默认：`instant`用于直接chats/mentions，`message`用于未提及的群聊。
- `typingIntervalSeconds` 默认值：`6`。
- 按代理覆盖：`agents.entries.*.typingMode`。

请参阅 [ 键入 Indicators](/concepts/typing-indicators)。
