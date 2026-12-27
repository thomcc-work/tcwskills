---
name: tighten-prose
description: >-
  Polish wording, rhythm, and clarity in short passages of existing prose, including docs,
  prompts, and skills. Skip generated files and policy consolidation. Use holistic-writing for
  whole texts or missing explanations.
---

# Tighten prose

Revise the requested passage within the explanation it belongs to.

## Revise locally

1. Read the requested passage and enough surrounding text to understand its reader, intended voice, and role.
   Do not expand a local request into a document-wide rewrite.
   When editing prose source, follow the [documentation conventions](../holistic-writing/references/documentation-placement.md).
2. Improve wording and cadence. Use the [worked editing techniques](#work-on-the-reading-problem)
   when a sentence takes two readings, a paragraph loses its subject, or its takeaway feels empty.
   Join, split, or rewrite sentences when they read better, not merely to shorten them.
   Preserve useful emphasis, precise domain terms, deliberate casing, fragments, and idiom.
   Apply vocabulary bans by meaning rather than word matching.
   Prefer [concrete descriptions](../holistic-writing/references/editorial-pass.md#prefer-concrete-descriptions-to-unnecessary-terminology)
   to unnecessary terminology, including ordinary words used with an unexplained specialized meaning.
   Use [descriptive names](../holistic-writing/references/editorial-pass.md#use-descriptive-names)
   for references in prose, preserving established identifiers.
3. Preserve meaning, conditions, authority, warnings, exact tokens, quoted output, commands, paths, and links.
   Do not remove evidence or requirements, invent facts, move sections, or change the explanatory plan.
4. Read the complete revised passage in context and compare it with the original as prose.
   Restore anything that sounded better before; leave the passage unchanged if no edit earns its cost.
   Explain consequential choices and any unresolved issue.

If the problem requires different content, organization, or a developed explanation, flag the broader work.
Use a dedicated skill when it covers the requested work. Otherwise use [holistic writing](../holistic-writing/SKILL.md).
Keep your conclusions within the passage you reviewed.

## Work on the reading problem

### Test the first reading

Read the sentence from the beginning and notice where a reader could take it the wrong way.
In "The files copied to the staging directory replaced the originals," *copied* can look like the main
verb until *replaced* arrives. Compare "The files that were copied to the staging directory replaced the
originals." The extra words tell the reader how to read *copied* before they reach *replaced*.
Keep a shorter form when it reads cleanly the first time, as in "Open the files listed below."

### Follow the subject through the paragraph

When clear sentences form a difficult paragraph, look at their openings. What does each sentence pick up
from the preceding one, and what does it introduce? Try putting the connection near the beginning and
saving the important new information for the end. Even a switch to passive voice can help the reader
keep following the same subject. Compare both versions in context.
See the [build example](../holistic-writing/references/reading-examples.md#follow-the-unchanged-output).

### Test an apparent takeaway

When a sentence sounds like a maxim or insight, restate it in plain, literal words. What does it add?
If it only gives the preceding sentences the sound of a conclusion, try reading the paragraph without it.
See the [caching example](../holistic-writing/references/reading-examples.md#paraphrase-the-takeaway).

## Name the distinction directly

> SQLite’s in-process architecture, for example, represents a different paradigm from a daemon-based database design.

Compare:

> SQLite runs in-process instead of as a daemon.

The revision names the same engineering contrast without making it sound grand.
Use the contrast to guide judgment, not to impose this style on every passage.

## Delegate the bounded pass

Prefer a subagent for a useful batch of passages or independent wording judgment.
Apply an exact replacement or an edit smaller than its handoff directly.
Supply the exact passage, necessary context, and requirements to preserve.
The worker follows the workflow directly without further delegation; the parent reads its revision before its report.
If a useful delegation is unavailable, perform the local pass directly and report that limitation.
