# Architectural Agentic Principles

A portable, code-free distillation of the architectural principles that govern a
large multi-agent software system. These principles were extracted from
**DuloCore** — a 100%-engine-infrastructure project built on a multi-tier agent
hierarchy — but they are deliberately stated **without any code, without any
SDK, and without any model-tier assumptions**, so they can be applied in a
different environment.

> **The target environment this library is written for:** a single model tier
> (e.g. **Sonnet 4.5 only** — no Opus above it, no cheaper Haiku tier
> guaranteed below it) and **no agent SDK** (no programmable hooks, no native
> `@tool`/`query()`/`AgentDefinition` primitives). Every principle is therefore
> stated twice: the **timeless idea**, and a **Portability Note** explaining how
> to realize it when you have only a capable model and disciplined process.

---

## How to read this library

Each principle has the same four-part shape:

1. **Principle** — the timeless idea, stated environment-agnostic.
2. **Why** — the specific failure mode it prevents. (A principle you can't tie
   to a failure mode is decoration.)
3. **DuloCore mechanism** — one line naming *how DuloCore happened to implement
   it* (a hook name, a protocol doc, a table). Named only — never reproduced as
   code. This is the part you do **not** copy; it's the part you **replace**.
4. **Portability note** — how to get the same guarantee with one model tier and
   no SDK. This is the part you **do** copy.

## The one idea under all the others

> **Structural enforcement beats agent discipline.**
> A rule that lives only as advice — in a prompt, a doc, or a memory note — is
> obeyed until it is forgotten, and it is always eventually forgotten. The whole
> system is an answer to one question: *how do you make the right behavior the
> path of least resistance, and the wrong behavior something you have to work to
> do?* In an SDK environment the answer is hooks. Without an SDK, the answer is
> gates, verifier passes, checklists, and CI — but the **principle is identical**.

---

## The domains

| # | Domain | What it governs |
|---|--------|-----------------|
| 00 | [Foundational Framing](00-FOUNDATIONAL-FRAMING.md) | The meta-principles that frame everything else — one coherent project theory, principle-vs-mechanism separation. |
| 01 | [Orchestration & Delegation](01-ORCHESTRATION-AND-DELEGATION.md) | Orchestrators don't do the work; tiered hierarchy; parallel-by-default; one responsibility per agent. |
| 02 | [Task Sizing & Decomposition](02-TASK-SIZING-AND-DECOMPOSITION.md) | Score complexity before dispatch; guarantee decomposition to atoms; concurrency limits; cost discipline. |
| 03 | [Workflow & Phase Gates](03-WORKFLOW-AND-PHASE-GATES.md) | Staged workflow (architect→document→plan→code→verify); docs-before-code; magnitude-scaled rigor; phase gates. |
| 04 | [Verification & Definition of Done](04-VERIFICATION-AND-DOD.md) | Staged DoD; verify-before-trust; verify on canonical state; empirical run required; PoC-before-scale; self-validation loop. |
| 05 | [Autonomy & Decision-Making](05-AUTONOMY-AND-DECISION-MAKING.md) | Decide by reversibility & blast radius; default rulings; the work already told you the answer; autonomous-session mode. |
| 06 | [Documentation Discipline](06-DOCUMENTATION-DISCIPLINE.md) | Architecture+Protocol pairing; single source of truth; progressive disclosure; drift detection; docs > memory. |
| 07 | [Enforcement Philosophy](07-ENFORCEMENT-PHILOSOPHY.md) | Structural > discipline; promote every lesson to code; warn-then-block; layered enforcement. **(Hardest to port — read carefully.)** |
| 08 | [Memory & Context](08-MEMORY-AND-CONTEXT.md) | Memory as typed facts; preferences-and-rulings-only; progressive context offload; verify recalled claims. |
| 09 | [Communication & Reporting](09-COMMUNICATION-AND-REPORTING.md) | Single channel to the human; one structured question per message; report faithfully; confirm before irreversible; instance coherence. |
| 10 | [Software Fundamentals Root](10-SOFTWARE-FUNDAMENTALS-ROOT.md) | The ten classical principles every gate is a specialized enforcer of (Pocock 6 + SOLID/DRY/KISS/YAGNI). |
| 11 | [Autonomous Execution](11-AUTONOMOUS-EXECUTION.md) | Running unattended with guardrails — freeze goal/budget/deadline; checkpoint & resume; kill switch; circuit breaker; honor the time box. |
| 12 | [Knowledge-Base Architecture](12-KNOWLEDGE-BASE-ARCHITECTURE.md) | Compile a large fact corpus into a navigable base — raw/compiled/schema layers; pre-compile over query-time synthesis; progressive navigation; lint for decay. |
| 13 | [Closed-Loop Validation](13-CLOSED-LOOP-VALIDATION.md) | Defense-in-depth correctness — layered validation; bounded iteration to a threshold; classify-then-route failures; fresh-attempt escalation; artifact-backed claims. |
| 14 | [Workflow Codification](14-WORKFLOW-CODIFICATION.md) | Stop re-inventing procedures — journal derived workflows, check before re-deriving, promote to canonical homes, keep a durable index. |
| 15 | [Defect Logging](15-DEFECT-LOGGING.md) | No discovered defect is ever lost — log same-session to a typed registry; discoverer owns the entry; verifiable context; severity-as-contract; observable acceptance criteria. |
| 16 | [Rollout Pattern](16-ROLLOUT-PATTERN.md) | Prove before scale — PoC on a few representative units, verify each explicitly, sample real variance, any failure blocks rollout, size the batch to the risk. |
| 17 | [Observability](17-OBSERVABILITY.md) | See what agents are doing — consistent event schema; live per-agent status (upsert, parent-scoped); throttle routine but not boundary events; durable rotation-tolerant cursors; retention; cost-capped enrichment. |
| 18 | [Coordination & Parallel Work](18-COORDINATION-AND-PARALLEL-WORK.md) | Safe concurrency — durable async handoff with fallback+retry; check-then-claim ownership; isolated workspaces + integration gate; group same-resource work; event-driven state; resumable durable steps. |
| 19 | [Operational Lifecycle](19-OPERATIONAL-LIFECYCLE.md) | Keep it honest over time — explicit task graphs + critical path; reversible shadow→warn→block rollout; multi-mode health checks; heartbeat dead-man's switch; auto-regenerated derived docs. |

A condensed, numbered one-page version of everything lives in
[PRINCIPLES-MANIFESTO.md](PRINCIPLES-MANIFESTO.md) — read that first if you want
the whole map in five minutes, then drill into the domain docs.

When you are ready to **apply** the library in a single-tier / no-SDK project,
go to [NO-SDK-SUBSTITUTIONS.md](NO-SDK-SUBSTITUTIONS.md): it holds the master
table mapping every DuloCore mechanism to its no-SDK substitute, plus a
ready-to-use system-prompt rules template, a session-start self-audit checklist,
and a verifier-pass checklist. [CLAUDE.md](CLAUDE.md) states this repository's
identity and the hard rules for editing it (so it is never confused with the
DuloCore engine repo).

---

## Provenance

Extracted from DuloCore's documentation corpus (CLAUDE.md, `Docs/systems/**`,
`Docs/meta/**`) on 2026-06-13. The DuloCore-specific mechanism names are retained
only as breadcrumbs; nothing in this library depends on them. License/usage to be
set when this folder is promoted to its own repository.
