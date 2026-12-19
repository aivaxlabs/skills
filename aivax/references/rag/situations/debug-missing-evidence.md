# Debug Missing Evidence

Use when the expected document is not in the retrieval results, or when the user reports that a known fact is absent from the answers.

## Objective

Determine whether the document is missing from the collection, not yet indexed, indexed but with a poor embedding, not attached to the gateway, or attached but the query strategy does not surface it.

## Preconditions

- The collection and the gateway are known.
- A representative query that should retrieve the missing document is available.

## Decision Tree

1. Does the document exist in the collection? If its ID is known, use `GET /api/v1/collections/<id>/documents/<document-id>` to inspect it and its indexing state. Otherwise, browse with a selective legacy filter such as `?filter=<term>`. In that filter, `-r` requires the full reference; `-n` and `-i` accept fragments of the name and ID, respectively. Plain text searches name and contents by substring and reference and tags by exact match; it does not search metadata. The legacy list is limited, whether filtered or not, so absence from it does not prove the document was never imported, indexed, or was deleted. Refine the filter and check import records or a collection export if needed. `order_by=updated_at_desc` can surface newer items but does not remove the limit.
2. Is the document still queued or already indexed? Inspect the known document by ID, or browse with `?state=queued` or `?state=indexed`. The same list limits apply; an absent item does not establish its state. Do not use `state=error`: the listing does not implement that filter. Wait for indexing before testing retrieval. Returned items carry `createdAt`, `updatedAt`, `indexState`, and `approximateTokenCount`, which help identify stale, unindexed, empty, or oversized texts.
3. Does the exact `filter` exclude it? Check the document's tags, metadata types, name, and dates against the expression. Compare `/api/v2/query/browse` with the same filter against semantic retrieval using the same filter before changing ranking settings.
4. Is the collection attached to the gateway? View the gateway and check `parameters.knowledgeCollections`. If the collection is not in the list, attach it.
5. Is the min score too high? Lower it. A high min score rejects documents that would otherwise be returned.
6. Is the top K too low? Increase it. A low top K drops relevant documents.
7. Is the query strategy wrong? `Plain` does not transform the query. For conversational or ambiguous queries, switch to `FullRewrite` or `UserRewrite`.
8. Is the reranker demoting the document? Run `/api/v2/query` with `reranker: "none"` and see if the document appears. If it does, the reranker is the problem.
9. Are the vectors stale? Check whether documents are unindexed or were embedded by a previous embedder. If re-queuing is appropriate, explain the impact and obtain explicit approval before using `DELETE /api/v1/collections/<id>/vectors-only`. It does not rebuild healthy vectors or correct document text; update the document text instead.

## Actions

1. Browse the collection to confirm the document is indexed and the metadata is correct.
2. Run a direct semantic search (`POST /api/v2/query`) with the same terms and filter, and a low min score to surface candidates. Confirm whether the original path actually applied a filter; automatic gateway retrieval does not.
3. Compare the candidates with the expected document. For a filter-only v2 browse, follow all cursor pages before concluding the indexed document is absent from the filtered results; then check indexing and filter eligibility. If it passes that lookup but semantic retrieval misses it, investigate the terms, chunking, cutoff, and ranking.
4. If the document is in the candidates but the gateway does not return it, check the gateway RAG settings and the query strategy.
5. If the document is in the gateway results but the answer ignores it, the issue is generation. Load `situations/debug-bad-answer.md`.

## Validation

- A direct semantic search returns the expected document.
- The gateway's RAG settings include the collection, the right top K, the right min score, and the right query strategy.
- A test conversation through the gateway returns an answer that cites the expected document.

## Limits

- Do not reset or delete the collection to fix a missing document. Inspect first.
- Do not import duplicate documents. Check existing names and references before importing.
- Do not use `insert-mode=sync` unless the user explicitly wants missing upload rows deleted.

## Escalation

- Documents exist but retrieval still fails: load `situations/inspect-retrieval.md` to show the retrieval evidence before changing more settings.
- The document is in the collection but the embedding is wrong: rebuild vectors or re-ingest the document with a fix.
- The collection context is missing or wrong: edit the collection metadata with `PUT /api/v1/collections/<id>`.
- The query strategy is not strong enough: try a different strategy or load `references/rerankers/`.
- The grounding score is low after the fix: load `situations/evaluate-groundedness.md`.
