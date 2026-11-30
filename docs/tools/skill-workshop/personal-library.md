---
summary: "在共享网关上创建和更新个人资料拥有的个人技能"
title: "个人图书馆创作"
read_when:
  - "您正在共享网关上创建或更新个人库技能"
  - "您需要个人创建、更新、读取和文件保存规则"
  - "您想知道个人出版物为何被拒绝"
---

## <a id="personal-library-authoring"></a> 个人库创作

On a shared Gateway, ask the agent normally: **Create a skill for me that
summarizes a reviewed change list.** The authenticated requester owns the
result, even when another person created or owns the session. No separate
authoring mode or identity argument is required.

The agent authors personal skills with the `skill_library` tool, separate from
the Workshop `skill_workshop` tool. Human turns with library authority get
`skill_library`. On a shared Gateway, or for a non-administrator, that is the
only skill-authoring tool. The administrator of a single-profile Gateway also
keeps `skill_workshop` for learned skills, so explicitly ask for a
personal-library skill when that is the intended destination. Tool policy controls `skill_library` like any `group:agents` tool.

个人创建和更新操作在验证和扫描后发布完整的托管修订。响应指出了技能和修订，并解释了它何时可用。发布不会替换当前会话的选择：要求在下一轮明确附加或刷新它。更新前阅读：响应包括面向人的`slug`、生成的命令`name`、修订和个人编辑权限。更新参数 `name` 表示 slug，而不是命令名称。更新时省略 `name` 或 `proposal_content` 以保留它们。

对于个人模型操作，`files` 包含命名的支持文件更新插入；省略它或传递 `[]` 将保留所有其他文件。省略的可执行标志也被保留。使用 `delete_files` 有意删除精确的支撑路径。重复或冲突的编辑以及 `SKILL.md` 的删除将被拒绝；将其全身更换为`proposal_content`。运营商 `skills.library.save` 继续替换整个捆绑包。

使用 `read` 和 `artifact_path` 来读取整个 UTF-8 支持文件，默认为 `SKILL.md`。二进制或超大工件会产生明显的遗漏，并引导您找到我的技能或 CLI；它们永远不会作为部分指令或 Base64 转储返回。个人创作没有待稿行动：主动提出的改进是建议，而不是出版物。

个人突变需要当前的、经过验证的人类转变。自主审查、cron 作业和子运行不会获得新的个人创作许可。如果其他人负责主动创作，请在发布前发送一条新的归因消息。共享使团队可以使用一项技能；只有管​​理员可以将其管理所有权转移给团队。
