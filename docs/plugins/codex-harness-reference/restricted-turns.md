---
summary: "当工具策略限制 Codex 本机表面时，零环会添加什么"
read_when:
  - "您正在为 Codex 设置工具允许或拒绝策略"
  - "您需要经过审核的安全拒绝工具名称"
  - "您正在调试没有本机代码模式的回合"
title: "Codex 限制转弯"
sidebarTitle: "限制转弯"
---

哪些工具策略将 Codex 转向受限制的本机表面。 [Codex harness参考 ](/plugins/codex-harness-reference) 的一部分； [ 每个部分移动的位置](/plugins/codex-harness-reference#where-each-section-moved) 列出每个部分。

## <a id="restricted-turns"></a> 限制转弯

The Codex harness evaluates the effective tool policy when each turn starts. It
marks the turn policy-restricted when any explicit policy would otherwise leave
a Codex-native capability outside the OpenClaw policy boundary. Changes apply
when the next turn starts, including in an existing conversation; they do not
revoke the policy of a turn already in progress.

限制源包括全局、提供者、代理、组、发送者、沙箱、子代理、继承、scheduled/runtime 和每次运行工具策略。有限的允许列表始终限制本机表面。当扩展条目未知或不存在于审核的安全拒绝集中时，拒绝列表会对其进行限制；这包括通配符和包含任何不安全条目的工具组。 `disableTools` 成为空的每次运行允许列表，因此也限制本机表面。默认刀具轮廓缩小不是明确的限制，并且不会激活此模式。

当前审核的安全拒绝名称是：

```text
agents_list, automations, canvas, dashboard, gateway,
image_generate, intent, memory_forget, memory_get, memory_recall, memory_search,
memory_store, message, music_generate, openclaw,
progress_card, session_status, show_widget, skill_library, skill_workshop, tts,
video_generate, web_fetch, wiki_apply, wiki_get, wiki_lint, wiki_search, wiki_status, x_search,
sessions_send, sessions_list, sessions_history, sessions_search, sessions_spawn,
subagents, conversations_list, conversations_send, conversations_turn
```

仅包含这些拒绝的策略保留在正常的 Codex 本机表面上；该harness直接应用名为 OpenClaw 的拒绝。任何其他拒绝均使用受限表面。例如，`tools.deny: ["nodes"]` 限制本机表面，因为 `nodes` 不在审核集中。

Plugin-owned names must also be present in the current plugin manifest metadata.
For example, denying Memory Core `intent` blocks that tool without disabling
hosted apps such as GitHub. The same applies to the audited LanceDB and Memory
Wiki tools above; they operate on OpenClaw-owned memory stores, not Codex native
memory. Plugin ownership alone does not make a denial safe: unknown names and
unaudited plugin tools still use the restricted surface.

OpenClaw admin and status denies alone do not remove native Codex tools.
OpenClaw sets `agents.enabled=false` and turns off `features.multi_agent` and
`features.multi_agent_v2` on every thread it starts or resumes, so
`spawn_agent`, `send_input`, `resume_agent` and the v2 cross-thread tools are
not available; delegation uses `sessions_spawn`. When a session, conversation or
delegation-tool deny applies, managed Codex requirements or legacy managed config
that pin `multi_agent` or `multi_agent_v2` on make the turn fail before inference
instead of re-enabling delegation. Without such a deny, a managed pin wins and
Codex keeps its native tools.

Policy-restricted turns have no Codex environment selection or native Code Mode.
OpenClaw disables inherited and configured MCP servers, attests that they remain
disabled, disables native hook relays, and applies the effective policy to its
dynamic tools. Compatible conversation-wide restrictions keep one native Codex
thread. A temporary restriction uses a transient thread and preserves any
existing conversation binding for later resume. Run-owned additive plugin grants
also use a transient thread even when native tools remain enabled. Scheduled
requests without an effective policy change keep the ordinary conversation. See
[Restricted turns and ring zero](/plugins/codex-harness/configuration#restricted-turns-and-ring-zero)
for policy changes and replacement behavior.

零环不是可配置的策略配置文件。它是 OpenClaw 设置和修复流程使用的主机范围的系统代理路径。主机必须激活系统代理权限并提供准确的单一工具白名单 `["openclaw"]`。零环应用受限的工具表面以及主机编写的基本指令和零项目文档预算。它还会抑制 OpenClaw 的 `AGENTS.md` 开发人员指令载体，因此环境工作区指令无法进入 setup/repair 回合。

仅消息源回复也使用受限工具界面。轻量级引导转向和工具禁用的内部转向另外将项目文档预算设置为零。即使它们的最终线程配置重叠，这些模式也是单独的输入。

For supported checks before inference, see
[Codex pre-turn verification](/plugins/codex-harness/commands#verify-tool-access-before-a-codex-turn).
