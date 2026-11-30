---
summary: "使用 Bun 和配套运行时目录构建独立的 OpenClaw 可执行文件"
read_when:
  - "您想要将 OpenClaw 构建或打包为独立的可执行文件"
  - "您需要独立输出或macOS签订合同"
  - "您正在比较 JIT、字节码和实验性 AOT 版本"
title: "独立构建"
---

独立构建器将 OpenClaw 和 Bun 打包到一个可执行文件中，并带有一个用于本机库、插件和其他资源的配套 `runtime/` 目录。这也称为 **fat 二进制** 构建。它无需单独安装 Node 或 Bun 即可运行，但可执行文件及其 sidecar 必须保持在一起。

使用此路径从源签出中准备应用程序或部署工件。对于正常的 CLI 安装，请从 [Install](/install) 开始。

For a manually enabled, unsigned macOS 27-only CI artifact, see
[Experimental AOT Actions builds](/install/standalone-aot-actions). This experiment
does not replace the Mac app release or qualify macOS 15 support.

## <a id="build-the-default-jit-executable"></a> 构建默认的JIT可执行文件

使用存储库的固定包管理器和 `scripts/lib/openclaw-bun.json` 中的生产 Bun 引脚。在编译独立可执行文件之前安装依赖项并完成运行时构建：

```bash
pnpm install
pnpm build
scripts/stage-openclaw-bun.sh ./standalone-compiler darwin arm64
./standalone-compiler/bin/bun scripts/build-bun-standalone.mjs ./standalone-jit
./standalone-jit/openclaw --version
./standalone-jit/openclaw --help
```

此示例针对 Apple 硅。该构建器支持macOS和Linux主机；不支持 Windows 独立构建。基于运行结果的平台和架构进行构建；选择匹配的固定 Bun 工件。登台助手验证下载的校验和和 Bun 身份。为每个构建使用新的输出目录，以便较早的运行时快照不会泄漏到结果中。

清单读取 OpenClaw 版本并从 `dist/build-info.json` 提交。源更改后重新运行 `pnpm build`；单独更改签出不会更新现有运行时构建的标识。

Bundling runs from the temporary staging root so generated chunk names and module
paths do not depend on the checkout or output directory. Reproducibility checks
must still pin the source, dependency tree, compiler, target, and build timestamp,
and compare unsigned outputs before signing.

JIT, bytecode, and AOT compilation pass the module inventory through a build
driver, so large plugin selections do not hit the operating system's
command-line argument limit.

Native package exports are captured after bundling in a fresh process using the
same compiler. This keeps export discovery independent of the bundler's resolver
cache. Unexpected resolution failures stop the build before an incomplete
export map or executable can be published.

在 macOS 上，构建器使用 `scripts/build-mac-sqlite.sh` 和 `scripts/lib/sqlite-macos.json` 中的引脚来包含目标架构的 `runtime/lib/libsqlite3.dylib`。它遵循 `OPENCLAW_MACOS_DEPLOYMENT_TARGET`（默认 `15.0`）。独立构建在主机发现之前更喜欢这个库；显式的 `OPENCLAW_SQLITE_LIBRARY` 仍然是覆盖。运行该工件不需要 Homebrew。请参阅 [SQLite 库选择](/install/bun-compatibility#sqlite-library-selection)。

该构建准确地生成了这些可交付成果：

```text
standalone-jit/
├── openclaw
├── runtime/
└── manifest.json
```

移动或分发完整目录。 `runtime/` 相对于可执行文件进行解析；仅移动 `openclaw` 会留下所需的资源。

Embedded routing and file metadata are decoded on demand. Unused module aliases
stay in immutable embedded text instead of being expanded into lookup objects
in every worker. Each worker caches the rows it uses, preserving its own
module-resolution context.

## <a id="choose-a-compilation-mode"></a> 选择编译模式

| 模式     | 建造者选项  | 行为                                                                            |
| ---------------- | --------------- | ----------------------------------------------------------------------------------------------- |
| JIT      | 无            | 默认。嵌入 JavaScript 并让 Bun 在运行时编译它。                      |
| 字节码 | `--bytecode`    | 嵌入 Bun 字节码以减少启动时的 JavaScript 解析。它仍然使用JIT。 |
| AOT              | `--compile-aot` | **Experimental.** Compiles the emitted JavaScript with an AOT-capable Bun and disables the JIT. |
| Typed source AOT | `--aot-source`  | **Experimental.** Compiles original TypeScript with the same AOT compiler.                      |

```bash
./standalone-compiler/bin/bun scripts/build-bun-standalone.mjs ./standalone-bytecode --bytecode
```

生产固定的 Bun 支持 JIT 和字节码。它不提供实验性 AOT 编译器。选择 `--compile-aot` 以及缺乏该功能的 Bun 会停止并进行诊断；它不会默默地回退到 JIT 或字节码。 AOT 工件需要自己的运行时和签名资格。

AOT artifacts select the `embedded-aot` [runtime execution profile](/concepts/runtime-profiles).
Host Code Mode using the Node executor, QA expressions, and plugins fetched after
the build run interpreted. Each feature emits one performance notice per process;
use a JIT build for full speed. Fetched CJS/TypeScript plugins load from disk
through the normal loader against the compiled SDK in both emitted-JavaScript
and original-TypeScript AOT builds. The loader transfers compiled SDK exports to
interpreted plugins; virtual SDK paths do not contain readable source files.
AOT builds enable `compile.allowCodeFromDisk` so installed plugins, their disk workers, and dynamic sibling imports can run interpreted.
Missing runtime modules and
builds with `--disallow-code-generation-from-strings=strict` still report actionable
guidance. Guest runtimes keep their own qualification requirements; OpenClaw
does not silently switch executors.

The sidecar retains the canonical worker deployment archive for transfer to paired
nodes. It does not retain loose host worker modules. A standalone node uses the
same executable's generic Bun runner to prewarm and execute a transferred worker
bundle, preserving its normal bundle and protocol checks. In a run-only AOT build,
that portable worker graph runs interpreted; embedded host worker threads still
execute their compiled entries. Worker repository synchronization and project-setup
Git commands are generated from configuration data without requiring retained
function bodies. Qualify this child path on the exact signed artifact without
adding JIT entitlements or substituting a host runtime.

Portable workers delegate exec process ownership to their admitted host's native
anchor. The same executable runs that declared entry outside generic Bun mode;
macOS keeps process-group cleanup and Linux keeps native subreaper cleanup.
macOS delegates only to bundles advertising the platform-aware native-owner
capability; older bundles retain their existing startup envelope. Linux also
accepts the earlier Linux-native-owner capability.

### Original TypeScript and compiler options

`--compile-aot` compiles the completed JavaScript runtime build. `--aot-source` resolves
CLI, plugin, and worker roots through the repository's build entry configuration
and compiles their original TypeScript. Both modes preserve named entry contracts;
shared chunks remain reachable imports. The completed `pnpm build` is required
for generated files, runtime resources, and source-to-emitted module URL metadata.
Rerun it when the builder reports missing or stale metadata.
After source discovery, source AOT relinks the emitted graph from its declared
entries so exports used only by removed imports do not fail module URL validation.
This packaging pass preserves the original TypeScript inputs for native compilation.
Emitted-JavaScript builds keep the first bundle and its resource ownership; they
may retain unused outputs from eliminated dynamic imports.
Source AOT also requires the repository-supported Node executable on `PATH` for
syntax analysis of TypeScript forms that the packaging parser cannot read.
This analysis preserves source offsets; native compilation receives the original
TypeScript.

Prepare the local package-boundary declarations before a source AOT build:

```bash
node --import ./scripts/tsx.mjs scripts/prepare-extension-package-boundary-artifacts.mts
./aot-compiler/bin/bun scripts/build-bun-standalone.mjs ./standalone-typed --aot-source
```

The `sourceBuild` manifest field records source hashes, compiler roots, and their
build contexts. Type-only inputs stay available during compilation; the staged
TypeScript tree is removed from the completed sidecar. The experimental compiler
uses guarded native specializations and preserves JavaScript behavior when values
do not match their declared types. Type errors still stop compilation.

AOT-only options apply to either input mode:

- `--trim` removes unused compiler/runtime features. Trimmed AOT builds retain
  the interpreter and the password, TOML, YAML, JSON5, and JSONC APIs for fetched
  plugins and same-executable children. The builder supplies these
  `compile.trim.allow` entries because code loaded after compilation cannot
  retain the features it needs. No API is called eagerly to keep it alive.
  `--trim-locales <locale,...>` requires `--trim` or `--trim-allow` and retains
  the selected locales.
- `--trim-allow run[,jit]` enables trimming while retaining Bun's subprocess runner
  and, optionally, its JIT. Both AOT modes pass these retention options through
  the compiler's build API. The JIT support companion does not inherit AOT options.
- `--no-compile-function-source` omits function source text. Source serialization
  consumers need their own qualification with this option.
- `--disallow-code-generation-from-strings` denies ordinary string evaluation;
  `=strict` also denies VM string execution. The strict option breaks host NodeVM
  execution. These settings do not prohibit every guest interpreter.
- `--explain[=<report>]` writes compiler diagnostics. It can be repeated.
- Compiler analysis uses Bun's defaults. `--aot-disable <name,...>` is an explicit
  diagnostic opt-out and can be repeated. Bun defines and validates the names;
  a name supported by one compiler revision may not exist in another. Use an
  opt-out only for a measured build limitation, then qualify the resulting
  artifact and record the option in build comparisons.
- `--aot-log-type-mismatches` inventories mismatches and changes generated code;
  rebuild without it for performance measurements.

A hardened compiler can additionally omit ShadowRealm. Keep WebAssembly and FFI
when qualifying the compatible hardened variant; disabling either is a different
capability profile. These experimental settings require separate per-platform
runtime and signing proof and do not change the production Bun pin.

### WebAssembly in AOT builds

AOT builds import the retained host WebAssembly assets at compile time, including
Photon, PDFium, Opus, the tree-sitter engine and Bash grammar, QuickJS and its
encoding extension, Matrix crypto, and the fs-safe archive parser. Byte-identical
assets share one compiler input. The existing lazy library loaders still read and
instantiate their own bytes; the registry adds no runtime loader or global patch.
Standard JIT and bytecode builds keep their existing packaging.

The inventory comes from the same resource plan as the sidecar, so omitted plugins
contribute no assets. `embedded.webAssembly` records each source, its byte size,
and SHA-256. Content-addressed imports also include these bytes in the shared
module graph fingerprint. The inline Opus payload is decoded during the build without evaluating
package code; an unsupported decoder shape stops the build. Compiled WASM adds
machine code to the AOT executable. Plugins installed after shipment are outside
this compile-time inventory.

For focused measurements with an AOT-capable compiler, run:

```bash
node scripts/bench-standalone-wasm.mjs "$AOT_BUN" ./wasm-probe
```

Choose a fresh output directory. The script compiles only small dependency
workloads, checks matching results in JIT and AOT, and reports interleaved CPU and
wall-time samples, including QuickJS module transfer to a real worker.

## Matched JIT support build

Use `--support-output` with AOT to produce a JIT companion from the **same discovery
graph, compiler, source commit, plugin selection, and resource snapshot**:

```bash
./aot-compiler/bin/bun scripts/build-bun-standalone.mjs ./standalone-aot --compile-aot --support-output ./standalone-support --plugins "$EMBEDDED_PLUGIN_IDS"
```

Both output directories must be fresh, separate, and outside each other. The
builder compiles both executables before publishing either output. The support
artifact has `mode: "jit"` and `build.flavor: "support"`; the AOT artifact has
`mode: "aot"` and `build.flavor: "standard"`. Compare `build.id`,
`openclaw.commit`, `build.pluginSetSha256`, and `build.moduleGraphSha256` before
reproducing an issue. Matching a version string alone is insufficient.

`--support-output` accepts emitted-JavaScript AOT (`--compile-aot`). It rejects
`--aot-source` before staging files. For a source AOT comparison, build a separate
default JIT artifact from the same commit.

The build identity is derived from compiled modules, retained resources, compiler,
target, and compilation options. Source AOT also includes recorded original and
transformed source inputs and checkout-relative build contexts. Independent builds
of identical prepared inputs share that identity; changing compiled code or native
resources invalidates it.
For reproducible preparation, set the same `OPENCLAW_BUILD_TIMESTAMP` when running
`pnpm build` in each checkout. Local cache freshness stamps are omitted from the
standalone runtime. Retained plugin-loader bytes and free CommonJS `__dirname` /
`__filename` references use relocated runtime paths instead of staging directory
names. Native package routing metadata is serialized independently of module
discovery order.
Compare executable hashes before timestamped signing;
a matching build identity alone does not prove byte-identical executables.

For breakpoints, the companion also retains the selected input runtime, its
source maps, and a copy of the matching ordinary Bun executable under `debug/`.
These are recorded separately in `debug.runtime` and `debug.executable`; compiled
virtual files are not available in Bun CLI mode. Use an isolated copy of the
reproduction state and launch the entry recorded in `build.debugEntry`:

```bash
./standalone-support/debug/bin/bun --inspect-brk ./standalone-support/debug/entry.mjs
```

The debug entry starts the selected source runtime with its build facts and
defaults to its bundled SQLite library, while preserving `OPENCLAW_SQLITE_LIBRARY`
overrides. Its bootstrap preload survives normal startup respawns. If a respawn
starts a new inspector listener, attach to the child's reported URL. Keep
`debug/` together with the companion; it is intentionally excluded from support
exports. The AOT artifact does not gain debugger permissions. The compiled JIT
companion and the source debugger use the same commit and selected plugins, but
source execution does not include the standalone compiler's adaptations. A JIT
reproduction can isolate a runtime-specific problem; it does not establish that
AOT behaves identically.

### Build each target on its matching host

The standalone builder uses the **compiler process's** OS and architecture and
rejects `--target`. Bun AOT cannot cross-compile. Run a matching compiler and
install the matching native dependencies separately for each row:

| Compiler host      | Native closure to qualify                                                   |
| ------------------ | --------------------------------------------------------------------------- |
| macOS arm64        | arm64 addons, SQLite library, hardened signing                              |
| macOS x64          | x64 addons and SQLite library; optional backends may lack x64 distributions |
| Linux x64, glibc   | x64 glibc addons and the oldest supported runtime libraries                 |
| Linux arm64, glibc | arm64 glibc addons and the oldest supported runtime libraries               |
| Linux x64, musl    | x64 musl addons; verify each optional backend is distributed for musl       |
| Linux arm64, musl  | arm64 musl addons; verify each optional backend is distributed for musl     |

These are separate build/qualification combinations, not a claim that every
backend supports every row. Windows, FreeBSD, and other architectures remain
unsupported by this builder. A compiler running as x64 under translation produces
x64 facts; it does not qualify arm64 native resources. Combining ordinary Bun
runtimes with `lipo` does not establish that combined AOT application images work.
Desktop packaging owns architecture selection and app signing.

## Select embedded plugins

By default, the builder embeds every plugin in the completed runtime build.
Use one `--plugins` option with a comma-separated list of plugin manifest IDs to
embed a selected set:

```bash
./standalone-compiler/bin/bun scripts/build-bun-standalone.mjs ./standalone-selected --plugins "$EMBEDDED_PLUGIN_IDS"
```

Set `EMBEDDED_PLUGIN_IDS` to the comma-separated IDs for the complete embedded
set, including required core plugins. The list is
independent of `--bytecode` or `--compile-aot`. Duplicate IDs are collapsed;
unknown IDs and empty list elements fail before the runtime snapshot is copied.
IDs come from `openclaw.plugin.json`, which can differ from the source directory
name. The selected plugins must already be present in `dist/extensions`; run
`pnpm build` first.

Selected plugins follow the normal discovery entry contract. A plugin without
`package.json` or an `openclaw.extensions` declaration uses its default index
entry. Invalid or empty declarations still fail, and runtime and setup entries
must be present in the compiled image.

An omitted plugin must have an npm or ClawHub installation route in the existing
official external catalogs. Unpublished core plugins must remain embedded; the
error names the plugin to add. The repository's source-only dev/QA plugin class
is exempt. If a selected plugin declares `requiresPlugins`, include each required
plugin too; the builder reports a missing dependency instead of expanding the
selection silently. Desktop packaging owns its curated list and passes it through
this same option.

Omitted plugins contribute no entrypoints, plugin assets, or sidecar metadata.
Their exclusively owned chunks and dependencies are removed; dependencies needed
by retained code stay. Discovery sees only the selected set as bundled.
Chunk selection resolves relative references against the declared package files,
so unrelated files on the build host do not change the selected graph.
Official channel and provider catalogs keep offering omitted plugins for installation,
and configuration references receive the normal `openclaw plugins install`
guidance. On-demand installs use the normal plugin installer and configured state
directory; they do not modify the executable or its sidecar. Cached help for the
full build is discarded so help reflects the selected artifact. The package-manager
runtime in `runtime/npm/` is retained regardless of the plugin selection.

## <a id="read-the-manifest"></a> 读取清单

`manifest.json` 描述了打包和验证的输出。其版本1合约是：

| 字段           | 内容                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `schemaVersion` | 清单架构版本，`1`。                                                                                     |
| `build`         | Shared build `id`, `flavor` (`standard` or `support`), `pluginSetSha256`, `moduleGraphSha256`, and the support artifact's relative `debugEntry`. |
| `debug`         | Support only: debugger entry and bootstrap digests, ordinary Bun executable digest, and selected source-runtime inventory.                       |
| `nativeModules` | Target-selected native package names, versions, relative artifact paths, backend scope, and explicit `unverified` qualification.                 |
| `mode`          | `jit`, `bytecode`, or `aot`.                                                                                                                     |
| `target`        | `platform` 和 `arch` 用于编译的可执行文件。                                                                |
| `bun`           | 编译器 `version`、`revision`、`commit` 和 `executableSha256`。                                                 |
| `openclaw`      | OpenClaw `version` 和来源 `commit`。                                                                           |
| `executable`    | 相对 `path`、`sizeBytes` 和 `sha256`。                                                                       |
| `runtime`       | 相对 `path`、`sizeBytes`、`sha256`、`fileCount`、`symlinkCount`、资源 `categories` 和 `sidecarPlugins`。 |
| `embedded`      | 计数 `workers`、`plugins`、`modules` 和 `inlineWorkers`。                                                  |
| `plugins`       | Sorted plugin ID arrays: `embedded` and `omitted`, plus the compiled entry `contract`. These additive fields retain schema version `1`.          |
| `pruning`       | 资源 `policy`、`removedFiles`、`removedBytes` 和 `removedSymlinks`。                                         |
| `macos`         | 仅限 macOS：`hardenedRuntime` 和所选模式的 `entitlements` 地图。                                         |

`nativeModules` records the selected native-resource inventory, including SQLite;
packaging does not load or execute optional addons to certify them. A listed
package is not proof that every backend works, and an omitted package is not a
claim of incompatibility. Qualify real operations on the exact signed artifact:
SQLite extensions, fs-safe rooted I/O, proc-safe identity/child operations, PTY
open/close, LanceDB vector/filter queries, ONNX with its selected execution
provider, and callback-heavy FFI integrations. Record target OS/architecture/libc,
package versions, signature identity, selected backend, and executable-memory
policy with that qualification. Repeat after changing any of those inputs.

Keep compiler provenance when signing or packaging the executable. Signing
changes its bytes: refresh `executable.sizeBytes` and `executable.sha256` after
signing. If packaging changes the sidecar, refresh its recorded inventory too.
If signing or packaging the support debugger, also refresh `debug.executable`
and `debug.runtime` after changing those bytes.

`runtime.categories` 记录每个资源类别的 `{ "files": number, "bytes": number }`。其总数等于 `runtime.fileCount` 和 `runtime.sizeBytes`。 `runtime.sidecarPlugins` 为空，因为捆绑的插件代码嵌入在可执行文件中。作为插件资产的浏览器脚本被计为资源。

`plugins.contract` maps package SDK runtime exports and selected plugin
runtime/setup entries to their source-relative names and compiled image entries.
The builder validates this map before compilation; a missing declared entry fails
the build. The map describes image membership and does not load plugin code or
grant plugin admission. Its inventory includes private bundled facades; plugins
must still use documented SDK subpaths.

`runtime.sqlite` 记录所选的 SQLite 版本、编译选项和扩展加载支持。对于 macOS，它还记录捆绑库的相对 `path`、`sha256`、公共域许可证和固定源存档出处。在构建器验证其版本和所需功能后，Linux 使用 Bun 的内置 SQLite。

sidecar 摘要涵盖常规文件和符号链接，按其相对关系排序POSIX路径在UTF-16词汇顺序。每个文件都有贡献`path\0file\0content-sha256\n`；每个链接都有贡献`path\0symlink\0link-target\n`。散列这些UTF-8记录与SHA-256。目录条目和符号链接目标不再计入`runtime.sizeBytes`。清单生成拒绝绝对符号链接、悬空符号链接以及解析目标位于外部的链接`runtime/`，因此当工件移动时链接仍然有效。

### <a id="macos-signing"></a> macOS 签约

使用强化的运行时和 `macos.entitlements` 中声明的确切权利对可执行文件进行签名。从此映射派生权利 plist，而不是复制单独的 `runtime/bin/bun` 可执行文件的权利。该集合是特定于模式的；字节码不是禁用 JIT 权限的理由。

根据包的所有权和签名政策对本机 sidecar 库和插件进行签名。使用应用程序的签名身份对 `runtime/lib/libsqlite3.dylib` 进行签名，并在签名后更新其 `runtime.sqlite.sha256` 和 sidecar 库存。运行时可以从已安装的插件加载本机代码，包括具有不同签名标识的插件。通过下面的功能活动验证签名的输出；成功的 `--version` 探针不会执行本机插件加载。请参阅 [macOS 签名](/platforms/mac/signing)。

## <a id="update-the-complete-artifact"></a> 更新完整神器

### Desktop app artifacts

The Tauri companion in `apps/linux` can embed a prebuilt AOT standalone artifact
on glibc Linux x64/arm64 or Apple silicon macOS. Its build input defaults to
`OPENCLAW_DESKTOP_RUNTIME=jit`; select AOT explicitly:

```sh
cd apps/linux/src-tauri
OPENCLAW_DESKTOP_RUNTIME=aot \
OPENCLAW_DESKTOP_AOT_ARTIFACT=/absolute/path/to/standalone-aot \
  pnpm dlx @tauri-apps/cli@2.11.4 build --bundles app \
  --config '{"bundle":{"createUpdaterArtifacts":false}}'
```

This command packages a macOS Tauri app. Linux builds use `--bundles deb,appimage`
with the [AppImage preparation steps](https://github.com/openclaw/openclaw/blob/main/apps/linux/README.md#packaging).
The normal app workflow never builds the AOT compiler. Produce and qualify the
standalone artifact separately, then supply the directory containing its
`manifest.json`, executable, and `runtime/` sidecar. Its OpenClaw version and
target must match the app build. Keep the recorded source and compiler identity;
a matching version number alone does not establish qualification.

The desktop manifest embeds the standalone facts alongside `runtime.flavor` and
an inventory of the staged files. Seeding verifies those bytes; launch selection,
CLI installation, and Gateway activation follow that manifest. Changing the
input back to `jit` packages the pinned Bun and matching OpenClaw package. After
updating an existing app, use **Use bundled runtime…** to activate its runtime.
The service and CLI retain their current selection until that action succeeds.

AOT remains experimental. Qualify native addons, fetched plugins, and child
processes against the exact signed executable and sidecar. Linux payloads must
meet the app's glibc 2.35 and GLIBCXX_3.4.30 floor; packaging cannot lower a
payload's ABI requirement. macOS Tauri builds require macOS 26.2 or later, with
hardened runtime and no `allow-jit` or unsigned executable-memory entitlement
for AOT. macOS Intel uses JIT.

The native macOS app is not switched by this Tauri input. A future native adapter
can consume the same standalone executable, sidecar, target, source/compiler
identity, and hashes: select AOT for `darwin-arm64`, keep JIT for `darwin-x64`,
and let its existing runtime owner handle seeding, launch, and updates. That
adoption is a separate reviewed app change; all current app defaults remain JIT.

### Managed Gateway service

Install a complete standalone artifact as the managed Gateway runtime with:

```sh
./standalone-aot/openclaw gateway install --runtime standalone --runtime-path /absolute/path/to/standalone-aot/openclaw
```

The service launches `<executable> gateway ...` directly. It does not add a loose
JavaScript entrypoint or Bun flags. Installation probes the executable's embedded
runtime-check entry, including SQLite capabilities, and records the exact runtime
path. Renaming the executable is supported when its adjacent `manifest.json`
names it correctly. Keep that manifest and the complete `runtime/` directory
together; older artifacts without the embedded runtime-check entry must be rebuilt.

Reinstallation and Doctor retain an explicit standalone selection. To switch
artifacts, install the newly verified complete directory with the same two flags
and `--force`; retain the previous directory until the Gateway and CLI no longer
reference it. Desktop applications own this handoff for their bundled artifacts.

### Artifact replacement

独立可执行文件不是包管理器或 git 安装。 `openclaw update` 拒绝修改它并显示下一步：更新所属桌面应用程序，或重建并替换独立输出。生成的 `runtime/openclaw-install-owner.json` 标记使用现有的安装所有者合同。 Gateway/UI 更新请求遵循相同的边界，自动软件包更新被禁用，并且 `openclaw update status` 仍然可以报告主机管理的安装。

桌面打包负责播种工件、对其进行签名以及将可执行文件和 sidecar 一起替换。对于手动管理的部署，构建并验证新的输出目录，通过当前的主管停止网关，替换完整的工件，然后重新启动并验证准备情况。切勿将新的可执行文件复制到旧的 sidecar 上，或使用 npm、pnpm 或 git 就地更新 sidecar。将用户配置和状态保留在构建输出之外。备份升级前的状态；请参阅 [Updating](/install/updating)。

## <a id="runtime-contents-and-limits"></a> 运行时内容和限制

Worker and child-process targets come from the shared runtime-process manifest.
The same declarations resolve source workers, installed Node/Bun workers, and
selected plugin workers. The standalone builder requires every declared output
before bundling and verifies that each declared worker or child entry maps to an
emitted module before compiling the executable; a filename ending in `.worker.js` does not
declare an entry. Doctor database inspection, database discovery and backup,
update helpers, workspace leases, certificate warmup, directory watching, hashing,
the shutdown watchdog, update gates, retired-worktree cleanup, and file-transfer
directory listing and archive helpers use explicit module entries. Fixed eval
workers are no longer extracted from strings during standalone packaging.

Update canaries distinguish worker targets from CLI entry paths so the compiled
executable dispatches each worker to its declared entry. Retained update runtimes
keep those entries available until recovery and cleanup have completed. The
managed update handoff script is also a declared file entry: the manifest owns
its staging filename and source binding, while the update owner retains writing
and cleanup.

The sealed single-file update-recovery helper uses its existing in-process hashing
fallback so its recorded recovery artifact remains self-contained. Normal
installations use the declared hashing workers.

Browser MCP, widget keyboard shortcuts, and remote repository bootstrap scripts are
generated from typed sources into bundled script assets. Regenerate them with `pnpm runtime:scripts:gen`;
`pnpm runtime:scripts:check` verifies freshness before building. The runtime does
not need to serialize function bodies or retain loose JavaScript for these scripts.

Local repository snapshots, workspace manifest publication, Git history, and
publication restore use declared module entries. Resident workspace manifest
computation calls a generated static module with its own imports. Shell snapshots
capture their filtered environment through a declared entry as well.

Probes of an external runtime's version and SQLite support execute declared program
files with that selected runtime. Each temporary program has a private directory
that is removed after the process finishes. The current process checks its loaded SQLite
binding once during boot admission, using a fixed in-memory database that closes
before the shared result resolves. This bootstrap check stays self-contained in
relocated CLI and portable worker builds and in sealed recovery helpers.

Metadata inventory uses the image's declared entry when it executes the image
itself. The npm launcher discovery preload is a generated data-URL asset so delayed
manager descendants can still load it after discovery finishes.

构建器嵌入应用程序模块、捆绑的插件入口点、工作程序以及运行时所需的生成元数据。它保留了惰性模块边界。 sidecar 包含从磁盘读取的资源：

- 公共文档 Markdown/MDX 及其导航元数据，以及工作区模板，包括 JSON 团队预设和工作区说明。
- 捆绑和托管技能，包括其支持文件。
- Plugin 清单、包元数据和资产，例如浏览器脚本、样式、WebAssembly、SQL 模板、浏览器扩展和插件声明的静态文件。
- Control UI 静态文件。
- Session-card fonts, HTML export templates, and bundled hook metadata.
- Native 插件、共享库、依赖资源及其包和许可证元数据。
- The host-owned plugin loading and transform package.
- 运行时身份和启动元数据、安装所有者元数据和许可证通知。

该构建器删除了嵌入式应用程序和捆绑插件 JavaScript、源映射、声明、开发工具和包管理器链接。需要磁盘资源的依赖项使用版本化的 `runtime/native/` 目录中的常规文件；打包的 sidecar 没有符号链接或 pnpm 存储。不可变的可执行元数据提供捆绑的插件源代码检查和 Doctor 合约哈希。安装的插件保留其正常的文件系统准入和加载规则，并存在于配置的状态目录中。

Standalone builds retain Jiti and its lazy Babel transformer in one host-owned package under
`runtime/node_modules/@openclaw/plugin-loader/`. The package loads only when a
plugin needs source transformation.
Native plugin loading leaves Jiti and Babel uninitialized. The `pluginLoader`
resource category includes the bundle, package metadata, and license.

AOT builds keep bundled plugins and the host SDK in the compiled image. Fetched
plugins run interpreted and receive the compiled SDK's exports through the
existing module resolver. Disk code never imports the image's virtual files,
and the host and plugins share the same SDK instances. Installing a plugin does
not change the executable. Existing plugin
admission and generation ownership still apply. A paired AOT/JIT build keeps the
same loader resource snapshot in both sidecars. Strict code-generation policies
can still reject interpreted plugins with runtime execution guidance.

Due to a compiler limitation, query or fragment imports of disk modules in AOT
builds do not create separate module instances.

On-demand plugin installs use the declared npm runtime in `runtime/npm/` through
the standalone executable's Bun mode. This preserves npm registry authentication,
configuration, lockfile integrity checks, and the installer's disabled lifecycle
scripts without requiring a host Node, Bun, or npm installation. The manifest's
`runtime.packageManager` records the npm version, entrypoint, file count, and bytes;
the `packageManager` resource category includes its runtime dependencies and licenses.
Documentation, source maps, and TypeScript declarations are excluded from this closure.
Installed plugins resolve host SDK imports to the embedded image through the
existing native plugin resolvers; host SDK JavaScript is not restored on disk.

An installed plugin's `openclaw` peer can point to another copy of the same
standalone artifact, such as the desktop bundle before its runtime is seeded.
Peer admission compares the source commit, version, executable digest, and
sidecar digest from the two manifests. It remains read-only; the running image
supplies the SDK. Installing or explicitly repairing plugins rebinds their peer
links to the selected runtime. If the original copy is removed or a new build is
selected, run `openclaw doctor --fix` with the selected runtime before loading
those plugins. Loose Node and Bun installations still require the selected host
package path to match.

The builder captures constant conditional-export resolutions before compilation;
these modules remain lazy and do not require JavaScript in the sidecar.

私有 `docs/internal/` 内容和根文档创作说明（`docs/AGENTS.md` 和 `docs/CLAUDE.md`）不包括在快照和 sidecar 中。

捆绑的钩子处理程序和插件帮助程序使用可执行文件的嵌入式子入口点。浏览器脚本和 HTML 导出脚本仍然是物理资产，因为它们在浏览器中运行，而不是在 OpenClaw 进程中运行。

资源策略是声明性的，源自编译的依赖关系图。运行时跟踪验证所执行的路径；它们不是要发送的冻结文件列表。即使应用程序 JavaScript 从映像执行，浏览器 JavaScript 和技能脚本仍保留磁盘资源。

构建器在编译可执行文件之前验证资源计划。当内容哈希匹配时，针对同一资源路径的提升副本共享一个文件；冲突的副本会停止构建并识别两个源路径。

本机依赖项必须与目标平台和体系结构相匹配。独立构建不会使任意插件可移植、提供签名身份、安装服务或在编译期间迁移用户状态。

可执行文件是 OpenClaw 启动程序，而不是通用 Bun CLI。构建器嵌入了已知的工人和儿童程序。使用 `process.execPath` 运行任意脚本或 Bun 标志的插件需要单独的运行时或其自己的独立集成和资格。

The shared `cli-invocation.mjs` module owns OpenClaw CLI launch arguments for
startup respawns, native hook relays, ACP and TUI launches, update helpers, and service launchers. A standalone invocation
passes CLI arguments directly to the executable, including root options such as
`--profile`; it does not prepend a script path or interpreter flags. A loose
Node or Bun invocation retains its runtime flags and entry script. Standalone
identity comes from the embedded runtime location or the adjacent manifest,
not the executable's filename. Parent-bound startup respawns retain cancellation
when their launcher exits: loose runtimes use a self-removing preload, while the
compiled child consumes a private parent-PID environment marker. Neither signal
is inherited by later detached update workers.

## <a id="qualify-an-artifact-before-packaging"></a> 打包前对工件进行鉴定

CI 涵盖了构建者廉价的纯合约：工人发现、清单形状和代码生成。完全独立的编译和运行时活动是手动的，因为它们的资源成本对于例行 PR 检查来说太高了。

对于每个生产固定的 JIT 和字节码工件：

1. 记录编译器修订版和校验和、OpenClaw 提交、输出大小和哈希值以及特定于模式的签名权利。
2. 使用隔离的HOME、配置、状态、工作区和临时目录。在每次 CLI 启动时传递相同的显式 `--profile <isolated-name>`，包括 version/help、Doctor、网关命令和代理轮次。保持正常启动重生并启用编译缓存行为。预留端口`19995`和`19996`；如果另一个进程拥有它们，则拒绝运行。沙盒医生，因此它无法检查或改变运营商的实时状态或服务。
3. Run one strict trace campaign and at least four functional campaigns per
   mode. Exercise version/help, config set/get/validate, Doctor, Gateway
   readiness, agent turns, and Gateway stop/restart. Exercise the running
   Gateway's restart request through its current supervisor and verify the
   replacement with health and another agent turn. For an external supervisor,
   consume the exact-PID restart handoff before starting the replacement.
   The trace must observe every JavaScript VM and worker, reconcile worker
   creation receipts, and find no disk JavaScript reads, resolutions, or cache
   entries on the exercised paths.
   Include a real Codex-backed reply and a tool-using turn. Verify the tool's
   result and observe the native hook child running `<executable> hooks relay`
   without a loose entry script. Reuse native Codex login with
   `appServer.homeScope: "user"`; keep OpenClaw state isolated and do not copy
   credentials into the artifact or test state.
4. 仅使用声明的权利运行已签名的功能活动。在单独的阴性对照中删除每项声明的权利，并记录使其必要的具体失败。放弃没有明确要求的权利。 PID、启动窗口、可执行路径和 Mach-O UUID 的审核崩溃，包括活动后的延迟审核。
5. 报告经过秒数、退役指令的三轮运行中位数，以及 CLI 操作、网关准备情况和代理轮次的 RSS。将峰值 CLI RSS 与固定网关 RSS 分开，并确定每个计数器覆盖哪些进程。用`cp -X`单独测量新鲜副本首次启动；从性能中值中排除跟踪运行。

将命令、跟踪、清单、签名工件身份、阴性对照和结果与鉴定报告一起保存。不同的编译器、目标、编译模式或本机依赖项集需要新的证据。

### <a id="sandboxed-doctor-on-macos"></a> macOS 上的沙盒医生

SQLite 快照工作线程在 `<TMPDIR>/oc-br-*/resource.sock` 使用经过身份验证的本地代理。共享快照所有者使用此代理来独立于暂存工作线程保留本机清理保管权。松散和独立运行时采用相同的路径；嵌入式工作线程替换不会引入此套接字。沙箱的 `(deny network*)` 也会拒绝 Unix 域 IPC，即使允许在套接字路径上进行文件写入也是如此。

网络拒绝后，仅允许在隔离根内绑定和连接：

```scheme
(allow network-bind
  (local unix-socket (subpath (param "ISOLATED_ROOT"))))
(allow network-outbound
  (remote unix-socket (subpath (param "ISOLATED_ROOT"))))
```

Keep IP networking, the operator's home, Keychain, launchctl, and host SQLite
libraries denied. Neither operation contacts an IP network service. Bun
standalone cleanup reads process-group membership through macOS `libproc` without
executing `/bin/ps`; no process-exec allowance for `ps` is needed.

Doctor reports `SQLite (doctor process): <path> (<version>, extension loading enabled)`
in its **Database engines** diagnostic, including for isolated profiles and
host-managed installs. Packaging checks should assert that the path points to the
artifact's `runtime/lib/libsqlite3.dylib`. This diagnostic describes the library
selected by the Doctor process; it does not require host-service inspection.

使用短的、规范的临时根：Darwin 将 Unix 套接字路径限制为 103 字节。代理对较长路径的回退位于隔离根之外，并且应继续被验证者拒绝。

手动证明脚本将完整的工件克隆到新的根中，并运行版本、网关帮助和具有 `--profile standalone-verify` 的 Doctor 和 60 秒的截止日期。它使启动重生保持启用状态，因此检查还涵盖跨编译的 CLI 重新启动的配置文件参数：

```bash
node scripts/verify-standalone-doctor.mjs ./standalone-jit
node scripts/verify-standalone-doctor.mjs ./standalone-jit --deny-local-ipc
```

第二个命令故意拒绝代理套接字，并要求 Doctor 因错误退出，而不报告完成或挂起。为签名的 JIT 和字节码工件运行这两个命令。
