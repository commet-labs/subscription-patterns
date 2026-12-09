# Cancellation Flows

How to handle subscription cancellations, reactivation, and retention. Cancellation is not always the end — the right flow can save subscriptions or make re-subscription easy.

## Two Types of Cancellation

| Type | Behavior | Use Case |
|------|----------|----------|
| End-of-period (default) | Access continues until period ends | Customer wants to leave but already paid |
| Immediate | Access ends now | Customer demands immediate cancellation or compliance requirement |

End-of-period is the default and recommended approach. The customer paid for the current period and should be able to use it.

## End-of-Period Cancellation

```
Customer requests cancellation
  → Cancellation scheduled for the end of the current paid period
    (trial end for a trialing subscription, which then ends without a charge)
  → Status remains: active or trialing (with pending cancellation)
  → Customer retains full access until period ends
  → Period ends
  → Status: canceled, access revoked
    (or, when the plan group has a default free plan, the subscription
     moves to that plan instead: subscription.plan_changed with cancelReason)
```

When the plan's group has a default free plan, `subscriptions.cancel` on a paid subscription does not end it. It moves the subscription to the default plan: immediately when `immediate: true`, otherwise at the end of the period or trial as a scheduled plan change that `uncancel` undoes. The move sends `subscription.plan_change_scheduled` and `subscription.plan_changed` (with `cancelReason`), never `subscription.canceled`. Canceling the default plan itself ends the subscription. Handle both events when you revoke or downgrade access.

The customer can continue using all features until the billing period expires. No credit is issued because they are using what they paid for. A contiguous accepted free phase (a zero fixed price) extends the end date; later paid Offer phases do not.

Free, `pending_payment`, `past_due`, and `paused` subscriptions always cancel immediately. A subscription with a scheduled pause must revoke that pause before it can be canceled.

### Pending Plan Version Moves

A subscription that ends, at period or trial end or immediately, ends on its plan version. A version move scheduled for its renewal is dropped: `scheduledVersionChange` becomes `null` and no version webhook is sent. While the cancellation is only scheduled, the API and the plan's Subscribers tab still show the move with its date, and `uncancel` lets it apply at renewal.

### Code Example

```typescript
await commet.subscriptions.cancel({
  id: "sub_xxx",
  reason: "Too expensive",
  // immediate defaults to false -> cancels at period end
});
```

## Immediate Cancellation

```
Customer requests immediate cancellation
  → Status: canceled (now), or moved now to the plan group's default plan
  → Paid access revoked immediately
  → No automatic refund or credit for unused time
```

### Code Example

```typescript
await commet.subscriptions.cancel({
  id: "sub_xxx",
  reason: "Duplicate account",
  immediate: true,
});
```

## What Happens to Resources on Cancellation

| Resource | End-of-Period | Immediate |
|----------|--------------|-----------|
| Feature access | Until period end | Revoked now |
| Plan credits | Until period end | Access revoked now |
| Plan balance | Until period end | Access revoked now |
| Purchased credits | Persisted | Persisted |
| Usage counters | Continue until period end | Stopped |
| Seats | Active until period end | Released |

Cancellation does not erase the persisted subscription balance. Access follows subscription state.

## Reactivation

A canceled paid subscription can be reactivated through the dedicated operation. Commet charges first, then restores the same subscription relationship with a new period anchored to the reactivation date.

| Aspect | Behavior |
|--------|----------|
| Plan version | The latest version of what was bought: the plan's current version for a plan code, the experiment's latest version for an experiment code while it runs (otherwise the plan's current version), or the same version for a `planVersionId` |
| Pricing | The selected price and interval on that version, in the subscription's currency. A version that does not sell that currency refuses with `422 missing_regional_price` |
| Add-ons | Active add-ons that version does not sell are deactivated |
| Offer | Optional Promotional `offerId`; accepted phases are snapshotted |
| Balance | Existing initialized balance is not automatically reset |
| Subscription identity | Same subscription record |

### Code Example

```typescript
const result = await commet.subscriptions.reactivate({
  id: "sub_xxx",
});
// result: { subscriptionId, invoiceId, status, offerApplication? }
// result.status === "succeeded": charged and reactivated
// result.status === "processing": the payment method confirms later; wait for subscription.reactivated
// A declined charge throws an error whose details carry a recoveryUrl for the customer
```

## Pause Instead of Cancel

A pause stops access and renewals without ending the relationship. Only paid recurring subscriptions in `active` or `trialing` can be paused.

```typescript
await commet.subscriptions.pause({
  id: "sub_xxx",
  mode: "period_end", // or "immediate"
  durationDays: 60,   // null = paused until resumed manually
});

await commet.subscriptions.resume({ id: "sub_xxx" });
```

| Mode | While paused | On resume |
|------|--------------|-----------|
| `immediate` | Access stops now; unused paid or trial time is preserved | Remaining time continues without a charge |
| `period_end` | Access continues until period end, then the renewal is skipped | A new period is charged; access returns after payment |

After an immediate pause and resume, a version move scheduled at renewal applies at the next renewal that actually happens, and `scheduledVersionChange.effectiveAt` shows that date.

A declined resume charge keeps the subscription `paused` while automatic retries run; exhausting them cancels it. Canceling a paused subscription is immediate and discards its preserved time. Use `resume` for a paused subscription and `reactivate` for a canceled one.

## Save Offers (Retention Strategies)

Before completing cancellation, present alternatives:

### 1. Downgrade Instead of Cancel

```
Customer wants to cancel Pro $99/mo
  → Offer: "Would you like to switch to Starter at $29/mo instead?"
  → If accepted: downgrade scheduled for end of period
  → Customer keeps Pro until period ends, then moves to Starter
```

```typescript
// Downgrade targets are the lower plans of the same plan group (by sortOrder, not price)
const sub = await commet.subscriptions.getActive({ customerId: "user_123" });
const { data: plans } = await commet.plans.list();
const current = plans.find((plan) => plan.id === sub!.plan.id)!;
const lowerPlans = plans.filter(
  (plan) =>
    plan.planGroupId === current.planGroupId &&
    plan.sortOrder < current.sortOrder,
);

// If accepted: schedules the downgrade for the end of the period
await commet.subscriptions.changePlan({ id: sub!.id, newPlanId: lowerPlans[0].id });
```

### 2. Discount Save Offer

```typescript
await commet.subscriptions.applyOffer({ id: "sub_xxx", offerId: "ofr_save50" });
// The discount starts at the next billing cycle. Rejected while another applied
// Offer still has active or upcoming discount phases; the Offer's plan or
// interval limits apply.
```

### 3. Portal Self-Service

Let customers manage their own cancellation through the portal, which can present plan alternatives:

```typescript
const portal = await commet.portal.getUrl({ customerId: "user_123" });
// Portal shows plan comparison before confirming cancellation
```

## Reactivation Within Period

If a customer schedules an end-of-period cancellation and changes their mind before it takes effect, use `subscriptions.uncancel`. The customer stays on the current relationship without a reactivation charge.

## Data Retention

After cancellation:
- Customer record persists (for billing history, compliance)
- Subscription record persists with `canceled` status
- Invoices and payment history retained
- Purchased credits retained on the customer
- Subscription balance history retained

## Cancellation Reasons

Tracking why customers cancel helps identify patterns:

```typescript
await commet.subscriptions.cancel({
  id: "sub_xxx",
  reason: "Missing feature: SSO", // Free-text reason
});
```

Common categories to analyze:
- Too expensive (opportunity for downgrade offer)
- Missing features (product feedback)
- Switching to competitor (competitive intelligence)
- No longer needed (seasonal or project-based)
- Technical issues (support opportunity)

## Gotchas

**Reactivation reuses the subscription.** It charges first and restores state only after successful payment.

**Uncancel and reactivate are different.** `uncancel` reverses a scheduled cancellation before it takes effect. `reactivate` restores an already canceled subscription and creates a new paid period.

**Balance rows persist.** Do not add an application-side “restore” or “reset” step around reactivation.
