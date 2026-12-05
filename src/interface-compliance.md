# Verify Interface Compliance

Use compile-time assertions when implementation is an API contract, a type belongs
to a family implementing an interface, or a violation would break users. This applies
to exported and unexported types.

```go
type Handler struct {
	// ...
}

var _ http.Handler = (*Handler)(nil)

func (handler *Handler) ServeHTTP(
	responseWriter http.ResponseWriter,
	request *http.Request,
) {
	// ...
}
```

The assertion fails to compile if `*Handler` stops implementing `http.Handler`.
Use the asserted type's zero value: `nil` for pointers, slices, and maps; an empty
literal for a struct. For a value receiver:

```go
type LogHandler struct {
	delegate http.Handler
	log      *zap.Logger
}

var _ http.Handler = LogHandler{}

func (handler LogHandler) ServeHTTP(
	responseWriter http.ResponseWriter,
	request *http.Request,
) {
	// ...
}
```
