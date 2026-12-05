# Handle Errors Once

When a caller receives an error from a callee,
it can handle it in a variety of different ways
depending on what it knows about the error.

These include, but not are limited to:

- if the callee contract defines specific errors,
  matching the error with `errors.Is` or `errors.As`
  and handling the branches differently
- if the error is recoverable,
  logging the error and degrading gracefully
- if the error represents a domain-specific failure condition,
  returning a well-defined error
- returning the error, either [wrapped](error-wrap.md) or verbatim

Regardless of how the caller handles the error,
it should typically handle each error only once.
The caller should not, for example, log the error and then return it,
because *its* callers may handle the error as well.

For example, consider the following cases:

<table>
<thead><tr><th>Description</th><th>Code</th></tr></thead>
<tbody>
<tr><td>

**Bad**: Log the error and return it

Callers further up the stack will likely take a similar action with the error.
Doing so makes a lot of noise in the application logs for little value.

</td><td>

```go
user, userLookupError := getUser(userID)
if userLookupError != nil {
	// BAD: See description
	log.Printf("Could not get user %q: %v", userID, userLookupError)
	return userLookupError
}
```

</td></tr>
<tr><td>

**Good**: Wrap the error and return it

Callers further up the stack will handle the error.
Use of `%w` ensures they can match the error with `errors.Is` or `errors.As`
if relevant.

</td><td>

```go
user, userLookupError := getUser(userID)
if userLookupError != nil {
	return fmt.Errorf("get user %q: %w", userID, userLookupError)
}
```

</td></tr>
<tr><td>

**Good**: Log the error and degrade gracefully

If the operation isn't strictly necessary,
we can provide a degraded but unbroken experience
by recovering from it.

</td><td>

```go
if metricsError := emitMetrics(); metricsError != nil {
	// Failure to write metrics should not
	// break the application.
	log.Printf("Could not emit metrics: %v", metricsError)
}

```

</td></tr>
<tr><td>

**Good**: Match the error and degrade gracefully

If the callee defines a specific error in its contract,
and the failure is recoverable,
match on that error case and degrade gracefully.
For all other cases, wrap the error and return it.

Callers further up the stack will handle other errors.

</td><td>

```go
timeZone, timeZoneError := getUserTimeZone(userID)
if timeZoneError != nil {
	if errors.Is(timeZoneError, ErrUserNotFound) {
		// User doesn't exist. Use UTC.
		timeZone = time.UTC
	} else {
		return fmt.Errorf("get user %q: %w", userID, timeZoneError)
	}
}
```

</td></tr>
</tbody></table>
