---
name: aivax-ai-gateways
description: Design, configure, and safely edit AIVAX AI Gateways — the configured runtime that aggregates model, instructions, RAG, skills, tools, MCP sources, multimodal preprocessing, and OpenAI-compatible inference behavior. Load when the agent must create a new gateway, attach skills or tools, or change a gateway's parameters.
---

# AI Gateways

This sub-skill owns AIVAX AI Gateways. A gateway is the configured runtime for an assistant: it chooses the model, sets the system instruction, attaches RAG collections, exposes tools and skills, and exposes an OpenAI-compatible endpoint. Most production AIVAX work goes through a gateway.

## Operating Files

- `situations/design-gateway.md`: design a gateway from scratch.
- `situations/attach-skills-and-tools.md`: attach skills, MCP sources, protocol functions, and built-in functions to a gateway.
- `situations/edit-gateway-safely.md`: edit a gateway's parameters with the smallest safe change.
- `situations/inspect-routing.md`: report the configured route and the route observed in recent conversations.
- `situations/debug-failed-request.md`: debug one failed, empty, or wrong-model gateway request.

## When To Use AI Gateways

Use this sub-skill when the agent must:

- Create a new gateway for a new assistant or use case.
- Attach or detach a skill, an MCP source, a protocol function, or a built-in function.
- Edit a gateway's parameters (model, instruction, RAG settings, context, output limits).
- Inspect a gateway's current configuration and recent behavior.

Do not use this sub-skill for:

- A direct chat completion (load `references/text-inference/`).
- A RAG-only operation (load `references/rag/`).
- A skill-only operation (load `references/skill-development/`).

## Gateway Concept

A gateway has:

- `name`: a human-readable name.
- `parameters`: the configuration object. Most parameters are at the top level of `parameters`; some are nested (e.g. `moderationParameters`).
- `parameters.baseAddress`: `@integrated` for AIVAX managed models, or an external OpenAI-compatible endpoint.
- `parameters.modelName`: a model returned by `aivax_list_models` or a gateway slug (private keys only).
- `parameters.routingOption` and `parameters.allowedProviders`: integrated-model provider selection. `routingOption` is nullable: `null` inherits the account's `defaultRoutingOption`, which falls back to `Balanced` only when the account sets none — so an explicit `Balanced` is not the same as inheriting, and do not rewrite a `null` inheriting value to `Balanced` when patching unrelated fields. `allowedProviders` defaults to `["*"]`. Provider tags are tried in order, and `"*"` allows any provider. See `references/text-inference/model-catalog.md` before restricting providers.
- `parameters.systemInstruction`: the base behavior of the gateway.
- `parameters.knowledgeCollections`: collection IDs queried before model call.
- `parameters.rerankerName`: the reranker for RAG. Default is Reflex (`@aivax/reflex:latest`). See `references/rerankers/`.
- `parameters.skills`: flat list of AIVAX skill IDs. No native priority or primary skill concept.
- `parameters.mcpSources`, `parameters.protocolFunctions`, `parameters.protocolFunctionSources`: external capabilities.
- `parameters.builtinFunctionsOptions`: options for built-in web search, image generation, memory, and related tools.
- `parameters.sentinelOptions.enabledFunctions`: built-in tools exposed through Sentinel reasoning.
- `parameters.enableBash` and `parameters.bashOptions`: controlled virtual Bash behavior. `bashOptions.toolList` takes case-insensitive runtime tool names or `*`/`?` wildcard patterns (for example `web_*`, matching `web_search`), interpreted by `bashOptions.toolExclusionMode`: `WhiteList` moves only matching tools into the shell, `BlackList` keeps matching tools as direct model functions and moves the rest. `shell` and `read_skill` are always reserved; `allowDataPersistence` needs a user external ID to persist files. `allowInternetAccess` (default `true`): set `false` to remove the network commands (`curl`, `wget`, `ping`) from the shell.
- `parameters.timeZone`: IANA time zone in which the model reads and writes dates and times (`get_date_time`, scheduled messages, recurring jobs, and the Bash tool). Defaults to `America/Sao_Paulo`; invalid identifiers are rejected. A request-level `time_zone` overrides it for that call. Set it to the end users' zone so cron expressions and unzoned schedule times mean what they expect.
- `parameters.toolContextCount`: how many previous tool results stay in context.
- `parameters.contextMaximumSize` and `parameters.contextOverflowAction`: cap and handle long context.
- `parameters.moderationParameters`: safety thresholds and `mode`. `LayeredGuardrail` (the default) classifies the conversation before inference and blocks flagged requests. `SelfAssessment` makes the gateway model enforce the policy itself and requires a model that supports function calling; otherwise the request fails before inference. Do not send the internal refusal tool from the client. If every layered classifier fails, the runtime forwards safety instructions to the primary model instead of failing open.
- `parameters.multimodalResolverParameters`: per-media engines that convert selected inputs into text. This replaces the deprecated `parameters.enabledMultimodalFeatures`; see `references/multimodal/`.
- `parameters.queryStrategy`: `Plain`, `Concatenate`, `FullRewrite`, `UserRewrite`, or `QueryFunction`.
- `parameters.knowledgeBaseMaximumResults`: number of documents injected.
- `parameters.knowledgeBaseMinimumScore`: similarity cutoff.
- `parameters.knowledgeUseReferences`: include referenced parent documents.
- `parameters.knowledgeUseMetaDescriptions`: include metadata descriptions in retrieved context.
- `parameters.temperature`, `parameters.topP`, `parameters.presencePenalty`, `parameters.frequencyPenalty`, `parameters.stop`, `parameters.maxCompletionTokens`, `parameters.reasoningEffort`, `parameters.verbosity`: sampling and output. A model that does not accept a setting (for example `temperature` on some subscription models) rejects a gateway that sets it; remove the field.
- `parameters.userPromptTemplate`, `parameters.assistantPrefill`, `parameters.includePrefillingInMessages`: prompt shaping.
- `parameters.systemInstructionsSources`: external text resources appended to the system prompt. Final order is deterministic: base `systemInstruction`, then MCP-source instructions, then the sources in array order. Put the most important source first and do not rely on fetch speed.
- `parameters.hideToolsWithoutSkill` and `parameters.alwaysVisibleTools`: with the flag on, a skill's `allowedToolsNames` become visible only after a `read_skill` call that actually returned that skill's content. Blocked, rejected, or failed `read_skill` calls expose nothing. Only the latest `read_skill` result counts, so activate every needed skill in one call; a later call (including one with an empty `skills` list) replaces the earlier visible set. `read_skill` and `alwaysVisibleTools` stay visible.

## Endpoints

- `POST /api/v1/ai-gateways`: create a gateway.
- `PATCH /api/v1/ai-gateways/<id>`: edit a gateway. Top-level gateway fields and top-level `parameters` fields are shallow-merged; send only the fields that should change.
- `GET /api/v1/ai-gateways`: list gateways. Add `?filter=<value>` to search by gateway name, model name, slug, or ID.
- `GET /api/v1/ai-gateways/<id>`: view one gateway.
- `DELETE /api/v1/ai-gateways/<id>`: delete a gateway. Requires explicit approval.

Attach a skill with a minimal patch:

```json
PATCH /api/v1/ai-gateways/<id>
{
  "parameters": { "skills": ["<skill-id>"] }
}
```

Arrays are usually replacements during patching; include the complete intended list rather than only the new entry.

## Public vs Private Keys

Public keys (`pk-aiv-`) can call chat completions with the full AI Gateway UUID. Direct integrated-model calls and gateway slug lookup are disabled. MCP sources, protocol functions, built-in tools, Bash, skills, and sentinel options are stripped from the request. Only these parameters are accepted: `model`, `messages`, `prompt`, `temperature`, `top_p`, `top_k`, `seed`, `tools`, `reasoning_effort`, `max_completion_tokens`, `stream`, `conversation_token`, and its deprecated alias `idempotency_key`.

Private-key chat-completion requests may set `routing_options.preset` (`Balanced`, `Cheapest`, `Fastest`, `Quality`, or `Special`) and `routing_options.allowed_providers` without changing the saved gateway. Omitted values inherit its configuration. The deprecated `routing_preset` is still accepted, but `routing_options.preset` takes precedence. Public keys cannot send either routing extension.

## Cost Awareness

A gateway is the dominant cost driver for most accounts. The model choice, the RAG settings, the tool surface, and the moderation level all affect cost. Load `references/cost-monitoring/` when investigating or optimizing.

## Validation

- The gateway view reflects the new configuration.
- A test conversation or inference smoke test produces the expected result.
- The linked chat clients, skills, and collections are still valid.
- Recent conversations do not show new errors or unexpected token growth.
- The trace ID is preserved.

## Limits

- `PATCH /api/v1/ai-gateways/<id>` shallow-merges top-level gateway fields and top-level `parameters` fields. Send only the fields that should change.
- Arrays are usually replacements during patching. Verify with `aivax_search_context` when the merge behavior is unclear.
- Public keys cannot use gateway slugs. Use the full UUID.
- Account-level `zeroDataRetentionOnly` applies to integrated gateways only: a model without a zero-retention provider fails with a client error naming the restriction, regardless of `allowedProviders`. BYOK gateways are unaffected. Chat completions accept `allow_logging: false` per request to skip conversation logging (private keys only); gateway edits are not needed for it.

## Escalation

- A new gateway is needed: load `situations/design-gateway.md`.
- A skill or tool must be attached: load `situations/attach-skills-and-tools.md`.
- A worker endpoint must be implemented or debugged: load `references/gateway-workers/`.
- A protocol function must be defined or served: load `references/protocol-functions/`.
- A parameter must be edited: load `situations/edit-gateway-safely.md`.
- Which model, skills, collections, tools, or providers are actually active: load `situations/inspect-routing.md`.
- One request failed, returned no answer, or used the wrong model or tool: load `situations/debug-failed-request.md`.
- A gateway is failing, slower, or lower quality than before: load `references/observability/situations/diagnose-degradation.md`.
- A gateway is expensive: load `references/cost-monitoring/situations/investigate-cost-spike.md`.
