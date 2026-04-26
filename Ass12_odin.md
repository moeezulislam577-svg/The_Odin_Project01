
### 1. Viewport Units Overview
Viewport units are **relative length units** based on **1% of the browser viewport** (not the parent element like `%`).

| Unit  | Meaning                                      | Best For                                      |
|-------|----------------------------------------------|-----------------------------------------------|
| `vw`  | 1% of **viewport width**                     | Width-based scaling, full-bleed elements      |
| `vh`  | 1% of **viewport height**                    | Full-height sections, heroes, sticky footers  |
| `vmin`| 1% of the **smaller** dimension (width or height) | Elements that scale in any orientation (e.g., icons, text) |
| `vmax`| 1% of the **larger** dimension               | Growing with the biggest side (limited support) |

**Note**: These work anywhere a `<length>` is accepted (font-size, padding, margin, height, width, etc.).

### 2. Basic Usage Examples
```css
/* Full viewport height */
.hero {
  min-height: 100vh;        /* or height: 100vh */
}

/* Fluid typography (avoid pure vw for fonts) */
body {
  font-size: calc(16px + 1vw);
}

/* Proportional scaling */
.icon {
  font-size: 8vmin;         /* scales nicely in portrait/landscape */
}
```

### 3. Responsive Typography
- Pure `font-size: 10vw;` → too extreme (tiny on mobile, huge on desktop).
- Better: Combine with `calc()` for controlled fluid scaling.

```css
h1 {
  font-size: calc(1.2em + 3vw);
}

p {
  font-size: calc(16px + 0.5vw);
  line-height: calc(1.1em + 0.5vw);
}
```

**Tip**: Use `calc()` so browser zoom still works properly. Add media queries to cap sizes if needed.

### 4. Full-Height & Sticky Footers
```css
body {
  min-height: 100vh;        /* Better than height: 100vh for sticky footers */
  display: flex;
  flex-direction: column;
}

footer {
  margin-top: auto;
}
```

### 5. Fluid Aspect Ratios (e.g., Videos, Images)
Maintain 16:9 ratio using viewport units:

```css
.video-container {
  width: 100vw;
  height: calc(100vw * 9 / 16);   /* or 56.25vw */
  max-width: 1200px;
  max-height: calc(1200px * 9 / 16);
}
```

### 6. Full-Bleed / Break Out of Containers
Make an element span the full viewport width even inside a centered container:

```css
.full-bleed {
  margin-left:  calc(50% - 50vw);
  margin-right: calc(50% - 50vw);
  width: 100vw;
}
```

### 7. Creative / Fun Uses
- **Scroll indicator** (pure CSS triangle that shrinks on scroll).
- Scaling content proportionally with `vmin`.
- Parallax-like background effects.
- Responsive icons or modals that adapt to orientation.

### 8. Common Pitfalls & Gotchas
- **iOS Safari `vh` issue**: `100vh` often includes the browser UI (address bar), causing overflow or layout jumps.  
  → Workarounds: JavaScript libraries (e.g., vh-check) or modern alternatives like `dvh` (dynamic viewport height).
- **Mobile keyboards**: They shrink the viewport height → `vh` layouts can break.
- **Scrollbars**: `100vw` includes scrollbar space → may cause horizontal overflow.
- Pure `vw` on `font-size` breaks browser zoom → always use `calc()` with a fixed base.
- `vmax` has poor legacy support (no IE/Edge).

**Modern Note** (post-2017): Newer units like `svh` (small), `lvh` (large), and `dvh` (dynamic) viewport heights help solve many mobile issues.

### 9. Quick Best Practices
- Use `vw` / `vh` for big structural elements.
- Prefer `vmin` for content that must stay visible in any orientation.
- Combine with `calc()`, `clamp()`, or `min()`/`max()` for better control.
- Always test on real mobile devices (especially iOS Safari).
- Great for fluid typography and full-screen experiences, but don’t overdo it.

### Quick Copy-Paste Reference
```css
/* Fluid body text */
body { font-size: calc(1rem + 0.5vw); }

/* Full-screen hero */
.hero { min-height: 100vh; }

/* Breakout full-width */
.full-bleed {
  margin-left:  calc(50% - 50vw);
  margin-right: calc(50% - 50vw);
}

/* Proportional card */
.card { font-size: 4vmin; }
```

This article is practical and example-heavy, focusing on creative real-world applications rather than just theory.

**How this fits with previous cheat sheets**:
- Combine with **MDN Values & Units** (for all units + `clamp()`/`calc()`).
- Pair with **Cody Loyd’s em/rem/px** (use `rem` for base fonts, then layer viewport units for fluid scaling).
