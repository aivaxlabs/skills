---
name: aivax-text-inference
description: Run text inference on AIVAX — model selection, chat-completion messages, streaming, tool calls, function calling, structured output, retries, and fallbacks. Load when the agent is generating, transforming, or analyzing text with a hosted or BYOK model through AIVAX.
---

# Text Inference

This sub-skill owns everything about generating text with AIVAX models: choosing a model, building messages, streaming, calling tools, parsing structured output, and handling errors. The OpenAI-compatible endpoint is the surface; the contract is what the agent should expect and produce.

## Operating Files

- `model-catalog.md`: how to query and interpret `aivax_list_models` and the public model listing.
- `situations/choose-model.md`: pick a model for a given task, cost, latency, quality, and modality floor.
- `situations/build-messages.md`: compose a messages array for a chat completion.
- `situations/stream-and-collect.md`: handle SSE streaming, partial outputs, and finalization.
- `situations/inference-with-tools.md`: tool calling, function definitions, tool result handling.
- `situations/structured-output.md`: response schema, JSON Healing, response_format, json_only.
- `situations/fallback-and-retry.md`: model swap, exponential backoff, and cost-aware retries.

## When To Use Text Inference

Use this sub-skill when the agent needs to:

- Generate text from a prompt, a messages array, or a chat history.
- Call a hosted model directly (no gateway) for one-off or experimental work.
- Build a chat completion through an AI gateway (the gateway is the contract; this sub-skill owns the model and message contract).
- Run inference with tool calls, function calling, or structured output.
- Stream a response to the user or another system.

Do not use this sub-skill for:

- Generating images (load `references/image-generation/`).
- Generating or transcribing audio (load `references/speech/`).
- Realtime bidirectional voice (load `references/voice-realtime/`).
- Classifying or segmenting text (load `references/text-tools/`).
- Retrieving from a knowledge base (load `references/rag/`).
- Configuring a gateway (load `references/ai-gateways/`).

## Endpoint

`POST /v1/chat/completions` (also exposed as `/api/v1/chat/completions`).

Two compatibility endpoints reach the same inference engine and are billed like chat completions: `POST /v1/responses` (OpenAI Responses) and `POST /v1/messages` (Anthropic Messages), also under `/api/v1/`. Both are stateless: send the full conversation every time. Responses rejects `previous_response_id`. Both accept only client function tools (no server or built-in tool types). Public keys may send only a short allowlist of fields and any other field is rejected. Messages rejects `file_id` references; send base64 or a URL. Errors use each protocol's own shape (see `references/platform-rules/error-handling.md`). The rest of this file describes chat completions.

The chat completions endpoint accepts OpenAI-compatible payloads plus AIVAX extensions:

- `model`: an integrated model name, an AI gateway UUID, or an AI gateway slug (private keys only). Use the current catalog `@provider/model` name from `aivax_list_models` or `GET /api/v1/information/models.json`. An integrated chat model name accepts an inline routing suffix after the first `#`: a preset (`Balanced`, `Cheapest`, `Fastest`, `Quality`, or `Special`), such as `@provider/model#cheapest`, or a provider tag such as `@provider/model#azure-us`. The suffix is removed before the provider call and is not returned in `model`. `routing_options` takes precedence over it. Image, speech, transcription, decision, and realtime names do not accept the suffix.
- `messages`: an OpenAI-compatible messages array. Multimodal content parts are described in `references/multimodal/`.
- `prompt`: alternative to `messages` for simple text completions.
- `stream`: `true` to receive SSE; `false` for a single response.
- `async`: `true`, or an object with `tags`, `webhooks`, and `timeout`, queues the call and replies `202` with a generation `id` instead of the completion. It cannot be combined with `stream`. See `references/resilience/situations/async-generation.md`.
- `temperature`, `top_p`, `top_k`, `seed`, `max_completion_tokens`, `reasoning_effort`, `stop`: standard sampling parameters. Some models, including some subscription models, ignore `temperature`; do not tune it there.
- `reasoning_effort`: take the value from the model's published list, `_details.provider_model.model_information.reasoningEfforts` in `/v1/models` (`modelInformation.reasoningEfforts` in `GET /api/v1/information/models.json`), in the order the source reports it. An empty list means no list is published, not that reasoning is unsupported. Some models reject the parameter outright; gateways fail validation when it is set for them.
- `tools`: an array of OpenAI-compatible tool definitions (function calling).
- `tool_choice` and `parallel_tool_calls`: optional controls for tool selection and parallel calls. Use a private key; AIVAX forwards these settings to the provider when the model supports them.
- `builtin_tools`: AIVAX-specific on-demand built-in tools (`WebSearch`, `Code`, `OpenUrl`, `Remember`, `ImageGeneration`, `XPostsSearch`, `GenerateDocument`, `GenerateWebPage`, `Request`, `DateTime`). Include `DateTime` in `builtin_tools.tools`, not the top-level `tools` array, to expose `get_date_time`.
- `time_zone`: optional IANA time zone, such as `America/Sao_Paulo`, used by `get_date_time`, the scheduling tools, and the Bash tool for this request only. It overrides the AI gateway `parameters.timeZone`, which defaults to `America/Sao_Paulo`. Independent of the browser time zone. Invalid identifiers are rejected. The old `builtin_tools.options.dateTimeTimeZone` option no longer exists.
- `user`: optional external user identifier attached to the gateway inference context.
- `extra_body`: provider-specific request fields, supported only with BYOK AI Gateways.
- `routing_options`: private-key-only integrated-model routing override, with `preset` (`Balanced`, `Cheapest`, `Fastest`, `Quality`, or `Special`) and ordered `allowed_providers` tags. `Special` includes regular and special providers and selects the lowest applicable combined input and output token price, breaking ties by reported stability; `Balanced` never uses special providers, and the other presets use them only when the account allows special providers in its settings. Omitted fields inherit the gateway's effective configuration: its explicit `routingOption` if it has one, otherwise the account's `defaultRoutingOption` (which falls back to `Balanced` only when the account sets none); `allowedProviders` defaults to `["*"]`. For a call queued with `async` that names a model directly, the default preset is `Cheapest`. Matching is case-insensitive; unknown presets, empty lists, or blank tags are rejected. Providers whose published context window cannot fit the input are skipped before the preset chooses. Include `"*"` last only when any-provider fallback is intended; otherwise the request fails if no listed provider is available. It does not change the saved gateway.
- `routing_preset`: deprecated preset override; `routing_options.preset` takes precedence when both are supplied. Public keys cannot send either routing extension.
- `rendering_mode`: set to `textual_blocks` to normalize reasoning into textual think blocks.
- `response_format` with `json_schema`: provider-compatible structured output.
- `response_schema`: AIVAX-specific structured output with JSON Healing.
- `json_only`: when the caller expects only the generated JSON, not the chat-completion envelope.
- `multimodal_resolver`: per-media engines (`imageEngine`, `audioEngine`, `videoEngine`, `fileEngine`) that convert selected inputs into text. It takes precedence over the deprecated `multimodal_preprocess` flags and the gateway's resolver configuration. See `references/multimodal/`.
- `conversation_token`: AIVAX-specific optional conversation identifier, up to 128 characters (not part of the OpenAI spec). Send the same value in every request of a conversation: AIVAX restores the server-side tool calls and results of previous turns and updates the same stored conversation record. When omitted, AIVAX generates one and returns it in the response `conversation_token`. It does not deduplicate inference execution; each request still executes.
- `idempotency_key`: deprecated alias for `conversation_token`. When both are sent, they must have the same value, or the request is rejected.
- `metadata`: a JSON object of string key/value pairs, stored with the conversation record for correlation. Keys starting with `_aiv` are reserved and dropped. MCP tool servers receive the request context (external user, call source, conversation token) in `params._meta`, and their tool discovery is cached per that context.
- `allow_logging`: optional boolean, default `true`. Send `false` to keep this request out of the account conversation logs; it then cannot be found in `references/observability/` afterwards, so use it only when that loss is intended. It does not change provider-side retention (see Limits). Private keys only.
- `tool_invocation_explanations`: when supported, expose tool-call explanations in the response. The explanation fields (`_tool_reason`, `_tool_goal`) are removed from the arguments before MCP tools and protocol functions are called, so handlers never receive them.

The response `id` and `choices[].message.id` are the AIVAX id of the assistant message, in the `aivx_` format; every streamed chunk carries the same id, and the last chunk carries `conversation_token`. Non-streaming responses also return `conversation_token` and `choices[].generated_messages`, every message created in the request, including intermediate assistant tool calls and server-side tool results. Send the assistant messages back with their `id` so AIVAX can restore that turn's server-side state.

For integrated models, the response includes the serving provider's routing tag in `provider`, next to `model`, including streamed chunks. BYOK gateways return `provider: null`. Use this observed value rather than inferring the provider from the requested model name. Public catalogs and responses do not include upstream provider model identifiers or provider base URLs. Do not read a removed `model_name` or `providerModel` field.

Recent catalog additions to confirm with `aivax_list_models` before use: `@z-ai/glm-5.3-flashx-legal` (legal-domain text model with image and video input, tools, and reasoning efforts `max`, `high`, `low`), `@particle-ai/particle-1` (coding model with image input, tools, and reasoning efforts `max`, `xhigh`, `high`, `medium`, `low`, `minimal`, `none`), `@google/gemini-4-helium` (legacy `@google/gemini-helium` still resolves), and `@meta/muse-glimmer-1.5`. Read capabilities, context, and pricing from the catalog. See `model-catalog.md`.

## Minimal Tool-Call Loop

```json
{
  "model": "<model-or-gateway>",
  "messages": [{ "role": "user", "content": "Find the order status for 123." }],
  "tools": [{
    "type": "function",
    "function": {
      "name": "get_order_status",
      "description": "Return current status for one order ID.",
      "parameters": {
        "type": "object",
        "additionalProperties": false,
        "required": ["orderId"],
        "properties": { "orderId": { "type": "string" } }
      }
    }
  }]
}
```

1. Validate each requested function name against the offered `tools` and validate arguments against the function schema.
2. Execute the handler with the least required data.
3. Resend the tool result as a `tool` message carrying the original tool-call identifier.
4. Call `/v1/chat/completions` again with the appended result so the model produces the final answer. See `situations/inference-with-tools.md` for the full pattern.

## Direct Call vs. Gateway

Decide explicitly:

- **Direct call** to an integrated model: use when the configuration is not reused, the prompt is one-off, or the agent is exploring. `model` is an integrated model name from `aivax_list_models`.
- **AI gateway**: required for BYOK and useful when the configuration (model, instructions, RAG, tools, skills, moderation) is reused across many calls or multiple users. The gateway UUID or gateway slug goes into `model`, not the BYOK provider's model name. The gateway supplies the reusable configuration, subject to supported request-level overrides.

When the user already maintains a gateway, the gateway is almost always the right choice. Direct integrated-model calls are for prototyping or for cases the gateway cannot express. Public API keys must use the gateway's full UUID.

For Chat Completions, `knowledge` searches collections with either an integrated model or a gateway. Any `knowledge` object requires a private API key with `RagRead`, even with `collections: []`. The `collections` array is required; its IDs are added to the gateway's collections without duplicates, and `[]` leaves the collection set unchanged. Omitted top-level knowledge settings inherit gateway values; supplying `query_strategy_options` replaces that options object rather than merging its fields.

## Modality

The endpoint accepts multimodal content parts: `text`, `image_url`, `video_url`, `input_audio`, and `file`. The model must support the modality unless `multimodal_resolver` converts that media type into text first. See `references/multimodal/`.

## Live Conversations

The chat-completion SSE stream is not the account's live conversation monitor. While a logged request is generating, `GET /api/v1/conversations/<id>` can return the in-progress snapshot, and `GET /api/v1/conversations/management/live` plus `GET /api/v1/conversations/<id>/sse` stream its status. Nothing is tracked when account or request logging is off. See `references/observability/`.

## Cost Awareness

Every inference call consumes balance, request quota, and possibly token-rate quota. Check [Pricing](https://docs.aivax.net/docs/pricing) and [Limits](https://docs.aivax.net/docs/limits) before recommending a model swap; do not assume fixed price ratios. See `references/cost-monitoring/`.

## Validation

- The response is a chat completion with a `choices[0].message` and (for non-streaming) a `usage` object.
- For streaming, the agent collects the SSE events, accumulates the assistant text, and parses the final `usage` block.
- For tool calls, the agent validates the function name and arguments before invoking the tool.
- For structured output, the agent validates the JSON against the schema. JSON Healing may have already corrected the output; do not assume the model produced valid JSON on the first try.
- The trace ID propagates through `metadata` for observability. See `references/composition/situations/cross-skill-observability.md`.

## Limits

- Unverified Free accounts have an input context cap. Confirm the selected model and prompt fit before sending; verified accounts and coding plans have no cap.
- Some models support only a subset of the parameters. Verify with `aivax_list_models` or `aivax_search_context`.
- The account option `parameters.zeroDataRetentionOnly` (set through `PUT /api/v1/accounts`, which replaces `parameters`: read first and preserve the rest) restricts integrated text inference to providers with zero data retention, before routing options are applied. A model with no such provider fails with a client error that names the restriction; choose another model or ask the account owner to change the setting. It does not affect BYOK gateways. Per-provider policy is in `technicalInfo.dataCollection` of `providers[]` in `models.json`.
- Public keys (`pk-aiv-`) cannot call integrated models directly. They call only the full AI Gateway UUID, with stripped tool surfaces.
- Tool calls inside a public-key call are limited to `tools` (OpenAI-compatible). `builtin_tools`, MCP sources, protocol functions, skills, and Bash are stripped.
