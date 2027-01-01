# Model Catalog

How to discover and compare AIVAX models for a text-inference task. The catalog is a moving target; treat the live call as the source of truth and this file as the decision shape.

## Discovery

MCP:

```text
aivax_list_models({ "name_filter": "gpt 5 mini" })
```

Fallback HTTP:

```text
GET https://inference.aivax.net/v1/models
```

The response is OpenAI-compatible: `{ "object": "list", "data": [ ... ] }`. Each entry has `id`, `object`, `created`, and `owned_by`. Gateway entries can be used as the `model` value in chat completions.

Use `GET /v1/models?filter=<URL-encoded-model-name>` for a model family and its dated snapshots, ordered by closest match and then newest snapshot. This is not a substring search: matching ignores the vendor prefix and normalizes name separators, so inspect the returned IDs rather than assuming the filter pins a vendor.

For public background on model labs and inference providers, `GET /api/v1/information/model-profiles.json` maps slugs to profiles. Look up a lab by its model prefix without `@` or a provider by its catalog tag; a profile may be absent.

For integrated models, discover provider tags in `_details.provider_model.providers[].tag`. Use these exact tags in `routing_options.allowed_providers` or gateway `parameters.allowedProviders`; do not invent tags from vendor display names. In `GET /api/v1/information/models.json` the routing tag is `routingTag`; its `tag` field is the raw provider tag and can differ (for example `/` instead of `-`). Offers served through OpenProviders use routing tags prefixed with `openproviders.` (such as `openproviders.notholy`); existing `allowed_providers` lists that still name the legacy `notholy` tag keep working. Provider `name` values in both catalogs are public names without internal routing markers. `GET /api/v1/information/models.json?name=<model-name>` returns only the closest integrated model, using the same normalization as `/v1/models?filter=` (exact name or a dated snapshot), or an empty list when none matches. That catalog no longer returns `modelName` on providers, and `GET /api/v1/information/speech-models.json` no longer returns `providerModel`. Do not look for upstream IDs or provider base URLs in public catalogs or MCP model listings. Provider order limits the candidate pool before the routing preset chooses within it.

Confirm these names in the live catalog before recommending them. `@z-ai/glm-5.3-flashx-legal` accepts text, image, and video, supports tools and structured output, and publishes reasoning efforts `max`, `high`, and `low`. `@particle-ai/particle-1` accepts text and images, supports tools, and publishes reasoning efforts `max`, `xhigh`, `high`, `medium`, `low`, `minimal`, and `none`. Neither name accepts an inline `#routing` suffix. `@qwen/qwen3.8-flash` accepts text, images, and video, supports tools and structured output, and has a 262,144-token context. `@google/gemini-4-helium` (the legacy `@google/gemini-helium` name still resolves to it) accepts text, image, audio, video, and file input with tools, structured output, and reasoning efforts `xhigh`, `high`, `medium`, `low`, and `minimal`. `@meta/muse-glimmer-1.5` accepts text, image, and video input with tools, structured output, and reasoning efforts `xhigh`, `high`, `medium`, and `low`. Both have a 1M-token context window.

Subscription models are integrated models whose names start with `@aivax-subscription/`. They are billed to the plan's subscription model allowance instead of the balance and ignore `temperature` (do not tune it). Subscription models use the full context window of the base model. Check `contextWindow` in the live subscription catalog, not `maxOutputTokens`, which limits only the response. Confirm `@aivax-subscription/glm-5.4` (coding flagship, text only) in the live catalog. `@aivax-subscription/pareto-high` and `@aivax-subscription/pareto-low` select from the pool of integrated chat models: Low is chosen first and High from the remaining models, so the two tiers resolve to different models. When a tier has no usable offer, that tier returns 503 (temporarily unavailable); retry later instead of downgrading to another tier. Check the catalog for capabilities and reasoning efforts before use; see `references/account/situations/inspect-balance-and-usage.md` for the allowance behavior.

## Decision Fields

For every candidate model, capture the following decision axes before recommending it. These are comparison labels, not guaranteed JSON field names: MCP and HTTP catalogs differ. Read the returned capabilities and provider metadata, and verify unfamiliar fields with `aivax_search_context`.

| Field | Why It Matters |
| --- | --- |
| `provider` and `name` | Whether the model is integrated (consumes AIVAX balance) or BYOK (consumes the provider key). |
| `context_window` | Maximum prompt+completion tokens. Plan context caps may be lower. |
| `max_output_tokens` | Maximum completion length. |
| `modality` | Text, image, audio, video, file. Mismatched modality fails or preprocesses. |
| `tools` | Whether the model supports function calling and which tool surface. |
| `structured_output` | Whether `response_format` / `response_schema` is supported. |
| `reasoning` | Whether the model has a reasoning phase; affects latency and cost. |
| `speed` | Latency class. Real-time workloads need a fast class. |
| `intelligence` | Quality class. Hard reasoning needs a high class. |
| `pricing` | Input, output, cached input, audio input prices per million tokens. |
| `plan_availability` | Whether the model is reachable for the account's plan line (Free, Enterprise, or Coding). |
| `flags` | Preview, deprecated, unstable, regional, BYOK-only. In `models.json`, `flags.isDeprecating` is true only for an explicitly deprecated model. In `/v1/models`, `_details.provider_model.is_deprecated` is also true for a model released more than 12 months ago. |
| `cache` | Whether the model supports cached input (lower cost on repeated prefixes). |

## Compare Two Candidates

Use this skeleton when the agent must recommend one model over another.

```text
candidate_a:
  name: <name>
  context_window: <tokens>
  modality: <list>
  pricing:
    input_per_mtok: <usd>
    output_per_mtok: <usd>
    cached_input_per_mtok: <usd>
  speed: <class>
  intelligence: <class>
  tools: <bool>
  structured_output: <bool>
  reasoning: <bool>
  plan_availability: <list>
  flags: <list>
candidate_b:
  <same shape>
decision:
  recommended: <a|b>
  rationale: <one or two lines>
  expected_cost_delta: <estimate>
  expected_quality_delta: <estimate>
```

## Pricing Rules Of Thumb

- Consult [Pricing](https://docs.aivax.net/docs/pricing) and [Limits](https://docs.aivax.net/docs/limits); do not assume fixed input, output, cache, or reasoning price ratios.
- Reuse stable prefixes when the selected provider supports input caching.
- Compare the actual input, output, audio, and reasoning usage for the workload before recommending a swap.

## When To Recommend A Swap

Recommend a model swap when:

- The current model is consistently more expensive than a cheaper model with the same capability floor.
- The current model is too slow for the workload (real-time, batch) and a faster model is available with acceptable quality loss.
- The current model lacks a required capability (modality, tool surface, structured output, context window).
- `flags.isDeprecating` or `is_deprecated` is true, or a preview flag was raised, and a stable alternative exists.

Do not recommend a swap when:

- The current model is the only one with the required capability.
- The quality delta is unknown and the workload is production.
- The expected saving does not justify retraining, retesting, or rollback risk.

## Caveats

- `aivax_list_models` is a live call. Do not cache the result across sessions; the catalog changes.
- Verify that the account plan permits the selected model and workload; a listed ID alone does not establish eligibility.
- Gateway entries in the model list are usable as `model` in chat completions, but they are not the model itself; the gateway's model, instructions, and skills apply.
