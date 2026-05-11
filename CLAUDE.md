# CLAUDE.md

Entry-point briefing for Claude Code (and other AI coding agents) on this repo.

## Project

**Vibe-Workflow** — open-source node-based AI workflow builder for image and video generation. Next.js + JavaScript client in `client/` (port 3000), FastAPI + Python 3.13 server in `server/` (port 8000), and a shared `workflow-builder` UI library (ReactFlow-based) in `packages/`. Generation is powered by **MuAPI** (Vadoo AI) — a single provider.

This repo is a private solo-maintainer copy of [SamurAIGPT/Vibe-Workflow](https://github.com/SamurAIGPT/Vibe-Workflow) (MIT). We track upstream via the `upstream` git remote and never push back.

## Git workflow — read first

**Before running any git command beyond `status` / `log` / `diff`, read [GIT-WORKFLOW.md](./GIT-WORKFLOW.md).** It is the single source of truth. Do not improvise on branch names, merge strategies, push targets, or tag formats.

## Environment

The single provider API key `MU_API_KEY` lives in `.env` files (gitignored). Two locations:
- `./.env` — read by Docker Compose, passes `MU_API_KEY` into the `server` container via `${MU_API_KEY}` interpolation.
- `./server/.env` — read by `python-dotenv` from `server/app/main.py` when running the FastAPI server directly (no Docker).

When adding new env vars, update `.env.example` and `server/.env.example` to match.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.