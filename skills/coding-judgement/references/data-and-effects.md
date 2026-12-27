# Data and effects

Read when changing records, options, configuration, mutable state, environment access, collaborators, validation, or
equality.

## Single authority

Equal values do not establish shared identity.
`sourceRevision` and `publishedRevision` can both be `17`, but editing advances the source and publication advances
the published revision.
Replacing them with one revision would erase the state in which an edit awaits publication.
Before unifying apparently duplicate state, identify each value's meaning, owner, and events that may change it.
If the values can legitimately differ, preserve the distinction and test a case where they do.
Similar names are no stronger evidence of shared identity than equal values.

When several consumers represent one shared decision, choose one authoritative representation and derive their views
from it.
If "unpublished changes" means the two revisions differ, compare them where needed.
Storing a separate flag would give every edit and publication another value to keep in sync.

Consumers should depend on a stable role or interface instead of repeating filenames, paths, commands, identifiers,
defaults, or other change-prone constants.
When the command moves, change its location once.

To test configuration, set a distinctive non-default value where the setting is defined and check what each reader
receives.
For example, a synthetic preview port reaching both a launcher and a discovery command shows that both readers
follow the setting.
Assertions that repeat the usual port can pass even when a reader ignores the authority.
Tests and test doubles are consumers too: do not duplicate real configuration values in fixtures or assertions.
Add a regression test showing that changing the authority updates consumers without corresponding edits to consumers
or tests.

The port test shows that the setting reaches both readers. To test what a reader does with the value, derive the
expected behavior from the protocol or another independent source.
Keep those expected results independent of the implementation under test, or the implementation can repeat its
mistake in the assertion.

Persisted representations connect components that can encounter records written at different times.
Include independent readers, such as launchers and discovery commands, in propagation tests, and test their
agreement on mixed old/new records.
A running application may not read a changed setting until its supported reload or restart boundary.
Verify propagation at that boundary; this requires neither hot reload nor new runtime configurability solely for
testing.

## Represent shared data precisely

A representation determines which distinctions later code can still make.
If one string means either a path or an instruction to disable output, every consumer must recover that distinction
correctly.
Parse, don't validate: centralize checks in a structured domain model that carries the input's meaning afterward.
When structured data has incompatible meanings encoded as strings, fix the model rather than adding another
overloaded meaning.
Avoid overloaded representations and in-band signalling unless an abstraction contains the unsafety.
Make invalid states unrepresentable when language tools can do so without poor ergonomics, such as needless
singleton types.

When adding a field to a shared record, changing its meaning, or reviewing the model, trace the
record from the affected producers through a real consumer.
If changing a tag requires clearing a field, does the field belong only to the variant that uses it?
If a consumer compares display text to decide what to do, what distinction is it trying to recover?
When several fields must change together to record one decision, see whether a single typed value
could express it directly.

Look for constraints that currently live only in comments.
If a list must contain at most one entry per ID, a map keyed by ID can enforce uniqueness.
Check what should happen on a duplicate. Silently overwriting an entry would be wrong if
the caller needs a diagnostic naming both records.

Suppose an insert returns `false` for both a duplicate key and a full table.
Only the duplicate confirms the key is present. Give those outcomes separate names
if the caller needs to know which happened.

### Invalid states across steps

A state can be invalid because values describe different points in an operation.
For example, a speculative decoder cannot report 64 tokens as ready while its GPU cache contains results for only 63.
Write down what must be true before and after the operation, then identify which intervening actions could break it.

Show the ordinary call and a misuse the types reject.
Suppose a verifier lends the caller a draft while its memory pool owns the temporary storage and reservations.

```rust
pool.with_verified(session, &tree, &tokens, |draft| {
    let node = choose_node(draft.logits());
    draft.commit_through(node)
})?;
```

Calling `pool.step_one(other_session, token, true)` inside that callback would require a second mutable borrow of
the pool.
Since the pool owns the reservations, it can release them when the callback exits even if the caller forgets the
borrowed draft.
Keep the caller's choice simple when possible. A node index checked against the current tree is enough to derive a
valid path.
A handle tied to one draft adds a guarantee only if preventing reuse of that handle matters. A caller can still save
and reuse a plain index.

The borrow controls what Rust callers can do while the draft is live. GPU completion still requires a runtime check.
Finish fallible preparation before submission, and publish the new position only once the command succeeds.
If the command fails after submission, it may have partially written the cache. Apply the operation's [recovery
contract](failures-and-recovery.md#partial-failure-and-recovery).
Use a compile-fail example for the forbidden call and a failure-path test for the publication rule.

### Absence is not falsehood

When optional data controls defaults, validation, effects, or output accounting, identify its exact absence
representation.
Check every consumer against valid values such as `false`, `0`, and an empty string.
For example, `enabled || true` replaces a configured `false` with the default.
The value was present; the defaulting expression lost that fact by treating falsehood as absence.

Suppose three replies all say "timeout," but the client uses a structured failure kind to decide whether it can
reuse the session:

- An older producer omits the kind. The client has no classification and can use the existing compatibility
  fallback. Omission alone does not identify the producer's version.
- A producer reports `ordinary`, which this protocol defines as leaving the session usable. The client can keep the
  session without guessing from the message.
- A future producer sends a kind the client does not recognize. The client knows a classification was sent but
  cannot use it to establish that the session survived.

If the decoder maps all three replies to `None`, the caller has to guess from the same text again.
Preserving whether a value was sent and whether it was understood lets the caller apply its recovery policy to each
case.

### Define shared records once

Keep shared types, schemas, or documented record shapes with the contract owner and reuse them across producers,
adapters, and tests.
Do not copy field lists into competing definitions: a producer can gain a field while an adapter or fixture still
describes the old record.
A runtime schema is not required for every map.
Choose the strongest cheap enforcement for the named invariant: types, compiler or lint rules, regression tests,
static checks, runtime assertions, or benchmarks.

## Forward whole records and pass helpers what they use

A forwarding adapter need not become another owner of a record's shape.
If a request gains a `locale` field, passing the established record intact carries the field to the callee.
Unpacking and reconstructing yesterday's field list silently drops it.
Pass an established record unchanged when the caller only forwards it and the callee uses that contract.
Select fields where code consumes or validates them, takes ownership, or must restrict what it passes on.

That preservation rule does not justify a universal application context that every function can inspect.
An intermediary forwards the request contract; a leaf helper receives the values or capabilities it uses.
A renderer that needs page lookup should receive that lookup rather than an application context containing
credentials and process execution.
The extra access does not help render the page, but makes unrelated application facilities part of the helper's
dependencies.
The code that connects these components may need access to all of them.

## Own effects and environment access

Prefer pure transformations that compute results from explicit inputs without changing outside state.
Keep core calculations callable with deterministic inputs.
For example, formatting a report from an explicit `now` lets the same inputs reproduce its date tomorrow.
A hidden clock read changes the result even when every argument stays equal.
Make outside-world dependencies visible at their owning boundary, using existing options, functions, or narrow
capabilities as needed.
Do not require a new protocol or injected collaborator for every helper.

Some state exists because work continues over time: a cache retains results, a queue retains pending work, a watcher
retains a subscription.
Keep real runtime state with the owner of that cache, queue, process, watcher, or other effect.
Do not introduce mutable state merely to avoid returning a value.
Narrow dependencies make an effect visible; they do not transfer ownership of its state to every caller that uses it.

Environment access also places a configuration decision somewhere.
Resolve application-specific environment configuration in the application adapter and pass the resolved values into
reusable code.
Otherwise a reusable operation silently acquires the application's configuration policy.
A library may deliberately own a documented environment convention, with an explicit override when deterministic
callers need one.
For example, a presentation library can honor `NO_COLOR` without making application-specific configuration part of
its public API.
The distinction is who owns the convention, not a universal prohibition on libraries reading the environment.

## Finish preparation before modifying state

If the operation promises to leave published state intact when preparation fails, finish all steps that can fail in
preparation before the first write. Serialization, encoding, and name resolution may still fail after a plan has
been built.

For example, an export writes its new `index.json`, then fails while encoding `manifest.json`.
The published state now combines a new index with an old manifest, even though encoding was supposed to finish
before published state changed.
Encoding both outputs before either write preserves the preparation-failure promise.
Publication itself can still fail; its [partial-failure and recovery
contract](failures-and-recovery.md#partial-failure-and-recovery) determines what happens then.
A streaming export can instead promise to retain every completed record after a failure.

Follow each supported entry point through validation and normalization to the first change it makes.
Distinguish reachable caller behavior, values rejected earlier, and defensive fallback code.
A direct downstream call can accept a value that no supported caller can deliver; it does not by itself establish
reachable failure.
Conversely, a helper's no-write test cannot establish the promise if its caller has already published an output.
The order and the protected state must come from the operation's contract.

## Reuse and invalidation

### Equal for which observer?

Check what work a cache hit skips. Two inputs can produce the same output in one consumer and different results in
another.

Consider a docs builder that hashes a page's body.
On a miss it renders HTML and updates search; on a hit it reuses the HTML and skips both steps.
The page moves from `/setup` to `/install` without changing its body.
A warm build serves the new route but leaves search pointing to `/setup`.
A clean build from the same source points search to `/install`.
The body hash lets the builder reuse the HTML. Search also depends on the URL, so the index needs updating even on
this cache hit.

A source-location change can make the same distinction visible in diagnostics: move an unchanged broken link from
line 12 to line 30.
The HTML stays equal, but a reused warning still points to line 12.
Include error paths and the helpers that produce diagnostics among the consumers you check.

The dependency has two parts: the information a consumer needs and the signal that makes it run.
New URLs or source locations available upstream cannot refresh a consumer that a cache hit prevents from reading them.
Keep a refresh path through the full dependency, update the changed location separately, or invalidate conservatively.

Try a change that leaves the key equal but might matter to one consumer. Compare a warm build with a clean build on
that input. When equivalence is uncertain, invalidate conservatively. Use a more selective comparison when the
workload justifies its cost.

## Trust and authority

Giving a helper only the capability it needs limits its dependencies; authorization still depends on what that
capability permits for this caller.
For example, a service can read every project's records while its caller is authorized for only one project.
A caller-supplied `projectId` identifies the requested project; it does not grant permission to read that project.
The enforcing component needs the authorizing caller's scope as well as the target identifier.

Trace untrusted data to protected effects, including bypass paths, sensitive diagnostics, and persisted data.
Identify whose permissions apply and which component checks them. Enforce those permissions where the request
crosses the boundary.
