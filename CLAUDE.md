# CLAUDE.md – Portfolio Codebase Guide

## Project overview

Ioana Petrescu's QA Engineer portfolio — a single-page static website hosted on GitHub Pages.  
Live: <https://ioanadaria.github.io/Portfolio/>

**Stack:** HTML5 · CSS3 · Vanilla JavaScript (ES2019+) · No build tools · No dependencies

---

## Repository layout

```
Portfolio/
├── index.html               # Entire site (one file, ~310 lines)
├── style.css                # All styles (~860 lines)
├── script.js                # All interactivity (~147 lines)
├── favicon.ico              # Site icon
├── ioana-petrescu-cv.pdf    # Downloadable CV (linked from hero)
└── README.md
```

There is no `src/` directory, no `node_modules/`, no build output folder, and no package manager.

---

## Running locally

No install step. Three equivalent options:

```bash
# Option 1 — npx (requires Node)
npx serve .

# Option 2 — Python 3
python3 -m http.server

# Option 3 — VS Code Live Server extension
# Right-click index.html → "Open with Live Server"
```

Open <http://localhost:3000> (npx serve) or <http://localhost:8000> (Python).  
Direct `file://` opening works too but may block Google Fonts.

---

## Deployment

Every push to `main` triggers an automatic GitHub Pages redeploy — no CI/CD pipeline to configure.  
Do **not** push build artifacts; the repo root is served as-is.

---

## HTML conventions (`index.html`)

### Section markers
Each major block opens with an HTML comment:
```html
<!-- SECTION: Hero -->
<!-- SECTION: Projects / Work -->
<!-- SECTION: About Me -->
<!-- SECTION: Skills / Tools -->
<!-- SECTION: Contact -->
<!-- SECTION: Footer -->
```
Use these when adding or relocating content.

### Page structure
```
<header class="site-header">        ← sticky nav
<main>
  <section id="hero">
  <section id="projects">
  <section id="about">
  <section id="skills">
  <section id="contact">
</main>
<footer class="site-footer">
```

### Accessibility requirements
- Every `<section>` must have `aria-labelledby` pointing to its heading id.
- Navigation `<nav>` must carry `aria-label="Primary"`.
- The mobile hamburger `<button>` must maintain `aria-expanded` (toggled in JS).
- Decorative elements use `aria-hidden="true"`.
- Every interactive element must have a visible focus style (defined in CSS).
- Images (if added) need descriptive `alt` text.

### Adding a project card
Copy an existing `<article class="project-card shadow-soft">` block inside `#projects .projects-grid`.  
Each card must contain:
- `.project-meta` — one or two `<span class="pill pill-soft">` category labels
- `<h3>` — project title
- `<p>` — one-paragraph description
- `<ul class="project-tags" aria-label="Technologies used">` — `<li>` per technology
- `<a class="project-link" target="_blank" rel="noopener noreferrer">` — GitHub link

---

## CSS architecture (`style.css`)

### Design tokens (CSS custom properties)
All values come from `:root` variables — never hard-code magic values.

| Token group | Key variables |
|---|---|
| Colors | `--color-bg-primary`, `--color-text`, `--color-accent` (`#38bdf8` sky blue), `--color-danger` |
| Typography | `--font-sans` (Space Grotesk), `--text-xs` … `--text-4xl` |
| Radius | `--radius-sm/md/lg/pill` |
| Shadows | `--shadow-soft`, `--shadow-strong` |
| Transitions | `--transition-fast` (150ms), `--transition-med` (220ms) |
| Layout | `--layout-max-width: 960px`, `--nav-height: 64px` |

### Section markers
Same `/* SECTION: … */` pattern as HTML:
```css
/* SECTION: Design Tokens */
/* SECTION: Base */
/* SECTION: Layout */
/* SECTION: Header & Nav */
/* SECTION: Hero */
/* SECTION: Buttons */
/* SECTION: Pills & tags */
/* SECTION: Projects */
/* SECTION: About */
/* SECTION: Skills */
/* SECTION: Contact */
/* SECTION: Footer */
/* SECTION: Responsive */
/* SECTION: Motion preferences */
```

### Responsive breakpoints
| Breakpoint | Behaviour change |
|---|---|
| `max-width: 900px` | Projects grid → 2 columns; about grid stacks |
| `max-width: 720px` | Mobile nav activates; hero grid stacks |
| `max-width: 480px` | Projects grid → 1 column; typography scales down |

### Utility classes
- `.container` — centred wrapper, max-width 960 px, horizontal padding
- `.section` — standard vertical padding for content sections
- `.section-alt` — alternate background (`--color-surface-alt`)
- `.shadow-soft` / `.shadow-dramatic` — box-shadow helpers
- `.gradient-mesh` / `.grain` — hero card visual effects
- `.pill` / `.pill-soft` — rounded category tags
- `.btn` / `.btn-primary` / `.btn-ghost` / `.full-width` — button variants

### Motion
A `@media (prefers-reduced-motion: reduce)` block at the end of the file disables all animations and transitions. Any new animation **must** be covered there.

---

## JavaScript conventions (`script.js`)

### Helpers
```js
const select  = (sel, scope = document) => scope.querySelector(sel);
const selectAll = (sel, scope = document) => Array.from(scope.querySelectorAll(sel));
```
Use these instead of raw `querySelector` / `querySelectorAll`.

### Feature sections
```js
// SECTION: Helpers
// SECTION: Smooth scrolling for nav links
// SECTION: Nav highlight on scroll
// SECTION: Mobile nav toggle
// SECTION: Contact form handling (Formspree)
// SECTION: Footer year
```

### Contact form
The Formspree endpoint is at the top of the contact-form section:
```js
const FORMSPREE_ENDPOINT = 'https://formspree.io/f/xpqoqqdk';
```
To replace the form, update only this constant — do not change the fetch logic.

Status messages are written to `#form-helper`:
- Sending: muted text
- Success: `#34d399` (green)
- Error / validation failure: `#f97373` (red, also `--color-danger`)

### Nav highlighting
`highlightNav()` runs on `scroll` and `load`. It marks the nav link `.is-active` based on which section's top edge has been passed (with a 120 px offset). Do not change the offset without testing on mobile.

### Smooth scroll offset
Header height is hard-coded at `70` in the smooth-scroll handler. If `--nav-height` changes from 64 px, update this value too.

---

## Key third-party integrations

| Service | Purpose | Location |
|---|---|---|
| Google Fonts | Space Grotesk typeface | `<head>` preconnect + stylesheet link |
| Formspree | Contact form submissions | `FORMSPREE_ENDPOINT` in `script.js` |
| GitHub Pages | Hosting | Automatic on push to `main` |

---

## Content update guide

### Personal stats (hero)
`index.html` `#hero .hero-stats` — edit the `<dt>` / `<dd>` pairs for years of experience, title count, certifications.

### CV file
Replace `ioana-petrescu-cv.pdf` in the repo root. The `<a href="ioana-petrescu-cv.pdf" download>` link in the hero requires no changes unless the filename changes.

### About text
Plain `<p>` blocks inside `#about .about-grid > div`. Keep them concise — two paragraphs max.

### Highlight cards (About section)
`.highlight-card` — unordered lists. Add or remove `<li>` items directly.

### Skills columns
Three `.skills-column` divs inside `#skills .skills-grid`. Each has an `<h3>` and a `<ul>`. Edit items in-place.

### Social links (Contact section)
`#contact .contact-meta` — update the `href` attributes on the LinkedIn / GitHub anchors.

---

## What NOT to do

- Do not add a build system, bundler, or package manager unless content complexity genuinely requires it.
- Do not inline `<style>` or `<script>` blocks in `index.html` — keep styles in `style.css` and logic in `script.js`.
- Do not hard-code colour hex values in new CSS rules — always use the design-token variables.
- Do not break the `prefers-reduced-motion` coverage when adding animations.
- Do not push directly to `main` without testing in a browser first — it deploys immediately.
