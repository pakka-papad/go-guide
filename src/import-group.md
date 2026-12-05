# Import Group Ordering

Use two groups: standard library first, everything else second, as `goimports` does
by default. Separate them with a blank line:

```go
import (
	"fmt"
	"os"

	"example.com/project/store"
	"golang.org/x/sync/errgroup"
)
```
