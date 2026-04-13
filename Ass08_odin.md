
### Why Do We Need This?
Browsers apply **different default styles** (user agent styles) to HTML elements.  
Examples:
- `<button>` padding varies (Chrome vs Firefox)
- Margins on headings/paragraphs differ
- Some elements have borders, others don't

A **reset/normalize/reboot** creates a **consistent baseline** so your custom styles behave predictably.

### Evolution of CSS Base Styles

| Type                  | Year / Example                  | Philosophy                          | Approach |
|-----------------------|---------------------------------|-------------------------------------|----------|
| **Early Reset**       | 2004 – Tantek Çelik’s undohtml.css | Strip everything                    | Undo browser defaults |
| **Classic Reset**     | 2007 – Eric Meyer’s Reset       | Aggressive zeroing                  | `margin:0; padding:0; border:0;` on almost everything |
| **HTML5 Reset**       | ~2010 – Richard Clark           | Update for new elements             | Add `display:block` for `<article>`, `<section>`, etc. |
| **Minimal Reset**     | Simple universal                | Quick & dirty                       | `* { margin:0; padding:0; }` |
| **Normalize.css**     | 2012+ (v7 still popular)        | Fix inconsistencies, preserve useful defaults | Targeted fixes only (not a full reset) |
| **Reboot**            | Bootstrap 4 (2015+)             | Opinionated baseline on top of Normalize | Element selectors for sensible defaults |
| **Modern Opinionated** | sanitize.css, modern-normalize, Josh Comeau’s reset | Add helpful defaults (e.g. `box-sizing`) | Balanced & project-friendly |

### Key Differences

- **Traditional Reset** (Meyer style)  
  → Wipes **everything** to zero.  
  → Very predictable but removes useful browser defaults (e.g. heading sizes, list styles).  
  → Can feel too aggressive.

- **Normalize.css**  
  → “A modern, HTML5-ready alternative to CSS resets”  
  → Fixes real cross-browser differences while **preserving** consistent & useful styles.  
  → Well-documented with comments explaining each rule.  
  → Easier to override later.

- **Bootstrap Reboot**  
  → Built **on top of** Normalize.css  
  → Adds “somewhat opinionated” styles using **element selectors** only  
  → Keeps component styles (like `.table`, `.btn`) separate  
  → Goal: “elegant, consistent, and simple baseline”

### Popular Code Examples

**1. Eric Meyer’s Classic Reset (partial)**
```css
html, body, div, span, h1, h2, h3, h4, h5, h6, p, 
blockquote, pre, a, img, ol, ul, li, table, th, td {
  margin: 0;
  padding: 0;
  border: 0;
  font-size: 100%;
  font: inherit;
  vertical-align: baseline;
}
```

**2. Minimal Reset**
```css
* {
  margin: 0;
  padding: 0;
}
```

**3. Normalize.css Example (targeted fix)**
```css
abbr[title] {
  border-bottom: none;           /* 1 */
  text-decoration: underline dotted;
}
```

**4. Bootstrap Reboot – Tables Example**
```css
table {
  border-collapse: collapse;   /* Prevent double borders */
}

caption {
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
  color: #6c757d;
  text-align: left;
  caption-side: bottom;
}

th {
  text-align: inherit;
}
```

**5. Common Modern Addition (Box-Sizing)**
```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

### Common Opinionated Defaults (Modern Trend)
Many modern base styles now include:
- `box-sizing: border-box`
- Sensible `font-family` and `line-height` on `html`/`body`
- `margin: 0` on common elements
- Removal of text shadows on selections
- Helpful utilities (clearfix, alignment helpers)

### Quick Tips & Recommendations
- **For most projects today**: Start with **Normalize.css** (or `modern-normalize`) — it’s the least intrusive.
- **Using Bootstrap**: Just use **Reboot** — it’s already included.
- **Custom projects**: Consider a lightweight opinionated reset (sanitize.css, Josh Comeau’s custom reset, or your own).
- Use **Browserslist** + PostCSS to automatically drop old browser fixes.
- Resets are **opinionated** by nature — choose one that matches your design philosophy.
- In 2026, many developers use very minimal or no reset because evergreen browsers are quite consistent.

### Final Thought from the Article
> “We’ve seen lots of different takes on CSS resets… so it’s fair to say CSS resets can take an opinionated stance.”

