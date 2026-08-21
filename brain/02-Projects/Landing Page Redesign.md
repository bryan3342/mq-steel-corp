---
type: project
tags: [web, seo]
status: shipped
shipped: 2026-07
updated: 2026-08-21
---

# Landing Page Redesign

**Problem.** No credible web presence for a business that sells to general contractors,
architects, and engineers — buyers who check whether you look like you can hold a schedule.

**Outcome.** A single-page marketing site that leads with real project photography and
converts to a contact-form lead.

## What shipped

- Hero, About with the 15+ / 200+ / 100% stat band, portfolio with **All / Structural /
  Architectural** filters and a lightbox, Meet the Owner, contact form.
- A full photo gallery (`assets/images/projects/`), the mascot logo, cleaner headings.
- Welding presented as a carousel.
- `privacy.html` and a linked consent line on the form.
- The contact funnel: Firestore write plus two EmailJS sends — internal notification with
  reply-to set to the lead, and an auto-reply as "MQ Steel Corp".

## Design docs

- `docs/superpowers/plans/2026-07-15-landing-page-redesign.md`
- `docs/superpowers/specs/2026-07-15-landing-page-redesign-design.md`

## Decisions it produced

[[ADR-0001 Static site on Firebase Hosting]]

## Touches

[[Public Site]] · [[Brand and Voice]] · [[Firestore Data Model]]
