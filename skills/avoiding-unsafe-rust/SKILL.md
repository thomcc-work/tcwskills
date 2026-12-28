---
name: avoiding-unsafe-rust
description: >-
  Avoid introducing unsafe Rust or simplify existing unsafe code during design, implementation
  or review. Use for Rust FFI, system calls, raw pointers, byte casts, manual initialization,
  process environment changes, pinning and unsafe Send or Sync implementations.
license: Apache-2.0
---

# Avoid unsafe Rust

What does the caller need that safe Rust can't express?
Start with one operation and the conditions that make it sound. Look for a way to enforce
those conditions with the types, ownership or control flow the program already has.
In a review, suggest the change and explain its trade-offs. Leave the code alone unless asked to edit.

## Try the safe operation first

Suppose a parser reads a little-endian length from the beginning of a packet.
A pointer cast makes you account for alignment, initialization, bounds and byte order.
A checked slice and a conversion express the operation directly.

```rust
fn packet_length(bytes: &[u8]) -> Option<u32> {
    Some(u32::from_le_bytes(*bytes.first_chunk()?))
}
```

This returns `None` on short input. If the caller needs a decoding error, preserve that distinction.
Check the crate's minimum Rust version. Older code can use `bytes.get(..4)?.try_into().ok()?`
to obtain the array. When changing existing code, check the behavior callers rely on,
including failures such as a truncated packet.

Look for a [standard API, existing dependency or local helper](../use-a-library/SKILL.md)
that preserves the required behavior. Check the actual contract of any wrapper, including
what its safe callers can do. For a new dependency, follow [dependency review](../dependency-review/SKILL.md).

- For C or JNI calls, OS handles, memory mapping or process setup, check
  [what the foreign interface guarantees](references/foreign-interfaces.md) before converting a
  pointer to a reference or taking ownership of a resource.
- For binary formats, zeroed storage, pointer arithmetic or partial initialization, check
  [which bytes can be read and which values can move](references/memory-layout.md).
- For thread safety, shared memory, device registers and pinned fields, check
  [who can access or move the value](references/sharing-and-pinning.md).

## Change how the caller gets the result

- Prefer slices, `get`, `split_first` and `split_first_chunk` to unchecked indexing.
  Use string operations such as `str::to_ascii_uppercase` to retain UTF-8 validity.
  Keep ordinary parsing, encoding, counting and deduplication in safe Rust.
- If a borrow spans too much of a loop, try separating advancement from access.
  For example, `poll_advance` can report readiness and `current` can then borrow the item.
  A field accessor can return a small value like `Field<'a>(&'a Row, usize)` instead of casting
  pointers to satisfy an `Index` implementation. Use tuples for compound keys.
- Handle unexpected inputs as errors. For an internal impossibility, a checked assertion,
  `expect` or `unreachable!` can preserve the invariant without making a mistake undefined
  behavior. Check whether a panic is acceptable at that call site, especially across FFI.
- Pass configuration as arguments or inject an environment lookup in tests.
  For an end-to-end check, set variables on a child with `Command::env` or `env_remove`.
  Rust 2024 makes `std::env::set_var` and `remove_var` unsafe. On Unix, even a library on
  another thread may read the environment. A lock shared only by the tests can't exclude it.

## Check the cost on the path that matters

Start with the safe implementation. Before introducing unsafe code for speed, measure the
bottleneck on representative inputs in an optimized build.
When replacing existing code, point out any added allocation, copy, lock, dispatch or check.
Compare the same operation and inspect optimized code if the decision depends on what the
compiler removes. A bounds check eliminated in a small example may survive in an async loop.

Keep a justified unsafe operation if the alternatives fail a measured requirement.
For example, a loop using `ptr::add` may benefit from in-bounds optimization that a
`wrapping_add` version loses. A benchmark can justify the complexity. It can't prove soundness.

## When unsafe code remains

Keep validation and ordinary control flow in safe code. Limit each `unsafe` block to the
operations that need it. Consider `#![forbid(unsafe_code)]` in modules that need none.

If several sites rely on the same facts, put the operation behind a small API.
Use private fields and state the invariant where the type is defined.
Check every constructor and mutator, including what safe callers can do through exposed fields,
callbacks and trait implementations. If a safe caller can violate the invariant, fix the API.

For example, replacing `unsafe { Aligned::new_unchecked(p) }` with `Aligned(p)` inside the
module leaves the alignment requirement intact and removes the reminder to check it.
Keep the constructor or have it check alignment. Don't bury unchecked caller obligations in a
safe helper or merge unrelated blocks to reduce the number of `unsafe` keywords.

Give every new or changed `unsafe fn`, including private helpers and unsafe FFI entry points,
a self-contained `# Safety` section. State exactly what callers must guarantee and for how long.
Immediately before each block, explain in a `// SAFETY:` comment how this use satisfies the
operation's requirements. Cite shared invariants where they are defined and explain the facts
specific to this call. For an `unsafe impl`, explain how the implementation meets the trait's
requirements. Identify any condition you couldn't establish.

## Attribution

Adapted from [Google's avoiding-unsafe-rust skill](https://github.com/google/rust-skills/blob/c6d134241b9ffa3137e17128b187d0080b03dffc/avoiding_unsafe_rust/SKILL.md)
under the [Apache 2.0 license](LICENSE).
This version revises the examples, groups the detailed guidance by operation and leaves
separate reviews to the user's discretion.
