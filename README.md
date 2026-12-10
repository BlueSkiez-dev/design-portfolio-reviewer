# Portfolio Reviewer

**A practical, evidence-led AI portfolio reviewer for designers.**

Portfolio Reviewer helps you understand how a hiring manager might assess your portfolio. It reviews your portfolio experience and case studies, challenges your product thinking, evaluates the evidence behind your claims, and gives you a clear improvement plan.

You do **not** need to know how to code to use it. If you use Claude on the web, you can install it by uploading a ZIP. Other setup options are available for ChatGPT, Codex, Claude Code, Cursor, and compatible AI tools.

<details>
<summary><strong>What is an AI skill?</strong></summary>

An AI skill is a reusable set of instructions and supporting files that teaches a compatible AI assistant how to perform a particular task. Portfolio Reviewer is not a new app and does not edit your portfolio. Your AI assistant uses the skill to guide its review.
</details>

## Start here — no coding required


1. **[Read the beginner-friendly installation guide](docs/INSTALLATION.md).** Choose the AI tool you already use.
2. **[Follow your first review walkthrough](docs/FIRST-REVIEW.md).** You only need your portfolio URL and the role you are targeting.
3. **[Copy a ready-made prompt](docs/PROMPTS.md).** Ask for a quick screening, full audit, job-fit review, or case-study critique.
4. **[See a sample review](docs/SAMPLE-REVIEW.md)** to understand the report you will receive.
5. **[Check the FAQ](docs/FAQ.md)** if you have questions about scores, evidence, privacy, or supported tools.
6. **[Read the privacy guide](docs/PRIVACY.md)** before sharing confidential or sensitive work.

**[Get the latest release](https://github.com/BlueSkiez-dev/design-portfolio-reviewer/releases/latest)** · **[Download the clean v1.0.0 skill ZIP](https://github.com/BlueSkiez-dev/design-portfolio-reviewer/releases/download/v1.0.0/portfolio-reviewer-v1.0.0.zip)**

> Publish the v1.0.0 release first. A GitHub Actions workflow then builds a clean ZIP containing the skill instructions and references, and attaches it to the release.

## What it reviews

- **Portfolio discovery and audit:** positioning, navigation, work discoverability, visual hierarchy, and the overall experience.
- **Case study investigation:** business context, user problems, research, personal contribution, decisions, execution, validation, and outcomes.
- **Hiring manager assessment:** role readiness, seniority signals, ownership, product judgement, and quality of evidence.
- **Visual and interaction critique:** layout, typography, consistency, accessibility, motion, and interactions where they can actually be inspected.
- **Product thinking:** problem framing, prioritisation, trade-offs, and the connection between user and business needs.
- **Evidence and credibility:** metrics, attribution, unverified claims, qualitative outcomes, confidentiality, and missing information.
- **Competitive benchmarking:** a curated starter library plus live research when available.
- **Actionable improvement plan:** prioritised fixes, suggested rewrites, and practical next steps.
- **Job description alignment:** how well the portfolio demonstrates the expectations of a specific role.

## Three ways to review

| Review mode | What you get |
|---|---|
| **Quick screening** | A first-impression review: can a hiring manager find the work, understand the candidate, and see a reason to keep reading? |
| **Comprehensive audit** | A deeper investigation of the accessible portfolio and its relevant case studies. |
| **Job application assessment** | A comparison of portfolio evidence against a specific job description and seniority level. |

You can start with a quick screening and then ask for a full audit without losing the initial findings.

## Who it supports

**Roles:** Product Designers (UI/UX), UX Designers, UI Designers, Design Engineers, Product Design Leads / Managers, Staff and Principal Product Designers, Interaction Designers, and other design disciplines when specified.

**Seniority:** Intern / Graduate, Junior, Mid-level, Senior, Lead, Staff, Principal, and Head of Design / Director.

The skill adapts evaluation criteria and score weightings to the role and level. It does not judge a junior designer by staff-level expectations or assess a design engineer using only traditional UX criteria.

## How the review stays fair

The skill uses four evidence classifications:

| Classification | Meaning |
|---|---|
| **Verified** | Supported by accessible evidence or credible independent sources. |
| **Claimed** | Stated by the designer but not independently substantiated. |
| **Unclear** | There is not enough information to reach a conclusion. |
| **Missing** | Expected information is absent from the accessible portfolio. |

A missing public metric does not prove that the designer lacks impact. The reviewer considers qualitative evidence, respects confidentiality, distinguishes team outcomes from personal contribution, and never invents metrics or research.

When there is enough evidence, the report includes an overall score out of 100, role-specific competency scores, disclosed weightings, a hiring-style recommendation, critical weaknesses, evidence coverage, and confidence. A high average cannot hide a severe weakness in a role-critical competency.

## What you can provide

Use any combination of:

- A portfolio URL.
- One or more case-study URLs.
- An uploaded portfolio PDF.
- Screenshots or design images.
- A written case study or project narrative.
- A job description.
- Target role, seniority, company, industry, or review constraints.

A job description is helpful but not required. If the AI tool cannot browse, provide a PDF, screenshots, or written material instead.

## Try it

Once the skill is installed or its files are loaded into your AI assistant, copy this prompt:

> Use Portfolio Reviewer to conduct a comprehensive review of my portfolio: [paste portfolio URL]. Assess me for a Senior Product Designer role. Review all accessible case studies, explain what is strong and what is unclear, distinguish verified evidence from claims and missing information, and give me a prioritised improvement plan. Do not invent metrics or assume that missing public information means I lack the skill.

For more options, see **[Copy-and-paste prompts](docs/PROMPTS.md)**.

## See what a review looks like

The [sample assessment](docs/SAMPLE-REVIEW.md) walks through a fictional Senior Product Designer portfolio, including the executive verdict, scorecard, evidence audit, case-study critique, and improvement roadmap. All candidate details and metrics in that example are invented and clearly labelled as illustrative.

## Quality checks

We maintain an [evaluation suite](evals/README.md) with eight fictional scenarios covering junior designers, senior designers, design engineers, confidential work, claimed metrics, inaccessible pages, and staff-level influence. These are regression tests for reviewers and contributors; they are not claimed to have passed until actually run and recorded.

## For coding-agent users

If you already use Claude Code, OpenAI Codex, or Cursor, you can install a version-pinned copy using the Vercel Skills CLI. This option requires Node.js 22.20 or later.

```bash
npx skills add BlueSkiez-dev/design-portfolio-reviewer@v1.0.0 --skill portfolio-reviewer --agent codex
```

Replace `codex` with `claude-code` or `cursor` for those agents. For more details, see [Installation](docs/INSTALLATION.md).

## Repository contents

```text
design-portfolio-reviewer/
├── SKILL.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── references/
│   ├── benchmark-library.md
│   ├── report-template.md
│   └── scoring-framework.md
└── docs/
    ├── INSTALLATION.md
    ├── FIRST-REVIEW.md
    ├── PROMPTS.md
    ├── FAQ.md
    ├── PRIVACY.md
    ├── SAMPLE-REVIEW.md
    └── RELEASE-NOTES-v1.0.0.md
├── evals/
│   ├── README.md
│   ├── TEST-CASES.md
│   └── SCORING-RUBRIC.md
```

- `SKILL.md` — core reviewer instructions and workflow.
- `references/scoring-framework.md` — rating anchors, role weightings, seniority expectations, evidence coverage, confidence, and recommendations.
- `references/benchmark-library.md` — starter public portfolio references and responsible-use guidance.
- `references/report-template.md` — reusable report structure.
- `docs/` — plain-language setup, first-use guidance, prompts, and FAQ.

## Limitations

Portfolio Reviewer evaluates the material accessible to the AI tool running it. Live website inspection needs browser or web access. Interaction, mobile, and responsive testing depend on the platform's tools. Screenshots cannot prove that an interaction works. A portfolio review is not a guarantee of a hiring outcome.

Do not upload private customer data, credentials, unreleased product information, or confidential company material you are not authorised to share.

## Contributing

Suggestions and improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Keep changes evidence-led, role-aware, and broadly useful across different design disciplines.

## Version and licence

Current version: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and [v1.0.0 release notes](docs/RELEASE-NOTES-v1.0.0.md). To publish the release, open the [Publish Portfolio Reviewer Release workflow](https://github.com/BlueSkiez-dev/design-portfolio-reviewer/actions/workflows/package-release.yml), select **Run workflow**, keep the default `v1.0.0` tag and release-notes file, and run it from `main`. The workflow creates the GitHub Release and attaches a clean skill ZIP.

Licensed under the [MIT License](LICENSE).
