# 15 — Defect Logging

How an agentic system makes sure no discovered defect is ever lost. When any agent finds a bug — a
test failure, a broken check, a review finding, a user-reported defect — it must be recorded in a
durable, structured registry in the same session, with a typed severity and a verifiable discovery
context, before the session ends. The discovering agent owns the *log entry* regardless of who owns
the *fix*. This is a specific, high-discipline application of Domain 04 (verify, report faithfully)
and Domain 09 (faithful reporting): the failure mode it targets is defects evaporating between
sessions.

---

## P15.1 — Log every discovered defect in the session it's discovered

**Principle.** The moment a defect is found, it gets an entry in a durable registry — that same
session, no exceptions. "I'll log it later," "it's small, I'll remember," and "I'll just fix it
quietly" are all prohibited.

**Why.** Without same-session logging, defects vanish into ended sessions and rotated context. The
same bug is rediscovered by different agents weeks apart, each treating it as new and re-debugging
it from scratch. There's no inventory, no forensic trail, and no way to tell a deliberate
workaround from an unrecorded defect. The discipline is binary: a defect is either in the registry
or it is lost.

**DuloCore mechanism.** Typed `bug` entries appended to a task registry before the agent
terminates; same-session logging is mandatory; the registry is the single source of truth and
handover docs are advisory only.

**Portability note.** Keep a versioned defects file in the repo, committed at session end (or on a
periodic save). Make "did I log every defect I found?" an explicit item on the session-end
checklist — the session does not close until it's answered. If none were found, record that
explicitly ("defects: none discovered this session") so "I forgot to mention it" is not an option.

---

## P15.2 — The discoverer owns the log entry, even when someone else owns the fix

**Principle.** The agent that finds a defect is responsible for recording it, whether or not it
will fix it. If the fix belongs to a different owner, log it anyway and point the owner field at
them. The entry itself is the handoff.

**Why.** If logging is coupled to fixing, defects outside the finder's area go unrecorded ("not my
system"), fixes happen silently with no trail, and a later revert resurfaces the bug as a
"surprise regression" with no record that it was ever known. Decoupling discovery from fix
ownership means every defect gets captured at the moment of discovery, when the context is freshest.

**DuloCore mechanism.** A rule that the discoverer owns the log entry, not the fix; a created-by
field naming the discovering agent and an owner field naming the responsible party; the registry
entry is the handoff mechanism, needing no separate notification.

**Portability note.** Record both who found it and who owns the fix. If you discover a defect in
someone else's area, you still write the entry and set the owner to them — they find it when they
review their open items. No message or ping is required; the shared registry is the signal. And if
you fix it yourself, log it first, then fix, then reference the entry in the commit, so the fix is
auditable even if later reverted.

---

## P15.3 — Pin the discovery context to something verifiable, not a narrative

**Principle.** Record *how* the defect was discovered as a verifiable fact — a failing test path,
a commit, a quoted user message, a named scheduled run with a timestamp — not a narrative like
"I noticed this while looking around."

**Why.** A narrative discovery context can't be reproduced, traced, or filtered. Months later you
can't tell whether the bug surfaced in a test, a review, or a user complaint, and you can't replay
the discovery. A verifiable context — a test you can re-run, a commit you can check out, a message
you can quote — makes the defect actionable and the discovery repeatable.

**DuloCore mechanism.** A discovered-during field restricted to verifiable forms (an in-flight task
ID, a commit SHA, a verbatim user-message snippet, a named scheduled run plus UTC timestamp, or a
test path plus assertion); narrative phrasings are rejected.

**Portability note.** Constrain the discovery-context field to a short list of verifiable forms and
reject vague ones. If an agent can't pin the discovery to one of them, that's a signal to firm up
the discovery itself — turn "I noticed during exploration" into the actual failing test or the
actual task it happened under.

---

## P15.4 — Severity is a defined contract on impact, not a feeling of urgency

**Principle.** Assign severity from a fixed scale defined by *observable impact*, not subjective
urgency. When torn between two levels, pick the higher one.

**Why.** Without a shared definition, the same word means different things to different agents:
critical outages get filed low because "it's only one endpoint," and cosmetic issues get filed high
because "a user might see it." The result is no usable signal and no way to prioritize. Anchoring
severity to observable impact makes it consistent and auditable across agents.

**DuloCore mechanism.** A four-tier scale tied to observable signals, with an escalate-when-unsure
rule and an extra same-session notification obligation for the top tier.

**Portability note.** Document a four-level scale in the defects file header and judge against
observable impact, not urgency:

| Level | Meaning | Observable signal |
|---|---|---|
| **P0 — Critical** | Production down or data being lost/corrupted | Health check 500s in prod; a migration drops/corrupts rows; auth bypass; a core workflow is impossible with no workaround |
| **P1 — High** | A named feature broken or silently failing; no safe workaround | Generation produces malformed output; a check blocks all work; a valid request returns an error; a critical path is blocked |
| **P2 — Medium** | Degraded but a workaround keeps work going | A false-positive advisory you can dismiss; stale data you can refresh; a non-critical path slower than expected |
| **P3 — Low** | Cosmetic / cleanup; no effect on correctness or outcomes | A log typo; a misleading test name; a deprecated-but-working import; a confusing message |

When unsure between two levels, choose the more severe — it's cheaper to escalate than to
under-report.

---

## P15.5 — Acceptance criteria must be observable and testable

**Principle.** Every defect entry states how its fix will be verified, as concrete observable
conditions — a specific endpoint returning a specific result, a named test passing, a log line
absent for a duration. "The bug is fixed," "code looks correct," and "tests pass" are not
acceptance criteria.

**Why.** Vague criteria leak bugs back in: the fixer believes they're done, a verifier sees green,
but the original symptom persists because nothing pinned down what "fixed" actually means. Concrete,
observable criteria give the fixer and the verifier a shared definition of done that the original
symptom can be checked against.

**DuloCore mechanism.** A required acceptance-criteria field that must be an array of testable,
observable conditions; vacuous and subjective phrasings are explicitly forbidden.

**Portability note.** Require each acceptance criterion to describe an observable state or a test
result — a named test passing across N runs, an endpoint returning a given status and header, a log
string absent for a window. Treat "fixed," "looks correct," and bare "tests pass" as forbidden
phrasings. The criteria are the fix's definition of done; if the fixer can't show every one holds,
the defect isn't closed.

---

## P15.6 — Deduplicate before logging

**Principle.** Before adding an entry, check whether an open one for the same defect already exists;
if so, annotate the existing entry rather than creating a duplicate. Link a recurrence to its
original instead of opening an unrelated new entry.

**Why.** Duplicate entries split the truth: a fix applied to one leaves the duplicate showing "open"
forever, metrics become unreliable (twenty entries, five real bugs), and a search finds only some
instances of the same issue. Deduplication keeps the registry an accurate count of distinct open
defects.

**DuloCore mechanism.** A rule to search the registry for a matching open entry before logging, and
either annotate it with the new observation or link a recurrence to the original, using status
values that express the relationship.

**Portability note.** Before logging, search the defects file for the title or symptom you found. If
an open match exists, add a note ("also observed at …") rather than a new entry; if a closed bug has
returned, open a recurrence that links back to the original. Use a status field that can express
"merged with / recurrence of" so the trail is preserved without inflating the open count.
