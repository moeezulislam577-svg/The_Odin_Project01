
### 1. Column Grouping – `<colgroup>` & `<col>`

Use these to apply styles or attributes to entire columns without repeating them on every cell.

```html
<table>
  <caption>Monthly Expenses</caption>
  <colgroup>
    <col span="2" style="background-color: #f0f0f0;">   <!-- First two columns -->
    <col style="background-color: #e0f0ff;">            <!-- Third column -->
  </colgroup>
  <thead>
    <tr>
      <th>Item</th>
      <th>Category</th>
      <th>Cost</th>
    </tr>
  </thead>
  ...
</table>
```

**Key Attributes**
- `span="n"` — The `<col>` or `<colgroup>` covers **n** columns.
- `style`, `class`, etc. — Apply directly for column-level styling.

**Placement rule**: `<colgroup>` must come right after `<caption>` (if present) and before `<thead>`, `<tbody>`, or rows.

### 2. Complex Cell Spanning

| Attribute   | Applies to     | Purpose                              | Example |
|-------------|----------------|--------------------------------------|---------|
| `colspan="n"` | `<th>`, `<td>` | Spans **n** columns horizontally    | `<td colspan="3">Total</td>` |
| `rowspan="n"` | `<th>`, `<td>` | Spans **n** rows vertically         | `<th rowspan="2" scope="rowgroup">Pakistan</th>` |

**Tip**: Only use spanning when it makes logical sense for the data. Overuse makes tables harder to read and less accessible.

### 3. Recommended Table Structure

Always use this semantic order for complex tables:

```html
<table>
  <caption>Table title or summary</caption>          <!-- Highly recommended -->
  
  <colgroup> ... </colgroup>                         <!-- Optional column groups -->
  
  <thead>                                            <!-- Header section -->
    <tr>
      <th scope="col">...</th>
      ...
    </tr>
  </thead>
  
  <tbody>                                            <!-- Main data -->
    <tr>
      <td>...</td>
      ...
    </tr>
  </tbody>
  
  <tfoot>                                            <!-- Footer / totals (optional) -->
    <tr>
      <td colspan="4">Grand Total</td>
      <td>PKR 125,000</td>
    </tr>
  </tfoot>
</table>
```

**Why this structure?**
- `<thead>` repeats on print and allows easy CSS targeting.
- `<tbody>` improves performance and styling control.
- `<tfoot>` can appear visually at the bottom but is defined early for printing.

### 4. Accessibility Features (Very Important for Advanced Tables)

| Feature              | How to Use                                      | Benefit for Screen Readers |
|----------------------|-------------------------------------------------|----------------------------|
| `<caption>`          | First child of `<table>`                        | Provides context immediately |
| `scope` on `<th>`    | `scope="col"`, `scope="row"`, `scope="colgroup"`, `scope="rowgroup"` | Associates headers clearly |
| `id` + `headers`     | `id` on headers + `headers="id1 id2"` on cells  | Explicit association (use when `scope` isn't enough) |

**Scope Examples**
- `scope="col"` — Header for the entire column.
- `scope="row"` — Header for the entire row.
- `scope="colgroup"` — Header spanning multiple columns.
- `scope="rowgroup"` — Header spanning multiple rows (e.g., country name over cities).

**Grouped Headers Example**
```html
<thead>
  <tr>
    <th colspan="3" scope="colgroup">Clothing</th>
    <th colspan="2" scope="colgroup">Accessories</th>
  </tr>
  <tr>
    <th scope="col">Shirts</th>
    <th scope="col">Pants</th>
    <th scope="col">Dresses</th>
    <th scope="col">Belts</th>
    <th scope="col">Hats</th>
  </tr>
</thead>
```

### 5. Useful CSS for Advanced Tables

```css
table {
  border-collapse: collapse;     /* Cleaner look */
  width: 100%;
  border: 2px solid #333;
}

th, td {
  border: 1px solid #666;
  padding: 10px 12px;
  text-align: left;
}

thead th {
  background-color: #f4f4f4;
  font-weight: bold;
}

tbody tr:nth-child(even) {
  background-color: #fafafa;     /* Zebra striping */
}

tfoot {
  font-weight: bold;
  background-color: #e8f4ff;
}

caption {
  padding: 10px;
  font-weight: bold;
  caption-side: top;             /* or bottom */
}
```

**Pro Tips**:
- Use `table-layout: fixed;` when you want predictable column widths.
- Combine `<colgroup>` with CSS for column-specific backgrounds.
- Zebra striping and clear borders greatly improve readability.

### Quick Tips & Best Practices
- Tables are **only** for tabular data — never for layout.
- Keep markup as simple as possible.
- Always include a `<caption>` for accessibility.
- Test complex tables with screen readers or browser accessibility tools.
- For very large data tables, consider sorting/filtering with JavaScript.

