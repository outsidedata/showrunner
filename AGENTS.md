# AGENTS.md

Guidelines for AI agents working in this repository.

## Repository Overview

This repository contains **Agent Skills** for AI agents following the [Agent Skills specification](https://agentskills.io/specification.md). Skills install to `.agents/skills/` (the cross-agent standard). This repo also serves as a **Claude Code plugin marketplace** via `.claude-plugin/marketplace.json`.

- **Name**: Showrunner
- **GitHub**: [outsidedata/showrunner](https://github.com/outsidedata/showrunner)
- **Creator**: [outsidedata](https://outsidedata.nl)
- **License**: MIT

## Repository Structure

```
showrunner/
├── .claude-plugin/
│   └── marketplace.json    # Claude Code plugin marketplace manifest
├── skills/                 # Agent Skills (11 departments)
│   └── department-name/
│       ├── SKILL.md        # Required — department manager skill
│       └── agents/         # Specialist sub-agents dispatched by the manager
│           └── agent-name.md
├── schemas/                # JSON schemas for production data contracts
├── templates/              # Starter files for new productions
├── docs/
│   └── plans/              # Design and implementation docs
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Skill Architecture

This skill pack uses a **manager-agent pattern**:

- Each `SKILL.md` is a **department manager** that orchestrates specialist sub-agents
- Agent files in `agents/` are internal dispatch targets — they do NOT have frontmatter
- The `showrunner` skill is the top-level orchestrator that dispatches department managers
- Agents are dispatched by reading their `.md` file and passing it as the prompt to the Agent tool

## Agent Skills Specification

Skills follow the [Agent Skills spec](https://agentskills.io/specification.md).

### Required Frontmatter (SKILL.md only)

```yaml
---
name: department-name
description: What this skill does and when to use it. Include trigger phrases.
metadata:
  version: "0.1.0"
---
```

### Frontmatter Field Constraints

| Field         | Required | Constraints                                                      |
|---------------|----------|------------------------------------------------------------------|
| `name`        | Yes      | 1-64 chars, lowercase `a-z`, numbers, hyphens. Must match dir.  |
| `description` | Yes      | 1-1024 chars. Describe what it does and when to use it.          |
| `license`     | No       | License name (default: MIT)                                      |
| `metadata`    | No       | Key-value pairs (version, author, etc.)                          |

### Name Field Rules

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with hyphen
- No consecutive hyphens (`--`)
- Must match parent directory name exactly

## Data Contracts

All production data conforms to JSON schemas in `schemas/`:

| Schema | Purpose |
|--------|---------|
| `creative-brief.schema.json` | User's creative vision — the seed document |
| `production.schema.json` | Master production state |
| `breakdown.schema.json` | Script breakdown — every visual element tagged |
| `model-spec.schema.json` | LoRA model specification (shared across departments) |
| `shot-recipe.schema.json` | Per-shot inpainting recipe |

## Writing Style Guidelines

### SKILL.md Files (Department Managers)

- Keep under 500 lines
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Include: Overview, Inputs, Agent Dispatch Order, Updating Production State
- Direct and instructional tone
- Second person ("You are the screenwriter")

### Agent Files

- No frontmatter
- Start with a clear role statement
- Include: what the agent does, inputs it reads, output it produces
- Keep focused — one specialist role per file

## Git Workflow

### Branch Naming

- New departments: `feature/department-name`
- Improvements: `fix/department-name-description`
- Documentation: `docs/description`

### Commit Messages

- `feat: add department-name department`
- `fix: improve clarity in casting-director`
- `docs: update README`

### Pull Request Checklist

- [ ] `name` matches directory name exactly
- [ ] `name` follows naming rules (lowercase, hyphens, no `--`)
- [ ] `description` is 1-1024 chars with trigger phrases
- [ ] `SKILL.md` is under 500 lines
- [ ] Agent files have no frontmatter
- [ ] No sensitive data or credentials
