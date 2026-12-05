# Reduce Scope of Variables

Keep variables and constants near their use, without [shadowing](name-descriptive.md)
or increasing [nesting](nest-less.md).

If an operation returns only an error, declare it in `if` when only the condition
and body use it. Name the error after its operation:

```go
if writeError := os.WriteFile(filePath, data, 0644); writeError != nil {
	return writeError
}
```

Keep results outside the `if` when later code needs them:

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

Keep constants local unless shared across functions or part of the package contract:

```go
func printDefaultPort() {
	const defaultPort = 8080
	fmt.Println("Default port", defaultPort)
}
```
