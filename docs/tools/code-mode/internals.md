---
summary: "代码模式范围、嵌套工具执行、执行器延续和安全边界"
title: "代码模式内部结构"
doc-schema-version: 1
read_when:
  - "您需要运行时状态、范围或词汇"
  - "您正在审查执行程序边界、类型化工具发现或延续生命周期"
  - "您正在验证高风险部署的安全边界"
---

## <a id="runtime-status"></a> 运行状态

| 方面              | 值                                                                                       |
| ------------------- | -------------------------------------------------------------------------------- |
| 执行者           | Node（`node:vm`，默认），QuickJS-WASI（捆绑插件）                                    |
| Default state       | Auto for catalog-preferred models; explicit agent/model settings take precedence |
| Stability           | Graduated from Labs; Codex Code Mode is a separate harness surface               |
| 目标范围      | 通用 OpenClaw 代理运行                                                                 |
| 安全态势    | Node 为可信主机执行； QuickJS 提供强化的访客隔离                   |
| 面向用户的承诺 | 启用代码模式绝不会静默回退为广泛的直接工具暴露                  |

## <a id="scope"></a> 范围

Code mode 拥有已准备运行的面向模型的编排形态。它不拥有模型选择、通道行为、认证、工具策略或工具实现。

范围：模型可见的 control/direct 工具定义、隐藏工具目录构建、执行器选择、search/describe/call 和会话 JSON 存储的主机回调、挂起的来宾程序的可恢复状态、output/timeout/memory/pending-call/snapshot 限制以及嵌套工具调用的 telemetry/trajectory 投影。

超出范围：提供程序本机远程代码执行、shell 执行语义、更改现有工具授权、持久用户编写的脚本、在来宾代码中打包 manager/file/network/module 访问以及直接重用 Codex 代码模式内部结构。

提供方拥有的工具（例如远程 Python 沙箱）是独立的工具。参见 [代码执行](/tools/code-execution)。

## <a id="terms"></a> 术语

- **Code mode**：OpenClaw 运行时模式，会隐藏与目录兼容的模型工具，并暴露 `exec`、`wait`，以及必需的仅直接使用工具。
- **Executor**：拥有JavaScript评估及其延续的实现。内置Node； QuickJS 是一个捆绑插件。 Core 拥有目录、工具授权和运行生命周期。
- **Guest 运行时**：Node VM 上下文或 QuickJS-WASI VM 评估模型代码。
- **主机桥**：从客户代码返回到OpenClaw的窄JSON-兼容回调表面。
- **Catalog**：在常规工具策略、插件、MCP 和客户端工具解析之后，按运行范围确定的有效工具列表。
- **Nested tool call**：通过主机桥从 guest 代码发起的工具调用。
- **Snapshot**：保存的 QuickJS-WASI VM 序列化状态，使 `wait` 能够继续一个已挂起的 code-mode 运行。
- **Continuation**：暂停单元的执行者拥有的状态。 Node 保留实时工作环境； QuickJS 保留快照。

## <a id="nested-tool-execution"></a> 嵌套工具执行

每个嵌套工具调用都会穿过主机桥并重新进入 OpenClaw，保留：活动代理 ID、会话 ID 和密钥、发送者和通道上下文、沙箱策略、批准策略、插件 `before_tool_call` 挂钩、中止信号、可用的流式更新以及 trajectory/audit 事件。

In-process catalog calls bind the run's watchdog owner even when a tool already
has a hook wrapper. The reply watchdog honors the deadline published by the
tool's execution owner, so a silent command can reach its own exec timeout and
return its error to guest code without losing the reply at the quiet-tool window.
Local and sandbox exec publish an allowance before process preparation, then
replace it with the supervisor's enforced deadline after spawn. A preparation
that hangs can therefore remain pending until the exec timeout plus the
900-second quiet window. Commands without a timeout retain the 900-second window.

When the reply watchdog stops a turn during a bridge wait, the Code Mode
`exec` or `wait` entry in `pendingTools` includes `awaiting`: at most three
outstanding bridge operations, each with `kind: "bridge"`, the fixed bridge
`method`, `deadlineAtMs` (or `null` when unpublished), and `elapsedMs`.
Every pending tool also reports `explicitDeadline`, indicating whether its
execution owner published a deadline. Nested local and sandbox exec entries
include an `awaiting` item with `kind: "exec"`, `phase: "preparing"` (before
spawn, including approval and sandbox preparation) or `"running"` (after spawn),
and `deadlineSource`: `"default"`, `"explicit"`, or `"none"`. The last value
identifies disabled timeouts or services without a configured timeout.
This diagnostic reads the cell's existing pending frontier and execution-owner
deadlines. It records no arguments, results, paths, or guest content and does
not change watchdog timing.

Completed nested calls persist as bounded display-only activity, retaining
their original parent and invocation ids across history reloads. Provider replay
contains only the actual model calls; child activity adds no synthetic model turns.
Nested invocation ids include the cell's replay identity, so a provider can reuse
a tool-call id in a later assistant response without colliding with earlier activity.
Replaying the same call within the same run and assistant response preserves its nested ids.
Runtime transcript views omit these persisted payloads. Finalization and agent-end
hooks read the accepted activity for their attempt from the transcript when needed.
If a `before_message_write` hook suppresses a nested activity row, finalization and
agent-end hooks omit that activity too. The successful tool still counts as completed
for turn settlement; suppressing its display history does not undo its execution.
Terminal tool and activity events are published only after the nested activity
append is accepted. Effect and replay-safety evidence is captured before that
append, so a persistence failure cannot undo a known tool effect or make it safe
to repeat. Lifecycle accounting settles from the captured outcome even when
cancellation, supersession, or persistence failure suppresses terminal presentation.
Starts and partial updates remain transient. Older missing child
history cannot be reconstructed from source code or outer results.

Thrown tool errors are catchable. Returned values may instead report failure.
Follow the tool's result contract, and inspect possible effects before retrying.
If guest code does not catch an error, `exec` or `wait` returns a failed tool
result and the agent can continue normally. A rejected program cancels its
remaining bridge calls instead of waiting for replies it can no longer consume.
Successful programs still drain every dispatched call. Cancellation does not
undo actions a tool already performed. Follow the
[tool-error guidance](/tools/code-mode/quickstart#recover-from-tool-errors) to inspect possible partial
effects before choosing another action. Network-controlled tool output and errors
retain their existing untrusted-content wrapping and sanitization; continuing
after a failure does not grant new permissions or replay completed side effects.

A suspended cell is parked, not abandoned: its pending calls keep running so
`wait` can deliver their results. A rejected program, canceled cell, expired
continuation, or closed catalog abandons pending results and aborts those calls.
For worker-hosted Gateway tools, a transport wait that rejects (including a
request timeout) also abandons that invocation and requests remote cancellation.
This does not add a tool deadline or undo completed effects; tools must honor
their abort signal to stop ongoing work and release resources.

嵌套调用遵循每个工具的 `executionMode`。 `"sequential"` 工具等待较早的目录调用完成并阻止稍后的调用，直到其结果被接受。具有并行功能的调用可以在下一个顺序调用之前重叠。使用相同的运行目录在单元之间共享调度；单独的目录保持独立。当呼叫者或目录关闭时，排队的呼叫将被取消。

`maxPendingToolCalls` 限制了正在进行的桥接请求的大小，而不是普通 `Promise.all` 批次的大小。超出该上限的呼叫和计时器将与 [Swarm](/tools/swarm) 请求一起在来宾中等待。使用现有接受的网桥限制上限，最多可以对 128 个普通请求进行排队，与配置的正在进行的上限无关。 Swarm 启动、注释和结果等待不会消耗此普通配额；他们现有的组、内存和延续限制仍然适用。排队输入和请求身份保留 `wait`； `clearTimeout` 删除排队定时器而不启动主机定时器。排队定时器的延迟在获得桥接时隙时开始。来宾延续在等待请求重新填充可用槽之前运行，并且快速请求仍然在同一 `exec` 或 `wait` 内耗尽。

创建超出队列配额允许的普通请求会导致工作线程失败，并显示 `invalid_input` 和等待较小批次的指导。捕获即时 JavaScript 错误并不承认部分批次：不会调度来自该同步前沿的新调用。早期的工人腿可能已经有运行工具；检查它们的效果而不是重放单元格。排队不会提高内存、快照、时间或无头总工具调用限制，也不会绕过取消和策略检查。

## <a id="run-and-snapshot-lifecycle"></a> 运行和快照生命周期

Catalog descriptors and their rendered prompts are shared across attempts, runs,
and sessions when the finalized tool definitions match. The process retains at
most 32 prepared catalogs, limited to 1 Mi characters of schema and key per catalog
and 4 Mi characters across the cache. Native and published schemas use the same
content fingerprint. The cache shares immutable
data. Changes to tool selection, descriptions, or projected schemas select a
different catalog; unchanged inputs preserve identical prompt bytes. Unpublished
remote schemas remain opaque and do not enter the shared cache.
Client projections share only their metadata; their advertised input remains
`unknown`, and the live schema stays with the current run's describe/call path.

Executable tools, hooks, abort signals, counters, and result stores remain owned
by the current run. Terminal cleanup releases those bindings; cached descriptors
never keep a completed run executable.

每个新的 `exec` 都会启动一个新的 JavaScript 上下文。变量、函数和导入永远不会在单元之间传递； `wait`延续了原来的电池。

每次 code-mode 运行都会通过一个以内存中的 `runId` 为键的映射进行跟踪（不会持久化到磁盘或数据库）。`exec`/`wait` 会返回三种结果状态之一：`completed`、`waiting` 或 `failed`。

- A `waiting` result retains an executor continuation, pending bridge requests, and
  scoping metadata (agent run id, session id/key) until `wait` resumes it or
  it expires. Successful completion of the observing tool call or model response
  leaves this parked work available. Cancellation of an active `exec`/`wait`,
  the parent run, or its catalog still cancels the cell and pending calls.
- Expiry, wrong-session, wrong-run, and unknown/already-resuming `runId`
  values do not produce a distinct terminal status; they surface as a
  `failed` result (`code: "invalid_input"`) with a message such as `code mode
  run is unavailable or expired.` or `code mode run belongs to a different
  session.`.
- A 运行的延续一旦稳定到 `completed` 或 `failed` 就会被释放，或者在网关关闭时被删除。重启后，延续不会继续存在；提交的会话存储值可以。
- OpenClaw caps the number of concurrently suspended runs per process (64) and
  rejects new suspensions past that cap with `too many suspended code mode
  runs.`. Cells submitted with outer `awaitResults: true` retain ownership through
  completion instead of publishing a suspended run, so they do not reserve a
  slot. They still obey tool authority, cancellation, and execution limits.

选定的执行器在单元的生命周期内保持固定。挂起状态受上述每个进程上限和 `snapshotTtlSeconds` 的限制。在将挂起的工作交给网关之前，QuickJS 还会根据 `maxSnapshotBytes` 检查序列化的 VM 大小（包括引擎元数据）。 Node 保留了一个实时工作线程，并且没有要测量的序列化快照。这些限制和 `memoryLimitBytes` 不是网关 RSS 的总限制；工作线程开销和主机端工具值也会消耗内存。 Node 的 `memoryLimitBytes` 在老一代和年轻代之间配置尽力而为的 V8 工作堆预算，受引擎最低要求的影响。它包括工作线程运行时分配并排除外部缓冲区。延续报告的保留字节是诊断估计，而不是强制保留或聚合内存配额。 Node 的实时上下文可以使用比大小受限的 QuickJS 快照更多的总主机内存。请参阅 [ 代码模式执行器](/tools/code-mode/executors#understand-waits-and-limits)。

显式 `results.save(value)` 引用在现有承认的目录寿命中保持标准化 JSON，独立于每个单元的 VM 和输出预算。除了单元的程序数据收件箱之外，存储最多允许 64 个条目和 `min(memoryLimitBytes, maxSnapshotBytes)` 编码的 JSON 字节（默认情况下为 10 MiB）。这是逻辑数据限额，而不是进程 RSS 限制。容量错误保留现有条目；删除释放了它们的容量。加载返回的分离副本并将网络内容来源转发到接收单元的正常不受信任输出包装器中。

Interactive cells also retain final structured JSON automatically when byte or
model-result fitting would otherwise truncate it. The worker serializes the
final value once and retains at most the larger of the display allowance and
the existing memory/snapshot data allowance; only eligible interactive cells
request this capture. Catalog admission checks remaining bytes and entries
before parsing another full JSON copy for bounded preview construction. The
normalized string moves into the same store. Final projection reserves a usable
reference before allocating the remaining display space to sampled descriptions
and output; an undisplayable reference is released. Failed admission remains a
successful partial result with a precise non-retention reason. Headless execution does not allocate automatic references.

目录拆卸、替换、限制和承认运行的中止清除保存的数据。附加的客户端工具保留相同的结果存储生命周期，包括已经停放在 `wait` 中的单元。每个单元在执行之前都会捕获该存储，因此过时的单元无法采用替换存储或在权限更改后保留引用。保存的引用是数据快照，而不是执行权限。它们会在当前回复结束时过期，并且不会在网关重新启动后继续存在。切勿重复使用先前回合中的参考 ID；使用会话存储来存储稍后需要的小值。

### <a id="session-store-persistence"></a> 会话存储持久性

`await store(key, value)` 和 `await load(key)` 在两个执行器下使用与 `results` 相同的异步主桥和共享访客控制器。核心在由 `runId` 键入的单元状态中保留挂起的写入，因此它们可以在 Node 的实时延续和 QuickJS snapshot/restore 中生存，而无需扩展执行程序协议。加载覆盖单元的缓冲集并删除运行的已提交会话存储投影。

The projection is initialized lazily at the first store operation and shares
the admitted catalog/result-store lifetime. For a persisted session, core uses
the off-thread transcript maintenance reader to select store entries on the branch
ending at the live session's current leaf. This includes custom entries older
than the live manager's bounded hydration window. An unmatched leaf fails the
operation rather than exposing a different branch. Subsequent operations use
the projection, applying this run's own commits without rescanning the branch.

Across admitted runs, core retains the projection's transcript rewrite generation,
leaf, and admitted raw sequence. The worker reads only the appended suffix when
it forms a direct branch extension, bounded to 256 events and 1 MiB. An unchanged
suffix returns no writes. Divergent branches, rewrites, and larger or non-linear
suffixes use the canonical branch selector. Both paths validate historical
shapes, keys, and provenance in the reader, then return only each key's final
write or delete. Cold replay folds each selected store payload before reading the
next, so superseded snapshots do not accumulate in the reader. The main thread
applies that compact result in the attributed
`sessions.transcript-maintenance:apply` task; superseded values never cross the
worker boundary.

The existing replay cache retains at most 16 sessions, 1,024 live keys per
session, and 8 MiB of accounted JSON and metadata. Session removal and database
shutdown discard retained projections. Replay encodes only surviving values and
checks the final projection's budget; commit admission owns historical budget
checks. Loaded values remain detached copies, and persisted bytes do not change.

只有设置 `completed` 的单元才会提交其非空写入集。核心附加一个类型为 `openclaw.code-mode-store` 到 `appendCustomEntryAsync` 的 `custom` 条目，然后更新投影。条目记录设置、删除和每个密钥的网络内容来源。失败、超时、中止、过期和处置的单元会丢弃其缓冲区。如果追加失败，完成的结果会带有警告，并且投影保持不变。

The transcript is the persistence owner: no separate database table, sidecar,
or disk cache is created. Replay follows branch ancestry, survives compaction,
and excludes other branches' writes. Custom entries stay outside model context.
Loading a flagged value marks the receiving cell's runtime as containing
network content, preserving the normal untrusted-content wrapper across turns.
Store operations are unavailable in headless execution or
without a bound session manager. See the
[guest store contract](/tools/code-mode/guest-api#session-store) for data limits.

## <a id="quickjs-wasi-runtime"></a> QuickJS-WASI 运行时

捆绑的 `code-mode-quickjs` 执行器插件拥有其 `quickjs-wasi` 依赖项和工作器实现。选择 Node 不需要加载 WASM 运行时。

运行时职责：compile/load、QuickJS-WASI、WebAssembly模块；每次代码模式运行或恢复创建一个隔离的 VM；通过稳定名称注册主机回调；设置内存和中断限制；评估JavaScript；排出待处理的工作；快照暂停VM状态；恢复 `wait` 的快照；在终端状态后处理 VM 句柄和快照。快照缓冲区直接在工作线程和网关之间传输，无需通过存储序列化格式复制 VM 堆。

运行时在 Node.js worker 线程中执行，位于 OpenClaw 的主事件循环之外。来宾无限循环不得无限期阻塞 Gateway 进程； worker 的中断处理器会独立于来宾代码的配合，强制执行墙钟超时。

## <a id="node-runtime"></a> Node 运行时

Node 执行器在网关主事件循环之外的新 `node:vm` 上下文中评估 JavaScript。它使用与 QuickJS 相同的访客控制器和 JSON 工具桥。暂停会保留工作人员、上下文和待处理的承诺； `wait` 继续该上下文而不重播源。取消、到期、最终结果和关闭会释放保留的执行。

After successful completion, Node keeps up to eight idle workers. Surplus
workers have a three-minute cooldown from their last completion, so recurring
bursts reuse recently needed capacity. The most recently completed compatible
worker remains warm until pressure, health, runtime rotation, or host shutdown
retires it. The combined nominal warm-heap budget is 512 MiB with the default
64 MiB per worker, or 8 GiB at the maximum 1 GiB per-worker configuration;
external allocations are excluded, so this is not an RSS limit.
Reuse requires the same runtime entry and heap limit. Serial work reuses the
most recently completed matching worker so surplus workers from an earlier burst
can expire instead of having their idle deadlines repeatedly reset.
Reuse stays within the creating Gateway or CLI command lifetime; closing that
host joins worker retirement. Standalone executor calls without a host close
their completed worker immediately. Each new cell still gets a fresh VM context.
Runtime-entry changes and critical memory pressure retire idle workers; memory pressure does not discard suspended
continuations. Failed, timed-out, or aborted cells retire their worker.

工作人员监督将失控的计算排除在主事件循环之外。工作线程和 `node:vm` 都不提供操作系统安全边界。使用[执行器指南](/tools/code-mode/executors)选择合适的信任模型。

## TypeScript

TypeScript-style 签名通过快速索引、目录句柄和 `API.read` 声明文件描述模型的工具输入和输出。未知输出保留为 `unknown`，并且声明不会授予对其他工具的访问权限。

Executable cells are plain JavaScript. Code Mode does not load a TypeScript
compiler, strip annotations, or typecheck the program. The selected engine parses and runs
the JavaScript directly. Tool calls still use the existing runtime input and
output validation, policy, and approval owners. Local input validation keeps the
tool's provider-neutral contract when a provider requires a projected schema;
an explicit tool-owner execution contract still takes precedence.
A later call can fail after
earlier calls have produced effects, so follow the
[recovery guidance](/tools/code-mode/quickstart#recover-from-tool-errors) before
retrying a failed cell.

## <a id="security-boundary"></a> 安全边界

Node 是可信执行的默认执行器。其预期的全局变量和模块防护不会使 `node:vm` 成为安全边界。模型输出可能会受到即时注入的影响；当来宾必须与主机隔离时，选择捆绑的 QuickJS 执行器。

QuickJS 在 WASM 来宾中执行，没有环境文件系统、网络、子进程、环境或模块访问。它使用引擎内存和中断限制、父挂钟截止日期和有界序列化快照。

两个执行器都在主事件循环之外运行，使用相同的 JSON 工具桥，强制输出和挂起调用上限，并在超时、中止、会话结束或到期时释放延续。 Core 保留工具策略、批准、挂钩和会话所有权。对代码模式和工具搜索控制工具的递归访问被排除在来宾目录之外。这些共享工具检查不包含 Node VM 转义，并且授予强大的工具仍然会向 QuickJS 来宾授予其功能。有关面向操作员的选择和 OS 隔离指南，请参阅 [ 代码模式执行器](/tools/code-mode/executors)。
