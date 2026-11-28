# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Massa is a personal weight/BMI tracker that syncs with the Google Health API.
It stores weight history in Postgres, computes BMI locally, charts trends,
and (where connected) syncs weight/height entries to and from Google Health.
Access is restricted to a small allowlist of emails via passwordless
magic-link login.

- **Backend**: Go, chi router, pgx v5/pgxpool, sqlc-generated queries,
  golang-migrate with embedded migrations
- **Frontend**: Nuxt 4 SPA (`ssr: false`), Tailwind v4, Pinia, Chart.js
- **Database**: PostgreSQL 18
- **Local dev**: Docker Compose (Postgres + Mailpit + backend + frontend)
- **Production**: Forge VPS shared with the other Go apps
  (`massa.adambailey.io`, Go on port `8102`, nginx serving
  `nuxt generate` output). A push to `main` deploys. See `docs/DEPLOY.md`

## Commands

### Local stack

```sh
docker compose up --build
```

- Backend: http://localhost:8080 (`/healthz`)
- Frontend: http://localhost:3000
- Mailpit (catches magic-link emails in dev): http://localhost:8025
- Postgres: localhost:5432

### Backend (`backend/`)

The Compose `backend` service runs the compiled server only (no Go toolchain).
Run Go commands via the same `golang:1.26-alpine` image the Dockerfile builds
with — do **not** assume a host `go` binary:

```sh
# helper: from repo root
alias massa-go='docker run --rm -v "$PWD/backend:/src" -w /src golang:1.26-alpine'

massa-go go test ./...               # all tests
massa-go go test ./internal/weights/...
massa-go go test ./internal/weights/ -run TestService_Create_ComputesBMI -v
massa-go go run github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest run ./...
```

The API server itself is the Compose service (`docker compose up`); migrations
apply on startup. Standalone migrate / local `go run ./cmd/server` are only
needed outside Compose.

Regenerating sqlc code (**must be run against `backend/`**, where `sqlc.yaml` lives):

```sh
massa-go go run github.com/sqlc-dev/sqlc/cmd/sqlc@latest generate
```

Queries live in `db/queries/*.sql`; generated code lands in `internal/db/`.
After adding/changing a query, regenerate and check the generated
`*Params`/`Querier` signatures before wiring up callers.

### Frontend (`frontend/`)

```sh
npm run dev
npm run lint
npm run test          # vitest
npm run build
npx vue-tsc --noEmit -p .nuxt/tsconfig.json   # type-check (run `npx nuxt prepare` first if .nuxt is stale)
```

### Production deploy

Forge runs `scripts/forge-deploy.sh` on push. See `docs/DEPLOY.md`.

## Architecture

### Backend package structure

- `cmd/server` — wires everything together and starts the HTTP server.
  `cmd/migrate` — standalone migration runner.
- `internal/config` — loads/validates env vars into `Config`. Google OAuth
  is optional: enabled only if client ID, secret, and a 32-byte base64
  `OAUTH_TOKEN_ENCRYPTION_KEY` are all set.
- `internal/db` — sqlc-generated code (`db.Querier`, `db.New(pool)`,
  models, per-query `*Params` structs) plus hand-written helpers in
  `convert.go` for converting between Go types and pgx types:
  - `ToUUID`/`FromUUID`, `ToTimestamptz`/`FromTimestamptz`/`ToTimestamptzPtr`
  - `ToNumeric`/`FromNumeric`, `ToNumericPtr`/`FromNumericPtr` (nullable
    `*float64` <-> `pgtype.Numeric`, where `pgtype.Numeric{}` zero value is
    SQL NULL)
- `internal/users` — user/allowlist repository (`Repository` interface +
  `PostgresRepository`). `User` includes `ManualHeightCm *float64` and
  `UnitsPreference string`.
- `internal/auth` — passwordless magic-link auth, session cookies, CSRF
  tokens. Optional `ACCOUNT_ALIASES` (`alias=account` pairs, both
  allowlisted, no chains) makes an alias email sign in to another email's
  account so they share data; the magic link still goes to the address
  that was typed. Unlisted emails are separate accounts.
- `internal/mailer` — email delivery via SMTP (Mailpit locally, AWS SES in
  production).
- `internal/bmi` — pure `Calculate(weightKg, heightCm) float64`.
- `internal/heights` — `Resolver.Resolve(ctx, userID)` returns the height
  (cm) to use for BMI: the most recent `height_entries` row, else the
  user's `manual_height_cm`, else `ErrNoHeight`.
- `internal/weights` — `Service` for weight-entry CRUD. BMI and the height
  used are computed once at write time (create/update) via
  `heights.Resolver` and denormalized onto the row — never recomputed
  retroactively. Entries with no resolvable height are stored with NULL
  bmi/height_used_cm.
- `internal/activeenergy` — `Service` for read access to daily active energy
  totals synced in from Google Health (day-keyed, `source` always `google`).
- `internal/overwhelm` — `Service` for a manually logged daily 1-10
  subjective overwhelm rating (`Baseline = 3`). Day-keyed with
  `UNIQUE(user_id, day)`; entry writes go through a single `Upsert` (no
  create/update/delete), so re-logging the same day is a correction, not a
  second reading. Also manages the user-editable tag vocabulary
  (`overwhelm_tags`, `overwhelm_entry_tags`) used to describe *why* a day
  was overwhelming: `ListTags`/`CreateTag`/`RenameTag`/`ArchiveTag`.
  `CreateTag` unarchives-and-renames a matching archived tag instead of
  erroring, so recreating a removed tag reconnects its history. Archiving
  a tag removes it from the picker but leaves it attached to entries
  already tagged with it — tags are never hard-deleted, since that would
  silently rewrite past days. `Upsert`'s `UpsertOverwhelmByDay` query
  attaches/detaches an entry's tags atomically via data-modifying CTEs
  rather than a transaction (no package in this codebase uses `pgx.Tx`).
  `ErrNotFound`/`ErrDuplicateTag` apply to tags, which are addressable by
  id; entries have no such sentinel, since every day is a valid upsert
  target.
- `internal/googlehealth` — Google Health OAuth, encrypted credential
  storage (AES-256-GCM via `crypto.go`), and the backfill/sync service that
  pulls weight/height history from the Google Health API.
- `internal/httpapi` — HTTP handlers and route registration
  (`Handler.Register`). Conventions:
  - `writeJSON(w, status, v)` / `writeError(w, status, msg)` (`response.go`)
  - `userFromContext(ctx)` returns `(users.User, bool)`, set by
    `requireAuth` middleware
  - `requireCSRF` enforces the double-submit CSRF cookie pattern on
    state-changing requests
  - Authenticated routes are registered inside
    `r.Group(func(r chi.Router) { r.Use(h.requireAuth); ... })`
  - `/api/google/*` routes are only registered if `GoogleHealthDeps` is
    non-nil (i.e. Google OAuth is configured)

Each internal package that talks to the database defines its own minimal
`Querier` interface — a subset of `db.Querier` covering only the methods it
needs (e.g. `auth.Querier`, `heights.Querier`, `weights.Querier`,
`googlehealth.Querier`). This keeps fakes in tests small.

### Database

Migrations are embedded (`migrations/embed.go`) and applied automatically by
`cmd/server` on startup (and by `cmd/migrate` standalone). Key tables:
`users`, `allowed_users`, `sessions`, `magic_link_tokens`,
`google_oauth_credentials`, `height_entries`, `weight_entries`,
`active_energy_entries`, `overwhelm_entries`, `overwhelm_tags`,
`overwhelm_entry_tags`, `sync_metadata`. Weight/height entries have a
`source` of `manual` or `google`, with unique indexes to dedupe
Google-synced data points (by `google_data_point_id`, or by
`(user_id, recorded_at)` when Google doesn't provide one). Active energy and
overwhelm entries are day-keyed (`day DATE`) with a `UNIQUE(user_id, day)`
index instead — active energy is Google-only, overwhelm is manual-only.
`overwhelm_tags` has a case-insensitive unique index on `(user_id,
lower(name))` and an `archived_at` column (soft-delete only);
`overwhelm_entry_tags` is the join table, `(entry_id, tag_id)` as its
primary key.

### Frontend structure

- `app/composables/useApi.ts` — `apiFetch`, the shared fetch wrapper that
  sends session cookies and attaches the CSRF header (from the
  `massa_csrf` cookie) on non-GET requests.
- `app/composables/useBmi.ts` — BMI categorization and metric/imperial unit
  conversions (kg<->lb, cm<->in), shared across pages/components.
- `app/stores/` — Pinia stores: `auth`, `googlehealth`, `weights`,
  `activeEnergy`, `overwhelm`, `overwhelmTags`, `settings`. Stores are
  auto-imported (`useXStore`); types like
  `WeightEntry`/`Settings`/`UnitsPreference` need explicit `import type`.
  `overwhelm`'s `saveEntry` replaces (not appends) the local entry for a
  day, matching the API's upsert-by-day semantics — copying `weights.ts`'s
  append-and-sort pattern here would draw a duplicate point until the next
  fetch.
- `app/middleware/auth.global.ts` — redirects unauthenticated users to
  `/login`, calling `auth.fetchMe()` once on first navigation. Nginx
  redirects prerendered routes to a trailing slash (`/auth/callback/`), so
  the middleware strips that slash before the public-route check, or the
  magic link dumps the user on the login screen.
- `app/components/SegmentedControl.vue` — shared toggle group with
  `emphasis: 'primary' | 'quiet'`. Primary is a single Graphite track of
  equal columns (one per option, at every width) with one indicator in the
  group's `accent` that slides under the active option, active label in
  Carbon; the slide is instant under `prefers-reduced-motion`. `stretch`
  fills the container width. Below 360px the label steps down to 11px so
  the 4-option metric switcher still fits "Overwhelm" in a quarter column.
  Quiet is trackless chips (active Hairline bg + Mist, rest Fog, no accent)
  for secondary controls. Options carry `aria-pressed`; all use `min-h-11`.
- `app/components/MetricChart.vue` — Chart.js chart (via vue-chartjs +
  chartjs-adapter-date-fns). Takes **full, unfiltered** history plus
  `spanDays` and filters to the span itself (via `spanStart`), so span
  changes never refetch. Control hierarchy: the parent's `#heading` slot
  and the primary metric switcher (weight/BMI/energy/overwhelm,
  accent-aware) — stacked on phones, one row from `lg` with the switcher
  capped at 460px and right-aligned; then the parent's time-span control in
  the `#range` slot with quiet daily/weekly/monthly aggregation
  right-aligned beneath it (from `lg`, beside it, level with the track).
  Chart height `h-72`, `sm:h-96`, `lg:h-[clamp(22.5rem,48vh,34rem)]`. Below the
  controls, an `aria-live` change summary from `useRangeChange` (headline
  in the metric accent, Fog detail line); hidden when the metric has no
  data in the span, since the chart's own empty state covers that.
  Unit-aware. In overwhelm mode the tooltip footer shows that day's tags
  (daily) or the week's top 3 tags by frequency (weekly), computed
  client-side from already-fetched entries.
- `app/components/TimeSpanSlider.vue` — stepped time-span slider: a native
  `<input type="range">` (keyboard + `aria-valuetext` for free) over a
  Graphite rail with a metric-accent fill and stop dots, plus tappable tick
  labels (`tabindex="-1"`, so the slider stays one tab stop). `v-model`
  updates live on `input` while dragging; `commit` fires on `change`
  (release, key press, tapped label) — the dashboard uses it to apply the
  span's default aggregation.
- `app/composables/useOverwhelm.ts` — `OVERWHELM_BASELINE` (3) and
  `useOverwhelmSummary()`, which averages the current Monday-starting week
  and, when that average is **over** `OVERWHELM_ELEVATED_THRESHOLD` (4),
  returns the top 2 tags by frequency for the dashboard sentence.
- `app/composables/useRangeChange.ts` — `buildRangeChange(metric, sources,
  spanDays, units, now)` → `{ headline, detail }` for the Trend card's
  change-over-span sentence (headline is `useStatusSentence`-style
  segments). Takes full, unfiltered store entries and resolves the window
  itself (`spanDays: null` = All; otherwise today plus the `spanDays - 1`
  calendar days before it). Weight/BMI compare 7-day averages at
  each end (raw first/last for the 7d span or data covering < 14 days),
  with a steady band (0.5 lb / 0.2 kg / 0.1 BMI). Energy compares its
  kcal/day average with the previous span of the same length, falling back
  to start-vs-end when that span has under 2 days of readings. Overwhelm
  names a band rather than a number (below / around / a bit above / above
  the baseline of 3, where "a bit above" ends at the elevated threshold of
  4) and says whether the span ended calmer or more overwhelmed than it
  began. Unlogged days count as baseline, so "below"/"above" take enough
  explicit entries to move the whole span's average (a "since <date>" span
  starts at the first entry). A window whose first reading is > 7 days past its start reads
  "since <date>". Independent of the chart's daily/weekly/monthly aggregation.
- `app/components/LogCard.vue` — tabbed daily-entry card (Weight /
  Overwhelm); always opens on Weight and never re-picks the tab on its own —
  Overwhelm is a deliberate tap. The overwhelm tab's tag chips are optional —
  a bare 1-10 tap-and-save with no tags is the fast path.
- `app/components/EntryHistory.vue` — Weight/Overwhelm tabs over
  `WeightEntryList` / `OverwhelmEntryList` (last 7 days, inline
  edit/delete), reading the shared `weights` / `overwhelm` stores. Lives on
  Settings, not the dashboard.
- `app/pages/index.vue` — dashboard, top to bottom: status sentence (latest
  weight + this-week verdict; overwhelm block only when current-week avg is
  **over 4** — cobalt avg + top 2 tags), Log card, Trend chart (the last
  section), plus the Google sync status banner. No entry history here.
  Container `max-w-[90rem]` with `px-4 sm:px-6 lg:px-10`; one column below
  `lg`, then a two-column grid (`minmax(20rem,25rem)` | rest): status and
  Log on the left, Trend filling the right. DOM order is the phone order,
  so tab/reading order is the same at every width. Settings stays
  `max-w-3xl`. Fetches **all** history once (on mount and after saves; no
  `from=`). After a save it awaits the reload, then scrolls to the top
  (`smooth`, or `auto` under `prefers-reduced-motion`) and focuses the
  status section (`tabindex="-1"`; falls back to the sr-only `h1`); a failed
  reload stays put so the error is visible. Trend time
  spans are 7d / 30d / 90d / **6m (182 days)** / 1y / all, passed into
  MetricChart's `#range` slot as a `TimeSpanSlider`; settling on a span
  applies its default aggregation (7d daily, 30d/90d weekly, longer
  monthly). The week verdict keeps an explicit 90-day horizon so it
  doesn't depend on the span or read months-old weeks.
- `app/pages/settings/index.vue` — entry history (`EntryHistory`, first
  section; the page fetches weights/overwhelm itself on mount), Google
  Health connect/disconnect/sync, units preference, manual height override, and the overwhelm tag
  vocabulary editor (create/rename/archive).

## Testing conventions

- Backend tests use hand-written in-memory fakes (`fakes_test.go` in each
  package) implementing that package's `Querier`/`Repository` interfaces —
  no real database or HTTP calls in unit tests.
- `internal/httpapi` tests spin up a `chi.Router` via a local
  `newTestRouter`/`newGoogleAPIServer` helper and exercise it with
  `httptest`; a `login` helper performs the magic-link flow to get session
  + CSRF cookies.
- OAuth-dependent tests (`googlehealth`, `httpapi/google_test.go`) run
  against a local `httptest.Server` by injecting it via the
  `oauth2.HTTPClient` context key, rather than calling real Google
  endpoints.

## Design Context

`PRODUCT.md` (and `DESIGN.md`, once generated) at the repo root define the
frontend's design direction for use with the `/impeccable` skill. Register:
**product**. Personality: calm and quiet — a private journal, not a coach or
leaderboard; numbers presented without judgment, closer to Oura/Whoop's
restrained quantified-self feel than a generic SaaS dashboard or a gamified
fitness app. One accent color, used deliberately. Read `PRODUCT.md` before
making frontend design decisions.
