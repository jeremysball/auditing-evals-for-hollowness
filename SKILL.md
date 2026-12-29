---
name: auditing-evals-for-hollowness
description: Use when reporting, interpreting, or designing a score for an agent or model acting in an environment (game win rate, task success, browsing success, episode return), before any claim that it "can play", "improved", or "beat" something. Also use when fine-tuning results or harness changes are being compared.
---

# Auditing evals for hollowness

A hollow test passes whether or not the code works (Thasnim's six hollow shapes,
summarized in `developing-software/references/tdd/lesson.md` §5). A hollow eval
does the same thing for a score: the number comes out good whether or not the
model has the capability. The fix is the same as for tests: break something on
purpose, predict what should happen to the number, and check that it moves.

Statistics (confidence intervals, sample size, significance) belong to
`checking-statistical-rigor`. This skill covers whether the number measures
what you think it measures.

## Before quoting any score, produce this table

No score goes into a finding, a doc, or a chat summary without these rows next
to it, run on the same seeds and configs:

| Row | What it is | What it rules out |
|---|---|---|
| Random legal action | Uniform over the same action menu the model sees | "The environment is easy" |
| Fixed or blind replay | Always the first option, or replaying a recorded winning sequence without reading state | "The menu or determinism does the work" |
| Simple heuristic | A few lines of greedy or rule code | "Any policy at all does this well" |
| The model | | |
| Model under harness mutations | See below | "The model reads the state" |

The model's number means something only as the margin over the best row
above it. **Prior art for why this row set exists:** a 1 MB replay script that
never looks at the screen beat frontier models on static computer-use
benchmarks. In a deterministic environment its expected success equals the
source agent's pass@k (D'Oro et al. 2026, arXiv 2605.08261). Randomize seeds
and starting states, or the replay row will tie you.

## Harness mutations: the mutation check for evals

For each mutation, **write down the predicted direction before running it.**
A mutation that doesn't move the score shows the model wasn't using what you
changed.

| Mutation | Predict | If the score doesn't move |
|---|---|---|
| Shuffle action-option order | No change | Fine. If it drops, the model has position bias |
| Rename options to neutral IDs (`a1`, `a2`) | Small drop | If it collapses, the names carried the answer |
| Remove a state field the decision needs | Clear drop | The model ignores that field. The capability is hollow |
| Replace state with a constant or blank | Drop to the random row | It never read the state |
| Remove the best action from the menu | Drop | The menu was doing the selection |

## Read the episodes, not just the number

Outcome-only scores hide shortcuts, environment bugs, and grading artifacts.
In one audited agent benchmark, half the tasks were broken, and excluding them
roughly doubled the scores (Kirgis et al. 2026, arXiv 2605.08545). Log every
step's state, menu, and probabilities. Read at least a handful of wins *and*
losses before writing a claim. A win you can't explain from the log is not
yet evidence.

## Red flags: stop and add the missing row

- "It wins 70% of games" with no random or heuristic row next to it
- A fine-tune "improved" the score, but nobody ran the base model through the same mutations
- A harness change raised the score and the cause was never isolated
- A score that held up when a load-bearing state field was removed
- Every reported game used the same seed
