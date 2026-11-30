---
summary: "数据库优先状态、模式版本契约、受保护的更新、发布通道和成熟度记分卡"
title: "版本化状态，受保护的升级"
read_when:
  - "您需要知道 OpenClaw 升级是否会破坏您的磁盘状态"
  - "您正在稳定、扩展稳定、测试版和开发频道之间进行选择"
  - "您正在部署之前评估每个表面的准备情况"
---

Runtime state is database-first: one global SQLite store, one per agent, with a written contract that runtime code never reads or writes JSON sidecars as active state. The contract is machine-checked in CI ([database schemas](/reference/database-schemas)). Schemas carry a two-place version contract; a build refuses to open a database newer than itself. [`openclaw update`](/cli/update) refuses targets whose declared schema support is older than your on-disk databases; legacy target packages without schema metadata cannot be preflighted. [`openclaw doctor --fix`](/cli/doctor) is the single owner of file-to-SQLite migrations and records a receipt for each one. SQLite snapshots in [backups](/cli/backup) use SQLite's online-backup API and are integrity- and hash-checked during creation and publication. Whole-archive verification does not bind ordinary file payloads to content hashes; restore never happens in place. [Restart recovery](/gateway/restart-recovery) sends one ordinary resume input per running root session after graceful shutdown; crashes deliberately resume nothing, and a crash-loop breaker keeps the control plane reachable while suppressing channel autostart.

发布通过四个渠道（稳定、扩展稳定、测试版、开发）在日历版本上进行，具有不可变的 npm 发布（[ 开发渠道](/install/development-channels)、[ 发布流程](/reference/RELEASING)）。扩展稳定是保守的轨道：更新程序重新获取并验证确切选择的包，丢失或不一致的注册表数据是一个错误，永远不会回退到 `latest`。 [完整版本Validation](/reference/full-release-validation)工作流程密封了一个不可变的执行计划工件，涵盖跨OS安装和升级、包接受、实时通道通道和性能门。发布是在 OpenClaw Foundation 身份下进行序列化和出处验证（Sigstore 证明，npm 出处）。

每个表面的准备情况已发布。 [ 成熟度记分卡 ](/maturity/scorecard) 根据可重复的 QA 检查以及经过审核的质量分数对 [280 功能领域 ](/maturity/taxonomy) 的 50 个表面进行评分，每一行都具有长期支持状态。延长稳定的答案是支持表面多长时间；记分卡回答了它的证明程度。
