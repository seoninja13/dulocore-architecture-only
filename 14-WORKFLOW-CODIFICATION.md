# 14 — Workflow Codification

How an agentic system stops re-inventing its own procedures. Over many sessions an agent
repeatedly derives the same useful thing on the fly — a small script, a multi-step command
sequence, a carefully shaped prompt — and then loses it when the session ends, so the next session
derives it again from scratch. Codification is the discipline of detecting a valuable procedure,
journaling it, and promoting it to a permanent, named home so it is reused rather than reinvented.
This is the operational complement to Domain 08 (memory as typed facts) and Domain 12 (the
knowledge base of facts): this domain is about preserving *procedures*, not facts.

---

## P14.1 — Journal a derived procedure before the session ends

**Principle.** When an agent derives something reusable — a script, a command chain, a structured
prompt — capture it to a durable journal in the same session, with enough metadata to find and
understand it later. The session boundary is where procedural knowledge evaporates; journal before
it does.

**Why.** Procedural amnesia is expensive and silent. Without journaling, the same workflow is
re-derived again and again — each re-derivation costs time and drifts slightly, so the "same"
procedure exists in subtly inconsistent versions. The cost of writing one journal entry is trivial
against the cost of solving the same problem a third and fourth time.

**DuloCore mechanism.** A codification detector (a session-end/post-action observer) that spots
ad-hoc scripts, command chains, and structured prompts and appends a pending candidate row to a
journal, with a suggested canonical home.

**Portability note.** When the agent produces a reusable artifact, append an entry to a versioned
procedures journal (a file in the repo): timestamp, a type tag, the artifact or a pointer to it, a
one-line summary, and a guess at where it should ultimately live. No detector hook is required —
make it part of the agent's end-of-task wrap-up. The journal is the holding pen that keeps the
knowledge alive until it's promoted.

---

## P14.2 — Check for an existing procedure before deriving a new one

**Principle.** Before writing a new procedure, scan the catalog of already-codified ones and reuse
or extend a match instead of starting over. The cheapest re-derivation is the one you skip because
you found the existing version.

**Why.** Journaling after the fact is corrective; checking first is preventive. If the agent never
looks, it writes a parallel solution to a problem already solved, and the duplicate diverges from
the canonical one. A reminder to look first is what turns a growing procedure library into a
genuine asset rather than a pile of near-duplicates.

**DuloCore mechanism.** A pre-write reminder that scans the canonical homes for similar prior
workflows, scores them, and surfaces the top matches inline as advisory context.

**Portability note.** Keep a small, searchable index of codified procedures (name, type, location,
one-line description) and make "search the index first" a step in the agent's task setup. Before
writing a new artifact, query the index by keywords; on a match, extend or import it; only when
genuinely new, write it and journal it (P14.1). This is disciplined prompting plus a good index —
no hook needed.

---

## P14.3 — Separate detection from promotion; promotion is a deliberate, gated act

**Principle.** Journaling a candidate and promoting it to a canonical home are two distinct steps.
Detection is automatic and append-only; promotion is a reviewed decision — classify the artifact,
confirm where it belongs, then materialize it. Never auto-promote.

**Why.** Auto-promotion is dangerous: it can overwrite an existing file, guess the wrong home, or
lose provenance. Keeping the journal append-only and making promotion a separate, confirmed action
lets a human (or a careful agent step) review and classify before anything in the canonical store
is mutated. Detection should be cheap and constant; promotion should be rare and deliberate.

**DuloCore mechanism.** An append-only candidate journal written by the detector; a separate
operator-invoked promotion step that classifies, confirms with a single question, materializes the
canonical file with a provenance header, marks the journal entry codified, and appends to an index.

**Portability note.** Maintain two files: an append-only journal of pending candidates, and a
canonical index of promoted procedures. Review the journal periodically; for each candidate worth
keeping, copy it into its canonical location, add a provenance line, mark the journal entry as
promoted, and add an index row. The journal survives as an audit trail; the index is the
source of truth for reuse.

---

## P14.4 — Classify a procedure by what it is, and give it a canonical home accordingly

**Principle.** Route each codified procedure to a home based on its *shape* — a pure utility
script, an orchestration sequence whose value is the ordering, an external-service client, or a
reusable prompt — not by when or where it happened to be created. Like things live together.

**Why.** Without a taxonomy, procedures scatter across the system and become unfindable, which
defeats the whole point of codifying them. A small, stable set of categories with fixed homes makes
"where does this go" and "where would I find one like this" answerable the same way every time.

**DuloCore mechanism.** A four-way taxonomy routing each artifact to a fixed location by type
(operator script, orchestration command, service-calling agent, reusable prompt), with a tie-break
order and an explicit operator choice when the shape is ambiguous.

**Portability note.** Define a few procedure types and a folder for each (for example: scripts,
sequences, service-clients, prompts). At promotion, classify by inspecting the artifact — does it
call an external service, is it mostly prose-and-rubric, is it a chain of steps, or a plain
utility — and file it accordingly. When the shape is ambiguous, decide explicitly rather than
guessing silently.

---

## P14.5 — Stamp provenance, and never let codification block work

**Principle.** Every promoted procedure carries a provenance header — where it came from and when —
so it stays auditable; and every step of the detect-remind-promote loop fails open, so the
procedure-preservation machinery can never become the thing that stops work.

**Why.** Without provenance you can't trace a canonical procedure back to its origin or judge
whether it's still current. And a preservation mechanism that can block or stall is worse than none
— if the journaling or reminder step ever became a hard gate that failed, it would halt real work
over bookkeeping. Auditable-but-non-blocking is the right posture for a supporting discipline.

**DuloCore mechanism.** A provenance header on every codified file (origin path, date, method); the
detector and reminder both fail open (on any error, do nothing and proceed) with hard latency
limits.

**Portability note.** When promoting, add a one-line provenance comment at the top of the artifact
and otherwise leave its body unchanged. Keep the detection and reminder steps advisory: if a scan
is slow or errors, skip it silently and continue. The discipline preserves knowledge; it must never
be the bottleneck.

---

## P14.6 — Keep a durable, human-readable index of what's been codified

**Principle.** Maintain a browsable registry of every promoted procedure, separate from the
detection journal. The index is the front door for reuse — a new session consults it to learn what
already exists, in one lookup.

**Why.** Promoted procedures that aren't indexed are nearly as lost as un-codified ones: a fresh
session has no way to discover them and falls back to re-deriving. A clean index turns the
procedure library into something an agent can actually shop from, which is the entire return on the
codification effort.

**DuloCore mechanism.** A human-readable index file with one row per codified workflow (date, type,
origin, canonical home, one-line description), appended on every successful promotion; distinct
from the machine-oriented candidate journal.

**Portability note.** Keep an index file with a row per promoted procedure — name, type, location,
description, keywords — sorted or tagged for search. Update it on every promotion. Agents read the
index (it's the thing P14.2 searches) but don't edit it; only the promotion step writes to it. The
journal is the queue; the index is the catalog.
