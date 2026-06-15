# 18 — Coordination & Parallel Work

How independent agents hand work to each other and how parallel agents work at the same time without
corrupting each other. Domain 01 covers *deciding* to parallelize and delegate; this domain covers
the *mechanics* that make parallel and asynchronous work safe — durable handoff, isolated workspaces,
explicit integration gates, and avoiding the silent clobber when two agents touch the same thing.

---

## P18.1 — Hand work off through a durable channel, not a synchronous call

**Principle.** Decoupled agents pass work via a persistent, ordered message channel — each message a
durable record with an id, type, payload, owner, and status — rather than calling each other
directly. The channel survives restarts; the handoff is the record.

**Why.** A direct synchronous call couples the caller's fate to the callee's: if one hangs, the other
blocks, and a crash loses in-flight work with no trace. A durable message channel decouples them,
can be replayed and audited, and means a restarted agent can pick up handed-off work that a live call
would have dropped.

**DuloCore mechanism.** An event bus routes all state changes through a durable workflow engine;
session hooks fire events that workflow functions consume durably.

**Portability note.** Implement the channel as an append-only message log or a small queue table that
the next agent reads on a cadence. Each message carries an id (for idempotency), a type, a payload,
the owner, and a status you advance as it's processed. A background reader polling every few seconds
gives the same decoupling with no SDK — a file-based queue is enough.

---

## P18.2 — Make handoff reliable with a fallback channel and a retry sweep

**Principle.** When primary delivery of a message fails, write it to a durable fallback store, and run
a background sweep that retries from there with backoff until it succeeds or is exhausted. No message
is lost to a single transient failure.

**Why.** A momentary network blip or a restart can silently drop a message — the coordinator believes
work was assigned, but the agent never got it, and the task simply never happens. A fallback store
plus a retry sweep guarantees eventual delivery and turns silent loss into at-worst-delayed delivery
with a logged trail.

**DuloCore mechanism.** A delivery client that retries, then on failure writes to a fallback table and
log, drained by a background retry daemon that re-sends with a bounded attempt count.

**Portability note.** On a failed send, write the message to a retry store (id, payload, attempt
count, next-retry time). Run a periodic job — cron, timer, or a loop — that picks up due entries,
re-sends, and advances the attempt count with backoff. After a max attempt count, mark it failed and
log it with enough context to investigate. This is "write it somewhere durable, then keep trying."

---

## P18.3 — Check ownership before assigning work; never double-assign

**Principle.** Before handing a unit of work to an agent, check whether it's already owned; if it is,
don't offer it again. Claiming work is an atomic operation so two coordinators can't both grant the
same task.

**Why.** Without a pre-assignment ownership check, two coordinators can offer the same task to two
agents; both run it, doing duplicate work and racing on shared resources. An ownership check plus an
atomic claim ensures each unit has exactly one owner at a time.

**DuloCore mechanism.** An ownership check against the task-state store before an offer event is fired;
only unowned tasks proceed.

**Portability note.** Before offering work, query its current owner; skip if already claimed. To
claim, use an atomic operation — a conditional update, a transaction, or a compare-and-swap on a
file — so concurrent claimers serialize and only one wins. The pattern is check-then-atomically-claim,
never check-then-assume.

---

## P18.4 — Isolate parallel work in separate workspaces; integrate only at an explicit gate

**Principle.** Each parallel agent works in its own isolated workspace — a branch, a worktree, a
separate directory — never sharing a live working area. Work rejoins only at a designated integration
gate that checks for conflicts before merging.

**Why.** Two agents writing the same shared workspace at once corrupt each other's output and make
shared state non-deterministic. Isolation removes the contention entirely; an explicit integration
gate is where conflicts are detected and resolved on purpose, rather than ad-hoc mid-flight. Long-lived
coordinators can hold persistent workspaces; short-lived workers should use ephemeral ones destroyed
after use.

**DuloCore mechanism.** Persistent per-coordinator branches and ephemeral per-worker worktrees, merged
through an idempotent pipeline (fetch, dry-run, merge, persist, notify) serialized by a lock so merges
never overlap.

**Portability note.** Give each parallel unit its own branch or working copy. Before merging at the
gate, run a dry-run conflict check; only merge if it's clean. Serialize the merges themselves (a lock)
so two integrations don't interleave. Destroy ephemeral workspaces after integration. The gate is the
single, controlled place where parallel streams become one.

---

## P18.5 — Group work that touches the same thing before dispatching in parallel

**Principle.** Before fanning work out, identify which units will touch the same file or resource and
group those together under one agent; send only genuinely non-overlapping units to parallel workers.

**Why.** Two isolated parallel agents that both edit the same file will conflict at the integration
gate — and worse, a later-merged branch can silently revert the earlier one's change, so a fix
disappears with no error. Pre-grouping by shared resource removes the conflict before it's created,
rather than paying to resolve it (or missing it) at merge.

**DuloCore mechanism.** A pre-dispatch analysis that groups sub-tasks by the files/resources they
touch, routing overlapping ones to the same worker or branch.

**Portability note.** At decomposition time, scan which sub-tasks modify overlapping resources — even
a simple list of target files per task is enough. Route conflicting sub-tasks to a single worker (or
run them sequentially); send only disjoint sub-tasks to parallel workers. The cheap analysis up front
prevents the expensive — and sometimes silent — conflict later.

---

## P18.6 — Drive state through immutable events, not shared mutable state

**Principle.** Agents don't mutate shared state directly. They append immutable events; a serial
processor folds those events into a derived state store that is the single source of truth. Agents
read the derived state, never each other's in-memory state.

**Why.** Directly shared mutable state goes inconsistent under concurrent writers — two agents read
stale values, decide on old data, and diverge, with the change history invisible. An event log plus a
derived state store makes every change ordered, auditable, and reconstructable, and makes concurrency
safe because the only writer to state is the serial processor.

**DuloCore mechanism.** State lives in a state store updated only by workflow functions that consume an
ordered event stream; agents fire events and read state, never mutating it directly.

**Portability note.** Have agents append events to a log; a single processor reads the log in order and
updates a derived state table. Agents read only the derived table. Make each event idempotent so
re-processing a duplicate is harmless, and you get eventual consistency that survives a mid-task crash
because the log is complete and state can be rebuilt from it.

---

## P18.7 — Make long operations resumable as durable, idempotent steps

**Principle.** Decompose a long-running operation into named steps; record which steps have completed;
on a crash, resume from the next incomplete step rather than restarting from the beginning. Each step
is idempotent.

**Why.** A long operation that crashes partway and restarts from scratch wastes work and can
double-apply side effects — re-scraping, re-notifying, re-charging. Durable named steps mean a crash
costs at most the in-flight step, and idempotency means even re-running a step is safe.

**DuloCore mechanism.** Workflow functions composed of durable named steps; completed steps are
recorded and skipped on replay, so a crash resumes from the last incomplete step.

**Portability note.** Model the operation as a small state machine: store the current step index and
the set of completed steps. On startup, resume from the first incomplete step. Make each step
idempotent — guard side effects so re-execution doesn't duplicate them. This is the operation-level
counterpart to Domain 11's checkpoint-and-resume.
