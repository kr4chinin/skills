---
name: find-implicit-state-machines
description: Audit implicit state machines spread across flags, handlers, timers or persisted state. Use for impossible states, stuck loading, missing resets and async races. Include healthy machines only on explicit inventory requests.
---

# Find implicit state machines

Stay read-only unless asked to edit or file tickets. Use the requested scope.
Ask which app if ambiguous. Even “find all” means audit broken or fragile
machines. An explicit inventory adds a catalog of every candidate.

## 1. Discover candidates

Trace or list as unreviewed each unit with two or more signals. For one
signal, first check failure and reset paths (e.g. does rejection clear
`loading`?). Trace reachable failures and list unchecked paths. Look across
components even when one already uses an enum, reducer or statechart.

- Several flags for one process, separately toggled exclusive views,
  widely assigned status without transition rules, mutable refs or fields.
- One-way flags, partial resets on cancel or close, resets by comparing
  previous values, stale async results accepted.
- Manual polling, retry, debounce or autosave loops, duplicated flows.
- Queues, workers, leases or persisted workflows. For these read
  [distributed lifecycle checks](references/distributed-lifecycles.md)
  to trace ownership, persistence and recovery.

Complexity, signal counts, a lone loading flag or routine framework state
alone prove no defect.

### Optional delegation for large audits

Work locally unless delegation is authorized, supported and compatible with
user constraints. Assign disjoint read-only domains or lifecycles, shared
code to one reviewer, and identify handoffs. Supply applicable signals,
references and verification rules. Further delegation requires explicit
user request.

Collect compact leads with invariant, variables, full sequence cited per
step, protections checked, unknowns, smallest fix and scope limits. Collect
ruled-out cases separately with the protection that cleared each. Validate,
deduplicate and select findings yourself before drawing diagrams.

## 2. Reconstruct and challenge

For each candidate read the full path. Map variables, intended states,
reachable combinations and transitions on actions, responses, errors,
timers and teardown. State the invariant and try to break it with a
reachable sequence. Check for invalid combinations, dead ends, missing
resets, stale overwrites, duplicate actions, lost work, surviving timers,
loops without completion or error exits, and divergent copies.

Try to disprove each step. Inspect caller guards, remounts (keys, routes),
disabled or hidden controls, consumer registration, locks, transactions,
concurrency tokens and recovery. Check whether degraded operation or
manual recovery is intentional. Verify framework assumptions against the
installed version and source or official docs per repository policy.

Resolve remaining uncertainty with the smallest authorized check, preferably
isolated and local. This audit grants no shared or production access.

Track confidence, evidence and impact independently.

- **Confidence in the trace.** **Confirmed** requires every failing step
  traced in code. Static proof suffices. **Likely** requires naming the
  unverified step (runtime assumption, unavailable check or unread code).
  **Smell** works today. Name the convention, ordering or outside guarantee
  keeping it safe.
- **Evidence.** List all used methods (`static trace`, `isolated execution`,
  `integration execution`, `production evidence`). Separate tests read from
  tests run. For actual runs give command, runtime/version, artifacts and
  what each exercised. A method call, extraction or fake cannot establish
  broker, database, SDK, transport or deployment behaviour. Claim reproduction
  only if observed.
- **Impact.** Describe what users or callers see, reachability in normal use
  and any doubt. Use only the project's severity scale if available.

## 3. Choose the smallest fix

- Parallel flags → tagged union or enum. Scattered transitions → one
  transition function. Reserve statecharts for hierarchy, parallel regions
  or timers. Persist deadlines for durable workflows. Share copied flows.
- Local races → request ID, generation or cancellation. Give loops one
  owner, bounded attempts, terminal error and teardown. Recreate units
  when identity changes.
- Distributed failures → close the failed checklist item. Guard writes by
  current status, version or owner and check affected rows. Transact coupled
  changes. Persist retries or wakeups and reconcile interruptions in bounded,
  starvation-free batches with idempotent effects.

Prefer a conditional write or transaction. If one guard cannot cover the
writers or one owner is requested, recommend `convert-state-machines-to-actors`.
It edits code. Run only on request. If missing, give
`npx skills add kr4chinin/skills --skill convert-state-machines-to-actors`.

## 4. Report

Write in the user's language. Identify the revision and any local edits.
Sort Confirmed, Likely, Smell, user-facing first within each. With no findings,
report that outcome and coverage. Otherwise open with one sentence and a table
`# | path:line | machine | problem | label | evidence method | impact/severity`.

Give each Confirmed or Likely finding a short explanation.

1. Title it by the observable failure. Give trigger, consequences and expected
   behaviour in plain language.
2. Name variables and any store, table and key. Cite `path:line` for each
   step. Mark unverified runtime steps. Diagram actual behaviour.
3. Describe the smallest fix and a regression test replaying the sequence.

Group copies sharing cause and fix. Detail one, list all locations and
differences, and keep distinct failure sequences visible. Give Smells one
short contract each. Expand or create tasks only on request.

Separate discovery scope, fully traced paths, unreviewed candidates and
other gaps. Search counts cannot establish coverage. Count and omit cleared
cases in audits. For inventories list `path:line | machine | outcome`,
including “no defect found” and the decisive protection for cleared paths.

### Diagrams and publication

Use native Mermaid `stateDiagram-v2` with the bad state marked by
`classDef`, or `sequenceDiagram` for timing races. Match prose names and
aim below 12 states.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading: submit
    Loading --> Done: current response
    Loading --> Failed: error
    Failed --> Loading: retry
    Loading --> Stuck: last request cancelled without clearing loading
    class Stuck bad
    classDef bad fill:#fee2e2,stroke:#b91c1c,color:#111827
```

Pair custom fills with contrasting text. Use translucent sequence regions.
Check rendered labels, highlights and notes in both themes.

Publish only on explicit request to authorized tasks or documents. Include
labels, evidence methods, impact/severity, caveats, revision-pinned source
links and editable Mermaid (substitute PNG only on request). Verify saved
content and actual destination visibility and contrast in both themes
separately. Report publication as unverified wherever checks are unavailable.
