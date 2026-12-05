# Zero-value Mutexes are Valid

`sync.Mutex` and `sync.RWMutex` have usable zero values; pointers to mutexes are
rarely needed. Prefer `var entriesMutex sync.Mutex` to `new(sync.Mutex)`.

In a struct used by pointer, keep the mutex as a named value field. Never embed
mutexes, even in unexported types: that exposes `Mutex`, `Lock`, and `Unlock` as part
of the outer API rather than keeping synchronization private.

**Bad:** embed the mutex, exposing its field and methods to callers.

```go
type SMap struct {
	sync.Mutex

	data map[string]string
}
```

**Good:** keep synchronization in a named field.

```go
type SMap struct {
	entriesMutex sync.Mutex
	data         map[string]string
}

func NewSMap() *SMap {
	return &SMap{data: make(map[string]string)}
}

func (currentMap *SMap) Get(key string) string {
	currentMap.entriesMutex.Lock()
	defer currentMap.entriesMutex.Unlock()
	return currentMap.data[key]
}
```
