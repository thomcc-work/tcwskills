---
name: completion-audit
description: >-
  Check substantial changes you've made against the request and acceptance criteria, before
  or after committing. Also use for explicit completion audits or when a substantial
  investigation needs a verdict beyond listing findings.
---

# Completion audit

## Does the investigation answer the question?

For an investigation that needs a verdict, compare the question asked with the question the
evidence answers.
An exhaustive comparison can tell you which outputs differ from a reference.
If the user asked which outputs are wrong, check the rules that distinguish errors from valid
differences. If you cannot decide, lead with what remains unresolved.
If the user asked only for the differences, the comparison already answers the question.

For findings alone, stop here. The rest of this procedure audits completed changes.

## When to audit a change

Check whether the completed change fulfills the original request, using evidence from the result.
Run the full procedure after the owned edits are complete.
Before then, use the original request and governing specification only to identify the evidence the
eventual audit needs.

Use the full audit for changes such as a multi-component refactor or persisted-data migration.
A documented keybinding change needs a diff review and native config validation, not this workflow.
In either case, report what was checked and leave unavailable runtime evidence explicit.

## Read first

Read the original request, acceptance criteria, and any governing specification or design.
Discover and follow the repository's guidance for review thresholds, testing, code and documentation
style, generated files, migrations, and issue completion.

Use [Evidence standards](references/review-evidence.md) to interpret every check; consulting them
before completion does not start this procedure.

## 1. Fix the audit scope

Identify the owned change, explicit requirements, acceptance criteria, and protected unrelated work.
Use the requested commits, revision range, or uncommitted diff.
State the exact revisions and any working changes included.
Use the acceptance cases established before implementation; if none exist, derive them from the
governing request.
Fix the scope, including required independent review.
Hypothetical edge cases add no obligations.

## 2. Connect requirements to evidence

Connect every requirement to concrete evidence from the final result.
Build an acceptance matrix from the governing request, issue, or requirements.
For work with an agreed specification, use its requirements and design commitments, checking the
original request for unexplained omissions.
Approved exclusions and non-goals remain valid.
Include each named input mode, option combination, and explicitly named exception.

For each row, record the requirement, mode or condition, expected observable behavior, evidence
command or artifact, and result.
Use the final files, focused tests, native parsers or linters, generated-artifact checks, and
applicable migration or compatibility checks.
Add rows only for governing requirements or reproduced failures of them; possible behavior
differences alone add no cases.
Test every applicable row or record why a row is inapplicable.
Treat a missing row as missing evidence.

For changes crossing processes or permission boundaries, include the assembled runtime path and a
forbidden effect in the matrix.
Test at the enforced boundary.
Apply the [evidence standards](references/review-evidence.md) to every result.

## 3. Check that implementation and tests preserve the requirements

Compare the governing acceptance text with the implementation, tests, and any completion record or
specification.
For work with agreed requirements, report where a later artifact narrows them without an approved
exclusion or non-goal.

### Inspect changed tests and comparisons

If the diff changes tests, fixtures, snapshots, skiplists, or comparison logic, inspect the decisive
assertions and setup, not test names or aggregate counts.
Identify behavior that now passes but previously failed, and required paths or cases no longer
exercised.
Justify each relaxation against the governing requirements; changed expectations alone do not
establish correctness.
For comparisons against a reference, trace final expectations to that reference or an authorized
divergence.
Formatting normalization must not hide changed values, missing errors, or excluded cases.

For important exact-value expectations in changed tests, identify the requirement that fixes the
expected value.
Check the regression and valid-change evidence required by [Testing](../coding-judgement/references/testing.md);
passing tests or matching current output are insufficient.
Flag expectations that freeze configuration or dependency internals without a contractual reason.

### Check what the tests exercise

- Check whether examples miss required input classes, combinations, or sequences.
  Where they do, consider a [property test](../property-based-testing/SKILL.md) or an existing
  [fuzz target](../fuzzing/SKILL.md). Identify the behavior left unchecked in any finding.
  Neither technique is required by default. Review alone doesn't authorize edits.
- For decisions involving several conditions, check the condition-matrix evidence required by
  [Testing](../coding-judgement/references/testing.md), including omitted conditions, masking by other conditions,
  and justified interactions.
- For generated tests, compare the intended cases with those that reached the assertions.
  Could the checks distinguish a plausible wrong result? Can a failure be replayed?
  For fuzzing, distinguish a corpus replay from a run that explored new inputs.
  If the target changed, check what its saved inputs now exercise.
- Check [test isolation](../coding-judgement/references/testing.md#isolate-and-register-tests)
  for both temporary experiments and maintained tests.
  Verify that the project's test command runs the tests it keeps, including documented opt-in modes.
  Confirm tests leave authoritative source and live state unchanged unless explicitly authorized.
  Distinguish prerequisites and skips from executed passing cases.

### Check the cause of a demonstrated failure

Check that the implementation fixes the failure rather than its symptom.
For bugs that escaped passing tests, check the diagnosis of that testing gap and the correction to
the test model required by [Testing](../coding-judgement/references/testing.md), not only the added regression
example.
Reopen the selected design only for a reproduced acceptance failure.
Record optional alternatives without implementing them.

## 4. Check remaining paths and effects

Within the fixed scope, search for likely loose ends: stale names and paths, old representations,
duplicate implementations, bypass paths, temporary probes, unhandled lifecycle states, and
documentation that still describes the prior behavior.

When the change adds or retains runtime resources, compare their counts and connections before and
after.
Include every relevant capability combination and each process, container, network, daemon, cache,
store, or component responsible for a resource's lifetime.
Check whether overlapping capabilities duplicate resources with the same trust, connectivity, or
lifecycle role.
For each existing resource owner rejected as unsuitable, require a concrete requirement it cannot
meet.
A resource being conditional is not by itself a reason to reject it.

Challenge applicable boundaries with the cheapest realistic cases needed by the acceptance matrix.
This list supplies candidates, not mandatory cases for every audit:

- duplicate identical inputs and multiple selected objects or refs;
- equal, aliased, symlinked, ancestor, and descendant paths;
- interruption or timeout before and after each effect or publication transition;
- successful mutation followed by failed optional presentation;
- stale selection changed before mutation;
- ambient checkout, configuration, platform, or provider differing from the selected object;
- execution of the produced native artifact when compilation or JVM tests cannot establish runtime
  reachability.

## 5. Resolve findings and finish

Only under existing implementation or repair authorization, fix in-scope failures, rerun affected
checks, and inspect the resulting complete diff.
Otherwise report findings without mutation.

Apply the repository's review threshold.
Request independent review when the change is broad, cross-boundary, security-sensitive,
destructive, or otherwise requires authority beyond self-review.
After the initial audit and required independent review, check corrections only: rerun failed checks
and checks for changed code or boundaries.
Do not restart the audit or search unchanged boundaries for hypotheses; a second broad audit
requires user approval.

When scoped checks pass, report completion or external blockers and stop.
Reopen only for a reproduced governing-requirement failure or authorized scope change.
Do not claim completion without evidence for every requirement; unrelated baseline failures and
unverified requirements are not successes.

## Reporting

Report one line per requirement or applicable review area: pass with concrete evidence, or fail with
what remains.
Cite file paths, command output, issue criteria, or specification sections; do not report only that
the work "looks good."

If a failure is outside the owned slice, name it as unrelated and leave the protected files alone.
