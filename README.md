# Kélian Pons — Personal Website & Portfolio

Live site: **https://kelian0.github.io/**

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme, deployed automatically to GitHub Pages via GitHub Actions.

## Structure

- `_pages/about.md` — Front page (Hero intro, Projects overview, Experience, Education, Skills & Languages, Volunteering)
- `_data/cv.yml` — Experience, education, skills, languages, and volunteering data rendered on the front page
- `_pages/projects.md` & `_projects/` — Project showcase (copy `_projects/PROJECT_TEMPLATE.md` to add a detailed project page)
- `_data/socials.yml` — Email, GitHub, and LinkedIn links
- `assets/img/prof_pic.png` — Profile picture

## Local Preview (Docker)

```bash
docker compose pull
docker compose up
```

Then open `http://localhost:8080`.

## Deployment

Pushing to `master` triggers `.github/workflows/deploy.yml`, which builds the site and publishes `_site` to the `gh-pages` branch.
