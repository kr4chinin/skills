# Report layout

## Rank by impact

Rank as if all `unverified` steps happen. Show doubt through citation
counts. Unstated intent affects only the fix kind.

1. **Wrong or lost** data, work or effects, including duplicates and omissions.
2. **Stuck** indefinitely or until manual intervention.
3. **Late or costly** despite a correct result.
4. **Latent** with no current failure.

## Section order

1. Summarise in one sentence. Define screen, scope, revision and delivery.
2. Give the three model tables per lifecycle using the columns below.
3. Index findings by rank. Group details by lifecycle or component for
   review and delivery. Order groups by highest impact, dependencies first
   within groups. Give ranks 3–4 one line unless asked. For ranks 1–2 include
   observable title, rows, input, attempts to disprove, fix kind, smallest
   fix, affected paths, dependencies and findings resolved. Check readers,
   writers, test doubles for changed ports or constructors, generated APIs,
   external consumers and mixed-version rollout.
4. Offer options for each behaviour change and unstated intent.
5. Name providers and guarantees for all outside enforcers and contracts.
6. Include the refactor split when applicable.
7. Count ruled-out cases with protections. List unknown cells, omitted flows and missing skills.

Choose `bug fix` to restore coded or documented behaviour, `behaviour change`
for unstated intent or changed expectations (including retry termination),
and `external contract` when local code cannot solve it. If intent is
also unstated, record the owner decision and the required outside guarantee.

## Worked example

Duplicate chunks can end imports early and a refactor lets cancellation overwrite completion.

Fictional import page (status, progress, rows) and completion email.
Scope `src/imports/` at `3f2a91c` on `main..HEAD`. Unordered at-least-once
delivery with manual ACK and unlimited retries (`queue.ts:12-15`).

### Model

| ID | Value | Lives in | Writers | Readers towards screen | Source or copy |
| --- | --- | --- | --- | --- | --- |
| S1 | status | imports.status | T1, T3, T4 | page | source |
| S2 | progress | imports.rows_done | T2 | progress bar, T3 | copy of S3 count |
| S3 | rows | import_rows, unique (import, line) | T2 | table | source |
| S4 | warnings | import_rows.warnings | T2 | unobserved | source |

| ID | Event | Writes | Guard | Applied twice | Against other transitions |
| --- | --- | --- | --- | --- | --- |
| T1 | upload | S1 processing | unique ID, api.ts:22 | idempotent | none |
| T2 | chunk | insert S3 with S4, S2 += n | lock import, require processing, consumer.ts:50 | unique lines make S3/S4 idempotent (52), S2 repeats (58) | distinct chunks commute under lock with SQL addition (58). Order matters with T4, cancelled imports skip chunks |
| T3 | target count | S1 done | conditional on processing, consumer.ts:66 | idempotent | atomic. T4 first blocks T3, overlapping T4 can overwrite it |
| T4 | cancel | S1 cancelled | check processing or 409, api.ts:38 | same state, second response 409 | unguarded write (api.ts:41), no order with T2/T3 |

| ID | Effect | Fired by | Must be true before | Enforcer |
| --- | --- | --- | --- | --- |
| E1a | completion email | T3 | queued once | here, outbox only on changed row, consumer.ts:70 |
| E1b | completion email | T3 | S3 complete | none found in T3 or outbox. consumer.ts:66 checks only S2 |
| E2 | chunk messages | T1 | file readable | elsewhere, object storage read-after-write, unverified |

### Findings

| # | Title | Group | Rows | Rank | Steps cited | Fix kind |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | Completion with missing lines | chunks | S2, S3, T2, T3, E1b | 1 | 4/4 | bug fix |
| F2 | Completed import becomes cancelled | cancel | S1, T3, T4 | 1 | 3/3 | bug fix |
| F3 | Warnings never shown | chunks | S4, T2 | 3 | no reader in src/ | behaviour change |

**Chunks · F1. Completion with missing lines**

```text
start: processing 200 lines in two chunks, rows_done = 0
1. Commit chunk 1, 100 lines and rows_done = 100  consumer.ts:52-58
2. Crash before ACK                             consumer.ts:58-63
3. Redeliver, insert zero, rows_done = 200       queue.ts:12, consumer.ts:52-58
4. Mark done and queue email                    consumer.ts:66-70
seen: completion with 100 rows
expected: completion only after chunk 2
```

T3 and E1b trust S2, a copy of S3 with no deduplication or recount.
**Bug fix.** Make T2, its only writer, count inserted rows. Update consumer tests.
Old instances add n until drained. No dependencies. Ship before F3 in this handler.

- **Chunks · F3.** One validation pass per line, no local reader.
- **Cancel · F2 (rank 1).** Full analysis in the refactor split.

**Owner decision (F3).** Show warnings or stop computing them?\
**Contract (E2).** Object storage must provide read-after-write or processing may stall.

### Refactor split

**Provably equivalent.** Moving `parseLine` preserves calls, arguments, order and rows.

**Trust me · F2.** Cancel now reuses `setStatus`. T4 can undo T3's change to S1.

```text
start: processing, last chunk in flight
1. Cancel reads processing                    api.ts:38
2. Last chunk marks done and queues email     consumer.ts:50-70
3. Cancel writes by ID                        api.ts:41
seen (new): completion email and cancelled page
expected (old): 409, status stays done
```

No lock spans T4. `setStatus` checks only ID (`status.ts:9`). Restore
`WHERE status = 'processing'` and return 409 on zero rows. Check other
callers. Old instances already guard this write.

### Ruled out and not covered

Ruled out two. Repeated T3 queues nothing without a changed row
(`consumer.ts:70`). T2 locks and skips cancelled imports (`consumer.ts:50`).

Gaps include relay behaviour, external S4 readers and status reachability.
For the missing lifecycle audit use
`npx skills add kr4chinin/skills --skill find-implicit-state-machines`.
