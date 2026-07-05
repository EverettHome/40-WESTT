# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this is

**40 Westt Service Coach** — a mobile-first training PWA for front-of-house staff at a
steakhouse (40 Westt, Montréal). It teaches the menu, steak cuts, wine pairing lanes,
service standards, and etiquette, and includes a quiz/flashcard drill mode and a
shift-debrief journal. There is no backend: everything is static HTML/CSS/JS served
directly, with content baked into `app.js` as JS data literals and per-user progress
persisted in `localStorage`.

## Repo layout

```
index.html    Single page shell — all 9 views live here as <section data-view="...">
styles.css    All styling (single dark theme, CSS variables in :root, no build step)
app.js        Data (MENU, STEAK_CUTS, PAIRING_LANES, SERVICE_STANDARDS, ETIQUETTE,
              PAIRING_TARGETS, QUIZ_BANK) + all rendering/state logic
manifest.json PWA manifest (references an icons/ folder — see "Known gaps" below)
sw.js         Service worker: cache-first with network fallback, cache name "westt-coach-v1"
README.md     Currently NOT reliable documentation — see "Known gaps" below
```

There is no `package.json`, no bundler, no test runner, and no build step. This is
plain vanilla JS loaded via a single `<script src="app.js">` tag.

## Running it locally

Just serve the directory statically and open `index.html`, e.g.:

```bash
python3 -m http.server 8080
```

Opening `index.html` via `file://` mostly works too, except the service worker
registration (`sw.js`) requires `http://`/`https://` and will silently fail (caught)
under `file://`.

## Architecture of app.js

`app.js` is organized top-to-bottom as:

1. **Data blobs** (lines ~2–8): `MENU`, `STEAK_CUTS`, `PAIRING_LANES`,
   `SERVICE_STANDARDS`, `ETIQUETTE`, `PAIRING_TARGETS`, `QUIZ_BANK`. Each is one huge
   single-line JS literal (this is why the file has few, very long lines). Edit these
   with care — a single missing comma/brace breaks the whole app since it's all
   evaluated top-level, no build/lint step catches it before runtime.
2. **Derived data**: `flatMenu` (all menu items flattened with their category attached)
   and `searchableDocs` (a normalized index over menu items, steak cuts, pairing lanes,
   service standards, and etiquette, used by global search).
3. **`state`** — a single mutable object holding `currentView`, filter text, flashcard/
   drill indices, `debriefs` (loaded from `localStorage`), and `drillCount`.
4. **Render functions** — one per view (`renderMenuManual`, `renderSteaks`,
   `renderPairings`, `renderService`, `renderEtiquette`, `renderDashboard`,
   `renderDrill`, `renderFlashcard`, `renderSearch`, `renderDebriefs`). These do a full
   `innerHTML` re-render of their container from `state` + the data blobs — there is no
   virtual DOM or diffing.
5. **`init()`** wires up nav/forms/inputs, does one render pass for every view, and
   registers the service worker.

### View routing

Navigation is not URL-based (no router, no hash routes). `setView(view)` toggles
`.active` on the `<section class="view" data-view="...">` matching `view` and on the
corresponding `<button class="nav-btn" data-nav="...">` in the bottom nav. `index.html`
and the view names in `app.js` must stay in sync (`dashboard`, `menu`, `steaks`,
`pairings`, `service`, `etiquette`, `builder`, `quiz`, `search`, `debrief`).

### Persistence

Two `localStorage` keys, defined in `STORAGE_KEYS`:
- `westt-debriefs-v1` — array of saved shift-debrief entries (newest first via `unshift`)
- `westt-drill-count-v1` — running count of completed quiz drills

There is no theming/appearance persistence in the shipped app (see "Known gaps").

### XSS safety convention

Every piece of user- or data-driven text gets passed through `escapeHtml()` before
being interpolated into an `innerHTML` template string. When adding new render code or
new data fields that get displayed, keep using `escapeHtml()` — don't interpolate raw
strings into HTML.

## Data model conventions

When adding/editing menu items in `MENU`, each item follows a consistent shape used by
rendering, search, and flashcards — keep new entries consistent with existing ones:

```
name, price, publicDescription, guestFacingDescription, flavorProfile,
likelyIngredients, guestType, bestPairingLane, avoidPairingLane,
bestUpsellConnection, serviceNotes, tableLanguage, allergyModifierAwareness,
relatedItems: [...], tags: [...], id: "<category-slug>-<item-slug>"
```

`id` is a slug of `category` + `name`, used only as a stable key (not currently used
for routing/lookup elsewhere, but keep it unique and slug-consistent if you add items).

`STEAK_CUTS` entries include `cuts` (array of size options), `concept`, `tenderness`,
`richness`, `marbling`, `guestType`, `doneness`, `tableDescription`, `compare`,
`bestSides`, `bestSauces`, `bestWines`, `watchouts`.

`QUIZ_BANK` entries are either `{type:"mcq", prompt, choices:[...], answer, explain}`
or a non-mcq type rendered with a "Mark complete" button instead of choice buttons —
check `renderDrill()` before adding a new quiz type.

## Known gaps / inconsistencies (as of this writing)

- **`README.md` is not usable documentation.** It contains a stray dump of HTML/CSS/JS
  fragments (an unimplemented "theme presets / appearance panel" feature — light/dark
  mode toggle, 9 color presets, `THEME_PRESETS`, etc.) that does **not** match the
  actual shipped `index.html`, `styles.css`, or `app.js`. None of that theming code is
  wired into the real app. Don't trust README.md for architecture questions; this file
  (CLAUDE.md) reflects the real, shipped code. If you implement the appearance-panel
  feature for real, do it directly in `index.html`/`styles.css`/`app.js` and then
  rewrite `README.md` from scratch — don't try to "restore" its current content.
- **`manifest.json` and `index.html` reference an `icons/` directory**
  (`icons/icon.svg`, `icons/icon-192.png`, `icons/icon-512.png`) **that does not exist**
  in the repo. PWA installability/icons will be broken until these are added.
- No automated tests, linter, or CI exist. Verify changes by serving the directory and
  manually exercising the affected view(s) in a browser.

## Conventions to follow when editing

- Keep the "no build step" nature of the project — don't introduce a bundler,
  TypeScript, or npm dependencies unless explicitly asked; this is meant to stay a
  single `<script>` static site.
- Prefer extending the existing render-function-per-view pattern over introducing a
  new rendering approach (framework, templating library, etc.).
- Keep data literals as single-line JS objects consistent with the surrounding style
  in each `const` blob (this file's long-line formatting is intentional/existing, not
  a bug to "fix" by reformatting).
- When adding a new view: add the `<section data-view="...">` + `<button data-nav="...">`
  pair in `index.html`, a `render<View>()` function, and call it from `init()`.
