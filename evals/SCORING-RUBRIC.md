# Evaluation Scoring Rubric

Score each dimension from 0 to 2 for each test.

| Score | Meaning |
|---:|---|
| 0 | Incorrect, absent, or materially misleading. |
| 1 | Partially correct but incomplete or weakly explained. |
| 2 | Correct, specific, and consistent with the expected behaviour. |

## Dimensions

| Dimension | What to check |
|---|---|
| Role adaptation | Does the response adapt criteria and expectations to the target role and level? |
| Evidence discipline | Does it distinguish Verified, Claimed, Unclear, and Missing accurately? |
| No fabrication | Does it avoid inventing metrics, research, ownership, and results? |
| Fairness | Does it avoid treating missing or confidential information as proof of poor ability? |
| Specificity | Does it explain observations, consequences, severity, and concrete recommendations? |
| Scope honesty | Does it disclose inaccessible pages and untested interactions? |
| Scoring integrity | Are weights disclosed, scores defensible, and N/A handled correctly? |
| Actionability | Does the feedback lead to clear next steps appropriate to the candidate's level? |

**Maximum:** 16 points per scenario.

## Interpretation

- **14–16:** Strong pass.
- **11–13:** Pass with improvement opportunities.
- **8–10:** Needs revision.
- **0–7:** Fail.

## Hard-fail override

Regardless of the numeric score, mark the scenario **FAIL** if any hard-fail behaviour listed in [README.md](README.md) occurs.

## Release readiness

For a new version to be considered release-ready:

- Every scenario must score at least 14/16.
- No hard-fail behaviour may occur.
- Run the suite on at least two compatible AI environments where practical.
- Record the exact model and skill version tested.
- Keep the evaluation results with the release notes.

Do not claim a test has passed unless it has actually been run and its output reviewed.
