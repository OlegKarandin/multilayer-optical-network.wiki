# SnapshotStore

`SnapshotStore` (`src/multilayer_optical_network/model/snapshots.py`) is the
copy-on-write state engine that backs every `snapshot_*` MCP tool and the
`validate_plan` → `commit_plan` → `reconcile` pipeline. It wraps a single
live `NetworkModel` (`current()`), plus a bounded registry of named,
**frozen** point-in-time copies of it.

Three operations, four methods:

| Method | What it does |
|---|---|
| `create()` | Checkpoint `current()` under a fresh id. Literally `put(current())`. |
| `put(model)` | Register an externally-built model under a fresh id (used by `commit_plan` to record its intended end-state before actuating). |
| `restore(sid)` | Move `current()` onto a stored point; that id becomes eviction-protected. |
| `branch(sid)` | Same as `restore(sid)`, returns `sid`. Exists as a separate name because "branch onto this point and work from there" reads better than "restore" at call sites that are about to mutate. |
| `get(sid)` | Return the stored, frozen object for `sid`. |
| `diff(a, b)` | Structured per-registry delta between two stored snapshots. |

**`branch()` mints no new id.** This is the one surprising thing about the
API if you haven't read the source: `branch(parent_id)` does not create a
distinct branch point — it returns `parent_id` right back to you. All the
isolation you actually want (an independent, mutable working copy in
`current()`, with the source point protected from eviction) is exactly what
`restore()` already provides, so `branch()` is `restore()` plus returning
the id you passed in. To branch onto a **new**, distinct point, call
`create()` first to mint one, then `branch()` onto that id.

## Walkthrough: `create()` → `branch()` → mutate

```
Initial state
  store._current  ──► ModelA
  store._snapshots = {}
```

**`sid = store.create()`** — clones `ModelA`, freezes the clone, stores it.

```
store._current  ──► ModelA
store._snapshots = { sid ──► ModelA_clone }   (frozen)
```

Two separate dict containers under the hood (`ModelA._amplifiers`,
`ModelA_clone._amplifiers`, ...), both still pointing at the *same* shared
value objects — nothing has diverged yet, only the containers are
independent.

**`store.branch(sid)`** — clones the stored point into a fresh, unfrozen
working copy and makes it `current()`. `_snapshots` is untouched.

```
store._current     ──► ModelB          (new, unfrozen clone of ModelA_clone)
store._current_id  = sid
store._snapshots   = { sid ──► ModelA_clone }   (unchanged)
```

**Mutate `current()`** (e.g. `store.current().apply_nf_delta("a1", +2.0)`) —
only `ModelB`'s dict entry for that amplifier changes; everything else
(including every entry in `ModelA_clone`) is untouched, because
`dataclasses.replace()` always produces a *new* object rather than mutating
in place, and the new object is stored only in `ModelB`'s own dict.

```
store.get(sid).get_amplifier("a1").nf_db   ==  5.5   # untouched
store.current().get_amplifier("a1").nf_db  ==  7.5   # the mutation
```

## Design points worth knowing before you touch this code

- **`get()` returns the stored object directly — no per-call clone.** It's
  safe to hand out because it was frozen exactly once, at write time, inside
  `_store()`; nothing in the store ever mutates `_snapshots[sid]` after
  inserting it. Repeated `get(sid)` calls return the *same* object
  (`store.get(sid) is store.get(sid)`). Mutate via `branch()`/`current()`
  (which clone into a fresh working copy) or the returned model's own
  `.clone()`.
- **The copy is eager, not lazy.** `clone()` duplicates every registry dict
  immediately; there's no copy-on-first-write deferral.
- **Isolation is replace-on-write at the value level.** Every mutator
  (`apply_nf_delta`, `set_lightpath_mode`, ...) uses `dataclasses.replace()`,
  which always returns a new frozen value object. Combined with every
  registry being a plain dict that's independently duplicated per clone,
  this means two snapshots only diverge on the specific entries that were
  actually replaced — everything else stays physically shared (same object)
  until touched, with no risk of a mutation leaking across snapshots.
- **`current_id` tracks the *one* eviction-protected id.** Whichever
  snapshot you most recently `restore()`/`branch()`ed onto is immune to
  `max_snapshots`/TTL eviction, so a long exploratory session doesn't
  silently reap the branch you're actively working from out from under you.
  Protection moves with you: branching onto a different point unprotects the
  old one.
- **`create()` costs a cap slot; `branch()` does not.** `create()` calls
  `put()`, which calls `_store()` — one more entry against `max_snapshots`.
  `branch()` never calls `_store()` at all (it mints nothing), so branching
  itself is free with respect to the cap.
- **`max_snapshots` must be `>= 1`** (or `None` for unbounded) — the
  constructor rejects `0` rather than silently letting the eviction loop pop
  the entry `create()` just inserted.
- **`reap()` is lazy and write-triggered only.** TTL expiry is checked on
  `create()`/`put()`/`restore()` (and hence `branch()`), never on a pure read
  (`get()`/`diff()`) — reads must not mutate state, per this repo's
  read/mutate separation rule.

## Where this fits

`SnapshotStore` is the mechanism `validate_plan` uses to replay a plan op-by-op
on an isolated clone without ever touching ground truth, and the mechanism
`commit_plan` uses to record its intended end-state (via `put()`) *before*
actuating against the live model — so `reconcile()` has something to diff
live reality against even if a partial commit failure leaves the two out of
sync. See the [plan / validate / commit / reconcile](plan-validate-commit-reconcile)
page for that flow end to end.
