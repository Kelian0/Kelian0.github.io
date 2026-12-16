# Kélian Pons — Personal Website & Portfolio

Live site: **https://kelian0.github.io/**

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme, deployed automatically to GitHub Pages via GitHub Actions.

## Structure

- `_pages/about.md` — Homepage biography and profile photo (`assets/img/prof_pic.png`)
- `_pages/projects.md` & `_projects/` — Project showcase (copy `_projects/PROJECT_TEMPLATE.md` to add a new project)
- `_pages/cv.md` & `_data/cv.yml` — Structured CV (RenderCV format; `assets/json/resume.json` kept in sync)
- `_pages/resources.md` — Downloadable materials (business card, resume PDF)
- `_data/socials.yml` — Email, GitHub, and social links

## Local Preview (Docker)

```bash
docker compose pull
docker compose up
```

Then open `http://localhost:8080`.

## Deployment

Pushing to `master` triggers `.github/workflows/deploy.yml`, which builds the site and publishes `_site` to the `gh-pages` branch.
Make sure **Settings → Pages → Build and deployment** in GitHub is set to **Deploy from a branch** → **`gh-pages`** (`/ (root)`).
