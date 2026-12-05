# Copy Slices and Maps at Boundaries

Slices and maps share underlying data. Document whether a boundary retains, copies,
or borrows it. Copy retained data when later caller mutations must not affect it.
A synchronous call may borrow data if its contract forbids caller mutation during
the call. Skip redundant copies when the operation already creates its own representation.

## Receiving Slices and Maps

Storing an argument directly lets later caller mutations change internal state.
Copy it when that violates the contract.

**Bad:** retain the caller's slice without copying.

```go
func (currentDriver *Driver) SetTrips(trips []Trip) {
	currentDriver.trips = trips
}
```

**Good:** copy the slice before retaining it.

```go
func (currentDriver *Driver) SetTrips(trips []Trip) {
	currentDriver.trips = make([]Trip, len(trips))
	copy(currentDriver.trips, trips)
}
```

After `driver.SetTrips(trips)`, assigning to `trips[0]` cannot change `driver.trips[0]`.

## Returning Slices and Maps

Returning internal data exposes it to caller mutation. Even if access inside the
method is locked, accesses after return can race.

```go
type Stats struct {
	countersMutex sync.Mutex
	counters      map[string]int
}
```

**Bad:** return the internal map; the deferred unlock leaves caller accesses unprotected.

```go
func (currentStats *Stats) Snapshot() map[string]int {
	currentStats.countersMutex.Lock()
	defer currentStats.countersMutex.Unlock()
	return currentStats.counters
}
```

**Good:** copy the map while holding the lock and return the snapshot.

```go
func (currentStats *Stats) Snapshot() map[string]int {
	currentStats.countersMutex.Lock()
	defer currentStats.countersMutex.Unlock()

	result := make(map[string]int, len(currentStats.counters))
	for key, value := range currentStats.counters {
		result[key] = value
	}
	return result
}
```

These copies, like `maps.Clone` and `slices.Clone`, are shallow: slices, maps, and
pointers inside elements remain shared. Document whether that meets the ownership contract.
