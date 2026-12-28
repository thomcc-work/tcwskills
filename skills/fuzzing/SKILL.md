---
name: fuzzing
description: >-
  Choose, write, run, or review fuzz tests. Use when a change affects a fuzz target, coverage-guided
  testing could explore input variations, or fuzzing stalls. Covers corpus maintenance, failure
  replay, minimization, and cargo-fuzz.
---

# Fuzzing

Start with the behavior you want to check and the project's existing fuzz targets.
A property describes what must hold. A coverage-guided fuzzer looks for inputs that exercise
different paths through the code. If a property test already checks the right behavior,
reuse its check when practical.

## Choose the target and the check

If a few cases cover the behavior, enumerate them.
If you mainly need to generate values or operation sequences under specific constraints,
[ordinary property tests](../property-based-testing/SKILL.md) may suffice.

Find the smallest interface that still exercises the behavior callers rely on.
Reuse an existing target when it fits. Extend it if the new behavior would go unchecked.
For a new target, write a small harness that turns one input into calls and checks the results.
Use [harness design](references/harness-design.md) to decide which operations to combine,
how to decode inputs, and what state to reset between inputs.

Ask what would be wrong even if the operation succeeded.
A formatter could silently lose a field. Parse the output with an independent reader and
compare the fields the format must preserve.
Use [property-based testing](../property-based-testing/SKILL.md#choose-what-to-check) to
choose a check for values, errors, or changes in state.
Absence of a crash alone says little about the correctness of a successful result.

Use the project's runner and build settings. Check which assertions are active in that build.
For Rust targets using `cargo-fuzz`, follow the [Rust guide](references/rust.md).
Follow [test isolation](../coding-judgement/references/testing.md#isolate-and-register-tests).
If the target writes to files or services, check that its configuration directs those writes
to disposable resources, including when it inherits settings from the environment.
Review alone doesn't authorize edits. Ask before adding a new fuzzing dependency or toolchain.
If the runner isn't available, say so. You may still be able to replay examples or check a
property with the existing test framework.

## Choose inputs that reach the behavior

When extending a target, preserve what its existing inputs exercise.
Taking the first few bytes for a new option can leave the old check with an empty input.
Let the new check read the same bytes independently or give it a separate target.
Replay representative examples and verify that they still reach the original behavior.

Start with a small seed corpus of inputs that exercise different behaviors.
Use relevant project fixtures or synthetic examples. Keep private data out of saved inputs.
Give the runner a disposable directory for new cases and failure artifacts.
If the runner can change the seed corpus, work on a copy.
When trimming a corpus,
[keep important regressions separately](references/harness-design.md#decide-which-inputs-to-keep).

- Use raw input when the exact representation matters. A serializer may always put fields
  in the same order or discard duplicate keys before the test sees them.
- If the runner supports dictionaries, supply a few tokens that mutations rarely produce.
  For a query parser, try keywords such as `SELECT` and `WHERE` before writing a SQL generator.
- Generate structured values when raw mutations usually fail before reaching the behavior
  you care about. For example, to test text wrapping, vary both the text and the line width.
  If almost every input fails UTF-8 decoding, the run tells you little about wrapping.
  Check malformed text separately if the interface defines what to do with it.
- For [stateful tests](../property-based-testing/references/stateful-testing.md), encode a
  whole sequence in one input. Reuse state within it and reset between inputs.

Make the outcome reproducible from the input and recorded settings.
Control unrelated randomness, clocks, and external effects.
Bound the work one input can cause, including any expansion into larger values.

## Run a bounded search

Start with a short run limited by time or executions. Some commands only replay the corpus.
When testing new inputs, confirm the runner went beyond replay. Record which mode ran.
Check whether the intended behavior and assertions executed on meaningful inputs.
If coverage guides the search, verify that it includes the code under test.
A growing corpus can reflect branches in the harness alone.

If most cases stop early or coverage stalls,
[trace a known example through the target](references/harness-design.md#find-what-the-run-misses).
If cases reach the code, would the harness notice a wrong result?
When in doubt, try [mutation testing](../mutation-testing/SKILL.md) in a disposable copy.
Isolate side effects independently of the altered code.
Replay the same inputs against a deliberately faulty implementation.
If the harness accepts a wrong result, strengthen the check.

Stop when the question is answered or the budget is spent.
Report what ran, the limits, the behavior observed, and what remains untested.
A clean run establishes only that those checks passed on the inputs tried.

## Replay and reduce failures

For a potentially exploitable failure, prefer a
[benign regression test](../coding-judgement/references/testing.md#verify-a-security-fix).
Avoid replaying, minimizing, or committing an exploit just to demonstrate the bug.
Report any limits on what you verified.

For ordinary failures, preserve the original input, revision, build options, runner settings,
and replay command.
Replay the input on its own from a clean start.
If the failure depends on earlier cases, investigate shared state and retain the necessary history.
Use the runner's minimizer when available, or simplify the input by hand.
Verify that the reduced input produces the same failure for the same reason.

[Check the expectation and setup](../property-based-testing/references/interpreting-failures.md)
before attributing a discrepancy to the implementation.
When a fix is in scope, compare the safe regression case before and after the fix,
then rerun the target.
When adding tests, keep a small, readable regression or a useful corpus entry with a check
that runs in the project's test suite. Apply the
[regression criteria](../coding-judgement/references/testing.md#design-useful-regression-tests).
Leave scratch files and the rest of the working corpus out of the patch.
