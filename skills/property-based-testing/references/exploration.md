# Exploring behavior with property tests

Use this procedure when the task is to look for mistakes or strengthen confidence in a subsystem.
For a possible security defect, prefer
[checking the rule](../../coding-judgement/references/testing.md#verify-a-security-fix)
with a benign example. Avoid recreating an exploit.
For other known failures, first reproduce the failure directly.

A regression test shows whether you can detect the error on the chosen input.
To assess how well a generator explores the wider problem, run it without supplying that example.

## Derive the property independently

Choose a consequential behavior and look for a simple way to check it independently.
For example, a client that paginates an unchanged collection should see the same items as
a single complete read, in the same order if the API guarantees one.
Check what the API promises about duplicates, ordering, and concurrent updates before comparing.

For substantial investigations, prefer a [fresh agent](../../delegation/SKILL.md) when knowledge
of the implementation or a suspected defect could bias the design. Choose the assignment that
answers the question you have.

- **What should hold?** Start with a separate design assignment. Give the worker just the
  public interface, documentation, and relevant caller requirements.
  A small driver can expose operations and results. Check that it preserves
  relevant errors, ordering, and input choices.
  Ask the worker to use only those sources to propose properties, justify them, and describe
  a simple model or independent checks. Record the proposals first. When the investigation
  starts, share the implementation, existing tests, and known failures.
- **What did we miss?** Supply the implementation and contract, withholding the proposed tests.
  Ask which behaviors and input classes deserve tests. Compare the answer with the suite
  after the reviewer has formed an independent view.

Use a fresh context without the earlier discussion. State which sources the worker should use.
Check whether the proposed tests share a helper or assumption with the implementation.
If they do, find a case that distinguishes the plausible interpretations and check it against the contract.
If working alone, derive the checks directly and be clear about any prior knowledge that mattered.
Keep ordinary test changes local when a second opinion would add little.

## Try to disprove the property

Choose a time or case budget that fits the task.
Run a small sample and [inspect what reached the assertions](generating.md#check-what-the-generator-exercises).
Use implementation details to find inputs near cutoffs or to exercise a second implementation path.
Keep the expected answer grounded in the contract.

When a clean run is surprising, [check that the property can fail](../../mutation-testing/SKILL.md).
In a disposable copy, try a plausible mistake such as skipping an update to a cached value.
Isolate any side effects independently of the altered code.
Did the generator reach that state? Did the test observe the stale result?
A test that never asks for that value needs a different sequence.
A test that reads the value but checks only for success needs a stronger assertion.

If the inputs already exercise the relevant behavior, try a different way to check the result.
For pagination, agreement with a full read can hide an omission shared by both paths.
Compare with the records you inserted when you know which should be visible.
Stop when the requested question is answered, further runs add no useful evidence, or the budget
runs out. Describe any remaining gaps.

## Decide what to keep

[Investigate each failure](interpreting-failures.md) before reporting a defect.
For a confirmed bug, keep a small regression test when edits are in scope.
Prefer a benign case that exercises the same rule for a security fix.
Where safe, verify it fails on the original behavior and passes after any authorized fix.
Keep a generator when it protects a broader class of behavior at reasonable maintenance and runtime cost.
Leave one-off experiments and temporary dependencies out of the patch.
Follow the [regression criteria](../../coding-judgement/references/testing.md#design-useful-regression-tests)
for permanent tests. A testing request alone doesn't authorize fixes or external reports.
