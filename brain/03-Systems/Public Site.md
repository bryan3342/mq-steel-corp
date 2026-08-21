---
type: system
tags: [web, seo]
updated: 2026-08-21
---

# Public Site

The marketing site — `mq-steel-corp.web.app`, served from the **repo root** by the
`public` Firebase Hosting target.

**What it is.** One long single-page site (`index.html`) plus `privacy.html`. Hand-written
HTML, CSS, and ES modules; no framework, no build step. What's in the repo is what ships.

## Sections, in page order

Hero → About ("Building America's infrastructure…") with the 15+ / 200+ / 100% stat band
→ portfolio grid with **All / Structural / Architectural** filters and a lightbox →
Meet the Owner → contact form → footer.

## Key files

- `index.html` — the whole page.
- `privacy.html` + `assets/css/privacy.css` — the privacy policy; §2, §6, §7 cover the
  visitor counting described in [[Analytics and Privacy]].
- `assets/js/main.js` — nav, portfolio filtering, lightbox, and the contact-form submit.
- `assets/js/portfolio.js` — the project image manifest.
- `assets/js/firebase-config.js` — Firebase init + App Check (reCAPTCHA v3).
- `assets/js/email-config.js` — the two EmailJS service/template pairs.
- `assets/js/analytics.js` — the cookieless day counter.
- `assets/css/reset.css`, `assets/css/styles.css` — all styling.
- `assets/images/` — hero set, `projects/structural-*.jpg`, `projects/architectural-*.jpg`,
  `logo.png`, `owner.jpg`.

## What happens on submit

1. The form posts a `submissions` doc to Firestore with `status: 'new'` and a **server**
   `submittedAt`. The rules whitelist exactly `name`, `email`, `company`, `service`,
   `submittedAt`, `status` and reject anything else — see [[Firestore Data Model]].
2. Two EmailJS sends fire: an internal notification to the inquiries inbox (reply-to set
   to the lead) and an auto-reply to the submitter as "MQ Steel Corp".
3. The form swaps to "Complete! We will get back to you shortly."

**These three are independent.** The success message follows the Firestore write; an
EmailJS outage means leads land in the portal with nobody notified. That failure is silent
by design of the flow, not by choice — it's the first thing to check when the office says
"we stopped getting emails." See [[Runbook - Incident Response]].

## Protections

- **App Check with reCAPTCHA v3** on the Firebase app, so the write path isn't open to
  any script with the project's public config.
- **Rules-level validation** — lengths, an email regex, `status == 'new'` forced,
  `submittedAt == request.time` so a client can't backdate.
- **EmailJS domain lock** — the account is restricted to the site's own origin, which is
  what makes shipping the public key in `email-config.js` safe.
- A **CSP** for the `public` target lives in the repo-root `firebase.json`.

## Failure modes

| If | Then | Fix |
| --- | --- | --- |
| reCAPTCHA/App Check misconfigured for the domain | every submit fails | re-register the domain in App Check |
| EmailJS quota or auth expires | leads arrive silently | check the portal for new rows; see [[Roles and Contacts]] |
| A hero/project image is missing | broken tile, no error | images are listed in `assets/js/portfolio.js` |

## Related

[[Analytics and Privacy]] · [[Admin Portal]] · [[Hosting and Deploys]] · [[Brand and Voice]]
