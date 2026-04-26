### 1. Overview
`border-radius` is a **shorthand** that rounds the corners of an element’s outer border edge.  
It also affects the clipping of `background` and other content inside the element.  

- **Applies to**: Almost all elements (except tables with `border-collapse: collapse`).  
- **Inherited**: No.  
- **Initial value**: `0` (sharp corners).  
- **Animatable**: Yes.

### 2. Shorthand Syntax
```css
border-radius: <length-percentage>{1,4} [ / <length-percentage>{1,4} ]?;
```

- Values before `/` = **horizontal** radii.  
- Values after `/` = **vertical** radii (creates **elliptical** corners).  
- Negative values are **invalid**.

### 3. How Values Are Applied (No Slash)

| Number of Values | How Corners Are Set                                      | Example |
|------------------|----------------------------------------------------------|---------|
| **1 value**      | All four corners the same                                | `10px` |
| **2 values**     | TL & BR = first, TR & BL = second (diagonal pairs)      | `10px 5%` |
| **3 values**     | TL = first, TR & BL = second, BR = third                | `2px 4px 2px` |
| **4 values**     | TL, TR, BR, BL (clockwise starting from top-left)       | `1px 0 3px 4px` |

### 4. Elliptical Corners (With Slash `/`)
Use `/` to set different horizontal and vertical radii.

```css
border-radius: 20px / 10px;           /* All corners: horizontal 20px, vertical 10px */
border-radius: 50% / 20%;             /* Elliptical pill shape */
border-radius: 10px 30px / 20px 40px; /* Different per corner */
```

### 5. Value Types
- **`<length>`** — `px`, `rem`, `em`, `vw`, etc.
- **`<percentage>`** — Relative to the element’s **width** (horizontal) or **height** (vertical).
- No negatives allowed.

### 6. Common Examples

**Simple Rounded Corners**
```css
.card {
  border-radius: 12px;                    /* All corners */
}

.pill {
  border-radius: 9999px;                  /* Fully rounded (pill shape) */
}

.circle {
  border-radius: 50%;                     /* Perfect circle if width = height */
}
```

**Different Corners**
```css
.button {
  border-radius: 8px 8px 0 0;             /* Rounded top, sharp bottom */
}

.custom {
  border-radius: 20px 5px 30px 10px;      /* TL TR BR BL */
}
```

**Elliptical / Fancy Corners**
```css
.ellipse {
  border-radius: 40% 10% / 20% 50%;
}

.hero {
  border-radius: 50px / 30px;
}
```

**With Background (Background gets rounded too)**
```css
.box {
  background: #0066cc;
  border: 3px solid #333;
  border-radius: 20px;
}
```

### 7. Longhand Properties (For Fine Control)
- `border-top-left-radius`
- `border-top-right-radius`
- `border-bottom-right-radius`
- `border-bottom-left-radius`

Each longhand can take **two values** (horizontal / vertical):
```css
border-top-left-radius: 20px 40px;   /* Horizontal 20px, vertical 40px */
```

### 8. Best Practices & Tips
- Use **rem** or **px** for consistent rounding across font sizes.
- Use **%** for responsive/scalable shapes (e.g., `50%` for circles).
- For modern layouts, combine with `overflow: hidden;` when needed.
- `border-radius` works even without a visible border (rounds background and content).
- Test on different screen sizes — percentages behave differently based on box dimensions.
- Avoid very large values on small elements (can cause unexpected shapes).
- Great for cards, buttons, avatars, and modals.

### 9. Global Values
```css
border-radius: inherit;
border-radius: initial;     /* = 0 */
border-radius: unset;
border-radius: revert;
```

### Quick Copy-Paste Starters
```css
/* Modern card */
.card {
  border-radius: 16px;
  background: white;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

/* Soft pill button */
.btn {
  border-radius: 9999px;
  padding: 0.75rem 1.5rem;
}

/* Asymmetrical rounded box */
.fancy {
  border-radius: 30px 10px 40px 5px;
}
```
