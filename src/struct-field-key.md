# Use Field Names to Initialize Structs

Almost always specify field names. [`go vet`] checks unkeyed literals of imported
struct types; this convention also applies to local types.

**Bad:** initialize fields by position.

```go
user := User{"John", "Doe", true}
```

**Good:** name the fields explicitly.

```go
user := User{FirstName: "John", LastName: "Doe", Admin: true}
```

Exception: test tables with three or fewer fields may omit names:

```go
testCases := []struct {
	operation Operation
	want      string
}{
	{Add, "add"},
	{Subtract, "subtract"},
}
```

[`go vet`]: https://pkg.go.dev/cmd/vet
