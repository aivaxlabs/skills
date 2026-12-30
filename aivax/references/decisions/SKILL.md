---
name: aivax-decisions
description: Evaluate named noul, choice, score, box, and extraction questions against a shared state with a semantic decision model. Load when the agent must classify, route, score, extract a typed value, or locate an object in an image in one billed call instead of running a chat completion.
---

# Decisions

This sub-skill owns semantic decisions: one `POST` evaluates one or more named questions against a shared JSON `state` (or a conversation sent as `input`) and returns structured answers plus usage. It is a classifier/router/scorer, not a chat model — there is no stored history, no tools, and no free-text reply.

## When To Use

Use this sub-skill when the agent must evaluate a shared state against one or more fixed criteria in a single call: boolean triage (`noul`), picking one of several named categories (`choice`), grading intensity on an ordered scale (`score`), locating an object in an image (`box`), or extracting a typed value such as text, a number, a date, or an estimate (`extract_text`, `extract_number`, `extract_date`, `extract_estimate`).

Do not use this sub-skill for:

- Free-text generation, summarization, or multi-turn conversation. Use `references/text-inference/` instead.
- Document classification with grounding evaluation. Use `references/text-tools/` instead.
- Searching or reranking a knowledge base. Use `references/rag/` or `references/rerankers/` instead.

## Endpoints

- **Evaluate Decisions** (`POST /api/v1/generations/decisions`): the only endpoint. RAW envelope (no wrapping). Requires positive balance (`402` otherwise).

Request shape:

```json
{
    "model": "@typesafe/jev-1.14",
    "state": "Help! My payouts have been failing for 3 days.",
    "questions": {
        "is_urgent": {
            "type": "noul",
            "instructions": "Does this message convey urgency?",
            "criteria": { "true": "Explicitly time-sensitive", "false": "No urgency expressed" }
        },
        "department": {
            "type": "choice",
            "instructions": "Which team should handle this?",
            "criteria": { "billing": "Money, payouts, invoices", "support": "General help requests" }
        },
        "frustration": {
            "type": "score",
            "instructions": "How frustrated is the customer?",
            "criteria": ["Calm", "Frustrated", "Very angry"]
        }
    }
}
```

`model` must exactly match a catalog `name` or a listed `aliases` entry, including `@`. Discover both with `GET /api/v1/information/decisions-models.json?includeRouters=true`. Do not infer an alias from its spelling; pin a versioned canonical name when you need a fixed version.

Use `@aivax/auto` for standard automatic selection among compatible models, or `@aivax/auto-lite` to prefer the lowest input price among compatible models. If no model passes the compatibility filters, the API returns 400; adjust the request or check the catalog instead of retrying unchanged. A candidate that rejects the input as too large or unprocessable (413/422 from the provider) does not end the request: the router tries the next compatible candidate, and a later candidate can still succeed after an earlier temporary failure. Only when every tried candidate rejects the input that way, with no temporary failure or timeout among them and the routing deadline not expired, does the API return 400 with the last provider's message. If no tried candidate succeeds and at least one failed temporarily or routing ran out of time, the API returns 503 even when other candidates rejected the input, so automatic routing does not always end in 400; retry with bounded backoff in that case. Check model-specific limits before sending; pin a specific model if the workflow depends on its limits or scoring behavior.

`maxImages` tells how many images a model accepts per request (`0` means text-only). Catalog `capabilities` lists the question types (`noul`, `choice`, `score`, `box`, and the extraction types the model declares in `extractionTypes`) and the accepted media (`imageinput`, `audioinput`, `videoinput`, `fileinput`). `state` is any present JSON value (including `null`, an empty string, object, or array) evaluated by every question. Recent catalog addition to confirm in the live listing before use: `@baseten/bison-1` (text and images, calibrated probabilities for `noul`, `choice`, and `score`).

To decide over a conversation, send `input` instead of `state`: a non-empty array of OpenAI-style messages (`role` plus string or multipart `content`). The API turns it into a `state` array whose first item is the conversation as text, followed by every non-text part of the messages as its own media item, validated by the same media rules below. Sending both `input` and `state` returns 400.

Multimodal models also take media parts in a `state` that is a top-level array, mixed with plain-string text items; media nested inside objects is not read:

- Image (`maxImages` above `0`): `{ "type": "image_url", "image_url": { "url": "data:image/png;base64,..." } }`. Only base64 data URLs of `image/png`, `image/jpeg`, or `image/webp`; remote URLs are never fetched. Images sent to a text-only model, more images than `maxImages`, or any other image URL return 400.
- Audio (`audioinput`): `{ "type": "input_audio", "input_audio": { "data": "<raw base64>", "format": "wav" } }`. `data` is raw base64 without a `data:` prefix; `format` is one of `wav`, `mp3`, `mpeg`, `m4a`, `mp4`, `aac`, `aiff`, `aif`, `flac`, `ogg`, `opus`, or `webm`.
- Video (`videoinput`): `{ "type": "video_url", "video_url": { "url": "data:video/mp4;base64,..." } }`. Only base64 `data:video/*` URLs; remote URLs are not fetched.
- Document (`fileinput`): `{ "type": "file", "file": { "file_data": "data:application/pdf;base64,...", "filename": "doc.pdf" } }`. `file_data` is a base64 data URL or a public `https://` URL.

Audio, video, or documents sent to a model without the matching capability return 400, so check the catalog before attaching media. `questions` is a non-empty object keyed by question name (names cannot be empty). Each of `noul`, `choice`, and `score` needs non-empty `instructions` plus `criteria`: an object with non-empty `true`/`false` strings for `noul`, a non-empty object mapping choice names to non-empty descriptions for `choice`, or a non-empty ordered array of non-empty strings for `score` (starting at index 0).

- `box` needs a PNG or JPEG image in `state` and non-empty `instructions`, without `criteria`. The answer is normalized `top`, `bottom`, `left`, and `right` fractions from the top-left corner.
- Extraction types (`extract_text`, `multi_extract_text`, `extract_number`, `extract_date`, `extract_estimate`) accept optional string `instructions` and an optional `criteria` object; `extract_estimate` requires numeric `min` and `max`. Extraction questions do not accept inline media in `state`. The answer carries a typed `value`, or `null` when nothing matched. Only the types listed in the model's `extractionTypes` are accepted.

Any other `type` returns 400.

Illustrative response for the request above (`id`, `model`, `provider`, `answers` keyed by question name, `usage`; scores and usage are examples, not measured results):

```json
{
    "id": "d_example",
    "model": "@typesafe/jev-1.14",
    "provider": "<provider>",
    "answers": {
        "is_urgent": { "type": "noul", "noul": 0.97 },
        "department": { "type": "choice", "choice": "billing" },
        "frustration": {
            "type": "score",
            "score": 1.1,
            "legend": { "0": "Calm", "1": "Frustrated", "2": "Very angry" },
            "probabilities": { "0": 0.2, "1": 0.5, "2": 0.3 }
        }
    },
    "usage": { "input_tokens": 120, "output_tokens": 16, "cost": 0.00001 }
}
```

Answer fields by type: `noul` carries a numeric result for the true criterion, not a Boolean; `choice` carries the selected choice identifier; `score` carries a numeric result on the model's scale; `box` carries the normalized bounds; `extract_*` carries `value`. In this example, `score` is the expected zero-based level index (`0 × 0.2 + 1 × 0.5 + 2 × 0.3 = 1.1`), not a normalized value. `probabilities`, `legend`, and `confidence` are optional; never treat absence as zero. When present, `legend` maps score level indices to their descriptions. Keep the level order consistent and validate scoring semantics when changing models. `usage` carries `input_tokens`, `output_tokens`, and the actual billed `cost`. The API generates a new decision `id`. Response `model` is the public canonical identifier for the request: it can differ from a requested alias and, for automatic routing, identifies the router rather than the model it selected. Do not infer an underlying model from this field.

## Cost Awareness

- One request counts once against the account-level request rate limit, regardless of question count. Use `usage.cost` for the billed amount; a positive account balance is required even for a zero-priced model.
- Group related questions when they share a state and fit the selected model's limits. Compare actual token usage and cost rather than assuming grouping is cheaper.
- Prefer decisions over a chat completion when the output is a label, a pick, or a number rather than prose; compare actual usage and cost for your selected model.
- Record the decision `id`, model, and `usage` (tokens + cost) alongside the answers so cost spikes stay attributable. For spike analysis, load `references/cost-monitoring/`.

## Validation

- Confirm every requested question name appears in `answers` and each answer `type` matches the requested `type` before acting on the result.
- On `box`, the coordinates are fractions of the image, not pixels; multiply by the image dimensions before drawing or cropping.
- On extraction, treat a `value` of `null` as "not found", not as an empty string or zero.
- Treat a missing `probabilities`/`confidence` as "not supplied", not as zero. Do not threshold on a field that is absent.
- On `score`, use the requested ordered levels and any returned `legend` to interpret the value; do not assume every model reports a normalized score.

## Limits

- Unknown `type` values, extraction on a model that does not list that type, `box` without a PNG/JPEG image or with `criteria`, inline media in an extraction request, `extract_estimate` without numeric `min`/`max`, missing both `state` and `input`, both sent together, an empty or non-array `input`, missing/empty `model`, `instructions`, or `criteria` for `noul`/`choice`/`score`, and empty question names or choice names return 400. A present empty `state` is valid. Fix invalid payloads rather than retrying unchanged.
- Unknown model returns 400. Check the exact registered identifier (including `@`) in the decision-model catalog before retrying. Catalog entries change: a model may gain a newer canonical name and keep the old one as an alias, so prefer the returned canonical `name` and re-read the catalog instead of hardcoding identifiers.
- A provider that rejects the request contents (for example an over-long state) is reported as 400 with the provider's message, not as a retryable failure. Among upstream request-content rejections, HTTP 413 and 422 trigger fallback under `@aivax/auto`/`@aivax/auto-lite` (the router tries the next compatible candidate, so the final result depends on the remaining candidates); HTTP 400 does not.
- Missing or invalid API key returns 401; insufficient balance or quota returns 402. Top up or switch credentials; do not retry the same call.
- Account-level rate limits are shared across API keys and models: a request above the limit returns 429 before evaluation. Back off rather than switching keys on the same account.
- Context, question, option, and payload limits vary by model. Consult the [semantic decision model limits](https://docs.aivax.net/docs/data-processing/decisions.html#model-specific-limits) and the [Models catalog](https://aivax.net/models#decisions) rather than applying one model's limits to all.
- `score` criteria order defines the indexed levels. Reordering levels changes the meaning of past scores.

## Escalation

- The task needs prose, tools, or conversation: load `references/text-inference/`.
- The task needs grounded classification of retrieved documents: load `references/text-tools/`.
- The decision result looks wrong (bad labels, drifted scores): re-check `instructions` and `criteria` wording first; only then escalate to `references/observability/` with the decision `id` and the exact request payload.
- The failure is a rate limit or transient provider error: load `references/resilience/`.
