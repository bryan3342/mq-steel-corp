---
type: meta
tags: [meta]
updated: 2026-08-21
---

# Vault Conventions

## The one rule

**Never commit a secret.** No passwords, API keys, service-account JSON, Firebase admin
credentials, or customer PII (names, emails, phone numbers, message bodies). Everything in
`brain/` is in git and visible to anyone with repo access. Reference *where* a secret lives
("Cloudflare dashboard → Workers → Settings"), never the value.

The one deliberate exception is **public** client identifiers that already ship in the
site's JavaScript (the Firebase web config, the EmailJS public key). Even then, prefer
pointing at the file — `assets/js/email-config.js` — over copying the value.

## Where a note goes

| If it… | …put it in |
| --- | --- |
| runs in production | `03-Systems` |
| tells you what to *do*, in order | `04-Operations` (a runbook) |
| explains why we chose X over Y | `05-Decisions` (an ADR) |
| has a start and an end | `02-Projects` |
| is about the business, not the code | `01-Company` |
| you don't know yet | `00-Inbox` — and file it within the week |

## Note shape

- **Frontmatter on every note**: `type`, `tags`, `updated` (ISO date). Add `status` on
  projects, `owner` where a person is accountable.
- **Title = filename**, in Title Case, no dates in the name (frontmatter carries the date).
  ADRs are the exception: `ADR-000N Short imperative title`.
- **Link generously** with wiki links (`[[Home]]`). A note nobody links to is a note nobody reads —
  add it to [[Home]] or the relevant MOC.
- **Link to code by repo-relative path** in backticks: `admin/assets/js/copilot.js`.
  Don't paste code that will drift; paste the *contract* (inputs, outputs, invariants).

## Keeping it true

A stale brain is worse than no brain. When you change the system, change the note in the
same commit — the note is part of the diff, not a follow-up.

Bump `updated:` whenever you touch a note's substance. Typos don't count.

## Templates

`08-Meta/Templates/` is wired as the core **Templates** plugin folder, and
`00-Inbox/Daily` as the daily-note folder. Insert with the Templates command.

- [[Project]] — a time-boxed effort
- [[System]] — something that runs in production
- [[Runbook]] — steps someone follows under pressure
- [[Decision ADR]] — an ADR
- [[Meeting]] · [[Daily Note]]

`{{title}}` and `{{date}}` are filled in by the Templates plugin on insert, so the raw
files read oddly. That's expected.
