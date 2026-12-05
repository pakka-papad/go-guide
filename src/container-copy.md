# Copy Slices and Maps at Boundaries

Slices and maps refer to shared underlying data.
Document whether a boundary retains, copies, or borrows that data.
Copy retained data when later caller mutations must not affect it.
A synchronous operation may borrow data for the duration of the call
if its contract requires the caller not to mutate it during that call.
Do not add a redundant copy when the operation already creates its own representation.

## Receiving Slices and Maps

Keep in mind that users can modify a map or slice you received as an argument
if you store a reference to it.

<table>
<thead><tr><th>Bad</th> <th>Good</th></tr></thead>
<tbody>
<tr>
<td>

```go
func (currentDriver *Driver) SetTrips(trips []Trip) {
  currentDriver.trips = trips
}

trips := ...
driver.SetTrips(trips)

// Did you mean to modify driver.trips?
trips[0] = ...
```

</td>
<td>

```go
func (currentDriver *Driver) SetTrips(trips []Trip) {
  currentDriver.trips = make([]Trip, len(trips))
  copy(currentDriver.trips, trips)
}

trips := ...
driver.SetTrips(trips)

// We can now modify trips[0] without affecting driver.trips.
trips[0] = ...
```

</td>
</tr>

</tbody>
</table>

## Returning Slices and Maps

Similarly, be wary of user modifications to maps or slices exposing internal
state.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
type Stats struct {
  countersMutex sync.Mutex
  counters map[string]int
}

// Snapshot returns the current stats.
func (currentStats *Stats) Snapshot() map[string]int {
  currentStats.countersMutex.Lock()
  defer currentStats.countersMutex.Unlock()

  return currentStats.counters
}

// snapshot is no longer protected by the mutex, so any
// access to the snapshot is subject to data races.
snapshot := stats.Snapshot()
```

</td><td>

```go
type Stats struct {
  countersMutex sync.Mutex
  counters map[string]int
}

func (currentStats *Stats) Snapshot() map[string]int {
  currentStats.countersMutex.Lock()
  defer currentStats.countersMutex.Unlock()

  result := make(map[string]int, len(currentStats.counters))
  for key, value := range currentStats.counters {
    result[key] = value
  }
  return result
}

// Snapshot is now a copy.
snapshot := stats.Snapshot()
```

</td></tr>
</tbody></table>


Copies made by `maps.Clone` and `slices.Clone` are shallow.
Referenced slices, maps, and pointers inside elements remain shared.
Document whether a shallow copy meets the ownership contract.
