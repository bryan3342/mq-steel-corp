---
type: project
tags: [admin, security]
status: shipped
shipped: 2026-07
updated: 2026-08-21
---

# Admin Portal Buildout

**Problem.** Leads landed in Firestore and in a Gmail inbox. Nobody could see the queue,
mark a lead contacted, or answer "how many are still open?"

**Outcome.** A signed-in console at `mq-steel-admin.web.app` where staff work every
request New → Contacted → Closed, with a dashboard over the same data.

## What shipped, in order

1. **Contact notifications + portal** — the first version: auth, an allowlist, a list of
   submissions.
2. **Hosting split** — `admin/scripts` (and any service-account key) kept off the public
   admin site.
3. **Qlik-style dashboard** — KPI cards and charts over live submissions.
4. **Dashboard UX** — the data table, dark mode, the collapsible sidebar, animations.
5. **Code-quality and security hardening** — a review-driven pass over the whole thing.
6. **Later polish** — English/Spanish toggle, delete with a warning modal and cascade,
   white-theme work, no-cache asset stamping.

## Constraints that shaped it

Spark plan, no backend, no Blaze. Everything had to be enforceable in `firestore.rules`
and runnable as static files. Accounts are IT-provisioned on the terminal because
self-serve signup would mean either a backend or a weaker allowlist.

## Decisions it produced

[[ADR-0002 Admin portal in the same repo]]

## Touches

[[Admin Portal]] · [[Security Model]] · [[Runbook - Provision Admin]] · [[Hosting and Deploys]]
