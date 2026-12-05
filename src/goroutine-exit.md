# Wait for goroutines to exit

Every goroutine needs an owner that can wait for it. Signal cancellation before
waiting, without holding locks the worker needs to exit.

## Multiple Goroutines

Use `sync.WaitGroup`:

```go
var workers sync.WaitGroup
for workerIndex := 0; workerIndex < workerCount; workerIndex++ {
	workers.Go(doWork)
}
workers.Wait()
```

`WaitGroup.Go` requires Go 1.25+. On older supported versions, call `Add` before
starting each goroutine and defer `Done` inside it.

## One Goroutine

Use a completion channel closed by the goroutine:

```go
workerDone := make(chan struct{})
go func() {
	defer close(workerDone)
	// ...
}()
<-workerDone
```
