# Exit in Main

Call [`os.Exit`] or [`log.Fatal*`] **only in `main()`**, including library functions
that exit internally. Other functions must return errors; [do not panic](panic.md)
to exit.

```go
func main() {
	body, fileReadError := readFile(filePath)
	if fileReadError != nil {
		log.Fatal(fileReadError)
	}
	fmt.Println(body)
}

func readFile(filePath string) (string, error) {
	contents, readError := os.ReadFile(filePath)
	if readError != nil {
		return "", readError
	}
	return string(contents), nil
}
```

Exits hidden in helpers obscure control flow, terminate tests and skip remaining
tests, and bypass deferred cleanup. Keep cleanup in functions that return before
`main` exits; see [Exit Once](exit-once.md).

[`os.Exit`]: https://pkg.go.dev/os#Exit
[`log.Fatal*`]: https://pkg.go.dev/log#Fatal
