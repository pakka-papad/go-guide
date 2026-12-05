# Defer to Clean Up

Use `defer` for cleanup owned by the function and due at its exit, such as closing
a file or releasing a lock. It makes ownership and cleanup on every return path clear:

```go
counter.Lock()
defer counter.Unlock()

if counter.count < 10 {
	return counter.count
}
counter.count++
return counter.count
```

Release a lock explicitly if its critical section must end earlier, such as before
blocking on an event queue or waiting for a goroutine. Document the boundary and
release it on every path. Do not defer closing a resource whose ownership is returned.

Check cleanup errors when correctness depends on them. In persistence code, an unchecked
deferred `Close` does not replace checking write, sync, and close outcomes. If both the
operation and cleanup can fail, use `errors.Join`:

```go
syncError := segmentFile.Sync()
closeError := segmentFile.Close()
return errors.Join(syncError, closeError)
```

When deferred cleanup must affect the returned error, use an operation-specific named
error result and do not shadow it.
