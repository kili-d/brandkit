---
name: brand-guidelines
description: "Creates or applies brand guidelines from a Brand Concept Brief, Design System Spec, and selected logo system, including colors, typography, logo usage, layout, imagery, voice, artifact styling, and dos and donts. Use when formalizing a brand system, styling presentations, docs, PDFs, interfaces, websites, or launch materials consistently."
---

# Brand Guidelines

## Overview

Use this skill to formalize a brand into practical rules and to apply those rules to real artifacts. It turns strategy and system decisions into consistent usage guidance for people, decks, documents, interfaces, and production assets.

## Pipeline Role

This skill follows `brand-concept`, `design-system`, and `logo-system`; it can also consume `Visual World Direction`.

Required upstream artifacts:
- `Brand Concept Brief`
- `Design System Spec`

Optional upstream artifact:
- `Visual World Direction`

Required when the guideline includes logo rules or logo assets:
- `Logo System Exploration Package` with a selected direction

Output:
- `Brand Guidelines Spec`

If the user asks for guidelines without a concept or system, create the missing upstream artifacts first. If they ask for formal logo guidance without a selected logo package, use `logo-system` before finalizing. If they provide an existing brand guide, preserve official assets and adapt only what is requested. If assets are newly proposed, label them as proposed until the user approves them.

## Workflow

1. Read or create the required upstream artifacts. For logo guidance, require or create a selected logo package first.
2. Extract brand tokens, identity principles, logo behavior, voice, and artifact needs.
3. Convert each decision into a rule with examples or usage notes.
4. Apply the brand to the requested artifact when relevant.
5. Emit a `Brand Guidelines Spec` or a styled artifact summary.

Read `references/guidelines-spec.md` for full guideline sections, artifact styling rules, and quality checks.

## Guideline Standards

Prefer:
- clear rules over taste statements
- token values where available
- realistic usage examples
- concise dos and donts
- accessibility and contrast checks
- artifact-specific application notes
- clear proposed-vs-approved status for assets and tokens

Avoid:
- invented values that contradict official brand material
- decorative rules with no practical use
- vague "premium/minimal" instructions without specifics
- over-prescribing every layout
- changing brand strategy while applying guidelines
- presenting speculative logo, font, or color choices as official assets

## Brand Guidelines Spec

Use this structure:

```markdown
## Brand Guidelines Spec

### Foundation
- Brand thesis:
- Personality:
- Audience:
- Usage context:

### Logo
- Primary mark:
- Lockups:
- Clear space:
- Minimum size:
- Background usage:
- Misuse:

### Color
- Palette:
- Roles:
- Contrast:
- Pairings:
- Donts:

### Typography
- Typefaces:
- Scale:
- Hierarchy:
- Fallbacks:
- Usage examples:

### Layout
- Grid:
- Spacing:
- Density:
- Corners:
- Rules:

### Imagery And Graphics
- Image style:
- Iconography:
- Texture:
- Data or UI graphics:
- Avoid:

### Voice
- Tone:
- Messaging patterns:
- Tagline usage:
- Words to own:
- Words to avoid:

### Artifact Application
- Presentations:
- Documents:
- Interfaces:
- Social:
- Web:
- Print or physical:

### Quality Checks
- Consistency:
- Accessibility:
- Production readiness:
- Asset status:
```

## Applying Guidelines To Artifacts

When styling a presentation, doc, PDF, interface, or website:

1. Preserve the artifact's purpose and content hierarchy.
2. Apply the logo, color, type, spacing, and imagery rules consistently.
3. Use brand accents sparingly.
4. Check readability, contrast, and responsive behavior where relevant.
5. Summarize the applied brand decisions and any unresolved assumptions.
