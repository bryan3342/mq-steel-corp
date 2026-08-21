---
type: reference
tags: [privacy, data, web]
updated: 2026-08-21
---

# Analytics and Privacy

MQ Steel counts visitors **without cookies, without a third party, and without personal
data**. `assets/js/analytics.js` loads on every public page and increments a per-day
counter document:

```
analytics_daily/{YYYY-MM-DD} = { views, sessions }
```

A `sessionStorage` flag de-dupes one "session" per browser tab. The portal reads roughly
the last 365 days once per sign-in and derives the **conversion rate** as
requests ÷ sessions. See [[Visitor Analytics]].

## Why this is safe

Two integers. No identifier, no IP stored, no cookie, no cross-site anything, and nothing
that could be joined back to a person. Firestore rules make the docs **admin-read-only**
and constrain each public write to a **+1 increment of exactly those two fields** — no
other field can ever be stored, and the doc id must be a valid day.

Excluded automatically: bots, headless browsers, and anyone sending **Do Not Track** or
Global Privacy Control.

## Opting a browser out

On the public site, in the console:

```js
localStorage.setItem('mq_analytics_optout', '1')
```

Do this on staff machines so office traffic doesn't dilute the conversion rate.

## Disclosure

`privacy.html` §2, §6, §7 describe the counting. If the mechanism ever changes — a real
analytics vendor, per-page counts, anything with an identifier — **the policy changes in
the same commit.** That is the whole basis of the claim.

## Where PII actually lives

Not here. Names, emails, and message bodies live only in `submissions` (admin-read-only)
and in the two Gmail inboxes. They are stripped before anything reaches the model
([[ADR-0005 Redact PII before the model]]) and never written to `documents`,
`companyMemory`, or this vault.

## Related

[[Public Site]] · [[Firestore Data Model]] · [[Security Model]]
