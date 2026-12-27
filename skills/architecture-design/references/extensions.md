# What can an extension change?

Start with a use that requires independent variation.
Which representations, operations, and guarantees does the framework need to supply?
Keep four questions separate when they affect the design.

- What work belongs to the framework, and what is specific to one application?
- Who maintains each implementation?
- Can an application select a different implementation through a supported interface?
- What already works, and what still needs building or adapting?

For example, a compiler team can maintain both a pass that lowers source code into a common
intermediate representation and support for hot reload in one application.
Many tools share the lowering pass. The hot reload logic serves that application alone.
Moving that logic to another repository leaves the compiler coupled to the application if the
compiler still has to recognize it by name and handle it as a special case.

## Trace a replacement through its consumers

Suppose a compiler lets an application supply a custom algorithm for laying out records in memory.
Select a layout that differs from the default and follow a field access through lowering and code
generation. Where does each pass get the offset?
If either pass calls the built-in algorithm directly, the option alone cannot deliver the promised
layout. Check that the replacement still honors the target's alignment requirements.

For an existing analysis library, trace the inputs as well as the outputs.
A new frontend can reuse Polonius for borrow checking only if it supplies the facts the analysis needs.
If type inference discards a required region constraint, an adapter cannot recover it from the
remaining facts. Preserve the constraint where it is known.

## Ask what each consumer can conclude

A lint can report known uses of disallowed functions and mark unresolved calls as unknown.
It can do its whole job without waiting for the compiler to validate the entire program.
An ownership check needs more facts, and producing an executable requires stronger validation
and faithful lowering.
Let each consumer use the stages it needs and state what those stages guarantee.
An unresolved call that the lint can leave open cannot count as successful validation for code
generation.
