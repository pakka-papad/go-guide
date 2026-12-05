# Prefer Options Structs

Prefer a simple options struct for configuration, including public API boundaries.
Pass it by value when practical so that applying defaults does not mutate the caller's options.
Document defaults and valid ranges at the field declarations.
Validate configuration before acquiring resources or starting goroutines.

```go
// Options configures a store. Zero values select defaults.
type Options struct {
	// MaxSegmentSize is the target segment size in bytes.
	// Zero selects 256 MiB; negative values are invalid.
	MaxSegmentSize int64
}

func Open(directoryPath string, options Options) (*Store, error) {
	if options.MaxSegmentSize < 0 {
		return nil, errors.New("maximum segment size must not be negative")
	}
	if options.MaxSegmentSize == 0 {
		options.MaxSegmentSize = 256 << 20
	}
	return openStore(directoryPath, options)
}
```

Callers can use `Options{}` for defaults or specify individual fields by name.
Document whether options retain references to slices, maps, or pointers;
copying an options struct does not copy those referenced values.

## When Functional Options Help

Functional options are an alternative when a concrete API requirement makes them
clearer than a struct, or when extending an API that already uses them.
Do not introduce an `Option` interface, wrapper types, or `With...` functions
merely because more settings might be added later.
