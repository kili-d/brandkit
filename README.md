# Brandkit

A cohesive set of Codex agent skills for creating a brand concept from scratch and carrying it through a usable visual identity.

## Included skills

1. `brand-concept` - positioning, audiences, naming rationale, concept routes, and the Brand Concept Brief.
2. `design-system` - colors, typography, layouts, UI behavior, iconography, imagery, and motion direction.
3. `logo-system` - vector-first logo exploration, controlled iteration, lockups, app icons, and production checks.
4. `visual-world` - premium brand-kit boards, launch mockups, campaigns, and presentation-ready visual direction.
5. `brand-guidelines` - formal guidance for consistent application across artifacts and interfaces.
6. `identity-deck` - strategic brand identity and visual-system presentations.

## Workflow

`brand-concept` -> `design-system` -> `logo-system` -> `visual-world` -> `brand-guidelines` -> `identity-deck`

Each skill states its required upstream inputs and expected handoff artifacts, so the system can be used end to end or at a specific point in an existing brand process.

## Install

Copy one or more directories from [`skills/`](skills) into `~/.codex/skills/`. Restart Codex or begin a new task to make newly added skills available.

## Structure

```text
skills/
  <skill-name>/
    SKILL.md
    agents/openai.yaml
    references/
```
