---
name: spec-review
description: >-
  Review a specification against its own statements and governing requirements. Check consistency,
  traceability, unsupported restrictions, and completeness for its stage. Use
  audit-spec-against-impl to compare it with code.
---

# Specification review

Use [evidence standards](../completion-audit/references/review-evidence.md) to support findings and state what each check establishes.

Audit the specification's contract: its declared requirements, supported cases, ownership, interfaces, failure behavior, and verification obligations.
For an unqualified specification-review request, start with this contract audit.
Consult design or editorial guidance only for a concrete design or explanation question; do not automatically run adjacent review workflows.
Report findings; revise the artifact only when requested.

## Read First

- Read the project's design principles, documentation conventions, and canonical
  references relevant to the artifact. Do not import another project's rules.
- Establish maturity: an exploratory sketch, a selected design, or an
  implementation-ready specification. Use its stated scope and open questions
  to set the review threshold.
- Inspect representative consumers when needed to establish whether the declared
  inputs, effects, ownership, and guarantees match governing requirements.
  Do not infer consumer requirements solely from the specification being audited.

## Maturity-specific review

When reviewing these artifacts, distinguish their responsibilities:

- **Product brief:** owns the problem, outcomes, scope, non-goals, and human decisions.
- **Requirements:** must trace to established goals and authoritative sources, be observable and solution-neutral, and flag invented product decisions.
- **Implementation spec:** must cover the requirements, own mechanisms, boundaries, and evidence, and introduce no new product behavior.

Check that each artifact agrees with the decisions it depends on, and identify dependent artifacts or evidence invalidated when those decisions change. These distinctions supplement the review rules below; they do not replace them.
Do not require a separate artifact for each stage when the project's process does not require it.

## Check for unsupported restrictions

For requirements and implementation specs, [check for unsupported restrictions](references/non-narrowing.md) by establishing what the governing requirements permit before assessing what the specification accepts or rejects.
Use it to check which groups and stages a rule applies to, which forms of explanation are permitted and what evidence they need, competing interpretations, and conditions that reject otherwise permitted cases.
The focused reference is part of this audit; other callers may consult it without starting a full specification review.

## Consistency

Flag contradictions and conceptual mismatches between sections, examples, and
normative rules. Check that names, ownership, and guarantees retain the same
meaning across boundaries. Distinguish an observed conflict from an assumption
that needs evidence.

When a revision moves ownership or simplifies an interface, audit signatures,
lifecycle rules, examples, and open questions throughout the artifact and linked
specifications for responsibilities still assigned to the old owner.

## Necessity

Trace each required feature, restriction, and prescribed mechanism to a governing outcome or constraint.
Flag obligations supported only by hypothetical needs or by the draft's own assertions.
Distinguish an approved implementation choice from an unsupported product requirement.
A mechanism appearing in the specification does not establish that upstream requirements demand it.

If a failure motivates a guarantee, check whether its preconditions can arise under the stated
assumptions or through the proposed design itself.
When several provisions serve one costly guarantee, assess them together.
For an optional guarantee, identify what would change without it, which failures remain
possible even with it, and whether the benefit justifies the combined cost.
For a required guarantee, challenge the means of satisfying it while preserving the outcome.

## Duplication

Give normative behavior one canonical owner and use direct references elsewhere.
Flag independently maintained definitions that can drift. Preserve local context
needed to understand a rule where it is applied.

## Completeness

Judge completeness against maturity. A sketch may leave transport and algorithms
open if it states the important ownership and guarantees. A selected design must
settle decisions that change its architecture; an implementation-ready spec must
not leave incompatible observable behaviors for implementers to choose between.

Look for missing inputs, results, failure behavior, lifecycle ownership, and
acceptance evidence where they affect the design's claims. Do not demand a full
API catalog or implementation plan from a high-level sketch.
For a formal contract,
[test whether it implies what a caller needs](../formal-verification/SKILL.md#test-the-specification).

For a concrete question about a declared lifecycle, effect, or failure guarantee, consult the corresponding
[design-risk check](../architecture-design/references/design-risks.md#applicability).
Use only checks relevant to the contract and artifact's maturity; they do not require a separate design workflow or new mechanisms.

## Rationale and principles

Review against the project's stated principles; distinguish violations from
deliberate, explained tradeoffs. State the current design directly. Remove obsolete
comparisons, but retain rejected alternatives and historical constraints when they
explain a decision or prevent a known failure.

## Check whether operations make distinct promises

Check whether separately named operations or options make distinct promises or restate the same contract.
A documented alias or shorthand need not be a competing operation.
Flag contradictory ownership or precedence rules, not multiple names alone.
Preserve intentional language bindings, aliases, and scoped overrides with documented precedence.

## Check what a fresh reader understands

After repeated clarification, a specification can seem clear to its authors because they remember
what was said. If that could hide a consequential ambiguity, give a fresh reader the specification
and its referenced sources without the author's chat. Ask for a prediction before asking for
criticism. For example, after an interrupted refresh, will readers see the old data, the partial
update, or an error?

Compare the answer with the governing decision and find the passage that would lead a reader to
each outcome. A plausible different reading points to ambiguous wording. If the reader missed an
explicit rule, report that distinction. Agreement tells you what the text communicates. Check the
decision itself against the requirements. If working alone, trace the case directly and state which
interpretations the text supports.

## Findings

Use the shared evidence standards to structure findings and report what was checked.
Prioritize design consequences over typos and wording; cite canonical sections or concrete counterexamples rather than preference.

If no material issue is supported, say so and name the review's limits. Do not
manufacture findings to fill categories or prescribe a rewrite when a local
correction suffices.
