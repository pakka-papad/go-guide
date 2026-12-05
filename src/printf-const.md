# Format Strings outside Printf

Use `const` for format strings declared outside a `Printf`-style call, allowing
`go vet` to analyze them.

**Bad:** store the format string in a variable.

```go
message := "unexpected values %v, %v\n"
fmt.Printf(message, 1, 2)
```

**Good:** declare the same format string as a constant.

```go
const message = "unexpected values %v, %v\n"
fmt.Printf(message, 1, 2)
```
