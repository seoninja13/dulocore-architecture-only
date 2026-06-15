# 03 — Workflow & Phase Gates

How a unit of work moves from "understood" to "shipped" through ordered stages, with
gates between them that prevent skipping ahead.

---

## P3.1 — Work proceeds through ordered, gated stages

**Principle.** Complex work flows through distinct stages — understand
(architect) → document → plan → implement → verify — and each stage produces a
reviewable artifact that gates entry to the next. A stage does not begin until the
prior stage's artifact meets its gate. Stages are not skipped, combined, or run in
parallel.

**Why.** Skipping or overlapping stages bakes architectural misalignment in
invisibly; by the time code exists, the wrong decisions are expensive to reverse.
Gates force those decisions into the open while they are still cheap to repair.

**DuloCore mechanism.** A 5-stage workflow (Architect → Document → Plan → Code →
Verify & Deploy) with a `Status: APPROVED` gate before coding and a verification gate
before merge.

**Portability note.** Track the current stage in a small state artifact
(`{stage: "plan", approved: false}`). Before advancing, require a checkpoint: save
artifacts, log completion, and (where required) get explicit approval. Require each
stage's prompt to reference the prior stage's artifact, so an agent can't jump from
"architect" to "code." A capable model maintains a state machine reliably when the
current stage is always restated in context.

---

## P3.2 — Document before you code

**Principle.** Written documentation — *what* is being built, *how* it's structured,
and *why* — exists in committed, reviewable form **before** implementation begins.
The documentation is the source of truth; the code is an implementation of it.

**Why.** Models (and humans) generate code faster than they reason about trade-offs.
Writing the doc first forces the reasoning before the typing. Written after the fact,
docs drift into stale commentary; written first, they are authoritative.

**DuloCore mechanism.** A Document stage gate requires architecture + protocol docs
committed before the Code stage; a "read the system folder, don't grep for status"
rule keeps the docs authoritative.

**Portability note.** Establish two templates — Architecture (what/why) and Protocol
(how) — and require them in version control before code-production work is assigned
for anything above trivial magnitude. Make the doc files the primary artifact the
code references.

---

## P3.3 — Scale rigor to magnitude

**Principle.** Not all work deserves identical process. Classify each change by
magnitude — Trivial / Small / Medium / Large / Critical — and let the magnitude
decide which stages are required, how many reviewers sign off, and whether formal
planning is mandatory. A typo skips most gates; a cross-domain refactor requires them
all.

**Why.** A full architecture doc for a typo wastes time; skipping planning for a
cross-domain refactor causes production breakage. Calibrating overhead to actual risk
keeps the process from being either reckless or sclerotic.

**DuloCore mechanism.** A magnitude→required-stages table (Trivial = code only;
Small = understand→code→verify; Medium = +plan; Large = all five; Critical = all five
+ senior review).

**Portability note.** Write the magnitude rubric into your project docs as a decision
matrix keyed on file count, lines changed, cross-domain reach, schema/API surface
changes. Attach required stages and reviewer count to each level. Have the agent
classify magnitude *first*, before planning.

---

## P3.4 — When in doubt, treat it as Large

**Principle.** When magnitude is genuinely ambiguous, default upward — to Large. Err
toward more documentation and review, not less.

**Why.** The cost asymmetry is real: under-classifying (skipping necessary rigor) is
far more expensive than over-classifying (a little extra review on work that turned
out small). You can re-classify *down* once the work proves smaller; you cannot
retroactively un-skip a stage you already bypassed.

**DuloCore mechanism.** An explicit "when in doubt, treat it as Large" tie-breaker in
the workflow rules.

**Portability note.** Put the tie-breaker in your rubric verbatim. Make "default to
Large on ambiguity" the standing policy so agents don't rationalize toward less
process under time pressure.

---

## P3.5 — Plan in detail, and approve the plan, before implementation

**Principle.** For Medium-and-above work, a formal implementation plan exists and is
**approved** before any production code is written. The plan enumerates every module
touched, the exact interface change per module, the task breakdown, dependencies, and
the critical path. Coding does not begin until the plan's status is `APPROVED`.

**Why.** Implementation plans force explicit reasoning about scope, dependencies, and
risk *up front*, when changing direction is cheap. They are machine-readable (for
parallelization and conflict detection) and human-reviewable (for correctness).
Without one, agents discover scope mid-implementation and either ship incomplete work
or scope-creep silently. `APPROVED` is the gate that certifies the plan is right before
the expensive phase begins.

**DuloCore mechanism.** A PRP (plan) template requiring problem statement,
requirements, technical approach, modules-touched + interface-deltas, a dependency
graph, and a definition-of-done; a `Status: APPROVED` field gated by a hook that blocks
code writes against a non-approved plan.

**Portability note.** Adopt a plan template with an explicit `Status` enum
(DRAFT / APPROVED / IN_PROGRESS / DONE). Require the plan to list every file it will
modify and the exact change per file. Gate "start implementation" on `Status ==
APPROVED` — in a no-hook environment, this is a pre-commit/CI check that reads the
plan file, plus an agent-side precondition the verifier pass confirms (see Domain 07).

---

## P3.6 — Make the task graph explicit; compute the critical path

**Principle.** Express task dependencies as an explicit directed acyclic graph, not as
narrative prose. Tasks are assumed parallelizable unless a dependency edge says
otherwise, and every dependency edge carries a written justification. Compute the
critical path (the longest sequential chain) so you know the real floor on wall-clock
time.

**Why.** Narrative task lists hide parallelism — everything reads as sequential.
Explicit graphs with per-task resource claims (which files each task writes) expose
what can run concurrently and let you parallelize safely. This is load-bearing for both
speed and conflict-avoidance.

**DuloCore mechanism.** A YAML task graph (tasks with `depends_on` edges, each edge
carrying a justification, plus the files each task touches) and a rendered dependency
diagram with a color convention for wave-1 / critical-path / has-slack tasks.

**Portability note.** Use YAML or JSON for the graph and make every `depends_on` edge
carry a non-nullable `reason`. Parse it into execution waves: wave 1 = no dependencies,
wave N+1 = all dependencies satisfied in waves 1..N. Feed the waves to your fan-out —
here "fan-out" means whatever runs a wave's tasks together: your orchestration loop, a
task queue, or a CI step. It can be as simple as an agent-driven loop that dispatches all
of wave 1 together, waits for them, then dispatches wave 2, respecting the dependency
edges. Require a rendered diagram in the plan even if you execute from the structured form.

---

## P3.7 — The phase gate: between every phase, Save → Merge → Push → Track → Confirm → Review

**Principle.** When one phase of a multi-phase plan completes and before the next
begins, perform a fixed sequence in order: (1) **save** state, (2) **merge** to the
target branch, (3) **push** every changed repo, (4) **track** the completion in your
issue system, (5) **confirm** state is durably persisted, (6) **review** the phase
deliverable. Skip any step and the next phase's work is invalid.

**Why.** This sequence guarantees four things before momentum carries you forward:
state is durable on disk, history is clean and shared, work is tracked, and — crucially
— the deliverable is *correct*, not merely *saved*. The review step (6) is what was
learned the hard way: a 5-step gate that confirmed saved-state but not correct-state let
a large fraction of "completed" tasks turn out broken under later scrutiny. Verifying
correctness at the boundary structurally prevents that regression class.

**DuloCore mechanism.** A mandatory 6-step Phase Gate Protocol; work that starts phase
N+1 without completing the gate for phase N is marked INVALID and redone.

**Portability note.** Encode the gate as a runbook your orchestrator executes between
phases. Block phase N+1 from spawning until all six steps report success. Step 6 is a
review pass (Domain 04 / Domain 07) over the phase deliverable; only skip it for
genuinely trivial, non-production-facing changes.

---

## P3.8 — Reviewable artifacts: save before you hand over the path

**Principle.** Any file a human will open to read or review must be committed, merged,
and pushed to the shared remote **before** you give the human the path to it. The
human should never have to do more than pull to reach an artifact you produced.

**Why.** An artifact that exists only on a working branch or a worker's local disk
creates friction: the human pulls and gets "already up to date" (wrong branch), or hits
merge conflicts, or has to stash and checkout. Completing the save→merge→push cycle the
moment the artifact is written makes it canonical and reachable.

**DuloCore mechanism.** A Reviewable Artifact Protocol; a hook that blocks messages
referencing artifact paths while the merge journal still has unmerged entries; a single
skill — here "skill" means one named routine the agent runs end-to-end with no
interruption point — that wraps write + merge + notify atomically. In a no-SDK setting
the equivalent is a documented multi-step procedure the agent must complete as a single
unit (or a wrapper script / CI job that does the same).

**Portability note.** Define which file types are "reviewable" (docs, plans, specs,
reports). After writing one, immediately run save/commit/merge/push *before* reporting
the path. In a no-hook environment, make this a checklist step in the agent's
artifact-producing routine, and have the verifier pass confirm "no artifact path was
sent while unmerged work exists."
