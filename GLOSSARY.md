# Gonka Proxy

Gonka Proxy routes OpenAI-compatible inference requests across prioritized providers while preserving the client-facing API contract.

## Language

**Provider**:
An OpenAI-compatible inference endpoint configured with a human-readable name, base URL, API key, model alias, and priority.

**Virtual Model**:
The model name sent by the client. It selects a Model Route, or the whole provider list when no routes are configured, and is not forwarded to providers.

**Model Route**:
The ordered providers that serve one Virtual Model, followed by the providers of its fallback route, if any.
_Avoid_: Chain, pool

**Model Alias**:
The provider-specific model name that replaces the Virtual Model in every upstream inference request.
_Avoid_: Model, virtual model

**Failover Failure**:
A provider response or connection failure that permits retrying another provider and temporarily makes the failed provider unavailable. This includes HTTP `401`, HTTP `402`, HTTP `429`, an HTTP `403` whose body says the provider's API key is paused, disabled, or blocked, HTTP `5xx`, timeouts, network errors, an HTTP `400` whose error message names `reasoning_effort` as an unsupported value, and HTTP `404` when 404 failover is enabled.
_Avoid_: Any non-200 response, provider error

**Client Error**:
An HTTP `4xx` response other than `401`, `402` or `429` that is returned to the client unchanged and does not affect provider availability. A `400` naming `reasoning_effort` as an unsupported value is a Failover Failure instead, as is a `403` reporting a paused, disabled, or blocked API key. A `404` is also a Failover Failure when 404 failover is enabled.
_Avoid_: Provider failure

**Cooldown**:
A configured period during which the provider's model that produced a Failover Failure is excluded from routing. The provider's other models stay available.
_Avoid_: Ban, disablement

**Routing Pass**:
One attempt to obtain a successful response by trying every available provider of the Model Route in order; without explicit routes, in descending priority order.
_Avoid_: Retry

**Recovery Wait**:
A configured delay entered when no providers of the Model Route remain available. When it ends, their cooldowns are cleared and a new Routing Pass begins; this repeats until success or client cancellation.
_Avoid_: Retry limit, terminal failure

**Reasoning Effort**:
An OpenAI-compatible request field (`reasoning_effort`) that hints how much reasoning the upstream model should do. The proxy enforces a globally configured value on every upstream request, overwriting any client-supplied value; when configured as `null` the field is stripped from the upstream payload. A provider may override the global value with its own effort, or strip the field entirely with an explicit null, for providers that reject the parameter. A provider may also set or strip the effort for a single Virtual Model, which wins over its own value.
_Avoid_: reasoning level, thinking budget
