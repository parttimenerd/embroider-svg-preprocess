# SVG Embroidery Studio

**Early prototype** — a personal weekend project, not production software. Works well enough for the author's own embroidery workflow, but expect rough edges. Contributions and bug reports welcome.

Browser-based SVG preparation tool for machine embroidery digitizing.
No installation, no build step — open `index.html` in any modern browser and go.

> **What this is:** A visual editor that takes raw SVG artwork (e.g. from [vtracer](https://github.com/visioncortex/vtracer), Illustrator, Inkscape) and cleans it up for embroidery: reduces colors and paths, bridges holes, merges shapes, checks hoop fit, and exports a simplified SVG ready for stitch parameterization in [Ink/Stitch](https://inkstitch.org/).
>
> **What this is not:** A digitizer. Stitch types, density, underlay, pull compensation, sequencing, simulation, and machine-format export are all handled downstream by [Ink/Stitch](https://inkstitch.org/).

### Caveats

This is an early prototype. Know what you're getting into:

- **CI deploys to GitHub Pages** on every push to `main` via `.github/workflows/deploy.yml`. The entire app is a single `index.html` (~3,700 lines). Logic changes are verified manually — there are no automated tests.
- **SVG transforms are flattened before merge/bridge.** Nested `transform` attributes on paths are baked into coordinates before merging. Best results still come from pre-flattened SVGs (e.g. [vtracer](https://github.com/visioncortex/vtracer) output), but group transforms are now handled correctly.
- **Path merging is naive.** Shapes are merged by concatenating `d` attributes — not by boolean union. This works for non-overlapping same-color regions but can produce unexpected results with overlapping paths.
- **`<text>` and `<use>` are collected but not specially handled.** Text is not converted to paths; `<use>` references are not expanded. Convert both to paths in Inkscape before loading.
- **Color detection has limits.** The app reads `fill` attributes and inline styles. Inherited fills, `currentColor`, CSS class-based fills, and complex cascade rules may not resolve correctly.
- **Autosaves to localStorage.** Work is saved automatically 2 seconds after each change. Use "💾 Restore" on page load to get back to where you left off. Export SVG for a durable copy.
- **Undo is DOM-clone based.** Each undo snapshot is a full copy of the SVG DOM tree (max 30 levels). Large SVGs with thousands of paths will eat memory.
- **Desktop browsers only.** The UI depends on mouse hover, right-click context menus, and keyboard shortcuts. No mobile or touch support.
- **Tested mainly in Chrome.** Firefox and Safari should work but may have minor rendering or `getBBox` differences.
- **One SVG at a time.** No batch processing, no project files, no multi-document workflow.

## Quick Start

1. Open `index.html` in Chrome, Firefox, or Safari (local file — no server needed)
2. Drag an SVG onto the canvas, or click **Load**
3. Set **W: mm** in the header to the design's real-world width
4. Pick your hoop from the **Optimize** tab dropdown (Brother PR680W presets built-in)
5. Click **Run All Fixes** or fix issues one-by-one
6. Export the cleaned SVG and open it in Inkscape + [Ink/Stitch](https://inkstitch.org/)

## Features

### SVG Geometry & Cleanup

| Feature | What it does |
|---------|-------------|
| **Design Size Ruler** | Set real-world width in mm; height auto-calculated from aspect ratio; shown in status bar and path tooltips |
| **Min Feature-Size Checker** | Highlights paths narrower than 1.5 mm (satin-only) or 0.5 mm (too narrow for any stitch) |
| **Path Simplification** | Ramer–Douglas–Peucker node reduction with adjustable tolerance; cleans up vtracer noise |
| **Gradient Flattener** | Detects `url(#…)` gradient fills and replaces with the nearest solid color |

### Hoop & Layout

| Feature | What it does |
|---------|-------------|
| **Hoop Presets** | 12 presets organized by Brother PR680W Standard (300×200, 180×130, 100×100, 60×40 mm), Optional (Quilt, Cap, Cylinder, Clamp, Round frames), and Generic sizes — grouped in `<optgroup>` dropdown |
| **Scale to Fit** | One-click scaling (up or down) to maximally fill the selected hoop; rotation-aware — tries both hoop orientations and picks the larger result |
| **Fits-in-Hoop Check** | Optimize tab warns if the design exceeds the selected hoop; considers both orientations; Fix button triggers Scale to Fit |
| **Design Centering** | Shifts all content to SVG center with one click |
| **Mirror / Symmetry** | Horizontal or vertical mirror of selection across SVG centerline |

### Layer & Object-Count Reduction

| Feature | What it does |
|---------|-------------|
| **Background Helper** | Adds a solid `<rect>` base fill behind all paths; ViewBox or tight-BBox mode; auto-detects dominant color |
| **Bridge-Connect & Merge** | Connects same-color separate shapes with thin filled bridges into one continuous path per color — eliminates jump stitches |
| **Bridge Holes** | Converts paths with cutouts (letters, rings) into continuous fills using thin slit connections |
| **Grille Layer Builder** | Lasso-select grille slots + background → auto-detects BG/FG, merges to 2 paths: solid base + bridged perforated layer |

### Color & Merge

| Feature | What it does |
|---------|-------------|
| **Palette Quantize** | Snap all colors to a fixed palette (includes STIHL 6-color preset) |
| **Combine Similar Colors** | Merge colors within configurable CIE76 perceptual distance |
| **Lasso Color Merge** | Lasso-select paths, pick which colors to merge into a target |

### Optimize Tab — Automated Checks

The Optimize tab runs all checks on your SVG and shows pass/fail with one-click **Fix** buttons:

- Object count (≤ 50 target)
- Color count (≤ 6 target)
- Tiny paths (area < threshold)
- `fill=none` paths
- Stroke-only paths
- CSS fill overrides
- Open (unclosed) paths
- Paths with holes
- Narrow paths (< 1.5 mm)
- Gradient fills
- Hoop fit

**Run All Fixes** applies every fix in sequence.

### One-Click Automations

| Automation | What it does |
|-----------|-------------|
| **STIHL Preset** | Removes green vtracer background, snaps to 6-color palette, runs Auto Simplify |
| **Auto Simplify** | Merges same-color paths, deletes tiny/transparent paths, reduces to target object count |
| **BG + Bridge-Merge + Layers** | Adds background rect, bridge-merges all colors, builds the layer stack — all in one shot |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `L` | Toggle Lasso tool |
| `C` | Toggle Color Picker tool |
| `A` | Select all |
| `M` | Merge selected paths |
| `B` | Bridge & Merge selected |
| `R` | Recolor selected |
| `F` | Fit to view |
| `Del` / `Backspace` | Delete selected |
| `[` / `]` | Move selection back / forward in z-order |
| `Cmd+Z` / `Ctrl+Z` | Undo |
| `Cmd+Shift+Z` / `Ctrl+Shift+Z` | Redo |
| `Space` + drag | Pan canvas |

## Brother PR680W Hoop Reference

The hoop dropdown includes all standard and optional frames for the Brother PR680W:

| Hoop | Size (mm) | Included |
|------|-----------|----------|
| Extra Large (12×8″) | 300 × 200 | Standard |
| Large (7×5″) | 180 × 130 | Standard |
| Medium (4×4″) | 100 × 100 | Standard |
| Small (2.4×1.6″) | 60 × 40 | Standard |
| Quilt (8×8″) | 200 × 200 | Optional |
| Cap | 130 × 60 | Optional |
| Cylinder | 90 × 80 | Optional |
| Clamp S | 45 × 24 | Optional |
| Round ∅160 / ∅130 / ∅100 | 160 / 130 / 100 (diameter) | Optional |

A generic 6×10″ (160×260 mm) preset is also available for other machines.

## Sample Files

| File | Demonstrates |
|------|-------------|
| `samples/ring.svg` | Bridge Holes — ring with cutout |
| `samples/grille.svg` | Grille Layer Builder — ventilation slot pattern |
| `samples/logo.svg` | Bridge-Connect & Merge — multi-color logo |

## Typical Workflow

```
Raster image (PNG, JPG, photo)
  │
  ▼
vtracer  ───────────────────────────  Converts bitmap → SVG paths
  │                                   https://github.com/visioncortex/vtracer
  ▼
SVG Embroidery Studio  ────────────  This tool — SVG cleanup & prep
  ├─ Set design width (mm)
  ├─ Select hoop → Scale to Fit
  ├─ Quantize colors (≤ 6)
  ├─ Run All Fixes
  ├─ Bridge-merge shapes, bridge holes
  └─ Export cleaned SVG
       │
       ▼
Inkscape + Ink/Stitch  ────────────  Stitch parameterization & export
  ├─ Assign stitch types             https://inkstitch.org
  ├─ Set density, underlay, pull compensation
  ├─ Simulate and preview
  └─ Export to machine format (PES, DST, etc.)
```

**[vtracer](https://github.com/visioncortex/vtracer)** — open-source raster-to-SVG converter. Traces bitmaps into color-layered SVG paths, which is exactly the input this tool expects. Also available as a [web app](https://www.visioncortex.org/vtracer/).

**[Ink/Stitch](https://inkstitch.org/)** — open-source Inkscape extension for machine embroidery. Handles everything after SVG prep: stitch types, density, underlay, pull compensation, simulation, and export to 20+ machine formats (PES, DST, JEF, etc.).

## Tech

- **Single HTML file** — `index.html` (~3,700 lines), zero build step
- **Vue 3** via CDN — Composition API `setup()`
- **Vanilla DOM** SVG manipulation — paths are edited directly in the live DOM
- **No server** — runs entirely client-side; GitHub Pages deployment via `.github/workflows/deploy.yml`

## License

See repository for license information.
