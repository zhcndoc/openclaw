---
summary: "插件内部：能力模型、所有权、契约、加载流水线和运行时辅助函数"
read_when:
  - "构建或调试原生 OpenClaw 插件时"
  - "了解插件能力模型或所有权边界时"
  - "处理插件加载流水线或注册表时"
  - "实现提供者运行时钩子或频道插件时"
title: "插件内部"
sidebarTitle: "建筑学"
---

这里是 OpenClaw 插件系统的**深度架构参考**。如需实用指南，请从下面的专题页面开始。

<CardGroup cols={2}>
  <Card title="安装和使用插件" icon="plug" href="/tools/plugin">
    用于添加、启用和排查插件的终端用户指南。
  </Card>
  <Card title="构建插件" icon="rocket" href="/plugins/building-plugins">
    使用最小可运行 manifest 的第一个插件教程。
  </Card>
  <Card title="频道插件" icon="comments" href="/plugins/sdk-channel-plugins">
    构建一个消息频道插件。
  </Card>
  <Card title="提供方插件" icon="microchip" href="/plugins/sdk-provider-plugins">
    构建一个模型提供者插件。
  </Card>
  <Card title="SDK概述" icon="book" href="/plugins/sdk-overview">
    导入映射和注册 API 参考。
  </Card>
</CardGroup>

## <a id="public-capability-model"></a> 公共能力模型

功能是 OpenClaw 内的公共 **native 插件** 模型。本机插件可以注册一种或多种功能类型：

| 能力             | 注册方法                              | 示例插件                                             |
| ---------------------- | ------------------------------------------------ | ----------------------------------------------------------- |
| 文本推理         | `api.registerProvider(...)`                      | `anthropic`, `openai`                                       |
| CLI 推理后端  | `api.registerCliBackend(...)`                    | `anthropic`, `openai`                                       |
| 嵌入             | `api.registerEmbeddingProvider(...)`             | 提供商自有的向量插件                               |
| 语音                 | `api.registerSpeechProvider(...)`                | `elevenlabs`, `microsoft`                                   |
| 实时转录 | `api.registerRealtimeTranscriptionProvider(...)` | `openai`                                                    |
| 实时语音         | `api.registerRealtimeVoiceProvider(...)`         | `google`, `openai`                                          |
| 媒体理解    | `api.registerMediaUnderstandingProvider(...)`    | `google`, `openai`                                          |
| 转录来源     | `api.registerTranscriptSourceProvider(...)`      | `discord`, `google-meet`, `teams-meetings`, `zoom-meetings` |
| 图像生成       | `api.registerImageGenerationProvider(...)`       | `fal`, `google`, `openai`                                   |
| 音乐生成       | `api.registerMusicGenerationProvider(...)`       | `fal`, `google`, `minimax`                                  |
| 视频生成       | `api.registerVideoGenerationProvider(...)`       | `fal`, `google`, `qwen`                                     |
| 网页抓取              | `api.registerWebFetchProvider(...)`              | `firecrawl`                                                 |
| 网页搜索             | `api.registerWebSearchProvider(...)`             | `brave`, `firecrawl`, `google`                              |
| 频道 / 消息传递    | `api.registerChannel(...)`                       | `matrix`, `msteams`                                         |
| 网关发现      | `api.registerGatewayDiscoveryService(...)`       | `bonjour`                                                   |
| 迁移              | `api.registerMigrationProvider(...)`             | `migrate-claude`, `migrate-hermes`                          |

<Note>
仅注册钩子的插件是 **hook-only**。具有工具、命令、后台服务或路由但没有功能的插件是 **无功能** 插件。两种模式仍然受到支持；网关发现是上面列出的显式功能。
</Note>

### <a id="external-compatibility-stance"></a> 外部兼容性立场

该功能模型现已登陆核心并由 bundled/native 插件使用，但外部插件兼容性仍然需要比“它是导出的，因此它被冻结”更严格的标准

| 插件情况                                  | 指导                                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 现有外部插件                         | 保持基于 hook 的集成可工作；这是兼容性基线。                        |
| 新 bundled/native 插件                        | 优先选择显式功能注册，而不是特定于供应商的访问或新的仅钩子设计。 |
| 采用能力注册的外部插件 | 允许，但除非文档标记为稳定，否则将能力相关的辅助表面视为会演进。 |

能力注册是预期方向。在迁移期间，旧式 hooks 仍是外部插件最安全的不破坏路径。已导出的辅助子路径并不都等价——应优先选择狭窄、文档化的契约，而不是偶然导出的辅助函数。

### <a id="plugin-shapes"></a> 插件形态

OpenClaw 会根据插件实际的注册行为（而不仅仅是静态元数据）将每个已加载插件归类为某种形态：

<AccordionGroup>
  <Accordion id="plain-capability" title="普通能力">
    注册恰好一种能力类型（例如一个仅提供者插件，如 `arcee` 或 `chutes`）。
  </Accordion>
  <Accordion id="hybrid-capability" title="混合能力">
    注册多种能力类型（例如 `openai` 同时拥有文本推理、语音、媒体理解和图像生成）。
  </Accordion>
  <Accordion id="hook-only" title="仅钩子">
    只注册 hooks（类型化或自定义），不注册能力、工具、命令或服务。
  </Accordion>
  <Accordion id="non-capability" title="无能力">
    注册工具、命令、服务或路由，但不注册能力。
  </Accordion>
</AccordionGroup>

使用 `openclaw plugins inspect <id>` 查看插件的形态和能力拆分。详情请参见 [CLI 参考](/cli/plugins#inspect)。

### <a id="compatibility-signals"></a> 兼容性信号

`openclaw doctor`、`openclaw plugins inspect <id>`、`openclaw status --all` 和 `openclaw plugins doctor` 会显示这些兼容性提示：

| Signal                                     | 含义                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| **配置有效**                           | 配置解析正常，且插件解析成功                                                                        |
| **仅 hook**（信息）                       | 插件只注册 hooks；这是一条受支持的路径，但尚未迁移到能力注册                |
| **已弃用的 memory-embedding API**（警告） | 非捆绑插件使用旧的、特定于 memory 的嵌入提供者 API，而不是 `registerEmbeddingProvider` |
| **严重错误**                             | 配置无效或插件加载失败                                                                    |

今天 advisory/warn 信号都不会破坏您的插件。这些信号也出现在 `openclaw status --all` 和 `openclaw plugins doctor` 中。

## <a id="architecture-overview"></a> 架构概览

OpenClaw 的插件系统有四层：

<Steps>
  <Step id="manifest-%2B-discovery" title="清单+发现">
    OpenClaw 会从配置路径、workspace 根目录、全局插件根目录以及捆绑插件中查找候选插件。发现流程会优先读取原生 `openclaw.plugin.json` 清单以及受支持的 bundle 清单。
  </Step>
  <Step id="enablement-%2B-validation" title="启用+验证">
    核心会决定发现的插件是启用、禁用、阻止，还是被选中用于某个独占槽位，例如 memory。
  </Step>
  <Step id="runtime-loading" title="运行时加载">
    本机 OpenClaw 插件在进程内加载并将功能注册到中央注册表中。托管实例通过 Node 加载 JavaScript 并在需要时编译 TypeScript 源。兼容的包被标准化为注册表记录，而无需导入运行时代码。
  </Step>
  <Step id="surface-consumption" title="表面消耗">
    OpenClaw 的其余部分读取注册表，以暴露工具、频道、提供者设置、hooks、HTTP 路由、CLI 命令和服务。
  </Step>
</Steps>

就插件 CLI 而言，根命令发现分为两个阶段：

- 解析时元数据来自 `registerCli(..., { descriptors: [...] })`
- 真正的插件 CLI 模块可以保持懒加载，并在首次调用时注册

这样既能将插件拥有的 CLI 代码保留在插件内部，又能让 OpenClaw 在解析前预留根命令名。

重要的设计边界是：

- manifest/config 验证应该从 **manifest/schema 元数据** 进行，而不执行插件代码
- 原生能力发现可能会加载受信任的插件入口代码，以构建一个不激活的注册表快照
- 原生运行时行为来自插件模块的 `register(api)` 路径，并且 `api.registrationMode === "full"`

该拆分允许 OpenClaw 验证配置，解释 missing/disabled 插件，并在完整运行时激活之前构建 UI/schema 提示。

回滚贡献后，失败的注册在插件诊断中仍然可见。这些记录不会进入执行范围或阻止健康的插件和核心上下文引擎准入；装载机仍然拥有其清理工作。

Runtime preparation checks pending data migrations through the shared-state read worker before registering plugins. Once checked, the process reuses that ledger result across plugin generations until a committed deferred-migration write invalidates it. Unrelated state writes do not repeat the check. Explicit artifact-preserving inspection keeps its isolated snapshot, and plugins with pending data migrations remain blocked until Doctor completes them. A plugin may separately declare explicit recovery CLI subtrees in its Doctor contract. The CLI can register those subtrees while migration withholds normal entrypoints; this never admits normal runtime code or invokes automatic recovery.

Gateway startup confirms completed plugin migrations through the admitted live database reader, so checking a small migration ledger does not copy the entire shared database. Offline Doctor inspection retains its artifact-preserving snapshots.

网关启动和重新加载屈服于插件注册之间的事件循环，以便运行状况探测和现有请求可以运行。注册顺序不变，网关仅在完整生成准备好后才发布注册表。每个插件的模块评估和`register()`保持同步；插件应该将昂贵的工作推迟到异步服务生命周期，或者在第一次异步使用时加载仅执行的模块。在准备就绪之前注册可调用的钩子，即使它们的实现是延迟加载的。

llama.cpp 插件遵循此分割进行设置、服务器管理、嵌入、图像描述和流式传输。注册会立即公开其功能并嵌入索引身份；相应的异步操作在第一次使用时加载其实现。

网络服务发现尊重精确准备的一代，包括空选择。当它覆盖选定的提供者时，它会重用普通的请求拥有的注册表；否则，空结果需要完整的检查清单清单。部分功能回调保留未声明的提供者的发现。准备好的 cron 运行和 Doctor 工具构建不会仅仅为了检查是否配置了网络搜索而再次注册相同的插件。 Doctor 将特定于提供者的模式规范化保留在其选定的工具生成之外。

### <a id="plugin-metadata-snapshot-and-lookup-table"></a> 插件元数据快照和查找表

一个 `PluginCache` 在第一个插件元数据访问时启动，包括网关启动之前的 CLI 预检，并在需要元数据和工件时逐渐填充。 Gateway 初创公司保留了该所有者并构建了其不可变的 `PluginMetadataSnapshot`。该快照包括来自所有配置的代理工作区的插件元数据，包括禁用的插件，并保留源优先级和工作区出处。它存储已安装的插件索引、清单注册表、清单诊断、所有者映射和插件 ID 规范器。包内容和延迟加载的模块导出属于同一缓存的其他类型化视图，而不是快照本身。

插件感知配置验证、启动自动启用和网关插件引导程序会使用该快照，而不是独立重建 manifest/index 元数据。 `PluginLookUpTable` 源自同一快照，并添加了当前运行时配置的启动插件计划。

Startup auto-enable also retains the snapshot's scoped managed-install facts when
reusing its manifest registry and discovery. Managed native binaries keep their
existing reference admission; unmanaged captures and metadata isolation keep their
existing policies.

在 POSIX 上，成功检查的条目打开还会将其规范路径发布到元数据缓存。对于普通元数据路径，发现会解析每个父目录一次并将其重用于非符号链接子目录。这些路径事实一直持续到所有者使元数据无效为止；符号链接保留文件系统解析，实际文件打开保留其描述符绑定的安全检查。 Windows 保留单独的路径解析，因为准入可以返回受信任的根别名而不是本机拼写。

当规则或默认值需要时，异步配置验证会请求元数据。仅核心设置不会加载插件清单；成功的 `config get` 使用插件、通道和代理配置之外的核心编辑提示，构建仅用于缺失路径诊断的 JSON 架构。代理配置使提供者模型参数架构不受插件影响。本机目录隐私首选项仍会收到其插件架构检查。

当需要元数据时，准备通过共享状态读取工作程序一起读取机器拥有的捆绑发现策略和安装的索引。元数据和所有权租赁读取仅加载其处理程序；通用命令注册表保持延迟。稍后读取会重用插件缓存，直到其所有者刷新它。私有检查快照保留自己的策略事实，而不替换实时进程缓存。

冷承诺元数据准备保留一个只读子级，用于快照分配、复制和停用。该子进程内部的共享状态工作线程承认源并读取私有字节。它在子进程退出其快照之前退出，使 SQL 远离 CLI 线程，而不将单独的读取器加载到 CLI 进程中。源文件保持不变。现有的准备快照、实时本机读取器和架构维护范围保留其现有的读取和所有权路径。需要同步服务的读者保留其传输和清理合同。

通道设置目录保留请求的工作空间和加载路径范围，包括原始插件影子，因此信任过滤可以选择适当的已安装替代方案。

启动后，运行时读取器会重用该清单，而无需文件系统发现、清单重读或新鲜度检查。狭窄的插件选择是同一清单的内存视图。更改帐户或代理的运行工作区不会使其失效。显式插件生命周期操作会在将其发布到正在运行的网关之前准备用于安装、更新、删除、源或清单编辑以及发现根更改的新清单。

Plugin enablement readers can pass `rootConfig` to `resolveEffectiveEnableState` without constructing a normalized `config` copy. The policy owner reuses the published runtime configuration's prepared policy and refreshes it on publication; an explicitly supplied normalized `config` still takes precedence. Public normalization helpers continue to return caller-owned mutable copies.

Plugin lifecycle confirmations use the complete committed inventory; catalog visibility filters only presentation and never make a successful install or policy change appear missing. Hidden Labs features remain hidden until explicitly enabled.

插件清单响应在安装运行状况诊断和目录呈现之间共享准备好的启用和包所有权事实。这些事实属于一个同步响应准备，在托管目录加载之后和可选类别加载之前；维护业务仍在准备自己当前的所有权检查。

Bundled official catalog identities are admitted and indexed once per process. Inventory reads reuse those static entries instead of rescanning the bundled catalog for each installed plugin. Hosted catalog refresh and installed-package provenance checks keep their own lifecycles.

在代理解析的工作区之外运行，重用代理准备好的插件生成，而不是再次加载插件。当引导工作区解析为该代理的解析工作区时，根后台运行（包括技能研讨会审查和独立的 cron 作业）符合资格。在网关中，每个其他运行工作区也符合资格，因为它解析为相同的启动清单。它们的执行目录和文件系统限制保留在任务根目录中，包括在压缩期间。没有该共享清单的主机（例如在另一个工作区中直接运行 CLI）将保留其自己的工作区范围生成。

工具解析将准备好的生成记录为禁用或失败的插件（例如，选定内存插槽之外的内存插件）视为已确定的结果，并且不会在每轮中再次加载它们。

Prepared tool generations and synthetic-auth facts keep one process-environment scope even if the runtime replaces `process.env`. Explicit custom environment objects retain separate scopes, so they cannot borrow another environment's prepared facts.

Completed plugin generations reuse their registration grouping and manifest-owner lookup across turns. These facts belong to the registry publication and metadata snapshot; registration in progress stays uncached. Tool factories still receive fresh turn contexts, and returned tools retain that turn's authority, delivery, memory, and sandbox bindings rather than borrowing a later turn's permissions.

插件重新加载在异步元数据准备后协调配置观察器事件。未更改的源事件不会取消操作；新的写入或更改的配置、安装记录或源所有权仍然会取代它。

普通插件源捕获使用独立文件，包括通过别名到达的副本。在具有写时复制支持的文件系统上，这些捕获可以共享存储而不共享文件标识，从而减少大型插件的数据写入。捕获期间运行文件遏制和收据验证；稍后的源编辑将在下次重新加载时生效，而不是使现有快照失效。

Managed installs record content and dependency-closure digests from unexecuted source capture. Eager snapshot publication is suspended while startup continues to prepare fresh runtime captures. Existing source snapshots remain owned by the installed index, bound to the install revision, content and dependency-closure digests, platform and ABI, capture format, and resolution options. Native admission, callbacks, and live instances remain independently owned. Install, update, uninstall, and rollback publication still retire displaced snapshots; active readers keep their generation until release.

Staging paths cannot be acquired, even with complete receipts. After an interrupted publication, cleanup reclaims staged source only after its writer's custody token is released; completed snapshots remain protected by the installed index and their readers. Before leaving staging, the installed-index SQLite owner journals the completed candidate, including on the first install. The index commit atomically takes ownership from that journal. If the installer exits before commit, lifecycle cleanup can reclaim the unreferenced candidate after writer custody releases.

Source capture preserves referenced URL assets, including directory URLs that the plugin uses. Unused standalone URL calculations do not cause the surrounding directory to be copied into the plugin generation.

Asynchronous host loading prepares selected non-bundled plugin sources and bundled state-operation import closures in a shared worker before evaluating or registering plugin code. Bundled operation captures preserve the same immutable bytes and recovery ownership without retaining the source transpiler in the Gateway main thread. Selection, trust checks, and entry-path validation happen first; the host checks inventory retirement and the expected source digest before installing the prepared capture. Each artifact keeps its own source, admission facts, callbacks, and recovery custody inside that worker. Synchronous source resolution services sibling callbacks and completed tasks, so a sibling's pending host publication does not hold the worker slot. Existing registry and plugin-instance caching provide reuse; the worker retires after its last artifact and recovery snapshot are disposed. A failed acquisition records that plugin's load error without discarding successfully prepared siblings. Unexpected worker exit invalidates its captures and queued preparation; subsequent preparation starts a new worker. Synchronous CLI loading and loading inside an existing compute worker retain their inline acquisition path. Plugin evaluation and registration still run in their original owner; moving source preparation does not make arbitrary plugin initialization nonblocking.

Model-runtime build diagnostics report source preparation work next to `runtimePluginMs`, under `pluginPreparation.*`. The counters distinguish captures and retained-source reuse, selected plugin and dependency files, logical original and copied byte volumes, and receipt validation reads and passes. `hashReadBytes` counts bytes read for content hashing, including capture and receipt verification. Original bytes exclude reused ordinary source files; copied bytes include completed retained-source tree copies and may use filesystem cloning, so neither field measures physical disk traffic. `workerMs` measures worker operations and `hostMs` measures host request-and-settlement time. They overlap and must not be added together. Metrics cover the measured preparation phase; later lazy imports do not change an already reported startup result.

旧版会话密钥迁移会选择在检查通道存在之前声明该功能的插件。已经符合迁移政策资格的所有者不需要进行渠道存在检查。范围选择仅检查其通道所有者的持久凭据，因此不相关的身份验证模块在 Doctor 修复期间保持卸载状态。此凭证范围不限制基于环境的存在信号：缺少插件的配置通道仍会产生安装和恢复提示。

提供者引用所有权针对每个不可变清单注册表编制索引一次，包括运行时 auth/catalog 别名和 CLI 后端回退。查找共享冻结的所有者列表；更新或缩小的注册表拥有自己的索引，而保留代则保留其原始所有权事实。

模型 ID 规范化策略是针对每个快照或缩小的视图准备的。模型选择、目录和运行时标准化将这一观点向前推进，而不是从其插件列表中重建策略。配置突变仅针对创作的提供者目录模型 ID 获取这些策略；通用代理模型引用不需要插件清单。空视图仍然具有权威性，并且无法从更广泛的流程快照继承策略。

舰队模型运行时准备为每个构建捕获一个不可变的配置和创作源视图。插件参数处理、激活指纹和代理查找跨代理重复使用那些捕获的事实。动态模型挂钩仍然接收每个代理的目录、工作区和模型注册表。准备工作由代理之间的事件循环决定，因此网关请求可以在大型机群构建期间运行；配置刷新创建一个新的捕获。现有安装无需更改配置或迁移。

该快照和查找表让重复的启动决策保持在快速路径上：

- 频道所有权
- 启动插件规划
- 启动插件 id
- 提供者和 CLI 后端所有权
- 设置提供者、命令别名、模型目录提供者以及 manifest 契约所有权
- 插件配置 schema 和频道配置 schema 验证
- 启动时自动启用决策

Startup and hot replacement share one prepared registry publisher and the same inventory across all configured agent workspaces. Reload preserves workspace provenance so an unchanged linked plugin is not replaced when another plugin changes. Replacement retains unchanged plugin instances and validates candidate metadata before draining affected services and channels. A retained instance keeps its original registration and `api` object; it is not registered again. Plugin-wide runtime capabilities such as `api.runtime.llm.complete` select the committed plugin inventory when each call starts, so a retained context engine can still start new completions after another plugin is replaced, including from work that restores an earlier turn's context. Reordering object keys in equivalent metadata or settings does not replace a registration; changed registration settings, ordered lists, and explicit reload requests still do. It stops and disposes the previous registration before registering its replacement, then publishes runtime methods and metadata together. Connected clients refresh their plugin capabilities after publication. If replacement fails before publication and cleanup succeeds, recovery registers captured previous code and configuration with fresh resource ownership. A failure after publication reports the committed generation. Plugin runtime imports remain lazy; retaining metadata does not activate every discovered plugin.

When an accepted in-place config change retains a plugin, newly prepared agent runtimes borrow its running service only when their plugin settings match the Gateway's committed config. Pending edits and differently scoped settings do not borrow that service, even when they match its original registration settings. Plugins with hot or no-op config policies must read those settings from the current runtime config; their original `api.pluginConfig` snapshot remains unchanged.

Config-only service reloads keep a pending restart when cleanup exceeds the five-second observation deadline. The Gateway logs the deferred restart, retains the original cleanup work, and automatically starts the replacement after cleanup succeeds. Newer config reloads and registry handoffs supply the replacement configuration; shutdown cancels the pending restart. Rejected cleanup remains a visible service failure and never permits a replacement to acquire its resources.

仅当保留其确切的通道注册时，持久最终通道回复才能在无关的重新加载后使用接纳网关的当前注册表。切换还需要不变的通道设置、共享通道默认值和拥有插件设置。通道可以为可以更改外部配置的凭据添加发送者准备：Telegram 检查其解析的机器人凭据并将其固定以用于最终发送，因此更改的令牌文件内容、环境令牌和 SecretRef 值无法选择另一个机器人。没有发送方准备的通道会使用未更改的后继配置进行交付。新的或替换的通道注册、更改的设置以及关闭网关仍然被阻止。这永远不会回退到另一个网关或重试可能已经到达提供商的发送。

准备好的模型替换门保留新的运行，而已经承认的运行则使用其原始回调完成。普通静止在资源替换之前关闭插件准入；对于保留的工作没有单独的保留栏。详细的准备情况和日志报告保留的工作数量和耗尽期限；最终的 RPC 收据报告申请和任何排水通知。从实例自己的活动回调重新加载或借用同一实例的实时轮流在准备期间会失败，以避免等待自身。闲置的准备好的出版物和封闭的转弯范围不会阻止更换。与仍然开放的回合租约相匹配的嵌套静态模型获取在检查替换门之前借用该回合的原始生成，因此该回合可以在外部重新加载耗尽它时完成。借用无法更改代理、工作区、配置或选定的插件所有者。显式实时目录发现仍然遵循普通的准入和刷新。没有匹配轮租的回调和消费者仍然无法等待自己的重新加载，包括外部 `--wait` 请求。任意嵌套的跨插件依赖链是尽力而为；如果这样的链无法解决，则取消 `--wait` 或重新启动。

Reply model preparation uses the configured agent’s inventory workspace across session execution directories. A nested run with matching agent and configuration can reuse its still-open parent lease’s inventory workspace, including a launch override, while tools keep the requested execution directory. Different selections and closed leases still pass through the prepared-runtime admission owner.

启用交付的请求者延续在其初始运行时获取被拒绝，并以失败的形式完成，并使用普通的最终交付作为失败通知。重新加载后重试之前请检查对话和日志。取消或撤销的工作无法发送此通知；较早执行后的拒绝保留其现有的错误路径。

虽然承认工作耗尽，但普通模型目录、身份验证状态和聊天元数据读取继续使用活动发布。目录刷新工作、下载的目录采用和新的执行仍在等待。当资源替换开始时，已发布的事实将失效；承认的工作超时可以使这些事实保持可用而无需重建它们。未完成的初创出版物仍遵循其现有的取消和恢复路径。

Session lists wait for replacement provider policy when the previous runtime has retired. Disconnecting a reader cancels only that reader’s wait; other readers and the reload continue. Lists resume with the published replacement catalog and never invoke retired provider callbacks.

Queued replies refused during plugin replacement wait for that replacement to settle while retaining FIFO custody. Source cancellation, mailbox cancellation, and Gateway shutdown release the replacement wait. Every pre-execution retry yields for at least 250 ms before releasing its claim, including errors without a replacement promise, then rechecks live authority. Deferred durable input keeps an in-flight deduplication receipt until adoption or terminal consumption. A replay arriving before the old source finishes cleanup backs off from one second up to the channel retry cap without spending its failure budget for up to 30 minutes. After that, ordinary attempt and age limits apply, so a stuck source cannot hold its lane invisibly forever. A retained dead-letter row can coexist with an original source that finishes later; the wait budget does not cancel that source. A queued runner failure before adoption abandons its source so durable ingress can retry it. Channel shutdown can return unexecuted durable input to ingress for the replacement channel to reclaim. A failed reload can resume the original instance. If the plugin stays disabled, the source records abandonment and remains durable for re-enablement; it does not keep an in-process retry loop alive.

A deferred source admitted through `api.runtime.channel.inbound` retains a work consumer until source settlement. If preparation waits for the same replacement, the pre-stop drain can wait on that consumer before it reaches channel shutdown. The shared 60-second drain budget bounds this cycle: expiration fails the reload and resumes the previous generation so pending work can continue. `--wait` extends the bound to ten minutes.

Retained work and in-flight calls share a 60-second pre-stop budget. Retained runs finish before ordinary call admission closes. Existing calls then settle while published metadata remains readable. Sidecars release their capability consumers before the remaining finite consumers drain; memory teardown retains cleanup authority for its exact retiring provider instances until the raw cleanup settles. Replacement stops services and channels only after that handoff. Idle service and channel custody stops later with its owners. If work does not finish, the reload fails once, resumes admission, and clears the reload status; the previous plugin generation keeps serving. The deadline does not cancel agent runs or permit disposal of unfinished writes. Retry `openclaw plugins reload <id>` after that work finishes, or explicitly select `--wait` for a shared ten-minute pre-stop drain budget, matching the plugin lifecycle wait budget. Both modes hold new agent runs behind the replacement gate until completion or rollback; `status` exposes the pending reload and its drain deadline in JSON. The extended wait also expires with the previous generation serving. The explicit wait belongs to its requesting connection: Ctrl+C or disconnect cancels the pre-publication wait and runs the same rollback. Cancellation never disposes admitted work, bypasses cleanup, or reverses a committed publication. Service shutdown and recovery retain their bounded deadlines. Successful publication logs the applied replacement and emits `plugins.changed`.

Automatic config reloads defer before closing admission when the affected plugin has retained work or calls and cannot overlap generations. The previous configuration keeps serving; deferred edits do not mark readiness unhealthy or hold new runs behind the drain budget. The config watcher retries after the recorded work and cleanup settle. Repeated observations of the same saved revision reuse that pending outcome instead of starting another replacement attempt. A newer edit replaces the pending candidate.

`config.set`, `config.patch`, and `config.apply` report a saved-but-deferred edit as an unsuccessful application, including the saved revision, reason, and when it can apply. Agent saves through `agents.create`, `agents.update`, and `agents.delete` report the same outcome, because a waiting plugin reload also holds saved changes that need no reload, such as an agent's name or avatar. The Control UI retains the saved values and displays **Saved; waiting to apply**. This is not a rollback of the saved file: the previous plugin configuration remains active until automatic retry succeeds or the Gateway restarts. Explicit plugin reload requests retain their bounded drain and handover behavior; cleanup failures and failures after publication remain errors.

提供程序或工具插件加载失败仍记录在其运行时生成中。它使该插件不可用，而不取代使用健康插件的生成或阻止模型。使用 `openclaw plugins inspect <id> --runtime --json` 检查失败的所有者。使用 `openclaw doctor --fix` 进行支持的安装修复，或修复插件代码中报告的问题，然后通过管理网关 API 请求 `plugins.reload` 加载修复的插件。

只读模型验证、有效工具清单和隔离模型检查在需要可执行提供程序或harness挂钩时会获取自己的注册。并发调用者共享准备好的生成，其生命周期处理程序在最终借用者和任何未完成的准备或目录工作解决之后运行。当回调仍在运行时，取消不会关闭注册。进程关闭会在加入其剩余工作和处置之前撤销这些注册表视图。仅需要元数据的目录读取不会获取这些可执行注册。有效的工具清单仅准备已配置和会话选择的模型事实，包括从启用的提供商捕获的目录；它不会刷新完整的模型目录。会话选择不会更改配置的模型选择器。

Cold inspections within a Gateway inventory reuse native ESM code from unchanged npm installations across their separate registrations. Reuse is bounded by that inventory's installed execution entries, configured workspaces, and SDK selection. Inventory retirement releases retained source captures and preparation workers after the final inspection borrower finishes. Editable installations and inspections outside the prepared inventory keep independent captures. Node retains already evaluated ESM modules until process exit; this reuse prevents another graph from being evaluated on every cold inspection, rather than unloading old graphs after a plugin replacement.

每个插件服务启动尝试都会拥有一次清理操作，包括失败的启动。热替换会在五秒的期限内观察候选者的启动和服务清理。候选启动失败拒绝替换。替换已加载的插件需要成功清理，然后另一个注册才能获取其资源；因此，挂起的清理或清理错误可能会拒绝替换并阻止自动恢复。待处理的启动会保留其资源，直到其完成且一站式操作解决为止。插件删除可以报告延迟清理；网关关闭会在释放插件资源之前加入该工作。当物理清理完成时，处置会停止新注册的呼叫。服务清理不会仅仅因为观察者超时而被第二次调用。如果命令目录刷新也停止了未更改的通道，则失败的替换将恢复这些健康的注册，同时失败的插件仍处于隔离状态。

在发布之前失败的替换会自动尝试恢复以前的代码和配置。如果其通道已停止，恢复会观察挂起的服务清理并确认工作一次，最长持续 60 秒。它的观察有一个独立的网关拥有的取消信号，因此断开连接的重新加载请求者无法中断恢复。只有服务停止观察者超时才有资格进行此等待；通道停止故障、被拒绝的服务清理和失败的候选清理仍然会阻止恢复。此次等待与最初的服务停止承诺相结合，包括共享停止期限已满的服务。清理和工作成功解决后，恢复会处理旧的注册，使用新的资源所有权注册其捕获的代码，并重新启动其通道。手动停止的帐户保持停止状态。超时永远不会授予另一个未完成写入资源的注册所有权，并且重试不会重复服务停止或资源处置。未提交的故障也会尝试根据以前的配置重新发布准备好的模型运行时，即使插件恢复失败或无法安全运行，除非网关正在关闭。

对于发布后失败的仅插件替换，网关会尝试重新发布模型目录并根据提交的配置和插件生成回复调度。原始插件故障仍然可见，包括通道准备失败。如果模型发布也失败，操作会报告这两个失败，并要求操作员重试插件重新加载或重新启动网关。关闭或更换网关会取消此恢复；未完成的运行时工作的混合配置更改保留其现有的重新启动恢复。

当恢复无法安全完成时，操作将视为失败并释放其通道重新加载暂停。通道运行状况读取保留捕获的帐户事实，而无需调用不可用的插件代码；健康的注册可以正常重启。详细的准备情况报告 `failing: ["plugin-reload"]` 以及受影响的插件 ID 和可操作的恢复原因，而不是留下不确定的“重新加载”状态。在承认的工作和挂起的清理解决后重试 `openclaw plugins reload <id>`，或重新启动网关。永久清理失败仍然会阻止其他注册获取这些资源。

稍后的重新加载可以在挂起的清理成功完成后重试，而无需再次从已处理的实例中捕获代码。如果在服务或通道停止之后但在处理开始之前排空失败，则停顿的注册将保留其原始加载程序以供下一次重新加载的恢复捕获；当恢复失败时，普通插件调用保持关闭状态。被拒绝的替换和失败的恢复注册保留相同的清理屏障。恢复保留现有错误记录作为诊断，而不执行其代码。它永远不会用当前的包文件来替换其捕获的源已被释放的已停用的注册。

丢失捕获的源文件会产生替换警告，而不是阻止新的插件加载。恢复快照必须包含之前捕获的所有输入，包括伴随文件。如果替换失败，则恢复仅恢复具有可用捕获代码的插件；它不会用更改的已安装文件替换丢失的快照。现有的调用消耗和资源清理要求仍然适用。

Before replacing a serving plugin, async recovery copies its captured source through the existing broker resource owner. That owner creates the recovery directory, relocates dependency links, validates native references, and cleans up failed copies; the host retains native leases and path mappings. Recovery custody survives retirement of the original preparation source. Synchronous recovery forks retain their inline contract. At the end of a reload, the Gateway awaits disposal of unused recovery snapshots without blocking the event loop on their preparation workers. Cleanup attempts every snapshot before reporting failures, so one failed disposal does not strand unrelated captured source.

网关关闭还会在初始宽限期后加入实际的利用、MCP、LSP、嵌入和媒体清理。清除活动注册表时，插件主机清理可以在超时后前进到稍后的挂钩，但注册表重置和共享数​​据库关闭会等待其实际完成。这些等待保留了清理资源；它们不会恢复已停用插件的运行时权限。

关闭会在等待配置重新加载完成之前关闭准入。这些重新加载仍然可以推迟现有消费者进行的清理工作。最终网关关闭会释放这些使用者，加入保留的清理，并在另一个网关启动之前报告其故障。

网关配置重新加载和启动元数据持久性使用进程绑定的插件生命周期租约。强制停止后，下一个进程可以回收其记录的同主机进程身份已被证明已死亡的租约。包安装租约保留其到期保护，因为安装程序子进程的寿命可能比其父进程长。竞争的租约会记录其持有者并在等待时观察到到期情况；在启动之前，没有进程标识的旧租约必须仍然过期才能安全地刷新插件索引。这使用现有的状态架构并且不需要更新迁移。

可执行文件CLIcleanup 报告每个超过五秒的处理程序，并继续进行稍后的清理，而不取消挂起的工作。在macOS和Node的系统CA支持启用，命令完成后自动退出等待此挂起的清理完成。显式命令退出请求和更新退出看门狗保留其有限行为。

独立插件和 Codex 监督 MCP stdio 服务通过接受的工具工作、工具清理和嵌套的 SDK 提供程序查找来保留其发现的注册。终端关闭会在释放这些注册并等待其资源处置程序之前取消并加入处理程序。传输关闭和注册处置失败到达服务调用者。使用提供的工具创建的编程服务器将这些资源留给调用者；关闭并重新连接同一服务器不会丢弃它们。

热注册表发布不等待退役主机清理；在重置共享状态之前，终端关闭还会加入早期注册表替换已启动的清理操作。激活和回滚仅适用于其捕获的注册表版本。由生命周期回调取代的激活会报告错误。

缓存规则记录在 [Plugin 架构内部 ](/plugins/architecture-internals#plugin-cache-boundary) 中：网关保留一代缓存，而显式管理操作使用同一缓存的隔离代。网关元数据没有挂钟 TTL。

Gateway `plugins.list` serves installed metadata without waiting for hosted catalog or category enrichment. While the generation's shared enrichment is pending, the response uses bundled presentation metadata and includes a pending diagnostic; refresh the list to read the completed facts. Unavailable category enrichment remains recorded until an explicit catalog refresh or metadata generation change. Config validation, enablement, and runtime service health still use current local facts on each read.

安装、更新、注册表刷新和医生流程可能会读取新的包元数据以验证其更改。单独的管理快照或已安装索引写入不会替换正在运行的网关的清单：网关生命周期所有者必须准备并发布它。运行时流使用其选择的快照或查找表，而不是回退到冷管理路径。

### <a id="runtime-instance-and-source-lifetime"></a> Runtime实例和源生命周期

Inference verification fingerprints the artifact selected by the runtime's
source/build preference, including explicit bundled source overrides. Loading an
unchanged plugin preserves that proof; changing its selected runtime files
invalidates it. For bundled modules embedded in a standalone executable, the
fingerprint combines the image's build identity, compilation mode, and build
flavor with the retained plugin sidecar files. Embedded JavaScript does not need
a second copy on disk.

A managed runtime instance owns its module results, registered callables, and
runtime-store slots. Non-bundled instances also own a captured source artifact.
Package plugins capture their package inputs when the instance is created.
Standalone files capture their entry and statically known inputs
without copying the surrounding workspace. Bundled runtime and setup modules,
including TypeScript source entries, share the host's code identity; each inventory
owns its registered callbacks and cleanup. Explicit bundled reload refreshes those
registrations and reports `restartRequired: true`. Restart the Gateway to load
updated bundled, host, or SDK code, and
rebuild first when the installation loads compiled output. Embedded executable code
changes require a newly built executable. External on-disk plugins continue to
capture updated source and dependencies on explicit reload.

Bundled public surfaces that would load TypeScript below `node_modules` use the
matching `dist/extensions/<plugin>/` or `dist-runtime/extensions/<plugin>/`
JavaScript artifact when available. Resolution follows release symlinks, so Git
releases built by older updaters do not need a manual relocation to start.

For development, `OPENCLAW_DEV_RELOAD_BUNDLED_PLUGINS=1` lets an explicit reload
capture a bundled plugin's own code: its package tree and the build chunks that
`dist/runtime-dependency-ownership.json` lists for that plugin. Those chunks are used
only by plugins, though other plugins may share them. Imports of host,
SDK, and core-shared chunks resolve to the Gateway's loaded modules, including from
captured Workers. Standalone executables ignore the variable. See
[Development: reload edited bundled code](/cli/plugins/uninstall-and-update#development-reload-edited-bundled-code).

WebAssembly libraries remain ordinary captured assets even when they use a `.so`
filename. Directory asset references reuse an active capture walk; filesystem
directory cycles still fail capture.

Source preparation workers wake synchronous host readers after posting results,
callback requests, and consumption acknowledgements. The shared sequence is a
progress hint only: the host still services the transport and checks the actual
task receipt and deadline. Readers retain bounded polling for worker failures.

Asynchronous source preparation allocates its source and native capture roots through
the existing broker resource owner; catalog startup uses that owner for its source
root. The broker holds the physical staging tokens while execution workers borrow
paths. Host cache and recovery leases can retain native captures after preparation
or its execution source has fully closed, so an unexpected preparation-worker exit
cannot prematurely release a token. Ordinarily, the last lease retires the physical
root. Loaded native code retains its physical custody and the unrefed existing
broker until host exit; closing a cache does not unload native code.
Unbound execution sources reuse that process-owned broker across ordinary Gateway
close/restart, including when an old cache lease closes after successor admission.
Transport loss or supervisor-loss recovery leaves terminal broker authority; a
fresh source then uses a new broker, while any loaded native code retains surviving
old custody until host exit. This failure case does not reopen old authority.

Doctor retains an unexecuted source snapshot across its maintenance phases.
Selected setup sources are prepared by the existing plugin preparation worker
before Doctor binds callbacks, so source capture does not block its main event
loop. Preparation rechecks the selected inventory after awaiting the worker;
canceled or retired work settles its cleanup before releasing source custody.
Each phase admits fresh callback instances with private module files and settles
their cleanup before releasing its lifecycle lease. The snapshot is reused for
the whole operation; edit plugin sources between Doctor runs, not between phases.
The next invocation captures current files and dependencies. Retained source custody
ends when Doctor finishes, including before a diagnostic process exit. This does
not change the running Gateway's inventory or require an installation migration.

条件包别名保留其包元数据，而本机 Node 条件（包括 `module-sync`）从捕获的元数据中选择目标。源检查使用相同的同步模块条件，而不评估插件代码。捕获的源保留了编写的导入和 require 调用之间的差异，因此 Bun 的编译器分辨率预览在第一次调用之前不会获取延迟依赖项。对于被捕获的一代来说，丢失的选定目标仍然不存在。没有导出映射的旧包也承认其现有的主条目或索引条目，而不执行未选择的代码。本机条目重复使用下面记录的入场信息。在执行之前捕获所选包的剩余主体。依赖关系链接保留现有的嵌套安装位置。安装在包旁边的依赖项在捕获中仍然是同级，包括通过相对文件系统路径读取其本机资产的可选平台包。其他祖先依赖项链接在捕获的包根目录处。 Capture 不会在各个源文件旁边添加 `node_modules`，因此本机插件加载器仍然可以找到其包根及其构建资产。

Native artifacts are admitted with their owning package directory, preserving
the binary's package-relative path and declared companion library dependencies.
Artifacts without an admitted package root retain their containing directory.
Installer-owned directories use same-filesystem hardlinks or an existing
retained-directory reference; capture onto another filesystem copies the native
package and its companions. Files inspected by plugin
safety checks keep independent copies. Mutable source trees retain one private
directory snapshot per admitted identity, preserving old binary and companion
bytes through in-place edits. Files in this namespace are prepared at admission;
module execution remains on demand. Registrations share admission facts without
sharing their runtime authority.
Managed npm plugins support capture storage on another filesystem, including a
`tmpfs` mount, and npm roots reached through symlinks. Retained native
directories validate the admitting plugin's OpenClaw peer against the selected
host's resolved package root. A hoisted native dependency does not need its own
host link, but any host it resolves must match. A mismatch names the peer path,
resolved target, and selected host; run `openclaw doctor --fix` with that host,
then reload the affected plugin. The loader records the failure for that plugin
and continues loading unrelated plugins.
Private Doctor inspections keep their native admission facts separate from the
operator's state. Temporary captures copy native packages and their companions,
so inspecting an update rehearsal never adds hardlinks to its private data.
Their temporary captures never become deferred writes to the
installed index after inspection ends; ordinary deferred writes retain their
original state directory.
When native packages share a dependency, admission reconciles identities only for
its own hardlinks, even when the filesystem's ctime has not advanced. Recorded
digests are checked against installed bytes before promotion, including companions
previously captured as independent copies. Unchanged companions remain valid during
Doctor and reload; source content checks still reject edits.
When file symlinks are unavailable, a generation can use hardlinks only if its
directory preserves every captured companion and the selected host SDK. Otherwise
that plugin reports a load error asking for file symlink support; the update
continues with the existing plugin-failure warning behavior.
Within a capture, admission checks each immutable namespace and companion-directory
mapping once, resolving each member once even when parent and child native directories
overlap at the same placement. Preparing more modules reuses those facts and checks newly admitted
placements. Replacement captures, host selection, and recovery copies validate again,
so Doctor and Gateway preparation avoid repeated walks without reusing another
capture's verdict.
The existing installed-index SQLite payload records directory membership, device,
inode, mode, size, mtime, and ctime identities, SHA-256 digests, and the initial
generation receipt. Unchanged warm startup reuses those facts. Added, removed, or
changed companions require admission again. If a recorded capture directory is
missing, fresh admission reads the installed package without promoting the missing
capture's identities. This also applies to post-update Doctor with older updaters.
If a package swap removes the host targeted by a retained capture's link, the
next admission creates a replacement namespace for the current host. It leaves
the previous host link unchanged so it resolves again if the old package returns.
Ctime-only uncertainty is resolved
with a bounded rehash, including ordinary companion files whose inodes another
capture retains or releases. First-read metadata stamps from Windows security
software do not invalidate otherwise unchanged native companions. Mutable source
copies are compared with their source bytes before accepting ctime-only drift,
and completed companion digests retain the observed file identity. Legacy reload receipts keep their framed raw-byte value,
so a changed receipt still requires streaming its native payloads.
Read-only inspection never publishes its native admissions during later settlement.
Deferred publication retains the original database authority and state directory.
Gateway startup uses the admitted in-memory receipts without waiting for their
advisory persistence. Model workers receive those same admitted facts, and cache
retirement joins pending receipt writes before releasing native captures.
Doctor's private checks keep captured code in profile-qualified temporary storage,
so removing their database snapshots cannot remove an image still loaded in the process.
An entirely missing retired capture can be rebuilt from its installed source;
missing files in a retained or partially present namespace remain load errors.
Identity reuse cannot detect an edit that preserves every recorded identity field.
Source code outside an admitted native namespace is captured and verified separately.
Published native captures survive ordinary scratch cleanup. Doctor maintenance
removes unreferenced captures while preserving installed-index references, warm
generations, and live owners. System-temp fallback captures are scoped to their
state directory; captures with unknown ownership are preserved.

Gateway idle cleanup runs after startup and repeats hourly after each completed
pass, deferring while the Gateway is busy and stopping during shutdown. It
checks capture directories and npm retention markers before
acquiring the plugin lifecycle lease. An empty scan makes no shared-state writes
and leaves the Gateway's metadata caches intact. When candidates exist, cleanup
uses a private operation-scoped cache and one fresh installed-index payload for
install records and native receipt protection. Invalid receipts still preserve
captures, and every deletion retains its live lease and custody checks. The
private cache is disposed before the lease is released. These best-effort scans
do not freeze the filesystem: artifacts created or retired after inspection
remain for a later cleanup attempt.

每个捕获的生成都链接选定的主机 `openclaw` 包，因此从其模块启动的工作进程和子进程可以解析主机 SDK。该链接不依赖于主线程的模块挂钩，并在恢复期间重新创建。导入已解析的 SDK 文件 URL 和绝对路径保持相同的主机标识；它们不会创建主机包或其运行时块的选择性副本。即使活动插件缓存更改后，延迟的 SDK 导入和 `import.meta.resolve()` 也会保留该代的选定源或构建主机。快照清理和更新源检查不会通过这些链接下降到主机包中。

在现有运行时、设置或可执行文件发现检查接纳条目后，其实例将按需捕获导入的共享文件和依赖模块。相对、绝对和文件-URL 导入使用捕获的文件； TypeScript 依赖项在其自己的包范围内编译。元数据和安装检查仍然受到限制，并且不获取可执行的共享输入。

可执行加载可以通过单独捕获其选定的模块来遵循共享模块链接。冷源快照仍然拒绝插件根目录之外的链接，因此延迟安装批次和安装摘要结算需要将这些输入打包为依赖项。此模块加载路径不会捕获插件根目录外部链接的非模块资源。

首次请求的 `import()` 或 `require()` 可以观察后续的源编辑；捕获的元数据和条目字节保持不变。初始源摘要涵盖了创建时捕获；后面的输入扩展了显式源电流检查，而不更改该摘要。无效的可选包元数据仅在选择时才会失败。模块获取使用实例的当前许可，并且处置关闭进一步的获取。运行时和设置停用使用现有的五秒实例关闭预算。如果调用、保留的消费者或清理超出该预算，逻辑退休将返回强制退休诊断，其中包含仍在运行的调用和消费者计数。普通调用权限关闭，迟到的成功结果将被拒绝。物理清理以异步方式继续：捕获的文件和模块解析器将保留，直到调用、使用者和清理尾部实际解决为止。显式保留的消费者保留其承认的轮次和清理权限，直到其主机关闭或释放它。发布后其回调和迟到结果被拒绝。共享的可写状态在其清理完成之前保持所有权；后期清理失败仍然是资源切换的失败。 Web 提供商描述符保留其注册身份；运行时投影将它们的工厂和返回的工具绑定到所选的插件实例。同步源检查和失败捕获在返回之前仍会清理。

Default source captures live under
`<stateDir>/tmp/plugin-captures/<instanceId>/captures/`, with a random instance ID
and one `owner.sqlite` token holding its native lifetime lease. Gateway
metadata and its source captures retain the same process-local instance; a
concurrent CLI process owns a separate instance. Releasing one capture cannot
retire another capture or a still-running metadata owner.
During updates with an explicit `TMPDIR`, source captures use that temporary volume
instead. Their native custody and invocation cleanup remain unchanged.
Gateway metadata supplies its scheduler for hourly cleanup; executable CLI
commands own maintenance through their invocation scope. Capturing source alone
does not create a timer. Cleanup does not retain the first command's invocation context.
The managed `tmp/plugin-captures` subtree is excluded from source snapshots when
the state directory is inside a plugin's source directory. Recovery can still
load a preserved source package from within that subtree.

可执行的 CLI 命令在成功和失败时通过现有调用资源范围淘汰其插件库存。 Gateway 发布所采用的库存随着 Gateway 元数据的停用而保留。在进程退出时，捕获所有者同步收回持有该进程保管权的任何剩余实例，包括显式退出和 CLI-handled 信号。强制终止仍然依赖于启动回收。插件清理拥有这个捕获子树；回收会在废弃令牌之前删除捕获的有效负载，因此部分删除仍然可以重试。令牌在其目录被删除之前关闭，包括在 Windows 上。

当前进程中映射的本机库通过进程退出保留其捕获和令牌，即使在删除其 JavaScript 模块缓存条目后也是如此。清理在该捕获生命周期内记录 `retained-by-loaded-module` 一次，而不是尝试取消链接加载的 Windows 图像。未更改的本机包标识在重新加载时继续共享保留的有效负载。当初始化抛出时，本机加载尝试也会保留其捕获：本机映像可以在初始化错误后保持映射。

在加载运行时插件之前，启动会尝试在独占维护所有权下进行收据感知清理。它可以立即回收已退役、未锁定的实例，包括保留到上一个进程退出之前保留的未发布的本机有效负载。已安装索引仍引用的已发布本机有效负载仍然可用。如果另一个进程拥有国家所有权，则这种机会主义清理会默默地跳过，而不要求操作员停止健康的网关。其他维护或清理失败会产生警告并继续启动；观察性阅读不会影响捕获的内容。

Hourly cleanup also inspects this owned subtree. An instance becomes eligible
after one hour. Age alone never authorizes removal: for token-bearing instances, cleanup must
also acquire the existing token's exclusive native lease to prove released custody.
This works after process termination or reboot without PID or boot-namespace records
and preserves the same cleanup contract for shipped `owner.sqlite` markers.
Cleanup rechecks directory and token identity before removal. Live leases,
unreadable entries, symlinks, and invalid tokens preserve files. An aged instance
left without a token by interrupted allocation or older partial cleanup is
reclaimed directly on all platforms if it has no native payload and is not
retained by the current process. The plugin source capture directory owner
rechecks its directory identity and, where available, the current UID before removal.
Recent tokenless roots and roots containing native payloads are preserved.
Allocation creates the token before creating payload, and disposal removes
payload before its token.
The token belongs to its capture instance; captures do not create a global
coordination database.
Removal remains asynchronous and advisory. This subtree is excluded from state
backups because its captured package bytes are reconstructible.

Metadata retention does not create directories until a source capture is needed.
If the state directory cannot accept captures, loading falls back to an isolated
system-temporary instance and reports a warning. Normal disposal still removes
that instance; automatic cleanup does not scan unrelated system-temporary roots.
There is no total disk quota, and an active instance may legitimately exceed the
one-hour cleanup grace period.
Before allocating a capture or staging an installed source snapshot, OpenClaw
checks the destination volume and refuses when less than 512 MiB is available.
The error asks the operator to free space and retry. State-volume refusal keeps
the existing temporary-volume fallback; setup preparation records source failure
without stopping startup. Unavailable disk statistics keep best-effort loading.
This preflight is a free-space floor, not a size reservation for an in-flight copy.
If its payload directory is removed while the instance still holds custody, the
next capture recreates that directory under the same lease. This does not restore
previously deleted captured files or recreate a missing ownership directory.

Hourly cleanup also reclaims tokenless `openclaw-plugin-build-*` and
`openclaw-model-catalog-*` roots in the selected state's temporary directory and
the current system temporary directory. Roots must be older than one hour and
have no custody token or native payload. The same directory identity, current-process
retention, and UID checks apply on all platforms; no process or open-file census
is required. Legacy producers that outlive the grace period receive best-effort
cleanup. Inspection or removal failures are reported once per sweep and retried
later without interrupting loading or updates. Managed instances with custody
tokens continue to use their native lease on all platforms.

年长的`openclaw-plugin-build-*`系统临时目录中的目录没有所有者记录来证明其生产者是否还活着。医生报告无令牌`openclaw-plugin-build-*`和`openclaw-model-catalog-*`状态临时目录下的根目录，`~/.openclaw/tmp`即使选择另一个状态目录，当前系统临时目录，`/tmp` on POSIX主机和记录的托管服务`TMPDIR`地点。它会删除重复的目录别名并报告每个捕获的路径和常规文件大小，而无需跟踪捕获内的链接。目录根包括所有嵌套的`openclaw-plugin-build-*`树木报告的尺寸和移除收据。

`openclaw doctor --fix` 仅在 Doctor 负责网关维护且完整的主机进程普查未发现其他 OpenClaw 生产者时收回这些遗留根。该规则在每次删除之前重新检查这两个条件，并打印一份收据，列出已删除的路径及其大小。活着的兄弟姐妹、无法进行人口普查或缺少维护权限都会将捕获物留在原处并附上解释性消息。在当前进程中创建或更改的捕获和带有令牌的捕获保持不变。 Linux 和 macOS 在检查进程时保留本机参数边界。 macOS还可以通过内核可执行路径和有效的Apple平台签名来识别另一个用户下的本机系统服务；其他实时进程不可用的参数会使清理工作因某种原因而被阻止。在没有完整进程普查的主机上（包括 Windows 和公认的容器环境），Doctor 会报告遗留捕获，但会跳过它们的删除。对于共享主机临时目录的容器，请在停止 OpenClaw 容器后在主机上运行维护。 Doctor 的维护修复仍然与运行时回收分开：其更广泛的库存包括当前运行时不使用的旧服务临时位置。现代捕获保留了托管令牌清理功能。

Configured Gateway agents share one model-catalog worker per plugin-inventory
lifetime. Agent and authentication facts belong to each task; plugin registrations
and captured source remain with the shared inventory. Standalone hosts that supply
their own environment retain an isolated catalog worker for that environment.
Provider-discovery entries use the exact selected runtime instance's captured
source when it is already loaded, so discovery does not create a second copy of
the same plugin package. Standalone discovery keeps its own setup lifetime.
Public API sidecars follow the loader-selected setup or runtime artifact and its
plugin root. A built Gateway uses the selected JavaScript sidecars even when
discovery metadata still points at the source checkout; source-based instances
keep their TypeScript sidecars and captured-source membership.
The loader records its scoped registration inputs with their metadata inventory,
so catalog workers reuse those facts instead of rerunning setup activation.
Each worker retains the current plugin registration context for each loader
workspace, shared by agents with matching configuration, environment, and plugin
inventory. Alternating unchanged workspaces reuse their captured source; replacing
one workspace does not evict another. Within that worker, an unchanged installed
native ESM entry keeps one module evaluation and capture URL per workspace across
configuration revisions. Its capture and compiled TypeScript helpers remain
available for lazy imports after the originating generation is released. Each
generation still owns its registrations and resolution hooks; released generations
cannot use a replacement generation's API to register providers.
Different workspaces keep separate modules. Node retains each native module until
worker retirement, so new installed paths or workspaces still add resident modules.
Installed source replacements are picked up when the worker restarts; explicit
recovery keeps its separate source custody. CommonJS capture and disposal are
unchanged. Agent
credentials and configured model facts travel with each request; catalog jobs do
not rebuild the agent workspace. Discovery reuses the registrations already
acquired by that context. The first catalog request prepares registrations for the
agent's known configured and credential providers together; only the requested
providers run catalog hooks. Newly observed owners extend that context without
discarding earlier owners. Replacement releases them after admitted work settles.
Native admission runs outside the 180-second catalog refresh deadline, so a slow
filesystem does not repeatedly discard and recapture the same package. Each verified
native namespace member advances a counter, forwarded through the existing worker
task channel at most once per second unless the active plugin changes. The parent allows admission
to continue while that counter advances. After 180 seconds without progress, it
records a failure naming the plugin and native reference verification stage and
closes the worker without automatically recapturing that inventory. Time the host
spends asleep or stopped does not count toward those 180 seconds. Reload the
plugin or restart the Gateway to retry. Parent probes and queued requests remain
bounded; provider discovery starts its own 180-second deadline after admission.
Inventory retirement and shutdown still close the worker.
After successful physical cleanup, retired plugin instances release their registry
references while preserving revocation. Native module exports no longer retain the
disposed registry through instance ownership, and stale calls remain rejected. Pending or failed
cleanup retains its custody.
Successfully disposed registrations leave their plugin caches.
Failed model-runtime refresh diagnostics retain the error message, name, code, and
materialized stack, not the failed build or its cause graph. Active publication
settlement still uses the original failure for lifecycle recovery.

目录观察是被动的。库存请求可以要求目录所有者续订过期的提供程序，同时返回其接受的行。聊天元数据和会话投影仅观察发布，因此刷新无法通过其自己的通知自行安排。选定的本机模型发现具有独立的采购所有者，并且不等待提供商库存更新。两位所有者在发布前将他们的结果与最新接受的对应结果合并。目录工作线程使用 512 MiB V8 老一代限制，而不是继承网关的堆预算。主隔离初始化后，启动会清除 V8 的进程范围堆覆盖，因此显式堆标志仍会调整网关的大小，而工作线程限制仍然有效。显式 V8 标志冻结或矛盾标志检查可防止此重置并发出警告。本机和外部分配超出了工作人员限制。当网关目录工作器发生故障时，网关会记录一条警告并说明原因，并将 `status` 中的故障计数为 `workerPools.modelCatalog.workerFailures`。除了停止的本机准入之外，故障还会在新工作线程上重新发布受影响的代理目录。

Catalog and authentication refresh tasks carry the host's prepared Template consent
provenance. Worker config reconstruction and provider imports consume these facts
without opening or copying the shared state database. Host config publication and
Doctor retain their existing provenance refresh and artifact-preserving inspection
paths; stored data, schemas, and update/rollback behavior are unchanged.

凭证持久性会在凭证发现之前发布新的共享存储所有权。登录和显式身份验证刷新会加入凭证所有者的发布，而不是为相同的更改创建另一个目录生成。

模型目录工作人员将捕获的插件文件保存在同一托管捕获实例下的工作人员拥有的目录中，并由其生产者保留保管权。父进程在该工作进程退出后删除所有剩余的捕获，包括取消和崩溃。当工作进程运行时，文件仍然可用，并且退休一个工作进程不会删除另一代的捕获。如果整个网关被杀死，现有的每小时清理只有在可以获得现有令牌的独占本机租约时才会回收废弃的实例。相同的规则适用于已发货的 SQLite 标记，并在重新启动后起作用。年龄本身永远不会释放捕获。取消会在worker退出后释放计算能力；终端关闭也会等待文件清理。失败的文件删除将报告为清理警告。

单独加载元数据不会执行每个插件，并且注册保持同步。同步加载的 TypeScript 条目及其同步 TypeScript 导入保留 Jiti 的 CommonJS 编译行为，包括 `.mts` 和 `.mtsx` 条目。 Node 评估捕获的输出。让顶级等待远离同步入口点；通过生命周期回调或稍后的动态导入启动异步工作。

Dynamic TypeScript imports preserve asynchronous CommonJS execution, including
top-level await and `module.exports`, while source loaded from native JavaScript
follows Node's module format. The first evaluation fixes that mode for the
instance; resolving a module alone does not evaluate it. The capture producer
prepares real execution paths for admitted TypeScript sources. A resolve-only call
returns one of these stable existing paths without compiling the module.
Capture retains verified source text for these files. The compiler consumes that
text and supplies its output directly to Node's load hook on first execution,
without reopening captured sources or creating temporary compiler output files.
Jiti-backed modules use Jiti's transformed runtime bindings for loader helpers,
without a separate TypeScript analysis pass. Source
`import.meta.resolve` retains Jiti's optional parent URL and resolution options,
including custom conditions and `try`. The one-argument resolver uses the
source's directory and package scope.
Preparing a package module defers its capture resolver until an import or source
inspection needs it. Explicit `JITI_TSCONFIG_PATHS` configuration still initializes
the resolver at module preparation so later tsconfig edits cannot change the
selected mapping. Preparation workers retain separate artifact isolation.
Captures reuse resolution state for local TypeScript imports such as `./helper.js`
when only `helper.ts` exists, avoiding repeated resolver setup and exception-based
file probing. Existing JavaScript and Jiti's alternative filename precedence remain
unchanged. Resolver state is released with its capture; new captures select
current source inputs independently. Captured package manifests and sorted
dependency declarations are reused for that capture's lifetime; new imports
still resolve and validate dependency links. Native directory freshness checks
continue to inspect current source metadata.
Entries loaded from captured source retain evaluation failures for their instance
instead of retrying through another loader. Core-shipped JavaScript and libraries
loaded outside a captured plugin instance keep their existing native/Jiti loading
behavior.

主机插件 SDK 始终保留在主机的本机模块图中，包括当 Jiti 编译插件条目时。 SDK 别名使用解析的文件系统路径，因此符号链接签出无法创建另一个主机所有者。运行主机选择源或内置的SDK模块；插件的文件扩展名不会选择第二个 SDK 图表。源主机需要本机 TypeScript 加载器，例如存储库的工具预加载。无法本地加载的 SDK 会失败，而不是由插件变压器再次评估。插件重新加载可能会创建插件私有代码的新实例，而现有插件和替换插件共享主机 SDK 身份和权限。

捕获的包还保留指向所选主机安装的链接，以便子工作程序和进程可以导入其公共 SDK。这些单独的隔离使用安装的正常包导出；它们不继承父级的源别名或权限。捕获处理会删除链接，而不是主机包。

托管 TypeScript 文件名元数据（`import.meta.url`、`import.meta.filename`、`import.meta.dirname`、`__filename` 和 `__dirname`）标识捕获的源，以便相关资产读取保留在该代内。 Node 从单独的目录执行编译后的JavaScript；其模块 URL 和 CommonJS 缓存键可能与源文件名不同。

Node通过`Module.registerHooks`拥有插件解析；即使 `Module.registerHooks` 存在，Bun 也会保留其 native/Jiti 加载器和 `Bun.plugin` 解析器。

Bun 使用其 native/Jiti 加载器，为每个托管实例提供单独捕获的源工件。 Reload 准备新的 TypeScript 条目和帮助程序，而现有使用者保留其旧实例。处置会删除该实例捕获的缓存记录和文件，而不驱逐其替换实例或主机 SDK。原生导入和 Jiti 导入保留其各自的包装条件。

Bun 需要本地包 import/export 目标在本机解析之前存在。因此，选择性捕获在评估之前获取与这些声明匹配的现有文件，包括条件分支和通配符目标。未选择的源仍然是原始字节；不评估其代码和 TypeScript 配置。这比Node的需求驱动捕获在启动时可以读取更多的文件。其他延期进口仍通过实例当前的准入在首次使用时获取来源；已经准备好的模块无需新购。选择依赖项的包导入将其保留的文件一起提升，包括预取条目的物理别名。延迟 `require` 调用的编译器预览在调用执行之前不会获取嵌套依赖项主体。 Bun 保留内置包导入目标及其本机验证的所有权。

使用 Jiti 的 TypeScript 路径设置时，请在插件处于活动状态时保留原始 tsconfig 文件和配置依赖项可用。加载的模块保留其选择的路径映射；以前未访问的模块可能会在首次使用时读取这些配置文件。新加载的实例选择当前路径设置。在 Windows 上，显式和相对 tsconfig 路径仍然解析来自实例捕获源的托管导入，包括编辑源文件后的延迟导入。

Registry retirement revokes managed execution separately from physical resource
release. An acquired inspection can release its execution authority while a
borrower still holds the underlying registration resources; the last physical
claim owns their disposal, including a cleanup work scope that remains usable
after the releasing request has ended. Bare SDK provider results retain their own instance
consumer, so their callbacks remain usable until the owning SDK host closes.
That host joins admitted callback work before releasing consumers and resources;
releasing the inspection still prevents new borrows. Gateway shutdown keeps shared dependencies
until the owners that still need them have joined. These ownership rules do not
make native plugins a sandbox or automatically close plugin-created resources.

After admitted calls and plugin cleanup finish, captured-source membership retires
before module resources begin asynchronous release. Unrelated public-surface
lookups cannot re-enter a retiring capture worker; the registration and cleanup
scope remain retained until resource release finishes.

See [Plugin lifecycle and cleanup](/plugins/sdk-runtime#plugin-lifecycle-and-cleanup)
for the plugin author's cleanup contract.

已承认的代理轮流通过已接受的提交和引擎处置来保留其原始上下文引擎。重新加载可以在该回合完成时报告延迟清理。启动引擎处理会立即关闭其正常回调；发动机的清理工作仍归公司所有，直到问题解决为止。

### <a id="activation-planning"></a> 激活规划

激活规划属于控制平面。调用方可以在加载更广泛的运行时注册表之前，询问哪些插件与某个具体命令、提供者、频道、路由、agent harness 或能力相关。

规划器保持当前 manifest 行为兼容：

- `activation.*` 字段是显式的规划器提示
- `providers`、`channels`、`commandAliases`、`setup.providers`、`contracts.tools` 和 hooks 仍然是 manifest 所有权回退
- 仅 ids 的规划器 API 对现有调用方保持可用
- plan API 会报告原因标签，以便诊断能够区分显式提示和所有权回退

<Warning>
不要把 `activation` 当作生命周期 hook，或将其视为 `register(...)` 的替代品。它是用于缩小加载范围的元数据。如果所有权字段已经描述了关系，就优先使用它们；只有在需要额外规划器提示时才使用 `activation`。
</Warning>

### <a id="channel-plugins-and-the-shared-message-tool"></a> 频道插件和共享消息工具

频道插件不需要注册单独的 send/edit/react 工具来进行正常的聊天操作。 OpenClaw 在核心中保留了一个共享的 `message` 工具，通道插件拥有其背后特定于通道的发现和执行。

当前边界是：

- core拥有共享的`message`工具主机、快速接线、session/thread记账、执行调度
- 频道插件拥有作用域内的动作发现、能力发现以及任何频道特定的 schema 片段
- 频道插件拥有提供者特定的会话对话语法，例如对话 ids 如何编码线程 ids，或如何从父对话继承
- 频道插件通过其动作适配器执行最终动作

对于频道插件，SDK 表面是 `ChannelMessageActionAdapter.describeMessageTool(...)`。这个统一的发现调用让插件能够将其可见动作、能力和 schema 贡献一起返回，从而避免这些部分彼此偏离。

消息动作名称使用一种有意设计为封闭且由核心拥有的词汇，以便每种传输方式都能呈现每个动作。插件只能通过核心 PR 添加动作名称；运行时注册是明确不受支持的。

当特定于通道的消息工具参数携带媒体源（例如本地路径或远程媒体 URL）时，插件还应从 `describeMessageTool(...)` 返回 `mediaSourceParams`。 Core 使用该显式列表来应用沙箱路径规范化和出站媒体访问提示，而无需对插件拥有的参数名称进行硬编码。更喜欢那里的动作范围的地图，而不是一个通道范围的平面列表，因此仅配置文件的媒体参数不会在 `send` 等不相关的动作上得到规范化。

核心会在该发现步骤中传入运行时作用域。重要字段包括：

- `accountId`
- `currentChannelId`
- `chatType`（入方向路由建立时为`direct`、`group`或`channel`）
- `currentThreadTs`
- `currentMessageId`
- `sessionKey`
- `sessionId`
- `agentId`
- 可信的入站 `requesterSenderId`

这对于上下文相关的插件很重要。通道可以根据活动帐户、当前 room/thread/message、权威对话类型或可信请求者身份来隐藏或公开消息操作，而无需在核心 `message` 工具中硬编码特定于通道的分支。将 `chatType` 视为当前入站路由提供的发现范围，而不是从不透明的通道 id 再次推断的范围；当该路由未建立会话类型时，它不存在。

这就是为什么嵌入式运行器路由更改仍然是插件工作的原因：运行器负责将当前 chat/session 身份转发到插件发现边界，以便共享 `message` 工具公开当前回合的正确通道拥有的表面。

对于频道拥有的执行辅助工具，频道插件应将执行运行时保留在其自身的插件模块中。核心不再在 `src/agents/tools` 下拥有 Discord、Slack、Telegram 或 WhatsApp 的消息动作运行时。我们不会发布单独的 `plugin-sdk/*-action-runtime` 子路径，这些插件应直接从其自有模块中导入本地运行时代码。

一般来说，相同的边界适用于提供者命名的 SDK 接口：核心不应为 Discord、Signal、Slack、WhatsApp 或类似插件导入特定于通道的便利桶。如果核心需要某种行为，则可以使用捆绑插件自己的 `api.ts` / `runtime-api.ts` 桶，或者将需求提升为共享 SDK 中的狭窄通用功能。

捆绑插件遵循相同的规则。捆绑插件的 `runtime-api.ts` 不应重新导出其自己品牌的 `openclaw/plugin-sdk/<plugin-id>` 外观。这些品牌外观仍然是针对外部插件和较老消费者的兼容性垫片，但捆绑插件应使用本地导出以及狭窄的通用 SDK 子路径，例如 `openclaw/plugin-sdk/channel-policy`、`openclaw/plugin-sdk/runtime-store` 或 `openclaw/plugin-sdk/webhook-ingress`。新代码不应添加特定于插件 ID 的 SDK 外观，除非现有外部集成的兼容性边界需要它。

针对 poll，存在两条执行路径：

- `outbound.sendPoll` 是适用于符合通用 poll 模型的频道的共享基线
- `actions.handleAction("poll")` 是适用于频道特定 poll 语义或额外 poll 参数的首选路径

现在，核心会在插件 poll 分发拒绝该动作之后，再推迟共享 poll 解析，因此插件拥有的 poll 处理器可以接受频道特定的 poll 字段，而不会先被通用 poll 解析器阻挡。

完整启动顺序请参见 [插件架构内部](/plugins/architecture-internals)。

## <a id="capability-ownership-model"></a> 能力所有权模型

OpenClaw 将原生插件视为 **公司** 或 **功能** 的所有权边界，而不是把各种互不相关的集成杂糅在一起的“杂物袋”。

这意味着：

- a 公司插件通常应该拥有该公司的所有 OpenClaw- 表面
- 功能插件通常应拥有其引入的完整功能表面
- 通道应消费共享的核心能力，而不是临时性地重新实现提供方行为

<AccordionGroup>
  <Accordion id="vendor-multi-capability" title="供应商多功能">
    `google` 拥有文本推理、CLI 后端、嵌入、语音、实时语音、媒体理解、image/music/video 生成和网络搜索。 `openai` 拥有文本推理、嵌入、语音、实时转录、实时语音、媒体理解、图像生成。 `minimax` 拥有文本推理加媒体理解、语音、image/music/video 生成和网络搜索。
  </Accordion>
  <Accordion id="vendor-single-capability" title="供应商单一能力">
    `arcee` 和 `chutes` 仅拥有文本推理；`microsoft` 仅拥有语音。厂商插件可以一直保持这种窄范围，直到它需要覆盖该厂商更多的表面。
  </Accordion>
  <Accordion id="feature-plugin" title="功能插件">
    `voice-call` 拥有通话传输、工具、CLI、路由以及 Twilio 媒体流桥接，但它消费共享的语音、实时转录和实时语音能力，而不是直接导入厂商插件。
  </Accordion>
</AccordionGroup>

期望的最终状态是：

- a 供应商的 OpenClaw-face 位于一个插件中，即使它跨越文本模型、语音、图像和视频
- 其他厂商可以针对自己的功能做同样的事情
- 通道不关心哪个厂商插件拥有提供方；它们消费 core 暴露的共享能力契约

这一区分非常关键：

- **plugin** = 所有权边界
- **capability** = 可由多个插件实现或消费的核心契约

因此，如果 OpenClaw 添加视频等新域，第一个问题不是“哪个提供商应该对视频处理进行硬编码？”第一个问题是“核心视频能力合约是什么？”一旦该合同存在，供应商插件就可以对其进行注册，并且 channel/feature 插件可以使用它。

如果该能力还不存在，通常正确的做法是：

<Steps>
  <Step id="define-the-capability" title="定义能力">
    在 core 中定义缺失的能力。
  </Step>
  <Step id="expose-through-the-sdk" title="通过SDK暴露">
    以类型安全的方式通过插件 API/runtime 暴露它。
  </Step>
  <Step id="wire-consumers" title="电线消费者">
    根据该功能连接 channels/features。
  </Step>
  <Step id="vendor-implementations" title="供应商实施">
    让厂商插件注册实现。
  </Step>
</Steps>

这样既能保持所有权明确，又能避免依赖单一厂商或一次性插件专用代码路径的 core 行为。

### <a id="capability-layering"></a> 能力分层

在决定代码应该放在哪里时，可以使用这个心智模型：

<Tabs>
  <Tab id="core-capability-layer" title="核心能力层">
    共享编排、策略、回退、配置合并规则、交付语义以及类型化契约。
  </Tab>
  <Tab id="vendor-plugin-layer" title="供应商插件层">
    供应商特定的 API、身份验证、模型目录、语音合成、图像生成、视频后端、使用端点。
  </Tab>
  <Tab id="channel%2Ffeature-plugin-layer" title="Channel/feature 插件层">
    Discord/Slack/voice-call/etc. 集成，消耗核心功能并将其呈现在表面上。
  </Tab>
</Tabs>

例如，TTS 遵循这样的结构：

- core 拥有回复时 TTS 策略、回退顺序、偏好设置和通道交付
- `elevenlabs`、`google`、`microsoft` 和 `openai` 拥有合成实现
- `voice-call` 消费电信 TTS 运行时辅助工具

未来的能力也应优先采用同样的模式。

### <a id="multi-capability-company-plugin-example"></a> 多能力公司插件示例

从外部看，公司插件应该是内聚的。如果 OpenClaw 对模型、语音、实时转录、实时语音、媒体理解、图像生成、视频生成、网页抓取和网页搜索拥有共享契约，那么某个厂商可以在一个地方拥有它的全部表面：

```ts
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { exampleAiMedia } from "./exampleai-media.js";

export default definePluginEntry({
  id: "exampleai",
  name: "ExampleAI",
  description: "ExampleAI models and media capabilities.",
  register(api) {
    api.registerProvider({
      id: "exampleai",
      // auth/model catalog/runtime hooks
    });

    api.registerSpeechProvider({
      id: "exampleai",
      // vendor speech config — implement the SpeechProviderPlugin interface directly
    });

    api.registerMediaUnderstandingProvider({
      id: "exampleai",
      capabilities: ["image", "audio", "video"],
      describeImage: (req) => exampleAiMedia.describeImage(req),
      transcribeAudio: (req) => exampleAiMedia.transcribeAudio(req),
      describeVideo: (req) => exampleAiMedia.describeVideo(req),
    });

    api.registerWebSearchProvider({
      id: "exampleai-search",
      createTool() {
        // Return the vendor-owned web search tool.
      },
    });
  },
});
```

重要的不是这些辅助函数的准确名称，而是这种形态：

- 一个插件拥有厂商表面
- core 仍然拥有能力契约
- 提供方请求转换和 HTTP 辅助工具保留在厂商插件中
- 通道和功能插件消费 `api.runtime.*` 辅助工具，而不是厂商代码
- 契约测试可以断言插件注册了它声称拥有的能力

### <a id="capability-example%3A-video-understanding"></a><a id="capability-example-video-understanding"></a> 能力示例：视频理解

OpenClaw 已经将 image/audio/video 理解视为一种共享能力。相同的所有权模型也适用于此：

<Steps>
  <Step id="core-defines-the-contract" title="核心定义合约">
    core 定义媒体理解契约。
  </Step>
  <Step id="vendor-plugins-register" title="供应商插件注册">
    厂商插件按需注册 `describeImage`、`transcribeAudio` 和 `describeVideo`。
  </Step>
  <Step id="consumers-use-the-shared-behavior" title="消费者使用共享行为">
    通道和功能插件消费共享的 core 行为，而不是直接连接到厂商代码。
  </Step>
</Steps>

这样可以避免把某个提供方的视频假设写进 core。插件拥有厂商表面；core 拥有能力契约和回退行为。

视频生成已经使用了相同的顺序：core 拥有类型化的能力契约和运行时辅助工具，而厂商插件围绕它注册 `api.registerVideoGenerationProvider(...)` 实现。

需要具体的部署清单吗？请参阅 [ 添加功能 ](/plugins/adding-capabilities)。

## <a id="contracts-and-enforcement"></a> 契约与约束

插件 API 表面被有意设计为类型化并集中在 `OpenClawPluginApi` 中。该契约定义了插件可用的注册点，以及插件可以依赖的运行时辅助工具。

这之所以重要，是因为：

- 插件作者获得了一个稳定的内部标准
- core 可以拒绝重复所有权，例如两个插件注册相同的 provider id
- 启动时可以针对格式错误的注册提供可执行的诊断信息
- 契约测试可以强制执行打包插件的所有权并防止悄然漂移

有两层约束：

<AccordionGroup>
  <Accordion id="runtime-registration-enforcement" title="运行时注册强制执行">
    插件注册表会在插件加载时校验注册。示例：重复的 provider id、重复的 speech provider id 以及格式错误的注册会生成插件诊断，而不是未定义行为。
  </Accordion>
  <Accordion id="contract-tests" title="合同测试">
    在测试运行期间，会将打包插件捕获到契约注册表中，以便 OpenClaw 能明确断言所有权。当前这用于模型提供方、语音提供方、网页搜索提供方以及打包注册所有权。
  </Accordion>
</AccordionGroup>

实际效果是 OpenClaw 预先知道哪个插件拥有哪个表面。这使得核心和通道可以协同工作，因为所有权是声明的、类型化的和可测试的，而不是隐式的。

### <a id="what-belongs-in-a-contract"></a> 契约中应该包含什么

<Tabs>
  <Tab id="good-contracts" title="好合同">
    - 类型化
    - 小而精
    - 面向特定能力
    - 由 core 拥有
    - 可被多个插件复用
    - 由 channels/features 消耗，无需供应商知识

  </Tab>
  <Tab id="bad-contracts" title="不良合同">
    - 将厂商特定策略隐藏在 core 中
    - 绕过注册表的一次性插件逃逸口
    - 通道代码直接进入厂商实现
    - 不属于 `OpenClawPluginApi` 或 `api.runtime` 的临时运行时对象

  </Tab>
</Tabs>

拿不准时，就提高抽象层级：先定义能力，再让插件接入它。

## <a id="skill-previews"></a> 技能预览

Control UI 可以预览已声明的插件技能，而无需安装或执行它。打开预览会读取其文件清单，并且仅读取条目 `SKILL.md` 正文。选择另一个文件按需读取该正文；导航从不预取同级内容。在加载选定文件时，文件树保持可用，并且可以就地重试失败的读取。

目录读取保持固定到选定的包版本，并验证库存的路径、大小和 SHA-256 哈希值。安装的读取保留在已解析的插件根目录中，拒绝不安全的链接，并拒绝更改的插件版本。两个路径都保留文件计数、树深度、每个文件和聚合捆绑包限制。总计限制适用​​于库存，而不是选择订单。

加载的主体和挂起的读取属于一个开放的预览和网关连接。关闭、重新打开、离开或重新连接都会停用该缓存。迟到的文件响应可以填充其自己的缓存条目，但无法更改所选文件。新的选定文件请求重新验证库存；仅重复使用已加载的实体。就地编辑的已安装文件在重新打开时可见。

## <a id="execution-model"></a> 执行模型

原生 OpenClaw 插件和网关在**同一进程内**运行。它们未进行沙箱隔离。已加载的原生插件与核心代码共享相同的进程级信任边界。

<Warning>
原生插件的影响：插件可以注册工具、网络处理程序、钩子和服务；插件错误可能导致网关崩溃或不稳定；恶意原生插件等同于在 OpenClaw 进程内执行任意代码。
</Warning>

Plugin authors must handle asynchronous errors from their own clients and sockets;
see [Handle native client errors](/plugins/sdk-runtime#handle-native-client-errors).

默认情况下，兼容捆绑包更安全，因为 OpenClaw 当前将它们视为 metadata/content 包。在当前版本中，这主要意味着捆绑技能。

对非捆绑插件使用允许列表和显式 install/load 路径。将工作区插件视为开发时代码，而不是生产默认值。

对于捆绑的工作区包名称，请将插件 id 与 npm 名称绑定：默认使用 `@openclaw/<id>`，或者在包有意暴露更窄的插件角色时，使用经批准的类型后缀，例如 `-provider`、`-plugin`、`-speech`、`-sandbox` 或 `-media-understanding`。

<Note>
**信任说明：** `plugins.allow` 允许加载 **插件 ids**；它不验证源出处或选择加载哪个相同 ID 的副本。自动发现的工作区插件不会仅仅因为该 ID 已启用或列入白名单而隐藏捆绑插件。

每个插件都会记录一次未经验证的来源警告，而其来源和记录的出处保持不变，包括跨注册表重建和配置重新加载。更改来源或出处，或者网关重新启动，会导致另一个警告。每个注册表仍然保留诊断信息以供检查`openclaw plugins inspect <id>`。

对于有意的本地覆盖，请使用 `plugins.load.paths` 选择插件路径。跟踪的全局安装也可以覆盖普通的捆绑副本。在源安装上，使用主机构建的插件保留优先于跟踪的全局变量的优先级，包括在未设置 `OPENCLAW_DEV_SOURCE_ROOT` 时。仅匹配包版本并不能证明注册表插件与源版本的 SDK 匹配。有关完整订单，请参阅 [ 发现优先级 ](/plugins/manifest/package-json#discovery-precedence-duplicate-plugin-ids)。

指向主机自己的捆绑插件树的配置路径或安装记录保留捆绑的来源，包括源代码和编译条目；不同的本地副本不会从其名称或白名单条目继承信任。 Checkout 运行程序自动提供开发选择器，包括编译的插件。看[开发调试](</help/debugging#dev-profile-%2B-dev-gateway-(--dev)>）。

捆绑插件信任是从源快照（加载时磁盘上的清单和代码）解析的，而不是从安装元数据解析的。损坏或替换的安装记录无法悄悄地扩大捆绑插件的信任面，使其超出实际来源声称的范围。
</Note>

## <a id="export-boundary"></a> 导出边界

OpenClaw 导出的是能力，而不是实现便利性。

保持能力注册为公开。裁剪非契约型的辅助导出：

- 打包插件特定的辅助子路径
- 不打算作为公共 API 的运行时管道子路径
- 供应商特定的便利辅助工具
- setup/onboarding 帮助程序是实现细节

预留的内置插件辅助子路径已从生成的 SDK 导出映射中移除。将所有者特定的辅助工具保留在所属插件包中；仅将可复用的宿主行为提升为通用 SDK 契约，例如 `plugin-sdk/gateway-runtime`、`plugin-sdk/security-runtime` 以及注入的插件 API 能力。

## <a id="internals-and-reference"></a> 内部实现与参考

关于加载管道、注册表模型、提供方运行时钩子、Gateway HTTP 路由、消息工具模式、通道目标解析、提供方目录、上下文引擎插件，以及添加新能力的指南，请参见 [插件架构内部](/plugins/architecture-internals)。

## <a id="related"></a> 相关内容

- [构建插件](/plugins/building-plugins)
- [插件清单](/plugins/manifest)
- [插件 SDK 设置](/plugins/sdk-setup)
- [上下文引擎](/concepts/context-engine)
- [Plugin Runtime](/plugins/sdk-runtime) - `api.runtime` 帮助程序插件调用
