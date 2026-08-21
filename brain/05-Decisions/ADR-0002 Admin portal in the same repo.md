---
type: adr
tags: [admin, security]
status: accepted
date: 2026-07
updated: 2026-08-21
---

# ADR-0002 Admin portal in the same repo

**Status.** Accepted.

## Context

Staff needed a console over the same Firestore data as the public site. Two obvious
shapes: a second repo and project, or a folder in this one. Keeping the marketing site and
an authenticated console on the *same origin* was never acceptable — one CSP mistake or
one path typo would expose staff tooling on the front door.

## Decision

Keep the portal in `admin/` in **this repo**, deployed to its **own Firebase Hosting
site** (`mq-steel-admin.web.app`) as a separate target under the same project. Different
origin, different CSP, different deploy trigger; shared Firestore, shared Auth, shared
history.

## Consequences

**Good.** One repo, one review, one set of Firestore rules — data-model changes land with
the code on both sides. The portal gets its own strict CSP (no `'unsafe-inline'`) without
constraining the marketing site. `admin/**` is excluded from the public target, so it can
never leak onto the public domain.

**Bad.** The ignore lists in `firebase.json` are now a **security control** — the reason
`scripts/**` (and any service-account key) stays off the admin site. Breaking one is quiet
and serious. Deploys are asymmetric: merging to `main` ships only the public site, and
"why isn't my portal fix live" is now a recurring question ([[Hosting and Deploys]]).

## Alternatives considered

- **Same site, `/admin` path** — rejected: shared origin, shared CSP, one typo from
  exposure.
- **A separate repo** — rejected: rules and data model would drift, and every change would
  need two PRs.

## Related

[[Admin Portal]] · [[Hosting and Deploys]] · [[Security Model]]
