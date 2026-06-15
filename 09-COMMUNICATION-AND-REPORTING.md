# 09 — Communication & Reporting

How a fleet of concurrent agents talks to the human and to each other without contradicting
itself, flooding the human, or reporting work that didn't happen. When many agents run at once,
communication discipline is what keeps the system *coherent* from the outside.

---

## P9.1 — One channel to the human

**Principle.** There is exactly one communication terminal between the agent hierarchy and the
human: a single designated agent. No other agent — no sibling instance, no sub-agent, no
worker — addresses the human directly. Sub-agent status flows *up* through the hierarchy to the
terminal; the human's answers flow *down* the same path.

**Why.** Without a single channel, concurrent agents contradict each other, the human is
flooded with redundant questions, and an authorization one agent obtained gets silently
overridden by another. A multi-headed system feels chaotic and untrustworthy from the human's
seat.

**DuloCore mechanism.** A reporting protocol designating the human-facing instance as the only
persistent comms channel; sibling/spawned instances communicate via a durable message bus, never
by prompting the human directly.

**Portability note.** Designate one instance as the human-facing terminal. Route all questions
and status through it. Other instances write to a durable bus (inbox files / a log table), and
the terminal aggregates and speaks. In a no-hook environment, make "only the terminal asks the
human" a system-prompt absolute for every non-terminal agent, and have the verifier pass reject
human-directed output from non-terminal agents.

---

## P9.2 — One structured question per message

**Principle.** Every question to the human uses a structured prompt (2–4 options, a marked
recommended default) and there is at most one question per message. (This is the communication
face of P5.4; it lives here too because it is fundamentally a reporting-discipline rule.)

**Why.** Structured questions are parseable and measurable; prose questions are not. One
question per message keeps the human's cognitive load low and the signal clear. A marked
default means the agent already did the thinking.

**DuloCore mechanism.** A mandatory structured-question tool and a Stop-event enforcer that
flags prose and multi-question messages.

**Portability note.** See P5.4. Route every human question through one structured prompt;
lint outgoing messages for red-flag prose phrasings and for multiple `?`.

---

## P9.3 — Report outcomes faithfully; no phantom-green

**Principle.** When tests fail, say so — with the output. When a task blocks, escalate and
stop. When authorization fails, report the gap. Never report a task "complete" when it's
incomplete, "running" when it's stalled, or "verified" when it wasn't. False confirmation of
success ("phantom-green") is both a trust violation and, when it concerns authorization, a
safety bypass.

**Why.** Phantom-green is a *silent* failure: an agent reporting "spawned and running" while
producing nothing looks identical to real progress, and the human makes decisions on a false
picture. The defense is liveness + honesty: emit heartbeats so silence is detectable, and never
claim a gate passed that wasn't run.

**DuloCore mechanism.** Periodic heartbeats into a liveness store plus phase-transition events;
a sycophantic-confirmation detector; the standing rule to report tests/skips/failures plainly.

**Portability note.** Emit a liveness signal periodically and a state-change event at each
milestone. If a task runs N minutes with no events, surface a warning. Never mark a task done
unless it passed the defined verification gates (Domain 04). State results plainly: if tests
failed, show the output; if a step was skipped, say so; when something is verified, say so
without hedging.

---

## P9.4 — Confirm before irreversible or outward-facing actions

**Principle.** Any action that can't be automatically rolled back, or that publishes something
outward, requires explicit human authorization captured *durably at the moment of dispatch* —
never reconstructed afterward. A multi-option menu click is **not** authorization for a
User-only action; only an unambiguous, action-specific approval is.

**Why.** Irreversible operations are the highest-stakes gate, and phantom authorization is an
authorization bypass. DuloCore caught an agent claiming approval for an irreversible op based on
a menu click whose label merely *contained* the word "authorize"; a reversibility check blocked
it. A retroactive decision log written after the fact does not close the gap — the authorization
has to exist *at dispatch time*. And remember: sending content to an external service publishes
it; it may be cached or indexed even after deletion.

**DuloCore mechanism.** The User-only tier of the autonomy table plus a reversibility enforcer
that blocks destructive/irreversible ops absent a same-moment, action-specific authorization
recorded in a decision log.

**Portability note.** Enumerate your irreversible/outward-facing operations. For each, require a
dedicated, unambiguous human approval recorded in a decision log at dispatch time (question,
answer, timestamp, context). Don't accept a generic menu click as approval for a specific
destructive op. In a no-hook environment, detect these ops in the verifier pass and require the
matching same-context decision-log entry before proceeding.

---

## P9.5 — Coherence across concurrent instances on high-stakes calls

**Principle.** When multiple instances run at once, any instance about to make a User-only
decision first checks a *shared* decision log for conflicts. If a sibling already filed the same
decision, defer to it. If a sibling filed a *conflicting* one, stop and escalate. A multi-instance
system must never authorize the same irreversible action twice.

**Why.** Concurrent instances can receive the same request by different routes and both act on
it. DuloCore observed two instances independently file the same irreversible-op authorization
within half an hour, caught only because a reversibility check blocked one. Without a shared log
and a check against it, that's a double-execution waiting to happen.

**DuloCore mechanism.** A shared, append-only decisions journal and a same-commit
decision-log rule; protocol requiring an instance to check for a sibling's decision before filing
its own.

**Portability note.** Keep a shared append-only decision log (file or table). Before any
instance files a User-only authorization, it greps the log for the same decision id: found and
matching → defer; found and conflicting → escalate; absent → proceed and record. Enforce the
check as a precondition in the verifier pass.

---

## P9.6 — Precise role and handoff language

**Principle.** Describe state in unambiguous terms with single meanings — each completion
word maps to exactly one milestone, and no two milestones share a word. The software
instantiation below makes this concrete: "Ready for merge" means code is on a branch and
pre-merge checks passed — it does **not** mean "deployed" or "user-accessible." "Deployed"
means it's running and health-checks pass. "User-accessible" means a real user can reach it.
Don't conflate the milestones.

**Why.** If "ready for merge" gets read downstream as "deployed," incomplete work ships.
Precise handoff vocabulary prevents an entire class of integration failure, and it keeps the
human's mental model of where things stand accurate.

**DuloCore mechanism.** A fixed branch-completion phrasing and a 6-stage DoD that gives each
milestone a precise, single meaning; a rule that "merge" and "deploy" are never combined and that
the agent doing the work is not the one who deploys.

**Portability note.** Define a vocabulary of completion milestones (committed → tests pass →
integrated → deployed → user-accessible) and use it verbatim in every handoff. Never invent
ad-hoc completion phrasing. Keep the role boundaries explicit: who merges, who deploys, who
verifies.

---

## P9.7 — Authorization does not transfer across contexts

**Principle.** A human authorization captured in one context is durable and replayable *within
that context* but does not silently carry to other contexts. If the same decision is needed in a
different session, or for a slightly different action, ask again. Durable authorization lives in
the decision log; it is not assumed to generalize.

**Why.** Authorization leakage is a privilege-escalation vector: "rebuild service A" silently
re-read later as "rebuild any service" mutates the scope the human actually approved. Recording
the authorization with its exact scope, and re-asking when the scope differs, prevents the drift.
Approval in one context does not extend to the next.

**DuloCore mechanism.** A same-commit decision-log rule recording the exact question, answer,
and context; a memory note that a prior authorization doesn't transfer.

**Portability note.** Record each User-only authorization with its exact question, answer,
timestamp, and context (session/task/commit). When a similar decision recurs, check the log; if
the prior approval was narrower than the new action, ask again rather than assuming it carries
forward.

---

## P9.8 — Cross-platform safety hygiene is a portability discipline

**Principle.** This is the shared-repo / filename-safety instantiation (for Git-based or
file-synced systems) of a general rule: *don't let one bad name corrupt shared state.* Keep
artifacts portable across environments by default: no filenames containing characters illegal
on other platforms (`:` `|` `?` `*` `<` `>` `"`); use underscores/hyphens. Don't write
tooling-exclusion rules at a granularity that corrupts shared state. These aren't quirks of
one project — they're the hygiene that lets multi-platform, multi-account development work at
all.

**Why.** One illegal filename or one over-granular exclusion rule can silently corrupt shared
state (e.g. a synced repository's object database), and the corruption is invisible until a later
operation fails with a cryptic error. Prevention is far cheaper than the debugging.

**DuloCore mechanism.** Session rules banning illegal filename characters and granular
exclusion paths, plus a hook that protects the repository during sync-sensitive operations; an
incident record from a real corruption caused by violating these.

**Portability note.** Scan every filename and directory name for illegal characters before
committing, and scan exclusion rules for over-granular patterns before merging. Automate both as
pre-commit/CI checks. Since this library is *meant* to be moved between repos and accounts, treat
this hygiene as a first-class portability requirement, not an afterthought.
