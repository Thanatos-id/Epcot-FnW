# Analytics

First-party product analytics for the Festival Planner iOS app, sent through
[PostHog](https://posthog.com) (PostHog Cloud, US). Events are tied to a hashed analytics ID — see
[Identity](#identity). The PostHog project dashboard is the source of truth for the numbers.

**Current schema: `analytics_schema = 2`.** Every event carries it as a super property; filter on it
when a chart spans the v1 → v2 change ([Schema history](#schema-history)).

## Why PostHog

Chosen over TelemetryDeck for cost headroom at an early launch that may grow: PostHog's free tier
is 1,000,000 events/month against TelemetryDeck's 50,000/month, and paid usage beyond that scales
gradually rather than jumping to a flat tier. It's also open-source and self-hostable, so outgrowing
the SaaS plan is a config change, not a rewrite.

## What the SDK does on its own

Configured in `PostHogBackend.setup` (`Epcot Events/Epcot Events/Model/AnalyticsService.swift`),
against posthog-ios 3.71.0:

| Setting | Value | Why |
|---|---|---|
| `captureApplicationLifecycleEvents` | **on** | `Application Installed`, `Application Updated`, `Application Opened`, `Application Backgrounded`. These replace the app's old `session.*` events. |
| Sessions | SDK default | Session length comes from the SDK's `$session_id`, not from an app event. |
| `personProfiles` | `.identifiedOnly` | A person profile exists only after `identify`. |
| `captureScreenViews` | off | Screens are the app's own `screen.viewed`. |
| `captureElementInteractions` | off | No UIKit autocapture. |
| `rageClickConfig.enabled` | off | On by default in 3.71.0 even with autocapture off. |
| `sessionReplay` | off | |
| `capturePushNotificationSubscriptions` / `capturePushNotificationOpened` | off | Both on by default; they swizzle the APNs and notification delegates to send PostHog the push token and opens. The app's own APNs use (CloudKit) is untouched. |
| `surveys` | off | On by default. |
| Feature-flag preload | SDK default (on) | Unused by the app; sends the same IDs to PostHog's `/flags`. |

Lifecycle events captured at setup on a **fresh install** arrive before identity is known, under the
SDK's random anonymous ID; `$identify` merges them into the person moments later. On every later
launch the SDK is already identified, so they carry the analytics ID from the start.

## Privacy

- Every event goes through `AnalyticsTracking`, never the PostHog SDK directly. Only
  `PostHogBackend` touches the SDK; previews and tests use `NoOpAnalytics` or a recording fake.
- Payloads are counts, catalog IDs (`public_id`), and enum raw values only. **Never** user-authored
  text: no note bodies, task titles, route names, or search queries (search sends the query's
  *length*). No names or email addresses.
- **Settings → About → Share Analytics** (on by default):
  - Off: `PostHogSDK.optOut()`, every `track` / `register` / `identify` / person update is gated,
    and anything waiting for `identify` is dropped. Nothing observed while off is ever sent later.
  - Back on: `optIn()`, current super properties registered as a fresh snapshot, `identify` if this
    launch hasn't, and `build_channel` / `is_premium` re-reported. No replay.
  - Caveat: events captured *before* opting out may still be delivered at the SDK's next flush
    (every 30 s or 20 events). The SDK can't drop its queue without a `reset()`, which isn't used.
- No IDFA, no ad networks, no cross-company linking, so no App Tracking Transparency prompt
  (`NSPrivacyTracking` is false). The app's privacy manifest declares Product Interaction, User ID,
  Purchase History, Device ID and Coarse Location — all **linked**, Analytics only, not tracking.
- Coarse location: PostHog derives city/country from the request IP at ingestion unless the
  project's "Discard client IP data" setting is on.

## Identity

`AnalyticsIdentity` resolves one distinct ID per install, in this order:

1. An ID already **established** on this device (Keychain, `establishedDistinctId`).
2. SHA-256 (lowercase hex, 64 chars) of the verified `AppTransaction.appTransactionID` — the same
   on every device and reinstall for one Apple Account.
3. SHA-256 of a random UUID kept in the Keychain (`distinctId`, this device only) when StoreKit
   can't verify an app transaction.

`identify` is called once per launch, after StoreKit resolves. The ID the SDK actually ends up
using is what gets established, and it's kept from then on — a fallback-first install stays on its
fallback ID even after StoreKit later verifies, rather than switching profiles. The raw
`appTransactionID` never leaves the device.

Person properties set before `identify` are held and sent right after it, so they land on the
identified person.

## Super properties (on every event)

| Property | Value |
|---|---|
| `analytics_schema` | `2` (Int) |
| `build_channel` | `debug` \| `testflight` \| `appstore` (from `AppTransaction.environment`, receipt fallback). Registered once StoreKit answers, so the first events of a launch may lack it. |
| `festival` | The festival key on show, updated on every change. |
| `is_premium` | Bool — the **verified** entitlement only (never the Debug developer override). |

## Person properties

| Property | Kind | When |
|---|---|---|
| `build_channel` | `$set` | Each launch, and on re-enabling analytics. |
| `is_premium` | `$set` | After launch's entitlement check, purchase, restore, revocation, re-enable. |
| `premium_since` | `$set_once` | `yyyy-MM-dd` (UTC) from the entitlement's `purchaseDate`, while premium. |
| `first_festival` | `$set_once` | Once per launch, for the first festival seen, only if analytics is on then. |
| `wishlist_size_bucket` | `$set` | On wishlist add/remove only: `0`, `1-2`, `3`, `4-9`, `10+`. Not set at launch. |

## Events

Names are `object.action`, camelCase, all declared in `enum AnalyticsEvent`.

### Screens and browsing

| Event | Fired when | Payload | Source |
|---|---|---|---|
| `screen.viewed` | A tracked page **appears** | `screen` (list below) | `.trackScreen(_:)` |
| `item.viewed` | A dish card is opened or paged to; once per dish per 30 s | `itemId`, `boothId`, `source`, `isWishlisted`, `category` (`MenuItem.Kind`), `priceUsd` (Double, omitted when unpriced) | `MenuItemCarousel` → `FestivalStore.recordItemViewed` |
| `booth.viewed` | A booth's menu page is pushed; once per booth per 30 s | `boothId`, `source` | `WorldShowcaseMapView.navigate` → `FestivalStore.recordBoothViewed` |
| `search.performed` | A root search rests for 1 s; once per distinct query while results stay up | `queryLength`, `resultCount`, `scope` (always `all` today) | `UnifiedSearchResults` |
| `search.resultTapped` | A search result is tapped | `itemId` or `boothId`, `position` (1-based) | `UnifiedSearchResults` |
| `filter.applied` | Filters closes with changes — one event per change | `kind` (`menuItems` \| `time` \| `dietaryHidden` \| `dietaryIncluded`), `value` (enum raw value or tag code), `isActive`, `activeFilterCount` (after closing) | `FilterPage` (`SettingsPage.swift`) |
| `festival.selected` | A festival is picked in Settings | `festival` | `FestivalStore` |
| `festival.noticeDismissed` | The other-festival notice is closed | `festival` | `FestivalStore` |

`source` for views: `map` \| `list` \| `search` \| `wishlist` (`route`, `notification`, `widget`,
`deepLink` are reserved; nothing sends them yet).

`screen` values: `Browse`, `BoothDetail`, `ItemDetail`, `Wishlist`, `Notes`, `NoteDetail`,
`Itinerary`, `Route Builder`, `Settings`, `Filters`, `AppIcon`, `Premium`, `About`, `Feedback`.

**Read screen counts as appearances, not visits.** Clearing a search shows Browse again and reports
it again; a rebuilt dish deck (rotation, a new list) reports ItemDetail again. ItemDetail is tracked
on the deck, not on each card, because the deck builds every card at once.

### Wishlist

| Event | Fired when | Payload |
|---|---|---|
| `wishlist.itemAdded` | A dish is saved | `wishlistCount` (**String**, count after), `itemId`, `boothId`, `source` |
| `wishlist.itemRemoved` | A dish is unsaved | same |
| `wishlist.limitHit` | A free 4th save is refused and the paywall raised | `wishlistCount` (String) |

`source`: `itemCard` \| `list` \| `search` — where the star or swipe was (`map`, `siri` reserved).

### Routes

| Event | Fired when | Payload | Source |
|---|---|---|---|
| `route.buildStarted` | Build Route is submitted, or Siri starts a build | `mode` (`wishlist` \| `aroundTheWorld`), `source` | `RouteBuilderSheet`, `BuildItineraryIntent` |
| `route.saved` | A **new** route is filed (never an idempotent re-file) | `stopCount` (**String**), `mode`, `routeCount` (Int, after), `source` (`app` \| `siri`) | `ItineraryHistoryStore.record`, `BuildItineraryIntent.fileRoute` |
| `route.deleted` | A route is deleted | `routeCount` (Int, after) | `ItineraryHistoryStore.delete` |
| `route.stopCompleted` | A stop is checked **on** (not unchecked, not re-checked) | `boothId` (or `itemId` if no booth), `stopIndex` (0-based), `stopCount`, `source` (`app` \| `siri`) | `ItineraryHistoryStore.setCompletion` |
| `route.shared` | The share sheet completes (not on opening) | `format` (`pdf`; `image` reserved) | `RouteDeckCard` |

The Drink Around the World route seeded on first launch counts as a `route.saved` with `source: app`.

### Notes and tasks

| Event | Fired when | Source |
|---|---|---|
| `note.created` | A blank note gets its first content | `PlannerStore.updateNote` |
| `note.deleted` | A note with content is deleted | `PlannerStore.deleteNote` |
| `task.added` | A favorite is promoted to a task | `PlannerStore.toggleTask` |
| `task.completed` | A task is checked off | `PlannerStore.setComplete` |

### Premium

| Event | Fired when | Payload |
|---|---|---|
| `paywall.viewed` | The paywall appears | `source` (`wishlistLimit` \| `notes` \| `settings` \| `appIcon`), `productId`, `displayPrice` (omitted until the product loads) |
| `purchase.started` | Right before `product.purchase()` | `productId`, `source` |
| `purchase.completed` | A verified, unrevoked purchase; **once per transaction ID per device** | `productId`, `price` (Double), `currency`, `transactionId`, `source` (paywall source, or `transactionUpdates` for Ask to Buy approvals, offer codes, and purchases from other devices) |
| `purchase.cancelled` / `purchase.pending` | The purchase sheet returns that result | `productId`, `source` |
| `purchase.failed` | Unverified, wrong product, revoked, thrown, unknown result, or a failed restore | `productId`, `source` (`restore` for restores), `reason` — a fixed case name (`unverified`, `wrongProduct`, `revoked`, `unknownResult`, or the `StoreKitError` / `Product.PurchaseError` case), never a localized message |
| `purchase.restored` | Restore finished | `found` (Bool), `productId` when found |

Dedupe for `purchase.completed` is per device (`analytics.reportedTransactionIDs` in UserDefaults),
so a purchase made on one device can be reported again by another.

### Other

| Event | Fired when | Payload | Source |
|---|---|---|---|
| `feedback.sent` | A feedback message is handed off (mail sent, or `mailto:` opened successfully) | `category` (`bug` \| `idea`) | `FeedbackComposerView` |
| `review.requested` | Apple's rating prompt was requested | `moment` | `ReviewPromptCoordinator` |

Keep these tables in sync with `enum AnalyticsEvent`. If they drift, the numbers stop meaning what
this file says they mean.

## Schema history

| `analytics_schema` | Changes |
|---|---|
| (absent) | Before `analytics_schema` existed: anonymous only, no identity or super properties. |
| 1 | Identified release. Typed payloads, super and person properties, purchase funnel, browsing, search, filters, opt-out applied to the SDK. |
| 2 | `itinerary.saved` → `route.saved`, `itinerary.deleted` → `route.deleted` (hard switch; PostHog Actions bridge old and new). New `route.buildStarted`, `route.stopCompleted`, `route.shared`. `session.started` / `session.ended` (`durationSeconds`) **removed** — use the SDK's sessions and `Application Opened` / `Application Backgrounded`. |

## Server events

The API (`src/epcot_fw`) sends a few events of its own when `POSTHOG_PROJECT_TOKEN` and
`POSTHOG_HOST` are set: `menu_items_filtered`, `festival_search_performed` (query length only), and
`snapshot_refreshed`. They describe API usage, not people, and use `snake_case` — keep them out of
app funnels.
