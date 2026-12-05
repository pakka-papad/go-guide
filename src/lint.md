# Linting

Use `gofmt` for formatting and `go vet` for common mistakes.
Run the repository's existing checks consistently.
`goimports` may also manage imports while preserving standard Go formatting.

Additional useful tools include:

- [errcheck] for unchecked errors, especially write, sync, and close errors.
- [staticcheck] for additional static analysis.
- [revive] for selected style checks that agree with this guide.
- [shadow] for detecting variable shadowing; plain `go vet` does not enable this check.

These tools assist review; they do not replace checking contracts and concurrency behavior.
Keep line length advisory and do not enable rules that demand generic error names.
Configure checks to match the Go version supported by the repository.

  [errcheck]: https://github.com/kisielk/errcheck
  [staticcheck]: https://staticcheck.dev
  [revive]: https://github.com/mgechev/revive
  [shadow]: https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/shadow/cmd/shadow

## Lint Runners

A runner such as [golangci-lint] can collect checks when the repository needs it.
Prefer an existing setup over introducing another runner.
Choose checks for issues that matter to the project rather than enabling every rule.

  [golangci-lint]: https://golangci-lint.run/
