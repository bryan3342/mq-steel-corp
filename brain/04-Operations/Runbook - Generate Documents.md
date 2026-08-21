---
type: runbook
tags: [admin]
updated: 2026-08-21
---

# Runbook - Generate Documents

**When.** Sending an invoice or a fax cover sheet.

**Who.** Any signed-in admin. **Documents** in the portal sidebar.

## Steps

1. Pick **Invoice** or **Fax**.
2. Fill the form. Leave **Invoice #** blank to auto-assign the next sequential number
   (`MQ-0001`, `MQ-0002`, …) from the Firestore counter, or type your own.
3. Optionally hit **Draft with Flux** to expand a short note into a professional
   description. It writes **only the description text** — never prices or totals.
4. Read the live preview. **You are the check** — the model never touches numbers, but it
   does write prose that goes out under the company's name.
5. **Generate .docx** and download.
6. Need a PDF? Open the `.docx` in Word or Google Docs and *Save as PDF* — best fidelity.

## Tax

The tax rate is an editable field, default **0%**. Set your standard rate there; it is
applied as `subtotal × rate`, rounded to the nearest cent. All money math runs in integer
cents in `admin/assets/js/invoice-calc.js`, unit-tested in `test/invoice-calc.test.mjs`.

## What gets logged

Every generated document writes metadata to the append-only `documents` collection:
type, invoice number, label, total in cents, who generated it, when. **No customer body,
no PII.** Those rows can never be edited or deleted — treat the log as the record.

## Replacing the templates

The starter layouts are `admin/assets/templates/invoice.docx` and `fax.docx`. Swap in real
letterhead and keep the `{placeholder}` tags.

**Authoring rules that actually matter:**

- One bare tag per value. **No math or filters inside a tag** — never `{price*1.08}`.
  Every value arrives pre-formatted.
- Type each whole `{tag}` in one go, or paste as plain text. If Word splits a tag across
  formatting runs (bold applied mid-tag), generation fails with "unclosed tag".

**Invoice tags** — `{invoiceNumber}` `{invoiceDate}` `{billToName}` `{billToAddress}`
`{taskName}` `{description}` `{subtotal}` `{taxRate}` `{tax}` `{total}` `{notes}`.
Line items repeat a **table row**: `{#lineItems}` at the start of the first cell,
`{/lineItems}` at the end of the last, with `{item}` and `{amount}` inside.

**Fax tags** — `{to}` `{from}` `{faxNumber}` `{faxDate}` `{re}` `{pages}` `{message}`.

## If it fails

| Symptom | Cause |
| --- | --- |
| "unclosed tag" | a `{tag}` split across formatting runs in Word |
| A value renders empty | the tag name doesn't match the list above |
| Invoice number skips | the counter advanced on a run you abandoned — gaps are cosmetic |

## Related

[[Document Generator]] · [[Firestore Data Model]]
