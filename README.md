# Modelim Bruxelles — Redesign

Premium redesign demo for Modelim Bruxelles, a family-run bridal and
occasion-dress boutique at Rue de Brabant 200, Brussels.

Live site (once GitHub Pages is enabled): https://jephthah01.github.io/modelim-bruxelles-redesign/

## Publishing

Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
Every push to `main` then deploys automatically via `.github/workflows/pages.yml`.

## Structure

- `index.html` — the complete site (FR / EN / NL, gallery, appointment form).
- `assets/*.jpg.b64` — the dress photos, stored base64-encoded; the deploy
  workflow decodes them back to `assets/*.jpg` in the published site.
  To replace a photo: `base64 -w 76 new-photo.jpg > assets/<name>.jpg.b64`
