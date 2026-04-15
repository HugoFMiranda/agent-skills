---
name: skill-doc-write
description: Create, edit, or verify project documentation from existing research evidence. Use when Codex is asked to write, update, review, audit, or validate docs such as implementation, API, architecture, setup, workflow, troubleshooting, upgrade, usage, FAQ, or known-issues documentation, and the work must be grounded in docs/_research, _research, or ASSISTANCE.md evidence.
---

# Skill Doc Write

## Priority

Prefer correctness over completeness. Omit unsupported claims when possible.

## Scope

Use these path conventions when they exist:

- Docs: `docs/**`
- Research: `docs/_research/**` or `_research/**`
- Assistance: `ASSISTANCE.md`

Supported doc types:

- Developer docs: implementation, API, architecture
- Maintenance docs: setup, workflow, troubleshooting, upgrade
- Support docs: usage, FAQ, known issues

## Workflow

1. Read the relevant research first.
   - Search `docs/_research/**` and `_research/**`.
   - Read `ASSISTANCE.md` when present.
   - Treat research notes as the source of truth for docs work.

2. Map claims before writing.
   - For each important claim in the target doc, find supporting research evidence.
   - Prefer `VERIFIED` facts.
   - Include `ASSUMPTION` or `UNVERIFIED` facts only when the uncertainty is useful to readers and clearly marked.

3. Handle blocking unknowns.
   - Do not resolve blocking unknowns by guessing.
   - Do not finalize sections whose core claims depend on blocking unknowns.
   - Point to `ASSISTANCE.md` or add a concise note there if the blocking unknown is not already recorded.

4. Write concise structured docs.
   - Keep sections focused on user tasks and decisions.
   - Use direct language.
   - Avoid background that is not needed to complete the task.
   - Preserve doc-to-research traceability with comments, footnotes, source notes, or nearby references when the repo’s docs style supports it.

5. Verify before finishing.
   - Re-check important claims against research evidence.
   - Remove or qualify unsupported claims.
   - Ensure the document does not contradict research.

## Traceability

Important claims must trace back to research evidence. Use the least intrusive traceability format that fits the existing docs:

```markdown
<!-- research: docs/_research/topic.md -->
```

or:

```markdown
Source research: `docs/_research/topic.md`
```

When editing existing docs that do not use visible source notes, keep traceability in the final response by listing changed sections and their research files.

## Inclusion Rules

Use facts by status:

- `VERIFIED`: include when relevant.
- `ASSUMPTION`: include only with explicit uncertainty, such as "appears to", "likely", or "based on current evidence".
- `UNVERIFIED`: omit unless documenting a known unknown, gap, or limitation.

Do not include a claim when:

- no research evidence exists;
- research contradicts it;
- the only source is unsupported prose in an existing doc;
- a blocking unknown affects the claim.

## Rules

Must:

- Use research as the source of truth.
- Include verified facts.
- Keep doc-to-research traceability.
- Reflect `ASSUMPTION` and `UNVERIFIED` statuses when included.
- Omit unsupported claims when possible.
- Verify important claims against research evidence.

Must not:

- Invent facts.
- Bypass research.
- Resolve blocking unknowns by guessing.
- Contradict research.
- Treat completeness as more important than correctness.

## Completion Criteria

Finish only when:

- docs are concise and structured;
- important claims are traceable to research evidence;
- unsupported facts are omitted or clearly marked;
- blocked sections are not finalized.
