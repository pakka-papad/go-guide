# Avoid Using Built-In Names

Do not name variables or parameters after the [language specification]'s
[predeclared identifiers], such as `error` or `string`. They shadow the original
in that scope and nested scopes, potentially causing compiler errors or subtle bugs.

**Bad:** variables and parameters named `error` hide the predeclared type.

```go
var error string

func handleErrorMessage(error string) {
	// Here, error is the parameter, not the predeclared type.
}
```

**Good:** descriptive names leave `error` available as a type.

```go
var errorMessage string

func handleErrorMessage(message string) {
	// Here, error still refers to the predeclared type.
}
```

Fields do not shadow predeclared types, but names such as `error` and `string`
make searches ambiguous and field accesses easy to confuse with type names.

**Bad:** `error` and `result.error`, or `string` and `result.string`, look similar.

```go
type Foo struct {
	error  error
	string string
}

func (result Foo) Error() error {
	return result.error
}

func (result Foo) String() string {
	return result.string
}
```

**Good:** field names clearly differ from their types.

```go
type Foo struct {
	operationError error
	text           string
}

func (result Foo) Error() error {
	return result.operationError
}

func (result Foo) String() string {
	return result.text
}
```

The compiler permits many forms of shadowing, and plain `go vet` does not catch
all of them. Review names and optionally use the `shadow` analyzer in [Linting](lint.md).

[language specification]: https://go.dev/ref/spec
[predeclared identifiers]: https://go.dev/ref/spec#Predeclared_identifiers
