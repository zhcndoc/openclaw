---
summary: "`policy check`、`policy compare` 以及管理它们的 `plugins.entries.policy.config` 设置"
read_when:
  - "您想要在创作时运行策略检查"
  - "您想要将策略文件与编写的基线进行比较"
  - "您需要更改策略工件所在的位置或对其进行哈希锁定"
title: "运行和配置策略检查"
sidebarTitle: "运行检查"
---

在创作期间运行检查及其背后的插件设置。 [`openclaw policy`](/cli/policy) 参考的一部分。

## <a id="run-checks"></a> 运行检查

在编写期间运行仅策略检查：

```bash
openclaw policy check
openclaw policy check --agent ops
openclaw policy check --json
openclaw policy check --severity-min error
```

`policy check` 仅运行策略检查集并发出证据、发现和证明哈希值。当启用策略插件时，相同的发现也会出现在 `openclaw doctor --lint` 中。在具有显式所有权的多代理队列中，传递 `--agent <id>`，以便命令从该代理的工作区读取受管理的声明和 `policy.jsonc`。独家代理或保留的旧所有者配置仍然可以在没有该标志的情况下解析； OpenClaw 从不选择任意的第一代理。

`policy check`, `policy compare`, and `policy watch` emit JSON when `--json` is
set or stdout is piped. Command-owned failures after option parsing emit `ok: false` and
`error: { type: "cli_error", message: "..." }` on stdout, preserve the diagnostic
on stderr, and exit with `2`. `watch` emits one JSON object per line, including
failures after any earlier reports.

Human-readable reports sanitize terminal and bidirectional controls in data values;
embedded line breaks are shown as escapes. JSON output retains the original values.

将运算符策略文件与已编写的基线进行比较：

```bash
openclaw policy compare --baseline official.policy.jsonc
openclaw policy compare --baseline official.policy.jsonc --agent ops
openclaw policy compare --baseline official.policy.jsonc --policy policy.jsonc --json
```

`policy compare` checks policy-file syntax against policy-file syntax; it does
not inspect runtime state, evidence, credentials, or secrets. It uses the same
rule metadata that governs scoped overlays: allowlists must stay equal or
narrower, denylists must stay equal or broader, required booleans must keep
their value, ordered strings may only move toward the stricter end of the
configured order, and exact lists must match. The baseline can be an
organization-authored policy; the checked policy may add stricter values or
extra rules. A top-level checked rule can satisfy a scoped baseline rule when
it is equally or more restrictive. Scope names do not need to match between
files; comparison is keyed by selector (`agentIds`/`channelIds`) and field.
For routing checks, every baseline check id must remain with the same route
and expected agent. A checked policy may add checks or narrow `matchedBy`, but
removing a check, changing its route or agent, or widening its accepted match
kinds is weaker.
Explicit `--baseline` and `--policy` paths preserve filename whitespace. Quote
paths containing spaces so the comparison reads the intended file.

When the checked policy path comes from the plugin configuration and is
relative, `--agent <id>` selects the workspace used to resolve it. Absolute
policy paths do not depend on an agent workspace.

干净的比较（`--json`）：

```json
{
  "ok": true,
  "baselinePath": "official.policy.jsonc",
  "policyPath": "policy.jsonc",
  "rulesChecked": 3,
  "findings": []
}
```

干净的 `policy check --json` 输出包含运算符或监督者可记录的稳定哈希：

```json
{
  "ok": true,
  "attestation": {
    "policy": {
      "path": "policy.jsonc",
      "hash": "sha256:..."
    },
    "workspace": {
      "scope": "policy",
      "hash": "sha256:..."
    },
    "findingsHash": "sha256:...",
    "attestationHash": "sha256:..."
  },
  "checksRun": 5,
  "checksSkipped": 0,
  "findings": []
}
```

## <a id="configure-policy"></a> 配置策略

策略配置位于 `plugins.entries.policy.config`。

```jsonc
{
  "plugins": {
    "entries": {
      "policy": {
        "enabled": true,
        "config": {
          "enabled": true,
          "path": "policy.jsonc",
          "workspaceRepairs": false,
          "expectedHash": "sha256:...",
          "expectedAttestationHash": "sha256:...",
        },
      },
    },
  },
}
```

| 设置                   | 用途                                                         |
| ------------------------- | --------------------------------------------------------------- |
| `enabled`                 | 即使 `policy.jsonc` 尚不存在，也启用策略检查。         |
| `workspaceRepairs`        | 允许 `doctor --fix` 编辑受策略管理的工作区设置。 |
| `expectedHash`            | 已批准策略制品的可选哈希锁。            |
| `expectedAttestationHash` | 上次接受的干净策略检查结果的可选哈希锁。    |
| `path`                    | 策略制品在工作区中的相对路径。             |

将 `plugins.entries.policy.config.enabled` 设置为 `false`，即可在保留插件安装的同时，为某个工作区禁用策略检查。
