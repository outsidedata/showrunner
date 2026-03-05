# Showrunner Skill Pack Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build the Phase 1 showrunner skill pack — plugin scaffolding, JSON schemas for production data, and the first 7 critical-path skills (showrunner, screenwriter, casting-director, location-scout, props-master, storyboard-artist, production-designer).

**Architecture:** Claude Code skill pack following the superpowers/marketingskills pattern. Each film role is a SKILL.md under `skills/{role-name}/`. JSON schema files define the production data model. The showrunner skill is the foundation that reads production state and dispatches sub-agents.

**Tech Stack:** Markdown (SKILL.md files), JSON (schemas + production data), Claude Code plugin system

---

### Task 1: Plugin Scaffolding

**Files:**
- Create: `.claude-plugin/plugin.json`
- Create: `README.md`
- Create: `.gitignore`

**Step 1: Create plugin.json**

```json
{
  "name": "showrunner",
  "description": "AI-first film production pipeline: LoRA-based character/location/prop models, layered inpainting, img2video — every film role reimagined for AI generation",
  "version": "0.1.0",
  "author": {
    "name": "Bill"
  },
  "license": "MIT",
  "keywords": ["film", "production", "lora", "text2image", "img2video", "controlnet", "inpainting", "showrunner", "skills"]
}
```

**Step 2: Create .gitignore**

```
.DS_Store
*.pyc
__pycache__/
node_modules/
productions/*/models/*/lora/
productions/*/models/*/training-data/
productions/*/dailies/
productions/*/output/
productions/*/shots/*/layers/
productions/*/shots/*/video/
```

**Step 3: Create README.md**

Brief README explaining: what this is, how to install (`claude plugin add` or clone), skill list, link to design doc.

**Step 4: Commit**

```bash
git add .claude-plugin/plugin.json .gitignore README.md
git commit -m "feat: add plugin scaffolding"
```

---

### Task 2: Create skill directory structure

**Files:**
- Create directories for all Phase 1 skills

**Step 1: Create all skill directories**

```bash
mkdir -p skills/{showrunner,screenwriter,casting-director,location-scout,props-master,storyboard-artist,production-designer}
```

**Step 2: Create placeholder SKILL.md files**

Each gets a minimal frontmatter-only placeholder so the structure is visible:

```yaml
---
name: {skill-name}
description: "Placeholder — implementation pending"
---

# {Skill Title}

TODO: Implement
```

**Step 3: Commit**

```bash
git add skills/
git commit -m "feat: add skill directory structure with placeholders"
```

---

### Task 3: Production Data Schemas

These JSON schemas define the data contracts that all skills read/write. Every skill depends on these.

**Files:**
- Create: `schemas/production.schema.json`
- Create: `schemas/breakdown.schema.json`
- Create: `schemas/model-spec.schema.json`
- Create: `schemas/shot-recipe.schema.json`
- Create: `schemas/README.md`

**Step 1: Create production.schema.json**

The master state file. Tracks overall production status, lists all characters/locations/props/scenes with their statuses.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Production State",
  "description": "Master state file for an AI film production. The showrunner reads this to know where everything stands.",
  "type": "object",
  "required": ["title", "status", "source", "phases"],
  "properties": {
    "title": {
      "type": "string",
      "description": "Production title"
    },
    "status": {
      "type": "string",
      "enum": ["development", "pre-production", "production", "post-production", "complete"],
      "description": "Overall production phase"
    },
    "source": {
      "type": "string",
      "description": "Path to source material relative to production root"
    },
    "phases": {
      "type": "object",
      "properties": {
        "screenplay": {
          "$ref": "#/$defs/phaseStatus"
        },
        "characters": {
          "$ref": "#/$defs/phaseStatus"
        },
        "locations": {
          "$ref": "#/$defs/phaseStatus"
        },
        "props": {
          "$ref": "#/$defs/phaseStatus"
        },
        "costumes": {
          "$ref": "#/$defs/phaseStatus"
        },
        "style": {
          "$ref": "#/$defs/phaseStatus"
        },
        "storyboard": {
          "$ref": "#/$defs/phaseStatus"
        },
        "generation": {
          "$ref": "#/$defs/phaseStatus"
        }
      }
    },
    "characters": {
      "type": "object",
      "additionalProperties": {
        "$ref": "#/$defs/elementRef"
      }
    },
    "locations": {
      "type": "object",
      "additionalProperties": {
        "$ref": "#/$defs/elementRef"
      }
    },
    "props": {
      "type": "object",
      "additionalProperties": {
        "$ref": "#/$defs/elementRef"
      }
    },
    "scenes": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/sceneRef"
      }
    }
  },
  "$defs": {
    "phaseStatus": {
      "type": "object",
      "properties": {
        "status": {
          "type": "string",
          "enum": ["pending", "in-progress", "review", "complete"]
        },
        "completed": { "type": "integer" },
        "total": { "type": "integer" },
        "notes": { "type": "string" }
      },
      "required": ["status"]
    },
    "elementRef": {
      "type": "object",
      "properties": {
        "path": { "type": "string", "description": "Path to element directory relative to production root" },
        "status": {
          "type": "string",
          "enum": ["identified", "spec-written", "training-data-curated", "model-trained", "validated"]
        },
        "firstAppearance": { "type": "string", "description": "Scene where element first appears" }
      },
      "required": ["path", "status"]
    },
    "sceneRef": {
      "type": "object",
      "properties": {
        "id": { "type": "string", "description": "e.g. act-1/scene-03" },
        "title": { "type": "string" },
        "status": {
          "type": "string",
          "enum": ["outlined", "drafted", "revised", "final", "storyboarded", "shot", "complete"]
        },
        "characters": { "type": "array", "items": { "type": "string" } },
        "locations": { "type": "array", "items": { "type": "string" } },
        "props": { "type": "array", "items": { "type": "string" } },
        "shotCount": { "type": "integer" }
      },
      "required": ["id", "status"]
    }
  }
}
```

**Step 2: Create breakdown.schema.json**

The script breakdown — what the screenwriter produces after adapting the script. Lists every visual element that needs a model.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Script Breakdown",
  "description": "Structured extraction of every visual element from the screenplay. Input for all model-producing departments.",
  "type": "object",
  "required": ["title", "scenes"],
  "properties": {
    "title": { "type": "string" },
    "totalScenes": { "type": "integer" },
    "characters": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "description", "scenes"],
        "properties": {
          "name": { "type": "string" },
          "description": { "type": "string", "description": "Physical appearance, age, distinguishing features" },
          "role": { "type": "string", "enum": ["lead", "supporting", "featured", "background"] },
          "scenes": { "type": "array", "items": { "type": "string" } },
          "costumeChanges": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "scene": { "type": "string" },
                "description": { "type": "string" }
              }
            }
          }
        }
      }
    },
    "locations": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "description", "scenes"],
        "properties": {
          "name": { "type": "string" },
          "description": { "type": "string" },
          "timeOfDay": { "type": "array", "items": { "type": "string" } },
          "scenes": { "type": "array", "items": { "type": "string" } },
          "subLocations": { "type": "array", "items": { "type": "string" }, "description": "Distinct areas within the location that may need separate models" }
        }
      }
    },
    "props": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "description", "scenes"],
        "properties": {
          "name": { "type": "string" },
          "description": { "type": "string" },
          "significance": { "type": "string", "enum": ["hero", "featured", "background"], "description": "hero = plot-critical, needs own model. featured = visible, may need model. background = dressing." },
          "scenes": { "type": "array", "items": { "type": "string" } }
        }
      }
    },
    "scenes": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "location", "characters", "summary"],
        "properties": {
          "id": { "type": "string" },
          "location": { "type": "string" },
          "timeOfDay": { "type": "string" },
          "characters": { "type": "array", "items": { "type": "string" } },
          "props": { "type": "array", "items": { "type": "string" } },
          "summary": { "type": "string" },
          "mood": { "type": "string" },
          "estimatedShots": { "type": "integer" }
        }
      }
    }
  }
}
```

**Step 3: Create model-spec.schema.json**

Shared schema for all model-producing departments (characters, locations, props, costumes, styles).

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Model Specification",
  "description": "Specification for training a LoRA model. Used by casting-director, location-scout, props-master, costume-designer, production-designer.",
  "type": "object",
  "required": ["name", "type", "description", "promptBible"],
  "properties": {
    "name": { "type": "string" },
    "type": {
      "type": "string",
      "enum": ["character", "location", "prop", "costume", "style"]
    },
    "description": {
      "type": "string",
      "description": "Detailed visual description — what the model should produce"
    },
    "triggerWord": {
      "type": "string",
      "description": "The trigger word/token for this LoRA, e.g. 'elena_char' or 'tavern_loc'"
    },
    "promptBible": {
      "type": "object",
      "description": "Prompt fragments for different use cases",
      "properties": {
        "base": { "type": "string", "description": "Core prompt that always applies" },
        "variants": {
          "type": "object",
          "additionalProperties": { "type": "string" },
          "description": "Named prompt variants, e.g. 'angry', 'night', 'close-up'"
        },
        "negativePrompt": { "type": "string", "description": "What to exclude" }
      },
      "required": ["base"]
    },
    "trainingSpec": {
      "type": "object",
      "properties": {
        "baseModel": { "type": "string", "description": "e.g. 'SDXL', 'SD1.5', 'Flux'" },
        "targetImageCount": { "type": "integer", "description": "How many training images to curate" },
        "captionStyle": { "type": "string", "description": "How training images should be captioned" },
        "notes": { "type": "string" }
      }
    },
    "referenceImages": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "path": { "type": "string" },
          "description": { "type": "string" },
          "angle": { "type": "string" },
          "purpose": { "type": "string", "enum": ["reference", "training", "validation"] }
        }
      }
    },
    "validation": {
      "type": "object",
      "properties": {
        "status": { "type": "string", "enum": ["pending", "generating", "passed", "failed"] },
        "testPrompts": {
          "type": "array",
          "items": { "type": "string" },
          "description": "Prompts to test that the trained model produces consistent results"
        },
        "notes": { "type": "string" }
      }
    }
  }
}
```

**Step 4: Create shot-recipe.schema.json**

The per-shot inpainting recipe.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Shot Recipe",
  "description": "Ordered generation steps to produce one shot. Created by storyboard-artist, validated by vfx-supervisor.",
  "type": "object",
  "required": ["shot", "method", "layers"],
  "properties": {
    "shot": { "type": "string", "description": "Shot path, e.g. act-1/scene-03/shot-07" },
    "method": {
      "type": "string",
      "enum": ["composite", "puppeting", "direct"],
      "description": "composite = layered inpainting. puppeting = ControlNet from user video. direct = single generation."
    },
    "layers": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["step", "type", "prompt"],
        "properties": {
          "step": { "type": "integer" },
          "type": {
            "type": "string",
            "enum": ["base", "inpaint", "refine"],
            "description": "base = initial generation. inpaint = add element with mask. refine = low-denoise style pass."
          },
          "model": { "type": "string", "description": "Path to model spec, e.g. models/characters/elena" },
          "mask": { "type": "string", "description": "Path to inpainting mask (for inpaint type)" },
          "prompt": { "type": "string" },
          "negativePrompt": { "type": "string" },
          "params": {
            "type": "object",
            "properties": {
              "width": { "type": "integer" },
              "height": { "type": "integer" },
              "cfg": { "type": "number" },
              "denoise": { "type": "number" },
              "sampler": { "type": "string" },
              "steps": { "type": "integer" },
              "seed": { "type": "integer" }
            }
          }
        }
      }
    },
    "puppeting": {
      "type": "object",
      "properties": {
        "referenceVideo": { "type": "string" },
        "characterModel": { "type": "string" },
        "controlnetMode": { "type": "string", "enum": ["openpose", "depth", "canny", "mediapipe"] },
        "strength": { "type": "number" }
      }
    },
    "finalStep": {
      "type": "object",
      "properties": {
        "type": { "type": "string", "enum": ["img2video", "none"] },
        "startFrame": { "type": "string" },
        "duration": { "type": "number" },
        "motionPrompt": { "type": "string" },
        "motionStrength": { "type": "number" }
      }
    },
    "composition": {
      "type": "object",
      "description": "Shot composition notes from cinematographer/storyboard-artist",
      "properties": {
        "framing": { "type": "string", "description": "e.g. medium close-up, wide establishing, over-the-shoulder" },
        "cameraAngle": { "type": "string", "description": "e.g. eye-level, low angle, high angle, dutch" },
        "cameraMovement": { "type": "string", "description": "e.g. static, slow push in, pan left" },
        "depthOfField": { "type": "string", "description": "e.g. shallow (f/1.8), deep (f/11)" },
        "lighting": { "type": "string", "description": "Lighting notes from gaffer" }
      }
    }
  }
}
```

**Step 5: Create schemas/README.md**

Brief doc explaining each schema and how skills use them.

**Step 6: Commit**

```bash
git add schemas/
git commit -m "feat: add JSON schemas for production data model"
```

---

### Task 4: Showrunner Skill (Foundation/Orchestrator)

The showrunner is the entry point. It reads production state, reports status, identifies what needs work, and dispatches sub-agents. It never does production work itself.

**Files:**
- Create: `skills/showrunner/SKILL.md`

**Step 1: Write the showrunner SKILL.md**

Frontmatter:
```yaml
---
name: showrunner
description: "Use when managing an AI film production, checking production status, deciding what to work on next, or dispatching production sub-agents. The foundation skill for the showrunner skill pack."
---
```

Content must cover:
1. **Overview** — What the showrunner does (orchestrate, never execute)
2. **When to Use** — Starting a production, checking status, deciding next steps
3. **First Run: Initialize Production** — How to create production.json and the directory tree from scratch when starting a new adaptation
4. **Reading Production State** — How to read and interpret production.json
5. **Status Report Format** — Standard format for reporting what's done, in-progress, blocked
6. **Dependency Graph** — What blocks what:
   - Screenplay must exist before anything else
   - Script breakdown must exist before model-producing departments start
   - Models must be trained (human step) before storyboarding can reference them
   - Storyboards must exist before generation
7. **Dispatching Sub-Agents** — How to invoke each role skill with the Agent tool, what context to provide
8. **Role Registry** — Table of all available roles, what they produce, when to deploy them
9. **Production Phases** — development → pre-production → production → post-production
10. **Human Steps** — What requires the director (model training, acting out scenes, final generation) and how the showrunner surfaces those needs

The skill should reference schemas by path (e.g., "see schemas/production.schema.json") so agents can read them when needed.

**Step 2: Commit**

```bash
git add skills/showrunner/SKILL.md
git commit -m "feat: implement showrunner orchestrator skill"
```

---

### Task 5: Screenwriter Skill

The first production skill. Everything depends on having a screenplay and script breakdown.

**Files:**
- Create: `skills/screenwriter/SKILL.md`

**Step 1: Write the screenwriter SKILL.md**

Frontmatter:
```yaml
---
name: screenwriter
description: "Use when adapting source material into a structured screenplay with generation-oriented annotations, or when creating the script breakdown that feeds all other production departments"
---
```

Content must cover:
1. **Overview** — Adapt source material into structured scene scripts annotated for AI generation
2. **Two Outputs** — The screenplay files (act-N/scene-NN.md) AND the breakdown.json
3. **Scene Script Format** — Markdown format for each scene:
   - Scene header (location, time, characters present)
   - Action lines with **bold** visual element tags (every character, prop, costume, setting detail tagged)
   - Dialogue
   - Generation notes (mood, lighting hints, camera suggestions)
4. **Tagging Convention** — How to tag visual elements: `[CHARACTER:elena]`, `[LOCATION:tavern-interior]`, `[PROP:ancient-map]`, `[COSTUME:elena-tavern-outfit]` — these become the model requirements
5. **Script Breakdown Process** — After writing scenes, extract all tagged elements into breakdown.json (per schemas/breakdown.schema.json)
6. **Adaptation Guidelines** — How to adapt source material:
   - Read source completely first
   - Identify visual storytelling opportunities
   - Every important visual detail needs explicit description (AI can't infer)
   - Descriptions must be prompt-engineerable (specific, concrete, not abstract)
7. **What "Prompt-Engineerable" Means** — Descriptions that will become generation prompts. Specific physical details, not vibes. "A weathered oak table with iron studs" not "an old table."
8. **Scene Length Guidance** — Target shot count per scene, pacing
9. **Updating production.json** — After completing screenplay, update screenplay phase status

**Step 2: Commit**

```bash
git add skills/screenwriter/SKILL.md
git commit -m "feat: implement screenwriter skill"
```

---

### Task 6: Casting Director Skill

Designs characters and produces LoRA model specifications.

**Files:**
- Create: `skills/casting-director/SKILL.md`

**Step 1: Write the casting-director SKILL.md**

Frontmatter:
```yaml
---
name: casting-director
description: "Use when designing characters for an AI production, creating character LoRA model specifications, curating character reference datasets, or writing character prompt bibles"
---
```

Content must cover:
1. **Overview** — Design characters visually, produce everything needed to train a character LoRA
2. **Inputs** — Reads from breakdown.json (character list + descriptions)
3. **Outputs** — For each character: `models/characters/{name}/spec.json` (per schemas/model-spec.schema.json)
4. **Character Design Process**:
   - Start from screenplay description
   - Expand into comprehensive visual spec (face shape, skin tone, hair, eyes, build, distinguishing features)
   - Define the trigger word
   - Write the prompt bible (base prompt + variants for different angles, expressions, costumes)
   - Define training data requirements (how many images, what angles, what expressions)
   - Write test prompts for validation
5. **Prompt Bible Structure**:
   - `base`: The core character prompt that always applies
   - `variants`: Named variants — `close-up`, `full-body`, `profile`, `angry`, `smiling`, emotions, poses
   - `negativePrompt`: What to avoid (other characters bleeding in, wrong features)
6. **Training Data Curation Notes** — Guidance on what makes good LoRA training data for characters:
   - Consistent subject across varied backgrounds
   - Multiple angles (front, 3/4, profile, back)
   - Multiple expressions
   - Consistent lighting across training set
   - Clean backgrounds preferred
7. **Costume Coordination** — Note which scenes require costume changes; these become separate costume model specs (handled by costume-designer skill, but casting-director flags them)
8. **Updating production.json** — Set character status progression: identified → spec-written → training-data-curated → model-trained → validated

**Step 2: Commit**

```bash
git add skills/casting-director/SKILL.md
git commit -m "feat: implement casting-director skill"
```

---

### Task 7: Location Scout Skill

Designs locations/settings and produces LoRA model specifications.

**Files:**
- Create: `skills/location-scout/SKILL.md`

**Step 1: Write the location-scout SKILL.md**

Frontmatter:
```yaml
---
name: location-scout
description: "Use when designing locations and settings for an AI production, creating location LoRA model specifications, or writing location prompt bibles for every room, exterior, and environment"
---
```

Content must cover:
1. **Overview** — Design every location, produce LoRA specs. Every room, every environment gets a model.
2. **Inputs** — Reads from breakdown.json (location list + descriptions)
3. **Outputs** — For each location: `models/locations/{name}/spec.json`
4. **Location Design Process**:
   - Start from screenplay description
   - Expand into comprehensive environment spec (architecture, materials, scale, era, condition)
   - Consider sub-locations (e.g., "tavern" → "tavern-bar", "tavern-back-room", "tavern-exterior")
   - Define trigger word
   - Write prompt bible with variants for time of day, weather, mood
   - Define training data requirements
5. **Sub-Location Strategy** — When to split a location into multiple models vs one model with variants. Rule of thumb: if the camera can't see both areas in one shot, they may need separate models.
6. **Lighting as Location Property** — Each location has default lighting characteristics that the gaffer skill will refine per-scene, but the location-scout establishes the baseline
7. **Updating production.json** — Set location status progression

**Step 2: Commit**

```bash
git add skills/location-scout/SKILL.md
git commit -m "feat: implement location-scout skill"
```

---

### Task 8: Props Master Skill

Finds inspiration for significant props and produces LoRA model specifications.

**Files:**
- Create: `skills/props-master/SKILL.md`

**Step 1: Write the props-master SKILL.md**

Frontmatter:
```yaml
---
name: props-master
description: "Use when designing significant props for an AI production, finding inspiration references for prop models, creating prop LoRA specifications, or deciding which props need their own trained models vs being handled through prompting alone"
---
```

Content must cover:
1. **Overview** — Every significant prop gets a LoRA model for consistent inpainting across scenes
2. **Inputs** — Reads from breakdown.json (prop list)
3. **Outputs** — For each hero/featured prop: `models/props/{name}/spec.json`
4. **Triage: Which Props Need Models?**
   - `hero` props (plot-critical): Always get a model. The magic sword, the letter, the key.
   - `featured` props (clearly visible): Model if appears in 3+ scenes. Otherwise prompt-only.
   - `background` props: Never get a model. Handled by location/set dressing.
5. **Prop Design Process**:
   - Start from screenplay description
   - Research real-world inspiration (describe the aesthetic research process)
   - Expand into detailed visual spec (materials, dimensions, wear, unique features)
   - Write prompt bible optimized for inpainting (the prop will be composited INTO existing frames)
   - Inpainting-specific prompt notes (denoise range, how the prop interacts with scene lighting)
6. **Inpainting Considerations** — Props are inpainted into frames, not generated standalone. The prompt bible must account for:
   - Integration with surrounding scene (shadows, reflections, lighting match)
   - Scale relative to characters and environment
   - Different angles the prop appears at across scenes
7. **Updating production.json**

**Step 2: Commit**

```bash
git add skills/props-master/SKILL.md
git commit -m "feat: implement props-master skill"
```

---

### Task 9: Storyboard Artist Skill

Creates shot-by-shot plans with inpainting recipes.

**Files:**
- Create: `skills/storyboard-artist/SKILL.md`

**Step 1: Write the storyboard-artist SKILL.md**

Frontmatter:
```yaml
---
name: storyboard-artist
description: "Use when planning shots for a scene, creating shot compositions, building inpainting layer recipes, or determining the generation order for compositing characters, props, and settings into final frames"
---
```

Content must cover:
1. **Overview** — Break scenes into shots, define composition, create the inpainting recipe for each shot
2. **Inputs** — Scene scripts (screenplay/act-N/scene-NN.md) + model specs (for available models)
3. **Outputs** — For each shot: `shots/act-N/scene-NN/shot-NN/plan.json` and `recipe.json` (per schemas/shot-recipe.schema.json)
4. **Shot Planning Process**:
   - Read the scene script
   - Break into individual shots (each shot = one continuous camera take)
   - For each shot: define framing, camera angle, character positions, action
   - Determine method: composite (layered inpainting) vs puppeting (ControlNet) vs direct
5. **Building the Recipe**:
   - Layer 1 is always the base (location model)
   - Characters are inpainted in order (back to front for proper occlusion)
   - Props are inpainted after characters
   - Final layer is style/lighting refinement (low denoise)
   - Specify which model, which prompt variant, denoise strength for each layer
6. **Composition Language** — Standard terms for framing (ECU, CU, MCU, MS, MLS, FS, WS, EWS), camera angle (eye-level, low, high, dutch, bird's-eye), movement (static, push, pull, pan, tilt, dolly)
7. **When to Use Puppeting vs Composite** — Puppeting when character movement is complex or nuanced. Composite when characters are relatively still or the scene is more about environment.
8. **Shot Duration Guidance** — How long each shot's img2video output should be, based on action
9. **Updating production.json** — Set scene storyboard status

**Step 2: Commit**

```bash
git add skills/storyboard-artist/SKILL.md
git commit -m "feat: implement storyboard-artist skill"
```

---

### Task 10: Production Designer Skill

Defines the master visual aesthetic and style LoRA.

**Files:**
- Create: `skills/production-designer/SKILL.md`

**Step 1: Write the production-designer SKILL.md**

Frontmatter:
```yaml
---
name: production-designer
description: "Use when establishing the overall visual style of a production, creating the master style LoRA specification, or defining the aesthetic bible that all other visual elements must conform to"
---
```

Content must cover:
1. **Overview** — Define the master aesthetic. The style LoRA is applied as the final refinement pass on every shot.
2. **Inputs** — Source material + screenplay (for tone/genre)
3. **Outputs** — `models/styles/{style-name}/spec.json` + style bible document
4. **Style Definition Process**:
   - Analyze source material for visual tone
   - Define color palette, contrast, grain, texture
   - Reference real cinematography styles (film noir, naturalistic, Wes Anderson, etc.)
   - Write the style prompt bible — base style prompt + negative prompt
   - This becomes the final "refine" layer in every shot recipe
5. **Style Bible** — A reference document that all other departments check:
   - Color temperature (warm/cool)
   - Contrast (high/low)
   - Saturation
   - Film grain/texture
   - Era-specific visual markers
   - What to avoid (modern elements in period piece, etc.)
6. **Coordination** — The production designer's style bible informs:
   - Location scout (architecture era, material palette)
   - Costume designer (color coordination)
   - Gaffer/cinematographer (lighting approach)
   - All departments should read the style bible before producing specs

**Step 2: Commit**

```bash
git add skills/production-designer/SKILL.md
git commit -m "feat: implement production-designer skill"
```

---

### Task 11: Example Production Template

Create a minimal example showing how a production directory looks when initialized.

**Files:**
- Create: `templates/new-production/production.json`
- Create: `templates/new-production/generation-config.json`
- Create: `templates/README.md`

**Step 1: Create example production.json**

A minimal valid production.json for a new adaptation:

```json
{
  "title": "Untitled Production",
  "status": "development",
  "source": "source/text.md",
  "phases": {
    "screenplay": { "status": "pending" },
    "characters": { "status": "pending" },
    "locations": { "status": "pending" },
    "props": { "status": "pending" },
    "costumes": { "status": "pending" },
    "style": { "status": "pending" },
    "storyboard": { "status": "pending" },
    "generation": { "status": "pending" }
  },
  "characters": {},
  "locations": {},
  "props": {},
  "scenes": []
}
```

**Step 2: Create example generation-config.json**

```json
{
  "text2image": {
    "provider": "comfyui",
    "endpoint": "http://localhost:8188",
    "defaultModel": "SDXL",
    "defaultParams": {
      "width": 1920,
      "height": 1080,
      "cfg": 7,
      "steps": 30,
      "sampler": "euler_ancestral"
    }
  },
  "img2video": {
    "provider": "replicate",
    "model": "stability-ai/stable-video-diffusion",
    "defaultParams": {
      "fps": 24,
      "motionBucketId": 127
    }
  },
  "controlnet": {
    "provider": "comfyui",
    "endpoint": "http://localhost:8188",
    "defaultMode": "openpose",
    "defaultStrength": 0.8
  }
}
```

**Step 3: Create templates/README.md**

Brief explanation of how to use the template to start a new production.

**Step 4: Commit**

```bash
git add templates/
git commit -m "feat: add new production template"
```

---

### Task 12: Final Integration and Memory

**Step 1: Verify all files exist and structure is correct**

```bash
find . -name "*.md" -o -name "*.json" | sort
```

Verify: plugin.json, 7 SKILL.md files (showrunner + 6 production skills), 4 schemas, 2 templates, README, design doc.

**Step 2: Update memory**

Write to `/Users/bill/.claude/projects/-Users-bill-SKILL-showrunner/memory/MEMORY.md` with:
- Project overview
- Skill pack structure
- Key file paths
- Phase 1 status
- What's next (Phase 2 skills: costume-designer, set-designer, set-decorator, concept-artist, cinematographer, gaffer, continuity, vfx-supervisor, editor, colorist, line-producer, asset-manager)

**Step 3: Final commit**

```bash
git add -A
git commit -m "feat: complete Phase 1 showrunner skill pack"
```
