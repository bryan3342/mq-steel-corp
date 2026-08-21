---
type: reference
tags: [admin]
updated: 2026-08-21
---

# Roles and Contacts

Roles, not names — the repo names no individuals, and this note should stay that way for
anything a public repo shouldn't carry. Names and phone numbers belong in the company's
private contact list, not here.

## Roles

| Role | Owns | Where the work happens |
| --- | --- | --- |
| **Owner / CEO** | The business, the claims on the site, pricing | — |
| **IT / developer** | Deploys, admin accounts, Firebase and Cloudflare consoles | [[Runbook - Deploy]], [[Runbook - Provision Admin]] |
| **Office staff (admins)** | Working requests New → Contacted → Closed, invoices and faxes | [[Admin Portal]] |

Anyone in the office who can sign in to the portal is an **admin** in the technical sense:
the system has exactly one privilege level above "public". There is no read-only or
manager tier. If that ever matters, it's a rules change in `firestore.rules`, not a UI one.

## Mailboxes

Two Gmail accounts do real work in the system (configured in
`assets/js/email-config.js`):

- **the inquiries inbox** — receives every internal new-request notification;
- **the sending account** — the "MQ Steel Corp" identity that auto-replies to the
  submitter, with reply-to pointed at the lead.

Losing access to either silently breaks lead notification while the form keeps saying
"Complete!" — the write to Firestore and the email are independent. See
[[Runbook - Incident Response]].

## Who to ask

Everything technical currently routes to whoever holds the Firebase and Cloudflare
credentials. That is a single point of failure worth naming out loud. #needs-owner

## Related

[[Security Model]] · [[Admin Portal]]
