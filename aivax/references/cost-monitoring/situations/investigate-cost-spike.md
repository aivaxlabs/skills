# Investigate Cost Spike

Use when the user asks why AIVAX spend increased, balance dropped, service allowance was exhausted early, or a resource became unexpectedly expensive.

## Objective

Identify the cost driver, connect it to account resources, and recommend safe savings actions — without changing anything before the user approves.

## Preconditions

- The user can describe the symptom (balance drop, spike, service allowance exhaustion, expensive resource).
- A relevant time window is defined for comparison.
- The agent has access to the account (MCP or direct HTTPS with a private key).

## Decision Tree

1. What is the current account health? Call `GET /api/v1/information/balance` and read the top-level fields.
2. What is the usage for the relevant period? Call `GET /api/v1/information/usage?timeStart=<iso-start>&timeEnd=<iso-end>` and read the detailed fields.
3. Compare short and longer windows when the user did not specify a period. The dominant driver may appear in a longer window.
4. Rank spend by model, category, and resource. The top driver is usually the cause. The plan's inference commission is recorded as its own category (`inference.commission`), separate from the model cost; do not treat it as a second inference. Amounts and per-plan ceilings are on the Pricing page.
5. Map top resource IDs to gateways, collections, chat clients, sessions, batch workflows, or API keys. For per-key billed attribution in the last 24 hours or current calendar month, follow `references/account/` for the opt-in listing, permissions, sensitive salt, and attribution limits; do not equate key totals with account-wide spend.
6. Inspect the top resources. For each: view the resource, then inspect relevant conversation records, RAG collection transactions, or batch job items.
7. Identify the controllable cause. A controllable cause is one the agent can change safely.
8. Propose the smallest change. Order by savings and behavior risk.
9. Get explicit approval before any mutation. Do not act on a recommendation without approval.

## Common Causes

- Expensive model or model swap.
- Long prompts, long outputs, or context overflow handling.
- Too many RAG results or referenced parent documents.
- Tool loops or large tool results.
- Batch retry storm.
- Chat session context growth.
- Storage growth from stale collections.
- Subscription service allowance exhausted.
- A subscription plan charge or upgrade invoice mistaken for a balance drop: it is a plan invoice, not usage.

## Approval Gates

Get explicit approval before:

- Model swaps.
- Pausing or finishing active jobs.
- Lowering limits.
- Deleting storage or collections.
- Restricting tools or skills.
- Changing customer-facing chat behavior.

## Validation

- The cost driver is confirmed in usage data.
- The resource settings that caused the cost are confirmed in the resource view.
- The recommended change is ordered by savings and behavior risk.
- The user has approved the change before any mutation.
- After the change, the next usage window reflects the expected cost delta.

## Limits

- Balance is cached briefly; usage reflects recorded billing rows, not allowance-covered items.
- A cost spike may be the intended effect of a previous change. Verify the history before reverting.
- Some optimizations are destructive. Confirm with the user.

## Escalation

- The cause is a runaway resource: load `references/observability/situations/diagnose-degradation.md` to find the loop.
- The cause is a model choice: load `references/text-inference/situations/choose-model.md` to compare alternatives.
- The cause is a RAG pipeline: load `references/rag/situations/design-rag-pipeline.md` to tune.
- The cause is a chat client or session: load `references/web-chat/` to inspect sessions.
- The cause is a batch retry storm: load `references/batch/situations/debug-failed-job.md`.
