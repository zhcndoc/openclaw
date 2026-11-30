---
summary: "session.maintenance 密钥、磁盘预算清理层、cron 运行保留和 SQLite 降级路径"
read_when:
  - "调整每个代理会话磁盘预算或保留截止值"
  - "在 SQLite 翻转后运行 openclaw 会话清理或降级"
title: "商店维护和保留"
---

## <a id="store-maintenance-and-disk-controls"></a> 存储维护和磁盘控制

`session.maintenance` 控制 SQLite 会话行、SQLite 转录行、归档制品以及轨迹侧车文件的自动维护：

| 键                     | 默认值               | 笔记                                                                                             |
| ----------------------- | --------------------- | ------------------------------------------------------------------------------------------------- |
| `mode`                  | `"enforce"`           | 或 `"warn"`（报告期限、计数和磁盘预算策略而不应用它们）                   |
| `pruneAfter`            | `"30d"`               | 过期条目的年龄截止时间                                                                            |
| `archiveDashboardAfter` | `"7d"`                | 仪表板存档截止； `false` 或 `0` 仅禁用此触发器                             |
| `maxEntries`            | `5000`                | 当保护允许时，限制未归档的会话行                                            |
| `preserveRecent`        | 已禁用              | 不活动窗口保护交互式会话及其历史生成； `false` 禁用 |
| `resetArchiveRetention` | 保留（无年龄截止时间）  | `*.reset.*`/`*.deleted.*` 转录归档的年龄截止时间；设置时长后会启用删除       |
| `maxDiskBytes`          | `10gb`                | 每个 agent 的会话磁盘预算；`false`、`0` 或 `"0"` 可禁用                                   |
| `highWaterBytes`        | `maxDiskBytes` 的 80% | 清理后的目标；零解析值使用默认值，负数无效            |
| `coldStorage.enabled`   | `true`                | move eligible inactive transcript payloads to compressed JSONL files in a background worker       |
| `coldStorage.afterDays` | `30`                  | 冷存储的正整数不活动截止天数                                       |

The Gateway applies configured reset/deletion archive expiry at startup and once
per minute, independently of cron and cold storage. `mode: "warn"` and disabled
archive retention preserve these archives from age-based deletion. Live references
and pending publication protect both the canonical archive and its derived file.

重置边界会启动一个新的历史记录窗口，而不删除较早的转录本行。当会话轮换提前直播时`sessionKey -> sessionId`映射，之前的SQLite会话、记录、轨迹和搜索行也保留；普通条目和会话列表仅显示实时映射。保留的重置历史记录受磁盘预算限制，而不是受磁盘预算限制`resetArchiveRetention`，仅老化档案工件。显式删除则不同：它将压缩的记录存档存储并验证在SQLite在删除已删除会话的行的同一事务中。然后它发布、同步并读回派生的`*.jsonl.deleted.<timestamp>.zst`当 zstd 可用时，报告成功之前的文件。

如果在删除提交后存档文件导出失败，其存储的存档将保留在 SQLite 中以供重试。创建不相关的新会话不会重试导出或因此失败。解决文件错误后重试删除以发布保留的存档，即使已删除的会话已经不存在。

Archive admission allows at most 128 outstanding claims. Archive and transcript
reconciliation tasks request retirement after three minutes. Their FIFO slots,
database leases, and temporary files remain owned until the worker physically
exits. If retirement is still pending after five seconds, a Gateway running under
a verified native service can request a fresh-process restart. A second recovery
within five minutes is report-only; unmanaged or unsupported deployments are
always report-only. If archiving reports overload, let pending work finish before
retrying. If it remains stuck without automatic recovery, restart through the
service owner before retrying.

Archiving a session changes its visibility and retention metadata while keeping
its transcript rows in SQLite. Converting reclaimed history to a transcript
archive replaces those rows with a compressed transcript blob in SQLite's
`session_transcript_archives` table and a derived JSONL file in the sessions
directory. The compressed payload therefore still occupies database space; the
file is not its only copy. Runtimes without zstd support write plain JSONL
reset/deletion archives. [Cold transcript storage](/reference/session-management-compaction/maintenance#cold-transcript-storage)
moves inactive transcript payloads entirely out of SQLite; `pruneAfter`
controls session retention, and `resetArchiveRetention` controls reset/deletion
archive deletion.

`maxDiskBytes` 强制执行使用物理字节：每个代理 SQLite 主文件、其 `-wal` 文件以及代理会话目录中的计数文件。它从不估计行 JSON 大小或从该总数中减去逻辑行大小。这是清理预算，而不是有保证的物理上限：受保护的历史记录和尚无法回收的数据库页面可以使使用率保持在目标之上。

网关模型运行检查会话（匹配 `agent:*:explicit:model-run-<uuid>` 的密钥）获得单独的固定 `24h` 保留。此修剪是压力门控的：它仅在达到会话条目 maintenance/cap 压力时运行，并且仅在全局过时条目 cleanup/cap 步骤之前运行。其他显式会话不使用此保留。

当组合物理使用量超过 `maxDiskBytes` 时，`mode: "enforce"` 首先回收可检查点数据库空间，然后删除最早保留的 reset/delete 归档。如果使用率仍高于 `highWaterBytes`，则它会按 `sessions.updated_at` 遍历历史 SQLite 会话，最旧的在前。历史意味着会话 ID 未被实时会话条目、路由目标或 admitted/in-flight 运行引用。对于每个受害者，清理将压缩存档存储在同一写入事务中，删除会话行及其转录本、轨迹、活动、索引和 FTS 投影。它在提交后发布、同步并读回派生文件。这包括包含轨迹事件但不包含转录事件的会话。如果这些层不足，清理操作将永久删除记录存档原因为 `active-session-cap` 的最旧会话。手动、遗留、年龄保留、陈旧仪表板和恢复档案保护每一代历史。清理会在删除时重新检查条目身份和准入参考，在每个受害者之后重新测量物理使用情况，并在 `highWaterBytes` 处停止。

提交的写入和删除首先落在 WAL 中。 Cleanup 尝试在不等待读者的情况下截断它。如果截断被阻止，则在 PASSIVE 检查点将每个观察到的 WAL 帧复制到主数据库后，可以继续进行清理；部分检查点仍然推迟清理。增量真空从主文件返回符合条件的空闲尾页。尚未回收的保留 WAL 字节和页仍会在下一次物理测量中计数。 `mode: "warn"` 报告当前物理超额情况，无需设置检查点、写入存档或删除行。

对于大量清理后的完整文件重写，请使用Doctor的离线[`--session-sqlite compact`模式](/cli/doctor/sqlite-maintenance#session-sqlite-migration)。它检查 WAL 并运行 `VACUUM`；它不会选择其他历史记录进行删除或用摘要替换对话内容。在更改大型安装上的保留之前，请参阅 [ 在副本上测试清理 ](/cli/sessions#test-cleanup-on-a-copy)。

按需运行维护：

```bash
openclaw sessions cleanup --dry-run
openclaw sessions cleanup --enforce
```

`maxEntries` counts unarchived session rows; archived rows do not consume the cap. Cleanup archives the oldest eligible ordinary sessions until the unarchived total reaches `maxEntries` or no eligible victims remain. Pinned sessions, active or admitted work, model-locked sessions, and durable external conversation pointers such as group sessions and thread-scoped chat sessions remain protected, so protected rows can keep the unarchived total above the cap. Synthetic runtime entries (cron, hooks, heartbeat, ACP, sub-agents) remain disposable and can still be removed once they exceed the configured age, count, or disk budget. The exception is a sub-agent session whose run is still running or whose completion is still owed to its requester: it stays protected until the requester settles that completion, even after the child's own cleanup has finished. Isolated cron runs use a separate `cron.sessionRetention` control, independent of model-run check retention.

每个新档案都会自动记录一个结构化的原因。显式归档操作记录`manual`； count-cap 和 stale-dashboard 维护记录各自的原因； `pruneAfter` 使用 `age-retention` 归档符合条件的持久会话，同时删除一次性自动化；恢复档案记录`restart-recovery`。 Control UI 提供了人类可读的解释。缺失或未识别的原因被视为受保护的遗留状态而不是推断的。

`--dry-run` 预览未归档行上限并识别满足该上限的未受保护行； `--enforce` 立即应用该清理，但不会删除保护。要减少受保护的历史记录，请取消存档、取消固定、等待活动工作完成或显式删除您不再希望保留的会话。

普通网关通过会话访问器写入流，该访问器通过运行时写入器路径序列化每个代理 SQLite 突变。运行时代码应该更喜欢 `src/config/sessions/session-accessor.ts` 中的访问器帮助器；旧版 `sessions.json` 帮助程序是迁移和离线维护工具。当网关可访问时，非空运行 `openclaw sessions cleanup` 和 `openclaw agents delete` 将存储突变委托给网关，以便清理加入同一写入队列； `--store <path>` 是选定旧存储的显式脱机修复路径，并且始终保留在本地（与 `--dry-run` 一样）。 `maxEntries` 清理是针对生产规模的存储进行批处理的，因此在下一次高水位清理重写之前，未归档的数量可能会短暂超过配置的上限。在网关启动期间读取不会修剪或限制条目。普通条目会在下一个年龄边界写入合并的后台通行证，并在数据库连接保持打开状态时进行 30 分钟的定期重新检查，因此保留可以在没有进一步流量的情况下运行。不变的 age/count 事实让写入跳过维护候选扫描。 `openclaw sessions cleanup --enforce` 立即应用上限并修剪旧的未引用的遗留记录、检查点和轨迹工件，即使没有配置磁盘预算也是如此。

后台计划在编写器事务之外进行准备，然后在提交之前重新检查所选行、副本版本和会话保护。不相关的写入不会取消计划。在维护暂停之前，冲突的输入最多会收到三次立即计划尝试，直到稍后写入；解决的拒绝保留工人的联系。保留策略和存储的数据格式保持不变。

Automatic age retention scans at most 64 candidates per pass and releases the
writer queue between settled passes. It finishes the age scan before applying
the session-count cap, including when protected entries fill a page. Large
backlogs therefore converge through several bounded passes while foreground
writes can proceed between them. Each scan keeps its original age cutoff;
newly due entries retain their deadline for the next scan. Explicit cleanup
remains exhaustive.

OpenClaw 不再在 Gateway 写入期间自动创建 `sessions.json.bak.*` 轮转备份。当前 schema 会拒绝旧的 `session.maintenance.rotateBytes` 键，而 `openclaw doctor --fix` 会将其从旧配置中移除。

迁移恢复原始文件和精确的前 Doctor 恢复文件与普通会话保留是分开的：它们被排除在实时会话磁盘预算之外，并且不会自动过期。验证升级后，使用`openclaw update cleanup --dry-run`在线检查。显式离线[更新清理](/cli/update#update-cleanup)可以废弃已验证的原始文件，而无需删除当前的SQLite历史记录；从磁盘预算中排除并不是删除权限。

转录变更会通过 session accessor 和 SQLite writer 队列进行。 每次变更都会在其提交事务中验证活动运行的持久 writer 声明， 因此被取代的运行无法写入转录。

插件生命周期清理会在加载条目和保存的快照之前从元数据中选择旧的匹配会话。它在页面中规划孤立的转录窗口，释放页面之间的读取事务。归档准备后，删除仍会重新检查当前引用、所选条目、转录快照和实时生命周期权限。此计划变更无需迁移更新；保留和存档持久性不变。

### <a id="cold-transcript-storage"></a> 冷转录本存储

Cold storage is enabled by default after 30 inactive days. It keeps older
transcript payloads in compressed `.jsonl.zst` files while retaining their
session identities in SQLite. These are the defaults:

```json5
{
  session: {
    maintenance: {
      coldStorage: { enabled: true, afterDays: 30 },
    },
  },
}
```

Both current and historical transcript windows can qualify once their activity
is older than `afterDays`. Recent activity or a running status on the logical
session protects its current window; historical windows use their own activity
and running status. Recovery ownership, actual run admissions, and explicit
history references such as checkpoints continue to protect the required
windows. Archiving, pinning, or unpinning a session by itself preserves its last
activity time. Restoring the session to the active list refreshes that time.
The Gateway checks at startup and once a minute, running
background batches with work budgets of 128 transcripts and 64 MiB without
requiring a new message. Changes to these settings apply to future work without
restarting the Gateway; turning the feature off does not discard or strand
existing cold history.

`coldStorage.enabled` is a separate, default-on policy. It runs even when
`session.maintenance.mode` is `warn`; that mode controls age, count, and
disk-budget cleanup. Disable `coldStorage.enabled` to stop future extraction.

Bounded chat history pages and initial message subscriptions use navigation rows
in SQLite to read the selected archive chunks. Older archives awaiting navigation
backfill still restore on these reads. Bulk `sessions.preview` requests keep payloads archived
and return an explicit `cold` status so menu prewarming cannot refill the database.
Session lists also keep cold payloads archived. When transcript title fields are
not already cached, lists use session metadata and omit last-message previews
until the history is restored.
Low-level synchronous transcript APIs instead return a
restore-required error while a transcript is cold; their callers must await
asynchronous restoration first. Storage and usage inventory can count cold
transcripts without restoring them. Usage refreshes and exact-range reports read
verified archive chunks directly when existing rollups cannot answer the request;
they keep transcript payloads cold and store results in the existing usage cache.
Full raw-transcript reads, exact event matching, message-presence checks, and
latest-assistant text reads also consume verified archive chunks without restoring
payloads. Matching preserves newest-first selection and active-branch membership;
a stale active projection still uses restoration and reconciliation. These reads
verify the entire archive before returning a result, so corruption cannot look
like missing history. Repeated reads decompress the archive again rather than
keeping its payload resident. Conversation writes, model-context reads, and activity-summary
generation can restore the transcript.
Archive/unarchive notifications check recap freshness before loading a transcript;
a current recap does not trigger restoration. New activity and terminal runs still
request recap work.
Text search excludes cold transcript contents and
reports how many archived transcripts it excluded; restored transcripts become
searchable again. Doctor's canonical session-key repair restores affected cold
generations through their physical store owner before copying or archiving history,
including keys retained from a renamed agent. Archive verification failures preserve
the cold history and stop that repair. Other imports and cross-store repairs require
restoration before copying history.

After restoration, the running Gateway keeps that transcript hot for 24 hours
to avoid repeatedly extracting recently viewed history. This cooldown is local
to the process and resets when it restarts. Large transcript windows use ordered,
independently checksummed chunks. Each uncompressed JSONL file, including its
restoration metadata, is bounded to 64 MiB. Reads and restores process one chunk
at a time; the window leaves SQLite only after every chunk is durable and verified.
Restore preparation verifies the chunk manifest and compressed hashes, then decodes
and prepares each bounded batch before writer admission. Restoration retains the
navigation rows and reuses their metadata, committing at most 256 archive records
per transaction. Other sessions can write between batches. The cold marker remains
until every record and chunk total is verified and committed, so readers continue
using the complete archive. An interruption leaves the session cold; retrying
replays the archive and rebuilds its search rows. Restore requests share the
existing archive-worker queue across agent stores.
One large window can exceed the normal background byte budget because its archive
publication is atomic. Payload and search cleanup release the writer between
units of at most 256 rows; embedded archive cleanup releases it after each chunk.
Queued foreground writes can run between units. Interrupted cleanup resumes from
the existing cold marker, and restoration cancels further cleanup.

Selection reads window metadata and transcript endpoints. The worker checks event sizes
only when preparation reaches that window within the pass's byte budget, outside the
batch selection transaction. Commit protection reads selected window owners and
cross-generation references; unrelated canonical entries stay encoded.
Cross-generation references are the previous session and compaction checkpoints.
Usage-family lineage only groups usage reports, which read cold history, so idle
past runs of an active rotating session (such as a frequent cron job) can cool.

Before building an archive, the worker checks the largest original event. An event above
64 MiB skips envelope preparation and leaves the transcript in SQLite, while
the batch continues with later candidates. The warning includes the session ID
and a lower bound on the envelope bytes. Oversized rejections have a process-local
24-hour cooldown to avoid repeated size checks and warnings; after a restart,
the worker checks the stored byte counts again without unpacking known-oversized
events. An event whose encoded envelope and restore metadata cannot fit one chunk
also stays in SQLite. Existing single-file archives remain readable unchanged.

The worker writes, syncs, and verifies an immutable archive before a guarded
transaction records its location. Readers then use the complete archive while
background cleanup clears the retained navigation rows' payloads and search index.
The archive preserves the original serialized events and their restore
metadata. A failed or interrupted preparation leaves the SQLite transcript
intact. A file published before an uncommitted transaction may remain as an
unreferenced archive.

Cold archives live under the agent's session artifact directory in `cold/`.
They are authoritative history, not disposable caches. Reset/deletion archive
retention and ordinary disk-budget pruning do not delete them. Files remain
after a transcript is restored so an in-progress backup can still capture its
original snapshot. Consequently, cold storage reduces the working database;
it does not guarantee that total disk usage shrinks on every pass. Background
maintenance checkpoints SQLite and reclaims free pages in bounded worker
passes, including later passes with no new archive candidates. Physical
database size therefore shrinks gradually; readers can delay reclamation.
Archive-pruning free-page passes wait for queued foreground writes before
reserving the writer. A pass that has already started finishes before the next
write; slow storage commits and checkpoints can still delay that write.
Use Doctor's offline `compact` operation when a full rewrite is needed.

If any archive chunk is missing or its recorded size or hash does not match, reading
or restoring that transcript fails explicitly. OpenClaw does not substitute an
empty transcript. Restore the matching file from a backup, or restore a
complete supported database backup; a checksum cannot reconstruct deleted
bytes. Keep independent backups before enabling extraction.

当存档丢失时，不需要转录内容的更新也可以成功。它保留了冷参考；更新包不会恢复丢失的历史记录。

支持完整存档、SQLite 快照和 Git 备份的备份命令在其私有数据库副本中嵌入经过验证的冷负载。他们恢复的数据库是独立的，不需要原始存档目录。启用冷存储后，后台维护会将这些嵌入的压缩有效负载移回经过验证的存档文件，从而回收其数据库空间。这不会将脚本解压到事件行中。设置将这些移动与新存档的记录分开报告。直接数据库复制也需要 `cold/` 文件；请参阅 [ 备份冷记录 ](/install/backups#cold-transcript-backups)。

Cold storage began with [agent schema 20](/reference/database-schemas/agent-schema-history#cold-transcript-storage);
chunked windows require [agent schema 37](/reference/database-schemas/agent-schema-history#agent-schema-37).
The forward migration adds an empty chunk table without rewriting existing
transcript or archive rows. PostgreSQL agent stores use the same chunk contract.
Use the supported update path and a verified pre-upgrade backup. An older
build must not open a database after cold payloads have moved out of its event
table, so lowering the schema marker is not a downgrade procedure.

### <a id="downgrading-after-the-sqlite-flip"></a> 在 SQLite 切换后降级

停止网关并备份其状态。使用当前支持 SQLite- 的 OpenClaw 版本，在启动旧的文件支持版本之前恢复存档的旧会话存储和转录工件：

```bash
openclaw doctor --session-sqlite restore --session-sqlite-all-agents
```

迁移存档导入了热转录本 JSONL 文件，并经过验证、完全覆盖了 `session-sqlite-import-archive/` 中的旧版 `sessions.json` 存储。覆盖不完整或阻碍迁移问题的遗留商店仍然存在。较旧的文件支持运行时在启动前需要 `sessions.json` 及其 `sessionFile` 路径引用的工件位于其原始位置。

恢复使用迁移清单，仅移动原始路径丢失的已记录存档工件，报告冲突而不是覆盖现有文件，并保留 SQLite 数据库以进行正向恢复。

无法再从迁移存档中恢复由 `openclaw update cleanup` 废弃的原始数据。恢复报告有意处置或待清理，而不是将其视为意外丢失的文件。如果您在处置后需要旧工件，则需要包含旧工件的独立备份；请参阅 [ 更新前备份](/install/updating#before-updating-create-a-verified-backup)。

恢复不会导出迁移后仅在 SQLite 中所做的更改。 SQLite 翻转后创建的会话仅是 SQLite-，并且不会出现在较旧的文件支持运行时中。如果您在降级后重新升级，请再次运行 Doctor 检查和验证序列，以便 OpenClaw 可以在导入之前验证恢复的旧工件。

## <a id="cron-sessions-and-run-logs"></a> Cron 会话和运行日志

隔离的 cron 运行创建自己的会话 entries/transcripts 并具有专用保留：

- `cron.sessionRetention`（默认值为 `"24h"`）会从存储中清理旧的隔离 cron 运行会话；设置为 `false` 或 `"0h"` 等零时长值可禁用此功能。
- 终端运行历史记录保留 7 天（`lost` 行保留 24 小时），每个作业和历史记录类强制执行最新的 2000 行作为附加上限。

精确的 cron 运行行仅保留其自己的会话 ID 沿袭，同时共享基本作业的使用系列密钥。网关的 7 天会话注册表扫描会小批量读取和修剪行，因此包含超大继承族列表的旧行可能会过期，而无需将整个存储加载到内存中。现有行不会被重写；主动工作保护和成绩单存档仍然适用。

当 cron 强制创建新的隔离运行会话时，它会在写入新行之前清理先前的 `cron:<jobId>` 会话条目：它携带安全首选项（thinking/fast/verbose/reasoning 设置、标签、显示名称）和显式用户选择的 model/auth 覆盖，但会删除环境对话上下文（channel/group 路由、send/queue 策略、海拔、原点、 ACP 运行时绑定），因此新的隔离运行无法从旧运行继承过时的交付或运行时权限。
