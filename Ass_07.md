
### Basic Table Structure (Recommended Semantic Order)

```html
<table>
  <caption>Table Title or Summary</caption>   <!-- Strongly recommended for accessibility -->
  
  <colgroup>
    <col span="2">
    <col>
  </colgroup>
  
  <thead>
    <tr>
      <th scope="col">Header 1</th>
      <th scope="col">Header 2</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>Data cell</td>
      <td>Another cell</td>
    </tr>
  </tbody>
  
  <tfoot>
    <tr>
      <td colspan="2">Footer / Total</td>
    </tr>
  </tfoot>
</table>
```

**Key Notes**:
- Use `<thead>`, `<tbody>`, and `<tfoot>` for proper grouping.
- In HTML5, `<tfoot>` can come after `<tbody>` (browsers handle rendering/printing correctly).
- If you omit `<tbody>`, browsers imply it automatically.
- `<table>` is **block-level** and only for **tabular data** — never for page layout.

### Core Table Elements

| Element       | Purpose                                      | Placement Notes |
|---------------|----------------------------------------------|-----------------|
| `<table>`     | Root container                               | Outermost |
| `<caption>`   | Title or description of the table            | First child of `<table>` (highly recommended) |
| `<thead>`     | Header section (column headings)             | Before `<tbody>` |
| `<tbody>`     | Main data rows                               | Implied if missing |
| `<tfoot>`     | Footer rows (e.g., totals, notes)            | Can be after `<tbody>` in HTML5 |
| `<tr>`        | Table row                                    | Inside thead/tbody/tfoot |
| `<th>`        | Header cell (semantic + bold/centered by default) | Use `scope` for accessibility |
| `<td>`        | Data cell                                    | Regular content |
| `<colgroup>`  | Groups columns for styling                   | After `<caption>`, before sections |
| `<col>`       | Styles one or more columns                   | Inside `<colgroup>` (no content) |

### Important Attributes

| Attribute      | Applies to      | Purpose |
|----------------|-----------------|---------|
| `colspan="n"`  | `<th>`, `<td>`  | Spans **n** columns horizontally |
| `rowspan="n"`  | `<th>`, `<td>`  | Spans **n** rows vertically |
| `scope="..."`  | `<th>`          | `col` (default), `row`, `colgroup`, `rowgroup` — critical for screen readers |
| `headers="..."`| `<td>`          | Space-separated IDs of associated `<th>` elements (explicit linking) |

**Deprecated (Avoid – Use CSS instead)**: `border`, `cellpadding`, `cellspacing`, `align`, `valign`, `bgcolor`, `width`, `summary`, etc.

### CSS Styling Essentials

```css
table {
  width: 100%;
  border-collapse: collapse;     /* Preferred: merges borders, cleaner look */
  /* border-spacing: 0.5rem; */  /* Only works with border-collapse: separate */
  table-layout: auto;            /* Default: content-based; use 'fixed' for speed/predictability */
}

th, td {
  padding: 0.75rem 1rem;
  text-align: left;
  border: 1px solid #ccc;
  vertical-align: middle;        /* top | middle | bottom */
}

thead th {
  background-color: #f4f4f4;
  font-weight: bold;
}

/* Zebra striping */
tbody tr:nth-child(odd) {
  background-color: #f9f9f9;
}

/* Hover effects */
tbody tr:hover {
  background-color: #f0f8ff;
}

td:hover {
  background-color: #fffacd;
}
```

**Useful CSS Properties**:
- `table-layout: fixed;` — Faster rendering, widths based on first row or explicit sizes.
- `white-space: nowrap;` — Prevents text wrapping (watch for overflow).
- `caption-side: top | bottom;` — Controls caption position.

### Accessibility Best Practices
- Always include a `<caption>`.
- Use `scope="col"` on column headers and `scope="row"` on row headers.
- For complex tables, combine `scope` with `headers` attribute (ID linking).
- Zebra striping and clear borders improve readability for everyone.
- Avoid using tables for layout (screen readers read left-to-right, top-to-bottom).

### Responsive Tables (The Big Challenge)
Tables don't naturally shrink well on mobile. Common techniques:
- **Stack rows** (turn each row into a block/card using media queries + `display: block`).
- Hide less important columns on small screens.
- Allow horizontal scrolling (wrap table in a container with `overflow-x: auto`).
- Convert to a definition list or cards for very small screens.

**Quick Responsive Hack (De-table the table)**:
```css
@media (max-width: 600px) {
  table, thead, tbody, tfoot, tr, th, td, caption {
    display: block;
  }
  /* Then style as cards with data-label attributes */
}
```

Add `data-label="Column Name"` on `<td>` elements for stacked view.

### Quick Tips & Gotchas
- Spanning cells requires careful math so rows/columns add up correctly.
- Column hover effects usually need a little JavaScript (can't easily target `<col>` with `:hover`).
- For dynamic tables, use JavaScript (`HTMLTableElement` API) or libraries for sorting/searching.
- Emmet shortcut example: `table>tr*5>td*4` (quick 5×4 table).
- In emails, tables are still widely used for layout due to poor CSS support in clients.

