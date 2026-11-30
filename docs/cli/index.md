---
summary: "OpenClaw CLI 索引：命令列表、全局标志以及各命令页面链接"
read_when:
  - "查找合适的 `openclaw` 子命令时"
  - "查看全局标志或输出样式规则时"
  - Preparing an exact PostgreSQL shared-state target while offline
title: "CLI 参考"
---

`openclaw` 是主要的 CLI 入口点。每个核心命令都有一个专用的参考页或与其别名的命令一起记录。该索引列出了适用于 CLI 的命令、全局标志和输出样式规则。

按用途设置命令：

- `openclaw setup` 和 `openclaw onboard` 会先验证推理，然后为 Gateway、工作区、频道、技能和健康检查设置启动 OpenClaw。
- `openclaw setup --baseline` 会创建基线配置和工作区，而不会进入引导式入门流程。
- `openclaw configure` 会更改现有设置的指定部分：模型认证、gateway、频道、插件或技能。
- `openclaw channels add` 在基线存在后配置通道帐户。仅通道选择就使用引导设置。帐户、凭据或通道配置标志使用脚本的直接路径。

<a id="status" />

## <a id="command-pages"></a> 命令页面

| 区域                         | 命令                                                                                                                                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 设置与引导         | [`openclaw`](/cli/openclaw) · [`setup`](/cli/setup) · [`onboard`](/cli/onboard) · [`configure`](/cli/configure) · [`config`](/cli/config) · [`completion`](/cli/completion) · [`doctor`](/cli/doctor) · [`dashboard`](/cli/dashboard) |
| 重置、备份与迁移 | [`backup`](/cli/backup) · [`database`](/cli#database) · [`migrate`](/cli/migrate) · [`reset`](/cli/reset) · [`uninstall`](/cli/uninstall) · [`update`](/cli/update)                                                                   |
| Messaging and agents         | [`message`](/cli/message) · [`agent`](/cli/agent) · [`agents`](/cli/agents) · [`templates`](/cli/templates) · [`attach`](/cli/attach) · [`acp`](/cli/acp) · [`mcp`](/cli/mcp)                                                         |
| 健康状态与会话          | [`status`](/cli/status) · [`health`](/cli/health) · [`triage`](/cli/triage) · [`sessions`](/cli/sessions) · [`resume`](/cli/resume) · [`audit`](/cli/audit)                                                                           |
| Gateway 与日志             | [`gateway`](/cli/gateway) · [`logs`](/cli/logs) · [`system`](/cli/system)                                                                                                                                                             |
| 模型与推理         | [`models`](/cli/models) · [`promos`](/cli/promos) · [`infer`](/cli/infer) · `capability`（[`infer`](/cli/infer) 的别名） · [`memory`](/cli/memory) · [`wiki`](/cli/wiki)                                                            |
| Network and nodes            | [`connect`](/cli/connect) · [`directory`](/cli/directory) · [`nodes`](/cli/nodes) · [`node`](/cli/node) · [`worker`](/cli/worker) · [`id`](/cli/id)                                                                                   |
| 运行时与沙箱          | [`approvals`](/cli/approvals) · `exec-policy`（参见 [`approvals`](/cli/approvals)） · [`sandbox`](/cli/sandbox) · [`tui`](/cli/tui) · `chat`/`terminal`（[`tui --local`](/cli/tui) 的别名） · [`browser`](/cli/browser)             |
| 工作树                    | [`worktrees`](/concepts/managed-worktrees)                                                                                                                                                                                            |
| 自动化                   | [`cron`](/cli/cron)（别名 `automations`）·[`hooks`](/cli/hooks)·[`webhooks`](/cli/webhooks)·[`transcripts`](/cli/transcripts)                                                                                                   |
| 发现与文档           | [`dns`](/cli/dns) · [`docs`](/cli/docs)                                                                                                                                                                                               |
| Pairing and channels         | [`pair`](/cli/pair) · [`pairing`](/cli/pairing) · [`qr`](/cli/qr) · [`devices`](/cli/devices) · [`channels`](/cli/channels) · [`users`](/cli/users)                                                                                   |
| 安全与插件         | [`security`](/cli/security) · [`secrets`](/cli/secrets) · [`skills`](/cli/skills) · [`plugins`](/cli/plugins) · [`proxy`](/cli/proxy)                                                                                                 |
| 旧版别名               | [`daemon`](/cli/daemon)（Gateway 服务） · [`clawbot`](/cli/clawbot)（命名空间）                                                                                                                                                     |
| 插件（可选）           | [`file-transfer`](/cli/file-transfer) · [`path`](/cli/path) · [`policy`](/cli/policy) · [`voicecall`](/cli/voicecall) · [`workboard`](/cli/workboard)（如果已安装）                                                                  |

## <a id="global-flags"></a> 全局标志

| 标志                    | 用途                                                                                                 |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| `--dev`                 | 将状态隔离到 `~/.openclaw-dev` 下，默认网关端口为 19001，并调整派生端口              |
| `--profile <name>`      | 将状态隔离到 `~/.openclaw-<name>` 下（`OPENCLAW_STATE_DIR`/`OPENCLAW_CONFIG_PATH`）                  |
| `--container <name>`    | 在名为 `<name>` 的正在运行的 Podman/Docker 容器中运行 CLI（默认值：env `OPENCLAW_CONTAINER`） |
| `--log-level <level>`   | 覆盖文件和控制台输出的全局日志级别                                                 |
| `--no-color`            | 禁用 ANSI 颜色（也会尊重 `NO_COLOR=1`）                                                    |
| `--update`              | [`openclaw update`](/cli/update) 的简写；适用于源码检出和包安装    |
| `-V`, `--version`, `-v` | 输出版本并退出                                                                                  |

将命令特定选项放在命令名称后面，例如 `openclaw status --json`。全局选项（例如 `--profile`）可以位于该命令之前。

未知的根选项失败，并出现选项错误和帮助提示，而不是启动载入或 TUI。

名为 `--profile` 替换从另一个配置文件继承的标准状态和配置路径，包括正在运行的网关服务。显式定制的状态目录和配置路径保持不变。

使用 `--` 停止选项解析。命令字仍会在其后发送：例如，`openclaw -- config get gateway.port` 读取配置的端口。 `--` 之后的标记（例如 `--help`）是位置参数。

## <a id="output-modes"></a> 输出模式

- ANSI 颜色和进度指示器仅在 TTY 会话中渲染。
- OSC-8 超链接在支持的情况下呈现为可单击链接。否则，CLI 将打印纯 URL。
- Human-readable report values neutralize terminal escape sequences before styling.
  Embedded newlines, carriage returns, and tabs appear as `\n`, `\r`, and `\t`
  instead of changing the report layout. This display formatting does not change
  the underlying paths, configuration values, or JSON fields.
  Bidirectional formatting controls are removed from displayed values; ordinary
  right-to-left letters and emoji are preserved.
- 在有界​​报告命令上，`--json` 为一个 JSON 文档保留标准输出。 CLI 抑制样式和进度输出。警告和诊断保留在 stderr 上。
- 交互式 UI 和向导、长时间运行的服务器和流、shell 集成以及纯副作用命令在没有要返回的有意义的报告时可能会忽略 `--json`。
- 长时间运行的命令会显示进度指示器（如果支持，则为 `OSC 9;4`）。
- 连接失败给出简短的解释和状态检查命令。如果请求可能已完成，请在重试之前检查其结果。意外故障指向恢复命令；重新运行时使用 `OPENCLAW_DEBUG=1` 以包含诊断。 JSON 故障保留其诊断字段。
- 更新失败将其原因保留在stderr上，包括在JSON模式下。
- When the config file cannot be read (for example, a missing `$include` file), commands print the read error instead of pointing to `openclaw doctor`.
- 在 stderr 上报告资源清理失败，但不替换命令的结果。超过报告截止日期的清理工作仍将被跟踪并报告任何以后的失败。

### <a id="json-failures"></a> JSON 故障

成功的 JSON 有效负载仍然是特定于命令的。当 JSON 输出模式下的命令失败时，它会以非零值退出，并使用以下信封将一个 JSON 文档写入 stdout：

```json
{
  "ok": false,
  "error": {
    "type": "cli_error",
    "message": "Description of the failure"
  }
}
```

命令可以在此信封旁边添加特定于域的字段，例如每个项目的结果。在网关接受运行后失败的网关支持的代理轮流还会在信封旁边记录接受的 `runId` 和 `origin: "gateway"`，以便脚本可以报告正在进行的运行。失败消息已被清理。人类可读的诊断也可以写入 stderr，因此脚本应该解析 stdout 并仍然检查退出状态。

载入和设置失败将 `phase` 和顶层 `message` 保留在信封旁边。使用 `error.message` 进行共享故障描述，使用 `phase` 进行特定于入门引导的恢复。

## <a id="color-palette"></a> 颜色调色板

OpenClaw 为 CLI 输出使用龙虾调色板：

| 令牌          | 十六进制       | 用于                             |
| -------------- | --------- | ------------------------------------ |
| `accent`       | `#FF5A2D` | 标题、标签、主要高亮 |
| `accentBright` | `#FF7A3D` | 命令名称、强调              |
| `accentDim`    | `#D14A22` | 次级高亮文本             |
| `info`         | `#FF8A5B` | 信息性数值                 |
| `success`      | `#2FBF71` | 成功状态                       |
| `warn`         | `#FFB020` | 警告、选项标志、回退    |
| `error`        | `#E23D2D` | 错误、失败                     |
| `muted`        | `#8B7F77` | 弱化显示、元数据                |

调色板的唯一事实来源：`packages/terminal-core/src/palette.ts`。

## <a id="command-tree"></a> 命令树

<Accordion id="full-command-tree" title="完整的命令树">

该映射涵盖了核心命令及其主要子命令。添加插件的子命令（例如在 `skills`、`plugins` 和 `wiki` 下）独立发展。运行 `<command> --help` 以获得权​​威的最新列表。

```
openclaw [--dev] [--profile <name>] <command>
  openclaw
  setup
  onboard
  configure
  config
    get
    set
    patch
    unset
    file
    schema
    validate
  database
    prepare-state
    port
    preflight
    preflight-agent
    verify-preservation
    ownership
      status
      claim
  completion
  doctor
  triage
  dashboard
  backup
    create
    verify
    restore
    sqlite
      create
      list
      verify
      restore
    git
      init
      create
      log
      verify
      restore
    enable
    disable
  migrate
    list
    plan <provider>
    apply <provider>
  security
    audit
  secrets
    reload
    store
    audit
    configure
    apply
  reset
  uninstall
  update
    wizard
    status
    repair
  channels
    list
    status
    capabilities
    resolve
    logs
    dead-letters list|resubmit
    add
    remove
    login
    logout
  directory
    self
    peers list
    groups list|members
  skills
    search
    install
    update
    verify
    workshop list|changes|show|archive|restore
    list
    info
    check
  plugins
    list
    search
    inspect
    install
    uninstall
    update
    enable
    disable
    doctor
    build
    validate
    pack
    init
    registry
    marketplace list|entries|refresh
  workboard
    list
    create
    show
    dispatch
  memory
    status
    index
    search
  transcripts
    list
    show
    path
  path
    resolve
    find
    set
    validate
    emit
  wiki
    status
    doctor
    init
    compile
    lint
    ingest
    okf import
    search
    get
    apply synthesis|metadata
    bridge import
    unsafe-local import
    chatgpt import|rollback
    obsidian status|search|open|command|daily
  message
    send
    broadcast
    poll
    react
    reactions
    read
    edit
    delete
    pin
    unpin
    pins
    permissions
    search
    thread create|list|reply
    emoji list|upload
    sticker send|upload
    role info|add|remove
    channel info|list
    member info
    voice status
    event list|create
    timeout
    kick
    ban
  agent
  agents
    list
    add
    delete
    bindings
    bind
    unbind
    set-identity
  attach
  acp
  mcp
    serve
    list
    show
    set
    unset
  status
  health
  sessions
    cleanup
  audit
  tasks
    list
    audit
    maintenance
    show
    notify
    cancel
    flow list|show|cancel
  gateway
    call
    usage-cost
    health
    stability
    diagnostics export
    status
    probe
    discover
    install
    uninstall
    start
    stop
    restart
    run
  worktrees
    list
    create
    remove
    restore
    gc
  daemon
    status
    install
    uninstall
    start
    stop
    restart
  logs
  system
    event
    heartbeat last|enable|disable
    presence
  models
    list
    status
    set
    set-image
    aliases list|add|remove
    fallbacks list|add|remove|clear
    image-fallbacks list|add|remove|clear
    scan
    auth list|add|login|setup-token|paste-token|paste-api-key|login-github-copilot
    auth order get|set|clear
  promos
    list
    claim <slug>
  infer (alias: capability)
    list
    inspect
    model run|list|inspect|providers|auth login|logout|status
    image generate|edit|describe|describe-many|providers
    audio transcribe|providers
    tts convert|voices|personas|providers|status|enable|disable|set-provider|set-persona
    video generate|describe|providers
    web search|fetch|providers
    embedding create|providers
  sandbox
    list
    recreate
    explain
  cron
    status
    list
    get
    show
    add
    edit
    rm
    enable
    disable
    runs
    run
    scratch
  nodes
    status
    describe
    list
    pending
    approve
    reject
    rename
    invoke
    notify
    push
    canvas present|hide|navigate
    camera list|snap|clip
    screen record
    location get
  devices
    list
    remove
    clear
    approve
    reject
    rotate
    revoke
  users
    list
    link-email <email> --to <profileId>
    merge <sourceProfileId> --into <targetProfileId>
  id
    status
    rebind [--code <code>] [--kit-stdin] [--binding-seq <n>] [--yes] [--cancel]
    publish [--code <code>]
  node
    run
    status
    install
    uninstall
    stop
    restart
  connect
  worker
  approvals
    get
    set
    allowlist add|remove
  exec-policy
    show
    preset
    set
  browser
    status
    start
    stop
    reset-profile
    tabs
    open
    focus
    close
    profiles
    create-profile
    delete-profile
    screenshot
    snapshot
    navigate
    resize
    click
    type
    press
    hover
    drag
    select
    upload
    fill
    dialog
    wait
    evaluate
    console
    pdf
  hooks
    list
    info
    check
    enable
    disable
    install
    update
  webhooks
    gmail setup|run
  proxy
    start
    run
    coverage
    sessions
    query
    blob
    purge
  pairing
    list
    approve
  pair
  qr
  clawbot
    qr
  docs
  dns
    setup
  resume
  tui
  chat (alias: tui --local)
  terminal (alias: tui --local)
```

插件可以添加额外的顶层命令，例如 [`openclaw workboard`](/cli/workboard) 或 `openclaw voicecall`。

</Accordion>

## <a id="database"></a> 数据库

`openclaw database` provides shared-state preparation, schema preflight,
preservation verification, shared-state ownership, and offline database-family engine porting. See
[database schemas](/reference/database-schemas) for compatibility contracts.

```bash
openclaw database port --to <postgres|sqlite> [--dry-run] [--json]
openclaw database port --family <state|agent|workboard|logbook|team-reports> --to <postgres|sqlite> [--dry-run] [--json]
openclaw database port --resume <manifest> [--json]
openclaw database port --rollback <manifest> [--json]
```

Stop the Gateway and embedded agents first. `--family` selects all existing
physical stores of one family and changes only that family's override. Omit it
to port all eligible families when their engines are homogeneous; mixed
selections require a family. Agent and shared-state families can use different
engines. `--dry-run` checks
read-only prerequisites without creating migration
artifacts. Recovery requires the active manifest at
`<stateDir>/recovery/database-port/manifest.json`; `--resume` and `--rollback` are
mutually exclusive and cannot be combined with `--family`, `--to`, or `--dry-run`.

Completed ports retain exact original captures and an archived manifest under
`<stateDir>/recovery/database-port/<operation-id>/`. To keep later writes when
returning to SQLite, run a new `--to sqlite` port; completed manifests are not an
undo mechanism. Reverse-port before a raw package-manager downgrade. See the
[port runbook](/reference/database-engines#port-existing-stores) for
backup contents, interruption recovery, and restart guidance.

### Prepare exact PostgreSQL shared state

Use `prepare-state` to initialize an absent PostgreSQL shared-state namespace or
validate an existing one for the installed OpenClaw version. It requires valid
PostgreSQL configuration for the `state` family and an **existing matching local
anchor** in the selected profile/state directory; it does not create or replace
an anchor, port SQLite data, or select a new store identity.

Stop the Gateway and embedded agents first. The command acquires exclusive
shared-state schema custody without waiting for another owner and closes its
native resources before releasing custody. It does not stop a running owner or
bypass an unfinished database port.

```bash
openclaw database prepare-state --expected-store-id <uuid> --expected-namespace <namespace> --json
```

Both identity options are required:

- `--expected-store-id <uuid>` must exactly match the store UUID in the existing
  PostgreSQL anchor. Do not generate a replacement UUID.
- `--expected-namespace <namespace>` must exactly match both the anchor's namespace
  and `<schemaPrefix>_state_<uuid-prefix>` for the configured
  `database.postgres.schemaPrefix`. Here, `uuid-prefix` is the first 16 characters
  of the store UUID with hyphens removed. The namespace accepts lowercase letters,
  digits, and underscores, starting with a letter or underscore.

Only a namespace that is entirely absent is bootstrapped with the installed
schema. An existing namespace, even an empty or incomplete one, is never treated
as new: it must pass existing-only identity, metadata, catalog, and current
schema-version validation. This command does not migrate or repair existing state.
See [anchors and catalog admission](/reference/database-engines#anchors-and-backups).

Success reports `prepared` after bootstrap or `ready` for an already valid store.
With `--json`, the result includes `ok`, `status`, `path` (the local anchor),
`storeId`, `namespace`, and `schemaVersion`. Without it, the command prints
`Shared state: <status> (<namespace>).` Failures exit nonzero; `--json` uses the
[JSON failure envelope](/cli#json-failures).

If identity validation fails, check the selected profile, configuration, and
matched anchor before retrying. For incompatible or incomplete existing storage,
use a compatible OpenClaw version or restore a matched backup; do not delete the
namespace or edit its metadata to force preparation.

### Exact SQLite migration capture

An external controller can capture a running local Gateway only while it holds a
ready, non-drain suspension with terminal sessions preserved and zero write custody.
Use the controller's existing request and suspension IDs; this command neither
creates the initial suspension nor resumes or stops the Gateway.

```bash
openclaw database migration-capture create --externally-quiesced --request-id <request> --suspension-id <suspension> --output <private-directory> --json
openclaw database migration-capture restore <capture> --target <empty-staging-directory> --manifest-sha256 <producer-digest> --json
```

Quiesced capture authenticates to the selected local backend with its shared token
or password. It creates its own verified filesystem archive and exact SQLite images
under the same bounded suspension without writing to the source database or journal
files. The Gateway keeps its live ownership heartbeat: its own lease timestamps can
advance during suspension. Capture does not stop those renewals or treat a captured
lease as authority to activate restored state.
Filesystem archive creation and verification run in a joined subprocess so blocking
SQLite or filesystem work does not prevent suspension renewal. The archive step has
a 30-minute deadline; cancellation waits for the child to stop before capture returns.
It renews only the supplied controller request and refuses changed owners, expired
suspensions, pending writes, and PostgreSQL sources. The controller must retain the
suspension until capture finishes, then decide whether to resume or stop its Gateway.

The output must be outside the source state and configuration roots. Restore only
extracts into new private staging; it never activates that state. Preserve the
producer's manifest digest and the same logical source paths. Exact captures contain
private credentials and retained operational state, unlike sanitized ordinary backups.
For a stopped source, the existing offline mode instead requires `--base-archive`
from that same stopped state and does not accept suspension IDs.

## <a id="chat-slash-commands"></a> 聊天斜杠命令

聊天消息支持 `/...` 命令。参见 [斜杠命令](/tools/slash-commands)。

要点：

- `/status` - 快速诊断。
- `/trace` - 会话范围的插件 trace/debug 行。
- `/config` - 持久化配置更改。
- `/debug` - 仅运行时配置覆盖内存中，而不是磁盘上。需要 `commands.debug: true`。

## <a id="usage-tracking"></a> 使用情况跟踪

当 OAuth/API 凭证可用时，`openclaw status --usage` 和 Control UI 表面提供程序 usage/quota。数据直接来自提供商使用端点，并标准化为 `X% left`。当前使用窗口的提供商：Anthropic、Gemini、CLI、GitHub Copilot、MiniMax、OpenAI Codex、小米和z.ai.

有关详细信息，请参见 [使用情况跟踪](/concepts/usage-tracking)。

## <a id="related"></a> 相关内容

- [斜杠命令](/tools/slash-commands)
- [配置](/gateway/configuration)
- [环境](/help/environment)
