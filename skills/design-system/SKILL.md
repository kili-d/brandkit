---
name: design-system
description: "Creates broad design-system specifications for bootstrapped brands, including logo-system logic, color tokens, typography, layout, UI styling, iconography, imagery, motion tone, component behavior, and artifact styling. Use after brand-concept or when a Brand Concept Brief exists, and before logo-system, visual-world, brand-guidelines, or identity-deck."
---

# Design System

## Overview

Use this skill to convert a `Brand Concept Brief` into a practical identity and interface system. The result should be specific enough to guide logos, websites, slides, docs, product UI, and launch mockups.

## Pipeline Role

This skill follows `brand-concept` and feeds `logo-system`, `visual-world`, `brand-guidelines`, and `identity-deck`.

Required upstream artifact:
- `Brand Concept Brief`

Output:
- `Design System Spec`

If the concept brief is missing, first use `brand-concept` to create one. If the user only gives a name, do not jump directly into colors and fonts; establish the concept route first.

## Workflow

1. Read or create the `Brand Concept Brief`.
2. Translate the concept route into visual principles.
3. Define logo-system direction before decorative style.
4. Select color, type, layout, imagery, icon, and UI rules that express the concept.
5. Specify role-mapped tokens and usage behavior, not just mood words.
6. Emit a `Design System Spec` with clear downstream notes.

Read `references/system-spec.md` when creating a full system, comparing options, or applying the system to product/UI artifacts.

## System Standards

Prefer:
- one dominant visual idea
- restrained color architecture
- typography with clear roles
- role-mapped color tokens
- logo logic tied to brand meaning
- layouts that can scale into decks, interfaces, and docs
- repeatable UI and artifact patterns
- proposed-vs-approved status for logos, fonts, colors, and assets

Avoid:
- style-only systems detached from positioning
- generic purple AI gradients
- unrelated icon sets
- too many accents
- fake sophistication through tiny unreadable text
- logo directions that cannot become an app icon or small mark

## Design System Spec

Use this structure:

```markdown
## Design System Spec

### Inputs
- Based on Brand Concept Brief:
- Concept route:
- Core metaphor:

### Identity Principles
- Principle 1:
- Principle 2:
- Principle 3:

### Logo System
- Primary mark idea:
- Wordmark direction:
- Construction logic:
- Variants:
- Usage behavior:
- Avoid:

### Color System
- Base:
- Primary accent:
- Secondary accent:
- Neutrals:
- Semantic colors:
- Role mapping:
- Accessibility notes:
- Application notes:

### Typography
- Display:
- Headings:
- Body:
- Mono or utility:
- Hierarchy notes:

### Layout And Composition
- Grid:
- Spacing:
- Density:
- Corners and borders:
- Image/text rhythm:

### UI And Components
- Surface style:
- Buttons and controls:
- Cards or panels:
- Navigation:
- Data or dashboard treatment:
- Empty/loading states:

### Imagery And Iconography
- Image direction:
- Icon language:
- Texture or material:
- Illustration stance:

### Motion And Interaction
- Motion personality:
- Transitions:
- Feedback states:

### Artifact Styling
- Slides:
- Docs:
- Social:
- Web:
- Product:

### Downstream Guidance
- Visual-world prompts should emphasize:
- Guidelines must codify:
- Identity deck should showcase:
```

## Dependency Gates

Before `logo-system`, the spec must include identity principles, logo opportunities, palette behavior, typography roles, and anti-patterns.

Before `visual-world`, the spec must include logo direction, palette, type, layout, and imagery.

Before `brand-guidelines`, the spec must include enough token detail to become usage rules: proposed or approved values, role mapping, accessibility notes, and usage constraints.

Before `identity-deck`, the spec must include the identity principles and system applications that can become slides.
