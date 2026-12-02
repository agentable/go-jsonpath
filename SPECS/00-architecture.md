# JSONPath architecture

A catalog importer can compile a query once and reuse it to select values and
locations across documents. The library implements RFC 9535, treats input as
read-only, and keeps query execution in process. Its public surface covers
JSONPath selection, text decoding, normalized paths, and typed filter functions.

| Concern | Authority | Verification |
| --- | --- | --- |
| Compile and reuse a query | [Public API](10-public-api.md) | Public examples and parser tests |
| Values, locations, and failure categories | [Public API](10-public-api.md) | `path_test.go`, `json_test.go`, `normalized_test.go`, and `result_test.go` |
| Traversal, numeric and regexp semantics | [Selection runtime](20-selection-runtime.md) | Compliance and focused internal tests |
| Layer ownership and dependencies | This document | Build graph and code review |
| Test and benchmark commands | [Maintenance guide](../Agents.md) | `GOWORK=off task verify` from the repository root |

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
- `compliance/` exercises both public query paths against an embedded
  fixture, including paired expected value and location orders.

The interpreter keeps the public API and compiled query small. The selector
hot path uses explicit tagged selectors and loops. Plain queries allocate only
values while located queries also construct immutable path steps. Both routes
must produce the same matched values in the same order.

The standard library owns runtime JSON decoding and regular expression
execution. Test comparison, assertion, and tooling dependencies stay out of
the runtime dependency graph. References inform implementation choices.
RFC 9535, the compliance fixture, and the checked public contracts define
behavior.

## Verification

Use `GOWORK=off go test -race ./compliance ./internal/... .` from the repository
root for grammar, runtime, public API, and value/location parity. Run
`GOWORK=off task verify` to check the complete repository. Comparable
`-benchmem` runs are the evidence for allocation or timing changes.
