# Contributing to ARA 3080 — Dreamer · Floating Castles

Thank you for helping the Dreamer keep better dream castles. This project is intentionally small: a single local-first page (`index.html`), trilingual documentation, and a dependency-free test script.

## Ground rules
- **Local-first, always.** No accounts, no tracking, no network calls for user content. Dreams stay in the browser unless the user explicitly exports or shares them.
- **Trilingual parity (EN/PT/ES).** Every user-facing string, prompt and doc section must exist in English, Portuguese and Spanish with the same meaning. If you add a Dreamer prompt in one language, add it in all three in the same change.
- **No build step.** The page must keep working by opening `index.html` directly or via GitHub Pages.

## Making a change
1. Fork and branch from `main` with a descriptive name, e.g. `dreamer-morning-prompts`.
2. Edit `index.html` and the matching README/guide sections in EN, PT and ES.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   The suite checks required files, i18n parity markers and the local-first guarantees. It must pass with no dependencies installed (Node 20+).
4. Open `index.html` locally, switch between EN/PT/ES, save a sample dream, reload, and confirm it persists only on your device.
5. Commit with a clear message and open a pull request describing the dreamer experience you changed, in at least one language — reviewers will help with the others.

## Style
- Warm, concrete fantasy language: towers, bridges of cloud, lanterns — avoid generic productivity-speak.
- Keep prompts short enough for five-minute morning capture.
- Accessible by default: labels for every field, visible focus, sufficient contrast.

## Reporting issues
Include your browser, language (EN/PT/ES), what you typed (never a real private dream — invent a sample castle), and what you expected to happen.
