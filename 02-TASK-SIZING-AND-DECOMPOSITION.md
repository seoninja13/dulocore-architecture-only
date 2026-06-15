# 02 — Task Sizing & Decomposition

Before you spawn agents, you must know how big the task is, how to break it into
independently-executable pieces, how many agents to allocate, and what it's allowed
to cost. This is the planning layer that sits between "a goal arrives" and "agents
start running."

---

## P2.1 — Score complexity before dispatch

**Principle.** Assess every task's complexity with a deterministic, multi-dimension
rubric **before** allocating agents. The score — not intuition — sets the agent
count and hierarchy shape. A task that "looks simple" may span many domains; a
genuinely shallow one shouldn't get a fleet.

**Why.** Without scoring, allocation runs on "seems small" gut feel. A task that
looks like a one-liner ("audit X compliance") may actually touch dozens of files
across many domains and need a fleet to cover reliably; giving it three agents
yields a shallow report that misses most of the issues. Conversely, a true
file-lookup gets over-provisioned. The system can't scale because it can't tell big
from small.

**DuloCore mechanism.** A 6-dimension scorer (Scope, Information Density, Reasoning
Depth, Verification Need, Consistency Risk, Domain Breadth — 0–2 each, max 12) maps
deterministically to a dispatch plan; any single dimension hitting 2 escalates the
depth one level; score ≥ 7 forces decomposition.

**Portability note.** Adopt the same six dimensions as an explicit rubric in
context. With no SDK, run the scoring as a plain loop: inject the 6-dimension rubric
into the prompt, have the model score the task across all six dimensions, parse the
returned total, map that total to a dispatch plan via the provided table (e.g. 0–2 →
1 agent; 3–4 → small team; 5–6 → a manager + workers; 7+ → decompose first), then
execute that plan. Keep the rubric *and* the table visible across turns so the model
re-scores against the same fixed criteria each time and doesn't regress to intuition.
Enforce the table — don't let "it feels smaller than the score says" override it. Log
the score and the resulting plan so you can calibrate the rubric over time. A capable
model scores consistently against this rubric when given examples.

### The 6-dimension rubric (portable)

| Dimension | 0 | 1 | 2 |
|-----------|---|---|---|
| Scope | single file | several files, one domain | cross-domain |
| Information density | 1–2 files | ~5–10 files | 10+ files |
| Reasoning depth | direct lookup | analysis | synthesis |
| Verification need | self-evident | cross-checking | deterministic validation |
| Consistency risk | one right answer | preference-dependent | high variance |
| Domain breadth | one domain | 2–3 domains | 4+ domains |

### Grid decomposition — a portable method for measuring an unfamiliar problem

The rubric above scores tasks whose shape you already roughly know. When you face a problem whose
*shape itself* is unclear ("how complex is X, really?"), use a two-round grid before committing to
expensive deep work. It is a cheap way to discover the axes of a problem and then sample them.

- **Round 1 — discover the columns.** Run several cheap, parallel passes whose only job is to name
  the *axes of variation* of the problem — the dimensions along which it differs. Deduplicate the
  proposed axes into a small set of columns. This converts a vague "how big is this" into a concrete
  set of dimensions.
- **Round 2 — populate the cells.** For each axis (or each axis-by-case cell), run one cheap pass
  that evaluates just that cell. One agent, one cell, one atomic judgment — kept small and cheap on
  purpose.
- **Synthesize.** A single pass reads the filled grid and produces the verdict: how complex, where
  the hard cells are, what to do next.

**Why it's worth a separate method.** Sending one expensive deep agent at an unmeasured problem
either over-spends on something simple or under-covers something genuinely broad — and you can't
tell which until afterward. The grid spends a little, broadly and cheaply, to find out *before* you
commit the expensive pass. It is naturally fractal: any cell that comes back flagged as complex can
itself be expanded into a sub-grid.

**Portability note.** No SDK needed — this is parallel cheap passes plus a synthesis pass. Round 1
prompts ask only "what are the axes of variation here?"; Round 2 prompts each evaluate a single
cell; the final pass reads the grid and decides. Keep each cell's work small and the whole pass
cheap; the grid's value is breadth-first measurement, not depth. Use it whenever you're about to
ask "what's the shape of this problem" before spending real effort on it.

---

## P2.2 — Guarantee decomposition down to atoms for complex work

**Principle.** For any task above the complexity threshold, the system must
*guarantee* a non-empty list of atomic units, each independently executable within a
worker's budget and independently verifiable against a pass criterion. This is an
invariant, not a best effort: if one decomposition strategy fails to produce
compliant atoms, the system cascades to the next strategy until it succeeds, with a
final deterministic strategy that always terminates.

**Why.** Without a guarantee, complex tasks are either left whole (and the single
agent hallucinates or times out) or decomposed inconsistently (atoms too big, missing
dependencies, no clear verification). Either way, the human has to babysit every
complex task — the system never reaches self-service.

**DuloCore mechanism.** An L1→L6 strategy cascade (single → step-based → file-based →
LLM-assisted → semantic → deterministic token-window partition). Each layer emits
compliant atoms or falls through; the terminal layer is deterministic and always
terminates. Oversize atoms recurse, with a max depth before forcing the deterministic
split.

**Portability note.** Implement the cascade as ordered strategies, cheapest first:
(1) if it already fits and is single-responsibility, emit as-is; (2) split on
explicit numbered steps; (3) split per file path; (4) ask the model to break up an
ambiguous task; (5) if the model's split is still oversize, ask once more with a
refined prompt; (6) as a guaranteed terminator, split deterministically by size at
sentence/paragraph boundaries. With a single model tier, fold the heuristic steps
(1–3) into pure code and use the model once for (4–5). The guarantee holds because
step 6 always terminates.

---

## P2.3 — Bound parallelism with explicit concurrency limits

**Principle.** Parallel is the default, but absolute concurrency must be bounded.
Define hard limits — N workers per manager, M managers per director, K concurrent
heavy processes — and *queue* excess work rather than rejecting or unbounded-spawning
it.

**Why.** Unbounded parallelism exhausts memory, file descriptors, process slots, and
connection pools. One manager spawning fifty workers can crash the host. The
appearance of parallelism hides resource thrashing. Bounded parallelism makes peak
load predictable and capacity-plannable.

**DuloCore mechanism.** Defaults of ~4 workers/manager, ~3 managers/director, a hard
cap on concurrent worktrees; excess is queued and batched; per-process semaphores
enforce the bounds.

**Portability note.** Keep a counter in coordination state
(`{active: 3, queued: 2, limit: 4}`). Before spawning, check against the limit; if at
limit, queue and process in the next batch. Without a built-in fan-out primitive,
maintain a simple pending-queue plus an active-count in your own orchestration loop
and only spawn the next item while active is below the limit; as each sub-agent
finishes, decrement active and pull the next item off the queue. Surface the queue
state (active / queued / limit) to the model each turn so it spawns within bounds. You
can hand a hundred items to that loop — only the limit run at once, the rest queue.
State the limit explicitly so the model respects it.

---

## P2.4 — Hard cost caps per agent tree

**Principle.** Every agent tree (a coordinator plus all its descendants) has a hard
budget. When the budget is exhausted, no more model calls are made. The cap covers
both primary execution and any refinement loops. Overruns are logged and escalated,
not silently absorbed.

**Why.** Without a cap, one stuck task can spiral into large spend as an agent retries
indefinitely. With a cap, cost is bounded and predictable, and agents are forced to
choose efficient approaches and stop wasteful retries.

**DuloCore mechanism.** A per-agent-tree max-cost ceiling on the refinement loop;
budgets scaled by the task's depth level; cost-tracking that logs cumulative spend and
escalates on exhaustion.

**Portability note.** Track estimated spend in coordination state
(`{budget, spent, remaining}`). Before each model call, estimate its cost
(tokens × rate) and check it against the remaining budget. Log every call with its
cost. At phase boundaries, report cumulative spend. When you cross ~80% of budget,
tell the agent to wrap up within what remains. Scale the per-task budget to the
complexity score from P2.1 so cheap tasks get small caps.

---

## P2.5 — Iterative refinement with a quality threshold (and the no-Opus adaptation)

**Principle.** For hard work, generate, *score the output against a threshold*, and
stop as soon as the threshold is met. Only escalate effort if quality is
insufficient. The loop is driven by a measured quality score, not by an open-ended
"keep trying until it feels good."

**Why.** Without a threshold, refinement is unbounded — agents keep iterating with no
stop condition, burning cost and time. A measured threshold makes the loop
deterministic: it ends the moment the work is good enough, and only then.

**DuloCore mechanism.** A tiered escalation — cheapest model for several iterations,
then a stronger model for a few, then the strongest for one — gated by a quality
threshold and a minimum improvement-per-iteration delta, under a hard cost cap.

**Adapting without Opus / without a cheaper tier.** DuloCore's loop assumes *three*
model tiers to escalate through. With a single tier you cannot escalate *up* a model,
so escalate *sideways and structurally* instead:

- **Iterate within the one tier**, but each retry must change the *approach*, not just
  re-roll. Critique the prior output ("what is missing / wrong?") and feed the critique
  back in. N identical retries add nothing; N *differently-angled* retries do.
- **Use a fresh-context reviewer pass** as the substitute for "a smarter model looks at
  it." A second invocation that sees only the artifact (not the author's reasoning)
  catches what the author missed — this is the single-tier stand-in for escalation.
- **Keep the quality threshold and the cost cap.** They matter *more* without tier
  escalation, because there's no stronger model to bail you out — the threshold is your
  only stop condition.
- Score quality with cheap deterministic heuristics where you can (coverage, structure,
  required-element presence) and reserve a model-based judge for the cases heuristics
  can't reach.
