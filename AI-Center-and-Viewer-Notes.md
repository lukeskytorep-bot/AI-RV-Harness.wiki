# AI Center and Viewer Notes

> **Public implementation:** v0.7.12  
> **Current development alignment:** v0.7.13  
> **Status:** Implemented experimental feature

AI Center is a Profile-wide area for AI-role information and carefully controlled experimental features. Viewer Notes are private, versioned procedural guidance associated with one exact Viewer identity.

Implementation status does **not** establish that Viewer Notes improve RV performance. They remain an experimental feature intended for controlled evaluation.

## AI Center

AI Center is not owned by one Workspace. The active Profile is the main ownership boundary, and a Workspace filter can narrow displayed activity without changing ownership.

Implemented areas include:

- AI identities / overview;
- AI Monitor configuration and history;
- Viewer Notes;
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

## Training reflection order

For a qualifying Training target:

1. blind Viewer evidence is sealed;
2. target Reveal becomes available;
3. Viewer completes its own post-Reveal assessment;
4. the same Viewer may reflect on its Viewer Notes;
5. Monitor opinions, Judge results, and later operator discussion remain excluded from that reflection input.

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

Research can lock a specific Viewer Notes version as an experimental condition. The selected version and provenance are frozen with the study design, Viewer Notes do not update during the locked study, and Judge evaluation remains blind to the experimental condition.

## v0.7.13 provenance hardening

The development line preserves Viewer Notes source history even when live source references later become unavailable. Migration 022 separates nullable live references from an immutable source snapshot, and compatibility testing covers historical Training ownership/provenance.

This is an auditability feature: history should continue to explain where a notes version came from without requiring the original live object to remain active forever.

## Data lifecycle note

Do not use the old statement that “permanent deletion is a future data-management feature” as a general description of v0.7.13. The development line now has Deletion Preview and controlled purge for supported product objects.

Viewer Notes versions themselves remain immutable history and are not manually edited. Data-lifecycle behavior is described centrally in [Data Lifecycle, Backup, Restore, and Exports](Data-Lifecycle-Backup-Restore-and-Exports).

## Experimental status

Viewer Notes should be measured, not assumed beneficial. Model drift, provider changes, note length, training composition, and experimental design can all affect outcomes.
