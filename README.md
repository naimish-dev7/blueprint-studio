# Blueprint Studio — Auto-Architect (`naimish.dev`)

Single-file mobile-first CAD blueprint animation built with pure **HTML / CSS / Vanilla JS**, **2D HTML5 Canvas**, and **Web Audio API**. Zero external images, zero frameworks, capped at `devicePixelRatio <= 1.75` for smooth 60fps on Android (Vivo Y35, `360px` portrait).

## Features
- **52+ Glowing Cursor-Workers** (`W-01`..`W-52`, up to `120` via **Add Workers** or tap/drag) race simultaneously to draw:
  - Architectural sheet border, crop marks, and axis ticks (`A–D`, `01–05`)
  - Structural double-wall floor plan, glazing ticks, door swing arcs, stair treads, utility hatching, and central atrium compass rose
  - Orthogonal MEP wiring traces with animated post-completion signal pulses
  - Precision dimension arrows, leader callout boxes, and sheet title stamp
- **Auto-Reveal Showcase Card** (`z-index: 20`) with live `tabular-nums` telemetry and CAD corner brackets.
- **Interactive Controls** (frosted-glass bottom bar, `z-index: 20`): `Replay`, `2X Speed`, `Add Workers`, `Toggle Grid`, and `Audio: On/Off` (synthesized Web Audio mechanical drafting ticks + completion chime).
- **Zero-Slop Performance**: Pre-baked engineering grid canvas, permanent static draft layer, and pre-rendered radial glow sprites (zero per-particle `shadowBlur`).

## Run Locally
```bash
python3 -m http.server 8092 --bind 127.0.0.1
```
Open `http://127.0.0.1:8092`.

Built by [Naimish (`naimish.dev`)](https://github.com/naimish-dev7) straight from Android Termux.
