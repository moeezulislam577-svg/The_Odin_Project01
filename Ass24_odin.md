This page contains **5 practical tasks** to test your understanding of **basic CSS selectors** (type, class, ID, combinators, pseudo-classes, pseudo-elements, and attribute selectors). You only edit the CSS part — HTML is provided.

### Task 1: Basic Type Selectors
**Goal**:  
- Make all `<h1>` blue.  
- Give `<h2>` a blue background with white text.  
- Make any `<span>` text 200% larger.

**Solution**:
```css
h1 {
  color: blue;
}

h2 {
  background-color: blue;
  color: white;
}

span {
  font-size: 200%;
}
```

### Task 2: ID, Class & Combined Class Selectors
**Goal**:  
- Element with `id="special"` → yellow background.  
- Any element with class `alert` → 2px solid grey border.  
- Element with both `alert` + `stop` → red background.  
- Element with both `alert` + `go` → green background.

**Solution**:
```css
#special {
  background-color: yellow;
}

.alert {
  border: 2px solid grey;
}

.alert.stop {
  background-color: red;
}

.alert.go {
  background-color: green;
}
```

**Tip**: Multiple classes are written without space: `.alert.stop`

### Task 3: Pseudo-classes, Pseudo-elements & Structural Selectors
**Goal**:  
- Links: unvisited = orange, visited = green, remove underline on hover.  
- First paragraph inside `.container` = 150% font-size; its first line = red.  
- Stripe every other table row (`<tr>`) with dark background and white text.

**Solution**:
```css
a:link {
  color: orange;
}

a:visited {
  color: green;
}

a:hover {
  text-decoration: none;
}

.container p:first-child {
  font-size: 150%;
}

.container p:first-child::first-line {
  color: red;
}

tr:nth-child(even) {
  background-color: #333333;
  color: white;
}
```

### Task 4: Adjacent Sibling & Child Combinators
**Goal**:  
- Make any `<p>` that **immediately follows** an `<h2>` red.  
- For direct `<li>` children of `<ul class="list">`: remove bullets and add bottom border.

**Solution**:
```css
h2 + p {
  color: red;
}

ul.list > li {
  list-style: none;
  border-bottom: 1px solid grey;
}
```

**Key Combinators**:
- `h2 + p` → **Adjacent Sibling** (immediately after)
- `ul.list > li` → **Direct Child**

### Task 5: Attribute Selectors
**Goal**:  
- Any `<a>` with a `title` attribute → pink border.  
- Any `<a>` whose `href` contains "contact" → orange border.  
- Any `<a>` whose `href` starts with "https" → green border.

**Solution**:
```css
a[title] {
  border: 2px solid pink;
}

a[href*="contact"] {
  border: 2px solid orange;
}

a[href^="https"] {
  border: 2px solid green;
}
```

**Common Attribute Selectors**:
- `[attr]` → has attribute
- `[attr*="value"]` → contains
- `[attr^="value"]` → starts with
- `[attr$="value"]` → ends with
- `[attr="value"]` → exact match

### Quick Selector Reference (From These Tasks)

| Selector Type              | Syntax                     | Use Case from Tasks                     |
|----------------------------|----------------------------|-----------------------------------------|
| Type                       | `h1`, `p`                  | Task 1                                  |
| ID                         | `#special`                 | Task 2                                  |
| Class                      | `.alert`                   | Task 2                                  |
| Combined classes           | `.alert.stop`              | Task 2                                  |
| Adjacent Sibling           | `h2 + p`                   | Task 4                                  |
| Direct Child               | `ul > li`                  | Task 4                                  |
| Pseudo-class               | `:link`, `:visited`, `:hover` | Task 3                               |
| Structural                 | `:first-child`, `:nth-child(even)` | Task 3                         |
| Pseudo-element             | `::first-line`             | Task 3                                  |
| Attribute                  | `[title]`, `[href*="contact"]` | Task 5                             |

### Learning Objectives
- Master basic selectors (type, class, ID).
- Understand combinators (` `, `>`, `+`).
- Use pseudo-classes and pseudo-elements.
- Work with attribute selectors.
- Combine selectors effectively.

**Pro Tips**:
- Specificity matters: ID > Class > Type.
- Always test your selectors on the exact HTML structure.
- Use the MDN page's live editor to practice.
