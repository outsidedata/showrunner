---
name: intake-director
description: "Use when starting a new AI film production to capture the user's creative vision, style references, and technical constraints through a structured interview that produces the creative brief"
metadata:
  version: "0.1.0"
---

# Intake Director

## Overview

The Intake Director is the first skill that runs on any new production. When the showrunner detects no `production.json` in the project directory, it dispatches this department. The output is `creative-brief.json` -- the seed document that every downstream department reads before starting work. Nothing else in the pipeline activates until this brief exists.

## Interview Flow

Dispatch the **Vision Interviewer** agent to run a structured Q&A with the user. The interview proceeds one question at a time through these stages:

1. **Source material** -- What are we adapting? Book, original idea, existing script? Get the material into `source/`.
2. **Format** -- Feature film, series (how many episodes, episode length), or short?
3. **Logline** -- What is this in one sentence? Help the user articulate it if needed.
4. **Style references** -- "Make it look like X." Accept film titles, art styles, photographers, time periods, or uploaded reference images. Probe for specifics: is it the color palette, the lighting, the composition, the atmosphere, or everything?
5. **Anti-references** -- What do you NOT want this to look like? What to actively avoid?
6. **Tone and feel** -- Emotional texture. Melancholic? Kinetic? Dreamlike? Funny? Multiple choice helps here.
7. **Priorities** -- Rank what matters most: visual atmosphere, source fidelity, character depth, pacing, world-building.
8. **Non-negotiables** -- What must survive no matter what? Specific scenes, character traits, plot points, endings.
9. **User excitement** -- What scene or moment are you most excited to see? This reveals hidden priorities.
10. **Technical constraints** -- Compute, budget, timeline, resolution, base model. Dispatch the **Constraint Mapper** for this section.

## Handling Style References

When the user names a film or visual work Claude knows, dispatch the **Style Decoder** agent to decompose it into structured attributes: color palette, lighting approach, composition style, texture/grain, atmosphere, and emotional quality.

For **compound references** like "Blade Runner lighting + Wes Anderson composition," the Style Decoder produces a merged analysis that identifies which aspects come from which source and flags potential conflicts.

For **uploaded reference images**, the Style Decoder analyzes each image for the same attributes and produces a unified style profile.

For **anti-references**, the Style Decoder inverts the analysis: what specific visual qualities to avoid (e.g., "Marvel movies" becomes "avoid: oversaturated digital color, flat even lighting, plastic-smooth textures").

## creative-brief.json Schema

The **Brief Compiler** agent assembles all interview data into this structure:

```json
{
  "project": {
    "title": "Working Title",
    "format": "feature | series | short",
    "targetRuntime": "90 min | 8x45min | 15 min",
    "source": "source/book.md"
  },
  "creativeVision": {
    "logline": "One sentence -- what is this?",
    "styleReferences": [
      {
        "title": "Reference Title",
        "aspects": ["color palette", "lighting", "atmosphere"],
        "referenceImages": ["references/style/ref-01.jpg"],
        "notes": "Specific qualities to borrow"
      }
    ],
    "antiReferences": [
      {
        "title": "What to avoid",
        "reason": "Why -- specific visual qualities to reject"
      }
    ],
    "tone": "emotional texture description",
    "genre": "genre classification",
    "targetAudience": "who watches this"
  },
  "priorities": {
    "ranked": ["visual atmosphere", "source fidelity", "character depth"],
    "nonNegotiables": ["things that must survive adaptation"],
    "userExcitement": "the moment they most want to see"
  },
  "technical": {
    "compute": "local GPU specs + any API services",
    "baseModel": "SDXL | SD 1.5 | Flux | etc",
    "targetResolution": "1920x1080",
    "budget": "API spend tolerance",
    "timeline": "urgency and quality tradeoff"
  }
}
```

## Production Directory Setup

After the brief is complete, create the production directory structure:

```
productions/{title}/
  production.json
  creative-brief.json
  source/
  references/
    style/
    characters/
    misc/
    index.json
  development/
  screenplay/
  models/
    characters/
    locations/
    props/
    costumes/
    styles/
  shots/
  dailies/
  output/
  director-package/
```

Write an initial `production.json` with phase set to `intake`, status `complete`, and timestamp.

## Agent Dispatch Order

1. **Vision Interviewer** -- runs the full Q&A, returns raw answers
2. **Style Decoder** -- processes all style references and anti-references into structured analysis
3. **Constraint Mapper** -- captures technical reality, validates feasibility
4. **Reference Organizer** -- sorts any provided files into `references/` with `index.json`
5. **Brief Compiler** -- assembles everything into `creative-brief.json`, flags ambiguities for one final confirmation pass with the user

If the Brief Compiler flags ambiguities, loop back to the Vision Interviewer for targeted follow-up questions before finalizing.
