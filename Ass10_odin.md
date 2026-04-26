

### 1. Value Types (Data Types)
CSS values are written inside angle brackets in specs, e.g., `<color>`, `<length>`, `<number>`.

- **`<integer>`** — Whole numbers: `1024`, `-55`
- **`<number>`** — Decimal numbers: `0.255`, `1.2`, `-3`
- **`<dimension>`** — Number + unit (length, angle, time, resolution)
- **`<percentage>`** — Always relative: `50%`, `75%`
- **`<length-percentage>`** — Accepts either length or percentage

### 2. Length Units (`<length>`)

#### Absolute Units (Fixed size — best for print)
| Unit | Name                  | Equivalent                  |
|------|-----------------------|-----------------------------|
| cm   | Centimeters          | 1cm ≈ 37.8px               |
| mm   | Millimeters          | 1mm = 1/10 cm              |
| Q    | Quarter-millimeters  | 1Q = 1/40 cm               |
| in   | Inches               | 1in = 2.54cm ≈ 96px        |
| pc   | Picas                | 1pc = 1/6 in               |
| pt   | Points               | 1pt = 1/72 in              |
| px   | Pixels               | 1px ≈ 1/96 in (most common on screen) |

#### Relative Units (Recommended for responsive design)
- **`em`** — Relative to the **element’s own font-size** (or parent’s for `font-size`)
- **`rem`** — Relative to the **root** (`<html>`) font-size → more predictable
- **`vw`** — 1% of **viewport width**
- **`vh`** — 1% of **viewport height**
- Others: `vmin`, `vmax`, `ch` (character width), `ex` (x-height), `%`

**Example**:
```css
html { font-size: 16px; }

.box {
  font-size: 1.2rem;     /* 19.2px */
  padding: 1em;          /* relative to .box's font-size */
  width: 50vw;           /* half viewport width */
}
```

**em vs rem tip**: Use `rem` for consistent scaling; `em` can compound in nested elements.

### 3. Percentages (`<percentage>`)
- Always relative to a parent or reference value.
- Common in: `width`, `height`, `font-size`, `margin`, `padding`.

**Example**:
```css
.parent { width: 400px; }
.child  { width: 50%; }   /* = 200px */
```

### 4. Numbers (Unitless)
Used for `opacity`, `flex-grow`, `line-height`, `z-index`, etc.

```css
.box {
  opacity: 0.75;     /* 0 = transparent, 1 = fully opaque */
  line-height: 1.5;
}
```

### 5. Color Values (`<color>`)
- **Keywords**: `red`, `blue`, `transparent`, `currentColor`
- **Hex**: `#ff00ff` or shorthand `#f0f`  
  8-digit with alpha: `#ff00ff80`
- **RGB**: `rgb(255 0 255)` or `rgb(100% 0% 100%)`  
  With alpha: `rgb(255 0 255 / 0.5)`
- **HSL**: `hsl(300 100% 50%)`  
  With alpha: `hsl(300 100% 50% / 0.5)`
- **HWB**, `lab()`, `lch()` (modern perceptual colors)

**Example**:
```css
.box {
  color: hsl(188 97% 28%);
  background: rgb(197 93 161 / 0.7);
}
```

### 6. Images (`<image>`)
- `url("image.jpg")`
- Gradients: `linear-gradient()`, `radial-gradient()`, `conic-gradient()`

```css
.hero {
  background-image: 
    linear-gradient(90deg, rgba(0,0,0,0.6), transparent),
    url("hero.jpg");
}
```

### 7. Position (`<position>`)
Keywords + optional offsets:
- `center`, `top`, `bottom`, `left`, `right`
- `background-position: right 20px bottom 10px;`

### 8. Math & Calculation Functions
- **`calc()`** — Basic math
- **`min()`**, **`max()`**, **`clamp()`** — Responsive helpers

```css
.card {
  width: calc(100% - 40px);
  font-size: clamp(1rem, 2.5vw, 1.5rem);   /* min, preferred, max */
  padding: max(1rem, 5%);
}
```

### 9. Special Global Values (Work on almost every property)
- **`inherit`** — Take value from parent
- **`initial`** — Reset to browser default
- **`unset`** — Inherit (if inherited) or initial
- **`revert`** — Roll back to user/agent stylesheet default

```css
.box { color: inherit; }
```

### 10. Best Practices & Tips
- Prefer **relative units** (`rem`, `%`, `vw/vh`) for responsive layouts.
- Use `px` sparingly (mainly for borders or fixed small elements).
- Be consistent with color format (all HSL or all RGB).
- Check the **"Formal definition"** section on any MDN property page to see allowed values.
- No space between number and unit: `10px` ✓ | `10 px` ✗

This covers the core of the MDN article. For full details, examples, and browser support, visit the original page.

**Quick Copy-Paste Reference** (most used):
```css
/* Lengths */
width: 200px;
font-size: 1.25rem;
margin: 5vw;

/* Colors */
color: #3b82f6;
background: hsl(217 91% 60% / 0.9);

/* Calc */
padding: calc(1rem + 2vw);
```
