---
summary: "更改范围检测和选择 CI 通道的每区域规则"
read_when:
  - "您需要知道为什么选择或不选择一条车道进行差异"
  - "您正在更改更改范围检测"
title: "范围选择"
sidebarTitle: "选择"
---

范围变化检测、本机通道选择以及决定 diff 选择哪些通道的按区域路由规则。 [CI 范围和路由](/ci/scope-and-routing) 索引的一部分。

跑步者的放置与覆盖范围的选择是分开的。在自动上游混合首次尝试中，预检可能会卸载安全性，最多三个选定的 Control UI 单元行，并且当 [complete 托管基础最多有 40 行 ](/ci/capacity#bounded-hybrid-hosted-offload) 时，仅卸载浏览器扩展 E2E 行，将可选添加总数保持在 45 以内。基数超过 40 时，将这些行保留在 Blacksmith 上，并保留其原始测试和工人； 45 以上的合格基地也会发出警告，同时保留完整的基地清单。窄 PR 准入保留完整的 lint/type 行模板以及一项托管的 `check-plan` 作业。稍后的行减少不会扩大该准入范围，因此即使最终选定的库存适合，可选卸载也可以保留在 Blacksmith 上。

## <a id="scope-and-routing"></a> 范围与路由

主层 CI 默认为 [ 每小时 ](/ci/scheduled-workflows#hourly-main-ci)。下面的主推通道选择描述了选择加入的 `OPENCLAW_CI_ON_PUSH=true` 路径。每小时运行选择完整的主层，包括 Android，没有更改路径过滤。完整的手动和发布验证还选择预定工作流程指南中描述的仅发布证明。

范围逻辑位于 `scripts/ci-changed-scope.mjs` 中，并由 `src/scripts/ci-changed-scope.test.ts` 中的单元测试覆盖。普通的手动调度会跳过范围变化检测，并使预检清单的行为就好像每个范围区域都发生了变化。精确头 `release_gate` 异常评估获取的拉取请求合并树并保留其 macOS、iOS-build 和生成的本机语言环境决策，同时仍然验证本机源。

The Node Runtime Conformance workflow selects TypeScript and Rust proofs from
exact PR revisions using the same input lists as scheduled proof reuse.
TypeScript-only tooling changes omit Rust; Rust configuration changes omit
TypeScript. Shared protocol versions, fixtures, and crate changes retain both.
Deleted, unknown, malformed, or capped diff inputs retain both proofs. Manual
runs and existing scheduled proof policies remain unchanged.

### <a id="pr-vs-hourly-vs-release"></a> PR 对比每小时对比发布

普通的 `pull_request` 运行（包括来自分叉的贡献）使用以下验证层。对于推迟的作业，预检清单会发出错误的选择标志并省略校验矩阵行，因此 `openclaw/ci-gate` 接受它们的预期缺席。导入循环和 Kysely 护栏检查仍然阻塞在所需的防护行中。

| 证明                               | 普通PR                           | 每小时主要层             | 完整发布验证       |
| ----------------------------------- | ------------------------------------- | ---------------------------- | ---------------------------- |
| 真实网关 Control UI E2E         | 延期                              | 现有库存           | 现有库存            |
| Windows Node 测试                  | 延期                              | 现有五排库存  | 现有库存            |
| macOS Node 和 Swift 作业           | 延期                              | 现有tests/packages      | 现有的原生阶段        |
| iOS build/simulator smoke           | Deferred                              | Existing tests phase         | Excluded; app-release owned  |
| 已发布的驱动程序更新             | 推迟，包括更新所有者     | 现有托管更新单元 | 现有托管更新单元  |
| Dependency/dead-export 扫描（Knip）  | 延期                              | 现有支票               | 现有支票                |
| 导入周期（运行时和类型）   | TypeScript 更改的并行保护 | 现有支票              | 现有支票               |
| 凯瑟利护栏                   | 源并行防护 TypeScript  | 现有支票               | 现有支票                |
| 其他运行时 topology/architecture | 延期                              | 现有支票               | 现有支票                |
| Android screenshots                 | Deferred                              | Already excluded             | Excluded; app-release owned  |

Deleted paths retain bounded inventory coverage in the Node plan. The policy
watch selects `extensions/qa-lab/src/scenario-catalog.test.ts` when a changed
path is absent, because YAML code and documentation references are not imports.
For removed `ui/**/*.test.{ts,tsx}` paths, it also selects
`test/vitest-ui-package-config.test.ts`, which validates the literal Node-driven
browser inventory against discovered files. Changed-scope detection includes
both sides of renames. Existing unrelated files do not activate these watches;
the selected tests use the existing Node packing, runners, and row caps.

New test files outside the ordinary `src/`, `test/`, `extensions/`, `packages/`,
and `ui/` suite roots also select `test/vitest-projects-config.test.ts`. This
checks that opt-in tests have an explicit full-suite owner or exclusion. The
policy watch compares matching paths with the PR base, treating rename
destinations as additions. Edits to existing files do not add this check;
live and E2E tests retain their separate owners.

导入周期检查阻碍了正确性防护。架构延迟后，四个周期到达主线程（[#165174](https://github.com/openclaw/openclaw/pull/165174)、[#165274](https://github.com/openclaw/openclaw/pull/165274)、[#165304](https://github.com/openclaw/openclaw/pull/165304) 和[#165346](https://github.com/openclaw/openclaw/pull/165346)）。 [每小时作业 111622440413](https://github.com/openclaw/openclaw/actions/runs/37265802634/job/111622440413) 在运行周期上花费了大约 14 秒，在 Madge 上花费了 57 秒。运行时检查器已经在 PR 防护中运行；恢复 Madge 还可以恢复类型循环覆盖范围，而无需更大的架构包。在选择 Madge 或 Kysely 的普通 PR 上，`check-guards-architecture` 在 `check-guards` 旁边运行选定的源检查。两行都在预检后开始，使用相同的跑步路线，并且必须通过。这会添加一个 checkout/setup，同时消除两组之间的串行依赖性。非 TypeScript 防护和 hourly/manual/release 命令保留其现有的执行所有者。

当 `src/`、`extensions/` 或 `packages/` 下的 TypeScript 更改时，Kysely 护栏在并行源检查行中运行。延迟后，两个原始 SQL 边界违规到达 main：`495c243be11a`（[#165546](https://github.com/openclaw/openclaw/pull/165546)，由 [#165637](https://github.com/openclaw/openclaw/pull/165637) 修复）和`fe43e10f4952` （[#165678](https://github.com/openclaw/openclaw/pull/165678)）。 [小时作业111895593533](https://github.com/openclaw/openclaw/actions/runs/37349110851/job/111895593533)在护栏上花了大约35秒。这仅恢复 `lint:kysely`；生成的数据库类型验证 （`db:kysely:check`）、已弃用的 API、包装器阴影、JSDoc 和数据库优先检查保留在其现有的 hourly/manual/release 架构行中。

这些工作很频繁PR尽管有重叠的源测试和静态检查，但仍存在关键路径。移动他们的准入会在保留的层中保留相同的案例、断言、命令、工人限制和跑步者选择。现在可以在合并后发现仅由延迟作业捕获的缺陷。Android屏幕截图仍仅供发布，因为每小时主要已排除屏幕截图捕获；此更改不会扩大每小时库存。

普通手动调度和精确头 `release_gate` 后备保留其先前的选择。层决策使用实际的工作流事件，而不是调度回退使用的 PR 计划模式。 Mocked/bundled `checks-ui-e2e`、UI 单元测试、浏览器扩展证明、Android unit/lint 工作以及独立的 protocol/localization 检查保留其现有的 PR 所有者。 SwiftLint 和 SwiftFormat 在移动的 Apple 作业内运行并随其移动；没有引入新的就业岗位。独立本机 Periphery 工作流程和 iOS 屏幕截图作业保留其现有选择。

For ordinary current-checkout PRs, known Python skill changes select that skill's
complete Ruff and pytest suite. Shared, missing, unknown or mixed inputs retain
all skill suites. Scheduled and release runs retain full coverage.

Android phone source changes can skip Wear unit tests. Wear test/debug-only
changes can skip phone unit tests. Both phone lint variants remain selected,
including when third-party lint moves from the omitted Wear row to its phone
row. Wear production strings feed phone generation, so those changes, shared
modules, build inputs, missing files and full validation retain all unit rows.

### <a id="published-driver-update-cell"></a> 已发布驱动程序更新单元

`scripts/lib/ci-published-driver-update-plan.mts` 排除普通 PR，即使更新所有者或单元本身发生更改也是如此。当前主层和普通manual/release CI独立于改变的路径选择单元；早于harness的冻结目标会忽略它。精确头 `release_gate` 规划保留其现有的更新程序、激活、切换、金丝雀和启动跟踪所有者映射，并使用不可用的差异保留单元。执行还要求所选的签出版本等于调用者的 `github.sha`。 Exact-head 调度回退和选择不同版本的其他 target-ref 调度会跳过此单元格，并将原因记录在 CI 门摘要中；他们不提供该目标的已发布驱动程序证明。

可重用工作流仅检查 `github.sha`，禁用凭据、只读内容权限、无继承机密并关闭依赖项缓存。它不能接受不同缓存范围内的调用者选择的结帐引用。选定的 `build-artifacts` 作业将其现有构建与标准完整性检查打包在一起，并发布一个候选 tarball。该单元通过其不可变的 ID 下载相同运行的工件，验证其 SHA-256，并跳过主机依赖项安装和候选编译。当仅重新运行失败的消费者作业时，可以重用成功的生产者工件。校验和门在开始更新之前打印摘要并拒绝不匹配。下载操作的 `digest-mismatch: error` 输入配置其存档验证策略；该输入行不是报告的不匹配。

The published driver version is resolved once. Main uses npm `latest`; frozen
`extended-stable/` targets use the existing release upgrade-baseline resolver and
the captured qualification baselines when supplied. This prevents a newer driver
from creating state that the frozen candidate cannot read. Database compatibility
admission remains unchanged. The driver's installed prefix is cached as an
archive keyed by that version, runner platform, and the pinned
Docker recipe. PRs only restore this exact key and mount the seed read-only;
the update runs against a private extraction. Only upstream main push,
scheduled, and manual runs prepare and save missing seeds, before any candidate
executes. A missing seed retains the ordinary published npm install path.

For candidates at or above 2026.11.5 on non-frozen lines, a separate step in
this job uses the same candidate tarball with the published 2026.11.5 npm
updater and an isolated PostgreSQL 17 service. It measures both store schema
versions before and after the update and reads the original transcript through
the candidate Gateway. This step uses foreground Gateways and updates with
`--no-restart`.

保留的主单元和释放单元通过其初始 Doctor 修复通道初始化合成状态。就绪状态保持 100 毫秒的间隔、30 秒的总体限制和每个请求一秒的限制。托管更新、记录运行、重新启动、运行构建和就绪断言未更改。

The cell reserves termination and diagnostic time within its twenty-minute budget.
Its command deadline returns a failed step with the active phase recorded,
instead of cancelling the workflow through a job-level timeout. The shared bare
Docker runner installs the selected published npm package as the driver and supplies
a disposable OS account for managed-service ownership. A private Docker volume
holds the disposable npm installation and retained runtime on one native
filesystem, avoiding OverlayFS's forced full-runtime copies. The runner removes
the volume after its container settles, including failed updates. It performs one
managed update with two synthetic agents and isolated state, requiring a
finished update, the running candidate version, HTTP 200 from `/readyz`, no
canary/identity/lease warnings, and no candidate-startup or authority-check
failure in the recorded run. This catches compatibility failures hidden by
tests that use the same source for both driver and candidate. The selected job
is required by `openclaw/ci-gate`, reserves one GitHub-hosted runner in the
existing capacity accounting, and has a twenty-minute cell budget.

该装置使用具有显式所有权的 `agents.entries`，因此发布的驱动程序在更新之前接受两个代理。退役的 OAuth sidecar 在基线设置后被播种，保留候选人的字节保留检查，而无需要求发布的 Doctor 承认退役的凭证格式。 `OPENCLAW_PUBLISHED_DRIVER_LEGACY_SQLITE=1` 还使用已发布的 2026.10.1 模式在共享状态数据库中播种保留的节点主机启动日志，而无需稍后的延迟启动身份表。更新必须保留该启动以及现有会话、记录、搜索和 SQLite 回收断言。这是持久状态升级证明；它不使用正在运行的远程节点。

`OPENCLAW_PUBLISHED_DRIVER_LINKED_ROOT=1` moves the installed driver into
`releases/<version>/` under the prefix and leaves a relative link at the package
path before the update. No shipped release produces that layout. It is what a
downgrade would leave under a proposed layout that keeps each release in its
own directory, so this mode shows what a published driver does when it meets one. The update,
readiness, version, and session assertions are unchanged, and the incognito scan
also covers the directory behind the link, where such a driver keeps its
backups. The cell records where the package path points before and after the
update, including after a failed update. Published drivers follow the link and
swap inside the directory behind it; that record is an observation, not an
assertion. Run it with `pnpm test:docker:published-driver-linked-root`. No CI
workflow selects this lane; `ci-published-driver-update.yml` runs only the
scoped-restore mode.

`OPENCLAW_PUBLISHED_DRIVER_OWNED_PREFIX=1` installs into an
`install-cli.sh`-shaped prefix (`tools/node-v<version>` beside a `tools/node`
link), which OpenClaw owns. `OPENCLAW_PUBLISHED_DRIVER_FOLLOW_UP` then runs the
candidate's own updater once more after the published driver's update:
`switch` checks adoption of the plain directory and the release switch,
and `rollback` gives the new release a Doctor that fails after activation and
checks the link points back. `launcher` replaces the prefix's `bin/openclaw`
with an absolute link, which the candidate's staged launcher does not match,
checks that the update takes the swap and records why, then runs a second
update that adopts the layout again. With the linked-root mode, `rebind`
starts from published `2026.10.9`, whose service install binds the service to a
release's real path, and checks that the candidate replaces that release in
place, its restart rebinds the service to the package path, and the next update
switches releases. `in-place` starts the same way, stops the Gateway, updates
with `--no-restart`, and checks that the replaced release serves the new version
after a service restart. The Gateway is stopped first because a running one can
restart itself into the replaced package while update Doctor stops it, which
fails any `--no-restart` package update; that race is not specific to releases. Run them with
`pnpm test:docker:published-driver-release-adoption`,
`pnpm test:docker:published-driver-release-rollback`,
`pnpm test:docker:published-driver-release-launcher`,
`pnpm test:docker:published-driver-release-rebind`, and
`pnpm test:docker:published-driver-release-in-place`. No CI workflow selects
these lanes.

After the Docker cell, the same job reuses its verified candidate tarball for the
[native systemd survivor flow](/help/testing-updates-plugins#native-systemd-update-matrix),
initially against published `2026.10.9`. Its separate fifteen-minute step requires
the installed updater to replace and verify the real user service, preserve the
shared survivor seed, and stop the owned service after proof. It adds no runner
or matrix fanout; the Docker cell keeps its existing twenty-minute budget.

贴标机会跳过 PR 编辑，而不会更改标题或基本分支。这些被忽略的编辑使用隔离的每次运行并发组，因此它们无法取消正在运行的标签或替换有用的待处理工作。打开、重新打开、同步和 title/base-edit 事件保留每个 PR 组的共享并取代旧的标签运行。问题标签和手动回填保留其现有的非取消参考组。

受影响的 `main` 推送和精确头部 `release_gate` 回退保留一个必需的 `ios-build (smoke)` 阶段及其 Xcode、Swift 和 Watch Rust 工具。当前的 Smoke 始终运行 Swift lint，并使用 `build-for-testing` 编译应用程序和测试包一次。保留的 `scripts/lib/ci-ios-smoke-plan.mjs` 所有者描述来自其源所有者的现有 voice/media/typography 和 Access/chat 生命周期模拟器组。两个组织都拥有应用程序的真实托管启动和链接的运行时源；语音组还审核 Watch 和 ActivityWidget 排版。他们选择的测试文件和装置选择各自的组。 Build/test 配置和不可用路径元数据保留这两个组。

当两个模拟器组均未选择时，smoke 将使用通用模拟器构建目标并跳过模拟器选择、启动和 SimSlim 准备。选定的组针对相同的构建产品保留单独的 `test-without-building` 调用。预检和 iOS 工作总结记录了每个小组的选择和理由。存储库变量 `OPENCLAW_CI_IOS_SIMULATOR_FULL=true`（或 `1`）保留所选历史 PR 作业的两个组；它无法在普通 PR 上重新启用 iOS。主要、计划、手动、发布门和兼容性规划保留完整的组选择。现有历史执行合约保持不变。

Smoke 仍然省略了 Rust 测试和更广泛的 app/notification 生命周期和 Watch 模拟器套件。失败、取消或意外跳过的烟雾仍然失败 `openclaw/ci-gate`。

ESP-specific tests do not run in mobile CI, including full manual/release validation and screenshot capture. The iOS app still builds its ESP feature, and its standalone ESP tests remain available for local execution. ESP-only test and vendored-library changes do not select simulator test groups.

Hourly main-tier CI retains `ios-build (tests)`, including Rust, voice cleanup, native Access, and every focused app/notification lifecycle test, including its Watch messaging and activation coverage. Gateway validation does not add managed attachment UI/export proof, Watch operation simulator suites, or Watch delivery UI proof; hourly runs also exclude screenshot capture. Main-tier and smoke builds use the selected simulator's native architecture without compiler indexing; voice and lifecycle tests retain logs and xcresult bundles without Xcode's verbose diagnostic collection. Only a canceled selected scheduled `ios-build` on upstream `main` can pass the aggregate with a coalescing notice; this delegates proof to a later job rather than validating the canceled revision. Other failures, unexpected skips, and cancellations remain failures. See [scheduled iOS aggregation](/ci/scheduled-workflows#hourly-main-ci).

Screenshot-input changes on pull requests, admitted pushes, and their exact-head `release_gate` fallbacks select `ios-screenshot-capture` and `ios-screenshot-evidence` through `shouldRunIosScreenshots`: iOS UI/resources/UI tests and Fastlane configuration, linked Swift sources, and capture/build tooling. Native unit-test-only Swift edits do not select screenshots.

Full-tier manual CI and Full Release Validation qualify the Gateway, not candidate-source mobile apps. They omit iOS/Android build, simulator, screenshot, and release-E2E jobs regardless of dispatch identity or release train. Ordinary PR, main-push, scheduled, and explicit main-tier app CI retain their existing scoped build/unit/lint coverage. Exact-head PR fallback dispatches also retain that ordinary coverage. Mobile release qualification belongs to the dedicated ios-store-release.yml and android-store-release.yml workflows and their release-E2E children, which remain independently dispatchable.

For selected ordinary app screenshot inputs, ios-screenshot-capture builds the Debug simulator products once, independently of ios-build, then captures iPhone, iPad, and Watch serially. A hosted reducer verifies the exact evidence union and provenance before publishing the screenshot artifact. Provenance binds all three families to one capture invocation with the reducer's run ID, target SHA, workflow SHA, and pinned tooling. A reducer-only rerun can reuse a successful capture from an earlier attempt of the same run; mixed-family attempts and future-attempt evidence are invalid. The reducer starts only after the capture job succeeds. The final gate requires both capture and reducer. All iOS build phases use Xcode 27 on GitHub-hosted xcode-27; screenshot capture uses xcode-27-xlarge on the same preview macOS 27 image. A pure iOS app change does not select macOS jobs by itself.

The combined capture job captures Watch from the Watch app compiled by its single screenshot build, after all four iPhone captures and all four iPad captures pass. It does not rebuild Watch or transfer simulator products between jobs. The standalone `watch_screenshot` lane still prepares and builds a fresh Watch app. A missing or invalid product fails capture without a rebuild fallback; completed iOS screenshots and result bundles remain available in the failure artifact.

The combined macOS Periphery workflow owns automatic iOS and macOS dead-code checks, selecting each app and shared scan from its own scope on non-draft pull requests. App scans enforce zero findings; shared findings require the exact-USR intersection of both platform consumers. Manual iOS and shared OpenClawKit workflows call the same canonical workflow with their respective scan policies.

共享的 PR 评论者读取每个制作人的固定运行标题，以区分报告接纳、显式 `converted_to_draft` 清理、被动草稿事件和手动运行。报告需要在同一存储库和头中实时打开 PR，且草稿状态处于关闭状态；草稿清理需要打开草稿状态。被动运行无法发布或取代报告。较新的合格运行和尝试将取代较旧的结果，包括在待处理期间。成功检测到无扫描范围的报告承认运行可以清除现有注释；草稿清理命名草稿状态而不是声明范围损失。评论者在编写之前立即重新检查 PR 状态、存储库、头和草稿状态，但单独的 REST 调用不是原子的。

没有识别的准入元数据的运行将被记录为无操作：它们既不发布也不取代。推出后，需要一个新的拉取请求源事件来产生合格的运行；重新运行旧的未标记的运行不会恢复其原始的准入意图。

The iOS, macOS, and both shared OpenClawKit Periphery scans use Xcode 27 on GitHub-hosted `xcode-27`. Each selected platform builds one compiler index for its app and shared-kit scans, preserving their separate scan policies, reports, and enforcement. Periphery remains pinned to 3.8.0, with native compatibility required across all four consumers when its toolchain changes.

- **Max-lines 基线维护** 在拉取请求上使用现有所需的 `checks-fast-baseline-ratchets` 防护。选择该防护后，仅更改 `config/max-lines-baseline.txt` 不会添加不相关的工具测试；混合更改保留其自己的测试和边界检查。守卫仍然根据其准备好的基础验证经过精确测试的合并树，并拒绝基线扩展或过时的条目。对棘轮实施、CI 路由或其他配置文件的更改保留其现有的测试选择。
- **SQLite 工作棘轮** 计算完整的当前和历史呼叫库存。凭证编写者的权限根据当前来源进行验证，包括分阶段检查；历史比较提供计数，而无需计算丢弃的凭证诊断。精确的文字命令值来自 AST，而别名和表达式保留语义解析。每个分析都重用不可变的编译器别名，在绑定准备后通过受保护的声明标识选择命名空间候选者，并避免空编译器查询。接收器位置使用每个源编译器批次。 PR、每小时、发布覆盖范围和跑步路线保持不变。
- **CI 工作流程编辑** 验证 PR 上的 Node CI 图形和工作流程 linting。 Windows 证明与上面列出的其他平台作业一起推迟。工作流程编辑不会强制 Android 自行构建；这些内容仍受平台源代码更改的影响。
- **除了 Node 更改之外的本机输入** 保留其事件层承认的平台检查以及拥有、直接导入或显式监视这些输入的 Node 测试。仅本机输入不需要完整的 Node 库存。独立静态编译器和边界检查保留其现有选择。
- **紧凑规划器策略更改** 选择这些文件拥有的规划器、库存、路由和策略测试，以及受影响的导入消费者、受保护的回归和固定烟雾集。他们不会选择完整的紧凑核心或每个扩展。每小时主要和完整发布验证仍然通过其现有所有者行使完整库存。
- **Control UI 源选择** 在面积变化时保留完整的普通 UI 单元族。该区域包括`scripts/lib/ci-test-runtime.mts`，其拥有Bun UI环境和UI运行时选择：主要在Node上运行UI，因此其PR选择现有的3个UI单元分片在Bun上作为唯一的自动Bun UI证明。 PR 上的 Control UI E2E 使用现有的 PR-exempt 所有者策略：固定的烟雾队列加上源所有者、导入的依赖项、harness输入或测试文件发生更改的测试。未映射的测试每小时运行一次，并在发布验证中运行；当 PR 自己的文件或导入的依赖项发生更改时，PR 仍然会选择它们。只有核心 E2E harness、UI 捆绑包配置、显式全局应用程序 shell 所有者或不可用的更改路径信息才会选择完整的 Control UI E2E 库存。共享组件、样式和功能模块遵循明确的 route/component 所有者并直接运行时导入；测试和夹具导入保留传递选择。共享 shell/store 循环不会使叶子更改选择每条路由。每小时和发布验证拥有完整的传递组合。所有者选择每 30 个文件共享一个浏览器行，受现有行上限限制；完整验证和终止开关保留其现有的行计数。预检作业摘要列出了每个选定的文件及其原因。将存储库变量 `OPENCLAW_CI_UI_E2E_FULL` 设置为 `true` 或 `1` 以恢复 PR 上已接纳的 Control UI E2E 作业的完全覆盖。每小时主要和 manual/release 验证选择完整的 Control UI E2E 库存，包括以前仅限于发布验证的映射成分。普通 PR 上的真实网关证明会被推迟。浏览器扩展系列保留其独立所有者，因此浏览器扩展更改不需要选择 Control UI 作业。 Node 排除委派给选定 UI 作业的文件。
- **Documentation beside code** keeps all `docs/` content, including navigation JSON, generated metadata, and assets, plus README files, `AGENTS.md`, and skill Markdown from widening the code's Node plan. Packaged workspace templates and test fixtures retain their runtime owners: a diff touching only `docs/reference/templates/` is not docs-only, keeps the docs checks, and selects the Node lane so the owner tests of the seeded workspace files run. Other docs-only routing still selects no Node rows; unrelated runtime Markdown outside `docs/` retains its owner.
- **PR 依赖项和帮助程序选择** 结合了有界所有者区域、通过工作区和公共 SDK 别名传递测试 import/re-export 可访问性、显式策略监视和受保护的回归。受保护的测试还遵循跨所有者区域的运行时导入。运行时工作线程描述符（`currentModuleUrl: import.meta.url`，文字为 `sourceWorkerName`）也是运行时边缘：内联描述符将其声明模块连接到生成的固定装置，而导出描述符仅连接读取该描述符的测试代码（整个组读取连接整个组）。编译描述符而不执行它们的构建清单不会获得固定边缘。仅一跳接近就会错过观察到的捕获物。不相关的全局输入不会请求完整的运行时存储库；所有者和受保护测试策略提供保留的覆盖范围。
- **PR 扩展 lint** 报告直接更改的插件目录、用于共享源更改的 Telegram/Codex/Slack 烟雾队列以及更改的公共 SDK 条目（包括测试导入）的直接使用者。它与边界检查器共享包选择策略；传递和环境类型扇出每小时运行一次主验证和发布验证。规划者在摘要中记录所选的延期和原因；没有选择扩展意味着没有扩展 lint 工作。选定的条带保留现有的完整声明准备、本机类型化 lint 程序和诊断。 Lint/type 政策变化，直接改变松散延伸来源，不可用的公开目录保留全覆盖。现有`OPENCLAW_CI_EXTENSION_LINT_FULL=true|1`交换机恢复PR全覆盖； unset 保留激进的默认值。历史目标保留其完整覆盖范围，非扩展检查保留其现有所有者。
- **Changed 运行时导出** 还选择模拟已更改模块的测试，包括共享模拟工厂的使用者。现有的无依赖性源扫描器使用 Node 的本机语法剥离来将更改的模块的运行时导出名称与预检的获取的基础树进行比较，并通过导入图所有者解析相对、TypeScript-path 和工作区包说明符。这些模拟消费者绕过了普通进口商的深度和枢纽限制。从已模拟的模块中新导入的名称还保留使用更改的调用者并安装该模拟的测试，涵盖开始使用现有导出的调用者。仅实现的编辑保持正常选择；缺少历史记录或不熟悉的导出语法会保守地保留模拟消费者。每小时库存和释放库存没有变化。当前源读取错误未通过预检。没有模块模拟边缘的手写对象赝品仍然依赖于其普通的 owner/import 覆盖范围。
- **E删除的TypeScript模块**保留其所有者测试、受影响的运行时测试使用者和声明的源监视。仅类型更改仍然通过单独的静态检查所有者选择每个使用编译器图。不明确的编译器所有权、ambient/declaration 文件和缺失的历史记录保留了完整的静态检查，而无需扩大运行时测试。
- **文件系统源扫描器** 与普通进口商一起保留其声明的监视输入。策略监视补充了每个更改源的测试，并且永远不会提供丢失的普通所有者。
- **Global 和中心 Node 输入** 选择其有界所有者测试、传递导入消费者和受保护的回归以及固定的 PR 烟雾集。共享测试 bootstrap/configuration、根编译器分辨率、workspace/install 设置、补丁、依赖项中心和打包策略不再请求完整的运行时计划。当所有权不明确时，静态检查保留完全后备。缺少更改的路径或不可用的有界选择器会导致预检失败，而不是接受每个运行时系列。全局包、锁定文件、编译器和共享 Vitest 输入不会仅仅因为 Node 所有权范围广泛而选择每个 platform/browser 系列；相关的受保护测试仍处于选中状态。 UI 和向导语言环境目录和翻译元数据保留其专用本地化和编译器检查，无需 PR Node 或浏览器行；本地化生成器和运行时模块保留测试。
- **生成的Control UI启动元数据**通过共享测试目标映射选择其分块和Vite测试。现有的 UI 性能通道仍然构建并检查生成的块；仅元数据不需要不相关的核心套件。
- **预检诊断** 记录 `Node test plan changed-set` 以及选定的行数和任何有限的所有者选择原因。缺失或无界的 PR 计划无法通过预检；它们永远不会成为完整的紧凑矩阵。记录的更改路径清单提供重播输入。每小时主要和普通 manual/release 验证通过其现有所有者保留完整的库存。
- **Selected tooling estimates** use measured file costs on Blacksmith and hybrid plans when every selected file has a measurement, with a 25-second minimum per process. Missing measurements retain the parent estimate. This changes packing estimates, not test selection or process isolation.
- **PR check families** select static checks and guards from their own changed-path owners, independently of whether Node test targeting finds a precise plan. Lint and formatting reuse the local changed-check owner; lint configuration changes retain full lint. Numeric test-budget records retain validation and formatting without widening the lint selection of their companion source files. Semantic lint runs changed files and their transitive import consumers, including type-only imports and workspace/path aliases, through the existing shard owner. Each row receives only its assigned file list; workers do not rediscover the graph. Affected root tests retain their central compiler-config admission. Deleted, ambient, unsupported, and oversized selections retain full lint. Hourly main and Full Release Validation continue running full repository lint. Hosted profiles keep selected files in their existing stripes, while scripts, root tests, formatting, and localization checks retain their central owner. Preflight remains dependency-free and owns admission, static-check selection, and the original row/resource templates. For admitted narrow PRs, the hosted `check-plan` job installs through the existing Node setup owner, then materializes selected-file lint and compiler facts. It validates compiler ownership and selects every graph that consumes a changed file, including erased type imports into UI, plugins, scripts, and tests. Its consumers require a successful plan; failure cannot silently select a full fallback, and `openclaw/ci-gate` requires the planner itself. Existing production, test, and stripe jobs retain their runner placement and compiler concurrency; only rows with selected graphs run. GitHub and hybrid keep changed core-test consumers in their assigned stripes; the central row owns the selected extensions, scripts, and root-test graphs. Markdown and UI styles do not widen a mixed TypeScript change, including when it also carries numeric test-budget allocations. Those allocations retain full guard families while compiler and lint owners select their consumers. Deleted, ambient, configuration, and unclassified inputs retain all compiler graphs. Shared fixtures and scanner policy inputs retain conservative check families. Conflict-marker and wall-clock deprecation guards run after Node setup in the required planner job. Other guards retain their generated native inputs. SDK subpath exports, extension import boundaries, declaration compile/canary proof, protocol generation, and schema drift remain blocking. When TypeScript files change, including type declarations, TSX, MTS, and CTS, the required `check-guards-architecture` row runs `check:import-cycles` and `check:madge-import-cycles` alongside the remaining `check-guards` checks. The check-family owner selects Madge from preflight’s changed paths; ambiguous/full scope and older owners retain it conservatively. Both same-repository and fork PRs use the two parallel guard rows with unchanged runner classes and no compiler-plan wait. Scoped non-TypeScript changes retain the original guard row without adding Madge or a second checkout. The same check-family owner selects `lint:kysely` for TypeScript under `src/`, `extensions/`, or `packages/`, with conservative full/unknown-scope fallback; UI-only changes do not add it. Knip and the remaining runtime topology checks (deprecated APIs, wrapper shadowing, JSDoc, generated Kysely types, and database-first guards) retain hourly main and full release validation instead of ordinary PRs. Plugin and channel runtime contract tests use the exact changed-owner Node plan, including their watched SDK documentation and packaged skills. Narrow code changes run coercion checks once in the guard job. Main, ordinary manual CI, and historical targets skip this additional planner and retain their full check families. Static full fallback never widens runtime families. Bundled config metadata follows the shared schema owner map. The bundled/protocol row always verifies protocol generation; its full bundled runtime suite runs only on hourly main and ordinary manual/release validation. Specialized Bun launcher proof opts in for its direct launcher and module-generation owners. Startup, plugin, and channel tests retain their assigned configs within the changed-owner plan.
- PRs**上的** 浏览器集成使用上面模拟的 Control UI 文件选择，并在现有所有者更改时保留浏览器扩展系列。即使直接更改或选择作为导入使用者，Real-Gateway 文件也会被排除；他们无法通过changed-Node后备返回。除非受保护或受影响的测试选择精确的子集，否则不相关的族将被忽略。指定的仅发布真实网关组合保留其现有的选择加入策略。现有的排数上限、工人限制、serial/parallel 所有权和跑步者路线保持不变；小 Control UI 选择忽略空行。删除空的真实网关阶段组；仅限桌面的运营商保留其所需的桌面证明，而无需调用没有文件的测试阶段。每小时主验证和完整发布验证保留完整的 Control UI E2E 集；没有选择器的历史手动目标保留其现有的完整目标拥有的路径。
- **Extension package boundary selection** uses the PR's own merge-base diff, independently of restored receipt age. The job reuses the extension-lint planner’s bounded base-fetch action. A depth-one PR merge is compared with its verified raw first-parent tree, without requiring a complete ancestry walk. It checks directly touched plugin packages. Core/SDK declaration and shared compiler/dependency changes add a fixed smoke set: Telegram, Codex and Slack, chosen to cover 119 distinct directly consumed public SDK entries. Changes to a public SDK entry file also select packages that directly import that entry, including type-only imports. Transitive declaration consumers and main-only drift are intentionally left to the complete hourly main and manual/release checks. Selected packages retain full compiler diagnostics and normal receipt validation. Declaration preparation follows their packaged entry points with the native compiler, emitting only consumed SDK roots and required plugin declaration producers, including transitive inputs and ambient declarations. Selected public declaration producers emit their complete configs and required dependencies, even without selected consumers. Hourly and manual/release checks still prepare the complete declaration set. The negative boundary canary always runs. The job summary lists selected and skipped packages with reasons. Unset repository variable `OPENCLAW_CI_EXTENSION_BOUNDARY_FULL` enables this aggressive policy; `true`, `1` or `full` restores complete PR checks. An unavailable comparison or import inventory also retains full scope.
- **Shared SDK declarations** keep the existing boundary check as a standalone producer on supported hybrid PRs targeting the upstream repository that already select both the boundary row and the check planner. The job count and check name stay unchanged. That producer validates a full native SDK and publishes its declaration tree and checked receipt; extension lint waits for that artifact and validates it through the usual preparation owner. Other additional checks and test-type jobs retain their existing dependencies. A content-keyed main cache supplies the same SDK to other consumers, with receipt validation on every restore. Compiler directory lookups use sorted file and directory membership, so relocation can retain a valid receipt when filesystem enumeration order changes. Scheduled, manual, release, frozen, and unsupported targets retain their complete existing checks. GitHub-profile lint keeps the sixth extension stripe with an already selected SDK-consuming core lint job when available, avoiding a second declaration preparation without adding a job. If no such consumer is selected, central lint retains the stripe.
- **扩展选择** 使用来自更改的插件所有者、传递测试导入器、受保护的回归和显式策略监视的精确测试。全局依赖、共享运行时、SDK 和规划器输入不会附加整个插件后备。现有的插件预发布工作流程每小时拥有完整的扩展运行时清单，并且处于完整发布验证中；正常 CI 不会附加第二部分库存。
- **PR builds** 为依赖于 dist 的行、受影响的 build/package 所有者测试或单独选择的构建过程证明选择 `build-artifacts`。管道所有权来自用于构建、声明、package-tarball 和 dist-artifact 测试的现有更改目标映射；通用运行时更改不会请求完整的工件作业。源边界守卫和受影响的通道测试保留其 Node 所有者。工件构建不会同时选择不相关的 dist 边界、通道族或每个进程验证器。
- 当包装器、其库或 `scripts/pr-lib/wrapper-components.txt` 中的文件发生更改时，**PR 包装器提取** 选择 `pr-worktree-provision.test.ts`。这个清单派生的策略监视补充了普通的源测试，因为文件系统复制对于导入图是不可见的。仅清单更改也会运行配置，包括其重复清单和急切的运行时导入关闭检查。
- **选择器集成证明**在其分配的配置中保留完整的真实结账所有者场景。直接编辑通过相同的所有者机制选择它们。有界合成案例可以保护选择和预算行为，而无需扩展每个断言的整体检查。
- **工具测试更改`test/scripts/**/*.test.ts`下的**也选择`test-projects.test.ts`，其工作流程路由期望取决于测试库存。更改后的测试保留了自己的覆盖范围，新添加的工作流防护在合并之前检查路由期望。
- **Messaging test-root changes** under `src/auto-reply/`, `src/infra/outbound/`, and `src/media/`, plus core-test tsconfig inputs, select `tsgo-core-test-shards.test.ts`. This filesystem-inventory guard verifies exactly-once ownership; shard size against the advisory 720-root limit is reported as a warning only and never blocks CI. It supplements the changed tests' ordinary owners; other test-root paths retain their existing selection.
- **Codex应用程序服务器测试更改`extensions/codex/src/app-server/**/*.test.ts`下的**还选择`test/vitest-projects-config.test.ts`，它验证完整且唯一的全套测试所有权。更改后的测试保留了现有的扩展套件覆盖范围。
- **Git-owner changes** to its action, base-commit policy, projection generator, lifecycle tests and support, or named owner-adopting workflows such as Workflow Sanity, QA Profile Evidence, Mantis ref validation/installers/worktrees, Docs Sync Publish Repo, OpenClaw Performance, the Linux/macOS/npm-placeholder release admission jobs, and plugin ClawHub/npm publication select the existing `macos-node` and Windows lanes when the event tier admits them. Ordinary PRs defer both lanes. Selected jobs run native checkout ownership proof without selecting Swift, iOS, or Android jobs; Mac app and shared-native changes retain their tier-admitted Mac lanes.
- **macOS Swift runner budgets** normally allow 30 minutes per worker on GitHub-hosted `xcode-27` with Xcode 27, including automatic first attempts. Ordinary PRs defer these jobs, even for Mac source changes. Hourly main, selected opt-in main pushes, and exact-head PR `release_gate` dispatches retain `tests` for Swift lint, schema checks, and app coverage build/tests, alongside `packages` for the Talk opt-out build, shared package suite, and standalone Swabble suite, plus the `mlx` native proof for current targets. Ordinary full-scope, full-tier manual validation adds the independent `release` app build, moves lint/schema ownership to that phase, retains health renders in `tests`, and gives the `tests` worker 75 minutes on current non-compatibility targets. The app-test job waits for its Linux runtime artifact; the separate package job starts after preflight and allows at most two concurrent matrix workers. Every selected phase must pass the existing CI gate; a failed phase does not cancel sibling phases. The preview macOS 27 image changes neither coverage nor the Swift 6.3 source-language minimum; complete native proof is required on the new toolchain.
- **macOS fixture support** changes select the existing Mac Node gate when the event tier admits it, independently of Swift/app changes. Ordinary PRs defer this job too; hourly main and applicable dispatches retain Darwin proof for the shared managed-command and concurrency owner.
- **macOS Swift 构建缓存** 保留 `apps/macos/.build` 内源输入的原始纳秒时间戳和内容哈希。恢复助手仅重放当前输入清单中具有匹配权限的字节相同的常规文件的时间戳；更改、丢失、链接或无效条目会保留其结帐元数据，并通常通过 SwiftPM 使其失效。 v6 存档密钥包括阶段、帮助程序、工具链、包图和源标识，并具有同阶段、同图前缀重用。每个阶段都从冷种子开始，而不是恢复以前的组合构建存档，然后在其自己的可信保存之前立即记录元数据。两个阶段都可能恢复共享的SwiftPM依赖缓存；其唯一符合资格的编写器是常规 CI 中的 `tests` 或完全验证中的 `release`。候选缓存信任不变：缓存关闭验证对每个选定的阶段进行冷编译。历史目标保留其目标拥有的构建命令。
- **Workflow Sanity** 在所有工作流 YAML 文件、复合动作插值防护和冲突标记防护上运行 `actionlint`、`zizmor`。 Actionlint 配置保留于此所有者，不会扩大 Node 测试选择。 PR-scoped `security-fast` 作业还在已更改的工作流文件上运行 `zizmor`，因此工作流安全结果会在主 CI 图中尽早失败。
- **关于选择加入的文档`main`推动**由独立检查`Docs`工作流程相同ClawHub使用的文档镜像CI，因此混合代码+文档推送也不会排队CI `check-docs`碎片。拉取请求和手册CI仍在运行`check-docs`从CI当文档更改时。
- **TUI PTY** 在主普通 manual/release CI 上的 `build-artifacts` 中运行两个内置 CLI 工件金丝雀，并且 PR 选择其现有测试所有者：本地模型往返和真实网关连接。完整的套件在 `test/vitest/vitest.tui-pty.config.ts` 中定义。窄拉请求计划省略了指定的 PTY 流程证明，并在同一配置下将纯源harness断言测试作为精确目标运行，而不需要 dist。 Manual/release完整计划保留`core-runtime-tui-pty`描述符； PR 没有广泛的后备方案。 CI 仅通过内置工件选择标志消耗该描述符，因此全套套件没有执行矩阵行；手册和版本 CI 也仅运行金丝雀。上游 `main` 推送压缩忽略完整描述符，同时保留金丝雀。
- **SQLite 会话生命周期** 在 PR、精确头 PR 后备和 main 上为其现有 storage/session 所有者范围运行；普通manual/release CI 保留它。仅当差异触及其直接 storage/session 所有者或嵌入式运行器中的可访问会话路径时，所有者选择才涵盖内置 CLI 迁移、重新启动、压缩、清理和会话 RPC 证明。在隔离启动内存测量之后，`build-artifacts` 验证器 Wave 针对该作业中已内置的运行时运行它。它与 Blacksmith 上的独立读者重叠，并在托管跑步者上保持连续性；当目标包含证据时，普通手册和发布调度总是选择它。
- **CI 路由和插件合约助手编辑** 使用与其他 PR 相同的变更所有者 Node 计划和静态正确性门。历史仅限快速范围提示无法绕过该计划或选择整个合约系列。每小时主要和普通 manual/release 验证保留其完整的路由和合约库存。
- **Release tooling fast lane** applies when an upstream pull request carries the `release-fast-lane` label and every changed path is release tooling (`.github/workflows/**`, `scripts/**`, `test/scripts/**`, `.agents/skills/release-*/**`, `docs/reference/RELEASING.md`) or independently checked documentation. The manifest keeps `security-fast`, `check-shard`, `check-docs`, and the changed Node rows, relaxes the compact packing-policy proof to those rows, and skips every other lane; the preflight step summary lists the admitted and skipped lanes under `Release fast lane`. The existing `security-fast` job still checks the test-line budget against the checked-out merge’s first parent, without installing dependencies or starting the full baseline bundle. A declined label (out-of-scope path, global Node input, fork, push, dispatch, docs-only) warns and keeps ordinary selection. Hourly full main CI still covers the merged result.
- **QA 烟雾在 PR 和 `main`** 上运行，当差异接触 qa-lab harness时，`qa/` 场景数据，matrix/telegram 通道烟雾剖面驱动器，Docker 包装脚本，或者门的编排。通用运行时、UI、工作区包和依赖项更改本身不会选择烟雾。精确头部 PR 后备使用相同的所有者地图。普通手册CI和Full Release Validation保留完整的烟雾剖面；当目标支持烟雾harness时，缺少更改的路径或没有选择器的旧规划器保留覆盖范围。
- **Docker seed** uses `resolveDockerSeedLanes` to select exactly `published-upgrade-survivor` on every admitted upstream main run, hourly by default and independently of changed paths. It runs `legacy-operator-state` with `auto-auth` against an exact published predecessor. Frozen targets declaring that scenario in their inert catalog retain the same composition; historical targets without that declaration keep the `base` fallback, and invalid catalogs fail. Pull requests and exact-head `release_gate` fallbacks defer the complete survivor to hourly main and Full Release Validation. They retain selected Node and static correctness gates, plus the other Docker lanes through `resolveChangedDockerSeedLanes` and its owner map. No survivor case or assertion is removed. Main and selected PR Docker lanes prepare the complete runtime, workspace package declarations, and public SDK types with `pnpm build:ci-artifacts`, then use the shared package helper with `--skip-build` and its tarball integrity check. Full declaration generation remains in the hourly protected cache warmer and ordinary manual/release package builds. Ordinary manual CI, including Full Release Validation's `normal_ci` child and its `npm-beta`/`npm-stable` scopes, retains full package generation and all six Docker lanes. Targets must declare the Docker seed capability; older targets without the tier selector retain the main/release survivor fallback. Docs-only main pushes remain excluded at the workflow trigger. Expanded release history stays in Package Acceptance and the weekly Update Migration workflow.
- **Control UI性能**使用专用`run_control_ui_performance`输出。生产 UI 文件、插件浏览器条目和 UI build/performance 策略选择它。当来自 UI 源或性能脚本的运行时导入路径到达其他模块时，其他模块会选择它；工作区别名使用共享导入图所有者。仅类型边缘仍被静态检查覆盖。不相关的输入保留每小时主要和普通 manual/release 验证。仅测试文件仍由其更改的测试所有者保留。历史目标保留其现有的性能脚本可用性合同。
- **Windows Node 检查** 使用现有的Windows- 敏感的process/path/filesystem/service 和test/planner 所有者地图。选定的 Windows 所有者保留完整的包脚本拥有的 Windows 库存和所有五个现有测量行，保留其跑步者放置、包装和估计。狭窄的 Node 目标选择永远不会限制该平台系列。即使 Windows 所有者发生变化，普通 PR 也会忽略 Windows 证明；精确头部调度后备保留所有者地图。每小时主要和普通manual/release验证保留完整的库存。

所有者选择的主证明门可以使所选路径之外的回归不被检测到，直到进行手动或发布验证。 PR unit/boundary 检查不能替代其过程证明。推送门将触发事件的 `before` 提交与其头部进行比较，涵盖该推送中的每个提交。它们不会累积早期推送的更改，这些推送的待处理运行已合并（取消）。如果合并或以其他方式取消的主运行从未执行选定的所有者路径证明，则该证明可以保持不执行，直到稍后的运行选择它。每小时主线 CI 覆盖其保留车道；仅发布组合需要适用的完整手动或发布验证，除非直接编辑选择它们。已发布的升级幸存者是在每个承认的上游主运行中选择的，因此它不依赖于后来的所有者路径匹配。普通手册 CI 和完整版本验证也独立于更改的路径来选择它，具体取决于目标的 Docker 种子功能。

## <a id="process-proof-tier"></a> 过程验证层

拉取请求和精确头部 `release_gate` 后备承认剩余的 Docker 种子通道、QA 烟雾，以及通过其现有所有者地图和选定的测试目标进行内置流程验证。完整的已发布升级幸存者每小时运行一次并进行完整的发布验证。不相关的 PR 会推迟其他工作。 Native-host、built Doctor、Discord Attachment、Gateway watch、SQLite Lifecycle、TUI Canaries各有一个独立的选择标志；选择一个永远不会选择每一个过程证明。选定的构建证明重用单个工件构建。主、普通手册CI保留其既定的全防行为；完整发布验证会调度该普通手动子项。

命名的 `CI_PROOF_TEST_FILES` 位于普通 Node 行之外，因此它们的专用 artifact/workflow 所有者执行它们。先前存在的完整 FRV 和安装程序流程之旅仍为 manual/release-only；此更改不会将这些旅行移至 PR。他们更快的 source/continuation 防护装置保留了易主保护。

安装 Smoke 早于此选择更改，作为每晚和 manual/release 工作流程。其现有的 03：17 计划和完整发布验证子项保持不变；未添加新的 PR 触发器。安装者拥有的 Node 测试仍然通过更改源和直接测试所有者选择加入。这是每小时主要覆盖范围的现有计时例外，而不是新的每小时安装证明。

`test/scripts/ci-workflow-planning.test.ts` 检查 PR、主推、普通手动和 PR- 后备事件的证明层选择。 `test/scripts/ci-workflow-guards.test.ts` 中的 Docker 调度程序防护断言选定的 `docker_seed_lanes` 库存通过 `OPENCLAW_DOCKER_ALL_LANES` 到达 `pnpm test:docker:all`，并且其释放子防护验证 `normal_ci` 针对确切目标调度 `ci.yml`。 `test/scripts/ci-workflow-evidence.test.ts` 拥有 QA 协议、证据读取器和成熟度切换检查。快速 CI- 路由和缓存预热包括所有三个文件（当其所有者选择它们时）； YAML 动作固定支票保留其原始防护所有者。 Node 规划器测试分别断言每小时主要和完整版本验证保留移动的 PR-exempt 文件，而现有的命名进程证明排除仍然在普通 PR 执行之外。
