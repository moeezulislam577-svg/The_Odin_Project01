

### Why Use Normalize or Reset?
Browsers apply **default user-agent styles** that vary slightly across browsers and devices. These cause:
- Inconsistent fonts, margins, padding, and form controls
- Undesirable behaviors (e.g., iOS text zoom)
- Layout "whack-a-mole" with margins on headings/paragraphs
- `box-sizing: content-box` (makes sizing unpredictable)

A **normalize** or **reset** creates a consistent starting point before adding your custom styles.

### Normalize vs Reset vs Hybrid

| Approach       | Philosophy                                      | Pros                                      | Cons                                      | Best For |
|----------------|-------------------------------------------------|-------------------------------------------|-------------------------------------------|----------|
| **Normalize**  | Fix inconsistencies while preserving useful defaults | Maintains legibility & accessibility; minimal changes; predictable cross-browser | Still requires overriding some defaults (e.g., margins) | Projects that want to keep some browser defaults |
| **Reset**      | Nuclear option: strip almost everything to zero | Complete control; no surprises; pure additive CSS | Pages become illegible; heavy restyling needed; can hurt accessibility if forgotten | Full design systems or when you want a blank canvas |
| **Hybrid**     | Combine normalize fixes + reset elements + opinionated modern defaults | Best of both worlds; adds useful rules like `border-box` | Slightly opinionated | Most modern projects (recommended) |

### Popular Tools
- **modern-normalize** (recommended by Matt) — Modern, concise version of normalize.css with bug fixes and useful defaults.
- **Eric Meyer’s Reset** — Classic aggressive reset.
- **Tailwind Preflight** — Popular hybrid (normalize + reset + opinionated defaults).

### Matt’s Recommended Modern Approach (2023+)
Start with **`modern-normalize`** + a **lightweight custom reset**.

**Full Example Code** (copy-paste ready):

```css
/* 1. Import modern-normalize (via npm or CDN) */
@import "modern-normalize";

/* 2. Lightweight Reset + Opinionated Defaults */

:root {
  line-height: 1.5;                    /* WCAG-friendly */
}

h1, h2, h3, h4, h5, figure, p, ol, ul {
  margin: 0;                           /* Remove default margins */
}

ol[role="list"], ul[role="list"] {
  list-style: none;
  padding-inline: 0;                   /* Avoid Safari VoiceOver issues */
}

h1, h2, h3, h4, h5 {
  font-size: inherit;                  /* Allow full control over typography */
  font-weight: inherit;
}

img {
  display: block;                      /* Better layout behavior */
  max-inline-size: 100%;               /* Responsive images */
}

/* Optional: Global box-sizing (already in modern-normalize) */
*, *::before, *::after {
  box-sizing: border-box;
}
```

**What modern-normalize provides**:
- Fixes cross-browser inconsistencies
- Disables unwanted iOS text zoom (`-webkit-text-size-adjust`)
- Uses modern `system-ui` font stack
- Makes form elements inherit font styles
- Removes `<body>` margin
- Applies `box-sizing: border-box` globally

### Selective Undo (When You Need Browser Defaults Back)
For long-form content (e.g., blog articles) where you want headings to behave normally:

```css
.article :where(h1, h2, h3, h4, h5) {
  all: revert;     /* Restores original browser defaults */
}
```

### Quick Tips & Best Practices
- Decide on your base **early** in the project — adding it later causes refactoring pain.
- Prefer **modern-normalize** over old normalize.css — it's smaller and better maintained.
- Add only the reset rules you actually need — keep it lightweight.
- Use `role="list"` on lists when removing default bullets to preserve screen reader semantics.
- For accessibility: Always set a sensible `line-height` (1.5 is a good default).
- Frameworks like Tailwind already include a strong hybrid (Preflight) — no need to add extra if using them.
- In 2026, browsers are more consistent, but subtle differences and undesirable defaults still exist — a small base stylesheet remains valuable.

### Final Recommendation from the Article
Use **`modern-normalize`** as your foundation for consistency and bug fixes, then layer a **minimal custom reset** for the elements that commonly cause layout fights (headings, paragraphs, lists, images). This hybrid approach gives you predictability without sacrificing too much.

