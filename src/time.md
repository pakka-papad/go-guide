# Use `"time"` to handle time

Use the [`"time"`] package rather than assuming a day has 24 hours, an hour 60 minutes,
a week seven days, or a year 365 days. See [more falsehoods about time]. Adding 24 hours
does not always reach the next calendar day.

## Use `time.Time` for instants of time

Represent instants with [`time.Time`], not integers, and use its methods to compare,
add, or subtract times. For a start-inclusive, stop-exclusive interval:

```go
func isActive(now, start, stop time.Time) bool {
	return (start.Before(now) || start.Equal(now)) && now.Before(stop)
}
```

## Use `time.Duration` for periods of time

Use [`time.Duration`] instead of integers with implicit units:

```go
func poll(delay time.Duration) {
	for {
		// ...
		time.Sleep(delay)
	}
}
```

Call `poll(10 * time.Second)`, not `poll(10)` with an undocumented integer unit.
Use [`Time.AddDate`] for calendar changes and [`Time.Add`] for elapsed time:

```go
nextDay := currentTime.AddDate(0 /* years */, 0 /* months */, 1 /* days */)
after24Hours := currentTime.Add(24 * time.Hour)
```

`AddDate` applies calendar changes in the time's location and normalizes results
like `time.Date`. For skipped or repeated local times, the timezone choice is not
guaranteed. `Add(24 * time.Hour)` advances exactly 24 hours, which may land on a
different local time or calendar date.

## Use `time.Time` and `time.Duration` with external systems

Use these types where supported:

| System | Support |
| --- | --- |
| Command-line [`flag`] | `time.Duration` via [`time.ParseDuration`] |
| JSON ([`encoding/json`]) | `time.Time` as [RFC 3339]; see [`UnmarshalJSON`] |
| SQL ([`database/sql`]) | `DATETIME`/`TIMESTAMP` to and from `time.Time`, if the driver supports it |
| YAML ([`gopkg.in/yaml.v2`]) | `time.Time` as RFC 3339; `time.Duration` via `time.ParseDuration` |

When durations cannot use a native representation, use `int` or `float64` with the
unit in the field name. JSON has no built-in duration string format, so make units explicit:

```go
// {"intervalMillis": 2000}, not {"interval": 2} with an unspecified unit.
type Config struct {
	IntervalMillis int `json:"intervalMillis"`
}
```

When `time.Time` is unavailable, use an RFC 3339 string unless another format is agreed.
[`Time.UnmarshalText`] uses it by default; use [`time.RFC3339`] with `Time.Format`
and `time.Parse`.

The time package neither parses leap seconds ([8728]) nor includes them in arithmetic
([15190]); differences between instants omit intervening leap seconds.

[`"time"`]: https://pkg.go.dev/time
[more falsehoods about time]: https://infiniteundo.com/post/25326999628/falsehoods-programmers-believe-about-time
[`time.Time`]: https://pkg.go.dev/time#Time
[`time.Duration`]: https://pkg.go.dev/time#Duration
[`Time.AddDate`]: https://pkg.go.dev/time#Time.AddDate
[`Time.Add`]: https://pkg.go.dev/time#Time.Add
[`flag`]: https://pkg.go.dev/flag
[`time.ParseDuration`]: https://pkg.go.dev/time#ParseDuration
[`encoding/json`]: https://pkg.go.dev/encoding/json
[RFC 3339]: https://tools.ietf.org/html/rfc3339
[`UnmarshalJSON`]: https://pkg.go.dev/time#Time.UnmarshalJSON
[`database/sql`]: https://pkg.go.dev/database/sql
[`gopkg.in/yaml.v2`]: https://pkg.go.dev/gopkg.in/yaml.v2
[`Time.UnmarshalText`]: https://pkg.go.dev/time#Time.UnmarshalText
[`time.RFC3339`]: https://pkg.go.dev/time#RFC3339
[8728]: https://github.com/golang/go/issues/8728
[15190]: https://github.com/golang/go/issues/15190
