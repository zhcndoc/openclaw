---
summary: "实验性本机沙箱执行流和节点支持的远程执行"
read_when:
  - "您正在启用实验性沙箱执行服务器"
  - "您正在配对节点上运行 Codex 本机执行"
title: "Codex 沙箱进程流式传输"
sidebarTitle: "沙盒流式传输"
---

选择加入沙盒本机执行的流式传输，以及节点支持的远程执行与其有何不同。 [Codex harness运行时 ](/plugins/codex-harness-runtime) 指南的一部分； [ 每个部分移动的位置](/plugins/codex-harness-runtime#where-each-section-moved) 列出每个部分。

## <a id="experimental-sandbox-process-streaming"></a> 实验性沙盒进程流式传输

原生沙盒执行仍需通过 `appServer.experimental.sandboxExecServer` 选择性启用。启用后，对于处于活动状态的 OpenClaw 沙盒，沙盒进程会按顺序流式传输 stdout、stderr 或 PTY 输出通知。OpenClaw 仅保留有限的近期输出缓冲区，用于轮询和重放，因此长时间运行的进程不会无限制地增大应用服务器桥接的负载。进程退出和清理仍与沙盒所拥有的进程绑定。环境注册失败时，绝不会回退到主机执行。

交互式命令接收真实终端。 Ctrl-C 会中断交互式和非交互式本机命令。关闭 exec-server 连接会取消其未完成的 HTTP 请求，并在释放沙箱租约之前等待清理。

有关配置和仅限本地的传输限制，请参阅[沙盒化原生执行](/plugins/codex-harness-reference#sandboxed-native-execution)。

Node-backed `remote-exec`, whether on a paired device or the same Crabbox cloud
profile used for OpenClaw worker turns, is separate from the experimental
local sandbox flag. Codex app-server and model auth stay on the Gateway, while
an explicitly authorized managed exec-server on the enrolled node owns
process, filesystem, capability, and credential-free HTTP operations. The
Gateway rejects authentication, cookie, API-key, and other sensitive HTTP
headers before they reach the node; authenticated HTTP must run on the
Gateway. The existing duplex node channel carries the Codex JSON-RPC stream
without starting an OpenClaw worker child or consuming a worker slot. Explicit
Gateway command allowlisting remains required. Launch needs per-attempt
allow-once approval or exact admitted session Full access with node-local
full/off policy. Full access never overrides local deny, ask, or allowlist
restrictions, pairing, hosting consent, command authorization, or tool policy.
The node reads its exec approvals when the attempt starts and rechecks its exec
config immediately before spawning the pinned binary. Each attempt owns an isolated Gateway app-server client so its
remote environment registration retires with that attempt. Disconnect ends the
active attempt and its remote processes; reconnect allows only a fresh
attempt. Normal Codex turns work, but `/btw` side questions are blocked because
they are not placement-bound. The placement workspace does not confine
execution: process and filesystem access remain bounded only by the node's
operating system account.

分配给活动远程放置的轮次使用该执行所有者，包括可写沙箱检查。网关仍然根据其主机文件系统策略准备源文件并提示附件；远程执行根仍归该放置所有。本地沙箱分配保留用于没有远程放置的回合。
