---
summary: "代码模式错误代码、遥测字段和调试环境变量"
title: "代码模式故障排除"
read_when:
  - "代码模式运行失败，您需要错误代码的含义"
  - "您正在阅读代码模式遥测或轨迹输出"
  - "您需要代码模式会话的调试环境变量"
---

## <a id="error-codes"></a> 错误代码

```typescript
type CodeModeErrorCode =
  | "invalid_input"
  | "runtime_unavailable"
  | "aborted"
  | "timeout"
  | "output_limit_exceeded"
  | "snapshot_limit_exceeded"
  | "internal_error";
```

`invalid_input` covers bad `exec`/`wait` arguments, including retired `language`
and `typecheck` fields, rejected module access, JavaScript syntax errors, unknown/expired/
wrong-scope `runId` values, and too many suspended runs. It also covers an
uncaught nested tool call that the host rejected as invalid input (an
`input_contract` schema mismatch or a tool's own input error); the error names
the missing or unexpected arguments. Host-rejected session-store keys and capacity rejections
also report `invalid_input`, with `TypeError` or `RangeError` and recovery guidance.
Other uncaught tool failures report
`internal_error`. Codes the guest assigns to `error.code` never change the
terminal code. `runtime_unavailable`
covers an unavailable executor or a worker that fails to start or exits
unexpectedly. Check the selected `tools.codeMode.executor` and its plugin
availability; the `quickjs` executor requires the bundled `code-mode-quickjs`
runtime. Explicit selection activates that bundle despite generic plugin disable
or allowlist settings, but an explicit deny or disabled entry still blocks it.
OpenClaw does not switch executors automatically.
`aborted` means the caller cancelled an active `exec` or `wait`; OpenClaw
terminates the worker or drops the suspended run, so that `runId` cannot be
resumed. It is distinct from `timeout`, which means an execution deadline was
exceeded.
`output_limit_exceeded` is reserved for a result that cannot be serialized into
the bounded projection; ordinary oversized successful results are truncated and
remain successful.

JavaScript syntax errors are rejected during source preparation, before any
nested tool dispatch. The bounded diagnostic includes a one-based source line
and column. Malformed JavaScript reports its syntax error before module-access
checks. Correct the source and submit a new `exec`; OpenClaw does not repair
or replay it automatically. Exceptions thrown by valid guest code, including
`SyntaxError`, remain runtime failures.

返回给访客的错误是纯数据；主机 `Error` 实例、堆栈对象和原型不通过 JSON 结果桥传递。该桥接合约并未使 Node 执行者成为安全边界；请参见 [ 代码模式执行器 ](/tools/code-mode/executors)。

`failurePhase` identifies where the terminal error originated. `"input"` means
input validation, such as rejected JavaScript; it does not identify worker
startup or time spent waiting for the worker to accept input. An uncaught
rejected tool call reports `"bridge"`; a new JavaScript error after a successful
call or a caught tool rejection reports `"guest"`. Rethrowing the original tool
error keeps `"bridge"`, including after `wait`. Bridge failure origin and code
come only from host replies. Guest code cannot settle its own pending tool calls
or forge bridge provenance.

When `bridgeDispatchStarted` is `true`, check the destination before repeating a
send or another action that changes state, even for a guest error. A failed `exec`
does not by itself prove that a message was not delivered.

If a new observer fails with `too many suspended code mode runs`, the observed
workload has not necessarily failed. Resume an existing Code Mode `runId` with
`wait`. To collect an already-dispatched process, submit a new `exec` with outer
`awaitResults: true` and poll the original process `sessionId`; required-completion
cells do not need a suspended-run slot. Do not relaunch the workload to recover
its output. Process retention and expiry still apply.

## <a id="telemetry"></a> 遥测

每个结果的 `telemetry` 字段报告：隐藏目录大小和源细分（`openclaw`/`mcp`/`client` 计数）、运行目录的累积 search/describe/call 计数以及代码模式控制工具名称（`exec` 和 `wait`）。 `counterScope` 标识一个计数器的生命周期，在替换或恢复目录时发生变化，但在附加工具或提示策略缩小该目录时保持稳定。

目录拆卸仅保留这些最终聚合诊断，而不保留可执行工具或 VM 状态。如果在 `wait` 正在观察待处理工作时拆卸关闭挂起的运行，则该等待将返回 `failed` 以及 `code: "aborted"` 和最终遥测数据；挂起的调用被取消，并且延续被释放。保留的诊断不授予恢复或修复已关闭运行的权限。

运行元数据（`openclaw agent --json` 中的 `meta.agentMeta`，镜像在 `agent exec --json` 信封上）添加每次运行的统计信息：

- `codeModeEngaged`： `true` 仅当代码模式实际拥有模型工具表面时。这是可靠的参与信号 - 不要从配置或工具名称推断参与：shell 工具也称为 `exec`，并且 `"auto"` 层参与每个模型功能。桥接 OpenClaw 工具表面 （Copilot） 的harness会报告其解析门，因此 `codeModeEngaged: false` 与 `tools.codeMode.enabled=true` 会产生静默无操作可观察。运行自己的本机工具表面 （Codex） 的harness从不使用 OpenClaw 代码模式，因此它们始终读取 `false`；出于同样的原因，未报告任何内容的尝试将标准化为 `false`。 Codex 自己的 `codeModeOnly` 是一个单独的本机功能，该字段不跟踪。
- `assistantTurns`：本次运行中已完成的 assistant/provider 往返次数。
- `bridgeCalls`: the run's cumulative inner bridge counts
  (`{ search, describe, call }`). These are not provider requests. The embedded
  runtime's `meta.toolSummary.calls` includes outer and nested tool terminals,
  so bridge counts can overlap it and must not be added to it.
- `costUsd`：根据运行的累积使用量和模型的成本配置估计 USD 成本（包括缓存 read/write 层）；当模型没有成本数据时省略。

遥测不得包含密钥、原始环境变量值，或超出现有 OpenClaw 轨迹策略之外的未脱敏工具输入。

## <a id="debugging"></a> 调试

Guest exceptions, rejected input, and admitted guest deadlines are logged at
warning level under `agents/code-mode`. Worker startup/crash failures, bridge
infrastructure failures, and output-contract violations remain errors. A bridge
rejection is logged once at its host boundary, including when the guest catches
it; an uncaught rejection does not add a second projected error record.
The server record includes a bounded error category and failure kind, without
message or tool content. Serialized worker errors are restored before
classification; `errorCategory: "object"` in older builds can represent an
ordinary input or guest Error serialized across the worker boundary.
It includes session, agent-run, Code Mode run, outer tool-call, bridge-request,
and executor worker identifiers when available. No debug flag is required. File
logs retain the raw diagnostic; log exports apply their normal redaction.

Missing or ambiguous edit anchors are input errors. Correct the patch or edit
after inspecting the current file. Code Mode never automatically retries failed
guest code or nested tool calls; earlier actions in the cell may have completed.
After three consecutive identical failed calls, the agent's always-on
[tool-error guard](/tools/loop-detection#repeated-tool-errors) blocks that exact
action and gives the model one opportunity to change its approach. Repeating the
blocked action ends the turn with a recorded, visible diagnostic. When no plugin
middleware matches the tool, Code Mode's changing telemetry counters do not reset
this failure streak; changed error results, changed arguments, and successful
calls do. Matching middleware can change the result in place; its final result is
compared in full, including retained telemetry.

Node 工作线程堆耗尽报告 `runtime_unavailable` 以及配置的堆限额和对结果进行分页或保留较少来宾数据的指导。重试之前检查已完成的操作：工作线程终止不会撤消已分派的工具。 Worker生命周期退休原因`crash`记录本机Worker错误，包括堆耗尽； `gc-thrash` 通过近限 GC 看门狗识别退役。两者都与 `failurePhase: "bridge"` 报告的普通刀具报废无关。

JavaScript 标记为 `openclaw-code-mode:user.js` 的故障帧使用提交的 JavaScript 中的行号，不包括内部包装器和无头设置，包括在 `wait` 之后。新单元故障中省略了内部包装器和控制器框架；错误消息仍然共享现有的输出预算。代码模式不接受 TypeScript 源代码或生成编译器诊断。

当代码模式表现与普通工具运行不同的时候，使用有针对性的模型传输日志记录：

```bash
OPENCLAW_DEBUG_CODE_MODE=1 \
OPENCLAW_DEBUG_MODEL_TRANSPORT=1 \
OPENCLAW_DEBUG_MODEL_PAYLOAD=tools \
OPENCLAW_DEBUG_SSE=events \
openclaw gateway
```

For payload-shape debugging, use `OPENCLAW_DEBUG_MODEL_PAYLOAD=full-redacted`.
This logs request shape and the complete tool-name list, without prompt,
message, or tool content.

For stream debugging, use `OPENCLAW_DEBUG_SSE=events` or `peek` for timing
diagnostics without SSE event bodies. Code mode also rejects the final provider
payload if it does not contain exactly one `exec`, one `wait`, and only approved
direct-only tools after the code-mode surface has activated.
