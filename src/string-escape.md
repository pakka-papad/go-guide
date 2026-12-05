# Use Raw String Literals to Avoid Escaping

Use [raw string literals] to avoid hard-to-read escaping. They can contain quotes
and span multiple lines.

**Bad:** escape quotes in an interpreted string literal.

```go
wantError := "unknown name:\"test\""
```

**Good:** use a raw literal with the same value.

```go
wantError := `unknown name:"test"`
```

[raw string literals]: https://go.dev/ref/spec#raw_string_lit
