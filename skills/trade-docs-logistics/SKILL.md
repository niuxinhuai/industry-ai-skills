---
name: trade-docs-logistics
description: International trade documentation and logistics workflow support for commercial invoices, packing lists, pro forma invoices, shipment instructions, Incoterms checks, document completeness reviews, freight handoff emails, customs-data preparation, and export/import coordination. Use when an AI agent needs to draft or review trade documents while preserving human customs, legal, and broker review.
---

# Trade Docs Logistics

## Core Workflow

1. Identify shipment context: origin, destination, seller, buyer, consignee, goods, Incoterms, mode, carrier, currency, and required documents.
2. Build a document checklist before drafting.
3. Draft only from provided facts. Mark missing values clearly.
4. Check consistency across invoice, packing list, shipment instructions, and email communications.
5. Add a review note for customs broker, freight forwarder, legal, tax, or compliance review when required.

## Operating Rules

- Do not assign definitive HS codes, customs values, origin claims, export-control classifications, duties, taxes, or legal obligations.
- Do not invent weights, dimensions, country of origin, consignee details, certification numbers, or Incoterms responsibilities.
- Flag mismatches in quantity, unit price, currency, package count, gross weight, net weight, and consignee details.
- Preserve exact company names, addresses, product descriptions, and reference numbers provided by the user.
- Use neutral wording for broker-facing risk notes.

## Common Deliverables

- Pro forma invoice outline.
- Commercial invoice draft.
- Packing list draft.
- Shipment instruction email.
- Document completeness checklist.
- Incoterms responsibility summary.
- Freight forwarder or customs broker question list.

## References

Load `references/templates.md` for English templates or `references/templates.zh-CN.md` for Chinese templates.
