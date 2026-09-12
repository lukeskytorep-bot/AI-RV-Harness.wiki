# Data Lifecycle, Backup, Restore, and Exports

> This page distinguishes the public v0.7.12 release from the current v0.7.13 development behavior.

## Local-first storage

AI RV Harness stores primary project records in a local SQLite database. Remote AI providers receive only the material required by the selected workflow.

## Backup and restore

Settings provides database backup and restore tools.

A significant upgrade should begin with a current backup even when migration compatibility has automated coverage.

The v0.7.13 line treats backup/restore as an integrity operation. Migration 23 is the current development migration level, and the Stage 9 compatibility audit includes both fresh databases and a representative upgrade from an older v20 database.

## Archive / Restore

### Public v0.7.12

The public release introduced central Archive/recovery behavior for its supported object types.

### Development v0.7.13

The lifecycle is broader and more uniform. Soft Archive/Restore covers:

- Profile;
- Workspace;
- Conversation;
- ordinary RV Session;
- Training;
- Research;
- My Target.

Parent-child guards prevent invalid restoration states.

## Flat Conversations

The current development product hierarchy no longer exposes Thread / ChatThreadGroup as a user-facing level.

Current organization:

**Profile → Workspace → Conversation**

Older databases may still contain `chat_thread_groups` and `thread_group_id`. Those fields are retained as deliberate compatibility data, not as a current product concept.

## Permanent Delete / controlled purge

v0.7.13 development includes:

- Deletion Preview;
- controlled permanent deletion/purge for supported object types;
- database checks to prevent broken foreign-key state;
- explicit ordering for cross-domain deletion where required.

Supported purge scope includes:

- Profile;
- Workspace;
- Conversation;
- ordinary RV Session;
- Training;
- Research;
- My Target.

Permanent deletion is intentionally different from Archive. Archive is reversible; controlled purge is not.

## Viewer Notes provenance

Migration 022 separates live source references from immutable Viewer Notes source snapshots. This allows audit history to retain source provenance even if a live Training/Session reference later becomes unavailable.

## Migration compatibility

The current development chain is `001–023`.

The final modularization audit checks:

- fresh database migration through 23;
- representative upgrade from migration 20 to 23;
- preservation of legacy Conversation data;
- Session/Target snapshots;
- Research assignment snapshots;
- Viewer Notes provenance;
- foreign-key integrity.

No migration 024 belongs to the current Stage 9 candidate.

## Exports

Depending on the feature, exports can include human-readable Markdown and other feature-specific formats.

Session and Training exports preserve the material needed to inspect blind evidence, Reveal, reviews, Judge results, and target information where applicable. Research exports include additional reproducibility information.

Exports can contain sensitive prompts, target material, model output, or research conditions. Review them before publishing.
