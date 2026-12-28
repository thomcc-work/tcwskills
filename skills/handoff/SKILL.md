---
name: handoff
disable-model-invocation: true
description: >-
  Use only when asked to write a handoff. Use existing evidence to help another person or
  session resume the current task or take a separate follow-up. Leave that work to them.
---

# Write a handoff

Use this skill only when the user asks for a handoff.
Your task is to write a note for someone who hasn't seen this conversation.
Leave the work described in the note to the recipient.

For example, "make a handoff for someone else to fix that bug" means to describe the bug and
leave it unfixed.
Use the evidence already available, even if the cause is unknown.
Don't investigate further, open the implementation, reproduce the bug, run tests, plan a fix,
edit code, or delegate work to fill gaps in the note.
If the user separately asks you to do something first, such as running one check, do just that
and include the result.

## What is the recipient picking up?

Start with the requested outcome and why it matters.
Treat arguments to the skill as the recipient's task unless the user assigns a step to you.

- **A separate follow-up.** Extract just the context needed for that task.
  For a bug, give the observed behavior, what was expected and why, the known trigger and impact,
  and any useful starting point already identified.
  Say what remains unverified.
  Leave out unrelated progress on the original task.
- **The current task.** Explain where work stopped, what changed, which checks ran and what
  they established, and what remains to do.
  Preserve decisions and their reasons, including why an obvious alternative failed or was rejected.
  If the user asked for ongoing TicGit tracking, include the selected store, known ticket IDs
  and titles, and any limits on updates. Use what you already know without querying the tracker.
  Name any blocker and the next useful step.

Keep the user's requirements and limits distinct from your suggestions.
Label suspected causes as such.
Include the relevant revision and any uncommitted work the recipient needs, when known.
Point to existing evidence by path, revision, or link when the recipient can reach it.
Otherwise include the essential details directly and say what's unavailable.
Flag state the recipient should recheck before acting.
Omit secrets, personal information, and unrelated conversation.

## Deliver the note

- Honor an explicit request for inline text or a particular path.
- Otherwise, use the user's configured local directory for handoffs.
- Without a configured directory, return the Markdown inline by default.
  If the user asked for a file, use a private temporary file outside the checkout.

For a file, verify the saved text and return the path. Mention when a temporary file can disappear.
If saving fails, return the note inline and explain why.

That completes the handoff.
A handoff alone doesn't authorize sending the note, filing tickets, changing task status,
or starting or ending a session.
Continue other work only within its original scope.
