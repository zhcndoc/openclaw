---
doc-schema-version: 1
summary: "CLI 示例、作业管理命令、运行历史记录和 cron 配置密钥"
read_when:
  - "列出、编辑、运行或删除存储的作业"
  - "读取运行历史记录和完成状态"
  - "在网关上设置 cron 配置键"
title: "管理自动化"
sidebarTitle: "管理职位"
---

存储作业的日常操作：复制就绪的 CLI 示例、管理命令、运行历史语义和 `cron.*` 配置密钥。 [Automations](/automation/cron-jobs) 指南的一部分。

In the Control UI, **Start now** starts an automation immediately. Open **Activity history** to review its activity. **Delete** removes the automation and stops future activity; the confirmation explains that this can’t be undone. An automation’s owner needs automation access to edit it. Admins can also edit it.

Before upgrading, run `openclaw cron list --all --json` and note the `id` of
each job whose human owner has left. On releases that show `ownerProfileId`,
use `openclaw users list` to look up the profile. After upgrading, run
`openclaw doctor --fix` to save the recorded creator profile on older jobs that
lack an explicit owner. Doctor backs up the store and preserves existing
transfers and tool restrictions.

A deleted owner stops the next scheduled run or watcher launch. An administrator
can open the affected job on **Automations**, select an existing **Owner**, and
save. Transfer pauses the job. Review its permissions and reauthorize its
inference account if required, then run `openclaw automations enable <jobId>`.
To verify the repair when it is safe to run the job, use
`openclaw automations run <jobId> --wait` with the same ID.

When an agent or Template creates an automation in chat, the card appears as soon as the save is confirmed, even if the assistant is still working. Plans and failed attempts do not show a card. A saved automation says **Created** until its settings load, then shows the link and current on/off switch. You can pause or resume a saved automation from the conversation if you have permission to edit it. If the automation is removed or you lose access to it, the card keeps its name but no longer offers any actions.

Deleting a conversation does not remove its linked automations. Command automations can continue running after their creating conversation is deleted. The conversation's deletion confirmation warns that automations may continue; disable or remove them separately to stop future runs.

Run links from automation messages and notifications open the exact recorded run, even when newer runs fill the first history page. Choose **Show all activity** to return to that automation's full history. Links with a reused session or start-time identity do not select an ambiguous run.

## <a id="cli-examples"></a> CLI 示例

<Tabs>
  <Tab id="one-shot-reminder" title="一键提醒">
    ```bash
    openclaw automations add \
      --name "Calendar check" \
      --at "20m" \
      --session main \
      --system-event "Check the calendar for upcoming events." \
      --wake now
    ```
  </Tab>
  <Tab id="recurring-isolated-job" title="重复的孤立工作">
    ```bash
    openclaw automations create "0 7 * * *" \
      "Summarize overnight updates." \
      --name "Morning brief" \
      --tz "America/Los_Angeles" \
      --session isolated \
      --announce \
      --channel slack \
      --to "channel:C1234567890"
    ```
  </Tab>
  <Tab id="model-and-thinking-override" title="模型和思维超越">
    ```bash
    openclaw automations add \
      --name "Deep analysis" \
      --cron "0 6 * * 1" \
      --tz "America/Los_Angeles" \
      --session isolated \
      --message "Weekly deep analysis of project progress." \
      --model "opus" \
      --thinking high \
      --announce
    ```
  </Tab>
  <Tab id="webhook-output" title="Webhook 输出">
    ```bash
    openclaw automations create "0 18 * * 1-5" \
      "Summarize today's deploys as JSON." \
      --name "Deploy digest" \
      --webhook "https://example.invalid/openclaw/cron"
    ```
  </Tab>
  <Tab id="command-output" title="命令输出">
    ```bash
    openclaw automations create "*/15 * * * *" \
      --name "Queue depth check" \
      --command "scripts/check-queue.sh" \
      --command-cwd "/srv/app" \
      --announce \
      --channel telegram \
      --to "-1001234567890"
    ```
  </Tab>
</Tabs>

## <a id="managing-jobs"></a> 管理作业

In the Automations editor, **Prompt preview** shows how the draft looks with Markdown formatting. New automations start active. Under **Advanced**, you can turn off **Turn on after creating** to save a paused draft, or turn off **Delete after it runs** to keep a one-time automation after it succeeds.

在 Control UI 中，当调度程序事件到达时，开放式自动化会刷新其下一次运行时间和条件活动。这些运行时更新保留未保存的设置和用于冲突检测的已保存定义，包括当选定的自动化位于当前列表页面或过滤器之外时。

Model choices load when you open an automation's settings or create an automation. You can edit the draft while choices load. Model-catalog errors appear in that editor without interrupting the automation list or run history.

### <a id="conversational-management"></a> 会话管理

Any turn admitted with `operator.admin` can ask the agent to list, inspect, update, run, or remove any existing automation on that Gateway, regardless of its creator or channel. That includes the owner on any Gateway client (Control UI, native app, CLI, or a local client of a `gateway.auth.mode: "none"` Gateway), an administrator, and a verified channel sender listed in `commands.ownerAllowFrom`, also when that sender is linked to a personal profile. An unlisted channel sender linked to a personal profile gets that profile's access. For example, ask it to disable a reminder created in Telegram. This matches the administrator's authority on the **Automations** page. Create command payloads through the operator CLI or Gateway API.

When `tools.gatewayPolicy.automations.scope` is `"caller"`, model turns keep ordinary caller scope even for administrators and configured channel owners. `allowCommandJobs: false` additionally blocks model changes to and runs of command jobs. Direct human administration remains available. See [Gateway tool policy](/gateway/config-tools/tool-policy#automation-scope-and-command-jobs).

Fresh administrator turns can also create ordinary automations through chat, including recurring agent turns in the current conversation with `timeoutSeconds: 0`. A turn with `operator.cron` or `operator.write` but no `operator.admin` creates and edits only its own automations. A subagent can create and edit its own automations when the turn that started it could. Creation keeps the caller's account/session ownership and captured tool restrictions. Remote administration does not grant local-host or provider-read authority, or permission to capture fresh configured-MCP execution authority. An incomplete tool capture still prevents inheriting an uncaptured tool surface.

The Gateway grants this authority once, when the turn is admitted. Each operation uses a one-use grant that expires after 60 seconds and remains bound to that exact active run. Channel owner membership is rechecked against the current global owner list when the capability is used and immediately before a mutation commits. Channel allowlists, wildcard entries, display names, account IDs, and session routes do not establish ownership. Turns without `operator.admin` receive no management grant. If access is denied or a grant expires, retry from a fresh owner or administrator turn, or use the **Automations** page.

当承认的所有者或管理员轮流使用 `sessions_yield` 等待其子代理时，已验证的请求者延续保留该任务的自动化管理。它为新的运行获得了新的资助；原始运行的补助金通常会过期。延续仍仅限于管理；它无法夺取新创建者的执行权。从全局所有者列表中删除通道发送者、取消、会话重置或存档、新的直接用户轮流以及网关重新启动都会使切换无效。普通的会话间消息和子结果不会授予管理访问权限。

每个管理员管理请求都会在网关的 `cron: admin management` 日志中记录其方法、运行、操作实例以及成功或失败，以及普通工具审核记录。管理权限不会转移创建者归属或替换作业的计划执行策略。

### <a id="cli-management"></a> CLI 管理

对于缺少创建者帐户元数据的旧版自动化，请运行 `openclaw doctor --fix`。仅当存储的创建者身份证明这一点时，Doctor 才会对帐户进行核对，并报告修复情况。然后，匹配的创建者会话可以更新代理提示，而无需提供新的工具帽。现有工具权限和创建者归属保持不变；无上限作业保留其遗留执行政策。显式权限编辑仍然需要匹配所有者权限。存储身份无法证明账户的作业需要经过身份验证的管理员恢复； Doctor 不会从传送设置或当前呼叫者推断所有权。

Automations created before owner attribution have no recorded owner. An
authenticated administrator or configured channel owner can edit them through
chat, including their prompt, model, and tool cap. Management keeps an
operator automation’s execution authority and attribution; it does not adopt
the administrator’s conversation as a new owner. Ordinary caller-scoped turns
cannot edit ownerless operator automations.

Operator-created automations that name an owner conversation run with operator
authority. That conversation can list, enable, disable, reschedule, run
or remove them; other conversations cannot see them. Enabling, disabling and
schedule or timing changes keep operator authority. Any other change
from the owner conversation, such as the name, prompt, tools, trigger, delivery,
failure alerts or session target, drops the job to that conversation's own authority. If its owner record has no account, those
changes need a Gateway owner or an operator, or a new automation. Only a Gateway
owner, an operator or the automation's own runs can write its scratch.

```bash
# List enabled jobs
openclaw automations list

# Include disabled jobs
openclaw automations list --all

# Get one stored job as JSON
openclaw automations get <jobId>

# Show one job, including resolved delivery route
openclaw automations show <jobId>

# Enable/disable without deleting
openclaw automations enable <jobId>
openclaw automations disable <jobId>

# Edit a job
openclaw automations edit <jobId> --message "Updated prompt" --model "opus"

# Force run a job now
openclaw automations run <jobId>

# Force run a job now and wait for its terminal status
openclaw automations run <jobId> --wait --wait-timeout 10m --poll-interval 2s

# Run only if due
openclaw automations run <jobId> --due

# View run history
openclaw automations runs <jobId> --limit 50

# View one exact run
openclaw automations runs <jobId> --run-id <runId>

# Delete a job
openclaw automations remove <jobId>

# Agent selection (multi-agent setups)
openclaw automations create "0 6 * * *" "Check ops queue" --name "Ops sweep" --session isolated --agent ops
openclaw automations edit <jobId> --clear-agent
```

Conversation automation views use the conversation's physical key and selected agent. With `session.scope: "global"`, jobs targeting `session:global` or that agent's main-session alias belong to its `global` conversation. An explicitly agent-qualified named target remains separate, and another agent's `global` conversation keeps its own jobs.

Archiving a session (Control UI, or `sessions.patch { key, archived: true, expectedSessionId }` using the durable ID from `sessions.list`) disables every enabled automation job bound to that session: its isolated `cron:<jobId>` session, a `session:<key>` target, or a delivery/wake `sessionKey` lane. Restoring the session requires the same observed identity and does not re-enable those jobs; use `openclaw automations enable <jobId>`. Sessions with an enabled bound job show a clock badge in the Control UI sidebar. An agent's main session, including `global`, cannot be archived.

Before archiving or deleting a session with an enabled bound job, the Control UI asks for confirmation. The dialog names linked jobs and offers **Archive anyway** or **Delete anyway**. For deletion, it warns that automations may keep running and should be disabled or removed separately. The warning appears even if you turned off delete confirmations. Archiving a nested session tree lists the jobs bound to any session in the tree. Sessions without a bound job archive and delete as before. The browser console records each warning as `[session-automation-confirm] <archive|delete> shown`, followed by `confirmed` or `cancelled`.

`openclaw automations run <jobId>` 在手动运行排队后返回。将 `--wait` 用于关闭挂钩、维护脚本或其他必须阻塞直到排队运行完成的自动化；它轮询返回的`runId`（默认超时`10m`，轮询间隔`2s`）并仅针对`completionStatus: "succeeded"`退出`0`。失败或未知的完成以及等待超时退出非零。

The agent `automations` tool's `run` action waits in the Gateway instead: it returns the finished run (status, error, delivery status, and summary) when the run ends within the call's `timeoutMs` (default 60 seconds, capped at 10 minutes). A longer run returns its `runId`; read it later with the `runs` action and that `runId`. Main-session jobs, and jobs that run in the calling session, return at once because they start only after the calling turn ends. With global session scope, this includes `session:global` and main-session aliases for the calling agent. Quiet jobs targeting another agent's global conversation retain the normal bounded wait.

立即运行交付衡量从接受手动请求时起的延迟。旧的待处理调度槽不会使其新输出变得陈旧；自动和 `--due` 运行会保留该检查的原始计划时间。手动运行仍然保留作业的重复节奏或未来的一次性发生。

运行暂停的未来单次拍摄会使其暂停并保留其已保存的事件。当需要自动执行时重新启用它。如果在计划时间之前接受手动运行，但在命令队列中等待超过该时间，则在重新启用或重新启动网关后，该事件仍然可用。

运行历史记录将负载执行保存在 `status`（`ok`、`error` 或 `skipped`）中，并将整个运行完成保存在 `completionStatus`（`succeeded`、`failed` 或 `unknown`）中。除非承认的作业明确设置了`delivery.bestEffort: true`，否则需要请求交付；仅传递失败离开执行 `status: "ok"`，不增加执行错误计数器或进入重试退避，并记录 `completionStatus: "failed"`。没有传送标识的适配器发送将保持 `unknown`，不会自动重新发送（可能会重复消息）。

一旦成功的一次性消耗了其计划的发生，其完成的事件和运行历史记录就会忽略 `nextRunAtMs`，包括作业自动删除的时间。保留未来事件的早期手动运行仍会报告该事件。

当执行成功但整个运行完成失败或仍然未知时，Control UI 运行历史记录显示 `OK · Error` 或 `OK · Unknown`。其状态过滤器仍然选择执行状态。

A scheduled run can use the automations tool with `action: "runs"`, its own
`jobId`, and optional `limit`, `offset`, or `runId` to read its job's recorded
outcomes. This includes `deliveryStatus`, the recorded channel and target, and
`delivery.receipts` with message IDs for confirmed scheduler announcements.
Older records and providers that did not return message IDs may have only the
status and target. The current run's automatic announcement happens after the
agent finishes, so its receipt becomes available to later runs.

This access follows the job identity bound to the active scheduled admission,
including a scheduler-admitted restart continuation. It does not grant another
job's history, channel history, or transcript access. A different delivery account
does not change the job's identity. An admitted paced job or one-shot session
continuation also retains `next_check`; a session key alone cannot restore it.

运行历史记录搜索匹配摘要、任务名称以及执行或交付错误。即使运行的执行状态为 `ok`，您也可以搜索运行中显示的传送错误。

Run history shows a loading indicator while the selected history is unavailable. A failed request shows an error in the history section. When **Retry** is available, it reloads the failed page of history without starting the automation. Previously loaded runs for the same selection remain visible. Empty-history guidance appears only after a successful request confirms there are no runs for the current selection and filters.

After a temporary Gateway reconnect, Automations reopens the current selected job and run using fresh job data. Closing the panel or choosing another automation replaces that selection; reconnect does not replay a superseded link. **Show all activity** clears the linked-run selection across reconnects. Changing the Gateway identity or agent scope clears the selection.

Gateway clients can read a run’s recorded conversation using `cron.history` with a job `id` and an exact `runId` or `runAtMs`; the response contains `messages`, optional `activity`, and an opaque `nextCursor`. Missing or ambiguous run records remain unavailable rather than opening a different run. The selected run identifies its recorded conversation generation: isolated runs have a fresh generation, while custom sessions retain their shared conversation history across runs. Current job and session permissions apply to every page. Unavailable or inaccessible transcripts return a generic error without disclosing the selected session key.

故意沉默 （`NO_REPLY`）、心跳确认和通道回复会转换记录 `deliverySuppressionReason`，而无需声明交付或触发交付失败警报。这些成功的非结果和显式 `delivery.bestEffort: true` 的成功执行通常会一次性删除。一场空洞的决赛并不是故意的沉默，而是一场空洞的决赛。耗尽恢复记录的是失败的运行，而不是合成的成功 `NO_REPLY`。相反，传输钩子否决记录了没有故意抑制原因的传递错误。没有最终回复的活动后代、过时的临时输出以及被 TTS 清空的输出反而会记录传递错误。保留的一次性作业不会自动重新运行；在重试或删除它们之前检查它们的历史记录和交付结果。

直接网关事件源可以将 `cron.run` 与 `mode: "if-enabled"` 一起使用来立即运行，而无需覆盖操作员禁用或自动禁用的作业。显式运算符立即运行命令继续使用 `force`。

重新启用自动禁用的作业或耗尽的流会重置其失败计数器。协调 `declarationKey` 的 API 客户端可以对显式 `enabled: true` 执行相同的操作；省略启用的例行声明保留了已停止的作业，而例行协调则保留了现有的失败条纹。

代理 `automations` 工具返回紧凑的作业摘要（`id`、`name`、`enabled`、`effectiveAgentId`、`nextRunAt`、`nextRunAtMs`、`scheduleKind`、`lastRunAt`、 `lastRunStatus`）来自 `automations(action: "list")`。 `effectiveAgentId` 标识已解析的执行所有者，或者当所有权未解析时为 `null`。运行日期是精确的 ISO 时间戳，如果不存在则为 `null`；毫秒字段仍然可供编程调用者使用。基于时间的作业还包括其确切的 `schedule`（`at`、`every` 或 `cron`），包括没有下次运行的已禁用作业。事件驱动的时间表、有效负载和交付定义仍然被省略；使用 `automations(action: "get", jobId: "...")` 进行一个完整的作业定义。直接网关调用者可以将`compact: true`传递给`cron.list`；省略它会保留带有交付预览的完整响应。 `cron.add` 在创建的作业上包含相同的试运行预览，因此创建时输出会命名已解决的路线或交付被拒绝的原因。

`openclaw automations create` 是 `openclaw automations add` 的别名。新作业可以使用位置计划（`"0 9 * * 1"`、`"every 1h"`、`"20m"` 或 ISO 时间戳），后跟位置代理提示。在 `automations add|create` 或 `automations edit` 上使用 `--webhook <url>` 到 POST 将完成的运行有效负载发送到 HTTP 端点； Webhook 传送不能与聊天传送标志（`--announce`、`--channel`、`--to`、`--thread-id`、`--account`）结合使用。在 `automations edit`、`--clear-channel`、`--clear-to`、`--clear-thread-id` 和 `--clear-account` 上，单独取消设置这些路由字段（每个字段都被拒绝并与其匹配的设置标志一起拒绝）——与 `--no-deliver` 不同，后者仅禁用运行程序回退传递。

Webhook URL 仍受 [ 严格出站策略](/automation/cron-jobs/delivery#delivery-and-output) 的约束；为有意的本地或私人接收器配置 `cron.webhookSsrfPolicy`。

清除 Control UI 中的 **超时（秒）** 并保存会删除已保存的覆盖，从而恢复 [ 默认运行时预算](/automation/cron-jobs/how-it-works)。对于 API 客户端，`cron.update` 有效负载补丁使用数字设置超时，使用 `timeoutSeconds: null` 清除它，并在省略 `timeoutSeconds` 时保留保存的值。新作业省略该字段使用默认值； `null`只是一条更新指令。

<Note>
模型覆盖说明：

- `openclaw automations add|edit --model ...` 会更改作业所选的模型。
- 如果模型允许，则确切的 provider/model 会到达隔离代理运行。
- 如果模型不被允许或无法解析，调度程序会使该运行失败，并返回明确的验证错误。
- API `cron.update` 负载补丁可以将 `model: null` 设置为清除已存储的作业模型覆盖。
- `openclaw automations edit <job-id> --clear-model` 会从 CLI 清除该覆盖（效果与 `model: null` 补丁相同），且不能与 `--model` 同时使用。
- 已配置的备用链仍会生效，因为自动化的 `--model` 是作业的主要模型，而不是会话 `/model` 覆盖。
- `openclaw automations add|edit --fallbacks ...` 会设置负载中的 `fallbacks`，替换该作业已配置的备用模型；`--fallbacks ""` 会禁用备用模型，使运行严格执行。`openclaw automations edit <job-id> --clear-fallbacks` 会清除每个作业的覆盖设置。
- 如果没有显式或已配置的备用列表，单独使用 `--model` 不会将代理主要模型作为静默的额外重试目标。

</Note>

## <a id="configuration"></a> 配置

```json5
{
  cron: {
    enabled: true,
    triggers: {
      enabled: false,
    },
    webhookToken: "replace-with-dedicated-webhook-token",
    webhookSsrfPolicy: {
      allowedHostnames: ["127.0.0.1"], // optional exact exception for a trusted receiver
    },
    sessionRetention: "24h",
  },
}
```

`webhookToken` 在自动化 Webhook POST 上作为 `Authorization: Bearer <token>` 发送。 Webhook URL 不得包含嵌入的 username/password 凭据；当接收方支持承载身份验证时，使用 `webhookToken`。 `webhookSsrfPolicy` 适用于每个出站自动化 Webhook，并且在省略时是严格的。与广泛的 `dangerouslyAllowPrivateNetwork` 选择加入相比，更喜欢狭窄的 `allowedHostnames` 条目。

自动化作业、运行历史记录以及隔离的格式错误作业都存储在共享的 SQLite 状态数据库中。请使用 CLI 或 Gateway API 更改作业；`cron.store` 已弃用。

设置 `cron.skipMissedJobs: true` 以跳过网关离线时错过的重复出现的（`cron` 和 `every`）时隙。在启动时，这些作业会前进到下一个未来发生的位置，而不是追赶，避免过时的提醒和不必要的模型调用，但代价是放弃错过的工作。默认为`false`（追赶）；无论哪种方式，一次性 （`at`） 作业都会保留其正常的追赶行为。

Disable automatic runs: `cron.enabled: false` or `OPENCLAW_SKIP_CRON=1`. These settings do not prevent manual runs.

Set `cron.defaultTools: ["read"]` to add common prerequisites when the agent's
automations tool creates or explicitly revises a nonempty `payload.toolsAllow`
selection. For example, `["execute_code"]` becomes `["execute_code", "read"]`
before creator-policy checks and approval. The setting accepts any tool names;
it does not grant unavailable tools or change filesystem, provider, or recurring
approval enforcement. Unset or `[]` adds nothing.

Use the request-level `toolsAllowMode: "exact"` beside `action` and `job` to opt
out when the supplied list is an intentional restriction. An explicit
`payload.toolsAllow: []` always remains tool-less. Omitted or cleared selections
keep their existing native semantics. The mode is not stored in the job.
Saved jobs and edits that leave `toolsAllow` alone are unchanged; intentionally
revise a job's tool selection to adopt new defaults. CLI and direct Gateway
writes retain their explicit selections. Hosts that construct approval proposals
use the [shared SDK helper](/plugins/sdk-subpaths) before binding the proposal;
already approved shapes must be replayed unchanged.

A caller who can define a host-executed automation can make the Gateway start a process with its host privileges. That process can access credentials readable by the Gateway or alter configuration files writable by it. Direct file writes bypass Gateway API restrictions such as `OPENCLAW_CONFIG_READONLY` even when local terminals are disabled.

To block this execution path, start the Gateway with `OPENCLAW_DISABLE_CRON_HOST_EXECUTION=1` in its launch environment. The Gateway refuses command and script payloads, condition triggers, `on-exit` schedules, and Gateway-hosted `stream` sources, including persisted and manually requested jobs. Scheduled agent turns and authorized sandbox-backed stream sources remain available. Existing blocked jobs can still be disabled or removed. Gateway configuration cannot change this control; change the launch environment and restart the Gateway to change it. The control does not govern tools used by agent turns or provide filesystem isolation.

<AccordionGroup>
  <Accordion id="retry-behavior" title="重试行为">
    **One-shot retry**: transient errors (rate limit, overload, network, timeout, server error) retry up to three times after 30 seconds, 60 seconds, and 5 minutes. Watchdog stalls and caller aborts use the same bounded policy; rate-limited model fallback exhaustion retains its provider classification. Explicit user cancellation, revoked authentication, invalid configuration, and missing targets do not retry. After a permanent failure or the last retry, the job ends and its owner is notified. Gateway restart/drain interruptions retain the [restart recovery policy](/automation/cron-jobs/how-it-works#task-reconciliation).

    **Recurring retry**: consecutive execution errors back off on an extended schedule (30s, 60s, 5m, 15m, 60m). Backoff resets after the next successful run. When a provider gives a rate-limit reset time, restarting the Gateway does not bring the scheduled retry forward.

  </Accordion>
  <Accordion id="maintenance" title="维护">
    `cron.sessionRetention`（默认 `24h`、`false` 或 `"0h"` 禁用）修剪隔离的运行会话条目。终端运行历史记录保留 7 天（`lost` 行保留 24 小时），每个作业和历史记录类强制执行最新的 2000 行作为额外上限。

    Per-agent run-session retention skips agent databases still undergoing startup preparation while maintaining healthy agents. Completed preparation wakes retention for the newly available database. These sweeps keep the Gateway's maintenance context rather than borrowing the publisher's temporary startup admission. Retention continues even when scheduled execution is disabled.

    The seven-day session registry sweep checks descendants only for expired, unprotected run rows. It retains an exact-run parent while it has a non-archived descendant, including through archived intermediate sessions or in another agent's store. If a non-deleted agent's store is unavailable or held for recovery, the registry sweep defers pruning across healthy stores too and retries every minute: the unavailable store may still contain a live descendant. Once those stores are available and no live descendants remain, the expired parent can be pruned. This preserves the parent communication policy for `sessions_send`; it does not restore parent rows deleted before this fix.

    每次注册表扫描后，网关都会等待，直到下一个候选到期或提交的 cron 会话或存储拓扑更改。空的、未更改的注册表不需要定期读取。保护过期会话和失败扫描每分钟重试；运行历史记录恢复保持现有的分钟节奏。

    每个代理会话存储还保留其下一个 cron 运行到期时间，因此空或未到期的存储不需要在每个维护标记上进行读取。提交的 cron 运行更改会刷新该截止日期；繁忙的会话和失败的会话存储扫描将在五分钟后重试。

    会话保留会跳过待删除或已完成删除的代理，同时继续维护健康的代理。挂起的删除清理仍归代理删除操作所有。

  </Accordion>
  <Accordion id="legacy-store-migration" title="旧商店迁移">
    `openclaw doctor --fix` 将受支持的 `jobs-quarantine.json` sidecar 导入到 SQLite 中，并使用 `.migrated` 后缀归档原始文件。已停用的 `jobs.json`、`jobs-state.json` 和 `runs/*.jsonl` 输入保持不变：安装 OpenClaw `2026.9.7`，运行其 Doctor，然后升级到最新版本。请参阅 [ 保留政策](/gateway/doctor/config-migrations#retention-policy)。格式错误的 SQLite 作业行在隔离区中仍可恢复，同时有效作业继续运行。
  </Accordion>
</AccordionGroup>
