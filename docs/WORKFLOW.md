# Correcting the database

The loop from opening `studio.html` to seeing the change on the published
site. Everything here runs from the repo root with the project's venv
active:

```bash
cd /Users/robluke/Documents/Code/Epcot
source .venv/bin/activate
```

That is this machine's checkout; anywhere else, substitute it. The prompt is
how you know it took — it reads `(.venv) … Epcot %` afterwards. Without the
venv, `epcot-fw` is not on your PATH and none of the commands below resolve,
and a `cd` that failed leaves the rest of them running somewhere else.

## From the Studio: Publish

With a GitHub token saved under **⋯ → Connections**, the studio's primary
button reads **Publish** instead of Export, and nothing below this section is
needed for Arts, Flower & Garden or Holidays.

1. **Publish** opens a preview of every change: each field as it was and as it
   will be, plus adds, deletes, photos and pins.
2. Confirming pushes one branch to GitHub, `studio/publish-<id>`, holding the
   changeset. The page never writes to `main`.
3. `.github/workflows/studio-publish.yml` runs main's own code on it: the same
   checks as the command below, then the whole test suite, then a commit to
   `main`. Pages publishes about a minute later.
4. The studio shows each stage, then **Published**. When the update notice
   appears, **Reload**: the edits that landed clear by themselves.

**Check only** runs every check on GitHub and publishes nothing. **⋯ → Publish
history** lists what has been published and can undo one publish; an undo is
refused if the same dishes have been edited again since.

A refused or failed publish changes nothing, says why in the studio, and
leaves your edits where they were. A Food & Wine publish is only checked on
GitHub: it has to resolve in the database, so it waits for the Mac.

The token: fine-grained, this repository only, **Contents: Read and write** and
nothing else, with an expiry. It is kept in that browser's storage, apart
from your edits, and is never part of an export.

## The assistant

With a Claude API key saved under **⋯ → Connections** (use a key from its own
workspace with a monthly spend limit), the top bar gets **Assistant** (on a phone it is in the **⋯** menu): Audit,
Price check, Import a menu, Bulk edit, and Photos & copy, for one booth or the
whole festival. It proposes edits, and you accept or reject each one. An
accepted proposal is a normal pending edit, published with everything else.
Most runs cost a few cents to about $0.30, and the panel shows each run's cost.

When Disney publishes a festival's new Foodie Guide, **Import a menu** with
the guide's link is the quickest way to update it: review the proposals,
accept, then Publish.

Disney's guides carry no prices. Once the priced menus are posted, around
opening, **Price check** finds them: Claude searches the web, reads at least
three sites, and proposes a price only where the sites agree. Dishes nobody
has priced yet, and dishes where the sites disagree, are left alone, and
**What the sources said** shows every site's price for each dish. Accept,
then Publish. A whole festival takes a few minutes and about $1-2; one booth
is quicker. Run it again later in the festival to pick up late prices and
price changes.

## The short way

After **Export** in the studio, one command does everything below it on this
page:

```bash
epcot-fw studio publish --dry-run "$(ls -t ~/Downloads/epcot-changeset-*.json | head -1)"
```

```bash
epcot-fw studio publish "$(ls -t ~/Downloads/epcot-changeset-*.json | head -1)"
```

The first runs the checks and writes nothing. The second applies the
changeset, rebuilds what it affects, commits on the current branch and pushes
it. GitHub Pages serves `main`, so run it there for the change to go live.

It refuses, and says why, when:

- anything in the changeset could not be applied (a skipped entry is an edit
  that would silently not happen);
- a booth or dish would disappear that the changeset did not delete;
- two rows could not be told apart, or a dish's booth is missing from the feed.

A refused publish of Arts, Flower & Garden or Holidays writes nothing at all:
the changeset is rehearsed on a copy first. Those three need no database. A
Food & Wine changeset resolves in Postgres, so it only publishes on the
machine that has it; its guard allows the few rows a crawl may have retired
since the last export, and refuses a publish that would lose more.

`--no-commit` applies and rebuilds but leaves the result for you to look at;
`--no-push` commits without pushing.

The numbered steps below are what that command does, and how to do any one
of them by hand.

## 1. Work in the studio

Open `docs/studio.html` — off disk, or the published copy. Pick a booth on
the left and its whole menu opens on the right: titles, descriptions,
prices, categories and dietary tags editable in place, a photo attachable
per dish, the booth placeable from the map drawer (**Edit pin** → click →
**Save location**), and dishes or booths addable by hand where the crawl
found none.

Where a festival has suggested pins, **Suggested pins** above the booth list
opens them for review: accept, skip, or check one on the map first. An
accepted pin is a pending edit like any other until you publish.

Edits stay in the browser until exported, so the list can be worked through
across several sittings. Photos are held in IndexedDB rather than
localStorage — a handful of camera-roll shots is past that quota — which
means clearing site data for the page loses anything not yet exported.

Finish with **Export** → **Download changeset**. The file lands in
`~/Downloads` as `epcot-changeset-<timestamp>.json`.

An export is the whole of what the browser is holding, not the part added
since the last one. Exporting twice and applying only the newer is
therefore safe — it already contains everything the earlier one did — and
there is no need to apply them in order or to apply every file. What ends
the edits is **Discard all**, or applying them and clearing the page's
storage; a download on its own leaves them exactly where they were.

## 2. Look before applying

```bash
epcot-fw studio apply --dry-run "$(ls -t ~/Downloads/epcot-changeset-*.json | head -1)"
```

Picks the newest changeset and writes nothing. Two things to read it for:
the `skipped` lines (see [When something doesn't land](#when-something-doesnt-land)),
and whether the file it chose is the one you meant. `ls -t` takes the newest
in `~/Downloads`, which is only the right file if nothing else landed there
after your export — an old changeset from a previous round would apply
cleanly and quietly undo whatever has changed since.

## 3. Apply it

```bash
epcot-fw studio apply "$(ls -t ~/Downloads/epcot-changeset-*.json | head -1)"
```

Decodes attached photos into `docs/dish-photos/`, rewrites their URLs to the
published Pages path, merges the rest into `data/manual/menu_items.json` and
`data/manual/booth_locations.json`, then stages and re-resolves.

**`epcot-fw manual` is not needed afterwards** — this command already does
it. Everything lands under the `manual` source at `priority_rank 0`, so it
beats every crawled source and survives the next refresh.

**A changeset from Arts, Flower & Garden or Holidays goes somewhere else.**
Its file is named after the festival, for example
`epcot-changeset-festival-of-the-holidays-…json`, and carries
`"festival": "<key>"`. The same command writes it back into
`data/festivals/<key>/`. It doesn't touch the
database or `data/manual/`, and doesn't resolve anything. The `--dry-run`
output names the folder. Afterwards, rebuild the page with
`python tools/data_ledger/build_artifact.py` and commit that folder.

## 4. Let this season's photos win

```bash
epcot-fw images promote
```

`backfill-images` stages photos found in prior seasons into the curated file
at rank 0, which outranks every later observation permanently. That is free
while the current season has no photos of its own and stops being free the
moment it does: the dish shows last year's plate while an actual photo of
what is being served today sits underneath it, selected against.

This clears the historical value wherever a current-season one has arrived,
and only then. A photo published from the studio is left alone whatever the
crawl finds — that is an answer, not a stand-in. Safe to run every time; it
reports `0` when there is nothing to do.

## 5. Rebuild the pages

Three commands, in this order:

```bash
python tools/data_ledger/export_snapshot.py
python tools/data_ledger/fetch_images.py
python tools/data_ledger/build_artifact.py
```

**The middle one is not optional.** `export_snapshot` writes a snapshot with
no image data, `fetch_images` inlines the photos, `build_artifact` renders
the pages. Skipping it strips every photo from the studio and the ledger and
takes the page from megabytes to a couple of hundred kilobytes — which looks
like a successful build.

## 6. Check what changed

```bash
git status --short
```

A normal round touches:

| Path | Why |
|---|---|
| `data/manual/menu_items.json` | dish corrections and photo URLs |
| `data/manual/booth_locations.json` | pins and booth fields |
| `docs/dish-photos/` | photos attached in the studio (new on the first one) |
| `docs/index.html`, `docs/studio.html`, `docs/survey.html` | rebuilt pages |
| `docs/v1/snapshot.json` | the feed the phone app reads |
| `tools/data_ledger/ledger_history.json` | one row per snapshot whose metrics moved |

`tools/data_ledger/epcot_db_snapshot.json` is gitignored — it is a build
input, regenerated from the database, and carries megabytes of inlined
image data.

## 7. Commit and publish

```bash
git add data/manual docs tools/data_ledger/ledger_history.json
git commit -m "Studio: what you corrected"
git push
```

GitHub Pages serves **`main`**, so work done on a branch is not published
until it gets there — merge it, or open a pull request and merge that. Pages
takes a minute or so, then the change is live at
`https://thanatos-id.github.io/Epcot-FnW/studio.html`.

Add paths explicitly rather than `git add -A`: the repo root can hold a
`dish-photos/` working folder from `epcot-fw images export`, which is a
staging area for external photo processing and not something to commit.

## When something doesn't land

**`zsh: command not found: epcot-fw`** — the venv is not active. The shell
prompt says so: it reads `(.venv) … Epcot %` when it is. Run the two
commands at the top of this file and try again. Photo destinations are
anchored to the repo, so a command run from the wrong directory cannot
scatter files — but `epcot-fw` itself only exists on the PATH the venv sets,
and the `python tools/…` lines are relative to the repo root.

**`skipped … missing booth_name or name`** — a dish is only identified by
the pair, so one without both cannot be matched to anything. Usually a
hand-added dish saved without picking a booth.

**A caption-shaped dish appeared on a menu** — shouldn't happen; records
from review posts are `attach_only` and can attach a photo to a dish but
never create one. Worth reporting if it does.

**A hand-added dish disappeared after a crawl** — also shouldn't happen.
Anything added by hand carries `origin = 'curated'`, which is what excludes
it from `pipeline/reconcile.py`'s retirement pass.

**A photo you cleared came back** — clearing writes an explicit `null`,
which is an assertion and not an omission. If a later crawl supplies a new
one, clear it again, or attach your own: a studio photo always wins.

**Photos look like last year's** — run step 4, then step 5.

## The rest of the cycle

A refresh runs **daily at 03:00** (`scripts/launchd/com.epcot.foodwine.refresh.plist`).
It updates the database only; `docs/` is a build output and stays as it was
until steps 5–7 are run, which is deliberate — rebuilding rewrites
`ledger_history.json` and dirties `docs/`, and that is a thing to review and
push rather than something a 3am job should decide.

Two commands worth knowing between rounds:

```bash
epcot-fw backfill-reviews --max-pages 3   # sweep the season's DFB reviews for photos
epcot-fw ingest <url>                     # read one post you found yourself
```

Both are polite about it and stop early when the site starts returning
errors. Disney Food Blog answers a burst with 429, and pressing on is how a
source that rate-limits you becomes one that blocks you outright —
`allears.net` is what that looks like from the other side.

See also [`../data/manual/README.md`](../data/manual/README.md) for what the
curated files mean, and [`../tools/data_ledger/README.md`](../tools/data_ledger/README.md)
for how the pages are built.
