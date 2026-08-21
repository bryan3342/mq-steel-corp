---
type: project
tags: [data, privacy, web]
status: shipped
shipped: 2026-07
updated: 2026-08-21
---

# Visitor Analytics

**Problem.** The dashboard could count requests but not *traffic*, so nobody could tell
whether a flat week meant fewer visitors or a worse page. A "submission cadence" metric
that shipped earlier answered neither question.

**Outcome.** Anonymous, cookieless visit counting and a real **conversion rate**
(requests ÷ sessions) on the same Daily / Weekly / Monthly toggle as everything else.
The cadence metric was removed in the same change.

## How it works

`assets/js/analytics.js` increments `analytics_daily/{YYYY-MM-DD} = { views, sessions }`;
a `sessionStorage` flag makes one session per tab. Rules lock public writes to a **+1 on
those two integers** and nothing else. The portal reads ~365 days once per sign-in.

Bots, headless browsers, and DNT / GPC are excluded; staff machines can opt out with a
`localStorage` flag. Disclosed in `privacy.html` §2, §6, §7.

## Why not a real analytics product

No cookie banner, no vendor, no data leaving the project, and nothing to disclose beyond
two counters — for a site whose only conversion is one form, that's the whole requirement.
See [[ADR-0003 Cookieless first-party analytics]].

## Known limits

Per-day granularity only. No referrer, no page-level breakdown, no funnel. Conversion rate
is requests ÷ *sessions*, so it's an approximation the moment someone opens two tabs.

## Touches

[[Analytics and Privacy]] · [[Public Site]] · [[Admin Portal]]
