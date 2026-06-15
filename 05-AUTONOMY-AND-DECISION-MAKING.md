# 05 — Autonomy & Decision-Making

When an agent should decide on its own and when it must stop and ask a human. The goal is
to maximize autonomous throughput without ever auto-deciding something irreversible. Every
avoidable question burns human time; every un-asked irreversible question risks a
catastrophe. This domain draws the line.

---

## P5.1 — Decide by reversibility and blast radius

**Principle.** Sort every action into one of three authorization tiers by two
dimensions — how easily it can be undone (reversibility), and how far the damage spreads if
it's wrong (blast radius):

- **Autonomous** — reversible in minutes, non-critical blast radius. Just do it.
- **Confirm-once** — needs one human approval per session for a *class* of action, then
  proceed freely.
- **User-only** — irreversible or production-/money-/data-affecting. Every instance needs
  explicit human authorization.

**Why.** Without an explicit rule, agents oscillate between asking too often (question
fatigue, the human becomes the bottleneck) and acting without oversight (silent failures at
scale). The matrix replaces "gut feel" with a testable rule, and it's the right rule
because reversibility and blast radius are exactly what determine the *cost of being wrong*.

**DuloCore mechanism.** An Autonomy Thresholds table stored in the root instruction file
(CLAUDE.md is DuloCore's name for it) mapping concrete actions to tiers
(read/SELECT/commit/merge/warm-cache = autonomous; scale-beyond-PoC / enable a prod feature
flag = confirm-once; DROP/TRUNCATE / prod env vars / force-push / Docker rebuild =
user-only), consulted by a pre-execution hook before any human question is asked.

**Portability note.** Keep the table in version control as a config the startup routine
loads — an autonomy-thresholds file or a DECISIONS doc — and encode it as structured config
your system loads at startup.
Before emitting any question, classify the action against the table: Autonomous → answer
yourself and proceed; Confirm-once → check session state and either proceed or ask once;
User-only → always ask. This is pure control-flow — no SDK required. Tune the example rows
to your environment's irreversible operations.

### A portable starting table

| Action | Tier |
|--------|------|
| Read any file, run read-only queries | Autonomous |
| Edit code, commit, create a branch | Autonomous |
| Merge to mainline, push to remote | Autonomous |
| Run a read-only validator/audit against production | Autonomous |
| Update issue tracker, write docs/memory | Autonomous |
| Run a mutation in PoC scope (a few units) | Autonomous |
| Scale a mutation beyond PoC | Confirm-once |
| Enable a new prod-affecting feature flag | Confirm-once |
| Delete/TRUNCATE/DROP prod data | User-only |
| Change prod environment variables | User-only |
| Full-stack rebuild / restart all services | User-only |
| Force-push to a shared branch | User-only |

---

## P5.2 — The work already told you the answer, if you look

**Principle.** Before asking a human anything, search three sources in order:
(1) memory/standing rulings, (2) the autonomy table + architecture/protocol docs, (3) a
grep of the codebase for precedent. The human is the *last* resort, not the first. If you
catch yourself drafting "Should I…", "Do you want me to…", or "Please confirm…", you almost
certainly skipped these checks — stop, look, then decide.

**Why.** Humans are rate-limited; every question answered from docs or code is a question
not asked. And the discipline of checking *first* surfaces documentation gaps and stops
*propagated misdiagnosis* — the failure mode where a wrong diagnosis gets copied from a
handover doc forward across many sessions because nobody re-derived it from the code. (In
DuloCore a "rotate the API key" diagnosis propagated across six runs before someone read the
code and found the real bug: a stale key shadowing a valid auth path.)

**DuloCore mechanism.** A pre-escalation decision-checking routine that runs the
memory → table → docs → grep → reversibility protocol before any human question; a
pre-execution hook that auto-answers a human question when a default ruling matches.

**Portability note.** Make the 5-step check a routine/checklist the agent runs before
any question — not a tool you must already have: classify the action, then decide. If a documented
answer exists, use it. Only escalate when no source resolves it *and* the action is
Confirm-once/User-only. Pair this with verify-on-disk (P4.2): re-derive inherited claims
from code rather than trusting a copied handover.

---

## P5.3 — Pre-compile recurring decisions into a default-rulings catalog

**Principle.** Maintain a versioned catalog of the recurring questions and their
pre-approved answers. Each ruling carries: trigger phrases, the decision, the authority tier,
the source that justifies it, and a refining condition. When a question arrives, match it
against the catalog; on a confident match, answer per the tier. Every question that *isn't*
covered is a signal — it's a candidate for a new ruling (and a documentation gap).

**Why.** The human can't improve a loop they can't see. Making every escalated question
visible and classifying it (matched a ruling / no ruling exists / contradicts a ruling)
makes the decision system self-improving: when the same question escalates repeatedly, it
becomes a new standing ruling, and the escalation rate drops.

**DuloCore mechanism.** A default-rulings memory file (dozens of machine-parseable rulings
with YAML front-matter), loaded at startup and consulted before any human question;
escalations journaled to an audit log; a periodic eval that finds the top recurring
escalations and stale/contradictory rulings.

**Portability note.** Store the rulings catalog as a versioned file (YAML/JSON/markdown)
committed to the repo and loaded into context at each session start — this replaces an
in-memory store with a file-based one, which matters when there is no persistent
cross-session memory. Pattern-match incoming questions against trigger phrases; auto-answer
on a confident match per the ruling's tier. Journal escalations to a shared file and
periodically promote the recurring ones into the rulings file.

---

## P5.4 — One structured question per message

**Principle.** Every question to the human goes through a structured mechanism (a
multi-select prompt with 2–4 options and a clearly-marked recommended default), and there is
at most **one** question per human-facing message. Inline-prose questions are prohibited.

**Why.** Structured questions are parseable, auditable, and measurable — you can learn what
recurs and detect drift. Inline-prose questions are invisible to that analysis and bundle
poorly (two questions in one message doubles the human's cognitive load). The recommended
default means the agent already did the thinking; the human confirms rather than originates.
DuloCore had to *structurally* enforce this after a long history of agents drifting back to
prose questions despite repeated reminders — see Domain 07 on why advice alone failed.

**DuloCore mechanism.** A mandatory structured-question routine (format every question as a
multi-select with 2–4 options plus a marked default); a pre-send linter that flags red-flag
phrasings ("Should I", "Do you want", "Please confirm") and multiple "?" and journals
violations, promotable from warn to block.

**Portability note.** Route all human questions through one structured-question routine that
enforces 2–4 options and one-per-message. Mark the recommended default (use the autonomy
protocol of P5.2 to pick it). With no tool to enforce it, run a pre-send linter over
outgoing messages for "Should I / Do you want / Please confirm" and for multiple "?" — and
have the verifier pass reject them. See NO-SDK-SUBSTITUTIONS.md for the ready-to-use form.

---

## P5.5 — Autonomous-session mode: launch the engine, don't serialize

**Principle.** An autonomous session is a single window where the agent works for hours
without per-action approval. The human sets the goal at the start; the agent runs until one
of a few explicit stop conditions: goal complete, a User-only gate is hit (escalate and
stop), context budget exhausted, or a hard cross-agent block persists. Critically, "continue"
/ "keep going" means *launch now and work* — do **not** serialize the whole session behind a
flaky prerequisite. If an external dependency is uncertain, launch the engine, schedule the
check asynchronously, and proceed with independent work in parallel.

**Why.** Human latency (availability windows, context switches) is the real bottleneck in
long workflows. Batching the decisions to the *start* (goal + budget + stop conditions)
instead of per-action yields enormous throughput on the right workloads. And the
"launch async, proceed in parallel" rule unblocks work that would otherwise stall behind an
uncertain prerequisite.

**DuloCore mechanism.** An autonomous-session skill with mandatory pre-flight checks, a
work loop, periodic save cycles, explicit stop conditions, and an end-of-session
lessons-learned entry; a documented anti-pattern against pinning a single coordinator to one
workstream (it stranded the others) — launch fresh, disposable coordinators per fan-out
instead.

**Portability note.** Model it as a state machine: INITIALIZING → RUNNING → VERIFYING →
FIXING → END, each state with explicit exit conditions. On entry, cache the goal, budget, and
stop-condition thresholds. During RUNNING, proceed without per-decision human calls; only
escalate when a stop condition fires. On a continuation signal, set "autonomous active" and
proceed *without re-confirming* — re-negotiating the terms the human already set just burns
wall-clock and context. On exit, write a lessons-learned entry (what worked, what broke,
what's next). On a single tier the "disposable coordinators per fan-out" become a single
owning session per autonomous window working sequentially, not literal parallel agents.

---

## P5.6 — Log every bug the moment you find it, same session

**Principle.** When any agent discovers a bug — a test failure, a hook error, a
review finding, a user-reported defect — it appends a structured entry to a shared bug log
*before the session ends*. Not tomorrow, not in the handover, not as a TODO comment. The
*discovering* agent owns the log entry regardless of who owns the fix; the log entry *is* the
handoff.

**Why.** A bug that isn't logged is a bug that gets re-discovered, propagated as a
misdiagnosis, or quietly turned into a "feature." A shared, append-only, queryable bug log is
the system's immune system — it makes defects structurally impossible to lose. The entry must
carry a *verifiable* `discovered_during` (a task ID, commit, or test path — never "I
noticed"), a severity, and *testable* acceptance criteria, so the eventual fixer knows when
the fix is actually done (not just "tests pass").

**DuloCore mechanism.** A mandatory Bug Logging Protocol writing `type: bug` entries to a
shared registry, with an ID convention, a severity scale (P0 prod-down/data-loss → P3
cosmetic), and required provenance and acceptance-criteria fields.

**Portability note.** Keep an append-only log (JSONL works). On every bug discovery, write
`{id, title, owner, severity, discovered_during, description, acceptance_criteria, ts}` and
commit it before exit. The log entry is the formal signal that the bug exists; fixing it is
separate, independently-owned work.

---

## P5.7 — Autonomous approval: review under adversarial fresh context, then auto-flip only on high confidence

**Principle.** When an agent produces a deliverable that needs approval before the next
step, the pattern is: run an independent fresh-context review (reviewers see the artifact
without the author's reasoning, simulating real use); collect verdicts; and **only** if a
strong majority approve *and* confidence clears a high bar (e.g. 90%+) *and* there are zero
blocker findings, auto-flip the status and proceed. Any blocker, or an ambiguous split,
escalates to the human.

**Why.** Humans are expensive for binary go/no-go decisions. When the evidence is
overwhelming — multiple independent reviewers approve at high confidence — proceeding
autonomously saves real human latency per decision. The high bar and the blocker veto keep
false-positive auto-approvals expensive-to-trigger; a false *negative* (waiting for a human
when it was actually safe) only costs latency and is recoverable, so the asymmetry favors a
conservative threshold.

**DuloCore mechanism.** A multi-reviewer skill plus a synthesis step that scores confidence
and decides flip-or-escalate, journaled to a review record; a documented mitigation that
*every* reviewer prompt is explicitly framed READ-ONLY (after a reviewer once misread an
analytic prompt as imperative and ran a destructive git operation).

**Portability note.** Build a 2-stage gate: stage 1 collects N independent reviews (distinct
prompts, fresh context); stage 2 aggregates verdicts and computes
`confidence = P(approve) × P(no blocker)`. Flip only at ≥ your bar with no blocker; else
escalate. Log every decision — including the confident auto-flips — so a human can audit
false positives. Always frame reviewer prompts as strictly read-only. On a single tier the
N independent reviews become N sequential fresh-context passes, not literal parallel agents.
