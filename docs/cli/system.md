---
summary: "`openclaw system` 的 CLI 参考（系统事件、心跳、存在状态）"
read_when:
  - "你想在不创建 cron 作业的情况下排队一个系统事件"
  - You need the compatibility controls for migrated heartbeat jobs
  - "你想检查系统存在状态条目"
title: "系统"
---

# `openclaw system`

System-level helpers for the Gateway: enqueue system events, control migrated
monitor jobs through legacy interfaces, and view presence.

所有 `system` 子命令都使用 Gateway RPC，并接受共享的客户端标志：

| 标志                    | 默认值                              | 描述                                                                                                                                                                                            |
| ----------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--url <url>`           | 配置时为 `gateway.remote.url` | 网关 WebSocket URL。                                                                                                                                                                                 |
| `--port <port>`         | 无                                 | 本地网关端口。                                                                                                                                                                                    |
| `--token <token>`       | 无                                 | 网关令牌（如果需要）。                                                                                                                                                                           |
| `--password <password>` | 无                                 | 网关密码（如果需要）。                                                                                                                                                                        |
| `--timeout <ms>`        | `30000`                              | RPC 超时（以毫秒为单位）。                                                                                                                                                                           |
| `--expect-final`        | off                                  | Accepted as a shared client flag, but has no effect on system commands.                                                                                                                                |
| `--json`                | 关闭                                  | 输出 JSON。`heartbeat last/enable/disable` 和 `system presence` 无论此标志如何都会始终打印原始 RPC JSON 载荷；`system event` 会使用它在 JSON 和纯 `ok` 行之间切换。 |

## <a id="common-commands"></a> 常用命令

```bash
openclaw system event --text "Check for urgent follow-ups" --mode now
openclaw system event --text "Check for urgent follow-ups" --url ws://127.0.0.1:18789 --token "$OPENCLAW_GATEWAY_TOKEN"
openclaw system heartbeat enable
openclaw system heartbeat last
openclaw system presence
```

## `system event`

Use `--mode now` to submit a system event to ordinary session execution. It
targets the **main** session by default and waits behind existing work. The
legacy default mode, `next-heartbeat`, attaches the event to a suitable scheduled
automation for that session; it reports an error if no eligible job exists.
Use an explicit automation schedule when you need delayed work.

The command returns when the Gateway accepts the event, not when execution or
delivery finishes. `--expect-final` does not wait for an agent response.

Pass `--session-key` to target a specific session, for example to relay an
async-task completion back to the channel that started it. Prefer an
agent-qualified key. For example, if the `ops` agent is configured:

```bash
openclaw system event --text "Deploy finished" --session-key agent:ops:main --mode now
```

A targeted event stays with the selected session. Events assigned to another
session or a scheduled job stay with their own execution owner.

<Note>
**Timing exception with `--session-key`:** when `--session-key` is supplied,
`--mode next-heartbeat` collapses to an immediate targeted wake instead of
waiting for the next scheduled tick. Prefer `--mode now` to state that intent
explicitly. Create an automation when you want delayed delivery.
</Note>

标志：

- `--text <text>`：必填的系统事件文本。
- `--mode <mode>`：`now` 或 `next-heartbeat`（默认）。
- `--session-key <sessionKey>`: optional; target a specific agent session
  instead of the agent's main session. The Gateway rejects malformed
  agent-qualified keys, keys for unknown agents, targets that conflict with the
  caller's agent scope, and subagent sessions. Rejected targets do not fall back
  to the main session.

## `system heartbeat last|enable|disable`

- `last`: show the last compatibility heartbeat event.
- `enable`: enable the migrated/default proactive jobs recorded by setup or Doctor.
- `disable`: disable those jobs.

These compatibility controls do not affect unrelated automations and do not
recreate deleted jobs. If no converted/default job remains, use ordinary
`openclaw automations` commands or run Doctor to finish a pending migration.

## `system presence`

列出网关知道的当前系统存在条目（节点、实例和类似的状态行）。

## <a id="notes"></a> 说明

- 需要一个正在运行且可通过当前配置访问的 Gateway（本地或远程）。
- 系统事件是临时的，不会在重启后持久保存。
- Ctrl-C or SIGTERM cancels a pending `system presence` or `system heartbeat last`
  query without printing a late response. The CLI exits with status 130 or 143.
  System events and heartbeat changes already sent to the Gateway keep waiting
  for their acceptance receipt during cleanup.

## <a id="related"></a> 相关内容

- [CLI 参考](/cli)
