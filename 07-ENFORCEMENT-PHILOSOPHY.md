# 07 — Enforcement Philosophy

**This is the hardest domain to port, and the most important.** Everything else in this
library is a *rule*; this domain is about *how you make rules actually stick*. DuloCore's
answer is a programmable hook system — code that intercepts an agent's actions before they
happen and can block them. The target environment has no such system. So this domain needs
the most translation, and it's worth reading slowly: the *philosophy* transfers completely
even though the *mechanism* does not.

> **The thesis of the whole library:** a rule that depends on an agent remembering to follow
> it will eventually be broken. Enforcement is the art of removing the agent's option to do
> the wrong thing — of making the right path the path of least resistance. In an SDK world
> you do that with hooks. Without one, you do it with gates, verifier passes, checklists, and
> CI. The mechanisms differ; the goal — *no reliance on discipline* — is identical.

---

## P7.1 — Structural enforcement beats agent discipline

**Principle.** A behavioral rule that exists only as prose advice — in a prompt, a doc, or a
memory note — is followed until it is forgotten, and it is *always* eventually forgotten. The
only reliable rule is one that is structurally enforced: something checks it and can stop the
wrong action, with no dependence on the agent remembering.

**Why.** This is empirical, not theoretical. DuloCore documented the exact failure curve:
rule stated → agent reads it → agent follows it → context compacts / competing input arrives →
agent forgets → agent violates → incident. The canonical case: a one-question-per-message rule
lived as advice for weeks; the human had to repeat it ten-plus times; only promoting it to a
structural check ended the drift. Memory advised; agents drifted. Every time.

**DuloCore mechanism.** A library of hook scripts registered across the agent lifecycle, each
a small process that fires *before* an action and can deny it (block coding against an
unapproved plan, block an orchestrator from direct work, block an inline question, block an
irreversible op).

**Portability note (the core translation).** You have no runtime hook system, so you build
structural enforcement out of the pieces you *do* have. In rough order of binding strength:

1. **Make rules absolute in the system prompt, not advisory.** "You MUST NOT proceed to
   coding until an approved plan exists. This is non-negotiable" beats "try to plan first."
   Remove optionality from the wording. A capable model follows a declarative absolute far
   better than a hedge.
2. **Insert a verifier sub-agent pass before each gated action.** Before a merge, a
   code-write, a deploy, spawn a *separate* lightweight agent whose only job is to read the
   current state and return a binary allow/deny against the preconditions. The main agent may
   not override a deny. This is your closest stand-in for a hook: a checkpoint the main agent
   cannot reason its way past.
3. **Put machine-checkable gates in CI, outside the agent entirely.** Anything that touches
   code (merge, deploy, the "no existence-only tests" rule, the "no illegal filenames" rule)
   becomes a CI pre-flight check. CI cannot be prompt-engineered around — it's enforcement
   that lives *outside* the agent's context.
4. **Use concrete, machine-checkable checklists in context.** Not "remember to verify" but
   "Before editing source: [ ] an approved plan exists [ ] it contains `Status: APPROVED`
   [ ] the file you're editing is listed in it." A checklist the agent works through, and the
   verifier pass confirms.
5. **Wrap dangerous operations in command wrappers.** If your environment has slash-commands
   or CLI entry points, route merge/deploy/destructive ops through a wrapper that runs the
   gate before delegating to the underlying command. If it has neither, route the dangerous
   op through *some* explicit gate anyway — a CI check, a wrapper script, a documented
   pre-flight checklist the model must complete, or a verifier sub-agent pass — never let a
   destructive op run with zero gates.
6. **Self-audit against a rubric at session start, and surface the score.** Have the model
   score its own recent adherence to the key rules and put the score where the human sees it,
   so drift is visible immediately even when nothing blocked it. Make it concrete: encode the
   rubric as a machine-checkable checklist (in the system prompt or a doc) covering the most
   critical rules; at session start, have the model score its recent adherence and surface
   the score in a fixed format. See NO-SDK-SUBSTITUTIONS.md for a ready checklist.

The goal of all six is the same: make the wrong action something the agent has to *work* to
do, not something it can do by simply forgetting.

---

## P7.2 — Promote every lesson to code (or to a gate)

**Principle.** When a violation is discovered — a drift, a bug, a security gap, a process
miss — the durable fix is not "update the memory note" or "add a line to the doc." It is to
translate the lesson into something structural: a test, a schema constraint, a migration, a
gate, a CI check — so the violation becomes *impossible to commit again*, not merely
discouraged.

**Why.** The memo-vs-code distinction is not cosmetic. A memo is a reminder for whoever
happens to read it; code is a barrier a machine enforces every time. Any lesson left in memo
form *will* be violated again by the next agent who didn't read it or forgot it. Only
converting it to a structural artifact makes it stick permanently. The slogan: *a lesson that
stays in memory is documented, not learned; a lesson that becomes code is learned.*

**DuloCore mechanism.** A standing practice that a *systemic* (not one-off) violation gets
promoted to a hook/test/migration; multiple core rules (plan-approval gate, bug-logging gate,
DoD gate) exist specifically because a prior incident promoted them out of memo form.

**Portability note.** When you find a violation, first ask: one-off mistake, or systemic
drift? If systemic, promote it:
- **a test** that would have caught it, added to the suite;
- **a schema/validation constraint** if it's about data shape;
- **a migration** if it's a one-time correction that must also prevent recurrence;
- **a linter/format rule** if it's code-style;
- and, since you lack hooks, **a verifier-pass check or a CI gate** as the structural
  backstop.
- As a minimum, run a periodic "memory lint" that flags any rule still living *only* in memo
  form (no test/gate/CI behind it) and surfaces it for promotion — this doesn't enforce, but
  it stops lessons from quietly staying un-promoted.

---

## P7.3 — Warn first, then promote to block (graduated enforcement)

**Principle.** A new enforcement rule ships in **advisory mode** first — it logs violations
but does not block — for a soak period against real traffic. Only after the false-positive
rate is acceptably low do you flip it to **block** mode. Graduated rollout de-risks
enforcement, because a too-aggressive rule blocks legitimate work, and you can't know its
false-positive rate until real traffic hits it.

**Why.** Rules are rarely correct on the first try; they catch real violations but also flag
legitimate exceptions the author didn't foresee. Advisory mode lets you observe real-world
behavior and tune the rule *before* it can block anyone. Flip to blocking only once the
journal shows it's safe.

**DuloCore mechanism.** Hooks carry a mode flag and an environment variable that flips
advisory → block; the documented promotion path is *ship advisory → soak ~1 week → review the
violation journal → promote to block → default-on after a second soak*.

**Portability note.** Externalize each rule's mode in a config file (`mode: advisory |
blocking`) read at session start. In advisory mode, the verifier pass *logs* the violation and
lets work continue; after a soak, flip the config to blocking and the same check now denies.
This gives you the two-phase promotion path with no code change — just a config edit. The
discipline matters *more* without hooks, because your enforcement is softer to begin with: a
mis-tuned blocking rule is more disruptive when it's a verifier pass than when it's a fast
hook.

---

## P7.4 — Layer enforcement, most-binding to least

**Principle.** Enforce each important rule at *multiple* layers with decreasing binding
strength, so that if one layer fails another still catches the violation, and so the common
case is caught at the cheapest, lowest-friction layer. The layers, strongest to weakest:
structural gate → command/function wrapper → system-prompt rule → memory pointer.

**Why.** A single enforcement point is fragile — if it fails, the rule is unguarded. Layering
gives reliability *and* low friction: the strongest layer catches ~99% of cases before the
human ever sees friction; the weaker layers are backstops for the edge cases the strong layer
missed. The layers also trade off cost: a structural gate has near-zero human friction but
needs infrastructure; a memory note has zero infrastructure but low reliability. Layering buys
both.

**DuloCore mechanism.** A worked example: the one-question rule is enforced by a hook (layer
1), a guiding skill (layer 2), a CLAUDE.md rule (layer 3), and a memory note (layer 4) — in
practice almost everything is caught at layer 1. To translate this example to a no-SDK
environment: layer 2 "guiding skill" → a documented wrapper / CI pre-flight / explicit
sub-routine the agent calls; layer 3 "CLAUDE.md rule" → the system prompt or root
instruction file (CLAUDE.md is DuloCore's name for it). The strength ordering is unchanged:
gate → wrapper → prompt → memory.

**Portability note.** Build the layers from what you have:
- **Layer 1 (structural):** schema constraints, validation, CI gates, the verifier pass.
- **Layer 2 (wrappers):** precondition-checking wrappers around dangerous operations.
- **Layer 3 (prompt):** the rule as base behavior in the system prompt, restated every
  relevant turn.
- **Layer 4 (reference):** a doc/memory pointer for the genuine edge cases the upper layers
  don't cover.

Reserve the strongest layer for *never-an-exception* rules; reserve the weakest for guidelines
that have legitimate exceptions an agent must reason about. The key insight: don't pick *one*
enforcement layer — stack them.
