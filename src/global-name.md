# Name Package-Level Values Clearly

Use descriptive MixedCaps for package variables and constants, without an underscore
prefix. An initial capital controls export visibility:

```go
const (
	recordHeaderSize = 17
	maxRecordSize    = 64 << 20
)

var recordCRCTable = crc32.MakeTable(crc32.Castagnoli)
```

Do not shadow package-level values inside functions; use a distinct local name such as
`configuredSegmentSize`. Keep values local unless shared or part of the package's
contract; see [Reduce Scope of Variables](var-scope.md).

Sentinel errors keep their `Err`/`err` prefixes; see [Error Naming](error-name.md).
The blank identifier `_` still discards results and checks interface compliance.
