### 1. Overview
The `box-shadow` property adds **drop shadows** (outer) or **inner shadows** around an element’s frame.  
It supports **multiple shadows** (comma-separated) and does **not** affect the box model (layout dimensions remain unchanged).  

- **Applies to**: All elements (including `::first-letter` and `::first-line`).  
- **Inherited**: No.  
- **Initial value**: `none`.  
- **Animatable**: Yes (offsets, blur, spread, color).

**Important**: Shadows are painted **back to front** — the first in the list appears on top.

### 2. Shorthand Syntax (Single Shadow)
```css
box-shadow: <color>? <offset-x> <offset-y> <blur-radius>? <spread-radius>? inset?;
```

**Order of values** (after optional color):
1. `<offset-x>` — Horizontal offset (positive = right, negative = left)
2. `<offset-y>` — Vertical offset (positive = down, negative = up)
3. `<blur-radius>` (optional) — How blurry the shadow is (≥ 0)
4. `<spread-radius>` (optional) — Positive = expand shadow, negative = shrink
5. `inset` (optional) — Inner shadow

**Defaults**:
- Missing blur → `0` (sharp edge)
- Missing spread → `0`
- Missing color → uses `currentColor` (element’s text color)

### 3. Value Reference

| Value            | Type                  | Meaning                                                                 | Example       |
|------------------|-----------------------|-------------------------------------------------------------------------|---------------|
| `<offset-x>`     | `<length>`            | Horizontal shift                                                        | `10px`, `-5px` |
| `<offset-y>`     | `<length>`            | Vertical shift                                                          | `8px`, `-3px` |
| `<blur-radius>`  | `<length>` (≥0)       | Blur amount (larger = softer, bigger shadow)                            | `15px`        |
| `<spread-radius>`| `<length>`            | Expand (+) or shrink (-) the shadow size before blurring                | `5px`, `-2px` |
| `color`          | `<color>` (optional)  | Shadow color (can be semi-transparent)                                  | `#000`, `rgb(0 0 0 / 0.3)` |
| `inset`          | Keyword               | Inner shadow (pressed-in effect)                                        | `inset`       |
| `none`           | Keyword               | No shadow                                                               | `none`        |

### 4. Common Examples

**Basic Drop Shadow**
```css
.card {
  box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.2);
}
```

**Soft Shadow with Spread**
```css
.box {
  box-shadow: 0 10px 20px -5px rgba(0, 0, 0, 0.15);   /* negative spread shrinks */
}
```

**Multiple Shadows**
```css
.elevated {
  box-shadow: 
    0 4px 6px -1px rgb(0 0 0 / 0.1),     /* soft outer */
    0 2px 4px -2px rgb(0 0 0 / 0.1);     /* tighter inner layer */
}
```

**Inset Shadow**
```css
.inner {
  box-shadow: inset 5px 5px 10px rgba(0, 0, 0, 0.3);
}
```

**Neumorphism / Pressed Button Effect**
```css
.btn:active {
  box-shadow: 
    inset 4px 4px 8px rgba(0, 0, 0, 0.2),
    inset -4px -4px 8px rgba(255, 255, 255, 0.8);
}
```

**Zero Offset + Blur = Glow / Outline**
```css
.glow {
  box-shadow: 0 0 15px 5px rgb(59 130 246 / 0.5);
}
```

**Complex Quote Example (from MDN)**
```css
blockquote {
  box-shadow: 
    inset 0 -3em 3em rgb(0 200 0 / 30%),
    0 0 0 2px white,
    0.3em 0.3em 1em rgb(200 0 0 / 60%);
}
```

### 5. Interaction with Other Properties
- **`border-radius`**: Shadow automatically follows the rounded corners.
- **`background`**: Shadow is drawn behind the background.
- **`inset` shadows**: Appear **above** background but **below** content.
- Performance: Multiple heavy blurs can be expensive on mobile — use sparingly.

### 6. Best Practices & Tips
- Use `rgba()` or `hsl()` with alpha for soft, modern shadows.
- Add margin equal to the widest shadow to prevent overlap with neighboring elements.
- Combine multiple layers for depth (soft large + tight small).
- For accessibility: Ensure sufficient contrast; shadows are decorative.
- Prefer `rem`/`px` for consistent sizing.
- Use online generators (MDN has one) for quick prototyping.
- `inset` + `outset` in the same list works, but mixing in animations can prevent smooth interpolation.

### 7. Global Values
```css
box-shadow: inherit;
box-shadow: initial;   /* = none */
box-shadow: unset;
box-shadow: revert;
```

### Quick Copy-Paste Starters
```css
/* Modern card shadow */
.card {
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1),
              0 4px 6px -4px rgb(0 0 0 / 0.1);
  border-radius: 12px;
}

/* Hover lift effect */
.card:hover {
  box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1),
              0 8px 10px -6px rgb(0 0 0 / 0.1);
  transform: translateY(-2px);
}
```

