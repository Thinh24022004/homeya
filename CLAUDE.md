# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Homelengo is a static real-estate HTML template (Themesflat, v1.0.2). There is no
JavaScript framework, no bundler, and no `package.json` — every page is a
hand-authored, self-contained HTML file that includes shared CSS/JS via `<link>`/`<script>`
tags. There is no test suite and no build/lint command to run; "building" this project
means editing HTML/SCSS/JS files directly and compiling SCSS by hand (see below).

## Working with this codebase

- **No npm/build pipeline exists in this repo.** If SCSS needs compiling, use a local
  Sass compiler (e.g. `sass scss/app.scss css/styles.css`) — there is no gulpfile or
  package.json configured to do this automatically. `css/styles.css` (not `scss/app.css`)
  is the file actually linked from the HTML pages, so always compile to that path.
- Pages reference compiled CSS/JS directly by relative path; there's no dev server
  requirement — open an HTML file directly or serve the directory statically.
- Many top-level `.html` files are large (100KB–900KB) because markup, inline SVGs, and
  repeated component blocks are not templated — each page duplicates shared sections
  (header/footer/nav) inline. When changing shared UI (header, footer, sidebar nav), the
  same edit typically must be repeated across every page that includes it — grep for the
  snippet across `*.html` rather than assuming one source of truth.
- The `home-*.html`, `property-details-v*.html`, `sidebar-grid.html`/`sidebar-list.html`,
  and `topmap-grid.html`/`topmap-list.html` files are alternate layout variants of the
  same page type (multiple homepage designs, multiple property-detail/listing layouts).
  Confirm which variant(s) the user actually wants changed — a fix usually needs to be
  applied to more than one variant if they share the affected markup.

## Architecture

- `scss/app.scss` is the SCSS entry point, importing in this order: `abstracts/`
  (variables, mixins) → `_reset.scss` → `component/` (per-component partials: header,
  footer, tabs, slider, button, range-slider, form, nice-select, carousel, avatar,
  off-canvas, hover, preloader) → `_section.scss` → `_dashboard.scss` →
  `_responsive.scss` → `rtl.scss`. Compiles to `css/styles.css`.
- `css/` also vendors third-party CSS as-is (`bootstrap.min.css`, `swiper-bundle.min.css`,
  `animate.css`, `jquery.fancybox.min.css`, `jqueryui.min.css`) — don't hand-edit these.
- `js/` mixes vendored libraries (`jquery.min.js`, `bootstrap.min.js`,
  `swiper-bundle.min.js`, `jquery.fancybox.js`, `jqueryui.min.js`,
  `jquery.nice-select.min.js`, `wow.min.js`, `lazysize.min.js`) with template-authored
  scripts, all using jQuery + IIFE (`(function($) { "use strict"; ... })(jQuery)`) style:
  - `plugin.js` — shared plugin initializers (sliders, nice-select, etc.) used across
    most pages.
  - `main.js` — general page behaviors (menu, header states, misc UI wiring); included
    on nearly every page.
  - `shortcodes.js`, `carousel.js`, `rangle-slider.js`, `countto.js`,
    `animation_heading.js` — feature-specific widgets, included only on pages that use
    them.
  - `map.js`, `marker.js`, `map-contact.js`, `infobox.min.js` — Google Maps integrations
    for property listing maps and the contact page map; property data for map markers is
    hardcoded inline in these files (see `locations` arrays), not loaded from an API.
  - `chart.js`, `chart-init.js` — dashboard chart widgets, only included on
    `dashboard.html`.
  - Each HTML page includes only the subset of these scripts/styles it actually needs —
    when adding a new page based on an existing one, copy its exact `<script>`/`<link>`
    include list rather than assuming a fixed global set.
- `contact/contact-process.php` and `mail/subscribe.php` / `mail/subscribe-mailchimp.php`
  are the only server-side code (plain PHP, using `mail()`/POST field validation, no
  framework). They're form-submission endpoints for the contact form and newsletter
  signup respectively and are otherwise unrelated to the static front-end build.
- `images/`, `fonts/` are static assets referenced by relative path from CSS/HTML.
