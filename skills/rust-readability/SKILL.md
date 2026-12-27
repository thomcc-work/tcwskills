---
name: rust-readability
description: >-
  Use when writing, changing, or reviewing Rust code, including tests, rustdoc, comments, error
  messages, and logs. Choose idioms that make the behavior easy to follow.
  Skip tasks limited to formatting, manifest edits, or explaining existing code.
---

# Rust readability

Use the crate's idioms and supported Rust version.
What could a reader miss about when an expression runs, what it returns, or how long a value
stays alive?
For names and helpers, [read the call site](../coding-judgement/SKILL.md#read-the-call-site).
Keep edits within the requested change. In a review alone, explain the difficulty and suggest a fix.

## Let the reader follow the operation

Suppose the first `port=` setting wins. If its value is malformed, report the error.
In this version, what stops the search?

```rust
settings
    .iter()
    .find_map(|s| s.strip_prefix("port=").map(str::parse::<u16>))
    .transpose()
```

For `"port=oops"` the closure returns `Some(Err(...))`, so `find_map` stops.
Separate the search from the parse and the reader can see that the first setting wins
before they even get to the error handling.

```rust
fn port(settings: &[&str]) -> Result<Option<u16>, std::num::ParseIntError> {
    let raw_port = settings.iter().find_map(|s| s.strip_prefix("port="));
    raw_port.map(str::parse).transpose()
}
```

With `["port=oops", "port=80"]`, both versions return an error.
A rewrite that skips failed parses with `.ok()` inside `find_map` would quietly select port 80.

Keep chains that already read in order. There's little to gain by expanding `strip_prefix`
into a prefix check and a slice.
If a parse error needs the line number and the offending text, try a loop with an early return
so both are in reach where the error occurs.

Use `?` and `let ... else` when successive checks would bury the main work inside nested branches.
In nested loops, `continue 'records` can make it clear that one bad field skips the whole record.

Keep a `match` when seeing the cases together explains the rule.
If the expression you're matching spans several lines, prefer to bind it to a local first.
Check that the new binding preserves which values move.

## Check when work happens

When moving an expression, check what runs on each path and when temporaries drop.
Even with `ready` false, `ready.then_some(queue.pop_front())` calls `pop_front`.
Use an `if` when it makes a conditional side effect easier to see.

Sometimes a binding matters even when the value hardly needs a name.

```rust
// A job can submit more work to this queue.
let job = queue.lock().unwrap().pop_front();
if let Some(job) = job {
    run(job);
}
```

The guard drops at the semicolon, so `run` can lock the queue again.
Folding the call to `pop_front` into the `if let` would keep the guard alive through the body.
With `match queue.lock().unwrap().pop_front()`, the guard also lives through the selected arm.

## Decide what a new variant or field should change

If a new variant should prompt a decision, spell out the cases in the `match` so the compiler
points to the decision when someone adds one. A wildcard fits when the rule covers every other
case, including future ones. For example, `matches!(event, Event::Quit)` answers a question
about that one variant.

Apply the same test to `..` in a struct pattern. Suppose a disk cache persists each entry's key
and value. It can ignore the time of the last lookup. Should it ignore a future expiration date?

```rust
let Entry {
    key,
    value,
    last_hit: _,
} = entry;
```

With `last_hit: _` and no `..`, adding a field forces a decision about whether to persist it.
If a maintainer might simplify the pattern, explain why the field list is exhaustive.
Use `..` when other fields really are irrelevant, as in a function that only needs the key.

If several helpers take an entire enum and immediately reject all but one variant, consider
matching once and passing that variant's payload to the helpers.

## Group related items

Keep a type's inherent methods together, preferably in one `impl` block.
If different trait bounds or feature flags make separate blocks clearer, keep them adjacent.
For items [used in one place](../coding-judgement/references/code-structure.md#arrange-definitions-for-the-reader),
consider a function-local `use`, `const`, helper function, or error enum.

## Choose a Rust interface

Use `Client::connect` when the call establishes a connection and reserve `Client::new`
for ordinary construction. A test fixture alone is a poor reason to implement `Default`.

When an operation updates one value, try a method on that type.
`decoder.feed(bytes)` makes the changing state clear.
An enum can clarify a
[positional argument](../coding-judgement/references/code-structure.md#make-arguments-and-results-readable).
Compare `write_snapshot(path, true)` with `write_snapshot(path, IfExists::Replace)`.

If a closure only forwards its argument, see whether a method or constructor already fits,
as in `lines.map(Record::parse)`. Keep the closure when it captures useful local context.

Reserve `Deref` for wrappers that should behave like their target and are cheap to dereference.
It makes implicit coercions and access to the target's methods part of the wrapper's API.
If you only want to expose a few operations, give the wrapper those methods directly.

When [splitting up a loop](../coding-judgement/references/code-structure.md#choose-functions-helpers-and-modules),
look at who decides when to stop. A tree walker knows how to visit each node.
A visitor knows when it has found what it's looking for.
Returning `ControlFlow` from the visitor makes that division explicit.

Before adding a trait just to force short writes in tests, try taking `impl Write` where the
writes happen. A test writer can accept a few bytes per call.

## Explain the contract in rustdoc

Say what `None` means, which failures produce `Err`, and what can change even on error.
For the parser above, `Ok(None)` means the setting was absent. A malformed port is an error.
Keep [implementation comments](../coding-judgement/references/code-structure.md#distinguish-guarantees-from-details)
beside the code, as in the queue example. The comment explains why the guard's lifetime matters.

Document what callers of an `unsafe fn` must guarantee in its `# Safety` section.
Put a `// SAFETY:` comment immediately before each `unsafe` block.
Explain how this code meets the safety requirements of the operations inside.
If a safe caller can violate one, a warning in the docs won't make the API sound.
For example, checking that a byte slice has four bytes tells us nothing about whether its
address is aligned for `ptr::read::<u32>`.

## Check errors and logs

Before using `expect`, check
[what rules out failure](../coding-judgement/references/failures-and-recovery.md#decide-what-can-fail).
State the invariant in the message. For example, `"the heap still contains the item we just pushed"`
explains more than `"pop failed"`.

If a wrapper exposes a cause through `Error::source`, check the
[rendered error](../coding-judgement/references/failures-and-recovery.md#diagnosability).
Does the wrapper's `Display` repeat a cause the reporter already prints?

If an error constructor takes `impl Into<String>` and stores the message, pass `format!(...)`
directly. With `&format!(...)`, converting the borrow back into a `String` copies the message.

Read the [log message](../observability-instrumentation/SKILL.md#write-log-messages) as emitted,
including any fields that the logging macro formats separately.
