---
summary: "让可信团队共享一个 OpenClaw Gateway，涵盖多人 Claw 的初始配置和常在线生产部署"
read_when:
  - "为团队或共享工作区设置 OpenClaw"
  - 向现有 Gateway 添加队友
  - 在个人 Claw、多人 Claw 和多个独立 Gateway 之间选择
  - "为值得信赖的团队部署始终在线的 OpenClaw 服务器"
  - "将 Cloudflare 登录连接到网关配置文件和 GitHub 身份"
  - "操作单独的协作和发布网关"
title: "多人模式"
doc-schema-version: 1
---

OpenClaw 有两种运行方式。**个人 Claw** 是运行在个人设备上的专用助手，参阅[个人助手设置](/start/openclaw)。**多人 Claw** 是整个团队共享的 Gateway。机器人可接入团队已有的工作区聊天，成员可在 Control UI 中打开并引导共享会话，各自的操作范围由角色决定。两种方式使用同一产品，通过配置启用多人模式。

本页说明多人 Claw 的配置与部署。[快速设置](#quick-setup)可让团队在任意常在线主机上开始协作。[生产部署](#production-deployment)还涵盖常在线 Linux 主机上的 Cloudflare Tunnel 和 Access、个人登录、经过验证的 GitHub 身份、角色初始化、从另一台 Gateway 只读共享，以及运维恢复。

## <a id="how-we-build-openclaw-with-openclaw"></a> 我们如何用 OpenClaw 开发 OpenClaw

我们使用 [team.openclaw.ai](https://team.openclaw.ai) 作为多人 Claw 和 OpenClaw 自身的共享开发工作区。维护者和智能体在同一对话中协作完成仓库改动。

1. **启动仓库任务。** 在 **New session** 中选择 OpenClaw 项目，再选 **Worktree** 来创建[托管分支和检出目录](/concepts/managed-worktrees)。告诉智能体要做的具体改动以及验证改动所需的检查。
2. **一起工作。** 具有访问权限的队友可以打开会话、添加上下文并引导下一个回合。 [分配所有者](/concepts/multi-user#assigning-an-owner)进行后续处理；创建者和参与者的归属保持独立。
3. **审查工作。** 检查代理的结果和结账差异，运行相关测试，并在着陆前解决审查结果。
4. **发布并关注CI.**检查所选[GitHub发布帐户](/concepts/user-model#github-connections)后使用**发布PR**。链接的拉取请求及其 CI 详细信息在对话中保持可用。

![多人 Claw 上的 OpenClaw 开发任务，显示分析、测试结果和已发布的拉取请求](https://github.com/user-attachments/assets/b64f4d3a-3988-4f59-ac73-27552b6bdd30)

屏幕截图显示了一个实时存储库任务，并被裁剪到其对话中。有关 diff、文件和 PR 控件，请参阅 [Chat 和代码审查 ](/web/control-ui/chat)。

构建新版本与部署分开进行。部署有独立的审批流程和生命周期负责人，由其协调启用与验证。参阅[确保运维可恢复](#keep-operations-recoverable)。

## <a id="one-trust-boundary"></a> 单一信任边界

一台 Gateway 对应一个信任域。所有能向启用工具的智能体发消息的人，都共享委派给该智能体的工具权限。所有拥有操作员访问权限的人也共享同一控制平面。这种模式适合成员互信的团队。会话归属、在线状态和[角色](/gateway/operator-scopes#named-operator-roles)用于约束信任边界内的协作。请在沙箱或远程 Worker 中运行不受信任的代码。

如果服务对象彼此不信任，请为每个租户运行独立的 Gateway，最好使用不同的操作系统用户或主机。参阅[安全信任模型](/gateway/security/trust-model)。

### Participate collaborator policy

Participate lets an explicitly invited collaborator send bounded agent inputs
without general operator write authority. For a documentation collaborator,
use this definition under `gateway.roles.definitions`:

```json5
{
  collaborator: {
    sessions: {
      others: "invited",
      maxInvitedAccess: "send",
      invitedPermission: "read-only",
      invitedTools: [
        "read",
        "ls",
        "web_search",
        "web_fetch",
        "tool_search",
        "tool_describe",
        "dispatch_action",
      ],
    },
    scopes: ["operator.sessions.read"],
    agents: ["main"],
  },
}
```

Assign the role, then grant **Participate** on the intended session. The role
ceiling alone does not grant membership. The session must use Gateway-local
OpenClaw execution; native/CLI runtimes and remote workers cannot enforce this
participant ceiling.

`invitedPermission` sets the participant's permission ceiling: `read-only`,
`guarded`, `workspace` (the default), or `full`. The effective mode is the lower
of that ceiling and the session's mode; ordinary model/tool and host policy can
narrow it further. Workspace mode uses the configured command reviewer. Any
human approval goes only to the session creator or an administrator, never the
participant. File tools stay inside the session root even in full mode. This is
not an OS sandbox for shell commands; use sandbox isolation for untrusted code.

For opted-in roles with `maxInvitedAccess`, `sandbox: "required"` applies to the
role's own sessions. An invited participant uses the other session's sandbox
settings, with the permission, tool and file boundaries above; invited members
can read its workspace at their granted level. This does not let them start an
unsandboxed session of their own. Roles without `maxInvitedAccess` keep their
sandbox requirement when opening other sessions too.

`invitedTools` replaces the default list, as in the example above; `[]` permits no
tools. To keep the defaults and add browser access instead, use:

```json5 validate=false
{
  sessions: {
    others: "invited",
    maxInvitedAccess: "send",
    invitedPermission: "read-only",
    invitedAlsoAllow: ["browser"],
  },
}
```

Both fields require `maxInvitedAccess` and `others: "invited"`. Setting both is a
config error, even if either list is empty. Omit both, or use
`invitedAlsoAllow: []`, to keep the defaults. These include file, shell, web,
discovery, skill, image, progress, GitHub publication, and native child tools.
Both lists accept ordinary tool names, groups, and wildcards for core, plugin,
and MCP tools that are otherwise offered and authorized. There is no fixed upper
allowlist, but the `openclaw` tool and Gateway configuration, role, membership,
and restart mutations remain denied, even with `"*"`. Installing, uninstalling,
enabling, or disabling plugins changes Gateway configuration and is also denied.
Plugin reload is denied because it can approve new plugin capabilities.
Agent policy can still deny
any listed tool. There is no per-person tool override: duplicate the role to give
one person a different policy.

Listing tools intentionally delegates agent or Gateway capabilities. Existing
role and scope checks use the admitted participant, not the session creator.
Plugin JavaScript, MCP servers, desktop access, and channel credentials may use
agent-owned or shared resources; this tool policy does not sandbox them.
Allowing `exec` keeps permission ceilings, approvals, and sandbox policy in force;
its starting directory and file tools remain bounded to the session root.

`sessions_spawn` permits hidden, same-agent, Gateway-local OpenClaw children, not
visible sessions, other roots, agents, workers, or runtimes. Children retain the
original invitation, root, tool and permission ceilings; each new child turn
rechecks current access. Child exec approvals require the original session
creator, not the participant or an unrelated administrator.

Each accepted input captures its resolved tool list. Queued and recovered work
must satisfy both the retained and current policies as independent restrictions,
so widening the role does not widen an old input. See
[operator scopes](/gateway/operator-scopes#named-operator-roles) for the exact
default list and child restrictions.

## Before you begin

- A 用于保持开启状态的网关的主机：小型 VPS、办公室 Mac 或任何 [ 支持的安装目标 ](/install)。
- OpenClaw 在该主机上安装并登录 - 请参阅 [ 入门 ](/start/getting-started)。
- 团队已使用的 A 聊天工作区（Discord、Google Chat、Mattermost、Microsoft Teams、Slack、Telegram，...） - 请参阅[频道](/channels)。
- A强劲的最新一代模型。共享网关比单独设置看到更多不同的输入，并且现代模型对提示注入的抵抗力显着增强 - 请参阅 [Security](/gateway/security/prompt-injection)。
- 可选：队友的 GitHub 帐户（如果您想验证身份并提交信用）。

A [production deployment](#production-deployment) additionally needs:

- A Linux host with persistent storage and a dedicated service account. Use a
  [supported Node runtime](/install/node) and an [OpenClaw installation](/install).
  Plan its storage layout first; see [Optimal setup](#optimal-setup).
- A Cloudflare- 托管域、零信任帐户和主机上的 `cloudflared`。
- 身份提供商和明确的登录策略。
- Model 凭据，以及用于团队聊天的机器人帐户（如果需要）。
- 管理 SSH 访问、私有秘密存储以及服务器故障域之外的备份目标。

## Quick setup

These steps work on any host that stays on. For the full Linux and Cloudflare deployment, continue with [Production deployment](#production-deployment) afterwards.

### Step 1: Give the team access to the Gateway

网关默认绑定到环回。通过经过身份验证的入口而不是公共绑定为队友提供访问权限：

- **Tailnet（推荐）：** 将主机放在尾网上并启用 [Tailscale Serve](/gateway/tailscale)。通过 `gateway.auth.allowTailscale`、Control UI 登录可以使用每个人的 Tailscale 身份 - 无需分发共享密钥。
- **可信代理：**在网关前面使用身份感知代理，例如Cloudflare访问 - 请参阅[可信代理auth](/gateway/trusted-proxy-auth)。
- **Shared secret:** token or password auth works for small teams, but everyone uses one owner profile instead of per-person identity - see [Gateway auth settings](/gateway/config-gateway#gateway).

身份支持的选项值得设置：它们将会话 UI 中的“某人做了某事”转变为“谁做了什么”，并在下面提交了信用。

### Step 2: Connect the team chat

连接您的团队所在的频道。示例：一个 Slack 机器人，允许在一个团队频道中，当提到时会回复：

```json5
{
  channels: {
    slack: {
      enabled: true,
      mode: "socket",
      appToken: { source: "env", provider: "default", id: "SLACK_APP_TOKEN" },
      botToken: { source: "env", provider: "default", id: "SLACK_BOT_TOKEN" },
      groupPolicy: "allowlist",
      channels: {
        "<SLACK_CHANNEL_ID>": { requireMention: true },
      },
    },
  },
}
```

群聊是一流的部署。默认情况下已经是团队形状了。每个房间都允许群组访问，并且回复时需要提及。私信保持配对默认设置：队友第一次私信机器人时，他们会获得配对代码。使用 `openclaw pairing approve slack <code>` 进行批准。因此，机器人会在接到指令时参与，否则保持安静。在您信任其成员的私人房间中，这就是您所需要的全部门控。对于宽阔或公共会议室，请添加发件人允许列表和 `contextVisibility` - 请参阅 [Groups](/channels/groups)。

如果应允许相同的人员跨多个频道，请将列表定义为 [ 访问组 ](/channels/access-groups) 并从每个频道的允许列表中引用它。

### Step 3: Sign the team in to the Control UI

通过按人登录，每位队友通过步骤 1 的入口打开 [Control UI](/web/control-ui)。每个人都会获得持久的网关配置文件：显示名称、头像和每个人的外观首选项。共享秘密连接使用相同的所有者配置文件。通过 Cloudflare Access 或 Tailscale Serve，GitHub- 支持的登录验证配置文件背后的帐户 - 请参阅 [ 用户模型 ](/concepts/user-model)。

队友还可以在**插件→技能**下创建并导入[个人技能](/tools/skills#personal-skills-on-a-shared-gateway)，而无需更改共享网关配置。在与团队明确共享之前，技能始终是个人的。当另一个队友加入时，会话会保留其选定的修订版本；改变其受让人并不会取代其技能。您现有的工作空间技能仍然存在，并且一名操作员的额外渠道身份无法启用特定于团队的指导。

### Step 4: Work in shared sessions

在团队频道中开始的对话可以作为整个团队可以打开、引导和接管的会话继续。 [多用户模式](/concepts/multi-user)为每个会话提供三层归因：不可变的创建者、可分配的所有者以及实际提示者的历史记录。从会话上下文菜单中分配诸如 GitHub 问题的会话。多用户模式还添加了实时 [presence](/concepts/presence)。状态显示谁正在查看和谁正在打字，草稿永远不会到达模型或文字记录。

对于编码工作，经过验证的 GitHub 身份在提交时得到回报：启用 **Git 合著者 Credit** 后，来自共享会话的提交将为引导它的人员携带 `Co-authored-by` 预告片，并生成返回到会话的拉取请求链接，以便审阅者可以阅读产生差异的对话。

队友可以使用每个提供商提供的登录方法在 **设置 → 个人资料 → 连接帐户** 下添加自己的提供商帐户。他们的新会话更喜欢该帐户，而不将其设为网关范围的默认帐户。协作者使用会话的选定帐户，并且共享的同一提供商故障转移仍然可以应用 - 请参阅 [ 每人模型帐户](/concepts/multi-user#per-person-model-accounts)。

To let teammates read selected sessions from a personal Gateway without controlling that machine, use [Session Share](/plugins/session-share). The source operator chooses session groups and pairs a node that advertises only the read-only session commands: the two base commands, plus an optional catalog pair for relationship filters and **Open original**. Shared transcripts appear under that node in the team Control UI; viewing requires permission to view others' sessions, and does not allow continuing the source session.

### Step 5: Bound what each person can do

Configure `gateway.roles.definitions` and `gateway.roles.default` to govern all
authenticated profiles. The default also supplies a fallback for people without
a matching assignment. Without a default, explicit assignments govern only
current OpenClaw ID members through their canonical linked profile, on every
identified sign-in route. A stored identity link alone is not membership.
Nonmembers retain their existing access and require a default for named
`users.setRole` assignments; clearing an assignment remains allowed.
Each role supplies a policy: which sessions they can touch, which agents they can use, a maximum set of operator scopes, and whether their new sessions must be sandboxed:

```json5
{
  gateway: {
    roles: {
      default: "guest",
      definitions: {
        maintainer: {
          sessions: { others: "write" },
          agents: ["roboclaw"],
          scopes: ["operator.read", "operator.write", "operator.approvals"],
        },
        guest: {
          sessions: { others: "view" },
          agents: ["roboclaw"],
          scopes: ["operator.sessions.write"],
          sandbox: "required",
        },
      },
    },
  },
}
```

为来宾提供仅限会话的 `operator.sessions.write` 范围，该范围也允许读取。 `operator.read` 和 `operator.write` 是网关范围的：它们添加通道发送、节点和计算机控制、日志、用户目录以及访客不需要的其他共享表面。使用 `sessions.others: "view"`，来宾仍然可以读取每个共享会话，包括工具输出。将敏感工作保留在草稿会话中。

A guest's CLI stays within a session-only device grant. `openclaw gateway call` requests the session scope for session methods such as `sessions.list`, and `openclaw tui` connects with the grant itself. Until the grant is stored, a connection cannot know it: its request is refused with a scope-upgrade request that reports the approved scopes, and the CLI retries within them. The TUI stores the grant with the device token the Gateway returns, and later connections then fit it and file no request. `openclaw gateway call` stores no token, and a trusted-proxy Gateway returns none to the TUI, so behind trusted-proxy auth each connection is refused once before it retries. Set [`gateway.auth.trustedProxy.narrowToDeviceGrant`](/gateway/trusted-proxy-auth#approved-cli-and-tui-grants) to have the Gateway connect such devices within their grant from the first connection, with no request at all. Methods that need a Gateway-wide scope, such as `status`, and the TUI's command list and pending approvals stay unavailable.

For these profile-based connections, assign roles with the `users.setRole` Gateway method; see [Named operator roles](/gateway/operator-scopes#named-operator-roles) for the full policy surface and [Permission modes](/gateway/permission-modes) for per-session tool posture. To admit and expire individual outside guests, see [Invite guests](#invite-guests).

[OpenClaw ID members](/concepts/experimental-features#member-roles) use that same
profile role on every sign-in route. Invite approval assigns the role to their
linked profile; afterwards owners and administrators change it in
**Settings → Team → Roles** or with `users.setRole`. Turning on OpenClaw ID installs editable `operator`, `viewer`, and
`guest` definitions without setting a default. Members with no resolvable role or
no granted scopes cannot connect. Clearing an assignment exposes any configured
mapping or default rather than disabling that fallback. Role changes disconnect
the person's connections and stop their active runs, queued input, and child runs.
An individual request already admitted may finish; fresh starts use current authority.
Owner devices retain owner authority.

Use `sessions.others: "invited"` when a person should see only shared sessions they
are explicitly invited into. A session creator or administrator can select that
person in an @mention to invite them. The person's actual profile role, agent
allowlist, and sandbox requirement still apply.

#### Coding as a guest

A sandbox-required guest can work without an administrator role. With the default
`workspaceAccess: "none"`, file and shell tools use a writable private workspace,
not the shared agent workspace. Managed skill instructions stay read-only.
Child sessions inherit the parent's sandbox requirement, even when the agent's
default sandbox mode is off. This contains exec and file tools, not the whole
Gateway host. Review the [sandbox exclusions](/gateway/operator-scopes#sandbox-exclusions),
including Code Mode, CLI backends, paired-node commands, worker credentials,
shared transcripts, and shared GitHub publication.

本地容器沙箱默认没有网络。如果来宾需要克隆公共存储库或安装项目本地依赖项，请显式启用编码代理的出站网络，例如：

```json5
{
  agents: {
    entries: {
      roboclaw: {
        sandbox: {
          workspaceAccess: "none",
          docker: { network: "bridge" },
        },
      },
    },
  },
}
```

网络访问不会授予主机执行或注入共享凭据。使用已安装所需运行时的沙箱映像；只读根文件系统仍然会阻止系统包安装。启用出口允许向容器可访问的目标发出请求，因此当访问需要更严格的控制时，请使用受限的容器网络。有关工作区和网络策略，请参阅 [Sandboxing](/gateway/sandboxing#workspace-access)。

Guests publish through **Publish PR** from sessions they created. Publication
uses the shared GitHub account and opens a pull request by default. To create a
draft, ask the agent to publish with `draft: true` on `github_publish`. Updating an
existing PR preserves its draft or open state. Publication does not merge the PR. Protect the
base branch with GitHub rules so the shared account cannot
merge or bypass review. If the checkout's `origin` is the upstream repository,
guest branches live in that repository and its pull request workflows receive
repository secrets. Point `origin` at a fork owned by the shared account so
guest pull requests come from the fork, where GitHub withholds secrets from
`pull_request` workflows by default. See
[Workflow and CI changes](/gateway/config-tools/github-identity#workflow-and-ci-changes).

### Verify the quick setup

- 在允许的团队频道中提及机器人并确认它在那里回复。
- 以两个不同的人身份打开 Control UI：两人都应该看到会话、其所有者头像以及彼此的存在。
- 在主机上运行 `openclaw security audit` 并解决其标记的有关入站访问或暴露的任何内容。

## Production deployment

This section connects the pieces of a production multiplayer deployment: a persistent
Gateway, Cloudflare Tunnel and Access, individual sign-in, GitHub identity,
operator roles, and optional read-only sharing from another Gateway. Start with
one server. Add a separate release or staging server when it needs different
credentials, update timing, or operators.

It uses `team.example.com` for collaboration and
`release.example.com` for an optional second Gateway. Replace them with your
own hostnames; each Gateway needs its own configuration and state.

### Optimal setup

A busy multiplayer claw runs many agents, managed worktrees, and SQLite databases on
one host. Its storage layout decides how responsive it stays under that load.

**Keep OpenClaw state off the worktree filesystem.** Put the state directory
(`~/.openclaw` by default, or [`OPENCLAW_STATE_DIR`](/help/environment)) on XFS
or ext4. Put managed worktrees on Btrfs with
[`worktreeRoot`](/concepts/managed-worktrees#choose-where-worktrees-are-stored),
where snapshots make new checkouts nearly instant; XFS reflinks also work. See
[Filesystem acceleration](/concepts/managed-worktrees#filesystem-acceleration).

Btrfs commits are filesystem-wide. While a commit runs, SQLite reads and writes
that update file metadata can wait for it, and worktree snapshot creation and
deletion make commits long. On a busy shared Btrfs volume we have measured
single commits that took minutes and database commits that stalled for seconds.
OpenClaw already creates SQLite stores with
[NOCOW on Btrfs](/reference/database-schemas/integrity-and-recovery#btrfs-and-nocow),
which limits fragmentation but does not remove these waits.

Keep the whole state directory on one filesystem. OpenClaw moves files between
its subdirectories with renames, and a rename cannot cross filesystems.

**Mount with `noatime`.** Under the default `relatime`, a database that is
written continuously gets an access-time update on almost every read. On Btrfs,
each update joins the current transaction and can wait for a running commit;
`lazytime` does not avoid this on Btrfs. OpenClaw does not read access times.
You can switch a mounted filesystem without a restart, then add `noatime` to its
`/etc/fstab` entry:

```bash
sudo mount -o remount,noatime /
```

**Choose disks for the databases.** Mirror the state filesystem (RAID1) when you
can, so one failed drive does not take the databases with it. Drives with
power-loss protection acknowledge cache flushes quickly, which keeps SQLite
fsync latency low.

**Move an existing Btrfs-only host.** Apply `noatime` first; it needs no
downtime. Moving state then needs block-device space outside Btrfs: a new drive
or partition, or space at the end of the device released with
`btrfs filesystem resize`. Stop the Gateway, copy the state directory, mount the
new filesystem at the same path, and bind-mount the worktree directories back
from Btrfs so recorded worktree paths stay valid. If the new filesystem lives in
space released from Btrfs, never grow that Btrfs filesystem again
(`btrfs filesystem resize max`): it would overwrite the new filesystem.

### 1. Install under one service account

使用将运行网关的帐户完成 [ 入门 ](/start/getting-started) ，包括模型设置和托管服务安装：

```bash
openclaw onboard --install-daemon
openclaw gateway status --deep
```

将后续配置、备份和更新命令保留在同一帐户下。稍后以 root 身份运行安装程序会创建不同的主目录并可以选择不同的网关。在服务和维护环境中保留任何自定义 `OPENCLAW_STATE_DIR`、`OPENCLAW_CONFIG_PATH` 和配置文件选择器。在Linux上，验证用户注销后服务是否仍然可用；参见[网关服务管理](/cli/gateway/service)。

仅允许来自您的管理网络的 SSH。保持网关处于环回状态，并且不要公开打开 TCP 18789。 Cloudflare隧道建立出站连接；它不需要入站网关防火墙规则。

选择代理 ID，例如 `assistant`，并在通道绑定和角色代理列表中一致使用它。以下示例假设代理已存在。保持共享工作区说明简洁，并避免 `AGENTS.md`、`IDENTITY.md` 和个人说明中出现部署机密。

### 2. Configure the public URL and authenticated ingress

在公开隧道之前，为 `team.example.com` 创建访问应用程序。最初仅允许将完成设置的管理员。选择由您的目标身份提供商支持的访问策略；不要为 Control UI 或其 WebSocket 创建公共旁路。

按照 [Cloudflare Tunnel 和 Access](/gateway/cloudflare-access) 创建隧道和 DNS 记录。它的入口应该仅将选定的主机名路由到环回网关：

```yaml
tunnel: <tunnel-id>
credentials-file: /etc/cloudflared/<tunnel-id>.json
ingress:
  - hostname: team.example.com
    service: http://localhost:18789
  - service: http_status:404
```

保护隧道凭证文件并将 `cloudflared` 作为服务运行。使用 [SecretRef](/gateway/secrets) 保留私有本地维护密码；下面的示例预计 `OPENCLAW_GATEWAY_PASSWORD` 可用于网关服务和所属帐户的 CLI。不要将该密码分发给队友：本地密码访问代表共享所有者。

将以下内容合并到现有配置中，保留您的代理、模型和渠道：

```json5
{
  gateway: {
    mode: "local",
    bind: "loopback",
    publicOrigin: "https://team.example.com",
    trustedProxies: ["127.0.0.1", "::1"],
    auth: {
      mode: "trusted-proxy",
      password: { source: "env", provider: "default", id: "OPENCLAW_GATEWAY_PASSWORD" },
      identityScopes: {
        "admin@example.com": ["operator.admin"],
      },
      trustedProxy: {
        userHeader: "cf-access-authenticated-user-email",
        requiredHeaders: ["cf-access-jwt-assertion"],
        allowLoopback: true,
        deviceAutoApprove: {
          enabled: true,
          scopes: ["operator.read", "operator.write", "operator.approvals", "operator.questions"],
        },
      },
    },
    roles: {
      default: "observer",
      definitions: {
        observer: {
          sessions: { others: "view" },
          agents: [],
          scopes: ["operator.read"],
        },
        member: {
          sessions: { others: "write" },
          agents: ["assistant"],
          scopes: ["operator.read", "operator.write", "operator.approvals", "operator.questions"],
        },
        administrator: {
          sessions: { others: "write" },
          agents: "*",
          scopes: ["operator.admin"],
        },
      },
    },
  },
}
```

切换到可信代理身份验证时，删除任何早期的 `gateway.auth.token` 和 `OPENCLAW_GATEWAY_TOKEN`：共享令牌​​与此模式不兼容。支持私有本地密码后备。验证配置，然后使用所属服务的生命周期来激活设置更改：

```bash
openclaw config validate --json
openclaw gateway restart
openclaw gateway status --deep
```

`allowLoopback` 信任本地进程以及 `cloudflared`。 OpenClaw 检查代理源和所需的标头；他们的存在是无法访问JWT签名验证的。外部身份验证边界是访问加上私有源。请勿运行可访问此侦听器的恶意工作负载。请参阅 [Trusted-proxy auth](/gateway/trusted-proxy-auth) 了解标头和客户端地址要求。

<a id="set-both-url-settings" />

#### Set the public URL once

`publicOrigin` 告诉 OpenClaw 哪个外部 URL 进行广告并提供默认的浏览器来源白名单。对于从同一来源提供的 Control UI，请保留 `gateway.controlUi.allowedOrigins` 未设置。

仅当您需要不同的浏览器策略（例如单独托管的 Control UI）时，才设置显式 `allowedOrigins` 列表。显式列表取代了公共源默认值；如果两者都应该连接，也包括公共来源。显式空列表不会继承 `publicOrigin`。现有的本地和专用网络来源规则仍然适用。

如果没有 `gateway.publicOrigin`，浏览器可以在代理的会话查找没有链接构建规则并且其运行时上下文没有会话 URL 时工作。设置裸 HTTPS 原点，不带路径、查询或凭据。如果Control UI使用路径前缀，则需要单独配置`gateway.controlUi.basePath`。

对于仅缺少此设置的现有服务器：

```bash
openclaw config set gateway.publicOrigin https://team.example.com --expect-current-absent
```

此条件写入拒绝覆盖现有值。启用实时配置重新加载后，无需重新启动网关即可应用公共源。继承允许列表后，使用旧源的浏览器必须从接受的源重新连接。明确的允许名单保持不变。新准备的工具上下文接收链接规则；已经运行的转弯可以保留其先前的上下文。在第二台服务器上设置 `https://release.example.com`，而不是复制第一台服务器的 URL。

现有安装保留其显式允许列表，包括早期安装或 Doctor 运行保存的值。升级到具有此默认值的版本后，如果您希望它遵循 `publicOrigin`，请删除带有 `openclaw config unset gateway.controlUi.allowedOrigins` 的列表；首先检查是否不需要额外的 UI 原点。 Startup 和 Doctor 将继承的默认值保留在保存的配置之外。

### 3. Bootstrap administrators and assign roles

让管理员通过 Access 登录一次。他们的持久网关配置文件已创建，最初是观察者角色。从本地维护 shell 中，列出配置文件并识别经过验证的人员：

```bash
openclaw users list --json
openclaw gateway call users.setRole \
  --params '{"profileId":"<administrator-profile-id>","role":"administrator"}' \
  --json
```

角色更改会关闭该人员的活动网关连接。重新连接浏览器。管理员需要显式 `identityScopes` 授予和管理角色上限。本地共享所有者仍然可以进行维护，并且不能分配个人角色。

将访问政策扩展到您的团队。每个成员首次登录后，通过相同的方法为其个人资料分配 `member` 角色。在此示例中，观察者可以读取可见会话，但无法启动代理工作。不要暂时将默认角色设置为管理角色以引导某人。

该示例故意自动批准具有非管理范围的 UI 设备，然后通过角色限制每个人。如果您想要手动设备注册，请忽略自动批准。不要将 `operator.admin` 添加到自动设备授予中；请改用选定的经过验证的身份。请参阅 [Operator 范围](/gateway/operator-scopes) 以了解较窄的仅限会话和沙箱所需的角色。

对于发布网关，保持观察者默认并仅分配几个发布操作员是有用的。角色分配是每个网关本地的；进入协作服务器并不授予发布权限。

#### Invite guests

要在有限的时间内允许团队外的个人，请使用 [Visitor Access 插件](/plugins/reference/visitor-access)（可从源结帐中获取）。它管理一个专用的访问允许策略，将每封受邀请的电子邮件或经过验证的 GitHub 帐户添加到其中，并在授权到期（默认情况下为 14 天）或被撤销时结束网关访问。

访客访问需要 `gateway.roles.default` 为受限访客角色：

```json5 validate=false
// Inside gateway.roles
default: "guest",
definitions: {
  guest: {
    sessions: { others: "invited" },
    agents: ["assistant"],
    scopes: ["operator.sessions.write"],
    sandbox: "required",
    accessPolicyPlugin: "visitor-access",
    modelPolicy: {},
  },
},
```

Everyone who resolves to the default role needs a current visitor grant. Before
switching the default, assign every staff member an explicit role with
`users.setRole` or `gateway.roles.assignments.byGithubLogin`. An administrator
then asks the agent to call `visitor_invite` with a GitHub login or email and an
optional note, such as a session link to start from. The result includes short
invitation text to hand to the guest: who invited them, the sign-in address from
`gateway.publicOrigin`, the identity to sign in with, the expiry, and the note.

This role sees its own sessions and sessions where it is a member. The session
creator or an administrator can invite a guest with a selected human @mention.
Access starts when the message is committed, not when it enters the send queue.
Remove the guest from session members to revoke access. Explicit public links
still expose only the sanitized transcript. The session-only scope permits
changes to the guest's own sessions, not to sessions they were invited to read.

Guests can create sandboxed sessions on the listed agents and publish open or
explicitly requested draft pull requests from their own sessions through the
shared GitHub account. They cannot merge through OpenClaw. Before inviting anyone, review the paths a
required sandbox does not contain, listed under
[Named operator roles](/gateway/operator-scopes#named-operator-roles), and
[Workflow and CI changes](/gateway/config-tools/github-identity#workflow-and-ci-changes)
for publication.

### 4. Synchronize people with verified GitHub identities

Keep these responsibilities separate:

| 责任               | 配置或所有者                       |
| ---------------------------- | -------------------------------------------- |
| 谁可以访问该网站    | Cloudflare Access 及其身份提供商  |
| 哪个人登录了    | 验证登录和网关配置文件     |
| 那人可能会做什么      | 连接范围和命名操作员角色   |
| 哪个账号发布代码 | 系统、代理或个人 GitHub 连接 |

通过 Access 中的 GitHub 身份提供程序，OpenClaw 查询 Access 的身份终结点，验证其电子邮件是否与经过身份验证的代理主体匹配，并将不可变数字 GitHub 帐户 ID 解析为其当前登录名。然后，姓名和头像可以通过正常的符号 in/profile 同步进行更新。保存的自定义配置文件选择仍受 [ 用户模型 ](/concepts/user-model) 的控制。

这是登录驱动的同步，而不是每个 GitHub 组织成员的后台导入。配置文件和角色对于每个网关来说都是本地的。相同的经过验证的 GitHub 帐户可以识别两个服务器上的人员，而无需使本地配置文件 ID 相等。

#### Use an OIDC provider without losing existing profiles

OIDC 登录可以通过其经过验证的电子邮件保留现有配置文件。在更改提供商或电子邮件地址之前，请将新的已验证地址链接到管理员维护会话中的现有人员：

```bash
openclaw users link-email new-address@example.com \
  --to <existing-profile-id> --json
```

在切换登录之前，还将新的经过验证的地址添加到该人员所需的任何 `gateway.auth.identityScopes` 授权中。对于上述管理员，新地址需要自己的 `["operator.admin"]` 条目：链接电子邮件会保留配置文件和角色，但不会复制旧地址的范围授权。根据需要更新任何访问策略或 `trustedProxy.allowUsers` 电子邮件白名单。在迁移期间保留旧授权，在重新连接新地址后验证配置文件、别名、角色和有效权限，然后在该身份不再具有访问权限时撤销旧授权。不要通过显示名称合并人员或在实时服务器之间复制配置文件数据库。

对于通过 OIDC 验证的 GitHub 信用，请配置 [Cloudflare OIDC setup](/gateway/cloudflare-access#verified-github-credit-through-oidc) 中描述的显式 `cloudflareAccessOidc` 发行人、提供商 ID 和账户 ID 声明。提供商必须验证链接的 GitHub 帐户，并且 Access 必须转发其数字帐户 ID 声明。用户名或任意 OIDC 主体不是经过验证的 GitHub 帐户 ID。冲突需要管理员链接；该声明不会分配角色或更改发布代码的帐户。

如果准入取决于 GitHub 组织成员资格或存储库权限，请在 Access 或身份提供程序中强制执行。 GitHub IdP 的组织策略不会自动覆盖单独的 OIDC IdP。了解何时重新检查资格，并在删除必须在正常到期之前生效时撤销现有的访问会话。

#### Configure GitHub access for repository work

Install `gh` for the Gateway service account. In **Settings → Profile → GitHub
accounts**, an administrator changes the **Shared agent account**, used by
every agent without its own account for its commands, dashboard data, and
**Publish PR** unless you choose My GitHub. To give one agent a different account, such
as a token limited to a fork, choose **Give its own account** on that agent's row;
the shared account and other agents stay unchanged. Verify the account before
publishing.

**My GitHub** 是明确选择的出版物的单独个人连接。它不会更改共享 shell 帐户或建立经过验证的登录身份。 Git 共同作者信用也是独立的：它使用经过验证的人类参与者及其保存的同意偏好。

使用网关的 **Publish PR** 操作作为其托管发布路径。托管标识不会重写现有本地存储库的 SSH 远程或 Git 网络凭据。成功的帐户验证也不能证明对每个存储库的写入权限。请参阅 [ 代理工具的 GitHub 身份 ](/gateway/config-tools/github-identity)。

可选的 `gateway.controlUi.github.token` 服务于 GitHub 查找和项目发现。对于 Enterprise，将 `gateway.controlUi.github.host` 设置为选定的 `gateway.github.host`，以便服务凭证仅用于该主机。将其保存在专用的 SecretRef 中，而不是通过流程范围的 `GH_TOKEN` 或 `GITHUB_TOKEN` 意外选择发布者。阅读凭证、发布凭证、每个人的登录身份都有不同的工作。

### 5. Connect chat and remote clients

Follow [Step 2: Connect the team chat](#step-2-connect-the-team-chat) for channel
allowlists, mention requirements, and DM pairing. Website admission does not
configure the bot's channel allowlist. If a channel sender should resolve to an
existing person, use the explicit administrator-attested channel identity links
in [User model](/concepts/user-model); matching display names are insufficient.

浏览器 cookie 不会验证 CLI、TUI 或节点连接。远程CLI客户端需要`gateway.remote.edgeAuth`和自己的Access登录；参见[远程访问](/gateway/remote#gateway-behind-an-identity-aware-proxy)。

节点和云工作人员需要一个路由来验证每个所需的加入、WebSocket 和传输请求。首选 [Cloudflare 计算机 access](/gateway/cloudflare-access#step-4-decide-how-nodes-and-workers-get-in) 中的访问服务令牌设置。当`openclaw connect`收到HTTP 302时浏览器正在工作，意味着机器请求到达Access，而不是节点配对成功。将计算机凭据保留在浏览器链接之外，并且不要绕过整个网关的访问。

可信中继插件可以使用 [ 主体绑定的远程入口 ](/plugins/sdk-gateway-ingress) 进行远程 Control UI 和 MCP 调用； [MCP Relay](/plugins/mcp-relay#team-gateways) 使用它将团队网关引入 ChatGPT 和 Codex。团队授权属于在此网关的 Control UI 中批准该授权的经过验证的人员，而不是共享所有者或环回密码。插件的同意流程应默认为 **Read + write** 并在该人的当前角色内提供 **Full**。完全授予管理员管理访问权限，并且不会提升受限角色。 UI 和 RPC 必须共享相同的实时授权；插件和中继自己的到期和撤销。入口重新连接是无令牌的，并且不发出可重复使用的设备令牌。此 SDK 功能本身不会安装或配置中继服务。

### 6. Give widgets a separate sandbox origin

内联画布小部件和 MCP 应用程序使用单独的沙箱侦听器。在 HTTPS 入口后面，配置到达该侦听器的第二个主机名，而不是让浏览器在端口 18790 上尝试网关的公共主机名：

```json5
{
  mcp: {
    apps: {
      sandboxOrigin: "https://team-sandbox.example.com",
    },
  },
}
```

为指向 `<tunnel-id>.cfargotunnel.com` 的 `team-sandbox.example.com` 创建单独的代理 DNS CNAME，然后将 `team-sandbox.example.com -> http://localhost:18790` 在其包罗万象规则之前添加到隧道入口，如果不同，则使用配置的沙箱端口。单独添加入口规则不会创建 DNS 记录。请参阅 Cloudflare 的 [tunnel DNS 路由 ](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/dns/)。将此主机名保留在交互式 Access 应用程序之外，并仅将其路由到沙箱侦听器，而不是主网关。沙箱服务于隔离的渲染器外壳；经过身份验证的小部件内容通过网关传输。不要将其他经过身份验证的应用程序放在沙箱源上。

即使未启用 MCP 应用程序，Canvas 也可以延迟启动此侦听器。仅当您需要该功能时才单独启用 MCP 应用程序；参见 [MCP Apps](/cli/mcp/apps)。设置后测试真实的小部件：正常的聊天页面并不能证明其 iframe 可以加载。

### 7. Share selected sessions from another Gateway

要在协作服务器上显示发布服务器对话，请配置 [Session Share](/plugins/session-share)。在源上，使用显式组启用插件：

```json5
{
  plugins: {
    entries: {
      "session-share": {
        enabled: true,
        config: { share: { groups: ["Team"] } },
      },
    },
  },
}
```

在接收器上，当环回网关没有其他通告的路由时，上面配置的 `gateway.publicOrigin` 提供加入端点。对于上面的访问服务令牌拓扑，请使用相同的 HTTPS 主机名。如果您操作单独的经过身份验证的计算机端点，请将 `plugins.entries.device-pair.config.publicUrl` 设置为其 URL：

```bash
openclaw plugins enable session-share
openclaw devices join-code
```

在回退到 `publicOrigin` 之前，加入代码保留现有的 Tailscale、远程和绑定派生路由。特定于配对的 `publicUrl` 覆盖优先于发现。不需要启用 `device-pair` 插件来创建核心连接代码。请参阅 [ 节点加入 ](/nodes/node-host)。

在源上，使用两个只读会话命令在源网关的帐户、状态目录和配置下运行节点：

```bash
openclaw connect <join-url> --service \
  --commands openclaw.sessions.list.v1,openclaw.sessions.read.v1
```

Approve the intended device on the receiver and confirm the two-command
allowlist. For relationship filters and **Open original**, add the optional
catalog pair as described in [Session Share](/plugins/session-share#open-original-on-a-paired-node).
Move selected source sessions into the **Team** group. Subagents and
incognito sessions remain excluded. Removing the group revokes new reads but
cannot retract text someone already read.

为配对节点 ID 配置的接收端 `linkGitHubIdentities: true` 可以将经过验证的远程 GitHub 帐户 ID 显示为匹配的本地配置文件。这是归属，而不是角色或所有权授予。视图保持只读状态；它不授权继续源会话或在那里执行命令。普通源会话 URL 仍然指向该源自己的 `publicOrigin` 并且需要源访问。

### 8. Verify the complete flow

使用主机检查和两个真实用户帐户：

1. 作为服务所有者运行`openclaw config validate --json`、`openclaw gateway status --deep`和`openclaw security audit`。解决意外暴露问题。
2. 确认未经身份验证的公共请求满足Access，然后登录并到达连接的Control UI。仅访问重定向并不能证明网关的健康状况。
3. 确认两个人的不同配置文件、administrator/member 行为和观察者限制。更改角色后重新连接。
4. 向代理询问当前会话的链接和不同的可见会话的链接。打开两者并检查主机和目标。缺失链接规则指向 `publicOrigin`，而不是 `allowedOrigins`。
5. 执行一个模型回合、预期的通道回复、一个小部件（如果启用）以及一个节点连接（如果使用）。在请求发布之前检查所选的 GitHub 帐户和实际存储库权限。
6. 如果共享会话，则从接收方读取选定的源会话，然后从源组中删除一次性共享会话，并验证新的接收方读取是否被拒绝。

## Keep operations recoverable

每次安装使用一个生命周期所有者。对于正常的托管安装，请使用 `openclaw update` 和本机网关服务命令。如果外部部署系统拥有该服务，请改用该所有者；不要与第二个更新程序、直接重新启动或就地源构建竞争。与团队协调中断并在激活后验证服务版本。请参阅[更新](/install/updating)和[重新启动恢复](/gateway/restart-recovery)。

协作服务器和发布服务器可以故意遵循不同的更新计划。明确每项政策；复制配置不应在其他服务器上静默启用自动部署。通过 `gateway.controlUi.environment` 保持视觉环境标签清晰。

在重大更新之前创建并验证备份：

```bash
openclaw backup create --verify
openclaw backup restore <archive.tar.gz> --target <fresh-restore-directory>
```

恢复命令暂存恢复数据；激活它是一个单独的离线操作。保护凭证和脱离主机的副本。使用本机备份所有者的 SQLite 快照，而不是复制实时 database/WAL 文件。不要通过用旧快照覆盖其当前数据库来回滚活动服务器。请参阅 [Backups](/install/backups)。

为依赖项、构建、SQLite 快照验证和备份分配永久磁盘和临时空间的预算。较大的可用根磁盘对较小的 `/tmp` 配额没有帮助。在实际服务环境中配置需要的临时空间，而不仅仅是SSH shell。在 Btrfs 上，检查元数据分配和保留的快照以及 `df`：删除文件后快照可以固定空间。仅淘汰已知的一次性数据和已完成的恢复点。

For rootless Podman sandboxes, budget one kernel session keyring per running container under the Gateway service user's per-user quota. On a busy host, set `kernel.keys.maxkeys=2000` and `kernel.keys.maxbytes=200000` with `sudo sysctl -w kernel.keys.maxkeys=2000 kernel.keys.maxbytes=200000`, and persist both values in `/etc/sysctl.d/61-openclaw-keyring-quota.conf`. A `create keyring: Disk quota exceeded` error can mean this quota is exhausted even when the filesystem has space; inspect `sysctl kernel.keys.maxkeys kernel.keys.maxbytes` on the container engine host.

监视进程重新启动、准备情况、通道连接、存储和实际 session/model 故障。将事件警报保留在可能出现故障的网关之外。绿色 HTTP 根、安静的机器人或成功的 Access 登录不足以确定服务可以完成工作。

## Troubleshooting

| Symptom                                                       | Check                                                                                                              |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 浏览器正常工作；代理无法提供会话链接             | 设置本服务器的`gateway.publicOrigin`；重新加载后准备新的回合。                                       |
| 访问成功但网关拒绝连接            | 检查环回信任、转发的客户端地址、所需的身份标头和 `allowedOrigins`。               |
| 管理员以观察员身份登录                         | 分配真实配置文件的管理角色并授予经过验证的身份 `operator.admin`，然后重新连接。  |
| OIDC 迁移创建了另一个人                         | 验证登录电子邮件并将其别名明确链接到现有配置文件。                                  |
| GitHub 登录看起来正确，但发布使用另一个帐户 | 分别检查 system/agent/personal 发布选择和存储库 Git 身份验证。              |
| 聊天可以工作，但小部件失败                                   | 检查不同的沙箱来源、隧道端口以及该主机名上是否存在交互式访问质询。 |
| Node 加入收到 HTTP 302                                   | 在每个所需的路由上提供机器访问身份验证。                                                    |
| Shared sessions are missing or names do not link              | Check source group, node account/state, session command allowlist, receiver role, and verified numeric GitHub IDs. |
| 尽管有可用磁盘，更新仍失败                                | 在重试之前检查服务临时空间配额、文件系统元数据和保留的快照。                |

## When to split things up

- **单独的工作区或角色**（不得共享内存或文件的项目）：在一个网关上使用多个代理 - 请参阅[多代理路由](/concepts/multi-agent)。
- **相互不信任的用户、客户或组织：**单独的网关，理想情况下单独的OS用户或主机 - 请参阅[安全信任模型](/gateway/security/trust-model)和[安全](/gateway/security)。

## Related

- [为什么 OpenClaw：一起工作](/start/why-openclaw#working-together) - 团队协作集中在一处
- [多用户模式](/concepts/multi-user) - 所有权、参与者和所有者深度过滤
- [操作员范围](/gateway/operator-scopes) - 连接角色、范围和角色分配
- [Groups](/channels/groups) - 群组行为、提及门控和上下文可见性
- [Security](/gateway/security) - 一边界规则背后的信任模型
