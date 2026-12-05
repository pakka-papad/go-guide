# Unnecessary Else

When both branches only assign the same variable, initialize the default and
override it in one `if`:

```go
amount := 10
if useLargeAmount {
	amount = 100
}
```

This replaces declaring `amount` and assigning `100` in the `if` and `10` in `else`.
