---
doc-schema-version: 1
summary: "OpenClaw 发布检查阶段矩阵和 Docker 发布路径块列表"
title: "发布检查阶段"
read_when:
  - "对失败的释放检查表面进行分类"
  - "选择 Docker 发布路径块"
---

## <a id="release-checks-stages"></a> 发布检查阶段

`OpenClaw Release Checks` 是最大的子工作流程。它解析一次目标并验证伞的共享包工件（如果可用）。当包或 Docker- 面向阶段需要时，直接或集中调度会准备自己的 `release-package-under-test` 工件。

| 阶段                    | 细节                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 发布目标           | **作业：** `Resolve target ref`<br />**支持工作流程：** 无<br />**测试：** 选定的参考，可选的预期验证SHA、轮廓、混凝土释放检查组和重点实时套件 filter.<br />**Rerun：** 选择失败表面的混凝土组。                                                                                                                                                                                                                                                                                                                                     |
| 打包神器         | **作业：** `Prepare release package artifact`<br />**备份工作流程：** 无<br />**测试：** 验证伞的不可变包元组，或打包一个direct/focused 发布检查调度的候选 tarball，然后将其公开给面向下游包的 checks.<br />**Rerun：** 受影响的包、跨 OS 或 live/E2E 组。                                                                                                                                                                                                                                                         |
| 安装烟            | **作业：** `Run install smoke`<br />**支持工作流程：** `Install Smoke`<br />**测试：** 具有根 Dockerfile 烟雾映像重用的完整安装路径， QR 软件包安装、根和网关 Docker 冒烟、安装程序 Docker 测试和 Bun 全局安装以及 CLI/local-agent/Gateway 运行时冒烟和咨询 Bun-only 运行时冒烟（冻结除外）目标）。<br />**重新运行：** `rerun_group=install-smoke`。                                                                                                                                                                                              |
| 交叉-OS                 | **作业：** `cross_os_release_checks`<br />**支持工作流程：** `OpenClaw Cross-OS Release Checks (Reusable)`<br />**测试：Linux上的**新鲜和升级通道，针对所选提供商和模式的 Windows 和 macOS，使用候选 tarball 和基准包。 Linux、Windows 和 macOS 网关安装和升级套件测试版、稳定版和完整发布，记录了 pass/fail conclusions.<br />**Rerun：** `rerun_group=cross-os`。                                                                                                                                               |
| Windows node             | **Jobs:** stable, prerelease, and main E2E<br />**Backing workflow:** pinned `openclaw-windows-node` reusable workflow<br />**Tests:** setup/connect against the same immutable OpenClaw candidate; newest stable must pass; prerelease and main are advisory.<br />**Rerun:** `rerun_group=windows-node`.                                                                                                                                                                                                                                                                                                 |
| 回购并上线 E2E        | **作业：** `Run repo/live E2E validation`<br />**支持工作流程：** `OpenClaw Live And E2E Checks (Reusable)`<br />**测试：**存储库E2E，实时缓存， OpenAI websocket 流、本机实时提供程序和插件分片，以及由 `release_profile`.<br />**Runs 选择的 Docker- 支持的实时 model/backend/gateway harness：** `run_release_soak=true`、`release_profile=full` 或聚焦`rerun_group=live-e2e`.<br />**重新运行：** `rerun_group=live-e2e`，可选用`live_suite_filter`。                                                                                                         |
| Docker 发布路径      | **作业：** `Run Docker release-path validation`<br />**支持工作流程：** `OpenClaw Live And E2E Checks (Reusable)`<br />**测试：** 针对共享的发布路径 Docker 块包 artifact.<br />**Runs：** `run_release_soak=true`、`release_profile=full` 或聚焦 `rerun_group=live-e2e`.<br />**Rerun：** `rerun_group=live-e2e`。                                                                                                                                                                                                                                                              |
| 包裹验收       | **作业：** `Run package acceptance`<br />**支持工作流程：** `Package Acceptance`<br />**测试：** 离线插件包固定装置、插件更新和已发布的升级幸存者检查压缩包。标准模拟 OpenAI Telegram 包 E2E 被推迟到 beta `all`，无需浸泡；显式 `package` 并默认选择它。阻止发布检查使用默认的最新发布的基线；浸泡检查 （`run_release_soak=true`） 一次性解析最新的稳定基线，然后针对 it.<br />**Rerun：** `rerun_group=package` 运行报告的问题升级装置。 |
| 成熟度记分卡       | **作业：** `Render maturity scorecard release docs`<br />**支持工作流程：** `maturity-scorecard.yml`<br />**测试：** 根据目标参考呈现咨询成熟度记分卡文档。仅当 `run_maturity_scorecard=true` 为 passed.<br />**时运行重新运行：** 直接手动 `rerun_group=qa` 和 `run_maturity_scorecard=true`。                                                                                                                                                                                                                                                                      |
| QA 奇偶校验                | **作业：** `Run QA Lab parity lane` 和 `Run QA Lab parity report`<br />**支持工作流程：** 直接作业<br />**测试：** 候选和基线代理奇偶校验包，则奇偶校验为 report.<br />**Rerun：** `rerun_group=qa-parity`；直接手动子调度可以与 `qa` 聚合。                                                                                                                                                                                                                                                                                                                |
| QA 运行时奇偶校验        | **作业：** `Verify QA Lab runtime-pair lanes`<br />**后台工作流程：**直接作业<br />**测试：**标准核心`openclaw`/`codex`车道（`pnpm openclaw qa suite --runtime-pair openclaw,codex --runtime-pair-lane core`） 以及 `run_release_soak=true` 浸泡通道。包括 OpenClaw 核心重启证明。发布验证器强制执行记录的lane status.<br />**Rerun：** `rerun_group=qa-parity`；直接手动子调度可以与 `qa` 聚合。                                                                                                                           |
| QA 运行时工具覆盖范围 | **工作：** `Enforce QA Lab runtime tool coverage`<br />**支持工作流程：**直接工作<br />**测试：**动态刀具漂移`openclaw`和`codex`在标准核心运行时对通道中（`pnpm openclaw qa coverage --tools`），使用该通道的输出。阻止：这项工作不是建议性的-overridable.<br />**重新运行：** `rerun_group=qa-parity`；直接手动子调度可以与`qa`。                                                                                                                                                                                             |
| QA 直播 Matrix           | **作业：** `Run QA Live Matrix catalog`<br />**支持工作流程：** `QA-Lab - All Lanes`可重用工作流程<br />**测试：** 源自目录YAML 场景通过 `qa-live-shared` 环境中的共享 Matrix 实时适配器分布在固定的 shards.<br />**Rerun：** `rerun_group=qa-live` 和 `live_suite_filter=qa-live-matrix` 上；直接手动子调度可以与 `qa` 聚合。                                                                                                                                                                                                   |
| QA 现场嗡嗡声             | **作业：** `Run QA Lab live Buzz lane`<br />**支持工作流程：** `QA-Lab - All Lanes`可重用工作流程<br />**测试：**签名金丝雀和使用专用凸租用身份和托管中继 room.<br />**Rerun：** `rerun_group=qa-live` 和 `live_suite_filter=qa-live-buzz` 通过真正的 Buzz 插件进行提及门控往返；直接手动子调度可以与 `qa` 聚合。                                                                                                                                                                                                      |
| QA 直播 Telegram         | **作业：** `Run QA Lab live Telegram lane`<br />**支持工作流程：** 受信任 `OpenClaw Release Telegram QA` 调度 <br />**测试：** 直播Telegram QA，带有凸 CI 凭证 leases.<br />**重新运行：** `rerun_group=qa-live`；直接手动子调度可以与 `qa` 聚合。                                                                                                                                                                                                                                                                                                                        |
| QA 直播 Discord          | **作业：** `Run QA Lab live Discord lane`<br />**支持工作流程：** 直接作业，其状态由发布验证程序强制执行<br />**测试：** 实时当 `OPENCLAW_RELEASE_QA_DISCORD_LIVE_CI_ENABLED` 为 enabled.<br />**时，Discord QA 与凸 CI 凭证租赁重新运行：** `rerun_group=qa-live` 与 `live_suite_filter=qa-live-discord`。                                                                                                                                                                                                                                                        |
| QA 直播 WhatsApp         | **作业：** `Run QA Lab live WhatsApp lane`<br />**支持工作流程：** 直接作业，其状态由发布验证程序强制执行<br />**测试：** 实时当 `OPENCLAW_RELEASE_QA_WHATSAPP_LIVE_CI_ENABLED` 为 enabled.<br />**时，WhatsApp QA 与凸 CI 凭证租赁重新运行：** `rerun_group=qa-live` 与 `live_suite_filter=qa-live-whatsapp`。                                                                                                                                                                                                                                                    |
| QA 直播 Slack            | **作业：** `Run QA Lab live Slack lane`<br />**支持工作流程：** 直接作业，其状态由发布验证程序强制执行<br />**测试：** 实时当 `OPENCLAW_RELEASE_QA_SLACK_LIVE_CI_ENABLED` 为 enabled.<br />**时，Slack QA 与凸 CI 凭证租赁重新运行：** `rerun_group=qa-live` 与 `live_suite_filter=qa-live-slack`。                                                                                                                                                                                                                                                                |
| 发布验证者         | **作业：** `Verify release checks`<br />**后备工作流程：** 无<br />**测试：** 所选重新运行所需的发布检查作业group.<br />**Rerun：** 在焦点子作业通过后重新运行。                                                                                                                                                                                                                                                                                                                                                                                                            |

## Windows-node candidate lanes

Windows-node checks run only in the candidate phase, after package preparation,
not in the independent phase. The shared release planner selects them for `all`
and `windows-node`. The newest stable node must pass setup, connection, and a
Gateway-mediated invocation for every selected Gateway candidate, including
betas. Stable failures, protocol mismatches, and skips block release. Alpha and
main still run, but failures or unavailable coverage are advisory.

The release resolver selects the latest published canonical stable (`vX.Y.Z`
or correction `vX.Y.Z-N`) and production alpha (`vX.Y.Z-alpha.N`), requires a
hashed x64 Tray ZIP (or MSIX when no ZIP exists), and records the tag, source
commit, asset name, and digest. Missing, unresolvable, artifact-less, or superseded
alpha coverage is reported without blocking stable validation. The
main lane resolves `main` once to a commit and never substitutes for release
artifact coverage. The callee verifies downloaded bytes against these digests.

The immutable reusable workflow revision is separate from the app source
revision and also pins the maintained setup/test harness. Release lanes use the
published app bytes; main builds its separately checked-out source commit. The
harness installs the exact candidate (including beta versions), connects the app,
and invokes `system.which` through the real Gateway. It does not require old
apps to advertise the current harness's full capability inventory.

The harness installs one local tarball inside WSL and resolves every other
dependency from npm. Release-shaped candidates keep core dependencies such as
`@openclaw/ai` unbundled because they publish together with core, so package
preparation hands Windows-node a self-contained copy: it bundles each unbundled
core dependency at the exact candidate version from the verified prerelease
plugin registry, and passes the candidate through unchanged when there is no
registry or nothing to bundle. Other lanes keep installing the unmodified
release package.

Evidence names distinguish the app source kind and release tag or source SHA.
No lane accepts a protocol mismatch as a passing test. Preview failures retain
their raw GitHub job conclusions; Release Checks can therefore appear red while
Full Release Validation passes with explicit advisory evidence. The release
policy admits only the named preview jobs and main-source resolver, and only
when stable E2E succeeds and the release-check verifier passes the existing
trusted-tooling policy. Independently approved provider waivers retain their
aggregate-log checks. Unrelated unwaived failures and whole-workflow cancellation
still block. Automatic child reuse remains limited
to green runs; advisory-red children run again rather than reusing red evidence.

The harness OIDC check binds the called workflow, not the caller's authority.
The workflow receives caller-scoped read permissions, no inherited secrets,
and runs on GitHub-hosted Windows; it does not publish releases. This is
setup/connect coverage, not MXC/AppContainer containment proof.

## <a id="docker-release-path-chunks"></a> Docker 发布路径分片

当 `live_suite_filter` 为空时，Docker 发布路径阶段会运行这些分片：

| 分片                                                           | 覆盖范围                                                                                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `core`                                                          | Core Docker 发布路径冒烟测试通道。                                                                                                       |
| `package-update-openai`                                         | OpenAI 软件包和工具调用证明、Codex 按需安装和实时进度、根管理的 VPS 升级以及经过身份验证的更新重启。 |
| `package-update-onboarding`                                     | 频道加入、安装切换和技能安装。                                                                              |
| `package-update-migrations`                                     | 渠道切换和发布包升级生存。                                                                                   |
| `package-update-self-upgrade`                                   | 本地升级生存以及与发布的 9 月更新驱动程序的兼容性。                                                           |
| `plugins-runtime-plugins`                                       | 运行插件行为的插件运行时通道。                                                                                         |
| `plugins-runtime-services`                                      | 基于服务和实时插件的运行时通道。                                                                                               |
| `plugins-runtime-install-a` 至 `plugins-runtime-install-h` | 插件 install/runtime 批量拆分以进行并行发布验证。                                                                       |
| `openwebui`                                                     | 请求时在专用大磁盘 runner 上隔离运行的 OpenWebUI 兼容性冒烟测试。                                                     |

所有 package/update 行在每个发布配置文件中保留其覆盖范围。通过多个已发布的基线，`package-update-migrations` 可扩展为每个基线一项通道切换作业和一项独立升级作业。每个作业都重复使用确切的候选包和图像，保留现有的加权 npm 限制，并上传单独的分片工件。这可以避免在一个运行程序的 npm 池后面序列化所有已发布的升级，而不会增加每台主机的并发性。 `package-update-core` 和 `package-update` 保留聚合手动块名称。根管理的 VPS 升级和经过身份验证的重新启动检查在 OpenAI 行中运行。缺少所需的凭据仍然会导致工作失败；诊断池继续进行，因此独立的非实时检查也会报告其结果。设置失败和取消不会启动该池。

Expanded published-upgrade survivor and update-migration coverage runs in
baseline-specific, isolated scenario jobs. The targeted matrix admits up to 48
jobs only for GitHub-hosted runs without a custom `runner_group`, with a validated
package artifact, `published-upgrade-survivor` selected, a nonempty scenario list,
and no `update-migration` selection. Other targeted matrices retain 32 jobs.
This increases peak demand, not scenario coverage; wall-time gains depend on
hosted and registry capacity. Long standalone restart/auth, plugin-update, and root-managed
upgrade jobs are admitted before the scenario expansion; pinned baseline cohorts
start newest first. The grouping and execution planners share the
same baseline compatibility rules; package identities, fresh scenario
containers, per-runner npm limits, and failure reporting remain unchanged.

当只有一个 Docker 通道出现故障时，在可重复使用的 live/E2E 工作流程上使用目标 `docker_lanes=<lane[,lane]>`。发布工件包括每通道重新运行命令以及包工件和映像重用输入（如果可用）。
