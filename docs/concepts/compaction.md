---
summary: "OpenClaw 如何压缩长对话以保持在模型限制内"
read_when:
  - "你想了解自动压缩和 /compact"
  - "你正在排查因上下文限制而变长的会话"
title: "压缩"
---

每个模型都有一个上下文窗口：它能处理的最大 token 数量。当对话接近该限制时，OpenClaw 会将较早的消息**压缩**成摘要，以便聊天可以继续。

## <a id="how-it-works"></a> 工作原理

1. 较早的对话轮次会被总结为一个压缩条目。
2. 该摘要会保存在会话转录中。
3. 最近的消息会保持完整。

In the Control UI, compaction appears as ordinary activity: **Compacting** while running and **Compacted context** when complete. It joins nearby tool activity; the collapsed tool summary describes the work without showing operation counts. If the turn has a **Worked** disclosure, expand it to find the compaction rows. Manual compaction while the agent is idle uses the same standalone activity row. Expand a compaction row to see tokens saved and the percentage reduction when both before and after counts are available.

OpenClaw 在选择压缩分割点时，会将助手的工具调用与其对应的 `toolResult` 条目配对保留。如果分割点落在工具块内部，OpenClaw 会移动边界，确保这对内容保持在一起，并保留当前尚未总结的尾部。

Compaction and branch summaries omit an edit or write from modified-file metadata when its matching tool result explicitly reports `changed: false`. An earlier change to the same path remains recorded. Missing results and errors without that explicit outcome remain conservative: an error alone does not prove that no file changed.

无论会话或上下文窗口的大小如何，内置压缩都会总结一个模型请求中的较旧历史记录。分割转弯会添加一个转弯前缀请求，而失败的保障质量审核会在每次纠正尝试中添加一个请求。每个请求的对话输入上限为 160,000 个字符（约 40,000 个标记），或者当摘要生成器自己的上下文窗口较小时更少。更大的历史记录按此顺序填充：最新消息逐字记录，占预算的一半；您的旧消息，其中包含询问、决定和更正，在一个季度内，每条消息最多缩减为 2,000 个字符，并在它们不完全适合时均匀地分布在历史记录中；最古老的消息，十分之一；其余消息的间隔均匀，每条消息被修剪为 6,000 个字符。每个间隙都标有遗漏的消息数量，并且告诉摘要者不要猜测其内容并保留先前摘要的事实。中文、日文和韩文 （CJK） 字符按其近似标记权重进行计数。该界限仅适用于摘要器输入；文字记录保留了每条消息。

Ordinary long tool results use a 2,000-character summary-input projection, including an explicit truncation marker. It keeps the beginning and end so terminal result codes survive. When a history exceeds the summary input cap, tool results older than the newest messages use a 500-character projection instead, which leaves room for more of your messages and the assistant's replies. Existing diagnostic-preservation rules stay in place, and short results pass through unchanged. Text in the omitted middle can still be lost; the full result remains in the transcript.

完整的对话历史仍保存在磁盘上。压缩只会改变模型在下一轮看到的内容。

Compaction loads the complete current context: the latest reset or compaction boundary, its retained messages and previous summary, and the following history. Obsolete history before that window stays on disk without being loaded again, even when daily resets or `/new` keep the same session ID. The history hydration byte limit for ordinary turns does not clip compaction input; the summarizer's existing input budget still applies.

Recovery keeps a bounded copy of the active human request in the summary, including across repeated compactions after its original message leaves the current context. Internal updates retain their source labels without replacing that request; newer human steering can update it. An independent internal run does not revive completed human work. An admitted input that has not been processed must remain intact.

OpenAI Responses native compaction and checkpoint replay follow
[context-engine compaction ownership](/concepts/context-engine#provider-compaction-ownership),
including legacy defaults, explicit opt-in, and handling of preexisting checkpoints
when switching engines.

对于直接 OpenAI API-key 会话，`/responses/compact` 端点可以返回保留消息的规范窗口，后跟加密检查点。 OpenClaw 为下一个请求和重新启动后保留整个窗口，包括保留的辅助消息。提供者选择保留哪些消息；它不必保留每条原始用户消息。请参阅 [OpenAI 服务器端压缩](/providers/openai/advanced)。

Built-in summarization rejects responses cut short by the model's output token limit,
even when they contain summary text. In `mode: "default"`, automatic compaction
retries invalid summary output once; manual compaction reports the failure without
retrying. If no valid summary is produced, the original history remains in context
and no compaction entry is written. Branch navigation also rejects truncated
summaries and leaves the current branch unchanged.

If the summary output budget is exhausted without visible text, a reasoning model may have spent the allowance on thinking. Set `agents.defaults.compaction.thinkingLevel` to `"off"` if the model supports it, or use `agents.defaults.compaction.model` to select a model that can summarize within the available output budget. The error identifies the selected model, the summary allowance, and the model's configured `maxTokens`. The summary allowance is also limited by compaction's reserved budget, so increasing `maxTokens` alone may not raise it.

内置摘要接收文本，而不是图像像素。省略的图像和其他非文本输入接收标记，例如 `[image data omitted from summary input]`，而不声称模型处理了数据。前八条受影响的消息每条最多接收两个固定标记；进一步的遗漏将收到一份汇总报表。这些添加内容（包括新保留的角色标签和分隔符）每个摘要器请求总计最多 847 UTF-8 字节，并且计入令牌估计值。现有案文不受此省略预算的限制。自定义压缩提供程序仍会收到原始消息内容。

<Note>
新配置会将 `agents.defaults.compaction.mode` 默认设为 `"safeguard"`（更严格的保护措施、摘要质量审计）。如需退出，请显式设置 `mode: "default"`。
</Note>

启用内置安全质量防护后，OpenClaw 使用 CJK-aware 代币估算来预算最终摘要，然后检查其结构、待处理请求和准确标识符。失败的检查仅获得配置的纠正尝试次数。如果这些尝试已用尽，或者所需的事实无法满足，OpenClaw 会存储最佳的可用生成摘要，以便会话可以继续。失败的纠正生成也可以重用早期的摘要。

这种后备是故意有损的。它将生成的事实保留在结构化主体中，并尝试保留最新的请求上下文、准确的标识符、分流进度和最近的回合。如果它们不适合，它会首先删除最长的标识符，然后放宽所需事实的保留。因此，旧的详细信息、标识符和待处理的请求可能会离开模型上下文。压缩条目记录`details.qualityDegraded`，`/status`显示降级状态，并且可见警告表明`/new`或更大的模型。即使 `notifyUser` 为 `false` 时也会出现此警告。

如果未生成摘要，则生成、模型解析或凭证失败将保留原始历史记录。始终尊重呼叫者发起的取消。如果配置的压缩提供程序失败或返回空结果（包括没有调用方取消的提供程序本地超时），则会回退到内置摘要生成器。自动压缩还有一个单独的超时回退，可以在没有生成摘要的情况下提交；参见[自动压实](#auto-compaction)。

## <a id="auto-compaction"></a> 自动压缩

默认开启自动压缩。当会话接近上下文限制时，或者模型返回上下文溢出错误时（在这种情况下 OpenClaw 会先压缩再重试），它就会运行。

Built-in client maintenance starts at the smaller of 85% of the active window
and the window minus its compaction reserve. A 1,000,000-token window therefore
starts maintenance at 850,000 tokens, while the summary reserve stays 20,000.
During tool loops, completed provider usage triggers this maintenance before the
next request. The request boundary also checks projected occupancy, including
new tool results, against the full window even when proactive compaction is
disabled. It stops an over-window submission and uses the existing safe recovery
path. Native Codex and Claude CLI keep their own compaction policies.

If tool-result trimming cannot change the saved context, recovery falls through
to compaction instead of retrying the same oversized request. Same-turn retries
reuse the recorded keyed input and its runtime context, preserving completed tool
results without appending another continuation prompt. Recovery estimates count
only tool-result text the transcript owner can trim; context-engine projections
that are absent from the saved transcript require compaction.

Scheduled turns in an existing session use the same built-in request checks.
Their context totals update during requests and after completion even when the
automation preserves the conversation's displayed model and billing snapshot.

Preflight uses published context totals, falling back to a bounded recent usage
tail or the same bounded context view used by the runtime. Missing usage does not
trigger a second accounting pass over the entire conversation history.

In the built-in runtime, automatic compaction runs at normal request boundaries,
including between completed tool rounds. It starts when the known or projected
request occupancy reaches the smaller of the reserve-based prompt budget and 85%
of the context window (rounded down), the same trigger as client maintenance.
For a 500,000-token window with a 20,000-token reserve, that means 425,000
tokens, not 480,000. The remaining headroom holds new tool results and the
summary request itself. Native ChatGPT
sign-in uses V2 compaction there; every other route sends a
[warm request](#warm-request-compaction). The complete outgoing request must
still fit the model window: a single large pending message or tool result can
consume the remaining headroom before a safe boundary, in which case OpenClaw
keeps the existing client-side fallback rather than dropping pending content.
Manual `/compact` and overflow recovery keep their existing behavior.

After a tool batch has fully settled, the request boundary can defer soft
compaction for one ordinary model call so the agent can answer from the intact
history. This requires the larger of the outgoing and maintenance input estimates
plus the full output allowance to fit within the effective context window. There
is at most one such deferral per turn, including retries. If the model requests
more tools, compaction is reevaluated at the next boundary. Unfinished tool work,
hard overflow, and insufficient output headroom do not qualify.

如果提供者在工具调用完成后拒绝请求，内置运行时可以压缩并从记录的结果继续。它保留当前模型和帐户，保留原始请求，并且不重播已完成的操作。这种恢复需要稳定的工具结果；待处理的工具、批准、取消以及有意结束转弯的工具保留其正常处理。如果稍后网关重新启动中断了继续运行，即使压缩已经汇总了输入，恢复也会保留接受的输入。

对于 OpenAI- 兼容聊天完成，以 `length` 结尾的自动上下文上限响应也会进入此恢复。 OpenClaw 保留不完整的候选者及其工具调用，直到知道完成原因为止。这种缓冲是有界的；过大的响应将恢复普通流式传输并保留其正常的 `length` 结果。显式输出限制保留其正常行为。

在自动减少 OpenAI- 兼容工具请求的输出预算之前，OpenClaw 使用等于模型声明的最大输出的八分之一的最小输出预算，范围在 16 到 2,048 个代币之间。如果该最小值无法满足，则在发送请求之前运行压缩。没有活动工具的请求保留 16 个令牌下限，并且适合的明确输出限制仍然有效。

溢出恢复会修剪当前模型上下文窗口内的工具结果。较旧的消息和重置边界保留在保留的历史记录中，而不会复制到新的记录条目中。

Before using the Responses compact endpoint, OpenClaw checks that its input fits
the model and request window. Oversized input goes directly to the bounded client
summarizer. If the endpoint still reports context overflow during automatic
compaction, OpenClaw logs the reason and commits a deterministic reduction without
another model request. Recent turns and the pending request stay in context;
older messages remain in saved history. Manual `/compact` keeps trying the bounded
client summarizer after an endpoint failure.

If overflow recovery cannot make the prompt fit, the failed reply suggests `/reset`, `/new`, or a larger-context model. If the recovery compaction itself fails, for example because the summary model errors or times out, the reply says so and suggests trying again or running `/compact`. The Control UI shows this guidance in Details and keeps it in saved chat history. For a single oversized prompt, shorten the prompt before resending it in a new session.

停止或超时运行也会停止其溢出或超时恢复。内置 OpenClaw 运行时不会启动进一步的恢复挂钩、维护、转录截断或取消后重试。取消不是回滚：已经完成的压缩保留在记录中并且仍然被计数，而不发送延迟的回复。上下文估计遵循最新模型或压实观察；账单总额保持独立。

如果轮次仍处于活动状态时自动压缩的摘要超时（摘要截止时间已过期，或者提供者回答 HTTP 408 或 504）并且无法重用较早的摘要，则 OpenClaw 会在没有摘要的情况下提交该压缩，而不是结束轮次。它逐字保留相同的最新消息，包括完整的工具调用和结果、待处理的请求和分流的原始请求，向前传送先前的摘要，并记录有多少较旧的消息被删除。然后继续回复，下一回合不再等待相同的摘要。网关日志记录`[compaction-diag] fallback ... reason=timeout summary=deterministic`；没有添加聊天通知。超时摘要不会移动到模型回退链，因为每个额外的模型都可能会在等待中添加另一个完整的超时窗口。停止和运行超时总是会取消恢复。当无法重用早期摘要时，手动 `/compact` 和其他摘要器错误会不断报告失败。

这也适用于保护模式：从未汇总的旧事实离开模型上下文，并且后来的压缩不会将它们带回来，因为每个事实都从前一个压缩边界开始。文字记录仍然保留每条消息以供历史记录和显式检索。如果没有此异常，接下来的每个回合都会等待相同的超时，并且会话将保持不可用。

内置的 OpenClaw 运行时在推理之前执行所需的检查点和压缩。这包括帮助者完成和批准后续轮流；他们面向用户的模型选择保持不变。在持久网关会话中，可选的内存刷新和压缩会等待回复传递完成并且其前台所有者已关闭。该工作使用单独的会话所有者和回合的剩余时间。新消息在读取会话进行自己的推理之前会取消并解决可选工作。

一次性 `openclaw agent --local` 命令跳过可选的转弯后工作；下一个命令在推理之前执行所需的维护。通用 CLI 后端保留其现有的同步主机压缩，本机运行时保留其自己的压缩策略。记录可选的维护故障，而不替换已完成的回复。取消、重新启动或替换会话仍然会限制活跃的写入者。

设置 `agents.defaults.compaction.enabled: false` 以禁用内置运行时中的主动阈值压缩和可选维护。溢出恢复压缩和手册 `/compact` 仍然可用。

你会看到：

- 普通 Gateway 日志中出现 `embedded run auto-compaction start` / `complete`。
- `🧹 Auto-compaction complete` 处于详细模式。
- `/status` 显示 `🧹 Compactions: <count>`。

<Info>
压缩之前，OpenClaw 自动提醒代理将重要注释保存到 [memory](/concepts/memory) 文件中。这有助于保留持久的上下文。
</Info>

<AccordionGroup>
  <Accordion id="overflow-error-patterns-openclaw-recognizes" title="OpenClaw 识别的溢出错误模式">
    OpenClaw 会匹配数十种特定于不同提供商的溢出错误字符串（Anthropic、OpenAI、Bedrock、Gemini、Ollama、OpenRouter 等）。常见示例：

    - `request_too_large`
    - `context length exceeded`
    - `input exceeds the maximum number of tokens`
    - `input token count exceeds the maximum number of input tokens`（基岩）
    - `input is too long for the model`
    - `` `inputs` must have less than N tokens `` 和 `` `inputs` tokens + `max_new_tokens` must be <= N ``（Hugging Face TGI；仅输出 `max_new_tokens` 限制不会触发压缩）
    - `ollama error: context length exceeded`

  </Accordion>
</AccordionGroup>

### Warm request compaction

On routes other than native ChatGPT sign-in, the boundary sends the summary
request as the session's next normal request: the same system prompt, tools,
request parameters, cache markers and every earlier message, plus one appended
user item with the summary instructions. The provider reads its warm prompt
cache, so compaction costs about as much as one cached turn instead of a
separate summarizer request, and the model summarizes the full history rather
than a bounded sample. In safeguard mode this summary is the first attempt; the
quality audit still applies and its corrective attempts use the bounded
summarizer. The summary is saved with the usual cut point and retained recent
messages, then the turn continues from the compacted history. A split turn is
summarized in the same single request.

If the reply calls a tool, stops at the output limit, or has no text, nothing is
saved and the client compactor runs once instead. Sessions whose compaction
belongs to a context engine, a registered compaction provider, or a separate
`agents.defaults.compaction.model`, and memory-flush turns, do not use the
warm request.

## <a id="manual-compaction"></a> 手动压缩

当运行时支持手动压缩时，在聊天中键入 `/compact` 即可强制压缩。在内置的OpenClaw运行时中，添加指令来引导摘要，如下例所示。当通过 Codex 登录或 API 密钥在本机 Codex 会话中使用手动压缩时，请使用裸 `/compact`；焦点指令不会传递到 Codex。使用 [Sign in with ChatGPT](/providers/openai/authentication) 的本机 Codex 会话支持自动压缩，但无法运行手动 `/compact`。

```text
/compact Focus on the API design decisions
```

如果转弯处于活动状态，`/compact` 会在取消转弯之前给予最多 60 秒的时间来完成，并再等待最多 15 秒以使其停止。当取消成功时，命令的回复会要求您重新发送中断的请求，包括当运行仍在停止且压缩无法继续时。

在 Telegram 等通道上，`/compact` 在中断活动运行或开始压缩之前确认传入命令，因此通道的五分钟采用看门狗不会中止并重播它。压缩使用 `agents.defaults.compaction.timeoutSeconds` 并在回复中报告其结果；取消仍然会停止工作。

内置 OpenClaw 运行时中的客户端压缩将焦点传递给较旧的历史记录和分轮前缀摘要。主机将操作员提供的焦点限制为 800 个 Unicode 代码点，并在将其添加到模型请求之前将其转义为提示数据。

自动会话标题生成在后台运行，不会阻止手动压缩。网关压缩请求立即拒绝承认的轮流并接受排队的工作。前台准入结束后，在请求重新检查会话之前，仍在保存或清理的已完成回复可能需要长达 15 秒的时间才能完成。带内命令将其自己的执行排除在此等待之外，但仍等待其他已完成的编写器。

客户端手动压缩使用 `agents.defaults.compaction.keepRecentTokens`（默认值：20,000）作为其切点预算，并将最近的尾部保留在重建的上下文中。

会话的每个模型 `contextTokens` 上限不会缩小汇总模型的本机 `contextWindow`。较小的主动输入预算仍然适用于正常轮次，而摘要器使用自己的窗口来读取较旧的历史记录。

当内置的 OpenClaw 运行时准备好前台请求时，客户端自动压缩在选择保留尾部时也会考虑其系统提示、工具模式、挂起的输入和输出保留。它可能会保留较少的最近消息，以便摘要和对话能够结合在一起。选择较大的摘要模型不会增加前景模型的上下文窗口。储备是首选目标，而不是提供者代币限制。当固定提示或待处理输入消耗该目标时，OpenClaw 仍然可以回收较旧的历史记录，同时保留未处理的请求。这样的替换必须严格减少历史；不变或更大的结果被拒绝。否则，自动压缩需要完全替换以适应估计的目标。在这些请求事实可用之前运行早期所需的预检，并且仍然使用基于历史的大小调整；它不能保证这个首选净空。

如果单独的固定指令和工具超出了模型窗口，或者在准备的请求仍然太大时无法压缩进一步的历史记录，则 OpenClaw 会报告估计的预算组成部分，而不是将结果视为无害的跳过。使用 `/context detail` 来识别大型贡献者、缩短请求或选择更大上下文的模型。 `/new` 清除对话历史记录，但保留固定的指令和工具。

## <a id="configuration"></a> 配置

在 `openclaw.json` 中的 `agents.defaults.compaction` 下配置压缩。下面列出了最常见的旋钮；有关完整参考，请参阅 [ 会话管理深入探讨 ](/reference/session-management-compaction)。

### <a id="using-a-different-model"></a> 使用不同的模型

内置的 OpenClaw 运行时开始使用活动会话模型进行压缩。设置 `agents.defaults.compaction.model` 以选择不同的汇总模型。覆盖接受 `provider/model-id` 字符串或在 `agents.defaults.models` 下配置的裸别名：

```json
{
  "agents": {
    "defaults": {
      "compaction": {
        "model": "openrouter/anthropic/claude-sonnet-4-6"
      }
    }
  }
}
```

在压缩开始之前，裸配置的别名会解析为其规范化的提供程序和模型。如果裸值同时与别名和配置的文字模型 ID 匹配，则文字模型 ID 获胜。活跃提供商上的模型 ID 仍具有无与伦比的裸值。

如果在压缩等待开始时重新加载网关配置，则压缩会一起使用新加载的上下文引擎和模型设置。其请求的工作区和脚本保持不变。

这同样适用于本地模型，例如专用于总结的第二个 Ollama 模型：

```json
{
  "agents": {
    "defaults": {
      "compaction": {
        "model": "ollama/llama3.1:8b"
      }
    }
  }
}
```

如果未设置，压缩将从当前活跃的会话模型开始。如果由于适合回退的提供方错误导致总结失败，OpenClaw 会使用该会话现有的模型回退链重试该压缩。回退选择是临时的，不会写回会话状态。显式的 `agents.defaults.compaction.model` 覆盖项保持精确，不会继承会话回退链。

If the summarizer refuses the request and that chain has another distinct model,
OpenClaw requests the summary once more from the next model in the chain, with that
model's own credentials. A summary from that model is committed normally, and its
compaction details record that model's `provider/model` as `summaryRoute`; Gateway
logs record `[compaction] summary refused by ...; retrying the summary once on ...`.
The refusing model is never asked again, and the retry never walks further down the
chain.

If there is no other model, or the retry also refuses or fails, built-in compaction
keeps the prepared recent history without another summary request. This applies to
automatic maintenance and `/compact`. A persisted marker records that older messages
were omitted without a new summary; saved history remains intact. A warning always
explains the trim and asks you to resend essential older details, even when ordinary
compaction notices are disabled. If the current request cannot fit, reduce it or use
`/new` and resend the context needed to continue. An explicit
`agents.defaults.compaction.model` has no chain, so its refusals go straight to this
trim.

当主要身份验证配置文件已处于冷却状态时，预检压缩也会使用该链。每位考生必须在总结前通过审核；健康的回退可以压缩会话，而无需等待主要冷却时间到期。

在保护模式下，当无法重用早期摘要时，内置摘要的提供程序超时和速率限制仍然适用于该链。摘要截止日期或 HTTP 408 或 504 改为使用自动超时回退（请参阅 [Auto-compaction](#auto-compaction)）。呼叫者取消和失败的保障质量检查不会触发模型切换。

When a safeguard summary fails for any reason other than a refusal (a timeout,
overload, network error or malformed output), compaction is cancelled and history is
kept. The exception is a compaction that the next request requires, such as a
required preflight compaction before a turn that no longer fits. That compaction
instead keeps the prepared recent history without a summary, as after a refusal,
and the reply continues. It commits on the route that failed rather than trying the
model fallback chain. Channels show the degraded-compaction warning, and the
session status reports degraded history. Without this, every turn in that session
fails with `Preflight compaction required but failed` until the summarizer recovers.

Each failed or cancelled safeguard attempt is saved in the session transcript as an
`openclaw.compaction-attempt` entry with its failure class, whether the compaction
was required, tokens before and outcome. These entries never enter model context.

### Summary size

Client-side compaction keeps at most 16,000 characters in its persisted summary
by default, including preserved recent turns and other summary sections. Set
`agents.defaults.compaction.maxSummaryChars` to change that ceiling, or
`agents.entries.<id>.compaction.maxSummaryChars` to override it for one agent:

```json5
{
  agents: {
    defaults: { compaction: { maxSummaryChars: 48000 } },
    entries: {
      research: { compaction: { maxSummaryChars: 64000 } },
    },
  },
}
```

Both settings accept integers from 1,000 to 200,000. An omitted per-agent setting
inherits the default. This is a ceiling, not a target: the summary still has to
fit the active model's token budget beside instructions, tools, and retained
history. Larger summaries increase context usage and replay cost on subsequent
requests. They do not increase the summarizer's input or output allowance, recover
facts already lost from earlier summaries, or change provider-native compaction.

After the capped summary, client-side compaction appends a deterministic record of
the compacted region, built without a model: recent user-role messages quoted with
their recorded origin, the most-referenced identifiers, and the last assistant
replies, with credential shapes redacted. It has its own budget of up to 6,000
characters (never more than `maxSummaryChars`) outside the summary ceiling. It
shrinks or is dropped when the active model's token budget has no room for it.
Each compaction replaces the previous record instead of summarizing it again.
The same credential redaction applies to every text the summary quotes from the
conversation: preserved recent turns, split-turn context, the latest request, and
extracted identifiers. The stored transcript keeps the original text.

### <a id="identifier-preservation"></a> 标识符保留

默认情况下，压缩汇总请求精确的不透明标识符保留 （`agents.defaults.compaction.identifierPolicy: "strict"`）。降级摘要可能会忽略不适合的标识符。设置 `agents.defaults.compaction.identifierPolicy: "off"` 以禁用保留指导。自定义指导属于压缩提供商的 `summarize()` 实现。

When a quality audit finds missing identifiers, corrective feedback names only complete values that fit its bounded request and reports how many were omitted. It does not send a cut-off identifier as if it were an exact value.

### <a id="active-transcript-byte-guard"></a> 活跃转录字节守卫

When `agents.defaults.compaction.maxActiveTranscriptBytes` is set, the built-in
runtime triggers local compaction before a run if transcript history reaches
that size. Set a positive byte count or size string such as `"20mb"` to opt
in; `0` or an unset value disables the guard. It does not split raw bytes; it
asks the normal compaction pipeline to create a semantic summary. If compaction
is declined or leaves history over the limit, the turn continues with a bounded
view of recent history. OpenClaw omits the oldest whole turns, keeps tool calls
with their results, and preserves the system instructions and current request.
An oversized historical turn may be omitted in full. This fallback does not
rewrite saved messages or count a failed attempt as successful compaction.
It shows a notice even with compaction notifications disabled; resend any
essential details from omitted history. The bound applies to selected history,
not the fixed instructions, tool definitions, or current request.

For direct Anthropic API-key routes, cleared turn-scoped runtime-context contents
do not contribute to compaction pressure or the fallback window. Saved replay
remains append-only. Event envelopes and history outside the bounded accounting
read still count conservatively. The separate history hydration limit continues
to count raw serialized bytes.

Manual compaction also reports `transcript_bytes` pressure to the context engine
when the configured positive threshold is reached and automatic compaction is
enabled. This lets an owning engine apply the same byte-pressure policy during
manual recovery as during preflight.

The built-in runtime suppresses repeated unsuccessful byte compaction until
the session or limit changes, history shrinks below the limit, or it grows by
another full threshold. Retained history remains available; this is not a
storage-retention limit.

For Codex app-server, see [fresh-thread seed compaction](/plugins/codex-harness-runtime/compaction#compaction-and-transcript-mirror); native compaction remains separate.

<Warning>
字节守卫适用于活跃的 SQLite 转录历史。旧版 JSONL 检查点工件不是当前活跃的压缩目标。
</Warning>

### <a id="history-hydration-byte-limit"></a> H历史水合字节限制

The embedded runtime loads all history since the latest compaction for each model
request, so the history the model sees only grows between compactions and the
provider's prompt cache keeps matching. Token-based compaction is the only step
that shortens it. The loader also has a guard of 16 MiB of serialized model-context
events (private transcript metadata and tool-result details excluded) or 10,000
events. It bounds memory and keeps requests below provider body limits, and it does
not depend on the model's token budget.

Only a session that passes this guard before it compacts (for example, a long run of
screenshots, which count about 2,000 tokens each) loads a shorter view. The loader then
advances the omitted prefix in quarter-cap steps. It prefers complete turns, keeps
tool calls with their results, and reserves the latest compaction summary. Its
existing prefix stays unchanged between steps, including across worker or process
restarts. If the previous turn exceeds the guard, the loader keeps its newest
affordable atomic frames rather than starting the next turn with only the new
prompt. When a retry reloads history in the middle of a turn whose tool results
exceed the guard, the loader keeps the request that opened the turn in front of
those frames, so the retry still sees its task.

The summary request that recovers a cut-off tool turn is the one exception. It answers
for that turn alone under its own cache key, so it stays within eight bytes per context
token. When screenshots fill that bound, it replaces the largest tool-result bodies with
short notices before it drops the turn's request.

This selection does not delete saved history, create a summary, run a memory
flush, or trigger compaction notifications. Use `/compact` when you want semantic
summarization. The normal compaction triggers and the opt-in active-transcript byte
guard are unchanged.

### <a id="compaction-notices"></a> 压缩通知

默认情况下，例行压缩以静默方式运行。降级的摘要始终会生成一条警告，指出较旧的详细信息、标识符或待处理的请求可能会丢失，而 `/new` 或更大的模型可以提供帮助。设置 `notifyUser` 在压缩开始和完成时以及在预压缩内存刷新耗尽但回复仍然继续时也显示简短的状态消息：

```json5
{
  agents: {
    defaults: {
      compaction: {
        notifyUser: true,
      },
    },
  },
}
```

### <a id="memory-flush"></a> 内存刷新

在压缩之前，OpenClaw可以运行**silent内存刷新**来保存持久上下文。 Memory Core 附加到工作区内存文件；另一个选定的内存插件可以通过自己的工具进行持久化，并使用声明的只读查找工具首先检查现有内存。这些工具保留源对话的内存受众和沙箱限制。缺少查找工具会产生警告，但不会阻止持久性。如果策略删除每个声明的持久性工具，OpenClaw 会跳过刷新并继续压缩。

The flush uses the active session model and its normal fallback chain. To keep memory extraction local, use a local model for the session and configure local fallbacks.

内存刷新是可选的维护：失败（包括用尽的重试）不会重置会话或丢弃对话历史记录。如果不需要compaction或者compaction成功，则OpenClaw继续回复；启用 `notifyUser` 后，用尽的刷新重试也会产生降级通知。如果所需的压缩失败，OpenClaw 会报告该失败并保持对话完整，而不是自动重新开始。

See [Memory](/concepts/memory) for details and config.

## <a id="provider-and-engine-behavior"></a> Provider 和引擎行为

### <a id="provider-checkpoints"></a> Provider 检查点

当嵌入式响应提供程序返回压缩窗口时，OpenClaw 会保留完整返回的上下文以及检查点。最近回合历史记录限制不会丢弃符合条件的检查点，并且保留的上下文仍然计入模型的即时预算。保存的检查点限制为16个MiB；过大或不兼容的端点输出使用正常的客户端压缩路径而不是被截断。

成功继续后，当保存的请求前缀仍然与当前检查点、对话和提供者身份匹配时，OpenClaw 使用提供者测量的上下文使用情况。新内容和当前请求开销仍接受本地估计。编辑或不兼容的历史记录会回退到估计，而不更改已保存的对话。

本机 ChatGPT 登录路径在下一个正常模型请求边界（包括已解决的工具轮次之间）使用流式 Codex V2 压缩。它保留正常的请求表面并保存保留的用户消息以及通过现有会话所有者的不透明检查点。失败或取消的流不会安装检查点。在此路线上，手动 `/compact`（带或不带焦点指令）和提供商确认的溢出使用客户端压缩，而不是 V2。有关控制和回退行为，请参阅 [OpenAI 高级配置](/providers/openai/advanced#server-side-compaction-responses-api)。

Reply-level token maintenance and the optional mid-turn precheck defer local recovery to the request boundary (the V2 checkpoint above, or a [warm request](#warm-request-compaction) on other routes) so they cannot preempt it. Memory flushing and transcript-byte maintenance still run. Sessions whose compaction belongs to a configured context engine keep the provider-bound precheck, including saved checkpoint pressure when no matching current-run usage is available.

When the warm request cannot produce a summary, the client compactor runs. The public OpenAI Responses API and native xAI use their compact endpoint by default for that fallback and for `/compact` without focus instructions. `params.responsesCompactEndpoint: false` disables that endpoint for a model. `/compact <focus>` keeps client-side summarization so the instructions apply. A provider-confirmed overflow keeps the client recovery path because compact endpoints also require their input to fit. Endpoint failures fall back to client-side summarization.

一旦准备好前台请求预算，返回的端点窗口也必须适合其固定指令、工具、待处理输入并在 OpenClaw 保存之前进行保留。如果保留的用户消息仍然超出该预算，则客户端压缩会选择较小的最近尾部，而不是重试相同的超大窗口。

返回的窗口逐字保留最近的用户消息，并且在 xAI 上系统也会提示（公共 OpenAI 端点将其接收为 `instructions`）。转录本的准备不会秘密掩盖该内容。丢弃的端点结果或端点故障将记录为警告并附有原因。

如果仅待处理的输入填充了模型的上下文窗口，则恢复会要求较小的消息或较大的上下文模型，而无需重复压缩历史记录。稍后的消息保留其正常的恢复预算。

如果旧版本留下重播所需的完整窗口不可用，OpenClaw 会要求您运行 `/compact`。该命令通过客户端压缩从保存的对话中重建上下文。它不会猜测丢失的提供者上下文或删除记录。

在 Anthropic 记录阈值压缩的模型上，直接 Anthropic API-key 请求要求 API 在输入达到阈值后在普通请求内进行压缩，并且 OpenClaw 在以后的请求中重播返回的摘要。 `params.anthropicServerCompaction: false` 为模型禁用它。如果 Anthropic 返回空摘要，则 OpenClaw 继续发送现有历史记录，并且其客户端压缩仍然是后备。请参阅 [ 人工服务器端压缩 ](/providers/anthropic#advanced-configuration)。

内存刷新会禁用提供程序服务器端压缩，包括 Anthropic 阈值压缩和 OpenAI 内联压缩，因此内存提取会看到未汇总的历史记录。

### <a id="successor-transcripts"></a> 后继转录

上下文引擎可以返回同一代理内的显式压缩后继会话身份、会话密钥和存储。 OpenClaw 在维护、挂钩或重试使用已接受的后继者之前发布它，同时保留当前作者的所有权。之后取消不会回滚已完成的转换。主动回复遵循其剩余会话状态读取的已接受身份；不相关的重置和取消仍然会停止陈旧的工作。工具策略分类保留其独立捕获的会话身份。内置 SQLite 压缩器保留当前会话身份，并且不会创建第二个运行时脚本。

[worker 放置](/gateway/cloud-workers) 无法在压缩期间将所有权转移到不同的会话身份。当展示位置拥有会话时，自定义引擎必须保留当前身份，或者操作员必须在重试之前将会话移回网关。被拒绝的转换会使原始会话和工作人员声明保持不变。

OpenClaw 不创建压缩检查点记录或快照副本。现有的历史记录参考仍然受到正常会话清理的保护；删除检查点控件不会删除存储的对话历史记录。

## <a id="pluggable-compaction-providers"></a> 可插拔压实供应商

插件可以通过插件 API 上的 `registerCompactionProvider()` 注册自定义压缩提供方。注册并配置后，OpenClaw 会将摘要生成委托给该提供方，而不是内置的 LLM 流水线。

Surrounding whitespace in a registered ID is ignored for lookup and duplicate
checks; matching remains case-sensitive. The plugin-owned descriptor is not rewritten.

要使用已注册的提供方，请在配置中设置其 id：

```json
{
  "agents": {
    "defaults": {
      "compaction": {
        "provider": "my-provider"
      }
    }
  }
}
```

设置 `provider` 会自动强制 `mode: "safeguard"`。提供方会接收与内置路径相同的压缩指令和标识符保留策略，而 OpenClaw 在提供方输出后仍会保留最近轮次和拆分轮次后缀上下文。

内置质量审核及其纠正重试仅适用于内置汇总。配置的提供程序输出保留提供程序的现有验证语义。

<Note>
如果提供程序失败或返回空结果，OpenClaw 将通过内置安全摘要器及其配置的质量检查进行回退。提供商本地超时不会绕过这些检查；取消压缩请求仍然受到尊重。
</Note>

## <a id="compaction-vs-pruning"></a> 压缩与修剪

|                  | 压缩                    | 修剪                          |
| ---------------- | ----------------------------- | -------------------------------- |
| **它做什么** | 总结较早的对话 | 截断旧的工具结果           |
| **已保存？**       | 是（在会话转录中）   | 否（仅内存中，每次请求） |
| **范围**        | 整个对话           | 仅工具结果                |

[会话修剪](/concepts/session-pruning) 是一个更轻量的补充，它会截断工具输出而不进行摘要。

## <a id="troubleshooting"></a> 故障排查

**压缩过于频繁？** 模型的上下文窗口可能较小，或者工具输出可能较大。尝试启用 [会话修剪](/concepts/session-pruning)。

**压缩后上下文感觉陈旧？** 使用 `/compact Focus on <topic>` 来引导摘要，或者启用 [内存刷新](/concepts/memory) 以便笔记得以保留。

**需要一个全新开始？** `/new` 会在不压缩的情况下开启一个新会话。

有关高级配置（保留 token、标识符保留、自定义上下文引擎、OpenAI 服务器端压缩），请参见 [Session management deep dive](/reference/session-management-compaction)。

## <a id="related"></a> 相关内容

- [Agent循环](/concepts/agent-loop)：触发自动compaction的回合生命周期。
- [Session](/concepts/session)：会话管理和生命周期。
- [Session pruning](/concepts/session-pruning)：截断工具结果。
- [Context](/concepts/context)：代理轮次的上下文如何构建。
- [上下文引擎](/concepts/context-engine)：可插入上下文组件。
- [Hooks](/automation/hooks/event-types)：内部压缩事件（`session:compact:before`、`session:compact:after`）。
- [插入式挂钩](/plugins/hooks/reference#hook-catalog)：型压实挂钩（`before_compaction`、`after_compaction`）。
- [Goal](/tools/goal) — 持久的每会话目标和 `/goal` 控件
