---
summary: "查找公共 GitHub 问题和拉取请求，并阅读聊天旁边的项目"
title: "GitHub"
doc-schema-version: 1
read_when:
  - "您希望在对话旁边打开 GitHub 链接"
  - "您需要启用或禁用 GitHub 链接预览和阅读器"
  - "您希望代理搜索选定的公共 GitHub 存储库"
---

# GitHub

捆绑的 GitHub 插件向 [Control UI](/web/control-ui) 以及 `github_read` 和 `github_search` 代理工具添加了公共存储库链接预览和只读阅读器。它与 [GitHub Copilot 模型提供者](/providers/github-copilot) 是分开的。

## <a id="upgrading-with-an-existing-plugin-allowlist"></a> 使用现有插件白名单进行升级

以前位于核心中的 GitHub 预览现在属于捆绑的 `github` 插件。非空 `plugins.allow` 列表仍然具有权威性：如果它省略 `github`，则悬浮卡和阅读器都保持不可用，并且链接会在外部打开。 OpenClaw 是否在升级或 Doctor 修复期间将 **not** 添加插件到现有允许列表中。

要恢复预览，请将 `github` 附加到 **existing** `plugins.allow` 列表，而不删除其其他条目，然后在 **Plugins** 中启用 GitHub。保持 `plugins.deny` 和显式禁用条目与您的选择一致。 Doctor 解释了当隐式白名单排除阻止该功能时的恢复情况。要有意将其关闭并静音该通知，请设置 `plugins.entries.github.enabled: false`。

## <a id="read-an-item-beside-chat"></a> 在聊天旁边阅读项目

The plugin is enabled by default. Connect to the Gateway, then click a public
GitHub issue, pull request, or commit link in chat. The reader opens beside the
conversation with a GitHub icon and an **Open on GitHub** link. Hover or focus
an issue, pull request, or commit link to see its preview. Issue and pull request chips
show the full `owner/repo#number` reference, including shorthand references
resolved from the session repository. Descriptive link labels stay unchanged.
Login, OAuth, profile,
repository, and other general GitHub pages remain ordinary links: neither
native item previews nor the generic page-preview fallback fetches them.
A PR or issue URL inside a login redirect query does not make the login link
previewable.

A link to an item that already has a tab selects that tab. Links to other
supported items inside the reader open in their own tab, and **+** (or
**Link reader** in the Chat side panel's **+** menu) starts an empty tab where
you can enter a URL. Up to ten tabs stay in memory, and closing the page
discards them. The reader follows the session panel’s
responsive layout; on a phone it can sit below chat or expand with the panel.

The reader shows the title and description first, while checks and discussion
load independently. A quiet skeleton keeps the layout recognizable on a cold
open. File diffs load when you select **Files** or scroll near that section.
The reader includes discussion comments, published inline PR review comments
with file and diff context, commit comments, and expandable file diffs with line
numbers. PR discussion and inline review comments load concurrently. The
header separates the item state, author, change counts, and PR branches. **Overview**, **Checks**, **Files**, and **Discussion** shortcuts jump
to the relevant section without leaving the reader, and the section bar marks
the section you are reading. Content that arrives later, such as checks, does
not move the description.

Pull requests show check runs and commit statuses for the exact head commit.
The checks summary stays collapsed: it counts failed, in-progress, passed, and
skipped or neutral runs and names the failed ones. Expand it, or select **Checks**, to
inspect individual results grouped by state and open their source logs.
Pending, failed, passed, skipped, empty, and unavailable results remain distinct;
a partial response never implies that all checks passed, and reports how many
runs were not shown when the total is known. These results describe CI, not approval or merge readiness.
Use **Refresh** in the document header to fetch the current PR and its checks again. The previous
document stays readable while the refresh icon spins, and reloading sections
label their previous results until replaced. A changed head never inherits checks or diffs from the old head.
Retryable section failures stay beside the affected content; access or identity
failures clear the document.

描述和回复会在散文、表格、链接标签和披露摘要中呈现命名表情符号短代码，例如 `:white_check_mark:` 和 `:rocket:`。代码、URL、未知的短代码和简单的表情符号（例如 `:)`）保持原义。

HTML 描述和回复中的评论保持隐藏，匹配 GitHub；代码内的文字注释示例仍然可见。 Markdown 图像和独立的 HTML 图像附件可以内嵌显示。 GitHub 插件通过网关匿名获取公共用户附件，包括 GitHub 的附件重定向，因此它们不需要浏览器 CORS 标头。请求不发送 GitHub 凭据、cookie 或引荐来源网址。解析器支持最多 2 个 MiB 的 PNG、JPEG、GIF 和 WebP 附件。如果解析失败，阅读器保留原始的anonymous-CORS图像路径；仍然无法加载的图像保留全尺寸的外部链接。每个加载的文档都会限制并发请求和缓存的图像数据；关闭其选项卡或替换文档会停用该缓存。脚本和连接策略不变；远程内容无法运行脚本或应用程序小部件。

## <a id="ask-the-agent-to-read-an-item"></a> 请客服人员读取项目

Give the agent a public GitHub issue, pull request, commit, or Actions workflow-job URL. The
`github_read` tool reads it through the Gateway and returns the title, description,
applicable discussion and review comments, file changes, and pull request checks.
It accepts `url` and optional `refresh: true` to fetch current content.

For an Actions URL such as
`https://github.com/OWNER/REPO/actions/runs/RUN_ID/job/JOB_ID`, the reader returns
the completed job's name, run/job IDs, conclusion, commit SHA, and complete lines
from the last 64 KiB of its log. Earlier output is explicitly marked omitted with
`partial` and `bodyTruncated`. Logs are fetched fresh, redacted, and treated as
untrusted content; they do not establish that omitted output was read. Running,
expired, deleted, or inaccessible logs return an error. GitHub may require the
selected identity to have Actions read access even for a public job. The Gateway
keeps download URLs and credentials private. Job links in the UI continue to open
on GitHub; this tool does not rerun jobs or download log archives.

This tool works for permitted sandboxed agents without GitHub credentials or
outbound network access inside the sandbox. The Gateway selects the invoking
agent's managed identity, or uses the same service-token, native identity, and
anonymous fallback as the reader. The tool cannot select another agent or expose
the credential. Current invocation, tool and identity authority remain required
through delivery, including cached reads.

`github_read` 包含在编码配置文件和默认沙箱工具白名单中。显式工具允许列表和拒绝规则仍然具有权威性。如果您维护自定义沙箱允许列表，请包含 `github_read` 以允许它。禁用 `github` 将删除该工具以及 UI 读卡器。该工具读取已知的参考文献；它不会搜索、发布、编辑或合并 GitHub 内容。

A GitHub read or search does not by itself prevent [model fallback](/concepts/model-failover).
If the primary model reports a billing error after the lookup, a configured fallback can still answer.

以下同样的限制也适用。检查 `partial`、`bodyTruncated`、`commentsTruncated`、`filesTruncated` 和单独的 comment/patch/check 标记；有界结果并不能证明完整的讨论或差异已被阅读。

## <a id="ask-the-agent-to-find-issues-or-pull-requests"></a> 要求代理查找问题或拉取请求

将 `github_search` 与选定的公共 `repository`（例如 `openclaw/openclaw`）一起使用。为每个呼叫选择 `kind: "issue"` 或 `kind: "pull"`。当您需要两种时分别搜索； GitHub 应用程序用户令牌每个查询需要单一类型。可选的 `query` 关键字与文本匹配，`state` 选择 `all`、`open` 或 `closed`。省略查询以仅使用过滤器。查询文本是文字：不接受 GitHub 限定符、引号、反斜杠和括号，并且布尔词不能扩大存储库范围。引用的关键字必须符合 GitHub 的 256 个字符的搜索限制；如果该工具拒绝长查询，请使用更少或更短的单词。

每次调用最多返回 20 个项目，按最近更新的顺序排列，其 URL 为 `github_read` 可以打开。从 `page: 1` 开始，然后对返回的 `nextPage` 重复相同的过滤器。空 `nextPage` 结束可用页面。 `incomplete: true`表示GitHub没有完成搜索； `limited: true` 表示存在超过前 1,000 个匹配项。优化查询或过滤器，而不是假设任一结果都是详尽的。随着 GitHub 上的问题和拉取请求发生变化，结果可以在页面之间移动。

搜索使用与阅读相同的网关持有的身份和当前调用权限。在搜索之前和交付结果之前，所选存储库必须是公开的。该工具包含在编码配置文件和默认沙箱白名单中；如果需要，将 `github_search` 添加到自定义白名单。显式拒绝规则和插件禁用仍然适用。速率限制错误包括 GitHub 的重试延迟（如果可用）。搜索不会发现存储库、搜索私人内容、发布、编辑或合并。

## <a id="enable-or-disable-the-plugin"></a> 启用或禁用插件

在Control UI中打开**Plugins**来管理GitHub插件。对应的配置是：

```json5
{
  plugins: {
    entries: {
      github: { enabled: false },
    },
  },
}
```

通过正常的网关配置流程应用配置。功能更新可删除禁用的阅读器，而无需重新连接浏览器。禁用后，该插件不会贡献任何读卡器或悬停卡，并且 GitHub 链接会在外部打开。

## <a id="limits-and-unavailable-content"></a> 限制和不可用的内容

- 该阅读器是公用且只读的。在 GitHub**上使用**Open 用于私有存储库、发布评论或合并拉取请求。
- Previews and reader documents use the selected agent's OpenClaw-managed GitHub
  account (its own or the shared agent account). If the agent has no managed
  account, they use an explicit `gateway.controlUi.github.token` when set, or
  the Gateway's native GitHub identity (`GH_TOKEN`/`GITHUB_TOKEN`, then its
  GitHub CLI login). When no credential is available, they use GitHub's shared
  anonymous IP quota of 60 requests per hour. Authenticated documents remain
  public-only: the reader checks repository visibility and identity before
  returning fresh or cached content. Identity changes abort stale requests.
  Attachment images remain anonymous.
- 每个评论收藏仅限20条； PR 讨论和内嵌评论有单独的限制。最多显示 30 个已更改的文件。
- PR 检查每次检查运行和提交状态最多使用一页，并最多显示 100 个结果。不完整或不可用的检查保留 GitHub 的链接。
- 长文本和补丁是有界的。不完整的内容会被标记，而不是作为完整的对话或差异呈现。
- 未缓存的悬停预览共享两秒的上游请求预算。缓慢的头像或合著者查找被省略；缓慢的所需元数据返回可重试的不可用错误。完整读取器保持其较长的请求超时。
- Hover previews are shared for one minute across readers using the same GitHub
  identity. Concurrent requests share a fetch, but each reader must still have
  access when the result arrives. Expired previews can appear with a stale marker
  while one background refresh runs. The hovercard displays that cached response
  immediately; reopening or prefetching it after the 30-second stale-cache backoff
  reads the refreshed metadata. An already-open card does not poll for updates.
  Cached delivery checks the current credential
  once; each upstream dispatch also checks it. **Refresh** waits for current metadata.
  Refreshes use GitHub ETags for unchanged item and commit responses; identity
  changes, eviction, or a failed refresh retire those cached responses. Repository
  visibility is checked again for every authenticated refresh.
  Anonymous author and coauthor avatars are shared across previews for five minutes,
  including concurrent reads and previews of different items. Expired images remain
  visible while one background refresh runs; updated images appear with a subsequent
  preview load. Metadata and repository access checks remain scoped to the selected
  GitHub identity.
- 慢速预览读取（500 毫秒或更长）身份准备、cache/load 等待、交付凭证检查、元数据渲染、可选装饰和上游 authentication/network 等待的日志阶段持续时间。网络计时涵盖响应标头； metadata/decorations 包括响应主体读取。这些诊断忽略了 URL、项目内容和凭据。
- **Refresh** requests the current item again. Rate limits, deleted items, and
  unavailable services show their specific explanation in the reader and hovercards,
  including GitHub's retry delay when available. Cached preview details stay visible
  with the failure notice. Use the reader's **Retry** or **Refresh** action, or **Open on GitHub**;
  the server's API quota is separate from your signed-in browser session.

## <a id="plugin-author-integration"></a> 插件作者集成

GitHub 使用 [Plugin SDK](/plugins/sdk-overview/host-hooks#docked-link-readers) 中的通用对接链接读取器贡献。该插件拥有 URL 匹配、GitHub API 请求、缓存以及将源数据映射到被动读取器模型中。 Control UI 拥有选项卡、布局、安全渲染和键盘交互。

## Session-bound Enterprise previews

When `gateway.github.host` selects an Enterprise host, the plugin also advertises
an exact-host, session-scoped reader. It uses the foreground session's repository
and the selected GitHub App identity. Factory requests require the current signed-in
operator's `session-item-read` proof and existing repository admission; a pasted
URL cannot select another repository or borrow a different person's credentials.

Private previews finish under that request's authority. Their UI cache is scoped
to the connection, agent, and session; document caches also include the host,
repository, and prepared reader identity. Access denial stays an error, rather than
falling back to anonymous page metadata. Repository redirects require reopening
an updated session target. Public `github.preview`, `github_read`, and
`github_search` retain their public-repository contracts.
