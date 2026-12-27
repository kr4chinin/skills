---
name: convert-state-machines-to-actors
description: Convert a database-backed implicit state machine to one actor when asked to centralise writes or fix a race or lost update across multiple writers.
---

# Convert implicit state machines to actors

An actor owns persisted state. Writers send events to a stateless function.
The database remains authoritative across replicas and restarts.

Start from a `find-implicit-state-machines` finding, ticket or `path:line`.
Preserve the label. Take **Smell** only on request. Choose the goal first.

| Goal | Stop if existing work covers | Test needed before conversion |
| --- | --- | --- |
| Fix a defect (Confirmed or Likely) | The defect | Repeated failure for the reported reason |
| One owner explicitly requested | The conversion | Same failure or green baseline pinning current behaviour |

For defect fixes, recommend one conditional write and stop if it covers all
local runtime writers (`UPDATE ... WHERE status = :expected`, check row count).
Decide now if known, otherwise after step 3.

For several machines, plan beside the report or in project plans. List
`actor | writers to move | red or baseline test`. Sequence shared write paths.
Ask once about all versus a pilot. Convert one actor per change through
steps 1–7. Leave local quotas, rate limits, backoff and worker loops alone
unless they write shared state. Account for every finding, including skips.

## 1. Check existing work

Check file history, branches and open PRs. Report overlaps and apply the stop rule.

## 2. Reproduce before changing code

For ownership alone, pin current behaviour with green tests. For defects,
write a replay test asserting the specific state or error. Race tests need
two independent sessions matching production engine, major version, isolation
and pooling. Mocks, memory stores and process locks cannot prove replica safety.

Force the reported order via a second connection holding the row or key.
On nonblocking stores use a read/write barrier with test-only hooks.
Verify actual interleaving (e.g. both read before either wrote).

- **Red** repeatedly for the right reason → proceed.
- **Green** with verified order → report attempts and non-reproduction.
  Stop defect work. For explicit ownership without a reproduced defect,
  first pin relevant sequences with passing tests.
- **Blocked** by settings, a shared test transaction or missing interleaving
  → repair the harness (e.g. Django `TransactionTestCase`) and retry.
  Otherwise stop and report the blocker.

## 3. Inventory every writer

Search columns, tables, repository methods and raw SQL in handlers, workers,
schedulers, consumers, CLI/admin tools, seeds, fixtures, migrations, backfills
and whole-entity saves. Check triggers, cascades, grants and other services.

Record each hit as `writer | path:line | current guard | destination`.
Choose actor, bypass (local exception with reason) or out of band (external).
Unless the user identified external writers, include
`writers outside this repository: unknown` even after a clean local search.

## 4. Design the actor

Name tables, guards and code locations. Answer each applicable
[guarded write check](references/guarded-writes.md).

- **Machine.** Pure `(state, event) → next state and effects | rejected`.
  No I/O, clock or randomness. The actor timestamps events. Persist due times
  for the existing scheduler. Use only an existing statechart library after
  reading [statechart libraries](references/statechart-libraries.md).
- **Actor.** Read state and all guard inputs per event. Run the transition.
  Atomically commit state, receipt (stored event outcome) and effects only
  while inputs hold. Preserve locks, versions, constraints, receipts, outbox
  and successful replay responses. Rejection changes no state and emits
  nothing. Store it for keys promising stable answers. Emit logs and metrics
  after commit.
- **External calls.** Read [external effects](references/external-effects.md).
  Name each sender and intent. Commit `pending` before calls driving transitions
  or an outbox for deferred delivery. Reconcile unknowns. Never resend blindly.

Get the user's decision (2–4 options and a recommendation) before schema
changes, new public API errors, calls with uncertain outcomes lacking
receiver-side idempotency, automatic resends, runtime writers unable to
use the actor or non-atomic storage.

## 5. Specify scenarios before implementation

Build a table of `precondition | events | expected state | effects and response | test`.
Give each row a test. Require existing `path:line` proof for every
inapplicable case. The proposed design cannot justify exclusions.

Cover duplicates, retry after unknown outcome, redelivery after commit,
two writers in both orders in separate sessions, stale results, cancellation,
teardown, crashes after external calls or before relay, rollback, concurrent
creation and unfamiliar stored states.

## 6. Implement and build

- Route all local runtime writers through the actor. Delete old paths.
  Exclude state from generic saves and test a stale save.
- Preserve applied migrations. List seed and fixture initial inserts as
  bypasses. Other bypasses need identical guards, receipts and effects.
- Until old binaries drain, keep new columns nullable and outside guards.
  Guard on existing fields such as status. Old writers can still overwrite
  commits. If unacceptable, ask whether to guard them first or drain them
  before cutover.
- Before rejecting stored states, enumerate current code outputs and actual
  values via a user-approved bounded query. Keep paths until rows resolve.
  Backfills require the user's decision.

Complete the writer inventory and build the project.

## 7. Verify and report

Require green reproduction or baseline, every scenario including effects
and responses, repeated races and the existing suite. Prove the database
decided the loser through a lock wait followed by reading the winner's
state, zero affected rows, failed condition or unique violation. A wait
alone or correct final row is insufficient.

Search again for writes outside the actor and listed bypasses. Claim a fix
only after old binaries drain and outside writers are proven guarded,
converted or absent. Follow project commit and review procedures.

In the user's language report the test outcome, guard and losing session,
writer inventory with bypass reasons, excluded scenarios with citations,
remaining actors, decisions and rollout risks.
