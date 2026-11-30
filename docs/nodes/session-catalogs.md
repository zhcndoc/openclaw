---
summary: "发现、导入并继续网关和配对节点上的本机会话记录"
read_when:
  - "浏览另一台计算机上的 Codex 或 Claude 会话"
  - "在其所属终端中恢复本机 CLI 会话"
  - "在源清理之前在 OpenClaw 中保留本机转录本"
  - "配置会话目录可见性或关闭开关"
title: "Node 会话目录"
sidebarTitle: "会话目录"
---

Cold catalog listing waits up to one second per provider, concurrently. Providers that
finish within that budget return normally. When a page is already available for
the same caller and query, listing returns it promptly while discovery refreshes
in the background; an already-settled refresh returns its fresh page instead.
A slow provider returns `catalog.pending: true` without treating healthy discovery
as an error; when available, its latest available page for the same caller and query
is included with hosts marked `pending: true`. A pending refresh retains the last
catalog failure until a successful enumeration clears it, including an empty result.
A failed catalog enumeration can return that page with
`catalog.error.code: "catalog_stale"` and the underlying error in its message.
Completed host results are authoritative, including offline or unavailable hosts;
the Gateway does not replace those results with older rows, even while another
host is pending. Providers own their
host snapshot freshness and invalidation. Other providers remain usable. Late results refresh the page for the next list;
existing host progress updates remain supported.

If a late progress update fails while its subscriber is active, the Gateway logs
`Session catalog progress update failed; refresh the catalog to retry.` Refresh
the catalog to request the current rows again. Disconnecting intentionally ends updates.

这些后备页面受内存限制，并因配置或提供程序注册更改以及目录存档操作而失效。每次交付都会重新检查当前可见性和本地会话身份。一秒预算涵盖提供者发现和排队，而不是会话投影准备或等待网关事件循环所花费的时间。

Unchanged transcript or automation notifications preserve local catalog entry order
and reuse the frozen metadata snapshot. Committed entry changes refresh it. If multiple
completed, plugin-owned sessions bind the same native source, the adoption helper
chooses the greatest session key in binary (UTF-8) order, independent of notification
or enumeration order. Explicit agent ownership still limits eligible sessions.

Paired-node discovery reuses the current committed node inventory while pairing
writes are queued. Committed pairing receipts refresh that inventory from the
owner's prepared rows without another database read, including when a node's
access is revoked. Missing or incomplete publications still reload from storage.

启用诊断后，慢速提供者警告会报告经过的时间，包括排队和异步 I/O. `isMainThread` 识别调用线程；它不测量 CPU 时间。每个提供商注册时，调试日志记录都会发出每个提供商 ID 及其 `providerIdHash` 一次，因此可以在不记录会话内容的情况下归因警告。

## <a id="import-transcripts"></a> 导入成绩单

将本机转录本导入到 OpenClaw 的持久会话存储中，以便在源工具清理其历史记录或源计算机变得不可用后保留它。在会话侧栏中，打开目录行的菜单并选择 **导入到 OpenClaw**。当副本准备就绪时，成功通知会提供 **Open 导入的会话**。

从 CLI 导入一份转录本或所有可见目录行：

```bash
openclaw sessions import claude <thread-id>
openclaw sessions import codex <thread-id> --host <host-id>
openclaw sessions import --all --dry-run
openclaw sessions import --all --json
```

捆绑提供程序的目录 ID 为 `claude`、`codex`、`openclaw`、`opencode` 和 `pi`。使用 `--catalog <id>` 过滤批量导入，使用 `--source-home <id>` 从特定源主目录选择单个转录本。有关连接选项和批量导入输出，请参阅 [sessions CLI](/cli/sessions)。

导入适用于任何可读目录，包括网关上的源、无头配对节点、macOS 应用程序和 Linux 应用程序。导入期间必须可以访问源。导入的副本是所选代理拥有的普通 OpenClaw 会话，具有源出处和不受信任的引用通知。导入的副本以 [drafts](/concepts/multi-user#drafts) 开头，仅对其创建者和网关管理员可见。通过现有会话共享控件发布副本以与其他人共享。重新导入会保留副本的当前可见性，包括明确发布的副本。禁用草稿后，导入的副本将遵循网关的默认可见性。 Control UI 和 CLI `--all` 提供目录行的名称作为初始标题（如果可用）。单会话 CLI 导入使用通用 `Imported <catalog label> session` 标题。 RPC 调用者可以为新导入的会话提供 `displayName`（1–500 个字符）；重新导入永远不会重命名现有会话。它没有本机模型锁或节点执行绑定，并且导入不会恢复或分叉本机会话。源记录保持不变。

重新导入该代理的相同目录、主机、源主目录和线程会更新相同的 OpenClaw 会话。仅附加以前未见过的成绩单项目；未更改的源添加零个项目。这是显式同步：当您再次导入时，稍后的本机消息将被保留。

Import preserves the catalog's projected transcript text and available tool display
facts, not the original native files or raw provider records. Display facts let
the Control UI use the same conversion before import and after reopening the copy;
stored reference text keeps its untrusted-content framing. Existing copies made
without these facts keep their original presentation. Each import retains up to 50,000 transcript items
or 64 MiB of projected history, whichever comes first, starting with the most
recent history. Provider truncation and the existing per-item text limit still
apply. Pagination also stops on a repeated continuation cursor or after 50,000
page requests. If these bounds omit older items, the result has `complete: false`
and the CLI warns that the copy is incomplete.
`importedItems` counts newly appended source items; `totalItems` counts source
items read during this import, including items already preserved. Claude and
Codex supply stable item IDs; for catalogs whose items lack IDs, re-import
identifies items by content, so an identical repeated item can be skipped once
a transcript exceeds the history ceiling. The smaller
continuation seed remains limited to 200 items and 512 KiB.

导入需要 `operator.write` 以及与读取目录记录相同的行可见性。在多用户模式下，非管理员调用者只能导入他们可以读取的行。通过每个目标写入来检查源读取访问；撤销会停止进一步复制，而已提交的内容仍保留在导入的会话中。导入副本不会采用本机会话或更改单击其目录行打开的内容。

## <a id="codex-sessions-and-transcripts"></a> Codex 会话和成绩单

官方 `codex` 插件可以在无头节点主机或本机 macOS 节点上公开非存档的 Codex 会话。目录注册不再依赖`supervision.enabled`；该选项控制面向代理的监督工具。在 Codex 插件配置中设置 `sessionCatalog.enabled: false` 以禁用操作员目录和配对节点目录命令，而不禁用提供程序或harness。该插件必须在两台计算机上仍然处于活动状态，并且节点设置保持本地同意：仅启用网关无法读取另一台计算机的 Codex 状态。

节点会公布带版本的只读 `codex.appServer.threads.list.v1` 和 `codex.appServer.thread.turns.list.v1` 命令。可使用 Codex CLI 的原生节点主机还会公布 `codex.terminal.resume.v1`。当这些命令首次出现时，请批准节点配对升级。Gateway 会通过正常的插件节点策略调用它们，并按主机隔离故障。

Paired-node rows appear as a **Codex** group in the normal sessions sidebar.
Within each host, rows group by project folder by default; a working directory
under `.claude/worktrees/<name>` folds into its origin repository, and project
groups collapse like other sidebar sections. Use the folder icon in the catalog
header to flatten or restore the project groups. The same grouping applies to
the Claude sessions catalog.
By default, selecting a row opens the normal Chat pane and reads its persisted transcript
through bounded, cursor-paginated
native item or `thread/turns/list` calls with full item projection. Available
invocations and outputs appear in ordinary tool cards. Missing outcomes stay
unknown instead of implying success or completion. Assistant messages stay
visible in source order. Browsing and newly
imported copies share this display conversion; importing adds a provenance notice
and the normal OpenClaw session controls. Tool output previews remain text-only and limited to 500 characters; expanding
activity does not fetch full native output. Structured inputs and recorded result
details use the ordinary renderer's command and diff presentation. Recorded
activity summaries reuse the harness presentation, and assistant message phases
survive import. Very large commands retain their full input but skip optional
semantic summary analysis above 10,000 characters. Inputs omitted to satisfy transport or import bounds are labeled.
Recorded Canvas, MCP app, and embed directives remain inert.
Older nodes retain their own projected text; upgrading only the Gateway cannot
restore text their reader omitted or mislabeled.
Use the row menu, the viewer header, or the **Open Codex/Claude sessions in** preference to start `codex resume <thread-id>` in the operator terminal on the computer that owns the session. The paired-node terminal path is an allowlisted PTY relay owned by the Codex plugin, not arbitrary node command execution.

终端中继与配对节点聊天延续是分开的。通告并允许目录命令和 `codex.cli.session.resume` 的连接节点可以为具有 `operator.admin` 的操作员继续存储或空闲的交互式线程。聊天反映了有限的可见历史；后续消息针对该节点上的确切线程运行本机 Codex CLI 恢复并返回最终文本，而无需流应用程序服务器harness桥。没有所需命令的节点在不继续聊天的情况下仍然可读。配对节点 **Archive** 不可用。

在网关计算机上，存储行和空闲行可以启动不同的模型锁定聊天分支。只有在操作员确认没有其他 Codex 客户端在使用后才可以存档；存储行的实时活动仍然未知。活动行不能分支或归档。

有关设置、分页、本地和配对节点延续以及元数据安全边界的信息，请参阅 [Supervise Codex 会话](/plugins/codex-supervision)。

## <a id="claude-sessions-and-transcripts"></a> Claude 会话和成绩单

默认情况下，捆绑的 `anthropic` 插件会发现网关和配对节点上的非存档 Claude CLI 和 Claude 桌面会话。设置 `plugins.entries.anthropic.config.sessionCatalog.enabled: false` 以禁用操作员目录和配对节点目录命令，而不禁用 Anthropic 模型或 Claude CLI 后端。当启用 Anthropic 插件且其 Claude 项目目录存在时，远程 macOS 应用程序节点会通告 `anthropic.claude.sessions.list.v1` 和 `anthropic.claude.sessions.read.v1`：当应用程序环境设置 `CLAUDE_CONFIG_DIR` 时为 `$CLAUDE_CONFIG_DIR/projects/`，否则为 `~/.claude/projects/`。 Claude 桌面元数据始终来自用户的主目录。当这些命令首次出现时批准节点配对升级。

如果可用 Claude CLI，本机节点主机还会声明 `anthropic.claude.terminal.resume.v1`。符合条件的 CLI 和 Desktop 行可以在其所属主机上的操作员终端中打开 `claude --resume <session-id>`。这会接管本地会话；与 OpenClaw 采用不同，它不会先分叉 Claude 会话。

该目录将有效的 Claude CLI 项目索引记录与未索引的 JSONL 转录本的有界元数据回退结合起来。该回退可识别并发非侧链交互 （`cli`） 和无头代理 SDK CLI （`sdk-cli`） 会话。 Claude Desktop 的本地元数据提供 Desktop 标题和存档状态。当两个源引用相同的 Claude Code 会话 ID 时，桌面元数据获胜； CLI- 只有转录本保持可见，因为 CLI 没有存档标志。转录读取使用不透明字节偏移游标和有界向后文件读取，因此选择大型会话或加载较旧的页面不会将整个 JSONL 历史记录读取到一个网关响应中。

目录 RPC 保留其正常方法范围：`sessions.catalog.list` 和 `sessions.catalog.read` 需要 `operator.read`； `sessions.catalog.continue`、`sessions.catalog.import` 和 `sessions.catalog.archive` 需要 `operator.write`。

目录可见性还遵循经过身份验证的调用者。 `operator.admin` 连接可以看到每个发现的行。当网关拥有少于两人的持久配置文件时，目录可见性不会改变，行也不会被过滤。在多用户网关上，非管理员连接只能看到并只能读取、继续、导入或归档记录的 `createdActor.id` 与调用者的网关配置文件匹配的行。未归属的主机 CLI 或桌面会话对这些呼叫者隐藏。这是一个受信任网关域内的隐私和协调边界，而不是敌对用户隔离；当人们不得共享对文件、凭据或工具的访问权限时，请使用单独的代理或 Gateway/host 信任边界。请参见 [ 多用户模式](/concepts/multi-user)。

网关本地 Claude CLI 行可以从普通的聊天编辑器中采用：OpenClaw 导入有界可见历史记录，在第一轮以 `--fork-session` 恢复，并保持源记录不变。

无头节点主机可以选择接入相同的续接流程：

```json5
{
  nodeHost: {
    agentRuns: {
      claude: { enabled: true },
    },
  },
}
```

仅当启用此节点本地设置并且 `claude` 可执行文件在该节点上解析时，节点才会通告 `agent.cli.claude.run.v1`。网关无法远程启用它。该命令还会通过节点现有的执行批准策略。当网关的节点命令策略通告并允许所有三个 Claude 命令时，该节点上的 Claude CLI 行变得可连续：OpenClaw 导入有界历史记录，将采用的会话绑定到该节点及其目录报告工作目录，并在那里运行每个一次性 `claude -p`。第一回合仍使用 `--fork-session`，保留源转录本。

Node-placed 依次使用节点的 Claude 默认值。在 v1 中，他们不会收到网关环回 MCP 配置或网关技能插件，无法从网关脚本重新播种，也无法拒绝附件和图像。 Claude 不通告运行命令的桌面行和节点仍仅供查看。 macOS 应用程序节点尚未通告此命令，因此其行仍仅供查看。

## <a id="opencode-and-pi-sessions"></a> OpenCode 和 Pi 会话

捆绑的 OpenCode 和 ACPX 插件还会发现网关和配对节点上的只读本机会话目录。当安装了`opencode` CLI时，节点发布`opencode.sessions.list.v1` / `opencode.sessions.read.v1`；当Pi的会话目录存在时，节点发布`acpx.pi.sessions.list.v1` / `acpx.pi.sessions.read.v1`。当新命令首次出现时批准节点配对升级。当匹配的CLI也有时，节点添加`opencode.terminal.resume.v1`或`acpx.pi.terminal.resume.v1`；然后，现有的行菜单和查看器标题可以使用 `opencode --session <id>` 或 `pi --session <id>` 在其所属终端中重新打开选定的会话。

OpenCode 通过其官方 CLI JSON/export 接口读取。Pi 读取其文档化的 JSONL 会话存储，包括项目和全局 `settings.json` 会话目录，以及 `PI_CODING_AGENT_DIR` 和 `PI_CODING_AGENT_SESSION_DIR` 覆盖项。两个目录默认都启用； 可在 Web UI 的 **Config > Plugins** 下将其关闭。

终端恢复使用存储的会话工作目录，以及与 Codex 和 Claude 相同的允许列表双工 PTY 中继。它不会暴露任意节点命令执行。

## Activity probe failures

For adopted Claude or Pi sessions on the Gateway, an unreadable transcript produces
a `plugins/session-catalog` warning with the path and recovery guidance. Check that
the Gateway can read the file. Probing retries automatically while preserving the
session link and activity marker; an access failure does not mean the transcript
was deleted.

## <a id="openclaw-sessions-and-transcripts"></a> OpenClaw 会话和成绩单

The bundled [Session Share plugin](/plugins/session-share) publishes selected
native OpenClaw sessions from a source Gateway to a paired receiver Gateway.
The source node host runs as the same user with the source Gateway's state
directory. Enable the plugin on both sides, choose source session groups, and
connect with only `openclaw.sessions.list.v1` and
`openclaw.sessions.read.v1` in `--commands`. The optional
`openclaw.sessions.catalog.list.v1` and `openclaw.sessions.catalog.read.v1` pair
adds relationship filters and **Open original**; see
[Session Share](/plugins/session-share#open-original-on-a-paired-node).

接收器在 **OpenClaw 会话** 中的源节点下显示只读行。查看者需要获得权限才能在角色限制网关上查看其他人的会话。这不允许在源上继续、终端访问或工作执行。它与在节点上托管新会话是分开的，如 [ 会话托管 ](/nodes/session-hosting) 中所述。
