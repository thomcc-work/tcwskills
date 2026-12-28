---
name: coding-judgement
description: >-
  Use when designing, changing, or reviewing code, configuration, or tests, including routine
  fixes, refactors, caller contracts, and helper documentation during implementation. Skip
  prose-only edits to comments or docstrings.
---

# Coding judgement

Read the surrounding code before drawing conclusions from search matches.
Use the project's vocabulary and idioms. Check the current API before copying an older call site.
For a behavior change, trace one input from its source to the caller that uses the result.
Use names, representations, and control flow that help a reader follow the same path.
If you cannot explain why the steps together produce the required behavior, investigate even when ordinary tests pass.
When behavior or the path through the code changes,
check [which documentation needs updating](../holistic-writing/references/documentation-placement.md#documentation).

## Read the call site

What would someone who knows the project but hasn't seen the prompt expect this call to do?
Choose a verb that matches what the function does.
`page.is_dirty()` reports state, `page.needs_flush()` applies a policy, and `page.mark_dirty()`
changes state.
Use the same verb for variants of one operation and name what varies.
If only one lookup can load a missing page from disk,
`pages.get_cached(key)` and `pages.get_or_load(key)` tell the caller which one.

Make destructive effects obvious in function and command names.
Does `cleanup()` delete every snapshot or only expired ones?
`delete_all_snapshots()` and `delete_expired_snapshots()` make the scope clear.

Try reading past a helper without opening it. Can you tell what the next line can rely on?
If the name is hard to choose, describe the operation in one sentence.
You may be trying to name two unrelated jobs or a step that reads more clearly in its caller.
In a review, explain what a reader could miss. Leave equally clear alternatives alone.

Keep existing jokes in names and comments unless the change makes them irrelevant.
If the reader needs an explanation, give it in plain language alongside the joke.

## Choose the smallest sufficient change

Establish what the caller needs and which existing behavior it relies on. Recommend the simplest change that
meets those requirements and preserves the necessary checks. Treat a mechanism the user suggests as a candidate
unless they require it. When unsure whether a simpler change suffices, run the smallest check that would settle
that question. For a workflow change,
[compare the whole task](references/change-with-evidence.md#trace-a-proposed-change-through-actual-use).
If an implementation choice changes what someone must do by hand,
[walk through that work](../ux-design/SKILL.md#work-through-the-task) while the choice is still open.

For a bug fix, trace the reported failure to the code responsible for the broken behavior.
Check which other callers and entry points can encounter the same defect.
If they rely on the same rule, fix it where that rule belongs and verify the affected paths.
A caller with a different contract may need a different result.

When reviewing a proposed guarantee, ask who needs it and why.
Before recommending additional machinery to make a guarantee hold, check whether the requirements
call for that guarantee in the first place.

Routine edits with an established shape need no separate design workflow. Keep readability improvements within
the requested work. For a deliberate readability pass, use [Refactor for clarity](../refactor-for-clarity/SKILL.md).

### Change authoritative sources

Change the source that produces generated files, installed package checkouts, caches, staged configuration, or
build outputs. Regenerate them through the project's normal mechanism. If the source is external or unavailable,
propose an upstream change, fork, or intentional vendoring. Verify the user intends work outside the active
repository before editing there.

If a running program loads code directly from the checkout, edits can take effect immediately.
[Test a disposable copy](references/code-structure.md#compatibility) with the versions and settings
still in use before editing the live code.
Create and test new helpers before switching live callers to them.

## Choose the relevant topics

A local variable rename needs only the guidance above and ordinary verification. A fallback for a configuration
value may need two checks. What counts as a missing value? Which failures permit using a default?

- [Language boundaries](references/language-boundaries.md) covers parsing, hand scanning, Unicode,
  localization, encoding, generated source, shell scripts, and arguments another program interprets.
- [Data and effects](references/data-and-effects.md) covers shared records, options and defaults, schemas,
  equality, cache invalidation, and which component can access the environment or change state. Use it to follow
  permissions across trust boundaries and to check what must be validated before anything changes.
- [Failures and recovery](references/failures-and-recovery.md) covers assertions, catching errors,
  partial results, equivalent fallbacks, cleanup, retries, and interrupted operations.
- [Diagnostic design](references/diagnostic-design.md) covers user-facing errors, source labels, and suggested
  repairs, including when a tool can safely apply one.
- For log messages, check
  [what the operator can learn](../observability-instrumentation/SKILL.md#write-log-messages).
- [CLI design](references/cli-design.md) covers commands, arguments, defaults, help, output, noninteractive use,
  and forwarding arguments through a wrapper.
- [Code structure](references/code-structure.md) covers function names and arguments, constructors,
  control flow, helpers, macros, modules, file organization, and comments.
  Use it for changes to public interfaces, resource ownership, and failures between components.
- [Runtime behavior](references/runtime-behavior.md) covers traversal, growing worklists, numerical
  bounds, clocks and measurements, concurrency, cancellation, optimization, caching, and restrictions
  on what code can do in a given execution context.
- [Use a library](../use-a-library/SKILL.md) helps find existing solutions before implementing nontrivial logic
  such as parsing, directory traversal, date handling, or retry and backoff.
- [Architecture design](../architecture-design/SKILL.md) covers unsettled subsystem responsibilities and contracts,
  including whether splitting a component would justify its cost.

## Test strategy

For tests and probes that change state, check where they'll write, including destinations set by
inherited environment variables.
Use disposable files and services unless a change to real state is both necessary and explicitly authorized.

For a possible security defect, [check the required behavior](references/testing.md#verify-a-security-fix)
without constructing or running an exploit just to reproduce it.
Prefer benign test cases where practical.

When choosing how to test a change, identify a plausible wrong result and an input that would reveal it.
If one rule covers many inputs or interacting operations, prefer a bounded
[property test](../property-based-testing/SKILL.md) over a long list of examples.
For independent property design, start with just the public interface, documentation, and
caller requirements.
If you've already seen the implementation or tests, consider a fresh context for that step.

If the project has a relevant [fuzz target](../fuzzing/SKILL.md), check whether it reaches
the changed behavior and can detect wrong results.
If you run it, direct new cases and failure artifacts to a disposable directory.
Copy the seed corpus first if the runner can modify it.

If a change affects an existing [formal proof or model](../formal-verification/SKILL.md),
check whether it still covers the changed behavior.

If a bug slipped past the suite or you're adding or refactoring substantial tests, consider
[mutation testing](../mutation-testing/SKILL.md) to check which mistakes the tests catch.
Use a disposable copy and keep real data out of reach even if the altered code writes to the wrong place.

Use [Testing with evidence](references/testing.md) to choose the test, establish the expected result,
and check new or changed tests.
Run them, investigate failures against the requirement, and rerun after repairs.
When reviewing a system and its tests, start with the
[review guidance](references/testing.md#review-a-system-and-its-tests).
