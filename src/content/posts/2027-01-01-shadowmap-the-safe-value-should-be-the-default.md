---
title: "ShadowMap: The Safe Value Should Be the Default"
description: "ShadowMap's dev-auth switch let any request act as any org, and it defaulted to on. Flipping the default, refusing the switch in production, the env parser that turned \"off\" into on, and the two places the same mistake still lives."
pubDate: 2027-01-01
tags: ["engineering", "security", "go", "shadowmap", "configuration"]
---

# A switch for local development

This is one of those bugs that makes your stomach drop a little when you finally see it written down. Nothing bad
happened, as far as I know; however, the only thing standing between ShadowMap and an open API was someone
remembering to set one environment variable.

Before ShadowMap had real sign-in, the API needed some way to know which org a request was for. The answer was a
header. Send `X-Org-ID: <uuid>` and the API treats you as that org. It's the kind of thing every multi-tenant app has
early on, and it's handy long after: tests, scripts and the local dashboard can all talk to the API without an OAuth
round trip.

The header path sits at the bottom of the auth middleware, after the real session check:

```go
if s.cfg.DevAuth {
	orgID, err := uuid.Parse(r.Header.Get("X-Org-ID"))
	if err != nil {
		httpError(w, http.StatusUnauthorized, "missing or invalid X-Org-ID (dev auth)")
		return
	}
	next.ServeHTTP(w, r.WithContext(contextWithOrg(ctx, orgID)))
	return
}
```

There's no user here, only an org. That mattered one layer down. The permission middleware, which checks whether a
user's role allows an action, starts like this:

```go
userID := userFromContext(r.Context())
if userID == uuid.Nil {
	next.ServeHTTP(w, r) // DevAuth: no user identity, allow
	return
}
```

No user means dev auth, and dev auth means skip the role check. So a header request didn't just get *into* an org.
It got owner-level access to it, including the owner-only routes [the last post](/posts/2026-12-30-shadowmap-three-roles-one-owner/)
was about: managing members, changing billing, deleting the org.

All of that is totally fine on a laptop. The problem was the default.

# Defaulted to on

```go
DevAuth: envBoolOr("SHADOWMAP_DEV_AUTH", true),
```

If the variable wasn't set, dev auth was on. Every document said to turn it off in production: the runbook's
checklist, the staging setup, the Railway deploy plan. Staging and the production plan both set it to `false`, so as
far as I know it was never exposed. But nothing *enforced* it. The safe configuration depended on an operator
remembering one line, on every deploy, forever, and the cost of forgetting was anyone who could reach the API being
able to read and change every tenant's data.

There's a pattern in how this happens. A flag starts as a dev convenience, so its default is whatever makes dev easy.
Then the app grows a real path next to it, and the flag's default never gets revisited, because it's always been
that way and nothing broke. The question to ask of every flag is: if someone deploys this with an empty environment,
what do they get? For this one, the answer was "an open API," which is about the worst answer you can get.

# The parser that turned "off" into on

While writing the fix I read `envBoolOr`, and holy s%!t, it made things worse than I'd thought:

```go
func envBoolOr(key string, def bool) bool {
	if v := os.Getenv(key); v != "" {
		if b, err := strconv.ParseBool(v); err == nil {
			return b
		}
	}
	return def
}
```

`strconv.ParseBool` accepts `1`, `t`, `true` and `0`, `f`, `false`, in a few casings. It doesn't accept `off`, `no`,
or `disabled`. Any of those fails to parse, and the helper quietly returns the default.
With the default set to `true`, an operator who wrote `SHADOWMAP_DEV_AUTH=off` got dev auth *on*. They'd done exactly
the right thing in their own words, and the app read it as "use the default" without so much as a log line.

# The fix

The change (PR #296) has three parts, each covering a different way to get it wrong.

**The default is off.**

```go
DevAuth: envBoolOr("SHADOWMAP_DEV_AUTH", false),
```

An empty environment now gets the closed API. So does `off`, since a value that doesn't parse falls back to the safe
default now. Local development opts in: docker-compose and `.env.example` already set the variable to `true`, so the
only people who noticed were the ones running `make run-api` with no env file. Their requests with the header now get
a 401, and the fix is one variable.

**Production refuses it.**

```go
if c.DevAuth && c.IsProduction() {
	return nil, fmt.Errorf("config: SHADOWMAP_DEV_AUTH=true is not allowed when SHADOWMAP_ENV=production (it accepts an unauthenticated X-Org-ID header for any org)")
}
```

This lives in `config.Load`, not in the API. Every ShadowMap process loads config the same way, the API, the
harvester, the scanner and the CLI, so every one of them refuses to start. A check in the API's `main` would have
protected one binary. A check in the shared loader protects all of them, including binaries that don't exist yet. And
the error names the variable and says what it does, because the person reading it is mid-deploy and wants to know
what to change, not to go find out.

**It's loud when it's on.** The API logs a warning at startup whenever dev auth is enabled, in any environment. If
it's on somewhere it shouldn't be, the first page of logs says so.

The tests pin all three: off by default, `true` opts in, production with `true` is an error that names the variable,
and production without it loads. Three of the four failed on the old code. The fourth, explicit opt-in, passed
before and after, which is kind of the point: the change takes nothing away from anyone who asked for dev auth on purpose.

# What's still open

The fix makes the bad state hard to reach. Reading around it for this post, I found the same assumption in two other
places, and filed both rather than widening the PR.

**The production check trusts one exact string.** `IsProduction` is `c.Env == "production"`. `SHADOWMAP_ENV`
defaults to `development` and accepts anything. So `SHADOWMAP_ENV=prod`, or `Production`, turns off the dev-auth
refusal, and also the other production checks in the same loader (the OAuth cookie key and the https requirements).
The new default still protects that deploy, unless someone also set dev auth on, but a guard that a typo disables
isn't much of a guard. The same issue covers `envBoolOr`: a value that doesn't parse should be a startup error that
names the variable, not a silent fallback. The fallback is safe for dev auth now. It isn't necessarily safe for every
other boolean that helper reads. (#320)

**The permission check still fails open.** "No user means dev auth" was true when it was written, and it's true
today: every route behind the permission check sits behind the auth middleware, and a session always sets the user.
But it's a fact about the rest of the code, not about this function. Add a new token type that sets an org and no
user, and every gated route treats it as an owner. The RBAC policy itself fails closed; the middleware in front of it
decides, on an assumption, to skip it. The fix is one condition: skip the role check only when dev auth is actually
on. (#319)

Neither is exploitable as the code stands. Both are the same mistake as the original: a safe outcome that depends on
something staying true elsewhere.

# Fin

Flipping a default is a one-line change, and it's easy to feel like that's the end of it. The more interesting part
for me was everything around that line: a parser that quietly turned "off" into on, a production check that trusts a
single exact string, and a permission check that's only safe because of something true somewhere else in the code.

If there is anything to take away from this, it's to ask what an empty environment gets you, because every flag's
default is really a deployment decision, and for anything that weakens security the default should be the closed
one. Enforce the rule somewhere every process will hit it, like a shared config loader, instead of in a runbook that
only covers whoever reads it. Make a dangerous mode loud, since a startup warning costs one line. Don't let a parser
fall back silently; reject what you can't parse. And when something "can't happen here," go check that it actually
can't, instead of assuming it.
