---
summary: "会话权限模式、工作区边界和升级审核者"
read_when:
  - "选择代理会话的权限模式"
  - "了解谁审查执行升级"
  - "将会话权限与沙箱和工具策略进行比较"
title: "会话权限模式"
---

会话权限模式设置一个会话的文件系统边界和执行升级审核者。边界是会话的记录的已解析 `sessionRoot`，或者在未记录根时所选代理的已解析工作区。该模式决定了该边界内部或外部可能发生的情况。

| Mode        | Control UI label | Filesystem access                                         | Exec escalation reviewer                |
| ----------- | ---------------- | --------------------------------------------------------- | --------------------------------------- |
| `read-only` | **Read only**    | Reads under `sessionRoot`; managed mutation tools omitted | None; exec is denied                    |
| `guarded`   | **Ask me**       | Reads and writes under `sessionRoot`                      | A human after the allowlist fast path   |
| `workspace` | **Auto-review**  | Reads and writes under `sessionRoot`                      | LLM review: allow, deny, or ask a human |
| `full`      | **Full access**  | Unrestricted filesystem access                            | None                                    |

这些工具可见性和执行规则描述了 OpenClaw- 托管工具。原生工具可以在其权限控制下保留自己的工具表面；请参阅 [Codex 运行时策略](/plugins/codex-harness-runtime)。

Whoever runs a tool enforces the mode for it. The Gateway runs OpenClaw's own tools, so it applies the session's boundary to them on every runtime, including OpenClaw tools a CLI backend such as `claude-cli` calls through the Gateway. A runtime enforces the mode for its own native tools when it has a real sandbox for them (Codex maps the mode onto its sandbox and approval policy). Harnesses that run on the Gateway host with their own tools, such as Muse and ACP agents, need **Full access**. A CLI backend's own native tools follow that CLI's permission controls, not the session mode: for example Gemini CLI's file tools, or Claude's own tools in a Claude CLI chat placed on a node.

The mode bounds file tools and selects the exec reviewer. Exec itself is not confined to `sessionRoot`, except on a runtime that sandboxes its commands.

所需的工作区根目录和沙箱限制仍然限制 `full` 模式下的文件工具。内存刷新运行仅公开 `read` 和仅附加 `write`。

Control UI 文件预览遵循此文件系统边界；打开会话根目录之外的文件还需要当前权限才能在该会话中启动轮次。

在 `workspace` 模式下，执行审核者拒绝会向代理返回原因，而无需创建人工审批卡。智能体必须选择实质上更安全的替代方案或询问用户；它不能绕过否认。审阅者 `ask` 判决和审阅失败请求人工批准。连续三个网关审核者的拒绝也升级为人类。现有的命令约束检查和明确的人工批准要求仍然有效；请参见 [Exec 模式](/tools/exec#modes)。

网关批准支持的命令在审查之前绑定每个解析的命令段可执行文件，并在启动之前重新检查它：受保护的可执行文件仅使用解析的真实路径身份，而可写可执行文件也使用内容哈希。 Node 身份检查涵盖通过调度进行的本地策略评估，并具有 [ 远程 shell 包装批准限制 ](/tools/exec-approvals-advanced#interpreter%2Fruntime-commands)。 POSIX 登录或交互式 shell 包装器会跳过自动审核，并在绑定成功时需要人工批准；现有的具有约束力的拒绝仍然被拒绝。它们的隐式启动文件位于操作数绑定之外。

`full` requires `operator.admin`. The other modes require `operator.write`.
In an existing session, a noncreator collaborator whose role has
`sessions.others: "invited"` and who holds a session membership may keep the mode
unchanged or tighten it: `read-only` < `guarded` < `workspace` < `full`. This
covers single-session changes, bulk changes, and creation requests that reuse
an existing key. Creators, administrators, and role-wide teammates keep their
existing permissions.

Such invitees cannot clear an explicit mode to **Agent default**. Default policy
can combine settings that do not correspond to one mode, so an invitee can
change an unset mode only to `read-only`. Changing `sandboxMode`, including
turning the sandbox off or clearing that override, requires `operator.admin`.

## <a id="session-root-and-defaults"></a> 会话根目录和默认值

可以在任何会话上设置权限模式。当会话具有记录的 `sessionRoot` 时，该解析路径就是其文件系统边界。显式工作目录和托管工作树各自固定其会话的根。如果未记录根，则边界默认为准备运行时所选代理的已解析工作区。

托管工作树会话使用工作树签出作为 `sessionRoot`。嵌套工作目录仍然是运行时 `cwd`，因此相对路径从那里开始，而文件系统包含涵盖整个签出。

文件工具可识别会话的受信任根目录和工作目录的别名，包括使用这些别名的绝对路径。这不会扩展边界：指向内的不相关的外部符号链接仍然被拒绝，逃逸根的符号链接和原始 `symlink/..` 遍历也是如此。在 `read-only` 模式下，OpenClaw- 管理的突变工具仍然被省略。

New sessions, including managed worktree sessions, inherit the configured global or per-agent tool/exec policy when no mode is specified. Exec and file-tool settings are independent: host `apply_patch` permits paths outside the workspace by default, consistently with unrestricted file tools. Set `tools.exec.applyPatch.workspaceOnly: true` or use a restricted session mode for containment. See [apply_patch containment](/tools/apply-patch#notes) for the file settings, session-mode precedence, and whole-agent worker defaults.

For attended sessions created directly by a profiled operator, you can opt in to
an explicit per-agent default with `agents.entries.<agentId>.newSessionPermissionMode`.
Choose `read-only`, `guarded`, `workspace`, or `full`. A configured `full` default
resolves to `workspace` for creators with `operator.write` but no `operator.admin`.
Explicit request modes win; an explicit `full` request still requires current
`operator.admin` authority. Existing sessions, forks,
catalog sessions, delegated callers, and autonomous runs do not receive this
creation-only default. Changing it does not alter already-created sessions.
The New Session picker displays this caller-specific mode in its **Default** label;
leaving Default selected lets the Gateway apply it with current authorization.
Existing sessions keep their tool-policy-based Default label and clearing behavior.

创建工作树会固定工作目录，而无需选择权限模式。显式模式和已保存在现有会话中的模式保持不变。

When a session uses **Agent default**, the Control UI permission picker shows the agent's resolved posture when it matches a session mode, for example **Ask me** for `tools.exec.mode: "ask"` without a stricter host approval policy, and marks that mode's menu row **Default**. Resolution includes global settings, agent overrides, and host approval floors. **Default (Full Access)** also requires unrestricted Gateway-host execution to be available under effective tool policy and filesystem boundaries. Settings for a disabled tool grant no authority: `tools.exec.mode: "full"` cannot establish Full Access when `exec` is denied. Allowlist-only policy and non-equivalent `security`/`ask` pairs, including `ask: "always"`, keep the plain **Default** label. Agents whose sandbox configuration could apply to their sessions also keep plain **Default**, because effective policy cannot be stated at agent scope. The label is display metadata; execution checks the current run's authority. Selecting **Agent default** clears the session override; it does not save the displayed mode into the session.

## <a id="delegated-setup-and-repair"></a> 委托设置和维修

When a regular agent delegates a persistent change through its `openclaw` tool,
the host applies the requesting run's effective permission policy to the exact
proposed operation. Inferred and explicit Full Access have the same default:
permitted changes apply automatically. Inference requires effective unrestricted
execution on the Gateway host through a host-controlled execution path, with no
unaccounted-for restricting policy. Settings for unavailable tools, a remote node,
an exported tool catalog, or a requested native Full Access/bypass mode do not
establish that authority. Applicable execution hooks can restrict it even when
exec is configured as full with approvals off; hooks for unrelated tools do not.
Restricted or unknown Default configurations require human approval unless an
independent grant authorizes the change.

This rule applies across the OpenClaw runtime, Codex, Claude, and external CLI
backends. Backend identity alone supplies no grant. Current native integrations
do not certify all effective client-side restrictions, so unknown Default native
runs require exact approval for each persistent delegated change. Select
OpenClaw Full Access or use the existing standing delegation setting below to
avoid those repeated approvals. An allow-once decision authorizes only the exact
proposal; it does not implicitly save a permission mode or standing grant. If the
proposal explicitly changes `tools.openclaw.autoApproveChanges` or a per-agent
override, approving it saves that standing policy for future permitted changes.

Use [`tools.openclaw.autoApproveChanges`](/gateway/config-tools/built-in-tools#tools.openclaw)
globally or at `agents.entries.<agentId>.tools.openclaw.autoApproveChanges` to
control this standing authorization. The per-agent value overrides the global
default; omitted values inherit. `false` requires human approval even in Full
Access. `true` grants delegated administration within the existing boundaries.
When unset at both scopes, the Full Access default above applies.

An explicit Full Access selection or `autoApproveChanges: true` grants delegated
administration independently of direct tool access. It can permit changes that
enable host code execution, such as configuring services or installing plugins,
even when direct execution or file-editing tools are denied. To keep those changes
under human review, set `autoApproveChanges: false`.

Enabling or broadening this grant, removing an explicit `false`, or expanding it
to other agents requires direct operator administration or human approval for
the exact change. A model cannot automatically approve its own permission
increase. Delegation and child runs retain their restrictive inherited ceilings.

When approval is required, runs from messaging channels ask the
requesting chat for approval: native approval cards where the channel supports
them, otherwise a `/approve <id> allow-once|deny` reply. Webchat and terminal runs
decide in the Control UI or apps, subject to their approval scopes and reviewer
bindings. Collaborators using invitation-only session access can review only
approvals raised by their own authenticated profile's turns.
Free-text replies such as "yes" never authorize the change.
The requesting tool waits for the human decision and application outcome. Stopping
the run cancels its pending approval; approving later cannot revive that run.

Independent filesystem and sandbox boundaries, access to the `openclaw` tool,
and system-agent operation restrictions still apply. The host rechecks current
delegation authority immediately before each persistent effect, so revoking the
grant also stops automatic changes still being prepared. It also checks that the
requesting run and verified inference route remain valid. Interactive setup wizards and agent
handoffs still need a direct operator session. See
[OpenClaw operations and approval](/cli/openclaw#operations-and-approval).

## <a id="change-permissions-during-a-task"></a> 在任务期间更改权限

Choose a mode from the chat composer's **Permissions** menu. On wider web composers, the picker shows the current mode beside its icon, including the resolved mode when using Default. Compact composers keep the icon-only control. The picker immediately shows the selected mode while the change settles, and temporarily blocks another selection for that session. Other clients see the mode after the Gateway publishes the updated session. If the change fails, the picker reconciles with the authoritative session state and shows an error; if that state cannot be refreshed yet, it keeps the optimistic selection until a fresh permission read or update for that session confirms the saved mode.

- **Codex：** OpenClaw 中断活动的本机转向并停止其后台终端，然后使用新权限和内部 **权限更改** 通知继续进行同一对话。它不会重置对话或重播原始请求。
- **OpenClaw 本机运行时：** OpenClaw 刷新活动工具策略而不重新启动对话。后续工具调用将使用更新后的权限。

旧权限的待批准将被取消，而不是授予。更改权限不会撤消已完成的写入或其他副作用。已经启动的命令和后台进程不会回滚。

活动的 CLI-backed 运行和其整个代理在工作线程 （`worker-turn`） 上执行的运行不支持实时权限更改。 OpenClaw 在保存之前拒绝更改。停止任务，更改权限，然后在同一会话中继续。仅运行远程命令 （`remote-exec`） 的工作器放置遵循其本地运行的代理运行时的行为。

## <a id="policy-precedence-and-clamping"></a> 策略优先级和限制

会话范围的执行策略属于权限模式。未设置模式时，将应用正常的全局或每个代理配置。 `/exec security=... ask=...`仅适用于其消息并且只能收紧显式会话模式； `host` 和 `node` 保留会话放置默认值。请参阅 [Exec 会话覆盖](</tools/exec#session-overrides-(%2Fexec)>）。

使用旧会话执行策略升级商店后恢复会话之前，请运行 `openclaw doctor --fix`；运行时不再读取该策略。缺少的策略值继承分层全局和每代理执行策略。当历史沙箱可用性未知时，迁移会使用更严格的沙箱基础来自动选择主机。限制性策略在不扩大对 `read-only` 或 `guarded` 的执行访问权限的情况下进行迁移。现有的权限模式保持不变。旧的完全访问策略已删除并发出通知，因此配置适用，从未转换为 `full` 权限授予。

The retired `execSecurity` and `execAsk` fields remain in the wire schemas for `sessions.patch` and `sessions.patchMany`. Requests containing either field, including `null`, are rejected with `INVALID_REQUEST` and guidance to set `permissionMode` (`read-only`, `guarded`, `workspace`, or `full`) or use `/exec` for one run. Neither field is stored as runtime session policy.

显式 `full` 模式是托管批准文件楼层的管理员授权例外：其 OpenClaw 执行策略保持 `full` 且批准关闭，除非回合范围覆盖收紧它。批准文件层继续收紧配置驱动的执行策略、未设置模式和每个非完整会话模式。加强整个会话的安全性可以恢复这些楼层；仅拧紧 `ask` 则不会。沙箱限制和工具 allow/deny 策略保持独立，并且工具可以将不受支持的模式限制到兼容的更安全的策略元组。 Codex 还继续遵守外部强制执行的 `requirements.toml` 约束。

有关独立沙箱、工具策略和提升的执行控件，请参阅 [Sandbox 与工具策略与提升的 ](/gateway/sandbox-vs-tool-policy-vs-elevated)。
