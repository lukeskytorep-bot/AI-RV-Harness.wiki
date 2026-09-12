# Providers, Models, and AI Monitor

## Provider support

AI RV Harness supports multiple provider families, including:

- OpenRouter;
- OpenAI;
- Google Generative AI;
- Anthropic;
- Z.AI;
- DeepSeek;
- Mistral;
- Blackbox;
- Custom OpenAI-compatible endpoints.

Exact model availability, quotas, pricing, and upstream API behavior are controlled by external providers and can change without a Harness release.

## Model capabilities

The Harness records or uses route capabilities such as:

- context limits;
- output limits;
- vision/image input;
- temperature support;
- reasoning configuration;
- modalities;
- pricing metadata where available.

Do not assume that a model supports every control simply because another provider exposes a parameter with the same name.

## Reasoning and final content

Reasoning-capable providers can return internal reasoning separately from the final assistant answer.

The Harness normalizes provider-specific formats into a common response contract. Internal reasoning is kept distinct from final content and is not treated as a valid Monitor instruction or sealed Viewer evidence.

If reasoning is present but final content is missing/incomplete, the response is treated as incomplete rather than silently accepted.

## Retry ownership

Transport retry has one central owner in the TypeScript provider executor. Rust performs one physical provider attempt per call.

This separation avoids multiplicative retry loops between session controllers, provider adapters, and recovery logic.

Semantic recovery and workflow Resume are separate concepts from transport retry.

## AI Monitor

AI Monitor is an independent role for supported automatic protocols.

It receives only permitted blind information and returns either:

- exact `CONTINUE_PROTOCOL`; or
- a non-empty natural-language instruction.

A valid multi-sentence instruction is not shortened merely because it is long. Reasoning separation is a provider-parsing concern, not semantic censorship.

## Credential storage

API secrets are stored through the operating system's native credential store, not in the main SQLite project database.

### v0.7.13 credential binding

The development line strengthens this boundary:

- credential records bind to credential identity, provider kind, and normalized endpoint;
- fixed providers are tied to native endpoints;
- Custom OpenAI-compatible credentials are tied to the exact normalized base URL;
- changing a SQLite provider URL is not sufficient to redirect a stored secret;
- legacy secret-only entries require explicit rebinding before normal provider use.

This protects against a compromised WebView attempting to use a stored credential with a different provider/endpoint.

## Rust provider modularization

In v0.7.13 development, the large Rust provider implementation was split into clearer modules for:

- adapters;
- request builders;
- response parsers;
- reasoning normalization;
- transport;
- native tests.

The public provider behavior is intended to remain compatible while code ownership becomes easier to audit.
