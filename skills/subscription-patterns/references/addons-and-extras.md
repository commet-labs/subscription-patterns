# Add-ons and Extras

Purchasable feature extensions that customers add to their existing subscription. Each add-on links to one feature and has its own pricing, activated mid-cycle with proration.

## What Add-ons Are

Add-ons let customers extend their subscription with features not included in their plan. Unlike plan upgrades (which replace the entire plan), add-ons layer on top of the current subscription.

```
Subscription (Pro plan)
  ├── Plan features (included)
  │   ├── API calls: 100K included
  │   ├── Team members: 10 included
  │   └── Custom branding: enabled
  └── Add-ons (purchased separately)
      ├── Priority support: $49/mo (boolean)
      └── Extra storage: $19/mo, 50GB included (metered)
```

## Consumption Model Compatibility

An add-on's consumption model must match the plan's model OR be `boolean`. This prevents mismatched billing logic (e.g., a credits-based add-on on a metered plan).

| Add-on Model | Allowed on Plan Model |
|-------------|----------------------|
| `boolean` | Any plan (metered, credits, balance) |
| `metered` | Metered plans only |
| `credits` | Credits plans only |
| `balance` | Balance plans only |

Boolean add-ons are the most common — they simply enable a feature (like priority support or SSO) regardless of the plan's consumption model.

## Activation Flow

When a customer activates an add-on mid-cycle, they pay a prorated amount for the remainder of the current billing period. At the next renewal, they pay the full add-on price.

```
Billing period: Jan 1 - Jan 31 (30 days)
Add-on activated: Jan 15 (15 days remaining)
Add-on price: $49/mo

Prorated charge: $49 x (15/30) = $24.50
  → Charged immediately via separate invoice
  → Add-on active from Jan 15

Next renewal (Jan 31):
  → Plan base + add-on full price ($49) on regular invoice
```

### Activation Steps

1. Validate consumption model compatibility with current plan
2. Check that the subscription's plan version sells the add-on; an add-on that only a newer version sells is refused until the subscription moves to that version
3. Resolve the price the subscription's plan version sets for the add-on in the subscription's country and currency
4. Calculate prorated charge: `fullPrice x (daysRemaining / totalDays)`
5. If charge > $0: process payment with tax
6. Create add-on record (status = active)
7. Feature becomes available immediately

The prorated charge creates a separate invoice with type `addon_activation`.

## Deactivation

When a customer deactivates an add-on, it is turned off immediately. No refund is issued for the remaining period.

| Aspect | Behavior |
|--------|----------|
| When takes effect | Immediately |
| Refund | None |
| Feature access | Revoked, unless the plan or a plan grant also provides it |
| Next invoice | Add-on line removed |

## Billing at Renewal

At each billing cycle renewal, active add-ons are included in the regular invoice:

```
Invoice for Feb 1 - Feb 28:
  Plan base (Pro):          $99.00
  Add-on (Priority support): $49.00
  Add-on (Extra storage):    $19.00
  Subtotal:                 $167.00
  Intro offer discount:     -$0.00  (if applicable)
  Total:                    $167.00
```

Add-on lines appear after the plan base but before feature overages. Current introductory, direct, and Promo Code Offer applications apply only to the plan-base line, not add-ons or feature overages.

## Add-on Features

Each add-on is linked to exactly one feature. The add-on defines how that feature behaves:

| Add-on Field | Purpose |
|-------------|---------|
| `basePrice` | Monthly/yearly price in settlement cents |
| `consumptionModel` | boolean, metered, credits, or balance |
| `includedUnits` | Units included (for metered add-ons) |
| `overageRate` | Per-unit overage price (for metered/balance) |
| `creditCost` | Credits per unit (for credits model) |

### Boolean Add-on

Simply enables a feature. No units, no overage.

```
Add-on: Priority Support ($49/mo)
  consumptionModel: boolean
  → Feature "priority_support" enabled
```

### Metered Add-on

Includes units with optional overage pricing.

```
Add-on: Extra Storage ($19/mo)
  consumptionModel: metered
  includedUnits: 50 (GB)
  overageRate: 5000 (rate scale: $0.50/GB over 50)
```

## One Add-on Per Feature

Each feature can only have one add-on per organization. A customer cannot activate the same add-on twice on one subscription. This prevents duplicate feature grants and billing confusion.

## Business Rules Summary

1. **One feature per add-on** per organization
2. **Model must match** plan model or be boolean
3. **Cannot activate twice** on the same subscription
4. **Mid-cycle = prorated** charge immediately
5. **Deactivation = no refund**, feature revoked
6. **Cannot archive** an add-on that has active subscriptions
7. **Soft deletion only** (preserves billing history)

## Code Examples

### Check feature access (works for plan features and add-on features)

```typescript
const access = await commet.featureAccess.get({
  code: "priority_support",
  customerId: "user_123",
});
// access.allowed = true if add-on is active (or included in plan)
```

### Get detailed feature info

```typescript
const access = await commet.featureAccess.get({
  code: "extra_storage",
  customerId: "user_123",
});
// For a usage feature on a metered plan, access.consumption carries:
// unitsUsed      = 35 (GB used)
// includedUnits  = 50 (plan plus add-on)
// remainingUnits = 15
// overage.units  = 0
```

### Track usage against an add-on's metered feature

```typescript
await commet.usage.track({
  customerId: "user_123",
  featureCode: "extra_storage",
  value: 5, // 5 GB uploaded
});
```

### Activate or deactivate from your app

```typescript
const activation = await commet.subscriptions.activateAddon({
  id: "sub_xxx",
  addonId: "add_xxx",
  successUrl: "https://app.example.com/billing", // optional
});
// Charges the prorated amount on the saved payment method; the add-on is
// active once the payment is confirmed. With successUrl, a customer without a
// saved method (or with a declined one) gets status "requires_checkout" and a
// checkoutUrl to pay and save the method in one step.

await commet.subscriptions.deactivateAddon({ id: "sub_xxx", addonId: "add_xxx" });
// Turns it off immediately, no refund.

const active = await commet.addons.listActive({ customerId: "user_123" });
```

Activation is rejected with `409` while the add-on is already active or an activation is still processing, with `addon_unavailable` when the subscription's plan version doesn't sell it, and while the subscription is `past_due` (pay through `details.recoveryUrl` first).

### Customer portal for self-service add-on management

```typescript
const portal = await commet.portal.getUrl({ customerId: "user_123" });
// Portal shows available add-ons with prorated price preview
// Customers can activate/deactivate from here
```

### List all features (plan + add-ons combined)

```typescript
const { data: features } = await commet.featureAccess.list({ customerId: "user_123" });

for (const feature of features) {
  // feature.code, feature.name, feature.type, feature.allowed
  // usage features expose feature.consumption; seats and quota expose feature.usage
  // Works the same whether the feature comes from a plan or add-on
}
```

## Gotchas

**Proration uses the same time-based formula as plan upgrades.** `fullPrice x (daysRemaining / totalDays)`. No special logic.

**Deactivation is immediate with no refund.** Unlike plan downgrades (which wait until period end), add-on deactivation takes effect now. The customer chose to remove it.

**Add-on pricing belongs to the plan version.** An add-on's base price is in USD settlement cents. Each plan version sells its own set of add-ons, priced per country by hand or following the USD price at the country's exchange rate, and activation uses the subscription's version.

**Boolean add-ons work on any plan.** You do not need to check the plan's consumption model for boolean add-ons. They always work.
