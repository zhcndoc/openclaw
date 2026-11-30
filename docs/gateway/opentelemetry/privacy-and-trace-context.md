---
summary: "通过网关 WebSocket 继续上游 W3C 跟踪，并控制哪些内容离开进程"
title: "隐私和跟踪上下文"
sidebarTitle: "隐私和跟踪上下文"
read_when:
  - "您希望每个数据集项有一个 OpenTelemetry 跟踪来覆盖匹配的 OpenClaw 执行"
  - "您需要准确了解导出的提示、响应或工具内容"
  - "您正在根据保留策略批准 `captureContent`"
---

## <a id="continue-an-upstream-websocket-trace"></a> 继续上游 WebSocket 追踪

经过身份验证的 Gateway WebSocket 客户端可以为每个请求帧附加 W3C `traceparent`：

```json
{
  "type": "req",
  "id": "eval-item-42",
  "method": "agent",
  "params": {},
  "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

Gateway 会创建一个子请求上下文，保留上游追踪 ID 和采样标志。在请求内部创建的 Agent、harness、模型调用、提供商、工具执行和 exec span 都会保留在该追踪中，包括在其父运行已结束后记录的 span。这样，本地实验运行器就可以为每个数据集项目创建一条 Langfuse/OpenTelemetry 追踪，并关联相应的 OpenClaw 执行。

追踪上下文的作用域是请求，而不是连接。在长连接 WebSocket 上，应为每个 RPC 独立生成或注入适当的 `traceparent`。即使并发请求的工作相互交错，它们仍会彼此隔离。

该字段仅在现有网关身份验证握手后接受，不会影响身份验证或方法授权。初始 `connect` 帧上的 `traceparent` 将被忽略。 128 个字符字段限制内的缺失值或语法格式错误的值会默默地回退到新的请求跟踪；较长的值会使请求帧无效。网关 WebSocket 协议不接受 `tracestate` 和 `baggage`。

## <a id="privacy-and-content-capture"></a> 隐私与内容捕获

Raw model/tool content is **not** exported by default. Spans carry bounded
identifiers (channel, provider, model, error category, hash-only request ids,
tool source, tool owner, skill name/source) and never include prompt text,
response text, tool inputs, tool outputs, skill file paths, or session keys
while `diagnostics.otel.captureContent` is unset (see
[Session identity](#session-identity)). Values that look like scoped agent
session keys (for example starting with
`agent:`) are replaced with `unknown` on low-cardinality attributes. OTLP log
records keep severity, logger, available code locations, trusted trace context, and
sanitized attributes by default; the raw log message body is exported only
when `diagnostics.otel.captureContent` is `true`. Subsystem `info` records omit code
locations to avoid capturing a stack for each routine message. Talk metrics export only
bounded event metadata (mode, transport, provider, event type) - no
transcripts, audio payloads, session ids, turn ids, call ids, room ids, or
handoff tokens.

## Session identity

Trace backends group spans into conversations by a session attribute, which the
default redaction removes. When `diagnostics.otel.captureContent` is `true`,
run-scoped spans (run, message and prompt processing, model call, model usage,
harness, tool execution, and skill use) carry:

- `gen_ai.conversation.id`: the GenAI semantic-conventions attribute that
  Langfuse, LangWatch, Phoenix, and other vendor-neutral backends read for
  grouping, valued with the session id.
- `openclaw.session.id`: the same session id under the OpenClaw-native key.

The value is the session id — the durable identifier OpenClaw assigns at
session creation, not the session key — so backends group every turn of a
session into one conversation. A `/new` reset clears history but preserves the
durable session id, so reset continuations stay grouped in the same backend
conversation; a fresh conversation id arises when a session is first created.
The raw session key (which can embed channel
peer ids and collides across Gateways that share a collector) is never
exported. Session ids are still stable identifiers of a conversation; the
shared `captureContent` gate exists so identity travels only to a collector
already trusted with raw prompt and tool content. Metric attributes never
carry session identifiers.

Skill-use spans can include a SHA-256 fingerprint of the instructions actually
delivered while tracing is active, even with content capture disabled. This
allows correlation of identical instruction bodies and comparison with known
content; it is not anonymization. OpenClaw does not hash unread support files or
the discovered skill catalog for this attribute, and does not export the body
or file path. Metrics-only exporters do not request this hashing.

当 `diagnostics-otel` 跟踪处于活动状态时，出站模型请求可能包括来自实际导出者拥有的模型调用范围的 W3C `traceparent` 标头。诊断跟踪 ID 和跨度 ID 仅将事件与该跨度相关联；它们不用作出站 OTel 身份。如果导出器无法解析真实的跨度上下文，则 OpenClaw 会忽略标头，而不是命名未导出的父级。现有的调用者提供的 `traceparent` 标头将被删除或替换，因此插件或自定义提供程序选项无法欺骗跨服务跟踪祖先。

Set `diagnostics.otel.captureContent` to `true` only when your collector and
retention policy are approved for prompt, response, tool, and tool-definition
text. This enables bounded, redacted input messages, output messages, tool
inputs, tool outputs, tool definitions, and OTLP log bodies. System prompts
remain excluded. Provider-internal `thinking` and `redacted_thinking` payloads
are also excluded: compatibility attributes retain only a redacted structural
marker, while GenAI message attributes omit those parts. Inline image data
longer than 128 KiB, which no attribute could carry whole, is dropped from
model input and output messages; the image part and its MIME type remain.
Serialized JSON over 512 KiB goes directly through bounded truncation rather
than attempting to fit the whole value after redaction. Every retained string
is still redacted before truncation.

相同的设置还会将有界的、经过编辑的转弯提示和模型的最终答案导出为 `openclaw.message.processed`、`openclaw.harness.run` 和 `openclaw.run` 跨度上的 `input.value` 和 `output.value`。已启用`captureContent`的运营商升级后将获得这些属性；请参阅 [ 升级说明 ](/gateway/opentelemetry/spans-and-events)。

完成的助理解说使用相同的设置。关闭内容捕获后，评论事件仅包含时间、顺序、harness和文本长度元数据。启用此功能后，每个事件可以通过现有的编辑输出消息属性包含最多 16,384 个可见注释字符。注释文本永远不会进入普通诊断日志或公共诊断事件。

捕获 `toolInputs`/`toolOutputs` 内容以用于内置代理运行时的工具执行（completed/error 跨度上的 `openclaw.content.tool_input` 和 `gen_ai.tool.call.arguments`；已完成的跨度上的 `openclaw.content.tool_output` 和 `gen_ai.tool.call.result`）。 `openclaw.content.*` 名称仍然是稳定的 OpenClaw 属性名称； `gen_ai.tool.call.*` 副本为 semconv 原生查看器镜像它们。外部harness工具调用（Codex、Claude CLI）发出不带内容负载的 `tool.execution.*` 跨度。捕获的内容在受信任的、仅限侦听器的通道上传输，并且永远不会放置在公共诊断事件总线上。
