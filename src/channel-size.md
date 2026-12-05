# Choose Channel Capacity Deliberately

Use unbuffered channels for rendezvous, size-one channels for a single pending
notification or result when those semantics fit, and larger buffers for deliberate, bounded work or event queues.

For a buffered queue, document its bound and rationale, full-queue behavior
(block, drop, or error), who closes it, how consumers drain or stop, and which
locks producers may hold while blocked.

```go
// Cap pending event metadata at 128 entries. Producers block when full;
// accounting events must never be dropped. Send after releasing the write lock.
// Shutdown stops producers, closes the queue, and waits for the consumer to drain it.
const storeEventBufferSize = 128
events := make(chan storeEvent, storeEventBufferSize)
```

This capacity is an example, not a default. Validate it against workload measurements
when throughput matters. A buffer delays backpressure; it cannot eliminate it or fix
a shutdown deadlock.
