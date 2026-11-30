---
summary: "性能、QA 实验室、CodeQL、安全审查、维护作业和 ClawSweeper 转发"
title: "计划和维护工作流程"
read_when:
  - "你正在更改 ClawSweeper 派发或 GitHub 活动转发"
  - "您正在对每晚、计划或维护工作流程进行分类"
---

## <a id="pr-vs-hourly-vs-release"></a> PR 对比每小时对比发布

普通的拉取请求，包括分叉贡献，不再选择 `ci.yml` 中的这些昂贵的作业：

- 真实网关 Control UI E2E（mocked/bundled `checks-ui-e2e` 仍由所有者选择）。
- Windows Node 测试、macOS Node 测试、macOS Swift 作业和 iOS build/simulator 冒烟。
- 已发布的 npm-driver × 候选更新单元，包括更新所有者 PR。
- Dependency/dead-export 扫描 （Knip） 和完整运行时 topology/architecture 作业。运行时导入周期检查保留在现有的 PR 防护中； TypeScript 更改也选择 Madge 那里。 TypeScript 在 `src/`、`extensions/` 或 `packages/` 下的更改也在同一作业中选择 Kysely 护栏；生成的 Kysely 类型仍然延迟。参见[范围选择](/ci/scope-and-routing/selection)。
- Android 屏幕截图。

前四组保留现有的每小时主层和完整版本库存。 Android 屏幕截图已从每小时主屏幕中排除，并继续进行完整的 manual/release 验证。普通手动调度和精确头部 `release_gate` 后备行为保持不变。 SwiftLint 和 SwiftFormat 是已移动的 Apple 作业的一部分；它们不会被拆分为新的 PR 作业。其他源测试、静态正确性门、Android unit/lint 工作以及独立的本机本地化检查保留其现有的 PR 选择。

这会将频繁的 PR 关键路径移动到现有的后续层，而无需更改作业的执行内容。因此，合并后可能会出现这些作业特有的故障。 `openclaw/ci-gate` 仅需要清单选择的作业；其所需的检查身份和存储库保护保持不变。有关层表和所有者边界，请参阅 [scope 选择](/ci/scope-and-routing/selection#pr-vs-hourly-vs-release)。

## <a id="hourly-main-ci"></a> 每小时主 CI

完整的 `main` 验证层在每小时 23 分钟直接从 `ci.yml` 运行。 GitHub的预定事件选择上游主修订版；手动调度输入无法声明计划运行策略。该计划选择完整的 `main` 层，包括 Android，而不过滤到最后一次提交。 Node、本机平台、文档、QA Smoke、浏览器进程证明和已发布的更新程序幸存者都针对该修订版运行。 Node 测试使用完整的紧凑清单，包括工具和 PR-exempt 文件，位于其 77 行主层上限内。

现有的插件预发布工作流程在每小时 37 分钟分别拥有完整的扩展运行时清单。计划的运行固定计划的上游 `main` SHA 并仅选择其扩展矩阵和所需的摘要。仅在 `extensions/` 下的仅清单捆绑插件和测试使用其现有的文件分片执行路径；包支持的插件保留其现有的批处理所有者。现有的 12 个作业并发限制保持不变。一个不可取消的每小时插槽可让主动证明完成，同时 GitHub 合并待处理的提示；手动和发布运行保留独立的并发组和所有现有阶段。普通 CI 不再附加第二个部分扩展清单。检查 `CI` 和 `Plugin Prerelease` 的每小时覆盖范围；完整发布验证将现有的子项固定到其确切目标。

Full Release Validation and ordinary manual CI retain the full validation tier
by default. They additionally run release-only runtime/UI tests,
minimum-Node compatibility, macOS Release builds, and all six Docker seed
scenarios. They do not qualify candidate-source iOS or Android apps. Mobile
release E2E belongs to the dedicated store-release workflows, not Gateway CI.
Hourly and explicit main-tier iOS retain the tests phase: Swift lint,
Rust tests, voice cleanup, native Access, and the complete focused
app/notification lifecycle inventory. Android retains phone/Wear tests and lint.
The Docker survivor uses the existing main smoke package, including runtime,
assets, public SDK declarations, and tarball integrity. The manual SDK API diff
report stays manual-only: a scheduled tip has no change range to compare.

Main-tier iOS builds target the selected simulator's native architecture and
disable compiler indexing, as PR smoke already does. Voice and lifecycle tests
disable Xcode's verbose diagnostic collection while retaining their logs and
xcresult bundles. This removes duplicate architecture work and diagnostic
stalls observed in 76–94-minute hourly jobs; it does not establish a new
completion bound.

计划的 CI 使用自动主 [runner 放置 ](/ci/runners)，包括配置时首次尝试的混合放置。本机运行者标签、工作人员限制和重试回退保持不变。 Control UI 和本地翻译源检查仍然是强制性的；生成的区域设置漂移是建议性的，因为合并后的翻译工作流程拥有其修复功能。普通手动运行（包括 `validation_tier=main`）保留严格的区域设置奇偶校验。

主层运行不会发出完整验证修订确认。 Docs Agent 的自动写入门需要全层收据；其明确的手动调度仍然可用。

直接检查计划的 `CI` 运行及其 `openclaw/ci-gate` 作业。每个计划的运行都是独立启动的，因此较旧的 iOS 模拟器阶段无法容纳下一个每小时的核心检查。只有计划的 `ios-build` 作业共享非取消槽：活动校样完成，而当另一个作业到达时，GitHub 会替换待处理的 iOS 作业。到达顺序不必与修改顺序匹配。在聚合所有者处，`openclaw/ci-gate` 仅针对在 `main` 上运行的预定 `openclaw/openclaw` 接受 `cancelled` 的选定 `ios-build` 结果，并发出“每小时 iOS 证明合并”通知。真正的 iOS 故障或意外跳过仍然无法通过门，取消另一个选定通道也是如此。手动取消和 PR iOS 取消保留其现有的失败策略。带有此通知的通过门将 iOS 证明委托给稍后安排的作业；它不会在取消的修订版中验证 iOS。即使聚合成功，GitHub 的工作流级结论仍然可以是 `cancelled`。 Manual/release CI 保持独立，仅安全推送无法取消计划的工作。 CI 在发布验证期间仍然可用； `OPENCLAW_RELEASE_PRIORITY_RUN` 不控制入场。

每小时 CI 拥有文档检查，包括 RunsOn 路由。独立的文档工作流程保留手动和选择加入的推送运行。

Node Runtime Conformance and Plugin Init Scaffold Validation check for changed
inputs hourly at minute 23. They reuse proof only when the required jobs passed
on the same branch within 24 hours and the complete input diff is unchanged.
Skipped jobs cannot advance the comparison base. Missing proof, incomplete
diffs, or API errors request fresh validation. Each decision reports its reason.
Both workflows retain their PR scopes and refresh proof daily for dependency drift.
Plugin Init Scaffold Validation uses GitHub-hosted Ubuntu 24.04 independently of
restricted Boat admission.

Sandbox Common Smoke 每天 05：23 UTC 运行，并保留 PR 和手动运行。插件 NPM Release 每小时运行其非发布元数据和未发布包包预览。计划无法输入其仅手动批准或发布作业。 Vitest Cache Warm 在每小时 17 分钟运行，保留其手动和存储库调度恢复路径。暖气是独立的。不保证其在 CI 之前完成。

### <a id="restore-per-push-ci"></a> 恢复每次推送 CI

在 **设置 → 秘密和变量 → 操作 → 变量** 下，将 **存储库操作变量** `OPENCLAW_CI_ON_PUSH` 设置为 `true`。这将恢复 CI 中之前经过路径过滤的完整主推准入、独立检查、插件工件预览和缓存预热。 GitHub 字符串比较不区分大小写；使用记录的小写 `true`。未设置、空、`false` 和其他值保留仅每小时的主层 CI。删除该变量或将其设置为 `false` 以返回默认值。无论哪种方式，每小时运行都保持启用状态。不需要更改秘密、提交或保护设置。

要立即运行主层 CI，请选择 **CI → 运行工作流程 → main**，选择主验证层和 Android，或运行：

```bash
gh workflow run ci.yml --ref main -f validation_tier=main -f include_android=true
```

The individual standalone workflows can also be run manually. Direct CI dispatches use Gateway qualification by default; select the main
validation tier and include Android when requesting ordinary main-tier app coverage.
To measure hourly coverage on a development branch, dispatch `ci.yml` on that
branch with `validation_tier=main` and `include_android=true`. The main tier
requires the workflow and checkout to share one revision; it cannot qualify a
frozen release target or replace an exact-head PR release gate.

### <a id="what-stays-on-pushes"></a> 推送中保留的内容

CodeQL batches main security scans hourly. CI retains
`security-fast` (committed private keys and changed-workflow security auditing)
on its existing non-docs push scope. Pull-request, push, and scheduled CI skip
production dependency auditing; only release dispatches run it, as a warning.
Default main pushes also run the baseline-growth, assertion-safety, test timeout
race, and new protocol-method metadata guards there against the exact push
`before` SHA, so scheduled CI's main-against-itself comparison cannot lose these
checks; Workflow Sanity checks tracked conflict markers on every admitted push.
Its workflow lint and security tools run only when workflow, action, or lint
policy inputs change. The full CI aggregate job is
skipped on default main pushes, **not** on runnable PRs or full manual runs.
CodeQL and Workflow Sanity also remain available during release validation.
PR required-check names and security-review enforcement are unchanged.

发布及其先决条件检查保持事件驱动：文档镜像和网站安装程序同步、运行程序映像发布、区域设置生成 PR 和 ClawSweeper 活动转发保留其现有许可。当释放输入发生变化时，稳定的主收尾运行。现有的 `pnpm release:stable` 收尾阶段等待成功发布、验证 main 并分派收尾。保存协调器状态后，使用 `pnpm release:stable YYYY.M.PATCH --from closeout` 恢复它。

如果您在主转发端口之后直接从 Actions UI 发布，请在发布发布成功后分派 closeout，并且 main 携带已发布的版本和变更日志：

```bash
gh workflow run openclaw-stable-main-closeout.yml --ref main -f tag=vYYYY.M.PATCH
```

不相关的源推送不再轮询发布完成情况。手动恢复保留其现有的证据检查。文档代理在承认其自动写入作业之前会验证完全成功的全层 CI 尝试。选择加入的完整主推符合资格；每小时的主层运行和仅安全推送则不会。如果未设置 `OPENCLAW_CI_ON_PUSH`，则自动 Docs Agent 写入将被禁用。显式非机器人文档代理调度仍然可用，并且其当前主要和每小时节奏防护仍然适用于符合条件的工作流运行调用。安全审查仍处理 PR 和手动 CI 完成。 Release/tag 和 PR-only 工作流程保留其现有触发器；此更改不添加不存在的合并队列支持，并且不更改存储库规则集。

GitHub cron 在默认分支上尽力而为，而不是一小时延迟 SLA：运行可能会在负载下延迟或下降，并且公共存储库计划可以在不活动后禁用。主层 CI 故意重新检查未更改的 SHA，而不是引入单独的最后成功分类账。可以在下一个每小时的机会重试失败，并且仍然可以进行手动调度。如果 iOS 证明花费的时间超过一个小时，则稍后的每小时运行可以在等待该时间段的同时完成其他检查。被取代的待处理 iOS 作业可以通过委派的 iOS 证明将其聚合保留为绿色，但无法获得 Docs Agent 资格。这些已完成的检查仍然会消耗运行者的时间；每次运行的工作人员限制不会将并发的每小时运行限制在一起。该槽不涵盖 manual/PR iOS 作业或旧工作流程允许的运行。这消除了工作流准入阻塞，而不是运行程序容量等待。没有声称可以节省任何成本或严格的完成间隔。

## Weekly mobile store releases

**iOS Store Release** and **Android Store Release** run every Monday at
**11:00 AM Pacific** (`0 11 * * 1`, `America/Los_Angeles`). GitHub adjusts for
daylight saving time. Each run pins the scheduled `main` commit and follows the
same qualification, screenshots, signing, and upload path as the manual
`release` operation. Existing platform concurrency queues serialize daily,
weekly, and manual releases without cancelling active runs. Apple App Review
submission and Google Play production promotion remain manual.

The separate daily 7:00 AM Pacific TestFlight/internal schedules retain their
`IOS_TESTFLIGHT_ENABLED` and `ANDROID_INTERNAL_ENABLED` activation variables.
Those variables do not disable weekly store releases. Store runs use the
existing `ios-store-release` and `android-store-release` environments and their
credentials; environment approval rules still apply.

**Mobile Store Release Notifications** observes completed weekly attempts and
posts one short status message per platform with the run link. Successful runs
say **iOS release uploaded successfully** or **Android release uploaded successfully**;
other outcomes say **iOS release needs attention** or **Android release needs attention**. Manual store
releases, daily distributions, and screenshot-only runs stay silent. A rerun
posts its own result with the attempt number. Reporting success requires a successful run
and a successful upload job and step; it does not mean the app is publicly
available. Cancellation, timeout, skipped releases, and unconfirmed outcomes
report that the release needs attention. Details come from job/step metadata, never raw logs. If the combined
preparation/upload command fails, store acceptance is unconfirmed; the notifier
does not infer whether an inner upload completed.

Before enabling notifications, create a Discord webhook in the destination text
channel and save its URL as `DISCORD_MOBILE_RELEASE_WEBHOOK_URL` in each of the
`ios-store-release` and `android-store-release` **GitHub environments**. Each
notification job enters its matching environment and receives only the webhook
secret; it does not access signing assets or run release code. It checks out
trusted default-branch notification code, reads only
the completed attempt's job metadata, disables mentions and link embeds, and waits for Discord
to confirm message creation. Transient delivery errors receive bounded retries;
an ambiguous network failure can produce a duplicate message. Exhausted retries
or a missing webhook fail only the notification workflow, never rerun an upload.

The schedule is best-effort: GitHub can delay or drop a scheduled run. There is
no missed-run watchdog, and no completion notification if a run never starts.
Deploying these workflow changes enables the next Monday occurrence; no manual
release is needed to activate it.

## <a id="nightly-full-release-validation"></a> Nightly 完整发布验证

`Full Release Validation Nightly` （`full-release-validation-nightly.yml`） 每 3 小时在第 7 分钟 UTC （`7 */3 * * *`） 运行一次，因此发布准备情况在提交时保持最新状态，包括 `stable` 配置文件、浸泡和阻塞性能、`reuse_evidence=true`、`rerun_group=all` 和`main-qualification` 目的。它检查调度程序的确切主 SHA 并运行 SHA- 固定帮助程序 （`pnpm ci:full-release --sha <sha> --workflow-sha <sha> --trusted-workflow-ref main`），显式保留已调度的非发布主限定路由。它使用 SHA 作为验证和工具 SHA 并从不可变的 `release-ci/<sha12>-<id>` 传输引用进行调度。一旦 `main` 移动，来自 `main` 的原始调度就会失败，因为父级拒绝从移动的工作流引用调度子级。同一 SHA 的仍处于活动状态的父级共享 SHA- 特定的完全发布验证并发组并对此调度进行排队；完成的证据会被再次验证，并通过重用采用其自己的精确目标证据。配置后，父级自动使用 `OPENCLAW_RELEASE_RUNNER_GROUP`。计划作业的运行者选择和 720 分钟预算与家长的 `release_decision` 服务员相同，与助手的 720 分钟手表相匹配。

该作业通过发布决策和证据验证来监视父级，因此其结论是验证结果。一个并发组涵盖没有取消的计划运行和手动运行：当作业仍在监视其父级时，下一个触发器会等待，并且 GitHub 仅保留最新的挂起运行，因此运行不会重叠，并且最新等待触发器的 SHA 接下来运行。子项重用是精确目标：当 `main` 自上次运行以来未移动时，`reuse_evidence=true` 让每个子项采用该运行的收据而不是再次运行，而新的 SHA 则调度新的子项。作业日志打印父运行URL；上传的`full-release-validation-nightly-request`工件保存了帮助者对`node scripts/full-release-validation-at-sha.mjs --reconcile-request <path>`的请求记录。发生故障后，助手会保留两个传输参考以供重新运行和诊断。要列出夜间家长，请在运输分支上进行过滤：

```bash
gh run list --workflow full-release-validation.yml --event workflow_dispatch \
  --json databaseId,headBranch,headSha,status,conclusion \
  --jq '.[] | select(.headBranch | startswith("release-ci/"))'
```

## <a id="openclaw-performance"></a> OpenClaw 性能

`OpenClaw Performance` 是 product/runtime 性能工作流程。它每天在 `main` 上运行，并且可以手动调度：

```bash
gh workflow run openclaw-performance.yml --ref main -f profile=diagnostic -f repeat=3
gh workflow run openclaw-performance.yml --ref main -f profile=smoke -f repeat=1 -f deep_profile=true -f live_openai_candidate=true
gh workflow run openclaw-performance.yml --ref main -f target_ref=v2026.5.2 -f profile=diagnostic -f repeat=3
```

手动调度通常对工作流程参考进行基准测试。设置 `target_ref` 以使用当前工作流实现对发布标签或另一个分支进行基准测试。已发布的报告路径和最新指针由测试的参考键入，每个 `index.md` 记录测试的 ref/SHA、工作流程 ref/SHA、Kova 参考、配置文件、通道身份验证模式、模型、重复计数和场景过滤器。

该工作流会从固定版本中安装 OCM，并从 `openclaw/Kova` 中安装 Kova，使用固定的 `kova_ref` 输入，然后运行三条通道：

- `mock-provider`：针对本地构建运行时的 Kova 诊断场景，并修复了伪造的 OpenAI- 兼容身份验证。
- `mock-deep-profile`：针对启动、网关和代理轮流热点的 CPU/heap/trace 分析。按计划运行，或按 `deep_profile=true` 调度运行。
- `live-openai-candidate`：真正的OpenAI `openai/gpt-5.6-luna`代理转。按计划选择，或在发货时选择 `live_openai_candidate=true`。没有资格获得实时证书的候选人将被跳过。对于选定的合格通道，缺少 `OPENAI_API_KEY` 会使通道失败而不是跳过它。

在容忍部分 Kova 判决之前，报告门需要聚合 RSS 和 CPU 样本以匹配各个记录，包括重复测量。即使样本计数匹配，丢失或替换的样本也会使门保持非零。

OpenClaw-native 源代码检查在单独的 `source_performance` 作业中运行，与 `resolve_target` 之后的 Kova 通道并行：跨默认、跳过通道、内部挂钩和 50 个插件启动情况的网关启动时序和内存；捆绑插件导入 RSS、重复模拟 OpenAI `channel-chat-baseline` hello 循环、针对启动网关的 CLI 启动命令以及 SQLite 状态烟雾性能检查。当先前发布的模拟提供程序源报告可用于测试引用时，源摘要会将当前 RSS 和堆值与该基线进行比较，并将较大的 RSS 增加标记为 `watch`。发布者将这些源工件包含在 `mock-provider` 报告包中，Markdown 摘要位于 `source/index.md`，其旁边是原始 JSON。

Every lane uploads its complete GitHub artifact, including CPU, heap, trace, and compressed diagnostic bundles. A separate publisher job downloads and validates those artifacts, then mints short-lived ClawSweeper GitHub App tokens scoped to contents and pull-request operations in `openclaw/clawgrit-reports`. It opens a run-specific pull request and requests a squash merge under the repository's branch rules. Reports become available on `main` after the merge: `report.json`, `report.md`, `index.md`, source-check artifacts, and bundle metadata/checksums live under `openclaw-performance/<tested-ref>/<run-id>-<attempt>/<lane>/`; the full diagnostic archive stays in the linked Actions artifact. The publisher rejects any report file over 50 MB before attempting a push. The current tested-ref pointer is `openclaw-performance/<tested-ref>/latest-<lane>.json`; publishers for each lane queue across workflow runs so their report PRs do not race on this pointer. Scheduled runs and `profile=release` dispatches fail if app-token creation or report publication fails. Manual non-release dispatches keep publication advisory and retain the GitHub artifacts when authentication or publishing fails. The previous source baseline is fetched anonymously from the public reports repository, so a successful baseline fetch does not prove publisher authentication.

All explicit Performance workflow Git commands use the pinned Git lifecycle owner,
prepared in `RUNNER_TEMP` before each job's selected checkout. Target resolution,
Kova revision/install Git, source revision and baseline Git, and local publisher
operations remain unbounded. The initial reports fetch has a 120-second deadline;
the shared PR publisher bounds its base fetches at 120 seconds and branch pushes
at 60 seconds. The owner drains the entire Git process tree before reads,
checkout reuse, artifact consumers, outputs, or retry; exclusive reports fetches
reclaim only invocation-created locks after extinction.

Report preparation fetches are anonymous. App tokens are created only after a
new report is prepared. The shared publisher temporarily stores a masked Basic
authorization header in the isolated reports checkout's local Git config for
fetches and pushes, then removes it on completion. The pull-request token is
used for GitHub API operations. Neither token enters the remote URL. A verified
existing report succeeds before token creation.
Only a successful empty `ls-tree` lookup means a baseline or report is absent;
repository/read failures are terminal. Malformed baseline pointer JSON remains
advisory, as does an ordinary baseline fetch failure after verified cleanup.

The shared publisher pushes a run-specific branch under an exact-head lease.
After a push timeout, it checks whether the remote accepted that commit and
retries once only if the remote head is unchanged. It reconciles the pull request
against the exact published head before requesting a squash merge. Changed
report paths fail publication instead of overwriting another writer's output;
per-lane job concurrency prevents competing report publishers from preparing
against the same latest pointer. Git owner failure and cancellation stop before
recovery or success.

Full Release Validation continues to disable the publisher entirely and retains
performance evidence only as workflow artifacts.

### <a id="gateway-concurrency-benchmark"></a> Gateway并发基准测试

手动 `gateway-concurrency` 模式测量繁忙的隔离网关并将其结果保留为操作工件：

```bash
gh workflow run openclaw-performance.yml --ref main \
  -f mode=gateway-concurrency -f live_openai_candidate=true
```

一项作业构建一次选定的源，运行模拟提供程序，然后可以选择使用真实密钥运行 OpenAI。每次运行都会在 32 个代理中播种 1,000 个会话，并完成 96 个回合，同时进行会话更新、历史读取、订阅和 64 轮检查。梦想已被禁用；正常索引、回顾和数据库空闲保留策略保持不变。实时运行拒绝工具并将模型输出限制为 128 个令牌。结果包括加载阶段主线程和 Worker CPU 配置文件。两个提供商的工作负载不同，不是 before/after 速度比较。

实时执行需要默认分支工作流和测试的 SHA 等于工作流 SHA。如果缺少该条件或 `OPENAI_API_KEY`，则请求的实时运行将失败。对于仅模拟证据，请省略 `live_openai_candidate`。此模式不运行 Kova 通道、源检查作业或报告发布，并且不被每日计划选择。有关本地调用和结果解释，请参阅 [Gateway concurrency](/reference/test/performance#benchmarks)。

### <a id="vitest-paired-benchmark"></a> Vitest 配对基准测试

仅手动 `vitest-pair` 模式将两个精确提交与候选提交的工作流实现进行比较：

```bash
gh workflow run openclaw-performance.yml \
  --ref <candidate-branch> \
  -f mode=vitest-pair \
  -f baseline_ref=<40-character-baseline-sha> \
  -f target_ref=<40-character-candidate-sha>
```

两个输入都必须是小写完整 SHA，`target_ref` 必须等于 `--ref` 选择的工作流程 SHA，并且拒绝重新运行。调度新的工作流运行而不是重试。在此模式下，Kova、源检查、报告发布和仅包含工件的防护将被跳过。基准测试作业具有只读存储库权限，不接收机密，不恢复或保存操作缓存，并在禁用凭据的情况下检查帮助程序、候选者和基线。

承诺的通道清单涵盖代表性核心单元、网关、Control UI jsdom 和工作生命周期测试。两次提交必须公开相同的选定 test/config 路径和字节，并在创建定时状态之前传递正确性。正确性还要求双方报告相同的标准化测试文件、测试身份、状态和计数。以后的每次运行都必须与已建立的执行摘要相匹配。然后，harness在每侧和每道上运行一次排除的热身，七对交替的侧顺序和旋转的车道顺序的轮，加上一对带有新鲜缓存的单独标记的冷对。冻结安装是已设置的并且从不计时。

每个子进程都有固定的截止日期和进程组所有者。单独的 165 分钟harness截止时间在 180 分钟作业超时内保留 15 分钟用于清理、终端清单最终确定和工件上传。在拒绝进一步的子项启动之前，它会中止并加入活动的托管子项。每次安装、正确性、预热、测量和冷处理都会通过 `npm_execpath` 接收精确固定的 pnpm 可执行文件，并具有私有 Corepack 和 pnpm 状态；解析的可执行文件和版本记录在环境和运行记录中。

该工件包括原始日志、原始 Vitest JSON 报告、执行摘要和计数、GNU 时间 user/system CPU、墙上计时、环境和 Git 身份、source/config 哈希、每次运行记录、配对比率分析以及终端成功或失败清单。工作流程在harness失败后尝试完成并上传工件。运行者丢失或外部工作流程取消仍然会阻止这些步骤运行。可变的 pnpm 和运行时缓存保留在未上传的临时树中。阈值固定在 `scripts/vitest-pair-benchmark-lanes.json` 中。验收使用每轮七个总比率的中位数，每轮按总车道持续时间加权，失败率超过 5%。仅当其中值测量比率高于 10% 并且其中值配对增量至少为一秒时，关键通道才会失败。单个冷对仍然是诊断证据并且永远不会被接受。该报告声称，只有当每个代表性车道的中位数都达到改善比率并且其七对车道中至少有五对单独满足该比率时，才声称有所改善。否则，它会报告每个车道的证据，而没有广泛的改进声明。工件仅使用受信任的工作流程运行 ID 并以其名义进行尝试；确切的基线和候选提交仍记录在工件内。

For the prepared Node-cache pair mode, the runner snapshots every regular file's
bytes and permissions and every internal symlink target before and after the
schedule. Only the workload root's Git metadata is excluded; ignored generated
files and installed dependencies remain covered. Dangling or escaping symlinks
and special files are rejected. Both scans use the aggregate deadline and sit
outside individual pair measurements.

`prepared-inventory.json` retains the initial inventory; `prepared-integrity.json`
binds its digest and comparison scope and records complete added, removed, and
changed metadata. Changed or unverified input prevents successful analysis.
After uncertain child settlement the runner does not inspect the workload.
This is a pre/post integrity boundary: it cannot detect a mutation that is fully
reverted between snapshots and does not replace preparation or cache-acceptance
qualification.

#### Node compile-cache diagnostic qualification

Before using native cache diagnostics to admit a benchmark, qualify their meaning
on Linux with Node **24.22.1**:

```bash
node scripts/vitest-pair-benchmark.mts \
  --mode node-cache-diagnostics \
  --output /tmp/node-cache-diagnostics \
  --run-attempt 1
```

For a hosted check, select the branch containing the helper and bind `target_ref`
to that branch's exact commit:

```bash
gh workflow run openclaw-performance.yml --ref <branch> \
  -f mode=node-cache-diagnostics \
  -f target_ref=<exact-40-character-sha> \
  -f publish_reports=false
```

This starts one five-minute Ubuntu job with the pinned Node runtime. It does not
install packages, use provider secrets, or start the other performance jobs.
The workflow uploads the diagnostic output even when qualification fails.

The output directory must not exist. This runs a tiny ESM fixture with caching
disabled, an empty cache, a restored seed, and changed source at the same path.
It requires a successful native cache read and explicit V8 acceptance for the
seeded case. Incomplete, duplicate, interleaved, or contradictory source records
fail qualification. The grammar follows Node's pinned
[cache reader and acceptance result](https://github.com/nodejs/node/blob/v24.22.1/src/compile_cache.cc)
and [ESM cache consumption](https://github.com/nodejs/node/blob/v24.22.1/src/module_wrap.cc).

The result contains runtime identities, source and log digests, four control
observations, complete logs, and a terminal manifest. Owned scratch is removed
after child processes settle; uncertain child ownership retains it. This is
synthetic diagnostic proof. It does not establish cache acceptance for an
OpenClaw workload, run paired measurements, or change the scheduled workflow.

#### Prepared workload disabled control

The `node-cache-disabled-control` CLI checks one already prepared workload with
Node compile caching disabled. Supply a reviewed definition containing the exact
workload commit/tree, five source identities, twenty distinct expected cases,
and the pinned Linux x64 Node runtime. The harness must be clean and committed.

```bash
node scripts/vitest-pair-benchmark.mts --mode node-cache-disabled-control \
  --definition /work/definition.json --workload /work/prepared \
  --harness-sha <exact-harness-commit> --pnpm-bin /tools/pnpm-native \
  --output /work/disabled-proof --scratch /work/control-scratch \
  --timeout-ms 1200000 --run-attempt 1
```

The selected pnpm must be a preprovisioned physical ELF64 x86_64 executable at
version 12.15.0. Its bytes are bound; downloads and version switching are disabled.
Output and scratch must be new physical directories outside both checkouts.
The control uses the paired runner's arguments and compares the full prepared
inventory before and after the settled child; this is not continuous monitoring.
Logs, oracle results, disabled-cache diagnostics and complete input deltas remain
in the output, including explicit unavailable results after failures. Explicit
Node flush-call announcements are allowed while caching is disabled; cache files,
cache reads/writes and unknown native diagnostic events still fail the control.
Uncertain child settlement retains scratch and prevents inspecting the workload.

The receipt is `disabled-only`, with `timingAdmission: false`. It does not install
or prepare dependencies, run empty/seeded controls, or admit paired measurements.

#### Prepared workload cache controls

Use `--mode node-cache-workload-qualification` with the same arguments to run
exactly one disabled, empty, then seeded control under one aggregate deadline.
Each control must pass the same twenty-case oracle and full input inventory.
The empty control must report a missing launcher cache and uninitialized V8 cache.
Only then does the runner copy its cache to `seed/`, record every file's bytes and
hash, and seal files to `0400` and directories to `0500`.

The seeded control restores a fresh writable copy. Its launcher must report a
cache hit accepted by V8, with that cache file present in the sealed seed. The
runner checks the original seed's bytes and permissions before and after the
settled child. The first failure stops the sequence; each attempted control's
receipt, log and available report remain in the output. `qualification.json`
summarizes the result, and the sealed seed remains available for inspection.
Expired deadlines and uncertain child settlement retain explicit unavailable
checks; uncertain children retain scratch.

These controls qualify launcher cache behavior for the supplied workload only.
They do not prove descendant-module acceptance or provide timing admission;
`timingAdmission` remains `false`, and the runner produces no paired analysis.

The OpenClaw Performance workflow exposes this as the manual-only
`node-cache-workload-qualification` mode. It uses the event SHA as the harness
and the fixed workload commit `8cfbac51a27a1195176a3564f6d7cfd7d6994c85`.
Leave `target_ref` empty or set it to the event SHA; dispatch a fresh run instead
of rerunning an attempt. Other performance, release and publishing jobs stay
excluded, regardless of their input flags.

The job prepares dependencies online with the workload's pinned pnpm installer,
frozen lockfile and isolated store. It generates Kysely types before the control
runner snapshots the prepared tree. Node is pinned to `24.22.1`; the committed
public definition also binds its executable hash, the five workload sources and
twenty expected cases. The observed runtime fingerprint is retained before the
fixed-runtime comparison, including its executable SHA-256. Preparation has a
40-minute preparation timeout shared by the installer and Kysely generation,
controls have one 30-minute deadline, and the job has a 75-minute limit. Controls disable
package downloads and reject persistent changes to prepared inputs.

The `node-cache-workload-<run-id>-<attempt>` artifact retains preparation logs,
per-control receipts, the sealed seed when available, and terminal evidence on
failure. It is qualification evidence only; it does not enable timing admission
or publish a report.

#### Admit prepared workload qualification

The `node-cache-qualification-admission` CLI validates existing disabled, empty
and seeded receipts against the same committed harness, physical workload,
runtime and sealed seed. It writes a v2 `manifest.json`, bound provenance in
`qualification.json` and a terminal manifest to a new physical output directory
outside both checkouts and the qualification directory.

```bash
node scripts/vitest-pair-benchmark.mts --mode node-cache-qualification-admission \
  --definition /work/definition.json --workload /work/prepared \
  --qualification /work/control-proof --output /work/admission \
  --harness-sha <exact-harness-commit> --pnpm-bin /tools/pnpm-native \
  --timeout-ms 600000 --run-attempt 1
```

Admission has one explicit deadline of at most ten minutes. Success requires
final revalidation; rejected receipts retain a failure terminal manifest after
the output directory is admitted. Earlier-harness receipts, including `ff3d6bec`,
cannot admit the new harness: produce fresh controls at its exact commit.
This mode does not run controls or measurements, install dependencies, change
workflows, or grant timing admission. `timingAdmission` remains `false`.
It binds the recorded prepared-inventory digest; a measurement consumer must
compare a fresh whole-workload inventory before starting measured calls.

#### Qualified paired measurements

`node-cache-qualified-measurement` admits a completed three-control output and
uses the existing paired runner. Keep the physical workload directory, harness
commit, runtime, native pnpm and sealed seed unchanged after qualification.
Receipts from a different harness commit or workload path do not qualify.

```bash
node scripts/vitest-pair-benchmark.mts --mode node-cache-qualified-measurement \
  --definition /work/definition.json --workload /work/prepared \
  --qualification /work/controls --harness-sha <exact-harness-commit> \
  --pnpm-bin /tools/pnpm-native --output /work/measurements \
  --scratch /work/measurement-scratch --timeout-ms 9000000 --run-attempt 1
```

Output and scratch must be new physical directories, disjoint from the two
checkouts and qualification output. Admission verifies all control reports,
logs, source identities and seed files. The runner compares its initial full
prepared inventory with the control inventory before starting a measured call.
It rechecks source, receipt and seed identities before success. Failed admission
produces a failed terminal receipt and starts no measured workload.

The explicit timeout covers admission, all twenty alternating pairs and final
verification, with a maximum of 150 minutes. GNU `/usr/bin/time` is required.
Both treatments use the same selected pnpm and Node PATH, fixed offline settings,
fresh writable cache namespaces and disabled Vitest caches. Native diagnostic
tracing stays off during measurement. Incomplete pairs admit no comparison.
The earlier qualification receipt retains `timingAdmission: false`; the new
measurement output records the verified provenance and resulting analysis.
This CLI does not add a scheduled workflow, install dependencies or publish data.

The manual `node-cache-qualified-measurement` workflow mode prepares the same
fixed workload and runs fresh controls followed immediately by measurement at
the same harness SHA. Use a fresh dispatch with `target_ref` empty or equal to
that SHA. It does not reuse artifacts from an earlier run. A failed control
prevents measurement; both modes retain the same shared workload arguments and
offline cache settings. Release, live-provider and publishing inputs cannot
select other jobs in this mode.

This mode has a 240-minute job limit. Its first owned validation step records a
230-minute work deadline to target a ten-minute finalization allowance. This
anchor is not the runner's job-start time, so the actual finalization allowance
can be shorter. The preparation admission deadline
is 40 minutes after that anchor and includes checkout, runtime and pnpm setup
elapsed time. Checkout and setup actions each have a five-minute timeout;
runtime verification has two minutes. The admission deadline does not cancel
an action asynchronously: after these bounded steps, installation is rejected
if no preparation budget remains. The installer and Kysely generation share
that remaining budget, with 30 seconds reserved for TERM/KILL settlement.
Successful preparation is rejected if either absolute deadline has passed before
controls are admitted. Controls receive at most 30 minutes and measurement
at most 150 minutes, each capped by the remaining work budget. An exhausted
budget stops before the next command. These are execution limits, not estimates
of how long the workload will take.

Measurement uses new physical output and scratch directories outside both
checkouts and the control output. It finishes before the control artifact is
finalized. The separate `node-cache-measurement-<run-id>-<attempt>` artifact
retains admission provenance, paired records, analysis when complete and the
measurement terminal; the control artifact retains its original qualification
terminal and the recorded workflow clock. Finalizers create failure terminals
only when absent, and both uploads run after failure. No report is published.

## <a id="security-review-reconciler"></a> 安全审查协调器

每十分钟，安全审查就会协调 CI 从上一次成功的预定传递开始前五分钟到五分钟前的完成情况（六十分钟回退，十二小时上限）。无间隙地穿过瓷砖；延迟或下降的 cron 刻度只会扩大下一个窗口，直到上限。运行列表涵盖从窗口前三小时到当前时间的创建时间。 GitHub 将每个过滤查询的上限限制为 1,000 个结果，因此解析器将报告总数超出该限制的范围一分为二。每个较小的范围都会被分页，直到一个短页，并且其不同的运行计数必须覆盖其首页上报告的总数。在任何状态发布或矩阵输出之前，十个整页或少于报告的不同运行都会失败，保留锚点以进行完整重试。包含范围端点间隔一秒，运行 ID 跨页面和切片进行重复数据删除。短于 10 分钟但仍超过 1,000 次运行的范围在状态发布或矩阵输出之前失败，因此覆盖的窗口不会前进。下一次扫描将从上次成功扫描的基础上重新扫描。预定的解析器传递共享一个并发组，而不取消活动传递； GitHub 保留一个待处理的传递，该传递仍然从最后一个成功的窗口开始。每个通道最多选择 100 个 PR 头，最旧的 CI 首先完成，运行 ID 打破平局，并在达到上限时停止读取状态。如果候选人仍然存在，则 `reconcile-backlog` 作业在选定的审核完成后将无法通过工作流程。这保持了相同的锚点：审查的头具有新的状态，允许下一个计划的传递从同一窗口中选择剩余的部分。

协调器中断时间超过 12 小时后，较旧的丢失完成需要重新推送或重新运行安全审查。

CI 重播会保留其原始创建时间。窗口前三个多小时创建的运行的重新运行依赖于其自己的完成交付；如果丢失，新的推送或重新运行安全审查可以恢复它。

完全跳过的 CI 运行将被忽略。解析器按时间倒序读取状态历史记录，并仅使用创建者类型为 `Bot` 的 `github-actions[bot]` 中的最新 `openclaw/ci-gate` 状态。其他出版商将被忽略。仅当操作所属状态缺失、早于 CI 完成或待处理时，才会运行正常审核。只有在 CI 完成时或之后创建的非待处理状态才会被解决并停止重选。每个待处理状态仍然符合资格，包括预完成 CI 读取后发布的审核等待。当头部合法地等待更新的正在进行的 CI 时，平铺窗口会限制无害的额外审查。它从不检查 PR 代码，并在每次传递时使用一个托管的 `ubuntu-24.04` 解析器作业，运行列表读取加上每个新完成的头的分页状态历史记录读取，并且没有 Blacksmith 注册。请参阅 [ 安全审查检查 ](/ci/pipeline#security-review-checks)。

## <a id="qa-lab"></a> QA 实验室

QA 实验室在主智能作用域工作流之外拥有专用的 CI 流水线。智能体一致性检查被嵌套在更广泛的 QA 和发布测试框架中，而不是独立的 PR 工作流。若需要让一致性检查随更广泛的验证运行一起执行，请使用 `Full Release Validation` 并设置 `rerun_group=qa-parity`。

- `QA-Lab - All Lanes` 工作流每晚在 `main` 上运行，也支持手动触发；它会分发运行模拟一致性检查，以及实时的 Matrix、Telegram、Discord、WhatsApp 和 Slack 作业。实时作业使用 `qa-live-shared` 环境；Telegram、Discord、WhatsApp 和 Slack 使用 Convex 租约，而 Matrix 会配置一次性本地凭据。
- 手动和计划聚合运行保留默认的 `all` 并发范围。可信发布调用使用单独的 `matrix` 和 `buzz` 范围，因此这些通道可以针对一个目标 SHA 一起运行； Matrix 对相同 SHA 的调用仍会序列化，而 Buzz 调用则跨 SHA 进行序列化，因为它们共享池凭据。
- Release Matrix catalog validation uses GitHub-hosted Ubuntu in `github` and `boat` modes and the 4-vCPU Blacksmith class otherwise, with a 90-minute job budget. Changes to that timeout, runner size, or concurrency require a matching workflow guard and exact-candidate release proof.
- `QA Profile Evidence` 在八个独立作业中平衡分类类别组，将非隔离实时频道保留在一个分片上，然后要求 QA 实验室将其经过验证的证据合并到一个经证明的 `qa-evidence.json` 中。超时或丢失的分片总是会导致聚合失败； `allow_failures`仅在每个分片完成并产生有效证据时适用。直接 `Maturity scorecard` 会调度默认的 `allow_failures`，因此不完整的证据仍然可以呈现诊断文档工件。最终结果门在可选的 generated-PR 发布后运行，并在任何场景失败或仍然被阻止时运行失败；默认情况下，可重用的发布调用仍然严格。

计划、手动和发布 Matrix 检查使用固定响应模拟提供程序，因此实时传输合约与模型延迟和正常提供程序插件启动隔离。 Telegram 发布检查使用相同的固定响应模型设置。实时传输网关禁用内存搜索，因为 QA 奇偶校验单独覆盖内存行为；提供程序连接由单独的实时模型、本机提供程序和 Docker 提供程序套件涵盖。

`OpenClaw Release Checks` 还会在发布批准前运行发布关键的 QA 实验室流水线；其 QA 一致性检查门禁会将候选包和基线包作为并行流水线作业运行，然后将两个构件下载到一个小型报告作业中，以进行最终的一致性比较。

对于正常 PR，请遵循范围 CI/check 证据，而不是将奇偶校验视为必需状态。

## OpenGrep

OpenGrep PR-diff and manual full scans run on GitHub-hosted Ubuntu 24.04.

## CodeQL

The `CodeQL` workflow is a narrow first-pass security scanner. Hourly, manual, and non-draft pull request runs scan Actions workflow code and the highest-risk JavaScript/TypeScript surfaces with high-confidence security queries filtered to high/critical `security-severity`.

Main scans run at minute 23 of every hour, separately from CI. An active scheduled scan finishes; a newer hour can replace pending work. Main pushes do not start another scan. Manual dispatch always runs all seven categories and stays independent of the schedule.

Scheduled admission compares accumulated changes separately for each of the seven categories, against that category's last successful scan. Inputs come from its CodeQL profile's extraction paths; shared workflow, admission, and query configuration changes refresh every category. Supported `paths-ignore` patterns exclude files that CodeQL does not extract; unknown pattern syntax retains the scan. The seven decisions share run, job, and tree metadata within one admission step, while keeping independent successful baselines. Changes limited to comments, blank lines, or standalone `-whitespace` rules in regular `.gitattributes` files do not invalidate extraction; other attribute changes remain shared inputs. When GitHub caps the changed-file list, admission uses an exact Git tree comparison before authorizing a skip. Unchanged inputs skip that category; missing proof, unsupported profiles, incomplete comparisons, and lookup failures run it. Proof older than 24 hours triggers a fresh scan even without source changes. Skipped scans never advance the comparison baseline.

The pull request guard stays light: it starts for root or nested `.gitattributes` changes and changes under `.github/actions`, `.github/codeql`, `.github/workflows`, `packages`, `scripts`, `src`, or process-owning bundled plugin runtime paths, and it runs the same high-confidence security matrix as the scheduled workflow. Attribute changes select all seven categories because checkout transformations can affect either language. Android and macOS CodeQL stay out of PR defaults.

### <a id="security-categories"></a> 安全类别

| 类别                                          | 表面                                                                                                                             |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `/codeql-security-high/core-auth-secrets`         | 身份验证、机密、沙箱、定时任务和网关基线                                                                                  |
| `/codeql-security-high/channel-runtime-boundary`  | 核心 channel 实现契约，以及 channel 插件运行时、网关、Plugin SDK、机密、审计触点              |
| `/codeql-security-high/network-ssrf-boundary`     | 核心 SSRF、IP 解析、网络保护、web-fetch，以及 Plugin SDK SSRF 策略表面                                                |
| `/codeql-security-high/mcp-process-tool-boundary` | MCP 服务器、进程执行辅助工具、外发投递，以及 agent 工具执行闸门                                           |
| `/codeql-security-high/process-exec-boundary`     | 本地 shell、进程生成辅助工具、拥有子进程的捆绑插件运行时，以及工作流脚本胶水                             |
| `/codeql-security-high/plugin-trust-boundary`     | 插件安装、加载器、manifest、registry、包管理器安装、源代码加载，以及 Plugin SDK 包契约信任表面 |

### <a id="platform-specific-security-shards"></a> 平台特定的安全分片

- `CodeQL Android Critical Security` — 预定的 Android 安全分片。在工作流程理智接受的最小 Blacksmith Linux 运行器上手动为 CodeQL 构建 Android 应用程序。在 `/codeql-critical-security/android` 下上传。
- `CodeQL macOS Critical Security` — weekly/manual macOS 安全分片。在 GitHub-hosted Linux 上准备生成的 Mermaid 资源，然后在 GitHub-hosted Intel 运行器上手动为 CodeQL 构建 ARM64 macOS 应用程序，而无需使用索引存储或调试信息工件；从上传的 SARIF 中过滤依赖项构建结果，同时保留第一方生成的协议模型；并在 `/codeql-critical-security/macos` 下上传。其 macOS 作业有 90 分钟的上限，因为完整的跟踪构建和分析超出了之前 45 分钟的预算。保持在每日默认值之外，因为即使在干净的情况下，macOS 构建也会主导运行时。

### <a id="critical-quality-categories"></a> 关键质量类别

`CodeQL Critical Quality` 是匹配的非安全分片。它仅在 GitHub- 托管的 Linux 跑步者上的狭窄高价值表面上运行错误严重性、非安全性 JavaScript/TypeScript 质量查询，因此质量扫描不会花费 Blacksmith 跑步者注册预算。它的拉取请求防护有意小于预定配置文件：非草稿 PR 仅运行其接触表面的匹配分片，来自 13 个 PR- 可路由分片 — `agent-runtime-boundary`、`channel-runtime-boundary`、`config-boundary`、`core-auth-secrets`、`gateway-runtime-boundary`、 `mcp-process-runtime-boundary`、`memory-runtime-boundary`、`network-runtime-boundary`、`plugin-boundary`、`plugin-sdk-package-contract`、`plugin-sdk-reply-runtime`、`provider-runtime-boundary` 和 `session-diagnostics-boundary`。 `ui-control-plane` 和 `web-media-runtime-boundary` 不参与 PR 运行。 CodeQL 配置和质量工作流程更改运行完整的 PR 分片集（网络运行时分片键脱离其自己的 CodeQL 配置文件和网络拥有的源路径）。

手动派发接受：

```text
profile=all|agent-runtime-boundary|config-boundary|core-auth-secrets|channel-runtime-boundary|gateway-runtime-boundary|memory-runtime-boundary|mcp-process-runtime-boundary|network-runtime-boundary|plugin-boundary|plugin-sdk-package-contract|plugin-sdk-reply-runtime|provider-runtime-boundary|session-diagnostics-boundary
```

窄型材是 teaching/iteration 挂钩，用于单独运行一个优质碎片。

在拉取请求中，网络运行时分片以快速差异扫描开始。敏感套接字 imports/calls 和代理策略令牌、对其 queries/config/fixtures 的编辑以及对 Codex 传输的更改在同一 PR 作业中选择完整的 CodeQL 分析。对于受监控的非测试源的缺失或无效补丁也选择全面分析；元数据获取或解析失败会停止分片选择，而不是默默地跳过它。已知的普通差异保持快速路径。完整路径在分析之前运行语义查询测试，包括配置的 `packages/net-policy/src` 目录的覆盖范围以及精确的 owner/function 限额和测试路径排除的保留。对于任何 SARIF 发现或丢失的 SARIF 输出，全面分析都会失败；敏感差异是路由信号，而不是发现。

| 类别                                                | 表面                                                                                                                                                           |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/codeql-critical-quality/core-auth-secrets`            | 身份验证、机密、沙箱、定时任务和网关安全边界代码                                                                                                  |
| `/codeql-critical-quality/config-boundary`              | 配置 schema、迁移、规范化和 IO 契约                                                                                                         |
| `/codeql-critical-quality/gateway-runtime-boundary`     | 网关协议 schema 和服务器方法契约                                                                                                              |
| `/codeql-critical-quality/channel-runtime-boundary`     | 核心 channel 和捆绑 channel 插件实现契约                                                                                                  |
| `/codeql-critical-quality/agent-runtime-boundary`       | 命令执行、model/provider 调度、自动回复调度和队列以及 ACP 控制平面运行时合约                                               |
| `/codeql-critical-quality/mcp-process-runtime-boundary` | MCP 服务器和工具桥接、进程监督辅助工具，以及外发投递契约                                                                        |
| `/codeql-critical-quality/memory-runtime-boundary`      | Memory host SDK、memory runtime 外观、memory Plugin SDK 别名、memory runtime 激活胶水，以及 memory doctor 命令                                    |
| `/codeql-critical-quality/network-runtime-boundary`     | 网络策略包、原始 socket 和代理捕获运行时、SSH 隧道、网关锁、JSONL socket，以及推送传输表面                                 |
| `/codeql-critical-quality/session-diagnostics-boundary` | 回复队列内部结构、会话传递队列、出站会话 binding/delivery 帮助程序、诊断 event/log 捆绑包表面和会话医生 CLI 合约 |
| `/codeql-critical-quality/plugin-sdk-reply-runtime`     | Plugin SDK 入站回复调度、reply payload/chunking/runtime 辅助工具、channel reply 选项、投递队列，以及 session/thread 绑定辅助工具             |
| `/codeql-critical-quality/provider-runtime-boundary`    | 模型目录规范化、提供程序身份验证和发现、提供程序运行时注册、提供程序 defaults/catalogs 和 web/search/fetch/embedding 注册表    |
| `/codeql-critical-quality/ui-control-plane`             | Control UI 启动、本地持久化、网关控制流，以及任务 control-plane 运行时契约                                                          |
| `/codeql-critical-quality/web-media-runtime-boundary`   | 核心 web fetch/search、媒体 IO、媒体理解、图像生成，以及媒体生成运行时契约                                                    |
| `/codeql-critical-quality/plugin-boundary`              | 加载器、registry、公共表面，以及 Plugin SDK 入口点契约                                                                                             |
| `/codeql-critical-quality/plugin-sdk-package-contract`  | 已发布包侧的 Plugin SDK 源代码以及 plugin package contract 辅助工具                                                                                      |

质量与安全分离，这样质量发现可以被调度、度量、禁用或扩展，而不会掩盖安全信号。Swift、Python 和捆绑插件的 CodeQL 扩展应仅在范围狭窄的配置具备稳定运行时间和稳定信号之后，作为有范围或分片化的后续工作再加回来。

## <a id="maintenance-workflows"></a> 维护工作流

### <a id="pr-ci-sweeper"></a> PR CI 扫地机

`PR CI Sweeper` 每小时在第 7 分钟检查最近的拉取请求。它会修复丢失的 `pull_request`、CI 和 GitHub `startup_failure` 通过有界的 close/reopen 循环运行，在启动基础设施恢复时发出警告。草稿、最近更新或冲突的 PR 以及启用了自动合并的 PR 保持不变。附加排队、正在运行、失败或取消的 CI 会阻止恢复：取消并不能证明提供程序失败或测试从未执行，因此清理器永远不会自动重新执行这些工作流程。

### <a id="comment-automation"></a> 评论自动化

Comment jobs reject known no-ops before acquiring a hosted runner. Maintainer
Command Reactions skips comments without a tracked command prefix when using its
default list. Ordinary links and paths without those prefixes no longer allocate
a runner. The full parser still checks command boundaries. Any nonempty `MAINTAINER_COMMAND_REACTIONS` override retains the full matcher,
including commands without slashes. Auto response skips Bot-authored issue
comments that Barnacle already ignores and targets whose author association
already exempts them. Its edit admission retains title, body, and PR-base changes.
PR context checks omit the policy's known bot and privileged-author exemptions.
Labeler retains title/base PR edits and skips issue edits that leave the title
unchanged. These decisions happen before checkout and runner allocation.

自动响应、贴标机、PR 上下文检查和 ClawSweeper 仅在作业准入后获取并发槽。跳过的事件不能替代有用的待处理工作。贴标机对每个 PR 和问题使用单独的组，并单独序列化手动回填； PR 上下文检查取消对同一 PR 的取代检查。 ClawSweeper 保留其针对问题和 PR 事件以及所有 label/comment 摄入的每项取消规则，仅跳过显式空的元数据编辑。每种事件类型都有自己的通道：评论按评论序列化，并且评论活动运行从不共享组。 PR 事件和评论在 PR 头上留下检查运行，其中即使在新的运行成功后，GitHub 也会将取消的运行视为未通过，因此只有同一 PR 上的较新的 PR 事件可以取代 PR 事件运行，并且没有任何内容取消审核运行。安全审查省略了 PR 仅散文编辑，同时保留 base/permission 更改、头部更改和批准撤销；其按人头评论连载仍然不会取消。

### <a id="dependency-audit"></a> 依赖性审计

`Dependency Audit` 每天 07：23 UTC 并手动调度运行生产锁定文件审核。它与 PR CI 保持独立，并且在发现结果、不可用的建议或无效数据时失败。该红色分类信号不是必需的 PR 检查，并且从不进行门合并。跟进 `main` 上的依赖项碰撞。每个依赖图作为一个请求提交；发布检查将其产品和工具图分开。

两者都发布了 CI，并且此严格审核会在作业摘要中发布结果、包计数、持续时间、时间戳和有限失败原因。完成的 npm 检查仅涵盖 npm 批量咨询，而不是每个上游咨询来源。

分类所有者是 **@steipete**，于 2026 年 9 月 3 日在 [#137960](https://github.com/openclaw/openclaw/pull/137960) 中设置。没有 `.github/CODEOWNERS` 规则涵盖 `.github/workflows/dependency-audit.yml`，因此该行是该所有权的唯一记录。调查失败的计划运行并重新运行严格的工作流程以确认恢复：

```bash
gh workflow run dependency-audit.yml --repo openclaw/openclaw --ref main
```

GitHub 将计划运行通知发送到工作流创建者或最新的 cron 编辑器，具体取决于该帐户的操作通知设置。取得所有权时保持这些通知处于启用状态；摘要提及不会发送警报。参见[GitHub的工作流通知规则](https://docs.github.com/en/actions/concepts/workflows-and-actions/notifications-for-workflow-runs)。

对于本地复制，请运行 `node scripts/pre-commit/pnpm-audit-prod.mjs --audit-level=high`。添加 `--ci` 选择较短的 30 秒诊断预算，但保留退出代码：0 表示没有匹配的结果，1 表示结果或错误，2 表示覆盖不完整。此直接诊断命令和每日依赖性审核保留这些非零退出。普通pull-request、push、预定CI跳过审核。 CI 仅针对以 `full-release-validation-` 或 `release-native-android-` 开头的 `workflow_dispatch` ID 运行它；每个非零审核退出都会成为退出代码为 0 的警告。可选的 `pnpm-audit-prod` 预提交挂钩使用相同的仅警告包装器并保留审核输出。依赖项建议无法阻止 CI、本地提交或发布。单独发布的 `pnpm deps:vuln:gate` 仍然可以阻止已知的恶意软件；漏洞公告中仍然存在警告。

### <a id="docs-sync-publish-repo"></a> Docs 同步发布存储库

`Docs Sync Publish Repo` 汇编了英文，ClawHub，并在 `openclaw/docs` 中保存翻译页面。每次最终变基之后和推送之前，它都会使用 `npm ci` 安装发布者现有的 npm 锁，并检查生成的文档树。除非发布者清单或锁定发生更改，否则推送会重试重用该安装。检查器在 Node 24 上本地运行；未安装单独的检查器依赖关系图或 TypeScript 加载程序。

一次性操作验证缓存通过存储库相对路径和完整的原始内容哈希记录成功的页面检查。检查器和帮助器更改、Node/runtime 更改或 requested/installed npm 锁定更改会使重用无效。缓存数据丢失或损坏会触发全面检查；已删除的页面将从下一个成功的缓存中删除。每次都会检查 `docs.json`，包括热运行时。只有成功的主分支工作流程才能将工件保存在发布存储库之外。检查器保留其 Markdown/MDX 格式检测、有毒文本检查和组件缩进检查；它不会取代站点渲染器或跨页面链接验证。

### <a id="docs-agent"></a> 文档代理

`Docs Agent` 工作流程使现有文档与最近发生的更改保持一致。它没有纯粹的时间表。选择加入的完整主推 CI 运行可以允许自动写入；每小时主层 CI 不能。在未设置 `OPENCLAW_CI_ON_PUSH` 的情况下，使用显式非机器人文档代理调度来运行它。在允许写入作业之前，只读作业会验证上游 CI 工作流程、准确完成的运行尝试、当前主 SHA、成功聚合以及成功的修订确认步骤。该生产者步骤是 absent/skipped，用于主层运行、仅安全推送、失败的完整 CI 以及另一个目标或缩小范围的手动验证。普通的机器人推送仍然被排除在外。

只有已承认的写入作业才会占用非取消文档并发槽，因此跳过的推送无法取代待处理的合格自动或手动工作。工作流运行调用重新检查主要新鲜度并检查最多 100 次最近运行的精确尝试作业证据。排队或活动的写入作业，或最近实际运行代理的尝试，均计入一小时的节奏。取消和跳过的工作流程、拒绝验证以及跳过代理的已完成写入器门不计算在内。被承认后，代理会从源 SHA 审查先前成功写入作业（其代理步骤成功到当前 `main`）。

失败的代理尝试可能会在一小时内阻止另一次尝试，但不会推进审核基础。如果无法读取历史证据，则门在运行代理之前会失败。

### <a id="duplicate-prs-after-merge"></a> 合并后 PR 重复

`Duplicate PRs After Merge` 工作流程是用于土地后重复清理的手动维护人员工作流程。它默认为空运行，并且仅在 `apply=true` 时关闭明确列出的 PR。在变异 GitHub 之前，它会验证已着陆的 PR 是否已合并，以及每个副本是否具有共享引用的问题或重叠的更改块。

```bash
gh workflow run duplicate-after-merge.yml \
  -f landed_pr=70532 \
  -f duplicate_prs='70530,70592' \
  -f apply=true
```

### <a id="update-migration"></a> 更新迁移

`Update Migration` 每周日 03：17 UTC 运行扩展的已发布升级基线，并手动调度。它保留 `plugin-deps-cleanup` 和 `legacy-operator-state`，没有提供商机密。其单独的非取消计划组合并挂起的运行，并且无法取消手动验证。请参阅 [ 包验收套件配置文件 ](/ci/release-validation#suite-profiles)，了解运行时基线分辨率、每个基线分组、78-90 跑步者分钟的每周计划津贴以及成功升级要求。 [跑步者注册预算](/ci/capacity#runner-registration-budget)与PR和主要入场费分开计算每周爆发量。

## <a id="clawsweeper-activity-forwarding"></a> ClawSweeper 活动转发

`.github/workflows/clawsweeper-dispatch.yml` 是从 OpenClaw 仓库活动到 ClawSweeper 的目标端桥接。它不会检出或执行不受信任的 pull request 代码。该工作流会使用 `CLAWSWEEPER_APP_PRIVATE_KEY` 创建一个 GitHub App 令牌，然后将精简的 `repository_dispatch` 负载派发到 `openclaw/clawsweeper`。

调度 API 调用重试速率限制失败最多五次尝试，并进行二次退避。其他 API 错误立即停止，并且用尽的重试保留最终的 API 退出代码。调度呼叫者在失败时发出警告并继续，而不是报告调度成功。

该工作流包含三条通道：

- `clawsweeper_item`：用于精确的 issue 和 pull request 审查请求；
- `clawsweeper_comment`：用于 issue 评论中的显式 ClawSweeper 命令；
- `github_activity`：用于 ClawSweeper 代理可能检查的常规 GitHub 活动。

`github_activity` 流水线仅转发规范化的元数据：事件类型、动作、actor、仓库、条目编号、URL、标题、状态，以及在存在时评论或审查的简短摘录。它有意避免转发完整 webhook 正文。`openclaw/clawsweeper` 中接收的工作流是 `.github/workflows/github-activity.yml`，它会把规范化事件发布到 OpenClaw Gateway hook，供 ClawSweeper 代理使用。

主分支上的推送仍作为 `github_activity` 观察事件处理。它们不会生成托管的逐提交报告或提交 Check Runs。

常规活动属于观察，而非默认交付。ClawSweeper 代理会在其提示中收到 Discord 目标，并且仅当事件令人意外、可采取行动、存在风险或具有运维价值时，才应发布到 `#clawsweeper`。常规的开启、编辑、机器人活动、重复的 webhook 噪声和正常的审查流量都应返回 `NO_REPLY`。

将 GitHub 标题、评论、正文、审查文本、分支名和提交消息在整个路径中都视为不受信任的数据。它们是用于摘要和分诊的输入，而不是用于工作流或代理运行时的指令。

### Barnacle inactivity lifecycle

The `Stale` workflow runs at 03:17, 09:17, 15:17 and 21:17 UTC.
It uses GitHub-hosted Ubuntu so scheduled runs do not depend on restricted Boat admission.
`scripts/github/stale-lifecycle.mjs` owns issues and PRs, including manual backfills.
It replaces the old issue action, separate bug marker, inline backfill and global
48-hour closed-issue locker.

| Item                                      | Qualifying human inactivity | Full notice grace |
| ----------------------------------------- | --------------------------- | ----------------- |
| Unassigned ordinary issue or PR           | 7 days                      | 7 days            |
| Contributor-assigned ordinary issue or PR | 14 days                     | 7 days            |
| Bug issue, assigned or unassigned         | 30 days                     | 14 days to retest |

Creation age does not override recent human activity. Human comments, reviews,
content edits, assignment changes and PR head changes restart the clock. Bot
comments, review ratings and automation-only edits do not. Unknown history,
ownership or head timing preserves the item. PR exact-head executed CI protection
remains: a successful named CI gate, or a product check with a successful aggregate.

Security/P0/P1, current maintainer authors/assignees, `no-stale`, `bad-barnacle`,
pinned/hold/in-progress labels and `clawsweeper:queueable-fix` are protected.
Issues with `enhancement` retain their existing exemption.
`clawsweeper:source-repro` and `clawsweeper:fix-shape-clear` describe review evidence,
not ownership holds. Alone, they do not block the inactivity lifecycle or existing
reason-driven responses, and do not establish that a repair worker is active.
Maintainers use `no-stale` for a durable hold, then explicitly remove it when work
can resume. Known freeform maintainer holds must be normalized or adjudicated
before migration can close their items; silence is not release of a hold.

Warnings name the full 7- or 14-day grace after the message and reopening/hold
route. The server's comment creation time starts that grace. Only an unedited comment
from an authenticated Barnacle bot/app pair with the current v2 item, cohort and
PR head can start grace. Old warnings and changed cohorts/heads get a fresh notice
and full new grace. A human posting the same text does not start automated grace.

An unanswered bug retest notice can end in `not_planned` administrative closure.
It does not assert that the bug is fixed. Actual verification stays evidence-based;
ClawSweeper receives the stale-bug label event, but its reviews cannot shorten
Barnacle's grace. Closed issues stay unlocked so later retest replies remain possible.
The workflow audits recent Barnacle bug closures for authenticated current-policy
notice/close receipts, human inactivity, the full grace and administrative reason.
That audit does not reconstruct historical label or ownership changes; live
admission checks remain responsible for those protections before closure.
Separately authorized reason-driven responses, such as invalid or spam, are
audited against the response owner's exact authenticated receipt instead of an
inactivity notice. They do not assert that a bug was fixed.

The scan completes paginated metadata before effects, uses one identity cursor
and one 50-close cap across issues/PRs, and checkpoints only completed decisions.
Missing cursor data cannot shorten grace. Warnings and closes verify exact comment
readback and re-read state, ownership, activity and head before continuing.
Failed or uncertain effects stop visibly; the next run reconciles existing receipts.

For a bounded canary, dispatch `stale.yml` with exact `item_numbers`,
`dry_run=true` and a small `max_closures`. Review the decisions before an approved
live run of the same executor. Keep held/protected items as unchanged negative
controls. Production canaries need actual bot notices and the real 7/14-day grace;
clock-controlled tests prove terminal closure without waiting, but do not establish
that a production canary has closed. Never adopt a manual warning or shorten grace.

## <a id="related"></a> 相关内容

- [安装概览](/install)
- [发布渠道](/install/development-channels)
