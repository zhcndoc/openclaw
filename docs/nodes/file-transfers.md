---
summary: "将文件上传到节点终端并使用文件传输插件移动文件"
read_when:
  - "将文件拖到配对节点终端中"
  - "在节点上列出、获取或写入文件"
  - "读取目录获取限制和传输策略检查"
  - Keeping agent workspace files on a paired node
title: "Node 文件传输"
sidebarTitle: "文件传输"
---

## <a id="terminal-file-uploads"></a> 终端文件上传

Control UI 可以将文件拖到打开的配对节点终端中。本机节点主机通告 admin-only `terminal.upload` 命令；当配对升级首次出现时批准它。每个文件限制为 16 MiB，暂存在该节点上的私有临时目录中，并作为 shell 引用的路径返回到终端而不执行它。

路径插入支持 PowerShell、`cmd.exe` 和已识别的 POSIX shell（`sh`、Bash、Dash、Ash、Ksh、Zsh 和 Fish），包括 Windows 上的 Git Bash。其他 shell 重写会被拒绝，因为它们的引用规则无法安全推断；在 WSL 内运行节点主机以获得本机 WSL 路径。包含 `%` 或 `!` 的 `cmd.exe` 路径也会被拒绝，因为该 shell 即使在双引号内也会扩展这些字符。

## <a id="agent-file-transfers"></a> 代理文件传输

[文件传输插件](/plugins/reference/file-transfer)提供独立可选择的目录列表、获取和写入工具。允许一种工具并不意味着其他工具也可用；节点命令和路径策略仍然适用。

Tool paths preserve literal filename whitespace. On POSIX nodes, `"x "` and `"x"`
are different targets; include the trailing space when selecting the former.
The same node-command, path-policy, and approval checks apply to the exact path.

### <a id="gateway-workspace-files"></a> Gateway 工作区文件

文件传输插件可以将网关工作区文件调用者连接到已配对的节点。配置代理 ID、确切节点 ID 以及节点的绝对 POSIX 工作空间路径：

```json5 validate=false
// plugins.entries.file-transfer.config
{
  policyVersion: 2,
  workspaces: {
    main: { nodeId: "<paired-node-id>", remoteRoot: "/workspace" },
  },
  nodes: {
    "<paired-node-id>": {
      ask: "off",
      allowReadPaths: ["/workspace/AGENTS.md"],
      allowWritePaths: ["/workspace/AGENTS.md"],
      followSymlinks: false,
    },
  },
}
```

放置不会授予访问权限。分别授权所需的节点命令和文件路径；该示例仅授予 `AGENTS.md`。网关调用者保留自己的文档白名单。使用已解析的工作区根目录。文档读取和写入拒绝符号链接。当节点策略允许时，引导程序读取可以遵循根目录内的目录别名；最终文件符号链接仍然被拒绝。当配置的节点不可用或其工作区服务停止时，没有本地文件回退。共享网关工作区的代理必须使用相同的节点和远程根；相同的映射共享一个绑定，而冲突的映射将导致启动失败。

| 工作区操作                       | Node 命令 |
| ----------------------------------------- | ------------ |
| 读取字节及其解析的源路径 | `file.fetch` |
| 写入字节                               | `file.write` |
| 列出目录条目                    | `dir.list`   |
| 读取类型、大小和修改时间    | `file.stat`  |

`file.stat` adds no model tool. It accepts regular files and directories without
fetching contents or listing the parent, under the existing read-path policy.
For bootstrap reads, `file.fetch.rootPath` confines parent-alias resolution to
the resolved workspace root; it does not grant access beyond the node policy.
By default, unary reads and writes have a 16 MiB transfer limit. Directory reads
consume the existing `dir.list` pages. `file.write.expectedSha256` verifies the submitted bytes, not
the previous file version. Owner-document conflict checks remain in the Gateway.

With the Gateway's node duplex transport, the mapping also registers Memory file
access, workspace Skill management, and input attachment staging. Each operation
still needs its command and path grants. The mapping does not launch an agent
harness or move all Gateway state. Use the following example to configure both
hosts.

### Split-storage setup

Use this setup to keep the `main` agent's workspace on a persistent Linux node.
The Gateway keeps configuration, credentials, sessions, and canonical media
references. The node stores workspace documents, Memory source files, workspace
Skills, and staged input attachments. Memory indexing and search configuration
remain Gateway-owned; there is no separate remote Memory switch.

| Host        | Responsibility                                      | Example workspace path         |
| ----------- | --------------------------------------------------- | ------------------------------ |
| Gateway     | Maps the agent workspace and authorizes node access | `/srv/openclaw/workspace-main` |
| Paired node | Stores files and runs the workspace file services   | `/workspace`                   |

These paths can differ. The Gateway path identifies the workspace binding;
`remoteRoot` identifies the actual node directory. This setup does not copy an
existing Gateway workspace.

#### Prepare and pair the node

Install matching OpenClaw builds on both hosts. The bundled File Transfer plugin
is enabled by default; the examples enable it explicitly. If either host uses
`plugins.allow`, add `file-transfer` to that host's existing list. Keep other
required plugins in the list.

Create `/workspace` on the node and give the node service account read and write
access. Use its resolved absolute path, with no symlink aliases. Before enabling
the Gateway mapping, populate this directory:

- For an existing agent, copy its workspace files from the current host. Preserve
  its instructions and Memory files, and keep a backup before switching hosts.
- For a fresh agent, create `AGENTS.md` and the other documents needed by that
  agent. Start from the templates in the [workspace file map](/concepts/agent-workspace#workspace-file-map)
  and customize them for the agent. Do not overwrite existing documents.

Confirm that `/workspace/AGENTS.md` exists and is readable and writable by the
node service account. The Gateway does not create bootstrap documents after a
remote workspace mapping is registered.

Merge this into the **node's** `openclaw.json`:

```json5
{
  agents: {
    entries: { main: { workspace: "/workspace" } },
  },
  plugins: {
    entries: {
      "file-transfer": { enabled: true },
    },
  },
}
```

Memory and Skills requests require `remoteRoot` to match a configured node
agent's workspace. The node's agent ID need not match the Gateway's agent ID.
Do not copy the Gateway's file-path policy into the node configuration: the
Gateway owns that policy.

From the Gateway Control UI **Devices** page, create a node setup link. Run it
on the node, under the account that owns `/workspace`:

```bash
openclaw node run --pair "oc-pair://<setup-code>"
```

Keep the node running. On the **Gateway**, inspect pairing status. An
administrator-issued setup code can approve the initial device and command
surface automatically. If requests remain pending, inspect and approve them;
device pairing and command-surface approval have distinct request IDs:

```bash
openclaw devices list
# Only if a device request is pending:
openclaw devices approve <deviceRequestId>
# After device approval, wait for the node to reconnect.
openclaw nodes pending
# Only if a command-surface request is pending:
openclaw nodes approve <nodeRequestId>
openclaw nodes status
openclaw nodes describe --node <paired-node-id>
```

Use the signed node ID from this output in both places in the next example.
Do not substitute a display name or the `node run --node-id` client instance ID.
For an existing node, reconnect it after enabling the plugin and approve any
new command-surface request. A saved [`--commands` restriction](/cli/node#run-foreground)
still applies when you omit the flag; update it deliberately if it excludes a
required command.

#### Configure the Gateway

Merge this into the **Gateway's** `openclaw.json`. Preserve existing model,
channel, authentication, and plugin settings. Replace both node ID placeholders
with the same approved node ID:

```json5
{
  agents: {
    entries: { main: { workspace: "/srv/openclaw/workspace-main" } },
  },
  gateway: {
    nodes: {
      commands: {
        allow: [
          "file.fetch",
          "file.write",
          "dir.list",
          "file.stat",
          "file.create",
          "workspace.memory",
          "workspace.skills",
        ],
      },
    },
  },
  plugins: {
    entries: {
      "file-transfer": {
        enabled: true,
        config: {
          policyVersion: 2,
          workspaces: {
            main: { nodeId: "<paired-node-id>", remoteRoot: "/workspace" },
          },
          nodes: {
            "<paired-node-id>": {
              ask: "off",
              allowReadPaths: ["/workspace", "/workspace/**"],
              allowWritePaths: ["/workspace", "/workspace/**"],
              followSymlinks: false,
            },
          },
        },
      },
    },
  },
}
```

The example grants read and write access to the whole node workspace, including
hidden paths. Use a dedicated workspace with no unrelated private files. The
root entry permits operations on the directory itself; `/**` covers its contents.
The grants cover these operations:

| Operation                          | Required commands                                   | Paths covered by the example                                              |
| ---------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------- |
| Workspace documents                | `file.fetch`, `file.write`, `dir.list`, `file.stat` | Owner documents and workspace files                                       |
| Memory file access and maintenance | `workspace.memory`                                  | Workspace root, Memory source files, and maintenance output               |
| Workspace Skills                   | `workspace.skills`, `file.create`                   | `skills`, `.agents/skills`, installation records, and source staging      |
| Input attachment staging           | `file.create`, `file.stat`, `file.fetch`            | `media/inbound/openclaw-staged-*` directories and their ownership markers |

To narrow the policy, retain the paths needed by each enabled operation. See
[Workspace Skill installation](#workspace-skill-installation) for installation
paths. Gateway-installed bundled, managed, and plugin Skills remain on the
Gateway; this mapping does not copy them to the node. Explicit additional remote
roots need their own grants. Do not pre-create the `openclaw-staged-*` directories;
OpenClaw creates and checks their ownership markers.

`policyVersion: 2` is required for these positive path rules. Without a matching
node policy, access is denied. `ask` defaults to `off`, and `followSymlinks`
defaults to `false`; both are explicit here. Memory and Skills need existing
path grants, so do not use `ask: "always"` for this setup.

The Gateway command allowlist, approved node command surface, and file-path
policy are separate checks. A command deny or saved node command restriction
still blocks access. See [Node command policy](/nodes/command-policy#command-policy).

#### Select execution separately

The storage mapping does not select a model or move shell execution. Choose the
harness setup separately:

- For a remote Codex app-server, use [Codex app-server policy](/plugins/codex-harness/app-server#app-server-policy).
  Set `appServer.remoteWorkspaceRoot` to `/workspace` and run the app-server
  against the same files as the paired node. WebSocket transport remains
  experimental and unsupported for production. The remote host needs Node.js
  for Codex's attachment reader.
- For native worker inference, use [Worker-local inference](/gateway/cloud-workers/native-inference).
  Its device profile, model credentials, worker admission, and managed workspaces
  have a separate lifecycle. Selecting that profile does not create this
  persistent file-node mapping.

Review each tool's execution host. The mapping does not redirect arbitrary
Gateway-local filesystem or shell tools. In Codex, use
[`codexDynamicToolsExclude`](/plugins/codex-harness/config-fields#config-fields)
to omit OpenClaw tools that should not be exposed. For example, exclude
`gateway_exec` and `gateway_process` when the model must not use Gateway shell
tools. Native Codex tools and other plugins retain their own permissions.

#### Verify the setup

Validate both configuration files with `openclaw config validate`, then apply
the Gateway configuration. After the command allowlist is active, reconnect the
node: restart its installed service with `openclaw node restart`, or stop and
run `openclaw node run` without `--pair` under the same account and state
directory to reuse its saved connection. On the Gateway, inspect
`openclaw nodes pending` and approve the updated command surface with
`openclaw nodes approve <nodeRequestId>` if requested. A Gateway configuration
reload alone cannot approve commands withheld during the earlier pairing.

Start a fresh session for the mapped agent. Check each boundary before using the
setup for normal work:

1. On the Gateway, run `openclaw nodes describe --node <paired-node-id>`.
   Confirm that the node is connected and exposes all seven commands above.
   Check pending approvals if a command is missing or unavailable.
2. In the Control UI agent file editor, read and update `AGENTS.md` for `main`.
   Confirm the change in `/workspace/AGENTS.md` on the node.
3. Put a distinctive entry in a node Memory source file. Use the agent's Memory
   read and search tools to check it after indexing. The existing Memory provider
   configuration still applies; a file mapping does not configure embeddings.
4. Add a workspace Skill under `/workspace/skills/<skill-name>/SKILL.md` and
   confirm discovery in a new session. If you use Skill installation, also test
   installation and removal through the normal Gateway workflow.
5. Send a small input attachment to the configured harness. Confirm that the
   turn can read its staged path under `/workspace/media/inbound/`. The canonical
   media reference remains on the Gateway.

If the node disconnects or the workspace service stops, mapped workspace access
fails instead of reading a Gateway-local copy. Restore the node connection and
retry. A `Workspace does not belong to this node` error means the node's configured
agent workspace does not match `remoteRoot`. Path-policy errors require the
specific missing grant; adding a command alone cannot fix them. Do not remove
the mapping to hide an outage, because that changes which files are authoritative.

### Size-limited node connections

Before enabling this option, install matching OpenClaw builds that support
binary `file.fetch` on the Gateway and the Linux node. An older node can ignore
the binary request and send the entire file in one reply.

If a paired Linux node connects through a route that limits WebSocket replies to
4 MiB, add `boundedReplies: true` to its entry under
`plugins.entries.file-transfer.config.nodes` on the Gateway. Use the exact
paired node ID as the key. An exact-ID entry takes precedence over display-name
and wildcard policies. If you create one, copy the applicable path grants,
denials, and other policy settings into it.

The option is disabled by default. On the selected node, single-reply
`file.fetch` reads are limited to 2 MiB. Gateway workspace reads with a larger
byte budget, including the default 16 MiB, use the existing binary stream.
`dir.list` returns at most 120 entries per page. Use these pages to walk
directories because `dir.fetch` archives are unavailable on this node.
Paths must fit the 4,095-byte Linux path limit, and an optional
`file.write.expectedSha256` must be a 64-character hexadecimal digest.

A workspace read or complete directory listing has a 60-second request budget.
The binary stream sends 8 KiB fragments serially. At 32 ms round-trip latency,
the 2,048 progress requests for a 16 MiB read would take over 65 seconds, so
large reads can time out. Write requests can still exceed a route's request-size
limit.

### <a id="workspace-skill-installation"></a> Workspace技能安装

配对工作区使用本机 Skill 安装程序进行源发布、源记录以及 ClawHub 更新和删除。网关保留安装策略并更改挂钩；该节点保留已安装的文件和来源。本地工作区保留其现有的安装路径。

允许 `workspace.skills` 和 `file.create`、对工作区的读取访问权限以及对这些路径的写入访问权限（将 `/workspace` 替换为配置的根目录）：

- `/workspace/skills` 和 `/workspace/skills/**`，包括本机替换分期。
- `/workspace/.clawhub/lock.json` and `/workspace/.clawdhub/lock.json` for installation tracking and its compatibility checks.
- `/workspace/.openclaw/skill-installs/**` 用于临时源上传。

适配器在上传有界源存档之前打开已承认的节点操作。节点提取私有副本并等待网关的安装策略决策，然后再发布它。当该操作结束时，它会退出暂存。源传输保留文件插件的存档和提取限制；链接和特殊文件被拒绝。断开连接的节点显式失败。

ClawHub 更新和删除保留本机版本和本地修改检查。通过现有工作区目录发现已安装的技能；这不会将远程技能添加到通道命令菜单中。

### <a id="binary-transfers-for-services"></a> 服务的二进制传输

插件服务可以使用现有的节点通道来传输文件字节：

- 当两个主机都支持时，`file.fetch` 接受二进制传输，并受调用者的字节限制和节点策略限制。现有的一元调用保持其当前的行为。
- `file.create` 通过该通道接收字节并发布完整文件，而不替换现有文件。它在发布之前检查承认的大小和 SHA-256 摘要。

这两个命令都保留节点配对、文件路径授权和批准检查。这些传输命令不会自动暂存任务附件；工作区适配器提供这种集成。

### <a id="transferred-files"></a> 传输的文件

每次成功的文件获取都会将字节保存在网关的文件传输媒体存储中，并返回 `localPath` 和 `mediaId`，包括内联文本和图像。获取的文件在保存的副本和转发的附件中保留经过清理的文件名主干。检测到的媒体类型选择扩展名：分类为纯文本的 `train.py` 变为 `train.txt`。保存的副本包含一个独特的后缀，以保持重复的提取不同。

当节点写入可用时，将 `mediaId` 作为 `sourceMediaId` 传递以重用保存的字节。 `sourceMediaId` 不接受本地路径或来自其他媒体存储的 ID。对于内联字节，请改用 `contentBase64`。

Directory tools return at most 8192 UTF-8 bytes of model-visible text, including
the external-content wrapper. `dir_list` shows complete names, directory flags,
and sizes. To continue a text-limited listing, pass the **text's** `nextPageToken`
as `pageToken` with the same node and path; it resumes immediately after the last
displayed entry. The default request is 200 entries, with a ceiling of 5000.
On a node with `boundedReplies` enabled, the limit is 120 entries per page.
Full returned metadata and the original page token remain in structured details.

`dir_fetch` 保存整个树并显示其本地 `rootDir`、总计 `fileCount` 以及完整 `relPath` 和大小记录的有界前缀。将`rootDir`与列出的`relPath`结合起来进行本地后续操作。省略的文件仍保存在该根目录下，并且可以使用可用的本地文件或目录功能进行检查；抓取没有分页。完整的清单和附件元数据保留在结构化细节中。如果路径超出文本预算或将通过安全清理重写，则文本会报告遗漏而不是显示部分或更改的路径。无法显示其第一个条目的列表明确报告分页无法前进。

如果无法读取已保存文件的元数据，`dir_fetch` 会失败，而不是报告传输成功但清单不完整。

目录获取策略检查源树后代，然后检查由用于提取的相同有界解析器和策略规划器承认的存档成员身份。它不使用人类可读的 `tar` 列表：承认的 Unicode 和换行符名称保留其确切的拼写，并且生产者添加的 AppleDouble 文件会被检查而不是隐藏。即使存档省略了目录头，也会检查父路径。 5000 个后代上限包括那些隐式目录，仅对共享父目录进行一次计数。被拒绝的路径会拒绝整个传输。已解决的源 path/device/inode 绑定、字节计数和 SHA-256 验证、link/traversal/collision 检查和提取限制仍然适用。格式错误的存档标头和目标平台文件名限制仍然会被拒绝；文件名不会被截断或修复以进行归档。
