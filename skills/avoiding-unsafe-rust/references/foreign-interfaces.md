# Rust at a foreign interface

Read the actual header, ABI documentation and caller. Check which inputs can be null, which
arguments can overlap, what is initialized on each return path, who owns the result and how
long the callee can retain a pointer. An existing wrapper's comment may be out of date.

## Convert pointers at the boundary

Keep imported declarations faithful to the foreign ABI. For Rust functions exported to C,
consider a more descriptive parameter type only when the ABI and **every permitted call**
support it. A reference parameter makes promises before the function body can check anything.

- A nullable borrow of a sized value can use `Option<&T>` when each non-null pointer satisfies
  the shared reference contract. Use `Option<&mut T>` only for an exclusive borrow of an
  initialized value. An in-place call like `transform(buf, buf)` can rule out taking a shared
  input reference alongside an exclusive output reference. If overlap is allowed, handle it
  before creating references or provide a dedicated in-place operation.
- For ownership transferred back to Rust, `Option<Box<T>>` can represent a nullable pointer to
  a sized value when the caller returns exactly the ownership that the box requires.
  Check the allocation, layout, drop behavior and allocator. A C allocation doesn't become
  a Rust box just because the pointer representation matches.
- Receive open sets of status codes as integers or transparent integer wrappers.
  Convert known values with `match` or a checked conversion. Preserve or reject unknown values.
  Passing an invalid discriminant as a closed Rust enum is already undefined behavior by the
  time a wildcard arm could handle it.

For raw inputs, check the conditions you can and document what the caller must supply.
Address and length checks can't establish allocation, initialization, lifetime or aliasing.
Before forming a slice, account for the entire range in a single allocation, size limits,
alignment, access rights and lifetime. If the interface permits a null pointer with zero length,
handle that case before calling a slice constructor. Validate UTF-8 before borrowing a `str`.
Pass the resulting safe types into the implementation.

## Distinguish output storage from a value

A C caller may pass the address of an uninitialized `Handle *` slot. Taking a
`&mut Option<Box<Handle>>` already requires a valid value, and assignment through the
reference can drop the old contents.
If the caller provides aligned, exclusive, writable storage and the handle ownership and ABI
match, the output parameter can instead be `Option<&mut MaybeUninit<Option<Box<Handle>>>>`.
After handling a null slot according to the API, initialize it with
`out.write(Some(Box::new(handle)))`. This never reads or drops the old contents.
If the slot already owns a resource, decide who releases it before overwriting it.
Check what the caller may read on failure, too.

When you control the ABI, consider returning a small `#[repr(C)]` result by value with every
field valid even when the result is absent.

## Keep ownership explicit

- Wrap an owned C resource once and release it in `Drop`, including on error paths.
  Don't expose `DerefMut` if swapping out the underlying handle would break ownership.
  Cache immutable metadata at construction when repeated calls would only retrieve it again.
- Use caller-provided buffers with a retry protocol when the required size can change.
  Before exposing the result as a slice, distinguish the required size from the number of
  bytes actually written. Check that the latter fits the buffer.
  For asynchronous I/O or DMA, ensure that the operation keeps its storage alive until access
  actually stops. A safe caller can forget a guard, so its destructor alone can't protect
  a short-lived borrow.
- When C or Java can return stale or duplicate integer handles, consider a table with generation
  checks. Reject stale keys before access or release. Casting a pointer to an integer offers
  no such check. For JNI arrays, try a region copy before critical access.
- Match callback signatures exactly. Prefer returning status or polling when a callback is
  unnecessary. For a closed set of internal operations, an enum can replace raw function
  pointers. Omit unused optional callbacks when the foreign API accepts null.
- In an `unsafe extern` block, declare a foreign function `safe` only if all type-valid calls
  are sound. Account for initialization, thread affinity, concurrent calls and unwinding.
  Verify the actual contract before moving an obligation from the call site to the declaration.

## Use the OS interfaces Rust already provides

Check `std` first. For example, try Unix streams or listeners, positional I/O with
`FileExt::read_at` or `write_all_at`, and `thread::Builder::stack_size` for custom stack sizes.
Check [rustix](https://docs.rs/rustix/) for operations missing from the standard library.
Verify the exact semantics, including partial reads and whether a method retries.

Use `AsFd` or `BorrowedFd` for borrowing. To acquire an independent descriptor, consider
`BorrowedFd::try_clone_to_owned`. Use `OwnedFd` for ownership and `File::from` for file I/O.
Before `OwnedFd::from_raw_fd`, establish that the descriptor is open and yours to close.
A launcher convention that safe callers can violate can't justify a safe constructor.

## Choose between reading and mapping a file

For ordinary files, try `std::fs::read` or replace `pread` with `FileExt::read_at`.
A positional read may be short and doesn't guarantee a consistent snapshot across concurrent
writes. Validate the result or retry if the protocol requires it.

A borrowed descriptor only keeps the descriptor open. Even with
[`memmap2`](https://docs.rs/memmap2/latest/memmap2/struct.MmapOptions.html),
establish what prevents incompatible mutation or truncation for the mapping's lifetime.
Truncation can cause `SIGBUS`. With `MAP_FIXED`, verify ownership of the entire range the
kernel can replace. For example, Linux can round the mapping length up to the huge page size
for a file on `hugetlbfs`, even when the caller didn't specify `MAP_HUGETLB`.

## Check what runs between fork and exec

Prefer `Command` options to a custom `pre_exec` hook. After a multithreaded process forks,
a lock may be held by a thread that no longer exists in the child.
A hook must use only operations that are async-signal-safe on the target platform.

Prepare paths as `CString` values before forking and use their `&CStr` views in the child.
Passing a path or string to a wrapper can allocate during conversion, sometimes only for long
paths. Check the underlying syscall too. Avoid formatting, panics, locks and destructors that
can allocate or free memory in the hook.

Adapted and reorganized from [Google's Rust guidance](../SKILL.md#attribution)
under the [Apache 2.0 license](../LICENSE).
