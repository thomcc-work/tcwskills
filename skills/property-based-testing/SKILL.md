---
name: property-based-testing
description: >-
  Choose, write, review, or debug property-based tests. Use for broad input domains, interacting
  operations, parsers, round trips, normalization, validation, ordering, state machines,
  weak properties, and shrunk counterexamples.
---

# Property-based testing

When one rule covers more inputs or histories than you can usefully list, write a test
that generates cases and checks that rule.
Enumerate small, cheap domains. A table is enough when it covers the behavior clearly.
If a [fuzzer](../fuzzing/SKILL.md) already explores those inputs, consider checking the rule there.

## Start with what the caller can observe

Pick a consequential behavior within the requested scope, even if a simpler property
elsewhere would be easier to write.
What inputs can callers supply? What must they observe for each?
Derive the expected result from the contract, callers, or an independent way to check it.
For example, compare an incremental computation with rebuilding from scratch when both
must give the same answer.
If several results are valid, check what makes a result valid instead of insisting on one.

For an [exploratory investigation](references/exploration.md), derive the properties before
reading the implementation or tests when possible.
If you've already read or written the implementation, prefer a fresh agent for independent design
when that knowledge could bias a substantial investigation.
Give that agent only the public interface, documentation, and caller requirements.
Withhold the implementation, tests, and suspected failures until the agent records its proposed properties.
Then use implementation details to choose inputs likely to exercise different behavior.

Inspect the relevant tests and how the project runs them.
Use the project's property-testing library if it has one.
Otherwise, write bounded checks with ordinary assertions where practical.
If a new PBT library would help, ask once before adding it and explain what it would enable.
Continue with existing tools if the user declines.
See [library choices by language](references/libraries.md) when relevant.
Review-only work grants no permission to edit code or expand the investigation to unrelated APIs.

## Choose what to check

| Property | Check | Where it applies |
|---|---|---|
| Round trip | `decode(encode(x)) == x` | Lossless serialization and conversion |
| Agreement | `new(x) == reference(x)` | Equivalent algorithms or implementations |
| Idempotence | `f(f(x)) == f(x)` | Normalization, formatting, sorting |
| Invariant | Total stays constant across transfers | Accounting, state transitions |
| Result check | Output is sorted and preserves multiplicities | Sorting with duplicate values |
| Metamorphic relation | Repartitioning the same bytes preserves the result | Chunk-independent streams |
| Commutativity | `f(a, b) == f(b, a)` | Set union |
| Associativity | `f(f(a, b), c) == f(a, f(b, c))` | Concatenation |
| Identity | `f(x, e) == x` | Operations with a neutral element |

Ask which wrong answers would still pass.
Two implementations can share the same faulty helper or interpretation of a boundary.
An encoder and decoder can agree on the wrong format.
An idempotent normalizer can return a constant.
Add a check against an independent consumer, a known result, or another required property.
For invalid inputs, check the promised rejection and any state the caller must still be able to use.

If the behavior is hard to observe, look for a [smaller way to expose it](references/refactoring.md).
Ask before changing production code just to make testing easier.
Avoid adding a library or restructuring code solely to check for crashes.

## Generate cases and check the test

Follow the project's [testing guidance](../coding-judgement/references/testing.md) for isolation,
regression evidence, and how to run any tests you keep through the project's test command.
Before running cases that change state, verify that writes go to disposable files or services.
Check destinations inherited from the environment too.

- When earlier operations matter, [model the state and generate histories](references/stateful-testing.md).
- For individual inputs and the arguments to each operation, [design and tune the generator](references/generating.md).
  Inspect the cases that reached each assertion. A passing count can hide a missing input class.
- If you doubt the property would catch a plausible mistake, try
  [mutation testing](../mutation-testing/SKILL.md) in a disposable copy.
  Isolate side effects independently of the altered code.
  Check whether this property detects the mistake even if another test already does.
- If a failure suggests a security defect, prefer
  [benign checks](../coding-judgement/references/testing.md#verify-a-security-fix).
  Avoid replaying or reducing an exploit just to confirm the failure.
- For other failures, save the concrete input or history and the replay settings.
  Reduce it while preserving the same failure, then [check what went wrong](references/interpreting-failures.md).
- When reviewing tests or finishing your own, use the [review checklist](references/reviewing.md).
  Run the tests you wrote. Report what they exercised, any failures, and limits on the result.

[Sources and licenses](README.md)
