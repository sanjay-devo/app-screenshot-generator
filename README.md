# ShotKit — Store Screenshot Generator

Single-file (`index.html`) screenshot generator for **Google Play** (first priority) and the **App Store**. Runs fully in the browser — no backend, no accounts.

**Live:** https://sanjay-devo.github.io/app-screenshot-generator/

## Features
- Upload one or many screenshots (drag & drop or picker); drop on a card to replace
- Live editable title + subtitle/badge per screenshot, reorder, delete
- Templates: **Gradient Hero** (laurel badge + stars) and **Clean Light**
- Background: solid, 2-color gradient, 8 presets · light/dark text toggle
- Android punch-hole or iPhone Dynamic Island frame
- Export sizes: Play 1080×1920 (9:16), Play 1080×2160 (2:1), Play HD 1440×2560, App Store 1290×2796
- Download PNG per card or all as ZIP (JSZip)
- Dark (#050816 glass) / light UI, toasts, mobile friendly

## Add a template
Push a new object into `TEMPLATES` in `index.html`:
```js
{ id:'mytpl', name:'My Template',
  defaults:{ bgMode:'gradient', preset:'night', c1:'#050816', c2:'#1d2a5c', text:'light' },
  fields:{ subtitle:'Subtitle', badge:false },
  render(ctx, W, H, card, state){ fillBg(ctx,W,H,state); /* drawText(...), drawPhone(...) */ } }
```
