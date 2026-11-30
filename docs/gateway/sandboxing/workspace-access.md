---
summary: "none、ro 和 rw 工作区访问模式、角色所需上限和技能镜像"
title: "工作区访问"
read_when: "您正在决定沙箱可以看到代理工作区的哪些内容。"
---

`workspaceAccess` 向沙箱公开的内容、角色所需的沙箱如何对其进行限制，以及技能如何镜像到沙箱工作区中。

## <a id="workspace-access"></a> 工作区访问

`agents.defaults.sandbox.workspaceAccess` 控制沙箱可见的内容：

| 值            | 行为                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `none`（默认） | 工具可以读写`~/.openclaw/sandboxes`下的隔离沙箱工作区；代理工作区未公开。 |
| `ro`             | 将代理工作区以只读方式挂载到 `/agent`（禁用 `write`/`edit`/`apply_patch`）。                                 |
| `rw`             | 将代理工作区 read/write 安装在 `/workspace` 处。                                                                    |

对于需要角色的沙箱，OpenClaw 会限制在 `ro` 处配置的 `rw` 工作区访问权限，并记录 `agent/sandbox` 警告。来宾保留一个单独的沙箱工作区，而共享代理工作区仅作为只读安装可用。这可以防止来宾共享可写代理工作区； `none` 和 `ro` 保持不变。没有角色所需的沙箱的会话保留其配置的工作区访问权限。

The session Files browser follows this workspace boundary. With local Docker or
Podman and `workspaceAccess: "none"`, listings, searches, previews, and downloads
use the session's private sandbox workspace, including files created during
ordinary noncoding chats. An unavailable private workspace never falls back to
the shared agent workspace. Explicit `ro` access and managed project workspaces
retain their existing admitted source access. Viewing a shared session uses that
session's workspace; it does not switch to the viewer's own sandbox. Session
visibility alone does not let a sandbox-required reader browse an unsandboxed
shared host workspace. Ordinary nonsandbox-required read-only readers keep
their existing in-root access.

Recognized file references in chat can also use absolute paths under the local
sandbox's workspace mount, including a custom container workdir. Previews and downloads resolve them
through the sending conversation's admitted workspace and verify that its
existing Docker or Podman runtime exposes the same file backing. A nested bind,
container-only mount, or unrelated host path does not grant additional access.
With `ro` access, `/agent` names the admitted agent workspace; the private
container workdir is a different source and does not alias that workspace.
Managed project references read the live private checkout without pausing the
sandbox or publishing a checkpoint. Reads use verified file descriptors and may
observe an in-progress write, just like another reader inside the sandbox. If the original runtime or its namespace mapping is unavailable,
an absolute alias can fail even when the saved file remains readable through an
admitted workspace-relative reference. Reading never creates a sandbox or
reconstructs an unavailable historical mapping.

The Changes view requires an admitted project checkout. An unmanaged private
sandbox remains available in Files, but Changes returns the existing `not_git`
notice instead of running host Git against private sandbox metadata. Managed
project and admitted host checkouts retain their existing diff behavior.

## <a id="managed-project-workspaces"></a> 托管项目工作区

File tools serialize operations on the same physical file. Stopping a run cancels
its queued file operations and signals active sandbox filesystem commands to stop.
An operation waiting behind another file operation fails after three minutes with
a busy-file error and the earlier operation's running time. Retry later or work on
another file; if the file stays busy, ask the operator to restart the Gateway.
The earlier operation retains its file reservation until it actually finishes,
so a canceled or timed-out waiter cannot cause overlapping writes.

具有会话拥有的托管工作树的沙盒会话在 Docker 和 Podman 上使用私有 Git 签出。当使用 `worktree: true` 选择注册项目时，该项目可能位于代理的配置工作区之外。这授权准备源代码，而不是直接访问该主机目录。任意外部 `cwd` 值和直接项目绑定仍然受到限制。

On copy-on-write filesystems, managed Docker and Podman workspaces can clone a
prepared pnpm dependency tree. The builder and runtime use the same pnpm store
path outside the checkout, so a subsequent install can reuse those dependencies
instead of replacing them because the store moved. The default store lives in
the container's disposable `/tmp/openclaw-deps` tmpfs; its bytes are private to
that container and are not included in the projection snapshot. An explicit
`PNPM_CONFIG_STORE_DIR` environment setting (or the older `npm_config_store_dir`
spelling) or command-line store selection still takes precedence. Changed dependencies still need installation, and
package lifecycle scripts still run.

可见子会话将其托管工作树保留为以后的沙箱工作区，包括更新之前创建的会话。

Sandbox tool calls and checkpoints for the same managed worktree take turns in
arrival order within the Gateway. Waiting for workspace custody is limited to
60 seconds; a timeout reports the workspace and asks you to retry after the
current checkpoint or reconciliation finishes. An operation that already owns
the workspace must release it before requesting another checkpoint.

Rewind and branch switching keep that managed workspace and its accepted edits.
OpenClaw settles pending sandbox edits and retires the old runtime before changing
the conversation history. The next turn reuses the same private checkout under
the new conversation incarnation. Conflicting edits remain saved and block the
history change until the conflict is resolved.

The private checkout contains the selected source commit, not the host's shared
Git configuration, credential helpers, other branches, or ignored files selected
by `.worktreeinclude`. Guest preparation does not run the repository's host setup
script. Source-only checkout, snapshot, and restore operations use a
command-scoped trusted Git configuration view, so repository, worktree, global,
and included filter programs cannot execute on the Gateway—even if configuration
changes while preparation is waiting. Private-checkout packing uses that same
configuration boundary and does not lazily fetch missing Git objects. If the
source is incomplete, fetch its objects through the trusted host workflow and
retry preparation. Git still owns the registered worktree,
index, HEAD, and snapshot refs; ordinary trusted maintainer checkouts are unchanged.
The guest’s Git commands operate on private metadata. Initial non-ignored source
paths are admitted before guest execution and retained in the projection binding.
Later host-created paths enter an existing projection only after the host stages
them in the host Git index (`git add`); changing an ignore rule alone does
not admit host files, including newly provisioned files. Existing admitted source
edits and guest-created files continue to reconcile, including ignored reports
and attachments. An ignore rule alone does not make an authored file disposable.
Result capture excludes new ignored build outputs only under checkout-root
`dist/` and `.cache/openclaw-bun/`, using the guest's `.gitignore` files and the
trusted host repository's `.git/info/exclude` and global excludes. Tracked files
and exact previously admitted or accepted paths remain protected when ignore
rules change. Save durable reports and screenshots outside disposable build/cache
roots; ordinary `.artifacts/` outputs remain available to saved message references.
Source filenames must be valid UTF-8; rename invalid Git paths
before retrying preparation. Publication uses the same admission boundary.

New private checkouts are shallow snapshots. For GitHub.com projects, their
credential-free HTTPS `origin` and the matching HTTPS repository URLs (with and
without `.git`) default to `blob:none` fetches: history arrives without historical
file contents, and checkout or diff fetches missing contents as needed. These
defaults are reapplied when creating a checkout from a retained dependency
template, including templates created before these defaults existed. Host object
stores and credentials remain outside the sandbox; private repository access
still requires the existing authorized publication workflow.

The agent Git wrapper also defaults GitHub fork URL fetches to `blob:none` in
these blobless repositories. This covers HTTPS, `git@github.com:owner/repo`, and
`ssh://git@github.com/owner/repo` addresses through the agent's normal `git`
command on POSIX hosts and Docker/Podman sandboxes. Git records the fetched URL
as a promisor so later checkout and diff can retrieve fork-only file contents.
Explicit `--filter` and `--no-filter` choices are preserved. Outside projections,
full repositories and non-GitHub URLs retain Git's normal defaults. Direct
invocations of a Git binary outside the wrapper also keep native defaults.

Standalone projections also default single-remote fetches to `--depth=64`,
including implicit `origin` fetches (`git fetch`) and explicit blob filters. The projection owner marks this
Git metadata when building or reusing the checkout; shared base clones are not
marked and do not receive this depth default. This bounds each fetched tip's
history instead of downloading all commits and trees. Explicit `--depth`,
`--deepen`, `--shallow-since`, `--shallow-exclude`, `--unshallow`, and
`--update-shallow` options take precedence. `--no-filter` changes blob filtering, not the history limit.

Checkout and direct `git diff <base> <branch>` use complete file contents. History
walks remain shallow: `git log <base>..<branch>` can omit older PR commits or
include shared ancestors when the base's ancestry is missing. Fetch the base
from `origin` and deepen the relevant tips explicitly when a complete range or
merge base is required. A fixed depth is intentional: `--deepen` alone can still
fetch an old fork's entire ancestry, and `--shallow-exclude` requires a remote
branch or tag, not an arbitrary projection base SHA.

Use `github_publish` with `action: "prepare_pr"` for eligible PR continuation and
`refresh_base` for base updates. For separate commit inspection, prefer
`git fetch --no-tags --depth=1 <url> <commit>...`; deepen explicitly if the task
needs ancestry, or use `--filter=blob:none` when history is required. Existing
checkouts without blobless defaults and commands outside the wrapper need these
explicit flags for fork fetches.
An unbounded fetch in a shallow checkout can otherwise download the repository's
entire history, including obsolete blobs. Servers must support filtering;
Git warns and falls back to an unfiltered fetch when they do not.

A newly created filename containing a literal backslash cannot pass workspace
checkpoint validation. Its bytes and the pending checkpoint remain preserved.
The same authorized session can continue using its retained sandbox workspace
to inspect and explicitly correct that filename with its ordinary permitted
tools. This workspace can still contain an older view of canonical files; newer
canonical edits are not imported over the pending changes. File reads remain
available from the live checkout; command finalization and file saves continue to
report the checkpoint failure until correction allows normal reconciliation. Existing conflict checks protect concurrent
canonical edits, and subsequent preparation imports those accepted changes.
This continuation does not bypass staged conflicts, journal recovery, or the
session's current permissions, and OpenClaw does not rename or omit the file.

Host recovery snapshots retain host data under their existing rules, but
restoration does not admit that data to the guest. Use the
session's managed GitHub publication action to publish accepted changes; host credentials are not
copied into the sandbox. The runtime-owned `.openclaw/sandbox-skills` subtree
is excluded from workspace reconciliation and publication, as are the scratch
directory and dependency cache described below. Other project content under `.openclaw` is retained.
Its empty mount targets are created by the host
workspace owner before container allocation, while the skill mounts remain
read-only. This also keeps normal retention cleanup independent of container
user-namespace ownership.

Git metadata at the checkout root or in nested repositories (`.git` path
components) stays local to its runtime and is excluded from synchronization and
recovery, including previously retained inputs. Similarly named source files
such as `.gitignore`, `.gitmodules`, and `.git-notes` still reconcile normally.

At the checkout root, `.cache/vitest/`, `.cache/bun-transpiler/`, `.cache/openclaw/bun/`,
`.cache/ms-playwright/`, `.local/share/pnpm/store/`,
`artifacts/task-environment/local/share/pnpm/store/`, `.openclaw/.pnpm-store/`, and `.openclaw/tools/` caches stay with the runtime
that produced them, along with `.artifacts/vitest-workers/` compiler outputs,
`.artifacts/vitest-worker-cache/` retained compiler outputs,
`.artifacts/vitest-shard-timings.json` scheduling samples, and
`.artifacts/dist-artifacts.lock/` ownership files. The root `.openclaw/tmp/`
scratch directory also stays local, including downloaded toolchains and browsers.
Scratch remains available to later commands in the same runtime, but is not
synchronized or restored onto another runtime. Save durable outputs outside it;
other `.openclaw/` content and nested project fixtures still reconcile.
Synchronization and recovery of older pending results exclude these exact paths,
so dependency and test-tool downloads do not count as authored workspace results.
Other guest-created files under `.cache/`, `.local/`, and `.artifacts/` still
reconcile, including ignored paths and explicit staged inputs. Only the declared
disposable build/cache roots are excluded before hashing and result-size accounting;
their local bytes remain available to the sandbox. Source changes cannot remove a
runtime-owned lock subtree by replacing its parent directory.

Use `.openclaw/tmp/` for disposable output files that workspace file tools need
to read or write later. Keep `TMPDIR`, `TMP`, and `TEMP` at their inherited system
paths: native tools such as Chromium need short temporary paths for Unix sockets,
and a deeply nested checkout can exceed that limit.

pnpm can select `.openclaw/.pnpm-store/` when installing beneath a protected
`.openclaw` mount and its home store cannot hard-link into that project.
Managed binary installers use `.openclaw/tools/` for re-downloadable tools such as Crabbox.

Changed user files remain limited to 64 MiB each. If one exceeds the limit, reduce
it or move it outside synchronization before retrying; repeated messages cannot
resolve the size violation. For a newly created local sandbox file,
[`openclaw sandbox recover`](/cli/sandbox#openclaw-sandbox-recover) preserves the
file outside synchronization so the next turn can settle the remaining edits.

Local managed guest workspaces also exclude disposable `.artifacts/build-all-cache/`
build snapshots and `.artifacts/build-cache-inputs/` temporary receipts. Original
inputs admitted from the host source or its Git index remain protected even within
those roots. Guest Git metadata cannot admit generated files as original inputs.
The same input custody applies during capture, synchronization and recovery without
changing saved manifest bytes. Older archives can lack the original index
membership of saved files. Exact cache-root paths in the owned archive remain
restored inputs; new generated paths under the same directories are still excluded.
An ambiguous older cache file may therefore remain preserved.

If local workspace preparation reports that it expired during cleanup, retry the
session. Both workspaces remain intact. Older missing baseline records repair
automatically when either workspace still matches the saved baseline, or when an
intact pending-checkpoint result reconstructs that exact baseline. Repair retains
accepted path membership from surviving saved records. If needed, it also checks a
canonical candidate containing paths observed by a complete sandbox scan, so
accepted guest-created files need not be in the host Git index. These paths are
only recovery candidates: their current content must reproduce the exact saved
baseline before replacement metadata is accepted. Recovery keeps other live
edits and pending receipts. Repair can read `.openclaw/.pnpm-store/` when verifying
an older saved baseline; subsequent synchronization still keeps new cache contents
local. If neither can be verified, the error names
both preserved paths and a command to compare them. That command only inspects
differences; it does not restore the missing baseline. Keep both directories and
ask a Gateway administrator to recover the saved baseline inventory before retrying.
Recreating a sandbox does not repair missing baseline records.

For Git-backed native-node and SSH workspaces, captures use Git eligibility:
tracked and non-ignored files, marker-authenticated staged inputs, ignored files
explicitly selected by `.worktreeinclude`, and exact paths recorded in prior
captures. Unselected ignored project files stay private, including directories
that resemble staged inputs but lack a valid ownership marker. Result captures
also retain ordinary `.artifacts/` reports and screenshots, even when ignored;
initial source admission and prepared-project verification keep Git eligibility.
The declared disposable runtime and build-cache roots remain excluded, while
tracked or previously admitted build-cache inputs remain protected. Unreadable
eligible files fail capture. Plain workspaces keep their filesystem capture policy
even when staging creates Git metadata. Older remote manifests can contain cache
files whose origin is unknown; those exact paths remain preserved. This does not
change the initial Gateway-source snapshot policy.

If you are a guest, you can ask the agent:

> Bring this workspace up to date with the latest project changes, keeping my
> edits. Resolve any conflicts, rerun the relevant checks and Auto Review, and
> update the same PR. Do not merge it.

Use `github_publish` with `action: "refresh_base"` to explicitly integrate the
current target branch of a prepared or published PR, or the selected repository
base when no PR is associated, into this session's existing local managed workspace.
This action is offered only in sessions with a writable managed sandbox;
sessions running directly on the host merge the base with git in their workspace,
then publish. The Gateway fetches with its host identity and prepares any missing
file contents from the selected repository before offline merge and snapshot
operations, including the ancestor versions needed to merge diverged branches.
This also works when a partial clone already knows the base commit. A
content-fetch failure leaves saved work available for retry. Refresh preserves
saved guest files, ignored guest data, and empty directories. Preparation reads the
existing Git object store and reuses the accepted inventory for unchanged source
files instead of creating two complete temporary checkouts. The operation returns the exact
`baseCommit`, changed paths, and conflicting paths; it does not publish or change
the GitHub pull request. It accepts no repository, URL, arbitrary ref, other
session, or pull-request selector.

For prepared PRs, commit distinct staged changes before refreshing a file that
also has unstaged edits. The action preserves both versions and refuses until
that staged work is saved. Finish any pending `prepare_pr` operation first.

Resolve any reported conflicts in the same workspace, then repeat `refresh_base`
with `conflictsResolved: true` and the returned `baseCommit`. This acknowledges
that exact pending integration, including a deliberate choice to keep an unchanged
binary file. Without acknowledgment, a retry keeps reporting conflicts. Remaining
text conflict markers block completion. On completion, the calling sandbox imports
only the selected base commit and source tree through bounded stdin, reusing
available objects from host-selected snapshots when possible, then stages its
current source. Guest HEAD, branches, and commit history remain unchanged.
The result includes `review: { mode: "local", base: "<commit>" }`. Run tests and
normal Auto Review with that exact target after refresh or conflict resolution,
then publish to update the same PR, preserving its current draft or open state.
Reviewing against the old guest HEAD would
also include upstream-only changes. The operation requires the prepared sandbox
of the current agent; a direct RPC cannot supply another runtime. Publication
refuses a pending integration and never silently merges new base changes into
reviewed files. A retry, restart, or later turn resumes the existing retained
source result from the files it already applied instead of rolling them back, so
a large refresh interrupted by a turn deadline still finishes; host merge
ancestry remains outside guest Git metadata. Worktree removal is deferred while
the host integration is pending; finish refresh before retrying archive cleanup. Existing privileged PR actions
still require full operator write access.

Finish refresh and conflict resolution before downgrading. An interrupted transfer
retains a source result that earlier Gateways reject instead of applying as ordinary
workspace synchronization. Once both copies accept the transfer, that result is
cleaned and native merge state owns any remaining conflict resolution. Return to a
version supporting `refresh_base` to finish either pending phase.

私人结帐可通过 `none` 或 `rw` 工作区访问权限进行写入；显式 `ro` 保持只读。这不会使共享代理工作区变得可写。其他沙箱后端无法使用此本地托管项目投影，并且会失败并给出解释，而不是退回到主机执行。

The managed worktree remains the source of truth for files, snapshots, and
publication. OpenClaw pauses the exact execution and browser runtimes that mount
this checkout when capture or application requires a stable live tree. An existing session first
checks both workspaces against their accepted baseline without pausing. If both
are unchanged and no recovery is pending, its runtimes keep running. Changed or
interrupted checks return to paused reconciliation; file edits are never applied
from the live check. Checkpoints after commands and file mutations use the same
check for the guest workspace: commands that leave accepted files unchanged do
not pause the sandbox. Changed command checkpoints prepare file hashes and Git
blobs while the guest runs, then pause to check the current file inventory and
identities. Files changed again or too recent for safe reuse are hashed during
that pause. The guest resumes once an immutable Git result owns the final capture,
before canonical publication.
They do not create disposable filesystem snapshots, avoiding snapshot creation
and recursive retirement after each changed command. Pending recovery retains
its consistency pause. A container pause does not flush application buffers;
capture does not promise application-level transactions across background writes.
Command completion still waits for
canonical acceptance, so a read after a completed command sees its saved changes.
Acceptance preserves each workspace's file fingerprints for unchanged paths when
the shared baseline advances. The next check still walks file metadata, but only
changed or unverifiable identities need content hashing. Imported files acquire
fresh fingerprints on that check; source filesystem identities are never copied.
Later background writes remain in the private checkout for the next checkpoint.
When reconciliation uses a snapshot, the workspace lease transfers it after
acceptance and runtime resume
to a unique retired path for asynchronous cleanup. The next command can run while
cleanup continues. Before another snapshot, capture admission waits for cleanup
and retries any interrupted removal, keeping the cleanup backlog bounded.
Snapshot creation may wait for dirty data to flush. Captures requiring a stable
live tree have no fixed maximum pause duration.
Concurrent preparations of the same workspace and session
generation share queued reconciliation. Once filesystem observation begins,
later preparations require a fresh check so intervening edits remain visible.
Completed preparation results are not cached. Each caller retains its own
cancellation and authority checks. Reuse waits for reconciliation before returning
the workspace, so the next command sees imported host edits and unresolved
conflicts cannot be bypassed. The `managed worktree preparation` log records
exclusive `reuse.*` entries in `phaseDurationsMs` and `reuseDominantPhase`, covering
both unchanged probes, capture preparation, and reconciliation phases. Custody
waits remain in the existing `workspaceWait` field. These timings include work
performed while guests run;
they are not pause durations. OpenClaw records pending results and
rollback journals in SQLite. Imports into the private checkout keep runtimes paused
through settlement. A conflict-free retry whose file edits are already applied
accepts the remaining receipt without writing another recovery journal. Conflicted
results retain their durable acceptance marker. New shell calls and command preparation wait for an active
checkpoint to release the workspace before proceeding; background commands do not
hold that preparation lease for their entire lifetime. Files and assistant-media
reads select the current backing without acquiring checkpoint custody or pausing
runtimes. Each read retains its session and workspace authority checks; sandbox
aliases also verify the existing runtime mount. For local sandbox sessions, a retained
private checkout remains the preview's live view; direct host edits enter that view during the next workspace
preparation. File saves checkpoint guest changes, compare the editor hash, update
the canonical file, and import the saved change into the private checkout under the
same custody before resuming its runtimes. Capture,
publication, and lifecycle operations retain their reconciliation lease and pause
requirements.
GitHub publication resumes the guest after its changes settle into the canonical
worktree. Git staging and snapshot verification then read that accepted host view
under the same reconciliation lease. Background guest edits made during staging
remain in the private checkout for the next checkpoint; they cannot mix into the
snapshot being published. Source admission and Git safety checks remain unchanged.
Ordinary reconciliation uses btrfs capture for guest exports from private
checkouts provisioned as subvolumes. A snapshot that omits nested subvolumes is
discarded and captured again under pause, preserving their contents. Once an
immutable result owns the source bytes, staged-file materialization, Git patch
preparation, and temporary-file cleanup run with the guest resumed. Imports pause
again before confirming the target and applying changes; edits made during
preparation cause a visible conflict and remain saved. Base refreshes also prepare
canonical merge trees, temporary checkouts, and patches with the guest running.
The target is checked again under pause before application; concurrent guest
writes are preserved as conflicts. Successful two-sided transfers resume before
temporary-tree and accepted-result cleanup. Recovery of interrupted guest mutations
still keeps the guest paused until both workspaces accept the transfer.

GitHub PR preparation and base refresh download commit history and missing objects
with the guest running. After those downloads finish, OpenClaw checks the guest's
current Git state and reacquires the pause for the workspace transfer. If another
operation changed the host HEAD or pending integration in between, preparation
fails with a retry message and preserves the workspace. Immutable object downloads
do not hold the guest frozen; capture, file application, and pending-transfer
recovery still require consistency pauses.

On a first PR import, canonical Git snapshot and manifest checks run under the
host lease while the guest continues running. OpenClaw then observes the guest's
Git state and pauses it to capture its manifest. An intervening checkpoint
invalidates the prepared canonical view and asks for a retry. Both manifests remain necessary
to preserve authored empty directories and other differences outside Git trees.
Dirty files, staged-only edits, and mismatched source heads still reject the import.

Each successful container pause records a `sandbox/quiescence` info log with a
bounded reason (`checkpoint`, `preparation`, `publication`, `retirement`, `restore`,
or `reconcile`) and that reason's process-lifetime counter. Already-paused runtimes
and stopped containers do not increment it; counters restart with the Gateway.
Release records `Local workspace unpause` with the same `reason`, elapsed
`durationMs`, `dominantPhase`, and `dominantPhaseMs`. The bounded JSON field
`phaseDurationsMs` lists every cumulative phase lasting at least one second;
shorter phases are omitted. Fixed `operation.*` sub-phases distinguish Git-state
verification, pristine source checks, canonical snapshot preparation, and commit
bookkeeping during base refresh. These use the same exclusive timing field and
include awaited worker and Git work, not just Gateway CPU time.
Publication also reports reconciliation phases (`scan`, `staging`, `materialization`,
`preflight`, `patch`, `apply`, `acceptance`, and `cleanup`). Its fixed `operation.*`
sub-phases separate source admission, Git policy preparation, snapshot safety checks,
index copying, Git staging, admitted-path pruning, attribute verification, and
temporary-index cleanup. The diagnostics timeline observes these same structural
phases without file paths or content. Timings preserve the existing consistency pause;
they do not establish that a long operation waited for a fixed timeout.
Initial workspace-lease acquisition precedes the pause.
Resume inspection, generation validation, and unpause
are separated as `resumeInspect`, `resumeAuthority`, and `unpause`. Engine-command
times include broker admission, transport, and command completion, not just engine
execution. All runtime targets are inspected before the first runtime is paused;
each runtime's live authority is still checked immediately before pausing.
`durationScope=observed` means recovery found an already-paused
runtime and cannot measure the earlier owner's interval; `durationScope=owner`
covers this owner's pause. `outcome` distinguishes a resumed, already-running, or
removed runtime. Failed resumes retain custody and do not log a successful release.
Workspace mutations above 1 MiB use the existing compressed worker transport when
it reduces their size; persisted checkpoint and rollback-journal bytes do not change.
The `agents/worktrees` warning `Local workspace oversized mutation` samples at most
once per minute per process. It reports serialized and wire bytes, top-level field
bytes, fingerprint blob count and bytes, and journal entry/directory counts and tree
reference bytes. Field string sizes are UTF-8 bytes; fingerprint bytes count the
base64 strings. Journal samples include 16-hex SHA-256 prefixes of the exact pack
and JSON bytes. Correlation fields contain hashed workspace and durable plan IDs,
an attempt UUID, 12-hex base/target Git commit IDs, target side, and lifecycle reason.
Each reconciliation apply attempt logs one start and finish with that correlation;
outcomes are `applied`, `replayed` (no file mutations), `conflict`, or `aborted`
(the attempt threw; this does not prove rollback or absence of committed effects).
The plan stays the same across retries and both sides of a base refresh; the attempt
changes. A missing finish indicates an interrupted process. These logs contain no
paths, raw workspace identifiers, or document contents. Prepared
mutations report their already-compressed wire size and available publication fields.
Captured workspace authority is checked again after
filesystem and engine preparation, immediately before filesystem commands,
container creation/start/setup, and late browser restarts. Closing the owner
during preparation prevents those effects rather than rejecting only afterward.
Stopping a run blocks new commands and file operations while allowing its accepted
workspace changes to finish checkpointing. Accepted command cleanup waits for an active checkpoint to resume the runtime
before reaping its processes. Its reap budget starts after admission; the command's
original exit and timeout results remain unchanged. Termination checkpoints any
final writes from signal handlers before returning, including when an earlier
finalization already checkpointed the command. Cleanup retains the workspace owner
until termination and finalization finish, even after the parent exits.
Settlement still requires the original
session and worktree binding and live Gateway ownership; a replacement session or
unresolved checkpoint failure cannot be reported as a clean stop.
Conflicts preserve both versions and block further
settlement until resolved. A retry or restart recovers the same pending result.
Archive, reset, and deletion settle changes before retiring their runtimes;
successful retirement clears owned pause receipts without resuming those runtimes.
Failed retirement preserves guarded recovery for surviving paused runtimes.
Projection cleanup follows the existing managed-worktree snapshot retention.
Accepted guest-created ignored files (including symlinks) and empty directories
survive archive and restore through the same pending-result recovery owner. This
does not force ignored paths into Git publication or import unrelated ignored host
files. Older versions leave that recovery receipt intact but do not apply it;
return to a supporting version before continuing guest work.

对于 OpenShell 后端，`mirror` 模式仍然使用本地工作区作为执行轮次之间的事实来源，而 `remote` 模式在初始种子之后使用远程 OpenShell 工作区作为事实来源。应用相同的访问规则：`none` 允许私有工作区写入，而 `ro` 禁用写入。

Inbound media is copied into the active sandbox workspace (`media/inbound/*`).
Image facts that retain a staged path load that copy on later turns; missing
copies and paths outside the active sandbox remain unavailable. Admitted native
attachments recorded only as managed `media://inbound/` references load their
originals from the Gateway media store, including after a restart or workspace
template reuse. They do not require a guessed sandbox filename. This does not
grant file tools or image paths written in prompt text access to the host store.
If a previously included image becomes unavailable, replay keeps a resend notice
and stops retrying that image for the retained session decision. Resend the image
as a new attachment to make another attempt; other attachments remain available.
For a managed project session, attachments on follow-up messages use that
session's private checkout, including after its worktree has been created.
Attachment staging retains the managed workspace owner until the copy settles.
If the worktree is removed while an attachment is being read, staging stops
before creating its input directory or file; the original attachment remains available.

`image_generate`、`video_generate` 和 `music_generate` 还将本地保存的输出复制到请求沙箱中 `media/inbound/` 下的私有、Git 忽略的目录中。工具结果和异步完成报告 `Sandbox file` 路径，用于后续读取、编辑和 shell 处理。渠道交付仍使用托管原件。每个副本仅限于配置的介质大小限制和 50 MiB 中较小的一个。不会下载仅限远程的视频 URL 进行暂存。如果工作区是只读的或者暂存失败，结果会报告沙盒副本不可用；生成和交付仍然成功。重置或删除请求会话会停止进一步的沙箱复制，并阻止完成传送到替换会话。如果配置重新加载在复制之前更改了沙箱策略、工作区选择或介质大小限制，则暂存会停止并显示相同的警告，而原始文件仍然可用。

<Note>
**Skills**：`read` 工具是基于沙箱的。通过 `workspaceAccess: "none"`、OpenClaw 将符合条件的技能镜像到沙箱工作区 （`.../skills`） 作为只读指令根；其他私有工作区文件保持可写。使用 `"rw"`，工作区技能可从 `/workspace/skills` 读取，并且合格的托管、捆绑或插件技能将具体化到生成的只读路径 `/workspace/.openclaw/sandbox-skills/skills` 中。

Local container mounts and sandbox file tools enforce these read-only roots.
Generated skill copies carry their own Git ignore rule, so ordinary Git discovery
omits them while tracked changes and other project files remain visible.
The Gateway refreshes its own mirrored copies even when an earlier copy inherited
read-only directory permissions; no manual permission repair is needed.
Unchanged skill snapshots reuse their mirrored copies. Docker and Podman retain
this reuse after large bursts of different sandbox preparations. When supporting files
change, the Gateway reconciles regular skill trees incrementally: changed files
are replaced, removed files are pruned, and unchanged copies are retained.
SSH and OpenShell shell execution relies on the remote host or OpenShell policy
for filesystem restrictions; `workspaceAccess` alone does not make remote shell
paths read-only.
</Note>
