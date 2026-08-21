---
type: reference
tags: [steel]
updated: 2026-08-21
---

# Customers and Partners

## Who buys

**General contractors, architects, and engineers** — the site says so directly and the
contact form's fields agree: it asks for an **Affiliated Company**, which only makes sense
for B2B. There is no residential funnel.

The practical consequence: a lead is a *company*, not a person. The portal ranks
**top companies** on the overview dashboard for exactly that reason, and `company` is the
field that survives redaction when submissions are shown to [[Flux Assistant|Flux]] —
see [[ADR-0005 Redact PII before the model]].

## Named partner

**IronWorks.** Described on the landing page as a partnership pairing MQ Steel's hands-on
construction expertise with advanced fabrication technology, to deliver on time and on
budget at any scale.

Not documented anywhere: whether this is a joint venture, a subcontract relationship, a
shared shop, or a marketing alliance. Whoever knows should write it down here. #needs-owner

## Customer data

Real customer records are **not** in this vault and must never be. They live in Firestore
(`submissions`), readable only by verified admins, and in the two email inboxes. See
[[Security Model]] and [[Analytics and Privacy]].

## Related

[[MQ Steel Corp]] · [[Services]] · [[Admin Portal]]
