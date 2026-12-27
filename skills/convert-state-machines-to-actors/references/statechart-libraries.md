# Statechart libraries

Check installed APIs. Use a plain pure function if the library cannot
return effects as data or the required exports are missing.

## XState v5.19+

Use exported [pure transitions](https://stately.ai/docs/xstate/v5/transitions#transitioning-state).
Never call `machine.transition`, `createActor` or `actor.start` here.

```ts
// Creation
const [first, firstActions] = initialTransition(machine, input);

// Subsequent events
const snapshot = machine.resolveState({ value, context });
if (snapshot.status !== 'active' || !snapshot.can(event)) return rejected();
const [next, actions] = transition(machine, snapshot, event);
```

- Creation runs the context factory. Include entry effects from
  `firstActions` on insert. If creation also transitions, check
  `first.status === 'active' && first.can(event)` before calling
  `transition(machine, first, event)`. Insert the result with both action lists.
- `can` runs guards. Keep them pure. For distinct rejection reasons inspect
  transitions to separate absent handlers from failed guards. Value equality
  misses targetless context changes.
- Actions return as data. `assign` already applied. Map named effects by
  `type` and serialisable `params`. For inline, anonymous, unserialisable or
  `xstate.*` effects (raise, log, emit, send, cancel, spawn, stop), rewrite
  the whole transition as a pure function. Never replay immediate `xstate.raise`.
- Persist `next.value` and all of `next.context`. Missing fields stay
  undefined. Decode stored types and test context and parameter round trips
  (JSON stringifies `Date`).
- This recipe loses history and children and runs no timers. It can stall
  silently. Never use it with history states, invoked or spawned actors,
  `after`, delayed `raise`, `sendTo` or `emit`. Model delays with stored due
  times and scheduler events, external work with awaiting states, or ask.
