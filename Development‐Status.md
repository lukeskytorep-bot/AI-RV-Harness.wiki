# Version 0.7.14 — source and release status

Documentation reviewed 23 October 2026. The target is the merged 0.7.14 source in `main`: yesterday's `ai-rv-2` snapshot plus Automatic Recovery S1, S1 audit correction, S2, S2 AUDIT_FIX_2, S3, S3 AUDIT_FIX_1 and the Windows version-test correction. The final merge commit and released binaries have their own provenance; this page does not invent them.

| Boundary | Value |
| --- | --- |
| Application, UI and installer configuration | 0.7.14 |
| SQLite schema / registry | 34 / 001–034 |
| Native data compatibility epoch | v0.7.13, retained |
| Factory Training | 94 targets / eight categories |
| Desktop package targets | Windows NSIS/MSI; Linux AppImage/DEB |

The source includes separate Conversations/RV Sessions and typed Workspaces, fixed-lead telepathy, Stop/Resume/End, frozen Research, immutable Viewer Learning, paged telepathic history and the native runtime ownership repair.

OpenRouter Viewer sampling includes top_p/top_k/seed with endpoint qualification and frozen Research sampling grids. Custom OpenAI-compatible connections have separate explicit temperature/reasoning controls. Settings migrations 032–034 are included.

Classic Training optional learning keeps previous memory or its absence after bounded failure, audits the actual failure and continues. Each learning kind retains its durable two-dispatch limit. Resume uses the saved Profile/model and existing checkpoint; exports include an interrupted first Session.

Automatic recovery separates local writes from provider failures. Opted-in telepathic automatic mode has one saved transport grant per scope and can continue when a configuration block clears; Stop remains paused. Research journals Judge slots independently and permits local receipt/RAM completion after transport exhaustion. Post-Reveal uses accepted-response receipts without exposing secret continuation. Read [Sessions](Sessions-and-Protocols), [Research](Research-and-AI-Judge) and [Troubleshooting](Troubleshooting) for limits.

Build checks, Windows/Linux runtime acceptance, live-model tests and release publication are separate evidence. Use the repository [release scope](https://github.com/lukeskytorep-bot/AI-RV-Harness/blob/main/docs/development/RELEASE_SCOPE_v0.7.14_EN.md) and [desktop checklist](https://github.com/lukeskytorep-bot/AI-RV-Harness/blob/main/docs/architecture/FINAL_RUNTIME_SMOKE_v0.7.14_EN.md). The [historical v0.7.13 record](Development-Status-v0.7.13) retains its schema-27 release scope.
