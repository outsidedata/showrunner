# Schemas

JSON schemas defining the data contracts for the showrunner skill pack. Every skill reads/writes data conforming to these schemas.

| Schema | Purpose | Who Writes | Who Reads |
|---|---|---|---|
| `creative-brief.schema.json` | User's creative vision — the seed document | Intake Director | Every department |
| `production.schema.json` | Master production state | Showrunner, all departments | Showrunner |
| `breakdown.schema.json` | Script breakdown — every visual element tagged | Screenwriter | All model-producing departments |
| `model-spec.schema.json` | LoRA model specification (shared) | Casting Director, Location Scout, Props Master, Costume Designer, Production Designer | Storyboard Artist, VFX Supervisor, Production Packager |
| `shot-recipe.schema.json` | Per-shot inpainting recipe | Storyboard Artist | VFX Supervisor, Director, Production Packager |
