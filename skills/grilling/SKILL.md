---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user until you understand the plan and the choices they make. Track which decisions
depend on earlier answers. In each round, ask all the questions the user can answer now without
guessing how another open question will turn out. Number each question and give your recommended
answer. Wait for the user's answers before starting the next round.

Format a round like so:

```
? **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

-> <your recommended answer>

---

? **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

-> <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

After each round, use the answers to decide which questions you can ask next.

Look up facts about the project yourself. Use the current code and docs to make the question specific.
For example, if the code distinguishes a job from an individual attempt, ask what cancelling the job
should do to a pending retry. When a question depends on a project fact, send a subagent with a fresh
context to find it. While it investigates, ask any questions the user can already decide.
Leave decisions to the user, even when you have a recommendation.

Once you've followed up on the decisions and their consequences, summarize what you understand.
Include any question the user chose to leave open.
Give the user a chance to correct it and wait for their confirmation. If they asked only for the
interview, finish there.

If the user also requested an output, use the confirmed decisions, the reasons that affect the
work, and any open questions to produce it. Write for someone who hasn't seen the interview.
Use descriptive names in place of references such as "yes to Q3".

For a single proposed spec, use [holistic writing](../holistic-writing/SKILL.md) and its
[guide to writing selected designs](../holistic-writing/references/design-documents.md).
Use [architecture design](../architecture-design/SKILL.md) during the interview if a design choice
needs investigation. Distinguish what works today from what the spec proposes.

If the user requested an [issue graph](../goal-to-issue-graph/SKILL.md), turn the confirmed
decisions into tasks, dependencies, and checks in the response.
Group related answers around a result someone can deliver and verify.
For example, cancelling a job and preventing its pending retries can be two acceptance
conditions for the same task.
Confirming the interview answers does not authorize filing anything.
Only change tickets when the user specifies the tracker and the changes to make.
For TicGit, [verify the user-selected store](../ticgit/SKILL.md#find-the-existing-store)
before running `ti`. Even `ti list` can create a store. Never switch trackers as a fallback.
