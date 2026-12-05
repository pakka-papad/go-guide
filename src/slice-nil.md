# nil is a valid slice

A nil slice has length zero, but differs from an initialized empty slice in contexts
such as serialization.

## Returning Empty Slices

Prefer `return nil` to `return []int{}` when the contract does not require a non-nil slice.

## Checking Emptiness

Use `len(values) == 0`; `values == nil` does not detect non-nil empty slices.

## Declaring Empty Slices

Prefer `var numbers []int` to `numbers := []int{}` or `make([]int, 0)`.
The zero value needs no initial allocation and is ready for append:

```go
var numbers []int
if add1 {
	numbers = append(numbers, 1)
}
if add2 {
	numbers = append(numbers, 2)
}
```
