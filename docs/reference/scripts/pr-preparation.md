---
summary: "scripts/pr 的准备、校正审查、源获取和门绑定"
read_when:
  - "更改 PR 准备、校正审查、源采集或门绑定"
title: "PR 准备"
---

# <a id="pr-preparation"></a> PR 准备

在发布前使用集中的本地检查，并使用 PR CI 进行广泛的证明。一旦更改构建并且其重点测试通过，就打开准备好的 PR；不要在 PR 套件运行之前保留它。下面可选的完整证据模式描述了支持的机制，而不是在 PR 之前运行广泛套件的要求。 ClawSweeper 评论仅供参考；合并入场不会等待机器人评论。

审核转换可识别提交合并或变基解决方案后保留的冲突元数据，包括重命名的文件。每个阶段都必须与其源提交的精确模式和同一路径上的 blob 相匹配，或者是通向提交的解析路径的唯一 Git 检测到的重命名源。不明确或未检测到的重命名仍然会拒绝而不更改索引；保留本机恢复的转换日志。

Unknown working-file bytes remain refused, even when empty. Explicitly authorized
[review-file salvage](/reference/scripts/pr-tooling#salvage-an-unknown-file-in-an-interrupted-review-checkout)
preserves one selected preimage and restores its journaled source without changing
HEAD, the index, journal, or workflow binding. Ordinary replay still owns completion.

For blobless partial clones, checkout first resolves its target without lazy fetching and explicitly fetches a missing commit through the canonical source transport, retaining the blob filter and normal history negotiation. Transition recovery then prefetches missing target blobs in batches of at most 1,024. Only those blob fetches skip local-history negotiation; both fetch paths skip automatic maintenance and leave refs and `FETCH_HEAD` unchanged. Worktree admission runs after prefetching, followed by one restore so file/directory replacements remain intact. Final checkout disables lazy fetching so a missing object fails visibly. A failed blob prefetch retains the transition journal for retry.

- 默认代理切换未设置 `OPENCLAW_PR_GATES_REMOTE` 并使用 `merge-run --auto-merge`；显式设置 `OPENCLAW_PR_GATES_REMOTE=github` 选择相同的模式。准备记录`github_pending`装订在已出版的抬头上，无成功证明印章。合并需要完成本地审核、准确准备的头部以及强制执行的`openclaw/ci-gate`；它拒绝已知失败的必需检查，接受待处理的检查，并跳过单独的托管工作流验证及其同步 CI 观察程序。 GitHub 强制执行所需的 CI/security 检查和审查；智能体保留跟进的责任。此模式用 PR 的强制门替换单独预定的 Testbox 证据；现有的完整证据模式仍然可用。接受的请求返回待处理状态，而不是完成状态。遵循维护人员技能的轮询节奏，调查故障和冲突，并通过本机恢复进行协调，直到验证合并和清理。保存已接受或不确定的结果记录；切勿盲目重新提出请求。没有隐式管理或 REST 后备适用于待定门准入；显式授权[prior-CI admin准入](/reference/scripts/prior-ci)是一种单独的模式。
- `prepare-run`、`prepare-gates` 和 `prepare-push` 的门模式验证发生在 PR 读取、锁定获取或准备证据停用之前。选择一种模式：GitHub-挂起调用清除`OPENCLAW_TESTBOX`；已完成的托管证明清除 `OPENCLAW_PR_GATES_REMOTE`。未知或矛盾的选择器必须在不替换保存的证据的情况下失败。此验证不会阻止合并结果协调，其保留意图拥有恢复。
- 仅当明确需要旧的完整本地门时才设置 `OPENCLAW_PR_GATES_REMOTE=local`。 `OPENCLAW_TESTBOX=1` 未设置远程选择器时保留完整的托管模式；将其与显式 `OPENCLAW_PR_GATES_REMOTE=github` 结合起来仍然存在冲突。
- An ordinary incoming READY review blocked before preparation can [upgrade its workflow](/reference/scripts/pr-tooling#upgrade-an-incoming-ready-review) with `--incoming-review`. This preserves the exact reviewed source and does not create preparation or proof; run ordinary `prepare-run` afterward.
- An already-published ordinary READY preparation can explicitly [upgrade its workflow](/reference/scripts/pr-tooling#upgrade-an-ordinary-ready-preparation) without inventing a correction finding. The exact source and review remain retained; old gate authority is invalidated and fresh native qualification is required.
- Normal `prepare-init` requires incoming-head READY. To resolve a validated incoming NEEDS WORK review with BLOCKER/IMPORTANT findings, explicitly use `scripts/pr prepare-correction-init <PR>`. This initializes correction preparation only, preserving the incoming review and contributor ancestry. Commit the fixes, then use `prepare-correction-review-init` to create a separate exact-candidate JSON review template. JSON alone is authoritative; validation renders its summary. Independently review the full corrected candidate and explain resolution of every required incoming finding. Gates, push, sync and merge require that candidate's READY review unless the maintainer records [exact-head acceptance of pending proof](#accept-pending-proof-at-an-exact-published-head); changing the candidate or incoming review invalidates either decision. Discussion/rejection verdicts cannot use this route. This does not change canonical-wrapper trust or permit use of an unlanded wrapper on another PR. Correction publication accepts exact-candidate `github_pending` as a pending disposition, never successful proof. Publication rebinds its target only through the verified identical-tree local/hosted receipt; sync and merge preserve that binding. Merge still requires exact prepared-head auto-merge admission, the enforced `openclaw/ci-gate`, and no known failed required checks; live review/security rules remain enforced. Completed gate modes and the separately authorized protected Crabbox pending route remain available.
- 在本机更正发布后，新传入的 NEEDS WORK 审查可以在现有的干净、已签名的准备分支上继续使用 `scripts/pr prepare-correction-continue <PR> --expected-head <retained SHA> --expected-tree <tree OID> --incoming-head <hosted SHA> --incoming-review <review JSON OID> --publication-receipt <push|sync> --publication-oid <receipt OID>`。使用 `git hash-object --no-filters` 选择确切的当前 `.local/review.json` 和本机 `prepare-push-result.env` 或 `prepare-sync-result.env` 字节。发布收据必须将旧的传入准备连接到具有相同 local/hosted 树和保留祖先的新托管头；托管头必须是保留候选人的祖先。所有者在更换权限之前重新检查实时 PR 身份、签名的后代、干净的分支、准确的元数据和操作托管。它将之前的准备、更正、发布、基线和门控证据复制并验证到 `.local/prep-evidence.*` 中，然后在不更改 HEAD、索引或源文件的情况下撤销其主动权限。新收到的评论和元数据保持不变。中断的元数据安装保留在现有的过渡日志中，并且只能使用相同的保留身份和证据来恢复；在解决报告的阻塞后重新运行确切的延续。不要重置准备分支或删除保留的转换证据。继续后，初始化并完成新的精确候选校正检查并运行本地门；之前的 READY 评论和门印仍然是历史记录。
- A reviewed, signed correction blocked by its old baseline can use `scripts/pr prepare-baseline-refresh <PR> --expected-head <candidate SHA> --baseline <main SHA> [--resolutions <file>]`. First integration also accepts the unchanged, signed incoming head after `prepare-correction-init` when its exact current review is NEEDS WORK with actionable findings. This admission creates a candidate for review; it does not approve or resolve those findings. Its signed binding records `incomingSource: true`, retains the incoming review bytes, and preserves existing preparation evidence as history. A changed source or an existing baseline binding still requires the corrected-source or successor review contract. The selected baseline must belong to the invocation's privately captured main ancestry. The native owner rechecks the live incoming PR identity, exact preparation branch, clean source, review bytes and operation lock. It derives the complete product delta from the unique source/baseline fork, applies only those paths to the selected baseline, and signs a candidate with the preparation source as first parent and baseline as second parent. It preserves the source commit's Git-parsed `Co-authored-by` trailers in the generated commit message, including signing requests; it never copies other source trailers or binding markers. Source credit containing control or line-separator characters refuses before a candidate or request is created. It does not perform an unrestricted merge or accept a caller scope list. Content replay uses built-in Git text merging over exact private blob files, independent of worktree attributes or configured merge drivers. Competing add/add, deletion/type changes and NUL-containing binary edits require explicit resolutions.
  Conflicts require a regular JSON manifest with `version: 1`, `pr`, `sourceHead`, `baselineHead`, `forkBase` and `resolutions`. Each resolution names one computed conflict `path` and exact `base`, `source` and `baseline` entries (`{mode, oid}` or `null` for absence). Its `resolved` value is either `null` for deletion or `{mode, file, sha256}`; `file` is a regular file relative to the manifest directory, and its exact bytes must match the SHA-256. Missing, extra, stale or duplicate entries refuse. Gitlinks, directory/file collisions and native artifact paths refuse. The command reports resolved Git blob IDs for independent review; it retains those IDs and modes, never mutable resolution filenames.
  Before replacing active authority, the owner copies and verifies prior preparation/review/build/gate evidence in `.local/prep-evidence.*`. Incoming review bytes stay unchanged. The existing transition journal retains the signed binding bytes, and recovery validates the same source/target/branch before restoring files and compare-and-swapping the preparation ref. Partial transitions refuse review and publication. Do not delete their journal or retained evidence, reset the branch, or waive operation-lock recovery. After completion, initialize and complete a fresh correction review, then select native gates for that exact candidate before normal publication. Old proof remains historical. Validation reconstructs the immutable refreshed tree and includes the original product paths even when the baseline already contains them, plus every later fixup path. Later signed fixups remain supported; the initial refresh still refuses a second materialization. A separately reviewed source can explicitly use `scripts/pr prepare-baseline-successor <PR> --expected-head <SHA> --expected-tree <OID> --expected-review <OID> --predecessor-head <SHA> --predecessor-binding <OID> --baseline <SHA> [--resolutions <file>]`. This is new source admission, not a refresh retry: every selected identity must match the signed READY correction and active predecessor. Its signed version-1 binding adds `sourceAdmission`, retaining the predecessor identity, exact source tree/review, and byte inventory of the entire retained proof chain. Validation recursively reconstructs every predecessor and resolution, preserves the original incoming review and complete product/fixup scope, and rejects changed proof. Recovery can finish only that exact admitted journal; it cannot authorize another successor. Signature, tree, predecessor and transition-state replay completes before live PR revalidation. Invocation-local prepared facts bind exact evidence bytes and worktree state; bounded local checkout, branch, binding and lock checks guard each authority installation, file restoration and final branch CAS. Recovery reconstructs these facts from the same journal rather than accepting persisted facts as new admission; a late refusal retains the journal and already authorized partial installation. The new candidate requires fresh independent correction READY before gates; prior READY/proof remains historical. An unlanded implementation must never self-admit a feature: independently review and land this dependency through the existing trusted wrapper before use. Gate and publication policies are unchanged.
- PR 源获取绑定了由实时 PR 元数据验证的全头 SHA。该确切提交处的现有直接任务拥有的目标引用可以与 Git 的 check-out/rebasing 分支检查重用；缺失、移动、符号或隐藏的引用保留规范源获取及其 filter/error 行为。发布验证使用保留的 `pr-<PR>` 引用，避免在它已经与准备好的头匹配时再次获取。两条路径都会验证确切的提交，并重新检查头部 SHA、分支和存储库身份在获取期间保持不变。 GitHub的异步`refs/pull/<PR>/head`投影不是源权威。所有审查、准备、发布和合并提取都使用此所有者，而不更改私有主检查点或共享跟踪引用。

- Main 新鲜度属于一个 `scripts/pr` 操作：嵌套的 entry/review 守卫共享一个捕获的 Main SHA；门的选择、门后的发布以及CI每次刷新后的合并验证。从 PR 工作树的私有 `FETCH_HEAD` 捕获规范起源的主要部分，而不是稍后的共享引用读取。主刷新从不写入共享 `origin/main`。冷配置获取其现有的 per-PR `temp/pr-<PR>` 分支，而不写入规范的 `FETCH_HEAD`，然后在私有检查点之前从该种子完全初始化；种子不是检查点权限。结账预算随测量的树分配而变化（每个文件至少 4 KiB），上限为四小时；同样的衡量标准也给予 Git 在强制终止之前至少 30 秒、最多 30 分钟的信号清理时间。配置通过现有的锁定通知管道通告其测量的清理余量，以便外部监控器在中断后也加入清理；第二信号强制逃逸不变。分配租约、模板记录和配置观察使用规范存储库 `.local/pr-state`，独立于运营商的状态目录环境。在 Git 运行程序稳定下来并且共享清理所有者证明没有管理条目属于该路径后，失败的本机配置可能仅删除其专门保留的未更改的目录；普通拒绝仅删除空预订，而中断则允许删除部分结账；注册的钩子状态、先前存在的损坏、不确定的进程清理和更改的权限仍然保留。目录清理永远不会释放失败的操作锁。每个独立命令和新配置的工作树都是全新启动的；合并不得跳过遏制、转换恢复、精确头部检查或单独的 Crabbox 权限窗口。
- Native 门规划从捕获的快照中导出一个 candidate/main 叉基，并将其通过 `pnpm check --base` 传递到所有棘轮。传入审稿身份和先前发表收据不选择检查基数；当准备好的候选人合并 main 时，保持这些绑定完整。
- 当显式选择可选的本地完整测试门模式时，将 `OPENCLAW_BUILD_PRIVATE_QA=1` 范围限制为其初始 `pnpm build` 子项，以便普通测试准备可以重用完整工件。保留完整的构建配置文件、新鲜度检查和托管网关围栏；不要在 check/test 工作人员之间导出标志。仅文档构建和 remote/hosted 门模式保留其现有输入。

对于基线绑定更正，发布会验证托管头之外的每个准备好的提交以及由其签名的刷新绑定验证的确切基线。继承的基线历史记录不需要额外的本地签名者信任；任一合并父级上的任务提交仍然需要有效签名。缺失或更改的基线权威机构拒绝在运输选择之前发布。

Review initialization retains and verifies the previous PR metadata and associated
review in `.local/review-evidence.*` before replacing either metadata file. A failed
retention leaves the active identity unchanged. Keep that history while the
correction remains unfinished; it does not approve a new incoming head.

Correction continuation also supports a published correction followed by a native
baseline refresh that retired its active incoming-review copy. The existing
`prepare-correction-continue` command derives publication lineage from the exact
signed baseline binding and its named retained archive. It keeps that historical
lineage separate from the snapshot used to retire or recover current metadata.
Missing original metadata is never reconstructed, and this route does not replay
the old baseline review as current approval. Continuation authenticates an existing
native baseline binding and checks its baseline against the invocation's private
canonical-main checkpoint before excluding inherited main history from signature
verification; every other new commit, including task commits on side parents, still
requires a valid signature. An ordinary merge of main without that signed native
binding does not qualify for this exclusion. Recovery repeats the same verification
from retained evidence. A genuine fresh incoming NEEDS WORK review, the existing
publication and live-identity checks, and a new candidate READY review and gates
are still required.

## Publish a candidate for required proof

Some package proofs require a remotely addressable candidate before the review
can become READY. For that case, an independent correction reviewer can authorize
`scripts/pr prepare-publish-for-proof <PR>` without resolving the proof finding.
The command publishes only the exact signed commit; it does not run proof,
approve the correction, create successful gate stamps, or authorize merging.

Keep the correction recommendation `NEEDS WORK` and each pending incoming
finding's resolution empty. Add this exact typed record under `correction` in
`.local/correction-review.json`:

```json
{
  "proofPublication": {
    "version": 1,
    "kind": "published-candidate-proof",
    "headSha": "<candidate commit SHA>",
    "treeOid": "<candidate tree OID>",
    "workflowSource": "<admitted workflow commit SHA>",
    "workflowBinding": "<current workflow binding OID>",
    "expectedHostedHead": "<observed PR head SHA>",
    "pendingFindings": [
      {
        "id": "R2",
        "evidence": "The exact published package must demonstrate the required upgrade behavior."
      }
    ]
  }
}
```

Use full lowercase 40-character object IDs. Enumerate every current IMPORTANT
finding and its concrete required evidence. Every other incoming required finding
must be resolved. Unresolved BLOCKER findings, unvalidated issues, incomplete
finding sets, and changed source or review authority refuse publication.

If the retained workflow predates this command, first land the capability through
ordinary review and qualification. Then use the existing exact-identity
`prepare-workflow-successor` command with `--for-proof`, naming that authenticated
current-main workflow in the review record. It preserves the same candidate,
review, predecessor binding, and atomic operation-lock/binding transaction.
The record keeps the predecessor binding OID; the successor binds those exact
review bytes. Neither an unlanded implementation nor a manual binding edit can
authorize the transition.

Publication requires an open PR with no auto-merge request, queue membership,
retained merge outcome, or unresolved execution. Unknown observations refuse;
the command does not cancel another operation. It requires Git transport and
valid signatures, rejects unsigned overrides and same-tree commit aliases, and
does not fall back to GraphQL after a Git failure. An uncertain push remains
incomplete. After independently reconciling the hosted OID, an explicit invocation
can record an already-published exact candidate without another push.

The existing `prepare-push-result.env` records `PUSH_PURPOSE=proof`, the exact
review OID, and pending finding IDs alongside publication identity. It is not a
qualified `prep.env`. After obtaining the enumerated proof, independently resolve
those findings for the exact candidate and run ordinary qualification. If only
the enumerated proof remains unavailable, the maintainer can instead accept that
specific risk as described below.

### Accept pending proof at an exact published head

Use this route only after an authorized maintainer explicitly accepts the risk
of landing without the enumerated proof. Leave `.local/correction-review.json`
unchanged: its recommendation stays `NEEDS WORK`, its findings remain open,
and the native proof-publication receipt binds its exact bytes. Add a separate
regular JSON file at `.local/pending-proof-acceptance.json` in the PR worktree:

```json
{
  "version": 1,
  "kind": "maintainer-accepted-pending-proof",
  "headSha": "<exact published commit SHA>",
  "treeOid": "<exact published tree OID>",
  "reviewOid": "<PUSH_REVIEW_OID from the native proof receipt>",
  "findings": [
    {
      "id": "R2",
      "reason": "The maintainer accepted the risk of the missing exact-package proof because no runner was available."
    }
  ]
}
```

This route is meant for findings whose remaining requirement is proof. Include
exactly the proof publication's pending IMPORTANT IDs, with the maintainer's
nonblank, single-line reason for each. The file records acceptance, not new
review or completed proof. It cannot cover a BLOCKER, an unvalidated issue, a
different head, tree or review, or any failed CI, security or enforced GitHub
review gate.

The candidate must have been published for proof under a trusted workflow that
already includes this capability. Its retained workflow binding stays in use
when canonical `main` advances. Corrections published for proof under an older
workflow cannot use this route.

For the default GitHub-pending route, run the ordinary commands:

```bash
scripts/pr prepare-gates <PR>
scripts/pr prepare-push <PR>
scripts/pr merge-run <PR> --auto-merge
```

The exact hosted head needs no second push. The retained merge outcome records
the accepted IDs and reasons in `pendingProofAcceptance`, separately from the
actual gate results. Moving the head or changing the review invalidates the
record. Native correction continuation and baseline refresh archive it with the
old review and remove it from active preparation. If qualifying a fresh review
without either transition, set the old record aside first. Repeated `merge-run`
still reconciles rather than replaying an accepted or uncertain request.

## Refresh a retained candidate for pending proof

When required proof prevents READY, explicitly use the existing baseline producer:

```bash
scripts/pr prepare-baseline-refresh <PR> --for-proof \
  --expected-head <source-SHA> --expected-tree <source-tree-OID> \
  --expected-review <source-review-OID> --source-review <source-review.json> \
  --baseline <canonical-main-SHA>
```

This explicit producer invocation selects authenticated current official-main
workflow code through the existing native selection descriptor and private
qualification fetch. It does not replace the retained workflow binding. Land
and independently review this capability first; an unlanded wrapper cannot admit
itself, and developer-wrapper opt-in still grants no authority.

If main advances after workflow selection, the producer preserves that selected
workflow identity only when it remains an ancestor of fresh authenticated main
and its complete wrapper inventory is byte-identical, including paths and modes.
The fresh main checkpoint remains separate from the review's workflow identity.
Other current-workflow admission and recovery commands still require the exact
current-main workflow at locked qualification.

The source review must be a fresh independent exact-source correction review with
that same typed pending-proof authorization, incoming review, workflow source,
workflow binding, and hosted lease. The default source-review file is
`.local/correction-review.json`; an explicit file lets the reviewer supply new
source-review bytes without overwriting an older correction review.

For a retained baseline-bound source, add both `--predecessor-head <SHA>` and
`--predecessor-binding <OID>`, selecting the active baseline candidate and exact
`.local/prepare-baseline.json` bytes. This also supports an initial signed
`incomingSource` baseline followed by native publication and further correction.
The source review keeps the original incoming identity while its hosted lease
names the exact native publication. The publication owner reconstructs that lease
from retained push or sync results; `prep.env` alone is insufficient. The source
must descend from the hosted head.

The version-2 binding retains the external source review separately from the
historical correction review, and inventories the complete predecessor proof
chain. Original incoming metadata, workflow binding, and native publication
receipts remain unchanged. Each predecessor is reconstructed before admission or
recovery. Interrupted and completed retries must name the same predecessor.
Predecessor selection cannot combine with the fresh-incoming continuation flags
below; it does not advance the original incoming context.

To credit additional verified contributors without rewriting the signed source,
add `--coauthors <file>` to this explicit `--for-proof` invocation. The regular
UTF-8 JSON file contains an array of `Name <email>` identities, for example:

```json
["Ada Example <ada@example.invalid>", "Renée Example <renee@example.invalid>"]
```

The file is snapshotted relative to the caller’s working directory before
checkout or evidence retirement; use an absolute path across native handoffs.
Names and addresses must be single-line values without control or Unicode line
separators. Existing source trailers remain unchanged and first; additions are
deduplicated by case-insensitive email, retaining the first requested spelling.
The requested metadata is part of the signed baseline binding and candidate
identity. Interrupted and completed retries must select the same metadata;
changing the file cannot change the admitted transition. This is attribution,
not approval: the new candidate still requires fresh exact-source review.
Omitting the option preserves source-only credit. Other baseline commands do
not accept it.

For a previously published correction whose fresh incoming review has advanced
but whose preparation context still names the earlier incoming head, also select
`--incoming-head <hosted-SHA> --incoming-review <fresh-review-OID>
--publication-receipt <push|sync> --publication-oid <receipt-OID>`. The existing
continuation owner validates the complete retained receipt chain and derives the
new incoming context. It installs nothing before baseline admission. Only history
in the invocation's private canonical-main checkpoint is excluded from signature
verification; every other task commit on every parent must verify. An ordinary
unbound continuation still refuses inherited history it cannot authenticate.

The existing materializer creates a new signed descendant, never modifies the
retained source, and requires a unique fork and nonempty product delta. Its
version-2, `purpose: "proof"` signed binding retains the exact source review,
source/tree, incoming review, workflow, lease, canonical checkpoint, reconstructed
tree, and historical preparation/receipt inventory. Context installation,
evidence retirement, restoration, branch CAS, and recovery stay in the existing
baseline transition journal. Superseded publication receipts stay historical
when the incoming context advances. Repeat an interrupted operation with exactly
the same selected identities; a different request cannot adopt its journal.

The source review authorizes materialization only. The producer initializes a
new, unapproved exact-candidate review through the existing correction-review
owner while it still owns current-main execution. Pending IMPORTANT findings from
the source review remain visible in that template, including findings absent from
the original incoming review. READY, successful tests, and proof-publication
authorization are never inherited. Complete that independent
review for the new candidate; if the retained workflow predates this capability,
use the existing exact-identity `prepare-workflow-successor --for-proof` operation
to advance it to the authenticated current-main workflow named by that new review.
Only that new exact-candidate typed NEEDS WORK authorization can use `prepare-publish-for-proof`. No successful gate
or qualified preparation is created. Ordinary gates, push, sync, and merge still
require READY unless the published candidate qualifies for the explicit
maintainer acceptance above. `--for-proof` remains exclusive to `prepare-baseline-refresh`;
using it with `prepare-baseline-successor` or remote signing, incomplete predecessor
pairs, mixed continuation options, duplicate options, and unknown options refuses before locking.
Qualified version-1 refresh, successor, and signing contracts are unchanged.

## <a id="signing-a-baseline-on-another-host"></a> 在另一台主机上签署基线

当准备主机可以验证签名但签名密钥仅在另一台授权主机上可用时，请使用本机请求和继续命令：

```bash
scripts/pr prepare-baseline-signing-request <PR> --expected-head <SHA> --baseline <SHA> --signer <key-fingerprint> [--resolutions <file>]
scripts/pr prepare-baseline-signing-continue <PR> --request <request-OID> --signed-commit <file>
```

对于后继者，请添加 `prepare-baseline-successor` 所需的相同 `--expected-tree`、`--expected-review`、`--predecessor-head` 和 `--predecessor-binding` 身份。这两个命令都使用规范的包装器代码和新的操作锁。现有的同步签名命令仍然可用。

请求命令打印**Awaiting签名**和路径`.local/prepare-baseline-signing.<request-OID>.json`。它保留了主动编制权限和分支。保留该确切请求及其打印的 OID。它包含预期的签名密钥指纹、base64 中的精确未签名提交字节、基线绑定、签出身份和保留的证明清单。支持 SHA-256 SSH 指纹和全大写 OpenPGP 指纹。从运营商授权的签名密钥中选择指纹；仅匹配的作者电子邮件并不能识别该密钥。

仅传输所需的 Git 对象并通过已授权的传输请求。在签名主机上，使用任务拥有的对象存储中的普通 `git commit-tree -S` 以及请求的确切树、有序父级、作者和提交者身份、时间戳和消息。返回完整的 `git cat-file commit` 输出，无需修剪或重写字节。不要将分离的签名拼接到合成提交中。包装器既不提供远程执行桥，也不授予新主机或凭证访问权限。

继续验证完整的签名、预期密钥和确切的未签名有效负载，重建树并保留审查权限，并重新检查实时 PR、证据、结账、分支和当前操作锁。保存的请求绝不是安装候选者的权限。更改的输入拒绝而不替换证据。部分过渡保留现有的本地期刊；使用相同的请求 OID 重复继续，并在解决报告的情况后签名提交。它仅恢复该目标，没有新的时间戳或其他签名请求。安装后，在发布之前完成新的更正审查和本机门资格。

基线准入还支持已由原生 `prepare-push` 或 `prepare-sync` 发布的候选者。其经过验证的出版物收据确定了预期的托管负责人，而原始传入评论保持不变。签名继续和中断的转换恢复验证来自保留的源证据的那些收据，包括在主动准备元数据已停用之后。没有发布收据的匹配的本地和托管负责人不会授权基线准入。安装后会保留经过验证的出版收据以供后来的继任者和出版使用，同时取消前任候选人的审查和门禁权限。

源必须扩展记录的托管头。具有相同树的不同 GitHub 提交别名对于新基线父级来说是不够的。准入还需要所选托管头的本机推送或同步结果：`prep.env` 单独记录已完成的发布，但在基线更改时停用。在更改源或创建请求之前，这些条件会被拒绝。保留证据并首先解决所报告的出版物或祖先状况。
