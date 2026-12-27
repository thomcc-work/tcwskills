---
name: ui-design
description: >-
  Design, implement, debug, or review rendered interfaces and controls, including web and terminal
  UIs. Use for layout, styling, mockups, diagrams in chat or documents, and verifying what users
  see and can do.
license: MIT
---

# UI design

Start with the task someone needs to complete and the interface they will use.
For an existing interface, inspect it in its current state. Establish which result the user requested.
A review produces findings. A mockup shows a proposed change the user can judge before implementation.

Before testing an action that changes data, verify that it targets disposable files or services.
Keep private records and secrets out of screenshots.

- To make a diagram, follow the [diagram guide](references/architecture-diagrams.md).
  Its [rendering check](references/architecture-diagrams.md#check-the-story-then-the-rendering)
  applies to Mermaid and ASCII diagrams in chat as well as diagrams in a document.
- To design or change an interface, use [Interface design and mockups](references/interface-design.md).
- To verify an implementation, check a mockup, or hand over a runnable preview,
  use [Check the rendered interface](references/rendered-verification.md).

Adapted from BlackBeltTechnology/pi-agent-dashboard's `frontend-mockup-loop` skill in `packages/mockup-loop/.pi/skills/`.
The adaptation keeps real-component comparisons and rendered verification without requiring the upstream tools or every-decision citation policy.
See [LICENSE](LICENSE).
