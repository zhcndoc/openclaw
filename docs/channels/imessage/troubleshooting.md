---
summary: "修复了丢失的 imsg 二进制文件、静默入站、忽略的 DM 和组以及失败的远程附件"
read_when:
  - "调试iMessage发送或接收"
  - "恢复停止传递消息的网桥"
title: "iMessage 故障排除"
sidebarTitle: "故障排查"
---

针对 iMessage 通道的症状优先修复，以及配置参考链接。

## <a id="troubleshooting"></a> 故障排查

<AccordionGroup>
  <Accordion id="imsg-not-found-or-rpc-unsupported" title="未找到 imsg 或 RPC 不受支持">
    验证二进制文件和 RPC 支持：

    ```bash
    imsg rpc --help
    imsg status --json
    openclaw channels status --probe
    ```

    如果检查报告 RPC 不受支持，请更新 `imsg`。如果私有 API 操作不可用，请在登录的 macOS 用户会话中运行 `imsg launch` 并再次检查。如果网关未在 macOS 上运行，请使用 SSH](/channels/imessage/setup#remote-mac-over-ssh) 设置上的 [Remote Mac，而不是默认的本地 `imsg` 路径。

  </Accordion>

  <Accordion title="Replies fail after an app update, but channel status is healthy">
    A successful `channels status --probe` checks RPC/read access, not whether Messages can send. Automation failures can therefore coexist with a healthy probe and working inbound messages.

    For structured AppleScript failures, OpenClaw includes launch-context guidance with the send error. Error `-1743` means Messages Automation was denied. Error `-1712` is an Apple event timeout: a missing grant is one possible cause, not a confirmed diagnosis.

    Check **System Settings → Privacy & Security → Automation** on the Mac running Messages:

    - For a local app-managed Gateway, check the Gateway/launcher process macOS identifies. An app update that switches Node to Bun, or first moves the service to the stable `~/.openclaw/runtime/service/bun` path, needs this grant approved once; later updates keep that path. The error includes the current local Gateway runtime path to help distinguish it from an old entry.
    - For SSH or custom wrappers, check that Mac's actual SSH/wrapper launch context, not the remote Gateway host's runtime.
    - A grant to Terminal or OpenClaw.app does not by itself establish access for a background service.

    Review the required grant in that user session, then verify delivery through the same Gateway and launch context using an explicitly requested test message to a consenting recipient. A Terminal-only test does not validate the background service. Pending replies may drain after recovery; do not resend them manually before checking their delivery outcome.

    See [iMessage permissions](/channels/imessage/setup#requirements-and-permissions-macos) and [Gateway hosting](/platforms/mac/bundled-gateway). Changing a runtime symlink is not a verified permission-continuity fix.

  </Accordion>

  <Accordion id="messages-send-but-inbound-imessages-do-not-arrive" title="消息已发送，但入站 iMessage 未到达">
    首先确认消息是否到达了本地 Mac。如果 `chat.db` 没有变化，即使 `imsg status --json` 报告桥接器健康，OpenClaw 也无法收到该消息。

```bash
imsg chats --limit 10 --json
imsg watch --chat-id <chat-id> --json
sqlite3 ~/Library/Messages/chat.db \
  "select datetime(max(date)/1000000000 + 978307200, 'unixepoch', 'localtime'), max(ROWID) from message;"
```

    如果手机发送的消息没有创建新的行，请先修复 macOS Messages 和 Apple Push 层，再修改 OpenClaw 配置。一次性的服务刷新通常就足够了：

```bash
launchctl kickstart -k system/com.apple.apsd
launchctl kickstart -k gui/$(id -u)/com.apple.CommCenter
launchctl kickstart -k gui/$(id -u)/com.apple.identityservicesd
launchctl kickstart -k gui/$(id -u)/com.apple.imagent
imsg launch
openclaw gateway restart
```

    从手机发送一条新的 iMessage，并在调试 OpenClaw 会话之前确认出现了新的 `chat.db` 行或 `imsg watch` 事件。不要把这当作周期性的桥接器重启循环来运行；在工作进行中反复执行 `imsg launch` 加上网关重启，可能会中断投递并让正在运行中的通道会话悬空。

  </Accordion>

  <Accordion id="gateway-is-not-running-on-macos" title="网关未在 macOS 上运行">
    默认 `cliPath: "imsg"` 必须在登录消息的 Mac 上运行。在 Linux 或 Windows 上，将 `channels.imessage.cliPath` 设置为通过 SSH 连接到该 Mac 并运行 `imsg "$@"` 的包装器脚本。

```bash
#!/usr/bin/env bash
exec ssh -T messages-mac imsg "$@"
```

    然后运行：

```bash
openclaw channels status --probe --channel imessage
```

  </Accordion>

  <Accordion id="dms-are-ignored" title="DM 被忽略">
    检查：

    - `channels.imessage.dmPolicy`
    - `channels.imessage.allowFrom`
    - 配对批准（`openclaw pairing list imessage`）

  </Accordion>

  <Accordion id="group-messages-are-ignored" title="群组消息被忽略">
    检查：

    - `channels.imessage.groupPolicy`
    - `channels.imessage.groupAllowFrom`
    - `channels.imessage.groups` 白名单行为
    - 提及门控：显式模式或路由代理的身份 name/emoji；在有效根或帐户 `groups` 映射中为聊天设置 `requireMention: false`，以处理来自允许发件人的所有消息

  </Accordion>

  <Accordion id="remote-attachments-fail" title="远程附件失败">
    检查：

    - `channels.imessage.remoteHost`
    - `channels.imessage.remoteAttachmentRoots`
    - 网关主机上的 SSH/SCP 密钥认证
    - 网关主机的 `~/.ssh/known_hosts` 中是否存在主机密钥
    - 运行 Messages 的 Mac 上远程路径是否可读

  </Accordion>

  <Accordion title="Replies fail after an app update with AppleScript -1712 or -1743">
    A working inbound connection or successful read probe does not prove that Messages Automation is authorized. OpenClaw reports observed AppleScript Automation send failures in the account warning shown by `openclaw channels status`, including when inbound remains connected. During the current account run, the warning clears after a successful send, not a successful read probe. Restarting the Gateway resets this observed status; it does not transfer the grant.

    On the Messages Mac, open **System Settings → Privacy & Security → Automation** and allow Messages for the process that runs `imsg`. For an app-managed background Gateway using bundled Bun, check the current `bun` entry. App updates use a new concrete runtime path, so a grant for an older `node` or `bun` runtime, Terminal, or OpenClaw.app may not cover the running service. Use `openclaw gateway status --deep` to inspect the service command.

    AppleScript `-1712` is a timeout, not proof of a denied grant: also check for a hidden permission prompt or an unresponsive Messages.app. After restoring access, retry a send through the Gateway in the same user session. A terminal-only test can use a different permission identity. Review queued replies before manually sending replacements.

    This recovery does not preserve or transfer macOS grants between runtime builds. See [macOS permissions](/platforms/mac/permissions).

  </Accordion>

  <Accordion id="macos-permission-prompts-were-missed" title="macOS 权限提示被错过">
    Review Full Disk Access and Messages Automation in the logged-in Messages user’s macOS session for the process context that actually runs OpenClaw/`imsg`. See [Requirements and permissions](/channels/imessage/setup#requirements-and-permissions-macos), including the SSH-wrapper edge case.

    A successful command in Terminal only verifies Terminal’s context. It does not establish permissions for a LaunchAgent or SSH wrapper. Verify the configured Gateway’s send path with an explicitly requested test message, not an automatic health-check send.

  </Accordion>
</AccordionGroup>

## <a id="configuration-reference-pointers"></a> 配置参考指针

- [配置参考-iMessage](/gateway/config-channels#imessage)
- [网关配置](/gateway/configuration)
- [配对](/channels/pairing)

## <a id="related"></a> 相关内容

- [Channels Overview](/channels) — 所有支持的通道
- [BlueBubbles 移除与 imsg iMessage 路径](/announcements/bluebubbles-imessage) — 公告与迁移摘要
- [来自BlueBubbles](/channels/imessage-from-bluebubbles) — 配置转换表和逐步切换
- [配对](/channels/pairing) — DM 身份验证和配对流程
- [Groups](/channels/groups) — 群聊行为和提及门控
- [通道路由](/channels/channel-routing) — 消息的会话路由
- [Security](/gateway/security) — 访问模型和强化
