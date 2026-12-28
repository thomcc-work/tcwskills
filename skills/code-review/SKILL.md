---
name: code-review
description: >-
  Review or explain local changes, commits, branches, or pull requests. Use for a full code
  review or a question about what a change does, why it matters, what could go wrong, or
  whether the tests are adequate.
---

# Code review

Help the reader understand the change well enough to judge it.
Follow the repository's review rules.
A review is read-only.
Edit only when asked, and get explicit permission before posting a review.
Use the version under review for any surrounding code you inspect or tests you run.
If a test writes data, verify that it targets disposable files and services before running it.
For a narrow question, inspect only what settles it, answer directly, and stop.

For a suspected security defect, start with existing evidence and code inspection.
Avoid building or running an exploit to confirm a finding.
Explain the error, general impact, and correction in review comments.
Omit concrete exploit details even in internal reviews.

## Which versions are you reviewing?

Use the scope the user requested, including any limits on files or revisions.
For "review my changes", start with pending changes unless the conversation identifies another target.

- For local edits, check the repository status and compare the working files with their base revision.
  Include relevant new files that the diff omits.
  In Git, inspect both staged and unstaged changes.
- For a staged-only review, compare the Git index with `HEAD`.
  An unstaged fix can hide a bug in the version about to be committed.
- For a commit, identify the parent to compare it with.
- For a branch or PR, identify the intended base and head and isolate what the branch introduces.
  Compare a stacked PR against its own base and explain what a later PR needs from it.
  Inspect the downstream caller when its needs affect the verdict.
  Attribute each finding to the change that introduces it.

If the intended comparison is still unclear, ask which changes to review.
For a full review, read the complete diff for the versions you identified.
Flag any part of the requested scope you couldn't inspect.

## What changed?

Pick an operation a user, operator, or caller actually performs.
Trace the same starting conditions through the old and new code, including the surrounding code
that determines the result.
Explain the observable difference before naming the mechanism.
If different queries or transactions act on different resources, name the actor and resource at
each step.
Explain where work commits, what can fail, and what continues when that matters.
For a refactor, identify what should stay the same and check that it does.

## Why was the change made?

Read the request, commit message, or PR description and follow relevant links to issues or incidents.
Separate the observed problem from the author's diagnosis and the chosen fix.
Say who encounters it, under what conditions, and how the change addresses it.
If the rationale is missing, label your inference and say what you still need to know if it
affects the verdict.

## What are the risks and tradeoffs?

Compare the proposed behavior with the baseline and the strongest relevant alternative.
State what each gains and gives up under the same conditions.
Trace plausible failure, retry, concurrency, or compatibility cases where they change the verdict.
Distinguish a regression, a limitation of the approach, and an unchanged problem.
Use [coding judgement](../coding-judgement/SKILL.md) and relevant specialist guidance for the code at hand.

For a consequential question that merits a second opinion, prefer a
[reviewer in a fresh context](../delegation/SKILL.md) when available.
Give them the original request and the same comparison.
Otherwise, review it directly.

When proposing an API change to prevent misuse, show one ordinary call and one invalid call
the new API rejects.
Say what still needs a runtime check.
Keep existing operations unless changing them contributes to the guarantee.

## What could the tests miss?

Find the check for each consequential behavior.
What realistic mistake could leave the tests green?
Check that a test of a failure or race actually reaches the relevant path and asserts the resulting state.
For a gap that matters, name the smallest case that would expose it and the outcome to assert.
Follow [Testing with evidence](../coding-judgement/references/testing.md#review-a-system-and-its-tests).
Distinguish tests you inspected, results others reported, and checks you ran on the reviewed version.

For example, a cleanup job first selects project rows, then locks each project's parent organization.
Holding the parent lock can show that a timeout leaves other projects free to progress.
That test can still pass if selection stops skipping locked project rows.
To test selection, hold the lock on the oldest eligible project row and check that another
project completes before the lock is released.

## Give a verdict

Answer the user's question first.
Lead with the findings that affect whether to take the change as written.
For each, give the location, consequence, and smallest useful correction or check.
Explain the triggering conditions as precisely as you can without disclosing exploit details.
Separate problems that need fixing now from optional follow-ups.
Say what the change accomplishes and whether the evidence supports taking it.
If nothing material is wrong, say so and state what you verified.
