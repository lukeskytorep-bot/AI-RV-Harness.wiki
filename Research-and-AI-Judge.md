# Research and AI Judge

## Research mode

Research supports controlled multi-session studies with explicit design, locking, blinded execution, judging, and unblinding.

Typical safeguards include:

- reusable study designs plus Custom research configuration;
- Viewer configuration captured as part of the study;
- Dry Run and Preflight checks;
- Experiment Lock;
- anonymous/randomized assignments;
- one to three AI Judges or save-only external evaluation where supported;
- scores frozen before unblinding;
- reproducibility-oriented exports.

## Experiment Lock

Experiment Lock protects the method, not only a human-readable study label.

After locking, protected choices such as model route, prompt/configuration, target assignments, reasoning/temperature settings, output limits, and judging plan must not be casually changed.

Historical capability snapshots are validated rather than assumed valid forever.

## AI Judge

AI Judge evaluates **sealed blind evidence** against the Reveal.

The Judge does not receive an unrestricted session object. The Harness constructs an allowlisted packet containing only the fields needed for scoring.

The Judge does not need:

- Viewer identity;
- Monitor identity or interventions;
- research condition labels;
- earlier Judge results;
- post-Reveal discussion;
- expected outcome.

## Scoring

The current structured rubric totals ten points:

- Gestalt: 0–3;
- verifiable features: 0–3;
- activity / function / event: 0–2;
- confabulation control: 0–2.

The Harness validates bounded component values and computes the total in application code.

One to three Judge routes can be used independently.

## Frozen results and unblinding

Research judging is intentionally separated from the Blinding Key. Scores are frozen before unblinding. Only after the required scoring state is complete can condition mappings be opened and final results calculated.

This separation is stronger than giving one function access to everything and instructing it not to look.

## Viewer Notes Impact

The Viewer Notes Impact design compares:

- No Notes;
- one locked Frozen Viewer Notes snapshot.

The selected notes identity/version/content hash are part of the locked condition. One common Field Guide setting is frozen for both conditions, preventing it from becoming a hidden second variable. Viewer Notes and Field Guide do not update during the study, and the Judge remains blind to the condition.

## Viewer learning controls

Ordinary Research provides independent Viewer Notes `OFF/CURRENT` and Field Guide `OFF/CURRENT` controls. Experiment Lock freezes exact identity, language, version, content hash and content snapshot; Resume uses only the frozen snapshot.

Prompt Research keeps manual prompt variants and adds a separate Field Guide history mode. History mode lists the six most recent versions for the exact Viewer identity/language and requires manual selection of two to four. Research never creates Viewer Notes or Field Guide versions.

## v0.7.13 development hardening

The development line adds:

- credential-scoped route handling while preserving historical session/research routes;
- stronger repository boundaries for Research and Judge persistence;
- Soft Archive/Restore for Research;
- Deletion Preview and controlled permanent deletion for supported Research records;
- Viewer Notes immutable source snapshots so provenance survives changes to live source references;
- architecture gates that prevent prohibited cross-module dependencies from silently returning.

## Methodological limitation

AI Judge is an evaluation tool, not proof of anomalous perception. Bias, correlated model families, prompt sensitivity, target ambiguity, small samples, and analysis choices remain research-design concerns.