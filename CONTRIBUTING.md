# Contributing to ARA 2627 — Earth Cartographer · Rain

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that sharpen how the Earth Cartographer maps rain onto terrain — watersheds, divides, floodplains, rain shadows — are especially welcome.

## Ground rules
- **Local-first:** the page must keep working by opening `index.html` in a browser. No account, no required server, no build step, no tracking. Territory notes stay on the device unless the user shares them.
- **i18n parity:** every user-facing string exists in English, Português, and Español, respecting local place names in all three. A new key in one language means new keys in all three.
- **Map honesty:** never present a narrative map as a surveyed flood-risk map; mark observed, inferred, and speculative content clearly.
- **Small, specific changes:** one concern per commit or pull request, naming the catchment feature affected.

## Before you commit
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It checks page structure, trilingual strings, and required files (READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, workflows). CI runs the same command on push and pull request.
2. Open `index.html` and switch through EN/PT/ES, confirming nothing is blank or untranslated.
3. Keep numbers (mm, basin area, elevations) consistent across guide and scenarios in all languages.

## What to contribute
- Catchment case studies: rain-shadow pairs, confluence timing, urbanised headwaters.
- Terminology and toponym fixes in PT/ES.
- Accessibility improvements that keep the page dependency-free.
- Tests for new strings or files in `tests/run.mjs`.

## What not to add
Remote APIs, analytics, or accounts; single-language features; wording that presents narrative mapping as official flood-risk assessment.

## Reporting problems
Describe the basin, relief, land cover, rain inputs, language selected, and the reading versus what the terrain justified.
