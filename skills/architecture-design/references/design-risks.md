# Design risks

## Applicability

Use these checks when choosing a boundary or reviewing a proposed one. Start with a requirement,
an observed constraint, or a failure the design could introduce. If the outcome depends on an
unsettled contract, use the [boundary questions](boundary-contracts.md#procedure). During a review,
report gaps. When designing a repair, first ask whether an existing owner could handle the operation
or whether removing the interaction would solve the problem.

## Concurrency safety

For competing writes or delayed callbacks, [trace an interleaving](../../coding-judgement/references/runtime-behavior.md#concurrency-safety)
through each entry point that can change the same state. Can an old result overwrite a new owner's work?

## Partial failure and recovery

If work crosses a queue, changes persistent state, or publishes results in stages, follow the
[recovery checks](../../coding-judgement/references/failures-and-recovery.md#partial-failure-and-recovery).
Can the component responsible for recovery tell what was committed, which payloads survive, and
whether it is safe to retry?

## Runtime progress

If a caller waits while holding a lock or the last available slot, [trace what can wake it](../../coding-judgement/references/runtime-behavior.md#runtime-progress).
For example, can the callback that acknowledges the write run while the caller waits for it?

## Resource bounds

Use the [resource checks](../../coding-judgement/references/runtime-behavior.md#resource-bounds) if input size,
concurrency, or fan-out could change the design. What demand grows, what happens at capacity, and
which resources must cancellation release?

## Reuse and invalidation

When choosing a cache key or defining equality, ask [which consumers can see a difference](../../coding-judgement/references/data-and-effects.md#equal-for-which-observer).
A source edit can leave the rendered page unchanged but move the line a diagnostic should point to.
Check what will cause each affected consumer to run again.

## Trust and authority

If an operation crosses a privilege boundary, [follow the caller's permissions](../../coding-judgement/references/data-and-effects.md#trust-and-authority)
through to the effect. Check every way to reach it, including what error messages or stored results
can reveal. Choose controls for the actual caller and resource.

## Deployment and evolution

For independently updated consumers or persisted data, use [Deployment and evolution](../../operational-lifecycle/references/deployment-and-evolution.md).
Work through release order, live work, and recovery. If the proposal relies on a compatibility check,
what happens when it accepts an incompatible pair or rejects a compatible one?

## Diagnosability

For an unsuccessful operation, [trace what the operator can see](../../coding-judgement/references/failures-and-recovery.md#diagnosability).
Can they distinguish pending work from completed or unknown effects well enough to choose a safe next action?
