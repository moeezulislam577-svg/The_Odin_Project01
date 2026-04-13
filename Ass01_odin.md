
### Main root
- **`<html>`** — Root (top-level) element of an HTML document. All other elements are descendants.

### Document metadata
- **`<base>`** — Specifies the base URL for all relative URLs in the document (only one allowed).
- **`<head>`** — Contains machine-readable metadata (title, scripts, styles, etc.).
- **`<link>`** — Defines relationships with external resources (e.g., CSS, favicons).
- **`<meta>`** — Represents metadata not covered by other elements (charset, viewport, etc.).
- **`<style>`** — Contains CSS style rules for the document.
- **`<title>`** — Defines the document title (shown in browser tab).

### Sectioning root
- **`<body>`** — Represents the visible content of the document (only one per page).

### Content sectioning
- **`<address>`** — Contact information for a person/organization.
- **`<article>`** — Self-contained, independently distributable content (e.g., blog post).
- **`<aside>`** — Content tangentially related to the main content (e.g., sidebar).
- **`<footer>`** — Footer for its sectioning ancestor (copyright, links, etc.).
- **`<header>`** — Introductory content or navigational aids.
- **`<h1>` to `<h6>`** — Section headings (h1 highest importance, h6 lowest).
- **`<hgroup>`** — Groups a heading with secondary content (subheadings/taglines).
- **`<main>`** — Dominant/central content of the document.
- **`<nav>`** — Navigation links section.
- **`<section>`** — Generic standalone section (should usually have a heading).
- **`<search>`** — Container for search or filtering controls.

### Text content
- **`<blockquote>`** — Extended quotation (often indented).
- **`<dd>`** — Description/value in a description list (`<dl>`).
- **`<div>`** — Generic flow content container (no semantic meaning).
- **`<dl>`** — Description list (pairs of `<dt>` + `<dd>`).
- **`<dt>`** — Term/name in a description list.
- **`<figcaption>`** — Caption for a `<figure>`.
- **`<figure>`** — Self-contained content (image, code, etc.) with optional caption.
- **`<hr>`** — Thematic break (e.g., scene change).
- **`<li>`** — List item (inside `<ul>`, `<ol>`, or `<menu>`).
- **`<menu>`** — Semantic unordered list of items (treated like `<ul>` by browsers).
- **`<ol>`** — Ordered (numbered) list.
- **`<p>`** — Paragraph.
- **`<pre>`** — Preformatted text (preserves whitespace, monospace).
- **`<ul>`** — Unordered (bulleted) list.

### Inline text semantics
- **`<a>`** — Hyperlink (use `href` attribute).
- **`<abbr>`** — Abbreviation or acronym.
- **`<b>`** — Draws attention (bold by default; no extra importance).
- **`<bdi>`** — Bidirectional isolation for text direction.
- **`<bdo>`** — Bidirectional override.
- **`<br>`** — Line break.
- **`<cite>`** — Title of a creative work.
- **`<code>`** — Short fragment of computer code (monospace).
- **`<data>`** — Machine-readable value for content.
- **`<dfn>`** — Defining instance of a term.
- **`<em>`** — Stress emphasis (italic by default).
- **`<i>`** — Idiomatic/technical text (historically italic).
- **`<kbd>`** — Keyboard/user input (monospace).
- **`<mark>`** — Highlighted text for reference.
- **`<q>`** — Short inline quotation.
- **`<rp>`** — Ruby fallback parentheses.
- **`<rt>`** — Ruby text (pronunciation).
- **`<ruby>`** — Ruby annotations (East Asian typography).
- **`<s>`** — Strikethrough (no longer accurate content).
- **`<samp>`** — Sample output from a program.
- **`<small>`** — Small print/side comments.
- **`<span>`** — Generic inline container.
- **`<strong>`** — Strong importance (bold by default).
- **`<sub>`** — Subscript.
- **`<sup>`** — Superscript.
- **`<time>`** — Specific time/date (use `datetime` attribute).
- **`<u>`** — Non-textual annotation (underline by default).
- **`<var>`** — Variable in math/programming.
- **`<wbr>`** — Word break opportunity.

### Image and multimedia
- **`<area>`** — Clickable area in an image map.
- **`<audio>`** — Embeds audio content.
- **`<img>`** — Embeds an image (`src` and `alt` required).
- **`<map>`** — Image map container.
- **`<track>`** — Timed text tracks (subtitles) for media.
- **`<video>`** — Embeds video content.

### Embedded content
- **`<embed>`** — Embeds external content (plugins).
- **`<fencedframe>`** — Privacy-enhanced nested browsing context.
- **`<iframe>`** — Embeds another HTML document.
- **`<object>`** — Embeds external resources (fallback support).
- **`<picture>`** — Container for responsive images with `<source>`.
- **`<source>`** — Media resource for `<picture>`, `<audio>`, or `<video>`.

### SVG and MathML
- **`<svg>`** — Container for inline SVG graphics.
- **`<math>`** — Top-level container for MathML equations.

### Scripting
- **`<canvas>`** — Graphics drawing area (via JavaScript Canvas/WebGL).
- **`<noscript>`** — Content shown when scripting is disabled.
- **`<script>`** — Embeds or references executable code (usually JavaScript).

### Demarcating edits
- **`<del>`** — Deleted text (strikethrough).
- **`<ins>`** — Inserted text (underline).

### Table content
- **`<caption>`** — Table title/caption.
- **`<col>`** — Column properties.
- **`<colgroup>`** — Groups columns.
- **`<table>`** — Tabular data.
- **`<tbody>`** — Table body rows.
- **`<td>`** — Table data cell.
- **`<tfoot>`** — Table footer rows.
- **`<th>`** — Table header cell.
- **`<thead>`** — Table header rows.
- **`<tr>`** — Table row.

### Forms
- **`<button>`** — Clickable button.
- **`<datalist>`** — Provides predefined options for `<input>`.
- **`<fieldset>`** — Groups related form controls.
- **`<form>`** — Form container for user input.
- **`<input>`** — Various input controls (text, checkbox, etc.; type attribute defines it).
- **`<label>`** — Label for a form control.
- **`<legend>`** — Caption for a `<fieldset>`.
- **`<meter>`** — Scalar measurement (gauge).
- **`<optgroup>`** — Groups options in a `<select>`.
- **`<option>`** — Option in a `<select>` or `<datalist>`.
- **`<output>`** — Result of a calculation or user action.
- **`<progress>`** — Progress of a task.
- **`<select>`** — Drop-down or scrolling list.
- **`<textarea>`** — Multi-line text input.

### Interactive elements
- **`<details>`** — Collapsible disclosure widget.
- **`<dialog>`** — Modal/overlay dialog box.
- **`<summary>`** — Summary/caption for a `<details>` element.

### Web Components
- **`<slot>`** — Placeholder in a Web Component.
- **`<template>`** — Client-side template (not rendered until cloned).

**Notes**:
- Most elements support **global attributes** (e.g., `id`, `class`, `style`, `title`, `data-*`, `aria-*`).
- Void/self-closing elements (no closing tag needed): `<area>`, `<base>`, `<br>`, `<col>`, `<embed>`, `<hr>`, `<img>`, `<input>`, `<link>`, `<meta>`, `<source>`, `<track>`, `<wbr>`.
