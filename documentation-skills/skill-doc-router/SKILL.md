---
name: skill-doc-router
description: Detect documentation work and route it to the right documentation workflow. Use when Codex receives a docs request, documentation validation request, documentation improvement request, or any prompt involving creating, editing, auditing, verifying, or improving project documentation; route to create, edit, or verify and hand off to skill-doc-research and skill-doc-write as appropriate.
---

# Skill Doc Router

## Goal

Detect documentation work and route it to `create`, `edit`, or `verify`.

## When To Route

Route when the user asks for:

- a documentation request;
- a documentation validation or correctness request;
- a documentation improvement, cleanup, rewrite, or update request.

## Route Decision

Choose exactly one route:

- `create`: no relevant docs exist yet, or the user asks for new documentation.
- `edit`: relevant docs exist and the user asks for changes, updates, improvements, or additions.
- `verify`: the user asks about correctness, truthfulness, audit, validation, fact-checking, or whether docs match the project.

If the request contains both verification and editing, choose `verify` first unless the user explicitly asks to apply fixes immediately after verification.

## Handoff

Use these workflows:

- `create`: use `$skill-doc-research`, then `$skill-doc-write`.
- `edit`: use `$skill-doc-research`, then `$skill-doc-write`.
- `verify`: use `$skill-doc-write`.

Reasoning:

- `create` and `edit` need fresh or updated evidence before writing.
- `verify` checks docs against existing research evidence and should not invent missing facts.

## Execution Rules

Must:

- Identify the route before doing documentation work.
- State the selected route briefly when useful.
- Follow the handoff order exactly.
- Preserve the stricter rules of the downstream skill.

Must not:

- Write docs directly when the route requires research first.
- Skip `$skill-doc-research` for `create` or `edit`.
- Treat a verify request as an edit unless the user asks for fixes.
- Resolve unknowns outside the downstream skill rules.

## Examples

- "Create documentation about queue workers" -> `create` -> `$skill-doc-research` -> `$skill-doc-write`
- "Edit this setup doc to include Redis" -> `edit` -> `$skill-doc-research` -> `$skill-doc-write`
- "Verify this documentation is truthful" -> `verify` -> `$skill-doc-write`
- "Audit these docs and tell me what is wrong" -> `verify` -> `$skill-doc-write`
