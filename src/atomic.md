# Use Standard-Library Typed Atomics

Prefer [`sync/atomic`] types such as `atomic.Bool` and `atomic.Int64` to atomic
functions on ordinary integers. Typed fields discourage unsynchronized access;
do not add wrapper dependencies when the standard library suffices.

```go
import "sync/atomic"

type segmentStatistics struct {
	obsoleteBytes atomic.Int64
}

func (statistics *segmentStatistics) accountObsolete(recordSize int64) {
	statistics.obsoleteBytes.Add(recordSize)
}
```

Typed atomics have usable zero values and must not be copied after first use.
They do not protect surrounding state or operation sequences; use a mutex for
invariants spanning multiple fields or operations.

[`sync/atomic`]: https://pkg.go.dev/sync/atomic
