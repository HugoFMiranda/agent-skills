# Custom Codex Skills

This repository stores custom Codex skills that can be reused across projects.

## Layout

Skills are grouped by collection:

```text
documentation-skills/
  skill-doc-research/
    SKILL.md
  skill-doc-router/
    SKILL.md
  skill-doc-write/
    SKILL.md
```

Each skill directory should contain a `SKILL.md` file. Add supporting files next to it when needed, such as `scripts/`, `templates/`, `assets/`, or `references/`.

## Add A Skill

Create a new directory and write its instructions:

```bash
mkdir -p my-skill-collection/my-new-skill
$EDITOR my-skill-collection/my-new-skill/SKILL.md
```

A minimal `SKILL.md` should include:

```markdown
# Skill Name

Use when ...

## Instructions

1. ...
```

## Install Locally

To make a skill available to Codex, copy or symlink it into `$CODEX_HOME/skills`.

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
ln -s "$PWD/documentation-skills/skill-doc-router" "${CODEX_HOME:-$HOME/.codex}/skills/skill-doc-router"
```

Use separate links for each skill you want enabled.

## Commit Changes

```bash
git status
git add .
git commit -m "Add custom skill"
```
