---
name: identity-deck
description: "Builds strategic brand identity decks and visual-system presentations from Brand Concept Brief, Design System Spec, Logo System Exploration Package, Visual World Direction, and Brand Guidelines Spec artifacts. Use for pitch-ready identity decks, launch presentations, logo rationale decks, brand-world walkthroughs, and guideline presentations."
---

# Identity Deck

## Overview

Use this skill to build a polished brand identity presentation. The deck should tell the story from strategic problem to concept, system, applications, and launch-ready usage.

## Pipeline Role

This is the final presentation skill in the brand suite.

Required upstream artifacts:
- `Brand Concept Brief`
- `Design System Spec`

Recommended upstream artifacts:
- `Logo System Exploration Package`
- `Visual World Direction`
- `Brand Guidelines Spec`

Output:
- `Identity Deck Outline`
- deck copy, slide directions, or a finished presentation artifact when requested

If the required upstream artifacts are missing, create them first with `brand-concept` and `design-system`. For a deck that shows, explains, or depends on a logo, create or consume a selected `Logo System Exploration Package` before finalizing. For polished, pitch-ready, launch, or presentation-ready decks, also create or consume `Visual World Direction` and `Brand Guidelines Spec` before finalizing. If the deck doubles as a usage manual, use `brand-guidelines` before finalizing.

## Workflow

1. Read or create the required upstream artifacts.
2. For logo-led, polished, or visual decks, read or create the recommended logo-system, visual-world, and guidelines artifacts.
3. Choose the deck type: concept pitch, identity system, guidelines, launch kit, or visual-world presentation.
4. Build a narrative arc before slide-by-slide design.
5. Define each slide's job, headline, proof, visual, and speaker intent.
6. Keep the deck sparse, cinematic, and presentation-ready.
7. Emit an `Identity Deck Outline` or create the requested slide artifact.

Read `references/deck-structure.md` before creating full outlines, slide copy, or production-ready deck specs.

## Deck Standards

Prefer:
- one idea per slide
- strong sequence and restraint
- visual proof over explanation
- logo rationale tied to strategy
- enough application mockups to feel real
- clear launch-readiness

Avoid:
- generic agency filler
- long paragraphs
- crowded moodboards
- repeating the same system point
- disconnected mockups
- changing strategy halfway through the deck

## Identity Deck Outline

Use this structure:

```markdown
## Identity Deck Outline

### Deck Intent
- Audience:
- Use case:
- Desired decision:
- Source artifacts:

### Narrative Arc
- Opening tension:
- Brand belief:
- Concept reveal:
- System proof:
- Real-world applications:
- Launch direction:

### Slide Plan
| # | Slide | Job | Key Copy | Visual Direction |
|---|---|---|---|---|
| 1 | | | | |

### Art Direction
- Format:
- Pacing:
- Color rhythm:
- Type rhythm:
- Image rhythm:
- Mockup rhythm:

### Required Assets
- Logos:
- Mockups:
- Images:
- Diagrams:
- Copy:

### Production Notes
- Slide size:
- Export needs:
- Accessibility:
- Review risks:
- Proposed assets:
```

## Dependency Gates

Do not produce a final identity deck from a name alone. Create the missing `Brand Concept Brief` and `Design System Spec` first, then continue.

Use `Visual World Direction` for the deck's image system, mockups, and board compositions.

Use `Logo System Exploration Package` for selected logo assets, construction logic, comparison context, and asset status.

Use `Brand Guidelines Spec` for logo rules, palette/type slides, dos and donts, and artifact usage slides.

For any deck described as polished, pitch-ready, launch-ready, cinematic, premium, or presentation-ready, treat `Visual World Direction` and `Brand Guidelines Spec` as required unless the user explicitly asks for a rough outline only.
