# Development Status — v0.7.13

> **Not a public release yet.**  
> **Latest public release:** v0.7.12  
> **Current date of this status page:** 18 September 2026

v0.7.13 is the private/current development line used for architectural modularization, data-lifecycle cleanup, performance work, and security hardening.

## Completed major work

### Modularization stages 1–9

Stages 1–9 and the complete modularization campaign are closed after their accepted automated gates.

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

- schema 24 as the current migration invariant, with only exact-green v23 eligible for the controlled v23 → v24 upgrade;
- explicit Tauri command/ACL manifest checks;
- native attachment selection + import;
- provider/endpoint-bound native credential authorization;
- removal of generic plugin SQL select/execute from the production WebView path;
- closed registry of named writes;
- native SQLite read-only query channel;
- native snapshot/restore safety and controlled purge.

### Viewer Learning

The private v0.7.13 line adds a Field Guide distinct from Viewer Notes:

- Locked Core Identity and Locked Base Vocabulary remain fixed;
- the current Field Guide is a separate optional trainable layer;
- only Training can create Field Guide or Viewer Notes versions;
- the durable order is Viewer Review → Field Guide Update → Viewer Notes Reflection;
- ordinary Research uses independent Notes OFF/CURRENT and Field Guide OFF/CURRENT frozen controls;
- Prompt Research can compare manual variants or selected immutable Field Guide history.

## Database compatibility epoch

Public/legacy schema 1–20 databases are not silently migrated into this substantially changed private development line. The application classifies them before `Database.load()` and offers a preservation/start-fresh path. Interrupted current-epoch initialization is distinguished from a genuine legacy database. Exact compatible green v23 may upgrade to v24.

## Continuing release gate

The modularization plan is closed. This does not turn v0.7.13 into a public release and does not waive runtime validation for later patches.

A real desktop runtime smoke is still required, covering:

- application startup on schema 24;
- exact-green v23 → v24 upgrade and legacy compatibility-epoch behavior;
- lazy routes;
- normal reads/writes;
- Training;
- RV Sessions;
- provider and credential routing;
- attachment import;
- backup/restore with safety backup;
- controlled purge;
- Viewer Notes and Field Guide Training/Research flows.

Until that passes, describe v0.7.13 as a development baseline/candidate, not as the latest public release.