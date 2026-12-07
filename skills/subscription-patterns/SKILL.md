---
name: subscription-patterns
description: Use when implementing subscription billing — free trials, intro offers, plan upgrades/downgrades, proration logic, dunning and payment retries, cancellation flows, plan groups, or add-ons. Contains patterns for the full subscription lifecycle.
license: MIT
metadata:
  author: commet
  version: "1.0.0"
  homepage: https://commet.co
  source: https://github.com/commet-labs/subscription-patterns
---

# Subscription Billing Patterns

Universal patterns for the full subscription lifecycle. These apply to any billing system — the examples use `@commet/node` but the logic is the same everywhere.

## Subscription State Machine

Every subscription moves through these states:

```
draft → pending_payment → trialing → active → canceled
                               │          │
                               └──────────┴→ past_due
                                              │
                                              ├→ active
                                              └→ canceled

trialing / active → paused → (resume) → trialing / active
                           └→ (cancel) → canceled
```

The persisted statuses are `draft`, `pending_payment`, `trialing`, `active`, `past_due`, `paused`, and `canceled`. Access is granted for `trialing`, `active`, and `past_due`; `paused` has no access.

**One open subscription relationship per customer.** Treat the active endpoint and current API errors as the source of truth when deciding whether a new subscription may be created. Do not recreate lifecycle rules from stale status lists.

**An unpaid checkout is not a subscriber yet.** A `draft` or `pending_payment` subscription follows the latest version of what was requested: the plan's current version for a plan code, the experiment's latest version for an experiment code such as `pro:price-test`, or the exact version for a `planVersionId`. Repeating the same creation request reuses it (200, same subscription and checkout link). A different plan, experiment, version, interval, or price replaces it: the old subscription is canceled, its invoice voided, and its link expired.

## Quick Reference

| Task | File |
|------|------|
| Implement free trials | [trials-and-intro-offers.md](references/trials-and-intro-offers.md) |
| Add intro offer discounts | [trials-and-intro-offers.md](references/trials-and-intro-offers.md) |
| Handle plan upgrades | [upgrades-downgrades.md](references/upgrades-downgrades.md) |
| Handle plan downgrades | [upgrades-downgrades.md](references/upgrades-downgrades.md) |
| Change billing interval | [upgrades-downgrades.md](references/upgrades-downgrades.md) |
| Calculate proration | [proration-logic.md](references/proration-logic.md) |
| Handle mid-cycle plan changes | [proration-logic.md](references/proration-logic.md) |
| Implement failed payment retries | [dunning-and-retries.md](references/dunning-and-retries.md) |
| Build grace period logic | [dunning-and-retries.md](references/dunning-and-retries.md) |
| Cancel a subscription | [cancellation-flows.md](references/cancellation-flows.md) |
| Pause and resume a subscription | [cancellation-flows.md](references/cancellation-flows.md) |
| Reactivate a canceled subscription | [cancellation-flows.md](references/cancellation-flows.md) |
| Add purchasable add-ons | [addons-and-extras.md](references/addons-and-extras.md) |
| Prorate mid-cycle add-on activation | [addons-and-extras.md](references/addons-and-extras.md) |
| Preview a plan change's cost | [proration-logic.md](references/proration-logic.md) |
| Offer a discount to keep a customer | [cancellation-flows.md](references/cancellation-flows.md) |

## Commet Building Blocks

Before building one of these yourself, use what Commet already has:

| Need | Commet feature | SDK call | Docs |
|------|----------------|----------|------|
| Give a customer a higher tier for a while without changing the price | Plan grant | `customers.createPlanGrant({ id, subscriptionId, planId, duration, reason })` | [Plan grants](https://commet.co/docs/plan-grants) |
| Goodwill credit that reduces future invoices | Customer credit | `customers.createCredit({ id, amount, currency })` | [Customer credits](https://commet.co/docs/customer-credits) |
| Campaign or coupon code | Offer + promo code | `offers.create`, `promoCodes.create` | [Promo codes](https://commet.co/docs/promo-codes) |
| Discount an existing subscriber | Direct Offer | `subscriptions.applyOffer({ id, offerId })` | [Offers](https://commet.co/docs/offers) |
| Test a new price on some buyers | Plan experiment | `plans.createExperiment`, then sell `planCode: "pro:<experiment>"` | [Plan versions](https://commet.co/docs/plan-versions) |
| Move existing customers to a new price | Plan move | `plans.createMove`, `subscriptions.changeVersion` | [Plan versions](https://commet.co/docs/plan-versions) |
| Free fallback after a cancellation, failed payments or a card-less trial | Plan group default plan | `plans.create({ planGroupId, isFree: true, isDefault: true })` | [Plan groups](https://commet.co/docs/plan-groups) |
| Charge several periods upfront | Pay in advance | `subscriptions.create({ prepaidPeriods })` | [Pay in advance](https://commet.co/docs/pay-in-advance) |
| Simulate renewals, trials and dunning in sandbox | Test Clock | `testClock.advance`, `testClock.get` | [Testing](https://commet.co/docs/testing-sandbox) |

## Key Principle

Do not infer subscription behavior from a generic fairness rule. In Commet, plan changes are classified from billing interval, plan-group order, and paid/free transitions. Every subscription is pinned to a version of its plan: a plan edit publishes a new version for new subscribers, and existing subscriptions keep their version's prices and features until the merchant moves them, now or at renewal. Accepted Offer phases remain immutable. Use the linked reference for the exact operation you are implementing.
