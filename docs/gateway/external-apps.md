---
summary: "外部应用、脚本、仪表板、CI 作业和 IDE 扩展的当前集成路径"
title: "面向外部应用的 Gateway 集成"
sidebarTitle: "外部应用"
doc-schema-version: 1
read_when:
  - "你正在构建与 OpenClaw 通信的外部应用、脚本、仪表板、CI 作业或 IDE 扩展"
  - "你正在 Gateway RPC 和 Plugin SDK 之间进行选择"
  - "你正在与 Gateway 的 agent 运行、会话、事件、审批、模型或工具集成"
  - "你正在将托管控制器与外部唤醒调度器配对"
---

外部应用通过 Gateway 协议与 OpenClaw 通信：WebSocket 传输加上 RPC 方法。当脚本、仪表板、CI 作业、IDE 扩展或其他进程需要启动 agent 运行、流式接收事件、等待结果、取消工作或检查 Gateway 资源时，请使用它。

<Note>
  对于 npm 包、设备配对、重新连接恢复、历史记录、订阅和批准，请从 [ 构建网关客户端 ](/gateway/clients#install-the-packages) 开始。安装指南固定了经过验证的稳定 `2026.8.1` 软件包，并解释了软件包和线路版本如何影响兼容性。如果您的应用程序将网关作为子进程进行监管，另请阅读 [Embedding OpenClaw](/gateway/embedding)。
</Note>

<Note>
  本页适用于运行在 OpenClaw 进程之外的代码。运行在 OpenClaw 内部的插件代码应改用文档化的 `openclaw/plugin-sdk/*` 子路径。
</Note>

## <a id="what-is-available-today"></a> 当前可用内容

| 表面                                                       | 状态          | 用途                                                                                    |
| ------------------------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------- |
| [网关客户端指南](/gateway/clients#install-the-packages) | 稳定的包 | npm 包、身份验证、重连、历史记录、事件、审批和版本策略。                |
| [嵌入导轨](/gateway/embedding)                         | 发布序列   | 子进程环境、就绪状态、生命周期、恢复、RPC 所有权和打包。      |
| [Gateway 协议](/gateway/protocol)                         | 就绪           | WebSocket 传输、连接握手、身份验证范围、协议版本控制和事件。         |
| [网关协议 RPC 方法](/gateway/protocol/rpc-methods) | 就绪           | 用于代理、会话、任务、模型、工具、工件和审批的当前 Gateway 方法。 |
| [`openclaw agent`](/cli/agent)                                | 就绪           | 当通过 shell 调用 CLI 已足够时，用于一次性脚本集成。                           |
| [`openclaw message`](/cli/message)                            | 就绪           | 从脚本发送消息或执行频道操作。                                             |

## <a id="recommended-path"></a> 推荐路径

1. 运行或发现一个 Gateway。
2. 通过 [Gateway 协议](/gateway/protocol) 连接。
3. 从[网关协议RPC方法](/gateway/protocol/rpc-methods)调用记录的RPC方法。
4. 固定你所测试的 OpenClaw 版本。
5. 升级 OpenClaw 时重新检查 RPC 参考。

对于代理运行，请从 `agent` RPC 开始，并将其与 `agent.wait` 配对，以获取最终结果。对于持久会话状态，请使用 `sessions.*` 方法。对于 UI 集成，请订阅 Gateway 事件，并且只渲染你的应用能够理解的事件族。

当回合排队时，`agent.wait` 可以返回 `status: "pending"`。没有终端元数据的超时响应意味着等待已过期；继续等待或消耗生命周期事件。终端 `status: "error"` 可以表示取消：`stopReason: "superseded"` 表示较新的会话编写器替换了运行。在展示结果时保留这个理由。

## <a id="cooperative-host-suspension"></a> 协作式主机挂起

冻结或快照正在运行进程的宿主控制器可以使用无主机偏向的挂起握手：

1. 停止接收由宿主控制的外部入口流量。
2. Call `gateway.suspend.prepare` with a stable, unique `requestId`. Keep
   `drain: false` and `terminalPolicy: "preserve"` to require an idle Gateway.
3. If the response is `busy`, keep the process running and retry later.
4. 如果响应是`ready`，则保存返回的`suspensionId`，然后冻结或快照`expiresAtMs`之前的进程。
5. 解冻后，或者如果放弃暂停，则通过现有或新认证的 WebSocket 使用该 `suspensionId` 调用 `gateway.suspend.resume`。 CLI 等效项是 `openclaw gateway suspend` 和 `openclaw gateway resume <suspensionId>`。

A draining or prepared Gateway accepts authenticated operator WebSocket
connections, allowing a controller to reconnect and check, renew, or release
its own lease. New node and worker connections remain fenced. A prepared
Gateway fences new work. During a drain lease, an operator can still look up and
answer a pending approval or question by its exact ID. An already-connected
node can send progress or the result for its own pending invocation. Unrelated
requests stay fenced. The control exceptions are `gateway.suspend.*` and one
exact predecessor-bound restart. That restart requires a non-safe
`gateway.restart.request` whose `target` matches the live Gateway lock; safe and
untargeted restart requests remain fenced. That restart RPC exception is not
available while the Gateway is still draining. Controllers may reconnect after thaw and
call resume. The
[Admin HTTP RPC plugin](/plugins/admin-http-rpc) remains available for hosts
that cannot speak WebSocket at all. If every control path is lost, the
lease expiry reopens admission automatically: 45 seconds for a drain, or two
minutes for an idle freeze/snapshot lease.

Closing the Gateway cancels background work queued by operator reconnects without
waiting for suspension expiry.

生命周期操作员请求优先于不相关的排队工作。它们的身份验证、实时权限检查和相同连接突变顺序仍然适用。 Hello 不会等待会话成员身份刷新：人们仍然可见，而待观看的会话引用将被忽略，直到后续状态发布为止。

The hello snapshot includes `suspension: { phase }`, and `gateway.suspension`
events publish admission changes immediately. The phase is `accepting`,
`preparing`, `draining`, or `prepared`; neither surface exposes suspension IDs.
The Control UI's bottom-left connection indicator shows **Suspending…** during
preparation or draining and **Suspended** while prepared, including in Settings.
It clears when suspension admission reopens, not when a request succeeds.
Offline and restart indicators take precedence; there is no separate resuming phase.

RPC 合约如下：

- `gateway.suspend.prepare` — `operator.admin`；参数 `{ "requestId": "stable-host-operation-id", "terminalPolicy": "preserve", "drain": true }`
- `gateway.suspend.status` — `operator.read`；参数 `{ "suspensionId": "id-from-prepare", "includeLifecycle": true }`
- `gateway.suspend.resume` — `operator.admin`；参数 `{ "suspensionId": "id-from-prepare" }`
- `gateway.suspend.handoff` — `operator.admin`; params
  `{ "suspensionId": "id-from-prepare", "target": { "pid": 123, "processInstanceId": "id-from-system-info" }, "commit": true }`

`terminalPolicy` and `drain` are optional. `terminalPolicy` accepts `"preserve"`
or `"terminate"` and defaults to `"preserve"`. `drain` defaults to `false`.

With these defaults, preparation returns `busy` for tracked work, including open
terminals. The deprecated `gateway.restart.preflight` preview can miss open
terminals and pending chat writes. Check that the work you expect has finished,
then use default preparation to reserve the idle interval.

`"terminate"` excludes open terminal sessions from the active
count and blockers. Neither policy closes terminals during preparation.

With `drain: true`, preparation can return `ready` immediately while agents or
terminals remain active, even under `"preserve"`. Readiness in this mode requires only
that protected writes, including final chat-state writes (`terminal-persistence`),
have settled. Committing shutdown can abort running turns and end terminal commands.

IDs are trimmed, must contain a non-whitespace character, and are limited to
128 characters. A busy prepare result has `status: "busy"`, `reason`,
`retryAfterMs`, `activeCount`, `blockers`, and `writeCustody`. Older Gateways can
omit `writeCustody`. In that case, pending writes are unknown.
An idle Gateway returns the following prepare result.

```json
{
  "status": "ready",
  "suspensionId": "2c3f...",
  "expiresAtMs": 1770000000000,
  "activeCount": 0,
  "blockers": [],
  "writeCustody": []
}
```

If `drain: true` finds pending protected writes, preparation holds admission closed,
pauses automatic cron scheduling, and returns the following response.

```json
{
  "status": "draining",
  "suspensionId": "2c3f...",
  "expiresAtMs": 1770000000000,
  "retryAfterMs": 5000,
  "activeCount": 2,
  "blockers": [
    { "kind": "root-request", "count": 1, "message": "1 active gateway request(s)" },
    { "kind": "terminal-persistence", "count": 1, "message": "1 pending terminal session write(s)" }
  ],
  "writeCustody": [{ "phase": "terminal-persistence", "count": 1 }]
}
```

Already-admitted work and its owned completions continue until shutdown commits.
Unrelated new work stays rejected while the lease is held. A ready prepare result
still includes `activeCount` and `blockers`, which can show remaining activity.

Drain leases expire **45 seconds after initial preparation**: a 30-second drain
budget plus 15 seconds for handoff or cleanup. Repeating prepare, polling, and
reaching `ready` do not extend that deadline. A lost controller therefore cannot
leave users fenced for minutes. RPC connections may close and reconnect without
releasing the lease; CLI and HTTP controllers use separate connections for each
call. A successful handoff must commit shutdown before expiry. Expiry never
interrupts admitted work or discards pending writes; it resumes scheduling and
reopens admission, logging a warning. Controllers must defer if they cannot
complete handoff within the deadline. Entry and exit logs identify the owner
request, lease, caller, and reason; suspension IDs remain absent from public
presence events.

Poll `gateway.suspend.status` with the returned `suspensionId`, honoring
`retryAfterMs`. A held drain recommends five-second polling so completed work
does not leave new work waiting through the longer busy-preparation retry.
While protected writes are pending, drain status returns `status: "draining"` with
`expiresAtMs`, `retryAfterMs`, `activeCount`, `blockers`, and `writeCustody`.
Each status call inspects current activity and protected writes. Polling never
waits for writes, cancels work, releases custody, or renews the lease. The handoff owner
checks write custody again before authorizing a stop. If a final chat write arrives
after readiness, handoff waits for settlement within the original 30-second drain
budget; it does not consume the 15-second cleanup grace or extend the lease.
Unsettled writes still return `UNAVAILABLE`. The refusal message, Gateway log, and
RPC error `details.terminalPersistence` include the pending count, oldest observed
terminal-event age in milliseconds (`null` when unavailable), and up to eight
redacted run IDs, each capped at 256 characters. Session keys are omitted.
Idle freeze handoffs remain immediate.
Once protected writes settle, drain status returns `ready` with `expiresAtMs` and
`writeCustody`. Ready status omits `activeCount` and `blockers`, even if activity
remains.
Opt into lifecycle metadata with `includeLifecycle: true` to receive `ownerId`,
the original `requestId`; draining status also includes `phase: "draining"`.
Use an updated response validator when requesting this metadata.
Status returns `{"status":"running"}` when no suspension is held; querying a
different active lease returns a conflict without exposing its identifiers.
Resume returns `{"ok":true,"status":"running","resumed":true}`; repeating it
after a successful resume returns `resumed: false`.

专用 `openclaw gateway suspend` 命令保留其现有的仅拒绝行为。控制器可以通过任何网关客户端或通用 CLI RPC 命令请求排出模式：

```bash
openclaw gateway call gateway.suspend.prepare \
  --params '{"requestId":"host-operation-1","terminalPolicy":"preserve","drain":true}' \
  --json
openclaw gateway call gateway.suspend.status \
  --params '{"suspensionId":"<suspension-id>"}' \
  --json
openclaw gateway resume '<suspension-id>'
```

For a release update, the same handshake can exclude open terminal sessions
from activity diagnostics with `terminalPolicy: "terminate"`.

```bash
openclaw gateway call gateway.suspend.prepare \
  --params '{"requestId":"release-update-1","terminalPolicy":"terminate","drain":true}' \
  --json
```

Wait for `ready` before the checked restart. Preparation is reversible.
Terminal commands and scrollback are not recovered after restart. See
[Restart recovery](/gateway/restart-recovery#what-is-not-resumed).

An external deployment controller that explicitly authorizes interrupting
remaining work can instead call `gateway.suspend.handoff` after its own graceful
drain budget. Allow at least 30 seconds for the handoff response (for the generic
CLI RPC command, pass `--timeout 30000`). The target must match the `pid` and
`processInstanceId` obtained from `system.info` before suspension. With `commit: true`, the host commits shutdown
immediately once write custody is clear and returns
`{ "status": "committed", "suspensionId": "...", "expiresAtMs": ... }`.
Admission stays closed even after the original lease expires. The controller
still owns the native service stop and replacement; it must proceed without
requiring the retired suspension to remain ready or the old process to stay alive.

Omitting `commit` preserves the existing public RPC contract for controllers
that send their own signal. This arms
restart cleanup for that exact lease and host iteration's next `SIGTERM`; it
does not send a signal or create a successor. The controller still owns the
native service restart. A successful response is
`{ "status": "armed", "suspensionId": "...", "expiresAtMs": ... }`.

The arm expires with the lease. Repeating prepare or handoff does not extend
armed authority. Resume, replacement, another accepted lifecycle action, or
host retirement invalidates it. Pending final-chat persistence refuses arming
and is checked again when `SIGTERM` consumes the arm. If that check refuses,
the Gateway logs the refusal and retains ordinary graceful-stop behavior.
An accepted handoff uses the standard graceful-shutdown marker and abort path,
then exits for the external controller. Ordinary committed stop/restart also
marks running root sessions and aborts active work promptly. Controllers must defer on unsupported methods or
refused handoffs; a draining lease alone never authorizes interruption.

一旦关闭提交，包括在暂停期间安装替换的重新启动，同一所有者仍然可以轮询 `status: "draining"`。对于 `includeLifecycle: true`，它还接收 `phase: "interrupting"`。在经过身份验证的操作员重新连接期间，所有权和外来令牌冲突保持稳定；节点和工作连接仍处于隔离状态。旧租约到期后，关闭记录仍然可用；这是关闭进程，而不是可更新租约或冻结进程的许可。提交关闭后，恢复被拒绝。服务器拆卸前所有者记录`phase: "exiting"`； RPC 当拆卸关闭请求准入和传输时访问结束。这些事实保留在内存中，直到进程退出或下一个进程内生命周期重置它们。

正在运行的网关服务于该合约；进行较新的安装不会改变老居民的反应。仅当支持生命周期元数据的网关版本运行时才请求生命周期元数据。司机仍然必须验证其确切的前任并通过其生命周期所有者处理运输关闭。

A competing request ID returns retryable `UNAVAILABLE` with `retryAfterMs`.
Resume and lease expiry request cron scheduling to resume, then reopen admission.
Cron worker refresh failures are reported in logs; suspension does not add a
separate fail-closed scheduler recovery loop. A mismatched resume ID returns
`INVALID_REQUEST`. Prepare is subject to the
Gateway's control-plane write limit of 30 attempts per minute; honor the
returned retry delay. WebSocket clients are bucketed by device and IP. Admin HTTP
controllers are bucketed by resolved client IP, so controllers behind one
proxy can share a budget.

Preparation closes new root/session/command admission, pauses automatic cron
ticks, and inspects work synchronously. Without drain mode, activity causes
`busy` and admission reopens. Drain mode holds admission closed while protected
writes settle and after readiness. Already-owned cron completion and
reconciliation continue.

The lease budget starts before work inspection: 45 seconds with `drain: true`,
or two minutes for refuse-only freeze/snapshot preparation. Preparation that
exhausts its budget resumes scheduling and fails instead of returning an expired
lease. Clock rollback does not extend the budget. Repeat `prepare` before
`expiresAtMs` with the same `requestId`, terminal policy, and drain mode to
observe the same `suspensionId`; changing any of those values conflicts with the
existing lease. Only refuse-only leases renew, and only before a restart handoff
is armed. Use `status` for routine polling to avoid consuming the write budget. Explicit resume and lease expiry
restore scheduling before reopening admission. Leases remain in memory and
disappear if the Gateway process exits.
Restart emission that becomes due during a ready lease waits until the lease
resumes; an in-flight restart makes preparation return `busy`.

在排空或准备就绪时，`/healthz` 保持活动状态，并且 `/readyz` 返回 `503`。本地或经过身份验证的就绪响应包括 `gateway-draining`；未经身份验证的远程检查仅收到 `{ "ready": false }`。 HTTP 运行状况检查、经过身份验证的操作员 WebSocket 连接的暂停方法以及已启用的管理 HTTP RPC 路由仍然可用。其他不相关的 RPC 返回可重试的 `UNAVAILABLE`。内置HTTP用户工作路由和普通插件HTTP路由，包括OpenAI-兼容的API、tool/session操作、节点监视和配置的钩子，返回`503`和`error.code: "gateway_unavailable"`。新插件拥有的WebSocket升级也返回`503`；这涵盖了升级所有权，而不是稍后通过已建立的插件套接字执行的工作。

This handshake does not persist incoming messages, stop third-party channel
transports, or control the hosting platform. The host must fence its ingress
before preparation and remains responsible for wake, snapshot/freeze, and
stop. `activeCount` is the aggregate tracked-work count, while `blockers`
contains non-zero native category counts and bounded summary messages. Categories
include `background-exec`, `cron-run`, `agent-run`, `acp-run`, and
`media-generation`, alongside request, queue, reply, session, and terminal work.
A single job can count in several categories. Blocker messages can include
run IDs and session keys. Redact them before sharing the response.
Channel health checks, maintenance, cache refresh, established plugin WebSocket
sessions, and unregistered plugin work can remain active.
The hosting platform must freeze or snapshot the full process tree and its
filesystem consistently; unregistered work cannot be proven idle by this first
contract.

<Tip>
  对于主机唤醒调度，请将 OpenClaw-faceing 部分保留在进程内插件中，并将完整快照发送到外部主机适配器。再次应用相同的快照一定不会产生额外的效果。托管控制器不应导入插件 SDK 或从事件增量重建 cron 状态。请参阅 [ 安全外部 cron 投影](/plugins/hooks/lifecycle#safe-external-cron-projection)。
</Tip>

## <a id="app-code-vs-plugin-code"></a> 应用代码与插件代码

当代码位于 OpenClaw 之外时，使用网关 RPC：

- 启动或观察 agent 运行的 Node 脚本
- 调用 Gateway 的 CI 作业
- 仪表板和管理面板
- IDE 扩展
- 不需要成为通道插件的外部桥接
- 使用假或真实 Gateway 传输的集成测试

当代码在 OpenClaw 内运行时，使用插件 SDK：

- provider 插件
- channel 插件
- 工具或生命周期钩子
- agent harness 插件
- 受信任的运行时辅助工具

外部应用不应导入 `openclaw/plugin-sdk/*`；这些子路径是供 OpenClaw 加载的插件使用的。

## <a id="related"></a> 相关内容

- [构建网关客户端](/gateway/clients)
- [嵌入 OpenClaw](/gateway/embedding)
- [网关协议](/gateway/protocol)
- [网关协议 RPC 方法](/gateway/protocol/rpc-methods)
- [CLI agent 命令](/cli/agent)
- [CLI message 命令](/cli/message)
- [代理回路](/concepts/agent-loop)
- [Agent 运行时](/concepts/agent-runtimes)
- [会话](/concepts/session)
- [ACP 代理](/tools/acp-agents)
- [插件 SDK 概览](/plugins/sdk-overview)
