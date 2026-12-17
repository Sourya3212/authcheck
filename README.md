# authcheck

A DNS authentication checker with three answers instead of two.

**[Try it →](https://sourya3212.github.io/authcheck/)**

## Why

Most SPF and DMARC checkers have two outcomes: found or not found. But over DNS,
a lot of different things arrive looking identical to "not found":

| What actually happened | What most tools say |
|---|---|
| The record genuinely isn't published | not found |
| The lookup timed out | not found |
| The resolver's cache is stale or incomplete | not found |
| The zone returned SERVFAIL | not found |
| The zone refused this resolver specifically | not found |

Only the first one is a finding about the domain. The rest are findings about
the lookup, and reporting them as "no record" sends people off to fix something
that was never broken.

So this tool has a third answer: **couldn't establish**. It's rendered
differently from both pass and fail, and it says which of the above happened.

Every lookup runs against **two independent resolvers** (Google and Cloudflare,
over DNS-over-HTTPS). If they disagree, you're told, because a stale cache on one
resolver is indistinguishable from a missing record unless you ask somebody else.

## What it checks

- **SPF.** The record, the `all` qualifier, the RFC 7208 ten-lookup budget
  (counting nested `include:` chains), `redirect=` handling, `ptr` usage,
  multiple-record permerrors, and `+all` hiding at the end of an include chain.
- **DMARC.** Policy, `sp`, `pct`, `t=y` testing mode, missing `rua`,
  organisational-domain inheritance, and multiple-record failures.

### A worked example

`hubspot.com` publishes exactly this:

```
v=spf1 redirect=_hspf.hubspot.com
```

That's the whole record, with no `all` of its own. Some checkers flag it and tell you
to add `-all` because the record "has no default". Following that advice would
break it: RFC 7208 §6.1 says an `all` mechanism makes `redirect=` **ignored
entirely**, so you'd be switching off the redirect the record depends on.

This tool follows the redirect and reports the real default instead.

## What it deliberately doesn't do

**DKIM.** Selectors can't be enumerated from DNS. There's no list to read. A
tool that guesses a handful of common selectors and then reports "no DKIM" is
telling you something it doesn't know. The real answer comes from the `s=` tag in
a message the domain actually sent.

**Blocklists.** Spamhaus rate-limits public resolvers per egress IP, and an
over-quota egress answers `NXDOMAIN`, which is shaped exactly like "not listed".
Measured 2026-09-09 from a browser: `zen.spamhaus.org` returns NXDOMAIN even for
`2.0.0.127`, the test entry every live DNSBL is required to list. A browser can't
get a trustworthy answer, so this doesn't print one.

**Inbox placement.** No DNS record predicts inbox vs spam folder. This answers
"is the authentication correct", not "will this campaign land".

## Privacy

There's no backend. Queries go from your browser straight to the two resolvers.
Nothing is logged, stored, or sent anywhere else, and there's no analytics.

## Running it

It's one HTML file with no build step and no dependencies. Download `index.html`
and open it, or serve the folder with anything.

## Limits

A DNS answer is true for the moment it was taken. Records change, caches expire.
Re-check before acting on anything here.

---

Built by **[Sourya Bhattarai](https://www.linkedin.com/in/sourya-bhattarai/)**, who
does email deliverability and got tired of tools that guess.

LinkedIn: https://www.linkedin.com/in/sourya-bhattarai/  
Website: https://souryabhattarai.com.np/

Copyright (c) 2026 Sourya Bhattarai. All rights reserved. Published so it can be
used and checked, not licensed for reuse, redistribution or derivative works
without written permission.
