---
name: formal-verification
description: >-
  Write, debug, or review formal specifications and proofs. Use for model checking, exploratory
  formal verification, and changes to code covered by a proof or formal model.
---

# Formal verification

Does the specification imply the guarantee a caller needs?
Does the implementation satisfy the specification?
Answer the questions in scope and say which remain open.
Review alone doesn't authorize edits.

## Choose what to establish

Identify the operation or protocol, the conditions under which it runs, and what a caller
must be able to observe afterward, including on failure.
Use the request, project requirements, and real callers to establish what matters.
If several outcomes are allowed, preserve that choice.

When knowledge of the implementation or proposed contract could bias a substantial investigation,
prefer a [fresh agent](../delegation/SKILL.md) to derive the properties.
Supply the public interface, requirements, and representative callers.
Get their account of what must hold and why before sharing the candidate specification or code.
If working alone, derive the expectations from those sources first where possible.

Follow the project's verification setup.
For an open-ended investigation, choose a consequential property and model just enough of
the system to answer the question.
Searching short histories may turn up a decisive counterexample.
If the user needs a checked proof, keep that obligation open until the checker accepts it.

## Test the specification

Sketch a short sequence of calls.
Try to prove what the caller needs at each step from the public contract alone.
Can it establish the preconditions for the next call from the guarantees of the previous one?
For a protocol, express the same expectation over a history of observable events.
Look for a wrong result that still satisfies every clause.

For example, suppose `push_back` preserves the order of existing node IDs and appends a
fresh node containing the supplied value.
A caller saves a handle to the first node, appends an item, then reads through that handle.
Can it prove it will still read the original value?
Swapping the values in two existing nodes would satisfy the stated contract.
That establishes a gap in what the client can prove, even if the code never swaps anything.
If callers rely on stable values, the contract needs to say that each previously live node keeps its value.
If the question was only about reachability, keep that narrower goal.

Check that the assumptions admit representative inputs and histories.
For a rule about recovery after a failed write, show that a write can fail and recovery can start.
Otherwise the rule can hold even if the model permits only successful writes.
For calls that must return, check that the contract allows at least one result for each valid input.
Contradictory postconditions can let a client prove anything after a call.

## Check what the proof covers

Define how the model represents the actual state and operations.
For example, if a proof tracks node IDs in a sequence, show that following the links from
the head visits exactly those IDs in order and then stops.
Updating the sequence alone tells you nothing about the links.

If the proof uses a separate model or a rewritten function, identify what connects it to the
shipping code and which differences could change the answer.
Treating a multi-step write as atomic rules out a crash between its steps.

To prove an invariant by induction, establish it initially and show that every allowed
transition preserves it.
Then show why it implies the promised behavior.
If the promise is that something eventually happens, account for what forces progress and
which scheduling or environmental assumptions it needs.

Run the project's checker when verifying a result or changing a proof, model, or covered code.
Confirm which properties, definitions, and build options were active and whether the run finished.
Follow dependencies through helper lemmas and library contracts to find assumptions, skipped
proofs, and functions whose contracts the checker trusts without checking their bodies.

## Diagnose a failed check

Find the first step the checker couldn't justify.
A timeout or an unproved assertion alone leaves the question open.
If the argument needs an intermediate fact, prove it separately and use it at that step.

Reduce a counterexample to the steps needed to explain it.
Check whether it starts in a reachable state and whether the implementation can take those steps.
Replay it against the code where possible before attributing a model failure to the implementation.
An induction step can fail in an unreachable state that satisfies a weak invariant.
In that case, strengthen the invariant and prove it from the initial state through every transition.

Compare any change to the contract or assumptions with the original obligation.
For each stronger precondition, identify the calls it excludes and
[check the restriction against the requirements](../spec-review/references/non-narrowing.md).
For a weaker guarantee, find out which new results it permits.
For a new assumption, identify who establishes it and where.
If the change leaves a requirement unproved, report the gap and keep the original obligation open.
Remove temporary assumptions and rerun the original check before claiming a fix.

## Report what the check established

Even after a clean run, say what was proved, which assumptions it depends on, and what remains open.
Identify the artifact and command needed to reproduce the result.
Distinguish a proof about a model from a proof that the implementation follows it.
For a bounded search, give the bounds and say whether the search exhausted them.
Limit the conclusion to the cases covered unless you can show why those cases suffice.
If the checker was unavailable, identify what you could establish by inspection.

Keep useful findings even when the proof remains unfinished.
Show the shortest clear counterexample, explain the invariant it suggests, or use it to
simplify the design.
When tests are in scope, turn a concrete failure into a regression test or check the rule over
[generated histories](../property-based-testing/references/stateful-testing.md).

For examples, see [IronSpec](https://www.usenix.org/conference/osdi24/presentation/goldweber)
on testing specifications and [Fewer Assumptions by Design](https://arxiv.org/abs/2609.34886)
on evaluating generated proofs.
