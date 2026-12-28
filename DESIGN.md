# DESIGN.md — `me.log` Design Contract

> Living visual specification for Gabriel Pina's Quarto site (`https://gabrielvpina.github.io`).
> Read before any UI edit so the retro neobrutalist identity stays consistent across sessions.

## 1. Identity & Aesthetic Direction

- **Point of View**: **Retro Desktop OS + Warm Neobrutalist Notebook** — graph-paper canvas, thick crisp borders (`2px` / `2.5px`), solid hard-offset shadows (`blur: 0`), striped window titlebars, blinking terminal, functional taskbar Start menu, violet accent (never as page background), and section-specific paper craft (editorial bulletin `/posts`, tabbed manila folders `/publications`, terminal CV `/about`, lilac phosphor CRT `/projects/poemas-soltos`).
- **Surface Modes**:
  - Homepage (`index.qmd`): `Persuade / Showcase` (retro desktop window grid + taskbar)
  - Posts (`posts/*/*.qmd`) & `/about`: `Read` (framed paper sheet + retro TOC / terminal CV)
  - Listings (`/posts`, `/publications`, `/projects`): `Operate / Browse` (grid + framed category sidebar)

## 2. Design Dials (`1–10`)

- **`DESIGN_VARIANCE`**: `7` (characterful retro desktop windows + thematic listing cards)
- **`VISUAL_DENSITY`**: `5` (structured spacing, clear section air, tabular dates)
- **`MOTION_INTENSITY`**: `3` (tactile press-into-shadow buttons & fine-pointer hover lifts only)

## 3. Quarto Theme Architecture

- **Compiled SCSS pair** (`_quarto.yml`):
  - Light: `[flatly, styles/retro.scss]`
  - Dark: `[darkly, styles/retro-dark.scss]`
  - Shared rules partial: `styles/_retro-rules.scss` (zero hardcoded theme colors; all palette roles flow from Sass/CSS tokens)
- **Typography**:
  - Headings: `Space Grotesk`
  - UI, Code, Metadata & Body: `IBM Plex Mono`
  - Retro Titles, Dates & Badges: `VT323`
  - Editorial Bulletin (`/posts`): `Lora`
- **Icons**: Selected 32×32 pixel-art icons in `assets/icons/` adapted from the open-source [SE98 Icon Theme](https://github.com/nestoris/Win98SE) (GPLv2), rendered with `image-rendering: pixelated`.

## 4. Semantic Color Contract (WCAG AA >= 4.5:1 Verified)

| Role | Light (`retro.scss`) | Dark (`retro-dark.scss`) |
|---|---|---|
| `$fundo` (canvas) | `#f1ece0` | `#191722` |
| `$papel` (surface) | `#fbf8f1` | `#23202e` |
| `$areia` (chrome/tabs) | `#e7dfcc` | `#2d293b` |
| `$tinta` (primary ink) | `#1c1a22` | `#dfd9ea` |
| `$tinta-suave` (secondary ink) | `#555061` | `#aba3bc` |
| `$traco` (structural border) | `#1c1a22` | `#5e5676` |
| `$sombra-cor` (hard offset shadow) | `#1c1a22` | `#09080d` |
| `$inverso-bg` / `$inverso-fg` (active pills) | `#1c1a22` / `#fbf8f1` | `#4f3d8c` / `#f4f0ff` |
| `$roxo` (primary accent) | `#6b3fe0` | `#b39bff` |
| `$term-prompt` (terminal secondary) | `#a79fb8` | `#9e96b3` |

## 5. Out-of-Bounds (Do Not Introduce)

- Never replace the retro neobrutalist identity (thick borders, hard shadows, graph paper, striped windows, taskbar, CRT monitor) with generic flat SaaS cards.
- Never use `$tinta` as border color (`$card-border-color`, `--borda`) — always use `$traco`.
- Never hardcode light-mode hex swatches in `.qmd` inline `style="..."` attributes.
- Always guard hover translate/lift effects with `@media (hover: hover) and (pointer: fine)`.
