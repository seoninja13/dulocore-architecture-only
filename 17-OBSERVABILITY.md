# 17 — Observability

How an agentic system can see what its agents are doing — especially concurrent sub-agents — without
blocking the work and without drowning in noise. An orchestrator that fans out work needs live
visibility into its children, a durable record of what happened, and a way to consume that record on
restart without re-processing or losing events. This domain is the supervisory counterpart to Domain
01 (delegation) and Domain 11 (autonomous execution): you cannot trust autonomy you cannot observe.

---

## P17.1 — Emit a consistent, queryable event schema

**Principle.** Every agent emits events in one canonical shape — timestamp, event type from a fixed
vocabulary, agent id, session id, and a free-form metadata field — written to an append-only log.
Consistency at write time is what makes the log queryable at read time.

**Why.** When agents log in ad-hoc formats — some with timestamps, some without, some naming the
agent, some not — the result is a "query desert": you can't filter, correlate, or reconstruct what
happened. A fixed schema with a named-event vocabulary turns a pile of lines into something you can
actually answer questions against.

**DuloCore mechanism.** An agent-events store and schema-versioned audit streams with a fixed field
set and a small named-event vocabulary (spawn, running, complete, error, heartbeat, resource-alert).

**Portability note.** Define the event schema once and write every event as one line of structured
text (JSON-per-line) to an append-only log:

| Field | Meaning |
|---|---|
| timestamp | sortable time the event occurred |
| event_type | one of a fixed vocabulary (spawn / running / complete / error / heartbeat / alert) |
| agent_id | stable id of the emitting agent |
| session_id | the run/session the agent belongs to |
| message | optional human-readable description |
| metadata | optional structured extra data |

Put a schema-version marker in the log header so a reader can detect and skip incompatible formats.
No SDK needed — it's a discipline about what every write looks like.

---

## P17.2 — Track live sub-agent status with one upserted row per agent, scoped to the parent

**Principle.** Keep current status in a small table with a single row *per agent* that you overwrite
on each update (not an ever-growing append log), and filter it to the querying orchestrator's own
children. Status answers "what is each of my agents doing right now," cheaply and boundedly.

**Why.** An append-only status log grows without limit — a thousand agents times a hundred updates is
a hundred thousand rows to scan just to see current state. One overwritten row per agent caps the
size at the number of agents. And without scoping to the parent session, an orchestrator sees status
from every concurrent run, producing a noisy, wrong picture. Bounded plus scoped is what makes live
status usable.

**DuloCore mechanism.** A status table keyed for upsert per agent, filtered by a parent-session
sentinel, with lightweight per-agent identity files so a child can report status without inheriting
parent context.

**Portability note.** Keep a small status store (a table or a directory of one-file-per-agent) with
fields: agent id, parent session id, agent type, status, a short activity message, and last-updated
time. Overwrite the agent's row on each update rather than appending. Query only rows whose parent
session matches yours, and ignore rows older than a staleness window. If a child runs in an isolated
context that doesn't inherit the parent's identity, have it write a tiny identity file at spawn so
its status can be attributed correctly.

---

## P17.3 — Throttle routine status, but never throttle boundary events

**Principle.** Rate-limit the frequent "still working" updates so they don't storm the status store,
but always write the rare boundary events — started, completed, failed — immediately and
unthrottled.

**Why.** A fast agent touching ten files in a few seconds can fire ten status updates that contend on
the store and slow the orchestrator's own reads. Throttling the routine updates fixes that. But
boundary events are one-time and load-bearing: miss a "completed" or "failed" and you're left with a
phantom or zombie agent in your view. So the throttle must have an explicit bypass for them.

**DuloCore mechanism.** A per-agent throttle sentinel checked before routine "working" writes, bypassed
for start and terminal events.

**Portability note.** Before writing a routine status update, check a small per-agent throttle marker
(a timestamp); if it's newer than your throttle window, skip the write. For started / completed /
failed, always write and refresh the marker. The rule is simple: cheap frequent signal is
sampled, rare important signal is never dropped.

---

## P17.4 — Consume append-only streams through a durable, rotation-tolerant cursor

**Principle.** When a reader consumes an append-only event log, it records its read position in a
durable cursor and resumes from there — so it never re-processes events it already handled, never
silently skips events, and survives the log being rotated.

**Why.** Without a durable cursor, a reader that restarts after a crash either replays from the start
(duplicate processing, state thrashing) or jumps to the end (silent data loss). Either way the
orchestrator can't tell "the agent finished" from "we lost the finish event." A cursor that commits
its position, validates the schema, and detects rotation is what makes stream consumption reliable
across restarts.

**DuloCore mechanism.** A cursor with commit semantics, first-row schema validation, and rotation
detection via file-identity and size tracking, with throttled cursor writes.

**Portability note.** Store the read position (a byte offset or record count) in a small sidecar file
next to the log. On start, seek to it and process only newer records, committing the new position as
you go. Detect rotation by watching for the log shrinking or changing identity, and re-validate the
header's schema version when it does. This is plain file I/O — no SDK, no broker — and it's what lets
a restarted reader pick up exactly where it left off.

---

## P17.5 — Set retention boundaries so the record stays bounded and trustworthy

**Principle.** Give every log and event store an explicit retention window — how long it's kept
before rotation or archival — so history stays queryable without growing without limit.

**Why.** Unbounded logs eventually exhaust disk and slow every query that scans them. Worse, with no
retention policy nobody knows whether an old event is meaningful current state or stale noise. A
stated window makes the record both affordable and trustworthy.

**DuloCore mechanism.** Log rotation with a retention window for line-logs and a separate documented
policy for structured-state files.

**Portability note.** Decide a retention window per log (for example, keep recent days hot, archive or
drop older), and enforce it with whatever rotation your environment has — a rotation tool, a
scheduled cleanup, or a periodic checklist. Make sure cursor-based readers tolerate rotation (P17.4)
so trimming old data never breaks a consumer.

---

## P17.6 — Status enrichment is optional, cost-capped, and fails safe

**Principle.** If you summarize raw activity into human-readable status using a model call, treat that
as an optional enhancement: cap its cost, and on any failure or budget breach fall back to showing
the raw events. Observability must never become a liability to the work it observes.

**Why.** Calling a model every few seconds to prettify status can quietly burn budget, and status is
observational, not the actual work — if enrichment fails, the orchestrator still has the raw events
and can show those. An enrichment path with no cost ceiling or no fallback can turn the monitoring
layer into the thing that breaks or overspends.

**DuloCore mechanism.** A lightweight enricher with a fail-closed cost breaker, in-flight
de-duplication, and a fallback to raw event display on breaker trip.

**Portability note.** If you enrich status with a model, track its spend, stop calling when an hourly
budget is hit, and de-duplicate so you never summarize the same event twice. On any error, timeout,
or budget breach, display the raw events with a note that enrichment is off. Fail open on
infrastructure (show raw, keep going) and fail closed on cost (don't call, show raw).
