---
name: recover-semantic-model
description: Recover or audit a program's minimal semantic model. Use to check idempotency, ordering and effect preconditions or split refactors into provably equivalent and "trust me" changes.
---

# Recover the semantic model

Build the smallest model predicting observable behaviour. Stay read-only
unless asked. No edits, tests or tickets by default.

Use the requested scope. Ask which program if ambiguous. Define the
**screen** as everything people or their systems observe, including UI,
responses, messages, shared records, money movement, returns, throws and
callbacks. On large scopes model one lifecycle or component at a time,
main flows first. Record revision, inclusions and omissions.

Default to three tables followed by four passes. Include the refactor split
when asked about refactors or given a diff. For partial requests build only
the requested part and prerequisite rows.

## 1. Build the model

Read the [report layout and worked tables](references/report.md) first.
Use their columns and depth. Check indirect writers and enforcers too,
including middleware, ORM hooks, triggers, constraints and queue configuration.

**State (S).** Record one row per stored copy of a fact. Include persistent,
memory, client and external state (queues, caches, workflow engines) and
behaviour-selecting configuration. For each give location, writers
(`path:line` or T row, `unknown` outside), readers towards the screen
(or `unobserved`) and source or copied S row. Counters, caches and messages
can duplicate facts.

**Transitions (T).** For every event writing state or firing effects
(actions, requests, deliveries, timers, retries, recovery), list writes and
guards. Cite code for each classification.

- **Idempotent** means repeating leaves identical state and adds no effect.
- **Commutes** means identical state and effects in either order including
  interleavings. Require atomicity for read-modify-write.
- **Order-dependent** pairs need both sides' check-to-write protection
  (lock, predicate, sufficient isolation or none) and what selects order
  (sequence, `await` or nothing). A lock excludes without choosing order.

Compare pairs that can arrive either way and share rows, readers or
preconditions, including writes affecting the other's guard. Send order
cannot guarantee arrival order. Mark unknown repeats or pairs `unknown`
as coverage gaps.

**Dependencies (E).** For each observable or outgoing effect name its
trigger and give one row per precondition (E1a, E1b). Classify each enforcer.

- **here** with `path:line` for a check, type, transaction or constraint.
  Trace any copy the check trusts.
- **elsewhere** with caller, database, broker or service and documented
  guarantee or `unverified`.
- **none found** with search scope.

Finish every S, T and E cell, including repeat and eligible pair
classifications, before looking for defects.

## 2. Run four passes

1. **Nondeterminism.** Cite intended delivery multiplicity, ordering and
   bounds per queue, retry loop, webhook or scheduler. Mark missing intent
   `unstated`, flag for owner decision and continue. Test the model against
   non-idempotent repeats, unordered non-atomic transitions, unchosen orders
   with a wrong outcome and `await` gaps between checks and effects.
2. **Invariants.** Report each `none found` with its search. For outside
   contracts describe the visible consequence if the guarantee changes.
3. **Drift.** List both sets of writers for each copy. Check separate commits,
   partial repeats and mismatched lifetimes. Identify the source, displayed
   copy and value guarding each effect.
4. **Wasted work.** Give the cost of unread values, discarded results,
   swallowed errors and work repeated despite a retained result. Treat
   possible external readers as a contract question.

## 3. Challenge each candidate

Anchor it to violated S, T and E rows. Minimise the **breaking input**.

- `start:` with named state, numbered testable steps (call, delivery, crash,
  clock advance, stored row), `seen:` and `expected:` at the screen.
- Removing any step must stop the failure. Use one entity and two parties
  unless more are essential.
- Cite each step at `path:line`. Comments or unread code leave it
  `unverified`. Count verified citations (e.g. `4/4 steps cited`).

Never invent inputs. State assumptions and, for latent risks, the breaking
change. For unobserved work give reader search and cost instead.

Reread cited code literally. A `try` around `return send()` misses async
rejection. Check all writers, guards and alternative routes. If local
protections rule out every route, drop with `path:line`. External protections
become contracts. Merge symptoms breaking at the same row and step.
Link interacting fixes.

## 4. Split refactors when requested

Use the supplied diff or state the fallback (current branch versus default,
including uncommitted changes). Mark empty diffs uncovered. Separate declared
behaviour changes.

- **Provably equivalent** requires a one-line argument preserving every row,
  effect result and order for all inputs. Consider renames, moves, extractions
  preserving calls and proven commutations. Tests support but cannot replace
  the argument.
- **Trust me** covers the rest. Scrutinise awaits, transaction boundaries,
  error handling, defaults, predicates, serialisation, retries and ACKs.
  Give the minimal input with old and new results, or `no breaking input found`
  with the assumption. Index only demonstrated breaks as findings and
  detail them once, here.

## Report and handoffs

Use the linked layout in the user's language. Replay inputs against current
code before implementing fixes.

- `find-implicit-state-machines` deepens lifecycle reachability, ownership,
  persistence and recovery for queues, workers, leases and workflows.
  Retain delivery, idempotency and effect checks here. Rank impact
  independently of trace confidence.
- `convert-state-machines-to-actors` puts multiple persisted-state writers
  behind one owner. It edits code. Run only on request.

For missing skills, leave their work uncovered, say so and give
`npx skills add kr4chinin/skills --skill <name>` with the actual name.
