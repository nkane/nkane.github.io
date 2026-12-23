---
title: "ShadowMap: Let the Price Decide the Tier"
description: "A Stripe webhook that granted one hardcoded tier made the top plan unreachable. Deriving the tier from the subscription's price, never granting a tier for an unknown price, dropping an event that carries no price, and treating the webhook as a notification so event order stops mattering."
pubDate: 2026-12-25
tags: ["engineering", "go", "shadowmap", "stripe", "billing"]
---


# A plan nobody could be on

Billing code is really easy to underestimate. It looks like plumbing: you wire up a webhook, flip a
column, and move on to the fun stuff. Then one day you realize the fanciest plan you sell is one nobody can actually
be on.

ShadowMap has three tiers: free, `monitoring` (continuous scans and a change feed, self-serve) and
`monitoring_agent` (monitoring plus an on-prem agent, sold through a sales conversation). Stripe handles the
payments, and a webhook tells ShadowMap when a subscription starts, changes or ends.

The first version of that webhook handled `checkout.session.completed` and the subscription update and delete
events, and when a subscription went live, it set the org's tier to `monitoring`. Always. That was fine while
`monitoring` was the only thing you could buy. Once the agent tier existed, it meant a customer could sign a contract,
get a subscription created in the Stripe dashboard on the agent price, pay for it, and land on `monitoring`. The top
tier was unreachable through the one code path that grants tiers. Not exactly a great look for the plan with the
biggest price tag.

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
and someone complains, which honestly is the failure I want. The opposite failure, a misconfigured price silently
granting the top tier, is the one nobody ever complains about, and I'd never find out.

Trials map to the price's tier, so the 14-day self-serve trial still grants `monitoring` like before. And continuous
monitoring, which used to switch on only for `monitoring`, now switches on for any paid tier, so agent customers
keep their scan schedules.

# The event that couldn't say

The issue asked for the handler to keep `checkout.session.completed`. I ended up dropping it instead.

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

# What it still trusted

Dropping the checkout event removed one ordering race. Writing this post up, I noticed it didn't remove the general
one, which was a bit of an "oh no" moment.

The handler applied whatever event arrived, using the state in that event's payload, and the store did a plain
`UPDATE org_settings SET ... tier = $4`. Last write wins. Stripe retries failed deliveries with backoff and doesn't
promise order, so consider a customer who cancels shortly after an update:

1. `customer.subscription.updated` (status active) is sent, and ShadowMap's endpoint times out on it.
2. The customer cancels. `customer.subscription.deleted` is delivered and the org goes to free.
3. Stripe retries the update event from step 1. The handler sees active on a recognized price and sets the tier back
   to paid.

The org is then on a paid tier with a canceled subscription, and nothing corrects it until the next event for that
customer, which may never come.

Two smaller assumptions sat next to it:

- **One subscription per customer.** The handler didn't check which subscription an event was about. A customer with
  an old canceled subscription and a new active one could be downgraded by a late event about the old one.
- **One item per subscription.** The price came from `sub.Items.Data[0]`. Fine for how ShadowMap sells today, wrong
  the day anyone adds a second line item.

# The webhook is a notification

The standard fix for all three is the same, and it's what shipped (PR #289): treat the webhook as a notification, not
as data. The event's signature is still checked, and it still names the customer, but the handler no longer believes anything
else in it. It asks Stripe for the customer's subscriptions right then, all of them in any status, and derives the
tier from their current state:

```go
func Entitlement(cfg *config.Config, subs []Subscription) (string, *Subscription) {
	tier := store.TierFree
	var best, newest *Subscription
	for i := range subs {
		s := &subs[i]
		if newest == nil || s.Created.After(newest.Created) {
			newest = s
		}
		if s.Status != "active" && s.Status != "trialing" {
			continue
		}
		for _, p := range s.PriceIDs {
			t, ok := TierForPrice(cfg, p)
			if !ok {
				continue
			}
			switch {
			case best == nil, tierRank[t] > tierRank[tier]:
				tier, best = t, s
			case tierRank[t] == tierRank[tier] && laterEnd(s, best):
				best = s
			}
		}
	}
	if best != nil {
		return tier, best
	}
	return store.TierFree, newest
}
```

It's the same rule as before, applied to everything the customer has instead of one payload. Free unless a live
subscription is on a recognized price. Every item's price counts, not just the first. If two subscriptions grant
tiers, the higher tier wins, and between equals the one that runs longer is recorded. If nothing grants a tier, the
org is free and the newest subscription's ID and status are recorded, so the org's record still shows that it was
canceled rather than looking like it never paid.

Replay the race with that in place. The retried update event from step 3 arrives, the handler reads the customer's
subscriptions, Stripe says the only one is canceled, and the org stays free. A stale event can only trigger a fresh
read, and a fresh read can't be stale. I really like how simple that ends up being. Which subscription the event was about, and whether it arrived first or last,
stops mattering.

The one new failure is Stripe itself being unreachable. Then the handler changes nothing and returns 502, and Stripe's
own retry delivers the event again later. That's the right direction to fail: the old state stays as it was until
there's a real answer.

I considered the cheaper fix, storing each subscription's last-applied event timestamp and ignoring anything older.
It fixes the reordering but not the other two assumptions, and it needs a new column and careful handling of events
with equal timestamps. One API call per subscription event is nothing at ShadowMap's volume.

Four new webhook tests pin it down: a stale active event after a cancel leaves the org on free, an event about an old
canceled subscription doesn't override a live one, a recognized price on the second line item grants its tier, and a
failed Stripe read returns 502 with the org untouched. All four fail against the old handler.

# Fin

What I keep coming back to with this one is that every bug lived in the gap between what an event said and what was
actually true at Stripe. The first version trusted a hardcoded tier, the second trusted the payload, and the fix was
to stop trusting the event at all and just go ask.

If there is anything to take away from this, it's to derive entitlements from what was actually bought. The price ID
is the fact, while a tier name in handler code is an opinion that goes stale the day a new plan ships. Start every
customer at the lowest tier and only grant access on positive evidence, so an unknown input costs the customer
access instead of silently costing you revenue. Ignore events that can't answer the question you're asking. And
remember that webhooks show up in whatever order they feel like; if your handler applies payload state with
last-write-wins, a retry can undo a cancel. Re-read the current state, or reject anything older than what you've
already applied.
