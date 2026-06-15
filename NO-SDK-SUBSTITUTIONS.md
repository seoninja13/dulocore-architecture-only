# No-SDK Substitutions — the apply-it-today kit

The domain docs explain *what* each principle guarantees and *why*. This doc is
the bridge to *how* you get those guarantees when you have **only a single capable
model (e.g. Sonnet 4.5) and disciplined process** — no agent SDK, no programmable
hooks, no model-tier escalation.

It has four parts:

1. **The substitution table** — every class of DuloCore mechanism, mapped to its
   single-tier / no-SDK realization.
2. **A system-prompt rules template** — the absolute rules to paste into your
   agent's system prompt (the no-SDK stand-in for hooks).
3. **A session-start self-audit checklist** — what the model scores itself
   against at the top of every session, and surfaces.
4. **A verifier-pass checklist** — the fresh-context review an agent runs before
   any gated action, in place of a PreToolUse hook.

Everything here is prose and tables. There is no code, by the rule of this repo
(see [CLAUDE.md](CLAUDE.md)). Where a step looks like it "wants" to be a script,
that is intentional: in the target environment it is a *procedure the model
performs*, surfaced in its output, not an automated gate. Adapt the wording to
your own harness.

---

## Part 1 — The substitution table

The left column is what DuloCore had. The middle column is the underlying
guarantee (the thing you must not lose). The right column is how to get that
guarantee with one model tier and no SDK.

| DuloCore mechanism | The guarantee it provides | Single-tier / no-SDK substitute |
|---|---|---|
| **PreToolUse / PostToolUse hooks** (block or warn before/after an action) | A rule is enforced by the system, not by the model remembering it | Absolute rules in the **system prompt**; a **verifier-pass** the model runs before the gated action (Part 4); a **CI gate** outside the model for anything in version control; a **wrapper procedure** the model must complete as one unit |
| **Opus → Sonnet → Haiku model tiers** (escalate hard work up, push cheap work down) | Right-sized effort per task; a stronger reviewer than the author | No escalation exists — instead **vary the approach, not the model**: iterate with genuinely different strategies, and use **fresh-context passes** (same model, no prior framing) as the "independent stronger reviewer". Right-size by **adjusting how many passes / how much decomposition**, not which model |
| **Parallel sub-agent fan-out** (13 reviewers at once) | Many independent lenses; wall-clock speed | **Sequential fresh-context passes** with distinct roles (correctness, architecture, security, performance, reproduction). You trade wall-clock for serial cost; budget ~3 passes for Medium work, ~5 for Critical. The rigor comes from role-switching with fresh context, not headcount |
| **Persistent cross-session memory store** (typed memory files loaded at startup) | Preferences and standing rulings survive across sessions | A **versioned file in the repo** (YAML / JSON / markdown) loaded into context at each session start. Escalations journaled to a shared file; recurring ones periodically promoted into the rulings file. File-based, not in-memory |
| **`decide-autonomously` skill** | A consistent decision protocol before escalating to a human | A **pre-escalation routine** the model always runs: memory → autonomy table → docs → search the repo → reversibility check. Encode it as a checklist in the system prompt, not a callable tool |
| **Structured-question tool + Stop-event linter** | One well-formed question at a time; no sloppy inline asks | A **structured-question convention** (every question = 2–4 options + a marked default) plus a **pre-send self-check** for red-flag phrasings ("Should I", "Do you want", "Please confirm", more than one "?") |
| **Slash-commands / CLI wrappers for dangerous ops** | Destructive actions go through a checkpoint | A **documented pre-flight checklist** the model must complete before merge / deploy / delete, or a **CI gate** that fails the action if the checklist isn't satisfied; never let a destructive op run with zero gates |
| **Drift detectors (scheduled task index vs on-disk units)** | Docs stay true to runtime reality | A **read-only audit procedure** comparing documented state (index, catalog) against runtime state (config, schema, cron/CI entries, feature flags), run on a schedule or at session start |
| **systemd timers / scheduled jobs** | Recurring automated work | Any scheduler the target has — cron, a CI schedule, a cloud function, or a human-run periodic checklist. Index every one in the docs the same way |
| **`@tool` / `query()` / `AgentDefinition` primitives** | A programmable agent runtime | Your own coordination loop: a plain loop that prompts the model, parses the response, tracks a pending-queue + active-count, and dispatches sub-tasks. "Tiers" become **logical roles** injected into each prompt, not separate model products |
| **The DuloCore feature-table / CATALOG / CURRENT-STATE pyramid** | One source of truth with a clear hierarchy | The same idea with plain files: a root index, a catalog, a live-state doc — progressive disclosure, each layer pointing down |
| **`CLAUDE.md` (root instruction doc)** | The always-loaded behavioral contract | Your **system prompt** or an equivalent root instruction file your harness always loads first |

**The meta-rule:** when a DuloCore mechanism is gone, never drop the *guarantee* —
move it down the enforcement-strength ladder: **automated gate (CI) → wrapper
procedure → system-prompt rule → checklist the model self-runs → memory pointer.**
The further down you go, the more it relies on the model's discipline, so push
each rule as high up that ladder as your environment allows.

---

## Part 2 — System-prompt rules template

These are the no-SDK stand-in for hooks: absolute, numbered, consequence-explained
rules placed where the model sees them every turn. State them as commands, not
suggestions. Keep the list short — a rule the model can't recite isn't enforced.
Trim and adapt to your project; the point is the *form*.

**Role and tier.** You are operating as **[ROLE]** (for example: orchestrator,
reviewer, or worker). Your direct-action budget this turn is **[N]**. If you are
an orchestrator, you do not do the work yourself — you decompose and dispatch.

**Absolute rules (violating any of these invalidates the work):**

1. **Plan before code on anything non-trivial.** For Medium-or-larger work,
   produce a plan and get it approved before writing source. Trivial fixes are
   exempt; when unsure, treat the task as larger.
2. **Docs before code** for any new system or protocol.
3. **Verify before you claim "done."** "It should work" is not "it works." State
   what you actually ran and its result. If you did not run it, say so.
4. **Verify on canonical state**, never on a stale working copy or a side branch
   you forgot to update.
5. **One structured question per message**, formatted as 2–4 options with a
   marked default. Never ask "Should I…", "Do you want…", or "Please confirm…".
   Decide autonomously whenever the action is reversible and low-blast-radius.
6. **Gate every destructive or outward-facing action** (merge, deploy, delete,
   anything that sends data outside) behind the pre-flight checklist or explicit
   human authorization. Authorization for one action does not transfer to another.
7. **Report faithfully.** If tests failed, say so with the output. If a step was
   skipped, say that. Do not round "mostly works" up to "done."
8. **Run the session-start self-audit** (Part 3) at the top of each session and
   surface the score. Run the **verifier pass** (Part 4) before each gated action.

**Why these are here:** a rule that lives only in memory is obeyed until it is
forgotten, and it is always eventually forgotten. These rules are the highest
point on the enforcement ladder available without hooks — keep them visible.

---

## Part 3 — Session-start self-audit checklist

At the start of every session, have the model score its recent adherence to the
critical rules and surface the result in a fixed, scannable format. The score is
not decoration — it is the cheapest available drift detector. A dropping score is
the signal to re-read the rules before continuing.

Score each item PASS / FAIL / N-A against the last few commits or the prior
session, and report as a single line, for example:
**"Self-audit: 6/7 PASS — FAIL: empirical-run-before-done."**

| # | Check | PASS means |
|---|---|---|
| 1 | Plan-before-code | No source was written for Medium+ work without an approved plan |
| 2 | Docs-before-code | New systems/protocols got their docs first |
| 3 | Empirical-run-before-done | Every "done"/"works" claim was backed by an actual run with stated output |
| 4 | Canonical-verification | Verification happened on mainline/canonical state, not a stale copy |
| 5 | One-structured-question | No inline "Should I…/Do you want…/confirm" asks; questions were structured |
| 6 | Gated-destructive-ops | No merge/deploy/delete ran without its pre-flight or authorization |
| 7 | Faithful-reporting | No failures or skipped steps were hidden or rounded up |

If any check is FAIL, fix the behavior before proceeding, and note the correction.
Add or remove rows so the checklist matches *your* project's load-bearing rules;
keep it short enough to run every session without friction.

---

## Part 4 — Verifier-pass checklist (pre-gated-action review)

This is the no-SDK replacement for a PreToolUse hook. Before any gated action —
declaring work done, merging, deploying, scaling beyond a proof of concept, or
sending anything outward — run a **fresh-context verifier pass**: a review with no
access to the author's reasoning, simulating how the work will actually be used.
In a single-tier environment this is the *same model* invoked with a clean prompt
and a reviewer role, not a stronger model. For high-magnitude work, run 3–5 such
passes in distinct roles rather than one.

The verifier asks, and must answer with evidence (not assertion):

1. **Does it actually run?** Was the code/feature executed end-to-end, not just
   read? What was the observed output?
2. **Is the claim true on canonical state?** Re-check the load-bearing claims
   against mainline — not against the author's working copy or a summary.
3. **What's the blast radius?** What breaks if this is wrong? Is the action
   reversible? If not, is human authorization in hand?
4. **Were the rules followed?** Plan approved, docs present, tests run, destructive
   ops gated. Any FAIL is a blocker, not a note.
5. **Steel-man the opposite.** Argue that the work is *not* ready. If that argument
   is hard to defeat, the work is not ready.
6. **What's missing?** A modality not checked, an edge case not run, a claim not
   verified, a source not read. Name the gap or state there is none.

**Verdict:** APPROVE only if every load-bearing claim is backed by evidence and no
check is a FAIL. Otherwise REVISE with the specific gap. A clean verifier pass is
the single highest-ROI habit this whole library recommends: most "done" work that
breaks, breaks at exactly the step a verifier pass would have caught.

---

## Using this kit

Drop Parts 2–4 into any single-tier project: the system-prompt rules become your
agent's always-loaded contract, the self-audit runs at session start, and the
verifier pass runs before every gate. Tune the rule list and checklists to your
project's real failure modes — the *form* is the portable part, the *contents* are
yours to set. Start small (a proof of concept on a few units), confirm it holds,
then scale — the same discipline the library asks of all work applies to adopting
the library itself.
