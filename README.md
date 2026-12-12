# Green Nook — a small plant shop, three pages

Course: **Introduction to Digital Services — DIG001IT1AE-3033 (Chengdu)**
This is the implementation of my own **Web site plan** (Green Nook, 10 December 2026):
a plant shop in Kallio, Helsinki, with three pages — Home, Plants and Care Guide.

> Three pages, mobile first, **HTML + CSS only, no JavaScript**, valid HTML5 (0 errors, 0 warnings),
> 398 kB in total including nine photos and drawings.

---

## Pages and anchors (exactly as in the plan's sitemap)

| File | Job | Sections |
|---|---|---|
| `index.html` | Home — promise, three featured plants, two arrivals, tip box, contact | `#visit` |
| `plants.html` | Plants — what is in the shop this week, sorted by type | `#foliage`, `#succulents` |
| `care.html` | Care Guide — three short guides | `#light`, `#watering`, `#humidity` |

The header carries the same three links on every page (Home · Plants · Care Guide), the logo always
returns to the home page, and on a phone the menu becomes a ☰ button. The footer repeats the address,
the opening hours, the e-mail and Instagram, as the plan requires.

## What each page contains

**Home** — hero photo across the page, the name, one sentence, two buttons (“Browse collection” →
Plants, “Read care guides” → Care Guide), three featured plant cards (photo, name, price), two
new-arrival photos with captions, the tip box (“Most foliage plants prefer bright indirect light…”),
and the contact block with address and hours.

**Plants** — two categories. Every card: photo, name, one line about light, one line about water,
price, and a label — `Easy` or `Needs attention` — plus the pot size. Three columns on a desktop,
two on a tablet, one on a phone.

**Care Guide** — three guides (light, watering, humidity & temperature). Each has a small line
drawing, a two-line summary and a numbered list of three tips, then a link back to the plants.

## Design decisions from the plan

**Colours** (five roles, no brown, as in the revised palette):

| Role | Hex | Where | Contrast |
|---|---|---|---|
| Moss green | `#4A6C59` | header, main buttons, footer | white on it 5.87:1 |
| Sage | `#739683` | cards, labels, hover | 3.03:1 — used for surfaces only, never body text |
| Pale sage | `#B8C4BB` | borders, dividers, small tags | text on it 7.32:1 |
| Paper green | `#F4F7F4` | page background | deep leaf on it 12.22:1 |
| Deep leaf | `#26332C` | all text | 12.22:1 |

**Typography** — one family, two weights: Inter Semi Bold (600) for headings at 40 px desktop /
28 px phone, Inter Regular (400) for body text at **17 px** with line height 1.6 and a measure of
about 60 characters. Nothing below 15 px.

**Effects** — slow and small, as described: links and buttons go one step darker on hover,
buttons move down 1 px when pressed (200 ms), photos fade in over 300 ms (opacity only, the layout
never moves), the phone header stays on top so the menu is always reachable. Everything stops under
`prefers-reduced-motion: reduce`.

**Accessibility** — skip link, 2 px focus ring, 44 × 44 px ☰ button and buttons, alt text naming the
plant (“Monstera deliciosa leaf with natural splits…”), care tips as real `<ol>` lists, labels that
never rely on colour alone (the word `Out`/`Easy` is always printed), contrast checked against the
surface each text sits on.

## How the plan's phone behaviour was built without JavaScript

| Plan behaviour | Implementation |
|---|---|
| ☰ menu opens the three links in a short panel | `<input type="checkbox">` + `<label>`, CSS `:checked ~ .nav` |
| Smooth jump to `#light`, `#watering`, `#humidity` | CSS `scroll-behavior: smooth` + `scroll-padding-top` |
| Cards get a thin border on hover **and** on keyboard focus | `:hover` and `:focus-within` |
| Photos fade in when they arrive | CSS `@keyframes fade-in`, 300 ms, opacity only |
| Full-width buttons on a phone | one media query at 680 px |

The one thing a static page cannot do is the “fade in when it scrolls into view” trigger — the fade
runs on load instead. That is noted here rather than faked with a script.

## Images

Seven photographs from Wikimedia Commons plus three line drawings made for this project.

| File | Subject | Original | Licence |
|---|---|---|---|
| `hero.jpg`, `sansevieria.jpg` | Sansevieria leaves | `Fleur de Sansevieria 03.jpg` | CC BY-SA 4.0 |
| `monstera.jpg` | Monstera leaf | `Monstera deliciosa` | CC0 |
| `pothos.jpg` | Epipremnum aureum ‘Marble Queen’ | `Epipremnum aureum (Marble Queen) houseplant.png` | CC BY-SA 4.0 |
| `echeveria.jpg` | Echeveria rosettes | `Carpet echeveria (Echeveria agavoides)` | CC BY-SA 2.0 |
| `calathea.jpg` | Calathea leaves | `Bunga Bintang Brasil (Calathea Loeseneri).jpg` | CC0 |
| `haworthia.jpg` | Haworthia | `Haworthia arachnoidea var. aranea.jpg` | CC BY-SA 4.0 |
| `care-light.svg`, `care-water.svg`, `care-humidity.svg` | Guide drawings | drawn for this project | — |

Every photo was cropped to 4:3 and re-compressed for the web; the whole site is 398 kB.

## Run it locally

```bash
python -m http.server 8000
# then open http://127.0.0.1:8000
```

## Publish on GitHub Pages

1. Create a new **public** repository, for example `green-nook`.
2. Choose **uploading an existing file** and drag in `index.html`, `plants.html`, `care.html`,
   `README.md`, `css/` and `images/`.
3. Commit.
4. **Settings → Pages → Source: Deploy from a branch → main, folder `/ (root)` → Save.**
5. After a minute: `https://<username>.github.io/green-nook/`.

## The two links for Moodle

```
repository: https://github.com/<username>/green-nook
page:       https://<username>.github.io/green-nook/
```
