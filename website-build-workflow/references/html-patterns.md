# HTML patterns

Read this file during Phase 4 architecture planning and Phase 5 build.

## Project structure

```
index.html
css/
  reset.css       — reset only
  tokens.css      — design tokens
  style.css       — all styles
js/
  main.js         — scroll animations, nav, interactions
assets/
  images/         — downloaded Pexels assets
  [favicon file]  — moved here from project root during scaffold
DECISIONS.md
```

## HTML structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[real description]">
  <title>[Business name only]</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="stylesheet" href="css/reset.css">
  <link rel="stylesheet" href="css/tokens.css">
  <link rel="stylesheet" href="css/style.css">

  <!-- Favicon -->
  <!-- SVG: <link rel="icon" type="image/svg+xml" href="assets/[filename]"> -->
  <!-- PNG: <link rel="icon" type="image/png" href="assets/[filename]">
            <link rel="apple-touch-icon" href="assets/[filename]"> -->
  <!-- ICO: <link rel="icon" href="assets/[filename]"> -->
</head>
<body>
  <nav id="nav">...</nav>
  <section id="hero">...</section>
  <section id="[section]">...</section>
  ...
  <footer>...</footer>
  <script src="js/main.js"></script>
</body>
</html>
```

## Scaffold steps

When creating the project structure:
1. Create `assets/images/` and all other folders
2. Move the favicon file from the project root into `assets/`
3. Download all confirmed Pexels assets into `assets/images/` using curl
4. Link favicon in `<head>` using the correct tag for its file format
5. Add `<link rel="apple-touch-icon">` if favicon is PNG or JPG

## Hero image

```html
<section id="hero" class="hero">
  <div class="hero__media">
    <img src="assets/images/hero.jpg" alt="" class="hero__image"
         loading="eager" fetchpriority="high">
    <div class="hero__overlay"></div>
  </div>
  <div class="hero__content">
    <!-- headline, sub, CTA -->
  </div>
</section>
```

```css
.hero { position: relative; height: 100vh; overflow: hidden; }
.hero__media { position: absolute; inset: 0; }
.hero__image { width: 100%; height: 100%; object-fit: cover; }
.hero__content { position: relative; z-index: 2; }
```

## Mobile overflow

Add to `reset.css` — never omit this:

```css
html, body {
  overflow-x: hidden;
}
```

For every section and component ensure:
- No element has a fixed `width` in `px` that could exceed the viewport
- Flex and grid containers wrap correctly at mobile breakpoints
- Images have `max-width: 100%`
- No `white-space: nowrap` on text that should wrap

## Carousel containment pattern

```css
/* Wrapper — clips the overflow to itself */
.carousel-wrapper {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

/* Track — can be as wide as needed */
.carousel-track {
  display: flex;
  width: max-content;
}
```

The track overflows freely because the wrapper clips it. The page never sees it. Never put `overflow-x: auto` on a section or the body — only on the direct parent of scrolling content.

## DECISIONS.md template

```md
# Design decisions — [Client name]

## References
- Primary: [URL] — defines [what]
- Secondary: [URL] — borrowed for [what]

## Photography
| Section | Asset | Photographer | Pexels URL |
|---------|-------|--------------|------------|
| [section] | [title] | [name] | [url] |

## Favicon
- File: [filename] — [why this icon fits the brand]

## Typography
- Display: [Font] — [reason]
- Body: [Font] — [reason]

## Spacing
- Base unit: [value] — [reason]

## Colour
- [role]: [hex] — [reason]

## Motion
- Easing: [curve] — [reason]
- Duration: [value] — [reason]

## Section decisions
[populated as each section is built]

## Polish pass notes
[populated during final pass]
```

## Missing content protocol

If content turns out to be missing mid-build, flag it:

```
─────────────────────────────────
⚠ MISSING CONTENT — [Section name]
─────────────────────────────────
This section requires [what's missing].

A) Skip this section entirely
B) Paste the content now and I'll build it
C) Build with a clearly marked placeholder comment

Which do you prefer?
─────────────────────────────────
```
