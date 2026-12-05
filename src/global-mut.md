# Avoid Mutable Globals

Inject dependencies instead of mutating globals, including function values.

**Bad:** replace a package-level clock in tests, even with deferred restoration.

```go
var timeNow = time.Now

func sign(message string) string {
	return signWithTime(message, timeNow())
}

func TestSign(t *testing.T) {
	previousTimeNow := timeNow
	timeNow = func() time.Time { return someFixedTime }
	defer func() { timeNow = previousTimeNow }()
	if got := sign(give); got != want {
		t.Fatalf("sign(%q) = %q, want %q", give, got, want)
	}
}
```

**Good:** give each signer its own clock.

```go
type signer struct {
	now func() time.Time
}

func newSigner() *signer {
	return &signer{now: time.Now}
}

func (currentSigner *signer) Sign(message string) string {
	return signWithTime(message, currentSigner.now())
}
```

A test can replace that instance's clock without changing and restoring global state:

```go
func TestSigner(t *testing.T) {
	currentSigner := newSigner()
	currentSigner.now = func() time.Time { return someFixedTime }
	if got := currentSigner.Sign(give); got != want {
		t.Fatalf("Sign(%q) = %q, want %q", give, got, want)
	}
}
```
