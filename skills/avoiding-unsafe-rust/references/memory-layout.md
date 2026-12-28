# Bytes, storage and pointers

## Choose a representation the caller can use

For a wire format, define field widths, offsets and byte order explicitly.
Use `from_le_bytes`, `from_be_bytes` and their inverses for integers.
Use native byte order only when the format requires it.
For a structured view, check what each [zerocopy](https://docs.rs/zerocopy/) derive establishes.

- `FromBytes` permits all initialized bit patterns. If only some are valid, use a checked
  conversion such as `TryFromBytes` and validate any additional protocol constraints.
- `IntoBytes` permits exposing a value's bytes. Padding can prevent this.
- `Unaligned` means alignment one. Otherwise check alignment or copy into an aligned value.
- `FromZeros` permits all zero bits. It says nothing about other bit patterns.

Check the layout, length and borrowing requirements of the conversion you use.
A type's representation alone doesn't tell you which values its safe API may expose.
For example, a transparent wrapper around `&[u8]` might validate UTF-8 at construction and
rely on that fact in `as_str`. Deriving `bytemuck::TransparentWrapper` would let safe callers
bypass that check with `wrap` or `wrap_ref`. Check every conversion the trait exposes,
including mutable access.

## Initialize the bytes that will actually be read

Use a struct literal or `Default` when its values are appropriate. Use `Option<T>` for a field
that is absent until initialization. For a large type that admits all zero bits, consider
`<T as zerocopy::FromZeros>::new_box_zeroed()` to avoid a large stack temporary.

Check whether foreign code reads fields or the whole object representation.
A C API that hashes or compares every byte can observe padding and unused union storage.
Returning a zeroed struct or union by value can leave padding or unused bytes uninitialized.
When every byte matters, prefer an explicit byte buffer or a layout without implicit padding.
Otherwise initialize the final storage in place, for example with `FromZeros::zero` when
the type supports it. Populate the fields without reintroducing uninitialized bytes and pass
a pointer to that storage. Check this after the last write.

For a fixed alignment, consider an element type with `#[repr(align(N))]` in a `Vec` or `Box`.
For runtime alignment, an overallocated byte buffer can expose an aligned subslice.
Check for a power of two, overflow in the allocation size, a usable `align_offset` result
(other than `usize::MAX`) and room for the entire slice. Keep the allocation from moving
or resizing while the offset is in use.

## Copy, shift or move values

- For slices, use `copy_from_slice` for distinct buffers, `copy_within` for overlapping regions,
  and `rotate_left` or `rotate_right` to reorder elements. Consider `VecDeque` for a queue
  and `SmallVec` when measured costs warrant inline storage.
- Destructure an owned value to take fields if its type doesn't implement `Drop`.
  When the type has a destructor, consider storing the field in an `Option` and using `take`.
  Check that the destructor handles the empty case. Taking a `Pin<Box<T>>` moves the handle
  while the pinned allocation stays put.
- For clearing sensitive buffers, consider `zeroize` before writing a volatile loop.
  Check which storage it clears. Its `Vec` implementation covers spare capacity but can't
  erase copies left behind by earlier reallocations.

## Avoid forming references just to compute addresses

- Use `NonNull::as_ptr` when you need a pointer. If the project's Rust version supports it,
  `Box::into_non_null` transfers ownership without an unchecked non-null assertion.
  For a deliberately permanent test buffer, consider `Box::leak`.
- For a raw slice pointer, use `ptr::slice_from_raw_parts_mut`. Forming a reference or
  reconstructing a `Box` later still requires meeting that operation's contract.
- To interpret a returned address as a byte offset into a known buffer, try
  `tail.addr().checked_sub(buf.as_ptr().addr())` followed by a checked slice of `buf`.
  Decide whether the one-past address is allowed. A numeric range check can't establish
  that two pointers came from one allocation, as `offset_from` normally requires.
- For address calculations that may leave the allocation, consider `wrapping_add` or
  `wrapping_byte_add`. These preserve the pointer's provenance. They give no permission to
  access a different allocation. Check bounds, alignment, lifetime and access rights at use.

See the [Rust Reference on undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)
and the [standard library's pointer documentation](https://doc.rust-lang.org/std/ptr/).

Adapted and reorganized from [Google's Rust guidance](../SKILL.md#attribution)
under the [Apache 2.0 license](../LICENSE).
