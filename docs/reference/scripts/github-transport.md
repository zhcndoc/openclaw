---
summary: "GitHub 的观察、发布和受保护的 Octopool 调度 scripts/pr"
read_when:
  - "更改 GitHub 观察、发布或受保护的 PR 合并传输"
title: "PR GitHub 运输"
---

# <a id="pr-github-transport"></a> PR GitHub 运输

这些合约归`scripts/pr`所有；他们不授权公共写入或绕过所需的门。

## <a id="github-observations-and-publication"></a> GitHub 观察结果和发布

`OPENCLAW_PR_GIT` selects the Git executable. Startup checks that binary with a
10-second deadline before choosing wrapper code; Darwin process-identity Python
calls use the same deadline. PR metadata, repository authority, writer identity,
comments, contributor authors, and author permissions prefer REST, with GraphQL
fallback on confirmed primary core quota exhaustion. Review snapshots omit unused
check rollups, and preparation reads only the live head fields it consumes.
Repository discovery uses the CLI's local default and host resolution, without a
quota-dependent HEAD request. Host-qualified locators go directly to the API;
review metadata reuses the resolved URL.
Each PR-head observation and merge snapshot explicitly requests
`Cache-Control: max-age=0`: the relay revalidates that read and may publish its
result, while separate before/after observations must never reuse one cached fact.
The landing-snapshot GraphQL query must exactly match the shipped Octopool shim's allowlist; branch identity comes from the existing REST source-acquisition and cleanup reads.
Writer identity uses the protected CLI with included headers on both transports
to retain the native writer route. Reviewer assignment requires REST and verifies
the retained assignee. The CI watcher polls GraphQL summaries, expanding details
for failures or pending checks after CI succeeds; primary quota exhaustion selects
REST with complete check/status and workflow evidence. In `--completion ci-run`
mode, active polling revalidates the attached run and attempt-specific job pages
with REST ETags. Only a successful `304 Not Modified` reuses the previous body;
changed responses and new attempts replace that evidence. Missing ETags retain
ordinary fresh reads. Validators live only for this watcher and credential/host
scope. PR head, lifecycle, and conflict observations remain fresh each poll, and
completed runs do not reload job progress. `gh api --include` uses the protected
CLI’s native caller-authenticated route, not the pooled relay; authenticated
304s avoid GitHub’s primary quota but still make network requests and remain
subject to secondary limits.

成功的身份验证在一个 shell 操作及其嵌套工作树条目中重复使用；新的流程和改变的凭证选择需要新的探测。这种私有进程状态永远不会被继承或写入工件。 `merge_verify` 与 `replacementHead`、`autoMergeRequested` 和 `observation` 取得一项期权记录；空观察请求重新读取。存储库标识来自与其主要事实相同的 PR 观察。调用者通过源获取和托管门进行观察；在不可变的获取之后，获取仍然独立地重新读取完整的源标识。在传输准备之后，在每次 Git/GraphQL 写入之前立即重新验证发布，并在获取之前比较成功的发布观察。

PR-branch publication defaults to `OPENCLAW_PR_PUSH_MODE=auto`. Signed ranges
use Git; unsigned linear ranges use GitHub’s verified `createCommitOnBranch`
route when head-repository metadata is available. A range containing a merge
uses Git to preserve its parents and must pass the existing signature checks
or have the explicit `OPENCLAW_ALLOW_UNSIGNED_GIT_PUSH=1` override. Signature
checks cover first-parent commits, or all non-baseline task commits when an
authenticated publication baseline is present. The override does not
change the unsigned-linear default. Explicit `graphql` mode still refuses merge
ancestry. A Git permission failure can fall back to GraphQL only for a linear
range; a merge preserves the original Git failure instead. Uncertain outcomes
never authorize another publication.

The explicit pending-proof publication purpose always requires the original
signed Git commit. It rejects unsigned overrides and GraphQL commit aliases,
including permission-error fallback. Its canonical landing observation must
show no auto-merge request or queue membership before publication; missing facts
refuse. This purpose produces publication evidence only, leaving the correction
review and ordinary landing gates unresolved.

Ordinary immediate squash prefers REST. Explicit recovery of a validated retained
intent starts with GraphQL; normal fallback and immediate-only recovery gates
still apply. Admission reads switch transports only
for confirmed primary quota exhaustion or unsupported REST policy or mergeability
projections, including UNKNOWN; secondary throttles and access failures never authorize a switch. REST requires absence of merge queues, supported applicable rules, exact-head
publisher-bound checks, and the retained-outcome lifecycle. Classic-protection
discovery is not required; GitHub enforces it at the pinned merge request. It preserves configured message content
from pinned published commits or the PR body and leaves the title to GitHub.
Choose the transport before dispatch; never replay an uncertain mutation through
another API. Completion comments use the receipt observation's transport and keep
their one-attempt marker. Auto-merge, queues, admin admission, and non-squash merges
require GraphQL; GitHub has no REST auto-merge endpoint. Legacy hosted workflow
proof requires REST. Fallback never waives a required gate.
API failures preserve safe quota and retry metadata from the original response.
When that response has no usable HTTP framing, a separate GraphQL/core quota
probe is labeled supplemental and does not establish the failed request's reset.
Diagnostics never add automatic retries.

### <a id="octopool-string-rewrite-protection"></a> Octopool字符串重写保护

Keep `gh` on the Octopool shim; never disable string rewrite protection or select
the raw GitHub CLI to get a landing through. `review-init` resolves the repository
with the local `gh browse` command and a child-only URL-printing launcher. Older
Octopool versions reject this singleton command before their guarded best-effort
path. Upgrade to Octopool 0.7.1 or later; setting an explicit
host-qualified `GH_REPO=github.com/openclaw/openclaw` also avoids discovery while
preserving the subsequent authoritative API checks.

Ordinary immediate REST squash uses `gh api --method PUT repos/OWNER/REPO/pulls/NUMBER/merge-async
--input <absolute-file>` with JSON containing the full prepared 40-hex `sha`,
`merge_method: "squash"`, `merge_action: "direct_merge"`, `bypass_rules: false`, and
the inspected `commit_message`. It refuses stacked PRs because this workflow
reviews one PR. The outcome retains the returned UUID before polling; subsequent
`merge-run` calls read that UUID once and reconcile the authoritative PR/tree.
Acceptance and `enqueued` are not merge completion. Failed, expired, conflicting,
or lost responses never authorize automatic resubmission or another transport.
Existing auto/queue/admin and GraphQL-quota routes keep their own contracts; the
explicit [prior-CI admin route](/reference/scripts/prior-ci) still uses the synchronous `/merge` endpoint.
Async PUT and status GET prepend `-H 'X-Octopool-Require: merge-async-v1'` as the first
API option, before `--hostname`. This requires the structural async merge guard in
[Octopool PR #231](https://github.com/openclaw/octopool/pull/231): older protected wrappers reject the marker before rewriting or native
GitHub I/O. Upgrade Octopool if refused; never remove the marker or replay an
uncertain intent. Native `gh` and empty rewrite policies pass the harmless header
through without rewriting authority. No Worker deployment or credential change
is required. Checking a response after dispatch cannot replace this guard.
The shared GitHub subprocess owner stages internal
`--input -` payload bytes in a private temporary file, keeps child stdin empty,
and removes the file after synchronous completion. Keep the explicit SHA even
when newer Octopool can resolve a missing one. Auto-merge needs Octopool's protected auto-merge support
(openclaw/octopool#179), a numeric PR, `--squash --auto --match-head-commit SHA`,
an explicit `--subject`, and `--body-file`. The wrapper supplies GitHub's
current-head `viewerMergeHeadlineText` preview so repository title defaults stay
intact. Octopool 0.6.10 and `641ce3c` do not support that auto shape.

准备的审阅者分配使用确切的问题受让人 POST 和原始 `assignees[]` 字段。 Fork commit 发布声明其 GraphQL JSON 和 `--input`，因此守卫可以检查它； Octopool 的聚合输入限制仍然适用。本机 CLI 管理、非挤压、队列和自动取消变体不包含在上述可接受的形状中。不要用立即的 REST 合并替换它们，这会改变准入语义。阻塞的调度仍然遵循[保留结果恢复规则](/reference/scripts/merge-recovery)；通用保护错误不具有清除或重试意图的权限。
