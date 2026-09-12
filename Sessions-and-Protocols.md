# Sessions and Protocols

## Conversation

Conversation is ordinary persistent model chat inside a Workspace. It can use Workspace Sources and supported attachments. If a saved user message has no provider response because the call failed, **Retry response** repeats the missing model call without duplicating the user message.

## Manual RV

Manual RV is operator-led. A protocol can be attached as a reference, but the operator decides what to send and when.

Manual RV can consume an existing Viewer Notes snapshot as read-only context when enabled. It does **not** create or revise Viewer Notes because it lacks the controlled automatic Reveal + Viewer self-review transition used by Training.

## Automatic RV Session

Automatic RV uses a controller that advances the selected protocol step by step and records state.

The controller protects the blind boundary:

1. Viewer evidence is collected without target disclosure;
2. permitted events and transcript are persisted;
3. pre-Reveal evidence is sealed;
4. Reveal is recorded;
5. post-Reveal stages are stored separately.

Interrupted sessions can be resumed from a safe checkpoint. Completed steps should not be rerun merely because a later provider call failed.

## AI Monitor mode

AI Monitor is an optional independent role in supported automatic protocols.

Supported Monitor paths:

- Full RCP;
- Telepathic Protocol.

Not supported as Monitor-driven automatic paths:

- RV Lite;
- Custom Protocol.

The Monitor receives permitted blind transcript/context, not target information. It returns either:

- `CONTINUE_PROTOCOL`; or
- a non-empty natural-language instruction that is passed to the Viewer.

Internal model reasoning is kept separate from the final Monitor instruction.

## Supported protocols

| Protocol | Version | Notes |
| --- | --- | --- |
| Resonant Contact Protocol (Full RCP) | 1.5a | Full controlled multi-stage workflow; supports Monitor mode. |
| RV Lite Core | 1.1.0 | Short four-prompt workflow. |
| RV Lite Extended | 1.1.0 | Four prompts plus approved extended guidance. |
| Telepathic Protocol | 1.1 | Nine controlled steps, including defined Step 8 question behavior; supports Monitor mode. |
| Custom Protocol | User-defined | Operator-created steps and metadata. |

Built-in protocol resources are available in Polish and English.

## Special Tasks

Full RCP and RV Lite can include a neutral Special Task at the designated protocol point. Labels must not reveal the target before Reveal.

If a label such as `Person A`, `Object A`, or `Structure A` is used, the Reveal/feedback should later explain what that label meant so performance can be evaluated.

## Target sources and Reveal

A session may use a target already stored in the application or, where supported, an external target supplied after the blind work has finished.

External Reveal is useful when the true target must remain outside the Harness until the blind evidence is sealed.

## Post-Reveal review

After Reveal:

- the Viewer may assess correspondence;
- an AI Monitor may provide its own separate review in monitored workflows;
- AI Judge may evaluate sealed evidence against the Reveal;
- optional later discussion remains distinct from the sealed blind transcript.

Viewer Notes follow a stricter rule: ordinary RV Sessions may **use** a frozen notes snapshot but never update it. Viewer Notes updates are Training-only.

## Evidence integrity

The session system treats blind, sealed, revealed, reviewed, and judged states as meaningful workflow boundaries rather than visual labels. Sealed evidence is stored separately from post-Reveal discussion.

For the deeper engineering rationale, see [Engineering Design and Integrity Safeguards](Engineering-Design-and-Integrity-Safeguards).
