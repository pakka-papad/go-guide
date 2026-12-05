# Initializing Struct References

Use `&T{}` rather than `new(T)`, consistent with value literals. Set known fields
in the literal instead of assigning them afterward:

```go
value := T{Name: "foo"}
pointer := &T{Name: "bar"}
```
