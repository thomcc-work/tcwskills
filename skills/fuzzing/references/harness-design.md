# Designing a fuzz target

A coverage-guided fuzzer saves inputs that exercise new paths and tries variations on them.
The harness translates each input into calls to the code under test.
Check that a small edit to an interesting input can produce another useful case.

## Decide which operations belong together

Share a target when the same examples are useful for each operation and you can tell which
check failed. Two implementations of a formatter can process the same document.
Give unrelated formats separate targets so each can build a useful corpus.

Suppose a document editor's target reads one byte to choose between editing and undoing.
If it returns after that operation, it can never undo an edit made by the same input.
To test the interaction, run a
[sequence of operations](../../property-based-testing/references/stateful-testing.md) on one instance.
For example, edit a document, undo the edit, and check that the original text returns.

## Try small changes to a known input

Suppose you're testing a word wrapper. At width 7, `red fox` fits on one line.
At width 6, the second word should move to the next line.
Can you change the width without changing the text? Can you edit one word and keep the width?

Decode a few short inputs and inspect the arguments passed to the operation.
If the decoder consumes the whole input as text, it might silently supply the default width
on every call. For a new target, reserve one byte for the width and use the rest for text.
Use more bytes if the behavior depends on larger widths.

Check which bytes the decoder consumes.
For instance, LLVM's `FuzzedDataProvider` reads integers from the end of the input.
If you ask for a width byte first, then the remaining text, put the width last in the seed.
For an existing target, [preserve what saved examples exercise](../SKILL.md#choose-inputs-that-reach-the-behavior).

For a sequence, try changing one argument or removing one operation.
If this changes the meaning of every later step, consider fixed-size records for simple
operations or a mutator that edits whole operations.
Use a custom mutator when simpler encodings keep losing structure you need.
For example, to test undo after a series of edits, let the mutator change one insertion
or delete a whole edit while leaving the rest of the sequence intact.
Keep a way to exercise malformed inputs when the interface defines their behavior.

## Make repeated calls independent

An in-process fuzzer can call the harness many times without restarting the program.
Do expensive read-only setup once. Start each input with fresh mutable state.
Finish outstanding work, join threads, and release resources before returning.
Keep routine logging and unrelated I/O out of the loop.
If the behavior depends on a file or database, use an isolated one.

Try a case on its own, then after a different case in the same process.
If the outcomes differ, check caches, pending work, clocks, and random choices.
Verify the harness handles empty and truncated inputs and respects the API's preconditions.
Distinguish a decoding error in the harness from the operation rejecting a valid value.

## Find what the run misses

1. Pick a behavior you expected to see. Replay a small example that should reach it.
   Check the decoded arguments, the call, and the assertion that observes the result.
   If the example fails to get that far, check the harness, build settings, and expectation first.
2. Replay the working corpus. Inspect the relevant source coverage or count how often the
   operation and check run. An execution count alone can't distinguish wrapping text from
   repeatedly rejecting it during decoding.
3. Choose a change that addresses the gap.
   - If only the hand-written case reaches the operation, try it as a seed.
   - If a few literal tokens are missing, try a dictionary.
   - If almost every edit breaks the structure, reconsider the representation.
   - If too few cases finish, check where each one spends its time.
   - If wrong answers pass, improve the [property](../../property-based-testing/SKILL.md#choose-what-to-check).
4. Try one change at a time with comparable budgets and starting inputs.
   To compare two corpora, replay each against the same instrumented build with fresh coverage
   data. Compare which behavior each reached. Fuzzers can count coverage differently.
   If the harness changed how it reads inputs, compare the decoded cases first.
   The same bytes might now describe a different operation.

## Decide which inputs to keep

Corpus minimization tries to keep the same measured coverage with fewer inputs.
Work on a copy and verify the result by replaying it.
Keep explicit regressions separately.
For `red fox`, widths 7 and 8 can take the same branch because both fit.
Only width 7 catches a change from `length <= width` to `length < width`.

To simplify one failing example, [reduce it while preserving the failure](../SKILL.md#replay-and-reduce-failures).

For more examples, see the Trail of Bits
[guide to writing harnesses](https://appsec.guide/docs/fuzzing/techniques/writing-harnesses/)
and LLVM's [libFuzzer documentation](https://llvm.org/docs/LibFuzzer.html).
