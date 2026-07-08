# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
- Single product: **StroyKa** — a Russian-language construction/roofing materials cost calculator.
- Entire app is one self-contained file: `stroycalc.html` (vanilla JS + Preact via CDN, no build step).
- No backend, no database, no package manager, no lockfiles. Persistence is browser-side (`window.storage` → `localStorage` fallback → in-memory).

### Running the app (dev)
- There is nothing to install/build. Serve the file over HTTP from the repo root:
  - `python3 -m http.server 8934` then open `http://localhost:8934/stroycalc.html`.
  - Port 8934 matches `.claude/launch.json`. Any static server works; opening via `file://` also mostly works.
- The app loads Preact, `html2pdf.js`, `xlsx` (SheetJS), and Google Fonts from CDNs at runtime, so **internet/CDN access is required** for full functionality (rendering, PDF export, Excel import/export).

### Lint / test / build
- No lint, test, or build tooling exists in this repo. There is nothing to run for those steps.
