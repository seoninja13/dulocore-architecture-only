# 01 — Orchestration & Delegation

How work is distributed across a hierarchy of agents so the system scales instead
of bottlenecking on one over-loaded agent.

---

## P1.1 — Orchestrators never do the work themselves

**Principle.** Agents high in the hierarchy orchestrate; agents low in the
hierarchy execute. A tier's permission to *do work directly* is the inverse of
its responsibility to *coordinate*. The top orchestrator does zero direct
execution — it decomposes, delegates, and synthesizes.

**Why.** An orchestrator that also reads files, edits code, and runs greps
consumes its own budget and attention on execution, loses the capacity to
multiplex across parallel sub-agents, and silently degrades into a single-threaded
worker that merely *labels* itself an orchestrator. The system stops scaling the
moment its coordinator starts doing chores.

**DuloCore mechanism.** Per-tier direct-call budgets (L0 = 0, L1 = 1, L2 = 2,
workers unlimited), enforced by a PreToolUse hook that blocks over-budget calls.

**Portability note.** State the tier and its budget as an explicit number in *every*
system prompt — *"You are an ORCHESTRATOR. Your direct-tool-call budget is 0. Delegate
all reads, edits, and searches to sub-agents."* — not as sentiment ("delegate when you
can"). Without a hook to enforce it, do a post-generation check: after the orchestrator's
turn, count the direct tool calls it actually made and compare that count to the stated
budget. If the count exceeds the budget, re-prompt the same model with the overage made
explicit (*"you made 3 direct calls; your budget is 0 — re-do this turn, delegating those
3 calls to sub-agents"*) and require it to move the excess work to sub-agents before any
further progress. A single capable model follows an explicit, repeated,
consequence-explained numeric budget reliably.

---

## P1.2 — Fixed tier hierarchy, no tier-skipping

**Principle.** Agents operate in a fixed hierarchy — Supervisor → Director →
Manager → Worker — and each tier delegates to exactly the tier below it, never
skipping. A Director does not spawn Workers directly; it spawns a Manager, which
spawns Workers.

**Why.** Skipping a tier removes the synthesis-and-validation layer that the
middle tier provides. If a Director spawns Workers directly, no one is positioned
to validate partial results, retry a failed worker, or catch a worker that has
gone off-course before *all* workers finish. You lose the ability to course-correct
mid-flight and can only observe global success or failure at the end.

**DuloCore mechanism.** A 4-tier ATOMIC-S hierarchy with per-tier roles and model
assignments; tier transitions enforced by hook.

**Portability note.** Define each tier's role in its prompt and the consequence of
skipping (loss of synthesis, no retry point, silo risk). With a single model product,
the "tiers" are not separate models — they are LOGICAL ROLES defined in the prompt and
tracked in lightweight coordination state (who spawned whom, and which tier each
sub-agent occupies). You simulate the hierarchy by injecting the role plus its limits
into each sub-agent's prompt, then validating the spawn relationships after the fact —
e.g. detecting a Director that tried to spawn a Director, or a tier that was skipped.
When a single domain is small, the hierarchy can collapse to three tiers (Director →
Manager → Worker) — the *transition rules* stay the same even when a tier is dormant.

---

## P1.3 — Parallel by default; sequential requires a justified dependency

**Principle.** When two or more operations are independent, dispatch them together
in a single coordination round. Sequential dispatch is reserved for genuine
dependencies — where one task's output is another's input — and must be justified.
Parallel is the assumption; sequential is the exception.

**Why.** Sequentially running independent work multiplies wall-clock time for zero
quality gain. Worse, agents drift toward sequential "to be safe" or "to see the
first result," producing a system that *looks* distributed but *executes* linearly.

**DuloCore mechanism.** A cross-message parallel enforcer hook blocks
independent Task calls that are issued sequentially; an explicit
`parallel_independent=False` flag permits genuine dependency chains.

**Portability note.** Instruct agents to batch all independent calls into one
message. Make dependencies *declare themselves*: a sub-task may run sequentially
only if it names the prior task it depends on and why. Without a hook, enforce via
post-generation inspection: examine the dispatch that was just issued, detect tasks
that are independent (none names another as a dependency) yet were dispatched one
after another, surface the wasted wall-clock cost ("A took 3s, B took 3s
sequentially = 6s; parallel would be 3s"), and require the agent to re-batch them
into a single parallel dispatch before proceeding. Capable models internalize the
lesson quickly when the waste is made concrete.

---

## P1.4 — One responsibility per agent (and per task)

**Principle.** Each agent owns exactly one domain; each task is a single
indivisible responsibility — one verb, one object. "Audit the SDK **and** write a
test suite" is two tasks. Cross-domain features route to a coordinator who fans out
to multiple single-domain agents, never to one agent trying to hold everything.

**Why.** Multi-responsibility agents balloon their own prompts, scatter their
reasoning, and strand half-finished work when the first responsibility fails. They
also create ownership ambiguity: when "auth" silently grows to include
"permissions," "roles," and "audit logging," no one knows who owns what, and
cross-domain dependencies hide.

**DuloCore mechanism.** Per-domain Directors (Auth, Database, Frontend, API…); a
single-responsibility rule for atomic tasks; a token budget per worker that
naturally caps task size.

**Portability note.** Maintain a domain registry. Route incoming work to a domain
by keyword/semantic match (a capable model does this reliably). Give each domain
its own accumulating context. Enforce the boundary: an agent for domain X cannot
edit domain Y's files — a cross-domain change spawns agents in both domains and
synthesizes. For tasks, require the breakdown into "one verb, one object" units
before any are dispatched.

---

## P1.5 — Mandatory delegation prevents single points of failure

**Principle.** No single agent, at any tier, executes an entire complex solution
alone. If a task is large enough to need orchestration, the act of delegating it
forces decomposition, distributes the knowledge, and removes the "one agent who
understands everything" bottleneck.

**Why.** An agent that does everything for a feature becomes the gatekeeper and the
single point of knowledge. If it fails or is removed mid-flight, the feature is
stranded. Distributed ownership lets the system continue when any one agent dies.

**DuloCore mechanism.** Hook-enforced direct-call budgets at L0/L1/L2; workers are
created per atomic task, so no single worker owns a whole feature.

**Portability note.** Encode delegation as a precondition: *"Before writing any
code for a non-trivial task, break it into sub-goals and assign each to a
sub-agent."* Watch for the smell — a single response that is very long and spans
multiple topics is usually an agent doing work it should have delegated; split it.
