# Top-level Variable Declarations

Use `var` at package scope. Omit the type when the initializer already has the
desired type.

**Bad:** repeat the initializer's type.

```go
var defaultName string = makeDefaultName()
```

**Good:** infer the type from the initializer.

```go
var defaultName = makeDefaultName()

func makeDefaultName() string { return "A" }
```

Specify the type when it differs from the initializer's type, such as exposing
an `error` interface instead of the concrete `myError`:

```go
type myError struct{}

var defaultError error = newError()

func (myError) Error() string { return "error" }
func newError() myError       { return myError{} }
```
