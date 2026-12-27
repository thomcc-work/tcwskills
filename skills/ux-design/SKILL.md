---
name: ux-design
description: >-
  Design or review how people perform a task across commands, screens, or devices. Covers setup,
  manual steps, names, defaults, feedback, grouping, and what users need to learn. Use ui-design
  to verify a settled interface.
---

# UX design

Follow an actual task from what someone starts with to the result they need.
Use the request and available evidence to work out what people need to do and what they need to understand.
You can do this work directly or with a designer.

## Establish the activity

Read the request, corrections, requirements, and any examples of the activity.
Look for observations, support reports, or current product behavior that help explain the difficulty.
Keep what people actually did distinct from your interpretation and from what you propose to change.
A hypothetical user can suggest a question. If the answer is unknown and matters to the design,
state your assumption or ask for the missing context.

Confirm the requested result, such as findings, alternatives, a worked example, or an implementation.
Use settled decisions as the starting point. A review produces findings, and a design proposal leaves
implementation to a separately authorized change.

## Work through the task

Use examples that match the length, format, and quantity of real inputs.
Break down steps like "transfer the file" or "select the items" into what someone actually
does with the devices, controls, and information they have at that moment.

- What must they notice, choose, supply, or remember to proceed?
- Where do they get each input and how do they get it to the right place?
- How many times do they repeat an action? How do they spot and correct a mistake?
- What knowledge does the system assume without explaining it?
- Can they tell what will happen before acting and recognize the result afterward?
- Does their choice create work or consequences for anyone else?

Use the answers to choose the steps, group related information, and decide what belongs in view,
on request, or in reference material.
Distinguish the user's requirements from constraints introduced by the implementation.

For example, "enter the pairing code" might mean reading 64 case-sensitive characters
from a laptop and typing them on an e-reader's on-screen keyboard.
A single typo can force someone to compare the entire string across two screens.
Even for one-time setup, that's reason to reconsider how the devices pair.
The same code may be easy to paste if a trusted shared clipboard works before pairing.

Flag tedious or error-prone steps while the design is still open.
Could the software do the work while preserving the required safeguards?
Check whether a change could remove a burden that the current instructions teach people to manage.

What could prevent the task from succeeding even if the person does everything right?
Run cheap checks that don't need the user's input before asking for it or starting expensive work.
For example, if an import requires a local file, check that it opens before asking someone to
sign in on another device.

## Compare concrete alternatives

Walk through the same task in the current and proposed interfaces. At each step, compare what's visible,
what the person does, and where they return. Include the option that changes only the part causing trouble.
Use a sketch or worked example when it is enough to settle the choice.

For example, a message service delivers a batch, but someone reading updates looks for individual senders
and messages. Compare displaying the batch with displaying individual messages and letting readers expand
one to see delivery details. Try short, long, and multiple messages. A debugging view may need the message
ID beside the body, even if the reading view keeps it under details.

The same method applies to a recovery command. Work through choosing a backup, finding out what it replaces,
and recognizing a successful restore. Someone who knows the backup ID can enter it directly. Someone who
remembers the project and date needs a way to recognize the backup from those details. A command reference
that explains the ID syntax still leaves that person with a lookup to do. Showing every stored field can
also bury the project and date among storage settings.

## Check the design

When automation supplies inputs, prepares data, or skips steps, walk through any work
the user would have to do instead.
If setup requires something the software can check, try the task without it.
Does the person find out what's missing before doing unnecessary work?
If a test needs a workaround, check whether a person would hit the same obstacle.

Use the product's existing ways to preview or try the task. Say which outcomes you observed and which still
need to be tried with users. Agreement on a proposal or a passing configuration check gives limited evidence
about how people will use it. For a consequential choice that needs substantial context, use
[human review packets](../human-review-packets/SKILL.md).

- Use [UI design](../ui-design/SKILL.md) to build or check rendered interfaces, controls, and previews.
- For a substantial explanation, use the relevant writing skill or [holistic writing](../holistic-writing/SKILL.md).
- If a design changes what installation, updates, or recovery actually do, use
  [operational lifecycle](../operational-lifecycle/SKILL.md) for those choices.

Give the people implementing and checking the design a worked example, the reasons for the choice, and
any assumptions that could change it. If trying the design disproves an assumption, identify the steps that need revision in your response.
When the task includes updating the design, revise those steps and record lasting decisions in the
existing project documentation.
