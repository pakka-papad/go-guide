# Import Group Ordering

There should be two import groups:

- Standard library
- Everything else

This is the grouping applied by goimports by default.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
import (
	"fmt"
	"example.com/project/store"
	"golang.org/x/sync/errgroup"
	"os"
)
```

</td><td>

```go
import (
	"fmt"
	"os"

	"example.com/project/store"
	"golang.org/x/sync/errgroup"
)
```

</td></tr>
</tbody></table>
