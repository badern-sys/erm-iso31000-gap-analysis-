# erm-iso31000-gap-analysis

> A Claude skill that automates gap mapping of an organization's ERM practices against ISO 31000:2018.

![Skill Type](https://img.shields.io/badge/skill-ERM%20%2F%20Risk%20Management-blue)
![Framework](https://img.shields.io/badge/framework-ISO%2031000%3A2018-orange)
![Compatible](https://img.shields.io/badge/compatible-Claude%20Code%20%7C%20Claude.ai-green)

---

## What It Does

Performs a structured, evidence-based gap analysis of an organization's ERM programme against all three layers of **ISO 31000:2018 — Risk Management Guidelines**:

| Layer | Clauses | Elements |
|-------|---------|----------|
| **Principles** | Clause 4 | 8 principles |
| **Framework** | Clause 5 | 7 elements |
| **Process** | Clause 6 | 6 components |

For each element, the skill assigns:
- A **maturity score** (1–5)
- A **RAG status** (🔴 Critical / 🟡 Partial / 🟢 Conforming)
- **Evidence citations** (from uploaded documents or interview responses)
- A **gap description** and **recommended action**

Output is a board-ready gap report with a prioritized remediation roadmap, plus optional export to Word, PDF, Excel, or slides.

---

## Trigger Phrases

Use any of the following to activate the skill:

- `"run an ISO 31000 gap analysis"`
- `"gap map against ISO 31000"`
- `"assess our ERM against the standard"`
- `"where are we vs ISO 31000?"`
- `"ERM maturity assessment"`
- `"framework gap report"`
- `"how mature is our ERM?"`
- `"audit our ERM framework"`

---

## Quick Start

**Option A — Document-based assessment:**
> Upload your ERM Policy, Risk Register, Risk Appetite Statement, and/or board risk reports, then say:
> *"Run an ISO 31000 gap analysis using these documents."*

**Option B — Interview-based assessment:**
> No documents needed. Say:
> *"Run an ISO 31000 gap analysis — I'll answer your questions."*
> The skill will ask 21 structured diagnostic questions across the three clauses.

---

## Sample Output

See [`examples/sample-gap-report.md`](examples/sample-gap-report.md) for a complete example report output.

---

## Maturity Scale

| Score | Level | Meaning |
|-------|-------|---------|
| 1 | Initial | Ad hoc, undocumented, reactive |
| 2 | Developing | Some practices exist but inconsistent |
| 3 | Defined | Documented and standardized org-wide |
| 4 | Managed | Measured, monitored, KPIs in place |
| 5 | Optimizing | Continually improved, benchmarked, embedded in culture |

---

## Output Formats

After the inline report, the skill offers:
- **Word document** — formatted for client delivery
- **PDF** — for board submission
- **Excel gap tracker** — with owner and due date columns
- **Presentation** — executive slides
- **Deep dive** — clause-level re-analysis

---

## Sector Notes

Built-in guidance for **maritime and energy** organizations aligns the ISO 31000 gap report with:
- IMO ISM Code
- ISGOTT risk assessment requirements
- ISO 45001 (OH&S) integration
- IACS unified requirements
- TMSA (Tanker Management Self Assessment)

---

## File Structure

```
erm-iso31000-gap-analysis/
├── SKILL.md                          # Main skill file
├── README.md                         # This file
├── examples/
│   ├── sample-gap-report.md          # Full example output
│   └── discovery-questions.md        # All 21 diagnostic questions
└── references/
    └── iso31000-2018-structure.md    # Full ISO 31000 clause reference
```

---

## Related Skills

- [`erm-risk-appetite-statement`](../erm-risk-appetite-statement/) — Draft the RAS after identifying the appetite gap
- [`erm-consulting-discovery`](../erm-consulting-discovery/) — Run client discovery before the gap analysis

---

## Author

Built for ERM consulting practice — maritime and energy sector specialization.
Designed for Team Leaders and Consultants conducting framework assessments,
internal audits, and pre-certification readiness reviews.

---

## License

MIT
