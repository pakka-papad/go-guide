# Handle Errors Once

Handle each error once at the layer that has enough context. Depending on the contract,
match it with `errors.Is` or `errors.As`, recover and optionally log, translate it to
a domain error, or return it [wrapped](error-wrap.md) or unchanged.

Do not log an error and then return it: callers may log it again, creating noise.
Return context for the caller instead:

```go
user, userLookupError := getUser(userID)
if userLookupError != nil {
	return fmt.Errorf("get user %q: %w", userID, userLookupError)
}
```

Log and continue when an optional operation can fail without breaking the application:

```go
if metricsError := emitMetrics(); metricsError != nil {
	log.Printf("Could not emit metrics: %v", metricsError)
}
```

Recover from a documented, recoverable error and propagate other failures:

```go
timeZone, timeZoneError := getUserTimeZone(userID)
if timeZoneError != nil {
	if errors.Is(timeZoneError, ErrUserNotFound) {
		timeZone = time.UTC // User does not exist.
	} else {
		return fmt.Errorf("get user %q: %w", userID, timeZoneError)
	}
}
```

Wrapping with `%w` preserves matching and extraction for callers.
