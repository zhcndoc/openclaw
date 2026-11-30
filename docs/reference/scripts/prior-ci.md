---
summary: "CI 管理员登陆之前的确切证据和权限要求"
read_when:
  - "调查或维护先前的 CI 管理员准入和继承失败证据"
title: "优先-CI 管理员入场"
---

# <a id="prior-ci-admin-admission"></a> Prior-CI 管理员准入

PR CI 是默认的广泛证明。不要仅仅为了绿色而重新运行或重新推送。修复实际故障并在归因红色之前阅读 CI 发布的故障分类。下面的例外仍然需要确切的证据和现场权威。

The explicit `merge-run --admin-evidence <file> --confirmed-operator-admin` mode
is a separate immediate-squash admission, not a fallback from auto/queue or a
failed request. It verifies a prior successful CI attempt and its PR/head
provenance, binds the reviewed prior-to-prepared delta and scoped-check
attestations, and revalidates active organization/repository-admin authority and
effective review rules. The selected run's `head_sha` binds its tested commit;
its associated PR number and base repository bind PR provenance. GitHub can
refresh the nested PR head after a later push, so that snapshot does not identify
the historical tested commit. For attributed pre-existing failures only, it also
accepts repository write access plus active organization membership and the
actual writer's live `always`/`pull_requests_only` bypass of every effective
repository-owned CI-only ruleset. The ruleset must contain only GitHub Actions
`openclaw/ci-gate`; mixed review/security policy cannot delegate this exception.
Policy and grants are rechecked after CI/security inspection and retained with
the existing outcome. Scoped land authority includes this inherited-failure
exception; the confirmed-operator flag records that scope without asserting that
the bot is an administrator. No grant changes or alternate credentials occur.
Classic branch-protection discovery is not a prerequisite for landing. The
helper does not request `/branches/main/protection`, infer its absence from a
404, or require administrator access merely to inspect it. Applicable rules
supply required-check, review, and delegated CI-bypass evidence. The admin route
also pages GitHub's native per-PR required-check markers, bound to the prepared
head on every page. Requirements absent from the ruleset inventory use the
existing latest-run and publisher checks; failed, pending, or missing results
remain blocking. Optional failures and superseded runs do not become required.
These observations do not attest that an unreported classic requirement is absent.
GitHub evaluates the writer's actual permissions and applicable enforcement at
the exact-head merge request. A provider refusal is retained and investigated
under normal recovery, never retried through another writer or treated as
permission to change credentials.
Repository write access, organization membership, CI bypass, release environment
approval, and production deployment authority remain separate capabilities.
The original conflict-resolution route permits only
pending/skipped `openclaw/ci-gate`. An explicitly approved `pre-existing-failure`
attribution instead binds the current failed attempt, effective gate check-run,
tested merge/base, unchanged failure inputs, and inspected qualification artifacts.
Planned PR jobs finish after sibling failures; cancelled coverage stays unrun.

读取 `pr-failure-report` 或 `openclaw/ci-gate`： **具有匹配签名的预先存在的** 无需进一步归属；对于仅包含作业名称的 **pre-existing**，在归因失败之前检查 main 的失败测试。

历史取消的运行保留其经过测试的取消政策，并需要完整的作业和取消会计。独立归属的已取消 Node 测试、`check-prod-types` 或真实网关 UI 根可以分别使用 `failures[].failedStep: { number, workflowJob }`、`checks-node-core-test-nondist-shard`、`check-shard` 或 `checks-ui-e2e-real-gateway`。准入绑定其实时检查运行、完整步骤、单个失败执行步骤、时间戳和未更改的审核工作流程。生产类型和 UI 路线也匹配每个声明的源步骤及其有序时间线。 UI 路由仅允许其显式可选运行程序 setup/cleanup 对，并且需要在其审核的测试入口点之前成功构建私有 QA。其他步骤必须成功，否则可以通过成功的清理来跳过。将取消的结论保留在根证明中；这不是通过报道。除了验证者保留的历史跳过的 producer/missing-artifact 合约之外，抵押品取消作业的失败步骤仍然处于阻塞状态。它的次要证据仍处于取消状态，从未出现在因果根列表中；测试、清理和上传传输失败仍然被阻止。该评论保留了 `tests.result: "fail"` 以及 `tests.preExistingCi` head/run/attempt 的确切归属。普通合并准入拒绝审查；确认的管理路由必须验证相同的失败尝试。如果没有失败步骤绑定，归因已取消的 Node 根需要其匹配的实时 GitHub 操作检查运行和完整的 deadline/cancellation 注释、一致的 head/suite/timestamps、已过的截止日期、一个已取消的测试步骤、没有其他失败的步骤以及未更改的工作流程。在根证明中保留取消状态；它不是快速失败的抵押品或过渡性保险。手动或未经验证的取消仍然被拒绝。分支引起的或不明原因的故障、其他所需的检查、安全性和所需的审查仍然处于阻塞状态。精确头 `github_pending` 的准备工作仍在进行中。 GraphQL 拥有观察和调节； [protected REST PUT](/reference/scripts/github-transport#octopool-string-rewrite-protection) 拥有 SHA-pinned 调度。现有的保留结果拥有 `priorCiAdmin` 证据并保留其 baseline/prior 头部和测试的合并对象。确切的 PR/policy 事实和登陆母公司审核仍然适用；活跃的先前 CI 入场许可可以接受 [ 合并入场合约 ](/reference/scripts/merge-admission) 下经过验证的远期主要运动。有关证据字段和支持的策略限制，请参阅 [ 登陆工作流程](https://github.com/openclaw/openclaw/blob/main/.agents/skills/openclaw-pr-maintainer/references/landing.md#explicit-prior-ci-admin-landing)。

## Artifact-build failure with successful primary CI

The same confirmed admin route accepts an independently attributed failure in
`.github/workflows/ci-build-artifacts-testbox.yml` when primary `ci.yml` passed
on the exact prepared PR head. This is the supported artifact-build contract;
it does not admit arbitrary secondary workflows.

Keep `runId` and `runAttempt` bound to the failed artifact-build run, including
`tests.result: "fail"` and the review's `tests.preExistingCi`. Add
`primaryCi: { runId, runAttempt }` naming the separate successful primary attempt.
Retain the ordinary tested merge, baseline, artifact hashes, per-job attribution,
and scoped passing checks. Every failure's unchanged `sourcePaths` must include
the artifact-build workflow itself. Omit `aggregate` and `cancellation`:
all artifact-build jobs must be terminal and none may be cancelled.

Admission binds the failed jobs to current optional check-runs, their suite,
workflow, and attempt. A newer PR run of the same workflow invalidates this evidence; older successful
or skipped runs do not.
Primary CI's gate and `security-fast`, the combined CI/security status, and every
current required check must pass. Security Review replay verification uses the
primary CI run and attempt. Other failed or unfinished rollup contexts remain
blocking; the ordinary watcher and cancellation contracts are unchanged.

A PR bound to older tooling with no retained merge outcome can explicitly select
current official-main tooling for this one confirmed admin invocation:

```bash
scripts/pr merge-run <PR> --current-workflow --admin-evidence <file> --confirmed-operator-admin
```

The native lock, fresh official-main acquisition, complete wrapper verification,
exact review/preparation/head checks, and existing writer authority still apply.
Any retained outcome or unresolved merge capture blocks first admission.
The original binding is unchanged. The outcome retains `workflowAdmission`
with the binding and old/new sources; ordinary reconciliation and completion
continue through the original workflow. The new tooling must land through the
existing trusted workflow before use. Never edit a binding or invent a recovery
outcome to select unlanded code.

## <a id="requalification-on-a-busy-main"></a> 在繁忙的主干线上重新鉴定

管理员尝试重新验证经过验证的快进主要动作，最多 15 分钟和 32 轮，并报告每轮的已用时间。一轮必须在截止日期之前完成。持久合并性重新计算具有与第一个 UNKNOWN 投影相独立的 60 秒稳定窗口，并具有 2 秒、4 秒和 8 秒的退避。在保留意图或分派合并之前耗尽任一边界停止点。飞行中的读取可能会在截止日期后完成，但不能承认合并或开始另一轮。

每一轮都会刷新所需的检查和套件、审查和安全权限、作者成员资格和旁路以及主要内容。独立的 GitHub 读取与最多四个子请求同时运行。 REST 资质在观察和验证之间共享一份完整的检查清单；它在下一轮之前被丢弃。取消的根检查运行和注释也保持新鲜。已完成的历史尝试作业数据、测试合并和源对象相等性、准备好的头增量和操作员证据只能在不间断的、拥有锁的调用及其固定身份中重用。

历史证据先于共享检查清单和最终主要阅读。当前的审查和安全权限随后得到验证。有效的政策会在该工作之后、最终作者检查之前重新阅读，因此 CI-only 拨款不能放弃新收紧的要求。仅本地验证证明 main 的祖先和合并树，检查重叠和关键路径漂移，并将安全审查发布者的受保护源与该确切提示进行比较。丢失物品需要放弃现场权威，具体化准确的提示，并开始新一轮。批准撤销、新的失败套件、更改的出版商来源或非快进的主要运动仍然拒绝入场。审核后的头部、操作锁定和保留结果合约均未更改。
