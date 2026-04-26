
### Core Focus of the Article
The post discusses the practical differences between **px**, **em**, and **rem** — the three most commonly debated units for fonts, spacing, and layout.  
It does **not** cover viewport units (`vw`/`vh`), `ch`, `ex`, percentages, or others in depth.

### 1. Absolute Units

| Unit | What it means                          | Relative to                  | Pros                                      | Cons                                           | Recommended For                  |
|------|----------------------------------------|------------------------------|-------------------------------------------|------------------------------------------------|----------------------------------|
| **px** | CSS Pixel (≈ 1/96th of an inch)       | Device pixels + browser zoom | Predictable, stable spacing, intuitive   | Does **not** scale with user font-size preference (accessibility issue) | Margins, padding, borders, widths, heights |

**Author’s Tip**: `px` is great for maintaining consistent whitespace even when text size changes.

### 2. Relative Font Units

| Unit | What it means                                      | Relative to                          | Pros                                      | Cons                                              | Recommended For                     |
|------|----------------------------------------------------|--------------------------------------|-------------------------------------------|---------------------------------------------------|-------------------------------------|
| **em**  | 1em = current element’s font-size                 | **Parent element’s** font-size      | Scales with parent                       | Compounding effect (nested elements become unpredictable) | Rarely recommended (can cause bugs) |
| **rem** | 1rem = root font-size                             | **<html>** (root) font-size         | Consistent everywhere, scales with user browser font settings | Whitespace also scales (can cause layout shifts) | **Font sizes** (strongly recommended) |

#### em vs rem – Key Difference
- **em**: Parent-relative → easy to create unexpected sizing in nested components.
- **rem**: Root-relative → predictable and consistent across the entire page.

**Author’s strong advice**: Avoid `em` in most cases. It’s more trouble than it’s worth.

### Author’s Recommended Best Practice (2021)
- **Font sizes** → Use **`rem`**  
  (Respects user’s browser font-size preference → better accessibility)
- **Everything else** (margin, padding, width, height, borders, etc.) → Use **`px`**  
  (Keeps spacing stable and prevents unwanted whitespace inflation)

**Example Pattern**:
```css
html {
  font-size: 16px;     /* base */
}

h1 {
  font-size: 2.25rem;  /* = 36px at base */
}

.card {
  padding: 24px;       /* fixed with px */
  margin-bottom: 16px;
  font-size: 1rem;     /* or 1.125rem etc. */
}
```

### Accessibility & Browser Zoom
- **rem** scales when users change default font size in browser settings.
- **`px`** does **not** scale with font-size settings, but **does** scale nicely with browser zoom (Ctrl/Cmd + scroll or pinch).
- Modern browsers handle zoom very well (it behaves like switching to a smaller viewport).

**Author Quote**:  
> "For the most part, it doesn’t matter what you use, but I personally prefer using rem for font-sizes and px for pretty much everything else."

### Visual Comparison (from the article)
- Card using `rem` for padding + margin → everything scales together (feels like a clean zoom).
- Card using `px` for padding + margin → text grows but spacing stays fixed (more stable layout).

**Recommendation**: Choose based on whether you want whitespace to grow with text or stay consistent.

### Quick Takeaways
- **rem** = Best for typography and accessibility.
- **px** = Best for layout spacing and predictability.
- **em** = Usually avoid (unless you have a very specific proportional need).
- Always test your layout when users increase font size.
- Make your overall design flexible/responsive.

This article is intentionally focused and opinionated — a practical guide rather than a full reference of all CSS units.

If you want to combine this with the previous **MDN Values & Units** cheat sheet (which covers `vw`, `vh`, `ch`, `clamp()`, `calc()`, etc.), just let me know and I can merge them into one bigger reference!
