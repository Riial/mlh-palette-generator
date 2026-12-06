# Palette Forge

An interactive, open-source color palette generator that runs entirely in your browser. Generate harmonious 5-color palettes, lock the colors you love, copy hex codes with one click, and export your palette as CSS variables or JSON.

No build step, no dependencies, no tracking — a single `index.html` file that works offline.

## Features

- **Harmony modes** — Analogous, Complementary, Triadic, Monochromatic, and Random. All palettes are generated in HSL space so the relationships between hues stay musically correct, then converted to hex for display and export.
- **5 swatches per palette** — each showing its hex code and HSL values.
- **Lock / unlock colors** — locked colors survive regeneration, so you can keep a favorite and shuffle the rest around it. When a color is locked, new palettes anchor their harmony to its hue.
- **One-click copy** — click any swatch (or its copy button) to copy the hex code, with a toast confirmation. If the Clipboard API is unavailable or blocked, the app falls back to a legacy copy method and tells you if manual copying is needed.
- **Export** — copy or download your palette as:
  - CSS custom properties (`palette.css`)
  - JSON (`palette.json`) with hex, HSL, and lock state per color
- **Keyboard friendly** — press `Space` to regenerate (ignored while typing in inputs, and while the export dialog is open), `Enter` on a focused swatch to copy it, `Esc` to close the export dialog.
- **Readable by default** — swatch text automatically switches between black and white based on the color's luminance.
- **Responsive** — full-height color columns on desktop, stacked rows on mobile.
- **Seeded first paint** — the page loads with a pleasing analogous palette instead of a blank or garish start.

## How to run locally

Option A — just open it:

1. Download or clone this repository.
2. Open `index.html` in any modern browser (double-click works).

Option B — serve it with a tiny static server (nicer for testing on a phone on the same network):

```bash
# Python 3
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit `http://localhost:8000`.

## How to deploy to GitHub Pages

1. Push this folder's contents (`index.html`, `README.md`, `LICENSE`) to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then click **Save**.
5. Wait a minute, then visit `https://<your-username>.github.io/<repository-name>/`.

Because the app is a single static file with no build step, no GitHub Actions workflow is required.

## Tech stack

- **HTML5** — semantic markup, ARIA labels, keyboard support
- **CSS3** — flexbox layout, custom properties, responsive breakpoints, `prefers-reduced-motion` support; system font stack only (no web fonts)
- **Vanilla JavaScript** — HSL color math, Clipboard API with fallback, Blob downloads; zero dependencies and no CDN

## How the color math works

Each harmony mode is a template of five slots defined by hue offset, saturation, and lightness around a random base hue. On regeneration, a small jitter is applied so palettes feel fresh rather than identical. HSL values are converted to RGB with the standard chroma formula, then to hex. Text ink (black vs. white) is chosen from the swatch's perceived luminance (`0.299R + 0.587G + 0.114B`).

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Fahri / riial.

## Live demo

https://cdn.statically.io/gh/Riial/mlh-palette-generator/main/index.html
