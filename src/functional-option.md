# Prefer Options Structs

Prefer simple options structs, including at public API boundaries. Pass by value
when practical to apply defaults without mutating the caller's options. Document
defaults and valid ranges on fields; validate before acquiring resources or starting goroutines:

```go
// Options configures a store. Zero values select defaults.
type Options struct {
	// Target segment size in bytes; zero selects 256 MiB, negatives are invalid.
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

Use `Options{}` for defaults or name individual fields. Document retained references:
copying the struct does not copy referenced slices, maps, or pointer targets.

## When Functional Options Help

Use functional options when a concrete API requirement makes them clearer, or when
extending an API that already uses them. Do not add an `Option` interface, wrapper
types, or `With...` functions merely for possible future settings.
