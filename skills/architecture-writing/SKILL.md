---
name: architecture-writing
description: >-
  Write, revise, or review a developer guide to an existing codebase, including ARCHITECTURE
  documents. Explain how operations flow through the code, what must stay true, and where to make
  changes.
---

# Architecture writing

Help a developer understand the implementation well enough to find the relevant code and reason about a change.
For a review, report where a reader would be misled or unable to proceed.
For an unresolved design choice, use [architecture-design](../architecture-design/SKILL.md).

## Find the reader's question

Identify the system or subsystem and the changes or investigations readers are likely to undertake.
Read the existing guide, the repository's documentation entry point, and the relevant contracts.
Use the existing destination unless a new one is requested or needed.
Link to detailed requirements and command references where readers need them.
For a guide that doubles as the project's introductory README, use [readme-writing](../readme-writing/SKILL.md)
for the introduction.

## Trace an operation through the code

Pick an operation the reader will recognize.
Follow a representative input from its entry point through the major transformations to an observable result.
Inspect the implementation, its callers, and tests that exercise the boundaries between components.
Trace another path if readers will encounter substantially different behavior there.

As you trace the operation, note which component owns each decision, what data crosses its interface,
and where state persists. Check what callers can rely on.
The code and tests show how the system behaves.
Look to project decisions or documentation for why a constraint exists.
Investigate important discrepancies and say what remains unclear.
An absent feature alone tells you little about the designer's intent.

## Show where a developer can intervene

Start with what the operation accomplishes. Introduce the unfamiliar names as they become useful.
Give concrete paths and symbols so the reader can follow the example in the checkout.
Explain the boundaries that change where the reader should look, what they can assume, or which tests to run.

For example, if a compiler constructs candidates per input and later selects among them globally,
trace one candidate through both stages. A developer debugging a missing candidate starts in construction.
Someone debugging a collision starts in selection.

When a reader might ask why a component sits in the path, choose an example that answers that question.
Compare the same operation through the component and through a simpler arrangement.
A browser fetching a logo doesn't explain why there's a CDN.
The origin server can serve the logo directly.
On a cache hit, the CDN serves the same logo without a request reaching the origin.
That shows what the CDN does today without implying it was the only possible design.

When a diagram or walkthrough includes optional resources, say what works without them and which
operations require them.
If an operation needs several resources, name what each supplies.
For a custom HTTPS hostname, DNS directs browsers to the CDN and a TLS certificate lets them
verify the hostname.

Give each part the space needed to explain the operation.
Group files by the decisions they implement when listing them by directory would hide that relationship.
A short dataflow map can help if several entry points share the same later stages.
Keep operational instructions in the corresponding reference, with any warnings readers need beside the action.

## Check the guide against a developer's task

Start with a likely question and use the guide to reach the relevant code.
Check representative paths, symbols, links, examples, and any guarantees the guide describes.
Use the [editorial pass](../holistic-writing/references/editorial-pass.md) and
[documentation checks](../holistic-writing/references/documentation.md) with the reader and scope already established.
Report the resulting guide or review findings and any unresolved factual gaps that affect its use.
