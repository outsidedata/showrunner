# Showrunner

AI-first film production skill pack for AI agents. Every role on a film set, reimagined for a pipeline built on LoRA models, layered inpainting, and img2video generation. Works with Claude Code, Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://agentskills.io).

Built by [outsidedata](https://outsidedata.nl).

**Contributions welcome!** Found a way to improve a skill or have a new department to add? [Open a PR](#contributing).

## What This Is

A skill pack that orchestrates AI film production. 10 department skills, each managing a team of specialist agents (49 total). The showrunner reads your production state, knows what needs to happen next, and dispatches the right department with the right context.

## The Pipeline

```
Source Material + Style References
        │
        ▼
┌──────────────────┐
│  0. INTAKE        │  Interview → creative-brief.json
└────────┬─────────┘
         ▼
┌──────────────────┐
│  1. DEVELOPMENT   │  Is this worth making? Evaluate → greenlight
└────────┬─────────┘
         ▼
┌──────────────────┐
│  2. PRE-PRODUCTION│  Screenplay + LoRA model specs for every visual element
└────────┬─────────┘
         ▼
┌──────────────────┐
│  3. PRODUCTION    │  Shot-by-shot inpainting recipes + generation parameters
└────────┬─────────┘
         ▼
┌──────────────────┐
│  4. POST-PRODUCTION│ Continuity checks, editing, color grading
└────────┬─────────┘
         ▼
┌──────────────────┐
│  5. DELIVERY      │  Per-scene execution packages for the director
└──────────────────┘
```

## Available Skills

| Skill | Phase | Description |
|-------|-------|-------------|
| [showrunner](skills/showrunner/) | All | Executive orchestrator — reads production state, dispatches departments, enforces phase gates |
| [intake-director](skills/intake-director/) | Intake | Captures creative vision, style references, and technical constraints through a structured interview |
| [development-executive](skills/development-executive/) | Development | Evaluates whether source material is worth adapting, analyzes market fit, produces greenlight pitch |
| [creative-producer](skills/creative-producer/) | Development | Evaluates screenplay quality — is it fun, scary, compelling? Iterates with the screenwriter |
| [story-editor](skills/story-editor/) | All | Tracks narrative consistency, character arcs, source fidelity, and the series bible |
| [screenwriter](skills/screenwriter/) | Pre-Production | Adapts source material into a generation-ready screenplay with visual annotations and script breakdown |
| [casting-director](skills/casting-director/) | Pre-Production | Designs characters and creates LoRA model specifications with prompt bibles and training datasets |
| [location-scout](skills/location-scout/) | Pre-Production | Designs locations, splits into sub-locations, creates environment LoRA model specifications |
| [production-designer](skills/production-designer/) | Pre-Production | Establishes overall visual style, creates the master style LoRA specification and aesthetic bible |
| [props-master](skills/props-master/) | Pre-Production | Designs significant props, creates prop LoRA model specifications optimized for inpainting |

## Installation

### Option 1: CLI Install (Recommended)

```bash
# Install all skills
npx skills add outsidedata/showrunner

# Install specific skills
npx skills add outsidedata/showrunner --skill screenwriter casting-director

# List available skills
npx skills add outsidedata/showrunner --list
```

This automatically installs to your `.agents/skills/` directory (and symlinks into `.claude/skills/` for Claude Code compatibility).

### Option 2: Claude Code Plugin

```bash
# Add the marketplace
/plugin marketplace add outsidedata/showrunner

# Install all production skills
/plugin install showrunner
```

### Option 3: Clone and Copy

```bash
git clone https://github.com/outsidedata/showrunner.git
cp -r showrunner/skills/* .agents/skills/
```

### Option 4: Git Submodule

```bash
git submodule add https://github.com/outsidedata/showrunner.git .agents/showrunner
```

Then reference skills from `.agents/showrunner/skills/`.

### Option 5: Fork and Customize

1. Fork this repository
2. Customize skills for your production needs
3. Clone your fork into your projects

### Option 6: SkillKit (Multi-Agent)

```bash
# Install all skills
npx skillkit install outsidedata/showrunner

# Install specific skills
npx skillkit install outsidedata/showrunner --skill screenwriter casting-director
```

## Usage

Invoke the showrunner skill to start or continue a production:

```
"Use showrunner to start a new production from my novel"
→ Detects no production.json, dispatches intake-director for creative interview

"Use showrunner to continue production"
→ Reads production state, identifies next steps, dispatches the right department

"Use screenwriter to revise act 2 based on creative notes"
→ Dispatches screenwriter directly for targeted work
```

Skills can also be invoked directly:

```
/showrunner
/intake-director
/screenwriter
```

## How Skills Work Together

Each department is a **manager** that dispatches specialist **sub-agents**. The showrunner orchestrates managers, managers orchestrate their teams.

```
                         ┌──────────────────┐
                         │    showrunner     │
                         │  (orchestrator)   │
                         └────────┬─────────┘
                                  │
        ┌─────────┬───────┬───────┼───────┬─────────┬──────────┐
        ▼         ▼       ▼       ▼       ▼         ▼          ▼
   ┌─────────┐ ┌──────┐ ┌─────┐ ┌─────┐ ┌───────┐ ┌────────┐ ┌─────┐
   │ intake  │ │ dev  │ │story│ │scrn-│ │casting│ │location│ │props│
   │director │ │ exec │ │edit │ │wrtr │ │  dir  │ │ scout  │ │mstr │
   ├─────────┤ ├──────┤ ├─────┤ ├─────┤ ├───────┤ ├────────┤ ├─────┤
   │5 agents │ │4 agt │ │5 agt│ │5 agt│ │5 agt  │ │5 agt   │ │5 agt│
   └─────────┘ └──────┘ └─────┘ └─────┘ └───────┘ └────────┘ └─────┘
```

Data flows through JSON schemas (`schemas/`) that define contracts between departments. The `creative-brief.json` produced by intake is the seed document every department reads.

## Schemas

| Schema | Purpose |
|--------|---------|
| `creative-brief.schema.json` | User's creative vision — the seed document |
| `production.schema.json` | Master production state |
| `breakdown.schema.json` | Script breakdown — every visual element tagged |
| `model-spec.schema.json` | LoRA model specification (shared across departments) |
| `shot-recipe.schema.json` | Per-shot inpainting recipe |

## Contributing

Found a way to improve a skill? Have a new department to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding or improving skills.

## License

[MIT](LICENSE) — Use these however you want.
