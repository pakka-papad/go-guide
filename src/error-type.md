# Error Types

Choose new errors by message and caller matching needs:

| Caller needs matching? | Message | Use |
| --- | --- | --- |
| No | Static | [`errors.New`] |
| No | Dynamic | [`fmt.Errorf`] |
| Yes | Static | Package-level `var` with `errors.New`, matched with [`errors.Is`] |
| Yes | Dynamic | Custom error type, matched with [`errors.As`] |

For example, use `errors.New("could not open")` for a static message or
`fmt.Errorf("file %q not found", filePath)` for a dynamic message without matching.
Creating a new error on every call does not give callers a stable sentinel to match.
For downstream errors, see [Error Wrapping](error-wrap.md).

Export a sentinel or type when callers outside the package need to match it;
doing so makes it part of the public API:

```go
// In package foo:
var ErrCouldNotOpen = errors.New("could not open")

type NotFoundError struct {
	File string
}

func (notFoundError *NotFoundError) Error() string {
	return fmt.Sprintf("file %q not found", notFoundError.File)
}
```

An `Open` implementation can return `ErrCouldNotOpen` or `&NotFoundError{File: filePath}`.
Callers can distinguish the documented cases and return unhandled errors:

```go
if openError := foo.Open("testfile.txt"); openError != nil {
	var notFoundError *foo.NotFoundError
	switch {
	case errors.Is(openError, foo.ErrCouldNotOpen):
		// Handle the sentinel.
	case errors.As(openError, &notFoundError):
		// Handle the missing file using notFoundError.File.
	default:
		return openError
	}
}
```

[`errors.New`]: https://pkg.go.dev/errors#New
[`fmt.Errorf`]: https://pkg.go.dev/fmt#Errorf
[`errors.Is`]: https://pkg.go.dev/errors#Is
[`errors.As`]: https://pkg.go.dev/errors#As
