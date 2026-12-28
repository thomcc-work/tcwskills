# Using cargo-fuzz

Start with the project's fuzz crate, toolchain, and documented commands.
In the usual layout, run `cargo fuzz list` from the directory that contains `fuzz/`.
Read the selected target and its entry in the fuzz crate's `Cargo.toml`.
Check the [cargo-fuzz commands](https://github.com/rust-fuzz/cargo-fuzz) against local `--help`.
If the build needs nightly, use `cargo +nightly fuzz` in place of `cargo fuzz` below.
Ask before installing tools or adding dependencies.

## Choose what the target receives

Use `&[u8]` when the bytes are the input to the API.
Decoding and re-encoding a document in the harness can remove the very spelling you want
the parser to handle.

For an API that takes several arguments, `libfuzzer_sys::fuzz_target!` can accept a type
that implements `Arbitrary`. For example, to test word wrapping, a target taking
`(u8, &[u8])` can use the first byte for a width and the remaining bytes for the text.
For width 7 and the text `red fox`, the seed is `b"\x07red fox"`.
Passing the plain text alone would use the byte for `r` as the width.

Keep test-only types and conversions in the fuzz crate where practical.
If the API requires a positive width, generate positive widths for that check.
Test width zero separately if the API specifies how to handle it.
When arguments depend on each other, use a custom
`Arbitrary` implementation or derive the related arguments from one generated value.
If deriving `Arbitrary` on a production type is worthwhile, keep the dependency optional
and enable the feature from the fuzz crate.

Check a few decoded examples, including short ones.
The target can reject an input before the body runs.
Some [`Arbitrary` implementations](https://docs.rs/arbitrary/latest/arbitrary/trait.Arbitrary.html)
fill missing fields with defaults.
If you need to edit an existing structured value while preserving the rest, the
[Rust Fuzz Book](https://rust-fuzz.github.io/book/cargo-fuzz/structure-aware-fuzzing.html)
shows how `fuzz_mutator!` differs from generating values with `Arbitrary`.

## Inspect, replay, or explore

For potentially exploitable failures, prefer a benign check over replaying or minimizing an
exploit. Follow the [failure guidance](../SKILL.md#replay-and-reduce-failures) before using these commands.

The examples assume a target named `wrap`, a saved file `case.bin`, and a writable
copy of its corpus in `corpus-copy/`.
By default, cargo-fuzz writes artifacts and profiles under `fuzz/artifacts/` and
`fuzz/coverage/` even with a custom corpus. Use a disposable checkout if needed to isolate them.

- `cargo fuzz fmt wrap case.bin` shows the target input's `Debug` representation.
  A typed target can show the arguments. A byte target shows bytes, even if the body
  decodes them further. Formatting doesn't execute the check.
- `cargo fuzz run wrap case.bin` replays that file. Verify that the intended check ran.
- `cargo fuzz run wrap corpus-copy -- -runs=5000` tries mutations with an execution limit.
  Pick a limit that leaves room for new inputs after the initial corpus runs.
- `cargo fuzz coverage wrap corpus-copy` replays the corpus to collect source coverage.
  For each run, start with a fresh `fuzz/coverage/wrap/` so old profiles can't affect the result.
  Inspect `coverage.profdata` with the matching LLVM tools and the binary built for coverage.
  See the [coverage guide](https://rust-fuzz.github.io/book/cargo-fuzz/coverage.html).

## Reduce a failure or shrink the corpus

Keep the original failing file.
Use `cargo fuzz tmin wrap case.bin` to try to reduce it.
Replay the result and verify it fails for the same reason.

`cargo fuzz cmin` replaces the selected corpus directory.
Run `cargo fuzz cmin wrap corpus-copy` only on a disposable copy.
Omitting the directory selects the target's default corpus.
Check [which cases to keep](harness-design.md#decide-which-inputs-to-keep)
before taking any changes back to the project.
