---
summary: "Daily update requests, update-outcome reports, approximate location, optional anonymous feature statistics, and privacy controls"
title: "使用情况遥测和更新检查"
read_when:
  - "检查 OpenClaw 发送的内容以及接收器存储的内容"
  - "决定是否共享匿名特征统计信息"
  - "启用或禁用匿名功能统计"
  - "禁用所有自动更新检查请求"
---

**Automatic update checks send a daily request by default.** It asks whether a
newer version exists and includes the OpenClaw version, operating system, Node.js
version, CPU architecture, and request surface.
Identifier-free [installation counts](#identifier-free-installation-counting)
and [update outcome reports](#update-outcomes) can be sent without feature opt-in,
but only when the receiver advertises support. Anonymous feature statistics are opt-in.
This page describes update-check telemetry, not requests made by configured
providers, channels, or other services.

匿名功能统计信息描述了配置的通道和提供程序、插件清单以及保留的会话创建计数。默认为 **off**。当您启用它们时，它们会进行相同的每日更新检查，而不是添加第二个请求。

These reports help inform maintenance priorities. They do not measure individual
plugin invocations, messages, model requests, or active users. The hosted service
publishes a [collection disclosure](https://telemetry.openclaw.ai/), not usage aggregates.

Declining feature statistics does not disable any OpenClaw features.

## Telemetry controls

| To stop                                                                                                                                                         | Use                                                                                                                             | What to know                                                                                                          |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| All Gateway update telemetry: daily version checks and their analytics records, feature statistics, installation counts, and update outcome probes and reports. | `update.checkOnStart: false` or `OPENCLAW_NO_AUTO_UPDATE=1`. [Nix mode](/install/nix#telemetry) also suppresses these requests. | Manual updates remain available on installs that support them. Automatic update checks and applies stop.              |
| Only feature statistics and installation counts.                                                                                                                | `openclaw telemetry off`, `telemetry.enabled: false`, or `DO_NOT_TRACK=1`.                                                      | Daily update checks, including approximate location in their analytics records, and update outcomes are not disabled. |
| ClawHub install reporting and analytics attribution on Control UI plugin searches.                                                                              | `CLAWHUB_DISABLE_TELEMETRY=1` in each process that uses ClawHub. See [ClawHub telemetry](/clawhub/telemetry).                   | Searches still send their queries to ClawHub to return results.                                                       |
| Operator-configured OpenTelemetry exports.                                                                                                                      | See [Disable OpenTelemetry export](/gateway/opentelemetry/setup#disable).                                                       | Gateway update telemetry and ClawHub use their own controls.                                                          |
| OpenClaw website analytics.                                                                                                                                     | See the [website privacy policy](https://openclaw.ai/privacy).                                                                  | Website preferences do not change Gateway or ClawHub settings.                                                        |

There is no built-in setting to keep the hosted daily update check while
preventing its analytics record. Opting out stops future reporting; it does not
delete past records. See the [Docker Compose](/install/docker/environment-variables#telemetry)
and [Nix](/install/nix#telemetry) guides for where to set these controls.

## <a id="inspect-what-is-sent"></a> 检查发送的内容

在更改您的首选项之前或之后运行此命令：

```bash
openclaw telemetry show
```

添加 `--json` 以获得与一份机器可读文档相同的状态和负载。

The output shows whether anonymous feature statistics are enabled, why they are
enabled or disabled, the request endpoint, and the last successful check. When
anonymous feature statistics are enabled, it prints a JSON payload preview built
in the CLI process. It does not retrieve a payload from the running Gateway or preview
update-outcome reports; see [Update outcomes](#update-outcomes) for that payload.
When only anonymous feature statistics are disabled, it shows the update-only request
and its `User-Agent` header instead. When automation or update-check policy
disables all requests, it shows `Request: none` with the reason (`request: null`
in JSON).
The output also shows whether installation counting is eligible under current
policy (`installationCountEnabled` in JSON). Inspection sends no requests,
claims no count, and does not initialize a missing database. It cannot know a
receiver's authoritative day or capability without a fresh update response, so
it does not invent or preview an exact count header. A later count request
requires that fresh response and another policy check.
The preview describes the client request only. It cannot show server-derived
location information.

## <a id="daily-update-check"></a> 每日更新检查

默认请求是：

```http
GET https://telemetry.openclaw.ai/api/latest-version
User-Agent: openclaw/2026.8.2 (darwin; node/26.0.1; arm64; gateway)
```

`User-Agent` 包含 OpenClaw 版本、操作系统、Node.js 版本、CPU 架构以及请求是否来自网关或 CLI。它没有请求正文、安装标识符、机器标识符或随机跟踪标识符。

该服务会以最新版本和可选的面向操作员的简短说明进行响应。 OpenClaw 通过现有更新通知显示可用更新及其注释。无法访问的服务、超时、响应过大或无效以及其他失败的检查不会中断启动或正常操作。

A successful response and its timestamp are cached in the existing shared state
database. Startup reuses the cached result for the next 24 hours, and a running
Gateway checks again during normal maintenance with a small random delay. Failed
checks do not count as successful daily checks. On the `stable` channel without
automatic updates, the Gateway update notice reads this cached result hourly, so
a newer release appears within an hour of the daily check that found it.

对于测试或自托管，请将 `OPENCLAW_TELEMETRY_ENDPOINT` 设置为您的完整替换端点 URL。公共服务器源可在 [openclaw/telemetry](https://github.com/openclaw/telemetry). 获取

## Identifier-free installation counting

The daily GET and schema-1 feature POST carry **no installation-count metadata**.
A configured receiver advertises support only on a successful update response:

```http
OpenClaw-Installation-Count: 1;20688
Cache-Control: no-store
```

The two integers are the protocol version and the receiver's authoritative UTC
ordinal day. A legacy or unconfigured receiver advertises nothing: the client
neither claims a local count nor sends count metadata. No permanent capability
state or extra capability probe is needed.

After validating a fresh HTTP 200 version answer, an eligible client can send
one separate request to the same endpoint:

```http
POST https://telemetry.openclaw.ai/api/latest-version
User-Agent: openclaw-installation-count/1
OpenClaw-Installation-Count: 1;20688;31
```

This POST has **no body**. It sends no OpenClaw version, platform, feature
inventory, identifier, UUID, nonce, exact client timestamp, or IP fingerprint.
Its header contains the protocol version, the advertised receiver day, and the
days since this endpoint's previous locally claimed receiver day, capped at 31.
The first attempt uses 31. The client does not derive its counting day from its
own clock. The receiver accepts only its current or previous day, preserving the
original advertised day as the bucket.

This adds at most one count-only POST per successful uncached daily update check;
it does not add an update check or change the existing 24-hour success cache.
The count request never follows redirects and has an independent three-second
timeout. Its failure cannot discard an accepted version answer. Redirected update
answers remain valid, but never authorize a count upload to the original endpoint.

Counting is allowed before feature consent has been requested; feature statistics
remain opt-in. `telemetry.enabled: false`, a recorded decline, and
`DO_NOT_TRACK=1` or `DO_NOT_TRACK=true` suppress the count request without disabling
the update-only GET. Explicit `telemetry.enabled: true` enables both counting and
optional feature statistics. The whole-update opt-outs below suppress all requests.
CI's production-host suppression and test-receiver exception remain unchanged.

The existing `config_machine_state` table in the selected state database holds only the last attempted
receiver day per endpoint and physical installation-state root. An endpoint-only
hash scopes that state key; it is identical for everyone using that endpoint and
is never transmitted. After receiving support, the worker atomically claims the
advertised day **before the count POST**, then the client rechecks policy.
A lost response, HTTP failure, crash, revoked policy, or process exit can lose
that count. It is never retried for the same receiver day, including after a
restart. Unavailable storage omits counting while leaving updates available.
Invalid or future stored days fail closed. No new database schema, local file,
or config flag is introduced; old versions ignore the extra machine-state keys.

The receiver routes count requests separately from raw update-check analytics
and location processing. It retains only aggregate `(day, gap, reports)` totals,
not per-install histories. Those totals support deduplicated estimates of
**observed reporting installation-state roots** over bounded windows. They do
not measure human daily activity, people, physical machines, or all active
installations. Infrequent checks, cache reuse, opted-out installations, receiver
outages or pre-activation periods, lost attempts, cloned/restored state, and
deleted local state affect the estimate. Collection requires separately
authorized storage configuration and deployment; without that binding it stays
off. Neither this client change nor a capability response establishes that a
subsequent count was stored.

<a id="cloudflare-derived-request-geography" />

## <a id="approximate-location"></a> 大概位置

Cloudflare 提供大致位置：国家、地区代码、城市和时区。我们在分析中不存储原始 IP 地址或精确坐标。

即使匿名功能统计关闭或设置了 `DO_NOT_TRACK`，记录的更新检查也包括这些字段。缺失或无效的字段保留为空。不需要额外的客户端负载或提示。

Analytics Engine retains records for **three months**.

本节介绍 [telemetry.openclaw.ai](https://telemetry.openclaw.ai). 上的托管服务使用 `OPENCLAW_TELEMETRY_ENDPOINT` 配置的替换端点可以使用不同的基础设施和处理或存储策略。

<a id="optional-feature-statistics" />

## <a id="optional-anonymous-feature-statistics"></a> 可选匿名特征统计

匿名特征统计信息默认为**off**。交互式设置可以提供一次性选择加入 **不用了，默认选择**；引导式快速入门会跳过该提示。 OpenClaw 记录提示响应，因此安装程序不会再次询问。非交互式和脚本式安装不会自动选择加入，但操作员可以使用 `openclaw telemetry on` 或 `telemetry.enabled: true` 显式启用匿名功能统计。启用的设置（而不是提示响应的存在）控制是否包含匿名功能统计信息。

当您显式启用匿名功能统计信息时，相同的每日请求将变为 `POST`，其负载为以下形状的 JSON（值仅供参考）：

```json
{
  "schema": 1,
  "version": "2026.8.2",
  "platform": "darwin-arm64",
  "node": "26.0.1",
  "surface": "gateway",
  "features": {
    "channels": ["discord", "telegram"],
    "providerFamilies": ["anthropic", "openai"],
    "plugins": ["codex", "diagnostics-otel"],
    "pluginsEnabled": 9,
    "sessionsLast24h": 14
  }
}
```

| 字段                       | 含义                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| `schema`                    | 有效负载格式版本，目前为`1`。                                                            |
| `version`                   | 安装了OpenClaw版本。                                                                       |
| `platform`                  | 操作系统和CPU架构。                                                            |
| `node`                      | 运行Node.js版本。                                                                          |
| `surface`                   | 请求面：`gateway` 或 `cli`； CLI 预览使用 `gateway`。                              |
| `features.channels`         | 由清单中的公共插件支持的已配置但未明确禁用的通道 ID。        |
| `features.providerFamilies` | 来自配置、身份验证配置文件和配置的模型引用的公共提供者 ID。           |
| `features.plugins`          | 已启用清单中的公共插件 ID，按字母顺序排序。                              |
| `features.pluginsEnabled`   | 该清单中的插件总数，包括 `features.plugins` 中未命名的插件。               |
| `features.sessionsLast24h`  | 保留的会话创建事件在过去 24 小时内加时间戳，而不是会话活动。 |

通过活动的插件注册表，清单包括已启用、已加载其代码已导入的插件，以及已加载的捆绑包格式插件。如果没有该注册表，它将回退到配置的清单启用。这两个路径都记录是否调用了插件或配置的通道或提供程序处理了工作。

命名插件必须捆绑、受信任的官方安装或与官方插件目录匹配。私有插件身份未命名。名称也会被过滤和重复数据删除，并且服务会独立验证它们。因此，`features.pluginsEnabled` 与报告的名称数量之间的差异并不是私有插件的可靠计数。

会话计数取决于保留在有界事件存储中的本地记录的创建事件。丢失或不可读的状态产生零。它不是活动会话、消息或当天存在的所有会话的计数。

发送方和 `openclaw telemetry show` 使用相同的有效负载构建器，但它们的插件注册表、配置和收集时间可能不同。 CLI 预览并不能保证准确的下一个网关有效负载。

Reports contain no user, account, install, or device identifier. Repeated reports
are not unique installations or users. The service does not maintain a per-install
history; the separate count header supports only aggregate observed-installation
estimates, not identifiable retention histories.

<a id="what-is-never-collected" />

### <a id="what-is-not-sent-or-stored"></a> 未发送或存储的内容

更新检查 `User-Agent` 和包含匿名功能统计信息的正文都不包含消息内容、提示、模型名称、API 密钥、凭据、秘密引用、文件路径、主机名、帐户标识符、用户标识符或安装和计算机标识符。 OpenClaw 不会为这些请求创建随机 UUID 或其他持久客户端标识符。

托管服务的分析引擎行不包括这些直接标识符和原始客户端 IP 地址、坐标、邮政编码和物理设备硬件详细信息。 Cloudflare 处理连接 IP 地址，并且工作器暂时使用它们进行速率限制，而不将它们存储在分析引擎中。工作日志被禁用； Cloudflare 的单独基础设施处理不在这些设置之内。

匿名功能统计与可选的、操作员配置的 [OpenTelemetry 导出 ](/gateway/opentelemetry) 是分开的。

<a id="turn-feature-statistics-on-or-off" />

## <a id="turn-anonymous-feature-statistics-on-or-off"></a> 打开或关闭匿名功能统计

随时启用或禁用匿名功能统计：

```bash
openclaw telemetry on
openclaw telemetry off
```

您还可以直接配置相同的首选项：

```json5
{
  telemetry: {
    enabled: false,
  },
}
```

Set `DO_NOT_TRACK=1` or `DO_NOT_TRACK=true` to force anonymous feature statistics and
identifier-free installation counting off,
even when `telemetry.enabled` is `true`. `DO_NOT_TRACK` does not disable the
daily update check: OpenClaw sends the update-only `GET` request without a
body containing anonymous feature statistics.

## Update outcomes

Update-outcome reporting is **on by default**, like the daily update check.
It is controlled by the existing automatic update-request policy, not by
`telemetry.enabled` or a separate outcome opt-in. Optional feature statistics
remain off by default. `openclaw telemetry off` and `DO_NOT_TRACK` suppress
feature statistics and installation counting, not the daily check or update outcomes.

The [Gateway update telemetry opt-outs](#telemetry-controls) stop both daily
checks and outcome reports. CI and Nix mode also suppress outcomes. Unlike
the daily-check test exception, a custom endpoint does **not** override CI
suppression for outcomes. Current update-request policy is checked when a new
update run is admitted, again before the capability probe, and again before the
outcome POST. Unreadable or invalid configuration fails closed.

One outcome attempt can follow a settled success, failure, or rollback. It first
sends a payload-free `HEAD` to the configured endpoint. Only `204` with
`OpenClaw-Update-Results: 2` permits a schema-2 `update_result` POST. Legacy
receivers reject the probe without receiving outcome data; unconfigured receivers
do not advertise support. The probe and POST share one three-second deadline.
It uses the same complete `OPENCLAW_TELEMETRY_ENDPOINT` URL (the Foundation endpoint
by default), without falling back to another server. The daily GET and schema-1
feature POST remain unchanged. The outcome request has a fixed
`User-Agent: openclaw-update-result/1` and does not follow redirects.

The closed payload contains public release-shaped from/target/resulting/running
versions, fixed OS and architecture, install method and channel, a coarse duration
bucket, post-check status, terminal failed stage, fixed error category/code, and
rollback/recovery enums. Unknown values stay `unknown`. Release versions keep the
sequential release-train patch number (for example `2026.8.33` or `2026.8.123`);
arbitrary prereleases, build metadata, private refs, and Git SHAs are not
transmitted. Resulting installed version and observed running version remain
distinct; installation success does not establish readiness. Intermediate warnings
and retries are not separate reports. No update trigger is claimed to prove manual
versus automatic initiation.

Outcomes contain no identifiers, exact client timestamps, geography, logs, paths,
commands, configuration, plugin/provider/model inventory, exception text, or output
streams. The companion receiver validates the closed schema and writes a separate
outcome dataset, without the daily-check geography columns or public individual
report access. The compatible receiver and outcome dataset need a separately
authorized deployment before reports can be collected. The capability probe
prevents outcome POSTs from reaching legacy or unconfigured receivers, so a client
can safely precede receiver activation. This client change does not deploy or
configure the receiver, and a successful capability response is not proof of a
subsequent analytics write.

Delivery is **at-most-once best effort, not exactly once**. The existing machine-state
table in the state database (SQLite or PostgreSQL) retains one bounded local-only record: up to 16 eligible
new-run IDs, the last 16 attempted IDs, and the last attempt time. No new database
or schema version is needed. Only runs created while automatic update requests are
allowed are eligible: there is no historic scan or backfill of runs created while
disabled. The terminal write removes eligibility and claims at most one attempt per
hour before dispatch; skipped and rate-limited results are dropped, and a report
whose policy was revoked before dispatch is not sent. Chat update requests refused
for missing owner authority never attempted an update, so they are neither reported
nor counted against the hourly attempt. Clock rollback conservatively suppresses
attempts. A failed bookkeeping write loses only that report; it never fails the
update. IDs and exact times never leave the host.

There is no durable retry outbox, response/payload logging, or startup replay.
A crash after claiming, process exit, timeout (three seconds), storage failure,
or network failure can lose the report. Delivery is not awaited by update,
recovery, or startup, but an in-flight report can keep a CLI process running for
up to three seconds after the update finishes. Restoring an older state backup also restores its local
suppression state, so deduplication is not a guarantee across independent restored
copies. Aggregates count accepted reports, not unique installations or all attempts.
The receiver's Analytics Engine retention is three months; infrastructure may
process IP addresses transiently, but outcome rows do not store them or geography.
Replacement endpoints have their own processing policy.

An installed old updater cannot be retrofitted by candidate code. The first
upgrade into this implementation has no admission receipt and is not reported;
subsequent updates driven by this implementation can report even when the Gateway
is unhealthy. A run killed before a settled terminal result can be missing, rather
than guessed as failed. Stopping `openclaw update` (for example with Ctrl-C) before
activation settles the run as failed, and that outcome is reported. An automatic
update campaign retired after its run was recorded but before the updater started
also settles as a failure and can be reported. Interrupted completion can report
when the existing owner independently verifies the installed and serving candidate.
Abandonment diagnoses are not submitted because they can subsequently be repaired.

## <a id="automated-environments"></a> 自动化环境

OpenClaw suppresses Gateway update telemetry to the hosted receiver when the
`CI` environment variable is truthy. A custom `OPENCLAW_TELEMETRY_ENDPOINT` can exercise daily
checks against a test receiver in CI, but explicitly pointing it at
`telemetry.openclaw.ai` does not override suppression. CI requests to test
receivers do not follow redirects, so a receiver cannot redirect them to
production. [Update outcomes](#update-outcomes) stay suppressed in CI even with a
custom endpoint.

## <a id="disable-every-automatic-update-request"></a> 禁用每个自动更新请求

To stop Gateway update telemetry, disable the existing startup update check:

```json5
{
  update: {
    checkOnStart: false,
  },
}
```

Setting `OPENCLAW_NO_AUTO_UPDATE=1` has the same effect. Both settings stop the
Gateway's automatic update checks and applies, even when `update.auto.enabled`
is `true`. You can still run explicit update commands. See [Telemetry controls](#telemetry-controls)
for what these settings do not affect.

有关完整的 `telemetry` 配置，请参阅 [ 配置参考 ](/gateway/config-observability#telemetry)，有关自动更新检查控件，请参阅 [ 更新配置 ](/gateway/config-runtime#update)。
