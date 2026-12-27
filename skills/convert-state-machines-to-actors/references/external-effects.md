# External effects

## Awaiting a result

Use two actor events. Commit `pending` with request ID and parameters,
call outside transactions, then record the result separately. Crashes
either side of dispatch look identical.

Ship a reconciler for stale requests. Query the receiver by ID when possible.
Resend with the original key and parameters only with user approval and
documented receiver deduplication, including concurrent calls, throughout
the resend window. A local ID alone is insufficient. Otherwise leave unresolved
requests `uncertain` for human review.

Accept results only while awaiting that ID, regardless of unrelated changes.
Compensate or escalate rejected results with realised effects.

## Outbox

Ship the relay and remove direct sends together. Key each effect by entity,
event key and stable effect ID or position to distinguish repeated effects.

Claim briefly (`SELECT ... FOR UPDATE SKIP LOCKED`, stamp owner and expiry, commit).
Send outside transactions. Mark sent only under a valid claim. Delivery is
at least once. Reclaim expired work only if deduplicated or safe to repeat.
Otherwise route it through reconciliation above.

For ordered delivery, sequence per entity in the actor transaction. Claim
only its earliest unsent effect. Expired senders may deliver late. Promise
order only when receivers enforce sequence.

## Leases

Increase the fencing token on takeover. Atomically guard writes by token
and unexpired lease using database time. The token still matches after
expiry until takeover. External calls require atomic rejection of stale
tokens at the receiver. Deduplication cannot fence distinct calls.
