---
summary: "在安装技能或插件之前如何了解 ClawHub 安全审核结果。"
read_when:
  - "了解 ClawHub 安全审核结果"
  - "决定是否安装技能或插件"
  - "解释 ClawHub 审计状态、风险级别或调查结果"
title: "安全审核"
sidebarTitle: "安全审核"
---

# <a id="security-audits"></a> 安全审核

ClawHub 安全审核可帮助您确定技能或插件是否足够安全，可以安装。它们显示了版本的作用、它要求什么权限，以及在访问文件、帐户、凭据、代码或外部服务之前是否有任何内容值得额外关注。

审核是强有力的安全信号，但并不能保证发布没有风险。在授予敏感访问权限之前始终进行判断。

另请参见 [Security](/clawhub/security)、[ 可接受的用法](/clawhub/acceptable-usage) 和 [ 审核和帐户 Safety](/clawhub/moderation)。

## <a id="what-to-check-before-installing"></a> 安装前要检查什么

安装之前，请检查：

- 总体审核状态
- 风险等级
- any 列出的调查结果
- 所需的凭据、权限或环境变量
- owner、来源、版本、变更日志、下载、星级和其他信任信号

仅安装您理解和信任的内容。

## <a id="audit-status"></a> 审核状态

审核状态告诉您如何对审核结果做出反应：

| 状态      | 含义                                                                   |
| ----------- | ------------------------------------------------------------------------- |
| `Pass`      | 未发现低风险以上的明显问题。                                |
| `Review`    | 安装前请阅读调查结果。该发布可能仍然是合法的。 |
| `Warn`      | 请格外小心。 ClawHub 发现高影响力的关注或警告信号。 |
| `Malicious` | 不要安装。                                                           |
| `Pending`   | 审核尚未完成。                                             |
| `Error`     | 审核无法完成。                                         |

`Pass`让人放心，但它不能取代你自己的判断。这对于可以发布内容、编辑数据、运行命令、读取文件或访问生产系统的工具来说最为重要。

## <a id="risk-level"></a> 风险级别

风险级别描述了爆炸半径：如果您按预期使用释放器，则释放器的威力有多大。

| 风险等级 | 含义                                                                       |
| ---------- | ----------------------------------------------------------------------------- |
| `Low`      | 几乎没有发现敏感权限或用户影响。                          |
| `Medium`   | 该发布具有有意义的权限，例如帐户访问或数据更改。 |
| `High`     | 该发布具有高影响力、严重发现或恶意信号。 |

风险级别和审计状态回答不同的问题：

- 风险等级询问：“这里有多少力量？”
- 审核状态询问：“我应该如何处理这个结果？”

例如，发布技能可能显示 `Review` 和 `Medium` 风险。这并不意味着它是恶意的。这意味着该技能看起来与目的一致，但可以以有意义的帐户权限进行操作。

## <a id="findings"></a> 发现项

调查结果解释了为何显示审计结果。每项发现通常包括：

- 是什么意思
- 为什么被标记
- 相关技能或插件内容
- a推荐

结果可能标记为 `Info`、`Low`、`Medium`、`High` 或 `Critical`。严重性越高的结果对风险级别和审计状态的影响越大。

低可信度调查结果隐藏在公共审计汇总中，因此该页面始终专注于有用的证据。

## <a id="what-clawhub-checks"></a> ClawHub 检查什么

ClawHub 审核提交的发布工件，包括：

- 技能说明或插件元数据
- 声明的环境变量和权限
- 安装说明和包元数据
- 包含的文件和文件清单
- 兼容性和功能元数据

主要问题是连贯性：名称、摘要、元数据、请求的权限和实际内容是否符合用户的合理期望？

强大的行为并不一定是坏的。许多有用的工具需要凭据、本地命令、提供程序 API 或软件包安装。审计会检查该权力是否符合预期、是否已披露且是否相称。

工件页面链接到完整审核：

```text
/<owner>/skills/<slug>/security-audit
```

审核页面结合了：

1. SkillSpector
2. A.I.G
3. 风险分析

## A.I.G

技能审核包括腾讯朱雀实验室 A.I.G 扫描仪的结果。 A.I.G 检查代理指令中的漏洞模式，并为 ClawScan 的工件范围审查提供支持证据。它不发布ClawHub的最终裁决或独立阻止安装。

A.I.G 0.2.1 无法检查打包的 Python 字节码。在腾讯发布 [CVE-2026-84809](https://nvd.nist.gov/vuln/detail/CVE-2026-84809) 修复之前，ClawHub 会在 A.I.G 运行之前拒绝包含 `.pyc`、`.pyo` 或 `.pyd` 文件的技能。 ClawScan 还可以独立检测打包的 Python 字节码。

## Operator-only judge diagnostic

The manual **Nonproduction ClawScan judge diagnostic** workflow runs only from
`main`, on `blacksmith-16vcpu-ubuntu-2404`. Its `Production` environment supplies
existing CI key references, not registry access. It does not claim jobs, create
verdicts, publish artifacts, or call the production backend. Dispatch remains an
operator decision, not a recovery gate.

Choose `fixture=tiny` for a harmless control or `fixture=incident` for the exact
91 original files (317855 bytes) from `chinese-official-writing` version `2.0.43`.
`fixture=receipt-incident` selects only the two original files (10009 bytes) from
`onlinewebdirectory` version `1.0.1`, the selected-path receipt incident.
`fixture=small-timeout-paired` selects the one original `SKILL.md` (7877 bytes)
from `fitatu-diary` version `1.1.1`, the recovered small production-timeout input.
This scenario requires `source=reviewed`; it adds no URL, command, concurrency,
model, provider or transport inputs. All existing single-control choices retain
their original output shape and behavior.
The fixed public ZIP hash is checked **before decompression**, then every original
path, type, size and hash is verified. Only the known generated `_meta.json` and
`skill-card.md` entries are excluded. A changed archive fails closed; the public
ZIP is not the original VirusTotal ZIP. No package entrypoint is installed or run
by the harness.

`source=reviewed` uses `scripts/security/clawscan-source-commit.txt`;
`source=incident` selects only the installed incident revision
`e9d0e9e05506d9e9aa9725fe2f4da20e2870db9b`. Both use the existing source installer
and matched scanner installers. Runtime attestation checks source/binary identity,
Go 1.27.3, Python 3.12, Node 24.22.1, Codex 0.160.0, and the approved production
scanner settings before any provider invocation. Changed production scanner
settings require separate review, not silent substitution.

The process has a fresh `HOME`/`CODEX_HOME`, ENV-only keys, both progress opt-ins,
the unchanged ClawHub profile and read-only inner judge, a 900000-ms process cap
and at most 60000 ms for cleanup. Only `summary.json`, `events.jsonl` and
`attestation.json` are uploaded. They contain fixed enums, bounded numbers,
source/version pins and explicit environment differences—not raw output, prompts,
commands, errors or final artifacts. Raw artifacts and runtime state are ephemeral.
Missing or malformed final metadata leaves judge counts unknown, never zero.
Event loss/limits and unconfirmed group cleanup are explicit; progress cannot
establish a verdict, invocation count, provider cause or recovery.

### Fixed original-input scanner controls

`fixture=original-scanner-only, source=reviewed` selects exactly four controls in
order: `baseline175`, `candidate175`, `baseline290`, `candidate290`. Each runs
once, serially, without harness retries. Native judge execution is disabled:
the trusted installed SkillSpector CLI writes its own terminal JSON independently
of the final judge window. Scanner-only results are **not** full-profile acceptance.
Raw scanner stderr is drained without retention in this direct scanner mode;
the structured terminal file remains the evidence. This avoids imposing the
outer worker's stderr byte limit on output that production's Go adapter absorbs
internally. Other worker commands retain their stderr guard, and stdout,
process/cleanup budgets and terminal-file bounds remain unchanged.
Unknown process-group cleanup or setup failure stops later controls, retaining
their explicit `not_started_after_failure` statuses rather than overlapping them.

The baseline is production source `9662307780b2834791e2b0be8b166b44f4144ef4`.
The candidate must be a separately reviewed, exact source in
`scripts/security/clawscan-diagnostic-original.ts`; a null candidate fails closed
before source installation, input download or provider calls. This is a new
fixed selection, not an override of historical `reviewed`/`incident` semantics.
There is no arbitrary source SHA, URL, command, model or limit dispatch input.

The logical inputs are 175 original files / 2,530,728 bytes and 290 original
files / 14,953,416 bytes. Fixed metadata manifests hash compact JSON ordered by
path with property order `path,size,sha256`; historical fixtures retain their
different `path,sha256,size` canonicalization. The 175-file public ZIP is checked
against its own pinned hash, then **only** regenerated `_meta.json` is replaced
with the separately fetched, version-bound original 83-byte, hash-verified file.
The 290-file download is owner-qualified (`dong845`); only its extra generated
`_meta.json` is excluded. Every original path/type/size/hash is verified before
execution and again afterward; trees are read-only. No original compressed ZIP
identity is claimed, and no original program bytes are committed or uploaded.

Each side installs its own source-matched host runtime with the existing
`uv sync --locked --no-dev` path. Attestation records source/binary/adapter/tree/
lock/entrypoint hashes and actual runtime/SDK versions, including OpenAI 2.44.0
and LangChain OpenAI 1.3.3. No compatibility upgrade or Docker image is used
(`runtimeImage=N/A`). Python 3.12, Go 1.27.3, Node 24.22.1, Codex 0.160.0,
SkillSpector `95a52d8…`, Tencent `a5c5a72…`, Standard service and production
models/reasoning remain unchanged. The per-attempt 900s process + at most 60s
cleanup cap, upstream aggregate 600s and MCP artifact-count limit 128 remain.
Only this four-control mode has a 120-minute setup/job ceiling; other modes
retain the existing 80-minute ceiling.

For a **later, separate operator decision**, `fixture=original-candidate-full,
source=reviewed` selects at most one candidate ClawHub-profile process per input,
using the real ephemeral consumer validator and native read-only judge. It never
automatically follows scanner-only execution. Neither mode claims jobs, publishes
results or calls a backend API.

Collect only the workflow's `summary.json`, `events.jsonl`, `attestation.json`.
The original-mode summary identifies each attempt, monotonic timing, exit/cleanup,
input identity and terminal report hash/presence. Terminal projection includes
strict root execution success, completeness, bounded analyzer states/counts,
allowlisted reason-code counts and findings counts. Invalid/absent fields remain
unknown/failure, not zero/success; partial MCP `artifact_count_limit` results stay
partial. Limit attribution retains numeric bounds and hashed path, phase and
analyzer labels for at most 128 selected exception records, with at most 16
associated analyzer hashes per record. Total selected-reason counts remain
separate; truncation is explicit. Auxiliary-analyzer presence and finding-ID
cardinalities help investigate unknown enums and discrepant counts without
retaining source text or rewriting findings. These details do not change the
process or inspection completion checks.
Full-profile output additionally retains actual consumer acceptance,
fixed scanner/judge states and security verdict. Raw 0600 reports remain only in
restricted ephemeral runtime storage and are removed, never uploaded. Every
synthetic/nonpublishing control contributes **zero** production recovery samples.
Complete evidence does not mean benign: a complete finding-bearing report may
retain exit 1 and `processStatus=failed`; its actual exit, findings and verdict
are not rewritten as clean or as a zero operational-failure count.

### Fixed same-runner paired scenario

The paired scenario uses one runner job, with the same fresh probe-owned
`HOME`/`CODEX_HOME` and ENV-only credential route across every leg. Production
has persisted login state; this diagnostic deliberately does not create secret
files or reproduce that login/cache. Each process has a distinct input, working
directory, temporary directory and output. The unchanged Go runner creates its
own fresh judge workspace and random inspection challenge there.

The fixed order is `initial-singleton` (one full ClawScan process to terminal),
then `initial-four` (four separate full processes launched together to terminal).
All scan process groups must report absent before another leg starts. Unknown
cleanup stops the experiment, preserving results and marking later legs
`unevaluated`. A failed input preparation also stops without starting that leg.

If the initial singleton completes, passes the real consumer, and has zero
native operational failures, while any concurrent process fails/times out,
fails consumer validation, or exposes a native failure (even a recovered receipt
retry), run `confirmation-four` then `confirmation-singleton`. There are at most
10 scans, with no additional retries beyond the existing receipt behavior.
Each process still has a 900000-ms cap and 60000-ms cleanup allowance; only the
manual workflow job ceiling increases to 80 minutes for four legs and setup.

The paired `summary.json` has `schemaVersion=clawscan-paired-diagnostic-v1`, the
existing nonproduction/recovery/publication flags, fixed budgets, `maximumScans`,
`scansStarted`, `confirmationTriggered`, `fixture`, `identity`, `source`, and
`status` (`running`, `completed`, `cleanup_unconfirmed`, `orchestration_failed`).
Its four ordered `legs` contain `id`, `concurrency`, `status` (`unevaluated`,
`evaluated`, `not_required`) and `processes`. Each process contains a one-based
`processIndex`, runner-relative `startedAfterMs`/`finishedAfterMs`, and `result`:
the existing per-process safe diagnostic summary, plus `securityVerdict`
(`benign`, `suspicious`, `malicious`, or null) and `stages`. Stages independently
project `judge` and fixed `scanners` keys `clawscan-static`, `aig`, `skillspector`,
`endor` as `completed`, `failed`, `skipped`, or `unknown`. Missing/unrecognized
statuses remain unknown, including absent Endor. Stage projection does not imply
consumer acceptance or native invocation counts. Consumer rejection and every
raw process/native failure remain visible; no failures are subtracted after a
retry. Native counts come only from actual artifact provenance, never progress.
Malicious is a valid operational disposition, not a clean security verdict.

Each paired `events.jsonl` line is exactly the fixed envelope
`{schemaVersion:"clawscan-paired-event-v1",leg,processIndex,progress}`; `progress`
is the unchanged allowlisted `clawscan-progress-v1` projection. Indices are 1–4
(only 1 in singleton legs). Limits/drop counts remain per process; raw commands,
paths, headers, model text, errors and credentials are never added. Full raw
artifacts stay unmodified in the private ephemeral runtime for actual consumer
validation, never in uploaded output. The upload allowlist is unchanged.

`completed` describes orchestration, not operational health or recovery. If both
initial legs finish healthily, there is no reproduction, not proof of a fix.
A singleton stall shows concurrency four is not necessary. A repeated paired
difference is only an association with shared resources/order/account pressure,
not proof of a HOME, CPU, provider, transport or production concurrency cause.
Native turn-completed/error frames do not establish CLI exit, pipe EOF/drain or
wait ownership. These controls count zero recovery samples and change none of
the accepted timeout/judge, raw/conditional denominator, confidence, artifact,
lane, 24-hour, latency, queue or security requirements.

All output is `NONPRODUCTION_DIAGNOSTIC`, excluded from SLOs. A successful workflow
or control is not proof that the incident is fixed. Any relevant production
rollout still needs a new unchanged-version observation epoch and all existing
timeout, judge, unresolved, sample/confidence, latency, queue, artifact and security
gates.

The shared worker artifact validator accepts unversioned v1 inspection receipts
and explicit numeric v2 receipts. V2 retains the required file and the complete
additional inspected-file array, and binds the returned path, hash and challenge
to the final native attempt's provenance. Unsupported versions, mixed fields and
inconsistent or missing native provenance fail closed. Prepublication uses this
same validator, strips both progress opt-ins, and keeps inspection diagnostics out
of the stored public policy output.

## <a id="risk-analysis"></a> 风险分析

Risk analysis is powered internally by ClawScan, ClawHub's own security audit
system. It reviews each release as an agent-facing artifact: instructions,
metadata, declared permissions, files, capability signals, SkillSpector
findings, A.I.G findings for skills, and publisher-provided context.

风险分析使用 [OWASP 代理技能排名前 10](https://owasp.org/www-project-agentic-skills-top-10/) 作为风险的镜头，例如提示注入、工具误用、凭证暴露、不安全执行、内存或上下文中毒以及过度代理等。

ClawScan 不会将看起来可怕的功能视为自动恶意。它询问该功能是否已公开、是否与目的一致以及是否受到版本声明的用例的支持。
