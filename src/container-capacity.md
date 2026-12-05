# Prefer Specifying Container Capacity

Specify known container capacity to reduce growth, copying, and allocations.

## Specifying Map Capacity Hints

Use `make(map[T1]T2, hint)` when the expected entry count is known.

**Bad:** omit an available size hint.

```go
entries := make(map[string]os.DirEntry)
```

**Good:** size the map for the entries it will hold.

```go
files, directoryReadError := os.ReadDir("./files")
if directoryReadError != nil {
	return directoryReadError
}
entries := make(map[string]os.DirEntry, len(files))
for _, entry := range files {
	entries[entry.Name()] = entry
}
```

A hint approximates initial map storage and can reduce growth allocations compared
with omitting it. It does not guarantee full preallocation: inserts can allocate
even before the hinted entry count is reached.

## Specifying Slice Capacity

Use `make([]T, length, capacity)`, especially before appending a known number of elements.

**Bad:** start with zero capacity despite knowing the final size.

```go
data := make([]int, 0)
```

**Good:** allocate capacity for all `size` elements before appending.

```go
data := make([]int, 0, size)
for value := 0; value < size; value++ {
	data = append(data, value)
}
```

Slice capacity guarantees enough backing storage for that many elements. Appends
within capacity do not reallocate it; exceeding capacity requires growth. Omitting
capacity, as in `make([]int, 0)`, can cause repeated growth.

Example benchmark results:

| Benchmark | Slice initialization | Iterations | Total time |
| --- | --- | --- | --- |
| `BenchmarkBad-4` | `make([]int, 0)` | 100000000 | 2.48s |
| `BenchmarkGood-4` | `make([]int, 0, size)` | 100000000 | 0.21s |
