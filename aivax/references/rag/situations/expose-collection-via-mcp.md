# Expose Collection Via MCP

Use when the user wants to expose one or more collections as tools to an MCP client (Claude, ChatGPT, or any MCP host) instead of calling the RAG API directly.

## Steps

1. Confirm the collection IDs to expose and whether the client needs read-only or read-write access.
2. Point the client to the Streamable HTTP server at `https://inference.aivax.net/v1/mcp/collections`, authenticated with an account bearer key.
3. Configure it through headers:
   - `X-Mcp-Collection-Id` (required, comma-separated collection IDs).
   - `X-Mcp-Collection-Name` (tool name prefix).
   - `X-Mcp-Naming-Convention`: `default` or `agent`.
   - `X-Mcp-Top-K`, `X-Mcp-Min-Score`, `X-Mcp-Reranker` to bound retrieval.
   - `X-Mcp-Allow-Write: yes` only when the write and delete tools are needed.
   - `X-Mcp-Enabled-Tools` with keys `search`, `browse`, `write`, `delete` to select a subset; `browse` also exposes get document, and write and delete still need `X-Mcp-Allow-Write: yes`.
4. Refresh MCP discovery after changing the allowlist.

## Tool Names

As `default` / `agent` names after the prefix: search (`_search` / `_read`), browse (`_browse_documents` / `_list`), get document (`_get_document` / `_get`), write (`_create_or_update_document` / `_write`), and delete (`_delete_document` / `_delete`).

## Behavior Details

- Browse lists indexed documents without semantic search: optional `filter`, `sort` (`createdAt` default, `updatedAt`, `indexedAt`, `name`), `descending`, `include_content` (default false), `limit` (1 to 50, default 20), and `cursor` (the returned `next_cursor`, sent with the same sort, descending, and filter).
- Get document reads one document by its exact `name`, including documents not yet indexed, with optional 1-based `start_line` and `end_line`. One call returns at most 100,000 characters; read long documents in line ranges.
- Omitting `X-Mcp-Enabled-Tools` exposes all tools; an empty or unrecognized allowlist exposes none.
- Search, browse, and get document count against the plan's search rate limit.

## Validation

- The client lists the expected tool names with the chosen prefix.
- A search through the exposed tool returns the expected documents.
- Write or delete is rejected unless `X-Mcp-Allow-Write: yes` is set, when it should not be enabled.
