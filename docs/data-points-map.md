# Data Points → Impact → Formula

> **Scope / accuracy note:** This map is derived from the UI ↔ backend coverage
> table, not from reading source. The *formula* column states **what** each
> composite metric is and which data points feed it; the exact arithmetic
> (scoreBuild weights, `conf`→`tier` thresholds, `intel.grade` rubric) lives in
> the application source / `SPRINT_PLAN` and must be confirmed there before these
> are treated as authoritative. Items marked ❌ have **no backend source** today.

## Coverage summary

| New UI screen | Backend source | Coverage |
|---|---|---|
| Picks | `/projections/today` + `/projections/hrr/leaderboard` | ✅ Strong |
| Games + GameDetailDrawer | `/games/upcoming` | ✅ Strong |
| Record | `/scorecard/summary` + `/scorecard/trend` | ⚠️ Partial — no CLV, units, byTier, per-market avgEdge |
| Zones | `/projections/hrr/leaderboard` + `matchup_fit` | ❌ Weak — zone grid / bestZone / riskZone / quickRead have no source (Zone Fit in shadow mode) |
| PlayerDrawer (6 tabs) | mix of above + `/players/{id}/gamelogs`, `/props`, `/projections/explain/{id}` | ⚠️ Mixed |

---

## `/projections/today` — Picks engine

| Data point | What it impacts | Formula it's part of |
|---|---|---|
| `conf` (0–100) | Pick ranking, headline confidence badge | **Confidence score** = aggregate of the 7 scoreBuild components (weights TBD from source) |
| `tier` | Pick grouping / filtering (byTier in Record) | Derived bucket of `conf` (thresholds TBD) |
| `components` (7-component scoreBuild) | scoreBuild breakdown in Picks + PlayerDrawer | **scoreBuild** = the 7 weighted inputs that blend into `conf` |

## `/projections/hrr/leaderboard` — Picks + Zones

| Data point | What it impacts | Formula it's part of |
|---|---|---|
| `prob` | Edge calc, pick display | **Edge** = `prob` vs implied prob from `line`/`book` |
| `edge` | Pick value sort, per-market avgEdge (Record) | `edge = model_prob − implied_prob(line)` |
| `line` | Edge calc, display | Implied probability → Edge |
| `book` | Line source, CLV (Record) | **CLV** = closing line vs `book` line taken |
| `pitcher` | Matchup context, PlayerDrawer | Feeds matchup_fit / Matchup tab |

## `/games/upcoming` — Games + GameDetailDrawer

| Data point | What it impacts | Formula it's part of |
|---|---|---|
| `teams` | Game cards | Display / join key |
| `pitchers` | Matchup, Park/Matchup tabs | matchup_fit input |
| `weather` | Game intel, projection adjustment | scoreBuild / projection modifier |
| `intel.grade` | GameDetailDrawer intel badge | **intel.grade** = graded composite of weather + lineups + plays (rubric TBD) |
| `lineups` | Confirmed-lineup gating, intel.grade | intel.grade input |
| `plays` | Game intel feed | intel.grade input |

## `/scorecard/summary` + `/scorecard/trend` — Record ⚠️ partial

| Data point | What it impacts | Formula it's part of | Status |
|---|---|---|---|
| summary fields | Record headline stats | W/L, hit-rate aggregates | ✅ exists |
| **CLV** | Record quality metric | `CLV = closing_line − line_taken` | ❌ missing — needs build |
| **units** | Bankroll / ROI display | `units = Σ(stake × result)` | ❌ missing |
| **byTier** | Record breakdown by tier | group `summary` by `tier` | ❌ missing |
| **per-market avgEdge** | Record edge-by-market | `mean(edge)` grouped by market | ❌ missing |

## Zones ❌ weak — no backend source

| Data point | What it impacts | Formula it's part of | Status |
|---|---|---|---|
| `matchup_fit` | Zones, PlayerDrawer Matchup | matchup_fit score | ✅ partial |
| **6-cell zone grid** | Zones screen, PlayerDrawer zone tab | Zone Fit per-zone output | ❌ shadow mode → neutral for all rows (SPRINT_PLAN P2) |
| **bestZone / riskZone** | Zones highlights | argmax / argmin of zone grid | ❌ no source |
| **quickRead** | Zones summary text | narrative over zone grid | ❌ no source |

## PlayerDrawer (6 tabs) ⚠️ mixed

| Data point | What it impacts | Formula it's part of | Status |
|---|---|---|---|
| `/players/{id}/gamelogs` | Form tab | rolling Form metric | ✅ OK |
| Park data | Park tab | park factor adjustment | ✅ OK |
| `matchup_fit` | Matchup tab | matchup_fit | ✅ OK |
| `/props` | Props tab | prop edge vs `line` | ✅ OK |
| `/projections/explain/{id}` | scoreBuild + narrative tabs | 7-component scoreBuild explainer | ⚠️ gaps |
| zone grid | zone tab | Zone Fit (see Zones) | ❌ blocked by shadow mode |
| narratives | narrative tab | text gen over components | ⚠️ gaps |

---

## Open formula questions (confirm against source / `SPRINT_PLAN`)

1. Exact weights of the 7 scoreBuild components → `conf`.
2. `conf` → `tier` bucket thresholds.
3. `intel.grade` grading rubric (weather + lineups + plays).
4. Whether `matchup_fit` and Zone Fit share inputs once Zone Fit leaves shadow mode.
