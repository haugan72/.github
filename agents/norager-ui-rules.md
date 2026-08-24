# Norager UI Composition Rules

**Status:** binding. This file is the *usage layer* of the Norager Design System. `README.md` says what things look like; this file says **which component to use, where to put it, and how big it is**. When the two conflict, this file wins on composition, README wins on visuals.

Written to be pasted into the design system root (next to `SKILL.md`) and referenced from `agents/copilot-instructions.md` so both the design agent and the coding agent obey the same laws.

Every rule is **strict: one right answer**. If a case is genuinely not covered, pick the nearest rule and say in the handoff which rule you stretched — do not invent a new pattern.

---

## 0. The three questions — answer before writing any markup

Never open a file before these are written down. Most bad Norager pages are bad because this step was skipped.

1. **Purpose** — one sentence, ≤ 120 characters, in the user's words. This becomes the page description under the title verbatim.
2. **Primary action** — the single thing the user is here to do. This becomes the one primary button, top-right of the page header.
3. **Content shape** — the page's data in one word: *metrics*, *collection*, *record*, *input*, *conversation*. The word selects the blueprint in §4.

If purpose needs two sentences, it is two pages. If there are two primary actions, it is two pages or a tabbed page.

---

## 1. Layout laws

**L1 — One shell.** Every authenticated screen is `.nor-app-shell` › `.nor-sidebar` (240px, 60px collapsed) + `.nor-main` › `.nor-page`. Never hand-roll a page frame, never change the sidebar width, never put page chrome in `.nor-main` outside `.nor-page`.

**L2 — Content column.** `.nor-page` is 32px padding and left-aligned inside `.nor-main` (not centred) so the content left edge stays fixed as the window grows. Its `max-width` depends on the page's content shape and the rendered width — see §3.1. Default 1280px; only collections, dashboards and reports are allowed past it, and nothing goes past 1920px.

**L3 — 12-column grid, 24px gutter, but the legal splits depend on the tier (§3.1).** Every block spans whole columns. A **full-width (12) span must be earned** — at Wide and Ultra it is legal only for content that genuinely fills it (a table passing the W1 column budget, chat, a wizard step). Otherwise the width is split.

| Split | Compact 1024–1279 | Standard 1280–1599 | Wide 1600–1919 | Ultra ≥1920 | Use |
|---|---|---|---|---|---|
| 12 | default for everything | tables, lists, chat, wizard steps | only if W1 passes (≥ 6 useful columns) | only if W1 passes (≥ 8 useful columns) | collections that fill the width |
| 8 + 4 | detail only, else stacked | record detail, form + rail | yes | yes, content capped | main + meta rail |
| 7 + 5 | no | no | **preferred for lists** | preferred for lists | master–detail: list + record preview |
| 6 + 6 | stacked | two peer panels | yes | yes | two panels of the same kind |
| 6 + 3 + 3 | no | no | **preferred for dashboards and detail** | preferred | main + two rails |
| 3+3+3+3 | 2 × 6 (two rows) | KPI row | KPI row, or 6 × 2 for six KPIs | same | KPI row only |
| 9 + 3 | stacked | reports: chart + legend | 6 + 6 charts instead | 6 + 6 charts instead | chart + legend |

So the same list page is legitimately three different layouts: **12** on a laptop (the table earns the width), **7 + 5** on a 1600 screen (table plus record preview), **7 + 5 or a wider table** at 1920. That is the intended behaviour — not an inconsistency.

Never 5+7, never 10+2, never three unequal columns, never nested grids more than one level deep.

**L4 — Three vertical gaps, and only three.**

| Gap | Value | Between |
|---|---|---|
| Zone | `--nor-space-8` (32px) | page zones (header → KPIs → table) |
| Block | `--nor-space-6` (24px) | cards in a grid; sections inside a card |
| Element | `--nor-space-3` (12px) | a control and its label/meta/helper |

18px, 20px, 28px, 40px do not exist. Card interior padding is always 24px (`.nor-card`). Form fields are 20px apart (`.nor-form-field`) — that is the one exception and it is already in the CSS, so never set it by hand.

**L5 — Zone order is fixed.** Top to bottom, omit what you don't need but never reorder:

`Breadcrumbs → PageHeader (title + description + primary action) → AlertBanner → filter/tab strip → primary content → secondary content → pagination`

**L6 — One left edge.** Every zone starts at the content left edge. Actions and pagination end at the content right edge. Nothing is centre-aligned except: empty states, auth screens, and the wizard's confirmation step.

**L7 — Equal heights.** Cards in the same grid row are the same height (CSS grid, default `stretch`). No masonry, no card that is taller "because it has more text" — truncate or move the overflow to a drawer.

**L8 — Fill the width, don't stretch the content.** Two failures, one rule:
- A zone must not leave more than ~120px of trailing empty space. One card in a zone spans 12 columns, not 4.
- But a 3-field form must not be stretched to 1280px either. Inputs cap at **720px**; prose caps at **680px**. When the natural content is narrower than the page, the leftover columns get a **4-column rail** with real value (summary, help, recent activity, related records) — or the page uses the `8+4` split and the rail is the reason the page is wide.

**L9 — Density (balanced).** Table row 48px · form control 40px · button md 36px · icon button 36px · sidebar item 36px · touch target ≥ 44px on mobile. One density per page — never mix compact and comfortable tables on the same screen.

**L10 — Sticky.** Page header scrolls away. Table `thead` sticks when the table can show > 20 rows. Wizard/form action bars stick to the bottom of the viewport when the form is taller than one screen. Nothing else sticks.

---

## 2. Component selection — decision tables

### 2.1 How to show a collection

| Condition | Use | Never |
|---|---|---|
| ≥ 5 records **and** ≥ 3 fields per record | `DataTable` (blue header, full 12 col) | card grid |
| < 5 records, ≤ 2 fields | key/value list inside one `Card` | a table with 3 rows |
| Items are chosen visually (thumbnail, colour, name is the content) **and** ≤ 12 items | card grid, 3 or 4 equal columns, `Card--interactive` | table |
| Chronological events, read-only | `Timeline` | table |
| People | `AvatarCard` rows | card grid |
| Zero records | `.nor-empty` — icon + title + one line + **one** primary button | an empty table with headers |

### 2.2 How to show numbers

| Condition | Use |
|---|---|
| A metric that has a comparison (trend, delta, target) | `KpiCard` in a `KpiRow` |
| A metric with no comparison | a labelled value inside the relevant card — not a KPI card |
| 2, 3 or 4 metrics | one `KpiRow`, equal columns |
| 5+ metrics | pick the 4 that drive decisions; the rest go in a table |
| Exactly 1 metric | it is a headline number in a card, never a lone KPI card |

Trend uses ▲/▼ with `--up`/`--down` colour. Percentages with movement get one decimal.

### 2.3 Where an interaction happens — the interruption ladder

Pick the **lowest** rung that fits. Going higher than necessary is the single most common Norager mistake.

| Rung | Use when | Hard limit |
|---|---|---|
| Inline field error | one field is invalid | — |
| `InlineMessage` | guidance tied to a form section | inside a `FormSection` only |
| `AlertBanner` | page-level condition that persists (maintenance, quota, needs approval) | max 1 per page, directly under the page header |
| `Toast` | outcome of an action the user already took | 4s, ≤ 80 chars, optional single Undo |
| `Modal` | blocking confirm, or an edit of **≤ 2 fields** | max 480px wide, 2 buttons |
| `Drawer` | inspect or edit **3–8 fields** while keeping the list visible | 480–560px wide |
| Full page | create/edit with **> 8 fields**, or anything a user may need to link to | — |
| `GuidedLayout` + `Stepper` | ≥ 3 **dependent** steps, or > 12 fields | 3–5 steps |

Destructive confirm: `Modal` with a danger button when irreversible; `Toast` with Undo when reversible. Never both.

### 2.4 Switching between things

| Condition | Use |
|---|---|
| 2–4 mutually exclusive views of the **same** data (All / Mine / Archived) | `SegmentedControl` |
| 3–6 sub-views of the same record, each with its own content | `TabNav` |
| Different data or different task | sidebar navigation — a new page |
| > 6 options | a `Select` in the filter bar, not tabs |

Tabs never change what the primary action does. If the action changes per tab, they are separate pages.

### 2.5 Status, tags, filters

| Meaning | Component |
|---|---|
| Read-only state of a record ("Active", "Failed") | `StatusBadge`, pill, semantic colour |
| A removable thing the user added (active filter, tag) | `Chip` with `__x` |
| A category with no semantic meaning | `Chip` in an accent colour (purple/teal/orange) |
| A count next to a nav or tab label | `__count` element, not a badge |

A badge is never clickable. A chip always is.

### 2.6 Actions

| Condition | Use |
|---|---|
| The page's primary action | one `Button--primary`, `md`, page header right |
| 1–2 supporting page actions | `Button--secondary` left of the primary |
| ≥ 3 supporting page actions | 2 secondary + `DropdownMenu` ("More") |
| 1–2 actions on a table row | icon buttons, right-aligned column, `Tooltip` labels |
| ≥ 3 actions on a table row | one `DropdownMenu` per row |
| Destructive | never in the page header — row menu, drawer footer, or a danger zone at the bottom of settings |

`Button--outline` is for a secondary action that needs emphasis (empty states, upsells). `ghost` is for toolbars and low-stakes repeat actions. Two primary buttons on one page is a bug.

### 2.7 Explanation

| Condition | Use |
|---|---|
| Naming an icon-only control | `Tooltip`, ≤ 40 chars, no interactive content |
| Extra detail, possibly with a link or control | `Popover` |
| Permanent guidance for a field | field helper text |
| Identifier, path, token, snippet | `CodeBlock` / mono |

### 2.8 Waiting

| Condition | Use |
|---|---|
| First paint of a layout you already know | `Skeleton` / `SkeletonCard`, matching the real block's size |
| Determinate progress | `ProgressBar` with a % label |
| Action in flight on a control | spinner **inside** that button |
| Anything else | nothing — never a full-page spinner |

---

## 3. Responsive rules

Breakpoints: **480 / 768 / 1024 / 1280 / 1600 / 1920**. Below 1280 the question is *what collapses*; above 1280 the question is *what earns the extra space* (§3.1) — never *what stretches*.

| Element | ≥1280 | 1024–1279 | 768–1023 | <768 |
|---|---|---|---|---|
| Sidebar | 240px | 60px collapsed | off-canvas drawer, hamburger in a 56px top bar | same |
| `.nor-page` padding | 32px | 32px | 24px | 16px |
| KPI row | 4 cols | 4 cols | 2 cols | 1 col |
| 8+4 split | side by side | side by side | rail moves below main | stacked |
| 6+6 split | side by side | stacked | stacked | stacked |
| DataTable | full | full | horizontal scroll, first column sticky | one card per record: title row + 3 key fields + row menu |
| Page header actions | inline right | inline right | wrap below title | full-width primary, secondary in overflow |
| Drawer | 480–560px | 480px | 90vw | full screen |
| Modal | 480px | 480px | 90vw | bottom sheet, full width |
| Touch targets | 36px | 36px | 44px | 44px |

Mobile: one column, one visible primary action, filters collapse into a "Filters" button that opens a drawer. Never hide data on mobile that only exists on mobile-hidden columns — move it into the card's secondary line.

## 3.1 Wide screens — earning the space

A 4-column table stretched across 2560px is the same failure as a 1200px-wide text input: the component was widened instead of the layout being reconsidered. On a wide screen, extra width is spent in this **fixed order of preference** — add information, then add a panel, then add margin. Never inflate.

### Tiers

| Tier | Rendered width of `.nor-main` | `.nor-page` max-width |
|---|---|---|
| Compact | 1024–1279 | fluid |
| Standard | 1280–1599 | 1280 |
| Wide | 1600–1919 | 1440 for collections/dashboards/reports · 1280 otherwise |
| Ultra | ≥ 1920 | 1920 for collections/dashboards/reports · 1280 otherwise; surplus becomes symmetric margin |

Measure the **container**, not the window (a collapsed sidebar gives back 180px; a drawer-open state takes 520px). In Angular use a container query / `ResizeObserver` on `.nor-main`; in mocks, state the tier you drew.

### W1 — Column budget (the anti-dead-space rule)

A text column in a Norager table is readable at **160–260px**. Before a table may span its zone:

```
legal  if   Σ(natural column widths) ≥ 0.8 × zone width
```

A 4-column table is therefore legal up to about **1100px** and no further. If the budget fails, apply the first option that is true — in this order:

1. **Add information columns the user actually needs** — owner, last activity, progress, tags, next action, count. Up to 8 columns total. This is almost always the right answer: wide screens are an opportunity to remove a click, not a hole to fill.
2. **Master–detail split (7 + 5)** — the list stays on the left, the selected row renders as a read-only preview on the right. Mandatory at ≥ 1600 for any list whose rows are usually opened one after another (queues, inboxes, review lists, logs). Replaces the drawer at this tier.
3. **Table + 4-col rail (8 + 4)** — rail holds saved views, active filters, aggregate totals or a chart of the same data.
4. **Cap and margin** — table capped at 1100–1280px, left-aligned, surplus left empty. The last resort, and legitimate: empty margin reads as calm, a stretched table reads as broken.

### W2 — Column widths inside a table

Fixed widths for ID (120px), status (140px), date (140px), numeric (100–120px, right-aligned), actions (88px). **One** flexible primary column absorbs all slack. Never distribute slack equally across every column — that is what produces the huge intra-cell gaps.

### W3 — What each blueprint does with the extra width

| Blueprint | Wide (1600–1919) | Ultra (≥1920) |
|---|---|---|
| Dashboard | KPI row 4 → 6; main split becomes 6 + 3 + 3 (main + two rails) | as Wide, capped at 1920, then margin |
| List + filters | W1: more columns, else 7 + 5 master–detail; filters move to a persistent 3-col rail instead of a bar | same; table max 1920 with ≥ 8 meaningful columns, otherwise master–detail |
| Record detail | 8 + 4 → 6 + 3 + 3 (content + meta rail + activity rail), or list + record split | same, capped 1440 |
| Create/edit form | unchanged — inputs stay ≤ 720px; rail becomes summary **and** help | unchanged; page capped at 1280, surplus is margin |
| Wizard | unchanged, step content stays ≤ 720px centred | unchanged |
| Agent chat | 8 + 4 → 6 + 3 + 3 (chat + context + tool history); bubbles stay ≤ 720px | same, chat card capped at 1100px |
| Settings | nav rail 3 + content 6 + preview/help 3 | same, capped 1440 |
| Reports | 9 + 3 → two charts 6 + 6 above a full-width table | same, capped 1920 |
| Auth / empty | unchanged — 400px card, centred | unchanged |

### W4 — Never fill space by

Stretching inputs past 720px · growing font sizes, padding or letter-spacing · stretching one card across a zone · distributing table slack evenly · adding decorative panels, illustrations or filler metrics · scaling the whole page with a zoom transform.

### W5 — Wide-screen review test

Open the screen at 1920. If any single cell, field or card has more than ~40% of its width as empty space, the layout has failed W1 — go back to the four options in order.

---

## 4. Page blueprints

Each blueprint is: purpose → zones in order → the split → what is forbidden. Follow one exactly; consistency across pages is worth more than local cleverness.

### 4.1 Dashboard (shape: metrics)
Purpose: "Is anything wrong, and what needs me today?"
Zones: PageHeader (primary = the most common creation action) → optional AlertBanner → `KpiRow` (4) → **8+4**: main = the one table or chart that explains the KPIs; rail = activity `Timeline` or a short task list → optional 6+6 row of two peer cards.
Forbidden: more than 4 KPIs; more than 3 zones below the KPI row; a chart with no takeaway sentence; charts and tables of the same data side by side.

### 4.2 List + filters (shape: collection)
Purpose: "Find the record I need and act on it."
Zones: PageHeader (primary = "New X") → `SegmentedControl` (view) → `.nor-filter-bar` (search grows, then ≤ 3 filter controls, then icon buttons) → active-filter `Chip`s (only when filters are set) → `DataTable` (12 col) → `.nor-pagination` right-aligned.
Rules: search input flexes, filters are fixed width; the row's clickable target is the first cell; row actions are one column, right-aligned, fixed width. Empty state replaces the table, keeping header and filter bar.
Forbidden: card grid for records; filters in a drawer at desktop; bulk-action bar that shifts layout — it overlays the filter bar.

### 4.3 Record detail (shape: record)
Purpose: "Understand this record and act on it."
Zones: Breadcrumbs → PageHeader (title = record name, description = one line of identity, `StatusBadge` next to the title, primary = the main verb for this record) → `TabNav` (if > 1 aspect) → **8+4**: main = the tab's content; rail = metadata card (key/value, 12px element gaps), then people, then related records.
Forbidden: metadata spread across the full width; edit-in-place mixed with read-only without a mode; destructive action in the header; a tab with one card in it.

### 4.4 Create / edit form (shape: input)
Purpose: "Give the system what it needs, with no surprises."
Zones: Breadcrumbs → PageHeader (no primary — the form owns the action) → **8+4**: main = `FormSection`s, one per group of ≤ 6 fields, inputs capped at 720px; rail = summary of what will happen, or help → action bar: primary "Save"/"Create" right, "Cancel" ghost left of it, sticky when the form is taller than the viewport.
Rules: one column of fields — side-by-side only for genuinely paired values (city/postcode, start/end). Labels above inputs. Required marked, not optional. Errors inline and summarised at the top only on submit.
Forbidden: full-width inputs; a modal for > 2 fields; a Save button that floats mid-page; more than 5 `FormSection`s (that is a wizard).

### 4.5 Multi-step wizard
Purpose: "Get through a long or branching setup without losing my place."
Zones: `GuidedLayout` → `Stepper` (3–5 steps, current step named) → step content, single column ≤ 720px, centred within the step area → footer: "Back" secondary left, "Continue"/"Create" primary right, sticky.
Rules: one decision per step; each step is independently valid; final step is a read-only confirmation of everything entered. Progress persists on back-navigation.
Forbidden: > 5 steps; a step with one field (merge it); skipping validation until the end; a wizard for < 3 steps.

### 4.6 Agent / chat (shape: conversation)
Purpose: "Work with the agent and see what it did."
Zones: PageHeader (title + status) → **8+4**: main = `.nor-agent-chat` filling the available height (`height: calc(100vh - header - padding)`, internal scroll on messages only); rail = context (current task, sources, tool calls, confidence).
Rules: composer pinned to the bottom of the chat card, never to the viewport. Tool calls collapse into `.nor-tool-call` inside the agent message. Streaming text never reflows earlier messages.
Forbidden: page-level scroll; chat bubbles wider than 720px; a modal opened from the chat — use the rail or a drawer.

### 4.7 Settings (shape: input)
Purpose: "Change one thing and know it saved."
Zones: PageHeader → `TabNav` or a 3-col in-page nav rail (categories) → **8+4** or 9+3: sections as `Card`s, one topic each, ≤ 6 controls per card → per-card save, or one sticky save bar for the whole page — pick one and use it everywhere in the app.
Rules: toggles right-aligned in the row, label + helper left. Danger zone is the last card, danger button inside it.
Forbidden: a form section with one toggle; mixing per-card save and global save; destructive actions above the fold.

### 4.8 Reports / analytics (shape: metrics)
Purpose: "Answer one analytical question and export the evidence."
Zones: PageHeader (primary = "Export") → date-range + dimension controls in a filter bar → headline `KpiRow` (≤ 4) → **9+3**: chart + legend/breakdown → supporting `DataTable`, full width.
Rules: every chart has a one-line takeaway above it. Same colour = same series across the whole page. Axis units stated once.
Forbidden: more than 2 chart types per page; a pie chart with > 5 slices; a chart and its table stacked with no takeaway between them.

### 4.9 Empty / error / loading
- **Empty (first use):** `.nor-empty` centred in the content area, icon + title + one line + one primary action. Keep the page header and filter bar visible.
- **Empty (filters matched nothing):** same block, but the action is "Clear filters" (secondary) and the copy names the filter.
- **Error (page failed):** `.nor-empty` variant with a danger icon, what happened, what to do, "Try again" primary. Never a toast for a page-level failure.
- **Loading:** skeletons in the exact geometry of the real content — KPI row of 4 skeleton cards, table of 8 skeleton rows. Never a spinner, never a layout that jumps when data lands.
- **Forbidden:** apologetic copy, illustrations, "Oops".

### 4.10 Auth / onboarding
Purpose: "Get in, or get set up, with nothing else on screen."
Layout: no shell, no sidebar. Single centred card, 400px, on `--nor-color-background`; logo above the card; one column of fields; primary button full card width; one secondary link below.
Onboarding after first login: `GuidedLayout` per §4.5, max 3 steps, skippable.
Forbidden: marketing copy, the app sidebar, social proof, more than one column.

---

## 5. Pre-flight checklist — self-check before returning any screen

Run this list literally. If a line fails, fix it before delivering.

1. Purpose sentence present as the page description; primary action matches it.
2. Exactly one `Button--primary` on the page, in the page header (except forms/wizards, where it is in the action bar).
3. Zone order matches §L5.
4. Every vertical gap is 32 / 24 / 12. No other values.
5. Every block spans whole columns; the split is one of the six legal splits.
6. One left edge — check that titles, cards, tables and filter bars share it.
7. Cards in a row are equal height; columns in a grid are equal width.
8. No zone with > ~120px of trailing dead space; no input wider than 720px; no prose wider than 680px.
9. Collection component matches §2.1; interruption rung is the lowest that fits (§2.3).
10. Table header is solid `--nor-color-primary`, white, uppercase, letterspaced.
11. Empty, loading and error states exist for every data zone.
12. Radii 4px (pills for badges/chips/avatars); border **or** shadow, never both; no gradient, no emoji, no left-border accent on cards.
13. All colour and spacing values come from `var(--nor-*)`.
14. Reflow checked at 1920 / 1600 / 1280 / 1024 / 768 / 480 against §3 and §3.1; touch targets ≥ 44px below 1024.
14b. Wide tiers pass W1: every table meets the column budget, no cell more than ~40% empty, extra width spent as information → panel → margin (never inflation).
15. Copy is sentence case, no exclamation marks; status labels 1–2 words; errors specific.

---

## 6. Anti-patterns — the recurring failures

| Anti-pattern | Why it hurts | Do instead |
|---|---|---|
| Two primary buttons in the header | user cannot tell what the page is for | one primary, rest secondary |
| 5+ KPIs, or one lone KPI card | dilutes the signal / wastes a full row | 4 that drive decisions; lone number goes in a card |
| Full-width form inputs | 1200px-long text field, eye travel, feels unfinished | cap 720px, put a 4-col rail beside it |
| Modal holding a 10-field form | no deep link, no context, cramped | full page or drawer per §2.3 |
| Card grid for 40 records | no scanning, no sorting, no density | `DataTable` |
| Cards of different heights and widths in one row | reads as broken | one grid, equal columns, stretch |
| Random gaps (18/20/28/40px) | no rhythm; every page looks different | 32 / 24 / 12 |
| Badge used as a filter control | non-obvious affordance | `Chip` with remove |
| Left-border accent on a card | that language means "alert" in Norager | plain card; alerts keep the left rule |
| Full-page spinner | layout jump, no sense of progress | skeletons in the real geometry |
| Tabs that change the primary action | hidden mode switch | separate pages |
| A 4-col card floating alone in a 12-col zone | half the screen empty | span 12, or add a real rail |

---

## 7. Status lexicon — fixed vocabulary

One label, one colour, one meaning, across every app. Do not invent a ninth status without adding it here first (§14).

| Status | Component | Colour | Means | Never say |
|---|---|---|---|---|
| Draft | StatusBadge | default (slate) | Created, not yet submitted | "New", "Unsaved" |
| Active | StatusBadge | success | Running normally | "Live", "Enabled", "OK" |
| In review | StatusBadge | warning | Waiting on a person | "Pending", "Awaiting approval" |
| Approved | StatusBadge | success | Reviewed and accepted | "Accepted", "Signed off" |
| Blocked | StatusBadge | danger | Cannot proceed, needs action | "Stuck", "On hold" |
| Paused | StatusBadge | default (slate) | Deliberately stopped, resumable | "Inactive", "Suspended" |
| Failed | StatusBadge | danger | Ran and did not succeed | "Error", "Broken" |
| Archived | StatusBadge | default (slate) | Read-only, out of the way | "Deleted", "Closed" |

Rules: sentence case, 1–2 words, never clickable, always the same colour. Semantic colours mean only this — **success** = healthy/complete, **warning** = needs a human, **danger** = broken/destructive, **info** = neutral system message. Accent colours (purple/teal/orange) are for **non-semantic categories only** — never for status.

---

## 8. Table contract

Every Norager table behaves identically:

- **Column order:** identity → status → attributes → people → dates → numbers → actions. Actions are always last, 88px, right-aligned.
- **Alignment:** text left, numbers and currency right, status and dates left. Header alignment matches its column.
- **Default sort:** most recently updated first, descending. State the sorted column visually.
- **Row click** opens the record — the detail page at Standard and below, the 5-col preview at Wide and above (§3.1). The click target is the whole row; the actions column does not trigger it.
- **Truncation:** one line per cell, ellipsis, full value in a `Tooltip`. Never wrap a cell to two lines; never let a column exceed 320px.
- **Selection:** checkbox column first, 44px. Bulk actions appear as an overlay bar on top of the filter bar — never a layout that shifts.
- **Paging:** pagination, 25 rows default, right-aligned. Infinite scroll only for feeds that have no need of position.
- **Sticky header** when the table can show > 20 rows. Zebra striping stays as shipped (`nth-child(even)`).
- **Counts** are stated once, above or beside the table ("1–25 of 248"), never in two places.

---

## 9. Navigation & information architecture

- **Sidebar depth is 2.** Group label → item. No third level, no accordions inside the sidebar.
- A top-level item is earned by being **a place users go, not a thing they do**. Actions are buttons; places are nav items. Max 7 items per group, max 3 groups.
- **Naming:** plural nouns for collections ("Projects"), singular for a single surface ("Dashboard", "Settings"). Never verbs in the sidebar.
- **Breadcrumbs** appear only when a page has a parent that is itself a page. Two levels shown, current page not a link.
- **A record has exactly one canonical URL.** A drawer or preview is an additional view of it, never a replacement, and never the only way to reach it.
- **Settings** is the last group; the user/account menu lives in the sidebar footer, not in the page header.

---

## 10. State completeness contract

An element is not finished until every state exists.

**Interactive elements — 8 states:** default · hover · focus (3px blue ring) · active · disabled (50% opacity, cursor not-allowed) · loading (in-control spinner, label stays) · error · read-only (no border, no affordance).

**Data zones — 6 states:** empty first-use · empty after filters · loading (skeleton in real geometry) · error (retry action) · partial or stale (banner naming the staleness) · permission-denied (explain who to ask, no dead-end).

A screen delivered without its empty, loading and error states is incomplete — say so in handoff rather than shipping the happy path alone.

---

## 11. Form & save semantics

- **Default model: explicit save.** One primary Save/Create in the action bar; nothing persists until it is pressed. Autosave only for documents; per-section save only in Settings — and never two models in one app.
- **Validate on blur**, never on keystroke. Re-validate on submit. Clear an error the moment the field becomes valid.
- **Errors** are inline under the field, plus a summary at the top **only** after a failed submit. Never a toast for a validation error.
- **Mark required**, not optional. Helper text is permanent; error text replaces nothing — it is added beneath.
- **Unsaved changes:** navigating away or closing a drawer with a dirty form opens a confirm Modal ("Discard changes?" · Discard danger / Keep editing secondary).
- **Keyboard:** first field autofocused, Enter submits single-column forms, Esc closes drawers and modals, Cmd/Ctrl+Enter submits a textarea form.
- **Disabled Save** is not a validation strategy — leave it enabled and show errors on submit.

---

## 12. Latency & feedback budget

| Elapsed | Response |
|---|---|
| < 100ms | Nothing. Just apply the change. |
| 100–300ms | Optimistic update; roll back with a danger toast on failure. |
| 300ms – 1s | Skeleton for a zone, in-control spinner for a control. |
| 1 – 3s | Skeleton plus a "Loading…" label. |
| > 3s | Determinate `ProgressBar` with a step name and a Cancel. |
| Any success worth confirming | Toast, 4s, with Undo when reversible (8s window). |
| Any destructive irreversible act | Confirm Modal before, toast after. |

Never move focus or reflow content when data lands. Never block the whole page for a change that affects one zone.

---

## 13. Layering, icons and copy

**Layer order (z-index tokens, bottom → top):** page content → sticky table header → sidebar → dropdown → popover → tooltip → drawer → modal backdrop → modal → toast. Two layers of the same kind never stack — opening a modal from a modal is a bug.

**Action → icon map (one icon per action, no synonyms):** create `plus` · edit `edit` · delete `trash` · duplicate `copy` · search `search` · filter `filter` · sort `sort-asc`/`sort-desc` · export/download `download` · import/upload `upload` · refresh `refresh` · row overflow `more-vertical` · toolbar overflow `more` · settings `settings` · close `close` · confirm `check` · external `external-link` · help `help-circle`. Icon-only controls are allowed in table rows and toolbars only, and always carry an `ariaLabel` plus a `Tooltip`.

**Copy contract:** button verb matches the object noun ("New project" → creates a Project). Page title ≤ 40 chars, description ≤ 120, badge ≤ 16, table cell ≤ 40 before truncation, toast ≤ 80, tooltip ≤ 40. Sentence case throughout. No exclamation marks, no "Oops", no first person.

---

## 14. The decision ledger

Rules cover the general case; a product accumulates specifics. Keep a short table in the app's own repo and append to it **every** time a new pattern is chosen — this is what keeps consistency after this file stops being new.

| Decision | Made | Where it applies |
|---|---|---|
| A project row opens the detail page, never a drawer | 2026-08-24 | Projects list, search results |
| Save model is explicit save | 2026-08-24 | All forms except Settings |
| _(append)_ | | |

Two rules about the ledger: an entry is a sentence, not a paragraph; and if a new screen needs a pattern that contradicts an entry, change the entry and the older screens — do not fork the pattern.

---

## 15. How to apply this file

- **Design agent (mocks, HTML, slides):** read §0, pick the blueprint from §4, compose from the golden screens in `Norager UI Rules.dc.html`, then run §5 before returning.
- **Coding agent (Angular):** the same laws, expressed as `nor-page-layout` / `nor-detail-layout` / `nor-guided-layout` + Sections. Prefer a Section over a hand-built zone; prefer a layout over a hand-built grid.
- **Reviewing a screen:** §5 is the review script. Cite rule numbers in review comments ("L8: rail missing") so the vocabulary stays shared.
