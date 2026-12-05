# No goroutines in `init()`

Do not start background goroutines in `init()`.
Expose an owner that starts them explicitly and provides a shutdown method
that signals cancellation and waits for exit.
See [Avoid init()](init.md).

```go
// Worker owns a background task. It must not be copied after first use.
type Worker struct {
	cancel context.CancelFunc
	done   chan struct{}
}

func NewWorker() *Worker {
	workerContext, cancelWorker := context.WithCancel(context.Background())
	currentWorker := &Worker{
		cancel: cancelWorker,
		done:   make(chan struct{}),
	}
	go currentWorker.doWork(workerContext)
	return currentWorker
}

func (currentWorker *Worker) doWork(workerContext context.Context) {
	defer close(currentWorker.done)
	<-workerContext.Done()
}

// Shutdown stops the worker and waits for it to exit.
// Repeated or concurrent calls are safe.
func (currentWorker *Worker) Shutdown() {
	currentWorker.cancel()
	<-currentWorker.done
}
```

The example waits for cancellation; a real worker should also select on its work
source or pass the context to blocking operations so shutdown can complete.
Document how work errors reach the owner.
Use a `sync.WaitGroup` when waiting for multiple goroutines.
See [Wait for goroutines to exit](goroutine-exit.md).
