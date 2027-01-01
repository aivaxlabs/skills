---
name: aivax-notifications
description: List AIVAX account alerts, count unread notifications, or mark selected notifications as read.
---

# Notifications

This sub-skill owns access to AIVAX account notifications. Notifications are account-level alerts returned as minimal summaries ordered from newest to oldest. Listing notifications has a read-state side effect.

## Operating Files

- `situations/triage-notifications.md`: check alerts while preserving the pre-list unread count.

## When To Use Notifications

Use this sub-skill to:

- Check account alerts such as low-balance warnings.
- List notifications for monitoring or status checks.
- Count unread notifications before deciding whether anything needs attention.
- Mark specific notifications as read when their IDs are already known.

Do not use this sub-skill to investigate spend behind an alert or to audit conversation history. Those causes belong to other skills (see Escalation).

## Endpoints

- `GET /api/v1/notifications`: list notification summaries, newest first, then mark all account notifications as read. Each returned item contains `id`, `createdAt`, `type`, `subject`, `message`, `tags`, and `readAt` (`readAt` is null when the item was unread at listing time).
- `GET /api/v1/notifications/tags`: return every tag a notification can carry, in display order, as an array of strings. Use it to interpret `tags` instead of hard-coding the list.
- `GET /api/v1/notifications/unread/count`: return the number of unread notifications in `data.count` without marking them as read.
- `POST /api/v1/notifications/read`: send `{"ids":["019f66a9-4f81-7d41-add7-569eac61bb63"]}` with 1–100 notification UUID strings. Only matching unread notifications of the authenticated account are marked read. HTTP 200 returns the number newly marked in `data.count`, not the remaining unread total. Missing, empty, oversized, or invalid `ids` return 400.

## Notification Types

The `type` field is a string and new types can appear; do not hard-code an exhaustive list. Types produced by the platform include `LowBalanceNotification`, `DeprecatedModelsNotification`, `FreeAccountInactivityNotification`, `WeeklyTestingSummary`, `SubscriptionRenewalFailureNotification`, `AdministrativeNotification`, `AgenticTestFailure` (a test reached its `notification_threshold` of consecutive failed runs), `AgenticTestRecovery` (a successful run after that streak, when `recovery_notification` is on), and `AgenticTestRepeatedFailures` (three consecutive failed runs, when the repeated test failures preference is on). Which preferences generate them (announcements, low balance, deprecated models, weekly testing summary, repeated test failures) are `parameters.notifications` settings, edited through `references/account/`. The one-click unsubscribe link in optional e-mails turns off announcements and the other optional alerts (low balance, deprecated models, weekly testing summary, repeated test failures) while keeping security, billing, and essential account messages; it does not delete already-delivered notifications, and re-enabling happens in Account → Notifications.

## Notification Tags

The `tags` field is an array of strings, empty when the notification carries no tag. Values come from the tag catalog returned by `GET /api/v1/notifications/tags`, such as `Model discount`, `Pricing change`, `Breaking change`, `Legal document change`, `Deprecating service`, `Deprecating model`, `Offer`, and `Service invoice`. Treat the catalog as the source of truth: read it instead of hard-coding an exhaustive list, and do not infer a tag from `type`.

## Validation

- **Count only:** call `GET /api/v1/notifications/unread/count` and read `data.count`; do not list.
- **List:** only when marking all notifications as read is acceptable. If needed, get the unread count before listing. Verify newest-first order and the documented fields; a count after listing does not measure the pre-list state.
- **Mark selected as read:** send only the known IDs. Do not call `GET /api/v1/notifications` before or after the POST; it marks all notifications as read. Verify HTTP 200 and report `data.count` as the number newly marked, not a per-ID result. Call `GET /api/v1/notifications/unread/count` only if the remaining unread total is needed.

## Limits

- No separate delete or dismiss operation is exposed. If the IDs for a selective update are missing, ask for them instead of listing notifications.
- Administrative announcements can carry buttons and images and can be scheduled for later dispatch, but that authoring surface is internal; from this skill, treat an announcement as a delivered `AdministrativeNotification` and do not promise scheduling or media controls.
- Only the minimal summary fields are returned; full delivery or audit history is not available here.

## Escalation

- A `LowBalanceNotification` needs spend analysis: load `references/cost-monitoring/`.
- A `SubscriptionRenewalFailureNotification` means a subscription invoice is unpaid and the account may return to `Free`: load `references/account/situations/manage-subscription.md`. Do not pay or retry the charge for the user.
- A `DeprecatedModelsNotification` means a gateway or workflow may depend on a retiring model: load `references/ai-gateways/` or `references/text-inference/situations/choose-model.md`.
- An `AgenticTestFailure`, `AgenticTestRecovery`, or `AgenticTestRepeatedFailures` alert needs run inspection: load `references/agentic-tests/`.
- The alert points to a production failure or needs an audit trail: load `references/observability/`.
