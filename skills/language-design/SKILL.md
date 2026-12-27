---
name: language-design
description: >-
  Design or critique the semantics, notation, composition, or reuse of a programming language, DSL,
  rule notation, or behavioral configuration format. Includes deciding what belongs in the language
  and what belongs in its evaluator.
---

# Language design

Design for the person who will read, write, and change programs in the language.
Start with what a real program should make easy to say and what should be hard to say by accident.
A rule table can be a program even if its syntax is YAML.

## Write programs before a grammar

For a new language, try a common declaration, a change authors should be able to make locally, and
a case where features must interact.
For a focused critique, choose the example that could change your judgment about the construct in question.
Write or read the example in the actual notation and trace it from input to observable result.
Show the programs first if the user asks for examples.
Keep a design sketch at that stage unless the user asks for a specification or implementation plan.

Compare a proposed language or feature with the smallest credible alternative, such as ordinary data,
an existing construct, or a library in the host language.
If each row merely selects a bespoke function, would a menu suffice?
Do authors need to express new behavior without changing the evaluator?
Conversely, do not move a search algorithm into the language just because some of its decisions
belong in the rules.
When a precedent could change a choice, compare how it expresses and evaluates the same example.
Borrow the distinction that helps without assuming you need the whole mechanism.

## Check how constructs work together

Look for something one construct establishes that another can use.
For each proposed primitive, ask what it accepts, what it yields, what it preserves, and what other
construct can consume the result.
Orthogonality helps when an unrelated edit should leave behavior unchanged.
Composition helps when a combination can do something neither piece can do alone.
Neither requires that every combination be legal.

Read each symbol in context.
Does it name an input, a value already computed, a request to compute one, or a policy for choosing
among results?
Give the same relationship a recognizable form wherever it occurs.
Offering another result, enabling an evaluator pass, and retrying an operation are different decisions
even if all three look "optional."
Add a distinction to the notation when it lets a reader predict a different result.
Separate implementation types alone don't justify separate syntax.

What happens when two rules match, when a preferred result is impossible, when no rule applies,
or when a result can become another rule's input?
If more than one caller needs a rule, distinguish what it means from where or when it runs.
Trace the callers to check they really supply the same kind of value.
A shared rule name alone tells you little about reuse.
Leave implementation details in the evaluator when authors can already express and predict the result.

## Read the notation as a newcomer

Walk someone through one useful program in the order they need to understand it.
Say the hardest line in plain language or another language.
What did you have to add that the program didn't say?
Change one consequential fact or read the same rule from a different caller's perspective.
Predict what changes and what stays the same before revising the notation.
If a comment explains a genuine consequence, put it beside the relevant line.
If it gives a symbol a second meaning, fix the notation.

For example, suppose a report starts with columns `qty` and `price`.
The author wants to prefix every visible heading and sort by the computed total.

```text
derive total = qty * price
drop price
label * with prefix "order_"
sort by total
```

What does `*` range over?
Building the headings from the original input brings back `price`.
Taking only the original columns that survived leaves out `total`.
The operation needs the columns at this point in the program, including computed ones.
It changes their display labels to `order_qty` and `order_total` while leaving `total` available to
the sort under its existing name.

Use the revised rule to make a new prediction.
If the author moves `label` to the start of the program, should the new column get the prefix?
Applying the operation to the current columns leaves its heading as `total`.
A rule for formatting the final report would give it the prefix.
Report any unresolved interaction that would make two reasonable readers predict different outcomes.
