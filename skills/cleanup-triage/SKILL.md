---
name: cleanup-triage
description: >-
  Find and prioritize cleanup tasks, plan a cleanup roadmap, or refine cleanup issues.
  Return recommendations without editing code or filing tickets unless asked.
---

# Cleanup triage

For post-change polish or test-only review, use the repository's corresponding guidance when
available.

## Read first

Discover and follow the repository's guidance for issue tracking, code style, architecture, testing,
generated files, and subsystem ownership.
Do not assume a particular tracker or repository layout.

## 1. Establish scope

- Inspect the working tree with the repository's version-control tool first.
- Preserve existing working changes.
  Triage alone does not authorize cleanup edits or tracker changes.
- Use available search, inventory, and repository-maintenance tools.
  Avoid full test runs unless a cleanup needs validation.
- Check related work when available. For TicGit,
  [verify the user-selected store](../ticgit/SKILL.md#find-the-existing-store)
  before running `ti`. Even `ti list` can create a store.
  Keep internal project details out of searches and drafts for external trackers.

## 2. Inspect by cleanup category

Look for actionable findings in this order:

- Checks and ownership: who maintains generated files, gaps in linting and other checks, public API
  metadata, compatibility paths, and information recorded with issues and tests.
- Shared state and lifecycle: implicit context, process-wide mutable state, hidden lifecycle state,
  concurrency handoffs, filesystem policy, and resource loading.
- Large modules: files mixing responsibilities that change independently, such as parsing,
  validation, effects, presentation, diagnostics, compatibility, and API exposure.
- Test maintainability: very large test files, repeated global patching or mock setup, access to
  private implementation details, brittle string assertions, and missing records of what a test
  needs to run.
- Generated files and development tools: generated artifacts, script layout, local build artifacts
  in directories that look like source trees, and ownership of editor and tooling assets.
- Preparing code for reuse: standalone-library candidates, integration hooks, dependency direction,
  and independently testable entrypoints.

Prefer concrete evidence: paths, line counts, repeated patterns, docs/specs, or revealing commands.

## 3. Describe concrete cleanup tasks

Return a prioritized list in the response.
For each task:

- Identify the problem and the files or patterns that demonstrate it.
- Explain how it conflicts with a project requirement or design decision.
- Describe a change small enough to finish without a broad rewrite and how to verify it.
- Reference related work without duplicating it.

Avoid:

- vague "clean up X" tickets;
- speculative rename/style tickets;
- broad tickets overlapping extraction epics;
- expanding the list after findings become weak.

For read-only triage, return findings without changing tickets.
Verify the intended tracker, project and scope before making changes.
If the user asked to track this task in TicGit, use its ticket to record cleanup needed to finish the task.
File separate cleanup tickets only when the user asks.
Reuse matching issues within that scope.
If the selected store is unavailable, report what remains unfiled.
Do not initialize a store, switch to a remote tracker, or maintain a separate backlog automatically.
Read back each requested change and report verified IDs with titles.
If a write fails, check what was recorded before deciding whether to retry.

## 4. Report diminishing returns

Say cleanup is hitting diminishing returns when new findings are mostly:

- dependent on issues already filed;
- speculative without file-level evidence;
- naming/style preferences;
- likely churn unless tied to a feature or bug.

When that happens, stop mining and recommend sequencing:

1. Make changes safer.
2. Clarify boundaries.
3. Split heavy subsystems.
