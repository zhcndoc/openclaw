---
summary: "Gateway 客户端的操作员角色、作用域和批准时检查"
read_when:
  - "调试缺失操作员作用域错误"
  - "审查设备或节点配对批准"
  - "添加或分类 Gateway RPC 方法"
title: "操作员作用域"
---

操作员作用域会限制 Gateway 客户端在完成身份验证后可以执行的操作。 它们是单一受信任的 Gateway 操作员域中的一种控制平面防护措施， 而不是用于对抗性多租户隔离。若要在人员、团队或机器之间实现强隔离， 请在不同的 OS 用户或主机下运行彼此独立的 Gateway。

相关内容：[安全](/gateway/security)、[Gateway 协议](/gateway/protocol)、 [Gateway 配对](/gateway/pairing)、[设备 CLI](/cli/devices)。

## <a id="connection-roles"></a> 连接角色

每个 Gateway WebSocket 客户端都以一种角色连接：

- `operator`：控制平面客户端，例如 CLI、Control UI、自动化和可信帮助进程。
- `node`：能力宿主（macOS、iOS、Android、无头），通过 `node.invoke` 暴露命令。

运算符 RPC 方法需要 `operator` 角色。 Node- 发起的方法需要 `node` 角色。

## <a id="scope-levels"></a> 作用域级别

| 范围                     | 含义                                                                                                                                                       |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `operator.read`           | 只读状态、列表、目录、日志、会话读取、保留的审计和执行身份诊断，以及其他非变更调用。                       |
| `operator.sessions.read`  | 无需常规网关读取访问权限即可读取可见会话、历史记录和会话元数据。                                                                     |
| `operator.sessions.write` | 读取可见会话、组织拥有的会话以及开始或继续经过身份验证的人员自己的工作。                                                    |
| `operator.write`          | 改变操作员操作：发送消息、调用工具、更新 talk/voice 设置、节点命令中继。也满足 `operator.read`。                |
| `operator.cron`           | Manage owned automations in the Control UI; create conversation-owned automations through an authenticated agent turn. Included in `operator.write`; not global administration. |
| `operator.admin`          | 管理员访问权限。满足所有 `operator.*` 作用域。配置变更、更新、原生钩子、保留命名空间和高风险审批均需要此权限。 |
| `operator.pairing`        | 设备和节点配对管理：列出、批准、拒绝、移除、轮换、撤销。                                                                            |
| `operator.approvals`      | Approval APIs, with an own-request restriction for invited session access.                                                                                                      |
| `operator.questions`      | 列出、读取、回答和解决交互式问题。                                                                                             |
| `operator.talk`           | 在不具备常规 Gateway 写入权限的情况下创建、控制和关闭 Talk 会话。`operator.write` 同样满足此作用域。                               |
| `operator.talk.secrets`   | 读取包含机密信息的 Talk 配置。                                                                                                             |

`operator.cron` allows a fresh authenticated conversation turn to create automations
and manage jobs owned by that conversation and account. It does not make the
requester a Gateway owner. Combine it with `operator.sessions.write` when the
requester also needs permission to start a conversation; `operator.write` already
includes both capabilities. Read-only and session-only scopes do not imply
`operator.cron`.

The agent runtime supplies the authenticated conversation boundary. An authenticated
human with `operator.cron` can also edit, pause, run, or delete their own automations
in the Control UI. The Gateway checks the stored human owner again when the change
is committed. Other people's automations remain read-only; global creation and
administration still require `operator.admin`. Global scheduler status requires
`operator.read`.

Fresh authenticated admin chat turns from the Control UI or a native app UI can
manage automations across conversations. Native UI identity alone is insufficient:
the connection must hold `operator.admin`. The deployment-level
`tools.gatewayPolicy.automations.scope: "caller"` restriction still takes precedence.

The **Owner** field under **Agent** shows the human responsible for an automation.
Its current human owner or an administrator can select another existing profile.
Transferring ownership pauses the automation, cancels any active occurrence, and
retires captured credentials and operator authority; it does not lend the previous
owner's account to the recipient.
The recipient must select an available inference account or recapture runtime
authority before resuming model execution.
Existing jobs inherit a human owner from trusted creator provenance when available.
Jobs without that provenance remain administrator-managed.

Human ownership does not grant host command execution, arbitrary session routing,
or bypass tool and approval policies. Scheduled operator continuations retain the
creator's actual scopes and revalidate their source authority; they do not become
admin runs.

Personal profile editing is a narrowly self-scoped exception to read-only
behavior: `operator.read` or `operator.sessions.read` (including their implied
write/admin scopes) allows an authenticated person to change their own display
name, avatar, and credit preference. Avatar downloads under session-only scopes
are restricted to that person's profile. Editing someone else's profile,
assigning roles, linking identity aliases, and merging profiles still require
`operator.admin`. These edits do not grant general write access.

个人 GitHub 连接管理是只读行为的狭义自我范围例外：`users.github.*` 需要 `operator.read` 加上精确的经过身份验证的持久配置文件。该人只能连接、轮询、取消、重新连接或断开自己的帐户。这些方法不会暴露团队秘密、改变共享配置或授予 OpenClaw write/admin 范围。系统和每个代理 GitHub 更改仍然是 `operator.admin`。

Session-scoped readers can load agent avatar images from the Control UI
`/avatar/<agentId>` route, which serves the avatar URL that `agent.identity.get`
already returns to them. Assistant media file reads still require `operator.read`.

Session-scoped readers can read shared GitHub publication options and receipts
for sessions they can view through `sessions.github.options` and
`sessions.github.status`. For these narrow callers, the shared publication option
is available only when the session has a current managed worktree or repository
workspace with a supported GitHub remote. Positive worktree target discovery reuses
verified Git metadata for up to 15 seconds; worktree ownership, registry changes,
and session access are checked on every request. Publication always resolves the
current Git remote again. Unavailable targets do not hide existing shared receipts.
Reopen the chat or reconnect after the managed workspace changes to refresh its
options. Personal account discovery and personal receipts still
require `operator.read` and the authenticated owner. The request fixes that profile
and its role and scope ceiling at admission. A reconnect or permission change does
not revoke an admitted read; the next request uses the new authority. Personal reads
never follow a profile merge into another person's credentials. Credential-generation,
session lifecycle, and workspace identity fences still protect the selected target.

使用 `operator.sessions.write`，请求者可以通过共享 GitHub 帐户发布他们创建的会话中的普通更改。工作流定义更改需要原始请求者当前的完整 `operator.write` 权限。个人发表还需要`operator.write`。每个出版物仍然需要当前会​​话授权。请参阅 [GitHub 连接](/concepts/user-model#github-connections)。

未知的未来 `operator.*` 作用域除非调用方已经持有 `operator.admin`，否则需要精确匹配。

`operator.sessions.write` 包括 `operator.sessions.read`。广泛的 `operator.read` 还包括会话读取，而 `operator.write` 包括两个会话范围。会话范围不授予一般诊断、配置更改、网关范围的工具调用或上述自己的会话共享帐户路径之外的发布。

Session readers can browse visible conversations and receive their updates.
Session-only callers cannot open another person's Activity timeline or request
their per-person activity counts. The Gateway returns `FORBIDDEN`; the Control UI
shows the restriction and removes previously loaded activity. People and owner
facets contain only the caller's own profile. Visible shared-session rows and
their attribution remain available under the existing sharing policy.
Presence stays visible as a person-only view: who is online, their last activity
time, and watched sessions the caller can read. Device, network, connection, and
email details remain `operator.read` only, as does `presence.query`
([presence](/gateway/protocol/presence#broadcast-event-scoping)).
Named roles with `operator.read` retain access to other people's activity even
when a connection requests only session scopes.
They can inspect a visible session's effective tool names with `tools.effective`.
The session-only response includes core summaries and preserves policy-filtered
GitHub action descriptions. It omits other runtime descriptions, configuration
diagnostics, and MCP connection notices.
Session visibility and requester authority are checked before returning the preview;
general Gateway read access still receives the full diagnostic response.
The Control UI can copy visible history as Markdown. Session writers can rename,
pin, archive, or restore their own existing conversations. Other people's visible
sessions remain read-only under these grants, including shared sessions.
Session grants never authorize deletion or changes to an existing session's
sharing and visibility.
Archiving a session does not grant permission to delete it.

Session readers can review changes with `sessions.diff` for conversations they can
currently read when the session has an admitted project checkout. Unmanaged
private sandbox file workspaces return `not_git`; their Files browser remains
available. Existing sharing, agent, and sandbox access rules still apply; no
general Gateway read grant is needed.

The Control UI waits for the session's projected workspace access before loading
changes. When the operator role cannot read the host workspace, Review explains
the restriction without requesting a diff. If the workspace changes during an
admitted diff read, the Gateway returns retryable `UNAVAILABLE`; refresh Review
to read the current workspace. Authorization failures remain `FORBIDDEN`.

Session readers can use `sessions.files.list`, `sessions.files.get`, and
`sessions.files.assets` for files within the workspace admitted to both the
visible session and the caller. A caller whose role requires a sandbox cannot
read an unsandboxed host workspace through another person's visible session,
including an administrator's managed worktree. This does not require write access:
ordinary read-only callers retain their admitted in-root reads, and shared
sandbox sessions retain their own private workspace. Reads outside that root also
require the session's file tools to allow Gateway-host
access and the caller to have current permission to start a turn there, including
ownership, sharing-role, agent, and sandbox checks. Such previews are read-only.
`canvas.document.preview` also accepts session read access: it returns the
caller's HTML and isolated sandbox location without reading session data.
For saved inline widgets, `canvas.document.view` also accepts session read access
with `sessionKey`: the Gateway verifies a successful saved `show_widget` result
for that document in a conversation the caller can currently read. Inaccessible
conversations and unbound documents remain denied. Broad `operator.read` callers
retain document-ID-only access.

In the Control UI, session writers can use **New Session**, send messages in
their own conversations, fork from a persisted user message in an owned settled
conversation, use **Advanced → Fork conversation** on their own conversation,
and stop their own active runs. Whole-conversation forks preserve the saved
conversation history; while the source is working, they copy through its last
completed reply. A whole-conversation fork of a Draft stays Draft unless the
creation request explicitly selects another audience. If new Draft creation is
disabled, creating that Draft copy is refused; the existing Draft remains available
for continued work.
Forking does not grant access to another creator's conversation
or change the source's workspace and isolation rules. Their model, effort,
fast-mode, and non-full permission choices use the same session grant and the
Gateway's allowed model catalog. Full permission mode, sandbox changes, and
changes to an existing session's context window still require administrator access.
Reconnecting rechecks current permission before replaying a Stop for its original run.

Own-work methods, including message sending, ordinary session creation,
recovery, and forks, accept `operator.sessions.write` where their parameters
do not require administrator access. Session ownership, current authority,
agent access, and runtime and sandbox requirements still apply.
Before anyone has used an agent's main conversation, a session writer allowed
to start sessions for that agent can open it, subscribe to it, and send its
first turn, which makes them its creator. A subscription from a session-only
reader or a writer whose role excludes that agent, or to another conversation
that does not exist yet, still gets the same not-found answer as a hidden
conversation.

Session readers can read visible dashboards and receive their updates and focus
commands. Session writers can arrange tabs and put widgets on their own
dashboards without general Gateway read or write access. Core report, progress,
and website widgets are discoverable with session-read access; plugin-specific
scopes and widget approvals remain unchanged. Canvas imports require a saved widget
receipt in the dashboard conversation, with source access retained through the write.
Broad readers keep their existing document-ID-only access.

For saved summaries, an authorized agent can publish selected results as a
`session:report`; readers consume the saved session data. For live HTML
dashboards, session readers can execute an explicitly approved named
`github.actions.runs` query using only its view ticket and query name. The
Gateway resolves its fixed repository, workflow, branch, filters, result limit,
and returned fields. Runtime query overrides are rejected. The flexible
`board.data.read` binding form requires broader access. A repository-only grant does not approve a
named query, and changing a definition requires renewed approval under the
existing policy.

The Gateway authorizes the session from the view ticket and rechecks caller
access, widget revision and view generation, and the current query grant before
returning even cached data. Approval deliberately shares matching future and
private Actions results obtained with the agent's credentials; readers need no
GitHub repository access of their own. Session visibility alone is not approval.
Other dashboard host data bindings and actions retain their broader scopes.

Session readers can also use `artifacts.list`, `artifacts.get`, and
`artifacts.download` for artifacts in a conversation they can currently read.
Both session-key and run-ID queries retain the selected session's visibility,
identity, and lifecycle checks. An artifact ID alone does not grant access to
another conversation's files; reads and downloads recheck access before returning
content.

通过 `sessions_spawn` 启动的隐藏本机子代理使用发起人的会话写入权限来完成确切拥有的子代理及其私有父代理的完成。孩子保留该人当前的权限、模型策略和所需的沙箱。直接 `agent` RPC 调用保留其现有的更广泛范围要求；复制子会话或运行标识符不会授予启动权限。

RPC、事件和后台工具使用相同的范围规则。 `operator.write` 的延续可以读取其 GitHub 身份和会话状态，而无需其他交互消息。会话访问和执行生命周期检查仍然适用。

When an agent tool call needs a scope that the turn's role lacks, the tool
result names the refused tool and tells the model to ask a Gateway admin
instead of retrying; the Gateway log keeps the missing scope.

`question.*` 还接受 `operator.sessions.write` 对于与调用者自己承认的运行和拥有的会话绑定的普通问题。网关记录来自受信任运行权限的绑定，而不是来自调用者提供的会话或运行标识符。相同的所有权检查会过滤问题事件和恢复读取。仅凭会话可见性或成员资格并不能授予此访问权限。 `operator.sessions.read` 无法单独回答问题。无会话问题、秘密提示和其他特权问题工作流程保留其现有的 `operator.questions` 和管理检查。

## <a id="named-operator-roles"></a> 命名操作员角色

Team Gateways enable named-role enforcement by setting `gateway.roles.default`.
This binds authenticated durable profiles to named operator roles, including the
administrator who sets it: a profile without an assignment gets the default too.
Before turning on a default, assign yourself a role that includes `operator.admin`.
The Gateway refuses a role change (a config write to `gateway.roles` or `users.setRole`)
that would leave the profile making it without `operator.admin`, and the Control UI
Roles page asks who stays an administrator before it sets a default. The gateway owner
and shared-token connections are never under roles, so `openclaw config unset
gateway.roles.default` on the Gateway host always turns enforcement back off.
When a role change widens someone's access, their open connections reconnect to pick it up.
Each role controls access to other people's sessions,
agents available for session creation and agent runs, a maximum set of operator
scopes, and whether newly created sessions require sandboxing. It can also require
an access policy supplied by a plugin.

```json5
{
  gateway: {
    roles: {
      default: "guest",
      assignments: {
        byGithubLogin: { octocat: "maintainer" },
      },
      definitions: {
        maintainer: {
          sessions: { others: "write" },
          agents: ["roboclaw"],
          scopes: ["operator.read", "operator.write", "operator.approvals"],
        },
        guest: {
          sessions: { others: "invited" },
          agents: ["roboclaw"],
          scopes: ["operator.sessions.read", "operator.sessions.write"],
          sandbox: "required",
        },
      },
    },
  },
}
```

Administrators can also manage roles in the Control UI under **Settings → Team →
Roles**: create, duplicate, edit and delete definitions, choose the default
role, and assign people. Edits use `config.patch` against the loaded
configuration, so a concurrent change is reported instead of overwritten.

Use the administrator-scoped `users.setRole` Gateway method with
`{ profileId, role }` to assign a configured role while named-role enforcement is
enabled. Set `role: null` to clear an assignment, even when enforcement is disabled. Assignment changes immediately invalidate and close that profile's
active Gateway connections. Reconnecting applies the current role and scope
ceiling. A committed change still retires the previous access if returning the
result fails. An authorized self-downgrade receives its response before its
connection closes.

When the full `gateway` tool is available in chat, use `users.getRole` with an exact email alias or profile ID to inspect the assigned role, effective role, and source. An administrator can then use `users.setRole` with that profile ID and a configured role name, or an explicit `null` to clear the assignment and return to the mapped or default role. These actions use the requesting operator on the current Gateway, not a remote URL or token. A maintenance-only tool profile does not expose them.

The Control UI distinguishes a role ceiling from limited browser pairing. When
the authenticated role does not allow administrator access, **Settings > Profile > Your access**
explains that device approval cannot grant it and does not offer
**Request admin**. Ask a Gateway administrator to change the role if more access
is needed, then reconnect. A role that permits administrator access can still
request an upgrade for a pairing-limited browser; approval and RPC authorization
continue to check the current role.

The optional `hello-ok.auth.roleAllowsAdmin` field reports this ceiling for
presentation. Clients can ignore it; it does not grant access or change RPC
authorization.

Use `gateway.roles.assignments.byGithubLogin` to declare assignments before a
person's first login or share the same mapping across Gateways. Keys are GitHub
logins, matched case-insensitively after trimming; malformed logins and duplicate
normalized logins are rejected. Every mapped role must exist in `definitions`.
The mapping requires `gateway.roles.default`, even when the mapping is empty.
A valid explicit `users.setRole` assignment wins, followed by the mapping for the
profile's cached verified primary GitHub identity, then `gateway.roles.default`. Profiles without
a cached GitHub identity never match this mapping. Clearing an explicit assignment
with `role: null` exposes the configured mapping or default again.

`users.list` keeps `role` as the explicit assignment and reports `effectiveRole`
with `roleSource` (`"assigned"`, `"githubLogin"`, or `"default"`).
`gateway.roles.default` is optional and must name an existing definition when set.
A default enables role enforcement for all identified profiles. Without a default,
the catalog governs only current OpenClaw ID members through their canonical linked
profile, including that same person's ordinary trusted-proxy, HTTP, channel, and
background access. A stored identity link alone is not membership. Other people keep
the same authentication, scopes, attribution, and session access as a Gateway without
`roles`. `users.setRole` can still save a named assignment for them; it takes effect
only once a default turns enforcement on, which lets administrators be chosen first.
An enforced person with no resolvable role, or a role that grants no scopes, cannot
connect. An otherwise permitted connection with an empty device or header scope
ceiling may still connect for health and scope-upgrade recovery. The Control UI
explains the `OPERATOR_ACCESS_DENIED` detail. Clearing an assignment exposes any
configured GitHub mapping or default; it suspends access only when no such fallback
grants it. Owner devices retain owner authority. Device pairing still authenticates
the device; it does not override the person's role ceiling.

当插件必须确认该人员的当前访问权限时，将角色的可选 `accessPolicyPlugin` 设置为确切的插件 ID。例如，访客访问插件需要 `accessPolicyPlugin: "visitor-access"` 作为其受限默认角色。被拒绝的连接会收到 `OPERATOR_ACCESS_DENIED` 连接错误详细信息，Control UI 说明该帐户没有访问权限。该要求属于网关配置，并且在插件或其清单丢失、禁用、损坏或仍在启动时仍然强制执行。加载的插件必须返回该人的当前权限；另一个插件的策略无法满足要求。配置验证允许不可用的插件引用，因此网关仍然可以开始修复。没有这种绑定的独立员工角色和网关所有者保留其现有访问权限。恢复所需的插件以承认绑定的角色。删除或更改绑定可通过下述相同的实时角色策略更新来应用。

With live configuration reload enabled, edits to `gateway.roles` (including
GitHub login assignments) and
`gateway.auth.identityScopes` apply without restarting the Gateway. Existing
Gateway clients reconnect to receive the current scope ceiling, except for changes
confined to model policies as described below, project grants, and identity-scope edits that leave
an operator WebSocket login’s resolved grant set unchanged. Editing another login
or reordering the same scopes preserves that connection, its accepted runs, and
queued inputs. Changing its own resolved grants revokes retained and delegated
work; restoring the grant does not revive the original authority. Clients without
verified identities, node connections, HTTP requests, and plugin auth cookies do
not consume identity-scope grants and are unaffected by these edits. Pending handshakes and
mutations recheck the policy before acquiring authority;
already-admitted runs retain their normal completion and cancellation lifecycle,
including cancellation when their original access-policy grant expires or is revoked.
Temporary access-policy evaluation failures refuse the affected operation without
revoking accepted work, including restart recovery and subagent completions.
Completion delivery keeps its existing retry policy; definite denial or a changed
original grant still cancels retained work.

When `gateway.roles.default` is set, identity-authenticated operator connections do not
receive reusable device or bootstrap tokens: those tokens are not bound to a
person and could bypass the role ceiling. Device-token or bootstrap-token
authentication without a verified user identity is rejected for operator
Gateway connections and HTTP requests. Reconnect through the trusted proxy or
another supported verified identity, such as Tailscale. Node connections,
shared-secret/password access, and Gateways without named-role enforcement retain
their existing behavior.

对于其他人创建的会话，`sessions.others` 支持以下值：

- `"none"`：从列表和目标访问中隐藏外部会话，将会话级使用过滤为可见会话，并拒绝网关范围内的 `usage.cost`，因为其聚合可能包括隐藏会话。
- `"invited"`: shows foreign sessions only while the person is a session member.
  This applies to lists, direct links, search, history, and live session events,
  even with broad `operator.read` or `operator.write` scopes. Gateway-wide cost
  and meeting transcript archives remain unavailable because they can include
  hidden sessions.
- `"view"`：允许读取但不允许更改，即使会话以其他方式共享。
- `"suggest"`：允许查看和现有建议流程。
- `"write"`：允许参加国外会话。草案和隐身限制仍然有效。

A person always owns their own sessions. At `"none"`, explicit session membership
does not grant access to another person's sessions. Membership can raise `"invited"` or `"view"`
or `"suggest"` access for a specific session; `"write"` already permits participation
without membership. Connections holding `operator.admin` retain their
administrative session access.

Connection scopes and draft/incognito restrictions remain in force.

A collaborator whose role has `sessions.others: "invited"` and who holds a
session membership may only tighten that session's permission mode
(`read-only` < `guarded` < `workspace` < `full`). They cannot clear an explicit
override to Default; from an unset default, only `read-only` is provably tighter.
This restriction does not apply to the creator, administrators, or teammates
with role-wide `view`, `suggest`, or `write` access, even if they are also members.
Existing scope checks still apply: `full` and `sandboxMode` changes require
`operator.admin`. See [Session permission modes](/gateway/permission-modes).

The opt-in Participate policy adds `sessions.maxInvitedAccess` (`"read"`,
`"suggest"`, or `"send"`) only to roles with `sessions.others: "invited"`.
Its per-session resolver uses the lower of the stored invitation level and this
ceiling, treating an unspecified invitation level as `"read"`. Omitting the field
preserves existing membership behavior. A `"send"` invitation permits bounded
participation with a session-read scope, not general operator write authority.

Set `sessions.invitedPermission` on an invited-session role to choose `read-only`,
`guarded`, `workspace` (default), or `full`. Each input captures the lower of this
ceiling and the session's permission mode. Read-only also denies file mutations;
guarded uses human approval, workspace uses the command reviewer, and full removes
the participation-specific exec ceiling. Session, model, host, and tool restrictions
still apply. File tools remain contained to the session root in every mode. Shell
execution is not an OS filesystem sandbox; isolate untrusted programs separately.
Human approvals remain creator/admin-only, and the participant cannot grant them.
Queued and recovered inputs retain the captured ceiling; policy changes may narrow
it but never widen it. Stored inputs predating this field retain guarded authority.

On a role with `maxInvitedAccess`, `sandbox: "required"` governs sessions the
role creates or owns. Admitted send-level participation in another person's
session uses that session's sandbox settings plus the captured participant
ceiling. Invited members may read that session's workspace at their granted
level. The role's own unsandboxed sessions remain blocked; roles without this
opt-in keep the existing sandbox requirement for all sessions.

Set `sessions.invitedTools` to replace the participant tool defaults, or
`sessions.invitedAlsoAllow` to add to them. Both require `maxInvitedAccess` and
`sessions.others: "invited"`. Configuring both fields is an error, even if either
list is empty. With neither field set, the defaults are:
`read`, `write`, `edit`, `apply_patch`, `ls`, `exec`, `process`, `sessions_spawn`,
`sessions_yield`, `github_publish`, `skills_search`, `skills_read`, `web_search`,
`web_fetch`, `tool_search`, `tool_describe`, `dispatch_action`, `view_image`, and
`progress_card`. `invitedTools: []` permits no tools; `invitedAlsoAllow: []` keeps
the defaults.

For example, replace a role's participant tools with file reads and discovery:

```json5 validate=false
{
  sessions: {
    others: "invited",
    maxInvitedAccess: "send",
    invitedTools: ["read", "ls", "tool_search", "tool_describe", "dispatch_action"],
  },
}
```

Or keep the defaults and add browser access:

```json5 validate=false
{
  sessions: {
    others: "invited",
    maxInvitedAccess: "send",
    invitedAlsoAllow: ["browser"],
  },
}
```

Both lists use ordinary tool-policy names, groups, and wildcards. Core, plugin,
and MCP tools are eligible when otherwise offered and authorized; there is no
fixed upper allowlist. Agent tool policy and each tool's authorization checks
still apply. Listing a tool does not make an unavailable or agent-denied tool
available. The `openclaw` tool is always denied, and participants cannot mutate
Gateway configuration, roles, or membership, or restart the Gateway, even with
`"*"`. This includes installing, uninstalling, enabling, or disabling plugins,
which change Gateway configuration. Plugin reload is also denied because it can
approve new plugin capabilities. Tool policy belongs to the role, not the individual invitation. To give one
person a different tool policy, duplicate the role and assign that person to it.

Participant skill tools read only installed skills eligible for that agent, including
text companions bounded to each skill directory. `invitedTools` can remove these
tools; enabling them does not expand the file tools' session root. Participant exec
starts only in directories whose real paths are within that root, including for
children. This constrains the starting directory, not command arguments or later
filesystem access by the command; it is not an operating-system sandbox.

Participant `sessions_spawn` calls create only hidden, same-agent, Gateway-local
OpenClaw children. They cannot change the original root through `cwd`, projects,
worktrees, thread binding, visible sessions, worker placement, ACP, or CLI runtimes.
Every child and descendant retains the original invitation, creator, incarnation,
root, tool ceiling, and permission ceiling. Each new child turn or private completion
rechecks that original invitation and the participant's current role. An admin
sending a new input to the child cannot replace its original participant source.
The parent's independent turns do not acquire the child's ceiling. Child exec
approvals require the original session creator, not an assignee, participant, or
unrelated administrator. Process tools expose only the child's own process scope.

Removing or reducing membership blocks new child work and completion admission.
There is no invitation epoch: reinviting the same person may admit a retained child
under the intersection of its stored ceiling and the current invitation. Missing
child rows or source bindings never restore owner authority. The retained spawn
record can require current completion custody; it cannot reconstruct that custody
or serve as a second restart mechanism.

Include the discovery tools when the participant needs deferred tools. Explicitly
allowing tools delegates the agent's or Gateway's capabilities intentionally.
Existing role and scope checks use the admitted participant, not the session
creator. Plugin JavaScript, MCP servers, desktop access, and channel credentials
may use agent-owned or shared resources; the participant tool list does not
sandbox them.

The Gateway captures the resolved tool list on each accepted input and preserves
it across queueing and restart. Re-admission intersects the retained and current
policies as independent restrictions: a tool must satisfy both, including when
they contain groups or wildcards. A wider role policy applies to newly submitted
inputs, not retained work. Participant turns require Gateway-local **OpenClaw**
execution, not a native/CLI harness or remote worker. Allowing `exec` never disables
the admitted permission ceiling, host approval requirements, sandbox policy, or
file-tool containment.

### Retained participant work

Participation is part of the admitted operator run authority, not a separate
execution option. The original input captures a bound invitation with the person's
profile, source agent and session, session incarnation, creator, root, permission,
and tool restrictions. Native execution, tools, approvals, and compaction consume
that admitted authority.

Queued inputs, scheduled work, and supported restart continuations retain the
same strict operator recovery source. Participant snapshots use version 2 and
include the bound invitation. Ordinary operator sources keep their existing
unversioned snapshot shape, size limits, approval behavior, and recovery rules;
no invitation is required for ordinary sessions or automations.

Children store an immutable delegated operator source in their private session
state. This is a restriction, not a grant: every new admission restores the
original person's current authority and rechecks the original invitation.
Recovery refuses changed source agents, session incarnations, creators, or roots.
Missing or oversized participant sources cannot become source-less owner or
System work. Sources are bounded; overflow is refused rather than truncating
policy intersections.

Removing membership or reducing it below `send` prevents new participant
admissions. Re-adding `send` may admit a future scheduled occurrence under its
retained ceiling; it does not revive cancelled queued input. Narrowing the same
role's invitation tools or permission narrows retained work. Widening those
fields does not widen work already accepted. Named-role reassignment and other
operator-policy changes retain their existing source invalidation rules.

Graceful restart uses the existing queued-input, scheduled-occurrence, and root
resume owners. A root resume retains the interrupted requester's source, not the
session owner's. Persisted child completion records alone do not authorize replay:
unsupported child/completion recovery remains non-executing until a supported
owner admits new work. Durable context-engine maintenance privately retains and
re-admits the participant source before native compaction; it does not expose
that source to context-engine plugins.

To enable invitation-only discovery, set the guest role's `sessions.others` to
`"invited"` after upgrading. Existing role definitions keep their current behavior.
Assign the intended profiles to that role, then reconnect them. The creator or an
admin can add members directly or select a human @mention in an ordinary chat.
The committed message grants membership to recipients with `"invited"` access.
Removing a member revokes access; replaying the old message cannot regrant it.

Explicitly published sessions remain readable through their sanitized public
transcript links. Public access does not grant membership or expose raw history,
tools, or files. **Shared** visibility alone does not make a session public.

设置 `agents: "*"` 以允许会话创建和代理在每个代理上运行，列出代理 ID 以仅允许这些代理，或使用空数组禁止两者。当运行针对已存在的会话时，白名单也适用。代理发现和 Control UI 代理选择器仅显示呼叫者角色允许的代理。空的白名单会返回空的代理名册；网关的会话路由所有权保持不变。发现不会授予或撤销对现有会话的访问权限：角色的单独会话读取策略仍然控制调用者可以读取哪些会话。 Control UI 在加载或重新连接后等待实时代理名册，因此较旧的浏览器名册无法恢复当前角色排除的代理。

<a id="project-grants" />

Set a role's optional `projects` to registry project IDs, or `"*"` for every
registered project, to share private repositories with a role that lacks
`operator.write`. Granted projects are added to the public-repository access
described under [Method scope is only the first gate](#method-scope-is-only-the-first-gate);
omitting the field keeps that behavior unchanged, and callers with
`operator.write` already reach every project. A granted project appears in
`projects.list` and can be opened with `sessions.create`, native background
spawns, and inherited child checkouts. When the grant is the only reason a
caller can use a project, the Gateway always creates an isolated managed
worktree, even if the request asks for the current checkout. Grants do not
extend folder browsing, `cwd`, `projectGitUrl`, or `projects.searchRemote`.
Unknown or removed project IDs are ignored. Grant edits apply to the next
request without reconnecting clients or stopping runs: background runs read the
driving person's current grant when they spawn or inherit a checkout. Removing a
grant denies new sessions, spawns, and inherited checkouts; existing checkouts
are kept.
Agent-workspace projects remain governed by `agents`.

```json5
{
  gateway: {
    roles: {
      definitions: {
        guest: {
          sessions: { others: "invited" },
          agents: ["roboclaw"],
          scopes: ["operator.sessions.read", "operator.sessions.write"],
          projects: ["handbook"], // or "*" for every registered project
        },
      },
    },
  },
}
```

### Session approvals

When access comes from a session invitation (`sessions.others: "invited"` plus
membership), a noncreator collaborator can list, inspect, and resolve only
approvals raised by their own authenticated profile. The same restriction covers
approval events and notifications. Unattributed approvals do not qualify as
that invitee's own requests.

This is an additional restriction, not an approval grant. Existing approval
scopes and reviewer/device bindings remain required. Creators, administrators,
role-wide teammates, and legacy device-based approvers keep their existing
behavior; session membership alone does not activate the restriction. The
resolved Gateway profile role determines invitation access, independently of
sign-in transport.

### OpenClaw ID member roles

OpenClaw ID identifies the member's linked Gateway profile. That profile's effective
role is the single authority across OpenClaw ID, trusted proxy, Tailscale, and other
identified sign-in routes. Invite approval assigns the invite's role to the profile.
An owner or an `operator.admin` administrator can change it with `users.setRole`,
including from **Settings → Team → Roles**. The membership role is a display label: Discovery and Access
publish the current profile role, not a separate permission ceiling.

On upgrade, the Gateway imports each existing member's membership role into an
unassigned profile once. Existing explicit assignments are preserved. The import
also updates saved automation and recovery sources whose captured membership policy
matches the imported definition, without widening their captured grants. A persisted
per-member migration marker prevents later starts or admissions from restoring a
cleared assignment. Removing and inviting a member again assigns the new invite's
role. Role changes immediately disconnect the person's connections, including
tunnels, and revoke their active runs, queued input, child runs, and resumed runs.
An individual request already admitted may finish. Automations and other fresh
starts recheck their saved source before running. Owner-device authority is unchanged.

Enabling OpenClaw ID, or starting a Gateway with it enabled, installs missing
`admin`, `operator`, `viewer`, and `guest` presets. Existing definitions, defaults, and assignments
are preserved. Installing presets rewrites the config file as JSON through the
standard config writer and removes JSON5 comments. Startup installs them before
publishing runtime policy, even with `gateway.reload.mode: "off"`. A saved
activation that cannot apply at runtime is reported in OpenClaw ID service status
with a request to restart the Gateway.

The admin preset grants `operator.admin` with all agents and writable shared sessions;
it is assigned to nobody until an administrator chooses who gets it. The operator preset grants read, write, approvals, questions, and
talk scopes with all agents and writable shared sessions. The viewer preset
allows all agents and viewable shared sessions but grants only
`operator.sessions.read`: conversation browsing, not logs, `users.list`, or general
Gateway diagnostics. The guest preset grants `operator.sessions.read` and `operator.sessions.write`,
all agents, `sandbox: "required"`, and other people's sessions only when invited,
up to Send (`maxInvitedAccess: "send"`). Operator remains the default
invite role. These are editable definitions; custom member roles may
include `operator.admin` and pairing scopes with no built-in ceiling.

A member granted `operator.admin` is a Gateway administrator, not the shared Gateway
owner. Through that member connection they can edit Gateway config, role definitions,
and the OpenClaw ID enable/disable switch; manage profiles, model accounts, devices,
nodes, plugins, secrets, approvals, automations, sessions, and environments; and use
the administrator update and restart APIs. The assigned profile role supplies that authority. Their own profile remains the actor, and the Control UI does not
show a limited-access notice for an administrator grant. Existing per-feature
requirements, including agent and sandbox restrictions, still apply.

Membership changes, invitations, approvals of members or owner devices, and node
admission still require an authorized owner-device signature. The owner roster and
Discovery publication remain owner-device surfaces. Root/recovery ceremonies remain
local-owner operations: editing the OpenClaw ID config switch does not implement
remote linking or the remote **Make reachable** flow. Administrator scope is not an
owner signing key.

Queued GitHub publication retains the initiating member device's attested membership
source and checks it again before later writes, including after recovery. Removal,
role changes, or a definition that no longer permits the request stop later writes;
a new access-policy requirement cannot replace the original grant. Every member uses
the same profile-role resolution, including nonadministrator members.

After upgrading, historical publication requests with neither a recorded membership
principal nor an authentication source are refused if the requester's profile has
an OpenClaw ID identity. This includes linked owners and people who queued the
request through another sign-in: the original sign-in cannot be inferred from the
profile. This one-time refusal affects requests in flight across the upgrade;
request publication again. A recorded membership principal attests the request even
without an authentication source. Retries retain the accepted principal and source
rather than adopting the later invocation's authority.

A member's sandbox requirement comes from their profile role definition, even when
`gateway.roles.default` is absent. New sessions record that requirement before execution;
forks, checkpoint branches, delegated children, and authorized cron and recovery
work retain that requirement. Their sessions' exec and file tools run in a
per-person sandbox. **Access** warns when an invite's role requires sandboxing
but the configured Docker or Podman backend is unavailable; set up
[sandboxing](/gateway/sandboxing) for those tools. Before inviting someone you do
not trust with the machine, review the [sandbox exclusions](/gateway/operator-scopes#sandbox-exclusions):
select the QuickJS Code Mode executor, exclude CLI backends with the role's
`modelPolicy`, and keep such roles off worker profiles. Direct paired-node
commands require separate scope and node-policy restrictions; the stock guest
preset does not grant `operator.write` or `operator.admin`.

Missing role definitions deny member admission across WebSocket, HTTP, the tunnel
API, and retained/recovered work. Definition changes apply through config reload;
removed permissions cannot survive in a connected member or its retained work.
With OpenClaw ID enabled and a role catalog present, `openclaw doctor` checks the
local claw record even when the Gateway is stopped. It reports missing member
definitions, missing presets, and unavailable Docker or Podman backends needed
by members or the named default. Its preset repair requires confirmation (or
`--fix`/`--yes`), preserves existing definitions, and never sets a default or
assignments. Doctor also warns when stored profile assignments have no effect
because the named default is absent.

Owner-device and node authority is independent of member definitions. See
[OpenClaw ID remote access](/concepts/experimental-features#member-roles).

### Access program grants

Execution capabilities follow the initiating operator's live authority, including
in child runs, retries, and recovery. An operator admitted with `operator.admin`
can use eligible Access programs without enumerating each execution mode when the
role omits `accessPrograms`. This does not expand permitted agents, models, account
access, tools, sandbox access, or authority for external actions.

An explicit `accessPrograms.cyber` list is a ceiling, including for administrators.
Use an empty list to permit Standard only. For operators without `operator.admin`,
Standard needs no additional grant, and Blue and Red each require an entry:

```json5 validate=false
// Inside gateway.roles.definitions.maintainer
accessPrograms: { cyber: ["daybreak_blue", "daybreak_red"] },
```

For restricted operators, omitting the field permits neither Blue nor Red. Granting
Red does not grant Blue, or vice versa. The person's effective role supplies these
grants through the same explicit assignment, GitHub mapping, and default-role
rules described above; there is no separate per-person Access assignment.

These ceilings are independent of `modelPolicy`: an unrestricted model list, model
wildcards, or the old Daybreak model aliases do not grant Access to restricted
operators. Internal runtime or adapter scopes cannot elevate the original operator.
The selected model still needs model permission. The exact
provider account and runtime must also advertise the program; provider metadata
is capability evidence, never an RBAC grant. Catalog choices show only the
intersection, and direct mutations and execution enforce it server-side.

With live reload enabled, changing these grants retires the role's existing
source authority. Queued, retained, and recovered work cannot reuse a removed
grant, and restoring it does not revive revoked authority. New admission is
required. An unset-selection cyber fallback can retry with Blue only when both
the role and provider permit Blue; an explicit Standard selection never escalates.

System/shared-secret use and deployments without `gateway.roles.default` keep their existing non-RBAC
behavior and provider capability checks. This is not a bypass available to a
role-governed person.

Native runtimes must support exact host-owned dispatch enforcement when a named role restricts either models or Access programs. An unrestricted model list alone does not disable Access enforcement. Incompatible runtimes fail before inference.

### Model policy

设置角色的可选 `modelPolicy` 以限制其请求使用的模型：

```json5 validate=false
// Inside gateway.roles.definitions.guest
modelPolicy: {
  sourceAgent: "shared-agent",
  deny: ["provider/restricted-*"],
}
```

如果没有 `allow` 覆盖，策略将按顺序遵循代理配置的主要模型和后备模型。省略 `sourceAgent` 使用配置的系统或默认代理，或唯一代理。没有此类所有者的多代理网关必须指定源代理。这会读取现有的代理配置；它不会复制模型列表或授予对每个已安装模型的访问权限。

使用 `allow` 集中替换允许的集合，并使用 `deny` 从任一来源排除模型。空的 `allow: []` 会拒绝所有模型。这两个列表都接受精确的 `provider/model` 引用、源代理模型设置中的别名以及尾随通配符（例如 `provider/*`、`provider/family/*` 或 `provider/restricted-*`）。其他通配符展示位置将被拒绝。排除与已解析的身份匹配，因此别名无法绕过它们，并且系列前缀也会排除新配置的系列成员。

角色政策是一个额外的上限。现有的代理规则仍然控制手动模型选择。默认可以使用目标代理已手动或通过其配置的主链和后备链允许的第一个允许的源模型。在准备提供者之前自动重试该链接的过滤器；空的允许结果返回错误而不是扩大访问范围。

启用配置重新加载后，当配置事务提交时，编辑仅限于现有角色的 `modelPolicy` 设置，无需重新启动网关或重新连接其客户端。其他角色更改会热应用并重新连接具有当前权限的客户端，包括与模型策略编辑结合使用时。禁用配置重新加载将使当前策略保持活动状态，直到配置应用程序恢复为止。

原始角色上限遵循排队工作和子运行。接受的作品必须满足其原始模型上限和当前政策。删除一个源模型会取消其活动模型请求并阻止以后使用它的调用，而仍然允许的同级模型和不相关的工作保留其权限。新请求使用更新的源选择。直接模型请求、标题预览和用户调用的模型完成或决策工具应用相同的策略。交互式插件运行时尝试必须先验证确切的模型策略执行，然后才能执行受限请求，无论谁提供其凭据。目前内置的 OpenClaw 运行时支持这些尝试；未经认证的插件运行时（包括 Codex）会拒绝它们并出现兼容运行时错误。添加策略还会取消在没有策略的情况下开始的未经认证的工作，包括其前台轮结束后保留​​的工作。外部选择的模型不会确定本机运行时实际使用哪个模型。孤立的仅提示完成保持其单独的精确路线合同，并通过完成和清理绑定选定的模型。

Progress narration uses the turn's role: execution skips utility models the role
refuses, and a role that refuses every utility model gets no narration. Session
observer digests use the session owner's role, resolved once when a run's
observation starts. An owner role that refuses every utility model or excludes
the agent turns observation off for that run. A session whose owner profile was
deleted, or that has no assigned human owner or authenticated profile creator, is
observed on Gateway service authority. Automatically generated session and thread
titles, operator-configured inbound media preprocessing, and host-owned execution
approval keep their existing service authority. Omitting `modelPolicy` preserves
the role's existing model access, and shared-secret System access is unchanged.

Activity recaps use the owning agent's utility route under the session's assigned
human owner's model policy, or its authenticated profile creator's policy when
there is no assigned human owner. Historical profile aliases resolve to the current
canonical profile before policy is bound. The Gateway checks committed policy before provider
requests, including retries and fallbacks; denied or revoked work is skipped with
a logged reason and retains the previous recap. Requesting a refresh still requires
session write access and never substitutes the viewer's model permissions for the
session owner's. Assigning a task to an agent or the system does not remove its
authenticated creator's policy. Sessions without an assigned human owner or
authenticated profile creator retain Gateway service authority. Cron, subagent,
and incognito sessions do not generate recaps. Disabling the owning agent's utility
routing stops all its recap generation. See [Activity tab](/web/control-ui/settings#activity-tab).

当合格的本机挂钩被禁用或不可用时，没有模型策略的本机 Codex 工作人员的归因情况有限：先前接受的与其他工作混合的不受限制的输入可以在其发送者失去授权或受到限制后在接收者的有效权限下继续。直接和其他明确约束的作品仍然会被撤销。请参阅 [native 模型策略边界](/plugins/codex-harness/routing#operator-role-model-permissions)。访客访问需要明确的模型策略；其 Codex 运行需要合格的集成。

The optional `sandbox` policy defaults to `"inherit"`, which keeps the agent's
configured sandbox mode. Set `sandbox: "required"` to require a sandbox for the
exec and file tools in every new session created by an authenticated person with
that role, even when the agent's sandbox mode is `"off"`. The example lets
maintainers use host execution on `roboclaw` while guest-created sessions on the
same agent use a per-person sandbox for those tools.

每个经过身份验证的会话创建者所需的沙箱都是隔离的，而不仅仅是每个代理或每个会话。使用同一代理的不同来宾会收到单独的沙箱环境和工作区。同一来宾创建的多个会话会重复使用该来宾的环境和工作区。无论配置的沙箱范围如何，每个来宾的边界都适用。如果代理配置了 `workspaceAccess: "rw"`，则 OpenClaw 会减少对角色所需会话的 `"ro"` 的访问，并记录 `agent/sandbox` 警告，从而防止共享代理工作区成为来宾之间的可写桥。维护者会话和其他没有角色所需沙箱的会话将保留其配置的范围和工作区访问权限。

A role may require a sandbox before sandboxing is set up, but the Gateway refuses
to grant it until that sandbox can start. Creating an OpenClaw ID invite for the
role, or changing a member to it, fails with `sandbox_unavailable` unless every
agent the role can use has a reachable Docker or Podman backend and its sandbox
image. The **Access** page runs the same check when it loads: unready roles are
disabled in the role pickers, and **Ask OpenClaw to set it up** starts a chat
beside the page where your default agent sets up the sandbox it reports
missing. Choose **Check again** when it is done. Backends the Gateway cannot check, such as SSH or plugin backends, do not
block. Existing members keep their role; `openclaw doctor` reports a missing
engine or image for them and offers to build the default image.

网关在新会话首次运行之前记录经过身份验证的创建者及其沙箱要求，包括聊天、OpenAI- 兼容的 HTTP 端点、Talk、恢复、分叉、检查点分支、cron、出站消息和生成的子项。即使在角色更改后，委派的子工作也会继承所需父项的原始创建者和沙箱策略。另一个人请求的恢复和分支使用该人自己的角色而不是源会话的策略。

所需的创作出处是不可变的。角色更改、共享、参与、`sessions.patch`、整个条目替换、遗留导入和标准化密钥修复无法删除或替换现有的所需印章。被阻止的持久覆盖会发出 `session-sqlite` 警告。使用 [`openclaw logs --follow`](/cli/logs) 检查它们。现有的未标记会话和创建者不需要沙箱的新会话将保留其现有行为。

Session-run admission rejects a target lacking the required sandbox stamp, even
when the requester is explicitly invited. For a required session's exec and file
tools, an unavailable sandbox backend or failed provisioning is an error, not a
fallback to the Gateway or a node. `/elevated`, `exec` host overrides, and
configured host targets do not bypass that exec-tool policy. This is not a
restriction on every execution path available to the role.

默认情况下，代理的托管 GitHub 身份不会注入沙盒执行中：`GH_CONFIG_DIR` 不存在，并且 `GH_TOKEN` 和 `GITHUB_TOKEN` 为空。管理员可以设置 `agents.entries.<id>.tools.github.allowInSandbox: true` 以将该代理的托管身份公开给其自己的 Docker 或 Podman 沙箱，包括每个创建者隔离的角色所需的沙箱。该配置文件以只读方式安装在 `/openclaw/github` 处；沙盒命令接收托管令牌和 Git 作者。有效的 `"shared"` 范围拒绝此注入并记录命名代理的警告。 `openclaw security audit` 对每个选择加入的代理发出警告。有关凭证边界和后端要求，请参阅 [GitHub Identity](/gateway/config-tools/github-identity#sandbox-opt-in)。

<a id="sandbox-exclusions" />

A required sandbox contains the session's exec and file tools, not the whole
Gateway host. It does not
contain these paths, so configure them before admitting people you do not trust
with the Gateway host:

- 默认 `node` 执行器下的 Code 模式在 Gateway 进程中运行单元。使用[QuickJS执行器](/tools/code-mode/executors#choose-an-executor)。
- [CLI 后端](/gateway/cli-backends)（例如Claude CLI）在网关主机上拥有其本机工具和沙箱。使用角色的 `modelPolicy` 排除它们。
- A role that also grants `operator.write` or `operator.admin` can call
  `node.invoke`, for example `system.run`, directly on a paired node without a
  session. A sandbox requirement does not contain that path; node command policy
  and approvals still apply. The stock OpenClaw ID guest preset lacks those scopes.
- 无论 `allowInSandbox` 为何，`worker-turn` 云工作人员都会收到代理的共享 GitHub 身份。让受限制的人员远离员工档案。
- `sessions.others: "view"` 公开来自每个代理的完整共享记录，包括工具输出。将敏感工作保留在草稿会话中。
- Gateway 代理的 GitHub 发布使用共享帐户。请参阅 [Workflow 和 CI 更改 ](/gateway/config-tools/github-identity#workflow-and-ci-changes) 了解拉取请求工作流程可以运行的内容。

该角色的 `scopes` 列表限制了通过连接身份验证、身份授予、配对、范围升级和经过身份验证的可信代理 HTTP 请求授予的范围。上限使用正常范围含义：`operator.admin` 允许每个运算符范围，`operator.write` 允许 `operator.read` 和 `operator.talk`。它仅过滤现有的补助金。它无法添加连接尚未接收到的范围。上限与能力相交叉，包括更广泛的拨款所暗示的能力。缩小为只读角色的写入授权保留 `operator.read`；仅管理权限缩小为写入角色，保留 `operator.write`。该角色无法授予原始凭据不允许的功能，并且空的授予或角色仍为空。

会话读取和组织使用上次成功应用的角色配置。被拒绝的配置重新加载会使这些权限保持不变。

这包括插件 HTTP 请求和 WebSocket 升级：没有范围标头，普通网关验证的插件路由仅以 `operator.write` 开头，然后应用角色上限。因此，只读角色在该路径上保留 `operator.read`，而空角色不接收运行时作用域。 Control UI 插件授权在签名的 cookie 中携带经过身份验证的配置文件。启用角色时，插件 HTTP 请求重新应用配置文件的当前角色上限并在没有匹配的持久身份的情况下拒绝授予。仅当该角色应保留管理连接权限时，才显式包含 `operator.admin`。

[ 主体绑定远程入口](/plugins/sdk-gateway-ingress) 使用与绑定人员当前角色相交的单独插件批准的上限。 **读+写**使用`operator.read`和`operator.write`； **Full** 使用 `operator.admin`，其含义仍然受到角色的限制。因此，只读角色的 Full 会产生读取访问权限，而空角色或授权仍为空。相同的确切有效范围适用于远程 UI 和授权绑定网关 RPC：身份授权和管理插件调用者都不会添加权限。角色或个人资料的变化会影响现有的委派工作。 Ingress 永远不会颁发可重用的设备令牌，并且设备范围升级无法扩大其授权上限。

An administrator-attested [channel identity link](/concepts/user-model#channel-identity-links)
also lets a sender inherit channel-owner authority from their effective role's
`operator.admin` scope. This does not require an additional identity-scope grant.
When named-role enforcement is off, channel ownership uses a matching administrative
identity-scope grant instead. Connection scope grants and ceilings are unchanged.

命名角色适用于经过身份验证的持久配置文件及其经过证明的通道身份。它们在一个受信任的网关域内组织协作，并且在需要敌对租户隔离时不会替换单独的网关。诊断审核方法（包括 `audit.run.inspect`）保留共享域 `operator.read` 表面，并且不会按会话角色进行过滤。同样，`operator.write` 仍然授权网关范围的操作，例如工具调用、普通节点命令中继和其他写入范围的控制平面操作。会话限制不会将该范围转变为每个人的隔离边界。当相互不信任的人不得共享诊断或控制平面写入权限时，请使用单独的网关。

## <a id="identity-scope-grants"></a> 身份范围授权

`gateway.auth.identityScopes` 向来自 trusted-proxy auth 或 Tailscale WhoIs 的已验证用户身份授予操作员范围：

```json5
{
  gateway: {
    auth: {
      identityScopes: {
        "admin@example.com": ["operator.admin"],
        "operator@example.com": ["operator.read", "operator.write"],
      },
    },
  },
}
```

密钥是经过验证的代理身份或 Tailscale WhoIs 登录。电子邮件密钥匹配时不区分大小写。非电子邮件身份完全匹配。配置验证拒绝上述封闭集之外的范围名称。

连接权限按以下顺序解析：

1. 对于可信代理 Control UI 连接，`x-openclaw-scopes` 首先限制设备注册或升级请求。然后设备授权建立持久范围。无设备会话不贡献任何自我声明的范围。
2. OpenClaw 将匹配的服务器端身份授权与这些范围合并。
3. OpenClaw applies `x-openclaw-scopes` to the final union as the session cap.
   An absent header means no cap. A present-but-empty header yields no scopes.
   The intersection honors scope implications: an `operator.write` grant with
   an `operator.read` cap yields only `operator.read`.
4. 如果经过身份验证的配置文件具有有效的指定操作员角色，则 OpenClaw 会将结果与该角色的配置范围上限相交。

结果用于 `hello.auth.scopes` 和网关方法授权。身份授予仅限于会话：它们不会创建或修改配对记录或请求设备范围升级。令牌、密码和无身份验证连接不携带经过验证的身份，也不会收到任何授权。身份授予仅适用于 `operator`-role 连接。 `node`-role 连接永远不会收到它们。

## <a id="method-scope-is-only-the-first-gate"></a> 方法作用域只是第一道关卡

每个网关 RPC 都有一个最小权限方法范围，用于决定请求是否到达其处理程序。参数感知方法在分派之前派生该范围，因此授权失败有一个标准的结构化响应：

- `agent` 对于普通回合需要 `operator.write`，对于 `/new` 或 `/reset` 会话生命周期命令需要 `operator.admin`。
- `node.invoke` 对于普通中继命令需要 `operator.write`，而在将 `browser.proxy`、`browser.proxy.upload.v1`、`fs.listDir` 或 `terminal.upload` 中继到节点时需要 `operator.admin`。
- 顶级 `fs.listDir` RPC 需要 `operator.write` 用于网关主机请求，而当 `nodeId` 以节点为目标时则需要 `operator.admin`。其处理程序限制非管理网关主机浏览已配置的代理工作区。
- `plugins.sessionAction` 需要在所选操作的 `requiredScopes` 中声明的每个范围。省略或空列表默认​​为 `operator.write`。 `operator.write` 满足 `operator.read` 和 `operator.talk`。其他范围需要完全匹配，或 `operator.admin`。
- `sessions.create` accepts `operator.sessions.write` for ordinary own-session
  creation, including a `projectId`, or the broader `operator.write` scope.
  Existing device folders (`deviceFolder: { deviceId, path }`) require the broader
  `operator.write` scope, a connected session host advertising folder support, and
  node-local consent through `nodeHost.workerRuns.folders`. They do not grant
  arbitrary node execution, but the selected folder becomes the session's
  workspace root. If you rely on `tools.fs.workspaceOnly` or exec restrictions to
  contain `operator.write` sessions, also set `nodeHost.workerRuns.folders` on the
  device. Incognito sessions and any `execNode` request require
  `operator.admin`.
  For non-admin callers, the handler limits `cwd` to configured agent
  workspaces. `projectId` cannot be combined with `cwd` or `execNode`.
  `projectGitUrl` (clone or reuse a repository by URL with the Gateway's GitHub
  identity) requires `operator.write`.
- Callers without `operator.write` (for example the `guest` and `contributor`
  roles) only see and open agent-workspace projects, registry projects whose
  origin is a public GitHub repository on the configured host, and registry
  projects granted by their current role's `projects` field (see
  [Project grants](#project-grants)). Other GitHub `private` and Enterprise
  `internal` repositories, non-GitHub origins, and failed or rate-limited
  visibility lookups are hidden. This applies to
  `projects.list` (projects, recents; the default repository is write-only),
  `projects.checkoutOptions`, project skills in `commands.list`,
  `sessions.create` with `projectId`, native background spawns with
  `projectId`, and children that inherit their parent's checkout, which check
  the child's requester. Discovery caches visibility for up to 10 minutes;
  creating a session or child asks GitHub again. Existing checkouts are kept.
- `projects.searchRemote` and `worktrees.list` need `operator.write`;
  worktree listings include every session's paths, repository roots, and branches.
- `environments.list` needs `operator.read` for plain inventory and
  `operator.write` when `runtimeId` requests runtime-specific command eligibility.
  Session placement methods derive
  their scope from the requested target before schema validation:
  `sessions.dispatch` needs `operator.write` for explicit `deviceId`, `autoDevice`,
  or `profileId`. Cloud profile dispatch additionally requires an administrator
  or a current role’s `workerProfiles` grant for the session’s verified creator.
  Setup remains administrator-only. A target-less
  `cloudWorkers.projectProfiles` lookup requires `operator.admin`. `sessions.move` needs `operator.write`
  for Gateway or device targets and `operator.admin` for profile targets.
  `abandonSource: true` remains `operator.write` but is schema-valid only with
  a Gateway target and runtime-valid only for an exact offline device source.
  `sessions.reclaim` remains `operator.write`. Malformed dispatch params or a
  malformed move target use `operator.write` so the handler can return the
  precise schema error. All three methods retain session ownership,
  participation, and commit-time revalidation fences. `operator.read` alone
  cannot start, stop, or move a session. Cloud profile setup and configuration,
  pairing and Connect machine, raw `environments.create` or
  `environments.destroy`, incognito sessions, direct `execNode` execution, and
  arbitrary host or node paths remain `operator.admin`.
- `worktrees.branches` 需要 `operator.write`。它的处理程序将非管理调用者限制为工作区包含的路径或注册的项目根。其他主机路径需要 `operator.admin`。
- `talk.config` 需要 `operator.read`。 `includeSecrets: true` 还需要 `operator.talk.secrets`。
- `talk.client.*`、`talk.session.*`、`talk.speak` 和 `talk.mode` 需要 `operator.talk`（或兼容的更宽泛作用域 `operator.write`）。
- `sessions.patch` 和 `sessions.patchMany` 在组织字段上接受 `operator.sessions.write`，在拥有的会话上接受 `model`、`agentRuntime`、思维级别、快速模式和非完全权限模式。元数据补丁需要现有的自有会话；他们不能索取未使用的密钥。 Broad `operator.write` 保留其现有会话访问权限。完全权限模式、沙箱更改、本机运行时同意以及特权或未知字段需要 `operator.admin`。运行时可用性和沙箱检查仍然适用。将选定的模型保留为配置的代理默认值仅适用于管理员。
- 对于具有受支持字段的仅存档请求，`sessions.delete` 需要 `operator.write`，否则需要 `operator.admin`。两个会话范围都不允许删除。
- `session.typing` accepts `operator.sessions.write` for draft previews in the
  authenticated creator’s own session, or broader `operator.write` access under
  the existing participation policy. Read-only access cannot publish typing;
  session visibility and current authority are checked again before a delayed
  preview is delivered.
- `session.reactions.list` 接受 `operator.sessions.read` 或更广泛的读取访问权限，并需要当前会​​话可见性。 `session.reactions.set` 需要 `operator.write`、已识别的作者以及在会话中发送或建议的权限。仅查看操作员角色无法做出反应。

项目 RPC 使用以下范围：

| 方法                                 | 所需范围和附加门                                                                                            |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `projects.list`                        | `operator.sessions.read` or broader read access receives project names and optional read-safe `repositoryIdentity` (`org/repo`); only callers satisfying `operator.write` receive `repoRoot` and `originUrl`. |
| `projects.add`                         | `operator.write` 和 `controlPlaneWrite` 方法标志。                                                                     |
| `projects.register`, `projects.remove` | `operator.admin`.                                                                                                                                                                                             |
| `projects.rename`                      | `operator.admin`. Renames a registered or cloned project; agent-workspace projects are rejected.                                                                                                              |
| `projects.searchRemote`                | `operator.read`.                                                                                                                                                                                              |

`repositoryIdentity` describes only an already discoverable project, not a clone
URL or permission to read private repository content. Origins outside the
configured GitHub host or unsupported clone forms omit it. Remote search,
repository reads, and publication retain their existing access checks.

一些处理程序随后会根据正在批准或修改的具体对象应用更严格的检查：

- `device.pair.approve` 在具备 `operator.pairing` 时可达，但批准一个 operator 设备时，只能铸造或保留调用方已经持有的作用域。
- `node.pair.approve` 在具备 `operator.pairing` 时可达，然后会根据待批准节点声明的命令列表派生额外的批准作用域。
- `chat.send` 是一个写作用域方法，但 `/config set` 和 `/config unset` 聊天命令除了该作用域之外，还要求具备 `operator.admin`，不受调用方 chat-send 作用域的影响。

这样就允许低作用域的操作员执行低风险的配对操作，而不必把所有配对批准都变成仅管理员可用。

会话突变 RPC 由其协商的操作员范围授权，独立于连接客户端的 `client.id` 或 `client.mode`。客户端身份仍然可以影响连接和设备身份验证策略，但它既不授予也不删除会话突变权限。

At the Gateway boundary, native app UI connections can receive the same
capability-supported presentation commands and display-safe plugin guidance as
browser Control UI connections. Agent UI commands target only the requesting
connection, never another person’s tab or device. Native dashboard command
recipients must also advertise UI-command support; an operator connection alone
does not prove that the app renders dashboards. Native node connections remain
separate and do not gain operator authority.

Native mobile shells retain their chat-first presentation policy and do not
advertise agent-driven UI commands. This is separate from operator permissions:
OS device access, browser-origin authentication, and host-owned navigation remain
platform-specific. Native and CLI avatar responses also retain their inline-image
contract instead of requiring browser-authenticated image requests.

`audit.run.inspect` intentionally uses `operator.read`.网关操作员域中具有该范围的每个客户端都可以接收保留的执行身份上下文，包括有界的假名引用和秘密编辑的显示标签。 `operator.read` 不是单人或敌对多租户隐私边界。必须单独保存这些数据的运营商需要单独的网关信任域。

## <a id="device-pairing-approvals"></a> 设备配对批准

设备配对记录是已批准角色和作用域的持久来源。 已经配对的设备不会在未被告知的情况下获得更广泛的访问权限：如果某次重新连接请求了更广泛的角色或更广泛的作用域，就会创建一个新的待升级请求。

A connected limited Control UI with broad read access can file that same pending request through
**Settings > Profile > Your access > Request admin** without attempting a broader
reconnect. The request is bound to the signed device identity on the live connection. Approval still
comes from `device.pair.approve` and therefore requires `operator.pairing` plus
authority for every requested scope. After approval rotates the operator token,
the Gateway returns the new token only to that device's live waiter. The browser
stores it before reconnecting. Canceling the wait or disconnecting before
approval falls back to the ordinary pairing repair flow on the next connection.

仅具有 `operator.admin` 的角色允许 Control UI 的完整操作员范围请求。 Approval is still required.角色上限本身并不授予设备范围。

超出经过身份验证的人员分配的角色上限的请求将被拒绝，不会排队等待设备批准。网关在批准后、返回令牌之前再次检查当前角色，因此等待期间的角色降级仍然会阻止角色外的结果。这Control UI显示拒绝和管理员指导，无需**重试**。管理员必须首先更改角色。

明确的例外是由 `openclaw dashboard` 或图形登录直接在网关主机上发布的具有管理员功能的 Control UI 所有者配置文件。其短暂的一次性引导程序可以批准为新浏览器设置的确切封闭范围，或者仅当它绑定到相同的签名浏览器密钥对时才升级现有的有限凭据。通用 Control UI 和 Telegram 切换、移动设置配置文件、共享凭据、位置和呼叫者选择的范围不会收到此异常。

批准设备请求：

- 不包含 operator 角色的请求不需要批准 operator 作用域。
- 非 operator 设备角色（例如 `node`）的请求需要 `operator.admin`，即使 `device.pair.approve` 本身只需要 `operator.pairing`。
- A 请求 `operator.read`、`operator.write`、`operator.approvals`、`operator.sessions.read`、`operator.sessions.write`、`operator.questions`、`operator.pairing`、`operator.talk` 或`operator.talk.secrets` 要求调用者已经持有该范围，或 `operator.admin`。
- 对 `operator.admin` 的请求需要 `operator.admin`。
- A 没有明确范围的修复请求可以继承现有操作员令牌的范围。如果该令牌属于管理范围，则仍需要 `operator.admin` 进行批准。

非管理员共享秘密和可信代理会话只能批准其自己声明的操作员范围内的操作员设备请求。批准非操作员角色仅限管理员，即使这些会话可以使用 `operator.pairing`。

对于已配对设备的令牌会话，管理操作默认仅限于自身作用域，除非调用者具有 `operator.admin`：非管理员调用者只能看到自己的配对条目，并且只能批准、拒绝、轮换、撤销或移除自己的设备条目。

## <a id="node-pairing-approvals"></a> Node 配对认证

`node.pair.*` 功能批准存储在共享 SQLite 配对存储中的配对设备记录中。网关在启动时会将所有剩余条目从已停用的独立 `nodes/paired.json` 存储迁移到这些记录中。详细信息请参见 [ 网关配对 ](/gateway/pairing) 。

`node.pair.approve` 会根据待处理请求的命令列表推导出额外所需的作用域：

| 声明的命令                                                                                                                               | 所需作用域                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| 无                                                                                                                                            | `operator.pairing`                    |
| 普通节点命令                                                                                                                          | `operator.pairing` + `operator.write` |
| `system.run`、`system.run.prepare`、`system.which`、`browser.proxy`、`browser.proxy.upload.v1`、`fs.listDir` 或 `system.execApprovals.get/set` | `operator.pairing` + `operator.admin` |

这里，`fs.listDir`是通过`node.invoke`声明中继的节点命令，而不是上面描述的顶级网关RPC。

批准节点声明会记录其命令面。对于 `computer.act`，节点仅在本地启用计算机 Control 后才通告该表面。配对更新获得批准后，通过 `node.invoke` 调用它需要写入范围，但不需要每个操作的管理范围。除了配对之外，被分类为危险或隐私保护的命令仍然需要持久的 `gateway.nodes.commands.allow` 条目。

Node 配对建立身份和信任。它不会取代节点自己的 `system.run` 执行批准策略。

## <a id="shared-secret-auth"></a> 共享网关令牌/密码认证

共享网关 token/password 身份验证被视为该网关的受信任操作员访问。 OpenAI- 兼容的 HTTP 表面、`/tools/invoke` 和 HTTP 会话历史端点会恢复为共享秘密承载身份验证设置的完整默认操作员范围，即使调用者发送更窄的声明范围也是如此。

带有身份信息的模式，例如受信代理认证或 private-ingress `none`，仍然可以遵循显式声明的作用域。若要实现真正的信任边界隔离，请使用独立的 Gateway。

## Recovering from inactive authority

If a turn reports that operator source or execution authority is no longer active,
reconnect to the Gateway, then send the message again. If reconnecting denies
access, ask an administrator to restore your access. Starting a new conversation
does not restore a revoked connection grant. Accepted work retains its original
authority: reconnecting admits fresh requests but never reactivates old tools or
callbacks.

## <a id="related"></a> 相关内容

- [可信代理身份验证](/gateway/trusted-proxy-auth) — 可信代理如何提供这些作用域附加到的操作员身份
- [网关协议](/gateway/protocol) — 这些范围授权的方法
- [Cloud Workers](/gateway/cloud-workers) — 工作人员调度，其环境和会话调用已针对这些范围进行授权

### Automation administrator delegation across UI clients

Browser and native UI administrator turns use the same automation delegation
policy. Authenticated macOS, Linux, iOS, and Android UI administrators retain
this delegation when their recorded operator source is restored for scheduled
runs, repair notices, and continuations. Restoration still revalidates the
original device, profile, scopes, and live authority. Timing-only edits cannot
upgrade a job's standing delegation. Historical browser grants remain valid;
historical native sources without recorded delegation are not upgraded.

This does not make native clients browser clients, grant direct-local command
execution, or equate distinct personal administrators. Authenticated shared-owner native UI
turns use the same continuation rules as shared-owner browser turns. Native UI
also retains signed-in requester identity, can acknowledge provider reviews and
submit human mentions, and can use task suggestions when advertising the required
capability. Device-backed native reconnects use the same exact-identity custody
checks. Explicit caller-only automation
policy and tool restrictions still apply.
