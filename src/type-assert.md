# Handle Type Assertion Failures

Use the comma-ok form of a [type assertion]. The single-result form,
`value.(string)`, panics if the type is wrong:

```go
text, ok := value.(string)
if !ok {
	// Handle the mismatch gracefully.
}
```

[type assertion]: https://go.dev/ref/spec#Type_assertions

<!-- TODO: Document situations where single-result assertions are appropriate. -->
