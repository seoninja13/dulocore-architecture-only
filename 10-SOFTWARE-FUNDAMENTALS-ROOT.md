# 10 — Software Fundamentals Root

The ten classical engineering principles that sit *underneath* everything else in this library.
The workflow, the definition-of-done, the gates, every reviewer — all of them are *specialized
enforcers* of a subset of these ten. They are model- and SDK-agnostic by nature (they predate
agents entirely), so they port without translation; the only "portability note" is *how to make
agents check them without a hook system.*

> Six come from Matt Pocock's framing of how to direct AI coding agents; four are the classical
> canon (SOLID, DRY, Encapsulation, KISS+YAGNI). Together they are the root that the rest of this
> library specializes.

---

## The ten

### F1 — Design concept first ("Grill Me")

**Principle.** Before code, before plans, before even the architecture doc, force alignment on
the *design concept* — the invisible theory of what's being built and why. Interview the human
adversarially until a genuinely shared understanding exists.

**Why.** Misalignment on the design concept is the single most expensive class of bug, because it
silently corrupts everything downstream; a concept locked in early prevents large rework later. A
design concept that was never explicitly stated is one each agent will infer differently — which
is exactly how the framing incident behind Domain 00 happened.

**Portability note.** Run an adversarial clarification loop with the human before substantial
work, force them to defend the concept, state it explicitly, and put it where every agent reads it
first. Make it the first fact-check gate.

---

### F2 — Ubiquitous language

**Principle.** One term, one meaning, used everywhere — in docs, code, prompts, and human
conversation. Maintain a canonical glossary; resolve synonyms before they spread.

**Why.** Synonym chaos ("rebate" vs "incentive" vs "credit" for the same thing) makes agents
build divergent mental models and miss that two things are the same thing. A shared vocabulary is
what lets independent agents stay coherent.

**Portability note.** Keep a glossary as a single source of truth and direct all naming/status
lookups to it. When two terms refer to one concept, pick one and refactor the other away.

---

### F3 — Tests are the speed limit (TDD)

**Principle.** Tests set the pace at which you can safely change code. Every new unit ships with
real, behavior-asserting tests in the same change. (Full treatment in P4.8.)

**Why.** Without tests, the next agent fears refactoring, and fear breeds duplication and debt.
Tests make code safe to improve.

**Portability note.** See P4.8 — real assertions on behavior and error paths, no existence-only
tests, enforced in CI.

---

### F4 — Deep modules

**Principle.** Prefer a few modules with simple, narrow public interfaces hiding substantial
implementation, over many shallow files with broad interfaces and heavy coupling. Depth — a small
surface over real substance — is the goal, not file count.

**Why.** Shallow fragmentation raises the cognitive load of navigating and changing the codebase
and multiplies coupling. A deep module is easier to reason about than many shallow ones wired
together.

**Portability note.** Watch for the smell of many tiny, tightly-coupled files; prefer
consolidating related logic behind one clear interface. A simple "depth ratio" heuristic
(implementation substance vs. interface width) can flag shallow modules in review.

---

### F5 — Gray-box delegation (interface-first)

**Principle.** The higher tier defines the public interface, the invariants, and the test
contract; the implementing agent fills the body, not the signature. Verify by testing the
interface from outside, not by reading every line. This is the module-level form of the
orchestration principles in Domain 01.

**Why.** Reviewing every line makes the human a bottleneck; reviewing nothing makes drift
unbounded. Owning the *contract* and verifying against it scales agent leverage without losing
control.

**Portability note.** Before implementation, write the signature, the docstring/invariants, and
the acceptance tests. The implementer may not change the signature without raising it back to the
contract owner. Verification is interface-centric.

---

### F6 — System design, every day

**Principle.** Design is continuous, not a one-time phase. Every plan enumerates the modules it
will touch and the exact interface change per module *before* coding, so design decisions are
always explicit and reviewable. (This is the engine behind P3.5/P3.6.)

**Why.** Design is expensive to change after the fact. Forcing explicit module-and-interface
enumeration up front catches scope creep, undeclared new modules, and interface drift while they're
cheap to fix.

**Portability note.** Require every plan to carry a "modules touched + interface deltas" table.
Reviewers check the actual diff against that table; a diff that introduces modules not listed is
rejected.

---

### F7 — SOLID (one reason to change)

**Principle.** Apply SOLID, anchored by single-responsibility: each module, agent, and table has
exactly one reason to change. Applied at the agent tier (one domain per director), the code level
(routes orchestrate, services compute), and the data level (one writer per table).

**Why.** Multi-responsibility modules couple unrelated concerns, so a change for concern A breaks
concern B; multi-responsibility agents contend for the same code. One responsibility makes testing
and change cheap.

**Portability note.** When designing any unit, ask "who changes this, and why?" If the answer
names multiple domains, split it and make the boundary explicit.

---

### F8 — DRY (one source of truth per fact)

**Principle.** Every constant, threshold, business rule, and definition has exactly one canonical
home; everything else references it. Applies to code values *and* to names/statuses (one canonical
glossary, one canonical status register).

**Why.** Duplication is entropy: a value hardcoded in three places leaves zombies when one
changes, and keeping copies in sync is a tax that compounds until the system is unmaintainable.

**Portability note.** Give constants and business rules one canonical location; reference, don't
copy. A grep-based check can flag a canonical value appearing as a literal elsewhere. For
names/statuses, direct every lookup to the single register (Domain 06).

---

### F9 — Encapsulation (separate presentation from logic)

**Principle.** Keep presentation (rendering, templating) strictly separate from business logic
(computation, data transformation). Routes orchestrate and delegate; services compute. No business
rules or data access buried in the presentation layer.

**Why.** Tight coupling makes front-end and back-end changes interdependent and makes logic
impossible to test without the presentation. Separation lets you swap the presentation and test the
logic in isolation.

**Portability note.** For each user-facing entry point, keep the logic in a service the entry
point calls; a parallel machine-readable entry point should call the same service. A linter can warn
when presentation code does data access or makes business decisions.

---

### F10 — KISS + YAGNI (simplicity over cleverness)

**Principle.** Between two working solutions, the simpler one wins — fewer moving parts, fewer
concepts, fewer edge cases. No speculative features, no premature abstractions, no knobs for
hypothetical use cases. Code you can't explain to a junior in 30 seconds is probably too complex.

**Why.** Agents love clever code — premature abstractions, deep nesting, configuration for every
imaginable variation — and each layer of indirection is maintenance burden and a testing obstacle.
Simplicity is what keeps the system changeable.

**Portability note.** Adopt concrete simplicity heuristics (function length, nesting depth,
single-consumer abstractions, unused parameters) and flag violators in review. Train agents to ask
"is this simpler than the alternative?" before submitting, and to delete speculative generality.

---

## How the ten relate to the rest of the library

Everything else here is a *specialized enforcer* of these ten:

| Library domain | Primarily enforces |
|----------------|--------------------|
| 00 Foundational Framing | F1 (design concept) |
| 01 Orchestration & Delegation | F5 (gray-box), F7 (SRP) |
| 02 Task Sizing & Decomposition | F5, F10 (KISS) |
| 03 Workflow & Phase Gates | F1, F6 (system design daily) |
| 04 Verification & DoD | F3 (TDD), and validates all ten at the final gate |
| 05 Autonomy & Decision-Making | the human-leverage side of F5 |
| 06 Documentation Discipline | F2 (ubiquitous language), F8 (DRY) |
| 07 Enforcement Philosophy | the *meta*-enforcer — how all ten get teeth |
| 08 Memory & Context | F2, F8 (one canonical home for a fact) |
| 09 Communication & Reporting | F2 (precise shared language) |

When you adopt this library in a new environment, **these ten are the part you keep verbatim** —
they owe nothing to any model tier or SDK. The work of porting is everything in Domains 01–09 that
*enforces* them; the ten themselves are the fixed point.
