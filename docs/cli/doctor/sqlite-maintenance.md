---
summary: "共享状态压缩加上目标会话 SQLite 检查、导入和恢复"
title: "SQLite 维护和会话迁移"
read_when:
  - "您正在压缩或验证 OpenClaw SQLite 数据库"
  - "您正在导入、验证或恢复旧会话历史记录"
---

SQLite repairs and compaction run offline, with the Gateway stopped. The session
`inspect` and `validate` modes are read-only and can run while the Gateway is up;
they do not take the exclusive maintenance lock. Validation may add load, and
separate reads can observe new commits while the Gateway runs. This page covers
shared-state compaction and the targeted session SQLite modes.

SQLite 使通过删除而释放的页面可在数据库文件内重用。使用 `auto_vacuum=NONE` 创建的较旧数据库无法通过 OpenClaw 的例行增量回收来释放这些页面。普通的 `VACUUM` 会缩小文件一次，但保持该模式不变。在网关停止的情况下使用下面匹配的 Doctor `compact` 命令：它还启用 `auto_vacuum=INCREMENTAL`，因此日常维护可以回收以后删除的页面。压缩保留保留的数据；它不会更改会话或记录保留设置。

现在，在 Doctor 完成架构修复后，正常更新会对现有共享状态和代理数据库执行一次此转换，而维护仍然拥有已停止的网关。已使用 `FULL` 或 `INCREMENTAL` 的数据库将被保留。转换需要临时磁盘空间，并且会增加大型数据库的维护时间。可用空间不足或无法测量、不安全的文件别名以及活动的 SQLite 读取器会使用匹配的手动命令推迟此可选清理。失败的完整性检查或未经验证的转换会使更新失败，而不是针对不确定的状态重新启动。

自动检查会保守地测量可能的 SQLite 临时卷。未使用的后备卷上的空间过低或无法测量也可能会延迟转换，因为运行时无法可靠地报告 SQLite 选定的临时目录。此延迟不会停止正常更新；检查可用空间后使用报告的离线Doctor命令。

转换后，正常的有界增量回收可以返回稍后删除释放的页面。它不会重新打包部分填充的页面，因此在大型清理操作后显式离线压缩仍然有用。

在 Linux 上，已停止的网关服务在其 systemd cgroup 中仍可以有子进程。医生和更新维护保持阻塞状态，直到这些进程退出。检查服务状态和日志，并让流程所有者在重试之前停止剩余的子进程。即使网关本身作为用户服务运行，根拥有的子进程也可能需要管理员帮助。

## <a id="shared-state-sqlite-compaction"></a> 共享状态 SQLite 压缩

请参阅 [数据库模式](/reference/database-schemas) 以了解 schema 版本控制、完整性检查和降级恢复。

`openclaw doctor --state-sqlite compact` 是对 `<state-dir>/state/openclaw.sqlite` 共享状态数据库的显式离线维护。它不接受任意数据库路径，不会被正常网关操作调用，并且不是 `openclaw doctor --fix` 的一部分。该命令获取与网关启动相同的状态所有权锁，并通过验证、检查点、`VACUUM` 和最终完整性检查来保持它。当网关或另一个 SQLite 维护命令拥有该锁时，它拒绝运行。当 `OPENCLAW_ALLOW_MULTI_GATEWAY=1` 跳过每个配置的网关单例时，状态锁保持活动状态，因此操作员 shell 不需要继承网关服务的环境来进行维护以检测它。

请先停止 Gateway 并创建已验证的备份：

```bash
openclaw gateway stop
openclaw backup create --verify
openclaw doctor --state-sqlite compact --json
openclaw gateway start
```

该命令：

1. 需要共享状态路径上的常规文件。丢失的数据库报告为 `skipped` 并成功退出。
2. 在 checkpoint 或修改文件之前，验证当前受支持的 schema 版本以及 `schema_meta.role = "global"`。
3. 要求非忙碌状态下的 `wal_checkpoint(TRUNCATE)`。如果 checkpoint 忙碌，请停止任何仍在运行的 OpenClaw 进程后重试。
4. 将 `auto_vacuum` 设为 `INCREMENTAL`，执行完整的 `VACUUM`，然后再次 checkpoint。
5. 运行 `quick_check`、`integrity_check` 和 `foreign_key_check`，然后重新应用仅所有者可访问的数据库及 SQLite sidecar 文件权限。

JSON 输出报告压缩前后的数据库和 WAL 大小、空闲列表页面、页面大小和 `auto_vacuum` 值，以及回收的字节以及 `quick_check` 和 `integrity_check` 结果。 `foreign_key_check` 必须通过才能继续压实；它没有单独的成功领域。 SQLite 将 `auto_vacuum` 报告为 `0`（无）、`1`（完整）和 `2`（增量）。

如果 schema 过旧、比当前运行的 OpenClaw 构建更新，或者属于 agent 数据库，压缩都会在不发生修改的情况下失败。对于较旧的共享状态 schema，请先运行 `openclaw doctor --fix`。对于较新的 schema，请恢复兼容的备份或升级 OpenClaw。

## <a id="session-sqlite-migration"></a> Session SQLite 迁移

Session-key repair follows complete transcript-owner alias chains, including
long chains in large databases. It preserves the terminal owner's session key and
retained transcript history; shortening history is not required to bound the repair's stack.
Archived registry discovery and recovery diagnostics also process complete
inventories without expanding them into function arguments.

运行时会话行和记录位于 SQLite 中，默认情况下位于 `~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite` 中。网关启动使用 Doctor 的专有维护所有者在检查准备情况之前迁移旧会话 JSON/JSONL 文件。运行时读取仅使用当前 SQLite 状态。不可读的旧会话索引及其记录保留在其原始路径中，因此重复启动会拒绝准备并打印活动配置文件的 `doctor --fix` 命令，直到源得到修复。

要从旧的文件支持安装升级历史记录，请停止网关 （`openclaw gateway stop`），备份其状态 （`openclaw backup create --verify`），并运行 `openclaw doctor --fix`，然后使用 `openclaw gateway start` 重新启动它。

Doctor 会迁移每个配置的 `agents.entries.<id>.agentDir` 处的现有数据库，包括默认代理树外部的自定义路径和注册表中不存在的数据库。还检查配置的会话存储和保留的旧数据库。如果已配置的数据库在 `--fix` 之后仍需要架构迁移，Doctor 会报告其路径并以非零值退出，而不是打印 `Doctor complete`。

在代理架构迁移之前，Doctor 检查只读子进程中的数据库完整性。长检查每 10 秒打印一条进度线，其中包含数据库大小、已用时间和当前阶段。 Ctrl+C或SIGTERM记录中断，取消检查，等待承认的修复和清理后再退出。中断的检查不会授权下一次架构迁移；重新运行 Doctor 来完成。迁移前备份仍然可用。

`openclaw doctor --session-sqlite <mode>` 提供有针对性的检查、导入、验证和 SQLite 维护。旧版 `sessions.json` 文件是迁移源。热成绩单JSONL文件导入，导入成功后存档；归档层 JSONL 文件仍然支持工件，而不是运行时回退。

Session-import archive filenames stay within 255 UTF-8 bytes. Long names retain
a readable prefix and a stable hash; migration receipts retain the original paths
and session keys. If an older receipt names an overlong destination, Doctor treats
that destination as absent and verifies the surviving source before archiving it
under a bounded name. Keep the original files and receipts. After upgrading from
an update blocked by `ENAMETOOLONG`, rerun `openclaw update repair`.

较旧的 V2 迁移收据可以记录已完成的索引移动，无需文件标识。 Doctor 将幸存的存档与当前的 `sessions.json` 进行比较：不同的内容导入为新的旧索引。如果存档相同或丢失，Doctor 会导入历史记录，同时保留当前的 ​​SQLite 会话元数据。它不会在旧收据中创建身份字段或删除其存档。目前的索引导入后遵循正常验证和归档。此修复在运行时准备就绪之前（包括升级期间）在 Doctor 中运行。

When a plugin migration is deferred, the verified import receipt also captures
unreferenced JSONL inputs. Completing the plugin migration archives those originals
with the same identity and byte checks as indexed transcripts. A transcript's
`.trajectory-path.json` pointer moves with it. If an earlier settlement archived the
transcript but left its receipt-verified pointer behind, the next `doctor --fix`
archives the pointer too. Receipt-bound trajectory pointers whose runtime target
is missing are archived as protected diagnostics; missing trajectory artifacts
are retired from the active receipt. Conversation transcripts remain protected.
Files created after capture and changed originals are verified separately before settlement.
Startup checks only the receipt's binding to the current database, without hashing
retained sources or searching their archives. Doctor owns that verification.
An expired startup recovery lease is released and reacquired before admission and
config recovery retry.
File-era session path repair preserves those originals until their verified import
receipts finish archival, even after the pending plugin migration records clear.
Retries and read-only checks reuse the verified receipt, including transcripts
discovered outside `sessions.json`. Doctor reports one pending-plugin warning
for these retained inputs; they do not fail the completed core migration or
require `doctor --session-sqlite recover`. Warning-only results exit successfully.
After verified archival, Doctor retires the deferral receipt while keeping the
archive manifest for recovery. Disabling or uninstalling the owning plugin also
releases its pending obligation on the next import or repair. An enabled plugin
that is temporarily unavailable remains pending. Later explicit imports can
discover new legacy transcripts normally. While a receipt is still active, new
files outside that receipt remain in place; Doctor names the receipt, plugin,
and commands needed to finish the old migration and retry their import.
An active legacy JSONL outside that receipt is an advisory awaiting verification.
`doctor --fix` and `--session-sqlite recover` verify that its event identities and
contents are present in the owning agent's SQLite transcript. A prefix or subset
of a longer SQLite transcript is superseded, not a count mismatch. Doctor archives
the original and records `superseded by SQLite (N of M events present)` in its
existing migration receipt, where N is the legacy event count and M is the SQLite
event count. Missing suffix events go through the existing importer before verification;
current session settings and its active generation remain unchanged. Original
bytes stay in the migration archive for recovery. A changed, malformed, or
conflicting source that cannot be verified stays in place. A conflicting identity
or missing middle event is named in the finding. Compare those events with a
verified backup, preserve the original, and restore a corrected JSONL at the named
path before rerunning recovery. A healthy agent does not inherit another agent's failure.

Transcript verification recognizes Doctor's legacy inbound-context heading
normalization when comparing retained JSONL with SQLite. Heading-only rewrites
do not report missing content or block migration completion. Different message
bodies, event identities, and parent links still fail verification; the original
JSONL bytes remain unchanged.

When the legacy index and live transcript inputs are gone, verified historical
archives keep their existing receipts. They do not require a new legacy-index
receipt or block post-session plugin repair. The plugin's completion releases
its retained configuration.

如果原始 `sessions.json` 不可用，但已完成的导入收据仍标识当前数据库，则导入会根据收据记录的哈希值重建其源索引。它会在现有收据中记录修复，而无需重新创建 `sessions.json` 或重播会话元数据。哈希匹配源通过导入继续；已更改或无法验证的源仍然受到保护，并按路径列出。保存这些文件以供检查。

When a retained primary JSONL is missing, Doctor import and recovery compare its
recorded byte length and SHA-256 with the owning session's canonical SQLite JSONL
prefix. An exact match settles that source with a warning in the existing receipt,
preserving newer SQLite events and allowing later plugin repairs to finish. A verified
archived original remains usable through the normal archive path. Row counts and
trajectory archives alone do not prove the missing primary's contents. If the bytes
cannot be proven (including when import normalization changed their representation),
the source remains unresolved: preserve the receipt and restore the named primary
from a verified backup before rerunning recovery.

会话目录不需要旧版 `sessions.json` 来恢复其历史记录。 Doctor 从经过验证的成绩单标头和 SQLite 中获取会话所有权。对于具有挂起的插件迁移的已配置代理，它会在现有导入收据中记录源索引，而不创建新的 JSON 索引。对于未配置的代理，它会导入有效的对话并将原始历史记录移动到受保护的迁移存档中，记录每个移动。仅轨迹目录也保留在那里，而无需创建空的代理数据库。其他代理的挂起迁移不会阻止此存档。

即使 inode 或修改时间不同，具有记录的 SHA-256 和大小的恢复副本仍然有效。 `--session-sqlite recover` 在现有收据中记录其当前身份，包括不存在失败的迁移清单时。如果数据库文件被替换，恢复首先根据当前 SQLite 数据库验证保留的抄本内容，然后重新绑定收据。当验证失败时，Doctor 会在迁移分类帐中保留绑定到不同数据库的收据，记录其被取代的原因，并通过历史导入程序检查保留的原件。外部收据无法证明或阻止实时数据库。当前会话设置和已知的 archive/deletion 状态仍然具有权威性；与明确代理所有者的未索引对话将作为存档会话恢复。丢失的原件以它们无法恢复到的数据库命名。保留报告的文件并从已验证的备份中恢复不可用的原始文件，然后重新运行 `openclaw doctor --fix`。仅此警告并不能阻止更新程序重新启动网关。

Doctor 还根据记录的源哈希验证仅格式化索引更改，并根据完整存储的历史记录更改转录本。验证内容会刷新收据，而不会覆盖当前会话设置或恢复已删除的历史记录。更改的索引值和其他无法验证的插件输入将移至受保护的迁移存档，并在报告中显示其验证错误和恢复路径。对于更改的索引，Doctor 会将会话密钥和 ID 与当前 SQLite 存储进行比较，并在每个会话警告中命名不同的元数据字段。此比较并不授权重放旧值或接受更改的字节作为原始导入。快照、模型路由和完整性修复使这些历史输入保持不变，包括在插件义务完成后而其源收据仍然存在。对当前 SQLite 商店的修复仍在继续。无索引导入后出现的新索引将保留为冲突输入；它不能继承先前收据的权限。

保留的插件源冲突不会妨碍核心导入完成后网关的准备状态。医生负责维修，网关继续为 SQLite 提供服务。即使保留的输入需要修复，`inspect` 也会报告实际的 SQLite 行计数。恢复报告包括每个剩余的问题代码，并将未解决的问题与已完成的验证区分开来。

对于零字节保留的副本，恢复会列出其 `.jsonl.bak-<pid>-<timestamp>` 同级副本，并根据存储的会话验证最大的备份。缺失后缀事件使用现有的历史导入器；不会重播当前会话设置和已删除的会话。在 Doctor 归档带有可恢复警告的空原始文件之前，必须覆盖所有候选备份。备份文件保持不变。如果没有备份，带有转录行的已识别存储会话可以确定空源已被取代。如果两个来源都无法证明历史记录，Doctor 会保留该文件并命名准确的记录和数据库路径，以便在重试恢复之前从经过验证的备份中进行恢复。将移动的转录本及其备份保存在报告的原始路径中。

当记录的旧索引及其存档都丢失时，Doctor 会根据当前 SQLite 存储验证剩余的转录本，然后报告存储的转录本完整且旧索引条目仅供参考。它保留这些实时记录和迁移记录，跳过另一次导入，并允许会话后插件修复继续。它不会继续请求导入已验证的历史记录。

Doctor also discovers primary conversation transcripts omitted from the legacy
registry, including timestamp-prefixed filenames. It verifies the session header,
file identity, and logical owner before importing. A renamed or copied file keeps
its header's session identity; Doctor records a filename mismatch warning and
preserves the original bytes. If multiple files claim that identity, Doctor keeps
them separate in the protected archive and reports the conflict without merging
their histories. Known historical generations
remain attached to their existing session without changing its current generation
or settings. History with no registry owner is recovered as an archived session
only when its agent owner is unambiguous.

重新运行导入可以恢复通过早期迁移扫入受保护存档的主要历史记录。医生使用保留的迁移清单和存档的注册表谱系；它不会通过实时 SQLite 状态恢复过时的设置。原件受到保护，并记录已完成的恢复，因此以后的运行不会恢复用户明确删除的历史记录。诊断轨迹包络、​​已删除的工件、不受支持的文件、冲突的身份和不明确的所有权不会转换为对话。延迟的文件仍可用于恢复。

重复导入可能会留下一份主要转录本的多个存档副本。 Doctor 将具有相同验证大小和 SHA-256 的相同原始路径的副本视为一项历史声明。它保留一份经过验证的原件，并通过现有的恢复收据淘汰相同的副本，更新每个保留的清单。即使最近一次失败的运行没有移动任何文件，`--session-sqlite recover` 也会解决这些档案。具有不同字节的副本受到保护并在警告中命名；保留的历史冲突不会阻止更新的会话后插件修复。保留原始清单和迁移清单，同时解决这些冲突，然后重新运行 `openclaw doctor --fix`。

If a retained historical archive is missing, Doctor redirects its receipts to a
verified identical surviving archive when available. Otherwise it keeps a warning and completes
verified plugin session repair. History available only in that missing file cannot
be recovered; Doctor does not recreate it or resurrect deleted sessions. Remaining
originals and their recovery references stay protected.

Duplicate settlement indexes retained artifact paths and manifest moves once per
inventory instead of rescanning the full history for each duplicate. File-identity
and source-byte checks still run before originals are retired.

Normal Doctor combines historical transcript notices into one summary with at
most five examples across the checked session stores. `openclaw update status`
shows at most five `historical_transcript_deferred` examples per session store.
Larger groups include the total and omitted counts; current problems remain visible. For every
finding, run `openclaw doctor --session-sqlite dry-run --session-sqlite-all-agents --json`.
This summary does not retire recovery references or make missing archives eligible
for cleanup. Preserve the remaining originals and migration manifests for recovery.

`openclaw update status` rechecks recorded transcript findings against the current
files and the read-only session store. It omits resolved findings, including JSONL
originals that no longer exist and missing transcripts now present in SQLite or
whose canonical session row was pruned. Unreadable stores, uncertain legacy keys,
and unresolved originals keep their warnings. Replayed JSONL findings recommend
inspection before choosing recovery; they do not ask you to stop the Gateway
based only on a historical report. Migration manifests remain unchanged as proof
for recovery and `openclaw update cleanup`.

### <a id="changed-archived-registry"></a> 更改存档注册表

`historical_transcript_deferred` can report that an archived session registry no
longer matches its migration receipt. The receipt identifies the original file by
device, inode, modification time, size, and SHA-256; it is not an agent or install
ID. Historical archive discovery, restore, and recovery cleanup accept a device-number
change after a volume remount; inode, modification time, size, and SHA-256 must
still match. Copying, replacing, touching, or editing an archive can invalidate
that receipt.
For a byte-identical registry copied back to its recorded path, explicit
`openclaw doctor --session-sqlite recover` can record the new inode in its completed
migration receipts. The device, modification time, size, and SHA-256 must still
match, and the registry must remain an unaliased regular file with verified agent
ownership. Recovery preserves current SQLite settings and the archive's protection
and disposal status. Automatic discovery keeps its strict identity checks; changed
contents or other metadata remain deferred.

This registry-only rebind does not relocate or adopt an entire migration
archive. If `session-sqlite-import-archive` was moved to another volume and its
original path now resolves through a directory symlink, import and archive
restore refuse that topology. Copying the archived files back into a regular
directory does not by itself restore their receipt-bound identities; matching
contents alone is not enough. There is no supported automatic CLI recovery for
this cross-volume layout. Preserve the symlink, relocated archive, and
`<state-dir>/session-sqlite-migration-runs/` without edits, make a verified
backup, and contact the maintainers for assisted recovery. Include the Doctor
warning and `openclaw doctor --session-sqlite inspect --session-sqlite-all-agents`
output, but keep transcript contents and raw manifests private. Do not delete
or rewrite archives or receipts to silence the warning.

The identity format is the same in 2026.9.4 and 2026.9.5; 2026.9.5 added historical
archive discovery that checks these older receipts.

Doctor 会跳过该商店的历史记录导入并保留原始记录。此警告本身并不表示 SQLite 损坏或需要回滚。如果所有预期对话均可见，则无需执行任何操作。您可以使用 `openclaw doctor --session-sqlite inspect --session-sqlite-all-agents` 检查当前 SQLite 状态。

如果历史记录丢失，请保留指定的存档和 `<state-dir>/session-sqlite-migration-runs/`，进行经过验证的备份，并通过警告和检查输出寻求恢复帮助。将成绩单内容和原始清单保密。 `doctor --fix` 不重置未经验证的指纹；请勿删除或编辑收据以消除警告。导入尝试将跳过的结果记录在其迁移清单中，并保持现有 SQLite 会话完好无损。

### <a id="import-staging-and-validation"></a> 导入暂存和验证

公共 Doctor 迁移路径会在私有临时 SQLite 数据库中暂存转录本有效负载并执行分支和提供程序修复，而不是在内存中保留完整的历史记录。它保持原始记录不变，直到通过专有的相同文件系统移动对其进行归档，从而避免了额外的完整 `.pre-doctor` 原始副本和重写的中间文件。

对于大型历史记录，请同时为原始 JSON/JSONL 文件、临时 SQLite 假脱机以及目标数据库和 WAL 规划空间。在系统临时卷和保持 OpenClaw 状态的卷上保留可用空间；生成的 SQLite 数据库可能比原始 JSONL 更大。流式传输减少了整个历史内存压力，但单个记录仍然在内存中解析，并且 SQLite 也使用本机内存。不要单独根据 JSONL 字节数或 JavaScript 堆限制调整主机大小；没有固定磁盘、RAM 或迁移时间保证。

操作完成后，暂存将被删除，并且永远不会用作运行时存储或在中断后恢复；重试使用原始源和提交的会话数据。导入后，Doctor 会检查点并增量清理已经支持自动清理的数据库，在清理之前和之后保留完整的完整性和外键检查。如果数据库已处于增量自动清理模式，没有可用页，并且没有 WAL 进行检查点，则导入完成会对其进行一次验证并保持其内容不变。没有自动清理功能的数据库仍然需要完整的 `VACUUM` 才能启用它。增量清理会释放未使用的页面，但不会重新打包部分填充的页面；显式会话和共享状态 `compact` 模式仍运行完整的 `VACUUM`。

常规 `openclaw doctor` 传递还报告存储的 SQLite 转录本，其初始会话标头从未保留。 `openclaw doctor --fix` 在一个事务中添加当前标头并重建转录索引，同时保留现有事件 ID、父链接、行时间戳和会话列表新近度。无标头遗留或格式错误的转录本仍会被拒绝，直到其所属的迁移可以验证它们为止。

模式：

| 模式       | 行为                                                                                                               |
| ---------- | ---------------------------------------------------------------------------------------------------------------------- |
| `inspect`  | 无需导入即可读取 SQLite 计数和任何选定的旧源诊断；不需要遗留文件。        |
| `dry-run`  | 解析旧版条目和转录 JSONL 文件，统计可导入的行，并报告问题，但不向 SQLite 写入任何行。 |
| `import`   | 将所选目标的旧版条目和转录事件导入到 SQLite 中。                                      |
| `validate` | 根据 SQLite 验证选定的旧会话身份和转录内容。                                      |
| `compact`  | 对所选代理的 SQLite 数据库执行 checkpoint 和 VACUUM，以在大规模删除或归档清理后回收空闲页。    |
| `recover`  | 恢复失败的迁移运行，解决剩余的活动 JSONL 文件，并报告任何剩余的恢复问题。          |
| `restore`  | 根据记录的迁移清单从归档的转录工件中恢复数据，但不删除 SQLite 数据。                  |

选择器：

- Default：配置的默认代理存储； SQLite 检查不需要旧文件。
- `--session-sqlite-agent <id>`：一个已配置的代理，或与 `--session-sqlite-store` 配对时的预期数据库所有者（否则假设为 `main`）。
- `--session-sqlite-all-agents`：已配置代理存储加上已发现的代理存储。
- `--session-sqlite-store <path>`：一个显式 `.sqlite` 数据库或旧版 `sessions.json` 路径。

`dry-run`、`import` 和 `validate` 仅选择现有旧源。显式 `.sqlite` 路径在这些模式下不选择旧目标；它永远不会被解析或归档为 JSON。对于 SQLite 目标，使用 `inspect`、`compact` 或通过 `recover` 进行损坏恢复。从迁移清单中恢复或恢复存档源需要包含它的原始旧选择器或代理存储发现。旧版 `sessions.json` 选择器路径仍受支持，并解析到相应的 SQLite 存储以进行维护。

网关停止并备份其状态后，检查并导入遗留历史记录：

```bash
openclaw doctor --session-sqlite inspect --session-sqlite-all-agents
openclaw doctor --session-sqlite dry-run --session-sqlite-all-agents --json
openclaw doctor --session-sqlite import --session-sqlite-all-agents
openclaw doctor --session-sqlite inspect --session-sqlite-all-agents --json
```

`import` 在归档其遗留源之前验证行和转录事件计数。成功导入后，`validate` 可能不会选择任何旧目标；使用 `inspect` 查看当前 SQLite 状态。虽然旧源仍然存在，但当 SQLite 中缺少选定条目、会话 ID 不同、旧转录事件不存在或与 SQLite 冲突时，`validate` 将以非零值退出。其他 SQLite 事件不会导致验证失败。使用`--session-sqlite-store <path>`时，检查报告中是否包含预期的目标计数；不存在的旧源不会为 `dry-run`、`import` 或 `validate` 选择目标。

SQLite deletes reclaim pages inside the database first; they do not necessarily
shrink the database file immediately. After deleting or archiving large
transcripts, run `openclaw doctor --session-sqlite compact --session-sqlite-all-agents`
to checkpoint WAL files, run `VACUUM`, and report before/after database and WAL
sizes. Compaction requires a regular file with the current agent schema, its
durable database owner metadata, and no open handle in the doctor
process. The destructive `import`, `compact`, `recover`, and `restore` modes
hold the same state ownership lock as Gateway startup for their full operation;
`inspect`, `dry-run`, and `validate` remain read-only and do not take it. Stop
the Gateway first. Destructive modes fail instead of racing live writes or
racing another maintenance command. A destructive `--session-sqlite-store`
target must be inside the active state directory; set `OPENCLAW_STATE_DIR` to
the store's owning state directory before maintaining another installation.
Existing hard-linked targets are rejected because another path can share the
same database inode outside the locked state directory. The same ownership
checks cover SQLite WAL, shared-memory, and rollback-journal sidecars.
Automatic all-agent import still checks discovered paths of databases retained
after agent deletion for symbolic aliases before importing or settling archives,
while excluding those databases from mutation.

每次导入都会在将转录工件移入存档之前在 `~/.openclaw/session-sqlite-migration-runs/` 下写入一个清单。恢复引用保留在当前会话目录中，包括使用旧计算机绝对转录路径的备份。重试中断的导入可以使索引和之前存档的转录本保持可恢复状态。如果在移动工件后显式导入失败，请保持网关停止并运行恢复：

```bash
openclaw doctor --session-sqlite recover --github-issue
```

使用 `--yes` 授权在非交互式恢复期间创建问题。如果没有它，重定向输入、`--non-interactive` 和 JSON 输出将跳过提示并记录跳过问题创建的原因。

恢复选择最新失败的迁移清单，仅恢复清单的存档工件，验证受影响的目标，并在当前恢复问题仍然存在时准备经过清理的 `.failure.md` 和 `.failure.json` 报告。报告包括记录的运行 ID、故障时间戳（对于没有时间戳的较旧日志，则为 `not recorded`）、目标以及故障代码和错误。他们将当前的恢复结果与记录的迁移和恢复证据分开。早期故障和现有报告仍可用于诊断。当前问题为零的成功恢复不会准备或打开 GitHub 问题，即使它存档了被取代的 JSONL 文件。重复完成的恢复是一个干净的无操作；被阻止或不受信任的恢复工件仍然需要检查。 JSON 报告保留合并的 `issues` 证据，并为检查的目标添加 `recoveryIssues`。 GitHub 问题正文避免了转录内容、原始环境、秘密和无限制的配置。一旦问题或浏览器切换可能发布了报告，医生就会保留该私人报告工件及其标记收据。当不存在失败的迁移清单时，恢复将使用完整文件集的临时副本检查选定的 SQLite 数据库。 SQLite 可以在 `quick_check`、`integrity_check` 和 `foreign_key_check` 运行之前回滚一次性副本中的有效热日志，而原始取证文件在检查期间保持不变。恢复尝试在架构和所有者验证后修复所需索引中的损坏。架构、所有者和 I/O 错误以及失败或拒绝的索引修复会保留原始数据库并进行诊断。其他已确认的损坏或孤立 sidecar 通过使用一个 `.corrupt-<timestamp>` 后缀重命名整个发现集来保留 DB、WAL、SHM 和回滚日志文件。捕获的重命名失败会在报告失败之前回滚已移动的文件，因此不会静默分割可恢复的文件集。恢复前停止网关；复制或重命名主动更改的 SQLite 文件集是不安全的，并且在不同操作系统中的行为有所不同。对于 `--github-issue --yes`，医生使用 GitHub CLI 在 `openclaw/openclaw` 中创建问题。如果 CLI 不可用或 GitHub 明确拒绝该请求，则当其编码的 URL 保持在安全请求大小范围内时，医生可以在浏览器中打开精确的净化报告。在没有确认的情况下，医生会编写本地支持报告并跳过问题创建，而无需打印或打开预填充的 URL。不明确的提交不会重试。稍后的医生运行会协调保留的标记，而不发送另一个创建请求，因此它无法发布重复的问题。机器可读的输出包括最终的支持问题状态，但不包括私人收据或预填写的 URL。

`restore` 仍然是较低级别的撤消操作。它使用清单 `sourcePath -> archivePath` 记录，仅在原始路径丢失时将存档工件移回原处，报告独立存在的原始工件的冲突，并将 SQLite 数据库保留在适当位置。发布是独占的：验证过程中创建的文件或符号链接不会被替换。恢复会移动原始文件而不复制其内容，并且如果文件系统无法安全地发布存档，则会失败而不消耗存档。可以重试记录的中断发布，包括使用较旧的清单或在删除替换 SQLite 数据库后重试。如果恢复重新创建丢失的会话目录，则在使用存档之前重试重复其父目录持久性检查。当多个清单记录了相同的原始路径时，请在移动其中任何一个之前恢复所有候选者的计划。相同的档案是安全的副本，一个非空的遗留 `sessions.json` 可能会取代旧作者创建的空副本。不同的非空索引、不同的转录存档、无效存档以及在没有记录的先前恢复的情况下丢失的存档会阻止操作，因此恢复无法静默替换或隐藏可恢复的数据。

重新导入未更改的、清单记录的恢复索引会保留当前的 ​​SQLite 会话元数据，同时协调其转录历史记录。它不会将较新的标签、活动时间戳或当前会话指针重置为恢复的值。更改后的恢复收据会保留目标的原始收据并发出警告，而不会停止不相关的 Doctor 或会话后插件修复。不可读的恢复历史记录不再需要空的 SQLite 目标：Doctor 协调每个会话，保留其当前的元数据和生成，验证现有的记录内容，并通过正常的分阶段导入器导入新的历史记录。经过验证的原件与记录的收据一起移至恢复存档。与经过验证的 SQLite 所有者发生冲突或格式错误的历史记录将作为受保护的输入移至该存档，并带有目标警告；它没有经过进口认证或符合清理条件。未经验证的所有权或恢复证据保留原件。保留原件和收据，将指定事件与经过验证的备份进行比较，并在更正存档源并重试 Doctor 之前使用 `--session-sqlite restore`。这些规则在更新期间也适用，并保留现有的 archive/restore 路径进行回滚。当恢复历史记录可读时，具有不同文件标识的新创建的索引仍然是普通导入。保留恢复清单及其原始文件，以便医生可以区分两者。共享索引保留每个代理的 SQLite 目标的收据；仅凭另一位所有者的收据并不能确定所选目标的恢复来源。显式定制商店将其现有的 restore/import 准入保留在状态目录之外；这并不会使他们的文件符合自动恢复清理的条件。

验证迁移和当前历史记录后，使用 `openclaw update cleanup --dry-run` 检查保留的恢复数据，而无需停止网关。仅在停止网关、其他 SQLite 维护以及同一 profile/state 目录的数据库读取器后才能应用 `openclaw update cleanup` 或 `openclaw update cleanup --yes --json`。保持会话列表观察程序停止，直到清理退出：即使是只读连接也可能更改 WAL/SHM sidecar 并使验证无效。这将永久淘汰符合条件的回滚原始版本；它不会删除当前的 SQLite 历史记录或操作员备份。当保留或挂起的工件需要清单时，清单仍然保留，因此可以恢复中断的清理。恢复可区分有意处置、待清理和意外丢失的文件。请参阅 [ 更新清理 ](/cli/update#update-cleanup)。

### <a id="hard-linked-legacy-artifacts"></a> 硬链接遗留工件

当另一个硬链接引用其 inode 时，Doctor 拒绝遗留 `sessions.json` 或转录工件。该诊断命名工件路径、设备、inode 和观察到的链接计数 （`nlink`）。 Doctor 不会扫描其他链接路径。拒绝可以保护快照副本免受通过共享索引节点的更改。

对于在记录其身份进行存档之前被拒绝的旧源，请停止网关并创建经过验证的备份。将内容复制到同一目录中的 **new** 临时常规文件，并保留权限。验证副本是否具有相同的内容且链接计数为 1，然后通过报告的源路径对其进行重命名并重新运行相同的 Doctor 命令。不要就地覆盖源或创建另一个硬链接：用新副本替换其目录条目可以保留快照的内容，而无需查找其其他路径。

如果先前的迁移被中断或报告的路径是存档的恢复工件，请保留文件和清单。首先使用相同的配置文件和旧源选择器运行 `openclaw doctor --session-sqlite recover`。记录的文物取决于其原始身份；用副本替换它们可能会阻止恢复。如果恢复仍然拒绝该工件，请保留该证据作为支持，而不是替换它。

### <a id="downgrading-after-session-sqlite-migration"></a> 会话 SQLite 迁移后降级

Follow [Downgrade](/install/updating#downgrade) before starting an older release.
With writers stopped, `openclaw doctor --session-sqlite restore
--session-sqlite-all-agents` restores manifest-recorded legacy transcript
artifacts to their original paths. This supports recovery from retained originals;
it does not reverse SQLite schema migrations or replace a pre-update backup.

在 `openclaw update cleanup` 废弃这些原始文件之前运行恢复。清理后，恢复报告有意处置并且无法重新创建它们。共享状态发现使用私有只读快照（包括自定义存储），因此拒绝的恢复会使共享数据库及其 WAL 保持不变。仅在 SQLite 中创建的会话不会出现在较旧的文件支持运行时中。如果再次升级，请在导入之前使用上面的正常迁移验证序列将恢复的工件与 SQLite 行进行比较。
