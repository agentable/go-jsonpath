# JSONPath for Go

Compile [RFC 9535 JSONPath] expressions and query decoded Go values, JSON bytes,
or an `io.Reader`. Use located results when callers need the path to each match.

## Install

```sh
go get github.com/agentable/go-jsonpath
```

## Find book titles and their locations

A catalog importer can compile its query once and run it for each document.

```go
package main

import (
	"fmt"
	"log"

	"github.com/agentable/go-jsonpath"
)

func main() {
	path, err := jsonpath.Parse("$.store.book[*].title")
	if err != nil {
		log.Fatal(err)
	}

	src := []byte(`{"store":{"book":[{"title":"Moby Dick"},{"title":"1984"}]}}`)
	matches, err := jsonpath.QueryJSONLocated(src, path)
	if err != nil {
		log.Fatal(err)
	}

	for match := range matches.All() {
		fmt.Printf("%s = %v\n", match.Path.Pointer(), match.Value)
	}
}
```

```text
/store/book/0/title = Moby Dick
/store/book/1/title = 1984
```

Use `match.Path.String()` for the normalized JSONPath, such as
`$['store']['book'][0]['title']`. Results follow query order and can include
duplicates. Use `matches = matches.Deduplicate()` to keep the earliest match at each location. Call `matches.Sort()` when you want path order. Both operations reuse the backing slice.

## Query input you already have

| Input and result | Call |
| --- | --- |
| Decoded Go values, matches only | `path.Select(data)` |
| Decoded Go values with match locations | `path.SelectLocated(data)` |
| JSON bytes, matches only | `jsonpath.QueryJSON(src, path)` |
| JSON reader, matches only | `jsonpath.QueryJSONRead(reader, path)` |
| JSON reader with match locations | `jsonpath.QueryJSONReadLocated(reader, path)` |

Pass JSON-shaped Go values such as `map[string]any` or `[]any` to the
`Path` methods. The JSON helpers preserve numbers as `jsontext.Value`
lexemes. Decode independently when the application needs a different number
representation or decoder policy.

## Diagnose an invalid query

Start a top-level expression with `$`. Use `@` inside filters to refer to the
current node. `errors.AsType[*jsonpath.ParseError](err)` exposes the byte offset
and reason. Use `errors.Is` with `ErrPathParse`, `ErrFunction`,
`ErrInvalidPath`, or `ErrUnmarshal` when callers need a stable category.
A valid query with no matches returns an empty list.

## Define a catalog filter

Use the built-in `match` and `search` functions with [RFC 9485 I-Regexp]
patterns. For an application-specific predicate, register a typed function
once and compile queries with that parser.

```go
hasPrefix := jsonpath.NewLogicalFunction(
	"has_prefix",
	[]jsonpath.FuncType{jsonpath.FuncValue, jsonpath.FuncValue},
	func(args []jsonpath.FunctionValue) jsonpath.Logical {
		value, ok := args[0].(jsonpath.Value)
		prefix, okPrefix := args[1].(jsonpath.Value)
		if !ok || !okPrefix || value.IsNothing() || prefix.IsNothing() {
			return false
		}
		text, okText := value.Any().(string)
		start, okStart := prefix.Any().(string)
		return jsonpath.Logical(okText && okStart && strings.HasPrefix(text, start))
	},
)
parser, err := jsonpath.NewParser(jsonpath.WithFunctions(hasPrefix))
if err != nil {
	log.Fatal(err)
}
path, err := parser.Parse(`$.store.book[?has_prefix(@.title, "Moby")].title`)
if err != nil {
	log.Fatal(err)
}
```

The fragment uses `strings` and `log` from the standard library. Pass the
compiled query to `QueryJSON` with the same catalog to select `Moby Dick`.
Other extension result types are `Value` and `Nodes`. See the
[package reference] for signatures and extension types.

## Development

Run `task verify` from the repository root. The [maintenance guide] lists
development commands and the owning contracts.

## License

The Agentable Commercial License applies to the library. See [LICENSE] for
terms and [the compliance fixture license] for the third-party test data.

[RFC 9535 JSONPath]: https://www.rfc-editor.org/rfc/rfc9535
[RFC 9485 I-Regexp]: https://www.rfc-editor.org/rfc/rfc9485
[package reference]: https://pkg.go.dev/github.com/agentable/go-jsonpath
[maintenance guide]: Agents.md
[LICENSE]: LICENSE
[the compliance fixture license]: compliance/testdata/LICENSE
