# Start Enums at One

Declare enums with a custom type and an `iota` constant group. Usually start at one
so the zero value does not select an operation:

```go
type Operation int

const (
	Add      Operation = iota + 1 // 1
	Subtract                      // 2
	Multiply                      // 3
)
```

Use zero when it represents the desired default:

```go
type LogOutput int

const (
	LogToStdout LogOutput = iota // 0
	LogToFile                    // 1
	LogToRemote                  // 2
)
```

<!-- TODO: Document String methods for enums. -->
