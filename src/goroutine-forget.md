# Don't fire-and-forget goroutines

Goroutines consume stack memory and scheduling CPU. Uncontrolled lifetimes can
accumulate these costs, retain otherwise unused objects and resources, and prevent
garbage collection. Do not leak goroutines in production.

Every goroutine must stop at a predictable time or accept a stop signal, and have
an owner that can wait for completion. Test cancellation and waiting; a leak checker
can supplement tests without being a required dependency for every worker.

```go
var (
	stop = make(chan struct{})
	done = make(chan struct{})
)
go func() {
	defer close(done)
	ticker := time.NewTicker(delay)
	defer ticker.Stop()
	for {
		select {
		case <-ticker.C:
			flush()
		case <-stop:
			return
		}
	}
}()

// During shutdown:
close(stop) // Signal cancellation.
<-done      // Wait for completion.
```

An endless `flush`/`Sleep` loop without cancellation lasts until process exit.
Stop producers before closing shared queues; wait without holding locks workers
need. Document whether shutdown drains work and how background errors reach callers.
