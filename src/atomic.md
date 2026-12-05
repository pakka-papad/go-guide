# Use Standard-Library Typed Atomics

Use the typed values in [`sync/atomic`], such as `atomic.Bool` and `atomic.Int64`,
rather than applying atomic functions to ordinary integer fields.
The typed API makes it harder to accidentally access a field without synchronization.
Do not add a wrapper dependency when the standard library covers the need.

  [`sync/atomic`]: https://pkg.go.dev/sync/atomic

```go
import "sync/atomic"

type segmentStatistics struct {
	obsoleteBytes atomic.Int64
}

func (statistics *segmentStatistics) accountObsolete(recordSize int64) {
	statistics.obsoleteBytes.Add(recordSize)
}
```

Typed atomic values have usable zero values and must not be copied after first use.
An atomic field does not protect surrounding state or a sequence of operations.
Use a mutex when an invariant spans several fields or operations.
