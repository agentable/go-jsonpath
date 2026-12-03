# JSONPath public API

Compile an expression using `Parse`. Call methods on the resulting immutable
`Path` for decoded values, or pass it to the JSON helpers for bytes and
readers. Select locations when the consumer needs to identify matches within
the document.

| Operation | Contract |
| --- | --- |
| `Parse`, `Valid`, `MustParse` | Use the built-in function registry. On failure `Parse` returns `ErrPathParse`, `Valid` returns false, and `MustParse` panics with the parse error. |
| `Path.String`, `MarshalText`, `UnmarshalText` | Compiled queries have a canonical spelling that preserves numeric filter literal lexemes. Unmarshal commits the new value only after successful parsing. |
| `Path.Select`, `Path.SelectLocated` | Select the same ordered values. Located selection adds a normalized path per occurrence. The zero `Path` selects no nodes and has an empty canonical string. |
| `QueryJSON`, `QueryJSONRead`, `QueryJSONLocated`, `QueryJSONReadLocated` | Decode using the standard library decoder and preserve numbers as `jsontext.Value` lexemes. Reject an invalid path before reading input. |

A top-level expression starts with `$`. The current-node identifier `@`
belongs inside filters. Structured parse errors expose a byte offset,
reason, and diagnostic context. Function configuration and call-signature
errors satisfy `ErrFunction`, and expression parse errors also satisfy
`ErrPathParse`. JSON decode failures satisfy `ErrUnmarshal`. Invalid path
serialization or JSON-helper evaluation satisfies `ErrInvalidPath`.

## Located results and normalized paths

- The zero `NormalizedPath` represents root. A path is an immutable sequence
  of `NameElement` and `IndexElement` values. Construction and append reject
  nil elements, invalid UTF-8 names, and negative indexes with
  `ErrInvalidPath`. `Append` returns a new path and `Elements` returns a copy.
- `String` produces an RFC 9535 normalized path. `Pointer` produces the
  corresponding escaped JSON Pointer. `ElementChecked` returns
  `ErrIndexOutOfBounds` for an invalid index. `Element` panics in that case.
- Comparison orders index elements before names, indexes numerically, names
  lexically, and a shorter matching prefix before the longer path.
  `Equal` follows element equality.
- `LocatedNodeList` keeps query order and duplicates. `Sort` orders the list
  in place. `Deduplicate` keeps the earliest node at each path, preserving
  their relative order. Retain the returned slice to observe its shortened length. The operation clears removed backing slots and clips capacity. A fast hash may identify candidates, but path equality decides identity even when hashes collide.

## Function definitions

`NewParser` registers fixed signatures with `WithFunctions`. The non-nil
zero `Parser` and no-option constructor use the built-in registry. A configured
non-nil parser is immutable and safe for concurrent reuse.

The three constructors declare the result category by their callback type.
Registration rejects nil options, invalid or duplicate definitions, and
built-in collisions. Names follow the RFC lowercase ASCII function grammar
and exclude the literals `true`, `false`, and `null`.

`FunctionValue.ResultType` returns the same `FuncType` used in signatures.
Expression compilation validates argument categories. Extension callbacks
return `Value`, `Logical`, or `Nodes`. `NoValue` expresses absence while
`NewValue(nil)` represents present JSON null. Include caller-provided
functions only if they have defined results for every accepted input.

Reader helpers decode the full JSON value before selection. The caller owns the reader, including close and input-size policy. Selected maps and slices may still reference values supplied to the query. Treat them as shared when running another selection concurrently.
