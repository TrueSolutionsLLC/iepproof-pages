# IEP Proof — public pages (GitHub Pages)

Static site for IEP Proof’s App Store privacy, support, recording, and
subscription terms. The app repository can remain private while this site is
public.

**Live site:** https://truesolutionsllc.github.io/iepproof-pages/

## Pages

| Path | Use |
|---|---|
| `/` | Product landing |
| `/privacy/` | App Store Privacy Policy URL |
| `/support/` | App Store Support URL |
| `/recording/` | Recording / consent information |
| `/terms/` | Subscription terms + Apple standard EULA link |

## App Store Connect

- **Privacy Policy URL:** https://truesolutionsllc.github.io/iepproof-pages/privacy/
- **Support URL:** https://truesolutionsllc.github.io/iepproof-pages/support/
- **Terms of Use URL:** https://truesolutionsllc.github.io/iepproof-pages/terms/

Support contact: `computerhelperstl@gmail.com`

## Update and publish

```bash
cd "/Volumes/M2 SSD/Projects/iepproof-pages"
git add -A
git commit -m "Update public pages."
git push
```

Pages deploys from `main` at repository root.
