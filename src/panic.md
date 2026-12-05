# Don't Panic

Production code must return errors for callers to handle, rather than panic and
risk [cascading failures]. Panic/recover is not an error-handling strategy.

```go
func run(args []string) error {
	if len(args) == 0 {
		return errors.New("an argument is required")
	}
	// ...
	return nil
}
```

Handle the returned error in `main`; see [Exit in Main](exit-main.md).
Reserve panics for irrecoverable failures such as nil dereferences. Initialization
may panic when a startup failure should abort the program:

```go
var statusTemplate = template.Must(template.New("name").Parse("_statusHTML"))
```

In tests, use `t.Fatal` or `t.FailNow` rather than panic so the test is marked failed:

```go
inputFile, createError := os.CreateTemp("", "test")
if createError != nil {
	t.Fatal("failed to set up test")
}
// The test owns inputFile and must close it.
```

[cascading failures]: https://en.wikipedia.org/wiki/Cascading_failure
