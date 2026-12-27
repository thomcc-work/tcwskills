# Interface design and mockups

## Understand the existing interface

Identify the audience, the task, and the states the design needs to cover. Start from the brief and settled
decisions. Ask about an unresolved choice only if its answer could change the design.

Open the running interface if available. Inspect the components, styles, design tokens, and interaction
patterns it uses. For a new screen, look at adjacent screens or the project's chosen design system.
Check applicable accessibility requirements.

Establish which routes, shortcuts, fields, legal text, and analytics must keep working.
If the component structure changes, check its callers and test selectors.
A request to refresh the styling leaves the workflow, navigation, terminology, and software stack in place
unless the user also asks to change them.
Use [coding judgement](../../coding-judgement/SKILL.md) when implementing the design.

## Explain why a change would help

Suppose a reviewer sees a toolbar action but cannot tell which selected row it affects.
Compare moving the action beside the row with keeping it in the toolbar and naming the target.
Show what happens when the selection changes and on a narrow screen.
The reviewer's observation establishes the ambiguity. The comparison tests the proposed remedies.

For a consequential choice, explain what supports it. Cite an applicable accessibility or design-system rule,
point to a product convention, describe what people actually did, or identify what the user decided.
For a proposal based on your own judgment, say why it should help and what would show otherwise.
When the user needs substantial context to choose, use [human review packets](../../human-review-packets/SKILL.md).

## Make alternatives comparable

Use the project's existing preview, component story, test setup, or development server when it can show the change.

- Show the current interface with its actual components and inputs. Keep surroundings, viewport, state,
  and data the same in each variant except where the proposal intentionally changes them.
- Name each variant and point out the intended differences so the user can identify the one they want.
- Use disposable data with realistic shapes, text lengths, and state combinations. Keep private records
  and secrets out of screenshots and fixtures. Check which checkout, data, and output directories the
  preview uses. A separate worktree or home directory alone cannot isolate a shared database or live site.
  Follow [test isolation](../../coding-judgement/references/testing.md#isolate-and-register-tests).

A labeled static sketch or sequence can answer a design question before implementation.
For typography, a matched pair of renderings may suffice. To verify confirmation and cancellation
of a destructive action, exercise both through the real component with disposable data.

## Show what happens between screens

Pick one real task and carry the same records, selection, and unfinished input through it.
Show what the user presses, what that action changes, and how to get back.
Use only the frames needed to judge the design. A single frame can answer a layout question.

When controls change meaning, the visible interface should answer two questions without a caption.
What am I acting on? Where does my next input go?
Name the selected object and show focus separately when they can differ.
Place action labels beside their targets or in a consistent header.
If Enter changes from selecting an item to sending a message, show what it does for the focused control.
Qualify or hide hints for inactive panes. Check proposed shortcuts against existing actions in that context.

For example, opening a conversation list can move keyboard focus into the list while a draft reply stays open.
Moving the highlight to someone else leaves the reply recipient unchanged until the user selects that person.
Show those as separate steps. If hiding the list promises to leave the draft and cursor intact, show the
same draft and cursor in the expanded conversation.

Export the mockup and open it as the reviewer will. Check that focus and action labels are legible at the
affected widths and that adjacent frames preserve the state promised. Point to the frames that answer the
review question. When implementing or handing over a runnable UI,
[check the rendered interface](rendered-verification.md).
