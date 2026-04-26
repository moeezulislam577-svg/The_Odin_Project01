
This guide focuses on **readable, accessible, and responsive typography** on the web. It emphasizes respecting user preferences, comfortable reading, and performance while combining font choice, sizing, line length, and spacing.

### 1. Core Typography Concepts
- **Typeface** — The visual "voice" of your text (e.g., Roboto, Georgia).
- **Font Family** — A set of related fonts (weights, styles).
- **Font Stack** — Fallback list for reliability:  
  ```css
  font-family: "Roboto", system-ui, sans-serif;
  ```
- **Web Fonts** — Custom fonts via `@font-face` (use **WOFF2** format).
- **System Fonts** — Fast and lightweight (e.g., `system-ui`).
- **Variable Fonts** — One file supporting multiple weights/styles → better performance.

**Basic Web Font Example**:
```css
@font-face {
  font-family: "Roboto";
  src: url('/fonts/roboto-regular.woff2') format('woff2');
}

body {
  font-family: "Roboto", system-ui, sans-serif;
}
```

### 2. Font Sizing & Responsive Scale
Text should scale with the viewport **and** respect user font-size preferences.

**Recommended Approaches** (in order of preference):
- **clamp()** — Best for fluid yet bounded typography:
  ```css
  html {
    font-size: clamp(1rem, 0.75rem + 1.5vw, 2rem);
  }
  ```
  - Min: `1rem` (respects user settings)
  - Preferred: fluid scaling
  - Max: prevents text from becoming too large

- **calc()** for fluid scaling:
  ```css
  html {
    font-size: calc(0.75rem + 1.5vw);
  }
  ```

- **Media Queries** (more control):
  ```css
  @media (min-width: 30em) { html { font-size: 125%; } }
  @media (min-width: 40em) { html { font-size: 150%; } }
  ```

**Tip**: Never use `vw` alone for `font-size` — it breaks user zoom/resizing.

### 3. Line Length (Readability King)
- **Ideal**: 45–75 characters per line (≈ **66ch** is the sweet spot for body text).
- Shorter for quotes or multi-column: **45ch**.
- Control with `max-inline-size` (logical property, works with writing modes).

```css
article {
  max-inline-size: 66ch;   /* ≈66 characters wide */
}

blockquote {
  max-inline-size: 45ch;
}
```

**Avoid** fixed `px` widths (e.g., `700px`) — they don't scale with user font size.

### 4. Line Height (Vertical Spacing)
- Use **unitless** values (multiplier of current `font-size`) so it scales automatically.
- Longer lines → tighter `line-height`.
- Shorter lines → more generous `line-height`.

```css
article {
  max-inline-size: 66ch;
  line-height: 1.65;     /* Good for body text */
}

blockquote {
  max-inline-size: 45ch;
  line-height: 2;        /* More breathing room */
}
```

**Avoid**: `line-height: 24px;` or fixed units.

### 5. Hierarchy & Contrast
- Create clear visual hierarchy with a **type scale** (e.g., Material Design scale).
- Use size, weight, and spacing to guide the eye.
- Ensure sufficient contrast for accessibility.

### 6. Accessibility & User Respect
- Minimum base size: Start at `1rem` (respects browser/user settings).
- Allow text to resize/zoom.
- Use `font-display: swap` or `fallback` to prevent invisible text or large layout shifts (CLS).
- Test with real user font-size increases and browser zoom.

### 7. Performance Tips
- Use **WOFF2** only for web fonts.
- **Preload** critical fonts:
  ```html
  <link href="/fonts/roboto-regular.woff2" 
        rel="preload" 
        as="font" 
        type="font/woff2" 
        crossorigin>
  ```
- Set `font-display: swap` in `@font-face` or font stack.
- Prefer **variable fonts** to reduce requests.
- Limit number of font families/weights.

### Quick Copy-Paste Starter (Modern Responsive Typography)
```css
/* Base fluid typography */
html {
  font-size: clamp(1rem, 0.75rem + 1.5vw, 2rem);
}

/* Readable body */
article {
  max-inline-size: 66ch;
  line-height: 1.65;
  font-family: "Inter", system-ui, sans-serif;
}

/* Font loading */
@font-face {
  font-family: "Inter";
  src: url('/fonts/inter-variable.woff2') format('woff2');
  font-display: swap;
}
```

### Key Rules of Thumb
- **Line length**: 66ch ideal.
- **Line height**: 1.5–1.7 for body; higher for short lines.
- **Base font-size**: Never below 1rem.
- **Scaling**: Prefer `clamp()` > `calc()` > media queries.
- **Fallbacks**: Always include system fonts.
- **Performance**: WOFF2 + preload + `font-display: swap`.

This article complements previous ones:
- **MDN Web Fonts** → `@font-face` details.
- **Font Best Practices** → deeper loading/performance.
- **Units** (MDN/Cody Loyd/Viewports) → `rem`, `ch`, `clamp()`, `calc()`.
