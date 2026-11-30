---
doc-schema-version: 1
summary: "`openclaw gateway restart`、安装身份、外部进程管理程序和网关分析"
read_when:
  - "安全、强制或有限等待重新启动网关"
  - "集成外部网关进程监督器"
  - "分析网关启动和重新启动时间"
title: "重启和监控"
sidebarTitle: "重启和监控"
---

重新启动标志，安装拥有主机服务、外部管理程序和分析。 [`openclaw gateway`](/cli/gateway) 参考的一部分。

## <a id="restart-the-gateway"></a> 重启 Gateway

```bash
openclaw gateway restart
openclaw gateway restart --safe
openclaw gateway restart --safe --skip-deferral
openclaw gateway restart --force
openclaw gateway restart --wait 30s
```

<Warning>
手动重启信号现在使用 `SIGUSR2`。 `SIGUSR1` 启动 Node 的检查器，不再重新启动网关。更新发送旧信号的脚本；更喜欢 `openclaw gateway restart` 进行服务感知重启。
</Warning>

如果重新启动无法验证实时服务所有者，则不会影响该进程。运行 `openclaw gateway status --deep`，修复报告的启动失败（例如，配置 Serve 时停止的 Tailscale 后端），然后运行 ​​`openclaw gateway start` 以等待准备就绪。单独加载的服务或正在运行的 PID 并不能证明网关正在提供服务。重新安装并不能解决未解决的启动依赖性或未知的进程所有权问题。

`--safe` 会要求正在运行的 Gateway 预检活跃工作，并在这些工作排空后安排一次合并重启。等待时间上限为 5 分钟；当预算耗尽时，重启会被强制执行。`--safe` 不能与 `--force` 或 `--wait` 组合使用。

`--skip-deferral` bypasses the safe-restart active-work deferral gate and requires `--safe`. Once shutdown commits, the Gateway records running root sessions and aborts work promptly rather than waiting for active replies to finish.

`--wait <duration>` remains accepted for restart intent compatibility, with bare
milliseconds or unit suffixes `ms`, `s`, `m`, `h`, and `d`. It cannot combine with
`--force` or `--safe`. A committed shutdown no longer waits out an agent-run drain
budget: it marks running root sessions for resume and aborts work promptly.
Native service deadlines still bound persistence and resource cleanup.

Queued heartbeat wakes settle as `gateway-draining` when shutdown closes admission,
including wakes waiting to retry. They cannot start another turn in the draining runtime.
Already-running wakes are aborted; in-flight final reply writes retain a short
bounded persistence grace.

如果在关闭开始时工作人员库存已停用，则网关仍会耗尽其保留的工作人员隧道和工作空间传输。仅靠库存报废不会导致停工失败；其他清理失败仍然如此。

While the Gateway is running, a temporary state-database read-admission seal
pauses worker inventory access. After the same database is admitted again, the
next reconciliation reloads the inventory and resumes worker maintenance without
a Gateway restart. Closed stores stay closed during shutdown, and database
replacement or corruption still requires recovery through the database owner.

Bounded-grace leftovers from child cleanup, lifetime sidecars, or plugin runtime
retention are logged. The lifecycle returns with status `0` unless required
persistence failed, and Node exits naturally after owned handles close. A retained
runtime is never reused for an in-process restart. If leaked handles keep Node
alive past the shutdown deadline, the native watchdog kills the process. That
signal exit is accepted; the service manager starts a fresh Gateway.

Admission-close logs name the shutdown trigger, for example `stop (SIGTERM)` or
`restart (SIGUSR2: config reload: gateway.bind)`. Process failures retain their
cause, for example `stop (process exit: unhandled rejection)`, while host lifeline
closure is reported only when the hosting process closes its lifeline. A signal
alone does not identify its sender: Node does not expose the sender PID or command. Three occurrences of
the same signal within five minutes in one process, or three recorded plain
SIGTERM/SIGINT stops across process lifetimes, produce a hint to check
`openclaw gateway status --deep` for another supervisor. Under Kubernetes or
`OPENCLAW_SUPERVISOR_MODE=external`, that platform owns stops and replacements,
so repeated stops across process lifetimes are logged at info without the hint.

Restart-intent settlement has a one-second bound, including queued signals and
closed stores. If it stalls, SIGTERM proceeds with ordinary graceful shutdown:
record running sessions for resume, abort work, and run bounded cleanup. A locally
authorized SIGUSR2 can continue without the stored intent. An external SIGUSR2
that times out follows the normal `commands.restart` policy: it schedules a
restart if enabled and is ignored if disabled. A timed-out stored restart intent
may be lost.

A SIGTERM that arrives after an in-process restart released Gateway state stops
the Gateway and logs at info, since no restart intent can be read then. Deep local status shows
the last recorded shutdown reason and time for the selected state directory;
on Linux, it also reports competing user and system service units when inspecting
the native service. Failure outcomes keep their specific failure reason.

A SIGTERM or SIGINT that arrives during startup, before the Gateway has taken
state ownership and installed its own signal handling, stops it like any other CLI
command: the current startup step finishes or is cancelled and releases what it
holds, the Gateway does not take state ownership, and the process exits with status
`143` (`130` for SIGINT). No state lock is left behind, so a replacement in another
container can start normally. SIGKILL leaves locks; a replacement container
[waits for heartbeat expiry](/gateway/gateway-lock#container-restarts-and-replacements).

降级后，网关会拒绝架构比正在运行的构建支持更新的数据库。启动错误和 `openclaw gateway status --deep` 报告找到的和支持的架构版本、记录时的编写器构建以及拒绝构建。运行至少与支持这些架构的编写器一样新的版本，或者停止服务并恢复升级前的备份。启动保留退出状态 `78` 并在可能时停放托管 LaunchAgent。被拒绝的共享状态数据库无法记录新的生命周期行；错误日志解释了拒绝，深度状态报告它而不是不可用的关闭记录。

当共享状态数据库根本无法读取时（例如，文件损坏），`openclaw gateway status --deep` 会失败，退出状态为 `1`，并命名数据库路径和读取错误，而不是报告配置读取失败。停止 OpenClaw 进程，然后从经过验证的备份恢复该文件，正如 `openclaw doctor` 还建议的那样。

An in-process restart requested with `OPENCLAW_NO_RESPAWN=1` cannot reuse a runtime
that still owns resources. The process exits instead, allowing its supervisor to
start a fresh Gateway.

`--force` begins restart immediately and closes new admissions. It skips active-work
deferral, then follows the same marker, abort, persistence, and bounded-cleanup
path. Plain `restart` normally uses the service-manager restart path. The next
Gateway sends one ordinary resume input to each marked root session. After a crash
or `SIGKILL`, eligible roots with a persisted unfinished run receive that same
input. A session with both records still receives only one continuation.

在升级期间，重新启动会在现有网关状态中记录其原因和耗尽选项，而无需在旧网关仍在运行时启动架构迁移。如果不存在状态数据库，它会记录已跳过的意图记录并继续重新启动。

When an updater invokes the installed `gateway restart` command, its existing
update marker enables the five-minute startup watchdog after the managed process
is observed running. This lets an older updater complete a slow first-hop startup
without passing a new option. The watchdog includes migration, listener, and health
phases; phase changes cannot extend its cap. Explicit readiness budgets supplied
by newer update callers take precedence.

Ordinary standalone restarts keep waiting while the replacement process the
service manager started is still running before its listener opens, for example
during a state upgrade or plugin loading. After that, they renew their standard
readiness window when the replacement acquires its listener, supplies its
identity, or reports a new `/startupz` phase through its own listener. Repeated
startup phases, phases from another process, and a supervisor's next process do
not renew the window. The wait remains capped at five minutes; explicit
readiness deadlines still take precedence.

A running Gateway whose readiness remains unverified is reported as `still-starting`
(exit 2) when it still owns startup, with the last phase and
`openclaw gateway status --deep` as the next step. A stopped replacement or a
definite health or identity failure exits 1; verified readiness succeeds with exit 0.
See [Restart recovery](/gateway/restart-recovery).

在 Windows 上，托管 `gateway start` 和 `gateway restart` 允许最多 90 分钟的冷启动时间，使用三个默认更新步骤预算进行激活、加载和准备。托管更新恢复使用相同的限额，除非明确的 `update --timeout` 提供其每步预算。隐式 Windows 更新准备情况检查使用观察到的启动持续时间的十倍，范围在 90 到 120 分钟之间；天花板不能截断冷启动地板。这可以容纳慢速存储上的大型代理数据库；退出或健康检查失败的服务仍然可以更早地报告失败。在截止日期前仍处于启动状态的实时网关将继续运行并报告为 `still-starting`；更新保留就绪警告和恢复备份。

在 Windows 上，从网关服务进程启动的简单重启（包括代理的 shell 命令）会自动使用安全重启路径。正在运行的网关拥有延迟的计划任务切换，因此停止其进程树无法在重新启动之前杀死调用者。这需要一个可达的网关；该命令确认重新启动请求，而不是后继运行状况。之后使用 `openclaw gateway status` 验证恢复情况。

Windows 切换最多等待三分钟，以便传出网关退出，然后请求任务启动。仅在具有预期可执行文件的不同进程和网关入口点侦听配置的端口之后，它才会在 `logs/gateway-restart.log` 中记录 `restart finished`。此监听器检查使用相同的 90 分钟冷启动时间；它并不能证明渠道准备就绪。标记为 **Running** 的任务或单独的成功启动请求不算作恢复。

如果没有出现替换侦听器，日志将记录 `restart failed` 和要从外部终端运行的配置文件感知 `openclaw gateway restart --force` 命令。切换不会结束其自己的计划任务：在具有作业对象包含的安装中，这样做可能会在记录结果之前终止观察者。过时的正在运行的任务仍可能需要此外部恢复。

在 macOS 上，当 `openclaw gateway restart`、`stop`、`install` 或 `uninstall` 在托管 LaunchAgent 的进程树（包括代理的 shell 命令）内运行时，OpenClaw 检测到launchd 的服务环境，或者当手写的 plist 省略这些变量时，来自 PID launchd 作业报告的进程祖先。重新启动将交给独立的助手，这样 `kickstart -k` 就无法杀死调用者。停止、安装和卸载拒绝并要求您从外部 shell 运行命令。

没有网关服务标记的外部终端、外部监督的网关、节点服务和非 Windows 呼叫者保留其现有路由。显式 `--force`、`--wait`、`--preserve-definition` 或 `--skip-deferral` 也保留其现有行为和验证；它们不会隐式启用 `--safe`。

<Warning>
行内 `--password` 可能会暴露在本地进程列表中。建议使用 `--password-file`、环境变量或由 SecretRef 支持的 `gateway.auth.password`。
</Warning>

### <a id="install-identity"></a> 安装身份

服务管理（`install`、`start`、`stop`、`restart`、`uninstall`、医生服务修复和自更新服务处理）属于拥有主机服务的安装。这是 OS 帐户主目录下的标准 `.openclaw` 目录，或者是其中的命名配置文件项目的 `.openclaw-<profile>` 目录。命名配置文件使用不同的本机服务身份。

`OPENCLAW_HOME` 可以显式选择 OS 帐户主目录，包括该主目录的文件系统别名。进程主目录（`HOME` 或 `USERPROFILE`）和有效 OpenClaw 主目录必须解析为帐户主目录。指向其他地方的 `OPENCLAW_HOME`、`OPENCLAW_STATE_DIR` 或 `OPENCLAW_CONFIG_PATH` 被视为隔离状态并被跳过。重新定位或复制的状态树无法采用和重写帐户的主机服务。

Doctor 还会验证已安装服务中保存的环境。标准 `OPENCLAW_HOME` 不会阻止 `openclaw doctor --fix` 进入维护和导入旧凭证。 Doctor 仍然是迁移所有者：它会验证导入的凭据并在正常运行时读取恢复之前存档原始字节。

在 macOS 和 Windows 上，由原生服务管理的配置文件名称必须为小写。仅运行时使用的配置文件仍可使用大写，但在普通不区分大小写的文件系统上，`Main` 和 `main` 等仅大小写不同的名称会共享路径，因此无法安全地拥有彼此独立的原生服务。在 macOS 上，小写名称 `gateway` 和 `node` 也无法用于原生服务管理，因为其历史 LaunchAgent 标签会与默认的 Gateway 和 node-host 服务发生冲突。

命名配置文件还必须使用从 `OPENCLAW_PROFILE` 派生的本机服务标识。业务管理前取消设置`OPENCLAW_LAUNCHD_LABEL`、`OPENCLAW_SYSTEMD_UNIT`或`OPENCLAW_WINDOWS_TASK_NAME`；自定义身份仍然可用于默认配置文件或运行时 only/external-supervisor 设置。

在 Linux 上，发现还可以识别旧版 `openclaw-<profile>` 单元名称。当自定义系统单元的 OpenClaw 启动程序、服务帐户、配置文件和 state/config 路径标识该安装时，该自定义系统单元可以属于默认安装。 Discovery 使用 systemd 的有效命令和环境，包括插件和环境文件。如果多个自定义单元匹配或包装器使它们的身份不清楚，请使用 `OPENCLAW_SYSTEMD_UNIT` 指定预期单元； OpenClaw 不选择第一个带有其标记的单元。

仅当两个管理器加载的网关命令识别出选定的帐户、配置文件、state/config 路径和匹配的端口选择时，Doctor 才提供重复的用户单元清理。确认后，它会重新检查单位。不同或无法验证的身份使用户单元留在原地。 Cleanup 仅删除已确认的用户单元，然后报告任何剩余的匹配用户单元或无法验证的发现；另一个单元需要在稍后的医生运行中进行自己的检查和确认。

在 Linux 上，在更改配置、身份验证令牌或服务文件之前，`openclaw gateway install --force` 拒绝密封的 systemd 服务定义或无法验证写入权限的服务定义。该错误保留其 `SERVICE_DEFINITION_SEALED` 或 `SERVICE_DEFINITION_UNKNOWN` 前缀，并添加原因标记和下一步操作，而不打印私有路径、配置、环境值或底层检查错误。

对于 `[unsafe-permissions]`，在本地检查指定的工件类别。服务目录为`~/.config/systemd/user`；在全新安装时，其最近的现有祖先可能是 `~/.config`。服务状态目录属于所选的配置文件。检查目录元数据，而不是文件内容：

```bash
ls -ld ~/.config ~/.config/systemd ~/.config/systemd/user
```

全新安装时缺少目录是正常的。确认受影响的路径是您的且不是故意共享的后，使用 `chmod go-w <path>` 删除 group/other 写入访问权限，然后重试相同的命令。模式 `0700` 适用于私有目录。不要递归地 chmod、获取系统路径的所有权或使用 `sudo`/`--force` 来绕过检查。外国拥有的文件和密封安装需要部署所有者；检查失败需要首先恢复文件系统或本机服务管理器访问。

类型范围的 `service.d` 默认值被检查为共享只读输入，不需要写入访问权限。根拥有的选定单位和单位特定的插入项仍然受到保护。

### <a id="external-supervisors"></a> 外部监督器

仅当另一个进程管理器负责 Gateway 生命周期时，才设置 `OPENCLAW_SUPERVISOR_MODE=external`。在此模式下：

- `openclaw gateway restart` 保留现有的安全、强制和有界等待行为，同时针对已验证的正在运行的网关而不是 launchd、systemd 或任务计划程序。精确锁定重启交付在该网关内部运行，因此替换 CLI 在旧进程移交之前不会迁移共享状态。
- 原生的服务安装、启动、停止和卸载操作会被拒绝，并提示使用外部监督器。
- OpenClaw 自更新会被拒绝，以便由监督器停止 Gateway、替换并完成运行时，然后安全地重新启动它。
- 从新进程发起的重启会在干净退出前写入一个有界的 SQLite 交接记录。若持久化失败，Gateway 会回退到进程内重启，而不是在没有可消费交接记录的情况下退出。

外部监督器还可以声明共享状态写入的持久所有权：

```bash
OPENCLAW_SUPERVISOR_MODE=external \
  openclaw database ownership claim --manager gateway-supervisor --json
```

在声明之前，请通过外部监控器停止网关并停止任何嵌入式代理。 CLI 强制执行此程序：它拒绝实时网关或嵌入式代理所有者，并在提交声明时拥有独占的离线所有权。同时停止并验证每个早于 2026.8.1 的 CLI、Doctor、更新程序和本机应用程序进程，这些进程可以写入共享状态数据库。所有权合同 （[#121069](https://github.com/openclaw/openclaw/pull/121069)） 之前的进程不了解所有权行，因此无法追溯。仅在剩余的每个编写者使用所有权感知代码并携带 `OPENCLAW_SUPERVISOR_MODE=external` 后才声明。

重复声明相同的稳定管理者标识符不会产生额外效果；另一位经理被拒绝。没有自动声明或取消声明路径。一旦声明，未标记的可写共享状态打开在权限、模式迁移、附加修复、压缩或其他突变之前就会失败。只读访问权限仍然可用。这是针对意外未标记的同用户写入者的保护，而不是身份验证或租赁协议。

对于升级和回滚，让主管创建一个没有 SQLite sidecar 的合并 WAL- 一致复制快照，然后在激活之前运行目标版本自己的 `openclaw database preflight <copied-state.sqlite> --json`。仅数字模式版本并不能证明相同版本的附加形状是兼容的。请参阅 [ 数据库架构](/reference/database-schemas)。

`OPENCLAW_SERVICE_REPAIR_POLICY=external` 仍然是独立的 Doctor 修复策略。它不会声明运行时所有权；需要同时使用这两种行为的监督器应同时设置这两个变量。

外部监督器可以通过隐藏的机器契约协商并消费重启交接：

```bash
openclaw gateway restart-handoff capabilities --json
openclaw gateway restart-handoff consume --expected-pid <pid> --json
```

协议版本 `1` 支持 `consume` 操作。消费会在一次立即的 SQLite 事务中验证预期 PID 和有界交接字段。被接受的交接会在返回成功之前被删除，因此并发或重放的消费者不能同时接受它。PID 不匹配会保留给匹配的所有者；缺失、过期和无效的记录都不会授权重启。

有效的机器请求返回 JSON，退出代码为 `0`，包括非重新启动结果。无效参数返回 `reason: "invalid-expected-pid"`，退出代码为 `2`；状态存储失败返回 `reason: "store-unavailable"`，退出代码为 `1`。主管应该检查 `capabilities` 他们将使用的确切运行时或启动器，而不是从 OpenClaw 版本字符串推断支持或直接读取私有 SQLite 模式。

外部监管者实施还应应用这些验收规则：

- Bound 功能检查超时，该超时考虑了部署的运行时和存储上的完整 CLI 冷启动延迟，而不是假设热启动计时。
- 如果能力协商或切换消耗拒绝替换，则立即以非零状态退出，以便流程管理器的恢复策略可以运行。如果没有 Gateway 子级或侦听器，请勿保持活动状态。
- 将主管进程活跃度视为与替换启动和通道准备情况不同。仅当新网关拥有其侦听器且 `/startupz` 返回 `status: "started"` 后才报告成功；单独监控 `/readyz` 的配置通道运行状况，而 `/healthz` 仅证明活跃性。

### <a id="gateway-profiling"></a> Gateway 性能分析

- `OPENCLAW_GATEWAY_STARTUP_TRACE=1` 记录启动期间的阶段计时，包括每阶段 `eventLoopMax` 延迟和插件查找表计时（安装索引、清单注册表、启动计划、所有者映射工作）。 `process.bootstrap` 细分包括早期的 CLI 导入、配置、数据库准入、会话清单和工作区准备情况。每个引导步骤都会记录其与进程相关的 `start`、持续时间、调用计数和可用队列计数；重复的呼叫聚集在一个名字下。 `ready` 跟踪重复 `bootstrapSteps` 中的步骤名称和总计。嵌套步骤重叠，因此不应将它们的持续时间相加。
- `sidecars.worker-environments` gates readiness on placement recovery. Its `github-ready`, `workspaces`, `active`, and `publications` sub-spans distinguish publication admission, local workspace journal recovery, active placement/environment reconciliation, and publication recovery. Worker runtime assembly happens earlier; worker installation artifacts are prepared on demand.
- `cli.bootstrap.admission.state-snapshot` includes config recovery, database/session/workspace readiness, plugin validation, and device identity, as well as acquiring and releasing the read snapshot. It is not a database-copy timer. Plugin config and database readiness overlap. `admission.plugin-config` reports metadata-owner timings and plugin counts; `admission.plugin-metadata-completion` measures completion of the metadata snapshot. Existing `cli.command.config.snapshot.read.*` spans break down config I/O and validation.
- `OPENCLAW_GATEWAY_RESTART_TRACE=1` logs `restart trace:` lines for restart signal handling, shutdown phases, next start, ready timing, and memory metrics. Ordinary stops also start a fresh trace with `stop.signal.received`. The `restart.close.session-abort` phase includes recording running sessions and aborting their work. Named shutdown steps and coarse close phases emit `.begin` before waiting, then a duration when they settle; an unmatched begin identifies an entered phase that has not settled. These phases do not time every nested cleanup operation individually.
- `OPENCLAW_DIAGNOSTICS=timeline` 配合 `OPENCLAW_DIAGNOSTICS_TIMELINE_PATH=<path>` 会为外部 QA harness 写出尽力而为的 JSONL 启动诊断时间线（等同于配置 `diagnostics.flags: ["timeline"]`；该路径仍然只能通过环境变量设置）。再添加 `OPENCLAW_DIAGNOSTICS_EVENT_LOOP=1` 可包含事件循环样本。
- `pnpm build` 然后执行 `pnpm test:startup:gateway -- --runs 5 --warmup 1`，将 Gateway 启动与已构建的 CLI 入口进行基准测试：首次进程输出、`/healthz`、`/readyz`、启动 trace 时序、事件循环延迟以及插件查找表耗时。
- `pnpm build` 然后 `pnpm test:restart:gateway -- --case skipChannels --runs 1 --restarts 5` 在 macOS 或 Linux 上对进程内重新启动进行基准测试（Windows 上不支持；重新启动需要 `SIGUSR2`）。使用 `SIGUSR2`，在子进程中启用两个跟踪，并记录下一个 `/healthz`、下一个 `/readyz`、停机时间、就绪计时、CPU、RSS 和重新启动跟踪指标。
- Session projection warming overlaps transport setup after session admission and request-context preparation. Readiness waits for initial session materialization; a listener can be live while that gate remains pending. Marked sessions receive ordinary resume inputs during startup without waiting for their agent runs to finish. Update canaries continue to defer session catalogs until activation.
- `/healthz` 表示存活状态；`/readyz` 表示可用就绪状态。请将 trace 行和基准输出视为归因信号，而不是从单次时间跨度或样本得出的完整性能结论。

对于持久启动跟踪，请在全局 `~/.openclaw/.env` 文件（`%USERPROFILE%\.openclaw\.env` 在 Windows 上）中设置 `OPENCLAW_GATEWAY_STARTUP_TRACE=1`，或使用配置 `env.vars` 块。参见[环境变量](/help/environment)。服务定义中的现有启动跟踪分配（包括 Windows `gateway.cmd` 中的 `set "OPENCLAW_GATEWAY_STARTUP_TRACE=1"`）也可以在 `openclaw gateway install --force` 和服务修复中保留。生成的服务价值仍然具有权威性；不保留任意 `OPENCLAW_*` 脚本编辑。

Stops and restarts record running sessions before aborting their work. Shutdown
logs name cleanup steps that fail or exceed their bounded grace. The Gateway
does not wait for active agent work to finish. Diagnostics do not change cleanup
budgets or the service manager's stop deadline.

The `plugin-registry` and `plugin-metadata` shutdown spans include nested process
and database cleanup. Compare their child spans before attributing a long close
to a plugin. A broken service-child stdin shutdown write does not fail cleanup
when the process owner still verifies its closing receipt and descendant
extinction. Missing receipts or unverifiable descendants remain cleanup failures.
Completed cleanup attempts retain their failures for the originating run and scope.
A later shutdown warns about these historical failures instead of treating them as
active resources; failures while draining current runs still fail that shutdown.

A client disconnect leaves interactive setup available for reconnect. A Gateway
stop or restart closes setup prompts before cleanup. Settings writes already
in progress may finish, but setup will not wait for another answer during shutdown.
After the Gateway starts again, reopen setup and check the saved settings.
