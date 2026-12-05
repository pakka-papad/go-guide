# Avoid repeated string-to-byte conversions

Convert a fixed string once and reuse the byte slice rather than converting on each write.

**Bad:** convert inside every loop iteration.

```go
for benchmarkIndex := 0; benchmarkIndex < b.N; benchmarkIndex++ {
	if _, writeError := writer.Write([]byte("Hello world")); writeError != nil {
		b.Fatal(writeError)
	}
}
```

**Good:** convert before the loop and reuse the bytes.

```go
data := []byte("Hello world")
for benchmarkIndex := 0; benchmarkIndex < b.N; benchmarkIndex++ {
	if _, writeError := writer.Write(data); writeError != nil {
		b.Fatal(writeError)
	}
}
```

Example benchmark results:

| Benchmark | Conversion | Iterations | Time |
| --- | --- | --- | --- |
| `BenchmarkBad-4` | Repeated inside the loop | 50000000 | 22.2 ns/op |
| `BenchmarkGood-4` | Once before the loop; bytes reused | 500000000 | 3.25 ns/op |
