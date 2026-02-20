# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**Synkra AIOS** (`@aios-fullstack/core` v4.31.1) — a meta-framework that orchestrates AI agents to handle full-stack development workflows. The core package lives in `.aios-core/`.

## Commands (run from `.aios-core/`)

```bash
npm run build          # Build via ../tools/build-core.js
npm test               # Unit + integration tests
npm run test:unit      # jest tests/unit
npm run test:integration  # jest tests/integration
npm run lint           # ESLint
npm run typecheck      # tsc --noEmit
```

**Single test:** `jest tests/unit --testNamePattern="pattern"`

All three gates (lint, typecheck, tests) must pass before marking a story complete.

## Architecture: 4-Layer Hierarchy

```
infrastructure/   ← base layer (git, PM adapters, validators, template engine)
    ↑
core/             ← runtime (config cache, elicitation engine, session, orchestration, IDS, quality-gates)
    ↑
development/      ← agent personas (YAML), 115+ task definitions, 7 workflows
    ↑
product/          ← PM assets (52+ templates, checklists, reference data)
```

No circular dependencies between layers. Each layer may only import from layers below it.

## Agent System

Agents are activated with `@agent-name`; commands use `*prefix`:

| Agent | Exclusive authority |
|-------|-------------------|
| `@devops` | `git push`, `gh pr create/merge`, MCP management |
| `@pm` | `*execute-epic`, `*create-epic`, spec pipeline |
| `@po` | `*validate-story-draft` (10-point checklist) |
| `@sm` | `*draft` / `*create-story` |
| `@dev` | Implementation (YOLO / Interactive / Pre-Flight modes) |
| `@qa` | QA gate (7 checks), QA loop (max 5 iterations) |
| `@architect` | Architecture decisions, complexity scoring |
| `@data-engineer` | DDL, query optimization, RLS policies |
| `@aios-master` | Framework governance, can override all boundaries |

**@dev can run:** `git add/commit/status/branch/checkout/merge/stash/diff/log`
**@dev cannot run:** `git push` or any `gh pr` command — delegate to `@devops`.

## Story Development Cycle

All code starts with a story in `docs/stories/{epicNum}.{storyNum}.story.md`.

```
@sm *draft → @po *validate (GO ≥7/10) → @dev implements → @qa gate → @devops push
```

Status progression: `Draft → Ready → InProgress → InReview → Done`

Story sections editable by role:
- Title / AC / Scope: **@po only**
- File List / checkboxes / Dev Notes: **@dev**
- QA Results: **@qa only**
- Change Log: any agent (append-only)

## Key Configuration

- `.aios-core/core-config.yaml` — framework behavior (PRD path, story path, cache TTLs)
- `.aios-core/constitution.md` — non-negotiable principles (CLI First, Agent Authority, No Invention, Quality First)
- `.aios-core/data/entity-registry.yaml` — IDS entity registry

## IDS Decision Hierarchy

Before creating anything new: **REUSE (≥90% match) > ADAPT (60–89%, <30% changes) > CREATE (full justification + register within 24h)**.

## Module Exports

Entry points: `index.js` (CJS), `index.esm.js` (ESM), `index.d.ts` (types).

Key exports: `ConfigCache`, `globalConfigCache`, `loadAgentConfig`, `ElicitationEngine`, `SessionContextLoader`, `ContextDetector`, `YAMLValidator`.

## Debug

```bash
export AIOS_DEBUG=true
tail -f .aios/logs/agent.log
```
