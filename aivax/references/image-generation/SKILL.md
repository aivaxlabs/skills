---
name: aivax-image-generation
description: Generate images with AIVAX, optionally guided by reference images — model selection, prompt design, output delivery, and result handling. Load when the user wants to create images or produce visual assets.
---

# Image Generation

This sub-skill owns image generation through AIVAX, including reference-guided edits when the selected model supports them. The endpoint is `POST /api/v1/generations/images`. The discipline is matching the model to the task, designing the prompt, and handling the result.

## Operating Files

- `situations/choose-image-model.md`: pick the right image generation model for the task.
- `situations/generate-image.md`: build the request, call the endpoint, handle the response.

## When To Use Image Generation

Use this sub-skill when the user wants the model to:

- Create an image from a text prompt.
- Generate an image guided by existing image URLs when the model supports references.
- Produce visual assets for a product, a presentation, a social post, or a document.

Do not use this sub-skill for:

- Reasoning about an image (load `references/multimodal/situations/image-input.md`).
- Transcribing text inside an image (use the same multimodal path).
- Generating PDF or HTML pages (load `references/text-tools/` or the gateway built-in tools).

## Endpoint

`POST /api/v1/generations/images`.

Image generation fields include:

- `input` (required): a non-empty prompt string or a non-empty array of prompt strings.
- `count` (optional): an integer from 1 to 4; defaults to one image per prompt.
- `model` (required): the exact `name` from the current catalog at `GET /api/v1/information/image-models.json`, in `@provider/model` form.
- `referenceImages` (optional): at most 16 entries, each a safe absolute HTTP(S) URL or a `data:image/png`, `data:image/jpeg`, `data:image/webp`, or `data:image/gif` base64 data URI of up to 8 MB. Use this only when the selected model has the reference-image capability flag in the catalog, and send no more entries than that model's catalog `maxReferenceImages` limit, which can be below the endpoint's 16-entry cap.
- `size` (optional): `"1024x1024"` or `{ "width": 1024, "height": 1024 }`, each side 64–4096 px; defaults to 1080x1920. The model may adjust it to dimensions it supports.
- `format` (optional): `png`, `jpeg`, or `webp`; when omitted, the image is returned in the format the model produced.
- `quality` (optional): integer 1–100 for `jpeg`/`webp` encoding; ignored for `png`. When a conversion happens and `quality` is omitted, encoding uses 90.
- `async` (optional): queue the generation instead of waiting for the result. The initial response is HTTP 202 with a generation ID, not images; see `references/resilience/situations/async-generation.md` for eligibility and result retrieval.

```json
{
  "input": ["<prompt-1>", "<prompt-2>"],
  "count": 1,
  "model": "<image-model>",
  "size": "1024x1024",
  "format": "webp",
  "quality": 80,
  "referenceImages": ["https://example.com/reference.jpg"]
}
```

The synchronous response, or the stored response after an asynchronous generation runs, groups generated images by input prompt. `images` lists delivered URLs; `outputs` has one entry per requested image with `url`, `cost` and `error` (failed images have a `null` URL and zero cost); `cost` is the group total:

```json
{
  "data": [
    {
      "input": "<prompt-1>",
      "images": ["https://example.com/generated-image.webp"],
      "outputs": [{ "url": "https://example.com/generated-image.webp", "cost": 0.03, "error": null }],
      "cost": 0.03
    }
  ]
}
```

Do not assume a base64 response or a URL expiration policy not stated by the endpoint.

## Media Generation MCP

When configured, use the Streamable HTTP server at `https://inference.aivax.net/v1/mcp/media-generation`, authenticated with an account bearer key. Keep credentials in the client's secret storage.

- Discover models with `list_models({ "type": "image" })`; check reference-image support and its maximum reference count before selecting one.
- Call `generate_image` with required `prompt` and `model`, optional integer `count` (defaults to one), optional `reference_images` (up to 4 public URLs; data URIs are REST-only), and optional `size` (`"<W>x<H>"`), `format` and `quality`. Do not copy REST's `input` or `referenceImages` field names into this tool call.
- Read generated URLs, per-image costs and per-image errors from MCP text, not a REST `data` array. These URLs are public; do not use this path for confidential assets unless that exposure is acceptable. Saving another copy does not make the original URL private.
- Restrict tools with `X-Mcp-Enabled-Tools: list_models, generate_image`. Omitting the header exposes all media tools; an empty or unrecognized allowlist exposes none. Refresh MCP discovery after changing it.
- Generation remains billable. Consult [Pricing](https://docs.aivax.net/docs/pricing) and [Limits](https://docs.aivax.net/docs/limits) rather than hardcoding charges or quotas.

## Models

Use `GET /api/v1/information/image-models.json` as the image model catalog; it changes often, so re-read it instead of hardcoding names. Send the entry's `name` as `model`; `displayName` (`Provider: Model`) is only a readable label. Check the selected model's `flags` (an array) and its `maxReferenceImages` limit before sending `referenceImages`: the flag says references are accepted at all, while `maxReferenceImages` caps how many that model takes, so use the smaller of that cap and the endpoint's 16 entries. Skip models flagged `Deprecated` unless the user asks for one (the media MCP `list_models` already hides them). Expose only models returned by this public catalog.

## Cost Awareness

Consult the catalog's `PricingDescription` for the selected model; it is an estimate, not a guaranteed total. More prompts or a higher `count` can increase usage, and reference-image charges may apply. Agree on a budget before increasing the request volume. For batch use, load `references/batch/situations/design-batch-workflow.md`.

## Storage And Delivery

Treat each returned image URL as endpoint output. Download or persist it only when the user's delivery or storage requirements call for that step; do not infer undocumented URL lifetime guarantees.

## Validation

- In the generation result, `data` contains one `{input, images, outputs, cost}` group for each supplied prompt.
- Each `images` value is an array of delivered image URLs; check `outputs[].error` for images that failed.
- The generated images match their corresponding prompts.

## Limits

- Image-generation or request-level rate limits may return HTTP 429. Load `references/resilience/situations/rate-limit-429.md` when that happens.
- `referenceImages` is accepted only for models whose catalog flags declare that capability.
- Public keys (`pk-aiv-`) can call image generation. They cannot call integrated text models.

## Escalation

- The model is producing poor results: load `situations/choose-image-model.md` and try a different model.
- The cost is too high: reduce `count`, send fewer prompts, or switch to a cheaper model.
- The task is to produce many images: load `references/batch/`.
- The user wants the model to reason about an image, not generate one: load `references/multimodal/situations/image-input.md`.
