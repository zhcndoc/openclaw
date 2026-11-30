---
summary: "使用 tokenjuice reducers 压缩 exec 和 bash 工具结果。"
read_when:
  - You are installing, configuring, or auditing the tokenjuice plugin
title: "Tokenjuice plugin reference"
---

<!-- Generated file. Do not edit by hand.
Run `pnpm plugins:inventory:gen` to rebuild it. Hand-written text survives only
between the openclaw-plugin-reference:manual-start and
openclaw-plugin-reference:manual-end comment markers. -->

使用 tokenjuice reducers 压缩 exec 和 bash 工具结果。

## 分发

- Package: `@openclaw/tokenjuice`
- Install route: npm or ClawHub: `@openclaw/tokenjuice`

## 接口

- Contracts: `agentToolResultMiddleware`

<!-- openclaw-plugin-reference:manual-start -->

## Compaction scope

Tokenjuice compacts OpenClaw `exec` and `bash` results in embedded runs and
OpenClaw dynamic tools in the Codex app-server harness. Native codex-rs shell
results returned to the model stay unchanged.

<!-- openclaw-plugin-reference:manual-end -->

## 相关文档

- [Tokenjuice](/tools/tokenjuice)
