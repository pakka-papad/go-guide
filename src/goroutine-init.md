# No goroutines in `init()`

Start background goroutines through an explicit owner, not in [`init()`](init.md).
Provide shutdown that cancels and waits:

```go
// Worker owns a background task; it must not be copied after first use.
type Worker struct {
	cancel context.CancelFunc
	done   chan struct{}
}

func NewWorker() *Worker {
	workerContext, cancelWorker := context.WithCancel(context.Background())
	currentWorker := &Worker{cancel: cancelWorker, done: make(chan struct{})}
	go currentWorker.doWork(workerContext)
	return currentWorker
}

func (currentWorker *Worker) doWork(workerContext context.Context) {
	defer close(currentWorker.done)
	<-workerContext.Done()
}

// Shutdown cancels and waits; repeated or concurrent calls are safe.
func (currentWorker *Worker) Shutdown() {
	currentWorker.cancel()
	<-currentWorker.done
}
```

A real worker must also select on its work source or pass the context to blocking
operations so cancellation can finish. Document how work errors reach the owner.
For multiple goroutines, use a `sync.WaitGroup`; see [Wait for goroutines to exit](goroutine-exit.md).
