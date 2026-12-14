<!-- this_file: CHANGELOG.md -->

# Changelog

Changes to Typf.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0//),
project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html/).

## [Unreleased]

## [5.1.1] - 2026-11-17

### Fixed

- `renderer=auto` selects linra only where a macOS or Windows backend exists, so Linux no longer picks an unavailable renderer.
- The Python bindings always include the Opixa renderer, so builds without default features work.
- CoreText, CoreGraphics and linra-mac code in the CLI and `typf-bench` compiles only on macOS.
- Rust 1.86 builds again: `zune-jpeg` is pinned to 0.5.6, and lints flagged by clippy 1.86 are fixed.
- Rustdoc warnings that failed the docs build are fixed, and the bindings crate no longer clashes with `typf` in `cargo doc`.

### Changed

- `lru` 0.16 → 0.18 and `crossbeam-epoch` 0.9.21 to clear security advisories; `deny.toml` uses the cargo-deny v2 schema.
- The SSIM test fonts in `test-fonts/` (SIL OFL) are now committed.
- Golden-file tests ignore CRLF line endings; `TYPF_SKIP_GPU_TESTS` skips the Vello GPU tests.
- CI and release builds run macOS jobs on `macos-15`.

### Known issues

- pyo3 0.22 advisories RUSTSEC-2025-0020 and RUSTSEC-2026-0177 are ignored; typf does not call the affected functions. Fixing them needs pyo3 0.30.

## [5.1.0] - 2026-10-15

### Release packaging

- Align all 27 workspace packages and internal dependency requirements at 5.1.0.
- Publish the Python distribution as `typf`, retaining `typfpy` imports and CLI compatibility; add the `typf` console command.
- Require standard CPython 3.11+, classify through 3.14, and build `cp311-abi3` wheels.
- Replace ignored Vello checkout dependencies with published Vello 0.0.4 crates and matching wgpu 26; preserve GPU and CPU renderers.
- Correct the declared Rust minimum to 1.86, required by published Vello dependencies.
- Validate checked-in versions before releases; publish every workspace crate in dependency order and stop on upload failures.
- Build wheels and sdist from `bindings/py`, with explicit manual build-only execution that needs no registry secrets.
- Exclude private agent notes and coordination files from distributions, remap compiler source paths, repair native dependencies, and audit payloads and macOS deployment targets.
- Force bundled static HarfBuzz in release builds to avoid raising the macOS floor through locally installed libraries.
- Align the root and binding Python build metadata and document the supported installation names.

### Release review corrections

- Separate tag asset releases from explicit manual registry uploads, and validate both Python lockfiles.
- Enforce exact sdist metadata before uploading and audit native CLI payloads as well as Python distributions.
- Make the native dispatcher compile on unsupported platforms without advertising native rendering; gate Python native dependencies and exports by OS.
- Gate CoreText/CoreGraphics Python constructors and direct dependencies to macOS while keeping native Mac defaults; cover runtime availability and native rendering in installed-wheel checks.
- Gate x86 intrinsic imports with the same AVX2/SSE4.1 conditions as their implementations.
- Repair Windows 0.58 signatures, COM thread ownership, caller-font loading and BGRA output conversion while retaining DirectWrite rendering.
- Exercise installed musllinux wheels and macOS/Windows native rendering with a pinned Noto Sans fixture instead of varying system fonts.

### Verification

- Workspace tests and clippy with all targets pass on the local macOS host; formatting passes after normalizing existing hinting/fontdb formatting.
- Static HarfBuzz ABI3 wheel passes all 28 Python tests on each of CPython 3.11, 3.12, 3.13 and 3.14, plus real-font CPU rendering and a Vello GPU smoke.
- Full-feature Rust workspace: 556 passed, 18 ignored; all-target/all-feature clippy passes. Wheel and sdist pass payload and metadata audits; all 27 crate payload lists exclude private notes.
- Multi-platform CI artifacts remain subject to controller verification before publication.

### Added

- **TrueType hinting via `typftth`.** `RenderParams` gains `hinting: HintingMode`
  (`None` | `TrueType`) and `ppem: Option<u32>`. The `opixa` backend (feature
  `tth`, on by default) runs the font's `fpgm`/`prep`/glyph programs with the
  `typftth` interpreter at the rounded size and rasterizes the hinted 26.6
  points; other backends ignore the field. Glyph-cache keys include hinting
  mode and ppem so hinted and unhinted renders never alias. Uses typftth
  0.2.0 with its FreeType profile (v35 grayscale `GETINFO`, lenient CVT
  access, bit-exact FreeType CVT scaling). When hinting is
  active and no dropout mode is requested, `prep`'s SCANCTRL/SCANTYPE select
  opixa's `DropoutMode` (simple/smart/none) per ppem like FreeType.
- CLI: `typf render --hinting tt|none [--ppem N]`; `typf info --font FILE [--face-index N]` prints units-per-em, axes, outline flavour, `fpgm`/`prep`/
  `cvt` sizes and the number of instructed glyphs.
- `typf-fontdb`: `TypfFontFace::font_ref()` (face-index aware `read-fonts`
  `FontRef`), `outline_glyphs()` (skrifa outline collection) and
  `location(&[(tag, value)])` (normalised, `avar`-applied skrifa `Location`),
  so downstream code can use `read-fonts`/`skrifa` directly on a loaded face.

### Changed

- `read-fonts` and `skrifa` are workspace dependencies; the skia, zeno and
  export-svg crates now inherit them instead of pinning their own versions.

### Fixed

- SVG path builders no longer swallow formatting errors: `typf-export-svg` and
  `typf-render-svg` capture the first `write!` error and propagate it as a
  `Result` (`ExportError::WriteFailed` / `RenderError::PathBuildingFailed`)
  instead of discarding it with `let _ = write!(...)`.
- Stale test-fixture paths that resolved *outside* the repository, so every
  font-dependent test silently skipped (or, for the CLI smoke tests, hard
  panicked). Fixed in `main/tests/{visual_regression,baseline_consistency, color_font_regression,integration_test}.rs`, `fontdb/tests/lib.rs`, and the
  CLI test helpers. The 21 SSIM visual-regression tests now actually execute.
- CLI smoke tests now locate the binary via `CARGO_BIN_EXE_typf` instead of a
  hand-rolled `target/debug/typf` path (which assumed a `crates/<name>` layout
  and resolved outside the repo).
- Flaky `cli_smoke` temp-file paths: file names now include a monotonic counter,
  preventing same-nanosecond collisions under the parallel test runner that
  intermittently failed `test_batch_invalid_json_fails`.
- Pre-existing clippy errors surfaced by `cargo clippy --all-targets`:
  `unnecessary_sort_by` in `typf-render-opixa` (`edge.rs`) and a `missing_docs`
  error on `TinySkiaColorPainter::new` in `typf-render-color`.

### Changed

- `typf-render-opixa` SIMD: removed the half-wired aarch64 `blend_over_neon`
  placeholder that loaded NEON vectors and then silently fell back to scalar.
  `blend_over` now dispatches aarch64 directly to the scalar blend, producing
  bit-identical output until a real, validated NEON kernel lands.
- Cache documentation: the vestigial `MultiLevelCache` / `l1_*` / `l2_*` naming
  is now documented in-code as historical — there is a single Moka TinyLFU cache
  underneath; the names are retained only for API compatibility.

### Removed

- Dead CLI modules `cli/src/batch.rs`, `cli/src/jsonl.rs`, and `cli/src/repl.rs`
  (unreachable legacy code), along with the now-unused `repl` cargo feature and
  its `rustyline`/`colored` optional dependencies.

### Added

- `typf info` now prints the full 5 shapers × 7 renderers = 35 backend
  combination matrix plus the single-pass linra backends, independent of
  compiled features (covered by a new `cli_smoke` test).
- Visual-regression fixture gate: a Rust test
  (`test_ssim_fixtures_present_*`) and a CI step that fail loudly if the SSIM
  baseline fonts are missing, instead of letting all 21 SSIM tests skip silently.

### Documentation

- New `src_docs/27-caching.md` (Moka TinyLFU caching strategy) and
  `src_docs/28-gpu-vs-cpu-vello.md` (GPU `vello` vs CPU `vello-cpu`), wired into
  `zensical.toml` navigation.
- `CONTRIBUTING.md`: documented the `./test.sh --quick` path for contributors
  without a full GPU backend.
- `backends/typf-render-vello`: per-function comments noting that COLR v1, the
  SVG glyph table, and bitmap strikes are unsupported (outline-only).
- `core/src/pipeline.rs`: note that the single-pass `LinraRenderer` backends
  bypass `Pipeline` entirely.
- README: corrected the stale `v5.0.2` version in the title/status to `v5.0.20`.

## [5.0.2] - 2025-12-16

### Added

- Stage 4 (Shaping) C-ABI contract: `PositionedGlyphC`, `ShapingResultC`, `GlyphIterator` for zero-copy consumers
- Stage 5 (Rendering) geometry output: `PathOp`, `GlyphPath`, `GeometryData` for GPU pipelines
- Stage 5 mesh ABI: `Vertex2D`, `VertexUV`, `VertexColor`, `RenderMesh` for wgpu integration
- Python FFI `ShapedGlyphs` class with `for_cairo()`, iteration, and bulk access methods
- Python FFI `PathOp` and `GlyphPath` types for vector path primitives
- Visual regression testing with SSIM (21 tests covering all renderer pairs)
- `external_layout_integration.rs` example for cosmic-text/parley integration
- `wgpu_mesh_upload.rs` example for zero-copy GPU buffer patterns
- Vello-GPU platform support documentation (`src_docs/26-vello-gpu-platform-support.md`)
- API stability markers in REVIEW.md

### Changed

- Test count increased from 449 to 490 (including visual regression suite)

### Documentation

- Added WASM/WebGPU constraints to `src_docs/21-webassembly-integration.md`
- Documented SDF as out-of-scope for v5.x with rationale

______________________________________________________________________

## [5.0.1] - 2025-12-16

### Fixed

- Cache test stabilization using `cache_config::scoped_caching_enabled()` to prevent test interference
- Bitmap PNG decoding for indexed/paletted PNGs in bitmap glyphs (sbix/CBDT/EBDT)
- Flaky cache tests in typf-shape-icu-hb and typf-shape-hr backends
- Unused import warnings in SVG examples
- Dead code warnings in test helpers

### Added

- `color_palette` field to `LinraRenderParams` for CPAL palette index specification
- Zero-copy font bytes access via `FontRef::data_shared()` for performance optimization
- Font metrics API with `FontRef::metrics()` and standard `FontMetrics` type
- Vello GPU color font warnings when selecting unsupported glyph sources
- SVG exporter placeholder fallback for bitmap-only glyphs
- Cross-renderer baseline consistency tests
- Indexed/paletted PNG decoding support in `typf-render-color`
- `DEPENDENCIES.md` documenting major external dependencies and rationale

### Changed

- Standardized baseline computation across all renderers (Opixa/Skia/Zeno/Vello/Vello-CPU/CoreGraphics)
- Improved cache architecture with Moka TinyLFU replacing custom L1/L2 caches
- Enhanced bitmap glyph handling with centralized decoding in `typf-render-color`
- Optimized Vello renderers to use shared font bytes when available
- Updated planning documentation structure (TASKS.md index + PLANSTEPS/ directory)

### Performance

- Zero-copy font data access reduces memory allocations in Vello renderers
- Improved caching efficiency with TinyLFU admission policies
- Better baseline consistency reduces visual artifacts across renderer backends

### Documentation

- Created comprehensive QUICKSTART.md with caching, variable fonts, and color font examples
- Added DEPENDENCIES.md documenting project dependencies
- Expanded caching documentation in README.md
- Reorganized planning documents into PLANSTEPS/ structure

______________________________________________________________________

## [2.4.5] - 2025-12-02

### Fixed

- Memory leak issues in FontDatabase with path-based deduplication (Issue #450)
- Backend detection mismatches in Rust CLI for macOS CoreText/CoreGraphics
- Feature flag inconsistencies between CLI and actual backend packages
- Test script font dictionary keys in benchmark suite

### Added

- Comprehensive test coverage for typf-core with new test suite
- Property-based tests for typf-unicode module
- Glyph cache optimizations in opixa renderer
- TASKS.md for structured development planning

### Changed

- Updated rendering pipeline for improved performance across all backends
- Enhanced shaping cache implementation in typf-core
- Improved linra integration for native rendering on macOS/Windows
- Updated documentation structure and working files

## [Unreleased]

## [5.1.0] - 2026-10-15

### Release packaging

- Align all 27 workspace packages and internal dependency requirements at 5.1.0.
- Publish the Python distribution as `typf`, retaining `typfpy` imports and CLI compatibility; add the `typf` console command.
- Require standard CPython 3.11+, classify through 3.14, and build `cp311-abi3` wheels.
- Replace ignored Vello checkout dependencies with published Vello 0.0.4 crates and matching wgpu 26; preserve GPU and CPU renderers.
- Correct the declared Rust minimum to 1.86, required by published Vello dependencies.
- Validate checked-in versions before releases; publish every workspace crate in dependency order and stop on upload failures.
- Build wheels and sdist from `bindings/py`, with explicit manual build-only execution that needs no registry secrets.
- Exclude private agent notes and coordination files from distributions, remap compiler source paths, repair native dependencies, and audit payloads and macOS deployment targets.
- Force bundled static HarfBuzz in release builds to avoid raising the macOS floor through locally installed libraries.
- Align the root and binding Python build metadata and document the supported installation names.

### Verification

- Workspace tests and clippy with all targets pass on the local macOS host; formatting passes after normalizing existing hinting/fontdb formatting.
- Static HarfBuzz ABI3 wheel passes all 28 Python tests on each of CPython 3.11, 3.12, 3.13 and 3.14, plus real-font CPU rendering and a Vello GPU smoke.
- Full-feature Rust workspace: 556 passed, 18 ignored; all-target/all-feature clippy passes. Wheel and sdist pass payload and metadata audits; all 27 crate payload lists exclude private notes.
- Multi-platform CI artifacts remain subject to controller verification before publication.

### Fixed

- Fixed doc comment for `get_max_bitmap_height()` in `crates/typf-core/src/lib.rs` to reflect the actual default value of 16384 pixels.

### Maintenance (2026-02-11)

- `typf render` now rejects ambiguous multi-source text input combinations (positional text + `--text` + `--text-file`) with explicit guidance
- Render CLI text ingestion for `--text-file` and stdin now uses a capped read path (`MAX_TEXT_CONTENT_BYTES=1_000_000`) to prevent over-limit reads before full allocation
- `typf render` backend parsing now normalizes `--shaper` and `--renderer` tokens (trim + case-insensitive + blank→`auto`) for parity with batch backend normalization
- Added repo-root `./test.sh` wrapper as the canonical test entrypoint
- Updated `scripts/test.sh` formatting check to use `cargo fmt --check` (compatible with current vendored Vello layout)
- Updated CI lint workflow formatting check to use `cargo fmt --check` for parity with local verification
- `typf render` now enforces a 1,000,000-byte text input cap across positional/`--text` (after Unicode escape decoding), `--text-file`, and stdin sources
- `typf render` now normalizes `--language` hints (`trim`, blank→unset) and validates/canonicalizes `--script` hints as 4-letter ASCII ISO 15924 tags (`auto`/blank→unset, titlecase canonical form)
- `typf render` now validates `--language` as BCP 47 and canonicalizes valid tags (for example, `en-us` → `en-US`)
- JSONL `text.script` parsing now mirrors render CLI normalization/validation rules and emits explicit `Invalid text.script` diagnostics for invalid tags
- JSONL `text.language` parsing now validates BCP 47 syntax/casing and emits explicit `Invalid text.language` diagnostics
- `typf batch` per-job `language` parsing now validates BCP 47 syntax/casing and emits explicit `Invalid batch language tag` diagnostics
- JSONL batch jobs now run in parallel via Rayon while preserving output order
- JSONL `text.features` is now parsed/validated and passed into shaping params
- JSONL `JobSpec` now accepts canonical `version` with legacy `_version` alias
- JSONL parallel batch processing now uses direct indexed `collect()` (removed redundant index/sort pass)
- JSONL OpenType feature tags now reject non-printable/non-conforming bytes (`0x20..0x7E` required)
- JSONL parallel ordering coverage now includes a high-cardinality deterministic-order regression test
- Python export tests now assert `render_simple()` deprecation warnings explicitly (warning-clean runs)
- JSONL batch mode now rejects unsupported API versions and enforces major `2.x`
- JSONL batch mode now validates `text.direction` values and reports invalid tokens explicitly
- `typf render` feature parsing now validates OpenType tags as exactly four printable ASCII characters
- `typf render` feature parsing now accepts mixed comma/tab/newline separators
- `typf render` variation axis parsing now accepts mixed comma/tab/newline separators
- `typf render --glyph-source` list parsing now accepts mixed comma/tab/newline separators
- `typf batch` now validates that `--pattern` includes the `{}` placeholder
- `typf batch` now rejects unsafe job `output` paths (`..`, absolute paths, missing file name) to keep writes inside `--output`
- `typf batch` now rejects unsupported per-job output formats instead of silently defaulting to PNG
- `typf batch` JSON parsing now rejects unknown fields via strict `deny_unknown_fields`
- `typf render --instance` now rejects unsupported named-instance tokens and requires `axis=value` or `axis:value` syntax
- `typf render --instance` now validates axis tags as printable ASCII 4-byte tags and canonicalizes duplicate axes deterministically
- JSONL now validates `rendering.encoding` (`base64|plain`) and validates/sorts `font.instance.variations` axis settings before shaping
- CLI variation axis-tag validation now reports non-ASCII violations before length errors for deterministic diagnostics
- JSONL axis-tag validation for `font.instance.variations` now mirrors CLI ordering (ASCII-range check before length check)
- JSONL `text.features` parsing now accepts mixed comma/tab/newline separators (parity with render CLI parser)
- `typf-core` shaping parameter validation now rejects non-finite font sizes (`NaN`, `+/-inf`) before positive/range checks
- `typf batch` per-job output format parsing now supports `png1`, `png4`, and `png8` (matching CLI format enum)
- JSONL `rendering.encoding` parsing now accepts case-insensitive `base64|plain` values with surrounding whitespace
- `typf render` feature-tag validation now checks printable-ASCII byte range before length checks for deterministic multibyte diagnostics
- JSONL feature-tag validation now mirrors render CLI ordering (ASCII-range check before length check)
- Added multibyte non-ASCII feature-tag regression tests for both render CLI and JSONL parsers
- JSONL `font.instance.variations` validation now sorts axis tags before validation so diagnostics are deterministic across runs
- JSONL `version` and `text.direction` parsing now trims surrounding whitespace (blank direction defaults to LTR)
- JSONL job processing now rejects non-finite `font.size` values before shaping and reports explicit `font.size` validation errors
- Added JSONL regression tests for whitespace-normalized direction/version parsing, deterministic invalid-axis diagnostics, and non-finite/non-positive `font.size` rejection
- Render CLI and JSONL feature parsers now resolve duplicate OpenType feature tags deterministically (`last value wins`) with regression coverage
- JSONL spec-version validation now rejects malformed versions with explicit diagnostics (empty version, non-numeric minor, extra segments)
- `scripts/test.sh` now fails when Python lint/tests fail (when executed), so verification status reflects actual outcomes
- `typf render` direction parsing now trims whitespace and accepts case-insensitive direction tokens (`auto|ltr|rtl|ttb|btt`)
- `typf render` font-size parsing now trims whitespace and accepts case-insensitive `em`
- `typf batch` output-pattern validation now trims input, rejects blank values, and enforces exactly one `{}` placeholder
- `typf batch` per-job output paths now trim surrounding whitespace and reject blank `output` filenames
- JSONL `rendering.format` parsing now trims/canonicalizes case, validates supported values (`ppm|pgm|pbm|metrics`), and emits canonical lowercase format values in success payloads
- JSONL `rendering.format` now rejects blank/whitespace-only values with an explicit validation error
- JSONL batch execution now rejects blank/whitespace-padded `job.id` values and rejects duplicate `job.id` values before processing
- JSONL job processing now rejects zero `rendering.width`/`rendering.height` values with explicit validation errors
- `typf batch` now trims and validates per-job `font` path values, rejecting blank inputs early
- `typf batch` now normalizes per-job `shaper`/`renderer` tokens (trim + lowercase + blank-default behavior) before dispatching to render
- JSONL `font.size` validation now delegates to `typf-core::ShapingParams::validate()` (removed duplicate JSONL-side finite check)
- Added core shaping-parameter regression coverage for `NaN`/`+/-inf`, positive finite values, and max-size overflow behavior
- Rust CLI Unicode escape decoding now supports UTF-16 surrogate pairs in `\uXXXX\uXXXX` sequences
- Rust and Python CLI Unicode decoders now preserve malformed `\u` escapes verbatim instead of consuming characters
- Added cross-language regression tests for `\uXXXX`, `\u{...}`, surrogate-pair decoding, and malformed escape preservation
- Rust and Python CLI Unicode decoders now support 8-digit uppercase escapes (`\UXXXXXXXX`) with malformed `\U` literals preserved verbatim
- JSONL stream parse/validation failures now include source line numbers and emit line-aware synthetic IDs for diagnostics
- JSONL stream execution failures now preserve job IDs while prefixing error messages with source line numbers
- JSONL stream validation now rejects duplicate `job.id` values across lines with explicit line-aware diagnostics
- `typf render` color parsing now accepts trimmed shorthand hex inputs (`RGB`/`RGBA`) in addition to full hex forms
- `typf render` font-size parse errors now include the invalid token and expected syntax (`number` or `em`)
- Python CLI `parse_color()` now accepts trimmed shorthand hex inputs (`RGB`/`RGBA`) for parity with Rust CLI behavior
- JSONL job processing now uses `TypfFontFace::from_file_index()` for font loading instead of a placeholder font shim
- JSONL job processing now respects `font.source.face_index` and reports load failures with explicit `face_index=<n>` context
- `typf render` now honors `--face-index` by loading fonts with `TypfFontFace::from_file_index(...)`
- `typf render` font-load failures now include contextual `face_index=<n>` details
- JSONL shaping now normalizes optional `text.language` and `text.script` hints (trim + blank to `None`) before dispatch
- Added JSONL regression tests for face-index loading behavior and text-hint normalization
- Added Python CLI regression coverage for shorthand/trimmed color parsing (`bindings/python/tests/test_cli_color_parsing.py`)
- `typf render --glyph-source` now trims `prefer=`/`deny=` key+list whitespace and rejects blank source lists
- JSONL batch validation now enforces an upper bound of 10,000 jobs and rejects oversized payloads early
- JSONL job processing now enforces a `text.content` size limit of 1,000,000 bytes before shaping
- JSONL stream duplicate-ID diagnostics now report both current and first-seen line numbers, and stream unique-ID tracking is now capped at 100,000 IDs
- `typf render` and linra mode now validate `--color-palette` as a strict 16-bit index (`0..=65535`) and reject overflow values instead of silently truncating
- Render CLI and JSONL job processing now enforce a max source-font file size (`MAX_FONT_FILE_BYTES=104857600`) before font parsing
- Structured JSONL batch mode now enforces a bounded read cap (`MAX_JSONL_BATCH_INPUT_BYTES=33554432`) before deserialization and reports explicit size-limit errors
- Added regression tests for palette overflow validation, oversized font-source files, and bounded JSONL batch reads
- Added shared ISO 15924 script-tag normalization utility (`crates/typf-cli/src/script.rs`) and wired both render CLI and JSONL parsing to it for parity
- Added shared text-size limit helper (`validate_text_size_limit`) and shared limit constant (`MAX_TEXT_CONTENT_BYTES`) in `crates/typf-cli/src/limits.rs`
- Added boundary regression coverage for text-size validation (exact-limit accept + over-limit reject) across shared limits, render CLI, and JSONL
- Added missing `this_file` markers for all `crates/typf-cli/src/*.rs` and `crates/typf-cli/src/commands/*.rs` sources

### Added

- **Color Glyph Renderer**: New `typf-render-color` crate for emoji and color fonts
  - COLR v0/v1 support with full gradient rendering (linear, radial)
  - SVG table glyph rendering via resvg (gzip decompression included)
  - Bitmap glyph support (sbix, CBDT/CBLC) with size selection
  - Unified `render_glyph()` API that auto-selects best rendering method
  - 31 tests covering all color font formats
  - Feature flags: `colr` (default), `svg`, `bitmap`
- **Glyph Source Preferences**: `typf-core` now exposes `GlyphSourcePreference` (ordered allowlist + deny set) with default outline-first order and CLI flag `--glyph-source prefer=...|deny=...`; includes parsing tests for Rust CLI and core. Renderers (opixa/skia/zeno/svg) now honor prefer/deny lists and SVG/CLI integration tests cover outline-first vs. color-preferred paths.
- **SVG Renderer Backend**: New `typf-render-svg` crate as a proper Renderer
  - Implements `Renderer` trait returning `RenderOutput::Vector`
  - Extracts glyph outlines from fonts using skrifa
  - Produces scalable vector graphics with perfect path data
  - Available via `--renderer svg` or `--format svg` in CLI
- **Skia/Zeno SVG Modes**: Added `RenderMode` on `RenderParams` with SVG output path support in Skia and Zeno renderers (delegates to the SVG renderer) so `--renderer skia|zeno --format svg` now emits vector output.
- **Linra Integration**: Exposed single-pass shaping+rendering (linra) to Rust and Python CLIs
  - New `--renderer linra-mac` and `--renderer linra-win` options in Rust CLI
  - New `TypfLinra` class in Python bindings with `render_text()` method
  - `__linra_available__` module attribute for feature detection
  - Updated `info` command to display available linra renderers
- **Python Variable Fonts**: `Typf.render_text` and `TypfLinra.render_text` now accept a `variations` dict for axis control (e.g., `{"wght": 700, "wdth": 100}`) to render variable font instances.
- **Linra as Default**: Auto-selects linra when available for bitmap output
  - Falls back gracefully to traditional pipeline for SVG output
  - Warning message when linra requested with SVG (uses system shaper instead)
- **PNG Export**: Added `PngExporter` to CLI render command (replaces PGM placeholder)
- **Variable Font Instance Parsing**: New `--instance` flag for axis variations
  - Supports formats: `wght=700,wdth=100` and `wght:700 wdth:100`
  - Connected to both traditional and linra rendering pipelines
- **HarfBuzz as Default**: Changed default features to include `shaping-hb` for CLI
- **SVG Color Embedding**: SVG renderer now detects COLR/SVG/bitmap glyphs via `typf-render-color`, embeds CPAL-aware PNGs (gradients preserved), and adds palette regression tests using Abelone COLRv1.

### Fixed

- **Memory Leak in FontDatabase** (Critical - Issue #450)
  - Added path-based deduplication to prevent duplicate font loading
  - New `path_cache: HashMap<PathBuf, Arc<Font>>` tracks loaded fonts by path
  - Canonicalized paths ensure reliable deduplication
  - Added `clear()` method to reset database state
  - Added `font_count()` method for diagnostics
  - Impact: Prevents unbounded memory growth when same font is loaded repeatedly
- **Rust CLI Direction + SVG**: Rewired `typf-cli` to depend on `typf-unicode`, restored `resolve_direction` auto-bidi detection, and added SVG exporter passthrough so `typf render -O svg` succeeds again.

### Added

- **Backend Documentation**: Comprehensive comparison tables for shapers, renderers, and export formats in README.md
- **Quickstart Example**: New `examples/quickstart_backends.rs` demonstrating all major backend combinations with conditional compilation
- **Cargo Integration**: Registered quickstart_backends example in Cargo.toml for easy execution

### Fixed

- **macOS Backend Detection**: Both `typf` and `typfpy` CLIs now correctly report macOS-native backends (CoreText shaper, CoreGraphics renderer) in `info` command output
- **Rust CLI Feature Flags**: Fixed mismatch between feature flag names (`shaping-mac`/`render-mac`) and actual backend packages (`typf-shape-ct`/`typf-render-cg`)
- **Python CLI Dynamic Detection**: Replaced hardcoded backend lists with dynamic probing of available backends
- **Test Script Font Keys**: Fixed KeyError in benchmark script by correcting font dictionary keys ("kalnia" → "kalniav", "notoarabic" → "notoara", "notosans" → "notosan")
- **Documentation**: Fixed duplicate heading in WORK.md

### Improved

- **Platform-Aware Builds**: Enhanced build.sh with platform-specific feature selection for macOS backends
- **Backend Aliases**: Added support for mac/ct/cg aliases in CLI backend selection
- **Documentation Structure**: Better organization of backend comparison information

## [2.0.0] - 2025-11-21

**Major Release**: Complete rewrite with modular architecture and multiple backend support.

### Added

**Core Architecture**

- Six-stage pipeline: Input → Unicode → Font → Unicode → Font → Shaping → Rendering → Export
- Trait-based backends with selective compilation via Cargo features
- Builder pattern with comprehensive error handling
- Multi-level caching system (L1 glyph cache, font database)

**Shaping Backends** (4)

- `NoneShaper` - Simple LTR advancement
- `HarfBuzz` - Complex scripts (Arabic, Devanagari, Hebrew, Thai, CJK)
- `ICU-HarfBuzz` - Unicode normalization + HarfBuzz
- `CoreText` - Native macOS shaping with caching

**Rendering Backends** (5)

- `Opixa` - Pure Rust rasterization with SIMD
- `Skia` - Anti-aliased rendering via tiny-skia
- `Zeno` - Pure Rust 2D rasterization with 256x anti-aliasing
- `CoreGraphics` - Native macOS rendering
- `JSON` - HarfBuzz-compatible shaping data export

**Export Formats**

- Bitmap: PNG, PNM (PPM/PGM/PBM) with alpha
- Vector: SVG with glyph paths
- Data: JSON with shaping metrics and glyph info

**Command-Line Interface**

- Rust CLI: Clap v4 with subcommands (`info`, `render`, `batch`)
- Python CLI: Click v8 with identical feature parity
- 30+ command-line options for full pipeline control
- Unicode escape sequences, color parsing, font feature specs

**Language Bindings**

- Python: PyO3 bindings with maturin packaging
- Rust: Full API with feature-gated backends
- Cross-platform wheel support (Linux, macOS, Windows)

**Performance**

- SIMD blending: 12.5 GB/s (AVX2), 8.4 GB/s (SSE4.1)
- Shaping: ~5µs/100 chars (None), ~45µs/100 chars (HarfBuzz + Arabic)
- L1 cache: ~40ns, Glyph rasterization: ~0.8µs/glyph at 16px
- Binary: ~500KB (minimal build, stripped)

**Platform Support**

- Linux (x86_64, aarch64)
- macOS (x86_64, Apple Silicon)
- Windows (x86_64)
- WASM (basic)

**Testing & Quality**

- 446 tests passing (206 unit + 240 integration)
- Property-based testing with proptest
- Golden snapshot tests for regression detection
- Fuzz testing infrastructure
- 100% success rate across 20 backend combinations
- All outputs verified (JSON, PNG, SVG)

**Documentation**

- `README.md` - Updated with v2.0 CLI syntax
- `CLI_MIGRATION.md` - Complete v1.x to v2.0 migration guide
- `RELEASE_NOTES_v2.0.0.md` - Comprehensive release documentation
- `RELEASE_CHECKLIST.md` - Publishing procedures
- `FEATURES.md` - Feature matrix
- Complete API documentation

### Changed

- **CLI**: Migrated from manual parsing to Clap v4 (Rust) and Fire to Click v8 (Python)
- **Performance**: 71% reduction in compiler warnings (24 → 7)
- **Build system**: Clean compilation with selective feature gating

### Fixed

- **Rendering**: Fixed baseline positioning (BASELINE_RATIO 0.75)
- **Rendering**: Fixed Y-coordinate collapse in Zeno renderer
- **Rendering**: Fixed descender cropping in Opixa, Skia, Zeno
- **Build**: Removed dead code warnings in legacy REPL/batch modules

## [Future Roadmap]

### v2.1 (Planned)

- Windows DirectWrite shaping
- WOFF, WOFF2 font support
- Better variable font controls

### v2.2 (Planned)

- Advanced text layout (justification, hyphenation)
- Color font support (COLR, CBDT, SBIX)
- Mobile performance optimizations

### v3.0 (Future)

- WebGPU rendering
- Advanced typography (floating anchors, GPOS/GSUB extensions)
- Plugin system for custom shapers/renderers

______________________________________________________________________

*81 development rounds completed over multiple months. Full backend matrix verification. Production-ready with comprehensive testing and documentation.*
