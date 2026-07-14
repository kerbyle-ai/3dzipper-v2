# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This repository originally contained only two standalone React prototype files at the repo root (exported from an AI canvas tool), with **no build tooling**:
- `3_d_zipper_mvp_..._прототип (3).jsx` — the self-contained "fixed" version (only depends on `react`; all UI/icons/motion are inline shims). **This is the version the app renders.**
- `3_d_zipper_mvp_..._прототип (2).jsx` — an alternate version that additionally depends on `shadcn/ui`, `framer-motion`, and `lucide-react` (those are NOT installed). Not wired into the app.

The product is a Russian-language marketing landing page / interactive prototype for **"3D ZIPPER"**, a 3D-printing service bureau (price calculator, file-upload lead form, callback request modal).

### Dev environment (added during setup)
A minimal **Vite + React 18 + Tailwind CSS v4** scaffold wraps the existing prototype without modifying it:
- `index.html`, `src/main.jsx` (imports the `(3)` prototype as the root component), `src/index.css` (`@import "tailwindcss";`)
- `vite.config.js` (React + `@tailwindcss/vite` plugins), `eslint.config.js`, `package.json`

Commands are the standard `package.json` scripts:
- Dev server: `npm run dev` (Vite on port `5173`, `host: true`)
- Build: `npm run build`
- Lint: `npm run lint` (ESLint flat config; clean, no errors)

There is no automated test runner. Instead, `runSelfTests()` runs in the **browser console** on mount — open DevTools and look for `✅` / `❌` lines (parseCSV, normalizeMaterials, etc.).

### Non-obvious gotchas
- **No env vars / secrets.** Runtime config is read from `window.__ZIPPER_*` globals (materials sheet URL, amoCRM endpoint, contacts, logo/assets, policy link), all optional with hardcoded defaults.
- **External calls fail gracefully.** Materials load from a public Google Sheets CSV; if the fetch is blocked/offline the calculator falls back but the **material dropdown may show only a single/limited option** — this is expected offline behavior, not a bug. Lead submissions POST to `/api/amo/lead` (no backend in repo); failures are caught and only `console.warn`ed, so form UX still completes.
- **Forms have anti-bot checks.** The callback modal and upload form require: waiting **>2 seconds** after opening before submitting, a valid Russian phone (`+7` + 11 digits, auto-formatted), a name ≥2 letters, and the ФЗ‑152 consent checkbox. Submitting too fast or with a mis-formatted phone shows a red validation error.
- A missing `/favicon.ico` 404 in the console is harmless.
