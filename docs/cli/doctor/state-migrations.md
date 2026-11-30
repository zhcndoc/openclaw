---
summary: "`doctor --fix` 如何将旧的文件支持状态迁移到 SQLite"
title: "遗留状态迁移"
read_when:
  - "医生报告遗留状态迁移被阻止或中断"
  - "您需要在重新运行 `doctor --fix` 之前协调迁移冲突"
---

`openclaw doctor --fix` 拥有持久文件到 SQLite 的迁移。本页描述了每个迁移源以及当迁移源被阻止时该怎么做。

Within a repair run, Doctor reuses a successful preflight scan while the config
and plugin inventory remain unchanged. If either changes or migrations remain
unresolved, Doctor scans again without repeating preflight's detection notices
or warnings.

When an agent schema needs an upgrade, Doctor defers legacy session-entry
inspection until its stopped-writer schema repair finishes. This applies to
PostgreSQL as well as SQLite.

Before rewriting stored auth profiles, Doctor saves a verified backup of the
owning database. SQLite stores keep a single-file backup; PostgreSQL stores keep
an exact export directory with its matching anchor and original credential rows.
Doctor checks the captured credentials and rotation state against its migration
plan before rewriting either store. Keep the reported backup for recovery.
This repair runs in the candidate Doctor during an update; the installed updater
needs no change.

Legacy text imports require valid UTF-8. If a source contains malformed bytes,
Doctor warns and skips that source instead of storing replacement characters.
Independent migrations continue. The original bytes remain in the source or its
reported `.migrated` archive; recover the text from a verified backup before
retrying. Invalid Skill Workshop proposal or rollback files never restore text
into workspace skills, and their bundles remain available for manual recovery.

旧会话导入中断后，针对同一状态目录重新运行 `openclaw doctor --fix`。 Doctor 将保留的转录本与导入者修复的表示进行比较，包括旧的提供者名称和重复的会话标头。已导入的事件成功，不会重复；可以附加经过验证的缺失后缀。匹配存储完成归档并保留原始字节。正版内容冲突保留受影响的商店及其原始内容； Doctor 显示阻塞结果并记录存档验证失败。

Retained session recovery prepares archive mappings once per verification phase,
including when the legacy index is already archived. Source files are still
rechecked after asynchronous verification. Interrupted-run manifests remain
available as recovery evidence; you do not need to delete them before retrying.

Session-key repair treats paths that resolve to the same physical database as one
store, including case variants on case-insensitive filesystems. For example, an
existing `agents/BA-EA` directory can serve the configured `ba-ea` agent without
copying or deleting its transcript history. Later repairs, including Telegram
SQLite update-offset migration, can then continue normally.

对于帐户发现中不再存在的指定频道帐户，Doctor 将其旧版 `credentials/<channel>-<account>-allowFrom.json` 文件移动到现有的 `.migrated` 存档路径（如果被占用，则进行编号），将这两个路径报告为警告，并继续后续迁移。原始字节仍然可用于恢复；它们不会分配给幸存帐户。已配置帐户的格式错误的允许列表和不明确的帐户身份仍需要修复，然后才能继续迁移。更新时医生使用相同的行为。

Matrix 的一次性入站重复数据删除扫描仅在配置了 Matrix 或旧的 Matrix 状态需要检查时适用。两者都没有的全新安装不需要 Matrix 迁移或专门的网关维护。完成的扫描会保留一份持久的收据，以便以后的医生运行不会重复扫描。

6 月之前的 iMessage 缓存、Active Memory 会话切换、Nostr 总线和配置文件状态以及 Microsoft Teams 对话、民意调查、SSO 令牌和反馈学习不再从 JSON 文件导入。如果这些源仍然存在，Doctor 会保留它们并引导您通过 `2026.9.5`](/install/updating#upgrading-very-old-versions) 进行 [upgrade 并首先运行其迁移。现有的 SQLite 状态仍然具有权威性。

7 月之前的 Telegram 机器人信息、贴纸、线程绑定、更新偏移、消息、发送消息和主题名称 JSON sidecar 不再进行检查或存档。医生保留他们的文件不变，包括空的线程绑定文件。如果您仍然需要它们的状态，请恢复完整的更新前备份并在 OpenClaw `2026.9.5` 上运行 `openclaw doctor --fix`，然后再次更新。单独的 Telegram JSON 入口假脱机迁移仍会导入待处理的更新、处理声明和带有已验证备份的失败逻辑删除。

Doctor repairs pre-July Voice Wake settings, current-conversation bindings, and
plugin-binding approvals into current SQLite state. Existing current values win.
It also imports referenced OAuth credential sidecars and legacy `credentials/oauth.json`
through the auth migration owner. Original bytes are preserved in `.migrated`
archives. Doctor tries the historical key files and, in an interactive terminal,
the existing macOS Keychain entry.
If a credential cannot be decrypted, sign in again with
`openclaw models auth login --provider openai`. The named archive preserves the
original encrypted material, but restoring it does not replay a completed migration.

Retired delivery queues, ACP replay ledgers, restart notifications, the JSON plugin
install index, and sandbox container/browser registries are archived byte-for-byte.
Doctor reports each archive path and recovery instructions. Delivery payloads are
never replayed automatically: inspect the archive and explicitly resend any
still-needed message, because an earlier attempt may already have delivered it.
Missing plugins can be reinstalled using the package spec in the index archive.
Sandbox containers can be recreated through `openclaw sandbox recreate --all`.

Doctor also imports old cron job definitions and matching runtime state. Current
SQLite jobs win on ID collisions. Historical `cron/runs/*.jsonl` files are archived
for inspection; new runs use current SQLite history. These JSON formats no longer
require an intermediate OpenClaw release. Run `openclaw doctor --fix` before
updating when these importable sources are present. If a SQLite load or commit
fails, Doctor keeps the live source files for retry and reports the database error.
Update admission refuses until that import succeeds. Malformed input is archived
with recovery instructions; transient archives remain nonblocking.

Retired `subagents/runs.json` files are ignored and left untouched;
transient runs are never restored from them.

需要退役的 `room` → `groupChannel` 转换的会话记录将被拒​​绝，而不更改其原始字节。保留状态，安装OpenClaw `2026.9.5`，运行`openclaw doctor --fix`，然后再次升级。具有被忽略的 `room` 字段的当前 `groupChannel` 保持不变。

July Doctor 导入程序仍然可以编写 `provider` 和 `lastProvider` 别名。 Doctor 保留其修复，备份现有的 SQLite 行，并一起更新当前交付元数据及其查询投影。运行时读取需要修复；当前交付字段和不相关的存储值保留其值。

## <a id="legacy-state-migration"></a> 旧版状态迁移

Runtime uses `~/.openclaw/openclaw.json` unless you select explicit paths.
Doctor resolves the default layout from the current `HOME` or `USERPROFILE`,
falling back to the operating system home when neither is set.
For a default-layout install with only `~/.clawdbot`, Doctor stops the managed
Gateway and drains database work, then renames that directory to `~/.openclaw`.
Config preflight renames `clawdbot.json` inside it to `openclaw.json` when the
current filename is absent. These are same-filesystem moves, not copies;
`.env` and other state bytes stay in the directory. A second pass has nothing
to relocate.

If both directories exist, Doctor names both and leaves them for manual
reconciliation. It never merges them or leaves a legacy alias. Explicit
`OPENCLAW_HOME`, `OPENCLAW_STATE_DIR`, and `OPENCLAW_CONFIG_PATH` selectors are
unchanged. A retired JSON plugin install index is moved with the state directory
and archived by Doctor before plugin discovery.

安装的更新程序运行相同的 Doctor 修复。发布的 `2026.9.7` 保留其原始回滚路径，因此以后失败的更新可以拒绝重定位后的自动回滚。它保留移动的状态和保留的快照；在重新启动或降级之前，请遵循其候选医生恢复指南。

`openclaw doctor --fix` owns general persistent file-to-SQLite migrations. It validates and claims each recognized source, writes and verifies current-format rows, records a migration receipt, then removes the retired source. Gateway boot invokes the existing migration owners in place; node-host and local CLI startup leave general legacy repair to Doctor.

The container image entrypoint starts the Gateway directly against the mounted
state and config. Boot converges supported schemas and legacy state before
readiness; installed plugin packages converge in the background after readiness.
An unsafe required store exits with code 78 and its specific reason. Refused default
or system agents never produce a healthy readiness response. Unused legacy stores,
including loose `agent/settings.json` files without an agent owner, remain untouched
and deferred. Doctor reports the retained source and continues independent migrations;
startup reports remaining readiness advisories. An advisory never hides a separate
required-store refusal.

Doctor also converts older session-row pending-delivery, model-fallback, and
memory-flush fields to their current structured state. Published
`v2026.7.2-beta.5` wrote these fields directly into schema-v16 session rows;
stable `v2026.8.1` upgrades retain those stored values. This durable upgrade
path needs a migration even though current writers already emit structured state.
Legacy `sessions.json` imports apply the same conversion before writing SQLite,
preserving exact session IDs and archiving the original JSON bytes. This also
runs during update-time Doctor, so flat pending-delivery fields no longer block
the import with a repeated request to run `doctor --fix`.
Before rewriting an
existing database, it saves and reports a verified SQLite backup, including the
original row values. Pending reply text, destinations, intent IDs, timestamps,
and memory-flush counts retain their previous meaning; existing current values
take precedence. Obsolete retry and error details remain in the backup.
This repair changes only those state fields. Transcript locators, other raw
metadata, split snapshots, and malformed identity fields remain with their
existing repair owners; scalar repair never invents or certifies an identity.
SQLite changes only the affected top-level JSON fields, preserving unrelated
opaque values, including numeric tokens that JavaScript cannot represent exactly.
Doctor uses the existing snapshot and bounded rewrite owners. Its captured file
identity also reaches the normal database admission owner, which checks it before
changing permissions, journal mode, schema, or rows. Doctor supplies these facts
through the database owner's internal repair admission; plugin SDK options stay
unchanged. A repair cannot adopt a replacement file after its backup or begin a
mutation after its owner has retired.
Ordinary session reads require this repair instead of converting the old fields
in memory. A Doctor preview reports the affected rows without changing them and
defers further session inspection until `doctor --fix` runs. The update-time
Doctor pass performs the same repair before the candidate resumes sessions.
The migration prelude repairs scalar rows in already-readable databases before
media rewriting. Databases whose version was just advanced retain unrelated
content until a later same-version Doctor pass. Other targets that need schema,
media, or integrity preparation are retried after that preparation in the same
invocation. Standalone session import keeps its existing `doctor --fix` prerequisite
for older schemas; session recovery restores or repairs its selected database
before inspecting and converting scalar state.
If the recovered database still needs a schema upgrade, recovery reports the
`doctor --fix` prerequisite instead of claiming success.
Repair failures stop Doctor instead of becoming optional health warnings. If a
later batch is interrupted, earlier committed batches remain stored in SQLite and the
original backups remain available; rerunning Doctor repairs the remaining rows.

如果 Doctor 在代理模式或介质迁移期间中断，请停止使用该状态的其他 OpenClaw 进程并重新运行 `openclaw doctor --fix`。仅当其主机 PID 和进程启动身份证明进程已结束时，Doctor 才会收回记录的迁移所有者。未提交的数据库更改回滚；下一个阶段将恢复挂起的工作，同时保留迁移前的备份。没有进程标识的较旧租约在重试之前会保留其现有到期时间。

仅由先前拒绝阻止的步骤保留 `refusal.code: "blocked-by-prior-refusal"`，并包括 `originatingRefusal` 以及第一次拒绝的 `stepId`、原因 `code` 和人类可读的 `message`。在重试被阻止的步骤之前解决原始故障。这些字段带有 `stepReceipts`，包括 Doctor 拒绝错误；它们与 `migration_runs` 和 `migration_sources` 中的持久进口收据是分开的。较旧的执行收据可能会省略 `originatingRefusal`。如果被阻止的所有者可以独立验证其输入而无需写入，则已验证的输入错误将保留其自己的 `step-refused` 收据和警告。较早的故障仍附加为 `originatingRefusal`。 Doctor 将此应用于旧版 TUI 最后一个会话 JSON：即使较早的维护心跳退出，格式错误的输入也会保持明确。有效或不存在的输入仍会因之前的故障而被阻止。此诊断检查不会授权以后的迁移或写入。

`doctor --fix` 在其停止消息和运行状况警告中包含失败检查、拒绝代码和原因，使用与 `openclaw update repair` 相同的故障事实。它的有界摘要列出了在导数阻止步骤之前观察到的拒绝；完整的收据清单保留了完整的链。

Doctor 在预检期间导入已识别的旧工作区设置文件，然后其他迁移访问工作区状态。现有的 SQLite 设置记录获胜，包括 SQLite 中没有的里程碑。 Doctor 不会重播过时的里程碑。在删除经过验证的设置文件或中断的声明之前，Doctor 会在原始文件旁边保留其确切字节为 `<source>.migrated.<sha256>.<unique-id>`。 SQLite 迁移收据记录存档路径以及每个不同里程碑的一行 （`legacy=... canonical=...`），Doctor 也会打印该收据。由于没有 SQLite 设置记录，Doctor 会正常导入旧里程碑。成功的修复会删除运行时阻止程序；下一次运行没有要重复的工作区设置迁移。无效文件和工作区 identity/version 冲突仍处于阻止状态以供检查。

更新排练仅在其复制的状态目录中写入。演练不会复制工作区文件，因此遗留记录中保留的绝对路径仍然是只读清单。安装候选程序后，真​​正的Doctor会根据操作员的状态运行正常的导入和存档。

Skill Workshop proposals were removed. Doctor exports each pending or
quarantined proposal draft, with its support files, to the Workshop
[drafts](/tools/skill-workshop#drafts) directory
`<state-dir>/agents/<agentId>/agent/workshop-skills/.drafts/<proposal-id>/`,
then drops the proposal tables. Drafts are not live skills; review them with
`/learn drafts`, which saves the ones worth keeping through the normal
validated, versioned Workshop write. Drafts that an earlier Doctor exported to
`workshop-skills/.archive/.retired-proposals/` move to `.drafts/` on the next
run. An existing draft with the same id is never overwritten: Doctor keeps that
export where it is and warns, so you can compare the two and delete one.

Doctor 保留提案表和文件，并带有可恢复的警告，当没有配置的代理拥有提案时，它无法导出草稿，或者它发现无法安全撤消的半完成应用。这是故意的阻止，而不是失败的迁移，Doctor 仍然成功退出：按照警告进行操作。对于无主草稿，将其代理添加回配置中，或使用 `/learn` 保存整个提案目录（草稿和支持文件）并将其删除；然后重新运行 `openclaw doctor --fix` 以完成报废。在此之前，半成品申请的预申请内容位于 `skill_workshop_proposal_rollbacks` 表中。

声明文件处于复制状态之外的插件迁移将被推迟为一项插件操作。医生保留他们的档案和待处理标记完好无损，并报告延期；配置修复仍在运行。 Reef 的旧目录遵循此规则，包括其存档文件。

有意保留其文件的已完成代理删除将在更新和迁移发现期间被阻止。 Doctor 记录可恢复警告，命名代理、数据库路径和 `openclaw doctor --fix` 指导。这些商店不会阻止活跃代理的迁移或更新排练。如果共享身份验证源被保留，则其迁移记录跳过并且依赖身份验证修复等待；不相关的医生维修仍在继续。在迁移其保留存储之前恢复目标代理。待定文件删除会保留删除所有者的现有安全检查。

When deletion history is missing, Doctor reports the number of unverified stores
held back from repair. Ordinary session creation and database leases record unknown
deletion history and continue; a missing row or reconstruction receipt does not
make an agent deleted or unusable. Runtime does not recreate an empty journal on existing state.
A surviving quarantine/integrity database is evidence of prior state even when the
shared database and its registry are gone. Reopening shared state without an agent
path preserves unknown deletion history; retained external stores still need Doctor
reconstruction before maintenance.
Verified fresh SQLite setup initializes the journal normally, without a missing-history
warning. Legacy JSON session files alone do not require journal reconstruction.
Agent-directory discovery selects `openclaw-agent.sqlite` and the reserved
`incognito-openclaw-agent.sqlite` name from the agent path owner; custom database
names need a configured store, registry entry, or recorded deletion path.
Incognito runtime state stays in memory. An existing file at its reserved path
is a collision that recovery must inventory and protect, not replace or silently
activate as an in-memory store. Normal incognito admission still requires moving
or renaming that file before retrying.
Sibling reindex locks, captures, and SQLite sidecars are not separate agent stores.
Current-layout database sidecars still preserve evidence of a missing main database.
Previously recorded coordination-file holds remain preserved in recovery receipts
but do not produce held-agent warnings. Legacy reindex lock files can remain
after an upgrade; current reindex coordination is in-process, and a lock file's
presence does not mean an agent was deleted.
Session SQLite import and recovery hold existing agent databases and their sidecars
when deletion history is unavailable, preserving legacy sources without importing
or archiving them. Recorded deletion and reconstruction holds and retained plugin
inputs with import receipts remain protected.
Unreadable history does not erase readable deletion identities or recorded holds.
`openclaw doctor --fix` reconstructs a missing journal and quarantines unusable
journal records. Before removing an unusable record, it saves its original row,
including malformed JSON, and the held-store inventory under
`<state-dir>/agents/<id>/recovery/deletion-journal-<unique-id>.json`. Missing
history gets an inventory receipt in the same recovery directory. Doctor records
the maintenance holds in the existing migration tables. It leaves valid in-flight
deletions with their lifecycle owner. For regular agents, quarantine retains a
safe deletion tombstone until explicit restoration; it never resurrects a deleted
agent merely by archiving malformed cleanup details. Recovery preserves held
stores. After missing-table reconstruction, Doctor automatically restores a
configured agent's matching database after verifying its ownership metadata,
absence of a deletion record, and a rollback backup of the database and shared
recovery records. An intervening OpenClaw upgrade does not disqualify the store.
Quarantined deletion records and unconfigured or mismatched stores still require
explicit restoration. Runtime admission remains separate from Doctor's repair
holds. Review the paths and use the
noninteractive `openclaw agents add` command printed by Doctor to restore the
intended agent, or `openclaw agents delete` to confirm deletion. Restore an
unconfigured held agent first so its store is verified before deletion. For a custom database filename, restore
the original `session.store` configuration first; `agents add` refuses to create
an empty replacement when it cannot select a held store. Doctor prints the exact
restore and delete commands using the regular agent's ID, such as `main`.
The reserved system agents `openclaw` and `crestodian` cannot be added or deleted;
a deletion record for either is invalid and is quarantined. Doctor preserves
their stores and any held internal SQLite coordination artifacts without
recommending an impossible `agents add` command. Do not assign a preserved
system-agent database to a different agent ID.

这些保留是可见的警告，而不是拒绝更新：保留存储不会使其数据面临风险。如果 Doctor 无法验证自定义商店的所有者，则会导致日志不可用并报告路径。解决库存或所有权问题，然后重新运行 `openclaw doctor --fix`。

无效的配置也会导致日志不可用：Doctor 无法记录完整的恢复清单，直到它可以验证配置的所有权路径。修复配置，然后重新运行 `openclaw doctor --fix` 以在重建之前发现并保留外部存储。

`2026.7.35` 编写的完整历史共享模式早于删除日志。 Doctor 会识别该模式并在共享模式迁移期间初始化日志，然后在同一过程中迁移代理数据库。这不适用于缺少日志的现代数据库或记录的恢复保留。未经验证的删除历史存储仍保留，同时继续进行不相关的修复和更新。单独的完整性、模式和所需状态拒绝保留其现有的数据保存检查。

医生报告说，即使没有新的迁移剩余或您拒绝另一次迁移，身份验证配置文件存档恢复也会中断。如果恢复无法完成，其警告将包含失败原因并留下待恢复的源；不要删除它来消除警告。

If an identical auth-profile source reappears after migration, Doctor reuses a byte-verified archive instead of creating another copy. Missing, unreadable, or mismatched archives cannot authorize removal: Doctor preserves the source in a new archive. Changed source bytes still follow the normal migration flow, with existing SQLite credentials taking precedence.

仅当其旧收据没有凭证指纹、当前存储中没有任何迁移凭证保留且保留的存档仍与记录的源哈希匹配时，`doctor --fix` 还会修复不一致的已完成身份验证迁移。 Doctor通过正常验证的迁移流程重新导入。已完成的带有指纹的收据、幸存的迁移凭据或没有任何存档保持不变，因此在经过验证的迁移后删除凭据不会从备份中恢复它们。

Doctor 还废弃了带有空 `defaults` 和 `agents` 的无策略 `exec-approvals.json` 存根，包括没有版本的存根和仅包含套接字元数据的存根。它将确切的字节存档为 `exec-approvals.json.migrated.<sha256>.<unique-id>`，记录停用，并使现有的 SQLite 策略保持不变。当 SQLite 没有批准行时，Doctor 会导入任何非空套接字路径或令牌，以便正在运行的 exec 主机保留其凭据。中断的 `.doctor-importing` 存根使用相同的修复路径。未知字段、不受支持的版本以及非空或格式错误的策略不会被视为空存根。

对于格式错误的旧版 `exec-approvals.json`，Doctor 会保留原始字节并报告第一个验证问题，例如 `agents entry #2.allowlist[1].lastUsedAt: expected a finite number`。代理条目按 JavaScript `Object.keys` 顺序从 1 开始编号；允许列表索引从 0 开始。这可能与 JSON 文本顺序不同，特别是对于数字键。要在本地查找条目 #2，请使用 `Object.keys(JSON.parse(raw).agents)[1]`，其中 `raw` 是文件内容。诊断忽略代理密钥和策略值，并且迁移收据不包含诊断详细信息。 JSON 语法和无效的 UTF-8 收到不同的原因。

在本地修复保留的文件，然后使用相同的 `OPENCLAW_STATE_DIR` 设置重新运行 `openclaw doctor --fix`（如果之前未设置，则保持未设置）。在迁移成功之前，Exec 批准将一直处于阻止状态。在重新启动因该修复而停止的任何网关之前，显式修复退出非零，而遗留文件或中断的 `.doctor-importing` 声明仍然存在。请勿删除该文件或扩大其策略以绕过验证。

代理数据库模式升级与数据库路径以及观察到的前后版本一起报告，与介质重写无关。仅当重写记录会话或轨迹行并包含这两个计数时，才会出现媒体持久性消息。执行这两项操作的运行会报告两者；未更改的重播则不会报告任何情况。

Doctor 在执行 media/schema 迁移步骤之前解析已配置的代理数据库和自定义会话存储。该先决条件在身份验证配置文件导入、会话修复和会话后插件修复之前运行，包括在预检检查尚未注册的自定义存储时。

介质修复检测在第一个需要修复的事件处停止。修复事务在提交之前仍然验证每个转录本和轨迹行；稍后在任一存储中无效的 JSON 都会回滚介质更改。没有介质修复的数据库仍然会收到完整的验证扫描，包括在导入或恢复之后。

如果在介质修复事务开始之前另一个连接提交，Doctor 将使用 `source changed before migration transaction` 拒绝该修复。停止使用该数据库的其他 OpenClaw 进程并重新运行 `openclaw doctor --fix`。

所存储的 SQLite 转录档案的丢失文件副本会产生可恢复的警告，其中包含总数以及每个数据库最多五个示例路径。媒体和历史记录迁移仍然完成，保留存储的 SQLite blob，并保留已删除的副本。这些警告不会阻止剩余的迁移步骤或数据库准备工作。

媒体和历史指令存档检查和修复一次解码一个 JSONL 记录，因此大型 zstd 存档不需要适合一个 JavaScript 字符串。未更改的档案保留其确切的编码字节。更改的档案保留其原始编解码器；内存仍然包括存储的 blob、最大的记录和编码的替换。解码或压缩过程中的取消会留下未提交的 blob 和光标进度以供重试。

SQLite 存档修复在修复文件副本之前以有限批次提交更改的 blob。在验证该批次后，发布元数据和历史迁移游标一起提交。通过完整的存档密钥进行枚举，包括空的历史会话 ID。失败的批次报告其存档会话和生成并停止；重新运行 Doctor 在提交的游标之后恢复。在文件或游标失败之前已提交的 Blob 仍保留并等待发布。 SIGINT 和 SIGTERM 通过 Doctor 现有的维护所有者取消进一步的检查和维修批次，解决未完成的工作并尝试恢复其停止的托管网关。医生报告恢复失败和下一步恢复行动。更新使用相同的迁移并保留其现有的备份和回滚所有权。

Doctor 在更新防护和准入检查中共享其初始队列架构和所有权检查。数据库读取器使用有界工作池，包括封闭的 WAL 数据库的私有快照，因此大型队列不会在每次检查时为每个代理启动新进程。修复仍会在报告完成之前验证结果模式；只有成功恢复丢失的副本才能清除该副本的所有权拒绝。

设备对的旧版 JSON 导入会在写入之前检查命名空间容量。如果缺少的条目不适合，医生会发出警告并保持来源不变。在报告完成和归档源之前，导入还会验证源密钥和预先存在的目标密钥是否保留在 SQLite 中。保留警告使源可供检查和重试；不要删除它来消除警告，因为它可能包含 SQLite 未保留的状态。重新运行 `openclaw doctor --fix` 之前解决容量问题。

Microsoft Teams 委托的 OAuth 代币仍然从支持 6 月版本的 `msteams-delegated.json` 迁移。 Doctor 在归档源之前验证导入的凭据，并保留不同的现有 SQLite 令牌。

Doctor 还会报告共享身份验证何时仍使用旧版 `agents/main/agent/openclaw-agent.sqlite` 所有者。 `openclaw doctor --fix` 将其身份验证配置文件和运行时状态行复制到 `state/openclaw.sqlite`，验证确切的有效负载，删除源行，并仅在事务成功后记录新的所有权。身份验证解析没有双读回退：在迁移之前遗留数据库已完成；迁移后，共享状态数据库完成。搬迁后，删除 `main` 不再面临车队凭证的风险。

如果共享目标已包含具有相同凭证内容的每个旧配置文件，Doctor 会保留更丰富的目标并完成清理，包括空的旧配置文件集或较旧的行时间戳。凭证比较忽略 JSON 对象键顺序，但保留每个字段；它不按时间戳选择凭据。不同的凭据、仅源配置文件、格式​​错误的子集有效负载或不同的运行时状态行仍然存在冲突。医生姓名与配置文件 ID 冲突，以及他们的凭据是否不同、格式错误或在目标中缺失。存储元数据和运行时状态冲突单独报告；凭证值和任意元数据永远不会被打印。

停止 OpenClaw 进程并备份警告中指定的两个数据库，然后再在本地进行协调。对于每个不同的配置文件，选择要保留的凭据并使其完整条目在两个商店中一致；将仅源配置文件复制到目标中，而不替换不相关的配置文件。解决命名记录中格式错误的有效负载或不同的存储元数据和运行时状态，然后重新运行 `openclaw doctor --fix`。不要删除数据库或迁移收据来平息冲突。待重定位收据通过中断清理保留原始源摘要。重定位完成后，没有挂起的重定位收据的主代理行仍然是普通的每代理覆盖。

对于已停用的 QMD 内存后端，包括配置重写和派生工作区清理，请参阅从 QMD](/concepts/memory-builtin#migrating-from-qmd) 迁移 [。

Doctor also reclaims legacy memory reindex shadows named `<database>.tmp-<uuid>`
and their SQLite companions once the primary has been archived as `.migrated`
and no primary or primary companion remains. Every file in the shadow family
must be a regular file at least 24 hours old. Doctor previews eligible files and
declares them for migration backups. Every cleanup path also reports each file
to standard error before removing it, including automatic Doctor migrations
without a backup capture. Failed removals produce recoverable warnings.
Live indexes, current `.memory-reindex-<uuid>` shadows,
configured import sources (including aliases), and unresolved legacy recovery
files remain untouched. Newly archived indexes
become eligible on the next Doctor run. This repair runs in candidate Doctor;
the installed updater needs no new protocol.

这包括 `<state-dir>/mcp-oauth/*.json` 下已停用的 MCP OAuth 文件。修复前停止网关。 Doctor 将有效凭据导入到 `<state-dir>/state/openclaw.sqlite` 中，在两个存储都存在时保留现有的 SQLite 会话，删除过时的持久 OAuth `state` 值，并使用其收据来防止重新创建的过时文件恢复已注销的凭据。退役的 `.lock` sidecar 会阻止导入：如果 Doctor 报告所有者过时，请验证是否没有较旧的 OpenClaw 进程正在运行，删除该 sidecar，然后重新运行 Doctor。

显式修复（`--fix`、`--repair` 或 `--yes`）后，Doctor 在报告完成之前验证现有配置、默认布局和注册数据库的运行时架构准备情况，包括在注册之前迁移失败的存储。被阻止的所需迁移退出非零；停止网关和其他 OpenClaw 进程，然后重新运行修复。不相关的建议性警告（包括存档副本修复失败）不会使就绪数据库无法通过此检查。准备情况检查不会创建丢失的数据库。

Doctor 还在每个解析的代理工作区、活动沙箱工作区和显式配置的 `agents.defaults.workspace` 根中发现已停用的设置状态和中断的迁移声明。即使显式多代理名册仅使用其子目录，也会包含该共享根目录。 Doctor通过现有迁移导入`<workspace>/openclaw-workspace-state.json`；它不会将根分配给代理或移动角色和内存文件。

Gateway startup and config reloads refuse while a configured workspace still has any of these sources. Sandboxed code can write inside its sandbox workspace, so for a sandbox workspace only a state-directory attestation blocks the Gateway. A setup file inside the sandbox copy never blocks the Gateway. If it exists when that sandbox is first prepared in a Gateway process, that sandbox's turns refuse until `openclaw doctor --fix` repairs it; a file written later takes effect when the Gateway process next starts. An in-process restart keeps the earlier result.

Doctor 不再扫描、导入或删除旧的 `<workspace>/.openclaw/workspace-state.json` 布局。它的文件保持不变。通过 OpenClaw `2026.9.7` 升级并在更新之前运行 `openclaw doctor --fix` 以迁移该布局。请参阅 [ 迁移保留策略](/gateway/doctor/config-migrations#retention-policy)。

修复退出非零，同时保留的遗留状态仍然阻止代理轮流，即使其数据已经达到 SQLite。网关启动和实时配置候选者仅检查他们将使用的工作区的准备情况，而不是未使用的默认根目录。未准备好的实时候选者将被拒绝，最后的好运行时保持活动状态。停止 OpenClaw 进程，如果实时写入在持久化之前被拒绝，则保存预期的工作空间路径，并将保留的文件保留在适当的位置。重新启动之前运行 `openclaw doctor --fix`。准备情况检查永远不会导入或删除遗留状态。

## <a id="pending-plugin-migrations"></a> 待处理的插件迁移

当 Doctor 在更新或修复中运行时，请先完成该命令，然后再遵循中间插件警告的恢复建议。更新程序可能会完成包收敛并在退出之前再次运行 Doctor。

一旦安装的插件的元数据确认它没有要运行的状态迁移或检查，包括当其通道被禁用或不再具有配置条目时，Doctor 就可以完成仅安装的延迟。这会保留插件的激活设置和保存的配置。当可用包没有插件迁移合同时，旧的仅检查义务也会解决。医生使用插件 ID 和版本发出警告，并在收据中记录原因；它不声明迁移运行或更改保存的数据。仍需要检查的显式状态迁移义务和包仍然需要由插件完成。

如果已安装的插件仍未报告迁移完成，请运行 `openclaw doctor --fix`。如果无法完成迁移，请将剩余的警告报告给插件维护者。单独重复包更新并不能证明插件迁移了其保留状态。保留保留的状态和配置输入，直到迁移所有者报告完成为止。

## <a id="plugin-migration-recovery-coverage"></a> 插件迁移恢复覆盖率

预修复状态保留在 `manifest.json` 路径的消息确认 Doctor 保存了恢复副本。它仅供参考：保留该副本以供手动恢复；不需要仅仅因为副本存在而进行修复。

插件的迁移恢复覆盖范围未知的警告意味着该插件尚未声明其额外的恢复资源。这并不意味着数据丢失或插件的共享 SQLite 记录被排除。此警告可能会重新出现在每个新的恢复清单上，直到插件提供声明。删除旧的恢复副本并不能修复该问题。

将插件更新到支持迁移备份的版本。在此之前，在依赖恢复之前对其配置的数据进行单独的备份，并要求其维护者添加备份支持。插件作者应通过`collectBackupResources`声明外部文件和数据库；显式空列表适用于仅更改核心捕获状态或没有数据资源的迁移。请参阅[插件迁移合同](/plugins/sdk-migration/compatibility-policy)。

Bundled Canvas and Memory Core migrations declare their legacy data sources.
Codex declares its legacy thread-binding sidecars, and Voice Call declares its
existing SQLite call store, including a configured custom location.
Crabbox's shared SQLite records are core-captured; the retired Workboard check
leaves its legacy rows unchanged. QMD retirement removes only empty directories
and disposable stale coordination locks, so it has no additional data to retain.
These declarations prevent misleading missing-inventory warnings without hiding
warnings about failed migrations or unresolved state.

当安装的 Doctor 或更新程序创建新的恢复副本时，声明适用。它们不会将资源添加到已由较旧安装的更新程序创建的原始捕获中。保留这些保留的副本，并且不要假设较旧的捕获包含新声明的外部资源。恢复副本是手动恢复的证据；它的存在本身并不能保证自动回滚。

### Older updater recovery copies

During an update, Doctor reuses the installed updater's original recovery copy;
it does not create another full copy to expand an older inventory. The admitted
original is verified and kept unchanged. If that verification fails, Doctor
refuses repair; inspect the named recovery copy with `openclaw update status --json`
before retrying.

New declarations do not retroactively add plugin files to older recovery copies.
Do not assume automatic rollback restores external plugin data missing from the
original manifest. For manual recovery, inspect the manifest and the plugin's
migration documentation; migrated files or archives may remain in their new
locations. Undeclared third-party resources remain unknown: ask the plugin
maintainer to declare them before relying on recovery coverage.

Standalone Doctor keeps its best-effort pre-repair capture boundary. It reuses
its newest sealed standalone copy only when the retained payloads and the complete
current config, database, and declared plugin-resource inventory match exactly.
Changed or unverifiable sources take a fresh copy; an incomplete comparison never
counts as verified equality. Healthy schema bookkeeping and plugin repair planning
leave unchanged state untouched, so consecutive healthy repair runs can reuse one
copy. `--full-integrity-check` still takes a fresh capture.
This does not turn repair discovery into a read-only pass: a Doctor invocation can
still take a copy even when it ultimately reports no repairs.
Candidate validation uses disposable rehearsal state and defers plugins whose
declared migration data is outside that rehearsal; it does not create a manual
recovery copy for those disposable checks.
