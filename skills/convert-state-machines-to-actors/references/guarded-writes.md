# Guarded writes

## Protect every input

Normalise entity keys once at entry (case, whitespace, format, collation).
An entity version cannot protect mutable parents or quotas. Avoid stale
snapshots, preloaded entities and ORM identity maps.

- **Locks.** Acquire in fixed order. Read after locking or with
  `SELECT ... FOR UPDATE`. Lock every mutable input and write in the
  same transaction.
- **Compare-and-set.** Use `UPDATE ... SET state=:next, version=:v+1
  WHERE id=:id AND version=:v`. Every writer including bypasses increments
  the version. Fold other inputs into that row or check each version or
  status transactionally.
- **Conditional stores.** Guard inputs in the write predicate without a
  lock attribute.
- **Unique keys** protect creation and uniqueness claims only. Distinguish
  concurrent creation from a real constraint violation.

On failed conditions, zero-row compare-and-set or concurrent creation,
reload from storage, check the receipt and recompute after rollback.
Never replay stale next state.

## Protect the scope

PostgreSQL row locks miss absent rows. For creation or cross-row rules,
lock the owner or use `pg_advisory_xact_lock` on its key (two integers or
wide hash). Lock the scope row for aggregate quotas. MySQL locking depends
on index, predicate and isolation. Use unique-key equality on the owner,
inserting with conflict ignored first if needed.

Never guard with locks that outlive the transaction. Session locks
(`pg_advisory_lock`, `GET_LOCK`) leak through pools. MySQL lacks
transaction-scoped named locks. Separately committed lock rows survive crashes.

## Commit and replay

Commit state, full context, receipts and pending intents or outbox rows
in one transaction. Otherwise fit them in one item within store limits
throughout redelivery. Escalate if neither works.

Each entry point needs a unique event key stable across deliveries, never
a delivery tag. Allow keyless re-evaluation against current state only
for declared replay no-ops. Increments and debits require keys.

Store a unique receipt per entity and event key, as a row or embedded entry.
Retain all through possible redelivery. Document safe cleanup. A last-key
field loses older replays. Under guard before transitioning, return recorded
outcomes or conflict on changed parameters.

## Retry and observe

Roll back the whole transaction on deadlock, serialisation failure or lock
timeout (some engines undo one statement). Retry only confirmed rollbacks
with bounded jittered backoff, fresh reads, receipt check and recomputation.
Resolve unknown commits by event key. Without one return `uncertain`.

Map `rejected` (stop), `contended` (retries exhausted, caller may retry)
and `uncertain` (reconcile) to existing errors. Preserve constraint errors.
Log once per outcome (`rejected`, `committed`, `effect_sent`,
`stale_result_rejected`) by entity ID without personal data.
