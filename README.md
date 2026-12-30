# Interactive Graphing Studio

A unified **Cartesian**, **Polar**, and **Complex (Argand)** plotting engine featuring symbolic calculus analysis, natural-language geometric constructions, and real-time Web Audio sonification.

[![Interactive README](https://img.shields.io/badge/Live-Interactive%20README-58a6ff?style=for-the-badge)](https://<your-username>.github.io/<your-repo>/docs/)

> **Tip:** Replace the link above with your GitHub Pages URL to showcase the interactive HTML README alongside this page.

---

## Flagship Features

### 1. Function Analysis Option
A dedicated symbolic analysis page delivering step-level calculus insights across plotted expressions:
- **Symbolic Differentiation:** Chain, product, quotient, and power rules.
- **Antiderivatives & Indefinite Integrals:** Partial symbolic antiderivatives paired with numeric verification.
- **Curve Behavior:** Domain/range, monotonicity, extrema, inflection points, asymptotes, symmetry, and period.
- **Coordinate & Argand Insights:** Coordinate conversions plus Argand plane point lists, sums, and conic/line classification.

### 2. Polar & Complex Graphs
Switch seamlessly between coordinate systems with independent formula sets per mode:
- **Polar Coordinates:** `r = f(θ)` with a polar grid, radial rings, angle labels (`0` to `11π/6`), and configurable θ sweep ranges (`2π`, `4π`, `12π`).
- **Argand Plane (Complex Numbers):** Complex expressions using `z`, `i`, and `z̄` (`conj`), modulus (`|z|`), argument (`arg`), `re`, `im`, complex inequalities/regions, and Newton-based root/point finding.

### 3. Audio & Visual Animation
- **Animate + Web Audio Sonification:** Sweeps along any plotted function while playing a pitch mapped from `|y|` (or `r`).
- **Playback Controls:** Selectable sweep durations (`20 s`, `60 s`, `200 s`, `1000 s`), volume slider, and a custom frequency formula (`f = ...`).

### 4. Marked Points Instruction Feature
- **Tap-to-Mark Points:** Pin labeled points (`A`, `B`, `C`…) on curves (or free spots once a curve point is marked); tap again to remove, or use **Clear points**.
- **Natural-Language Command Bar:** Appears once points are marked and supports multi-step instructions (`1)`, `;`) using marked points and/or typed coordinates:
  - **Measurements:** distance/length, midpoint, slope/gradient, angle, polygon area.
  - **Constructions & Fits:** lines (`join`/`line`/`connect`), perpendicular bisectors, parallel/perpendicular lines, tangents, circles (by radius, diameter, center, or 3 points), parabolas, polynomial/curve fitting (up to 8 points), and triangles/polygons.

### 5. Tangent & Integral Options
- **Tangent Properties:** Displays `dy/dx` (and `dr/dθ` in polar), draws the tangent line, supports click-to-set coordinates, and includes a **Sweep tangent** animation.
- **Definite Integrals:** Adaptive Gauss quadrature over `x` or `y` ranges (including branch selection for implicit/multi-branch curves), shaded area between curve and axis, and both signed integral and shaded area readouts.

---

## Full Feature Index

### Coordinate Modes & Plotting
- **Cartesian coordinates:** Explicit functions (`y = f(x)`), implicit equations (`=`), and inequalities (`<`, `≤`, `>`, `≥`) with shaded regions and dashed/solid boundaries.
- **Polar coordinates:** Polar functions (`r = f(θ)`), polar grid with radial rings, angle labels (`0` to `11π/6`), and configurable θ sweep range (`2π`, `4π`, `12π`).
- **Argand plane (complex numbers):** Expressions with `z`, `i`, `z̄` (`conj`), `|z|`, `arg`, `re`, `im`, complex inequalities/regions, and Newton-based root/point finding.
- **Multiple functions & customization:** Add/remove rows, pick colors from a 6-color palette (Blue, Red, Green, Orange, Purple, Teal), and keep separate formula sets per mode.
- **Domain/range restrictions & endpoints:** Inline restrictions (e.g., `(-9<x<0)`, `{y≥0}`, `(0<θ<π)`) with filled (closed) or hollow (open) boundary markers.
- **Parameter sliders:** Automatic sliders (with range slider and numeric input) for single-letter constants used in formulas.
- **Pretty notation preview:** Renders `abs(...)` as `|...|` and `^` exponents as superscripts when inputs aren't focused.

### Interactive Canvas & Navigation
- Drag to pan, scroll/pinch to zoom, `+` / `−` buttons, and **Reset view**.
- Live hover/pointer readout (`x, y` in Cartesian; `r, θ` in Polar; `z, |z|, arg z` in Argand).
- **Undo / Redo history:** Up to 100 steps tracking mode, formulas, constants, and marked points.

### Key Points & Analysis
- **Highlight key points:** Detects and color-codes axis crossings, local maxima, local minima, and inflection points with a legend.
- **Symbolic & numeric tools:** See Flagship Features above for full tangent, integral, and function analysis details.

### Profile, Themes & Sharing
- **Themes & contrast:** System, Light, Dark, Ocean, Forest, and Rose palettes, plus Normal or High contrast (with a fallback notice if storage is blocked).
- **Saved graphs & share codes:** Save graphs to `localStorage`, rename, toggle Private/Public, open saved graphs, export/copy Base64 share codes (with author/ID metadata), and import shared graphs.

---

## Command Bar Syntax Examples

| Task | Example Instruction |
| :--- | :--- |
| Distance & Midpoint | `1) distance A B ; 2) midpoint A B` |
| Circle Through 3 Points | `circle through A, B, C` |
| Perpendicular Bisector & Angle | `perpendicular bisector A B ; angle A B C` |
| Polynomial Curve Fit (up to 8 pts) | `fit polynomial A B C D` |

---

## Hosting the Interactive HTML README on GitHub Pages
1. Place the interactive HTML file at `docs/index.html` (or `readme.html` in the root folder).
2. In your GitHub repository, go to **Settings → Pages**.
3. Select your branch (`main`) and folder (`/docs` or `/`), then click **Save**.
4. Update the badge URL at the top of this `README.md` with your live GitHub Pages link.
