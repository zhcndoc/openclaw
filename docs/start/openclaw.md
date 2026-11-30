---
summary: "用于将 OpenClaw 作为个人助手运行的端到端指南，并附带安全注意事项"
read_when:
  - "为新的助手实例进行初始化"
  - "审查 safety/permission 的影响"
title: "个人助手设置"
---

OpenClaw is a self-hosted gateway that connects Discord, Google Chat, iMessage, Matrix, Microsoft Teams, Signal, Slack, Telegram, WhatsApp, Zalo, and more to AI agents. This guide covers the "personal assistant" setup: a dedicated WhatsApp number that behaves like your always-on AI assistant. This is a personal claw. Setting up one gateway for a whole team instead? See [Multiplayer](/start/multiplayer).

## <a id="good-defaults-first"></a> Good 默认优先

连接的代理是一种功能强大的代理：根据您的工具策略，它可以运行命令、处理工作区中的文件以及代表您向人员发送消息。默认设置使该权力仅限于您；有一些设置值得预先确认：

- 始终设置 `channels.whatsapp.allowFrom`（切勿在你的个人 Mac 上对全世界开放运行）。
- 为助手使用一个专用的 WhatsApp 号码。
- Review the jobs in `openclaw automations list --all`. Fresh setup leaves the **Proactive check** disabled. Enable it with `openclaw automations enable <job-id>` if you want periodic checks. Immediate event-driven follow-ups can still run, so keep tool policy and sandboxing conservative until you trust the setup.

## <a id="prerequisites"></a> 先决条件

- OpenClaw 已安装并上线 - 如果您尚未执行此操作，请参阅 [ 获取 Started](/start/getting-started)
- 已安装的 WhatsApp 插件，或在入门期间选择的 WhatsApp。 WhatsApp是一个按需安装的官方插件。查看 [WhatsApp](/channels/whatsapp)
- A 助理的第二个电话号码 （SIM/eSIM/prepaid）

## <a id="the-two-phone-setup-(recommended)"></a><a id="the-two-phone-setup-recommended"></a> 双手机设置（推荐）

你需要这样配置：

```mermaid
flowchart TB
    A["<b>Your Phone (personal)<br></b><br>Your WhatsApp<br>+1-555-YOU"] -- message --> B["<b>Second Phone (assistant)<br></b><br>Assistant WA<br>+1-555-ASSIST"]
    B -- linked via QR --> C["<b>Your Mac (openclaw)<br></b><br>AI agent"]
```

如果你将你的个人 WhatsApp 链接到 OpenClaw，那么发给你的每一条消息都会变成“代理输入”。这通常不是你想要的。

## <a id="5-minute-quick-start"></a> 5 分钟快速开始

1. 配对WhatsApp网页（显示QR；用助手手机扫描）：

```bash
openclaw channels login
```

2. 启动 Gateway（保持运行）：

```bash
openclaw gateway --port 18789
```

3. 在 `~/.openclaw/openclaw.json` 中放入一个最小配置：

```json5
{
  gateway: { mode: "local" },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

现在，从你的允许名单中的手机向助手号码发送消息即可。

当初始化完成后，OpenClaw 会自动打开仪表盘，并打印一个干净的（未加 token 的）链接。如果仪表盘提示进行身份验证，请将已配置的共享密钥粘贴到 Control UI 设置中。初始化默认使用 token（`gateway.auth.token`），但如果你将 `gateway.auth.mode` 切换为 `password`，也可以使用密码验证。稍后重新打开：`openclaw dashboard`。

## <a id="give-the-agent-a-workspace-(agents)"></a><a id="give-the-agent-a-workspace-agents"></a> 为代理提供工作区（AGENTS）

OpenClaw 会从其工作区目录中读取操作说明和“记忆”。

默认情况下，OpenClaw 使用 `~/.openclaw/workspace` 作为代理工作区，并在载入或首次代理运行时自动创建它（加上启动器 `AGENTS.md`、`SOUL.md`、`IDENTITY.md`、`USER.md`）。将特定于环境的工具注释放在 `AGENTS.md` 的 `## Tools` 部分中。 `BOOTSTRAP.md` 仅为全新工作区创建，删除后不应再出现。 `MEMORY.md` 是可选的，不会自动创建；如果存在，它将加载正常会话。子代理会话仅注入 `AGENTS.md`。

<Tip>
把这个文件夹当作 OpenClaw 的记忆，并将其作为一个 git 仓库（最好是私有仓库），这样你的 `AGENTS.md` 和记忆文件就能得到备份。如果已安装 git，全新的工作区会自动执行 `git init`。
</Tip>

要在不运行完整入门向导的情况下创建工作区和配置文件夹：

```bash
openclaw setup --baseline
```

（直接运行 `openclaw setup` 是 `openclaw onboard` 的别名，会执行完整的交互式向导。）

完整的工作区布局 + 备份指南：[Agent workspace](/concepts/agent-workspace) 记忆工作流：[Memory](/concepts/memory)

可选：使用 `agents.defaults.workspace` 选择不同的工作区（支持 `~`）。

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
    },
  },
}
```

如果你已经从仓库中提供了自己的工作区文件，也可以完全禁用引导文件创建：

```json5
{
  agents: {
    defaults: {
      skipBootstrap: true,
    },
  },
}
```

## <a id="the-config-that-turns-it-into-%22an-assistant%22"></a><a id="the-config-that-turns-it-into-an-assistant"></a> 将其变成“助手”的配置

OpenClaw 默认提供了适合助手的配置，但你通常还需要调整：

- persona/instructions in [`SOUL.md`](/concepts/soul)
- 思考默认值（如果需要）
- proactive automation jobs (once you trust it)

示例：

```json5
{
  logging: { level: "info" },
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      thinkingDefault: "high",
      timeoutSeconds: 1800,
    },
    entries: {
      main: {
        groupChat: {
          mentionPatterns: ["@openclaw", "openclaw"],
        },
      },
    },
  },
  channels: {
    whatsapp: {
      allowFrom: ["+15555550123"],
      groups: {
        "*": { requireMention: true },
      },
    },
  },
  session: {
    scope: "per-sender",
    resetTriggers: ["/new", "/reset"],
    reset: {
      mode: "daily",
      atHour: 4,
      idleMinutes: 10080,
    },
  },
}
```

## <a id="sessions-and-memory"></a> 会话与记忆

- 会话行、转录行以及元数据（token 使用量、最后路由等）：`~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite`
- Legacy/archive 转录工件：`~/.openclaw/agents/<agentId>/sessions/`
- 旧版行迁移来源：`~/.openclaw/agents/<agentId>/sessions/sessions.json`
- `/new` 或 `/reset` 会为该聊天开启一个全新的会话（可通过 `session.resetTriggers` 配置）。如果单独发送，OpenClaw 会确认重置，而不会调用模型。
- `/compact [instructions]` 会压缩会话上下文并报告剩余的上下文预算。

<a id="heartbeats-proactive-mode" />

## Proactive automations

Proactive checks are ordinary editable [Automations](/automation/cron-jobs).
Fresh setup creates a disabled check for the ambient owner. Once enabled, it
normally runs every 30 minutes. When that agent uses Anthropic OAuth/token authentication,
including Claude CLI reuse, the provider's setup default is one hour. Later
provider changes do not rewrite an existing job's schedule.

The default check uses the owner's main conversation, gives foreground work
priority, and delivers to a positively identified owner DM. Its instructions
ask it to follow its scratch checklist and relevant context, avoid repeating old
tasks, and return `NO_REPLY` when nothing needs attention. Edit its schedule,
prompt, active hours, or delivery on the **Automations** page or through the CLI:

```bash
openclaw automations list --all
openclaw automations show <job-id>
openclaw automations edit <job-id> --every 30m
openclaw automations scratch <job-id> --set "Check only for newly blocked work."
openclaw automations enable <job-id>
```

The default job sets `skipIfScratchEmpty`: explicitly empty scratch (blank lines,
comments, headings, fence markers, or empty checklist stubs) skips a run. Missing
scratch still runs. Use `--direct-policy block` to block DM delivery, or
`--no-deliver` to disable runner fallback delivery. These policies are stored on
the job, not under agent heartbeat configuration.

Run `openclaw doctor --fix` to migrate supported July 2026 and later heartbeat
configuration and checklists. After migration, edit or remove the job itself;
restarts, config reloads, and later Doctor runs do not recreate a deleted job.
See [Heartbeat migration](/gateway/heartbeat).

Checks run full agent turns, so shorter intervals use more tokens. Immediate
events such as background exec completion use normal session execution and do
not depend on a periodic job being enabled.

## <a id="media-in-and-out"></a> 收发媒体

入站附件 （images/audio/docs） 可以通过模板显示在您的命令中：

- `{{AttachmentPath}}`（本地临时文件路径）
- `{{AttachmentUrl}}`（原始 URL 或提供方引用）
- `{{AttachmentContentType}}`（MIME 内容类型）
- `{{AttachmentDir}}`（包含本地路径的目录）
- `{{AttachmentIndex}}`（从零开始的源事实索引）
- `{{Transcript}}`（如果启用了音频转录）

较旧的 `{{MediaPath}}`、`{{MediaUrl}}`、`{{MediaType}}` 和 `{{MediaDir}}` 名称仍然可用，但已作为弃用的兼容别名保留。

来自代理的外发附件会在消息工具或回复载荷中使用结构化媒体字段，例如 `media`、`mediaUrl`、`mediaUrls`、`path` 或 `filePath`。消息工具参数示例：

```json
{
  "message": "Here's the screenshot.",
  "mediaUrl": "https://example.com/screenshot.png"
}
```

OpenClaw 会把结构化媒体与文本一起发送。为了兼容性，旧式的最终助手回复仍可能被规范化，但工具输出、浏览器输出、流式块和消息操作不会将文本解析为附件命令。

如果必须使用旧式最终回复中的 `MEDIA:` 行，请将其保留为独立的纯文本行。Markdown 包装、代码围栏和诸如 `**MEDIA:/path.png**`、`` `MEDIA:/path.png` `` 或 `Here is the image: MEDIA:/path.png` 这样的行内文本都会被保留为文本，不会附加媒体。请参阅[富输出协议](/reference/rich-output-protocol#legacy-media-lines)。

本地路径行为遵循与代理相同的文件读取信任模型：

- 如果 `tools.fs.workspaceOnly` 是 `true`，则出站本地媒体路径仍限制为 OpenClaw 临时根、媒体缓存、代理工作区路径以及活动会话沙箱中生成的文件。同级沙箱中的文件仍然无法访问。
- 如果 `tools.fs.workspaceOnly` 为 `false`，外发的本地媒体可以使用代理已经被允许读取的主机本地文件。
- 本地路径可以是绝对路径、相对工作区路径，或使用 `~/` 的主目录相对路径。
- 主机本地发送仍然仅允许媒体和支持的文档类型（图像、音频、视频、PDF、Office 文档，包括启用宏的 Excel `.xlsm` 以及经过验证的文本文档，例如 Markdown/MD、TXT、JSON、YAML 和YML）。这是现有主机读取信任边界的扩展，而不是秘密扫描器：如果代理可以读取主机本地 `secret.txt` 或 `config.json`，则当扩展名和内容验证匹配时，它可以附加该文件。文件类型验证并不能确定附加工作簿的宏可以安全运行。

将敏感文件保留在代理可读文件系统之外，或保留 `tools.fs.workspaceOnly: true` 以进行更严格的本地路径发送。

当消息工具无法暂存当前对话的附件时，其错误会标识文件和报告的原因，例如文件丢失或本地格式不受支持。位于工作区内部并不意味着每种文件类型都适合主机本地附件读取。

## <a id="operations-checklist"></a> 运维检查清单

```bash
openclaw status          # local status (creds, sessions, queued events)
openclaw status --all    # full diagnosis (read-only, pasteable)
openclaw status --deep   # check channels (WhatsApp Web + Telegram + Discord + Slack + Signal)
openclaw health --json   # gateway health snapshot over the WS connection
```

Logs live under the selected state directory's `logs/` directory:
`openclaw-YYYY-MM-DD.log` for the default profile and
`openclaw-<profile>-YYYY-MM-DD.log` for named profiles. Use `openclaw logs`
to discover the active path; see [log locations](/logging#where-logs-live).

## <a id="next-steps"></a> 下一步

- WebChat: [WebChat](/web/webchat)
- Gateway 运维：[Gateway 运行手册](/gateway)
- Cron + 唤醒：[Cron 作业](/automation/cron-jobs)
- macOS 菜单栏伴侣：[OpenClaw macOS 应用](/platforms/macos)
- iOS 节点应用：[iOS 应用](/platforms/ios)
- Android 节点应用：[Android 应用](/platforms/android)
- Windows 集线器：[Windows](/platforms/windows)
- Linux 状态：[Linux 应用](/platforms/linux)
- 安全：[安全](/gateway/security)

## <a id="related"></a> 相关内容

- [入门](/start/getting-started)
- [设置](/start/setup)
- [渠道概览](/channels)
