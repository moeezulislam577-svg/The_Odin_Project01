### Core Concepts
- **Selectors** tell the browser **which elements** to style.
- In the game, type a selector in the input field to highlight the correct wiggling items.
- The right panel shows a brief explanation for each level.

### CSS Selector Cheat Sheet (Organized by Category)

#### 1. Basic Selectors
| Selector          | Syntax          | Selects                                      | Game Level Example |
|-------------------|-----------------|----------------------------------------------|--------------------|
| Type / Element    | `plate`         | All elements of that tag                     | Level 1: `plate`   |
| ID                | `#fancy`        | Element with that id                         | Level 3: `#fancy`  |
| Class             | `.small`        | All elements with that class                 | Level 6: `.small`  |
| Universal         | `*`             | Everything                                   | Level 10: `*`      |

#### 2. Combinators (Relationships)
| Combinator       | Syntax             | Meaning                                              | Game Level Example |
|------------------|--------------------|------------------------------------------------------|--------------------|
| Descendant       | `plate apple`      | Any apple inside a plate (any depth)                 | Level 4            |
| Child            | `plate > apple`    | Direct child apple of plate                          | Level 14           |
| Adjacent Sibling | `plate + apple`    | Apple immediately after a plate                      | Level 12           |
| General Sibling  | `bento ~ pickle`   | All pickles that follow a bento (not necessarily immediate) | Level 13     |

#### 3. Combining Selectors
- **Multiple classes/ID**: `orange.small` (element with both class "orange" and "small")
- **Group**: `plate, bento` (selects plates **or** bentos)
- **With class**: `A.classname`

#### 4. Pseudo-Classes (Structural)
| Pseudo-class              | Syntax                     | Selects                                              |
|---------------------------|----------------------------|------------------------------------------------------|
| `:first-child`            | `orange:first-child`       | First child among siblings                           |
| `:last-child`             | `:last-child`              | Last child                                           |
| `:only-child`             | `:only-child`              | Element that is the only child of its parent         |
| `:nth-child(n)`           | `:nth-child(2)`            | nth child (1-based)                                  |
| `:nth-last-child(n)`      | `:nth-last-child(2)`       | nth child counting from the end                      |
| `:first-of-type`          | `:first-of-type`           | First of its type among siblings                     |
| `:last-of-type`           | `:last-of-type`            | Last of its type                                     |
| `:only-of-type`           | `:only-of-type`            | Only one of its type among siblings                  |
| `:nth-of-type(An+B)`      | `:nth-of-type(2n+1)`       | Every nth of its type (odd/even supported)           |

#### 5. Negation & Empty
| Selector     | Syntax          | Meaning                                      |
|--------------|-----------------|----------------------------------------------|
| `:empty`     | `:empty`        | Elements with no children (including text)   |
| `:not(X)`    | `:not(.small)`  | Everything **except** elements matching X    |

#### 6. Attribute Selectors (Advanced)
| Selector                  | Syntax                        | Meaning |
|---------------------------|-------------------------------|---------|
| Has attribute             | `[title]`                     | Any element with that attribute |
| Attribute + value         | `input[type="text"]`          | Exact value match |
| Starts with               | `[class^="small"]`            | Value begins with |
| Ends with                 | `[class$="small"]`            | Value ends with |
| Contains                  | `[class*="small"]`            | Value contains substring |

### Quick Reference Table (Most Used in Practice)

| Goal                              | Selector Example                  |
|-----------------------------------|-----------------------------------|
| All plates                        | `plate`                           |
| Everything inside a plate         | `plate *`                         |
| Small oranges                     | `orange.small`                    |
| Direct child                      | `plate > apple`                   |
| Next sibling                      | `plate + apple`                   |
| Following siblings                | `bento ~ pickle`                  |
| Second item                       | `:nth-child(2)`                   |
| Odd items                         | `:nth-of-type(2n+1)`              |
| Not small                         | `:not(.small)`                    |
| Has title attribute               | `[title]`                         |

### Best Practices & Tips
- Start simple — the game gives hints on the right.
- Use the shortest correct selector (the game often accepts multiple solutions).
- Understand **specificity** in real projects (ID > Class > Type).
- Combinators are powerful for complex layouts without extra classes.
- Attribute selectors are excellent for forms and data attributes.
- Practice regularly — selectors are fundamental to CSS.

### How to Use the Game
1. Go to https://flukeout.github.io/
2. Read the instruction at the top.
3. Type your selector in the box and press Enter.
4. Use the level picker (type a number) to jump around.
5. If stuck, the right panel explains the concept.

This game covers almost every common CSS selector in a memorable way. Mastering it will make you much faster at writing efficient CSS.
