# Group Similar Declarations

Group related imports, constants, variables, and types with parentheses:

```go
import (
	"fmt"
	"os"
)

const (
	defaultWidth  = 80
	defaultHeight = 24
)

var (
	red   = color.New(0xff0000)
	green = color.New(0x00ff00)
	blue  = color.New(0x0000ff)
)

type (
	Area   float64
	Volume float64
)
```

Do not group unrelated declarations: for example, keep `EnvVar = "MY_ENV"` outside
an `Operation` enum's `Add`, `Subtract`, and `Multiply` constant group.

Variable, constant, and type groups can also appear inside functions.
Exception to grouping only related declarations: group adjacent variable declarations,
even unrelated ones. This takes precedence over using `:=` for each local:

```go
func (currentClient *client) request() {
	var (
		caller       = currentClient.name
		format       = "json"
		timeout      = 5 * time.Second
		requestError error
	)
	// ...
}
```
