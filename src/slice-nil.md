# nil is a valid slice

`nil` is a valid slice of length 0.

## Returning Empty Slices

Return `nil` rather than allocating an empty slice.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
if x == "" {
	return []int{}
}
```

</td><td>

```go
if x == "" {
	return nil
}
```

</td></tr>
</tbody></table>

## Checking Emptiness

Check `len(values) == 0`, not whether a slice is `nil`.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
func isEmpty(values []string) bool {
	return values == nil
}
```

</td><td>

```go
func isEmpty(values []string) bool {
	return len(values) == 0
}
```

</td></tr>
</tbody></table>

## Declaring Empty Slices

The zero value is ready for appending without an initial allocation.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
numbers := []int{}
// or, numbers := make([]int)

if add1 {
	numbers = append(numbers, 1)
}

if add2 {
	numbers = append(numbers, 2)
}
```

</td><td>

```go
var numbers []int

if add1 {
	numbers = append(numbers, 1)
}

if add2 {
	numbers = append(numbers, 2)
}
```

</td></tr>
</tbody></table>

Remember that, while it is a valid slice, a nil slice is not equivalent to an
allocated slice of length 0 - one is nil and the other is not - and the two may
be treated differently in different situations (such as serialization).
