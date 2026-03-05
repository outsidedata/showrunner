# Showrunner: AI-First Film Production Skill Pack

## Overview

A Claude Code skill pack that reimagines every role on a film set for an AI-first production pipeline. The core workflow: train LoRA models for every visual element (characters, locations, props, costumes, styles), compose shots through layered inpainting, and produce final footage via img2video — all orchestrated by AI agents armed with role-specific skills.

The human director sits at a powerful workstation with a small studio, acting out scenes for ControlNet puppeting, training models, and making creative decisions. Everything else — script adaptation, character design, location design, shot planning, continuity checking — is handled by the skill pack.

## Architecture

**Skill pack** following the same pattern as `superpowers` and `marketingskills`. Each film role is its own skill under `skills/`. The `showrunner` skill is the foundation/orchestrator that reads production state and dispatches sub-agents with role-specific skills.

```
showrunner/
  .claude-plugin/plugin.json
  README.md
  skills/
    showrunner/SKILL.md
    screenwriter/SKILL.md
    script-doctor/SKILL.md
    casting-director/SKILL.md
    location-scout/SKILL.md
    set-designer/SKILL.md
    set-decorator/SKILL.md
    props-master/SKILL.md
    costume-designer/SKILL.md
    production-designer/SKILL.md
    concept-artist/SKILL.md
    cinematographer/SKILL.md
    gaffer/SKILL.md
    storyboard-artist/SKILL.md
    continuity/SKILL.md
    line-producer/SKILL.md
    asset-manager/SKILL.md
    vfx-supervisor/SKILL.md
    editor/SKILL.md
    colorist/SKILL.md
```

## Core Concept: Model-Centric Production

Every department's output is ultimately a **LoRA model specification + training dataset + prompt bible**. The pipeline is:

1. Screenwriter produces an annotated script with every visual element tagged
2. Departments curate reference data and write prompt specifications for their elements
3. Director trains LoRA models from those specifications
4. Storyboard artist + VFX supervisor create shot recipes (layered inpainting plans)
5. Director generates frames using the recipe, or acts out scenes for ControlNet
6. img2video produces final footage from composed frames

## Role Definitions

### Development

| Role | AI-First Job |
|---|---|
| **Showrunner** | Reads production.json, reports status, recommends next steps, dispatches sub-agents with role-specific skills |
| **Screenwriter** | Adapts source material into structured scene scripts with generation-oriented visual annotations — every element tagged for model requirements |
| **Script Doctor** | Refines dialogue, pacing, visual descriptions. Ensures descriptions are prompt-engineerable |
| **Story Editor** (future) | Narrative consistency across episodes/seasons |

### Art Department

| Role | AI-First Job |
|---|---|
| **Production Designer** | Defines the master aesthetic. Curates style reference datasets, writes style prompt bible, manages style LoRA spec |
| **Concept Artist** | Early visual exploration — mood boards, style tests, test generations to establish look before committing to LoRA training |
| **Set Designer** | Designs each location in detail. Curates reference datasets for location LoRAs. Writes location prompt specs |
| **Set Decorator** | Plans the inpainting layer stack for each setting — what gets composited where. Manages prop/detail placement within frames |
| **Props Master** | Finds inspiration for every significant prop. Curates datasets for prop LoRAs. Writes prop prompt specs with trigger words |

### Characters

| Role | AI-First Job |
|---|---|
| **Casting Director** | Designs characters visually. Curates reference datasets for character LoRAs. Defines character prompt bible (every angle, expression, pose) |
| **Costume Designer** | Designs every outfit per character per scene. Curates costume LoRA training data. Writes wardrobe prompt specs |

### Cinematography

| Role | AI-First Job |
|---|---|
| **Cinematographer** | Shot composition rules, camera angles, depth of field — all as prompt modifiers and generation parameters |
| **Gaffer** | Lighting prompt specs per scene — time of day, mood, direction, quality. These become prompt components |
| **Storyboard Artist** | Shot-by-shot visual plans with composition + blocking + the inpainting recipe for each shot |

### Production Management

| Role | AI-First Job |
|---|---|
| **Line Producer** | Production schedule, model training queue, generation compute budget |
| **Asset Manager** | LoRA model registry — versions, trigger words, compatibility, quality ratings |
| **Continuity** | Checks consistency across all generated frames. Catches character/prop/lighting mismatches |

### Post-Production

| Role | AI-First Job |
|---|---|
| **VFX Supervisor** | Oversees compositing pipeline — inpainting order, mask generation, model stacking |
| **Editor** | Assembles shots into scenes, defines pacing, orders re-generations |
| **Colorist** | Color/tone consistency specifications, style transfer parameters |

## Data Model

```
productions/
  {title}/
    production.json              # Master state — the nerve center
    generation-config.json       # API endpoints, compute config

    source/                      # Original material being adapted

    screenplay/
      breakdown.json             # Script breakdown — every element tagged
      act-{n}/scene-{nn}.md     # Scripts with generation annotations

    models/                      # THE HEART OF EVERYTHING
      characters/
        {name}/
          spec.json              # Visual description, prompt bible, trigger words
          training-data/         # Curated reference images
          lora-config.json       # Training parameters
          lora/                  # Trained model files
          validation/            # Test generations to verify quality

      locations/
        {name}/                  # Same structure as characters

      props/
        {name}/                  # Same structure

      costumes/
        {character}-{outfit}/    # Same structure

      styles/
        {style-name}/            # Master style LoRA(s)

    shots/                       # PER-SHOT PRODUCTION
      act-{n}/scene-{nn}/
        shot-{nn}/
          plan.json              # Composition, camera, blocking
          recipe.json            # INPAINTING RECIPE — ordered layer stack
          layers/                # Intermediate generation outputs per layer
          puppeting/             # User's reference video (if ControlNet route)
          final-frame.png        # The composed starting frame
          video/                 # img2video output

    dailies/                     # Review copies by session
    output/                      # Final assembled footage
```

## The Recipe System

Each shot has a recipe — an ordered list of generation steps:

```json
{
  "shot": "act-1/scene-03/shot-07",
  "method": "composite",
  "layers": [
    {
      "step": 1, "type": "base",
      "model": "models/locations/tavern-interior",
      "prompt": "dimly lit medieval tavern interior, wooden beams, {tavern_lora}",
      "params": { "width": 1920, "height": 1080, "cfg": 7 }
    },
    {
      "step": 2, "type": "inpaint",
      "model": "models/characters/elena",
      "mask": "character-position-mask.png",
      "prompt": "{elena_lora} standing at bar, turned slightly, wearing {elena_tavern_outfit}",
      "params": { "denoise": 0.85 }
    },
    {
      "step": 3, "type": "inpaint",
      "model": "models/props/ancient-map",
      "mask": "prop-mask.png",
      "prompt": "{ancient_map_lora} unrolled on bar surface",
      "params": { "denoise": 0.7 }
    },
    {
      "step": 4, "type": "refine",
      "model": "models/styles/film-noir",
      "prompt": "cinematic lighting, shallow depth of field, {noir_style}",
      "params": { "denoise": 0.3 }
    }
  ],
  "alternative_method": "puppeting",
  "puppeting": {
    "reference_video": "puppeting/user-acting.mp4",
    "character_model": "models/characters/elena",
    "controlnet": "openpose"
  },
  "final_step": {
    "type": "img2video",
    "start_frame": "final-frame.png",
    "duration": 4.2,
    "motion_prompt": "slight camera push in, character turns head slowly"
  }
}
```

## Production Flow

```
Source Material
    | [screenwriter]
Annotated Screenplay + Script Breakdown
    | [showrunner dispatches in parallel]
    |-- [casting-director]      -> Character LoRA specs + training data
    |-- [costume-designer]      -> Costume LoRA specs + training data
    |-- [location-scout]        -> Location LoRA specs + training data
    |-- [set-designer]          -> Set detail specs
    |-- [props-master]          -> Prop LoRA specs + training data
    |-- [production-designer]   -> Style LoRA spec + training data
    |-- [concept-artist]        -> Mood boards + style explorations
    | [director trains all models -- HUMAN STEP]
    | [storyboard-artist + cinematographer + gaffer]
Shot plans + Inpainting recipes + Lighting specs
    | [vfx-supervisor]
Validated recipes with compositing order
    | [director generates -- HUMAN STEP at workstation]
    | [continuity]
Review -> flag issues -> re-generate
    | [editor + colorist]
Assembly + grading
```

## The Showrunner's Job

When invoked, the showrunner:

1. Reads `production.json`
2. Reports status: "Act 1 screenplay done, 5/8 characters designed, locations pending"
3. Identifies blockers: "Can't storyboard scene 3 until tavern location model is trained"
4. Recommends next action with rationale
5. Dispatches the appropriate sub-agent with the right skill loaded

The showrunner never does the work itself. It orchestrates.

## Generation Abstraction

`generation-config.json` specifies providers (ComfyUI, Replicate, fal.ai, etc.). Skills call a shared interface, not specific APIs. Providers are swappable.

## Phase 1 Scope

Build the skill pack infrastructure and the first critical-path skills:
1. Plugin scaffolding (plugin.json, directory structure)
2. showrunner (orchestrator)
3. screenwriter (everything depends on having a script)
4. casting-director (characters are the highest-value models)
5. location-scout (settings are next)
6. props-master (objects for inpainting)
7. storyboard-artist (shot planning + recipes)
8. production.json schema + breakdown.json schema
9. Model spec schema (shared across all model-producing roles)
