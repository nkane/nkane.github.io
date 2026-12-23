---
title: "ShadowMap: Three Roles, One Owner"
description: "ShadowMap accounts used to have exactly one user. Making them multi-user meant a user < admin < owner ladder, a policy package that fails closed, a single-owner rule enforced in three layers, and an org-deletion path that cancels the Stripe subscription before it deletes anything."
pubDate: 2026-12-30
tags: ["engineering", "security", "go", "shadowmap", "postgres", "authorization"]
---

# One user per org, hardcoded

Until this summer every ShadowMap organization had exactly one member: whoever created it. The `org_members` table
had a `role` column, every row said `'owner'`, and nothing ever read it. That's fine for a solo founder testing their
own domains. It stops working the first time a security team signs up, because a security team has an analyst who
triages findings, a lead who decides which domains get scanned, and someone in finance who owns the credit card, and
those three shouldn't all have the same buttons.

This post covers the multi-user work: the role model, how it's enforced, the rule that an org always has exactly one
owner, and the most dangerous endpoint in the product, the one that deletes an org.

# The tenant boundary comes first

ShadowMap is multi-tenant on Postgres row-level security. Every tenant read and write goes through `db.WithOrg`,
which sets the org for the transaction, and RLS policies make other orgs' rows invisible. That's the subject of
ADR 0001, and the RBAC decision (ADR 0016) starts by saying what it won't touch:

> RBAC is a second check layered *inside* the tenant boundary, never a way around it.

The rejected option that matters most is a **platform superuser**: a role that can see every tenant, for support or
debugging. It's convenient; however, it's also a single credential that can read every customer's attack surface, in a product
whose entire job is finding exposed things. I couldn't think of a worse thing to leave lying around. So the owner role is the top of its own org and nothing more. If
cross-tenant support access is ever needed, it'll be a separate surface with its own authentication and audit trail.

# A three-rung ladder

There are three roles, and each one includes everything below it:

| Action | user | admin | owner |
|---|:-:|:-:|:-:|
| View findings, reports, dashboards | ✓ | ✓ | ✓ |
| Triage findings | ✓ | ✓ | ✓ |
| Manage domains, start scans, org config | | ✓ | ✓ |
| Manage billing | | ✓ | ✓ |
| Invite and remove members, change roles | | ✓ | ✓ |
| Transfer ownership, delete the org | | | ✓ |

I considered per-resource ACLs and custom roles, and rejected both as way too much for where the product is today. A fixed
ladder can be explained in one table, tested exhaustively, and you can't accidentally build a role that can delete
the org but can't see findings.

# Policy as a lookup table

The policy lives in a small package, `internal/perm`, with no I/O at all. Actions are named `resource:verb`. Each
action has a minimum role, and roles have ranks:

```go
var roleRank = map[string]int{
	store.RoleUser:  1,
	store.RoleAdmin: 2,
	store.RoleOwner: 3,
}

func Can(role string, action Action) bool {
	need, ok := minRole[action]
	if !ok {
		return false
	}
	return roleRank[role] >= roleRank[need]
}
```

Both failure modes deny. An action missing from `minRole` returns false. An unknown role has rank 0 (Go's zero value
for a missing map key), which satisfies nothing. So a typo in a role string, a new action someone forgot to add to the
table, or a corrupted row all end in "no." The test suite runs the full cross product, every role against every
action, plus the unknown cases.

On the API side, a middleware resolves the caller's role for the active org and asks the policy:

```go
role, err := s.store.Membership(r.Context(), orgFromContext(r.Context()), userID)
if errors.Is(err, store.ErrNotMember) {
	httpError(w, http.StatusForbidden, "not a member of this organization")
	return
}
if !perm.Can(role, action) {
	httpError(w, http.StatusForbidden, "insufficient permissions for this action")
	return
}
```

Each route declares its action where it's registered, `r.With(s.requirePerm(perm.ActionManageDomains)).Post(...)`,
so reading the router tells you who can call what. Reads and finding triage are open to every member. Everything that
changes configuration, spends money or touches people needs admin.

# Rules that depend on the target

The ladder covers what the caller's role allows. It can't express "an admin may remove members, **except the
owner**", because that depends on who's being removed, not just who's asking. Those rules live one layer down, in the
store, and come back as sentinel errors the API maps to 403s:

- `ErrOwnerExists`: you can't add a second owner or promote someone to owner.
- `ErrLastOwner`: you can't demote or remove the only owner.
- `ErrNotOwner`: only the owner can hand off ownership.

Keeping these in the store means they hold no matter which handler calls `SetMemberRole`. The policy package answers
"may this role do this kind of thing?" and the store answers "is this particular change allowed?"

# Exactly one owner, three times over

The invariant I cared most about is that every org has **exactly one** owner. Zero owners is an org nobody can
delete or transfer, with a subscription nobody can cancel. Two owners means the question "who can delete this?" has
two answers, and I didn't want to be the one refereeing that argument. The owner is also the billing account holder, so it maps to a real person.

It's enforced in three places:

1. **The database.** A partial unique index: `CREATE UNIQUE INDEX org_members_one_owner ON org_members(org_id)
   WHERE role = 'owner'`. Postgres itself refuses a second owner row.
2. **The store.** The guards above, which turn "violates a unique index" into an error that means something.
3. **The API.** Only owner-level actions reach the transfer path at all.

The index has one consequence worth spelling out: transferring ownership has to be ordered. If you promote the new
owner first, there are briefly two owner rows and the index rejects the statement. So `TransferOwnership` runs
**demote, then promote**, in one transaction: the current owner becomes an admin, then the target becomes owner, and
the index never sees two. If anything fails partway, the transaction rolls back and the original owner is still the
owner. The tests check that explicitly: a transfer to a non-member, or from a non-owner, leaves the org exactly as it
was.

# Invites can't mint owners

People join through invites: a random token, single-use, expiring after seven days, with the role fixed at creation.
The `org_invites.role` column has a `CHECK (role IN ('user', 'admin'))`, so **owner isn't invitable**. Ownership only
ever moves by transfer.

Accepting is the one place the normal tenant scoping can't work. The person accepting isn't in the org yet, so
there's no org context to set. That lookup runs under `db.System`, the deliberate cross-tenant path, and consumes the
token atomically, so it can't be accepted twice. Invite email is best effort; the create response also returns the
accept link, so an admin can send it themselves if mail is down.

# Deleting an org

The RBAC work first shipped `DELETE /v1/org` as an owner-guarded endpoint that returned `501`. Deleting a tenant is
irreversible, and it scared me enough that I wanted it in its own PR with its own safety checks.

**Owner only**, via the same `requirePerm` guard.

**Type the name.** The request body has to echo the org's exact name as `confirm_name`. A mismatch is a 400 and
nothing happens. The web UI shows a type-to-confirm modal, but the check that matters is on the server.

**Cancel billing first.** If the org has a live Stripe subscription, the handler cancels it **before** deleting
anything, and **outside** the database transaction. If Stripe says no, the response is a 502 and the org is left
alone. The failure I was designing against is a deleted org with a subscription still billing: the customer is gone
from my database, still paying, and there's no row left to explain why. Doing the external call first means the
worst case is a cancelled subscription on an org that still exists, which is recoverable.

**One transaction, explicit order.** The cascade deletes child rows before parents, one table at a time, each
`WHERE org_id = $1`, and finally the org row:

```
observations → alerts → change_events → findings → exposure_snapshots →
client_routes → schedules → scans → assets → domains → agent_installations →
org_invites → org_members → org_settings → audit_log → jobs → organizations
```

I could have added `ON DELETE CASCADE` to every foreign key. I chose the explicit list because it's readable, it's
testable, and it doesn't need a migration touching every table. Building the list by grepping every migration for
`org_id` turned up one table with no foreign key at all: `jobs` stores the org ID inside its JSON arguments, so it's
deleted with `WHERE args->>'org_id' = $1`. `ON DELETE CASCADE` would never have reached those rows.

**Audit before the audit log is gone.** The org's own `audit_log` table is one of the things being deleted, so the
handler logs the org ID, name, the actor, and per-table row counts to the application log first. After the delete,
that's the only record.

The test I trust most for this seeds a row in **every** org-scoped table for **two** orgs, deletes one, and then
checks every table against its own hardcoded list, separate from the one the cascade uses. The deleted org must be
gone from all of them, and the other org must be completely intact, including its `jobs` rows. If someone adds a
table next month and forgets the cascade, that test fails.

# Fin

Going from one user per org to real teams touched a lot more than I expected going in. The role table was the easy
part. The interesting parts were the rules that depend on who's being changed, the ordering a unique index forces on
an ownership transfer, and making sure that deleting an org can't leave someone paying for a subscription to nothing.

If there is anything to take away from this, it's to decide what RBAC can't do before you decide what it can;
"never crosses the tenant boundary" ruled out the riskiest design before I'd written a line of code. Keep the policy
pure and fail-closed so it can be tested exhaustively. Put invariants where every code path hits them, like a unique
index in the database, and let the store translate violations into errors that mean something. And when a
destructive operation can't be atomic across systems, do the external side effects first, outside the transaction,
so that the failure you're left with is one you can recover from.
