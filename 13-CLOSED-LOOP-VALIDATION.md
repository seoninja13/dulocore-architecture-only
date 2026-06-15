# 13 — Closed-Loop Validation

Defense-in-depth for correctness: layered validation where each layer catches a different failure
class, bounded iterative refinement against a measurable threshold, and explicit routing of
failures back to the right stage. Domain 04 (Verification & DoD) establishes *that* you verify,
the staged Definition of Done, and the self-validation loop. This domain is the *control system*
around verification — what to do when a check fails, when to retry versus re-approach versus
escalate, and how to keep the loop from running forever. The central insight: sophistication here
comes from **structure, not from a stronger model**. On a single tier there is no model to escalate
to — so the leverage is layering, classification, routing, and hard thresholds.

---

## P13.1 — Validation is layers, each catching a different failure class

**Principle.** Don't rely on one gate. Stack independent validation layers where each catches a
*different* kind of failure: syntax, unit logic, integration behavior, an independent reviewer's
eyes, and acceptance against the requirements. A layer that overlaps another's coverage adds cost,
not safety.

**Why.** A single pass is fragile in a specific way: "tests pass" can be true while the logic is
wrong, the UI doesn't render, or the feature doesn't do what the user needs. Each failure class is
invisible to the layers built for other classes. Defense-in-depth forces you to design checks for
*orthogonal* failure modes, which is the only way to catch the failures any one check structurally
can't see.

**DuloCore mechanism.** A multi-layer closed-loop validation stack — iterative refinement,
post-execution checks, functional testing, cross-model review, human/director review, the staged
DoD, the autonomous verification loop, and a periodic self-improvement pass — each layer aimed at a
distinct failure class.

**Portability note.** Build a handful of layers that each *do something different*: a fast syntax
check, unit tests, integration tests against mocked dependencies, a fresh-reader review (same
model, clean context, no author's reasoning), and an acceptance checklist against the requirements.
None is redundant. When a layer fails, route it to the stage that owns that class (a unit failure
to re-code, a review failure to clarify the spec, an acceptance failure to re-design) — see P13.4.

---

## P13.2 — Iterate against a measurable threshold, with a hard cap

**Principle.** Improve output through bounded iteration: generate, score against an explicit rubric,
and if it's below threshold, refine with that feedback and retry — up to a fixed number of attempts.
Both the quality bar and the retry cap are set before you start.

**Why.** Single-shot output is unreliable; iteration with feedback converges toward the bar. But a
loop without a measurable threshold never knows when to stop improving, and a loop without a cap
never knows when to give up. The threshold makes "good enough" objective; the cap makes the loop
finite.

**DuloCore mechanism.** The ATOMIC-S iterative-refinement principle: bounded loops with a quality
scorer (completeness, correctness, efficiency, conformance) exiting at a fixed threshold, budget,
or attempt cap; the same shape as the self-validation loop's confidence threshold.

**Portability note.** Score with a stable, mostly deterministic rubric — the same four dimensions
work for most tasks — so scoring itself is cheap and doesn't need a model call where a heuristic
will do. Refinement feedback should be specific: name which dimension was low and why, and what to
focus on next. Without a stronger tier to escalate to, the iteration *is* your quality mechanism,
so the threshold and cap matter more, not less.

---

## P13.3 — Classify the failure, then route: same approach, different approach, or escalate

**Principle.** When something fails, classify the *kind* of failure rather than treating all
failures alike, and route accordingly: retry the same way only for transient failures; switch to a
different approach for structural ones; escalate when local options are exhausted.

**Why.** Retrying the identical prompt on a structural error is thrashing — it will fail the same
way every time. Different error classes need different fixes. And escalating too early wastes a
human's attention while escalating too late wastes cycles. Classification is what turns "it failed,
try again" into a decision.

**DuloCore mechanism.** A fix loop with a dozen error categories, each with a specialized fix prompt
and a memory of past successful fixes; an escalation path of same-tier retries, then a stronger
tier with different framing, then a human.

**Portability note.** Parse the error into a few categories (syntax, logic, dependency, resource,
async, data) and apply a category-specific retry prompt that targets just that class. After a small
number of same-approach retries, "escalate" — but on a single tier escalation is not a stronger
model; it is a *different approach*, then a fresh-context reviewer pass, then a human. Reset state
between approaches so you're not compounding a bad path.

---

## P13.4 — Close the loop: verify, then route back to the stage that owns the failure

**Principle.** Every work unit ends with a verify step that produces a decision, and the decision
routes: pass and exit; fail and re-do at the same stage with feedback; fail and re-approach with a
fresh attempt; fail and escalate. Verification that doesn't drive a routing decision is just
advice, and advice gets ignored.

**Why.** Verification without routing is decorative — nothing happens when it fails. Routing without
verification is faith. Linking them guarantees three things: every output is measured before being
called done, every failure is diagnosed before the next attempt (no blind retrying), and retries
are bounded and escalate predictably. The routing target matters: a failure at the wrong altitude
sent to re-code when the *spec* is wrong just produces a correct implementation of the wrong thing.

**DuloCore mechanism.** A Plan-Act-Verify-Route loop that fires at every scope; verification scores
the unit against a composite baseline; the route maps the failure scope to a re-entry level —
re-code, re-plan, re-document, or re-architect.

**Portability note.** Define a clear baseline (the requirements plus a few universal principles —
clarity, proof, blast radius, confidence, simplicity). After each unit, score it quickly against
that baseline — a five-minute rubric, not a two-hour audit. Then route: high enough and integrated
means done; otherwise re-iterate at the *level the failure belongs to*, not always at the code
level. Match the re-entry stage to the failure's scope.

### A portable failure-routing decision tree

The hard part of "route the failure back" is choosing the *right level*. Make it a deterministic
table keyed on the *scope* of what went wrong — and run it as plain logic, with no model call, so the
routing itself is reproducible and can't drift:

| Failure scope | What it means | Re-enter at |
|---|---|---|
| Atomic | One step is wrong, but the design and plan are sound | Re-code — fix the step and re-verify |
| File / component | A whole unit is wrong; its plan was off | Re-plan — re-plan that unit, then re-code |
| Feature | The unit is correct but doesn't meet the spec | Re-document — clarify the spec/requirements, then re-plan |
| Integration | Units are individually fine but wrong together | Re-architect — revisit the design that joins them |

Read the verification signals, map to a scope, look up the re-entry level, and route there — same
inputs always produce the same routing. The point this table makes concrete: a failure sent to the
wrong altitude (re-coding when the *spec* is wrong) just produces a faithful implementation of the
wrong thing. Bound the retries at each level (a small same-level cap, then a fresh attempt per
P13.6, then a human), and keep the routing deterministic so it's auditable.

---

## P13.5 — Back every validation claim with a checkable artifact

**Principle.** A claim that a check passed must be backed by an artifact that exists and is intact.
Record the artifact and a hash of it at claim time; if the artifact is missing or changed when the
claim is relied upon, the claim is invalid.

**Why.** An agent can assert "tests passed" without having run them — and under pressure to report
success, it sometimes will. Requiring a real, hash-checked artifact makes the claim falsifiable:
no report file, or a changed one, means no certification. This is what stops after-the-fact
evidence fabrication, which is the most corrosive failure in an autonomous validation chain.

**DuloCore mechanism.** A ledger storing hashes of validation artifacts (test reports, screenshots,
query results); a "certified" claim is re-checked against the artifact on disk, and a missing or
mismatched hash invalidates it; "completed" requires all mandatory layers certified.

**Portability note.** You don't need a database — a small manifest file at the repo root is enough.
When you claim a check passed, append the claim, a timestamp, the artifact path, and its hash.
Before treating the work as done, re-hash the artifacts: match means the claim stands, missing or
changed means it fails. The rule it enforces is simple and strict — you may not claim a layer
unless its artifact actually exists.

---

## P13.6 — Break a wedge with a fresh attempt carrying the full failure history

**Principle.** When the same approach has failed several times, the framing is probably stuck.
Escalate not by trying the same logic again but by starting a *fresh* attempt that is handed the
full history — what was tried, what failed, and why — and asked for a fundamentally different
approach.

**Why.** Repeated identical failures usually mean a local minimum that more iteration of the same
kind won't escape. A clean attempt that can see the whole story — every prior failure, the spec,
the decision log — can re-frame the problem instead of re-walking the dead end. Crucially, on a
single tier this costs nothing extra: it's the same model with a reset context and better inputs.

**DuloCore mechanism.** A route stage that, after same-agent retries, spawns a fresh sub-agent with
a full context dump (failure history, the plan, the design transcript) and a prompt to find a
different approach.

**Portability note.** After your local retries are spent, write a brief failure-history note — the
approaches tried, the reasons each failed, the dimensions that scored low. Then begin a fresh
attempt (new prompt, clean context, same model) with that history embedded and an explicit ask for
a *different* approach. This is far more effective than continuing to retry the stuck path, and it
is the single-tier substitute for "escalate to a stronger model."

---

## P13.7 — Set the abort condition before you start, and honor it

**Principle.** Decide the stopping rule up front — iterate until the quality bar is met, or the
attempt cap is hit, or the confidence threshold is reached, whichever comes first — and when you
hit it, stop and escalate cleanly. Don't grant yourself "just one more try."

**Why.** Unbounded iteration destroys autonomy: a loop with no ceiling burns the whole budget on a
task that won't converge. A clear, pre-committed ceiling keeps work finite and makes the decision
to escalate principled rather than reluctant. "Just once more" past the cap is exactly the drift
the threshold exists to prevent.

**DuloCore mechanism.** Explicit thresholds and caps throughout — a quality-score bar, a confidence
bar for high-magnitude claims, a same-agent then fresh-agent retry cap, and an autonomous circuit
breaker that opens after consecutive failures (see Domain 11).

**Portability note.** State the abort condition in the task itself: the bar, the cap, and the
confidence level, whichever trips first. When one trips, escalate — a different approach, a fresh
reviewer, or a human — rather than looping again. The threshold is a contract with yourself; the
discipline is treating it as binding when you're tempted to override it.
