---
summary: "OpenClawPluginApi 上的提供者、存储、工作人员和嵌入注册"
title: "插件SDK能力注册"
sidebarTitle: "能力注册"
read_when:
  - "您正在注册推理、媒体、搜索或转录提供商"
  - "您正在实施云工作者提供商生命周期"
  - "您正在注册嵌入提供商"
  - "您正在实施存储位置传输"
---

`OpenClawPluginApi` 上的功能注册器以及工作线程、存储或嵌入提供者必须满足的运行时合约。 [插件SDK概述](/plugins/sdk-overview)的一部分。

## <a id="capability-registration"></a> 能力注册

| 方法                                           | 注册内容                                                                 |
| ------------------------------------------------ | --------------------------------------------------------------------------------- |
| `api.registerDecisionProvider(...)`              | Typed decision inference with V1 or prepared V2 execution                         |
| `api.registerProvider(...)`                      | 文本推理（LLM）                                                              |
| `api.registerWorkerProvider(...)`                | 云工作器生命周期租约                                                     |
| `api.registerStorageProvider(...)`               | 命名位置的不透明对象存储                                         |
| `api.registerModelCatalogProvider(...)`          | 文本和媒体生成的模型目录行                                  |
| `api.registerAgentHarness(...)`                  | [实验性](/plugins/sdk-agent-harness) 原生代理执行器（Codex、Copilot） |
| `api.registerCliBackend(...)`                    | 本地 CLI 推理后端                                                       |
| `api.registerChannel(...)`                       | 消息传递渠道                                                                 |
| `api.registerEmbeddingProvider(...)`             | 可复用的向量嵌入 provider                                                |
| `api.registerSpeechProvider(...)`                | 文本转语音 / STT 合成                                                    |
| `api.registerRealtimeTranscriptionProvider(...)` | 流式实时转录                                                  |
| `api.registerRealtimeVoiceProvider(...)`         | 双工实时语音会话                                                    |
| `api.registerMediaUnderstandingProvider(...)`    | Image/audio/video分析                                                        |
| `api.registerTranscriptSourceProvider(...)`      | 实时或导入的会议记录源                                        |
| `api.registerImageGenerationProvider(...)`       | 图像生成                                                                  |
| `api.registerMusicGenerationProvider(...)`       | 音乐生成                                                                  |
| `api.registerVideoGenerationProvider(...)`       | 视频生成                                                                  |
| `api.registerWebFetchProvider(...)`              | 网页获取 / 抓取 provider                                                       |
| `api.registerWebSearchProvider(...)`             | 网页搜索                                                                        |
| `api.registerCompactionProvider(...)`            | 可插拔的转录压缩后端                                           |

`openclaw/plugin-sdk/speech-provider` exports `buildGradiumSpeechRequestBody`
and `DEFAULT_GRADIUM_VOICE_ID` for native unary speech. The payload helper
preserves `only_audio: true`, the native voice and output format, and encoded
padding settings. Direct and catalog-scoped proxy providers share this payload;
each transport retains its own credential and destination policy.

与入站通道共享帐户命名空间的转录源提供程序使用该通道 ID 和共享帐户解析器声明 `accountOwnership` 描述符。然后，OpenClaw 会忽略同一通道捕获的模型选择的帐户 ID，绑定受信任的入站帐户，并将其记录为会话所有者以供以后的生命周期操作。解析器还会在 OpenClaw 开始或持续实时捕获之前选择省略的帐户。它会验证已绑定的受信任帐户而不重定向它，并在不存在唯一的有能力的帐户时返回可操作的类型错误。配置的自动启动必须提供一个非空源帐户或使用此描述符解析一个。 OpenClaw 在保留启动或调用提供程序之前拒绝不明确或未解决的所有权。提供程序别名仅是查找名称，不得用于此声明。

### <a id="storage-providers"></a> 存储提供商

从 `openclaw/plugin-sdk/plugin-entry` 导入 `StorageProvider`、`StorageProviderOpenParams`、`StorageBackend` 和 `StorageObjectInfo`。向 `api.registerStorageProvider(provider)` 注册传输并在 `contracts.storageProviders` 中声明其 `id`。未声明的 ID、重复的 ID 和核心拥有的 `filesystem` ID 将被拒绝。配置的 `storage.locations.<name>.provider` 会自动启用其捆绑所有者，并遵守显式插件禁用和拒绝规则。外部插件仍然需要显式启用。

提供程序具有 `id`、`label`、返回面向用户的错误的可选同步 `validateSettings(settings)`、可选 `describeTarget(settings)` 和异步 `open(params)`。 `describeTarget` 返回非秘密显示目标或 `undefined`。它必须是纯粹且同步的：从没有 I/O 或秘密解析的设置中导出目标。配置列表仅针对内置提供程序或提供的注册表中已存在的提供程序调用它；他们从不激活插件或打开后端来描述目标。否则，`displayTarget` 被省略。

内核向 `open` 传递位置名称、只读设置、可选中止信号和 `resolveSecret(ref)`。通过该回调解析凭证；秘密轴承设置必须包含 SecretRefs。返回具有非秘密 `displayTarget` 的后端和以下方法：

| 方法                                        | 契约                                                                                                  |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `probe({ signal }?)`                          | 返回可选的 `freeBytes` 和 `totalBytes`。                                                             |
| `putObject(key, body, { sizeBytes, signal })` | 使用 `AsyncIterable<Uint8Array>` 并返回存储的字节数。切勿覆盖现有密钥。 |
| `getObject(key, { signal }?)`                 | 返回字节流，或者对于不存在的对象返回 `undefined`。                                                |
| `statObject(key, { signal }?)`                | 返回 `{ key, sizeBytes, modifiedAt? }` 或 `undefined`。时间戳使用毫秒。                    |
| `listObjects(prefix, { signal }?)`            | 前缀下的流对象元数据。                                                                |
| `deleteObject(key, { signal }?)`              | 删除对象。                                                                                        |
| `close()`                                     | 可选的异步资源清理。                                                                   |

`sizeBytes`（如果提供）是准确的。当后端支持时使用原子条件创建；否则首先检查现有对象并记录比赛。在整个流式传输过程中遵守中止信号并保持内存有限。核心在调用传输之前验证密钥：ASCII 字母、数字、`.`、`_` 和 `-` 的斜杠分隔段，不包括 `.` 和 `..`，没有空段、前导斜杠或反斜杠，最多 512字节。

提供者存储不透明字节。 Core 拥有位置初始化、标记身份、命名空间、加密和健康分类；消费者自己的保留。提供商不得创建或解释位置标记或暴露 `displayTarget` 或错误中的凭据。请参阅 [ 存储位置 ](/concepts/storage-locations)。

### Repository preparation integrations

A deployment can select an optional repository policy with
`gateway.repositoryIntegration`. The plugin declares
`contracts.repositoryIntegrations: ["repository"]` and calls
`api.registerRepositoryIntegration(...)` with the version 1
`RepositoryIntegration` contract from `openclaw/plugin-sdk/plugin-entry`.
Registration alone does not select it. A selected owner that is missing,
disabled, unloaded, or disposed blocks admission rather than falling back.

The integration interprets authenticated connection metadata and admits source
access for worker repository preparation with native, GitHub App, and managed
OAuth or PAT credentials. Selecting a managed profile does not bypass policy:
admission runs before refresh or profile lookup, while the native managed-profile
owner retains credential reading and rotation. Policy admission does not request
a native bearer for a managed profile. Its `withIdentity` callback
receives the original caller, exact session and request binding, current profile
reader, and a live `assertCurrent` guard. Check that guard after awaited policy
work and immediately before effects. The native issuer retains signing keys;
policy receives only public App selection facts. Returned credential callbacks
remain bound to the plugin instance and stop working after its disposal.

Dispatch carries this admission through cold provisioning, prepared-workspace
binding, and repository checkout. A fresh authenticated chat can supply a new
admission for redispatch; previous dispatch callbacks cannot be reused after the
request finishes. Credentials and callbacks are never stored in environment
snapshots or sent over RPC. The dispatch owner revokes temporary App credentials
on success or failure. The `preparedCapacity` descriptor is `"image"` or
`"repository"`; native preparation and capacity accounting remain host-owned.
This contract does not replace publication policy or enable a standing reserve.
Without a selected integration, native credential and trusted-proxy behavior is
unchanged.

### <a id="worker-providers"></a> Worker 提供商

`destroy({ leaseId, profile, signal?, onCleanupAccepted? })` must resolve only after physical teardown is proven. A provider can set `supportsCleanupAcceptance: true` and call the optional `onCleanupAccepted()` notification once cleanup is accepted and no longer needs the session, or once a provider-owned teardown capture is claimed. The Gateway shuts down session work before supplying this callback, then may complete reclaim while the environment remains `destroying`. The existing lifecycle owner retains the destroy operation, its deadline, and restart recovery. Later rejection records a visible, retryable cleanup failure; it must not be swallowed. The callback is only a notification for this invocation, not authorization for later work. Providers without the capability keep their existing blocking teardown path. Direct environment destruction still waits for confirmation.

The optional teardown `signal` aborts at the provider deadline and when reconciliation is interrupted by shutdown or suspension. Forward it through capture, stop, and post-stop cleanup; wait for owned commands to settle before rejecting. Rejection retains the recorded lease and cleanup intent for startup retry. A provider that cannot cancel remains owned until its actual operation settles; timeout alone never proves release.

The bundled Crabbox provider requests `stop --wait=false`, notifies acceptance, and then uses a waiting `stop` within the same bounded cleanup budget to confirm release. Direct backends that reject asynchronous stop retain blocking cleanup. Terminal or unrecognized inspection results alone do not prove that all provider resources have been released.

工作人员提供商还必须在 `contracts.workerProviders` 中声明其 ID。

可选的同步 `resolveDisplayId(profile)` 挂钩提供非秘密后端显示 ID 用于选择器演示。返回 1–64 个小写 ASCII 字母、数字或连字符，以字母开头（例如，`aws`）。从本地验证的设置中派生出来；请勿运行命令、读取凭据或进行网络调用以进行品牌宣传。现有的配置文件目录通过其 provider/settings 快照缓存了这一装饰事实。丢失、无效或抛出的元数据将被忽略，而不隐藏配置文件或其计算机选择。 `environments.list` 将其投影为可选 `providerDisplayId`，从不设置。路由 `providerId`、配置文件 ID、权限和分配行为保持不变。 Crabbox 使用经过验证的后端提供程序，因此名为 `production` 的配置文件可以显示 AWS，而无需从其名称猜测。提供者可以实施 `maintain({ profiles, signal, assertCurrent })` 进行有界清理，该清理必须在没有活动租约的情况下继续进行。网关从其现有的定期工作扫描中为启用的、配置的提供者调用它，与分配和协调等待分开。 `profiles` 包含提供商当前配置的配置文件的克隆设置。在外部影响之前和在持久突变之前等待工作之后立即致电 `assertCurrent()`；当调用稳定、其配置或注册更改或网关停止时，权限结束。遵守 `signal` 并仅在拥有的命令停止后进行结算。提供商的插件服务还必须在一代更换期间取消并耗尽维护。吊钩不得将运行能力或维护视为用户需求；保留和清理政策仍然由提供商拥有。

核心在 `provision(profile, operationId, options?)` 之前坚持持久意图。提供程序在外部分配之前验证设置和任何可选的 `options.machineClass`、`options.os` 和 `options.executionMode`，并抛出 `WorkerProviderError` 以永久拒绝配置文件。 `provision` 对于相同的操作id和选择的执行模式必须采用相同的租约；重试不能默默地改变模式。如果提供者拥有的设置在分配和清理不确定后失败，则抛出 `WorkerProviderError.cleanupIndeterminate(leaseId, provisionError, cleanupError)` ，以便核心保留已知的租约并协调拆卸而不是重放供应。如果提供者确认清理已完成，则抛出 `WorkerProviderError.cleanupComplete(leaseId, provisionError)`。核心完成本地拆卸，包括节点注册停用，并将原始错误报告为 `provider_failure`。配置意图变为终端。仅在证明操作的分配释放或权威缺席并且其租赁清理命令已解决后，报告才会确认清理。单独保留的检查点、图像退役和捕获恢复义务仍然由提供商拥有；该信号不会清除它们。普通错误保留不确定的分配，以便使用相同的操作 ID 进行重放。提供者可以使用异步 `listMachineOptions(profile)` 公开流程稳定的选择器元数据；当配置文件没有有意义的机器选择时，请省略该钩子。机器选件包含 `id`、`label`、可选 `os`、可选正整数 `cpu` 和 `memoryGb` 以及可选 `default`。不带 `os` 的选项适用于每个公布的操作系统。可选的异步 `listOperatingSystems(profile)` 挂钩返回提供者拥有的 `{ id, label, default?, disabledReason? }` 选择。可选的 `disabledReason` 使不可用的目标保持可见但不可选择，并提供修复提示（1-256 个字符，周围没有空格）。提供商仍然在分配之前验证目标可用性；选择器元数据不授权配置。插件作者可以从 `Awaited<ReturnType<NonNullable<WorkerProvider["listOperatingSystems"]>>>[number]` 派生项目类型或声明本地结构类型；没有公共 `WorkerOperatingSystem` 导出。核心将 OS id 视为不透明字符串；插件拥有自己的意义和验证。 `environments.list` 为每个配置文件提供最多 64 个机器选项和最多 8 个操作系统，当只有一个选择时，将省略操作系统列表。会话放置提供程序按以下固定顺序声明一个或两个当前 `supportedExecutionModes` 值：`["worker-turn"]`、`["remote-exec"]` 或 `["worker-turn", "remote-exec"]`。空列表、重复值、未知模式和无法识别的订单将被拒绝。 `worker-turn` 需要节点租用； `remote-exec` 接受节点租赁或现有的 SSH 租赁。省略不宣传任何放置模式，同时保留直接的环境生命周期调用。没有会话的直接环境创建不提供执行模式，因此提供者保留其有意的默认设置；捆绑的 Crabbox 提供程序默认为 `worker-turn`。其配置可以合理地超过核心的五分钟默认值的提供商可能会从 `resolveProvisionTimeoutMs(profile, options?)` 返回正的毫秒预算；包括该范围内的收购、提供商拥有的设置和清理。 `resolveDestroyTimeoutMs(profile)` 声明了等效的拆卸预算，包括在确认发布之前捕获快照或其他提供商拥有的工作。核心使用该预算来进行所请求的拆卸和引导失败清理；显式服务超时覆盖优先。预算必须是平台计时器限制内的正安全整数。内核从持久环境记录中向 `provision` 和 `prepareProvision` 提供可选的 `options.profileId`。它识别配置的配置文件以进行显示，包括配置文件更改或删除后的重播；它不会更改分配标识或替换冻结的设置快照。

An optional `options.signal` tells the provider to stop the current provisioning attempt. It can abort because the caller cancelled or because the Gateway is shutting down. Forward it to acquisition, project preparation, setup, readiness, and enrollment waits, and settle active commands before rejecting; a caller-visible timeout or abort is not proof that a provider child exited or a lease was released. Compose it with project, runtime-preparation, and enrollment signals instead of replacing it with a narrower grant's signal. Keep cleanup on its independent, uncancelled lifecycle authority. Providers that cannot stop promptly remain owned until their real operation settles.

An aborted signal alone does not request machine destruction: providers must preserve allocations for replay with the same operation ID. For a cancelled attempt, core records destruction intent only for an explicit cancellation or destroy request, then resolves the exact operation's allocation before normal teardown. Gateway shutdown preserves the operation ID and recorded lease for restart adoption without recording destruction intent. Runtime-preparation or enrollment closure likewise stops that work without authorizing allocation destruction.

提供者可以实现 `prepareProvision(profile, operationId, options?)`，返回分配函数 `() => Promise<WorkerLease>`。准备可以验证本地设置并读取配置，但不得分配、更新、修改资源、注册节点或调用项目准备。核心在准备期间在 `requested` 中保持新鲜环境，并在调用返回函数之前立即记录 `provisioning`。准备好的事实仍保留在该调用中；不要在分配函数中重新读取配置。新的准备失败不需要提供者拆卸。重放准备失败仍然不确定，因为先前的调用可能已经分配。取消或超时会丢弃准备好的函数。没有此挂钩的提供商保留现有的 `provision` 合约；实现它的提供者应该将其直接 `provision` 入口点委托给相同的准备和分配流程。

对于提供商拥有的 SSH 身份解析，核心提供可选的 `request.assertCurrent` 回调。它检查当前租约和本地身份调用；初始化 SSH 调用者还将其绑定到其准备生命周期。解决后或调用者可见的超时后，核心会拒绝迟到的身份结果并关闭保留的回调。无需功能声明即可继续支持旧版解析器；他们可能会在等待之后的进一步效果之前调用回调，但核心无法阻止忽略它的解析器中的内部效果。这不会改变配置、更新或清理权限。

每个工作提供者都必须实现 `resolveAllocation(profile, operationId)`，返回 `{ leaseId: string; sharedHost: boolean }` 进行精确操作。即使指定的配置文件发生更改或删除，核心也会传递冻结的设置快照。句柄标识清理目标；它并不能证明机器已创建或运输已准备就绪。解决方案不得分配、启动、更新、运行安装程序、读取安装程序机密、注册节点或等待可用性。如果无法安全解析身份，则抛出该异常。当在记录供应结果之前请求销毁时，核心将保留该句柄与现有的拆卸状态，并调用 `destroy`，而不重放 `provision`。 `destroy` 仍须证明发布或权威缺席。这两个调用在任何早期的提供程序操作之后都保持序列化，直到它实际解决为止，包括在调用者可见的超时之后。

对于节点提供商，核心向 `resolveProvisionTimeoutMs` 和配置提供可选的 `options.nodeBootstrapTimeoutMs`。这是每个运行时-preparation/enrollment 阶段核心拥有的最大值，包括引导后的连接等待；为提供商可能运行的每个阶段保留一次。拨款是在分配后到达的，因此它们的大小无法确定最初的外部截止日期。每个运行时或注册授权都提供可选的 `bootstrapTimeoutMs`，这是从其实际工件（下载两个档案时的组合字节）派生的命令窗口。在保留的外部预算内使用该窗口执行命令，将诊断和清理分开。这些可选事实保留了现有提供者源的兼容性；它们带有计时策略，而不是权限、过期或重试许可。

注册云节点的提供商设置`requiresNodeEnrollment: true`，并在分配机器后调用`options.beginNodeEnrollment()`。返回的 `WorkerNodeEnrollment` 提供 `displayName`、`openclawVersion`、可选的注册生命周期 `signal`、`waitForDeviceId()` 以及 `mode: "connect"` 以及 `setupCode` 和 `setupId`，或者`mode: "resume"` 与绑定的 `deviceId`。其所需的 `nodeBootstrap` 包含网关准备的运行时存档的 `url`、秘密承载 `token`、`sha256`、`bytes`、`openclawVersion`、`enabledPluginIds` 和可选的 `tlsFingerprint`。下载确切的存档，验证其大小和摘要，安装其目标平台依赖项，并在连接之前在节点的隔离状态下启用列出的插件。不要仅根据匹配版本替换全局包或注册表包。将下载和注册凭据保留在命令参数、日志、npm 和启动的节点环境之外；当 `signal` 中止时取消工作。下载权限属于实时注册尝试，而不是单独的 URL 或摘要。连接后，从节点租约中的`waitForDeviceId()`返回设备标识。有关源代码构建、工件重用和代理要求，请参阅 [ 捆绑包安装 ](/gateway/cloud-workers#bundle-installation)。 Bootstrap 安装不会授权节点命令或替换调用策略。

Providers may implement optional `resumeNode({ leaseId, profile, deviceId, nodeBootstrapSha256, openclawVersion, platform, signal, assertCurrent })` for same-machine process recovery. Core calls it only for an exclusively attached dedicated lease with a saved runtime identity and no current node runner, after an active, explicitly dedicated inspection. `platform` is the saved preparation target, not the profile's current default. Revalidate `assertCurrent()` after awaits and immediately before effects; honor cancellation and settle owned commands before returning. Verify the retained runtime and enrolled device, and restart only after confirming the matching process is absent. A live process owns reconnect. Never allocate, reinstall, pair, run repository setup, mutate workspace files, or replay input. Missing capability or saved runtime identity retains ordinary reconnect behavior. Failure preserves the lease and workspace for retry.

捕获可重复使用的项目图像的提供商可以声明 `supportsProjectPreparation(profile, machineClass?, os?)`。可选的放置覆盖是字符串；机器级参数保留其现有位置，因此旧的提供程序仍然兼容。在决定是否支持准备时使用这些覆盖。对于符合条件的 Git 放置，核心会在分配之前保留项目标识和固定的基本提交，然后提供 `options.project`。在分配的机器上调用其`prepare({ runScript, upload })`适配器；核心拥有有界的 Git 传输、干净的签出验证和缓存布局，而提供者拥有命令和文件传输。尊重 `project.signal` 并致电 `project.assertCurrent()` 围绕等待的提供商工作。保留的回调在配置尝试关闭后拒绝。项目密钥的范围仅限于网关和存储库，包括链接的工作树。仅存储库源还绑定存储库实例和当前共享读取身份； core 重新验证可见性和访问权限。公共资源无需工作人员凭据即可获取。私有源使用网关拥有的经过身份验证的临时对象存储，并通过同一适配器仅传输经过验证的 Git 包；提供者脚本和上传永远不会收到 GitHub 凭证。公共和私有源具有单独的项目密钥，无需更改其持久源字段。未进行项目准备的提供商在注册后保留普通结帐。会话编辑和 Git 凭据不包括在准备好的基础中。

可选的`project.label`是显示元数据，不影响项目密钥。本地快照保留来自 `origin` 远程的规范化 `host/owner/repo`，或者在无法解析存储库标签时保留项目根基本名称；该标签在重播时保留。当核心将项目传递给提供者时，存储库项目从其承认的标准化 URL 中派生出相同的标准化标签。

Providers that can retain completed setup on dedicated nodes also implement `resolvePreparationTarget(profile, machineClass?, os?)`, returning the effective machine class and platform, plus architecture when known. Providers can also return `profileKey`, a SHA-256 digest of their resolved disk and boot settings, excluding runtime artifacts and lease policy. Core uses that fingerprint for snapshot compatibility; providers that omit it retain conservative settings-based compatibility. Core combines the target facts with the project identity, setup recipe, workspace protocol, and preparation contract version. The separate ready-worker key also binds the profile and current runtime artifacts before allocation; an unbound checkout can be refreshed to a different commit. When `options.project.preparation` is present, call `prepare` with `runScriptWithBudget(createScript, signal)` as well as the existing transport methods; pass the command's remaining millisecond budget to the renderer before running repository code. Honor a returned `captureRequired: true` even when an older image has the same commit and runtime, while preserving the selected image generation's capture authority. The node lease returned by `provision` must include `sharedHost: false` to attest dedicated ownership; `true` or an omitted field is rejected before prepared-workspace registration. Core preserves the supplied boolean through lease validation. Core registers the returned workspace and manifest identities after enrollment, then binds them once to the exact session. On an already enrolled provision retry, call `project.inspectPreparedWorkspace({ runScript })` to recover the existing completion facts without transferring, executing setup, or capturing. Missing or changed completion fails visibly; it cannot become a new pristine baseline.

Providers can implement `refreshPreparedProject({ leaseId, profile }, project)` to reuse an enrolled, available ready worker whose prepared commit differs from the requested commit. The `project` argument has the same contract as `options.project`: call its `prepare` callback through the existing transport and honor `signal` and live `assertCurrent()` checks before effects and after awaits. Do not allocate, capture a snapshot, or enroll again. Core matches the repository, setup recipe, profile, and runtime, rechecks repository access, and prefers an exact-commit reserve. After refresh, core publishes the new manifests through the node's prepared-workspace owner, which accepts replacement only while the workspace is available and unbound. Refresh failures retire the reserve and fall back to ordinary provisioning; cancellation and lost authority still abort. Providers without this operation retain exact-commit adoption.

Refresh uses the existing project content-update rules: detected dependency installation and explicit setup scripts rerun when content changes; devcontainer `updateContent` reruns while `onCreate` outputs remain retained. A failed detected install remains best effort, just as for snapshot forks; declared setup failures reject refresh. A provider must not turn a returned `captureRequired` into snapshot capture during this operation, or treat `captureSkipped` as a new fatal error.

Core 提供 `options.nodeRuntimeIdentity` 作为无授权准备事实：节点存档 SHA-256、执行模式和工作线程存档 SHA-256（当项目准备保留该存档时）。在确定捕获的运行时内容是否是当前内容时比较此标识；版本字符串不够。核心根据这些准备好的字节检查稍后的运行时和注册描述符，并在身份更改时关闭其授予。

参与准备项目就绪容量的提供商实施 `resolvePreparedIdleTimeoutMs(profile)`，从其现有空闲策略中返回正安全毫秒持续时间，或在不支持储备时返回 `undefined`。 `options.project.preparation`还携带`purpose`（`"session"`或`"reserve"`）和始发`demandAtMs`；重复分配必须保留两者。储备准备和补充不会创造新的需求。激活成功后，核心可以调用`notePreparedDemand({ leaseId, profile }, { preparationKey, demandAtMs })`。仅更新该租约选择或生成的确切图像生成；时间戳和匹配摘要并不授权更改另一代。该钩子仅记录元数据；它不得分配、捕获或更新工人。当就绪容量被禁用时，仍然记录成功的前台需求。分配和分叉时间戳不会建立成功的前台需求。在激活之前保持新捕获的前景图像的需求未设置，同时保留其制作者的实际生成收据直到确认源停止。

在普通注册或项目捕获之前，调用 `options.prepareNodeRuntime()` 即可获取工件访问权限，而无需创建节点标识或注册代码。结果包括 `nodeBootstrap`、`workerBundle` 和操作取消 `signal`。工作线程存档描述符在已安装的节点包中提供 `url`、秘密 `token`、`sha256`、`bytes`、可选 `tlsFingerprint` 和核心拥有的 `packageRelativePath`。下载并验证这两个存档，安装运行时，并在注册或捕获之前在该确切包含位置发布压缩的工作程序存档。捆绑的 Crabbox 提供程序使用相同的准备步骤进行无项目注册，将工作程序存档下载与运行时安装重叠。每个运行时包保留一个已发布的工作程序存档，排除凭据和收据，并且切勿将独立有效负载添加到精简运行时存档中。普通的经过身份验证的安装程序会验证准备好的字节并在注册后创建全新安装；原始档案不授予任何许可权限。在调用 `beginNodeEnrollment()` 之前完成捕获。开始注册、取消、更换或关闭将撤销两项准备补助金。具有不确定结果的本机捕获必须先解决或显式恢复，然后注册才能将凭据引入其源计算机。在联系提供商之前保留原始 cold/checkpoint 分配决定，保留检查点引用直到确认发布，并且在重播相同操作时切勿切换图像。

Core persists the validated profile settings with the lease and supplies that snapshot to `destroy({ leaseId, profile })`, which must be safe to repeat, and `inspect({ leaseId, profile })`, which returns `active`, `dormant`, `destroyed`, or `unknown`. This lets providers route lifecycle calls after a gateway restart or named-profile removal. SSH endpoints use a `SecretRef` for `keyRef`, never inline key material, and include a `hostKey` from trusted provisioning output as exactly `algorithm base64`, without a hostname or comment. Core pins `hostKey` and never trusts a key from the first connection. Providers may also return up to 10 ordered, unique `fallbackPorts` (integer ports from 1 through 65535, excluding the primary `port`); core validates and persists those advertised candidates for checks safe to repeat, content-addressed transfers, receipt/lock-guarded artifact installation, convergent managed-worktree mirroring, and tunnel reconnects. Ambiguous unguarded stateful commands are rejected and are not replayed across candidates. A lease may set `sharedHost: true` when the SSH account also owns unrelated processes; core then avoids host-wide process freezing during workspace reconciliation. For ordinary leases, omission retains the legacy dedicated-host behavior; prepared-workspace registration requires an explicit `sharedHost: false` in the provision result. Active inspection repeats this fact so core can reconcile provider-owned isolation for leases persisted before the field existed; tunnel startup waits for that first authoritative inspection. A provider that mints a dynamic `keyRef` can implement `resolveSshIdentity({ leaseId, profile, keyRef })`; when present, that resolver is authoritative, while providers without it use the configured generic secret resolver.
`WorkerLease.desktop` is optional and has the shape `{ protocol: "rfb"; port: number; passwordFilePath?: string; username?: string; allowsResize?: boolean; apps?: WorkerDesktopApp[] }`; `passwordFilePath`, when present, must be an absolute path on the worker (POSIX or Windows). Setting `allowsResize: false` restricts a native desktop from provider-wide virtual-display resizing. Providers report this warm-time capability from `provision`; it cannot be retrofitted onto a live lease. The owning SSH or node carrier reads the password on the worker when needed and never persists it in the Gateway store. `WorkerDesktopApp` is a closed union: `{ id: "browser"; executablePath: string; args?: string[]; cdpPort: number }` or `{ id: "terminal"; executablePath: string; args?: string[] }`. App ids must be unique, executable paths must be absolute, browser CDP ports must be integers from 1 through 65535, and the list accepts at most eight entries. Core rejects unknown ids and fields. Optional `args` are fixed by the provider and travel with its admitted launcher, never supplied by the viewer. They run without a shell on the node; each argument is NUL-free and bounded to 4 KiB, with at most 32 arguments and 8 KiB total. Gateway validation accepts POSIX and Windows absolute paths independently of the Gateway OS; the node validates its native path syntax. An optional `username` identifies the lease-owned ARD account, with its password read from `passwordFilePath` and kept transient between the node and Gateway. Managed ARD account authentication requires the node carrier; credentials never enter the browser. Ordinary host desktops retain their existing viewer-supplied ARD credentials.
Providers with renewable leases can also implement `renew(leaseId)`.

#### Retained worker disks

The optional retained lifecycle uses the generic `WorkerRetentionPolicy`,
`WorkerRetentionOperation`, and `WorkerRetentionObservation` types exported from
`openclaw/plugin-sdk/plugin-entry`. Provision options and inspection/destruction
lease inputs carry `retention?: WorkerRetentionPolicy`: version `1`, an immutable
`ownerBinding`, and finite positive `computeWindowSeconds`. Freeze this acquisition
policy before effects and preserve it on every replay and lifecycle call. Retention
requires the original `WorkerResourceReceipt`; it cannot adopt a replacement disk.

Providers may implement `setRetainedState({ leaseId, profile, resourceReceipt,
retention, operation, assertCurrent, signal? })`, returning a normalized observation.
The host persists the operation before submission: `id`, `action` (`pause` or
`resume`), and `expectedClaimRevision`. Revalidate live authority after awaits and
immediately before effects. An uncertain reply preserves that same operation and
its preconditions for retry; do not mint another operation or compute window.
Completion requires independent exact-resource and policy readback, not an
optimistic command reply. The provider owns its native claim format and API; core
receives only `claimRevision`, `state`, `computeExpiresAtMs`, and an optional
operation with phase `pending` or `observed`.

Inspection returns `retention?: WorkerRetentionObservation`. Only a verified
`running` observation within the authorized compute window qualifies as `active`.
Retained `suspended`, `transitioning`, `expired`, and `unavailable` observations
remain `dormant`, preserving disk custody. Malformed or mismatched evidence throws;
neither unknown state nor compute expiry authorizes disk deletion. Inspection,
heartbeat, and ordinary activity never open or extend a retained compute window.
Explicit destruction retains the original receipt and must still confirm release.

The bundled Crabbox adapter checks its selected executable for Linux Azure Sandbox
`session-disk-retention-v1` and `pause-resume` support before allocation. It uses
the released `crabbox.session-disk.v1` observation contract, fixed owner-binding
and lifecycle-operation flags, and no retained heartbeat loop. This seam does not
activate retention by itself. Crabbox 0.80.0 metadata alone is not end-to-end
readiness evidence: retained restart/reconnect integration remains an activation
gate, and a separately corrected development build is not a released dependency.

`inspect` must throw on transient or indeterminate failures; return `unknown` only for authoritative absence. Core can pass an optional `signal` in `inspect({ leaseId, profile, signal })` to cancel an observation during shutdown. Forward it to inspection commands and settle owned commands before rejecting; cancellation does not prove lease absence or authorize teardown. Core fences an authoritatively absent environment and invokes the normal teardown; shared or unknown host isolation still requires acknowledgment that the exact worker stopped. A shared host must not be stopped or unpaired merely to release its logical lease.

使用 `api.registerEmbeddingProvider(...)` 注册的嵌入提供程序还必须在插件清单的 `contracts.embeddingProviders` 中列出。这是用于可重用矢量生成的通用嵌入表面。内存搜索消耗这个通用提供者表面。旧的内存特定注册商和清单合同在 2026 年 8 月迁移窗口后被删除。

Bundled embedding providers can receive an optional host-injected
`acquireLocalService` hook matching the existing public
`PluginRuntime["llm"]["acquireLocalService"]` shape. It leases only the configured
local service. Forward the caller's signal, observe readiness through the optional
target callback `onReadinessWait`, and release the lease after the provider request
settles.

嵌入提供商可以使用 `EmbeddingProviderBatchRuntime` 和 `openclaw/plugin-sdk/embedding-provider-runtime-contract` 键入其异步 `batchEmbed(...)` 功能。公共合约包含批处理块和执行选项，没有主机缓存或身份元数据。除非运行时设置 `sourceWideBatchEmbed: true`，否则批次将保留在每个文件中。该选择允许内存主机提交来自多个脏内存文件的块，并在一次 `batchEmbed(...)` 调用中启用源，最多可达主机批次限制。上传 JSONL 请求文件的批处理适配器必须在上传大小上限和请求计数上限之前拆分提供程序作业。提供者必须按照与 `batch.chunks` 相同的顺序为每个输入块返回一个嵌入；当提供程序需要文件本地批处理或无法在较大的源范围作业中保留输入顺序时，请忽略该标志。

## Versioned decision data

The focused `openclaw/plugin-sdk/decisions` entrypoint provides additive V2 data
types and pure validation/conversion helpers for adapters and saved decision fixtures.
These helpers do not run a provider, collect evidence, choose a model, or issue host
authority. The existing V1 `api.runtime.decisions.evaluate` contract remains
available. V2 execution uses `api.runtime.decisions.evaluateV2` and a versioned
provider registration; importing data types alone does not authorize execution.

`DecisionContentV2` distinguishes text, JSON, image data, and stable-ID lists.
Answers preserve explicit Boolean decisions separately from P(true), nullable
choices, fractional scores, sort/tag results, per-question errors, and reported
usage. Missing estimates and costs stay missing. Independent estimates are not
normalized; categorical distributions retain their declared constraints. Data
and validation results are never permission to execute an action.

`validateDecisionBatchV2` and `validateDecisionResultV2` enforce the bounded data
contract. Result validation optionally accepts the route's declared decision
capabilities. Structural validation alone cannot prove that a provider supports
an operation, an input modality, or a reasoning mode.

The four explicit codecs are `decisionBatchV1ToV2`,
`decisionBatchV2ToV1`, `decisionResultV1ToV2`, and
`decisionResultV2ToV1`. Unsupported or unrepresentable data returns
`undefined` instead of being coerced. Malformed batch input throws
`DecisionContractError`. They preserve values rather than performing inference,
thresholding, argmax, probability normalization, or accounting estimates.

`isDecisionBatchV1Representable(batch)` validates V2 input and narrows its types
without creating a V1 request. It returns `false` for unsupported kinds, explicit
JSON scalars, or resource limits, including V1's 256-question ceiling. Malformed
input throws `DecisionContractError`. Use it when preserving V1 admission while
encoding a native protocol directly; it does not grant execution authority.

System One adapters can share `encodeSystemOneQuestions` and
`decodeSystemOneResponse` from the same entrypoint. Encoding renames Boolean
questions to native `noul`; the caller still owns input and question admission.
The strict decoder preserves native labels, scores, distributions, model identity,
and usage, requiring token counts and bounded confidence for Choice/Score/Box.
It returns an untrusted candidate, not an admitted result: always call
`validateDecisionResultV2(batch, candidate, capabilities)` before returning it.
These helpers perform no HTTP, auth, retries, or accounting.

For example, an explicit V2 JSON string cannot become V1 text without losing its
evidence kind. Rich answers, abstention, or accounting that V1 cannot represent
also cannot be silently downgraded. Compatible conversions may share readonly
input data; they do not promise an independent deep copy.

## Prepared decision execution (contract version 2)

Register `DecisionProviderV2` with `contractVersion: 2` and the provider ID declared
in `contracts.decisionProviders`. Supply its normal provider definition in the
registration's `provider` field, or register that provider first from the same
plugin. A different plugin cannot attach an executor to that provider ID.

Declare decision capabilities under `modelCatalog.providers.<id>.models[].inference`.
Set `chat: false` for typed-only models. They appear in the decision catalog and
stay out of conversational model pickers; no chat context window or token cost
needs to be invented. The documented V1 `decisionModels` manifest input is
normalized into this catalog. An explicit canonical row owns its whole contract.

Consumers call `api.runtime.decisions.evaluateV2(batch, options)` with the same
purpose, rubric version, deadline, signal and explicit decision-model selection
as V1. Optional `reasoning` must match the selected model's declared modes.
The prepared runtime resolves that exact model, normal provider credentials and
route. An explicit `@profile` selection is locked; it cannot fall through to
another account. Credentials resolve for the selected agent/profile during preparation;
provider status makes no global V2 credential-readiness claim.
V2 providers receive private prepared model/auth facts and a
required `isAdmissible()` predicate. Check it one time, when the provider starts
the request, and again after a worker queue wait or before a retry. False closes
the request. A request that passed the check may finish; revocation, deselection
and reload apply to the next request.

The host retains the request until physical provider cleanup settles, even when
cancellation or plugin reload has already revoked dispatch authority. It validates
and snapshots accepted output before returning it. Auth facts, headers and
transport overrides do not enter public results. Cost recording is a separate
consumer of accepted outcomes. V1 and V2 SDK calls, core calls, the explicit tool,
and the tool prefilter record validated usage once after their final caller
checks pass. Rejected, retired or cancelled results produce no usage event.
Accounting uses the selected provider/model without auth profile suffixes and
the explicit operation agent. Only plugin calls carry a calling-plugin identity.
Reported USD costs, including zero, win over prepared token rates. Unknown route pricing stays
unknown. Estimates enter accounting only; returned usage keeps provider facts.
Missing usage and native-unit-only usage do not emit token/cost events.

The core `decision_evaluate` tool also uses V2 execution. Omit `contractVersion`
for the existing Boolean/Choice/Score input shape, or set `contractVersion: 2` for
tagged text, JSON, image or list state and the provider's declared native question
types. Box questions require image state and return normalized `top`, `bottom`,
`left`, and `right` edges; use a separate Boolean question to check presence.
The tool exposes accepted native answers, abstention,
per-question errors, metadata and usage without V1 result narrowing. Existing V1
providers continue through the lossless input/result bridge. Automatic consumers
that still use V1 retain their own fallback behavior when a native result cannot
be represented without loss.

V1 and V2 callers can use either provider version when the pure SDK codecs can
represent the entire batch and result without loss. Native abstention, images,
sort/tag/box questions or other unrepresentable data return `unsupported-input`
across the V1 boundary. They never become fabricated probabilities or labels.
Existing V1 providers retain their documented execution contract. External
plugins adopt V2 only after a host release exports the required V2 SDK surface.

### Provider implementation boundaries

Provider plugins own model eligibility, native input limits, answer semantics,
and HTTP or worker execution. Keep these decisions in the plugin when separating
its adapter, codec, and executor:

| Responsibility                                                                       | Owner                   |
| ------------------------------------------------------------------------------------ | ----------------------- |
| Versioned evidence, questions, answers, validation, and lossless conversion          | Decision data contracts |
| Consumer identity, model policy, selection, and accepted usage                       | Runtime coordination    |
| Capacity, deadlines, circuit state, version bridging, and physical settlement        | Provider host           |
| Selected route, capabilities, agent/profile credentials, and private transport facts | Prepared inference      |
| Native protocol mappings, provider eligibility, and transport or worker execution    | Provider plugin         |

Register through `api.registerDecisionProvider` and import contracts from
`openclaw/plugin-sdk/decisions`. The prepared adapter projects the selected
model, auth, request, and lifetime facts into plugin-local execution. Pure codecs
encode requests and decode native responses without resolving credentials,
selecting routes, performing I/O, or recording usage. Consumers continue to use
`api.runtime.decisions.evaluateV2`; they do not construct provider contexts.
Preserving V1 admission with `isDecisionBatchV1Representable` does not require
converting native execution or results through V1.

For HTTP adapters, retain complete prepared request metadata when checking
responses for reflected credentials. The existing
`createProviderCredentialMatcher` helper from `openclaw/plugin-sdk/provider-http`
can account for replacement-auth headers and prefixes, plus configured header
names. Structural result validation cannot detect leaked credentials. Check
admission when the request starts and after a queue wait. Await
response/transport release before settling the operation.

## <a id="decision-models-(contract-version-1)"></a><a id="decision-models-contract-version-1"></a> 决策模型（合约版本1）

从 [ 决策模型 ](/concepts/decision-models) 开始，了解模型选择、配置和 Choice/Score/Boolean 标题示例。本节定义了提供者和消费者 SDK 合约。

`api.registerDecisionProvider({ id, contractVersion: 1, isReady, evaluate })` 注册一个可选的决策提供程序，与会话模型提供程序和代理工具分开。在清单`contracts.decisionProviders`中声明ID；重复的 ID 将被拒绝。注册和可选`isReady()`必须是本地、同步且无网络的。从 `openclaw/plugin-sdk/decisions` 导入类型。

Consumers call `api.runtime.decisions.evaluate(batch, { agentId?, purpose, priority?, rubricVersion,
timeoutMs, signal, assertCurrent? })`. Pass `assertCurrent` when the batch carries
data under a revocable grant: the host calls it before preparation, at every
physical dispatch and retry, and before completion, and a throw rejects the call
so nothing more is sent. State and rubric entries are finite JSON. Use plain objects
and arrays; custom prototypes, serialization hooks, and getters are rejected on
both request and response boundaries. Choices preserve
all offered labels and probabilities; the chosen label is the provider's decision
and need not equal the largest rounded probability. Consumers choose whether to
use that label or an explicit distribution policy. Ordered scores are fractional
estimated zero-based positions, with index-aligned probabilities; Boolean answers
carry `probabilityTrue`. The host validates the entire batch atomically: exact answer
keys, finite probabilities in [0, 1], positive distribution mass, and scores within
the submitted rubric. Reported probabilities may be rounded and need not sum
exactly to one; scores need not equal the expectation of that rounded distribution.
The host preserves those values. Consumers that require normalized weights must
apply their own explicit policy. Provider confidence is a provider-specific metric,
not calibrated correctness. Results include model, optional token usage, and local
rubric and runtime-generation provenance.

将 `agents.defaults.decisionModel` 设置为显式 `provider/model` 引用。未设置或为空表示关闭。 `agents.entries.<id>.decisionModel` 覆盖全局默认值；空代理值会禁用该代理的决策。没有自动对话模型后备。选择使提供者可供受支持的消费者使用。消费者拥有自己的特征激活和证据选择；仅提供程序配置不会安排后台工作。发送给所选提供商的证据可能会产生正常使用费。插件禁用获胜；单独安装工具或凭证并不会选择提供商。供应商适配器拥有传输和特定于模型的翻译；没有供应商是核心依赖项。

[ONNX 插件](/plugins/onnx) 提供本地分类器； [TypeSafe AI 插件](/plugins/typesafe) 提供托管 Jev 和本地 System One 适配器，包括 Kev。这两个插件都需要单独安装、显式设置和角色选择。

### <a id="calling-from-a-third-party-plugin"></a> 第三方插件调用

与 `api.runtime.llm.complete` 一样，`api.runtime.decisions.evaluate` 允许插件使用主机配置的提供程序而不处理其凭据。消费者不需要提供商的 SDK、API 密钥、SecretRef 或提供商注册。只有提供者插件注册 `contracts.decisionProviders` 并拥有其供应商传输和准备好的凭证输入。这并不能使会话模型凭证与决策提供者凭证互换。

操作员必须启用并配置提供商插件并选择 `agents.defaults.decisionModel`（或代理覆盖）。第三方插件拥有其功能的激活、证据选择以及发送该证据的权限。仅仅拥有凭证不能激活后台收集或支出。

The host applies the registered consumer plugin's `allowedCompletionModels`
policy from `plugins.entries.<consumer-id>.llm` before provider dispatch. An empty
or invalid-only list denies all models; `["*"]` permits any model at this policy
layer. Pass the operation's owning `agentId` as before; omitting it selects the
global decision role, even inside an agent operation. Unlike the agent-bound LLM
runtime, Decision calls select their owner explicitly and do not require
`allowAgentIdOverride`.

A configured decision role is not a caller model override, so `allowModelOverride`
and the override-only `allowedModels` do not gate it. The agent's conversational
`modelPolicy.allow` is not an all-completion restriction. Current Gateway operator
model policy remains independently enforced, including revocation and cancellation.
Request fields cannot substitute consumer identity or another plugin's policy.
Authorization failures throw rather than return an `unavailable` fallback outcome.
The built-in decision tool uses its host-bound agent rather than a public override.

从实时插件工具、挂钩或其他拥有的操作调用，携带其取消信号：

```ts
const outcome = await api.runtime.decisions.evaluate(
  {
    state: { message: "Can you help me with this?", directlyAddressed: true },
    questions: {
      respond: {
        type: "boolean",
        instructions: "Is this message asking the assistant to respond?",
        criteria: {
          true: "The message asks the assistant to respond",
          false: "The message does not ask the assistant to respond",
        },
      },
    },
  },
  {
    agentId, // The agent that owns this operation; omit only for global-default selection.
    purpose: "example-plugin.response-eligibility",
    rubricVersion: "1",
    timeoutMs: 1500,
    signal,
  },
);
```

`ok` 结果包含经过验证的答案、model/usage 和 provider/rubric/runtime 出处。它是消费者决定的证据，而不是发送消息或执行其他效果的许可。 `unavailable` 结果包含了消费者现有回退的原因。不要发现取消或关闭权限错误并将其转变为后备工作。

提供者在其评估上下文中接收选定的 `model` 和可选的 `agentId`。并发的 agent/model 选择共享提供者的健康状况，而不会相互退出。更改后的选择会在返回受影响的请求之前对其进行隔离。

Automatic consumers check the Labs opt-in at provider dispatch. Disabling it
stops future evaluations, not already-dispatched work or use of its result. The
host supplies `context.isAdmissible()` for ongoing consumer authority, model
selection, and provider configuration/credential generation checks; the Labs
toggle is not part of those ongoing checks. Providers performing external I/O
call it when the request starts, and again after a queue wait or before a retry.
A request that passed the check may finish. A false result closes
that evaluation; a thrown authority assertion is terminal. The host remembers
either observation across provider cleanup, so revocation cannot become a provider
health failure or a later successful result. Omission preserves explicit
`decision_evaluate` calls and older-host compatibility; it is not a Labs check for
explicit calls. The shared Decision HTTP executor makes this check for each request.
The host still checks before provider dispatch and before returning results, but
cannot prevent I/O in third-party providers that ignore this callback. Local ONNX
inference retains its existing signal-controlled worker lifecycle; it does not
transmit evidence to an external service.

消费者共享所选提供商的主机拥有的并发性、电路和凭证刷新生命周期；每个插件不会创建自己的提供程序客户端。不会将任何凭证返回给消费者。无论调用者是内置的还是第三方的，提供程序设置和刷新都使用相同的准备好的秘密路径。

The host admits at most four requests, with no queue and a 30-second maximum.
`priority` defaults to `"requested"`. Set `"optional"` for opportunistic assistance:
it returns `overloaded` when three requests are already in flight, leaving the
fourth slot for requested evaluations. Purpose strings do not determine priority.
All requests retain their slots until the provider physically settles, including
after cancellation. Consumers can request shorter deadlines and choose their own fallback policy.
The caller's `timeoutMs` includes runtime preparation. Expired preparation never
starts a provider evaluation; otherwise the provider receives the remaining budget.
The call still waits for physical cleanup, which can outlive the deadline.
Three transport, rate-limit, or invalid-response failures open a ten-second circuit;
recovery admits one trial. Retry-After is bounded to one minute. Authentication
failures return to the caller without opening the shared provider circuit: another
agent or a later evaluation may use a different credential. There are no host retries
or health checks.

调用者取消和关闭消费者权限拒绝：不启动后备。提供者无法获得退休回报，而现场消费者则可以退回。提供者必须遵守组合中止信号并进行物理解决运输和身体清理；不合作的提供商仍然拥有并受到正常的失败排水恢复的保护。老一代的成果无法更新新的健康状况。

清单能力凭证使用 `configContracts.secretInputs` 并编写 SecretRefs。 `getPreparedPluginSecretInput(pluginId, path)` from `openclaw/plugin-sdk/secret-input-runtime` 仅读取准备好的可用快照；它永远不会解析冷引用或查阅周围环境凭据。仅从插件实例的主动调用中调用它。帮助程序不是持久的凭证功能：静默或退出该实例会立即删除读取权限，即使已承认的工作正在完成也是如此。提供者必须将缺失值视为不可用，并且不得在重新加载时保留或重用以前的值。用`secrets.reload`刷新；能力故障不会保留旧密钥。

`plugins.inspect` reports configuration, credential readiness, current callability,
last success, usage, latency, and bounded unavailable counts. For V1, `credentialReady: true`
means the provider's local `isReady()` confirmed prepared credentials. `false`
means readiness is unconfirmed or unavailable, not necessarily that credentials
are missing. V2 omits `credentialReady` because credentials are selected for each
agent/profile during preparation. Omitting V1 `isReady()` leaves evaluation eligible; returning `false`
blocks it. `callable` separately reports current admission for requested evaluations,
not guaranteed success.
Counts are instance-local diagnostics, not durable audit records or write authority.

For discovery, declare decision capabilities in the model's canonical
`modelCatalog.providers.<id>.models[].inference.decision` metadata. Each provider
must be owned by `contracts.decisionProviders`. The Control UI Decision picker
reads a separate `models.list.decisionModels` projection; no provider runtime or
credential check runs to populate the picker. Models with `inference.chat: false`
stay out of conversational pickers. Existing V1 `decisionModels` declarations
normalize into this catalog at manifest loading.

Decision metadata describes supported question types, input limits and their
accounting scope, Boolean criteria requirements, and confidence semantics.
The core `decision_evaluate` tool uses the prepared catalog when available,
otherwise the canonical manifest catalog; provider readiness does not change its
definition. See the
[manifest reference](/plugins/manifest/capabilities#decision-models-reference)
for the bounded descriptor fields.
