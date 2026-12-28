# Interpreting property test failures

For a possible security defect, start with
[existing evidence and benign checks](../../coding-judgement/references/testing.md#verify-a-security-fix).
Skip replay and reduction if they would recreate an exploit just to confirm the failure.

When replay is appropriate, start with the original input or sequence in a clean state.
Keep the revision, seed, and settings, but also save the concrete case.
Changing the generator can change what a seed produces.
If a failure depends on earlier trials, capture that history and check for leaked state.
Rule out problems in the setup, driver, and environment before blaming the implementation.

Let the framework shrink the case, or remove operations and simplify values by hand.
Verify that the smaller input still violates the same rule.
If a failure disappears, retain the original evidence and report what you could reproduce.

## Ground the property before you trust the failure

Read the specification, types, and documented guarantees and preconditions together.
A type such as `str` can admit values that a documented precondition excludes.
Existing tests can be incomplete or wrong. A function name like `normalize` leaves open
which transformations the caller can expect.

If sources genuinely conflict, use established project authority to resolve the conflict
or report the ambiguity. Do not invent a universal ranking that silently discards one source.

Suppose Hypothesis reports `test_normalize(s='\x00')` failing idempotence for this function.

```python
def normalize(s: str) -> str:
    """Normalize a string to NFC form.

    Args:
        s: Input string (any unicode)
    Returns:
        NFC-normalized string
    """
```

NFC normalization is idempotent and Unicode includes the null character.
If both calls return strings and the second differs, at least one result violates the contract.
If the input must consist of printable ASCII, the first call is outside the contract.
Constrain the generator for this property and test rejection separately if promised.

## Classification

| Symptom | Cause | Action |
|---|---|---|
| Violates a guarantee | Code bug | Show the reduced case, expected and actual results, and the guarantee |
| Input violates a documented precondition | Over-broad strategy | Constrain the strategy |
| Property contradicts the contract | Wrong property | Fix the property |
| Expected result left open | Ambiguous spec | Explain the choice and ask the user if needed |
| Related functions disagree | Possible inconsistency | Check which behavior each promises |

Passing `-1` directly to a helper that requires positive integers doesn't establish a bug in the helper.
If a public entry point must reject negative inputs, test it there.

Include unresolved discrepancies in the report and say what remains uncertain.

## Failure patterns that recur

**A lone surrogate fails to round-trip.** If encoding `'\uD800'` fails, check whether the
encoder accepts arbitrary Python strings or only Unicode scalar values.

**Subnormal inputs can expose range errors.** If the contract admits `x=1e-320`
and guarantees a probability in `[0, 1]`, a negative result violates it.

**Hash and equality must agree.** For hashable Python objects, `a == b` implies
`hash(a) == hash(b)` by the language contract.

**An iterator drops the last element.** Check whether it promises to yield every item
or only complete groups before deciding that it stopped too early.
