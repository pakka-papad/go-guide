# Error Wrapping

When propagating an error:

- Return it unchanged if its type and message already provide enough context.
- Use `fmt.Errorf` with `%w` to add context while exposing the cause for matching
  and extraction. This is the usual default. Callers may rely on the wrapped sentinel
  or type, so document and test that contract.
- Use `%v` to include the cause's text without allowing callers to match it.
  You can expose the cause with `%w` later if needed.

Add useful context, such as `call service foo: connection refused`. Omit repeated
phrases like "failed to": prefer `x: y: new store: the error` to
`failed to x: failed to y: failed to create new store: the error`.

```go
currentStore, storeCreateError := store.New()
if storeCreateError != nil {
	return fmt.Errorf("new store: %w", storeCreateError)
}
```

When sending errors to another system, identify them as errors, for example with
an `err` log tag or a "Failed" prefix.
See [Don't just check errors, handle them gracefully].

[Don't just check errors, handle them gracefully]: https://dave.cheney.net/2016/04/27/dont-just-check-errors-handle-them-gracefully
