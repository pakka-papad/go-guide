# Receivers and Interfaces

Value-receiver methods work on values and pointers. Pointer-receiver methods require
a pointer or an [addressable value]; map elements are not addressable.

```go
type record struct {
	data string
}

func (currentRecord record) Read() string       { return currentRecord.data }
func (currentRecord *record) Write(data string) { currentRecord.data = data }
```

```go
records := map[int]record{1: {data: "A"}}
records[1].Read() // OK: value receiver.
// records[1].Write("test") // Does not compile: map element is not addressable.

recordPointers := map[int]*record{1: {data: "A"}}
recordPointers[1].Read()        // OK: pointer can call a value-receiver method.
recordPointers[1].Write("test") // OK: pointer receiver.
```

For interface satisfaction, `T` has its value-receiver methods; `*T` has both value-
and pointer-receiver methods. Automatic addressing at a method call does not add
pointer-receiver methods to a value's interface method set:

```go
type reader interface{ Read() string }
type writer interface{ Write(string) }

var _ reader = record{}
var _ reader = (*record)(nil)
var _ writer = (*record)(nil)

// var _ writer = record{} // Does not compile: Write has a pointer receiver.
```

See [Pointers vs. Values].

[addressable value]: https://go.dev/ref/spec#Method_values
[Pointers vs. Values]: https://go.dev/doc/effective_go#pointers_vs_values
