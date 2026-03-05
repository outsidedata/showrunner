# Showrunner

AI-first film production skill pack for Claude Code. Every role on a film set, reimagined for a pipeline built on LoRA models, layered inpainting, and img2video generation.

## What This Is

A Claude Code plugin that orchestrates AI film production. 26 department skills, each managing a team of specialist agents. The showrunner reads your production state, knows what needs to happen next, and dispatches the right department with the right context.

## The Pipeline

1. **Intake** — You bring source material + style references. The intake director interviews you and produces a creative brief.
2. **Development** — Is this worth making? Is the story good? Development executive evaluates, creative producer iterates on quality.
3. **Pre-Production** — Screenwriter adapts the script. Every character, location, prop, and costume gets a LoRA model specification.
4. **Production** — Storyboard artist creates shot-by-shot inpainting recipes. Cinematographer and gaffer define camera and lighting.
5. **Post-Production** — Continuity checks consistency. Editor assembles. Colorist grades.
6. **Delivery** — Production packager bundles per-scene execution packages for the director at the workstation.

## Install

```bash
claude plugin add /path/to/showrunner
```

Or clone and add:
```bash
git clone <repo-url>
claude plugin add ./showrunner
```

## Usage

Invoke the showrunner skill to start or continue a production:

```
Use showrunner to start a new production from [source material]
```

The showrunner will detect whether this is a new project (triggers intake) or an existing one (reads production state and recommends next steps).

## Design

See `docs/plans/2026-03-05-showrunner-design.md` for the full architecture.
