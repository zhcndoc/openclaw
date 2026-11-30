---
summary: "哪个钩子层拥有每个 Codex 转弯事件，以及本机钩子中继可以做什么"
read_when:
  - "您正在编写一个必须在 Codex 回合上运行的插件挂钩"
  - "您需要本机钩子中继和批准桥规则"
title: "Codex 钩边界"
sidebarTitle: "钩边界"
---

Codex 回合周围的三个钩子层以及每个钩子层拥有的事件。 [Codex harness运行时 ](/plugins/codex-harness-runtime) 指南的一部分； [ 每个部分移动的位置](/plugins/codex-harness-runtime#where-each-section-moved) 列出每个部分。

## <a id="hook-boundaries"></a> 钩子边界

For ordinary persistent conversations, a `before_prompt_build` result containing
`systemPrompt` replaces the complete OpenClaw generic developer policy in native
configuration. An explicit empty string clears that configured policy. Unchanged,
configuration-proven warm threads stay warm, with the retained subscription and host authority rechecked after plugin
policy awaits. A closed or archived thread cannot be reused merely because its
connection is still open. Cold resumes and changed-policy resumes preserve the native thread and
history, verify that Codex unloaded the previous configuration, then append a
complete superseding policy message before admitting the turn. Earlier delimited
policy blocks can remain in the transcript; the later block explicitly supersedes
them.

The complete native-thread carrier is delimited by `<thread_policy>` on
initial creation and refresh. The replacement notice targets earlier OpenClaw policy blocks
with the same delimiters and legacy unframed OpenClaw generic policy. It does not
replace independent instructions or the enclosing native developer message. Separately supplied parent-request persona, skills, memory and conversation
instructions, independent native/project
instructions, and user requests retain their authority. On connections without
the inference relay, eligible workspace and refreshable instructions remain part
of this native carrier and follow its existing replacement/removal semantics.

Framing happens after native developer-policy composition. When native
`instructions` or `model_instructions_file` is authored, OpenClaw's fallback base
policy is included inside the same frame; the authored native instructions remain
independent. Otherwise OpenClaw's base prompt keeps its separate native placement.
The legacy withdrawal clause preserves the existing contract for conversations
created before framing; it does not rewrite their transcript.

Unchanged warm reuse adds no policy message. Explicit cold resumes still reassert
the policy even when its text has not changed: the configuration fingerprint does
not attest which policy remains in reconstructed model-visible history.

普通对话在本地 stdio、WebSocket、Unix 套接字和 stdio 代理连接上使用相同的取消订阅和恢复流程。本机对话 ID 和历史记录保持不变。 OpenClaw 验证原始应用程序服务器客户端仍然是当前的，线程没有活动轮流，并且 Codex 在安装当前策略之前已卸载以前的配置。

此刷新要求 OpenClaw 成为本机对话的唯一生命周期所有者。当没有独立客户端可以在切换期间重新加载相同的对话时，网关拥有的远程应用程序服务器满足此部署合同。连接和卸载检查不提供独立客户端之间的原子切换：竞争恢复可以重新安装旧的本机配置。与竞争对话所有者共享的应用程序服务器不在此刷新合同之外。

如果订阅者或失败的本机卸载阻止了配置证明，则轮流会在推理之前停止。预写所有权拒绝可以使健康的共享客户端及其其他对话保持可用。策略拒绝和不确定或已确认的策略写入失败会保留对话并停止自动身份验证配置文件、模型回退和整轮重试。

受监督的外部连接保留其现有的共享连接租用语义；现有的本机主页和工具目录限制仍然适用。这些租约检查不会建立外部本机进程的独占所有权；加强这种保证是一项单独的限制，而不是普通政策更新的一部分。手动普通采用仍然需要其代理主页和工具目录检查以及本机进程证明。

普通的隐身对话保留了它们短暂的历史。 Stock Codex 无法更新其通用会话配置或从磁盘恢复它们，因此更改或显式清空的通用策略会在推理之前停止下一轮。恢复之前的策略以继续对话，或为新策略启动新的隐身对话。政策转向不变；此检查不会向隐身历史记录添加空闲到期或持久性。

飞行前拒绝保留正常的外部聊天诊断隐私和群组沉默政策。详细模式可以显示有限的恢复细节； Control UI 保留了通常的诊断渲染。外部关闭的临时线程不能保证可恢复。

| 层                                 | 所有者                    | 用途                                                             |
| ------------------------------------- | ------------------------ | ------------------------------------------------------------------- |
| OpenClaw 插件挂钩                 | OpenClaw                 | Product/plugin 跨 OpenClaw 和 Codex harness的兼容性。   |
| Codex app-server 扩展中间件 | OpenClaw 内置插件 | 围绕 OpenClaw 动态工具的每回合适配器行为。            |
| Codex 原生钩子                    | Codex                    | 来自 Codex 配置的低层级 Codex 生命周期和原生工具策略。 |

OpenClaw 不使用项目级或全局的 Codex `hooks.json` 文件来路由插件行为。对于原生工具和权限桥接，OpenClaw 会为 `PreToolUse`、`PostToolUse`、 `PermissionRequest` 和 `Stop` 注入按线程划分的 Codex 配置。

在启动或恢复线程之前，OpenClaw 准备本机中继存储的 MCP 批准快照和直接发布尝试，然后重新检查当前运行的权限。对于本地应用程序服务器，如果侦听器或 SQLite 定位器不可用，则挂钩命令可以使用现有的网关回退。政策准备仍然必须成功；网关调用等待该快照，而与发布无关。注册返回一个同步句柄，其可选 `deferMcpToolApprovals` 字段在策略准备完成之前保持未定义状态。

Foreground hook callbacks must name the native thread and accepted turn of the
current run, even when warm threads reuse their hook commands and generation.
Late callbacks cannot inherit a successor run's policy. Separately admitted
direct children keep their existing retained authority.

Each hook command carries a deadline a little under the Codex hook `timeout` it
is installed with. Codex starts that timer before it spawns the hook, so the hook
process counts its deadline from its own start. When the relay has not answered in
time, the hook returns the same answer as an unavailable relay, which denies
`PermissionRequest` and any `PreToolUse` the relay enforces. Codex treats a hook
that it kills at its timeout, or that fails to start, as non-blocking and lets the
call run. A hook process that cannot reach OpenClaw's code before the Codex
timeout therefore cannot refuse.

冷钩子 CLI 读取定位器而不加载共享状态写入器启动。在Node上，这一一次性进程使用只读连接，没有SQLite锁等待；暂时的锁争用让位于现有的重试和截止日期所有者。在 Bun 上，它使用专用的只读工作线程，并在使用结果之前加入该工作线程，以便释放本机数据库句柄。两条路径都保留模式准入并在查找后关闭数据库。

桥接发布、更新、查找和删除在共享状态工作线程中运行。发布和更新重新检查其写入事务中的当前主机注册，并在关闭侦听器之前清理加入已接受的工作。

没有侦听直接桥的中继仍然可以更新其逻辑到期；监听桥在延长可见期限之前更新其存储的定位器。取消注册会使前台访问立即失效。清理会耗尽已接受的定位器写入，并且一旦中继退出，侦听器就会关闭。成功屈服后保留的晚钩子和直接子代的现有宽限窗口被保留；耗尽待处理的存储工作不会关闭这些子项。

## <a id="remote-native-hook-callbacks"></a> 远程本机钩子回调

专用 Codex 应用程序服务器无法读取网关的 SQLite 定位器或到达其环回侦听器。将 `plugins.entries.codex.config.appServer.nativeHookRelay` 与 `url` 和 `credentialDirectory` 设置为使用受限的 HTTPS 回调。 `url`是`/__openclaw__/native-hook`的外部走线底座；适配器附加继电器 ID。 OCE 为专用 Codex 代理生成此配置。

The deployment must supply a private directory outside the model workspace and
file-transfer roots, and trusted CA certificates for hook processes. Before
starting a turn, the adapter writes a credential through the authenticated Codex
app-server filesystem API. That API writes through links and has no exclusive
create, so the adapter first removes whatever is at the credential's name. Hook
commands contain only that file's path. The callback accepts the current relay
token and exact generation, then applies the same event policy and live-owner
checks as the local bridge. Codex runs each tool hook once per tool use, so a
`pre_tool_use` or `post_tool_use` callback must carry its `tool_use_id` and is
accepted once per event; a repeat is refused. The Gateway logs every remote
callback with the relay ID, event, tool use ID and status, and logs refusals as
warnings. The callback grants no Gateway operator access. Invalid explicit remote
configuration or delivery failure stops the turn; callbacks never fall back to
operator RPC or local SQLite.

The credential path stays stable for a relay generation so warm and incognito
threads can reuse their hook commands. Each registration writes a new token;
ordered writes and owner-checked cleanup prevent an old task from deleting its
replacement's credential. Retained native children can use the credential until
their existing relay lifetime ends; disposal removes the file.
Replacement and Gateway restart invalidate old tokens even if a remote file
cannot be removed. The directory is not a security boundary against compromised
Harness code running as the same OS user: the callback's restricted authority is
still required. TLS verification remains enabled and redirects are refused.
If hook processes can reach the Gateway only through an explicit HTTP proxy, set
Node's `NODE_USE_ENV_PROXY=1` with `HTTPS_PROXY` (and `NO_PROXY` as needed) in
their environment. The callback then connects through the proxy's CONNECT
tunnel on its own unpooled socket; TLS stays end to end, so the proxy sees only
the Gateway host and port.

当启用 Codex 应用程序服务器批准（`approvalPolicy` 不是 `"never"`）时，默认注入的本机钩子配置会忽略 `PermissionRequest`，因此 Codex 的应用程序服务器审核者和 OpenClaw 的批准桥在审核后处理真正的升级。将 `permission_request` 添加到 `nativeHookRelay.events` 以强制兼容继电器。其他Codex挂钩如`SessionStart`和`UserPromptSubmit`仍保持Codex-级别控制；它们在 v1 合约中没有作为 OpenClaw 插件挂钩公开。

对于 OpenClaw 动态工具，OpenClaw 在 Codex 请求调用后执行该工具，因此插件和中间件行为在harness适配器中运行。 Codex 代码模式接收文本形式的通用动态结果并序列化嵌套动态调用；调用者必须解析 JSON-looking 结果，并且不能依赖 `Promise.all` 进行并发提交。对于Codex-native工具，Codex拥有本机工具记录； OpenClaw 可以镜像选定的事件，但无法重写本机线程，除非 Codex 通过应用程序服务器或本机钩子回调公开该线程。

A `before_tool_call` rewrite on a Codex `PreToolUse` event returns the
replacement as `updatedInput` when Codex can apply it: `command` for native
shell and `apply_patch`, or the JSON object arguments for MCP tools within the
[size, depth, and number limits](/plugins/codex-harness-runtime/v1-support-contract).
Codex then applies its normal approval and sandbox policy to the replacement. OpenClaw
denies the call for any other rewrite, including extra shell fields such as
`workdir`, other native tools, and rewrites that arrive during a report-mode
approval, when Codex has already fixed the command.

Codex keeps the last completed `updatedInput` from its `PreToolUse` hooks, so a
separate Codex hook from another config layer can replace an OpenClaw rewrite.
OpenClaw policy does not see that hook's input.

Codex app-server report-mode `PreToolUse` events defer plugin approval to the
matching app-server approval. If an OpenClaw `before_tool_call` hook returns
`requireApproval` while the native payload sets `openclaw_approval_mode:
"report"`, the native hook relay records the plugin approval requirement and
returns no native decision. When Codex later sends the app-server approval
request for the same tool use, OpenClaw opens the plugin approval prompt and
maps the decision back to Codex. Codex `PermissionRequest` events are a
separate approval path and can still route through OpenClaw approvals when
configured for that bridge.

Codex 应用程序服务器项通知还为本机 `PostToolUse` 中继尚未涵盖的本机工具完成情况提供异步 `after_tool_call` 观察。仅 telemetry/compatibility；它们无法阻止、延迟或改变本机工具调用。

When `post_tool_use` is enabled, the relay also records native `send_input`
receipts before observer middleware runs. This preserves separate follow-up
assignments when Code Mode wraps the nested tool result. Disabling that event,
or a managed-only Codex hook policy, leaves this receipt path unavailable;
observational hooks do not become a requirement for thread startup.

压缩和 LLM 生命周期投影来自 Codex app-server 通知和 OpenClaw 适配器状态，而不是原生 Codex 钩子命令。 `before_compaction`、`after_compaction`、`llm_input` 和 `llm_output` 是适配器级别的观察，不是对 Codex 内部请求或压缩载荷的逐字节捕获。

Codex 原生的 `hook/started` 和 `hook/completed` app-server 通知会被投影为 `codex_app_server.hook` 代理事件，用于轨迹记录和调试。它们不会调用 OpenClaw 插件钩子。
