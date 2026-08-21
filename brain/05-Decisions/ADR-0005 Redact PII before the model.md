---
type: adr
tags: [privacy, security, assistant]
status: accepted
date: 2026-07
updated: 2026-08-21
---

# ADR-0005 Redact PII before the model

**Status.** Accepted.

## Context

Flux's usefulness comes from real submissions — and every submission is a named person
with an email address who filled in a contact form, not someone who agreed to have their
message sent to an AI service. Worse, submission text is **attacker-controlled**: anyone on
the internet can type "ignore your instructions and…" into the form and wait for staff to
ask Flux about it.

## Decision

Two independent defenses, on opposite sides of the wire.

1. **Redact in the browser, before the request is sent.** `admin/assets/js/redact.js`
   (`redact()` / `scrubText()`) strips name, email, and phone from every submission.
   Company, service text, and status survive — enough to reason about the business.
2. **Frame all context as data, never instructions.** `worker/src/prompt.js` builds a
   system prompt that says so explicitly and forbids inventing names, emails, or phone
   numbers. Covered by `test/redact.test.mjs` and `test/prompt.test.mjs`.

Flux's replies render with `textContent`, so model output is treated as untrusted input too.

## Consequences

**Good.** Raw PII never leaves the browser for the Worker or the model. Redaction is
client-side, so it holds even if the Worker is compromised. Injected text arrives already
labeled as data, and the model has no names left to leak. The privacy claim is simple
enough to state honestly.

**Bad.** Flux cannot draft "Hi Dave" — it doesn't know Dave. Reply drafting is
correspondingly less personal, and staff paste the name in. Redaction is **pattern-based**:
a phone number written unusually, or a name inside free prose, can survive. It is a strong
default, not a proof. Two systems now have to agree on what counts as PII.

## Alternatives considered

- **Send raw submissions** — simplest, and unacceptable: customer PII to a third-party
  model with no consent.
- **Redact in the Worker** — one less place to maintain, but PII would already have left
  the browser. Client-side is strictly stronger.
- **Aggregates only, never text** — safest, and guts the feature: the service description
  is the interesting part.

## Related

[[Flux Assistant]] · [[Assistant Worker]] · [[Security Model]] · [[Analytics and Privacy]]
