# Upgrades and Downgrades

How Commet handles plan changes within a subscription. Scheduling is explicit; it is not inferred from which plan costs more.

## The Rule

| Change | When Applied | Why |
|--------|-------------|-----|
| Higher `sortOrder` in the same plan group | **Immediately** | The catalog defines this direction as an upgrade |
| Lower `sortOrder` in the same plan group | **At end of period** | The catalog defines this direction as a downgrade |
| Shorter to longer billing interval | **Immediately** | Interval upgrade |
| Longer to shorter billing interval | **At end of period** | Interval downgrade |
| Paid plan to free plan | **At end of period** | Preserve the paid period |

Price alone does not classify a change. Configure plan-group ordering intentionally.

This is the default. An API request between paid plans can choose for itself with `effective`: see [Choose when a change applies](#choose-when-a-change-applies).

## Upgrades

An upgrade means the customer moves to a higher-ordered plan in the same group or to a longer billing interval. It takes effect immediately with proration.

### What Happens on Upgrade

1. **Billing period restarts** from the change date
2. **Allocations reset** to the new plan (credits, balance, usage counters)
3. **Credit issued** for unused time on the old plan
4. **Full charge** for the new plan (new period starts fresh)
5. **Pending overage** from old plan is settled

```
Customer on Starter $29/mo (paid January 1)
  Upgrades to Pro $99/mo on January 15

  Old plan credit: $29 x (15 remaining / 30 total) = $14.50
  New plan charge: $99 (full price, period resets to Jan 15 - Feb 15)
  Net charge: $84.50
```

### Upgrade with Pending Usage

If the customer has accumulated overage on the old plan, that overage is settled at the old plan's rates as part of the upgrade.

```
Starter $29/mo, 10K API calls included, $0.02/extra
  Customer used 15K calls (5K overage)
  Upgrades to Pro $99/mo

  Plan credit: $14.50
  Pending overage: 5K x $0.02 = $100 (old plan's rate)
  New charge: $99
  Total billed: $99 - $14.50 + $100 = $184.50
```

### Feature Access on Upgrade

Immediate. The customer gets the new plan's features, limits, and allocations the moment the upgrade processes. Old usage counters reset.

## Downgrades

A downgrade means the customer moves to a lower-ordered plan in the same group, a shorter billing interval, or a free plan. It takes effect at the end of the current billing period.

### What Happens on Downgrade

1. **Customer keeps current plan** for the remainder of the period
2. **No credit issued** (customer enjoys what they paid for)
3. **At renewal**, subscription switches to the new plan at the new price
4. **New plan's allocations** apply from the next period

### Downgrade with Seats Exceeding New Limit

If the customer has 8 seats and downgrades to a plan that includes 5, the result depends on the target plan's seat feature:

- **Overage enabled:** the change goes through and the 3 extra seats are billed on the new plan. Show: "You have 8 active seats. New plan includes 5. Extra seats cost $25/each."
- **Overage disabled:** an immediate change is rejected with `seat_limit_exceeded`. A scheduled downgrade returns `seatLimitWarning` (feature, current seats, included, effective date) and is **canceled at renewal** if seats still exceed the limit; one that sends `effective` is rejected at once instead. Show the warning and ask the customer to remove seats before the renewal.

### Downgrade with Usage Exceeding New Limit

Similarly, if current usage exceeds the new plan's included amount, the change is allowed with a warning showing estimated overage costs at the new plan's pricing.

## Billing Interval Changes

Changing the billing interval uses a fixed order: weekly, monthly, quarterly, semiannual, yearly.

| Change | When Applied | Reasoning |
|--------|-------------|-----------|
| Monthly to yearly | **Immediate** | Commitment upgrade, usually better per-month price |
| Yearly to monthly | **At end of period** | Commitment downgrade, customer paid for the year |

Interval direction is evaluated before plan-group order. A move to a longer interval is immediate even when the target plan has a lower order; a move to a shorter interval is scheduled even when the target plan has a higher order. When the interval stays the same, plan-group order decides.

After an interval change, a plan version move scheduled at renewal applies at the next renewal that actually happens, and `scheduledVersionChange.effectiveAt` shows that date.

## Choose When a Change Applies

`changePlan` and `previewChange` accept `effective` on a change between paid plans:

| `effective` | When Applied | What the customer pays |
|--------|-------------|-----|
| `now` | **Immediately** | The new plan's full price and extra seats, plus the old plan's extra usage so far, minus the credit for unused days. Any credit left over stays as customer credit |
| `period_end` | **At end of period** | Nothing now. At renewal, the new plan's full price plus the extra usage of the period that ends, at the old plan's terms |

With `effective`, the new plan can be any paid plan of the organization, inside or outside the subscription's plan group. A change from a free plan accepts only `now`, and a change to a free plan only `period_end`.

## Plan Groups

A plan group defines which plans are upgrade/downgrade paths of each other (e.g., Starter, Pro, Enterprise). The customer portal and the dashboard only change plans within the same **plan group**, and so does the API unless the request sends `effective`.

A change to another plan, now or at renewal (including a scheduled downgrade or a cancellation into the plan group's default plan), lands on that plan's current version. The subscription's currency never changes, so the target plan must sell that currency in the customer's country; otherwise the change is refused and the portal does not offer that plan.

A version move pending on the old plan is dropped by the plan change, with no `subscription.version_changed`. While a downgrade is only scheduled, the API and the plan's Subscribers tab still show the move with its date; revoking the downgrade lets the move apply at renewal.

Moving a subscription to a newer version of its own plan is not an upgrade or downgrade: it never prorates or restarts the period.

## Code Examples

### Create a subscription the customer can later upgrade

```typescript
const sub = await commet.subscriptions.create({
  customerId: "user_123",
  planCode: "starter",
  billingInterval: "monthly",
  successUrl: "https://app.example.com/welcome",
});
// sub.checkoutUrl -> redirect customer to complete payment
```

### Check current subscription before presenting upgrade options

```typescript
const sub = await commet.subscriptions.getActive({ customerId: "user_123" });

// sub.plan.name = "Starter"
// sub.plan.basePrice = 2900 (cents)
// sub.currentPeriod.daysRemaining = 15
// sub.features -> current feature limits and usage
```

### List available plans for upgrade/downgrade UI

```typescript
const { data: plans } = await commet.plans.list();

// Filter to the same plan group and order by sortOrder (not price):
// plans[].planGroupId, plans[].sortOrder
// plans[].prices -> billing interval options
// plans[].features -> feature comparison
```

### Generate customer portal for self-service plan changes

```typescript
const portal = await commet.portal.getUrl({ customerId: "user_123" });
// portal.portalUrl -> customer can upgrade/downgrade from here
```

The customer portal handles plan changes, proration preview, and payment automatically. Customers see a comparison of their current plan vs available plans, with prorated amounts calculated before they confirm.

### Preview and apply a change from your own UI

```typescript
const preview = await commet.subscriptions.previewChange({ id: sub.id, planCode: "pro" });
// preview.estimatedTotal, preview.isUpgrade, preview.effectiveDate

const change = await commet.subscriptions.changePlan({ id: sub.id, planCode: "pro" });
// change.outcome: "completed" (applied now), "scheduled" (at period end; check
// change.seatLimitWarning), "requires_checkout" (customer must pay at
// change.checkoutUrl; send successUrl) or "processing" (payment confirms later)
```

### Move a customer to a plan of another group

```typescript
const quote = await commet.subscriptions.previewChange({ id: sub.id, planCode: "scale", effective: "now" });
// quote.estimatedTotal includes quote.currentPlanOverage and quote.newPlanExtraSeats

await commet.subscriptions.changePlan({ id: sub.id, planCode: "scale", effective: "now" });
```

### Undo a scheduled downgrade

```typescript
await commet.subscriptions.revokeScheduledPlanChange({ id: sub.id });
// The subscription stays on its current plan and interval
```
