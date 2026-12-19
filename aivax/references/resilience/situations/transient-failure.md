# Transient Failure

Use for an unavailable dependency (`503` with `Retry-After`), a safe bounded retry after an unexpected AIVAX failure (`500`), or an evidenced temporary transport failure.

## Objective

Recover from a temporary failure without losing the user's work, without spending more than necessary, and without retrying in a way that compounds the failure.

## Preconditions

- The actual status and error envelope have been classified; a generic message alone does not establish a transient failure.
- The retry is safe for the operation and its possible partial effects. Dependency timeouts normally surface as `503`, not necessarily `408` or `504`.

## Decision Tree

1. Is the status a client error? Do not treat an unchanged `400` as retryable, even if a dependency's message says it is temporarily unavailable, and even when the cause is an unreadable request or dropped connection on your side (also a `400`). A zero data retention restriction with no eligible provider is a `400` too; change the model or the setting. Load `references/platform-rules/error-handling.md`; route `429` to the rate-limit scenario.
2. Could the call have partially applied? Inspect the resource before any retry. See `situations/idempotent-retry.md` and `situations/partial-failure.md`.
3. Did the response include `Retry-After`? Wait for that interval before a safe retry. Otherwise back off exponentially with jitter, starting at 500ms, doubling, capping at 30s.
   A stream that stops sending data for 180 seconds fails with `stream_idle_timeout`. Before any output was produced it is safe to retry within this policy; after partial output, follow `situations/partial-failure.md` instead of retrying blindly.
4. After three failures with the same class, open the circuit breaker. Switch to an approved fallback or surface the error. A `500` does not guarantee that another attempt will succeed.
5. Keep the client retry budget small: AIVAX already retries transient inference failures internally. Integrated models fail over between providers, and subscription models (names starting with `@aivax-subscription/`) are retried against the same provider a few times before any failover decision. For Chat Completions, some interruptions of subscription-model requests are retried before you receive any output. Stacking many aggressive client retries on top of that multiplies latency and cost; prefer one or two spaced client retries and a fallback.
6. Did a stream stop after you already received part of the answer? Treat the answer as incomplete. A retry re-sends the whole request, so before sending a new one, check which tools ran during the interrupted request so you do not repeat actions such as sending a message.

## Actions

1. Preserve the exact status, error code, and short message.
2. Capture the request ID for support and trace correlation.
3. Inspect the affected resource (if the call was a mutation) before deciding to retry.
4. Apply the retry strategy from the decision tree.
5. Re-validate through the same path the user will use.

## Validation

- The retry (or fallback) succeeded.
- The trace ID is preserved.
- The mutation's actual state was verified (no duplicates, no missing fields).
- The retry attempts are recorded in the trace.

## Limits

- Do not retry more than five times. A retry storm is a worse failure than the original error.
- Do not retry if the error message indicates a permanent class (validation, schema, plan limit). Those need a fix, not a retry.
- For mutations, retry only when the call is idempotent or the failure is guaranteed to be a no-op. Otherwise inspect first.
