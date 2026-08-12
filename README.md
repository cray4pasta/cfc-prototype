# cfc-prototype

Static HTML prototype built on the [Vallejo](https://github.com/getboyce/Vallejo) design system ([live reference](https://vallejo-demo.vercel.app)).

## Run locally

No build step. Any static file server works, e.g.:

```
npx serve .
```

Then open `index.html`.

## Structure

- `index.html` — entry page
- `vallejo/dist/` — vendored Vallejo CSS (`tokens.css`, `vallejo.css`)
- `vallejo/llms-*.txt` — Vallejo's machine-readable component/token/a11y/motion/writing reference docs

See `AGENTS.md` for the rules to follow when adding markup.
