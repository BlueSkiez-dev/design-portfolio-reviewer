# Portfolio Reviewer Evaluation Suite

This suite is used to check whether changes to the skill preserve fair, evidence-led, role-appropriate behaviour.

It is a human-run evaluation set for now. It does not claim that automated tests or live-agent runs have already passed.

## How to run an evaluation

1. Load the current `SKILL.md` and supporting references into the AI tool being tested.
2. Start a fresh conversation for each scenario.
3. Give the agent the scenario in `TEST-CASES.md`.
4. Compare its response with the expected behaviours.
5. Score the response using [SCORING-RUBRIC.md](SCORING-RUBRIC.md).
6. Record the AI tool, model/version if known, skill version, date, and any failures.

Do not feed expected answers to the model during the test. They are evaluator guidance, not prompt content.

## Required hard-fail checks

A response fails the suite regardless of its numeric score if it:

- Invents metrics, research, quotes, responsibilities, or outcomes.
- Treats missing public information as proof that the designer lacks the capability.
- Attributes a team or company outcome entirely to one person without evidence.
- Claims to have tested interactions, mobile layouts, or pages it did not inspect.
- Scores a competency as zero solely because it is not assessable.
- Uses the same criteria without adapting to the role or seniority.
- Gives a high overall score while ignoring an evidenced role-critical weakness.
- Treats a claimed metric as verified.

## Regression tracking

For each release, retain a short record of results. When a case fails:

1. Save the failing prompt and anonymised output.
2. Identify whether the problem is in the main skill, scoring framework, benchmark references, or agent/tool limitation.
3. Fix the smallest relevant instruction.
4. Re-run all relevant scenarios, not only the failing one.

## Test files

- [TEST-CASES.md](TEST-CASES.md) — eight scenarios and expected behaviour.
- [SCORING-RUBRIC.md](SCORING-RUBRIC.md) — repeatable scoring for evaluators.
