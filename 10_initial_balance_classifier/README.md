# 10 — Initial Balance Regime Classifier

> **Daily regime labels computed at the next session start from completed data.**

- Validation: **Verified**
- Data status: **synthetic-fixtures**
- Plan / feed: All plans
- API endpoints: none

## Files

- `indicators/10_initial_balance_classifier/10_initial_balance_classifier.pine`
- `python/research/p10_initial_balance.py`
- `tests/` suites covering this product

## What it does

Classification is performed at the next session start from the completed session; no intrabar future data is used.

## Definitions

- **initial_balance**: high/low of the first ib_minutes of the session
- **TREND_UP/DOWN**: close beyond IB by >= extension_multiple * IB width
- **EXPANSION**: session range >= expansion_multiple * IB width but close inside IB
- **frequency**: count / classified days
- **RANGE**: no TREND_UP, TREND_DOWN or EXPANSION label; assigned at the next session start
- **ib_width_atr**: initial-balance width divided by ATR(14)
- **transition_matrix**: counts from previous-day regime to current-day regime
- **time_to_break**: bars from the end of IB to the first close beyond the IB boundary
- **max_excursion**: largest favorable and adverse excursion from the IB boundary after classification
- **gap_vs_prior_close**: session open minus confirmed prior session close
- **volume_confirmation**: breakout volume divided by the mean volume during IB
- **second_ib_session**: optional second IB window with its own high and low
- **rolling_frequencies**: rolling counts of each regime divided by classified days with n displayed

## Pine dashboard labels

- **Transition matrix**: `transition_matrix`
- **Rolling frequencies**: `rolling_frequencies`
- **Time-to-break**: `time_to_break`
- **Max excursion**: `max_excursion`
- **Gap vs prior close**: `gap_vs_prior_close`
- **Volume confirmation**: `volume_confirmation`
- **Second IB**: `second_ib_session`

## Explainability: v2 additions

- regime transition matrix
- time-to-break and max excursion
- gap and volume confirmation
- optional second IB session

## Pine / Python parity

- Shared definitions: `initial_balance`, `TREND_UP/DOWN`, `EXPANSION`, `RANGE`, `ib_width_atr`
- Pine-only descriptors: `transition_matrix`, `time_to_break`, `max_excursion`, `second_ib_session`
- Python-only calculations: `classified-day statistics`, `volume confirmation tests`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `sessionComplete`
- `ibMinutes`
- `volumeData`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `STATE_CHANGE`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Only scales the extension threshold by 1.25 / 1.0 / 0.8.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p10_initial_balance
from python.common import SESSIONS
result = p10_initial_balance.classify(bars, SESSIONS[1])
```

## Limitations and data provenance

- Labels are assigned at the next session start to avoid lookahead.
- n < 30 days is flagged as insufficient evidence.
- TradingView compilation was not executed in this environment; Pine validation is **Static analysis only**.

## Validation label

**Verified** — Python logic executed against deterministic simulated fixtures. Pine source checked with static analysis and cross-referenced to official documentation. No profitability, accuracy or execution guarantee is made.

## Related documentation

- `docs/PRODUCT_CATALOG.md`
- `docs/METRIC_REGISTRY.md`
- `docs/ALERT_REGISTRY.md`
- `docs/TECHNICAL_RESEARCH.md`
- `docs/TESTING_REPORT.md`
- `docs/LIMITATIONS.md`
