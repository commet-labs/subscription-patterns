# Dunning and Retries

How to handle failed payments, retry logic, and involuntary churn prevention. Dunning is the process of recovering revenue from failed payment attempts before the subscription is lost.

## Payment Failure Flow

When a payment fails, the subscription enters a grace period before it ends:

```
Invoice generated → Payment attempt fails
  → Status: past_due
  → Grace period begins (access maintained)
  → Automatic retries on the organization's retry calendar (default: days 1, 3, 5, and 7)
  → All retries exhausted and still unpaid
  → Moves to the plan group's default plan, if there is one (subscription.plan_changed)
  → Otherwise status: canceled (cancelReason: "dunning_exhausted")
```

### Retry Window

The retry window is set per organization in **Settings → Revenue recovery**. Each window has a fixed calendar counted from the original failure:

| Window | Retries | Days after the failure |
|--------|---------|------------------------|
| 7 days (default) | 4 | 1, 3, 5, 7 |
| 14 days | 6 | 1, 3, 5, 7, 10, 13 |
| 21 days | 8 | 1, 3, 5, 9, 11, 13, 15, 20 |
| 30 days | 8 | 1, 3, 5, 9, 14, 19, 24, 29 |

A subscription never retries for longer than its billing period: weekly subscriptions always use 7 days and monthly ones at most 21. A subscription keeps the window it had when its payment failed, even if the setting changes later. Each retry tries the default saved method first, then the other saved methods on the same connection.

### State Transitions

| Event | Status Change | Customer Access |
|-------|--------------|-----------------|
| Payment fails | `active` -> `past_due` | Maintained |
| Resume charge after a period-end pause fails | Stays `paused` while retries run | None until paid |
| During grace period | `past_due` | Maintained |
| Retry succeeds | `past_due` -> `active` | Maintained (never interrupted) |
| All retries fail | `past_due` -> `canceled`, or moved to the group's default plan | Revoked (or the default plan's access) |

## Grace Period

During `past_due`, the customer retains access to their subscription: usage and seats keep working. New purchases do not: plan changes, add-ons, credit packs and balance top-ups are rejected until the outstanding invoice is paid, and the API error's `details.recoveryUrl` is the link where the customer pays it (the same link `payment.failed` carries as `recoveryUrl`). Keeping access is intentional — cutting access immediately on a transient payment failure (expired card, temporary bank hold) creates a terrible experience and increases churn unnecessarily.

The original renewal decline is day 0. Automatic retries are anchored to that instant on the window's calendar (days 1, 3, 5, and 7 by default). If a retry succeeds, the subscription returns to `active` without creating a new subscription. The last declined retry exhausts dunning: the invoice becomes `uncollectible`, `payment.retry_failed` fires, and the subscription moves to the plan group's default plan or, without one, is canceled with `cancelReason: "dunning_exhausted"`.

### Pending Plan Version Moves

A `past_due` subscription keeps its plan version while Commet collects the overdue renewal. Once that renewal is paid, by a retry or a manual reactivation, the subscription keeps renewing and a version move scheduled at renewal applies at the end of the period it paid for; `scheduledVersionChange.effectiveAt` shows that date meanwhile. Exhausted dunning ends the subscription on its version: the move is dropped with no version webhook.

## What Happens to Consumption

| Resource | During past_due | On Cancellation |
|----------|----------------|-----------------|
| Plan credits | Maintained | Persisted; access follows subscription state |
| Plan balance | Maintained | Persisted; access follows subscription state |
| Purchased credits | Maintained | Persisted |
| Usage counters | Continue tracking | Stopped |
| Feature access | Full access | Revoked |

Purchased credits survive cancellation. Cancelling never forfeits them because the customer paid for them separately from the plan; they expire only when the plan sets a purchase expiry.

## Involuntary vs Voluntary Churn

| Type | Cause | Strategy |
|------|-------|----------|
| Involuntary | Payment failure (expired card, insufficient funds) | Dunning, retries, customer notification |
| Voluntary | Customer chooses to cancel | Save offers, downgrade suggestions (see cancellation-flows.md) |

Dunning addresses involuntary churn. The customer didn't choose to leave — their payment failed. The goal is to recover the payment before resorting to cancellation.

## Customer Notification Patterns

Failed payments need proactive communication. **Commet already emails your customers** when a payment fails, when it is recovered, and when the subscription is canceled or its plan changes, unless customer emails are turned off in the organization settings (Customer communication). Pick one:

- Keep Commet's emails and use webhooks only for in-app messaging (banners, notifications).
- Turn off customer emails and send your own sequence from the webhooks below.

Don't do both, or customers get every message twice. A typical sequence if you send your own:

```
Payment fails:
  1. Immediate: "Your payment failed. Please update your payment method."
  2. Before final retry: "Action needed — update payment to keep your subscription."
  3. After dunning is exhausted: "Your subscription was canceled due to payment failure."
```

### Implementation with Webhooks

```typescript
import { Commet } from "@commet/node";

const commet = new Commet({ apiKey: process.env.COMMET_API_KEY! });

// Verify webhook signature
const payload = commet.webhooks.verifyAndParse({
  rawBody,
  signature: headers["x-commet-signature"],
  secret: process.env.COMMET_WEBHOOK_SECRET!,
});

if (!payload) {
  // Invalid signature
  return;
}

switch (payload.event) {
  case "payment.failed":
    // A recurring charge failed. recoveryUrl is a ready-to-use pay link
    // (no createRecoveryLink call needed). Only send this if Commet's
    // customer emails are turned off; otherwise show an in-app banner.
    await sendPaymentFailedEmail(payload.data.customerId, payload.data.recoveryUrl);
    break;

  case "subscription.canceled":
    if (payload.data.cancelReason === "dunning_exhausted") {
      // Involuntary churn: every retry failed
      await sendCancellationEmail(payload.data.customerId);
    }
    break;

  case "subscription.plan_changed":
    if (payload.data.cancelReason) {
      // A cancellation or exhausted dunning moved them to the default plan
      await downgradeToFreeAccess(payload.data.customerId);
    }
    break;
}
```

## Recovery Strategies

### 1. Customer Portal for Payment Update

The simplest recovery path: send the customer to their portal where they can update their payment method.

```typescript
const portal = await commet.portal.getUrl({ customerId: "user_123" });
// Include portal.portalUrl in your "update payment method" email
```

### 2. Prevention: Monitor Subscription Status

Proactively check subscription status to catch issues early:

```typescript
// getActive() returns only active or trialing subscriptions
const { data: pastDue } = await commet.subscriptions.list({
  customerId: "user_123",
  status: "past_due",
});

if (pastDue.length > 0) {
  // Show in-app banner: "Payment issue — update your payment method"
  // Link to customer portal
}
```

### 3. Feature Gating as Soft Nudge

Instead of hard-blocking on `past_due`, you can show warnings while maintaining access:

```typescript
const access = await commet.featureAccess.get({
  code: "projects",
  customerId: "user_123",
});

if (!access.allowed) {
  // No trialing, active, or past_due subscription grants it
  redirectToResubscribe();
} else if (pastDue.length > 0) { // pastDue from the previous example
  // Show banner but don't block
  showPaymentWarningBanner();
}
```

## Currency and Failed Retries

Before the first successful payment, reopening checkout may resolve presentment again from the current checkout context. Once activated, renewal and dunning stay bound to the subscription's currency, saved payment method, and provider connection; a billing-address change does not silently move a retry to another rail.

## Metrics to Track

| Metric | What It Tells You |
|--------|-------------------|
| `past_due` rate | How often payments fail |
| Recovery rate | % of `past_due` that return to `active` |
| Time to recovery | How quickly failed payments are resolved |
| Involuntary churn rate | % of cancellations from payment failure |

## Gotchas

**Access continues during `past_due`.** This is by design. Do not add custom logic to block access during the grace period — it increases churn without improving recovery.

**Cancellation does not erase the stored balance row.** Access still follows subscription state. Reactivation charges first and reuses the existing relationship; it does not automatically reinitialize an already initialized balance.

**Retries use an anchored schedule.** The automatic retry days come from the organization's retry window (1, 3, 5, and 7 after the original decline by default; up to 30 days). Manual and scheduled retries share the same claim protocol, so do not build a second retry scheduler around them.
