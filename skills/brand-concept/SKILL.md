---
name: brand-concept
description: "Creates strategic brand concepts from a name, product idea, market, or rough direction. Use when bootstrapping a brand from scratch, defining positioning, naming rationale, audience, tone, concept routes, symbolic metaphors, taglines, or the upstream Brand Concept Brief required by design-system, logo-system, visual-world, brand-guidelines, and identity-deck."
---

# Brand Concept

## Overview

Use this skill to turn a bare name or early product idea into a strategic brand foundation. Produce a clear concept that downstream skills can convert into a design system, visual world, guidelines, and identity deck.

## Pipeline Role

This is the first skill in the brand suite.

Sequence:

1. `brand-concept`
2. `design-system`
3. `logo-system`
4. `visual-world`
5. `brand-guidelines`
6. `identity-deck`

Output a `Brand Concept Brief` unless the user explicitly asks for exploration only.

If a downstream artifact already exists, preserve its decisions unless the user asks to rethink the concept. If the request begins downstream, create a concise concept brief first, then continue or hand off.

## Workflow

1. Extract the raw inputs: name, category, audience, market, product function, desired vibe, constraints, competitors, and launch context.
2. Infer missing context when safe. Ask only when the answer would materially change the strategic direction.
3. Generate 2-4 distinct concept routes when the direction is open.
4. Evaluate routes for ownability, clarity, cultural fit, extensibility, and visual potential.
5. Recommend one route and explain the rationale briefly.
6. Emit a structured `Brand Concept Brief`.

Read `references/concept-routes.md` when generating multiple routes, naming rationale, or symbolic metaphors.

## Concept Standards

Make the concept specific enough to design from.

Prefer:
- a clear category point of view
- one strong metaphor
- a memorable emotional promise
- a concrete audience
- a tone with tension, not generic adjectives
- symbols that can become a logo system

Avoid:
- vague startup language
- interchangeable AI/productivity claims
- generic luxury, innovation, or community framing
- routes that only describe visual style
- metaphor stacks that fight each other

## Brand Concept Brief

Use this structure:

```markdown
## Brand Concept Brief

### Snapshot
- Name:
- Category:
- Audience:
- Core promise:
- Brand thesis:

### Positioning
- Market role:
- Point of view:
- Audience tension:
- Differentiation:
- Trust posture:

### Personality
- Primary traits:
- Voice:
- Energy:
- Cultural references:
- What to avoid:

### Concept Route
- Route name:
- Core metaphor:
- Symbolic logic:
- Visual potential:
- Why this route wins:

### Messaging
- Tagline options:
- Short descriptor:
- Proof points:
- Words to own:
- Words to avoid:

### Downstream Guidance
- Logo opportunities:
- Color implications:
- Typography implications:
- Imagery direction:
- Interface or artifact cues:
```

## Handoff Rules

For `logo-system`, the brief must include the route name, core metaphor, symbolic logic, audience, trust posture, and explicit symbol opportunities or anti-patterns.

For `design-system`, the brief must include the route name, core metaphor, symbolic logic, audience, tone, and visual implications.

For `visual-world`, include image atmosphere, art-direction cues, and the desired level of cinematic/editorial restraint.

For `brand-guidelines`, include brand behaviors, voice boundaries, and what the identity must never do.

For `identity-deck`, include the narrative arc: problem, belief, concept, system, applications, and launch direction.
