# Refactoring to Expose a Property

A property can be hard to test because of how the code is arranged. For example, a pure calculation
may be mixed with a database write, leaving no way to test the calculation directly.
The rearrangements below can expose such properties. Choose the smallest one justified by the
requested contract.

Suggest the refactor and name the property it enables. Let the author decide: changing production
code to make a test possible requires their authorization, as does adding a PBT dependency.

## 1. Extract the pure core

Separate the calculation from I/O so the test can pass inputs to it and assert directly on its
result.

```python
# Before: the arithmetic is real but unreachable without a database
def process_order(order_id: str) -> None:
    order = db.fetch(order_id)
    total = apply_discount(order, calculate_discount(order))
    db.save(order_id, total)

# After: the pure core takes arguments and returns a value
def order_total(order: Order, rules: DiscountRules) -> Decimal:
    return apply_discount(order, calculate_discount(order, rules))

def process_order(order_id: str) -> None:
    order = db.fetch(order_id)
    db.save(order_id, order_total(order, get_discount_rules()))
```

`order_total` now supports invariants (never negative, never above the undiscounted
total), monotonicity in the discount rate, and an oracle against a reference
calculation. `process_order` can keep focused example tests with a mocked `db` for
call coordination. Requirements involving database behavior still need checks through
the real database interface.

The same move can separate constructing a message, request, or query from sending it.
Test construction directly. Mock delivery when testing coordination alone; exercise the
real interface when the requirement concerns storage, transport, or the receiving system.

## 2. Add the missing inverse

A one-way operation has no roundtrip by definition. Sometimes the inverse is worth
having in production anyway, and sometimes it is worth having *only* for the test - say
which.

```python
def encode_message(msg: dict) -> bytes: ...
def decode_message(data: bytes) -> dict: ...   # unlocks decode(encode(x)) == x
```

An independent test-only decoder can check preservation without adding a new
production API. Pair roundtrip with a real consumer or a reference format when
interoperability matters: mutually wrong implementations can agree.

## 3. Structured representation plus a renderer

If an existing parser or native consumer can inspect the constructed string, test
through it first. Split structure from rendering only when that exposes a needed
property and is within the authorized production scope.

```python
# Before
def build_query(table: str, filters: dict) -> str:
    q = f"SELECT * FROM {table}"
    ...

# After
@dataclass
class Query:
    table: str
    filters: dict

def render(q: Query) -> str: ...
def parse(sql: str) -> Query: ...   # now render/parse is a roundtrip
```

As with adding an inverse, a parser lets the test check a roundtrip. Generated filter values can
expose quoting and escaping errors that hand-written examples miss.

## 4. Return a value instead of mutating

Snapshot the input before an in-place mutation, then compare before and after.
A returned value may simplify a test, but mutation alone does not require an API change.

```python
def sort_tasks(tasks: list[Task]) -> None: ...      # snapshot before calling
def sorted_tasks(tasks: list[Task]) -> list[Task]:  # unlocks is_sorted, permutation,
    ...                                             # idempotence, length preservation
```

If the mutating signature has to stay, a test wrapper can copy the input, call the function, and
return the modified copy for assertions.

## 5. Inject the dependency

First check whether existing configuration interfaces, scoped test overrides, or
isolated processes can vary the dependency safely. Restore overridden state between
cases and keep it from interfering with concurrent tests.
Suggest parameter injection when those approaches cannot clearly or safely exercise
the required cases, and when the production change is within the authorized scope.

```python
def validate(data: str) -> bool:          return len(data) <= CONFIG.max_length
def validate(data: str, max_len: int):    return len(data) <= max_len
```

An explicit parameter lets a generator vary `max_len` without changing global state.
Exercise boundaries such as 0, 1, and the largest value allowed by the contract;
parameter injection is one way to reach them, not a requirement for property testing.

## Decide whether the refactor is worthwhile

- **The property you would unlock is "no crash".** Restructuring production code solely
  to test that it does not crash is a bad trade. Say the code is a poor PBT
  candidate and stop.
- **The module needs wholesale restructuring.** Say that once, plainly. Twenty
  small suggestions on one file can amount to a rewrite request rather than a testing
  recommendation.
- **The refactor breaks a public API.** Flag it as breaking and offer the
  backwards-compatible version, even when the clean version is obviously nicer.
- **Existing tests cover the code.** Run them after any refactor and say you did.
  "Enabled a property test and broke two example tests" is not progress.
