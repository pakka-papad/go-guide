# Test Tables

Use table-driven tests with [subtests] when cases share logic; use direct tests when
a table adds indirection without reducing repetition. Standard `testing` suffices
for simple assertions. Name cases, inputs, and expectations clearly, using names
such as `testCases` and `testCase`. Use `subtest` or another distinct name for nested
test parameters to avoid shadowing outer parameters:

```go
func TestSplitHostPort(t *testing.T) {
	testCases := []struct {
		name, address, wantHost, wantPort string
	}{
		{
			name: "numeric port", address: "192.0.2.0:8000",
			wantHost: "192.0.2.0", wantPort: "8000",
		},
		{
			name: "empty host", address: ":8000",
			wantHost: "", wantPort: "8000",
		},
	}
	for _, testCase := range testCases {
		t.Run(testCase.name, func(subtest *testing.T) {
			host, port, splitError := net.SplitHostPort(testCase.address)
			if splitError != nil {
				subtest.Fatal(splitError)
			}
			if host != testCase.wantHost || port != testCase.wantPort {
				subtest.Fatalf("SplitHostPort(%q) = (%q, %q), want (%q, %q)",
					testCase.address, host, port, testCase.wantHost, testCase.wantPort)
			}
		})
	}
}
```

## Avoid Unnecessary Complexity in Table Tests

- Test observable behavior and failure outcomes, not implementation steps.
- Assert only relevant outcomes; avoid unrelated global state or environment dependencies.
- Keep fields useful across cases and the shared body simple; success/error branches are fine.

Use separate tests if cases need different setup functions, mock expectations, or
conditional assertions that make the table harder to compare.

## Parallel Tests

Use `t.Parallel()` only for independent cases after checking shared state and cleanup.
With Go 1.22+ language semantics, range variables declared with `:=` are distinct
per iteration; do not add `testCase := testCase`:

```go
for _, testCase := range testCases {
	t.Run(testCase.name, func(subtest *testing.T) {
		subtest.Parallel()
		// Use testCase without mutating shared state.
	})
}
```

On older supported versions, capture a distinct copy such as
`currentTestCase := testCase`. The per-iteration guarantee does not apply to `=`
assignments to existing variables.

[subtests]: https://go.dev/blog/subtests
