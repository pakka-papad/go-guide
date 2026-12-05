# Test Tables

Use table-driven tests with [subtests] when several cases share the same test logic.
Prefer a direct test when a table adds indirection without reducing repetition.
The standard `testing` package is sufficient for straightforward assertions.

  [subtests]: https://go.dev/blog/subtests

Use descriptive names such as `testCases` and `testCase`.
Give each case a useful name and label inputs and expected outputs clearly.

```go
func TestSplitHostPort(t *testing.T) {
	testCases := []struct {
		name     string
		address  string
		wantHost string
		wantPort string
	}{
		{
			name:     "numeric port",
			address:  "192.0.2.0:8000",
			wantHost: "192.0.2.0",
			wantPort: "8000",
		},
		{
			name:     "empty host",
			address:  ":8000",
			wantHost: "",
			wantPort: "8000",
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

Name nested test parameters `subtest` or another distinct name instead of shadowing `t`.

## Avoid Unnecessary Complexity in Table Tests

A table should make related cases easier to compare.
If each case needs different setup functions, mock expectations, or conditional
assertions, separate tests may be clearer.

- Focus on the behavior under test and assert only relevant outcomes.
- Keep each field useful across the cases in its table.
- Avoid assertions that depend on unrelated global state or environment details.
- Keep the shared body straightforward; a simple success/error branch is fine.

Test observable behavior and failure outcomes rather than mirroring implementation steps.

## Parallel Tests

Use `t.Parallel()` only when cases can run independently.
Check shared state and cleanup behavior before enabling it.

For packages using Go 1.22 or later language semantics, range variables declared
with `:=` are distinct for each iteration.
Do not add a shadowing assignment such as `testCase := testCase`.

```go
for _, testCase := range testCases {
	t.Run(testCase.name, func(subtest *testing.T) {
		subtest.Parallel()
		// Use testCase without mutating shared state.
	})
}
```

For an older supported Go version that needs an explicit closure copy,
use a distinct name such as `currentTestCase := testCase` and capture that name.
The per-iteration guarantee does not apply when a loop assigns to an existing
variable with `=` instead of declaring it with `:=`.
