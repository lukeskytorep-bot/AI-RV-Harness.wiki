# Privacy, Security, and Evidence Integrity

## Local-first does not mean offline

AI RV Harness stores primary project data locally, but remote-provider workflows transmit the context required for the selected AI call.

Depending on the workflow, transmitted material can include prompts, sources, attachments, images, Viewer Notes snapshots, sealed evidence, or Reveal material.

## Credentials

API secrets are stored through the operating system's native credential store rather than in the project SQLite database.

The v0.7.13 development line additionally binds stored credentials to provider identity and normalized endpoint before native provider calls are authorized.

## Attachment boundary

In the hardened v0.7.13 path, file selection and attachment import are combined on the native side. The selected filesystem path is not returned to the WebView for a later arbitrary-path import call.

File parsing still uses size/complexity limits and capability checks.

## SQLite IPC hardening

The development line removes general plugin SQL select/execute access from normal production use.

Writes go through a closed registry of named native operations. Reads go through a native SQLite connection opened read-only with SQLite read-only enforcement and `query_only`.

The intent is to make the WebView unable to turn a generic SQL channel into an unrestricted write bypass.

## Blind evidence

Before Reveal, target information must stay outside Viewer and Monitor provider requests.

At the end of blind work, permitted evidence is sealed and protected from normal later mutation. Post-Reveal discussion is separate.

A local hash is an integrity check, not a remote timestamping service and not proof that the original observation was correct.

## Reveal

Reveal is a controlled state transition. It is not treated as an ordinary chat message.

The session must have sealed pre-Reveal evidence before valid Reveal state is accepted.

## AI Judge

Judge receives a newly constructed allowlisted packet. Sensitive unrelated application state is excluded by construction.

Structured score components are validated, totals are computed by application code, and Research scores are frozen before unblinding.

## Research

Judging and unblinding are separated by data access. The judging path does not need the Blinding Key. The unblinding path is allowed only after required scores are frozen.

## Architecture enforcement

The accepted Stage 8 development baseline adds an automated architecture gate that checks, among other things:

- runtime import cycles;
- prohibited domain dependencies;
- private cross-feature imports;
- concrete storage implementation leakage;
- provider attempt ownership;
- canonical shared-component ownership;
- Rust provider module boundaries.

The accepted Stage 8 audit found zero runtime cycles and no architecture allowlist exceptions.

## Threat-model limits

The safeguards reduce accidental and application-level integrity failures. They do not claim to protect against every malicious action by a user who fully controls the local machine, database files, operating system, or build environment.

For the rationale behind the major design decisions, see [Engineering Design and Integrity Safeguards](Engineering-Design-and-Integrity-Safeguards).
