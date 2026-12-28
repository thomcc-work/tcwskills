---
name: commit-quality
description: >-
  Use when preparing or creating commits, deciding how to split changes into atomic commits,
  or writing or reviewing commit messages.
---

# Commit Quality

Write for the next person who will debug or review the change. Use a concise, imperative subject that names the affected behavior; do not merely label the diff.
Assume readers know the project but have not seen this conversation or its planning notes.
Describe the actual change and its reason, using [descriptive names](../holistic-writing/references/editorial-pass.md#use-descriptive-names)
rather than conversation-local task labels.

Follow the user's and repository's rules for staging, committing, and pushing.
Writing or reviewing a commit message does not authorize any of those actions.
Check the destination and branch before an authorized push.
Permission to push code does not cover changing issues or work items.
Use references that automatically close an issue only when the user requested that change.

If the diff does not make the reason, failure mode, constraints, or verification obvious, explain the relevant points in the body:

- the user-visible or operational problem;
- why the previous behavior was wrong;
- the important design choice or constraint behind the fix;
- verification only when it records non-obvious evidence, an unusual choice of where to observe the tested behavior, or a material limitation.

Record only what a reader would otherwise have to reconstruct. Do not narrate files or repeat the subject. Do not append a routine `Verification:` section or command list. Ordinary test, lint, and formatting results belong in the review report or CI record, not the commit message.

If the default diff makes a material change hard to review, include the shortest useful review
command in the commit body.
Try it on the intended changes, say what it hides, and point out what still needs inspection.
For example, `git show --color-moved=blocks REV` highlights relocated test bodies so the
reviewer can focus on how the new modules register those tests.
If a filter omits moved lines entirely, warn that populated modules can look empty.

For bug fixes, explain how the cause leads to the symptom.
For tests, say what regression they would have caught.
For permission changes, say who gains or loses which permission and how the checks enforce it.
For exploitable or plausibly exploitable defects, describe the error and the guarantee restored.
Keep concrete exploit details out of commit messages, including in internal repositories.

Mention verification when it establishes something durable and non-obvious, such as a migration
result, a compatibility limit, or a test environment that future readers might assume was covered.

Before committing, inspect the complete diff. Then write the message to describe the finished change.

## Atomic commits

Divide the changes you are responsible for by purpose before committing. Each commit should be independently coherent: it establishes one behavior, invariant, migration step, or policy change and includes the tests and documentation needed to make that result complete.

Do not confuse atomic with small. Keep inseparable behavior, tests, generated artifacts, and user-facing documentation together. Separate changes that can be reviewed, reverted, or explained independently; never absorb unrelated pre-existing work merely to leave a clean working tree.

In a Git checkout, inspect `git status`, `git diff`, and `git diff --cached` before staging.
If the index contains unrelated work, coordinate before changing it or committing.
For files with mixed edits, use `git add --patch -- path/to/file` to select only your hunks.
If the edits cannot be separated safely, ask before proceeding; do not discard someone else's work.
Review the complete `git diff --cached` before committing, then check the remaining working changes afterward.

When a commit leaves out edits that could affect a test, run that test in a
disposable checkout containing the intended parent and exactly the changes you plan to record.
Check that the recorded revision matches what passed. If the excluded edits cannot affect the result,
reuse the existing check.

Order commits so every intermediate revision is valid under the repository's required checks. Preparatory refactors must be useful and behavior-preserving on their own, not incomplete pieces whose only justification appears in a later commit.

## Paragraph breaks

In Git, with only the intended changes staged, pass each paragraph as a separate `-m` argument
so Git inserts real blank lines:

```bash
git commit \
  -m 'Fix clipboard publication' \
  -m 'Explain the failure mode and design choice.' \
  -m 'Record any verification that matters later.'
```

Do not write `-m 'First paragraph.\n\nSecond paragraph.'`; ordinary shell quotes preserve `\n` literally.
For a generated message, write actual newline bytes to a temporary file.
Check that generation succeeded before passing its path with `git commit --file <path>`.

After committing, inspect `git log -1 --format=%B` to verify the saved message and paragraph breaks.
