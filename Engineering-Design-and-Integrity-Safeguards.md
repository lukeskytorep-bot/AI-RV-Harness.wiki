# Engineering Design and Integrity Safeguards

> **Project:** AI RV Harness  
> **Public reference:** v0.7.12  
> **Current development reference:** v0.7.13 schema 24 / modularization Stages 1–9 completed  
> **Last reviewed:** 12 September 2026

This page summarizes the engineering boundaries that protect blind work, evidence, evaluation, persistence, provider calls, and application architecture.

It is an implementation record, not a claim that Remote Viewing itself has been scientifically validated.

## Core design principles

1. **Minimize knowledge by role.**
2. **Construct sensitive payloads from allowlists.**
3. **Treat blind, sealed, revealed, judged, and unblinded as persistent states.**
4. **Protect completed evidence against normal mutation.**
5. **Normalize provider responses at one boundary.**
6. **Keep reasoning separate from final content.**
7. **Give transport retry one owner.**
8. **Resume from durable checkpoints rather than rerunning successful work.**
9. **Back critical rules with storage/database constraints.**
10. **Fail closed when integrity or capability is uncertain.**
11. **Keep secrets outside ordinary frontend/project records.**
12. **Enforce architecture boundaries mechanically where practical.**

## 1. Blindness is an information-flow boundary

The Viewer and AI Monitor must not receive target identity, Reveal material, Judge output, or unblinded Research labels before the permitted blind evidence is sealed.

Blindness is enforced through request construction and persistent workflow state, not only by hiding UI fields.

## 2. Pre-Reveal evidence is sealed

At the end of blind work, the application retains the permitted evidence, sealing metadata, and integrity information.

Post-Reveal discussion is stored separately and must not rewrite the sealed blind record.

A hash detects unexpected modification; it does not prove that the original evidence was accurate or independently witnessed.

## 3. Reveal is a controlled transition

Reveal requires an already sealed blind record. Reveal state and Reveal data are treated as part of a protected workflow transition rather than as a free-form chat message.

## 4. Judge receives an allowlisted packet

Judge evaluation is constructed from approved evidence fields. The application does not send a complete internal session object and attempt to remove sensitive fields afterward.

Excluded context includes model/role identity, Research condition labels, other Judge outputs, Monitor review, and later operator discussion unless explicitly required by a future scoring contract.

## 5. Judge scoring is validated and frozen

The current rubric uses 3 + 3 + 2 + 2 components for a maximum of 10 points.

The application validates component ranges and computes totals deterministically. In Research, required scores are frozen before unblinding.

## 6. Research judging and unblinding are separated

Blinded judging does not need the Blinding Key. Unblinding can occur only after the required frozen-score state is reached.

## 7. Experiment Lock freezes the method

A meaningful locked study includes the relevant model route, prompt/configuration, target assignment, generation settings, output constraints, and judging plan.

A later provider capability change must not silently rewrite what the historical study used.

## 8. Provider response normalization is centralized

Provider-specific reasoning/thinking formats are translated into a common response shape before application controllers use them.

The parser does not guess “reasoning” from prose style. Internal reasoning and final assistant content are distinct fields.

## 9. Retry has one transport owner

TypeScript `requestExecutor` owns transport retry/backoff/jitter classification. Rust performs one physical provider attempt.

Semantic recovery and workflow Resume are separate mechanisms and must not multiply transport attempts.

## 10. Resume reuses completed work

Conversation, RV Sessions, Training, Research, Judge recovery, and related workflows preserve completed state so that a later failure does not automatically recreate already successful provider calls.

## 11. Credentials stay out of ordinary project records

API secrets live in native credential storage.

### v0.7.13 hardening

Stored credentials are additionally bound to provider kind and normalized endpoint before native provider calls are authorized. A compromised or modified project database should not be sufficient to redirect a stored secret to a different endpoint.

## 12. Attachment paths stay native

The hardened attachment flow combines file picking and import on the native side, reducing arbitrary-path authority in the WebView.

## 13. SQLite IPC is restricted

v0.7.13 removes generic production SQL select/execute access from the main WebView path.

- writes use a closed registry of named native operations;
- reads use a native SQLite read-only connection with SQLite read-only enforcement.

This makes the persistence boundary more explicit and auditable.

## 14. Data lifecycle is explicit

Archive is reversible. Controlled purge is permanent.

The development line adds Deletion Preview and controlled purge for supported Profiles, Workspaces, Conversations, ordinary RV Sessions, Training, Research, and My Targets while preserving database integrity.

## 15. Viewer Notes provenance survives lifecycle changes

Viewer Notes history preserves immutable source provenance separately from nullable live references. Historical notes therefore do not lose their origin merely because the live source object later changes lifecycle state.

## 16. Modular monolith boundaries are enforced

The target architecture remains one Tauri application and one repository, not microservices.

Stage 8 adds a mechanical architecture verifier. In the accepted baseline:

- production TypeScript/TSX graph has zero runtime cycles;
- private cross-feature imports are rejected;
- domain-to-infrastructure/UI dependency leaks are rejected;
- concrete storage implementations are protected behind storage boundaries;
- provider attempt ownership is protected;
- Rust provider module boundaries are checked;
- architecture allowlist is empty.

## 17. Rust providers are modular internally

The native provider implementation is split into adapters, request builders, response parsers, reasoning normalization, transport, and tests while preserving a single application boundary.

## 18. Migrations and backup are integrity operations

The development migration chain is `001–024`. Only the exact accepted green v23 boundary receives the controlled v24 upgrade; legacy databases are classified before plugin migration.

Compatibility checks cover fresh migration, exact-green-v23 → v24, epoch classification, backup/restore behavior and controlled purge. Desktop runtime smoke remains a release gate for each current candidate.

## Version applicability

| Decision area | Public v0.7.12 | Development v0.7.13 |
| --- | --- | --- |
| Blind separation / sealed evidence | Implemented | Preserved and architecture-protected |
| Atomic Reveal | Implemented | Preserved |
| Allowlisted Judge packet / frozen scores | Implemented | Preserved and repository-split |
| Research lock / unblinding separation | Implemented | Preserved |
| Reasoning/final normalization | Implemented | Preserved; Rust providers modularized |
| Central transport retry | Implemented | Closure-audited, one owner |
| Viewer Notes | Implemented experimental | Training-only updates preserved; source provenance hardened |
| Archive/recovery | Implemented for public scope | Unified across more product objects |
| Permanent deletion | Not general public workflow | Deletion Preview + controlled purge |
| Credential storage | Native store | Provider/endpoint-bound authorization |
| SQL IPC | Earlier implementation | Generic plugin write/read bypass removed; named writes/read-only channel |
| Architecture gate | Not the final Stage 8 system | Implemented; zero runtime cycles / empty allowlist in accepted baseline |

## Current final gate

v0.7.13 modularization Stages 1–9 are closed after their accepted automated gates. Later schema 24 and Viewer Learning candidates retain their own GitHub Actions and desktop runtime/release-smoke requirements.