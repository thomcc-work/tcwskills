# Failures and recovery

Read when deciding what can fail, catching errors, choosing defaults or fallbacks, returning partial
results, cleaning up, retrying, publishing, making reruns safe, or recovering interrupted work.
For optional configuration, also check [absence semantics](data-and-effects.md#absence-is-not-falsehood).

## Decide what can fail

Before asserting that a case is impossible, find the code that rules it out.
An empty heap immediately after a successful push would violate an internal invariant.
An assertion can identify that invariant and expose a bug.
The fact that today's writer always emits a valid record gives a reader no such guarantee.
An old writer, a partial write, or corruption can leave bad data on disk.
Crashing on that record can make every restart fail in the same place.
Handle the error or return it with enough context to locate the record.

Choose error distinctions from the caller's next action.
If a caller can create a missing record but must stop on an unreadable one, preserve those
outcomes in a form it can branch on.
When both failures just need reporting, adding context to the existing error may be enough.

### Check where the operation can fail

Trace what the caller can observe before, during, and after the operation.
A subprocess can fail to start, time out, exit unsuccessfully, or exit successfully with unusable output.
Check how the runner reports each outcome and decide which ones allow a fallback before choosing what to catch.
Keep failures in later steps separate.

For example, a launcher can warn and continue without optional credentials if a helper times out.
If the launcher can't verify the helper's identity, it must stop before running the helper.

If a write times out, it may have succeeded without returning an acknowledgment.
[Check the resulting state before retrying](#partial-failure-and-recovery).

## Catch the specific failure

Handle the specific failure for which the fallback is valid.
Missing configuration may use a default; malformed configuration or permission denial must not silently become
"missing."
Use the narrowest exception type or structured error condition that represents that case and propagate unrelated
failures.
Use structured error fields, parser metadata, or diagnostics when available; do not parse human-readable messages to
recover those values.
When writing user-facing errors, follow [diagnostic design](diagnostic-design.md#state-the-known-failure) for naming
the violated rule and separating diagnosis from repair.

Prefer scoped resource cleanup or a `finally`-style construct over cleanup that runs only in a catch path.
Preserve the original failure if best-effort cleanup also fails, while reporting material cleanup status.
When suppressing a failure or using an exceptional mechanism, make the reason and preserved contract discoverable
beside the choice.
A comment cannot justify an unnecessarily broad catch or a clamp that hides invalid input.

## Substitute only equivalent behavior

When a requested or selected mechanism proves unavailable, compare the fallback with the required observable
behavior before implementing it.
State which guarantees it preserves, changes, or leaves unverified, including applicable precedence, persistence,
ownership, and failure behavior.
If the substitute changes a guarantee the user relies on, follow the [scope
rules](change-with-evidence.md#changes-to-scope).
Pause dependent implementation until that decision is resolved; continue independent investigation.
An equivalent implementation within the authorized behavior does not need renewed approval.

Suppose a tool normally reads a profile before applying the project's settings. Passing the profile's values
as command-line overrides may appear equivalent in a project with no settings of its own. Try a project that
sets a different value. If the override now wins, the fallback has changed which configuration takes effect.

## Partial failure and recovery

When a test simulates an interruption, distinguish its effects from other changes the test makes.
Check whether the system can reach the same state through its own writes, startup, or cleanup.
If reaching it takes another fault, check what the caller is promised in that case.
Detecting damage and stopping safely can be necessary even when automatic repair is optional.

If you skip a failed step, what can the caller still conclude?
A search can return matches from the files it read and identify a directory it couldn't open.
It cannot conclude that no file in the tree matches.
If the caller requires a complete answer, report failure. If partial answers are useful,
make incompleteness visible in the result. A warning in a log may never reach the caller.

A server can commit a write and lose the response. What can the caller learn about that write before retrying?
Document how to distinguish failure from an unknown outcome, which steps can safely run again, and who may clean up
or repair partial results.

### Callbacks without an error return

When a callback cannot return an error, trace how the caller learns of a failure and how the
active invocation stops. Setting a shared failure flag does neither by itself.

Suppose a query promises a complete answer.
A provider fails before it finds a match, sets a flag, and returns an empty collection.
If the query produces no rows, a runner that checks the flag only when it receives a row will
report success. It has turned a failed search into an apparently definitive empty result.

Check for failure even when no further row arrives, before publishing a complete answer.
Identify which results are tentative and which the caller can keep if the stream permits partial
results. Buffering can delay publication but cannot stop a callback.
Check which error, cancellation, or abort mechanisms the host supports and how they affect result
ordering and counts. Never assume it is safe to unwind through the host.

### Resume from the last completed step

Before adding rollback, compensation, or cleanup branches, ask whether each completed step can remain valid.
Ask whether persisted state can show the next unfinished step.
Prefer a workflow whose repeated invocation converges on the requested result.
Preserve completed effects that must survive or that you can't safely repeat.
For disposable intermediate results, compare starting over with the cost and risks of
[saving progress](../../architecture-design/references/simplicity-examples.md#resuming-an-interrupted-import).
When resuming, skip already-complete steps and continue unfinished work.
This is stronger than retrying every command.
A repeated effect is safe only when its identity and completion evidence prevent duplication, lost updates, or
publishing incomplete state.

For example, a filesystem migration can record the source and its migration-specific staging destination.
It can synchronize the same destination with the source on each run, then rename the source to a retained recovery path.
It compares the stable source and destination before publishing a symlink.
Before the rename, a rerun synchronizes from the recorded source.
After the rename, the retained path and migration record identify which synchronization must finish.
Once comparison succeeds and the symlink names that destination, a rerun observes completion and stops.
Each state has one forward action; none requires reconstructing the previous layout.

Use rollback when completed effects cannot safely remain.
Use it when the contract promises unchanged protected state and restoration has an authoritative source.
When no durable observation distinguishes completion from an unknown outcome, reconcile first.
Use an authoritative read, status query, or explicit human decision.
Neither retry nor rollback is safe merely because the outcome is unknown.
Do not add rollback merely because a multi-step operation can fail.
When roll-forward is selected, keep recovery evidence until the final state is independently usable.
Explicit cleanup must no longer be able to destroy the only complete copy.

For queued work, locate each occurrence's recoverable payload through selection, processing, persistence, and handoff.
Include selected-but-uncommitted batches and failure between transfer and notification.
Preserve the payload until commit, transfer, or explicit consumption/discard; an error report is not a discard.

For reconstruction, follow required distinctions through serialization and restoration.
Rebuilding titles and bodies can reset comment dates or omit relationships despite successful import and matching
counts.
Compare supported recovery with reconstruction through a narrower model.
Verify restoration without the original store or caches supplying missing data.
An intentionally lossy import need preserve only what its contract promises, not byte identity.

## Diagnosability

Identify who must understand an unsuccessful operation and their safe next action.
Check that whoever can retry or repair the operation can see what it changed. Keep sensitive data out of those reports.
Distinguish pending work, failure, committed effects, and unknown outcomes so "request failed" cannot imply that
repeating an effect is safe.
Use existing errors, status queries, or records when sufficient.

Read the error as the caller will see it. Opening a file and reading its header can fail with the
same underlying error. Name the operation that failed so the reader can tell which one it was.
Keep the cause available to the reporter. If it already prints the chain, leave the cause's text
out of the wrapper's message.

When presenting these outcomes in a command-line interface, follow [CLI output
guidance](cli-design.md#human-output-and-automation).
