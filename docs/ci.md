---
summary: "CI 作业图、范围门控、发布总罩，以及本地命令等价项"
title: "CI 流水线"
read_when:
  - "你需要了解某个 CI 作业为什么运行或未运行"
  - "你正在调试一个失败的 GitHub Actions 检查"
  - "你正在协调一次发布验证运行或重跑"
  - "你正在更改 ClawSweeper 派发或 GitHub 活动转发"
---

Blacksmith Linux x64 jobs now request their measured physical size. The planner
retains its historical profiles and timing keys: 4/8/16/32 profiles select
2/2/4/8-vCPU runners at admission, raised when a group requires more memory.
Windows, ARM, hosted routing, coverage, and concurrency remain unchanged.
See [runner allocation evidence](/ci/routing-costs#blacksmith-physical-allocation).

CI 在完整版本验证期间继续；旧版发布优先级变量不会暂停工作流准入。请参阅 [deferred CI recovery](https://github.com/openclaw/openclaw/blob/main/.agents/skills/release-openclaw-ci/SKILL.md#deferred-ci-recovery) 了解已被旧工作流程修订推迟的运行。

The protected dependency publisher rebuilds a new hosted Linux pnpm store before
saving it, preserving authenticated bootstrap archives and the full dependency
inventory. Blacksmith, macOS, and independent code warming keep their current
behavior. This prevents old packages from accumulating
through prefix restores. Hosted Linux exact keys carry a `-fresh` suffix so the
publisher replaces the old generation without waiting for a lockfile change.
The unchanged restore prefix keeps old entries available during rollout and
includes compact generations in later fallback restores. A five-pair hosted
compute replay reduced the archive from 2.24 GB to
957 MB and median extraction plus offline installation from 31.5 to 12.2 seconds.
This does not measure WAN transfer, PR completion time, or billed savings.

Gateway server tests use the same 16-file process bound in local full-suite runs
and CI config/include selections. This retires the shared worker before retained
module graphs exhaust a 16 GB runner on Bun. The CI shard keeps its original file
membership, runtime selection, and outer timing key; the project runner executes
its chunks sequentially. Native `--shard` and suite-wide state or output options
retain their single-invocation semantics.

现有的 `live-cache` 发布作业有 30 分钟的预算，用于对一个运行程序进行三个连续的 8 分钟检查：存储的缓存层、传输前缀和代理轮次前缀。请参阅 [ 提示缓存回归覆盖率 ](/help/testing/suites#prompt-cache-regression-coverage)。

原生视频烟雾覆盖使用四个提供商的四个分片。每个提供商都有 10 分钟的操作超时加上 30 秒的测试开销；每个分片都有 50 分钟的作业预算，留出 8 分钟进行设置。这些碎片使全模式视频测试处于禁用状态。

`Linux App` Linux 配套和 Windows 安装程序作业允许 105 分钟进行源暂存、打包和本机验证。他们的规范核心构建使用现有的 `OPENCLAW_DOCKER_PACKAGE_BUILD_TIMEOUT_MS` 覆盖，并有 60 分钟的余量：冷声明超出了默认的 45 分钟包期限。 Linux 运行在截止日期之前 38 分钟内完成了包裹申报，中断了后续申报阶段；此前，完整的 Windows 安装程序工作需要 78 分钟。剩余的工作预算包括依赖项安装、Rust 编译、桌面测试和安装程序打包。覆盖保留在每个源构建步骤上；发布工作流程预算和包完整性检查保持不变。

Precise PR plans can run the complete source-boundary gate first in an existing
short, serial 8-class tooling job. Both configs retain separate test processes;
the boundary reservation is 60 seconds for `bun-all` and 90 seconds for other
runtime policies, within the existing 150-second test budget.
Other runners, preparation modes, parallel jobs, and full validation keep their
standalone boundary ownership.

Hosted compact Gateway-methods groups retain the existing 96-file ceiling and
dedicated rows above 32 files even when a full dual-runtime dispatch uses the
compact PR layout. File membership, worker limits, row caps, and deadlines are
unchanged. Smaller tails and hourly main validation keep their existing packing;
these bounds do not replace fresh whole-row timing qualification.

当基于时间的分割超过 130 行矩阵上限时，广泛的 PR 保留其紧凑的选定所有者 Node 计划。请参见 [ 节点测试通道 ](/ci/scope-and-routing/node-test-lanes)。

代理身份验证存储准入和配置的模型所有者更改显式选择网关代理配置准备套件。它的惰性启动路径对于有界导入图来说并不完全可见；所有者手表保留重叠覆盖范围。

PR Node plans also select the QA scenario catalog's reference check when a
changed path is absent from the checkout, including the removed side of a rename.
This catches stale YAML code references without selecting the full QA smoke lane.
Removed UI test paths also select the UI runtime inventory check so its literal
Node-driven browser list cannot silently retain deleted tests. Both checks use
the existing bounded Node planner and leave native and real-Gateway tiers unchanged.

Added tests outside the ordinary suite roots select the full-suite ownership
inventory, including rename destinations. The policy watch uses the PR base
to distinguish additions from existing-file edits, which add no inventory work.
See [selection and routing](/ci/scope-and-routing/selection) for the scope.

Gateway close and run-shutdown owner changes likewise select the Gateway
detached-execution shutdown and late-admission suites. `server.close()` reaches
those owners through the kernel's lazy shutdown runtime, beyond the bounded
import graph.

此页是一个索引。 CI 共九页，每个读者作业一页。打开与您的任务匹配的页面。

Storage-engine PRs, scheduled main runs, and manual CI validations include six PostgreSQL 17
[conformance shards](/help/testing/suites#postgresql-conformance), required by the CI gate when selected.
They run in parallel with separate databases and unchanged three-worker test limits,
with a 30-minute job budget each. The conformance runner models sequential configuration processes, three parallel file
workers within each process, and the shared runtime preparation paid by each job.
Committed `config/postgres-conformance-timings.json` measurements price file work,
configuration startup, and preparation; they never select the test inventory.
Cold file scheduling follows Vitest's file-size order. The allocator minimizes
predicted tail time, then total work, so preparation consumers can share one job.
The PR-only PostgreSQL 16 Gateway cron smoke runs in its own row, in parallel
with the six PostgreSQL 17 shards. It does not affect their assignment.
Unknown targets retain a default weight. Inspect any assignment with
`--shard 1/6 --list` (through `6/6`). Refresh measurements from successful natural
runs as the suite changes. The latest two file samples track recent workload
changes; configuration and preparation costs use observed medians. These are
estimates, including inferred import/hook costs from verbose logs, not exact
per-file profiler measurements. Refresh weights when adding expensive files:
the unknown-target default preserves coverage but can underestimate their cost
enough to unbalance a shard. Rebalancing adds no jobs or per-job setup.
The combined inventory matches the local full suite; a failure in one shard leaves
the others running and fails the aggregate gate.

The PostgreSQL Scheduled Qualification workflow (`postgres-conformance-weekly.yml`) runs
the same conformance inventory in four shards on main with digest-pinned images: PostgreSQL 17 daily
at 07:17 UTC, and PostgreSQL 16 and 18 every Monday at 06:43 UTC. Manual dispatch accepts
`versions=all` (the default), `pg16`, `pg17`, or `pg18`. PostgreSQL 17 uses the same image
pin as PR CI. The daily run adds four hosted jobs; Monday's weekly run retains eight jobs. All runs use the same
measured shard allocator with a 50-minute job budget and at most four jobs running at once.
PR CI keeps its existing path selection and uses six PostgreSQL 17 shards.
All versions start with `max_locks_per_transaction=512` for the conformance workload.
Scheduled failures are visible in Actions through the workflow's failed jobs, with no additional notifications;
the PR failure classifier continues to compare against hourly main CI's matching PostgreSQL 17 jobs.

完全混合扩展 lint 将相同的标准块打包到三个现有行中，在每行中共享设置和 SDK 准备工作。定向计划和冻结航线保留现有布局；请参阅 [runner 配置文件](/ci/runners#runner-backend-modes)。

完全混合 PR 检查与核心 lint stripe 1 共享中央格式和脚本 lint（当这些是完整的中央命令清单时）。现有的 16 级运行程序在 15 分钟期限内按顺序执行它们，从而删除了一次签出和依赖设置。附加的中央检查、目标核心条带和没有其他所需检查行的计划保留其单独的 lint 作业。中央 lint 在核心 lint 失败后仍然运行，并且如果失败则共享作业也会失败。

默认分叉首先尝试在 Blacksmith16 上运行现有的核心 lint 条带，保留相同的核心和扩展块分配以及仅恢复缓存。重试和 GitHub 覆盖保持托管状态；请参阅 [ 跑步者放置位置 ](/ci/runners#runners)。

[自动化准入](/ci/scheduled-workflows#comment-automation)在运行器分配和并发之前过滤已知的无操作事件，从而在GitHub-托管运行器上保持自动化。

PR 作业和独立检查在失败后运行直至完成，包括分叉和重试。设置、规划、构建依赖项、取消和看门狗截止日期仍然会阻止无法安全进行的工作。因此，失败的跑步需要更长的时间并占用跑步者更多的时间；成功的运行会保留相同的选定检查、作业名称和并发性。 `pr-failure-report` 将每个失败或超时作业与最新完成的计划主 CI 运行进行比较，并发布 **pre-existing**、**new**，或**unknown** 的摘要分类和 `openclaw/ci-gate`，具有机器可读的 JSON 输出。当 GitHub 仅报告成功或跳过的先决条件时，报告器会记录没有失败需要分类，而无需枚举作业页面。 CI 闸门仍会检查选定的通道并拒绝意外跳过。原因识别匹配的签名或仅职位名称匹配。现有的已知主红津贴和入场结果保持不变。检测到的构建验证程序或 lint 模式范围差异为 **unknown**；其他原因表明未对所选范围进行比较。请参阅 [ 作业排序和故障报告](/ci/pipeline#fail-fast-order)。

Add `ci:full` before a PR run to select every `checks-ui` unit shard, all
`checks-ui-e2e` shards (Control UI and browser extension), and every
`checks-ui-e2e-real-gateway` shard. These use the same UI inventories and shard
budgets as scheduled `main` CI, including the release-only exclusions. Editing
a release-only test selects that test; full manual/release runs retain the
complete inventory, including desktop resize proof. Unlabeled PRs keep
change-selected UI coverage; the label does not expand unrelated platform lanes.

Current UI unit/browser CI retains up to three native shards with three workers each.
Partial PR unit selections target three files per row to avoid repeated setup.
Full UI owners and manual validation retain their existing shard layout,
complete discovery, runtime ownership, and first-shard WebKit selection.
Full-inventory two-shard trials did not reduce measured runner minutes and exceeded the
critical-path budget.

Compact mocked Control UI E2E uses nine 16-class jobs with four workers each,
matching the four observed CPUs per runner. Six shards reached the 20-minute test
step on hosted AMD EPYC 7763 runners, which run about 1.36 times slower than plan;
nine leave margin.
Private source-server projects stay serial. The conditional browser-extension
row, noncompact plans, and real-Gateway worker limits retain their existing rules.
The Mantis chat recording runs in its dedicated evidence workflow and full release
validation, or when its test changes; routine CI keeps the equivalent chat lifecycle
assertions without recording the same scenario again.
Sidebar cached-row parity screenshots and JSON require `OPENCLAW_CAPTURE_UI_PROOF=1`;
the parity assertions still run during routine CI.
Browser suites that only exercise the rendered UI borrow the invocation's
production bundle. Private source servers are reserved for source-module
interception, custom build identities, or development-server contracts.

The mocked Control UI sharder keeps four measured source fixtures that need
compiled subprocesses together in one existing shard. Their combined timing
weight participates in normal packing, so preparation is shared without adding
jobs or changing test selection, isolation, or worker limits. The group is an
explicit scheduling hint; a new subprocess borrower can add preparation to
another shard until the measured group is refreshed.

UI fixtures import pure protocol constants and data builders directly, so mocked
browser cases do not load backend stores or Gateway policy. The shared E2E
cleanup hook reads the canonical admission state through its thin state module;
policy and logging remain owned by the Gateway admission module.

When artifact reuse is enabled, service-worker-update and phone stale-build
fixtures run in `build-artifacts`. Each copies
the verified production UI artifact and refreshes its own build identity before
serving it. Local, compatibility, and frozen targets
retain their ordinary preparation path.

Real protocol-mismatch recovery runs in the prebuilt real-Gateway pool, sharing
that job's Gateway and current UI artifacts while retaining its incompatible
protocol UI build. It no longer makes a mocked browser shard prepare a Gateway.
Isolated child-Gateway fixtures share the existing two-worker parallel pool;
in-process global Gateway fixtures remain serial. Both parallel phases start
their longest measured files first without crossing the serial phase barrier.

The exact Doctor plugin-index and SQLite sessions/transcripts built-CLI proofs
use the runtime-only compiled-worker registry. The local TUI file does the same
when its existing built-CLI mode is enabled; source TUI and broad, mixed, or
custom selections retain the full registry.

Packed Node groups also share the runtime-only registry when every group has
one known configuration and only explicitly qualified files. This includes
the Gateway client callsite guard, Codex abort settlement, and native search
authority proofs, plus the synthetic CI timing-refitter tooling suite. Parent
and child resolve the same include-file selection;
broad or mixed selections, extra Vitest arguments, and groups requiring a build
retain the full registry. Test inventory, process isolation, and artifact
verification are unchanged.

When the artifact producer selects both channels and core support checks with
matching compiler heap options, they share one full compiled-worker generation.
Both test commands still run concurrently with their original configurations,
worker limits, and separate transform caches. The generation remains owned until
both commands finish; either failure fails the producer without canceling its
sibling. Single selections, differing compiler heap options, and older targets
without the shared runner retain their independent commands. Changes to the shared
runner select both checks in the artifact producer on current targets, while the
changed Node plan defers its boundary coverage to that producer. This opt-in does
not enable unrelated proof-tier checks.

Full and runtime-only compiled workers reserve separate live/cache slots, so
runtime checks cannot replace a retained full generation. Control UI E2E rows
compile workers locally: bundled Settings preparation can change their installed
namespace after the source-only seed was captured. Do not restore that seed
until reuse is qualified against the prepared UI topology. Worker-cache identity
ignores the compiler's heap ceiling while preserving other Node options; the
warmer and test job keep their own memory limits.

The protected warmer keeps its prebuild full seed for source-only Node shards and publishes the full
generation already prepared by postbuild collection separately. Only selected
source verifiers in the artifact producer restore that postbuild seed, keyed by
the existing Node toolchain identity. A missing archive keeps their uncached path;
an input, topology, runtime, or exact-output-path mismatch still compiles fresh.
The producer creates no shared cache archive.

Real-Gateway UI shards have a 30-minute whole-job budget on the normal Blacksmith
path. Successful 16-class jobs reached 19:04, leaving too little margin under the
former 20-minute limit. Hosted and retry paths retain their 40-minute budget;
runner size, worker count, shard split, and individual test deadlines are unchanged.
Current targets overlap desktop transport proof with the one-worker serial UI
phase. The planner balances serial files across the two existing runners; each
runner keeps those files serial and joins cleanup before qualified fixtures use
its existing two-worker ceiling. The serial and qualified phases share one prepared
worker generation when both run; the desktop carrier keeps its separate lifecycle,
and the shared generation is disposed only after both borrowers join. One-worker
overrides, desktop-only selections, and frozen targets retain sequential execution.

第一跳兼容性使用 3,200 秒容器预算和 3,500 秒通道预算，基于具有慢速主机余量的托管 4-vCPU 测量。发布自我升级作业在 npm 限制为 5 时为第一跳通道权重为 2，最多同时接纳两个。它允许 210 分钟进行三波六源版本、幸存者和设置。经过身份验证的更新重新启动使用 3,420 秒容器预算、62 分钟通道预算和特定于通道的 1,500 秒命令超时。其专用恢复块允许 75 分钟；剩余的 OpenAI 包块允许 60 分钟。请参阅 [release-path chunks](/ci/release-validation/install-smoke-and-docker-e2e#release-path-chunks)。

对于已发布的升级回归门，请参阅 [ 选择和路由](/ci/scope-and-routing#scope-and-routing)、[runner 预算](/ci/capacity#runner-registration-budget) 和 [ 包验收基线](/ci/release-validation#suite-profiles)。每周验证列在 [Update Migration](/ci/scheduled-workflows#update-migration) 下。

Main-tier and selected manual/release CI run the [published-driver update cell](/ci/scope-and-routing/selection#published-driver-update-cell). One GitHub-hosted Linux job runs the latest stable npm updater against the candidate package with two synthetic agents. The Docker cell retains its twenty-minute budget, followed by a fifteen-minute native systemd survivor step using the same candidate and published `2026.10.9`. Both results are included in `openclaw/ci-gate`; the broader main/release Docker survivor remains separate.

Relevant update, state, update CLI, daemon/launcher, and survivor-harness PRs
also select `release-update-survivor` in the existing Docker seed job.
It adds one source-built successor and two serial Linux npm updates: a
committed schema migration and a crash after migration with rollback.
Schema-changing selections also retain the isolated downgrade leg.
The lane has a 55-minute total budget; each container keeps its 20-minute
limit. No new job, matrix row, runner class, or concurrency slot is added.
An update-only PR can newly select the existing Docker seed job (at most one
additional runner registration per run). The 21-PR burst envelope adds at
most 21 registrations to the existing 5,110 estimate: 5,131 remains below
the 6,000 operating target for the current 10,000-registration bucket.
Full Package Acceptance retains this lane separately; normal manual CI keeps
its existing six-lane seed profile and 115-minute job budget.
On failure, named artifacts retain the trial, latest 20 update rows, readiness
and schema observations, and the last 64 KiB of the combined foreground
Gateway/launcher journal. Environment dumps remain excluded.
After the healthy case commits, `backward-read.json` reports whether the retained
old build can open an online SQLite backup of the new shared-state schema.
The probe uses a fresh home/config, its own port, and bounded child processes;
it never opens the live candidate state. Its `readable`, `refused`, or `unproven`
result is observational and does not gate the update lane.

Schema-version or production migration changes also select a pre-ready
downgrade check. T is built from the PR fork point; T+1 reuses the tested
merge-tree package. Both source SHAs are recorded. T's own Gateway writers
seed shared cron and agent session/history data. The candidate is killed at
its Gateway listen barrier, and copied stores are inspected before rollback.
Advanced stores must have committed target schemas; lazy stores that did not
advance are recorded as untouched. The projection restores T's config preimage
and raised-floor SQLite stores only, retaining other database bytes, then runs
T's authenticated read smoke. Compatibility is report-only until the
source-provenanced reader-floor contract is present; setup and store-integrity
failures always fail. This adds one previous-source build only for selected
schema/migration diffs, with no new runner or matrix row.

Full `main` CI and cache warming are [hourly by default](/ci/scheduled-workflows#hourly-main-ci); `OPENCLAW_CI_ON_PUSH=true` restores their existing per-push admission. CodeQL, Workflow Sanity, and CI's `security-fast` keep their existing main-push scopes. On every main push, `security-fast` also runs the direct-stop cleanup process contract and production lint-suppression inventory on both Node and pinned Bun, independently of changed paths. These two regressions reuse its dependency setup and collect all four results before failing; hourly main CI retains their existing owners. Docs-only `main` pushes still skip the CI workflow and push-triggered cache warming. The cache warmer publishes dependencies independently of long builds and maintains a bounded hosted seed in hybrid mode. Every admitted upstream `main` run exercises one published-driver × candidate Docker upgrade; ordinary manual/release validation adds the other five Docker seed lanes. QA Smoke, real-Gateway browser checks, and named process proofs retain their selected `main` coverage and manual/release validation. Pull requests and exact-head PR fallback dispatches run static correctness gates, owner-bounded tests, transitive import consumers, protected regressions, and a six-file runtime smoke set. Node rows target at most 150 estimated test seconds. Single files and indivisible standard groups can exceed that target; setup, builds, and queues are separate from test time. Node shards selecting sandbox container E2E cases prepare the Docker sandbox image when the runner does not already have it. Missing or unbounded runtime selection fails preflight instead of falling back to every test. Windows, browser, Docker, QA Smoke, packaging, contract, and extension families opt in through their existing owners; individual built-process proofs have independent owner flags. Full static fallback does not widen them. The [PR-exempt integration tier](/ci/scope-and-routing/node-test-lanes) retains measured slow tests in hourly `main` and Full Release Validation, with PR opt-in when their tests or subjects change. The existing Plugin Prerelease workflow owns complete extension runtime coverage hourly and in Full Release Validation; normal CI selects affected extension owners on PRs. Windows retains its complete inventory across five measured file shards on hourly main and ordinary manual/release validation; Windows-owner PRs retain that complete inventory.

Hourly iOS retains `ios-build (tests)` with Rust, voice, native Access, and focused lifecycle coverage. Successful current iOS builds run SwiftLint and SwiftFormat once through their required Xcode prebuild phases; a standalone fallback retains both checks after failed or skipped builds and for historical or frozen targets. Debug builds select their simulator before compiling, overlap its boot and SimSlim preparation with compilation, and join preparation before either focused simulator test group. Preparation failures or a timed-out join fail the job with its log; test selection and build settings stay unchanged. Current smoke builds prepare testing products once with `build-for-testing`; the voice cleanup and lifecycle groups separately reuse those products with `test-without-building`. Historical targets and other phases retain their existing build actions. Managed attachment UI/export, Watch operation, and Watch delivery UI suites retain every assertion in full manual/release validation. Main-tier simulator builds use the native architecture without indexing or verbose test diagnostics; logs and xcresult bundles remain available. A coalesced scheduled iOS cancellation can leave `openclaw/ci-gate` green with a notice delegating iOS proof to a later scheduled job; it does not validate the canceled revision, and the workflow can still be canceled. Genuine failures remain red. Screenshot capture runs for its own changed inputs and full manual/release validation. See [scope selection](/ci/scope-and-routing/selection) and [capacity](/ci/capacity#owner-path-and-release-coverage) for the coverage trade-off.

iOS Store Release reuses its locked Fastlane gems through `ruby/setup-ruby`'s
Bundler cache for trusted `main` upload jobs. The action keys gems by runner
OS and architecture, Ruby, bundle configuration, and the lockfile; it still runs
a frozen install on a hit and installs normally on a miss or cache-transfer
failure. Generated Bundler configuration stays in the runner's temporary
directory, and its absolute gem path lets the detached release worktree reuse
the installed bundle without copying gems or dirtying the source checkout. Both mobile
release entry points separately log elapsed time for the clean-checkout check
and the current-main fetch, including failed checks, without logging arguments
or credentials.

For a non-publishing notes/archive contention comparison, run
`node scripts/bench-ios-release-note-overlap.mjs --root CLEAN_SOURCE --plan PLAN.json --output IGNORED_DIR --samples 5`
with `OPENAI_API_KEY` available. The plan schema is documented in the helper;
freeze the source SHA and release identity before running. After warming the
archive and notes generator, it interleaves warm serial and overlapping samples
using the same generated inputs and isolated compilation caches. Each archive
starts with fresh DerivedData while retaining compilation replay and package
download caches to model a fresh release runner with restored caches. Results include timings, task counts, compilation replay
hits/misses, and resource samples. Archives are unsigned: this does not validate
signing, export, upload, or hosted-runner performance.

Store and TestFlight archives share an optional Xcode compilation cache, separated
by Xcode build, runner OS, and architecture. The release job restores the latest
matching compiler storage and saves an immutable run-specific snapshot after a
successful release. Each transfer has a three-minute limit and cannot fail the
release. Compiler input hashes own invalidation across source changes; signed
products and DerivedData are never saved in this cache. Existing clean archive,
signing, export, and IPA validation remain required.

Current iOS builds restore three independent input caches: verified Mermaid assets, SwiftPM source packages and binary artifacts, and the Watch RTC Cargo registry and compiled simulator library. Only trusted `main` push and scheduled runs save them; PRs restore only. Frozen targets retain their original cold path. Mermaid validates source and output hashes before copying resources. Its key covers the renderer's complete locked dependency graph, including workspace sources and optional build dependencies, so unrelated root dependency upgrades reuse the assets. SwiftPM downloads use `apps/ios/build/SourcePackages`, shared with screenshot capture through the same exact cache key and Xcode's `-clonedSourcePackagesDirPath` option. Keys cover Xcode, package manifests, and available `Package.resolved` files; automatic resolution remains enabled (the generated iOS project currently has no tracked lockfile). Watch keys cover Xcode, architecture, target mappings, the pinned Rust toolchain, lockfile, crate sources, and iOS build settings; restores first try the exact key, then fall back to the same OS, architecture, and Xcode prefix so unrelated iOS project edits can reuse existing slices. The build phase verifies the library checksum and input fingerprint before reuse, and otherwise runs the locked Cargo build. Caching the finished slice avoids rebuilding the Rust standard library when a fresh runner installs `rust-src` with new timestamps. The hourly Watch engine test shares registry downloads, while its host Debug products stay out of the simulator Release cache.

当前的 iOS 调试在 Xcode 执行周围立即构建日志 CPU 计数、内存、机器模型、启动的模拟器和时间戳。只读硬件和模拟器检查各有五秒的限制；不可用的诊断不会阻止构建。这些标记将模拟器查询延迟与 Xcode 启动、包解析和编译区分开来。

共享 OpenClawKit 外围设备扫描可恢复由可信主 CI 发布的相同经过验证的 Watch RTC 库，而不保存缓存。两个 Apple 消费者都在单独的定时步骤中构建完整的索引，并将流输出保留为消费者工件中的 `build.log`。 iOS 使用新的运行拥有的索引；外围设备分析该精确索引而无需重建。扫描范围和共享死代码交集保持不变。缓存未命中会保留锁定的 Cargo 版本。

iOS screenshot capture, release qualification, Store Release, and its screenshot-only operation use [larger hosted capacity](/ci/runners). Screenshot capture uses stock simulators and creates and cleans up one at a time. Before creating each device, it requires ten continuous seconds with at least 30% idle host CPU, using qualification's existing five-minute headroom deadline. A host that stays busy fails before the next simulator starts; boots and captures are not retried. The screenshot-only operation can validate a selected branch without signing or uploading a release. Debug screenshot fixtures temporarily record Mermaid renderer phases, elapsed times, cancellation, fixed failure categories, and numeric WebKit error codes in `mermaid-renderer.log`. Document identifiers correlate these events with bundled-resource response, data, and completion callbacks, using fixed resource categories and byte counts. The JavaScript invocation returns its entry timestamp through the existing evaluation callback without awaiting the render promise. Native bridge arrival and context/job rejection events distinguish missing delivery from rejected results. With screenshot diagnostics enabled, Fastlane retains each device's trace in `SnapshotLogs` before simulator cleanup on success or failure. Collection runs after XCTest with a ten-second deadline; it does not stream logs during capture. Diagram text, SVG, URLs, and error descriptions are excluded. Remove this incident instrumentation after the intermittent renderer fallback is diagnosed. The pairing, chat, and native Overview tests retain their existing assertions and deadlines.

Main CI screenshot capture installs the Mermaid renderer workspace and its dependencies with a frozen lockfile, retaining pnpm's root dependencies for the existing native helpers. It skips the general pnpm store cache and unrelated workspace installs. Project generation still builds Mermaid assets on a cold checkout. Screenshot capture restores the same verified Watch RTC simulator libraries published by trusted main CI, without saving that cache. Its Swift package sources and binary downloads consume the regular iOS build's `apps/ios/build/SourcePackages` cache. Trusted main push and hourly builds publish the downloads; screenshot jobs restore only. Screenshot preparation deletes all screenshot DerivedData, while downloads live outside that directory. Automatic package resolution and fresh compilation remain enabled. The screenshot build omits compiler index data while retaining the normal Debug configuration and all screenshot products. Historical and frozen targets skip both caches, and cache transfer failures retain the cold build path. Store Release's screenshot-only validation consumes these same two caches without saving them, and reports the verified Watch RTC reuse count after capture. Its upload operations retain their separate release caches.

iOS and Android releases check out the exact selected commit at depth one and gather their release plans there. The release entry point creates a detached worktree for notes and uploads. Release-note inventory deepens the exact source and recorded public baseline only until their comparison has complete history, without unrelated branches, tags, or historical file contents. TestFlight attempts that are unchanged or deferred for review or processing skip that extra checkout and history transfer. First releases and comparisons without relevant file changes need no extra ancestry. Release-note reads hydrate historical contents as needed; full local clones remain full. Source identity and main-ancestry checks remain unchanged.

iOS and Android upload jobs use a filtered frozen install for the Mermaid renderer and native protocol workspaces. Pnpm retains root dependencies for release helpers while skipping unrelated workspace installs. The release entry point reuses these dependency directories in its detached source worktree. Ordinary local releases and qualification retain their existing full-workspace installation. Run `node scripts/bench-mobile-release-dependencies.mjs --samples 5` from a committed checkout to compare full and filtered installs, cold and warm stores, and regenerated native assets without uploading.

Both release destinations share a separate Watch RTC device-library cache, populated only by successful trusted `main` release runs. It retains both `arm64` and `arm64_32` device slices without sharing the simulator cache. Restores try the exact key first, then the same OS, architecture, and Xcode prefix so unrelated iOS project edits can reuse existing slices. The existing build phase verifies each slice's input fingerprint and checksum before reuse; a miss runs the locked Cargo build. Cache transfer failures do not block a release.

The same release job caches Xcode's `SourcePackages` downloads separately from ordinary CI, keyed by runner platform, architecture, Xcode, package manifests, and available lockfiles. Both destinations use the canonical `$RUNNER_TEMP/ios-release-recovery/source` project path, which determines Xcode's default DerivedData directory. Automatic package resolution and clean compilation remain enabled; build products and screenshot DerivedData are excluded. Only successful release jobs save downloads, and cache transfer failures retain the cold resolution path. Changing the canonical project path requires a new cache namespace.

Release qualification disables Spotlight indexing on the disposable runner's Data volume before checkout. After Simulator boot, it requires ten seconds of at least 30% idle host CPU within five minutes before issuing the pairing credential. This keeps first-launch background work out of the Gateway and XCTest deadlines. Local qualification uses the same CPU readiness check and leaves host indexing settings to the operator.

iOS qualification proof records assertion basenames and line numbers from the snapshot suite and its Chat and Helpers files, without assertion text or checkout paths. Pairing handles the expected Local Network permission prompt directly before opening manual setup, and also supports authorization retained by subsequent tests. Raw XCTest output and result bundles remain private and are cleaned up by the harness.

Android 屏幕截图输入 PR 和普通完整手册 CI 在一项托管 Ubuntu 作业中运行现有手机和 Wear 商店捕获脚本。最终的CI门需要捕获才能成功；仅单元测试和文档更改省略了它。请参阅 [ 作业图 ](/ci/pipeline#pipeline-overview) 以获取捕获证据和范围详细信息。

Android Store Release and Internal distribution use the Blacksmith 32-class for
their shared build/upload job. A controlled cold-build comparison measured eight
usable CPUs on this class and reduced median signing preflight plus phone/Wear
bundle time from 621 to 217 seconds. This trades paid compute for shorter release
runs; qualification and ordinary screenshot CI retain hosted Ubuntu. See
[runner evidence and cost](/ci/runners#android-release-runner).

Both Android release destinations restore the shared Gradle user-home cache
read-only, reusing dependency downloads, compiled scripts, transforms and wrapper
distributions from main CI. A cache miss or transfer failure keeps the cold build
path. Release jobs do not save the archive or enable Gradle task-output caching.
Toolchain setup runs before mobile dependency installation so cache-key hashing
does not traverse the installed dependency tree.
The shared toolchain action's `gradle-cache-mode` override leaves Android SDK
caching off for these jobs; other callers inherit their existing `cache-mode`.

Android's Gradle daemon uses Parallel GC with the existing 3 GiB heap. A controlled
phone/Wear release comparison with warm dependencies and fresh build outputs
reduced median bundle time from 158.78 to 149.10 seconds (6.09%), with lower Java
CPU time and peak memory. Task selection, lint, R8, signing, and upload behavior
stay unchanged.

Android 版本 E2E 在选择 Android 时，将一项托管 Ubuntu KVM 作业添加到精确来源、全面的手动验证中，与 iOS 资格选择相匹配。 The final CI gate requires its success.手动 Android 商店发布还需要在 signing/upload 作业之前进行资格认证；内部发行版和 Gateway APK 出版物保留其现有路径。它根据固定的稳定网关、本机转录和键盘行为以及通过 Google 数据层边界上的本地原始消息传输来验证手机 onboarding/chat/relaunch 以及磨损本机输入、聊天、历史记录、重新启动和回复阅读器行为。生产有线编解码器、电话 bridge/controller、网关和 response/event 路径仍然执行。真正的 Google 功能发现、侦听器服务交付和 Play 服务 package/signature 实施保持独立的物理设备烟雾覆盖。内置调试 APK 哈希、签名、包、版本和侦听器声明检查保留在门中； Release/R8、商店签名和上传仍归现有发布通道所有。有关证据、重新运行和覆盖范围的详细信息，请参阅 [Android 发布验证合同](https://github.com/openclaw/openclaw/blob/main/apps/android/README.md#release-validation)。在安装过程中下载标准 SDK 映像和构建依赖项；未配置 Google 帐户、配套 APK 或配对设备映像。

当签出中存在每个选定的编译器输入时，合格的核心源代码和核心测试 PR 会使用目标类型检查。删除的 Markdown 文件和 UI 样式表不会阻止伴随代码更改的缩小范围。 GitHub 和混合配置文件将选定的消费者分布在其现有的核心条带上；铁匠资料会在中间行检查它们。不明确的所有权和删除的编译器输入保留了完整的类型检查覆盖范围。

Numeric test-budget records retain full guard coverage without widening an
otherwise scoped source/test compiler and lint selection.

Selected singleton compiler rows share setup in pairs within the existing
two-compiler limit. Full stripes and rows carrying root partitions stay unchanged.

Scoped PR plans inspect the four root-test partitions separately and select every
partition that consumes a changed input, including type-only imports. A change
used only by tooling tests checks that partition; shared setup can select all
four. Full checks retain the aggregate root alias. Missing or duplicate compiler
inventories retain full coverage. Selected partitions keep their original stripe
identities when four admitted core rows are available; smaller plans run only the
selected partitions serially in the central row.

预检将步骤之间的完整更改路径清单作为本地 JSON 文件传递​​，因此大型 PR 不会丢失操作输出的测试计划输入或环境大小限制。在此传输之前的冻结目标保留其有限制的 JSON 输出合约。丢失或无效的输入仍然会拒绝当前的 PR Node 规划。

[Testbox 检查工作流程](/ci/local-proof#testbox-validation) 请求铁匠 16 级提供例行调度证明，总工作期限为 60 分钟，包括水合作用。显式高内存 32 级工作流程可为占用大量内存的全套门保留 240 分钟。外部GitHub截止时间可以终止活动的SSH命令；单独的 15 分钟空闲限制不会延长它。 PR 水合检查保留在托管的 Ubuntu 上；个别考试截止日期保持不变。

所有五个租赁工作流程从调度到准入和跑步者启动最多需要 60 分钟，然后在结帐和补充之前拒绝过期的请求。此队列限额不会延长正在运行的作业或空闲的最后期限；请参阅 [ 测试盒支出限制](/ci/runners#testbox-spending-limits)。

Full GitHub and hybrid type checks run the five core stripes independently, retaining two compiler children per job. Eligible current-target Blacksmith core type rows in ordinary runs request the 2-vCPU class; dispatches and frozen, compatibility, or unclassified targets keep the 4-vCPU class. Compiler concurrency, graph selection, and hosted routing are unchanged. The last four rows then each run one root-test partition serially, leaving extension tests and scripts in the central row. Narrow plans reuse four already-selected rows when available; smaller selections retain central root checking. This adds no jobs or compiler overlap. Current hybrid full runs use three hosted extension-lint jobs; targeted layouts retain six stripe identities. Trusted hybrid first attempts retain both packed core-lint rows on the Blacksmith 16-class. Ordinary upstream hybrid push and scheduled runs, plus same-repository PRs, place `preflight`, the selected `pr-failure-report`, and `openclaw/ci-gate` on hosted `ubuntu-24.04`; fork first attempts and all dispatch, qualification, release, and other backend routes retain their existing overrides. The mandatory controls count toward the existing hosted-row budget. See [critical-path assignment evidence](/ci/routing-costs#hosted-assignment-on-the-critical-path). Frozen targets keep their earlier layout; see [static checks](/ci/runners#runner-backend-modes).

额外的检查和窄 PR 防护和依赖性扫描在预检后立即开始。选择 Madge 或 Kysely 的普通 PR 将防护分为 `check-guards` 和 `check-guards-architecture`，具有相同的运行器路由并且没有编译器计划等待。清单将每项检查保留一次，并且两个选定的行都必须通过。其他事件保留其现有行。守卫保留精确的比较基数和共享的检查命令；编译器和 lint 行等待它们选择的图。已知的完整编译器选择会跳过发现，同时保留现有所需所有者的核心图边界；参见 [ 管道订购 ](/ci/pipeline#fail-fast-order)。

Changed compiler planning queries each config's complete file membership with `--listFilesOnly`, using tsrs by default and tsgo on unsupported hosts or when `OPENCLAW_TYPECHECKER=tsgo`. Type-only consumers and dependency declarations remain included; the selected compiler's bundled library directory is excluded because it describes compiler identity, not repository membership. Config expansion and shard/buildinfo validation still use tsgo's `--showConfig`. Queries run serially without opening native API snapshots. Upstream first-attempt `check-plan` jobs use the 16-class when the backend is unset, `blacksmith`, or `hybrid`, including fork PRs. Fork type stripes also use the 16-class with an unset or `blacksmith` backend; their logical GitHub profile and restore-only cache policy stay intact. Existing hybrid health admission, the explicit GitHub override, retries, and frozen routing remain in effect.

When shared SDK declarations are enabled, explicitly selected core-only lint rows skip SDK restoration. Selected extension consumers restore this run's SDK; unselected legacy rows retain their existing cache restoration.

Central lint also skips the SDK cache when the check planner assigns it no extension work. A retained extension tail, missing planner metadata, or a frozen or compatibility target keeps the existing restore path.

扩展包边界行有 40 分钟的作业预算，用于 SDK 准备、所有选定的插件编译、输入收据验证、所需的负金丝雀和清理。托管四次 CPU 运行仅在编译命令上花费了大约 19 分钟；其中一个完成了编译和金丝雀，但超出了之前 20 分钟的整个工作截止日期。托管的 `ubuntu-24.04` 的发布验证后来花了大约 6 分钟准备和 23 分钟编译 128 个插件，通过了两项检查，并在前 30 分钟截止日期被取消。可选的混合托管溢出在 Blacksmith 上保留此行：编译的收据存档包括特定于结帐的路径和链接，并且托管冷运行超过 22 分钟。显式托管覆盖、重试和信任回退仍然可用。其他职位保持现有的录取门槛；托管行总数仅计算实际卸载的行。编译器并发性、覆盖率和缓存防护保持不变。

插件 SDK API diff 行也有 30 分钟的作业预算。两次托管运行分别花费了 722 和 725 秒来渲染基础修订版，然后在渲染候选版本时达到了之前的 20 分钟截止日期。预算允许完整的修订渲染以及设置和清理。低于 8 个 CPU 或 24 GiB 内存时，渲染保持串行；较大的主机保留两个渲染工作人员。其他附加检查行保留 20 分钟。

Core lint 发现单独的源和 UI TypeScript 项目，保留共享的环境声明和导入的依赖项。源项目还包括`src/**/*.test-support.cjs`；不相关的 JavaScript 文件不会添加为根。请参阅 [ 本地检查 ](/ci/local-proof#local-equivalents)。

运行时拓扑检查继承现有的 [Go 内存默认值 ](/ci/local-proof#local-equivalents)，并保留调用者覆盖和完整的架构检查序列。

Full Release Validation's Docker seed child uses the 16-class Blacksmith runner
when no release runner group is configured, prepares the existing smoke package,
and retains serial weighted lane admission. Hosted outage overrides and retries
keep their recovery route. Ordinary manual dispatches retain hosted
serial execution. All six lanes remain selected. The three long, unfitted hosted
test rows (`core-runtime-config`, `agentic-cli-process`, and
`agentic-control-plane-agent-chat`) have a 90-minute job cap until complete timing
observations allow the release planner to split them. The targeted
`update-restart-auth` lane has a 62-minute budget and a 75-minute job cap.
Release-path migration matrices isolate channel switching and each published
baseline on separate runners when multiple baselines are selected; per-host
weighted resource limits and exact-candidate artifact checks remain unchanged.
Package Acceptance admits its long standalone upgrade lanes before expanded
scenario jobs and orders pinned baseline cohorts newest first. Its
[expanded package-survivor matrix](/ci/release-validation/package-acceptance)
admits up to 64 jobs on GitHub-hosted runners without a custom runner group;
source-only, unexpanded, self-hosted/custom-group, and update-migration matrices
retain 32. Scenario coverage and per-runner limits are unchanged.

Android 本机资源准备使用 Mermaid 渲染器的过滤依赖项安装，包括可选的构建工具。 Pnpm 保留根依赖但省略不相关的插件包； Gradle 仍然构建资产并运行选定的本机测试和 lint。历史目标保留其兼容性路径。

Android phone tests use up to four isolated JVMs on Blacksmith and retain [Gradle-owned cache expiry](/ci/runners#runner-backend-modes). The same four normal rows split phone tests from app lint: Wear owns Wear tests and lint plus third-party app lint, and Kotlin lint owns Play/shared lint. All test and lint tasks remain selected.

macOS Swift CI runs the app and independent package suites in separate [native phases](/ci/pipeline#macos-swift-phases), retaining every test and the existing concurrency limits. Full-validation release compilation shares the independent package matrix so it can overlap Linux build verification; app tests retain the exact Linux runtime artifact dependency. Ordinary native phases retain
a 30-minute budget; full nonpublishing app-host recovery proof has 75 minutes to build
and stage the exact runtime, exercise Retry, and verify a fresh-process relaunch.

本机测试构建保留覆盖范围和源代码行回溯，同时省略 IDE 索引和完整的调试器类型元数据。本地开发版本保留其正常的调试设置。

The macOS app test phase installs the full workspace dependencies and builds the CLI runtime before Swift tests that use the shared exec policy owner. Other native phases keep the filtered Mermaid and protocol dependency install. Policy fixtures exercise the real local CLI rather than building it on their first request.

短期混合作业使用 [40-row 基本阈值和 45 行托管准入限制 ](/ci/capacity#bounded-hybrid-hosted-offload)，覆盖范围不变，并且当可选工作不适合时，铁匠回退。

其他混合检查卸载需要 [ 新鲜的托管分配证据 ](/ci/runners#hybrid-hosted-assignment-guard)。合格的 PR 可以移动依赖性、核心类型和拓扑检查；主推送还可以在同一托管行限制内移动 lint 和中心类型。 Artifact 构建保留了 Blacksmith，因为其测量的托管尾部没有为 [15- 分钟路由目标 ](/ci/routing-costs) 留下空间。

Windows 将其完整的显式测试清单保留在五个 [ 测量的项目对齐分片 ](/ci/runners#runner-backend-modes) 中，用于主要和发布验证。 Windows-owner PR 保留完整的家族；不相关的 PR 省略它。

Real-Gateway browser checks use [job budgets matched to their selected runner](/ci/runners#blacksmith-runner-capacity).
They restore the protected full-build cache and still run private-QA preparation.
The Control UI step can reuse public build content because backend-only private
plugins do not change its output. Native UI declarations, assets, source plugin
discovery, and Vite-consumed inputs remain part of its validated cache identity.
Existing UI test bodies do not invalidate an otherwise unchanged bundle; their
complete path inventory still invalidates new or removed glob matches.

Control UI、存储库 E2E 和本机实时浏览器 CI 恢复由所选目标的已安装 Playwright 软件包固定的 Chromium 修订版，具有单独的 OS/architecture 缓存键且没有回退前缀。 protected-main Vitest 缓存预热器在 Linux 后端的短依赖作业中发布浏览器缓存； PR 和发布作业仍仅恢复。缓存未命中仍会安装托管浏览器，并且当前目标使用安装程序的 `--require-playwright-chromium` 模式，而不是替换系统 Chrome。历史目标保留其 Playwright 安装程序和 Linux 依赖项设置。浏览器启动诊断包括提供程序、页面、WebSocket 和 Chromium 进程事件，以诊断会话就绪超时，即使仅在无关单元工作完成后才报告该超时。

当更改的路径触及其交互所有者、其样式或 `ui/vitest.config.ts` 中的子集时，第一个 `checks-ui` 分片还会运行策划的 WebKit 覆盖和作曲家焦点项目。清单拥有该选择。 WebKit 在现有的 UI 测试之后按顺序运行，具有相同的三人限制，并且没有额外的运行程序或矩阵行。没有更改路径的计划运行和冻结目标将忽略它。所选行安装固定的 Playwright WebKit 浏览器和 Linux 依赖项。使用 `OPENCLAW_UI_WEBKIT=1 pnpm --dir ui test --project=webkit --maxWorkers=3` 显式运行同一项目；普通UI测试运行仅保留Chromium-。 CDP- 依赖的模态媒体和可访问性树套件保留在 Chromium 上，直到其浏览器中立的替代品落地。

Control UI E2E skips Vitest requirement discovery when its selected files cannot
include a WebKit or Gateway-runtime suite. Matching or unspecified selections
retain the existing shard discovery before installing WebKit or preparing runtime.

WebKit system-package downloads retry without the first mirror after a timeout.
Recovery uses APT's configured local text mirror list, then restores it on success
or failure. Package installation itself runs without a download deadline.

WebKit 项目要求每个选定的断言都通过，没有预期失败的例外。共享装置等待可用的覆盖内容，检查本机采用的样式表，并独立于 Safari 的指针焦点行为建立键盘遍历。

Linux 基线棘轮和本机 grep 测试重用现有的 `rg` 或将校验和固定的 ripgrep 15.2.0 版本直接下载到运行程序的临时目录中。安装程序不使用 apt、sudo、包索引刷新或包管理器锁。小档案下载具有有限的重试和传输超时；不支持的架构和校验和失败会导致作业失败。

浏览器扩展 CI 直接在 Node 和固定的 Bun 分支上启动已安装、修补的 Chrome MCP 依赖项。

When an ordinary PR, push, or scheduled run already selects the public artifact build, current-target Control UI locale checks share that job's checkout and dependency setup. Source verification and locale parity run before generators, with their result settled after the existing build diagnostics. Source failures remain blocking; generated-locale drift retains its strict or advisory policy. Standalone selections, dispatches, frozen targets, and compatibility targets keep the separate locale job.

When the public artifact build is already selected, current-target browser extension E2E and the selected production deployment fixtures run directly in `build-artifacts`, before mutable built-artifact verifiers. They reuse that exact checkout's public build without an extra checkout, runtime archive, or runner. Native-policy and published-driver consumers wait for this browser proof with the rest of the producer job. Standalone browser selections and frozen targets retain their local runtime build. Full-release repo E2E shards also reuse their restored production UI for deployment fixtures, without narrowing the complete UI inventory or replacing the separately owned mock/native-plugin bundle. Real-Gateway fixtures retain their separate private-QA preparation. The native-host, Doctor and SQLite built-CLI verifiers opt into the existing validated worker cache to reuse their identical runtime-only compiled worker graph sequentially within the producer job; TUI retains its separate heap configuration and worker preparation.

Build, QA and test orchestration restore the same [protected Node compile cache](/ci/scope-and-routing/node-test-lanes). The trusted warmer populates build tools before collecting test imports. Scheduled and push warming use ordinary CI's Bun policy, retaining the runtime owner's Node-only exceptions; explicit workflow dispatches prime both runtimes for full validation. Optional full Node runs may start colder between manual dual-runtime warmings. Both Linux cache backends retain the same seven Control UI seed files on Node and the pinned Bun fork, and hosted tooling and contract seeds keep their existing runtime owners. Ordinary CI remains restore-only.

Scheduled current-main artifact builds also [publish their completed build-all cache](/ci/pipeline#job-ordering-and-failure-reporting) without another declaration compile. The full warmer keeps its release profile; PRs and manual runs do not publish this archive.

进程内网关测试配置在现有打包作业 ](/ci/capacity#measured-shard-weights) 中使用 [ 独占计划准入。

Changed-owner Node rows use existing file/group timing evidence with a
150-test-second admission target and the existing 130-row PR cap. Complete files,
standard configs, and worker policies remain intact; predicted test seconds
are separate from measured CI wall time.
Private-QA direct targets can share up to 196 predicted test seconds when the
same execution policy already selects a slower target. This reserves 104 seconds
for preparation within a 300-second job budget without increasing the policy's
longest predicted test row. Repacking must reduce total jobs without adding jobs
to either private-QA policy. The 12-target limit and hourly reservations remain
unchanged.
Compatible selected serial jobs share setup after singleton worker limits are
fixed. Combined jobs retain the shortest contributing timeout and the existing
test-work budget; complete and scheduled plans keep their original layout.
Known indivisible-file costs remain a floor when selected subsets are priced;
older complete-group measurements cannot cap those costs. Process-heavy worktree
and updater suites carry explicit case-cost weights so they do not share a row
on the default per-file estimate.

对插件敏感的 PR 选择其所有者测试、传递导入消费者、受保护的回归和策略监视。现有的插件预发布工作流程每小时保留完整的扩展覆盖范围，并且在完整发布验证中；参见[节点测试通道](/ci/scope-and-routing/node-test-lanes)。

宽敞的串行铁匠 Node 作业使用 [ 测量的 Vitest 工人大小调整 ](/ci/capacity#vitest-worker-sizing)，具有现有的托管、冻结目标和重叠计划限制。

仅源 Linux Node 分片可以重用来自受保护的预热器的经过内容验证的编译工作线程； [ 固定准备成本](/ci/capacity#fixed-job-preparation) 与测试执行和运行能力保持独立。

执行文件路由使用 E2E 配置的更改目标分片在启动测试子项之前准备一次 private-QA 运行时，即使选择将这些文件映射到已注册的单元套件所有者也是如此。准备构建运行时 JavaScript 和资产，无需全局声明发射； AI封装测试单独准备其所需的声明。只有成功的准备步骤才能实现预构建的消费，因此孩子们可以重复使用其 JavaScript、资产和新鲜度邮票，而不是开始另一个完整的构建。

Vitest transform-cache generations include direct Vitest configs at every depth and the shared `test/vitest/` inputs, except the two database-worker membership inventories, unit-fast discovery inventory, and the E2E config factory. Each project fingerprints its declaring config and imported config dependencies; the E2E factory also supplies its canonical file when loaded through a wrapper. E2E-only config edits therefore invalidate E2E transforms while preserving unrelated unit transforms. Shared compiler, helper, dependency, and schema inputs retain their invalidation. Generations exclude the generated `.ci-harness` checkout so CI consumers and the protected warmer hash the same source inputs. Node bytecode caching remains enabled for ordinary Vitest runs; Vitest owns the worker-level coverage safeguard described in [local testing](/reference/test/local#core-commands).

转换键还包括每个项目的依赖优化器目录。当集中运行和完整运行共享持久缓存时，这可以防止缓存的 UI 导入混合单独项目的 Lit 实例。

Linux PR tests use Bun for compatible unit lanes and Control UI Vitest selections.
Audited synchronous unit-fast tests can use Bun's native runner; changed test or
setup bytes return to Vitest. Full Release Validation retains complete Node
coverage plus qualified Bun coverage; see
[test runtime selection](/ci/pipeline#test-runtime-selection).
The protected main warmer publishes the pinned Bun release assets for both Linux
backends. Readers restore by the complete pin hash and recheck metadata, archive,
executable, architecture, and revision before use. A cache miss downloads normally;
a valid cache avoids GitHub Release downloads, including metadata requests.
Both runtimes group uncached, non-isolated UI files by environment in batches
to reduce worker restarts while retaining native shard ownership and worker budgets.
Bun UI workers also use an [allocation-based collection trigger](/ci/scope-and-routing/job-budgets)
to preserve memory headroom across the three native shards.
Main runs UI on Node, so a PR changing the runtime owner
(`scripts/lib/ci-test-runtime.mts`) selects the three existing UI unit shards on
Bun; see [scope selection](/ci/scope-and-routing/selection).

冻结目标 CI 从固定的 `workflow_sha` 结帐加载其 Node 分片规划器、规划助手和测量成本。测试发现和执行仍然使用候选源，因此当前的分片预算不会替换发布字节。

npm/ClawHub 发布决策将正常的 CI 测试、插件预发布、跨 OS、性能和 QA 通道视为咨询记录证据。仍然需要 Artifact、install-smoke、survivor、所有第一跳兼容性、pack/npm 资格、包完整性和目标解析证明。聚合器遵循所需的输入；身份和来源验证仍然适用。

为了便于发布，密封清单提供了 SDK 证据摘要、每个包裹的 npm 决策以及任何批准的 `OPENCLAW_RELEASE_STABLE_SOAK_WAIVER` 文本。显式发布者输入会覆盖这些默认值；历史舱单保留其现有的输入合同。 SDK API 更改仍需要操作员提供的确认，并且密封豁免仅在存储库变量仍保留相同文本时适用。发布者仍然在突变边界验证实时权限、工件字节和注册表状态。

不稳定的测试永远不会阻止 npm/ClawHub 发布：记录咨询失败并调查其所有者，而无需等待绿色重新运行。仅通过重播并不能证明解决问题。所需的工件、安装、更新、目标和来源证明仍然有效。原生应用发布与npm/ClawHub、GitHub最终确定和主要收尾完全解耦；分别报告每个平台的准备情况。大约 20 分钟的验证和 1 小时的发布目标需要托管时间证据才能声明。

发布结束刷新了 `node --import ./scripts/tsx.mjs scripts/ci-shard-timings-refresh.mts --run <ci-child-run-id>` 托管的完整发布分片成本。生成器在现有 `config/ci-test-timings.json` 商店中记录成功的托管作业墙，包括设置。释放钥匙与紧凑型 CI 跨度分开，并能承受日常改装。托管的完整规划器在文件捆绑后 12 分钟以上分割测量的行，保留准确的覆盖范围和工作人员设置。完全分裂的世代使后续计划无法重新组合昂贵的工作。添加或删除文件时，代理支持、CLI-process、网关聊天、网关方法和运行时配置所有者保留其完整的托管成本，直到完整的观察涵盖新清单。部分世代永远不会提供该楼层。他们的完全验证行使用现有的 `-hosted-N` 拆分，而紧凑主路由和 PR 路由保留其现有策略。一项不可分割的超预算测试未能通过其所有者的计划；在达到 20 分钟目标之前，未测量的行仍然需要本地计时证据。

Full Release Validation's exact-target UI job retains the current three native
shards for both runtimes. Default Node compatibility targets whose own CI workflow
already advertises native UI sharding use three partitions of their original
package command, retaining file isolation, test deadlines, worker defaults, and
complete discovery. Unknown targets and explicit runtime overrides retain the
unsharded compatibility route; see [UI job budgets](/ci/scope-and-routing/job-budgets).

设置存储库变量 `OPENCLAW_RELEASE_RUNNER_GROUP` 为完整发布验证及其工件、验证和可重用工作人员作业保留运行程序组。 Release Publish 父级及其分派的发布子级读取相同的变量。它选择组；它不会配置运行程序或增加并发限制。缺少组容量队列作业。共享工作流程从其发布调用方接收可选的 `runner_group`，包括来自发布发布的 `docker-release.yml` 和 `vercel-container-registry-publish.yml`； `docker-image-refresh.yml`、普通 CI、预定性能和不相关的可重用呼叫者保留其路由。批准和凭证发布作业（npm 可信发布、ClawHub、Docker 和 GitHub 应用程序支持的发布调度）保留其默认 GitHub- 托管标签，并且仅当发布发布调度它时，每小时插件 npm 预览路由。跑步者数量、矩阵上限和默认标签不会更改。

要在普通 PR/main 池之外预留容量：

1. 创建一个组织运行程序组，其中包含标记为 `ubuntu-latest`/`ubuntu-24.04` 的 Linux 运行程序以及验证使用的 Windows/macOS 标签。
2. 授予 `openclaw/openclaw` 对组的访问权限。
3. 设置`OPENCLAW_RELEASE_RUNNER_GROUP`为组名；取消设置以释放保留并恢复普通路由。

设置 `semantic-checks: true` 的作业的 Linux 运行程序还需要：

- systemd 为 PID 1 和活动的 `systemd-logind` 服务。
- 非交互式 sudo 访问权限，用于检查登录、为运行者用户启用 linger，并启动该用户的 systemd 管理器。
- cgroup v2，具有内存和交换会计功能，委托给用户管理器。

这些要求适用于自定义发布组以及普通跑步者。共享设置操作启动用户管理器，并在检查运行之前验证真实的 64 MiB 作用域（禁用交换并终止组 OOM）。不受支持的运行器无法设置；在分配验证标签之前配置这些功能，或者取消设置发布组覆盖以恢复普通路由。设置使后端合格；它本身并不限制以后的 lint 或编译器命令。

完整发布验证在准入和重用选择后与工件生产者一起启动仅源子项。候选人消费者一经验证就开始，同时 npm 资格和独立验证可以继续；参见[发布流程](https://github.com/openclaw/openclaw/blob/main/.agents/skills/release-openclaw-maintainer/references/regular-release.md)。

发布派发的验证子项每个添加一项尽力而为的托管收据作业，每个完整活动最多可添加七项，而普通 PR/main CI 则不会添加一项。它保留作业结果，独立于父级的完成情况。使用 `reuse_evidence=true`，每个调度都会检查其确切目标和输入（包括候选字节）的先前收据，并仅采用经过验证的成功子级。其他角色依然派遣。失败的、被取消的、积极的父母可以提供绿色的孩子；当前的父级密封并重新验证每个不可变的选择。发现没有增加任何工作或铁匠注册，并且会在错过时退回到新工作。

自动回复回复测试与每个紧凑组的两个工作人员并行运行文件。他们的规划器使用单独的并行计时标识；在进行测量之前，串行组成本除以有效工作人员数量，单文件组保留其全部成本。

Gateway isolated/database-worker 队列保留了两名工人的预算，包括宽敞的串行铁匠和混合工作，以便在现有的测试期限内为冷启动留出空间。其他分组保留其现有的上限。

命令测试在独立文件之间共享现有的工作人员预算。医生会话 SQLite 病例按手术分割，同时保留完整的修复和恢复覆盖范围；请参阅 [ 分片权重 ](/ci/capacity#measured-shard-weights)。

完整的 [startup 语料库 ](/ci/pipeline) 使用八个状态测试文件，因此现有工作人员可以共享其 release/config 矩阵。它的显式回退会准备一次运行时，并使用最多四个工作线程，并以可用的 CPU 并行度为上限；历史冻结目标通过 CPU-bounded 准入保留其遗留流程布局。

| 页面                                                           | 读它的时候                                                                                                        |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [CI 管道作业](/ci/pipeline)                               | 作业表、作业排序和故障报告以及 Control UI 大小预算。                                 |
| [观看 CI 运行](/ci/watching-runs)                            | 等待一个拉取请求头，恢复卡住的运行，并通过证据门。                                     |
| [CI 结帐所有权](/ci/checkout)                          | 共享结帐锚点、获取重试预算和可信操作策略。                                            |
| [CI 范围和路由](/ci/scope-and-routing)                  | 为什么作业运行或未运行：范围更改检测和手动调度。                                          |
| [CI 跑步者班](/ci/runners)                               | 基于信任的跑步者路线、飞行前和棘轮准入、铁匠课程和跑步者后端模式。          |
| [CI 容量和分片权重](/ci/capacity)                  | 运行器注册、有界 PR 并发性以及测量的分片打包。                                            |
| [发布验证工作流程](/ci/release-validation)         | 完整版本验证、实时和 E2E 分片、包验收、安装烟雾、Docker E2E 和插件预发布。 |
| [计划和维护工作流程](/ci/scheduled-workflows) | OpenClaw 性能、QA 实验室、CodeQL、维护作业和 ClawSweeper 活动转发。                    |
| [本地检查和Testbox](/ci/local-proof)                    | 在本地复制一条通道，保留仅收缩棘轮，并运行 Crabbox 或 Testbox 证明。                          |

## <a id="where-each-section-moved"></a> 各部分移动的地方

先前单页版本的每个部分标题都保留其锚点，因此现有链接（例如 `/ci#pipeline-overview`）仍然可以解析。每个条目都指向现在保存内容的页面。

- <a id="pipeline-overview" />[管道概述](/ci/pipeline#pipeline-overview)
- <a id="fail-fast-order" />[作业排序和故障报告](/ci/pipeline#fail-fast-order)
- <a id="control-ui-size-budgets" />[控制UI尺寸预算](/ci/pipeline#control-ui-size-budgets)
- <a id="watching-pull-request-ci" />[观看拉取请求 CI](/ci/watching-runs#watching-pull-request-ci)
- <a id="recover-an-existing-pr-run-first" />[恢复现有 PR 首先运行](/ci/watching-runs#recover-an-existing-pr-run-first)
- <a id="pr-context-and-evidence" />[PR 背景和证据](/ci/watching-runs#pr-context-and-evidence)
- <a id="checkout-ownership" />[结帐所有权](/ci/checkout#checkout-ownership)
- <a id="scope-and-routing" />[范围和路由](/ci/scope-and-routing#scope-and-routing)
- <a id="measured-shard-weights" />[测量的碎片权重](/ci/capacity#measured-shard-weights)
- <a id="clawsweeper-activity-forwarding" />[爪扫地活动转发](/ci/scheduled-workflows#clawsweeper-activity-forwarding)
- <a id="manual-dispatches" />[手动调度](/ci/scope-and-routing#manual-dispatches)
- <a id="windows-testbox-probe" />[Windows 测试盒 Check](/ci/scope-and-routing#windows-testbox-probe)
- <a id="runners" />[跑步者](/ci/runners#runners)
- <a id="blacksmith-runner-capacity" />[铁匠转轮能力](/ci/runners#blacksmith-runner-capacity)
- <a id="runner-backend-modes" />[Runner后端模式](/ci/runners#runner-backend-modes)
- <a id="runner-registration-budget" />[跑步者报名预算](/ci/capacity#runner-registration-budget)
- <a id="surface-ratchets" />[表面棘轮](/ci/local-proof#surface-ratchets)
- <a id="local-equivalents" />[本地等效项](/ci/local-proof#local-equivalents)
- <a id="openclaw-performance" />[OpenClaw Performance](/ci/scheduled-workflows#openclaw-performance)
- <a id="vitest-paired-benchmark" />[Vitest配对基准](/ci/scheduled-workflows#vitest-paired-benchmark)
- <a id="full-release-validation" />[完整版本Validation](/ci/release-validation#full-release-validation)
- <a id="live-and-e2e-shards" />[Live 和 E2E 分片](/ci/release-validation#live-and-e2e-shards)
- <a id="package-acceptance" />[封装 Acceptance](/ci/release-validation#package-acceptance)
- <a id="jobs" />[工作](/ci/release-validation#jobs)
- <a id="candidate-sources" />[候选来源](/ci/release-validation#candidate-sources)
- <a id="suite-profiles" />[套件简介](/ci/release-validation#suite-profiles)
- <a id="legacy-compatibility-windows" />[旧版兼容性 Windows](/ci/release-validation#legacy-compatibility-windows)
- <a id="examples" />[示例](/ci/release-validation#examples)
- <a id="install-smoke" />[装烟](/ci/release-validation#install-smoke)
- <a id="local-docker-e2e" />[本地 Docker E2E](/ci/release-validation#local-docker-e2e)
- <a id="tunables" />[可调参数](/ci/release-validation#tunables)
- <a id="reusable-livee2e-workflow" />[可重复使用 live/E2E 工作流程](/ci/release-validation#reusable-live/e2e-workflow)
- <a id="release-path-chunks" />[发布路径块](/ci/release-validation#release-path-chunks)
- <a id="plugin-prerelease" />[插件 Prerelease](/ci/release-validation#plugin-prerelease)
- <a id="qa-lab" />[QA Lab](/ci/scheduled-workflows#qa-lab)
- <a id="codeql" />[代码QL](/ci/scheduled-workflows#codeql)
- <a id="security-categories" />[安全类别](/ci/scheduled-workflows#security-categories)
- <a id="platform-specific-security-shards" />[平台特定安全分片](/ci/scheduled-workflows#platform-specific-security-shards)
- <a id="critical-quality-categories" />[关键质量类别](/ci/scheduled-workflows#critical-quality-categories)
- <a id="maintenance-workflows" />[维护工作流程](/ci/scheduled-workflows#maintenance-workflows)
- <a id="dependency-audit" />[依赖项 Audit](/ci/scheduled-workflows#dependency-audit)
- <a id="docs-agent" />[文档 Agent](/ci/scheduled-workflows#docs-agent)
- <a id="duplicate-prs-after-merge" />[Merge](/ci/scheduled-workflows#duplicate-prs-after-merge) 之后的重复 PR
- <a id="local-check-gates-and-changed-routing" />[本地检查门和更改路线](/ci/local-proof#local-check-gates-and-changed-routing)
- <a id="config-baseline-count-ratchet" />[配置基线计数棘轮](/ci/local-proof#config-baseline-count-ratchet)
- <a id="testbox-validation" />[测试箱验证](/ci/local-proof#testbox-validation)

## <a id="related"></a> 相关内容

- [测试](/reference/test)
- [脚本](/help/scripts)
- [成熟度记分卡](/maturity/scorecard)
- [安装概览](/install)
- [发布渠道](/install/development-channels)

普通 PR iOS Smoke 保留应用程序和测试包编译，同时由源所有者选择其两个模拟器组。如果没有选择任何组，则将跳过模拟器准备。 `OPENCLAW_CI_IOS_SIMULATOR_FULL=true` 恢复 PR 的完整执行； [选择和路由](/ci/scope-and-routing/selection)记录了所有者和完整的hourly/release覆盖范围。

Selected iOS lanes install and verify the pinned simulator helper before compiling
the app. A failed download stops the job before compilation. Simulator boot and
preparation still run alongside the build, with the same checks required before
tests start.

Android's existing `android-access-native` emulator rows retain their packaged
Access-crypto proof and exercise Gateway WebSocket and widget HTTPS clients on
Android Conscrypt. Each client must pass matching leaf-pin and platform-root
controls, reject a wrong pin and wrong hostname before an origin request, and
reject the verified incident OV G3C intermediate in both trust modes. The report
reducer requires all twelve TLS class/method identities exactly once, separately
from the existing Access case and packaged-library checks.

These rows use the Android toolchain action's filtered dependency install for
native resource generation. They skip the full workspace pnpm store cache so the
hosted runner has space to unpack the Android system image.

Platform-root incident cases require either exact Conscrypt key rejection or
OkHttp's specific blocklist rejection after verifying the raw peer chain and
hostname. They do not depend on Android downloading a platform blocklist update.

These secretless, disposable emulators temporarily import a synthetic localhost
root and the verified incident root into copied APEX CA stores in the zygote
mount namespaces before launching the test app. Stock roots and SELinux remain
intact. Cleanup stops/uninstalls the task app, unmounts the copied stores, verifies
the full original-store manifests and SELinux state, and always disposes the
emulator and deletes its AVD without a snapshot. Failed restoration is preserved as contaminated
runner evidence; that emulator must never be reused. Reports include fixture
identities, before/after manifests and cleanup/disposal receipts. This adds no
jobs, runner tiers or fanout and never changes host trust.
Cleanup bounds device commands and trust restoration so an unavailable emulator
cannot prevent disposal or report upload. The emulator boot log is copied into
the reports and its last 100 lines are printed before device cleanup. A cleanup
timeout remains a failure even when the owned emulator is killed and its AVD deleted.

## Adaptive observation pilot

The [adaptive CI observation pilot](/ci/adaptive-testing#observation-pilot) samples
existing `unit-fast` Vitest invocations after runtime selection. It adds no matrix
rows, runner registrations or skipped tests. Its isolated dependency cache and
artifact upload add measurable overhead; projected selection savings are not
realized savings.
