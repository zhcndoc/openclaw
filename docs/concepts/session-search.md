---
summary: "搜索过往会话记录并重新打开匹配的上下文"
title: "会话搜索"
read_when:
  - "你需要查找在早期会话中讨论过的内容"
  - "你想了解会话搜索的隐私或索引机制"
---

# <a id="session-search"></a> 会话搜索

`sessions_search` 在可见的过去会话中搜索用户和助理文本。每个结果都包含 `sessionKey`、时间戳、角色和简短的匹配摘录。将返回的 `sessionKey`、`messageId` 和 `sessionId` 一起传递给 `sessions_history` 以重新打开匹配的上下文，包括会话重置之前保留的历史记录。如果没有 `messageId`，历史记录将返回最新的重置相关尾部。保留在当前视图中的显式 `messageId`（包括重置后保留的预重置行）保留当前视图行为，并且可以包括稍后的重置后轮流。当前视图外部保留的活动路径行的显式 `messageId` 打开原始闭合间隔，并且不会混合稍后的重置后轮流。

Anchored reads use `limit` to bound the surrounding messages. Omit `offset` when using an anchor.
Large transcript windows may return fewer messages to stay within the source byte limit.
Jump-to-message reads retain the requested message, and directional history cursors continue
through adjacent large messages without skipping them or reporting a false end of history.
For SQLite transcript history, a missing or off-path message returns empty history rather than
the newest tail; a `sessionId` that does not belong to the selected session key is rejected.
These rules also apply in local embedded mode, without a running Gateway.

## <a id="visibility-and-output"></a> 可见性和输出

搜索使用与 `sessions_history` 相同的配置会话可见性规则。默认值 `tools.sessions.visibility: "all"` 允许未沙盒的呼叫者在网关上跨代理搜索会话，包括其他用户的对话。跨代理访问默认处于启用状态，并受 `tools.agentToAgent` 管辖；设置 `enabled: false` 以阻止普通的跨代理访问或使用 `allow` 限制代理对（请求者拥有的本机子代理和 ACP 子会话在 `tree` 或 `all` 下保持可访问）。当呼叫者需要更窄的会话可见性时，设置显式 `agent`、`tree` 或 `self`。每对等 DM 路由分隔对话上下文，但不限制会话工具可见性。

在应用结果限制之前，调用者有效可见范围之外的结果将被删除。当启用生成会话可见性时，沙盒代理仍仅限于它们生成的会话。隐身会话仍然被排除在外； `all` 缩小可见性会阻止普通的跨代理访问。

摘录保留转录文本，包括凭据。结果受计数、摘录长度和总响应大小的限制。

Queries must contain text and cannot exceed 4,096 UTF-16 code units. A search
returns at most 25 hits. The tool trims each excerpt to 300 UTF-16 code units
plus an ellipsis when needed, within a 32 KiB result budget. Query words are
literal text; punctuation does not become database query syntax.

Broad searches query the transcript indexes directly, including archived sessions.
Matching session keys pass the current visibility checks before result limits are
applied. Searches do not page through the session inventory or retain an authorization
snapshot between requests. Passing `sessionKey` restricts the search to that session.

每个笔录搜索请求最多允许 90 秒，为读者的 60 秒预算（包括工作人员准入）留出调度和授权空间。如果超时，请使用 `sessionKey` 重试 `sessions_search` 以搜索一个会话或多个特定查询关键字。超时并不意味着不存在匹配的会话。

## <a id="control-ui-search"></a> Control UI 搜索

命令选项板和线程页面将其会话过滤器发送到网关，网关搜索该范围内的完整授权索引历史记录。浏览器不会下载会话名册来选择要搜索的记录，并且名册页面大小不会排除较旧的匹配会话。

标题搜索将标点符号和重复的空格视为单词分隔符，因此 `per session communi` 会找到标题为 **Per-session communicationscontrols** 的对话。在会话或消息下对结果进行分组时，命令选项板使用相同的匹配规则。标识符搜索保留其字面匹配。

Control UI 消息搜索匹配最终单词作为前缀，同时要求前面的单词完整。例如，`session communi` 查找 **会话通信**。面向代理的 `sessions_search` 工具保持精确的单词匹配。

在您切换到另一个对话后，命令选项板还可以按标题或文字记录分配给自定义侧边栏组的客服人员创建的对话。未分组的生成会话和子代理运行仍然从调色板中排除。群组不会授予对私人对话的访问权限，也不会将隐身或存档会话包含在主动搜索中。

Search returns a bounded set of the best matches. More matches than the result limit is
normal, not a search-completeness warning; refine the query to narrow the results. Unconfirmed
search completeness and cold archived transcripts excluded from search have separate status
messages. Cold transcript history becomes searchable again when its session is opened
and the history is restored. Search does not restore archived history automatically.
Cold sessions are excluded as soon as archival commits. Maintenance removes their
old full-text rows in bounded write transactions and resumes interrupted cleanup
on a later pass; pending cleanup does not expose archived hits.

## <a id="index-lifecycle"></a> 索引生命周期

OpenClaw stores a full-text index with the transcript rows in each agent's database.
New user and assistant messages are indexed in the same transaction that persists them, so the
index never lags live conversations; tool results, reasoning blocks, and images are excluded.
Only the transcript's active branch is searchable.

Transcripts that predate the index (for example, sessions imported by `openclaw doctor`) and
sessions whose active branch was rewound are reindexed by a background reconciliation that starts
with the next search. Deleting a session removes its index entries in the same transaction.

A response with `indexing: true` means search completeness could not be confirmed, not necessarily
that indexing is running. Returned matches remain usable, but results may be incomplete;
retry shortly.

SQLite search uses its Unicode word tokenizer with diacritic removal. PostgreSQL
search uses the `simple` text configuration with `unaccent`, retaining literal
word, phrase, and prefix matching. Its native ranking is engine-local, so scores
and result order can differ from SQLite. See
[PostgreSQL search](/reference/database-engines#search-on-postgresql) for extension
requirements and supported modes.

If a durable transcript search returns no word matches, Chinese, Japanese, and
Korean terms are retried as literal substrings. Other terms keep their word or
prefix matching. This retry scans text in the selected scope, so narrow the session
selection for large histories. Agent recall streams this retry once, retaining only the
bounded best matches. It finishes the pass even after finding matches because a later
message may have a newer timestamp. It does not expand word searches that already found hits.

Agent namespace prefixes are literal, including underscores in agent IDs.
The default-agent PostgreSQL RPC search uses a planner-selective prefix predicate
so selective text queries can start from the full-text index. Explicit session
selections and other search scopes can use different plans.

## <a id="session-search-vs.-memory-search"></a><a id="session-search-vs-memory-search"></a> 会话搜索 vs. 记忆搜索

使用 `sessions_search` 获取原始会话记录中的确切单词或短语。使用 [`memory_search`](/concepts/memory-search) 进行持久存储文件和语义回忆。 [ 实验会话记忆语料库 ](/concepts/memory-search#session-memory-search) 是对这种精确转录搜索的语义补充。

## <a id="related"></a> 相关内容

- [会话工具](/concepts/session-tool) — 公开此搜索的 `sessions_*` 工具界面
