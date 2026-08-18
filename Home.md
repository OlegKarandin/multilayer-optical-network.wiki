# multilayer-optical-network wiki

- [SnapshotStore](snapshot-store) — the copy-on-write state engine: `create()`/`branch()`/`restore()`/`get()`, what's shared vs. independent between snapshots, and the eviction/TTL contract.
- [plan → validate → commit → reconcile](plan-validate-commit-reconcile) — the mutation pipeline end to end, worked through a same-fiber capacity-upgrade example, plus how the `whatif` tools chain together.
- [Two routing graphs: flat vs. layered](routing-graphs) — why `solvers.py`'s flat graph and `multilayer_graph.py`'s layered graph both exist, and how the layered graph's edge weights and policy levers (`groom_only`/`new_only`/`groom_or_new`) work.
