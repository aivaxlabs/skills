---
name: aivax-hook-schedules
description: Inspect and cancel scheduled hook activations for a web chat client — one-time schedules and recurring tasks. Load when the agent must list, inspect, or cancel a scheduled follow-up or recurring message owned by a web chat client.
---

# Hook Schedules

This sub-skill owns scheduled hook activations for a web chat client: one-time schedules and recurring tasks that deliver messages to external users. All routes live under `/api/v1/web-chat-clients/<web-chat-id>/hook-schedules`, where `<web-chat-id>` is the owning web chat client (see `references/web-chat/`).

There is no POST on this module: schedules are created by the model through gateway tools during a conversation, not through a direct API call. This sub-skill inspects and cancels; it never creates.

## Operating Files

- `situations/review-and-cancel.md`: resolve the exact schedule or recurring task and cancel it with approval.

## When To Use Hook Schedules

Use this sub-skill to:

- List pending, activated, or failed one-time schedules and recurring tasks for a web chat client.
- Inspect one schedule or recurring task before cancelling it.
- Cancel a schedule or recurring task the user no longer wants.
- Review recently inactive users: users with a scheduled activation in the last 7 days who did not reply since. The list is derived from activation time, not confirmed delivery; check the schedule's `activationResult` before concluding a message was sent.

Do not use this sub-skill to create a schedule; creation happens through model gateway tools, not through this API. Do not use it to edit the chat client itself; use `references/web-chat/` for that.

## Endpoints

- `GET /api/v1/web-chat-clients/<web-chat-id>/hook-schedules`: list `webChat` (id, name), `inactiveUsers`, `schedules`, and `recurringTasks`. Accepts an optional `?external-user-id=` query parameter to restrict schedules and recurring tasks to one user.
- `GET .../hook-schedules/schedules/<id>`: return one one-time schedule (`scheduledTime`, `reason`, `context`, activation fields).
- `GET .../hook-schedules/recurring/<id>`: return one recurring task, including `cronExpression`, `executionCount`, `maxExecutions`, `lastActivation`, and `nextActivation`.
- `DELETE .../hook-schedules/schedules/<id>`: cancel one one-time schedule. Returns 404 when the schedule does not belong to the client.
- `DELETE .../hook-schedules/recurring/<id>`: cancel one recurring task. Returns 404 when the task does not belong to the client.

The list response marks each one-time schedule with a derived `state` of `Pending`, `Activated`, or `Failed`: `Activated` only means the activation result does not start with `Failed: `. In-pipeline failures can have other messages (for example `Insufficient balance for host account` or `No response generated`). The get operations return the raw `activationResult`; read it to tell a skip, an in-pipeline failure, or a delivery.

Every operation requires the web chat client to belong to the authenticated account: a client owned by another account returns 403, and an unknown client ID returns 400, before the schedule or task ID is checked.

A schedule skipped at activation time, for example because the owning account is unavailable or the user stopped interacting, is not sent and its `activationResult` starts with `Skipped:`. The list still derives `state` `Activated` for it, so read the get operation to tell a skip or failure from a delivery.

## Safety

- Cancellation is destructive and irreversible. Confirm the schedule or task ID and its owning web chat client with a GET before deleting, and proceed only with explicit user approval.
- Never cancel by guessing an ID. Always resolve it from the list or get operation first.

## Validation

- The inspected schedule or task belongs to the `<web-chat-id>` in the route; a 404 means a wrong schedule or task ID under that client, and a 403 means the client belongs to another account. Neither is a system error.
- After a cancel, the item no longer appears in the list response.
- The trace ID is preserved.

## Limits

- No creation endpoint exists on this module; do not fabricate a POST payload.
- The list `state` field is derived; do not treat it as stored data.

## Escalation

- The owning chat client is misconfigured: load `references/web-chat/`.
- The user context behind a schedule is missing: rebuild it first from the `@memories` collection (`references/memories/`).
- The cancel hits rate-limit or transient failures: load `references/resilience/`.
