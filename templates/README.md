# Templates

## Starting a New Production

Copy the `new-production/` directory to your `productions/` folder and rename it:

```bash
cp -r templates/new-production productions/my-project-name
```

Then place your source material in `productions/my-project-name/source/` and invoke the showrunner skill to begin the intake process.

## Files

- `production.json` — Minimal valid production state. All phases set to pending.
- `generation-config.json` — Example API configuration for ComfyUI (local) + Replicate (cloud). Update endpoints and models to match your setup.
