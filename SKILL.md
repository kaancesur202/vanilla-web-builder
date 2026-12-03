---
name: vanilla-web-builder
description: Build clean, responsive, multi-file static websites using vanilla HTML, CSS, JavaScript, or TypeScript. Use whenever the user asks to create, design, scaffold, or improve a basic website, landing page, portfolio, or frontend page without a heavy framework.
---
# Vanilla Web Builder

Build production-ready basic websites with separated files, a deliberate plan-first design pass, semantic HTML, SEO metadata, and rock-solid mobile-first responsiveness.

## When to Use

- Creating a landing page, personal portfolio, product showcase, or informational site.
- Scaffolding a frontend project in vanilla HTML, CSS, and JavaScript or TypeScript.
- Refactoring or fixing a basic website that has broken mobile layouts or messy single-file code.

## Steps

### 1. Plan-First Pass (Required Before Code)

Before writing any code, output a compact design brief (5 to 10 lines) covering:

- **Color Palette:** 4 to 6 named hex colors mapped to CSS custom properties (background, surface, primary text, muted text, primary accent, and optional border).
- **Typography:** 1 to 2 clean font families (system stack or Google Fonts) with clear hierarchy for headings and body text.
- **Layout & Sections:** Ordered list of page sections and how they stack on mobile vs. expand on desktop.
- **Interactivity:** Minimal JS or TypeScript behaviors needed (for example, mobile nav toggle, smooth scroll, form validation).

### 2. File Structure

Always separate concerns into dedicated files unless the user explicitly asks for a single file:

- `index.html` - Semantic markup and metadata only.
- `styles.css` - Mobile-first styles, CSS custom properties, and responsive breakpoints.
- `app.js` (or `app.ts` when TypeScript is requested) - Clean, modular client-side behavior loaded with `defer`.

### 3. Semantic HTML and SEO Baseline

Every `index.html` must include:

- Valid `<!DOCTYPE html>` and `<html lang="en">` (or the user's requested language).
- Complete `<head>` metadata: `charset="UTF-8"`, `viewport` (`width=device-width, initial-scale=1.0`), descriptive `<title>`, `<meta name="description">`, and basic Open Graph tags (`og:title`, `og:description`, `og:type`).
- Landmark elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`. Never use `<div>` soup for primary page structure.
- Accessible attributes: meaningful `alt` text on images, `<label>` elements for form inputs, and `aria-label` or `aria-expanded` on interactive toggles.

### 4. Mobile-First Responsive CSS

Write base styles for small screens (320px to 480px) first, then layer desktop enhancements using `min-width` media queries (for example, `48rem` and `64rem`):

- Use `box-sizing: border-box` globally and `max-width: 100%; height: auto;` on all media.
- Prevent horizontal overflow on every viewport. Never use fixed pixel widths that exceed narrow screens.
- Use CSS Grid (`grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr))`) and Flexbox with `flex-wrap: wrap` so layouts adapt without breaking.
- Keep interactive tap targets (buttons, nav links) at least `44px` tall on mobile.
- Use fluid spacing and typography (`clamp()` or relative `rem` units) so headings never clip or wrap awkwardly on small screens.

### 5. Verification Checklist

Before finishing, verify the output against these criteria:

- Are HTML, CSS, and JS/TS cleanly separated into distinct files?
- Does the layout avoid horizontal scrolling at 360px width?
- Is the navigation usable on mobile (collapsed menu or clean wrap)?
- Are `<title>`, `<meta name="description">`, and semantic landmarks present?
- Is all copy realistic and domain-appropriate (no Lorem Ipsum)?

## Gotchas

- **Broken mobile navigation:** Desktop horizontal navbars often overflow on phones. Always include a working mobile menu toggle or a clean wrapping layout.
- **Unconstrained elements:** Long URLs, wide tables, or fixed-width cards cause horizontal scrollbars on mobile. Wrap tables in `overflow-x: auto` containers and use `overflow-wrap: break-word` where needed.
- **TypeScript execution:** If the user requests TypeScript (`app.ts`), include strict types and note the compile command (`tsc app.ts`) or `tsconfig.json` setup since browsers cannot execute `.ts` files directly.
- **Over-engineering:** Keep JavaScript minimal. Use native CSS for hover states, layout shifts, and smooth scrolling before reaching for JS.
