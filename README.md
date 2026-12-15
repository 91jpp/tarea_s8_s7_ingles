# Map Game: Find the Place — Riverside Gardens

Interactive neighborhood map for the English I activity **Map Game: Find the Place**
(UNIMINUTO, Inglés I).

- **Author:** Jeremías Pájaro
- **Course:** Inglés I — UNIMINUTO
- **Live page:** https://91jpp.github.io/tarea_s8_s7_ingles/

## What the page does

- Click any place on the illustrated map of **Riverside Gardens** to read its
  description and location.
- Five routes start at **My House** and are drawn in orange on the map, with the
  step-by-step directions and the time on foot.
- Every place has a **Listen** button that reads the directions aloud using the
  browser's English voice (Web Speech API).

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: HTML, CSS, inline SVG map and JavaScript. No build step. |
| `.gitignore` | Keeps the private academic material (activity PDF and Word report) out of the repository. |

## Publishing on GitHub Pages

The site is a single static `index.html` at the repository root, so GitHub Pages
serves it as-is:

**Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save**

No build, no Jekyll and no extra dependencies are required.
