---
summary: "只读 lint 结果、检查选择和升级后插件检查"
title: "Lint 和升级后模式"
read_when:
  - "您需要 CI 或部署预检的只读运行状况报告"
  - "您在构建或升级后正在链接医生"
---

医生的只读姿势会在不更改配置或状态的情况下产生结果。此页面涵盖 lint 输出、检查选择和升级后检查。

## <a id="lint-mode"></a> 语法检查模式

裸露的 `openclaw doctor --json` 是只读且非交互式的：无提示、修复或 config/state 重写。它发出与 lint 模式相同的默认结果，但在生成报告后退出 `0`，因此输出格式不会更改普通 Doctor 的咨询成功合同。读取有效负载的 `ok` 和 `findings` 字段以确定运行状况。

显式的 `openclaw doctor --lint` 是部署预检姿势。添加 `--json` 以获得机器可读的输出，而无需更改 lint 基于阈值的退出代码。此处报告的政策调查结果记录在 [`openclaw policy`](/cli/policy) 中。

The default `core/doctor/cron-inference-accounts` check reports older automations that need a recorded inference account and names the account that `doctor --fix` would record. Add `--all` to include auth-profile health checks, including saved account-order entries whose credentials are missing.

The setup assistant's `doctor` action runs bounded diagnostics in an isolated
process: core configuration, Gateway configuration, command ownership, Node runtime,
and installed runtime and Control UI assets. It never opens operator databases or
creates database inspection copies. The report explicitly defers database, plugin,
credential, and workspace inspections. Stop the Gateway and run
`openclaw doctor --lint` on its host for the full report; use `openclaw doctor --fix`
when you intend to repair state. Hosted diagnosis has a two-minute deadline;
cancellation or timeout stops its process tree and reports the interruption to the caller.

Standalone lint reports reuse a private shared-state snapshot and its reader for ordinary reads within the report,
preserving the live database and its WAL files. `--only` reports prepare that shared
snapshot on the first shared-state read.
Read-only agent database inspections, including cron inference-account checks
across jobs sharing an agent, also reuse their captured image until the
report's readers close. Each new report reads fresh snapshots. Checks that need writable inspection state
or independent database verification retain their own copies.

Snapshot preparation runs asynchronously so cancellation can stop its child and
remove unfinished copies. Private inspection still needs space for the database,
WAL, and rollback journal; Doctor checks available space before copying and reports
the required and available bytes when the cache is too small. This reservation is
conservative even on filesystems that support copy-on-write clones. Move the cache
to a larger writable filesystem or free space before retrying.

只读报告保留现有的 SQLite 数据库、WAL 和共享内存文件，包括其修改时间。较旧的共享状态模式会根据 `openclaw doctor --fix` 指导产生“迁移待定”结果；检查不会升级它。普通医生和显式修复保留其迁移行为。

Doctor retires private database readers and writers before removing inspection
snapshots, including their cached database admissions so status cannot report a
removed inspection image. A cleanup failure preserves completed findings and check counts;
updater runs report failed temporary-file removal as a warning. If database
retirement fails, Doctor reports the error and leaves the private snapshot in place.

Plugin source captures use the original profile's temporary storage, outside these
database snapshots. Their plugin-cache owner retains them until plugin inspection
finishes, so later channel setup checks can reuse admitted native files safely.
Read-only database checks also keep plugin captures outside the profile's state directory.

```bash
openclaw doctor --json
openclaw doctor --lint
openclaw doctor --lint --severity-min warning
openclaw doctor --lint --json
openclaw doctor --lint --all
openclaw doctor --lint --allow-exec
openclaw doctor --lint --only core/doctor/gateway-config --json
openclaw doctor --lint --only core/doctor/local-audio-acceleration --severity-min info
openclaw doctor --lint --only memory-core/managed-local-embedding-setup --severity-min error --json
```

The managed local embedding setup check is a scoped, non-mutating check for existing
semantic indexes. It is opt-in through `--only` or `--all`, so plain `doctor --lint` behavior stays
unchanged. Like other plugin-owned checks, it never gates an update. It reports missing llama.cpp setup and the interactive `models auth login` remediation
without claiming full Gateway readiness, starting services, downloading models, or changing
config.

This check snapshots agent databases only when memory search is enabled and the
agent's effective provider is `local`. Agents using the default or another remote
provider do not need a database snapshot for this check.

人类可读输出很简洁：

```text
doctor --lint: ran 6 check(s), 1 finding(s)
  [warning] core/doctor/gateway-config gateway.mode - gateway.mode is unset; gateway start will be blocked.
    fix: Run `openclaw configure` and set Gateway mode (local/remote), or `openclaw config set gateway.mode local`.
```

JSON 输出是脚本接口：

```json
{
  "schemaVersion": 1,
  "ok": false,
  "checksRun": 5,
  "checksSkipped": 0,
  "findings": [
    {
      "checkId": "core/doctor/gateway-config",
      "severity": "warning",
      "message": "gateway.mode is unset; gateway start will be blocked.",
      "path": "gateway.mode",
      "fixHint": "Run `openclaw configure` and set Gateway mode (local/remote), or `openclaw config set gateway.mode local`."
    }
  ]
}
```

显式 lint 退出代码：

| 代码 | 含义                                                  |
| ---- | -------------------------------------------------------- |
| `0`  | 在所选严重级别阈值及以上没有发现问题。 |
| `1`  | 至少有一个发现满足所选阈值。       |
| `2`  | Command/runtime 在运行状况检查完成之前失败。   |

`--severity-min` 控制打印哪些结果和退出阈值：即使存在较低严重性的 `info`/`warning` 结果，`openclaw doctor --lint --severity-min error` 也不能打印任何内容并退出 `0`。

当更新程序运行 lint 时，低于其错误阈值的警告严重性结果将保留在单独的 JSON `warnings` 数组中。他们不会更改 lint 退出代码。更新程序在其运行历史记录中记录这些建议，包括有意的开放通道策略，因此它们在 `openclaw update status` 中仍然可用。普通独立 lint 保持选定的输出阈值。

Agent stores held after deletion-journal reconstruction appear under
`core/doctor/agent-deletion-journal`, with the store path, an `errorCode`, and a
`fixHint`. The existing `core/doctor/state-schema` check reads these holds and
missing or unreadable history from its shared-state snapshot; lint does not repeat
Doctor's database discovery or reconstruction. Run `openclaw doctor --fix` to restore verified configured stores after
backups; stores whose ownership cannot be verified remain preserved with explicit
restoration guidance. Dead-holder database leases are reclaimable during repair
and do not by themselves require adopting or deleting an agent.

如果呼叫者在检查开始之前取消状态租约获取，Doctor 会记录一条信息诊断信息，其中包含 `errorCode: OPENCLAW_STATE_LEASE_ABORTED`、经过的时间和呼叫者的信号作为其原因。低于所选阈值时，此诊断会出现在 JSON、`warnings` 和人工输出中，且不会失败 lint。这意味着没有进行检查。获取后取消和其他检查失败仍然是错误。

在更新期间，可选检查和策略建议都是警告，包括有意开放的 DM 策略。所需的配置、状态和启动检查仍然处于阻塞状态。保存的报告保留每项发现，并带有单独的有限原因；更新历史记录会保留严重性计数、判定错误以及达到其诊断界限时的显式遗漏计数。

安全结果在更新报告中保留其特定的检查标识符和补救措施。秘密迁移命令出现在长字段列表之前，因此有限诊断保留 `openclaw secrets configure` 和 `openclaw secrets apply` 后续步骤。

`PLAINTEXT_FOUND`、`REF_SHADOWED` 和 `LEGACY_RESIDUE` 是来自单独的 `openclaw secrets audit` 命令的结果。它们描述的是强化或保留的恢复材料，而不是数据库损坏。对于这些发现，独立 `secrets audit --check` 可以退出非零值；仅凭该结果并不能确定候选医生检查不合格。使用候选人记录的 lint 结果，而不是截断的 stderr 尾部，来识别更新失败。

已配置的 Codex 插件丢失或无法验证其公布的运行状况 API 会在 `core/doctor/codex-session-routes` 下生成可用性警告，并包含插件名称和修复命令。不导入不受信任的安装来检查其运行状况 API。更新程序的 `--severity-min error` 通行证会因这些警告而退出 `0`，使用与网关启动相同的警告策略。无效的配置、不安全的状态检查以及实际健康检查报告的错误都会保留其故障。缺少配置的 `plugins.load.paths` 会在 `core/doctor/final-config-validation` 下产生警告，并要求 `configured-plugin-path-unavailable` 和 `source` 中的不可用路径。权限、I/O 和其他检查失败改为使用 `configured-plugin-path-inspection-failed`，保留文件系统 `errorCode` 和错误消息，并为受影响的路径提供恢复提示。更新程序保留警告并继续。 Doctor 保留插件所有者无法检查的设置；请参阅 [ 插件修复警告](/install/update-troubleshooting#plugin-repair-warnings)。

Bare `openclaw doctor --json` exits `0` once it emits a findings payload, including when `ok` is `false`. Argument errors remain nonzero. If config parsing or database target selection blocks inspection, JSON includes `status: "blocked"`, `ok: false`, and an error finding explaining the reason, and Doctor exits `2`. If the lint runner fails before producing a report, Doctor exits `2` and emits one redacted JSON document with `ok: false`, `checksRun: 0`, and an error finding under `core/doctor/lint-inspection`. It retains the `error: { type: "cli_error", message }` field for existing consumers. This readiness shape is accepted by published updaters, including 2026.9.5, without treating an inspection failure as a successful check.

`--all` 控制在严重级别过滤之前选择哪些检查。默认的 lint 运行会排除那些更深入、更具历史性，或更可能暴露可修复旧残留的检查；使用 `--all` 可查看完整清单。`--only <id>` 是最精确的选择器，可以按 id 运行任何已注册的检查。

`core/doctor/session-snapshots` 将保留的遗留会话元数据中的过时路径报告为信息结果。即使在`--fix`下也能保留原始文件；活动会话使用当前 SQLite 状态和当前运行时技能目录。历史快照路径不需要清理或会话重置。

`core/doctor/local-audio-acceleration` 报告自动选择的本地 STT 命令、单独的 capable/requested/observed 后端证据和回退顺序，而无需加载语音模型。它会发出信息发现，因此请包含 `--severity-min info` 来显示它。

## <a id="check-selection"></a> 检查选择

```bash
openclaw doctor --lint --only core/doctor/gateway-config --json
openclaw doctor --lint --skip core/doctor/skills-readiness
```

`--only` 和 `--skip` 接受完整的检查 ID，并且可以重复。未注册的 `--only` id 会发出 `core/doctor/lint-selection` 错误发现；有效的选定检查仍在运行。在输出中使用 `checksRun`/`checksSkipped` 来确认重点门选择了您期望的检查。

`core/doctor/disk-space` checks the volume containing the operator's state directory,
including when other selected checks use a private state snapshot. It is opt-in
through `--only` or `--all`. Below 100 MiB free is an error; exactly 100 MiB through
less than 500 MiB is a warning.

要检查模型凭据，请运行 `openclaw doctor --lint --only core/doctor/auth-profiles --json`。此选择加入检查会检查共享凭据和每个配置的代理的本地身份验证存储，包括没有默认代理的队列。共享凭证问题报告一次；特工特定的冷却时间仍然归因于他们当地的商店。

`core/doctor/runtime-tool-schemas` 不会在只读 Doctor 报告中检查 OAuth- 支持的 MCP 服务器，包括分类和更新检查。即使本地状态写入转到一次性快照，检查也可以在外部服务器上轮换刷新令牌。医生以信息严重程度报告了此延迟；使用`--severity-min info`来显示它。对于 `mcp.servers` 中的服务器，针对服务配置运行 `openclaw mcp probe <name>`。从经过身份验证的服务代理轮次验证插件提供的服务器或代理本地身份验证配置文件，以便刷新的凭据与其所有者保持一致。非 OAuth MCP 架构检查仍在运行。

Workboard tool schema discovery does not open its durable store. Inspecting schemas
leaves Workboard data and PostgreSQL namespaces unchanged, including when the
private inspection state has no Workboard engine anchor.

## <a id="post-upgrade-mode"></a> 升级后模式

`openclaw doctor --post-upgrade` 在构建或升级后运行插件兼容性检查以进行链接。结果将输出到标准输出；如果任何发现具有 `level: "error"`，则退出代码为 1。添加 `--json` 为机器可读信封（`{ probesRun, findings }`），适用于 CI、社区 `fork-upgrade` 技能以及其他升级后的烟雾工具。如果安装的插件索引丢失或格式错误，JSON 模式仍会发出带有 `plugin.index_unavailable` 错误发现的信封。

Standalone builds validate compiled plugin entries against the running image's
module inventory. Those entries do not need a second copy on disk. Plugin package
boundaries still apply, and entries outside the image must have their runtime
files installed.

当已安装索引中启用的官方插件属于与升级后的 OpenClaw CLI 不同的版本组时，检查还会发出 `plugin.version_drift` 警告。按照报告的插件更新命令操作，然后重新启动网关。仅当注册表确认目标存在后，确切的 npm 引脚才会收到更新命令。独立版本的社区插件和禁用的插件被排除在外；版本漂移本身不会更改退出代码。

容器镜像启动是常规“更新后运行 doctor”流程的例外。当 `openclaw gateway run` 在新的 OpenClaw 版本上启动时，它会在报告就绪之前运行安全的状态和插件修复。如果修复无法安全完成，启动将退出，并提示你先使用 `openclaw doctor --fix` 针对相同挂载的 state/config 在同一镜像上运行一次，然后再正常重启容器。
