---
summary: "通过 API 键或 OpenClaw 中的 Claude CLI 使用 Anthropic Claude"
read_when:
  - "您想要在 OpenClaw 中使用 Anthropic 模型"
  - "你想在配对的计算机之间浏览 Claude CLI 或 Claude Desktop 会话"
title: "Anthropic"
---

Anthropic 构建了 **Claude** 模型家族。OpenClaw 支持两种认证方式：

- **API key** - Anthropic API 访问（基于使用情况计费）
- **Claude CLI** - 通过同一主机上安装的可执行文件重用现有的 Claude Code 登录

## <a id="choose-a-model-route"></a> 选择模型路线

模型选择器每条路线显示一次每个 Claude 模型。 API 和 Claude CLI 不是可互换的计费选择：`anthropic/*` 是标准模型标识，可以通过任一运行时运行； `claude-cli/*` 显式选择本机 Claude 运行时。当已配置的 `anthropic/*` 模型已通过 Claude CLI 运行时，选取器将忽略其匹配的 `claude-cli/*` 条目，除非代理的模型策略或网关角色允许该 `claude-cli/*` 条目但不允许 `anthropic/*` 条目。

- **API / API · OpenClaw** 使用配置的 Anthropic API 连接。
- **Claude CLI / Claude CLI · native** 通过 Claude Code 运行，使用其本机登录或选定的保存帐户。
- **配置的路线**表示选择器没有可显示的解析运行时间。提供商名称本身并不能证明 API 或订阅账单。 Anthropic 默认行在清除固定会话运行时时也会使用此标签：当前会话路由不描述正在恢复的配置路由。

For native login, the web picker's Claude CLI group reads the billing label from
Claude Code's `claude auth status --json`: a Claude account shows its recognized
plan or **Subscription**, API authentication shows **API**, and an unrecognized
login type shows **Native login**. An explicitly selected saved account takes
precedence. This does not import a saved account or change who manages login
and token refresh.

网络选择器在悬停或键盘焦点时显示路线详细信息。 Telegram `/models` 在选择之前显示路线指导，并在已知运行时间时标记模型。模型 ID 和显式运行时选择保持不变。

检查所选帐户以及运行时间。为 Claude CLI 显式选择的 API 密钥仍使用单独的 API 计费。如果可执行文件无法运行，Claude CLI 选择不会自动切换到直接 API。

## Claude Haiku 5.5

选择 `anthropic/claude-haiku-5-5` 进行 API 访问，或选择 `claude-cli/claude-haiku-5-5` 进行现有 Claude Code 登录。 `haiku`别名和Anthropic的默认实用新型使用Haiku 5.5；明确的 Haiku 4.5 参考仍然可用。

Haiku 5.5 支持文本和图像输入、1M 上下文窗口和最多 128K 输出令牌。思维默认为中等努力的适应性。可用级别有 `off`、`low`、`medium`、`high`、`xhigh` 和 `max`； `minimal` 映射到 `low`。 OpenClaw 省略了不支持的采样参数并保留了相同模型重放的签名思维。它不为此模型启用本机快速模式、优先级或服务器端回退。

API 定价为每百万个输入/输出代币 $0.10 / $0.50，提示最多 100K 代币，并且 $0.50 / $2.50 高于该阈值。缓存读取和写入使用相应的层。 Claude CLI 保留认购记账。请参阅 Anthropic 的 [Haiku 5.5 迁移指南](https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide)，了解新的标记器和帐户绑定思维要求。

## <a id="usage-and-cost-tracking"></a> 使用情况和成本跟踪

OpenClaw 会检测可用的 Anthropic 凭证，并选择匹配的使用界面：

- OpenClaw- 托管 subscription/setup 凭证显示配额窗口和可选的额外使用预算。
- File-backed native Claude CLI logins show the same quota windows on demand (`/status`, `openclaw status --usage`, Control UI **Usage**) when no other Anthropic credential reports them and config routes Claude through `claude-cli`. Quota is fetched directly from Anthropic's usage endpoint and stays local (`openclaw models status` only prints usage next to stored OAuth/token profiles).
- `ANTHROPIC_ADMIN_KEY` 或 `ANTHROPIC_ADMIN_API_KEY` 显示 Control UI **Usage** 中提供商报告的 30 天组织成本和消息 API 使用情况，包括每日支出，token/cache总计、顶级模型和成本类别。
- 存储在 Anthropic 提供方配置文件中的 `sk-ant-admin...` 凭证会被自动检测为 Admin API 密钥。

Admin API 成本历史来自 Anthropic 的 [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api)。这是真实的提供方账单，与 OpenClaw 基于会话推导的估算成本是分开的。

<Warning>
Claude Code拥有其现有的登录和订阅； OpenClaw 不会保留或刷新该登录。目前，代理 SDK 和 `claude -p` 的使用量受到登录订阅的限制。 API-key auth 使用单独的即用即付计费方式，更适合共享自动化或可预测的生产支出。

Anthropic 当前的支持文章可能会在不发布 OpenClaw 版本的情况下更改此行为：

- [Claude Code CLI 参考](https://code.claude.com/docs/en/cli-usage)
- [将 Claude Agent SDK 与你的 Claude 套餐一起使用](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
- [将 Claude Code 与 Pro 或 Max 套餐一起使用](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan)
- [将 Claude Code 与您的团队或企业计划结合使用](https://support.claude.com/en/articles/11845131-using-claude-code-with-your-team-or-enterprise-plan)
- [管理 Claude Code 成本](https://code.claude.com/docs/en/costs)

</Warning>

## <a id="getting-started"></a> 入门

<Tabs>
  <Tab id="api-key" title="API 密钥">
    **最适合：** 标准 API 访问和按使用量计费。

    <Steps>
      <Step id="get-your-api-key" title="获取您的 API 密钥">
        在 [Anthropic Console](https://console.anthropic.com/) 中创建 API 密钥。
      </Step>
      <Step id="run-onboarding" title="运行入门引导培训">
        ```bash
        openclaw onboard
        # choose: Anthropic API key
        ```

        或直接传入密钥：

        ```bash
        openclaw onboard --anthropic-api-key "$ANTHROPIC_API_KEY"
        ```

        API-key setup asks for an optional **Anthropic workspace ID**. If your key
        is not scoped to a workspace, enter its `wrkspc_...` ID from the Claude
        Console. Leave it blank for a workspace-scoped key. Existing workspace
        headers are preserved.

        This is a provider account setting, separate from an agent's local
        workspace directory. It applies to all requests through the configured
        Anthropic provider. Use workspace-scoped keys or separate provider
        configurations when accounts need different workspaces.

        For non-interactive setup, configure
        `models.providers.anthropic.headers["anthropic-workspace-id"]` beforehand.
        See [Anthropic authentication](https://platform.claude.com/docs/en/manage-claude/authentication#select-a-workspace).
      </Step>
      <Step id="verify-the-model-is-available" title="验证模型是否可用">
        ```bash
        openclaw models list --provider anthropic
        ```
      </Step>
    </Steps>

    ### <a id="config-example"></a> 配置示例

    ```json5
    {
      env: { vars: { ANTHROPIC_API_KEY: "example-anthropic-key-not-real" } },
      agents: { defaults: { model: { primary: "anthropic/claude-opus-5" } } },
    }
    ```

  </Tab>

  <Tab title="Claude CLI">
    **最适合：** 复用现有的 Claude CLI 登录，而无需单独的 API 密钥。

    <Steps>
      <Step id="install-claude-cli-and-log-in" title="安装 Claude CLI 并登录">
        <a id="ensure-claude-cli-is-installed-and-logged-in" />
        OpenClaw 直接与安装的 Claude Code 可执行文件通信。验证 Claude Code 是否已安装且是最新的：

        ```bash
        claude --version
        claude auth status --text
        ```

        如果 Claude 未登录，请以网关用户身份进行一次身份验证：

        ```bash
        claude auth login
        ```

        如果安装的版本不兼容，请更新 Claude Code 并重新启动 OpenClaw，以便网关启动新的二进制文件：

        ```bash
        claude update
        ```
      </Step>
      <Step id="run-onboarding-1" title="运行入门引导培训">
        ```bash
        openclaw onboard
        # choose: Claude CLI
        ```

        Normal agent turns use the installed, authenticated Claude Code executable
        through OpenClaw's direct CLI transport. OpenClaw uses a non-secret route
        marker and never reads, persists, refreshes, selects, or forwards the
        native login tokens. Claude owns the login and token refresh lifecycle.
        Gateway startup shares the native login check across agent workspaces using
        the same config and environment. Checks use `claude auth status --json`;
        an explicit logged-out response or a `claude` executable missing from
        `PATH` blocks the native route, while a timeout or unreadable response
        allows Claude to try the request. Captures expire
        after one minute. Model lists, chat model pickers, and `/model` recheck an
        expired capture, and spawn admission rechecks an unavailable native login
        immediately, so signing in after Gateway start does not require a restart.

        For native-login users, the model picker reads Claude Code's own model menu
        in the background, without sending a prompt or using an inference turn.
        It shows unique native model IDs as `anthropic/<id>` on the Claude CLI
        runtime, with the effort levels reported by Claude Code. Models that allow
        thinking to be disabled also offer `/think off`, independently of those
        effort levels. Claude Code's menu reports which models allow disabled
        thinking and which support fast mode; OpenClaw reads those flags instead of
        model-name rules.
        Account and organization restrictions therefore affect the menu. The hosted
        OpenClaw catalog adds metadata only to those exact IDs; it cannot add native models.
        New native models do not require an OpenClaw upgrade or a catalog edit.

        在第一次发现完成之前，只有已配置或选定的模型可通过本机路由使用。选择器从不等待子流程。现有配置和选定的 ID 仍保持列出并可运行，包括菜单中不存在的旧 ID；已弃用的行保持隐藏状态。使用 `openclaw models list --refresh --provider anthropic` 请求新的发现。 API- 仅用户以及同时具有 API 和本机凭据的用户保留其现有的 API 目录行为。

        如果菜单刷新暂时失败，选择器将保留最后接受的菜单以保持相同的身份验证状态。成功的刷新会取代该菜单，包括当访问变得更加严格时。更改身份验证会丢弃保留的菜单。

        New sessions select saved subscription credentials by account order and
        use protected file-descriptor forwarding, including tokens saved with
        `openclaw models auth paste-token --provider anthropic`. API keys saved for
        the `anthropic` provider require an explicit account selection for CLI
        forwarding. Saved subscription accounts also make configured Claude CLI
        models available in the picker without a native `claude auth login`;
        switching models preserves the configured Claude CLI runtime.
        Existing sessions keep their account until you select another
        or remove its saved profile. Schema-valid native calls pass through
        OpenClaw's `before_tool_call` policy; OpenClaw's exec approvals do not
        gate Claude's own tools. Isolated side-question completions and
        paired-node execution retain the supervised CLI path.

        当经过身份验证的会话和执行策略匹配时，连续代理将重用相同的热 Claude Code 子进程。如果该过程结束或网关重新启动，则下一轮将恢复持久的 Claude Code 会话。

        显式 Claude CLI 模型选择在恢复的轮次中保持在该运行时。如果可执行文件无法运行，则选择失败，而不是切换到直接 Anthropic API 访问。通过显式帐户选择选择 API 路由或转发 API 密钥仍然是单独的计费选择。
      </Step>
      <Step id="verify-the-model-is-available-1" title="验证模型是否可用">
        ```bash
        openclaw models list --provider anthropic
        ```
      </Step>
    </Steps>

    <Note>
    Claude CLI 后端的设置和运行时详细信息位于 [CLI Backends](/gateway/cli-backends) 中。
    </Note>

    <Warning>
    Claude CLI 重用期望 OpenClaw 进程与 Claude CLI 登录在同一主机上运行。 Docker安装可以持久化一个容器主页并在那里登录Claude Code；请参阅 Docker](/install/docker#claude-cli-backend-in-docker) 中的 [Claude CLI 后端。其他容器安装（例如 [Podman](/install/podman)）不会将主机 `~/.claude` 挂载到安装程序或运行时；在那里使用 Anthropic API 密钥，或者选择具有 OpenClaw- 管理的 OAuth 的提供商，例如 [OpenAI Codex](/providers/openai)。
    </Warning>

    ### <a id="get-a-setup-token"></a> 获取设置令牌

    在安装了 Claude Code 的任意机器上运行 `claude setup-token`。它会打印一个以 `sk-ant-oat01-` 开头的长期有效令牌。

    在入门引导期间，通过选择 **下的**Anthropic setup-token**将令牌粘贴到 macOS 应用程序中，并使用 API 密钥或令牌** 连接，或使用：

    ```bash
    openclaw models auth login --provider anthropic --method setup-token
    ```

    Direct Messages API requests using a setup token advertise a Claude Code
    client version, or the installed CLI version when newer. Anthropic uses that
    identity to gate newer models. When Anthropic rejects a request because the
    version is too old, OpenClaw adopts the version named in the rejection,
    resends the request once, and keeps that version for later requests until
    the process restarts. A new model therefore needs no OpenClaw update; each
    new process pays for at most one rejected request. Discovery is
    shared with the CLI backend and cached for the resolved executable file.
    After an in-place update or symlink change, the next request checks the new
    file without a Gateway restart. Failed checks keep the floor until the
    executable changes. Native-install fallback locations outside `PATH` keep
    their existing process-scoped lookup. API-key requests do not run the check.

    ### <a id="config-example-1"></a><a id="config-example-2"></a> 配置示例

    首选标准 Anthropic 模型引用加上 CLI 运行时覆盖：

    ```json5
    {
      agents: {
        defaults: {
          model: { primary: "anthropic/claude-opus-5" },
          models: {
            "anthropic/claude-opus-5": {
              agentRuntime: { id: "claude-cli" },
            },
          },
        },
      },
    }
    ```

    旧版 `claude-cli/claude-opus-4-7` 模型引用仍然适用于兼容性，但新配置应将 provider/model 选择保留为 `anthropic/*` 并将执行后端置于 provider/model 运行时策略中。

    ### <a id="billing-and-claude--p"></a><a id="billing-and-claude-p"></a> 计费与 `claude -p`

    Anthropic 目前将代理 SDK 和非交互式 CLI 调用视为编程使用：

    - Anthropic 2026 年 6 月 15 日的支持更新暂停了之前宣布的单独代理 SDK 信贷计划。
    - 订阅计划下的 Claude Agent SDK、`claude -p` 和第三方应用用量仍会计入已登录订阅的使用额度。
    - 先前公布的每月 Agent SDK 积分在 Anthropic 调整该计划期间不可用。
    - Console/API-key 登录使用即用即付 API 计费，并且不会收到订阅代理 SDK 积分。

    Anthropic 可以更改 Claude Code 计费和速率限制行为，而无需发布 OpenClaw。当计费可预测性很重要时，请检查 `claude auth status`、`/status` 和 Anthropic 的链接文档。

    <Tip>
    对于共享的生产自动化，请使用 Anthropic API 密钥，而不是 Claude CLI。OpenClaw 也支持来自 [OpenAI Codex](/providers/openai)、[Qwen Cloud](/providers/qwen)、[MiniMax](/providers/minimax) 和 [Z.AI / GLM](/providers/zai) 的订阅式选项。
    </Tip>

  </Tab>
</Tabs>

## <a id="use-claude-opus-5.5"></a><a id="use-claude-opus-5-5"></a> 使用 Claude Opus 5.5

设置上述任一身份验证路由后，选择标准模型参考：

```bash
openclaw models set anthropic/claude-opus-5-5
```

裸 `opus` 别名和显式别名 `opus-5.5` / `opus-5-5` 选择此模型。新的 API 和 Claude CLI 设置默认为 Opus 5.5；现有的版本固定模型和创作的别名保持不变。

对于 Claude CLI 身份验证，保留标准引用并选择 CLI 运行时：

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-opus-5-5" },
      models: {
        "anthropic/claude-opus-5-5": {
          agentRuntime: { id: "claude-cli" },
        },
      },
    },
  },
}
```

API 和 Claude CLI 目录公开 1,000,000 个令牌上下文窗口和 128,000 个令牌输出限制。 API 定价为每百万 input/output 代币 `$4/$20`，其中 `$0.20` 缓存读取和 `$5` 五分钟缓存写入。请参阅 Anthropic 的 [Opus 5.5 规格 ](https://platform.claude.com/docs/en/models/opus-5-5/overview)。

Opus 5.5 always uses adaptive thinking. OpenClaw defaults to `medium` and offers
`low`, `medium`, `high`, `xhigh`, and `max`. Stored `off` and `minimal` settings
map to `low`; stored `adaptive` uses the `medium` default. Use `/think low`
to reduce thinking effort. OpenClaw omits manual thinking budgets, custom
sampling parameters, assistant prefills, and Priority Tier.

强制工具选择变为`auto`；必须运行特定工具时在提示中注明。 Opus 5.5 还将保留思维与其对话前缀绑定。 OpenClaw 应用 [ 工具调用和保留思维 ](/providers/anthropic#tool-calls-and-retained-thinking) 中描述的仅追加上下文和保留思维修复。有关模型切换和响应形状更改，请参阅 Anthropic 的 [ 迁移指南](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide)。

## <a id="use-claude-sonnet-5.5"></a><a id="use-claude-sonnet-5-5"></a> 使用 Claude Sonnet 5.5

设置上述任一身份验证路由后，选择标准模型参考：

```bash
openclaw models set anthropic/claude-sonnet-5-5
```

裸 `sonnet` 别名和显式别名 `sonnet-5.5` / `sonnet-5-5` 选择此模型。新的 API 和 Claude CLI 设置仍然默认为 Opus 5.5；显式选择 Sonnet 5.5。现有的版本固定模型和创作的别名保持不变。使用 `sonnet-5` 保留 Sonnet 5。

对于 Claude CLI 身份验证，保留标准引用并选择 CLI 运行时：

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-sonnet-5-5" },
      models: {
        "anthropic/claude-sonnet-5-5": {
          agentRuntime: { id: "claude-cli" },
        },
      },
    },
  },
}
```

The API and Claude CLI catalogs expose a 1,000,000-token context window and
128,000-token output limit. Sonnet 5.5 supports image and PDF input. API pricing
is `$2/$10` per million input/output tokens, with `$0.20` cache reads and `$2.50`
five-minute cache writes, the same rates as Sonnet 5. See Anthropic's
[Sonnet 5.5 specifications](https://platform.claude.com/docs/en/models/sonnet-5-5/overview).

默认情况下，Sonnet 5.5 在 `high` 工作量上使用自适应思维。 OpenClaw 提供 `off`、`low`、`medium`、`high`、`xhigh` 和 `max`。 `/think off` 发送 Anthropic 的 `between_tools` 设置：它禁用预先思考，而工具调用之间的注释仍作为普通文本返回。新的 `/think minimal` 和 `/think adaptive` 指令被支持的选项拒绝；存储的 `minimal` 映射到 `low`，存储的 `adaptive` 使用 `high` 默认值。使用 `/think default` 恢复默认值。 OpenClaw 省略了手动思考预算、自定义采样参数和辅助预填充。 Sonnet 5.5 既不支持本机快速模式，也不支持优先级。

Forced tool choices become `auto`, including with `/think off`; state in the
prompt when a particular tool must run. Sonnet 5.5 binds retained thinking to its
conversation prefix. OpenClaw applies the append-only context and
retained-thinking repair described under
[Tool calls and retained thinking](/providers/anthropic#tool-calls-and-retained-thinking).
A session moving onto Sonnet 5.5 keeps reasoning from Sonnet 5 or Claude 4.x
models, but not from Opus 5, Opus 5.5, Fable, or Mythos. No other model reads
Sonnet 5.5 reasoning. Direct API-key requests opt into Anthropic's safety
fallback to Sonnet 5 for `cyber` and `frontier_llm` declines, at the same price.
See Anthropic's [migration guide](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide)
for model-switching and response-shape changes.

## Use Claude Fable 5.1

设置上述任一身份验证路由后，选择标准模型参考：

```bash
openclaw models set anthropic/claude-fable-5-1
```

对于 Claude CLI 身份验证，请保留相同的引用并选择 CLI 运行时：

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-fable-5-1" },
      models: {
        "anthropic/claude-fable-5-1": {
          agentRuntime: { id: "claude-cli" },
        },
      },
    },
  },
}
```

The API and Claude CLI catalogs expose a 1,000,000-token context window and
128,000-token output limit. Fable 5.1 always uses adaptive thinking. OpenClaw defaults to
`medium`, with native `low`, `medium`, `high`, `xhigh`, and `max` effort available.
For API-key billing, input and output remain `$10/$50` per million tokens;
cache reads cost `$0.25` per million tokens, one quarter of Fable 5's rate.
See Anthropic's [Fable 5.1 specifications](https://platform.claude.com/docs/en/models/fable-5-1/overview).

裸 `fable` 别名现在选择 `anthropic/claude-fable-5-1`。显式的 `fable-5` 和 `anthropic/claude-fable-5` 选择仍然使用《神鬼寓言 5》； OpenClaw 不会将它们重写为 Fable 5.1.

### <a id="tool-calls-and-retained-thinking"></a> 工具调用和保留思维

Fable 5.1 接受自动或禁用工具使用，而不是强制工具调用。当启用思考时，OpenClaw 的 Anthropic 适配器将强制工具选择转换为 `auto`。在提示中说明何时必须运行特定工具；请参阅 Anthropic 的 [ 迁移指南](https://platform.claude.com/docs/en/models/fable-5-1/migration-guide)。

Fable 5.1 binds retained thinking to the preceding system prompt, tools, and
conversation history. Changing that prefix can invalidate later thinking
blocks. On direct Anthropic API-key Messages routes, OpenClaw enables
`inHistorySystemUpdates` for Opus 4.8, Opus 5/5.5, Sonnet 5/5.5, Fable 5/5.1,
and Mythos 5/5.1. It pins the complete system prompt and appends changed, added,
or removed prompt sections as system messages after the current user turn.
Workspace instructions, skills, and permission changes therefore preserve the
earlier prefix. Changing the provider, model, transport, or selected personal
profile, or compacting the session, starts a new prefix series. After a Gateway restart, the saved series
continues and any refreshed sections arrive as appended updates. Dynamic suffix
changes use the same update path.

这些路由还将运行时上下文仅附加为回合范围的系统消息，没有用户消息分隔符。 OpenClaw 发送带有 `mid-conversation-system-clear-at-2026-08-21` beta 的 `clear_at: "next_user_message"`：较早的载体保留在记录中，但在下一条用户消息后不消耗输入令牌。持续提示更新不需要 beta 标头。操作员系统消息遵循用户轮流的所有其他上下文，包括工具结果。当重播排除对话咨询提示时，OpenClaw 会在任何搁浅的系统更新之前插入中立用户锚点 （`.`）。这会保留它们的内容、顺序和生命周期，而不会更改固定的系统提示符。工具结果和排队的扩展上下文也会清除轮次范围的消息，因此 OpenClaw 在这些延续之后更新当前用户轮次的运行时上下文。

Every other Anthropic route (OAuth, proxies and custom base URLs, Vertex,
Foundry, Bedrock, and other Claude models) also pins the session system prompt. The prompt
updates arrive as user-role notes, because these routes cannot send
mid-conversation system messages. Runtime context keeps its user-role carrier.
See [Session prefix stability](/reference/prompt-caching#session-prefix-stability).
Every Claude model binds its thinking to the request prefix except a closed list
of older generations: Claude 3, Claude 4.x, Opus 5, Sonnet 5, Fable 5, Mythos 5,
and Mythos Preview. That list never grows, so a Claude model released after this
OpenClaw version (such as Fable 5.2) is treated as prefix-binding without an update.
Prefix-binding models such as Fable 5.2, Fable 5.1, Opus 5.5, and Sonnet 5.5 retain hidden
user-role runtime-context carriers and inline inbound metadata, preserving
consecutive user turns on the Messages API; Bedrock Converse still merges
consecutive user turns. Those carriers contain the delimited context body,
with interpretation guidance once in the stable system prompt. Every other
route also retains earlier runtime-context carriers, so each request extends the
previous one; Messages API routes keep consecutive user turns separate. A
provider plugin can opt out with `appendOnlyRuntimeContext: false` in its replay
policy, for a proxy that answers a trailing carrier instead of the user.
Fallback attempts keep the same route-specific context format without repeating
the original user message or attachments.

Direct Anthropic API-key requests and Amazon Bedrock Claude requests with
adaptive thinking send the `thinking-binding-controls-2026-08-01` beta and
`thinking.block_binding.prefix_mismatch_behavior: "drop_block"`. Anthropic drops
invalidated replayed thinking server-side; on direct API-key requests OpenClaw
also logs a warning with the count and up to five affected paths. These controls
are not sent for OAuth, proxies, Bedrock GovCloud, Vertex, Foundry, or
budget-based, disabled, or `between_tools` thinking.
Client-side compaction removes stale thinking signatures; a provider-confirmed
thinking rejection can still trigger one retry without prior thinking and
persist the successful repair. Adaptive mode remains enabled,
but a response may contain no thinking block. Integrations that build Messages API
requests directly should follow Anthropic's [preserved-thinking rules](https://platform.claude.com/docs/en/build-with-claude/thinking#preserved-thinking).

对于`contextPruning.mode: "cache-ttl"`，直接Anthropic API-key请求使用[服务器端工具结果清除](/concepts/session-pruning#direct-anthropic-api-key-requests)。 Anthropic 的服务器端清除和压缩永远不会使 Fable 5.1 的想法失效：在服务器编辑之前，前缀检查使用客户端发送的历史记录。参见Anthropic的[上下文编辑合约](https://platform.claude.com/docs/en/build-with-claude/context-editing)。在其他符合条件的路由上，客户端修剪是一次性前缀编辑。 OpenClaw 保留该投影以供以后的请求使用，因此修剪不会翻转回原始字节并使新创建的思维无效。受客户端编辑影响的早期想法由 `drop_block` 处理，其中应用上述绑定控件，或者由其他地方现有的拒绝和修复路径处理。

Prefix-bound thinking is also bound to the model that produced it: the
system prompt and tools change with the model, so those blocks cannot follow a
model switch. When a session moves to another Claude model, OpenClaw omits
earlier prefix-bound thinking (for example Fable 5.2, Fable 5.1, Opus 5.5, and
Sonnet 5.5 blocks) and keeps thinking from older, unbound generations. Anthropic
drops any kept block the new model cannot read, unbilled, so OpenClaw keeps no
table of which model reads which. Switching away and back does not restore the
pre-switch reasoning of a prefix-binding model when the switch changed the
system prompt. On direct API-key and Bedrock routes Anthropic drops such blocks
server-side (direct API-key routes also log the drop); elsewhere, organizations
that enforce the prefix check reject the request once and the embedded runtime
retries without prior
thinking. Changing the thinking level with `/think` has the same effect. Pick
the model and thinking level when you start the session when reasoning
continuity matters.

## <a id="claude-sessions-across-computers"></a> 不同电脑上的 Claude 会话

捆绑的 Anthropic 插件会在普通会话侧边栏中添加一个 **Claude Code** 分组。各行会在普通聊天面板中打开。它会在 Gateway 以及已连接的节点主机上发现未归档的 Claude Code 会话：

- Claude CLI 会话来自有效的项目索引记录。对于未索引的转录本，有界元数据回退可识别 `~/.claude/projects/` 下的并发非侧链交互 （`cli`） 和无头代理 SDK CLI （`sdk-cli`） 会话。网关端发现还可以识别双向stream-json （`sdk-ts`） 会话；本机 macOS 节点读取器没有。
- 当 Claude 桌面会话的元数据指向同一 Claude Code 会话 ID 时，桌面会话将使用桌面标题、活动时间和存档状态。
- A CLI-only 会话没有存档标志，因此在其转录本存在时保持可见。

Claude Code `/rename` 标题优先于自动标题和第一个提示。 `/color` 导入匹配的会话颜色；已清除或无法识别的颜色保持未设置状态。 Discovery 读取有界的转录本前缀和尾部，因此包含附加到大型转录本的最新元数据，而无需读取整个历史记录。这些窗口之外的元数据可能不可用。桌面行保留其桌面标题并保持无色。

Routine discovery reads at most 64 MiB of transcript metadata across 10,000 files.
If it reaches either limit, the final discovered page reports `DISCOVERY_TRUNCATED`
instead of claiming the inventory is complete. Search by an exact session ID to
look up matching transcripts independently of that frontier; reading, continuing,
and opening a known session in a terminal use the same bounded lookup. Per-file
metadata windows and normal path, sidechain, and archive checks still apply.

发现不需要额外的 OpenClaw 配置。默认情况下捆绑并启用 Anthropic 插件；当本地 Claude 项目目录存在时，本机 macOS 节点通告只读 Claude 会话命令（设置 `CLAUDE_CONFIG_DIR` 时为 `$CLAUDE_CONFIG_DIR/projects/`，否则为 `~/.claude/projects/`，匹配网关端发现）。当这些命令首次出现时批准节点配对升级。

The sidebar groups rows by their Gateway or paired-node host and shows each
host's newest bounded page as soon as that computer answers. It reconciles again
after host-connectivity changes, when the page becomes visible, and every two
minutes while visible, so Claude sessions created outside OpenClaw appear
without a reload. Discovery pauses while hidden. Use **Load more
sessions** below a catalog group to append the next page for every host that has
more history; appended rows stay visible and are re-fetched to the same depth
across refreshes. Catalog clients use `sessions.catalog.list`; opening a row uses
`sessions.catalog.read`.

这些刷新在网关上很便宜：插件监视 `~/.claude/projects/` 和桌面会话存储的更改，而不是在每次轮询时重新读取它们，因此未更改的树不需要磁盘访问，并且更改仅重新读取受影响的项目目录。它最多每五分钟重新读取整个树作为后备，如果平台无法提供文件观察器，则回退到按请求扫描。桌面元数据还每 60 秒刷新一次，以获取监视的会话存储之外的自定义组更改。桌面元数据缓存仅保留有界目录字段和 PR 摘要；每次读取后，未使用的 MCP 配置和启动快照都会被丢弃。网关枚举使每个调用者保持隔离；该插件在这些枚举中重用其监视的文件系统快照。

目录可见性遵循经过身份验证的网关配置文件。管理员连接可以看到每个发现的 Claude 行，并且单独或共享秘密网关保持未过滤状态。在多用户网关上，非管理员只能看到其持久配置文件已采用的行；未归属的主机发现的 Claude CLI 和桌面行保持隐藏状态。这是一个受信任网关域内的隐私控制；请参见 [ 多用户模式](/concepts/multi-user)。

终端接管在 service/daemon PATH 之前从拥有主机用户的登录 shell PATH 解析 `claude`。这使应用程序启动的会话与操作员在普通终端中获取的 Claude CLI 保持一致。

选择一行首先读取最新的成绩单页面。 **加载较旧的转录项目**跟随不透明字节光标并从JSONL文件中读取另一个有界部分，而不是加载整个历史记录。保留正常用户、助手、推理、工具调用和工具结果内容。大于 node/Gateway 安全上限的单个项目被明确标记为被截断。

对于 Gateway 本地的 `claude-cli` 行，在普通撰写器中输入会调用 `sessions.catalog.continue`。OpenClaw 会重新解析本地目录记录，创建或复用一个模型锁定的原生会话，导入最多 200 个可见条目或 512 KiB，并为 Claude CLI 绑定播种。第一次回合会使用 `--fork-session` 继续；Claude 会为这个分叉分配一个新的会话 ID，因此后续回合会使用该分叉，而源会话保持不变。

新的 OpenClaw 会话从目录标题和颜色开始。继续已采用的会话将保留 OpenClaw 中所做的任何标题或颜色更改。

无头节点主机也可以通过启用下面的节点本地设置并重启节点主机，让其 Claude CLI 行具备继续功能：

```json5
{
  nodeHost: {
    agentRuns: {
      claude: { enabled: true },
    },
  },
}
```

仅当启用该设置并且其本地 `claude` 可执行文件解析时，节点才会通告 `agent.cli.claude.run.v1`。 OpenClaw 重新解析该节点上的目录记录，导入相同的有界历史记录，并将采用的会话绑定到该节点和目录报告的工作目录。每轮都使用该节点的 Claude 文件和登录来运行该节点的真实 `claude -p` 进程。节点的执行批准政策仍然适用；网关无法强制选择加入。

Node 延续 v1 仅是一次性的。它忽略网关环回 MCP 配置和网关技能插件参数，不从网关转录本重新播种，并拒绝附件和图像。 Claude 桌面行保持仅供查看。本机 macOS 应用程序节点也保持仅查看状态，直到应用程序通告运行命令。

<Note>
除非无头节点明确通告 `agent.cli.claude.run.v1`，否则配对节点 Claude 会话保持只读。 OpenClaw 从不修改 Claude 桌面元数据或存档 Claude 会话。目录列表和读取使用 `operator.read`，而延续使用 `operator.write`。配对节点命令通告和网关节点策略仍然是节点支持行的附加要求。
</Note>

有关节点命令和安全边界，请参阅 [Nodes：Claude 会话和记录 ](/nodes/session-catalogs#claude-sessions-and-transcripts)。

## <a id="live-model-discovery"></a> 实时模型发现

配置 Anthropic API 密钥后，OpenClaw 会从 Anthropic 的模型端点刷新 Claude 目录，因此新发布的模型将显示在没有 OpenClaw 版本的情况下。已发布目录中描述的模型保留其已发布的元数据和定价。

每个列出的行都带有为其宣传的思维和努力能力 Anthropic（自适应思维、是否可以禁用思维以及 `xhigh`/`max` 努力），如目录行上的 `params.claudeCapabilities`。请求塑造和提供的思维水平遵循这些能力，因此新模型在第一轮就获得了它接受的请求形状。没有它们的行（列表中缺少已发货的模型、配置的行以及在发现运行之前保存的目录）保留 OpenClaw 的模型 ID 规则。列表中不包含功能数据的未知模型将保持隐藏状态。发现是建议性的：如果没有 API 密钥，或者端点无法访问，则将按原样使用已提供的目录。

<a id="thinking-defaults-(claude-opus-5%2C-sonnet-5%2C-mythos-5%2C-fable-5%2C-4.8%2C-and-4.6)" />
<a id="thinking-defaults-claude-opus-5-sonnet-5-mythos-5-fable-5-4-8-and-4-6" />

## <a id="thinking-defaults-(claude-5.5%2C-5%2C-4.8%2C-and-4.6)"></a><a id="thinking-defaults-claude-5-5-5-4-8-and-4-6"></a> Thinking 默认值（Claude 5.5、5、4.8 和 4.6）

裸系列别名正在滚动：`opus` 目前解析为 `anthropic/claude-opus-5-5`，`sonnet` 解析为 `anthropic/claude-sonnet-5-5`。升级 OpenClaw 可以将任一别名移至更新的模型。固定版本以选择退出：`opus-5`、`sonnet-5`、`claude-opus-5`、`claude-sonnet-5` 和其他显式版本选择保留其自己的模型。

默认情况下，`anthropic/claude-opus-5` 在 `high` 工作中使用自适应思维。使用 `/think off` 禁用思维，或使用 `/think xhigh|max` 获得模型更高的本机工作水平。 OpenClaw 省略了 Opus 5 的手动思考预算、自定义采样参数、辅助预填充和优先级层，因为 Anthropic 不支持此模型上的这些请求功能。该目录发布了 1,000,000 个代币上下文窗口、128,000 个代币输出限制、图像输入和 `$5/$25` input/output 定价。

`anthropic/claude-sonnet-5` 使用相同的自适应思维默认值和请求限制。该目录使用 Anthropic 的标准 `$2/$10` input/output 每百万代币定价。 Anthropic取消了原定2026年9月的加息；请参阅 [ 当前模型定价 ](https://platform.claude.com/docs/en/about-claude/pricing#model-pricing)。

`anthropic/claude-fable-5-1`和`anthropic/claude-fable-5`始终使用适应性思维。 OpenClaw 将两个版本默认为 `medium` 工作。 Anthropic 不允许对这些模型禁用思考，因此存储的 `off` 和 `minimal` 设置映射到 `low` 工作。 OpenClaw 还省略了两个 Fable 版本的调用者选择的采样参数。

Fable 努力控制提供 `low`、`medium`、`high`、`xhigh` 和 `max`，与 [Anthropic 的努力水平 ](https://platform.claude.com/docs/en/build-with-claude/effort) 相匹配。适应性思维始终开启；这不是一个单独的努力选择。现有存储的 `adaptive` 选择解析为 OpenClaw 的 `medium` 默认值。自定义 `anthropic-messages` 提供程序使用相同的配置文件，包括具有路由命名空间的模型 ID，例如 `Claude Gateway/claude-fable-5-1`。

`anthropic/claude-mythos-5` 是一种受限访问模型，具有相同的始终在线自适应思维和五努力合同。 OpenClaw 默认为 `high`，将存储的 `off` 和 `minimal` 设置映射到 `low`，并省略调用者选择的采样参数。该目录发布了 1,000,000 个代币上下文窗口、128,000 个代币输出限制、图像输入和 `$10/$50` input/output 定价。

对于 Opus 5.5、Sonnet 5.5、Fable 和 Mythos，新的 `/think minimal` 和 `/think adaptive` 指令将被支持的选项拒绝。使用 `/think low` 代替 `minimal`，并使用 `/think default` 使用模型的默认工作量。上面的重新映射适用于以前存储的设置。

Claude Opus 4.8 在 OpenClaw 中默认关闭思考。当你通过 `/think high|xhigh|max` 显式启用自适应思考时，OpenClaw 会发送 Anthropic 的 Opus 4.8 努力级别值； Claude 4.6 模型（Opus 4.6 和 Sonnet 4.6）默认使用 `adaptive`。

可通过 `/think:<level>` 按消息覆盖，或在模型参数中设置：

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-5": {
          params: { thinking: "high" },
        },
      },
    },
  },
}
```

<Note>
相关 Anthropic 文档：
- [自适应思考](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)
- [扩展思考](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)

</Note>

<a id="safety-refusal-fallback-claude-fable-5" />
<a id="safety-refusal-fallback-(claude-opus-5-and-fable-5)" />
<a id="safety-refusal-fallback-claude-opus-5-and-fable-5" />

## <a id="safety-refusal-fallback-(claude-opus%2C-sonnet-5.5%2C-and-fable)"></a><a id="safety-refusal-fallback-claude-opus-sonnet-5-5-and-fable"></a> 安全拒绝回退（Claude Opus、Sonnet 5.5 和 Fable）

<Warning>
Claude Opus 5.5、Opus 5、Sonnet 5.5、Fable 5.1 和 Fable 5 可以将安全分类器拒绝路由到另一个 Claude 模型。 OpenClaw 选择 Anthropic 建议的按类别路由来处理直接 API-key 请求。后备服务转弯按应答的模型计费。如果您的策略要求每次都停留在请求的模型上，请勿通过自动回退路径使用这些模型。
</Warning>

### <a id="why-this-exists"></a> 为什么需要此功能

Opus 5.5、Opus 5、Sonnet 5.5 和 Fable 分类器针对受限域中的请求返回 `stop_reason: "refusal"`。如果没有后备，即使 Anthropic 有该拒绝类别的推荐模型，转弯也会以错误结束。

### <a id="how-it-works"></a> 工作原理

1. 对于向 `anthropic/claude-opus-5-5`、`anthropic/claude-opus-5`、`anthropic/claude-sonnet-5-5`、`anthropic/claude-fable-5-1` 或 `anthropic/claude-fable-5` 的每个直接 API-key 请求，OpenClaw 发送 `server-side-fallback-2026-07-01` beta 标头以及`fallbacks: "default"`。 Anthropic 针对举报的拒绝类别选择推荐模型。 Sonnet 5.5 因 `cyber` 和 `frontier_llm` 下降而回落至 Sonnet 5。
2. 只有安全分类器拒绝才会触发回退。速率限制、 过载和服务器错误的行为与之前完全相同，并会通过 OpenClaw 的常规[模型故障转移](/concepts/model-failover)流程处理。
3. 救援过程发生在同一次调用中。如果在产生任何输出之前发生拒绝，除了延迟增加之外不会有其他可见变化；整个答案都来自提供服务的模型。 如果在流式传输中途发生拒绝，已生成的部分文本会作为前缀保留，由回退模型继续生成；根据 Anthropic 的重放规则，被拒绝模型的推理和工具调用都会被丢弃（不得将其回显或执行）。
4. 如果推荐模型也被拒绝，则转弯将拒绝视为错误。 OpenClaw 不会重试最终拒绝或前进到另一个配置的模型。

回退发生在 Anthropic API 层，因此提供服务的模型无需位于您配置的 OpenClaw 回退链中。

### <a id="observability-and-billing"></a> 可观测性与计费

- 通过回退提供服务的轮次会在 assistant 消息上记录一个 `provider_fallback` 诊断信息，其中包含 `fromModel` 和 `toModel`，而消息的 `responseModel` 会报告实际响应的模型。
- Anthropic 按服务模型的费率对回退尝试进行计费。 OpenClaw 价格已知为 Opus 4.8 后备服务轮次为 Opus 4.8 费率。 Sonnet 5.5 后备服务开启 Sonnet 5 保持请求的成本，因为它们的费率相同。
- 流式传输中途发生拒绝时，Anthropic 还会对已流式传输的主模型部分另行计费；该部分会在 API 的每次尝试用量中报告，但不会计入 OpenClaw 的每轮估算。

### <a id="scope"></a> 适用范围

适用于 `anthropic/claude-opus-5-5`、`anthropic/claude-opus-5`、`anthropic/claude-sonnet-5-5`、`anthropic/claude-fable-5-1` 和 `anthropic/claude-fable-5`，其中 API-key 针对 `api.anthropic.com` 进行身份验证。 OAuth（包括 Claude CLI 订阅重用）、代理基本 URL、Bedrock、Vertex 和 Foundry 请求未更改，并且仍将拒绝视为错误。

请参阅 Anthropic 的[拒绝与回退指南](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) 了解其底层行为。

## <a id="prompt-caching"></a> 提示词缓存

OpenClaw 支持 Anthropic 的 API-key 身份验证提示缓存功能。

| 值               | 缓存时长 | 描述                            |
| ------------------- | -------------- | -------------------------------------- |
| `"short"`（默认） | 5分钟      | 自动申请API-key认证 |
| `"long"`            | 1 小时         | 扩展缓存                         |
| `"none"`            | 不缓存     | 禁用提示词缓存                 |

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": {
          params: { cacheRetention: "long" },
        },
      },
    },
  },
}
```

<AccordionGroup>
  <Accordion id="per-agent-cache-overrides" title="每个代理缓存覆盖">
    使用模型级参数作为基准，然后通过 `agents.entries.*.params` 覆盖特定代理：

    ```json5
    {
      agents: {
        ownership: "explicit",
        defaults: {
          systemAgent: { agentId: "research" },
          authInheritance: { agentId: "research" },
          model: { primary: "anthropic/claude-opus-4-6" },
          models: {
            "anthropic/claude-opus-4-6": {
              params: { cacheRetention: "long" },
            },
          },
        },
        entries: {
          research: { workspace: "~/.openclaw/workspace" },
          alerts: { params: { cacheRetention: "none" } },
        },
      },
      talk: { agentId: "research" },
    }
    ```

    配置合并顺序：

    1. `agents.defaults.models["provider/model"].params`
    2. `agents.entries.*.params`（匹配 `id`，按键覆盖）

    这允许一个代理保留长期缓存，而同一模型上的另一个代理则禁用 bursty/low-reuse 流量的缓存。

  </Accordion>

  <Accordion id="bedrock-claude-notes" title="基岩 Claude 笔记">
    - Bedrock 上的 Anthropic Claude 模型（`amazon-bedrock/*anthropic.claude*`）在配置后接受 `cacheRetention` 透传。
    - 支持的 Nova 模型提供选择加入显式缓存：将 `cacheRetention` 显式设置为 `short` 或 `long`，用于 system/message 检查点，时间为五分钟 TTL。取消设置保留不会添加检查点。 Nova 显式缓存尚未由 OpenClaw 维护者针对 AWS 进行实时验证。其他非Claude模型仍为`cacheRetention: "none"`；有关模型 ID、AWS 限制和实时验收证明差距，请参阅 [Bedrock 提示缓存](/reference/prompt-caching#amazon-bedrock)。
    - 当未设置显式值时，API-key 智能默认值还会为 Claude-on-Bedrock 参考种子 `cacheRetention: "short"`。

  </Accordion>
</AccordionGroup>

## <a id="advanced-configuration"></a> 高级配置

<AccordionGroup>
  <Accordion id="fast-mode" title="快速模式">
    For Claude Fable 5.2, Opus 5.5, Opus 5, Opus 4.8, and Claude models released after
    this OpenClaw version, OpenClaw's shared `/fast` toggle uses Anthropic's native fast
    mode for direct API-key traffic to `api.anthropic.com`. If Anthropic answers that a
    model does not support the `speed` parameter, OpenClaw resends that request at
    standard speed and stops offering native fast mode for the model, including after a
    restart. That one resent request is estimated at fast-mode prices.

    | 命令 | 映射到 |
    | --- | --- |
    | `/fast on` | `speed: "fast"` 加上 `fast-mode-2026-02-01` |
    | `/fast off` | 标准速度；不包含 `speed` 字段 |

    ```json5
    {
      agents: {
        defaults: {
          models: {
            "anthropic/claude-opus-5": {
              params: { fastMode: true },
            },
          },
        },
      },
    }
    ```

    <Note>
    - Native fast mode is a research preview with up to 2.5x higher output-token throughput. It is billed at twice the standard rates, for example `$16/$80` per million input/output tokens for Fable 5.2, `$8/$40` for Opus 5.5, and `$10/$50` for Opus 5 and Opus 4.8. OpenClaw applies the same 2x multiplier to cache pricing in its cost estimate.
    - Native fast mode only applies to direct `api.anthropic.com` requests made with an API key, and to the Claude CLI runtime. OAuth/subscription-token API requests, proxies, Bedrock, Vertex, and Foundry never receive the beta or `speed` field.
    - On the Claude CLI runtime, `/fast on` launches Claude Code with `--fast-mode on` for models whose Claude Code menu reports fast mode. Claude Code sends the fast request; when Anthropic refuses it (for example, without usage credits), Claude Code resends the turn at standard speed.
    - 账户需要具备快速模式访问权限以及非零的快速模式速率限制。当单独的快速模式配额耗尽或为零时，Anthropic 会返回专用的快速模式 `429`。
    - 对于其他直接 Anthropic 模型，`/fast` 会保留现有的 Priority Tier 映射：开启时使用 `service_tier: "auto"`，关闭时使用 `service_tier: "standard_only"`。
    - 同时设置时，显式的 `serviceTier` 或 `service_tier` 参数会覆盖 `/fast`。
    - Claude Sonnet 5.5 和 Sonnet 5 既不支持本机快速模式也不支持优先级，因此 OpenClaw 省略这两个字段。
    - The Control UI disables confirmed no-op Fast choices, including Claude CLI models whose menu does not report fast mode, Sonnet 5.5, Sonnet 5, and requests governed by an explicit service tier. Saved Fast preferences remain clearable; unknown route or auth facts preserve existing controls.

    </Note>

  </Accordion>

  <Accordion id="server-side-compaction" title="服务器端压缩">
    OpenClaw 默认启用 Anthropic 服务器端压缩，用于通过模型 Anthropic 文档上的 API 密钥进行身份验证的直接 `api.anthropic.com` 请求，以进行阈值压缩：Claude Fable 5.1、Mythos 5.1、寓言5、神话5、神话预览、Opus 5.5、Opus 5、Opus 4.8、Opus 4.7、 Opus 4.6、Sonnet 5.5、Sonnet 5、Sonnet 4.6 和 Haiku 5.5. 要针对一种模型将其关闭：

    ```json5
    {
      agents: {
        defaults: {
          models: {
            "anthropic/claude-sonnet-4-6": {
              params: { anthropicServerCompaction: false },
            },
          },
        },
      },
    }
    ```

    设置 `anthropicServerCompaction: true` 以选择另一个直接 Claude 模型。内存刷新轮流从不使用服务器端压缩，因此它们可以从未汇总的历史记录中提取持久的内存。

    OpenClaw 添加 `compact-2026-01-12` beta 标头并发送 Anthropic `context_management` 压缩编辑。该编辑带有汇总指令，告诉 Claude 在汇总时不要调用工具，因为汇总期间的工具调用会返回一个空的压缩块。当压缩发生时，OpenClaw 会组装流式摘要，并将其与提供者的不透明压缩元数据一起存储为隐藏重播状态。两者都会在会话重新打开后继续存在，并在下一个匹配请求时首先发送。摘要文本和不透明元数据将被保留，无需秘密屏蔽以供重播。完整的成绩单保留在本地；仅省略检查点之前的出站历史记录。空压缩块不会存储为检查点，因此下一个请求将发送与之前相同的历史记录，并且 OpenClaw 的客户端压缩保持可用。如果 Anthropic 拒绝存储的检查点，则该回合将报告提供程序错误，并且下一个回合将回退到完整的本地历史记录。

    When `anthropicCompactThreshold` is omitted, OpenClaw uses
    `max(50000, floor(budget * 0.85))`, where the budget is the model's
    `contextTokens` cap when set and its `contextWindow` otherwise, the same
    fraction as client compaction. Explicit session context-window choices still
    apply when live model discovery is unavailable. On a 200,000-token window
    the default trigger is 170,000 tokens. If a trigger falls inside the local
    compaction reserve, for example the 50000 minimum on a small window, local
    compaction may run first; that only skips server compaction, never
    overflows. An explicit
    `anthropicServerCompaction: true` delays the outer pre-run check to the
    trigger; checkpoint safety guards can still compact locally first. To
    choose a different input-token trigger:

    ```json5
    {
      agents: {
        defaults: {
          models: {
            "anthropic/claude-sonnet-4-6": {
              params: {
                anthropicCompactThreshold: 120000,
              },
            },
          },
        },
      },
    }
    ```

    低于 `50000` 的配置阈值被限制为 `50000`。

    <Warning>
    Anthropic 服务器端压缩是测试版功能。它仅适用于使用 API 密钥进行身份验证的直接 Anthropic API 请求。 OAuth/subscription 代币、Claude CLI、代理、Bedrock、Vertex 和 Foundry 不包括在内。 OpenClaw 不发送 `pause_after_compaction`。
    </Warning>

    请参阅 Anthropic 的 [ 压实指南](https://platform.claude.com/docs/en/build-with-claude/compaction)。

  </Accordion>

  <Accordion id="media-understanding-image-and-pdf" title="媒体理解（图片和PDF）">
    内置的 Anthropic 插件已注册图片和 PDF 理解能力。OpenClaw 会根据已配置的 Anthropic 认证自动解析媒体能力；无需额外配置。

    | 属性        | 值                 |
    | --------------- | --------------------- |
    | 默认模型   | `claude-opus-5-5`       |
    | 支持的输入 | 图片、PDF 文档 |

    当图片或 PDF 附加到对话中时，OpenClaw 会自动通过 Anthropic 媒体理解提供方进行路由。

  </Accordion>

  <Accordion id="1m-context-window" title="1M上下文窗口">
    Claude Haiku 5.5, Opus 5.5, Opus 5, Sonnet 5.5, Sonnet 5, Mythos 5, Fable 5.1, and
    Fable 5 have an exact 1,000,000-token input window and support up to 128,000 output tokens.
    Anthropic's 1M context window is also GA on Claude 4.x models with adaptive
    thinking: Opus 4.8,
    Opus 4.7, Opus 4.6, and Sonnet 4.6. OpenClaw sizes these models
    automatically, no `params.context1m` needed:

    ```json5
    {
      agents: {
        defaults: {
          models: {
            "anthropic/claude-opus-5": {},
            "anthropic/claude-sonnet-5-5": {},
            "anthropic/claude-sonnet-5": {},
            "anthropic/claude-mythos-5": {},
            "anthropic/claude-opus-4-8": {},
          },
        },
      },
    }
    ```

    旧配置可以保留 `params.context1m: true`；对于这些模型来说这只是一个无害的空操作，而且 OpenClaw 现在无论如何都不会再发送已弃用的 `context-1m-2025-08-07` beta 头。旧的 `anthropicBeta` 配置项中包含该值的条目会在请求头解析时被丢弃，不受支持的旧 Claude 模型仍会保持其正常的上下文窗口。

    Claude CLI （`claude-cli/*`） 有自己的上下文预算。对于旧模型（例如 Sonnet 4.6），API 可用性不会自动选择 CLI 的扩展上下文。 OpenClaw 使用 CLI- 拥有的元数据和配置的限制；符合条件的 `[1m]` 模型参考或 `params.context1m: true` 选择 1M 预算。本机扩展上下文访问仍然取决于安装的 CLI 和您的帐户；请参阅 [Claude 代码扩展上下文 ](https://code.claude.com/docs/en/model-config#extended-context)。

    <Warning>
    需要对您的 Anthropic 凭证进行长上下文访问。 OAuth/subscription 令牌身份验证保留其所需的 Anthropic beta 标头，但 OpenClaw 会删除已停用的 1M beta 标头（如果它保留在旧配置中）。
    </Warning>

  </Accordion>

  <Accordion id="claude-opus-5-1m-context" title="Claude Opus 5 1M 上下文">
    `anthropic/claude-opus-5` 及其 `claude-cli` 变体默认具有 1M 上下文窗口；无需设置 `params.context1m: true`。
  </Accordion>

  <Accordion title="Claude Code native subagents and web search on managed turns">
    `plugins.entries.anthropic.config.managedNativeTools` chooses the Claude Code
    tools kept on `claude-cli` turns that OpenClaw manages. Without a `default`
    list, agents keep only `WebSearch`: Claude Code's server-side search, billed to
    the Claude login, so no OpenClaw search provider is needed. It is kept only
    while the agent's tool policy allows `web_search`, web search is enabled, and
    no OpenClaw search provider is configured; a configured provider keeps search
    on OpenClaw's `web_search`. `default` applies to every agent and replaces the
    built-in list; `agents.<id>` replaces it for one agent. Set `default: []` to
    turn native web search off, or `[]` for one agent.
    Accepted values: `Agent`, `Workflow`, `WebSearch`.

    Upgrading from a release before `WebSearch` became the default changes the
    launch tool list. Each existing `claude-cli` conversation starts one fresh
    Claude Code session on its next turn (logged as `reason=prompt-tools`).
    OpenClaw keeps the chat history; earlier turns reach the new session as a
    history notice rather than being replayed, and that first turn rebuilds the
    cached prompt prefix once.

    ```json5
    {
      plugins: {
        entries: {
          anthropic: {
            config: {
              managedNativeTools: {
                default: ["Agent", "Workflow", "WebSearch"],
                agents: { ops: [] },
              },
            },
          },
        },
      },
    }
    ```

    Scope and limitations: [CLI backends](/gateway/cli-backends#keeping-claude-code-orchestration-tools-on-managed-turns).

  </Accordion>
</AccordionGroup>

## <a id="troubleshooting"></a> 故障排查

<AccordionGroup>
  <Accordion id="claude-cli-login-could-not-be-verified" title="Claude CLI 登录无法验证">
    OpenClaw 对于 `claude auth status --json` 等待最多 10 秒，包括在慢速主机上启动。超时并不意味着您已注销。在同一主机上以网关用户身份运行该命令，然后重试安装。如果报告`loggedIn: false`，请先运行`claude auth login`。
  </Accordion>

  <Accordion id="claude-cli-oauth-session-expired-or-could-not-be-refreshed" title="Claude CLI OAuth 会话已过期或无法刷新">
    在网关主机上以网关用户身份运行以下命令：

    ```bash
    claude auth status --text
    claude auth login
    ```

    Retry the turn after signing in. The running Gateway rechecks expired login
    captures when you open a model picker or use `/model`. A picker may show
    the previous sign-in state on its first read while the check runs.

    Claude Code拥有其登录和刷新生命周期；请勿将 OAuth 代币复制到 OpenClaw 中。

  </Accordion>

  <Accordion id="401-errors-token-suddenly-invalid" title="401错误/令牌突然无效">
    Anthropic token 认证会过期，也可能被撤销。对于新配置，建议改用 Anthropic API key。
  </Accordion>

  <Accordion id="no-api-key-found-for-provider-anthropic" title='找不到提供者“anthropic”的 API 密钥'>
    代理在运行时读取共享身份验证配置文件，代理本地配置文件会覆盖具有相同 ID 的共享配置文件。当存在可用的共享 Anthropic 配置文件时，新代理不需要单独的 API 密钥。

    使用 `openclaw models status --agent <agentId>` 检查受影响的代理。如果没有可用的凭据，请在网关主机上配置 Anthropic API 密钥或为该代理设置身份验证。

    通读与复制是分开的：仍然可以从共享存储中使用非便携式配置文件。显式复制流遵循 [ 代理复制可移植性策略 ](/auth-credential-semantics#agent-copy-portability)。

    本机 Claude CLI 登录名仍归 Claude Code 所有，而不是共享的 OpenClaw 身份验证存储区。对于该路线，请使用 [Claude CLI setup](/providers/anthropic#getting-started)；请勿将本机 OAuth 代币复制到 OpenClaw 中。

  </Accordion>

  <Accordion id="no-credentials-found-for-profile-anthropic-default" title='找不到配置文件“anthropic：default”的凭据'>
    运行 `openclaw models status` 查看当前激活的是哪个认证配置文件。重新运行初始化，或为该配置文件路径配置 API key。
  </Accordion>

  <Accordion id="no-available-auth-profile-all-in-cooldown" title="没有可用的身份验证配置文件（全部处于冷却中）">
    检查 `openclaw models status --json` 中的 `auth.unusableProfiles`。Anthropic 的速率限制冷却可能是按模型范围生效的，因此同组中的另一个 Anthropic 模型也许仍可使用。添加另一个 Anthropic 配置文件，或等待冷却结束。
  </Accordion>
</AccordionGroup>

<Note>
更多帮助：[故障排除](/help/troubleshooting)和[FAQ](/help/faq)。
</Note>

## <a id="related"></a> 相关内容

<CardGroup cols={2}>
  <Card title="选型" href="/concepts/model-providers" icon="layers">
    选择提供程序、模型引用和故障转移行为。
  </Card>
  <Card title="CLI 后端" href="/gateway/cli-backends" icon="terminal">
    Claude CLI 后端的设置和运行时细节。
  </Card>
  <Card title="提示缓存" href="/reference/prompt-caching" icon="database">
    提示词缓存如何在各提供方之间工作。
  </Card>
  <Card title="OAuth 并授权" href="/gateway/authentication" icon="key">
    身份验证详细信息和凭证重用规则。
  </Card>
  <Card title="Claude Max API 代理" href="/providers/claude-max-api-proxy" icon="shuffle">
    社区代理将 Claude 订阅凭证公开为 OpenAI- 兼容端点。
  </Card>
  <Card title="Anthropic 插件参考" href="/plugins/reference/anthropic" icon="plug">
    Anthropic 模型、Claude CLI 和本机 Claude 会话目录。
  </Card>
</CardGroup>
