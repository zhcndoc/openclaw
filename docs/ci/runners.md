---
summary: "基于事件的跑步者路由、铁匠课程和跑步者后端模式"
title: "CI 跑步班"
read_when:
  - "您需要知道一条车道使用哪个跑步者"
  - "您正在选择或更改跑步者类别"
---

## <a id="runners"></a> 运行器

### <a id="testbox-spending-limits"></a> Testbox 支出限额

集中、常规、通用、高内存、ARM、构建工件和 Windows Testbox 工作流程共享 32 个并发槽。在 Blacksmith 作业符合资格之前，GitHub-hosted 准入作业会验证租约 ID、运行程序和运行时。调度在其分配的时隙中等待，而不取消活动租约。使用GitHub的`queue: max`，每个槽最多保留100个待处理请求；较新的请求不会取代较早的服务员。当槽的队列已满时，GitHub 会取消其他请求。当每个作业进入槽队列时进行排序，而不是工作流调度时间。哈希冲突仍然可能导致其他槽位未使用；这是一个上限，而不是 32 台繁忙机器的承诺。

准入将在工作流程创建 60 分钟后过期。这种有界队列允许让等待的客户端在超过前十分钟截止时间的饱和状态下幸存下来，而无需接受任意旧的放弃请求。它是一个操作界限，而不是测量的队列百分位或客户端仍在等待的证据：委托的预热合约不会向这些工作流公开任何请求者心跳，并且 SSH 活动仅在运行程序分配后可用。当运行程序启动时，等待 60 分钟或更长时间的请求在结账或补充之前会失败；它仍然会产生运行者的启动成本。比绑定更年轻的废弃请求仍然可以进行水合，因此仍然需要调用者清理。这不会立即删除排队的作业，也不会在分配运行程序时重置时钟。一旦请求通过该检查，结帐和水合就不会重新检查队列年龄。它们仍然受到作业超时和空闲限制的限制。通过确切的 ID 停止废弃的租约，而不是让预热挂起。对于排队租约，还要验证其支持操作运行是否已终止； Blacksmith 的 `completed` 租赁状态本身并不能证明排队运行已取消。在取消放弃的运行之前，匹配准入作业日志中的确切 `TESTBOX_ID`；其标题或创作时间不够。如果该任务拥有的运行仍处于挂起状态，请使用 `gh run cancel <run-id> --repo openclaw/openclaw` 并确认其最终状态。如果租约到运行匹配不可用，请报告未解决的清理，而不是取消猜测的运行。当池已满时，不要在循环中重试。

如果准入作业无法读取其运行的 GitHub 操作，它将拒绝准入并报告 HTTP 状态、修复的错误分类以及经过验证的 GitHub 请求 ID 和速率 limit/retry 标头（如果可用）。在现有的 15 秒请求期限内，错误主体限制为 8 个 KiB；原始响应消息和正文永远不会被记录。裸露的 `403` 报告为 `forbidden`，不假定为权限或速率限制失败。使用请求 ID 调查原始 GitHub 响应；后来的成功请求并不能解释之前的拒绝。在稍后请求之前兑现 `retry-after`（秒）。当 `x-ratelimit-remaining=0` 时，等待 `x-ratelimit-reset`（UTC 纪元秒）。准入不会重试或更改令牌权限，并且失败的请求仍然需要调用者清理。

空闲请求的上限为 15 分钟。现有的 Testbox 监视器继续保护活动的 SSH 命令。任务完成后停止保留的租约；空闲限制不能替代调用者清理。

| 测试箱               | 允许跑步者        | 默认运行时 | 最大请求运行时间 |
| --------------------- | --------------------- | --------------- | ------------------------- |
| General runtime proof | 4-vCPU Ubuntu x64     | 60 minutes      | 240 minutes               |
| High-memory exception | 8-vCPU Ubuntu x64     | 240 minutes     | 240 minutes               |
| ARM证明             | 16-vCPU Ubuntu ARM    | 120分钟     | 120分钟               |
| Build artifacts       | 4-vCPU Ubuntu x64     | 35 minutes      | 35 minutes                |
| Windows               | 8 或 16 vCPU Windows | 75分钟      | 75分钟                |

The ARM workflow's pull-request setup check uses `ubuntu-24.04-arm`. Manual
dispatches retain the admitted ARM Testbox profile above.

常规远程校样采用16级。显式高内存工作流程只能使用共享 32 个插槽中的 4 个；它不会再添加四个插槽。正常租约也可以占用这些插槽，因此哈希冲突可能会将高内存工作排队到其上限以下。完成后停止拥有的租约，而不是请求新的 ID 来避开繁忙的时段。

仅将 32 类用于具有测量内存需求的命名命令、经过验证的较小运行程序 OOM 或显示较低总计费成本的受控比较。分配前记录证据。显式的全套 Testbox PR 门保留了此例外；普通遥控指令和变闸采用16级。选型参见[远传](/reference/test/remote-proof#testbox-runner-sizing)。失败的测试、队列延迟或一般超时都不能证明升级是合理的。

一般证明默认为 60 分钟（包括水合作用）。现有的 `timeout_minutes` 输入可以请求更短的期限或明确将已知的长证明延长至 240 分钟；较大的值在分配之前会失败。本机 Blacksmith 预热不会公开任意工作流程输入，并且 Crabbox `--ttl` 不会强制执行 Testbox 生命周期。 GitHub 作业超时是挂钟限制。

10 月 1 日的规模审核倾向于 16 级，而不是全面默认的 8 级。在过去 7 天中，5,521 次 32 级运行的中位寿命为 31 分钟，p95 为 108 分钟。内存采样器返回 4,436 次合格运行；采样的 [median](https://github.com/openclaw/openclaw/actions/runs/36588824988/job/109476238445) 和 [p75](https://github.com/openclaw/openclaw/actions/runs/36593802388/job/109493424473) 峰值分别为 6.2 和 12.8 GiB 与 8 类观察到的 7.66 GiB。在这些采样峰值处，总 RAM 减去可用 RAM 为 6.8 和 13.4 GiB，因此可回收缓存并不能解释较小类别的风险。单独的 6,199 个运行的 16 类人群还包括 25 个 OOM- 受影响的工作；这些人群的规模比较不受控制。

工作持续时间包括水合作用、命令和空闲保留。采样的 [31- 分钟作业 ](https://github.com/openclaw/openclaw/actions/runs/36630648805/job/109618719716) 在 Testbox 监视器中等待 30 分钟，空闲设置为 30 分钟。不要将租赁百分位数视为活动命令百分位数，也不要为新策略声明测量的超时率。默认 60 分钟是操作选择；在设置 15 分钟闲置上限后重新测量，然后再将 30 分钟或 8 级设为一般默认值。

这些控件涵盖使用此存储库中更新的工作流程的调度。 OpenClaw 包装器从 `main` 中为 Testbox `run` 和 `warmup` 选择工作流程，覆盖配置的引用并拒绝显式的历史引用。它的源胶囊仍然重建正在测试的结帐。旧包装器、直接历史引用调度、其他存储库、备用工作流程和 Windows 检查工作流程位于共享池之外。组织范围内的并发性、每个代币的准入、SKU 限制和硬性支出停止都需要提供商进行控制。

### <a id="ci-runner-routing"></a> CI 跑步路线

当前的扩展包边界检查使用16级。冻结目标保留其历史 32 类运行器和编译器策略。

当设置输入为 `24.x` 时，托管 Node 24 设置遵循工作流程的现有 `NODE_VERSION` 引脚。这可以防止运行程序图像刷新默默地选择不同的补丁版本。显式兼容性版本保留其自己的选择，自托管设置保留其现有范围和工具链缓存策略。恢复的缓存密钥不是运行时证明：在比较运行器后端时记录所选的二进制文件和 `node -v`。

Same-repository PRs use the configured backend, subject to its author and starter admission. Fork PRs into `openclaw/openclaw` use GitHub-hosted runners for preflight, checks, Node shards, and failure reporting on every attempt, including when repository variables are unavailable. Their logical GitHub stripe layout and hosted Node plan match that placement. They do not acquire Boat or Blacksmith runners. Pushes and manual dispatches are unaffected. Cache trust remains separate: exact dependency restores require a pull request from `openclaw/openclaw`, and ordinary CI never publishes the shared archives. The separate trusted warmer owns publication.

| 跑步者                           | 工作机会                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ubuntu-24.04`                   | 三个普通上游同一存储库混合关键控制（`preflight`、选定的 `pr-failure-report` 和 `openclaw/ci-gate`）、混合预检重试、每种模式下的 `check-docs`（其 ClawHub 镜像克隆未经设计验证）、`security-fast` 外部混合首次尝试、手动CI 调度和其他存储库后备、CodeQL 安全和质量扫描、工作流程健全性、贴标签机、自动响应、独立文档工作流程、整个安装烟雾工作流程、`github` 模式下的所有可配置 CI 作业，以及 `hybrid` 模式下的剩余轻型通道以及重新运行铁匠通道。 GitHub/hybrid 规划器配置文件将 Node 矩阵、QA Smoke 扩展为六个部分、跨五个条带的核心 oxlint（普通非冻结混合 push/PR 运行的两个作业）以及跨五个核心条带作业以及中央 extensions/root/scripts 尾部的当前测试类型检查。 Extension/scripts lint 加上可选的 UI 和格式检查保留在 `check-lint` 中；冻结目标保留其历史上的三作业类型布局。 |
| `blacksmith-4vcpu-ubuntu-2404`  | Automatic upstream `preflight` first attempts with an unset, `blacksmith`, or `runson` backend, retained hybrid qualification routes, hybrid first-attempt `security-fast`, `native-i18n`, `checks-fast-core` except QA Smoke CI, plugin/channel contract shards, most bundled/lower-weight Linux Node shards, `check-*` lanes except `check-lint`, selected `check-additional-*` shards, and `skills-python`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `blacksmith-8vcpu-ubuntu-2404`   | 当前主要混合首次尝试四部分 QA Smoke，保留了重型 Linux Node 套件和本机紧凑行，之前请求 4 类、`checks-ui-e2e` 浏览器扩展行、boundary/extension-heavy `check-additional-*` 分片（运行时拓扑架构除外），以及`android`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `blacksmith-16vcpu-ubuntu-2404`  | 主要 CI 构建工件、其他自动 QA Smoke、Docker 种子、Control UI E2E、当前目标真实网关 E2E、lint、依赖项、测试类型、核心测试类型条带、扩展包边界和运行时拓扑架构                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `blacksmith-32vcpu-ubuntu-2404` | Full CLI bins, memory-gated Node rows, two-child compact bins, Blacksmith tooling and agent-support bins, hybrid unified and SDK declaration compiler fixture bins, frozen-target real-Gateway E2E, Android Store Release and Internal distribution, separate npm release preflight and reusable release/E2E workflows, `report-plugin-sdk-api-diff`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `windows-2025`                  | `checks-windows`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `xcode-27`                      | All macOS Node, Swift, installer, companion, cache, cross-OS release, ordinary iOS build, and Periphery jobs use GitHub-hosted capacity.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `xcode-27-xlarge`               | iOS screenshot capture, Store Release, its screenshot-only operation, and the reusable `iOS Release E2E` qualification job used by release and eligible full-manual CI.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

QA Smoke 仅将 8 类用于上游 `main` 推送和调度首次尝试的混合四部分计划，并具有明确的当前目标分类。完整的 24 场景配置文件和冷私有运行时构建在 7-GiB 内存上限下在两个可用 CPU 上传递，无需交换、跳过或 OOM 事件；峰值内存为 5.96 GiB。较旧的目标、其他配置文件、手动和发布运行以及重试将保留其现有位置。场景覆盖范围、工人限制、交错时间和截止日期均保持不变。观察部署后的实际工作持续时间和计费情况；仅靠较低的跑步率并不能节省成本。

该表列出了默认放置。在符合条件的混合首次尝试中，[托管预算](/ci/capacity#bounded-hybrid-hosted-offload)可以将`security-fast`和仅浏览器扩展E2E行移动到`ubuntu-24.04`；当可选入场关闭时，将应用默认的铁匠路线。

Control UI 单位行 （`checks-ui`） 保留在现有的铁匠 8 级上，进行规范的 hybrid/RunsOn 首次尝试，并具有现有的 20 分钟超时。可选的托管入场不会移动这些碎片。显式托管路由（包括重试和 `github` 覆盖）保留 35 分钟超时。覆盖范围、工作人员和每次测试的截止日期均保持不变。

Baseline ratchets and Node shards start independently after preflight; the final gate still requires the selected ratchets to pass. Standalone ratchets use the Blacksmith 4-class on same-repository hybrid first attempts, automatic main runs, and admitted qualification dispatches. `check-plan` uses the 16-class for shared compiler snapshot memory on upstream first attempts with an unset, `blacksmith`, or `hybrid` backend, excluding fork PRs. The GitHub override, retries, ordinary manual and frozen targets, RunsOn planners, and other repository contexts retain hosted planning. Fork core type stripes remain hosted with their logical GitHub profile, five-stripe coverage, and restore-only cache authority; same-repository hybrid health admission retains its existing placement rules. Compiler and lint rows still wait for their complete plan; eligible guards and dependency rows start after preflight. See [admission measurements and cost](/ci/routing-costs#ratchet-admission-and-node-tests).

Current upstream core lint stripes use the 16-class on automatic first attempts with an unset, `blacksmith`, or `hybrid` backend, excluding fork PRs. Five hosted fork rows own their core and extension lint chunks; the remaining extension chunk stays in the hosted `check-lint` row. Standalone `check-lint-extensions-*` rows are hybrid-only and retain their existing route. PR caches stay restore-only. Retries, ordinary dispatches, frozen targets, other repositories, and `OPENCLAW_CI_RUNNER_BACKEND=github` keep hosted core lint; existing RunsOn and qualification routes are unchanged.

RunsOn 保留其独立棘轮和检查计划的托管位置，包括资格派遣。

同一存储库混合 PR 首先尝试使用现有串行编译器发现模式在托管 `ubuntu-24.04` 上运行 `check-plan`。完整快照对于该跑步者来说仍然太大。这会牺牲编译器执行时间，以避免在 type/lint 行开始之前进行第二次 Blacksmith 分配；主办策划者计入现有入场预算。分叉、其他后端、重试、push/schedule 和 manual/release 路由保留其现有的放置和发现设置。图形验证、选定的行和所有检查命令均保持不变。请参阅 [ 测量和鉴定 ](/ci/routing-costs#compiler-planning-queue)。

健康的合格主推和 Windows- 选定的 PR 可以额外卸载 [ 分配守卫 ](#hybrid-hosted-assignment-guard) 下的七个支票行。然后，仅 Main 就可以卸载 lint 和中央测试类型。每个决策都会消耗相同 45 行限制内的剩余容量；原来的跑步者仍然是后备。 Artifact 构建保留了 16 级：在预检和登机口开销之前，其托管最大值达到 898 秒。请参阅 [ 路由测量和资格差距](/ci/routing-costs)。

Except for the temporary CodeQL exception below, macOS jobs use GitHub-hosted `xcode-27`, the generally available macOS 27 Apple Silicon image, except existing larger iOS jobs on `xcode-27-xlarge`. Native Swift builds/tests, ordinary CI iOS build phases and Periphery scans use Xcode 27. The native Swift lanes preserve hosted placement, job counts, worker caps, coverage, and deadlines; they add no Blacksmith registrations. The Swift source-language minimum remains 6.3. Native compatibility and complete job timings require proof on the new image.

iOS screenshot capture, Store Release, and its screenshot-only operation use `xcode-27-xlarge` on the same macOS 27 image as the reusable qualification job. On the 3-CPU, 7 GB `xcode-27` runner, the iPad Pro 13-inch simulator exhausted memory: `simctl` and XCTest launches stalled for 60 to 100 seconds, failing iPad captures at launch or readiness. Screenshot capture uses stock simulators without SimSlim. It creates a fresh simulator for each device type, then shuts down and deletes it before starting the next; the screenshot-only job accepts a selected branch without release credentials. The qualification job uses the same larger runner for its Simulator and isolated Gateway. Stock qualification keeps the simulator unmodified. Its Debug build targets the host simulator architecture with compiler indexing disabled. After the native build, each arm starts one isolated Gateway and prepares its setup handler through `device.pair.setupStatus` before booting a fresh simulator. The status call prunes expired completion records without issuing a credential; the setup code consumed by the app is issued after boot. The same Gateway serves the live pairing, chat, and relaunch case, then stops before the independent transcript-reader case on the same simulator. Both cases must pass within their individual deadlines.

The optional qualification comparison records each measurement's scheduled, start, and completion offsets, including failed calls, plus both test boundaries. These offsets use the test window's monotonic clock. Each trial retains up to 4,096 call records and reports any dropped records separately; dropped diagnostics do not change the original sampling or qualification rules. SimSlim preparation records elapsed wall seconds and exit codes for cold boot, configuration, readiness, and verification. These Bash timings separate the preparation commands but are not monotonic timestamps. Neither timing surface proves a cause or a memory saving on its own.

Before checkout, the screenshot capture and release jobs disable host Spotlight indexing on their disposable runners, matching release qualification. This reduces contention while retaining the existing simulator headroom checks. The optional `startup_probe` diagnostic keeps indexing enabled for its Spotlight positive controls. Local screenshot commands leave host indexing unchanged.

Screenshot-only runs retain the full build and XCTest logs and archived `.xcresult` bundles alongside phase and resource diagnostics, including when capture fails. Main CI also retains the full command logs in its screenshot timing diagnostics artifact. These captures use synthetic screenshot fixtures; the console keeps only the final 8 KiB of each native command's output.

The shared screenshot wrapper scans and mounts installed runtimes, ensures CI has the watchOS simulator runtime matching the selected Xcode SDK, downloading it only when unavailable, and logs the image, Xcode, and runtime inventory. Watch capture selects a supported device type from the latest available watchOS runtime, so an image without pre-created Watch devices still works. If CI device creation reports a missing Watch runtime path, the capture owner logs the disk-image inventory, deletes only that runtime's image, downloads the version matching the selected Xcode SDK, and verifies its mounted bundle path before retrying creation once. Runtime replacement waits up to 120 seconds for deleting registrations and every observed MobileAsset path to disappear before downloading or importing a replacement; a successful delete command alone does not establish completion. Ambiguous image registrations, cleanup timeouts, failed downloads, and failed retries stop capture with an error. The existing capture lifecycle still owns simulator creation and cleanup; the existing phone-only mode does not provision Watch runtimes.

The macOS critical-security CodeQL job temporarily stays on `macos-26-intel` with Xcode 26.6 because [Swift build tracing is unsupported on macOS 27 and Xcode 27](https://github.com/github/codeql/issues/22742). This preserves Swift security coverage until upstream restores traced-build support. It continues to build the native app for ARM64. The native app keeps its macOS 26.2 deployment target, shared Swift packages keep macOS 15, and the Tauri companion keeps macOS 13.0 through its package configuration and explicit build environment.

早期的托管路由验证使用 `macos-26`：重复的首次尝试导致 Blacksmith macOS 作业未分配，而其他 CI 作业已完成。在 [run 33616182173](https://github.com/openclaw/openclaw/actions/runs/33616182173) 中，托管重试在八秒内分配了所有三个等待的 Mac 作业； Debug/simulator 作业在 15 分 31 秒内完成。该历史结果早于 Xcode 27。完整的手动鉴定仍然需要完整的本地证据。

Linux Node setup keeps the runner's Git if it supports `--no-lazy-fetch`. On
Ubuntu 24.04 (Noble) x64 and ARM64 runners with older Git, setup downloads a
checksum-pinned Debian package and extracts Git into the job's temporary directory.
Those runners need HTTPS access to `deb.debian.org` or `snapshot.debian.org`.
The fallback does not use APT or Launchpad.

On other Linux images, provision Git 2.45 or newer before running Node setup.
Verify the image with `git --no-lazy-fetch --version`.

Node 测试规划器仅标记运行真实本机 grep 夹具的分片。当选定的运行程序映像未提供 `ripgrep` 包时，这些 Linux 作业会安装该包。其他 Node 分片不支付该设置成本。

当前目标每个快速合约系列共享一个 checkout/setup。两个加权插件选择仍然作为单独的 `test:contracts:plugins` 进程运行；两个通道选择仍然运行单独的 `test:contracts:channels` 调用，每个调用保留其四个所属配置、四个项目插槽和每个项目一个工作人员。信封按顺序运行，任何非零退出都会在另一个信封被接纳之前停止作业。冻结目标保留其原始矩阵行并每行执行一个信封。运行器路由、缓存、工作预算和聚合门选择保持不变。在主运行`33704083233`中，单独的插件主体总计94秒，通道主体总计145秒；这些金额支持合并，但未衡量合并持续时间。

The dependency warmer publishes the completed pnpm store immediately after setup,
before unrelated SDK, build, or transform work can fail. All cache-enabled Node
setups use the same workspace-local store path, including store-only readers;
Actions includes that path in cache compatibility. Pnpm's side-effects cache
carries native postinstall outputs such as Matrix crypto's binary and version
marker, so a compatible warm install skips the download. Cold caches and changed
native build inputs still require the upstream asset.
Linux setup uses hard links when that store is private to the job's workspace,
including store-only restores on hosted runners. This avoids copying cached
packages on filesystems without clone support. Shared or external stores and
ordinary macOS installs retain their configured import method; frozen-lockfile
reconciliation and lifecycle scripts still run.
Setup restores the configured store root before activating pnpm. The same
artifact contains the pinned pnpm wrapper and Linux native executable archives
under `toolchain/`, keyed by the complete `packageManager` pin. Bootstrap checks
their SHA-512 hashes in private staging before extraction; missing or invalid
archives fall back to the runner image, then the registry. Exact dependency
archives carry the same files, and dependency repair preserves them. Store v2
and exact-dependency v4 entries reseed once to include these bootstrap archives.
Vitest transform and Node compile caches use workspace-relative `.cache/` roots
so archives restore across different runner workspace layouts. Their new namespaces
exclude older archives containing absolute-host paths.
Cache publication still belongs to the existing warmer on each backend.
Node discovery scans only the toolcache's executable levels, avoiding bundled
npm dependency trees before selecting an already-installed runtime.

在混合模式下，独立托管依赖项和代码预热作业填充 GitHub 的缓存后端。 Blacksmith 和 GitHub-hosted 缓存存档保持独立。有关完整的 Linux 和有界托管配置文件，请参阅 [ 缓存所有权和种子选择](/ci/scope-and-routing/node-test-lanes)。

### <a id="windows-dependency-cache-experiment"></a> Windows 依赖项缓存实验

Normal Windows CI keeps dependency setup uncached. In the September 20
[benchmark](https://github.com/openclaw/openclaw/actions/runs/35547255790), median
complete setup took 45.295s cold versus 52.738s with a restored store (+16.4%),
despite reusing all 1,453 packages with zero downloads. Restoring the 763.8-MiB
archive took 23.601/25.978/26.980s; the first sample spent 20.966s extracting it.
Producer setup plus archive publication added 62.527s of job work.

所有七个本机作业都通过了，但工作流未通过资格认证：其减速器拒绝了报告的总数 RAM 中的 24-KiB 差异。这些测量使用原始收据，没有断言更改或重新运行。完全匹配的 RAM- 子集具有 47.369s 冷中值与 52.738s 暖中值 （+11.3%）；这种描述性比较并不能取代失败的资格。仅当考虑到恢复、提取、冻结协调和生产者工作后，完整的设置得到改善时，才重新访问缓存。

### Android release runner

Android Store Release and Internal distribution share one
`blacksmith-32vcpu-ubuntu-2404` build/upload job. Qualification, ordinary screenshot
CI, and the emulator diagnostic keep their hosted Ubuntu placement.

In a [three-run-per-arm cold comparison](https://github.com/openclaw/openclaw/actions/runs/40777243961),
GitHub hosted Ubuntu delivered four CPUs and the Blacksmith 32-class delivered
eight. Median signing initialization/validation plus signed phone/Wear bundles
took 620.702 seconds on GitHub and 217.310 seconds on Blacksmith, a 65% reduction.
Median complete diagnostic jobs took 766 and 324 seconds. Both arms used the same
source, Node pin, pinned Gradle Java 21 runtime, no caches, and disposable signing;
every bundle passed signature verification. Images and Java 17 launcher patch
versions differed, so this measures runner placement rather than isolated CPU
scaling. These timings exclude screenshots, release notes, and publishing.

The 32-class costs $0.064 per runner-minute at the measured list rate; the three
Blacksmith jobs together cost an estimated $1.216 before credits or discounts.
Standard hosted compute is free for this public repository. This placement buys
shorter release runs rather than lower compute cost, and a complete release costs
more than the build diagnostic. The label does not promise 32 usable CPUs; see
[measured capacity](#blacksmith-runner-capacity).

### <a id="blacksmith-runner-capacity"></a> 铁匠转轮能力

Current PRs use the 2-vCPU runner for central type checks that run only the
extension-test and scripts graphs. This includes full-check plans when all five
core stripes are present and own the root-test partitions. Frozen, release,
compatibility and other graph layouts retain their existing allocation. The
[original sizing proof](https://github.com/openclaw/openclaw/pull/197786) covers
these two serial compiler graphs; this changes allocation, not test coverage.

Main CI previously used `blacksmith-32vcpu-ubuntu-2404` for test types,
core type stripes, and runtime-topology checks
to compensate for smaller delivered machines.
In the [2026-09-01 capacity check](https://github.com/openclaw/openclaw/actions/runs/33538827388),
that label was the first measured class meeting the eight-CPU/24-GiB threshold
used by OpenClaw's parallel-check policy:

| 请求的 x64 Ubuntu 24.04 标签 | 观察到的CPU | 观察到 RAM |
| -------------------------------- | ------------: | -----------: |
| `blacksmith-2vcpu-ubuntu-2404`   |             2 |     7.66 GiB |
| `blacksmith-4vcpu-ubuntu-2404`   |             2 |     7.66 GiB |
| `blacksmith-8vcpu-ubuntu-2404`   |             2 |     7.66 GiB |
| `blacksmith-16vcpu-ubuntu-2404`  |             4 |    15.42 GiB |
| `blacksmith-32vcpu-ubuntu-2404`  |             8 |    30.95 GiB |

OS CPU 计数、亲和力、Node 和 CPU- 时间测量结果一致。来宾 cgroup 配额没有限制。提供商方造成不匹配的原因尚未解决；该表记录了观察到的容量，而不是铁匠广告中的规格或保证的分配。检查测量的容量，而不是整体发布加速或计费等效性。

紧凑型 Node 作业保留了规划者对两个子箱和铁匠工具或代理支持所有者的 32 类请求。 16 级交付了四个 CPU 和 15.42 GiB，迫使二子计划连续执行，尽管总包装预算不变。 32类是满足现有8-CPU/24-GiB准入门槛的测量分配。包装、检查姓名、计时身份、预算和工人限制保持不变；实际容量仍然是门重叠的。这会在班级之间移动现有作业，而无需添加跑步者注册或托管行。当前目标真实网关E2E采用16级；冻结或未分类的目标保留 32 级，如下所述。 Native CI 必须建立最终的执行和队列时间。

具有内存门控工人津贴的紧凑型团体也要求 32 级，包括独立的串行箱。隔离的网关组已请求八个工作线程，具有 28-GiB 内存层和两个工作线程后备。在主运行 `35791016837` 上，两个 8 级行接收了两个 CPU 和 7.66 GiB：它们的孤立子进程花费了 413 和 369 秒，完整的作业花费了 678 和 685 秒。 32 级飞机符合现有津贴。促销发生在包装后；文件成员资格、子排序、内存检查和后备工作人员仍然由同一计划者和执行者拥有。托管路由仍然使用工作流的信任和重试规则。这不会添加任何工作或跑步者注册。

原本请求 4 类的本机紧凑行现在在打包后请求 8 类。在容量检查中，两者都提供了两个 CPU 和 7.66 GiB，而 9 月 21 日运行的五次样本显示，4 级的分配等待时间中位数为 125 秒。逻辑打包类、子进程、工作限制和托管后备保持不变。这可以避免以更高的每分钟速率排队；组合包装和托管检查的变更必须能够节省净成本。

当前目标`build-artifacts`使用现有的16级。 [ 受控测试箱证明 ](https://github.com/openclaw/openclaw/actions/runs/34669346942) 在 `3ccc3710bd6` 上在 229.3 秒内（252.8 秒，包括有效负载设置）在四个 CPU 和 15.42 GiB RAM 上完成了所有八个作业计算步骤， 12.59 GiB cgroup 峰值，没有记录的 OOM 事件。该证明保留了完整的并行验证者波，并通过了最终源、工作生成清理和内存事件检查。 SDK 声明生成现在使用一个编译器程序，具有现有的子堆预算和本机余量。冻结目标和丢失目标分类现在要求相同的 16 级；托管回退、作业计数、并发性和截止日期均未更改。记录的测量结果为测试的当前目标建立计算拟合，而不是历史目标或保证的完整操作持续时间。

`checks-node-compact-large-5` 和 `checks-node-compact-large-9` 仍保留 8 舱现有的基于推荐的促销。扩展包遵循规划器的运行器元数据：以前的bundle-16/bundle-25覆盖将在压缩后将旧的建议附加到不同的工作。 `checks-node-compact-small-3`、`checks-node-compact-small-4` 和 `checks-node-compact-small-10` 的前 32 到 16 覆盖被删除，因此这些行保留其计划员拥有的并行或加工能力。编号箱可以包含跨配置文件和修订版的不同工作；保留的紧凑建议使用 24 小时窗口，并且当这些垃圾箱发生变化时仍然需要基于所有权的更换。后来的建议确定了 16 级上 `build-artifacts` 的 CPU 饱和度。当前的完整作业持续时间和内存空间仍需要测量；较早的受控证明保留其原始来源范围。

In Boat mode, `checks-ui-e2e-real-gateway` runs directly on GitHub-hosted
`ubuntu-24.04`, including full release validation with a configured runner group.
Other backends retain their routing: current targets use the 16-class, while
frozen or unclassified targets retain the 32-class. The
planner balances serial fixtures and audited parallel standalone files in the
first row; the second owns the remaining parallel files. The first row also owns
the desktop transport proof when selected by full manual/release validation or
a direct desktop-spec edit. Both rows retain their existing worker limits, build-before-test
ordering, hosted fallbacks, and test deadlines. Runtime-only preparation leaves
SDK declaration generation and validation with `build-artifacts`. The split adds
one job and possible registration when the lane is selected, while ordinary PRs
continue to omit it. Exact-head
CI measures complete row walls, including setup and transport proof.

早些时候的 16 级尝试超出了 20 分钟铁匠的预算。在[run 35120538555](https://github.com/openclaw/openclaw/actions/runs/35120538555/job/104877350907)中，16级交付了4个CPU，并在1,227秒后被取消，而真实网关文件继续通过；最后一个文件在取消前已经过了 13 秒。设置、工件构建和桌面验证在浏览器套件之前花费了 6 分 31 秒。产能变更需要根据当前的准备和库存进行完整的工作鉴定；主办路线和所有考试截止日期保持不变。

铁匠真实网关分片有 30 分钟的作业预算；托管后备保留 40 分钟。在 [run 38590548763](https://github.com/openclaw/openclaw/actions/runs/38590548763/job/115948443520) 中，分片 1 在其 17 个文件中的 16 个完成后超出了 20 分钟作业限制。在 Vitest 之前，设置、构建和桌面传输证明消耗了 6 分 44 秒；最后传递的文件在取消前六秒完成。剩余的 API-key 文件没有完成的结果，因此这不会建立单独的测试挂起。范围津贴保留每个测试和子流程的最后期限，并且需要自然的完整作业运行来确定充足性。

In [run 38546577399](https://github.com/openclaw/openclaw/actions/runs/38546577399/job/115794832823),
the native second shard spent 3m13s preparing, including a 2m04s build, then
16m48.92s in Vitest. All 21 files and 48 tests passed, but those phases alone
exceeded the former 20-minute budget without counting wrapper startup or cleanup.
The extra ten minutes leave completion headroom for cleanup and artifact uploads.

托管预算涵盖设置和测试。在[run 34707873095中，尝试2](https://github.com/openclaw/openclaw/actions/runs/34707873095/attempts/2)，在浏览器套件开始之前已经过去了7分42秒；然后，20 分钟的工作限制取消了小部件案例之前正在进行的套件。托管预算涵盖完整的设置、私有工件构建和测试工作负载。单独的测试和子流程截止日期、测试库存、工作人员、路由和并发限制在两条路由上均保持不变。这不会添加任何作业或跑步者注册，也不会声称执行速度更快。

完整的CLI紧凑型箱在包装后要求32级，并使用`fallbackMaxWorkers: 2`测量的工人。串行自托管执行可以在观察到的 8-CPU/30.95-GiB 分配上接纳 8 个工作线程。托管、冻结、约束和重叠执行保留后备。仅处理 CLI 垃圾箱、串行同伴执行、打包和作业计数保留其现有策略。请参阅 [Vitest 工人尺寸调整 ](/ci/capacity#vitest-worker-sizing)。

早期的 16 类放置在相同的源、内存、启动缓存和案例库存下进行了受控的 2026-09-10 Linux Testbox 比较：12 分 20 秒至 14 分 15 秒，有两个可用 CPU，而 9 分 17 秒有四个可用 CPU，均由两个 ​​Vitest 工作人员进行。 307份卷宗、7977件案件全部被保留。这些测量不描述 32 类策略，也不包括 CI 设置、队列或伴随组。后来的 CLI 计时权重为 595 秒，完整的 CLI 配置在测量工作人员切换中保持不变。

Backend routing still applies. Hybrid retries and fork retries retain their
hosted routes. Ordinary manual CI dispatches remain hosted in hybrid mode;
Full Release Validation's existing frozen-target lint exception remains separate.
Npm preflight validates the caller, phase, and release ref on `ubuntu-24.04`
before any compute job can run. Its build and test jobs are prepared to use
`boat-xlarge` (16 vCPU, 32 GiB) when `OPENCLAW_CI_RUNNER_BACKEND=boat`, while
retaining the explicit `use_github_hosted_runners` option exposed by Full Release
Validation as `npm_preflight_use_github_hosted_runners`. The final npm
qualification job uses `ubuntu-24.04`, honoring `OPENCLAW_RELEASE_RUNNER_GROUP`.
It validates and seals the existing artifacts without rerunning builds or tests.

In Boat mode, package Telegram E2E uses `boat-large` (8 vCPU, 16 GiB) and the
release runtime-pair lane uses `boat` (4 vCPU, 8 GiB). Existing runner groups
and other backend routes are unchanged. These selectors do not activate Boat
or change account policy; live qualification remains a separate rollout gate.

Candidate discovery and binding, plus short Full Release Validation admission,
reuse, dispatch, and execution-plan jobs, always use `ubuntu-24.04`. Reusable
live/E2E source admission and candidate evidence binding use the same label.
Full Release Validation honors `OPENCLAW_RELEASE_RUNNER_GROUP`; the reusable
workflow honors its `runner_group` input. Release Decision, Diagnostic Drain,
and the nightly watcher keep their 720-minute budgets. The current reusable
release watcher uses `blacksmith-2vcpu-ubuntu-2404` independently of backend and
runner-group settings; it retains the `runner_label` input for caller compatibility.
Both release callers pin the merged Blacksmith watcher definition and run
without Boat provisioning or cleanup jobs. Historical immutable watcher pins
retain their original routing. The nightly watcher is unchanged: when
`OPENCLAW_CI_RUNNER_BACKEND=boat`, a short hosted job provisions its Boat VM
and registers an ephemeral organization runner. Native Boat CI has a six-hour
limit, so the nightly watcher uses a regular VM instead.

This route requires the repository secrets `BOAT_API_KEY` and
`BOAT_RUNNER_APP_PRIVATE_KEY`, plus the variables `BOAT_ORG`,
`BOAT_RELEASE_RUNNER_GROUP`, and `BOAT_RUNNER_APP_ID`. Use a dedicated Boat runner
GitHub App with organization self-hosted runner write access and a dedicated
runner group. `OPENCLAW_RELEASE_RUNNER_GROUP` continues to select the existing
hosted runners. App token creation must succeed before a VM is provisioned;
a missing app ID or private key stops provisioning.
The Boat runner group must admit the nightly workflow on `main`; Release
Decision and Diagnostic Drain no longer use that group. Full Release Validation
pins the reviewed Blacksmith watcher definition from its immutable `release-ci/`
refs; the watcher checks out the caller's pinned tooling and admitted verifier.
When changing the watcher definition, update both caller pins together. Install
a Crabbox release supporting
`actions register --receipt` and `actions unregister --receipt` before enabling
the backend. The provisioning preflight rejects older clients before creating
a VM.

Each VM requests four CPUs, 8 GB RAM, and a 24-hour lifetime. Provisioning checks
the granted deadline before registering a runner. Same-run job outputs carry
only the VM creation identity and exact runner registration, without SSH keys or
private Crabbox claims. Cleanup attempts deregistration and VM deletion
independently, including after failed provisioning. A hard interruption before
outputs reach GitHub can prevent automated cleanup; the provider expiry limits
compute lifetime, but does not prove data deletion. An unconfirmed deletion
reports its operation ID for reconciliation with `boat deletion status`.

Mantis Discord and web UI actor authorization, request resolution, ref validation,
and ordinary proof orchestration use `ubuntu-24.04`. This preserves access for all
authorized maintainers without requiring Boat account admission. Request-bound
isolated web chat and Telegram proof jobs also use `ubuntu-24.04`, with bounded
rootless Podman storage and their existing 60-minute deadlines.

Mantis scenario dispatch and QA actor/ref validation also use `ubuntu-24.04`.
The QA controls honor their `runner_group` input. Reusable live/E2E and QA
profile runtime jobs are prepared to use Boat when
`OPENCLAW_CI_RUNNER_BACKEND=boat`. Existing source and actor admission still
apply. Live/E2E jobs using the xlarge selector and repo E2E jobs use
`boat-xlarge` (16 vCPU, 32 GiB). Medium live/E2E and QA profile jobs use
`boat` (4 vCPU, 8 GiB). Explicit hosted overrides and
runner groups retain their precedence, and other backend settings retain their
existing routes. Activation requires compatible Boat account policy; these
selectors do not change that policy. Live transport placement remains separate.

普通 iOS 烟雾 CI 为跑步者的架构构建应用程序和嵌入式 Watch 目标，使用相同的 iPhone 模拟器进行编译和语音清理测试。它省略了 CI 不消耗的编译器索引，并在 XCTest 启动之前完成模拟器准备。 Smoke 保留完整的测试结果和日志，但禁用详细的系统诊断收集：Xcode 27 在通过测试后可以花费 600 秒收集它。完整的手动验证保留了通用模拟器编译、详细诊断、发布设备构建和 lifecycle/UI/Watch 测试。冻结的目标保留其原始构建设置。

当前的主层 iOS 测试还构建应用程序和两个测试包一次，然后执行现有的语音、生命周期和双进程访问重启证明，而无需重建。他们通过运行器架构、Xcode 和依赖关系图恢复 Xcode 构建产品和 SDK 模块，并在源代码更改之间进行增量回退。共享 Swift 缓存所有者仅恢复字节相同的当前输入的时间戳；生成的版本元数据保持新鲜。成功的预定主运行单独发布这些档案，并具有四分钟有限的可选保存尾部。签名、测试选择器、串行模拟器执行和完整的 manual/frozen 构建均保持不变。独立的重启助手仍然构建自己的产品。 10 月 15 日的基线花费了 35 分 51 秒，其中包括冷 Xcode 应用程序构建中的 13 分 36 秒；第一次自然运行填充新的缓存，后续自然命中必须建立完整作业保存，包括存档传输。

计划主 CI 使用与主推送相同的自动运行器和依赖项缓存策略。 `runson` 配置保留计划工作的现有混合基线；只有合格的路径才会选择 RunsOn。手动调度仍根据现有策略进行托管，即使其调度 ID 类似于已停用的小时标记。原生跑步者标签和工人限制保持不变。

### <a id="runner-backend-modes"></a> Runner 后端模式

`macos-swift` 通道构建一次 Swift 测试，并为每个作业运行一次每个测试。普通套件保留默认配置文件行为；渲染的快速聊天测试遵循新的默认配置文件进程，然后 AppState 隔离测试通过相同的资源拥有启动器在命名配置文件进程中运行。历史目标保留其原来的两个分区。每次启动都拥有一个私人住宅和一次性的、未锁定的默认钥匙串，直到测试进程组和输出管道关闭。 HOME和配置文件标记不隔离macOS服务；所有分区仅在一次性无凭证 macOS 工作线程上运行。当前支持启动器的目标将 Swift 测试并行性绑定到运行程序的逻辑 CPU 计数（上限为 12），用于自动运行、手动调度和重新运行尝试。只有早于资源所有者的冻结目标才使用串行回退。失败的测试会使作业失败，而无需在作业中重试。参见 [native 测试安全性 ](/platforms/mac/dev-setup#run-native-tests-safely)。

存储库变量 `OPENCLAW_CI_RUNNER_BACKEND` 控制 `ci.yml` 的运行器后端：

| 值                 | 灯道                                                                            | 重车道                                                                      | 重新运行行为                                                                        |
| --------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 未设置或 `blacksmith` | 铁匠优先，使用现有的手动调度和分叉后备                 | 铁匠优先，使用现有的手动调度和分叉后备           | 现有行为不变                                                        |
| `github`              | GitHub-托管                                                                          | GitHub-托管                                                                    | 每个可配置作业均保持托管状态                                                 |
| `hybrid`              | 普通上游同一存储库关键控制和轻通道使用托管运行器 | 铁匠尝试 1； GitHub-托管于 `github.run_attempt > 1`               | 重新运行失败或卡住的 Blacksmith 作业会自动将其移至托管容量  |
| `boat`                | Hybrid logical plan with admitted Boat Linux runners                                   | Boat on admitted first attempts; GitHub-hosted otherwise                         | Only same-repository runs authored and started by the rollout users listed below may allocate Boat |
| `runson`              | 混合基线                                                                        | 混合基线，在 RunsOn 上使用纯 cron 子行进行符合条件的首次尝试 | 禁用自动点中断重试；其他重播保留了混合后备 |

Configurable heavy lanes are `build-artifacts` and `android`. The macOS Swift and iOS build jobs use GitHub-hosted `xcode-27` with Xcode 27; iOS screenshot capture uses `xcode-27-xlarge`. The focused `macos-node` lane uses GitHub-hosted `xcode-27` in every backend mode, with the same test inventory and two-worker limit. Ordinary push and scheduled runs in `openclaw/openclaw`, and its same-repository PRs, use hosted `ubuntu-24.04` for `preflight`, the selected `pr-failure-report`, and `openclaw/ci-gate` when `OPENCLAW_CI_RUNNER_BACKEND=hybrid`. Fork PRs use hosted preflight, gate, and reporter jobs on every attempt. Runner groups remain honored. The `checks-windows` job uses `windows-2025` in every backend mode, retaining the optional full-release runner group. Its selected rows count toward the existing hosted-row budget on eligible non-frozen first attempts; the 40-row base and 45-row total limits are unchanged. Outside these macOS and Windows routes, all `workflow_dispatch` qualification/release overrides, retries, and backend modes keep their existing routes. The logical planner profile, cache trust, steps and deadlines are unchanged. These controls remove three Blacksmith assignments per eligible PR and two per eligible main run, with no new jobs. They count in the existing [hosted budget](/ci/capacity#bounded-hybrid-hosted-offload); this is mandatory routing, independent of optional offload admission. Hosted assignment can still delay completion; see [measurements and estimated cost](/ci/routing-costs#hosted-assignment-on-the-critical-path). `security-fast` uses Blacksmith only on eligible hybrid first attempts when the [hosted budget](/ci/capacity#bounded-hybrid-hosted-offload) cannot admit optional work, and stays hosted outside `hybrid`. It waits for preflight to count the selected hosted rows, and still executes after a preflight failure unless the workflow is canceled. Security hooks use pinned installed packages and local hook definitions, so they no longer initialize remote Git repositories. For ordinary same-repository hybrid runs, `security-fast` retains a Blacksmith control assignment only when optional hosted admission is closed. Existing conservative registration reservations remain unchanged; this routing change does not assert free organization-wide capacity. Hybrid sends the compact Node matrix, up to 80 compact rows plus separately appended plugin fallback rows, thirteen-row `checks-ui-e2e` matrix for targets with the named-project contract, the `checks-ui-e2e-real-gateway` lane that shares its serial Chromium workload, four-row QA Smoke matrix on upstream automatic runs (six rows for manual dispatches), `checks-ui`, `check-lint`, `check-test-types`, the five `check-test-types-core-*` rows, `check-dependencies`, `check-additional-extension-package-boundary`, `check-additional-runtime-topology-architecture`, and `report-plugin-sdk-api-diff` to Blacksmith on attempt 1. Eligible two-child ordinary compact rows request `blacksmith-32vcpu-ubuntu-2404`; bins containing the full `agentic-cli` group request `blacksmith-32vcpu-ubuntu-2404` after planning. Other compact-small rows retain `blacksmith-4vcpu-ubuntu-2404`, compact-large rows retain `blacksmith-8vcpu-ubuntu-2404`, and the planner's measured small queue-tail promotions retain their 8-vCPU labels. Within that set, only the browser-extension E2E row may move to hosted Ubuntu; together with `security-fast`, preflight admits at most two optional rows below the 45-row hosted limit. Every other configurable `ci.yml` lane stays hosted in hybrid, including the remaining lint/check rows, docs, and Python skills. Separate Opengrep workflows remain GitHub-hosted.

仅调度插件 SDK API 报告请求 32 级。最近的 8 类作业暴露了两个 CPU 和大约 8 GiB 内存，低于并行渲染层。托管报告尝试也连续运行并超出了 20 分钟的作业预算。测量的 32 级暴露了 8 个 CPU 和大约 32 个 GiB，满足两个并发 6-GiB 渲染堆的现有 8 个 CPU/24-GiB 底线。资源保护、截止时间、托管覆盖和其他行保持不变。主要形式的资格发送保留了这份准确的 SDK 报告以及推送覆盖范围，并使用公认的跑步者后端。他们使用完整的验证层；主验证层保留用于普通的相同版本手动或计划验证。

### Android Store routing

The standalone Android Store Release job selects `boat-xlarge` when
`OPENCLAW_CI_RUNNER_BACKEND=boat`. Its 16-vCPU, 32-GiB shape applies to first
attempts and retries. Other backend modes retain
`blacksmith-8vcpu-ubuntu-2404`. Scheduled and manual releases keep their existing
canonical-main admission, protected environments, commands, and 120-minute deadline.

### Hourly plugin routing

Plugin Prerelease prepares hourly extension jobs for the repository-wide Boat
backend. Only file-bounded extension shards qualify for Boat. Mixed extension
batches use GitHub-hosted runners after observed Boat RAM and swap exhaustion; their
parallelism and file inventory are unchanged. The manifest translates the resolved physical two-CPU Blacksmith class
to `boat` (four CPUs, 8 GiB) and the four-CPU class to `boat-large` (eight CPUs,
16 GiB). Canonical scheduled first attempts use the same account start budget
as ordinary CI: at most 20 jobs per run, with daily, hourly, and minute headroom.
Missing or unavailable limits select no Boat jobs. Overflow uses
`ubuntu-24.04`; inactive matrices consume no allowance. This is a snapshot,
not an atomic reservation across concurrent workflows. Logical planner labels
and test concurrency stay unchanged. Manual dispatches and retries use
`ubuntu-24.04`; runner groups, coverage,
runtime policies, artifact identities and deadlines are unchanged.

### Boat build qualification

Live Media Runner Image and Sandbox Common Smoke are prepared to use
GitHub-hosted `ubuntu-24.04` when the repository-wide Boat backend is enabled.
Until that cutover, qualify Boat with the admitted `runner_backend=boat` dispatch
below. The utility jobs retain their 30- and 45-minute budgets and existing
triggers, permissions, and Docker commands. Other backend settings retain their
existing routes.

A maintainer can dispatch `ci.yml` with `runner_backend=boat`,
`release_gate=true`, `pull_request_number`, and `target_ref` set to the full
current same-repository PR head. The workflow branch and revision must match
that head. Existing maintainer and exact-head admission applies.

To qualify merged main, dispatch `ci.yml` from `main` with `runner_backend=boat`,
`ci_shape=main`, `validation_tier=main`, `release_gate=false`,
`release_scope=full`, `include_android=true`, and an empty `test_runtime_policy`.
Leave `pull_request_number` empty and set `target_ref` to the full SHA of the
main revision running the workflow. This route requires the canonical repository, branch
ref, matching checkout/workflow/target SHA, and a maintainer actor. It selects
scheduled-main coverage, including Bun, all platform families and full tooling,
within the existing 77-row Node cap, even for docs-only or empty change sets.
The dispatch actor supplies author provenance; both actor and starter must be
in the rollout list below to allocate Boat runners. It does not change the repository backend.

`OPENCLAW_CI_RUNNER_BACKEND=boat` uses a GitHub-hosted logical plan for ordinary CI. Only
same-repository first attempts whose source author and starter are each one of
`davemorin`, `jalehman`, `joshavant`, `steipete`, or `vincentkoc` may allocate Boat
runners. Other authors, starters, forks, and retries use GitHub-hosted runners.
Preflight reads the configured Boat organization's included start allowance and
sends at most 20 of the longest eligible Node rows to `boat-large` or
`boat-xlarge`. Each runtime row consumes one start. These rows retain the hosted
plan's memory floor and use at most four CPUs. Checks, builds, smaller Node rows,
the prepared-workspace proof, and overflow use GitHub-hosted runners. Missing
credentials, unreadable limits or exhausted headroom select zero Boat rows. Explicit qualification dispatches retain their full
Boat route. See [Boat start admission](/ci/capacity#boat-start-admission).
Source author still means the PR creator or push commit author; an owner merging
a contributor commit does not change that provenance. Scheduled and ordinary
manual runs with no source author stay hosted. A maintainer qualification
dispatch retains exact-head admission and checks the target PR author (or the
validated main dispatch actor) as well as the starter.

Boat's account-level public-CI allowlist is a separate admission layer. This
workflow rollout admits only the five human owners above; it does not admit
bot-authored or bot-started ordinary CI.

Final Linux jobs map the Blacksmith 4/8-class to `boat`, 16-class to `boat-large`,
and 32-class to `boat-xlarge`. Node jobs retain their logical 2/4/8-CPU budgets;
group memory floors can select a larger physical runner without increasing those
budgets. Rows that prepare the real worker compiler use at least `boat-large`
(8 CPUs, 16 GiB), retaining their logical CPU budget. The selected board-store job requires 28 GiB and uses `boat-xlarge` with
a 4-CPU budget. Baseline ratchets use the 16-GiB `boat-large` class. Actual RAM
still gates overlap and memory-qualified workers. Node test children drop the
inherited read/search capability so ordinary Unix permission checks apply.
Android uses `boat-large`; its compact and main-PR test profiles retain their
logical two-CPU budget. Full core lint uses five separate stripes with a 25-minute
job timeout on the first Boat attempt, including setup. Other backends and hosted
retries retain 15 minutes. Aside from the prepared-workspace exception below,
Node packing, groups, timing identities, explicit workers, heaps, native providers,
and release runner groups are unchanged. The
build retains its 35-minute Boat budget.

The prepared-workspace startup test runs in its own GitHub-hosted `ubuntu-24.04`
row in Boat mode. Other files retain their Boat placement. The hosted row bypasses
release runner groups and keeps its two-worker limit, preparation, and original
job deadline; the test's 30-second child limit is unchanged.

Boat uses store-only dependency setup. Scheduled cache warmers stay on hosted
Ubuntu and retain the existing hosted namespace; a cache miss is valid. The
former build and named Node-row pilots are replaced by this general route.
Failed-job-only retries retain their emitted plan but execute on hosted runners
without the Boat CPU cap. Mixed ordinary runs retain the existing hybrid retry
route. Rerunning all jobs creates a new GitHub-hosted plan.

### Scheduled Android CodeQL routing

Android Critical Security uses `boat-xlarge` for scheduled runs on canonical
`openclaw/openclaw` main when `OPENCLAW_CI_RUNNER_BACKEND=boat`, including retries.
Manual dispatches, other refs, and other backend modes retain
`blacksmith-8vcpu-ubuntu-2404`. The CodeQL configuration, security permissions,
build commands, and 45-minute deadline stay unchanged.

### <a id="runson-qualification"></a> RunsOn 资质

选择加入 `runson` 配置文件的计划源自 `hybrid`。它将三个 `core-runtime-cron-parallel-*` 子项提取到 `c8i.8xlarge` 上的一个串行作业中，该作业具有 32 个 vCPU、64 个 GiB、RAM、`ubuntu24-full-x64` 和 80 个 GB gp3 根。当前的 258 个文件 cron 库存保留了两个工作人员作业和组的上限。三个来源的铁匠工作保留了他们的其他孩子。 Hybrid 拥有共享的串行尾部拆分，并测量了九到四个工具包装，保留了子合同、工人和最后期限。 Broad-PR Node /紧凑计数在混合上为 98 /60，在 RunsOn 上为 99 /61，上限不变。未启用 NVMe、粘性磁盘、热池或测试清单更改。精确头比较分别在 396 秒、432 秒和 672 秒内通过了 Spot、Blacksmith 和 GitHub 上的 cron。两个本机工作流程仍然失败并且超过了十五分钟；请参阅 [ 测量的路由成本和剩余的资格差距](/ci/routing-costs#runson-remains-unqualified)。

存储库后端值 `runson` 仅在首次尝试上游相同存储库 PR 时才承认此路由。存储库变量在资格验证期间保持不变。维护者可以改为调度 `ci.yml`，并将 `runner_backend=runson`、`release_gate=true`、`pull_request_number` 和 `target_ref` 设置为完整的当前 PR 头 SHA。工作流分支必须是PR当前的分支和头，并且现有维护者准入必须通过。该资格在 Blacksmith 和 GitHub 上添加了两个相同的 cron 控件，具有相同的固定 Node 版本和两名工作人员上限。它们计入最终的 Node 上限（此库存为 101/130），并且不包含在正常的 PR 计划中。有资格必须选择cron测试；否则，在分配比较运行程序之前预检会失败。资格使用配置文件的正常下游放置、只读缓存准入和 lint 分区。其预检将保持托管状态，直至授权成功并计入托管预算。仅发布 lint 和最小 Node 兼容性作业仍保留在普通手动验证中。普通的手动调度和不受信任或不相关的目标不能使用此覆盖。

For a main-shaped measurement, set `ci_shape=main` with the same exact-head
PR admission and choose `runner_backend=hybrid` or `runson`. This uses push
coverage, the 70-row Node cap, daily Bun runtime, and ordinary main proof/native
selection. It omits PR extension fallback and the two cron comparison controls;
it does not add full-manual release-only work. Raw GitHub event/ref still own
trust, concurrency, cache publication and provenance. The initial preflight is
hosted and included in the measured wall. Ordinary dispatches retain
`ci_shape=default` and their existing behavior. Explicit hybrid qualification
with the default shape uses PR coverage.

RunsOn 每行使用一个不透明标签，具有唯一的 run/row 标识符：

```yaml
runs-on: runs-on=${{ github.run_id }}-${{ matrix.check_name }}/family=c8i.8xlarge/cpu=32/ram=64/spot=true/retry=false/image=ubuntu24-full-x64/volume=80gb
```

现有的 GitHub App 处理此标签路由。它不需要操作员重新登录 AWS，但过期的操作员 SSO 会话会阻止当前管理、选定的 AZ 价格和拆卸验证。公共 AWS 提要提供未经身份验证的区域 Spot 参考：`us-east-1` 中此类型的 $0.6586/小时，获取于 2026 年 9 月 22 日 06：02：13 UTC。请参阅 [ 价格来源、时间戳和测得的分配估算 ](/ci/routing-costs#runson-remains-unqualified)。没有交互式登录是资格的一部分。

当现货容量不可用时，`spot=true` 保留提供商的自动按需回退。 `retry=false` 显式禁用自动中断重新运行：本机 `retry=when-interrupted` 可以在整个失败的工作流程尝试完成后重新运行失败的作业及其相关作业两次。这种恢复并未在最初的 900 秒墙内进行测量，因此中断的资格赛可能会失败。手动重新运行保留混合托管回退，并且不建立 Spot 恢复性能。请参阅[提供商的重试合约](https://runs-on.com/docs/runners/labels/#retry)和[路由成本和资格差距](/ci/routing-costs#runson-remains-unqualified)。此选择加入路线不会造成十五分钟的中断安全索赔。

### <a id="hybrid-hosted-assignment-guard"></a> Hybrid 托管任务守卫

自动上游混合首先尝试检查最近的托管分配，然后再接受其他检查。主推直接晋级； PR 必须选择 Windows 覆盖范围和完整紧凑的 Node 计划，其中一行中至少包含 500 预测秒。承认的托管检查在 549 秒内完成，包括本机 PR 试验中的设置，在最终 Node 作业之前至少有 289 秒的时间。连续预测为入场楼层；实际设置、分配延迟和工作流程完成情况仍然需要测量。精确的计划、较短的连续行和聚合的两槽估计不符合条件。仅五个 Windows 分片不再建立旧的两分片延迟下限。仅快速范围、冻结目标、手动调度、重试和其他存储库保留其现有路由。

`scripts/lib/ci-hybrid-hosted-health.mts` 使用预检的只读操作权限。一个十秒的截止日期最多限制四个请求：过去一天内创建的最新十个主要推送运行，然后是来自最多三个新的合格运行的前一百个尝试绑定作业。服务器端日期过滤器可防止不受限制的历史记录列表忽略最近的匹配项。它仅对已知的托管作业进行采样，其唯一依赖项是预检。等待在作业创建和预检成功完成后开始，不包括依赖延迟。证据必须在三十分钟内提供；任何至少六十秒的分配等待、丢失分配的样本、格式错误的响应或 API 故障都会使新的卸载保持在 Blacksmith 上。该步骤报告原因、样本计数和最长等待时间，而不会公开请求诊断。

依赖关系、核心类型条带和运行时拓扑可以使用合格 PR 工作负载闲置范围内的可选托管容量。扩展包边界保留 Blacksmith，因为托管冷存档运行时间超过 22 分钟；他们编译的收据和依赖链接尚未跨结账根移植。准入保留了先前的边界行预留，因此此更改不会扩展其他卸载。 Main 还允许 lint 和central 类型。在 9 月 22 日的五次运行样本中，最大的独立托管检查花费了 664 秒；神器构建达到 898 秒，因此保留铁匠。这些观察取代了之前针对三十分钟主要目标所做的预测。当前的资格目标是在十五分钟内完成一次运行，包括预检、分配、设置和登机口；仅靠路线估计并不能确定这一点。普通同存储库混合预检使用托管Ubuntu；分叉和调度覆盖保留其现有路线。准入守卫现在拒绝等待 60 秒以匹配该目标； API and job deadlines remain unchanged。

这是对未来工作的录取决定。在快照之后开始的托管停顿仍然会延迟已承认的工作，并且现有的托管作业仍然处于暴露状态。检查本身可能会在飞行前增加长达十秒的时间。它永远不会更改存储库变量、迁移已排队的作业或重试失败的工作。

混合是正常的容量降级模式。如果铁匠宕机了：重新运行失败或卡住的繁重工作；它会自动登陆托管。在 Blacksmith 完全中断期间，记录是否设置了 `OPENCLAW_CI_RUNNER_BACKEND` 及其当前值，然后切换到 `github` 后备：

```bash
gh variable set OPENCLAW_CI_RUNNER_BACKEND --repo openclaw/openclaw --body github
```

The `github` override also routes Full Release Validation orchestration, npm qualification, live QA, performance, package Telegram, and OpenWebUI jobs to GitHub-hosted Ubuntu. The release runtime-pair lane deliberately has no hosted fallback. Existing explicit hosted-runner inputs remain supported. The performance and QA Lab transport workflows also select `ubuntu-24.04` in `boat` mode, preserving their runner-group overrides. Runner placement changes; coverage, artifact identities, approvals, worker limits, and timeouts do not. Already-running jobs are not moved. Keep OpenWebUI disk requirements and performance baseline hardware differences in mind when interpreting hosted results.

Hosted `ci.yml` paths use the same setup exercised by manual dispatches and fork pull requests. Fork PRs use the logical `github` check profile even when repository variables are unavailable, so broad core lint and test-type workloads retain hosted stripes instead of falling back to oversized all-in-one jobs that need trusted caches. Fork attempts plan Node shards with `github`, including when the backend variable is unavailable. Failed-job-only fork retries keep their first-attempt matrix on hosted runners, where the shard executor clamps overlapping children to one. Frozen targets opt into this event-aware profile through `hosted-runner-profile-contract-v1`; targets without the marker retain their historical workload shape. Blacksmith-only Docker and sticky-disk steps are skipped, dependency setup uses the ordinary Actions pnpm-store cache, and low-memory Android builds use separate Gradle processes. Hybrid attempt-1 Blacksmith Node and plateau lanes restore the exact workspace dependency archive from the trusted warmer. Eligibility uses the actual runner environment, so hosted lanes and retries stay on the ordinary store cache. The exact key includes the resolved Node patch, OS, architecture, and semantic dependency inputs; a different runner image safely misses and follows the existing store-install path. The Node toolchain itself is also cached through that API: Blacksmith's image tracks an older runner-images snapshot whose toolcache Node patches (measured 2026-08-16: 20.20.0, 22.22.0, 24.13.0) sit just under this repo's `engines` floor, so every job otherwise re-downloads Node from nodejs.org. Restores are prefix-keyed and saves carry the resolved patch, because an exact-key hit suppresses the post-job save and would pin the first payload forever once the floor advanced past it. A restored payload below the floor is rejected, pruned, and replaced. Vitest transform and Node compile caches still use the upstream Actions cache API; their Linux-only `runner.os != 'Windows'` conditions do not exclude Blacksmith labels, and the trusted warmer alone publishes each backend-local protected seed. The warmer's selected runner route determines whether that publication reaches Blacksmith's cache or GitHub's cache. Core oxlint keeps five fixed hosted stripes with one lint thread per process. The large agents, Gateway, infrastructure, and UI targets run in separate processes within their assigned stripe so native semantic caches are released before neighboring targets run. This isolation applies to explicit core-stripe invocations. Automatic full lint, including the published Git updater preflight, retains its original five aggregated core Programs even when CI environment variables are inherited. Ordinary non-frozen hybrid push/PR runs group stripes 1+2 and 3+4+5 sequentially across two jobs. Eligible first attempts and admitted qualification dispatches use the Blacksmith 16-class for both packed rows; hosted assignment placed them on the measured critical path. The first row took 621 seconds on the 8-class, including 568 seconds of lint; the second later exceeded its 15-minute job limit while running stripes 3, 4, and 5. Both retain four actual CPUs and the existing memory policy for larger bounded checks. Other admitted unpaired stripes use the 8-class. The aggregate gate follows the critical-control routing above: ordinary same-repository hybrid runs use hosted Ubuntu, while forks stay hosted and existing dispatch, qualification, release and other backend overrides remain. The available GitHub override, retries, ordinary manual dispatches, and other repositories retain hosted routing. A failing stripe stops its row. The `github` profile, frozen targets, manual dispatches, and release gates retain five jobs; GitHub plugin stripes keep their existing owners. Plugin lint ownership is described below; script lint and optional UI and format checks stay in the existing `check-lint` row. Extension type-aware lint discovers `extensions/tsconfig.json` for plugin tests and helpers, retaining imported dependencies and shared ambient declarations without adding unrelated core/UI/package source roots. Plugin production files keep their existing package-boundary projects. Eligible core-source and test changes in pull requests reuse the local changed-check selector. On current targets with stripe support on `github` or `hybrid`, each of the five `check-test-types-core-*` rows validates the complete core graph boundary, then compiles the changed tests' consuming graphs that belong to its assigned stripe. Stripe membership is assigned before narrowing, so empty intersections stay empty and the union preserves every selected consumer. Ambiguous compiler ownership or a removed test selects every registered core test graph across those same five stripes. The additional-boundary lane transfers its core graph check to these required type rows, and `check-test-types` owns only the extensions/root/scripts tail. Full runs use the same five stripes without consumer narrowing. Frozen targets retain two paired rows for stripes 1+2 and 3+4, with stripe 5 in the central row. Targets without stripe support and the all-Blacksmith profile keep the full central path. Each core type row preserves at most two concurrent compiler children and one builder per child. Core checks retain the standalone resource policy; the remaining type commands retain their existing environment. A failed boundary or compiler stops its row before another command starts.

The `agents-sessions` graph owns root `src/agents/session-*.test.ts(x)` tests and the complete `src/agents/sessions/`, `src/agents/session-maintenance/`, `src/agents/subagents/`, and `src/config/sessions/` test subtrees, keeping session runtime, recovery, subagent, and storage tests together. The `agents-tools` graph also owns shell/tool tests, nested sandbox tests, managed-worktree tests, and the complete security and secrets test subtrees. The `agents-other` graph owns the remaining nested agents test subtrees and every root-level model catalog, selection, fallback, and auth test (`src/agents/model-*.test.ts(x)`), plus a few listed root-level prepared-runtime and workspace tests; `agents-root` keeps the remaining root-level agents tests. The `config-cli` graph owns configuration, hook, and CLI tests except the separately owned session, daemon, cron, program, and update subtrees. The `cli-update` graph owns `src/cli/update-cli/` and root `src/cli/update*.test.ts(x)` tests; `commands` owns `src/cli/program/`. Root-level Gateway session tests belong to `gateway-root`; `gateway-server` owns root-level `server*.test.ts(x)` tests and the complete `src/gateway/server/` test subtree. The `gateway-methods` graph owns `src/gateway/server-methods/`; `gateway-other` owns `src/gateway/worker-environments/`, the node-side `src/node-host/` and `src/worker/` test subtrees, and the remaining nested Gateway tests. The `infra` graph owns infrastructure and media tests; `state-logging` owns audit, state, logging, and shared tests plus the root-level `src/infra/sqlite-*` and `src/infra/state-migrations*` tests. The `plugin-sdk` graph owns the complete `src/plugin-sdk/` and `src/channels/` test subtrees; `messaging` owns auto-reply and outbound infrastructure tests. The `services-cron` graph owns cron CLI (the nested `src/cli/cron-cli/` tests and root `src/cli/cron*.test.ts(x)` tests) and cron tests; `services` owns daemon CLI, daemon, process, system-agent, skills, and infrastructure update tests. New graph splits are appended to the shared registry so existing stripe assignments stay stable. The core-test boundary guard requires every test root exactly once across the registered graphs and reports graphs above 720 roots; the root budget fails local checks and is a warning in GitHub Actions. The inventory regression test warns at the same limit so a rebalance gets scheduled. The graphs keep their existing stripe assignments and compiler concurrency; moved tests follow their new graph's stripe. Changed-test selection still checks every consuming graph.

`ui-e2e-chat` 图拥有根级 `ui/src/e2e/chat*.test.ts(x)` 测试。 `ui-e2e` 图保留了其他 UI、E2E 测试和 `ui/src/test-helpers/control-ui-e2e*.test.ts(x)` harness测试。两者都保留 UI 引导程序和 Solid JSX 编译器设置。新图被附加到规范注册表中，保留现有的条带分配和五个 CI 类型检查行。

Android [admits up to four rows concurrently](/ci/scope-and-routing/job-budgets#android-matrix) on every runner route. Android Play and ThirdParty rows run their unit tests. In the normal four-row tier, Wear also owns third-party app lint, while the Kotlin-lint row owns Play app and Wear-shared lint. Every row keeps separate, sequential Gradle processes and shares one UTC build timestamp through the existing `openclawBuildTimestamp` property when it has multiple native invocations, avoiding `BuildConfig` regeneration solely because a later command starts. Phone test classes on Blacksmith run in at most four isolated JVMs, bounded by available processors, with the existing 1 GiB heap per JVM. Each JVM receives its share of the available processors so its GC and internal pools do not multiply the runner CPU budget. Classes remain sequential within each JVM; hosted tests keep one JVM. Full manual and historical compatibility task inventories are unchanged.

任务范围的 Blacksmith 粘性磁盘在依赖项更改时保留 Gradle 用户主目录。 Gradle 拥有内容寻址失效以及未使用的缓存和包装器分发的定期过期；当依赖指纹发生变化时，CI 不会删除温暖的家。受保护的推送仍然是唯一的快照写入者，而拉取请求则消耗只读克隆。依赖关系解析保持在线状态，因此更改的依赖关系或冷快照可以填充丢失的工件。

在少于 24 个 GiB RAM 的主机上，串行插件 lint 运行默认使用八个目录块。自动 Linux CI 使用 16 个目录块，具有至少 4 个 CPU 和 15 GiB 已验证的物理和 cgroup 内存容量，包括祖先限制。未知或较小的容量、本地运行、Windows、显式插件条带和显式串行选择保留八个目录块。这会分摊重复的类型图启动，同时覆盖每个插件和根源文件。在 Windows 之外，显式全速或并行覆盖会保留之前的未分割工作负载。 Windows 块大小覆盖仅保留 Windows-。 Lint 仅准备 SDK 声明树；单独的包 TypeScript 边界检查仍然准备 SDK 和插件声明。

对于使用 `github` 配置文件的当前目标，插件 lint 块遵循六个现有作业的固定分割。五个 core-lint 作业中的每一个都运行其核心程序，然后运行其插件块； `check-lint` 拥有第六条带、脚本 lint 和格式。当前的混合目标使用三个托管的扩展 lint 行来完成完整的 lint 计划，保留两个打包的 core-lint 作业并保留脚本、可选的 UI 检查以及 `check-lint` 中的格式。相同的八目录块由现有的条带选择器重新分配，并保持单独的串行进程；每行在其块之前准备一次 SDK。这消除了三个签出、依赖项设置和 SDK 准备调用，而无需添加生产者作业或更改 SDK 编译器预算。有针对性的皮棉选择保留其现有的六条纹所有权。当安装的规划器回退到完成 lint 时，它会将减少的行数报告给现有的故障观察器；其六排的飞行前预订仍然保守。这避免了向最重的核心条带添加声明准备。每个扩展条带都使用现有的八个目录块、一个 lint 线程和串行语义程序。恢复的边界工件仍然通过现有的内容新鲜度检查；错过或更改输入会重建它们。 Preflight 在未更改的托管准入限制内计算其选定的行；任何新的负担得起的卸载都会移动现有的选定工作并且不会增加覆盖范围。冻结的混合目标、Blacksmith、发布门和没有扩展条带支持的历史目标保留其现有的插件 lint 所有权。

紧凑型 Node 规划器保留独立的 Blacksmith 和标准 4 核托管计时所有权。 `github` 配置文件和串行 `hybrid` 作业允许每个作业 210 预测秒，包括共享运行时准备。符合条件的普通混合垃圾箱使用以下更大的铁匠容量政策；文件分区、进程信封和显式工作引脚保持不变。 GitHub 仅将 1.6x 中值缩放后备应用于未测量的组。混合使用首次尝试 Blacksmith 估计和托管重试估计中较慢的一个（相对于不变的 150 秒上限）来划分组。这可以防止更快的重试估计导致缓慢的第一次尝试不可分割。其尝试 1 打包将现有的 0.87 规模应用于 Blacksmith 估计，并使用冷启动提示之前提交的测量结果。这些校准的预测与记录的包装器壁时间保持分离。改装可以在不改变跑步者政策的情况下改变紧凑型作业的数量和构成。直接采样提示涵盖了 doctor 和 cron-service 异常值。在混合中，未测量的 `agentic-gateway-core-3` 尾部在适用的串行或并行准入预算内保留其 140 秒回退。

包含 `test/scripts/write-unified-entry-dts.test.ts` 的混合紧凑作业在打包后请求 `blacksmith-32vcpu-ubuntu-2404`。在 [run 35186413697](https://github.com/openclaw/openclaw/actions/runs/35186413697/job/105089529454) 中，未更改的 120 秒缓存和冷输出测试在 8-vCPU 类的两个 CPU 分配上花费了 168.96 秒；每个测量的编译器阶段都成功返回。此升级保留了作业名称、文件分区、两个工作线程、串行执行、编译器调用和截止日期。 GitHub 模式和混合重试保留托管路由。最终精确头 CI 必须验证较大分配的时序。

Blacksmith 配置文件将现有文件分区器重新用于三个测量的串行异常值：chat/session 控制平面测试、第三个网关核心组和基础设施 storage/state 测试。他们完整的文件清单、配置所有权、工作引脚、构建先决条件和完整的时序历史底板保持不变。代理支持仍然是一项较大的跑步者工作。在捕获的 2026 年 9 月 2 日库存中，这些例外添加了 3 个紧凑作业，而插件整合则删除了 22 个。由此产生的广义 PR 预测为 103 个 Node 工作岗位；最后测量的运行使用了 121。源库存在这些观察之间发生了变化，因此实际的 CI 必须确定最终计数和挂壁时间改进​​。

GitHub 在打开另一个锚作业之前，对两个现有箱之间的单次交换进行拉请求和推包装检查。这可以避免当一个箱达到十组限制时的搁浅时间。替换箱和新入组都必须通过原来的入场规则，包括时间、先决条件和兄弟姐妹家庭限制。拉动请求锚点放置独立于托管工具库存；铁匠计划和混合计划保留了现有的包装。

普通非Windows CI目标为8分钟； Windows 仍必须通过，但位于此延迟目标之外。 210 秒扩展打包预算是估计值，而不是作业超时或测量的工作流程结果。预检、checkout/setup、排队和实际测试墙都重要。

动态子计时绑定到配置、环境、完整的父文件清单和有序子分配。人类分片名称在日志中保持可读；包装器计时跨度使用成员资格密钥。父总计只能从一个匹配分配的每个部分重建，因此来自不同分区的部分样本无法组合。每个子项都保留当前父项估计的文件加权份额，并且匹配的子项样本可以提高该下限。 GitHub 准入使用托管测量；混合入场使用按比例缩小的铁匠测量，而任一配置文件都可能需要更广泛的共享分割。失败的样本和超时重试的样本被排除在刷新之外。

具有注册文件列表器（CLI 进程、代理支持、网关方法、运行时配置、快速隔离单元）的整体配置组拆分为文件加权托管条带。 CLI 文件权重使用来自成功主运行的串行文件边界间隔，因此最长的过程夹具与剩余文件分开，而不会过度计算并发情况。代理支持和聊天还带有相对文件权重，以区分最慢的所有者；支持锚包括三个成功的主要运行的中值案例主体总和。子进程密集型工具系列使用 16 个文件加权条带，基于运行 33364935118 中观察到的 2,412 秒串行工作。工具文件权重包括 import/setup 时间；共享运行时先决条件会向拥有其使用者的条带收取一次费用。紧凑准入对每个作业收取一次最强的先决条件（运行时间为 100 秒，私有 QA 为 104 秒，具有托管扩展回退）。混合显式文件组将其运行时使用者放在一起，并将剩余的测试工作分开；固定的构建成本不会为不需要构建的文件创建额外的条带。 GitHub 工具保留将剩余文件打包到现有的 150 秒预算中。单个包装过程适用于完整成本和现有的兄弟分离规则；以后的再平衡不会使承认的上限失效。托管子分区保留非空文件分区并重新计算每个子分区的构建所有权。不可分割的文件可能会超出目标并保留其真实的预测。

如果 GitHub 拉取请求紧凑计划超过 96 行上限，则计划程序会在应用相同的打包规则之前对托管工具尾部重新分区一次。全尺寸块保持完整；只有最后的可分割尾部被分割成现有 150 秒预算的最多一半的部分，从而允许来自不同家庭的尾部共享工作。分离器重新生成会员绑定的计时标识，并保留测量的楼层、构建成本、运行器要求、工作引脚和串行隔离。最终的96排守卫仍然拒绝不合适的方案。铁匠和混合规划不变。

当代理支持成员资格发生更改时，其本机回退将在运行 33537556582、33537739443 和 33543106647 中的完整主运行跨度 478.25、450.21 和 418.13 中保留 479 秒。托管回退仍保留 253 秒。混合保留了观察到的原生回退，而不应用旧的整体规模；匹配子样本仍然可以提高文件加权父下限。当旧的 240 文件一代不再匹配时，这将测量的 241 文件库存保留在四个混合部分中。在铁匠资料中，整个支持小组现在请求 `blacksmith-16vcpu-ubuntu-2404`；其文件、进程范围和资源衍生的工作人员限制保持不变。

Compact descriptor counts and predicted maxima vary with the committed measurements; the serial TUI PTY dist descriptor keeps its indivisible measured wall. In `github` mode compact jobs run hosted; hybrid attempt 1 uses each row's 4-vCPU, 8-vCPU, 16-vCPU or 32-vCPU Blacksmith label, while hybrid retries use hosted runners. Every fresh Control UI E2E plan for a target with the named-project contract uses twelve combined weighted shards plus one browser-extension row, across backend profiles, attempts and frozen targets. Eligible Control UI rows request the 16-class; the browser-extension row keeps the 8-class unless admitted to hosted Ubuntu by the bounded hybrid plan. Targets without the named-project contract retain the same combined Control UI command and their historical width: three shards on the Blacksmith planner profile or thirteen on hosted profiles, plus the browser-extension row. Failed-job-only reruns retain their previously emitted UI matrix, including older six-shard plans; rerunning preflight selects the current width. Two/one-worker project limits, the 25-minute timeout, max-parallel 14 and the conservative registration ceiling remain unchanged. QA Smoke uses its existing four-part plan on normal upstream hybrid first attempts, removing two repeated checkouts, dependency setups and private runtime builds. Blacksmith profiles retain four parts; GitHub profiles and freshly planned hybrid retries, manual targets and runs with missing attempt metadata retain six. Failed-job-only retries preserve the original matrix width. Hybrid first attempts use Blacksmith; GitHub mode and hybrid retries use hosted runners. All scenarios, separate channel runs, concurrency limits, stagger and deadlines remain unchanged; native timings must establish the effect on completion time. QA's planner reserves the final part's observed roughly two-minute Matrix rider before greedily assigning primary scenarios, keeping that separate run from becoming the tail. Windows uses the complete two package-script inventories as input to `scripts/lib/ci-windows-test-plan.mts`, which emits up to five disjoint whole-file rows. Current measured inputs need five rows to stay below the 420-second estimate; four predict 489 seconds each; five predict 412 seconds each. Shared project grouping reduces repeated Vitest starts, and the runtime-consuming files share one preparation row. Each row retains one project process at a time, with the runtime prerequisite prepared before readers start. Hosted Windows checks use one Vitest worker; an explicitly selected self-hosted release group retains four workers. Windows invocations explicitly enable file parallelism for their selected files. The single-file package-contract and fake-timer selections retain their own one-worker budgets. See the [worker-count measurements](https://github.com/openclaw/openclaw/pull/154261) for the prior two-row measurements and source identities. The worker-artifact fixture remains shared within its unsplit file. Historical targets without this planner retain two package-script rows. `max-parallel: 5` permits overlap; actual hosted capacity and queue time must be measured because the older two-runner capacity observation does not establish five available slots. Every backend retains the emitted inventory on `windows-2025`. Expect slower individual builds on standard 4-core hosted runners. Blacksmith's runner-registration budget is irrelevant for hosted jobs, but GitHub-hosted concurrency limits apply.

两个包脚本输入清单将小型项目放在一起：通用单元、网关、基础设施、运行时配置、媒体和 CLI 选择位于第一个清单中；快速单元、插件 SDK、共享核心和代理支持选择位于第二个。这种调整从早期的两项工作计划中删除了 8 个重复的项目流程，同时保留了所有 133 个明确目标。五行规划器通过共享项目元数据消耗它们的联合并重新组合执行，而不是将两个输入部分保留为作业边界。工具仍然可以被整个文件整除，因为它的编译器装置主导着执行；扩展包所有保留插件拥有的进程边界。 Windows 仍然证明本机路径大小写和别名、PATH/shim 解析、生成和进程树清理、计划任务服务、SQLite/file-locking 和发布行为，以及共享 CLI、包和运行时导入烟雾。

Mac Node 覆盖范围在现有跑步者标签上使用两个不相交的包脚本部分。提升生命周期、技能和剩余运行时项目共享第一部分，以便其子流程消费者重用准备好的工作人员一代；原生工件、打包和检查工具共享第二个。所有 26 个文件都保持被选中一次。聚合 `test:macos:ci` 命令运行这两个部分；具有三个部分脚本的历史目标保留三项作业，而没有部分脚本的目标保留一项完整作业。项目执行保持串行，现有的两人、CPU-clamped 三箱 Mac 夹具和两箱结账限制保持不变。在每小时运行 38823827091 中，前两部分分配在测试中花费了 247 秒和 465 秒，对同一工作输入图分别进行了 64 秒和 90 秒的编译。将其运行时使用者分组会删除第二个编译并将其他运行时项目转移到较短的行。每个 Node 设置的相同运行花费了 137-140 秒，而之前的三行基线则花费了 68-118 秒；未更改的工具文件运行速度也较慢，因此总作业时间不是分区形状的受控比较。本地每小时计时确定了最终的挂墙时间。

OpenClawKit 软件包通道为其禁用 Talk 的构建和默认特征测试套件创建了一个新的暂存目录。 SwiftPM 在启用 Talk 时重新规划和重新编译特征相关模块，同时保留该作业中的依赖性解析和检查工作。没有从早期运行中复制任何产品。 no-ElevenLabs 选择退出防护和完整的默认特征套件均保留；清理在成功、失败、取消或未选择的套件后运行。在每小时运行 38817599758 中，第二个新图在编译前在 16.9 秒内重复了 19 次依赖操作。使用一次划痕的本地仅编译重放消除了这些重复操作，并验证了在启用 Talk 的情况下重新编译的所有三个生产模块。托管已用节省来自下一个自然小时。

恢复后，恢复切换到 GitHub 回退之前记录的值。例如，使用以下命令恢复之前的 `hybrid` 设置：

```bash
gh variable set OPENCLAW_CI_RUNNER_BACKEND --repo openclaw/openclaw --body hybrid
```

仅当先前未设置变量时才删除该变量；删除选择默认的Blacksmith-first路由：

```bash
gh variable delete OPENCLAW_CI_RUNNER_BACKEND --repo openclaw/openclaw
```

`ci.yml` 不会检查 Blacksmith 或改变此变量。混合回退针对每个作业，并且仅当协调器重新运行工作流或选定的失败作业时才激活。

## <a id="related"></a> 相关内容

- [安装概览](/install)
- [发布渠道](/install/development-channels)
