# Pitwall multi-package refactor plan

## Goal
Split the current `pitwall` crate into a small workspace of layered crates with clear responsibilities, so parsing/model code can evolve independently from transport/provider logic and from the high-level convenience API.

This plan is designed to be implemented phase-by-phase, with each phase ending in a working, releasable state.

---

## Proposed target package layout

### 1) `pitwall-model`
**Responsibility:** shared data structures and low-level parsing primitives.

Includes:
- `src/types/*` (frame values, schema/value types, update-rate types)
- `src/schema/*` (session info and variable metadata structures/parsing)
- IBT and live raw parsing primitives that are strictly data-oriented:
  - `src/ibt/format.rs`
  - parsing helpers currently in `src/yaml_utils.rs`
- trait-free (or minimal-trait) domain model that other crates consume.

### 2) `pitwall-source`
**Responsibility:** data access, providers, streaming, and transport-specific mechanics.

Includes:
- `src/provider.rs`
- `src/providers/*`
- `src/connection/*`
- `src/stream/*`
- `src/windows/*` (behind `cfg(windows)`)
- `src/driver.rs`
- IBT reader runtime behavior (`src/ibt/reader.rs`) as a source implementation.

Depends on: `pitwall-model`.

### 3) `pitwall-adapter`
**Responsibility:** typed frame adaptation and validation glue between source data and user structs.

Includes:
- `src/adapters/*`
- `src/dynamic_frame.rs`
- macro-facing traits currently re-exported through `pitwall`.

Depends on: `pitwall-model` and (if required) small source-facing traits from `pitwall-source`.

### 4) `pitwall` (facade)
**Responsibility:** convenience API and stable public entrypoint (`Pitwall::connect/open`), re-exports, feature coordination.

Includes:
- current top-level `Pitwall` type and user-facing docs.
- re-export of key types from model/source/adapter.
- zero or minimal implementation details.

Depends on: `pitwall-model`, `pitwall-source`, `pitwall-adapter`, `pitwall-derive`.

> Optional later package: `pitwall-ingest` if IBT and live input mechanics become large enough to isolate from generic source APIs.

---

## Cross-cutting design rules (apply from Phase 0 onward)

- **Dependency direction:** `pitwall-model` <- `pitwall-source` <- `pitwall` and `pitwall-model` <- `pitwall-adapter` <- `pitwall`.
- **No cycles:** adapter code must not depend on concrete provider implementations.
- **Error boundaries:** keep crate-local error enums and map to facade errors at `pitwall` boundary.
- **Feature ownership:** windows-only features live in `pitwall-source`; derive integration remains in facade/adapters.
- **Public API continuity:** facade crate preserves current public API during migration via re-exports and type aliases where possible.

---

## Phase 0 — Workspace + lint/format foundation

**Outcome:** repository builds as a Cargo workspace with consistent linting/formatting policy across all packages.

### Tasks
1. Convert repository root to a Cargo workspace (`[workspace]`) and declare member crates:
   - `crates/pitwall`
   - `crates/pitwall-model`
   - `crates/pitwall-source`
   - `crates/pitwall-adapter`
   - keep `pitwall-derive` as-is or move under `crates/` for consistency.
2. Add shared lint configuration:
   - workspace-level Clippy rules (`clippy.toml` or `[workspace.lints]` if using recent Cargo).
   - rustc lint baseline (`warnings`, `missing_docs`, etc.) with pragmatic allow-list for migration.
3. Add shared formatting config:
   - root `rustfmt.toml`.
   - document formatting command in contributor docs.
4. Add CI matrix entries that run format/lint checks for all members.
5. Keep facade crate as the only user-facing crate published/documented during early phases.

### Exit criteria
- `cargo fmt --all --check` and `cargo clippy --workspace` can be run uniformly.
- Existing tests still target the facade crate entrypoints.

---

## Phase 1 — Extract data structures + strict parsing core (required)

**Outcome:** all model/schema definitions and strictly necessary raw parsing for live telemetry + IBT file format are in `pitwall-model`.

### Tasks
1. Create `pitwall-model` and move:
   - `src/types/*`
   - `src/schema/*`
   - `src/ibt/format.rs`
   - parsing helpers from `src/yaml_utils.rs` that are pure parsing logic.
2. Define stable module boundaries:
   - `pitwall_model::types`
   - `pitwall_model::schema`
   - `pitwall_model::ibt::format`
3. Remove runtime/provider concerns from moved code (no tokio/provider dependencies).
4. Update old imports in `pitwall` to consume `pitwall-model` re-exports.
5. Ensure serde/specta traits remain available where needed through feature-gated derives.

### Exit criteria
- Model crate can compile independently without transport/runtime dependencies.
- Facade crate still presents the same core data types publicly.

---

## Phase 2 — Extract data access/source layer

**Outcome:** all source/provider/stream/connection mechanics live in `pitwall-source`.

### Tasks
1. Move provider and connection runtime pieces to `pitwall-source`:
   - `provider.rs`, `providers/*`, `connection/*`, `stream/*`, `driver.rs`, windows transport modules.
2. Move IBT runtime reader (`ibt/reader.rs`) to source crate (it is a data source, not a pure model).
3. Define source interfaces around model types (schema/frame views, update cadence, replay control).
4. Keep platform gating (`cfg(windows)`) local to source crate.
5. Add facade-level adapter/wrapper types if needed to preserve existing constructor signatures.

### Exit criteria
- `pitwall-source` depends on `pitwall-model`, not vice versa.
- Facade constructors (`Pitwall::connect/open`) delegate to source crate with no behavior change.

---

## Phase 3 — Extract adapter layer

**Outcome:** typed frame adaptation/validation is isolated in `pitwall-adapter`.

### Tasks
1. Move:
   - `adapters/frame_adapter.rs`
   - `adapters/schema_provider.rs`
   - `adapters/validation.rs`
   - `dynamic_frame.rs`
2. Introduce a compact trait boundary (e.g., frame value lookup + schema lookup) so adapters do not require concrete provider types.
3. Align `pitwall-derive` macro output with new adapter crate paths.
4. Re-export adapter traits from facade for backward compatibility.

### Exit criteria
- derive-generated code compiles against adapter crate abstractions.
- no direct dependency from adapter crate to concrete source implementations.

---

## Phase 4 — Facade hardening and compatibility window

**Outcome:** `pitwall` is mostly orchestration/re-export, keeping API stable while internals are layered.

### Tasks
1. Reduce facade internals to:
   - constructors
   - type re-exports
   - compatibility shims/deprecations.
2. Keep current public paths valid with re-exports/type aliases.
3. Add deprecation notes for any path that must change in the next major release.
4. Consolidate crate-level docs with architecture diagram and “which crate to depend on” guidance.

### Exit criteria
- public API diffs are minimal and documented.
- downstream examples continue to compile with facade imports.

---

## Phase 5 — Test and benchmark redistribution

**Outcome:** tests validate each layer independently plus end-to-end behavior.

### Tasks
1. Move unit tests alongside owning crates:
   - parsing/model tests to `pitwall-model`
   - source/provider tests to `pitwall-source`
   - adapter behavior tests to `pitwall-adapter`.
2. Keep end-to-end integration tests in facade crate.
3. Re-scope benchmarks by concern (parsing vs adaptation vs stream latency).
4. Ensure windows-only tests are properly gated and cross-platform CI remains green.

### Exit criteria
- each crate has focused tests.
- workspace CI reports per-crate quality signals.

---

## Phase 6 — Publish/release strategy and cleanup

**Outcome:** versioned, consumable multi-crate ecosystem with clear responsibilities.

### Tasks
1. Decide publishability:
   - internal crates (`publish = false`) vs public crates.
2. Normalize crate metadata, docs links, feature docs, and README ownership.
3. Tag an incremental release preserving facade behavior first.
4. Optionally follow with a major release removing compatibility shims.

### Exit criteria
- crates have intentional visibility and semver strategy.
- consumers can upgrade with clear migration notes.

---

## Suggested implementation order inside each phase

For every phase, use a repeatable sequence:
1. Create crate skeleton + compile target.
2. Move modules without behavior edits.
3. Fix imports/re-exports.
4. Restore compilation.
5. Move/update tests.
6. Update docs and changelog notes.

This keeps each PR small and reversible.

---

## Risks and mitigations

- **Risk:** accidental API breakage during module moves.  
  **Mitigation:** facade re-exports + compile-fail tests for public paths.

- **Risk:** feature-flag drift across crates.  
  **Mitigation:** central feature matrix doc and workspace-level CI coverage.

- **Risk:** windows transport leaking into non-source crates.  
  **Mitigation:** enforce dependency direction and `cfg(windows)` confinement in `pitwall-source`.

- **Risk:** macro breakages after path changes.  
  **Mitigation:** add targeted derive integration tests during Phase 3.
