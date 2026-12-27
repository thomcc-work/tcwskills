# Designing and checking generators

Start with a few cases that illustrate the rule and ask which parts can vary independently.
For a parser, vary both the data and its spelling. For an ordered collection, vary both the
values and the order in which they arrive. For stateful APIs, [generate histories](stateful-testing.md).

## Construct related inputs together

Draw a document and choose a path from it when testing lookup.
Independent paths will mostly miss. For a missing-path test, change one component
and check that the resulting path really is absent.
Keep the relationship intact during shrinking so a shorter input still tests the same rule.

In Hypothesis, use `st.composite` or `.flatmap` for dependent fields.
This strategy always supplies an index into the list it drew.

```python
@st.composite
def sized_list_and_index(draw):
    xs = draw(st.lists(st.integers(), min_size=1))
    i = draw(st.integers(min_value=0, max_value=len(xs) - 1))
    return xs, i
```

Reserve `assume()` for constraints that are difficult to express during generation.
Heavy filtering wastes the budget and can trigger Hypothesis's health checks.
When varying a configuration option, include an input for which the option should make
an observable difference. Check the result, including whether the caller's choice took effect.

## Exercise both sides of an input boundary

Combine inputs built from the grammar with cases that differ from a valid one in one respect.
The matching encoder may never produce a trailing separator, an alternate escape, or duplicate keys.
Build those cases directly when the format permits them or specifies how to reject them.
Check the required result or error. Only catch errors the contract allows for that input.
Keep a broad generator alongside targeted ones when the targeted cases would omit legal inputs.

## Pin the edge cases you already know about

In Hypothesis, mark important examples with `@example`.

```python
@given(st.lists(st.integers()))
@example([])
@example([1])
@example([1, 1, 1])
def test_sort(xs):
    expected = sorted(xs)
    assert sort_values(xs) == expected
```

Check both sides of relevant cutoffs as well as the cutoff itself.
When behavior depends on size or nesting, add a separate bounded case beyond the sizes
the generator usually reaches. Consider what else has to process that value.
A deep tree might build successfully but exhaust the stack during traversal, copying, or destruction.
Choose sizes that fit the available resources.

## Check what the generator exercises

Run a small sample and inspect concrete inputs and outcomes.
Check that the generator produces what it promises and that shrinking preserves those constraints.
Count how often the behavior under test actually happens, after filtering and early returns.
For a lookup you might see hundreds of hits, all at the root.
Generate paths to deeper nodes and check that more lookups now reach them without losing the
root and missing-path cases. Compare runs with similar budgets.

Use coverage data when available to find code you expected to exercise.
Check that the counters cover the implementation, especially if the driver starts another process.
A line can run without its result ever reaching an assertion.
If the relevant cases execute but wrong answers still pass, improve the check.

## Settings

Choose settings for the input space, per-case cost, and execution environment.
For example, try `@settings(max_examples=10)` while iterating locally, then raise the limit
for cheaper properties or longer runs.

For variable-cost integration work, disabling a per-case deadline can avoid
machine-dependent failures. Retain an outer timeout or another execution budget.
Do not disable a contractual performance bound just to make a slow test pass.
For evidence of which input classes ran and how to replay failures, follow
[testing guidance](../../coding-judgement/references/testing.md).
