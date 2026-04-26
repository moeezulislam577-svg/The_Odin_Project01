### 1. Common Selectors (Quick Review)
| Selector Type     | Syntax              | Description                                      | Example                  |
|-------------------|---------------------|--------------------------------------------------|--------------------------|
| Type / Element    | `h1`                | Selects by tag name                              | `h1 { color: blue; }`    |
| Class             | `.tagline`          | Reusable, selects by class attribute             | `.tagline { font-size: 1.2rem; }` |
| ID                | `#intro`            | Unique, selects by id attribute                  | `#intro { background: #f0f0f0; }` |

### 2. Child Selectors (Combinators)

| Selector              | Syntax               | Description                                              | Example |
|-----------------------|----------------------|----------------------------------------------------------|---------|
| **Descendant**        | `article h2`         | Any `h2` inside `article` (any nesting depth)           | `article h2 { color: red; }` |
| **Direct Child**      | `article > p`        | Only **immediate** children `p` of `article`             | `article > p { margin: 0; }` |

**Key Difference**:
- Descendant (` ` space) — works at any level.
- Direct Child (`>`) — only one level deep.

### 3. Sibling Selectors

| Selector                  | Syntax          | Description                                              | Example |
|---------------------------|-----------------|----------------------------------------------------------|---------|
| **General Sibling**       | `h2 ~ p`        | All `p` that follow an `h2` (same parent, not necessarily immediate) | `h2 ~ p { color: gray; }` |
| **Adjacent Sibling**      | `h2 + p`        | The `p` that **immediately** follows an `h2`            | `h2 + p { margin-top: 0; }` |

**Practical Use Case (Menu Toggle with Checkbox Hack)**:
```css
input:checked ~ nav {
  max-height: 500px;   /* Reveals navigation */
}
```

### 4. Attribute Selectors (CSS3 Enhancements)

| Selector Type                  | Syntax                        | Description                                              | Example |
|--------------------------------|-------------------------------|----------------------------------------------------------|---------|
| **Attribute Present**          | `a[target]`                   | Any `<a>` with `target` attribute                        | `a[target] { color: red; }` |
| **Exact Value**                | `a[href="http://google.com"]` | Exact match of attribute value                           | `a[href="https://example.com"]` |
| **Contains Substring**         | `a[href*="login"]`            | Value contains the string                                | `a[href*="login"]` |
| **Begins With**                | `a[href^="https://"]`         | Value starts with the string                             | `a[href^="https://"] { color: green; }` |
| **Ends With**                  | `a[href$=".pdf"]`             | Value ends with the string                               | `a[href$=".pdf"] { background: url(pdf-icon.png); }` |
| **Spaced Word**                | `a[rel~="tag"]`               | Value contains word separated by spaces                  | `a[rel~="tag"]` |
| **Hyphenated (Prefix)**        | `a[lang|="en"]`               | Value starts with "en" followed by hyphen (e.g., en-US)  | `a[lang|="en"]` |

**Real-World Example (File Type Icons)**:
```css
a[href$=".pdf"]  { background-image: url(pdf-icon.png); }
a[href$=".doc"]  { background-image: url(word-icon.png); }
```

### 5. Key Takeaways & Best Practices
- **Combinators** (` `, `>`, `+`, `~`) allow relational targeting without extra classes or IDs.
- **Attribute selectors** are extremely powerful for styling links, forms, and data attributes.
- Keep selectors as short as possible for better performance and maintainability.
- Understand **specificity** — ID > Class > Type (complex selectors can increase specificity quickly).
- Use sibling selectors creatively (e.g., pure CSS toggles, form styling).
- Combine selectors wisely: `article > h2 + p` or `a[href^="https"][target]` for precision.
- Test in real HTML structure — nesting depth and sibling order matter.

### Quick Copy-Paste Reference
```css
/* Child & Descendant */
article h2 { color: navy; }           /* Any h2 inside article */
article > p { margin: 1rem 0; }       /* Direct paragraphs */

/* Sibling */
h2 + p { font-style: italic; }        /* Immediate next paragraph */
h2 ~ p { color: #666; }               /* All following paragraphs */

/* Attribute */
a[href^="https://"] { color: green; }
a[href$=".pdf"] { padding-left: 20px; background: url(icon-pdf.png) no-repeat left; }
```

