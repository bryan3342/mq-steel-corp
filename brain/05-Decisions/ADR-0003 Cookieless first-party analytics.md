---
type: adr
tags: [privacy, data]
status: accepted
date: 2026-07
updated: 2026-08-21
---

# ADR-0003 Cookieless first-party analytics

**Status.** Accepted.

## Context

The dashboard counted requests but not traffic, so a flat week was unreadable. The obvious
fix — Google Analytics — brings a cookie banner, a third-party data flow to disclose, and
a privacy policy rewrite, all to answer one question: *how many people saw the page, and
what fraction wrote to us?*

## Decision

Count visits **first-party and cookieless**: increment
`analytics_daily/{YYYY-MM-DD} = { views, sessions }` in the same Firestore project, with a
`sessionStorage` flag for one session per tab. Firestore rules constrain public writes to a
**+1 on exactly those two integers**. Derive conversion rate as requests ÷ sessions.
Exclude bots, headless browsers, DNT, and GPC; offer a `localStorage` opt-out.

## Consequences

**Good.** No cookies, no banner, no vendor, no personal data — the disclosure is three
short sections in `privacy.html`. Data lives beside the requests it's compared against, so
conversion rate is one client-side computation. The write surface stays two integers wide.

**Bad.** Day granularity only: no referrers, no per-page numbers, no funnel, no
retroactive analysis of anything not counted. Sessions are tab-scoped, so one visitor with
two tabs deflates the conversion rate. If the business ever wants attribution, this
doesn't extend — it gets replaced.

## Alternatives considered

- **Google Analytics** — capability we don't need at a compliance cost we'd rather not pay.
- **Plausible/Fathom** — privacy-friendly, but a monthly bill and still a third party.
- **No analytics** — where we were; the dashboard was unreadable.

## Related

[[Analytics and Privacy]] · [[Visitor Analytics]]
