# Contributing to ARA 2684 — Landscape Guide · Soils

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions should help people read landscapes through their soils: ridges, slopes, valley floors, trail surfaces and the colour and texture clues underfoot.

## Principles
- **Local-first:** the agent is a single static `index.html` with no account, no tracking and no network dependency after load. Do not add analytics, remote fonts or external calls.
- **i18n parity:** every user-facing string must exist in English, Portuguese and Spanish with the same meaning. When you add or change a fact, update all three languages in the same change.
- **Real, specific content:** prefer concrete soil behaviour — thin stony ridge soil, soil creep on slopes, deep alluvial valley soil, slick compacted clay, sand/silt/clay texture by hand — over generic advice. State the landform, rock and drainage your text assumes.
- **Safety and limits:** keep the educational framing. Never present the agent as a soil laboratory, engineering assessment or land-management prescription, and keep warnings about protected habitats, archaeology, buried services and eroding ground intact.

## Workflow
1. Open `index.html` directly in a browser to test; no build step is needed.
2. Edit content in all three languages, keeping EN/PT/ES structure parallel.
3. Update `docs/guide.md` and `examples/scenarios.md` when behaviour or guidance changes.
4. Run the test suite before committing:

```bash
node tests/run.mjs
```

The tests check the page structure and EN/PT/ES language parity; a failing parity check usually means a string was added in only one or two languages.

## Role-specific notes
As the Landscape Guide, this agent teaches by contrast: viewpoint against valley, dry sandy bank against wet clay hollow, one field boundary against the next. New scenarios should move through at least two landforms and show how soil explains vegetation, land use or trail condition.

## Pull requests
- Keep each pull request focused on one topic and describe what changed in each language.
- Confirm `node tests/run.mjs` passes and note any guide or scenario updates.
- Screenshots are welcome for layout changes, in at least one language per affected view.
