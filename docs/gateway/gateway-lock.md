---
summary: "网关单例守护：文件锁加上 WebSocket/HTTP 绑定"
read_when:
  - "运行或调试网关进程"
  - "调查单实例强制执行时"
title: "网关锁"
---

## <a id="why"></a> 为什么

- 只有一个 gateway 进程应拥有一个状态目录；运行额外的 gateway 时，请使用隔离的 profile、状态目录、配置和端口。
- 在崩溃后恢复所有权或 SIGKILL 当记录的进程被确认死亡时。
- 当另一个 gateway 已经占用该端口时，快速失败并给出清晰的错误。

## <a id="three-layers"></a> 三层

Startup 在发布兼容性元数据并绑定其侦听器之前建立状态所有权：

每个服务器启动都使用相同的准入，包括通过容器启动启动的临时网关。直接服务器保留所有权，直到关闭完成。托管服务器使用运行循环的现有所有者，该所有者仍然负责重新启动切换和释放；关闭一代服务器并不会释放该所有者。

1. **进程所有者** 专门创建一个由解析的共享状态数据库路径作为键控的 sidecar。网关启动、嵌入式代理和离线维护都在争夺同一个所有者。 `OPENCLAW_ALLOW_MULTI_GATEWAY=1` 不允许共享可变状态。
2. **兼容性投影**在历史状态-本地锁中发布所有者的PID、进程启动身份、角色和运行时端口。支持的旧版网关使用它来检测当前进程。它是流程所有者下的元数据，而不是独立的生命周期所有者。
3. **Socket bind** 绑定 HTTP/WebSocket 监听器（默认 `ws://127.0.0.1:18789`）作为独占 TCP 监听器。

During startup or restart, the Gateway waits up to five minutes for another OpenClaw process to release state ownership. It checks ordinary contention every 250 ms so a prolonged shutdown does not leave the replacement sleeping after ownership is released. An owner in another Linux PID namespace is waited on for up to 95 seconds, which covers its 90-second heartbeat expiry after a crash. If it is still renewing its heartbeat after that, startup or Doctor fails as before and can be retried, for example by the container restart policy. Startup logs report the heartbeat age while waiting and the elapsed time when ownership is acquired.

Startup's earlier shared-state discovery also waits up to five minutes for live offline maintenance to finish, including after an update or service restart. It reports the current maintenance PID and role every 30 seconds, then reports admission or failure. Cancellation still ends the wait. The wait never kills the maintenance process, reclaims its live lock, or repeats admitted discovery work; if it expires, let the recorded process finish before retrying startup.

### <a id="state-and-config-locks"></a> 状态和配置锁

- 在 Linux 和 macOS 上，流程所有者居住在 `$OPENCLAW_STATE_DIR/tmp/openclaw-<uid>/state.<hash>.lock`。它使用选定的状态存储，无需对其父级进行写访问，也无需依赖于系统临时目录。在 Windows 上，它位于用户的 `AppData/Local/OpenClaw/locks/openclaw-state-owners` 目录下。该哈希标识已解析的共享状态数据库路径。 `TMPDIR` 不会更改此命名空间。
- 破坏性清理在删除状态内容的同时保留了进程所有者和兼容性投影，因此新的启动仍然被阻止，直到本机数据库资源和破坏性操作解决为止。正常发布会移除 sidecar；它们没有附带 SQLite 协调器数据库。
- Cleanup 在删除状态之前拒绝重定向数据库或运行时锁定路径：删除内部符号链接可以选择新所有者，同时原始文件保持锁定状态。在重试之前选择实际的状态根目录和真实的内部目录。整个状态根的别名仍然受支持。
- Ownership uses exclusive file creation and fs-safe's existing checked release and stale-recovery protocol. A dead process or a verified changed process start identity permits recovery. For owners in the same PID namespace, age alone never revokes a live owner. Unreadable ownership remains a refusal.
- On macOS, new owner records include a purpose-specific digest of the hardware identity. A matching digest and a different kernel boot identity prove the previous owner stopped, even if the hostname changed. Different valid machine evidence remains unverifiable. Unavailable machine evidence falls through to the existing host, boot, and process checks. Linux keeps its existing recovery rules because machine IDs can be cloned or change between boots; it still requires the same PID namespace before inspecting a PID. Within one boot, macOS still tolerates hostname changes. Raw machine identifiers are never stored.
- One successful macOS start writes the machine digest to both sidecars and the database owner lease. Legacy records keep their existing recovery rules; a pre-upgrade orphan whose hostname and boot both changed may need explicit recovery once. Older binaries ignore the added field when reading new records, preserving their existing rollback behavior.
- Same-host Windows ownership uses the recorded PID and absolute process start time, without requiring a PowerShell boot-time query. Older records with boot timestamps use the same process-identity checks even when those timestamps disagree. A Linux PID reused as an unrelated worker thread is no longer the original owner. If process identity cannot be confirmed, stop the recorded holder before retrying; do not remove its lock while it may still be running.
- Linux reads the PID namespace identity from the `/proc/self/ns/pid` symlink, so PRoot environments can verify ownership even when following that link with `stat` fails. The boot identity and namespace link must remain readable; unavailable identity does not disable ownership checks.
- Only explicitly launcher-bound CLI respawns record their launcher's PID and start identity. Detached update drivers retain independent maintenance ownership. Launcher loss requests graceful termination so Doctor can settle repairs, release leases, and restore services; the heartbeat worker supplies the same cancellation and bounded escalation if the main thread is blocked. Peers preserve custody until the owner exits, then recover its stale claim.
- A dedicated worker renews the lock's mtime while the Gateway is busy. The worker and its parent measure the last successful renewal using the same wall-clock timestamp, including on Bun where worker-relative clocks have different origins. After a long pause or clock adjustment, the owner verifies the held inode and exact acquisition bytes before renewing. A process that retains its physical lock can resume safely; a removed or replaced lock ends ownership. Persistent renewal failures use a 60-second failure deadline. The shared heartbeat never advances beyond the oldest timestamp supplied to its locks.
- Ordinary 读取重用经过验证的流程所有者和兼容性投影托管，而本地网关或嵌入式所有者接受工作。所有者丢失、释放、清理和模式维护转换使保留的路径无效；没有每次读取的到期计时器。没有服务本地进程所有者的读取保留新的验证。失败的初始验证会拒绝受影响的读取；下一次读取重试。
- 写入、模式和维护转换、租赁授予以及每个通用 SQLite 工作人员作业在准入时保留新的所有权检查。在该准入重用过程保管中重复读取访问检查。这不会取代物理数据库身份、调用者授权、本机资源保管或 transaction/commit 准入。
- A missing namespace in a legacy Windows or macOS file lock (written before 2026.10.1) permits reclamation only after its heartbeat is more than 90 seconds old and native PID liveness or a recorded process start-time mismatch proves the owner stopped. It never grants local maintenance authority. On those platforms a PID names one process on the whole host. A missing or unreadable Linux namespace stays unverifiable and does not grant maintenance authority, even when a matching SQLite lease is absent or expired; lease expiry is not proof that a holder in another PID namespace stopped. After physical lock custody is acquired, an expired namespace-less SQLite Gateway lease can still be cleared by the explicit recovery path below when its inspected record is unchanged. Ordinary access to an existing compatible database, including restart-intent writes for older Gateways, does not require reclamation. Foreign schema and offline-maintenance owners still defer access; metadata snapshots require verified live or dead ownership before choosing a live backup or offline copy.
- Schema/bootstrap 工作借用了实时本地网关或维护所有者的保留权限。如果没有，它会短暂获取相同的进程门和历史投影，因此新的 CLI 无法将状态迁移到受支持的旧网关下。已接受的作品将保留两者直至其解决，即使在其根源停止授予权限之后也是如此。
- 兼容性投影为 `$OPENCLAW_STATE_DIR/tmp/openclaw-<uid>/gateway.state.lock`（在没有用户的平台上为 `openclaw` ID）。新运行时不会创建历史每个配置锁或任何 `.sqlite` 锁同伴。 Discovery 仍会读取受支持的旧运行时的历史配置和状态锁。
- A 活动所有者在任一进程绑定其端口之前阻止另一个启动。如果等待到期，启动会报告：

  ```text
  GatewayLockError("failed to acquire gateway state ownership; waited <ms>ms for Gateway state ownership at <lockPath>")
  ```

  `<lockPath>` is the lock file that blocked the last attempt. When a historical lock file did, that file is named; otherwise it is the process owner sidecar (`state.<hash>.lock`), which is the file ownership actually lives in and may be the only lock the failure involves — the compatibility projection is metadata written lazily and may not exist. Failures that are not contention — an unwritable lock directory, for example — still name it.

### <a id="socket-bind"></a> 套接字绑定

- 遇到 `EADDRINUSE` 时，启动会以 500ms 间隔重试绑定，最多 20 次（总计约 10 秒），以避开最近退出进程之后的 `TIME_WAIT` 窗口。
- 如果重试后端口仍然被占用：

  ```text
  GatewayLockError("another gateway instance is already listening on ws://127.0.0.1:<port>")
  ```

- 其他绑定失败：

  ```text
  GatewayLockError("failed to bind gateway socket on ws://127.0.0.1:<port>: <cause>")
  ```

关闭时，网关会关闭其服务器并解决拥有的工作，然后再释放其进程所有者和兼容性投影。离线维护关闭准入并通过状态、链接的 config/credential 和别名删除保留两个 sidecar，然后在释放所有权之前耗尽其剩余的数据库资源。

进程内重新启动在网关循环的生命周期内运行，因此关闭触发重新启动的配置重新加载或请求无法取消状态所有权重新获取。重新获取失败的根本原因包含在网关日志中。与另一个所有者的争用保留了上面的启动等待。

在 Unix 上，破坏性清理会保留 SQLite 的本机排除，直到数据库被删除。在Windows上，SQLite的打开文件句柄阻止取消链接； cleanup 命令在删除之前关闭其自身的检查。本机清理必须在进程所有权释放之前完成。

正常升级通过兼容性投影和历史所有者检查来保留与较旧的状态本地锁运行时的互斥。释放两个 sidecar 后，破坏性清理仅删除其文件系统标识仍与其拥有的目录匹配的空目录。替换目录或新所有者的文件保持不变，并且清理报告删除已中断。托管更新路径在突变之前停止旧服务。早于州地方所有权的二进制文件保留其现有的支持升级停止检查。

<a id="recover-a-crashed-foreign-owner" />

## Container restarts and replacements

Docker and Podman's default hostname records the container ID. Restarting the
same container can reclaim a lock from its previous PID namespace immediately.
A replacement container, or one with a custom hostname that cannot be identified
as the same container, waits while the previous owner is renewing its heartbeat.
The previous owner normally renews it every 15 seconds. After more than 90
seconds without renewal, the replacement takes over automatically. If the
previous owner is still renewing after about 95 seconds, the replacement exits
as before and its restart policy can retry. A graceful shutdown releases the
lock without waiting for expiry.

Do not pause a Gateway for longer than 90 seconds while starting a replacement
on the same state directory. If the old container resumes after takeover, it can
briefly run alongside the replacement until its next restart. SQLite's native
locking still protects the database file.

### Supervisor-verified recovery

Set `OPENCLAW_GATEWAY_REQUIRE_NAMESPACE_PROOF=1` on every process that can take
ownership of the shared state, including the Gateway and Doctor. With this
setting, a stale heartbeat or a matching container hostname cannot authorize
takeover from another Linux PID namespace.

Before starting the Gateway, a supervisor can recover the records of a container
it has verified stopped. Supply the namespace identity captured in that container:

```sh
openclaw gateway recover-lock --terminated-namespace "$namespace_json" --json
```

The JSON object contains `platform` (`linux`), `host` (the hostname), `identity`
(the kernel boot ID), `pidNsInode` (the decimal PID namespace inode as a string),
and `pidNsInitStartTicks` (PID 1's start time in kernel clock ticks).
OpenClaw checks every lock file and the Gateway database lease against that
identity. When PID numbers overlap with the caller's namespace, it also checks
that each recorded process stopped. If the supervisor cannot verify the previous
container, or a foreign record lacks the PID 1 start time, leave recovery to an
operator.

## Recovering an older legacy record

Records from 2026.9.6 and earlier do not carry the newer Gateway-role process-lock contract. An unverifiable record can name a process that already stopped; stopping that PID again does not repair the record. Independently verify that no Gateway using this state is running on the host or in any container sharing it. Use a current OpenClaw CLI with the same state directory and profile to inspect the record:

```sh
openclaw gateway recover-lock --json
```

Then run `openclaw gateway recover-lock --confirm <confirmation> --json` with the returned confirmation and retry Doctor. This diagnostic command is hidden from ordinary help. It refuses a changed record and clears a matching SQLite Gateway lease only while holding physical custody of the state. Do not confirm recovery while a shared-state Gateway may still be alive. An older installed CLI may not have this command.

## <a id="operational-notes"></a> 操作说明

- 如果端口被另一个非网关进程占用，错误信息相同；请释放该端口或使用 `openclaw gateway --port <port>` 选择其他端口。
- `OPENCLAW_ALLOW_MULTI_GATEWAY=1` 允许多个 config/runtime 实例，但不共享可变状态。每个实例仍需要唯一的 `OPENCLAW_STATE_DIR`。
- Under a service supervisor, a new gateway process that hits either error above first checks `/healthz` on the existing process. If that process is healthy, the new process leaves it in control instead of failing. On systemd, it exits with code `78`. A direct-Gateway unit's `RestartPreventExitStatus=78` stops `Restart=always` from looping on a lock or `EADDRINUSE` conflict; a launcher-managed install outside a trial retries with crash backoff (1, 2, 5, 10, then 30 seconds indefinitely). If the existing process never becomes healthy, the health-check retry is time-bounded and startup then fails with the lock error above instead of looping forever.
- A hardened systemd unit can fail the state ownership lock with `openat2 beneath root: Function not implemented (os error 38) | ENOSYS` even on a kernel that supports `openat2` (Linux 5.6 or newer). On the reported Ubuntu 24.04 / systemd 255 setup, `RestrictSUIDSGID=true` installs a seccomp filter that returns `ENOSYS` for `openat2`. Releases without the guarded fs-safe fallback (2026.9.5 and 2026.9.6) then crash-loop at startup, and Doctor on those releases can report the failure as unavailable maintenance ownership instead of the underlying `ENOSYS`. Do not delete lock or state files for this error. Upgrade to a release with the guarded fallback and keep `RestrictSUIDSGID=true`. If an upgrade is unavailable, temporarily removing the directive from the unit and its drop-ins, running `systemctl --user daemon-reload`, and restarting the service can confirm this filter interaction. This reduces service hardening; restore the directive when upgrading. See [Secure file operations](/gateway/security/secure-file-operations) for native and fallback behavior.
- macOS 应用在启动网关前会保留自己的轻量级 PID 保护；上面的文件锁和套接字绑定才是实际的运行时强制机制。

## <a id="related"></a> 相关内容

- [Multiple Gateways](/gateway/multiple-gateways) - 使用唯一端口运行多个实例
- [故障排查](/gateway/troubleshooting) - 诊断 `EADDRINUSE` 和端口冲突。
