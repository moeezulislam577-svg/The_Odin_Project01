
The article is structured around three phases: **Font Loading**, **Font Delivery**, and **Font Rendering**, with a strong focus on **performance**, **Core Web Vitals** (FCP, LCP, CLS), and avoiding common pitfalls.

### 1. Font Loading Best Practices
- `@font-face` declaration alone **does not** trigger a download. The font downloads only when actually **used** in styling.
- **Inline critical `@font-face` + CSS** in the `<head>` for earliest discovery (better than relying on external stylesheets).

```html
<head>
  <style>
    @font-face {
      font-family: "Open Sans";
      src: url("/fonts/OpenSans-Regular.woff2") format("woff2");
    }
    body { font-family: "Open Sans", system-ui, sans-serif; }
  </style>
</head>
```

- Use **`preconnect`** for third-party font hosts (e.g., Google Fonts).

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
```

- Be cautious with `<link rel="preload">` for fonts — it can compete with other resources and bypass `unicode-range`. Prefer inlining as the root fix.

### 2. Font Delivery Best Practices

#### Recommended Format
- **Use WOFF2 only** (best compression + widest support).  
  Forget WOFF, TTF, EOT, etc., unless supporting very old browsers.

#### Subsetting (Critical for Performance)
- Remove unused glyphs/characters to drastically reduce file size.
- Use **`unicode-range`** in `@font-face` to load only needed characters.

```css
@font-face {
  font-family: "Open Sans";
  src: url("/fonts/OpenSans-Regular.woff2") format("woff2");
  unicode-range: U+0000-00FF;   /* Latin only */
}
```

- Tools: subfont, glyphhanger, or provider options (e.g., Google Fonts `text=` parameter).
- Especially important for CJK or large glyph sets.

#### Reduce Number of Fonts
- Prefer **system fonts**: `font-family: system-ui, sans-serif;`
- Use **variable fonts** instead of multiple static files (one file for all weights/styles via axes like `wght`).
- Self-host fonts only if you have a good CDN + HTTP/2/3 and proper caching. Otherwise, well-optimized third-party may still win.

### 3. Font Rendering Best Practices (`font-display`)

`font-display` controls what happens while the font loads and directly impacts **CLS** (layout shifts) and text visibility.

| Value       | Block Period | Swap Period     | Best For                              | Effect on Performance |
|-------------|--------------|-----------------|---------------------------------------|-----------------------|
| `auto`      | Browser default | Varies         | Default (avoid)                       | Unpredictable        |
| `block`     | ~2–3s        | Infinite       | Must-use branding fonts               | Delays text (hurts FCP/LCP) |
| **`swap`**  | 0ms          | Infinite       | **Most common** — show text fast      | Possible CLS if sizes differ |
| `fallback`  | 100ms        | 3s             | Balanced                              | Good compromise      |
| **`optional`** | 100ms     | None           | **Best for performance** (body text)  | No CLS, font may skip on slow networks |

**Recommendations**:
- **`font-display: swap`** for branding/heading fonts (with early loading to minimize shift).
- **`font-display: optional`** for body text (prioritizes speed, no layout shift).
- Combine strategies: different values for different font roles.

```css
@font-face {
  font-family: "Roboto";
  src: url("/fonts/roboto.woff2") format("woff2");
  font-display: swap;     /* or optional */
}
```

#### Reduce Layout Shifts (CLS)
- Match fallback font metrics to web font using `size-adjust`, `ascent-override`, etc. (in `@font-face`).
- Replace **icon fonts** with **SVGs** (icon fonts often cause shifts and accessibility issues).

### Quick Performance Impact Summary
- **FCP / LCP**: Delayed if fonts block text rendering.
- **CLS**: Caused by font swap with different glyph sizes.
- Goal: Show text immediately (swap/optional) while loading custom fonts early.

### Overall Best Practices Checklist
- Inline critical `@font-face` declarations.
- Use **WOFF2 only** + aggressive **subsetting** + `unicode-range`.
- Prefer **variable fonts** or **system-ui** to minimize requests.
- Always set **`font-display`** (swap or optional).
- Preconnect to third-party hosts.
- Test on slow networks and mobile.
- Avoid icon fonts; use SVGs instead.
- Measure impact on Core Web Vitals.

### Quick Copy-Paste Starter
```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/Inter-Variable.woff2") format("woff2");
  font-weight: 400 700;
  font-display: swap;
  unicode-range: U+0000-00FF;
}

body {
  font-family: "Inter", system-ui, sans-serif;
}
```
