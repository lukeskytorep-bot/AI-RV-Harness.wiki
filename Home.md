# AI RV Harness

> **Latest public release:** v0.7.12  
> **Current development line:** v0.7.13  
> **Development status:** modularization Stages 1–9 completed; current v0.7.13 candidates still require their own GitHub Actions and desktop release smoke  
> **Platforms:** Windows and Linux  
> **Source license:** MIT  
> **Last documentation review:** 12 September 2026

AI RV Harness is a local-first desktop environment for AI-assisted Remote Viewing sessions, structured Training, controlled Research, and blinded evaluation. It combines repeatable protocols, separate AI roles, evidence-preserving session flows, target management, experimental Viewer Notes, and reproducible research tools.

The project does **not** claim that Remote Viewing has been scientifically proven, that a particular model possesses anomalous perception, or that model-generated material is accurate. The Harness provides controlled procedures, records, and evaluation tools; interpretation remains the responsibility of the user and researcher.

- **Repository:** https://github.com/lukeskytorep-bot/AI-RV-Harness
- **Public releases:** https://github.com/lukeskytorep-bot/AI-RV-Harness/releases
- **Public release documentation:** v0.7.12 behavior
- **Development documentation:** v0.7.13 changes are clearly marked as unreleased until a release is published

## Start here

New users should read:

1. [Quick Start and Installation](Quick-Start-and-Installation)
2. [Sessions and Protocols](Sessions-and-Protocols)
3. [Targets and Training](Targets-and-Training)
4. [Research and AI Judge](Research-and-AI-Judge)
5. [Providers, Models, and AI Monitor](Providers-Models-and-AI-Monitor)

For data and trust boundaries:

- [Data Lifecycle, Backup, Restore, and Exports](Data-Lifecycle-Backup-Restore-and-Exports)
- [Privacy, Security, and Evidence Integrity](Privacy-Security-and-Evidence-Integrity)
- [Engineering Design and Integrity Safeguards](Engineering-Design-and-Integrity-Safeguards)

For the current development branch:

- [Development Status — v0.7.13](Development-Status-v0.7.13)
- [Development Architecture and Contributing](Development-Architecture-and-Contributing)

## Core concepts

### Public release v0.7.12

The public application organizes work around Profiles, Workspaces, Conversations, RV Sessions, Training, Research, Targets, AI Center, and Settings.

AI roles are intentionally separated:

| Role | Main responsibility |
| --- | --- |
| **Viewer** | Produces blind impressions and descriptions under a selected protocol. |
| **AI Monitor** | Supervises supported blind protocol flows and can send guidance without seeing the target. |
| **AI Judge** | Evaluates sealed blind evidence against the Reveal using an allowlisted packet and structured scoring. |
| **Human operator** | Selects configurations, manages targets and experiments, and is responsible for the intended study conditions. |

### Development v0.7.13

The development line has completed a large modularization and data-lifecycle campaign. The product hierarchy is now intentionally simpler:

**Profile → Workspace → Conversation or Session**

The old product-level **Thread / ChatThreadGroup** layer has been removed from current behavior. Legacy `chat_thread_groups` / `thread_group_id` data remain supported only as a compatibility layer for older databases.

v0.7.13 also adds or completes:

- automatic creation of the first Workspace for a new Profile;
- unified Archive/Restore for Profiles, Workspaces, Conversations, ordinary RV Sessions, Training, Research, and My Targets;
- Deletion Preview and controlled permanent deletion for those supported object types;
- stronger Viewer Notes source provenance;
- Viewer Learning with a versioned, Training-updated Field Guide separated from Viewer Notes;
- schema 24 and a database compatibility epoch that prevents legacy databases from being silently migrated into the private v0.7.13 line;
- credential-scoped model routing;
- hardened native credential/provider binding;
- native attachment selection/import without returning arbitrary file paths to the WebView;
- a restricted SQLite IPC surface with named writes and a native read-only channel;
- modular Rust provider adapters;
- route-level lazy loading for selected heavy areas;
- enforceable architecture boundaries and zero runtime import cycles in the accepted Stage 8 baseline.

These are development facts, not a claim that v0.7.13 is already a public release.

## Main application areas

| Area | Purpose |
| --- | --- |
| **Home** | Entry points and recent activity. |
| **Profiles** | AI identity labels, role defaults, prompts, and model configuration. |
| **Workspaces** | Project containers for conversations, sources, sessions, and related work. |
| **Conversations** | Persistent ordinary model chat and Manual RV. |
| **RV Sessions** | Controlled automatic RV workflows, Reveal, Resume, reviews, and stored session inspection. |
| **Training** | Full or partial target curricula with durable checkpoints, Viewer self-review, Field Guide Update, Viewer Notes reflection, and optional judging. |
| **AI Center** | Profile-wide AI identities, AI Monitor history/configuration, Viewer Notes, and versioned Field Guide learning. |
| **Research** | Locked, blinded, reproducible multi-session studies and unblinding. |
| **Targets** | Factory Training Targets, My Targets, and supported Telepathic targets. |
| **Settings** | Providers, credentials, models, language, appearance, backup/restore, archive/recovery, and related tools. |

## Protocols

The Harness includes or supports:

- Resonant Contact Protocol (Full RCP) 1.5a;
- RV Lite Core 1.1.0;
- RV Lite Extended 1.1.0;
- Telepathic Protocol 1.1;
- user-defined Custom Protocols.

AI Monitor mode is implemented only for protocol paths that explicitly support it. Full RCP and the Telepathic Protocol support Monitor mode; RV Lite and Custom Protocol do not.

## Viewer Learning

Viewer Notes and the Field Guide are separate experimental, versioned learning records owned by one exact Viewer identity. Ordinary Automatic, Monitored, and Manual RV Sessions may use frozen snapshots as read-only context. **Only completed Training targets can create new Viewer Notes or Field Guide versions.**

For details, see [AI Center and Viewer Notes](AI-Center-and-Viewer-Notes).

## Public release vs development branch

The Wiki deliberately separates two statements:

- **v0.7.12** describes what a user can obtain from the latest public release.
- **v0.7.13** describes the current tested development branch and must not be presented as released until its release process is complete.

For the current boundary, see [Development Status — v0.7.13](Development-Status-v0.7.13).

## Limitations

- Remote providers can change APIs, quotas, model identifiers, safety behavior, and response formats.
- Not every model supports images, reasoning controls, temperature controls, or all roles equally well.
- Local-first does not mean offline when a remote AI provider is used.
- Model-generated Viewer reviews, Monitor reviews, Viewer Notes, and Judge scores can contain error or bias.
- GitHub attestations establish build provenance, not software correctness or operating-system code signing.
- The project is research and workflow software, not scientific proof of Remote Viewing.

## Licenses and credits

Application source code is released under the MIT License. Authored protocols, prompts, documentation, training material, and other non-code resources are released under CC BY 4.0 unless a resource states otherwise.

AI RV Harness is a human-led project developed with AI collaborators. Project requirements, experimental choices, practical validation, and final acceptance remain human-directed.