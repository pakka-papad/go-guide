# Prefer strconv over fmt

For primitive conversions to and from strings, prefer the faster `strconv` functions.
For example, use `strconv.Itoa(number)` instead of `fmt.Sprint(number)`.

Example benchmark results:

| Benchmark | Time | Allocations |
| --- | --- | --- |
| `BenchmarkFmtSprint-4` | 143 ns/op | 2 allocs/op |
| `BenchmarkStrconv-4` | 64.2 ns/op | 1 alloc/op |
