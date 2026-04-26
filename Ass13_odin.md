
### Why Use Web Fonts?
- Go beyond **web-safe fonts** (limited system fonts like Arial, Georgia).
- Achieve **consistent branding** and better typography across all devices.
- Download custom fonts from the web using `@font-face`.
- **Trade-offs**: Licensing required (free/paid, sometimes attribution), larger page weight, loading delays.

### 1. The `@font-face` Rule (Core Syntax)
```css
@font-face {
  font-family: "MyCustomFont";           /* Name you will use later */
  src: url("fonts/myfont.woff2") format("woff2"),
       url("fonts/myfont.woff") format("woff");  /* Fallbacks */
  font-weight: normal;                   /* or bold, 400, 700, etc. */
  font-style: normal;                    /* or italic */
  font-display: swap;                    /* Performance critical! */
}
```

**Apply it**:
```css
body {
  font-family: "MyCustomFont", Arial, sans-serif;   /* Font stack with fallbacks */
}
```

### 2. Key `@font-face` Descriptors

| Descriptor              | Purpose                                      | Common Values                          |
|-------------------------|----------------------------------------------|----------------------------------------|
| `font-family`           | Name to reference the font                   | Any string (e.g., "Roboto")            |
| `src`                   | Font file location + format                  | `url(...) format("woff2")`             |
| `font-weight`           | Specifies weight for this file               | `normal`, `bold`, `100`–`900`          |
| `font-style`            | Normal or italic                             | `normal`, `italic`                     |
| `font-display`          | Controls loading behavior (FOIT/FOUT)        | `swap` (recommended), `auto`, `fallback`, `optional` |
| `font-stretch`          | Character width                              | `condensed`, `normal`, `expanded`      |
| `unicode-range`         | Load only specific characters (optimization) | `U+0000-00FF` (Latin)                  |
| `font-variation-settings` | Control axes in variable fonts             | `"wght" 700`, `"wdth" 100`             |

### 3. Font Formats & Best Order (from best to worst)

| Format | Extension | Recommendation                  | Notes |
|--------|-----------|---------------------------------|-------|
| WOFF2  | `.woff2`  | **Preferred**                   | Best compression, modern browsers, supports variable fonts |
| WOFF   | `.woff`   | Good fallback                   | Widely supported |
| TTF/OTF| `.ttf`/`.otf` | Legacy                          | Larger files |
| EOT    | `.eot`    | Old IE only                     | Rarely needed now |
| SVG    | `.svg`    | Very limited                    | Almost obsolete |

**Tip**: Always list **WOFF2 first**, then WOFF.

### 4. Performance Best Practices
- **Use `font-display: swap`** — Shows fallback font immediately, then swaps when custom font loads (prevents invisible text).
- **Subset fonts** — Include only needed characters (reduces file size dramatically).
- Use **`unicode-range`** to load font only for specific languages/characters.
- Prefer **variable fonts** (one file for many weights/styles).
- Host fonts on your own server or use reliable CDNs.
- Test with tools like **Font Squirrel Webfont Generator** or **Transfonter**.

### 5. Variable Fonts
- Single file containing **multiple variations** (weight, width, slant, etc.).
- Much smaller and more flexible than separate files for each weight.
- Example:
```css
@font-face {
  font-family: "VariableFont";
  src: url("variable.woff2") format("woff2");
  font-weight: 100 900;        /* Range supported */
  font-style: normal;
}
```

Then use:
```css
h1 { font-variation-settings: "wght" 700; }
```

### 6. Easy Option: Online Services (Google Fonts, Adobe Fonts)
```html
<!-- In <head> -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
```

```css
body {
  font-family: 'Roboto', sans-serif;
}
```

**Advantages**: No manual `@font-face`, automatic optimization, easy weights/styles.

### 7. Common Pitfalls & Tips
- **Licensing** — Always check if the font is free for web use.
- **File paths** — Make sure `url()` paths are correct relative to your CSS file.
- **Font stack** — Always provide fallbacks: `"MyFont", system-font, sans-serif`.
- **FOIT (Flash of Invisible Text)** — Avoid by using `font-display: swap`.
- Large fonts slow down pages → optimize aggressively.
- Test on real devices and browsers (especially mobile).

### Quick Copy-Paste Starter
```css
/* Basic web font declaration */
@font-face {
  font-family: "Inter";
  src: url("fonts/Inter.woff2") format("woff2");
  font-weight: 400 700;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "Inter", system-ui, sans-serif;
}
```

This MDN guide is practical and beginner-friendly, with a strong focus on real-world setup using `@font-face` and performance considerations.

**How it connects to previous cheat sheets**:
- Use with **MDN Values & Units** (lengths, colors for text).
- Pair with **Cody Loyd’s rem/px** (set base `font-size` in rem).
