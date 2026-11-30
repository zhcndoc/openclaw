---
summary: "Share selected OpenClaw sessions through paired nodes or outbound Gateway reads"
read_when:
  - "与团队网关共享个人 OpenClaw 会话"
  - "配对仅公开会话列表和记录的节点"
  - "为来自另一个网关的会话配置归因"
title: "会话共享插件"
---

The bundled `session-share` plugin lets teammates read selected sessions from another OpenClaw Gateway in the Control UI. The source operator chooses session groups to publish and can narrow them by person. A node host on the source machine reads those sessions and connects to the receiver Gateway as a paired device.

默认情况下禁用会话共享。它发布只读 **OpenClaw 会话** 目录，而不是在源计算机上运行代理的第二种方式。有关没有配对节点的外部编码会话的清理快照，请参阅 [Beam](/plugins/beam)。

## <a id="before-you-begin"></a> 开始之前

两台机器都需要带有会话共享插件的 OpenClaw。以相同的 OS 用户身份运行源节点主机，并使用与源网关相同的 `OPENCLAW_STATE_DIR` 和配置。当源使用自定义配置位置时，也设置 `OPENCLAW_CONFIG_PATH`。节点读取配置的 `session.store`，包括自定义路径和每个代理模板。接收者需要一个可访问的、经过身份验证的网关端点和批准设备配对的权限。

对于仅限会话的连接，请使用下面的白名单命令。如果没有白名单，普通节点主机可以通告其他功能。

## <a id="choose-sessions-on-the-source"></a> 在源上选择会话

在源上启用插件并选择要发布的确切会话组名称：

```json5
{
  plugins: {
    entries: {
      "session-share": {
        enabled: true,
        config: {
          share: { groups: ["Team"] },
        },
      },
    },
  },
}
```

In the source Control UI, move the sessions you want to share into the **Team** group. Group names match the session category exactly. To narrow those groups to sessions owned by or including a person as a participant, add the person's **full source-local profile ID**:

```json5
{
  plugins: {
    entries: {
      "session-share": {
        enabled: true,
        config: { share: { groups: ["Team"], involvingProfileId: "<source-profile-id>" } },
      },
    },
  },
}
```

`share.involvingProfileId` matches the canonical human owner (including a trusted creator only when no owner is assigned) or a profile participant. A recorded mention alone never qualifies. This publication filter is distinct from Activity filters. Merged profile IDs resolve to the same person; personal hide/show choices do not change this selection. Names, email addresses, GitHub logins, shortened Activity URL IDs, remote attribution IDs, and unqualified channel sender IDs do not select a person. Unknown profile IDs publish nothing. There is no `involvingMe`: a source node has no authenticated viewer to bind it to.

A valid, nonempty `share.groups` selection is always required. The optional person selector combines with groups using **AND**: the session must be in one of the exact `groups` **and** match the selected owner or participant. Group names within `groups` combine with **OR**. Missing, empty, or malformed groups publish nothing, including with a person selector. For node sharing, removing `involvingProfileId` while retaining groups intentionally returns to group-only publication; an empty or malformed person value publishes nothing.

Subagents, incognito sessions, drafts, and adopted rows from other session catalogs are never published, even when they belong to a selected group. This also excludes named or resumed sessions with recorded spawn lineage; a user-created fork remains eligible.

With the default hybrid reload mode, the source Gateway applies plugin configuration automatically. Start or restart the source node host after changing plugin configuration. Changing filters or removing a session's matching group or person involvement revokes new and in-flight transcript reads; a receiver that already read text may retain that text.

## Filter shared sessions by person

The sidebar's **Owned by me** and **Involving me** filters can query a supporting
source before pagination. Ownership uses the canonical human owner, with a
trusted creator as fallback only when no owner is assigned. Involvement also
includes canonical participants and recorded mentions, but not personal Activity
hide/show overrides. The request filter intersects the source's groups and any
configured `share.involvingProfileId`; it never grants access to other sessions.

The receiver resolves the selected local profile through its verified numeric
GitHub account ID. The source must link that account to exactly one canonical
profile. Missing or ambiguous links retain the authorized legacy rows with visible
partial-filter guidance and existing client-side matching. Local catalogs keep their
existing client-side filters. Reads and imports retain the source-applied filter
of the selected host; a fallback host does not claim source filtering.

Node sources must advertise and the receiver must approve both optional commands:

- `openclaw.sessions.catalog.list.v1`
- `openclaw.sessions.catalog.read.v1`

The original `openclaw.sessions.list.v1` and `openclaw.sessions.read.v1` commands
remain unchanged. Filtered node snapshots are query-scoped and use the same
bounded refresh permit pool as ordinary node discovery. Pages and lookups reuse
that snapshot; pending discovery reports a retryable loading state. Outbound Gateway sources must advertise both
`session-share.catalog.list` and `session-share.catalog.read` in their
connection capabilities. Those filtered methods require the same publication-read
host switch, approved device, groups and configured `share.involvingProfileId` as
ordinary Gateway publication. A request target is a selector, not an authentication
claim, and can only narrow that source-owned selection.

Older or unapproved sources retain authorized rows with partial-filter guidance.
Only an unavailable identity link or an unapproved optional command permits a
legacy-list fallback; timeouts, cursor mismatches and other access errors do not.
Update and approve the source for complete relationship filtering, or choose
**All owners** for ordinary browsing.

## Outbound Gateway pull

A receiver can initiate an outbound WSS connection to a source Gateway instead
of accepting an inbound source node. No listener or tunnel is added on the
receiver. On the source, explicitly set
`gateway.sessionControl.publicationReadEnabled: true` and the plugin option
`share.gateway: true`, select `share.groups`,
and set `share.involvingProfileId` for all Gateway publication reads. Add the exact approved reader device IDs to
`share.gatewayDeviceIds`. Missing or empty device grants publish nothing over
Gateway RPC. The device reads sessions matching both the groups and canonical
person; it does not become that person. Requests cannot widen these source filters.
Merged profile IDs remain supported; unknown or removed people publish nothing.

The host switch is off unless it is exactly `true`. Plugin installation,
authentication and stored grants do not turn it on. Each connection and read
request checks it at admission. Disabling denies new reads without revoking an
already admitted request, which may finish. Existing connections can read again
after re-enabling. Source permissions and device grants remain independently
enforced. Ordinary clients and node-based sharing are unchanged. An explicitly enabled reader connection
may remain inert when no source plugin methods are available.

On the receiver, configure a source under `gateways`:

```json5
{
  plugins: {
    entries: {
      "session-share": {
        enabled: true,
        config: {
          gateways: {
            team: {
              url: "wss://team.example.com",
              label: "Team",
              deviceIdentityKey: "session-share:team",
              deviceToken: { source: "env", provider: "default", id: "TEAM_DEVICE_TOKEN" },
              cloudflareAccess: {
                clientId: { source: "env", provider: "default", id: "TEAM_ACCESS_ID" },
                clientSecret: { source: "env", provider: "default", id: "TEAM_ACCESS_SECRET" },
              },
            },
          },
        },
      },
    },
  },
}
```

Credentials must use SecretRefs and remain on the receiver Gateway. The client
requests exactly `operator.session-share.read` and does not modify shared device-auth
storage. Preprovision a dedicated named, non-primary device identity and approve
its exact singleton publication-read token through the source's existing device
pairing owner. Broad operator tokens are rejected even when the client requests
only the publication scope. Do not reuse a human operator's device identity:
the device store keeps one token per role.

`deviceIdentityKey` selects that existing identity from the receiver's credential
store. Missing identities fail closed; this feature creates no identities,
pairing requests, or credentials and never falls back to the primary identity or
cached operator token. A Cloudflare service token admits the WSS connection at
the edge; it does not authorize OpenClaw session access. Both layers must succeed.

Changing the source URL, identity selector, credential references or their provider
configuration retires that outbound connection until the service restarts.
Unrelated configuration reloads do not retire it. Source filter/device-grant and
token changes are checked before disclosure; an already delivered transcript
cannot be recalled.

Gateway sources appear alongside paired nodes in the existing read-only session
catalog. Each catalog poll requests a fresh filtered page from the source.
Reads recheck the same source group and canonical-profile boundary. Disconnects
and reconnects invalidate in-flight replies. An admitted read may finish after a
configuration change; the next request requires restarting the service. These
connections expose no steering or other mutation operation.

The console refreshes a selected read-only Gateway transcript every five seconds
while its pane is visible. Only one read runs at a time. Polling retains loaded
older history when the new page overlaps it; a reset or gap replaces that window.
Hiding the pane or losing its connection retires pending reads.

## <a id="enable-the-receiver-and-pair-the-source"></a> 启用接收器并配对源

在接收网关上：

```bash
openclaw plugins enable session-share
openclaw devices join-code
```

The enable command applies the running Gateway's plugin lifecycle without restarting it. Keep the join URL private. On the source machine, use that URL with the two legacy read-only commands (or all four commands when enabling the optional catalog features below):

```bash
openclaw connect <join-url> --service \
  --commands openclaw.sessions.list.v1,openclaw.sessions.read.v1
```

省略 `--service` 在前台运行。使用 `--service`，允许列表保存在源节点的持久计算机状态中，并在服务重新启动时保持有效。

批准接收器上的源设备：

```bash
openclaw devices list
openclaw devices approve <requestId>
openclaw nodes list
```

Check that the pairing request and connected node declare only `openclaw.sessions.list.v1` and `openclaw.sessions.read.v1`, with the `openclaw-sessions` capability. A node set up for [Open original](#open-original-on-a-paired-node) also declares both optional catalog commands. The catalog recognizes nodes
advertising both legacy commands; the optional pair enables links and relationship filters. See [Connect](/cli/connect) for join-code expiry and [Nodes](/nodes#restrict-the-node-command-surface) for the command allowlist.

## <a id="read-shared-sessions"></a> 读取共享会话

打开接收器Control UI。共享行显示在 **OpenClaw 会话** 中源节点的标题下。选择一行将打开其记录，仅供查看。仅共享用户和助理的对话文本。省略思考、工具调用、工具结果。接收方无法继续、存档或打开该会话的终端。

出版物与接收者允许的查看者共享，而不仅仅是指定的所有者。观众需要`operator.read`；在角色限制网关上，其配置文件的角色还必须允许查看其他人的会话（`sessions.others: "view"`、`"suggest"` 或 `"write"`）。仅所有者和未配置的受限查看者无法查看已发布的行。请参见 [ 操作员范围](/gateway/operator-scopes)。

目录通过轮询刷新，而不是实时转录流。源节点必须保持连接才能进行列表和读取。长的文字记录是分页的；必要时会剪裁各个文本字段，并且不会进行秘密屏蔽。

Catalog listings, searches, and pagination refresh one complete snapshot per requested paired node before publishing rows. Concurrent requests share an in-flight refresh. The receiver retains at most 32 node snapshots and runs at most four refreshes concurrently. Discovery alone does not invoke nodes. At capacity, a new host returns a loading result immediately. A later catalog request can admit it after work settles and an idle, less recently requested snapshot can be replaced. Background refreshes run every 30 seconds, with one refresh at a time per node and a five-minute budget for all source pages (at most 30 seconds per invocation). A snapshot is limited to 10,000 sessions and 16 MiB of serialized pages. Exceeding either limit fails the refresh explicitly without publishing a partial catalog; reduce the shared groups on the source node. Failed background refreshes back off from 30 seconds to at most five minutes. An explicit catalog request starts a fresh read; transcript reads always recheck sharing on the source.

Progressive callers receive a loading host immediately, followed by the completed snapshot through the catalog's normal host update. Other callers wait for the refresh. Previous rows are withdrawn while refreshing and after failure. **Show more** rechecks the entire expanded window; a failed refresh offers **Retry** without expanding it further. Configuration changes, observed node disconnections or reconnections, and service retirement invalidate snapshots and pending publications. The receiver checks node connections during catalog requests, background discovery, and before publishing a refresh. There is no remote share-change subscription: source changes reach the receiver on its next refresh. Updating the receiver requires no configuration or stored-state migration.

源在后台工作程序中读取其会话元数据清单，并跨页面重用它并刷新，而数据库修订版不变。从源网关写入、数据库替换和配置更改都会使该清单无效。每个页面仍然准备当前的创建者身份，并在发布之前重新检查其选定的会话是否保持共享。

列表保留冷记录档案不变，并使用任何存储的标题元数据。要读取冷历史记录，请首先在源网关上打开会话，以便其正常历史记录所有者恢复存档。每个源页面还将原始转录本读数限制为 8 MiB；单个较大的条目会返回显式错误，而不是默默地跳过。检查源网关上的该条目。

## <a id="attribute-the-source-node"></a> 属性源节点

接收方身份设置是可选的，并由 `openclaw nodes list` 显示的节点 ID 指定密钥：

```json5
{
  plugins: {
    entries: {
      "session-share": {
        enabled: true,
        config: {
          nodes: {
            "<nodeId>": {
              owner: "github:octocat",
              linkGitHubIdentities: true,
            },
          },
        },
      },
    },
  },
}
```

`owner` 接受 `github:<login>` 或 `profile:<profileId>`。 GitHub 登录不区分大小写地解析为具有经过验证的 GitHub 身份的本地配置文件。当行没有可移植的人类创建者时，绑定所有者提供默认归属；它不会覆盖可移植的人类身份或授予基于所有权的访问权限。

`linkGitHubIdentities` 默认为 `false`。启用后，具有经过验证的数字 GitHub 帐户 ID 的远程创建者和消息发送者将显示为具有相同经过验证的帐户 ID 的接收者的本地配置文件。仅登录文本不足以链接远程发件人。无法匹配的身份与其显示标签保持遥远。

如果没有特定于节点的设置，归因仍然是远程的。源本地配置文件 ID 被命名为远程身份，永远不会直接解释为接收器上的配置文件。源和接收器设置可以共存于一个插件配置中。

## Open original on a paired node

The shared-session menu can open an eligible session in a separate tab on the source Control UI. The shared view on the receiver stays read-only. The source asks for its own sign-in and applies its own permissions. Only paired node sources support this action; outbound Gateway sources do not provide original links.

Nothing is enabled by default, and both machines need a release that includes this action. Follow the steps in order: the Gateway withholds a command that is not allowed at the moment the node connects.

1. On the receiver, add both catalog commands to the existing `gateway.nodes.commands.allow` array. Preserve any commands already present. A matching `gateway.nodes.commands.deny` entry overrides it.

   ```json5
   {
     gateway: {
       nodes: {
         commands: {
           allow: ["openclaw.sessions.catalog.list.v1", "openclaw.sessions.catalog.read.v1"],
         },
       },
     },
   }
   ```

2. On the receiver, set the source Control UI address for that node:

   ```json5
   {
     plugins: {
       entries: {
         "session-share": {
           config: {
             nodes: {
               "<nodeId>": {
                 controlUiOrigin: "https://team.example.com",
                 controlUiBasePath: "/openclaw",
               },
             },
           },
         },
       },
     },
   }
   ```

   `controlUiOrigin` is an HTTP(S) origin with no credentials, path, query, or fragment. Set `controlUiBasePath` only when the source serves its Control UI under a path prefix. Choose the address yourself. Never copy it from a node IP address or from anything the source sends.

3. On the source, replace the saved command allowlist with all four IDs. `--commands` replaces the saved list, so repeat the two read commands:

   ```bash
   openclaw node install --force \
     --commands openclaw.sessions.list.v1,openclaw.sessions.read.v1,openclaw.sessions.catalog.list.v1,openclaw.sessions.catalog.read.v1
   ```

   For a foreground node, pass the same list to `openclaw node run`.

4. On the receiver, approve the widened command surface and confirm that the node now has four commands:

   ```bash
   openclaw nodes pending
   openclaw nodes approve <requestId>
   openclaw nodes describe --node <nodeId>
   ```

The source returns only a source-relative path, and only for a session that its current routing still resolves to the stored session. The receiver joins that path to the origin you configured. Links follow the source's current routing; they are not permanent session addresses.

The receiver uses the catalog pair for every list/read when the node advertises both commands, and the legacy pair otherwise. It requests original paths only when the pair and `controlUiOrigin` are configured. If the pair was not allowed on the receiver when the node connected, the Gateway withholds it, so the receiver uses the legacy pair: shared sessions stay readable, relationship filters fall back to client-side matching with guidance, and **Open original** stays disabled. Allow the pair, then restart the source node and approve the request in `openclaw nodes pending`.

### Relationship filtering

The same optional catalog pair serves **Owned by me**, **Involving me**, and
**Open original**. Complete the numbered receiver/source setup above; no additional
command variants are needed. List accepts `profileRelation` and
`includeOriginalPath` (default `false`); read accepts `profileRelation`.
The relationship is `owned` or `involving`, with a numeric `github-account` target.
Gateway sources advertise `session-share.catalog.list` and
`session-share.catalog.read` in `features.methods`; legacy `session-share.list`
and `session-share.read` remain unchanged. Gateway catalog list does not accept
`includeOriginalPath`, and Gateway sources cannot supply original links.

When a source is older or an identity cannot be linked, the receiver keeps
authorized rows and client-side matching with
visible partial-results guidance. This is not a complete source-side involvement
query. Slow refreshes remain pending and can be retried; failures do not imply
an empty source. Each host records whether it actually applied the relation.

## <a id="security-boundary"></a> 安全边界

来源选择发布内容；接收者信任配对设备的身份声明附加到该出版物。归属是显示元数据并且从不授予访问权限。

With the two-command allowlist, the node exposes no shell execution, filesystem browsing, terminal uploads, plugin tools, MCP servers, skills, worker hosting, or computer use. Both commands are read-only, and every transcript read rechecks whether the session is still shared. The optional catalog pair is also read-only. With `includeOriginalPath: true`, the list adds a source-relative Control UI path to listed rows and no other session content. The receiver does not need access to the source Gateway's HTTP endpoint or authentication credentials.

An approved reader can supply any numeric GitHub account ID. The source does not
authenticate that target: results can disclose whether the account resolves and
its owner, participant, or mention membership within sessions already published
to that reader. Direct source profile-ID targets are not accepted. A relationship
only narrows the publication; it grants no access.

Sharing a session exposes its user and assistant conversation text and catalog metadata, which may include workspace paths or branch names. Included text is not secret-masked. Review credentials and other sensitive content before publishing. Choose publication filters deliberately and treat received transcripts as untrusted text.

## <a id="troubleshooting"></a> 故障排查

要撤消仅会话设置，请在前台使用 `openclaw node run --all-commands` 或在服务中使用 `openclaw node install --force --all-commands`；这会忘记保存的允许列表并恢复完整的默认节点表面。

**源节点失败，没有允许的命令**

Enable `session-share` on the source, set a non-empty `share.groups` and optionally an exact `share.involvingProfileId`, restart the node host, and check the exact command IDs. Unknown or unavailable commands are not advertised.

**节点连接但没有出现OpenClaw会话主机**

在接收器上启用插件并确认其已应用。在 `openclaw nodes list` 中，源必须声明两个会话命令并获得批准。

If node discovery fails, the catalog reports the error instead of an empty listing. Check the receiver's node connection and retry the catalog; other session catalogs remain available.

**主机出现，但会话丢失**

Check its group and canonical person involvement on the source, the exact selector values, and whether it is a subagent, incognito, a draft, or adopted from another catalog. Subagent keys and recorded spawn lineage stay excluded even if the session was previously visible. Verify that the source node uses the same user and state directory as the source Gateway. On a role-restricted receiver, check the viewer's profile and permission to view others' sessions.

**A 记录读取在行可见后失败**

Refresh the catalog. The source may be offline, the session may have been deleted, or it may no longer match the publication filters. Reconnect the source node for an offline-host error; do not broaden its command allowlist.

**目录刷新有时需要 30 秒**

When receiver diagnostics and warning logs are enabled, `gateway/session-catalog` logs refreshes that take at least one second, at most once per minute. Progressive callers see a loading host while these refreshes run. A `TIMEOUT` with `nodeCommandDispatched: false` occurred before dispatch; `true` means the receiver dispatched the command, so inspect the source node and its connection. It does not prove that the source handler started. An absent field leaves dispatch unknown. These records include bounded node error codes and durations, without node identifiers, request parameters, or error messages.

**Open original is disabled**

Check each step in [Open original on a paired node](#open-original-on-a-paired-node). `openclaw nodes describe --node <nodeId>` on the receiver must list `openclaw.sessions.catalog.list.v1`, and the node needs a valid `controlUiOrigin`. If you allowed the command after the source connected, run `openclaw node restart` on the source, then approve the request shown by `openclaw nodes pending`. A session whose stored address no longer matches the source's current routing has no link.

**名称未链接到本地​​配置文件**

检查配置的节点ID和`linkGitHubIdentities`。两个配置文件都需要相同的经过验证的数字 GitHub 帐户 ID；匹配的名称或未经验证的登录不会将它们链接起来。

## <a id="related"></a> 相关内容

- [连接节点](/cli/connect)
- [节点命令白名单](/nodes#restrict-the-node-command-surface)
- [Multiplayer](/start/multiplayer)
- [Beam](/plugins/beam)
- [用户模型](/concepts/user-model)
