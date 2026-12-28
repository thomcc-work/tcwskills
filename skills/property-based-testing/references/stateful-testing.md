# Testing sequences of operations

Use one instance for the whole sequence and a fresh one for each new trial, including replays
and attempts to shrink a failure.
The first choice exposes state left behind by earlier operations.
The second makes the sequence reproducible on its own.

## Model what the caller sees

For a store with a write-through cache, a plain map can describe what each read should return.
If a write leaves a stale cache entry behind, the model will still return the new value
because it has no cache to invalidate.

For each operation, give the model and the real implementation the same arguments.
Compare return values, errors, and observable effects as the contract requires.
An attempted operation can fail after changing state. Model the promised effects of failure.
Keep preconditions and expected transitions independent of the implementation's answer.
If it silently drops a write, a generator that asks it which keys exist may never try to read that key.

Keep the model simple even if that makes it slow.
A full scan can check an index on small datasets.
Use separate cases for behavior that depends on size.
If the contract permits multiple outcomes, compare only the required behavior.
For example, two priority queues can return different items tied for first place.
Check that the returned item was present and had maximal priority, then remove that item
from the model.

## Make operations interact

With independent 64-bit keys, a test can run thousands of writes and reads without ever
reading a value it wrote.
Draw some keys from a small pool and reuse them across operations.
Keep fresh keys for misses and growth. Vary the values so an old result is distinguishable.

```text
put("red", 1)
get("red")       -> 1
put("red", 2)
get("red")       -> 2
```

Generate histories that include overwrites, removal and reinsertion, and reuse after errors
when those operations are supported.
For a small operation set, try all short histories over a few values.
For longer ones, mix freely chosen operations with sequences that establish a needed precondition.
Inspect actual traces. How often did a read follow an overwrite of a previously read key?

An observation can change the behavior you want to test.
Reading after each write can flush a buffer, warm a cache, or trigger lazy cleanup.
Also try several writes before the first read when callers can do that.
A sequential history alone cannot establish what happens under concurrent access.

## Keep failures replayable

Generate operations as data so you can print, replay, and remove steps.
If later operations need a handle created earlier, use a symbolic name or choose from the live
handles in the model. Resolve the same choice for both implementations.
For a possible security defect, [check the rule with a benign sequence](interpreting-failures.md)
where practical. Avoid recreating an exploit just to reduce the case.
When shrinking, recheck that the shorter sequence is legal and still fails for the same reason.
Dropping the create step and getting "unknown handle" doesn't reproduce a wrong read.
Save the reduced operations and their arguments, including any choices needed to replay them.
