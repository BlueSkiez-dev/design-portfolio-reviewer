# Portfolio Reviewer

**An adaptive, evidence-led portfolio review skill for designers and design hiring teams.**

Portfolio Reviewer evaluates both the portfolio as an experience and the designer as a potential hire. It combines the perspective of an experienced hiring manager, product design leader, UX practitioner, and visual reviewer—then adapts its criteria to the role, seniority, and job context.

It is designed to deliver more than generic advice such as “add metrics” or “improve your storytelling.” It identifies what the portfolio actually demonstrates, what remains unclear, why that matters, and what to improve next.

> **Core principle:** Judge the strength of the evidence, not the confidence of the person presenting it. Missing public information is not proof of missing ability.

## What it reviews

- Portfolio websites: positioning, navigation, project discovery, presentation, and observable interactions.
- Case studies: business context, user problems, discovery, personal contribution, decisions, execution, validation, and outcomes.
- Product thinking: problem framing, prioritisation, trade-offs, product judgement, and the relationship between user and business needs.
- Visual and interaction craft: hierarchy, typography, layout, consistency, accessibility, motion, and interaction quality where these can actually be inspected.
- Evidence and credibility: metrics, attribution, claims, qualitative outcomes, confidentiality, and gaps in the available evidence.
- Role alignment: how well the portfolio demonstrates the requirements of a specific job description.
- Competitive references: relevant public portfolios and case studies, using the starter benchmark library and live research when available.
- Improvement opportunities: prioritised recommendations and concrete suggestions for strengthening the portfolio and its case studies.

## Review modes

| Mode | Purpose |
|---|---|
| **Quick screening** | Simulate an initial recruiter or hiring-manager review. Inspect the first impression, work discoverability, positioning, and a representative sample of work. |
| **Comprehensive audit** | Investigate the full accessible portfolio and relevant case studies, documenting what was and was not inspected. |
| **Job application assessment** | Map portfolio evidence to a specific job description, role expectations, and seniority. |

A review can move from quick screening to a deeper audit without discarding earlier findings.

## Supported roles and levels

The skill supports Product Designers (UI/UX), UX Designers, UI Designers, Design Engineers, Product Design Leads and Managers, Staff and Principal Product Designers, Interaction Designers, and other design disciplines when specified.

It adapts expectations across Intern / Graduate, Junior, Mid-level, Senior, Lead, Staff, Principal, and Head of Design / Director levels. It does not apply one fixed rubric to every role.

## What you can provide

Use any combination of:

- A portfolio URL.
- One or more case-study URLs.
- An uploaded portfolio PDF.
- Screenshots or design images.
- A written case study or project narrative.
- A job description.
- The target role, seniority, company, industry, or any review constraints.

A job description is useful but not required. The skill should state assumptions when context is incomplete and should not pretend it inspected content or tested interactions that were inaccessible.

## Scoring and evidence rules

When enough evidence is available, the skill provides:

- An overall score out of 100.
- Role-specific competency scores and disclosed weightings.
- A hiring-style recommendation.
- Critical weaknesses that cannot be hidden by a high average.
- Evidence coverage and a confidence level.

It uses four evidence classifications:

| Classification | Meaning |
|---|---|
| **Verified** | Supported by accessible evidence or credible external sources. |
| **Claimed** | Stated by the designer but not independently substantiated. |
| **Unclear** | There is not enough information to reach a conclusion. |
| **Missing** | Expected information is absent from the accessible portfolio. |

The skill does not turn missing information into a zero score for underlying ability. It distinguishes a communication gap from evidence of a capability gap, treats qualitative outcomes as legitimate, and avoids attributing team or company results to an individual without support.

## Installation and use

This repository contains an Agent Skill-style folder with `SKILL.md` and supporting reference files. Use the installation mechanism supported by your agent or assistant environment.

1. Download or clone this repository.
2. Keep the `portfolio-reviewer` folder intact, including its `references/` directory.
3. Place the folder in the skills directory or import it using the skill installation flow supported by your agent environment.
4. Start a conversation with a request such as one of the examples below.

The exact installation location and activation method vary by platform. Consult your agent environment's documentation if it has a specific skills directory or import interface.

### Example requests

**Quick screening**

> Review this portfolio as a hiring manager for a Senior Product Designer role: `https://example.com`. Give me a quick screening and identify what would make you continue or stop reading.

**Comprehensive audit**

> Conduct a comprehensive audit of this portfolio. Review all accessible case studies, assess the portfolio experience, and give me a prioritised improvement roadmap: `https://example.com`.

**Job application assessment**

> Assess my portfolio against this Senior Product Designer job description. Identify which requirements are demonstrated, partially demonstrated, or unsupported, and tell me which case studies I should lead with.

**Case-study review**

> Review this case study. Focus on business context, the user problem, my individual contribution, decision quality, evidence, and outcomes: `https://example.com/project`.

## Repository structure

```text
portfolio-reviewer/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── references/
    ├── benchmark-library.md
    ├── report-template.md
    └── scoring-framework.md
```

- `SKILL.md` — the main instructions and review workflow.
- `references/scoring-framework.md` — rating scale, role-specific starting weights, seniority expectations, evidence coverage, and recommendation guidance.
- `references/benchmark-library.md` — starter set of public portfolio references and rules for using them responsibly.
- `references/report-template.md` — a reusable structure for assessment reports.

## Benchmark library

The starter benchmark library contains public portfolio links supplied as reference examples. It is **not a ranking, endorsement, proof of hiring quality, or a fixed definition of excellent design**. Sites and employment information change. Revisit sources before using them, verify employment claims independently when relevant, and compare specific techniques rather than copying a person's visual style.

## Limitations

Portfolio Reviewer assesses the material accessible to the reviewing agent. It cannot guarantee a hiring outcome, establish a candidate's complete ability, or independently verify every private company metric. Browser access, file handling, visual inspection, responsive testing, and interaction testing depend on the capabilities of the environment running the skill. The reviewer must disclose those limitations in its report.

## Contributing

Suggestions, issue reports, and improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please keep changes evidence-led, role-aware, and broadly useful across different kinds of design work.

## Version

Current version: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md).

## License

This project is licensed under the [MIT License](LICENSE).
