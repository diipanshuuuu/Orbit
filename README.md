# Orbit (`First-Build-Blueprint`)

**Orbit** is a mobile-first, privacy-preserving shared-facility status board designed for hostels and residential campuses. Residents can check live occupancy in shared rooms (mess halls, study rooms, common rooms) and real-time availability of shared machines (washers/dryers) before walking over—without logging in and without ever exposing camera imagery.

---

## Table of Contents

1. [Design Principles & Privacy Guarantees](#design-principles--privacy-guarantees)
2. [System Architecture & Data Flow](#system-architecture--data-flow)
3. [Monorepo Structure](#monorepo-structure)
4. [Core Mechanics & Domain Rules](#core-mechanics--domain-rules)
   - [Browser & Video-File Camera Feeder (`/cam/:token`)](#browser--video-file-camera-feeder-camtoken)
   - [Ingest Gate, Allowance Token Bucket & Locking](#ingest-gate-allowance-token-bucket--locking)
   - [Gemini Vision Sensor (`server/vision.ts`)](#gemini-vision-sensor-servervisionts)
   - [Pure State Machine, Freshness & Remaining Time (`server/status.ts`)](#pure-state-machine-freshness--remaining-time-serverstatusts)
   - [Demo Zones & 24-Hour Timelines](#demo-zones--24-hour-timelines)
5. [Database Schema & Migrations (`@workspace/db`)](#database-schema--migrations-workspacedb)
6. [HTTP API Reference (`@workspace/api-spec`)](#http-api-reference-workspaceapi-spec)
7. [Frontend Application (`@workspace/orbit`) & Sandbox](#frontend-application-workspaceorbit--sandbox)
8. [Vision Evaluation Suite (`eval/` & `@workspace/scripts`)](#vision-evaluation-suite-eval--workspacescripts)
9. [Laptop CCTV / IP-Camera Bridge (`scripts/cctv-bridge.mjs`)](#laptop-cctv--ip-camera-bridge-scriptscctv-bridgemjs)
10. [Configuration, Build & Deployment](#configuration-build--deployment)
11. [Test Suite Overview](#test-suite-overview)
12. [Roadmap Status & Notes](#roadmap-status--notes)

---

## Design Principles & Privacy Guarantees

- **Single-Service Stateless Architecture:** Built for Replit Autoscale (`artifacts/api-server` serves both `/api/*` and the built React SPA in production). All mutable state lives in PostgreSQL—there are no background worker loops, no in-memory queues, and no WebSockets. Concurrent ingests and multi-camera zones are serialized with PostgreSQL row locks (`SELECT ... FOR UPDATE`) and advisory locks.
- **No Resident Login:** Residents open `/`, `/z/:slug`, or `/how-it-works` directly with zero authentication. Only an anonymous local UUID (`orbit-anonymous-device-id` in `localStorage`) is generated client-side for deduplicated usage metrics and feedback spam context.
- **Strict Image Privacy:**
  - Residents never see camera frames or raw AI output.
  - Frames are held in memory during ingestion and never written to disk by the API server or CCTV bridge.
  - Only the **single latest frame** per camera is kept in `cameras.latest_frame` (overwritten in-place on each upload) solely for authenticated admin aiming/preview (`GET /api/admin/cameras/:id/frame`).
  - The vision prompt explicitly prohibits describing or identifying any person.
  - Request and vision error logs redact camera tokens (`/cam/[redacted]`), `authorization` / `cookie` headers, error bodies, and base64 image payloads.
- **Conservative Safety Bias:** A wrong `"free"` reading causes wasted trips. Machines switch to `"in_use"` after a single reading, whereas switching to `"free"` requires **two consecutive `"free"` readings** (`pending_state = "free"` confirmation). Blocked, dark, moved, or ambiguous units always resolve to `"unknown"`, never `"free"`.

---

## System Architecture & Data Flow

```mermaid
flowchart LR
    subgraph Capture["Camera Sources"]
        Phone["Phone / Browser\n/cam/:token"]
        File["Looping Video File\n/cam/:token"]
        CCTV["CCTV / IP Webcam\nscripts/cctv-bridge.mjs"]
    end

    subgraph API["Express 5 API (@workspace/api-server)"]
        Ingest["POST /api/ingest\nJPEG + Token Validation"]
        Gate["server/status.ts\nshouldAnalyse + refillAllowance"]
        Vision["server/vision.ts\nanalyzeFrame()"]
        ZonesAPI["GET /api/zones\nPublic Projection"]
        FeedbackAPI["POST /api/feedback\nThumbs Up / Down"]
        EventsAPI["POST /api/events\nUsage Telemetry"]
        AdminAPI["/api/admin/*\nBearer ADMIN_PASSCODE"]
    end

    subgraph Data["PostgreSQL (@workspace/db)"]
        DB[("zones, units, cameras,\nzone_status, unit_status,\nreadings, feedback, events,\ncamera_daily")]
    end

    subgraph External["AI Provider"]
        Gemini["Gemini API\n(VISION_MODEL, ThinkingLevel.LOW)"]
    end

    subgraph Client["Resident & Admin UI (@workspace/orbit)"]
        Home["/ & /z/:slug\n15 s Polling + Masking"]
        How["/how-it-works"]
        AdminUI["/admin\nZones & Traction"]
    end

    Phone -->|"64x36 diff / 120 s heartbeat"| Ingest
    File -->|"64x36 diff / 120 s heartbeat"| Ingest
    CCTV -->|"ffmpeg pipe JPEG (changed: true)"| Ingest

    Ingest --> Gate
    Gate -->|"allowance >= 1 & due"| Vision
    Vision -->|"JSON Schema"| Gemini
    Gemini -->|"Structured JSON"| Vision
    Vision --> DB
    Ingest --> DB

    Home --> ZonesAPI --> DB
    Home --> FeedbackAPI --> DB
    Home --> EventsAPI --> DB
    AdminUI --> AdminAPI --> DB
```

---

## Monorepo Structure

This repository is a `pnpm` workspace (`pnpm-workspace.yaml`) organized into deployable `artifacts/*`, shared `lib/*` packages, `scripts`, evaluation assets, and documentation:

```text
First-Build-Blueprint/
├── .agents/
│   └── memory/
│       ├── MEMORY.md                        # Agent architectural memory index
│       └── gemini-thinking.md               # Notes on Replit Gemini proxy thinkingLevel support
├── artifacts/
│   ├── api-server/                          # @workspace/api-server: Express 5 API + prod static host
│   │   ├── build.mjs                        # esbuild ESM bundler (dist/index.mjs)
│   │   ├── server/                          # Core domain logic, DB stores, vision client & unit tests
│   │   └── src/                             # Express app, Pino logger & /api route handlers
│   ├── mockup-sandbox/                      # @workspace/mockup-sandbox: Vite UI preview sandbox (/__mockup)
│   │   └── src/components/mockups/
│   │       └── orbit-visual-pass/           # CurrentHome.tsx & CurrentZone.tsx design snapshots
│   └── orbit/                               # @workspace/orbit: React 19 + Vite + Tailwind v4 PWA
│       ├── public/                          # manifest.webmanifest, icons (192/512/SVG), robots.txt
│       └── src/
│           ├── components/                  # Shell, status pills, machine grid, feedback, tracker, admin UI, shadcn/ui
│           ├── hooks/                       # use-zones, use-camera-feed, use-admin, use-mobile, use-toast
│           ├── lib/                         # capture, upload-schedule, freshness, machine-tile, admin-auth, IDs, time
│           └── pages/                       # Home (/), Zone (/z/:slug), Camera (/cam/:token), Admin (/admin), HowItWorks
├── docs/
│   └── CCTV.md                              # Setup & usage guide for scripts/cctv-bridge.mjs
├── eval/
│   ├── README.md                            # Instructions & labels.json schema for vision evaluation
│   ├── labels.json                          # Ground-truth annotations for 23 evaluation photos
│   ├── photo01.jpg ... photo23.jpg          # Labeled evaluation photo dataset
│   └── report.md                            # Latest recorded evaluation benchmark (gemini-3.8-flash)
├── lib/
│   ├── api-client-react/                    # @workspace/api-client-react: Orval TanStack Query v5 client + customFetch
│   ├── api-spec/                            # @workspace/api-spec: OpenAPI 3.1.0 spec & Orval generator config
│   ├── api-zod/                             # @workspace/api-zod: Orval-generated Zod v3 schemas & TS types
│   ├── db/                                  # @workspace/db: Drizzle ORM schema, pg pool & SQL migrations (0000-0004)
│   └── integrations-gemini-ai/              # @workspace/integrations-gemini-ai: @google/genai client wrapper
├── scripts/
│   ├── cctv-bridge.mjs                      # Cross-platform Node.js + ffmpeg bridge for RTSP/HTTP cameras
│   ├── post-merge.sh                        # Post-merge hook (pnpm install --frozen-lockfile && pnpm --filter db push)
│   └── src/
│       ├── eval.ts                          # CLI runner for vision benchmark (`pnpm run eval`)
│       ├── eval-metrics.ts                  # Pure accuracy metrics & Markdown report builder
│       ├── eval-metrics.test.ts             # Unit tests for evaluation metrics
│       └── hello.ts                         # Minimal workspace script check
├── package.json                             # Root scripts (test, eval, build, typecheck)
├── pnpm-workspace.yaml                      # Workspace members, shared dependency catalog, supply-chain security policy
├── replit.md                                # Project specification, agent rules & roadmap milestones
├── tsconfig.base.json                       # Strict ES2022 TypeScript compiler defaults
├── tsconfig.json                            # Workspace project references for shared libs
└── vitest.config.ts                         # Unified Vitest runner across server, frontend & scripts
```

---

## Core Mechanics & Domain Rules

### Browser & Video-File Camera Feeder (`/cam/:token`)

Implemented across [camera.tsx](artifacts/orbit/src/pages/camera.tsx), [use-camera-feed.ts](artifacts/orbit/src/hooks/use-camera-feed.ts), [capture.ts](artifacts/orbit/src/lib/capture.ts), and [upload-schedule.ts](artifacts/orbit/src/lib/upload-schedule.ts).

1. **Media Source:**
   - **Live Camera:** Requests `navigator.mediaDevices.getUserMedia` with `{ facingMode: { ideal: "environment" }, width: { ideal: 1280 }, height: { ideal: 720 } }` and `audio: false`. Automatically restarts after `2 s` if any video track ends, or retries after `10 s` if initialization fails.
   - **Video File:** Allows selecting a local video file, plays it muted on an infinite loop, and processes its frames identically to live camera feeds.
2. **Screen Wake Lock:** Requests `navigator.wakeLock.request("screen")` while active and automatically re-acquires the lock whenever `document.visibilityState` returns to `"visible"`. Surfaces `"kept awake"`, `"off"`, or `"not supported, keep screen on manually"` in the UI.
3. **Client-Side Change Detection (Every `5 s`):**
   - Renders the current video frame to a `64×36` canvas and computes a luminance grayscale vector (`0.299 * R + 0.587 * G + 0.114 * B`).
   - Computes normalized mean absolute difference (`meanAbsDiff`) against the `64×36` thumbnail of the **last frame that the server analysed** (`reply.analysed === true`).
   - Threshold: `DIFF_THRESHOLD = 12 / 255` (~`4.7%` average pixel shift).
4. **Upload Decision (`uploadDue`) & Encoding:**
   - Encodes frames via `encodeJpeg` scaled proportionally to max width `1024 px` at JPEG quality `0.7` (raw base64 without the `data:image/jpeg;base64,` prefix).
   - Uploads to `POST /api/ingest` under these exact spacing rules:
     - **Initial Frame:** Uploaded immediately (`changed: true`).
     - **Changed Scene:** When `differs` is true and at least `60 s` have elapsed since the last `changed: true` upload -> sends `changed: true`.
     - **Heartbeat:** When `120 s` have elapsed since any upload -> sends `changed: false` (keeps `last_seen_at` and `checked_at` alive without spending an AI call).
     - **Server Recheck:** When the server replies `recheck: true`, schedules the next upload `10 s` later (respecting the `60 s` changed-frame throttle).
     - **Offline / Error Backoff:** Retries with exponential backoff starting at `5 s` doubled per consecutive failure up to `120 s`, pausing attempts when `!navigator.onLine` and triggering immediately on the browser `online` event.

---

### Ingest Gate, Allowance Token Bucket & Locking

Implemented across [ingest.ts](artifacts/api-server/src/routes/ingest.ts), [store.ts](artifacts/api-server/server/store.ts), [status.ts](artifacts/api-server/server/status.ts), and [config.ts](artifacts/api-server/server/config.ts).

1. **Request Validation:**
   - `POST /api/ingest` validates `{ token, image, changed }` via `IngestFrameBody` (`image` max `2,000,000` chars; Express JSON body limit `3mb`).
   - Validates strict base64 characters (`^[A-Za-z0-9+/]+={0,2}$`, length divisible by 4) and verifies JPEG SOI (`0xFF 0xD8`) and EOI (`0xFF 0xD9`) marker bytes before opening a transaction.
2. **Transactional Serialization:**
   - Checks token existence, then opens a PostgreSQL transaction acquiring `SELECT ... FOR UPDATE` on the `zones` row first, then the `cameras` row. This guarantees multiple cameras or concurrent Autoscale workers never race on unit transitions or budget calculations. Demo zones reject ingestion (`401`).
3. **Token Bucket Allowance (`refillAllowance`):**
   - Budget rate defaults to `MAX_AI_CALLS_PER_DAY = 200` (configurable via env, enforced `>= 4`).
   - Refills smoothly over time at `daily / 86_400_000` tokens per millisecond.
   - Bucket capacity is capped at `daily / 4` (`50` tokens by default) and new cameras start full (`50` tokens).
   - Reserving an AI call deducts `1` token immediately (and updates `lastAttemptedAt` even if the model request fails, preventing rapid retry loops).
4. **Analysis Gate (`shouldAnalyse`):**
   - **Hard Guards (returns `false`):** `allowance < 1` OR `< 10 s` since `max(lastAnalysedAt, lastAttemptedAt)`.
   - **Triggers (returns `true` if guards pass):**
     1. `changed === true`
     2. `pending === true` — true when `zone.forceRecheck` is set (from resident thumbs-down feedback), `zone.checkedAt === null`, or any unit in the zone has `pendingState !== null`
     3. `!lastAnalysedAt` (first ever frame) OR `> 10 minutes` since `lastAnalysedAt`.
5. **Updates on Arrival vs. Analysis:**
   - Every valid frame updates `cameras.lastSeenAt`, overwrites `cameras.latestFrame`, updates `cameras.allowance`/`allowanceAt`, and increments `camera_daily.frames_received` (UTC day).
   - Frames arriving with `changed: false` refresh `zones.checkedAt = now` directly so quiet rooms remain `"live"`.
   - When `analyzeFrame()` succeeds (`result.ok === true`), the server records a row in `readings`, updates `zone_status` and `unit_status`, clears `zones.forceRecheck = false`, sets `zones.checkedAt = now`, sets `cameras.lastAnalysedAt = now`, and increments `camera_daily.analysed`.

---

### Gemini Vision Sensor (`server/vision.ts`)

Implemented in [vision.ts](artifacts/api-server/server/vision.ts) using [@workspace/integrations-gemini-ai](lib/integrations-gemini-ai/src/client.ts).

- **Model & Parameters:**
  - Model: `process.env.VISION_MODEL || "gemini-3.8-flash"`.
  - Thinking level: `ThinkingLevel.LOW` (see [gemini-thinking.md](.agents/memory/gemini-thinking.md): the Replit Gemini proxy rejects `THINKING_LEVEL_MINIMAL` on `gemini-3.8-flash` with HTTP 400).
  - Structured Output: `responseMimeType: "application/json"` with explicit `responseJsonSchema`, `maxOutputTokens: 8192`, `timeout: 25_000 ms`, `retryOptions: { attempts: 1 }`.
- **Prompt Template (`visionPrompt`):**
  ```text
  You are the sensor for a shared-facility status board. You receive one still frame from a fixed camera.
  Zone: {name}. Layout: {layoutHint}
  Units to report: {unit labels, or "none"}
  Return JSON only:
  - scene_ok: false if the view is blocked, too dark to judge, or the camera has clearly moved.
  - people_count: people visible, including partly visible ones.
  - units: one entry per listed unit with state ("free" | "in_use" | "unknown"), timer_minutes (the number on its display if you can read it clearly, otherwise null), confidence (0 to 1), evidence (up to 12 words on what you saw).
  Rules: report only what is visible. If a unit is hidden or unclear, answer "unknown" rather than guessing; a wrong "free" is the worst mistake. Do not describe or identify any person.
  ```
- **Validation & Failure Containment:**
  - Parsed against strict Zod schemas (`evidence` capped at `<= 12` whitespace-delimited words, `confidence` in `[0, 1]`, `people_count` non-negative integer).
  - If `scene_ok` is `false`, `people_count` becomes `null` and every unit becomes `"unknown"`.
  - Each configured zone unit requires **exactly one** matching entry in `raw.units`; missing or duplicate labels resolve to `"unknown"`.
  - Any SDK, network, JSON, or schema error logs only allowlisted `{ errorName, statusCode }` metadata and safely returns `{ ok: false, scene_ok: false, people_count: null, units: [...unknown] }`.

---

### Pure State Machine, Freshness & Remaining Time (`server/status.ts`)

All public status rules are pure functions in [status.ts](artifacts/api-server/server/status.ts) (with matching client-side staleness masking in [freshness.ts](artifacts/orbit/src/lib/freshness.ts)):

| Rule | Behavior |
| --- | --- |
| **Crowd Level (`crowdLevel`)** | `people_count === null` → `"unknown"`; `<= lowMax` → `"low"` (`Quiet`); `>= highMin` → `"high"` (`Packed`); between → `"medium"` (`Getting busy`). |
| **Unit Confirmation (`transitionUnit`)** | • `"in_use"` or `"unknown"` reading → applies immediately and clears `pendingState`.<br>• `"free"` reading when previously `"in_use"` or `"unknown"` → keeps existing state and sets `pendingState = "free"` (triggering `recheck: true` in `10 s`).<br>• `"free"` reading when `pendingState === "free"` (or already `"free"`) → transitions to `"free"`, clears `pendingState`, and updates `since`. |
| **Zone Freshness (`freshness`)** | 1. `!lastSeenAt` or `now - lastSeenAt >= 5 min` → `"offline"`<br>2. `forceRecheck === true` or `!checkedAt` or `now - checkedAt >= 5 min` → `"re-checking"`<br>3. Otherwise → `"live"`.<br>When `"offline"` or `"re-checking"`, `publicZone` and client `maskStaleZone` mask `people_count` to `null` and all units to `"unknown"` so stale numbers are never shown as live. |
| **Remaining Cycle Time (`remainingTime`)** | Only computed when `unit.state === "in_use"`:<br>• **Display (`time_source: "display"`):** When `timerMinutes !== null` and `confidence >= 0.8`, computes `ceil(timerMinutes - elapsedMinutesSince(updatedAt))`.<br>• **Estimated (`time_source: "estimated"`):** Otherwise computes `ceil(typicalCycleMin - elapsedMinutesSince(since))`.<br>Clamped to `>= 0`. |

---

### Demo Zones & 24-Hour Timelines

Configured in [demo-timelines.ts](artifacts/api-server/server/demo-timelines.ts), seeded in [seed.ts](artifacts/api-server/server/seed.ts), and projected in `demoStatus()` inside [status.ts](artifacts/api-server/server/status.ts).

- **Complete Isolation:** Zones with `is_demo = true` never accept camera frames, cannot have cameras attached (`409 Conflict`), cannot be edited via admin (`409 Conflict`), and never trigger `forceRecheck` or Gemini vision calls on resident thumbs-down feedback.
- **Deterministic Request-Time Projection:** `demoStatus()` formats the current instant into the timeline's timezone (`Asia/Kolkata`) using `Intl.DateTimeFormat` and calculates live counts/machine states from the 24-hour schedule:
  - **`demo-mess` ("Demo mess", `crowd`):** Repeats a 24-hour occupancy curve peaking around meals (`07:30` → 18 people, `12:00` → 22 people, `19:00` → 24 people) and quiet overnight (`00:00` → 0 people, `06:00` → 2 people, `23:00` → 1 person).
  - **`demo-laundry` ("Demo laundry", `machines`):** Models washers `W1`, `W2`, and `W3` running staggered 45-minute cycles starting at `07:00`, `09:00`, `12:00`, `16:00`, `19:00`, and `21:00` (`+0/+15/+30 min` offsets per unit). Zone state derives from active units (`0` busy → `"low"` / `Free now`, partial → `"medium"` / `Getting busy`, all busy → `"high"` / `All busy`).

---

## Database Schema & Migrations (`@workspace/db`)

Defined in [lib/db/src/schema/orbit.ts](lib/db/src/schema/orbit.ts) with 5 SQL migrations in [lib/db/drizzle/](lib/db/drizzle):

| Migration | Description |
| --- | --- |
| `0000_orbit.sql` | Initial tables: `zones`, `units`, `cameras`, `readings`, `zone_status`, `unit_status`. |
| `0001_admin.sql` | Adds `camera_daily` table and `zones.active_start`, `zones.active_end`. |
| `0002_feedback.sql` | Adds `feedback` table and `zones.force_recheck`. |
| `0003_usage_log.sql` | Adds `events` table with composite indexes on type/time, source, and device/time. |
| `0004_demo_timeline.sql` | Adds `zones.demo_timeline` JSONB column. |

### Tables Summary

1. **`zones`** — `id`, `slug` (unique), `name`, `type` (`"crowd"` | `"machines"`), `layout_hint`, `low_max` (default `5`), `high_min` (default `15`), `typical_cycle_min` (default `45`), `is_demo` (default `false`), `demo_timeline` (JSONB), `checked_at`, `active_start`, `active_end`, `force_recheck` (default `false`).
2. **`units`** — `id`, `zone` (FK → `zones.id` cascade), `label` (unique per zone via `units_zone_label`).
3. **`cameras`** — `id`, `zone` (FK → `zones.id` cascade), `token` (64-char hex, unique), `last_seen_at`, `last_analysed_at`, `last_attempted_at`, `allowance`, `allowance_at`, `latest_frame` (base64 JPEG, overwritten in-place).
4. **`readings`** — `id`, `zone` (FK cascade), `captured_at`, `raw_model_json` (JSONB), `people_count`.
5. **`zone_status`** — `zone` (PK & FK cascade), `state` (`"low"` | `"medium"` | `"high"` | `"unknown"`), `pending_state`, `since`, `updated_at`, `people_count`.
6. **`unit_status`** — `unit` (PK & FK cascade), `state` (`"free"` | `"in_use"` | `"unknown"`), `pending_state` (`"free"` | `null`), `since`, `updated_at`, `timer_minutes`, `confidence`.
7. **`camera_daily`** — `id`, `camera` (FK cascade), `day` (UTC `YYYY-MM-DD`, unique with `camera`), `frames_received`, `analysed`.
8. **`feedback`** — `id`, `zone` (FK cascade), `unit` (FK → `units.id` set null), `vote` (`"up"` | `"down"`), `status_shown`, `created_at`, `device_id`.
9. **`events`** — `id`, `device_id`, `event_type` (`"page_view"` | `"button_tap"`), `path`, `source` (`?src=`), `action`, `created_at`.

**Automatic Seeding (`seedIfEmpty`):**
On startup (in dev when `REPLIT_DEV_DOMAIN` is set) or on the first non-`/api/healthz` HTTP request, `seedIfEmpty()` acquires PostgreSQL transaction advisory lock `18742061`. If `zones` is empty, it creates `"Common room"` (`common-room`, crowd zone) with a freshly generated camera token (logged once at startup) and ensures `"Demo mess"` (`demo-mess`) and `"Demo laundry"` (`demo-laundry`, units `W1`–`W3`) exist with valid stored schedules.

---

## HTTP API Reference (`@workspace/api-spec`)

The canonical API contract is [lib/api-spec/openapi.yaml](lib/api-spec/openapi.yaml). Running `pnpm --filter @workspace/api-spec run codegen` regenerates both Zod validators (`@workspace/api-zod`) and React Query hooks (`@workspace/api-client-react`) via **Orval**.

### Public & Camera Endpoints

| Method & Path | Auth | Description | Key Status Codes |
| --- | --- | --- | --- |
| `GET /api/healthz` | None | Health probe returning `{ status: "ok" }`. Bypasses lazy DB seeding. | `200` |
| `GET /api/zones` | None | Repeatable-read snapshot of all public `Zone[]` statuses (masked if stale; never exposes tokens, frames, or raw readings). Sets `Cache-Control: no-store`. | `200` |
| `POST /api/ingest` | Camera token in body | Accepts `{ token, image, changed }`, validates base64 JPEG markers, updates `last_seen_at`, runs analysis gate + Gemini Vision if due, returns `{ analysed, status, recheck, last_analysed_at }`. | `200`, `400`, `401`, `413` |
| `POST /api/feedback` | None | Saves `{ zone_slug, unit_label, vote, status_shown, device_id }`. A `"down"` vote on a live zone sets `force_recheck = true`. | `201`, `400`, `404` |
| `POST /api/events` | None | Logs `{ device_id, event_type, path, source, action }` for `/` and `/z/:slug`. | `201`, `400` |

### Admin Endpoints

All `/api/admin*` routes pass through `requireAdmin` ([admin-auth.ts](artifacts/api-server/server/admin-auth.ts)), which sets `Cache-Control: no-store` and `Referrer-Policy: no-referrer`, verifies `Authorization: Bearer <ADMIN_PASSCODE>` using SHA-256 + `crypto.timingSafeEqual`, and fails closed with `503` if `ADMIN_PASSCODE` is unset.

| Method & Path | Description | Key Status Codes |
| --- | --- | --- |
| `GET /api/admin` | Returns UTC `day` and full `AdminZone[]` (cameras with `/cam/:token` path, daily counters, allowance remaining, last 20 raw readings, feedback summary & last 20 votes). | `200`, `401`, `503` |
| `GET /api/admin/traction` | Returns all-time `total_views`, `feedback_count`, `thumbs_up_rate`, source breakdown, and zero-filled 30-day UTC `daily` unique devices/views series. | `200`, `401`, `503` |
| `POST /api/admin/zones` | Creates a new live zone (`AdminZoneInput`) and its unit rows; generates URL-safe slug + 8-hex random suffix. | `201`, `400`, `401`, `503` |
| `PUT /api/admin/zones/:id` | Updates a live zone and reconciles units (resets zone/unit statuses and `checked_at`). Rejects demo zones. | `200`, `400`, `401`, `404`, `409`, `503` |
| `POST /api/admin/zones/:id/cameras` | Generates a new 32-byte random hex camera token for a live zone with a full initial allowance (`MAX_AI_CALLS_PER_DAY / 4`). Rejects demo zones. | `201`, `400`, `401`, `404`, `409`, `503` |
| `GET /api/admin/cameras/:id/frame` | Returns `{ image: string | null }` containing the sole latest retained base64 JPEG for admin aiming. | `200`, `400`, `401`, `404`, `503` |

---

## Frontend Application (`@workspace/orbit`) & Sandbox

### Routes

- **`/` (`pages/home.tsx`):** Resident board polling `GET /api/zones` every `15 s` while the tab is visible (`refetchOnWindowFocus: "always"`). Renders large color-coded status pills (`Quiet`/`Free now` green, `Getting busy` amber, `Packed`/`All busy` red, `Camera offline` / `Re-checking` / `Unclear` grey), hero numbers (`X people` or `X of Y free`), relative freshness timers (`useNow` 1 s ticker), and `"Demo data"` badges.
- **`/z/:slug` (`pages/zone.tsx`):** Detail page displaying the zone card, offline/re-checking disclaimers (suppressing old counts), zone-level `"Is this right?"` feedback row, and either:
  - **`MachineUnitGrid` (`components/machine-unit-grid.tsx`):** Responsive 2–3 column tile grid (`Free` / `In use` / `Unknown`) showing `Ready now`, `X min left` (`Read from display` or `Estimated`), or `No reliable estimate` (grey, never free), plus per-unit feedback buttons.
  - **Crowd unit list:** Row-based status + per-unit feedback for `crowd` zones that define units.
- **`/how-it-works` (`pages/how-it-works.tsx`):** Resident-facing 3-step explanation and plain-language privacy summary ("We keep" vs. "We never").
- **`/cam/:token` (`pages/camera.tsx`):** High-contrast dark camera console showing live preview, `checked` / `uploaded` / `analysed` counters, `64×36` diff score vs. threshold `12`, wake-lock status, retry countdown, and last server reply. Sets `noindex`.
- **`/admin` (`pages/admin.tsx`):** Passcode gate (persisted in `localStorage` under `orbit-admin-passcode` until locked or rejected) with two tabs:
  - **Zones:** Create/edit live zones (`ZoneForm`), add cameras with rendered SVG QR codes (`qrcode.react`) & copy buttons, view UTC daily usage/allowance, toggle on-demand latest frame preview (`CameraCard`), expand last 20 raw JSON readings (`ReadingsList`), and review resident feedback agreement rates (`FeedbackList`).
  - **Traction:** KPI cards (views, feedback, thumbs-up %, sources), 30-day UTC SVG line/area chart (`TractionChart`), `?src=` attribution list, and one-click `orbit-traction.csv` export (`TractionView`).

### PWA, Styling & Telemetry

- **Theme & Typography ([index.css](artifacts/orbit/src/index.css), [index.html](artifacts/orbit/index.html)):** Uses `Bricolage Grotesque` (UI) and `JetBrains Mono` (metrics/metadata) over a warm paper palette (`#F7F5EF` background, `#392DA9` indigo primary, coral accent, semantic `--st-low`/`--st-medium`/`--st-high`/`--st-grey` tokens) with `prefers-reduced-motion` support.
- **Installable PWA ([manifest.webmanifest](artifacts/orbit/public/manifest.webmanifest)):** `display: "standalone"`, `orientation: "portrait"`, `192×192` and `512×512` maskable PNG icons, and SVG favicon.
- **Anonymous Usage Telemetry (`UsageTracker`):** Tracks `page_view` (including `?src=` query tag) and `button_tap` events on `/` and `/z/:slug` under `orbit-anonymous-device-id`.
- **Visual Design Sandbox (`artifacts/mockup-sandbox`):** Independent Vite dev workspace (`/__mockup`, port `8081`) used during UI iteration (`CurrentHome.tsx`, `CurrentZone.tsx`).

---

## Vision Evaluation Suite (`eval/` & `@workspace/scripts`)

Run an offline evaluation of `analyzeFrame()` over the labeled photo set in [eval/](eval):

```sh
# Evaluate using configured VISION_MODEL (default: gemini-3.8-flash)
npm run eval

# Override model for a single run
npm run eval -- gemini-3.8-flash
```

- **Dataset Validation ([scripts/src/eval.ts](scripts/src/eval.ts)):** Ensures every `.jpg`, `.jpeg`, and `.png` in `eval/` has a matching entry in [eval/labels.json](eval/labels.json) (and vice versa), prevents path traversal, runs `analyzeFrame()`, and writes aggregate + per-photo results to [eval/report.md](eval/report.md) without writing image data or model evidence strings.
- **Metrics ([scripts/src/eval-metrics.ts](scripts/src/eval-metrics.ts)):** Computes exact people count, people count within `±1`, crowd level accuracy (`low <= 1`, `medium 2–3`, `high >= 4`), blocked-view detection (`view_blocked` vs. `!scene_ok`), machine unit state accuracy (total and per-label), analysis failure count, and the critical safety metric **false-free count** (`"Said free, was busy"`).

### Recorded Benchmark (`eval/report.md`)

Evaluated on **23 labeled crowd photos** (`photo01.jpg`–`photo23.jpg`, including blocked-view sample `photo23.jpg`) using **`gemini-3.8-flash`**:

| Metric | Result |
| --- | --- |
| Photos evaluated | `23` |
| Analysis failures | `0` |
| People count exact | `91.3% (21/23)` |
| People count within `±1` | `91.3% (21/23)` |
| Crowd level (`low <= 1`, `medium 2–3`, `high >= 4`) | `91.3% (21/23)` |
| Blocked-view detection | `100.0% (1/1)` |
| Machine unit state | `N/A (0/0)` |
| Said free, was busy (false-free count) | `0` |

> **Per-photo nuance:** All 21 non-blocked predictions matched ground truth exactly. On `photo21.jpg` (expected `1` person, `view_blocked` unlabeled) and `photo23.jpg` (expected `0`, `view_blocked: true`), the model flagged `scene_ok: false` (`view_blocked: yes`), causing `people_count` to resolve to `unknown` as designed.

---

## Laptop CCTV / IP-Camera Bridge (`scripts/cctv-bridge.mjs`)

For fixed RTSP cameras or spare Android phones running an IP-camera app, [scripts/cctv-bridge.mjs](scripts/cctv-bridge.mjs) (documented in [docs/CCTV.md](docs/CCTV.md)) provides a lightweight Node.js 18+ feeder:

- Captures a single JPEG frame from `RTSP_URL` (`rtsp://`, `http://`, or `https://`) via `ffmpeg` (`-rtsp_transport tcp` for RTSP, `10 s` I/O timeout, `30 s` kill timeout, scaled to `min(1024, iw)` width, max `16 MB`).
- Pipes the JPEG directly into memory—never writes frames to disk and never logs tokens, stream URLs, or frame bytes.
- POSTs `{ token, image, changed: true }` to `${ORBIT_URL}/api/ingest` every `INTERVAL_SECONDS` (default `60`).

### Quick Start

1. Install `ffmpeg` (`brew install ffmpeg` on macOS, `winget install --id Gyan.FFmpeg.Shared --exact` on Windows).
2. Create a camera in `/admin` and copy its token (from `/cam/<token>`).
3. Run the bridge:

```sh
ORBIT_URL="https://your-orbit-domain" \
CAMERA_TOKEN="your-camera-token" \
RTSP_URL="rtsp://username:password@192.168.1.50:554/stream1" \
INTERVAL_SECONDS=60 \
node scripts/cctv-bridge.mjs
```

> **Android IP Webcam testing:** Connect laptop and phone to the same private Wi-Fi, start **IP Webcam**, and pass `http://<phone-ip>:8080/shot.jpg` or `http://<phone-ip>:8080/video` as `RTSP_URL`.

---

## Configuration, Build & Deployment

### Environment Variables

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `PORT` | Yes | — | Listening port for `@workspace/api-server`, `@workspace/orbit`, or `@workspace/mockup-sandbox`. |
| `BASE_PATH` | Frontend build/dev | — | Vite base path (e.g., `/`). |
| `DATABASE_URL` | Yes | — | PostgreSQL connection string for `@workspace/db`. |
| `ADMIN_PASSCODE` | For `/admin` | — | Bearer passcode guarding all `/api/admin*` routes (fails closed with `503` if unset). |
| `AI_INTEGRATIONS_GEMINI_BASE_URL` | For vision/eval | — | Base URL for Replit Gemini AI integration proxy. |
| `AI_INTEGRATIONS_GEMINI_API_KEY` | For vision/eval | — | API key for Gemini AI integration. |
| `VISION_MODEL` | No | `gemini-3.8-flash` | Gemini model passed to `analyzeFrame()`. |
| `MAX_AI_CALLS_PER_DAY` | No | `200` | Daily token-bucket refill rate per camera (must be `>= 4`; cap is `1/4` of daily rate). |
| `LOG_LEVEL` | No | `info` | Pino log level (`logger.ts`). |
| `NODE_ENV` | Prod | — | Set to `production` to serve built static assets from `artifacts/api-server/public`. |
| `REPLIT_DEV_DOMAIN` | No | — | If set in non-production, triggers startup seeding with `https://<REPLIT_DEV_DOMAIN>`. |

### Common Workspace Commands

```sh
# Install dependencies (pnpm required; enforces 24h minimumReleaseAge)
pnpm install --frozen-lockfile

# Push Drizzle schema to PostgreSQL
pnpm --filter @workspace/db run push

# Regenerate Zod schemas & React Query client from OpenAPI spec
pnpm --filter @workspace/api-spec run codegen

# Run unit tests across API server, frontend & scripts
pnpm test

# Typecheck libraries and all workspace apps/scripts
pnpm run typecheck

# Development servers (typically run in separate terminals with PORT & BASE_PATH set)
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/orbit run dev

# Full production build (Vite SPA -> copied into artifacts/api-server/public + esbuild server bundle)
pnpm --filter @workspace/orbit run build:full

# Start production single-service server
NODE_ENV=production PORT=22982 node --enable-source-maps artifacts/api-server/dist/index.mjs
```

> **Platform Note (`pnpm-workspace.yaml`):** The workspace lockfile/overrides explicitly exclude non-`linux-x64` optional native binaries (for `esbuild`, `lightningcss`, `@tailwindcss/oxide`, `rollup`, and `@expo/ngrok-bin`) to optimize Replit `linux-x64` Autoscale deployments, and enforce `minimumReleaseAge: 1440` minutes for npm packages. Local installs on macOS or Windows may require adjusting those platform overrides locally before running `pnpm install`.

---

## Test Suite Overview

Configured in [vitest.config.ts](vitest.config.ts) across **13 test files** (841 lines total):

| Scope | Test File | Coverage |
| --- | --- | --- |
| **API Server** | [status.test.ts](artifacts/api-server/server/status.test.ts) | Unit hysteresis (`pending_state: "free"` confirmation), crowd thresholds, freshness (`offline`/`re-checking`/`live`), token-bucket refill, 10 s cooldown, remaining time (`display` vs. `estimated`). |
| **API Server** | [vision.test.ts](artifacts/api-server/server/vision.test.ts) | Prompt construction, Gemini request options (`ThinkingLevel.LOW`, 1 attempt), JPEG/PNG MIME types, blocked-scene & missing/duplicate label degradation, Zod failure handling, sanitized error logging. |
| **API Server** | [admin.test.ts](artifacts/api-server/server/admin.test.ts) | Timing-safe passcode verification, fail-closed `503`/`401` middleware, `no-store`/`no-referrer` headers, zone input validation, overnight active hours, UTC counter day formatting. |
| **API Server** | [admin-routes.test.ts](artifacts/api-server/server/admin-routes.test.ts) | End-to-end Express HTTP tests for `/api/admin`, `/api/admin/traction`, zone CRUD, camera creation, demo `409` guards, and latest-frame preview. |
| **API Server** | [feedback-routes.test.ts](artifacts/api-server/server/feedback-routes.test.ts) | `POST /api/feedback` validation, `404` unknown zone, `400` mismatched unit, `201` persistence. |
| **API Server** | [usage-routes.test.ts](artifacts/api-server/server/usage-routes.test.ts) | `POST /api/events` page view/button tap validation and path allowlisting (`/` and `/z/:slug` only). |
| **API Server** | [usage-metrics.test.ts](artifacts/api-server/server/usage-metrics.test.ts) | Zero-filling missing UTC days in 30-day traction series (`completeDailyCounts`). |
| **API Server** | [demo-status.test.ts](artifacts/api-server/server/demo-status.test.ts) | Timezone-aware 24-hour crowd/machine timelines, midnight boundary stability, unknown unit safety, schema validation errors. |
| **API Server** | [demo-store.test.ts](artifacts/api-server/server/demo-store.test.ts) | Isolation guarantees verifying demo zones never touch cameras, readings, AI calls, or `force_recheck`. |
| **Frontend** | [capture.test.ts](artifacts/orbit/src/lib/capture.test.ts) | Grayscale `meanAbsDiff` calculation and `uploadDue()` cadence (60 s change throttle, 120 s heartbeat, 10 s recheck, retry backoff). |
| **Frontend** | [freshness.test.ts](artifacts/orbit/src/lib/freshness.test.ts) | Client-side `maskStaleZone()` hiding stale live data after 5 minutes for both live and demo zones. |
| **Frontend** | [machine-tile.test.ts](artifacts/orbit/src/lib/machine-tile.test.ts) | Tile status labels, colors, and `"Read from display"` vs. `"Estimated"` subtitles. |
| **Scripts** | [eval-metrics.test.ts](scripts/src/eval-metrics.test.ts) | Evaluation crowd levels, ±1/exact counts, false-free counting, MIME detection, and CLI model overrides. |

---

## Roadmap Status & Notes

Compared against the milestones outlined in [replit.md](replit.md):

- **Implemented:** Core database & ingestion pipeline, `/cam/:token` phone & video-file camera feeder, Gemini Vision sensor (`gemini-3.8-flash`), pure status/allowance state machine, resident `/` & `/z/:slug` views, `/admin` zone/camera/QR/readings/preview management, resident feedback + recheck trigger, anonymous usage logging & `/admin` Traction CSV/chart dashboard, machines tile grid, 23-photo vision evaluation suite (`eval/`), 24-hour demo zones (`demo-mess`, `demo-laundry`), visual polish + `/how-it-works` + PWA manifest, and laptop CCTV bridge (`scripts/cctv-bridge.mjs` + `docs/CCTV.md`).
- **Remaining / Partial from `replit.md`:**
  - **Active hours enforcement:** `active_start` and `active_end` can be configured and stored per zone in `/admin`, where the UI notes *"Saved for scheduling only; not enforced yet."*
  - **Alerts ("Notify me when free"):** Browser chimes, vibration, and Web Push (VAPID + service worker) have not been implemented yet.
  - **Server-side thumbnail comparison for CCTV bridge:** `scripts/cctv-bridge.mjs` sends `changed: true` on each interval (protected by the server's 10 s cooldown and daily token bucket) rather than omitting `changed` for server-side 64×36 diffing.
