# Industry AI Skills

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

## Repository Layout

```text
skills/
  <skill-name>/
    SKILL.md
    references/
      templates.md
```

## How To Use

Copy a skill folder into the skills directory supported by your AI assistant environment, or reference the folder directly when asking an agent to use it.

Example:

```text
Use the manufacturing-quality-engineering skill to draft an 8D report from this customer complaint and inspection log.
```

## Design Principles

- Keep skills practical and artifact-oriented.
- Include domain boundaries and review requirements.
- Prefer structured outputs over vague advice.
- Make templates reusable across companies and countries.
- Avoid pretending the assistant is a licensed professional, auditor, broker, broker-dealer, teacher of record, or customs/legal authority.

## Contributing

New skills are welcome when they describe a repeatable industry workflow and include at least one reusable template or checklist. Keep individual skills concise and move longer artifacts into `references/`.

## License

MIT. See [LICENSE](LICENSE).
