---
name: audit-spec-against-impl
description: >-
  Check a spec against code and tests in both directions, or recover a descriptive spec or
  business rules from code. Report findings by default. Edit the spec or file tickets only on request.
---

# Audit specification against implementation

Use [evidence standards](../completion-audit/references/review-evidence.md) to support findings and state what each
check establishes.

## Choose the requested task

For a conformance audit, compare what the project requires with what its code and tests do.
Return findings and recommended actions in the response.

When asked to recover an interface or business rules from code, or to characterize behavior
for a rewrite, follow [Recover a descriptive specification](references/behavior-characterization.md).
This can cover an area whose specification is missing or incomplete. Return the observed behavior
and any defects. Write maintained documentation or file tickets only when asked.
If the request includes both tasks, distinguish behaviors the code exhibits from requirements it violates.

## Establish the scope of a conformance audit

Read repository instructions and contributor documentation to find the specification entry point,
subsystem ownership, and validation rules.

### Identify the specification

Find the current normative specification through repository guidance, documentation links, and
relevant files.
Distinguish it from obsolete design snapshots.
If its authority or scope is unclear, ask before treating it as a requirement.

### Choose bounded or whole-spec scope

Start with files, sections, symbols, tests, commands, or revisions named by the request.
For a named revision, inspect its changes first.
If it changes the specification, use those changed requirements to audit the current tree.
For TicGit, [verify the user-selected store](../ticgit/SKILL.md#find-the-existing-store)
before running `ti`. Even `ti list` can create a store.
Only when the request gives no narrower scope, audit the current specification using [Whole-spec
audit](references/whole-spec-audit.md).
Use the current specification and available issue history to distinguish new findings from
known gaps.

An audit alone authorizes neither specification edits nor tracker changes.
When asked to reconcile the specification, edit it within the requested scope.
Filing new tickets requires an explicit request identifying the destination and scope.
Do not implement fixes as part of this skill.

## Audit

1. Read the relevant specification, the code responsible for its requirements, and its tests end to
   end.
   Follow calls across libraries and output boundaries.
   For the full specification, use the temporary coverage ledger in the whole-spec procedure;
   status-marker searches do not establish coverage.
2. Find declarations such as "design only" and "partially implemented" and verify that each remains
   current.
3. For every candidate finding, identify the normative statement and the code that produces the
   behavior.
   Follow later adapters that mask or transform it, and tests asserting current or superseded
   behavior.
   When the finding depends on something being absent, gather evidence across the repository.
4. Classify only confirmed divergences.
   Defer suspicions without enough implementation or test evidence to establish a divergence.
   Establish intent from project decisions or other authoritative evidence; implementation alone
   does not prove the specification is wrong.
5. Resolve authorized findings as described below; otherwise report proposed actions.

Useful signals include normative "must"/"shall" language, enumerated options, diagnostic contracts,
executable examples, TODO/FIXME markers, and tests asserting behavior that contradicts the
specification.

## Classify findings

- missing feature: no implementation path satisfies the requirement.
- partial implementation: only some required branches, contexts, or boundaries exist.
- undocumented behavior: intentional public behavior lacks a specification contract.
- spec lag: implementation is intentionally ahead of the prose.
- obsolete spec: authoritative text describes behavior that should no longer exist.

Report each finding as:

```text
[TYPE] Short description
  Spec: <file>:<line or stable label> - requirement
  Impl: <owner>:<line> - actual behavior
  Tests: <owner>:<line> - current contract, if any
  Impact: correctness | compatibility | diagnostics | documentation | cleanup
  Action: fix implementation | update spec | open issue | already tracked (<ID>) | defer
```

## Resolve divergences

When edits are authorized, update the specification for confirmed spec lag, obsolete spec, and
undocumented intentional behavior.
Run its required validation.
Do not file an issue merely to track an authorized specification edit.

For a read-only audit, return findings without changing tickets.
Verify the tracker and project before making changes.
If the user asked to track this task in TicGit, use its ticket to record gaps that affect the task.
File separate issues only when requested.
For external trackers, keep internal details out of searches, reports, and attachments.
If the destination is unclear or unavailable, return the findings and explain what remains unfiled.
Do not initialize a store, substitute a remote tracker, or maintain a parallel list in the repository.
Search related open and recently closed issues first: a new specification may supersede a closed
issue's contract without duplicating it.
Group issues around work that one owner can implement and check independently, not by the number of
specification statements.
Combine requirements needing the same runtime change; separate representation, diagnostics, and
policy when each can land and verify independently.
Include the normative requirement, observed behavior, evidence, impact, and acceptance condition in
each issue.
Read back filed issues to verify their IDs, bodies, and required labels.

Report what you checked, confirmed findings, relevant existing issues, any specification edits,
and unresolved questions.
If the user requested filing, distinguish verified ticket IDs and titles from unfiled findings.
Identify excluded, skipped, and unexamined areas and unavailable validation.
A bounded audit does not establish conformance across the whole runtime.
