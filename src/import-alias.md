# Import Aliasing

Alias imports when the package name differs from the path's final element:

```go
import (
	"net/http"

	client "example.com/client-go"
	trace "example.com/trace/v2"
)
```

Otherwise, alias only to resolve a conflict between imported package names.

**Bad:** rename both packages when one alias would resolve the conflict.

```go
import (
	runtimetrace "runtime/trace"

	nettrace "golang.org/x/net/trace"
)
```

**Good:** alias only one of the conflicting packages.

```go
import (
	"runtime/trace"

	nettrace "golang.org/x/net/trace"
)
```
