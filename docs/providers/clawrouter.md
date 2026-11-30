---
summary: "通过 ClawRouter 路由凭证作用域模型，并展示托管配额"
title: "ClawRouter"
read_when:
  - "你希望为多个模型提供方使用一个托管密钥"
  - "你需要在 OpenClaw 中进行 ClawRouter 模型发现或配额报告"
---

ClawRouter 为 OpenClaw 提供一个面向多家上游模型提供方的策略作用域密钥。随附的 `clawrouter` 插件只会发现该密钥允许使用的模型，将每个模型通过其声明的协议进行路由，并在 OpenClaw 的使用界面上报告该密钥的预算和汇总使用情况。

上游凭证和特定于提供商的转发保留在 ClawRouter 中，因此您无需在 OpenClaw 主机上安装或验证每个上游提供商插件。该插件与 OpenClaw （`enabledByDefault: true`） 捆绑在一起；您只需要一个已颁发的 ClawRouter 密钥。

| 属性      | 值                                    |
| ------------- | ---------------------------------------- |
| 提供者      | `clawrouter`                             |
| 插件        | 捆绑（包含在 OpenClaw 中）           |
| 认证          | `CLAWROUTER_API_KEY`                     |
| 默认 URL   | `https://clawrouter.openclaw.ai`         |
| 模型目录 | 通过 `/v1/catalog` 进行凭证作用域控制      |
| 配额        | 通过 `/v1/usage` 提供每月预算和使用情况 |

## <a id="getting-started"></a> 入门

<Steps>
  <Step id="get-a-scoped-credential" title="获取范围凭证">
    向您的 ClawRouter 管理员索取 ClawRouter 密钥，其策略包括您应使用的提供商、模型和每月预算。 ClawRouter 密钥在发布时会显示一次。
  </Step>
  <Step id="configure-openclaw" title="配置OpenClaw">
    ```bash
    export CLAWROUTER_API_KEY="..."
    openclaw onboard --auth-choice clawrouter-api-key
    openclaw plugins enable clawrouter
    ```

    `clawrouter` is bundled and enabled by default. If your configuration sets
    `plugins.allow`, add `clawrouter` to that list before enabling it. For a
    custom deployment, set `models.providers.clawrouter.baseUrl` to the
    ClawRouter origin; the default is `https://clawrouter.openclaw.ai`.
    Live and retained model catalogs must come from that configured origin.
    Static capability declarations remain scoped to their declared endpoints.

  </Step>
  <Step id="list-granted-models" title="列出授权模型">
    ```bash
    openclaw models list --all --provider clawrouter
    ```

    完全按照所示使用返回的模型引用。它们保留上游命名空间，例如 `clawrouter/openai/gpt-5.5`、`clawrouter/anthropic/claude-sonnet-4-6` 或 `clawrouter/google/gemini-3.5-flash`。如果配置了 `agents.defaults.modelPolicy.allow`，请将每个选定的 ClawRouter 引用添加到其中。

  </Step>
  <Step id="select-a-model" title="选择模型">
    ```bash
    openclaw models set clawrouter/<provider>/<model>
    ```

    你也可以在单次运行中通过 `openclaw agent --model clawrouter/<provider>/<model> --message "..."` 选择一个返回的模型。

  </Step>
</Steps>

## Bedrock Converse

The exact `aws-bedrock/amazon.nova-lite-v1:0` row can use the native Bedrock
ConverseStream SDK when a current proxy-key catalog grants `llm.chat` and the
`aws_bedrock.converse_stream` → `aws_bedrock.converse_eventstream` operation.
This requires qualified router runtime support and an explicit model declaration;
client support alone does not activate an offer or prove live AWS entitlement.
Claude models, regional aliases and inference profiles do not inherit this qualification.

Native transport uses `/v1/native/aws-bedrock/model/<encoded-model>/converse-stream`.
Manifest transport uses its declared `/v1/proxy/aws-bedrock/<endpoint>` and wraps
the **final AWS-serialized JSON** in `{ method, pathParams: { model }, query, body }`.
The selected model owns the path. The SDK retains native message, tool and image
serialization and EventStream decoding. The client accepts a complete bounded
response; this is not an incremental-delivery guarantee.

Both transports use only the selected ClawRouter key, recheck its fresh catalog,
honor caller cancellation and disable SDK retries. AWS environment credentials,
profiles and `AWS_BEDROCK_SKIP_AUTH` cannot change proxy authentication or destination.
Direct Amazon Bedrock configuration keeps its existing behavior.

## Vercel native Messages

The frozen `vercel-ai-gateway/anthropic/claude-sonnet-4.6` row uses OpenClaw's
native Anthropic SDK and replay handling when the current key's catalog grants
the exact native Messages offer. A simultaneous Chat offer does not change that
model's protocol. Other rows and mixed providers keep their existing selection behavior.

This requires a deployment that advertises
`POST /v1/native/vercel-ai-gateway/v1/messages` with matching
`anthropic.messages` request and response formats. The SDK base is
`/v1/native/vercel-ai-gateway`; it appends `/v1/messages`. The router must map
that public path to upstream `/messages` under its configured Vercel `/v1` base.
The older public `/messages` route is not SDK-compatible and is not substituted.
The [published path-mapping contract](https://github.com/openclaw/clawrouter/pull/583)
does not activate this provider declaration by itself.

Only the ClawRouter credential is used. For this model, missing or ineligible
native offers, mismatched upstream identities and unsupported formats do not
fall back to Chat or local Anthropic/Vercel credentials. This client support does not establish live
Vercel entitlement or an upstream tariff.

## Utility model

When `agents.defaults.utilityModel` is unset, a ClawRouter primary model uses a
small model from the same vendor for short internal tasks such as titles,
progress narration, Activity recaps, Side chat, and composer predictions:

| Primary model vendor       | Automatic utility model                 |
| -------------------------- | --------------------------------------- |
| `clawrouter/openai/...`    | `clawrouter/openai/gpt-6-luna`          |
| `clawrouter/anthropic/...` | `clawrouter/anthropic/claude-haiku-5-5` |

OpenClaw selects it only when your key's model catalog lists it. Other vendors,
and keys without that grant, keep the behavior of having no automatic utility
model. GPT-6 Luna is text-only through ClawRouter, so Side chat questions with
images need an image-capable `utilityModel`. An explicit `utilityModel`, or
`""` to disable utility routing, always wins.

## <a id="decision-models"></a> 决策模型

Native Decisions requires both ClawRouter service support and an eligible router
key. **Hosted availability:** as of October 20, 2026, native Decisions is not
generally available on the hosted ClawRouter service.
[Service support](https://github.com/openclaw/clawrouter/pull/277) is still pending;
the bundled OpenClaw adapter does not enable it by itself.

The following example is conditional: use it only after your ClawRouter
administrator confirms that your deployment and key support the native Decisions
route. This applies to compatible self-hosted deployments and future hosted
availability. Select Luna independently of the conversational model:

```json5
{
  agents: {
    defaults: { decisionModel: "clawrouter/openai/gpt-6-luna" },
    entries: {
      support: { decisionModel: "clawrouter/openai/gpt-6-luna" },
      quiet: { decisionModel: "" },
    },
  },
}
```

An agent override selects its own decision model; an empty string disables
that agent's decisions instead of inheriting the default. This does not change
primary, fallback, utility, thinking, or Fast settings.

The bundled `clawrouter` owner implements native OpenAI Decisions for Boolean,
choice, and score questions. Inputs are explicit text/JSON or inline PNG, JPEG,
or WebP images (up to 4 MiB). V2 batches support up to 400 questions and 255 choice
alternatives. Legacy V1 callers retain the host's 256-question limit; use
`contractVersion: 2` for larger batches. Reasoning accepts only `auto` (or omission).
Provider probabilities, confidence, usage, and individual refusals remain typed; there is no chat/JSON
fallback, invented probability, or ambient conversation history.

Static decision catalog support is **not a key grant**. Each evaluation checks
the effective ClawRouter endpoint's `/v1/catalog` with that call's prepared router
credential. The key must grant `openai/gpt-6-luna` with `llm.decisions` and the
native OpenAI Decisions route. Inference then posts to
`/v1/native/openai/v1/decisions` using upstream model `gpt-6-luna` and the same
prepared auth/transport. No upstream OpenAI key is looked up on the host.
A deployment without that native service route or key grant cannot evaluate
these decisions; its existing chat access is not substituted. SystemOne and
SubQ protocols are not implemented by this adapter.

The typed-only declaration stays out of conversational model selection unless
live chat discovery independently grants that model. For custom deployments,
implicit native inventory is endpoint-scoped: explicitly author the Luna model
row under `models.providers.clawrouter.models` with `api: "openai-responses"`;
this still does not bypass the per-call key grant check.

See [Decision models](/concepts/decision-models) for the shared API and selector
semantics.

## Text embeddings for memory

ClawRouter text embeddings use OpenClaw's existing OpenAI-compatible embedding
bridge, not a separate ClawRouter embedding adapter. Your key must grant the
embedding model and your ClawRouter deployment must serve `POST /v1/embeddings`.
An embedding-only model does not need to appear in the conversational model list.
OpenClaw does not currently have an embedding model-picker catalog kind, so
`models list` is not an embedding inventory or a grant check.

Merge these settings into your existing configuration; keep your conversational
models, auth bindings, and primary/fallback model settings. Use the API base ending
in `/v1` (the conversational ClawRouter plugin accepts this form too):

```json5
{
  models: {
    providers: {
      clawrouter: {
        baseUrl: "https://clawrouter.openclaw.ai/v1",
        apiKey: { source: "env", provider: "default", id: "CLAWROUTER_API_KEY" },
      },
    },
  },
  memory: {
    search: {
      provider: "clawrouter",
      model: "openai/text-embedding-3-large",
      fallback: "none",
      remote: { batch: { enabled: false } },
    },
  },
}
```

The bridge requires an explicit configured API key (including a SecretRef or an
existing saved-profile binding in `models.providers.clawrouter.apiKey`); it does
not automatically select a conversational auth profile. Preserve an existing
managed binding instead of replacing it with the example SecretRef. Do not use
an upstream OpenAI key. The bridge sends `openai/text-embedding-3-large` unchanged
to the configured router, not `text-embedding-3-large` to OpenAI.

Verify the configured route with the registered CLI:

```bash
openclaw infer embedding create --agent <id> \
  --model clawrouter/openai/text-embedding-3-large \
  --text "A short memory note" --json
openclaw memory status --agent <id> --deep
```

The CLI reference includes the outer provider prefix `clawrouter/`; the memory
`model` setting contains only the router's qualified model id `openai/...`.
The JSON result reports the bridge provider `openai-compatible`. This is still
ClawRouter routing; no upstream credential or alternate provider is selected.

Requests use inline `/embeddings` calls, including multiple text inputs; they do
not require ClawRouter to implement the asynchronous OpenAI `/files` or `/batches`
APIs. Leave batch API indexing disabled. If you set
`memory.search.outputDimensionality`, the bridge sends `dimensions` and rejects
vectors of any other size. Omit it for the model's native size. A forbidden or
unknown model fails with the router's HTTP error; `fallback: "none"` prevents
cross-provider recovery. These settings do not add image or audio embeddings.

See [Memory search](/concepts/memory-search) and
[embedding dimensions](/reference/memory-config#provider-specific-config).

## <a id="managed-non-interactive-deployment"></a> 托管的非交互式部署

将 ClawRouter 密钥保留在工作负载的秘密注入中，并在 `openclaw.json` 中仅存储 SecretRef。管理的字段有：

| 用途       | 配置或环境字段                                              |
| ------------- | ------------------------------------------------------------------------ |
| 路由器源 | `models.providers.clawrouter.baseUrl`                                    |
| 凭据    | `models.providers.clawrouter.apiKey` -> 环境 SecretRef                    |
| 密钥值  | 网关进程环境中的 `CLAWROUTER_API_KEY`                  |
| 默认模型 | `agents.defaults.model.primary` -> `clawrouter/<provider>/<model>`       |
| 工作负载标签  | `models.providers.clawrouter.headers.X-ClawRouter-Project-Id`（可选） |

例如，部署控制器可以负责以下 JSON5 补丁：

```json5
{
  plugins: {
    entries: { clawrouter: { enabled: true } },
  },
  models: {
    providers: {
      clawrouter: {
        baseUrl: "https://clawrouter.internal.example",
        apiKey: {
          source: "env",
          provider: "default",
          id: "CLAWROUTER_API_KEY",
        },
        headers: {
          "X-ClawRouter-Project-Id": "fakeco",
        },
      },
    },
  },
  agents: {
    defaults: {
      model: { primary: "clawrouter/openai/gpt-5.5" },
    },
  },
}
```

如果部署设置了 `plugins.allow`，请保留其现有条目并添加 `clawrouter`。无需交互式向导即可验证并应用：

```bash
openclaw config patch --file ./clawrouter.patch.json5 --dry-run --json
openclaw config patch --file ./clawrouter.patch.json5
```

试运行可以解析 SecretRef，但不会打印其值。要轮换 ClawRouter 密钥，请更新提供 `CLAWROUTER_API_KEY` 的外部 Secret 并重新启动网关工作负载，以便加载新的进程环境。配置文件和模型参考不会更改。

对于源构建的独立 Docker 网关，ClawRouter 已包含在根运行时中。仅选择需要单独打包的通道插件，例如`OPENCLAW_EXTENSIONS=clickclack`、`slack`或`msteams`；请参阅 [ 使用选定插件 ](/install/docker#source-built-images-with-selected-plugins) 构建的源镜像。 Archive/appliance 部署必须通过自己的工件管道打包相同的落地源，而不是使用 OCI 映像。

## <a id="readiness-and-live-proof"></a> 就绪性和真实验证

这些检查证明的是不同的边界；不要互相替代：

```bash
# ClawRouter process health only; no credential or upstream model is exercised.
curl -fsS https://clawrouter.internal.example/v1/health

# OpenClaw gateway startup readiness only; no model call is made.
curl -fsS http://127.0.0.1:18789/readyz

# Credential-scoped catalog discovery.
openclaw models list --all --provider clawrouter --json

# Minimal real inference test through the configured ClawRouter provider.
openclaw models status --probe --probe-provider clawrouter --probe-max-tokens 8 --json

# Workload canary using an exact granted model ref.
openclaw agent --agent main \
  --model clawrouter/openai/gpt-5.5 \
  --message "Reply exactly: CLAWROUTER_CANARY_OK" \
  --json
```

使用范围目录返回的模型，而不是盲目复制示例模型。成功的 `/readyz` 响应意味着网关可以处理请求；它没有声明 ClawRouter、ClawRouter 密钥或上游提供商已准备就绪。模型检查和代理金丝雀是推理证明。

对于实时诊断，在网关进程中启用 `OPENCLAW_DEBUG_MODEL_TRANSPORT=1`，发出金丝雀并检查网关日志。仅元数据模型传输诊断发出的线形状如下：

```text
[model-fetch] start provider=clawrouter api=openai-responses model=openai/gpt-5.5 method=POST url=https://clawrouter.internal.example/v1/responses
[model-fetch] response provider=clawrouter api=openai-responses model=openai/gpt-5.5 status=200
```

没有针对性的调试标志，启动和快速成功响应记录使用`debug`；非 2xx 响应和在 `info` 停留至少一秒的响应。请参阅 [ 模型传输诊断](/logging#targeted-model-transport-diagnostics)。

当这些标识符可用时，插件会发送有界的 `X-ClawRouter-Client`、`X-ClawRouter-Agent-Id` 和 `X-ClawRouter-Session-Id` 标头。它还将模型调用的诊断 `callId` （`<run-id>:model:<n>`） 映射到 `X-Request-ID`，因此 OpenClaw 模型调用事件可以加入到 ClawRouter 的纯元数据审计跟踪中。 128 个字符的请求 ID 预算内的值是相同的。较长的值保留 `:model:<n>` 后缀和稳定的哈希值，因此不同的调用保持有界和可连接。可以在提供程序 `headers` 映射中设置静态部署元数据（例如 `X-ClawRouter-Project-Id`）。代理和会话归因标头保留其单独的 256 个字符限制。包含 ClawRouter 的 ASCII 标识符集之外的字符的自动请求 ID 使用相同的大小限制哈希格式。显式配置的标头（包括 `X-Request-ID` 的任何大小写变体）胜过自动值。传输诊断记录路由和响应元数据；它不记录凭据、请求 ID、提示或完成情况。 ClawRouter 自己的审核事件提供所选的上游提供商和内容保留状态。

## <a id="model-discovery"></a> 模型发现

`GET /v1/catalog` returns `{ providers: [...] }`, where each provider entry
lists its own `models[]` (with upstream id, capabilities, and pricing) and its
supported request routes. Conversational inventory stays credential-scoped rather
than using a shipped fixed model list. The static Luna decision declaration above
describes protocol support only. A catalog model is advertised for chat when:

- ClawRouter 密钥的策略授予其提供者；
- 该 catalog 模型声明了受支持的 LLM 能力（`llm.responses`、`llm.chat`、`llm.messages`，或带有匹配流式路由的 `llm.stream`）；并且
- 该 provider 为下面某一种传输方式暴露了匹配的路由。

A model can declare optional `input` modalities (`["text"]` or `["text", "image"]`).
A valid declaration takes precedence over built-in modality inference: explicit
text-only models never gain image support from their names. Malformed declarations
are treated as text-only. When `input` is absent, OpenClaw retains its existing
family inference and recognizes exact known native OpenAI image-capable models;
unknown model names do not inherit image support from a new GPT generation prefix.

OpenAI Responses and Anthropic Messages rows also receive the model facts that
the bundled OpenAI and Anthropic catalogs declare for the same upstream model id
and API: the Code Mode tier (so the default `tools.codeMode: "auto"` engages for
the same models), whether the model accepts `temperature` (GPT-6 and GPT-5.6
requests drop it instead of failing upstream), and image size limits (for
example 2576 px for current Claude models). This works without enabling those
plugins. Matching is exact; unknown, renamed, or future models inherit nothing.
Reasoning efforts still come from the ClawRouter catalog. Requests to Claude with
extended thinking drop a trailing assistant prefill, as the native Anthropic
provider does.

将模型添加到受支持的 ClawRouter 提供程序不需要 OpenClaw 版本。成功的目录响应（包括空的授予模型列表）将在每个端点和已解析的凭据中重复使用一小时。普通模型列表读取服务于保留库存，而过期数据则在后台刷新。在模型中使用**Refresh**立即发现变化；显式刷新绕过响应缓存。需要新有线协议的模型首先需要插件支持。缓存库存不是授权：ClawRouter 在分派模型请求时检查当前拨款和预算。

A model's optional `displayName` is its picker label; without it, OpenClaw uses
the provider display name and catalog `id`, omitting a repeated `<provider>/`
prefix from the label (for example, `Anthropic · claude-sonnet-4-6`). The label never changes model
identity. For conversational requests, Responses and Chat Completions send the
catalog `id` unchanged; native Anthropic and Gemini routes use `upstream` at dispatch. A facade
that exposes an alias must return only safe catalog metadata, including that
alias in the required `upstream` field, and keep its private target mapping
inside the facade.

## <a id="protocol-and-provider-plugins"></a> 协议和提供方插件

ClawRouter 拥有上游凭据；其目录会告知 OpenClaw 应使用哪种传输方式，因此你无需安装每一家上游公司的认证插件。

| 目录能力 / 路由                               | OpenClaw 传输方式     |
| -------------------------------------------------------- | ---------------------- |
| `llm.responses`（OpenAI- 兼容提供商）             | `openai-responses`     |
| `llm.chat`（OpenAI- 兼容提供商）                  | `openai-completions`   |
| `llm.messages` + `anthropic.messages` 路由              | `anthropic-messages`   |
| `llm.stream` + 流式 `google.generate_content` 路由 | `google-generative-ai` |

该插件还为这些系列应用匹配的重播和工具架构策略（OpenAI/DeepSeek/Gemini/Perplexity 工具架构兼容性；本机 Anthropic 和 Google Gemini 重播策略）。 Perplexity 模型进行了严格的架构重写：`patternProperties` 和 `additionalProperties` 被删除，每个对象架构都声明 `properties`，因为 Perplexity 拒绝没有它们的工具架构。仅公开不受支持的请求格式的目录提供程序故意不作为 OpenClaw 文本模型进行广告。将这些提供者标准化为 ClawRouter 中受支持的合约之一，而不是发送不兼容的有效负载。

## Hosted web search

OpenClaw can use OpenAI's hosted `web_search` on a ClawRouter Responses route
only when the credential-scoped catalog explicitly advertises both support
and admission for that offer. Model names never enable hosted search.

The versioned catalog contract is:

- The OpenAI model has `nativeCapabilities.version` equal to
  `clawrouter.native-capabilities.v1`, with `web_search` in
  `nativeCapabilities.endpoints.responses.hostedTools`.
- Its eligible HTTP unified `/v1/responses` offer has
  `hostedToolAdmission.version` equal to `clawrouter.hosted-tool-admission.v1`
  and `hostedToolAdmission.web_search` equal to `admitted`.

Missing, unknown-version, or unadmitted facts keep managed search unchanged.
Disabling web search, denying `web_search` in tool policy, or selecting another
search provider also prevents hosted replacement. An admitted route declares
`{ type: "web_search" }` instead of the managed search function; returned URL
citations are visible as clickable source links.

Admission is not a guarantee that every future request fits a budget. ClawRouter
still validates current grants and pricing at dispatch. In particular, this
contract does not qualify arbitrary reasoning requests under hard-reserve
budgets, and OpenClaw does not invent a hosted-tool call cap. A deployment that
does not yet produce the versioned facts remains on managed search. If a route
rejects hosted search, OpenClaw surfaces that error rather than retrying with a
different key or silently replacing the configured search provider.

## Image generation

The bundled plugin also registers ClawRouter with the native image runtime,
`image_generate` tool, and `openclaw infer image generate` CLI. OpenAI text-only requests
use `/v1/images/generations`; requests with reference images use the JSON
`/v1/images/edits` route without changing the selected model. The ClawRouter
deployment must support the requested route. Masks, variations, and streaming
are not supported; plugin readiness alone does not establish key access.

Supported wire-model IDs are `openai/gpt-image-2.5-flare`,
`openai/gpt-image-2.5-sunburst`, and their `-2026-09-08` snapshots. These IDs are
protocol support, not grants. Text-only generation is advertised only when the
same key's live `/v1/catalog` contains its `image.generation` capability and an
eligible HTTP offer for the unified `/v1/images/generations` route. Editing
requires its own `image.edit` capability and eligible `/v1/images/edits` offer.
Each mode is listed independently; a generation grant does not enable edits.
Request-dependent affordability remains selectable; the service decides the
actual request's grant and budget. Unbounded reference-input tokens fail closed
under hard budgets unless an existing fixed tariff applies; existing soft/unmetered
policies can settle measured usage. The plugin changes neither policies nor keys. Missing, unknown, empty, or failed catalogs
never fall back to a static list or a previous successful image lookup.

There is no implicit ClawRouter image default. Select an entitled image model
explicitly; do not substitute the direct OpenAI provider's default. For example,
only if your key's image catalog grants this model:

```bash
openclaw infer image generate \
  --model clawrouter/openai/gpt-image-2.5-flare \
  --prompt "A blue square on a white background" \
  --size 1024x1024 --output-format png --output ./square.png
```

The tool sends authorized reference bytes as inline PNG, JPEG, or WebP—not file
paths, remote URLs, or file IDs. Before purchase, it enforces at most 16 references,
4 MiB decoded per image, and 8 MiB for the entire JSON request, including base64 encoding.

Generation/editing and the immediately preceding catalog check use the same resolved
ClawRouter credential, including a configured auth-profile binding. A missing
or rejected bound profile does not switch to another profile or an upstream
OpenAI key. HTTP failures preserve their status and do not retry a paid image
request. Result URLs are fetched without provider credentials, with bounded
downloads and private-network checks. Cancellation and the request deadline
cover catalog lookup, generation, and result downloads. Prompt, image-count, and
explicit size bounds come from that model’s current catalog generation limits;
unknown limits do not authorize generation.

### Native Google images

The exact `google/gemini-3.1-flash-image` and `google/gemini-3-pro-image`
identities require a fresh, same-key catalog offer from `google-gemini` with
`image.generate`, request `google.image_generate` and response `google.image`.
Native offers call `/v1/native/google-gemini/v1beta/models/{upstream}:generateContent`.
Manifest offers call the advertised `image_generate` endpoint with
`{ body, pathParams: { model: selectedUpstream } }`. No generic Chat route or
unqualified Interactions operation substitutes for this contract.

The actual image runtime shares Google's native request and image decoder with
the direct provider. It accepts a prompt and at most five inline PNG/JPEG/WebP
references, the frozen aspect ratios, and `1K`/`2K`/`4K` geometry.
One call performs one generation; a four-image output bound is not a request for
four images. Count overrides above one, HEIC/HEIF, provider-specific options,
file references and remote assets are not supported by this qualified wrapper.

Request and response JSON are each bounded to 8 MiB. Complete STOP output,
explicit supported MIME types and valid image siblings are required; up to four
outputs share a 4 MiB decoded limit. Cancellation remains active through EOF.
The client neither follows generation redirects nor repeats a paid POST.
Only the selected ClawRouter key is sent; native Google credentials and
credential-header overrides are rejected.

Catalog eligibility is required for every request; stale, foreign, revoked or
unsupported offers fail before generation. Missing pricing stays unknown.
ClawRouter's upstream-dollar hard-budget guard and explicit policy-fixed billing
remain distinct. Client support does not activate the source-owned declaration
or certify Worker integration; those require the matching runtime and snapshot.

## Native Gradium speech

ClawRouter speech can consume a qualified, model-less Gradium offer for
`gradium.speech` → `audio.binary` at `POST /api/post/speech/tts`. This requires an
active Worker implementation and an eligible offer in the selected proxy key's
current catalog. Client support alone does not activate the route.

Select Gradium in the ClawRouter speech settings, rather than inventing a model
ID or configuring a direct Gradium key:

```json5
{
  tts: {
    provider: "clawrouter",
    providers: {
      clawrouter: {
        upstreamProvider: "gradium",
        voiceId: "your-gradium-voice",
      },
    },
  },
  talk: {
    provider: "clawrouter",
    providers: {
      clawrouter: {
        upstreamProvider: "gradium",
        speakerVoiceId: "your-gradium-voice",
      },
    },
  },
}
```

Keep `models.providers.clawrouter` configured with the router base URL and proxy
credential. An explicit speech `profileId` remains bound to a ClawRouter profile.
Missing or rejected proxy credentials never fall back to `GRADIUM_API_KEY`.
Do not set a speech `model`/`modelId` or an agent `voiceModel` for this model-less
route. Speed and instruction overrides are unsupported and rejected.

Audio files use WAV and voice notes use Opus. Proxy telephony is not qualified
and fails before submission; direct Gradium telephony behavior is unchanged.
Talk voice overrides select native `voice_id`; unary requests retain
`only_audio: true` and `json_config: '{"padding_bonus":0}'`. Native and manifest
offers are supported. Each synthesis refreshes the credential-scoped catalog;
stale observations, foreign routes, unknown formats, and revoked offers fail
closed. Only HTTP 200 with WAV/`audio/wav` or Opus/`audio/ogg` is accepted.
Synthesis redirects are rejected, and complete binary reads retain the caller's
deadline and the smaller of its configured audio cap and 16 MiB. No streaming, WebSocket, or live billing
qualification is implied.

## <a id="quotas-and-usage"></a> 配额与用量

ClawRouter 的 `/v1/usage` 响应会填充标准 OpenClaw 提供方用量展示：请求、令牌和花费总计，以及在密钥有上限时的月度预算窗口。 无限额密钥仍会显示汇总用量，但不会显示百分比窗口。

配额查找使用与模型发现相同的 ClawRouter 密钥。失败的配额查找不会阻止模型执行。

使用以下命令检查实时快照：

```bash
openclaw status --usage
openclaw models status
```

同样的提供方快照也可用于聊天中的 `/status` 和 OpenClaw 的用量 UI。预算是全局策略级别的，因此其他客户端使用相同 ClawRouter 策略发出的请求可能会改变剩余百分比。

## <a id="pool-dashboard"></a> 矿池仪表板

在 Control UI 侧栏中打开 **ClawRouter** 以检查配置的密钥后面的订阅池。配置 `models.providers.clawrouter` 时，捆绑的插件会在网关启动时加载，并遵守正常的插件允许列表和启用设置。如果该条目尚不可用，则应用配置并重新启动网关。捆绑副本不需要自定义插件 UI 实验室设置。

只读页面显示策略允许的模型、每个模型的预留空间、帐户和计划详细信息、凭证状态、配额窗口（包括特定于模型的窗口）、重置时间、额外使用支出和限制以及请求、令牌和 API- 等效使用情况。 API-equivalent值描述了计量模型的使用情况；它不一定是订阅的实际账单。付费后备摘要汇总了 API-key 和环境使用通道；这些总数可以包括直接付费路由以及后备请求。选择 **Refresh** 请求新快照；该页面不轮询。缺失的上游测量结果显示为 **Not reporting**。

该页面调用插件拥有的`clawrouter.pool.get`网关方法，该方法需要`operator.read`。网关使用模型请求使用的相同凭据从配置的 ClawRouter 源请求 `/v1/pool`，因此该页面显示代理路由通过的策略池。密钥保留在网关上，并且永远不会包含在页面响应中。

Pool visibility is opt-in on the ClawRouter policy. If it is hidden, ask your
ClawRouter admin to enable pool status for that policy. A deployment without
`/v1/pool` reports that it does not provide pool status. The pool page distinguishes a
rejected key from other load failures. These states do not prevent model calls
or the existing `/v1/usage` snapshot.

## <a id="troubleshooting"></a> 故障排查

An upstream Anthropic `400` reporting `credit balance is too low` is a
ClawRouter upstream-service failure, not a rejected ClawRouter key. OpenClaw
keeps that key available to other requests and immediately tries the next configured
fallback model without retrying the depleted route. Ask the ClawRouter operator to repair the upstream account, or retry
with another available model. An explicit chat model pin still prevents silent
model switching; a cron job's own model and fallback list remain independent of
that pin. Router-key authentication failures and router budget denials retain
their normal credential cooldown behavior.

ClawRouter owns account rotation and per-model capacity, so a ClawRouter failure
classified as a rate limit or overload never puts the ClawRouter key into a local
cooldown, even with a day-long `Retry-After`. Other ClawRouter models stay
selectable, and the limited model stays eligible: a later request for it asks
ClawRouter again. A `429` that reports a billing or budget denial still cools
down the key. A rate-limit cooldown that an earlier release stored for the key
stops blocking requests after the update.

`invalid_request_error` alone does not identify the cause: Anthropic also uses it
for exhausted upstream credits. Check the bounded, credential-redacted
`providerError` in the HTTP `400` `[model-fetch]` log. Request-format failures
surface the provider's message instead of switching models; the credit-balance
exception above applies only to that specific upstream message.

| 症状                                  | 检查                                                                                                                                              |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 无 ClawRouter 模型                     | 确认该插件已启用并被 `plugins.allow` 允许，然后检查 ClawRouter 密钥是否处于活动状态并授予至少一个现成的提供程序。 |
| 缺少已配置的 ClawRouter 模型 | 检查其`/v1/catalog`能力和路由支持。不支持的运输合同被有意过滤。                                |
| 模型覆盖被策略拒绝        | 将确切的目录编号或 `clawrouter/*` 添加到 `agents.defaults.modelPolicy.allow`。                                                                |
| 目录或用途中的 `401` 或 `403`     | 重新颁发或重新调整 ClawRouter 密钥的范围； OpenClaw 不会回退到上游提供商密钥。                                                     |
| 发现后模型调用失败         | 检查 ClawRouter 中的提供程序连接和上游运行状况，然后在其就绪状态恢复后重试。                                    |
| 使用情况有总计但没有百分比       | 该政策是不计量的；添加 ClawRouter 中的每月预算以显示百分比窗口。                                                         |

## <a id="security-behavior"></a> 安全行为

- Catalog discovery is scoped to the configured ClawRouter key. Conversational inventory responses are cached by endpoint and resolved credential; changing either does not reuse the previous response. Prepared inventory and dynamic model lookup retain their own agent, workspace, and auth scopes. Decisions check the selected key’s catalog on every call.
- ClawRouter 密钥仅在请求发送时附加；它不存储在模型元数据中。
- 自动归因和请求关联值在分发前会被裁剪并拒绝控制字符。归因值上限为 256 个字符；请求 id 上限为 128 个字符。
- Model transport diagnostics contain metadata and bounded, credential-redacted HTTP `400` error details, never the ClawRouter key or model request content.
- 原生 Anthropic 和 Gemini 模型 id 仅在分发时重写为其上游 id。
- Unsupported or ungranted catalog rows are not advertised for chat. Static decision support never grants a key permission to execute.

## <a id="related"></a> 相关内容

<CardGroup cols={2}>
  <Card title="模型提供商" href="/concepts/model-providers" icon="layers">
    提供商配置和模型选择。
  </Card>
  <Card title="使用情况跟踪" href="/concepts/usage-tracking" icon="chart-line">
    OpenClaw 使用情况和状态展示。
  </Card>
</CardGroup>
