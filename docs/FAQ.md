# Frequently Asked Questions

## Do I need to know how to code?

No. If you use Claude on the web, you can upload the skill ZIP through Claude's custom Skills or Plugins interface. See [Installation](INSTALLATION.md). Some coding-agent installation methods use a terminal command, but those are optional.

## Is Portfolio Reviewer an app or a website?

No. It is a set of instructions and supporting reference files for a compatible AI assistant. The AI assistant performs the review using its own available capabilities.

## Does it work with every AI tool?

The package follows the Agent Skills format. It works in tools that support that format, but installation and feature support differ by platform. Use the instructions for your specific tool. A tool may need browser access to review live portfolio websites.

## Can I use it with ChatGPT?

Yes, you can use the instructions manually by attaching `SKILL.md` and the reference documents to a conversation or a Project that supports file uploads. Tell ChatGPT to follow those instructions. This is not the same as installing a persistent native skill. Developers can also use the OpenAI API's versioned skill-bundle support.

## Does the reviewer visit my website automatically?

Only when the AI assistant you use has browser or web access. If it cannot open your portfolio, upload a PDF, screenshots, or the written case study. The reviewer should disclose what it could not inspect.

## Will it test animations, scroll, mobile, or prototypes?

Only if the AI environment has the tools to test them. A screenshot is not evidence that an interaction works. The report must distinguish observed behaviour from untested behaviour.

## Do I need a job description?

No. The reviewer can perform a general assessment for a role and seniority level. A job description makes the assessment more targeted.

## Does every case study need metrics?

No. Quantitative measures are useful when they are relevant and can be shared. Qualitative evidence can also demonstrate impact, including user feedback, usability improvements, operational changes, adoption by a team, implementation success, and lessons from failed experiments.

## What if my work is confidential?

Do not upload information you are not authorised to share. Remove private customer information, credentials, unreleased product details, and confidential metrics. You can describe the constraint and ask the reviewer to assess the evidence you are allowed to disclose.

## Does a low score mean I am a bad designer?

No. The score reflects how convincingly the material provided demonstrates your capabilities for a specific role and level. A gap in the portfolio may be a communication problem, not proof that you lack the skill.

## Does a high score mean I will get hired?

No. A portfolio is one part of a hiring process. Interviews, collaboration, references, experience, business context, and the hiring team's needs also matter.

## How are claims assessed?

The reviewer classifies claims as Verified, Claimed, Unclear, or Missing. It should never invent metrics, assume causation, or attribute all team outcomes to one person.

## How do I update to a newer version?

Use the latest release ZIP and upload it again in the AI tool, or use the update command supported by your Skills CLI. Keep a copy of your own custom edits before replacing an installation.

## Is it free?

The repository is published under the MIT licence. You still need access to an AI assistant and any paid features or usage limits that assistant may impose.
