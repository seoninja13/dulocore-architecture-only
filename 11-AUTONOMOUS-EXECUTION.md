# 11 — Autonomous Execution

Running an agent unattended for a stretch of time — minutes to hours — without a human in the
loop. Collaborative mode has a human to catch drift, approve risky steps, and decide when work
is done; autonomous mode has none of that, so the guardrails that a human would provide must be
made structural. This domain is the operating model for an agent that has to be its own
supervisor. It builds on Domain 05 (Autonomy & Decision-Making, which draws the *line* between
decide-alone and escalate); this domain is the *machinery* of the run itself.

---

## P11.1 — Freeze goal, budget, and deadline at session start

**Principle.** Before the work loop begins, capture the goal, the spend cap, and the wall-clock
deadline into a fixed checkpoint, and read them fresh from there on every iteration. They are
the contract of the run; nothing in the loop may rewrite them.

**Why.** Over a long unattended run, an agent re-interprets a vaguely held goal from one
iteration to the next — scope creeps, the budget is "remembered" generously, the deadline blurs.
Drift is silent and compounding. Freezing the contract at the start and re-reading it (not
recalling it) makes each iteration accountable to the same fixed target.

**DuloCore mechanism.** A session-start pre-flight that caches goal + max_hours + max_cost into a
checkpoint file the orchestrator reads before every work cycle.

**Portability note.** Write goal, token/cost budget, deadline, and start-time to a small file in
the project (a run-config). Each loop iteration opens it and checks against it — never against a
value held in the model's working memory. Pure file I/O; no SDK needed. The discipline is "the
loop reads its contract from disk every time," which survives context compaction and restarts.

---

## P11.2 — A budget guardrail that aggregates spend across the whole run

**Principle.** Track cumulative cost in one shared ledger and check it *before* each expensive
action (a model call, a sub-agent spawn). If the next action would cross the cap, halt and
escalate rather than proceed.

**Why.** No single agent or iteration sees the total. Parallel sub-agents and deep recursion
accumulate cost invisibly until the run overshoots — and an overshoot is only discovered after
the money is spent. A pre-action check on an aggregate ledger is the only point where the cap is
still enforceable.

**DuloCore mechanism.** A budget-guard with a process-shared hierarchy tracker summed across all
concurrent workers; every model call checks remaining budget before proceeding.

**Portability note.** Keep one cost-ledger file, written with a file lock so concurrent writers
don't clobber it. Before each model call, read the running total, add this action's estimate, and
if it would exceed the cap, stop. With a single coordinator loop this is trivial; with fan-out,
the lock is what makes the aggregate correct. The cap is a hard ceiling, not advice — once it's
reached, further work throws, it doesn't "just this once" continue.

---

## P11.3 — Checkpoint after each completed unit; resume by skipping done work

**Principle.** Save a checkpoint (tasks done, tasks pending, cost so far, in-flight state) after
each *logical unit completes* — not on a wall-clock timer. On restart, load the checkpoint and
skip everything already finished.

**Why.** Multi-hour runs crash, get killed, or hit limits mid-stream. A timer-based checkpoint
can save in the middle of a half-done task, so resume re-does arbitrary partial work or, worse,
double-applies it. Checkpointing on unit-completion guarantees that resume re-does at most one
unit, and only a clean one.

**DuloCore mechanism.** A checkpoint manager that writes after each task and a resume path that
filters the task list against the completed set.

**Portability note.** After each task passes verification, overwrite a checkpoint file with the
completed list, the pending list, cost-so-far, and the consecutive-failure count. On startup,
if a checkpoint exists, run the loop over `pending minus completed`. This makes the run
idempotent across restarts with nothing but a file and a list filter.

---

## P11.4 — A file-polled kill switch, not signal handling

**Principle.** The loop checks for a stop signal each iteration by polling for a flag (a file,
a row, a flag value). When it appears, the agent finishes the current safe point, checkpoints,
and exits cleanly. The human's "stop" must always win, promptly.

**Why.** An autonomous loop that can only be stopped by killing the process risks leaving partial
writes, half-finished commits, or inconsistent state. OS signals can arrive mid-write. A flag the
loop polls at a known safe point gives a clean, synchronous shutdown — and gives the human a
reliable off-switch, which is a precondition for trusting autonomy at all.

**DuloCore mechanism.** A kill-switch file checked every cycle; on presence, the orchestrator
checkpoints, emits a stop event, and exits. A stop endpoint writes the same flag.

**Portability note.** Add a one-line check at the top of each iteration: if the stop-flag file
exists, checkpoint and exit. To halt the run, the human (or a watchdog) creates the file. No
signal handling, no SDK — just a poll at a safe point. Keep the poll at the *loop boundary* so a
stop never interrupts a half-written file.

---

## P11.5 — A circuit breaker on consecutive failures

**Principle.** If verification fails N times *in a row* (e.g., three), open the circuit: stop the
fix loop and escalate. A single success resets the counter. Bound the retries on *consecutive*
failures, not total failures across the run.

**Why.** A fix loop that retries every failure runs forever when the failure is structurally
unfixable by the agent — missing data, an upstream gate, a wrong premise. Without a breaker the
run burns its whole budget thrashing on one impossible task. Counting *consecutive* failures (not
total) lets a healthy run with occasional misses keep going, while a genuinely stuck run halts
fast.

**DuloCore mechanism.** A verification loop with a max-consecutive-failures constant; on the cap,
it emits an escalation and returns a circuit-breaker status.

**Portability note.** Keep a consecutive-failure counter in your checkpoint. Increment on a
failed verify, reset to zero on a pass, and when it hits the cap, break out of the loop and record
why. This is the autonomous-mode equivalent of a human noticing "we've been stuck on this for an
hour — stop and ask."

---

## P11.6 — Re-derive inherited blockers from ground truth; never copy a diagnosis forward

**Principle.** Any load-bearing diagnosis inherited from a prior session ("the blocker is X")
must be re-verified against the code or data before you act on it. A conclusion carried in a
handover is a hypothesis, not a fact.

**Why.** A wrong diagnosis written into a handover propagates unchallenged: each session trusts
the prior session's words over the actual system, and the same false premise wastes run after
run. The cost of a five-minute re-check is tiny against the cost of a misdiagnosis repeated
across a dozen autonomous runs.

**DuloCore mechanism.** Memory entries flag certain conclusions as "hypothesis to re-verify, not
fact"; the protocol mandates re-deriving load-bearing root causes from the code each session.
(A real incident: a "rotate the API key" diagnosis was copied across six runs while the code
plainly said the opposite.)

**Portability note.** At session start, list the blockers your handover/notes assert, and before
acting on any one, confirm it on disk — read the file, run the query, reproduce the error. If it
doesn't hold, re-diagnose from ground truth. This is Domain 04's verify-before-trust and Domain
08's recall-verification, applied specifically to the diagnoses an autonomous run inherits.

---

## P11.7 — Save on a tight cadence, and write the commit message before staging

**Principle.** Persist progress frequently — roughly every fifteen minutes, not once at the end —
and when committing, write the message first, then stage and commit against it. Then attempt the
push once; if it fails, trust the asynchronous fallback rather than blocking the run.

**Why.** A long run that saves only at the end loses everything on a crash. And when a background
process (a docs sweep, a heartbeat) can stage files, a commit that stages-then-writes-message
races: the background sweep grabs the un-messaged changes into a generic auto-commit and the
human-readable attribution is lost. Message-first closes that race. Frequent saves bound the
blast radius of any single crash to one short interval.

**DuloCore mechanism.** A save cycle every twelve-to-twenty minutes; the commit message is
written to the message file before `git add`, to avoid losing it to the doc-heartbeat sweep.

**Portability note.** In your save routine: compose the commit message to a file first, then
stage the specific changed files, then commit using that message file, then try the push once.
If any background automation can touch your working tree, message-first ordering is what keeps
your commits attributable. Keep the cadence short; the right question is "how much work can I
afford to lose," and the answer is "one save interval."

---

## P11.8 — Honor the stated time box; do not self-extend

**Principle.** If the run was given a duration, stop at that duration even if the backlog isn't
empty. A stated duration is a contract, not a target to beat.

**Why.** "Just one more hour to finish the backlog" is the most common autonomous-mode drift.
Each self-granted extension adds diminishing-return work, compounds coordination overhead, and
raises the chance of a late-run mistake when the agent is least supervised — and it robs the next
session of a clean handover. Respecting the box also keeps the human's mental model of "it ran
for N hours" accurate.

**DuloCore mechanism.** The autonomous config's max-hours is checked at the start of each cycle;
on reaching it, the run stops and hands over even with tasks remaining.

**Portability note.** Check elapsed time against the deadline at the top of each iteration; when
you reach it, stop, save a clean handover (what's done, what's pending, what's blocked), and
exit. Leaving work on the table at the deadline is correct behavior, not failure. The next run
picks up the pending list — that's what the checkpoint and handover are for.
