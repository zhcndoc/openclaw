---
summary: "DeepSeek 设置（认证 + 模型选择）"
title: "DeepSeek"
read_when:
  - "您想要将 DeepSeek 与 OpenClaw 一起使用"
  - "你需要 API 密钥环境变量或 CLI 认证选项"
---

[DeepSeek](https://www.deepseek.com) 提供功能强大的 AI 模型以及与 OpenAI- 兼容的 API。

| 属性 | 值                      |
| -------- | -------------------------- |
| 提供者 | `deepseek`                 |
| 认证     | `DEEPSEEK_API_KEY`         |
| API      | OpenAI-兼容          |
| 基础 URL | `https://api.deepseek.com` |

## <a id="install-plugin"></a> 安装插件

安装官方插件：

```bash
openclaw plugins install @openclaw/deepseek-provider
```

安装自动应用于正在运行的网关；否则下次启动时生效。请参阅 [ 应用更改并检查 ](/plugins/manage-plugins#apply-changes-and-inspect)。

## <a id="getting-started"></a> 入门

<Steps>
  <Step id="get-your-api-key" title="获取您的 API 密钥">
    在 [platform.deepseek.com](https://platform.deepseek.com/api_keys). 创建 API 密钥
  </Step>
  <Step id="run-onboarding" title="运行入门引导培训">
    ```bash
    openclaw onboard --auth-choice deepseek-api-key
    ```

    提示输入你的 API 密钥，并将 `deepseek/deepseek-v4-pro` 设置为默认模型。

  </Step>
  <Step id="verify-models-are-available" title="验证模型是否可用">
    ```bash
    openclaw models list --provider deepseek
    ```

    如需在没有运行 Gateway 的情况下查看插件的静态目录：

    ```bash
    openclaw models list --all --provider deepseek
    ```

  </Step>
</Steps>

Onboarding 会保留您的模型条目，并将生成的目录行留给发现。对于 `models.mode: "replace"`，它还会写入内置目录，因为该模式会跳过发现。

<AccordionGroup>
  <Accordion id="non-interactive-setup" title="非交互式设置">
    对于脚本化或无头安装，请直接传入所有标志：

    ```bash
    openclaw onboard --non-interactive \
      --mode local \
      --auth-choice deepseek-api-key \
      --deepseek-api-key "$DEEPSEEK_API_KEY" \
      --skip-health \
      --accept-risk
    ```

  </Accordion>
</AccordionGroup>

<Warning>
如果 Gateway 作为守护进程运行（launchd/systemd），请确保 `DEEPSEEK_API_KEY` 对该进程可用（例如放在 `~/.openclaw/.env` 中，或通过 `env.shellEnv` 提供）。
</Warning>

## <a id="built-in-catalog"></a> 内置目录

| 模型引用                               | 名称                                    | 输入       | 上下文   | 最大输出 | 笔记                            |
| --------------------------------------- | ----------------------------------------- | ----------- | --------- | ---------- | -------------------------- |
| `deepseek/deepseek-flash`               | DeepSeek V4.1 闪存                     | 文本、图像 | 1,000,000 | 384,000    | 主闪光灯模型                 |
| `deepseek/deepseek-v4-flash`            | DeepSeek V4.1 Flash (Legacy Alias)        | text, image | 1,000,000 | 384,000    | Legacy alias of V4.1 Flash |
| `deepseek/deepseek-v4-pro`              | DeepSeek V4 Pro                         | 文本        | 1,000,000 | 384,000    | 入门引导默认设置               |
| `deepseek/deepseek-v4-flash-vision-exp` | DeepSeek V4.1 Flash (Legacy Vision Alias) | text, image | 1,000,000 | 384,000    | Legacy alias of V4.1 Flash |

<Warning>
DeepSeek retired `deepseek-chat` and `deepseek-reasoner` on July 24, 2026 at
15:59 UTC. Those model IDs are no longer accessible. Move configured model refs
to `deepseek/deepseek-flash` or `deepseek/deepseek-v4-pro`.
</Warning>

OpenClaw's local costs are estimates. `deepseek/deepseek-flash` uses DeepSeek's peak
rates: $0.30 per million input tokens, $1.20 per million output tokens, and
$0.006 per million cached input tokens. Published off-peak rates are half those amounts.
V4 Pro uses peak rates of $1.32 per million input tokens, $3.96 per million output
tokens, and $0.044 per million cached input tokens; its off-peak rates are also half.
DeepSeek still accepts
`deepseek-v4-flash` and `deepseek-v4-flash-vision-exp`, routes them to V4.1 Flash,
and bills them at current Flash rates. Both aliases use the same prices and image
capabilities in OpenClaw. Existing explicit selections remain valid. Exact older
bundled pricing snapshots are refreshed; custom prices and token limits are preserved.
DeepSeek can change rates; its
[Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/) page is
authoritative for billing.

对于图像输入，选择 `deepseek/deepseek-flash`。旧版 `deepseek/deepseek-v4-flash-vision-exp` 选择还保留了图像支持。 `deepseek/deepseek-flash` 通过相同的 API 和 API 密钥接受 PNG、JPEG、GIF 和 WebP 图像。有关图像限制，请参阅 [DeepSeek Vision](https://api-docs.deepseek.com/guides/vision)。

<Tip>
Flash and V4 models support DeepSeek's `thinking` control. OpenClaw also replays
DeepSeek `reasoning_content` on follow-up turns so thinking sessions with tool
calls can continue.
Use `/think minimal` or `/think low` for DeepSeek's `"low"` effort;
`/think medium`, `/think high`, and `/think xhigh` use `"high"`.
Use `/think max` for `"max"` effort. Thinking remains enabled by default.
DeepSeek does not expose a separate priority service tier for Fast mode;
selecting Flash is a model choice, not a speed-tier request.
</Tip>

## <a id="thinking-and-tools"></a> Thinking 与工具

When a DeepSeek model emits DSML tool markup as text, including through OpenRouter
or another OpenAI-compatible provider, OpenClaw recovers
valid `calls`, `tool_calls`, `tool_call`, and `function_calls` blocks into tool
calls instead of showing their payloads in chat. This includes doubled fullwidth
markers with a separator space. Direct provider calls and tool-free finalization
hide these blocks without recovering tools. Malformed or unfinished blocks are
also hidden without executing them; existing tool permissions still apply to
recovered calls. Native tool calls take precedence when the same response also
contains DSML, so recovered duplicates do not execute. Routing through OpenRouter
keeps OpenRouter's reasoning request format.

DeepSeek V4思考会话需要重播来自思考轮的辅助信息，包括`reasoning_content`关于后续请求。OpenClaw's DeepSeek插件会自动回填该字段，因此可以正常使用多轮工具`deepseek/deepseek-flash`， `deepseek/deepseek-v4-flash`， `deepseek/deepseek-v4-flash-vision-exp`， 和`deepseek/deepseek-v4-pro`即使历史来自另一个OpenAI-兼容的提供者（没有本地`reasoning_content`）或来自普通的助理消息。不`/new`会话中途切换提供商后需要。

当 thinking 被禁用时（包括 UI 中选择 **None**），OpenClaw 会发送 `thinking: { type: "disabled" }`，并从外发历史记录中移除重放的 `reasoning_content`， 使会话保持在非 thinking 的 DeepSeek 路径上。

新入门引导选择`deepseek/deepseek-v4-pro`。选择闪存：

```bash
openclaw models set deepseek/deepseek-flash
```

## <a id="live-testing"></a> 在线测试

若只运行现代模型 live 套件中 DeepSeek V4 直接模型检查，请执行：

```bash
OPENCLAW_LIVE_PROVIDERS=deepseek \
OPENCLAW_LIVE_MODELS="deepseek/deepseek-v4-flash,deepseek/deepseek-v4-pro" \
pnpm test:live src/agents/models.profiles.live.test.ts
```

用于验证两个 V4 模型都能完成，并且 thinking/tool 后续轮次会保留 DeepSeek 所需的重放载荷。

To check the legacy Flash vision alias with the same `DEEPSEEK_API_KEY`:

```bash
OPENCLAW_LIVE_DEEPSEEK_MODEL=deepseek-v4-flash-vision-exp \
pnpm test:live extensions/deepseek/deepseek.live.test.ts
```

这将针对所选模型运行文本、生成图像识别和思维回放检查。

## <a id="config-example"></a> 配置示例

```json5
{
  env: { vars: { DEEPSEEK_API_KEY: "sk-..." } },
  agents: {
    defaults: {
      model: { primary: "deepseek/deepseek-v4-pro" },
    },
  },
}
```

## <a id="related"></a> 相关内容

<CardGroup cols={2}>
  <Card title="选型" href="/concepts/model-providers" icon="layers">
    选择提供程序、模型引用和故障转移行为。
  </Card>
  <Card title="DS4本地服务器" href="/providers/ds4" icon="server">
    从本地 OpenAI- 兼容 ds4 服务器运行 DeepSeek V4 Flash。
  </Card>
  <Card title="配置参考" href="/gateway/configuration-reference" icon="gear">
    agents、models 和 providers 的完整配置参考。
  </Card>
</CardGroup>

## Web search

The same plugin can provide `web_search` for any model. Search uses DeepSeek's
search engine directly, not a chat completion. Install the plugin as above, then
choose **DeepSeek** in **Settings → Search** or `openclaw configure --section web`.

```json5
{
  tools: {
    web: {
      search: { provider: "deepseek" },
    },
  },
  plugins: {
    entries: {
      deepseek: {
        config: {
          webSearch: {
            apiKey: "YOUR_DEEPSEEK_API_KEY", // pragma: allowlist secret
          },
        },
      },
    },
  },
}
```

The key is optional when `DEEPSEEK_API_KEY` is set in the Gateway environment
or `models.providers.deepseek.apiKey` is configured for DeepSeek's own API. Credential precedence is
plugin search key, environment key, then model-provider key. Search treats
`DEEPSEEK_API_KEY` as a DeepSeek key. It reuses the model-provider key only while
`models.providers.deepseek.baseUrl` and every model `baseUrl` under it are unset
or use `https://api.deepseek.com` (any path); a key configured for another base
URL is not sent to DeepSeek and does not make DeepSeek eligible for
auto-detection. Only routes in `models.providers` are checked, not routes that
come only from an agent's `models.json`. The plugin search key and model-provider
fallback support SecretRefs through the standard secret preparation flow. Search
does not reuse API keys stored only in model auth profiles.

With DeepSeek selected as the search provider, changing its search key or SecretRef
hot-applies through the Gateway's secrets runtime without replacing the plugin or
waiting for unrelated agent turns. Plugin enablement and explicit plugin reloads
still use normal lifecycle settlement.

With no explicit search provider, credential auto-detection considers DeepSeek
after Parallel (order 80), before configured endpoint providers. Select
`provider: "deepseek"` to prevent automatic fallback to another search service.

Search always calls `https://api.deepseek.com/v1/tools/search`; a configured chat
base URL does not redirect search to a proxy. When chat uses a proxy, store the
proxy key in a DeepSeek auth profile or in `models.providers.deepseek.apiKey`
with `auth: "api-key"` (otherwise DeepSeek auth profiles and `DEEPSEEK_API_KEY`
take precedence over the config key), and give search a DeepSeek key through the
plugin search key or `DEEPSEEK_API_KEY`. A proxy that forwards a DeepSeek key
also needs that key set for search.

### Queries and results

- `query`: 1–128 Unicode characters. Oversized queries are rejected, never truncated.
- `count`: 1–10 results, defaulting to `tools.web.search.maxResults` or 5.
- Use query operators such as `site:`, `-site:`, `lang:`, `after:`, `before:`, and
  quoted phrases directly in `query`. Separate structured filter parameters are
  not supported and return an error rather than being ignored.
- Results contain titles, URLs, model-oriented summaries (falling back to short
  snippets), publication dates, and site names. Core validates URLs/dates and
  wraps returned prose as untrusted web content. Full page content is not requested.

```javascript
await web_search({
  query: "OpenClaw site:github.com lang:en after:2026-10-01",
  count: 5,
});
```

Search uses the shared timeout and cache settings. Cached results are separated
by query, result count, and credential. Errors are not cached or automatically
retried by the DeepSeek adapter.

DeepSeek documents separate per-account limits of 100 search requests and 25 fetch
requests per second. Search has a
price of $0.75 per 1,000 successful non-empty search requests. Empty results and
failed requests are not billed. See [DeepSeek Search & Fetch](https://api-docs.deepseek.com/guides/search/)
for current pricing and account limits. This plugin integration adds search only;
`web_fetch` continues to use its existing local extraction and configured fallbacks.
