# Install Portfolio Reviewer

You do not need to know how to code to use Portfolio Reviewer. Choose the instructions for the AI tool you already use.

## Choose your path

| If you use… | Recommended method | Technical level |
|---|---|---|
| Claude on the web (claude.ai) | Download the ZIP and upload it as a custom skill | No coding |
| ChatGPT | Upload the instruction and reference files to a chat or Project and ask ChatGPT to follow them | No coding, manual |
| Claude Code, Codex, Cursor, or another supported coding agent | Install from GitHub with the Skills CLI | Terminal command |

A skill is a folder of instructions and supporting documents that teaches a compatible AI assistant how to perform a repeatable task. It does not install a new app or change your portfolio website.

---

## Option 1 — Claude on the web (no coding)

This is the easiest route for designers who use Claude in a browser.

### Step 1. Download the skill

After the v1.0.0 release is published, download the versioned ZIP:

**[Download the clean Portfolio Reviewer v1.0.0 skill ZIP](https://github.com/BlueSkiez-dev/design-portfolio-reviewer/releases/download/v1.0.0/portfolio-reviewer-v1.0.0.zip)**

The release ZIP is packaged specifically for skill upload. It contains one `portfolio-reviewer` folder with `SKILL.md` and the supporting `references/` folder—nothing else is needed.

If the clean ZIP asset is not yet visible, open the [v1.0.0 release page](https://github.com/BlueSkiez-dev/design-portfolio-reviewer/releases/tag/v1.0.0) and use GitHub's automatically generated **Source code (zip)** download as a fallback. If the release has not been published yet, use the repository's green **Code** button and select **Download ZIP**; that downloads the current main branch rather than a pinned release.

### Step 2. Make sure Skills are enabled in Claude

In Claude, open **Settings → Capabilities** and enable **Code execution and file creation**. In the updated Settings layout, this may be labelled **Create and edit files**. Claude Skills are available on Free, Pro, Max, Ultra, Team, and Enterprise plans, but require code execution to be enabled. For Team and Enterprise workspaces, an organisation owner may need to enable Skills and code execution in organisation settings.

### Step 3. Upload the ZIP

Claude's interface can vary. Use either route shown in the current Claude Help Centre:

- **Plugins route:** Open **Plugins** or go to [claude.ai/plugins](https://claude.ai/plugins), choose **Add → Upload plugin**, and select the downloaded ZIP.
- **Skills route:** Open **Customize → Skills**, choose **+ → Create skill → Upload a skill**, and select the downloaded ZIP.

The skill should appear in your skills or plugins list. Make sure it is enabled.

Official instructions: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Step 4. Start a review

Open a new Claude conversation and try:

> Use Portfolio Reviewer to conduct a comprehensive review of my portfolio: [paste portfolio URL]. Assess me for a Senior Product Designer role. Review all accessible case studies, distinguish verified evidence from claims and missing information, and give me a prioritised improvement plan.

You can also use the prompts in [Prompt examples](PROMPTS.md).

---

## Option 2 — ChatGPT (no coding, manual setup)

The skill format is portable, but a GitHub repository is not automatically installed into every ChatGPT chat. For a straightforward manual review:

1. Download the repository ZIP using the link above, or use **Code → Download ZIP** on GitHub.
2. Extract the ZIP on your computer.
3. In ChatGPT, start a new chat or open a Project that supports file uploads.
4. Upload these files from the extracted folder:
   - `SKILL.md`
   - `references/scoring-framework.md`
   - `references/benchmark-library.md`
   - `references/report-template.md`
5. Send this instruction:

> Please use the attached Portfolio Reviewer instructions and reference files for this conversation. Follow the review workflow, role-specific scoring, evidence classifications, and report format. Do not invent evidence. Start by reviewing this portfolio: [paste URL]. Target role and level: [role and level].

For repeated reviews, a Project with these files and a short Project instruction can keep the reference material together. This is a manual, conversation-level setup, not the same as installing a native Agent Skill.

For developers building with the OpenAI API, OpenAI documents a separate way to upload versioned skill bundles: [OpenAI Skills documentation](https://developers.openai.com/api/docs/guides/tools-skills).

---

## Option 3 — Claude Code, Codex, Cursor, and other coding agents

If you are comfortable running a command, the open-source Skills CLI can install the skill from GitHub.

**Requirements:** Node.js 22.20 or later for the current Vercel Skills CLI. If you do not know what Node.js or a terminal is, use Option 1 instead.

Open a terminal and run the command for your agent:

**Claude Code**
```bash
npx skills add BlueSkiez-dev/design-portfolio-reviewer@v1.0.0 --skill portfolio-reviewer --agent claude-code
```

**OpenAI Codex**
```bash
npx skills add BlueSkiez-dev/design-portfolio-reviewer@v1.0.0 --skill portfolio-reviewer --agent codex
```

**Cursor**
```bash
npx skills add BlueSkiez-dev/design-portfolio-reviewer@v1.0.0 --skill portfolio-reviewer --agent cursor
```

The installer may ask for confirmation or where you want to install the skill. Follow the prompts. Restart or reload your agent if it does not appear immediately.

The command pins installation to v1.0.0. To install the current default branch instead, remove `@v1.0.0`.

Official installer documentation: [Vercel Skills CLI](https://github.com/vercel-labs/skills) and [CLI commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

---

## Check that it is working

Try a request that explicitly names the skill:

> Use Portfolio Reviewer to review [portfolio URL] for a [role] at [seniority] level. Start with a quick screening.

A compatible agent should use the instructions and produce a role-aware assessment. If the agent does not appear to use the skill:

- Confirm the upload or installation completed.
- Make sure the skill is enabled in the agent.
- Restart or reload the agent.
- Explicitly mention “Use Portfolio Reviewer” in your request.
- Check that `SKILL.md` is inside the skill folder and that the `references/` folder has not been separated from it.

## Important limitations

- The reviewer can inspect a live portfolio URL only when the AI tool has browser or web access.
- If browsing is unavailable, provide a PDF, screenshots, or written case-study content instead.
- Visual screenshots do not prove that interactions work. The reviewer must say what it could and could not test.
- The skill does not guarantee a hiring outcome.
