# GitHub Copilot Instructions

This workspace contains multiple independent projects organized in the `apps/` directory. Always identify the active project context before suggesting commands or code changes.

## 📂 Workspace Structure & Architecture

- **`apps/kvalitools-website`**: 
  - **Stack**: Node.js, Express, Vanilla HTML/CSS/JS.
  - **Data**: Proxies data from Airtable via `server/index.js`. Uses in-memory caching.
  - **Key Files**: `server/index.js` (API & Proxy), `public/` (Static assets).
  - **Conventions**: Simple, no-build frontend. Backend handles API keys (never expose in client).

- **`apps/n8n-agent-ui`**:
  - **Stack**: Angular 20+, Tailwind CSS.
  - **Build**: Angular CLI (`ng`).
  - **Conventions**: `skipTests: true` is set in schematics (prototyping focus). Uses Standalone Components.
  - **Key Files**: `angular.json` (Config), `src/` (Source).

- **`apps/ai-business-controller`**:
  - **Stack**: Standalone HTML/JS tools for testing webhooks/integrations.

- **`shared/design-systems`**:
  - **Purpose**: Central repository for multiple design systems (e.g., `crm`, `modern-web`).
  - **Usage**: Reference these specs and components when building UI in `apps/`.

- **`scripts/webscrape.js`**: Standalone Node.js script for scraping.

## 🛠️ Developer Workflows

### General
- **Context Awareness**: Always check which folder you are in. Do not run `npm install` in the root unless specifically asked (root `package.json` is minimal).
- **Environment**: `.env` files are used in `kvalitools-website`.

### Kvalitools Website
- **Run**: `cd apps/kvalitools-website && npm run dev`
- **Backend**: Express server at `http://localhost:3000`.
- **Frontend**: Served statically by Express from `public/`.

### n8n-agent-ui (Angular)
- **Run**: `cd apps/n8n-agent-ui && npm start` (Runs on port 4200).
- **Generate**: Use `ng generate component <name>` (Angular CLI).
- **Style**: Use Tailwind utility classes.

## 🧩 Patterns & Conventions

- **Angular (v20+)**: 
  - Prefer **Standalone Components**.
  - Use **Signals** for state management where appropriate.
  - Avoid `NgModule` unless necessary for legacy integration.
  - **Testing**: Tests are skipped by default in schematics; only add if requested.

- **Airtable Integration (Kvalitools)**:
  - **Pattern**: Frontend fetches from local Express API (`/api/products`), NOT directly from Airtable.
  - **Mapping**: Use `mapRecord` helper in `server/index.js` to transform Airtable records to clean JSON objects.

- **HTML/CSS Projects**:
  - Keep it simple. Vanilla JS and CSS are preferred over adding bundlers for small tools like `ai-business-controller`.

## 🎨 UI work — Norager composition rules are binding

Any task that builds or changes a screen follows `agents/norager-ui-rules.md` (the full Norager UI composition rules). The design system defines how things look; that file defines **which component, where, how big, and how it behaves**. It wins on composition. Design mocks produced in Claude Design follow the identical file, so code and design must not drift.

**Before writing markup or a template, answer three questions**: the page's purpose (one sentence, ≤ 120 chars — it becomes the page description), the single primary action, and the content shape (*metrics · collection · record · input · conversation*). Two purposes means two pages; two primary actions means two pages.

**Prefer the system over hand-building.** Prefer a Section (SEC-01 → SEC-14) over a hand-built zone; prefer `nor-page-layout` / `nor-detail-layout` / `nor-guided-layout` over a hand-built grid. Never build a custom flex layout where a layout or section exists.

**Layout laws.**
- Shell: `nor-app-shell` › sidebar 240px (60px collapsed) + main › page, 32px padding.
- 12-column grid, 24px gutter, whole-column spans only. Zone order is fixed: breadcrumbs → page header + primary action → alert banner (max 1) → filter/tab strip → primary content → secondary content → pagination.
- **Only three vertical gaps: 32 / 24 / 12** (`--nor-space-8 / -6 / -3`). 18, 20, 28, 40 do not exist. Card padding 24px.
- One left edge per page; actions and pagination flush to the content right edge. Cards in a row equal height.
- **Inputs cap at 720px, prose at 680px, table columns at 320px.** Never widen a field to fill space.

**Responsive by tier — measure the container, not the window** (container query or `ResizeObserver` on the main content element):
- Compact 1024–1279 · Standard 1280–1599 · Wide 1600–1919 · Ultra ≥ 1920.
- A full-width (12) span must be **earned**: at Wide it needs ≥ 6 useful table columns, at Ultra ≥ 8. Otherwise use 7 + 5 (list + record preview — mandatory at ≥ 1600 for queues, and it replaces the drawer there), 8 + 4 (main + rail), or 6 + 3 + 3 (main + two rails).
- Column budget: a table may span its zone only while `Σ(natural column widths) ≥ 0.8 × zone width`. A 4-column table is legal to ~1100px.
- Extra width is spent in this order: **add information → add a panel → add margin.** Never inflate fonts, padding or fields.
- Below 1280: sidebar collapses to 60px, then to an off-canvas drawer under 1024; KPI row 4 → 2 → 1; tables scroll horizontally with a sticky first column, then become one card per record under 768; touch targets ≥ 44px.

**Component selection (one right answer).** ≥ 5 records with ≥ 3 fields → data table; < 5 records with ≤ 2 fields → key/value list in a card; visually-chosen items ≤ 12 → card grid; chronological → timeline; zero records → empty state with one action. KPI cards only for metrics that have a comparison, 2–4 per row. 2–4 views of the same data → segmented control; 3–6 aspects of one record → tabs; a different task → a route. Badges are read-only state; chips are interactive.

**Interruption ladder — take the lowest rung that fits.** inline field error → inline message → alert banner (max 1) → toast (4s, ≤ 80 chars) → modal (blocking confirm or ≤ 2 fields) → drawer (3–8 fields) → full route (> 8 fields, or must be linkable) → guided layout + stepper (≥ 3 dependent steps or > 12 fields, 3–5 steps). Destructive: confirm modal when irreversible, toast with undo when reversible — never both.

**Status lexicon (fixed).** Draft (slate) · Active (success) · In review (warning) · Approved (success) · Blocked (danger) · Paused (slate) · Failed (danger) · Archived (slate). Sentence case, 1–2 words, never clickable. Semantic colour means only: success = healthy, warning = needs a human, danger = broken or destructive, info = neutral. Accent colours are for non-semantic categories only. Do not introduce a ninth status without adding it to the rules file.

**Table contract.** Column order identity → status → attributes → people → dates → numbers → actions (last, 88px, right-aligned). Text left, numbers right. Default sort: recently updated descending, and shown. Row click opens the record — route at Standard, preview panel at Wide. One line per cell with a tooltip for the full value. Selection checkbox first at 44px; bulk actions overlay the filter bar (never shift layout). 25 rows per page; sticky header past 20 rows; count stated once. Table header stays solid `--nor-color-primary`, white, uppercase, letterspaced.

**Completeness.** Every interactive element implements 8 states: default, hover, focus (3px blue ring), active, disabled, loading, error, read-only. Every data zone implements 6: empty first-use, empty after filters, loading skeleton in the real geometry, error with retry, partial/stale, permission denied. A PR with only the happy path is incomplete.

**Forms.** Explicit save is the default (autosave only for documents; per-section save only in Settings — never two models in one app). Validate on blur, re-validate on submit, never on keystroke. Errors inline; summary only after a failed submit; never a toast for validation. Mark required, not optional. Dirty form + navigation away → confirm modal. First field autofocused, Enter submits, Esc closes overlays. Never disable Save as a validation strategy.

**Latency budget.** < 100ms nothing · 100–300ms optimistic with rollback toast · 300ms–1s skeleton or in-control spinner · 1–3s skeleton + label · > 3s determinate progress with step name and Cancel · success worth confirming → toast 4s with undo when reversible (8s window) · irreversible → confirm before, toast after. Never move focus or reflow content when data lands.

**Layer order (bottom → top).** page content → sticky table header → sidebar → dropdown → popover → tooltip → drawer → modal backdrop → modal → toast. Two layers of the same kind never stack; opening a modal from a modal is a bug.

**Icons — one per action.** create `plus` · edit `edit` · delete `trash` · duplicate `copy` · search `search` · filter `filter` · sort `sort-asc`/`sort-desc` · export `download` · import `upload` · refresh `refresh` · row overflow `more-vertical` · toolbar overflow `more` · settings `settings` · close `close` · confirm `check` · external `external-link` · help `help-circle`. Icon-only buttons only in table rows and toolbars, always with `ariaLabel` plus a tooltip. Never emoji, never a text glyph standing in for an icon.

**Copy.** Sentence case, no exclamation marks, no first person. Button verb matches the object noun. Page title ≤ 40 chars, description ≤ 120, badge ≤ 16, table cell ≤ 40 before truncation, toast ≤ 80, tooltip ≤ 40. Errors specific and actionable.

**Before opening a PR that touches UI**, run the 15-point pre-flight checklist in the rules file (§5) and reference rule numbers (L8, W1, §2.3) in the PR description. New patterns get appended to the decision ledger (§14) — never fork a pattern that contradicts an existing entry; change the entry and the older screens.

## ⚠️ Critical Instructions
- **Never** hardcode Airtable API keys in frontend code.
- **Never** hardcode colors, spacing or radii in UI code — always `var(--nor-*)` tokens.
- **Always** use relative paths or `path.join` in Node.js scripts to ensure cross-platform compatibility (though currently macOS).
