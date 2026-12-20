---
title: "ShadowMap: Let the Price Decide the Tier"
description: "A Stripe webhook that granted one hardcoded tier made the top plan unreachable. Deriving the tier from the subscription's price, never granting a tier for an unknown price, dropping an event that carries no price, and the ordering problem that's still there."
pubDate: 2026-12-25
tags: ["engineering", "go", "shadowmap", "stripe", "billing"]
---


# A plan nobody could be on

ShadowMap has three tiers: free, `monitoring` (continuous scans and a change feed, self-serve) and
`monitoring_agent` (monitoring plus an on-prem agent, sold through a sales conversation). Stripe handles the
payments, and a webhook tells ShadowMap when a subscription starts, changes or ends.

The first version of that webhook handled `checkout.session.completed` and the subscription update and delete
events, and when a subscription went live, it set the org's tier to `monitoring`. Always. That was fine while
`monitoring` was the only thing you could buy. Once the agent tier existed, it meant a customer could sign a contract,
get a subscription created in the Stripe dashboard on the agent price, pay for it, and land on `monitoring`. The top
tier was unreachable through the one code path that grants tiers.

# The price is the source of truth

The fix (#237) stops asking "did a subscription start?" and asks "what is this subscription for?" Stripe already
records that: every subscription item has a price, and every price ShadowMap sells is in config. Mapping one to the
other is a small function:

```go
func TierForPrice(cfg *config.Config, priceID string) (string, bool) {
	if cfg == nil || priceID == "" {
		return "", false
	}
	switch priceID {
	case cfg.StripePriceMonitoring, cfg.StripePriceMonitoringAnnual:
		return store.TierMonitoring, true
	case cfg.StripePriceAgent, cfg.StripePriceAgentAnnual:
		return store.TierMonitoringAgent, true
	}
	return "", false
}
```

The webhook handler then resolves the tier from status and price together:

```go
tier := store.TierFree
switch ev.Status {
case string(stripe.SubscriptionStatusActive), string(stripe.SubscriptionStatusTrialing):
	if t, ok := billing.TierForPrice(s.cfg, ev.PriceID); ok {
		tier = t
	}
}
```

The important line is the first one. The tier starts as free and only goes up if two things are true: the
subscription is live (active or trialing), and the price is one ShadowMap recognizes. Canceled, past due, unpaid, a
price from some other product on the same Stripe account, an empty price: all free. There's no path where an
unexpected input grants something. If I add a new price in Stripe and forget the config, customers on it get free
and someone complains, which is the failure I want. The opposite failure, a misconfigured price silently granting
the top tier, is the one nobody complains about.

Trials map to the price's tier, so the 14-day self-serve trial still grants `monitoring` like before. And continuous
monitoring, which used to switch on only for `monitoring`, now switches on for any paid tier, so agent customers
keep their scan schedules.

# The event that couldn't say

The issue asked for the handler to keep `checkout.session.completed`. I dropped it instead.

The reason is in the payload. A Checkout Session event says a checkout finished, for which customer, and which
subscription it created. It does not include the line items, so it doesn't say which price was bought. A handler
that wants to set a tier from that event has two options, both bad:

- **Hardcode a tier.** That's the bug being fixed.
- **Set free and wait for the subscription event.** Stripe doesn't guarantee delivery order. If
  `customer.subscription.created` arrives first and sets `monitoring`, then the checkout event arrives and sets free,
  a paying customer gets downgraded a second after they paid.

Meanwhile `customer.subscription.created` fires for every new subscription, both self-serve checkouts and
subscriptions a salesperson creates in the dashboard, and it carries the status and the price. It strictly
supersedes the checkout event for this purpose. So the handler now listens only to the three subscription
lifecycle events, and treats a deletion as a cancel regardless of the status on the object.

The tests cover the cases that matter: agent price to `monitoring_agent`, annual monitoring to `monitoring`, unknown
price to free, an unknown price downgrading an org that used to be paid, cancel to free, re-delivery of the same
event being idempotent, and monitoring schedules following the tier across cancel and resubscribe.

# What it still trusts

Dropping the checkout event removed one ordering race. Writing this up, I noticed it didn't remove the general one.

The handler applies whatever event arrives, using the state in that event's payload, and the store does a plain
`UPDATE org_settings SET ... tier = $4`. Last write wins. Stripe retries failed deliveries with backoff and doesn't
promise order, so consider a customer who cancels shortly after an update:

1. `customer.subscription.updated` (status active) is sent, and ShadowMap's endpoint times out on it.
2. The customer cancels. `customer.subscription.deleted` is delivered and the org goes to free.
3. Stripe retries the update event from step 1. The handler sees active on a recognized price and sets the tier back
   to paid.

The org is now on a paid tier with a canceled subscription, and nothing will correct it until the next event for
that customer, which may never come.

Two smaller assumptions sit next to it:

- **One subscription per customer.** The handler doesn't check which subscription an event is about. A customer with
  an old canceled subscription and a new active one can be downgraded by a late event about the old one.
- **One item per subscription.** The price comes from `sub.Items.Data[0]`. Fine for how ShadowMap sells today, wrong
  the day anyone adds a second line item.

The standard fix for all three is the same: treat the webhook as a notification, not as data. When any subscription
event arrives, fetch the customer's subscriptions from the Stripe API right then and derive the tier from their
current state. A stale event then triggers a fresh read and can't apply stale data. The cheaper version is to store
the event's `created` timestamp per subscription and ignore anything older than what's already applied. Either way
it's on the list.

# Takeaways

- **Derive entitlements from what was bought.** The price ID is the fact. Tier names in handler code are an opinion
  that goes stale the day a new plan ships.
- **Default to the lowest tier.** Start from free and only grant on positive evidence. An unknown input should cost
  the customer access, not cost you revenue silently.
- **Ignore events that can't answer the question.** An event without the price can only guess, and a guess that
  arrives out of order is a downgrade.
- **Webhooks arrive in any order.** If the handler applies payload state with last-write-wins, a retry can undo a
  cancel. Re-read the current state, or reject events older than the one you already applied.
