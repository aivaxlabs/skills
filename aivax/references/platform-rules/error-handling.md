# Error Handling

AIVAX errors fall into a small number of classes. The agent should classify before reacting, because the right response to a 429 is not the right response to a 401, and the right response to a 503 is not the right response to a 400. Detailed retry and resilience strategies live in `references/resilience/`; this file is the classification step.

## First Response Pattern

1. Preserve the exact status code, available error code, safe short message, and `Retry-After`. Read either the standard `error` string with optional `details` or the OpenAI-compatible `error.message`, `error.type`, and `error.code` object. Auth/balance responses can use the standard envelope even on OpenAI-compatible routes.
2. Do not retry mutations blindly. Re-read the target resource; the error may be caused by stale state.
3. Search AIVAX context (`aivax_search_context` or the public docs) if the error names an unknown field, endpoint, state, or enum.
4. If the error involves permission, auth, or plan limits, inspect account state before changing any resource.
5. Decide the class using the guidance below. Escalate to `references/resilience/` for the retry policy.

## Error Classes

### Authentication or Authorization (401, 403)

- Verify the MCP is configured for the intended account.
- Do not ask the user to paste secrets unless no safer account-auth surface exists.
- If using fallback HTTP, confirm the base URL, key type (`sk-aiv-acc` private vs `pk-aiv-` public), and the route is public-safe.
- Public keys carry only the `InferenceText`, `InferenceGenerations`, and `RagRead` permissions, so routes that need any other permission return `403`. Their chat completions use stripped tool surfaces, and they cannot call integrated models directly or use gateway slugs.

### Not Found (404)

- Re-list resources and confirm the ID.
- Check whether the resource belongs to another account, environment, or region.
- Avoid creating duplicates until the missing resource is confirmed.

### Invalid Request (400; endpoint-specific 422)

- Malformed input and request-content rejections from a model or dependency return `400`; do not retry the unchanged payload, even if the message mentions a temporarily unavailable service.
- Failures raised while the server reads or handles the HTTP request itself (unreadable request, dropped or cancelled client connection) are classified as client errors (`400`), not `500`. Fix the request or connection; do not retry it unchanged.
- A model with no eligible provider for the account's zero data retention restriction returns a client error naming that restriction, before inference and without charge. Choose another model or ask the user to review the account setting; do not retry.
- Treat `422` according to the endpoint contract; it is not the default schema-validation status.
- Compare the payload to the live API reference with `aivax_search_context`.
- Remove fields that were copied from a full object but are not part of the update.
- Check enum casing, array replacement semantics, and date format (ISO 8601 UTC).
- Re-read the current resource; the agent may have patched a field that has since been replaced or removed.

### Balance Or Storage Gate (402), Rate Limit (429)

- Inspect `GET /api/v1/information/balance` and the relevant `usage` period. `402` can indicate insufficient balance or exceeded storage; use the message to distinguish them.
- `429` indicates a rate limit, concurrency cap, or subscription quota, not a request to top up. "Too many simultaneous generations for your plan" is a concurrency cap; "Subscription model quota exhausted" is the monthly subscription model quota.
- Both are covered in `references/resilience/situations/rate-limit-429.md`. Balance and usage are not live rate-limit counters, and `Retry-After` is not guaranteed on a rate-limit response.
- Consult [Pricing](https://docs.aivax.net/docs/pricing) and [Plans and limits](https://docs.aivax.net/docs/limits), not fixed commercial figures in a skill. Do not start large jobs until cost is understood.
- For `429`, load `references/resilience/situations/rate-limit-429.md`.

### Unavailable Dependency (503)

- Dependency failures and HTTP dependency timeouts normally return `503` with `Retry-After`. A vendor name is not required in the message; classify by status and code, not provider-name matching. The server classifies unavailable dependencies (providers and other external services) as upstream service failures, so a transient dependency outage surfaces as a `503` with a stable, vendor-neutral message rather than a generic internal error; this does not change the retry policy.
- Dependency-side auth, balance, timeout, and throttling failures can surface as `503`; do not mistake them for the caller's `401`, `402`, `403`, or `429`.
- For model failures, verify availability with `aivax_list_models` and inspect gateway model, base address, and key configuration without exposing secrets.
- Use bounded retries through `references/resilience/situations/transient-failure.md`; honor `Retry-After` and inspect mutation state first.

### Unexpected AIVAX Failure (500)

- The response uses a generic message, not internal failure details. Request-reading and client-disconnect problems are reported as client errors, not `500`; do not treat a `500` as a payload-validation failure or guess a root cause from the text.
- Preserve request identifiers; retry only when safe and bounded. Escalate repeated failures with `references/observability/situations/diagnose-degradation.md`.

### Timeout Or Slow Response

- Do not require `408` or `504` to identify a dependency timeout; it normally surfaces as `503`. If another layer returns a timeout status or the connection drops, preserve that evidence and inspect operation state before retrying.
- Inspect recent conversations, usage, RAG transactions, tool calls, and batch job state. Do not raise limits before finding the bottleneck.
- Cross-reference with `references/observability/situations/diagnose-degradation.md`.

### OpenAI-Compatible Error Codes And Streams

- For chat-completions HTTP exception responses, `error.code` uses vendor-neutral values for the failures AIVAX recognizes: `context_length_exceeded` (context overflow), `content_policy_violation`, `invalid_request_error` (client rejection), `overloaded`, `stream_read_timeout`, `gateway_request_timeout`, and `service_unavailable` (dependency or route unavailable). Unrecognized failures keep the provider's own code; unexpected AIVAX failures use `server_error`.
- For context overflow, `error.code` is `context_length_exceeded` while `error.type` keeps the provider term (`context_too_large` or `context_length_exceeded`); check both fields.
- `POST /v1/responses` errors carry `error.type` and `error.code`; an upstream failure uses `server_is_overloaded` unless it is one of the recognized normalized failures. A failed stream emits an `error` event, then `response.failed`, then `[DONE]`.
- `POST /v1/messages` errors use `{ "type": "error", "error": { "type", "message" } }` with `invalid_request_error`, `overloaded_error` (upstream), or `api_error`. A failed stream emits an SSE `error` event. Non-stream upstream failures can include `Retry-After`.
- A stream that receives no data from the provider for 180 seconds fails with code `stream_read_timeout`; a provider request or first-token timeout fails with `gateway_request_timeout`. `RESOURCE_EXHAUSTED` is normalized to `rate_limit_error` and should not be retried immediately. Use HTTP status to distinguish auth, balance, permission, and rate-limit cases within `invalid_request_error`.
- Once chat-completion streaming starts, inspect error chunks even after a successful HTTP status. A chunk can contain `finish_reason: "error"` and an `error` object before `[DONE]`; its code may be provider-specific. Neither the initial status nor `[DONE]` proves successful generation.

### Tool or MCP Failure (tool or MCP surfaced inside a chat completion)

- Inspect the gateway's `mcpSources`, `protocolFunctions`, and `builtinFunctionsOptions`.
- Confirm the gateway has access to the tool (not hidden by `hideToolsWithoutSkill`).
- Inspect the conversation's tool calls and tool results; the model may be calling the wrong tool or calling it with the wrong arguments.

### Webhook or Hook Nonce Failure (worker, protocol function callback)

- Confirm the account has a hook key and that the service validates the BCrypt nonce.
- Rolling the salt invalidates existing worker and integration validation secrets.

## Error Recovery Discipline

- Never swallow an error class into a generic "failed" message. Report the class, the IDs, and the next action.
- Never log secrets when reporting an error. The hook key, provider key, and access key are always redacted.
- For a chain of calls, the first error stops the chain. Do not continue executing later steps if an earlier step failed; partial state may be more dangerous than full rollback.
- An error response or lost connection does not prove that a mutation had no effect. Inspect the resource before deciding to retry.
