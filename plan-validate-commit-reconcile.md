# plan → validate → commit → reconcile

Every mutation to the live network goes through this pipeline. Nothing
commits to ground truth without first being simulated and validated on a
clone (see [SnapshotStore](snapshot-store) for the state-engine primitives
this all builds on) — that's the "every mutation is simulatable before
commit" rule.

## The four stages

1. **`Plan`** — an ordered tuple of ops (`ProvisionLightpath`,
   `TeardownLightpath`, `RerouteService`, `SetModulationFormat`, ...).
2. **`validate_plan(plan)`** — replays the plan op-by-op on a clone, calling
   the full finding suite (QoT, spectrum clash, capacity, disjointness, IP
   overload, dropped traffic, protection viability) after *every* op, not
   just at the end. Returns a typed `ValidationReport(violations, num_states)`.
3. **`commit_plan(plan, dry_run, confirm)`** — `dry_run=True` simulates and
   returns a diff with no side effects; `dry_run=False` actuates against the
   live model behind an approval gate (`confirm=True` required); always
   requires a prior successful `validate_plan`.
4. **`reconcile(intended_snapshot_id)`** — after a live commit, re-reads
   actual state and diffs it against the intended end-state recorded at
   commit time, surfacing any drift from a partial control-plane failure as
   typed `Drift` entries.

## Worked example: a same-fiber capacity upgrade

Setup: `lp_old` (mode `100G-QPSK`) rides OMS `oms_A_B`, bound to IP link
`ipl_old`. Service `svc1` (demand 60 Gbps) has `working_path = ("ipl_old",)`.
Goal: light `lp_new` (mode `200G-16QAM`) on the **same OMS** — a same-fiber
swap-in-place, the realistic case, and the one that actually exercises
make-before-break — reroute `svc1` onto it, then retire `lp_old`.

```python
plan = Plan(ops=(
    ProvisionLightpath(lightpath=lp_new, ip_link=ipl_new),
    RerouteService(service_id="svc1", ip_path=("ipl_new",), which="working"),
    TeardownLightpath(lightpath_id="lp_old"),
))
```

### First attempt — `validate_plan` catches a real problem

`validate_plan` replays each op on a clone and calls `state_findings()` after
every one. Suppose `lp_new`'s chosen frequency sits close enough to
`lp_old`'s that co-propagating adds real NLI to it (an ordinary
make-before-break physical fact — two channels really are lit on the same
fiber for a while):

| state | op just applied | findings | why |
|---|---|---|---|
| 0 | provision `lp_new` | `MODE_INFEASIBLE(lp_old, margin=-0.4)`, `DROPPED_TRAFFIC(svc1, demand=60)` | `lp_new` shares an OMS with `lp_old` → its stale QoT is invalidated → recompute finds margin now negative → `ip_link_capacity_gbps(ipl_old)` reads 0 → `svc1` (still routed on `ipl_old`) can't be carried |
| 1 | reroute `svc1` → `ipl_new` | `MODE_INFEASIBLE(lp_old, margin=-0.4)` | unchanged (a reroute doesn't touch QoT); `DROPPED_TRAFFIC` clears — `svc1` now rides `ipl_new`, which is fine |
| 2 (final) | teardown `lp_old` | *(none)* | `lp_old` no longer exists, so nothing to find |

`ValidationReport.ok` is `not violations` — and `violations` here has **3
entries**, all with `transient=True` (each is absent at the final state, and
the finding type was genuinely evaluated there, not short-circuited).
**The important part: `transient=True` does not mean `ok=True`.** The plan
still gets rejected. This is deliberate — `svc1` really did lose 60 Gbps of
carried traffic for the duration of state 0, even though the end state is
clean. A transient outage during the switch is a real, reportable event, not
something "it resolved itself" should wave through. `transient` is
diagnostic context for the agent (this was temporary, not permanent), not an
exemption.

### Fixed plan — light `lp_new` on a non-interfering frequency

Same three ops, `lp_new` retuned so it doesn't push `lp_old` under margin.
Now: state 0 clean, state 1 clean, state 2 clean.
`ValidationReport(violations=(), num_states=3)`, `ok=True`.

### `commit_plan` — dry run, approval gate, then a partial live failure

```python
commit_plan(store, plan, store_results=..., dry_run=True)
# -> status="dry_run", diff = diff_models(current, work): lightpaths.added=("lp_new",),
#    lightpaths.removed=("lp_old",), ip_links similarly, services.modified=("svc1",)
```

```python
commit_plan(store, plan, store_results=..., dry_run=False, confirm=False)
# -> status="requires_approval" -- report.ok is True but confirm wasn't set. Nothing actuated.
```

```python
commit_plan(store, plan, store_results=..., dry_run=False, confirm=True)
```

Mechanically: builds `intended` (a clone with all 3 ops applied, QoT
recomputed) and registers it via `store.put(intended)` **before** touching
the live model — so reconcile has a target even if the control plane
partially fails. Then actuates against the real `current()` op by op.
Suppose here the external NE controller times out decommissioning the old
transponder — op 2 (`TeardownLightpath("lp_old")`) fails, ops 0–1 land fine:

```
applied=2, failed=1, failures=(OpFailure(op_index=2,
    op_repr="TeardownLightpath(lightpath_id='lp_old')",
    error="TimeoutError(...)"),)
status = "committed_with_failures"
```

Live reality now: `lp_new`/`ipl_new` provisioned, `svc1` rerouted — **but
`lp_old`/`ipl_old` are still there**, stubbornly un-torn-down.

### `reconcile` — surfacing exactly the one op that didn't land

```python
reconcile(store, intended_snapshot_id)
# diff_models(store.current(), intended):
#   lp_old exists in current() (actual) but NOT in intended (fully applied there)
#   -> Drift(registry="lightpaths", kind="removed", asset_id="lp_old")
#   -> Drift(registry="ip_links",   kind="removed", asset_id="ipl_old")
in_sync = False
```

That's the whole payoff: instead of "3 of 5 ops landed, good luck," the
operator (or a retry automation) gets exactly `lp_old`/`ipl_old` named as
the drift — the one thing still on old capacity that the intended plan says
shouldn't be.

## Chaining in a `whatif` workflow

Screen → perturb → isolate cause — the three what-if tools chained together:

```python
# 1. Screening -- what's already fragile, no cause implied, no mutation
rows = margin_threshold_sweep(model, threshold_db=2.0)
# -> [MarginSweepRow("lp7", margin_db=1.3, gsnr_db=13.3, mode_feasible=True),
#     MarginSweepRow("lp12", margin_db=0.4, ...)]
# lp7 is already sitting inside 2 dB of its threshold. Nothing has happened yet.

# 2. Ground it physically -- "what if amp_3 (rooftop, heat-exposed) picks up 3 dB of NF?"
#    Always on a branch:
branch = model.clone()   # or snapshots.branch(baseline_id) via the MCP tools
report = inject_degradation(branch, store=qot_store, asset_id="amp_3", nf_delta=3.0)
# -> DegradationReport(asset_id="amp_3", nf_delta=3.0, crossings=("lp7",), rows=(
#      DegradationRow("lp7",  margin_before=1.3, margin_after=-0.5, crossed=True),
#      DegradationRow("lp12", margin_before=0.4, margin_after=0.1,  crossed=False),
#      ...))
```

`lp7` — the one already flagged as marginal in step 1 — is exactly the one
that crosses. That's not a coincidence the tool guarantees, but it's the
expected shape of a realistic heat scenario: margin sweep told you who's
fragile *right now*; degradation injection tells you whether a specific,
physically-grounded event actually tips them over.

```python
# 3. Confirm amp_3 is really the cause, not a downstream artifact of NLI redistribution
result = whatif_sensitivity(
    model_a=baseline_frozen, model_b=branch,
    store=qot_store, oms_sequence=lp7.oms_sequence,
    direction=Direction.FORWARD, mode_id=lp7.mode_id,
    loading=loading_from_model(branch),
)
# -> SensitivityResult(delta_margin_db=-1.8, delta_gsnr_db=-1.8, rows=(
#      AssetSensitivityRow("amp_3", gsnr_contribution_delta_db=-3.05, ...),   # <- the real cause
#      AssetSensitivityRow("amp_4", gsnr_contribution_delta_db=0.02, ...),   # <- ~0, correctly NOT blamed
#      AssetSensitivityRow("roadm_B", gsnr_contribution_delta_db=0.0, ...),
#    ))
```

`whatif_sensitivity` exists specifically because a naive "diff the two
branches' cumulative GSNR-after at each element" would show *every*
downstream element shifting too (they all inherited a worse input), which
would misleadingly implicate `amp_4`/`roadm_B` as if they degraded — it
replays `model_a`'s own trace and substitutes only one element at a time, so
the row for `amp_3` is the one that moves and everything else reads ~0.
That's what actually lets you say "it's the amp, not something three hops
downstream."

Nothing here touched the live model — `branch` was a clone throughout, and
the final step read two already-frozen states. If the operator now wants to
*act* on this (pre-emptively downshift `lp7`, or plan a reroute), that
becomes a `Plan` fed back into `validate_plan`/`commit_plan` — the two tool
families compose, they aren't separate systems.
