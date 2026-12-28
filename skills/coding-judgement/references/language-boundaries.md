# Language boundaries

Read when handling text, parsing, scanning, encoding, serializing, emitting source, or building
command arguments.

## Define and recognize the accepted input

Apply [LANGSEC](https://langsec.org/) by defining the accepted input language at the parsing boundary.
Reuse the parser that defines the input format. Pass its structured result to the code that acts on it.
For a deliberately limited recognizer, state its accepted fragment and test lookalikes outside it.
Recognize the complete input, including framing and any components that select a namespace. Another layer may give a
different meaning to a prefix accepted on its own.
Reject malformed or unsupported input before starting the requested effect.
Where another component interprets the result, check that both sides assign it the same meaning.

## Handle text in the units the caller expects

Assume user-supplied text can contain non-ASCII characters unless the contract guarantees ASCII.
Check what a length, offset, or limit counts.
A byte limit on a UTF-8 field and a limit on visible characters need different checks.
Use examples where the counts differ, including a character formed with a combining mark.

For localized output, follow the project's conventions for translation and formatting.
Give translators complete messages so they can reorder values and handle plurals.
Keep machine-readable formats stable across locales unless the format specifies otherwise.

## Check downstream interpretation and generated output

Passing an argument vector avoids shell interpretation. The receiving command still interprets each argument
according to its own grammar.
For example, a package identifier can become a local archive operand, and an already-resolved path can become a
template for another expansion pass.
Use the owning serializer or encoder for generated output, keeping values as data rather than syntax.
If another phase parses that output, test syntax-like values through the complete writer-to-reader round trip.

## Language separation

Keep different languages in separate files rather than nesting them.
For example, a Python script must launch a separate Bash file, not embed a multiline Bash string.

## Reuse parser and writer contracts

Before implementing parsing or validation, check whether an existing consumer can produce the authoritative result.
Prefer inspecting that result over reproducing its rules.
Explain why reuse is insufficient before implementing a custom parser or validator.
A regex or hand scan may suffice for a defined fragment. When the full language is required, reuse its parser.
Test lookalikes the fragment must reject, such as matches inside comments or quoted strings, opaque code blocks,
incomplete input, or paths from another namespace.

Pass structured values to the writer responsible for generating the output.
Name deliberate raw-source or trusted-markup inputs in the API or data shape.
For example, construct syntax-tree nodes or language-native forms and serialize them instead of concatenating
delimiters around values.
Literal source remains appropriate when the bytes themselves are the subject, such as malformed-input or
exact-whitespace tests.
Keep shell fixtures in separate files too; pass paths, arguments, environment values, or structured input rather
than embedding script bodies.
