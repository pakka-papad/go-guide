# Choose Channel Capacity Deliberately

Use unbuffered channels for rendezvous and size-one channels for a single pending
notification or result when those semantics fit.
Larger buffers are appropriate for bounded work or event queues when their capacity
and behavior are deliberate.

For a buffered queue, document:

- What the capacity bounds and why that bound was chosen.
- Whether a full queue blocks producers, drops events, or returns an error.
- Who closes the channel and how consumers drain or stop.
- Which locks a producer may hold while blocked.

```go
// Bound pending event metadata to 128 entries to cap queue memory.
// Producers block when full; accounting events must never be dropped.
// Send after releasing the write lock. Shutdown stops producers,
// closes the queue, and waits for the consumer to drain it.
const storeEventBufferSize = 128
events := make(chan storeEvent, storeEventBufferSize)
```

This capacity is an example, not a default for other queues.
Check the choice against workload measurements when throughput matters.
A buffer delays backpressure; it does not eliminate it or fix a shutdown deadlock.
