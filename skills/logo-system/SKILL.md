---
name: logo-system
description: "Creates and iterates strategic logo systems from an approved Brand Concept Brief and Design System Spec. Use when exploring logo routes, redesigning an unsatisfactory mark, refining a monogram or wordmark, producing SVG logo variants, testing app icons and lockups, comparing logo directions, or creating a Logo System Exploration Package before visual-world, brand-guidelines, or identity-deck work."
---

# Logo System

## Overview

Use this skill to make the logo a deliberate, testable part of the brand system. Work vector-first and preserve a clear audit trail from concept route to selected mark.

## Pipeline Role

Sequence:

1. `brand-concept`
2. `design-system`
3. `logo-system`
4. `visual-world`
5. `brand-guidelines`
6. `identity-deck`

Required upstream artifacts:
- `Brand Concept Brief`
- `Design System Spec`

Optional inputs:
- an existing mark, lockup, SVG, sketch, reference image, or user feedback
- `Visual World Direction` when testing the mark in a defined brand world

Output:
- `Logo System Exploration Package`
- proposed vector assets and previews when asset creation is requested

Do not treat a proposed logo as approved. For a downstream artifact that uses a logo prominently, require a selected direction from this skill or make the proposed status conspicuous.

## Workflow

1. Read the concept, design system, and any current logo assets. Separate fixed constraints from variables the user wants to change.
2. Choose a mode:
   - **Explore**: create 2-4 distinct routes if no viable direction exists.
   - **Iterate**: create 2-4 controlled variants when a direction exists but needs refinement.
3. Define the symbolic logic, construction rule, and anti-patterns before drawing assets.
4. Build the route or variant set. Make primary marks editable SVGs when producing assets.
5. Test every candidate in the practical contexts in `references/logo-spec.md`.
6. Compare candidates against the decision criteria, recommend one, and record the result in a `Logo System Exploration Package`.
7. Run another named iteration only after capturing what to keep, what to change, and what to test. Read `references/iteration-loop.md` for this mode.
8. Once a direction is selected, create or update the mark, lockup, reverse, one-color, app-icon, and small-size variants. Handoff the selected direction downstream.

Read `references/logo-spec.md` for construction, asset, and testing requirements. Read `references/iteration-loop.md` whenever changing an existing logo or incorporating feedback.

## Exploration Rules

For open exploration, generate meaningfully different logo methods, not cosmetic variations. Each route must state:
- route name
- symbolic logic tied to the brand thesis
- construction rule
- intended wordmark behavior
- likely strengths and risks

Default to three routes. Use fewer only when the user has already constrained the method.

Prefer:
- one dominant symbol or construction method
- geometry that works at favicon size
- marks that can live with or without a wordmark
- visual logic that reinforces the product metaphor
- calm, ownable forms over decorative complexity

Avoid:
- generic initial mashups with no meaning
- literal category clipart
- AI sparkles, brains, clouds, rockets, or circuit noise unless the concept clearly earns them
- details that collapse below 20px
- a wordmark treated as a substitute for missing symbol logic

## Iteration Rules

When the user gives feedback on an existing logo, do not restart from unrelated routes unless they explicitly ask to replace the concept.

Capture three statements before drawing:
- **Keep**: what remains true about the current direction
- **Change**: the specific visual or symbolic problem to solve
- **Test**: the context most likely to expose success or failure

Change no more than two primary variables in one round, such as geometry, proportion, core treatment, route trace, or wordmark relationship. Keep a versioned record of each round and explain the difference in plain language.

## Vector Asset Requirements

When creating files, produce the relevant proposed assets:
- mark-only SVG
- horizontal lockup SVG
- reverse or light-background SVG
- one-color SVG
- app-icon SVG
- PNG previews at small and presentation sizes

Use an explicit `viewBox`, descriptive `<title>` and `<desc>`, and editable geometric primitives or paths. Do not rasterize a primary mark. If the wordmark depends on a font that is not approved or available, label it as proposed and preserve a fallback direction.

Use image generation for contextual mockups only after a mark direction exists. Do not use generated images as the authoritative logo source.

## Logo System Exploration Package

Use this structure:

```markdown
## Logo System Exploration Package

### Inputs And Constraints
- Brand thesis:
- Core metaphor:
- Existing asset status:
- Keep:
- Change:
- Test:

### Directions Or Variants
| ID | Name | Symbolic logic | Construction | Wordmark behavior | Strength | Risk |
|---|---|---|---|---|---|---|
| A | | | | | | |

### Selected Direction
- Status: exploratory / proposed / selected for development / approved
- Rationale:
- Primary mark:
- Lockup:
- App icon:
- One-color behavior:

### Usage Tests
- 16-20px:
- 32px:
- Light and dark backgrounds:
- Product UI:
- Wordmark relationship:
- Distinctiveness:

### Asset Manifest
- Files:
- Preview files:
- Font status:
- Open decisions:

### Downstream Handoff
- Visual-world:
- Brand-guidelines:
- Identity-deck:
```

## Handoff Rules

For `visual-world`, provide the selected mark, lockup, app icon, color behavior, and asset status.

For `brand-guidelines`, provide clear space, minimum size, background behavior, one-color behavior, misuse rules, and approved-versus-proposed status.

For `identity-deck`, provide the rationale, construction logic, comparison story, and application tests that make the logo explanation credible.
