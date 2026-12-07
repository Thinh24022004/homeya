---
name: review-pull-request
description: Review a pull request or diff in the Homelengo static HTML template repo. Checks for cross-page duplication drift, un-recompiled SCSS, edits to vendored libraries, missed layout-variant updates, and PHP mail-endpoint issues. Use when the user asks to review a PR, review changes before merging, or review a diff in this repo.
---

# Reviewing a pull request in this repo

This repo (see [CLAUDE.md](../../../CLAUDE.md)) is a static HTML/SCSS/JS template with
no build pipeline and heavy duplication across pages. Generic code review misses the
failure modes that actually matter here. Layer these checks on top of a normal
correctness/security read of the diff.

## 1. Get the diff

- If given a PR number or branch, use `gh pr diff <number>` or `git diff <base>...<branch>`.
- If reviewing local changes, use `git diff` / `git status`.
- If this repo has no git remote configured yet, work from the working-tree diff.

## 2. Cross-page duplication check

Shared UI (header, footer, sidebar nav, mobile menu, off-canvas panels) is inlined into
every page rather than templated. For every changed `.html` file:

- Identify the changed block (e.g. a nav item, footer column, header CTA).
- `grep` for the same or very similar markup across the other `*.html` files at the repo
  root.
- If matches exist in files that were **not** touched by this PR, flag it: the change is
  almost certainly needed there too, and shipping it half-applied will look like a bug
  (inconsistent nav/footer between pages).
- Exception: intentional page-specific content (e.g. page title, breadcrumb text) should
  *not* be flagged.

## 3. Layout-variant parity

These files are parallel variants of the same page type:

- `home-02.html` … `home-07.html` (+ `index.html`)
- `property-details-v1.html` … `property-details-v4.html`
- `sidebar-grid.html` / `sidebar-list.html`
- `topmap-grid.html` / `topmap-list.html`

If a PR changes shared structural markup, a shared component, or a bug fix in one
variant, check whether the same code (and thus same bug) exists in the sibling variants.
Flag if the fix looks partial. Don't flag stylistic/layout differences that are the
whole point of the variant.

## 4. SCSS / CSS build consistency

- The HTML pages link `css/styles.css`, which is the compiled output of
  `scss/app.scss` (not `scss/app.css`, which is a stray, unused artifact).
- If the diff touches any file under `scss/`, confirm `css/styles.css` was also updated
  in the same PR and is consistent with the source change (spot-check a rule or two).
- If `css/styles.css` was hand-edited directly without a corresponding `scss/` change,
  flag it — those edits will be silently lost the next time someone recompiles from
  SCSS.
- `css/styles.css.map` should also move in lockstep with `css/styles.css`; a PR that
  updates one but not the other is suspicious.

## 5. Vendored files should not be hand-edited

Flag any diff touching these unless the PR is explicitly a dependency upgrade:

- `css/bootstrap.min.css`, `css/swiper-bundle.min.css`, `css/animate.css`,
  `css/jquery.fancybox.min.css`, `css/jqueryui.min.css`
- `js/bootstrap.min.js`, `js/jquery.min.js`, `js/swiper-bundle.min.js`,
  `js/jquery.fancybox.js`, `js/jqueryui.min.js`, `js/jquery.nice-select.min.js`,
  `js/wow.min.js`, `js/lazysize.min.js`, `js/infobox.min.js`

A one-line change buried in a minified vendor file is a red flag — either it should be a
proper upstream version bump, or the change belongs in one of the template-authored
files instead (`main.js`, `plugin.js`, `shortcodes.js`, etc.).

## 6. Script/style include list matches page needs

If a PR adds a new page or changes which features a page uses (a map, a chart, a
carousel), verify the `<link>`/`<script>` tags in that page's `<head>`/before `</body>`
match what the page actually needs — e.g. `js/map.js`/`js/marker.js` only for pages with
a map, `js/chart.js`/`js/chart-init.js` only for `dashboard.html`. Missing includes
break the feature silently at runtime (no build-time error); unnecessary includes bloat
the page.

## 7. PHP endpoints (`contact/contact-process.php`, `mail/subscribe.php`,
`mail/subscribe-mailchimp.php`)

These are the only server-side code and use raw `mail()`/`$_POST` with no framework.
Check specifically for:

- **Header injection**: user-supplied fields (`email`, `name`, etc.) placed directly into
  `mail()` headers (`From:`, `Reply-To:`) without stripping `\r`/`\n` — this allows
  attacker-controlled header/BCC injection. Any diff touching header construction should
  sanitize or reject newlines in those fields.
- Missing `filter_var($email, FILTER_VALIDATE_EMAIL)` or equivalent before using a field
  as an email address in headers.
- Any reflected `$_POST` values echoed back into HTML output without escaping (XSS).
- Hardcoded destination addresses changed unintentionally.

## 8. Output

Summarize findings grouped by the categories above, most severe first (security issues
in PHP endpoints and injection risks outrank duplication/parity nits). For each finding,
give the file, and for duplication/parity issues, list every other file that also needs
the change. If nothing in a category applies, omit that category rather than stating
"no issues found."
