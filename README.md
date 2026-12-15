# Cardz web

The website for Cardz (Windows, the Mac, the iPhone and the iPad) and Cardz Lite (Windows): the home page, the game pages,
the deck gallery, Sandbox, Make a game, and the privacy policy.

## Run locally

This is a dependency-free static site. From the repository root:

```powershell
python -m http.server 4173
```

Then open <http://localhost:4173>.

If the page stops reflecting what is on disk, that server is why: it sends
`Last-Modified` and no `Cache-Control`, so the browser caches on a heuristic of
roughly a tenth of the file's age — a file untouched for a fortnight is held for
over a day. `devserve.py` is the same server with caching off, and takes the same
port:

```powershell
python devserve.py 4173
```

## The game pages are generated

`games/<slug>/index.html` and the index roster are built from
`data/games.json` — a projection of the app's own preset catalog, so the site
cannot disagree with Cardz about which games exist or what their rules say.
Everything else on the site is hand-written and stays that way.

Each page's board diagram (`diagram.mjs`) is drawn to scale from the same file's
depot coordinates — no screenshot, so it cannot fall out of date with the game.

```powershell
node build.mjs      # no dependencies; rewrites games/, decks.html and the marked regions of the hand-written pages
```

`data/games.json` comes from the app repo and is refreshed there, whenever you
like — it is deliberately not tied to a Store release:

```powershell
..\cardz-win\scripts\export-games.ps1
```

`data/roster.json` is the editorial half: display order, the website-voice
taglines, which games wear a *New* badge, and which are *Cardz originals* —
invented for Cardz rather than handed down, marked on their card and their page. The build **fails** if
`games.json` contains a game `roster.json` never mentions, so a new release
cannot quietly go missing from the site.

`decks.html` is generated the same way, from `data/decks.json` (editorial) plus
`assets/decks/*.webp` — three-card fans composited by cardz-win's
`scripts/build-deck-gallery.mjs`. Run that when a deck's art changes.

Its card art comes from two places. Most decks ship their cards as PNGs, so the
fan is cut straight from those. The rest — the procedural decks, which have no
art on disk, and the hybrids, whose art carries no rank index because the app
draws that on top — are rendered by the app itself first:

```powershell
# from cardz-win
.\scripts\run.ps1 -ExportDecks dist\deck-export
node .\scripts\build-deck-gallery.mjs --rendered dist\deck-export
```

`-ExportDecks` builds and launches the app, which draws the cards, writes them
and exits without opening a window. The script waits for that and lists what was
written.

The same script also cuts the single cards in `assets/cards/`, which decorate the
home page's hero and sandbox sections. Those used to be CSS rectangles with a
glyph in them.

`assets/ornament/*-court-band.webp` — the ornamental rules that divide the home
page's sections — are cut the same way, from the band a two-headed court draws
across its own mirror line:

```powershell
node ..\cardz-win\scripts\build-ornament-band.mjs
```

Each is a run of that band beside its own mirror image, so the tile's two edges
are identical and `repeat-x` shows no seam. Only Felt House and Valhalla qualify;
the script's header says why the other decks do not.

`assets/screenshots/*.webp` are captures from cardz-win's
`docs/screenshots/store/`, converted without cropping. The first ten there are the
Store set; captures numbered past ten are this site's alone. A game's capture is
named once, as `capture` in `data/roster.json` (the file, and the deck it shows):
the import converts it, and `build.mjs` puts it at the top of the game's page and
on its card in the games index. The home page's tiles and Sandbox shot are picked
by hand. The import runs from this repo and needs Pillow:

```powershell
python scripts\import-screenshots.py
```

It names its sources by filename, so a renamed capture fails the import rather
than being picked up. cardz-win's `docs/screenshots/store/shot-list.md` lists
every capture, taken and planned.

## One header and footer

The hand-written pages (`index.html`, `lite.html`, `sandbox.html`,
`make-a-game.html`, `privacy.html`) carry `<!-- build:header -->` and
`<!-- build:footer -->` regions that `build.mjs` fills from the same `NAV` list
the generated pages use, so the navigation is written once. Edit it there, not in
a page.

## Languages

The site is built in English, French, Brazilian Portuguese and Spanish: English at
the root, the others under `fr/`, `pt/` and `es/`, all written by `node build.mjs`.
The translations are kept apart from the code, the way .NET keeps them in
satellite assemblies: English stays where it is written, inline in `build.mjs` and
in the hand-written pages, and each language is a folder under `locales/` that the
build reads beside it. `i18n.mjs` has the details; in short:

- `locales/<code>/site.json` is what `build.mjs` writes (chrome, game pages, decks),
  `roster.json` and `decks.json` translate the editorial files by slug, and
  `pages/<page>.json` a hand-written page.
- Each entry is `{ "en": …, "text": … }`: the English it was translated from, and
  the translation. When the English in the code changes, the build reports the
  entry as stale until someone reads it again. `text: null` is not translated yet.
- A missing string falls back to English and the build lists it. A hand-written
  page is in a language's own words only once every string it marks is
  translated; until then the language still has the page, with its own header and
  footer around the English (marked `lang="en"`, under a line saying the page
  is only in English, and naming the English page as canonical), so a link never drops a reader's language.
- A hand-written page marks its prose with `data-l10n="key"` (an element's
  content) and `data-l10n-alt="key"`, `data-l10n-content="key"` and the like (an
  attribute). Nothing else reads the marks.
- Every page has a language menu in the header (a globe and the language's
  code; on a phone, the end of the nav row). Each
  language links to this page in it, or to its home page when it has no
  translation of this page.
- Nothing redirects. On an English page, `languages.js` offers a reader whose
  browser prefers French, Portuguese or Spanish a bar above the header, in that
  language. Choosing a language anywhere, or closing the bar, is remembered on the
  device (`cardz-language` in local storage), and the bar does not come back.
- The rules, variant names and axes come from the app: cardz-win's
  `export-games.ps1` writes `data/games.<code>.json` beside `games.json`. A game
  a language's file lacks keeps only its English page.

After changing English the build asks for, or marking a new string on a page:

```powershell
node build.mjs --sync   # adds new keys with text: null, marks changed ones stale, drops unused ones
```

Then fill in `text` and build again. Make a game and Privacy are English inside
every language's header and footer: Make a game is the design reference, which
changes often and which authors and agents read in English, and Privacy has no
translation yet. The design files themselves are English too.

## Make a game is half generated

`make-a-game.html` is hand-written around marked regions that `build.mjs`
fills: besides its header and footer, the reference's table of contents and the
reference itself, rendered from `data/rule-vocabulary.md`. That file is the app
repo's `docs/rule-vocabulary.md` byte for byte — the same document Cardz serves to
AI agents — so the page cannot describe a design format the app does not read.
The build fails if the kit is missing.

The kit comes from the app repo, on its own cadence like `games.json`:

```powershell
..\cardz-win\scripts\export-design-kit.ps1
```

It writes `data/rule-vocabulary.md`, `data/design-kit.json` (the extra games and
built-ins lists), `designs/*.cardz` (the extra games, each checked to import before it
is written) and `data/design-source/*.json` (a built-in game's design file, which its
page shows under *Read its design file*; which games get one is the export's call).

Extra games are solitaires that are not built into Cardz, kept in cardz-win's
`extras/` folder. The same games reach `data/games.json` with `"inApp": false`, so
they get game pages like the rest, with a download button in place of the Store
link, and the same card as any other game in the games index, `games/index.html`,
under Extra games (`games/#extras`, where Make a game points). The build fails if
a page would offer a design file the kit did not write, so run both exports after
an extra changes.

See `docs/website-plan.md` in the app repo for why it is built this way and
what comes next (headless board renders). Its "Refreshing the
site" section lists every export in one table: what each writes, what it needs,
and when to run it.

## Deploy

The site can be deployed as-is to Netlify, Cloudflare Pages, or any static host.
For GitHub Pages, publish the `main` branch from the repository root. The
`.nojekyll` marker keeps the site on the direct static-file path.

GitHub Pages lets a browser keep each file for ten minutes, so `build.mjs` links
`styles.css`, `deck.js`, `languages.js` and `mode-demos.js` with a fingerprint of
their contents (`styles.css?v=3f2a9c1b`). A page then always loads the stylesheet
and scripts it was built with. Change one of them, and run `node build.mjs` before
committing so every page picks up the new fingerprint.
