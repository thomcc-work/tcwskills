---
name: new-tool-development
description: >-
  Coordinate requirements, design, review, and implementation for a new independently invoked
  tool, CLI, service, or reusable executable subsystem. Skip private hooks that only extend an
  existing workflow.
---

# New tool development

Establish what the tool should do, choose enough design to begin safely, and keep implementation
tied to that purpose.
The amount of documentation and human review depends on the project, the user's requested
involvement, and the consequences of getting a decision wrong.
A small tool may need only a clear request, a few acceptance cases, and a short design note.
A larger project may benefit from separate documents and agreed review points.

## Establish the requested work

Read the request, repository guidance, existing decisions, and any brief, requirements, or design
documents.
Identify the current activity: exploring the idea, drafting a document, reviewing a design,
planning, or implementing.
Infer it from the request when clear; ask only when uncertainty changes what work is authorized.
A request to build a tool authorizes its ordinary design and implementation work within the stated
scope.
A request for a proposal, requirements, or review does not authorize implementation.

Keep these distinctions clear, whether in the request, existing notes, or separate documents:

- **Purpose and scope:** the problem, users, intended outcome, boundaries, and non-goals.
- **Requirements:** observable behavior, constraints, acceptance conditions, and quality
  requirements.
- **Design:** the approach, interfaces, failure handling, operational needs, and verification plan.

Use established user intent as the starting point.
A separate human-written brief is not a prerequisite.
The agent may draft or revise these materials when requested or needed within authorized
development.
Keep formal requirements and planning documents subject to their own requested scope; routine
working notes and acceptance cases do not require starting a document-authoring workflow.
Do not duplicate requirements across documents; link to the source that defines them.

## Choose the amount of process

Follow any review points the user or project already requires.
Otherwise, use the smallest process that makes consequential choices reviewable and work verifiable.

For a small tool with clear behavior and familiar implementation, establish acceptance cases and
proceed.
Keep necessary design notes in the existing task record; do not create a brief, specification, or
status scheme merely because the result is a standalone executable.

For substantial or uncertain work, identify decisions that would materially change the outcome,
public interface, compatibility, operating cost, or maintenance burden.
Investigate facts and compare approaches before asking the user to decide.
Use a short proposal or a more detailed specification when it helps settle those choices or
coordinate implementation.

Ask about desired involvement when several reasonable levels would materially change how the project
proceeds.
Offer concrete review points, such as agreeing on public behavior before implementation, rather than
asking the user to choose an abstract process level.
Continue independent authorized work while a decision is pending.
Do not ask for approval of each document, command, or stage unless governing instructions require
it.
Tool permissions and product/design approval are separate: neither substitutes for the other.

## Develop the requirements and design

When deciding how people will use the tool,
[walk through setup and the first real task](../ux-design/SKILL.md#work-through-the-task)
before settling on its interfaces.

For explicitly requested requirements documents, use
[requirements-definition](../requirements-definition/SKILL.md).
For consequential architecture choices, use [architecture-design](../architecture-design/SKILL.md).
Use [independent deliberation](../architecture-design/references/deliberation.md) when comparing
designs needs independent judgment; reuse settled choices rather than reopening them by default.

Use these references for the decisions they cover:

- [Change guidelines](../coding-judgement/references/change-with-evidence.md#design-choices) for code, API, and
  schema choices.
- [Boundary-contract questions](../architecture-design/references/boundary-contracts.md) for
  unresolved interfaces.
- [Complexity justification](../architecture-design/references/complexity-justification.md) when a mechanism's necessity
  is unclear.
- [Dependency review](../dependency-review/SKILL.md) for proposed third-party dependencies.
- [Testing guidance](../coding-judgement/references/testing.md) for the checks that will establish required behavior.

Specify consequential design decisions before implementation depends on them.
Leave routine implementation choices to the implementor; a specification need not predict every
coding decision.
For uncertainty that implementation must resolve, state what finding would change the approach and
when to reassess.
A missing probe result blocks progress only when it prevents a necessary decision or shows the
approach cannot meet a requirement.
Otherwise record the limit and continue work that does not depend on it.

Experiments and prototypes may inform the design within the authorized scope.
Preserve useful evidence and explain what it establishes; label provisional results and limitations.
Keep reusable code when it meets production requirements and has appropriate checks.
Remove disposable experiments when their purpose is complete; do not discard useful work solely
because it began as a prototype, or promote prototype success into proof of the finished tool.

For a written specification, use [design-document
guidance](../holistic-writing/references/design-documents.md) and [documentation
checks](../holistic-writing/references/documentation.md).
Use [spec review](../spec-review/SKILL.md) for substantive specification review.
Apply the [shared editorial pass](../holistic-writing/references/editorial-pass.md) after
substantial drafting.
When a consequential human choice remains, use
[human-review-packets](../human-review-packets/SKILL.md) to present the alternatives and their
consequences without restarting the investigation.

## Begin implementation when the necessary decisions are settled

Check that the requested behavior and acceptance conditions are clear enough for the next bounded
piece of work, its consequential design choices are settled, and any required review is complete.
An implementation request already supplies implementation authority; do not request it again at each
stage.
Approval of a proposal or document alone does not authorize implementation unless the request or
agreed process says so.
For an explicitly requested implementation plan, use
[implementation-plan](../implementation-plan/SKILL.md).
A separate plan is optional, not a prerequisite for coding.

Unresolved choices block only the work that depends on them.
Record the missing decision and its consequence rather than labelling the entire project blocked.
When splitting the work or assigning an independent check, use [delegation](../delegation/SKILL.md).
This skill does not grant permission to publish, deploy, or change remote services.

## Keep decisions current

When the purpose or requirements change, identify affected designs, implementation, tests, and prior
review results.
Update the affected material and repeat the review or checks whose conclusions no longer apply.
Preserve the history of consequential choices in existing project records rather than introducing
another database.
If the change exceeds authorized scope or crosses an agreed review point, ask for that decision
before dependent work.
Routine implementation discoveries within the agreed scope do not require approval of the whole
project again.
Editorial changes that preserve meaning do not invalidate design decisions or test results.

Finish by reporting the requested result, the decisions it relies on, completed checks, and
unresolved work.
For a document request, deliver that document without automatically starting implementation.
For an implementation request, verify the tool through its intended interface against the governing
acceptance cases.
