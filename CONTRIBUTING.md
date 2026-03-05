# Contributing to Showrunner

Thanks for your interest in contributing to Showrunner! This guide covers adding new departments, improving existing ones, and submitting changes.

## Requesting a Department

Open an issue describing what the department should do, what production phase it belongs to, and what artifacts it produces.

## Adding a New Department

1. Create the skill directory:

```bash
mkdir -p skills/your-department-name/agents
```

2. Create `SKILL.md` with YAML frontmatter:

```yaml
---
name: your-department-name
description: When to use this department and what it does. Include trigger phrases.
metadata:
  version: "0.1.0"
---
```

3. Follow naming conventions:
   - Directory name must match the `name` field exactly
   - Lowercase letters, numbers, and hyphens only
   - No consecutive hyphens

4. Write the manager skill:
   - Overview section explaining the department's role
   - Inputs section listing what files/data it reads
   - Agent dispatch order
   - Production state update instructions
   - Keep under 500 lines

5. Create agent files in `agents/`:
   - One `.md` file per specialist agent
   - No YAML frontmatter on agent files
   - Clear role statement, inputs, and expected output

## Improving Existing Skills

- Read the full SKILL.md and its agent files before making changes
- Test with an AI agent to verify instructions are clear
- Keep changes focused — one improvement per PR
- Update `metadata.version` if changing behavior

## Submission Process

1. Fork the repository
2. Create a feature branch: `feature/department-name` or `fix/department-name-description`
3. Make your changes
4. Test by invoking the skill in Claude Code
5. Submit a pull request

## Quality Checklist

- [ ] `name` matches directory name
- [ ] Description clearly explains when to use the skill
- [ ] Instructions are actionable and specific
- [ ] Agent files have no frontmatter
- [ ] No sensitive data included
- [ ] Consistent with existing department patterns

## Questions?

Open an issue — happy to help.
