# Zero-value Mutexes are Valid

The zero-value of `sync.Mutex` and `sync.RWMutex` is valid, so you almost
never need a pointer to a mutex.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
entriesMutex := new(sync.Mutex)
entriesMutex.Lock()
```

</td><td>

```go
var entriesMutex sync.Mutex
entriesMutex.Lock()
```

</td></tr>
</tbody></table>

If you use a struct by pointer, then the mutex should be a non-pointer field on
it. Do not embed the mutex on the struct, even if the struct is not exported.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
type SMap struct {
	sync.Mutex

	data map[string]string
}

func NewSMap() *SMap {
	return &SMap{
		data: make(map[string]string),
	}
}

func (currentMap *SMap) Get(key string) string {
	currentMap.Lock()
	defer currentMap.Unlock()

	return currentMap.data[key]
}
```

</td><td>

```go
type SMap struct {
	entriesMutex sync.Mutex

	data map[string]string
}

func NewSMap() *SMap {
	return &SMap{
		data: make(map[string]string),
	}
}

func (currentMap *SMap) Get(key string) string {
	currentMap.entriesMutex.Lock()
	defer currentMap.entriesMutex.Unlock()

	return currentMap.data[key]
}
```

</td></tr>

<tr><td>

The `Mutex` field, and the `Lock` and `Unlock` methods are unintentionally part
of the exported API of `SMap`.

</td><td>

The mutex and its methods are implementation details of `SMap` hidden from its
callers.

</td></tr>
</tbody></table>
