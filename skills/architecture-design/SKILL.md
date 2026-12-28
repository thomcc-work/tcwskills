---
name: architecture-design
description: >-
  Choose or critique software architecture, including subsystem ownership, dependency direction,
  APIs, resource lifetimes, and whether to refactor. Use for proposed designs and specs that
  change guarantees, supported cases, or failure behavior.
---

# Architecture Design

If you still need to choose a subsystem to improve, use [opportunity-scan](../opportunity-scan/SKILL.md).
During that scan, look across the project for improvements before consulting the backlog or
focusing on recent changes.

Design or critique one selected subsystem and decide whether the benefit justifies changing its code and callers.
Follow one call through the handler to its observable effect. For a new subsystem, start with the
closest existing operation or the caller that will use it. Recommend the smallest sufficient change.
Show what evidence would make you reconsider it. File size alone tells you little about whether a
split would help.

For critique, evaluate the supplied candidate using the relevant caller trace, principles, and boundary or risk checks.
Report supported findings, their consequences, and the smallest useful corrections.
A review request does not authorize edits or require developing a replacement architecture.
Use the design procedure below when developing or comparing approaches is requested.
For a concrete question about whether the proposed contract narrows governing requirements, consult `spec-review`'s [non-narrowing check](../spec-review/references/non-narrowing.md), not another full review.

## Read First

Discover and follow the target repository's guidance for architecture, ownership, data and effects, testing, and design documents. Read the nearest instructions for every subsystem in scope; do not assume conventional paths exist.

## Routing

- Recurring historical pain may matter: use `pain-axis`
- Tracing the existing path leaves a genuine architectural choice: consult [alternatives](references/alternatives.md).
- That choice requires independent elaboration and critique: use [deliberation](references/deliberation.md), not a default multi-agent process.
- Selected design needs a requested repository plan: use `implementation-plan`; carry the existing boundary contract forward.
- It is unclear why a mechanism is needed or what it must allow to vary: consult [complexity justification](references/complexity-justification.md).
- Current patch: use the repository's current-change review process

Read only the reference or skill needed for the concrete unresolved question.
Do not load a chain of design procedures by default.

## Inputs

For a new tool, establish its scope from existing requirements and constraints on how it integrates with the repository.
Do not invent product scope or observable behavior; record only design decisions needed to satisfy that evidence.
If the project uses an implementation specification, the resulting design contributes to it and does not replace it.
For a greenfield tool, do not require a current implementation or extraction history.

### Outcome and authority

Establish the target subsystem, current problem, constraints, non-goals, required compatibility, and requested artifact: analysis, design document, issues, or some combination.

Check whether the design fulfills the practical purpose of the user's request, not just its literal wording or the terms of an earlier proposal.
What should the user or caller be able to know, decide, or do because of it?
Ground your interpretation of intent in the request; distinguish it from explicit requirements, and do not silently override those requirements.

When the user asks how an approach would work, answer even if you recommend a simpler one.
The question leaves the decision to adopt that approach open.

Before choosing a protocol, data format, or subsystem boundary that assigns work to a person,
[walk through that work](../ux-design/SKILL.md#work-through-the-task) with the inputs and
controls they'll have.

Before selecting state, tracking, acknowledgment, or coordination mechanisms, state the minimum observable outcome.
For each added mechanism, name the user requirement or pre-existing constraint that the direct solution cannot meet without it.
Apply [decision authority](../coding-judgement/references/change-with-evidence.md#decision-authority)
when classifying proposed guarantees.
First compare the smallest solution built from existing operations; show the decisive requirement and trade-off in the recommendation, not a separate checklist.
Compare a simpler approach against the practical purpose before preserving obligations inferred by the proposal.
For worked comparisons of added guarantees, operation scope, and representations, see the [contrasting examples](references/simplicity-examples.md).

When comparing architectures, use the same observed path and requirements for each candidate; do not fabricate alternatives to fill slots.

### Configuration and storage

#### Configuration

Before designing interfaces or configuration, list what must be allowed to vary and which policies remain fixed.

- For each aspect that must be configurable, name the explicit requirement and its authoritative source.
- Prefer stable references to existing authorities over restating them.
- Record deliberately fixed behavior in the output.

#### Persistence

Identify the current storage boundary before selecting a persistence mechanism.
Record which principal owns the data, where and in what form it persists, its lifetime, who can read it, and who can rotate or recover it.

Moving data between principals or media changes behavior and requires authority.
Changing persistence, protection, or lifetime does too; none is a routine implementation choice.

If the request does not settle a consequential storage-boundary change, ask before designing the dependent mechanism.
Continue independent analysis while that decision is unresolved.

Examples:

- Moving a credential from a password manager into a host file changes its storage boundary, even when consumers receive the same bytes.
- Replacing a database library does not change the boundary when owner, format, access policy, and lifetime remain fixed.
- Turning an in-memory cache into a disk cache changes the boundary because persistence and recovery behavior change.

## Principles

Use these principles for both design and critique; consulting them does not start the full design procedure.

Avoid unnecessary coupling.
Interfaces should expose the caller’s intent without requiring knowledge of the callee’s implementation.
Keep policy separate from effects as declarative data, not runtime checks. Declarative policy may remain fixed and local: it implies no external assets, registry, extension interface, or runtime configurability unless an explicit requirement demands variation.
Before introducing coordination between systems, ask whether one owner can make the decision and pass a completed result across the boundary.
Do not mix concerns between two different systems just because it simplifies the current implementation.

Before designing an application-side workaround for a tool limitation, inspect the tool's data model and extension points.
Establish whether changing the tool is permitted; a missing CLI option does not prove that its data model cannot support the operation or that the tool cannot be changed.
When existing interfaces are insufficient, compare a narrow native extension with a separate adapter.
Include maintenance, packaging, and upstream review or release delays in that comparison.

Prefer simplicity over exhaustiveness.
Favor designs that "passively" do the right thing rather than needing ongoing interventions.
Before adding coordination, retries, monitoring, or lifecycle state, test whether changing ownership or batching operations removes the need for that mechanism.

Minimize features: add no feature or configurable behavior without an explicit requirement. Keep unspecified and adjacent policy fixed; do what was asked, no more.

Require explicit input when omission could select the wrong identity, target, scope, or high-consequence action.
Otherwise choose sensible defaults that best satisfy the requirements; unspecified details are delegated decisions.

### Is the guarantee worth its cost?

When a guarantee accounts for much of a design's complexity, check who introduced it,
what the project requires, and what the user actually agreed to.
Do this even when the cost accumulated over several individually reasonable decisions.
An earlier answer may have called a guarantee required without establishing why.
The user can agree on how to implement it without deciding it's worth the cost.

For an optional guarantee, compare the whole design with and without it.
Which parts could you remove together?
For a required guarantee, keep the outcome fixed and compare ways to meet it.

Suppose the more elaborate design works exactly as intended.
What can the caller do that the simpler design wouldn't allow?
Which failures does it prevent and which related failures remain possible?
A partial improvement can be worthwhile.
Weigh its value for the intended use against the full cost of implementing, understanding,
reviewing, testing, and maintaining the design.
Extra complexity can itself make a system less reliable.

If the choice is still open, ask yourself, "Given everything I've learned, would I recommend
adding this guarantee today?"
Give that recommendation alongside the answer to the immediate question, even if the next
step alone is cheap.
Once the user accepts the trade-off, revisit it only if new evidence materially changes
the comparison.
In that case, explain what changed and what you now recommend before going further.
See [resuming an interrupted import](references/simplicity-examples.md#resuming-an-interrupted-import)
for a case where the benefit turns out to be small.

## Procedure

### 1. Trace the existing path

Complete the applicable inspection before choosing or proposing an API, protocol, or subsystem split.
Start with one complete caller-to-result interaction using existing commands, identifiers, and defaults.
For an existing subsystem, trace the affected specification, implementation, callers, and tests that exercise this interaction.
Identify the result the caller needs, then inspect how far that interaction already gets before treating a missing proposed interface as a missing capability.

When extending an existing system, find a representative caller that stands to benefit from the feature.
Walk through the changes it would make to adopt the proposal.
What becomes simpler? What new obligations does it acquire?

If the proposal excludes a motivating use case or requires an awkward workaround, reconsider the
design and proposed scope.
Establish whether the exclusion is intentional before accepting it or expanding the feature to accommodate it.

[Compare the whole operation](../coding-judgement/references/change-with-evidence.md#trace-a-proposed-change-through-actual-use)
with what the user can do today, including any maintenance the proposal adds.
Check the ownership, authorization, compatibility, storage, and supported-interface constraints needed to establish whether the direct route suffices.
If it does, skip to step 2 to state the complete recommendation.
Use the further inspection below only where it can resolve a remaining choice or establish a candidate's sufficiency.

#### Inventory existing runtime resources

Before proposing a new runtime resource or lifecycle owner, apply the shared [runtime-resource reuse check](../coding-judgement/references/change-with-evidence.md#justify-new-mechanisms) to inventory existing owners and justify any new resource.

#### Trace the existing implementation

Consult API inventories, generated contracts, issues, and prepared work only when they can change the proposed boundary or prevent duplicate work.
For a greenfield tool, inspect adjacent systems, existing primitives, runtime and deployment boundaries, and integration callers instead; do not require a current implementation or extraction history.
For adapters and proxies, inspect the native interface and any existing analogous adapter before deciding what to forward, restrict, or replace.
When a repeated operation constructs a client, runtime, or adapter, trace its constructors and factories through to external effects.
Identify repeated work to select a resource or check whether it may be used, including configuration reads, process launches, and network requests.
Check whether an existing owner has already selected the resource or checked whether it may be used before proposing another way to discover it.

When a proposed design selects a resource for reuse, name who owns that selection, how long it lasts, and what replaces it, such as a new request, attachment, or configuration reload.
Include executable code as well as configuration; a fixed path does not prevent the contents later loaded from it from changing.
Check actual producer and consumer deployment lifetimes rather than assuming a shared checkout makes their updates atomic.
Distinguish choosing a resource from checking whether it may be used and observing state that can change.
Reuse a selection only for its established lifetime; do not remove fresh checks merely because they share the discovery path.
Check which values must remain dynamic within that lifetime, including caller identity, credentials, and resource contents.

If a validator should use one version of a word list for an entire run, load it once at startup.
Give each row fresh validation state and discard the list when the run ends.
The next run picks up edits without a cache to invalidate.
A live editor that promises to notice edits during use still needs a way to refresh the list.

For cache designs involving ordered discovery, see the [unsuccessful-lookup example](references/caching-examples.md).
For proposed reuse, invalidation, or equality changes, read [Reuse and invalidation](references/design-risks.md#reuse-and-invalidation).

Search by exact proposed title and boundary before recording work; do not duplicate a finding merely because publication is pending.
Use history as evidence when useful, but do not equate churn with pain. Check whether the proposed arrangement existed before and why it changed; a prior separation may encode a correctness constraint.

#### Trace an independent extension

For a framework that must support independent extensions, follow one real or proposed extension
from registration through the operations it uses to the result its caller receives.
Check [which parts an extension can replace](references/extensions.md) and which guarantees each
consumer needs before deciding where the code belongs.
Source inspection may be enough to settle the question.

### 2. Challenge the hardest part and decide whether design is needed

Compare the traced interaction with the proposed addition before elaborating the addition's interface or failure handling.
Before recommending another input, identifier, persistent record, or protocol step,
show a concrete case where that interaction fails a governing requirement.
If the comparison is unclear, use the [existing-operation example](references/simplicity-examples.md#start-with-the-existing-operation) to distinguish a missing capability from a preferred new interface.

For a reproduced failure, trace what had to happen to produce it.
Can supported use or the proposed implementation itself create those conditions?
If the experiment assumes an additional fault, establish whether the requirements cover it
before designing around it.

Distinguish required behavior from optional guarantees introduced by the proposal.
Name the hardest part of the proposed approach and the guarantee, distinction, or coordination that makes it hard.
Ask whether the hard part can be removed while keeping required behavior, timing, and coverage fixed.
If the simpler interaction meets the governing requirements, recommend it.
Otherwise keep the mechanism or find another way to meet the requirement.
Never weaken a requirement without approval.
Keep speculative hardening outside the recommended interface.
Make the decisive comparison visible in the recommendation, not just a claim that the chosen design is simpler.

If an existing primitive or local change meets the governing requirements, report it as a
complete recommendation and stop unless the user asked for further exploration.
Show the traced path, decisive requirement comparison, required change, and verification limits.
The recommendation must respect governing ownership, authorization, compatibility, and storage constraints; reuse must rely on a supported interface available to the intended consumer.
If it is unclear whether that solution suffices, use the cheapest check whose result could change the decision rather than assuming a boundary design is needed.
Use steps 3 through 6 only for the remaining design questions.

### 3. Find useful boundaries

Classify responsibilities by reason to change: parsing, normalization, validation, domain policy, lifecycle, effects, projection, compatibility, and orchestration.
Record data shapes, effect owners, dynamic state, and dependency direction before naming destination modules or components.

Before choosing boundaries, check for shared state or external effects, asynchronous work, resource or performance constraints,
operations that cross trust boundaries, independent deployments or persisted formats, and diagnosis or recovery needs.
Read the corresponding [design-risk checks](references/design-risks.md#applicability) for each applicable case.
Establish a concrete constraint or failure case before adding a mechanism; reuse settled contracts rather than reopening them.

A useful boundary separates a component whose job can be stated in one sentence. Name the values passed across it, keep dependencies mostly one-way, and identify independent callers or tests. For existing subsystems, seek a concrete benefit such as removing a cycle, dependency, fixture that sets up many components, or repeated need to edit several components together. For a greenfield tool, justify how responsibilities, data, and effects are separated using established requirements and lifecycle ownership instead of the benefits of extraction.
Consumer behavior should remain stable during extraction.

Reject boundaries supported only by line count, aesthetics, symmetrical names, or hypothetical reuse.
Prefer deleting obsolete, lossy, or misleading APIs over extracting new owners around them; a facade that drops diagnostics, provenance, lifecycle state, or other operation results is not a harmless convenience.
Before detailed design, run the cheapest check that could show the proposed separation will not work: trace a dependency, check classpath loading, compare behavior on a shared fixture, list side effects, or test a focused caller interaction.
For proposed reusable machinery, plugin hooks, or configurable behavior, establish the current consumer or hard constraint first.
Consult [complexity justification](references/complexity-justification.md) only if it remains unclear why the mechanism is needed or what it must allow to vary.

### 4. Define the target boundary

Maintain one evolving boundary contract, reusing existing code and settled design decisions.
State which responsibilities move and which remain, which dependencies are allowed, which reverse dependencies are forbidden, what happens to existing APIs, and why any facade is needed and when it can be removed.
For unresolved or changed ownership, representations, effects, identity, lifecycle, or recovery guarantees, answer only the applicable [boundary-contract questions](references/boundary-contracts.md).
Do not repeat this analysis as a separate declaration phase at specification, planning, delegation, or implementation handoff.
When an implementation specification exists, keep the contract there without changing established scope or behavior.

Reapply the design-risk scan only to risks introduced or changed by the proposed boundary.
Keep extraction separate from behavior changes, schema redesign, message rewrites, new frameworks, and public API expansion unless those changes are explicitly in scope.

Prefer an existing domain owner for single-consumer policy.
Create a module or component for a coherent lifecycle or shared contract, not a bag of helpers.
A proposed cycle is a failed boundary unless an existing public adapter owns the composition.

### 5. Compare maintenance gain with churn

Count affected callers, tests, dynamically scoped state, generated artifacts, inventories, and compatibility surfaces. For a greenfield tool, use implementation and integration cost in place of migration churn.
Then name what becomes cheaper or safer: fewer changes that require editing several components together,
removed dependencies, or invalid states rejected automatically.
Function movement alone is not a benefit.

Classify the result:

- `RECOMMEND`: concrete gain exceeds bounded implementation and migration cost
- `CONDITIONAL`: one named measurement, consumer, or prerequisite is still required
- `REJECT`: abstraction complexity, implementation cost, or churn exceeds demonstrated benefit

Do not turn every responsibility into a namespace.
For an existing subsystem, a partial extraction is complete when it removes the motivating pain.
For a greenfield tool, stop once the architecture satisfies established requirements without unsupported machinery.

### 6. Challenge and present the design

When a durable document is requested, follow the repository's convention.
Include only applicable scope, evidence, selected and rejected boundaries, ownership, data/dependency flow, compatibility, tests, risks, acceptance evidence, and open questions.
Apply the [editorial pass](../holistic-writing/references/editorial-pass.md) to a new or substantially
revised design document, even a short proposal.
State a requirement once, then use the acceptance criteria to show how to verify it.
Compile the document when its format requires it.
Architecture assessment alone does not require a new document, implementation tasks, or a commit plan.

Challenge the result:

- Does it improve ownership or only shorten a file?
- Does a facade preserve the old coupling?
- Did a leaf component acquire orchestration, filesystem, or domain-policy dependencies?
- Does the proposed owner need callbacks for most lifecycle or policy decisions? If so, it probably delegates those decisions to its caller rather than taking responsibility for them.
- Did history previously combine these responsibilities, and why were they separated?
- Can a dependency or fixture demonstrably disappear through a classpath, caller, or focused-test check?
- Are tests merely renamed around private vars?
- Can the work stop after the first useful extraction?

When uncertainty remains, prefer delegating one review asking which proposed boundary has the weakest justification and whether its benefit exceeds the cost of changing the code and callers.
If working without subagents, check the evidence directly and state any remaining uncertainty,
without claiming independent review.
Revise the recommendation rather than defending the original diagram.

## Issue Handoff

If the user asks for issues, return drafts in the response by default.
Only file issues when the user explicitly requests it and the tracker and project are clear.
Check for duplicates. One design can span several repositories without needing a ticket in each.
Separate independent extractions in the plan.
A ready issue names the current coupling, selected owner, dependency direction, preserved behavior, compatibility treatment, tests, mechanical boundary checks, exclusions, and stopping point. Keep conditional work out of an implementation-ready state until its named prerequisite exists.

## Output

Report the classification, recommended change, decisive evidence, maintenance gain, churn and risks, rejected broader decomposition, and next action.
Name the existing primitive, local change, or selected boundary.
For an early recommendation, omit inapplicable boundary details rather than completing the full design procedure.
For a document task, report its path and validation instead of repeating it.
