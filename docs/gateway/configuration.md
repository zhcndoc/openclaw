---
summary: "配置概述：常见任务、快速设置以及配置参考链接"
read_when:
  - "首次设置 OpenClaw"
  - "查找常见配置模式"
  - "导航到特定配置部分"
title: "配置"
---

OpenClaw reads an optional <Tooltip tip="JSON5 supports comments and trailing commas">**JSON5**</Tooltip> config from `~/.openclaw/openclaw.json`. If the file is missing, OpenClaw uses safe defaults.

Config writes require the active config path to be a regular file. Snapshot reads, including `backup create`, can follow a config-file symlink. The configured state directory may be a symlink: OpenClaw resolves its directory for atomic writes while retaining the configured path, and rejects a directory alias that changes during a write. To write config outside the default state directory, point `OPENCLAW_CONFIG_PATH` directly at the real file.

添加配置的常见原因：

- 连接通道并控制谁可以给机器人发消息
- 设置模型、工具、沙箱或自动化（cron、hooks）
- 调整会话、媒体、网络或 UI

有关全部可用字段，请参阅[配置参考](/gateway/configuration-reference)。

配置分为两类：根级同级字段存放基础设施设置和跨智能体的默认值，`agents.defaults` 则存放智能体循环的行为设置。在架构支持按智能体覆盖的情况下，`agents.entries` 中的条目可以覆盖任一类别的设置。

智能体和自动化工具在修改配置前，应使用 `config.schema.lookup` 获取准确的字段级文档。本页提供面向任务的指导；完整的字段映射和默认值，请参阅[配置参考](/gateway/configuration-reference)。

<Tip>
**刚开始配置？** 可以运行 `openclaw onboard` 进行交互式设置，也可以参阅[配置示例](/gateway/configuration-examples)，获取可直接复制使用的完整配置。
</Tip>

## <a id="minimal-config"></a> 最小配置

**Configuration example — do not run in a terminal.** This is a minimal complete
file for a new setup. Save it as `~/.openclaw/openclaw.json` only if you do not
already have a config. For an existing setup, merge only the settings you want
into the matching objects; do not replace the file or remove unrelated settings.
Use `openclaw config file` in a terminal to find the active path if it differs
from the default.

```json5
// ~/.openclaw/openclaw.json
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

## <a id="editing-config"></a> 编辑配置

<Tabs>
  <Tab id="interactive-wizard" title="交互式向导">
    **Terminal commands** — run on the machine hosting your Gateway. Use
    `openclaw onboard` for onboarding or `openclaw configure` to edit selected
    settings in an existing setup.

    ```bash
    openclaw onboard       # full onboarding flow
    openclaw configure     # config wizard
    ```

  </Tab>
  <Tab id="cli-one-liners" title="CLI（单行）">
    **Terminal commands** — each command reads or changes only the named path
    in your active config, preserving unrelated settings. Run only the command
    for the setting you intend to inspect, change, or remove.

    ```bash
    openclaw config get agents.defaults.workspace
    openclaw config set agents.defaults.userTimezone "Europe/Vienna"
    openclaw config unset plugins.entries.brave.config.webSearch.apiKey
    ```

  </Tab>
  <Tab title="Control UI">
    打开 [http://127.0.0.1:18789](http://127.0.0.1:18789)，使用 **Config** 标签页。Control UI 根据实时配置架构生成表单，包括字段的 `title` / `description` 文档元数据，以及可用的插件和渠道架构；也提供 **Raw JSON** 编辑器供直接编辑。对于需要逐层查看配置的界面和其他工具，Gateway 还提供 `config.schema.lookup`，可获取指定路径的架构节点及其直接子节点摘要。设置界面优先显示常用字段，高级字段则折叠在各章节的 **Advanced (N)** 分组中。使用 **Show advanced** 可展开全部分组。搜索始终涵盖两个层级，并按需展开匹配的高级分组。**Settings -> Channels** 下的渠道设置也采用相同方式，并共享 **Show advanced** 偏好；点击分隔线上的 **Hide advanced** 可再次折叠。
  </Tab>
  <Tab id="direct-edit" title="直接编辑">
    Edit `~/.openclaw/openclaw.json` directly, preserving unrelated settings.
    Configuration examples are JSON5, not terminal commands: merge their keys
    into the matching existing objects instead of replacing your whole file.
    The Gateway watches the file and applies changes automatically (see [hot reload](/gateway/configuration/hot-reload)).
  </Tab>
</Tabs>

## <a id="strict-validation"></a> 严格校验

<Warning>
OpenClaw 仅接受完全符合架构的配置。未知键、错误的类型或无效值都会导致 Gateway **拒绝启动**。启动 Gateway 前，可运行 `openclaw doctor --fix` 修复旧版配置键。唯一的根级例外是 `$schema`（字符串），用于让编辑器附加 JSON Schema 元数据。
</Warning>

`openclaw config schema` 输出 Control UI 和配置校验使用的权威 JSON Schema。`config.schema.lookup` 获取指定路径的节点和子节点摘要，供工具逐层查看。字段的 `title`/`description` 文档元数据会保留在嵌套对象、通配符（`*`）、数组项（`[]`）以及 `anyOf`/`oneOf`/`allOf` 分支中。加载清单注册表时，还会合并运行时插件和渠道的架构。

Use `config.get` to read a redacted config snapshot without building the form
schema. Request `config.schema` or `config.schema.lookup` when you need field
metadata. The Gateway shares these results across clients and refreshes them
when the active config or plugin generation changes.

每个配置叶节点都通过 `uiHints` 指定为常用或高级显示层级。`advanced: false` 表示常用设置，`advanced: true` 表示高级设置。没有直接提示的叶节点会继承最近祖先的层级；如果祖先都未声明，则默认为高级。这只影响显示方式，不影响校验、默认值、重载行为或该键能否设置。

启动迁移使用与 `openclaw doctor --fix` 相同的固定转换，无需交互确认；仅当迁移后的整个配置（包括插件）通过校验时才写入。原配置保留在 `.bak` 轮换备份中。使用 `$include`、由 Nix 管理或由更新版本 OpenClaw 写入的配置不会自动迁移。适用条件和回退行为，请参阅[旧版配置键迁移](/gateway/doctor#detailed-behavior-and-rationale)。

当验证仍然失败时：

- `openclaw gateway run` reports the config issues and exits with code `78`, with SQLite or PostgreSQL state
- 只有诊断命令可用（`openclaw doctor`、`openclaw logs`、`openclaw health`、`openclaw status`）
- 运行 `openclaw doctor` 查看具体问题
- 运行`openclaw doctor --fix`（`--repair`是相同的标志，`--yes`跳过提示）以应用修复

The Gateway keeps a trusted last-known-good copy after each successful startup,
but startup and hot reload do not restore it automatically - only `openclaw doctor --fix`
does. If `openclaw.json` remains invalid after eligible startup migrations (including
plugin-local validation), Gateway startup fails. An invalid hot reload is skipped and
the current runtime keeps the last accepted config. When a write is blocked as an
accidental clobber, OpenClaw attempts to save the rejected payload as
`<path>.rejected.<timestamp>` for inspection. The warning reports whether that save
succeeded. If it failed, the active config still stays unchanged.
The Gateway blocks writes that look like accidental clobbers - dropping the effective
`gateway.mode` or shrinking the file by more than half - unless the write explicitly
allows destructive changes. Mode checks resolve `$include` and environment references
first. Missing `meta` is recorded as a write anomaly. Promotion to last-known-good is
skipped when a candidate contains a redacted secret placeholder such as `***` or `[redacted]`.
Suspicious external reductions and stub-shaped snapshots also leave the trusted
recovery copy unchanged during startup and hot reload. An ordinary accepted edit
to an already-truncated file does not approve that earlier loss for replacing the
backup, so Doctor can still restore the intact configuration.
The health owner carries that anomaly across automatic metadata stamping and later
reads; stamping a missing `meta` section does not restore the lost settings.
Explicit Doctor repair can restore a suspicious reduction even when the remaining
file still validates and the anomaly was already reported. It prefers an eligible
intact `.bak` over the trusted, hash-verified `.last-good` copy, and saves the exact
replaced bytes as `.clobbered.*`. A backup that is itself truncated is not used
to repair that loss. When a healthy baseline is recorded, Doctor uses only backup
bytes it previously recorded as healthy. Other backup bytes remain
available for manual recovery. Startup and hot-reload recovery policy is unchanged.

## <a id="configuration-pages"></a> 配置页面

本页提供索引，较长的参考内容已拆分为四页。请打开与你的需求对应的页面。

| 页面                                                                  | 适用情况                                                                            |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| [常见任务](/gateway/configuration/common-tasks)                   | 您需要通道、模型、访问规则、会话或自动化的复制粘贴配方。 |
| [配置热重载](/gateway/configuration/hot-reload)                | 编辑未生效，或者您需要知道是什么强制网关重新启动。         |
| [配置 RPC](/gateway/configuration/config-rpc)                       | 工具通过网关 API 写入配置，而不是编辑文件。                 |
| [环境变量](/gateway/configuration/environment-variables) | 您正在决定 API 密钥所在的位置，或使用 `${VAR}` 替换或秘密引用。 |

## <a id="where-each-section-moved"></a> 各章节的新位置

本页保留了原有的全部锚点，因此 `/gateway/configuration#config-hot-reload` 等既有链接仍可访问。每个条目都指向该内容现在所在的页面。

- <a id="common-tasks" />[常见任务](/gateway/configuration/common-tasks#common-tasks)
- <a id="set-up-a-channel-whatsapp-telegram-discord-etc" />[设置通道（WhatsApp、Telegram、Discord等）](/gateway/configuration/common-tasks#set-up-a-channel-whatsapp-telegram-discord-etc)
- <a id="choose-and-configure-models" />[选择和配置模型](/gateway/configuration/common-tasks#choose-and-configure-models)
- <a id="control-who-can-message-the-bot" />[控制谁可以向机器人发送消息](/gateway/configuration/common-tasks#control-who-can-message-the-bot)
- <a id="set-up-group-chat-mention-gating" />[设置群聊提及门控](/gateway/configuration/common-tasks#set-up-group-chat-mention-gating)
- <a id="restrict-skills-per-agent" />[限制每个代理的技能](/gateway/configuration/common-tasks#restrict-skills-per-agent)
- <a id="configure-per-channel-health-monitoring" />[配置每通道健康状况监控](/gateway/configuration/common-tasks#configure-per-channel-health-monitoring)
- <a id="configure-sessions-and-resets" />[配置会话并重置](/gateway/configuration/common-tasks#configure-sessions-and-resets)
- <a id="enable-sandboxing" />[启用沙箱](/gateway/configuration/common-tasks#enable-sandboxing)
- <a id="enable-relay-backed-push-for-official-ios-builds" />[为官方 iOS 版本启用中继支持推送](/gateway/configuration/common-tasks#enable-relay-backed-push-for-official-ios-builds)
- <a id="set-up-heartbeat-periodic-check-ins" />[Set up periodic check-ins](/gateway/configuration/common-tasks#set-up-heartbeat-periodic-check-ins)
- <a id="configure-cron-jobs" />[配置 cron 作业](/gateway/configuration/common-tasks#configure-cron-jobs)
- <a id="set-up-webhooks-hooks" />[设置webhooks（挂钩）](/gateway/configuration/common-tasks#set-up-webhooks-hooks)
- <a id="configure-multi-agent-routing" />[配置多代理路由](/gateway/configuration/common-tasks#configure-multi-agent-routing)
- <a id="split-config-into-multiple-files-include" />[将配置拆分为多个文件（$include）](/gateway/configuration/common-tasks#split-config-into-multiple-files-include)
- <a id="config-hot-reload" />[配置热重载](/gateway/configuration/hot-reload#config-hot-reload)
- <a id="reload-modes" />[重载模式](/gateway/configuration/hot-reload#reload-modes)
- <a id="what-hot-applies-vs-what-needs-a-restart" />[什么是热应用与什么需要重新启动](/gateway/configuration/hot-reload#what-hot-applies-vs-what-needs-a-restart)
- <a id="reload-planning" />[重装计划](/gateway/configuration/hot-reload#reload-planning)
- <a id="config-rpc-(programmatic-updates)" /><a id="config-rpc-programmatic-updates" />[配置 RPC（编程更新）](/gateway/configuration/config-rpc#config-rpc-programmatic-updates)
- <a id="environment-variables" />[环境变量](/gateway/configuration/environment-variables#environment-variables)
- <a id="shell-env-import-optional" />[Shell env 导入（可选）](/gateway/configuration/environment-variables#shell-env-import-optional)
- <a id="env-var-substitution-in-config-values" />[配置值中的Env var替换](/gateway/configuration/environment-variables#env-var-substitution-in-config-values)
- <a id="secret-refs-env-file-exec-store" />[秘密引用（env、文件、执行、存储）](/gateway/configuration/environment-variables#secret-refs-env-file-exec-store)

## <a id="full-reference"></a> 完整参考

有关完整的逐字段参考，请参阅 **[ 配置参考](/gateway/configuration-reference)**。

---

_相关：[配置Examples](/gateway/configuration-examples)·[配置参考](/gateway/configuration-reference)·[Doctor](/gateway/doctor)_

## <a id="related"></a> 相关内容

- [配置参考](/gateway/configuration-reference)
- [配置示例](/gateway/configuration-examples)
- [Gateway 运行手册](/gateway)
- [`openclaw config`](/cli/config) — 从 CLI 读取和写入这些设置
- [`openclaw configure`](/cli/configure) — 这些设置的引导编辑器
- [Docker](/install/docker) — 容器部署、其环境变量以及已安装的配置和状态路径
- [安全审核检查](/gateway/security/audit-checks) — 此配置中的审核标志是什么
- [可信代理身份验证](/gateway/trusted-proxy-auth) — 在反向代理后面配置网关
