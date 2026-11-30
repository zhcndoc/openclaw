---
doc-schema-version: 1
summary: "默认基于 SQLite- 的内存后端，具有关键字、向量和混合搜索"
title: "内置内存引擎"
read_when:
  - "你想了解默认的内存后端"
  - "你想配置嵌入提供商或混合搜索"
  - "你正在从已移除的 QMD 内存后端迁移"
---

The builtin engine is the default memory backend. By default, it stores your
memory index in a per-agent SQLite database and needs no extra dependencies to
get started. It also supports PostgreSQL when the agent store selects that engine;
see [PostgreSQL search and requirements](/gateway/postgresql#search-on-postgresql).

## <a id="what-it-provides"></a> 它提供什么

- **Keyword search** via SQLite FTS5 (BM25 scoring) or PostgreSQL native full text.
- 通过任意受支持的提供商生成的嵌入向量进行**向量搜索**。
- 结合两者以获得最佳结果的**混合搜索**。
- **使用固定规则按相关性、新近度和写入时间重要性对**进行排名。
- **多样性感知排序**，默认对混合结果启用 MMR。
- **可信触发器召回**，无需召回模型即可获取有界的回复前上下文。
- 通过对中文、日文和韩文进行三元组分词实现 **CJK 支持**。
- 使用 **sqlite-vec 加速**数据库内向量查询（可选）。

本机 sqlite-vec 查询在单独的只读进程中运行，因此缓慢的查询不会阻塞网关事件循环。取消搜索将终止其查询过程； OpenClaw 不会在网关线程上重试该本机查询。查询为每个数据库重用一个进程，最多有两个进程处于活动状态。空闲进程在 30 分钟后或当另一个数据库需要容量时退出。每个查询都会重新打开数据库，以便提交的更新和替换的索引保持可见。

关键字检索、召回元数据、策划的触发器和项目候选以及源时间戳使用内存搜索工作器。网关等待预测的行并应用相同的排名。仅会话搜索会保留调用者的最终元数据和时间戳读取，因为额外的工作请求会增加测量的延迟；其他检索读取在网关事件循环之外运行。搜索保留其索引生成，直到工作人员关闭其读取器；检索元数据是在候选检索后读取的，因此被遗忘的块被排除在外。这不会更改存储的数据、配置或升级行为。

网关准备就绪后，空闲预热会在第一次搜索之前加载活动内存核心检索工作线程。它不会打开索引、启动嵌入提供程序或延迟准备就绪。在预热完成之前到达的请求仍然正常初始化检索；工人保留现有的闲置退休政策。

如果在内存文件中的关键字匹配准备就绪后，语义检索达到 30 秒的工具截止时间，`memory_search` 将返回这些匹配项并带有部分结果警告。会话记录命中需要新的可见性检查，并且被排除在超时恢复之外。部分响应不会使整个记忆语料库进入超时冷却。当代理未提供最终答复时，后备警告会说明超时持续时间以及部分结果是否可用。

## <a id="when-to-use"></a> 何时使用

对于大多数用户来说，内置引擎是最佳选择：

- 开箱即用，无需额外依赖。
- 对关键词和向量搜索都有良好支持。
- 支持所有嵌入提供商。
- 混合搜索结合了两种检索方式的优点。

内置引擎可以使用 `memory.search.extraPaths` 索引工作区之外的目录。它使用有界词汇查询扩展来提高会话回忆，但它不提供学习或基于模型的相关性重排序阶段。其MMR通证使用固定规则并在本地运行。

如果你希望获得带有自动用户建模的跨会话记忆，请考虑 [Honcho](/concepts/memory-honcho)。

## <a id="getting-started"></a> 入门

默认情况下，内置引擎使用 OpenAI embeddings。如果 `OPENAI_API_KEY` 或 `models.providers.openai.apiKey` 已经配置好，那么向量搜索无需额外的内存配置即可工作。

要显式设置提供商：

```json5
{
  memory: {
    search: {
      provider: "openai",
    },
  },
}
```

如果没有 embedding 提供商，则只能使用关键词搜索。

To force local GGUF embeddings, configure the bundled
[llama.cpp provider](/plugins/llama-cpp), then point `local.modelPath` at a
GGUF file:

```json5
{
  memory: {
    search: {
      provider: "local",
      fallback: "none",
      local: {
        modelPath: "~/.openclaw/models/llama.cpp/hf_ggml-org_embeddinggemma-300m-qat-Q8_0.gguf",
      },
    },
  },
}
```

## <a id="supported-embedding-providers"></a> 支持的 embedding 提供商

| 提供者          | ID                  | 笔记                               |
| ----------------- | ------------------- | ----------------------------------- |
| 基岩           | `bedrock`           | 使用 AWS 凭证链       |
| DeepInfra         | `deepinfra`         | 默认：`BAAI/bge-m3`              |
| Gemini            | `gemini`            | 支持多模态（图像 + 音频） |
| GitHub Copilot    | `github-copilot`    | 使用你的 Copilot 订阅      |
| LM Studio         | `lmstudio`          | Local/self-hosted                   |
| 本地             | `local`             | OpenClaw-托管llama.cpp服务器   |
| Mistral           | `mistral`           |                                     |
| Ollama            | `ollama`            | Local/self-hosted                   |
| OpenAI            | `openai`            | 默认：`text-embedding-3-small`   |
| OpenAI-兼容 | `openai-compatible` | 通用 `/v1/embeddings` 端点   |
| 航程            | `voyage`            |                                     |

将 `memory.search.provider` 设置为切换离开 OpenAI。

## <a id="how-indexing-works"></a> 索引如何工作

OpenClaw indexes `MEMORY.md`, an existing root `USER.md`, and `memory/*.md` into
chunks (400 tokens with 80-token overlap by default) and stores them in a
per-agent database. OpenClaw does not create `USER.md` automatically.

每个块都可以携带可为空的重要性和触发器元数据。空值表示中性，因此旧索引仍然可用。搜索会在应用 MMR 多样性处理之前，结合混合相关性、时间衰减和重要性；触发器召回只会注入经过整理或提升为可信的条目。

Each indexed chunk also has database-owned provenance: origin class (`owner`,
`agent`, `untrusted`, or `system`), session kind, observation time, and an
optional supersession key. This metadata is stored separately from Markdown
so recalled prose cannot rewrite its own trust classification. Automatic
session ingestion also records source-session origins for its staged entries,
which support selective deletion after promotion. For coverage and limits, see
[Memory provenance and deletion](/concepts/memory-provenance).

- **Index location:** the owning agent database; SQLite uses
  `~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite`, while PostgreSQL keeps
  a local anchor at that path and stores the index on the server.
- **SQLite storage maintenance:** WAL sidecars are bounded with periodic and
  shutdown checkpoints.
- **文件观看：**对内存文件的更改会触发去抖重新索引（1.5s默认）。
- **索引兼容性：** 更改嵌入提供程序、模型、设置、配置的源或范围可以暂停搜索，直到您明确重建为止。请参阅 [ 提供商选择 ](/reference/memory-config#provider-selection)。
- **按需重新索引：** `openclaw memory index --force --agent <id>`

When Memory Core owns the memory slot, a fresh Gateway start opens an agent's
memory manager on its first memory search, flush, or turn that needs it, so an
idle Gateway does not start index and transcript workers for every agent. Once a
manager has run in the Gateway process, the Memory Core service schedules each
configured agent's memory manager to open again whenever the service restarts,
including after plugin replacement and memory or agent configuration changes. This
background activation waits for that agent's database preparation, including
after an upgrade or restart, without delaying Gateway readiness. Failed
preparation reports the database's repair guidance. Watched file changes can
then update the index without a search or agent turn. Retiring an
instance closes its managers, including file watchers, timers, and session
listeners. A session startup scan still in progress stops after its current
step, so disabling or replacing the plugin does not wait for it. Plugin reload also stops and restarts the retained Memory Core
service around publication, so its managers use the current embedding providers,
including providers loaded on demand, without waiting for a search or turn. If
reload fails after draining managers, recovery restarts their previous services
and schedules their index activation before reporting the previous runtime restored.
Service stop joins pending activation before closing its managers. Memory Core running only as
another memory plugin's consolidation sidecar does not start these indexes automatically, and it
does not register `memory_search` or `memory_get`; the selected memory plugin owns recall.

当索引标识报告 OpenClaw 分块实现更改时，正常或 CLI 搜索会在返回结果之前重建它。重建使用代理的当前嵌入设置；状态检查保持只读。

Resident searches read the published index without starting source-wide
reconciliation. Pending updates remain visible as a stale-result warning.
File watchers apply changes incrementally. Session transcript indexing waits until the
agent has had no transcript changes or running turns for 30 seconds. While the
agent is active, pending changes keep their original age. After about five minutes,
indexing starts in the next gap between turns without waiting for another quiet
period. Ordinary session passes wait for a gap between turns. One pass covers the agent's pending
sessions, sharing transcript preparation, embedding-cache reads, and bounded
publication transactions. If a turn starts during a pass, indexing finishes its
current bounded group and resumes after the next quiet period.
The same indexing timer also checks for missed file and transcript events every
five minutes, using the existing maximum-deferral interval. This recovery pass
runs even during an active turn and keeps the published index available to searches.
The deadline bounds when recovery starts; source size, embedding failures, and
full-rebuild backoff can delay completion. Standalone `openclaw memory search`
refreshes sources before returning because it has no resident maintenance timer.
Repeated notifications for an unchanged transcript do not rewrite its source
metadata; changes to its content, timestamp, or size still update the index.

失败的会话通过（包括已处理的嵌入提供程序回退故障）将保留其待处理的工作，并在 1、5 和 15 分钟后重试，并遵循相同的空闲门。最后一次自动重试也会等待任何完全重建冷却时间结束。在这些自动重试之后，另一个转录本更改或轮换活动可以开始新的重试系列。跑步转弯可以延长任一延迟。

New session content becomes searchable after that delay. The current turn already
has its own content in context; `memory_search` does not force a transcript flush.
Graceful shutdown does not flush queued indexing. On the next startup, incremental
catch-up resumes from each source's indexed sequence, including rewrites and
compaction. Startup compares source metadata; missing transcripts are parsed and
checked for indexing eligibility once the background pass can run. Explicit source
diagnostics still inspect content to exclude system-only transcripts from eligible
counts. A failed full rebuild retains
its full-retry state; ordinary dirty content does not itself force a rebuild.
An index built before any content exists remains valid as content arrives;
restarting does not require a full rebuild just because the index started empty.
Growing session transcripts and edited memory files retain unchanged indexed
chunks and embed only new or changed chunks, even when the embedding cache is
disabled. An edit that changes every chunk of a memory file, such as a line
inserted at the top, still replaces that file's chunks. An explicit full
rebuild still replaces the complete index.
If a memory file changes or disappears during indexing, only that file's
unfinished work is retried incrementally. Other files finish indexing, and
the changed file's obsolete chunks are not published.

自动完全重建重试会在失败后等待 30 秒。重复故障导致双倍延迟，最多可达 30 分钟；成功的重建会重置它。搜索会继续读取已发布的索引，并且当其身份有效时，目标会话更新仍然可以发布。显式 CLI 修复绕过进程局部冷却。

Optional embedding-provider failures also share their 30-second recovery cooldown
with background maintenance. Searches retain keyword recall, and existing
semantic indexes remain intact. An already keyword-only index can still accept
file updates during the cooldown; semantic indexing resumes after recovery.

Local file observation runs in one shared file worker, including initial directory
discovery, native watching, and change settling. Large memory trees therefore do
not require directory traversal on the Gateway's main thread. Indexing stays with
the memory manager, which receives dirty notifications before debounce and reads
published watcher health without polling the worker. Startup waits for watcher
readiness; shutdown joins native cleanup, and the last watcher closes the worker.

If the shared file worker exits unexpectedly, Memory Core reports unavailable
watcher health and logs a warning. It restarts after 0.5, 2, and 5 seconds,
restoring live subscriptions and rescanning their scopes to catch missed edits.
Four failures within one minute stop automatic restarts; health remains unavailable
and the indexing timer continues to reconcile memory. Restart the Gateway after resolving
the worker failure to resume observation. Normal shutdown does not restart the worker.

When native file watching is unavailable, Memory Core uses background polling
with a 30-second default interval, including when polling is explicitly enabled
with `CHOKIDAR_USEPOLLING`. A valid `CHOKIDAR_INTERVAL` overrides this default,
with a 20 ms minimum. Shorter intervals increase background scanning cost,
especially for large memory trees. Native events
still trigger prompt, debounced updates. Native watchers also perform a full
recovery scan every five minutes, so a missed native event can take that long to
be detected. This recovery interval does not change polling cadence. Automatic
fallback logs one warning per watcher lifetime. Agents in the same process share
observations of the same admitted root, retaining each agent's file-selection
rules. Joining or leaving an unchanged selection keeps the existing filesystem
baseline; changes to the combined scopes or enabled file kinds rescan it.
More than 128 combined scopes use additional bounded subscriptions. If a
shared observation fails, its members retry independently for the rest of their
watcher lifetimes, so one failing scope cannot repeatedly disable healthy peers.
The last agent to stop observing a root closes its subscription. A running memory
manager exposes each local observation's
mode, polling interval, and `pollingFallback` in its status under `custom.watcher`;
standalone status inspection does not start a watcher. The filesystem
library does not currently retain the fallback reason or retry native selection;
the warning says when no reason was reported. Restart the Gateway after resolving
the native backend problem to try native watching again.

If the host runs out of native file-watch capacity, Memory Core logs one warning
and disables its watchers. The indexing timer continues incremental synchronization
to discover file changes at its five-minute recovery interval. Searches use the
previous index while that work finishes and report pending updates. Restart
the Gateway after restoring watch capacity to enable native watching again.

Incremental indexing, stale-source cleanup, and cache pruning wait asynchronously when
another SQLite writer is active. Cache pruning removes entries in bounded
batches, in the order described below, yielding between batches while preserving
the existing cache cap.

Full reindexes build a replacement in a temporary database and publish the
memory tables atomically. Concurrent searches and status reads keep using the
published index; a failed rebuild leaves that index intact. The embedding cache
can miss vectors that are still in the published index. With embedding caching
enabled, full rebuilds reuse those
vectors in bounded source batches when provider, model, provider settings, input
format, chunk hash, and dimensions match. Invalid vectors are embedded again.
The embedding cache
may temporarily hold up to twice its configured row cap during a full rebuild,
so new embeddings do not evict cached vectors that later batches still need.
It is pruned to the configured cap after publication or abort. A suspended
background rebuild keeps that temporary budget until it resumes or is discarded.
A process crash
can leave the temporary excess until the next cache write enforces its capacity
budget. Incremental writes keep their normal pre-insertion cap. When entries
must be evicted, the cache first takes entries for the active embedding provider
that no published chunk references and that were written before the oldest published chunk, oldest
first. A full reindex rewrites every chunk, so these entries predate the index
that dropped them. Incremental syncs keep unchanged chunks, so the oldest
published chunk can be much older and fewer entries qualify. Newer unreferenced
entries, such as a retry's or another sync's unpublished vectors, keep plain
oldest-first order. At or below the cap nothing is removed.

After a successful publication, the embedding cache also drops entries the
published memory index already holds byte for byte. An ordinary sync that
finishes its memory files without failing or deferring work removes the entries
written since it started, or since the oldest earlier sync that did not finish
cleanly. A full rebuild, once it publishes, removes the entries it wrote and the
older entries its new index now holds, since it rewrote every chunk. An entry
goes only when every published chunk with its text hash holds the same
vector and at least one of those chunks belongs to a memory file indexed with
the active provider, model, provider settings, input format and dimensions.
Entries whose vector differs from any published copy, entries for unpublished
or session-only text, and entries of other providers or provider aliases stay.
Failed, partial and deferred runs keep their entries for the retry, until a
later run publishes the same vectors. Unchanged chunks of an edited memory file
are then read from the published index instead of the cache, so they are not
embedded again; text copied or moved into a different memory file is embedded
again. The cleanup runs in bounded batches after publication, outside the
publication transaction. An error is logged and does not fail the sync. A
disabled cache keeps its entries.

其他代理状态（包括同一数据库中的会话和记录）将被保留。使用 [ 内存索引命令 ](/cli/memory#memory-index) 进行仅内存修复。

`openclaw memory status` 报告每个源的存储块文本和二进制嵌入字节（JSON 中的 `sourceCounts[].chunkBytes`）。这些是有效负载大小，而不是总磁盘使用量：排除嵌入缓存、FTS/vector 表、SQLite 开销和 WAL/free 页面。

Chunk and embedding-cache vectors use little-endian 64-bit floating-point
BLOBs. The software search fallback scores these full-precision BLOBs directly
in a worker, without allocating a numeric array per chunk, even when the
optional sqlite-vec accelerator is unavailable; sqlite-vec keeps its
separate 32-bit vector index. The keyword index uses each chunk's stable integer
identity, so edits and deletion update the corresponding SQLite FTS rows directly.

On PostgreSQL, exact path matches use three B-tree indexes of bounded digests for
normalized paths, basenames, and extensionless basenames. The original path
predicate rechecks candidates, preserving search results and ranking while avoiding
a full source scan for each keyword query. Agent schema 36 installs these indexes
through Doctor; SQLite keeps its existing keyword search, including the broader
scan used by Unicode fallback queries.

代理模式 23 在本地转换现有的 JSON 向量，而无需联系嵌入提供者。它保留块 ID、出处、调用元数据和缓存标识。格式错误的遗留向量保留其可搜索文本并标记其来源以进行重新索引。无法保留的未知架构扩展会导致迁移停止，而无需重写这些表。升级或返回旧版本时，请遵循 [ 数据库版本控制和回滚合同 ](/reference/database-schemas/versioning)。

升级后，自动项目和触发器调用可能需要修复遗留来源。该修复在后台运行。回复将继续，同时自动召回保持为空，直到受影响的来源被重新分类。

<Info>
你也可以通过 `memory.search.extraPaths` 索引工作区之外的 Markdown 文件。参见 [配置参考](/reference/memory-config#additional-memory-paths)。
</Info>

## <a id="migrating-from-qmd"></a> 从 QMD 迁移

QMD 已被移除；builtin 是唯一的记忆引擎。升级后，运行：

```bash
openclaw doctor --fix
```

Doctor 删除已停用的 `memory.backend`、`memory.qmd` 和 `memory.search.qmd` 设置，包括代理范围的 `memory.search.qmd` 表单。它将 QMD 路径和额外集合保留为相应的 `memory.search.extraPaths` 条目，包括 `{ path, pattern }` 全局变量。启用 QMD 会话索引后，Doctor 还会启用内置会话索引，并将 `sessions` 添加到 `memory.search.sources`，而不启用更广泛的交叉对话调用。保留的会话重置记录保留在代理的会话目录中，并从那些原始工件中建立索引。

Doctor 仅删除 `~/.openclaw/agents/<agentId>/qmd/` 下的空每个代理 QMD 目录。非空目录保持不变：OpenClaw 已退役的 QMD 后端使用与独立 QMD 相同的布局，没有所有权标记。保留的目录不会阻止迁移或网关启动。备份后，如果您确认没有独立的 QMD 安装使用它们，则可以手动删除旧索引、模型下载、集合元数据和会话导出。

原始内存保留在 `MEMORY.md`、`USER.md`、`memory/*.md` 以及迁移的额外路径中。内置索引在下次同步时对那些相同的 Markdown 源进行索引。构建无损割接：不复制或删除原有内存内容；仅重建派生状态。

Builtin 现在通过以下功能覆盖了大多数 QMD 使用场景：

- 默认使用混合 BM25 和向量检索，随后依次应用时间衰减、重要性和项目亲和度，最后进行 MMR 多样性处理；
- 针对对话式搜索的有界词法查询扩展；
- string or `{ path, pattern, evergreen }` entries in `memory.search.extraPaths`, and
- 仅在 `extraPaths` 下可选的图像和音频索引。

QMD 查询模式的学习型 cross-encoder 重排序和 HyDE 生成不属于 builtin 记忆。MMR 可以减少重复结果，但不是学习型相关性重排序器。要替代 QMD 的进程内、零密钥 GGUF 嵌入，请安装 [llama.cpp provider](/plugins/llama-cpp) 并设置 `memory.search.provider: "local"`；如果没有嵌入提供程序，builtin 只会使用 BM25 关键词搜索。

## <a id="troubleshooting"></a> 故障排查

**内存搜索已禁用？** 检查 `openclaw memory status`。如果没有检测到提供商，请显式设置一个，或添加 API 密钥。

**未检测到本地提供程序？** 使用 `openclaw onboard` 运行一次交互式 [llama.cpp](/plugins/llama-cpp) 设置，确认本地路径存在，然后运行：

```bash
openclaw memory status --deep --agent main
openclaw memory index --force --agent main
```

独立的 CLI 命令和网关都使用相同的 `local` 提供商 ID。当您需要本地嵌入时，设置 `memory.search.provider: "local"`。

**结果过时？** 运行 `openclaw memory index --force` 进行重建。监视器在极少数边缘情况下可能会漏掉更改。

**sqlite-vec not loading?** OpenClaw falls back to in-process cosine
similarity automatically. `openclaw memory status --deep` reports the local
vector store separately from the embedding provider, so `Vector store:
unavailable` points at sqlite-vec loading while `Embeddings: unavailable`
points at provider/auth or model readiness. Check logs for the specific load
error.

### <a id="safe-index-recovery"></a> 安全索引恢复

要在过时结果或嵌入提供程序更改后重建，请显式选择受影响的代理：

```bash
openclaw memory status --agent <agent-id> --deep
openclaw memory index --agent <agent-id> --force --verbose
openclaw memory status --agent <agent-id> --deep
```

<Warning>
该索引与存储的会话、记录和其他持久代理状态共享 `openclaw-agent.sqlite`。切勿删除该数据库或其 `-wal`、`-shm` 或 `-journal` sidecar 来重置内存。内存索引无法重建以这种方式丢失的对话历史记录。
</Warning>

要在重建之前丢弃派生索引和嵌入缓存，请使用 [`memory reset`](/cli/memory#memory-reset)：

```bash
openclaw memory reset --agent <agent-id>
openclaw memory index --agent <agent-id>
```

重置要求确认；添加 `--yes` 以供非交互式使用。它仅清除内存拥有的派生表，保留非内存数据库表，包括会话和记录以及内存源文件。它可以与现有的内存维护进行协调，而无需重新启动网关，从而可以在之后重新索引保留的源。如果索引正忙，请让它完成并重试重置。重置不会收缩数据库文件或恢复已删除的数据。

如果索引失败或数据库意外增长，请保留数据库及其 sidecar，保留详细错误，并[创建并验证备份](/cli/backup)手动恢复之前。仅靠大型数据库并不能显示哪些表负责。重新索引不是会话历史记录恢复：如果移动或删除数据库后历史记录丢失，请使用经过验证的备份进行恢复[恢复工作流程](/install/backups#restore-a-full-archive)。

### <a id="reclaim-disk-space"></a> 回收磁盘空间

以 `openclaw memory status --agent <agent-id> --json` 开头。比较数据库和 WAL 大小、可重用字节、保留的嵌入缓存有效负载和每个源块有效负载。可重用字节是SQLite内已经空闲的页面；它们不是附加数据。缓存和块有效负载不包括索引和 SQLite 开销，因此它们不会解释共享文件中的每个字节。

如果需要丢弃派生索引，请创建并验证 [backup](/cli/backup)，然后通过其部署所有者停止网关并停止其他编写器。通过重置和压缩使它们停止，以便后台索引无法在命令之间重新填充缓存：

```bash
openclaw memory reset --agent <agent-id> --yes
openclaw doctor --session-sqlite compact --session-sqlite-agent <agent-id>
openclaw memory index --agent <agent-id>
openclaw memory status --agent <agent-id>
```

如果只有未使用的页面需要回收，请跳过重置并保留现有索引。 Doctor 压缩整个代理数据库，验证完整性，并报告 before/after 数据库和 WAL 大小。 Compaction需要临时磁盘空间；在完整卷上，释放空间或将经过验证的备份移动到具有足够容量的卷，然后再尝试。重建可以调用嵌入提供商并产生费用。验证后通过其部署所有者重新启动网关。重置和压缩都不会删除存储的会话或更改保留。

## <a id="configuration"></a> 配置

有关嵌入提供商设置、搜索结果限制和阈值、批量索引、多模态记忆、sqlite-vec、额外路径以及所有其他配置项，请参阅 [记忆配置参考](/reference/memory-config)。

## <a id="related"></a> 相关内容

- [内存概览](/concepts/memory)
- [内存搜索](/concepts/memory-search)
- [活动内存](/concepts/active-memory)
