
### Basic Table Structure

```html
<table>
  <tr>
    <td>Cell 1</td>
    <td>Cell 2</td>
  </tr>
  <tr>
    <td>Cell 3</td>
    <td>Cell 4</td>
  </tr>
</table>
```

### Core Table Elements

| Element       | Description                                      | When to Use |
|---------------|--------------------------------------------------|-------------|
| `<table>`     | Root container for the entire table              | Always the outer wrapper |
| `<tr>`        | Table row                                        | Groups cells horizontally |
| `<th>`        | Table header cell (bold + centered by default)   | Column or row headings |
| `<td>`        | Table data cell                                  | Regular content cells |
| `<caption>`   | Title or description for the table               | Right after `<table>` opening tag |
| `<thead>`     | Groups header rows                               | Top section (column headings) |
| `<tbody>`     | Groups main data rows                            | Body/content of the table |
| `<tfoot>`     | Groups footer rows (e.g., totals, notes)         | Bottom section |
| `<colgroup>`  | Groups columns for styling                       | Inside `<table>`, before or after `<caption>` |
| `<col>`       | Represents one or more columns                   | Inside `<colgroup>` for column-level styles |

### Most Useful Attributes

| Attribute     | Applied to          | Purpose |
|---------------|---------------------|---------|
| `colspan="n"` | `<th>`, `<td>`      | Cell spans **n** columns horizontally |
| `rowspan="n"` | `<th>`, `<td>`      | Cell spans **n** rows vertically |
| `scope="col"` | `<th>`              | Header applies to the entire column (accessibility) |
| `scope="row"` | `<th>`              | Header applies to the entire row |
| `scope="rowgroup"` / `colgroup` | `<th>` | For grouped headers |
| `span="n"`    | `<col>`             | `<col>` element affects **n** columns |

**Deprecated / Avoid** (use CSS instead):
- `border`, `cellpadding`, `cellspacing`, `align`, `valign`

### Common Patterns & Examples

#### 1. Simple Table with Headers
```html
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
    <th>City</th>
  </tr>
  <tr>
    <td>Alice</td>
    <td>30</td>
    <td>Islamabad</td>
  </tr>
  <tr>
    <td>Bob</td>
    <td>25</td>
    <td>Lahore</td>
  </tr>
</table>
```

#### 2. Table with Caption, thead, tbody, and tfoot
```html
<table>
  <caption>Monthly Sales Report</caption>
  <thead>
    <tr>
      <th scope="col">Month</th>
      <th scope="col">Revenue</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">January</th>
      <td>PKR 45,000</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td>PKR 45,000</td>
    </tr>
  </tfoot>
</table>
```

#### 3. Spanning Cells (colspan + rowspan)
```html
<table>
  <tr>
    <th colspan="2">Animals</th>
  </tr>
  <tr>
    <th rowspan="2">Horse</th>
    <td>Mare</td>
  </tr>
  <tr>
    <td>Stallion</td>
  </tr>
</table>
```

### Minimal Recommended CSS (for readability)
```css
table {
  border-collapse: collapse;   /* Removes double borders */
  border: 2px solid #333;
  width: 100%;
}

th, td {
  border: 1px solid #666;
  padding: 8px 12px;
  text-align: left;
}

th {
  background-color: #f4f4f4;
}
```

### Accessibility Best Practices
- Always add a `<caption>` (or `aria-label` if caption isn't suitable).
- Use `<th>` with `scope="col"` or `scope="row"` for proper header association.
- Never use tables for page layout — only for **tabular data**.
- Screen readers rely on proper structure (`thead`/`tbody`, `scope`, `caption`) to navigate tables logically.

### Quick Tips
- Tables are semantic — use them only when data has clear row/column relationships.
- For complex tables, combine `rowspan` + `colspan` with `scope` attributes.
- Style entirely with CSS — modern tables look clean and responsive when properly styled.
- Test with screen readers or browser dev tools (accessibility tree) for complex tables.

