# CFC prototype

Static HTML/CSS prototype built on the **Vallejo** design system (Copart's production design system).

## Design system

- Vendored under `vallejo/`, pulled from https://github.com/getboyce/Vallejo (source of truth — re-pull `vallejo/dist/*.css` from there to update).
- Live reference/showcase: https://vallejo-demo.vercel.app
- No build step. Link `vallejo/dist/tokens.css` and `vallejo/dist/vallejo.css` directly — never add Tailwind, Bootstrap, or any other CSS framework.

## Rules

1. Use Vallejo's component classes (`.btn .btn-primary .btn-md`, `.card`, `.badge-success`, …) — copy canonical snippets from `vallejo/llms-components.txt`. States are native CSS only: `:hover`, `:focus-visible`, `[disabled]`, `aria-*`.
2. For any color, size, radius, shadow, or motion, use `var(--token)` from `vallejo/dist/tokens.css` (reference: `vallejo/llms-tokens.txt`). Never hardcode a hex value or pixel measurement.
3. One Primary action per view. Button types are strictly: Primary, Secondary, Quiet, Destructive.
4. Inline SVG icons only, `stroke="currentColor"` `fill="none"` — no icon fonts or `<img>` icons.
5. Sentence case everywhere — capitalize only the first word and proper nouns.
6. Mono (JetBrains Mono / `--font-mono`) for VIN, lot #, bid, timestamps.
7. Accessibility conventions: `vallejo/llms-a11y.txt`. Motion conventions: `vallejo/llms-motion.txt`. Writing/voice: `vallejo/llms-writing.txt`.

## Pages

Add new pages as sibling `.html` files linking the same two stylesheets (see `index.html`).

## Cursor Cloud specific instructions

- Pure static site: there is **no** `package.json`, lockfile, build step, or test/lint tooling. Nothing needs to be installed to develop or run it.
- Serve it with any static file server from the repo root. `python3 -m http.server 8000` (Python is preinstalled, no download) is the most reliable; `npx serve .` (per `README.md`) also works but pulls the `serve` package.
- "Running the app" = serving the folder and opening a page (e.g. `http://localhost:8000/index.html`). There is no backend, no hot-reload — just re-request the page after editing HTML/CSS.
- No automated tests or linters exist; verification is visual (open the page in a browser and confirm Vallejo components/tokens render).
