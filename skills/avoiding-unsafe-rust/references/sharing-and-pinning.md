# Sharing and pinning Rust values

## Identify who can access the value

Let Rust infer `Send` and `Sync` when the fields support them.
When a bound fails, identify the value that crosses a thread boundary, or the borrow held
across an `.await`. Check which operations can happen concurrently.

- If only one waiter may use a handle, consider consuming it or requiring `&mut self`.
  Exclusive access can be enough to send a borrow of a `Send` value even when the type
  doesn't support concurrent shared access.
- An `Arc` gives multiple owners access to the same allocation. If the contents need
  synchronization, consider a `Mutex` or `RwLock`. If the task stays on one thread, check
  whether it needs a `Send` future at all. Wrapping a shared borrow of a non-`Sync` type
  in a raw pointer leaves the original restriction in force.
- If a handle borrows a resource, express that lifetime in its type and tie construction to
  the borrow. Use `PhantomData` only when it models the actual relationship, including
  ownership, variance and auto traits.
- For a capability such as a CPU feature, consider a token with a private constructor
  issued after checking the capability. Ensure it stays valid wherever it can be used.
  If unsafe code relies on a promise from a trait implementation, check that safe
  implementations cannot break the promise before making the trait safe.

## Separate shared memory from device I/O

For shared process state, try `OnceLock`, `LazyLock`, a lock or an appropriate atomic type
instead of `static mut`. When you already have `&mut UnsafeCell<T>`, use `get_mut()`.
A shared reference to an `UnsafeCell` gives no guarantee of exclusive access to its contents.

Volatile reads and writes don't synchronize threads. For a sequence counter protecting a
shared buffer, a reader can race with the writer while copying the payload even if it discards
the copy afterward. Synchronize the payload accesses too. If using atomics, keep conflicting
concurrent accesses to overlapping bytes the same width and check the ordering the protocol
requires. An atomic counter alone doesn't make an ordinary racing copy sound.

For a memory-mapped device register, keep the volatile operations the hardware requires.
Check access width, alignment, side effects and any required barriers against the device contract.
An ordinary load or an atomic access can have different hardware semantics.

## Keep pinned fields in place

If the operation needs a pinned value, accept `Pin<&mut T>` directly.
For a shared read in `poll`, `self.as_ref().get_ref()` gives `&Self`.
Use `get_mut` when the target is `Unpin`. To replace a pinned value in place, `Pin::set`
drops the old value before installing the new one.

Decide which fields must remain pinned when the parent is pinned.
For structural projection, try `pin-project` or `pin-project-lite` with `#[pin]` on those
fields. Follow the crate's pinned drop procedure if destruction needs field access.
Check that no other safe method can move those fields out, including through an exposed
mutable reference.

See the [standard library's pinning guide](https://doc.rust-lang.org/std/pin/) and
[atomic memory model](https://doc.rust-lang.org/std/sync/atomic/).

Adapted and reorganized from [Google's Rust guidance](../SKILL.md#attribution)
under the [Apache 2.0 license](../LICENSE).
