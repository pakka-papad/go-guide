# Introduction

This guide adapts the [Uber Go Style Guide], created by [Prashant Varanasi]
and [Simon Newton], with these conventions:

- Use descriptive names, including receivers, and avoid shadowing.
- Name local errors by operation: `openError`, `directorySyncError`.
- Use `gofmt`; aim for 100 columns without a hard limit.
- Use standard-library typed atomics; do not underscore-prefix package-level names.
- Prefer options structs; use functional options for concrete API needs or when
  extending APIs already using them.
- Document ownership, locking, shutdown, and error outcomes.

Examples marked **Bad** illustrate discouraged patterns; all others should follow
these conventions, even when demonstrating another rule.

Use the repository's supported Go version, format with `gofmt`, and run `go vet`.
`goimports` can manage imports; see [Linting](lint.md) for additional checks.
This guide builds on [Effective Go], [Go Common Mistakes], and [Go Code Review Comments].

[Uber Go Style Guide]: https://github.com/uber-go/guide
[Prashant Varanasi]: https://github.com/prashantv
[Simon Newton]: https://github.com/nomis52
[Effective Go]: https://go.dev/doc/effective_go
[Go Common Mistakes]: https://go.dev/wiki/CommonMistakes
[Go Code Review Comments]: https://go.dev/wiki/CodeReviewComments
