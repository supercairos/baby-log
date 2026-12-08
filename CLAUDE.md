# Baby Log — Project Context

A custom mobile-first PWA client for a self-hosted **Baby Buddy** instance, focused on
fast one-handed logging (feeds, sleep, diapers, tummy time) for sleep-deprived parents.

Two reference mockups exist (single-file HTML, React via CDN + in-browser Babel):
`baby-log.html` (dark aubergine theme) and `baby-log-light.html` (warm paper theme).
They are the **living spec** for interaction + visual design. Read them before reimplementing UI.

---

## Target stack

- **PWA**: React + TypeScript + Vite (chosen over the existing Kotlin Android app for cross-platform
  incl. iOS for both caregivers, trivial deploy, matches existing skillset).
- Thin client over the Baby Buddy REST API. Almost all logic is HTTP calls; the app is a UI shell.
- Typed API client **generated** from the instance's OpenAPI schema (`/api/schema/`) via
  `openapi-typescript` — do NOT hand-write the client. The API shape varies by Baby Buddy version.
- Self-host fonts (Fraunces + Nunito) as `.woff2` — do not depend on Google Fonts (offline + flaky
  nursery wifi). The mockups load them via `<link>` only because they're previews.

## First concrete steps (in order)

1. Generate the typed client from the running instance's `/api/schema/`.
2. Port the home screen from `baby-log.html` onto real typed hooks.
3. Wire auth (see QR login below).
4. Add the offline/persistence layer.

---

## Baby Buddy API — key facts (verified against source/docs)

### Auth
- Token auth: header `Authorization: Token <api_key>`.
- Validate a connection with `GET {url}api/children/`.

### Login QR code (exact format, from babybuddy source `login_qr_code.txt`)
The "Add a device" page (User → Add a device) renders a QR whose decoded text is:
```
BABYBUDDY-LOGIN:{"url":"https://instance/","api_key":"<token>","session_cookies":{}}
```
Parser:
1. Reject if it doesn't start with `BABYBUDDY-LOGIN:`.
2. Strip that prefix, `JSON.parse` the rest.
3. Extract `url` (note trailing slash; append `api/`) and `api_key`.
4. `session_cookies` is `{}` for normal deployments; only populated (with an `ingress_session`
   cookie) when Baby Buddy runs behind Home Assistant ingress. If non-empty, send those cookies
   alongside the token.

### Timers are NOT typed
- A timer is generic: `{id, child, name, start, duration, user}`. There is **no type field**.
- The "type" is a **client-side convention stored in `name`** ("Feeding", "Sleep", "Tummy time").
- The server does not enforce it. The same timer could be converted to any entry type.
- On READ (`GET /api/timers/?active=true`), match `name` → activity using a **normalized
  allow-list** (lowercase + trim). Match forgivingly so "Tummy time"/"tummy" resolve.
- **Unknown/unrecognized names are IGNORED** — for display AND for any future mutation. Rationale:
  another caregiver may run a newer app version with timer types this client doesn't know yet;
  unknown ≠ invalid, so leave them completely alone (never delete/convert them). Keep it simple:
  no neutral card, no chooser, no "N others running" hint. Just filter them out.

### Editing a running timer
- `Timer.start` IS writable: `PATCH /api/timers/<id>/ {"start": "<iso>"}` moves a running
  timer's start and the server recomputes `duration` from it (verified live). Consuming the
  timer afterwards produces an entry with the corrected start, so this is the whole mechanism
  behind "I forgot to hit start ten minutes ago" — no entry edit needed after the fact.
- The client pushes it via the `patch-timer` mutation, which rebuilds its body from the local
  timer mapping's CURRENT values (`start`, plus the encoded `name` for feeding) rather than
  carrying a payload. Repeated edits therefore converge instead of racing, and a start
  corrected while offline survives: the `start-timer` flush prefers the mapping's `startedAt`
  over the mutation's, or the correction would be silently re-stamped.

### Stopping a timer = consuming it into an entry
- There is no "stop"/PATCH endpoint. You stop a timer by creating the typed entry from it:
  `POST /api/{feedings,sleep,tummy-times}/ {"timer": <id>}`.
- This pulls start/end from the timer, creates the entry, and **deletes the timer** server-side.
- To discard a mistaken timer without logging: `DELETE /api/timers/<id>/`.
- Race condition (two caregivers stop same timer): 2nd POST hits a deleted timer → "Timer does not
  exist" error. Handle gracefully: re-fetch (the activity was already logged) rather than show failure.

### Activity field semantics
- Feeding: `type` (breast milk / formula / fortified breast milk / solid food) and
  `method` (left breast / right breast / both breasts / bottle).
- Diaper (`/api/changes/`): booleans `wet` and `solid` (can be both). Instant, no duration.
- Bottle feeds support an `amount` (ml) field — NOT yet in the mockup; next field to add.
- Pumping (`/api/pumping/`): timed like sleep, and it accepts `timer` so it consumes a timer the
  same way. But `amount` is **REQUIRED** (verified live: a POST without it returns 400
  `{"amount":["This field is required."]}`) — and unlike a feeding's type/method, that number
  doesn't exist until the session ends. So pumping is the one activity whose details are asked
  for at the STOP, not the start: tapping the tile starts it immediately (like sleep), and
  stopping opens a sheet with amount chips + slider. Three consequences: its notification
  carries no "Stop" action (nothing to submit without an amount) and therefore also skips the
  sticky re-show — without an in-tray escape a re-shown notification can't be dismissed at
  all; tapping it just opens the app where it last was, and the pump is stopped from its
  running card; and dismissing the stop sheet cancels the stop and leaves the timer running
  rather than logging a guess.
- One unified timeline = several endpoints fetched in parallel and merged/sorted by timestamp.
  There is no single "entries" endpoint.

### Milk stash (pumped-bottle storage)
- Baby Buddy has no storage model, so where a bottle is kept rides in the Pumping entry's
  `notes` behind a machine-readable prefix, human text preserved after it:
  `[stash loc=fridge at=<iso> state=stored] the parent's own note`. Same trick as the
  "|"-encoded feeding side in `Timer.name` — the server stays the single source of truth and
  every caregiver's device sees the same state. `tags` was rejected for this: it can't carry
  the timestamp a location change needs.
- **Expiry is derived, never stored** — keep only `loc` + `at`, recompute on render. Exactly
  the rule timers follow with `startedAt`, and it survives reload/multi-device for free.
  The freezer's 4 months count from when the milk was **pumped** (the entry's end), not from
  the move into the freezer — windows aren't cumulative. Room/fridge/thawed restart on a move.
- **Combined bottles** ("Regrouper"; `bag` in code): fridge bottles poured into one bottle
  before freezing. The UI never says "bag" — the crèche brochure forbids storage bags. Each
  session stays its own entry with its own volume — a new "bag" entry would double-count
  supply — and they share `bag=<id>` in the prefix (new bags: the epoch ms they were formed;
  older ones: the oldest session's id — it's only compared for equality). `groupBags` folds them into
  one row (summed volume, earliest `at`/`pumpedAt`, so the bag turns with its oldest milk);
  every write to a bag writes each member, keeping each one's own note. Fridge milk only.
  The day list shows a bagged session read-only (a bag can span midnight). "Dégrouper"
  is the mis-tap undo: back to the fridge, clock from each pumping time.
  **Partial pours**: a ticked bottle gets a slider for how much goes in; the rest stays in
  the fridge. One session in two containers = extra `[stash … ml=N]` records after the main
  one in the same note (the main record keeps the remainder); `splitPortions` expands them.
  Never split the entry itself — that would rewrite the session log. Unbagging a portion
  merges it back while the rest is still in the fridge.
- **Partial feeds** ("Utilisé" on a room/fridge/thawed row opens a slider, full by default) reuse the same portion
  records: the volume given becomes `[stash loc=<where> at=<when given> state=used ml=N]`,
  the rest keeps its place and clock (`pourOff` in `lib/stash.ts`, shared with pours). Not
  offered on frozen milk or combined bottles (no single session to take it from).
  When a bottle was used rides in `used=<iso>`, never in `at`: a restate back into the
  location reuses `at` as the storage clock, so stamping it would make old milk look fresh.
- **Pumping to throw away** (after a drink, or a medication that isn't feed-safe) is an
  ordinary reason to express, so the stop sheet's destination row carries a "discard" chip
  beside the locations: the session and its volume are still logged — they count toward
  supply — but the milk is marked spent immediately and never enters the stash.
- **Bottles are re-stated, not auto-deleted.** Used / discarded / expired entries stay on the
  inventory (struck through, collapsed into a history group) rather than vanishing: the
  session happened, and a row that silently disappears gives no way to tell a mis-tap from a
  real one. Archived AND lapsed rows carry "Modifier", which opens `StashStateSheet`:
  every state on offer plus a backdatable "since". Picking the location it was in keeps
  `at` (so a bottle put back too late reappears as lapsed rather than looking fresh); a
  move dated after the previous window ran out is refused (red readout, CTA off), since it
  would re-label lapsed milk as good — the ONLY way to enter a freeze that was logged late
  is to date it before the fridge lapse. The fresh rows' chips stay the fast path (a move
  stamps now). Archived rows also keep delete, the one place a pumping entry is actually
  removed, for a session logged in error. Deleting is deliberately unavailable while a
  bottle is still stored.
- **The day list under the dial and the inventory render the same row** and share one writer
  (`useStashWriter`), so a bottle looks and behaves identically in both and you can re-file
  the day's session without opening the inventory. Only the amount and date dim when a bottle
  is archived — its state label and actions stay full strength (dimming the whole row made
  the remaining actions read as disabled).
- Windows are **AFSSA 2005** (room 4 h / fridge 48 h / freezer 4 months / thawed 24 h), the
  conservative end of French guidance — CoFAM 2024 allows 8 days and 12 months, ABM 2017 sits
  between. `STORAGE_WINDOW` in `lib/stash.ts` is the one place to change them. Applies to
  full-term babies at home; durations are NOT cumulative.

---

## Persistence & timers model (critical)

- **Never run a live timer.** A timer is just a stored `startedAt` timestamp. Elapsed time is
  always derived as `now - startedAt`, recomputed on render. The 1s `setInterval` only repaints
  the clock; it has nothing to do with correctness. This makes reload / backgrounding / app-kill /
  multi-device all work for free.
- **Source of truth = the Baby Buddy server.** Write to the server the *moment* a timer starts
  (`POST /api/timers/`), not at stop. Then any device sees it via the active-timers poll.
- **Local layer (IndexedDB)** is the offline buffer, not the primary store:
  - mirror of active timers,
  - an outbox of writes not yet flushed to the server (service worker retries on reconnect).
- **Reconciliation on reopen**: fetch server timers, merge with local outbox. Timers are just
  timestamps so conflicts are trivial; if server has a stop time you don't, server wins.
- **`networkMode: "always"` is REQUIRED on the running-timers query.** TanStack Query defaults
  to `networkMode: "online"`, which PAUSES a query whenever `navigator.onLine` is false — the
  query function is never called at all. `computeRunning` is not a server read: it reads
  IndexedDB and swallows the poll's failure itself, so pausing it means a timer started in a
  dead-reception nursery is invisible until the signal returns. The pill says "offline · 1
  pending" and the card simply isn't there. Any future query that must render from the local
  mirror needs the same opt-out; plain server reads (timeline, calendar, stash) should keep
  the default, where pausing correctly leaves the last cached data on screen.
- **A write that never reached the server is never permanent.** `unwrap()` only throws
  `BabyBuddyApiError`, so anything else out of a flush is the fetch itself failing — no
  response came back. Only an answer from the server may be terminal (4xx won't self-heal;
  repeated 5xx exhausts `MAX_ATTEMPTS`). Counting transport failures would let a long outage
  burn the budget and hit the permanent branch, which DELETES a start-timer's mapping — the
  running card would vanish mid-feed and the activity would be lost. `attempts` still
  increments while offline so the backoff keeps widening; only the give-up test is gated.
- **Clear the backoff on reconnect** (`clearOutboxBackoff`, called from the `online` listener
  and the service worker's Background Sync handler). `drain()` skips records whose
  `nextAttemptAt` is in the future, so without this a write queued through a long outage sits
  for up to `BACKOFF_MAX_MS` (5 min) after the bars come back. `attempts` is left alone — it's
  the budget for a server that answers with errors, and reconnecting says nothing about that.
- Store UTC, render local (DST / midnight-spanning sleeps must stay correct).
- **Stale-timer nudge**: if e.g. a "sleep" has run >~14h it's likely a forgotten stop — surface a
  gentle "still sleeping?" prompt rather than logging a nonsense duration.

### Prediction (`lib/predict.ts`) — modelled on Napper, validated on seven children
- **Napper is the bar** (user, 2026-10-14: "be as close as possible to Napper's algorithm").
  Its prediction runs **server-side** (dev reply: "schedule updates require contact with the
  servers") — the APK holds no algorithm, don't bother decompiling. What's known comes from a
  Turku/KTH MSc thesis done at Napper on 13.5M logs: for each nap NUMBER of the day, the
  baby's 7-day rolling mean/std of start and duration, blended with the age cohort's, the day
  re-anchored on the logged morning wake, every logged nap adjusting the remaining wake
  windows, bedtime on the clock, a 7-day learning phase. Their production error ≈ **31 min
  MAE** on nap start. We have no cohort data: Napper's published age tables (`WAKE_BAND`,
  `NAP_COUNT`) stand in, and the blend is a shrinkage (`shrink`, `COHORT_WEIGHT` = 3 days).
- **`planDay` = today's schedule.** Bedtime from the clock (`predictBedtime`: the rolling
  week of night-chain onsets from `recentNights`, median ± IQR). Between the wake and bedtime,
  the remaining naps are laid out one wake window after another (`learnNaps`: the window
  before nap N, nap N's length, its offset from the wake and the last window before bed, each
  shrunk toward the table), with as many naps as fit inside the count range. Lessons paid
  for on the datasets: the day's slack stretches only the TABLE's windows, never one the
  baby's logs pin down (stretching a known 5-h window to 7 h was the single biggest error);
  the baby's own week decides the nap COUNT outright from 5 days (a child on one nap at ten
  months is on one nap, the blend was too sticky), the age band bounds it firmly until then
  (a long day used to buy a fifth nap three days short of three months; the few days logged
  before the week is full only pull within the band — one day with two naps logged, held
  to, ended in a six-hour evening) and the band slides between the table's rows instead of
  stepping on the birthday; a learned window may run past the table's max (×1.3); a sleep
  under 15 min isn't a nap. A short last nap (<45 min) cuts the next
  window by a fifth; nap N's usual offset from the wake is met halfway once it's tight.
- **The Home "Prédiction" row shows only ANCHORED sleeps** (`hops === 0`: a nap timed from a
  logged wake, or bedtime); the "Journée" row and the dial show the whole plan. A planned
  nap whose window passes unlogged turns `missed` and stays, faded — it most likely happened
  in the pram — and later naps decay by `HOP_DECAY` per hop. Nothing re-flows from "now".
  "Journée · apprentissage n/7 j" is Napper's learning phase (`learningDays` = days of the
  past week with the wake AND a nap logged).
- **Feeding/diaper** (`predictInterval`). The FEEDING forecast is kept off Home's "up next"
  rows (user, 2026-10-15: « ne l'affiche pas sur la home page »); the day dial still draws
  its tick and the backtest scores it. The next gap depends on the clock — after the 07:30
  feed two hours, after the 22:00 dream feed nine — so the sample is the recent gaps that
  followed a feed within an hour of this time of day (widened to two, then all, until four),
  recency-weighted median of the sample's **main mode** (`mainMode`: nights split between a
  dream feed and sleeping through are two-moded, and the median of that is the one answer
  that never happens). Hand-made day/evening/night/overnight buckets were tried first and
  were worse on every child (and had an always-true condition for a day — check `periodOf`-
  style clock logic with a value table, `sinceNoon` runs 12:00→0, 07:00→1140).
- `night.ts`: a feed inside a gap chains the night only from 20:00 (`CARE_FROM_HOUR`) —
  earlier it's the last nap, the evening feed and bedtime; chaining through it once made an
  18:08 catnap the bedtime and starved the overnight feeding sample. `isNap` = starts
  06:00–18:00, ≥15 min, and not a >90-min sleep begun before 08:00 (the night's tail after a
  dawn feed). The baby-day turns at **04:00** (`dayAnchor`); `isEveningOnset` (18:00–04:00)
  is what may begin a night — `isNightSleep` (to 06:00) once made a 04:30 piece of last night
  read as "tonight has begun". Home and the dial feed the predictor a 15-day history.
- **Backtest before touching any of this.** `npx tsx scripts/backtest-predict.mts [--from]
  [--module variant.ts] [--file logs.json] [--by-age]` replays logs every half hour and scores
  what Home would have shown (needs `.env` for this instance; the actual bedtime is the night
  chain's start, the app's own notion). `--file` + `scripts/logs-from-export.mts` replay
  **six other children's public app exports, birth → 18 months** (`data/backtest/`,
  gitignored, README there): one family's data covers one age, and the model's worst bugs
  only showed on the others. `scripts/synth-logs.mts` fakes a child from the tables — no
  accuracy signal, but it exercises the plan at ages nobody has reached. Baselines
  2026-10-15, median |error| of the Home row: naps 14–27 min at 0–12 months on well-logged
  children (zyw 6–9 mo: 14 min, 81 % within ±30), 35 min on Céleste's few logged nap days;
  bedtime 8–26 min from 6 months, 30–60 min before (newborn evenings are blurry); feeding
  21–37 min by day, 15–47 min overnight once a rhythm exists. The feeding score was rescued
  from "0 % shown" on one family only by skipping moments without a feed on both sides
  within 24 h — logging gaps aren't model errors.

### Multi-caregiver
- Shared state is the server. Poll `GET /api/timers/?active=true` on focus + every ~30–60s.
- Either caregiver can stop either caregiver's timer (only the timer id is needed, not ownership).

---

## UX / interaction rules (from the mockups)

- **Thumb-first**: primary actions (activity tiles) at the bottom; running timers + child switcher
  at top. Big tap targets, dark-by-default (nursery at 3am). Haptics + top toast on action,
  no confirm dialogs (fix mistakes later via timeline edit).
- **Color = identity**: each activity owns one accent in one fixed position (muscle memory).
  The home grid is 2×2: feeding / sleep / diaper each own a full tile and never move, and the
  fourth cell is SPLIT between the two lower-frequency timed activities (tummy + pumping) as
  half-height rows — icon left, label over hint right. Adding a sixth activity should reuse
  that split rather than shifting the first three.
- **Details before start** (changed 2026-07 from the mockups' start-immediately design, on
  explicit user request): tapping the Feeding tile opens the details sheet with the last choice
  pre-selected — the timer does NOT start yet. The "Done"/"Terminé" CTA starts the timer with the
  chosen type/method/amount attached; closing the sheet (scrim/Escape) cancels with nothing
  logged. A pencil button on the running card reopens the sheet in **live-refine mode** (edits
  merge into the running timer; the CTA just closes). Tapping the card body STOPS the timer
  ("tap to stop" hint). Starting blank must not overwrite remembered last choice.
- **Every running card carries that same pencil** — one affordance meaning "edit this timer".
  Feeding opens its refine sheet (type/method/amount **plus** the start); sleep, tummy and
  pumping have no mid-run details worth refining, so theirs opens `RunningTimerSheet`: the
  start correction alone, tinted with the activity's accent. Both write through the same
  `adjustStart` (mapping → `patch-timer`), and both repaint the card optimistically before
  the poll. A start can never be set in the future; a server-only timer (another device, the
  HA buttons) is adopted into a local mapping first, exactly as stop/discard already do.
- **Instant entries stamp their time at the tap**, not at outbox flush — a diaper logged offline
  keeps the moment the color preset was tapped (pass `time` explicitly; the server would
  otherwise stamp arrival time).
- **Feeding method is filtered by type** (`METHODS_FOR_TYPE`): formula/fortified → bottle only
  (auto-selected); breast milk → all four; solid food → no method. Selection self-corrects when
  type changes. This map is the one place to adjust if the instance rejects a combo.
- **The type chooser folds "fortified breast milk" into the formula chip** (fr "Lait
  artificiel") — 3 chips, not 4. Legacy fortified entries keep their type + label; the formula
  chip lights up for them (`feedTypeChipMatches`) and only an explicit tap rewrites the type.
- **Last feeding choice** is remembered per-child and pre-selected (derive from
  `GET /api/feedings/?child=<id>&limit=1&ordering=-start` in the real app so it's correct across
  devices; localStorage as instant-paint fallback).
- **Timeline**: entries grouped Today / Yesterday / weekday-date, newest first. Every entry is
  tappable → edit sheet (type/method or wet/solid + editable start/end times, delete). "Add entry"
  button opens the same sheet with an activity picker for backdated/manual logging. New timed
  entries default to a 15-min span; validate end ≥ start (block save + red readout otherwise).
- Entries store **structured fields** (type/method, wet/solid), and the display label is derived
  live via a `metaFor()` helper — this mirrors what the API PATCH body wants.
- **Auth gate**: landing/hero screen → "Scan Login QR" (camera via `BarcodeDetector`, `jsQR`
  fallback) or manual server-URL + token entry. Persist the connection (localStorage/IndexedDB) so
  reload stays logged in. Disconnect lives in the drawer.

## Design system

- Two themes, identical structure, just different palettes — wire a light/dark toggle (follow system).
- Fonts: **Fraunces** (display serif: greeting, timers, labels, headings) + **Nunito** (body).
  Always set an explicit light text color AND `color: inherit` on buttons — webview buttons reset
  text to black otherwise (this was a real bug).
- Dark theme: warm aubergine/charcoal base, soft accents (honey feeding, dusty blue sleep, sage
  diaper, rose tummy), grain texture, subtle press-scale.
- Light theme: cream/oatmeal paper, ink text, saturated earthy accents (terracotta/teal/olive/plum),
  hard offset shadows ("0 4px 0") with a press-to-sink effect.
- Respect `env(safe-area-inset-*)` in the installed PWA (top toast vs notch).

## Icons
- Use Lucide or Phosphor (MIT, tree-shakeable). Gaps (no good "diaper"/"tummy time" glyph) → hand
  inline SVGs. The mockups already contain custom inline SVGs for all four activities.

---

## Notes
- The mockups fake all data in React state (no persistence, resets on reload) and fake the QR
  scan + connect with `setTimeout`. The *parsing* and the connection object
  (`{url, api_key, session_cookies}`) are real-shaped for a clean swap.
- The in-browser Babel warning in the console is expected for the preview only; gone in the Vite build.
