---
summary: "OpenClaw 如何在后台审查已完成的工作并将经验教训保存为学到的技能"
read_when:
  - "您希望 OpenClaw 从其对话中学习可重用的过程"
  - "您正在决定是开启还是关闭自学"
  - "您需要了解背景审查的内容、成本或变化"
  - "什么也没学到，你想知道为什么"
title: "自学习"
sidebarTitle: "自学习"
---

Self-learning turns corrections and hard-won procedures into
[learned skills](/tools/skill-workshop) that future sessions load. It is on by
default (`plugins.entries.skill-workshop.config.autonomous.mode: "auto"`).

Learning happens in four places:

- **前台代理**修补了误导它的学习技能，并在艰苦的多步骤工作后在同一回合中保存了程序。
- **A 后台审查** 在足够的工作后回顾对话并保存前台代理没有保存的内容。本页涵盖了它。
- **未使用技能清理** 存档已学习30天未使用的技能。请参见 [ 未使用技能清理 ](/tools/skill-workshop#unused-skill-cleanup)。
- **Skill diet** shrinks one oversized learned skill a day without changing
  its rules. See [Skill diet](/tools/skill-workshop#skill-diet).

Every change applies immediately and can be undone. Background review changes
appear in the Control UI chat. See [Undo](/tools/skill-workshop#undo). To
review background learning before it applies, use `propose` mode: reviews save
[drafts](/tools/skill-workshop#drafts) that you review with `/learn drafts`.

## <a id="when-a-review-runs"></a> 审核运行时

OpenClaw 计算每个会话的模型迭代次数。当会话自上次审阅后达到 10 时，审阅将排队并重新开始计数。当前台回合本身更改了已学技能时，计数也会重置，因此不会再次查看代理已保存的工作。

阅读或查看学到的技能不会导致额外的复习；这些回合计入相同的 10 次迭代阈值。

A queued review normally starts after 30 seconds with no agent or reply run active;
later activity in the same session restarts that wait on a best-effort basis.
Reviews run one at a time.
The foreground reply never waits for a review, and activity in other sessions
does not stop one. A review that fails or is interrupted is not replayed; a later
eligible turn can queue fresh evidence. Resetting the
conversation or changing its permissions cancels the review. Before changing a
skill, the review also verifies that its original transcript anchor is still valid.

这些回合不算数：

- 导致提供程序或提示错误结束。你打断的回合仍然算数。
- cron、心跳、挂钩、子代理、内存和隐身会话以及后台 Workshop 自行运行。
- 打开不报告其解析模型以及 `skill_workshop` 是否可用的运行时。嵌入式运行器和 Codex 应用程序服务器harness都会报告这两者。
- 转至工具策略隐藏 `skill_workshop` 的位置。

压缩会话符合资格。计数保存在内存中，因此网关重新启动后会重新开始计数。

## <a id="what-a-review-does"></a> 评论的作用是什么

The review is a fork of the conversation through the finished turn. It sends
the session's own request (system prompt, tool definitions, prompt-cache key,
thinking setting and history) and appends one review instruction, so the
provider serves the session's cached prefix. The initiating sender and model are
looked up within 20,000 events and 8 MiB, omitting large tool-result bodies. If
that window cannot retain the initiating input, the review reports that instead
of guessing who requested the turn.

It reuses the foreground provider, model, auth profile and output limit, and
lasts as long as the agent's run timeout. Model fallbacks and transient provider
retries are disabled. It runs on the embedded OpenClaw harness under a private
session that never appears in your transcript. It is internal system work, not a
new user turn; user-only reply hooks, including Advisor admission, do not run
for it.

Every tool of the session stays listed, but only `skill_workshop` runs. Tools
that act, such as `exec`, `write`, or `message`, return a normal result such as
`exec is not available in this background run.` That result is not a failure,
and the review never re-runs your task. The review must `view` a skill
before it patches, writes, or archives it, and an archive needs `absorbed_into`
or `reason`.

审稿人将你学到的技能保留为一小组可重复的程序，因此大多数审稿不会改变任何内容。它仅更改您将再次要求的一类任务的技能，在这种情况下，下一次运行将出错或在不进行更改的情况下重做工作。证据是以下之一：

- a 更正代理方法。
- 一种经过反复试验后有效的非显而易见的方法。
- a 通过错误、缺失或过时的步骤学习了技能。

仅针对一项请求的详细信息，例如一种产品、订单、菜单、日期、地点或预订，请留在对话中。

一次审核最多会做出一项更改。它首先列出了学到的技能，然后要么加强该类任务的技能中课程变化的步骤，要么在没有涵盖它的情况下创建一项重点技能。不相关的任务类别会获得自己的技能，而不是现有任务中的新分支。当两个列出的技能涵盖同一类任务时，审核会将它们合并：它修补幸存者并用 `absorbed_into` 存档另一个技能。当转弯被中断时，它只保留在停车之前明显有效的步骤。

它不会捕获特定于环境的或暂时的故障、有关工具的负面声明、未解决的故障或猜测、有关一个代码库的知识、一次性任务、个人事实、秘密或没有具体命令、路径或 ID 的通用建议。

## <a id="what-you-see"></a> 你将看到什么

当评论更改技能时，Control UI 聊天会显示 **Learned** 行：每个更改的技能一个筹码，每个技能都会在技能工坊中打开该技能，以及一个 **Undo** 按钮。当什么都没有改变时，什么也不会出现。

Channel messages are off by default. Set
`plugins.entries.skill-workshop.config.autonomous.channelNotices: true` to post the notice to the
conversation that triggered the review instead. That session's Control UI
chat then shows the channel message as plain text, not the **Learned** row:

```text
💾 Learned: updated `deploy-staging` (tightened the rollback step). Say "undo" to revert this skill change.
```

Slack 永远不会收到频道消息；它的会话仍然获得 Control UI 行。

要撤消审核更改的所有内容，请按 Control UI 行或频道通知上的 **Undo**。不渲染按钮的通道显示可复制的 `/learn undo <id>` 命令； id来自频道通知。您还可以在对话中说“撤消”，无论频道通知打开还是关闭，代理都会恢复之前的版本。请参阅 [ 技能工坊撤消 ](/tools/skill-workshop#undo)。

如果您关闭学习，或者源会话在运行时被删除、替换或更改权限模式，则审核会停止，不会进一步更改任何内容。已经做出的更改保留下来，每个更改都保存了以前的版本。网关关闭或源记录更改期间的预期取消仅出现在调试日志中。提供者和存储故障仍然会产生警告。

## <a id="turn-it-on-or-off"></a> 打开或关闭

```bash
openclaw config set plugins.entries.skill-workshop.config.autonomous.mode off
openclaw config set plugins.entries.skill-workshop.config.autonomous.mode propose
openclaw config set plugins.entries.skill-workshop.config.autonomous.mode auto
```

The Control UI **Plugins → Skill workshop** page has the same switch. `propose`
keeps background reviews but saves their changes as drafts and skips
unused-skill cleanup and the skill diet. `off` stops background reviews, unused-skill cleanup, and the skill diet. The agent can still create or
update learned skills when you ask, through `/learn`, or in a
**Learn from past conversations** session.

## <a id="cost-and-privacy"></a> 成本与隐私

A review is one extra model run on the foreground provider and model after
substantial work, not after every message. It can make several requests while
it views and edits skills. Each request repeats the session's prefix, which the
provider prompt cache usually serves at cached-input prices; provider pricing
still applies.

A rate-limit error from a review or foreground turn pauses all background
reviews in this Gateway for 15 minutes. Repeated saturation increases that wait
to 30 minutes, then at most one hour; fresh foreground rate limits extend the
current wait, and a successful review resets the backoff.
Pending reviews coalesce by session while waiting. Failed or interrupted reviews
are discarded instead of retried. These limits protect this Gateway's
interactive work; they do not reserve organization quota against other clients.

**从历史记录中学习**在Control UI中打开一个正常的聊天，其中代理使用其配置的模型和工具读取它可以访问的早期对话。您可以观看、驾驶或停止它。开始学习不会改变学习模式。

<Warning>
  背景审查和学习会话将对话内容（包括工具输入和结果）发送到配置的模型提供程序。选择符合工作区隐私和数据处理要求的提供商和模式。
</Warning>

## <a id="troubleshooting"></a> 故障排查

### <a id="nothing-is-learned"></a> 什么也没学到

1. `plugins.entries.skill-workshop.config.autonomous.mode` is `auto` in the active Gateway config.
2. 自上次审核以来，该会话至少进行了 10 次模型迭代，没有提供程序或提示错误。
3. 该会话是普通对话，不是 cron、heartbeat、hook、subagent 或 Incognito。
4. Tool 策略允许 `skill_workshop` 并且会话未沙盒化。在 `auto` 模式下，`openclaw doctor` 报告隐藏它的设置，除非匹配拒绝故意选择退出代理。拒绝 `skill_workshop` 或 `group:agents` 会在没有 Doctor 警告的情况下选择该特工退出。
5. 网关在 30 秒的等待时间内保持空闲状态。

运行的审查仍然可以决定没有什么值得保存。这是日常工作的预期结果。

### <a id="too-many-or-unwanted-changes"></a> 太多或不需要的更改

使用“撤消”、Control UI、**Undo** 按钮或 `openclaw skills workshop restore <name>` 撤消各个更改。使用 `openclaw skills workshop archive <name>` 归档您不需要的技能。要停止后台学习，请将模式设置为 `off`。

## <a id="related"></a> 相关内容

- [Skill Workshop](/tools/skill-workshop) 用于工具、存储、撤消和未使用的技能清理
- [创作技巧](/tools/creating-skills)手写技巧
- [Skills config](/tools/skills-config#workshop-settings) for the Workshop settings
- [`openclaw skills workshop` 的技能 CLI](/cli/skills#skill-workshop)
