# ADR 0004: Per-Model Reasoning Effort

**Status:** Accepted
**Date:** 2026-12-29
**Extends:** [ADR 0002](0002-per-provider-reasoning-effort.md); values follow [ADR 0003](0003-reasoning-effort-enum-expansion.md).

## Context

With Model Routes, one provider can serve several models, and upstreams may validate `reasoning_effort` per model. A single per-provider value then has to be stripped for every model because one of them rejects it.

## Decision

1. **Optional per-model map.** A provider may set `model_reasoning_effort`, keyed by Virtual Model. An explicit `null` strips the field for that model.
2. **Resolution order.** The per-model entry wins, then the provider value (ADR 0002), then the global value. Resolution still happens once at startup.
3. **Strict names.** A Virtual Model without an alias on that provider is a startup error, so a typo cannot silently fall back to the provider value.

## Consequences

- A provider can serve reasoning and non-reasoning models without disabling effort for either.
- A rejected value still follows the existing rule: a `400` naming `reasoning_effort` as an unsupported value is a Failover Failure, other `400` responses reach the client. Cooldown affects only that model on that provider.
