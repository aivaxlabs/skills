---
name: aivax-batch
description: Design and operate AIVAX asynchronous batch workflows, jobs, imports, monitoring, retries, cleanup, and exports. Load when the same AI operation must run independently across many records or when a batch job needs investigation.
---

# Batch

Batch runs the same AI workflow over many independent items in the background. A workflow defines instructions, model, output schema, validation, tools, and retry policy. A job is one execution queue under that workflow. Items hold individual input, output, validation, state, confidence, and cost.

## Operating Files

- `situations/design-batch-workflow.md`: define a reusable workflow and validate it on a representative pilot.
- `situations/run-and-monitor-job.md`: create a paused job, import items, start it deliberately, and monitor progress.
- `situations/debug-failed-job.md`: diagnose execution, validation, confidence, input, cost, and retry failures.

## When To Use Batch

Use Batch when dozens to thousands of independent records need the same classification, extraction, enrichment, summarization, moderation, structured generation, or tool-assisted processing.

Do not use Batch when inputs need shared memory, when a user needs an immediate single answer, or when the workflow is mainly searchable knowledge. Use direct inference for one immediate result, `async` generations (`references/resilience/situations/async-generation.md`) for a few calls that can run in the background without a workflow, and `references/rag/` for retrieval over a knowledge base.

## Operating Surfaces

- `GET` / `POST /api/v1/batch/workflows`: list or create workflows.
- `GET` / `PATCH /api/v1/batch/workflows/<workflow-id>`: inspect or update a workflow.
- `GET /api/v1/batch/workflows/<workflow-id>/jobs`: list all jobs under a workflow, optionally filtered by job ID or title.
- `POST /api/v1/batch/workflows/<workflow-id>/jobs`: create a paused job.
- `GET` / `PATCH /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>`: inspect, start, pause, or finish a job.
- `DELETE /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>`: delete a job and every item under it (destructive; require explicit approval).
- `POST /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>/items`: import items as multipart data.
- `GET /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>/items`: list and filter items.
- `GET /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>/items/<item-id>`: inspect one item's input, output, state, validation, confidence, and cost.
- `PATCH /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>/items/<item-id>`: change a non-running item's `priority`; `action: cancel` removes it and is destructive, so require explicit approval.
- `POST /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>/items/retry?mode=<mode>`: retry matching non-running items.
- `DELETE /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>/items?mode=<mode>`: remove matching non-running items (destructive).
- `GET /api/v1/batch/workflows/<workflow-id>/jobs/<job-id>/export.jsonl`: export completed results.
- `DELETE /api/v1/batch/workflows/<workflow-id>`: delete a workflow with all jobs and items under it (destructive; require explicit approval).

Use `aivax_search_context` before changing uncertain workflow schemas, import fields, retry behavior, or export filters.

## Design Contract

Define these before creating a workflow:

- **Goal:** the same operation every item should perform.
- **Input unit:** one JSON object, text line, plain-text file, ZIP entry, text payload, or conversation per item. For a conversation, prefix a JSON array of chat messages with the case-sensitive `~[chatconversation,`; the workflow instruction is appended as a user message after the conversation. In `lines` mode, keep the entire item on one line.
- **Output contract:** JSON Schema for successful outputs.
- **Model or gateway:** `modelName` accepts an integrated model name or an AI gateway reference. A model name alone always routes to the cheapest available provider, ignoring the default routing preference; use a gateway when the workflow needs another routing preset, provider list, or fixed instructions. Check the model and provider in `aivax_list_models` before a large run.
- **Validation:** optional criteria for output correctness and confidence.
- **Tools:** only the tools required for every item.
- **Failure policy:** `errorStopThreshold` (1 to 100) and `maxRetries` (0 to 10). The API caps values above 100 and 10, respectively; values below the minimum, or a missing `instruction`, `modelName`, or `resultSchema`, are rejected with `400`.
- **Cost expectation:** item count, expected tokens, model price, validation overhead, and a pilot budget.

Use stable record identifiers in input JSONL so exported outputs can be joined back to the source system.

## Import, State, and Retry Rules

Jobs begin **paused**. Import and inspect items before spending credits. Import modes are `lines`, `files`, `zip`, and `text`; `lines` is the default. Empty lines are skipped. Use multipart field `items` (`documents` is accepted as an alias) for line imports. Plain-text files only are accepted for file and ZIP imports.

Use `Active` to start a job, `Paused` to stop it temporarily, and `Finished` to terminate it. Pilot 5–20 representative items before processing the full workload.

Item states include `Pending`, `Finished`, `Refused`, `ExecutionError`, `ValidationError`, and `Cancelled`. Retry modes are `errors`, `execution-error`, `validation-error`, and `low-confidence`. A retry moves matching non-running items to `Pending` and automatically starts a non-active job if at least one item is retried.

A job can pause itself. When the plan's daily limit of processed items is reached, the job moves to `Paused` with the `paused_rate_limit` event in its updates, and no item is processed past the limit. It resumes automatically only after the daily window has fully reset; do not set it to `Active` in a loop meanwhile. A job paused for insufficient funds also resumes by itself once the account has operating balance. Other pauses (`paused_error_threshold`, `paused_transient_failure_threshold`, or a manual `Paused`) need a deliberate `Active` after the cause is fixed.

## Privacy And Observability

- Batch item calls are not written to the conversation log. Diagnose an item through its own state, output, validation result, and cost, not through `GET /api/v1/conversations`.
- The account's `zeroDataRetentionOnly` setting applies to integrated models: items fail when the chosen model has no zero data retention provider. Choose another model or route through a gateway on an eligible model.

## Safety And Cost Control

- Inspect balance and estimate cost before a large run.
- Start only after the imported item count and sample inputs look correct.
- Retry the narrowest mode justified by evidence; do not retry all items blindly.
- Item deletion only removes non-running items, but any item, job, or workflow deletion is destructive. Require explicit approval.
- Export only the necessary state and confidence subset; pending items are not exported.

## Validation

- Workflow model, schema, validation, tools, and retries match the intended contract.
- A pilot produces valid outputs with acceptable confidence and per-item cost.
- The full job progresses without systemic error or validation failures.
- Exports preserve source record IDs and contain the expected output and metadata.

## Escalation

- Need model or gateway selection: load `references/text-inference/` or `references/ai-gateways/`.
- Need batch-scale audio, image, text, or RAG processing: load the corresponding capability skill, then return here for execution.
- Need transient failure or 429 handling: load `references/resilience/`.
- Need cost analysis: load `references/cost-monitoring/`.
- Need request-level diagnosis: load `references/observability/`.
