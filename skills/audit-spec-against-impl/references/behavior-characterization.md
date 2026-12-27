# Recover a descriptive specification

Use this procedure when asked to extract business rules or describe behavior from existing code.
A recovered specification describes what someone can do with the system, which inputs it accepts,
and which results and failures they can expect. A characterization report for a rewrite can also
record quirks, defects, and behavior that remains uncertain.

For example, an exporter may report success even when it lost comments from a discussion.
Describe how it exports discussions and comments in the specification. Report the missing comments
and misleading exit status as a defect, with evidence of the failure. If the user asks what a
bug-compatible replacement would have to reproduce, include the exact failure in the report too.
Seeing it happen does not settle whether a replacement must preserve it.

## Establish what to inspect

Identify the capability, its intended reader, and what they need to understand or reproduce.
Inspect the documented entry points if the boundary is unclear. Ask when materially different
scopes remain. Record the revision, local changes, and configuration or dependency versions that
affect the behavior.

List the public entry points in scope, such as commands, API routes, messages, jobs, or supported
library calls. Include shared code outside the target directory when it changes their results.
Use the project's existing capability names and requirement labels.

## Trace caller-visible behavior

Follow each entry point from its inputs to its outputs and effects. Read the implementation and
tests together, including adapters that replace or discard the underlying result. Look for:

- Accepted and rejected inputs, data formats, and how the system identifies the same item.
- Defaults, configuration precedence, and what happens when a value is omitted.
- The conditions that change a business decision or select a different result.
- Changes to state, when they become visible, and which changes persist.
- How errors reach the caller and what happens on fallback, cancellation, or cleanup.

For example, a service might return a detailed error while its CLI prints a generic message and
exits with one nonzero status. Describe the result a caller of each interface actually receives.
If two entry points use the same rule, check whether their defaults or failure behavior differ.

Give enough detail to predict the outcome. Include an algorithm when changing it could affect
output, ordering, resource use, or another property important to the caller.

## Separate behavior, intent, and preservation

For each material rule, record its trigger, result, applicable configuration, and a source line or
stable symbol at the inspected revision. Say which results you observed when running the system
and which you inferred from source or existing tests. If an inference is uncertain, say what evidence is missing beside the rule it
affects.

Keep three questions separate:

1. What does the code do, under which inputs and conditions?
2. Which behavior do the project's requirements or recorded decisions say was intended?
3. Has anyone with authority decided that a replacement must retain or change that behavior?

An existing test might assert that an invalid identifier is accepted. It helps establish the
quirk, but tells you little about the other two questions. When code and documentation disagree,
look for a project decision that resolves the disagreement. If intent or compatibility remains
uncertain, describe the conflict and leave that question open.

## Check coverage and deliver

Compare the account with the entry points you set out to inspect. For each one, check that you have
explained its successes, failures, and effects on other entry points, or identify the gap. If a material
uncertainty remains, use the smallest safe check that could resolve it. Follow the
[testing guidance](../../coding-judgement/references/testing.md). A request to characterize behavior grants no
additional permission to change the implementation, add a test suite, or exercise real user data
or shared services in ways that change them.

Organize the result around the reader's tasks or the system's capabilities. Give conditions,
examples, and sources that let a reader apply each rule without repeating the investigation.
Report defects, uninspected paths, unavailable checks, and unresolved compatibility decisions
to the user. Include a limitation in the maintained document when it changes how someone can
use or understand the behavior. A characterization for a rewrite remains incomplete for any
required entry point whose behavior is still unknown.

Write maintained documentation when requested and use the
[editorial pass](../../holistic-writing/references/editorial-pass.md) to review the result.
Filing a ticket, amending a requirement, or starting the rewrite requires separate authority.
