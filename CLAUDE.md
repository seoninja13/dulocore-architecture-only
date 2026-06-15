# CLAUDE.md — Architectural Agentic Principles (standalone)

## THIS REPOSITORY — read this first, every session

**Canonical path (Windows, your machine):** `C:\Users\ivoda\Repos\dulocore-architecture-only`
**Canonical remote:** `github.com/seoninja13/dulocore-architecture-only`

This is the **`dulocore-architecture-only`** repository. It is a **standalone,
code-free principles library** — NOT the DuloCore engine repository.

> **DO NOT confuse this repo with DuloCore.** DuloCore lives elsewhere
> (`/opt/dulocore` on the VPS, `C:\Users\ivoda\...\dulocore` on Windows) and is a
> 100%-engine-infrastructure codebase with running services, hooks, an agent SDK,
> and source code. **This** repo has none of that. If you find yourself reaching
> for a DuloCore hook, a DuloCore file path, a systemd service, the Claude Agent
> SDK, an Opus/Haiku model tier, or anything that executes — **you are in the
> wrong mental model.** This repo is documentation only.

If the working directory does not end in `dulocore-architecture-only`, stop and
re-orient before doing anything: you may have opened the wrong repo.

## What this repo is

A portable distillation of the architectural and agentic principles originally
proven inside DuloCore, rewritten so they can be applied in a **different
environment** with **no DuloCore dependencies**. The intended target:

- **A single model tier** — e.g. **Sonnet 4.5 only**. No Opus above it, no
  cheaper tier guaranteed below it. "Delegate to a weaker/cheaper model" is not
  available; "escalate to a stronger model" is not available.
- **No agent SDK** — no programmable hooks, no native `@tool` / `query()` /
  `AgentDefinition` primitives, no PreToolUse/PostToolUse enforcement layer.
- **Disciplined process + a capable model** is all you have. The library exists
  to make that enough.

Every principle is stated in a fixed shape: the timeless **idea**, the **why**
(failure mode it prevents), the **DuloCore mechanism** that originally realized it
(named only, never reproduced as code), and a **portability note** that explains
how to get the same guarantee on the single-tier / no-SDK target.

## Hard rules for editing this repo

These are absolute. They define what "this repo" *is* — breaking them turns it
back into a DuloCore artifact.

1. **NO code.** Zero code fences (no triple-backtick blocks), zero scripts, zero
   config files that execute. Prose, tables, and lists only. If you want to show
   "how", describe it in words. (`grep -rn` for triple-backticks must return
   nothing across the `*.md` principle docs.)
2. **DuloCore mechanisms are named, never reproduced.** You may write "DuloCore
   enforced this with a PreToolUse hook." You may NOT paste the hook, its config,
   or a runnable equivalent. The mechanism name is a breadcrumb; the portability
   note is the deliverable.
3. **Every SDK/hook/multi-tier-dependent claim needs a portability note.** If a
   principle leans on something the target environment does not have (hooks,
   Opus, a fan-out primitive, persistent cross-session memory), translate it to
   what the target *does* have. The master translation table is
   [NO-SDK-SUBSTITUTIONS.md](NO-SDK-SUBSTITUTIONS.md).
4. **No DuloCore-only residue a standalone reader can't act on.** A reader who
   has never seen DuloCore must be able to apply every principle. Generic
   examples ("Auth, Database, Frontend, API"), not internal ones ("SEO, Rebate,
   VIDP"). If you name an internal artifact (`CLAUDE.md`, a skill, a task ID),
   attribute it ("DuloCore's name for the root instruction file is CLAUDE.md")
   and give the generic equivalent.
5. **Self-contained.** All links are relative and resolve inside this folder. No
   links into a DuloCore tree. The repo must lift out and stand alone.

## How to read the library (for a new reader)

1. [README.md](README.md) — framing and the one idea under everything
   ("structural enforcement beats agent discipline").
2. [PRINCIPLES-MANIFESTO.md](PRINCIPLES-MANIFESTO.md) — the whole map on one page.
3. [NO-SDK-SUBSTITUTIONS.md](NO-SDK-SUBSTITUTIONS.md) — the ready-to-use kit:
   the mechanism→substitution table, a system-prompt rules template, a
   session-start self-audit checklist, and a verifier-pass checklist. This is the
   "apply it today" doc.
4. The eleven domain docs `00`–`10`, drilled into as needed.

## Provenance and lineage

Extracted from DuloCore's documentation corpus on 2026-06-13. DuloCore is the
source of the empirical lessons; this repo is the portable form. Nothing here
depends on DuloCore at runtime — by design, there is no runtime.

If you are an agent operating in DuloCore and you are reading *this* file, you
have almost certainly opened the wrong repository. Return to `/opt/dulocore`.
