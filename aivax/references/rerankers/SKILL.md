---
name: aivax-rerankers
description: Choose and apply a reranker to improve the order of retrieved candidate documents on AIVAX — Reflex, Cohere, Qwen, Jina, NVIDIA, Amazon, or lexical. Load when the agent has a set of candidate documents that need to be re-ordered for a query, with or without a managed AIVAX collection.
---

# Rerankers

This sub-skill owns rerankers on AIVAX. A reranker takes a query and a list of candidate documents and returns the documents in a new order, with relevance scores. Rerankers do not search a collection; they re-order what the application already has.

## Operating Files

- `reranker-catalog.md`: the available rerankers, their limits, and their pricing.
- `situations/choose-reranker.md`: pick the right reranker for the task.
- `situations/rerank-without-collection.md`: rerank candidate documents without a managed AIVAX collection (Reflex standalone).

## Endpoint

`POST /api/v1/generations/rerank`. The endpoint accepts a query, a list of candidate document strings, an optional model name, an optional `top_n`, and an optional `min_score`. `top_n` defaults to 5, capped by the document count and must be between 1 and the document count; Reflex also caps `top_n` (see the error message or live catalog). `min_score` must be between 0 and 1. Read the raw response object's `results` array (no `data` envelope), alongside `id`, `model`, and `usage`. Each result carries the original zero-based `index`, `relevance_score`, and `document.text`.

The legacy `/api/v1/generations/reflex/rerank` route is a deprecated alias for the same endpoint. Use the generic route for new integrations.

## When To Use A Reranker

Use this sub-skill when the agent has a list of candidate documents (from semantic search, from a custom pipeline, or from a third-party search engine) and needs to re-order them by relevance to a query.

Do not use this sub-skill for:

- Searching a managed AIVAX collection. Use `references/rag/` instead.
- A direct chat completion. Use `references/text-inference/` instead.

## Reranker Selection

Rerankers differ in language coverage, context window, document limits, latency, and cost. The full catalog is in `reranker-catalog.md`. The short version:

- **Reflex** (`@aivax/reflex:latest`, resolves to `@aivax/reflex-v1.5`; `@aivax/reflex-v1` is an accepted alias): default AIVAX reranker. Low latency, bounded lexical evidence, account-scoped cache. Best general default.
- **Qwen 3 Reranker** (`@qwen/qwen3-reranker-0.6b`, `4b`, `8b`): three sizes for different quality/latency trade-offs.
- **Jina Reranker** (`@jina/reranker-v3`, `@jina/reranker-v3.5`): useful for long documents; check the live catalog's context limit.
- **Cohere Rerank** (`@cohere/rerank-5-pro`, `@cohere/rerank-5-fast`, `@cohere/rerank-4-pro`, `@cohere/rerank-4-fast`, `@cohere/rerank-3.5`): search-unit pricing, large document support.
- **Amazon Rerank** (`@amazon/rerank-v1`): text reranker with a 512-token context that splits documents into chunks; search-unit pricing.
- **Voyage AI Rerank** (`@voyageai/rerank-3`, `@voyageai/rerank-3-lite`): multilingual, long-context, token-based pricing; the `lite` variant is the cheaper, faster one.
- **NVIDIA Nemotron** (`@nvidia/llama-nemotron-rerank-vl-1b-v2`): available for text relevance scoring in AIVAX. The standalone endpoint accepts document strings, not image inputs. `@nvidia/nemotron-3.5-rerank-8b` is another text relevance option.
- Names come from the live catalog; if a name is rejected as unknown, re-read the catalog instead of guessing.
- **Lexical**: word-aware reranking without a usage charge; the reranking request quota still applies. Useful when the candidates are already high-quality.
- **RRF**: rank fusion for vector and lexical ranks. RAG only.

## Autonomy

The rerank endpoint accepts only models with `autonomousUse: true`. `rrf` and `none` are RAG-only and are not accepted here.

For managed RAG, `filter` restricts the candidates before semantic search and reranking; the standalone rerank endpoint has no filter field. A filter-only `/api/v1/query` and `/api/v2/query/browse` skip reranking entirely, and `/api/v2/query` reranks only when sorting by score. Do not tune or replace the reranker to fix filter eligibility or the newest-first order of that mode.

## Cost Awareness

Reflex calls consume the plan's daily reranking allowance when fully covered; otherwise they are billed at the cache-miss and cache-hit token rates. Both cached and uncached input count toward coverage. Other paid rerankers are metered by tokens or search units, without this allowance; lexical, RRF, and none carry no usage charge. Included calls appear in subscription consumption, not billing history. Reflex usage reports `input_tokens`, `cached_input_tokens`, `total_tokens`, and `cost` (the account charge, which is zero when covered); other providers may report different usage fields (token counts, search units, or both), so do not parse a single fixed shape.

## Validation

- The response's `results` array is in descending relevance order.
- The results preserve the original zero-based index of each document.
- The relevance score is between 0 and 1 (or the model's equivalent).
- The response `id` is recorded alongside the application's trace.

## Limits

Use the live catalog at `GET /api/v1/information/rerankers-models.json` for current capabilities and limits. Check the live catalog for each model's context and document limits; Jina and lexical declare no maximum document count. The endpoint rejects unknown or non-autonomous models, invalid `top_n` or `min_score`, empty input, or a document count above the model's declared limit. All non-none reranking operations share the account's reranking request quota; Reflex also has a processing-time cap. These constraints and balance requirements still apply to allowance-covered calls. On rate limits, load `references/resilience/situations/rate-limit-429.md`.

## Escalation

- The candidates are not from a managed collection: load `situations/rerank-without-collection.md`.
- The reranker is the wrong choice: load `situations/choose-reranker.md` and try a different model.
- The reranker quota is exhausted: load `references/resilience/situations/rate-limit-429.md`.
- The reranker is part of a RAG pipeline: load `references/rag/`.
