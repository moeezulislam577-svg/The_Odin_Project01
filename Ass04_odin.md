### SVG Basics
- SVG stands for **Scalable Vector Graphics** — an XML-based format for crisp, resolution-independent illustrations.
- **Inline SVG** is best for most web use cases because it becomes part of the DOM (you can style it with CSS and animate it with JS).
- Basic structure:

```html
<svg width="200" height="200" viewBox="0 0 200 200">
  <!-- shapes go here -->
</svg>
```

### Coordinate System
- Origin `(0, 0)` is at the **top-left**.
- X increases to the **right**, Y increases **down**.
- All positioning is relative to this system inside the `viewBox`.

### Common SVG Elements

| Element          | Purpose                          | Key Attributes                              | Example |
|------------------|----------------------------------|---------------------------------------------|---------|
| `<svg>`          | Root container                   | `width`, `height`, `viewBox`                | `<svg width="100%" viewBox="0 0 300 200">` |
| `<circle>`       | Circle                           | `cx`, `cy` (center), `r` (radius)           | `<circle cx="50" cy="50" r="30" fill="hotpink"/>` |
| `<ellipse>`      | Oval                             | `cx`, `cy`, `rx`, `ry`                      | `<ellipse cx="100" cy="80" rx="60" ry="40"/>` |
| `<rect>`         | Rectangle (can be rounded)       | `x`, `y` (top-left), `width`, `height`, `rx`, `ry` | `<rect x="20" y="30" width="80" height="60" rx="10"/>` |
| `<line>`         | Straight line                    | `x1,y1` (start), `x2,y2` (end)              | `<line x1="10" y1="20" x2="90" y2="80"/>` |
| `<polygon>`      | Closed multi-sided shape         | `points="x1,y1 x2,y2 ..."`                  | `<polygon points="50,10 90,90 10,90"/>` |
| `<polyline>`     | Open multi-point line            | Same as `polygon` (not closed)              | — |
| `<path>`         | Complex shapes & curves          | `d` (path commands: M, L, C, A, Z)          | `<path d="M10 10 L90 10 L90 90 Z"/>` |
| `<text>`         | Text inside SVG                  | `x`, `y`, `fill`, `font-size`               | `<text x="20" y="50" fill="#333">Hello</text>` |

### Most Useful Presentational Attributes (also work as CSS properties)

- `fill` — Color inside the shape
- `stroke` — Outline color
- `stroke-width` — Thickness of the outline
- `stroke-linecap` — `butt` | `round` | `square`
- `stroke-linejoin` — `miter` | `round` | `bevel`
- `stroke-dasharray` — Dash pattern (e.g., `10,5`)
- `stroke-dashoffset` — Shift the dashes (perfect for drawing animations)

### The Magic: viewBox
```html
<svg width="100%" height="auto" viewBox="0 0 400 300">
```
- Format: `viewBox="min-x min-y width height"`
- Defines the **internal coordinate system**.
- Makes your SVG **responsive and scalable** without distorting shapes.
- **Best practice**: Set `width="100%"` (or a fixed value) + a sensible `viewBox`. Never hard-code pixel values without `viewBox`.

### Responsive SVG Tip
```html
<svg width="100%" viewBox="0 0 200 200" preserveAspectRatio="xMidYMid meet">
  <!-- shapes using viewBox coordinates -->
</svg>
```

### Styling & Animation
- Use **CSS** just like HTML elements:
  ```css
  circle {
    transition: r 300ms ease, fill 400ms;
  }
  svg:hover circle {
    r: 80px;
    fill: #ff0088;
  }
  ```
- **Stroke drawing animation** (very popular):
  1. Get path length with JavaScript: `path.getTotalLength()`
  2. Set `stroke-dasharray` and `stroke-dashoffset` to the length
  3. Animate `stroke-dashoffset` from length → 0

### Quick Examples

**Simple Icon Base**
```html
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <circle cx="12" cy="12" r="10"/>
</svg>
```

**Rounded Rectangle**
```html
<rect x="10" y="10" width="180" height="100" rx="20" ry="20" fill="#4a90e2"/>
```

**Basic Path (Triangle)**
```html
<path d="M 50 20 L 90 80 L 10 80 Z" fill="#ffcc00" stroke="#333"/>
```

### Gotchas & Pro Tips (from Josh)
- Shapes with `width="0"`, `height="0"`, or `r="0"` disappear (degenerate shapes).
- Stroke is always drawn **centered** on the path — you can't make it inside or outside.
- Always use `viewBox` for scalable icons and illustrations.
- Inline SVGs give you full power: CSS transitions, hover effects, and JavaScript control.
- For complex regular polygons (star, hexagon, etc.), calculate points with JavaScript trigonometry.

