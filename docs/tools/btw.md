---
summary: "使用 /btw 的临时旁路问题"
read_when:
  - "你想就当前会话快速提出一个旁路问题"
  - "你正在跨客户端实现或调试 BTW 行为"
title: "BTW 旁路问题"
---

`/btw`（别名 `/side`）用于就**当前会话**提出一个快速的旁路问题，而不会将其添加到对话历史中。它借鉴了 Claude Code 的 `/btw`，并适配了 OpenClaw 的 Gateway 和多通道架构。

两个附带问题的合同是故意分开的。 BTW 是关于会话实际模型的一次性问题，保留通道入口（WhatsApp、Telegram 和 Discord）、TUI 和嵌入式 `tui --local` 的harness行为和 Codex 线程叉连续性； TUI 的设计保留在 BTW 上。边聊对 Control UI- 类客户端使用持久、只读 RPC 线程。它的第一个问题是从所选会话中懒惰地准备有界可见上下文；临时历史记录故障仍可重试，并且不会作为空会话运行。频道无法使用侧聊，因为它们没有 RPC 连接。

```text
/btw what changed?
/side what does this error mean?
```

## <a id="what-it-does"></a> 它的作用

1. 将当前会话快照为后台上下文（包括任何正在进行中的主运行提示）。
2. 运行一个单独的一次性侧边查询，告诉模型只回答侧边问题，不要恢复或引导主任务。
3. 将答案作为实时侧边结果返回，而不是普通的助手消息。
4. 绝不会将问题或答案写入会话历史或 `chat.history`。

如果主运行当前处于活动状态，则不会受到影响。

On direct-provider runtimes with block streaming, a failed block delivery does
not prevent attempts to send later blocks. The failure is logged and, after
pending block callbacks finish, the complete answer is returned for final
delivery. This can repeat blocks that already arrived; it does not restart the
model request or affect the main run.

附加到 `/btw` 消息的图像与直接提供商运行时和 Codex harness上的附带问题一起发送。这包括带有 `/btw` 标题的照片，或者当频道提供回复消息作为回复上下文时来自回复消息的媒体。其他harness将图像作为可选输入接收，并且可能会忽略它们。 CLI 运行时会收到一条文本注释，其中包含省略图像的数量。媒体理解已经描述的图像没有附加，因为它的描述存在于主要对话提示中，而不是在辅助问题中。

当其运行时提供使用情况时，已完成的直接提供者和harness端问题通过配置的 [ 诊断管道 ](/gateway/opentelemetry) 进行报告。这不会将交换添加到会话历史记录或会话派生的 `/usage cost` 总数中。

对于 Codex harness会话，BTW 将活动的 Codex 应用程序服务器线程分叉到临时子线程中，而不是运行单独的提供程序调用。这使 Codex、OAuth 和本机 tool/thread 行为保持完整，并且分叉线程保留父线程的当前批准策略、沙箱和本机工具界面。分叉线程收到一个边界提示，告诉模型它之前的所有内容都是继承的引用上下文，而不是活动指令，并且只有边界之后的消息才是活动的。 `/btw` 需要现有的 Codex 线程；先发送一条普通消息。

符合条件的Codex副题可以使用与主线程相同的OpenClaw Gateway shell工具。取消附带问题或达到超时会在释放附带线程之前停止其拥有的本机后台终端。主线程终端和 OpenClaw- 托管后台作业保持其现有生命周期。

对于 CLI 运行时别名，BTW 会以一次性的侧边问题模式调用所属的 CLI 后端：它会将已清理的对话上下文注入到新的 CLI 调用中，禁用工具捆绑和可重用会话状态，并添加后端支持的任何 no-resume/no-tools 标志。直接（非 CLI）运行时则改用直接的一次性提供方调用。

## <a id="what-it-does-not-do"></a> 它不做什么

`/btw` 不会创建持久会话、继续未完成的主任务或将 question/answer 数据持久保存到转录历史记录中。分离的 BTW 结果在重新加载后无法保存。 Control UI 侧聊天可以在重新加载后补充其内存中线程，但该线程会通过会话重置、网关重新启动、空闲到期或轨道的清除按钮来清除。

## <a id="delivery-model"></a> 发货模型

Normal assistant chat uses the Gateway `chat` event. Detached BTW uses a
separate `chat.side_result` event so clients cannot mistake it for regular
conversation history. The Control UI does not consume that event; it calls the
`sessions.companion.*` RPCs and renders their bounded exchange state in the Side chat panel.

## <a id="surface-behavior"></a> 表现形式

| 表面           | 行为                                                                                                                                                                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TUI               | 在聊天日志中内联渲染，与普通回复有明显区别，可使用 `Enter` 或 `Esc` 关闭                                                                                                                                    |
| 外部通道 | 作为带有清晰标签的一次性回复传递（Telegram、WhatsApp、Discord 没有本地临时覆盖层）                                                                                                                                  |
| Control UI / web  | Routes `/btw` and `/side` to Side chat. The read-only thread is private to each person within a session, rehydrates from Gateway memory, and preserves a failed question for Retry. Hiding the panel preserves its thread and draft. Closing its desktop side-panel tab waits for a confirmed reset; **Clear side chat** remains available in the main panel and on mobile. |

## <a id="selection-popup-(control-ui)"></a><a id="selection-popup-control-ui"></a> 选择弹出窗口 （Control UI）

Highlighting text inside a chat message in the Control UI opens a small
selection popup with **Add to chat**, **Ask in side chat**, and **New session**:

- **Ask in side chat** opens Side chat and pre-fills its composer with a quoted
  draft so you can type your own question about the selection. When the Home
  agent sidebar is open alongside another chat, this button becomes **Add to
  Home agent** and attaches the selection to Home's work context instead.
  Closing the sidebar or switching to **Ask OpenClaw** restores **Ask in side
  chat**.
- **New session** opens the new-session launcher with the selection attached
  instead; that starts an ordinary session rather than a side question.

**Ask in side chat** follows normal `/btw` semantics: the question and answer
stay out of session history and the main run is left untouched.

## <a id="when-to-use-it"></a> 何时使用它

在需要快速澄清、在长时间运行仍在进行时给出一个事实性的附带回答，或者提供一个不应进入未来会话上下文的临时回答时，使用 `/btw`。

```text
/btw what file are we editing?
/btw summarize the current task in one sentence
/btw what is 17 * 19?
```

对于任何你希望成为会话未来工作上下文一部分的内容，请改为在主会话中正常提问。

## <a id="related"></a> 相关内容

<CardGroup cols={2}>
  <Card title="斜杠命令" href="/tools/slash-commands" icon="terminal">
    原生命令目录和聊天指令。
  </Card>
  <Card title="思考级别" href="/tools/thinking" icon="brain">
    用于旁路问题模型调用的推理努力级别。
  </Card>
  <Card title="会话" href="/concepts/session" icon="comments">
    会话键、历史记录和持久化语义。
  </Card>
  <Card title="转向命令" href="/tools/steer" icon="arrow-right">
    在不结束当前运行的情况下，向活动运行注入一条引导消息。
  </Card>
</CardGroup>
