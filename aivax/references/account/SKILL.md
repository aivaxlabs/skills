---
name: aivax-account
description: Operate AIVAX account-level resources — API keys, account state, plan, subscription and invoices, privacy settings, salt, secret hygiene. Load when the agent must create or rotate keys, inspect account or plan, change or cancel a subscription, check invoices or saved payment methods, change account parameters such as zero data retention, manage the hook salt, or audit secret handling.
---

# Account

This sub-skill owns the account-level resources on AIVAX. The agent uses these resources through `aivax_invoke_function` (MCP) or direct HTTPS calls. The discipline is treating credentials as sensitive, rotating them carefully, and inspecting the account state before any change.

## Operating Files

- `situations/create-and-rotate-keys.md`: create API keys, rotate them safely, and delete old keys.
- `situations/inspect-balance-and-usage.md`: read balance, usage, invoices, and plan state to inform a decision.
- `situations/manage-subscription.md`: read subscription state, change or cancel a plan, and handle invoices and saved payment methods.
- `situations/secret-hygiene.md`: keep API keys, hook salts, and provider keys out of logs and final responses.

## Key Types

AIVAX has different credential types for browser-facing, server-side, and delegated use cases.

- **Private key** (`sk-aiv-acc`): server-side integrations and OpenAI-compatible inference. It lacks `ManagementKeys` and cannot manage or list API keys.
- **Public key** (`pk-aiv-`): restricted client-side calls. It carries only the `InferenceText`, `InferenceGenerations`, and `RagRead` permissions (RAG query, RAG answer, `/api/v1/generations/*` tools such as speech, image generation, descriptions, and instruction refinement, and chat completions with stripped tool surfaces).
- **Application key** (`sk-aiv-apk`): a third-party OAuth grant. It has `AccountIdentity` plus the permissions the account holder approved. It is not a private or public key. See `references/platform-rules/`.

When the agent writes a server-side integration, use a private key. When the agent writes a browser or widget experience, use a public key and keep the workflow limited to routes designed for public access.

## Endpoints

- `GET /api/v1/accounts/api-key`: list masked private and public keys, their `id`, and the current account `salt`; requires `ManagementKeys`. Add `?includeUsage=true` to return `data.usageByKey`, which also requires `ManagementAnalytics`. A console session has these permissions; ordinary private, public, and OAuth application keys cannot call this route. OAuth cannot grant `ManagementKeys`. If a suitable session is unavailable, direct the account holder to **My account → API Keys** in the console; do not request their session token.
  - `usageByKey` maps each listed key ID to billable USD attributed to that key: `last24Hours` is the rolling preceding 24 hours and `currentMonth` is the calendar month from midnight on its first day in the billing time zone. A listed key with no attributed billable usage has zero totals. The default response omits `usageByKey`.
  - Attribution may be incomplete, and unlisted, revoked, or application keys are not represented. Do not reconcile summed key amounts with account-wide spend or treat a missing map as zero.
  - Both response variants include the sensitive account `salt`: never log or print the raw response or disclose the salt. Extract only the fields needed.
- `POST /api/v1/accounts/api-key`: create a key with a label, expiration, and type.
- `DELETE /api/v1/accounts/api-key/<key-id>`: delete a key, including an OAuth application key.
- `GET /api/v1/accounts/applications`: list OAuth application keys (`id`, `name`, `permissions`, `createdAt`, `expiresAt`, `usedAt`). Revoke one with the delete-key route after explicit approval.
- `GET /api/v1/information/balance`: get the current balance, plan, storage usage, and subscription allowance consumption.
- `GET /api/v1/information/usage?timeStart=<iso>&timeEnd=<iso>&dayCount=<n>`: get usage details; use the API parameters to select the period and listing size.
- `GET /api/v1/information/usage/monthly-report?month=YYYY-MM`: get monthly insights and top-cost model, resource, and SKU tables.
- `PUT /api/v1/accounts`: replace the account name and the whole `parameters` object (`allowConversationsLogging`, `allowRagLogging`, `automaticJsonHealing`, `allowSemanticDataCollection`, `zeroDataRetentionOnly`, `allowSpecialProviders`, `defaultRoutingOption`, `asyncGenerationsEnabled`, `notifications`, `flags`). Omitted settings revert to their defaults and omitted `flags` are cleared, so send every setting that must be kept. No documented account endpoint returns the current `parameters` except `flags`; confirm the values to keep with the user before replacing. Administrator-managed account data is stored separately and is never changed by this call. Authenticator (2FA) state is kept and cannot be changed through `parameters`.
- `GET /api/v1/accounts`: account `id`, `name`, `email`, and `flags` (account marker strings such as `welcome-pending`), plus `planType` (the plan line: `Free`, `Enterprise`, or `Coding`) and `isVerified`. Read `flags` before any `PUT /api/v1/accounts` so they can be sent back, and use `isVerified` instead of guessing verification state. Verified accounts get higher Free inference limits, and Coding plans (Coder Lite and Coder Plus) build on the verified limits; see Pricing and Plans and limits for values.
- `POST /api/v1/accounts` with `{"flag": "<name>"}`: add one flag without replacing the other parameters; duplicates are ignored and the route is rate-limited. This is the same path as `PUT /api/v1/accounts` with a different method — `push-flag` is the route name, not a path segment. Prefer it over `PUT` when only a flag must be added.
- `GET /api/v1/subscriptions`: subscription state and subscription plans with `availability` (`AllowPurchases`, `AllowRenewals`, or `NotRenewable`). `POST /api/v1/subscriptions/plan`, `POST /api/v1/subscriptions/cancel`, `POST /api/v1/subscriptions/resubscribe`: change, cancel, or undo a pending change. `GET /api/v1/subscriptions/payment-methods` and `POST /api/v1/subscriptions/payment-methods/portal`: saved cards and a short-lived management link. See `situations/manage-subscription.md`.
- `POST /api/v1/accounts/roll-salt`: roll the hook salt. Destructive: invalidates existing worker and integration validation secrets.

## Plan And Administrator-Managed Data

- Use `Custom` as the current plan name in balance responses and `X-Authenticated-Account-Plan`. Update integrations that still compare against the former `Reseller` name.
- Do not infer unlimited rate limits from `Custom`; its rate limits are administrator-configured. Consult [Pricing](https://docs.aivax.net/docs/pricing) and [Plans and limits](https://docs.aivax.net/docs/limits), and ask the administrator about account-specific terms.
- Legal contact information, the negotiated agreement, negotiated pricing, billing start, and pending plan changes are administrator-managed. They are not part of `parameters`, cannot be changed through `PUT /api/v1/accounts`, and are not exposed as editable fields. Route correction requests to an authorized administrator; do not guess administrative endpoints or permissions.
- Treat negotiated terms and legal identity data as confidential. Do not copy them into logs, shared skills, or unrelated reports.
- `Custom` plans are managed by the AIVAX team; the subscription endpoints reject plan changes for them.

## Privacy Settings

- Accounts created through sign-up start with conversation logging, RAG logging, and semantic data collection off, zero data retention off, and special providers on. The defaults below apply to a `parameters` object that omits the setting, such as in `PUT /api/v1/accounts`.
- `parameters.allowConversationsLogging` (default on): stores conversation records. Turning it off removes the evidence used by `references/observability/`.
- `parameters.allowRagLogging` (default on): stores RAG search transactions (queries, matches, scores, timing, cost) shown by the collection transaction endpoints. Turning it off removes the evidence used by `references/rag/` diagnostics.
- `parameters.zeroDataRetentionOnly` (default off): restricts integrated text inference to providers whose catalog `dataCollection` is `Zero`. A model without such a provider fails with a client error before inference and without charge; choose another model or turn the setting off. It is enforced on integrated-model gateway and chat-completion routing; BYOK gateways and other generation endpoints are not documented as covered.
- `parameters.allowSpecialProviders` (default off when omitted): lets `Cheapest`, `Fastest`, and `Quality` routing consider discounted special providers whose serving conditions are less transparent. `Balanced` does not select them automatically; `Special` considers both regular and special providers. An explicit provider tag in `allowed_providers` or the model name can select a special provider under any preference, even when this setting is off. Zero data retention restrictions still apply. A model offered only by special providers fails when they are excluded.
- `parameters.asyncGenerationsEnabled` (default on): lets the account queue and run `async` generations. When off, queueing returns `403` and already queued generations stay stored without running. See `references/resilience/situations/async-generation.md`.
- A chat completion can also send `allow_logging: false` to skip the conversation record for that call. The account setting still applies.
- Changing any of these affects availability or audit evidence: require explicit user approval, and verify with a test call.

## Console Sign-In And Two-Factor Authentication

Two-factor authentication (TOTP) protects console sign-in only. API keys (`sk-aiv-acc`, `pk-aiv-`) are not checked against it, so integrations and automation keep working when 2FA is enabled, removed, or the login key is reset.

- `POST /api/v1/auth/login` takes `loginKey` and optional `totpCode`. With 2FA on, a call without a code returns `requiresTwoFactor: true` and no session; repeat it with the six-digit code. A successful login returns a 180-day console session token, not an API key.
- `POST /api/v1/auth/recovery` e-mails a one-time sign-in link and a login-key reset link (one hour); the reply is the same for unknown e-mails. `recovery/sign-in` follows the same 2FA step; `recovery/reset-key` e-mails a new login key.
- `GET /api/v1/accounts/security`: whether 2FA is enabled and authenticator names. `POST /api/v1/accounts/security/totp` returns a pending secret and `otpauth` URI once (10 minutes); `POST .../totp/confirm` stores it after a valid code, plus a current code when another authenticator exists. `POST .../totp/<key-id>/remove` needs a current code; removing the last authenticator disables 2FA.
- `POST /api/v1/accounts/login-key/reset` and `recovery/reset-key` sign out every console session but do not revoke API keys and keep 2FA enabled.
- An agent cannot complete these steps without the user's authenticator or mailbox. Do not request, store, or print TOTP secrets, `otpauth` URIs, codes, login keys, or recovery links; send the user to the console.

## Public Key Restrictions

A public key is limited by permission, not by a route list: it can call only routes whose required permissions are within `InferenceText`, `InferenceGenerations`, and `RagRead`. Anything that also requires `ResourcesRead`, `ResourcesWrite`, `RagWrite`, `Account`, or another permission returns `403`. In practice:

- RAG search (`/api/v2/query`, `/api/v2/query/similar`, `/api/v2/query/browse`, and the deprecated `/api/v1/query`) and RAG answer generation (`/api/v1/answer`).
- Routes under `/api/v1/generations/` that require only `InferenceGenerations`, such as speech, speech-to-text transcription, image generation, media descriptions, classification, extraction, summarization, translation, decisions, and instruction refinement. Routes that also require `ResourcesRead` (such as validations) are not available.
- Chat completions with stripped tool surfaces (no MCP sources, no protocol functions, no built-in tools, no Bash, no skills, no sentinel options).

Public keys are rate limited per key and per client address, and calls are billed to the account. Do not expose a public key on a page that lets visitors reach costly generation routes without your own limits.

When a public key calls chat completions, the `model` must be a full AI Gateway UUID. Direct integrated-model calls and gateway slug lookup are disabled.

## Hook Salt

AIVAX can authenticate outbound requests to your services (workers, protocol function callbacks). The `X-Request-Nonce` header is a BCrypt hash derived from the account hook salt. Rolling the salt invalidates existing worker and integration validation secrets; only do this when the salt is suspected to be compromised.

## Cost Awareness

Balance, usage, and plan drive the cost of every operation. Inspect them before starting a large job, a model swap, or a batch run. Do not copy commercial figures or account-specific terms into skills; consult the current Pricing and Plans and limits pages.

## Validation

- The key list reflects the new key.
- The new key works end-to-end before the old key is deleted.
- The balance and usage views are accessible.
- After an immediate plan change, verify the current plan in the subscription and balance responses. For a scheduled downgrade or cancellation, verify the pending change in the subscription response while the current plan remains active.
- After a `PUT /api/v1/accounts`, a test call confirms the intended behavior (for example, a zero data retention restriction).
- The salt roll is reflected in the next hook validation.

## Limits

- A key with a negative duration does not expire. Use this carefully.
- Expired keys are rejected by authentication and are later removed by cleanup jobs.
- The salt roll is irreversible. There is no "un-roll" endpoint.

## Escalation

- A key is compromised: load `situations/create-and-rotate-keys.md` and rotate immediately.
- A secret leaked in a log or final response: load `situations/secret-hygiene.md` and rotate the affected credentials.
- Balance is low: load `references/cost-monitoring/situations/optimize-spend.md` and send the user to the account console for a top-up. The payments API can quote card or, when enabled, cryptocurrency top-ups; a crypto checkout has variable fees and may cost more than its quote. Only the chosen top-up amount is credited. Never create payment invoices on the user's behalf.
- A subscription renewal failed or an invoice is open: load `situations/manage-subscription.md`.
- The salt must be rolled: load `situations/create-and-rotate-keys.md` (the salt section) and confirm approval.
- The request fails with 429 or a transient error: load `references/resilience/` and classify before retrying.
