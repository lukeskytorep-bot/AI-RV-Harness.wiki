# Troubleshooting

## Provider returns an empty or incomplete response

Reasoning-capable models may return internal reasoning separately from final content.

The Harness treats reasoning without a completed final answer as incomplete. It should not be forwarded as valid Viewer evidence or a Monitor instruction.

Try:

1. verify the selected model route still exists;
2. refresh provider/model metadata;
3. check output limits;
4. use the built-in Retry/Resume path;
5. inspect diagnostics without copying secrets into a report.

## AI Monitor does not appear

Monitor mode is only available on explicitly supported automatic protocol paths.

Supported:

- Full RCP;
- Telepathic Protocol.

Not Monitor-driven:

- RV Lite;
- Custom Protocol.

## A model cannot see a target image

The selected route must advertise vision/image-input capability.

Use detailed target text as well as an image whenever possible, especially if sessions may later be evaluated by text-only models.

## Session stopped after a provider error

Use **Continue session** when available. The workflow is designed to reconstruct completed steps and continue at the first missing provider call.

Do not manually restart from the beginning unless you intentionally want a new session.

## Training stopped partway through

Use Training Resume. Completed target checkpoints are durable, and current development logic reuses already completed review/Judge work where safe.

## Judge evaluation is incomplete

Partial Judge recovery keeps completed/frozen results and can run only the missing evaluations when the stored state permits it.

Do not unblind a Research project while required scores are missing.

## Provider credential stopped working after an update

The v0.7.13 development line introduces stronger native credential binding.

Legacy secret-only credentials can require an explicit rebind by entering the API key again in Settings. This preserves the existing provider configuration identity while storing the stronger binding.

## Custom OpenAI-compatible endpoint reports a credential mismatch

The credential is bound to the normalized endpoint. If the endpoint changed, rebind the credential intentionally instead of modifying only the stored provider URL.

## Attachment import fails

Check file type and size. Supported attachment handling applies conservative limits.

In the hardened development flow, selection/import happens natively, so arbitrary filesystem paths cannot be supplied through the old WebView import path.

## Restore is blocked

Parent lifecycle matters. A child object cannot be restored into an invalid archived/missing parent hierarchy.

Restore the required parent first.

## Permanent Delete is not available

Permanent deletion is a v0.7.13 development feature and is not the same as the public v0.7.12 archive workflow.

Where supported, use Deletion Preview before controlled purge.

## Old database contains Thread data

This is expected. The current product no longer exposes Thread / ChatThreadGroup as a normal level, but legacy `thread_group_id` data are intentionally retained for compatibility.

Do not manually delete legacy tables/columns.

## Linux AppImage does not start

Confirm executable permission:

```bash
chmod +x AI.RV.Harness_*.AppImage
```

Very old hardware or graphics stacks can also affect Tauri/WebView startup independently of application logic.

## Still unsure?

When reporting a problem, include:

- Harness version;
- operating system;
- workflow (Conversation, Training, Research, RV Session, etc.);
- provider/model route;
- whether the issue happened before or after Reveal;
- visible error message;
- whether Resume/Retry was attempted.

Do **not** include API keys or other secrets.
