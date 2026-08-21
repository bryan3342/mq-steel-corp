---
type: moc
tags: [moc]
updated: 2026-08-21
---

# Projects MOC

Everything built so far, newest last. All five shipped; the repo history is the receipt.

| Project | Shipped | What it added |
| --- | --- | --- |
| [[Landing Page Redesign]] | Jul 2026 | The marketing site as it stands, plus the contact funnel |
| [[Admin Portal Buildout]] | Jul 2026 | Sign-in, the requests queue, the dashboard |
| [[Visitor Analytics]] | Jul 2026 | Cookieless traffic counting and conversion rate |
| [[Flux Assistant]] | Jul–Aug 2026 | The in-console assistant and its Worker |
| [[Document Generator]] | Aug 2026 | Invoices and faxes as `.docx` |

Design docs from the two largest efforts are preserved in the repo under
`docs/superpowers/plans/` and `docs/superpowers/specs/`. This vault summarizes and links
them rather than duplicating them.

## What's next

Nothing is committed. Candidates that fall out of the notes here — all unowned:

- **Categorize `service` text.** It's free prose today, so "requests by service line"
  is impossible ([[Services]]).
- **Back up `submissions`.** Deletes are permanent, cascading, and unexported
  ([[Runbook - Incident Response]]). #todo
- **Automate the admin deploy.** `admin/` shipping by hand is the top source of
  "why isn't it live" ([[Hosting and Deploys]]).
- **Spanish on the public site.** The console is bilingual; the front door isn't
  ([[Brand and Voice]]).
- **A second privilege level.** Every admin can delete every lead ([[Security Model]]).
