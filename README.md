# SERAC® Brand Identity Guidelines

Static documentation framework for the SERAC® identity system — plain HTML, CSS and Markdown. No framework, no bundler, no build step required to view it.

Live: https://logansolamanhermes.github.io/serac/

## Skin

SERAC® is skinned from its own doctrine, not from a shared shell: Snowfield #F4F6F8, Midnight #0F172A, High-Vis Yellow #FFD100, sharp ice-wedge portal, EXPEDITION..

Snowfield ground, midnight ink, high-vis yellow signal. Space Grotesk display, technical monospace data tables, ice-wedge portal, expedition telemetry chrome.

## Structure

```
index.html              00 Overview & Contents
01-brand-mission.html   01 Brand Mission & Behavior
02-logo-wedge.html   02 Logo & The Ice-Wedge Portal
03-graphic-ingredients.html  03 Graphic Ingredients
04-typography.html      04 Typography & Hierarchy
05-color-volume.html    05 Color & Brand Volume
06-photography.html     06 Photography & Art Direction
07-motion-broadcast.html 07 Motion & Broadcast
08-apparel-labeling.html 08 Apparel & Labeling
09-digital-social.html  09 Digital, Social & Co-Branding
10-factory-sourcing.html  10 Module 2 · Factory Sourcing Matrix (China & Vietnam)
11-launch-budget.html     11 Module 3 · Launch Budget & Financial Projection
12-gtm-roadmap.html       12 Module 4 · Go-To-Market Execution Roadmap

content/                Markdown — the source of truth
  _config.json          title, mantra, nav order, groups, links
  _search.json          generated search index
assets/css/serac.css     design tokens + layout (brand skin)
assets/js/serac.js       theme, drawer, search, TOC highlight (content is baked in at build time; no runtime renderer)
assets/img/             drop artwork here — slots pick it up automatically
tools/build_pages.py    renders content/*.md into pure static .html pages (no runtime fetch)
tools/build_search.py   regenerates content/_search.json
```

## Adding or editing a page

1. Edit or add `content/<slug>.md`.
2. Register it in `content/_config.json` under `nav` (`num`, `title`, `slug`, `href`, `group`).
3. Run `python3 tools/build_search.py` so the ⌘K index includes it, then `python3 tools/build_pages.py`.

## Deployment

`.github/workflows/deploy.yml` publishes to GitHub Pages on every push to `main` (Source: GitHub Actions). `.nojekyll` is present so the legacy Jekyll deployment cannot drop underscore-prefixed files.
