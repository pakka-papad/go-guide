# Wait for goroutines to exit

Every goroutine must have an owner that can wait for it to exit.

## Multiple Goroutines

Use a `sync.WaitGroup` when waiting for several goroutines.

```go
var workers sync.WaitGroup
for workerIndex := 0; workerIndex < workerCount; workerIndex++ {
	workers.Go(doWork)
}
workers.Wait()
```

`WaitGroup.Go` requires Go 1.25 or later.
On an older supported version, call `Add` before starting each goroutine
and defer `Done` inside it.

## One Goroutine

Use a completion channel that the goroutine closes when it is done.

```go
workerDone := make(chan struct{})
go func() {
	defer close(workerDone)
	// ...
}()
<-workerDone
```

Signal cancellation before waiting, and do not hold a lock the worker needs to exit.
