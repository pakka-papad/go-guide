# Avoid `init()`

Avoid `init()`. When needed, keep it deterministic regardless of environment or invocation:

- Do not depend on other `init()` functions' order or side effects; those dependencies
  become brittle as code changes, even though initialization order is defined.
- Avoid reading or modifying global/environment state: machine information,
  environment variables, working directory, or program inputs.
- Avoid filesystem, network, and other system-call I/O.

Move code that cannot meet these requirements to `main()` or a helper called during
the program's lifecycle. Libraries especially must avoid unpredictable initialization.

Initialize package values directly rather than assigning them in `init()`:

```go
var defaultFoo = Foo{ /* ... */ }
```

For testability, prefer a construction helper:

```go
var defaultFoo = newDefaultFoo()

func newDefaultFoo() Foo {
	return Foo{ /* ... */ }
}
```

Load environment-dependent configuration explicitly and propagate errors:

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

Valid uses of `init()` can include complex initialization not expressible as a single
assignment, plugin registration (`database/sql` drivers or encoding registries), and
deterministic precomputation such as [Google Cloud Functions] optimizations.

[Google Cloud Functions]: https://cloud.google.com/functions/docs/bestpractices/tips#use_global_variables_to_reuse_objects_in_future_invocations
