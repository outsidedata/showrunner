# Showrunner Skill Pack — Phase 1 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build the Phase 1 showrunner skill pack — a Claude Code plugin containing 11 department manager skills, 54 specialist agent prompts, JSON schemas, and templates.

**What we're building:** Markdown files. Every skill is a SKILL.md. Every agent is a prompt .md file. Schemas are JSON. The plugin is a directory of text files that Claude Code loads to orchestrate AI film production.

**Architecture:** Claude Code skill pack. `skills/{department}/SKILL.md` = manager, `skills/{department}/agents/*.md` = team.

---

### Task 1: Plugin Scaffolding + Directory Structure

Create the entire directory tree and plugin config.

**Create:**

```
.claude-plugin/plugin.json
.gitignore
README.md
schemas/
templates/
skills/intake-director/agents/
skills/development-executive/agents/
skills/creative-producer/agents/
skills/story-editor/agents/
skills/showrunner/agents/
skills/screenwriter/agents/
skills/casting-director/agents/
skills/location-scout/agents/
skills/props-master/agents/
skills/production-designer/agents/
```

**plugin.json:**
```json
{
  "name": "showrunner",
  "description": "AI-first film production pipeline: every film role reimagined for LoRA models, layered inpainting, and img2video generation",
  "version": "0.1.0",
  "author": { "name": "Bill" },
  "license": "MIT",
  "keywords": ["film", "production", "lora", "text2image", "img2video", "controlnet", "inpainting", "showrunner"]
}
```

**Commit:** `feat: scaffold plugin structure with all Phase 1 directories`

---

### Task 2: JSON Schemas

Define the data contracts all skills read/write.

**Create:**
- `schemas/creative-brief.schema.json` — the intake seed document
- `schemas/production.schema.json` — master production state
- `schemas/breakdown.schema.json` — script breakdown (tagged elements)
- `schemas/model-spec.schema.json` — shared LoRA model specification
- `schemas/shot-recipe.schema.json` — per-shot inpainting recipe
- `schemas/README.md` — brief explanation of each schema

All schemas per design doc. The creative-brief schema matches the `creative-brief.json` format from the Intake Director design.

**Commit:** `feat: add JSON schemas for production data model`

---

### Task 3: Showrunner Skill + Agents

The master orchestrator. Reads production state, enforces phase gates, dispatches department managers.

**Create:**
- `skills/showrunner/SKILL.md` — the orchestrator skill
- `skills/showrunner/agents/status-analyst.md`
- `skills/showrunner/agents/dependency-tracker.md`
- `skills/showrunner/agents/quality-reviewer.md`
- `skills/showrunner/agents/priority-scheduler.md`

**SKILL.md must cover:**
- Phase gate enforcement (Intake → Development → Pre-Production → Production → Post → Delivery)
- New project detection → dispatch Intake Director
- Reading production.json → dispatch Status Analyst
- Dependency graph → dispatch Dependency Tracker
- Next action recommendation → dispatch Priority Scheduler
- Quality gates → dispatch Quality Reviewer before marking phase complete
- Department registry: table of all departments, what they produce, which phase, when to deploy
- How to dispatch: `Agent(prompt: read("skills/{dept}/agents/{specialist}.md") + context)`

**Each agent prompt must include:**
- Role description
- Inputs (what files to read)
- Outputs (what to produce, what format)
- Specific instructions for the task
- What to report back to the manager

**Commit:** `feat: implement showrunner orchestrator skill with agent team`

---

### Task 4: Intake Director Skill + Agents

The creative interview system. First thing that runs on a new project.

**Create:**
- `skills/intake-director/SKILL.md`
- `skills/intake-director/agents/vision-interviewer.md`
- `skills/intake-director/agents/style-decoder.md`
- `skills/intake-director/agents/constraint-mapper.md`
- `skills/intake-director/agents/brief-compiler.md`
- `skills/intake-director/agents/reference-organizer.md`

**SKILL.md must cover:**
- The Q&A flow: what questions to ask, in what order, how to adapt based on answers
- Handling different input types: famous movie reference (Claude knows it) vs uploaded images vs both
- Compound style references: "Blade Runner lighting + Wes Anderson composition"
- Anti-references: what the user does NOT want
- Priority capture: what matters most, non-negotiables, the scene they're most excited about
- Technical constraint mapping
- Producing creative-brief.json per schema
- Setting up the production directory structure

**Vision Interviewer agent:** Runs the actual Q&A. One question at a time. Draws out unstated preferences. Multiple choice when possible.

**Style Decoder agent:** Takes "make it look like X" + any reference images and produces structured style analysis: color palette, lighting quality, composition style, texture, atmosphere.

**Commit:** `feat: implement intake director skill with creative interview system`

---

### Task 5: Development Executive Skill + Agents

First gate. Evaluates whether the project is worth making.

**Create:**
- `skills/development-executive/SKILL.md`
- `skills/development-executive/agents/story-analyst.md`
- `skills/development-executive/agents/audience-researcher.md`
- `skills/development-executive/agents/market-analyst.md`
- `skills/development-executive/agents/adaptation-assessor.md`
- `skills/development-executive/agents/pitch-writer.md`

**SKILL.md must cover:**
- Manager workflow: dispatch analysts → compile findings → produce pitch package → present to director for greenlight
- Reads: creative-brief.json + source material
- Outputs: development/ directory artifacts (coverage.md, audience-analysis.md, etc.)
- Greenlight criteria: what makes a project worth proceeding with
- Updating production.json development phase status

**Story Analyst agent:** Reads source material front to back. Writes coverage: premise, character depth, plot structure, visual potential, adaptation challenges, recommendation (pass/consider/recommend).

**Commit:** `feat: implement development executive skill with analyst team`

---

### Task 6: Creative Producer Skill + Agents

The taste department. Iterates with the screenwriter until the story works.

**Create:**
- `skills/creative-producer/SKILL.md`
- `skills/creative-producer/agents/story-breaker.md`
- `skills/creative-producer/agents/tone-calibrator.md`
- `skills/creative-producer/agents/character-developer.md`
- `skills/creative-producer/agents/audience-surrogate.md`
- `skills/creative-producer/agents/notes-writer.md`

**SKILL.md must cover:**
- The iteration loop: read draft → dispatch analysts → compile notes → send to screenwriter → review revision → repeat until good
- Quality bar: what "good enough" means for each genre (comedy lands, horror scares, drama earns its beats)
- Reads: creative-brief.json (priorities, tone) + screenplay drafts
- Outputs: creative-notes/ directory artifacts
- When to stop iterating and approve

**Audience Surrogate agent:** The most important one. Reads scenes purely as a viewer. Reports: Am I hooked? Bored? Confused? Do I care? Would I keep watching?

**Commit:** `feat: implement creative producer skill with taste team`

---

### Task 7: Story Editor Skill + Agents

Narrative integrity. Active across all phases.

**Create:**
- `skills/story-editor/SKILL.md`
- `skills/story-editor/agents/canon-keeper.md`
- `skills/story-editor/agents/arc-tracker.md`
- `skills/story-editor/agents/theme-watcher.md`
- `skills/story-editor/agents/adaptation-documenter.md`
- `skills/story-editor/agents/series-bible-writer.md`

**SKILL.md must cover:**
- Cross-phase persistence: story editor is consulted in development, pre-production, AND production
- Reads: source material + creative-brief.json + screenplay + model specs
- Outputs: series-bible/ directory artifacts
- Deliberate vs accidental deviations from source
- The series bible format: world rules, character histories, relationships, timeline, established facts

**Commit:** `feat: implement story editor skill with narrative integrity team`

---

### Task 8: Screenwriter Skill + Agents

Adapts source material into generation-ready screenplay.

**Create:**
- `skills/screenwriter/SKILL.md`
- `skills/screenwriter/agents/source-analyst.md`
- `skills/screenwriter/agents/scene-architect.md`
- `skills/screenwriter/agents/dialogue-writer.md`
- `skills/screenwriter/agents/visual-annotator.md`
- `skills/screenwriter/agents/breakdown-compiler.md`

**SKILL.md must cover:**
- Scene script format (markdown with visual element tags)
- Tagging convention: `[CHARACTER:name]`, `[LOCATION:name]`, `[PROP:name]`, `[COSTUME:character-outfit]`
- What "prompt-engineerable" means: specific physical details, not vibes
- The two outputs: screenplay files + breakdown.json
- Reads: source material + creative-brief.json + creative-notes (from producer)
- Outputs: screenplay/ directory
- Handling revision notes from creative producer

**Visual Annotator agent:** The critical one. Goes through every line and ensures nothing the generation pipeline needs is left implicit. "An old table" becomes "a weathered oak table with iron studs and deep scratches."

**Breakdown Compiler agent:** Extracts all tagged elements into breakdown.json per schema. Cross-references scenes.

**Commit:** `feat: implement screenwriter skill with adaptation team`

---

### Task 9: Casting Director Skill + Agents

Designs characters, produces LoRA model specifications.

**Create:**
- `skills/casting-director/SKILL.md`
- `skills/casting-director/agents/face-designer.md`
- `skills/casting-director/agents/physique-designer.md`
- `skills/casting-director/agents/reference-curator.md`
- `skills/casting-director/agents/prompt-engineer.md`
- `skills/casting-director/agents/consistency-checker.md`

**SKILL.md must cover:**
- Reads: breakdown.json (character list) + creative-brief.json (style references)
- Outputs: `models/characters/{name}/spec.json` per model-spec schema
- Character design pipeline: face → physique → reference curation → prompt engineering → consistency check
- Prompt bible structure: base + variants (angles, expressions, moods) + negative
- Trigger word design: short, unique, no collision with common words
- Training data requirements: how many images, what angles, what quality
- Status progression: identified → spec-written → training-data-curated → model-trained → validated

**Prompt Engineer agent:** Writes the actual prompt bible. Knows what works in Stable Diffusion / Flux prompts. Writes test prompts for validation.

**Commit:** `feat: implement casting director skill with character design team`

---

### Task 10: Location Scout Skill + Agents

Designs every location and environment, produces LoRA model specifications.

**Create:**
- `skills/location-scout/SKILL.md`
- `skills/location-scout/agents/architecture-researcher.md`
- `skills/location-scout/agents/atmosphere-designer.md`
- `skills/location-scout/agents/sub-location-analyst.md`
- `skills/location-scout/agents/reference-curator.md`
- `skills/location-scout/agents/environment-prompt-engineer.md`

**SKILL.md must cover:**
- Every room, every exterior, every environment gets a model
- Sub-location splitting strategy: when one location needs multiple models
- Reads: breakdown.json (location list) + creative-brief.json + style bible
- Outputs: `models/locations/{name}/spec.json` per model-spec schema
- Time of day / weather / mood variants in prompt bible
- Lighting baseline per location (gaffer refines later)

**Commit:** `feat: implement location scout skill with environment design team`

---

### Task 11: Props Master Skill + Agents

Designs significant props, produces LoRA model specifications.

**Create:**
- `skills/props-master/SKILL.md`
- `skills/props-master/agents/inspiration-researcher.md`
- `skills/props-master/agents/detail-designer.md`
- `skills/props-master/agents/inpainting-specialist.md`
- `skills/props-master/agents/reference-curator.md`
- `skills/props-master/agents/prop-prompt-engineer.md`

**SKILL.md must cover:**
- Triage: hero (always model) vs featured (3+ scenes = model) vs background (no model)
- Props are INPAINTED, not standalone — prompts must account for integration with existing frames
- Reads: breakdown.json (prop list) + creative-brief.json
- Outputs: `models/props/{name}/spec.json` per model-spec schema
- Inpainting-specific considerations: denoise, shadow matching, scale

**Inpainting Specialist agent:** The unique one. Knows the difference between standalone generation and inpainting. Optimizes prompts and params for compositing into existing frames.

**Commit:** `feat: implement props master skill with prop design team`

---

### Task 12: Production Designer Skill + Agents

Defines the master aesthetic. The style bible that all departments conform to.

**Create:**
- `skills/production-designer/SKILL.md`
- `skills/production-designer/agents/color-theorist.md`
- `skills/production-designer/agents/era-researcher.md`
- `skills/production-designer/agents/style-prompt-engineer.md`
- `skills/production-designer/agents/reference-curator.md`
- `skills/production-designer/agents/cross-department-coordinator.md`

**SKILL.md must cover:**
- Reads: creative-brief.json (style references, anti-references) — this is the department most directly informed by the intake
- Outputs: `models/styles/{name}/spec.json` + style bible document
- The style LoRA is applied as the final refinement pass on every single shot
- Style bible format: color temperature, contrast, saturation, grain, era markers, what to avoid
- Coordination: all other visual departments must read the style bible before producing specs

**Cross-Department Coordinator agent:** Reviews other departments' output for style consistency. Sends notes: "Location tavern is too bright for our noir style" or "Character costume color clashes with palette."

**Commit:** `feat: implement production designer skill with visual style team`

---

### Task 13: Templates + Example

Create production templates for initializing new projects.

**Create:**
- `templates/new-production/production.json` — minimal valid production state
- `templates/new-production/creative-brief.json` — example creative brief
- `templates/new-production/generation-config.json` — example API config
- `templates/README.md` — how to start a new production

**Commit:** `feat: add new production templates`

---

### Task 14: Integration + Verification

**Verify:** All files exist, all skills have correct frontmatter, all agent prompts are complete.

```bash
# Count: should be 11 SKILL.md + 54 agent .md + 5 schemas + 3 templates
find skills -name "SKILL.md" | wc -l        # expect 11
find skills -name "*.md" -path "*/agents/*" | wc -l  # expect 54
find schemas -name "*.json" | wc -l         # expect 5
```

**Update:** memory/MEMORY.md with implementation status.

**Commit:** `feat: complete Phase 1 showrunner skill pack`
