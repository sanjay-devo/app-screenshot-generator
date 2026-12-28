# AppShot — Store Screenshot Generator

Single-file (`index.html`) screenshot generator for **Google Play** (first priority) and the **App Store**. Runs fully in the browser — no backend, no accounts.

**Live:** https://sanjay-devo.github.io/app-screenshot-generator/

## Features
- Upload one or many screenshots (drag & drop or picker); drop on a card to replace
- Live editable title + subtitle/badge per screenshot, reorder, delete
- Pluggable templates from `/templates`: **Gradient Hero** (laurel badge + stars) and **Clean Light**
- Background: solid, 2-color gradient, 8 presets · any text/background color via hue + shade sliders or #hex field
- Android punch-hole or iPhone Dynamic Island frame
- Export sizes: Play 1080×1920 (9:16), Play 1080×2160 (2:1), Play HD 1440×2560, App Store 1290×2796
- Download PNG per card or all as ZIP (JSZip)
- Swiss-design UI (light + dark), custom toasts, mobile friendly

## Structure
```
index.html            dashboard (Swiss design UI, no template code inside)
templates/index.json  template registry (dropdown list)
templates/hero.html   Gradient Hero  (self-contained: inline CSS + JS)
templates/clean.html  Clean Light    (self-contained: inline CSS + JS)
```
Open any template file directly to see its standalone preview.

## Add a template
1. Copy `templates/clean.html` to `templates/<id>.html` and change its `T` object (id, name, defaults, fields, sample, `render(ctx, W, H, card, state)`). The file must set `window.ShotTemplate`.
2. Add `{ "id": "<id>", "name": "<Name>", "file": "<id>.html" }` to `templates/index.json`.

It shows up in the dashboard's Template dropdown. Note: templates load via fetch/iframe, so run from a web server (GitHub Pages or `python3 -m http.server`), not `file://`.
