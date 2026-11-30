---
summary: "判断何时为任务创建智能体，了解如何为它配置工作并打包成模板"
read_when:
  - 正在判断某项任务是否需要专用智能体
  - 正在为新智能体设置指令、技能、工具和执行计划
  - 正在将智能体打包成模板，或使用他人的模板
title: "智能体和模板"
---

你可以给一个智能体分配任务。每个智能体都有自己的工作区、指令和会话历史，可以持续处理同一项工作，省去重复说明。

模板是打包后的智能体，供他人在相同设置的基础上开始工作。模板携带任务配置，历史记录留在你原来的智能体里。

本页简要介绍这两种用法。各节链接指向对应的完整参考。

## <a id="when-to-make-a-new-agent"></a> 何时创建新智能体

OpenClaw 初始提供一个智能体，足以处理多种工作。遇到以下相对独立的任务时，可以另建一个智能体。

- 你经常请求它完成同一项工作，每次都需要重新说明。
- 任务有专用的指令、工具或执行计划，其他工作用不上。
- 你希望智能体积累一项任务的上下文。每个智能体有独立的工作区、记忆文件和会话，从任务中积累的信息会留在对应的智能体中。

工程和开发者关系工作中，常见例子包括以下任务。

- 查看贡献者提交的拉取请求并给出初步审查意见。
- 关注项目依赖的新安全公告。
- 跟进提及项目的消息并汇总其中需要回复的内容。
- 将录音剪辑成片段并整理节目笔记。

一次性任务可以直接交给已有的智能体。

要在 Control UI 中创建智能体，请在智能体选择器中选择 **Create new agent** 并为其命名。也可使用以下命令。

```bash
openclaw agents add pr-review --workspace ~/.openclaw/workspace-pr-review
```

智能体也可以服务于单独的人员、角色或渠道账号。参阅[多智能体路由](/concepts/multi-agent)了解配置方式，参阅 [`openclaw agents`](/cli/agents)了解全部创建选项。

## <a id="give-the-agent-its-job"></a> 给智能体分配任务

新智能体创建时已有名称和工作区。可以通过四项配置定义它的工作。

- 指令说明任务和边界，保存在智能体工作区的 Markdown 文件中。`AGENTS.md` 保存操作指令，`SOUL.md` 定义角色、语气和约束。请说明需要交付什么、哪些内容应保留，以及何时需要先询问你。参阅[智能体工作区](/concepts/agent-workspace)。
- 技能定义智能体每次应遵循的步骤。技能是包含 `SKILL.md` 文件的目录。工作区 `skills/` 目录下的技能仅对该智能体可见。参阅[技能](/tools/skills)和[创建技能](/tools/creating-skills)。
- 插件和 MCP 服务器提供任务所需的工具和服务，例如聊天渠道、网页搜索或第三方服务。它们安装在 Gateway 上，由多个智能体共享，每个智能体的工具策略还可限制其使用范围。参阅[插件](/tools/plugin)、[连接 MCP 服务器](/tools/mcp)和[多智能体沙箱和工具](/tools/multi-agent-sandbox-tools)。
- 自动化让智能体按计划运行。每项自动化都是分配给某个智能体的定时任务。参阅[自动化](/automation/cron-jobs)。

例如，以下自动化让 `pr-review` 智能体在每个工作日的 09:00 执行任务。

```bash
openclaw automations create "0 9 * * 1-5" \
  "Review contributor pull requests opened since the last run." \
  --name "Pull request review" \
  --agent pr-review
```

安排定时执行前，可以先手动运行几次，了解输出的样子。多次请求执行同一项工作时，智能体可能会建议将其添加为自动化。

## <a id="package-it-as-a-template"></a> 打包为模板

智能体能够完成任务后，可以将它打包，让其他人从同样的设置开始使用。模板默认可用，无需在 Labs 中开启。已有的高级设置 `gateway.controlUi.experimental.templates: false` 仍会禁用它。参阅[模板](/cli/templates)。

模板可以包含智能体指令、工作区文件、技能、插件、MCP 服务器和自动化。记忆、对话和凭据留在原智能体中。需要密钥的设置（例如 MCP 服务器令牌）使用环境变量引用。

智能体可以自行准备模板。审核界面在 Control UI 中打开，需要使用管理员连接。

1. 在智能体聊天中，请它“根据这个智能体创建一个新模板”。智能体会创建私有提案，并在同一对话中打开审核卡片。提案面向未来的使用者编写。
2. 如果卡片提示 **Sign in**，请在浏览器中授权访问 ClawHub。草稿就绪后，卡片会出现在同一对话中。选择 **Preview** 可检查具体的文件、技能、插件、MCP 服务器和自动化。预览为只读，需要修改时请让智能体修订提案。系统会拒绝已知的私有路径和疑似凭据的文本，其余内容请自行检查是否含有个人信息。
3. 要分享模板，请在卡片或预览中选择 **Publish**。发布操作必须由你完成。ClawHub 检查投稿时，卡片显示 **Pending**。模板可用后会显示 **Published** 及可供分享的链接。

你也可以手写模板。有关包格式，请参阅[模板](/cli/templates#author-locally)。

## <a id="start-from-someone-elses-template"></a> 使用他人的模板

发布的模板位于 [ClawHub](/clawhub)。打开 **Customize → Templates** 可浏览和搜索模板。未固定 Customize 时，可在 **Pages** 中找到它。别人分享 ClawHub 模板引用后，也可以通过命令行添加。

```bash
openclaw templates add @<publisher>/<slug>
```

添加模板会创建一个可由你修改的普通智能体。这是一次性操作，每次添加同一模板都会创建另一个智能体。可以像管理自己创建的智能体一样编辑新智能体的指令、技能和自动化，也可以删除它。

模板的指令和依赖来自其他作者，添加前请先检查模板会安装什么。在 Control UI 中打开模板，可阅读其工作区文件，并查看其技能、插件、MCP 服务器和自动化。选择 **Add** 会立即创建智能体，请先阅读这些详情。ClawHub 标记为需要审核的模板会显示警告并要求确认。可用以下命令预览而不创建智能体。

```bash
openclaw templates add @<publisher>/<slug> --dry-run --json
```

通过 Control UI 添加后，新智能体会在首次回复中列出仍需你处理的事项，例如登录 MCP 服务器或启用自动化。

## <a id="related"></a> 相关内容

- [模板](/cli/templates)——包格式和 `openclaw templates` 命令
- [`openclaw agents`](/cli/agents)——创建、列出和删除智能体
- [多智能体路由](/concepts/multi-agent)——隔离、渠道账号和绑定
- [智能体工作区](/concepts/agent-workspace)——保存智能体指令的文件
- [技能](/tools/skills)——技能如何加载及其可见范围
- [插件](/tools/plugin)——安装和配置插件
- [连接 MCP 服务器](/tools/mcp)——添加并验证 MCP 服务器
- [自动化](/automation/cron-jobs)——安排智能体执行任务
- [实验性功能](/concepts/experimental-features)——Labs 开关控制的功能
