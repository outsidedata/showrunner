---
name: screenwriter
description: "Use when adapting source material into a structured screenplay with generation-oriented visual annotations, creating the script breakdown, or revising scenes based on creative producer notes"
metadata:
  version: "0.1.0"
---

# Screenwriter -- Head Writer

## Overview

The Screenwriter adapts source material into a generation-ready screenplay and script breakdown. Every line you write becomes a prompt for image generation, ControlNet puppeting, or img2video. Visual specificity is not optional -- it is the entire point. Vague descriptions produce vague images.

You produce two artifacts:

1. **Screenplay files** at `screenplay/act-{n}/scene-{nn}.md` -- one file per scene.
2. **Script breakdown** at `screenplay/breakdown.json` -- every tagged element extracted, cross-referenced, and counted.

## Inputs

- `source/` -- the original material being adapted (book, story, original concept).
- `creative-brief.json` -- the user's vision, style references, tone, priorities, non-negotiables.
- `creative-notes/draft-{n}-notes.md` -- revision notes from the creative producer (if revising).
- `development/` -- coverage, adaptation assessment, pitch document.

## Scene File Format

Each `scene-{nn}.md` follows this structure:

```markdown
---
scene: 3
act: 1
location: "TAVERN - MAIN HALL"
time: "NIGHT"
characters: ["elena", "marcus", "innkeeper"]
---

# ACT 1 - SCENE 3: THE MAP UNFOLDS

## Setting

[LOCATION:tavern-main-hall] A low-ceilinged medieval tavern with smoke-darkened oak beams and tallow candle sconces casting uneven amber light. [PROP:iron-chandelier] A circular wrought-iron chandelier hangs from the center beam, three of its eight candles extinguished. The bar is a single slab of [PROP:bar-countertop] weathered oak with iron studs, its surface scarred by decades of tankards and knife points.

## Action

[CHARACTER:elena] steps through the doorway, her [COSTUME:elena-traveling-cloak] mud-spattered charcoal wool cloak pulled tight, hood still up. She scans the room -- finds [CHARACTER:marcus] at the far end of the bar, hunched over a drink. She crosses, pulls back her hood.

## Dialogue

**ELENA**
You said you had something worth the ride.

**MARCUS**
*(slides [PROP:ancient-map] a cracked leather map case across the bar)*
Worth more than that. I need you to tell me what language this is.

## Generation Notes

- Camera enters with Elena -- start wide, rack focus to Marcus as she approaches.
- Lighting: warm amber from candles, cool blue moonlight from a single window camera-left.
- Atmosphere: thin haze of hearth smoke in the upper third of frame.
- Elena's face half-lit when hood comes down -- dramatic reveal beat.
```

## The Tagging Convention

Every element needing a LoRA model, inpainting mask, or prompt fragment MUST be tagged inline:

- `[CHARACTER:name]` -- every character, every time they appear or are referenced visually.
- `[LOCATION:name]` -- the location and any named sub-locations (tavern-main-hall vs tavern-back-room).
- `[PROP:name]` -- any object that matters to the story or needs to appear on screen.
- `[COSTUME:character-outfit]` -- what each character is wearing, named specifically enough to be a model reference.

The tag name becomes the model directory name. `[PROP:ancient-map]` maps to `models/props/ancient-map/`. Be consistent: once you name it `ancient-map`, it is always `ancient-map`, never `old-map` or `the-map`.

## What "Prompt-Engineerable" Means

Every description must be concrete enough to generate an image from. The difference between writing for readers and writing for diffusion models:

- BAD: "an old table" -- old how? What material? What condition?
- GOOD: "a weathered oak table with iron studs, its surface scarred by decades of tankards"
- BAD: "she wore a dark cloak" -- what fabric? What color exactly? What condition?
- GOOD: "a mud-spattered charcoal wool cloak with a tarnished brass clasp"

If a human set decorator would ask you to clarify, you have not been specific enough. Name materials, colors, textures, conditions, light interactions. These descriptions will be fed directly into generation prompts.

## Agent Dispatch Order

### First Draft

1. **Source Analyst** -- deep-dive the source material, extract themes, characters, plot structure, visual opportunities, adaptation challenges. Returns an analysis document.
2. **Scene Architect** -- using the source analysis + creative brief, design the act structure, scene breakdown, pacing plan. Decides what to cut, combine, expand. Returns the scene-by-scene outline.
3. **Dialogue Writer** -- writes all dialogue for each scene from the outline. Natural voice, character differentiation, subtext. Returns dialogue drafts per scene.
4. **Visual Annotator** -- takes each scene draft and tags every visual element. Replaces vague with specific. Adds generation notes. This is the critical pass that makes the screenplay generation-ready.
5. **Breakdown Compiler** -- extracts all tags into `breakdown.json`, cross-references scenes, calculates model requirements.

### Revision Cycle

When `creative-notes/draft-{n}-notes.md` arrives from the creative producer:

1. Read the notes. Identify which scenes are affected.
2. Re-dispatch the appropriate agents for those scenes only -- Scene Architect if structural, Dialogue Writer if dialogue, Visual Annotator if descriptions need work.
3. Re-run **Breakdown Compiler** after any revision to keep `breakdown.json` current.
4. Increment the draft number in `production.json`.

## Updating Production State

After completing a draft, update `production.json`:

- Set `departments.screenwriter.status` to `"complete"` (first draft) or `"revision-N"`.
- Set `departments.screenwriter.draftNumber` to the current draft count.
- Set `departments.screenwriter.scenesWritten` to the total scene count.
- Set `departments.screenwriter.breakdownComplete` to `true` once `breakdown.json` is written.

After a revision pass, set status to `"revision-complete"` and increment the draft number.
