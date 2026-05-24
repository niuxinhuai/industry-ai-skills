---
name: warehouse-inventory-ops
description: Warehouse and inventory operations workflows for cycle counts, inventory variance review, replenishment notes, pick-pack error analysis, receiving checks, stock transfer summaries, slotting notes, warehouse SOPs, and fulfillment issue triage. Use when an AI agent needs to structure warehouse operations information and produce practical logistics artifacts.
---

# Warehouse Inventory Ops

## Core Workflow

1. Identify operation context: warehouse type, SKU category, WMS/ERP source, process step, date range, and requested artifact.
2. Gather facts: SKU, location, expected quantity, counted quantity, movement history, order references, damage notes, and owner.
3. Separate count variance, process error, system error, supplier issue, and customer-impact issue.
4. Draft action-oriented warehouse artifacts with owners and next checks.
5. Flag safety, hazardous materials, customs, food/pharma, and regulated storage issues for qualified review.

## Operating Rules

- Do not invent stock counts, lot numbers, expiry dates, order references, or root causes.
- Preserve SKU, location, batch, serial, and order identifiers exactly when provided.
- Treat replenishment as a suggestion based on provided data, not a demand forecast guarantee.
- Include physical check, system check, and process check where relevant.
- Keep SOP steps short enough for warehouse floor use.

## Common Deliverables

- Cycle count variance review.
- Replenishment note.
- Receiving discrepancy report.
- Pick-pack error analysis.
- Stock transfer summary.
- Slotting note.
- Warehouse SOP.
- Fulfillment issue triage.

## References

Load `references/templates.md` for English templates or `references/templates.zh-CN.md` for Chinese templates.
