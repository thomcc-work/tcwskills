---
name: observability-instrumentation
license: MIT
description: >-
  Add or review logging, metrics, tracing, and alerts. Use when making runtime behavior
  inspectable or checking whether existing telemetry answers operators' questions.
---

# Observability and instrumentation

Start with the operator's question. Do they need to know whether a job failed, why it failed,
how often it fails, or where a request stalled? For a review, report what the operator can find
and where evidence is missing.

## Choose signals from questions

Trace one operation from where it runs to where the operator would look.
Try the log query, metric or dashboard, or trace viewer that should answer the question.
Reuse the project's existing logging, metrics, tracing, alerting, and collection paths where they fit.
If the question requires a new dependency, use [dependency review](../dependency-review/SKILL.md).

A single-process batch job may only need to log completion or failure, a reason, and enough information
to find the run. Metrics can show rates and distributions across runs. If a request crosses services and
the logs cannot locate a stall, passing trace context across those services and recording a span for each
hop can reveal the delay. Check that the operator can retrieve the resulting trace.
For messages shown directly to someone running a command, see
[CLI output](../coding-judgement/references/cli-design.md#human-output-and-automation).

## Write log messages

Describe what happened to the operation the reader cares about.
If a backup failed, lead with the failed backup and its cause.
"Recorded job failure" only tells the reader that the bookkeeping worked.
Include the job ID when it helps connect attempts. For repeated waits, include elapsed time
so a reader who sees one line can tell how long the job has been waiting.

Choose the level using the project's conventions and the consequence for the operator.
A failed attempt followed by a successful retry may belong in a trace.
If a replica is still unavailable, report that degradation separately from the successful request.
Check that the final status agrees with what actually completed.

## Decide how much detail to keep

Suppose a linter finds the same violation in two files. To track the volume of violations by category,
count them under a small, known set of category labels. Adding a series for every source location costs
storage and still gives the same totals.

Now fix one file and introduce the same violation in a third. The total stays the same.
A policy that forbids new violations needs to distinguish which files contain them.
An operator looking for the file to repair may already have its location in the diagnostic.
Otherwise, put that detail in a suitably protected log or trace. Keep filenames out of metric labels,
where every new filename creates another series.
See [how the comparison depends on the observer](../coding-judgement/references/data-and-effects.md#equal-for-which-observer).

## Design the signals

- Choose fields that answer the question. Use existing conventions and stable event names where useful.
  Collect only the data you need. Exclude secrets and redact sensitive values before emission,
  including on error paths.
- Keep metric label values within small, known sets, such as route templates or status classes.
  Raw URLs, IDs, and free-form errors can create an unbounded number of series.
- Choose sampling, retention, and volume with the investigation in mind. A sample can miss the incident
  someone needs to inspect. A log that expires before anyone investigates is of little use.
  Account for privacy, cost, and runtime overhead.
- Add an alert when someone can act on it. Choose a threshold, duration, severity, recipient, and owner
  appropriate to the service. Include a usable first response or runbook. A service failure can warrant a
  page. A resource warning is useful if it gives someone time to prevent the failure.

## Verify what the operator receives

Exercise representative success and failure paths. Use a disposable, authorized environment for induced
failures and alert delivery. Testing against a shared service, real alert destination, or user data
requires permission for that specific effect.

Inspect the actual output for correct fields, redaction, and bounded metric labels. Follow one trace
across the relevant services or inspect the actual metric series and values. For a new or changed alert,
trigger the condition and verify that the intended test recipient receives it and can access the response
instructions.

Report any question still unanswered, including limits from sampling, retention, or a delivery check
you could not safely run. Identify who will maintain a recurring alert when that affects its operation.

## Attribution

Adapted from `observability-instrumentation` in `@blackbelt-technology/pi-dashboard-eng-disciplines`, itself derived from Addy Osmani's `agent-skills/skills/observability-and-instrumentation`.
See [LICENSE](LICENSE) for the upstream copyright and MIT terms.
