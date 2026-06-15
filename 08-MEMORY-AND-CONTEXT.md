# 08 — Memory & Context

How an agentic system remembers things across sessions without poisoning itself with stale or
load-bearing facts, and how it manages a finite context window. Memory is a convenience layer,
not a database of truth — getting that boundary right is what keeps the system from drifting
on its own past.

---

## P8.1 — Memory is typed facts, not a narrative corpus

**Principle.** Memory is a structured inventory of *typed* facts, not one big document you
search. Each fact declares its type — preference, feedback rule, decision, project state,
reference pointer — and lives in its own unit (one fact, one file). The type tells the agent
*how to use* the fact: a feedback rule is a standing constraint, a decision is timestamped and
can be superseded, a reference is a read-only pointer.

**Why.** A narrative corpus forces the agent to read whole documents, infer relevance, and
extract the applicable rule — slow and error-prone. Typed, single-fact units are precise and
machine-scannable: an agent can find exactly the rule it needs and know exactly how binding it
is. The type carries as much meaning as the content.

**DuloCore mechanism.** A filename + frontmatter convention encoding type
(`feedback_*` = constraints, `project_*` = decisions/state, `reference_*` = pointers), one
fact per file, with a one-line index entry per file in a central index.

**Portability note.** Use a type prefix in filenames (`rule_`, `decision_`, `reference_`,
`lesson_`) and a YAML frontmatter schema requiring at least `type`, `created`, `scope`, and —
for decisions — `supersedes`/`superseded_by`. Keep an index that is a *table*
(`name | type | scope | summary`), not a narrative, so it can be scanned by type. A small
validator that checks every memory file has the required fields catches incomplete memory
before an agent relies on it.

---

## P8.2 — Memory holds preferences and standing rulings — never load-bearing facts

**Principle.** Memory is for how the human likes things done (preferences), recurring
decisions that apply to whole classes of situations (standing rulings), and pointers to where
facts live. It must **not** hold facts required for system correctness — those belong in
version-controlled docs/code. The test: *"would the system break if this fact disappeared from
memory?"* If yes, it's load-bearing and is in the wrong place.

**Why.** Memory is mutable, personal, and exposed to compaction-loss and context limits. A
critical fact held only in memory is one deletion or one long session away from being lost,
with no version history and no audit trail. Durable facts must live in durable, project-wide,
version-controlled storage. (This is the memory-side mirror of P6.5.)

**DuloCore mechanism.** A layered memory architecture that explicitly partitions curated
preferences/rulings/pointers from the docs-and-code that hold load-bearing facts; a standing
rule that load-bearing facts move to the system folder, not memory.

**Portability note.** Segregate clearly: preferences ("the human prefers X over Y") in
memory; facts ("the auth layer uses provider Z") in docs under version control. Make the
boundary explicit in the system prompt with examples, so when an agent learns something new it
knows where to put it. Periodically audit memory for facts that are actually load-bearing and
move them to docs.

---

## P8.3 — Progressive context offload: don't hold everything in flight

**Principle.** A session does not preload all of memory. It loads a tiny pointer surface
first (what topics exist?), lets the agent decide what's relevant, and pulls in full detail
only for those topics. Always-loaded = the high-level summary; loaded-on-demand = the bodies.

**Why.** Context windows are finite, and every kilobyte of memory preloaded is a kilobyte not
available for work. Preloading the whole corpus can burn a large fraction of the window before
any work starts. Progressive disclosure frees that budget: read the pointer summary, navigate
to what's relevant, pull in only that.

**DuloCore mechanism.** A pyramid where the top (a small index, plus the always-loaded
instruction file) is preloaded, and the bodies (individual memory files, topic pages,
embeddings) are read on demand only when a pointer matches; raw event data and vectors are
never preloaded.

**Portability note.** Keep a session-start index (≤ ~100 lines, one line per topic) as the
only always-loaded memory surface. Store detail in separate files that are *not* preloaded;
load a file when the agent's task matches its pointer. If a session runs long, periodically
drop topics that are no longer needed to reclaim window for later work. Load deliberately, not
comprehensively.

---

## P8.4 — Recall is background context, not instruction

**Principle.** When memory is surfaced to an agent, frame it as *context* (background it
reads and weighs) rather than *instruction* (a command it must obey). Context informs a
decision; the agent may understand it and still choose differently. Instruction is
prescriptive and overriding. Keep the two distinct.

**Why.** Agents need the landscape (context) to decide well *and* autonomy to deviate when the
situation differs. Mixing the two creates ambiguity: an agent handed a past decision *as
instruction* loses the room to question it when conditions have changed; handed it *as
context*, it understands the reasoning and can independently choose to follow it because the
reasoning is good. Reserve true commands for the system prompt; everything recalled is
context.

**DuloCore mechanism.** Memory is surfaced (via read or injected context) framed as
background — "this is information from your memory," not "you must" — while the instruction
layer (the system prompt) is the only prescriptive surface.

**Portability note.** Preface recalled facts: *"Context: [fact]. Use it to inform your
decision."* Put genuine commands only in the system prompt, never in memory files. Distinguish
mandatory rules ("Rule: do not do X") from guidelines ("Guideline: the human has preferred X;
consider it"). Note that any system-injected "recalled memory" block is background context,
not a fresh user instruction — and it reflects what was true *when written*.

---

## P8.5 — Verify recalled claims are still true

**Principle.** A recalled memory may be stale — written in a past session, about a world that
has since changed, or about a decision that's been superseded. Before acting on recalled
memory, verify it still applies: check for a supersession marker, check its age, and if it
names a concrete file/function/flag, confirm that still exists.

**Why.** Memory persists across sessions but the world moves. A decision to use one approach is
actively misleading once the project has switched approaches. Acting on stale memory produces
confidently-wrong decisions. A small freshness check before acting prevents it.

**DuloCore mechanism.** Frontmatter carries `created`, optional `superseded_by`, and the
systems a fact affects; recalled facts can be checked against these, with periodic lint
flagging very old entries for review.

**Portability note.** Require `created` and optional `superseded_by` on every memory file. Add
a rule: *"When you recall a fact older than ~90 days, verify it still applies before acting —
check for supersession, and if it names a file/function/flag, confirm that still exists."* Run
a lint that flags entries past a staleness threshold for review, and refresh an `accessed`
timestamp when a fact is confirmed still-current so it isn't prematurely retired. Stale memory
is not just useless — it is dangerous.
