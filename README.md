# AetherInstitute Website

Official Jekyll website for **AetherInstitute** — *Research-driven open-source projects exploring AI, autonomy, and digital systems.*

## Structure

- `_config.yml` — Site configuration, collections (`projects`, `publications`), and SEO metadata
- `_layouts/` — `default.html`, `project.html`, and `publication.html` templates
- `_includes/` — Shared `head.html`, `header.html`, and `footer.html` partials
- `_projects/` — Markdown entries for open-source repositories (`lattice`, `nexora`, `optimization-kernels`, `aethersim-telemetry`)
- `_publications/` — Technical specifications, RFCs, and working papers
- `pages/` — Top-level pages (`/projects/`, `/research/`, `/publications/`, `/about/`)
- `assets/` — Pure dark theme stylesheet (`main.css`), interactive filtering script (`main.js`), and vector emblem (`logo.svg`)
- `.github/workflows/pages.yml` — Automated GitHub Pages build and deployment workflow

## Local Development

```bash
bundle install
bundle exec jekyll serve
```

Visit `http://localhost:4000` to preview locally.

## GitHub Pages Deployment

1. Push this repository to `AetherInstitute/aetherinstitute.github.io` (or configure a custom domain in `CNAME`).
2. In repository **Settings > Pages**, set **Source** to **GitHub Actions**.
3. Pushing to `main` automatically builds and deploys the site.
