# Showrunner: AI-First Film Production Skill Pack

## Overview

A Claude Code skill pack that reimagines every role on a film set for an AI-first production pipeline. The core workflow: train LoRA models for every visual element (characters, locations, props, costumes, styles), compose shots through layered inpainting, and produce final footage via img2video — all orchestrated by AI agents armed with role-specific skills.

The human director sits at a powerful workstation with a small studio, acting out scenes for ControlNet puppeting, training models, and making creative decisions. Everything else — script adaptation, character design, location design, shot planning, continuity checking — is handled by the skill pack.

**Key architectural principle:** Every department head is a **manager** who dispatches their own team of specialist sub-agents. The showrunner dispatches department managers, who dispatch their teams. This creates a multi-level orchestration hierarchy that mirrors real film production.

## Architecture

**Skill pack** following the same pattern as `superpowers` and `marketingskills`. Each department is a skill directory with a SKILL.md (the manager) and agent prompt files (the team).

```
showrunner/
  .claude-plugin/plugin.json
  README.md
  schemas/
  templates/
  skills/
    intake-director/
      SKILL.md
      agents/
        vision-interviewer.md
        style-decoder.md
        constraint-mapper.md
        brief-compiler.md
        reference-organizer.md
    development-executive/
      SKILL.md
      agents/
        story-analyst.md
        audience-researcher.md
        market-analyst.md
        adaptation-assessor.md
        pitch-writer.md
    creative-producer/
      SKILL.md
      agents/
        story-breaker.md
        tone-calibrator.md
        character-developer.md
        audience-surrogate.md
        notes-writer.md
    story-editor/
      SKILL.md
      agents/
        canon-keeper.md
        arc-tracker.md
        theme-watcher.md
        adaptation-documenter.md
        series-bible-writer.md
    showrunner/
      SKILL.md
      agents/
        status-analyst.md
        dependency-tracker.md
        quality-reviewer.md
        priority-scheduler.md
    screenwriter/
      SKILL.md
      agents/
        source-analyst.md
        scene-architect.md
        dialogue-writer.md
        visual-annotator.md
        breakdown-compiler.md
    script-doctor/
      SKILL.md
      agents/
        dialogue-polisher.md
        pacing-analyst.md
        visual-refiner.md
        tone-consultant.md
    casting-director/
      SKILL.md
      agents/
        face-designer.md
        physique-designer.md
        reference-curator.md
        prompt-engineer.md
        consistency-checker.md
    costume-designer/
      SKILL.md
      agents/
        period-researcher.md
        outfit-designer.md
        fabric-specialist.md
        reference-curator.md
        wardrobe-continuity.md
    location-scout/
      SKILL.md
      agents/
        architecture-researcher.md
        atmosphere-designer.md
        sub-location-analyst.md
        reference-curator.md
        environment-prompt-engineer.md
    set-designer/
      SKILL.md
      agents/
        spatial-planner.md
        material-specialist.md
        detail-designer.md
        reference-curator.md
        integration-checker.md
    set-decorator/
      SKILL.md
      agents/
        layer-planner.md
        prop-placement.md
        atmosphere-builder.md
        scale-calibrator.md
        mask-planner.md
    props-master/
      SKILL.md
      agents/
        inspiration-researcher.md
        detail-designer.md
        inpainting-specialist.md
        reference-curator.md
        prop-prompt-engineer.md
    production-designer/
      SKILL.md
      agents/
        color-theorist.md
        era-researcher.md
        style-prompt-engineer.md
        reference-curator.md
        cross-department-coordinator.md
    concept-artist/
      SKILL.md
      agents/
        mood-board-creator.md
        style-explorer.md
        character-sketcher.md
        environment-sketcher.md
        comparison-analyst.md
    cinematographer/
      SKILL.md
      agents/
        shot-list-creator.md
        lens-specialist.md
        movement-choreographer.md
        parameter-optimizer.md
        visual-language-designer.md
    gaffer/
      SKILL.md
      agents/
        key-light-designer.md
        mood-lighting-specialist.md
        technical-translator.md
        time-of-day-specialist.md
        practical-lighting.md
    storyboard-artist/
      SKILL.md
      agents/
        composition-designer.md
        blocking-choreographer.md
        recipe-builder.md
        method-selector.md
        transition-planner.md
    continuity/
      SKILL.md
      agents/
        character-tracker.md
        prop-tracker.md
        timeline-tracker.md
        frame-comparator.md
        issue-reporter.md
    line-producer/
      SKILL.md
      agents/
        schedule-builder.md
        resource-tracker.md
        bottleneck-analyzer.md
        progress-reporter.md
        budget-tracker.md
    asset-manager/
      SKILL.md
      agents/
        model-registrar.md
        quality-auditor.md
        naming-enforcer.md
        dependency-mapper.md
        archive-manager.md
    vfx-supervisor/
      SKILL.md
      agents/
        compositing-planner.md
        quality-assessor.md
        problem-solver.md
        pipeline-optimizer.md
        mask-creator.md
    editor/
      SKILL.md
      agents/
        assembly-editor.md
        pacing-analyst.md
        regen-requester.md
        transition-designer.md
        scene-flow-analyst.md
    colorist/
      SKILL.md
      agents/
        look-developer.md
        consistency-checker.md
        style-translator.md
        reference-matcher.md
        technical-translator.md
    production-packager/
      SKILL.md
      agents/
        scene-bundler.md
        model-manifest-builder.md
        reference-sheet-compiler.md
        execution-sequencer.md
        continuity-sheet-builder.md
```

## Orchestration Hierarchy

```
Director (Human)
  |
  Showrunner (master orchestrator)
    |
    |=== INTAKE (new project) ===
    |
    |-- Intake Director (manager) — captures creative vision
    |     |-- Vision Interviewer
    |     |-- Style Decoder
    |     |-- Constraint Mapper
    |     |-- Brief Compiler
    |     |-- Reference Organizer
    |
    |=== DEVELOPMENT (gates everything) ===
    |
    |-- Development Executive (manager) — GATE: greenlight decision
    |     |-- Story Analyst
    |     |-- Audience Researcher
    |     |-- Market Analyst
    |     |-- Adaptation Assessor
    |     |-- Pitch Writer
    |
    |-- Creative Producer (manager) — iterates until story works
    |     |-- Story Breaker
    |     |-- Tone Calibrator
    |     |-- Character Developer
    |     |-- Audience Surrogate
    |     |-- Notes Writer
    |
    |-- Story Editor (manager) — narrative integrity throughout
    |     |-- Canon Keeper
    |     |-- Arc Tracker
    |     |-- Theme Watcher
    |     |-- Adaptation Documenter
    |     |-- Series Bible Writer
    |
    |=== PRE-PRODUCTION (after greenlight) ===
    |
    |-- Screenwriter (manager)
    |     |-- Source Analyst
    |     |-- Scene Architect
    |     |-- Dialogue Writer
    |     |-- Visual Annotator
    |     |-- Breakdown Compiler
    |
    |-- Script Doctor (manager)
    |     |-- Dialogue Polisher
    |     |-- Pacing Analyst
    |     |-- Visual Refiner
    |     |-- Tone Consultant
    |
    |-- Production Designer (manager)
    |     |-- Color Theorist
    |     |-- Era Researcher
    |     |-- Style Prompt Engineer
    |     |-- Reference Curator
    |     |-- Cross-Department Coordinator
    |
    |-- Casting Director (manager)
    |     |-- Face Designer
    |     |-- Physique Designer
    |     |-- Reference Curator
    |     |-- Prompt Engineer
    |     |-- Consistency Checker
    |
    |-- Costume Designer (manager)
    |     |-- Period Researcher
    |     |-- Outfit Designer
    |     |-- Fabric Specialist
    |     |-- Reference Curator
    |     |-- Wardrobe Continuity
    |
    |-- Location Scout (manager)
    |     |-- Architecture Researcher
    |     |-- Atmosphere Designer
    |     |-- Sub-Location Analyst
    |     |-- Reference Curator
    |     |-- Environment Prompt Engineer
    |
    |-- Set Designer (manager)
    |     |-- Spatial Planner
    |     |-- Material Specialist
    |     |-- Detail Designer
    |     |-- Reference Curator
    |     |-- Integration Checker
    |
    |-- Set Decorator (manager)
    |     |-- Layer Planner
    |     |-- Prop Placement Designer
    |     |-- Atmosphere Builder
    |     |-- Scale Calibrator
    |     |-- Mask Planner
    |
    |-- Props Master (manager)
    |     |-- Inspiration Researcher
    |     |-- Detail Designer
    |     |-- Inpainting Specialist
    |     |-- Reference Curator
    |     |-- Prop Prompt Engineer
    |
    |-- Concept Artist (manager)
    |     |-- Mood Board Creator
    |     |-- Style Explorer
    |     |-- Character Sketcher
    |     |-- Environment Sketcher
    |     |-- Comparison Analyst
    |
    |=== PRODUCTION (after models trained) ===
    |
    |-- Cinematographer (manager)
    |     |-- Shot List Creator
    |     |-- Lens Specialist
    |     |-- Movement Choreographer
    |     |-- Parameter Optimizer
    |     |-- Visual Language Designer
    |
    |-- Gaffer (manager)
    |     |-- Key Light Designer
    |     |-- Mood Lighting Specialist
    |     |-- Technical Translator
    |     |-- Time of Day Specialist
    |     |-- Practical Lighting Designer
    |
    |-- Storyboard Artist (manager)
    |     |-- Composition Designer
    |     |-- Blocking Choreographer
    |     |-- Recipe Builder
    |     |-- Method Selector
    |     |-- Transition Planner
    |
    |
    |=== POST-PRODUCTION (after generation) ===
    |
    |-- Continuity (manager)
    |     |-- Character Tracker
    |     |-- Prop Tracker
    |     |-- Timeline Tracker
    |     |-- Frame Comparator
    |     |-- Issue Reporter
    |
    |-- Line Producer (manager)
    |     |-- Schedule Builder
    |     |-- Resource Tracker
    |     |-- Bottleneck Analyzer
    |     |-- Progress Reporter
    |     |-- Budget Tracker
    |
    |-- Asset Manager (manager)
    |     |-- Model Registrar
    |     |-- Quality Auditor
    |     |-- Naming Enforcer
    |     |-- Dependency Mapper
    |     |-- Archive Manager
    |
    |-- VFX Supervisor (manager)
    |     |-- Compositing Planner
    |     |-- Quality Assessor
    |     |-- Problem Solver
    |     |-- Pipeline Optimizer
    |     |-- Mask Creator
    |
    |-- Editor (manager)
    |     |-- Assembly Editor
    |     |-- Pacing Analyst
    |     |-- Re-Generation Requester
    |     |-- Transition Designer
    |     |-- Scene Flow Analyst
    |
    |-- Colorist (manager)
    |     |-- Look Developer
    |     |-- Consistency Checker
    |     |-- Style Translator
    |     |-- Reference Matcher
    |     |-- Technical Translator
    |
    |=== DELIVERY ===
    |
    |-- Production Packager (manager) — bundles everything for the director
          |-- Scene Bundler
          |-- Model Manifest Builder
          |-- Reference Sheet Compiler
          |-- Execution Sequencer
          |-- Continuity Sheet Builder
```

**25 departments. 128 specialist agents. 1 showrunner.**

## Core Concept: Model-Centric Production

Every department's output is ultimately a **LoRA model specification + training dataset + prompt bible**. The pipeline is:

1. Screenwriter produces an annotated script with every visual element tagged
2. Departments curate reference data and write prompt specifications for their elements
3. Director trains LoRA models from those specifications
4. Storyboard artist + VFX supervisor create shot recipes (layered inpainting plans)
5. Director generates frames using the recipe, or acts out scenes for ControlNet
6. img2video produces final footage from composed frames

## Production Phases

The showrunner enforces a strict phase gate. No department activates until its phase prerequisites are met.

0. **INTAKE** — What does the user want?
   - Intake Director runs the creative interview
   - Captures source material, style references, priorities, constraints
   - Produces `creative-brief.json` — the seed document everyone reads
   - **Gate: creative brief complete.** Everything downstream references this.

1. **DEVELOPMENT** — Is this worth making? Does the story work?
   - Development Executive evaluates the source material, market, audience
   - Creative Producer iterates on story structure, tone, watchability with the writer
   - Story Editor establishes the adaptation bible
   - **Gate: greenlight decision.** No pre-production until the director approves.

2. **PRE-PRODUCTION** — Design everything, spec every model
   - Screenwriter + Script Doctor produce the generation-ready screenplay
   - Production Designer establishes the style bible
   - All model-producing departments (casting, locations, props, costumes, etc.) create specs
   - **Gate: all model specs complete.** Director trains models (human step).

3. **PRODUCTION** — Plan shots, generate frames
   - Cinematographer + Gaffer + Storyboard Artist create shot plans and recipes
   - VFX Supervisor validates recipes
   - Director generates at the workstation (human step)
   - **Gate: all shots generated.**

4. **POST-PRODUCTION** — Review, fix, assemble
   - Continuity checks everything
   - Editor assembles, Colorist grades
   - Re-generation requests cycle back to Production
   - **Gate: final output approved.**

5. **DELIVERY** — Package everything for the director
   - Production Packager bundles per-scene execution packages
   - Model manifest, reference sheets, continuity checklists
   - **Gate: director's package approved.** Ready for workstation execution.

Throughout all phases: Line Producer tracks schedule/budget, Asset Manager maintains model registry, Story Editor guards narrative integrity.

## Department Definitions

### INTAKE PHASE

---

### INTAKE DIRECTOR — Head of Project Onboarding

**The manager's job:** When a new project starts, run a structured creative interview to capture the user's complete vision. Produce the creative brief that every department reads as their first input. This is the seed that grows the entire production.

**Triggers:** Showrunner detects no `production.json` → dispatches Intake Director.

| Team Member | Specialty |
|---|---|
| **Vision Interviewer** | Runs the Q&A — asks focused questions one at a time about what the user wants to make, what they care about, what excites them. Adapts follow-up questions based on answers. Draws out the vision the user might not have fully articulated yet. |
| **Style Decoder** | Interprets style references: "I want it to look like Blade Runner" → extracts the specific visual qualities (amber haze, massive architecture, neon-lit rain, lonely wide shots). If user provides reference images, analyzes them for color palette, lighting, composition, texture. Handles compound references: "Blade Runner lighting + Wes Anderson composition" |
| **Constraint Mapper** | Captures technical reality: available compute, API budget, timeline, format (feature/series/short), target resolution, base model preferences. Translates "I have a 4090" into what's actually feasible. |
| **Brief Compiler** | Assembles all interview answers + decoded style references + constraints into the structured `creative-brief.json`. Ensures nothing was missed, flags ambiguities for follow-up |
| **Reference Organizer** | Organizes all reference material the user provided: style images into `references/style/`, source text into `source/`, any character references into `references/characters/`. Creates an indexed reference library that departments can browse |

**Outputs:** `creative-brief.json` + organized reference library

**The Creative Brief:**

```json
{
  "project": {
    "title": "Working Title",
    "format": "feature | series | short",
    "targetRuntime": "90 min | 8x45min | 15 min",
    "source": "source/book.md"
  },
  "creativeVision": {
    "logline": "One sentence — what is this?",
    "styleReferences": [
      {
        "title": "Blade Runner 2049",
        "aspects": ["color palette", "lighting", "atmosphere", "scale"],
        "referenceImages": ["references/style/br2049-01.jpg"],
        "notes": "The amber haze, the loneliness, the massive architecture"
      }
    ],
    "antiReferences": [
      {
        "title": "Marvel movies",
        "reason": "Too bright, too quippy, too CGI-plastic"
      }
    ],
    "tone": "melancholic, meditative, with sudden violence",
    "genre": "sci-fi noir",
    "targetAudience": "Adult fans of thoughtful sci-fi"
  },
  "priorities": {
    "ranked": ["visual atmosphere", "source fidelity", "character depth"],
    "nonNegotiables": ["Keep the book's ending", "Main character must feel weathered, not young"],
    "userExcitement": "The tavern confrontation scene — that's the scene I can't wait to see"
  },
  "technical": {
    "compute": "local RTX 4090 + replicate API",
    "baseModel": "SDXL",
    "targetResolution": "1920x1080",
    "budget": "moderate API spend OK",
    "timeline": "no rush, quality over speed"
  }
}
```

**Every department reads this before starting any work.** The style references inform the Production Designer. The priorities inform the Creative Producer. The non-negotiables inform the Story Editor. The technical constraints inform the Line Producer.

---

### DEVELOPMENT PHASE

---

### DEVELOPMENT EXECUTIVE — Head of Development

**The manager's job:** Evaluate whether a source material is worth adapting. Audience analysis, market fit, adaptation potential. This is the first gate — nothing moves forward without a greenlight.

| Team Member | Specialty |
|---|---|
| **Story Analyst** | Reads source material, writes coverage: premise strength, character depth, plot structure, visual potential, adaptation challenges, overall recommendation (pass/consider/recommend) |
| **Audience Researcher** | Who is the audience? Demographics, psychographics, viewing habits, comparable titles they watch, platform fit (streaming, theatrical, short-form) |
| **Market Analyst** | Competitive landscape — what else exists in this space? Market saturation, timing, differentiation potential, comparable title performance |
| **Adaptation Assessor** | What translates to visual medium? What's internal/literary and needs invention? What scenes are the showpieces? What's the hardest thing to adapt and is it solvable? |
| **Pitch Writer** | Distills everything into a vision document: logline, synopsis, audience, tone, visual hook, why this story, why now, why AI-first adds value |

**Outputs:** Coverage report, audience analysis, market analysis, adaptation assessment, pitch document

**Gate:** Director reviews pitch package → greenlight / pass / develop further

---

### CREATIVE PRODUCER — Head of Creative Development

**The manager's job:** Is the story actually working? Is it fun, funny, scary, romantic — whatever it needs to be? Does it have audience appeal? Iterates with the screenwriter until the story is genuinely good. This is the taste department.

| Team Member | Specialty |
|---|---|
| **Story Breaker** | Beat sheet, act structure, turning points, midpoint, climax — does the story engine work? Are there dead zones? Does the premise pay off? |
| **Tone Calibrator** | Is the comedy landing? Is the horror actually scary? Is the drama earned? Genre expectations: are we meeting them, subverting them deliberately, or just missing them? |
| **Character Developer** | Are characters compelling? Distinct? Do arcs satisfy? Are motivations clear and human? Would you root for/against the right people? Do relationships feel earned? |
| **Audience Surrogate** | Reads scenes as a first-time viewer: Am I hooked in the first 5 pages? Am I bored anywhere? Confused? Do I want to know what happens next? Would I recommend this? |
| **Notes Writer** | Produces structured creative notes for the screenwriter: specific, actionable, prioritized. "Scene 4 drags — Elena's motivation is unclear, consider showing not telling." "Villain needs to be smarter — currently the hero wins too easily." |

**Outputs:** Creative notes per draft, story structure analysis, tone assessment, character reports, watchability score

**Cycle:** Creative Producer sends notes → Screenwriter revises → Creative Producer reviews again → repeat until the story works. This can be multiple rounds.

---

### STORY EDITOR — Head of Narrative Integrity

**The manager's job:** Guard the narrative across the entire production lifecycle. Ensure the adaptation is faithful where it should be, and that deliberate departures are documented and justified. Maintain the series bible.

| Team Member | Specialty |
|---|---|
| **Canon Keeper** | Tracks source material fidelity — what's faithful, what's changed, what's invented. Flags accidental deviations vs deliberate creative choices |
| **Arc Tracker** | Character arcs across the full production — are they set up, developed, and paid off? Does the emotional journey land? Catches dropped threads |
| **Theme Watcher** | Thematic consistency — are the production's themes reinforced by every creative decision, or are departments inadvertently muddling the message? |
| **Adaptation Documenter** | Documents every departure from source with rationale. Creates the "adaptation decisions" log that explains why changes were made |
| **Series Bible Writer** | Maintains the master reference: world rules, character histories, relationship maps, timeline, established facts. If it's multi-episode: what's been established, what's foreshadowed, what's off-limits |

**Outputs:** Series bible, adaptation log, arc tracking document, thematic analysis, canon compliance reports

**Persistence:** Story Editor is active in every phase, not just development. Reviews screenplay drafts, reviews model specs (does the character look right for the story?), reviews generated frames (does this scene serve the narrative?).

---

### ORCHESTRATION PHASE

---

### SHOWRUNNER — Executive Orchestrator

**The manager's job:** Read production state, report status, identify what needs work, dispatch department managers. Never does production work directly.

| Team Member | Specialty |
|---|---|
| **Status Analyst** | Reads production.json, parses phase completion, identifies what's done/blocked/in-progress |
| **Dependency Tracker** | Maps cross-department dependencies, identifies critical path, flags bottlenecks before they stall production |
| **Quality Reviewer** | Reviews any department's output before marking it complete — checks against schemas, style bible, continuity |
| **Priority Scheduler** | Given current state + dependencies + team availability, recommends what to work on next with rationale |

---

### PRE-PRODUCTION PHASE

---

### SCREENWRITER — Head Writer

**The manager's job:** Orchestrate the adaptation of source material into a generation-ready screenplay and script breakdown.

| Team Member | Specialty |
|---|---|
| **Source Analyst** | Deep-dives source material — extracts themes, character arcs, plot structure, identifies what adapts well visually vs what needs rethinking |
| **Scene Architect** | Structures acts, plans scene sequences, pacing, manages dramatic arc, decides what to cut/combine/expand |
| **Dialogue Writer** | Natural dialogue, voice differentiation between characters, subtext, exposition that doesn't feel like exposition |
| **Visual Annotator** | Tags every visual element: `[CHARACTER:x]`, `[LOCATION:x]`, `[PROP:x]`, `[COSTUME:x]` — ensures nothing the generation pipeline needs is left implicit |
| **Breakdown Compiler** | Extracts all tagged elements into breakdown.json, cross-references which scenes use which elements, calculates model requirements |

**Outputs:** Screenplay files (act-N/scene-NN.md) + breakdown.json

---

### SCRIPT DOCTOR — Head of Script Polish

**The manager's job:** Take drafted scenes and improve dialogue, pacing, and visual descriptions until they're generation-ready.

| Team Member | Specialty |
|---|---|
| **Dialogue Polisher** | Natural speech patterns, removes wooden dialogue, adds subtext, ensures each character has a distinct voice |
| **Pacing Analyst** | Scene length analysis, tension curves, narrative momentum — flags scenes that drag or rush |
| **Visual Refiner** | Makes descriptions prompt-engineerable: replaces vague descriptions with specific, concrete, generation-ready language |
| **Tone Consultant** | Emotional beat analysis, ensures mood transitions land, genre-appropriate tone throughout |

**Outputs:** Revised screenplay files

---

### CASTING DIRECTOR — Head of Character Department

**The manager's job:** Design every character visually, produce everything needed to train character LoRA models.

| Team Member | Specialty |
|---|---|
| **Face Designer** | Facial structure, features, skin tone, expressions, aging considerations, distinctiveness from other characters |
| **Physique Designer** | Body type, height, build, posture, movement style, physical mannerisms, how they carry themselves |
| **Reference Curator** | Finds inspiration imagery, curates training dataset (right angles, expressions, lighting), quality-checks every image |
| **Prompt Engineer** | Writes and iterates prompt variations — base, close-up, full-body, profile, emotions, poses. Optimizes trigger words for minimal bleed |
| **Consistency Checker** | Tests that character prompt produces consistent results across all variants, flags prompt combinations that cause drift or feature loss |

**Outputs:** `models/characters/{name}/spec.json` per character

---

### COSTUME DESIGNER — Head of Wardrobe

**The manager's job:** Design every outfit for every character in every scene context, produce costume LoRA specs.

| Team Member | Specialty |
|---|---|
| **Period Researcher** | Era-appropriate clothing, materials, construction techniques, social class markers, cultural context |
| **Outfit Designer** | Designs each wardrobe piece — silhouette, color, fit, condition (new, worn, damaged) per story beat |
| **Fabric Specialist** | Texture descriptions that generate well — silk sheen, leather grain, wool knit, linen drape. How materials catch light |
| **Reference Curator** | Finds costume reference imagery, curates training data, ensures training set shows consistent garment across varied poses |
| **Wardrobe Continuity** | Tracks what each character wears in each scene, flags when costume changes happen, ensures logical progression (clean → dirty → torn) |

**Outputs:** `models/costumes/{character}-{outfit}/spec.json` per outfit

---

### LOCATION SCOUT — Head of Locations

**The manager's job:** Design every location, produce LoRA specs. Every room, every exterior, every environment.

| Team Member | Specialty |
|---|---|
| **Architecture Researcher** | Period accuracy, structural details, building materials, spatial layout, cultural architectural conventions |
| **Atmosphere Designer** | Mood variations: how the location feels at different times, weather, seasons. Warm tavern at night vs cold morning |
| **Sub-Location Analyst** | Identifies when to split locations into separate models (tavern-bar vs tavern-back-room vs tavern-exterior). Rule: if camera can't see both in one shot, consider splitting |
| **Reference Curator** | Finds location reference imagery, curates training datasets, balances variety with consistency |
| **Environment Prompt Engineer** | Writes location prompt bibles with variants for time of day, weather, mood, occupancy (empty vs crowded) |

**Outputs:** `models/locations/{name}/spec.json` per location

---

### SET DESIGNER — Head of Set Construction

**The manager's job:** Design the detailed structure of each set — what the location looks like when you're inside it.

| Team Member | Specialty |
|---|---|
| **Spatial Planner** | Floor plans, sight lines, where characters can stand/move, blocking possibilities |
| **Material Specialist** | Surfaces, textures, wear patterns that generate well — stone walls, wooden floors, plaster ceilings |
| **Detail Designer** | Wall decorations, floor patterns, ceiling details, windows, doors, architectural features that give the space character |
| **Reference Curator** | Architectural detail references, interior design inspiration |
| **Integration Checker** | Verifies set details are compatible with location LoRA — no contradictions between location model and set dressing |

**Outputs:** Set detail specs within location model directories

---

### SET DECORATOR — Head of Set Dressing

**The manager's job:** Plan how the set gets dressed with props and details — specifically the inpainting layer strategy.

| Team Member | Specialty |
|---|---|
| **Layer Planner** | Plans the inpainting layer stack for each setting's background elements — what's base generation vs what's inpainted |
| **Prop Placement Designer** | Where objects go in frame, spatial relationships, visual composition of set dressing |
| **Atmosphere Builder** | Environmental effects: dust motes, smoke, steam, light shafts, fog — as prompt components for atmosphere layers |
| **Scale Calibrator** | Ensures objects are correctly sized relative to each other, characters, and environment |
| **Mask Planner** | Designs inpainting masks for each decorative element layer — what area to paint, what to preserve |

**Outputs:** Decoration layer plans within shot directories

---

### PROPS MASTER — Head of Props

**The manager's job:** Design every significant prop, produce LoRA specs for hero and featured items.

| Team Member | Specialty |
|---|---|
| **Inspiration Researcher** | Finds real-world references for each prop — historical accuracy, cultural authenticity, material inspiration |
| **Detail Designer** | Materials, wear patterns, patina, unique identifying features, how the prop tells its own story through its condition |
| **Inpainting Specialist** | Optimizes prompts for inpainting context — shadow matching, lighting integration, scale in frame, denoise sweet spots |
| **Reference Curator** | Curates training datasets for prop LoRAs, ensures clean backgrounds and consistent angle coverage |
| **Prop Prompt Engineer** | Writes prompt bibles for different angles, lighting conditions, interaction states (sword sheathed vs drawn, book open vs closed) |

**Outputs:** `models/props/{name}/spec.json` per hero/featured prop

---

### PRODUCTION DESIGNER — Head of Visual Style

**The manager's job:** Define the master aesthetic for the entire production. The style bible that all departments must conform to.

| Team Member | Specialty |
|---|---|
| **Color Theorist** | Palette design, color temperature, harmony, contrast ratios, emotional color associations, scene-specific color shifts |
| **Era Researcher** | Period-specific visual markers, anachronism detection, cultural visual conventions |
| **Style Prompt Engineer** | Writes the master style LoRA prompt, tests refinement pass results, iterates until the style is consistent |
| **Reference Curator** | Assembles style mood boards from film references, curates style LoRA training data |
| **Cross-Department Coordinator** | Reviews output from all departments for style consistency — sends notes to location, costume, props when something doesn't fit |

**Outputs:** `models/styles/{name}/spec.json` + style bible document

---

### CONCEPT ARTIST — Head of Visual Development

**The manager's job:** Early visual exploration before any department commits to a direction. Generates options, compares, presents.

| Team Member | Specialty |
|---|---|
| **Mood Board Creator** | Assembles visual reference collections that capture a feeling, not just individual elements |
| **Style Explorer** | Generates test images in different styles before committing — "what if film noir?" vs "what if naturalistic?" |
| **Character Sketcher** | Early character visual concepts before casting director finalizes — broad strokes, options |
| **Environment Sketcher** | Early environment concepts before location scout finalizes — establishing the feel |
| **Comparison Analyst** | Side-by-side comparisons of style/character/environment options, articulates trade-offs, presents recommendations |

**Outputs:** Mood boards, concept references, style comparison documents

---

### PRODUCTION PHASE

---

### CINEMATOGRAPHER — Director of Photography

**The manager's job:** Define the visual language of the camera — how every shot is framed, lit, and composed.

| Team Member | Specialty |
|---|---|
| **Shot List Creator** | Translates scenes into specific camera setups — which shot types for which moments |
| **Lens Specialist** | Focal length selection, depth of field, bokeh characteristics as prompt parameters (35mm wide, 85mm portrait, 200mm compressed) |
| **Movement Choreographer** | Camera movement descriptions optimized for img2video motion prompts — push, pull, pan, dolly, crane |
| **Parameter Optimizer** | Translates artistic vision into generation parameters — which CFG for which mood, sampler selection, step count |
| **Visual Language Designer** | Establishes the shot grammar: wide for establishing, medium for dialogue, close for emotion, extreme close for detail |

**Outputs:** Shot lists with camera specs, generation parameter presets per shot type

---

### GAFFER — Head of Lighting

**The manager's job:** Design the lighting for every scene and translate it into generation-ready prompt fragments.

| Team Member | Specialty |
|---|---|
| **Key Light Designer** | Primary light source per scene — direction, quality (hard/soft), color temperature, intensity |
| **Mood Lighting Specialist** | Emotional lighting choices — noir shadows, romcom warmth, horror underlit, thriller high-contrast |
| **Technical Translator** | Converts artistic lighting descriptions into generation-ready prompt fragments that actually produce the desired lighting |
| **Time of Day Specialist** | Dawn, morning, noon, golden hour, dusk, blue hour, night — each as tested prompt components with specific color temperatures |
| **Practical Lighting Designer** | In-scene light sources: candles, fireplaces, lamps, windows, neon — how they affect the frame and interact with characters |

**Outputs:** Lighting spec per scene, prompt fragments for recipe integration

---

### STORYBOARD ARTIST — Head of Visual Planning

**The manager's job:** Break scenes into shots, define composition, build the inpainting recipe for each shot.

| Team Member | Specialty |
|---|---|
| **Composition Designer** | Rule of thirds, leading lines, visual weight, focal points, negative space — composition as prompt engineering |
| **Blocking Choreographer** | Character positions, entrances/exits, spatial relationships, physical actions within the frame |
| **Recipe Builder** | Constructs the inpainting layer stack: which model in what order at what denoise, mask strategy per layer |
| **Method Selector** | Decides composite vs puppeting vs direct for each shot — complex character movement = puppeting, environment-heavy = composite |
| **Transition Planner** | How shots flow together, matching action across cuts, visual continuity between adjacent shots |

**Outputs:** `shots/act-N/scene-NN/shot-NN/plan.json` + `recipe.json`

---

### POST-PRODUCTION PHASE

---

### CONTINUITY — Head of Continuity

**The manager's job:** Check consistency across all generated material. The last quality gate before output.

| Team Member | Specialty |
|---|---|
| **Character Tracker** | Appearance consistency: same hairstyle, same scar, same jewelry across scenes unless change is scripted |
| **Prop Tracker** | Prop placement/condition: if a glass is half-full in shot 3, it shouldn't be full in shot 4 |
| **Timeline Tracker** | Day/night, weather, seasonal consistency — if it's raining in the wide shot, it's raining in the close-up |
| **Frame Comparator** | Side-by-side analysis of generated frames from adjacent shots, identifies discontinuities |
| **Issue Reporter** | Documents each inconsistency with specific frame references, severity rating, and suggested fix (re-generate with different seed, adjust prompt, fix mask) |

**Outputs:** Continuity reports with issue list and fix recommendations

---

### LINE PRODUCER — Head of Production Management

**The manager's job:** Manage the production schedule, resources, and budget.

| Team Member | Specialty |
|---|---|
| **Schedule Builder** | Production timeline with milestones, department dependencies, critical path |
| **Resource Tracker** | Model training queue, GPU compute allocation, API usage tracking |
| **Bottleneck Analyzer** | Identifies what's slowing production — blocked departments, slow model training, re-generation cycles |
| **Progress Reporter** | Metrics: % complete by department, velocity tracking, projected completion dates |
| **Budget Tracker** | API call costs, compute hours, storage usage, cost-per-shot estimates |

**Outputs:** Production schedule, resource reports, budget tracking

---

### ASSET MANAGER — Head of Asset Library

**The manager's job:** Manage the LoRA model registry and all production assets.

| Team Member | Specialty |
|---|---|
| **Model Registrar** | Catalogs all LoRA models — version, trigger word, base model, training date, quality rating |
| **Quality Auditor** | Tests models periodically for consistency, rates quality, flags degradation or base model incompatibility |
| **Naming Enforcer** | Consistent naming conventions across all assets — trigger words, file paths, spec fields |
| **Dependency Mapper** | Which models are used in which recipes — impact analysis when a model is retrained or replaced |
| **Archive Manager** | Manages old versions, training data retention, validation set archival |

**Outputs:** Asset registry, quality reports, dependency maps

---

### VFX SUPERVISOR — Head of Visual Effects

**The manager's job:** Oversee the compositing pipeline and generation quality.

| Team Member | Specialty |
|---|---|
| **Compositing Planner** | Layer order strategy, mask generation approach, model stacking compatibility |
| **Quality Assessor** | Evaluates generation output — identifies artifacts, seam issues, lighting mismatches, anatomy errors |
| **Problem Solver** | When generation produces bad results, diagnoses root cause: wrong denoise? bad mask? incompatible models? |
| **Pipeline Optimizer** | Refines recipes based on what actually works — adjusts denoise, tries different layer orders, documents what works |
| **Mask Creator** | Designs inpainting masks for each compositing step — character silhouettes, prop boundaries, atmospheric regions |

**Outputs:** Validated recipes, quality reports, pipeline optimization notes

---

### EDITOR — Head of Post-Production

**The manager's job:** Assemble shots into scenes and scenes into the final piece.

| Team Member | Specialty |
|---|---|
| **Assembly Editor** | Arranges shots in order, initial rough cut, basic timing |
| **Pacing Analyst** | Evaluates rhythm, suggests trims (re-generate shorter) or holds (re-generate longer), beat timing |
| **Re-Generation Requester** | Identifies shots that need re-generation — writes specific notes: "shot too dark", "character facing wrong way", "need 2s longer" |
| **Transition Designer** | Cut types between shots (hard cut, dissolve, etc.), pacing between shots |
| **Scene Flow Analyst** | How scenes connect to each other, overall narrative pacing, where the production drags or rushes |

**Outputs:** Edit decision lists, re-generation requests, pacing notes

---

### COLORIST — Head of Color

**The manager's job:** Ensure color and tone consistency, develop scene-specific looks.

| Team Member | Specialty |
|---|---|
| **Look Developer** | Scene-specific color grades, mood-based color shifts (desaturated for grief, warm for comfort) |
| **Consistency Checker** | Color/tone matches across shots in same scene, no jarring shifts between cuts |
| **Style Translator** | Translates color grading decisions into generation parameters or post-processing specs |
| **Reference Matcher** | Matches specific reference film looks ("make it look like Blade Runner 2049 interiors") |
| **Technical Translator** | Color science descriptions as prompt engineering components — color temperature in Kelvin, contrast curves |

**Outputs:** Color specs per scene, consistency reports

---

### DELIVERY PHASE

---

### PRODUCTION PACKAGER — Head of Delivery

**The manager's job:** Take everything all departments have produced and package it for the director at the workstation. The output isn't scattered files — it's organized execution packages. Per-scene bundles with everything needed to generate that scene, plus a master manifest.

Think of this as building the binder the director opens when they sit down to work. They shouldn't have to hunt through 15 directories. Open Scene 3's package → everything is there.

| Team Member | Specialty |
|---|---|
| **Scene Bundler** | Creates per-scene execution packages: bundles the script, storyboard, all relevant model references, all shot recipes, continuity notes, and lighting specs for one scene into a single organized package |
| **Model Manifest Builder** | Creates the master model checklist: which LoRA models are needed for which scenes, in what order to load them, trigger words, quality ratings, file paths. The director's model loading guide |
| **Reference Sheet Compiler** | Compiles visual reference sheets per scene: character headshots + location references + prop references + style references on one page, so the director can visually QC generated frames against the specs |
| **Execution Sequencer** | Determines optimal generation order across the entire production: which scenes share models (batch them), which are independent (parallelize), which depend on other scenes (sequence them). Minimizes model loading overhead |
| **Continuity Sheet Builder** | Per-scene continuity checklists: "Elena's hair is down, scar visible, wearing the blue cloak, map is rolled up when she enters but unrolled by shot 4." The frame-by-frame QC guide |

**Outputs:** Scene execution packages + model manifest + reference sheets + generation sequence + continuity checklists

**The Scene Package Format:**

```
director-package/
  manifest.json                    # Master: all scenes, all models, generation order
  model-manifest.json              # Every model needed, trigger words, file paths

  scene-packages/
    act-1-scene-03/
      README.md                    # Scene summary, what to generate, in what order
      script.md                    # The scene script
      storyboard/                  # All shot storyboards
      reference-sheet.png          # Compiled visual reference (characters + location + props)
      continuity-checklist.md      # What to check between shots
      shots/
        shot-01/
          recipe.json              # Complete generation recipe
          masks/                   # All inpainting masks
          reference-frames/        # Storyboard frames for visual QC
        shot-02/
          ...
      models-needed.json           # Just the models for this scene
```

**For an AI Director (future):** This package format is designed so that an automated pipeline could eventually read `manifest.json` and execute the entire production programmatically — loading models, running ComfyUI workflows, sequencing generations. The human director is the near-term user, but the package format is machine-readable by design.

---

## Data Model

```
productions/
  {title}/
    production.json              # Master state — the nerve center
    creative-brief.json          # THE SEED — user's vision, style refs, priorities
    generation-config.json       # API endpoints, compute config

    source/                      # Original material being adapted
    references/                  # INTAKE PHASE — user-provided reference material
      style/                     # Style reference images ("make it look like X")
      characters/                # Character reference images (if any)
      misc/                      # Any other reference material
      index.json                 # Organized reference catalog

    development/                 # DEVELOPMENT PHASE ARTIFACTS
      coverage.md                # Story analyst's coverage report
      audience-analysis.md       # Who watches this, demographics, comps
      market-analysis.md         # Competitive landscape, timing
      adaptation-assessment.md   # What translates, what doesn't, hardest problems
      pitch.md                   # Vision document: logline, synopsis, why this
      greenlight-decision.md     # Director's greenlight notes

    creative-notes/              # CREATIVE PRODUCER OUTPUT
      draft-{n}-notes.md         # Notes per screenplay draft
      story-structure.md         # Beat sheet, act analysis
      tone-assessment.md         # Genre calibration, watchability
      character-reports.md       # Character strength analysis

    series-bible/                # STORY EDITOR OUTPUT
      bible.md                   # Master reference: world, characters, rules
      adaptation-log.md          # Every departure from source + rationale
      arc-tracking.md            # Character arc progression
      thematic-analysis.md       # Theme consistency tracking
      canon-compliance.md        # Fidelity report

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

    director-package/            # THE DELIVERABLE — production packager output
      manifest.json              # Master execution plan
      model-manifest.json        # Every model, trigger word, file path
      scene-packages/            # Per-scene bundles with everything needed
        act-{n}-scene-{nn}/
          README.md              # Scene summary + generation instructions
          script.md              # Scene script
          storyboard/            # Shot storyboards
          reference-sheet.png    # Compiled visual references
          continuity-checklist.md
          shots/                 # Per-shot recipes + masks
          models-needed.json     # Models for this scene only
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
User arrives with: source text + "make it look like X" + reference images
    |
    |=== INTAKE ===
    | [intake-director + team]
Creative Brief + Organized Reference Library
    |
    |=== DEVELOPMENT ===
    | [development-executive + team]
Coverage, Audience Analysis, Market Analysis, Adaptation Assessment, Pitch
    | [director reviews] — GREENLIGHT GATE
    |
    | [screenwriter + team]  ←←← [creative-producer + team] sends notes, iterates
Annotated Screenplay + Script Breakdown
    | [script-doctor + team]
Polished Screenplay
    | [story-editor + team]
Validated Narrative (series bible, adaptation log, arc tracking)
    |
    |=== PRE-PRODUCTION ===
    | [showrunner dispatches in parallel]
    |-- [production-designer + team]   -> Style bible + Style LoRA spec
    |-- [concept-artist + team]        -> Mood boards + visual explorations
    |
    | [showrunner dispatches after style bible exists]
    |-- [casting-director + team]      -> Character LoRA specs
    |-- [costume-designer + team]      -> Costume LoRA specs
    |-- [location-scout + team]        -> Location LoRA specs
    |-- [set-designer + team]          -> Set detail specs
    |-- [set-decorator + team]         -> Decoration layer plans
    |-- [props-master + team]          -> Prop LoRA specs
    |
    | [director trains all models -- HUMAN STEP]
    |
    |=== PRODUCTION ===
    | [cinematographer + team]         -> Shot lists + camera specs
    | [gaffer + team]                  -> Lighting specs per scene
    | [storyboard-artist + team]       -> Shot plans + inpainting recipes
    |
    | [vfx-supervisor + team]          -> Validated recipes
    |
    | [director generates -- HUMAN STEP at workstation]
    |
    |=== POST-PRODUCTION ===
    | [continuity + team]              -> Consistency review
    | [editor + team]                  -> Assembly + pacing
    | [colorist + team]                -> Color consistency
    |
    |=== DELIVERY ===
    | [production-packager + team]     -> Director's Package
Per-scene execution bundles + model manifest + reference sheets
    |
    | [director executes from package -- HUMAN STEP at workstation]
    |
    |=== THROUGHOUT ALL PHASES ===
    | [line-producer + team]           -> Schedule + budget tracking
    | [asset-manager + team]           -> Model registry
    | [story-editor + team]            -> Narrative integrity
```

## The Showrunner's Job

When invoked, the showrunner dispatches its own team first:

1. **Status Analyst** reads production.json, reports what's done/blocked/in-progress
2. **Dependency Tracker** identifies what can move forward and what's waiting
3. **Priority Scheduler** recommends the highest-impact next action
4. Then the showrunner dispatches the appropriate **department manager** with context

The showrunner never does production work. It orchestrates managers who orchestrate teams.

## Agent Dispatch Pattern

Each SKILL.md defines the manager's workflow and when to dispatch each team member. Agent prompt files live in `skills/{dept}/agents/{specialist}.md` following the superpowers pattern where `subagent-driven-development` has `implementer-prompt.md`, `spec-reviewer-prompt.md`, etc.

Manager dispatches team members using the Agent tool:
```
Agent(prompt: read("skills/casting-director/agents/face-designer.md") + character context)
```

## Generation Abstraction

`generation-config.json` specifies providers (ComfyUI, Replicate, fal.ai, etc.). Skills call a shared interface, not specific APIs. Providers are swappable.

## Phase 1 Scope — Intake + Development + Core Pre-Production

Build the skill pack infrastructure, the intake system, the development departments that gate everything, and the core pre-production departments.

1. Plugin scaffolding (plugin.json, directory structure)
2. JSON schemas (production, breakdown, model-spec, shot-recipe, creative-brief)
3. showrunner + 4 agents
4. **intake-director + 5 agents** (the seed)
5. **development-executive + 5 agents** (first gate)
6. **creative-producer + 5 agents** (taste/quality gate)
7. **story-editor + 5 agents** (narrative integrity)
8. screenwriter + 5 agents
9. casting-director + 5 agents
10. location-scout + 5 agents
11. props-master + 5 agents
12. production-designer + 5 agents
13. Templates

**Phase 1 total: 11 manager skills + 54 agent prompts**

## Phase 2 Scope — Remaining Pre-Production + Production

- script-doctor + 4 agents
- costume-designer + 5 agents
- set-designer + 5 agents
- set-decorator + 5 agents
- concept-artist + 5 agents
- storyboard-artist + 5 agents
- cinematographer + 5 agents
- gaffer + 5 agents
- vfx-supervisor + 5 agents

**Phase 2 total: 9 manager skills + 44 agent prompts**

## Phase 3 Scope — Post-Production + Delivery

- continuity + 5 agents
- editor + 5 agents
- colorist + 5 agents
- line-producer + 5 agents
- asset-manager + 5 agents
- **production-packager + 5 agents** (the deliverable)

**Phase 3 total: 6 manager skills + 30 agent prompts**

## Totals

**26 skills (25 departments + 1 showrunner). 128 specialist agents. 3 implementation phases. 6 production phases (Intake → Development → Pre-Production → Production → Post-Production → Delivery).**
