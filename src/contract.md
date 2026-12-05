# Document Contracts and Ownership

Keep non-obvious contracts and reasons near the declarations or operations they explain:

- Public functions: inputs, outputs, and caller requirements.
- Slices and maps: whether arguments are retained, copied, or borrowed during a call,
  and whether returned data belongs to the caller.
- Resources and types: ownership, zero-value usability, and copying after first use.
- Locks: guarded fields, which locks helpers require, and ordering when multiple locks are needed.
- Goroutines: how they stop and how shutdown waits for exit.
- Persistence: durability, write/sync failure outcomes, and whether reopening is required.

```go
// Store owns one database directory and its open segment files.
// Obtain a Store with Open; it must not be copied after first use.
type Store struct {
	// Serializes appends, syncing, and index publication in append order.
	writeMutex sync.Mutex
	writeError error // Guarded by writeMutex; a failed write requires reopening.
}
```

Inside functions, explain algorithmic decisions, ordering constraints, and concurrency
guarantees. Do not narrate obvious assignments or add comments to meet a quota.
