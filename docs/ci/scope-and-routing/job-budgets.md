---
summary: "UI 分片、并发和作业预算、lint 内存策略、Android 行和粘滞磁盘键"
read_when:
  - "您正在更改作业计数、并发上限或矩阵预算"
  - "您正在处理 Android CI 行或粘滞盘键"
title: "工作预算和平台通道"
sidebarTitle: "工作预算"
---

分片计数、并发和矩阵预算、lint 内存策略、Android 行和缓存键边界。 [CI 范围和路由](/ci/scope-and-routing) 索引的一部分。

The standalone UI suite runs three native Vitest shards through the same group
executor and cache leaf as its bounded four-file seed in the trusted warmer.
Each row retains the root Node worker limit of three; Chromium uses its project
default. The shards preserve the complete four-project inventory and each
project's isolation and cleanup policy. Exact-target dispatches using the current
shard runner retain all three shards, including Full Release Validation's complete
Node and Bun passes. Default Node compatibility targets use three native partitions
only when their own CI workflow already advertises UI sharding. They retain the
historical package command, 30-second test timeout, file isolation, and project
worker defaults; the current group runner is not substituted. Unknown targets
and explicit runtime overrides keep their singleton, unsharded envelope.
The window.open lint runs once
in row one. Each row retains its 20-minute deadline and the matrix admits at most
three rows concurrently.
The extra two jobs add two Blacksmith registrations per selected automatic run
on Blacksmith routes, and none on hosted routes. Exact-target dispatches add two
hosted rows without changing automatic-run budgets. They do not guarantee an
eight-minute workflow: preflight, setup, queue time and other jobs still apply.
Its native reporter records runtime CPU and memory facts, configured project
workers, module diagnostics, and observed queue/end events. Browser pool logs
record actual Chromium sessions. Project counts at run start describe discovery
before sharding; completed module identities and final counts prove coverage.
Event intervals are not scheduler-admission times; repeated environment/prepare
durations must not be summed into wall time.
These receipts do not establish transform-cache hits.

Ordinary Control UI E2E uses six browser shards with four workers each, retaining
the previous aggregate ceiling of 24 workers across eight three-worker shards.
This shares checkout, installation, fixture builds, and browser startup across
more tests. Private source-server projects and runtime-budget cases remain
serial within each shard. Full manual inventories retain twelve two-worker
shards, and the browser-extension row remains separate. The extension command
inherits the same managed Chromium path as setup, so it uses the restored browser
instead of downloading another copy under its artifact directory.
The Control UI E2E test step has a 20-minute deadline inside its 25-minute job
budget, leaving time to upload the current file and case locations when a test
hangs. Progress artifacts omit test titles and values.

The protected cache warmer collects Gateway methods in sequential batches of
at most 32 files. This releases the non-isolated Bun module graph between
collections while warming the complete canonical inventory in the same cache
slot. Ordinary test shards, worker limits, and coverage are unchanged.
The Bun UI runtime policy requests ordinary JavaScriptCore collection after
256 MiB of allocation per collection cycle. This is an earlier collection
trigger, not a limit on the live heap. It applies to the existing UI process
tree and cache warmer; Node execution, test coverage, shard count, and worker
limits retain their existing policy. UI fixtures must provide the application
context required by mounted Solid components: repeated missing-context errors
expose reactive graphs to Vitest's error serializer and can cause large transient
allocations even when post-collection snapshots show no retained UI leak.
Tooling stripes install Go only when their selected files include the docs
translation test; historical whole-config plans retain their existing setup.
The workflow pins the runner's Go version so frozen targets cannot select a
different compiler. Updates keep this pin aligned with the current translation
module's preferred toolchain and both Testbox bootstrap workflows.

Shell-heavy macOS 签名和提升案例每个文件最多允许三个案例，上限为 Node 的可用并行度。独立的结帐固定台保留其两种情况的限制。每个案例都有自己的命令和临时根；在删除这些输入之前，清理会加入其进程树和回调工作。外部套房和剩余的结帐合同案例保持顺序。

Once admitted, upstream Linux CI permits up to 96 concurrent Node test jobs.
The manifest separately enforces total-job budgets: 70 Node rows for upstream
pushes and 130 for upstream PRs, including precise and plugin plans. GitHub
also caps one job's combined outputs at 1 MiB measured in UTF-16, so preflight
has 524,288 characters for every matrix together. Node rows list each
striped test file explicitly. The manifest projects the fields consumed by
the shard runner, then uses gzip+base64 (`groups_gzip_base64`) when the target
contains the codec. Flat configuration rows, including manual CI and exact-head
PR release gates, use one packed group while retaining their original jobs and
test selections. Targets without that capability retain their original flat
fields or projected legacy `groups` JSON. Workflow tests keep the complete
generated output under half of the cap. Large Node matrices share compressed
group pools across rows instead of repeating independently compressed file
lists. Each pool is at most 60,000 base64 characters, below Linux's per-string
environment limit. Before execution, the workflow extracts the selected row
and restores the same standalone descriptor consumed by the shard runner and
timing collectors. Legacy targets without the codec retain their existing
transport. Job placement, test selection, timing identities and resource
settings are unchanged. The output cap protects
[GitHub's per-job output limit](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idoutputs),
not a workflow input or matrix-row limit. The smaller
fast/check lanes remain capped at 12. Compact whole-config batches run
with a 120-minute batch timeout, while include-pattern groups share the same
bounded job budget.

少于 8 个 CPU 或 RAM 的 24 个 GiB 的 CI 运行器上的类型感知 lint 使用现有的 Go 编译器内存策略（`GOGC=30`、`GOMEMLIMIT=3GiB`）来减少交换压力。显式 Go 设置仍然具有权威性。该限制是软性的，仅适用于 lint child；申报准备保留其自己的政策。显式核心条带调用将 `src/agents`、`src/gateway`、`src/infra` 和 `ui` 保留在与其条带剩余目标不同的 lint 进程中。当与相邻目标结合时，它们的语义缓存可能会超出 Go 软限制。受约束的运行程序串行执行这些进程，并在开始下一个进程树之前释放每个进程树。五个条带分配、工作流行、lint 规则和文件覆盖率保持不变；这不会增加跑步者注册。自动完整lint（`pnpm lint`）保留了其原始的五个聚合核心程序，包括它继承CI环境变量时的情况。已发布的 Git 更新程序将此完整管道称为固定的 20 分钟命令截止时间；显式条带调用者不得将编译器启动添加到该预检中。

## Android matrix

The matrix admits up to four selected jobs concurrently regardless of runner backend, trigger, or attempt.

常规 Android PR/main CI 和 PR `release_gate` 调度使用四行： Play 和 Wear 共享单元测试；第三方单元测试；磨损单元 tests/lint 加上第三方应用程序 lint；以及适用于所有四个模块的 Kotlin lint，以及 Play 应用程序和 Wear 共享 lint。每个手机风格都有自己的源集和 `SensitiveFeatureConfig`； `apps/android/app/src/thirdParty/AndroidManifest.xml` 声明附加权限和组件。当基准或 Android build/dependency 输入发生变化时，Kotlin-lint 行还会编译基准；丢失或不可用的更改路径数据会保留该构建。每个本机调用在其行内保持顺序，并且所有选定的 Gradle 任务只运行一次。

Current main-tier manual validation uses the same test/lint rows. `build-play-compat` retains Play-only packaging for older frozen targets. GitHub-hosted `build-play` gets a 35-minute job budget for its three memory-bounded Gradle invocations. All other Android tasks use 20 minutes, including the now unit-only phone rows. The budget follows the current attempt's runner route even when a retry reuses the original preflight matrix. Each current Gradle task has one protected sticky disk; PR jobs use disposable clones, while protected runs refresh content-addressed Gradle entries in place. Existing Android opt-in and npm qualification deferral are unchanged.

Robolectric 解析 Gradle 依赖项缓存之外的 Android SDK 工件，因此每个 Android `test-*` 任务都会收到工作流拥有的 Gradle 初始化脚本，该脚本将测试 JVM 指向专用的 Maven 本地存储库。操作缓存恢复是任务、平台和 Android- 合同范围的；前缀恢复可以播种更改的合同，但只有成功的可信运行才能在未命中后发布完整的精确缓存。冷运行可能会下载丢失的 SDK 工件，而热运行则重用确切的存档。构建和 ​​lint 任务不会接收 Robolectric 初始化脚本。

剩余的 Blacksmith 粘盘密钥有意受支持的任务维度限制，而不是 PR 编号、提交、运行、分支或依赖项哈希。依赖项、运行时转换和编译缓存改为使用操作缓存，因为不可变存档公开可验证的 restore/save 结果并避免可变快照升级失败。粘性密钥版本迁移后，仅将确切的过时密钥、体系结构和区域身份添加到 `.github/retired-sticky-disks.json`，从具有相同维度和确认的 `main` 分派 `Sticky Disk Cleanup`，验证删除，然后删除这些条目。该工作流程将 ARM 身份路由到 ARM 运行程序，拒绝运行程序区域不匹配，使用 Blacksmith 的精确键删除操作，并且从不删除 Docker 构建器缓存或通配符前缀。操作缓存存档使用正常的 LRU 和不活动驱逐。

`check-dependencies` 分片运行 Knip 依赖性、未使用文件和未使用导出检查。两个防护措施在生产和全树扫描中强制执行零发现，没有未使用的文件白名单。导出防护还审核脚本条目导出。生产不包括测试支持消费者；全树和脚本扫描包括作为消费者的测试。根据需要对 `config/knip.config.ts`、`config/knip.all-exports.config.ts` 或 `config/knip.scripts-exports.config.ts` 中的有意动态消费者进行建模。每个警卫都会报告每次扫描结果，如果任何扫描失败，则失败。历史目标在提供导出防护时会运行它，否则会保留较旧的死代码回退。
