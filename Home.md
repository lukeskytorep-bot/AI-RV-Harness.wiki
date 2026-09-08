# AI RV Harness

> Current project documentation for AI RV Harness v0.7.12  
> Latest public release: v0.7.12  
> Private development baseline: v0.7.13 (not yet released)  
> Last updated: September 2026

AI RV Harness is a local-first desktop environment for AI-assisted Remote Viewing sessions, structured training, controlled research, and blinded evaluation. It combines repeatable protocols, multiple AI roles, evidence-preserving session flows, target management, experimental Viewer Notes, and reproducible research tools in one application.

The project is designed to make AI-assisted RV work easier to organize, inspect, repeat, and evaluate. It does not claim that Remote Viewing has been scientifically proven, that a particular model possesses anomalous perception, or that generated material is accurate. The Harness provides controlled procedures and records; interpretation of results remains the responsibility of the user and researcher.

- **Source repository:** [lukeskytorep-bot/AI-RV-Harness](https://github.com/lukeskytorep-bot/AI-RV-Harness)
- **Current public release:** **AI RV Harness v0.7.12** — see the project's [GitHub Releases](https://github.com/lukeskytorep-bot/AI-RV-Harness/releases)
- **Platforms:** Windows and Linux
- **Application source license:** MIT

This page describes the current public project behavior centered on v0.7.12. The private v0.7.13 development branch is reorganizing the codebase and hardening tests without intentionally changing the fundamental blind-session, evidence, role-separation, or data-integrity rules described here. Release notes remain the source of truth for version-specific implementation details.

## Project goals

AI RV Harness was created around several practical goals:

1. **Preserve blindness.** Target information must not enter the Viewer or Monitor context before the blind phase is sealed.
2. **Separate AI roles.** Viewer, AI Monitor, and AI Judge can use independent models, prompts, and settings.
3. **Keep evidence inspectable.** Session transcripts, state changes, Reveal data, reviews, scores, and research decisions are recorded explicitly.
4. **Support repeatable work.** Protocol versions, model routes, generation settings, targets, and research configuration are retained with the relevant record.
5. **Remain provider-neutral.** The application supports several native providers and custom OpenAI-compatible endpoints instead of depending on a single vendor.
6. **Keep user data local.** The primary database and project records remain on the user's device.
7. **Distinguish observation from evaluation.** Blind evidence is collected first; Reveal, review, and scoring occur afterward.

## Who the application is for

The Harness can be used by:

- individuals conducting AI-assisted RV sessions;
- operators who want to guide a Viewer manually;
- users comparing models, providers, prompts, or reasoning settings;
- trainers running a structured target curriculum;
- researchers designing blinded, locked, and reproducible experiments;
- reviewers who want a documented separation between evidence collection and judging.

No prior knowledge of the internal codebase is required for normal use. Research features assume that the operator understands blinding, controls, preregistered decisions, and the difference between exploratory and confirmatory work.

## Core concepts

### Information hierarchy

The application organizes ordinary work as:

**Profile → Workspace → Thread → Conversation or Session**

| Object | Purpose |
| --- | --- |
| **Profile** | Stores the human and AI IS-BE identity labels, preferred model routes, prompts, and default generation settings. |
| **Workspace** | A project container for conversations, sessions, sources, and related records. |
| **Thread** | Groups a continuing line of work inside a Workspace. |
| **Conversation or Session** | Contains the actual messages, protocol events, evidence, and results. |

A Workspace can be created from the Workspaces screen or from a Profile. Existing records remain associated with their original owner and Workspace.

Profiles, Workspaces, Conversations, and individual Threads can be archived without deleting their stored data. Recovery is handled centrally from Settings, with parent-child safeguards that prevent restoring a child record while its parent remains archived.

### AI roles

| Role | Responsibility | Access before Reveal |
| --- | --- | --- |
| **Viewer** | Produces impressions and descriptions in response to a blind session code and protocol instructions. | Blind protocol context, permitted session history, and—when enabled—a frozen read-only Viewer Notes snapshot. |
| **AI Monitor** | Observes supported blind sessions, decides whether the protocol should continue, and may send natural-language guidance to the Viewer. | Blind Viewer transcript and Monitor instructions only. |
| **AI Judge** | Evaluates sealed evidence against the revealed target using a structured score. | Receives an allowlisted evaluation packet only after the evidence boundary is closed. |
| **Human operator** | Selects configuration, starts or guides work, manages targets, and reviews results. | Full application control; responsible for maintaining the intended experimental conditions. |

Viewer, Monitor, and Judge routes can be configured independently. Using different models is optional, but it can reduce role coupling and makes comparative work possible. AI Monitor mode is currently defined for Full RCP and the Telepathic Protocol; RV Lite and Custom Protocol do not use Monitor mode.

## Main application areas

| Area | What it provides |
| --- | --- |
| **Home** | Entry points, recent activity, and project overview. |
| **Profiles** | Identity labels, model defaults, system prompts, and role-specific settings. |
| **Workspaces** | Project containers for conversations, sources, and RV work. |
| **AI Center** | Profile-wide Overview, AI Monitor access, experimental Viewer Notes, AI identities, version history, capacity controls, and restoration. |
| **Targets** | Bundled Training Targets, user-created My Targets, target metadata, and supported images. |
| **Training** | Full or partial target curricula with resumable progress, post-Reveal Viewer review, Viewer Notes reflection, and optional judging. |
| **Research** | Controlled studies, locking, randomization, blinded judging, Viewer Notes Impact experiments, unblinding, and exports. |
| **Settings** | Providers, credentials, model discovery, language, appearance, diagnostics, archive/recovery, backup, and restore. |

The interface is available in Polish and English. Records retain their relevant language so that later reviews and Judge calls can follow the original session language.

## Ways to work

### Conversation

Conversation is a normal model chat inside a Workspace. It supports persistent context, Workspace Sources, supported attachments, and Markdown export. Ordinary conversation requests also receive current local date, time, time-zone, and UTC-offset context from the user's device.

If the user message is saved but the provider fails before returning an answer, **Retry response** repeats the unanswered model call without duplicating the user message. A pending image or source selection is retained where the stored state permits recovery.

### Manual RV Session

Manual RV is an operator-led conversation for flexible RV work. A built-in or custom protocol can be attached as a reference, but the human operator decides when and how to send each instruction. This mode deliberately avoids pretending that an automated blind/reveal controller is active when it is not.

Manual RV supports attachments, sources, saved history, and **Retry response** for an unanswered turn. When Viewer Notes are enabled, Manual RV may receive the current frozen notes snapshot as read-only context, but it does not automatically create or update Viewer Notes because there is no controlled automatic Reveal + Viewer self-review transition.

### Automatic RV Session

Automatic RV runs a selected protocol through a controlled state machine. The controller sends the correct step, records the response, enforces the blind boundary, and advances only when the current state permits it.

An automatic session can run:

- without a Monitor, advancing according to its protocol controller; or
- with an AI Monitor when the selected protocol supports Monitor mode. Full RCP and the Telepathic Protocol support this path; RV Lite and Custom Protocol do not.

Interrupted sessions preserve their records. When a safe checkpoint exists, **Continue session** reconstructs the completed portion and resumes at the first missing provider call. **Start again** preserves the interrupted record and creates a new session from the beginning.

When Viewer Notes are enabled, the selected notes snapshot is frozen before the session starts and supplied as read-only context. Ordinary automatic and monitored RV Sessions do not create new Viewer Notes versions.

## Supported protocols

| Protocol | Version | Structure | Typical use |
| --- | --- | --- | --- |
| **Resonant Contact Protocol (Full RCP)** | 1.5a | Complete controlled multi-stage RV procedure. | Detailed automatic sessions and monitored work. |
| **RV Lite Core** | 1.1.0 | Four concise prompts without the extended deepening material. | Short, lower-overhead sessions. |
| **RV Lite Extended** | 1.1.0 | Four prompts with additional approved guidance. | Short sessions with more structure. |
| **Telepathic Protocol** | 1.1 | Nine controller steps, fixed deepening stages, Step 8 question modes, and a final blind summary. | Controlled telepathic-target sessions. |
| **Custom Protocol** | User-defined | Operator-supplied steps and metadata. | Experimental or specialized workflows. |

Approved built-in protocol resources are bundled in Polish and English and can be inspected or saved from the application. A protocol is selected for a session; it is not permanently owned by a Profile.

### Telepathic Protocol

The Telepathic Protocol is a complete automatic workflow rather than a static prompt attachment. It supports Automatic and AI Monitor modes and controls a nine-step blind sequence. Fixed deepening instructions follow the appropriate middle steps, Step 8 supports its defined question modes, and Step 9 produces the final blind summary.

After Step 9, the blind evidence is sealed before Reveal. The AI Monitor is not invoked again inside the blind protocol after that boundary. Reveal and the later Viewer and Monitor reviews are recorded as separate post-blind stages.

## AI Center and Viewer Notes

AI Center is a top-level, Profile-wide area rather than a Workspace feature. It provides Overview, access to the existing AI Monitor area, experimental Viewer Notes, and AI Identities across all Workspaces owned by the active Profile.

A Viewer Notes owner is one exact combination of **Profile + pseudonymous credential identity + provider/endpoint + model route + Viewer role**. Notes can be used across Workspaces belonging to that Profile, but they are never transferred to another model, credential, provider route, Monitor, or Judge. Raw API credentials are not stored in note history.

Viewer Notes are experimental, versioned procedural memory written by the Viewer model itself. The selected snapshot is frozen before a supported session begins and is inserted as a separately delimited, read-only system data block. Ordinary Automatic, Monitored, and Manual RV Sessions may consume that snapshot, but **only completed Training targets can create a new Viewer Notes version**.

During Training, reflection occurs only after blind evidence is sealed, Reveal is available, and the Viewer has completed its own post-Reveal review. Monitor opinions, Judge results, later operator discussion, and other models' notes are excluded from the reflection input. The Viewer may return a complete replacement document (`UPDATE`) or `NO_CHANGE`.

Viewer Notes are immutable once created. Earlier versions can be restored as an auditable human restoration, but the application does not provide direct manual text editing. Available capacity limits are 1,024, 2,048, 4,096, and 8,192 conservatively estimated tokens; notes are never silently truncated to fit a smaller capacity.

Research includes a blinded **Viewer Notes Impact** design comparing `No Notes` with a locked `Frozen Notes` version. Note reflection is disabled during the experiment, and the Judge remains blind to the condition.

## AI Monitor

The AI Monitor is an independent role in supported automatic sessions and is also accessible from AI Center. It receives the permitted blind transcript and a role-specific system prompt. It never needs target information to decide whether the Viewer should continue or receive additional guidance.

The Monitor returns either:

- the exact controller signal `CONTINUE_PROTOCOL`; or
- a non-empty natural-language instruction that is passed to the Viewer in full.

The Harness does not shorten a valid multi-sentence Monitor instruction, rewrite it, or impose a sentence-count filter. This is important: separating internal reasoning from the final instruction is a response-parsing responsibility, not a content-censorship rule.

### Reasoning-capable model compatibility

Version 0.7.11 introduced a common response contract for reasoning-capable models. Provider output is separated into:

- `content` — the model's final answer;
- `reasoningContent` — internal reasoning or thinking;
- optional structured reasoning details and source metadata.

This normalization is application-wide. It benefits the Viewer, Monitor, Judge, Conversation, Manual RV, Research, and post-Reveal calls—not only the Monitor.

Supported response patterns include:

- OpenAI/OpenRouter-compatible `reasoning`, `reasoning_content`, `reasoning_details`, and `thinking` fields;
- typed reasoning and text parts inside content arrays;
- Google parts marked as internal thought;
- Anthropic thinking and redacted-thinking blocks separated from final text;
- common explicit reasoning tags used by compatible hosted or local endpoints.

The parser does not guess based on writing style or phrases such as “let me think.” A final answer remains intact even when it contains several sentences. Internal reasoning is not treated as a Monitor intervention and is not added to the sealed Viewer transcript.

If a response contains reasoning but no completed final answer, has an unclosed reasoning block, or stops because the output limit was reached, it is treated as incomplete. It is not forwarded as if it were valid evidence or an instruction. Recovery may perform one controlled retry according to the route and session settings.

Monitor calls use a larger output allowance suitable for reasoning models: an initial ceiling of up to 4,096 output tokens and a controlled retry ceiling of up to 8,192, always limited by the selected route's reported maximum. Native reasoning controls remain enabled rather than being globally disabled.

## Blind phase, sealing, and Reveal

The automatic session controller keeps blind evidence collection separate from Reveal.

Before Reveal:

- target identity and description are withheld from Viewer and Monitor contexts;
- only the permitted protocol, session code, and blind history are sent;
- responses and controller events are saved as the session progresses.

At the end of the blind phase:

1. the evidence transcript is sealed;
2. its integrity information is retained;
3. the target is revealed;
4. post-Reveal review occurs as a separate stage.

Automatic Reveal displays target text and supported target-file information in the active and reopened session view. External Reveal is also available for workflows where target disclosure happens outside the application.

### Post-Reveal review

After Reveal, the Viewer can review the match between its blind evidence and the target. In monitored sessions, the Monitor can provide a separate review. A completed Viewer review remains saved even if a later Monitor review fails.

Optional post-Reveal conversation is kept conceptually separate from the sealed blind transcript.

Viewer Notes follow a stricter rule: ordinary RV Sessions may use a frozen notes snapshot as read-only context, but they do not update it. Only a completed Training target may trigger Viewer Notes reflection after the Viewer has completed its own post-Reveal review.

## AI Judge

AI Judge performs structured evaluation after the blind evidence has been sealed and the target is available for comparison. A session or study may use one to three independent Judge routes.

The Judge receives an allowlisted packet rather than unrestricted application state. Scoring is divided into the documented **3+3+2+2** components totaling ten points. Scores are frozen before research unblinding so that later knowledge cannot silently alter the recorded evaluation.

Judge output follows the language stored with the session. A constrained language-only correction pass can be used when necessary before scores are frozen; it must not change the substantive score.

The v0.7.12 safeguards also protect partial Judge recovery: already frozen Judge results are retained, missing evaluations can be completed without rerunning the finished ones, and new multi-Judge score groups are persisted only after the required responses and validation succeed.

AI Judge is an evaluation aid, not proof of anomalous perception. Model bias, prompt sensitivity, target ambiguity, and correlations between Viewer and Judge models remain methodological concerns.

## Targets

The application distinguishes between bundled and user-created targets.

### Training Targets

The built-in library contains **84 read-only Training Targets arranged into seven categories**. They provide a stable curriculum and cannot be silently edited by ordinary application use. Factory Training Targets are dedicated to Training rather than ordinary Automatic RV Sessions.

### My Targets

Users can create an unlimited number of local targets with a target code, description, category, and supported image where appropriate. My Targets can be used in ordinary automatic sessions, partial Training, and compatible Research designs.

Unused user targets can be edited or deleted. Targets already referenced by sessions, usage records, or protected Research data become locked so that later edits cannot rewrite historical evidence.

The application also includes starter targets for the Telepathic Protocol in a separate target category.

When image evaluation is required, the selected model route must support vision. The interface warns when a model cannot process the selected target image.

## Training

Training provides two related workflows:

- **Full Training** uses the fixed curriculum of all 84 bundled Training Targets;
- **Partial Training** allows independent counts from the seven factory categories plus a separate count of My Targets.

Long runs use persistent progress checkpoints so completed targets do not need to be recreated after an interruption. Training records retain the run configuration, target order, generated sessions, Reveal data, Viewer self-review, optional independent Judge evaluations, and exportable results.

Viewer Notes integrate with Training in a deliberately narrow way. After each completed target, once blind evidence is sealed, Reveal is available, and the Viewer has completed its own review, the same Viewer identity may reflect on its current notes and return either `UPDATE` or `NO_CHANGE`. Monitor opinions, Judge output, and later discussion are excluded. Ordinary RV Sessions and Research do not create Viewer Notes updates.

Training may use one to three AI Judges where evaluation is enabled. Training is intended for practice, longitudinal comparison, and model calibration. It should not be confused with a locked confirmatory Research study.

## Research

Research mode supports controlled multi-session studies with an auditable transition from design to unblinding.

Core safeguards include:

- reusable predefined study designs plus Custom study configuration;
- a Viewer control block containing the selected model, system prompt, reasoning, temperature, and output settings;
- **Dry Run** and **Preflight** checks before commitment;
- **Experiment Lock**, after which protected design decisions cannot be casually changed;
- randomized, anonymous assignments and Judge ordering;
- save-only external evaluation or one to three AI Judges;
- frozen scores before unblinding;
- recorded unblinding and reproducibility exports;
- an in-application guide explaining the research workflow.

The available Research design families include comparisons of reasoning, temperature, Profile/API-key configuration, model route, practice order, Viewer System Prompt, the experimental **Viewer Notes Impact** design, and a Custom variable design.

`Viewer Notes Impact` compares **No Notes** with one immutable **Frozen Notes** snapshot selected before Experiment Lock. The selected identity, version and content hash become part of the locked design; Viewer Notes cannot update during the study, and AI Judge remains blind to the condition.

Research preserves the distinction between exploratory choices made during design and results examined after the lock. The quality of a study still depends on target construction, sample size, controls, independence assumptions, and the operator's analysis plan.

## Providers and models

AI RV Harness supports the following provider types:

- OpenRouter;
- Google Generative AI;
- OpenAI;
- Anthropic;
- Z.AI;
- DeepSeek;
- Mistral;
- Blackbox;
- Custom OpenAI-compatible endpoints.

Provider credentials and model routes are configured locally. API secrets are stored through the operating system's native credential store rather than in the SQLite project database. The application can discover available models and capture capabilities such as context size, output limit, vision support, reasoning options, temperature support, modalities, and pricing metadata where the provider supplies them.

Reasoning configuration uses the capabilities of the selected route. The requested setting and effective setting can differ when a provider does not support a parameter or uses a different native transport. Unknown models are handled conservatively rather than being assumed to support every option.

Provider availability, quotas, pricing, model behavior, and upstream API formats remain external dependencies. The Harness includes bounded retry and output-recovery mechanisms, but it cannot guarantee that a remote provider will always respond.

## Sources and attachments

Conversation and Manual RV share a controlled attachment flow. Supported material includes:

- plain text and Markdown;
- text-based PDF;
- DOCX;
- supported image formats.

Files are validated using conservative size and complexity limits before they enter model context. Binary content is not blindly inserted as text. Image use is checked against the selected model's vision capability.

Workspace Sources allow reference material to be reused within the relevant Workspace without turning the application into a cloud document service.

## Data storage, backup, and export

The application uses a local SQLite database in WAL mode. Profiles, Workspaces, threads, conversations, sessions, targets, training runs, research studies, audit events, AI Center data, Viewer Notes history, and related metadata remain on the user's device unless the user exports or transmits them.

Database migrations create protective safeguards and are designed to preserve existing records. Settings provide backup and restore tools for local recovery.

The application also provides **Archive and recovery** for Profiles, Workspaces, Conversations, and individual Threads. Archiving is non-destructive: stored messages, sessions, sources, and related records remain on disk. Recovery respects hierarchy—for example, a child Workspace cannot be restored while its Profile remains archived, and Conversation recovery preserves the distinction between Threads archived together with the Conversation and Threads archived earlier on their own. Permanent deletion is not currently part of this archive workflow.

Depending on the feature, exports can include readable Markdown, HTML, CSV, JSON, and research-oriented reproducibility material. Human-readable session and Training exports include the relevant evidence, Reveal, reviews, Judge results, and linked/copied target images where supported; Research retains additional technical material needed for audit and external evaluation.

Exported files may contain sensitive prompts, evidence, targets, or model output; users should review them before sharing.

## Privacy and security model

AI RV Harness is local-first, but it is not offline when a remote AI provider is used. Prompts, selected sources, attachments, images, Viewer Notes snapshots, and relevant session context are transmitted to the provider chosen by the user when the selected workflow requires them.

Key safeguards include:

- API credentials stored through the operating system's native credential store rather than in the project database;
- credentials excluded from ordinary logs and exports;
- bounded and redacted diagnostics;
- exact Viewer Notes identity boundaries based on Profile, pseudonymous credential identity, provider/endpoint, model route, and Viewer role;
- explicit blind and Reveal boundaries;
- sealed evidence and protected state transitions;
- frozen Judge scores before research unblinding;
- database guards for records that must become immutable;
- release workflows with automated frontend and Rust checks;
- reviewed GitHub Actions pinned to full commit identifiers;
- CodeQL, Dependabot, and artifact provenance checks.

GitHub Artifact Attestations allow a downloaded release asset to be checked against its build provenance. They do not replace platform code signing and do not guarantee that the software is free of defects.

## Technical architecture

AI RV Harness is a Tauri 2 desktop application:

| Layer | Technology and responsibility |
| --- | --- |
| **Frontend** | React 19 and TypeScript for application state, workflows, forms, transcript views, localization, and user interaction. |
| **Desktop runtime** | Tauri 2 for native packaging and the controlled bridge between UI and backend. |
| **Backend** | Rust for provider transport, response normalization, secure credential access, files, hashing, diagnostics, and native operations. |
| **Persistence** | SQLite with migrations, constraints, audit records, backups, and integrity checks. |
| **Build system** | Vite, TypeScript, Cargo, GitHub Actions, Vitest, Rust tests, Clippy, CodeQL, and source-integrity checks. |

The provider layer normalizes vendor-specific responses into one internal contract. Controllers for Conversation, RV protocols, Monitor, Judge, Training, and Research consume normalized provider results instead of parsing vendor payloads independently.

This separation is especially important for reasoning models: internal thinking and final assistant content are classified at the provider boundary and remain distinct throughout the application.

> **Development note:** the private v0.7.13 branch is refactoring the application toward a clearer modular-monolith structure. User-facing feature areas have explicit module boundaries, provider transport/retry has a centralized owner, and persistence is being split behind the stable `AppRepository` facade. These are development architecture changes, not a claim that v0.7.13 is already the public release.

## Installation and updates

Official release assets are published on the project's [GitHub Releases page](https://github.com/lukeskytorep-bot/AI-RV-Harness/releases).

The current public release, **v0.7.12**, is distributed through the project's Windows and Linux release workflows, which build:

- Windows NSIS `.exe` installer;
- Windows `.msi` package;
- Linux AppImage;
- Linux `.deb` package.

Each downloaded asset should be verified with GitHub CLI before installation:

```bash
gh attestation verify "PATH_TO_ASSET" --repo lukeskytorep-bot/AI-RV-Harness
```

Release-specific filenames, checksums, compatibility notes, and validation results are listed with the corresponding release materials. Existing local application data is intended to be retained during normal updates; users should still maintain a current backup before significant upgrades.

## Building and testing from source

The repository uses Node.js/npm for the frontend and Rust/Cargo for the native application.

Common frontend and source-integrity commands are:

```bash
npm ci
npm run verify:source
npm run typecheck
npm test
npm run build
```

Desktop development and packaging use the Tauri CLI:

```bash
npm run tauri dev
npm run tauri build
```

Contributors should also run the Rust tests and Clippy checks used by the repository workflows. Consult the checked-in workflow files for the currently supported toolchain and complete release gates.

## Verification status

### Latest public release — v0.7.12

The v0.7.12 release added AI Center, experimental Viewer Notes, Viewer Notes Impact Research, central Archive and recovery, and a post-test reliability package around review/Judge/notes recovery and data integrity.

The final recorded v0.7.12 post-test frontend validation included:

- TypeScript type checking;
- **77 Vitest files and 222 tests**;
- a production Vite build;
- source/package integrity checks;
- validation of the complete SQLite migration chain and integrity constraints in the release preparation process.

Native Rust/Tauri checks, installers, and artifact attestations remain part of the repository's release workflows. Passing tests reduces known risk but does not guarantee identical behavior for every provider route or future model revision.

### Private development baseline — v0.7.13

v0.7.13 is not the current public release. It is the private development/test branch used for modularization and additional hardening. At the current Settings/model-registry candidate, the development branch records **109 test files / 340 tests**, TypeScript typecheck, production Vite build, and `verify:source` as passed locally; the exact candidate still requires its GitHub Actions gate before that step is considered complete.

## Current limitations

- Remote providers can change APIs, model identifiers, quotas, safety behavior, and response formats without an application update.
- A provider can still experience transient network or service failures despite local retry handling.
- Not every model supports images, configurable reasoning, temperature, large output budgets, or every AI role equally well.
- AI Monitor mode is currently limited to the protocol paths where it is explicitly implemented; RV Lite and Custom Protocol do not use Monitor mode.
- Text-based PDF extraction does not imply general OCR support for arbitrary scanned documents.
- Viewer Notes are experimental and should be evaluated rather than assumed to improve performance.
- Model-generated Viewer reviews, Monitor reviews, Viewer Notes, and Judge scores can contain bias or error and should be interpreted critically.
- Local-first storage does not prevent selected session content from being transmitted to the configured remote provider.
- Archive and recovery are non-destructive; permanent deletion is not currently part of that workflow.
- Artifact attestations establish provenance, not software correctness or operating-system code signing.
- The application is research and workflow software, not a scientific validation of Remote Viewing claims.

## Licenses and credits

- Application source code: **MIT License**.
- Bundled authored documentation, prompts, training content, protocols, and non-code visual resources: **CC BY 4.0**, unless an individual resource states otherwise.

AI RV Harness is a human-led project created by Edward (`lukeskytorep-bot`) in collaboration with AI systems used for methodology development, prototyping, implementation, testing, and documentation. Project requirements, experimental decisions, validation, and final acceptance remain human-directed.

Model and vendor names identify systems used by or supported in the project and do not imply endorsement by their providers.

## Recommended Wiki structure

This page can serve as the Wiki **Home** page. As documentation grows, the following focused pages would keep it maintainable:

1. **Installation and Updates** — platform packages, attestations, backups, and migration guidance.
2. **Quick Start** — first provider, Profile, Workspace, target, and first session.
3. **Sessions and Protocols** — Conversation, Manual RV, Full RCP, RV Lite, Telepathic, and Custom flows.
4. **AI Center, Viewer Notes, AI Monitor, and Reasoning Models** — role boundaries, experimental memory, response separation, retries, and troubleshooting.
5. **Targets and Training** — target types, images, full/partial curricula, checkpoints, Viewer Notes reflection, and evaluation.
6. **Research and AI Judge** — Preflight, Experiment Lock, Viewer Notes Impact, randomization, frozen scoring, and unblinding.
7. **Providers and Model Settings** — configuration, credentials, capabilities, reasoning controls, and vision support.
8. **Privacy, Security, and Evidence Integrity** — local storage, transmitted data, credentials, Viewer Notes identity, sealing, and audits.
9. **Backup, Archive, Recovery, and Exports** — database safety, non-destructive archive rules, and artifact formats.
10. **Development and Contribution Guide** — architecture, source map, tests, workflows, and release process.
11. **Troubleshooting** — provider failures, incomplete reasoning responses, unsupported images, and safe resume behavior.
12. **Version History** — links to public release notes without duplicating the main documentation.

The Home page should remain a stable overview. Detailed operational instructions, private development plans, and version-specific diagnostics should move to the focused pages above as they are created.


---

For current public packages and version-specific notes, see the project's [GitHub Releases](https://github.com/lukeskytorep-bot/AI-RV-Harness/releases).
