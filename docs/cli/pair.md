---
summary: "`openclaw pair` CLI 参考（批准显示配对码的浏览器）"
read_when:
  - 浏览器显示了配对码，需要批准配对
  - 想连接浏览器而无需粘贴 Gateway 令牌
title: "配对"
---

# `openclaw pair`

此命令用于批准显示配对码的浏览器。在 Control UI 中选择 **Pair this browser** 可获取配对码。参阅[使用配对码配对浏览器](/web/control-ui/connect-and-pair#pair-a-browser-with-a-code)。

```bash
openclaw pair ABCD-EFGH
openclaw pair work:ABCD-EFGH
```

使用命名配置文件运行的 Gateway 会把配置文件名称放在配对码前面，例如 `work:ABCD-EFGH`。命令会使用 `work` 配置文件，等同于运行 `openclaw --profile work pair ABCD-EFGH`，并在询问前打印实际连接的配置文件。前缀仅用于选择连接目标，其后的八个字符是配对码。若前缀指定的配置文件与 `--profile` 不同，配对会被拒绝。使用 `--container` 时，配对码会原样传给容器内的 CLI，由它在容器内选定配置文件。

命令会显示 Gateway 掌握的浏览器信息，然后询问是否批准。

```text
A browser is asking to pair with administrator access to this Gateway.

  Gateway profile     work
  Code                ABCD-EFGH
  Browser (reported)  Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) ...
  Address             203.0.113.7
  Page (reported)     https://gateway.example
  Browser ID          1a2b3c4d
  Requested           just now
```

**Address** 是 Gateway 看到的对端地址。标有 `(reported)` 的行由请求方提供，仅供参考。请将 **Code** 与眼前页面上的命令核对。

只批准自己请求的配对码。任何人都可以显示配对码，批准他人发给你的配对码会授予对方浏览器对你的 Gateway 的管理员控制权。选择拒绝会通知浏览器该请求已被拒绝。

批准后的效果与 `openclaw devices approve` 相同。浏览器会成为拥有 Control UI 管理员权限范围的操作员设备，你自己的连接也必须拥有相应权限。设备将显示在 `openclaw devices list` 和 Devices 页面中。要终止其访问，请运行 `openclaw devices remove <deviceId>`。

若浏览器已配对，且其操作员令牌已被撤销或轮换为权限更少的令牌，该命令会拒绝请求。要恢复管理员访问权限，可在 Gateway 主机上运行 [`openclaw dashboard`](/cli/dashboard)，再在该浏览器中打开生成的链接。也可以用 `openclaw devices remove <deviceId>` 删除设备，并在配对码有效期内重新运行配对命令。

配对码中的字母可用大写或小写，连字符可省略。配对码在十分钟后过期，且只能使用一次。

## <a id="options"></a> 选项

- `--yes`：直接批准并打印详情。
- `--json`：以 JSON 输出结果。需要 `--yes`。
- `--url <url>`、`--port <port>`、`--token <token>`、`--password <password>`、`--timeout <ms>`：选择 Gateway 连接。

## <a id="running-it-over-ssh"></a> 通过 SSH 运行

普通的 `ssh host openclaw pair ABCD-EFGH` 没有终端来回答确认提示，因此无法批准。请使用 `ssh -t host openclaw pair ABCD-EFGH`。

## <a id="requirements"></a> 要求

Gateway 必须正在运行，CLI 连接需要 `operator.admin` 权限。配对码只能建立设备配对。配置了 `gateway.roles` 的 Gateway 会拒绝此类请求，请使用能识别用户身份的 Gateway 登录方式。

如果命令提示没有浏览器在等待，请确认命令和浏览器连接的是同一个 Gateway。复制包含配置文件前缀的配对码。如果该 Gateway 指定了 `OPENCLAW_STATE_DIR` 或 `OPENCLAW_CONFIG_PATH`，执行命令时也需使用相同值。浏览器确认 **Cancel** 后，请求会撤回，原配对码也会失效。已获批准的设备需要通过 Devices 页面或运行 `openclaw devices remove <deviceId>` 撤销访问。
