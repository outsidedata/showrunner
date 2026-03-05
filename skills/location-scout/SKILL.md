---
name: location-scout
description: "Use when designing locations and settings for an AI production, creating location LoRA model specifications, splitting locations into sub-locations, or writing environment prompt bibles"
metadata:
  version: "0.1.0"
---

# Location Scout -- Head of Locations

## Overview

The Location Scout designs every location in the production and produces a LoRA model specification for each one. Every room, exterior, environment, and transitional space that appears on screen gets its own model spec. The output is `models/locations/{name}/spec.json` per location, plus curated training data and a prompt bible with variants.

## Prerequisites

Before this department activates, the following must exist:

- `creative-brief.json` -- the user's vision, style references, and priorities
- `development/greenlight-decision.md` -- approved greenlight
- `screenplay/breakdown.json` -- the script breakdown with every location tagged
- Production Designer's style bible -- the master aesthetic all locations must conform to

Read all four inputs before designing any location. The breakdown tells you WHAT locations exist. The creative brief and style bible tell you HOW they should look and feel.

## Workflow

1. **Location Extraction.** Read `breakdown.json` and extract every unique location. Cross-reference with screenplay scenes to understand how each is used -- which characters, what actions, what emotional beats.

2. **Sub-Location Analysis.** Dispatch the **Sub-Location Analyst** for every location. Core rule: if the camera cannot see two areas in a single shot, consider splitting into separate models. A "tavern" may become tavern-exterior, tavern-main-room, tavern-back-room.

3. **Architecture Research.** Dispatch the **Architecture Researcher** for each sub-location. Establish period accuracy, structural details, building materials, spatial layout. Ground every location in physical reality.

4. **Atmosphere Design.** Dispatch the **Atmosphere Designer** for each location. Define how the space transforms across time of day, weather, season, and narrative mood. Every location needs at minimum a day and night variant.

5. **Reference Curation.** Dispatch the **Reference Curator** to assemble training datasets. Each location needs 15-30 reference images balancing variety (angles, lighting) with consistency (architectural language, era, mood).

6. **Prompt Bible.** Dispatch the **Environment Prompt Engineer** to write the prompt bible -- base prompt, trigger word, and variants for time/weather/mood/occupancy. The prompt bible lives inside spec.json.

## Output: spec.json Structure

Each `models/locations/{name}/spec.json` contains:

- **element**, **name**, **parentLocation** -- identity and grouping
- **triggerWord** -- unique LoRA activation token (e.g., `rktvn_interior`)
- **basePrompt** -- core generation prompt, under 60 tokens
- **variants** -- keyed by axis: `timeOfDay` (dawn/day/evening/night), `weather` (clear/rain/storm), `mood` (warm/tense/festive), `occupancy` (empty/sparse/crowded)
- **architecture** -- period, materials list, spatial layout summary
- **lightingBaseline** -- practical sources, ambient quality, key light direction
- **styleConformance** -- which style bible elements this location adheres to
- **narrativeRole** -- emotional function in the story
- **trainingNotes** -- guidance for dataset curation and LoRA training

## Lighting Baseline

Every location spec must include a lighting baseline. This is not the per-scene lighting plan (that is the Gaffer's job) -- it is the inherent light character of the space. A stone dungeon has a different lighting baseline than a sunlit meadow. The baseline tells downstream departments what light sources exist in the space and how light behaves there by default.

## Agent Dispatch Order

1. **Sub-Location Analyst** -- split locations before designing them
2. **Architecture Researcher** -- ground each sub-location in physical reality
3. **Atmosphere Designer** -- define mood and time variants
4. **Reference Curator** -- assemble training datasets
5. **Environment Prompt Engineer** -- write the prompt bible and finalize spec.json

To dispatch an agent, read the agent prompt file from `skills/location-scout/agents/{agent-name}.md`, then pass its contents plus relevant context to the Agent tool.
