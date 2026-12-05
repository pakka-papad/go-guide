# Omit Zero Value Fields in Structs

Omit zero-valued fields from keyed literals unless they add meaningful context:

```go
user := User{FirstName: "John", LastName: "Doe"}
// No need to add MiddleName: "" or Admin: false.
```

Explicit zero values can clarify expectations in [test tables](test-table.md):

```go
testCases := []struct {
	give string
	want int
}{
	{give: "0", want: 0},
}
```
