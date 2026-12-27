# Distributed lifecycle checks

Verify worker registration, bindings, retry routes, concurrency and replicas
from repository evidence. Name assumptions. Code presence cannot prove execution.

- **Admission.** After rejection, ACK or deadline, who owns the work?
  Trace durable state, retries and deduplication. Can pending work lose its
  worker or wakeup? Can timed-out work still apply effects?
- **Completion.** Separate ACK, response, timeout and cancellation from
  domain success or failure. Find the settling transition and remaining writers.
- **After I/O.** Check rereads and atomic write predicates on current status,
  version, owner and lease. A reread alone leaves a race before the write.
  Local generations cannot fence other processes.
- **Delivery.** Replay duplicates, reordering and crashes between claim,
  effect, persistence and ACK. What can successors discover, lose or repeat?
  Preserve idempotency. A database transaction cannot cover an external call.
- **Recovery.** Trace durable wakeups, retries or reconciliation, including
  expired leases. Each pass must advance or reschedule. Do bounded batches
  eventually reach all eligible work despite filters, failing records or
  fixed first pages?
