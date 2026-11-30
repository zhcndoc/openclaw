---
summary: "资格门槛、Control UI 地点选择器、云子会话和运行时支持"
title: "调度云会话"
read_when: "您正在云配置文件上启动会话，或者未提供云目标。"
---

授权会话如何到达云目标、Control UI 在提供会话之前需要什么，以及哪些运行时可以使用它。

## <a id="dispatching-a-session"></a> 调度会话

In **New session**, choose a device under **Cloud**. The picker uses **This computer** for the Gateway’s device and **Device size** for a cloud device’s size.

Administrators can run an authorized session on a configured cloud profile, including a fresh workspace without a repository. An operator with `operator.write` can also dispatch a session they created to a profile listed in their current role’s `workerProfiles`. An omitted or empty list grants no additional cloud dispatch access. Session ownership and current role grants are revalidated before placement lifecycle changes commit. Setup scripts and moves to cloud profiles remain administrator-only.

Fresh workspaces can be created and dispatched concurrently. Creating another session's workspace does not invalidate a dispatch already in preparation; changes to the selected session's own workspace binding or archive status still prevent stale dispatch.

如果会话已经有活动轮次，`sessions.dispatch` 将返回繁忙错误，而不会中断轮次或启动工作人员配置。等待回合完成并重试调度。

In the Control UI, open **New session** and choose a **Cloud** destination. A cloud destination is available when these eligibility gates pass:

1. The connected operator has `operator.write` scope and either administrator access or an explicit role grant.
2. `environments.list` advertises at least one configured profile in `dispatchableProfileIds`.
3. 选定的代理运行时公布云放置支持。

如果没有明确选择的文件夹、项目或工作树，远程会话默认为 **New 工作区**：一个空的隔离工作目录。您还可以从项目选择器中选择 **New 工作区**。不需要存储库、初始提交或网关文件夹。 OpenClaw 对每个新会话使用私有后备存储库，以便工作区快照、恢复和清理保持正常行为；会话不共享 Git 远程或历史记录。现有本地文件不会复制到新工作区中。

选择存储库后，分支选择器会显示 **From main** （或选定的分支）；在选择引用之前，它显示 **起始分支**。选择 GitHub 存储库后，您可以选择源引用，而无需在网关上进行克隆。选择网关文件夹后，云选择将启用其托管工作树，并且仍然要求该文件夹是可用的 Git 签出。当 Git 发现待决​​时，选择目标不会丢弃显式源；选择 **New Workspace** 以空启动。网关创建会话，完成调度，然后才发送第一轮。会话侧栏中的服务器徽章显示持久放置状态。启动恢复保留工作区选择以及目标和第一条消息。

在节点上准备网关文件夹时，OpenClaw 会保留其无凭据 HTTP、HTTPS 或 Git 传输 `origin`（如果节点签出没有凭据）。现有节点原点保持不变。不会转发带有嵌入凭据、查询字符串、片段或其他方案的源。完整工作区替换保留现有的 [Git 元数据恢复限制 ](/gateway/cloud-workers/session-lifecycle#accept-a-completed-turn)。

If the origin cannot supply the selected local commit, OpenClaw discards the incomplete clone and transfers the Gateway's exact workspace snapshot, including its Git base. Unpublished local commits do not need to exist on the origin.

如果网关在配置期间重新启动，则挂起的第一条消息将等待恢复，并在其工作线程准备就绪时自动继续。临时启动或暂停错误不会取消安装。第一条消息会在聊天中出现后续恢复通知之前保留，包括重新连接后。

如果启动恢复超时，该通知会将仍在进行中的设置与无法确认完成的网关区分开来，并确认第一条消息尚未发送。 **Retry** 首先检查现有的worker。它等待正在进行的设置，并在工作人员准备好后发送保留的第一条消息。仅当安置允许新的派遣时才要求更换；必须首先停止仍需要清理的失败工作进程。单独重新连接永远不会要求更换。

Choosing **Stop cloud device…** while the new session is still provisioning pauses its initial message before requesting teardown. A late dispatch response cannot send that message. The draft stays visible for **Retry** and is not resubmitted automatically. Regular session drafts survive reconnects and page reloads; incognito drafts remain only in the current page. If the first message was already sent, uncertain delivery remains **Check delivery** rather than starting another turn.

当放置处于活动状态时，OpenClaw 会自动对远程工作区卷上的可用空间进行采样。所选聊天和会话的云徽章上会出现空间不足警告。它们是建议性的，在空间恢复后自动清除，并且不会停止或回收工作人员。

### <a id="cloud-child-sessions"></a> Cloud 子会话

当 OpenClaw 工作程序使用 `sessions_spawn` 时，网关会在单独的托管工作树中创建可见的子会话，为工作程序提供父级配置文件，并在返回接受之前提交初始任务。该调用不会等待子任务完成。

While that call is waiting, the parent remains an active turn under its existing run timeout. Quiet provisioning alone does not let a queued message take over the parent or make recovery abort it early. Worker progress does not extend the timeout, and the **Stop** control on **Chat** or `/stop` can still cancel the turn. Use **Stop cloud device…** separately to reconcile the workspace and release the cloud device.

### <a id="runtime-support"></a> 运行时支持

- **OpenClaw** 使用 `worker-turn` 放置。受限制的 `openclaw worker` 进程在租用节点上每轮运行，并默认通过网关代理推理。显式配置的配对设备配置文件可以选择 [worker-local inference](/gateway/cloud-workers/native-inference)。
- **Codex** 在同一捆绑 Crabbox 云配置文件、符合条件的配对设备或宣传 SSH- 支持的执行运营商的提供商上使用 `remote-exec` 放置。网关将 Codex 应用程序服务器和身份验证保留在本地；已注册的云节点仅运行显式授权的 Codex exec-server，并且不会启动 OpenClaw 工作子节点。

Control UI 在新会话和移动会话中检查每个云目标的公告执行模式。对于 OpenClaw 和 Codex，可以选择一个 Crabbox **Cloud · profile** 行，而真正的单模式提供程序对于其他运行时保持禁用状态。在活动源开始耗尽或更改其持久放置之前，不兼容的移动将被拒绝。

其他运行时保持不可用，除非它们的工具明确声明云放置模式。不为外部 CLI 会话目录提供云目标。如果选定的提供程序或放置沙箱不可用，Remote-exec 将拒绝执行；它永远不会回退到在网关主机上运行操作。
