---
name: skill-doc-research
description: Gather evidence for truthful project documentation. Use when Codex is asked to create, edit, verify, audit, or research documentation about a project, including prompts like "Create documentation about...", "Edit this documentation...", "Verify this documentation...", "document this feature", "check if these docs are true", or any documentation task that requires code, config, or existing-doc analysis before writing.
---

# Skill Doc Research

## Purpose

Gather and preserve evidence for documentation. Produce research notes, not polished documentation.

## Scope

Use these path conventions when they exist:

- Docs: `docs/**`
- Research: `docs/_research/**` or `_research/**`
- Assistance: `ASSISTANCE.md`

Use these source categories:

- `code`: application source, tests, migrations, scripts, routes, models, services
- `config`: config files, env examples, build files, CI, package manifests
- `docs`: existing documentation and research notes

## Workflow

1. Read relevant existing research first.
   - Search `docs/_research/**` and `_research/**`.
   - Reuse prior verified findings when still supported by source evidence.

2. Extract facts from primary sources.
   - Prefer code and config over prose docs.
   - Use existing docs only as claims to verify unless they cite primary evidence.
   - Record exact file paths and line numbers where practical.

3. Classify each important claim.
   - `VERIFIED`: direct evidence supports it.
   - `ASSUMPTION`: evidence suggests it, but some context is inferred.
   - `UNVERIFIED`: no adequate evidence found.

4. Record reasoning.
   - Explain how the evidence supports the fact.
   - Keep reasoning short and concrete.
   - Mark inference explicitly.

5. Handle unknowns.
   - Blocking unknowns: record in `ASSISTANCE.md` with the question, affected doc/topic, and what evidence is missing.
   - Non-blocking unknowns: record in the research note with `status: UNVERIFIED` or `status: ASSUMPTION`.

6. Update research, not final docs.
   - Add or update the matching research note under `docs/_research/` or `_research/`.
   - If no matching note exists, create a focused one named after the topic.
   - Do not write, rewrite, or polish user-facing docs while using this skill.

## Research Entry Format

For each important fact, include at least:

```markdown
## Topic

- fact: ...
  evidence:
    - path: path/to/file.ext:line
      source: code|config|docs
      note: ...
  reasoning: ...
  status: VERIFIED|ASSUMPTION|UNVERIFIED
```

Also include assumptions and open questions when relevant:

```markdown
## Assumptions

- assumption: ...
  evidence:
    - path: path/to/file.ext:line
      source: code|config|docs
      note: ...
  reasoning: ...
  status: ASSUMPTION

## Blocking Unknowns

- question: ...
  affected_paths:
    - docs/path.md
  missing_evidence: ...
  status: UNVERIFIED
```

## Rules

Must:

- Extract facts.
- Record evidence references.
- Record paths.
- Record reasoning.
- Record assumptions with status.
- Record blocking unknowns.
- Ensure each important fact has evidence or an explicit unknown state.

Must not:

- Invent facts.
- Infer without marking the inference.
- Write final documentation.
- Guess unknowns.
- Treat existing documentation as true without checking primary sources.
