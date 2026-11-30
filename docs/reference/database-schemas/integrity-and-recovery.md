---
doc-schema-version: 1
summary: "完整性检查、常见数据库错误以及支持的降级恢复路径"
read_when:
  - "诊断被隔离的数据库或拒绝启动的网关"
  - "为较旧的 OpenClaw 版本恢复数据库"
title: "完整性、故障排除和恢复"
---

## <a id="gateway-database-ownership"></a> 网关数据库所有权

网关进程拥有每个 OpenClaw 数据库及其状态。进程内写入器收据使跨工作线程和句柄的缓存行无效；当缓存无法覆盖时，使用直接读取。切勿添加运行时外部提交探针（`PRAGMA data_version`、版本观察、外部观察范围）；触摸时取下。外部编写者，包括 CLI、Doctor、cron、插件子级：必须使用 Gateway 或在 Gateway 停止时持有独占所有权。保留效果边界处的实时权限检查和多语句读取的一致快照。

Process lock guards consume retained custody and immediate in-process revocation.
The heartbeat worker verifies lock bytes and physical identity; manual removal or
replacement is detected on its next observation, not by reopening both sidecars
at every effect. Peers cannot reclaim a live process's exclusive-create lock.
Overdue verification refuses work until asynchronous renewal recovers, without
synchronous filesystem recovery on the Gateway thread. Offline schema custody
and selected-path alias checks retain their separate physical checks.
Native handle and recorded-lease cleanup prepare a fresh worker observation of
their captured owner before choosing ordinary settlement or loss recovery.

Shared-state SQLite workers load operation handlers by domain on first use. A
session operation does not initialize unrelated cron, secrets, transcript, or
update handlers. The worker backend still owns database handles, write admission,
and cleanup; lazy loading changes code residency, not database ownership.

On Windows, path casing and extended-length prefixes do not create separate
maintenance owners. An "undergoing offline maintenance" error identifies another
process holding state. An "Internal state ownership error" instead means the
current command lost its maintenance scope; retry the command and report the
error if it persists.

## <a id="integrity-checks"></a> 完整性检查

Admission validates SQLite format, schema, required indexes, and required
integrity once per physical database per process load, unless it can reuse a
matching clean-close seal. The process shares physical facts with all handles
and worker isolates, including after final native close. Descriptor custody retains
only facts explicitly marked for the process lifetime; row caches, active generations,
and pathname bindings retire on final close. Reopens identify the physical file and
reuse its facts without validation SQL. Seals provide reuse across process restarts. Current ownership, live write authority,
row-cache freshness, and durable quarantine refusals remain separate checks.
A seal never overrides a recorded corruption refusal. This includes
quarantine-store format checks; existing indexed durable quarantine-row guards
still observe recorded corruption. Share schema-version and table-existence
facts too, across opens, scopes, requests, and idle close. Never add repeated
format checks; remove them when touched. Identify replacement files by volume,
inode, and birthtime with `fstat`, not SQL. Migration/repair owners publish new
facts after their DDL. Doctor migrations, repairs, and explicit verification retain
their required checks; ordinary current-schema opens follow the policy below.

Cold shared-state readiness readers adopt the seal's catalog before consuming
its completed validation facts. Startup's `database-readiness` diagnostics report
`statePreflightMs` and `agentPreflightMs` separately; the existing schema counters
cover agent inspections only. `stateSealCount`, `stateIntegrityCheckCount`, and
`stateIntegrityMs` distinguish reuse from a required state integrity and foreign-key
check. State preflight time also includes reader startup, schema and ownership
inspection, target registry reads, and cleanup.

Any rejected clean-close seal takes bounded admission on an otherwise current
agent database; its rejection reason is diagnostic, not evidence of corruption.
The writable owner repairs canonical
non-unique indexes transactionally, verifies the touched tables, and validates
the whole schema before admission. Unique-index changes, pending column repairs,
and other noncanonical schema differences retain the full gate. Explicit FULL
checks and corruption refusals are unchanged. Ordinary runtime and Doctor/update
opens record `deferred/pending`, log repaired index names, and leave full verification
owed without minting a verification timestamp or clean-close seal. Gateway startup
can defer verification only for an exact read-ready schema with a live background
verifier; pending schema/index repair retains foreground verification.

Full admission can also repair a missing or drifted canonical unique index that
backs a foreign key. Physical integrity checks run first. If SQLite then reports
an exact foreign-key schema mismatch and the repair plan restores a canonical
unique index on that parent table, the owner repairs the indexes transactionally
and repeats the complete required integrity check before admission. Duplicate
parent keys, actual orphaned children, and unresolved schema mismatches refuse
admission and roll back the repair. A successful QUICK check still does not mint
a FULL verification receipt.

On Linux, macOS, and Windows, a separate process, such as a CLI `agent exec` run while the Gateway
holds the same agent database, reuses the Gateway's completed admission. The peer
must hold a lease on the exact path, have finished admission, still match its
recorded PID and start time, and carry the same lease provenance (host, boot,
platform, build, and file inode; Linux also binds its PID namespace), so a file replaced at that path is checked again.
Aliases, unfinished admissions, and missing lease provenance cannot lend a
peer's proof; a current-schema opener instead uses bounded admission. Dead leases
are reclaimed without revoking this process's
admitted physical-file facts: SQLite WAL recovery handles interrupted writes.
A cold open without a matching seal uses bounded header/schema admission and
leaves full verification to Gateway startup or explicit Doctor verification.
Missing or mismatched dead-owner provenance does not establish corruption.

Native worker loss still revokes its generation and authority. Reopening or
refreshing a retained connection after lifecycle revocation uses
bounded admission for a current schema. It does not run a whole-file quick or
full check or mint a verification receipt or clean-close seal. Optional timing
and diagnostic collection do not change this policy. Recorded corruption still
refuses admission, and
migrations, noncanonical schema changes, and explicit FULL verification retain
their checks. Older crash-recovery quick receipts remain readable until their
existing expiry; new crash admissions do not create them.

When native retirement revokes a completed background verification, the next
runtime admission schedules a new background check. A completed attempt cannot
stand in for revoked proof. Pending and inconclusive attempts remain shared to
avoid repeated scans on worker churn. Successful verification publishes through
the admitted writer and supplies the existing clean-close seal. Runtime-admitted
stores retain their physical database and Gateway lifetime checks independently
of the configured startup roster; configuration-selected startup stores also
retain their configuration-change checks.

The borrowing process never checked the file itself, so if it closes last it
leaves the next opener to verify instead of writing a seal. Live-peer provenance
still binds macOS `kern.bootsessionuuid` or Windows `LastBootUpTime`; unknown
provenance cannot lend a live peer's admission.

Shared-state fast-path admission on Linux, macOS, and Windows trusts a live Gateway that owns the
exact file: after startup admission and listening, its owner lease publishes
provenance binding the host, boot, platform, build, and inode, plus Linux's PID namespace. A different
process with matching provenance and a live owner PID/start time skips only its
whole-file integrity scan; schema, version, and legacy-repair checks still run,
and the borrower records no verification or clean-close seal. Corruption can
still surface through normal SQLite access, Doctor, explicit verification, and
the next startup without a reusable seal.

Independent read-only subprocesses do not share the Gateway's writer invalidations.
Their local admission facts retire at final native close, even while the pooled
process remains alive. Canonical auth reads can reuse the owner's compact schema
projection. Paced page-cache readers keep their facts while their native handle
remains open across steps.

Each owned database can have a regular file named `<database>.seal` beside it,
for example `openclaw.sqlite.seal`. The database admission owner writes this file
after the final accepted writer settles, a `TRUNCATE` checkpoint completes, and
the native database closes successfully. Failed or unfinished cleanup cannot
publish a seal. The Gateway owner-lease release seals only when no read still
borrows the shared handle; a restart whose startup outlived its stop budget
keeps that handle open, releases its lease, and the next startup validates
instead. The seal contains the admitted schema and integrity facts, a
schema identity, the time and kind of the accepted verification, and the final
physical file metadata. A recovery-quick receipt remains distinct from a full
verification. The seal is reconstructible verification metadata, not database state
or a backup.

Shutdown publishes seals during database close, before process exit. A slow close
step's diagnostic grace does not skip later retirement: shutdown awaits its actual
settlement, bounded by the process watchdog. A watchdog report of no pending steps
does not establish successful close; a rejected step can leave later steps unrun.

During shutdown, idle session-reader pools retire without their normal warm-cache
delay. Accepted reads and writes settle through their existing owners before the
last writer closes. A reader that fails to retire retains its cleanup custody;
it cannot cause an incomplete checkpoint to be recorded as a clean close.

Completed memory index schema receipts remain valid across native closes in the
same process, even if the restart seal is missing. They remain scoped to the
physical database and the cache, FTS, and tokenizer settings that were validated.
Changed settings, other in-process DDL, explicit revocation, or file replacement
require ordinary memory schema admission. Owner-controlled FTS and vector
replacements republish the receipt after commit when they preserve the admitted
table contracts. Rollback cannot publish a replacement receipt.

A fresh process must load a valid clean-close seal to reuse those completed
receipts. A missing or invalid seal takes the ordinary memory schema admission
path; an unchanged compatible seal avoids repeated memory schema setup and the
resulting agent schema refresh. An unclean shutdown leaves full verification to
startup's background owner; ordinary current-schema admission remains bounded.
Imported-row backfills still run, and completed data repair is reused only for
the same write receipt.

At startup, admission accepts the seal only when its JSON parses, its short
checksum matches, and all of the following match the current database: device,
inode, stable birthtime, byte size, nanosecond modification time, and schema
identity. Metadata comes from the owner's retained file descriptor through
`fstat`, not a database query. WAL and rollback-journal files must be absent or
empty. The accepted verification must be no more than seven days old; clean
close and seal reuse do not advance that timestamp. On Linux, where Node can
substitute change time for unavailable birthtime, the existing physical-file
identity policy uses a stable unknown birthtime value.

Seal identity records the loaded SQLite version, source ID and compile options,
the Node/Bun runtime versions, the database family's schema version and canonical
SQL definitions, and the admission policy revision. Reuse compares the schema,
policy, and compile features. Only `COMPILER=...` is excluded from compile options:
it identifies the compiler, not a SQLite feature. Runtime versions and SQLite
version/source IDs do not invalidate otherwise compatible proof. The existing
native library safety and capability admission still runs. Unknown SQLite identity
disables seal reuse. Admitted facts identify agent
and shared-state databases, including databases at custom paths. A shared-state
schema change does not invalidate an unchanged agent database's seal, or vice versa.
Unclassified or mixed admission facts conservatively depend on both schemas.
Application versions, commit IDs, and build IDs do not invalidate seals for otherwise
compatible storage stacks. Maintainers must advance the policy revision for code-only
migrations, validation rules, or serialized admission fact changes. SQLite identity
comes from the existing native library probe, including shared or custom libraries;
it is not inferred from the application's version or Node's advertised SQLite version.
Same-version session columns are admission prerequisites, not optional reader
projections. Declare them in `STARTUP_ADDITIVE_AGENT_COLUMN_DEFINITIONS`: the
same declarations drive installation, pending-repair detection, and saved-catalog
admission. Seal loading checks the saved catalog for these columns before publishing
any completed-validation facts. Absent feature-local tables remain absent.
An existing table missing a required column cannot reuse its seal, even when
the schema version is unchanged.

启动使每个受影响的代理不可用，直到其可写准入所有者在现有维护权限下安装列并发布已提交的架构事实。会话准备和随后的读者运行；冷读者在准备会话查询之前拒绝待处理的附加修复。即使没有版本交叉调用 Doctor，相同架构管理的激活也依赖于此顺序。请勿添加独立读卡器迁移或控制器 SQL 维修。回归覆盖必须证明由同一版本安装程序安装的每个列都在准入事实中得到体现。完整的先前构建目录保留密封重复使用，无需验证 SQL；仅添加要求并不会使目录中已满足这些要求的密封件失效。

Legacy seals containing only a combined identity hash remain reusable when that
hash matches the current runtime/library tuple. A mismatch takes bounded admission
for a current agent schema and leaves full
verification to the startup owner. The next clean close writes decomposed identity
components, so later
runtime/library-only updates reuse the original full-verification timestamp. Managed drain followed by an
interrupt uses ordinary close and can publish a seal once its writers settle.
Forced termination before successful close cannot certify the database.

Agent clean-close receipt messages name the agent. An intermediate `active-leases`
receipt can precede that same agent's final `written` receipt: idle retained database
handles still hold leases even when no agent work is running. The final handle must
release its lease after checkpoint and native close before certifying the seal.
An `active-leases` receipt means this handle closed; peers prevent seal publication,
not the close itself. Its message includes the first blocking lease's ID and process
ID; structured fields also include its path, process start time, and opened time.
Each worker coalesces unchanged outcomes for its 128 most recently observed database
paths. Changed outcomes or blocking leases still log after commit; rollback cannot suppress the next
committed receipt. This diagnostic history does not change handle retention or seal checks.
At the next admission, `no-proof` means no seal was found. Rejected seals
report `malformed-proof`, `expired-proof`, `file-mismatch`, or `journal-present`;
incompatible identities report `feature-mismatch`, `schema-mismatch`, or
`policy-mismatch`. A simultaneous runtime change cannot mask those mismatches.
Legacy seals report `identity-mismatch` when their combined identity differs.

Shared-state startup reports the admission owner's refusal as
`stateIntegrityReason` on `cli.bootstrap.admission.database-readiness` whenever
it runs integrity verification. `schema-mismatch` can follow a clean shutdown:
canonical SQL changes, including same-version additive columns, change the seal
identity even when the numeric schema version stays unchanged. The first startup
under that schema verifies the database; a successful runtime open and clean
close publishes compatible proof for subsequent restarts. Read-only preflight
does not reseal the database, so repeating preflight alone repeats verification.
`startup-not-ready` means no refusal was recorded but reusable startup admission
was unavailable; `maintenance` identifies explicit maintenance inspection.
These diagnostics do not weaken integrity checks or change the seal lifetime.

Worker admission checks current authority after lease cleanup and before opening
the native agent database. A refusal at that boundary releases its unopened lease
without revoking an earlier clean-close seal. Once native opening begins, failed
or uncertain cleanup still invalidates proof. Shutdown cancellation alone is not
evidence that a previously sealed database needs another full scan.

Existing-file integrity and schema preparation may be shared by current callers.
Every preparation effect still requires a live caller; cancellation cannot leave
authority behind after its last caller departs. A successor joins any pending
initial native open before reusing preparation or replacing a refused worker.

A matching seal supplies the previously admitted facts without copying or
inspecting the database again for startup state snapshots, readiness, schema
preflight, or integrity verification. It also avoids a post-ready verification
scan. Without a reusable seal, Gateway startup admits an exact current agent
schema through SQLite's native recovery, schema/owner checks, and bounded
page-count/freelist-count sanity checks. It then runs full integrity and foreign-key
verification in a read-only child at low OS process priority, with at most two
background scans at once. Runtime admission uses that same Gateway owner when
it accepts a physical file without a full-verification receipt.
Readiness, session reads, and ordinary writes do not wait for that scan. Startup
that requires schema/index repair has no background verifier and retains its
foreground check, including when it reuses an already open connection. Requests
waiting for writable preparation receive a retryable verification/preparation-in-progress
response after one second; the Gateway's preparation continues independently.
Killing a writer, changing the file externally, changing its
schema identity, or restoring a different physical file prevents seal reuse.
The seven-day limit is checked on admission; it does not introduce a daily
runtime scan or a new timer. Already admitted physical databases do not queue
another post-ready integrity scan. The Gateway retains completed and inconclusive
attempts by shared-state scope and physical file, so replacing a worker does not
restart a scan. Replacing the physical file creates a new verification obligation;
Doctor and explicit verification remain available.

Doctor, update, and other ordinary agent-database callers use bounded admission
for a current schema regardless of a missing, expired, malformed, or mismatched
seal, lease history, or lifecycle revocation. Canonical non-unique indexes can be
repaired under this admission. The default QUICK maintenance policy does not add
a whole-file scan on reopen. Admission records `deferred` / `pending`, without a
full-verification receipt or seal. A running Gateway schedules the owed verification;
standalone callers leave it to the next Gateway startup. Explicit FULL verification,
pending migrations, and noncanonical
schema changes retain their required checks. Required scans from synchronous agent
openers run in the integrity child; diagnostics report worker time rather than
`integrityCheckSyncMs`.

Bounded admission is not a full integrity verdict and cannot publish a
clean-close seal. A successful background check publishes the actual verification
time through the physical database owner. Proven corruption immediately revokes
that owner's admission, refuses subsequent writes and reads, reports the agent as
failed in readiness/status, and records a durable quarantine decision. Stop the
Gateway and run `openclaw doctor --fix` before retrying. The quarantine survives
later file writes and restarts until Doctor clears it after verification. A
cancelled or inconclusive scan logs its failure and supplies no verification or
seal; it does not declare corruption or retry on every reopen. The next Gateway
startup or explicit verification can try again. Shutdown cancels and joins the
native reader. SQLite's full check has no resumable cursor in the current binding:
an interrupted check must restart from the beginning. Low process priority is not
an I/O bandwidth limit; the bounded concurrency and inspection deadline do not
provide page-level pacing or resumability.

Background verification releases its own reader when a checkpoint is blocked and
the WAL exceeds both twice the main database size and 64 MiB. The checkpoint
owner publishes this byte-pressure fact; repeated blocked warnings alone do not
cancel verification. Cancellation joins the native child and leaves verification
inconclusive, without a seal or a corruption refusal. Foreground reads and writes
continue. This reclaims a maintenance reader; it is not a WAL size cap and does
not end user or external readers.

This policy accepts the interval between bounded admission and a background
corruption finding: previously untouched damaged pages can exist while ordinary
requests run. SQLite still detects malformed pages it accesses, and existing
recorded corruption never receives provisional admission. Schema migrations,
unique-index repairs, explicit verification, Doctor recovery, and update canaries retain
their foreground integrity gates. No schema or stored data format changes.

Before the first write after admission, the owner unlinks the seal. Explicit
maintenance also invalidates it before checkpointing or rewriting a database.
The seal is an allowed small sidecar, published only after successful close.
Acceptance is atomic: a partial payload cannot supply admitted facts.
Publication uses a plain file write with a checksum: it needs no temporary-file
rename or `fsync` protocol. A torn write fails parsing or checksum validation; a
current agent schema then
takes bounded admission and leaves full verification to startup. If a crash loses the unlink but preserves a database
write, nonempty WAL or changed file metadata rejects the old seal. If power loss
loses both unlink and the database write, the database remains at the sealed
state and that seal is still correct.

This optimization deliberately cannot detect silent corruption that preserves
all compared metadata. SQLite may detect it during normal use; otherwise the
next full verification catches it. The seven-day admission interval bounds
reuse of old full-verification evidence; a runtime or SQLite patch update does not
add an early scan. The checksum protects the small seal
against incomplete writes; it is not a hash of the database contents.

Doctor migrations and repairs use the integrity policy below regardless of any
seal. Explicit copied-file verification, backup verification, Doctor recovery,
and compaction retain their full checks. Migration and repair owners validate before mutation, verify their
changes, and publish new admitted facts only after successful settlement. They
cannot reuse a seal for a changed schema. Backup and restore publish independent
SQLite files; their new physical identities require fresh admission even if an
old adjacent seal survives. The deployment controller delegates migration and
restore to these native update owners, so it does not independently preserve
or validate seals. No database schema change is required for this seal format.

After an agent schema migration, the schema owner registers the database while
its verified connection is still open. Later opens in the same Doctor process
can reuse that admission instead of repeating its full integrity scan. Migration
integrity coverage follows the policy below; recovery backups and restart seal
requirements remain unchanged. Standalone Doctor's version prelude revokes prior agent proof
before checking the live source, then preserves that receipt through its
committed version and additive schema phases. Only a full source verification
supplies full-verification facts; a quick migration leaves full verification
owed. Ordinary post-migration opens use bounded admission and leave the scan to
Gateway background verification. Updater backups verify private
images and do not supply a live full source receipt; inline quick migrations also
retain that verification obligation.
A separate Doctor invocation continues to inspect current bytes. These are
candidate-side changes; the installed updater still runs first
under its own version's behavior.

Before acquiring an agent maintenance lease, Doctor finishes recognized shared-state
repairs after preserving the original databases. This also applies when an update
only needs additive agent columns, with no agent schema-version migration. A
completed shared-state version phase can still leave publication draft columns or
startup columns in present lazy tables pending; Doctor completes those repairs
before lease and registry writes. Absent feature tables remain lazy, and unknown
schema drift refuses preparation before agent writes. These candidate-side repairs
do not change schema versions, retention, or the installed updater.

During a native agent migration commit, SQLite maintenance retains the shared-state
write lock. Its heartbeat waits for that fence instead of treating the blocked
renewal as lease loss. Before releasing the lock, maintenance renews the unchanged
owner and grant for the normal lease duration. A fence lasting longer than that
duration produces a Doctor warning; a replaced owner still refuses settlement.
Rollback releases the fence and restores ordinary expiry handling.

| 什么时候                                             | 检查                                                                                                                        |
| ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 使用匹配的、最近的清洁关闭密封件启动 | 匹配校验和、模式标识、文件元数据和空日志；无需启动或准备后扫描即可重复使用已承认的事实 |
| Gateway agent startup with an exact read-ready schema and no reusable seal                       | Native WAL recovery, exact schema/owner and bounded header sanity before admission; full integrity and foreign-key checks in the background, with immediate refusal on proven corruption                                                                                          |
| Shared-state startup, agent startup requiring schema/index repair, migration, or update canary   | Retain foreground validation and required integrity checks                                                                                                                                                                                                                        |
| Ordinary current-schema agent open/refresh without reusable proof; only non-unique index repairs | Bounded schema/owner and header admission; record pending verification, publish no seal, and defer full verification to the Gateway's background check. Explicit FULL policy retains its scan in the integrity child                                                              |
| Same-process reopen or new worker                                                                | Reuse live file-bound admission, including bounded admission after `checkpoint-incomplete`; retain current ownership and durable quarantine-row checks. A changed identity or foreign writer prevents local proof reuse; current-schema admission remains bounded                 |
| Another live process already admitted the same file                                              | On Linux, macOS, and Windows, reuse that admission instead of a full scan when the peer's PID, start time, and lease provenance (including inode) still match; schema and index checks still run, and the borrower cannot publish a clean-close seal                              |
| Shared-state fast path while a live Gateway holds the file                                       | On Linux, macOS, and Windows, trust the live Gateway owner when PID, start time, and exact-file provenance match; skip only the integrity scan, retain schema, version, and legacy-repair checks, and never publish a clean-close seal                                            |
| Before a migration or other same-version repair                                                  | Run whole-database quick integrity, full integrity of affected tables, and existing foreign-key, role, schema, and index checks; an agent database version step checks only the schema catalog and its declared tables; `--full-integrity-check` requests full database integrity |
| 迁移或修复后                      | 通过现有所有者验证更改并发布承诺的事实                                                        |
| Explicit verification, Doctor recovery, and compaction                                           | Retain full checks before accepting or rewriting the database; ordinary Doctor migrations use the migration policy above                                                                                                                                                          |

The migration default does not compare every untouched index with its table.
An index/table mismatch outside the declared migration scope therefore needs
`--full-integrity-check` to be detected. Structural corruption still refuses
migration through the whole-database quick check, except in an agent database
version step: it reads only the schema catalog and the tables the step declares,
and corruption there refuses the step. Damage confined to an untouched agent table
does not hold a large store offline for a whole-file scan; a quick result never
publishes full-verification facts, so the next Gateway start runs the whole-database
check in the background. Recorded corruption still requires full verification
before its quarantine is cleared. See
[migration integrity checks](/install/updating/implementation-background#migration-integrity-checks).

Within the same exclusive Doctor maintenance operation, a recovery-free raw
backup can supply the pre-mutation QUICK proof once: capture must compare the
private bytes with the source, and the source must remain unchanged until
migration admission. Pending writes or recovery data prevent reuse. The
transformed backup is verified independently, and touched tables still receive
scoped FULL checks after migration, followed by foreign-key checks. This does not
supply a runtime FULL receipt or change explicit `--full-integrity-check` behavior.
The optimization runs in the candidate; the installed updater retains its own
version's capture and verification behavior.

Canonical index repair checks each rebuilt table and its indexes once after
DDL, instead of scanning the whole database again. Its source integrity check
still follows the policy above, including a full scan when requested, and the
migration finalizer keeps its data and foreign-key checks. This changes
candidate-side Doctor and schema preparation; the installed updater still runs
first under its own version's behavior.

Once the schema is current, later Doctor admissions scope table integrity to
their own repair callback. Read-only admissions do not inherit historical
migration tables. Within one QUICK maintenance operation, passing table checks
reuse the existing physical write receipt until a write occurs. Transaction-local
checks also expire on row writes, DDL, or rollback and never authorize another
connection. This reuse is conservative: an unrelated write can require another
table check. Explicit FULL, foreign-key checks, private-image certification, and
rollback validation retain their existing coverage.

Gateway agent inspections share a five-second foreground wait. Unfinished stores
remain pending while the startup admission owner completes their inspection
and session/model preparation after the listener is ready. Other agents and the
Control UI can start in the meantime. Inspection starts during foreground
readiness and continues without an idle retry delay. Deferred writable admission
starts after Gateway sidecars are ready, with at most two databases opening
concurrently. Startup preparation uses temporary SQLite carriers and cold-open
queues, so agent integrity scans cannot hold plugin reads, durable channel intake,
or shared configuration reads behind them. Admission closes those native workers
before releasing write refusal, preserving their validated database facts. Later
agent opens share the ordinary two-carrier pool with plugins; shared state retains
one carrier. Each pool can lend one additional carrier to a retained runtime
generation during an update. Physical database ownership and the global store/input
budgets stay shared. Channels and accounts prepare independently;
pending channel starts remain tracked for shutdown while plugin services and
recovery continue. Agent-local session preparation then
runs with up to four agents concurrently. Only credential/model publication
and final admission are serialized, in the order agents finish session preparation;
a slow open or migration does not hold that publication turn. Readiness reports
pending required stores in
`agentDatabases` without failing the Gateway check; confirmed database failures
still fail readiness. The validation deadlines, dirty-close checks, and
clean-close seal requirements are unchanged; expiry of the foreground wait alone
never admits a store. Exact current agent schemas use bounded admission and
background verification as described above; required repairs still gate writes.
Chat metadata and model listings refresh when an agent finishes admission, so
they include newly recovered stores.
The shared HTTP error handler maps pending agent admission to `503 Service Unavailable`
with `Retry-After: 1` and `Cache-Control: no-store`, rather than an internal-error
response. Retry the request after that delay; the Gateway does not replay it or
hold it open while inspection finishes. Database inspection failures and ownership
mismatches remain failures requiring operator attention.
Update canaries retain foreground inspection and strict database readiness because
they do not activate background agent preparation.

当当前文件没有可重用的干净关闭密封时，丢失或更改的所需索引定义也会将代理推迟到同一启动所有者。前台检查比较模式元数据而不重建索引。 Sidecar 准备就绪后，SQLite 工作线程会在接纳代理之前自动修复索引。该代理的会话读写仍然不可用；健康，Control UI，并承认代理可以继续。修复日志会命名重建的索引和经过的时间。推迟的准备时间包括修复；前台 `sessions.admission` 没有。不重建匹配定义。修复提交之前发生的崩溃会回滚其 DDL，并且下次启动时会再次检测到剩余的漂移。物理损坏仍然需要明确的医生修复。

Within a live lifecycle, an admitted owner can still lend its revocable,
file-bound runtime proof to another handle when no foreign or unknown process
holds a writer lease. This includes reopening after the last local lease closes.
This proof does not require the persisted clean-close seal. Peer leases
with matching process ID and start time do not consume or block publication of
that seal; each handle retains its own lease until cleanup finishes.
Explicit invalidation revokes shared runtime proof as well as durable metadata,
including unsettled Worker cleanup. Reclaiming a dead lease alone does not revoke
these facts. A successful native close
with a reader-blocked checkpoint keeps verification unsealed and preserves live
runtime proof. A later last writer can certify that verification after a completed
checkpoint and native close; failed close or uncertain storage errors revoke both.
The first open in a new process requires matching clean-close metadata or
bounded current-schema admission. Idle close within the same process preserves
admitted facts.
Opening an existing agent file and its initial integrity and schema preparation
belong to the physical owner. Concurrent callers join that preparation;
cancelling one caller ends only its wait. Each caller must still pass its own
authority checks before using the prepared database. First-use creation retains
its caller's creation claim, and native worker loss still invalidates the old
generation's authority.
Cleanup workers and native agent execution workers borrow that proof under their
existing writer admission. Cleanup workers return admitted schema facts to the
Gateway after they finish;
bounded admission does not create a full-verification receipt.
Reclamation retains one Worker connection per database, so alternating agents
reuse their admitted handles. Requests still share the archive FIFO. Each Worker
retires after 30 idle minutes, on database close, or when idle under critical
memory pressure; failed cleanup retains its original lease until settlement.
Retirement revokes worker authority without requiring another whole-file scan.
During a one-way Gateway shutdown drain, idle native execution and retained
reclamation connections close immediately. Active executions close when their
final borrower releases them; active reclamation requests settle before closing.
Native snapshot staging cancels unfinished read-only copies before joining their
workers. Directory allocation and cleanup still settle under their original owner;
shutdown cancellation does not abandon accepted writes in other native workers.
Canonical shared-state close seals fresh admission and joins resource leases before
retiring their shared actor. Global broker retirement joins that same close first.
External cleanup can still be pending. Cancellation alone never certifies a
seal: the last lease must still complete its checkpoint and native close.
Restart recovery markers and reply cancellation precede background-service
joins, including scheduled continuation delivery. After a drain timeout, a process-owned
stop or external restart exits after accepted persistence, memory preparation,
and database close settle, without waiting for unrelated service teardown. The timeout
log records the remaining work counts. Database owners revoke abandoned resources,
join their accepted writes, and release their leases before certifying the seal;
an active or failed writer still prevents certification. Accepted auth usage, account
saves, mentions, worktree settlement, and sandbox removals join before database close,
including their preparation before acquiring a native writer. Scheduled deliveries retain
their Gateway owner so restart cancellation reaches their reply admissions.
Database retirement completes independently for each path. A database whose
resources have settled can publish its clean-close seal while another database
still owns pending work. Each path still joins its accepted writers, pending opens,
and WAL maintenance before native close. The selected root refuses fresh native
opens and new resource admission until every path settles, including failed closes;
accepted cleanup can still use its existing admitted connection.
Offline maintenance can release an already-owned lease after operation policy is
revoked while its original physical database custody remains held. That cleanup
authority does not admit new ordinary work or a replacement database.
After shutdown grace, cached native handles also retire through their normal idle
eviction path as soon as their final borrower releases them, unless dependent
resources remain for that path. The orderly close owner drains those readers
before closing the final writer, allowing its checkpoint and seal to complete.
Once restart marker persistence settles or times out, independent idle handles
do not wait for unrelated service teardown or the ordinary 30-minute idle window.
Accepted cleanup can reopen through normal admission, which invalidates the seal again.
Required subagent cleanup remains tracked by its Gateway during drain, including
child-session deletion, before database dependencies retire. Ordinary RPC
admission stays closed; cleanup retains its original Gateway and session generation.
Cleanup that needs another connection uses ordinary admission and invalidates
the seal before writing again. After a forced exit during a write, SQLite WAL
recovery and bounded admission
precede startup's background verification.
This changes no schema, update, or rollback contract.

Native execution workers reuse physical proof held by the admission owner, including
after final close, or load a matching seal after process restart. The receiving opener
checks the physical file identity and shared revocation cell. Final close releases
row caches and active generations, while physical proof remains in descriptor custody.
When native execution establishes the first runtime proof, it returns that proof
through its existing admission so later cleanup workers can reuse it without a
host SQLite open. The host accepts it only for the admitted physical file and
unchanged validation state; revocation during the open rejects the handoff.

Startup 会在没有会话验证收据的情况下对每个数据库进行一次认证，包括带有空待验证队列的空会话源。成功的会话验证在最终授权的批量交易中记录 `session_key_contract.canonical_ready`。此可为空的 `TEXT` 列是在首次认证时添加的，而不更改架构版本。它的收据绑定了代理和物理文件生成，包括设备和索引节点。 Node 将创建时间与修改元数据区分开来的平台上包含创建时间。在 Linux 上，Node 可以将更改时间报告为出生时间，因此数据库标识使用稳定的未知创建值。现有的 Linux 收据通过同一验证所有者重新认证一次；不需要架构迁移。在以后的启动中，未更改的空存储和填充存储会重用第一个证明并检查待处理队列；普通会话写入仍然标记更改的行以进行验证。仍然需要精确的失效触发器。副本和替换文件需要自己的第一个证明，即使它们导入的待处理队列为空。该收据不证明物理完整性、替换上述完整性策略或覆盖显式进程本地撤销。老读者可以忽略可为空的列；备份和回滚保留其现有的行生存期。

Database replacement, quarantine, and failed admission discard applicable
verification. Ordinary native close can preserve it in the clean-close seal.
Doctor maintenance discards remembered runtime verification after
draining agent connections and before raw maintenance can run. Pending migrations
retain their required checks, and required-index repairs verify their result before
committing, then publish the new admitted facts. Ownership and current write
authority are never borrowed from the
integrity result.

共享状态运行时打开和自动启动准备会聚合支持的架构添加，并保留旧架构版本的原子升级。新添加的受支持列在同一事务中接收其所需的内容转换。当应用程序版本更改时，打开不会对已存在的列重新运行历史行回填。跑步`openclaw doctor --fix`在更新维护期间修复历史记帐或遗留有效负载字段。仍包含已退役的当前模式数据库`cron_run_logs`表需要 Doctor 才能在运行时打开它； Doctor 将其保留的历史导入`runtime = 'cron'`行`task_runs`在删除旧表之前以原子方式进行。现有的 Doctor 迁移与 Tasks 运行时删除是分开的，后者不会添加数据复制或表删除迁移。共享状态完整性、模式、版本和所有权检查仍然存在。

架构兼容性预检可以读取代理架构标头，而无需进行完整的完整性扫描。对于普通回滚模式代理数据库和完整的 WAL 系列，只读子级会在一个新的 SQLite 事务中读取架构版本和可选写入器构建，包括已提交的 WAL 更改，而无需复制不相关的数据库内容。它的原生连接和物理身份仍然通过关闭而拥有；取消和超时等待子关闭。父级诊断不会打开或关闭实时代理文件，从而保留父级的 SQLite 锁。与之前的在线备份读取器一样，本机 SQLite 可以在静止系列重新打开后更新 SHM 读取标记或重建现有的 SHM；数据库和WAL内容保持不变。仅当数据库、WAL 和回滚日志文件未更改时，网关才会携带从准入到后来的兼容性预检的成功标头事实。再次检查已更改或不确定的文件。完全准备和可写准入保留其现有的验证和新的权限检查。

Shared-state schema preflight uses the same isolated reader when its caller
explicitly selects online inspection (`preserveSourceArtifacts: false`).
Version, schema shape, agent registry, and deletion-journal facts share one read
transaction without copying unrelated payloads. This permits SQLite SHM read
marks; it does not grant migration or repair authority. Default and explicit
artifact-preserving inspections retain their private snapshots, and an inherited
snapshot or Doctor admission keeps its existing owner.

Gateway startup reads the live shared-state database through read-only connections,
including WAL recovery after an unclean stop. Admission retains the physical database identity;
each synchronous operation uses its own SQLite read transaction. Config recovery,
plugin discovery, and schema checks do not copy the whole database or retain a
private image for the process lifetime. SQLite may create or update WAL/SHM
coordination files. This does not authorize stored-row writes, migrations, or
repair; the existing schema, ownership, and publication checks still apply.

A hot rollback journal on a DELETE-journal filesystem is the recovery exception.
SQLite must write to recover that journal before it can read ownership records.
Startup detects SQLite's recovery-required refusal and uses a private recovery
copy for admission and records that selection. After config validation and startup
guards pass, existing schema custody protects the ownership check and canonical
journal recovery. The source database and journal must still match the admitted
files. The copy is removed before startup continues. Healthy DELETE databases and
WAL databases use live readers. The exception does not authorize recovery writes
to externally owned source databases.

Current Gateway owner lease reads use the existing native read-only connection
even when the recorded owner is dead or unverifiable. Reading committed ownership
does not require write authority. A raw SQLite hot-journal recovery refusal keeps
the private recovery path; explicit artifact-preserving admission remains unchanged.

Private snapshots remain necessary for offline artifact-preserving inspection,
including incomplete WAL families and rollback journals requiring private recovery.
Those consumers keep source DB/WAL/SHM unchanged and release their private copy
when inspection drains. Immutable reads require a sealed source or a verified
private or explicit consolidated copy; they cannot read live WAL state.
`openclaw database preflight` performs the release-local shape comparison for an
explicit copied file.

对同一物理实时数据库的并发异步请求共享一个快照操作。当当前运行时已拥有打开的 SQLite 连接时，该所有者将提供 SQLite 的在线备份，而不是重新打开或复制实时数据库系列。每个调用者都保留一个独立的清理租约，取消只会分离该调用者，而共享操作和剩余租约保留其原始所有者和清理权限。

Shared-state reads capture their source and lifecycle authority before queuing.
Read-only state inspections in one `doctor` or `update` process share a retained
private image while the source's main file and WAL are unchanged, instead of copying
the database for each schema, lease, or single-row read. Inside these processes a
one-shot child seeds the image, so no retained child outlives the read that needed
it. A commit, a replaced file, or a rollback journal retires the image, and the
process retires it before finishing. A failed removal of a retired image logs a
warning and stays with the exit retry and the Gateway sweep. The Gateway itself never
holds one.

An explicitly inherited snapshot keeps its original bytes. A fresh
artifact-preserving copy checks the admitted physical file key at each main-file
open and refuses changed identity rather than following a replacement. Requests
with different source identities do not share a preparation. Cached creation-time
metadata is not treated as a file-lifetime guarantee.

新的和继承的快照读取将准备、查询和清理保留在一项操作中。稍后保留的请求可以为较早的异步请求提供服务，而无需提前释放其保管权。现有的生成代理拥有独立于一次性 Workers 的快照子级；失去一个 Worker 不算作原生子闭包。失败的准备仍然会加入其原始清理，而未解决的清理会保留原始目录和准入。缓存的本机数据库在其路径名过期后继续使用其确切所有者等待的备份；它不会获得同步保留进度。这些更改保留架构、存储字节、保留和更新迁移。

Ordinary observed config loads, including runtime reload preparation, read pending
plugin migration obligations through the existing live shared-state reader or
worker rather than copying the database and WAL. Each read sees current committed
rows; it does not cache obligations or grant publication authority. Unobserved
inspection and inherited artifact-preserving scopes retain private snapshots.
For CLI plugin metadata (including `config validate` and plugin update inventory
and ownership), the snapshot child checks the exact database's recorded Gateway
or embedded-writer owner. A verified live process uses the existing online-backup
owner in one read transaction while writes continue. Native SQLite may update SHM
read marks; it does not change stored rows or the WAL. An absent, dead, or
unverifiable owner retains the artifact-preserving copy path. If a live writer
moves a complete WAL family (main, WAL, and index present) through every copy
attempt, that path takes one read transaction instead; only a live connection can
keep checkpointing, so the index is current and its 96-byte commit header stays
unchanged. Explicit inherited snapshots and offline maintenance/recovery remain
byte-neutral whenever no writer is active. Snapshot failures
remain errors with their original diagnostics; they never become empty inventory.
Migration publication rechecks the current generation inside the same native
write transaction that protects synchronous publication. Empty historical state
retains its schema, and absent state remains absent.

Runtime config publication, including model-catalog worker generations, also reads
Template consent provenance through the live shared-state reader instead of copying
the database and WAL for every generation. Each publication refreshes committed
provenance; config-digest checks, failure handling, and publication admission remain
unchanged. Explicit provenance inspection and inherited artifact-preserving scopes
still use private snapshots. Neither optimization changes schemas, stored records,
retention, or update migrations.

Live snapshots use SQLite's online-backup owner and a read transaction to pin
committed pages only during acquisition while writers continue. Integrity and
caller validation inspect the raw private image before journal normalization,
transforms, or compaction, so verification does not prolong the live read pin.
The final published image is checked separately. Native readers may update existing SHM
read marks, so artifact-preserving planning and Doctor scopes use raw copies
instead. A WAL copy captures main first, then a bounded WAL prefix, and verifies
both within the same pinned WAL generation. Appended frames are allowed; resets,
replacements, and changes to captured bytes require another attempt. SQLite
interprets committed frames in the private copy. Source SHM stays untouched.
Only raw copies reuse a scoped IPC child; native backups remain one-shot to avoid
Node 26 completion stalls with persistent IPC. Incomplete WAL families, rollback
crash residue, and artifact-preserving inspection retain private copying and recovery.
Existing WAL and rollback-journal files can coexist without write activity;
inspection copies and verifies both before SQLite recovers the private family.
It does not discard committed WAL pages, repair the source, or change plan identity.
Snapshot debug telemetry reports operation and owner,
main and WAL sizes, copied bytes, attempt, duration, and outcome.

Verified snapshot publication retains the original image digest through an owned
same-file transfer and verifies the final published bytes. Distinct physical copies
also receive their own byte comparison before publication. Moving a verified
snapshot into the original capture's payload directory preserves its digest without
rehashing the rename. Raw-image and output integrity checks, durable backup publication,
and recovery ownership remain intact.
Doctor's legacy transcript-label inspection uses stored navigation metadata to skip
expanding compressed events outside user and assistant messages. A detected repair
still reads the complete exact transcript and revalidates it before writing;
plaintext and older transcript stores retain their existing inspection behavior.

Standalone Doctor's original-state capture reuses the maintenance owner's exclusive
SQLite source custody instead of hashing live write generations before, after, and
at sealing. The captured image retains WAL recovery, integrity, and digest checks.
This manual recovery evidence never authorizes automatic rollback. Generic updater
rollback backups and PostgreSQL stores retain their source-generation checks.

更新验证重复使用准备好的演练数据库进行只读检查。需要完整的更新程序隔离标记以及数据库及其 sidecar 的物理遏制；外部路径仍然使用保留工件的副本。检查写防护保持活动状态，下一次检查会看到候选者之前的迁移步骤所做的更改。快照容量错误报告所需的估计字节数、当前可用字节数以及源是否具有实时 WAL sidecar。重试之前释放空间或移动缓存；临时快照容量故障不需要对服务安装进行架构修复。

同步 CLI 快照也会在源更改重试之间暂停，因此短暂的写入突发不会立即耗尽所有十次尝试。这些重试仅重复私有快照准备；他们不会重新发送网关命令。

Private snapshot files remain temporary artifacts: the creator registers cleanup
before copying and publishes the finished copy by rename. Graceful shutdown
drains existing shutdown owners and joins snapshot workers before cleanup. Cleanup
keeps every token until copied data is removed, so partial removal remains recoverable.
Large private payloads are truncated in steps of at most 64 MiB before unlinking.
Asynchronous cleanup awaits truncation on the same retained descriptor while
holding exclusive custody. This bounds the data released by one filesystem call
and avoids blocking the Gateway thread. It does not bound deferred filesystem
metadata work: btrfs can process delayed references in a later transaction commit.
Readers created after a runtime module reload retain the original snapshot cleanup
owner. Shutdown joins in-flight snapshot consumers across reloads, active readers
still prevent removal, and failed cleanup retains its custody.
When the native directory creator confirms that it refused an allocation before
creating a directory, the original staging-root error is reported and existing
snapshot lifetimes can still retire. Lost replies and incomplete cleanup retain
their original cleanup custody.
Each staging directory holds an open SQLite transaction as its lifetime token.
Cleanup obtains exclusive tokens for the parent and nested workers before removing
payloads, independent of PID namespaces. Worker admission checks the parent's
token; retirement is committed before handles close so a late worker cannot
restart it. Updaters retain legacy-compatible token handling for released workers.
Primary databases and backups are never removed by this owner.

New snapshots use an installation-specific namespace under the cache root,
derived from the resolved state-directory path. Delayed Gateway maintenance
reclaims abandoned snapshots there, starting after the startup reconnect window
and then hourly. The streaming scan yields between entries, so retained copies
do not starve later entries. Retirement requires 15 minutes without payload
activity plus exclusive ownership of every nested SQLite token.
Live readers and creators prevent deletion even when the files are old. A crash
or `SIGKILL` releases native locks, allowing a later pass to recover a leftover
journal and retire the incomplete copy. Maintenance reports removed bytes and
retained directories; missing tokens, unknown layouts and legacy workers are
retained for operator inspection.

The same pass also visits sibling `sqlite-<hash>` namespaces and
`openclaw-sqlite-readonly-v2-*` directories directly under the shared cache
parent. Earlier Doctor and triage runs, and older releases, staged copies there.
Those copies are retired only after 24 hours without activity anywhere in their
tree, because another installation may own them, and they still need exclusive
ownership of every nested token. Unreadable roots are counted as retained, and
namespace directories are never removed.

Copies without a lifetime token, pre-token legacy layouts, unknown layouts and
updater-owned temporary roots still require explicit offline operator
maintenance. Primary databases and published backups remain outside this sweep.
Deletion runs in the native worker, in steps of at most 64 MiB; delayed filesystem
metadata work can still affect other traffic on the same filesystem. Snapshot
allocation, fresh maintenance and rollback never invoke or await the sweep.

Schema-only agent inspections during Doctor and restart checks read metadata in
a child process, within one SQLite read transaction, without copying the whole
database. Empty files, rollback journals, incomplete WAL sidecars, and
owner-provided snapshots retain the private snapshot path. Without a reusable
seal, ordinary Gateway startup uses bounded admission for exact current agent
schemas and performs full integrity and foreign-key checks in the background.
Doctor and update canaries retain foreground verification.

Doctor 还通过同步工作区别名检查共享一个私有共享状态快照。下一次检查会读取最新状态，因此提交的修复是可见的，无需为每个配置的工作区拍摄单独的快照。

Destructive Doctor session migrations refuse when the shared-state database is
missing but its SQLite sidecars remain. Restore the matching database before
retrying; keep those sidecars intact. This refusal happens before importing or
archiving legacy session sources, including stores with canonical agent paths
that need no registry lookup.

内存搜索和维护管理器保留每个代理发布工作人员及其承认的模式、物理身份和索引事实。获取不会打开第二个主线程读取器。工人的生命周期和经理接受的写入消耗；明确的检疫和处置仍然撤销数据库。完整内存重建使用临时影子数据库并在一个工作事务中发布其派生表。只读准入和捆绑状态读取使用检索工作线程，而无需创建或迁移丢失的数据库。释放的同步状态API保留了延迟打开的诊断读取器。

Memory facts readers retain semantic-chunk presence and invalidated-source flags
under the persisted `memory_index_state.revision`. Each read still obtains the
revision, metadata, and vector rebuild marker in one statement; unchanged
revisions skip the corpus scans on both SQLite and PostgreSQL. Corpus writers,
including legacy embedding invalidation, advance the revision in the same
transaction. Transactional reads bypass the cache so a rollback cannot publish
speculative facts under a revision that a later commit reuses.

如果嵌套回滚或保存点清理失败，事务所有者将保留原始失败，丢弃暂存状态和提交后观察者，并关闭连接。捕获该故障无法恢复对废弃句柄的写入。稍后的操作必须通过其数据库所有者获取新的连接。 Doctor 插件状态导入保留早期提交的批次；中止的批次无法提交其前缀。成功回滚其保存点的普通行拒绝仍会提交可恢复导入的成功前缀。

共享缓存目标为 64 个句柄，但实时借用、同步事务和隐身状态不会被驱逐。所有者释放它们后，下一个新连接会将空闲句柄修剪回该目标。

并发运行通常在主线程上共享代理数据库的缓存写入器。工作人员和诊断人员可以打开与同一文件的其他连接；连接计数取决于操作。主代理连接在使用前设置 SQLite 的繁忙超时。超时无法解决在等待阻塞主线程时持有写入事务的工作线程：同步副本追加不会加入异步会话写入队列。事务回调必须同步完成，并且竞争写入器不得依赖主事件循环来释放其锁。

会话范围的写入会更新其现有的共享接收计数器，而不会在另一个会话注册时同步刷新主机的范围注册表。缺少受影响范围或持有已退役范围的编写者会在结算时保守地使数据库范围的收据缓存失效。初始范围注册仍使用准入所有者；实时写入权限检查保持独立。

定期代理维护使用被动 WAL 检查点和有界增量真空。检查点不会在提交时内联运行：将维护委托给工作人员（网关的代理和共享状态句柄）的编写器禁用 SQLite 的自动检查点，并跳过 10 秒仅检查点滴答；与同一存储的其他连接（例如其工作连接）在现有的 30 分钟定期传递（被动检查点加上有界增量真空）旁边内联运行这些刻度，这使共享 WAL 回填而无需主线程往返。代理连接（包括本机执行工作线程）禁用自动检查点并依赖这些维护标记，因此前台提交不会继承累积的 WAL 检查点工作。当未委派维护时，其他存储将其配置的内联阈值保留在 64 MiB 回收限制。会话回收在单独的工作写入连接上保留删除，并在提交后使用被动检查点和有界真空；长删除事务仍然可以与其他写入者竞争。全压实属于离线Doctor维护。命名网关状态数据库的运行错误保留安全的 SQLite 诊断；请参阅 [ 存储故障故障排除 ](/gateway/troubleshooting#agent-run-failed-with-a-storage-error)。

接受定期治疗后PASSIVE检查点完成后，WAL所有者进行一次零锁定等待TRUNCATE尝试如果观察到WAL仍超过其现有的64 MiB回收限制。并发读取器或写入器可以将回收推迟到下一个维护阶段。连接的繁忙超时随后恢复，现有检查点运行状况记录结果。这不会改变持久性、交易内容、读者生命周期、模式或历史保留；它永远不会取消直播的链接WAL。升级不需要状态迁移，旧的二进制文件可以继续读取相同的数据库。

Quarantine decisions live only in a dedicated `openclaw-quarantine.sqlite` store, so they survive damage to the databases being quarantined.

成功的可写代理准入还保留该存储作为共享状态先前存在的证据， including for unconfigured external agent databases.丢失共享状态不得将未知的删除历史记录重新创建为新状态。发布的隔离模式保留其旧的完整性接收表，但运行时不再读取或写入这些行；干净关闭证明仅存在于相邻的密封文件中。

Native first-run state receives an empty deletion journal when the shared
catalog contains only native bootstrap tables and no existing agent history.
If an older installation omitted that journal, Doctor can migrate configured
agent stores whose integrity, ownership, and contents prove they contain only
initial schema and index metadata.

`doctor --fix` also automatically restores configured populated stores from the
published missing-journal regression. This requires a receipt that the whole
journal table was absent at reconstruction, plus the agent database's original
producer stamp: matching owner, equal positive creation/update timestamps, and
matching SQLite and metadata schema versions for these affected builds:

- Agent schema 24: `2026.9.7`, `2026.9.8`, `2026.9.9`, `2026.9.33`,
  `2026.10.1-beta.1`, `2026.10.1-beta.2`, and `2026.10.1`–`2026.10.4`.
- Agent schema 25: `2026.10.5-beta.1`–`2026.10.5-beta.4`.
- Agent schema 27: `2026.10.10-beta.1`.

This includes holds recorded by an earlier Doctor. Before restoration, Doctor
saves and verifies full SQLite backups of shared state (including reconstruction
receipts and run reports) and the selected agent databases, including their WAL
contents. Its warning names each restored store and backup path. The existing
agent restoration owner revalidates the selected configured paths before
releasing their holds; normal migrations then prepare them for Gateway startup.
Repeating Doctor after successful restoration does not restore or back up these stores again.

Reserved system agents (`openclaw` and `crestodian`) cannot be deleted, so journal
reconstruction no longer creates deletion-recovery holds for them. `doctor --fix`
reconciles existing reserved holds, including the quarantine receipts left by
2026.10.5, only when the canonical store's path and internal agent identity match,
its integrity is healthy, and no deletion row remains. It first preserves verified
full backups of the agent store and shared recovery records, releases only that
hold, and lets normal migrations advance the store. Other holds retain their
existing restoration rules. Until repair succeeds, startup degrades an unmigrated
held store with a warning naming `openclaw doctor --fix` instead of failing the
whole Gateway.

This policy accepts the small risk of resurrecting data from a lost pending
deletion when the entire journal disappeared. A missing-table observation is
not proof that no journal ever existed. Present-but-incomplete journals,
unrecognized versions, rewritten producer stamps, unconfigured stores, and
stores with current deletion records retain their holds and explicit recovery
guidance. Doctor reports failure when a remaining hold prevents a required agent
from starting.

Native integrity-worker errors retain the original name and message and append bounded Node `code` and SQLite `errcode` values from up to eight cause-chain nodes. These diagnostics do not change the verdict: I/O failures remain inconclusive, while integrity checks distinguish proven corruption from transient failures. A generic `disk I/O error` (`errcode=10`) does not establish disk exhaustion.

Terminal agent-open recovery still performs full verification in a separate
native process before clearing its latch. Ordinary asynchronous integrity
admission uses its existing worker; neither path repeats an advisory scan after
cached admission. The retired advisory IPC verifier and its generation-bound
reconfirmation path are not separate integrity owners.

代理数据库维护用一个60- 共享状态数据库中的第二次租约。专用工作人员在同步完整性扫描和迁移阶段期间更新租约。维护仍然在突变和提交之前检查确切的持久所有者，并在检测信号失败或所有权过期或更改时停止。在释放租约之前完成或取消维护会停止续订；进程死亡最多只留下剩余的租约期限。

SQLite锁定争用重试时间为25租约获取预算内的 ms 间隔或心跳的持久到期时间。代理执行准入还会在进入应用程序工作之前重试争用，在第一次失败的准备解决后最多两秒钟。耗尽重试会返回争用错误，并为下一个请求留下可用的许可。停摆仍取消入场资格；已完成或输入的申请工作永远不会重播。 Doctor 的插件会话修复警告包括维护无法解决时嵌套的租约丢失原因。

Before draining heartbeats for a file capture， each state-lease owner attempts a final ordinary renewal. 捕获仍受排水后最短持久有效期读取的限制； 当文件被排除或恢复过期所有者时，它无法续订。

Asynchronous agent-database admission runs the first full-file integrity check in a read-only child process when that check is outside a write transaction. Later ordinary opens reuse remembered verification. Ordinary Doctor maintenance carries its requested QUICK or FULL policy into both synchronous and asynchronous admission; QUICK never supplies a later runtime FULL receipt. Explicit recovery and compaction retain FULL checks. The connection and owning scope remain held until the native reader closes; cancellation and timeout wait for process exit. Schema changes, index repairs, and compaction retain their synchronous phases.

代理维护租约在其排队检查中重复使用一个完整性检查过程。每个请求都会打开和关闭自己的数据库，读取新的文件标识，并重新检查当前的维护所有者。结果和数据库句柄永远不会在请求之间缓存。失败会在调用者恢复之前退出进程，并且在释放所有权之前租约会加入所有排队的检查和子进程。对于重用的子进程，worker 的生命周期计时通过本机数据库关闭来衡量每个请求；一次性检查包括进程退出。

完整性子项允许 SQLite 在检查索引和外键时缓存最多约 64 个 MiB 数据库页。 SQLite 根据需要分配这些页面，并且当数据库关闭时缓存结束；保留的网关连接保留其现有的缓存设置。完整的完整性和外键检查仍在运行。

如果在归档或删除准备期间其可写句柄被逐出，显式会话维护终结将使用此异步准入。 它保留其在会话写入队列中的位置，并在提交之前重新检查维护和删除权限.当其原始手柄关闭而不是重新打开时，自动维护将退出。

完整性子进程以及异步和同步只读快照工作进程共享大小派生的生命周期预算。它包括五分钟的启动和关闭时间，然后预算四个文件大小IO以十倍的净空通过32 MiB/s旧磁盘的参考速率。经过验证的原始副本读取源代码并写入私有文件，然后比较两者；其他检查模式使用相同的保守余量。规模调整包括主数据库、WAL， SHM，和回滚日志。

2 GiB 数据库需要 2,860 秒，工作人员在工作完成后立即完成。大小派生的余量仅具有运行时的计时器可表示性上限。高于启动限额的预算将在调试级别的每个调用中记录一次，其中包括操作、路径、测量的大小和应用的预算。如果快照工作程序无法统计源，它会使用启动限额并让子进程报告潜在错误。

更新模式检查和候选快照使用相同的限额作为不活动看门狗。更大的呼叫者预算仍然可用，并且观察到的私人副本进展更新了截止日期。请参阅 [ 更新如何运行](/cli/update/how-updates-run)。

实时快照使用在线备份工作线程。工件保留范围和同步快照副本保持源字节不变，包括 WAL 协调状态。

Without a reusable seal, full startup readiness checks agent ownership,
integrity, foreign keys, and schema in one fresh read-only transaction in a
disposable child. Complete WAL families, closed WAL databases without sidecars,
and rollback-mode databases without journals do not need a full private copy.
Live Gateway admission lets SQLite create empty WAL coordination files; it still
performs the full integrity check when no reusable seal exists.
Empty files, partial WAL families, rollback recovery, and artifact-preserving
scopes retain private snapshot inspection. The parent waits
for native close before accepting the result or releasing its scope. The source
database and WAL remain unchanged; native WAL readers may update SHM read marks.
Admission before the migration lease and the fresh check before migration writes
remain separate, with no cached readiness result shared between them.

### <a id="startup-on-multi-agent-hosts"></a> 在多代理主机上启动

Startup and Gateway agent listing share the configured-plus-reserved agent roster.
Existing native databases for reserved system agents (`openclaw` and `crestodian`)
receive inspection and deferred session preparation without an `agents.entries`
entry. Registered databases that no configured or reserved agent owns remain
skipped; use Doctor to inspect their retained data.

前台启动代理数据库检查和会话启动维护一次仅限于两个数据库。每个检查的大小派生的前景配额在其计划检查开始时开始，因此等待槽不会消耗它。例如，没有 sidecar 的 267.5 MiB 数据库需要 635 秒。这些并发性和预算改进先于此处描述的后台启动恢复；安装的版本可以有更短的预算和不同的并发性。

Stopping the Gateway cancels its startup inspection and writable preparation.
Long integrity reads run in disposable subprocesses so shutdown can stop the read
without waiting for a full database scan. The database owner joins the reader's
exit before releasing its handle and lease. Cancelling startup does not certify
the unchecked database; the next start still requires normal admission.

Session startup certification reuses up to two worker threads for databases that
need fresh session-validation proof. Valid receipts retain their existing fast path. Each
certification task has fresh admission, its own commit gate, and full session
validation. The parent's close request closes the task's database handles and
leases. Task completion carries that cleanup and releases the thread for another
database; the parent holds writer admission until completion. If native cleanup
is uncertain, writer admission and cleanup custody remain held until execution ends.

During startup, reaching the inspection's foreground deadline records pending
preparation and marks that agent **degraded** while the Gateway continues with healthy agents.
Its database remains excluded from automatic migration and ordinary writes until
admission completes.
Session and agent write RPCs targeting a preparing agent return a retryable startup-unavailable
error before handler work begins. The reference Gateway client waits by retrying
that refused request with the same request ID and input, within its original
deadline and cancellation signal. Expiry or cancellation stops retries; no write
remains parked at the server. Clients without this retry behavior receive the
unavailable error immediately and can retry after preparation finishes.
TUI and Control UI sends and new sessions use the shared five-minute startup
budget for their client-owned response deadline. Submitted chat messages keep
waiting when a retained pane is hidden. Stop, discard, or disposing the initiating
view cancels pending admission retries; unfinished new-session creation also
cancels when navigation retires its initiating view. SDK, native, and tool callers
retain their own deadlines.
Channel ingress and direct agent execution wait for existing preparation without
holding database or session locks, for up to five minutes plus one minute per
remaining two-agent inspection batch. Reads keep their existing readiness behavior,
and admitted requests do not join another agent's preparation.
Cron configuration and wake RPCs refuse preparing targets before writing.
Scheduled cron jobs for preparing agents retain queued custody without consuming running
slots or inheriting the foreground request timeout. Cron initialization continues while
those jobs observe readiness in the background. Admission completion wakes their queue;
healthy agents remain eligible. Service or Gateway shutdown cancels the readiness observation
and leaves those receipts queued for ordinary recovery.
The inspection continues in the background within
the same concurrency limit. Expiring either wait does not establish corruption.

For an existing SQLite database with the current schema and no pending schema or
index repair, the startup owner publishes read readiness after checking ownership,
configuration, and deletion status and preparing credentials and models. Session
reads can then use the existing read-only workers while full integrity inspection
continues to block writes. Other databases retain complete preparation before
serving requests. Shared-state database startup checks are unchanged.
Reads that require a mutation, such as restoring a cold transcript or reconciling
abandoned queued inputs, still wait for writable admission.

Each early read observes a committed SQLite snapshot, including committed WAL
pages, never an incomplete transaction or partially applied schema migration.
Readers still validate schema, ownership, canonical session rows, file identity,
and quarantine. Read readiness does not certify unchecked pages elsewhere in the
database and does not publish an integrity receipt. A failed inspection or retired
startup owner revokes read readiness. The Gateway clears writable refusal only
after integrity inspection, session validation, transcript preparation, and temporary
worker cleanup finish. When early-read admission ends, reads use the ordinary
database admission turn without consulting inspection state.

Operator `send` requests check admission before delivery even when they specify
only an `agentId` and omit `sessionKey`. Pending preparation returns a retryable
startup refusal. Failed inspection keeps refusing delivery with the recorded
repair guidance after startup work settles.

Deferred startup uses one contention policy for SQLite locks and typed worker
overload during deletion checks, opening (including required integrity checks),
session migration, and runtime publication, up to four attempts with cancellable
backoff. Each preparation retry checks deletion
status and the original database file identity again; migration retries retain the
completed opening, and publication retries do not repeat migration. Corruption,
incompatible schemas, changed file identities, and mixed cleanup failures remain
terminal. If contention persists through the retry budget, the agent remains
degraded with guidance to let competing work finish and restart the Gateway;
worker overload does not require Doctor or database repair. Deferred preflight
failures preserve their original refusal and recovery guidance. There is no
periodic or on-demand in-process admission
retry after exhaustion; a new Gateway startup retries admission. No schema or
configuration changes are required.

启动删除日志检查最多使用 8 个并发读取，因此从准备就绪状态释放超过 128 个代理不会耗尽共享状态读取池。如果其他读取器使该池饱和，则启动仅重试类型化的容量拒绝，最多四次尝试，并可取消回退。删除墓碑、真正的读取失败和耗尽重试仍然会使代理降级。在等待准入之后和使用读取结果之前，会检查网关所有权和数据库身份。

配置的 ACP-only 会话存储遵循相同的延迟检查和会话准备路径，包括来自 `acp.defaultAgent`、`acp.allowedAgents` 和 ACP 运行时别名的 ID。它们不需要本机身份验证或模型发布，除非 ID 也属于配置的代理名册。

Pending preparation does not produce a startup migration warning. Status and
Doctor derive failed inspection and preparation warnings from current agent
admission decisions, with the reason and repair guidance. Successful preparation
clears the agent's pending refusal without requiring a restart. Recovery discovery
and cron session maintenance exclude pending stores before acquiring their readers,
so healthy agents continue. Custom session-store selectors retain healthy sibling
databases when another physical database in the family is unavailable.
Cron retries after the admission owner publishes the
agent's availability; it does not log an admission failure while inspection is pending.
Database admission refusals do not schedule periodic sweeps of healthy stores.
Writes retain the typed, retryable inspection-pending response until preparation
completes. Eligible reads use their separate owner-published readiness; writes
never bypass the integrity gate.
New database opens wait for an available worker before selecting their execution
carrier, so a brief busy period on one worker does not bind them behind another
agent's full integrity scan. Existing per-actor command ordering is unchanged.
Genuine migration warnings remain recorded for the boot. This changes no stored state or update
migration behavior.

The initial startup pass reports fleet-wide legacy-session migration guidance.
Deferred preparation of one agent does not repeat that advisory scan across other
agents and retired stores. Its own schema, canonical-session, and ACP checks still
finish before writable admission; Doctor remains the repair owner.

Every 60 seconds while recovery is pending, `agent database startup preparation
still running` reports `agentId`, `phase`, `elapsedMs`, and `phaseElapsedMs`;
`publication-wait` also names `publishingAgentId`. Success (`agent database
recovered after background inspection and preparation`) and failure (`agent
database remains degraded`) include total `elapsedMs` and `phaseDurationsMs`.
Use the phase durations to distinguish inspection, activation, open/migration
permit waits, open, readiness, migration, publication wait, secrets, models, and
final publication. These are wall times, including scheduling delays, not CPU time;
progress warnings do not impose a deadline or prove corruption.

检查 `openclaw gateway call agents.list --json` 或网关日志中受影响的代理及其原因。如果检查失败，请按照该原因的维修指南进行操作；在针对同一状态目录运行 `openclaw doctor --fix` 或从已验证的备份恢复受影响的数据库之前，请停止网关。修复后重新启动。网关关闭会取消并加入等待的检查和准备工作，然后再释放其所有者。关闭期间到达的结果无法重新接纳客服人员。

完整性子超时和不完整退出错误包括 `lastObservedPhase`：

| 值             | 最后观察                                                                          |
| ----------------- | ----------------------------------------------------------------------------------------- |
| `starting`        | 父级尚未收到子级。                                                |
| `opening`         | 孩子宣布进行文件身份检查并打开只读连接。              |
| `checking`        | 连接打开，子进程宣布进行完整的完整性和外键检查。 |
| `closing`         | 孩子在检查或出错后宣布连接清理。                        |
| `result-received` | 父级收到最终结果并正在等待子级关闭。                      |

这些阶段描述的是父母收到的消息，而不是孩子的确切当前位置或本地 CPU 时间。 `checking` 不区分完整性检查和外键检查。最终结果可以报告失败；阶段消息永远不会建立成功的验证或释放所有权。

缓慢的异步代理数据库打开包括可选的挂机时间测量：

| 字段                       | 测量间隔                                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `integrityWorkerCheckMs`    | 子进程内部的完整完整性和外键检查，不包括打开和关闭连接。                                 |
| `integrityWorkerLifetimeMs` | 父级观察到的从分叉子项到关闭事件的时间，包括启动、IPC、清理和事件传递。              |
| `integrityOutsideWorkerMs`  | 完整性门在子生命周期之外的剩余时间，包括父准备、调度和准入重新验证。 |

缺失的测量仍然不存在，包括在报告其持续时间之前杀死的子检查。这些字段与调用驱动程序的同步 `integrityCheckSyncMs` 和 `integrityOutsideCheckMs` 不同。没有一个测量 CPU 时间或隔离存储等待。父级仍然等待子级关闭，并在继续准入之前重新验证数据库和当前权限。

包含 `state lease heartbeat did not become ready` 的启动错误包括 `phase=startup`、结算触发器（`timeout` 或 `message`）以及父标记失败之前观察到的状态。 `status=starting` 将准备就绪状态与已记录损失的 `status=lost` 区分开来。 `elapsedMs` 测量自心跳启动开始以来的单调时间； `timeoutMs` 是启动等待预算，上限为 60 秒，并且是最新确认的持久租约到期时间。活动状态租约所有者在启动期间更新，直到工作线程接管，因此在繁忙的主机上缓慢启动的工作线程仍然可以准备就绪。过期或更换的所有者无法续订，并且主机续订永远不会延长 60 秒的启动上限。这些字段无法确定启动停滞或所有权丢失的原因。

心跳证明所有权，而不是迁移进度。一个活跃但卡住的维护流程可以保持其租约；在重试 Doctor 之前停止该过程。

租约到期计时器将每次等待限制在 Node 的最大计时器延迟，并在所有权到期之前重新检查截止日期。在更新或 Doctor 运行期间，向后时钟调整不能将长期剩余租约转变为立即超时。续订和持久所有权检查仍使用记录的到期时间；这不会更改存储的数据、架构或备份和回滚行为。

## <a id="btrfs-and-nocow"></a> btrfs 和 NOCOW

SQLite 反复重写数据库页。在 btrfs 上，写时复制可能会导致大型存储碎片化，并使检查点和 fsync 变慢。新的 Linux SQLite 在创建之前将请求 `chattr +C` 存储在其目录中，因此数据库、WAL 和共享内存文件继承 NOCOW。缺少工具或不受支持的权限会产生警告；数据库仍然打开。 NOCOW 用 btrfs 数据校验和和压缩换取就地写入； SQLite 的完整性检查仍然适用。

Doctor reports existing btrfs stores without NOCOW. Explicit `openclaw doctor --fix`
can rewrite them under its stopped-Gateway maintenance owner. The repair needs
`lsattr`, `chattr`, `fuser`, `getfacl`, `setfacl`, GNU `mv` with `--exchange` and `--no-copy`, and
free space of at least twice the SQLite file size. It sets NOCOW on the existing
directory for future files, takes verified WAL-aware SQLite backups, then streams
byte-identical copies of only the selected database and its `-wal`, `-shm`, and
`-journal` files into a private NOCOW staging directory. Ownership, modes, and
access ACLs are preserved in a batch. The directory's default ACLs and unrelated
files or subdirectories, including harness homes and migration backups, stay in
place. Copy hashes are checked before atomic file exchanges.

Before copying, Doctor checks `fuser` against a known open file and tries a scratch
file exchange in the store's parent, once per filesystem. The kernel and
filesystem must support `RENAME_EXCHANGE`; unsupported hosts leave stores in
place with a warning. Doctor checks for open SQLite files again immediately
before exchanging them. Byte-identical copies preserve a valid database family
even if the repair stops between file exchanges.

Doctor reports backup, copy, and exchange progress. On the next repair, it removes
uninstalled copies from its identity-marked staging directories, retains any
exchanged originals, and skips files that already have NOCOW. Unmarked backups
from older or unknown operations are never deleted automatically.

The official Debian trixie Docker image includes an exchange-capable GNU `mv`,
`fuser` (`psmisc`), `getfacl`/`setfacl` (`acl`), and `lsattr`/`chattr`
(`e2fsprogs`). The mounted state volume still needs kernel/filesystem support.
Older bookworm-based images lack the required tools; recreate the container
with a current image before retrying. Unsupported hosts still proceed with
updates using the existing stores.

After publication, Doctor re-records the identity of each destination database
it rewrites so `update cleanup` eligibility survives the rewrite. Recorded
migration recovery originals are untouched. The report names the directory
holding the original SQLite files and standalone WAL-aware snapshots. Keep it
until the updated Gateway has been verified; do not overwrite newer runtime
state with an old copy.

在托管更新期间（`OPENCLAW_UPDATE_IN_PROGRESS` 为真），Doctor 仍会报告没有 NOCOW 的存储，但 `--fix`/`--repair` 会推迟重写，除非更新程序也设置了 `OPENCLAW_DOCTOR_SQLITE_NOCOW_REPAIR=1`。如果没有该请求，D​​octor 会打印明确的延期通知并保留商店目录。此更新程序到Doctor 环境合同允许更新程序将物理身份更改与架构迁移分开考虑。 Operator 在托管更新之外运行，保持正常的显式修复行为。

Doctor drains its database handles, including pooled auth-profile readers for
all agent stores under the active state directory, and awaits its inspection
workers before the rewrite. It checks every regular file in each store directory
with bounded `fuser` batches so large directories fit the operating system's
argument limit. A refusal saying `store files are open (pids: …)` names the processes
reported by `fuser`. A refusal saying `fuser could not establish that all handles
are closed` includes the inspection error; check that `fuser` is installed and
can inspect processes through `/proc`. Both refusals leave the original store
in place, including when process inspection reports permission errors.

缺少的工具可以通过注释跳过修复。空间不足、有效的网关所有权或发布前验证失败都会导致之前的存储保留在原处。不确定的交换会停止激活并命名保留的恢复路径以供检查。不涉及SQL架构迁移。重写的数据库具有新的物理身份 （device/inode），因此下次启动时会重新运行会话验证一次，而不是重用原始身份收据。

## <a id="planner-statistics-maintenance"></a> Planner统计维护

Shared-state and agent writers maintain SQLite planner statistics once during
each database's 30-minute WAL maintenance pass, after a successful checkpoint. They use
`PRAGMA analysis_limit=1000; PRAGMA optimize=0x10002;` under the existing writer
admission and transaction authority, with no busy wait. SQLite analyzes only
tables with missing or stale statistics, including tables this maintenance
connection has not queried. On supported SQLite versions before 3.46, the cached
native admission version selects bounded `ANALYZE main` because their optimizer
cannot discover all missing or stale statistics. Contention skips that attempt;
later periodic maintenance retries. Checkpoint-only ticks, database admission,
opens, and ordinary writes do not analyze tables. Vacuum continuation units do
not repeat the analysis. Shutdown joins accepted maintenance before native close.

Default periodic WAL maintenance starts 30–60 minutes after each connection opens,
then repeats every 30 minutes. The initial random offset spreads the first
statistics refresh across databases instead of concentrating it after a restart.
Checkpoint-only ticks and explicitly selected maintenance intervals keep their
existing deadlines.

The limit bounds sampling per index, not total work or elapsed time across the
database. Statistics are SQLite-owned, derived data: application records,
retention, and schema versions are unchanged. Updates and rollback require no
migration. Existing read snapshots remain intact. Newly opened readers use the
latest statistics; retained connections can keep older selectivity after later
refreshes until their normal retirement. Periodic agent maintenance covers growth
even when session retention has deleted nothing. Bulk session deletion retains
its separate bounded analysis to refresh estimates after shrinkage. Doctor's
stopped-writer same-version media repair uses the same statistics primitive.
Modern version migrations leave unrelated planner statistics unchanged.

## Historical import evidence

Doctor recognizes historical agent-schema-24 pending inputs with
`recovery_intent_json` and retains that exact nullable text column as archival
evidence. It changes queued rows to interrupted in the migration transaction;
input identities, serialized messages, cancellation state, and recovery envelopes
remain intact. Fresh databases do not acquire the retired column, and runtime
readers never use it to authorize replay. Other unexpected optional-table columns
and different declarations remain incompatible.

Historical image-project snapshots in shared schema 22 become the existing
non-repository `runtimePreparation` shape. The original serialized profile is
retained in `historicalProfileSnapshotJson`; it is evidence, not a second runtime
preparation owner. The conversion preserves environment identities, leases, epochs,
demand, expiry, consumption, and cleanup state. Conflicting or malformed preparation
rolls back rather than silently dropping the environment. Doctor also repairs the
data shape when a previous import already advanced the version markers.

The historical shared-schema-21 placement contract also permits active workers
whose repository preparation never completed. Doctor recognizes that exact table
shape, retains its existing `repository_preparation` column as nullable archival
text, and installs the current placement constraints. Incomplete preparations
become failed with a cleanup diagnostic; identities, rowids, environment references,
owner epochs, generations, claims, indexes, and triggers remain intact. A worker-owned
claim that cannot coexist with the failed state refuses the entire transaction
without advancing either schema marker. Doctor never clears such a claim to make
the row fit. Missing v21 predicate columns are derived from the retained JSON
before version publication. Unrecognized schema differences remain refused.

These imports reuse existing schema versions and maintenance/backup owners.
They do not install retained-disk authority or create new persistence tables.
Archival columns are absent from fresh schemas and follow their existing row
lifetimes; they are never runtime execution authority. The PostgreSQL port
descriptor does not cover these archival columns and refuses them before target
publication, including NULL-only columns. Keep stores with these archival columns
on SQLite; do not
drop their evidence or edit schema markers to force a cross-engine port.
Rollback requires the verified pre-migration backup and matching runtime, not
manual edits to the version markers.

## <a id="troubleshooting"></a> 故障排查

当基础错误提供有效值（包括通过有限原因链）时，`SQLite read-only worker` 故障会附加 `code` 和数字 SQLite `errcode` 诊断。调查故障时报告完整的代码后缀。快照和完整性子超时错误包括应用的预算和源文件大小；如果源统计失败，快照超时会报告未知大小。完整性子超时也保留 `lastObservedPhase`。单独使用通用 `disk I/O error` 或 `SQLITE_IOERR` 并不能证明磁盘已满。

共享状态数据库准入还可以跨工作传输保留本机 SQLite 结果代码。即使在创建租约之前获取失败，租约和托管工作树配置诊断也会保留底层存储故障。

### A migrated agent remains unavailable with a serialization error

`DataCloneError` or `Cannot serialize catalog.read request field input.env` during
agent preparation indicates a worker request problem, not a failed SQLite
migration. Update OpenClaw and restart the Gateway. Repeating `doctor --fix`
cannot repair a request that contains a non-serializable value. Keep the operation
and field names from the diagnostic when reporting the problem; do not include
environment values or credentials.

### <a id="the-state-database-is-busy"></a> 状态数据库正忙

租约更新和释放使用非阻塞写入许可。竞争尝试将重试和失败处理留给租约所有者，而不记录事务锁定等待警告。普通写入等待和提交失败保留其诊断信息。

等待其他 OpenClaw 进程完成其数据库工作，然后重试该命令。 `state-lifecycle` 争用通常会在启动、写入或维护完成后清除。 `gateway-lifecycle` 保护正在运行的网关的所有权，`state-handles` 保护开放的数据库连接；在网关运行时，这些可以保持保留。

如果争用仍然存在，请使用相同的配置文件和状态目录设置运行 `openclaw gateway status`，并检查使用该状态目录的其他 OpenClaw 进程。在重试需要独占访问的操作之前，通过其服务管理器或原始终端停止阻塞网关。更喜欢这里的简单状态：`--deep` 添加数据库预检。 Doctor 还需要状态协调，因此在持有锁时运行它可能会因相同的争用而失败。

### <a id="database-paths-cannot-be-compared"></a> 数据库路径无法比较

`Cannot determine whether database paths alias` 表示 OpenClaw 无法安全地比较尚不存在的路径。检查在最近的现有父目录下创建和删除条目的权限，然后重试。比较使用有界文件系统检查：每个缺失的后缀允许最多 8,192 个 UTF-16 代码单元，最多有 32,768 个前向文件系统观察。如果超出这些限制，请简化异常长的路径。不完整的检查清理永远不会成为缓存的路径标识结果。

<a id="a-mount-probe-times-out-while-opening-a-local-database" />

### <a id="a-mount-check-times-out-while-opening-a-local-database"></a> A 打开本地数据库时安装检查超时

在 macOS 上，本机文件系统检查可以在挂载枚举超时后确认 APFS。对于已解析的数据库目录，OpenClaw 然后保持 WAL 启用，而不是尝试与其他打开的连接冲突的回滚模式转换。未知的文件系统、失败的本机检查和别名路径保留保守的回滚策略。网络和跨 VM 文件系统的现有规则（包括拒绝通过 SSHFS 写入）仍然适用。

### <a id="a-legacy-workshop-index-prevents-shared-state-reads"></a> A 旧版 Workshop 索引可防止共享状态读取

`legacy-workshop-review-index` 错误需要 `openclaw doctor --fix`。普通网关读取和自动迁移不会进入旧目录修复路径。健康读取保留其准备好的 SQLite 查询。

使用 OpenClaw 2026.9.4，在重试 `openclaw update` 之前运行 Doctor：安装的更新程序会在启动目标版本之前检查数据库完整性。

Doctor 在修复确切的已知索引之前检查数据库版本和活动所有者。它在加载依赖配置和插件状态之前恢复目录可读性，然后继续其正常的迁移和验证流程。维护租约检查可以检查较新的数据库，而不允许其运行时使用。 Doctor 仍然拒绝修复前的较新架构并报告架构不匹配；一个新的、无法验证的网关所有者仍然阻止维护。检查读取器关闭后，无法删除其私有快照会发出警告，并将清理工作留给快照所有者；它不会阻塞维护入口。可读性修复保留了审阅行和模式版本标记；无法识别的损坏和较新的数据库仍然被拒绝。

### <a id="the-shared-state-wal-keeps-growing"></a> 共享状态WAL不断增长

正在运行的网关会记录其现有 WAL 维护通行证的结果，通常每 30 分钟一次。 `openclaw status --deep` 和 Doctor 在两个连续阻止的检查点后或在一个阻止的检查点后（当 WAL 超过数据库大小的两倍和现有的 64 MiB 日志大小限制时）显示 **SQLite WAL** 警告。检查点错误立即发出警告。稍后完成的检查点会清除警告；单独一个大的 WAL 并不意味着检查点被阻止。文件大小观察失败与SQLite的完成结果分开记录和记录；他们不会将已完成的检查点变成失败。

Non-quiet checkpoint logs use the same warning threshold, including explicit and
final-close checkpoints; a blocked checkpoint still returns an incomplete result.
Best-effort incremental vacuum quietly skips writer contention before its
transaction starts and retries on the next maintenance pass. Failures after
transaction entry retain their diagnostics.

定期维护在本机工作之前进行，以便网关事件循环可以继续。让步后，它重新检查相同的数据库所有者、物理文件并获取维护权限。退休取消并加入待处理的工作。 SQLite 以零繁忙超时直接处理写入者争用；维护不会等待单独的协调数据库。显式同步检查点和关闭操作保留其同步契约。这些更改不需要状态迁移。

Shared-state retirement, including an agent worker's shared-state borrow, uses a
zero busy timeout for its final checkpoint. Peer readers can keep their snapshot
and WAL without delaying retirement by the normal write timeout. Clean-close proof
still requires a completed checkpoint, native close, and empty journals.

当阻塞连接使用 OpenClaw 的跟踪查询帮助器时，警告包括观察到的 WAL 和数据库大小、检查点和总 WAL 帧、最后观察到的完整检查点、连续阻塞计数、观察时间以及最多八个进程本地活动读取器所有者。读卡器诊断仅包含有界操作标签、main/worker 所有者类型、可选的工作参与者 ID、年龄和空闲时间；它们从不包含 SQL、绑定或行内容。 SQLite 可以报告 `busy=0` 不完整的 PASSIVE 检查点；少于总帧数的检查点帧仍然记录被阻止的检查点。不存在的读者列表意味着阻止者未被跟踪或属于另一个进程，而不是不存在读者。

Shared-state SQLite worker actors retire 30 minutes after their last real
operation, without an intermediate health probe. Retirement closes the native
database borrow before a later request opens a replacement actor. An actor that
returns from an operation with a tracked reader still active fails settlement
and retires immediately. A rare untracked native reader pin can remain until the
normal idle deadline; periodic WAL maintenance and pressure/capacity retirement
retain their existing owners.

在经纪商的 64 个客户端限制下，新开仓可以在正常截止日期之前淘汰所有者确认的空闲共享状态客户端。已接受的范围、挂起的命令、维护客户端和来自另一运行时生成的客户端都受到保护。退出会在准入恢复之前加入本机清理，稍后使用透明地重新打开退出的客户端。如果没有客户符合资格，则继续拒绝容量；限制和存储的数据不会改变。

观察属于网关进程中打开的数据库句柄。当更换该手柄或网关重新启动时，它们会重置。状态和医生通过现有状态RPC读取记录的观察结果；他们不运行检查点或打开诊断数据库。在第一次观察之前，或者当较旧的网关不提供观察结果时，此警告不存在。

On Linux, periodic WAL maintenance checks the open sidecar identities with
asynchronous filesystem reads before dispatching maintenance. Slow metadata
writeback delays that check without blocking the Gateway event loop. Stopping
maintenance joins the check. A confirmed live sidecar mismatch still terminates
the process without SQLite cleanup, including when shutdown is waiting on the
check. Native close and replacement refuse while inspection is pending; idle eviction
retains its handle and lease until a later retry. Otherwise, a stopped owner
dispatches no further maintenance.

Reclamation workers await maintenance shutdown before settling native close.
A healthy inspection overlap therefore preserves shared runtime validation,
instead of forcing unrelated session reads through integrity re-admission.

如果警告仍然存在，请捕获 `openclaw status --deep` 输出并使用 `openclaw gateway restart` 重新启动网关。如果警告再次出现，则报告捕获的输出。不要删除 WAL：它可能包含尚未到达主数据库文件的已提交数据。

### <a id="doctor-reports-orphan-session-windows"></a> Doctor 报告孤立会话窗口

如果 `foreign_key_check` 命名 `session_windows` 引用缺失的 `session_nodes`，请停止网关，运行 `openclaw doctor --fix`，然后在修复后重新启动。仅当Doctor仍无法修复脱机数据库时，才保留数据库和WAL并恢复经过验证的备份。 Doctor使用其现有的独家维护所有权；受管理的网关可以停止和恢复，独立运行的网关必须释放状态才能继续修复。

对于当前架构代理数据库，Doctor 首先在数据库旁边的私有 `openclaw-session-window-recovery-*` 目录中保留完整的 WAL-aware 副本。然后，它仅删除引用节点不存在的窗口及其相关转录记录和搜索条目。属于现有节点的Windows保持不变。该报告包括备份路径和已删除窗口计数。

如果升级还需要架构迁移，Doctor 会在孤立块阻止其迁移前备份时运行此修复，然后在允许迁移继续之前重试完整备份及其完整性检查。

修复拒绝不相关的外键违规，在提交之前检查完整性，并在修复失败时回滚删除。保持备份的私密性：它包含原始的孤立窗口及其拥有的任何历史记录。不需要更改架构，并且此修复不会识别创建孤儿的编写者。

新代理数据库准入会重新验证本机验证程序进程中缓存的完整性拒绝。干净的结果会清除旧的进程本地拒绝，因此修复的数据库不会保持阻塞状态。健康招生不会运行此恢复检查。这并不能清除启动所有权拒绝或更新模式错误，Doctor 保留其专有的维护要求。

### <a id="doctor-reports-orphan-task-delivery-rows"></a> Doctor 报告孤立任务交付行

如果 `foreign_key_check` 命名 `task_delivery_state` 引用 `task_runs`，则停止网关并运行 `openclaw doctor --fix`。当数据库结构完整并且没有不相关的外键违规或无法识别的传递表模式或触发器时，Doctor 可以恢复这种已知关系。

在删除任何孤立行之前，Doctor 会在共享数据库旁边的私有 `openclaw-task-delivery-recovery-*` 目录中保留完整的 WAL-aware 数据库副本和无损行导出。它的报告命名了该目录。它包含：

- `database.sqlite`：修复前的数据库，包括孤立行。
- `orphan-rows.jsonl`：原始交付负载，SQLite整数编码为十进制字符串，以避免精度损失。
- `manifest.json`：文件哈希、行计数和保存元数据。

Doctor 仅删除现有修复事务中任务不再存在的交付行，并且在提交之前需要进行干净的完整性和外键检查。它不会伪造任务或重放交付。如果保存或后续修复步骤失败，行删除将回滚并保留任何恢复工件。清单证明了保存情况，而不是进行了修复；重新运行 Doctor 以验证是否完成。

保持这些文件的私密性：它们可以包含传送目标和其他用户数据。保留它们，直到验证更新的网关并恢复任何所需的有效负载。不要使用此原始副本覆盖较新的运行时状态。此恢复不会确定哪个写入者创建了孤立行。

### <a id="why-you-cannot-go-back-after-updating-to-2026.7.2"></a><a id="why-you-cannot-go-back-after-updating-to-2026-7-2"></a> 为什么更新到 2026.7.2 后无法回退

直到 `v2026.7.1` 的每个版本都使用 agent schema 1 和 state schema 1。2026.7.2 发布线（从 `v2026.7.2-beta.1` 开始）会在首次启动时将你的数据库向前迁移。该迁移是单向的：数据会被重写到更新后的 schema 中，而之后安装较旧版本的 OpenClaw 并不会撤销这一点。较旧的构建会拒绝启动，并报出 `newer schema version` 错误，其中会指出拥有该数据库的构建。

一些较旧的包省略了架构元数据。更新程序通过 `2026.7.1` 识别普通 2026 稳定版本的 schema-1 合约，并在激活之前检查它，包括从本地软件包 tarball 更新时。不兼容的目标将被拒绝，而当前安装仍保留在原位。

降级二进制文件永远不会降级数据。使用托管恢复路径或使用其匹配版本还原已验证的更新前备份。保留迁移恢复原件，直至验证升级；它们不会取代完整的备份。请参阅 [ 降级 ](/install/updating#downgrade)。

### <a id="the-gateway-refuses-to-start-with-a-newer-schema-version-error"></a> Gateway 因为 newer schema version 错误而拒绝启动

一个更新的 OpenClaw 构建写入了你的数据库，而当前运行的构建更旧。错误会指出拒绝启动的安装信息——发布版本、commit 和安装根目录——以及它支持的 schema 和实际发现的 schema。

请针对安装根目录进行处理，而不是版本。一个发布版本字符串可能对应许多 `main` 提交、schema 级别和同版本的 schema 形态，因此两个安装都可以自称为 `2026.7.2`，但仍然无法对同一个数据库达成一致。预发布版本可能根本不存在于 `latest` npm 标签中：重新安装前请检查 `npm view openclaw dist-tags`，因为携带你所需 schema 的标签可能是 `beta`，而从 `latest` 重新安装可能会让情况进一步偏离。

当网关从链接源签出运行时，其状态和模式拒绝诊断报告构建 `dist/` 时捕获的提交，而不是签出的当前 Git HEAD。如果该构建标识未知，请在断定版本错误之前重建结帐 （`pnpm build`）。

使用支持其 schema 的构建打开数据库，或者让旧版本构建指向单独的 `OPENCLAW_STATE_DIR`。不要通过编辑数据库来消除该错误。

Doctor、网关启动、更新状态和离线 `database preflight` 会优先拒绝此版本，即使旧版本无法读取新目录也是如此。安装兼容的较新版本，或恢复与旧版本匹配的备份； `doctor --fix` 无法修复较新的架构。这些拒绝使数据库及其 SQLite sidecar 保持不变，包括在 `update status --json` 期间。

配置读取还将健康指纹保存到此数据库。如果写入失败，`Config health-state write failed` 报告当前进程中该数据库的第一次失败。当继续尝试写入时，会抑制重复的相同故障。成功写入健康状态后，会再次报告不同的错误或失败。抑制重复项并不能解决底层数据库错误。

### <a id="a-database-is-quarantined-after-integrity-verification-failed"></a> 数据库在完整性验证失败后被隔离

A recorded corruption refusal makes opens fail fast instead of rescanning. Restore the database from a backup or repair it, then run `openclaw doctor --fix` to clear the quarantine record. Doctor reports an explicit error if the quarantine record itself cannot be cleared; rerun it until it reports clean.

如果 `doctor --fix` 无法修复代理数据库，请停止网关，备份数据库及其 SQLite sidecar，然后针对相同的 state/config. 运行 `openclaw doctor --session-sqlite recover --session-sqlite-agent <id>`。恢复修复支持的索引损坏或保留带有 `.corrupt-<timestamp>` 后缀的损坏文件集。如果您需要以前的会话，请恢复经过验证的备份。请参阅 [SQLite 维护](/cli/doctor/sqlite-maintenance)。

媒体迁移首先使用架构准入完整性检查。健康的代理数据库不会在立即修复事务中重复进行全文件扫描。已证实的完整性故障仍然会在重试入院之前调用 Doctor 的保留索引修复。启动诊断分别标记模式准入、索引修复和隔离清理；存储的数据、模式版本和更新恢复语义保持不变。

对于共享状态或每个代理仅索引损坏，支持修复 `openclaw doctor --fix`。 Doctor 要求每个 `integrity_check` 发现都命名缺失、非唯一或计数错误的索引条目，在不使用损坏索引的情况下验证表数据，并在运行 `REINDEX` 之前将损坏的数据库保留在旁边的 `openclaw-index-recovery-*` 目录中。它会打印备份路径和命名每个重建索引的警告，然后在清除隔离之前要求进行干净的完整性和外键检查。表行被保留。页面或 B 树损坏、不可读的表数据和其他完整性故障仍然是一个拒​​绝：保留数据库及其 WAL，然后恢复经过验证的备份或使用 SQLite 恢复。运行时和启动永远不会自动执行此修复。

FTS5-only `malformed inverted index` findings on canonical agent search tables
are also repairable. A Node upgrade or downgrade can change SQLite's `unicode61`
tokenization (for example, U+FFFE in SQLite 3.54), leaving intact content with an
incompatible derived index. Doctor preserves a backup and rebuilds only the
affected, schema-validated FTS tables in one
transaction. It verifies integrity and foreign keys before clearing quarantine;
session recovery uses this same repair instead of moving the database aside.
Unknown or changed FTS definitions and findings mixed with structural damage
are not eligible for this repair.

When required schema or index repair keeps Gateway startup in foreground
verification, startup makes one automatic FTS repair attempt per database per
process if every finding names a canonical, schema-validated FTS table. Under
exclusive writer custody, it uses the same pre-repair backup and transactional
rebuild as Doctor, then requires clean integrity and foreign-key checks before
admission. One warning names the agent, affected tables and row counts, SQLite
version, and backup. Status and Doctor retain this startup outcome. A failed backup
or rebuild, live foreign writer, unknown FTS definition, or mixed damage keeps the
database quarantined with the precise Doctor command.

An exact current schema takes bounded startup admission. Its later background
check treats malformed FTS indexes as corruption: it quarantines the database and
directs the operator to Doctor without rebuilding indexes or changing content.
Header and schema checks cannot recognize a tokenizer mismatch, and automatic
repair cannot borrow the exclusive pre-admission custody after runtime writes
have begun. Ordinary runtime opens do not attempt this repair. Stop the Gateway and run
`openclaw doctor --fix` with the Node version that will run the Gateway, then
restart it. Switching SQLite versions again may require another rebuild,
without changing stored content or the database schema.

Update rehearsal snapshots and update database backups do not repair these
indexes. When every finding names a canonical, schema-validated FTS table, they
copy the database unchanged. Rebuild through startup's required repair path or
offline Doctor under the runtime that will serve the database: a check under the
target SQLite can flag an index the previous runtime reads correctly. Such a
check is not recorded as a full verification.

<a id="downgrades-are-unsupported" />

<a id="example-state-schema-13-to-12" />
<a id="example-state-schema-12-to-11" />
<a id="example-state-schema-11-to-10" />
<a id="example-state-schema-10-to-9" />
<a id="example-state-schema-9-to-8" />
<a id="example-state-schema-7-to-6" />
<a id="example-agent-schema-17-to-16" />

## <a id="downgrade-recovery"></a> 降级恢复

请勿使用 SQL 或更低的 `PRAGMA user_version`、`schema_meta.schema_version` 或配置编写器标记进行反向迁移。这些标记描述了持久格式；编辑它们不会恢复旧的数据合同。

按照 [Downgrade](/install/updating#downgrade) 获取托管回滚路径、保留原始限制以及恢复经过验证的更新前备份。完整的恢复点包括匹配的包、配置、共享状态和每个代理数据库。在激活恢复状态时保持写入器停止。

### Client credential cutover rollback

Before shared state schema 29, client private identities, cached tokens, and
native socket material live in the shared database. An automatic rollback to
that format restores the pre-upgrade shared database with those tables intact.
The older app ignores `client/credentials.sqlite`; do not copy its newer rows
back manually. Credentials issued between upgrade and rollback are lost and
affected clients must pair again.

On the next upgrade, Doctor checks the local migration receipt against the
restored shared source and rebuilds stale local credentials from that source.
A partial `copied` receipt never permits normal client access. Updated native
clients refuse a replaced shared source until the matching Doctor repairs the
binding. Older native clients refuse retired shared credential tables; update
the app instead of lowering schema markers. PostgreSQL recovery also restores
the local family captured by its engine-aware driver. Ordinary exported backups
omit the native socket secret and initialize it again on restore.

An independent native credential source is copied without changing its database,
permissions, journals, or directory contents. It receives no retirement marker,
so the old app can still read it after rollback. The local copy records the source
identity and content hash: an unchanged source preserves refreshed local tokens,
while a changed or restored source rebuilds the copy. Consumed legacy JSON claims
survive that rebuild, preventing revoked credentials from being reimported.
WAL-mode independent sources require the previous release's export or restore
workflow; the importer refuses them before opening SQLite rather than changing
their shared-memory files or ignoring committed WAL data.

### <a id="example%3A-state-schema-21-to-20"></a><a id="example-state-schema-21-to-20"></a> 示例：状态模式 21 到 20

模式 21 从规范的 JSON 派生会议记录选择器和有界传递保留列。 schema-20 编写器可以更改 JSON 而不更新派生列，因此仅包降级是不安全的，并且较旧的版本会拒绝迁移的数据库。

停止编写器并恢复经过验证的迁移前备份及其匹配的版本。单独保留迁移后的数据库，直至验证恢复；恢复备份会丢失备份后记录的捕获和传送状态更改，并且不会撤消已发送的消息。切勿降低架构标记、删除新列或在两个数据库之间复制单个表。
