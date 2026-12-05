# Avoid `init()`

Avoid `init()` where possible. When `init()` is unavoidable or desirable, code
should attempt to:

1. Be completely deterministic, regardless of program environment or invocation.
2. Avoid depending on the ordering or side-effects of other `init()` functions.
   While `init()` ordering is well-known, code can change, and thus
   relationships between `init()` functions can make code brittle and
   error-prone.
3. Avoid accessing or manipulating global or environment state, such as machine
   information, environment variables, working directory, program
   arguments/inputs, etc.
4. Avoid I/O, including both filesystem, network, and system calls.

Code that cannot satisfy these requirements likely belongs as a helper to be
called as part of `main()` (or elsewhere in a program's lifecycle), or be
written as part of `main()` itself. In particular, libraries that are intended
to be used by other programs should take special care to be completely
deterministic and not perform "init magic".

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
type Foo struct {
	// ...
}

var defaultFoo Foo

func init() {
	defaultFoo = Foo{
		// ...
	}
}
```

</td><td>

```go
var defaultFoo = Foo{
	// ...
}

// or, better, for testability:

var defaultFoo = newDefaultFoo()

func newDefaultFoo() Foo {
	return Foo{
		// ...
	}
}
```

</td></tr>
<tr><td>

```go
type Config struct {
	// ...
}

var config Config

func init() {
	// Bad: based on current directory
	workingDirectory, _ := os.Getwd()

	// Bad: I/O
	rawConfig, _ := os.ReadFile(
		filepath.Join(workingDirectory, "config", "config.yaml"),
	)

	yaml.Unmarshal(rawConfig, &config)
}
```

</td><td>

```go
type Config struct {
	// ...
}

func loadConfig() (Config, error) {
	workingDirectory, directoryError := os.Getwd()
	if directoryError != nil {
		return Config{}, fmt.Errorf("get working directory: %w", directoryError)
	}

	rawConfig, configReadError := os.ReadFile(
		filepath.Join(workingDirectory, "config", "config.yaml"),
	)
	if configReadError != nil {
		return Config{}, fmt.Errorf("read config: %w", configReadError)
	}

	var config Config
	if decodeError := yaml.Unmarshal(rawConfig, &config); decodeError != nil {
		return Config{}, fmt.Errorf("decode config: %w", decodeError)
	}

	return config, nil
}
```

</td></tr>
</tbody></table>

Considering the above, some situations in which `init()` may be preferable or
necessary might include:

- Complex expressions that cannot be represented as single assignments.
- Pluggable hooks, such as `database/sql` dialects, encoding type registries, etc.
- Optimizations to [Google Cloud Functions] and other forms of deterministic
  precomputation.

  [Google Cloud Functions]: https://cloud.google.com/functions/docs/bestpractices/tips#use_global_variables_to_reuse_objects_in_future_invocations
