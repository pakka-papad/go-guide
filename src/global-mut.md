# Avoid Mutable Globals

Avoid mutating global variables, instead opting for dependency injection.
This applies to function pointers as well as other kinds of values.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
// sign.go

var timeNow = time.Now

func sign(message string) string {
	now := timeNow()
	return signWithTime(message, now)
}
```

</td><td>

```go
// sign.go

type signer struct {
	now func() time.Time
}

func newSigner() *signer {
	return &signer{
		now: time.Now,
	}
}

func (currentSigner *signer) Sign(message string) string {
	now := currentSigner.now()
	return signWithTime(message, now)
}
```

</td></tr>
<tr><td>

```go
// sign_test.go

func TestSign(t *testing.T) {
	oldTimeNow := timeNow
	timeNow = func() time.Time {
		return someFixedTime
	}
	defer func() { timeNow = oldTimeNow }()

	assert.Equal(t, want, sign(give))
}
```

</td><td>

```go
// sign_test.go

func TestSigner(t *testing.T) {
	currentSigner := newSigner()
	currentSigner.now = func() time.Time {
		return someFixedTime
	}

	assert.Equal(t, want, currentSigner.Sign(give))
}
```

</td></tr>
</tbody></table>
