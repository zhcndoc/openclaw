---
summary: "使用可选的 Tokenjuice 插件压缩冗长的 exec 和 bash 工具结果"
title: "Tokenjuice"
read_when:
  - 你希望在 OpenClaw 中获得更短的 `exec` 或 `bash` 工具结果
  - 你想安装或启用 Tokenjuice 插件
  - 你需要了解 tokenjuice 会改变什么，以及它会保留哪些原始内容
---

`tokenjuice` 是一个可选的外部插件，会在命令已经运行完成后，对冗长的 `exec` 和 `bash`
工具结果进行压缩。

它改变的是返回的 `tool_result`，而不是命令本身。Tokenjuice 不会重写 shell 输入、重新运行命令，或更改退出代码。

Today this applies to OpenClaw embedded runs and OpenClaw dynamic tools in the Codex
app-server harness. Native codex-rs shell (`bash`/`exec`) results returned to the
model are not compacted. Native `PostToolUse` events can run the middleware for
observers, but Codex does not accept a replacement tool response.

## 启用插件

安装一次：

```bash
openclaw plugins install @openclaw/tokenjuice
```

然后启用它：

```bash
openclaw config set plugins.entries.tokenjuice.enabled true
```

等效方式：

```bash
openclaw plugins enable tokenjuice
```

如果你更喜欢直接编辑配置：

```json5
{
  plugins: {
    entries: {
      tokenjuice: {
        enabled: true,
      },
    },
  },
}
```

## tokenjuice 会改变什么

- 在嘈杂的 `exec` 和 `bash` 结果被重新反馈到会话之前，将它们压缩。
- 保持原始命令执行不变。
- 应用安全清单策略：精确的文件内容读取保持原样，独立的仓库清单命令可以压缩，而不安全的混合命令序列保持原样。
- Keeps timeout and spilled-output results unchanged so OpenClaw's retry guidance and full-output links remain available.
- Keeps the original result if Tokenjuice fails to compact it, for example because a local rule file is malformed.
- 保持可选启用：如果你希望所有地方都输出逐字内容，请禁用该插件。

The plugin releases Tokenjuice's compiled rule cache after shell results passed to
the reducer have used 128 distinct selected working directories. Other tool results
and ignored fallback directories do not count. This bounds retained rule sets from
old worktrees while preserving reuse for repeated results within the current set.
After a release, active projects reload their rules on the next eligible result.
Rule selection still uses the command's working directory.

## 验证它是否正常工作

1. 启用插件。
2. Start a session that can call OpenClaw's `exec` tool, either in an embedded run or as a dynamic tool in the Codex app-server harness.
3. 运行一个冗长的命令，例如 `git status`。
4. 检查返回的工具结果是否比原始 shell 输出更短且更有结构。

Native codex-rs shell results stay unchanged, so this check does not apply to them.
A configured or loaded plugin is not proof that an eligible result was replaced.
Check the output delivered to the agent, not only plugin inspection. Short output
and exact file reads can intentionally remain unchanged.

In Code Mode, completed OpenClaw shell-tool results pass through middleware
before they are serialized for the JavaScript caller. The outer JavaScript result
stays unchanged: it can contain file contents, schemas, or results from several
tools. Do not reduce that envelope as though it were shell output.

## Measure the complete task

Automatic plugin replacement and explicit Tokenjuice CLI wrapping are different
integrations. Keep their results separate. When comparing runs:

- Use the same source revision, task, model, effective reasoning effort, tool mode,
  and validation scope. Check the settings actually used by the run rather than
  relying on a model picker or thread default.
- Count the complete task, including failed commands, follow-up model requests,
  and recovery of omitted output. Report cached input separately without adding
  it twice to the provider total.
- Compare the delivered output, including notices and recovery instructions,
  rather than only the reducer body. Smaller tool output does not establish
  lower whole-task usage or cost.
- Keep failures and short-output controls in the comparison. Verify that the agent
  can still diagnose the failure and that exit codes remain intact.

For explicit CLI wrapping, `--keep-failures` preserves failed-command output raw;
it does not measure failure-output reduction. An opaque test launcher can also
select a generic reducer instead of the test runner-specific reducer. Inspect
the selected reducer for the actual command, and retain raw output when assessing
whether a reduced diagnostic is sufficient. These CLI policies do not configure
the OpenClaw plugin.

## 禁用插件

```bash
openclaw config set plugins.entries.tokenjuice.enabled false
```

或者：

```bash
openclaw plugins disable tokenjuice
```

## 相关内容

- [Exec 工具](/tools/exec)
- [思考级别](/tools/thinking)
- [上下文引擎](/concepts/context-engine)
