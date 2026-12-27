# Change with evidence

Use this guidance when a design or implementation choice changes what the user can do or must maintain.
[Coding judgement](../SKILL.md) covers the implementation and review of code, config, and tests.

## Decision authority

Establish the user's intended outcome and the trade-offs that could change the approach.
Use available conversation and project records first.
If material context is missing, state your best understanding and ask focused questions.
Continue any investigation that can proceed without the answer.

Before selecting an approach that adds workflow obligations, host prerequisites, maintenance burdens,
or platform limits beyond existing authorization, explain the required outcome, mechanism, costs,
and relevant alternatives, and ask the user to settle the trade-off.
An implementation request does not approve every added obligation, and an agent-authored specification
does not establish approval of its choices.
Make routine choices within the authorized task.

### Changes to scope

Check what the user authorized before changing behavior, ownership, or a guarantee callers depend on.
If repository evidence contradicts the request or its premise, pause dependent edits,
explain the contradiction, and ask which behavior or environment the user means.
Do not resolve it by assuming stale deployment, mistaken wording, or a different scope.
State material assumptions and act on routine choices within the established boundary.
Ask before expanding scope or taking a destructive or irreversible action that the user has not authorized.

### Trace a proposed change through actual use

Follow one thing the user does from the input they have to the result they can use.
Compare the whole job with how they do it today, including preparation and cleanup.
An importer might run twice as fast, yet take longer to use if the user now has to convert every file by hand.
A benchmark starting with converted files would miss that cost.
Use the same operation to evaluate the proposal, rollout, and result.
If it exposes a loss, explain it and reconsider the approach before doing more work that depends on it,
even if the user previously approved the approach.

## Compatibility

Identify which callers, stored data, or independently deployed components depend on the existing behavior.
The [compatibility guide](code-structure.md#compatibility) also covers testing new code against software
that is already running.

## Justify new mechanisms

Before proposing a new runtime resource, check whether something with the right access, permissions, and
lifetime can already do the job. Explain which requirement rules out each plausible alternative.
[Justifying new mechanisms](code-structure.md#justify-new-mechanisms) works through when two features
can share a connection and when they need separate ones.

## Design choices

Use [coding judgement](../SKILL.md#choose-the-smallest-sufficient-change) to compare
implementations. For decisions that need a closer look:

- [Data and effects](data-and-effects.md) covers how to represent shared data, validate it, and keep
  a single source for each decision.
- [Code structure](code-structure.md) covers caller guarantees, compatible changes, structural refactors,
  and resource ownership.
- [Language boundaries](language-boundaries.md) covers input recognition, generated output, and where to
  reuse an existing parser.
- [Runtime behavior](runtime-behavior.md) covers numerical calculations, caches, resource bounds,
  and restricted execution.
- [Failures and recovery](failures-and-recovery.md#substitute-only-equivalent-behavior) covers substitutes
  for unavailable mechanisms and their effects on callers.
- [CLI output](cli-design.md#human-output-and-automation) and
  [diagnostic design](diagnostic-design.md) cover what callers see.
- [Testing with evidence](testing.md) covers test design, execution, and review.
