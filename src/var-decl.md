# Local Variable Declarations

Use `:=` for explicitly initialized locals, except in [grouped declarations](decl-group.md).

**Bad:** use `var` for an explicitly initialized local.

```go
var message = "foo"
```

**Good:** use a short declaration.

```go
message := "foo"
```

Use `var` when the zero value is clearer, as with [empty slices].

**Bad:** initialize an empty slice literal.

```go
filtered := []int{}
```

**Good:** declare the zero-value slice and append as needed.

```go
var filtered []int
for _, value := range list {
	if value > 10 {
		filtered = append(filtered, value)
	}
}
```

[empty slices]: https://go.dev/wiki/CodeReviewComments#declaring-empty-slices
