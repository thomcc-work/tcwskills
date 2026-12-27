# Check the rendered interface

## Exercise the affected task

Before testing an action that changes state, check which checkout, database, and output
directories the preview uses.
A separate worktree can still point to a shared database or live site.
Use [disposable resources](../../coding-judgement/references/testing.md#isolate-and-register-tests)
for these checks, especially when confirming a destructive action.
Keep private records and secrets out of screenshots.

Open the interface as its users do, in the actual application, browser, or terminal. Choose checks from the task and the behavior that
could change. If you can inspect only the source, say which visible behavior still needs to be checked.

Exercise clicks, typing, focus changes, and keyboard controls where the task uses them.
Follow the relevant loading, empty, error, success, and cancellation paths.

If automation bypasses a user action, [walk through that step](../../ux-design/SKILL.md#work-through-the-task)
with the controls available to the user.
Injecting text can show that a field accepts the input. How would someone enter it on this device?
If a test needed a workaround, check whether users would face the same difficulty.

Check supported widths around any point where the layout changes or overflows. Check each affected shipped
theme or mode and use the project's design tokens for implementation.

For an approved mockup, compare the implementation and mockup in the same state.
Check the visual choices that made it usable, including grouping, hierarchy, and focus.
Report material differences before handing it over.

Check applicable accessibility requirements, including semantics, accessible names, reading and focus order,
visible focus, keyboard access, contrast, zoom, and reduced motion. Use the project's automated checks,
then inspect the remaining questions manually or with the appropriate assistive technology.
State which behavior you verified. Screenshots alone cannot establish keyboard access or reading order.

Explain each defect in terms of its impact on the user's task or a requirement.
Identify preferences as suggestions. If repairs are authorized, fix the highest-impact in-scope issue first
and recheck that path and the behavior it must preserve.

## Hand over the result

Before sharing a runnable UI, follow the launch or navigation steps you will give the user.
Start before adding demo data or dismissing ordinary startup notices. On that first screen,
what draws attention, where is focus, and what can the user do next?
If you cannot reproduce their launch path, say which path you inspected and what remains unverified.

Share a runnable preview when the user needs to try the interaction and one is available.
Use images for a visual choice. Name each alternative, the trade-off, why you recommend it, and any missing
evidence that could change the choice. When a decision belongs to the user, record which variant they chose
before implementing changes that depend on it.

For substantial UI copy, use [holistic writing](../../holistic-writing/SKILL.md). For an authored design
explanation, use its [editorial pass](../../holistic-writing/references/editorial-pass.md).
Use the project's terminology. When the task includes updating design documentation, record lasting
decisions where the project already keeps them.
