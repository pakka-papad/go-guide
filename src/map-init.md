# Initializing Maps

Prefer `make` for empty or programmatically populated maps. It distinguishes
initialization from a nil declaration and lets you add a capacity hint.

**Bad (style):** an empty literal is writable, but makes initialization less distinct
from a nil declaration.

```go
var entries = map[string]int{}
```

**Good:** use `make` to distinguish an initialized map from a nil map.

```go
var (
	entries = make(map[string]int) // Safe to read and write.
	pending map[string]int         // Nil: safe to read, panics on writes.
)
```

Provide a [capacity hint](container-capacity.md#specifying-map-capacity-hints)
when available. For a fixed initial set of entries, use a literal instead of
`make` followed by assignments:

```go
entries := map[string]int{
	"first":  1,
	"second": 2,
	"third":  3,
}
```
