---
summary: "cron下的自动化配置加上媒体模型模板变量表面"
read_when:
  - "安排 cron 自动化"
  - "配置自动化故障警报"
  - "查找媒体模型模板变量"
title: "配置——自动化和媒体模板变量"
---

`cron.*` 下预定的自动化键，加上媒体模型模板变量表面。

完整密钥索引和其他顶级配置域，请参见[配置参考](/gateway/configuration-reference)。

## <a id="automations-(cron)"></a><a id="automations-cron"></a> 自动化（`cron`）

```json5
{
  cron: {
    enabled: true,
    triggers: {
      enabled: true,
    },
    webhookToken: "replace-with-dedicated-token", // optional bearer token for outbound webhook auth
    webhookSsrfPolicy: {
      allowedHostnames: ["127.0.0.1"], // optional exact exception for a trusted receiver
    },
    sessionRetention: "24h", // duration string ("0h" disables) or false
  },
}
```

- `enabled`：执行已存储的自动化任务（默认：`true`）。设置为 `false` 可暂停所有自动化执行，而不会删除任务。
- `skipMissedJobs`：启动时跳过错过的重复出现的 （`cron`/`every`） 插槽，并前进到下一个未来出现的位置（默认值：`false`）。一次性 （`at`） 追赶不变。
- `triggers.enabled`：运行事件驱动的自动化触发器（默认值：`true`）。设置 `false` 以禁用条件触发器、脚本负载、流计划和事件源准入。
- `sessionRetention`：在清理 SQLite 会话行之前，保留已完成的隔离自动化运行会话的时长。也控制已归档的已删除自动化记录的清理。默认值：`24h`；设置为 `false` 或 `"0h"` 等零时长可禁用（负时长无效）。
- 终端运行历史记录保留 7 天（`lost` 行保留 24 小时），每个作业和历史记录类强制执行最新的 2000 行作为附加上限。
- `webhookToken`：用于自动化 webhook POST 投递（`delivery.mode = "webhook"`）的 bearer 令牌；如果省略，则不会发送身份验证标头。
- `webhookSsrfPolicy`：用​​于主要、完成、故障目标和故障警报 Webhook 的共享出站 SSRF 策略。 Private/internal 省略时目标将被阻止。更喜欢精确的 `allowedHostnames`；仅将 `dangerouslyAllowPrivateNetwork: true` 用于受信任的专用网络接收方。窄假 IP 代理标志是 `allowRfc2544BenchmarkRange` 和 `allowIpv6UniqueLocalRange`。
- `webhookSsrfPolicy.blockedHostnames`：拒绝 DNS 之前的确切主机和通配符子域以及所有允许规则。 `*.example.com` 不包括顶点；单独添加`example.com`来阻止它。为空或未设置不会增加任何拒绝。

The `cron` block is strict; `cron.enabled`, `cron.skipMissedJobs`, `cron.triggers`, `cron.webhookToken`,
`cron.webhookSsrfPolicy`, `cron.sessionRetention`, `cron.delivery`, `cron.failureAlert`, `cron.agents`, and `cron.creators` are the only accepted keys. The
retired `cron.webhook` fallback URL is gone: runtime delivery uses per-job
`delivery.mode = "webhook"` plus `delivery.to`, or `delivery.completionDestination`
when preserving announce delivery. `openclaw doctor --fix` strips a leftover
`cron.webhook` from existing config files.

### `cron.delivery`, `cron.agents`, and `cron.creators`

```json5
{
  cron: {
    // Gateway-wide default for jobs that name no route of their own
    delivery: { channel: "telegram", to: "-100123456789", threadId: 1 },
    failureAlert: { channel: "telegram", to: "-100123456789:topic:1" },
    agents: {
      // Jobs owned by this agent use these instead of the Gateway-wide routes
      ops: {
        delivery: { channel: "telegram", to: "-100123456789", threadId: 2 },
        failureAlert: { channel: "telegram", to: "-100123456789:topic:2" },
      },
    },
    creators: {
      // Jobs created by this Gateway profile use these over agent and Gateway-wide routes
      "profile-id": {
        delivery: { channel: "telegram", to: "-100123456789", threadId: 3 },
        failureAlert: { channel: "telegram", to: "-100123456789:topic:3" },
      },
    },
  },
}
```

- `delivery`: default announce destination (`channel`, `to`, optional `threadId` and `accountId`; `to` is required). It applies at run time to `announce` jobs that set no `channel` other than `"last"`, no `to`, `threadId`, or `accountId`, and no owner targeting. It replaces the remembered creating-chat route and the single-channel fallback for those jobs. Jobs with `delivery.mode` `"none"` or `"webhook"` never gain a chat destination.
- `agents.<agentId>.delivery`: the same shape, for jobs owned by that agent. The owner is the job's `agentId`, else the agent in its session key, else the default agent. It replaces `cron.delivery` whole; fields are not merged.
- `agents.<agentId>.failureAlert`: failure-alert route fields only (`mode`, `channel`, `to`, `threadId`, `accountId`) for jobs owned by that agent. They replace the route fields of `cron.failureAlert` whole; `enabled`, `after`, `cooldownMs`, and `includeSkipped` stay Gateway-wide, so `cron.failureAlert.enabled: false` still disables inherited alerts. Like a `cron.failureAlert` object, an agent route activates the alert policy for that agent's jobs.
- `creators.<profileId>.delivery` and `creators.<profileId>.failureAlert`: the same shapes, for jobs created by that person. The key is the Gateway profile id recorded as the job's creator when it was created: the operator profile that created it, or the human profile that asked an agent to create it. Jobs created before creator recording, and jobs whose creator is channel-only, unknown, an agent with no delegating human, or the system, have no creator default. Keys match exactly. A creator entry wins over the owner agent's entry and replaces it whole.
- Defaults resolve at run time and never rewrite stored jobs. Editing them moves future results of every job that relies on them.
- Config validation rejects a `channel` in `delivery` or in an `agents`/`creators` `failureAlert` route that names no installed channel plugin (built-in aliases such as `gchat` are accepted). An unknown `cron.failureAlert.channel` only warns, so existing configs keep loading. `openclaw doctor` also lists any default destination whose channel plugin is not active.
- `agents` keys that resolve to the same agent id, such as `ops` and `OPS`, are rejected.
- Primary precedence: the job's own routing fields, then `creators.<profileId>.delivery`, then `agents.<agentId>.delivery`, then `delivery`, then the remembered session route. Failure routes follow the same order: the job's own `failureAlert` route, then the creator route, then the agent route, then `cron.failureAlert`.

See [Automation delivery](/automation/cron-jobs/delivery#default-destinations).

### `cron.failureAlert`

```json5
{
  cron: {
    failureAlert: {
      enabled: false,
      after: 2,
      cooldownMs: 3600000,
      includeSkipped: false,
      mode: "announce",
      channel: "last",
      to: "channel:C1234567890",
      accountId: "main",
    },
  },
}
```

`cron.failureAlert` owns the global alert policy and its default destination. Jobs
with an existing failure route are covered by default from the first
execution failure, with a 1-hour cooldown; a `cron.failureAlert` object explicitly
activates/tunes the policy even when no route existed. The retired
`cron.failureDestination` block is merged into it by
[`openclaw doctor --fix`](/cli/doctor).

- `enabled`：显式启用或禁用全局策略。 `false` 禁用继承的通知，除非作业有自己的 `failureAlert` 对象； `true` 显式全局启用。省略它会保留路由支持的默认值。
- `after`: consecutive failures before an alert fires (positive integer, min: `1`; default: `1`).
- `cooldownMs`：同一任务重复告警之间的最小毫秒数（非负整数；默认值：`3600000`）。
- `includeSkipped`：将连续跳过的运行计入告警阈值（默认：`false`）。跳过的运行会单独跟踪，不会影响执行错误退避。
- `mode`：投递模式——`"announce"` 通过频道消息发送；`"webhook"` 将请求发送到 `to` 中的目标。目标数据足够时，默认为 `"announce"`。
- `channel`：播报投递的频道覆盖值。`"last"` 会复用最后一个已知的投递频道。
- `to`：显式的播报目标或 webhook URL。使用 webhook 模式时必需。
- `accountId`：可选帐户或通道 ID，用于确定警报传送范围。
- Route precedence is per-job `failureAlert` route fields, then per-job `delivery.failureDestination` layered over these global destination fields (or the creator's `cron.creators.<profileId>.failureAlert` route, else the owning agent's `cron.agents.<agentId>.failureAlert` route, when set), then the primary announce target, including a configured default destination.
- Per-job `failureAlert: false` disables execution and required-delivery failure alerts for that job. Any per-job `failureAlert` object explicitly enables and tunes that job.
- `delivery.bestEffort: true` 抑制 inherited/default 执行警报；明确的每个作业 `failureAlert` 仍然具有权威性。
- 必需的完成传递失败（`status: "ok"`、`completionStatus: "failed"`）不会增加执行退避，并且可能仅通过已解决的备用故障目标（而不是失败的主路由）立即通知。
- `delivery.failureDestination` 仅支持 `sessionTarget="isolated"` 的任务，除非该任务的主要 `delivery.mode` 为 `"webhook"`。

请参阅 [Automations](/automation/cron-jobs)。 Cron 记录隔离的自动化运行历史记录。

## <a id="media-model-template-variables"></a> 媒体模型模板变量

在 `tools.media.models[].args` 中展开的模板占位符：

| 变量                    | 描述                                       |
| --------------------------- | ------------------------------------------------- |
| `{{Body}}`                  | 完整的入站消息正文                         |
| `{{RawBody}}`               | 原始主体（无 history/sender 包装纸）             |
| `{{BodyStripped}}`          | 去除群组提及后的正文                 |
| `{{From}}`                  | 发送者标识符                                 |
| `{{To}}`                    | 目标标识符                            |
| `{{MessageSid}}`            | 频道消息ID                                |
| `{{SessionId}}`             | 当前会话 UUID                              |
| `{{IsNewSession}}`          | 创建新会话时为 `"true"`                 |
| `{{AttachmentUrl}}`         | 当前附件 URL 或提供商引用      |
| `{{AttachmentPath}}`        | 当前附件的本地路径                     |
| `{{AttachmentContentType}}` | 当前附件的 MIME 内容类型              |
| `{{AttachmentDir}}`         | 包含 `AttachmentPath` 的目录             |
| `{{AttachmentIndex}}`       | 从零开始的源事实索引                      |
| `{{Transcript}}`            | 音频转录文本                                  |
| `{{Prompt}}`                | CLI 条目的已解析媒体提示词             |
| `{{MaxChars}}`              | CLI 条目的已解析最大输出字符数         |
| `{{ChatType}}`              | `"direct"` 或 `"group"`                           |
| `{{GroupSubject}}`          | 群组主题（尽力获取）                       |
| `{{GroupMembers}}`          | 群组成员预览（尽力获取）               |
| `{{SenderName}}`            | 发送者显示名称（尽力获取）                 |
| `{{SenderE164}}`            | 发送者电话号码（尽力获取）                 |
| `{{Provider}}`              | 提供商提示（whatsapp、telegram、discord 等） |

旧版的 `{{MediaPath}}`、`{{MediaUrl}}`、`{{MediaType}}` 和 `{{MediaDir}}` 名称在插件 SDK 兼容期内仍然可用，但已弃用。新配置应使用 `Attachment*` 变量。

---
