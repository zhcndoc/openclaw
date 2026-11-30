---
summary: "Skills your agent learns on its own: how they are saved, undo, unused-skill cleanup, skill diet, /learn, config, storage, and operator surfaces"
read_when:
  - "您想知道您的代理如何保存和更新自己的技能"
  - "您想要撤消、存档或恢复学到的技能"
  - "您正在打开或关闭技能工坊学习"
  - You want to review learned changes before they apply
title: "技能工作坊"
sidebarTitle: "技能工作坊"
---

技能工坊拥有代理为自己编写的技能，称为 **学习技能**。代理在经过多步艰苦的工作后保存了一个程序，并修复了误导它的学到的技能； 30 天内无人使用的技能将被存档。每个更改都会立即应用，首先保存以前的版本，并且可以撤消。

学到的技能是程序，而不是记忆：用户重复执行任务的方法，因此代理不会每次都重新计算出来。关于用户或世界的事实属于[内存](/concepts/memory)。有关一个代码库的知识（例如其约定、构建命令或体系结构）属于该存储库的文档或 `AGENTS.md`，在那里工作的每个代理都会读取它，因此代理不会将其保存为学习的技能。

学到的技能属于一个代理，并且始终对其可见：它们绕过 `agents.defaults.skills` 和 `agents.entries.<id>.skills` 允许列表。要隐藏一个，请将其存档。

Skill Workshop ships as the bundled `skill-workshop` plugin, enabled by default.
Disabling it (`plugins.entries.skill-workshop.enabled: false`, `plugins.enabled: false`,
or a `plugins.allow` list without `skill-workshop`) stops loading learned skills into the
agent's prompt.
While it is off, the Control UI's Skill workshop page offers **Turn on Skill Workshop**
to operators with admin scope. It enables the plugin, adding it to `plugins.allow` when
needed, and loads the Workshop without a reload.

您自己编写的技能（工作区、项目、托管、ClawHub、插件和捆绑技能）不是 Workshop 技能。在源头编辑它们；参见[创作技巧](/tools/creating-skills)。有关共享网关上的配置文件拥有的技能，请参阅 [ 个人库创作](/tools/skill-workshop/personal-library)。

## <a id="how-the-agent-learns"></a> 智能体如何学习

- **在回合期间：** 当代理使用的已学技能结果错误或不完整时，它会查看该技能并修补误导步骤。在您可能会重复进行艰苦的多步骤工作之后，它可以节省工作流程，修补涵盖此类任务的技能，或者在没有技能时创建一项技能。
- **Background review:** after 10 accumulated model iterations in a conversation,
  a background run reviews it and saves anything worth keeping. In `propose`
  mode it saves a [draft](#drafts) for you to review instead.
  See [Self-learning](/tools/self-learning).
- **`/learn [request]`:** asks the agent to learn now, from the current
  conversation or from sources you name. Procedures become skills; facts and
  preferences go to memory when the memory plugin supports it. See [`/learn`](#learn).
- **从历史记录中学习：** Control UI 按钮可打开正常聊天，客服人员可在其中查看之前的对话并保存找到的内容。
- **未使用的技能清理：**学习的技能30天无人使用被存档。请参见 [ 未使用技能清理 ](#unused-skill-cleanup)。
- **Skill diet:** once a day, one oversized learned skill is shrunk without
  changing its rules. See [Skill diet](#skill-diet).

When you edit a Workshop skill, the current turn keeps the skill catalog it
received in its prompt. If the run reads the local file directly, a later
`skills_read` call in that turn sees the updated `SKILL.md`. A worker that
received a copy keeps using that copy for the rest of the turn. Once OpenClaw
publishes the refreshed catalog, the next turn uses it in the same session or
a new one.

<a id="changes-and-recovery" />

## <a id="undo"></a> 撤消

When a background run changes a skill, the Control UI chat shows a compact
**Learned** row; each skill name opens that skill in the Workshop. If a linked
skill or draft is no longer available, the Workshop says so rather than opening
another draft. Select **Back to workshop** to browse what is available.

Channel messages are off by default. Set `plugins.entries.skill-workshop.config.autonomous.channelNotices:
true` to post the notice to the conversation that triggered the review
instead; that session's Control UI chat then shows it as plain text:

```text
💾 Learned: updated `deploy-staging` (tightened the rollback step). Say "undo" to revert this skill change.
```

在对话中说“撤消”，无论通道通知打开还是关闭，代理都会使用 `skill_workshop` 恢复之前的版本。当评论没有改变时，什么也不会出现。 Slack 永远不会收到频道消息；它的会话仍然获得 Control UI 行。

要在不询问代理的情况下恢复一条评论更改的所有内容：

- 按通知上的 **撤消**。带按钮的通道将其呈现在线条下方；纯文本通道显示要复制的命令。
- 在 Control UI **Learned** 行上按 **撤消**。
- 发送`/learn undo <id>`，其中`<id>`是频道通知命令中的评论id。

每个都会恢复在审核第一次更改技能之前保存的版本，并对审核创建的技能进行存档。再次按下它会报告更改已被撤消。聊天命令需要所有者以及来自网关客户端的 `operator.admin`。

You can also undo one skill from its **History** tab in the Control UI or from
the CLI:

```bash
openclaw skills workshop restore deploy-staging
openclaw skills workshop restore deploy-staging --version <version-id>
```

恢复会在替换之前保存当前副本，因此撤消本身可以撤消。刚刚创建的技能没有早期版本；而是将其存档。

## Drafts

Set `plugins.entries.skill-workshop.config.autonomous.mode` to `"propose"` to review background
learning before it applies. Background reviews then change no skills. A review
that finds a lesson saves a draft: the complete proposed `SKILL.md` for the skill
it would create or replace, with its reason. Drafts are not announced and never
load as skills.

Review drafts in either place:

- **Control UI:** the **Drafts** list on **Plugins → Skill workshop** shows each
  draft with its reason. A draft for a live skill opens as a diff against it; a
  new skill opens as its instructions. **Apply** saves the draft through the
  normal versioned write, so the previous version is kept and **Undo** works.
  **Discard** deletes the draft and changes no skill.
- **Chat:** `/learn drafts` has the agent read every waiting draft and the live
  skills they would change, and judge them together. It proposes which changes
  to keep, merging related drafts, and asks before saving anything. It saves
  only what you approve, discards what you approve or reject, and leaves the
  rest for later. `/learn drafts <skill>` reviews only the drafts for that skill.
  Text after the command is your focus, for example
  `/learn drafts deploy-staging keep only the rollback step`.

Up to 50 drafts wait per agent. While 50 are waiting, reviews save nothing new.
Unused-skill cleanup and the skill diet run only in `auto` mode.

<a id="collection-review" />
<a id="weekly-curator" />

## <a id="unused-skill-cleanup"></a> 未使用的技能清理

学习开启后，OpenClaw 会存档 30 天内没有任何活动的已学技能，并在更改源中显示原因 `unused for 30 days` 和参与者 `curator`。活动是最新的：对其 `SKILL.md` 的记录读取、前台 `skill_workshop` `view` 及其最后更改（创建、修补、恢复）。少于 30 天的技能永远不会被存档。在完成转弯后，每个代理每天最多运行一次检查，并且不会延迟转弯。存档是普通版本存档：随时恢复。

清理仅针对网关进程中默认运行时为嵌入式 OpenClaw harness的代理运行。 Codex 应用程序服务器利用其本机 shell 读取技能，OpenClaw 无法将其归因于技能，因此 Codex 代理的清理工作不会进行，而不是归档正在使用的技能。

早期版本每周运行一次策展人自动化 （`skill-collection-review:<agentId>`）。它已退役：网关在升级时删除这些 cron 行并且不创建替换项。

## Skill diet

Learned skills grow as lessons are added, and every run that uses a skill reads
its whole `SKILL.md`. In `auto` mode, the daily pass that runs unused-skill
cleanup also diets one oversized learned skill per agent:

1. **Pick.** A skill qualifies when its `SKILL.md` body is over 12 KB and it
   has not changed for a day. Qualifying skills are taken in turn by name, one
   per day.
2. **Rewrite.** The agent's primary model moves whole `##` sections that only
   some runs need into new files under `references/` and ends `SKILL.md`
   with a `## Look up the case` index. It tightens the remaining text and adds
   no rules.
3. **Check.** OpenClaw copies the moved sections verbatim, re-pointing their
   relative links, and requires every link and heading anchor to resolve, every
   new reference to be linked from `SKILL.md`, `SKILL.md` to shrink by at least
   20%, and every file to pass normal Workshop validation. Skills that use
   titled or reference-style Markdown links are not split.
4. **Review.** A separate model call compares the original `SKILL.md` with the
   rewrite rule by rule. It reports rules that were dropped or weakened, rules
   that moved to a reference the agent would not read when they apply, and
   added rules. Findings go back for one repair. If the second review still
   reports any, the skill is left unchanged.
5. **Publish.** The result is one versioned change by actor `curator`, with a
   summary such as `diet: SKILL.md 20.1 → 7.8 KB; moved 8 section(s) to …`. If
   the skill changed while the diet ran, nothing is written.

To undo a diet, restore the previous version from the skill's history in the
Control UI or with `openclaw skills workshop restore <name>`. Restoring also
removes the reference files the diet added. A skill that cannot be dieted, for
example one long procedure section or a Markdown file outside `assets/`,
`examples/`, `references/`, `scripts/`, and `templates/`, is left unchanged and
tried again when its turn comes around. A diet makes two to four tool-free model calls on the
agent's primary model and sends the skill's text to that provider.

<a id="learn" />

## `/learn`

```text
/learn
/learn docs/runbook.md; focus on recovery
/learn drafts
/learn drafts deploy-staging keep only the rollback step
```

`/learn` is a normal foreground turn. With no request, the agent saves the
reusable workflow from the current conversation. With a request, it gathers the
named paths, URLs, notes, or conversation references with its normal tools and
honors any focus, scope, or naming you give. It views related skills first,
patches the one that covers the task, and creates a new skill only when none
does. Related skills that cover the same class of task get merged into one
umbrella skill: it patches the survivor and archives the rest with
`absorbed_into`. Then it tells you which skill changed. If there is nothing
durable to learn, it changes nothing. `/learn drafts [skill] [focus]` reviews
the waiting [drafts](#drafts) and asks before saving.

When the selected memory plugin supports learning (see
[provider-neutral memory runtime](/plugins/sdk-overview/memory-and-context#provider-neutral-memory-runtime)),
`/learn` covers both media: procedures for a
repeatable class of task go to learned skills, and facts, preferences,
decisions, and knowledge about one codebase or person go to memory, following
the memory plugin's guidance. With `skill_workshop` hidden, `/learn` learns into
memory alone.

`/learn` works in every learning mode. It replies with an explanation instead
when neither `skill_workshop` nor the memory plugin's learning tools are
available, for example in a sandboxed session or when tool policy hides them.

`/learn undo <id>` 是一个例外：使用评论 ID，它会在不进行模型转换的情况下恢复后台评论。请参见 [ 撤消 ](#undo)。 `/learn` 之后的任何其他文本都是请求。

## <a id="agent-tool"></a> 代理工具

内置的 `skill_workshop` 工具是每次学习技能更改的方式。它是`tools.profile: "coding"`的一部分；如果策略更严格，则添加到`tools.allow`或`tools.alsoAllow`。

| 操作        | 参数                                           | 作用                                                                   |
| ------------- | ---------------------------------------------------- | ------------------------------------------------------------------------ |
| `list`        | —                                                    | Lists live skills, archived skills, and waiting drafts                   |
| `view`        | `name`，可选`file_path`，`version`              | 读取当前文件或已保存版本的文件                            |
| `create`      | `name`、`content`（完整 `SKILL.md`）                  | 创造新技能                                                      |
| `patch`       | `name`、`old_text`、`new_text`、可选 `file_path` | 替换一个精确、唯一的跨度                                          |
| `write_file`  | `name`, `file_path`, `content`                       | 写入支持文件，或重写`SKILL.md`                            |
| `remove_file` | `name`, `file_path`                                  | 删除一个支持文件； `SKILL.md` 仅经过 `archive`         |
| `archive`     | `name`，可选`absorbed_into`，`reason`           | 隐藏技能； `absorbed_into` 命名现在涵盖它的实时技能 |
| `restore`     | `name`，可选`version`                           | 恢复最新保存的版本，或名为                      |
| `draft`       | `name`, `content` (full `SKILL.md`)                  | Saves a [draft](#drafts) for review; changes no skill                    |
| `view`        | `draft`, optional `file_path`                        | Reads a waiting draft                                                    |
| `discard`     | `draft`                                              | Deletes a reviewed draft; background reviews cannot discard              |

每个变异操作都接受 `reason`，这是出现在更改提要和聊天通知中的一小行。每次更改都会首先保存以前的版本。

写入在落地之前会经过验证：

- 新名称使用 1-63 个小写字母、数字或连字符，并以字母或数字开头。早期版本保存的较长名称仍会列出并易于管理。
- `SKILL.md` needs frontmatter whose `name` matches the skill directory and a
  `description` of 1-1024 bytes (aim for about 160). It must fit within `plugins.entries.skill-workshop.config.maxSkillBytes`.
- 支持文件位于 `references/`、`templates/`、`scripts/` 或 `assets/` 下，每个最多 256 个 KiB。绝对路径、遍历和符号链接都被拒绝。
- A 关键安全扫描程序发现（包括字面上的秘密）拒绝写入并命名文件、行和规则。

The background review must `view` an existing skill before it can `patch`,
`write_file`, `remove_file`, or `archive` it, and its archives need
`absorbed_into` or `reason`. In `propose` mode it can only `list`, `view`, and
`draft`. A foreground `view` counts as using the skill.

成功的 `create`、`patch` 或 `write_file` 或 `SKILL.md` 可能会以最多三行 `Advisory (not blocking)` 结尾：编写引入的写入问题（超过 160 字节的描述或以“此技能”开头，正文超过 250 行或 12 KB，强调字、三个或更多 Never/Don 步骤、更新注释或日期）。写入已经落地。 `create` 还列出了代理学习的其他技能，因此代理自行决定新技能是否重复并应合并。

## <a id="configuration"></a> 配置

```json5
{
  plugins: {
    entries: {
      "skill-workshop": {
        config: {
          autonomous: { mode: "auto" },
          maxSkillBytes: 40000,
        },
      },
    },
  },
}
```

| 设置                                     | 默认值  | 作用                                                                                  |
| ----------------------------------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `plugins.entries.skill-workshop.config.autonomous.mode`           | `"auto"` | `"auto"` enables the background review, unused-skill cleanup, and the [skill diet](#skill-diet). `"propose"` makes the review save [drafts](#drafts). `"off"` disables all three. |
| `plugins.entries.skill-workshop.config.autonomous.channelNotices` | `false`  | Also post background review notices to channel conversations, except Slack.                                                                                                       |
| `plugins.entries.skill-workshop.config.maxSkillBytes`             | `40000`  | Maximum `SKILL.md` size in bytes (1024-200000).                                                                                                                                   |

```bash
openclaw config set plugins.entries.skill-workshop.config.autonomous.mode off
openclaw config set plugins.entries.skill-workshop.config.autonomous.mode propose
openclaw config set plugins.entries.skill-workshop.config.autonomous.mode auto
```

With `off` or `propose`, the agent can still create and update learned skills when you ask,
through `/learn`, or in a **Learn from past conversations** session. See
[Skills config](/tools/skills-config#workshop-settings) for the schema.

## <a id="where-files-live"></a> 文件所在位置

```text
<agentDir>/workshop-skills/
  <name>/
    SKILL.md
    references/  templates/  scripts/  assets/
  .archive/
    <name>/<versionId>/     # full copy of the skill before each change
  .drafts/
    <draftId>/SKILL.md      # proposed skill waiting for /learn drafts
```

`<agentDir>` 默认为 `<state-dir>/agents/<agentId>/agent`，或设置时为 `agents.entries.<id>.agentDir`。 `<state-dir>` 是 `~/.openclaw`，除非 `OPENCLAW_STATE_DIR` 覆盖它。

每次更改之前都会保存一个版本，包括存档和恢复。每个技能保留最新的 10 个版本。存档技能没有实时目录；其最新版本恢复了它。更改源（谁更改了哪些技能、何时更改以及为何更改）位于状态数据库中，并为每个代理保留最新的 500 个条目。

## <a id="operator-surfaces"></a> 操作员表面

- **Control UI:** open **Plugins → Skill workshop**. Learned skills are listed
  most used first (or by recent activity or name). Skills idle for two weeks are
  flagged, since [unused-skill cleanup](#unused-skill-cleanup) may archive them
  at 30 days.
  Selecting a skill shows its instructions, support files, and history.
  The Workshop's **History** view lists the latest change per skill. Select a
  change to open the skill's own **History** tab, where you can compare versions,
  restore an earlier version, or undo a change. **Archive** and **Restore**
  move the skill to the other list immediately. The row says **Archiving…** or
  **Restoring…** until the Gateway confirms. If the request is refused, the skill
  returns to its original list and the Workshop shows the error. The **Drafts** list
  appears in `propose` mode or while drafts wait; see [Drafts](#drafts). The page
  header holds the learning mode switch and
  **Learn from history**. If the learning configuration cannot be loaded, the
  page shows the error and a **Retry** button while keeping the skill library available.
- **CLI：** `openclaw skills workshop list | changes | show | archive | restore`。请参阅 [ 技能 CLI](/cli/skills#skill-workshop)。
- **插件：** [`skill_changed`](/plugins/hooks/reference#skill-lifecycle) 挂钩观察每个提交的创意工坊更改。

网关方法采用可选的 `agentId`（省略时默认代理）：

| 方法                    | 范围            | 参数                          | 返回内容                                                                                         |
| ------------------------------ | ---------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `skills.workshop.list`         | `operator.read`  | —                                          | `agentId`, `mode`, `root`, live `skills` (with `useCount`, `lastUsedAtMs`), `archived` versions, waiting `drafts` (`id`, `skillName`, `summary`, `createdAtMs`) |
| `skills.workshop.changes` | `operator.read`  | `limit` (up to 500), `beforeMs` | `changes`，最新的在前                                                                         |
| `skills.workshop.read`         | `operator.read`  | `name`, `filePath`, `versionId`, `draftId` | `name`, `filePath`, `content`, `files`                                                                                                                          |
| `skills.workshop.archive`      | `operator.admin` | `name`, `reason`                           | `change`                                                                                                                                                        |
| `skills.workshop.restore`      | `operator.admin` | `name`, `versionId`                        | `change`                                                                                                                                                        |
| `skills.workshop.undo`    | `operator.admin` | `runId`（评论的运行 ID）     | `status`（`undone` 或 `already-undone`）、`changes` 通过此调用                            |
| `skills.workshop.applyDraft`   | `operator.admin` | `name`, `draftId`                          | `changes` made by saving the draft; the draft is deleted                                                                                                        |
| `skills.workshop.discardDraft` | `operator.admin` | `name`, `draftId`                          | `changes` (always empty); the draft is deleted                                                                                                                  |

Archive, restore, undo, and applied drafts from the CLI, Control UI, chat, or Gateway are
recorded as `user` changes.

<a id="when-an-older-backup-cannot-be-restored-automatically" />

## <a id="upgrading-from-earlier-releases"></a> 从早期版本升级

Earlier releases staged learned skills as proposals for review. `openclaw doctor
--fix` exports any pending proposals to the [drafts](#drafts) directory and
removes the old settings; see [State migrations](/cli/doctor/state-migrations)
and [Skills config](/tools/skills-config#workshop-settings). Review them
with `/learn drafts`. Proposals that an earlier Doctor exported to
`.archive/.retired-proposals/` move to `.drafts/` on the next Doctor run.

早期的 `skills.proposals.*` 和 `skills.curator.*` 网关方法保持注册状态，但返回指向上述方法的错误。删除了 `skill_proposal_evaluate` 和 `skill_proposal_changed` 插件挂钩；参见 [ 移除表面 ](/plugins/sdk-migration/removed-surfaces#skill-workshop-proposal-hooks)。

不再读取先前每周审核在 `<agentDir>/skill-workshop/collection-backups/` 下编写的备份。手动从其中复制您需要的任何文件； OpenClaw 不会恢复它们。

## <a id="troubleshooting"></a> 故障排查

| 问题                            | 检查                                                                                                                                                                          |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nothing is ever learned            | `plugins.entries.skill-workshop.config.autonomous.mode` is `auto` (or `propose`, then check `/learn drafts`), the conversation is eligible, and tool policy allows `skill_workshop`. See [Self-learning](/tools/self-learning#troubleshooting). |
| 代理无法调用 `skill_workshop` | 沙盒运行无法获取该工具。使用非沙盒会话或 CLI。否则，将该工具添加到 `tools.allow` 或 `tools.alsoAllow`。                                      |
| 写入被拒绝                 | 该错误指定了修复方法：重命名技能、更正标题、缩短描述或 `SKILL.md`，或删除标记行。                                         |
| 进行了不需要的更改        | 按通知上的 **Undo**，说“撤消”，发送 `/learn undo <id>`，或运行 `openclaw skills workshop restore <name>`。                                                           |
| 技能意外存档  | 未使用的技能清理会存档 30 天内没有活动的技能。运行 `openclaw skills workshop restore <name>`。                                                              |
| A skill was split into references  | The daily [skill diet](#skill-diet) shrank it. Run `openclaw skills workshop restore <name>` to undo.                                                                                                                                           |

In `auto` and `propose` modes, `openclaw doctor` runs the `skill-workshop/tool-policy`
check for each agent. It names the sandbox setting or the config layer that
hides `skill_workshop` and the exact `allow` or `alsoAllow` change to make.

## <a id="related"></a> 相关内容

- [自学](/tools/self-learning)用于背景审查
- [Skills](/tools/skills) 用于加载顺序和可见性
- [手写创作技巧](/tools/creating-skills) `SKILL.md`
- [Skills config](/tools/skills-config#workshop-settings) for the Workshop settings schema
- [`openclaw skills workshop` 的技能 CLI](/cli/skills#skill-workshop)
