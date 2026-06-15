# 19 — Operational Lifecycle

The recurring operational disciplines that keep an agentic system honest over time: planning work as
an explicit dependency graph, rolling changes out through a reversible lifecycle, checking health in
modes matched to cadence, and keeping derived documentation fresh automatically. These are the
"keep the lights on correctly" patterns that sit underneath the per-task work of the other domains.

---

## P19.1 — Represent a plan as an explicit, computable task graph

**Principle.** For any plan with parallelism, model the tasks and their dependencies as an explicit
graph — a human-readable diagram plus a machine-readable task list — so the parallelizable waves and
the critical path are *computed*, not guessed. Medium-and-larger plans require the graph.

**Why.** A flat task list hides parallelism: teams execute sequentially when work could run at once,
and undocumented dependencies create false ordering. An explicit graph makes the structure visible —
which tasks have no prerequisites (wave one), which can then run together, and which chain forms the
longest path — turning scheduling from intuition into a computation.

**DuloCore mechanism.** A visual-planning protocol pairing a diagram (for comprehension) with a
structured task graph (for machine parsing), a wave-computation step, and a review gate that requires
the graph for multi-task plans.

**Portability note.** In the plan document, include two views: a simple node-and-edge diagram (each
task a node, each dependency a labeled edge) and a structured task list where each task names its
dependencies. From the dependency list, compute waves — tasks with no unmet dependencies go in the
current wave, the rest follow as their dependencies clear. No SDK needed; it's structured text plus a
wave computation an agent or a person can do by reading the graph.

---

## P19.2 — Justify every dependency edge to expose false sequencing

**Principle.** Every dependency edge in the plan carries an explicit justification of *why* the
downstream task truly needs the upstream one. An edge that can't be justified is removed, freeing the
tasks to run in parallel.

**Why.** Dependencies get added by habit ("this usually follows that") without a real data or ordering
need, and each false edge needlessly serializes work that could have been parallel. Forcing a written
justification surfaces the fake edges so they can be deleted — which is often the single biggest
speedup available in a plan.

**DuloCore mechanism.** A dependency-edge model with a mandatory justification field, validated at
creation and challenged at the review gate.

**Portability note.** Require each dependency in the task list to state a reason and a concrete
justification (what upstream output the downstream task consumes). At review, challenge any vague or
"just in case" justification — if the downstream task doesn't actually need the upstream output, drop
the edge and let them run together.

---

## P19.3 — Compute the critical path and prioritize against it

**Principle.** Identify the longest dependency chain — the critical path — and prioritize work and
effort against it, since that chain, not the task count, sets the delivery time.

**Why.** Without knowing the critical path, every delay looks equally important, and effort gets spent
polishing tasks with slack while the real bottleneck blocks delivery. Naming the critical path lets
you put the most care (and, where tiers exist, the strongest resources) on the work that actually
gates completion.

**DuloCore mechanism.** A protocol requirement to identify the critical path for larger plans, a
diagram convention that marks it, and a priority field that maps critical work to stronger handling.

**Portability note.** Compute the longest path through the dependency graph (longest in time, not in
number of tasks) and mark those tasks critical. Give critical-path tasks the most scrutiny and your
most careful execution; let off-path tasks run fast and parallel. When the path shifts as work
completes, recompute it.

---

## P19.4 — Roll changes out through a reversible shadow → warn → block lifecycle

**Principle.** Every structural change or new gate ships through stages — first observe-only (off,
collecting signal), then warn (active but non-blocking), then block (fully enforced) — with a soak
period at each stage and the ability to step back a stage at any time.

**Why.** Flipping a breaking change straight to fully-on for everything is catastrophic when it's
wrong, and partial incompatibilities corrupt silently with no warning. A graduated, reversible
lifecycle lets you gather evidence in shadow, surface problems non-fatally in warn, and only enforce
once it's proven — and roll back instantly if it isn't.

**DuloCore mechanism.** Feature flags as the configuration mechanism with a documented shadow → warn →
block progression, validated at startup, with the flag store as the single source of truth.

**Portability note.** Keep feature flags in a config file with three states (off / warn / block), each
flag noting its current state and a minimum soak time before advancing. Promote a flag only after it
has soaked in warn with no critical issues; revert it on trouble. The flip is a one-line config edit
in both directions — reversibility is the point. This is the operational form of Domain 07's
warn-then-block enforcement.

---

## P19.5 — Check health in modes matched to cadence and consequence

**Principle.** Validate health in several modes, each tied to a cadence and an enforcement level: a
fast startup check that hard-blocks on critical failures, a periodic heartbeat that alerts and
self-heals, a deep scheduled run that reports, and an on-demand deep dive. Match the check's depth and
teeth to when it runs.

**Why.** Running a full deep evaluation on every startup makes startup intolerably slow, so it gets
skipped; running only shallow checks misses problems that compound silently overnight. Separating
modes lets each gate be the right size — fast and blocking where speed matters, thorough and
non-blocking where it can run undisturbed.

**DuloCore mechanism.** A unified multi-mode health-check system (startup / heartbeat / nightly /
on-demand) behind one entry point, with a severity model where critical failures block and lesser ones
warn, and timeouts so a check never hangs.

**Portability note.** Define a few modes. A startup check runs in seconds on the critical path and hard-
blocks the session on a critical failure. A periodic check runs briefly on a timer, alerting (and
optionally auto-remediating) on failure. A deep check runs on a schedule when nothing depends on
velocity and produces a report without blocking. Give each a timeout and fail safe (treat a hung check
as unhealthy). Block only on startup-critical failures; elsewhere alert.

---

## P19.6 — Use a heartbeat as a dead-man's switch for staleness

**Principle.** Have a background task write a fresh timestamped state snapshot on a fixed cadence;
anything that needs to know the system is healthy reads that timestamp and treats it as stale if it
hasn't advanced within the expected window.

**Why.** A service can report "healthy" while actually being wedged and processing nothing. Polling for
every possible failure mode is expensive and incomplete. A single heartbeat that must keep advancing
inverts the problem: if the one timestamp goes stale, everything downstream knows something is broken,
with no per-failure polling required.

**DuloCore mechanism.** A heartbeat writer that records a state snapshot with a timestamp on a fixed
cadence; consumers compare its age to a threshold and treat an old heartbeat as a staleness signal.

**Portability note.** Run one scheduled task that writes a small snapshot (timestamp plus key status)
every N minutes. Any tool needing a health signal reads it and checks the age: fresh means healthy,
stale beyond the window means treat the system as unhealthy (hard-block if critical, warn otherwise).
One heartbeat replaces many polls and propagates staleness automatically.

---

## P19.7 — Regenerate derived documentation on a schedule and commit if changed

**Principle.** Documentation that is *derived* from system state (status snapshots, inventories,
compliance reports) is regenerated automatically on a schedule and committed only when it changed —
so derived docs never drift from reality.

**Why.** Hand-maintained derived docs go stale the moment the system changes, and people then debug
against a description of a system that no longer exists. Automating regeneration makes the derived docs
true by construction; committing only on change keeps the history meaningful. This complements Domain
06's drift-detection: detection finds drift, automated regeneration prevents it for the derived parts.

**DuloCore mechanism.** A scheduled heartbeat that regenerates machine-generated documentation blocks
between sentinel markers and auto-commits when the content changed, under a resource limit.

**Portability note.** Mark the derived sections of a doc with sentinel boundaries. Run a scheduled task
that reads current system state, rewrites the content between the sentinels, and commits only if the
diff is non-empty. Keep the task resource-limited so it never starves real work. The hand-written parts
stay human-owned; only the generated blocks are machine-refreshed.
