---
type: reference
tags: [steel]
updated: 2026-08-21
---

# Services

What MQ Steel sells, in the words the site uses. The site's own tagline stacks them as
**Structural Steel · Welding · Architecture**.

## Structural steel fabrication

Beams, columns, and the load-bearing skeleton — cut, drilled, and assembled to drawings
before it reaches the site. This is the volume business.

## Steel erection

Setting and connecting the fabricated steel in the field. Sequencing, cranes, and rigging
make this the schedule-critical and safety-critical half of a job.

## Welding

Sold as its own capability, not just an input to the two above.

## Architectural steel

Steel that is meant to be seen: stairs, railings, canopies, feature elements. The portfolio
splits **Structural** and **Architectural** as its two filters, which is the clearest
signal that these are two different sales conversations.

## Project types named publicly

Commercial buildings · industrial warehouses · complex architectural structures — from a
small storefront to a multi-story commercial building.

## How this shows up in the product

The contact form's **Description of Requested Service** is a free-text field, not a
picklist of the services above. That means:

- the [[Firestore Data Model|`submissions`]] `service` field is unnormalized prose;
- the portal's "Service" table column shows whatever the customer typed;
- any future "requests by service line" reporting needs a categorization step that
  doesn't exist yet.

Worth knowing before someone promises that chart.

## Related

[[MQ Steel Corp]] · [[Public Site]] · [[Customers and Partners]]
