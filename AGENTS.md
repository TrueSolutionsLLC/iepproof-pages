# AGENTS.md

## Cursor Cloud specific instructions

This repo (`iepproof-pages`) is a **zero-dependency static HTML/CSS site** served by GitHub Pages from `main` at the repository root. There is no package manager, no build step, no backend, no database, and no tests.

### Running locally (dev)

Serve the repo root with any static file server so directory routes like `/privacy/` resolve correctly:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/
```

Opening `index.html` directly in a browser also works, but a server better mimics the GitHub Pages trailing-slash routes (`/privacy/`, `/support/`, `/recording/`, `/terms/`).

### Notes

- There is nothing to install; no lint/test/build commands exist. "Deploy" is just `git push` to `main` (see `README.md`).
- Google Fonts load via CDN and are purely cosmetic; pages render fine offline with fallback fonts.
- The actual iOS app lives in a separate private repository and is not present here.
