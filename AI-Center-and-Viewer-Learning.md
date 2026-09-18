# AI Center and Viewer Learning

> **Public implementation:** v0.7.12  
> **Current development alignment:** v0.7.13  
> **Status:** Implemented experimental feature

AI Center is a Profile-wide area for AI-role information and carefully controlled experimental features. Viewer Learning contains two separate versioned records associated with one exact Viewer identity: Viewer Notes and the trainable Field Guide.

Implementation status does **not** establish that Viewer Notes improve RV performance. They remain an experimental feature intended for controlled evaluation.

## AI Center

AI Center is not owned by one Workspace. The active Profile is the main ownership boundary, and a Workspace filter can narrow displayed activity without changing ownership.

Implemented areas include:

- AI identities / overview;
- AI Monitor configuration and history;
- Viewer Notes;
- Field Guide history, capacity and activation;
- AI Judge-related information and protected prompt access elsewhere in Settings.

## Viewer Notes identity

A Viewer Notes owner is scoped to:

**Profile + pseudonymous credential identity + provider/endpoint + model route + Viewer role**

Notes are not automatically shared with another credential, provider route, model, Monitor, or Judge.

API secrets are not stored in note history.

## What Viewer Notes are

Viewer Notes are written by the same Viewer model as general guidance about its own RV work.

They are not:

- a replacement for the Viewer System Prompt;
- a protocol;
- operator-authored instructions;
- shared memory across models;
- fine-tuning or LoRA;
- a place to preserve a specific target identity.

A human cannot directly edit the text of an individual immutable Viewer Notes version.

## Training-only updates

This rule is fundamental:

> **Only completed Training targets can create a new Viewer Notes version.**

Supported ordinary RV Sessions may use the current frozen Viewer Notes snapshot as read-only context when enabled, but Automatic, Monitored, and Manual RV Sessions never create or revise Viewer Notes.

## Training learning order

For a qualifying Training target:

1. blind Viewer evidence is sealed;
2. target Reveal becomes available;
3. Viewer completes its own post-Reveal assessment;
4. the same Viewer may update its Field Guide using its frozen Field Guide, sealed blind record, Reveal, own review and the same-language Field Perception Lexicon;
5. the same Viewer may then reflect on Viewer Notes;
6. Monitor opinions, Judge results, and later operator discussion remain excluded from learning input.

The Viewer can return:

- `UPDATE` with a complete replacement notes document; or
- `NO_CHANGE`.

No partial text patch is treated as a version.

## Capacity and history

Available Viewer Notes capacities are:

- 1,024 estimated tokens;
- 2,048;
- 4,096;
- 8,192.

Notes are not silently truncated to fit a lower capacity. Previous versions remain immutable and auditable.

## Research use

Ordinary Research independently controls Viewer Notes `OFF/CURRENT` and Field Guide `OFF/CURRENT`. Enabled current content is frozen at Experiment Lock and never replaced by later Profile drift or Resume. Research is read-only and creates no learning versions.

Viewer Notes Impact compares No Notes with frozen current Viewer Notes while holding one common frozen Field Guide setting across both conditions. Prompt Research either compares manual prompt variants or lets the operator select two to four of the six most recent Field Guide versions for the exact Viewer identity and language.

## Field Guide

The effective normal Viewer prompt is composed from **Locked Core Identity + Locked Base Vocabulary + optional trainable Field Guide**. Turning the Field Guide off never removes the two locked layers or protocol rules. Field Guide versions are immutable, language-specific and exact-identity scoped, with capacities 2,048, 4,096 or 8,192 estimated tokens. Humans choose capacity and may restore an older version as a new auditable activation, but they do not directly edit immutable version text.

## v0.7.13 provenance hardening

The development line preserves Viewer Notes source history even when live source references later become unavailable. Migration 022 separates nullable live references from an immutable source snapshot, and compatibility testing covers historical Training ownership/provenance.

This is an auditability feature: history should continue to explain where a notes version came from without requiring the original live object to remain active forever.

## Data lifecycle note

Do not use the old statement that “permanent deletion is a future data-management feature” as a general description of v0.7.13. The development line now has Deletion Preview and controlled purge for supported product objects.

Viewer Notes versions themselves remain immutable history and are not manually edited. Data-lifecycle behavior is described centrally in [Data Lifecycle, Backup, Restore, and Exports](Data-Lifecycle-Backup-Restore-and-Exports).

## Experimental status

Viewer Notes should be measured, not assumed beneficial. Model drift, provider changes, note length, training composition, and experimental design can all affect outcomes.
