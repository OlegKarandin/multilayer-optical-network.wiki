# Two routing graphs: flat vs. layered

The routing/RSA code deliberately maintains **two** graph substrates:

- **Flat graph** (`solvers.py`) — bare optical topology, nodes are ROADMs,
  edges are OMS. Used by `compute_paths`, `compute_disjoint_paths`,
  `solve_rsa`.
- **Layered graph** (`multilayer_graph.py`) — a per-wavelength auxiliary
  graph over *both* the IP and optical layers. Used by `solve_allocation`,
  `route_service`, and restoration.

This isn't duplication — it's the same optical/IP boundary this codebase
enforces everywhere else (`OpticalNetworkModel` vs. `NetworkModel`), showing
up again at the routing layer.

## Why the layered graph needs the IP layer and the flat graph must not

`build_layered_graph` has a hard, real dependency on IP-layer data. Look at
how it prices an `LPE` edge — "how much of this existing lightpath's
capacity is actually free to reuse":

```python
# multilayer_graph.py
from .ip_routing import offered_load_per_link
...
load = offered_load_per_link(model)     # needs model.list_services() -- an IP-layer read
...
residual = _residual_gbps(model, lp, load)
if residual <= 0.0:
    continue   # no LPE edge at all -- nothing to reuse
```

An `LPE` edge's residual capacity is *lightpath capacity minus what other
services already committed against it*. That number doesn't exist without
`Service` objects — there's no way to ask "how much spare room is on this
existing circuit" on a network that has no concept of IP demands at all.

`solve_rsa`, on the other hand, is explicitly meant to work where that
question doesn't apply. Its demand schema is `{id, src, dst, protected?,
required_gbps?, constraints?}` — bare optical node pairs, no `Service`, no
grooming, no "reuse spare capacity" option. That's the same mode the README
documents for the standalone package: loading a topology with no state file
gives you "just the physical layer... with no lightpaths, IP links, or
services." A demand-planning or greenfield-build workflow on a network with
no IP layer yet is a real, supported use case, and `solve_rsa`/
`compute_paths`/`compute_disjoint_paths` are what has to keep working there.

Collapsing `solve_rsa` onto the layered graph would either quietly
reintroduce an IP-layer dependency into a code path that's supposed to work
without one, or force every "no services yet" caller to fake an empty
`Service` list just to satisfy `build_layered_graph`'s import.

## What the layered graph buys you: hybrid placements in one search

The layered graph's actual value is letting reuse (`LPE`) and lighting fresh
capacity (`TxE`/`WLE`) compete *inside one k-shortest search*, at tunable
relative weight, so a single call can discover a genuinely **hybrid**
placement — reuse an existing lightpath for part of a route, light a new one
for the rest — in one shot. Reproducing that on the flat graph would mean
running two separate searches (groomable segments, fresh segments) and then
solving the harder problem of stitching them together — which is to say,
re-deriving the layered graph by hand, minus its policy levers.

### The graph's vertices and edges

```
ACCESS(node)          -- IP-layer access port for an optical node
WLIN(node, lam)        -- wavelength-layer arrival port
WLOUT(node, lam)        -- wavelength-layer departure port
```

| Edge | From → To | Meaning |
|---|---|---|
| `LPE` | `access(u) → access(v)` | ride an existing lightpath u→v |
| `WLE` | `(WLOUT,u,lam) → (WLIN,v,lam)` | traverse one free slot on OMS u→v |
| `TxE` | `access(u) → (WLOUT,u,lam)` | originate a new lightpath on slot `lam` |
| `RxE` | `(WLIN,v,lam) → access(v)` | terminate a new lightpath |
| `EXPRESS` | `(WLIN,n,lam) → (WLOUT,n,lam)` | optical pass-through at `n` on one wavelength |

The `WLIN`/`WLOUT` split (rather than one shared `(WL, node, lam)` vertex)
is what lets a **segmented** placement terminate at `WLIN` and re-originate
at `WLOUT` on the *same* wavelength — a simple path can't revisit a single
shared vertex, so without the split a segmented run would be spuriously
forced onto two different wavelengths.

A path that stays entirely on `LPE` edges is pure grooming. A path that dips
via `TxE → WLE(s) → RxE` (bypassing pass-through nodes on `EXPRESS`)
realizes a brand-new lightpath on one wavelength. There's no wavelength
conversion edge — continuity is structural, since `EXPRESS` never crosses
`lam`.

### How the edge weights are chosen

```python
_W_LPE     = 1.0   # reuse an existing lightpath (one virtual hop)
_W_WLE     = 0.1   # traverse one OMS on a new lightpath's wavelength
_W_NEW_LP  = 5.0   # originate a new lightpath (TxE): a few groom-hops' worth
_W_RXE     = 0.0
_W_EXPRESS = 0.0   # optical pass-through -- free, it's not a real decision point
```

These are **relative costs for ranking candidate routes inside the
k-shortest search** (`nx.shortest_simple_paths(..., weight="weight")`) — not
a physical unit, not dB, not $. They shape *discovery order* only; final
candidate ranking for placement decisions uses a separate `cost_vector`
(spectrum used, transponders lit, latency, etc.), so a cheap-by-`weight`
route isn't automatically the one that gets placed — it's just the one the
search reaches first.

**Reuse is priced five times cheaper than lighting new capacity**
(`_W_LPE=1.0` vs. `_W_NEW_LP=5.0`) so grooming onto spare capacity on an
existing lightpath wins over provisioning a new transponder pair whenever
both are feasible — matching the obvious operational preference (an idle
circuit is "free," a new one costs a transponder and spectrum). `_W_NEW_LP`
is deliberately *not* an enormous penalty (not 1000×): a moderate 5× keeps
new-lightpath and hybrid candidates inside the k-shortest frontier instead
of ranking behind every possible pure-grooming path first, so mixed
placements (reuse part of the route, light fresh capacity for the rest) can
actually surface within the search budget rather than being crowded out.
`_W_WLE`'s 0.1 makes hopping across OMS spans on a new lightpath cheap
*relative to* the one-time cost of originating it (`_W_NEW_LP`) — the real
cost of "going new" is paying `_W_NEW_LP` once at `TxE`; each additional OMS
hop after that is nearly free, which matches physical reality (once you've
committed to lighting a wavelength, propagating it further doesn't cost
anything *extra* at the routing-decision level — that's what QoT feasibility
checks separately). `RxE` and `EXPRESS` are zero-weight because neither is a
real decision point: terminating a lightpath you already decided to light,
and passing straight through a node on the same wavelength, don't compete
with any alternative.

### Policy levers restrict which edges are even in play

`_policy_graph(g, policy)` prunes the graph *before* the search runs:

- `groom_only` — drop every `TxE` edge: only existing lightpaths can be
  reused, no new capacity is ever lit.
- `new_only` — drop every `LPE` edge: force fresh lightpaths only, ignore
  any reusable capacity.
- `groom_or_new` — the full graph; grooming wins on weight wherever both are
  feasible, but a new lightpath is still reachable where reuse isn't.

`route_service`, `solve_allocation`, and restoration each pick a policy per
call depending on intent (e.g. a restoration path that must not touch
degraded survivors' spare capacity might force `new_only`; a pure
consolidation pass might force `groom_only`). The weights only matter for
whichever edges the chosen policy leaves in the graph.

## The one real overlap

Both files independently solve the same NetworkX quirk: `MultiDiGraph`s are
needed because parallel OMS between the same ordered node pair must stay
distinct per wavelength/route, but `nx.shortest_simple_paths` isn't
implemented for multigraphs — both `solvers.py` and `multilayer_graph.py`
collapse to a simple graph for enumeration and re-expand per-hop parallel
choices afterward (`itertools.product`), and cross-reference each other in
comments as the same fix applied twice. That's a legitimate "could this be
one shared helper" question, worth a look if you want it — but a much
narrower one than "do we need both graphs," and the answer to *that* is a
clean yes, for the same optical/IP boundary reason this codebase takes
seriously everywhere else.
