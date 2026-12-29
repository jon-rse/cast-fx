# Cast FX — notes for agents

## What app do

Static web page. Show films that actors and crew share. Data from Wikidata.

## Shape

- One file: `index.html`. Markup, CSS, JS all inside. Keep it that way.
- No build. No bundler. No npm. No test suite.
- Only dependency: D3 v7 from CDN, in `<head>`.
- Deploy: push to `main`. Workflow `.github/workflows/pages.yml` push to GitHub Pages.
- Run local: `python3 -m http.server 8000`, then open `http://localhost:8000/`.
  `file://` break the fetch calls.

## Code map (`index.html`)

- Top of `<style>`: CSS vars. Light, dark by media query, dark by `data-theme`.
  Change a color? Change all three block.
- `ROLES` const: the 5 credit roles (cast, director, writer, producer,
  cinematographer) with Wikidata property. Add role here, not in query text.
- `sparql()` / `runSparql()`: all query go through here. Cap 4 parallel query —
  Wikidata throttle. Query over 4000 char go POST, else GET.
- Sections marked by `// ---------- Name ----------` comment: Search, Cast,
  Actor mode, Graph model, Rendering, Timeline, Network, Shareable URLs.
- `state`: movie, focus, cast, selected, filmographies, casts. Two Map act as cache.
  Do not refetch what cache hold.
- `navId`: bump on every movie/actor switch. Async load must check it and bail when
  stale. Keep that check when you add async work.

## Rules

- Max 8 selected people. Color slot `--s1`..`--s8`, overflow use `--s-other`.
- All ID is Wikidata QID. IMDb link come from property P345. No P345, no link.
- URL state: `?m=<movie QID>` or `?p=<person QID>`, plus `&a=<QID>,…` for selection.
  Change state shape? Update `syncUrl()` and `applyUrl()` together.
- Escape every string from Wikidata with `esc()` before it go in HTML.
- Follow the pattern already in file. No framework. No new dependency.

## Text style

Human text (README, comment, commit message) in ASD-STE100 Simplified Technical
English. Short sentence. Active voice. One word, one meaning.
