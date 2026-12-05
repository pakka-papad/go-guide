# Defer to Clean Up

Use `defer` for cleanup that belongs at function exit, such as releasing
a lock held for the rest of the function or closing a file owned by that function.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
counter.Lock()
if counter.count < 10 {
	counter.Unlock()
	return counter.count
}

counter.count++
newCount := counter.count
counter.Unlock()

return newCount

// easy to miss unlocks due to multiple returns
```

</td><td>

```go
counter.Lock()
defer counter.Unlock()

if counter.count < 10 {
	return counter.count
}

counter.count++
return counter.count

// more readable
```

</td></tr>
</tbody></table>

Prefer `defer` when it makes ownership and all return paths clear.
Release a lock explicitly when its critical section must end before the function does,
such as before blocking on an event queue or waiting for a goroutine.
Document that boundary and ensure every path releases the lock.
Do not defer a close when ownership of the resource is being returned to the caller.

Check cleanup errors when they affect correctness.
In persistence code, an unchecked deferred `Close` is not a substitute for checking
write, sync, and close outcomes.
Use `errors.Join` when the main operation and cleanup can both fail:

```go
syncError := segmentFile.Sync()
closeError := segmentFile.Close()
return errors.Join(syncError, closeError)
```

A named error result is appropriate when deferred cleanup must affect the returned error.
Give it an operation-specific name and do not shadow it.
