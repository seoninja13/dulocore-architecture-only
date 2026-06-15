# 00 — Foundational Framing

The meta-principles. These don't govern any single mechanism; they govern how you
hold the whole system in your head, and how you keep many agents pointed the same
way. Get these wrong and every downstream decision inherits the error.

---

## P0.1 — Hold one coherent project frame across all agents

**Principle.** A single authoritative theory of *what is being built and why*
must be stated explicitly and held stable across every agent, reviewer, and
session. When a piece of work assumes a framing the project has rejected,
reviewers must catch it **before** it propagates. The frame is the first
fact-check gate, and it applies even to work from your most senior agents.

**Why.** Misaligned framing is the most expensive bug there is, because it
corrupts everything downstream of it and it is invisible — the code can be clean,
the tests can pass, and the whole effort can still be aimed at the wrong target.
In DuloCore, a wrong "engine-vs-consumer" lens was applied to a memory-system
design; six reviewers carried it unchallenged; the human caught it; the rescope
collapsed the work from ~39 tasks to ~9 because most of the tasks existed only to
serve the wrong frame.

**DuloCore mechanism.** A `MANDATORY — FOUNDATIONAL` section at the top of
CLAUDE.md states the frame ("100% engine infrastructure, no consumer
transition"); a memory note records the incident; reviewers are instructed to
flag framing mismatches.

**Portability note.** At session start, state the project frame in one or two
sentences and put it where every agent reads it first (top of the system prompt,
a `FRAME.md`, the project README). During any architectural review, make one of
the review questions: *"Does this work assume a framing we have explicitly
rejected?"* If yes, block or redirect before anything else is evaluated. Framing
coherence is not a style preference — it is the first gate.

---

## P0.2 — Separate the timeless principle from the mechanism

**Principle.** Every rule has two parts: the durable idea (which survives
re-implementation) and the mechanism that currently enforces it (which is an
implementation detail). State principles so they survive a change of mechanism.
"We hold coherence across concurrent agents" is a principle; "we use the director
system" is a mechanism.

**Why.** A principle welded to its mechanism cannot be ported. If your knowledge
base says "use a PreToolUse hook to block X," an environment without hooks cannot
apply the lesson. If it says "X must be impossible to do by accident," every
environment can find its own way to honor it. This entire library exists because
DuloCore's lessons were re-stated as principles instead of mechanisms.

**DuloCore mechanism.** A documentation pyramid: Architecture docs name the
timeless *what/why*; Protocol docs name the mechanism-bound *how*. The two are
kept in separate files precisely so the first can outlive the second.

**Portability note.** When you extract or write down any lesson, apply the test:
*"Would this still be true if I changed how I execute it?"* If yes, you have a
principle — write it as one. If it only holds "as long as we keep tool X," you've
written down a mechanism; rephrase it as the guarantee the mechanism provides.

---

## P0.3 — Reliability, scalability, and coherence are forever-concerns

**Principle.** The infrastructure that makes a multi-agent system *trustworthy* —
verification, coordination, drift detection, memory — is never "done." It is not
scaffolding to be removed once the product ships; it is the product's foundation.
Treat investment in reliability/coherence as permanent, not as a phase that ends.

**Why.** Systems designed as temporary scaffolding get throwaway code, deferred
hardening, and "we'll fix it after launch" debt that never gets paid. Framing the
coordination layer as permanent infrastructure changes how you build it: you
build it to last, you test it, you document it.

**DuloCore mechanism.** The "100% engine infrastructure / engine work is
forever-work / no scope cap on engine investment" framing in CLAUDE.md.

**Portability note.** When weighing whether to invest in a reliability or
coordination capability, do **not** ask "does the end user touch this?" Ask "does
this make the system more reliable or reduce coordination overhead?" If yes, it's
in scope — permanently. Carry this framing into your prompts so agents don't
quietly deprioritize foundational work as "not customer-facing."
