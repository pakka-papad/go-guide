# Linting

Use `gofmt` and `go vet`; run the repository's existing checks consistently.
`goimports` can manage imports while preserving standard formatting.

Additional tools:

- [errcheck]: unchecked errors, especially write, sync, and close errors.
- [staticcheck]: additional static analysis.
- [revive]: selected style checks that agree with this guide.
- [shadow]: variable shadowing; plain `go vet` does not enable this check.

Tools supplement review of contracts and concurrency. Match the supported Go version,
keep line length advisory, and avoid rules requiring generic error names.

## Lint Runners

Use a runner such as [golangci-lint] when needed; prefer the repository's existing
setup over adding another. Enable checks relevant to the project rather than every rule.

[errcheck]: https://github.com/kisielk/errcheck
[staticcheck]: https://staticcheck.dev
[revive]: https://github.com/mgechev/revive
[shadow]: https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/shadow/cmd/shadow
[golangci-lint]: https://golangci-lint.run/
