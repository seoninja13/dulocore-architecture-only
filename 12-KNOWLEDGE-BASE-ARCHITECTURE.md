# 12 — Knowledge-Base Architecture

How an agentic system turns a growing pile of raw facts into a navigable knowledge base that
agents can actually use. Domain 08 (Memory & Context) covers *per-session* memory — typed facts,
preferences and rulings only, recall verification. This domain is the layer *above* that: what to
do when the corpus grows past what fits in context, when on-the-fly search gets too slow or too
expensive, and when agents need to find the right knowledge without drowning in it. The shorthand
for the whole pattern: **compile knowledge ahead of time into something navigable; don't
re-synthesize it on every query.**

---

## P12.1 — Separate raw facts, compiled knowledge, and the schema that governs compilation

**Principle.** Keep three distinct layers: the immutable raw facts (the source of truth), the
compiled knowledge synthesized from them (the navigable pages agents read), and the configuration
that governs how compilation happens (thresholds, per-type strategies, health rules).

**Why.** Collapsing the layers traps you. If agents read raw fragments directly, the context
window fills with noise and behavior is inconsistent session to session. If compiled pages are
the only copy, you can't change compilation strategy without losing data, and you can't audit
which raw facts produced a page. Three layers let you re-compile freely, change strategy by
editing config, and always trace a page back to its sources.

**DuloCore mechanism.** A raw store with cross-references and embeddings; a wiki layer of markdown
topic pages; a schema file governing compilation thresholds, per-type strategies, and lint rules.

**Portability note.** Raw layer: append-only files or rows with stable IDs and timestamps.
Compiled layer: curated markdown pages with simple frontmatter (title, sources, last-compiled,
type, confidence). Schema layer: a small config file holding the threshold, the per-type prompts,
and the health-check rules. No SDK, no vector database required — the separation is conceptual and
holds with plain files.

---

## P12.2 — Pre-compile into an index; don't synthesize on every query

**Principle.** Compile knowledge ahead of time into curated pages and a scannable index. At query
time agents read the index and drill into the pages they need — they do not re-derive an answer
from raw facts on each request.

**Why.** Synthesizing or vector-searching the whole corpus at query time costs compute on every
request, adds latency, and gives less consistent results as the corpus grows (similarity scores
blur, the same query returns different things). Pre-compilation moves that cost to ingest time,
where it's batched and amortized, and makes retrieval cheap, fast, and stable.

**DuloCore mechanism.** Compilation runs on a counter threshold; a model reads clusters of related
raw memories and writes structured topic pages; a topics index becomes the retrieval interface.

**Portability note.** Periodically have the model read the new raw notes and write/refresh a small
set of curated pages plus one index file. Agents read the index first and open only the pages they
need. The expensive synthesis happens occasionally in the background, not on the hot path of every
session.

---

## P12.3 — Navigate by progressive disclosure: index, then page, then source

**Principle.** Present knowledge in tiers — a short scannable index, then detailed pages, then the
raw source IDs behind each page. Agents descend only as far as they need, rather than receiving
the whole base at once.

**Why.** Injecting all compiled pages (let alone all raw facts) at session start burns the token
budget and buries the relevant in the irrelevant. Tiered disclosure keeps the always-loaded
footprint tiny, lets the agent choose what to read, and makes its choices auditable — you can see
which pages it opened and why.

**DuloCore mechanism.** A topics index injected at session start (names, one-line descriptions,
source counts); pages read on demand; each page lists its source memory IDs for drill-down.

**Portability note.** Inject only the index at session start — keep it well under a few hundred
tokens. Let the agent open individual pages when relevant. Each page ends with a sources section
linking back to raw note IDs, so an agent can drill to ground truth on the rare occasion it must.
This is Domain 06's progressive-disclosure principle applied to the knowledge base.

---

## P12.4 — Trigger compilation on a fact-count threshold, not on context pressure

**Principle.** Recompile when a fixed number of new facts have accumulated for a given scope —
a stable, countable trigger — rather than when the context window crosses some percentage full.

**Why.** Context-pressure triggers (20%, 30% full) are fragile: they shift when the model changes,
break under compression, and fire disruptively mid-work. A counter is predictable, model-agnostic,
tunable once, and lets compilation run asynchronously after a store completes — no latency spike on
the write path.

**DuloCore mechanism.** A per-scope counter incremented on each store; when it crosses the
threshold, a non-blocking job compiles and resets the counter.

**Portability note.** Keep per-scope counters in a small state file. After storing each raw note,
increment the scope's counter; when it reaches the threshold (say, ten to twenty), kick off a
background compile for that scope's new notes since the last run, then reset. Compilation is
decoupled from storage, so writes stay fast.

---

## P12.5 — Compile differently per fact type; match the format to how it will be used

**Principle.** Different kinds of facts compile into different shapes. A behavioral rule belongs in
a numbered do/don't list with rationale; a project belongs in a narrative timeline; a decision
belongs in a decision log; a reference belongs in a link card. Match the compiled form to the
cognitive task the agent will perform with it.

**Why.** Flattening everything into one generic "summary" loses the structure that makes knowledge
usable. An agent looking for a rule wants a crisp list, not a paragraph; an agent reconstructing
history wants a timeline, not bullet points. Type-aware compilation means the agent can parse and
apply the knowledge with less effort and fewer mistakes.

**DuloCore mechanism.** A schema defining per-type compilation strategies (feedback to rule-list,
project to narrative-with-timeline, decision to decision-log, reference to link-card, and so on).

**Portability note.** Tag each raw note with a type. During compilation, group by type and apply a
type-specific prompt — "synthesize these into a numbered do/don't list with citations," or "into a
timeline with blockers marked," or "into a decision log with rationale." Emit each type to its own
page or section, and record the type in the page frontmatter.

---

## P12.6 — Link and deduplicate at ingest; lint the base for decay on a schedule

**Principle.** When a fact arrives, link it to the most similar existing facts, so the base becomes
a traversable graph rather than a flat pile. Then, on a schedule, lint the base for the ways
knowledge decays: duplicates, contradictions, stale isolated facts, orphans, broken references,
oversized pages, and pages that have drifted from their sources.

**Why.** Without links you can't detect duplicates, can't find orphaned facts, and can't group
related facts into coherent topics. And every knowledge base rots over time — duplicates pile up,
facts go stale, updates silently invalidate old summaries. Catching decay periodically keeps agents
from deciding on outdated or self-contradictory knowledge; silent decay is the failure mode.

**DuloCore mechanism.** At ingest, bidirectional links to the top similar memories above a
threshold; a nightly lint with a fixed set of checks (duplicates, contradictions, stale, orphans,
broken links, size, drift), each with configured thresholds and caps.

**Portability note.** On store, compare the new note to prior ones (even a cheap similarity check)
and record links above a threshold in a simple list. Define the health checks in the schema config
and run them periodically, producing a report of issues to fix or auto-remediate. Track the base's
health over time — a rising orphan or duplicate count is your signal to intervene.

---

## P12.7 — Compilation is idempotent; raw facts are append-only and untouchable

**Principle.** Running compilation twice on the same inputs produces the same output. Support a
clean rebuild that deletes all compiled pages and regenerates them from raw — and that rebuild must
never touch the raw facts, which are append-only.

**Why.** Strategy changes, model updates, and compilation bugs all eventually force a rebuild. If
compilation isn't idempotent, rebuilds are flaky and untrustworthy. If a rebuild can touch raw
data, a single mistake can erase irreplaceable source-of-truth facts. Idempotency plus an
append-only raw layer means you can iterate on compilation strategy fearlessly and recover from any
compilation failure.

**DuloCore mechanism.** A reset/force-recompile path that deletes topic pages and rebuilds from
raw; raw memories are append-only; compiled pages are treated as generated artifacts.

**Portability note.** Make raw notes immutable once written (stable IDs, append-only). Keep
compiled pages in a separate location clearly marked as generated. Provide a rebuild operation that
wipes and regenerates the compiled layer from raw — and verify that running it twice yields
identical output. Because the rebuild only ever reads raw and only ever writes compiled, data loss
is structurally impossible.
