---
name: aivax-platform-rules
description: Cross-cutting rules for AIVAX work — which tool to call, how to mutate safely, how to interpret errors, how to discover capabilities when the MCP is not available. Load when the agent is about to make an account-scoped call, mutate a resource, or read an error message that does not match any single sub-skill.
---

# Platform Rules

This sub-skill is transversal. It does not own a specific capability; it owns the rules every other AIVAX sub-skill relies on. If a sub-skill conflicts with this one, this one wins for cross-cutting rules; the sub-skill wins for its specific contract.

## Operating Files

- `tool-selection.md`: how to map an intent to a tool call (MCP or HTTP).
- `safe-mutations.md`: required sequence for any account mutation, plus approval gates.
- `error-handling.md`: how to interpret status codes, error classes, and rate limits.

## Scope Boundary

Operate AIVAX through the user's account surface (MCP tools, account APIs, public docs, and live resources). Do not use local AIVAX source code, repositories, deployment scripts, database models, or server internals to decide what to do on an account unless the user explicitly asks for source-code work.

## Core MCP Contract

When the AIVAX Account Management MCP is configured, the three core tools are:

- `aivax_invoke_function` — invoke any account-scoped AIVAX API with a hostless path such as `/api/v1/ai-gateways` and an optional JSON `body`. The server forwards the current authorization.
- `aivax_list_models` — list integrated models and AI gateways with capabilities, pricing, context window, modality, and flags. Use `name_filter` for focused discovery. Flags include `available-to-current-plan` / `unavailable-to-current-plan`: models differ by plan line (Free, Enterprise, Coding), so check them before recommending a model to a different account.
- `aivax_search_context` — search AIVAX documentation and API reference before acting on unfamiliar fields, endpoints, enums, or behaviors. Use `search_type: "api-function-reference"`, `"documentation-manual"`, or `"all"`.

If a tool is unavailable in the current client, use only an equivalent authenticated MCP or account API surface exposed by that client. Ask the user for the base URL and authorization mechanism when neither is configured.

## Fallback HTTP Contract

When the MCP is not available, use direct HTTPS calls to `https://inference.aivax.net`. Authenticate with one of:

- `Authorization: Bearer <API_KEY>` (preferred for server-to-server).
- `Authorization: Basic <base64(username:api_key)>`.
- `x-api-key: <API_KEY>` (for Anthropic-style clients).
- `?api-key=<API_KEY>` (only when the client cannot send headers).

For LLM-friendly responses, send `X-Response-Truncating: agent-optimized` on every call. Keep payloads compact and avoid media unless required.

## Workflow And Safety

The default workflow and the global safety rules live in `SKILL.md`. Follow them for every AIVAX task; this sub-skill adds the mutation, error, and tool-choice contracts below.

## Model Names

Public model names are `@provider/model-name`, lowercase. `provider` is the creator organization, not the host that serves the request. Send the `name` from `aivax_list_models` or the matching `GET /api/v1/information/*-models.json`. Do not invent a slug, and do not put a hosting or routing provider in the prefix.

- An alias ends with a `:marker` and points to one model. `:latest` tracks the newest version of that family. `@model-router/` is reserved for cross-family routing aliases; an alias can be retargeted (for example, `@model-router/google:budget` now resolves to Gemini Helium instead of Gemini 4 Hydrogen), so read `routingModel` in `GET /api/v1/information/models.json` or the alias description when the target matters. To keep a specific model and its pricing, use its concrete `@provider/model` name. A `:marker` on a non-alias name is a mode of that same model (currently `:pro`).
- Reranker selectors `none`, `lexical`, `rrf`, and `smart` stay unprefixed. Do not rename embedding model names; that re-queues documents.
- Public catalogs, MCP model listings, and chat-completion responses do not include upstream provider model IDs or provider base URLs. Route with `routingTag` or `tag`, not an upstream ID.
- If an existing configuration uses a retired name, look up its replacement in the current catalog for that modality before updating it. Do not guess the replacement by changing the prefix.

## Application Authorization

A third-party application obtains an application key (`sk-aiv-apk`) through OAuth. Do not call the internal `/api/v1/auth` login, recovery, or registration routes; they are omitted from the public API reference.

Create a request without authentication:

```json
POST /api/v1/auth/oauth
{
  "clientName": "My application",
  "reason": "Generate answers with your AI gateways.",
  "permissions": ["InferenceText", "InferenceGenerations"],
  "returnUrl": "https://example.com/oauth/callback"
}
```

- `clientName` is 3–64 characters and `reason` is 3–500 characters, after trimming. `returnUrl` must be an absolute `http` or `https` URL without credentials, a fragment, repeated query keys, or the keys `access_token`, `expires_in`, or `error`. It cannot point at the AIVAX console.
- Request at least one permission. Names are case-insensitive: `InferenceText`, `InferenceGenerations`, `ResourcesWrite`, `ResourcesRead`, `RagWrite`, `RagRead`, `ManagementAnalytics`, `Account`, `InferenceRealtime`, `WebUtilities`, `AccountIdentity`. `ManagementKeys`, `All`, `None`, and unknown names are rejected. Each route declares the permission it requires. A key missing that permission receives 403 naming the missing flags.
- The response is `authorizationUrl` and `expiresIn`. The request expires in one hour as reported by `expiresIn`, but it is retained for only ten minutes and can be used once. Send the account holder to `authorizationUrl`. Approval happens in the console; do not call an authorize route from the agent.
- On approval, the console redirects to `returnUrl` with `access_token` and `expires_in`. Denial redirects with `error=access_denied`. No refresh token is issued. The application key always includes `AccountIdentity` plus the approved permissions.
- List approved applications with `GET /api/v1/accounts/applications` (`id`, `name`, `permissions`, `createdAt`, `expiresAt`, `usedAt`). Revoke one with `DELETE /api/v1/accounts/api-key/<id>` after explicit approval. See `references/account/`.

## Registration Check

Account registration verifies a Cloudflare Turnstile token, not a reCAPTCHA score. The console form sends that token as `captchaToken`; the expected widget action is `register`. A failed check returns `Captcha validation failed. Please, try again later.` Do not script the undocumented registration route. Console OAuth approval uses the same Turnstile check with action `oauth_authorize`.

## Validation Checklist

A change is only "done" when all relevant items below are verified. Follow the resource-specific exceptions in [safe-mutations.md](./safe-mutations.md).

When marking selected notifications as read, skip the by-ID and listing checks. Verify HTTP 200 and `data.count` from `POST /api/v1/notifications/read`. Do not call `GET /api/v1/notifications` before or after the POST; it marks all notifications as read.

- The changed resource can be viewed by ID after the update.
- Related listings reflect the change.
- Gateway changes have a functional smoke test or recent conversation check.
- RAG changes have a retrieval query or transaction or quality-report check.
- Chat-client changes have a session, talk URL, or integration check.
- Batch changes have workflow, job, item, and export or item-view verification.
- Cost-sensitive changes include a before/after or expected cost impact.
- Secrets are not exposed in any output, log, or final response.
