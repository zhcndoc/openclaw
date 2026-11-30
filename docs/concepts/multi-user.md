---
summary: "当多人操作一个代理时，会话所有权、状态和人工提及如何工作"
read_when:
  - "你与其他操作员共享一个 OpenClaw 代理"
  - "您想要将会话交给其他人或代理，或者按所有者过滤会话"
  - "您想要提及某人或查找针对您的提及"
  - "你正在判断一个共享代理是否提供了足够的隔离"
title: "多用户模式"
---

多用户模式允许多个受信任的人操作同一个 OpenClaw 代理。它添加了会话所有权、参与者历史记录、现场状态和所有者过滤。然后，团队可以知道谁开始工作、谁现在负责以及谁参与了工作。

## <a id="trust-boundary"></a> 信任边界

任何能够操作某个代理的人都可以让它执行该代理能够执行的任何操作。会话所有权、侧边栏中的可见性以及在线状态指示器都是可用性功能，而不是安全边界。

如果人们不得访问彼此的会话、工具、凭据或文件，请为他们提供单独的代理或单独的 gateway/host 信任边界。不要依赖所有者头像或过滤器进行隔离。

具有 `operator.admin` 的经过身份验证的 Control UI 管理员可以 [ 以对话方式管理该网关上的任何自动化 ](/automation/cron-jobs#conversational-management)，包括从另一个通道或由另一个人创建的作业。该权限来自已承认的管理员轮次，无需将通道身份与网关配置文件进行匹配。它不会传输作业的创建者属性或计划执行策略。

## <a id="world-readable-session-links"></a> 世界可读的会话链接

对经过身份验证的人员的可见性和公共记录访问是分开的。在 **Shared**、**Read-only**、**Suggest** 和 **Draft** 之间更改会话控制登录人员。这些设置都不会创建公共链接。

The session creator or a Gateway admin can explicitly enable **Public access**.
Anyone with the normal thread URL can then read existing and future conversation
text, shared images, saved inline widgets, and tool-step summaries without signing
in, while tool-result text, reasoning, file downloads, hidden messages, and internal
metadata remain excluded. **Log in** returns to that same
thread with the person's existing permissions. Assigning a different owner does
not transfer publication authority. Disabling public access stops anonymous
reads; enabling it again makes the same normal URL readable. Previously revoked
token links remain invalid, and downloaded copies cannot be recalled. See
[Share a session publicly](/web/control-ui/sessions-and-sidebar#share-a-session-publicly)
for the user flow and [Public session transcripts](/web/urls#public-session-transcripts)
for the security and deployment contract.

## <a id="the-three-ownership-layers"></a> 三层所有权

每个会话最多可进行三层归因：

- **Creator**（不可变）：新会话在创建路径时记录一次写入`createdActor`，可以证明是谁造成的。人类创作者保留其来源：经过验证的网关配置文件、频道发送者或未知的历史归因。只有配置文件创建者才能接收隐式创建者访问权限，包括通过经过验证的配置文件合并。匹配的渠道、代理或系统 ID 无法识别该人的身份。即使所有者发生变化，共享和可见性权限仍保留在创建者身上。
- **Owner**（可分配）：当前负责会话的人员或代理，采用 GitHub 问题受让人的风格。它默认属于创建者，并且可以随时重新分配。分配记录了重新分配的人员和时间。侧边栏头像、所有者过滤器和人员排序都遵循当前所有者。
- **Participants**（历史记录）：经过身份验证的人员、通道发送者以及其接受的输入针对会话的请求代理。会话自己的代理和被动观看者永远不会被记录。每场新身份入场限制为 32 条记录。修复可以保留更大的现有历史。参与情况会在后台尽力记录，因此不会延迟回合。

返回会话行时，网关配置文件显示名称和头像将从当前配置文件解析。代理参与者根据配置的代理身份进行解析。参与者聚合不存储显示标签，因此重命名配置文件或代理会更新所有权 UI，而无需重写参与者历史记录。

Sessions an agent creates with [`sessions_create`](/concepts/session-tool#creating-an-independent-session)
use the same creator and owner attribution as a visible `sessions_spawn`, described
below. The opening message identifies the agent as its author. A new
agent-initiated execution records the agent invoker separately from the represented
person.

## <a id="assigning-an-owner"></a> 分配所有者

在 Control UI 中，会话上下文菜单（kebab 或右键单击侧边栏行，以及聊天标题上的相同菜单）提供：

- **分配给我**：您自己负责会话。
- **分配给…**：选择任何注册人员或配置的代理，包括离线人员和未拥有会话的人员。当您打开菜单时，选项会刷新，并且不依赖于会话过滤器或存档状态。

代理可以重新分配所有权[`sessions`工具](/concepts/session-tool#managing-session-settings-and-groups)，包括在工具政策允许的情况下非所有者代理轮流。这些轮流接收分配操作。经认可的操作员`operator.sessions.write`还可以要求代理重命名他们通过仅标签补丁创建的会话；其他会话设置，reset/delete，全球集团控制仍然受到限制。默认沙箱公开仅标签重命名和单独的`sessions_create`这些非所有者作家的工具。创建保留其角色的代理、工作空间和会话访问限制；它不授予对其他人会话的访问权限。明确的沙箱允许名单和拒绝仍然适用；明确允许`sessions`保留调用者权限允许的操作。运营商与`operator.write`只能存档或恢复他们创建的会话。他们可以停止他们创建或分配的会话，但须接受会话访问检查。使用`action: "assign_owner"`和`ownerType` （`"human"` or `"agent"`） 和`ownerId`。默认情况下，它的目标是当前会话，或者通过以下方式的另一个可见会话`sessionKey`。

存档和恢复需要创建者或网关管理员 （`operator.admin`），包括升级后的现有会话。非创建者的指定所有者将不再获得这些权限。如果创建者不可用，或者会话没有可用的配置文件创建者，管理员可以从会话菜单存档或恢复它。重新分配所有者不会更改归档权限。

两条路径均调用网关方法 `sessions.assignOwner` （`operator.write`）。分配需要已识别的呼叫者（经过身份验证的网关配置文件或受信任的代理身份），并通过会话可见性进行授权。代理所有者 ID 必须命名已配置的代理。分配后，头像工具提示从“创建者”切换为“拥有者”。

重新分配所有者会更改责任和显示。指定人员还会在稍后符合条件的轮次（包括其他参与者的轮次）中选择会话的 [ 个人说明](/concepts/user-model#personal-user-files-on-a-shared-gateway)。这是即时选择，而不是模仿：它不会替换请求者的身份或特权、转移共享权限（保留在创建者手中）或授予或删除访问权限。个人指示不是保密界限；不要在其中存储秘密。

创建者源遵循计划的作业和继承的创建策略。所需的沙箱是一种限制，而不是配置文件身份的证据。失去其创建者来源的历史自动化保留其归属和内容，但不会收到猜测的个人资料授权。管理员可以管理他们的共享或创建新的、明确归属的会话。分配所有者并不会修复创建者权限。升级前请参阅 [Creator 命名空间迁移](/reference/database-schemas#creator-namespace-migration)。

## <a id="per-person-model-accounts"></a> 每人模型账户

每个人都可以登录其网关配置文件的模型帐户。他们启动的新会话更喜欢该帐户而不是默认网关。可用的提供程序和登录方法来自网关的提供程序插件。选择帐户并不能保证每次都会向该帐户计费。

有两种登录方式：网关识别**您**，然后提供商授权**您的模型帐户**。 CLI 和 Web UI 在所选网关上使用相同的个人帐户存储。共享服务器不会将个人登录转换为共享凭据。 System/agent 凭证是一个单独的范围，通过运行 OpenClaw 安装的计算机上的 `models auth` 进行管理。

### <a id="account-concepts"></a> 账户概念

有四个独立的部分：

| 片            | 含义                                                                                         |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| 已保存的帐户    | 您的网关配置文件拥有的凭证。您可以为一个提供商保留多个帐户。             |
| 新聊天默认 | 您的新聊天首选该提供商的已保存帐户。更改它不会重新固定现有聊天。 |
| 聊天选择   | 该帐户已选择用于一次聊天。其他人和叉子保留该选择。                |
| 登录尝试  | 临时的、可取消的操作。在登录成功之前，不会保存任何帐户。                       |

### <a id="adding-an-account"></a> 添加帐户

Open **Settings → Profile → Saved accounts** and select **Add account**. When the list has just one provider with sign-in methods, that provider is already selected. If it has only one method, that is selected too. Choose among any remaining options, then select **Sign in**. Adding an account needs an identified connection with `operator.write`.

- **Anthropic** 接受用于个人设置的 API 密钥，而不是 Claude 订阅令牌。
- **OpenAI** offers API key, Codex login (device code), and Sign in with ChatGPT.
- **Grok （xAI）** 提供 API 密钥和设备登录。

选择器仅显示为该网关上的个人帐户启用的提供程序方法。按照其说明并使用受保护的输入作为凭据或授权代码。浏览器回调可以在输入打开时完成。保持配置文件连接打开，直到报告结果。保存凭据与验证成功的模型请求是分开的。

添加帐户之前，请检查 **Gateway**、**Person** 和 **Scope： Personal** 行。帐户所有权遵循网关分配的配置文件，而不是未保存的显示名称编辑。单用户连接可以使用耐用的 **Owner** 配置文件。使用该配置文件的每台设备都共享其帐户。要区分共享服务器上的人员，请使用网关的身份承载端点。如果未分配配置文件，该部分将解释缺少的内容并链接到 **连接设置**，而不是显示凭据输入。浏览器身份不会转移到 CLI。参见[个人账户CLI设置](/cli/models#personal-model-accounts)。

该页面列出了带有友好标签的已保存帐户，并标记了新聊天默认值。选择另一个已保存的帐户以更改默认值，而无需再次登录。 **加载更多** 继续浏览更大的帐户列表。 **使用网关默认值进行新聊天** 清除个人默认值。保存的帐户仍然可用。

该页面将确切的登录操作报告为待处理、已连接、已取消、已过期或失败。 **Cancel** 要求网关取消该操作，包括已在运行的交换。断开连接、失去权限或重新启动网关可防止未完成的登录启动另一个提供程序请求或保存凭据。重新连接后开始新的登录。刷新个人资料身份不会中断帐户控制。

### <a id="choosing-an-account-for-a-chat"></a> 选择聊天帐户

在 **新会话** 或现有聊天中打开模型菜单。展开 **Account** 类别，为所选提供商选择您已保存的帐户之一。当 **Automatic** 没有符合条件的模型时，帐户选择器仍然可用。在新会话中，选择帐户可以在发送第一条消息之前预览符合条件的模型。该选择适用于您创建的会话，也可用于在按“开始”之前准备 [ 草稿标题准备](/web/control-ui/sessions-and-sidebar#new-session-names)。它不会更改您的新聊天默认值或保存的模型首选项。更改帐户会放弃旧的标题建议。在现有聊天中，它会更改该聊天的选择。

帐户控件显示其他人的个人帐户的个人级别标签，而不是其私人电子邮件、提供商帐户标签或帐户 ID。该标签描述了选择，而不是帐单收据：配置的共享故障转移帐户仍然可以使用。

聊天状态和模型列表将选定的个人凭证标识为 **个人帐户**，而不暴露其私有标签、电子邮件或帐户 ID。

### <a id="cli-and-custodian"></a> CLI 和托管人

CLI 通过 [`openclaw models accounts`](/cli/models#personal-model-accounts) 使用相同的网关操作。运行 `openclaw models accounts login` 选择提供程序和方法，或直接提供 `login <provider> --method <id>`。使用 `list` 检查已保存的帐户。每个命令都会显示所选的网关、已验证的人员和个人范围。它针对的是该人，而不是 `--agent` 或操作系统用户名。

Ask OpenClaw（托管人）需要管理员访问权限和工作配置的推理路由。要求它管理您的个人模型帐户，或输入 `model accounts`。在 Control UI 中，它打开 **设置 → 配置文件 → 连接帐户**。在终端中，它给出 CLI 命令。如果托管人不可用，请开设**关联账户**或直接使用CLI。切换本身不会发生任何变化。在受保护的控件或隐藏的终端提示中完成登录，而不是在对话中。委派的代理请求无法打开或完成人工登录流程。

### <a id="where-credentials-are-stored"></a> 凭证的存储位置

凭证和选定的链接一起保存在共享状态数据库（网关状态目录下的 `state/openclaw.sqlite`）中的私有身份范围记录中。没有第二个帐户数据库或 JSON sidecar。待处理的登录操作仅存在于网关内存中。凭证不会添加到共享或代理本地身份验证存储中、复制到全局运行时快照中或包含在自动帐户轮换中。重新连接仅替换该人拥有的凭据。对于 ChatGPT，仅匹配工作区是不够的：提供者还必须识别同一用户。管理员链接的共享帐户永远不会被个人重新连接覆盖。

管理员仍然可以通过 CLI（`openclaw models auth login --provider openai --profile-id openai:alice`，请参阅 [OAuth](/concepts/oauth)）创建共享配置文件，并将其与 `users.linkAuthProfile` 链接。附加现有共享凭据是管理员决定。 `users.unlinkAuthProfile` 仍然是 self 或 admin，并且 `users.listAuthLinks` 返回没有机密的链接元数据。个人凭证不能链接到其他人的个人资料。

### <a id="pin-and-default-rules"></a> Pin 和默认规则

Creating your own session with `operator.sessions.write` applies your saved new-chat default when available, or uses the Gateway's configured selection otherwise. Explicit personal account selection and changes to your new-chat default still require an authenticated human with `operator.write`. Creation retains the applicable live caller, profile, and role checks.

When a linked person creates a session, OpenClaw captures their default as that session's auth selection. The selection has the same strength as a `/model ...@profile` pin. This happens before an initial message is dispatched, including when creation and the first message are separate requests. Sessions first created by turn admission capture the default at that admission. The pin is **session-sticky**: other people steering into that session use its selected account, forks inherit it, and it survives `/new`, `/reset`, and daily or idle resets. `sessions_spawn` children do not inherit it; see [Defaults](/tools/subagents/tool-reference#tool-sessions_spawn). An explicit `/model ...@profile -s` pin outranks the link. A fresh personal selection must belong to the authenticated human making it. Knowing another person's account id is not permission to select it. Agent- and channel-originated turns do not create personal links. `sessions_create` uses the visible-spawn selection path: it inherits the requesting run's model and permission context rather than applying the person's saved new-chat default. It does not create or change that default. For runtimes using OpenClaw's auth fallback planner, the ordered shared profiles for the same provider remain failover candidates if the pinned account fails. This matches the behavior of an explicit pin. Claude CLI requires its selected account and does not substitute shared profiles or its native login when that account cannot be used.

**对新聊天使用默认网关**、CLI、`clear-default` 和 API `users.unlinkAuthProfile` 仅影响将来的会话。更改默认值不会重新固定现有聊天，包括使用共享凭据取消固定的聊天。采用或分叉现有聊天不会应用当前参与者的默认设置，并且更改提供商不会默默地选择他们的个人帐户。展开模型菜单中的 **Account** 类别以进行显式选择。清除默认值既不会删除已保存的凭据，也不会撤销提供者令牌。如果现有会话必须停止使用它，请与提供者一起撤销它。链接和现有会话凭据遵循经过验证的配置文件合并，但合并不会逆转幸存配置文件上的显式取消链接。

这是在一个信任域内进行帐户选择的便利，而不是与管理员或作为网关 OS 用户运行的代码隔离。在兼容降级时，较旧的版本不会发现个人凭据作为共享默认值。在恢复支持版本之前，个人帐户选择不可用。

## <a id="finding-sessions-by-owner"></a> 按所有者查找会话

当所有权可见时，侧边栏的会话过滤器菜单将获得 **Owners** 部分：

- **所有所有者** 显示所有内容（默认）。
- A 特定人员或代理显示他们当前拥有的会话。
- **涉及我** 显示您拥有的、已提示的或已明确提及的会话。发送的提及会立即添加会话，包括当您离线时；收件箱关闭和过期不会将其删除。该过滤器由网关根据完整的参与者历史记录进行评估。它仅与您经过身份验证的个人资料身份匹配。频道本机发件人 ID 仅供显示且从不匹配，因此数字频道 ID 不会与您的个人资料冲突。

在会话菜单中使用 Involving me**中的**Hide 仅从您自己的过滤列表中隐藏会话。普通活动不会将其带回来，但新的明确提及却可以。该会话在 **All Owner** 下仍可发现，其中 **Show in Involving me** 会恢复它。这些选择遵循您在浏览器和网关重新启动时登录的配置文件；他们不会存档会话或更改其他人的列表。

**涉及我** 需要登录的网关配置文件。当加载的会话有多个所有者时，**Group by Person** 会为每个当前所有者创建一个部分。 **Owners** 排序模式按名称对这些所有者组进行排序。

## <a id="reading-the-avatars"></a> 读取头像

Control UI 在视觉上保持所有权和存在感清晰：

- 会话行上的实体所有者头像在该会话的生命周期内是永久的，并且始终显示当前所有者。当所有者未连接时，它会稍微变暗。
- 当其他人或代理提示会话时，行头像变为**pair-stack**。主人留在前面。要么是其他单个参与者从后面偷看，要么是 **+N** 计数总结了几个。聊天标题显示所有者芯片以及最多四个头像的参与者面孔。所有者被排除在参与者显示之外。
- 环形或半透明的存在头像显示当前正在连接或正在观看的人。它们来自现场存在，而不是所有权，并在观众离开时消失。所有者或参与者化身已经显示的人不会在该表面的实时查看器中重复。按 **+N** 计数汇总的参与者仍然可以单独显示为实时查看者。
- 在 **Group by Person** 下，当该人已连接时，部分标题中的所有者头像会显示一个小绿点。一旦他们闲置几分钟，它就会消失，并在他们离开时消失。您自己的部分从未显示过。

当几个人观看同一场会话时，文字记录还会在作曲家上方显示实时打字指示器。输入 Control UI 的人将其草稿文本流式传输到已发送消息气泡的较软版本中，具有相同的发件人身份、紧随作者编辑位置的插入符号以及 **Typing · not sent** 标签。当作者编辑较长的草稿时，有界预览会保留空格和换行符并跟随插入符号。其他打字员会显示一个三点气泡，并带有相同的未发送标签。草稿是短暂的存在。他们从不坚持。他们从不输入会话记录或模型的上下文。在打字员暂停或发送后不久，它们就会消失。

当加载的会话列表包含少于两个不同的所有者身份并且没有会话记录外部参与者时，OpenClaw 会隐藏所有所有权和所有者过滤器镶边。因此，单用户网关看起来没有变化。

## <a id="people-cards"></a> 人物卡

单击或点击侧边栏的 **Online** 部分中的人员以打开其活动页面。将鼠标悬停或聚焦该行以打开其信息卡。 **查看活动**在卡片中打开相同的页面。不合格的查看者没有个人资料活动页面，因此单击或点击他们的行只会打开卡片，其中包含连接详细信息和可见的观看会话。

活动页面显示每个不同的 app/platform 描述一次，因此多个匹配的浏览器选项卡不会重复相同的设备元数据。展开 **下面的** 连接详细信息 **立即查看** 以了解分组连接计数、报告的 host/platform、IP 地址、时区以及可用位置或输入新近详细信息。计数描述连接，而不是物理设备。单独的选项卡保留自己的观看会话状态；合并显示不会合并这些连接。

在**Group by Person**下，另一个人的部分标题中的头像和姓名打开同一张卡。 V 字形仍然使该部分塌陷。未连接的所有者会收到一张标记为 **Offline** 的卡片，其中仅包含他们最近的会话和活动链接。

该卡片显示该人连续连接的时间、报告的 app/device 上下文和时区，以及该在线期间最后观察到的活动。打开不同的会话、键入和发送新消息均算作活动。连接心跳和代理响应不会。 **尚未观察到** 表示尚未记录符合条件的活动，而不是该人不活动。这些时间事实是短暂的，并会在用户的最终连接关闭或网关重新启动后重置。

人员状态与具有读取访问权限的操作员共享（`operator.read`，也由 `operator.write` 或 `operator.admin` 暗示）。这些读者可能会看到其他人的在线和活动时间以及报告的时区，无论该人是否正在观看会话。 Node 和仅配对连接既不接收状态清单也不接收其活动驱动事件。这不会改变跨读取器 IP 可见性或为所有网关元数据提供隔离。参见[谁可以看到存在](/concepts/presence#who-can-see-presence)。

**Viewing now** and **Recent sessions** use a bounded, access-scoped session list independent of the sidebar's owner, **Involving me**, and status filters. Opening a card refreshes that list across configured agents. It includes only active sessions and omits system sessions, including helpers that publish pull requests to GitHub. Recent sessions require the same recorded profile identity on both the viewer and the owner or creator. Matching raw IDs are not enough. They are not a complete history of the person's contributions. Session update times describe the session, not when that person last acted. Connection descriptions and time zones are client-reported hints, not verified physical locations.

The card shows **No recent visible sessions** only after the list loads successfully. If the first read fails, the card shows that recent sessions are unavailable; reopen it to try again.

网关还使用 `sessions.list` 可见性规则、跨连接快照、状态 RPC 响应和事件来过滤每个收件人的观看会话引用。隐藏或缺失的引用将被省略，没有计数或占位符。打开某人的卡绝不会借用该人的会话访问权限。

## <a id="reactions"></a> 反应

在Control UI中，您可以对任何保存的提示或助理回复做出反应，包括您自己的提示和其他人的提示。做出反应需要已确定的作者有权发送到会话或在会话中提出建议。其会话角色仅允许查看的操作员无法做出反应。每个可以阅读会话的人都可以看到其反应芯片、计数和反应器名称，并在会话开放时进行实时更新。

代理在下一回合中将每个提交的添加和删除作为单独的 `System:` 行接收，使用与通道反应相同的事件机制。添加、删除、添加相同的反应队列按顺序三个通知；重复一个不会改变任何事情的动作不会引起任何通知。反应永远不会唤醒代理或创建通知。它们与记录分开存储，因此反应不会重写消息。永久删除消息也会删除其反应并释放其在会话反应限制中的空间。重置会话会启动新的转录实例，而不会出现前一个实例的反应。

对通道来源提示的反应也会反映到该通道，作为机器人在通道支持它们时的反应。跳过或失败的通道镜像不会消除 Control UI 反应。在机器人对每条消息保留一个反应的频道（例如 Telegram 机器人和 WhatsApp）上，频道会显示最近镜像的表情符号。删除表情符号会保留频道中最新剩余的 Control UI 表情符号；删除最后一个表情符号会清除通道反应。对助理回复的反应不会被镜像，因为抄本不保留其传递的频道消息 ID。有关调色板和切换控件，请参阅 [ 聊天反应 ](/web/control-ui/chat#reactions)。

## <a id="mentioning-people"></a> 提及人

在文字记录中，选定的提及内容会在原始名称旁边显示一个小的内联头像。丢失的照片使用缩写。徽章省略了可见的 `@`，而复制的文本保留了它。

In a normal Control UI chat, type `@` and search by a person's display name (including spaces) or any linked verified GitHub handle, then select the person from the picker. The picker lists people who have sent messages in the current chat first, newest sender first, followed by members who have not sent a message. Other eligible people use the stable online-first, alphabetical order. Search still filters by display name or verified GitHub handle; message recency from other chats does not affect this chat’s ranking. People without a display name appear under a linked verified GitHub handle when available; otherwise, they keep a neutral person label rather than exposing an email address. Selected recipients appear as inline person references; queued messages show **Notify or invite**. You can select up to ten mentions per message. Typing or pasting `@name` without selecting a person sends ordinary text and does not notify anyone. Deleting an inline mention removes that recipient selection; queued-message editing also offers **Remove mention** without removing the message text.

Use Up/Down to move through people, Home/End to jump to the first or last result,
and Enter or Tab to insert the selected mention. Escape closes the picker. Typing a
space immediately after `@` also closes it, so a standalone `@` and the prose after it
stay ordinary text. Moving the cursor outside the active mention also closes the picker.
Spaces within a typed name still search for that full name. Filtering
keeps the selected person when they still match. The picker reuses recent results
for the same search in the same composer, including after closing it or starting
another mention. After five minutes, it refreshes cached results in the background
without hiding the people you can already select. Switching sessions, profiles,
or connections clears that cache. Results older than 30 minutes are discarded.
The picker shows placeholders for uncached searches, an empty message when nobody
matches, and **Retry** if a search without usable cached results fails temporarily.
Permission, profile-verification, and unsupported-conversation rejections clear
cached people and show guidance instead of Retry. Follow that guidance to restore
your access or choose a supported conversation.
**Notify or invite** reuses the selected person's photo, with initials while it loads or
when the photo is unavailable.

选定的提及在文字记录中呈现为不同的人物参考。将鼠标悬停、聚焦或点击参考以打开侧边栏中使用的相同信息卡：当前名称和头像、观察到的状态和连接详细信息、可见的观看和最近会话以及活动​​链接。原始消息标签和复制的文本保持不变。卡片遵循明确的配置文件合并；普通未选中的`@name`文本不会成为人参考。

The picker includes known Gateway profiles eligible to read the session, including people who are offline. Its online indicator is only a connection hint, not an eligibility requirement. Sign in with a durable Gateway profile to use human mentions. Guests with session-only permissions can select eligible people in existing conversations they are allowed to write in. A mention adds personal discovery involvement, not authored participation or Git contributor credit. The Gateway rechecks the recipient's current access when creating and displaying it.

For roles with `sessions.others: "invited"`, the creator or an administrator can
also select people who are not yet session members. Sending that selected
@mention grants membership when the original human message is committed.
Plain text, assistant output, and mentions removed by approval do not grant access.
Other participants cannot invite new members. Draft and incognito restrictions
remain in force, and mentions never change the session's visibility.

Remove a person from session members to revoke invitation access. Work that person
started in the session stops at once: a running reply keeps its partial text, and its
child agents and commands end. Lowering their access (for example from send to read)
stops it the same way, and lowering a person's role with `users.setRole` stops their
work in every session. The session shows "Stopped 1 run started by Carol: their access
to this session changed." Their
next message is checked against the new access. Configuration reloads and role
definition edits apply to the next message only. An old message retry cannot restore
access, even after a restart. A new selected mention from the
creator or an administrator can invite them again. Access is committed with the message. If the later Inbox notification fails,
the sender receives a notice that the message was posted but notifications failed.
Membership does not grant broader operator scopes. See
[Named operator roles](/gateway/operator-scopes#named-operator-roles).

A message that starts with a selected person is addressed to them, not to the agent. The Gateway posts it to the transcript and notifies the recipients, but the agent does not reply, steer its current run, or queue a turn; it reads the message as context on its next turn. To involve the agent in the same message, name it in the text using its identity name (or a configured `mentionPatterns` entry), for example `@Bob look at this. Robo, put them on one sheet.` A selected person's own token is never treated as naming the agent. Mentions elsewhere in a request, such as `Please make poster previews. cc @Bob`, notify the person without suppressing the agent turn.

提及适用于普通消息、排队或引导输入以及新会话（包括远程放置的会话）的第一条消息。它们在隐身、目标、目录、仅建议、命令发送或终端启动模式下不可用。如果切换到不支持的模式后仍然保留选定的提及，则作曲家会阻止发送。它要求您删除它们，或返回正常聊天。它不会默默地丢弃选定的收件人。

<a id="temporary-mentions-inbox" />

## <a id="mentions-inbox"></a> 提及收件箱

打开 **Inbox → Mentions** 以查看跨可访问代理发送到您登录个人资料的消息。打开提及会打开其会话而不将其关闭。选择 **Dismiss** 以从收件箱中删除该条目。该更改在连接的浏览器中遵循相同的配置文件，而不会删除聊天消息。

提及和解雇在网关重新启动和升级后仍然有效。条目保留其原始标识符和到期时间：**最多 7 天**，每个配置文件最多有 **100 个条目** 和 **10,000 个网关**。较旧的条目可以通过容量限制提前驱逐。刷新或重新连接会重新加载保留的收件箱，而不会重新发送旧的浏览器警报。不会扫描旧的转录消息来重建丢失的条目。

Gateway features can also add an agent message that mentions someone on behalf of a signed-in profile, without a model run. The mention appears as a person chip in the agent's message, and the Inbox names that profile as the sender. The same rules apply as for a typed mention: the recipient must be able to read the session, nobody can mention themselves, and incognito sessions never carry mentions. A retried insert reuses the same message and Inbox entry. Clients cannot request these messages.

Personal involvement and hide/show choices live in private metadata on the logical session node, independently of Inbox retention. Hiding or showing a session changes your personal discovery list; ongoing authorized work and saved workspace files remain available to its participants. Reset and session relocation preserve them; deleting the session removes them, and forks do not inherit them. Existing transcript messages are not scanned to backfill involvement. The last committed mention position prevents replay of an old message from undoing a later hide choice, even after the Inbox entry expires.

收件箱及其重播簿记使用共享数据库的现有机器状态记录，没有 SQLite 架构更改。提及注释保留在现有消息 JSON 中，通知首选项使用现有首选项记录。请参阅 [ 收件箱存储和保留](/reference/database-schemas#mentions-inbox)。

收件箱无需浏览器通知权限即可运行。对于远离 Control UI 时的可选警报，请启用 **Someone在 [Notifications](/web/notifications#receive-human-mention-alerts) 中提及我**。有关发送和重试合约，请参阅 [WebChat](/web/webchat#human-mention-delivery)。

## <a id="agent-spawned-sessions"></a> 代理生成的会话

`sessions_spawn` defaults to the active execution's requester, including after
collaborative steering. An explicit `user` selects an authenticated participant
whose source authority remains current; the child carries that person's requester
facts and resolves current destination policy at admission. Selection leaves the
parent execution unchanged and does not change the session's model account or the
creator and owner rules below.

代理使用 `sessions_spawn` （`visible: true`） 创建的会话通常保留请求代理作为其不可变的创建者。相反，所需的沙箱会保留父级创建者的出处作为隔离策略。如果活动的人类请求者与请求会话的经过验证的人类所有者相匹配，则新的可见子级会将该人分配为其初始所有者。即使沙箱策略保留了人类创建者的出处，不同的所有者、未链接的请求者或系统触发的生成也会明确将请求代理指定为所有者。侧边栏显示当前所有者的个人资料或配置的代理身份，而不是内部会话密钥。分配遵循相同的 [ 所有者和个人上下文规则 ](/concepts/multi-user#assigning-an-owner) ；共享和可见性的权力仍然取决于创建者。

接受的生成结果兼作收据。它包括子会话密钥、运行 ID、直接 Control UI `sessionUrl` 以及命名存储所有者的 `owner` 记录。当 Control UI 禁用时，`sessionUrl` 被省略。当代理在聊天频道中确认生成时，它将会话 URL 放在第一行，将 `Owner: <label>` 放在第二行。然后您可以打开会话并一目了然地查看谁负责。仅当职责再次移动时，才使用 **分配给我** 或 `sessions` 工具。有关生成生命周期，请参阅 [Sub-agents](/tools/subagents)。

## <a id="identity-scoped-convenience-state"></a> 按身份限定的便利状态

当连接具有持久化的 Gateway 配置文件时，新会话偏好设置和选择器最近使用记录会跟随该用户跨浏览器同步。偏好设置仍按代理区分，而最近使用记录仅根据该用户创建的会话生成。没有持久化身份的连接会保留浏览器本地偏好设置，并根据已加载的会话列表生成最近使用记录。

单用户网关为身份不明的运营商提供一份共享的所有者配置文件，包括设备令牌重新连接。配置 `gateway.roles` 后，这仅适用于 token/password 连接。使用该配置文件的设备共享其身份和偏好。使用按人登录来区分人员。请参阅 [ 网关配置文件 ](/concepts/user-model#gateway-profile-and-github-credit)。

此状态提高了连续性。它不是授权或隔离边界。操作员范围仍然控制操作，共享网关仍然是会话、工具、凭证和文件的信任域。

## <a id="drafts"></a> 草稿

将会话作为草稿启动，以便在您发布之前，其他人不会看到正在进行的工作。草稿永远不会对管理员隐藏，他们会看到其他人的草稿带有褪色的幽灵标记。这是一个协调功能，而不是安全边界。

When Draft sessions are enabled, newly spawned children of a Draft session also start as Draft, including hidden helpers and visible sessions. Publishing the parent later does not publish its children; each session keeps its own audience until you change it.

Disabling Draft creation leaves existing Draft conversations usable, but prevents them from spawning new Draft children. The request fails without sharing the child instead. Continue in the existing conversation or ask an administrator to enable Draft creation.

目录列表和进度更新重新检查每个收件人的当前会话可见性。缓存的提供程序结果不会保留对已成为草稿或隐身会话的访问。采用的线程仍然绑定到其原始会话实例和插件所有权。删除并重新创建会话密钥不会将旧线程转移给新的创建者。目录读取和更改还会在提供程序枚举之后重新检查存储的会话。

## <a id="turn-attribution"></a> 回合归因

尽最大努力转向发件人归因。转向可以将输入合并到活动回合中，因此记录不能始终将每个人的贡献表示为单独的回合。参与者的历史记录是由演员发起的，而不是他们说的。

参与者身份与显示名称和授权是分开的。经过身份验证的网关配置文件、OpenClaw 代理和远程发件人即使 ID 匹配，也仍然不同。通道插件在可以证明的情况下提供远程身份域和标识符类型。否则，OpenClaw 保留未解决的观察结果。它不会根据发件人 ID、本地帐户标签或 UUID 形状猜测配置文件。配置文件合并通过现有配置文件别名进行解析。接受的输入会更新已保留的当前配置文件行，或者在不存在当前行时更新保留的别名，即使在 32 条记录准入限制下也是如此。历史行保留其原始 ID。这不会重写成绩单或其他代理数据库。

个人资料参与记录接受外部编写的输入，包括接受的主动转向转向和针对会话的交互式输入。 Synthetic 运行、内部消息以及机器人或环境工作不会建立个人资料活动。参与者记录是一个聚合，而不是精确的重放安全生命周期输入计数。重置会保留逻辑会话的参与者。删除会话会删除它们，即使保留了转录档案也是如此。

正常的准入限制是每个逻辑会话 32 个身份。现有身份可以在该限额内继续做出贡献。修复会保留已经保留的较大历史记录，而不是丢弃它们。四头像标题只是一个预览：网关在分页和预览截断之前评估人员过滤器。活动报告关联的会话，包括验证的创建或分配的责任，而不是声称会话新近度是一个人的最后输入。有限的历史记录和截断的结果被认为是不完整的。

schema-18 迁移首先在 v2026.8.1 中发布，保留历史成员资格和记录的贡献聚合。早期的编写者可以合并配置文件和通道时间戳，因此模糊的第一个和最后一个输入时间变得未知。后来接受的输入建立了新的上次记录，但无法恢复首次输入时间。不运行文字记录、显示名称或基于 UUID- 的回填。请参阅 [ 数据库架构](/reference/database-schemas#participant-identity-migration)。

New transcript messages keep qualified sender identity separate from display names. Only qualified profile senders get profile portraits, person Activity links, or recognition as the signed-in person, and only their messages clear that profile's typing indicator. A matching channel sender ID is not enough. Write hooks can redact sender identity, but cannot replace it with another trusted identity. An accepted suggestion is the accepting operator's turn: it runs with their access, shows their name and portrait, and reaches the agent as their message. The suggestion's author is credited only by a "Suggested by" label under the message.

较旧的或其他不合格的消息保留其保存的文本和发件人标签，并使用姓名缩写而不是推断的个人资料肖像，并且没有人员活动链接。当发送者和来源标签都没有被记录时，聊天和回复预览使用标签“消息”，没有头像，而是当前查看者的姓名或肖像。 Markdown 导出同样不会假设未归属的输入是由查看者编写的。这适用于现有历史记录，而不更改其存储的消息。 OpenClaw 不会重写这些消息或根据 UUID、个人资料查找或参与者历史记录重建其作者。这可以从真正由个人资料创作的旧消息中删除个人资料呈现，因为它没有记录足够的证据来证实该事实。成绩单归属、参与者​​聚合和基于创建者的访问决策仍然是单独的合同。归属和参与永远不会授予会话访问权限。

通过 Cloudflare Access 或 Tailscale Serve 支持的 GitHub- 登录会自动验证 **设置 → 配置文件 → Identity** 下的人员的 GitHub 帐户。公共 `Co-authored-by` 信用仍然是单独的 **Git 合著者信用** 切换，默认情况下对于经过验证的帐户处于打开状态。归因使用该偏好加上持久的配置文件参与以及委派工作时捕获的贡献者快照。继承的信用并不建立儿童的参与、个人活动、所有权或访问权。显示名称和四人脸堆投影不是身份证据。请参阅 [ 用户模型 ](/concepts/user-model#gateway-profile-and-github-credit) 了解隐私、资格、界限、帐户更改和禁用未来信用。

## <a id="related"></a> 相关内容

- [主会话](/concepts/main-session)
- [会话管理](/concepts/session)
- [会话工具](/concepts/session-tool)
- [存在](/concepts/presence)
- [网关安全](/gateway/security)
