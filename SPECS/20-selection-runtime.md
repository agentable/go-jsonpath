# JSONPath selection runtime

## Ordered selection

Arrays enumerate by ascending index and objects by ascending key byte order.
Scalars have no children. Wildcard, filter, and descendant traversal share
child ordering across value-only and located selection. Selectors run in
expression order, with duplicate matches retained. A reverse slice uses the
requested step and retains its resulting order.

Array normalization and slice bounds have one owner in `internal/ast`.
Located traversal adds a path to each match and shares the same ordered
children, filters, and index arithmetic. A singular query is a child chain
of one name or index per segment.

## Comparison and argument conversion

- Missing singular results are Nothing and compare equal only to Nothing.
  A present nil is JSON null. Arrays and objects compare by deep JSON equality.
  Strings order lexicographically. Booleans and null contribute equality.
- Exact comparison preserves signed or unsigned integer magnitude, the decimal
  value of valid `jsontext.Value` numbers, and the exact binary value of finite
  floats. Malformed number strings, NaN, and infinities fall outside the
  comparable JSON numeric domain.
- The lexer validates every filter number and preserves its source lexeme in
  `jsontext.Value`. Filter numbers have a separate grammar from index and
  slice integers, which follow the RFC safe-integer boundary and reject `-0`.
- A singular query bound as `Value` yields a present value for exactly one
  match and `NoValue` for absence. Queries bound as `Nodes` yield their
  ordered result list. Logical expressions yield `Logical`.
- Literal function arguments yield typed JSON values, including their
  original numeric lexemes. Nested calls pass their signature-validated
  results through directly. The AST binds conversions once during
  compilation and evaluates them without rediscovering the signature.

## Built-in regular expressions

`match` requires a whole-string match. `search` finds a substring.
The compiler validates raw UTF-8 input against RFC 9485 before mapping to
Go RE2. Invalid patterns yield false. Follow the RFC 9485 Section 5.4
mapping for unescaped `^` and `$` anchors. A cached result is keyed by
both raw pattern and matching mode so neither route skips its validation.

## Verification

Test the embedded RFC suite with `GOWORK=off go test -race ./compliance`.
Its accepted values and paths must match the same permitted ordering.
Run `GOWORK=off go test -race ./internal/... .` for plain and located
parity, precision boundaries, missing values, function argument validation,
and regexp acceptance. Both commands run from the repository root.
