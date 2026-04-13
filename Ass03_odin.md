
### Core Syntax Operators

| Operator       | Meaning                          | Example                          | Expanded Output |
|----------------|----------------------------------|----------------------------------|-----------------|
| `>`            | Child element                    | `nav>ul>li`                      | `<nav><ul><li></li></ul></nav>` |
| `+`            | Sibling element                  | `div+p+bq`                       | `<div></div><p></p><blockquote></blockquote>` |
| `^`            | Climb up (go up one level)       | `div>p>span+em^bq`               | `<div><p><span></span><em></em></p><blockquote></blockquote></div>` |
| `^^`           | Climb up two levels              | `div>p>span+em^^bq`              | `<div><p><span></span><em></em></p></div><blockquote></blockquote>` |
| `()`           | Grouping                         | `div>(header>ul>li*2>a)+footer>p` | Complex nested structure |
| `*`            | Multiplication                   | `ul>li*5`                        | 5 `<li>` items inside `<ul>` |
| `$`            | Numbering (starts at 1)          | `ul>li.item$*5`                  | `item1`, `item2`, ..., `item5` |
| `$@n`          | Numbering starts at `n`          | `li.item$@3*5`                   | Starts from 3 |
| `$@-`          | Numbering in reverse             | `li.item$@-*5`                   | `item5` down to `item1` |
| `{}`           | Text content                     | `a{Click me}`                    | `<a href="">Click me</a>` |
| `[]`           | Attributes                       | `td[rowspan=2 title]`            | `<td rowspan="2" title=""></td>` |

### ID & Class Shorthands

- `#header` → `<div id="header"></div>`
- `.title` → `<div class="title"></div>`
- `form#search.wide` → `<form id="search" class="wide"></form>`
- `p.class1.class2` → `<p class="class1 class2"></p>`

### Implicit Tags

- `.class` → `<div class="class"></div>`
- `ul>.item` → `<ul><li class="item"></li></ul>`
- `table>.row>.col` → `<table><tr class="row"><td class="col"></td></tr></table>`
- `em>.class` → `<em><span class="class"></span></em>`

### Common HTML Abbreviations

- `!` or `html:5` — Full HTML5 boilerplate
- `a` → `<a href=""></a>`
- `a:link` → `<a href="http://"></a>`
- `a:mail` → `<a href="mailto:"></a>`
- `link` → `<link rel="stylesheet" href="">`
- `script` → `<script src=""></script>`
- `img` → `<img src="" alt="">`
- `br`, `hr`, `col` — Self-closing tags
- `lorem` or `lorem10` — Generates placeholder text (10 words by default)

### Useful HTML Examples

- `ul>li*5` — Unordered list with 5 items
- `table>tr*3>td*4` — 3×4 table
- `dl>(dt+dd)*3` — Description list with 3 pairs
- `div#page>(div#header>ul.nav>li*5>a)+div#content+div#footer` — Complete page skeleton

### CSS Abbreviations (Fuzzy Matching)

Emmet uses smart abbreviations for CSS properties:

| Abbreviation     | Expands to                              |
|------------------|-----------------------------------------|
| `w100`           | `width: 100%;`                          |
| `h50p`           | `height: 50%;`                          |
| `m10`            | `margin: 10px;`                         |
| `p1r`            | `padding: 1rem;`                        |
| `bd1s#000`       | `border: 1px solid #000;`               |
| `bgc`            | `background-color:`                     |
| `c`              | `color:`                                |
| `fs`             | `font-size:`                            |
| `ta:c`           | `text-align: center;`                   |
| `d:f`            | `display: flex;`                        |
| `ai:c`           | `align-items: center;`                  |
| `jc:sb`          | `justify-content: space-between;`       |
| `flx`            | `flex:`                                 |
| `pos:a`          | `position: absolute;`                   |
| `ov:h`           | `overflow: hidden;`                     |
| `tac`            | `text-align: center;`                   |
| `-bdrs`          | Adds vendor prefixes: `-webkit-border-radius`, etc. |

**CSS Tips**:
- Use `:` for values, e.g., `m:10` → `margin: 10px;`
- Add `!` for `!important`: `m10!` → `margin: 10px !important;`
- Vendor prefixes with `-` prefix

### Text & Lorem

- `lorem` → Generates dummy paragraph text
- `lorem5` → 5 words
- `p>lorem10` → Paragraph with 10 words of lorem ipsum

### Quick Tips for Maximum Speed

- Combine everything: `ul.nav>li.item$*5>a{Link $}`
- Use parentheses for complex nesting
- Numbering works with classes, IDs, and text
- Emmet works in VS Code, Sublime Text, Atom, and many other editors by default
- For CSS, type the first few letters of the property + value

**Example Power Move**:
`div#container>(header>h1{Logo}+nav>ul>li*5>a{Item $})+(main>(article>h2{Title}+p>lorem)+aside)+footer`

