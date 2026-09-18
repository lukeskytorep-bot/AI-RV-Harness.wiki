# Quick Start and Installation

> **Public release reference:** v0.7.12  
> **Development note:** v0.7.13 is not yet a public release.

## 1. Download from GitHub Releases

Use the official repository Releases page:

https://github.com/lukeskytorep-bot/AI-RV-Harness/releases

The project publishes Windows and Linux packages through its release workflows. Release-specific filenames and compatibility notes belong to the release page, not this Wiki page.

Where an artifact attestation is available, verify it with GitHub CLI:

```bash
gh attestation verify "PATH_TO_ASSET" --repo lukeskytorep-bot/AI-RV-Harness
```

An attestation verifies provenance. It does not replace code signing and does not guarantee defect-free software.

## 2. Back up before a significant update

AI RV Harness stores primary project data locally. Before a major upgrade, create a current backup from the application.

The development v0.7.13 line uses schema 24. Only the exact compatible green schema 23 boundary upgrades automatically to 24. Public/legacy databases are stopped before migration and offered a preservation/start-fresh path; keep a personal backup and retain v0.7.12 when access to legacy data is required.

## 3. Create or select a Profile

A Profile is the main identity/configuration boundary for the human operator and AI roles. It stores role-specific model choices, prompts, and defaults.

In v0.7.13 development, creation of a Profile also creates its first Workspace automatically.

## 4. Configure a provider

Open Settings and configure a supported provider connection or a Custom OpenAI-compatible endpoint.

The Harness supports provider-specific capabilities and stores API secrets through the operating system's native credential storage rather than in the project SQLite database.

Do not assume that every model supports:

- vision;
- temperature;
- configurable reasoning;
- identical reasoning-effort names;
- the same output limits.

Use the capabilities shown by the selected route and the provider's own documentation.

## 5. Select a Workspace

A Workspace groups related conversations, sources, sessions, and other project activity.

Current v0.7.13 product organization is:

**Profile → Workspace → Conversation or Session**

The previous product-level Thread layer is retained only as legacy database compatibility.

## 6. Choose your first workflow

For ordinary model interaction, start a **Conversation**.

For flexible operator-led RV, use **Manual RV**.

For a controlled blind workflow, use **RV Sessions** and choose a supported protocol such as Full RCP, RV Lite, Telepathic, or Custom.

For repeated practice, use **Training**.

For locked multi-session experiments, use **Research**.

## 7. Use targets carefully

Factory Training Targets are intended for Training. My Targets can be created for ordinary session and research use where supported.

If a target uses an image, include useful text feedback as well when possible. Not every model supports vision.

## 8. Know the blind boundary

In controlled automatic sessions:

1. blind evidence is collected;
2. pre-Reveal evidence is sealed;
3. Reveal occurs;
4. post-Reveal review happens separately;
5. optional Judge evaluation uses sealed evidence and an allowlisted packet.

Do not manually inject target information into a blind Viewer or Monitor context.

## 9. If something fails

Use the built-in Resume/Retry behavior rather than manually copying state when possible. Completed provider calls and completed workflow stages are intentionally preserved so recovery can continue from the first missing operation.

See [Troubleshooting](Troubleshooting) for common failure modes.