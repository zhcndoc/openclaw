---
summary: "文件日志、控制台输出、CLI 跟随以及 Control UI 的 Logs 选项卡"
read_when:
  - "你需要了解 OpenClaw 日志的适合初学者的概览"
  - "你想配置日志级别、格式或脱敏"
  - "你正在排查问题并需要快速找到日志"
title: "日志"
---

OpenClaw 有两个主要的日志展示界面：

- **文件日志**（JSON 行）由 Gateway 写入。
- **终端中的控制台输出**，即运行 Gateway 的终端。

Control UI 的 **Logs** 选项卡会跟随 gateway 文件日志。本页解释日志存放位置、 如何阅读，以及如何配置日志级别和格式。

## <a id="where-logs-live"></a> 日志存放位置

By default, the Gateway writes a rolling log file per day under the selected
state directory's `logs/` directory. With the default state directory:

`~/.openclaw/logs/openclaw-YYYY-MM-DD.log`

Named profiles use their own state directory and a profile-qualified filename:

`~/.openclaw-<profile>/logs/openclaw-<profile>-YYYY-MM-DD.log`

`OPENCLAW_STATE_DIR` relocates both state and default logs. Test harnesses that
allocate temporary state therefore keep their logs in that same temporary tree;
separate Gateways no longer append to a host-wide daily file.

文件名配置文件段是小写的，并且仅限于字母、数字和破折号。简单的小写名称保持可读性，因此 `--dev` 简写为 `openclaw-dev-YYYY-MM-DD.log`。大小写、下划线和文字破折号使用可逆的破折号转义，因此不同的配置文件名称永远不会共享日志文件。直接通过环境设置的超大值使用有界哈希后缀来保持在文件系统文件名限制内。显式的 `logging.file` 会覆盖这些默认值。

The date uses the gateway host's local timezone. When `logs/` is unsafe or
unavailable (and always on Windows), OpenClaw uses `tmp/openclaw-<uid>` under
the same state directory instead (`tmp/openclaw` without a numeric user ID).
It never falls back to another Gateway's logs. Dated log files are pruned after
24 hours.

After upgrading from the host-wide `/tmp/openclaw/` default, use `openclaw logs`
to discover the active path or update external file collectors to the selected
state directory. Existing old files are not moved or imported into the new log.
An explicit `logging.file` remains unchanged; distinct Gateways must use distinct
override paths. The macOS `scripts/clawlog.sh` utility reads unified logs rather
than these JSONL files and is unaffected.

当下一次写入超过 `logging.maxFileBytes`（默认值：100 MB）时，每个文件都会轮换。 OpenClaw 在活动文件旁边最多保留五个编号的存档，例如 `openclaw-YYYY-MM-DD.1.log` 或 `openclaw-dev-YYYY-MM-DD.1.log`，并继续写入新的活动日志而不是抑制诊断。

你可以在 `~/.openclaw/openclaw.json` 中覆盖该路径：

```json
{
  "logging": {
    "file": "/path/to/openclaw.log"
  }
}
```

## <a id="how-to-read-logs"></a> 如何读取日志

### <a id="cli%3A-live-tail-(recommended)"></a><a id="cli-live-tail-recommended"></a> CLI：实时跟随（推荐）

通过 RPC 跟随网关日志文件：

```bash
openclaw logs --follow
openclaw --dev logs --follow
openclaw --profile work logs --follow
```

根配置文件选择器解析网关使用的相同配置文件特定文件，包括本地 RPC 不可用时的 CLI 回退读取。

选项：

| 标志                | 默认值  | 行为                                                                              |
| ------------------- | -------- | ------------------------------------------------------------------------------------- |
| `--follow`          | 关闭      | 持续跟随；断开连接时会以退避方式重新连接                                   |
| `--limit <n>`       | `200`    | 每次获取的最大行数                                                                   |
| `--max-bytes <n>`   | `250000` | 每次读取的最大字节数                                                           |
| `--interval <ms>`   | `1000`   | 跟随时的轮询间隔                                                         |
| `--json`            | 关闭      | 按行分隔的 JSON（每行一个事件）                                              |
| `--plain`           | 关闭      | 在 TTY 会话中强制使用纯文本                                                      |
| `--no-color`        | —        | 禁用 ANSI 颜色                                                                   |
| `--utc`             | 关闭      | Render 中的 UTC 时间戳（默认为本地时间）                                      |
| `--local-time`      | 关闭      | 为本地时间默认值保留的兼容写法；除此之外无效果       |
| `--url` / `--token` | —        | 标准 Gateway RPC 标志                                                            |
| `--timeout <ms>`    | `30000`  | Gateway RPC 超时时间                                                                   |
| `--expect-final`    | 关闭      | 由 Agent 支持的 RPC 最终响应等待标志（此处通过共享客户端层接受） |

输出模式：

- **TTY 会话**：美化、带颜色、结构化的日志行。
- **非 TTY 会话**：纯文本。

当你显式传入 `--url` 时，CLI 不会自动应用配置或环境凭据；请自行添加 `--token`，否则调用会失败，并提示 `gateway url override requires explicit credentials`。

在 JSON 模式下，CLI 发出 `type`- 标记对象：

- `meta`：流元数据（文件、来源、来源类型、服务、游标、大小）
- `log`：已解析的日志条目
- `notice`：截断 / 轮转提示
- `raw`：未解析的日志行
- `error`：Gateway 连接失败（写入 stderr）

如果隐式的本地回环 Gateway 请求配对、在连接期间关闭， 或在 `logs.tail` 响应前超时，`openclaw logs` 会自动回退到已配置的 Gateway 文件日志。显式的 `--url` 目标不会使用此回退。`openclaw logs --follow` 更严格：在 Linux 上，它会在可用时通过 PID 使用当前 user-systemd Gateway 日志；否则会以退避方式重试实时 Gateway， 而不是跟随一个可能已过时的并行文件。

如果 Gateway 不可达，CLI 会打印一条简短提示，建议运行：

```bash
openclaw doctor
```

### <a id="control-ui-(web)"></a><a id="control-ui-web"></a> Control UI（网络）

Control UI 的 **Logs** 选项卡会使用 `logs.tail` 跟随同一个文件。 关于如何打开它，请参见 [Control UI](/web/control-ui)。

The tab retains the latest 2,000 lines and renders a window around the current
scroll position. Filter and Export cover the entire retained history; browser
Find and native text selection cover the rendered window. Use Filter to find an
older retained line, or Export to copy all matching lines.

Filter ignores case and matches canonically equivalent composed and decomposed
Unicode text. This normalization applies only to comparisons; displayed and
exported log lines retain their original text.

Scroll to the bottom, or focus the log stream and press End, to reach the newest
line. Turn on Auto-follow to keep following new lines as they arrive.

### <a id="channel-only-logs"></a> 仅限通道的日志

要过滤通道活动 （WhatsApp/Telegram/etc），请使用：

```bash
openclaw channels logs --channel whatsapp
```

`--channel` 默认为 `all`；`--lines <n>`（默认 200）和 `--json` 也可用。

## <a id="log-formats"></a> 日志格式

### <a id="file-logs-(jsonl)"></a><a id="file-logs-jsonl"></a> 文件日志（JSONL）

日志文件中的每一行都是一个 JSON 对象。CLI 和 Control UI 会解析这些条目，以渲染结构化输出（时间、级别、子系统、消息）。

在可用时，文件日志的 JSONL 记录还会包含可供机器过滤的顶层字段：

- `hostname`：gateway 主机名。
- `message`：展平后的日志消息文本，便于全文搜索。
- `agent_id`：当日志调用携带 agent 上下文时的活动 agent id。
- `session_id`：当日志调用携带 session 上下文时的活动 session id/key。
- `channel`：当日志调用携带 channel 上下文时的活动通道。

OpenClaw 会在保留这些字段的同时保留原始的结构化日志参数， 因此读取带编号 tslog 参数键的现有解析器仍然可以正常工作。

通话、实时语音和托管房间活动通过同一文件日志管道发出有限的生命周期日志记录。这些记录包括事件类型、模式、传输、提供商和 size/timing 测量（如果可用），但省略转录文本、音频负载、转弯 ID、呼叫 ID 和提供商项目 ID。

### <a id="console-output"></a> 控制台输出

控制台日志为 **TTY-aware** 并采用可读格式：

- 子系统前缀 （e.g. `gateway/channels/whatsapp`）
- 级别着色（info/warn/error）
- 可选的紧凑或 JSON 模式
- `warn`、`error` 和 `fatal` 记录上的结构化字段，附加为一个紧凑的 `key=value ...` 尾部（嵌套值如 JSON，上限为 2 KiB），因此纯文本接收器（例如 Journald）保留诊断； `info` 和较低的控制台行仅显示消息，文件日志始终包含完整记录。这些字段在展平之前会经历与 `json` 控制台样式相同的编辑，因此 `apiToken` 等敏感键会被名称屏蔽，并且长度上限只能剪辑已屏蔽的文本

控制台格式由 `logging.consoleStyle` 控制。

Gateway startup notices for `OPENCLAW_RAW_STREAM` and `OPENCLAW_RAW_STREAM_PATH`
identify configured flags without printing their values. Successful LSP startup,
native web-search activation, and web-search provider auto-detection stay quiet.
Video generation retains the first skipped-candidate warning and all returned
attempts without repeating every skip at debug level.

SQLite 工作线程诊断使用 stderr。最终后端正常关闭后，工作人员会刷新排队的文件日志，并在确认关闭之前将待处理的控制台输出提供最多五秒的时间。源加载的后端和编译的工作线程共享相同的文件日志队列。强制工人终止仍然可以丢弃待处理的诊断。

### <a id="gateway-websocket-logs"></a> Gateway WebSocket 日志

`openclaw gateway` 还具有 RPC 流量的 WebSocket 协议日志记录：

- 正常模式：仅显示有价值的结果（错误、解析错误、慢调用）
- `--verbose`：所有 request/response 流量
- `--ws-log auto|compact|full`：选择详细渲染样式
- `--compact`：`--ws-log compact` 的别名

示例：

```bash
openclaw gateway
openclaw gateway --verbose --ws-log compact
openclaw gateway --verbose --ws-log full
```

### Reply watchdog failures

When the reply watchdog stops a run, the existing `lane task error` record includes
`staleReason` (`no_activity` or `rate_limited`) and `pendingTools`. The latter lists
at most the first five pending tools in start order, each with `toolName`,
`toolCallId`, and `elapsedMs` measured at the stop decision, before recovery or
abort cleanup can settle the tools. Code Mode entries can also include the bounded
`awaiting` bridge details described in [Code Mode internals](/tools/code-mode/internals#nested-tool-execution).
Tool arguments, results, and message content are excluded. Code Mode
host calls carry their own tool name and call ID, including on worker turns.
Automation run history appends these pending-tool details to its recovery cause;
provider rate-limit text keeps precedence.

### Operator authority failures

The existing `lane task error` record carries three additional fields when a
retained operator authority becomes inactive, including through sandbox and
state-lease error wrappers:

- `operatorAuthorityReason`: `source-invalidated`, `gateway-identity-retired`,
  `closure-released`, or `closure-revoked`.
- `operatorAuthorityCheck`: `source-current`, `source-revocation`, `gateway-current`,
  `before-sources`, or `after-sources`, identifying the owner check that failed.
- `operatorAuthorityAgeMs`: elapsed monotonic milliseconds from the original
  run-authority capture to creation of that failure. Retained/delegated copies
  keep the original capture age; a new admission creates a new capture.

`source-invalidated` identifies the failed source check or revocation callback;
it does not identify which upstream policy or lifecycle event invalidated it.
`gateway-identity-retired` means the captured Gateway resolver no longer returns
the same owner. Closure reasons distinguish a released final hold from a revoked
closure. These fields add no content or identifiers and emit no additional log
record. The recovery message remains visible to the user.

### <a id="steering-and-input-cancellation"></a> 转向和输入取消

当转向回退时，普通通道回复路由将 `steering rejected; applying follow-up policy` 记录在警告级别。固定的 `reason` 代码区分不可用的所有者或注入路径、待处理的源操作、更改的权限、终端回复状态和运行时拒绝。记录包括通道、不透明会话 ID 以及输入或活动运行 ID（如果提供）。 `disposition` 区分后续策略决策、已确认或拒绝的队列准入​​以及已知的队列上限拒绝；它不确认交货。这些记录省略了消息文本、附件、会话密钥和原始异常。

当保留的回复传递状态阻止转向时，网关会记录 `chat steering rejected; falling back to follow-up dispatch`。其结构化字段区分传入输入的 `runId` 和 `activeRunId`，并记录会话、活动源轮转、恢复声明和确切的 `reason`：

- `terminal-pending` 或 `delivered-terminal`：存在最终回复收据。
- `unresolved-terminal-tool` 或 `delivery-ambiguous`：最终回复传递未解决。
- `already-delivered`：活动源轮次记录为已完成。
- `unknown-source-with-terminal-history`：活动源未知，保留已完成的源匝数。
- `stale-claim`：恢复声明未授权主动源转向。
- `session-entry-unavailable`：网关无法读取当前会话状态。

这些检查也在普通对话期间运行；该警告并不意味着网关正在重新启动。拒绝退回到后续调度；它本身不会取消输入。

`chat pending input aborted` 记录在消费之前中止的已接受输入，包括在后续队列中等待的输入。该消息包括原因以及保存的输入是否变为 `cancelled` 还是 `interrupted`。结构化字段包括其运行、会话和代理 ID。原因区分 `rpc`、`stop`、`timeout`、`restart`、`archive`、`delete`、`authority-revoked` 和 `superseded`；非分类中止使用 `aborted`。这些记录省略了消息文本和附件。

## <a id="configuring-logging"></a> 配置日志

所有日志记录配置都位于 `~/.openclaw/openclaw.json` 中的 `logging` 下。

```json
{
  "logging": {
    "level": "info",
    "file": "/path/to/openclaw.log",
    "consoleLevel": "info",
    "consoleStyle": "pretty",
    "redactPatterns": ["sk-.*"]
  }
}
```

### <a id="log-levels"></a> 日志级别

级别：`silent`、`fatal`、`error`、`warn`、`info`、`debug`、`trace`。

- `logging.level`: **文件日志**（JSONL）级别（默认：`info`）。
- `logging.consoleLevel`: **控制台** 详细程度级别。

您可以通过 **`OPENCLAW_LOG_LEVEL`** 环境变量 （e.g. `OPENCLAW_LOG_LEVEL=debug`） 覆盖两者。环境变量优先于配置文件，因此您可以提高单次运行的详细程度，而无需编辑 `openclaw.json`。您还可以传递全局 CLI 选项 **`--log-level <level>`**（例如 `openclaw --log-level debug gateway run`），它会覆盖该命令的环境变量。

`--verbose` 只影响控制台输出和 WS 日志详细程度；它不会更改文件日志级别。

### Expected shutdown cancellation

During Gateway shutdown, automatic provider catalog discovery can be canceled,
and cron startup or session recovery can be refused admission. These expected
lifecycle outcomes do not emit failure warnings or errors. Provider, storage,
and cleanup failures still use their existing error reporting, including failures
that wrap a cancellation error.

### <a id="provider-request-failures"></a> Provider 请求失败

Model transport failures emit `Model request failed` at warning level with the
provider, model, error name, available status, code, type, cause name and code,
and request and response IDs. The provider's error message and response body are
not logged, because they can echo prompts, tool results, or masked credentials.
Use the status, `code`, and `type` to tell an unknown model (for example `404
model_not_found`) from a bad key (`401 invalid_api_key`). Generated response
content and request payloads are not included. Log exports retain their existing
redaction policy.

在选择恢复之前，嵌入式尝试还会记录 `Assistant attempt failed`，包括保存的错误字段。请求验证和内容策略失败会停止未更改的模型重试和回退。上下文限制使用现有的压缩恢复。退休的转录输入是终端：改变模型无法恢复其输入，并且原始拒绝在诊断中仍然可见。

Anthropic- 兼容的 HTTP 故障将 HTTP 状态与有界的、经过编辑的响应正文分开保存。 JSON 错误正文在诊断编辑和预览截断之前进行解析，因此长代理错误不会仅仅因为控制台预览较短而丢失其状态或上游拒绝原因。诊断编辑器仍然可以忽略过大或畸形的尸体。

聊天显示已识别的请求限制事实，包括实时故障和保存的历史记录中允许的和实际的 `cache_control` 块数。原始代理元数据保留在经过编辑的诊断中，而不是聊天消息中。

保存的失败回复还可以区分速率限制、身份验证失败、提供商 HTTP 错误和网络中断。工作人员推理保留了有界的、经过编辑的错误详细信息以进行分类，包括当大量部分响应无法放入转录本时。无法识别的错误仍然使用通用聊天副本；检查网关日志和存储的错误以进行诊断。

Ordinary OpenAI Responses failures log one `provider-error` warning with available code, type,
and provider `requestId` metadata. Correlation with the originating model call
uses `clientRequestId` when the provider supplies its own request ID. Missing
fields and provider prose, request bodies, and response bodies are omitted.
Same-model retry scheduling is logged at `debug`; exhausted retries produce an
explicit error. Generic secret-egress request audit lines, including refusals,
stay at `debug`. Structured `secret.egress` events still count every outcome,
and certificate failures retain their actionable warning.

当回复调度在部分回复或采用的回合后消耗抛出的错误时，其终端 `message.dispatch.completed` 和 `message.processed` 诊断保留失败结果、标识符和计时。在默认 `info` 文件级别和不太详细的级别（包括来自诊断订阅者和遥测导出的文件级别）省略了额外的自由格式原因。

要在事件的 `error` 字段中收集该原因，请启用 `diagnostics.enabled` 并将有效的 **file** `logging.level` 设置为 `debug` 或 `trace`。现有的 `OPENCLAW_LOG_LEVEL` 和 `--log-level` 覆盖适用； `logging.consoleLevel` 或 `--verbose` 单独不能启用它。聊天通知保持通用。

该原因使用强制内置凭据编辑加上 `logging.redactPatterns`，然后上限为 2,048 个 UTF-16 代码单元，而无需拆分代理对。密文并不能保证删除任意私有文本：调试原因仍然可以包含提供者或用户内容。将调试日志和遥测视为敏感，诊断后返回`info`。

响应输出身份冲突记录事件类型、输出位置、预期和观察到的项目类型以及工具调用是否完成，而不记录项目 ID 或响应内容。当失败的响应没有产生可见文本或完成的工具调用并且其请求仅启用客户端执行的功能工具时，OpenClaw 使用现有的有界会话重试策略。继续会保留较早的工具结果，因此不会重播那些已完成的操作。输出后或与提供商托管的工具之间的冲突仍然存在；在继续之前检查之前的结果。即使后来的快照将其清除，先前发出的文本仍保留终端状态。自动恢复需要成功完成响应且无拒绝；该终端之前的冲突无法重试，因为最终结果未知。失败或不完整的终端响应（包括内容过滤）无法通过身份恢复来覆盖。每次尝试都会执行身份检查。

当 OpenAI 响应切断 `max_output_tokens` 处的工具调用时，嵌入式运行程序可以在早期工具稳定后在同一运行中继续一次。它会附加一个运行时脚本通知，在 ID 可用时识别未完成的调用，并指示模型将工作拆分为更小的工具调用。不完整的调用不会被执行，已完成的工具结果仍然可用，并且早期的记录条目不变。第二次截断结束运行，并显示现有的未完成工具调用警告。传输错误日志包括列入许可名单的不完整原因，没有原始提供商文本；内容过滤和未识别的不完整响应保留其现有的失败行为。

工作线程消息大小故障与模型上下文窗口限制是分开的。使用较小的响应重试或在网关上继续。如果工作线程无法保留模型的延续数据，请在网关上重试之前停止或回收它。早期的工具操作可能已经完成，因此请在重复之前检查其结果。

### <a id="targeted-model-transport-diagnostics"></a> 定向模型传输诊断

OpenAI Responses transport failures retain structured status, code, type, and
error/cause names. When the active request signal was aborted, `abortReason`
identifies OpenClaw-owned causes with fixed labels: `idle_timeout`, `no_progress`,
`first_event_timeout`, `request_deadline`, `session_watchdog`, `restart`,
`superseded`, or `caller_abort`. Unclassified caller cancellation uses
`caller_abort`. Provider error messages and arbitrary abort-reason text are never
logged because they can contain prompt or tool content. Headers and request or
response bodies are also omitted.

提示缓存历史警告标识第一个更改的消息和有界字段路径，例如 `content[0].thinkingSignature` 或 `content[0].arguments`。它们不报告消息内容、参数值或签名字节。未知的扩展键显示为 `other`；超出保留诊断前缀的块显示为 `content[remaining]`。历史警告可识别已更改的模型上下文；它并不能单独证明为什么提供商的缓存读取令牌会丢失。

在调试提供方调用时，请使用定向环境标志，而不是把所有日志都提升到 `debug`：

```bash
OPENCLAW_DEBUG_MODEL_TRANSPORT=1 openclaw gateway
OPENCLAW_DEBUG_MODEL_PAYLOAD=tools OPENCLAW_DEBUG_SSE=events openclaw gateway
```

可用标志：

- `OPENCLAW_DEBUG_MODEL_TRANSPORT=1`：在 `info` 级别输出请求开始、获取响应、SDK 头、首个流式事件、流完成和传输错误。
- `OPENCLAW_DEBUG_MODEL_PAYLOAD=summary`：在模型请求日志中包含有界的请求载荷摘要。
- `OPENCLAW_DEBUG_MODEL_PAYLOAD=tools`：在载荷摘要中包含所有面向模型的工具名称。
- `OPENCLAW_DEBUG_MODEL_PAYLOAD=full-redacted`：包含已脱敏、已截断的 JSON 载荷快照。仅在调试时使用；机密信息会被脱敏，但提示词和消息文本可能仍会保留。
- `OPENCLAW_DEBUG_SSE=events`：输出首个事件和流完成时间。
- `OPENCLAW_DEBUG_SSE=peek`：还在支持有效负载查看的传输上发出前五个经过编辑的 SSE 事件有效负载，每个事件都有上限。响应传输仍然仅包含元数据。
- `OPENCLAW_DEBUG_CODE_MODE=1`：发出代码模式模型表面诊断，包括有界激活事实、最终可见表面以及由于代码模式拥有工具表面而过滤的提供者本机工具的名称。

这些标志通过正常的 OpenClaw 日志记录进行记录，因此 `openclaw logs --follow` 和 Control UI 日志选项卡会显示它们。为了向后兼容，`OPENCLAW_DEBUG_CODE_MODE` 还将通用模型传输诊断提升为 `info`；仅当启用该标志时，才会发出专用代码模式诊断。

`[model-fetch]` start and response metadata (provider, API, model, status,
latency, and request fields such as method, URL, timeout, proxy, and policy)
uses `debug` by default. Responses with a non-2xx status remain at `info`,
and transport failures remain warnings.
HTTP `400` records also include a bounded, credential-redacted `providerError`
from the provider's JSON error message when available. This distinguishes request
validation failures from upstream credit failures that use the same status code.
Diagnostics read at most 16 KiB with a one-second deadline; the SDK still receives
the original response body.
`[model-fetch]` and `[responses]` report caller-signaled `AbortError` as `aborted`
at `debug` (or `info` with the targeted flags), rather than as provider failures.
The requesting layer owns the final cancellation or timeout outcome; an SDK can
also abort its fetch when its own deadline expires. Explicit `TimeoutError`
reasons and failures without a caller abort remain warnings.
Elapsed time includes local-service preparation and waiting for response headers,
but excludes streaming the response body. The targeted debug flags above promote
start and fast successful response metadata to `info` when troubleshooting.

Embedded model requests attach the raw `sessionKey`, `runId`, numbered
`requestId`, and `requestNumber` to fetch and transport logs. When a failure
also includes a provider `requestId`, the local identifier is labeled
`clientRequestId`. String identifiers
use lossless JSON escaping so control characters cannot forge log lines; their
values are not redacted. The request sequence
continues across same-run retries. Fetch response logs include the HTTP
`httpRequestId` when supplied by the provider. Responses SSE and WebSocket
`stream_start` / `stream_done` logs record the actual requested tier and
`max_output_tokens`; completion also records the response ID, served tier,
provider-reported output and reasoning token counts, stream duration, total
request elapsed time, and terminal/incomplete reason. Unknown usage stays
`unknown`, not zero. These metadata fields contain no prompt or response text;
raw identifiers are retained locally and follow normal redaction at log egress.

当 Anthropic 报告从重播中删除无效思维时，`[anthropic] replayed thinking dropped: N block(s)` 是一个警告。它包括不匹配的原因和最多五个受影响的消息路径，而不是思考内容。不需要调试标志。

当 Anthropic 报告应用服务器端工具结果清除时，`[anthropic] server-side context edit: cleared N tool results (M input tokens)` 是信息级行。它仅包含计数，没有工具参数或结果内容，并且不需要调试标志。有关启用清除的路由和阈值，请参阅 [Session pruning](/concepts/session-pruning#direct-anthropic-api-key-requests)。

### <a id="trace-correlation"></a> Trace 关联

文件日志是 JSONL。当日志调用携带有效的诊断追踪上下文时， OpenClaw 会将追踪字段写为顶层 JSON 键（`traceId`、`spanId`、 `parentSpanId`、`traceFlags`），以便外部日志处理器可以将该行与 OTEL span 以及 provider 的 `traceparent` 传播关联起来。

Gateway HTTP 请求和 Gateway WebSocket 帧会建立一个内部请求追踪作用域。在该异步作用域内发出的日志和诊断事件，如果未传递显式追踪上下文， 则会继承请求追踪。Agent 运行和模型调用追踪会成为活动请求追踪的子级， 因此本地日志、诊断快照、OTEL spans，以及可信 provider 的 `traceparent` 头部都可以通过 `traceId` 关联起来，而无需记录原始请求或模型内容。

Talk 生命周期日志记录在启用 OpenTelemetry 日志导出时，也会流向 diagnostics-otel 日志导出， 并使用与文件日志相同的有界属性。请配置 `diagnostics.otel.logsExporter` 来选择 OTLP、stdout JSONL 或两者作为输出目标。

### <a id="chat-send-startup"></a> 聊天发送启动

The Gateway logs `slow chat send` when acknowledgement or startup takes at least
one second. `stage=request` ends at acknowledgement; `stage=startup` ends when
agent execution starts. `replyInitialization` covers inbound dispatch through
session preparation. `preparation` covers work before the prepared reply starts.
`run` covers the prepared reply, including its remaining runtime setup, until
diagnostics finish. Ordinary startup still stops accounting when agent execution
starts. A `stage=steer` send can await a whole prepared reply, so its `run` includes
that turn's execution time rather than charging it to `preparation`. A `stage=queued`
report stops at the existing queue-disposition boundary; later execution is excluded.
These consecutive phases do not double-count prepared-reply time. Structured phase
events use the same names, including `chat.send.run`.
Fast sends retain numeric phase timings without formatting a log message;
enabled diagnostic phase subscribers still receive their observations.

`detail.*` fields attribute those intervals using the existing reply and agent
preparation spans, without enabling timeline file logging. They include session
binding, cold transcript hydration, writer admission, snapshot reads, and commit,
alongside workspace, Git baseline, hooks, and embedded preparation when used.
`reply.session.writer` includes both queue waiting and `reply.session.initialize`;
their difference indicates the writer wait. Parent and child spans overlap and
must not be summed. Unfinished spans stop when that send's diagnostics finish;
ordinary startup therefore excludes later model and tool latency. Structured
`chat.send.detail.*` phase events use the same durations when diagnostics are enabled.

Before acknowledgement, `detail.persist.stage.*` separates pending-input resolution,
storage preparation, reads, authority preparation, message preparation, and durable
commit. `detail.persist.transcript.*` covers target selection, owner authority,
append, and transcript publication; `detail.persist.turn.*` further separates the
append's preparation, authority, message hook, commit, and completion waits.
`detail.session.actor.command.queue` measures the physical writer FIFO wait;
`execute` includes the command's `commit` and `publication` intervals. Commit
timing includes worker delivery, transaction admission, and durable settlement;
it is not an isolated fsync measurement. `detail.persist.resolveInput` identifies
input/media resolution, and `detail.session.inputActor.acquire` times actor acquisition.
These nested spans use the same request-owned diagnostics without logging input
bytes or enabling timeline files.

`detail.attempt.setup.*` checkpoints separate initialization, workspace preparation,
and finalization. Within `workspace`, `policy` and `policy_finalize` cover session
policy admission and revalidation; `baseline_wait` records only the time setup
blocks on the concurrently captured Git baseline. `mkdir`, `sandbox`, and `roots`
cover directory creation, sandbox preparation, and permission-root resolution.
The `sandbox.*` checkpoints further separate session selection, state-owner
admission, workspace selection, GitHub identity, pruning, workspace/skills layout,
mounts, registry reads, backend provisioning, browser setup, and finalization.
`sandbox.layout.*` separates workspace creation, skill imports, remote connections,
eligibility, and synchronization. These are fixed labels and monotonic elapsed
times, including failed preparation. Read siblings as consecutive phases and
parents as inclusive totals; do not add a parent to its children. Prompt-media
warnings beginning `Native image:` concern image-file access, not container-image
validation, and occur outside attempt setup.

`detail.attempt.system-prompt.runtime-and-references` covers concurrent runtime
and reference preparation. `detail.attempt.system-prompt.context` covers concurrent
tool context, project memory, and TTS preference preparation; its nested
`tool-context` span covers concurrent memory and watched-session reads. These
group durations include overlapping work, not separate timings for each read.

Within `detail.attempt.system-prompt.context`, `detail.project-memory.*`
separates runtime selection, dynamic imports, provider preparation, candidate
retrieval, authority checks, rendering, provider close, and final publication.
Legacy memory runtimes instead report `legacy.manager`, `legacy.candidates`, and
`legacy.render`. The native provider owners further report
`detail.memory.provider-open.*` (authority preparation, runtime lookup, opening,
revalidation, failed-open cleanup, and binding) and `detail.memory.provider-call.*` (authority
preparation, execution, and revalidation). Authority phases include waits for
pending audience publications; candidate execution includes the provider's own
storage and filtering work. These fixed labels contain no project keys or memory
content, and include failed or denied operations. Parent totals overlap their
children; the same provider phases can also occur during other memory operations.

Fresh managed sandbox projections also record fixed stages beneath
`sandbox.workspace_selection.prepare.reconcile`: template selection and cloning,
checkout packing, indexing and materialization, manifest scanning, publication,
and cleanup. `dependency.install` separates package installation from
`dependency.retire`, which includes removing the disposable builder before its
files can be published. A slow reconcile total can therefore reflect container
removal even after the installer has exited.

`detail.worktree.managed.*` and `detail.worktree.sandbox.*` carry the worktree
owner's recorded phase durations, including `templatePrepare`, `templateApply`,
`templateValidate`, `templateRetire`, `checkout`, `runtimeQuiesce`, `runtimeResume`,
and `unattributed`. Template retirement includes removing an obsolete generation;
it is separate from retiring a dependency builder. Runtime quiescence
and resume include pausing and unpausing sandbox writers around synchronization.
The top-level `worktree` interval can describe an
earlier managed checkout; it is not the sandbox work inside `attempt.setup`.
Use the matching `detail.worktree.sandbox` total when comparing setup with its
nested worktree preparation. Recorded worktree summaries appear when their owner
finishes; a preparation spanning acknowledgement is reported at completion.

### <a id="embedded-attempt-preparation"></a> 嵌入式尝试准备

`model-dispatch` 准备摘要通过历史清理、提供程序验证、历史窗口、上下文引擎组装（包括内存准备）、提示构建、提示投影和压缩预检扩展了 `stream-ready`。它在第一次提供程序调用时结束，包括需要时的压缩请求。这些是经过的检查点，而不是 CPU 测量值。

启用时间线日志记录后，`provider.request.serialized` 会在传输消耗这些字节之前标记本机请求正文编码的完成。其`runId`和`spanId`匹配`provider.request.started`；该间隙隔离了请求投影、工作线程准入以及提供者调用后的序列化。该标记并不断言套接字已发送字节。本地模拟提供者的请求到达可以在没有模型时间的情况下测量剩余的传输间隔。

嵌入式 `prep stages` 总结了两个工具准备间隔：

- `bundle-tools`：等待MCP/LSP准备、工具标准化和政策预测，在准备入场后进行测量。
- `tool-catalog`：同步目录构建，包括代码模式或启用时的工具搜索、模式投影和工具诊断。

`tool-preparation` 是来自前面的引导检查点的包容性检查点。它包括间隔、准备入场等待和剩余的引导工作。这些条目重叠：不要将它们相加或将它们解释为 CPU 时间。稍后的权限刷新不会附加初始准备条目。条件代码模式和工具搜索目录消息仍报告其原始 activation/compaction 事件。

较旧的摘要将等待 `code-mode` 或 `tool-search` 的捆绑收费，并使用 `bundle-tools` 进行稍后的簿记检查点。这些名称不提供与更正的跨度相同的时序边界。

摘要保留其现有的身份字段和警告阈值：总共十秒或任何记录阶段五秒；更快的摘要使用跟踪日志记录。缺少摘要并不能证明准备工作已立即完成。

### <a id="session-catalog-provider-waits"></a> Session 目录提供者等待

启用过程诊断后，`gateway/session-catalog` 记录器会记录 `slow session catalog provider list` 至少一秒后稳定的尝试。 `admissionWaitMs` 记录初始提供者准入等待。 `providerElapsedMs` 跨越第一次提供者调用到最终逻辑结算，包括在逐步填充的步骤之间等待。 `completionDelayMs` 在最终结算和队列释放后开始。网关的早期操作员启动队列是独立的。

`stepCount` counts admitted callbacks. `admittedStepMs` sums their elapsed time
through actual settlement, including authority checks, factory work, and I/O
waits. These fields are not an exact disjoint partition and do not measure CPU time.

`admitted` and `providerInvoked` distinguish an attempt that never entered the
queue's active slot from one that called the provider. Unreached intervals are
omitted. `outcome` reports the attempt's resolution or rejection;
`signalAborted` reports the signal independently and does not identify an error's
cause or prove that native work stopped. An active provider call or `next()` step
keeps its slot until its actual promise settles, including after cancellation.

`providerIdHash` 对最多 256 个 UTF-16 单元的提供商 ID 进行哈希处理；较长的 ID 会省略该字段。它支持关联，而不是匿名或授权。主机摘要仅计数返回的 gateway/node 类型、连接标志和错误存在，最多检查 512 个主机。 `returnedHostCount` 报告完整数组长度，`hostCountsComplete=false` 标记部分计数。不包含会话行、主机 ID、提供商标签、搜索文本或错误消息。

每个摘要都描述了底层提供者的尝试。缓存的和正在进行的关注者可以从该一次尝试中收到多个 RPC 响应。后来的 `waitUntil` 主机发布具有单独的生命周期，并且不包含在提供程序持续时间或返回主机计数中。该日志不能证明客户端已收到，也不能识别哪个本机操作速度较慢，也不能覆盖从未解决的尝试。缺失的记录并不能证明不存在摊位。

### <a id="codex-catalog-phases"></a> Codex 目录阶段

当启用过程诊断和警告级别日志记录时，同一 `gateway/session-catalog` 记录器会记录三个 Codex 摘要。每个摘要仅在其观察到的操作稳定并至少需要一秒钟后才会发出：

- `slow Codex catalog list phases` 涵盖了插件的列表操作。 `managedSnapshotMs`、`controlWaitSumMs`、`exclusionMarkSumMs`、`adoptionSumMs` 和 `mappingMs` 识别已达到的工作。计数包括 `localHostCount`、`controlPageCalls`、`exclusionMarkCalls` 和 `adoptionCalls`。当可选快照方法或存储不可用时，`managedSnapshotMs` 不存在。 `nodeRegistryCalls`和`nodeRegistryMs`测量现有节点注册表调用； `pairedNodeCalls`、`pairedNodeSettled` 和 `nodeWaitSumMs` 描述了列表达到的配对节点承诺。缓存计数器 `coldStarts`、`refreshStarts`、`freshHits`、`staleHits` 和 `pendingJoins` 区分新生产者、后台刷新、立即缓存传递和等待现有冷页的调用者。
- `slow Codex catalog page producer` 测量一个控制页计算。 `listOperationId` 在观察时识别其原始列表。 `origin` 是 `cold`、`refresh` 或 `uncached`。 `controlRequestCalls` 对输入的控制请求进行计数； `inclusiveControlRequestWaitMs` 将其经过的等待时间相加，`inclusiveControlRequestWaitMaxMs` 报告最长的等待时间。 `postResponseMs` 涵盖后续出处检查和页面投影。 `provenanceChecks`、`provenanceCacheHits`、`provenanceReadCalls` 和 `provenanceMs` 描述现有的来源路径。 `provenanceReadCalls` 计算对元数据读取器的调用，而不是文件系统读取系统调用或块。到达 `stopReason` 后，为 `exhausted`、`limit` 或 `page-bound`。
- `slow Codex catalog cache wait` 测量等待挂起的冷页的调用者。 `producerOperationId` 将其链接到观察到的生产者； `listOperationId` 链接可用的周围列表。 `producerObserved=false`表示生产者的诊断身份不可用，而不是不存在生产者。

页面生成器摘要还累积现有控制阶段转换所经过的时间。重复的阶段（包括选择重试）和多个控制调用会导致相同的页面总数。仅当摘要发出时，每个总计才会四舍五入。不存在未达到的阶段；达到的阶段可能报告零毫秒。

拒绝控制调用可以添加`controlFailurePhase`和`controlFailureCategory`。故障阶段使用相同的逻辑边界：

| Control相    | 经过场            | 边界                                                                                                                         |
| ---------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `load-control`   | `controlLoadMs`          | 在请求所有者报告其第一阶段之前加载并进入控制模块。                                        |
| `prepare`        | `controlPrepareMs`       | 收购或客户 API 进入之前的选项、防护、导入或 argument/budget 评估。                                  |
| `acquire-client` | `controlAcquireClientMs` | 共享客户端选择、进程注册准备、可能的启动、身份验证、初始化和准备。      |
| `client-request` | `controlClientRequestMs` | 调用客户端API；准备状态、共享本机请求等待、重试和调用者继续仍然可以在其中发生。 |
| `release-client` | `controlReleaseClientMs` | 合乎逻辑的租约释放或清理，包括清理后的较晚期限决定。这不是物理过程退出的证明。 |

这些是调用者观察到的间隔，当控件调用报告失败或关闭时冻结。它们排除了外部超时后继续进行的基础工作。对已固定连接的调用可以省略获取和释放，因为周围的引脚拥有这些操作。 Setup/settlement 间隙和舍入意味着阶段总数不需要完全等于包含等待。

类别为 `deadline-observed`、`scoped-rejection`、`rpc-method-unavailable`（键入 RPC 错误代码 `-32601`）、`rpc-error` 或 `other`。它们使用现有的所有者决策和键入的错误，而不复制异常消息、堆栈、响应数据或任意错误代码。普通启动、传输和其他未分类错误仍然存​​在 `other`；该类别未确定其原因。公共不可用主机消息仍处于清理状态。

成功的清理会保留早期错误的阶段，除非外部请求所有者遵守其截止日期。对于 `deadline-observed`，该阶段是稍后决策的活动阶段，即使清理刚刚完成。例如，`release-client/deadline-observed` 可以在调用客户端 API 之前跟踪预算耗尽；它并不能证明清理工作导致了截止日期。替换请求错误报告 `release-client` 的清理错误。内部处理的重试和成功的请求不会发布失败字段，并且后期回调无法覆盖已确定的观察结果。

这些字段不能证明本机请求已写入、本机进程失败或响应已到达客户端。在控制调用拒绝后，包含列表可以解析为不可用的主机。

`operationId` 对于 `diagnosticEpoch`、PID 和线程来说是本地的。它不是会话、本机请求或审核执行身份。一个生产者可以为多个服务员提供服务，并且在列表返回后可以继续进行陈旧的刷新。 `outcome=resolved`表示观察到的操作返回；已解析的列表可以包括断开连接或出错的主机。

所有计时都是经过的时间，包括异步等待。包含的控制请求间隔及其逻辑阶段总计不会隔离物理请求写入、线路延迟或本机 CPU，并且不能证明本机进程已停止。多个调用者可能正在等待相同的底层工作。来源时间包含在响应后时间中，并且主机工作可以重叠，因此总和不需要划分列表的经过时间。 `nodeWaitSumMs` 对现有配对节点承诺等待进行求和；它不是一个不相交的节点阶段或本机完成的证明。如果在子承诺未解决时列表关闭，则 `pairedNodeCalls` 可能会超过 `pairedNodeSettled` 并且总和是部分的。后来的主机出版物保留其单独的生命周期。未达到的时间被省略，而达到的阶段可能报告零毫秒。

跟踪器允许每个 JavaScript 运行时隔离最多 64 个活动诊断观察，并在这三个摘要中共享每个固定 60 秒窗口 60 条记录的预算。这些限制抑制了观察，而不是目录工作。每个记录的元数据上限为 28 个标量字段和 2 个 KiB（不包括记录器信封）。 `omittedObservations` 报告稍后发出的记录上的累积容量、速率或元数据限制抑制。窗口边界爆发仍然是可能的。禁用的诊断、日志记录级别、短暂的操作、未结算或日志记录失败也可能不会留下任何记录。

这些记录包含固定标签、计数、计时和诊断操作标识。它们省略了连接指纹、查询、光标、主页、路径、session/thread 标识符、标题、凭据和原始错误。现有的跟踪上下文可能会伴随日志；不会创建任何跟踪或审计身份。这些是普通的性能日志，不会更改 [ 审计收集 ](/gateway/audit)、授权、缓存行为或截止日期。即使内容捕获关闭，它们的清理属性也可能流经已启用的 [OpenTelemetry 日志导出器](/gateway/opentelemetry/privacy-and-trace-context)。丢失的原木并不能证明没有摊位。

### <a id="lifecycle-queue-waits"></a> 生命周期队列等待

When process diagnostics are enabled, the `sessions/lifecycle` logger emits
`session lifecycle queue waiting` once when a queue acquisition is still pending
after one second. It identifies the controller mutation queue or lifecycle
admission/settlement wait and samples an observed current holder at that instant.
The holder can have changed since the waiter entered the queue. A delayed timer that runs after acquisition emits no
holder sample.

`operationId` and `holderOperationId` identify diagnostic operation instances
within `diagnosticEpoch`, PID and thread. Operations use the fixed boundary
labels `lifecycle`, `mutation` and `compaction`. Mutations also include the bounded
`mutationKind` (for example, `create`, `delete`, or `worktree-cleanup`);
queue samples include `holderMutationKind`. Existing request traces appear in `operationTraceId`/`operationSpanId`
and separate `holderTraceId`/`holderSpanId` fields when present. Missing trace
fields remain unknown; no new trace or audit execution identity is created.

`identityHash` 是已经标准化的 store/session 身份的加盐摘要。它仅在同一 JavaScript 运行时隔离和诊断时期内关联。原始会话密钥和路径被省略。摘要是操作相关性，而不是匿名或授权证据。两条记录均包括 `sessionScopeHash`（第一个标准化身份的加盐摘要）和 `identityCount`。对于批次，此名称指定一个范围，而不是每个受影响的会话。 `holderSessionScopeHash` 为当前持有者标识相同的范围。不会记录会话标题、记录内容、存储库名称或原始身份。

`slow session lifecycle operation` records serialized mutations and compactions
taking at least one second through their actual owner release. Lifecycle effects
can span an entire agent turn, so their elapsed time alone is not a warning:
they are reported only after spending at least one second in a queue themselves
or being observed as the holder by a queue-waiting diagnostic. This observation
still counts if the warning budget suppresses the queue-waiting record. It separates
`mutationQueueWaitMs`, `lifecycleQueueWaitMs`, `completionDelayMs` and
`phaseDurationsMs.prepare`, `.run` and `.finalize`. The holder's current
`holderPhase` can also identify activation, admission or release work. A
`lifecycle` operation includes admission, validation, the store-writer barrier
and the acquired effect lifetime. Mutation timing includes the wait for captured
turns, claims and effects before its body runs. A holder can remain unknown while
a mutation waits for a turn or claim; an effect sample names only an effect whose
settlement that mutation is actually awaiting. `completionDelayMs` measures
synchronous owner-release cleanup after the callback settles. A
caller can cancel before all of its queued work unwinds; `signalAborted`
reports the signal without claiming that the holder has released.

Subagent-kill mutations also report `subphaseDurationsMs` for awaited caller facts,
caller Stop hooks, descendant discovery, durable kill intent, admission draining, runtime loading,
registry settlement and obligation retirement, prefixed with `prepare.` or `run.`.
These durations include rejected waits and accumulate repeated waits; they exclude
each operation's synchronous work before returning its promise. Registry settlement
includes its persistence and session cleanup bookkeeping. The joins for raw source
settlement and child-command process cleanup occur after the mutation and are not included.
The subphase totals therefore need not equal the enclosing phase durations.

The tracker preserves outer ownership across reentrant work and retires a
holder only when its actual callback exits and the owner releases custody. Its
metadata follows existing controller mutations and effects; it does not create
another execution queue. Per runtime isolate, it retains at most 128 holder descriptors and 32 one-shot
wait timers, and emits at most 60 records per minute. The mutation owner
explicitly distinguishes reentry, so unobserved outer mutation holders stay
unknown at capacity or after enablement. `omittedObservations` on a later record
reports suppressed observations; missing records never prove no wait.

Controller transition records use `session controller phase` on the `diagnostic`
logger at `info` level in the structured file log only, with the same process
diagnostics gate. They omit console output because the message alone does not
identify the phase or status. Slow lifecycle warnings remain on the console.
Session, source and priority-source identities are salted digests, and reasons
are fixed labels.
These records have a separate 60-record-per-minute budget so transition traffic
cannot suppress the slow warnings above. Their `omittedObservations` count applies
to phase records independently.

经过的时间间隔可以包括异步等待和嵌套工作，因此阶段和队列总计不需要形成不相交的分区。`isMainThread=true`标识发出线程；沿着`.run`间隔不会建立事件循环阻塞。将其与事件循环延迟或CPU归因于停顿之前的配置文件。生命周期准入之前的工作（包括请求预检）不在这些时间间隔内。持有者样本标识谁在采样时刻拥有该队列，而不是每个前任负责整个等待或消耗了哪些工作CPU。这些是普通的性能日志。他们不使用或改变[审核身份](/gateway/audit)、决定、保留、主要归属或承认权限。

### <a id="worker-pool-capacity"></a> 工作池容量

网关`status`响应包括`workerPools.transcriptReconciliation`和`workerPools.modelCatalog`。每个报告来自池所有者的 `maxWorkers`、`workers`、`workersCreated`、`activeTasks` 和 `pendingTasks`。两个网关池一次接纳一名工作人员。待处理的任务包括排队的和正在执行的工作；创建计数属于当前池生命周期。 `workerPools.modelCatalog` 还报告 `workerFailures`：自网关启动以来有多少模型目录工作器失败（内存不足、退出或超时）。发生故障的池被替换，因此该计数在替换后仍然存在。每次故障发生时还会记录一个 `model catalog worker failed` 警告，其中包含工作线程的原因以及要在新工作线程上重新发布的代理目录数量。空闲时退出的worker会立即被统计并记录；下一个目录请求将取代它。关闭和插件停用不计算在内。启动跟踪的 `memory.ready` 记录还包括这些池计数。

这些数字描述了工人和任务的数量。进程 RSS 包括每个隔离和本机分配； Node 的进程堆标志可以覆盖工作线程请求的堆限制。将内存增长归因于特定工作人员时，请使用构造函数或每个隔离测量。

### <a id="slow-git-content-reads"></a> Git 内容读取缓慢

启用进程诊断和信息级日志记录后，`git/worker` 在持续至少一秒的 diff、diff-baseline 或 PR 分支事实操作后发出 `slow Git content read`。日志消息包含与结构化文件日志相同的字段。每分钟记录限制为 60 条。

`operation` identifies the caller family. `checkoutId` is a truncated SHA-256 of
the absolute checkout path; linked checkouts have different IDs. `checkoutClass`
is `managed` when the caller supplies managed-index ownership, otherwise
`unspecified`. Paths, refs, command arguments, and output contents are not logged.
For `checkout.diff`, `scope` distinguishes `all`, `uncommitted`, and `commit`;
`summaryOnly` distinguishes summary polling from full patch requests. These
fields describe the admitted request without inspecting the checkout again.

`workerQueueWaitMs` 测量准入等待（如果从未调度则为空）。 `firstHostRequestMs` 包括在第一个主机请求之前等待加上工作程序启动和工作。 `workerMs` 涵盖后续的worker和host工作； `settlementMs` 涵盖最终清理。 `summedGitQueueWaitMs` 测量等待共享内容处理槽，而 `summedGitWallMs` 则对包括处理结算在内的命令执行进行求和。并发命令重叠，因此它们的总和可能超过操作持续时间；这些是墙上时间，而不是 CPU 时间。

`gitCommandCount` 计算启动的主机命令请求，而不是 Git 自己的子进程。 `gitStdoutBytes` 和 `gitStderrBytes` 计算捕获的字节数，不包括任何截断的输出。 `gitTimeoutCount` 统计返回的超时； `slowestGitCommand` 记录最长命令的白名单名称、适用时的差异模式、持续时间和终止。命令超时后，操作可以成功返回，因为可选统计信息会回退到未知。工件和维护操作有助于聚合 Git 工作线程指标，但不会发出此日志。

### <a id="slow-worktree-cleanup"></a> 工作树清理速度慢

启用进程诊断和信息级日志记录后，两个子系统会在返回或抛出后记录至少持续一秒的操作：

- `agents/worktrees`：`slow managed worktree removal` 通过分配租赁结算来衡量拆除。 `admissionMs` 涵盖删除回调开始之前的获取尝试、退避、设置和调度。 `bodyMs` 涵盖该回调； `finalizeMs` 涵盖排水、最终权限检查、租赁释放和竣工交付。创建和恢复操作不会发出此记录。
- `git/ref-mutation`：`slow Git ref mutation` 测量共享 Git-ref 队列操作。 `resolveMs` 涵盖公共目录解析； `queueWaitMs`涵盖了从入队到回调进入的时间； `queuedOperationMs`涵盖其结算的回调和交割。它可以包含多个 Git 命令，并且不识别队列持有者或每个前任者。

删除还记录了 `bodyMs` 内部达到的阶段：

- `preparationMs`：权限和删除声明检查、存储库重新绑定以及工作树锁定检查或解锁。
- `snapshotMs`：快照准备和发布，包括配置文件捕获和快照失败清理。
- `checkoutRemovalMs`：通过结果验证进行删除准入检查和物理 Git 工作树删除。
- `bodyFinalizeMs`：分支删除、修剪、空父清理、注册表最终确定或失败后的删除声明清理。这与`finalizeMs`，它衡量分配租赁包装器的最终结算。

不存在未达到的阶段；达到的阶段可以报告零毫秒。异常会关闭活动阶段并包括 `bodyFinalizeMs` 中的声明清理。这些字段细分了承认的主体，而不是单独的 Git 命令或 CPU 工作。他们使用相同的完成记录和费率预算。

两条记录均包括以整数毫秒为单位的 `durationMs`、`callbackEntered` 和 `outcome`（`returned` 或 `threw`）。从未进入其回调的删除将所有经过的时间报告为 `admissionMs` 并忽略 `bodyMs` 和 `finalizeMs`。 Git 目录解析失败报告 `resolveMs` 并忽略未到达的队列和操作持续时间。阶段持续时间在舍入之前划分每个记录的间隔。这些间隔包括异步等待：准入不是纯粹的锁等待，排队操作时间不是子进程 CPU 时间。它们嵌套在更广泛的操作中，例如会话补丁 `worktreeCleanup`；不要将嵌套持续时间添加到封闭的总计中。

每个子系统都有单独的固定预算，即每个 JavaScript 运行时隔离每 60 秒窗口 60 条记录。跨窗口边界的爆发仍然是可能的。 `omittedObservations` 在下一个发出的记录上报告抑制的记录，然后重置。挂起的操作在解决之前不会发出任何信号；禁用的诊断、日志级别、阈值和预算也可能不会留下任何记录。丢失的记录并不能证明没有延误。

添加的字段是固定标量计时、结果、计数、`pid`、`threadId` 和 `isMainThread`。它们省略了存储库路径、引用、参数、原始错误和命令输出。记录保留现有的有效诊断跟踪（如果可用）；它们不会创建任何跟踪、操作身份或私有身份哈希。使用跟踪关联嵌套记录，而不将经过的时间视为 CPU 归因。这些诊断在不改变其排序或完成行为的情况下测量清理情况。

### <a id="slow-agent-database-opens"></a> 缓慢的代理数据库打开

Foreground Gateway startup reports a bounded set of `startup phase` records even
without opt-in tracing. CLI records identify entry-module loading, environment
selection, command imports, and state preparation before `loading configuration`.
Bootstrap subphases separate config-guard imports, config and database admission,
plugin metadata, payload verification, and lease acquisition. Gateway records
separate maintenance work, listener binding, plugin loading and attachment, worker
startup, model preparation, channel startup, and restored subagent activation.
Measured phases log both their start and elapsed
duration; `total` is elapsed time from process startup (or the current in-process
restart). These are wall times, including asynchronous waits, not CPU measurements.
Nested durations overlap their parent phases; do not add them to the parent total.
Plugin service starts taking at least 250 ms always log one compact
`sidecars.plugin-services.<plugin>.<service>` span with elapsed time and a
`success` or `failure` outcome, even without opt-in tracing. Plugin and service IDs
use encoded diagnostic segments; the record contains no service payload or error text.
Set `OPENCLAW_GATEWAY_STARTUP_TRACE=1` for the complete breakdown and per-plugin
import and registration timings. `cli.main.gateway-run-select-environment-imports`
separates the environment selector's module imports from its work;
`cli.environment.*` breaks down trusted dotenv loading, config reads, validation,
and recovery inside that work. These steps also appear in `process.bootstrap`.
For external plugins, `modulePreparationMs` measures awaited source acquisition
inside `loadMs`; it is not additional time to add to that total.

桌面权限缩小和会话身份检查仍保留在其所需的准入路径上。转录投影修复、孤儿结算、通道维护、配对诊断和恢复子代理激活在准备就绪后运行。退役的插件捕获加入现有的就绪后空闲清理。历史读取在需要时使用成绩单所有者的有限按需修复。孤立状态及其失败接收在数据库工作线程中一起解决，并在提交之前检查当前运行所有权。这些计划更改不会更改存储格式或需要更新迁移。每个CLI准入通证共享一个只读状态快照，并在现场守卫和写入之前释放它；获得预备租约仍会开启新的旅程。

当持久数据库打开至少需要一秒时，`slow OpenClaw agent database open` 警告包括 `phaseDurationsMs`：

| 阶段           | 包括工作                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| `open`          | 权限、处理驱逐以及打开连接。                                               |
| `validation`    | 完整性、版本和所有者检查，包括异步准入期间的工作线程等待和重新验证。 |
| `configuration` | 连接和 WAL 设置。                                                                            |
| `schema`        | 需要时进行架构初始化或收敛。                                                       |
| `registration`  | 验证后驱逐和权限、清理设置和共享状态注册。                 |

整数毫秒持续时间分区 `elapsedMs`，在租约获取后使用单调时钟测量。实时缓存命中保持安静。这些是经过的持续时间，包括异步等待，而不是 CPU 时间或主事件循环在整个时间间隔内被阻止的证明。

结构化警告还包括 `pid`、Node 的 `threadId` 以及用于发出警告的开场者的 `isMainThread`。检查每个`openclaw logs --json`事件的原始`raw`记录；警告级别控制台文本还以 `key=value` 对形式携带这些字段。主线程上的开启程序可能已等待完整性工作线程，因此这些字段无法识别执行每个阶段的线程。 `admissionMode`记录实际的`sync`或`async`打开的驱动程序。异步准入卸载了其初始完整性检查；恢复验证和修复仍然可以在开启器上运行。将进程ID与日志时间戳和当前进程关联起来； PID 退出后可以重复使用。

`integrityGateMs` 涵盖通过准入重新验证和恢复进行的初始完整性检查。当驱动程序测量其同步完整性和外键回调时，`integrityCheckSyncMs` 报告回调的已用时间，`integrityOutsideCheckMs` 报告剩余的门时间。两个整数字段分区`integrityGateMs`；其余部分包括准入、IPC、调度和重新验证，而不仅仅是父队列等待。这些是墙持续时间，而不是 CPU 时间。回收Worker可以在其`admissionMode`为`async`时报告此同步检查。异步子进程检查会使这两个字段都不存在，因为其父进程本身无法测量回调。

SQLite 回收当工人的联合操作至少需要一秒时，他们也会在 `warn` 发出 `slow SQLite reclamation Worker operation`。该记录在解决了工人结果或本机退出和家长入场解决后发出。它包括父级的`pid`，`threadId`和`isMainThread`，实际的Node `workerThreadId`，`reclamationKind`，`elapsedMs`，终端`outcome`（`resolved`或`rejected`） 和 `exitCode`。计时从进入存档工作队列后开始，包括启动、验证、准入等待、工作和清理。它不会测量 CPU 时间、隔离验证阶段或确定发出父线程被阻止。因此，短写部分可以保持安静，而整个操作警告暴露了它们之间的缓慢准备。该记录继承现有的父跟踪（如果可用）。失败的保留回收操作还包括 `sessionIdHash`（针对一个会话时）、`error`（已编辑的消息和原因）和 `errorFrame`（第一个堆栈帧）。这些故障甚至会在一秒内发出一个警告，名为 `SQLite reclamation Worker failed`；较慢的故障使用现有的缓慢操作警告。在提交之前更新的会话写入取代的自动维护不是 Worker 故障：写入安静窗口后维护重试，并且快速取代的 Worker 在调试级别记录 `SQLite reclamation Worker superseded by newer inputs`。会话标识符使用与其他会话 SQLite 诊断相同的哈希值；失败字段经过编辑，每个字段限制为 2,048 个字符。冷存储操作使用相同的警告，将 `reclamationKind` 设置为 `cold-batch`（存档或外部化）、`cold-maintain`（回收空闲页面）或 `cold-restore`（恢复副本）。他们的作者警告具有相同的工人身份和编号的准入字段。

### State lease renewal failures

The `state/lease` logger warns on the first non-loss failure of a parent-scheduled
state lease renewal. It includes the lease scope, key, attempt number, and error
name and codes, without error messages, stacks, or database paths. Further failures
are counted until the lease timer closes or expires.

`state lease expired` warnings and the loss error distinguish a renewal still
pending (with its start time and age), the last renewal failing (with its attempt
and error classification), and no renewal attempted since the last committed
expiry (with the age of that successful commit). Each expiry warning includes
the failure count. A pending request identifies an unsettled actor operation;
it does not establish which actor phase is blocked. Lease durations, retries,
and ownership checks are unchanged.

### <a id="sqlite-transaction-timing"></a> SQLite 交易时序

`sqlite/transaction` 警告 `slow SQLite transaction hold`、`slow SQLite transaction step` 和 `SQLite transaction lock wait failed` 包括 `database`、`operation`、`pid`、Node 的 `threadId` 和`isMainThread` 为执行事务的线程。显式标签优先；否则，诊断将使用本机数据库路径和当前的 Worker 操作。内存数据库是`:memory:`，退休句柄是`unavailable`，没有操作上下文的调用者是`unlabeled`。保留警告还包括 `mode`（`deferred` 或 `immediate`）。检查`openclaw logs --json`中的原始`raw`记录，以区分主线程和共享同一进程的Workers。 `async: false` 描述同步事务助手；它不识别线程。

保持时间从`BEGIN`成功后开始，包括同步回调、结果检查、提交或回滚。它不包括数据库打开和开始步骤。主机准入在交易计数内等待其持有；重叠的延迟读持有并不能确定多个写入者持有锁定。成功的开始和提交步骤计时包括本机执行、存储工作和调度延迟；他们不建立锁争用。单独的 `SQLite transaction lock wait failed` 警告标识捕获的 SQLite 锁定错误。这些经过的持续时间不会测量 SQL CPU 时间或建立与附近请求的因果链接。

保持警告将回调标记为 `callbackKind: "application-transaction"`：OpenClaw 的交易主体，而不是 SQLite 繁忙处理程序或 SQL 函数。 `phases.databaseAdmissionWaitMs` 测量与主机的同步元数据交换，与 `hostAdmissionWaitMs` 中的权限等待分开。 COMMIT 期间的元数据等待属于此字段，并且从保留的 `commitMs` 中排除。旧版 `sqlMs` 字段不包括等待时间和提交时间，但包括 SQL 语句之间的 JavaScript。默认 1,000 毫秒日志记录阈值不会建立一秒超时。

授权回收或冷存储提交后，较旧的构建报告 `session.reclamation.commit-settlement` 用于父端同步 SQLite 检查。现在，父级在检查实时权限后自动接受提交，并异步等待结算，无需该检查或其锁定等待。

Hot transcript reads identify their purpose in `operation`: `session transcript
<purpose> read`, where `<purpose>` is `identity`, `header`, `tail`, `incremental`,
`checkpoint`, `events`, `raw rows`, `storage rows`, or `match`. These fixed labels
distinguish readers without retaining session IDs or transcript content. Nested
reads remain part of the outer transaction's timing; older warnings use the
generic `session transcript hot read` label.

`session branch summaries read` 涵盖快照读取和分支摘要计算。存储的会话在后台 Worker 中执行此工作；隐身会话使用其进程持有的数据库。缓存命中不执行此扫描。

立即 `BEGIN` 警告还包括 `beginAdmission`：`nativeAttempts` 计算实际本机 `BEGIN IMMEDIATE` 调用，`nativeMs` 测量这些调用； `serviceCalls` 对同步准入服务回调进行计数，`serviceMs` 对其进行测量。服务回调可能找不到任何工作，因此其计数并不意味着回收已被授权。失败的尝试和抛出回调保留其部分测量值。延期的`BEGIN`和`COMMIT`没有细分。

这些字段使用与未更改的 `elapsedMs` 总数相同的挂钟。本机时间不包括繁忙超时配置和恢复；其他簿记可以留下余数。一个服务可以同步加入另一个事务，该事务的时间已经包含在外部`serviceMs`中；不要将嵌套警告添加在一起。该故障未识别 CPU 时间或物理锁持有者。

### <a id="sqlite-session-writes"></a> SQLite 会话写入

当总运行时间达到 1000 ms 时，`session-sqlite` 子系统会发出 `slow SQLite session write`，当写入失败时，会发出 `SQLite session write failed`。这两个警告都包含 `operation`，这是一组固定语义操作名称中的标签，用于标识拥有 SQLite 编写器通道的回调。

计时字段将经过的时间间隔分为：

- `queueWaitMs`：等待进入写入通道的时间。
- `writerExecutionMs`：所属回调的持续时间，包括异步等待。
- `completionDelayMs`：回调完成和调用者恢复之间的时间。

当排队回调开始和结束时，这些字段可用； `elapsedMs` 记录总持续时间。警告的控制台行具有与 `key=value` 对相同的字段； `openclaw logs --json` 显示原始 `raw` 记录。

当 `queueWaitMs + writerExecutionMs` 达到 1000 毫秒时，即使执行本身很快，`slow agent database reservation` 也会覆盖直接、工作线程和有序读取预留。仅完成延迟不会触发此警告。当写入器在入队时持有通道时，`blockingOperation` 和可选的 `blockingCaller` 会识别该持有者； `blockingWorkerOperations` 列出其绑定的 Worker 操作标签。这是在排队时观察到的持有者，而不是队列中前面的每个写入者的详细信息。可重入借用不会发出第二次保留警告。低于阈值时不会发出预订警告。

Prometheus 已经公开了带有 `kind="sqlite_writer"` 和有界 `request_class` 标签的 `openclaw_worker_queue_wait_seconds`。它测量 Worker 请求排队到分派的时间；在该队列之前的外部预留等待在预留警告中可见，而不是在该工作线程直方图中可见。

使用 `operation` 定位所属代码路径。它不会识别特定的 SQL 语句、测量 CPU 时间或锁争用，也不会确定附近的 RPC 导致了延迟。较旧的记录可能缺少 `operation`；不要从相邻的日志消息中推断出它。

`session.reclamation.worker-commit` 标记每个编号的 Worker 写入许可，而不仅仅是其最终提交。 `reclamationAdmissionId` 是实际请求 ID，范围为该 Worker 和进程。 `reclamationAdmissionReleaseCause` 记录观察到的 `worker-release` 消息或 `worker-exit` 事件。它不会推断 initial/final 阶段或证明成功提交或清理。早期故障可能会导致释放原因不存在，因为尚未观察到这两个事件。

对于 `session.lifecycle.artifacts-prepare`，相同的警告包括有界的 `artifactPreparation` 对象。 `admissionMode` 区分现有的缓存句柄和异步获取；当规划器收到该句柄时，`admissionMs` 停止。异步采集可能包括共享准入和完整性检查等待，因此它不是 CPU 测量。

其余毫秒字段分隔节点清单和选择 （`nodeInventoryMs`）、引用和条目删除计划 （`referencePlanningMs`）、孤立选择和计划 （`orphanPlanningMs`） 以及转录标记迭代 （`markerScanMs`）。孤儿计划不包括标记时间。在代理或前缀过滤、引用的 ID、选定的条目、输入的标记查询、消耗的标记行和删除计划之前对报告现有的 node/window 行进行计数。它们是观察到的结果计数，而不是 SQLite 内部行访问。不添加标识符、标记文本、转录内容或字节计数。 `completed: false` 标记准备失败时的部分观察结果；缺少的字段未完成。这些字段不会更改警告阈值或证明附近的请求导致了该工作。在测量的子相位之外进行舍入和工作可能会与 `writerExecutionMs` 产生差异；不要将该剩余部分分配给特定阶段。

对于 `session.history.archive-prune`，相同的缓慢或失败警告可以包含一个有界 `archivePruning` 对象。其 `trigger` 在呼叫站点记录：`initial`、`after-eviction` 或 `final`。它区分维护流程中的修剪过程；它不识别导致维护的请求。

该对象聚合整个修剪过程中的观察结果：

- `admissionMs`、`cachedAdmissions` 和 `asyncAdmissions` 测量数据库采集并对其观察到的模式进行计数。准入时间在回调进入或获取失败时结束，并且可以包括共享准入和完整性检查等待。在模式选择之前拒绝会增加准入时间，但不会增加任一模式计数。
- `checkpointMs`、`checkpointMaxMs` 和 `checkpointCalls` 报告总时间、最长呼叫和输入的呼叫。 `checkpointIncomplete` 计算返回 false 的调用，这可能意味着检查点繁忙或错误；它不识别锁持有者或区分这些结果。抛出的检查点会影响调用计数和时间，而不会增加 `checkpointIncomplete`。
- `vacuumMs`、`vacuumPasses` 和 `vacuumPagesRequested` 测量增量真空调用及其请求的页数。请求的页面不是已确认的回收页面。
- `queryMs` 涵盖现有存档存在、候选、未发布名称和空闲列表读取。 `rowDeletionMs` 涵盖存档行删除事务。
- `fileRemovalMs`、`removedFiles`、`missingFiles` 和 `failedRemovals` 报告现有文件删除结果。 `removedFiles` 统计成功的当前布局和旧版删除。 `missingFiles` 计算返回 `ENOENT` 的当前布局删除尝试。其他当前布局失败和所有不成功的遗留删除均计入 `failedRemovals`；旧版计数包括丢失的路径、非文件以及统计或删除失败。
- `measurementMs` 和 `measurements` 涵盖等待的磁盘使用情况测量尝试，包括测量 Worker、扫描和返回结果的故障和排队时间。 `legacyInventoryMs` 涵盖旧文件清单、过滤和排序。

所有持续时间均为挂机时间，包括异步等待，而不是 CPU 测量值。 `completed: false` 在剪枝抛出时保留部分观察结果；缺少阶段计时字段意味着未进入该阶段。 `completed: true`表示剪枝pass正常返回。它并不能证明每个检查点都完成了，每个清除都成功了，或者达到了高水位目标。四舍五入和未测量的工作可以留下相对于`writerExecutionMs`的余数； `checkpointMaxMs` 已包含在 `checkpointMs` 中。

这些字段重用现有操作，无需额外的存储读取、每个文件记录、路径、名称或内容。它们不会更改警告阈值、检查点模式或超时或存档保留行为。

### <a id="slow-reply-preparation"></a> 慢回复准备

在确认之前，`slow chat send` 报告请求至少需要一秒钟，包括 `sessions.create` 的第一轮。其 `detail.admission.*` 将工作准入和该准入内的验证分开。 `detail.persist.*` 字段将待处理的输入暂存、记录持久性和仪表板权限准备分开。这些固定标签不包含消息内容或会话标识符，并且不需要诊断标志。持续时间包括等待的工作：`admission.revalidate` 嵌套在 `admission.work` 内，因此它们的值不得加在一起或视为 SQLite 执行时间。

Admission subphases separate operator retention (`operator`), lifecycle preparation
through the session writer barrier (`lifecycle_prepare`), ACP metadata
(`acp_metadata`), placement preparation and refresh
(`placement_prepare`, `placement_refresh`), and current session/retry validation
(`current_session`). Lifecycle preparation includes agent admission checks and
queue waits; it is not a pure SQLite lock timer. These fields use the
`detail.admission.` prefix. Sends without restart-safe recovery skip the unused
transcript lifecycle-header read; current session and caller checks still run.
Restart-safe admission reuses the request's prepared session entry for ACP metadata.
Final `current_session` validation stays ordered; a changed lifecycle causes ACP metadata to be prepared
again before that validation repeats. Durable input custody still completes before
acknowledgement.

After acknowledgement, `runAdmission` also covers steering into an active turn.
Its `detail.run_admission.steer_*` subphases separate authority, continuation and
delivery preparation, ordered admission (`steer_admit`), waiting for the backend
outcome (`steer_settlement`), and finalization (`steer_finalize`). `steer_prepare`
encloses preparation through ordered admission. A long `stage=steer` interval
can therefore be an intentional wait behind older input or for its transcript
commit, rather than slow startup of a new turn. Nested totals overlap.

当回复花费很长时间准备时，检查正常的网关日志：

```bash
openclaw logs --follow --plain | rg 'timings|agent turn milestone|liveness warning'
```

回复解析器、调度和代理轮流准备里程碑包括阶段持续时间、经过的时间和可用的 run/session 标识符。如果没有分析器标志，它们会在一个准备阶段经过 10 秒或 5 秒时发出警告。 Codex 准备工作还会立即记录每个已完成的慢速阶段（包括失败），并在提交本机回合之前发出 `native-turn-handoff` 摘要。计时记录包含阶段名称和标识符，而不是提示或工具参数。

调度准备将 `reply.wait_admission_ticket` 与 `reply.admit_pre_dispatch`、`reply.admit_dispatch` 和 `reply.admit_command_resolution` 分开。这些跨度将等待较早的输入与等待会话的执行所有者区分开来。从未到达回复解析器的已取消或失败的请求仍然报告在相同阈值下准备缓慢。

嵌入式运行启动、准备、核心插件工具和验证阶段摘要在消息中包括 `pid`、`threadId` 和 `isMainThread`，以区分共享日志文件的发射器。这些标识了摘要发射器，而不是每个定时操作运行的位置。已用阶段时间可以包括异步等待，但不是 CPU 时间。

使用第一个 `turn_accepted`、`model_call_started`、`tool_execution_started` 和 `assistant_output_started` 里程碑将启动与后续活动分开。默认情况下，延迟的第一个 assistant/tool 活动在 `info` 处记录一次，因为提供程序和工具延迟本身并不是准备警告。这些是运行时观察：本机轮次接受并不能证明提供者请求已经启动。整轮摘要仍然仅限分析器，因为它们的总数包括模型和工具时间。在将长时间的转向归因于网关启动之前，比较各个准备阶段。具有高事件循环延迟的同时 `liveness warning` 可以解释多个会话之间的延迟。

对于较短的延迟，[profiler 标记 ](/diagnostics/flags#profiler-flags) 降低警告阈值。他们不需要诊断多秒的启动停顿。

`main-thread stall` warnings include `stallStartMs`, `stallEndMs`, and
`reportedAtMs` as Unix timestamps in milliseconds. Scoped callbacks have measured
start and end times. Unattributed active-loop stalls use the observed gap between
20 ms heartbeats; these bounds describe a blocked-loop observation, not an exact
JavaScript callback lifetime. Idle monitoring uses the missed wake deadline and
the resumed wake instead, without adding idle heartbeats.

A `main-thread stall profile` describes the longest reported stall in a batch,
not every stall. To count the stalls the Gateway reported, use `main-thread
stall` warnings that include `stallStartMs` and `stallEndMs`. `windowStartMs`
and `windowEndMs` identify the selected profile interval; `reportedAtMs`
identifies profile emission.

On Node 26, the CPU flight recorder samples every 25 ms and uses only samples
inside the saved interval. Counts can include idle samples whose frames are
omitted from `inclusive`, so a single listed stack did not necessarily occupy
the whole interval. On Node 24, `sampleMode=interrupt` reports up to three
point-in-time stacks, not CPU-duration samples. `cpuProfile=unavailable`
means no CPU samples were captured; Linux kernel evidence can still be present.
See [CPU pressure and event-loop delay](/gateway/health#cpu-pressure-and-event-loop-delay) for runtime limits.

The report also includes `self`, up to ten sampled leaf frames as
`[frame, samples, sampledMs, nearestAppFrame]`. The `nearestAppFrame` is the
nearest OpenClaw frame on that stack, or `null` when none is visible. For CPU
profiles, `sampledMs` is an estimate from the profile time deltas clipped to
the start of the stall. For interrupt samples, `sampledMs` is `null`.
`deepest` contains up to three sampled stack tails as `[samples, frames]`,
ordered from caller to sampled leaf. Each tail keeps up to three OpenClaw frames
among its 16 nearest frames, counting the leaf if it belongs to OpenClaw. If the
nearest OpenClaw frame is farther out, `[...]` separates it from the other frames.

The report payload has a hard 2 KiB limit. `reportTruncated=true` means lower
priority entries were omitted to fit, starting with inclusive ancestors, then
extra stack tails, lower-ranked self frames, and intermediate frames. JSON stays
complete, and sampled leaves take priority. `truncated` separately describes
limited native profile coverage. Code locations and symbols retain the same
redaction policy as other diagnostic profiles.

On supported Node runtimes, a worker also reports a continuously blocked main
thread after 30 seconds, then at most once per minute while the same stall
continues. `main-thread stall in progress` is written directly to standard error
(and the service journal), so it does not wait for the main event loop or the
configured file logger. It uses the existing bounded native recording: an
inspector interrupt takes the snapshot, and the worker parses, sanitizes, and
formats it within the same 2 KiB profile budget. `captureMs` measures the native
snapshot interrupt; no debugger listener or additional sampler is started.
Native waits that cannot service an inspector interrupt can still prevent a JS
profile; this mechanism diagnoses JavaScript spins, not every native deadlock.

### <a id="model-call-size-and-timing"></a> 模型调用大小和时序

模型调用诊断记录有界 request/response 测量值，而不捕获原始提示或响应内容：

- `requestPayloadBytes`: UTF-8 byte size of the final model request payload.
  OpenAI and Anthropic Messages transports reuse the serialized body size, after
  payload hooks and transport adjustments. Other transports measure the payload
  exposed by their hook; this may differ from the final wire body. Injected
  Anthropic SDK clients and SDKs without a host fetch also use the hook
  measurement because they own encoding and network I/O.
- `responseStreamBytes`: 流式模型响应分块载荷的 UTF-8 字节大小。高频文本、思考和工具调用 delta 事件只计算增量 `delta` 字节，而不是完整的 `partial` 快照。
- `timeToFirstByteMs`: 第一个流式响应事件到达前经过的时间
- `durationMs`: 模型调用总耗时

这些字段在启用诊断导出时，可用于诊断快照、模型调用插件钩子以及 OTEL 模型调用 spans/metrics。

本地 llama.cpp 和本机 Ollama 请求在一秒后显示“正在等待本地模型响应”，而没有响应事件。 Control UI、TUI 和带有进度草稿的通道显示此瞬态状态，包括同一回合中的后续模型调用。它会在第一个流事件、取消、失败或完成时清除。快速请求不会闪烁等待状态，并且不需要服务器轮询或用户配置。

If you cancel while this local-model wait is visible, the terminal acknowledgment
adds “Cancellation requested; the local model may still be finishing.” Control UI
and TUI show the caveat for five seconds; channels append it to their existing stop
reply. The run ends immediately. This is not evidence that the backend is still
busy or has released its slot, and fast cancels or cancels after output begins do
not add the caveat.

“等待免费模型槽”是为与请求相关的后端证据保留的。固定的 llama.cpp 服务器和 Ollama 不会公开排队请求的证据：占用的插槽、模型驻留和静默单独无法区分排队与加载或提示处理。他们使用通用的响应等待措辞。

已完成的 llama.cpp 和 Ollama 调用还会在模型调用诊断、提供程序请求时间线事件以及网关稳定性快照和捆绑包中报告 `providerProcessingMs` 和 `providerWaitEstimateMs`。 `openclaw gateway stability` 将这些显示为 `processing` 和 `wait~`，以及总时间 `wall`。

处理是服务器报告的提示评估加上令牌生成时间。估计等待是挂起时间和处理之间的非负差：它包括后端排队、模型加载、传输和终端结算开销，因此它不是精确的时隙等待测量。 Ollama的`load_duration`可以包含调度，不计为推理。当最终服务器计时丢失或无效时（包括没有最终统计数据的取消），这些字段将保持不存在。中止的调用并不能证明后端释放了其插槽。不执行额外的服务器轮询。

Prompt-cache drop warnings include `requestGapMs` (start-to-start time since the
session's previous request), `responseId`, `sessionId`, and `promptTokens` when
reported by the provider. The previous/current wire summaries include the
requested `serviceTier` so tier switches can be distinguished from cache loss
on an unchanged route.
Drops classified as `unattributed` use `debug`; attributed drops remain warnings.
`providerPrefix` compares final encoded request segments against the last request
with usable cache-read usage: system instructions, tools, history messages, and
other request parameters except output caps. It names the first differing
segment or `prefix-match` when the previous prefix is unchanged. A match does
not prove provider cache availability or retention. Unsupported transports and
missing baselines report `unavailable`.

在现有的 512 条目诊断跟踪器中，提示内容仅以散列形式保留。历史比较保留前 512 个消息哈希值和一个剩余尾部哈希值。尾部发生变化，报告 `message-tail:512`；增长或收缩的尾部报告 `unverified-after:512`，因为无法验证其较早的前缀。共享提供程序缓存密钥的后台会话保留单独的诊断基线。这些警告中没有出现提示内容或摘要值。

OpenAI 服务层拒绝和降级记录包括请求的模型、账户路由、run/session ID、原始请求层和最终电汇请求层。终端响应还包括所服务的层、响应 ID/model、总输入令牌（包括缓存的输入）以及报告时的缓存令牌。更改了 `info` 的帐户目录观察日志；重复观察使用`debug`。将响应 ID 加入到提示缓存诊断中以检查相同的完成情况；仅降级并不能证明缓存未命中。这些是原始文件日志字段，并遵循出口处的常见编辑规则。

### <a id="console-styles"></a> 控制台样式

`logging.consoleStyle` 接受 `pretty` 或 `json`：

- `pretty`：人性化、彩色、带时间戳。
- `json`：每行 JSON（对于日志处理器）。

当 stdout 不是 TTY 时，会自动应用第三种渲染样式 `compact`（更紧密的输出，最适合长时间会话）。它不再是一个可设置的配置值； `openclaw doctor --fix` 将存储的 `consoleStyle: "compact"` 映射到 `"pretty"`。

### <a id="redaction"></a> 修订

文件日志存储具有仅限所有者 （`0600`） 权限的原始记录。当通过 `logs.tail`（CLI 或 Control UI）读取日志、打印到控制台或通过 diagnostic/support 捆绑包和 OpenTelemetry 导出日志时，OpenClaw 会屏蔽敏感值。直接文件读取是原始的：在共享之前保护和审查它们。日志消息应包含 ID、大小和结果，而不是消息文本、提示、工具参数或工具结果。配置快照、审核输出以及带有凭据的 URL 和命令行选项保留其凭据屏蔽。

网关代理入口通过结果和会话记录返回回复，而不将它们回显到服务日志。嵌套代理回复不会打印到日志中。交互式 `openclaw agent` 命令仍将回复打印到标准输出。停滞和卡住的会话诊断保留会话 ID、年龄、工具名称、cron 元数据和恢复结果，而无需从记录中复制助理回复。

`logging.redactPatterns` 替换日志和诊断的默认正则表达式字符串列表。表单主体的内置结构保护、结构化授权标头和裸 AWS 秘密访问密钥始终适用，包括自定义此列表时。尽最大努力进行编辑；在共享诊断导出之前先检查它们。

如果列表包含格式错误或被拒绝的模式，OpenClaw 会跳过这些条目，保留有效模式并添加默认保护。它每个进程警告一次，而不打印拒绝的值。更正您的配置中的 `logging.redactPatterns`；目录检查和Doctor仍然可以报告配置错误。

工具参数和结果不是秘密屏蔽的。这包括模型上下文、会话记录、Control UI 中的工具事件和摘要、会话历史记录和搜索结果以及 `.env` 文件的读取。 `API_TOKEN = computeToken()`等源码及模型不变。现有的大小限制、媒体处理和历史可见性规则仍然适用。

活动会话记录位于 [per-agent SQLite 数据库](/reference/database-schemas#database-layout) 中。它们可以包含由工具返回或在对话中提供的凭据和其他私人数据。保护对状态目录的访问并在共享之前查看成绩单。已经被掩盖的历史内容无法重建。

## <a id="diagnostics-and-opentelemetry"></a> 诊断与 OpenTelemetry

诊断是针对模型运行和消息流遥测（webhook、队列、会话状态）的结构化、机器可读事件。它们**不会**取代日志——而是为指标、追踪和导出器提供数据。默认情况下，事件会在进程内发出（将 `diagnostics.enabled: false` 设置为关闭它们）；导出它们是单独进行的。

当会话指令在模型执行之前拒绝轮次时，其现有的 `message.processed` 事件会报告 `outcome: "skipped"` 以及关闭的 `reason` 代码以及通常的通道、消息和会话相关性。拒绝不会将用户的消息、模型令牌或错误回复添加到该事件。

两个相邻的界面：

- **OpenTelemetry export** — 通过 OTLP/HTTP 将指标、跟踪和日志发送到任何 OpenTelemetry- 兼容的收集器或后端（Datadog、Grafana、Honeycomb、New Relic、 Tempo等）。完整配置、信号目录、metric/span 名称、环境变量和隐私模型位于专用页面上：[OpenTelemetry export](/gateway/opentelemetry)。
- **诊断标志** — 定向调试日志标志，将额外日志路由到 `logging.file`，而不会提高 `logging.level`。标志不区分大小写，并支持通配符（`telegram.*`、`*`）。在 `diagnostics.flags` 下配置，或通过 `OPENCLAW_DIAGNOSTICS=...` 环境变量覆盖。完整指南：[诊断标志](/diagnostics/flags)。

关于向收集器进行 OTLP 导出，请参见 [OpenTelemetry 导出](/gateway/opentelemetry)。

## <a id="troubleshooting-tips"></a> 故障排除提示

- **网关无法访问？** 首先运行`openclaw doctor`。
- **日志为空？** 检查网关是否正在运行并写入 `logging.file` 中的文件路径。
- **需要更多详细信息？** 将 `logging.level` 设置为 `debug` 或 `trace` 并重试。

## <a id="related"></a> 相关内容

- [OpenTelemetry 导出](/gateway/opentelemetry) — OTLP/HTTP 导出、metric/span 目录、隐私模型
- [诊断标志](/diagnostics/flags) — 有针对性的调试日志标志
- [Gateway 日志内部机制](/gateway/logging) — WS 日志样式、子系统前缀和控制台捕获
- [配置参考](/gateway/config-observability#diagnostics) — 完整的`diagnostics.*`现场参考
- [`openclaw logs`](/cli/logs) — 尾部网关从 CLI 通过 RPC 进行日志记录
