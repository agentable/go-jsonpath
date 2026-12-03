# go-jsonpath maintenance guide

Go 1.27.4 library for compiling RFC 9535 queries and selecting decoded JSON
values or located nodes. Run these commands from the repository root.

| Command | Use |
| --- | --- |
| `task verify` | Download dependencies, format, vet, lint, race-test, and scan for vulnerabilities |
| `task test` | Run unit tests, examples, and the embedded compliance suite with the race detector |
| `task lint` | Check module tidiness and run the pinned golangci-lint |
| `task deps:update` | Update and tidy dependencies |
| `task bench` | Measure selection, parsing, and decoding |
| `task pgo:generate` | Refresh the checked-in profile after representative hot paths change |

## Architecture and workflow

1. Read the owning contract and its tests before changing behavior.
2. For parser, selector, or function changes, compare the relevant behavior in at least two reference projects where available. Verify it against RFC 9535 and the embedded compliance suite.
3. Reproduce the issue through the public API and keep plain and located selection aligned. Extend the existing behavior tests where coverage is missing.
4. Run the focused tests and `GOWORK=off task verify`. Use matching before-and-after `-benchmem` runs for performance changes.

| Contract | Evidence | Specification |
| --- | --- | --- |
| Public selection, errors, normalized paths, and extensions | `path_test.go`, `json_test.go`, `options_test.go` | [Public API](SPECS/10-public-api.md) |
| Grammar and internal ownership | `internal/parser`, `internal/ast`, `internal/functions` | [Architecture](SPECS/00-architecture.md) |
| Traversal order, comparisons, and regexp behavior | `internal/ast`, `compliance/cts_test.go` | [Selection runtime](SPECS/20-selection-runtime.md) |

## Coding rules

- Keep `Path` immutable and retain the invalid zero value. Keep the default parser registry immutable and preserve the non-nil zero parser contract.
- Preserve exact JSON numbers and the boundary between absence and null. Preserve positioned parse diagnostics and sentinels with wrapped errors.
- Keep parser validation upstream of execution. The AST owns selector semantics, child order, numeric comparison, and binding of function arguments.
- When changing deduplication, exercise repeated paths and distinct paths with the same hash. Keep normalized steps private and return independent element slices at the public boundary. Preserve the equivalent values and order of plain and located queries.
- Favor direct selector loops. Test public behavior and user-visible failures. Keep documentation policies in prose, and use behavior tests and the existing tools for verification.
- Preserve unrelated nested checkout changes. Verify submodule updates against their declared upstream before staging gitlinks.

## References and skills

Use the compliance suite for RFC behavior, theory/jsonpath for parser and filter
semantics, and speakeasy-jsonpath for Go API comparisons. Use theory/jsontree for
located traversal and oliveagle-jsonpath for historical syntax differences.
The working references are under `.references/`.

| Skill | Use |
| --- | --- |
| `agent-md-writing` | Maintenance guide |
| `readme-writing` | Consumer workflows and examples |
| `spec-writing` | Durable contracts and verification |
| `go-best-practices` | Go API, error, and test conventions |
| `golangci-linting` | Lint findings and configuration |
| `taskfile-configuring` | Changes to task entry points |

## Dependency issues

Record defects in `reports/<dependency-name>.md` with the dependency version,
trigger, expected and observed behavior, errors, and possible workaround.
Continue independent work and let the owning dependency fix its behavior.
