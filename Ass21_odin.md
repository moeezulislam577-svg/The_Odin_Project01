### 1. Overview
The `opacity` property sets the **transparency level** of an entire element (including its content, background, borders, and children).  

- **Applies to**: All elements.  
- **Inherited**: No.  
- **Initial value**: `1` (fully opaque).  
- **Animatable**: Yes (great for transitions and hover effects).  
- Creates a new **stacking context** when the value is **not 1**.

### 2. Syntax & Values
```css
opacity: <alpha-value>;
```

**`<alpha-value>`** can be:
- A **number** between `0` and `1` (inclusive)
- A **percentage** from `0%` to `100%`

| Value     | Meaning                  | Result                  |
|-----------|--------------------------|-------------------------|
| `1` / `100%` | Fully opaque            | Normal (default)        |
| `0.75` / `75%` | 75% opaque             | Semi-transparent        |
| `0.5` / `50%` | 50% opaque              | Half transparent        |
| `0.25` / `25%` | 25% opaque             | Mostly transparent      |
| `0` / `0%`   | Fully transparent       | Invisible (but still occupies space) |

### 3. Common Examples

**Basic Opacity**
```css
.semi-transparent {
  opacity: 0.7;           /* or opacity: 70%; */
}
```

**Hover Effect**
```css
.card {
  opacity: 1;
  transition: opacity 0.3s ease;
}

.card:hover {
  opacity: 0.85;          /* Slightly fade on hover */
}
```

**Disabled State**
```css
.button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

**Image Overlay Effect**
```css
.image-wrapper {
  position: relative;
}

.overlay {
  position: absolute;
  inset: 0;
  background: black;
  opacity: 0.4;           /* Dark overlay */
}
```

**Fade In Animation**
```css
.fade-in {
  opacity: 0;
  animation: fadeIn 0.6s forwards;
}

@keyframes fadeIn {
  to { opacity: 1; }
}
```

### 4. Key Behaviors & Gotchas
- **Affects everything** inside the element (text, images, borders, background, pseudo-elements, and child elements).
- **Stacking context**: `opacity < 1` creates a new stacking context. This can change z-index behavior and how the element interacts with other layers.
- **Performance**: Generally well-optimized for GPU acceleration, but avoid animating on many elements at once.
- **Accessibility**: 
  - Low opacity can reduce contrast → test with tools.
  - Fully transparent (`opacity: 0`) elements are still focusable/clickable unless you also set `pointer-events: none`.
- **Difference from `rgba()` / `hsla()`**:  
  Opacity affects the **whole element**.  
  `rgba()` / `hsla()` only affects the color it's applied to.

### 5. Best Practices & Tips
- Use `opacity` for **temporary visual states** (hover, focus, loading, disabled).
- Prefer `rgba()` / `hsla()` for background or text transparency when you don't want to affect child elements.
- Combine with `transition` for smooth effects.
- For hiding elements completely while keeping them in the layout: use `opacity: 0` + `pointer-events: none` (instead of `display: none`).
- For modals/backdrops: common pattern is `background: rgba(0,0,0,0.6)` + `opacity` on the modal itself.
- Test on different devices — opacity can affect perceived contrast.

### 6. Global Values
```css
opacity: inherit;
opacity: initial;     /* = 1 */
opacity: unset;
opacity: revert;
```

### Quick Copy-Paste Starters
```css
/* Modern card with subtle hover */
.card {
  opacity: 1;
  transition: opacity 250ms ease, transform 250ms ease;
}

.card:hover {
  opacity: 0.92;
  transform: translateY(-4px);
}

/* Disabled button */
.btn:disabled {
  opacity: 0.55;
}

/* Backdrop for modal */
.backdrop {
  position: fixed;
  inset: 0;
  background: black;
  opacity: 0.7;
}
```
