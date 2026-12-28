---
name: contradiction-debugging
description: >-
  Investigate behavior that contradicts an invariant, a reported failure the code appears to rule
  out, or a historical failure left unexplained by repeated successful probes.
---

# Debug apparent contradictions

Find which premise fails before choosing a repair.
Start with the specific disputed event; expand to related events only when they distinguish explanations.
Investigation alone does not authorize fixes, live reloads, messages to agents, or external replays.

## State the contradiction precisely

Write the observation and the rule that appears to exclude it.
Identify the evidence for each, including its time, process or session, and observation point.
Use the original event or artifact when available; a summary can omit the distinction that matters.

Separate these claims:

- The implementation cannot produce this result under stated conditions.
- Those conditions held during the failing event.
- The observation accurately represents that result.

Each needs evidence.
An impossibility argument is conditional on its premises; an unlikely timing, fallback, or model
choice remains possible.
For nondeterministic systems, identical captured inputs need not produce identical outputs.
Do not infer a hidden input change solely from different outputs.

For example, a process logs an old configuration value although the file contains the new value.
That contradicts current-file loading only if this process loaded these bytes before that operation.
Inspect the process's loaded value and reload boundary before treating either the file or the log as wrong.

## Locate the first unsupported connection

Trace the disputed value from its source to the consumer that acted on it.
Mark transformations, persisted copies, caches, fallbacks, and exception handling along that path.
Check the executable and configuration actually used by the failing process when retained evidence permits it.
Current source and an installed version do not establish what a past process ran.
Attribute each decisive fact to the process, machine or namespace, resource, and time it describes, as relevant.
Do not use a guest installation, guest limit, or current file to rule out a failure in a different context.
When two cases behave differently, locate the first branch or boundary where their execution differs.

For every observation, ask what it can actually see:

- A stored transcript may precede runtime transformations.
- A debug hook may run before later hooks or serialization change the value.
- A rendered tool call may abbreviate an argument that differs in the raw record.
- An agent's quotation of its instructions is a report, not a capture of the request it received.

Preserve those reports as evidence without promoting them to direct observations or dismissing them as fabrication.
Read the producer and consumer around the suspected boundary, including failure paths.
Prefer a capture at the last observable boundary before consumption when intermediate observations disagree.
Verify that the observer covers the relevant event, field, and ordering before interpreting an empty
or successful capture.

## Choose a check that separates explanations

Keep a small set of competing mechanisms that fit the observed event.
Include an incorrect premise or measurement, as well as a system defect, when each is plausible here.
For each serious candidate, identify the cheapest observation that would contradict it.
Do not keep adding speculative candidates when one available check separates the leading explanations.
Before running the check, say which outcomes would distinguish the candidates.
Use [work-selection](../work-selection/SKILL.md) before another substantive diagnostic round.

For example, a stale cache hit and a worker still using an old configuration can both explain an
old value. Compare the same read on the same worker with its active configuration held fixed.
Verify whether the lookup that could have supplied each response hit or missed.
If only the hit serves the old value, the worker's configuration alone cannot explain the difference.
If the miss also serves the old value, a stale hit in that cache cannot explain that response.

Pair the input observation and resulting action from the same operation where possible.
A correct request in one operation and a bad action in another do not establish a correct-input/bad-action pair.
When the problem occurs in multiple sessions or processes, retain that scope instead of explaining
only the easiest instance.
Classify related defects separately unless evidence connects them to the disputed event.

When tests pass while the reported failure persists, identify what the tests replace, omit, or
assume at the disputed boundary.
Passing component tests do not establish that their composition works, and a test written around a
proposed fix does not by itself explain the incident.
Trace the failing operation before extending the fix.
For a possible security defect, start with
[existing evidence and benign checks](../coding-judgement/references/testing.md#verify-a-security-fix).
Avoid creating or running an exploit for local reproduction.
For other defects, reproduce the failure on the unchanged implementation when feasible.

Bound instrumentation by target, fields, event count or duration, and cleanup condition.
Collect the distinguishing data rather than entire transcripts or credentials by default.
Use disposable state for experiments; copied credentials can still rotate or invalidate a shared server-side grant.
Check authorization for the actor, target, mutation, and external destination before a live probe or replay.
Historical approval and another agent's permission do not grant new authority.

### Bisect where a change applies

If enabling a change everywhere reliably reproduces the failure and disabling it everywhere
makes it disappear, look for a way to toggle it by function, call site, or call stack.
Keep the rest of the setup fixed and try enabling the change in each half of the candidate locations.

- If one half reproduces the same failure, narrow that half.
- If neither half does but both together do, keep one half enabled while narrowing the other.
  Then keep the reduced set enabled while narrowing the first half.

Recheck the resulting combination.
If identical runs disagree, investigate that variation before trusting the split.
A set sufficient to reproduce the symptom tells you where to look for the cause.

In [Russ Cox's timer example](https://research.swtch.com/bisect), the code set a one-minute timeout,
so a change that made very short timers fire more reliably seemed irrelevant.
Bisecting by call stack pointed to test middleware that rewrote the one-minute timeout to 1 ns.

## Interpret replays without rewriting history

Distinguish an exact captured request from a reconstruction using historical messages and current machinery.
List differences that could change the disputed behavior: instructions, versions, state, branch,
context truncation, model, or serialization.
Use the actual consumer interface when practical; a substitute can test a different contract while appearing equivalent.
For agent requests, inspect the final instructions and proposed action together; quoting a path and
trying to read it test different behavior.

A successful current probe establishes that the tested path works now.
A successful reconstruction shows that the reconstructed conditions can succeed.
Neither establishes the original cause, proves the report false, or demonstrates a fix without
evidence of a relevant change.
A synthetic failure establishes a possible mechanism; check whether its triggering conditions existed in the incident.
Retain failed experiments and inspect their failures before replacing them with another setup.

## Finish at the strongest supported conclusion

Report the observed failure, eliminated explanations with their scope, and what evidence would distinguish
the remaining explanations.
Put the limit in the conclusion itself. A verified miss rules out a hit in that cache for that
request. It leaves other caches and the original incident open.
For a complicated investigation, organize the explanation around the checks that changed the
diagnosis. For each, give the prediction, observation, and conclusion it supports.
If the result fits both explanations, say what you learned and which question remains open.
Use explicit outcomes: reproduced cause, supported but unconfirmed mechanism, current success with
historical cause unresolved, or insufficient evidence.
When evidence contradicts an earlier diagnosis, withdraw the dependent claim and reassess the next action.
Do not replace it with another confident story merely because that story also fits.

If the original request, state, or timing is irrecoverable, stop trying to prove its contents from later success.
Report useful findings and the smallest capture needed on recurrence in the response.
Investigation alone grants no permission to change tickets. Respect read-only requests.
For TicGit, [verify the user-selected store](../ticgit/SKILL.md#find-the-existing-store)
before running `ti`. Even `ti list` can create a store. Never substitute a remote tracker.
If the user asked to track this task in TicGit, record relevant findings on its ticket.
Otherwise, make only the tracker changes the user specifies.
Remove temporary instrumentation and verify cleanup; do not leave a future capture armed without authorization.
Distinguish textual reasoning, observed behavior, and untested hypotheses in the handoff.
