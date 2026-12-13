# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-13

Components stored as `<dir>/index.html` work end to end, and Insights flags the ones Cotton never renders.

### Added

- A "Competing" card in Insights lists components that exist both as `<dir>.html` and `<dir>/index.html`. Cotton renders the sibling file, so the index file is dead code. Each entry links to the component and its tooltip names the file used and the one ignored. Translated into Spanish, Basque and French.

### Changed

- The Cotton config card in Insights shows its verdict first and keeps the settings compact below it.

### Fixed

- Components stored as `<dir>/index.html` no longer return 404. The sidebar listed them, but the detail, raw, preview, props, thumbnail and compare views only looked for `<dir>.html`. They now fall back to `<dir>/index.html` in Cotton's order, so the sibling file wins when both exist ([#19](https://github.com/velezanthony/django-cotton-gallery/issues/19)).
- The red, orange and green status borders of the Insights cards stay visible in dark mode.

### Removed

- The `docs` extra. The documentation site moved from MkDocs to Astro and is built with Node, so `pip install django-cotton-gallery[docs]` no longer installs anything.

## [1.0.1] - 2026-10-08

Three fixes to the slot editor's autocomplete. No API change.

### Fixed

- Autocomplete menus survive scrolling their own list. Arrowing past the visible items scrolls the highlighted one into view, and that scroll used to dismiss the menu — the popover closed on the sixth suggestion of a forty-item list. Wheeling over the list closed it too.
- Autocomplete menus stay inside the window. Anchored to the caret in the right-hand controls panel, they ran off the right edge — roughly 225px of a 576px menu, so the suggestion descriptions were unreadable. They are now clamped to the content width, which excludes the scrollbar the menu used to hide its own under.
- Cotton component suggestions work away from a component's own page. The mount prefix that turns a sidebar link into a `<c-…>` tag was derived from the component being shown, so the compare page had none and `<c-` offered nothing there. The empty index was then cached for the rest of the session — SPA navigation back to a component did not recover it, only a reload did. The prefix now comes from the server on every page.

## [1.0.0] - 2026-09-12

First stable release. The `@prop` / `@slot` / `@trigger` annotation grammar and
the `DJANGO_COTTON_GALLERY_*` settings are the public API: nothing is renamed or
removed without a major version. Three releases have already been additive only.

### Added

- Drag the bottom edge of the preview to set its height. A component anchored to the viewport — a modal, a drawer — contributes nothing to `scrollHeight`, so there is no content height to measure and the gallery does not guess one. The dragged height takes over from auto-sizing and lasts as long as you stay on the component. Arrow keys work on the grip (Shift for larger steps).
- Index thumbnails render in their own document too, so a component anchored to the viewport no longer covers the index. Frames are dropped once a card scrolls well out of view and rebuilt on the way back — a catalog is not a reason to keep one JS runtime alive per component.

### Changed

- The detail preview renders the component in its own document (iframe) instead of the gallery page. Fixes the gallery's unlayered heading reset overriding the consumer's `@layer` typography, and block-level roots shrinking to their content inside the centering flex stage (`flex: 1` children collapsed to `0px`). Media queries now fire on the stage width, so the viewport switcher is real.
- Viewport buttons are disabled in matrix view — they size the single stage, which the matrix replaces. Fullscreen stays enabled.
- The free-text debounce went 300ms to 800ms. It fired between keystrokes while typing into a text prop or a slot. Selects, radios and checkboxes do not wait on it — they fetch on `change`.
- The fullscreen button's tooltip said "real viewport for media queries". Media queries fire on the stage width at every preset now, so it says what fullscreen actually gives: the component at window width.

### Fixed

- A boolean prop with `default:True` could not be switched off in the compare view or the variants matrix. Both serialized the controls form themselves and skipped unchecked checkboxes; an absent param falls back to the prop default server-side, so the toggle did nothing.
- The variants matrix ignored the controls panel. Props that are not an axis are fixed for the whole grid and come from the form, but nothing rebuilt the grid when one changed — and every change fetched the single preview the matrix was covering.
- Every toggle, radio and select fetched the preview twice and aborted its own first attempt: they fire `input` AND `change`, and both were wired to fetch.
- Seven strings stayed in English in every language: the matrix empty state, the four autocomplete "no results" messages, the prop-index error, and the preview frame's accessible name. They live in JS, which `makemessages` does not scan, so nothing flagged them.
- The matrix empty state said "No discrete props on this component" — the code's vocabulary, not the reader's. It now names what is missing (a select or a boolean prop) instead.
- The sidebar reported `v0.1.0`: the tag was hardcoded in the template and `__version__` was a literal that had drifted from `pyproject.toml`. Both now derive from the installed distribution.

## [0.2.0] - 2026-07-05

### Added

- `@strict` — `{# @strict #}` declares a closed prop set (badge, switcher filter, stricter lint).
- `@ignore-unused` — exclude a component from the Insights zombie list (badge, filter, banner).
- Language-aware syntax highlighting across the Source, preview, compare, slot editor and docs. Prism vendored locally.
- Inline lint on the Source tab — gutter markers with a tooltip.
- `unknown-component` lint rule — flag `<c-…>` refs missing from the catalog.
- Editable preview backgrounds — swatches become color pickers (draft/commit; Reset restores defaults).
- `DJANGO_COTTON_GALLERY_SIGNATURE_TTL` setting (default `0.5`; `0` disables).

### Changed

- Annotation builder composes the whole annotation block, not just `@prop`.
- Catalog signature uses `os.scandir` + a TTL memo (~1 `cotton/` walk per request).
- Debug Toolbar coexistence — source-free `ComponentSummary` projection avoids the OOM.
- One code backdrop everywhere — shared `--cg-code-bg` + token palette.

### Tests

- E2E for inline lint, the background switcher, and highlighting.

## [0.1.0] - 2026-07-01

Initial public release.

### Added

- **Annotation system**: `@prop` (with `text`, `number`, `boolean`, `select` types), `@slot`, `@slot:name`, `@trigger`, and `@description` annotations.
- **Component catalog** with consumer-driven category/subcategory ordering. Supports flexible folder layouts: components without a category folder, and `<dir>/index.html` as the entry point for `<dir>`.
- **Live preview** with auto-generated controls per declared prop, default-prop thumbnail rendering, and mtime-based caching.
- **Pass-through HTML attribute sanitizer** — XSS, event-handler, and tag-boundary protection. Property-tested with `hypothesis` (6 invariants × 500 random inputs each).
- **Frontend dependency detection** from CDN asset URLs (Tailwind, HTMX, Alpine, etc.).
- **ETag + `Cache-Control`** headers on thumbnail responses.
- **Lint engine** (`cotton_lint` management command + `/lint/` page): cross-checks `@prop` comments against `<c-vars>` declarations. Three severities — `error` / `warning` / `hint` — with hints as first-class citizens (filterable, paginated, externalized JS strings for i18n).
- **Insights page** (`/insights/`): Cotton configuration health card with live `COTTON_DIR` + scanning path + `COTTON_SNAKE_CASED_NAMES` detection. 3-state visual feedback (good/warn/bad).
- **Internationalization**: full `es` / `eu` / `fr` translations (466 entries per locale). `get-started.html` fully internationalized via `{% trans %}` / `{% blocktranslate %}`. JS i18n bridge via `window.cgI18n` for switcher headers, intellisense empty states, and lint UI.
- **Setup guide** (`setup_guide.html`): standalone first-run page with locale dropdown — surfaces blocking misconfigurations before the catalog flow runs.
- **Consumer asset injection** via `DJANGO_COTTON_GALLERY_EXTRA_CSS` and `DJANGO_COTTON_GALLERY_EXTRA_JS` settings. Optional `_extra_head.html` / `_extra_body.html` partials via `maybe_include` template tag.
- **Settings + URL contract** (1.0-stable): all settings prefixed `DJANGO_COTTON_GALLERY_*`. URL prefix is `/django-cotton-gallery/` (consumers mount with `path("", include(...))`).
- **Compatibility**: Python 3.10–3.13, Django 4.2 LTS through 6.0.

### Fixed

- **Memory leaks (3 SPA-swap leaks closed)**: `popover.js` (`destroy()` removes `document.click` / `window.scroll` / `window.resize`); `ui-bits.js` tabs (`ResizeObserver.disconnect()` + `window.resize` removal); `preview.js` matrix (`IntersectionObserver` stashed on `container.__cgMatrixObserver`, disconnected before recreate, plus `AbortController` for in-flight cell fetches). All driven by the gallery-wide `cg-content-swapped` event.
- **Backend redundancy**: `_cached_lint_summary` keyed by `signature(catalog.config)` `(count, max_mtime)`; `scan_external_users` cache keyed by `(catalog_paths, scan_roots, exclude_root, fingerprint)` with stat-only walk. ~50 % wall-time reduction on warm detail loads.
- **Chrome reset cascade**: 4-commit chain stabilizing the preflight slice the gallery depends on — extends to form controls/headings/lists, correct specificity model for `preflight reset & user-revert`, zero `<button>` background+border, inline preflight scoped to gallery roots so consumers without Tailwind aren't affected.
- **`get-started.html` `blocktranslate`** containing `{% verbatim %}{% include %}{% endverbatim %}` raised `TemplateSyntaxError: 'blocktranslate' doesn't allow other block tags` at runtime. Replaced nested tags with HTML entities (`&#123;% include %&#125;`).
- **Lint pagination bar** stayed hidden when severity filter narrowed results to fewer than the page size — now visible across all filter states.
- **Preview CSS isolation** + slot intellisense suggestions correctness.
- **Constants in user-visible text** always show full names (`COTTON_*` / `DJANGO_*`) — abbreviations led to copy-paste mistakes.
- **Dark-mode code blocks**: documentation code blocks that matched the page background in dark mode now sit on a translucent film with a hairline border.

### Removed

- **`axe-core` integration**: out of scope for the gallery. Component authors run their own accessibility tooling — the gallery only renders. Removed button, results panel, JS, CSS, lazy-loader, and related strings from `detail.html`, `gallery.js`, `gallery.css`, `_helpers.js`.
- **Bundled Tailwind**: the gallery is now stack-agnostic. Consumers bring their own Tailwind (or none) — the gallery only ships its preflight slice and design tokens.

### Refactored

- **JS monolith eliminated**: `gallery.js` (2308 lines) and `gallery/{_helpers,_popover}.js` deleted. Replaced by 9 modules under `js/`: `main.js` (entry), `constants.js`, `helpers.js`, `popover.js`, `sidebar.js`, `ui-bits.js`, `navigation.js`, `preview.js`, `slot-editor.js`, plus `power-tools.js` for the Ctrl/Cmd+K quick switcher and `editor-modal.js` / `compare.js` for the comparison flow. All arrow functions, all `const`/`let`. DI via callbacks (`rebindAfterSwap`, `bindContent`). Every `init*` returns a teardown. JSDoc on public APIs.
- **CSS monolith eliminated**: `gallery.css` (3106 lines) deleted. Replaced by 7 files under `css/`: `main.css` (entry, `@import` cascade), `tokens.css` (design tokens + dark theme overrides), `base.css` (reset + layout + drawer), `sidebar.css`, `preview.css`, `index.css`, `docs.css`.
- **Templates**: `base.html` references `js/main.js` and `css/main.css`.
- **Repository layout**: the demo project and test suite live under `src/` (`src/demo/`, `src/tests/`) alongside the package; pure-domain logic is grouped under `src/django_cotton_gallery/core/` (`catalog/`, `preview/`, `linter/`). The published wheel ships only `src/django_cotton_gallery/`.

### Tests

- **Architecture test** (`src/tests/test_architecture.py`): AST walker that asserts every pure-domain module never imports Django. 14 invariants — adding a Django import to `schemas.py` (or any other listed pure module) fails the build.
- **HTML view integration tests** (`src/tests/integration/test_views_html.py`): 20 tests covering `index`, `get_started`, `docs`, `component_detail`, `component_raw` — status, content, i18n, 404 paths, traversal blocks.
- **Property-based sanitizer tests** (`src/tests/core/preview/test_sanitizer_fuzz.py`): 6 invariants × 500 random inputs each via `hypothesis`.
- **E2E tests** (`pytest-playwright`) covering SPA navigation, search, live preview update, theme toggle. Viewport 1600×1000 for popover positioning headroom.
- **Coverage**: pytest-cov configured with branch coverage. Baseline **91.9 %**. CI uploads to Codecov on every push.
- **Suite runs in ~35 s** on CI (e2e included). 426 tests, all passing.

### Documentation

- **Contributor docs** under `docs/contributors/`: `index.md`, `development.md`, `testing.md`, `architecture.md`, `i18n.md`, `release.md`. README rewritten as an orchestrator linking to all of them.
- **`docs/users/getting-started.md`** new section covering 4 access-restriction patterns (DEBUG-only, feature flag, staff-only, split URL configs) — security guidance for production deployments.
- **Folder layout flexibility** explained: components without a category folder, `<dir>/index.html` as the entry, and how naming maps to URL/tag.
- **Full audit + reorganization + screenshot regeneration** of public docs.

[1.1.0]: https://github.com/velezanthony/django-cotton-gallery/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/velezanthony/django-cotton-gallery/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/velezanthony/django-cotton-gallery/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/velezanthony/django-cotton-gallery/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/velezanthony/django-cotton-gallery/releases/tag/v0.1.0
