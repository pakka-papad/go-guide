# Embedding in Structs

Embedded types should be at the top of the field list of a
struct, and there must be an empty line separating embedded fields from regular
fields.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
type client struct {
	version int
	http.Client
}
```

</td><td>

```go
type client struct {
	http.Client

	version int
}
```

</td></tr>
</tbody></table>

Embedding should provide tangible benefit, like adding or augmenting
functionality in a semantically-appropriate way. It should do this with zero
adverse user-facing effects (see also: [Avoid Embedding Types in Public Structs](embed-public.md)).

Exception: Mutexes should not be embedded, even on unexported types. See also: [Zero-value Mutexes are Valid](mutex-zero-value.md).

Embedding **should not**:

- Be purely cosmetic or convenience-oriented.
- Make outer types more difficult to construct or use.
- Affect outer types' zero values. If the outer type has a useful zero value, it
  should still have a useful zero value after embedding the inner type.
- Expose unrelated functions or fields from the outer type as a side-effect of
  embedding the inner type.
- Expose unexported types.
- Affect outer types' copy semantics.
- Change the outer type's API or type semantics.
- Embed a non-canonical form of the inner type.
- Expose implementation details of the outer type.
- Allow users to observe or control type internals.
- Change the general behavior of inner functions through wrapping in a way that
  would reasonably surprise users.

Simply put, embed consciously and intentionally. A good litmus test is, "would
all of these exported inner methods/fields be added directly to the outer type";
if the answer is "some" or "no", don't embed the inner type - use a field
instead.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
type A struct {
	// Bad: A.Lock() and A.Unlock() are
	//      now available, provide no
	//      functional benefit, and allow
	//      users to control details about
	//      the internals of A.
	sync.Mutex
}
```

</td><td>

```go
type countingWriteCloser struct {
	// Good: Write() is provided at this
	//       outer layer for a specific
	//       purpose, and delegates work
	//       to the inner type's Write().
	io.WriteCloser

	count int
}

func (currentWriter *countingWriteCloser) Write(data []byte) (int, error) {
	bytesWritten, writeError := currentWriter.WriteCloser.Write(data)
	currentWriter.count += bytesWritten
	return bytesWritten, writeError
}
```

</td></tr>
<tr><td>

```go
type book struct {
	// Bad: the embedded interface is nil in the zero value.
	io.ReadWriter

	// other fields
}

// later

var currentBook book
data := make([]byte, 1)
currentBook.Read(data)  // panic: nil interface
currentBook.Write(data) // panic: nil interface
```

</td><td>

```go
type book struct {
	// Good: has useful zero value
	bytes.Buffer

	// other fields
}

// later

var currentBook book
data := make([]byte, 1)
currentBook.Read(data)  // ok
currentBook.String()    // ok
currentBook.Write(data) // ok
```

</td></tr>
<tr><td>

```go
type Client struct {
	sync.Mutex
	sync.WaitGroup
	bytes.Buffer
	url.URL
}
```

</td><td>

```go
type Client struct {
	requestMutex sync.Mutex
	workers      sync.WaitGroup
	buffer       bytes.Buffer
	endpointURL  url.URL
}
```

</td></tr>
</tbody></table>
