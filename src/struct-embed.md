# Embedding in Structs

Put embedded fields first, followed by a blank line before named fields:

```go
type client struct {
	http.Client

	version int
}
```

Embed only to add meaningful functionality, not for cosmetics or convenience.
Would every promoted method and field be appropriate directly on the outer type?
If not, use a named field. See [Avoid Embedding Types in Public Structs](embed-public.md).

Embedding must not:

- Make construction or use harder, or remove a useful zero value.
- Expose unrelated methods, fields, unexported types, or implementation details,
  or let callers observe or control internals.
- Change copy semantics, the intended API, or type semantics.
- Use a non-canonical form of the inner type or wrap its methods with surprising behavior.

Never embed mutexes, even in unexported structs: promoted `Lock`/`Unlock` methods
let callers control internal synchronization. See [Zero-value Mutexes are Valid](mutex-zero-value.md).

Embedding can support deliberate delegation, as in this writer that counts bytes
actually written and inherits `Close`:

```go
type countingWriteCloser struct {
	io.WriteCloser

	count int
}

func (currentWriter *countingWriteCloser) Write(data []byte) (int, error) {
	bytesWritten, writeError := currentWriter.WriteCloser.Write(data)
	currentWriter.count += bytesWritten
	return bytesWritten, writeError
}
```

Preserve zero-value usability.

**Bad:** the embedded interface is nil in the zero value; `Read` and `Write` panic.

```go
type book struct {
	io.ReadWriter
}

var currentBook book
currentBook.Write([]byte("text")) // Panics: nil embedded interface.
```

**Good:** the embedded `bytes.Buffer` has a usable zero value supporting `Read`,
`String`, and `Write`.

```go
type book struct {
	bytes.Buffer
}

var currentBook book
currentBook.Write([]byte("text")) // Works without initialization.
```

Keep unrelated implementation fields named rather than embedding them:

```go
type Client struct {
	requestMutex sync.Mutex
	workers      sync.WaitGroup
	buffer       bytes.Buffer
	endpointURL  url.URL
}
```
