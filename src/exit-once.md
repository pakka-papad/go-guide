# Exit Once

Prefer one exit point in `main()`. Put failure-prone logic in a separate function
that returns errors; this keeps `main` short, lets deferred cleanup finish, and makes
the logic testable. `log.Fatal`, `os.Exit`, and library calls that exit all bypass defers.

```go
func main() {
	if runError := run(os.Args[1:]); runError != nil {
		log.Fatal(runError)
	}
}

func run(args []string) error {
	if len(args) != 1 {
		return errors.New("missing file")
	}
	inputFile, openError := os.Open(args[0])
	if openError != nil {
		return openError
	}
	defer inputFile.Close()

	contents, readError := io.ReadAll(inputFile)
	if readError != nil {
		return readError
	}
	// Process contents.
	_ = contents
	return nil
}
```

Alternatively, print the error to `os.Stderr` with `fmt.Fprintln` and call `os.Exit(1)`.
For distinct failure codes, use `func run(args []string) int` and call
`os.Exit(run(os.Args[1:]))` in `main`. Tests can verify the returned code without exiting.

The helper's name and signature are flexible: accept raw arguments, parse them in
`main`, return a custom error carrying an exit code, or put business logic outside
`package main`. Keep process termination in one place in `main`.
