# Name Package-Level Values Clearly

Use descriptive MixedCaps names for package-level variables and constants.
Do not prefix names with an underscore just to identify package scope.
An initial capital letter controls whether a name is exported, as usual in Go.

```go
const (
	recordHeaderSize = 17
	maxRecordSize    = 64 << 20
)

var recordCRCTable = crc32.MakeTable(crc32.Castagnoli)
```

Do not shadow these names inside functions.
Choose a distinct name such as `configuredSegmentSize` for a local configuration value.
Keep values local unless they are shared or belong to the package's contract;
see [Reduce Scope of Variables](var-scope.md).

Sentinel errors retain the `Err` or `err` prefix; see [Error Naming](error-name.md).
The blank identifier `_` retains its usual uses, including discarding results
and checking interface compliance.
