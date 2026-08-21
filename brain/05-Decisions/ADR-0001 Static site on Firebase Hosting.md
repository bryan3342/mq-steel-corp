---
type: adr
tags: [web, cost]
status: accepted
date: 2026-07
updated: 2026-08-21
---

# ADR-0001 Static site on Firebase Hosting

**Status.** Accepted.

## Context

A steel fabricator needed a marketing site and a way to capture leads. No in-house
engineering team, no appetite for a monthly server bill, and no one to patch a runtime at
2am. Firebase's **Spark (free) plan** was the budget — which rules out Cloud Functions and
anything else needing Blaze.

## Decision

Ship hand-written HTML, CSS, and ES modules as **static files on Firebase Hosting**, with
Firestore as the only backend. No framework, no build step, no server. Lead capture is a
direct client write to Firestore, validated by security rules, with EmailJS handling
notification from the browser.

## Consequences

**Good.** Nothing to patch, nothing to scale, near-zero cost. What's in the repo is
exactly what ships — no build to reproduce or debug. Rollback is a Hosting console click.

**Bad.** Every rule lives in `firestore.rules`; get one wrong and it's a real hole, because
there is no server-side layer behind it. Anything needing a secret must move to a Worker
(which is exactly what happened — [[ADR-0004 Cloudflare Workers AI for Flux]]). No
server-side rendering, so SEO depends on the HTML being complete as authored. Third-party
scripts must be pinned with SRI by hand ([[Runbook - Dependency Bump]]).

## Alternatives considered

- **A CMS (WordPress/Squarespace)** — monthly cost, a plugin surface to keep patched, and
  no clean path to the custom admin portal that came next.
- **A framework + build step (Next/Astro)** — real benefits, but adds a toolchain nobody
  on the team maintains, for a five-section page.
- **Cloud Functions for form handling** — requires Blaze. Rules-validated client writes
  reach the same place for free.

## Related

[[Public Site]] · [[Architecture Overview]] · [[Hosting and Deploys]]
