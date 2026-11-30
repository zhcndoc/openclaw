---
summary: "在OpenClaw中使用MiniMax模型"
read_when:
  - "您想要 OpenClaw 中的 MiniMax 模型"
  - "你需要 MiniMax 的设置指南"
title: "MiniMax"
---

捆绑的 `minimax` 插件注册了两个聊天提供程序以及六种功能：图像生成、音乐生成、视频生成、图像理解、语音 （T2A v2） 和网络搜索。

| 提供商 ID      | 认证    | 功能                                                                                        |
| ---------------- | ------- | --------------------------------------------------------------------------------------------------- |
| `minimax`        | API 密钥 | 文本、图像生成、音乐生成、视频生成、图像理解、语音、网页搜索 |
| `minimax-portal` | OAuth   | 文本、图像生成、音乐生成、视频生成、图像理解、语音             |

<Tip>
MiniMax 编码计划的推荐链接（10% 折扣）：[MiniMax 编码 Plan](https://platform.minimax.io/subscribe/coding-plan?code=DbXJTRClnb&source=link)
</Tip>

## <a id="built-in-catalog"></a> 内置目录

| 模型                        | 类型             | 描述                               |
| ---------------------------- | ---------------- | ------------------------------------------ |
| `MiniMax-M3`                 | 聊天（推理） | 默认托管推理模型            |
| `MiniMax-M3.1-Flash`         | Chat (reasoning) | Adjustable effort, 1M context              |
| `MiniMax-M3.1-Flash-Preview` | Chat (reasoning) | Legacy Preview id for saved configurations |
| `MiniMax-VL-01`              | 视觉           | 图像理解模型                 |
| `image-01`                   | 图像生成 | 文本生成图像和图像到图像编辑  |
| `MiniMax-H3-Image`           | Image generation | Text-to-image and multi-image editing      |
| `MiniMax-H3-Image-Highspeed` | Image generation | Faster H3 tier with the same parameters    |
| `music-2.6`                  | 音乐生成 | 默认音乐模型                       |
| `MiniMax-Hailuo-2.3`         | 视频生成 | 文本生成视频和图像生成视频流程    |

模型参考遵循验证路径：`minimax/<model>` 用于 API-key 设置，`minimax-portal/<model>` 用于 OAuth 设置。

`MiniMax-M3.1-Flash` supports text and image input with a 1,000,000-token context window. It is available with pay-as-you-go API keys as well as Token Plan and MiniMax Code. Its bundled cost fields use MiniMax's published per-token pricing: $0.15 input, $0.60 output, and $0.015 cache read per 1M tokens. `MiniMax-M3` remains the default model.

`MiniMax-M3.1-Flash-Preview` remains recognized for saved configurations, with the same M3.1 capabilities and effort handling. Its legacy Token Plan cost fields remain zero because no per-token Preview pricing was published; this does not mean the service is free. Provider-side availability of the Preview id can change; select `MiniMax-M3.1-Flash` for new configurations.

MiniMax M3 and M3.1 Flash are preferred [Code Mode](/tools/code-mode) models on both API-key and OAuth routes. With no global Code Mode setting, the automatic tier can engage it; explicit agent or model settings still take precedence.

## <a id="getting-started"></a> 入门

<Tabs>
  <Tab id="oauth-coding-plan" title="OAuth（编码计划）">
    **最适合：** 通过 OAuth 使用 MiniMax 编码计划快速设置，无需 API 密钥。

    <Tabs>
      <Tab id="international" title="国际">
        <Steps>
          <Step id="run-onboarding" title="运行入门引导培训">
            ```bash
            openclaw onboard --auth-choice minimax-global-oauth
            ```

            结果提供程序基础 URL：`api.minimax.io`。
          </Step>
          <Step id="verify-the-model-is-available" title="验证模型是否可用">
            ```bash
            openclaw models list --provider minimax-portal
            ```
          </Step>
        </Steps>
      </Tab>
      <Tab id="china" title="中国">
        <Steps>
          <Step id="run-onboarding-1" title="运行入门引导培训">
            ```bash
            openclaw onboard --auth-choice minimax-cn-oauth
            ```

            结果提供程序基础 URL：`api.minimaxi.com`。
          </Step>
          <Step id="verify-the-model-is-available-1" title="验证模型是否可用">
            ```bash
            openclaw models list --provider minimax-portal
            ```
          </Step>
        </Steps>
      </Tab>
    </Tabs>

    <Note>
    OAuth 设置使用 `minimax-portal` 提供程序 id。模型引用遵循 `minimax-portal/MiniMax-M3` 这种形式。
    </Note>

    OpenClaw 在颁发它们的区域 MiniMax 帐户端点处刷新过期的 OAuth 访问令牌。当保存的登录早于刷新支持（它不记录其区域）或 `models.providers.minimax-portal.baseUrl` 现在指向其他区域时，它会拒绝刷新，并要求您再次运行 `openclaw models auth login --provider minimax-portal`。

  </Tab>

  <Tab id="api-key" title="API 密钥">
    **最适合：** 托管 MiniMax 与 Anthropic- 兼容的 API。

    <Tabs>
      <Tab id="international-2" title="国际">
        <Steps>
          <Step id="run-onboarding-2" title="运行入门引导培训">
            ```bash
            openclaw onboard --auth-choice minimax-global-api
            ```

            这会将 `api.minimax.io` 配置为基础 URL。
          </Step>
          <Step id="verify-the-model-is-available-2" title="验证模型是否可用">
            ```bash
            openclaw models list --provider minimax
            ```
          </Step>
        </Steps>
      </Tab>
      <Tab id="china-2" title="中国">
        <Steps>
          <Step id="run-onboarding-3" title="运行入门引导培训">
            ```bash
            openclaw onboard --auth-choice minimax-cn-api
            ```

            这会将 `api.minimaxi.com` 配置为基础 URL。
          </Step>
          <Step id="verify-the-model-is-available-3" title="验证模型是否可用">
            ```bash
            openclaw models list --provider minimax
            ```
          </Step>
        </Steps>
      </Tab>
    </Tabs>

    ### <a id="config-example"></a> 配置示例

    ```json5
    {
      env: { vars: { MINIMAX_API_KEY: "sk-..." } },
      agents: { defaults: { model: { primary: "minimax/MiniMax-M3" } } },
      models: {
        mode: "merge",
        providers: {
          minimax: {
            baseUrl: "https://api.minimax.io/anthropic",
            apiKey: "${MINIMAX_API_KEY}",
            api: "anthropic-messages",
            models: [
              {
                id: "MiniMax-M3",
                name: "MiniMax M3",
                reasoning: true,
                input: ["text", "image"],
                compat: { codeMode: "preferred" },
                cost: { input: 0.6, output: 2.4, cacheRead: 0.12, cacheWrite: 0 },
                contextWindow: 1000000,
                maxTokens: 131072,
              },
            ],
          },
        },
      },
    }
    ```

    <Warning>
    MiniMax M2.x can emit `reasoning_content` in OpenAI-style streaming deltas on the Anthropic-compatible path, which can expose reasoning in visible output. OpenClaw sends `thinking: { type: "disabled" }` by default when the payload has no `thinking` field, but [MiniMax documents that M2.x accepts and ignores this setting](https://platform.minimax.io/docs/api-reference/text-anthropic-api#thinking-control). The `off` default does not guarantee that upstream reasoning or reasoning output is suppressed. See [Thinking defaults](/providers/minimax#advanced-configuration) below for model-specific behavior.
    </Warning>

    <Note>
    API-key 设置使用 `minimax` 提供商 ID。模型参考采用 `minimax/MiniMax-M3` 形式。
    </Note>

  </Tab>
</Tabs>

## <a id="configure-via-openclaw-configure"></a> 通过 `openclaw configure` 配置

<Steps>
  <Step id="launch-the-wizard" title="启动向导">
    ```bash
    openclaw configure
    ```
  </Step>
  <Step id="select-model%2Fauth" title="选择Model/auth">
    从菜单中选择 **Model/auth**。
  </Step>
  <Step id="choose-a-minimax-auth-option" title="选择 MiniMax 身份验证选项">
    | 认证选项            | 描述                        |
    | ----------------------- | ----------------------------------- |
    | `minimax-global-oauth` | 国际 OAuth（Coding Plan）  |
    | `minimax-cn-oauth`     | 中国 OAuth（Coding Plan）          |
    | `minimax-global-api`   | 国际 API 密钥              |
    | `minimax-cn-api`       | 中国 API 密钥                      |
  </Step>
  <Step id="pick-your-default-model" title="选择您的默认模型">
    按提示选择你的默认模型。
  </Step>
</Steps>

## <a id="capabilities"></a> 功能

### <a id="image-generation"></a> 图像生成

The MiniMax plugin registers `image-01`, `MiniMax-H3-Image` and `MiniMax-H3-Image-Highspeed` for the `image_generate` tool on both `minimax` and `minimax-portal`, reusing the same `MINIMAX_API_KEY` or OAuth auth as the text models.

- `image-01`: `/v1/image_generation`, up to 9 output images, 1 reference image per edit, aspect ratios `1:1`, `16:9`, `4:3`, `3:2`, `2:3`, `3:4`, `9:16`, `21:9`
- H3 models: `/v1/images/generations` and `/v1/images/edits`, up to 16 reference images, any aspect ratio from `1:3` to `3:1`, and `resolution` `1K`, `2K` or `4K` (default `4K`, sent as MiniMax `area`)
- H3 requests without a configured timeout wait up to 610 seconds, because a 4K image can take minutes

```json5
{
  agents: {
    defaults: {
      mediaModels: { image: { primary: "minimax/MiniMax-H3-Image" } },
    },
  },
}
```

Image generation always uses MiniMax's dedicated image endpoints (`/v1/image_generation` for `image-01`, `/v1/images/generations` and `/v1/images/edits` for `MiniMax-H3-Image`) and ignores `models.providers.minimax.baseUrl`, since that field configures the chat/Anthropic-compatible base URL instead. Set `MINIMAX_API_HOST=https://api.minimaxi.com` to route image generation through the CN endpoint; the default global endpoint is `https://api.minimax.io`.

<Note>
有关共享工具参数、提供程序选择和故障转移行为，请参阅 [Image Generation](/tools/image-generation)。
</Note>

### <a id="text-to-speech"></a> 文本转语音

内置的 `minimax` 插件将 MiniMax T2A v2 注册为 `tts` 的语音提供程序。

- 默认 TTS 模型：`speech-2.8-hd`
- 默认语音：`English_expressive_narrator`
- 捆绑模型 ID：`speech-2.8-hd`、`speech-2.8-turbo`、`speech-2.6-hd`、`speech-2.6-turbo`、`speech-02-hd`、`speech-02-turbo`、`speech-01-hd`、`speech-01-turbo`
- Auth 解析顺序：`tts.providers.minimax.apiKey`，然后是 `minimax-portal` OAuth/token 身份验证配置文件，然后是令牌计划环境密钥（`MINIMAX_OAUTH_TOKEN`、`MINIMAX_CODE_PLAN_KEY`、`MINIMAX_CODING_API_KEY`），然后是 `MINIMAX_API_KEY`
- 如果没有配置TTS主机，则OpenClaw重用配置的`minimax-portal` OAuth主机，并剥离Anthropic-兼容的路径后缀，例如`/anthropic`
- 普通音频附件保留在MP3。语音注释目标（Feishu、Telegram 以及请求语音注释兼容附件的其他通道）从 MiniMax MP3 转码为带有 `ffmpeg` 的 48kHz Opus，因为 e.g. Feishu/Lark 文件 API 仅接受 `file_type: "opus"` 本机音频消息
- MiniMax T2A 接受小数形式的 `speed` 和 `vol`，但 `pitch` 会以整数形式发送；OpenClaw 会在 API 请求前截断小数形式的 `pitch` 值

| 设置                         | 环境变量                | 默认值                       | 描述                      |
| ------------------------------- | ---------------------- | ----------------------------- | -------------------------------- |
| `tts.providers.minimax.baseUrl` | `MINIMAX_API_HOST`     | `https://api.minimax.io`      | MiniMax T2A API 主机。            |
| `tts.providers.minimax.model`   | `MINIMAX_TTS_MODEL`    | `speech-2.8-hd`               | TTS 模型 ID。                    |
| `tts.providers.minimax.voiceId` | `MINIMAX_TTS_VOICE_ID` | `English_expressive_narrator` | 用于语音输出的语音 ID。 |
| `tts.providers.minimax.speed`   |                        | `1.0`                         | 播放速度，`0.5..2.0`。      |
| `tts.providers.minimax.vol`     |                        | `1.0`                         | 音量，`(0, 10]`。               |
| `tts.providers.minimax.pitch`   |                        | `0`                           | 整数音高偏移，`-12..12`。  |

### <a id="music-generation"></a> 音乐生成

内置的 MiniMax 插件通过共享的 `music_generate` 工具在 `minimax` 和 `minimax-portal` 上注册音乐生成。

Music and video generation use the origin of the selected provider's `baseUrl`, dropping chat path suffixes such as `/anthropic`. An omitted or blank URL uses `https://api.minimax.io`; an invalid nonempty URL fails before a request is sent instead of silently switching hosts.

- 默认音乐模型：`minimax/music-2.6`（OAuth：`minimax-portal/music-2.6`）
- 还支持 `music-2.6-free`、`music-cover` 和 `music-cover-free`
- 提示控制：`lyrics`、`instrumental`
- 输出格式：`mp3`
- Session-backed 通过共享 task/status 流运行分离，包括 `action: "status"`

```json5
{
  agents: {
    defaults: {
      mediaModels: { music: { primary: "minimax/music-2.6" } },
    },
  },
}
```

<Note>
有关共享工具参数、提供程序选择和故障转移行为，请参阅 [Music Generation](/tools/music-generation)。
</Note>

### <a id="video-generation"></a> 视频生成

内置的 MiniMax 插件通过共享的 `video_generate` 工具在 `minimax` 和 `minimax-portal` 上注册视频生成功能。

- 默认视频模型：`minimax/MiniMax-Hailuo-2.3`（OAuth：`minimax-portal/MiniMax-Hailuo-2.3`）
- 还支持 `MiniMax-Hailuo-2.3-Fast`、`MiniMax-Hailuo-02`、`I2V-01-Director`、`I2V-01-live` 和 `I2V-01`
- 模式：文生视频和单图参考流程
- 支持 `resolution`（Hailuo 2.3/02 模型上为 `768P` 或 `1080P`）；不支持 `aspectRatio`，会被忽略

```json5
{
  agents: {
    defaults: {
      mediaModels: { video: { primary: "minimax/MiniMax-Hailuo-2.3" } },
    },
  },
}
```

<Note>
有关共享工具参数、提供程序选择和故障转移行为，请参阅 [Video Generation](/tools/video-generation)。
</Note>

### <a id="image-understanding"></a> 图像理解

MiniMax 插件将图像理解与文本目录分开注册：

| 提供商 ID      | 默认图像模型 | PDF 文本提取 |
| ---------------- | ------------------- | ------------------- |
| `minimax`        | `MiniMax-VL-01`     | `MiniMax-M3`        |
| `minimax-portal` | `MiniMax-VL-01`     | `MiniMax-M3`        |

That is why automatic media routing can use MiniMax image understanding even when the bundled text-provider catalog also includes M3 image-capable chat refs. PDF understanding uses `MiniMax-M3` for text extraction only; MiniMax does not register a PDF-to-image conversion path.

### <a id="web-search"></a> 网页搜索

MiniMax 插件还通过 MiniMax 代币计划搜索 API （`/v1/coding_plan/search`） 注册 `web_search`。

- 提供商 ID：`minimax`
- 结构化结果：标题、URL、摘要、相关查询
- 首选环境变量：`MINIMAX_CODE_PLAN_KEY`
- 接受的环境变量别名：`MINIMAX_CODING_API_KEY`、`MINIMAX_OAUTH_TOKEN`
- 兼容性回退：当 `MINIMAX_API_KEY` 已经指向 Token Plan 凭据时使用它
- 区域重用：`plugins.entries.minimax.config.webSearch.region`、`MINIMAX_API_HOST`、MiniMax 提供程序基本 URL
- 搜索保留在提供商 ID `minimax` 上； OAuth CN/global 设置可以通过 `models.providers.minimax-portal.baseUrl` 间接引导区域，并可以通过 `MINIMAX_OAUTH_TOKEN` 提供承载身份验证

配置位于 `plugins.entries.minimax.config.webSearch.*` 下。

<Note>
有关完整的 Web 搜索配置和用法，请参阅 [MiniMax Search](/tools/minimax-search)。
</Note>

## <a id="advanced-configuration"></a> 高级配置

<AccordionGroup>
  <Accordion id="configuration-options" title="配置选项">
    | 选项 | 描述 |
    | --- | --- |
    | `models.providers.minimax.baseUrl` | 优先使用 `https://api.minimax.io/anthropic`（Anthropic-compatible）；对于 OpenAI-compatible 负载，可选用 `https://api.minimax.io/v1` |
    | `models.providers.minimax.api` | 优先使用 `anthropic-messages`；对于 OpenAI-compatible 负载，可选用 `openai-completions` |
    | `models.providers.minimax.apiKey` | MiniMax API 密钥（`MINIMAX_API_KEY`） |
    | `models.providers.minimax.models` | 定义 `id`、`name`、`reasoning`、`contextWindow`、`maxTokens`、`cost` |
    | `agents.defaults.models` | 每个模型的别名、参数和元数据 |
    | `agents.defaults.modelPolicy.allow` | 可选的显式模型允许列表 |
    | `models.mode` | 如果希望将 MiniMax 添加到内置模型旁边，请保留 `merge` |
  </Accordion>

  <Accordion id="thinking-defaults" title="思维默认">
    On `api: "anthropic-messages"` for `minimax` and `minimax-portal`, OpenClaw injects `thinking: { type: "disabled" }` for MiniMax M2.x models when the payload has no `thinking` field. This sets the outbound request only; it does not filter response reasoning. [MiniMax's Thinking Control table](https://platform.minimax.io/docs/api-reference/text-anthropic-api#thinking-control) says M2.x accepts but ignores `disabled` and keeps thinking enabled. The M2.x `off` default is an OpenClaw request-level setting, so upstream reasoning, reasoning tokens, and `reasoning_content` output may still occur.

    MiniMax-M3 是豁免的：当思考被禁用时，M3 返回一个带有 `stop_reason: "end_turn"` 的空 `content` 数组，因此 OpenClaw 删除了 M3 的隐式禁用默认值，并且当设置思考级别时，强制改为 `thinking: { type: "adaptive" }`。

    `MiniMax-M3.1-Flash` and the legacy `MiniMax-M3.1-Flash-Preview` id require adaptive thinking. OpenClaw sends the selected level as `output_config.effort`; `/think low` through `/think max` select their five supported efforts. The default is `max`, and `off` is not offered because MiniMax rejects disabled thinking with HTTP 400. See [MiniMax's Anthropic API contract](https://platform.minimax.io/docs/api-reference/text-anthropic-api).

    每个模型系列可用的 thinking 级别：

    | 模型系列   | 级别                                   | 默认值    |
    | -------------- | ----------------------------------------- | ---------- |
    | `MiniMax-M3`   | `off`, `adaptive`                        | `adaptive` |
    | `MiniMax-M3.1-Flash` | `low`, `medium`, `high`, `xhigh`, `max` | `max` |
    | `MiniMax-M2.x` | `off`, `minimal`, `low`, `medium`, `high` | `off`      |

  </Accordion>

  <Accordion id="fast-mode" title="快速模式">
    `/fast on` 或 `params.fastMode: true` 在 Anthropic- 兼容流路径（`api: "anthropic-messages"`、提供者 `minimax` 或 `minimax-portal`）上将 `MiniMax-M2.7` 重写为 `MiniMax-M2.7-highspeed`。
  </Accordion>

  <Accordion id="fallback-example" title="回退示例">
    **Best for:** keep your strongest latest-generation model as primary, fail over to MiniMax M3. Example below uses Opus as a concrete primary; swap to your preferred latest-gen primary model.

    ```json5
    {
      env: { vars: { MINIMAX_API_KEY: "sk-..." } },
      agents: {
        defaults: {
          models: {
            "anthropic/claude-opus-4-6": { alias: "primary" },
            "minimax/MiniMax-M3": { alias: "minimax" },
          },
          model: {
            primary: "anthropic/claude-opus-4-6",
            fallbacks: ["minimax/MiniMax-M3"],
          },
        },
      },
    }
    ```

  </Accordion>

  <Accordion id="coding-plan-usage-details" title="编码计划使用详情">
    - Coding Plan 使用 API：`https://api.minimaxi.com/v1/token_plan/remains` 或 `https://api.minimax.io/v1/token_plan/remains`（需要 coding plan key）。
    - 配置时，Usage 轮询从 `models.providers.minimax-portal.baseUrl` 或 `models.providers.minimax.baseUrl` 派生主机，因此使用 `https://api.minimax.io/anthropic` 的全局设置轮询 `api.minimax.io`。缺少或格式错误的基本 URL 会保留 CN 后备兼容性。
    - OpenClaw 会将 MiniMax coding-plan 用量规范化为与其他提供商相同的 `% left` 显示。MiniMax 原始的 `usage_percent`／`usagePercent` 字段表示剩余额度，而不是已消耗额度，因此 OpenClaw 会对其取反。若存在按数量统计的字段，则以其为准。
    - 当 API 返回 `model_remains` 时，OpenClaw 会优先选择 chat-model 条目，在需要时从 `start_time`／`end_time` 推导窗口标签，并将所选模型名称包含在计划标签中，以便更容易区分 coding-plan 窗口。
    - 使用快照会将 `minimax`、`minimax-cn`、`minimax-portal` 和 `minimax-portal-cn` 视为同一个 MiniMax 配额面，并且优先使用已存储的 MiniMax OAuth，然后再回退到 Coding Plan key 环境变量。

  </Accordion>
</AccordionGroup>

## <a id="notes"></a> 说明

- Default chat model: `MiniMax-M3`. Alternate chat model: `MiniMax-M3.1-Flash`. MiniMax retired the M2 generation (M2 through M2.7); requests to those ids return 404, and OpenClaw no longer lists them even though MiniMax's `/models` still does
- 图像理解使用插件拥有的 `MiniMax-VL-01` 媒体提供商
- 如果你需要精确的成本跟踪，请在 `models.json` 中更新定价值
- 使用 `openclaw models list` 确认当前提供商 id，然后使用 `openclaw models set minimax/MiniMax-M3` 或 `openclaw models set minimax-portal/MiniMax-M3` 切换

<Note>
有关提供商规则，请参见 [Model providers](/concepts/model-providers)。
</Note>

## <a id="troubleshooting"></a> 故障排查

<AccordionGroup>
  <Accordion id="unknown-model-minimax-minimax-m3" title='“未知模型：minimax/MiniMax-M3”'>
    这通常意味着 **MiniMax provider 未配置**（未找到匹配的 provider 条目，并且未找到 MiniMax auth profile/env key）。可通过以下方式修复：

    - 运行 `openclaw configure` 并选择 **MiniMax** 认证选项，或
    - 手动添加匹配的 `models.providers.minimax` 或 `models.providers.minimax-portal` 配置块，或
    - 设置 `MINIMAX_API_KEY`、`MINIMAX_OAUTH_TOKEN`，或者设置一个 MiniMax 认证 profile，以便注入匹配的 provider。

    请确保模型 id **区分大小写**：

    - API-key path: `minimax/MiniMax-M3` or `minimax/MiniMax-M3.1-Flash`
    - OAuth path: `minimax-portal/MiniMax-M3` or `minimax-portal/MiniMax-M3.1-Flash`

    然后重新检查：

    ```bash
    openclaw models list
    ```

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
  <Card title="图像生成" href="/tools/image-generation" icon="image">
    共享图像工具参数和提供商选择。
  </Card>
  <Card title="音乐生成" href="/tools/music-generation" icon="music">
    共享音乐工具参数和提供商选择。
  </Card>
  <Card title="视频生成" href="/tools/video-generation" icon="video">
    共享视频工具参数和提供商选择。
  </Card>
  <Card title="MiniMax 搜索" href="/tools/minimax-search" icon="magnifying-glass">
    通过 MiniMax Token Plan 进行 Web 搜索配置。
  </Card>
  <Card title="故障排查" href="/help/troubleshooting" icon="wrench">
    常规故障排查和 FAQ。
  </Card>
</CardGroup>
