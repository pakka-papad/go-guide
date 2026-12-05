# Error Naming

Prefix package-level sentinel errors with `Err` when exported and `err` otherwise;
do not add a leading underscore. See [Name Package-Level Values Clearly](global-name.md).
Exported sentinels become public API and support caller matching with `errors.Is`;
private ones can still be matched within the package.

```go
var (
	ErrBrokenLink   = errors.New("link is broken")
	ErrCouldNotOpen = errors.New("could not open")
	errNotFound     = errors.New("not found")
)
```

Suffix custom error types with `Error`: `NotFoundError` when exported, `resolveError`
when private. They support `errors.As` in their respective scopes; see [Error Types](error-type.md).

```go
type resolveError struct {
	Path string
}

func (currentError *resolveError) Error() string {
	return fmt.Sprintf("resolve %q", currentError.Path)
}
```

## Local Error Variables

Use the failed operation plus `Error`: `openError`, `statError`, `recordReadError`,
`directorySyncError`. Give different operations distinct names; never shadow another
error, including a named result. The package-level `Err`/`err` prefix rule does not
apply to local operation errors.

```go
segmentFile, openError := os.Open(segmentPath)
if openError != nil {
	return openError
}
fileInfo, statError := segmentFile.Stat()
if statError != nil {
	return errors.Join(statError, segmentFile.Close())
}
// Use fileInfo; the owner of segmentFile must close it when done.
```
