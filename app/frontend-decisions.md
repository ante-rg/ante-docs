# Ante dashboard: frontend decisions

Layout: wireframe variant A (review queue, player case, operators, about the score). Agreed 9 November 2026.

## Structure
1. User: the responsible-gambling (RG) team of a casino group with five licensed brands (P1–P5), monitoring players because the regulator's licence conditions require it. Every user sees all five brands; there is no per-user brand scoping in the MVP. Changed 10 November 2026 (ante-app#8), in line with the 26 October kickoff; it replaces "national regulator's supervisory officer".
2. Home screen: review queue, one row per player, sorted by rank / queue size inside the player's brand. Row opens the player case.
3. Screens: review queue, player case, operators, about the score (model card in the UI; text from the DS team). Operators compares the group's five brands. Per-brand model quality lives on "About the score", not on Operators.
4. Blind review hides score, band, rank, reasons and source (model list vs rule list). Enforced by the API. Used for the team's blind comparison of the model list and the rule list; lands in MS4.
5. Review outcome: Intervention needed / No concern / Not enough data to decide, plus optional note. Stored append-only; becomes human labels. Each week is reviewed on its own: a review saved for one week does not take the player out of "To review" in later weeks. The blind sample is judged once. Changed 22 December 2026.
6. Time axis: calendar dates, always UTC, shown like `19 Oct 2026`. The data is dated from one `day_zero`; the API sends whole days and the web turns them into dates. The chosen week is marked on charts. Changed 22 December 2026; it replaces "day since first activity".
7. Week control in the header, "Queue for Monday": a date input limited to Mondays, previous and next week buttons, and Play by weeks. A typed date that is not a Monday moves back to the Monday before it. Every dashboard GET takes `as_of_day`; the week is kept in the URL (`?week=2026-10-19`). It replaces the day slider.
8. UI language: English.
9. Reasons are template sentences filled from SHAP values by the DS team. LLM case summary is a stretch goal only.
10. UI stack: React 19 (Vite), own CSS on design tokens, Radix Primitives, visx, Biome for lint and format. No Tailwind or component kits.
11. Desktop-first from 1280px; usable at 400px, no separate mobile design.
12. Risk bands by rank inside each brand, one queue per week: High = top 5% of the brand's queue, Elevated = the rest of the top 20%, Low = rest, rounded up. A score of 0 is always Low. There is no capacity field; the queue shows High by default. A player outside the week's queue has no score, rank or band. The app does not show the reason, but activity in the last 7 days without a place in the queue lets a reader infer a self-exclusion; blind mode does not.

## Visual style
13. Direction "inspector's file": cool grey-blue paper, navy ink, no casino or control-room look. Tokens in `web/src/styles/tokens.css`.
14. Risk scale is one warm family, never red/green: High = oxblood filled chip, Elevated = ochre outlined chip, Low = plain text. Band is always shown by shape and colour together.
15. Typeface: Atkinson Hyperlegible Next for everything, tabular figures in tables.
16. Light and dark themes, following the system setting.
17. The one bold element is the player timeline (risk score with band zones, deposits per day, loss-chasing days, first-high and first-rule markers, replay cut-off). Everything else stays quiet.
18. The case view leads with "Model flagged high on <date>. First fixed rule fired on <date>." This is the project's core claim shown per player.

## Backend implications
19. Replay data is precomputed for every eligible player and Monday cutoff and loaded into Postgres; changing the week never triggers scoring. Daily scores are a separate research question for later.
20. Go API calls the Python scorer over internal HTTP/JSON (gRPC only mentioned as a scaling option).
21. Dashboard behind Cloudflare Access (email one-time code); ingest uses a per-brand (operator) API key. No in-app roles in the MVP.
22. Reviews table is append-only with reviewer email from Cloudflare Access and a blind flag.
