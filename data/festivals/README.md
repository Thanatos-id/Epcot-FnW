# Festivals the crawl can't reach yet

The database and `data/manual/` describe one festival: Food & Wine. Each
folder here holds another festival, researched by hand, as files:

| Folder | Edition | Built from |
|---|---|---|
| `festival-of-the-arts/` | 2027 (Jan 15 – Mar 1) | Disney's official 2027 Foodie Guide (published Dec 29), Disney's posted 2027 prices |
| `flower-and-garden/` | 2027 (Mar 10 – May 31) | Disney's 2026 Foodie Guide, 2026 prices |
| `festival-of-the-holidays/` | 2026 (Nov 27 – Dec 30) | Disney's official 2026 Foodie Guide (published Nov 12), no prices yet |

Flower & Garden is the last edition's menu, standing in until Disney publishes
the next one. Arts and Holidays are their festivals' own official menus: their
`menu_season` equals their `year`, so the guides' "New!" marks are kept as
`is_new_this_year`. The files in each folder:

| File | What it is |
|---|---|
| `festival.json` | Name, dates, the sources the research came from, and what is still unconfirmed |
| `booths.json` | Booths, in the same shape as `data/manual/booth_locations.json`, plus a `public_id` |
| `menu_items.json` | Dishes, in the same shape as `data/manual/menu_items.json`, plus `public_id`, `status`, `stroll` and `sources` |

**Why files rather than a database row.** `epcot_fw.festival.current_festival`
chooses the festival every crawl and every export runs against: the running
one, otherwise the next one to start. A Holidays row seeded now would take
over the daily refresh the morning after Food & Wine closes on Nov 21, and
point the Food & Wine source adapters at it. Nothing here touches the
database, `data/manual/` or the single-festival feed (`docs/v1/snapshot.json`).

## Publishing to the app

Each folder is published as its own snapshot, beside an index of all four
festivals (see `docs/CLIENT_API.md`, "More than one festival"):

```bash
epcot-fw festival feed
git add docs/v1/ && git commit && git push
```

It needs no database. Three fields in `festival.json` are what the app's
festival picker shows:

- `short_name`: the name in the picker ("Festival of the Holidays").
- `typical_dates`: when the festival usually runs, as display text.
- `menu_season`: the year these menus come from. While it is earlier than
  `year` the app says "Showing 2025 menus". **Set it to `year` when the new
  edition's menus go in**, and the app says the menus are up to date.

## Working on one

- **The Studio** (`docs/studio.html`) shows each folder as a festival in the
  switcher, and you can edit it. Its edits, pins and photos are saved in the
  browser under their own key, so they never mix with Food & Wine's.
- **`epcot-fw studio publish <file>`** takes a changeset from one of these
  festivals all the way to a pushed commit, with no database: it rehearses
  the changeset on a copy, checks nothing would be skipped or lost, then
  writes this folder, the app's feed under `docs/v1/` and the Studio's
  embedded copy. `--dry-run` only runs the checks. See `docs/WORKFLOW.md`.
- **`epcot-fw studio apply <file>`** is the first of those steps by itself. It
  reads the changeset's `festival` key and writes the changes back into that
  folder: field edits, renames, added and deleted rows, pins, and a dish's
  `status` and `stroll`. It publishes photos to `docs/dish-photos/` the same
  way as for Food & Wine. It does not resolve anything.

## Suggested pins

`pin_suggestions.json` holds positions worked out for booths nobody has pinned
yet. They are not data: the app's feed never sees them. The Studio lists them
under **Suggested pins**, and accepting one there makes it an ordinary pending
pin that goes live on Publish. A suggestion stops showing once its booth has a
`mapped` pin. `basis` says how good each one is:

- `same-booth`: the same booth is pinned in another festival.
- `same-spot`: a different booth, pinned in another festival, at the same spot
  by the festival maps or Disney's "Location:" line.
- `openstreetmap`: the venue is on OpenStreetMap (© OpenStreetMap contributors).
- `nearby`: the closest known booth to where the festival map draws this one.
  Expect it to be 10 to 30 m off.

The festival-map ones came from photos of the 2026 maps on the park's signs.
All the maps use one drawing, so lining them up shows which Food & Wine booth
stood where. Predicting Food & Wine's own pins that way was 13 m off in the
median and 28 m at worst.

## Photos

```bash
epcot-fw festival photos <folder> --confirm-tos --dry-run
```

Reads the Disney Parks Blog Foodie Guides listed under `photo_pages` in
`festival.json`, newest season first. It matches each photo's alt text to a
dish already on the menu, at the pipeline's usual auto-merge confidence, and
writes `image_url` and `image_source` into `menu_items.json`. The photos are
linked rather than copied, and credited to Disney Parks Blog with their
season and guide.

- It never replaces a photo it didn't place, such as one published from the
  Studio.
- It replaces one of its own only when a newer guide has the same dish. When
  Disney publishes the 2026 guide, add it to `photo_pages` and run it again.
- Near misses and photos that match no dish are printed, not guessed at.
  Booth group shots and Disney's occasional mislabelled photo end up there.
- It reads both of the layouts Disney has used: a run of photos above each
  "… Menu" heading, and a card per dish below it.
- `photo_pages` can also list an Internet Archive copy of a past year's
  guide (`https://web.archive.org/web/<timestamp>/<url>`). Disney rewrites one
  guide page per festival each year, so that's the only place last year's
  photos survive. Disney's original image is linked while it still loads, and
  the Archive's copy otherwise. In practice, guides before 2026 (2025 for
  Holidays) show one group photo per booth rather than one per dish, so
  they add nothing. `photo_pages_older` in each `festival.json` records what
  was checked.

Disney Food Blog and AllEars, where the Food & Wine photos came from, now
answer automated requests with a Cloudflare bot challenge. This project
doesn't try to get past that.

## Fields only these files have

- `status` (dishes) says how sure the research is that a dish is on the
  coming festival's menu: `<year>-menu` (it was on that year's menu),
  `likely-<year>` or `confirmed-<year>`. The Studio
  shows it as a label. A changeset can set it; until the Studio has a control
  for it, change it here by hand when a source confirms a dish.
- `price_note` (dishes) is shown in place of a price while a dish has none:
  "Coming soon" for the Holidays 2026 menu, since Disney's guides publish no
  prices. The Studio shows it as the price box's placeholder, and the app's feed
  carries it as `price_note` on a dish whose `price_usd` is null. Entering a
  price makes it say nothing more.
- `stroll` (dishes) marks a dish in the festival's food stroll. The stroll's
  name is `stroll_label` in `festival.json`: Cookie Stroll for Holidays, Garden
  Graze for Flower & Garden, Wonderful Walk for Arts.
- `pinned_from` (booths) says which other festival's booth a coordinate was
  borrowed from. It is dropped as soon as a pin is placed for this booth.
- `sources` lists keys into `festival.json`'s `sources`.
- `image_source` (dishes) is `{credit, site, season, page_url, via}`, the
  shape the database festival's photo credits take.
- `origin` is `curated` on rows added in the Studio. A row without it came
  from the research.
