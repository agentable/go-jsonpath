# JSONPath architecture

A catalog importer can compile a query once and reuse it to select values and
locations across documents. The library implements RFC 9535, treats input as
read-only, and keeps query execution in process. Its public surface covers
JSONPath selection, text decoding, normalized paths, and typed filter functions.

| Caller decision | Contract |
| --- | --- |
| Compile a query, decode JSON, request locations, or bind extension functions | [Public API](10-public-api.md) |
| Determine the order, multiplicity and values returned by a selection | [Selection runtime](20-selection-runtime.md) |

## Boundaries

- The public package owns the compiled `Path`, JSON text adapters, registry
  configuration, located result containers, and the normalized-path API.
- `internal/lexer` recognizes tokens and their source offsets.
  `internal/parser` owns grammatical context, semantic checks, and
  positioned diagnostics. It compiles one `PathQuery` form for both root and
  filter expressions, with a singularity predicate for conversion.
- `internal/ast` binds function arguments and owns value-only query
  evaluation, child traversal, selector boundary rules, and exact comparison.
  Located selection in the public package reuses these rules and appends
  concrete location steps.
- `internal/functions` supplies the RFC built-ins and checks I-Regexp
  patterns before execution. It depends on private AST types.

The interpreter keeps the public API and compiled query small. The selector
hot path uses explicit tagged selectors and loops. Plain queries allocate only
values while located queries also construct immutable path steps. Both routes
must produce the same matched values in the same order.

The standard library owns runtime JSON decoding and regular expression
execution. Test comparison, assertion, and tooling dependencies stay out of
the runtime dependency graph. References inform implementation choices.
RFC 9535 defines interoperable selection. The selection contract fixes object traversal order so the same document yields repeatable results across Go hosts.
