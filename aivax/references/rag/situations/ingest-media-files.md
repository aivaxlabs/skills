# Ingest Media Files

Use when the useful knowledge sits inside a source file (PDF report, manual, policy, image, scan, audio, video) that has not already been split into retrieval-ready text.

## Steps

1. Confirm the collection and that exact wording, deterministic boundaries, stable names, or application-controlled metadata are not required; prefer direct document upsert or JSONL import when they are.
2. Optionally prepare processing context that identifies which facts matter; it cannot add facts absent from the source.
3. Upload the file through the collection's Import from files flow and supply that context when completing the upload (`media/chunk` then `media/complete`).
4. Track the media-processing job under Batch, with states `queued`, `processing`, `completed`, `failed`, or `cancelled`.
5. After completion, review the generated documents (wording, coverage, sensitive data).
6. Wait for indexing before testing search.

## Behavior Details

- The job writes concise factual documents in the source's predominant language and queues them for indexing; it does not preserve the source as one searchable document.
- A failed upload or processing error can be retried; re-uploading unchanged content does not speed indexing (see `references/rag/SKILL.md` limits on asynchronous indexing).

## Validation

- The job reaches `completed` and the collection contains the generated documents.
- The generated documents cover the expected facts and expose no sensitive data beyond the source.
- A semantic search returns the generated documents before handing the collection to production use.
