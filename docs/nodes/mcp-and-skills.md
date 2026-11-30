---
summary: "从配对节点发布 MCP 服务器、技能和本地模型推理"
read_when:
  - "在节点而不是网关上运行 MCP 服务器"
  - "从节点机器发布技能"
  - "从节点公开本地 Ollama 模型"
title: "Node-托管 MCP 服务器和技能"
sidebarTitle: "MCP和技能"
---

## <a id="node-hosted-mcp-servers"></a> Node-托管 MCP 服务器

请在节点机器上的 `openclaw.json` 中配置 MCP 服务器，而不是在 Gateway 上配置：

```json5
{
  nodeHost: {
    mcp: {
      servers: {
        localDocs: {
          command: "npx",
          args: ["-y", "@modelcontextprotocol/server-filesystem", "/srv/docs"],
          toolFilter: {
            include: ["read_*", "search"],
          },
        },
        internalApi: {
          url: "https://mcp.internal.example/mcp",
          transport: "streamable-http",
          headers: {
            Authorization: "Bearer ${INTERNAL_MCP_TOKEN}",
          },
        },
      },
    },
  },
}
```

The headless node host runs the MCP client. It starts command-based servers
or connects to remote servers such as `internalApi` above, then lists their
tools and publishes the descriptors to the Gateway. Those descriptors let the
Gateway decide which tools a turn can use without a matching server entry or
JS plugin on the Gateway. When the model worker runs
on the same node as the MCP client, it can call an admitted tool through the
node host even if the server is remote. The Gateway routes calls through
`mcp.tools.call.v1` for other placements, older workers, and tools that require
Gateway-side call policy or hooks.
An MCP node-invoke policy may explicitly admit individual tools to same-node
execution; tools it does not admit continue through the Gateway.

For a remote server protected by OAuth, supply an externally obtained bearer
token through the `Authorization` header, as in `internalApi`. The node host
skips server entries that request an OpenClaw-managed OAuth flow by setting
`auth: "oauth"` or an `oauth` block.

A node-hosted tool can ask the user a question during a call. Enable
`mcp.apps.enabled` on the node and Gateway and restart both. The Gateway shows
the form or URL prompt in the session that called the tool. The node returns
the answer to the MCP server and continues the original call. During a same-node
call only the question and answer go through the Gateway. The node rejects
a prompt if overlapping calls make its requester ambiguous. See [MCP Apps](/cli/mcp/apps)
for the Gateway listener and reverse proxy settings.

当前的节点主机在初始配对期间会声明内置的 `mcp.tools.call.v1` 命令家族， 即使没有配置任何 MCP 服务器也是如此。使用较旧 OpenClaw 版本配对的节点在节点主机更新后，可能会请求一次性的命令面升级。之后添加、移除或过滤服务器都不需要重新配对，因为已批准的命令家族没有变化。要应用节点 MCP 配置更改， 请重启 `openclaw node run` 或 `openclaw node restart`；节点主机不会监视此配置。

The node publishes model-visible tools. A server can reserve a tool for its app
by setting `_meta.ui.visibility` to `["app"]`. Server `toolFilter` entries use
the same [raw names, probe aliases, and wildcard rules](/cli/mcp/registry) as
Gateway-hosted servers.

服务器通告的工具列表更改实时应用并替换已发布的节点目录。如果 MCP 传输关闭或 SSE 或有状态 Streamable HTTP 会话过期，则节点将撤回该服务器的过时工具并以有界退避重新连接。检测到会话过期的失败调用不会重放；稍后的调用可以在重新发布其工具后使用替换连接。

If a node warns that an MCP server's cleanup could not be confirmed, check that
server process on the node. Other servers continue shutting down or reconnecting;
the warning does not confirm that the affected server has stopped.

Gateway 运营者可以通过 `gateway.nodes.pluginTools.enabled: false` 忽略所有由已配对节点发布、对代理可见的工具，包括节点托管的 MCP 工具。像 `gateway.nodes.commands.deny: ["mcp.tools.call.v1"]` 这样的精确命令拒绝也会阻止执行。

## <a id="node-hosted-skills"></a> Node-托管技能

将技能安装在节点机器当前激活的 OpenClaw 技能目录下，默认是 `~/.openclaw/skills`。`OPENCLAW_HOME`、`OPENCLAW_STATE_DIR` 和 `OPENCLAW_CONFIG_PATH` 会移动该活动配置文件。对于技能而言，`OPENCLAW_STATE_DIR` 具有优先级；否则，`skills/` 位于 `openclaw config file` 打印出的路径旁边。无头节点主机在连接后会发布有效的 `SKILL.md` 文件，而 Gateway 仅在该节点保持连接期间将它们添加到代理技能快照中。每个技能目录名称必须与 `name` frontmatter 字段匹配，这样抽象节点定位器就能映射到一个条目，而无需再添加另一个协议字段。

初始的节点角色配对会批准技能发布。添加、移除或更改技能不需要再次配对或修改 Gateway 配置。 更改节点技能文件后，请重启 `openclaw node run` 或 `openclaw node restart`；节点主机不会监视技能目录。

Node-托管技能条目标识其节点并携带其执行位置。技能文件、引用的相对路径和二进制文件保留在该节点上。代理使用普通的 `read` 工具读取通告的 `node://.../SKILL.md` 位置。 `file_fetch` 接受运营商批准的绝对节点路径，而不是节点技能定位器；没有正常读取工具的运行时可以通过 `exec host=node node=<node-id>` 运行 `cat SKILL.md`，并将公布的 `node://.../skills/<name>` 目录作为 `workdir`。引用的文件和二进制文件使用相同的 exec 目标和工作目录。节点主机根据其活动的 OpenClaw 状态目录解析该定位器，因此相对路径在节点而不是网关计算机上解析。发布节点必须已批准`system.run`，并且代理的执行策略必须允许`host=node`；否则该技能将不会出现在该代理的快照中。

Native Claude CLI turns receive selected node-hosted instructions through the
session-scoped skills plugin, including the existing node execution guidance.
Referenced scripts and binaries stay on the publishing node.

在节点上设置`nodeHost.skills.enabled: false`以停止发布。网关操作员可以忽略每个与 `gateway.nodes.allowSkills: false` 配对的节点的技能。

## <a id="local-model-inference"></a> 局部模型推理

桌面或服务器 node 可以从运行在该 node 上的 Ollama 服务器暴露支持聊天的模型。代理使用 Ollama 插件的 `node_inference` 工具来发现已安装的模型，并远程运行一个有边界的提示；Gateway 无需直接访问 Ollama 网络。有关设置、模型过滤和直接验证命令，请参见 [Ollama 节点本地推理](/providers/ollama#node-local-inference)。
