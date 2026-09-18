# Targets and Training

## Target types

AI RV Harness distinguishes between bundled and user-managed target material.

### Training Targets

The built-in Training library contains 84 read-only targets organized into seven categories. They form a stable curriculum and are intended primarily for Training.

### My Targets

Users can create local targets with descriptions, categories, and supported images. My Targets can be used in compatible ordinary sessions, partial Training, and Research designs.

Historical evidence is protected. A target that has already become part of protected session or Research data must not be silently edited in a way that rewrites history.

### Telepathic targets

The application also includes starter material for the Telepathic Protocol and supports compatible user-created telepathic targets.

## Images and text feedback

Not every model supports vision. A target should therefore include useful textual Reveal/feedback when possible rather than depending only on an image.

When image evaluation is required, selected model/Judge routes must support image input.

## Full Training

Full Training uses the fixed curriculum of all 84 bundled Training Targets.

The run records target order, generated sessions, Reveal information, Viewer review, optional Judge evaluation, progress, and exportable results.

## Partial Training

Partial Training allows target counts to be selected independently from the factory categories and can include My Targets.

## Resume and checkpoints

Training uses durable checkpoints. If an interruption occurs, Resume is designed to continue from the first unfinished operation rather than recreating completed work.

The v0.7.13 development line further hardens Resume so that already completed Viewer review and frozen Judge results can be reused instead of repeating paid provider calls.

## AI Judge in Training

Training can use up to three AI Judges where evaluation is enabled. Judge outputs are stored separately from the Viewer evidence and follow the same structured scoring contract used elsewhere.

## Viewer Learning in Training

Viewer Notes and Field Guide updates are deliberately limited to Training.

After a target is complete, blind evidence is sealed and Reveal is known, the durable learning order is:

1. Viewer post-Reveal Review;
2. Field Guide Update using the same-language Field Perception Lexicon;
3. Viewer Notes Reflection.

Each update belongs to the same exact Viewer identity. Capacity validation never silently truncates content, and Resume must not repeat a completed paid stage.

Ordinary RV Sessions and Research do not create Viewer Notes or Field Guide updates.

## Archive and deletion in v0.7.13 development

The development line supports Soft Archive/Restore for Training and My Targets. It also includes Deletion Preview and controlled permanent deletion for supported archived/eligible records.

Historical snapshot/provenance safeguards remain important when data is removed. The goal is to delete the requested product object without corrupting unrelated evidence or leaving the database inconsistent.