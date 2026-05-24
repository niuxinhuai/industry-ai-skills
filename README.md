# Industry AI Skills

[中文说明](README.zh-CN.md)

Open source industry-specific skills for AI coding agents and assistant workflows.

This repository focuses on practical, reusable industry playbooks rather than generic prompting. Each skill contains concise operating instructions, safety boundaries, and templates that help an AI assistant produce useful domain artifacts while keeping human review in the loop.

## Skills

| Skill | Use for |
| --- | --- |
| `manufacturing-quality-engineering` | 8D reports, FMEA, control plans, PPAP packets, nonconformance triage, customer complaint closure |
| `cross-border-ecommerce-ops` | Marketplace listings, competitor reviews, content localization, return analysis, promotion planning |
| `trade-docs-logistics` | Commercial invoices, packing lists, Incoterms checks, shipment email drafts, document completeness reviews |
| `education-curriculum-design` | Lesson plans, rubrics, assessments, differentiated practice, curriculum maps |
| `saas-compliance-readiness` | SOC 2, ISO 27001, GDPR readiness, vendor questionnaires, evidence plans |
| `b2b-sales-enablement` | Discovery briefs, battlecards, RFP response outlines, demo scripts, follow-up emails |
| `real-estate-property-ops` | Leasing summaries, maintenance triage, tenant notices, rent roll review, property operations |
| `restaurant-retail-ops` | Menu engineering, store checklists, inventory review, scheduling, customer response drafts |
| `construction-project-controls` | RFIs, change orders, submittals, daily reports, punch lists, schedule risk, contractor coordination |
| `procurement-vendor-management` | RFQs, bid comparisons, vendor scorecards, delivery tracking, supplier risk, sourcing decisions |
| `hr-people-ops` | Job descriptions, interview scorecards, onboarding, performance feedback, employee handbook drafts |
| `customer-support-quality` | Ticket triage, QA scoring, macros, escalation notes, SLA reviews, VOC summaries |
| `finance-ops-controller` | AP/AR checklists, month-end close, budget variance, management commentary, expense classification |
| `healthcare-admin-ops` | Clinic administration, appointment communications, insurance document checklists, patient-facing admin drafts |
| `legal-ops-contract-review` | Contract summaries, clause matrices, approval packets, issue lists, legal operations workflows |
| `warehouse-inventory-ops` | Cycle counts, inventory variance, replenishment notes, pick/pack error reviews, warehouse SOPs |
| `agriculture-farm-ops` | Crop plans, field logs, input records, harvest planning, farm operations checklists |
| `hospitality-hotel-ops` | Guest messages, housekeeping checks, room status, complaint handling, OTA replies, hotel shift reports |

## Repository Layout

```text
skills/
  <skill-name>/
    SKILL.md
    agents/openai.yaml
    references/
      templates.md
      templates.zh-CN.md
```

## How To Use

Copy a skill folder into the skills directory supported by your AI assistant environment, or reference the folder directly when asking an agent to use it.

Example:

```text
Use the manufacturing-quality-engineering skill to draft an 8D report from this customer complaint and inspection log.
```

For Chinese templates, ask the agent to load `references/templates.zh-CN.md` from the selected skill.

## Design Principles

- Keep skills practical and artifact-oriented.
- Include domain boundaries and review requirements.
- Prefer structured outputs over vague advice.
- Make templates reusable across companies and countries.
- Avoid pretending the assistant is a licensed professional, auditor, broker, broker-dealer, teacher of record, medical professional, customs authority, or legal authority.

## Contributing

New skills are welcome when they describe a repeatable industry workflow and include at least one reusable template or checklist in English and Chinese. Keep individual skills concise and move longer artifacts into `references/`.

## License

MIT. See [LICENSE](LICENSE).
