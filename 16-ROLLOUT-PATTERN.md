# 16 — Rollout Pattern

How an agentic system avoids large, irreversible bad batches. Every multi-unit change ships through
a proof of concept first, then scales: a small commit, proven on a few representative units, verified
clean, and only then rolled out broadly. "It should work" is not "it works" — small batches surface
edge cases that code review can't, and the cost of being wrong on three units is trivial against the
cost of being wrong on five hundred. This domain extends Domain 04's PoC-before-scale principle into
a full operating pattern, and it applies to everything: prompts, migrations, generated content,
scoring changes, interface changes, and the adoption of these very principles.

---

## P16.1 — Prove on a few units before scaling to the population

**Principle.** Any change that touches many units must first demonstrate success on a small
representative batch — on the order of three to five units — before it is allowed to run against the
full population.

**Why.** "It should work" and "it works" are different claims, and the gap between them is where bad
batches live. A small batch surfaces edge cases, data variance, and interactions invisible in code
review. The economics are decisive: a bug on three units is reverted in minutes, while the same bug
on the whole population burns cost, corrupts data, and forces multi-day recovery — and may poison
downstream systems that already consumed the broken output. A few minutes of proof prevents days of
cleanup.

**DuloCore mechanism.** A rollout protocol triggered on multi-unit mutations; a PoC-gate field in
the plan template; a Definition-of-Done stage that requires a passing PoC run before a full-catalog
run is permitted.

**Portability note.** Make "prove on a small batch before scaling" a mandatory gate in your plan
template. For any change touching multiple records, users, items, or artifacts, require a PoC
section — unit definition, batch size, verification criteria, and the pass condition — and don't
green-light full rollout until the PoC has run and passed. This is process discipline, not
infrastructure: a checklist gate is enough.

---

## P16.2 — Verify each unit explicitly; "no error" is not "success"

**Principle.** Every unit in the PoC batch must pass an explicit, domain-specific check on its
*output*, not merely complete without raising an error. Actively confirm the post-state and record
the result.

**Why.** Silent success is a top source of full-population incidents. A run can finish cleanly while
producing garbage — a migration that doesn't error but truncates a field, a prompt change that
quietly lowers quality, a job that fires once but leaves inconsistent side effects. Only an explicit
per-unit check — did it render, did it score above threshold, did the downstream reference resolve —
catches these before they scale.

**DuloCore mechanism.** Per-unit verification requirements by unit type, explicit pass/fail evidence
recorded for each, and an anti-pattern that forbids "assumed-clean" PoCs.

**Portability note.** After each PoC unit runs, run a verification checklist specific to that unit
type and record the evidence. A PoC with no recorded verification is an incomplete PoC — require the
evidence, not just the absence of errors.

---

## P16.3 — Sample real variance, not cherry-picked easy cases

**Principle.** The PoC batch must exercise the axes of variance in the real population — short and
long, simple and edge-case, happy-path and known-problematic — not a handful of cases that happen to
pass.

**Why.** "I tested it and it worked" hides failures when the test set is homogeneous. Real
populations have edge cases, malformed inputs, unusual settings, and content that triggers rare
rules — and a PoC that samples only typical cases can miss a failure class affecting a meaningful
slice of the population, leaving a large bad batch in production. Deliberate variance is what makes a
small sample predictive of the whole.

**DuloCore mechanism.** A requirement that PoC units be representative rather than cherry-picked,
and a decision rule that "the change seems small" is not an exemption.

**Portability note.** When choosing the PoC units, write down the variance axes you're sampling — a
simple happy-path case, an edge case (null/zero/boundary), a large or complex case, a
known-problematic category. Documenting the axes forces intentionality and guards against a "lucky"
PoC where every chosen case passed by accident.

---

## P16.4 — Any failure blocks rollout; fix, then re-run a fresh PoC from scratch

**Principle.** A single failed unit blocks the full rollout. After fixing the cause, run a new PoC on
a fresh batch of units — not a retry of the one that failed.

**Why.** Patching around a failure ("it was just that one, re-run it") throws away the variance
surface and ships on a hunch. The same root cause can manifest differently on different units, so a
fresh batch after every fix is what forces reproducibility and prevents "I think I fixed it"
shipping at scale.

**DuloCore mechanism.** A protocol step making any failure in the batch a hard block until a fix is
applied and the PoC is re-run from scratch on new units, explicitly not a retry of the failed unit
alone.

**Portability note.** Encode the rule in your gate: any PoC failure stops the change; fix the
underlying issue, then run a fresh small batch on new units; only a clean fresh batch unlocks full
rollout. It's a behavioral rule, not a tooling feature.

---

## P16.5 — Size the PoC batch to the risk

**Principle.** Calibrate the batch size to the change's blast radius. High-risk changes (money,
external-facing, side-effects) use the smallest batches; low-risk idempotent changes can sample a
bit more. State which tier applies and why.

**Why.** Not all changes carry equal risk, and a single fixed batch size mis-serves both ends — too
small wastes effort on a safe read-only change, too large lets variance hide failures in a dangerous
mutation. Tying batch size to risk puts the most scrutiny where being wrong costs the most.

**DuloCore mechanism.** A risk-tier table mapping change risk to batch size (smallest for high-risk
mutations, larger for low-risk idempotent reads) with a requirement to document the chosen tier.

**Portability note.** Add a small risk-calibration table to your plan template: classify the change
as high (mutations, money, external-facing), medium (internal state, backfills), or low (idempotent
reads), and set the batch size from that. Write down the classification so a reviewer can challenge
it.

---

## P16.6 — Document the PoC run as the record that authorized the rollout

**Principle.** Every PoC run is recorded in a structured form — unit definition, batch size and tier
justification, per-unit pass/fail evidence, and the go/no-go decision. A bare "tests passed" is not a
PoC record.

**Why.** A PoC that's run but not documented is invisible — indistinguishable later from no PoC at
all. The record is what lets a reviewer trust the rollout now and lets a future maintainer answer
"was this proven before it shipped?" Without it, the safe default is to assume it wasn't, and the same
class of change keeps causing incidents.

**DuloCore mechanism.** A required PoC documentation block capturing unit definition, batch, per-unit
result with evidence, and the decision, enforced through the plan template and commit conventions.

**Portability note.** Add a PoC-result block to your commit message, change log, or task record: the
date, what one unit is, the batch size and why that tier, the environment, a per-unit pass/fail line
with one-line evidence each, and the decision — proceed, fix-and-re-run, or abort. It forces the
person running the PoC to think through each unit and gives reviewers a clear record of what was
tested and why the change shipped.
