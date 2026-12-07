# Butterfly · JIN2

An interactive generative ASCII/glyph art animation in Python (`NumPy` + `Pygame`) featuring a 3D flock of butterflies emerging and drifting with glitter trails, a glass surface that cracks and shatters on repeated impacts, motion trails, bloom/glow post-processing, and multi-core frame pre-rendering.

## How It Works

### 1. Glyph Atlas & ASCII Shading (`CHARS`, `POOLS`, `FILL`, `glyphs`)
- Pre-renders a monospace character set (`CHARS`) into a `NumPy` glyph mask atlas sized to `CELL = (6, 10, 11)` (`width`, `height`, `font_px`).
- Organizes four brightness tiers (`POOLS`) from sparse/light glyphs (`1il!;:`) to dense glyphs (`08B$#&%Q`) and builds a `4x12` lookup table (`FILL`) for shaded fills and animated shimmer.

### 2. 3D Butterfly Flock & Glitter (`butterfly`, `where`, `scene`)
- Defines a 2D wing silhouette (`FORE` + `HIND` polygons tested via an even-odd point-in-polygon check in `inside`) and a central body line (`BP`).
- Animates wing flapping (`lift`), body pitch/bank/yaw (`rot_y`), and vertical bobbing, with higher luminance near the wing core (`WCORE`).
- Spawns `N = 22` butterflies staggered over time (`born`) around depth-scaled home positions (`FLY`), blending smoothly from the impact gate (`GATE`) into wandering loops (`where`).
- Emits drifting, twinkling glitter particles (`K < 0`) along each butterfly's trajectory that fade and settle with gravity over time.

### 3. Software Rasterizer & Edge Detection (`camera`, `raster`)
- Projects 3D points through a fixed pinhole-style camera (`camera(eye, target)`) into a character grid (`1080x960` logical resolution divided by `6x10` cells).
- Sorts points back-to-front (`argsort(-z)`) for depth occlusion, computes directional edge glyphs (`outline_letter`) along part boundaries or depth discontinuities, reserves `*` for glints, and renders particles only behind/outside closer solid geometry.

### 4. Cracking & Shattering Glass (`glass`, `shatter`, `dust`)
- Precomputes a cached crack network (`_GLASS`) per grid size around `GATE`: bidirectional hairlines, radial cracks with tapering sub-lines, forks/sub-forks, concentric arcs (`RINGS`), center pieces (`piece`), outlines (`edge`), and sparse specks.
- Drives progressive crack propagation and impact flashes (`THUDS`, `TAP`, `SNAPS`, `jolts`, `thud`), followed by center-piece collapse (`FALLS`), a jagged rim around the opening, falling fragments, and drifting glass dust (`dust`).
- Applies a decaying camera shake (`dx`, `dy`) on impacts.

### 5. Post-Processing, Trails & Multi-Core Playback (`Canvas`, `blur`, `Frames`, `main`)
- **Trails & Glow:** `Canvas` composites each frame's tinted glyph mask over a decaying trail buffer (`TRAIL = 0.35` via `BLEND_MULT` and `BLEND_MAX`), then adds two multi-scale blurred bloom passes (`blur` + `glow_layer` with `BLEND_ADD`) plus a minimal HUD (`butterflies`, `letters`, and timestamp `t`).
- **Parallel Rendering:** `Frames` uses a `multiprocessing.Pool` (`min(8, cpu_count - 1)`) to render frames ahead of time over a `20.0s` loop at `30 FPS` (`LOOP = 20.0`, `FPS = 30`), scaling the logical `1080x960` canvas to fit the display (`window_size`).

## Controls

- **`Space`**: Pause / resume animation
- **`R`**: Restart loop and clear trail buffer
- **`S`**: Save current frame as `butterfly_<timestamp>.png` next to the script
- **`Esc`** or **Close window**: Exit cleanly

## Requirements

- Python 3.x
- `numpy`
- `pygame`

```bash
pip install numpy pygame
