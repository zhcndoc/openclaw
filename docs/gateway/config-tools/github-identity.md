---
summary: "tools.github：共享托管 GitHub CLI 身份、其刷新及其执行边界"
read_when:
  - "为代理提供共享托管 `gh` 身份而不是本机凭据"
  - "检查哪些执行路径接收启动绑定凭证"
  - "设置代理提交的 Git 作者"
title: "配置 — 代理工具的 GitHub 身份"
---

`tools.github` 选择代理执行所使用的共享托管 GitHub CLI 身份，并定义哪些执行路径接收其凭证。

## File an issue from a project conversation

Ask the agent to file an issue in the conversation’s registered GitHub project.
The `github_publish` action `create_issue` takes a title and optional body, not a
repository URL. The Gateway checks the requester’s session and project access
and posts with the agent’s selected GitHub account. A guest can use it from
their own conversation in a public project without a worktree, a PR, or GitHub
credentials in the sandbox. Success returns the issue URL. If the result is
unconfirmed, check the project’s issues before trying again.

To leave a top-level comment in that project's repository, call `github_publish`
with `action: "create_comment"`, `issueNumber`, and a Markdown `body`. The Gateway
posts comments on the session's working PR without a separate approval. The target
must match its selected PR association or current publication, including the
GitHub host and repository. Comments on other issues or PRs in that repository
still require approval of the exact target, account, and text. The tool cannot
select another repository. Success returns the comment URL; check the thread
before retrying an unconfirmed result.

## Add a pull request assignee

With full operator write access, inspect the open pull request first, then call
`github_publish` with `action: "add_assignee"`, the same `pullRequestUrl`,
its observed `expectedHeadCommit`, and one GitHub login in `assignee`. The
Gateway uses its configured GitHub identity. Existing assignees are preserved,
and an already assigned login does not trigger another write. A successful
result confirms the login on the pull request. If GitHub does not confirm the
assignment, check the PR and the managed identity’s repository permissions
before retrying.

## Session GitHub App reader

A configured `tools.github` (or complete agent override) with
`kind: "app-installation"` selects a GitHub App installation for explicitly
admitted session reads. The `app` object specifies `appId`, `installationId`,
`accountId`, exact `repositories` (`id` and `fullName`), `permissions`,
`privateKey` (a SecretRef or resolved signing key), and `keyVersion`.
The existing managed `profileId` identifies the selection.

This reader verifies the configured issuer, App, installation, permissions, bot,
and exact repository set before returning a short-lived token. The request owns
revocation and must finish cleanup before returning private content. Existing
publication, background, and shell execution paths do not acquire App tokens.
Select a native or OAuth identity to run agent tools; App selections support
foreground session reads only. OAuth and native GitHub selections retain their
existing behavior.

An individual repository read can select one configured repository by its full
name. Admission and the installation token cover only that repository, even
when the App configuration lists several. Changes to the complete configured
App selection still invalidate the pending read. App signing-key SecretRefs
from the system and every agent are excluded from agent execution, including
when the executing agent selects OAuth or native credentials instead.

In Factory GitHub mode, session reads additionally require the current person's
verified account on the configured Enterprise host. A one-use, short-lived proof
binds that account, profile, session lifetime, and item digest to the existing
Factory repository-admission broker. Only an authenticated direct-local system
administrator connection can redeem it. A request field cannot supply the
person's identity, and admission never falls back to a human or native token.

## `tools.github`

默认情况下，GitHub CLI 身份是本机的。当省略 `tools.github` 时，本地代理工具、Codex 工具和代理设置将遵循正常的 `gh` 分辨率：网关进程中的 `GH_TOKEN` 或 `GITHUB_TOKEN` 优先，其次是运行时用户的 `gh` keyring/config. Git 作者来自所选代理的工作区。

网关 GitHub 读取和发布 PR 帐户选项可重复使用成功的 `gh auth token --hostname github.com` 读取长达 60 秒，与凭证验证缓存匹配。因此，主机 `gh auth login`、`logout` 或 `switch` 更改最多可能需要 60 秒才能出现在这些读取表面上。并发读取共享一个本机查找。 OAuth 关闭、配置文件替换或轮换以及断开连接清除本机令牌缓存。环境令牌、托管配置文件凭据、调用者权限和会话访问仍会实时检查；出版物获得自己的实时本地凭证。失败的令牌读取和匿名访问缺席证明不会被缓存。

The Gateway also samples secret-free native configuration facts in its GitHub
lifecycle, without GitHub API verification or per-turn credential discovery. Only
authoritative absence narrows built-in OpenClaw `github_publish` listings to
credential-free readiness and original-request receipt observation;
`github_identity_status` and public readers remain available. Unknown discovery
results and configured but unhealthy identities retain their authenticated action declarations; execution still checks
current credentials and authority. Another agent’s possible delegated publisher
also keeps the declaration unknown rather than claiming all publishing routes
are absent. This does not cache absence for credential reads or discard accepted
publication work. Native configuration is sampled during maintenance, normally
every 60 seconds. Existing sessions keep their first tool listing across background
discovery and internal wakes; new sessions, changed tool configuration, or an
explicit tool refresh use the latest selection. Native and SDK harnesses without
this session-owned declaration pin retain their existing GitHub action listings;
this change does not narrow Codex creation-time tools or rotate its warm threads.
Their execution still checks current credentials and authority.

Publication credentials read from native `gh` storage retain their configured issuer
in the child environment, even when the Gateway's ambient `GH_HOST` is unset or
points elsewhere. Ambient Enterprise tokens still require a matching issuer.

Use **Settings → Profile → GitHub accounts** to see **My GitHub**, the **Shared agent account** (`tools.github`), and every agent's account together. Every agent without its own account uses the shared agent account; an agent's account, own or shared, serves its commands, its authenticated dashboard data, and **Publish PR** unless you choose My GitHub. Administrators change the shared account there, and give one agent its own account (`agents.entries.<id>.tools.github`) from that agent's row; the shared account and other agents stay unchanged. **Agents → Tools** shows the selected agent's account read-only. A personal connection is separate from `tools.github`: it supports explicitly selected Gateway-brokered publication and does not change agent shell credentials, shared defaults, or verified sign-in identity. See [GitHub connections](/concepts/user-model#github-connections).

OpenClaw 显示一次性用户代码，旁边有 **复制代码** 按钮；单击代码会完整选择它以进行手动复制。打开固定的 `https://github.com/login/device` 链接，粘贴代码，并批准 `repo`、`workflow`、`read:org` 和 `gist`。后两者是 GitHub CLI 最小经典代币合约的一部分。网关拥有设备代码、令牌交换、帐户验证、私人管理的 `gh` 配置文件和轮换刷新令牌。设置和刷新不会在浏览器响应中返回凭据，也不会将其放入配置、日志、命令参数、脚本或模型运行时环境中。 OpenClaw-owned 本地执行程序仅通过其私有进程启动环境接收访问令牌，如下所述。

OAuth 访问令牌将在大约八小时后过期。网关在到期前刷新它们，验证持久的 GitHub 帐户 ID，并自动替换同一私有配置文件中的凭证。新的本地执行启动使用刷新后的凭据；已经运行的本地执行程序会保留其启动令牌，直到退出。在访问令牌过期后重新启动长时间运行的 shell。过期或被拒绝的刷新令牌显示为 **Reconnect required**。刷新永远不会阻止网关启动。

托管配置文件和个人出版物使用 `github.com` 及其公共帐户验证端点。企业存储库设置保留该颁发者绑定。 Enterprise 存储库读取和共享发布需要绑定到所选 Enterprise 主机的本机凭证；单独的发现服务凭证还保留其声明的主机绑定。

**使用 PAT 代替** 保留细粒度的个人访问令牌设置作为显式替代方案。浏览器将粘贴的令牌放置在秘密存储中作为一次性切换。在使用 GitHub 的 `/user` 端点验证提供的凭证之前，网关会硬删除该切换。两个设置路径都会写入帐户拥有的私有 `gh` 配置文件，而不更改主机的全局 GitHub CLI 登录名或 OS 密钥环，默认 Git 作者身份为帐户的标准 GitHub noreply 身份，并且仅存储无秘密的 OpenClaw 配置：

```json5
{
  tools: {
    github: {
      profileId: "ghp_0123456789abcdef0123456789abcdef",
      kind: "oauth",
      gitAuthor: { name: "Automation User", email: "automation@example.com" },
    },
  },
  agents: {
    entries: {
      reviewer: {
        tools: {
          github: {
            profileId: "ghp_fedcba9876543210fedcba9876543210",
            gitAuthor: { name: "Review Agent" },
          },
        },
      },
    },
  },
}
```

省略 `agents.entries.<id>.tools.github` 将继承系统标识。代理对象是完全托管的覆盖。设置分别显示有效身份和选定的配置范围，因此编辑 **System** 永远不会伪装成代理覆盖。如果配置的托管配置文件丢失、无令牌或损坏，GitHub 状态将报告 `configured_unavailable`，而不是报告本机帐户。网关代理的发布验证所选配置文件自己的凭据并将其固定到每个子操作；丢失的配置文件无法将发布重定向到本机身份验证。普通代理 shell 执行继续使用共享或每个代理选择，执行边界如下所述。

托管身份选择 `gh` CLI/API 帐户和可选的 Git author/committer 元数据。 OpenClaw 准备一个非秘密覆盖，其中包含私有 `GH_CONFIG_DIR`、环境令牌清理和配置的作者字段。对于本地执行，它不会安装凭据帮助程序、重写 SSH 远程文件、添加 HTTP 授权标头或以其他方式覆盖现有存储库的 Git 网络凭据。命令仍然使用 `PATH` 上现有的 `gh`，包括任何操作员管理的保护或缓存包装器。

对于 OpenClaw- 拥有的 `exec` 和 `host=gateway`，包括 Pi `exec` 和 Codex `gateway_exec`，本地启动所有者会在每个进程启动之前立即读取并验证所选配置文件。它将 `GH_HOST` 固定到该配置文件的主机，并将访问令牌仅放置在匹配的私有子凭证系列中：`github.com` 和 `*.ghe.com` 的 `GH_TOKEN`，或 GitHub Enterprise Server 的 `GH_ENTERPRISE_TOKEN`。另一个系列以及`GITHUB_TOKEN`和`GITHUB_ENTERPRISE_TOKEN`均被清除； `GH_HOST` 是默认值，而不是对显式 CLI 主机选择的限制。批准有效负载和共享运行环境仍然是非秘密的。丢失、无令牌、错误主机或不安全的配置文件会在命令启动之前拒绝本地执行，而不是允许本机密钥环回退。这也适用于可能间接调用 `gh` 的命令。重试之前重新连接或更改 GitHub 身份选择。即使配置文件随后消失，启动的命令也会保留其选定的凭据；下一次执行启动时会再次读取配置文件。

**托管 Codex 执行使用相同的主机拥有的边界。** 当选择托管 GitHub 身份运行时，OpenClaw 将禁用 Codex-native shell 执行并通过其主机拥有的执行工具路由命令。这些工具保留执行代理的选定配置文件、调用者权限、批准检查和取消生命周期。丢失或不可用的托管配置文件会拒绝执行，而不是回退到本机帐户；重试之前，请重新连接或更改“设置”中的身份。如果没有托管选择，本机 Codex 默认值将保持不变。此路由不会将网关凭据导出到普通的配对节点执行。

On packaged Windows Gateways, the credential reader reuses the known native dependency redirect
from Gateway startup. Exec environment overrides do not change the reader's redirect roots.

选择不同的身份或继承目标将为新运行选择另一个配置文件。已承认的运行会保留其先前的配置文件选择，并且已启动的本地执行进程会保留其启动令牌，直到退出。停用的配置文件将在下次网关重新启动时清除，因此更改此设置不会立即撤销凭据。

如果清理无法读取目录的标识，它将保持该目录不变，记录包含路径和原因的警告，并继续检查其余配置文件。丢失的目录将被跳过而不发出警告。

托管配置文件提供执行和协调身份；它们不是 OS-user 安全沙箱。在同一 OS 帐户下具有不受限制的主机执行的进程可以访问帐户拥有的文件，包括托管 `gh` 配置文件。当需要对抗性隔离时，使用 OpenClaw 沙箱、专用主机或专用 OS 用户。

OpenClaw `worker-turn` 云工作人员通过其私有启动信封接收最后一个后台准备的共享身份。绑定身份不会等待转弯路径上的 GitHub 发现。此绑定不依赖于 `allowInSandbox` 或角色的 `sandbox: "required"` 策略，因此请勿让不得使用共享帐户的人员远离工作人员配置文件。工作人员将访问令牌写入其一次性状态目录中的私有每回合配置文件。当存储库绑定的轮次保持授权时，工作人员心跳会从同一选定帐户更新该配置文件；稍后的 exec 启动使用更新的令牌，而运行命令则保留其启动令牌。当调用者、会话编写者、布置或所选配置文件失去权限时，续订将停止。在回合承认的命令和飞行中的凭证写入解决后，配置文件将被删除；上述 OS-user 限制同样适用于工作主机。密封的工作启动器为每个 `exec` 子级提供与本地执行程序相同的启动时凭证绑定。 GitHub CLI必须安装在worker主机上；该捆绑包包括启动器，而不是 `gh`。签出使用会话拥有的分支和 GitHub 存储库的 HTTPS `origin`； HTTPS Git 身份验证使用 `gh auth git-credential`，并清除了继承的凭据帮助程序。提交和推送直接发生在工作人员身上。协调将文件内容返回到网关工作树，而不是提交历史记录。每次启动时，当本地分支落后时，工作人员都会将其结帐快进到 `origin` 上的会话分支，从而引入较早工作人员推送的历史记录；一个分歧的本地分支保持不变。配对设备自己的 GitHub CLI 登录名不用于此绑定。

Repository-checkpoint publication uses this same selected execution account for the worker’s private Git fetch and integration, independently of the account selected for the final GitHub API/ref/PR writes. The execution account must read the source/head and target/base repositories (one repository in the non-fork case). Each integration owns a fixed credential snapshot bounded by the native transfer deadline and known credential expiry; rotation, removal, selection changes or caller cancellation stop the attempt. It does not borrow an ended turn’s profile or launch a new model turn. Missing execution credentials or repository access fail closed without forwarding a personal publisher token, minting background App grants or falling back to anonymous access. See [Publish with your account](/concepts/user-model#publish-with-your-account) for the saved-request recovery actions.

OpenClaw sandboxes exclude the Gateway's managed GitHub credentials by default; the [per-agent sandbox opt-in](/gateway/config-tools/github-identity#sandbox-opt-in) enables them for an agent's own Docker or Podman sandbox. Ordinary node-host exec and Codex `remote-exec` placements still do not receive these credentials. The `github_publish` tool remains available for remote-exec sessions: it records a bounded publication request without credentials or repository authority. After the exact workspace result is reconciled and accepted, the Gateway commits remaining changes as the verified effective GitHub user, pushes the authoritative session branch through a one-shot HTTPS credential helper, and creates or reuses a pull request. New PRs are open by default; `draft: true` explicitly creates a draft. Updates preserve the existing PR state.

The default sandbox tool policy also allows `github_publish` in managed Gateway conversations, including their first turn. The tool uses the same Gateway publisher and does not require `allowInSandbox`, a managed GitHub profile mount, or GitHub credentials inside the sandbox. Explicit tool denies and restrictive custom allowlists still apply. Offering the tool permits a publication request, not publication from an unbound workspace or an unavailable GitHub account: the Gateway checks the current workspace, caller, and selected credential when the tool is invoked. Missing or invalid credentials return the existing retry or reconnect guidance without falling back to another account.

Publication may wait until the requesting turn finishes and its workspace is accepted. When the Gateway appends the result to the session transcript, clients subscribed to session messages receive a `session.message` event. This does not start another agent turn. When the authorized task also includes review, CI repair, or landing, the agent must arrange a separate continuation before ending the requesting turn. A draft PR or publication receipt does not complete a landing request.

A publication that creates a PR uses the request's `title` and `body`. The first commit the branch adds to its base supplies each omitted field. For example, **Publish** in the Control UI supplies neither field. The PR body omits the commit's trailers. A branch with no commit of its own, such as a repository checkpoint publication, is titled `Publish <branch>`. The publication commit keeps the requested title, or `Publish <branch>`, as its subject.

Use `github_publish` with `action: "inspect_pr"` and `pullRequestUrl` to inspect
an existing PR authored by a currently verified GitHub account linked to the
requesting person. A linked account can also continue a PR authored by the currently
selected shared publisher when GitHub identifies that account as an author,
coauthor or committer on a commit in the PR. This works across conversations.
Contribution is checked against numeric GitHub account IDs on the current PR head,
not names, PR-body credit or unpublished local commit trailers.
The URL must name a PR on the configured GitHub host. Copied
Files, Commits and Checks links, query strings and comment or review anchors
resolve to the same canonical PR. The Gateway checks numeric account identity, current session access and the selected
shared publisher. A private repository also requires current repository access
for the linked account; shared credentials alone do not grant a guest that access.
A currently authorized maintainer with full operator write permission can inspect
another person's PR through the shared publisher without linking a personal GitHub
account. The current selected caller capability and session access are checked
throughout the action; a previous maintainer turn grants no authority to later turns.

Inspection returns the canonical PR URL, author, state, base and head repository
IDs, branches and observed commits. Closed and merged PRs retain their state;
a deleted head repository returns a null head. Later operations must check their
own write eligibility, current authority and head state before making changes.

This action makes no GitHub or workspace writes, creates no publication receipt,
and does not bind or prepare the PR in the conversation. Its result is data,
not authority for another action. The separate `inspect` action below keeps its
existing full-operator and session-publication requirements.

Do not use `inspect_pr` as a credential preflight for the managed publisher.
A PR authored by that publisher is not necessarily authored by an account linked
to the requesting person. For the current conversation's existing publication,
read metadata with `edit` without a title or body. For new work, use `publish`;
it checks the selected publisher at the publication boundary. A bot-authored PR
from another conversation is not eligible for import just because the publisher
created it; a guest needs the verified contribution described above. Without that
credit, continue in the original publication conversation or ask a full-write
maintainer to assist.

For an open PR prepared or originally published from this conversation, `refresh_base`
selects its current GitHub destination before integrating the base into the
managed workspace. This includes a base branch changed outside the conversation.
Ordinary publication then continues the same PR and head branch. The Gateway
checks the current workspace, requester and shared publisher; an original
publication receipt does not grant permission to import another person's PR.
Prior receipts retain the destination recorded for their own publication, and
recovery verifies accepted effects against the original PR before another write.

If someone else pushes to that PR's head branch, publication refuses to overwrite
their commits. Call `prepare_pr` with the PR URL in the same conversation. It
starts from the head this conversation last published, merges the newer head into
the saved work, and returns any conflicts. The next publication appends to the
same PR. This also works when the managed publisher authored the PR, as long as
the PR author is the publisher account recorded for this conversation's
publication. Assigning a new session owner does not change who can prepare it:
the creator or a currently authorized full-write maintainer can prepare it.

For this recorded publication in public base and head repositories, a personal
GitHub link is not required; the currently selected publisher must still match
the recorded publisher. Private repositories and imports of other PRs retain
their linked-account and repository-access requirements for guests.
An update receipt for an imported PR does not give a guest the author's identity,
even when its branch name matches the conversation's branch. Preparation records
whether this conversation had already published the PR before its first binding
and preserves that fact through refresh and recovery. Existing bindings retain
their continuation behavior.

To import your own existing PR into a local conversation, use `github_publish` with
`action: "prepare_pr"` and `pullRequestUrl`. This action is offered only in
sessions with a writable managed sandbox or an ordinary local Docker or Podman
sandbox; sessions that run directly on the host do not see it. A separate
inspection call is
optional: preparation verifies current linked authorship or publisher-PR contribution, repository access,
original head and publisher write eligibility again. A current full-write
maintainer can also prepare or continue the target PR in another person's
conversation without being its creator or the PR author. This uses the same
shared publisher and writable sandbox, preserves the guest's permissions and
identity, and keeps current authority through any preparation handoff. The request
can be made in one message or established earlier in the conversation before the
URL arrives.
An explicitly empty managed workspace can receive the PR without selecting a
project first. If it has no PR base history and an accessible registered project
already provides that history, preparation asks you to start a session in that
project before fetching. This preserves the empty workspace's files and avoids
repeating a full-history download. Existing managed projects must match the PR's head or base
repository.

An ordinary conversation without a project ends its active turn, prepares a new
session-owned workspace, and resumes in the same conversation. When its PR base
matches an accessible registered project, preparation uses that project's shared
Git history, including for a PR whose head belongs to a fork. Existing files
stay in their original source; earlier message links open them read-only,
including downloads and relative HTML assets. The Files panel shows the current
PR workspace. Sibling conversations keep their original source. Open editors
from before the transition cannot overwrite a same-named PR file; reopen the
current file before saving.

Queued input, background commands or unread results, pending children, terminals,
and remote workspace work prevent adoption. Preparation preserves that work and
asks you to finish or observe it before retrying; it does not cancel or drain it.
Input already being prepared retains its original source. New input after
adoption uses the PR workspace.

Initial preparation of an already managed workspace requires a clean workspace without dirty, untracked, or
unpublished work, except for a PR this conversation published, described above. Otherwise it preserves that work and asks you to keep or finish
it separately before continuing. A clean workspace receives exactly the verified
PR head's files, even when the selected project's published base is newer than
the base recorded by the PR or comes from a different project branch. Preparation
verifies that newer history against the project's recorded source branch in its
original repository; a clean checkout with unpublished commits remains
protected. Preparation keeps an already managed directory and sandbox scope, and records the original PR
association. The sandbox's current branch and HEAD remain intact; the source
files are staged for work on the PR.

The conversation's PR display follows the prepared original PR, even before a
new publication. It reads the PR's current status without implying that a newer
remote head has been imported. A changed or inaccessible association clears the
previous card. Guests can read only their own prepared PR in their own authorized
conversation, using their current verified GitHub identity and repository access.
This does not grant general GitHub browsing or additional write actions. Private
PR metadata and CI details use the same trusted identity as the own-PR check.
Ordinary temporary GitHub failures retain the same association's last verified
status with a warning; a failed own-PR authorization clears it.

Repeating a completed preparation of the same head preserves later edits without
resetting or synchronizing source files. An explicit refresh adopts the PR's
current destination and updates its review comparison, including after its base
branch changes. A destination-only change preserves staged and unstaged edits,
local commits, and the original PR head; it does not merge the destination into
that head or change GitHub's selected base. The agent uses the user's intent to
continue recoverable work and asks a focused question when the intended change
is materially ambiguous. `inspect_pr` supplies current branch and commit facts
when needed; restoring the old destination is not a prerequisite.
If the remote PR head has advanced,
an explicit refresh with `prepare_pr` integrates that head and preserves subsequent
guest work. Resolve returned `conflictPaths`, then repeat with
`conflictsResolved: true` and `expectedHeadCommit` set to the returned `headCommit`.
If a file has both staged and unstaged changes, commit its staged changes first;
refresh refuses that case so its index-only version is not lost. The returned review base is the common ancestor of the accepted PR
head and its base, so an older PR head does not make newer base work appear to be
deleted.

Content acquisition errors identify the failed Git stage and retain a bounded,
redacted native reason. A fetch timeout, failed object inventory, and objects
still missing after a successful fetch are reported separately. A commit-fetch
timeout directs you to a new session in the PR's base project, where Git can reuse
its history, instead of repeating the same full-history download. Successful
commit acquisitions retain `refs/openclaw/fetched/<sha>` in the source repository
so later fetches can advertise the acquired history even before PR preparation
finishes. Content-only hydration does not create these refs.

An interrupted preparation retains the same accepted source for retry while
reconciling the current destination for its review comparison.
If recovery returns `headChanged: true`, it completed that original accepted
head while GitHub has since advanced; repeat preparation to integrate the newer
head. Preparation makes no GitHub writes
and is not a publication receipt.

After preparation, `refresh_base` integrates the PR's target branch into the saved
source. A fresh refresh reads the current target branch ref, even when GitHub's PR
details still name an older base commit. It preserves the accepted PR head,
original branch, and requester permissions.
Finish pending `prepare_pr` conflicts before refreshing the base; finish pending
`refresh_base` conflicts before preparing another head. A retry completes its
already accepted base first, even if the target advances or changes; refresh again
to integrate the newer target. Repeating preparation after base integration retains
the integrated history in the review comparison.

After preparation, ordinary shared publication appends changes to the original
PR's head repository and branch. It preserves the PR number, author, existing
commits, discussion and draft state, including an update that reverts the original
contribution completely. The Gateway rechecks current requester eligibility,
including linked authorship or publisher-PR contribution for guests, repository access, publisher permission
and remote head before pushing. A fork
can use GitHub's maintainer-edit permission without granting the publisher direct
write access to the fork. Publisher credentials remain outside the sandbox.

A remote change not already accepted through preparation or an earlier successful
publication refuses the update and preserves local work until preparation
integrates it. An interrupted push is
reconciled against its original commit and PR before another write; it never
creates a replacement PR. When confirmation is pending, the accepted request
retains its `requestId` and `requested` or `publishing` status. Finish the turn
and await that request's result in the conversation; do not submit another
publication to recover it. Inspecting the remote PR does not settle the
publication receipt. The Gateway's existing recovery continues the original
request and reports its result without starting another agent turn.

Local workspace snapshot staging allows up to ten minutes while Git reports
progress, with a three-minute idle limit. Capture failures identify the staging phase
and the reason, preserve the source index, and suggest what to inspect before
retrying. A large file, scan, or buffered Git output can reach the idle limit
even while Git is working.

After preparation, existing metadata, readiness, fixed re-review and evidence
actions select the original bound PR, including before any new push and when an
older publication exists in the conversation. Read it with `edit` first. Its
result includes `pullRequest` (URL, repository and branch), rather than claiming
that preparation produced a `publication` receipt. For these imported actions,
send the observed `expectedHeadCommit` without `requestId`; receipt-backed actions
still require their publication's `requestId`. Every guest action rechecks the
current linked authorship or publisher-PR contribution and private repository access. Writes also recheck current
head and publisher eligibility; a changed target or authority refuses the action.

Full-write operators can inspect, close or merge the bound original PR through
the same existing actions and head preconditions, without linking the guest's
GitHub identity to their own account. Existing child-session selection and guest
restrictions remain in force. Preparation does not grant merge or close access,
and an administrator joining does not elevate later guest turns.
Keep the updated Gateway when continuing an imported workspace; older versions
do not understand this association.

Use `github_publish` with `action: "edit"` to change the current session's shared
PR title or description without publishing source. Read the current metadata with
`{ "action": "edit" }`, omitting `expectedHeadCommit`, `title`/`body` and
`expectedTitle`/`expectedBody`. Then send its top-level `headCommit` as
`expectedHeadCommit`, its publication `requestId`, and only the fields to change,
each paired with its observed `expectedTitle`/`expectedBody`. The observed head can
be newer than `publication.headCommit`; editing metadata does not rewrite that
historical receipt. Other receipt-backed actions still require the receipt head.
Keep the attribution, publication marker and footer unchanged in the full body.
Omitted fields stay unchanged. Edit accepts no child-session selector. It never synchronizes, stages, commits or
pushes workspace files, and never changes PR lifecycle state. Closed PRs are read-only.
An unsuccessful later source publication does not hide the existing PR from edit.

To edit an existing PR without importing its source, include `pullRequestUrl` with
`action: "edit"`. Read first, then repeat the same URL with the observed
`expectedHeadCommit` and field preconditions. Do not send `requestId` for an
explicit URL. This target takes precedence over any PR already associated with
the conversation and returns `pullRequest`, not a publication receipt.

The Gateway verifies the current requester's linked authorship, publisher-PR
contribution or authorized maintainer access, repository identity and private
repository access. An
inspection does not grant later authority. GitHub must permit the metadata write;
source branch push permission and branch protection do not govern this operation.
The conversation keeps its current workspace and PR association. After an
uncertain response, read again with `action: "edit"` and the same URL before
retrying, without the old write preconditions.

Stale observed values are rejected. This is not atomic GitHub compare-and-swap:
external edits or pushes can race the PATCH. A head change detected after dispatch
can mean the metadata was applied but confirmation failed. After a lost response,
the Gateway rereads the same PR; already-applied values need no second write.
Before retrying uncertainty, read again with `action: "edit"` and the same
`pullRequestUrl` when explicitly selected, without reusing the previous write
preconditions. Omitted action or `publish` still publishes workspace source; its
title/body are creation-only and do not edit an existing PR.

Guests can mark their own current session's shared draft ready for review with
`github_publish` and `action: "ready"`. First read its state with `action: "edit"`,
then supply that publication's `requestId` and `expectedHeadCommit`. Readiness
changes the draft state without publishing more source or merging the PR. It
accepts no child or arbitrary PR selector. After an uncertain response, read with
`edit` before retrying; an already-ready PR returns its observed state.

To request another ClawSweeper review, use `github_publish` with
`action: "request_review"`. Read the PR with `edit` first, then pass its observed
`headCommit` as `expectedHeadCommit` and any publication `requestId`. To select an
explicitly identified PR, supply the same `pullRequestUrl` on both calls and omit
`requestId`. The Gateway verifies the current requester's linked authorship,
publisher-PR contribution or maintainer authority and repository access. This works without importing source,
binding a workspace, or publishing from the conversation; an explicit URL takes
precedence over its existing PR.

The Gateway posts exactly `@clawsweeper re-review`; comment text, review focus,
other commands, child sessions, and source ref selectors are not accepted.

The result confirms only that the comment was posted and includes its URL.
ClawSweeper decides whether to accept the request and complete the review. Use
`github_read` to inspect feedback. A lost or invalid write response is uncertain:
read existing PR comments before making another request, since the comment may
already exist. The Gateway never retries the comment POST automatically. Closed
or merged PRs reject this operation; publisher credentials remain on the Gateway.

Use `github_publish` with `action: "upload_evidence"` to upload inspected image or
video proof from the current conversation's sandbox workspace to its existing
shared GitHub.com PR. This action is offered only in active sandboxed sessions
that can verify file provenance. Read the PR with `edit`, then supply its
`requestId` and
`expectedHeadCommit`, plus `evidence` containing a workspace-relative `path`, the
inspected lowercase `sha256`, and `sizeBytes`. Inspect and redact the media before
uploading. PNG, JPEG, GIF, WebP, MP4, MOV and WebM files up to 10 MB are supported;
the bytes must match their filename type, digest and size. Absolute paths, remote
URLs, other mounts and arbitrary repository or PR selectors are not accepted.
The Gateway retains the selected publisher credentials and checks the current
creator, role, session, publisher and PR before sending.

An `evidence.status: "uploaded"` result supplies the attachment URL and inspected
byte facts, with `publicAccess: "unverified"`. Use `edit` to include that URL in the
PR body and verify reviewer access afterward; upload acceptance alone does not
establish public accessibility. An `unconfirmed` result can follow an accepted
write whose response was lost or invalid. The Gateway never retries that upload;
reconcile the original attachment before requesting another transfer.
If upload authority changes after the request begins, the denial also warns that
an attachment may already exist.

A person with full operator write access can request landing in the same conversation, including a guest-created sandboxed session. The agent uses `github_publish` with `action: "inspect"` to read the session's completed shared publication and its current GitHub state. After review and required checks, `action: "ready"` marks its draft ready and `action: "merge"` merges it. To close the PR without merging, use `action: "close"` after inspection. All three writes require the inspected `expectedHeadCommit` and, for a publication receipt, its `requestId`; merge also requires an explicit `mergeMethod` (`merge`, `squash`, or `rebase`). GitHub still enforces repository permissions and merge requirements. These operations do not enable auto-merge or delete the branch, workspace, or conversation.

To land a PR that this conversation did not publish, such as one from another session or opened outside OpenClaw, pass its `pullRequestUrl` on each `inspect`, `ready`, `merge`, or `close` call, without `requestId` or `publishingSessionKey`. The same full operator write requirement applies, and the conversation's workspace and any bound PR stay unchanged. The action runs through the shared publisher, so full operator write on the Gateway is the trust boundary: grant it only to people who may merge the repositories that account can merge.

Squash landing uses the current PR title read by the merge action as the commit subject, including for a one-commit PR whose original subject differs. Contributor trailers remain in the commit body. Merge and rebase methods retain GitHub's existing commit-message behavior.

对于委派工作，代理必须明确选择孩子的 `publishingSessionKey`。即使授权人员自己的工作区不符合发布条件，其托管父级对话也会收到这些 PR 操作；该父级的发布仍然不可用。网关验证发布会话是否属于此会话，并将操作绑定到其记录的 PR。更改的出版物或 GitHub 标题需要再次检查和审查。如果操作的响应被中断，请在重试之前检查同一出版物；已经准备好、已经合并或已经关闭的请求将返回其观察到的状态，而无需再次写入。关闭会保留分支、工作区和对话历史记录；它不会重新打开已关闭的 PR。检查失败或凭据不可用会使保存的工作完好无损。

The tool schema and instructions stay stable across turns, including privileged inspection, merging, closing and child selection. For agent tool calls, those actions require the initiating person's current full operator write authority at execution; internal System scopes alone do not grant it. Guest turns retain their own publication, current-PR metadata editing and readiness, including after admin participation in the conversation. Each action rechecks the initiating person's current authority at the Gateway. Admin participation does not elevate the session or later guest requests, and publication never grants merge authority. The Gateway keeps the publisher credentials and executes only the requested operation; the agent remains responsible for review, testing, and sequencing the landing request.

The Gateway prepares the shared identity for worker launch in the background when a session requests it, and refreshes observed sessions after GitHub configuration, credential, or workspace changes. Idle session rows do not trigger credential discovery. Worker turns consume the last prepared result without waiting; removing a workspace binding retires its old fact. Worker launch still validates current identity authority before attaching any credential.

The built-in, Codex, and Copilot tool surfaces offer `github_publish` immediately in managed Gateway conversations, independently of that background credential discovery. `github_identity_status` reports the selected account and setup or reconnection needs; it does not grant publication. Standalone local runs, detached runs, and runs with tools disabled do not acquire these managed publication tools. Harness options cannot replace the host's decision, and tool profiles and Gateway authorization still apply.

发布阶段工作空间通过普通的 Git 属性转换进行更改。它保留未更改的提交文件字节，包括现有的 CRLF 行结尾，而不是重新规范化不相关的跟踪文件。

<a id="workflow-and-ci-changes" />

Session-only write access can publish ordinary source changes from the requester's own sessions through the configured shared account. Membership in another session does not grant that publication authority. Changes to GitHub Actions definitions in `.github/workflows/*.yml` or `.github/workflows/*.yaml` require the original requester's full operator write authority. This includes committed edits, deletions, and renames. If an accepted snapshot changes those definitions, publication preserves the saved work and asks a maintainer to publish it, or asks the requester to restore the definitions before requesting publication again. The check compares exact paths, modes, and blobs (including deleted definitions) with the published branch or original pull request base. Unchanged published definitions remain allowed. An update inherited unchanged from the authenticated target branch is also allowed when the published definition still matches their unambiguous common ancestor. Newly authored changes and conflicting resolutions still require full write authority, even when the result matches the target branch. Repository-only checkpoints can inherit target-only workflow updates from a diverged source when the complete source-side commit graph proves a unique common ancestor. Ambiguous ancestry and previously copied workflow contents do not prove a safe merge and still require a maintainer. Each ancestry proof is bounded to 1,000 source-side commits and 32 additional ancestry boundaries; larger or unrelated-root histories also require a maintainer.

This is an OpenClaw requester-permission check, not a GitHub token-scope check. Reconnecting the publisher or granting its token additional scopes does not grant the requester full operator write authority.

This check covers only workflow definition files. Workflows commonly run code from the pull request branch, such as package scripts, local actions under `.github/actions/`, and repository scripts. When the checkout's `origin` is the upstream repository, publication pushes the session branch into that repository, and its `pull_request` workflows run with repository secrets. If people with session-only access publish, point the checkout's `origin` at a fork owned by the shared account. Publication then pushes to the fork and opens a pull request against the parent repository's default branch, and the shared account no longer needs write access upstream for publication. By default, GitHub withholds repository secrets from `pull_request` workflows triggered by forks. That isolation does not hold when a private repository sends secrets to fork pull requests, or for `pull_request_target` workflows that run pull request code; review those workflows separately. Publication creates open pull requests by default, or drafts when explicitly requested. It never merges, approves, or changes the state of an existing pull request. Same-conversation landing requires the shared account to have merge access to the PR's base repository. Protect that base branch with required reviews and checks, without granting the shared account bypass permission. A publication-only account can remain unable to merge.

本地会话拥有的工作树可以在 Control UI 中使用相同的 **Publish PR** 操作。网关从当前会话所有权派生受管工作树、存储库、分支、基础和头。它从不接受来自浏览器或模型的那些权威事实。发布重试使用持久请求 ID、精确提交标记、远程分支观察和头分支的拉取请求查找，因此网关重新启动或丢失响应不会创建重复的提交、推送或拉取请求。

Automatic shared-publication recovery waits one minute after the first failed attempt and two minutes after the second. After three failed attempts, or a failed attempt on a receipt at least one hour old, it stops GitHub effect recovery and marks the receipt failed with an unconfirmed outcome. If that settlement fails, later attempts retry settlement without repeating GitHub effects. Each request has its own cooldown; an unsettled request still prevents later requests from overtaking it in the same worktree. The attempt count, cooldown, and latest diagnostic reset when the Gateway restarts, but receipt age still bounds failed recovery. Recorded effects and saved work are retained.

For a local managed worktree, the next publish call recovers an unfinished publication with a recorded head before accepting a new request. It returns the original request's outcome; later edits require a subsequent publication. Recovery uses the original requester and target. If observation remains unavailable, the refusal preserves the original diagnostic and names the exact `github_publish` readiness call and request ID. Readiness only observes. An operator must inspect the Gateway's publication recovery warning and repair the reported workspace, repository, or publisher access problem before recovery can finish. Publisher accounts are in **Settings → Profile → GitHub accounts**.

During cooldown, publication status includes the remaining wait and the latest failure. Base-fetch failures identify the failed stage and native reason, including timeouts, with bounded, redacted Git diagnostics in status and the recovery warning. Inspect the original branch and PR, repair the reported access, connectivity, or Git-object problem, and let recovery reconcile the existing request. A failed observation does not establish that a push or PR creation failed; do not request a replacement publication to recover it.

Repository-backed cloud publications target the authenticated repository's default
branch (the parent repository for a fork). A continuation keeps its recorded PR
repository and base branch. Source branches, tags, and commits select input, not
the destination. After activation, a background fetch refreshes `origin/main`
without delaying turns or changing the editing index; failures are advisory.

Publication merges the accepted checkpoint with one observed target tip in private
worker Git state. It preserves the saved input and any later editing changes. When
retained history has exactly the checkpoint's tree, the merge uses its original
ancestry. Conflicts preserve the checkpoint and appear in the receipt. Recovery
uses the recorded worker destination or required profile without starting a model
turn; unknown custody is not replaced. Retained compute and runtime reconnects
require normal dispatch admission. If current startup authorization is needed,
retry the same request from the original signed-in account. New requests still
require the exact authoritative disk to be attached for capture; a stored mirror
cannot replace an unknown disk owner.

Retry an unavailable shared request with unchanged content and idempotency key before
any publication commit or external write. Reopening rechecks the original requester,
selected publisher, and current session authority. During recovery, a retry returns
the existing ID without publishing again. Follow it with `readiness`.
After branch rejection, recovery can extend a later managed commit for the same
input, requester, and account only if the recorded commit, remote head, and original
open PR match. It never force-pushes or edits PR metadata. Other branch changes stay
rejected. Recorded or uncertain effects keep their reconciliation rules. API errors
report bounded exit, signal, timeout, and HTTP status, not command output.

在发布期间，如果请求连接关闭或发布权限结束，已接受的 PR 响应仍会完成其拥有的接收。成功的本地分支更新同样会完成其匹配的索引事务，同时执行保留工作区所有权。本和解不授权再次推送或PR创建；未经确认的结果保留其现有的恢复或个人确认要求。

If an update reached an existing PR before that PR closed, recovery recognizes
the accepted commit and the original publication receipt, including after its
branch is deleted or the accepted tree is merged. It settles the same request
against that PR without reopening it or creating a replacement. A
recovered publication result records the accepted update; it does not mean the
PR is still open. Inspect its current state before making a new, explicit
publication request for further work.

在创建发布提交或更改本地分支和索引之前，网关会验证接受的提交是否与经过身份验证的拉取请求基础共享 Git 历史记录，以及发布的分支是否不存在或是否是接受的本地头的祖先。重新创建本地分支或使其引用日志过期不会使共享提交历史记录失效。失败的查找不会被视为不存在的分支。在新的本地发布更改之前，重新定位的、落后的或不相关的分支将被拒绝并带有恢复指南。已启动的请求拥有的索引事务的恢复仍首先运行。推送是以精确观察到的远程头或分支缺失为条件的，因此并发分支更改会被拒绝。代理从不重写已发布的历史记录或自动重写本地历史记录。

To refresh an existing PR, preserve its published history and apply the intended edits on top of the published head. For an imported original PR, preserve local work until its updated source has been explicitly accepted; never create a replacement PR or redirect its publication to another branch. For ordinary session-created PRs, if rewritten history is intentional, use a new session branch and a replacement PR instead. Do not merge the old published history back merely to make a rebased branch pushable.

当远程和本地头匹配、接受的索引和工作区与该树匹配、并且头已经具有发布标记和所有当前所需的贡献者预告片时，对未更改内容的单独请求会重用拥有的开放 PR，而无需新的提交。第一个发布仍然创建一个请求拥有的标记，包括已经提交的工作；缺少贡献者信用也需要一个新的标记。仅存储库检查点发布已经拒绝未更改的发布树，如 `no_changes`，并仅扩展其记录的发布头。它不能对该分支进行外部更改；如果记录的头不再匹配，则从新会话分支发布预期的检查点。这些路径保留其现有的重试和来源合同。对于 title/body-only 编辑，直接更新 PR 文本，而不是请求工作区发布；重复使用 PR 不会更新其文本。

验证证明哪个帐户回答了 GitHub API 请求。状态报告凭证类型、访问过期、刷新可用性、OAuth 范围和 Git 作者，同时区分丢失的凭证、未经验证的传输故障和 GitHub 速率限制，而不返回 `gh` 诊断。在确切的存储库操作成功之前，存储库特定的授权仍然未知； `/user` 不证明写访问权限。

删除代理覆盖或选择本机凭据会在配置更改后删除关联的本地刷新记录。已经运行的本地进程可能会保留旧的配置文件及其当前的访问令牌，直到它们退出、重新启动或令牌过期，而新的运行会立即使用更新的身份。此本地更改不会撤销 GitHub 处的授权；需要时，将其与 OAuth 应用程序的 GitHub 设置分开撤销。

Control UI GitHub previews, the side reader, and the `github_read` and `github_search` tools use the selected agent's effective managed GitHub identity, including an inherited system identity. An unavailable managed identity produces an actionable error rather than switching to another credential. Without a managed selection, they use an explicit `gateway.controlUi.github.token` service credential if configured. Otherwise, for `github.com`, they use the Gateway's native GitHub identity (shown in Settings as **Shared agent account**): `GH_TOKEN` or `GITHUB_TOKEN`, then the Gateway user's `gh` login (cached for 60 seconds). If no native credential is available or verified, they fall back to anonymous public access. Set `gateway.controlUi.github.host` to match `gateway.github.host` for Enterprise service access; an omitted credential host means `github.com`. Previews remain public-only, and their caches are scoped to the credential and host. Project discovery continues to use the separate service credential. When this SecretRef is explicit, OpenClaw excludes its exact environment or store name from agent execution. A custom name does not clear unrelated `GH_TOKEN` or `GITHUB_TOKEN` values used by native identity; a ref named `GH_TOKEN` or `GITHUB_TOKEN` excludes that exact variable.

如果预览或详细视图报告“GitHub 请求不再有效”，请再次打开它以重试。这描述的是中断的请求，而不是对您的 GitHub 帐户的更改；无需重新连接 GitHub。

## <a id="sandbox-opt-in"></a> 沙箱选择加入

`agents.entries.<id>.tools.github.allowInSandbox` 是一个可选布尔值，默认为 `false`。当代理需要在其自己的 Docker 或 Podman 沙箱内进行 GitHub 访问时，在代理的托管身份上启用它，例如网关上的发布代理，其中每个人类角色都需要沙箱：

```json5
{
  agents: {
    entries: {
      release: {
        sandbox: { mode: "all", scope: "agent" },
        tools: {
          github: {
            profileId: "ghp_0123456789abcdef0123456789abcdef",
            allowInSandbox: true,
            gitAuthor: { name: "Release Agent", email: "release@example.com" },
          },
        },
      },
    },
  },
}
```

使用代理现有生成的`profileId`；该示例是一个占位符。此设置仅适用于代理，并且在全局 `tools.github` 下不被接受。替换或重新连接代理的托管标识会保留此设置；删除代理覆盖会清除它。省略它或将其设置为 `false` 会保留现有的沙箱行为：`GH_CONFIG_DIR` 不存在，并且 `GH_TOKEN` 和 `GITHUB_TOKEN` 为空白。

通过选择加入，OpenClaw 通过现有沙箱绑定管道仅在 `/openclaw/github` 上以只读方式安装该代理选定的托管配置文件，并将 `GH_CONFIG_DIR` 设置为该容器路径。沙盒 exec 接收与主机 exec 相同配置的 Git 作者和提交者元数据。启动所有者在每次 exec 启动之前验证配置文件，并在上述匹配的 `GH_TOKEN` 或 `GH_ENTERPRISE_TOKEN` 系列中私下转发其访问令牌，而另一个系列以及 `GITHUB_TOKEN` 和 `GITHUB_ENTERPRISE_TOKEN` 都被清除。所选配置文件的 `GH_HOST` 通过容器启动得以保留。丢失、无令牌或不安全的配置文件将拒绝执行；它不会退回到另一个身份。网关继续拥有凭证刷新，现有进程保留其启动令牌。

启用或禁用此设置会更改容器的安装。如果其沙箱已在运行，请在重试之前使用 `openclaw sandbox recreate --agent <id>`； OpenClaw 保留正在运行的容器并拒绝重复使用过时的安装。

沙箱镜像必须包含 GitHub CLI 命令的 `gh`，并且 GitHub 请求仍然需要沙箱现有网络策略下的网络访问权限。 OpenClaw 不安装 Git 凭证助手或更改 Git 网络身份验证； Git 使用沙箱内配置的遥控器和凭证助手，就像在主机上一样。该配置文件是只读的，因此通过网关而不是沙箱内的 `gh auth login` 运行凭证设置或轮换。

有效的 `scope: "shared"` 拒绝身份注入并记录命名代理的警告，因为该容器可以为其他代理提供服务。角色所需的沙箱使用其有效的每个创建者隔离，并支持选择加入，即使配置的默认范围是 `"shared"` 也是如此。当启用选择加入时，其他沙箱后端会拒绝配置；他们不会将托管配置文件复制到远程环境。

只读安装可保护配置文件免遭修改，但沙盒代码可以读取和使用其凭据。每个选择加入的代理都会在 `openclaw security audit` 中生成 WARN 结果。仅对其沙盒代码受该帐户的 GitHub 访问权限信任的代理启用此功能。
