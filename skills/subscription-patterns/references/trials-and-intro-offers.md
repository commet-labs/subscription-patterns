# Trials and Introductory Placement

Trials and discounts are separate. A trial is a number of free days set on a plan price (`trialDays`). An Offer holds discounts only: it changes the plan-base amount for one or more billing cycles, and any discount starts with the first invoice after the trial. Introductory placement attaches an Offer to a price so eligible new customers get it automatically.

## Free Trials

A trial gives the customer full plan access for a fixed number of days with no charge. By default the customer provides a payment method upfront (via setup checkout) and is not billed until the trial ends. A price can also start its trial with no payment method at all (see [Trials Without a Payment Method](#trials-without-a-payment-method)).

### How Trials Work

```
Customer subscribes to plan with trial
  → Status: pending_payment
  → Customer completes setup checkout (payment method, no charge)
  → Status: trialing (trialEndsAt set, normalized to midnight UTC)
  → Full access within included amounts, no charge, usage accumulates
  → Trial expires (Commet's billing run detects trialEndsAt <= now)
  → First invoice generated at the price of the subscription's plan version
  → Status: active
```

### Trial Configuration

Trial days belong to the plan price. Offers cannot hold a trial: creating an Offer with a `free_trial` phase is rejected with `400`.

```typescript
await commet.plans.updatePrice({
  id: "pln_xxx",
  priceId: "pp_xxx",
  trialDays: 14,                     // 0 removes the trial
  trialRequiresPaymentMethod: true,  // default; false starts the trial without checkout
});
```

Changing `trialDays` publishes a new plan version and affects only new subscriptions. Override the price's trial per subscription with `customTrialDays` (replaces the days) or `skipTrial: true`. Both combine with `offerId`; the Offer's discount starts after the trial.

A customer gets one trial per plan. `prepaidPeriods` above 1 and `cancelAtPeriodEnd: true` skip the price's trial (with `customTrialDays` above 0 they return `400`).

`subscriptions.changePlan` also takes `customTrialDays` on a change from a free plan to a paid plan, even when the customer had that plan before; `0` starts no trial. When the price's trial needs no payment method, the trial starts at once. Otherwise the response's `checkoutUrl` saves a card with nothing charged: the customer stays on the free plan until then, and the trial starts when the card is saved. An `offerId` or `promoCode` starts at the first charge after the trial; on a price whose trial needs no payment method, combining them returns `400`. Any other change with `customTrialDays` returns `400`.

### Trials Without a Payment Method

Set `trialRequiresPaymentMethod: false` on the price (it requires `trialDays`). The subscription then starts `trialing` at once, with no checkout and no charge:

```typescript
const sub = await commet.subscriptions.create({
  customerId: "user_123",
  planCode: "pro",
});
// sub.status === "trialing"
// sub.checkoutUrl === null       -> do not redirect; grant access now
// sub.hasPaymentMethod === false
```

A `null` `checkoutUrl` therefore means either a free plan (`active`) or a card-less trial (`trialing`). Check `status` before deciding what to show.

- Such a subscription cannot be created with `offerId`, `promoCode`, `cardPromotionId`, `provider` or `paymentMethodTypes` (`400`).
- The customer adds a card from the Customer Portal or through a link from `subscriptions.updatePaymentMethod`. With a card, the trial ends like any other.
- During the trial, an immediate plan change returns `409 no_payment_method` with `details.checkoutUrl` where the customer pays the change. Scheduled changes still apply.
- If the trial ends without a card, nothing is charged and no invoice is created. The subscription moves to the plan group's default plan (`subscription.plan_changed`) or, without one, is canceled with `cancelReason: "trial_ended_without_payment_method"`. `trial.expired` fires in both cases.

A plan group can also give every new customer a signup trial: create the customer with `planGroupId` and it starts on the group's signup trial plan (a paid plan whose default price has a card-less trial), or on the default plan.

### Extending a Trial

Move the end of a running trial to a later date with `subscriptions.extendTrial` or **Extend trial** in the dashboard. Nothing is charged until the new date: the first charge, or the move to the default plan without a card, happens at the new `trialEndsAt`.

```typescript
await commet.subscriptions.extendTrial({
  id: "sub_xxx",
  trialEndsAt: "2027-02-01T00:00:00.000Z", // later than the current end, at most 730 days from now
});
```

- Allowances keep refilling every month of the trial (every week on weekly plans) until it ends, and an applied Offer still starts when the trial ends.
- It is refused with `409` while a cancellation, pause or plan change is pending, or a plan-change payment is processing.
- `trial.extended` fires; `trial.will_end` can fire again when the end moves to another UTC day.

### Trial Conversion

When the trial ends, the system charges the price of the plan version the subscription is on. A plan price change during the trial publishes a new version and does not reach existing trials unless the founder moves them.

A trial moved at renewal converts on the new version. The move is dated at the trial end (`scheduledVersionChange.effectiveAt`), nothing changes during the trial, and the first charge is already on the new version.

### Skipping Trials

Sometimes you want to bypass the trial for a specific customer:

```typescript
const sub = await commet.subscriptions.create({
  customerId: "user_123",
  planCode: "pro",
  skipTrial: true,
});
// sub.checkoutUrl -> redirects to payment (not setup) checkout
```

### During a Trial

- Full feature access at the plan's limits
- Usage within included amounts works (metered features track consumption); overage is blocked until the subscription becomes active
- No invoices or charges
- Customer can cancel at any time; a scheduled cancellation ends at trial end without a charge

## Intro Offers

An Introductory Offer is not a separate catalog type. It is an existing Offer attached to one base plan price through introductory placement. An Offer used as introductory contains exactly one finite `percentage` or `amount_off` phase; it cannot use `fixed_price` or an open-ended discount. It activates automatically for eligible customers unless checkout receives an explicit `offerId`.

```typescript
const offer = await commet.offers.create({
  name: "Starter onboarding",
  phases: [{ type: "percentage", durationCycles: 3, percentage: 3000 }], // 30% off for 3 cycles
});
// Then attach it to the price in the dashboard: open the price and choose "Add intro offer".
```

### How Intro Offers Work

```
New customer subscribes
  → System checks current eligibility
  → Price's automatic Introductory Offer is selected
  → Accepted phases are persisted as an immutable Offer Application
  → Discount applies to the plan-base line for its configured cycles
  → After the phases finish: normal pricing automatically
```

### Discount Types

| Type | How It Works | Example |
|------|-------------|---------|
| Percentage (`percentage`) | Reduces the plan base by X% | 50% off = $99 plan billed at $49.50 |
| Fixed amount (`amount_off`) | Reduces the plan base by $X | $30 off = $99 plan billed at $69 |
| Fixed price (`fixed_price`) | Charges a set price per cycle; `0` gives free cycles | 3 months at $0, then normal price. Promo codes and direct Offers only, not introductory |

Percentage values use basis points (10000 = 100%). A 25% discount is stored as `2500`. An Offer can chain several phases; only the last may be open-ended (`durationCycles: null`).

### Eligibility

Current eligibility excludes a customer who already has an `active`, `past_due`, or `paused` subscription in the organization. Historical canceled subscriptions do not create a lifetime ban.

| Customer Type | Eligible? |
|---------------|-----------|
| No active, past-due, or paused subscription | Yes |
| Active, past-due, or paused subscription | No |
| Previously canceled subscription | Yes, if no current blocker remains |
| Active customer upgrading/downgrading | No |

### Intro Offer + Plan Change

A discount belongs to the subscription, not to the plan. When the customer changes to another paid plan or billing interval, the same Offer Application keeps going on the new plan for the cycles it still had left, and the charge for the change counts as the next discounted cycle. The proration credit is based on what the customer actually paid, not the list price.

```
Customer on Starter $99/mo with 50% off for 3 cycles, paid cycle 1 ($49.50)
  Upgrades to Pro $199/mo on day 15 (15/30 days remaining)

  Credit: $49.50 x (15/30) = $24.75  (based on what was paid)
  Charge: $199 x 50% = $99.50        (cycle 2 of the discount)
  Billed: $74.75
  Next renewal: $99.50 (cycle 3), then $199
```

The discount ends with the change only when:
- the Offer is limited to plans (`planIds`) or a billing interval that leaves out the new plan or interval;
- the change passes its own `offerId` or `promoCode`, which applies that Offer with its full duration instead (immediate changes only; scheduled changes accept neither);
- the change moves to a free plan.

### Catalog Changes

An Offer's phases, prices, and durations can change until a checkout or subscription first uses it, before any payment. After that they stay locked, and changing them returns `409 offer_terms_locked`: create another Offer for different terms. Deactivating or archiving an Offer changes future selection only. Existing subscriptions keep the accepted phases stored in their Offer Application. The plan price is separate from the Offer terms: renewals read the selected price in the subscription's plan version.

## Trials + Intro Offers Together

The trial comes from the price and the discount from the Offer. The customer gets the free trial first, then pays the discounted price for N cycles, then transitions to normal pricing.

```
Plan: Pro $99/mo, price trialDays: 14, intro Offer: 50% off for 3 cycles

Timeline:
  Day 0-14:   Trial (free, full access)
  Month 1-3:  $49.50/mo (intro offer)
  Month 4+:   $99/mo (normal price)
```

At checkout, Commet resolves one Offer source. Omitting `offerId` allows the price's automatic introductory placement when the customer is eligible. Passing a direct `offerId` overrides it. Promo Codes reference an independent Offer with one or more discount phases (every phase but the last must be finite), but validation rejects the code with `intro_offer_active` while an eligible automatic Introductory Offer applies.

## Gotchas

**Trial price follows the plan version.** The price charged at trial end is the price of the subscription's plan version. If you raise prices during someone's trial, they pay the old price unless you move them to the new version.

**Intro offer credit uses effective price.** When calculating proration credits for a plan change, the credit is based on the discounted amount the customer actually paid, not the list price.

**Eligibility is not a lifetime-history rule.** It currently blocks active, past-due, and paused subscriptions. Verify the creation service before changing this policy.

**Currency-specific Offer phases are explicit.** `amount_off` and `fixed_price` phases carry an amount for each supported currency. Commet does not silently fall back across currencies.

## Code Examples

### Create a subscription (trial auto-applies from plan config)

```typescript
const sub = await commet.subscriptions.create({
  customerId: "user_123",
  planCode: "pro",
  successUrl: "https://app.example.com/welcome",
});

// If the price has a trial that requires a payment method, checkout saves the
// method without charging it. If the trial needs no payment method,
// sub.checkoutUrl is null and sub.status is "trialing".
// If the selected price has an automatic Intro Offer and the customer is
// eligible, it applies when offerId is omitted.
// sub.checkoutUrl (when not null) -> redirect customer here
```

### Check subscription status during trial

```typescript
const sub = await commet.subscriptions.getActive({ customerId: "user_123" });

if (sub?.status === "trialing") {
  // Customer is in free trial
  // sub.trialEndsAt = trial end instant
}
```

### Check feature access (works the same during trial)

```typescript
const access = await commet.featureAccess.get({
  code: "advanced_analytics",
  customerId: "user_123",
});
// access.allowed = true (full access during trial)
```
