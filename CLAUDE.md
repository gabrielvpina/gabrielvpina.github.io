# CLAUDE.md

This file provides guidance to AI coding agents when working with code in this repository.

## What this is

`me.log` — a personal Quarto website/blog (https://gabrielvpina.github.io) published via GitHub Pages. Content is authored in Quarto Markdown (`.qmd`) and rendered to static HTML in `docs/`, which is what GitHub Pages serves. There is no application code or test suite; the "build" is the Quarto render.

## Commands

```bash
quarto preview          # live-reloading local dev server
quarto render           # render the whole site into docs/
quarto render posts/why_use_linux/post.qmd   # render a single document
```

Requires the Quarto CLI (developed against v1.9.x). Posts with executable code chunks (R/Python) need the corresponding engine installed.

## Publishing workflow (important)

- `docs/` holds the **committed build output** (`output-dir: docs` in `_quarto.yml`) and is served directly by GitHub Pages. After changing any `.qmd`, SCSS, or asset, run `quarto render` and commit the regenerated `docs/` alongside the source — otherwise the live site won't reflect the change.
- `execute: freeze: true` caches computation results in `_freeze/`. Code chunks are re-run only when their source changes; `_freeze/` is committed so renders are reproducible without re-executing everything. `.quarto/` and `**/*.quarto_ipynb` are gitignored (Quarto scratch state).

## Structure & conventions

- **`_quarto.yml`** — single source of site config: navbar, footer, Open Graph metadata, back-to-top navigation, and compiled dual SCSS themes (`[flatly, styles/retro.scss]` and `[darkly, styles/retro-dark.scss]`). Section landing pages are `<section>/index.qmd`. `DESIGN.md` is excluded from rendering via `project: render`.
- **`DESIGN.md`** — living visual specification for the retro neobrutalist identity, semantic tokens (light & dark), and design guardrails. Read before modifying styles.
- **`styles/retro.scss`, `styles/retro-dark.scss`, `styles/_retro-rules.scss`** — compiled Quarto SCSS themes (Bootstrap 5 variables in `scss:defaults`, shared rules partial imported inside `scss:rules` so light and dark themes never diverge).
- **`index.qmd`** — homepage using `page-layout: custom` with the retro desktop window grid, functional `▶ START` menu, clickable taskbar jump tabs, Window Shade controls, and Quarto listings rendered via EJS templates (`assets/recent-posts.ejs`, `assets/recent-pubs.ejs`, `assets/recent-projects.ejs`).
- **`assets/icons/`** — curated 32×32 pixel-art icons adapted from the SE98 Icon Theme (GPLv2), rendered with `image-rendering: pixelated`.
- **`404.qmd`** — custom retro `kernel.panic :: 404` page.
- **Posts** live in `posts/<slug>/` — one folder per post containing the `.qmd` plus its images/`figures/`. `posts/_metadata.yml` sets shared defaults (`freeze`, `toc`, `lightbox`, `date-format`), and `posts/index.qmd` auto-generates the bulletin grid and RSS feed (`posts/index.xml`). Always include `image-alt` on new thumbnails.
- **`removeBackground.py`** — standalone one-off utility (uses `rembg` + Pillow) to strip backgrounds from profile images; not part of the site build.
