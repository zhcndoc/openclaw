---
summary: "控制何时应用沙箱以及创建多少个环境的三个设置"
title: "模式、范围和后端"
read_when: "您正在决定哪些会话在沙盒中运行以及它们如何共享环境。"
---

模式、范围和后端设置、创建者角色要求如何覆盖代理模式以及运行时身份包含的内容。

## <a id="modes%2C-scope%2C-and-backend"></a><a id="modes-scope-and-backend"></a> 模式、作用范围和后端

三个独立设置控制沙箱行为：

| 设置 | 键                               | 值                                            | 默认值  |
| ------- | --------------------------------- | ------------------------------------------------- | -------- |
| 模式    | `agents.defaults.sandbox.mode`    | `off`, `non-main`, `all`                          | `off`    |
| 范围   | `agents.defaults.sandbox.scope`   | `agent`, `session`, `shared`                      | `agent`  |
| 后端 | `agents.defaults.sandbox.backend` | `docker`, `podman`, `ssh`, `openshell`, `crabbox` | `docker` |

**模式** 控制何时应用沙箱：

- `off`：无代理范围沙箱；其创建者角色需要沙箱的会话仍以沙箱方式运行。
- `non-main`：对除代理主会话之外的每个会话进行沙箱处理。主会话密钥始终为 `agent:<agentId>:main`（或 `global`，当 `session.scope` 为 `"global"` 时）；它是不可配置的。 Group/channel 会话使用自己的密钥，因此它们始终被视为非主会话并被沙箱化。
- `all`：每个会话都在沙箱中运行。

设置指定操作员角色`sandbox`政策`"required"`无论代理模式如何，都对该角色新创建的会话进行沙箱处理。创建者要求对于会话来说是不可变的；不可用的后端阻止执行，并提升执行或Gateway/node主机覆盖无法绕过它。默认`"inherit"`保留现有的代理模式行为。看[命名操作员角色](/gateway/operator-scopes#named-operator-roles)。

### <a id="per-chat-sandbox-opt-out"></a> Per-chat 沙箱选择退出

管理员可以从配置的沙箱中选择一个空闲聊天，而无需更改代理或全局配置。`sessions.patch`接受`sandboxMode: "off"`； `sandboxMode: null`清除该选择并恢复配置的策略。两种突变都需要`operator.admin`以及对目标会话的现有访问权限。创建者角色要求（`sandbox: "required"`） 是不可变的并且始终优先：即使是管理员也无法选择退出该会话。

对于比赛安全更新，包括`expectedSessionId`， `expectedLifecycleRevision`， 和`expectedSandboxMode` （`null`表示不覆盖）。过时的期望会拒绝突变，而不是更改替换的聊天或覆盖另一个选择。`sessions.patchMany`支持相同的沙箱突变以及对每个目标的期望。在更改沙箱模式之前停止任何活动的运行；网关在提交之前会再次检查，并且不会在运行回合下更改遏制。

在重新启动和重置后，该选择仍然存在于该聊天中。新分叉的聊天不会继承选择退出；在同一个聊天中恢复检查点会保留它。清除覆盖不会删除沙箱容器或更改其他聊天。不支持此首选项的旧版本将遵循其配置的沙箱策略。

Native runtime selection and sending can offer **Continue for this session** when an
administrator explicitly chooses the native agent's own permissions. This
combines the optional sandbox opt-out with Full access and consent bound to that
chat and runtime. Optional native tool and workspace restrictions are then
delegated to the native agent; OpenClaw-hosted tools keep their existing policy.
If setup already remembered consent for that runtime on the chat's owning agent,
the administrator can recover without another prompt. Otherwise, both ordinary
agent chats and global chats require explicit confirmation.
After a refused send, confirmation saves the permissions and retries that message
once. Selection-only confirmation does not send the draft. Neither changes global
settings. Native consent is cleared on reset or runtime change and is never
inherited by a fork. Required sandboxing, required workspace boundaries, and remote
execution placement remain independently enforced. See
[native runtime permissions](/tools/acp-agents-setup#permissions-for-native-chat-runtimes).

### <a id="scope-and-backend"></a> 范围和后端

**Scope** 控制创建多少个 containers/environments：

- `agent`：每个代理一个容器。
- `session`：每个会话一个容器。
- `shared`：所有被沙箱化的会话共享一个容器（在此作用范围下，按代理的 `docker`/`ssh`/`browser` 覆盖项会被忽略）。

For ordinary `session` scope, `/new` and `/reset` reset conversation context
under the same session key; they do not remove the existing container or its
sandbox workspace. The next turn can reuse both. To replace the container, use
`openclaw sandbox recreate --session "<scope key>"` with the key from
`openclaw sandbox list`; host-backed workspace files remain. Managed project
sessions instead retire their runtimes on reset (see
[Workspace access](/gateway/sandboxing/workspace-access#managed-project-workspaces)).

具有经过验证的网关配置文件创建者所需的沙箱使用该配置文件作为其隔离边界。无论配置的范围如何，同一代理上的不同来宾都会收到单独的环境和工作区。由同一配置文件创建的会话重用其现有环境和工作区，包括当配置的范围为 `session` 时；这种重用不会重新设置这些路径的密钥。相反，频道、未知和其他非配置文件创建者会在每个解析的会话中收到一个单独的所需沙箱。匹配的原始 ID 无法重用配置文件的资源。所需的沙箱和只读工作空间上限仍然有效；后端故障永远不会退回到主机执行。没有角色所需的沙箱的会话将保留配置的范围行为。

当原始来宾访问被撤销时，注册的后台命令将保留该访问依赖性，并且即使在其前台轮流完成后也会被取消。关闭浏览器或停止一圈不会撤销此保留的访问权限。

OpenClaw 还会在原始访问权限下创建 Docker 或 Podman 容器时停止并验证该容器，并且每次使用都保留相同的原始邀请和配置文件。多个连接和会话可以共享该私有容器。撤销一个设备或来源会保留它，而另一个来源仍保持授权；撤销邀请就结束了所有的事情。这会保留已保存的工作区文件和容器的可写层；停止会丢失临时文件系统和进程状态。普通授权使用可以重启保留的容器；停止它并不会删除其邀请和个人资料历史记录。

不同的邀请、员工访问或非保密使用使该容器不符合此次关闭的资格。显式共享容器、网关启动时已存在的容器、沙箱浏览器和其他后端也保持运行。他们现有的取消所有者针对的是受影响的工作。当访问被撤销时，不能保证这些共享或非机密环境中的任意分离进程会停止。

[creator 命名空间迁移](/reference/database-schemas#creator-namespace-migration) 不会删除或采用旧的不明确工作区或容器。升级后，此类会话将使用单独的资源启动。在正常沙箱保留或手动清理之前保留任何所需的旧数据，然后以操作员身份显式恢复所选文件；不要自动将整个不明确的环境复制到受信任的配置文件工作区中。

非共享运行时身份还包括解析后的代理工作区路径。这可以防止共用主机且重复使用相同代理或会话键的工作区共享 Docker、浏览器、SSH、OpenShell 或插件提供的沙箱状态。`shared` 作用范围则有意与工作区无关。

从旧版本升级后的首次使用，会在包含工作区信息的身份下创建非共享运行时和沙箱工作区。现有的非共享运行时不会被接管；这是一次有意的重置。它们可以通过配置的清理设置自然过期，也可以使用 `openclaw sandbox recreate` 移除；下次使用时会为当前身份配置运行时。

**Backend** 控制哪个运行时执行沙盒工具。 Docker 和 Podman 共享 `agents.defaults.sandbox.docker`； SSH-特定配置位于`agents.defaults.sandbox.ssh`下； OpenShell-特定配置位于`plugins.entries.openshell.config`下； Crabbox 租赁设置位于 `plugins.entries.crabbox.config.sandbox` 下（请参阅 [Crabbox 后端](/gateway/sandboxing/crabbox-backend)）。

|                     | Docker 或 Podman 后端                  | SSH                                | OpenShell                                           |
| ------------------- | ----------------------------------------- | ---------------------------------- | --------------------------------------------------- |
| **运行地点**   | 本地Docker或Podman容器          | 任何 SSH- 可访问的主机            | OpenShell 托管沙箱                           |
| **设置**           | Docker and/or Podman                      | SSH 密钥+目标主机              | OpenShell 插件已启用                            |
| **工作区模型** | 绑定挂载或复制                        | 远程真相来源（种子一次） | `mirror` 或 `remote`                                |
| **网络控制** | `docker.network`（默认：无）          | 取决于远程主机             | 取决于 OpenShell                                |
| **浏览器沙箱** | 仅 Docker 引擎                        | 不支持                      | 尚不支持                                   |
| **绑定安装座**     | `docker.binds`                            | N/A                                | N/A                                                 |
| **最适合**        | 本地开发和容器隔离 | 将任务转移到远程机器     | 具有可选双向同步功能的托管远程沙箱 |
