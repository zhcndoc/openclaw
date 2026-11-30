---
summary: "How the tool repeat guard stops identical tool-call loops"
title: "工具循环检测"
read_when:
  - "用户报告代理陷入重复的工具调用"
  - "你需要控制重复调用保护"
  - "您正在编辑代理 tool/runtime 策略"
  - You see a `tool_repeat_limit` stop
---

The tool repeat guard stops a model that calls the same tool with the same
arguments again and again. It is on by default.

## How it works

The guard compares each tool call with the call before it. It compares only the
tool name and the canonical arguments (key order does not matter). It never
compares results, so a repeated failing call and a repeated successful call
count the same way.

- **3rd identical call in a row:** the call runs. OpenClaw adds a system note to
  its result that names the tool and tells the model to change its approach.
- **20th identical call in a row:** block only matching calls in the batch.
  If all are blocked, end the turn with `tool_repeat_limit`:
  `OpenClaw stopped this turn: the model called <tool> with the same arguments 20 times in a row. Send a new message to continue.`

A different call resets the count. New user input also resets it.

A call to an unavailable tool counts by name only, so a model that keeps trying
a missing tool with changing arguments still reaches the note and the stop.

### Tools that repeat by design

Some tools poll or wait, so identical calls are expected. These tools declare
`repeatable` and the guard skips them:

- `wait` (Code Mode)
- `process` with `poll`, `log` or `list`
- `agents_wait`, `sessions_yield`, and `subagents` with `list` or `wait`
- `computer` with `screenshot` or `wait`

A plugin tool can declare `repeatable: true`, or `repeatable: { actions: [...] }`
to skip only calls whose `action` argument is listed.

Worker turns (cloud and node workers) run the same guard over all their tools and
follow the same `tools.loopDetection.enabled` setting.

## Configuration

全局设置：

```json5
{
  tools: {
    loopDetection: {
      enabled: false, // turn the repeat guard off (default: on)
    },
  },
}
```

按代理覆盖（可选，位于 `agents.entries.*.tools.loopDetection`）：

```json5
{
  agents: {
    entries: {
      "safe-runner": {
        tools: {
          loopDetection: {
            enabled: true,
          },
        },
      },
    },
  },
}
```

按代理设置会覆盖全局设置。

| 字段     | 默认值 | 作用                                                                                            |
| --------- | ------- | ---------------------------------------------- |
| `enabled` | `true`  | Set `false` to turn the tool repeat guard off. |

Older loop-detection keys (`warningThreshold`, `criticalThreshold`,
`detectors`, `postCompactionGuard` and similar) are retired; `openclaw doctor --fix`
removes them.

## Logs

Each note and each stop writes a `tool loop:` diagnostic line and a `tool.loop`
diagnostic event with `detector=tool_repeat`. A note uses `action=warn`; a stop
uses `action=block`.

## <a id="related"></a> 相关内容

<CardGroup cols={2}>
  <Card title="执行批准" href="/tools/exec-approvals" icon="shield">
    Allow/deny shell 执行策略。
  </Card>
  <Card title="思考级别" href="/tools/thinking" icon="brain">
    推理努力水平和提供商-策略交互。
  </Card>
  <Card title="子代理" href="/tools/subagents" icon="users">
    启动隔离智能体以约束失控行为。
  </Card>
  <Card title="配置参考" href="/gateway/config-tools#tools-loopdetection" icon="gear">
    完整的 `tools.loopDetection` 模式及合并语义。
  </Card>
</CardGroup>
