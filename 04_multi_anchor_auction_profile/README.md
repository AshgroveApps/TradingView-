# 04 — Multi-Anchor Auction Profile

> **Native-only footprint profile with cumulative multi-anchor context and a separate autonomous approximation script.**

- Validation: **Tested with limitations** (Pine: **Static analysis only**)
- Data status (native script): **native-only**
- Data status (approximation script): **approximation**
- Plan / feed: Premium/Ultimate for native footprint (`request.footprint`); autonomous approximation script for plans without footprint access (no `request.footprint`)
- API endpoints: none

## Files

- `indicators/04_multi_anchor_auction_profile/04_multi_anchor_auction_profile.pine` — native-only (exactly one `request.footprint()` call, no geometric POC/VA fallback)
- `indicators/04_multi_anchor_auction_profile/04_multi_anchor_auction_profile_approximation.pine` — autonomous approximation-only (no `request.footprint()`, OHLCV/geometric references only, not volumetric)
- `python/research/p04_profile.py` — Python reference helpers (documented/profile descriptors; not a 1:1 runtime mirror of Pine native footprint accumulation)
- `docs/METRIC_REGISTRY.md`, `docs/ALERT_REGISTRY.md`, `docs/catalog.json` — authoritative metric/reason-code definitions

## What it does

### Native script (source of truth for native footprint behavior)
- Uses **exactly one** native `request.footprint(ticksPerRow, vaPercent, imbalancePercent)` call.
- Computes the **bar profile** from real footprint rows: POC = midpoint of the row with maximum total volume (`row.total_volume()`), Value Area = minimal contiguous rows centred on POC reaching `va_percent` of total volume, VAH/VAL from included row bounds.
- Accumulates **Session/Daily/Weekly/Monthly cumulative anchor profiles** from native footprint rows on confirmed bars into aligned price bins (best-effort within Pine memory/object/loop limits). Session anchor follows the configured session window; Daily/Weekly/Monthly reset on period changes.
- Shows **Top-N footprint rows** from the single `fp.rows()` source (by total volume desc, tie-break by price desc) with price, total/buy/sell volume, delta, and native buy/sell imbalance flags (affected by Imbalance % input).
- Tracks **bar POC migration** vs previous confirmed native bar POC (computed before updating the stored reference). Preset thresholds are proportional to footprint row size: Conservative 3.0×, Balanced 1.5×, Aggressive 0.75× (`ticks per row`). No migration signal without a prior reference and no migration on missing data.
- Evaluates **Acceptance/Rejection temporally** on each confirmed bar against the **prior available reference Value Area** (previous confirmed native bar VA), not the same bar’s VA: `ACCEPTED` if close inside prior `[VAL, VAH]`, `REJECTED` if outside when a prior reference exists, `INSUFFICIENT DATA` when reference/data is missing. Missing data is never classified as rejection. Acceptance streak counts consecutive `ACCEPTED` evaluations.
- Draws **prior HTF reference lines** (confirmed prior-period Day/Week/Month High/Low via `request.security(..., [1], lookahead_on)`) only when supported by chart timeframe; not lower-TF intrabar aggregation and not full HTF volume profiles.
- Draws **independent historical VA boxes** for confirmed native bars with valid VA, with explicit bar-count expiry (bounded by Pine box limits).
- Emits **confirmed-bar alerts** with dynamic `alert()` messages (no `{{...}}` placeholders inside `alert()`), no stale/duplicate triggers per bar close, literal reason codes, and native data-state context.

When native footprint data is unavailable/unsupported/missing on a bar, the native script shows explicit unavailable/missing states (`N/A`, `UNAVAILABLE`) and **does not substitute geometric POC/VA**.

### Approximation script (separate, clearly labelled)
- Makes **no `request.footprint()` call** and uses no native bid/ask/footprint row data.
- Does **not** produce a true volume profile, real volumetric POC/VAH/VAL, or native observations. Any price/range references are geometric/OHLCV approximations only and must not be interpreted as volumetric profile data.
- Native observations = 0; approximation/missing observations tracked separately. Not mixed with native statistics.

## Definitions

- **Confirmed Bars**: count of confirmed bars observed (`barstate.isconfirmed`), not `bar_index + 1`.
- **Native Observations**: confirmed bars with usable native footprint data (native script).
- **Approximation Observations**: confirmed bars with usable approximation data (approximation script); 0 in native script.
- **Missing Observations**: confirmed bars without usable required data for the active script.
- **Last Valid Observation / Freshness / Consecutive Missing Bars**: tracked separately; missing/unsupported data never counted as native.
- **Bar POC (native)**: midpoint of footprint row with maximum total volume.
- **Bar Value Area (native)**: minimal contiguous rows centred on POC reaching `va_percent` of total volume; VAH/VAL are included row bounds.
- **VA Width (ticks)**: `(VAH - VAL) / syminfo.mintick`; `N/A` on zero/invalid width.
- **POC Skew**: normalized to `[-1, +1]` where `VAL = -1`, VA center = `0`, `VAH = +1`; guarded for zero-width/missing values.
- **Prior VA Overlap**: `intersection / union` of current and prior value areas; guarded for disjoint/zero/invalid ranges.
- **POC Migration (bar)**: `(current confirmed native POC - previous confirmed native POC) / syminfo.mintick`, computed before updating stored previous POC. Threshold = `ticksRow * multiplier` (preset). No signal without reference, no missing-data/artificial migration.
- **Acceptance/Rejection (temporal)**: evaluated vs prior available reference VA: `ACCEPTED` inside prior `[VAL, VAH]`, `REJECTED` outside, `INSUFFICIENT DATA` when no prior reference/required data. Missing is never rejection.
- **Acceptance Streak**: consecutive confirmed bars evaluated as `ACCEPTED` against an available prior reference VA.
- **Cumulative anchors (native, best-effort)**: Session/Daily/Weekly/Monthly accumulation from native footprint rows into aligned bins with accumulated/buy/sell volume, delta, POC, VAH, VAL, VA width, POC migration, and imbalance-bin count (descriptive). `N/A` when unavailable or not computable.
- **HTF references**: confirmed prior-period High/Low only (`[1] + lookahead_on`), shown as unsupported when requested timeframe `<=` chart timeframe; not lower-TF intrabar aggregation.

## Pine dashboard labels (catalog mapping)

- **Confirmed bars**: `confirmed_bars`
- **Native observations**: `native_observations`
- **Approx observations**: `approximation_observations`
- **Missing observations**: `missing_observations`
- **Last valid obs (bar)**: `last_valid_observation`
- **Freshness**: `freshness`
- **Consec. missing bars**: `consecutive_missing_bars`
- **VA width (ticks)**: `va_width_ticks`
- **POC skew [-1..1]**: `poc_skew`
- **Prior VA overlap (I/U)**: `prior_va_overlap`
- **Acceptance streak**: `acceptance_streak`
- **POC Δ (ticks)**: `poc_migration`
- **Top rows**: `top_n_rows`

## Explainability: v2 additions

- Native-only bar profile with corrected row/footprint API usage and no geometric fallback
- Cumulative Session/Daily/Weekly/Monthly anchor accumulation from native footprint rows (best-effort within Pine limits)
- Top-N rows with total/buy/sell/delta and native buy/sell imbalance flags
- Corrected `pocSkew` `[-1,+1]`, `priorVaOverlap` (intersection/union), and `vaWidthTicks`
- Temporally coherent acceptance/rejection vs prior reference VA with explicit insufficient-data handling
- Separate confirmed/native/missing observation counters, freshness, and consecutive missing bars
- HTF prior reference support checks and drawable prior reference lines
- Independent historical VA boxes with expiry and autonomous approximation script without `request.footprint()`

## Pine / Python parity

- Shared definitions (where applicable): `bar_poc`, `bar_value_area`, `va_width_ticks`, `poc_skew`, `prior_va_overlap`, `acceptance_rejection`, `acceptance_streak`, `poc_migration`
- Pine-only: `confirmed_bars`, `native_observations`, `missing_observations`, `top_n_rows`, `cumulative_anchors`, `htf_references`
- Python-only: reference profile helpers and documented descriptors where not directly rendered in Pine
- Scope note: Pine native script is the source of truth for native footprint behavior. Python module provides reference/documented calculations and some helper semantics differ from Pine runtime behavior (e.g. simulated/profile helpers, normalized helper ranges, anchor aggregation approach); parity is definition-level where applicable. Approximation script is OHLCV-only and not a volumetric profile. **Static analysis only.**

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `confirmedBars`
- `nativeObservations`
- `approximationObservations`
- `missingObservations`
- `lastValidObservation`
- `consecutiveMissingBars`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `INSUFFICIENT_EVIDENCE`, `UNAVAILABLE`, `APPROXIMATION`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `STATE_CHANGE`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and literal reason code/context. Alerts are confirmed-bar only and do not use `{{...}}` placeholders inside `alert()`. Native script emits native data-state/event codes (e.g. `UNAVAILABLE`, `INSUFFICIENT_EVIDENCE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `STATE_CHANGE`, `OK` as applicable). Approximation script emits approximation-specific codes (e.g. `APPROXIMATION`, `NO_DATA`, `INSUFFICIENT_EVIDENCE`, `STATE_CHANGE`) and must not be mixed with native observations.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.

Sensitivity detail: Conservative/Balanced/Aggressive set bar-POC migration threshold to 3.0× / 1.5× / 0.75× footprint row size (ticks per row), materially different and proportional to row size.

## Usage

1. Open the native Pine file in the TradingView Pine Editor on an eligible Premium/Ultimate plan/feed with footprint support, or use the autonomous approximation script on plans without footprint access.
2. Add it to a chart and read the on-chart dashboard (status/data-quality/validation/metrics/config/limitations).
3. Configure alerts from the documented conditions; treat dynamic `alert()` messages as the detailed payload.
4. For reproducible reference analysis, run the Python module with deterministic fixtures (simulated/labeled helpers, not native footprint capture).

```python
from python.data_processing.generators import generate_bars
from python.research import p04_profile

bars = generate_bars(400, seed=42, regime="mixed")
profiles = p04_profile.multi_anchor_profiles(bars)
```

## Limitations and data provenance

- Native script uses only real footprint data (single `request.footprint`); no geometric POC/VA fallback. Missing/unsupported footprint is shown as unavailable/N/A.
- Autonomous approximation script makes no `request.footprint()` and does not produce true volume profiles or volumetric POC/VAH/VAL; geometric/close-location references are labelled approximations only.
- Cumulative multi-anchor profiles depend on accumulating native rows per confirmed bar and are bounded by Pine memory/object/loop limits; session anchor follows the configured session window and chart/session context.
- HTF references are confirmed prior-period High/Low values only (not full HTF volume profiles) and are unsupported when requested timeframe is <= chart timeframe. `request.security()` is not used as lower-TF intrabar aggregation.
- Independent interpretation of each anchor can differ; this is descriptive context, not a forecast.
- TradingView compilation, chart rendering, runtime/realtime behavior, and alert delivery were **not executed** in this environment; Pine validation is **Static analysis only**.

## Validation label

**Tested with limitations** — Python reference logic can be exercised against deterministic simulated fixtures. Pine sources are checked with static analysis only and cross-referenced to repository/documented definitions. No profitability, accuracy, execution, or future-result guarantee is made.

## Related documentation

- `docs/PRODUCT_CATALOG.md`
- `docs/METRIC_REGISTRY.md`
- `docs/ALERT_REGISTRY.md`
- `docs/TECHNICAL_RESEARCH.md`
- `docs/TESTING_REPORT.md`
- `docs/LIMITATIONS.md`
- `docs/UI_DASHBOARD_STANDARD.md` (if present)
