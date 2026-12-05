# Reduce Scope of Variables

Keep variables and constants close to the code that uses them.
Do not reduce scope at the expense of [avoiding shadowing](name-descriptive.md)
or [reducing nesting](nest-less.md).

If an operation only returns an error used in the condition and its body,
declare the error in the `if` statement:

```go
if writeError := os.WriteFile(filePath, data, 0644); writeError != nil {
	return writeError
}
```

Keep a result outside the `if` when later code needs it.
Name each error after its operation:

```go
data, readError := os.ReadFile(filePath)
if readError != nil {
	return readError
}
if decodeError := config.Decode(data); decodeError != nil {
	return decodeError
}
fmt.Println(config)
return nil
```

Constants do not need package scope unless they are shared across functions
or belong to the package's contract:

```go
func printDefaultPort() {
	const defaultPort = 8080
	fmt.Println("Default port", defaultPort)
}
```
