# Introduction

This guide adapts the [Uber Go Style Guide]
The upstream guide was originally created by [Prashant Varanasi] and [Simon Newton].
This fork retains its general Go guidance and makes our differences explicit.

  [Uber Go Style Guide]: https://github.com/uber-go/guide
  [Prashant Varanasi]: https://github.com/prashantv
  [Simon Newton]: https://github.com/nomis52

Our conventions favor readable names, explicit ownership, and straightforward code:

- Use descriptive names, including receiver names, and avoid variable shadowing.
- Name local errors after the failed operation, such as `openError` or `directorySyncError`.
- Use `gofmt` and aim for about 100 columns without treating it as a hard limit.
- Prefer standard-library typed atomics and ordinary package-level names.
- Prefer options structs over introducing functional options for speculative expansion.
- Document ownership, lock requirements, shutdown, and error outcomes.

Examples labeled **Bad** intentionally illustrate discouraged patterns.
Other examples should follow these conventions even when explaining another rule.

This guide builds on the standard Go resources:

1. [Effective Go](https://go.dev/doc/effective_go)
2. [Go Common Mistakes](https://go.dev/wiki/CommonMistakes)
3. [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)

Use the Go version supported by the repository.
Format code with `gofmt` and check it with `go vet`.
`goimports` may also manage imports; see [Linting](lint.md) for additional checks.
