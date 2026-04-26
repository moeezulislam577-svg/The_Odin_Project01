

### 1. Overview
The `background` property is a **shorthand** that sets **all background styles** in one declaration.  
It supports **multiple background layers** (comma-separated), painted from top (first) to bottom (last).  
The background color can **only** appear in the **last layer**.

**Applies to**: All elements (including `::first-letter` and `::first-line`).  
**Inherited**: No.

### 2. Shorthand Syntax & Recommended Order
```css
background: <bg-image> <position> / <bg-size> <repeat> <attachment> <origin> <clip> <color>;
```

**Most readable order** (recommended):
`<bg-image>` → `<bg-position>` / `<bg-size>` → `<repeat-style>` → `<attachment>` → `<origin>` `<clip>` → `<color>`

- `<bg-size>` must follow `<bg-position>` with a `/`.
- Single `<visual-box>` value sets both `origin` and `clip`.
- Two `<visual-box>` values: first = `background-origin`, second = `background-clip`.

### 3. Individual Background Properties (Longhands)

| Property                  | Key Values                                      | Default          | Purpose |
|---------------------------|-------------------------------------------------|------------------|---------|
| `background-color`        | `<color>` (e.g., `#fff`, `rgb()`, `hsl()`)     | `transparent`    | Solid color (only in last layer) |
| `background-image`        | `url(...)`, `linear-gradient()`, `none`        | `none`           | Image or gradient |
| `background-position`     | `center`, `top left`, `50% 20%`, `left 5%`     | `0% 0%`          | Where the image is placed |
| `background-size`         | `cover`, `contain`, `auto`, `<length>`, `%`    | `auto`           | Image scaling |
| `background-repeat`       | `repeat`, `no-repeat`, `repeat-x`, `repeat-y`, `space`, `round` | `repeat` | Tiling behavior |
| `background-attachment`   | `scroll`, `fixed`, `local`                      | `scroll`         | Scroll with page or element |
| `background-origin`       | `border-box`, `padding-box`, `content-box`     | `padding-box`    | Positioning area |
| `background-clip`         | `border-box`, `padding-box`, `content-box`     | `border-box`     | Painting/clipping area |

### 4. Quick Value Reference
- **Position**: Keywords (`center`, `top`, `bottom`, `left`, `right`) or percentages/lengths. One value applies to both axes.
- **Size**: `cover` (fills element, may crop), `contain` (fits entirely, may leave space).
- **Attachment**: `fixed` = parallax-like (stays in viewport), `local` = scrolls with content inside overflow elements.

### 5. Common Examples

**Solid Color**
```css
background: #0066cc;
```

**Image with Fallback Color**
```css
background: url("hero.jpg") #ccc center/cover no-repeat;
```

**Centered Non-Repeating Image**
```css
background: center/contain no-repeat url("logo.svg");
```

**Gradient Overlay**
```css
background: 
  linear-gradient(rgba(0,0,0,0.6), transparent),
  url("image.jpg") center/cover;
```

**Multiple Background Layers**
```css
background: 
  url("stars.png") repeat,
  linear-gradient(to bottom, #fff, #ccc),
  #eeeeee url("texture.png") 35% / 100px no-repeat;
```

**Complex Shorthand**
```css
background: 
  50% 20% / 200px auto no-repeat fixed 
  padding-box border-box 
  url("pattern.png") #f0f0f0;
```

### 6. Multiple Backgrounds Rules
- Comma-separated layers.
- **First layer** = topmost (painted last).
- **Last layer** = bottom (can include color).
- Transparent areas in upper layers reveal lower ones.
- Great for textures + gradients + images.

### 7. Best Practices & Tips
- Prefer **shorthand** for simple cases; use longhands for complex or targeted control.
- Always include a fallback color.
- Use `background-size: cover` for hero images.
- Test `background-attachment: fixed` on mobile (performance + iOS issues).
- For performance: Optimize images, prefer gradients over large images.
- Accessibility: Background images are decorative — don't convey important info without text alternative.
- `background: none;` or `background: transparent;` to reset.

### 8. Global Values
```css
background: inherit;
background: initial;
background: unset;
background: revert;
```

### Quick Copy-Paste Starter
```css
.hero {
  background: 
    linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)),
    url("hero-image.jpg") center/cover no-repeat;
  min-height: 100vh;
}
```
