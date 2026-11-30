---
doc-schema-version: 1
summary: "公告、Webhook 和无传递模式、故障警报和输出语言"
read_when:
  - "将自动化输出路由到通道或 Webhook"
  - "调整失败通知、阈值和冷却时间"
  - "修复以错误语言回复的自动化"
title: "自动化交付"
sidebarTitle: "送货"
---

完成的运行发送其输出的位置、运行或交付失败时会发生什么，以及如何固定回复语言。 [Automations](/automation/cron-jobs) 指南的一部分。

## <a id="delivery-and-output"></a> 交付与输出

| 模式       | 会发生什么                                                       |
| ---------- | ------------------------------------------------------------------ |
| `announce` | 发送结果，然后在目标记录确认的交货 |
| `webhook`  | 将完成事件载荷 POST 到一个 URL                               |
| `none`     | 没有自动对话结果或通知                   |

没有非空摘要的成功主 Webhook 运行会故意跳过 POST 并记录 `deliverySuppressionReason: "empty"`，以匹配公告交付的可选输出合同。即使没有摘要，执行错误仍然会发送错误事件。

When a Gateway restart interrupts a running script before webhook delivery, OpenClaw sends the usual `finished` / `error` POST by default. Its error says that the Gateway restarted during the run and the script was not rerun. The run remains failed; the script is not replayed. This terminal notice has a five-second delivery budget during shutdown and uses the existing webhook destination and outbound policy. Operator cancellation does not send this notice, and a webhook already in progress is not resent. A hard process kill or an unavailable receiver can still prevent delivery; restart recovery does not retry the notice.

主 Webhooks 在 HTTP 2xx 确认后记录传送。一条HTTP拒收记录**未交付**。如果请求可能已到达接收方，但其响应丢失或超时，则传送保持 **Unknown**；传输不会重试该不明确的发送。要求的交付也会导致完成情况未知，而尽力交付可以在不要求交付的情况下成功完成。

When `gateway.publicOrigin` is configured and the Control UI is enabled, chat
notifications include an `Inspect` link into the Control UI. Command and script
completion announcements open the automation run; isolated agent announcements
open the run's session. Telegram and Discord show a compact **Inspect run**
link instead of the full URL; other channels retain the plain `Inspect: <URL>`
footer.

With `announce`, the chat that receives the result owns it. The result is added to the conversation after the channel confirms delivery, using the content actually sent after channel transforms and hooks. OpenClaw writes one assistant message into that chat's transcript so the next reply can use it as context. The result records its job and run; retries do not duplicate it, and it can commit while a turn is running. Transcript writes remain ordered, and the running turn keeps ownership of its reply. Destination creation and remembered-route updates happen only after confirmed delivery; newly created destinations inherit the source session's required sandbox policy.

新提交的可见结果会刷新目标的空闲新鲜度，因此空闲窗口内的回复会保留预定的问题。重播相同的结果、静默运行以及失败或不确定的交付不会刷新它。重复出现的可见结果可以使目标保持新鲜感；每日重置仍使用会话开始时间。

- 发送到创建的聊天将结果写入那里。
- 传送到不同的聊天或主题只会将结果 **写入目标**，而不写入创建聊天。
- 如果没有外部路由，例如 WebChat- 创建的作业，则创建会话会收到结果。
- 通过 CLI 或更早版本创建的作业在传递到聊天时也会获得目标转录，即使没有创建对话。
- `none`和`webhook`不写入对话结果。

If the destination chat belongs to a different agent, the result is sent but not added to either agent’s conversation.
Channel-native payloads without a text projection are sent without a conversation entry and record a warning. Without an external route, they are **Not delivered**.

Execution context is separate: `isolated` starts without conversation history, `current` reads bounded creating-conversation context in a child run of that conversation, and `session:<key>` uses a persistent execution session. The private run transcript and tool history are not copied into the destination.
When a persistent execution session is already the destination conversation, its final assistant message is the result; OpenClaw does not append a second copy.
For an announcement without an external route, committing that result also satisfies required delivery for the persistent-session run.

Editing explicit delivery coordinates moves future results to that chat or topic. The captured creating-conversation binding remains immutable once recorded (an older job that names its conversation only by key records it when [bound](/cli/cron#binding-older-jobs-to-their-conversation)); changing the public `sessionKey` does not redirect implicit delivery. For an explicit external destination, starting a new session or resetting the destination chat does not stop delivery: the result goes into that chat's current session. Implicit creator-bound delivery names the creating conversation by its key: editing a message, switching a branch, starting a new session with `/new`, or a daily or idle reset keeps delivering into that conversation's current transcript. If the creating conversation was deleted, delivery fails visibly: the run records a not-delivered status with the reason, the Gateway logs a warning, and a configured failure-alert destination is notified; recreate the job or configure an explicit external destination. Command and script announcements keep an already resolved route without a source-generation check, matching their existing behavior. Cancellation does not interrupt the destination's active turn. A verified matching `message` tool send suppresses automatic resend, not the conversation result.

在没有外部路由的情况下，对话提交本身完成传递。 WebChat 立即收到提交的结果，并在重新连接后从 `chat.history` 返回相同的消息。失败或不确定的外部发送不会添加对话结果。不确定的发送会记录警告并且不会盲目重播。如果通道确认传送但对话写入失败，则传送仍然成功，并且运行会记录一条警告，表明结果未添加到对话中。

对话结果和通知共享静默回复处理。抑制标题会保留附加媒体，并且内部控制令牌不会出现在历史记录中。 `none` 禁用自动结果和通知；主要 `webhook` 交付仍然是仅外部模式。

请勿设置`delivery.channel: "webchat"`：内部对话坐标不是通道传递目标。保留外部路由未设置以传递到创建的 WebChat 会话。

<Warning>
  每个出站自动化 Webhook 都使用严格的 SSRF 防护。对于主传递、完成和失败目标以及失败警报 Webhook，默认情况下会拒绝环回、private/internal、链接本地和其他特殊用途目标。

仅允许通过精确的主机名或 IP 豁免来指定你信任的接收方：

```json5
{
  cron: {
    webhookSsrfPolicy: {
      allowedHostnames: ["127.0.0.1"],
    },
  },
}
```

仅当每个配置的自动化 Webhook 都可以访问受信任的专用网络服务时，才在 `webhookSsrfPolicy` 下使用 `dangerouslyAllowPrivateNetwork: true`。不制定政策会保持严格的行为。
</Warning>

使用`--announce --channel telegram --to "-1001234567890"`进行渠道投放。对于Telegram论坛主题，使用`-1001234567890:topic:123`； OpenClaw 还接受 Telegram- 拥有的 `-1001234567890:123` 简写。直接 RPC/config 调用者可以将 `delivery.threadId` 作为字符串或数字传递。 Slack/Discord/Mattermost 目标使用显式前缀（`channel:<id>`、`user:<id>`）。 Matrix 房间ID区分大小写；使用 Matrix 中的确切房间 ID 或 `room:!room:server` 表格。

When an announcement omits `delivery.accountId`, OpenClaw uses the remembered session account, then the agent's channel binding, then the channel's configured default account. Set an explicit account to override this selection.

In the Automations editor, choose **Its own session** under **Runs in** to start with fresh history. When no delivery destination is configured, choose a chat under **Report to** to send the result there. To continue the chat with its history, choose it under **Runs in**. The editor saves the conversation key, so renaming the chat keeps the job linked.

In the Automations editor, choose **To a chat** under **Send results** and enter the **Recipient**. If the menu offers **The owner’s direct messages**, choose it to send to the owner. To redirect that automation to another chat, choose **A chat or person** under **Advanced → Results → Send to**, then enter the **Recipient**. Choose a channel and an **Account ID** under **Advanced** to see suggested recipients for that account. Selecting a target preserves your chosen account and does not infer a topic. Changing the agent, delivery mode, channel, account, or recipient clears the previous topic when you save. These configured suggestions apply only to the primary announce destination; failure-alert routing remains separate. You can still enter a target that is not in the suggestions.

在具有多个配置通道的主机上，使用 `automations add|create` 创建或使用 `automations edit` 更改的隔离通告作业必须设置 `--channel <channel-plugin-id>`，除非提供商前缀 `--to` 或保留的会话路由选择通道。仅当未解决的回退交付可接受时才使用 `--best-effort-deliver`；它不选择通道，并且交付失败不会导致作业失败。

仅当没有有效负载到达接收者时，通道公告才会重试瞬时故障。成功的重试会记录传送，而不会保留先前尝试的错误，包括尽力传送。公告重试循环不会重播部分或不明确的发送。

当 announce 交付使用 `channel: "last"` 或省略 `channel` 时，诸如 `telegram:123` 这样的提供方前缀目标可以在调度程序回退到会话历史或单个已配置频道之前选择频道。只有已加载插件所公布的前缀才是提供方选择器。如果 `delivery.channel` 已明确指定，则目标前缀必须指向同一提供方；`channel: "whatsapp"` 搭配 `to: "telegram:123"` 会被拒绝，而不会让 WhatsApp 将 Telegram ID 解释为电话号码。目标类型和服务前缀（`channel:<id>`、`user:<id>`、`imessage:<handle>`、`sms:<number>`）仍然是由频道负责的目标语法，而不是提供方选择器。

对于孤立的作业，聊天传递是共享的：如果聊天路由可用，则座席甚至可以使用 `message` 工具，甚至可以使用 `--no-deliver`。如果代理发送到 configured/current 目标，OpenClaw 会跳过回退公告。否则，`announce`、`webhook` 和 `none` 仅控制跑步者在智能体转弯后对最终回复执行的操作。

For Claude CLI runs, text-only announcements on channels that prefer the final
answer use that final message, not earlier progress narration. Silence and
structured-media delivery keep their existing rules.

A send to the delivery target does not end the job's turn unless it sets `final: true`, so steps after the send, such as updating a state file, still run.

Scheduled `message` actions use the Gateway that owns the live run. Keep the
job's account, channel, target, and configured delivery route, but do not supply
per-call `gatewayUrl` or `gatewayToken` fields. Ordinary and standalone message
calls can still use those fields. To recover an existing trusted job whose
prompt or template supplies them, edit only that prompt or template to remove
the two fields, then run the same job again. A Gateway action reports
`Scheduled message actions require the active bound Gateway. Remove per-call
gatewayUrl and gatewayToken fields and retry.` until those fields are removed;
without a scheduler-host binding it reports `Scheduled message actions require
an active bound Gateway.` Run the job on its owning Gateway instead of copying
connection fields into the prompt. The next send then uses the live binding,
including current cancellation and tool-policy withdrawal.

When an agent creates an isolated reminder from an active chat, OpenClaw stores the preserved live delivery target for the fallback announce route. If it must recover a saved route, it reads the selected agent’s session store—even when the session key is the unqualified `global` alias. Explicit delivery targets still take precedence. When a [default destination](#default-destinations) applies to the job's creator or agent, no chat route is stored and the default is used instead. Internal session keys may be lowercase; provider delivery targets are not reconstructed from those keys when current chat context is available.

隐式 announce 交付会使用已配置的频道允许列表来验证并重定向过时目标。DM 配对存储中的批准不是回退自动化接收者；当计划作业应主动发送到某个 DM 时，请设置 `delivery.to` 或配置频道的 `allowFrom` 条目。

### Default destinations

Set `cron.delivery` to send every announce job that names no route of its own to one place, `cron.agents.<agentId>.delivery` to give one agent's jobs their own place, and `cron.creators.<profileId>.delivery` to give the jobs one person created their own place. For example, to send results to topic 1 of a Telegram forum unless a job says otherwise:

```json5
{
  cron: {
    delivery: { channel: "telegram", to: "-100123456789", threadId: 1 },
    failureAlert: { channel: "telegram", to: "-100123456789:topic:1" },
  },
}
```

The job owner is its `agentId`, else the agent in its session key, else the default agent. The job creator is the Gateway profile recorded when the job was created: the operator profile that created it, or the human profile that asked an agent to create it. Jobs created before creator recording, and jobs whose creator is channel-only, unknown, an agent with no delegating human, or the system, have no creator default. Primary results resolve in this order:

| Job delivery                                                                                    | Destination                                                                          |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Names a route: `channel` other than `last`, `to`, `threadId`, `accountId`, or `target: "owner"` | The job's own route (defaults ignored)                                               |
| `announce` (or omitted) with no route, creator has `cron.creators.<profileId>.delivery`         | The creator default                                                                  |
| `announce` (or omitted) with no route, owner agent has `cron.agents.<agentId>.delivery`         | The agent default                                                                    |
| `announce` (or omitted) with no route, only `cron.delivery` set                                 | The Gateway default                                                                  |
| `announce` (or omitted) with no route, no default configured                                    | Unchanged: creating conversation, remembered route, or the single configured channel |
| `none` or `webhook`                                                                             | Unchanged: defaults never add a chat destination                                     |

- The most specific default wins whole. A creator default replaces the agent and Gateway defaults, and an agent default replaces the Gateway default, instead of merging fields, because a recipient, thread, and account belong to the channel that supplied them.
- A default replaces the creating-conversation route for route-less announce jobs in every session target, including `current` and `main`. Results then land in the default destination, not the creating chat. To keep a job in a particular chat, set its `channel` and `to`.
- Why the creator outranks the agent: the person who set a job up chose where their results go, and that choice should follow them across whichever agent they used. An agent is a shared runtime that can serve several people, so its default is broader.
- An agent creating a job from a chat does not pin that chat as the job's route when a default applies to the requesting person or the job's agent; the job stays route-less and follows the configured default.
- `none` stays silent. A default does not give a `none` job a `message`-tool destination either.
- Defaults resolve at run time. Stored jobs are never rewritten, so changing or removing a default moves future results of every job that relies on it. Jobs that already store an explicit route, including routes pinned at creation by earlier releases, keep it.
- A default's `channel` must name an installed channel plugin; config validation rejects an unknown one, and `openclaw doctor` lists defaults whose channel plugin is not active. `cron.agents` keys that differ only by case are rejected.

Failure alerts have the same layers. `cron.creators.<profileId>.failureAlert` and `cron.agents.<agentId>.failureAlert` set the route fields (`mode`, `channel`, `to`, `threadId`, `accountId`) for that person's or agent's jobs; the creator route wins, and either replaces the `cron.failureAlert` route fields whole. Threshold, cooldown, skipped-run counting, and `enabled` stay Gateway-wide in `cron.failureAlert`. Failure routes also accept an optional `threadId`. For Telegram topics, use `to: "-100123456789", threadId: 1`; the existing `to: "-100123456789:topic:1"` form still works. No migration is required. Without these optional defaults, existing delivery and creating-conversation fallback behavior is unchanged. When no failure route is configured, alerts fall back to the job's primary announce destination, which includes a configured default destination. A `none` job still gets failure alerts through a configured failure route, as before.

### Owner delivery and direct messages

Set `delivery.target: "owner"` (`--delivery-target owner`) when a job should
resolve a positively identified owner DM at delivery time. This does not follow
the last group conversation or guess a recipient when owner identity is
ambiguous. `delivery.directPolicy: "block"` (`--direct-policy block`) blocks
direct/DM delivery for that job; the default is `allow`.

A missing owner route does not skip execution. The job still runs, and ordinary
delivery settlement records the unavailable destination without falling back to
the last conversation. An explicit DM block remains intentional non-delivery.

```bash
openclaw automations edit <job-id> \
  --announce --channel telegram --delivery-target owner
```

These policies support agent-turn jobs in any supported session, including `main`, and
non-main command or script jobs with chat delivery. Owner targeting cannot
be combined with `--to`, `--thread-id`, or `--webhook`. Setting it on an existing
job clears the previous explicit recipient and thread. Selecting a new explicit
recipient replaces owner targeting. Use `--clear-delivery-target` or
`--clear-direct-policy` to remove the stored policy.

Use `payload.includeReasoning: true` (`--include-reasoning`) on an agent-turn
job only when reasoning returned by the agent should accompany a meaningful result.
Reasoning alone does not create a notification; omitting this setting keeps ordinary
final-output delivery.

### <a id="failure-notifications"></a> 失败通知

Failure-alert webhooks stay **Unknown** when the request may have reached the
receiver but its response is lost. An explicit HTTP rejection or a failure proven
to precede sending records **Not delivered** and allows the in-app fallback
notification, including when Gateway work admission refuses an alert before its
transport starts. An unknown outcome does not trigger that fallback.
When an alert on an owner-targeted route or a route with `directPolicy: "block"` is
recorded as Not delivered, its fallback turn stays in-session: it is not delivered
automatically and has no current external conversation for implicit sends.

即使模型支持的运行的最终答复表明请求的任务被阻止或无法完成，模型支持的运行也可以成功完成。调度程序不会从辅助语句中推断执行失败。这样的回复遵循正常传递：`announce` 发送它，`none` 保持沉默，`NO_REPLY` 抑制纯文本公告，而不会导致运行失败。阻止程序报告本身不会增加执行失败次数、触发错误回退或请求失败警报或所有者对话修复。运行时错误，例如提供程序失败和执行超时，仍然使用下面的失败策略。

Execution failures use one scheduler-owned threshold and cooldown policy. A job with an existing failure route is covered by default from its first failure, with a 1-hour cooldown between different failures. The same unresolved failure is raised again at most once a day, so a failed fix is noticed on the next run of a daily or weekly job. The route can be a resolved failure destination or the job's primary announce target. A job created from a conversation always has that conversation to notify. Other jobs with no such route stay quiet unless a per-job or global `failureAlert` object explicitly activates the policy.

A timed one-shot job that ends after a permanent failure or exhausted retries notifies on that final failure without waiting for the consecutive-failure threshold or the cooldown. A watcher-fired `on-exit` job ends on any execution error, including a transient one: retrying would rerun the watched command. Eligible owned jobs receive a repair request in their owner conversation; other jobs use the enabled failure-alert route. Operator cancellations and runs retired by a Gateway restart send no repair or alert. Removing a job also stops its pending or running repair notice. Editing the job does not stop the notice.

同一原因的重复故障形成一个事件，并且不会发送重复警报，即使在冷却时间到期或网关重新启动后也是如此。发生变化的原因或目标可以在冷却后发送新的警报。成功运行会清除事件及其冷却时间，而不会发送通知，因此下一次失败可以再次发出警报；这种复苏在自动化历史上依然清晰可见。跳过运行和未知的交付结果并不能建立恢复。成功的安静触发检查可以恢复触发故障，但无法确定先前失败的有效负载已恢复。

启动恢复可协调保存的运行结果中的事件，而无需发送历史通知。即使作业状态更新被中断，保存的成功运行也会清除旧事件，因此以后的重复事件可以再次发出警报。

失败通知路由按以下顺序解决：

1. 作业的 `failureAlert` 对象中的 Route 字段。
2. `job.delivery.failureDestination`, layered over the destination fields in global `cron.failureAlert` (`mode`, `channel`, `to`, `threadId`, `accountId`), or over the creator's `cron.creators.<profileId>.failureAlert` route, else the owning agent's `cron.agents.<agentId>.failureAlert` route, when one exists. A `cron.failureDestination` block is not read directly; `openclaw doctor --fix` merges it into the global object.
3. The job's primary announce target, including a configured [default destination](#default-destinations).
   When this tier applies, failure alerts keep the primary target's owner targeting and `directPolicy`.

- `job.failureAlert: false` disables execution and required-delivery failure alerts for that job.
- Global `cron.failureAlert.enabled: false` 禁用继承的通知。每个作业的 `failureAlert` 对象显式地重新启用该作业； `enabled: true` 显式启用全局策略。
- 每个作业 `failureAlert` 对象或任何全局 `cron.failureAlert` 对象都会激活并调整策略，即使作业没有现有路由也是如此。
- `delivery.bestEffort: true` 抑制 inherited/default 执行失败警报。明确的每个作业 `failureAlert` 仍然具有权威性。
- `delivery.failureDestination` 仅在 `sessionTarget="isolated"` 作业上受支持，除非主要传送模式为 `webhook`。
- 即使 `failureAlert.includeSkipped` 未设置或为 false， 本地提供商预检跳过也会使用正常的故障警报阈值、事件重复数据删除和冷却时间。启动提供程序或在自动化历史记录中检查其端点；重复作业保持启用状态，并在稍后的预检成功后恢复。当跳过的一次性没有剩余计划运行，或者作业暂停时，恢复提供程序并使用 **Run Now** 或重新计划自动化。失败警报将这些情况与其他计划运行的作业区分开来。这些跳过不请求所有者对话修复。明确的警报选择退出和尽力而为政策仍然适用。
- `failureAlert.includeSkipped: true` 将作业或全局自动化警报策略选择到其他重复跳过运行警报中。跳过的运行保留一个单独的连续跳过计数器，因此它们不会影响执行错误退避。
- `openclaw automations edit` 提供按作业设置提醒的选项：`--failure-alert`/`--no-failure-alert`、`--failure-alert-after <n>`、`--failure-alert-channel`、`--failure-alert-to`、`--failure-alert-cooldown`、`--failure-alert-include-skipped`/`--failure-alert-exclude-skipped`、`--failure-alert-mode` 以及 `--failure-alert-account-id`。

In the Control UI, custom failure alerts show stored threshold, cooldown, and mode overrides. An omitted channel displays the neutral `last` choice without storing it. Leave the threshold or cooldown blank, or choose **Default** for alert mode, to use the Gateway's normal global and routing defaults. Cooldowns accept decimal seconds with millisecond precision, including `0` for no cooldown; for example, `1.001` seconds preserves `1001` milliseconds. Editing other job fields or cloning a job preserves its alert policy, including its explicit thread/topic and skipped-run settings. Changing the destination clears a carried topic unless the same change supplies a replacement, matching normal delivery.

所需的完成传递失败与执行失败不同：运行可以记录 `status: "ok"` 和 `completionStatus: "failed"`。它不会增加执行失败次数或退避。传送失败警报可以通过已解决的备用故障目标进行通知，而无需等待 `failureAlert.after`。多次配送失败也构成一次事件。更改失败的警报，包括执行警报后的第一次交付失败，遵循共享的 job/global `failureAlert.cooldownMs`（默认 1 小时）；被抑制的警报仍然会在运行历史记录中留下传送失败。跳过运行和安静的触发检查不会清除交付事件或其冷却时间；成功完成即可。调度程序绝不会重试已经失败的主路由以获取警报。

聊天失败通知包括代理配置的用户时区中的运行开始时间。当配置 `gateway.publicOrigin` 并启用 Control UI 时，它们还包括到自动化运行的 `Inspect` 链接。 Webhook 消息文本保持稳定；集成可以从结构化 `runAtMs` 字段读取同一时刻并构建自己的链接。聊天通知显示已知命令和脚本故障的标准化故障原因或列入白名单的生产者事实。任意命令、路径、提供者主体、秘密、交付错误、跳过原因、诊断和 stack/error 文本保留在自动化历史记录中。故障 Webhook 保留用于诊断集成的结构化原始错误。

Billing and upstream-service failure notifications also explain the next step:
resolve billing with the provider account owner, retry after a service failure,
or choose another provider for the automation.

#### <a id="owner-conversation-repair"></a> 业主对话修复

Repair is on by default for owned automations with inherited failure destinations: every failure notice for such a job goes to the conversation that created it instead of to chat, and the agent there is the user's notice. If that turn cannot start, or fails before it replies (for example, the conversation's models are out of quota too), the normal alert is sent instead. A job with `failureAlert: false` gets neither.

An explicitly selected job-level failure destination bypasses repair: setting `channel`, `to`, or `accountId` in `job.failureAlert` or `job.delivery.failureDestination` sends the alert directly to the resolved failure route, even when the job has an owner conversation. No separate repair opt-out key is needed. Destinations inherited from the primary announce route or global `cron.failureAlert` keep repair-first behavior. Overrides that only tune `after`, `cooldownMs`, or `includeSkipped`, or only select `mode`, do not bypass repair. Explicit destinations still honor alert opt-outs, thresholds, cooldowns, quick-retry holds, and incident deduplication. Terminal one-shot failures still bypass the threshold as described above.

When an eligible job created from a conversation (it has an owner session) fails and the inherited alert would go to chat (`announce` mode), OpenClaw sends a repair request to that owner conversation instead of the alert. The request names the job and includes its schedule, name, payload, and last error; the name, payload, and error are marked as untrusted data. Command jobs and on-exit or stream schedules are operator-only and alert as before.

The conversation handles the request as a system turn: it runs in that conversation's session, with its transcript, workspace, and tool policy, and the reply goes to the conversation's own route, including its thread or topic. Heartbeat settings do not apply. For recurring jobs, a transient outage gets no reply, a problem it can fix in the workspace (for example the helper script or instructions file the job follows) gets fixed with a one-line note, and otherwise it tells you in plain words what is broken and what it needs. For a terminal one-shot failure, the agent does the still-needed work or schedules a corrected automation, stays silent if the work is no longer needed, or asks you for what is missing. The repair turn acts for the job's requester, the same person or operator the job's own runs act for. When that requester is still an owner, the turn keeps owner-only tools such as automation control, so it can read the job's runs and update the job it repairs; OpenClaw rechecks owner status before each owner-only action. When the requester is not an owner, or no longer is, the turn can only read the automations that conversation can see. A job that records no requester uses the conversation owner's current access. Scheduler notices about a job, such as the auto-disable notice, follow the same rule.

The scheduler's repair instructions stay in the model transcript, not the chat feed. Chat shows only the agent's repair note or request for help; pending inputs, live updates, and reloaded history omit the internal request.
When the scheduler's brief permits `NO_REPLY`, a silent repair is accepted without
an empty-reply error in WebChat. Public provenance labels do not grant that permission.

Repair requests follow the same deduplication as alerts: a new failure cause is sent after the 1-hour cooldown, and the same unresolved failure is sent again at most once a day, so a fix that did not work comes back to the conversation on the next daily or weekly run. Command jobs, on-exit and stream schedules, and jobs without an owner conversation get the alert instead. If the repair request cannot start, or its turn fails without replying, the normal failure alert is sent. Recurring jobs keep running while the repair turn works. A successful run clears the incident silently.

当提供商网络故障、请求超时、过载、速率限制或服务器错误导致其快速调度程序重新运行（30 秒、1 分钟、然后 5 分钟，或者作业的下一个计划运行（如果先出现）时，警报和修复请求会等待。无论计划如何，保留最多涵盖这三次重新运行，并且当作业没有下一次运行时（禁用作业、完成一次或没有未来槽位的计划），永远不会应用。如果这些重新运行也失败，则正常警报或修复将伴随完整的失败计数；如果成功，则不会发送任何内容。作业本身导致的故障不会被保留：其自身的执行超时、脚本故障和命令作业超时通常指向作业，因此它们会在正常阈值下发出警报或修复。

在执行开始之前重新加载插件后，脚本设置会刷新已停用的工具。如果恢复失败，警报会解释工具无法刷新并且脚本未运行，然后指向自动化历史记录和插件状态。无法运行的监视器没有关于它所监视的系统的新证据。

提供程序拒绝不受支持的模型会在作业状态和运行历史记录中记录 `model_not_found`。故障通知指向 `openclaw doctor --fix`（用于提供商声明的停用）或 changing/removing（自动化模型覆盖）。已知已退役的自动化模型路由在另一个推理请求之前失败。当代理的模型策略允许时，Doctor 会用提供者声明的后继者替换覆盖。如果没有声明的后继者，它将清除覆盖，以便作业继承代理默认值。如果不允许固定覆盖的后继者，Doctor 会保留引用并报告所需的策略更改。仅缺少帐户目录条目或发现中断并不授权迁移。

When a run is refused because its automation has no recorded inference account, direct chat failure alerts name the cause and repair without naming the stored account. Owner-conversation repair requests still include the last error so the agent can identify and repair the account selection; generated repair replies are not covered by the direct-alert redaction. Automation history keeps the full refusal; webhook failure routes receive the raw last error as before.

A failed run never turns a job off. A recurring job keeps its schedule, waits out its error backoff, and records the last error; a successful run resets the failure streak. A one-shot job ends after its final attempt. Only repeated schedule-computation failures auto-disable a job: after 3 errors it records `state.autoDisabled.reason` as `schedule-errors`, which `openclaw doctor` reports, and its owning agent receives a notice. Jobs disabled by earlier releases can still carry `consecutive-failures`. Raw errors stay in automation history. After fixing the cause, run `openclaw automations enable <jobId>`; enabling clears the recorded reason and failure streaks. Because disabled jobs are hidden by the default list, use `openclaw automations list --all` to inspect them.

A job linked to the exact conversation that created it pauses when that conversation is gone. If the conversation was removed or archived, or its bound worktree no longer exists, the next occurrence runs nothing: no trigger script, payload, or session turn. The job is disabled, and its owning agent receives one notice that names the conversation and the `openclaw automations enable <jobId>` command. A failure-alert route that includes skipped runs does not send a second notification. The pause is not an auto-disable, so it records no `state.autoDisabled` reason; the skip reason stays in automation history. Re-enabling does not detach the job, so the next occurrence pauses again while the conversation is still gone. Resetting the conversation with `/new` does not pause the job, and command jobs never pause. Jobs without an exact conversation link are unaffected. Automatic [session maintenance](/gateway/config-agents/sessions) does not archive a conversation while an enabled job it created depends on it, so only an explicit archive or removal pauses the job.

`openclaw doctor` lists linked jobs before they change: jobs that will pause at their next run because the creating conversation was removed or archived or lost its worktree, jobs whose creator is no longer an owner and will lose owner-only tools, jobs linked only by conversation key, jobs on a CLI backend whose owner-only tools will match embedded runs, and jobs whose creating conversation has no stored chat type and therefore gets no conversation memory. The review only reads stored jobs and sessions; it changes nothing, including with `--fix`.

### <a id="output-language"></a> 输出语言

自动化作业不会根据频道、区域设置或之前的消息推断回复语言。请将语言规则放入计划消息或模板中：

```bash
openclaw automations edit <jobId> \
  --message "Summarize the updates. Respond in Chinese; keep URLs, code, and product names unchanged."
```

对于模板文件，请将语言说明保留在渲染后的提示中，并在作业运行前验证诸如 `{{language}}` 之类的占位符是否已填充。如果输出混杂多种语言，请明确说明规则，例如："叙述性文本使用中文，技术术语保留英文。"
