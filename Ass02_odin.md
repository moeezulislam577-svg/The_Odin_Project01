### Basics

**CSS Syntax**
```css
selector {
  property: value;
  property2: value2;
}
```

**Ways to Add CSS**

- **External CSS**:
  ```html
  <link rel="stylesheet" type="text/css" href="style.css">
  ```

- **Internal CSS** (in `<head>`):
  ```html
  <style type="text/css">
    div { color: #444; }
  </style>
  ```

- **Inline CSS**:
  ```html
  <tag style="property: value;">Content</tag>
  ```

**Box Model** (from outside to inside):
- `margin`
- `border`
- `padding`
- `content`

**Common Hack: Clearfix**
```css
.clearfix::after {
  content: " ";
  display: block;
  clear: both;
}
```

### Selectors

| Selector                  | Description                                      |
|---------------------------|--------------------------------------------------|
| `*`                       | All elements                                     |
| `div`                     | All `<div>` elements                             |
| `div, p`                  | All divs and paragraphs                          |
| `div p`                   | Paragraphs inside divs (descendant)              |
| `div > p`                 | Direct child paragraphs                          |
| `div + p`                 | Paragraph immediately after div (adjacent)       |
| `div ~ p`                 | All paragraphs preceded by div                   |
| `.classname`              | Elements with class `classname`                  |
| `#idname`                 | Element with ID `idname`                         |
| `div.classname`           | Divs with specific class                         |
| `div#idname`              | Div with specific ID                             |

**Attribute Selectors**
- `a[target]` — links with `target` attribute
- `a[target="_blank"]` — links opening in new tab
- `[title~="chair"]` — title contains word "chair"
- `[class^="chair"]` — class starts with "chair"
- `[class*="chair"]` — class contains "chair"
- `[class$="chair"]` — class ends with "chair"

**Pseudo-classes & Pseudo-elements** (most common)
- `a:link`, `a:visited`, `a:hover`, `a:active`
- `::before`, `::after` (with `content`)
- `:hover`, `:focus`, `:active`
- `:first-child`, `:last-child`, `:nth-child(n)`
- `:first-of-type`, `:last-of-type`, `:nth-of-type(n)`
- `:not(selector)`
- `:root`, `::selection`, `:target`

### Most Common Properties

#### Layout & Positioning
- `display`: `block` | `inline` | `inline-block` | `flex` | `grid` | `none`
- `position`: `static` | `relative` | `absolute` | `fixed` | `sticky`
- `top` / `right` / `bottom` / `left`
- `float`: `left` | `right` | `none`
- `clear`: `left` | `right` | `both`
- `z-index`
- `overflow`: `visible` | `hidden` | `scroll` | `auto`

#### Flexbox (very common)
- `display: flex`
- `flex-direction`: `row` | `column`
- `justify-content`: `flex-start` | `center` | `space-between` etc.
- `align-items`: `stretch` | `center` | `flex-start`
- `align-content`
- `flex-wrap`
- `flex`: `1` (shorthand for grow/shrink/basis)

#### Box Model
- `margin` / `margin-top` / `margin-right` etc.
- `padding` / `padding-top` etc.
- `border`: `1px solid #000`
- `border-radius`: `10px` | `50%`
- `box-shadow`: `0 0 10px rgba(0,0,0,0.5)`
- `box-sizing`: `content-box` | `border-box` (recommended: `border-box`)

#### Background
- `background-color`
- `background-image: url("image.jpg")`
- `background-size`: `cover` | `contain`
- `background-position`
- `background-repeat`: `no-repeat`
- `background`: shorthand for all background properties

#### Text & Font
- `color`
- `font-family`
- `font-size`
- `font-weight`: `normal` | `bold` | `700`
- `font-style`: `italic`
- `line-height`
- `text-align`: `left` | `center` | `right` | `justify`
- `text-decoration`: `none` | `underline`
- `text-transform`: `uppercase` | `lowercase`
- `letter-spacing`
- `white-space`

#### Animation & Transition
- `transition: all 0.3s ease`
- `animation-name`
- `animation-duration`
- `animation-timing-function`
- `@keyframes name { from {} to {} }`

#### Other Useful Properties
- `width` / `height` / `min-width` / `max-width`
- `opacity`: `0` to `1`
- `cursor`: `pointer` | `default`
- `visibility`: `hidden` | `visible`
- `filter`: `blur(5px)` | `grayscale(100%)` etc.

### Quick Tips
- Always use **relative units** when possible (`rem`, `em`, `%`, `vh`/`vw`).
- Prefer **Flexbox** and **Grid** over floats for modern layouts.
- Use `border-box` globally for easier sizing:
  ```css
  *, *::before, *::after { box-sizing: border-box; }
  ```
