---
name: visual-world
description: "Art-directs premium brand worlds, brand-kit images, logo-system boards, cinematic guidelines boards, launch mockups, campaign imagery, and visual presentation panels. Use after brand-concept, design-system, and logo-system, or when Brand Concept Brief and Design System Spec artifacts exist with a selected logo direction for mark-led work."
---

# Visual World

## Overview

Use this skill to turn a strategy and design system into art-directed visuals: premium brand-kit boards, logo-system presentations, mockups, image prompts, guidelines boards, and visual-world decks.

## Pipeline Role

This skill follows `brand-concept`, `design-system`, and `logo-system` for mark-led work.

Required upstream artifacts:
- `Brand Concept Brief`
- `Design System Spec`

Required for boards, mockups, or presentations that use an actual mark:
- `Logo System Exploration Package` with a selected direction

Output:
- `Visual World Direction`

If upstream artifacts are missing, create them first with `brand-concept` and `design-system`. Do not generate a brand-kit image from a name alone unless the user explicitly asks for a fast speculative concept.

## Workflow

1. Read the concept and design-system artifacts. For mark-led work, read the selected logo package and use its assets and status.
2. Identify the visual mode that best expresses the concept.
3. Define the art-direction thesis before writing prompts.
4. Choose board layout, mockup types, imagery, logo presentation, and texture language.
5. Produce image-generation prompts or mockup directions that preserve the same logo, palette, and system behavior.
6. Emit a `Visual World Direction`.

Read `references/brandkit-boards.md` before generating brand-kit image prompts, identity-board layouts, or visual-world presentation systems.

If the user asks for an actual image and an image-generation tool is available, first compose the `Visual World Direction`, then generate the image from the final prompt. If no selected logo direction exists, use a label or placeholder rather than inventing a final mark. If the user asks only for direction, prompts, or deck content, do not generate an image.

## Quality Bar

The output should feel:
- intentional
- premium
- minimal
- coherent
- strategic
- visually expensive
- presentation-ready

Avoid:
- generic logos
- random mockups
- messy AI moodboards
- stock startup gradients
- unrelated cinematic imagery
- fake dense UI
- inconsistent marks across panels
- too many colors
- treating proposed logo ideas as final approved assets

## Visual World Direction

Use this structure:

```markdown
## Visual World Direction

### Inputs
- Based on Brand Concept Brief:
- Based on Design System Spec:

### Art-Direction Thesis
- Visual mode:
- Emotional atmosphere:
- Core image metaphor:
- What the world should feel like:
- What to avoid:

### Board Or Presentation System
- Recommended layout:
- Panel rhythm:
- Canvas:
- Gutters:
- Typography behavior:
- Detail language:

### Logo And Identity Presentation
- Logo hero treatment:
- Construction panel:
- Repetition rules:
- App icon or badge treatment:

### Mockups
- Digital:
- Physical:
- Product/UI:
- Social or campaign:

### Imagery
- Subject matter:
- Lighting:
- Texture:
- Cropping:
- Overlay behavior:

### Image Generation Prompt
[Ready-to-use prompt]

### Asset Status
- Logo status:
- Font status:
- Image status:
- Mockup status:

### Downstream Guidance
- Brand guidelines should capture:
- Identity deck should show:
```

## Image Generation Rules

Use sparse text. Include only brand name, one tagline, one URL or command if relevant, 2-5 short section labels, and readable UI chips.

Make every image answer:
1. What does this brand represent?
2. What is the core metaphor?
3. How does the logo express that?
4. How does the system scale across UI, print, image, and detail?
5. Why does the whole thing feel ownable?

Keep mockups believable and minimal: browser chrome, app headers, terminal windows, prompt bars, app icons, cards, badges, folders, labels, packaging, UI chips, and dashboard fragments.
