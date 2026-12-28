---
name: use-a-library
description: >-
  Check for a standard-library function, dependency, local helper, or structured result before
  implementing common nontrivial logic such as parsing, traversal, date handling, diffs, retries,
  or serialization.
---

# Use a library

## Check what reaches the caller

Identify what the caller receives, which result or failure it needs, and any runtime or compatibility constraints.
The data may already contain the answer. Suppose a checker receives a parser error with a source span, renders
the error to text, then extracts a line number for an editor link. Passing the span to the editor removes both
the conversion and the need for another parser. If the checker receives only source bytes, it needs to recognize
the document first. Look for a parser that accepts that language and exposes the required span.

Search by behavior and data shape. Keep proprietary code and internal names out of external queries.
Check the standard library and runtime, current dependencies, and existing
local helpers and their callers. For parsers or writers, check [which component interprets the
data](../coding-judgement/references/language-boundaries.md).
A direct `map` or `filter` needs no search.

If existing options fall short, consider adding a maintained library.
Give established implementations extra weight for tasks that are difficult to get right.
For a complex file format, weigh the cost of handling edge cases and future format changes
against the cost of the dependency.
A small local implementation can still be cheaper for a simple operation.

## Verify the fit

Check the supported interface and runtime requirements of the version the project actually uses.
In the checker example, the parser has to expose its span to *this caller*. A public API in the underlying
library does not make a tool's private modules public. If using the result requires a downstream patch, access
to private implementation details, or a fork, include the maintenance cost when weighing that option.

Among suitable libraries, prefer one already in the dependency tree, even transitively.
Check that the library supports independent callers.
A helper package maintained solely for its parent library may change in lockstep with it.

For a dependency change, use [dependency review](../dependency-review/SKILL.md) and the project's package manager.
When implementing, use the selected solution in place of parallel implementations of the same operation.
Exercise it through its real caller. If custom logic is necessary, identify the concrete requirement the existing
options cannot satisfy and implement what's missing.
