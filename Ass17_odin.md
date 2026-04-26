

### 1. Overview
The `border` property is a **shorthand** that sets the **width**, **style**, and **color** of the border on **all four sides** at once.  

It applies to: All elements (including `::first-letter`).  
Inherited: No.  
Initial values: `medium` (width), `none` (style), `currentColor` (color).

**Key Rule**: If you omit `border-style`, the border is **invisible** (defaults to `none`).

### 2. Shorthand Syntax
```css
border: <line-width> || <line-style> || <color>;
```

Order does **not** matter. You can use **1, 2, or 3 values**.

| Number of Values | Meaning                                      | Example                     |
|------------------|----------------------------------------------|-----------------------------|
| 1 value          | Only style (width & color default)           | `border: solid;`            |
| 2 values         | Width + style (color defaults)               | `border: 2px dotted;`       |
| 3 values         | Width + style + color (any order)            | `border: 4px solid red;`    |

**Global values**: `inherit`, `initial`, `unset`, `revert`.

### 3. Value Types

#### `<line-width>` (Thickness)
- Keywords: `thin`, `medium` (default), `thick`, `hairline`
- Length: `1px`, `0.5rem`, `2em`, `4mm`, etc. (≥ 0)

#### `<line-style>` (Appearance) — **Must specify for visible border**
- `none` (default — invisible)
- `hidden` (like none, for tables)
- `dotted`, `dashed`, `solid` (most common)
- `double`
- 3D styles: `groove`, `ridge`, `inset`, `outset`

#### `<color>` (Border Color)
Any valid color:  
`red`, `#ff0000`, `rgb(255 0 0)`, `hsl(0 100% 50%)`, `currentColor`, `transparent`, etc.

### 4. Individual Longhand Properties
The `border` shorthand sets these for **all sides**:

- `border-width`
- `border-style`
- `border-color`

**Side-specific shorthands** (for different borders per side):
- `border-top`, `border-right`, `border-bottom`, `border-left`
- Logical properties (modern & recommended for RTL support):
  - `border-block-start` / `border-block-end`
  - `border-inline-start` / `border-inline-end`
  - `border-block`, `border-inline`

**Full longhands** (for maximum control):
- `border-top-width`, `border-top-style`, `border-top-color`, etc.

### 5. Common Examples

**Basic Uniform Border**
```css
.box {
  border: 2px solid #0066cc;        /* width + style + color */
  border: solid;                    /* style only (invisible until width/color added) */
}
```

**Different Styles**
```css
.box {
  border: 4px dashed orange;
  border: thick double #32a1ce;
  border: 1rem outset pink;
}
```

**Per-Side Control**
```css
.card {
  border-top: 5px solid red;
  border-bottom: 2px dashed blue;
  border-left: 1px solid green;
}
```

**With Other Effects**
```css
.box {
  border: 0.5rem outset pink;
  border-radius: 12px;
  outline: 0.5rem solid khaki;
  box-shadow: 0 0 0 2rem skyblue;
}
```

### 6. Best Practices & Tips
- Always include a `border-style` — otherwise the border won't show.
- Use shorthand when **all four sides are the same**.
- Use side-specific or logical properties (`border-block`, `border-inline`) when sides differ or for internationalization.
- Combine with `border-radius` for rounded corners.
- `border` shorthand **resets** `border-image` to `none`.
- `currentColor` is great for borders that automatically match text color.
- For very thin lines, try `hairline` or `1px`.

### 7. Differences: Border vs Outline
| Feature       | `border`                          | `outline`                          |
|---------------|-----------------------------------|------------------------------------|
| Takes space   | Yes (affects layout)              | No (drawn outside the box)         |
| Shape         | Always follows border box         | Can be non-rectangular             |
| Use case      | Structural borders                | Focus rings, debugging             |

### Quick Copy-Paste Starters
```css
/* Simple card border */
.card {
  border: 2px solid #e5e7eb;
  border-radius: 8px;
}

/* Modern logical properties */
.box {
  border-block: 3px solid black;      /* top + bottom */
  border-inline: 1px dashed gray;     /* left + right (in writing direction) */
}

/* Fancy 3D look */
.fancy {
  border: 8px ridge #ffcc00;
}
```
