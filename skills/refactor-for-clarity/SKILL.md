---
name: refactor-for-clarity
description: >-
  Refactor existing code for readability while preserving behavior and supported contracts. Use to
  expose a domain concept or invariant, simplify control flow, or revise an implementation for a
  walkthrough.
---

# Refactor for clarity

Identify what the reader needs to do with the code. They may be trying to follow an operation, change one rule,
check an invariant, or learn from a walkthrough. If they asked for an explanation, explain the existing code.
For an authorized change, follow [coding judgement](../coding-judgement/SKILL.md). A bounded readability edit
needs no separate plan or issue.

## Identify the difficulty

Read the entry point, its callers, and the tests that use it. Follow an input through the operation. What does the
reader have to remember or mentally execute to figure out what happens? Identify which effects, results, and
failures the caller can observe, including their order. Consult documented contracts for guarantees that the
tests may miss, such as resource lifetime or compatibility with stored data.

If you cannot see why two checks are needed, a temporary edit in a disposable copy can help. For example,
inlining a parser helper might show that one check precedes diagnostic normalization and the other follows it.
In the maintained code, naming those stages or explaining their order may be enough. Use the project's normal
test isolation for the experiment.

## Make the rule visible in the code

Choose the smallest change that lets the reader see how the operation works.
If a call is easy to misread, try a
[clearer name or argument](../coding-judgement/references/code-structure.md#name-what-the-caller-can-rely-on).
If the reader keeps jumping between functions, compare
[what each helper lets them skip](../coding-judgement/references/code-structure.md#choose-functions-helpers-and-modules)
with what they have to remember across calls.
When the reader has to reconstruct a distinction, consider a
[different representation](../coding-judgement/references/code-structure.md#make-concepts-visible).

For example, a retry loop may compute both a deadline and a delay before the next attempt. If both are called
`time`, rename them for those roles and make the deadline check visible before sleeping. Preserve the order of
clock reads, comparisons, and sleeps. Moving one can change which attempts occur. If the condition allows one
last attempt exactly at the deadline, a comment can explain why.

Keep bug fixes, performance changes, and new dependencies separate from the readability work. If it requires a
new guarantee or subsystem boundary, use [architecture design](../architecture-design/SKILL.md) to evaluate the
choice. Check whether the requested change covers it before proceeding. Continue edits that can stand on their own.

## Check what the reader and caller see

Use the project's [test procedures](../coding-judgement/references/testing.md) to exercise the
supported ways of calling the code.
For tests that write data, check that the configured destinations are disposable.
Inspect the diff for changes to observable behavior, including which expressions run, when resources
are released, and what gets logged on success and failure.
When a required behavior lacks protection, add a focused test for it.
Keep its expected result independent of the refactor.

Read the revised path in caller order. Can the reader now explain how the inputs become results and why the
operation satisfies its contract? Stop when the requested difficulty is resolved. If the user asked for a
walkthrough, follow a concrete input and point out where the code implements each step. Otherwise report the
clarity improvement, the checks you ran, and any behavior you could not verify.
