# pen.fscss

> Pure-CSS drawing for the FSCSS ecosystem.  
> **No SVG. No canvas.** Clip-path, custom properties, and `@arr` — same architecture as [st-core](https://github.com/devtem-dev/st-core.fscss).

**Lines · Polylines · Polygons · Circles · Rects · Stars · Arrows · Grids**

**MIT** · Requires **FSCSS ≥ 1.2.3**

---

## Why pen?

st-core draws **data charts**.  
**pen** draws **arbitrary geometry** on a paper-like surface: sketches, icons, diagrams, generative marks — still 100% CSS output.

| Goal | Tool |
|------|------|
| Revenue / radar charts | `st-core@v2` |
| Free drawing / diagram primitives | **`pen`** |

---

## Install

```css
@import((*) from "https://cdn.jsdelivr.net/gh/devtem-dev/pen.fscss@main/pen.fscss")
@import((pen-root, pen-canvas, pen-points, pen-polyline) from "https://cdn.jsdelivr.net/gh/devtem-dev/pen.fscss@main/pen.fscss")
```

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.2.6/runtime.min.js" defer></script>
```

IDE: `libon pen`

---

## Quick start — polyline sketch

```css
@import((*) from "https://cdn.jsdelivr.net/gh/devtem-dev/pen.fscss@main/pen.fscss")

@pen-sheet()
@pen-canvas(.pen-canvas)

@arr xs[10, 30, 50, 70, 90]
@arr ys[80, 40, 55, 25, 45]

@pen-polyline(.stroke, xs)
@pen-dots(.dot-, xs, 8px)
@pen-grid(.grid, 10)

.pen-canvas {
  @pen-points(xs, ys)
}
```

```html
<div class="pen-canvas">
  <div class="grid"></div>
  <div class="stroke"></div>
  <div class="dot-1"></div>
  <div class="dot-2"></div>
  <div class="dot-3"></div>
  <div class="dot-4"></div>
  <div class="dot-5"></div>
</div>
```

`@pen-points` writes `--pen-xN` / `--pen-yN` on the host.  
`@pen-polyline` dual-pass `clip-path` strokes through those points (same idea as st-core chart lines).

---

## Drawing catalog

### 1. Polyline (open path)

```css
@arr xs[5, 25, 40, 60, 85]
@arr ys[50, 20, 70, 30, 55]
.board { @pen-points(xs, ys) }
@pen-polyline(.ink, xs)
@pen-dots(.node-, xs, 7px)
```

### 2. Polygon fill + stroke

```css
@arr px[50, 80, 65, 35, 20]
@arr py[15, 40, 75, 75, 40]
.shape { @pen-points(px, py) }
@pen-polygon-fill(.fill, px)
@pen-polygon-stroke(.ring, px)
```

### 3. Circles & discs

```css
@pen-circle(.ring-a, 30, 40, 12)   /* x, y, radius % */
@pen-disc(.blob, 70, 60, 6)
```

### 4. Rectangles

```css
@pen-rect(.box, 15, 20, 40, 25)           /* x y w h in % */
@pen-rounded(.card, 55, 55, 35, 30, 16px)
```

### 5. Star & arrow marks

```css
@pen-star(.badge, 50, 28, 20)
@pen-arrow(.go, 50, 70, 16)
```

### 6. Grid paper

```css
@pen-grid(.guides, 8)   /* step in % */
```

### 7. Single point

```css
@pen-point(.pivot, 50, 50, 10px)
```

### 8. Stroke width

```css
.thick {
  @pen-stroke-width(4px)
}
```

### 9. Full sheet

```css
@pen-sheet()   /* root tokens + body paper */
```

---

## Mental model (like st-core)

1. **Import** registers `@define` helpers — nothing paints yet.  
2. **Call** helpers with selectors + data arrays.  
3. **Host** gets coordinates via `@pen-points(xs, ys)`.  
4. **Children** (stroke, fill, dots) only *read* `--pen-x*` / `--pen-y*`.

```text
@arr xs / ys  →  @pen-points  →  --pen-xN --pen-yN
                      ↓
            polyline / polygon / dots
```

Coordinates are **0–100** (percent of the canvas box).

---

## Multi-layer drawing

Stack layers inside one canvas:

```html
<div class="pen-canvas">
  <div class="grid"></div>
  <div class="fill"></div>
  <div class="stroke"></div>
  <div class="dot-1"></div>… 
  <div class="star"></div>
  <div class="orb"></div>
</div>
```

```css
.pen-canvas { @pen-points(xs, ys) }
@pen-grid(.grid, 10)
@pen-polygon-fill(.fill, xs)
@pen-polyline(.stroke, xs)
@pen-dots(.dot-, xs, 8px)
@pen-star(.star, 82, 18, 12)
@pen-circle(.orb, 18, 22, 7)
```

Ink color per layer:

```css
.stroke { --pen-ink: #67e8f9; }
.fill   { --pen-accent: #6ee7b7; }
```

---

## Dynamic updates (frameworks)

Same as st-core: rewrite variables on the host.

```js
function penVars(xs, ys) {
  return xs.map((x, i) =>
    `--pen-x${i+1}: ${x}%; --pen-y${i+1}: ${ys[i]}%`
  ).join("; ");
}
host.style.cssText = penVars([10,40,70], [80,30,60]);
```

Optional motion:

```css
.stroke { transition: clip-path 0.3s ease; }
[class^="dot-"] { transition: top 0.3s ease, left 0.3s ease; }
```

---

## Helper API

| Helper | Role |
|--------|------|
| `pen-root` | Tokens |
| `pen-paper` / `pen-sheet` | Page chrome |
| `pen-canvas` | Square drawing surface |
| `pen-points(xs, ys)` | Write `--pen-xN` / `--pen-yN` |
| `pen-polyline` | Open stroke |
| `pen-polygon-fill` / `pen-polygon-stroke` | Closed shape |
| `pen-dots` | Vertex markers |
| `pen-circle` / `pen-disc` | Circles |
| `pen-rect` / `pen-rounded` | Boxes |
| `pen-star` / `pen-arrow` | Marks |
| `pen-grid` | Guide paper |
| `pen-point` | One marker |
| `pen-stroke-width` | `--pen-stroke` |
| `pen-label` | Caption style |

---

## Tokens

| Token | Default | Use |
|-------|---------|-----|
| `--pen-paper` | `#0c0e14` | Page |
| `--pen-surface` | `#141824` | Canvas |
| `--pen-ink` | `#e8ecff` | Strokes |
| `--pen-accent` | `#6ee7b7` | Fills / dots |
| `--pen-accent-2` | `#67e8f9` | Secondary |
| `--pen-warn` | `#fbbf24` | Stars |
| `--pen-grid` | faint white | Guides |
| `--pen-stroke` | `2px` | Dual-pass width |
| `--pen-stroke-scale` | `0.96` | Closed ring inset |

---

## Composition with st-core

No selector collisions (`pen-*` vs `st-*`):

```css
@import((*) from "https://cdn.jsdelivr.net/gh/devtem-dev/pen.fscss@main/pen.fscss")
@import((*) from st-core@v2)
@pen-sheet()
@st-root()
/* chart in one card, sketch in another */
```

---

## Examples

See `examples/demo.html` (module inlined for `file://`).

Reload / recompile to change arrays — geometry updates with the same DOM.

---

## License

MIT · **devtem-dev**
