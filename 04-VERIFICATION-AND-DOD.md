# 04 — Verification & Definition of Done

The discipline of proving work actually works, rather than assuming it does. This is the
domain that separates "the code looks right" from "I ran it and watched it work." It is
the highest-ROI domain in the entire library: in DuloCore's own retrospectives,
re-verifying allegedly-finished work caught real holes in roughly a quarter to a third of
"fixed" items, run after run.

---

## P4.1 — Done is staged, not binary

**Principle.** A feature is not "done" when the code is written, nor when a review
passes. Completion is a sequence of distinct gates, each catching a different class of
failure: unit (logic) → integration (components together, real dependencies) → end-to-end
(the UI actually renders/behaves) → deployed (running on real infrastructure) → real auth
(a real login, not a dev bypass) → user-accessible (a real user can reach it on a public
URL). Every gate is binary; "mostly passes" is a fail.

**Why.** Each stage catches failures the others can't. Unit tests miss wiring bugs;
integration misses rendering bugs; a passing review misses that the migration never
applied, the auth flow breaks with real tokens, or the page is blank. "Server returns
200" and "browser verified with a dev bypass" *feel* complete and mask fatal gaps.
Skipping a stage leaves an entire failure class uncaught — and it surfaces in front of a
real user.

**DuloCore mechanism.** A 6-stage Definition of Done, enforced by a registry hook that
refuses to mark a task complete unless every stage's evidence is present; real-auth
explicitly required (a dev-bypass session counts only as the E2E stage, never as real
auth).

**Portability note.** Define your own ordered gates and require *evidence* for each:
test output, a deployment/health-check log, a real authenticated session, a public-URL
screenshot. Make completion atomic — either all gates pass or the feature is
"incomplete." Enforce at the merge boundary. In a no-hook environment, the gate is a
checklist the verifier pass (Domain 07) confirms against artifacts, plus CI checks for
the parts that can be machine-checked.

---

## P4.2 — Verify before you trust; ground truth is on disk

**Principle.** A sub-agent's (or a prior session's) claim that work is done is a
*hypothesis*, not evidence. Re-verify the artifacts yourself against the real state
before trusting the claim. "The agent said it's done" is not evidence; "I ran the test
and it passed" is.

**Why.** Sub-agents are fast but fallible: they confabulate specifics, miss context, and
misattribute work. A worker may report a migration "applied" when only the file was
committed; a test may pass in isolation and fail in the real tree; a stale working copy
may report a bug "still open" that was fixed on the mainline. Re-verification catches all
three. DuloCore's single highest-ROI session pattern, repeated across many autonomous
runs, is "verify-before-trust."

**DuloCore mechanism.** A standing autonomous-session rule that every inherited claim is
re-derived from the canonical checkout before action; a documented anti-pattern that
Explore/Plan agents "confabulate specifics — treat as leads, re-grep exact lines before
editing."

**Portability note.** After any agent reports completion: re-read the file, re-run the
test, re-query the data yourself. Treat sub-agent findings as *leads to verify*, not
facts to act on. Budget ~10–15% of time for re-verification — it pays for itself within a
few cycles. At session start, prompt: *"Here are the claims inherited from the prior
session. Before acting, verify each on disk; note which are confirmed and which are
refuted."* This single habit makes every session self-correcting and stops propagated
misdiagnoses (see P5.x and the "propagated misdiagnosis" failure class).

---

## P4.3 — Verify on the canonical checkout, never a stale working copy

**Principle.** When you verify, do it on the canonical/production state (the mainline),
not on a feature branch or an isolated working copy that may be many commits behind.
Verification on stale state produces false positives — phantom "real holes" that are
actually already-fixed, and stale assumptions that block real fixes.

**Why.** An isolated working copy is great for editing in parallel and dangerous for
judging truth. If it's far behind the mainline, tests pass there and fail on main (or
vice versa), and a fix that already exists on main looks like new work. Canonical state is
the single source of truth for "does this actually work."

**DuloCore mechanism.** A rule that verify/fix agents read the canonical repo path and
explicitly reject worktree paths; documented incidents where stale working copies produced
false "real-hole" verdicts and where a parallel fixer on a stale branch silently reverted
an earlier fix.

**Portability note.** Before verifying: stash local work, check out and update the
mainline, run the verification there, *then* trust the result. Pin the canonical path in
every verify/fix agent's prompt and have it refuse to verify against an isolated copy. When
multiple agents fix files in parallel isolated copies, pre-group by file so two of them
don't edit the same file and silently clobber each other at merge. In a single-agent-per-session
setup this "parallel fixer clobber" risk only appears if you spawn multiple independent
sessions; if you do fan out, coordinate via a shared lock file or tracking doc, and always
verify against mainline/canonical state, never a stale working copy.

---

## P4.4 — An empirical end-to-end run is required; clean code ≠ a working system

**Principle.** Specification, design, and review are necessary but never sufficient.
After code is written and reviewed, a human or agent must *actually run the system and
observe it working* — not "it should work based on the code," but "I ran it and saw the
output." For user-facing features this is mandatory.

**Why.** A clean review validates code *quality*; it cannot prove *system behavior*. A
migration can be logically correct and still not apply; auth can be correct and still break
with real tokens; a scheduled job can be perfect and never fire; a page can compile and
render blank. DuloCore learned this concretely — nine waves of work passed triple-review
cleanly and then broke at runtime. Running it is the final filter no review replaces.

**DuloCore mechanism.** Deployed + user-accessible stages are mandatory in the DoD;
commit messages must carry a `Verified: tests=… lint=… harness=…` line; a "browser
verified with dev bypass" is explicitly *not* real-auth verified.

**Portability note.** After review, before declaring done: deploy to staging/local,
create test data, use the feature as a real user would, and inspect the real output (the
database row, the API response, the rendered page). Document what you did and what you
observed. Budget ~15–20% of task time for empirical runs.

---

## P4.5 — Proof-of-concept before scale (the rollout pattern)

**Principle.** Any change that mutates many units — articles, rows, users, emails,
renders — ships first against a small batch (≈3–5 units), with each unit *actively
verified* against pass criteria, before it rolls out broadly. A silent "no error" with no
active per-unit check does not count as a passed PoC.

**Why.** "It should work" is not "it works." Edge cases and data-specific bugs only appear
at scale and don't show up in code review. One bad batch on three units is trivially
reversible; one bad batch on five hundred is a production incident. The PoC also forces you
to define "what is one unit," surfacing ambiguity before it scales.

**DuloCore mechanism.** A Rollout Pattern Protocol with a PoC-gate field in the plan
template; a DoD stage that requires the PoC run to pass before any full run; no
magnitude-based exemption (except pure doc changes).

**Portability note.** Before any batch operation: define one unit; pick a batch size by
risk (3 for high-risk mutations, up to ~10 for low-risk reads); run on staging; check each
unit against pass criteria (not just "no exception"); document per-unit results; only then
scale. If one unit fails, fix and re-run a *fresh* batch. Make full rollout a separate
explicit decision, never automatic on PoC success.

---

## P4.6 — Multiple review lenses; no ship after a single pass

**Principle.** No single review catches every class of defect. Apply multiple independent
lenses — correctness/edge-cases, architecture/design, code-quality/simplicity, security,
performance, and any domain-specific compliance — and for large/critical work require all
of them. Convergent findings across independent reviewers signal real, high-confidence
bugs.

**Why.** A correctness reviewer misses design debt; an architecture reviewer misses an
overflow bug. These are independent failure modes and independent signal sources. A single
reviewer inherits the author's intent and shares their blind spots; many *independent*
reviewers converge on the real problems. DuloCore found empirically that adding more
independent lenses catches defects a few lenses miss — but read that as *more lenses, more
catches*, not as a literal reviewer headcount you must match.

**DuloCore mechanism.** A multi-angle peer-review skill (many independent reviewers across
distinct lenses), each finding tagged to one of the ten software-fundamentals principles
(see Domain 10); synthesis aggregates by principle and marks accept/reject/defer.

**Portability note.** On a single tier you cannot cheaply spawn many parallel reviewers, so
recalibrate expectations: run 3–5 *sequential* fresh-context passes, each in a distinct
reviewer role (correctness/edge-cases, architecture, security, performance, reproduction),
not a dozen parallel agents. Budget ~5 passes for Critical work and ~3 for Medium. The
cross-lens rigor comes from role-switching with fresh context, not from agent count — more
independent lenses catch more, regardless of how many run at once. Tag each finding with a
principle code and look for cross-lens convergence. Compose review depth by magnitude:
trivial = none, small = correctness only, medium = ~3 passes, large/critical = ~5 passes.

### P4.6a — Coordinate the lenses: tag findings, detect convergence, hide author context

P4.6 says to use multiple lenses; this is how to *coordinate* them so the output is high-signal rather
than a pile of opinions.

**Tag every finding to a principle, and treat independent convergence as the strongest signal.** Each
finding from each lens is tagged to one of a fixed, shared set of principles (the ten in Domain 10 are
a natural set). When several independent lenses flag the *same* principle on the same artifact, that
convergence is the highest-confidence signal you have — it means the issue is structural, not stylistic.
A synthesis step groups findings by principle and surfaces the convergent ones first. Without tagging,
reviews are opaque suggestion-lists that feel authoritative but can't be reconciled or ranked.

**Hide the author's reasoning from the reviewer.** A reviewer must see only the artifact and the lens
to apply — not the chain of reasoning that produced it. Authors have already convinced themselves their
design is right; a reviewer who inherits that reasoning pattern-matches to it instead of evaluating
cold, and the reasoning errors the author can't see survive. Fresh context is what catches them.

**Portability note.** On a single tier, the sequential fresh-context passes of P4.6 already give you
independence — preserve it by constructing each pass's prompt with only the artifact, the assigned
lens, and the required tagging format; never quote a prior pass's findings into a later pass (that
manufactures groupthink). Record findings in a structured form (one row per finding: lens, principle
tag, description) and, after all passes, group by principle and elevate any principle flagged by
multiple independent passes. The vendor-diversity version (different model vendors for different blind
spots) is unavailable on one tier — distinct lenses with fresh context are the substitute.

---

## P4.7 — The self-validation loop before any high-stakes claim

**Principle.** Before asserting an architectural decision is correct, a blocker is real,
or "we can proceed," run five internal loops: **state** the claim explicitly →
**steel-man** the strongest opposite position → **prove** with deterministic evidence (run
code/queries, don't assume) → **measure** the blast radius if you're wrong → **score** your
confidence, and only proceed past a high bar (e.g. 90%+) for high-magnitude claims. If any
loop fails, do not make the claim.

**Why.** Unvalidated claims compound into wrong decisions. A model or human can misread a
codebase, miss a dependency, and rationalize a guess into a fact. The five loops apply the
discipline of code iteration (write→test→measure→ship) to *decisions*, and the confidence
score prevents false certainty on the calls that matter most.

**DuloCore mechanism.** A documented Self-Validation Loop protocol; an advisory detector
that flags unvalidated high-magnitude claims.

**Portability note.** Keep the five-step checklist in context and run it before submitting
any high-stakes claim. If step 3 (prove with evidence) answers "no" or step 5 (confidence)
scores below your bar, stop and investigate further before you assert anything. Tie this
directly to P4.2 — the "prove" step *is* verify-on-disk.

---

## P4.8 — Tests are the speed limit, and existence-only tests don't count

**Principle.** Tests don't slow you down; they set the speed at which you can confidently
change code later. Every new module/function ships with tests in the same change, and every
test asserts on *behavior* — inputs→outputs, side effects, error paths. A test that only
asserts "the thing exists / is not null" does not count, and mocking the very logic under
test does not count.

**Why.** Without real tests, the next agent to touch the code is afraid to refactor it,
and fear breeds duplication, fragile paths, and accumulating debt. Tests make code
*permeable* — safe to improve — and they document intended behavior in a way comments can't.
Existence-only tests give false coverage that hides exactly the bugs tests are meant to
catch.

**DuloCore mechanism.** A TDD protocol with blocking rules (no existence-only tests, no
mocking core logic, ≥1 non-trivial assertion per test, every new tool ships a unit test); a
warn-on-untested-edit enforcer; a pre-merge harness that fails on missing/existence-only
tests.

**Portability note.** For each new function: write at least one test that exercises it
with real inputs and asserts on output behavior plus a side effect; add an error-path test;
commit tests with the code; run them before pushing. Test-first is ideal but not required —
tests must simply *be there, and be real,* before you call it done. Enforce the
"no existence-only" rule in CI where you can.

### P4.8a — Run regression tests in modes matched to each gate's budget

P4.8 makes tests real; this is how to run them so the gates stay fast enough to actually be run.

**Gate tests by cadence and budget, not by aspiration.** A single comprehensive suite is too slow to
run at a merge gate and too shallow to be the only nightly check. Define distinct subsets keyed to each
lifecycle gate: a fast pre-merge subset (unit + integration, no slow end-to-end), a medium post-deploy
smoke (health + critical paths), a comprehensive scheduled run (everything, including end-to-end and
browser tests), and optional feature-scoped suites. Each gate's budget is set by the latency it can
tolerate *before people stop running it* — not by the coverage it could theoretically reach.

**Why this is its own principle.** When a pre-merge gate takes many minutes, it silently decays from a
blocker into a suggestion — nobody disables it, they just start merging without it "just this once."
Tailoring each gate to a tight budget keeps it cheap enough to enforce; the coverage gap between a fast
gate and the comprehensive run is expected and is closed by the later gate, which is cheaper than making
every gate comprehensive. Put teeth where they're affordable: a post-deploy smoke that triggers
rollback catches what a skipped pre-merge missed.

**DuloCore mechanism.** A single regression runner with modes (pre-merge ~30s, post-deploy ~60s,
nightly ~minutes, feature-scoped), each wired into the matching gate — pre-merge blocks the merge,
post-deploy gates go-live with auto-rollback, nightly runs on a timer off the critical path.

**Portability note.** Keep a small test-config listing the subset for each gate (pre-merge, post-deploy,
nightly, feature) and a lightweight runner that invokes your test tool with the right markers/paths per
mode. Set an explicit budget per gate, design each subset to fit its budget while hitting that gate's
most critical failure modes, and document what each gate intentionally skips and which later gate covers
it. Wire exit codes into your workflow: a failing pre-merge subset blocks the merge; a failing
post-deploy smoke triggers rollback.
