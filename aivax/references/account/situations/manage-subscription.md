# Manage Subscription

Use when the agent must read the subscription state, change or cancel the plan, undo a pending change, or investigate open invoices and saved payment methods.

## Objective

Report the real plan and payment state, and change it only with explicit user approval, because plan changes can charge the account immediately.

## Preconditions

- A private key (`sk-aiv-acc`). Public keys cannot call these routes.
- The account is not `Custom`: its plan is managed by the AIVAX team and plan changes are rejected.
- Prices, fees, and renewal rules come from the live responses and from [Pricing](https://docs.aivax.net/docs/pricing) and [Plans and limits](https://docs.aivax.net/docs/limits), never from this skill.

## Decision Tree

1. Need the current state? `GET /api/v1/subscriptions`. Need list prices? Read the public Pricing page; negotiated prices are only available through `GET /api/v1/subscriptions`.
2. Upgrade or first subscription? `POST /api/v1/subscriptions/plan` with `{"plan": "Pro" | "Max" | "Ultimate" | "CoderLite" | "CoderPlus"}`. A first subscription charges the full monthly price and renews one month after payment confirmation; a mid-cycle upgrade charges the remaining days of the current cycle minus unused days already paid and keeps the same renewal date; both apply only after payment is confirmed. Coding plans are a separate line focused on the subscription models; prices and quotas come from the Pricing page, never from this skill. Plans whose `availability` is not `AllowPurchases` reject new subscriptions and changes to another plan; `NotRenewable` plans end at the close of the paid cycle and return the account to `Free`.
3. Downgrade? Same call; it is scheduled for the next renewal (`scheduled: true`) and nothing is charged now.
4. Stop renewing? `POST /api/v1/subscriptions/cancel`. The paid plan stays active until the end of the paid cycle, then the account returns to `Free`.
5. Changed your mind about a pending cancellation or downgrade? `POST /api/v1/subscriptions/resubscribe`. Plans that are not renewable reject resubscription.
6. Cards? `GET /api/v1/subscriptions/payment-methods` lists saved cards; `POST /api/v1/subscriptions/payment-methods/portal` returns a short-lived `url` for the user to add, remove, or default a card.
7. Open or paid invoices? Read `invoices` from `GET /api/v1/information/usage`.

## Reading The Responses

Success responses use the standard `{ message, data }` envelope.

- `GET /api/v1/subscriptions`: `plan`, `monthlyPrice`, `renewalAmount`, `isActive` (current cycle is paid), `cycleEnd`, `pendingPlanModification`, `pendingPlan`, `isCancellationPending`, `planStartAt`, `pendingInvoiceId`, `pendingPaymentLocation`, `supportsSavedPaymentMethods`, and `plans[]` with `plan`, `category` (`Enterprise` or `Coding`), `availability` (`AllowPurchases`, `AllowRenewals`, or `NotRenewable`), `monthlyPrice`, `dueToday`, `isDowngrade`. Use `plans[].dueToday` to show the user what the change costs before asking for approval, and check `plans[].availability` before proposing a plan: `AllowPurchases` accepts new subscriptions and renewals, `AllowRenewals` only renews existing subscriptions, and `NotRenewable` does not renew. `cycleEnd` is the next renewal date and `renewalAmount` is the estimated total charged at that renewal, including applicable taxes, or `null` when the account does not renew automatically (for example, on `Free`, with a pending cancellation, or on a `NotRenewable` plan); a pending downgrade uses the pending plan. Do not assume renewals happen on the first day of the month.
- `POST .../plan`: `applied`, `scheduled`, `invoiceId`, `paymentLocation`. `applied: false` with a `paymentLocation` means the user must open that link to pay; the plan changes only after confirmation. `paymentLocation: null` means a saved card was charged or nothing was due.
- `GET .../payment-methods`: array of `id`, `brand`, `last4`, `expirationMonth`, `expirationYear`, `isDefault`.
- `invoices[]` in the usage response: `invoiceId`, `createdAt`, `paidAt`, `expiresAt`, `amount`, `description`, `isExpired`, `type` (`CreditAddition`, `SubscriptionPayment`, `SubscriptionRenewal`, or `ManualBill`), `paymentLocation` (only while open), `receiptLocation` (only when paid), `serviceInvoiceLocation` (service invoice download, `null` until issued). A `ManualBill` is issued by the AIVAX team, stays open until `expiresAt`, and does not add balance when paid.

## Rules

- Do not call `POST .../plan`, `cancel`, or `resubscribe` without explicit approval; show the target plan, `dueToday`, and whether a saved card may be charged.
- Do not treat `Free` or `Custom` as cancellable (`400`).
- A pending payment already exists for the same plan: reuse `pendingPaymentLocation` instead of repeating the call.
- Plan-change and portal calls are rate-limited; on `429`, load `references/resilience/situations/rate-limit-429.md` and do not loop.
- Subscription and `ManualBill` invoices do not add prepaid balance; only `CreditAddition` invoices do. A subscription is separate from balance and from service allowances.
- Do not expose card details, payment links, or receipt links in final reports. When payment is pending, direct the user to the account console to open the pending invoice; report its ID and state. Do not repeat the plan-change request.
- After a renewal payment attempt fails, subscription quotas are paused until payment is confirmed or the plan changes. Subscription-model requests are blocked; eligible OCR, RAG embeddings, and Reflex reranking are billed at normal rates in the meantime. Unpaid renewals are retried daily during a grace period that starts at the first failed renewal attempt, and then the account returns to `Free`. A `SubscriptionRenewalFailureNotification` warns before that; see `references/notifications/`.

## Validation

- `GET /api/v1/subscriptions` shows the expected `plan` (immediate changes) or `pendingPlan` / `isCancellationPending` (scheduled changes).
- `GET /api/v1/information/balance` reports the same `plan`.
- The invoice for an upgrade moves from open to paid (`paidAt` set) before reporting success.

## Escalation

- Payment link expired or card failed: send the user to the account console; do not retry the charge in a loop.
- Custom terms, negotiated price, or billing start questions: the authorized administrator.
- Unexpected charge or balance drop: load `references/cost-monitoring/`.
