# Whole-spec audit

Use this procedure when the request covers the full current specification.
Use the [agreed specification and scope](../SKILL.md#establish-the-scope-of-a-conformance-audit).
Report findings in the response. Only edit the spec or change tickets when explicitly requested.

## Coverage ledger

Use a temporary ledger to track which specification files have been audited and what remains
unresolved.
Keep it outside tracked files; do not commit it as a second specification or ownership database.

1. Enumerate the full specification from its entry point, following local includes or links that
   define its normative scope.
   If no entry point exists, enumerate the normative documents in the selected specification
   directory and state exclusions.
2. Record one row per specification file.
3. For each row, inspect normative prose, the responsible code and tests, generated artifacts, and
   relevant open and recently closed issues when available.
4. Mark a row complete only after confirming its requirements or recording each divergence, existing
   issue, or deliberate deferral.
5. Compare the final ledger against the enumerated scope and require no missing, extra, or pending
   rows.

For each candidate divergence, retain:

- stable specification label or exact normative statement;
- the code that produces the behavior and any downstream adapters;
- tests for that code, including negative and failure-path evidence;
- repository-wide evidence when a finding depends on something being absent;
- duplicate search across available open and recently closed issues, or the reason it could
  not run;
- resulting specification edit, existing issue, new issue, proposed action, or explicit deferral.

Narrow searches locate owners; widen before claiming absence.
Inspect calls and the shape of returned data as it passes between components.
Finding no occurrence of a field across the repository cannot prove that an adapter forbids a value.

## Delegated audits

Give each worker an explicit file list and an exact temporary report path.
Workers may write scratch evidence and reports, but must not edit tracked files or mutate the issue
store.
The parent owns authorized specification edits, issue writes, deduplication, and ledger
reconciliation.

Require each worker to name its report path and provide one row recording the outcome for each assigned file:

- behavior verified at the relevant boundaries, with source, test, or reproduction evidence;
- confirmed divergences and proposed actions;
- deferred or unexamined requirements, code, and failure paths, with the reason and remaining check.

A finding or passing focused test does not establish whole-file coverage.
If a worker stops after a bounded investigation, explicitly defer the remaining scope rather than
leaving a row pending or calling it verified.

Reconcile reports against assigned file lists and merge their results into the ledger.
Carry deferrals forward unless further evidence resolves them.
A ledger that accounts for every file does not establish conformance across the whole runtime.

## Report the results

Separate gaps in the implementation from outdated or missing requirements.
If the user requested filing, report what was recorded in the selected tracker and what remains
unfiled. Never use another tracker as a fallback.
Use the project's existing requirement labels and implementation/test references where available; do
not introduce a new metadata system for the audit.
Do not commit dated matrices, issue inventories, command transcripts, or completion checklists.

Before completion:

- verify every enumerated file has a row recording its completed review or explicit deferrals;
- run format-specific validation and focused tests for the changed code or documents;
- read back filed issues and verify required labels;
- inspect the owned diff without disturbing unrelated work;
- report deferred and unexamined scope, unavailable tools, and checks not run.
