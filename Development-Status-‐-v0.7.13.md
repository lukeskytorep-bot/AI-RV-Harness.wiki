# Development Status - v0.7.13

> **Not a public release yet.**  
> **Latest public release:** v0.7.12  
> **Current date of this status page:** 12 September 2026

v0.7.13 is the private/current development line used for architectural modularization, data-lifecycle cleanup, performance work, and security hardening.

## Completed major work

### Modularization stages 1–8

Stages 1–8 are complete.

The accepted Stage 8 baseline passed independent audit and full GitHub Actions, including frontend and Rust/Tauri/Clippy gates.

Stage 8 adds automated architecture-boundary enforcement. Its accepted audit found:

- 198 production TS/TSX files analyzed;
- 471 internal runtime edges;
- 0 runtime cycles;
- 0 private cross-feature imports;
- 0 prohibited domain dependencies;
- 0 architecture allowlist exceptions.

### UX-DATA campaign

UX-DATA-0–9 is complete.

Important product/data outcomes include:

- flat Conversations (Thread removed as product level);
- automatic first Workspace for new Profiles;
- broader Archive/Restore lifecycle;
- immutable Viewer Notes source snapshots;
- Deletion Preview and controlled purge;
- compatibility gate protecting the UX-DATA results.

### Rust providers

Provider Rust code is split into clearer internal modules while preserving provider behavior.

### Performance

Selected heavy routes use route-level lazy loading. Research, Settings, and AI Center/Monitor are loaded lazily; core daily-use routes remain eager.

### Security IPC hardening

Completed automated-gate work includes:

- migration 23 as the current migration invariant;
- explicit Tauri command/ACL manifest checks;
- native attachment selection + import;
- provider/endpoint-bound native credential authorization;
- removal of generic plugin SQL select/execute from the production WebView path;
- closed registry of named writes;
- native SQLite read-only query channel;
- native snapshot/restore safety and controlled purge.

## Current Stage 9

Stage 9 is the final modularization validation/documentation stage.

The pre-runtime audit has passed:

- Stages 1–8 confirmed complete;
- architecture boundaries rechecked;
- Stage 8 documentation synchronized;
- fresh migration through 23 checked;
- representative legacy v20 → v23 migration checked;
- foreign-key/integrity checks passed.

The Stage 9 candidate changes documentation only; runtime code remains the accepted Stage 8 code.

## Remaining final gate

The full modularization plan is **not yet closed**.

A real desktop runtime smoke is still required, covering:

- application startup on a migration-23 database;
- lazy routes;
- normal reads/writes;
- Training;
- RV Sessions;
- provider and credential routing;
- attachment import;
- backup/restore with safety backup;
- controlled purge;
- Viewer Notes.

Until that passes, describe v0.7.13 as a development baseline/candidate, not as the latest public release.
