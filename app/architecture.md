# Ante: architecture

Ante is a monitoring system for the responsible-gambling (RG) team of a casino group with five licensed brands (P1–P5). The regulator's licence conditions require the group to monitor its players. The brands' platforms send player game events; the system ranks players by review priority and gives the RG team a review queue, a case view with reasons, and a per-brand overview. Every user sees all five brands.

This document is the build spec for [`ante-app`](https://github.com/ante-rg/ante-app). The API contract is in [`openapi.yaml`](https://github.com/ante-rg/ante-app/blob/main/openapi.yaml). UI decisions are in [`frontend-decisions.md`](frontend-decisions.md); visual tokens are in [`web/src/styles/tokens.css`](https://github.com/ante-rg/ante-app/blob/main/web/src/styles/tokens.css).

## 1. Components

```mermaid
flowchart LR
  subgraph users[Users]
    rg[RG team browser]
    op[Brand platform or replay script]
  end

  subgraph cf[Cloudflare]
    access[Access: email one-time code / service token]
  end

  subgraph server[Team server, Docker Compose]
    tunnel[cloudflared on the host]
    api["api (Go, chi)<br/>serves the web build<br/>/api/v1/* /ingest/v1/* /healthz"]
    scorer["scorer (Python, FastAPI)<br/>internal only"]
    pg[(PostgreSQL 16)]
    wt[watchtower]
  end

  subgraph gh[GitHub]
    ci[Actions: lint, test, publish, deploy]
    ghcr[(ghcr.io images)]
  end

  subgraph ds[ante-research]
    art["artifacts/&lt;model_version&gt;/<br/>parquet + model_card.json"]
    pkg[feature package + model]
  end

  rg --> access --> tunnel --> api
  op -- X-API-Key --> access
  api -- POST /score --> scorer
  api --> pg
  scorer -- read-only role --> pg
  art -- "api/cmd/loader" --> pg
  pkg -. "pinned by tag (planned)" .-> scorer
  ci -- push images --> ghcr
  ci -- "POST /v1/update (service token)" --> access
  access --> wt
  wt -- pull --> ghcr
  wt -- restart --> api
  wt -- restart --> scorer
```

| Component | Tech | Owns |
|---|---|---|
| `api` | Go 1.27, chi, pgx, sqlc, goose, oapi-codegen strict server | Dashboard read API, reviews, ingest, auth, audit log. Serves the built frontend. |
| `loader` | Go command in the same module (`cmd/loader`), parquet-go | Loads DS artifacts into Postgres, idempotent per `model_version`. |
| `fakeartifacts` | Go command (`cmd/fakeartifacts`) | Writes a synthetic `artifacts/dummy-v0/` set in the §4 format until the data science team publishes real artifacts. |
| `scorer` | Python 3.12, FastAPI, its own rule baseline today; the data science feature package pinned by tag is planned, not built | Scores one player from stored events. With the package (planned), same feature code as training. Internal only. |
| `web` | React 19 + TypeScript, Vite, React Router, TanStack Query, Radix Primitives, visx, Biome | Four screens from wireframe A. |
| `postgres` | PostgreSQL 16 | All state. |
| `cloudflared` | Cloudflare Tunnel, already running on the server host (not in compose) | Public entry. No open inbound ports on the server. |

The scorer is only on the internal Docker network. Only `api` talks to it.

## 2. Two data paths

**Replay path (the dashboard).** Scores for every eligible player and Monday cutoff are computed offline and loaded by `loader`, which also computes the ranks. The dashboard only reads. Changing the week is an indexed query, never a re-score.

**Ingest path (live demo of the operator integration).** `POST /ingest/v1/events` stores a batch of events, calls the scorer for that player and returns the score, band and reasons. This shows how an operator would integrate. Live scores are written to `live_scores` and never overwrite the precomputed replay data. The scorer counts days in 24-hour steps from the player's first event and puts a session on the day it starts, because ingest events carry no calendar time. The replay uses UTC days and the session's end plus 1 hour, so near the edge of a window the two can count a session differently.

### Scorer internal API

Not part of `openapi.yaml`; only `api` calls it.

```
POST http://scorer:8000/score
{ "operator_code": "P3", "player_id": "S086" }
→ 200 { "score": 0.91, "reasons": [{ "code", "text", "weight" }], "model_version": "v0.3.0", "last_event_order": 640616 }
GET  http://scorer:8000/healthz → { "status": "ok", "model_version": "v0.3.0" }
```

The scorer reads the player's events from Postgres with a read-only role and today scores them with its own rule baseline. Planned, not built: it builds features with the data science team's feature package, and loads the model file from `artifacts/<model_version>/model/`. Timeout from `api`: 5 s. If the scorer fails, `api` still stores the events and answers 503 with `score: null`.

## 3. Replay semantics

Decided 22 December 2026: the dashboard shows one queue per week, at the Monday cutoffs of the `ante-research` prediction protocol, with calendar dates on screen. Daily scores are a separate research question for later.

**Days and cutoffs.**

- `day_zero` is a Monday in `model_card.json`, common to all players. `day` is whole UTC days since `day_zero`. Files, database and API use integers; the web turns them into dates.
- A **cutoff** is a day divisible by 7, a Monday at 00:00 UTC. A score or a rank exists only at a cutoff.
- A session or an event belongs to the day of its end (or time) plus 1 hour, so what is available at cutoff `c` is what has `day < c`. The artifacts apply this rule; the app does not recompute it.
- Look-back windows of `w` days hold the days `c - w` to `c - 1`, so they start 1 hour earlier than the protocol's `(c - w days, c - 1 hour)`. The end of the window is the same.

**Eligibility.** A row in `weekly_scores.parquet` means the player is in that week's queue. The app does not decide eligibility. `api/cmd/baseline` makes a player eligible at cutoff `c` if a session of theirs ended after `c - 7 days` and before `c - 1 hour`, and no self-exclusion was recorded at or before `c`. It makes no cutoff after the data ends (1 November 2026), so the last one is 26 October 2026.

**One queue per brand.**

- Rank is inside the player's own brand. Equal scores are ordered by `md5(player_id:day)`, then `player_id`.
- With `n` players in the brand's queue, `high` is `rank <= ceil(n * 0.05)`, `elevated` is the rest up to `ceil(n * 0.2)`, and `low` is everyone else. A score of 0 is always `low`.
- The queue screen shows all brands together, ordered by `rank / n`, or one brand by filter.

**What a request returns.**

- `as_of_day` must be a cutoff between `replay.min_day` and `replay.max_day` (the first and last cutoff with ranks), else the answer is 400. It defaults to `replay.default_day`. The baseline opens on 26 October 2026, the last week with players in the queue. That week has no complete 30-day follow-up in the data, so it is outside the evaluation.
- Activity on or after `as_of_day` is never returned. Scores, bands, rule flags and first-high days of cutoffs up to and including `as_of_day` are returned, because each was built from data before its cutoff. Reviews are listed if their `as_of_day` is not after the requested one.
- A player whose first activity is not before `as_of_day` is not found (404).
- A player who is not in the week's queue still has a case with the history up to the cutoff, without score, rank, band or reasons. The app does not show the reason, but activity in the last 7 days without a place in the queue lets a reader infer a self-exclusion; blind mode does not. In blind mode the response does not say whether the player is in the queue.
- The frontend keeps the week in the URL query (`?week=2026-10-19`) so a view can be shared.

## 4. Data handoff from ante-research

The data science team publishes a versioned folder `artifacts/<model_version>/`. The loader validates and loads it. This folder is the contract between the two repositories; changes to it need a PR in both. Until the first real artifacts exist, `api/cmd/fakeartifacts` writes a synthetic `artifacts/dummy-v0/` set in this format, so the app can be built and demonstrated end to end, and `api/cmd/baseline` writes rule-baseline artifacts from the v4 export (day zero 2021-11-01).

| File | Grain | Columns |
|---|---|---|
| `players.parquet` | player | `player_id`, `operator_code`, `first_day`, `last_day`, `session_count`, `deposit_count` |
| `weekly_scores.parquet` | eligible player × cutoff | `player_id`, `day`, `score` (0–1), `reasons` (JSON list of `{code, text, weight}`, top 3) |
| `daily_activity.parquet` | player × day with activity | `player_id`, `day`, `deposits_n`, `deposits_eur`, `sessions_n`, `play_minutes`, `net_result_eur`, `chase_sessions_n`, `night_sessions_n`, `end_balance_eur` |
| `sessions.parquet` | session | `player_id`, `session_no`, `day`, `duration_s`, `deposits_n`, `deposits_eur`, `net_result_eur`, `is_night`, `is_chase` |
| `rule_flags.parquet` | player × cutoff × rule | `player_id`, `day`, `rule_id`, `rule_text` |
| `review_sample.parquet` | player | `player_id`, `source` (`model` / `rules` / `both`), `position` (shuffled order) |
| `model_card.json` | model | text sections, metrics per window and per held-out operator, known limits (shape below) |

Reason texts are written by the DS team (template sentences filled from SHAP values). The backend stores and returns them as they are; it never builds reason text itself.

### Rules the loader enforces

The loader rejects the whole folder on the first broken rule and names the file, row and column, never a value or an ID. A rejected folder leaves the active model untouched.

- Every file and column above must exist with the listed name; extra columns are rejected.
- Column types: text is a byte array holding valid UTF-8 without NUL bytes; integers are INT32 or INT64 within the INT32 range; numbers are FLOAT or DOUBLE; `is_night` and `is_chase` are booleans. Only `end_balance_eur` may be null.
- `players.parquet`: at least one row; `player_id` unique and non-empty; `operator_code` non-empty; `last_day` 0–36500; `first_day` between 0 and `last_day`; `session_count` and `deposit_count` 0 or more.
- Every `player_id` in the other files exists in `players.parquet`.
- `weekly_scores.parquet`: `day` divisible by 7, with `first_day < day <= last_day + 7`; one row per player and day; `score` from 0 to 1; `reasons` a JSON array of at most 3 objects, each with a string `code`, a string `text` (neither containing a NUL character) and a number `weight`.
- `daily_activity.parquet` and `sessions.parquet`: `day` between the player's `first_day` and `last_day`.
- `daily_activity.parquet`: one row per player and day; `deposits_n`, `deposits_eur`, `sessions_n`, `play_minutes`, `chase_sessions_n` and `night_sessions_n` 0 or more; amounts and minutes finite, and `net_result_eur` and `end_balance_eur` may be negative.
- `sessions.parquet`: `session_no` unique per player; `duration_s`, `deposits_n` and `deposits_eur` 0 or more; amounts finite.
- `rule_flags.parquet`: `day` divisible by 7 and after `first_day`; `rule_id` and `rule_text` non-empty; one row per player, day and rule.
- `review_sample.parquet`: one row per player; `source` is `model`, `rules` or `both`; `position` is exactly `1..n` with no gaps.
- `model_card.json`: the rules below.

### What loading does

- One transaction. The new model becomes the active one; loading a `model_version` again replaces it.
- One database holds one dataset: players that are not in `players.parquet` are removed with their activity, sessions, rule flags, scores, ranks and review samples. Activity, sessions and rule flags of the players that stay are replaced.
- Reviews, brands and their API keys, ingested events and live scores stay.
- If reviews exist and `day_zero` differs from the active model's, the load is refused, because a review's `as_of_day` would change its date.
- The ranks and bands of the loaded model are computed at the end of the load.

### `model_card.json`

Stored as is; the API serves the fields below and drops unknown keys. Unknown keys are allowed.

| Field | Type | Required | Notes |
|---|---|---|---|
| `model_version` | string | yes | equals the folder name |
| `synthetic` | boolean | no, default false | true for generated data |
| `trained_at` | RFC 3339 date-time | no | not shown in the UI |
| `summary`, `label_definition`, `intended_use`, `data_protection`, `ethical_risks` | string | yes | plain text, shown as written |
| `limits` | string array | yes, may be empty | one known limit per item |
| `day_zero` | string `YYYY-MM-DD` | yes | a Monday; day 0 of every file. Artifacts from the v4 export use `2021-11-01` and the same player IDs as the baseline (`A00001`…, all accounts in the order of SHA-256 of `net_id/player_id`), so that saved reviews keep their date and player |
| `default_day` | integer | yes | a cutoff that has scores; the week the dashboard opens |
| `dataset_version`, `feature_set_version` | string, string | no | versions |
| `metrics` | array | yes, may be empty | rows below |

Metric row: `window_days` (7, 14 or 30), `split` (`all` or an operator code in `players.parquet`), `method` (`model` or `rules`), `early_recall` (0–1), `median_lead_days` (0–36500, or null when nothing was caught). `(window_days, split, method)` is unique. Integers must be written as integer literals (`10`, not `10.0`).

### Scorer package and contract fixtures

- Planned, not built (the scorer runs its own rule baseline today): the scorer pins the data science package by git tag: package `ante` from `ante-research`, first tag `v0.1.0`. The model files live in `artifacts/<model_version>/model/`.
- Planned, not built: `fixtures/contract/` in `ante-research` holds synthetic players only: `events.jsonl` (one JSON object per line, `{"player_id": ..., "operator_code": ..., ...event fields}` in the ingest API's `Event` shape) and `expected.json` (`[{"player_id", "score", "reasons"}]`, the offline score after the player's last event). The app's CI ingests the events and requires `|live - expected| < 1e-6` per player.

### Indicator values

Planned, not built: the case does not show these indicators yet.

The app will derive per-window indicators for the player case (deposits, sessions, play time, chase and night sessions over 7, 14 and 30 days) from `daily_activity.parquet`, which already has one row per player and active day. No extra file is needed. If the model uses indicators that cannot be derived from it, they come as a new `daily_indicators.parquet` (`player_id`, `day`, `code`, `window_days`, `value`), agreed in a PR to both repositories first.

## 5. Database

Migrations with goose in `api/migrations`. Queries with sqlc in `api/internal/store/queries`.

```sql
operators      (code text pk, name text, api_key_hash text)
players        (player_id text pk, operator_code text fk, first_day int, last_day int, session_count int, deposit_count int)
models         (model_version text pk, card jsonb, loaded_at timestamptz, is_active bool)
weekly_scores  (model_version, player_id, day int, score real, reasons jsonb, pk(player_id, model_version, day))
weekly_ranks   (model_version, day int, player_id, operator_code, score real, rank int, queue_size int, band text,
                pk(model_version, day, player_id))
daily_activity (player_id, day, ...numeric columns..., pk(player_id, day))
sessions       (player_id, session_no, day, ..., pk(player_id, session_no))
rule_flags     (player_id, day, rule_id, rule_text, pk(player_id, day, rule_id))
review_sample  (model_version, player_id, source text, position int)
reviews        (id bigserial pk, player_id, as_of_day int, outcome text, note text, reviewer text,
                blind bool, model_version text, created_at timestamptz default now())   -- append-only
events         (operator_code, player_id, event_order bigint, payload jsonb, received_at timestamptz,
                pk(operator_code, player_id, event_order))
live_scores    (player_id, scored_at timestamptz, last_event_order bigint, score real, reasons jsonb, model_version text)
audit_log      (id bigserial, at timestamptz, actor text, method text, path text, status int)
```

The loader fills `weekly_ranks` from `weekly_scores` with window functions partitioned by brand and day. Migration 00006, which introduced the weekly tables, empties the replay tables (brands, API keys, events and live scores stay) and stops with an error if `reviews` has rows.

`reviews` is append-only. A player counts as reviewed in a week if a review was saved for that week (`as_of_day`), and the latest such row is the outcome in the queue. Reviews of other weeks are the history shown in the case view. The blind sample is judged once, so there the caller's own blind review of this or any earlier week counts.

## 6. Blind review

Blind mode is enforced by the server, not by blurring in the browser.

- `GET /api/v1/queue?mode=blind` returns the players from `review_sample` in `position` order, with `score`, `band`, `rank`, `source` and `reasons` omitted.
- `GET /api/v1/players/{id}?mode=blind` omits the same fields.
- Reviews saved in blind mode carry `blind = true`. The comparison (model list vs rule list) is computed afterwards from `reviews` joined to `review_sample`.

## 7. Auth and audit

- Dashboard: Cloudflare Access in front. `api` trusts the `Cf-Access-Authenticated-User-Email` header only when the request also carries a valid `Cf-Access-Jwt-Assertion` (verify against the team's JWKS). In local development, `AUTH_DEV_USER` replaces both.
- Ingest: `X-API-Key` per operator, stored as a hash. A key can only write its own operator's players.
- Every request is written to `audit_log` with the actor (email or operator code).

## 8. Deployment

- Server: the team's own machine (Ubuntu 24.04, amd64). Images are built for `linux/amd64` only.
- `deploy/docker-compose.yml`: `postgres`, `api` (also serves `web`, published on `127.0.0.1:8080` only), `scorer` (internal network only), and `watchtower` (`nickfedor/watchtower`, under the `server` profile, HTTP API on `127.0.0.1` only). There is no `cloudflared` container: the tunnel already runs on the host and routes `ante.<domain>` to `http://localhost:8080`, with Cloudflare Access in front.
- GitHub Actions in `ante-app` (`ci.yml`): on PR, lint and tests for Go, Python and TypeScript, a generated-code drift check, the contract test (planned, not built), and an image build with a compose smoke test; on `main`, a `publish` job pushes `ghcr.io/ante-rg/ante-app` and `ghcr.io/ante-rg/ante-app-scorer` (`:<sha>` and `:latest`) only after every check passes.
- A `deploy` job follows `publish`. It calls Watchtower's HTTP API (`POST /v1/update`) on a second hostname protected by Cloudflare Access with a service token, then polls `/healthz` until its `version` equals the commit SHA, and fails after a timeout. GitHub holds only the Access service token and the Watchtower token: no SSH keys, no inbound ports.
- Fallback for the viva: `make up` (compose with `deploy/local.yml`) on a laptop with the synthetic dataset.

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant GH as GitHub Actions
  participant R as ghcr.io
  participant CF as Cloudflare Access
  participant W as Watchtower
  participant A as api
  Dev->>GH: merge PR into main
  GH->>GH: lint + test (Go, Python, web)
  GH->>R: publish ante-app:SHA, ante-app-scorer:SHA (+ latest)
  GH->>CF: POST /v1/update with service token
  CF->>W: forward
  W->>R: pull latest
  W->>A: restart containers
  loop until version == SHA or timeout
    GH->>CF: GET /healthz with service token
    CF->>A: forward
    A-->>GH: { status, version }
  end
```

## 9. Contract test

Planned, not built.

One CI job will check that the scorer and the offline model agree:

1. Take `fixtures/contract/` (a few synthetic players with their events and the expected scores from `ante-research`).
2. Feed the events through `POST /ingest/v1/events`.
3. Assert `|live_score - expected_score| < 1e-6` for each player.

This is the check that catches training/serving skew (time zones, session boundaries, rounding).

## 10. Data rules

- Raw parquet files and `artifacts/` are never committed. `.gitignore` covers `*.parquet` and `artifacts/`.
- The public repositories contain code, aggregates, the synthetic dataset and fixtures only.
- Logs never contain event payloads.
