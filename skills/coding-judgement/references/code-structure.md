# Code structure

Read when writing or reviewing implementation logic, function names and arguments, helpers,
comments, modules, macros, APIs, compatibility paths, abstractions, or runtime resources.

## Make concepts visible

Write code so a reader can explain its behavior and judge whether it meets its contract.
Choose the representation and operations together. What distinctions must the data preserve for the next operation
to work?[^wirth] Express those distinctions through names, types, and control flow.
Use a clearer name when the information is already there. A name cannot recover a discarded value.

For example, if a file position becomes editor command syntax and is then parsed back into a position, compare
keeping the position intact until the output boundary.
The next stage needs both the filename and the coordinates.
A parser reads `report:12(34)` as filename `report:12`, line `34`.
Re-encoding those fields as `report:12:34` lets a colon-position parser read filename `report`, line `12`, column `34`.
The second parser mistakes part of the filename for a line number. Passing the fields separately preserves the filename.

When storage or transport requires text, define an unambiguous encoding and test that its decoder recovers the
original fields, including punctuation.[^dijkstra]

### Name what the caller can rely on

Read names with the receiver or module the caller sees.
`cache.clear()` may say enough where a standalone `clear()` would leave its target in doubt.
Keep the words that distinguish related values. For example, `requested_timeout` and
`effective_timeout` explain why two durations coexist.
Name a map for what it holds. `jobs_by_id` tells the reader more than `ids`.

Reserve plain constructor names for routine setup.
If construction is expensive, asynchronous, or has surprising side effects, name the operation.
Does `Index.new(path)` open an existing index or rebuild it?
`Index.open(path)` and `Index.rebuild(path)` make that choice explicit.
Offer a default only when it makes sense for ordinary callers.
Give a placeholder that only works in tests an explicit name like `empty_for_tests()`.

Check what the verb promises on success. After `publish_report()` returns, can the caller
send a link to the reader? A guarantee that the report is available lets the caller do that
without knowing how temporary files or renames implement publication.
If the function only queues a write, `queue_report()` describes what succeeded.
Give a caller that needs to send the link a way to wait for publication.
A log saying "report published" belongs where the report becomes available.
Check the names, comments, and messages together after a rename or change in behavior.

State names also suggest who can act. A user might resume a paused job.
If it is waiting for disk space, `waiting_for_space` tells them what has to change.
Use the project's established term when it already conveys that meaning. If the project
has no definition of "healthy", say what you checked, as in `last_probe_succeeded`.

### Make arguments and results readable

What does `true` mean in `write_snapshot(path, true)`?
Overwrite an existing file? Wait for the data to reach disk?
A named argument like `overwrite=true` can settle that question.
If creating and replacing snapshots follow different rules, try `create_snapshot(path)`
and `replace_snapshot(path)`. If that makes several callers repeat the same branch,
let them pass a named policy to `write_snapshot`.
A call like `set_read_only(true)` already tells the reader what the flag does.

A pair is easy to understand when the caller immediately unpacks it into meaningful names.
In a map of file spans stored as pairs of integers, is the second value a length or an end offset?
A small record can earn its place just by naming the fields.
If callers could silently swap values, consider distinct types that catch the mistake.
Likewise, when `columns[:4]` means "the required columns", keep that fact with the column
definitions so reordering them cannot silently change which are required.

When a caller builds a value just to hand it off, see if the recipient can take ownership.
For example, an error can often keep a freshly formatted message without copying the text.

### Show the order of decisions and effects

Consider a filename parser that checks for an existing literal file before and after removing diagnostic quotes.
The checks look redundant if the reader assumes parsing only splits `file:line` text.
If a file named `report:12` exists, both `report:12` and `"report:12"` must select that file rather than line 12 of
`report`.
The checks protect different spellings; expose that precedence through names, control flow, or a short explanation.
Ask what a reader who recognizes the pattern would assume, and where that assumption would fail.
When two interpretations fit the example being used, choose a nearby input that distinguishes them before
simplifying the code.

Keep a chain of operations when it reads in execution order.
If the reader has to work from the inside out, name the intermediate result that matters.
Skip aliases that just repeat an expression.
Early exits can keep a sequence of checks from burying the main work in nested branches.
Keep related cases together when comparing them explains which rule takes precedence.
When moving an expression, check which paths run it, how often, and when they release resources.

Look for intermediate collections and extra passes you can eliminate.
If you're writing matching records to a file, count them as you go.
That saves building a list just to measure its length or running the search twice.
Keep separate passes when the order matters.
Validating the whole batch before writing keeps a bad final record from leaving partial output.

Related paths also help explain one another when their corresponding stages and names expose shared rules and
deliberate differences.
For example, matching discovery, filtering, and output stages can make a missing filter apparent.
Do not force different behavior into identical structure or merge paths merely because they look alike.

Read the whole path using one concrete input. Can you explain how the individual steps produce the required result?
When the names are clear but the sequence is hard to follow, borrow the reading and comparison questions from the
[editorial pass](../../holistic-writing/references/editorial-pass.md). If the example shows the representation is
wrong, fix it before polishing the names.

Apply these choices to the code the task requires you to write or change.
They do not authorize a surrounding-code cleanup; use [Refactor for clarity](../../refactor-for-clarity/SKILL.md) for
an authorized existing-code clarity pass.

## Compatibility

Do not preserve compatibility for internal interfaces whose producers and consumers change and deploy together.
Preserve compatibility at external, persisted-data, protocol, and independently deployed boundaries, or when
justified by a historical constraint.

When adding a fallible variant of a public operation, compare changing the existing signature with keeping it as a
thin wrapper.
If existing callers still want the old behavior, keep it and let callers opt into the new contract.
For example, if `reset_session` already panics on an ownership error, keep that behavior in a wrapper around a new
`try_reset_session` that returns the error.

If running software loads source directly from the checkout, editing that source can deploy it immediately.
Identify which versions and startup settings remain active. For example, an already-running launcher can retain its
old environment while its next call loads a new connector from the checkout. Test that combination against a
disposable copy of the change before editing the live connector.

## Distinguish guarantees from details

API guarantees across ownership, data, effect, or lifecycle boundaries must be explicitly documented.
Do not depend on internal details, exact source code, or coincidentally convenient properties.
This also applies when testing code you wrote yourself.
See [architecture design](../../architecture-design/SKILL.md) when those responsibilities are unsettled.

When diagnosing a failure across a boundary, identify the producer, consumer, authoritative contract, and contract
owner before choosing a fix location.
Repair the owner that violates the contract; do not make a consumer compensate unless a governing compatibility
requirement or historical constraint requires it.
If the contract is unsettled, trace the existing path to determine which side should change.

Separate caller documentation from implementation comments.
Write the first sentence of API documentation for someone deciding whether to use it.
Say what the function does or what the type represents.
Document a helper's purpose and non-obvious usage contract beside its declaration when callers would otherwise need
to read its implementation.
Cover relevant setup, lifecycle ordering, side effects, ownership, failure behavior, and what returned observations
include or omit.
For example, explain whether a test harness snapshot includes live state or only persisted entries.
Describe the contract without making callers understand how the implementation fulfills it.
Can a caller skip this implementation and still predict the effects and failure outcomes relevant to its task?
If not, expose the missing contract or reconsider the helper's responsibilities.

Put implementation comments beside the code they explain.
Keep existing comments by default.
Remove a comment only when it is wrong, no longer applies, or its useful information is preserved elsewhere.
When correcting a comment, retain the parts that still explain the code.

Explain why a surprising choice exists and what a simpler alternative would break.
Use higher-level summaries to explain an algorithm's intent or invariant when readers would otherwise need to
mentally execute the code.
Do not paraphrase statements or repeat what names, types, or straightforward code already explain.
Prefer clearer names and simpler code when those can remove the confusion; retain reasoning that code alone cannot
express.
Keep operator instructions and cross-component guarantees in their canonical documentation rather than duplicating
them in comments.

If a simplification has a significant limitation, explain why it's acceptable and when
to reconsider it.
Put that explanation beside the code when future maintainers will need it.
For example, if a quadratic scan is cheap because the format allows only 16 entries, mention
that bound beside the scan so a maintainer knows to revisit it if the format changes.
If the reason only matters to someone reviewing the change, put it in the commit message.
Describe a limit in user documentation only when it affects how people use the software.

When a check addresses a potentially exploitable defect, explain the rule it enforces.
Keep concrete exploit details out of code comments, including comments in tests and internal code.

Read the comment on its own, without the prompt or the history of the patch.
Would "use the same fallback here" tell a maintainer which failure is safe to ignore, or why?
Keep the reason. Replace references to the conversation with the facts a reader needs.
Use the project's terms. There's no need to name a "dispatch phase" just to say when a job starts.

Read each sentence literally. In "the request observes a closed queue", who detects the closure?
Does the sender get an error, or does the worker silently drop the request?
Check what a possessive implies about ownership or direction.
Did "the server's request" come from the server, or did a client send it there?
Check the code before choosing a more precise description.

Explain relationships that an expert in the language or tools would still need application-specific knowledge to
understand.
A useful explanation can be short: identify the purpose, the relevant distinction, and why it requires this mechanism.
For example, this comment describes only the mechanics:

```python
# Start an editor and wait for it.
```

Explain why this operation needs a different lifecycle:

```python
# Opening the file in an existing editor would return before the edit finishes.
# Run a separate editor so the caller waits for the edit and receives its exit status.
```

In tests, use comments to explain what the case demonstrates, not to narrate its setup.
For example, "The child overrides the retry count but inherits the root timeout" explains the distinction under test.
"Create root and child configs" repeats the setup.
Omit the comment when the test name and assertions already make that distinction clear.

Follow the repository's mechanical conventions, such as wrap width and punctuation, without copying clipped or
confusing prose.
Write complete sentences and state the connection between facts rather than making punctuation carry the reasoning.
For example, this comment leaves the competing operation and timing implicit:

```rust
// Check again: race with another writer.
```

Spell out why the second check is needed:

```rust
// Another writer may create the cache while we wait for the lock, so check for it
// again after acquiring the lock.
```

Clear names and control flow can show that the check follows lock acquisition, but the comment explains why that
ordering matters.
Retain that reason even if the code becomes easier to read.

## Choose functions, helpers, and modules

Compare what the reader has to know at the call site with what the helper lets them skip.[^parnas]
Even with a single caller, a helper can name a rule, isolate an effect, or hide a calculation.
In a loop over records, `decode_header(bytes)` can hide a page of bounds and encoding checks.
The reader can see at a glance how the loop handles a bad header.

Now suppose the helper takes the loop's cursor, counters, and output buffer and tells the
loop when to break, continue, or return. The reader has to keep both bodies in mind at once.
Try moving the decision back into the loop. A decision can still merit its own helper
when it expresses a rule, such as whether a failed request is safe to retry.

When every caller has to interpret the same low-level result, consider doing that work once
in the callee. A storage API can tell callers a key is missing without making each one decode
a database error. Whether to create the missing entry can still depend on the caller.
Document the [guarantees callers need](#distinguish-guarantees-from-details).

Keep inputs local to the call when possible. Replacing `render(page, theme)` with
`set_theme(theme)` followed by `render(page)` saves an argument but makes the result depend
on which call ran last. A long argument list alone is a poor reason to add mutable state.

### Arrange definitions for the reader

Where the language and project allow, put public entry points before the private helpers they call.
Prefer the narrowest practical scope for helpers, imports, constants, and types.
Leave unrelated definitions where they are.

A repeated prefix can point to a missing module. If `PngDecoder`, `PngEncoder`, and `PngError`
belong together, see how `png.Decoder`, `png.Encoder`, and `png.Error` read at actual call sites.
If callers import `Decoder` directly alongside other decoders, the prefix may still be useful.

### Use the simplest interface that fits the caller

Prefer a more general interface when it stays just as clear and adds no cost or new obligations.
If a formatter needs only the `Money` value in an invoice, take that value directly.
It can then format a refund too, without a common interface for invoices and refunds.
Keep invoice-specific rules, such as which total to display, with the invoice.

For a fixed set of cases, prefer an enum and an exhaustive match when seeing the alternatives
together helps the reader check a rule. A separate class or trait implementation for each case
can scatter the rule across the codebase. Use an interface when other modules need to
supply new implementations independently.

Prefer ordinary functions when they express the required behavior.
Use macros when callers need control over evaluation, binding, syntax, or compile-time generation that ordinary
functions cannot provide.
Keep expansion focused on constructing code; put ordinary computation and validation in functions where possible.
Test caller-visible behavior, adding expansion-level checks when the generated shape itself is the contract.
Do not hide ordinary control flow or error handling in a macro merely to shorten the call site.

Before adding a helper, type, or wrapper, search for existing behavior by its shape and purpose.
For common algorithms, [check existing libraries](../../use-a-library/SKILL.md) before
writing your own. Verify the API in the version the project uses and weigh the cost of
depending on private implementation details.

Give a wrapper the operations its callers need. Forwarding the underlying interface method by
method can leave callers with just as much to learn and another layer to trace.

### Check why the code would change

Share mechanics when callers have a real shared invariant; superficial similarity does not establish one.
Two importers implementing the same format can share a validator so that a correction reaches both.
If they implement independently versioned formats, today's matching rules do not establish that future changes
belong to both.
Keeping those policies separate avoids format-specific branches in a shared helper, but leaves genuinely common
corrections to be made in both places.
The reasons for change, not matching code alone, determine whether consistent corrections outweigh that coupling.[^metz]

A cross-check has a different reason for independence.
Suppose a parser and its reference checker both call the same field-parsing helper.
A defect in that helper can make both agree on a wrong answer; sharing has removed the check's ability to reveal
that defect.
An independent decoder or another consumer can supply a different route to the answer, at the cost of another
implementation or integration.
Independence concerns the mistakes the check can expose, not whether every supporting line differs.
One authoritative format contract can have deliberately independent implementations without creating competing
authorities.

Remove obsolete wrappers, aliases, ignored arguments, and duplicate definitions after moving behavior, subject to
required compatibility.

Keep behavior with the owner whose job it serves and keep dependencies directed toward that owner rather than back
toward an orchestrator.
Do not extract by line count or symmetry.
When ownership or the payoff of a split is unsettled, use [architecture design](../../architecture-design/SKILL.md)
rather than inventing a boundary for a local edit.
Make optional results, conversions, effects, and failure behavior clear through the language's types, naming
conventions, and declaration documentation.

## Design for expected changes

Identify the changes the next editor is likely to make, using the task and existing editing patterns.
Keep related changes in one place. Separate independently edited material from the code that interprets it.
Make the editing location and governing contract clear, so the next editor can distinguish a local policy change
from one that must reach several consumers.
Use appropriate native formats and existing mechanisms; avoid speculative abstractions.

An interface can be easy to understand while making later changes unnecessarily difficult.
For a new record API whose callers need every record but no particular sequence, promising arrival order restricts
storage choices for no caller benefit.
An implementation that yields records sorted by key would meet those callers' needs but violate that promise.
Leaving order unspecified preserves the implementation choice without an ordering parameter or extension point.
If arrival order is required, the restriction serves the caller and belongs in the contract.[^parnas]

Keeping a future change affordable differs from implementing a guessed future feature.
Leaving storage details private can permit a later replacement without building support for several backends now.
Yagni defers unneeded capabilities while relying on the code remaining easy to change.[^yagni]

Follow one likely next change.
What understanding can its author reuse, and what must they reconstruct?
Make the reusable concepts and the reasons behind their constraints available through code, caller contracts, or
focused examples.[^naur]
A new demand may invalidate a premise even when the existing examples still pass; those reasons let the next editor
judge what must change.

For example, keep an HTML footer's copy and layout together in a template; Python supplies the URL and truncation flag.
Changing punctuation or line layout should not require tracing backend branches or editing Python-generated markup.
Keep algorithm internals in code rather than turning every constant into configuration.

Try a small, expected change. Would the next editor have to trace or modify unrelated code?

## Define structural refactor interfaces

- Before a structural refactor, establish which entry points are supported. Test each supported way to import the
  library, invoke the module, or run the script directly.
  Do not let execution context choose an accidental API.
- Move existing implementation bodies behind the selected interface.
  Do not preserve duplicate owners by wrapping legacy entrypoints through imports or subprocesses; retain
  compatibility only as a thin re-export or remove the old path.
- After selecting a new owner, search for the old orchestrator and parallel implementations.
  The refactor is incomplete while the old and new owners can issue conflicting authoritative decisions.
  A deliberately independent cross-check verifies the decision rather than competing to own it.

## Justify new mechanisms

Before adding machinery, identify a current requirement, an independent consumer, a pre-existing
hard constraint, or a reproduced failure the system must handle.
Compare the existing path and the smallest direct solution first.
Treat every added process, container, network, daemon, cache, store, or lifecycle owner as a design change, even
when it is easy to express in code.

Before adding a service or other runtime resource, check whether any existing component has the right access,
identity, and lifetime. For each plausible option, explain how to reuse or extend it, or which requirement it cannot
meet. Consider how that choice changes with different combinations of enabled features.
Suppose a gateway serves one optional feature and can also handle a second feature's requests.
When both are enabled and can share the connection's lifetime, another sidecar would repeat connection setup and
lifecycle work without adding a needed capability.
Extending the gateway requires a contract and lifetime that work in both feature modes; its absence when the first
feature is disabled does not by itself justify two instances when both are enabled.

If one feature must retain its connection while the other's gateway restarts, separate instances preserve that
isolation at the cost of repeated setup and maintenance.
The required independence can justify another owner even when some mechanics are the same.

When consumers or required variability remain unclear, use the detailed [complexity-justification
checks](../../architecture-design/references/complexity-justification.md).
Do not turn a proposed mechanism into its own requirement.

[^wirth]: Niklaus Wirth, [*Program Development by Stepwise
    Refinement*](https://web.cs.wpi.edu/~heineman/html/teaching_/CS525_2007/papers/wirth.pdf) (1971), pp. 221 and
    223: developing operations and data together, with representation choices constrained by the operations they
    must support.
[^dijkstra]: Edsger W. Dijkstra, [*Notes on Structured Programming*,
    EWD249](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249/EWD249.html), "On the validity of proofs
    versus the validity of implementations" and "On understanding programs": reasoning depends on properties the
    implementation actually supplies.
[^parnas]: David L. Parnas, [*On the Criteria To Be Used in Decomposing Systems into
    Modules*](https://john.cs.olemiss.edu/~hcc/csci555/notes/localcopy/Parnas_Criteria_Decomposing.pdf) (1972), pp.
    1055-1056: interfaces can hide changeable design decisions; an unnecessary ordering promise can exclude an
    otherwise valid implementation.
[^naur]: Peter Naur, [*Programming as Theory Building*](https://gwern.net/doc/cs/algorithm/1985-naur.pdf) (1985),
    reprinted pp. 397-400: knowing a program includes relating it to its purpose, justifying its choices, and
    adapting it to new demands.
[^metz]: Sandi Metz, [*The Wrong Abstraction*](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction): callers'
    distinct needs can turn shared code into conditional paths; separating them can reveal the responsibilities a
    better abstraction would serve.
[^yagni]: Martin Fowler, [*Yagni*](https://martinfowler.com/bliki/Yagni.html): deferring speculative capabilities
    depends on keeping the code easy to change; refactoring and other work that preserves that ability are not
    automatically violations of Yagni.
