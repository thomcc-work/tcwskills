# Testing with evidence

Use this guide to review a system and its tests, to add or change tests, or to decide how to
check a result.
For [independent property design](../../property-based-testing/references/exploration.md),
derive the properties from the public interface and caller requirements before reading the
implementation or tests.
Follow existing test patterns and reuse the project's fixtures, helpers, and runners when
they suit the behavior under test.

## Verify a security fix

For exploitable or plausibly exploitable defects, start with the available evidence and inspect
how the code enforces the required behavior.
Prefer a benign test that exercises the same rule at the relevant boundary.
For example, check how a URL builder encodes ordinary text that needs escaping.
A test of the builder alone leaves open whether every caller uses it.

When the checks below call for a reproducer or saved input, use the benign case where practical.
Avoid constructing or running an exploit just to demonstrate the original failure.
Distinguish what inspection and tests establish from what remains unverified.

## Review a system and its tests

For code, APIs, prompts, policies, and workflows, look for required behavior with no test and
tests that enforce a rule the specification leaves open.
Before attributing a failure to a patch, check how the base revision handles the same case.
Did the patch introduce the failure, change its trigger or consequence, or leave it as it was?
In the finding, say what you reproduced, what you established by reading the code, and what
remains uncertain. A review can report a missing case without editing tests or accepting a new
snapshot. Follow the [test isolation rules](#isolate-and-register-tests) when running either version.

## Choose the test shape

Start with the part of the change where a plausible mistake would matter.
If two interpretations seem reasonable, find an input where they predict different results.
Check the result against the requirement on both sides of a boundary and at the boundary itself.
Use distinct values when order or identity matters. A palindrome can't reveal a missed reversal.
Two identical streams can't reveal a swap.

Use examples for specific regressions and an exhaustive table for small finite choices.
When the same rule covers a wide range of inputs or histories, use
[property-based testing](../../property-based-testing/SKILL.md) to generate and check cases.
If later calls depend on earlier ones, try enumerating short sequences over a few values
before sampling longer ones.

Look for an existing [fuzz target](../../fuzzing/SKILL.md) when the change affects how inputs
are interpreted.
If the new behavior would otherwise go unchecked, extend the target and run it for a limited
time or number of cases.
Write new cases and failure artifacts to a disposable directory.
If the runner can modify the seed corpus, give it a copy.
Consider coverage-guided fuzzing when small variations can take many different paths through
the code. Check the result on those paths, including successful ones.

Skip tests that only confirm how the language or framework works.
To check that an endpoint is reachable, send a request through the application's router.
If the test registers the route itself, it can pass even when the application omits the route.

Separate meaningful business logic so it and its likely failure cases can be tested.
Prefer running most of the system in memory so generated tests can cover many cases cheaply.
If correctness depends on how the database behaves, run the real database in memory when
practical. A mock can miss the very behavior the test depends on.
It often helps to separate the code that decides what to do from the code that does it.

Ask what would happen if the operation returned success and did nothing.
If `request_flush()` only promises to enqueue work, observing the request reach the queue is enough.
For a test of the flush itself, a queued request proves too little.
Check the data where the reader expects to find it.

Look for existing fixtures and ways to trigger the failure before adding a test hook.
If only tests supply an alternate implementation, keep that choice close to the operation
under test. When the reason for it would be hard to infer, explain which case it lets a test force.

Keep related fixture values consistent unless the inconsistency is the case under test.
For a truncated record, start with a valid record and remove a byte so the length field still
describes the original payload. Use obvious placeholders for unrelated details.

## Execution and case coverage

### Isolate and register tests

- Treat smoke tests, trials, and probes as tests even when they invoke setup or production entrypoints.
  Use owned disposable resources for mutations.
  Without explicit authorization, tests must not modify the working checkout's source files or tracked artifacts,
  real user state, or shared services.
  Use real state only when disposable state cannot establish the behavior being tested and authorization covers the exact mutation.
  Check regeneration in temporary storage or check-only mode; a freshness check must not repair the artifact it checks.
  When a test launches a production entrypoint, inspect inherited inputs that select files, sockets, services, or credentials.
  Explicitly replace or remove those inputs unless the test intentionally supplies an owned disposable resource.
  A private HOME does not redirect explicit destinations; preserve inherited inputs the test deliberately needs.
- Register suites you keep with the project's top-level test command, by default or through
  a documented opt-in mode. Verify that the command discovers and runs them.
  Report missing prerequisites and skipped tests separately from passing checks.

### Select and verify case coverage

- Make a failing case easy to identify and rerun. Named tests or individually reported table
  entries both work. If the requirement applies to every registered format, iterating over the
  registry includes new formats automatically. Keep the expected behavior independent of the
  implementation, and check required registrations separately if an omission would hide a case.
- Inspect which generated cases reached the checks after filtering or deduplication.
  Verify that the intended input classes and interactions occurred.
  Pin required cases that sampling might miss. Record failing inputs for replay and reduce them
  to small regressions where practical.
- For reports whose observed set may omit required items, see the [population example](testing-examples.md#coverage-and-required-populations).
- Use golden tests with thoughtful fixtures at a consumer-meaningful layer; one shared check function should make cases easy to add and review.

## Expected behavior and regression evidence

### Establish an independent oracle

- For ports or rewrites that must preserve behavior, identify the reference implementation or pinned test revision and compare both implementations on the same cases. Keep reference expectations separate from output generated by the proposed implementation. Record intended divergences against the governing requirements; ask only when accepting a divergence would change those requirements. Treat formatting normalization separately from changes to values, error behavior, or which cases qualify.
- When an unoptimized implementation is proposed as an oracle, see the [remembered-renames example](testing-examples.md#reference-behavior-and-remembered-renames).
- Establish expected behavior before using a passing test as evidence of correctness.
  Identify the concrete source for each expectation: a governing requirement, external specification, reviewed fixture, or independent consumer.
  Existing tests, docstrings, snapshots, and current output can repeat the same defect; agreement alone is not independent confirmation.
  When a test fails, determine whether the code, expectation, or specification is wrong before changing it.
  Do not change expectations solely to match current output or obtain a passing test.
  If the evidence does not settle the expected behavior, report the uncertainty and ask when resolving it requires a requirements decision.

### Design useful regression tests

You can explore what the tests might miss without knowing a failing case in advance.
Keep temporary experiments isolated.

When deciding what to keep, ask what confidence each test adds.
Tests that cover the same code can explore different inputs, check results independently,
exercise different layers, or make failures easier to diagnose.
A fixed example can protect a known boundary while a property test explores related inputs.
Avoid repeating the same check under equivalent conditions without a reason.

Apply these checks to tests you plan to maintain.
For [security fixes](#verify-a-security-fix), prefer benign cases in place of direct exploit inputs.

- Tests should give confidence to change the code: catch behavior that differs from what the consumer requires while permitting refactoring. Do not mirror implementation constants in tests.
- Do not mechanically update tests that assert implementation text, constants, or structure. When such a test breaks, identify the consumer-visible regression it prevents; replace it with a behavioral test, or delete it if no practical test protects that behavior. An existing test is not evidence that it is valuable.
- For a new or changed test, name a realistic regression and a valid change the test must allow.
  Verify the test fails for the expected reason on the affected revision or with a
  [plausible mistake](../../mutation-testing/SKILL.md) in a disposable copy.
  If that would require an exploit, explain what you could verify and what remains uncertain.
  Ensure the experiment stays isolated even if the altered code chooses the wrong destination.
  Distinguish reproducing a reported failure from showing that the test catches a related mistake.
  When expected values depend on mutable configuration or dependency behavior, exercise the valid
  change within the supported modes or explain why the contract fixes those values.
- When a reported bug escapes passing tests, identify what they missed about the input,
  action sequence, or expected result.
  Keep a regression that catches the mistake and repair the gap in the table of cases,
  generator, or oracle that let it through.
- When several conditions determine acceptance, selection, or a lifecycle transition, build a small decision table from the requirements. For each independently significant condition, include two feasible cases that differ only in that condition and produce the required difference in observable behavior. Record coupled or infeasible combinations. Add interaction cases justified by the contract or observed failures; independent-condition pairs do not establish interaction coverage. Derive expected results independently of the implementation. The table can live in parameterized test cases; no separate artifact is required. This checks the declared decision model, not instrumented code coverage.

## Consumer and integration boundaries

### Validate consumer behavior and resource selection

- Validate the test oracle against the consumer's actual behavior. A mock accepting generated Docker arguments does not establish that Docker can mount them. Check equivalence and cardinality when relevant: distinct occurrences, objects, refs, paths, or owners must not collapse because normalized text or fingerprints match. If no reliable oracle is available, record that validation limit rather than reporting that the tests protect the invariant.
  When a consumer can fall back or serve the same bytes under several modes, check which mode or resource it selected; a successful round trip alone may hide the wrong selection.
  For cancellation results that select the caller's next action, see the [timer example](testing-examples.md#cancellation-and-return-values).

### Exercise transport and lifecycle boundaries

- For byte-stream consumers whose contract gives read-chunk boundaries no meaning, vary the partition of the same ordered bytes into legal chunks.
  Include splits within encoded characters or framing, where applicable, and multiple records in one chunk.
  Check contract-defined content, record order, and completion/error behavior without requiring identical callback batching or timing.
  Check incomplete EOF against the contract separately from complete-input partitioning.
  For real-transport tests, verify that intended boundaries reach the reader.
  Separate writes or sleeps alone do not establish read boundaries.
- When a change binds a discovered resource to an owner, test both sides of that lifetime.
  Verify that the existing owner consistently uses its selected resource despite unrelated ambient changes, and that a new owner observes a new selection.
  Verify that intentionally dynamic inputs still change within the existing owner's lifetime.
  Exercise the binding through the subprocess or protocol boundary where the resource is actually used, when one exists.
  For subprocess selection, vary inherited resource selectors as well as explicit arguments and working directory; they may override the apparent selection.
  Lookup-count assertions alone do not establish correct resource selection or freshness.
- For content-freshness guarantees, replace a resource while retaining its path or selector and any metadata used as a proxy for content.
  Include feasible equal-size, equal-time replacements and check the content delivered to the consumer, not just cache invalidation counts.
- For discovery caches, add a previously absent higher-priority candidate without changing the old selected resource.
  Where the contract requires rediscovery, check that the new selection reaches the consumer even when its timestamp is older than the cache.
- When behavior is assembled from multiple producers, test the complete consumer-visible result and make the original failure recur when any producer duplicates or omits an entry.
- When overrides can change output shape or identity, test those transitions as well as same-form value changes.
  Where the contract requires replacement, verify that winning effects appear and obsolete effects from losing definitions are absent.
  For example, switching an alias between a command abbreviation and a differently named shell abbreviation must not leave both forms.

### Build integration tests through real interfaces

- Start integration testing with one small workflow through the normal production entrypoint and a fresh disposable fixture.
  Reuse automatic build and artifact selection when the entrypoint already provides it.
  Do not ask the tester to reconstruct private cache paths or pass manual selection flags instead.
  Pass each output from its producer to its consumer through the intended native interfaces;
  for example, pass a CLI a small valid input snapshot rather than adding a fixture-JSON API.
- Keep functional smoke tests separate from precise edge-case tests.
  Check command success and resulting contents or history in the smoke test;
  use separate controlled tests at the boundary required by the guarantee for in-flight cancellation, strict interleaving, or overlapping database commits.
  Choose unit, component, or integration tests as appropriate; retain actual OS or provider acceptance tests where the guarantee requires them.
  A sampler missing a short-lived process does not establish command failure.
  Successful concurrent loops do not establish those precise ordering guarantees.
  Do not compare monotonic timestamps from different kernels.
- Allow temporary probes or fixture-specific adapters only to resolve a demonstrated uncertainty or prerequisite; a future integration TODO is insufficient. Preserve probes that establish acceptance as regression tests; one-off uncertainty probes need not persist. Do not promote temporary implementations into production interfaces.

## Failure paths and lifecycle cases

### Test failures and concurrent lifecycles

- At failure boundaries, check what the real provider changes before it throws.
  A mock that throws before mutation cannot establish post-failure state, retry, or restore behavior when the provider mutates first.
- When a failed write must preserve earlier data, seed each protected destination with a distinct,
  nonempty value. Trigger the failure and read each value back. Checking only that no new export
  exists would also pass if the old one were deleted. Compare exact bytes when the format promises
  byte preservation and logical values when it promises the same contents.
- Test both failure directions: accepting invalid results and losing required valid results. Include representative non-special-cased inputs where general behavior is required. For bounded algorithms, test forced work separately from branching work; small fixtures must not conceal the required input-population constraint. Preserve validation and publication constraints rather than relaxing them for a passing test.
- Make example tests read as a meaningful narrative about important edges and costly regressions.
- State concurrency requirements as states and ordering, independently of the callbacks used to pause the fixture.
  Assert the precondition that makes a race valid before starting or releasing a competing operation.
  When upstream moves a callback, move the fixture only if it still proves the same guarantees about who owns work, when work is allowed to start, and how it is cancelled; otherwise resolve the behavior change first.
  For replacement or debounce semantics, run a superseded callback after scheduling its replacement, including successful and failed cancellation.
  Check that obsolete work neither publishes effects nor clears the current work's ownership.
- For public refactors, check every supported import and invocation mode from the repository root in a clean interpreter; test discovery or an injected module path does not establish that callers can reach the package.
- When the user rejects a design, stop implementation that depends on it; continue independent authorized work.
  Restate which component is responsible for what under the revised design before resuming dependent implementation.
- When claiming that a change fixes an observed failure, compare baseline and candidate from the same pre-failure state.
  For [security fixes](#verify-a-security-fix), compare the behavior you can check safely.
  Otherwise verify that the baseline reproduces the failure.
  Judge improvement by observable behavior.
  Identify other differences that could explain the result, including test setup, dependencies, model versions, and randomness.

## Review and workflow routes

Use [review evidence standards](../../completion-audit/references/review-evidence.md) to determine what the checks prove.
For explicitly authorized autonomous work, [autonomous-work](../../autonomous-work/SKILL.md) owns run continuity and acceptance order, not test construction.
