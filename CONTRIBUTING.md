# Contributing to ARA 2841 — Archaeologist · Pyramids

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent. Corrections grounded in excavation reports, better dating evidence, translations and accessibility fixes are welcome.

## Ground rules

- **Local-first:** the agent must keep working by opening `index.html` with no account, server, build step or network call. No trackers, analytics or remote assets.
- **i18n parity:** every string, fact, date and caveat must exist in English, Portuguese and Spanish with the same meaning, in the same change.
- **Context is evidence:** cite the excavation, season, context or museum record behind a claim. An unprovenanced object or unsourced "discovery" does not belong here.
- **Ethics:** never promote looting, metal-detecting on protected sites, or trade in unprovenanced antiquities. Treat human remains and sacred places respectfully.
- **Small, focused commits:** one logical change per commit with a clear message.

## Development

1. Open `index.html` in a browser to try the agent.
2. Edit content in all three languages (EN/PT/ES) together.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   They check required files, the banner path, trilingual README parity markers, role and theme, and enough sourced facts on the page.
4. Keep `docs/guide.md` and `examples/scenarios.md` EN/PT/ES sections in step.
5. CI runs `node tests/run.mjs` on push and pull request; GitHub Pages deploys `main`.

## Pull requests

- Say what changed, why, and which excavation report, museum record or peer-reviewed source supports new claims.
- Confirm `node tests/run.mjs` passes locally.
- Flag any translation you are unsure of instead of guessing.

## Reporting problems

Open an issue with file, language, expected and actual behaviour. For factual disputes, link the report or record you trust.
