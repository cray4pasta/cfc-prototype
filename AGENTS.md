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
