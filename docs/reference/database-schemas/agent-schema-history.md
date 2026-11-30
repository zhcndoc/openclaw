---
summary: "每个代理数据库架构版本、它们的更改以及它们的第一个版本"
read_when:
  - "查找哪个版本首先发布了代理架构版本"
  - "规划创建者命名空间或参与者身份迁移"
title: "代理架构历史记录"
---

## <a id="agent-schema-history"></a> Agent 架构历史

**发布于** 命名包含每个更改的第一个稳定版本标签，或者当尚无稳定版本包含它时命名第一个 beta 标签。多个架构更改可以首先在编写更高版本的版本中一起发布。 `Unreleased` 保留用于稳定版和测试版标签中都没有的更改。计划升级时使用目标版本的历史记录：已安装版本的 `openclaw update --dry-run` 不会显示目标的迁移计划。较旧的构建拒绝较新的模式；回滚需要经过验证的升级前备份及其匹配的版本，而不仅仅是重新安装旧的软件包。

| 版本 | 变更                                                                                                                                                                                                                                                 | 发表于 |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------ |
| 1       | 初始的每个 Agent 存储（[#88349](https://github.com/openclaw/openclaw/pull/88349)）                                                                                                                                                                    | `v2026.6.1`  |
| 2       | 内存索引标识（[#104449](https://github.com/openclaw/openclaw/pull/104449)）                                                                                                                                                                    | `v2026.8.1`  |
| 4       | 会话和转录内容移入 SQLite（[#98236](https://github.com/openclaw/openclaw/pull/98236)）                                                                                                                                                 | `v2026.8.1`  |
| 5-6     | 终端新鲜度和状态生命周期（[#104859](https://github.com/openclaw/openclaw/pull/104859)）                                                                                                                                                   | `v2026.8.1`  |
| 7       | 每个条目的生命周期状态投影（[#106151](https://github.com/openclaw/openclaw/pull/106151)）                                                                                                                                                    | `v2026.8.1`  |
| 8       | 每个转录会话的来源信息（[#106766](https://github.com/openclaw/openclaw/pull/106766)）                                                                                                                                                        | `v2026.8.1`  |
| 9       | `STRICT` 表（[#108663](https://github.com/openclaw/openclaw/pull/108663)）                                                                                                                                                                          | `v2026.8.1`  |
| 10      | 物化的活动转录路径（[#108851](https://github.com/openclaw/openclaw/pull/108851)）                                                                                                                                                     | `v2026.8.1`  |
| 11      | 持久化投递、对话地址和心跳结果（[#109636](https://github.com/openclaw/openclaw/pull/109636)， [#95838](https://github.com/openclaw/openclaw/pull/95838)， [#109999](https://github.com/openclaw/openclaw/pull/109999)） | `v2026.8.1`  |
| 12      | 会话拥有的 ACP 父流事件                                                                                                                                                                                                                 | `v2026.8.1`  |
| 13      | 持久化转录重写水印                                                                                                                                                                                                                  | `v2026.8.1`  |
| 14      | 逻辑会话节点、生成窗口和节点拥有的工件外键                                                                                                                                                                        | `v2026.8.1`  |
| 15      | Board 和会话共享表                                                                                                                                                                                                                       | `v2026.8.1`  |
| 16      | 废弃旧版顶层转录媒体字段                                                                                                                                                                                                       | `v2026.8.1`  |
| 17      | 在移除最后一个写入方和路由臂之后，废弃无租户的每个 Agent 租约表（[#121113](https://github.com/openclaw/openclaw/pull/121113)， [#121615](https://github.com/openclaw/openclaw/pull/121615)）                                | `v2026.8.1`  |
| 18      | 现有会话拥有的聚合中规范化的参与者身份命名空间和显式未知的历史输入时间 （[#130661](https://github.com/openclaw/openclaw/issues/130661)）                                                         | `v2026.8.1`  |
| 19      | 源合格的不可变会话创建者；历史模糊性仍然未知                                                                                                                                                                      | `v2026.8.1`  |
| 20      | 权威的冷记录存档，具有精确的恢复元数据和独立的备份有效负载                                                                                                                                              | `v2026.9.5`  |
| 21      | 通过事务节点、窗口和主键失效进行增量存储会话验证                                                                                                                                                       | `v2026.9.5`  |
| 22      | 用于会话本地删除和协调的精确转录 FTS 行所有权 （[#153834](https://github.com/openclaw/openclaw/pull/153834)）                                                                                                         | `v2026.9.6`  |
| 23      | 选择性转录压缩、二进制内存嵌入和稳定的内存全文索引标识                                                                                                                                               | `v2026.9.6`  |
| 24      | 存储的会话热点事实与关键差异、技能和系统提示快照分开                                                                                                                                                                | `v2026.9.7`  |
| 25      | 会话编写者验证自己的行；脱机导入和修复显式排队准入工作，而不是按写入失效触发器                                                                                                          | `Unreleased` |
| 26      | 用于会话维护、转录导航鉴别器和上下文引擎发件箱状态的便携式查询列                                                                                                                                  | `Unreleased` |
| 27      | 通过 SQLite 重建和 PostgreSQL 生成，显式上下文引擎发件箱入队序列保留 FIFO                                                                                                                                      | `Unreleased` |
| 28      | Smaller transcript/conversation indexes and primary-key storage for memory origins                                                                                                                                                                     | `Unreleased` |
| 29      | Retire redundant reaction and unused last-interaction indexes without changing retained rows                                                                                                                                                           | `Unreleased` |
| 30      | Brotli trajectory payloads with per-row codec markers and logical-byte retention                                                                                                                                                                       | `Unreleased` |
| 31      | Memory publication advances the index revision once per committed batch instead of once per source or chunk row                                                                                                                                        | `Unreleased` |
| 32      | Set-based PostgreSQL vector decoding with one TOAST materialization; metadata-only SQLite advance                                                                                                                                                      | `Unreleased` |
| 33      | Approximate PostgreSQL memory vector search with generated binary sketches and exact cosine reranking; metadata-only SQLite advance                                                                                                                    | `Unreleased` |
| 34      | Native PostgreSQL index ordering for non-null keys; metadata-only SQLite advance ([#183015](https://github.com/openclaw/openclaw/pull/183015))                                                                                                         | `Unreleased` |
| 35      | Native PostgreSQL ordering for predicate-proven non-null partial-index keys; metadata-only SQLite advance ([#183443](https://github.com/openclaw/openclaw/pull/183443))                                                                                | `Unreleased` |
| 36      | Indexed PostgreSQL exact-path memory candidates with unchanged ranking; metadata-only SQLite advance                                                                                                                                                   | `Unreleased` |
| 37      | Ordered cold transcript archive chunks with a 64 MiB uncompressed bound per file                                                                                                                                                                       | `Unreleased` |
| 38      | PostgreSQL full-text search splits punctuation-joined tokens like SQLite FTS5 ([#183547](https://github.com/openclaw/openclaw/pull/183547)); metadata-only SQLite advance                                                                              | `Unreleased` |
| 39      | Retained cold transcript navigation for bounded history reads without restoration                                                                                                                                                                      | `Unreleased` |
| 40      | Durable session creation receipts bound to the original session incarnation                                                                                                                                                                            | `Unreleased` |
| 41      | Active transcript byte and dependency facts in an initially empty companion table                                                                                                                                                                      | `Unreleased` |
| 42      | Opt-in aggregate successful tool usage scores, without transcript backfill                                                                                                                                                                             | `Unreleased` |
| 43      | Pending-input terminal causes and original-source storage; legacy user Stop and dismissal facts become `user-stop` without changing accepted message bytes                                                                                             | `Unreleased` |
| 44      | Optional `session_members.access` invitation levels; existing memberships retain null access                                                                                                                                                           | `Unreleased` |
| 45      | Private nullable archive occurrence marker on the logical session node; no historical issuance                                                                                                                                                         | `Unreleased` |

Schema 1 首次出现在 `v2026.5.30-beta.1` 中，也是由扩展稳定版 `v2026.7.35` 编写的。版本 2、4、5-6 和 7 是仅供开发的中间版本，其更改首先随 `v2026.7.2-beta.1` 中的模式 8 一起发布。版本 3 是合并到版本 4 中的未交付的开发步骤。Schema 9 首次出现在 `v2026.7.2-beta.2` 中。

交付的 schema-1 代理数据库包含缓存、身份验证和内存数据，而不是 SQLite 会话表。 [7 月保留策略](/gateway/doctor/config-migrations#retention-policy) 仍支持其升级。包含会话表和架构版本低于 8 的早期开发布局、`session_transcript_files` 缓存以及基于会话密钥的转录本搜索索引将不再迁移。 Doctor 保留这些数据库并在修复之前拒绝。保留状态目录和配置的完整副本，包括共享代理注册。针对该副本运行 `openclaw doctor --fix` 和 OpenClaw `2026.9.7`。如果 Doctor 由于无法验证其所有权而持有商店，请按照其报告的明确代理恢复说明进行操作，然后在升级副本之前重新运行 Doctor。仍然支持 Schema-8 和更高版本的会话迁移。

### Agent schema 45

SQLite and PostgreSQL append one nullable `TEXT` column, `session_nodes.archive_undo_marker`.
It stores a private occurrence verifier, not the Undo token, a pin rank, or session entry JSON.
Neither creation nor migration issues a verifier. The version step updates schema metadata but
performs no node backfill or index build. SQLite's scoped backup copies `session_nodes` and
`schema_meta`; PostgreSQL keeps its exact-predecessor backup. Existing integrity checks still apply.

Upgrade with all writers stopped under maintenance custody. Older builds refuse a newly opened
v45 store; the version number cannot revoke an already-open connection. Concurrent writers from
older builds are unsupported. Rollback requires the verified pre-upgrade backup and matching build;
do not lower the version markers manually.

An earlier development preview used the same version 44 for the marker without invitation levels.
That is not the canonical v44 predecessor. Automatic upgrade is unsupported: keep writers stopped,
preserve the preview store, and restore a verified pre-preview backup with its matching build.

### Session deletion indexes (same-version additive index, lead-approved 2026-10-31)

Agent schema 39 adds nonunique indexes on
`session_input_completions(session_key)` and
`conversation_deliveries(source_session_key, operation_id)`. Node deletion uses
the first index for its cascading foreign key instead of scanning unrelated
completion history. Delivery cleanup uses the second for both progress-cache
selection and delivery deletion. Stored rows, constraints, retention, and
transaction ownership are unchanged; neither schema marker advances.

Fresh databases declare both indexes in the canonical schema. Existing SQLite
stores install or repair them through the writable admission owner's canonical
index repair. The optional completion table's first-use owner also declares its
index and uses idempotent `CREATE INDEX IF NOT EXISTS`; it skips DDL when published
schema facts already contain the table and index. Delivery storage is eager, so
its existing database-admission owner installs the index before request access.
Read-only admission accepts the preceding missing-index shape until that writable
owner runs. Existing completion tables are not backfilled or rewritten, and absent
optional tables remain absent until first use.

Older same-version SQLite readers and writers accept the extra indexes, and
SQLite maintains them transparently during older writes. Downgrade leaves them
intact. Index construction scans only its owning table and retains one derived
entry per row; admission retains its integrity checks and transactional rollback.
PostgreSQL schema 39 keeps its exact preceding generated catalog: these two
SQLite-only additions are recorded as omissions in the portability report.
PostgreSQL adoption belongs to the next natural agent migration, including its
historical catalog and upgrade proof; no existing PostgreSQL seal changes here.

### Agent schema 39

Schema 39 permits cold transcript payload references in `transcript_events`.
Archival retains compact navigation, identities, active-path positions, and index
state while the immutable archive remains the canonical payload. Bounded history
pages and initial message subscriptions select through those rows and verify only
the archive chunks containing their selected payloads. They do not restore the
transcript or wait for writer admission. Branch, reset, visibility, and cursor
rules remain with the existing history owner.

Doctor backfills existing archives independently under maintenance custody,
preserving one verified backup per database it changes in each invocation. Archive
work shares a ten-minute budget across databases; backup time is separate. The
deadline is checked between archives, so an in-flight archive finishes atomically
even if it exceeds the budget. Interrupted or failed archives remain pending.
Doctor and the update receipt report migrated and pending counts when the budget
is exhausted, with a recoverable warning that navigation resumes on the next
Doctor run. Pending archives keep their existing cold-restore behavior; this
warning does not fail or roll back an update.

Every update-time Doctor pass runs this repair even after the schema is current,
skipping already-qualified archives, so subsequent updates continue the backfill.
Run `openclaw doctor --fix` to continue sooner. Ordinary Gateway restarts do not
schedule it; direct package replacements should run Doctor before startup.
Resumed invocations keep the verified backup: the existing backup owner does not
persist a verifiable association between a previous snapshot and this migration
crossing, so finding an old backup directory alone is insufficient to reuse it.

Backfill writes navigation directly without recompressing archived event bodies.
Its maintenance connection reuses bounded prepared statements. Older archives
with incomplete indexes still rebuild those indexes from their verified bodies
within the same archive transaction.

Retained navigation increases the working database's storage cost. Headers and
exceptional imported envelopes whose native interpretation cannot be represented
by bounded navigation keep their original inline bytes. Restoration still serves
write-capable continuations, and full-history deletion removes both navigation
and payload archives. No new retention setting or archive format is introduced.
SQLite rewrites the table definition in place in `sqlite_schema`, widening only
the payload CHECK without rewriting rows or rebuilding indexes and triggers.
Existing rows already satisfy the stricter predecessor constraint. The backup
still declares `transcript_events` for rollback, because older builds refuse
schema 39; planner statistics remain unchanged. Pre-migration integrity
verification covers schema facts only, because no rows move. PostgreSQL updates
the equivalent constraint unchanged. Rollback needs the verified pre-upgrade
database and archive backup with its matching binary.

### Agent schema 38

Schema 38 makes PostgreSQL full-text search split punctuation-joined words the
way SQLite FTS5 does, so `server.py` matches `server` and `py`. The migration
turns each stored `openclaw_search` generated column into a plain column kept by
a `<table>_search_sync` trigger, then reparses existing rows once for the
transcript index and every persisted search extension. SQLite advances schema
metadata only. Rollback requires restoring the verified pre-upgrade backup with
its matching build.

### Agent schema 37

Schema 37 adds `session_transcript_cold_archive_chunks`, keyed by session ID and
chunk index. Each row records one immutable file's name, SHA-256, sequence range,
event and byte counts, and optional compressed backup payload. The parent cold
archive row keeps the window totals and storage location; deleting it cascades to
its chunk metadata. Existing single-file archives retain their representation.

The forward migration creates only the empty child table and advances schema
metadata. It does not rewrite or backfill transcript or archive rows, build an
index on existing data, or add DDL to ordinary database admission. Its SQLite
startup backup scope contains the child table and schema metadata. Existing
integrity admission and full updater recovery-backup requirements still apply.
PostgreSQL installs the equivalent generated table through its forward runner.

Older binaries cannot interpret a chunked window and refuse schema 37 before
reading it. The supported updater's Doctor retains its existing private rehearsal
and verified backup handoff for older update drivers. Rollback requires restoring
the verified pre-upgrade backup with its matching build; never lower schema markers.
See [cold transcript storage](/reference/session-management-compaction/maintenance#cold-transcript-storage)
for bounded preparation, restore, retention, and missing-file recovery.

### Agent schema 36

Schema 36 adds three PostgreSQL B-tree expression indexes for normalized memory
paths, basenames, and extensionless basenames. Keyword searches use them to select
exact path candidates before computing their existing specificity and relevance
scores. The indexes store bounded digests; the original exact-path predicate
rechecks every candidate, preserving results, ordering, and scores.

Doctor builds only these indexes under the existing agent migration transaction.
Canonical paths, chunks, embeddings, and other indexes stay unchanged. SQLite
advances version metadata only. Rollback requires the verified pre-upgrade backup
and its matching build. SQLite's Unicode keyword fallback can still scan broadly;
this migration does not change that engine's search behavior.

### Agent schemas 34 and 35

Schema 34 gives non-null PostgreSQL index keys native null ordering. Schema 35
extends that rule to direct keys whose partial-index predicate proves they are
non-null. Doctor rebuilds only changed indexes on existing tables under the
agent migration transaction; retained rows and primary-key indexes stay intact.
SQLite advances metadata only.

Stop writers and run `openclaw doctor --fix` before opening an older PostgreSQL
agent store. Doctor backs up the predecessor and applies consecutive migrations,
including schema 36 when needed. Rollback requires the verified pre-upgrade
backup and matching build. See the [ordering migration contract](/reference/database-schemas/storage-changes#postgresql-index-ordering-migrations).

### Agent schema 33

Schema 33 adds a stored binary sketch to each admitted PostgreSQL vector
projection. Memory search uses those sketches to select candidates by Hamming
distance, then reranks them by exact float32 cosine distance. Filters apply
before candidate selection, and small candidate-ID scopes stay exact. This
approximate path is enabled by default and requires pgvector 0.7 or newer.

The migration backfills existing projections without building an HNSW index.
Canonical embeddings remain unchanged, zero vectors remain ineligible, and
stores without optional vector search keep it absent. Ports and backups retain
their existing rule for rebuilding derived memory indexes. SQLite advances only
its version metadata and keeps exact vector search. Rollback requires the
verified pre-upgrade backup and its matching build.

### Agent schema 32

Schema 32 replaces PostgreSQL's binary64-to-float32 vector decoder. It materializes
stored embedding bytes once and decodes their coordinates as a set. Canonical
embeddings, native vector bytes, raw-write projection triggers, indexes, and search
results are unchanged. Existing rows are not rewritten. Stores without vector
search keep that extension absent until their memory owner admits it.

SQLite advances only its version metadata. Its scoped startup backup therefore
contains metadata only; full updater and general Doctor backups keep their existing
coverage. Older binaries require the verified pre-upgrade backup and matching build
for rollback because PostgreSQL catalog admission includes the decoder definition.

### Agent schema 31

Schema 31 removes the six memory index revision triggers on
`memory_index_sources` and `memory_index_chunks`. The memory writer advances
`memory_index_state.revision` once inside the same transaction as each committed
publication, deletion, purge, or reset batch. Readers therefore observe the new
index rows and their revision together. A rolled-back batch publishes neither.

The migration drops only trigger definitions and PostgreSQL's two corresponding
trigger functions. It preserves indexed content, embeddings, revision values,
and the search and vector projection triggers. Both engines advance their schema
metadata in that transaction. A scoped SQLite backup retains the source and
chunk tables with their historical triggers; rollback requires restoring the
verified backup with its matching build, never lowering schema markers.

### Trajectory payload storage

Agent schema 30 adds nullable `event_utf8_bytes`, `event_payload`, and
`event_codec` columns to `trajectory_runtime_events`. New UTF-8 SQLite writes
compress suitable events with stable Brotli quality 3. The per-row `br` marker
identifies the codec independently of the schema version. Readers return the
original JSON bytes; exports, diagnostics, media repair, generation copies, and
engine ports share the same decoder. Each compressed event has a 256 KiB output
bound. Small or incompressible events remain text.

Upgrade adds the columns and rebuilds the retention index without rewriting old
event payloads. Old text rows remain readable, are compressed only when a repair
actually rewrites them, and otherwise age out through existing retention. There
is no background backfill. Retention and read budgets count logical bytes rather
than compressed bytes. UTF-16 SQLite keeps its existing text representation and
native-byte global retention accounting. PostgreSQL mirrors the nullable columns
with `bytea` storage, but receives raw text and retains its native TOAST compression.

The migration declares `trajectory_runtime_events`, `sqlite_stat1`, and
`sqlite_stat4` as its backup scope; backup machinery includes schema metadata.
SQLite may scan the trajectory table while adding columns, and rebuilding the
covering index reads retained event sizes. It does not scan or rewrite transcript
payloads. Older builds refuse the new schema; rollback needs the verified
pre-upgrade backup and its matching build.

### Agent schema 29

Schema 29 removes `idx_agent_session_nodes_last_interaction_at` and
`idx_agent_session_reactions_message`. Session readers use other indexes; the
reaction primary key already supplies the removed index's lookup prefix and
continues enforcing reaction uniqueness. Neither migration rewrites rows.

PostgreSQL also makes `openclaw_transcript_navigation_check(text)` strict with a
fixed `pg_catalog` search path. Absent navigation metadata skips JSON validation;
present metadata retains the same CHECK. The versioned step updates existing
stores without rewriting transcript rows. Historical backups retain the old
function attributes for rollback.

SQLite and PostgreSQL publish the index changes and schema metadata in one
transaction. A scoped SQLite backup covers `session_nodes`, `session_reactions`,
and planner statistics. Historical admission and PostgreSQL rollback retain the
old index definitions. Older binaries require the verified pre-upgrade backup;
never lower schema markers to roll back.

### Agent schema 28

Schema 28 removes the unused transcript-parent index and narrows the partial
conversation index on `session_windows` to `primary_conversation_id`. Existing
reader indexes retain transcript navigation and conversation lookup behavior.
SQLite stores `memory_entry_origins` as `STRICT, WITHOUT ROWID`, using its existing
composite primary key directly instead of maintaining a second rowid tree.
Logical keys, origin rows, constraints, and conflict handling are unchanged.
An absent optional origins table stays absent until its first write.

The schema owner applies the changes in one migration transaction. Its declared
backup scope is `transcript_event_identities`, `session_windows`,
`memory_entry_origins`, `sqlite_stat1`, and `sqlite_stat4`; backup machinery also
includes schema metadata. Other pending migration or repair work can require a
full backup. Source integrity admission still examines the complete database.
Reclaimed pages are reusable free space; the migration does not vacuum or shrink
the file. SQLite preserves compatible local columns, indexes, and triggers when
rebuilding the origins table.

PostgreSQL applies the same two index changes through its forward-migration
runner. `WITHOUT ROWID` has no PostgreSQL equivalent, so origins keep their
existing PostgreSQL table layout. The runner verifies the destination catalog
and records its new drift fingerprint before publishing admission.
Older builds refuse schema 28; rollback requires the verified pre-upgrade backup
and its matching build.

### <a id="context-engine-outbox-fifo-sequence"></a> Context-engine 发件箱 FIFO 序列

Agent schema **27** gives `context_engine_turn_outbox` an `enqueue_sequence
INTEGER PRIMARY KEY` and keeps `advancement_key` unique. The sequence aliases
SQLite's rowid without `AUTOINCREMENT`; it orders live rows, not historical
allocations. Recovery, pending-session grouping, and next-turn reads use this
named column rather than timestamps or implicit rowids. Payload transitions,
retries, and duplicate-key writes retain the original sequence.

The forward migration rebuilds an existing outbox in the schema owner's
exclusive maintenance transaction, copies each old rowid verbatim, and recreates
its indexes and triggers. Blocked rows and every payload byte are retained.
An absent optional outbox stays absent. The rebuild is proportional to retained
rows and logs its elapsed time; the existing `(engine_id, created_at)` index is
unchanged. PostgreSQL generation maps the sequence to `bigint GENERATED BY
DEFAULT AS IDENTITY`; PostgreSQL has no prior shipped agent schema to migrate.

验证后，两个模式标记都会自动前进。更新时Doctor保留其现有的演练和验证的备份要求；没有引入新的更新拒绝。较旧的二进制文件拒绝架构 27，并且回滚需要经过验证的预迁移备份及其匹配的二进制文件。接受的维护者决定保留实时 FIFO 订单，无需额外的分配器、保留策略或配置选项。

### <a id="json-predicate-columns"></a> JSON 谓词列

代理架构 **26** 将查询字段从规范 JSON 提升为 `TEXT` 和 `INTEGER` 列。会话节点记录会话开始时间以及是否存在可选历史引用。转录事件记录导航类型、自定义类型、显示可见性、消息角色以及旧版导航使用的最后一个 type/custom-type 成员；有效性标志保留现有的格式错误的输入路径。上下文引擎转发件箱记录其有效负载状态。共享 TypeScript 派生在每个 JSON 写入的同一语句中填充这些字段。会话参与者使用相同的会话派生。

The migration eagerly classifies existing session nodes and outbox rows in its
owning agent database's transaction. It adds transcript predicate columns without
the eager classification update, preserving canonical JSON and compressed
transcript bytes. SQLite can still check retained rows while adding columns to
STRICT tables; upgrade measurements include that work. Optional outbox tables
remain absent until first use. Later opens reuse admitted schema facts.

SQLite transcript reads derive unclassified predicates within their existing
queries, before predicate filters, counts, and `LIMIT`. Classification preserves
first-member JSON lookup, last-member legacy navigation, and malformed-input
handling. New transcript payload writes and canonical payload rewrites materialize
all predicate fields atomically. Metadata-only updates and byte-preserving copies
do not materialize older rows, and no background backfill is scheduled. Existing
beta databases with materialized predicates remain valid. This lazy classification
changes no schema version.

The [accepted design](https://github.com/openclaw/openclaw/issues/169254) keeps
predicate types portable and uses shared derivations for engine adapters.
SQLite-to-PostgreSQL ports normalize unclassified transcript predicates from the
payloads already being transferred; PostgreSQL reads the stored columns.
PostgreSQL bootstrap DDL is generated from the canonical schema; an engine that
supports this database must provide each forward migration under the same version.
Size-limiting JSON projections and current writer-authority checks keep their
existing owners and semantics.

Schema 25 and older builds refuse schema 26. Rollback requires restoring the
verified pre-migration backup with its matching build; never lower either version
marker. Update-time Doctor retains its private rehearsal and verified backup
requirements for older update drivers. The installed updater runs first; lazy
transcript classification changes candidate-side migration and reads only.
Session-node and outbox backfills and other upgrade phases can still scale with
retained data and the number of databases on a host.

<a id="canonical-writer-validation" />

### <a id="session-writer-validation"></a> 会话写入器验证

代理模式 **25** 停用了三个 `entry_valid` 重置触发器以及九个节点、窗口和主密钥会话验证触发器。会话编写器在持久化其序列化行之前验证其并直接写入最终的有效性值。普通写入不会留下挂起的验证标记，并且不需要写入后行重读或有效性更新。

Placement retirement and Doctor identity probes consume the recorded validity,
session key, and current session ID without decoding entry payloads or participant
projections. Invalid or ambiguous identities remain indeterminate; offline repairs
still cross canonical admission before their identity facts can be consumed.

`session_canonical_validation_pending` 仍然是派生准入队列。离线导入、Doctor 修复和主密钥策略更改明确对受影响的密钥进行排队并撤销会话验证收据。网关启动在准备就绪之前应用策略更改；当网关停止时，外部进口和维修需要专门的维护保管。其他进程无法与网关一起写入会话表。实时权限检查仍然由现有的效果和交易所有者保留。

Doctor 会在迁移或完整迁移备份之前保留架构 24 和 25 的备份孤立窗口修复。它验证确切的历史模式，并仅删除没有逻辑节点的窗口，从而在修复备份中保留其原始历史记录。较旧的介质迁移使用与数据库升级程序相同的历史架构所有者。

迁移会在退休触发器之前检查以前的模式，为每个现有节点播种，并清除同一事务中作为两个版本标记的持久会话验证收据。然后，准入会验证导入的行，包括旧挂起表为空的行。无效行仍需要 Doctor 修复。失败的发布会一起回滚触发器停用、挂起的工作、收据更改和架构标记。迁移保留存储的会话和脚本有效负载；保留、权限和持久性不变。

架构 24 和更旧的版本拒绝架构 25。二进制回滚需要使用其匹配的旧版本恢复经过验证的升级前备份，并会丢失以后的写入；不支持手动降低版本标记。已发布的更新程序使用现有的 [ 架构迁移切换 ](/reference/database-schemas/versioning#schema-bumps-and-older-updaters)。

### <a id="session-hot-facts-and-snapshots"></a> 会话热点事实和快照

代理模式 **24** 在 `session_nodes.entry_json` 中保留准确的热点会话事实，并将 `sessionDiffBaseline`、`skillsSnapshot` 和 `systemPromptReport` 移动到 `session_entry_snapshots`，由会话密钥和字段作为键控。现有的索引列仍然是查询投影；它们不会替换存储的值，例如不同的 `interrupted` 状态。完整条目消费者在一份 SQLite 语句中选择热门事实和请求的快照列。列表和常驻投影读者只选择热点事实。公开的全文读物保留了现有的形式。

条目作者保留政策、生命周期和出版物所有权。它仅在与热条目相同的事务中写入更改的快照值。快照表触发器提前节点的 `snapshot_revision`，包括原始 SQL 更改；准备好的突变在重用原始快照之前会比较该修订版。回滚可恢复数据和修订版本。提交的写入器收据使跨句柄和工作线程缓存的热点事实无效；运行时读取器不会探测外部提交。缓存的热点事实是不可变的；内部借用者共享它们，而公共可变读者则接收独立的值。

现有的 startup/Doctor 架构所有者提取有界键控批次中的三个字段，并使用两个架构标记提交表示更改。格式错误或身份不匹配的条目对于 Doctor 修复保持不变。快照 JSON 保留 JavaScript 解析语义，包括超出 SQLite 的 JSON 嵌套限制的值。成绩单字节、待处理输入、进度卡、保留和权限均保持不变。删除逻辑节点级联其快照；在保留记录窗口的同时清除条目也会清除其快照。 Doctor repair/import 和完整条目副本使用者保留所选条目的快照。

这是 [ 材料更改检查点 ](/reference/database-schemas/storage-changes#review-checkpoint-for-material-changes) 下的版本化表示更改。接受的存储拆分和迁移记录在[#160358](https://github.com/openclaw/openclaw/pull/160358)中。使用现有的已验证备份和候选Doctor更新流程，包括[发布的更新程序迁移规则](/reference/database-schemas/versioning#schema-bumps-and-older-updaters)。中断的提取会回滚。较旧的构建拒绝架构 24；回滚需要升级前的数据库备份和匹配的版本，而不是较低版本的标记。释放的 SQLite 页面在现有维护下仍可重复使用。

### <a id="compact-agent-payload-storage"></a> 紧凑型代理负载存储

代理模式 **23** 更改转录本和内存存储表示。 [存储设计](https://github.com/openclaw/openclaw/issues/153618)记录迁移范围和所需证明。共享状态模式仍然是 17。

Each transcript event retains its original JSON in exactly one representation:
identity `TEXT` or a checksummed level-1 Zstd `BLOB`. Compression applies only to
eligible UTF-8 events from 1 KiB through 4 MiB, and only when the frame plus its
navigation metadata saves at least 64 bytes and 10 percent. Small, oversized,
malformed, and exceptional Unicode records retain identity storage. UTF-16
databases retain identity storage and their existing native byte accounting.
The metadata holds navigation projections, report-selection facts, and exact
context-budget sizes. Report deduplication and database size statistics use these
facts without decoding unrelated bodies; selected body reads reconstruct the
original text. Tree navigation keeps its native SQL projection for supported
rows and decodes identity JSON in JavaScript when it exceeds SQLite's nesting
limit. Actor hydration retains only the resulting navigation fields. Deep tool
details and opaque custom entries remain unchanged, including existing rows.
Model-context reads use the shared JavaScript projection for deep identity rows,
including projected byte accounting; ordinary and compressed rows stay native.
No extension or new
SQLite file format is required. A runtime without Zstd can write identity rows,
but refuses to decode an existing compressed row.

内存块和嵌入缓存使用小端 Float64 向量，保留提供程序的有限数字，而无需更改 Float32 精度。可选的矢量加速器仍然保留派生的 Float32 存储。块保留其逻辑 ID 并获得全文维护触发器使用的稳定整数标识。格式错误的遗留向量保留块文本和出处，并记录现有的 source/vector 重建债务。使用情况汇总还转移到元数据信封以及现有缓存表中的身份或压缩主体；可以重建过时或无效的派生缓存。

转录全文搜索保留其现有内容和 rowid。派生行映射对 session/message 所有权进行索引，因此清理和协调会删除选定的 FTS rowid，而无需扫描全文表。重复的和空的消息 ID 仍然有效。迁移会复制现有的 rowid，而无需重建或重新标记文本。模式 21 和部署的模式 22 都直接迁移到模式 23。模式 22 的惰性 `(session_id, fts_rowid)` 映射可以为空或不完整，因此新的 `(id, session_id, message_id)` 映射是从现有 FTS 内容填充的。在保留其未知或不完整状态为 `needs_rebuild` 后，迁移将停用 `fts_row_count`。干净的映射保持干净；现有的重建声明、游标、活动路径行和会话验证待处理行将被保留。未发布的压缩 schema-22 草案不是受支持的前身。

承认的迁移一次转换一个转录记录或内存向量，根据其原始字节验证每个压缩转录帧，保留行标识和时间戳，并使用两个模式标记提交表替换。每行之后从 SQLite 返回内存验证和转换，因此大型旧嵌入缓存不会在 JavaScript 堆中累积其 JSON 字符串。缓存转换读取 128 个 rowid 的窗口，并在将文本返回到 JavaScript 之前检查 SQLite 内的嵌入字节长度。无效的 JSON 向量和大于 1 MiB 的缓存嵌入将被跳过并按需重建。 Doctor 记录它们的计数和前八个 rowid 作为可恢复的警告；这些派生的缓存条目不会阻止更新。现有事务保留中断迁移的回滚，并且在重新运行时不会重新读取已转换的缓存。重建将丢弃的未知列或依赖项会导致拒绝。早期支持的架构首先运行其先决条件迁移。转换需要临时空间来存储旧表和替换表、journal/WAL 活动以及已验证的备份。释放的页面可以重复使用；较小的有效负载本身不会缩小数据库文件。现有维护拥有物理回收。

升级前停止所有写入程序并进行经过验证的 WAL-aware 备份。支持的更新程序在现有维护所有者的领导下运行候选人的Doctor。 2026.9.2 软件包更新程序在其后核心 Doctor 验证恢复备份覆盖范围并执行实时迁移之前，会在私有副本上进行演练。未经验证的权限或备份覆盖保留拒绝和[手动恢复说明](/install/updating#updating-from-2026.9.2-across-a-schema-bump)。中断的转换会回滚其事务。早期的先决条件迁移已经可以提交；让 writer 停止并使用兼容的版本恢复 Doctor。较旧的构建拒绝架构 23. 回滚需要升级前备份和匹配构建；降低标记无法恢复旧的有效负载表示。

### <a id="transcript-fts-row-ownership"></a> Transcript FTS 行所有权

代理架构 **22** 添加了 `session_transcript_fts_rows` 和可为 null 的 `session_transcript_index_state.fts_row_count`。转录投影所有者将每个插入的 FTS rowid 记录在与其 FTS 行相同的事务中。即使不同会话的追加交错，`session_id` 上的索引也会使删除与会话的索引行成比例。这些是派生的搜索事实；原始转录本字节、可见性、保留和同步重建限制保持不变。

迁移会创建一个空映射，并用 `fts_row_count = NULL` 标记现有索引状态 `needs_rebuild = 1`。它不扫描或回填 FTS 内容。在下一次协调时，未知或不完整的所有权在第一次重建期间采用旧的会话过滤删除，并发布与其计数的精确映射。工作线程重建保留有界的删除块，因此旧投影可能需要对每个块进行回退扫描，直到第一次重建完成。后续删除使用精确的 rowid。同步和工人协调、后缀替换、删除和冷恢复保持相同的所有权。映射上没有外键级联：即使在会话窗口被删除之后，删除也需要这些 rowid；投影所有者将其与 FTS 行一起删除。

两个模式版本标记都通过同一事务中的现有维护所有者前进。在运行兼容版本的 `openclaw doctor --fix` 之前，停止编写器并进行经过验证的 WAL-aware 备份。较旧的构建拒绝模式 22，因为它们的写入无法维护行所有权。回滚需要迁移前备份和匹配构建；降低版本标记是不安全的。现有的 [older 更新程序合同 ](/reference/database-schemas/versioning#schema-bumps-and-older-updaters) 适用，包括受支持的 2026.9.2 软件包更新的私人排练和经过验证的备份覆盖范围。

<a id="incremental-canonical-session-validation" />

### <a id="incremental-stored-session-validation"></a> 增量存储会话验证

[接受的存储设计](https://github.com/openclaw/openclaw/issues/149323)拥有该投影的失效、认证、迁移和回滚合约。

代理模式 **21** 添加了 `session_canonical_validation_pending`，这是一组需要会话验证的派生会话密钥。所需的触发器标记节点身份、JSON、有效性和沿袭更改、保留窗口关联的更改以及主密钥策略更改。 Node 删除和重命名会清理旧密钥，而不依赖于外键强制执行。该表不存储任何权限授予或复制的会话负载。

现有会话验证器会在同一事务中删除其标记之前验证最终行。回滚将数据和挂起的工作一起恢复。迁移之前打开的连接仍然会触发新的触发器；其较旧的有效性标志无法清除待处理标记。只读检查不会创建或修复投影，并且丢失或漂移的所需定义不算作干净的数据库。

物理数据库所有者在首次进入时需要完整的会话验证证明；导入的空挂起表是不够的。现有的突变工作人员在发布该证明之前播种所有密钥并验证有界批次。普通连接关闭和驱逐会保留它，而物理替换、注册表失效和本机反序列化则会撤销它。没有承认的证明的只读调用者保留完整的验证并且永远不会创建写入器。每个本地读者保留其当前主密钥策略和物理所有者的现有入场合同。已经承认的元数据读取器保留其已建立的原始行解析器行为；新读者、政策变更或业主更换必须再次交叉入场。待定密钥使准入增量，无需缓存会话身份或权限结果。

类型化工作线程读取可以继续针对一个保留请求的现有提交的读取器准入。延续随着其源准入或连接而过期，并保持与物理文件、主密钥策略和就绪状态的绑定。当证据丢失、事务性、更改或撤销时，它不能承认不相关的池化读取或替换严格验证。

网关启动重用同一物理代的有效会话验证收据；它们不会取代完整性检查。需要新鲜证据的商店一次最多可以认证两个，使用与数据库预检相同的磁盘工作绑定。两个执行工作线程分别负责每个数据库的任务。每个任务在验证批次中保留其工作人员，然后在下游维护或其他任务可以继续之前，根据父级的协调关闭请求关闭确切的数据库和租用。不确定的本机终止保留作者许可和清理保管权。拒绝会阻止新的接纳并在启动失败之前耗尽积极的工作；初创公司所有者在返回之前加入其执行人员。普通档案工作保持其全局FIFO；认证保留每个数据库的写入顺序和新的物理所有者检查。

成绩单索引协调在代理数据库之间共享一名工作人员，包括按仪表板标题读取安排的修复。每个任务都保留自己的消息通道、源快照和删除租约。成功的重用遵循读句柄关闭、父写结算和确切的租约释放。本机工作线程发生故障后，恢复会在释放失败任务的租约之前加入终止并接受父级写入。最终网关关闭将关闭准入，耗尽已接受的维修和租赁恢复，然后在共享状态退休之前加入工作人员退出。

20 到 21 的迁移会安装表和触发器，并将每个现有节点标记为待处理，而无需解析、修复或验证会话内容。两个模式版本标记在同一维护事务中前进。早期支持的模式保留其现有的先决条件迁移。为 Doctor 保留格式错误的行，并在迁移中断时停止写入。

Older builds refuse schema 21 and do not recognize its triggers. Take and verify
a WAL-aware backup before migration. Rollback restores that backup with its
matching build; removing the derived objects or lowering the version markers
does not provide a supported lossless downgrade. Updates driven by 2026.9.2
require the candidate's private rehearsal and verified recovery-backup path;
see [older updaters](/reference/database-schemas/versioning#schema-bumps-and-older-updaters)
for supported migration and refusal conditions.

### <a id="cold-transcript-storage"></a> 冷转录本存储

代理架构 **20** 添加了 `session_transcript_cold_archives`。会话窗口仍然是身份所有者；每个冷行记录转录本生成、不可变的存档名称、压缩的 SHA-256、事件和字节计数、最后一个序列和存档时间。磁盘上的存档使用 `storage: "file"`，没有数据库 blob。支持的备份将经过验证的压缩字节嵌入其私有副本中，形式为 `storage: "sqlite"`。现有的 reset/deletion 档案保留其单独的表和行为。

模式碰撞保护历史语义：老读者会错误地将提取的事件行视为空记录，即使它可以忽略新表。 `PRAGMA user_version` 和 `schema_meta.schema_version` 均通过现有迁移所有者推进。支持的更新程序在维护权限下运行目标构建的 Doctor 阶段；普通活跃读者不得执行此迁移。迁移会创建架构而不提取任何转录本。在设置 `session.maintenance.coldStorage.enabled` 之前，提取将被禁用。

Take and verify a backup before upgrading. If migration fails, keep writers
stopped and finish Doctor with the compatible build before restarting. The
2026.9.2 updater follows the candidate's private rehearsal and verified
recovery-backup path; see
[older updaters](/reference/database-schemas/versioning#schema-bumps-and-older-updaters)
for supported migration and refusal conditions.
Older builds refuse schema 20. Rollback requires the pre-upgrade backup and
its matching build; do not lower version markers or drop the cold archive
table. Restoring cold events alone does not make the newer schema a supported
downgrade.

更新中断后，代理数据库维护租约最多可保持 60 秒有效。如果 Doctor 报告维护租约超时，请停止编写器，让租约到期，然后从兼容安装运行 [`openclaw update repair`](/cli/update/repair-and-recovery#update-repair)。即使模式事务回滚，包也可能已被替换。不要删除租约记录或更改架构标记来绕过恢复。

请参阅 [ 冷转录本存储 ](/reference/session-management-compaction/maintenance#cold-transcript-storage) 用于保留、丢失文件恢复和物理空间回收，以及 [ 冷转录本备份 ](/install/backups#cold-transcript-backups) 用于无需源存档目录的便携式恢复。

### <a id="creator-namespace-migration"></a> Creator命名空间迁移

代理模式 **19** 和共享状态模式 **14** 向现有会话和 cron JSON 记录中的人类创建者参与者添加源鉴别器。不添加表、边车或单独的身份分类账。会话节点仍然是不可变的创建者所有者；可变所有者分配和显式共享授予保持不变。

直接由`operator`或`run`创作盖章的历史人类创造者成为`profile`；通道创建变为 `channel`。丢失源的 cron、继承的 spawn 或 Talk、遗留的 `createdBy` 和丢失源的历史记录仍然是 `unknown`。迁移会保留 ID、归属、创建时间、内容和现有沙箱限制。 UUID、配置文件查找、参与者、当前路线或所需的沙箱永远不会提供缺失的创建者权限。从不完整的物理预测中恢复也会产生未知的人类归因。

升级之前，停止网关和所有其他编写器，然后 [ 创建并验证 WAL-aware 备份 ](/cli/backup)。使用新版本运行 `openclaw doctor --fix`。代理迁移保留已停止的写入器维护门，并在 schema-18 参与者迁移后运行，而不重建已迁移的参与者行。存储的数据和两个模式标记都在所属数据库事务中提交。共享状态和代理数据库是单独的事务；如果失败，请在启动 Gateway 之前停止写入并重新运行 Doctor。

旧版本拒绝新版本。对于回滚，停止所有编写器并使用其匹配的旧版本恢复经过验证的升级前备份。不要减少任何一个模式标记：较老的编写者无法维护创建者-源合同。仅从存储的 ID 中无法恢复未知的历史出处。管理员保留共享管理访问权限；分配责任不会恢复隐式创建者授予。

所需的沙箱资源为经过验证的配置文件创建者保留其现有密钥。相反，通道和未知创建者使用通过解析会话身份进行隔离，没有新的持久主体字段。他们旧有的模糊资源没有受到迁移的影响，不会被自动采用或复制；操作员必须在普通保留或清理之前明确恢复所需的文件。请参阅 [ 沙箱范围和恢复 ](/gateway/sandboxing#modes-scope-and-backend)。

### <a id="participant-identity-migration"></a> 参与者身份迁移

代理模式18使用唯一密钥`(session_key, identity_namespace, actor_id)`重建`session_participants`。原始 Actor ID 与其命名空间保持分离。这取代了旧的 `(session_key, actor_type, actor_id)` 密钥；这不是同版本的附加更改。两个模式标记一起前进。不添加伴随表或每输入分类帐。

在升级现有数据之前，请进行经过验证的 WAL-aware 备份并停止网关和其他代理数据库编写器。使用新版本运行 `openclaw doctor --fix`。迁移使用现有的维护租约来拒绝活跃的写入者并隔离新的声明。普通的运行时打开拒绝旧的参与者模式，而不是将其迁移到活跃的读者后面。早期的结构和媒体迁移在参与者融合之前按照历史顺序进行。如果现有配置的、默认布局或注册的数据库仍然无法完成运行时模式准备，包括当实时编写器或未知的表依赖项阻止此迁移时，显式 Doctor 修复将退出非零。就绪性使用与迁移相同的目标发现，无需注册、修剪或创建存储。当所需的数据库架构准备就绪时，存档迁移警告仍然是建议性的。

会员资格和记录的捐款总额得以保留。历史配置文件时间戳是未知的，因为即使存在贡献计数，早期的源升级也可能会污染它们。支持的代理和仅通道观察时间保持不变；未解决的历史通道域保持未解决状态。迁移不会发明丢失的通道行或检查转录本以重建身份。新的观察结果不会将未知的首次输入时间转变为声称的首次时间。

重建、数据复制、版本标记和外键验证以原子方式提交。未知的表形状或数据库本地依赖项将被拒绝。失败的迁移会回滚，而不是留下部分替换表。较旧的建筑垃圾模式 18；不要减少版本标记或恢复旧的唯一密钥。降级恢复需要经过验证的迁移前备份。

正常入场人数仍限于 32 个身份。同店别名修复总和；可重试的跨存储副本保留较大的记录聚合。修复保留了入场界限之上已经保留的历史。重置保留逻辑会话参与，而删除则将其与会话节点一起删除。
