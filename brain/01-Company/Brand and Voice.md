---
type: reference
tags: [web, steel]
updated: 2026-08-21
---

# Brand and Voice

## Voice

Plain, confident, trade-first. The site talks about *beams and bolts*, not "solutions." It
leads with craft and safety, and it never oversells — the strongest claim on the page is
"second to none" about safety, and that's the ceiling.

Rules of thumb when writing anything customer-facing (including [[Flux Assistant|Flux]]
reply drafts):

- **Concrete over abstract.** "We set the steel Thursday" beats "we execute delivery."
- **Contractor-to-contractor.** The reader has read a shop drawing. Don't explain steel.
- **No hype, no exclamation marks.** Precision *is* the pitch.
- **Never invent specifics** — dates, prices, capacities. This is also a hard rule in the
  assistant's system prompt (`worker/src/prompt.js`).

## Identity

- **Logo / mascot** — `assets/images/logo.png`, also used for the favicon.
- **Photography** — real project work: five hero images and the structural /
  architectural portfolio sets under `assets/images/projects/`. The site's credibility is
  carried by these photos; keep them real, keep them sharp, keep them EXIF-clean.
- **Type and color tokens** — `assets/css/styles.css` (public) and
  `admin/assets/css/styles.css` (portal, with light/dark theme tokens).

## Bilingual

The admin console ships an **English / Spanish** toggle (`admin/assets/js/i18n.js`,
`i18n-es.js`), covering the console chrome and Flux. This reflects a bilingual crew — a
fair signal that customer-facing Spanish is worth having too. The **public site is
English-only** today.

## Related

[[Public Site]] · [[Admin Portal]] · [[Flux Assistant]]
