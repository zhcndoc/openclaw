---
summary: "原生 Codex 压缩、OpenClaw 转录镜像和连续性投影"
read_when:
  - "您正在针对本机压缩调整主机镜像压缩"
  - "你需要知道成绩单镜像记录了什么"
title: "Codex 压缩和转录镜像"
sidebarTitle: "压实和镜像"
---

谁拥有 Codex 回合的压缩，以及 OpenClaw 转录镜像保留的内容。 [Codex harness运行时 ](/plugins/codex-harness-runtime) 指南的一部分； [ 每个部分移动的位置](/plugins/codex-harness-runtime#where-each-section-moved) 列出每个部分。

## <a id="compaction-and-transcript-mirror"></a> 压缩和转录镜像

当所选模型使用 Codex harness时，Codex 应用程序服务器拥有本机令牌压力和手动线程压缩。 OpenClaw 单独拥有其转录镜像。有效的超快将本机自动压缩限制为总上下文令牌 260,000 个，保留较低配置的 `model_auto_compact_token_limit` 值。 OpenClaw 在回合前通过本机线程配置应用此限制；更改回快速或标准会在下一回合恢复配置的本机限制。其他层保留其本机压缩设置。

Native token-based compaction does not enforce the inference relay's request-byte
limit. Inline images can exceed that limit before token pressure triggers, and
the compaction request itself can be too large. See
[image-heavy conversation troubleshooting](/plugins/codex-harness/troubleshooting#image-heavy-conversations-exceed-the-request-size-limit).

隐身线程没有持久的恢复源，因此其创建时压缩设置无法就地更改。如果速度更改需要不同的限制，OpenClaw 会保留对话并要求您恢复之前的速度或开始新的隐身对话。如果设置不匹配，则不会发送轮次。

`agents.defaults.compaction.maxActiveTranscriptBytes` bounds older history when
seeding a **fresh** native thread, not during ordinary or heartbeat turns.
Before omitting history not covered by a summary, OpenClaw attempts one host
compaction using the seed's retained-history allowance and reserves a fitting summary.
Whole turns and tool/result pairs stay intact; required instructions and the
active request or runtime-refresh exchange are outside the historical cap.
With compaction disabled, older history is still omitted with a notice;
no-cap defaults and the full saved transcript are unchanged.
The notice appears in the seed and user-facing events. Saved rollout file size
does not trigger thread rotation: it includes history that Codex has already
compacted. Native token-pressure protection and owning-engine compaction with
native follow-up remain in place.

Explicit compaction requests, such as `/compact` or a plugin-requested manual
compact operation, start native Codex compaction with `thread/compact/start`.
OpenClaw keeps the request and shared-client lease open until Codex emits the
matching `contextCompaction` completion item and then reports the compaction
turn as completed. If that terminal turn exceeds the configured compaction
timeout, OpenClaw requests a native turn interrupt. The lease and per-thread
compaction fence remain held until Codex reports terminal state or confirms
the interrupt RPC. If Codex does not confirm within the interrupt grace
period, OpenClaw retires the connection before releasing the fence. Remote
connections also detach the matching thread binding so later work cannot
overlap an unconfirmed remote turn. Other turns on a retired connection fail
and can retry on a fresh client. Client closure, request cancellation, or a
failed compaction turn returns a failed operation.

独立的冷压缩操作不会运行提示构建挂钩或建立普通转弯配置。操作完成后释放其订阅；下一个普通回合将验证配置并通过正常恢复路径刷新通用策略。热压缩仅返回其实际获取的配置所有权。

如果上下文引擎压缩轮换 OpenClaw 会话生成，则下一个 Codex 轮换、压缩或附带问题将继续相同的本机线程，即使网关在提交新一代后立即停止也是如此。只能采用该会话密钥下记录的前任。在恢复的线程执行之前，本机工具目录、连接所有权和监督检查仍然适用。

成功的本地倒带或分支切换是上下文更改。作为转录突变的一部分，它使旧的本机绑定失效，并在返​​回之前释放其订阅。下一个 Codex 回合将使用选定的 OpenClaw 历史记录启动一个新的本机线程；擦除的轮次无法通过本机简历返回。无效的剪切和回滚的转录突变保留了结合。

When OpenClaw projects an existing session's continuity into a fresh Codex
thread, it includes saved compaction and branch summaries, even when no
earlier user messages remain. Context-engine projections preserve those
summary entries too. Summaries stay quoted as prior context, separate from
the current request, and remain subject to the projection's size limits;
oversized summaries or older whole turns can be omitted. This handoff does not
change native Codex compaction ownership.

当上下文引擎请求 Codex 线程引导投影时，OpenClaw 将工具调用名称和 ID、输入形状和工具结果内容投影到新的 Codex 线程中，而无需秘密屏蔽。它不会将原始工具调用参数值复制到该投影中。

镜像包括用户提示、最终助理文本以及应用服务器发出时的轻量级 Codex 推理记录。推理保留键入的 `thinking` 内容，而不是普通的最终答案文本，因此 OpenClaw 的现有推理可见性和历史记录控件适用。 OpenClaw 记录本机压缩开始和终止状态，但它不会公开人类可读的压缩摘要或压缩后 Codex 保留的条目的可审核列表。

同一压缩项的重复完成通知计数一次，并且不重复完成挂钩或活动计划恢复。

由于 Codex 拥有本机线程，因此 `tool_result_persist` 不会重写 Codex-native 工具结果记录。它仅在 OpenClaw 写入 OpenClaw- 拥有的会话转录工具结果时适用。
