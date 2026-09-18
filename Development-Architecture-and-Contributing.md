# Development Architecture and Contributing

> **Current development line:** v0.7.13  
> **Architecture style:** modular monolith

## Architecture direction

AI RV Harness remains one repository, one Tauri desktop application, and one release process.

The project deliberately does **not** split into microservices or a large number of independent packages.

Primary layers include:

- feature/UI modules;
- application orchestration;
- domain rules and types;
- storage contracts and adapters;
- provider transport/adapters;
- native Tauri/Rust infrastructure.

## Feature modules

Major user-facing areas have explicit feature modules, including:

- Home;
- Settings;
- Profiles;
- Targets;
- AI Center;
- Research;
- Training;
- Workspaces;
- Conversations;
- Judge;
- Monitor;
- RV Sessions.

Cross-feature consumers should use public feature entry points rather than private deep imports.

## Persistence

A stable `AppRepository` compatibility facade remains the public application boundary while internal storage is split by domain.

Dedicated contracts/adapters exist for major persistence areas such as Profiles, Targets, Settings/models, Workspaces/Conversations, Sessions, Training, AI Center, Monitor, Judge, Research, and export auditing.

SQLite and browser implementations share contract tests where equivalent behavior is required.

## Providers

TypeScript owns logical request execution and retry policy. Rust owns native provider transport and provider-specific request/response adaptation.

The Rust provider code is internally divided into adapters, request builders, response parsers, reasoning normalization, transport, and tests.

## Architecture verification

`npm run verify:architecture` enforces selected module boundaries. The gate is also wired into CI and native release workflows.

Other important gates include:

```bash
npm ci
npm run verify:source
npm run verify:ux-data
npm run verify:architecture
npm test
npm run typecheck
npm run build
```

Rust/Tauri tests and Clippy are also required by the project's CI/release workflows.

## Source integrity

`verify:source` checks source/package invariants, including known filename/Unicode hazards and native include-path integrity.

`verify:ux-data` protects compatibility outcomes from the UX-DATA campaign and Viewer Learning, including flat Conversations, lifecycle behavior, Viewer Notes source preservation, controlled purge, schema 24 markers and the exact-green-v23 upgrade fixture.

## Database migrations

The current development chain is migrations `001–024`. Migration 024 adds Viewer Field Guide persistence. Only the exact accepted green schema 23 boundary follows the controlled v23 → v24 path; legacy public databases are handled by the compatibility epoch gate before plugin migration.

Do not edit historical migration semantics casually. New migration behavior must preserve old-database compatibility and be covered by native migration tests.

## Contribution rule of thumb

Prefer small, independently testable changes.

Do not combine:

- architecture refactoring;
- new product behavior;
- UI redesign;
- migration/schema changes;
- protocol changes

unless the combination is explicitly planned and reviewed.

## Protected behavior

Changes should preserve, unless intentionally redesigned:

- blind boundary;
- sealed evidence;
- Reveal ordering;
- Resume semantics;
- Judge allowlist and score freezing;
- Research Lock / unblinding order;
- Viewer Notes Training-only update rule;
- Field Guide Training-only update rule and Viewer Review → Field Guide Update → Viewer Notes Reflection order;
- provider retry ownership;
- historical database compatibility.

## Architecture references in the repository

The source repository contains:

- `docs/architecture/CODE_MAP.md`
- `docs/architecture/MODULE_BOUNDARIES.md`
- architecture ADRs
- Stage reports under `docs/reports/`

Those checked-in documents are the detailed engineering source of truth. The Wiki should explain the architecture, not duplicate every implementation report.