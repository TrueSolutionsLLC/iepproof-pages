# IEP Proof — public pages (GitHub Pages)

Static site for App Store Connect **Privacy Policy** and **Support** URLs.
Kept separate from the app repo so the app can stay private while these pages
are public (GitHub Pages on free accounts requires a **public** repository).

## Pages

| Path | Use |
|---|---|
| `/` | Product landing |
| `/privacy/` | App Store Privacy Policy URL |
| `/support/` | App Store Support URL |
| `/recording/` | Recording / consent information |

## Before you publish

1. Replace every `SUPPORT_EMAIL_HERE` in `privacy/index.html` and `support/index.html` with your real support email.
2. Create a **public** GitHub repo named `iepproof-pages` (or similar).
3. Push this folder to that repo’s `main` branch.
4. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
5. Wait a minute, then open:
   - `https://YOUR_USERNAME.github.io/iepproof-pages/`
   - `https://YOUR_USERNAME.github.io/iepproof-pages/privacy/`
   - `https://YOUR_USERNAME.github.io/iepproof-pages/support/`

## Publish with git (once the empty public repo exists)

```bash
cd "/Volumes/M2 SSD/Projects/iepproof-pages"
git init
git add .
git commit -m "Add IEP Proof privacy and support pages for GitHub Pages."
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/iepproof-pages.git
git push -u origin main
```

Or with GitHub CLI (after `brew install gh` and `gh auth login`):

```bash
cd "/Volumes/M2 SSD/Projects/iepproof-pages"
gh repo create iepproof-pages --public --source=. --remote=origin --push
# Then enable Pages in the repo Settings as above (or):
gh api -X POST "repos/YOUR_USERNAME/iepproof-pages/pages" \
  -f build_type=legacy -f source[branch]=main -f source[path]=/
```

## App Store Connect

- **Privacy Policy URL:** `https://YOUR_USERNAME.github.io/iepproof-pages/privacy/`
- **Support URL:** `https://YOUR_USERNAME.github.io/iepproof-pages/support/`

Optional later: point a custom domain (e.g. `iepproof.app`) at this Pages site with a `CNAME` file.
