---
type: runbook
tags: [security, admin]
updated: 2026-08-21
---

# Runbook - Incident Response

**When.** Something customer-facing is broken. Work top-down: the funnel first, the tools
second.

## Triage order

1. **Can a visitor submit the form?** Everything else can wait.
2. **Are leads reaching a human?** The Firestore write and the emails are independent.
3. **Can staff sign in and work the queue?**
4. **Flux / documents.** Nice to have; nobody loses a job over them.

## "We stopped getting emails"

The form can be **succeeding** while notification is dead — the "Complete!" message
follows the Firestore write, not the send.

1. Open the portal. Are new rows arriving? If yes, the funnel is fine and this is an
   email-only outage — tell the office to work from the portal *now*.
2. Check EmailJS: quota, service auth, and the **allowed-domains** lock on the account.
3. Check both Gmail accounts still exist and are accessible
   ([[Roles and Contacts]]).

## "The form doesn't submit"

Open the browser console on the live site.

| Console says | Cause |
| --- | --- |
| App Check / reCAPTCHA error | the domain isn't registered against the site key |
| `permission-denied` | a `firestore.rules` change is live and the payload no longer matches the whitelist |
| CSP violation | `firebase.json` headers block a needed origin |

Rules and CSP changes are the usual culprits — check what deployed most recently.

## "The portal won't let me in"

- **"Verify your email"** → the account exists but isn't verified. Re-run
  [[Runbook - Provision Admin]]; it provisions pre-verified.
- **Denied view** → no `admins` doc for that exact email. Check spelling and case.
- **Nothing loads at all** → App Check domain registration for `mq-steel-admin.web.app`.

## "Flux doesn't answer"

Console first — the failure is almost always one of three:

| Symptom | Cause | Fix |
| --- | --- | --- |
| CSP / CORS error | Worker origin missing from `connect-src`, or from `ALLOWED_ORIGINS` | fix both, redeploy |
| `401` | ID or App Check token missing/expired — sign out and back in | — |
| `403` | email unverified or not in `admins` | [[Runbook - Provision Admin]] |
| `429` | 30 requests / 5 min hit | wait it out |

An unauthenticated `curl` to `/chat` returning **401 is correct** — that's the health
check, not a bug.

## "Stale console after a deploy"

Admin assets are no-cache with a version stamp. A stale console means the deploy didn't
run — `admin/` does **not** ship on merge ([[Runbook - Deploy]]).

## Suspected compromise of an admin account

1. Firebase Console → Authentication → **delete the user** (kills the session).
2. Firestore → delete their **`admins`** doc.
3. Re-provision with a fresh password if the person is still staff.
4. Review the `documents` collection — it's append-only, so it's a trustworthy record of
   anything generated.

## Data loss

Firestore deletes on `submissions` are **permanent and cascade**; the confirm modal is the
only guard, and there is no undo, no soft-delete, and no scheduled export configured today.
If lead history matters to the business, that's a real gap. #todo

## Related

[[Security Model]] · [[Runbook - Deploy]] · [[Architecture Overview]]
