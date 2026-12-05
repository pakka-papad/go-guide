# Document Contracts and Ownership

Explain contracts and reasons that are not apparent from the code alone.
Keep these comments near the declarations or operations they describe.

- Document what a public function accepts, returns, and requires from its caller.
- State whether slice and map arguments are retained, copied, or borrowed during a call,
  and whether returned data belongs to the caller.
- Describe resource ownership, whether a zero value is usable, and whether a type
  may be copied after first use.
- Explain which locks guard shared fields and which locks an internal helper requires.
  Document lock ordering when operations need multiple locks.
- State how background goroutines stop and how shutdown waits for them.
- For persistence APIs, describe durability and the possible outcomes of write or sync errors,
  including whether callers must reopen the store.

```go
// Store owns one database directory and its open segment files.
// Obtain a Store with Open; it must not be copied after first use.
type Store struct {
	// Serializes appends, syncing, and index publication in append order.
	writeMutex sync.Mutex
	writeError error // Guarded by writeMutex; a failed write requires reopening.
}
```

Explain algorithmic decisions inside function bodies, especially ordering constraints
and concurrency guarantees.
Do not narrate obvious assignments or add comments merely to reach a quota.
