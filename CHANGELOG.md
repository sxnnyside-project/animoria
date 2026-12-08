# Changelog

All notable changes to **Animoria** are documented here.

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [2.4.1] — 2026-12-08

### Fixed

- **Core Rust (`tracing::patterns`)**: Fixed an internal panic (`byte range starts at 1 but ends at 0`) during `scan` when parsing tokens with unclosed interpolation delimiters (`{` or `\(` without matching closing delimiters).
- **Core Rust (`no_duplicates`, `report`, `patterns`)**: Hardened `content_hash` prefix slicing and `export { ... }` brace matching against short or malformed inputs.
- **CI (`package-validation`)**: Added Cargo and Gradle caching and increased `timeout-minutes` to `30` to prevent 15-minute job cancellation during plugin packaging and verification.

### Changed

- **Dependencies & Tooling**: Updated workspace packages, Biome (`2.6.10`), Vite (`8.4.1`), Vitest (`5.1.2`), Turbo (`2.11.14`), Gradle wrapper (`9.9.3`), Cargo lockfile, and GitHub Actions; standardized `.github/dependabot.yml` with weekly grouped updates across all four ecosystems.

---

## [2.4.0] — 2026-11-24

### Added

- **Core Rust: Thumbnail Cache & Workspace Trash Cleanup**:
  - Added `--cache`, `--empty-trash`, and `--all` flags to `animoria clean` for purging generated preview thumbnails and permanently emptying `.animoria/trash/`.
  - Added automatic stale thumbnail orphan pruning during workspace indexing in `AssetIndex::scan_workspace`.
  - Added automatic removal of `.animoria/` directory when empty via `clean_empty_animoria_dir`.
  - Exposed `purgeThumbnailCache` (or `clearCache`) and `emptyTrash` RPC methods in the native daemon server.
- **Standalone Windows & Multi-Platform CLI Distribution**:
  - Added automated packaging in `release.yml` producing standalone CLI archives (`animoria-v<version>-windows-x64.zip`, `animoria-v<version>-linux-x64.tar.gz`, `animoria-v<version>-linux-arm64.tar.gz`, `animoria-v<version>-darwin-arm64.tar.gz`) with accompanying `SHA256SUMS`.
  - **WinGet Manifests**: Created canonical multi-file manifests (`SxnnysideProject.Animoria.yaml`, `SxnnysideProject.Animoria.installer.yaml`, `SxnnysideProject.Animoria.locale.en-US.yaml`) under `manifests/s/SxnnysideProject/Animoria/` for submission to `microsoft/winget-pkgs`.
  - **Scoop Manifest**: Configured `bucket/animoria.json` in `scoop-bucket` supporting automated Windows 64-bit portable installation via Scoop.
- **Core Rust: CLI `explain` Subcommand & Compact Ergonomics**:
  - Added `animoria explain <rule-id>` subcommand providing compact diagnostic context, rule rationale, and actionable remediation steps formatted for developer terminals and agent workflows.
- **Core Rust: SARIF Export & CI Quality Gates**:
  - Implemented standard SARIF (Static Analysis Results Interchange Format) 2.1.0 report generation (`governance/sarif.rs`) for direct integration into GitHub Code Scanning and CI workflows.

### Fixed

- **Core Rust: Real-World False Positives & Dynamic Reference Tracing**:
  - **Runtime-Constructed Paths & Interpolations**: Added support for Dart bare-variable interpolations (`$scope/$id.svg`, `$_imagePath/foo.png`, `$avatar.svg`), local variable assignment tracking (`const dir = '...'`), string concatenations (`'res/icons/overlay/' + n + '.png'`, `dir + i + '.jpg'`), and template literals without static extensions (``/assets/projects/${slug}/${image}``).
  - **Glob Imports & Query Parameters**: Resolved `import.meta.glob('…/*.svg', ...)` and query parameter specifiers (`?url`, `?raw`), allowing files imported with queries (`./hero.svg?url`) to match asset files accurately.
  - **External Declarations & Spring Classpath**: Added `.sql` and `.properties` to scannable source code extensions, expanded Spring Boot `classpath:static/.../*.svg` patterns, and supported directory declarations in Flutter `pubspec.yaml`.
  - **Packaging Conventions**: Whitelisted Fastlane screenshots (`phoneScreenshots`, `tabletScreenshots`), Flutter test goldens (`*.dart.0.png`, `goldens/`), Windows/Tauri logos (`Square{N}x{N}Logo.png`, `StoreLogo.png`), and Flutter web icons/splash from `no-unreferenced-assets`.
  - **Category-Weighted Overall Health Score**: Aligned overall health score calculation with category-weighted summation ($\sum \text{cat.score} \times \text{weight}$), mathematically bounding the score within $[\min(\text{categories}), \max(\text{categories})]$ and fixing 0 F misclassifications when categories score high (e.g. ~76 C on `vibetype`).
- **JetBrains: Android Studio & Multi-Module Project Asset Discovery**:
  - Fixed content root resolution in `CoreProcessManager.resolveContentRoots()` and `AnimoriaVFSListener`: when `ModuleManager` reports submodules (`:app`, `:core`), `project.basePath` is preserved alongside module roots with ancestral deduplication, preventing shared root assets (`assets/`, cross-platform media) from being omitted.
  - Pinned `ProcessBuilder.directory` to `project.basePath` ensuring daemon relative path lookups evaluate correctly from the workspace root.
- **JetBrains: Dumb Mode (Background Indexing) Resilience**:
  - Implemented `DumbAware` across `AnimoriaToolWindowFactory`, `AnimoriaSearchEverywhereContributor` (`isDumbAware() = true`), `ExportGovernanceReportAction`, `AnimoriaEditorNotificationProvider`, `AnimoriaDocumentationProvider`, and `AnimoriaLineMarkerProvider`.
  - Ensured all actions declare `ActionUpdateThread.BGT` to eliminate EDT freezing during indexing passes.
  - Added thumbnail cache eviction (`AnimoriaTreeCellRenderer.clearCache()`) to eliminate memory leaks across scan lifecycles.
- **VS Code: Space-Tolerant Vite Path Resolution**:
  - Fixed Vite alias resolution in `packages/animoria-vscode/vite.config.ts` using `fileURLToPath` instead of `URL.pathname`, preventing `UNLOADABLE_DEPENDENCY` build errors when repositories reside in paths containing spaces.
  - Stabilized warm scan latency thresholds in `native-daemon.integration.test.ts` to prevent false test failures under heavy CPU contention.

### Refactored

- **Core Rust: Policy Engine & Monorepo Scoped Overrides**:
  - Overhauled configuration resolution (`governance/policy.rs`) supporting hierarchical `.animoriarc.json` overrides across subfolders and `extends` presets.
  - Hardened trash session journal integrity (`remediation/trash.rs`) with atomic file writes and JSONL audit logging.
- **Contracts: Pure Domain Models & Boolean Naming Alignment**:
  - Regenerated all TypeScript contract bindings via `ts-rs` with strict type bounds matching the Rust backend.
  - Standardized boolean property names with `is-` prefix across all 33 contract models (e.g. `is_unreferenced`, `is_duplicate`, `is_error`, `is_indexed`), resolving P16 and P17 pure naming violations.
- **@animoria/ui: Idiomatic Lit Element Decomposition**:
  - Extracted `<animoria-cleanup-tab>` and `<animoria-findings-tab>` custom elements out of `animoria-workspace.ts`.
  - Purged over 320 lines of accumulated monolithic CSS in favor of modular, scoped CSS token sheets.
  - Fixed P16/P17 purity violations across bridge contracts and view models (`data`, `item`, unadorned booleans).
- **JetBrains: 100% Purist KDoc Coverage**:
  - Upgraded documentation across all public classes, methods, and companion objects to third-person declarative KDoc with explicit `@param`, `@return`, and `@throws` tags matching `sxnnyside-pure-doc-comments`.

### Changed

- **CI Actions Bump** (SHA-pinned, `ci.yml` and `release.yml`):
  - `actions/setup-java` v6.2.0 → v6.3.0 (6 usages) and `taiki-e/install-action` v2.90.3 → v2.90.5 (2 usages). Supersedes Dependabot PRs #80 and #78.
- **Vite, Vitest & Node Types Upgrade** (`vite` 8.2.2 → 8.3.8, `vitest` 4.1.11 → 5.1.1, `@types/node` 26.6.5 → 26.6.6):
  - Applied across `@animoria/ui`, `animoria-vscode` and `animoria-sandbox`. No test changes were needed (168 tests pass).
  - Vitest 5 requires Node `^22.12 || ^24 || >=26` (CI already resolves `node-version: 22` to the latest 22.x).
  - `pnpm install` alone keeps the old versions because of the `vite` / `vitest` overrides in `pnpm-workspace.yaml`; use `pnpm update -r vite vitest` to move them.
- **Biome 2 Toolchain Upgrade** (`@biomejs/biome` 1.9.4 → 2.6.8):
  - `biome.json` migrated to the v2 schema (`files.ignore` → `files.includes` with `!` exclusions, `rules.recommended` → `rules.preset`). SVG files are excluded to keep the v1 behavior, since v2 now lints them.
  - Removed useless escapes in the hover token regexes of `asset-resolver.ts` and reflowed a long `--animoria-font-family` declaration in `tokens.css` to match the v2 formatter. No behavior change.
  - Cleaned up the 16 new Biome 2 findings by hand: removed unused imports, simplified two `!x || !x.startsWith()` checks to optional chains, prefixed interface-mandated unused parameters with `_` and dropped an unused test spy binding.
  - 3 warnings remain (`noUnusedPrivateClassMembers`: `_selectedRootId`, `_resolutionRootName`, `_duplicateGroups`). They are written but never read; they do not fail `just lint`. Do not apply them with `biome lint --write --unsafe`: it deletes the declarations but leaves the assignments and breaks the `@animoria/ui` typecheck. Decide by hand whether to remove or use them.
- **TypeScript 7 Upgrade** (`typescript` 5.9.3 → 7.0.2, native compiler):
  - `animoria-vscode/tsconfig.json`: `moduleResolution: node` (node10) was removed in TS 7, so it now uses `module: preserve` + `moduleResolution: bundler` (the extension is bundled by Vite and `tsc` only typechecks). `node16` was rejected because the `ts-rs` generated contracts use extensionless relative imports.
  - TS 7 no longer auto-includes every `@types/*` package, so `animoria-vscode` declares `"types": ["node", "vscode"]` explicitly.
  - `animoria-sandbox`: added `src/vite-env.d.ts` (`vite/client`) so the side-effect import of `@animoria/ui/tokens.css` typechecks.
- **VS Code Types Refresh** (`@types/vscode` lockfile 1.134.0 → 1.146.0):
  - The declared range stays `^1.85.0` and `engines.vscode` is unchanged, so the minimum supported VS Code is still 1.85. `vsce` rejects a declared `@types/vscode` range newer than `engines.vscode`, so do not let `pnpm update` rewrite the range.
  - Caveat: the code is now typechecked against the 1.146 API, so `tsc` will not flag use of APIs newer than 1.85.

---

## [2.3.3] — 2026-11-19

### Fixed

- **Path Alias `@/` and `~/` Import Resolution**:
  - Module resolution aliases like `@/assets/lottie/clock.json` or `~/assets/hero.json` are now correctly resolved instead of misidentifying as Android resource tokens, fixing false-positive unreferenced asset warnings across Vite, Next.js, and TypeScript workspaces (e.g. `nexo.finance`).
- **Extensionless Asset Imports**:
  - Traced asset imports that omit the file extension (e.g. `import loadingAnim from "./assets/lottie/loading"` or `require('@/assets/lottie/loading')`) now properly resolve to their corresponding `.json` asset, preventing false orphan reports (e.g. `Scholarly-Admin`).
- **Dead Barrel Export Pruning**:
  - Re-exports in barrel files (e.g. `assets/lottie/index.ts` with `export const adoreAnimation = require('./adore.json')`) are no longer counted as valid usages if the exported symbol is never consumed anywhere else in the workspace. Unconsumed barrel exports now accurately surface their underlying assets as unreferenced (e.g. `Sticknet`).
- **Platform Application Icons & Favicons Governance**:
  - Default policy (`GovernancePolicy::default`) now enables `no_unreferenced_ignore_app_icons: true` and `no_duplicate_ignore_app_icons: true`, so unconfigured repositories are not penalized for standard platform assets.
  - Extended icon detection to recognize `App-Icon-*.png` (iOS asset catalogs with hyphenated naming), `android-icon-*.png`, `android-chrome-*.png`, `favicon_io/` directories, and `.webmanifest` manifest files (e.g. `SpendSmart`, `hippoapp`, `Agro-Sync`, `Codecurator`).

### Changed

- **Crate & CI Dependencies**:
  - Upgraded native Rust `zip` dependency to `9.7` resolving security advisories RUSTSEC-2026-0429, RUSTSEC-2026-0545, and RUSTSEC-2026-0548.
  - Bumped `turbo` to `2.11.11`, `@vscode/vsce` to `4.1.1`, `@rive-app/canvas` to `2.50.0`.
  - Bumped JetBrains Gradle wrapper to `9.9.1`, `org.jetbrains.intellij.platform` to `2.20.1`, `kotlinx-serialization-json` to `1.13.0`.
  - Bumped and SHA-pinned CI actions `pnpm/action-setup` to v6.1.1, `actions/setup-java` to v6.2.0, `taiki-e/install-action` to v2.90.3, `softprops/action-gh-release` to v3.0.4, and `github/codeql-action/upload-sarif` to v4.39.3.

---

## [2.3.2] — 2026-10-29

### Added

- **Online Rule Documentation Links & OSC-8 Terminal Hyperlinks**:
  - Pointed rule documentation to `https://extensions.sxnnysideproject.com/en/animoria/rules/<rule-id>/` across CLI diagnostics, SARIF output, VS Code, and JetBrains.
  - Native CLI diagnostics (`animoria check`) and `animoria explain` now emit clickable OSC-8 terminal hyperlinks on interactive terminals, while maintaining clean plain text for pipes and under `NO_COLOR`.
  - SARIF reports include `helpUri` on rule definitions pointing to the online documentation.
  - Editor diagnostics in VS Code attach clickable `code.target` URIs and provide an "Open Documentation" Lightbulb Quick-Fix.
  - Editor inspections in JetBrains include rule documentation links in findings descriptions and provide an "Open Rule Documentation" Quick-Fix.

---

## [2.3.1] — 2026-10-26

### Added

- **Game-Engine & Mobile Reference Tracing**: The tracing engine now follows asset references in Godot (`.gd`, `.tscn`, `.tres`, `.gdshader`, `project.godot`, `res://` paths), Unity (`.prefab`, `.unity`, `.mat`, `.asset`, `.anim`, `.controller`, `.uxml`, `.uss`), Roblox/Rojo Luau (`.lua`, `.luau`, `WaitForChild`/`FindFirstChild` lookups), Android (`R.drawable`, `R.mipmap`, `@drawable/`, `@mipmap/`, `@raw/`), and iOS (`Image("x")`, `UIImage(named:)`, `.imageset` folder names, storyboards, XIBs, Objective-C).
- **Unity GUID & `Resources.Load` Tracing**: Assets are matched by the `guid:` stored in their `.meta` file, and `Resources.Load("UI/hero")` resolves to `UI/hero.png` without an extension.
- **Unity Project Awareness**: Unity's generated `Library/` and `Temp/` folders are ignored (root-anchored) whenever `ProjectSettings/` exists, and can be re-included with `!/Library/Keep/` in `files.ignore` or `.animoriaignore`. Binary-serialized scenes and prefabs now print a warning instead of being skipped silently.
- **Root-Anchored Ignore Patterns**: A leading `/` in `.animoriaignore` and `files.ignore` anchors the pattern to the workspace root (absolute-path patterns keep working).
- **Sidecar Files Travel With Assets**: Unity `.meta` and Godot `.import` files are moved to the trash with their asset and restored with it, so a restored asset keeps its GUID/uid.
- **Atomic Writes**: Reference rewrites, the trash-session journal, and the snapshot history are written through a temporary file and renamed, so an interrupted write can no longer leave an empty file. Rewrite temporaries are staged in `.animoria/tmp/`.
- **Audit Log Rotation**: `audit-log.jsonl` rotates to `audit-log.jsonl.old` past 5 MiB; both generations are listed.

### Changed

- **Strict `.animoriarc.json` in CI**: `animoria check` now fails on a config that exists but cannot be parsed, instead of silently falling back to default rules. Other commands warn once and use defaults. Unknown rule ids and unknown `extends` presets are reported once per process.
- **`.animoriaignore` Applies to Source Files**: Ignored folders are now also skipped when tracing references, matching how `files.ignore` already behaved.
- **Minimum Rust Version**: `rust-version = "1.88"` is now declared in `Cargo.toml`.
- **Dependencies**: `@commitlint/*` 21.2.4, `turbo` 2.11.9, `@rive-app/canvas` 2.45.0, `@types/node` 26.6.5, and the GitHub Actions `taiki-e/install-action` 2.87.27, `actions/upload-artifact` 7.0.2, `actions/download-artifact` 8.0.2, and `actions/setup-node` 7.1.0 (SHA-pinned).
- **Daemon Mutation Scope**: `trash_asset` and `applyReferenceRewrite` act only on workspaces the daemon has scanned, and a rewrite must target a line the scan traced. `getLottieDocument` reads only indexed assets. `restore_asset` works on a freshly restarted daemon.

### Fixed

- **CSS Rules Starting With `#` or `*`**: `#hero { background: url(hero.png) }` and `* { ... }` are no longer treated as comments (a leading `#` is a comment only in Python, Ruby, TOML, YAML, GDScript, and shell). Lua `--` and `--[[ ]]` comments (any `=` level) are skipped.
- **Bare Filename References**: `src="logo.png"` (no directory) was never counted as a reference because the weaker stem match hid the filename match.
- **`animoria clean --apply`**: Duplicates that source code still references are kept, a failure midway still records the trash session, and a failed journal write now reports where the files are.
- **Restore Safety**: Restoring no longer overwrites an existing file, no longer creates folders outside the workspace, requires the item to come from `.animoria/trash`, and an interrupted session restore can be retried.
- **Corrupt Trash Journal**: An unreadable `sessions.json` is preserved as `sessions.json.corrupt` instead of being overwritten.
- **Reference Rewrites**: Indented lines are now rewritten (they were refused before), indentation and each line's own line ending are preserved, and symlinks are edited in place.
- **iOS Asset Catalogs**: `Contents.json` inside `.xcassets` no longer counts as a usage of its own images.

---

## [2.3.0] — 2026-10-06

### Added

- **Governance Engine & Security Audit (Biome-Style Rules)**:
  - Added `naming-convention` rule with configurable casing (`kebab-case`, `snake_case`, `camelCase`, `PascalCase`, `lowercase`, or custom regex `pattern`) and automatic density suffix stripping (`@2x`, `@3x`, `@1.5x`).
  - Added `svg-sanitization` rule to protect against XSS/XXE vulnerabilities in SVG vector assets (`<script>`, `<!ENTITY`, `javascript:` URI schemes, embedded objects `<foreignObject>`, `<iframe>`, `<embed>`, and inline event handlers).
  - Added `max-dimensions` rule to flag images exceeding max resolution thresholds (e.g. 3840x2160).
  - Added `allowed-formats` whitelist governance rule.
  - Added governance presets (`"extends": "recommended"` | `"strict"` | `"relaxed"`) with local rule overrides.
  - Added monorepo folder-level `overrides` array matching glob patterns to apply custom policies per package/app without runtime allocations.
- **SARIF v2.1.0 & CI Quality Gates**:
  - Implemented SARIF generation (`--sarif` / `--format=sarif`) for GitHub Code Scanning and security dashboards.
  - Added CI Quality Gates: `--min-score` / `ci.minScore` and `--max-warnings` / `ci.maxWarnings` with distinct exit codes (0 = clean, 1 = errors/score drop, 2 = warning threshold exceeded).
- **Official GitHub Action (`action.yml`)**:
  - Added composite GitHub Action at repository root (`sxnnyside-project/animoria@v2`) supporting multi-platform binary bootstrap (Linux, macOS, Windows), automated governance checks, and direct SARIF upload to GitHub Code Scanning.
- **CLI Ergonomics (DX & AI Agent Experience)**:
  - Added `animoria explain [rule-id]` command displaying descriptions, rationales, remediation instructions, and `.animoriarc.json` configuration examples.
  - Added `--format=compact` / `--compact` single-line diagnostic output (`./path:line:col: [rule] message (sev)`) optimized for fast terminal scanning and low token consumption in AI agents (LLMs).
  - Added `--only-violations` to omit full asset inventories in JSON outputs, reducing payload size by up to 95%.
  - Added clickable `./path:line:col` diagnostic links for modern terminals (VS Code, iTerm2, Warp, Ghostty).
  - Added explicit `--dry-run` flag to `animoria clean`.
- **Reproducible Performance Benchmarks**:
  - Added formal benchmark suite (`benches/pipeline_benchmarks.rs`) measuring multi-format asset parsing, Aho-Corasick tracing, and Rayon SHA-256 deduplication throughput (>8,500 assets/sec on 1,000-asset enterprise trees).
- **Crates.io Readiness**:
  - Added complete package metadata (repository, documentation, keywords, categories, and bundle exclusion list) to `animoria-core` preparing it for registry publishing.
- **Bindings & Protocol Synchronization (P0 Audit Resolution)**:
  - **Kotlin Deserialization Drift Fix**: Corrected `@SerialName` annotations in `JetBrainsAsset`, `StaticMetadataData`, and `MotionMetadataData` to match Rust Core contracts (`mtime_ms`, `static_meta`, `motion`, `content_hash`, `thumbnail_path`, `total_frames`, `layer_count`, `color_depth`). Fixed thumbnail loading in JetBrains tree cell renderers and enabled complete metadata preservation.
  - **Protocol Version Unification**: Synchronized `PROTOCOL_VERSION = 1` in `@animoria/contracts/src/index.ts` matching native daemon Protocol v1 wire specification, maintaining `PROTOCOL_VERSION_SEMVER = '1.0.0'`.
  - **Stale Bindings Deprecation**: Removed obsolete leftover `packages/animoria-core-rust/bindings/` directory (19 outdated `.ts` files using `bigint`).
  - **CI Drift Prevention**: Added `verify:bindings` script to `@animoria/contracts/package.json` to prevent uncommitted contract drift in CI.
  - **Kotlin Parity Test Enhancement**: Added explicit assertions in `ProtocolParityTest.kt` asserting that live daemon scans decode timestamps, content hashes, and motion metadata with 100% field fidelity.
- **Daemon Architecture & Protocol v1 Robustness (P1 Audit Resolution)**:
  - **Internal Panic Trapping**: Wrapped request dispatch in `DaemonServer::run` with `std::panic::catch_unwind(AssertUnwindSafe(...))`. Unexpected panics in parsers or Rayon worker pools are safely caught and surfaced as structured `error: { "code": "internal-panic" }` JSON responses without crashing the persistent daemon process.
  - **Canonical Wire Contracts**: Migrated `DaemonRequest`, `DaemonResponse`, `DaemonEvent`, `DaemonErrorPayload`, `HelloResultPayload`, and `DaemonScanResult` into `src/contracts/protocol.rs` with automated TypeScript bindings derivation via `ts-rs`.
  - **Asynchronous Push Event Support in VS Code**: Enhanced `VsCodeDaemonClient` to parse and broadcast unsolicited daemon push events (`event`, `sequence`, `payload`) via new `onEvent` listener API, and adopted generated wire contracts directly from `@animoria/contracts`.
  - **Real OS Pipe Integration Test**: Added `tests/daemon_subprocess_test.rs` to spawn the compiled `animoria daemon` binary over real OS stdin/stdout pipes, testing the entire protocol lifecycle including handshake, ping, scan, malformed request resilience, and graceful shutdown.
- **Advanced Testing & Property Fuzzing (P2 Audit Resolution)**:
  - **Property-Based Fuzzing for Reference Rewriter**: Added `tests/reference_rewrite_fuzz_test.rs` with `proptest!` validating that arbitrary Unicode, unbalanced quotes, control characters, and exotic punctuation never panic `propose_reference_rewrites` or `apply_reference_rewrite`, while enforcing that mismatched lines are strictly refused without file corruption.
- **Sxnnyside Developer Experience (DX v3.0.0 Fleet Compliance)**:
  - **Text Normalization**: Added `.editorconfig` and `.gitattributes` to enforce consistent LF line endings, UTF-8 charset, and binary asset handling across all environments.
  - **Shared Domain Glossary**: Established `docs/glossary.md` standardizing ubiquitous domain terminology across Rust, TypeScript, and Kotlin.
  - **Boundary Architecture Documentation**: Authored `CLAUDE.md` at repository root and across all language boundaries (`packages/animoria-core-rust`, `packages/animoria-vscode`, `packages/animoria-jetbrains`).
  - **Task Runner Standardization**: Standardized `Justfile` recipe surface with non-mutating `check`, explicit `format-check`, and aligned CI workflow execution.
  - **Naming & Placement Alignment**: Renamed `governance/helpers.rs` to intent-driven `governance/asset_matcher.rs` adhering to RFC 430 and placement standards.
  - **ICO Parser Robustness**: Wrapped PNG-encoded web favicons with standard ICO headers, achieving 100% (Grade A) health score on workspace governance.
  - **IDE Diagnostics & Type Rigor**: Resolved all import ordering and strict index-access type diagnostics across test suites and contract models.
  - **Score Elevation**: Raised fleet scorer score from 69.5 (Blocked) to 97.8 (Target Fleet Pass).

---

## [2.2.1] — 2026-09-30

### Added

- **Expanded Static Asset Discovery & Parser Engine**: Added support for `avif`, `bmp`, `eps`, `icns`, `ico`, `jpg`/`jpeg`, `odd`, `png`, `ps`, `psd`, `tiff`, and `webp` with magic-byte verification, header parsing, dimension extraction, and format badges.
- **Dynamic Framework & Template Tracing**: Expanded built-in source code tracing to cover PHP, Blade, Twig, Liquid, ERB, Nunjucks, EJS, Handlebars, Mustache, Jinja, HEEx, HTMX, GoHTML, Razor/CSHTML, Python, Ruby, Rust, Go, C/C++, C#, and TOML.
- **Configurable Source Extensions in `.animoriarc.json`**: Added `tracing.includeSourceExtensions` and `tracing.ignoredSourceExtensions` to governance schema and native engine, enabling custom template engines and proprietary extensions to be traced or excluded dynamically.
- **Nested Quote Token Extraction**: Tracing engine recursively inspects inner quoted strings and HTML attributes (e.g. `src="..."` inside single-quoted strings or template literals).

### Fixed

- **Directory-Level `.animoriaignore` Matching**: Trailing-slash patterns (such as `fixtures/`) and relative directory exclusions are now normalized and matched recursively against nested assets, preventing unwanted fixture directories from being ingested.
- **File Watcher Debouncing & Incremental Rescan**: Fixed aggressive re-scanning loops and error view flickering on rapid edits by debouncing change events and isolating asset modifications from source code references.

---

## [2.2.0] — 2026-09-27

### Added

- **Multi-Route Reference Disambiguation**: Path tokens (`./`, `../`, subpaths) in source files are now normalized to resolve to their exact target asset directory, eliminating false positive matches between homonymous assets in different folders.
- **Multiline Comment Filtering**: Source code scanner ignores block comments (`/* ... */` and `<!-- ... -->`).
- **Markdown Reference Confidence**: Asset mentions in `.md` and `.mdx` files now receive `"low"` confidence, ensuring orphan governance audits are not masked by documentation references.
- **Cursor Column Precision in Editor Hovers**: VS Code and JetBrains hover providers now check the exact cursor column within token bounds, supporting multiple assets per line and eliminating spurious whole-line triggers.
- **Multilingual Rive Parsing**: Rive `.riv` parser recognizes Spanish animation identifiers and candidate names.
- **Raster Downscaling & Thumbnail Caching**: Large raster images (>256px) are automatically downscaled and cached under `.animoria/thumbnails/` to optimize WebView memory.
- **Interactive Rive Web Player**: Added `@rive-app/canvas` runtime to `@animoria/ui` stage with play/pause, speed, and zoom controls.
- **Native Static Boilerplate Snippets**: Generates idiomatic code snippets for SwiftUI (`Image`), Flutter (`Image.asset`), and Jetpack Compose (`Image`).
- **Visual Asset Timeline Panel**: New Lit component (`animoria-timeline-panel`) in `@animoria/ui` rendering historical snapshots and audit events.
- **Source-Code Diagnostics & Quick-Fixes**: In VS Code, governance diagnostics are attached directly to import lines in source files with Lightbulb Quick-Fixes (`AnimoriaCodeActionProvider`).
- **Rendered Markdown Governance Report**: VS Code opens governance reports using `markdown.showPreviewToSide` for an artifact-style view.

---

## [2.1.0] — 2026-09-08

### Added

- **Ergonomics DX / Zero-Asset Quiet Mode**: The daemon no longer creates the `.animoria/` governance directory, `audit-log.jsonl`, or `snapshots.jsonl` when opening workspaces that contain zero visual assets.
- **Git Ignore Auto-Provisioning**: Automatically appends `.animoria/` to `.gitignore` when initializing workspaces or indexing visual assets in Git repositories.
- **Multi-Root Workspace Scanning**: VS Code extension now indexes and aggregates diagnostics across all configured `workspaceFolders` rather than only the first root.
- **New VS Code Settings**:
  - `animoria.enableAuditLog` (boolean, default: `false`): Enables writing governance audit logs and snapshots to `.animoria/`.
  - `animoria.autoGitignore` (boolean, default: `true`): Automatically configures `.gitignore` when visual assets are indexed.

### Changed

- **Build / Toolchain**:
  - Upgraded JetBrains plugin Gradle wrapper to `8.14.4` to eliminate deprecation warnings under Kotlin 2.5 while preserving Gradle 8 plugin compatibility.
  - Bumped CI actions `actions/setup-java` to v6.0.0 and `softprops/action-gh-release` to v3.0.3.
  - Bumped `kotlinx-serialization-json` to 1.11.0.

### Fixed

- JetBrains: Corrected redundant boolean condition when evaluating rewrite proposals in `JetBrainsHostBridge.kt`.
- Rust Core: Suppressed `ts-rs` serde attribute parsing warnings using the official `no-serde-warnings` crate feature.

---

## [2.0.0] — 2026-08-31

### Added

- **CLI `restore` command**: lists and restores a `clean --apply` trash session, reusing the same journal the daemon already recorded.
- **CLI global flags**: `--verbose`/`-v`, `--quiet`/`-q`, `--no-color`; output respects `NO_COLOR` and non-TTY pipes.
- **Property-based fuzz tests** (`proptest`) for the Lottie/Rive/PNG/GIF/WebP/SVG parsers against arbitrary and truncated-signature input.
- **Path-containment checks** on every trash/restore operation, in both the daemon and the CLI (`TrashManager::require_within_workspace`).
- A cap on the daemon's NDJSON line reader (64 MiB), replacing an unbounded `BufRead::lines()`.

### Changed

- **Engine replaced**: `@animoria/core` (TypeScript) is retired; `animoria-core-rust` is now the sole engine behind the CLI, the daemon, and every IDE host. See `packages/animoria-core-rust/README.md` for real before/after numbers.
- **`clean` no longer mutates by default**: it previews what would move; `--apply` is required to actually stage files. Previously `--dry-run` was opt-in.
- **`report`'s exit code now reflects governance errors**, matching `check` — it previously always returned `0`.
- **Release pipeline builds and ships the real Rust binary**: `build-native-daemon` compiles native per platform instead of the retired Node SEA binary, and the VS Code extension now bundles a per-platform binary in its `.vsix` (it previously shipped none).

### Fixed

- Invalid workspace paths passed to `scan`/`check`/`report`/`clean` now fail with a clear error and non-zero exit, instead of silently reporting "0 assets, all clear."
- JetBrains: a `MissingFieldException` crash on decoding any real multi-root analysis — `MultiRootAnalysisData.assets`/`.diagnostics` were typed for an attribution wrapper the daemon never sends.
- VS Code: a cleanup candidate's confidence badge could reflect an unrelated diagnostic on the same asset path, from a second, weaker lookup instead of the diagnostic that actually produced the candidate.
- VS Code: the health-score state (excellent/good/fair/poor) could disagree with Core's own letter grade — it was derived from a different, hand-picked set of score cutoffs.

### Removed

- **`@animoria/core`** (the TypeScript engine), its Node SEA build (`build:sea`), and every fallback path to it — the CLI, the daemon binary resolvers, and the release pipeline are Rust-only now.
- **`animoria-jetbrains`'s Node/`cli.js` daemon fallback** — a platform with no bundled native binary now fails explicitly instead of spawning a system Node install.
- **`ResolutionPlan.references_to_rewrite` / `ResolutionResult.updatedReferenceCount`**, across the wire contract, the daemon, and both IDE hosts. The field was never implemented in the Rust engine — always an empty list / `0` — but VS Code's duplicate-resolution confirmation dialog used it to claim "N reference(s) will be rewritten," a capability that does not exist. Removed rather than left as a stub; see `docs/guides/07-duplicates-resolution.md` for what real reference-rewriting would require.

---

## [1.0.0] — 2026-08-12

### Added

- **Unified Governance Architecture**: Replaced dual analyzer paths with a single authoritative `WorkspaceAnalysis` aggregate contract across all packages.
- **Cross-Client Evidence Model**: `RuleDiagnostic` populated with structured `evidence`, `confidence`, `remediation`, `helpUri`, and `coverage`.
- **Expanded Syntax Tracing**: Multi-syntax usage scanning covering 23 file extensions (`.ts`, `.tsx`, `.vue`, `.svelte`, `.astro`, `.mdx`, `.dart`, `.swift`, `.kt`, `.html`, `.css`, etc.).
- **Shared UI Package (`@animoria/ui`)**: Reusable Lit-based web components (`animoria-workspace`, `animoria-finding`, `animoria-duplicate-group`, `animoria-evidence-panel`) shared by VS Code and JetBrains IDEs.
- **Daemon Protocol v1**: JSON-RPC stdio protocol with explicit sequence ordering, request timeouts, and cancellation tokens.
- **Multi-Root Workspace Support**: Independent indexing per workspace root with aggregated health metrics.
- **Reversible Duplicate Resolution**: Path-aware reference rewriter preserving relative style with local trash rollback.
- **Static Asset Inventory**: Discovery and metadata inspection for static SVG, PNG, JPEG, WebP, and AVIF files alongside animated formats.

### Changed

- **Single-Pass Indexing**: Reference indexer redesigned to read, glob, and compile matchers in a single pass (reducing reference workload times from 28s to ~86ms).
- **JetBrains Lifecycle**: Migrated from `GlobalScope` to project-scoped `AnimoriaCoroutineScope` to eliminate background coroutine leaks.
- **Deterministic Health Scoring**: Strict calculation model with explicit availability states (`missing-signal`, `no-rules-configured`, `no-assets`).

### Fixed

- Eliminated duplicate file deletion race conditions in JetBrains dialogs.
- Fixed root directory calculation errors during duplicate asset resolution in subdirectories.
- Prevented unhandled file watcher burst scheduling during rapid Git branch checkouts.

### Removed

- Removed deprecated `GovernanceAnalyzer` and legacy `overused` / `unused` categories.
- Removed all arbitrary arithmetic health delta projections and uncalibrated confidence estimates.
- Removed legacy headless Chromium / Puppeteer dependencies in favor of native in-IDE thumbnail renderers.

---

## [0.2.0] — 2026-06-15

### Added

- **Modular Parser Pipeline**: Strategy pattern parser architecture (`ParserRegistry`) supporting dynamic registration for Lottie, dotLottie, Rive, and animated SVG formats.
- **dotLottie V2 Support**: Decompression and multi-animation extraction from `.lottie` ZIP archives.
- **Initial JetBrains Plugin**: Background daemon integration bridging `@animoria/core` with the IntelliJ Platform SDK.

### Changed

- Transitioned thumbnail rendering pipeline to native in-process SVG extraction.

---

## [0.1.0] — 2026-05-01

### Added

- Initial release of Animoria as a Visual Asset Governance DevTool.
- Basic Lottie parsing and file discovery scanner.
- Initial VS Code extension with gallery view and JSON report exporter.

---

[Unreleased]: https://github.com/sxnnyside-project/animoria/compare/v2.4.1...HEAD
[2.4.1]: https://github.com/sxnnyside-project/animoria/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/sxnnyside-project/animoria/compare/v2.3.3...v2.4.0
[2.3.3]: https://github.com/sxnnyside-project/animoria/compare/v2.3.2...v2.3.3
[2.3.2]: https://github.com/sxnnyside-project/animoria/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/sxnnyside-project/animoria/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/sxnnyside-project/animoria/compare/v2.2.1...v2.3.0
[2.2.1]: https://github.com/sxnnyside-project/animoria/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/sxnnyside-project/animoria/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/sxnnyside-project/animoria/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/sxnnyside-project/animoria/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/sxnnyside-project/animoria/releases/tag/v1.0.0
[0.2.0]: https://github.com/sxnnyside-project/animoria/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/sxnnyside-project/animoria/releases/tag/v0.1.0
