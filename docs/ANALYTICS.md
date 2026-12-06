# Analytics

Anonymous, aggregate usage data from Epcot Events, sent through [PostHog](https://posthog.com).
The source of truth for the numbers is the PostHog project dashboard; `docs/studio.html`'s
Insights tab reads a summary of the same data client-side (see below).

## Why PostHog

Chosen over TelemetryDeck for cost headroom at an early launch that may grow: PostHog's free tier
is 1,000,000 events/month against TelemetryDeck's 50,000/month, and paid usage beyond that scales
gradually rather than jumping to a flat tier. It's also open-source and self-hostable, so outgrowing
the SaaS plan is a config change, not a rewrite. No server of this project's own is involved —
`src/epcot_fw` and the Postgres database are untouched by any of this.

Autocapture and session replay are off in `AnalyticsService.swift`. The app only ever sends the
named events below — nothing ambient.

## Privacy

- Every event goes through `AnalyticsTracking` (`Epcot Events/Epcot Events/Model/AnalyticsService.swift`),
  never the PostHog SDK directly, so the vendor could change later without touching a call site.
- Payloads are counts, ids, and enum-like strings only — **never** user-authored text (note bodies,
  task titles).
- Settings → Privacy → "Share Analytics" (on by default) is checked on every event; turning it off
  stops new events immediately, no restart needed.
- PostHog's default anonymous, per-install identifier is used — not IDFA — so no App Tracking
  Transparency prompt is required.

## Events

| Event | Fired when | Payload | Source |
|---|---|---|---|
| `session.started` | Cold launch, or resume after 5+ minutes inactive | — | `ContentView.swift` |
| `session.ended` | App goes inactive/background | `durationSeconds` | `ContentView.swift` |
| `screen.viewed` | A pushed page appears | `screen` (see list below) | `.trackScreen(_:)`, applied per page |
| `wishlist.itemAdded` | A dish is favorited | `wishlistCount` (count after the change) | `FestivalStore.addFavorite` |
| `wishlist.itemRemoved` | A dish is unfavorited | `wishlistCount` | `FestivalStore.removeFavorite` |
| `note.created` | A blank note gets its first content | — | `PlannerStore.updateNote` |
| `note.deleted` | A note with content is deleted | — | `PlannerStore.deleteNote` |
| `task.added` | A favorite is promoted to a Plans task | — | `PlannerStore.toggleTask` |
| `task.completed` | A task is checked off | — | `PlannerStore.setComplete` |
| `itinerary.saved` | A newly generated route is filed (not the idempotent re-file on re-appearance) | `stopCount` | `ItineraryHistoryStore.record` |
| `itinerary.deleted` | A saved itinerary is removed | — | `ItineraryHistoryStore.delete` |
| `feedback.sent` | A feedback message is handed off (mail sent, or `mailto:` opened successfully) | `category` (`bug` \| `idea`) | `FeedbackComposerView.send` |

`screen.viewed`'s `screen` values in use today: `Wishlist`, `Plans`, `Notes`, `NoteDetail`,
`Itinerary`, `ItineraryHistory`, `Settings`, `Filters`, `AppIcon`, `Premium`, `About`, `Feedback`.
The root map + sheet home isn't tracked as a screen — it's always visible, not a navigation event.

Keep this table in sync when a new page or mutation point is added. If it drifts, the numbers in
Studio stop meaning what this file says they mean.

## Studio's App insights

Studio has an **App insights** dialog (⋯ menu → *App insights*) that reads a handful of aggregates
back from PostHog's Query API: active devices (7 and 30 days), average session length, average
wishlist size, wishlist adds, notes created, itineraries saved, tasks added, feedback sent, and the
top screens, all over the trailing 30 days.

**It lives in the template, not the page.** `docs/studio.html` is a build output, so the dialog is
defined in `tools/data_ledger/build_studio.py`. Editing `studio.html` directly gets overwritten by
the next rebuild (that is how the first version of this was lost).

The first time it's opened it asks for a PostHog project ID, a region (US or EU), and a **read-only
personal API key** (Settings → Personal API keys, with read access to *Query* only, scoped to this
one project). They're saved in the same browser-only store as the GitHub token and Claude key
(`epcot-studio-secrets-v1` in `localStorage`), so they're never in an export and never in the page.
**Never put the key in the HTML itself**: `docs/studio.html` is published to GitHub Pages with no
auth (see `docs/WORKFLOW.md`), so anything baked into the page is visible to anyone with the URL.

The queries are HogQL strings at the top of the insights block in `build_studio.py`. If a number
shows `-`, the matching event hasn't been sent yet. To re-point Studio at a different project,
use *Forget key* in the dialog and connect again.
