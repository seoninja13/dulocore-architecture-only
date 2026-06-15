# The Architectural Agentic Principles — Manifesto

The whole library on one page. Each line is a principle; the domain doc behind it carries the
*why*, the DuloCore mechanism, and the portability note. Read this to get the map; drill into the
domain docs to apply any one principle.

> **The single idea under all of them:** *structural enforcement beats agent discipline.* A rule
> that depends on an agent remembering it will eventually be broken. Make the right path the path
> of least resistance, and the wrong path something the agent has to work to do.
>
> **The target environment:** one capable model tier (e.g. Sonnet 4.5 — no Opus above, no cheaper
> tier below), and no agent SDK (no programmable hooks). Where DuloCore used a hook, you use a
> gate, a verifier-agent pass, a checklist, or a CI check. The mechanisms change; the principles
> don't.

---

## 00 · Foundational framing
- **P0.1** Hold one coherent project frame across every agent; reviewers catch framing drift first, before anything else.
- **P0.2** Separate the timeless principle from the mechanism — state rules so they survive a change of implementation.
- **P0.3** Reliability, scalability, and coherence are forever-concerns, not scaffolding to remove after launch.

## 01 · Orchestration & delegation
- **P1.1** Orchestrators never do the work themselves; the top tier does zero direct execution.
- **P1.2** Fixed tier hierarchy; never skip a tier (you'd lose the synthesis/retry layer).
- **P1.3** Parallel by default; sequential only for a justified, declared dependency.
- **P1.4** One responsibility per agent and per task — one verb, one object.
- **P1.5** Mandatory delegation; no single agent owns an entire complex solution.

## 02 · Task sizing & decomposition
- **P2.1** Score complexity on a fixed multi-dimension rubric *before* allocating agents.
- **P2.2** Guarantee decomposition to atoms for complex work, with a deterministic terminating strategy.
- **P2.3** Bound parallelism with explicit concurrency limits; queue the excess.
- **P2.4** Hard cost cap per agent tree; stop when exhausted.
- **P2.5** Iterative refinement against a quality threshold — and *without a higher tier to escalate to, escalate sideways* (re-angle, fresh-context review), keeping the threshold and cap.

## 03 · Workflow & phase gates
- **P3.1** Work flows through ordered, gated stages; don't skip or merge them.
- **P3.2** Document before you code; the doc is the source of truth.
- **P3.3** Scale rigor to magnitude (Trivial → Critical).
- **P3.4** When in doubt, treat it as Large.
- **P3.5** Plan in detail and get the plan *approved* before implementation.
- **P3.6** Make the task graph explicit; compute the critical path; every dependency edge carries a reason.
- **P3.7** The phase gate: between phases, Save → Merge → Push → Track → Confirm → **Review** (review proves *correct*, not just *saved*).
- **P3.8** Reviewable artifacts: commit/merge/push *before* you hand a human the path.

## 04 · Verification & definition of done
- **P4.1** Done is staged, not binary; each gate catches a different failure class.
- **P4.2** Verify before you trust — a sub-agent's "done" is a hypothesis; re-verify on disk. *(Highest-ROI habit in the system.)*
- **P4.3** Verify on the canonical checkout, never a stale working copy.
- **P4.4** An empirical end-to-end run is required; clean code ≠ a working system.
- **P4.5** Proof-of-concept before scale; actively verify each unit of the small batch.
- **P4.6** Multiple independent review lenses; no ship after a single pass.
- **P4.6a** Coordinate the lenses: tag findings to principles, treat independent convergence as the strongest signal, hide the author's reasoning from reviewers.
- **P4.7** The self-validation loop before any high-stakes claim: state → steel-man → prove → measure blast radius → score confidence.
- **P4.8** Tests are the speed limit; existence-only tests don't count.
- **P4.8a** Run regression tests in modes matched to each gate's budget (fast pre-merge, smoke post-deploy, comprehensive nightly); tailor scope to speed, not aspiration.

## 05 · Autonomy & decision-making
- **P5.1** Decide by reversibility and blast radius: Autonomous / Confirm-once / User-only.
- **P5.2** The work already told you the answer — check memory → table → docs → grep *before* asking a human.
- **P5.3** Pre-compile recurring decisions into a default-rulings catalog; every uncovered escalation is a signal.
- **P5.4** One structured question per message; a marked recommended default; no prose questions.
- **P5.5** Autonomous-session mode: launch the engine now, don't serialize behind a flaky prerequisite.
- **P5.6** Log every bug the moment you find it, same session, with verifiable provenance and testable acceptance criteria.
- **P5.7** Autonomous approval: independent fresh-context review, auto-flip *only* on high confidence with zero blockers.

## 06 · Documentation discipline
- **P6.1** Every system has both an Architecture doc (what/why) and a Protocol doc (how).
- **P6.2** One source of truth with a strict hierarchy: status files → derived catalog → live-state.
- **P6.3** Progressive disclosure: index first, drill down; don't dump the corpus into context.
- **P6.4** Detect drift continuously; docs must not silently diverge from reality.
- **P6.5** Docs are the source of truth; memory is not.
- **P6.6** Organize by system, not by file type.
- **P6.7** Architecture docs record what *is*, not what *should be*.
- **P6.8** Make docs make mechanically testable claims, checked on a schedule.
- **P6.9** Automated freshness — a doc heartbeat that regenerates derived docs and surfaces drift.

## 07 · Enforcement philosophy *(hardest to port — read the domain doc)*
- **P7.1** Structural enforcement beats agent discipline; advice alone is always eventually forgotten.
- **P7.2** Promote every (systemic) lesson to code — a test, schema constraint, migration, gate, or CI check — not a memo.
- **P7.3** Warn first, then promote to block; soak a new rule before it can deny.
- **P7.4** Layer enforcement most-binding → least: gate → wrapper → prompt → memory pointer.
- **Without hooks:** the substitutes are absolute system-prompt rules, a verifier sub-agent pass before each gated action, CI checks outside the agent, machine-checkable checklists, and a session-start self-audit.

## 08 · Memory & context
- **P8.1** Memory is typed facts (one fact per unit), not a narrative corpus.
- **P8.2** Memory holds preferences and standing rulings — never load-bearing facts (those go in docs/code).
- **P8.3** Progressive context offload: load a pointer surface, pull detail on demand.
- **P8.4** Recall is background context, not instruction; commands live only in the system prompt.
- **P8.5** Verify recalled claims are still true before acting on them.

## 09 · Communication & reporting
- **P9.1** One channel to the human; only the designated terminal speaks to them.
- **P9.2** One structured question per message.
- **P9.3** Report outcomes faithfully; no phantom-green; emit liveness so silence is detectable.
- **P9.4** Confirm before irreversible or outward-facing actions; a menu click is not authorization.
- **P9.5** Coherence across concurrent instances; check a shared decision log before any User-only call.
- **P9.6** Precise role and handoff language; "ready for merge" ≠ "deployed" ≠ "user-accessible."
- **P9.7** Authorization does not transfer across contexts; re-ask when scope differs.
- **P9.8** Cross-platform safety hygiene is a portability discipline (filenames, exclusion rules).

## 10 · Software fundamentals root *(keep verbatim — owes nothing to model tier or SDK)*
- **F1** Design concept first ("Grill Me").  **F2** Ubiquitous language.  **F3** Tests are the speed limit.
- **F4** Deep modules.  **F5** Gray-box delegation (interface-first).  **F6** System design every day.
- **F7** SOLID (one reason to change).  **F8** DRY (one source of truth per fact).
- **F9** Encapsulation (presentation ≠ logic).  **F10** KISS + YAGNI.
- Every domain above is a *specialized enforcer* of a subset of these ten. The ten are the fixed point; the porting work is the enforcement.

## 11 · Autonomous execution
- **P11.1** Freeze goal, budget, and deadline at session start; read them from disk each iteration.
- **P11.2** A budget guardrail that aggregates spend across the whole run; check before each costly action.
- **P11.3** Checkpoint after each completed unit (not on a timer); resume by skipping done work.
- **P11.4** A file-polled kill switch, not signal handling; the human's stop always wins promptly.
- **P11.5** A circuit breaker on *consecutive* failures; one success resets it.
- **P11.6** Re-derive inherited blockers from ground truth; never copy a diagnosis forward unverified.
- **P11.7** Save on a tight cadence; write the commit message before staging to avoid attribution races.
- **P11.8** Honor the stated time box; leaving work at the deadline is correct, not failure.

## 12 · Knowledge-base architecture
- **P12.1** Separate raw facts, compiled knowledge, and the schema that governs compilation.
- **P12.2** Pre-compile into an index; don't re-synthesize from raw on every query.
- **P12.3** Navigate by progressive disclosure: index → page → source.
- **P12.4** Trigger compilation on a fact-count threshold, not on context pressure.
- **P12.5** Compile differently per fact type; match the format to how the knowledge will be used.
- **P12.6** Link and deduplicate at ingest; lint the base for decay on a schedule.
- **P12.7** Compilation is idempotent; raw facts are append-only and untouchable.

## 13 · Closed-loop validation
- **P13.1** Validation is layers; each catches a different failure class (overlap is cost, not safety).
- **P13.2** Iterate against a measurable threshold, with a hard attempt cap.
- **P13.3** Classify the failure, then route: same approach / different approach / escalate.
- **P13.4** Close the loop: verify, then route the failure back to the stage that owns it.
- **P13.5** Back every validation claim with a checkable artifact (hash it; missing or changed = invalid).
- **P13.6** Break a wedge with a fresh attempt carrying the full failure history.
- **P13.7** Set the abort condition before you start, and honor it.
- *(On a single tier there is no stronger model to escalate to — leverage is layering, classification, routing, and thresholds.)*

## 14 · Workflow codification
- **P14.1** Journal a derived procedure (script, command chain, prompt) before the session ends.
- **P14.2** Check the catalog for an existing procedure before deriving a new one.
- **P14.3** Separate detection from promotion; promotion is a deliberate, gated act — never auto-promote.
- **P14.4** Classify a procedure by what it is, and give it a canonical home accordingly.
- **P14.5** Stamp provenance on every promoted procedure; the preservation machinery must fail open, never block.
- **P14.6** Keep a durable, human-readable index of what's been codified (the front door for reuse).

## 15 · Defect logging
- **P15.1** Log every discovered defect in the session it's discovered — no "later," no "I'll remember."
- **P15.2** The discoverer owns the log entry, even when someone else owns the fix.
- **P15.3** Pin the discovery context to something verifiable (test, commit, quoted message), not a narrative.
- **P15.4** Severity is a defined contract on observable impact (P0–P3), not a feeling of urgency; if unsure, go higher.
- **P15.5** Acceptance criteria must be observable and testable; "fixed" / "looks correct" / "tests pass" don't count.
- **P15.6** Deduplicate before logging; annotate or link a recurrence instead of opening a duplicate.

## 16 · Rollout pattern
- **P16.1** Prove on a few representative units before scaling to the population.
- **P16.2** Verify each unit explicitly; "no error" is not "success."
- **P16.3** Sample real variance, not cherry-picked easy cases.
- **P16.4** Any failure blocks rollout; fix, then re-run a fresh PoC from scratch (not a retry).
- **P16.5** Size the PoC batch to the risk (smallest for high-blast-radius changes).
- **P16.6** Document the PoC run as the record that authorized the rollout.

## 17 · Observability
- **P17.1** Emit a consistent, queryable event schema (fixed fields, a small named-event vocabulary).
- **P17.2** Track live sub-agent status with one upserted row per agent, scoped to the parent session.
- **P17.3** Throttle routine status updates, but never throttle boundary events (started/completed/failed).
- **P17.4** Consume append-only streams through a durable, rotation-tolerant cursor — no re-processing, no loss.
- **P17.5** Set retention boundaries so the record stays bounded and trustworthy.
- **P17.6** Status enrichment is optional, cost-capped, and fails safe to raw events.

## 18 · Coordination & parallel work
- **P18.1** Hand work off through a durable channel, not a synchronous call.
- **P18.2** Make handoff reliable with a fallback channel and a retry sweep; no message lost to one failure.
- **P18.3** Check ownership before assigning work; claim atomically; never double-assign.
- **P18.4** Isolate parallel work in separate workspaces; integrate only at an explicit, conflict-checked gate.
- **P18.5** Group work that touches the same resource before dispatching in parallel (avoid the silent clobber).
- **P18.6** Drive state through immutable events folded into a derived store; agents read state, never share mutable state.
- **P18.7** Make long operations resumable as durable, idempotent steps.

## 19 · Operational lifecycle
- **P19.1** Represent a plan as an explicit, computable task graph (diagram + structured task list).
- **P19.2** Justify every dependency edge to expose and delete false sequencing.
- **P19.3** Compute the critical path and prioritize against it.
- **P19.4** Roll changes out through a reversible shadow → warn → block lifecycle with a soak at each stage.
- **P19.5** Check health in modes matched to cadence and consequence (startup-blocking / heartbeat / deep / on-demand).
- **P19.6** Use a heartbeat as a dead-man's switch for staleness.
- **P19.7** Regenerate derived documentation on a schedule and commit if changed.

---

*Extracted from DuloCore, 2026-06-13. Code-free by design — built to be lifted into a different
environment (single model tier, no SDK) and applied directly.*
