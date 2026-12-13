# PBCC App v2 Spec: Native Content from powellbuttechurch.com

Status: Draft · Owner: Tyler · Last updated: 2026-12-13

## 1. Summary

Today the app is three tabs: a WebView of `powellbuttechurch.com`, a YouTube live
screen, and a WebView of the Pushpay giving page. v2 replaces the WebViews with
native Flutter screens. Their content comes from a **scheduled scraper** that
turns the website into a versioned JSON **content bundle**. The website stays the
single source of truth: staff keep editing the site as they do now, and the app
picks up changes automatically.

### Goals
- Every feature on powellbuttechurch.com has a native equivalent, or the app
  deliberately links out to it (see §4).
- No manual content entry for the app. Site edits appear in the app within
  12 hours (or on demand).
- The app works offline with the last-known content, and works on first launch
  with no network.
- Meets App Store Guideline 4.2 (the app must do more than wrap the website).
- No secrets ship in the app binary.

### Non-goals
- A CMS or admin panel for the app.
- User accounts, logins, or member directories.
- Processing payments natively (giving goes to Pushpay; see §4.7).

> **Open item — site audit not yet done.** The site couldn't be reached from the
> environment where this spec was written. §3 lists the content types we expect,
> based on the current app and typical church sites. Each one is marked
> **[VERIFY]** until the audit in Phase 0 (§9) confirms it against the live site.
> The scraper is built to cope with this (§5.2): it discovers pages from the
> sitemap and handles any page it doesn't model specifically with a generic
> fallback, so nothing on the site is silently dropped.

## 2. Current state (v1)

| Area | Implementation | Notes |
|---|---|---|
| Home | `WebViewWidget` → `ChurchInfo.website` | Full site in a WebView; 4.2 risk |
| Live | YouTube Data API search (`eventType=live`) → `youtube_player_flutter` | API key hard-coded in `lib/config/constants.dart` |
| Give | `WebViewWidget` → Pushpay | |
| Call / Email / Share | App bar actions | Keep |
| Service reminders | `flutter_local_notifications`, weekly on Sunday | Times hard-coded |
| Deep links | `pbcc://` scheme registered | Handler is a `TODO`; links do nothing |
| Ministries, verses, socials | Hard-coded constants | Not shown in the UI; will drift from the site |

Defects that v2 must fix:
1. **API key in source.** `youtubeApiKey` ships in the binary and is in git
   history. Rotate it, and restrict the new key (see §6.3).
2. **Service names don't match.** `serviceTimes` says 10:30 = Contemporary and
   11:30 = Traditional; `notificationTimes` says the reverse. Use the scraped
   service times as the single source.
3. **Wrong time zone for reminders.** `tz.setLocalLocation` is never called, so
   `tz.local` is UTC and Sunday reminders fire at the wrong hour. Pin the zone to
   `America/Los_Angeles` (the church's time zone, not the device's).
4. The prompt promises Bible-study reminders, but none are scheduled.
5. The "Visit Our YouTube Channel" button does nothing.

## 3. Website feature inventory and content model

Each content type has a model shared by the scraper and the app (§5.4).
"Freshness" is how often the content is expected to change.

| # | Site feature | Model | Freshness | Source (preferred → fallback) | Native screen |
|---|---|---|---|---|---|
| 1 | Church identity: name, address, phone, email, map | `ChurchInfo` | Rare | Footer/contact HTML; JSON-LD `Organization`/`Church` if present | About, app bar actions |
| 2 | Service times (Sunday services, Wednesday Bible study) | `ServiceTime[]` | Rare | Home/“Visit” page HTML **[VERIFY]** | Home card, Live empty state, reminders |
| 3 | Announcements / news / featured banners | `Announcement[]` | Weekly | WP posts API or RSS → home hero/slider HTML **[VERIFY]** | Home feed |
| 4 | Events calendar | `Event[]` | Weekly | iCal/ICS feed or events plugin API (e.g. `/wp-json/tribe/events/v1/events`, Church Center, Google Calendar) → events page HTML **[VERIFY]** | Events tab |
| 5 | Sermons / messages (video, audio, notes) | `Sermon[]` | Weekly | YouTube channel RSS (`youtube.com/feeds/videos.xml?channel_id=…`, no key needed) + podcast RSS if any → sermons page HTML **[VERIFY]** | Watch tab |
| 6 | Live stream | `LiveStatus` | Real-time | See §6.3 | Watch tab |
| 7 | Ministries (Kids, Youth, Men, Women, …) | `Ministry[]` | Monthly | Ministries pages HTML **[VERIFY]** | More → Ministries |
| 8 | Staff / leadership | `StaffMember[]` | Rare | Staff page HTML **[VERIFY]** | More → Our Team |
| 9 | About / history / mission / beliefs | `Page` (rich blocks) | Rare | Page HTML | More → About, Beliefs |
| 10 | Plan a visit / what to expect / directions | `Page` + `ChurchInfo` | Rare | Page HTML | More → Plan a Visit |
| 11 | Giving | `GivingInfo` (URL, text, other ways to give) | Rare | Give page HTML; Pushpay link | Give tab |
| 12 | Contact / prayer request / connect forms | `FormLink` | Rare | Form `action`/embed URLs **[VERIFY]** | Contact screen; open the form externally (§4.8) |
| 13 | Social links | `SocialLink[]` | Rare | Header/footer icons | About, footer |
| 14 | Newsletter / bulletin (PDF, email signup) | `Document[]` / `FormLink` | Weekly | Links to PDFs / Mailchimp **[VERIFY]** | Home → Bulletin |
| 15 | Any other page not listed above | `Page` | Varies | Sitemap discovery + generic HTML → blocks | More → (auto-listed) |

Row 15 is how we guarantee every feature is covered. Any URL in the sitemap or
navigation that no specific extractor claims still gets scraped as a generic
`Page`. It appears automatically in the app's "More" menu, in the same order as
the site's navigation.

### 3.1 Schemas (summary)

```text
ContentBundle {
  schemaVersion: int            // bump on breaking change; app ignores bundles it can't read
  generatedAt: DateTime (UTC)
  sourceHash: String            // hash of normalized content; unchanged hash = no publish
  church: ChurchInfo
  serviceTimes: ServiceTime[]
  announcements: Announcement[]
  events: Event[]
  sermons: Sermon[]             // most recent 100; older ones paged from sermons-N.json
  ministries: Ministry[]
  staff: StaffMember[]
  giving: GivingInfo
  forms: FormLink[]
  socials: SocialLink[]
  documents: Document[]
  pages: Page[]
  navigation: NavItem[]         // mirrors site nav so "More" matches the website
}

ChurchInfo   { name, shortName, address{street,city,state,zip}, geo{lat,lng}?, phone, email, website, timezone }
ServiceTime  { id, name, dayOfWeek, startLocal "HH:mm", durationMin?, location?, streamed: bool, notes? }
Announcement { id, title, summary, body: Block[], imageUrl?, link?, publishedAt?, expiresAt? }
Event        { id, title, start, end?, allDay, location?, description: Block[], imageUrl?, registrationUrl?, recurrence?, ministryId?, sourceUrl }
Sermon       { id, title, speaker?, series?, date, scripture?, videoId?, audioUrl?, notesUrl?, thumbnailUrl?, durationSec? }
Ministry     { id, name, summary, body: Block[], audience?, meetingTime?, location?, contact?, imageUrl?, sourceUrl }
StaffMember  { id, name, role, bio?: Block[], email?, photoUrl?, order }
GivingInfo   { primaryUrl, provider: "pushpay", blurb: Block[], otherWays: Block[] }
FormLink     { id, title, purpose: "contact"|"prayer"|"connect"|"other", url }
SocialLink   { platform, url }
Document     { id, title, url, mime, publishedAt? }
Page         { id, slug, title, blocks: Block[], heroImageUrl?, sourceUrl, updatedAt? }
NavItem      { title, target: {type: "screen"|"page"|"external", ref}, children: NavItem[] }

Block = Heading{level,text} | Paragraph{spans} | Image{url,alt,caption?}
      | List{ordered,items} | Quote{text,cite?} | Button{label,url}
      | Video{provider,id} | Embed{url}      // unknown embed → "Open" button
Span  = {text, bold?, italic?, link?}
```

`id`s must be stable across scrapes, so favorites, notifications, and deep links
keep working. Use the source's ID when there is one (WP post ID, iCal `UID`,
YouTube video ID); otherwise use a slug of the canonical URL.

## 4. App feature spec

### 4.1 Navigation
Bottom tabs: **Home · Watch · Events · Give · More**. The app bar keeps
Call, Email and Share.

### 4.2 Home
- Hero: the current or next service ("Sunday 10:30 AM · starts in 2h"). Shows a
  **LIVE** badge that jumps to Watch while a stream is active.
- Announcements carousel (hide any past `expiresAt`).
- Next 3 events → Events.
- Latest sermon card → Watch.
- Verse of the day from the bundled verse list (moved out of `constants.dart`
  into the bundle, or kept local; it isn't site content).
- Pull-to-refresh fetches the bundle again.

### 4.3 Watch (Live + Sermons)
- Top: live player when live (existing `youtube_player_flutter` flow). When not
  live, show service times and a working "Open YouTube channel" button.
- Sermon library: searchable list, grouped by series when the site has series.
  Tapping one plays it in-app (YouTube); there's an audio-only option when
  `audioUrl` exists; "Notes" opens the PDF.
- Share sermon (deep link plus a YouTube URL).

### 4.4 Events
- Upcoming list grouped by month, with a ministry filter chip when events carry
  a `ministryId`.
- Detail screen: rich description, map link, a registration button that opens
  the external URL, **Add to Calendar** (`add_2_calendar`, or a generated
  `.ics`), and Share.

### 4.5 More
Lists, in order: Plan a Visit, About, Beliefs, Our Team, Ministries, Bulletin,
Contact / Prayer, plus every auto-discovered `Page` from `navigation`, then
Notification settings and App info (version, content `generatedAt`).

### 4.6 Ministries / Staff / Pages
These screens share one native `BlockRenderer` (§5.5). Ministry detail shows the
meeting time, a contact button, and related upcoming events.

### 4.7 Give
A native screen with the scraped blurb, "Give Online" and "Other ways to give".
"Give Online" opens Pushpay in `SFSafariViewController` / Custom Tabs
(`url_launcher` `LaunchMode.inAppBrowserView`), not an embedded WebView. This
follows Apple's rules on donations (§3.2.1(vi) / 3.2.2) and avoids handling
payment data inside the app.

### 4.8 Forms (contact, prayer, connect)
v2 opens the site's own forms in an in-app browser view. Making forms native is
a v2.1 candidate, and depends on the form provider allowing direct POSTs.

### 4.9 Service reminders
- Built from `serviceTimes` where `streamed` or in-person, instead of
  hard-coded values. The user picks per service in Settings, not only in the
  first-run dialog.
- Fix the time zone (§2, defect 3). Reschedule whenever a new bundle changes
  service times.
- Optional (v2.1): event reminders for events the user has starred.

### 4.10 Deep links
`pbcc://live`, `pbcc://give`, `pbcc://sermon/{id}`, `pbcc://event/{id}`,
`pbcc://page/{slug}`. Later: universal links on `powellbuttechurch.com/app/...`.
Implement with `go_router`.

### 4.11 Offline and freshness
- A **seed bundle** is copied into `assets/` at build time, so first launch works
  offline.
- On launch and resume: if the cached bundle is older than 1h, fetch with
  `If-None-Match` (ETag). Validate it, then atomically replace the cached file
  (`path_provider` documents directory).
- If a bundle fails validation or has a newer `schemaVersion` than the app
  supports, keep the cached one and log it.
- Images: `cached_network_image`.

## 5. Scraper / content pipeline

### 5.1 Architecture

```text
GitHub Actions (cron 2×/day + manual dispatch + on push to scraper/)
  └─ dart run scraper            (in this repo: /scraper)
       1. discover   sitemap.xml, robots.txt, nav menu, known feeds
       2. fetch      polite HTTP (UA "PBCC-App-Content-Bot", 1 req/s, retries, ETag cache)
       3. extract    structured sources first, HTML extractors second, generic Page last
       4. normalize  → ContentBundle (shared models)
       5. validate   schema + sanity guards (§5.3)
       6. diff       vs last published; skip publish if sourceHash unchanged
       7. publish    content/v1/bundle.json (+ sermons-N.json, images optional)
  └─ on failure: job fails → GitHub email; last good bundle stays live
```

**Hosting (recommended): GitHub Pages or Firebase Hosting** serves the static
JSON from a CDN. No server, no database, and effectively free.
`bundle.json` gets `Cache-Control: max-age=300`. Every published bundle is also
committed to a `content` branch, which gives a full history and a reviewable
diff of what changed on the site.

This replaces the Lambda + Redis + REST API idea in `TODO.md`. A static JSON
file is simpler, cheaper, and has fewer moving parts. The content changes at
most a few times a week, so a live API adds nothing.

### 5.2 Extraction strategy

Try these in order for each content type. Phase 0 settles which one actually
applies.

1. **Structured APIs / feeds.** Detect the CMS once per run. For WordPress, use
   `/wp-json/wp/v2/{pages,posts}` (rendered HTML → blocks) and the events
   plugin's API. Also check iCal/ICS, RSS, the YouTube channel RSS, and JSON-LD
   (`<script type="application/ld+json">`). These are the most stable sources.
2. **Typed HTML extractors.** One small Dart class per content type
   (`StaffExtractor`, `EventsExtractor`, …), using CSS selectors kept in
   `scraper/config/selectors.yaml`. A site redesign then means editing config,
   not code.
3. **Generic page extractor.** Find the main content node (`<main>`, `article`,
   or the largest text-dense node), strip the header, footer, nav and scripts,
   and convert the HTML to `Block[]` using an allowlist of tags. Any URL that no
   typed extractor claims ends up here.

HTML parsing uses the `html` package (Dart). It should never need a headless
browser unless Phase 0 finds content rendered client-side (e.g. a JS calendar
widget). In that case, use the widget's underlying feed rather than Playwright.

### 5.3 Safety guards (don't publish a broken bundle)
- Schema validation of the whole bundle.
- Required fields: church phone and address, at least 1 service time, a giving
  URL.
- Shrink guard: if any list drops by more than 50% compared with the last
  published bundle, or a previously non-empty list becomes empty, **fail the
  run**. A manual workflow input (`force=true`) can override this after a human
  checks it.
- Dates: events must parse to valid times in `America/Los_Angeles`. Drop past
  events whose end is more than 1 day ago.
- Sanitization: only `http(s)`/`mailto`/`tel` links; absolute URLs only; no raw
  HTML reaches the app.

### 5.4 Code layout

```text
packages/pbcc_content/     # shared Dart package: models, JSON (de)serialization, schemaVersion
scraper/                   # Dart CLI; depends on pbcc_content
  bin/scraper.dart
  lib/discover.dart  lib/fetch.dart  lib/extractors/*.dart  lib/blocks.dart  lib/validate.dart
  config/selectors.yaml
  test/fixtures/*.html     # saved snapshots of real site pages
lib/                       # Flutter app; depends on pbcc_content
  data/content_repository.dart  data/bundle_cache.dart
  widgets/block_renderer.dart
  screens/{home,watch,events,give,more,page,ministry,staff,event_detail,sermon_detail}.dart
.github/workflows/scrape.yml
```

Sharing one Dart package between the scraper and the app means a model change
breaks the build on both sides at once, so the two can't drift apart.

### 5.5 BlockRenderer
A native widget for each `Block` type. Links route through the deep-link router:
an internal site URL that maps to a known page/event/sermon opens natively,
everything else opens in an in-app browser view. An unknown `Embed` shows as an
"Open" button.

## 6. Cross-cutting

### 6.1 Politeness and permissions
The scraper reads the church's own public site. Still: respect `robots.txt`,
make at most about 1 request/s, run about 2×/day, and send an identifying user
agent. Let whoever manages the site know the scraper exists, so a redesign
doesn't take the app by surprise.

### 6.2 Images
v2 hotlinks site images. If hotlinking or image size becomes a problem, the
scraper can mirror resized images to the same static host.

### 6.3 Live detection and the YouTube key
- Rotate the leaked key now.
- v2: keep the client-side live check, but use a new key **restricted to the
  YouTube Data API and to the iOS/Android app identifiers**, injected with
  `--dart-define` rather than committed to the repo. Only call the API during
  service windows (taken from `serviceTimes`, ±30 min), because a search costs
  100 quota units.
- Later option: a tiny serverless endpoint caches live status for 60s, so no key
  ships at all.
- Sermons come from the channel RSS feed, which needs no key and no quota.

### 6.4 Observability
- Each scraper run writes a `report.json` with per-extractor counts, warnings and
  the diff summary, uploaded as an Actions artifact.
- The app logs bundle fetch and parse failures (keep `logger`; add Crashlytics
  later if needed).

## 7. Testing
- **Scraper:** fixture-based unit tests, one saved HTML/feed snapshot per page
  type, checked against golden JSON. Plus a weekly "live smoke" workflow that
  runs against the real site and opens a GitHub issue when the output changes
  shape.
- **Models:** JSON round-trip tests in `pbcc_content`.
- **App:** widget tests for each screen, run against a fixture bundle. Repository
  tests cover cache, ETag, validation-reject and schemaVersion-too-new.
- Reminder scheduling test that checks the `America/Los_Angeles` conversion.

## 8. Acceptance criteria
1. No `WebViewWidget` remains in `lib/`.
2. Every row in §3 has a native screen or a deliberate external link, and the
   Phase 0 audit checklist shows 100% coverage of site nav items.
3. Edit a staff bio on the site → the app shows it within 12h (or right after a
   manual workflow run) with no app release.
4. Airplane-mode first launch shows the seed content, not an error.
5. Breaking the site's events markup makes the scrape fail, while the app keeps
   serving the previous events.
6. No API keys in the repository or the compiled app strings, apart from the
   restricted YouTube key.
7. Sunday reminders fire at the correct Pacific time on a device set to another
   time zone.

## 9. Plan

| Phase | Work | Output |
|---|---|---|
| 0. Audit | Crawl the site: sitemap, nav, CMS detection, feeds/APIs, embeds (calendar, forms, giving, sermons). Save fixtures. Resolve every **[VERIFY]**. | §3 table finalized; `selectors.yaml` v1; fixtures |
| 1. Foundations | `pbcc_content` models; fix defects §2 (key rotation, tz, service names); `go_router` + deep links | Shared package, bug fixes |
| 2. Scraper | discover/fetch/extract/validate/publish; GitHub Action; hosting | Live `bundle.json` |
| 3. App data layer | Repository, cache, seed bundle, ETag | Offline-capable data |
| 4. Native UI | Home, Watch, Events, Give, More, BlockRenderer, detail screens | WebViews removed |
| 5. Polish and submit | Shimmer loading, accessibility (dynamic type, contrast), reviewer notes for 4.2, QA parity checklist | Store submission |

## 10. Open questions
1. Which CMS/platform hosts the site, and does it expose an API or event/sermon
   feeds? (Phase 0) Early signal (2026-12-13): `/wp-json/` returned a 404 page
   styled with GoDaddy's hosting assets, so the site is probably **not**
   WordPress and is likely on GoDaddy hosting or Website Builder. If so, there's
   no content API, and typed HTML extractors (§5.2 step 2) do most of the work.
   Requests from cloud IPs were mostly reset at the TLS handshake, so the
   scraper needs retries with backoff, and may need to run from a runner the
   host doesn't block.
2. Are events managed in a separate tool (Planning Center / Church Center /
   Google Calendar)? If so, use that feed directly.
3. Is there a sermon podcast (audio RSS) besides YouTube?
4. Who maintains the site, and can they be told about the scraper (or add
   stable CSS classes / IDs)?
5. GitHub Pages vs Firebase Hosting for the bundle (the repo is private, and
   Pages on a private repo needs a paid plan → Firebase Hosting is likely the
   default).
