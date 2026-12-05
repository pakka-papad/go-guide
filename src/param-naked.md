# Avoid Naked Parameters

Label unclear arguments with C-style parameter comments:

```go
// func printInfo(name string, isLocal, done bool)
printInfo("foo", true /* isLocal */, true /* done */)
```

Prefer custom types to unclear booleans for readability, type safety, and possible
additional states:

```go
type Region int

const (
	UnknownRegion Region = iota
	Local
)

type Status int

const (
	StatusReady Status = iota + 1
	StatusDone
	// A StatusInProgress could be added later.
)

func printInfo(name string, region Region, status Status)
```
