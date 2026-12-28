---
name: mutation-testing
description: >-
  Run or interpret mutation tests. Use to check which mistakes a suite, property, or fuzz target
  catches, investigate missed regressions or surviving mutants, and compare tests across a refactor.
---

# Mutation testing

Mutation testing checks which tests notice a deliberate mistake in the implementation.
Suppose a failed update must leave the old value readable.
If the implementation skipped the restore step but still returned the error, a test that checked
only the error would pass.

- For a possible security defect, avoid recreating an exploit.
  Start with [existing evidence and benign cases](../coding-judgement/references/testing.md#verify-a-security-fix).
- If you only need to reproduce an ordinary regression,
  [test the affected revision](../coding-judgement/references/testing.md#design-useful-regression-tests).
- To review a report, check which revision, mutations, commands, and tests produced it.
  [Interpret the evidence](#interpret-the-results) and flag any missing information that limits the conclusions.
  Review alone doesn't authorize a run or edits.
- A request to run mutation tests allows temporary, isolated experiments.
  Leave lasting changes to code or tests only when the task calls for them.

## Choose what to challenge

Pick a requirement and the smallest part of the change or component that implements it.
If a bug escaped the suite, start with a safe regression case and look for related mistakes
the same tests might miss.
For each mistake you propose, predict what a caller would observe.
Try shifting a boundary, dropping a field during serialization, or omitting a required effect.

Knowing the tests can bias you toward mistakes they already catch.
For a substantial assessment, prefer a [fresh agent](../delegation/SKILL.md) to suggest
mistakes from the contract and representative callers before showing it the tests.
Working alone, make those predictions first when possible.

- For a production change, choose mutations in the changed code.
  Select tests that exercise that behavior, including through callers.
- For a new test, property, or fuzz target, choose mutations in the implementation it exercises.
  Select that check alone if the runner can't tell you which tests caught each mistake.
- For a test refactor, compare the old and new tests against the same implementation and mutations.
  Check which mistakes each caught. Equal scores can hide a lost check.

## Isolate the experiment

Follow the project's [test isolation rules](../coding-judgement/references/testing.md#isolate-and-register-tests).
Use a disposable copy that includes the changes under test.
Check where the runner writes source, builds, and reports.
Check whether the runner uploads results. Reports can include source code.
Keep internal code, test inputs, and reports on approved work systems.
Keep the working checkout untouched.

Would the test still be safe if the code choosing which files to delete were wrong?
Copying the source leaves the test process with the same access to files and services.
For code with side effects, enforce isolation outside the code being mutated.
Use disposable data and keep personal files, shared mounts, real credentials, and live services out of reach.
If that's impractical, test a pure component or describe the proposed mutations without running them.

## Run the tests against each mutation

Use an existing runner if it can target the right code and tests.
Check its local help and project configuration.
Ask before installing a new tool.
For a few specific mistakes, editing separate copies by hand is often simpler.
Limit the total time or number of mutations.
Bound each run's time and resource use in case a change prevents termination.

Run the selected tests on the unchanged implementation first.
Verify they actually run and pass.
Stop if you can't get a reliable baseline.
Before a larger run, try one change an existing assertion should catch.
Verify that the expected test fails for the predicted reason.
If it passes, check for a stale build, an import from another copy, or a skipped test.
Resolve the discrepancy before trusting a larger run.

Make each change separately against that baseline.
Each altered implementation is a *mutant*.
Regenerate or rebuild what the tests consume and start with fresh test data.
Keep tests, inputs, and settings fixed where possible. Don't update snapshots to match the mutant.
For generated tests and fuzz targets, replay the same concrete cases where possible.
Supplying a revealing input checks the assertion.
To evaluate the search, also try without supplying that input.
Record the revision, exact change, command, inputs, and outcome so you can replay the experiment.

## Interpret the results

Count a detection when a test fails because it observed the changed behavior.
A crash can violate the contract without exercising the assertion you wanted to evaluate.
Separate invalid programs, setup failures, timeouts, flaky results, and skipped cases from test failures.
If you can't confirm the tests used the changed code, leave the result open.

To assess an individual test, identify the cases that reached its assertions and which check failed.
If the report gives only suite totals, say what you can't tell about that test.
If an older test caught the mistake first and the runner stopped, the new test remains unassessed.

A mutant survives when the selected tests pass with the change in place.
This alone doesn't establish a bug in the original code or a need for another test.
Look for the smallest supported input or sequence that would expose the difference.
Did a case reach the change? Did the result actually differ?
Was the difference still visible when the test looked? Did it check the right thing?
For the failed update, a successful retry could overwrite the evidence before the first read.
The test needs to read the old value immediately after the failure.

Call a mutation equivalent only if you can explain why no supported caller could tell the difference,
including side effects.
Changing `>` to `>=` in a function returning the larger of two integers changes which operand
it picks on a tie, but both have the same value.
The same edit in a check that rejects `size > limit` would reject items exactly at the limit too.
If you can't find a distinguishing case or justify equivalence, report the uncertainty.

## Decide whether to improve the tests

Prioritize missed requirements over raising a mutation score.
Even a visible difference can be permitted, such as a different order for tied items in an unstable sort.
Derive the smallest missing check from the contract.
If the test computes its expectation with the mutated helper, both sides can agree on a wrong answer.

When running experiments, try the new case or assertion in the disposable copy.
Verify that it passes on the original and fails on the same mutant for the expected reason.
Keep this evidence separate from what the original tests caught.
If the check might only catch that exact example, try a related mistake.
When keeping a test improvement, verify the final test the same way and rerun the suite without mutations.

Stop when the question is answered or the budget runs out.
Leave temporary changes and runner output out of the patch.
Report what the tests caught or missed and what remains uncertain or untested.
For a larger run, include how you selected the mutations and how many you actually tested.
