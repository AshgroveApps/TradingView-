# 05 — Pine Screener Confluence Ranker

> **Weighted 0-100 confluence score for screener columns and Python universes.**

- Validation: **Verified**
- Data status: **synthetic-fixtures**
- Plan / feed: All plans; Python for large universes
- API endpoints: none

## Files

- `indicators/05_pine_screener_confluence_ranker/05_pine_screener_confluence_ranker.pine`
- `python/research/p05_ranker.py`
- `tests/` suites covering this product

## What it does

Use the Pine script as screener columns. Use the Python ranker for universes larger than the documented request limits.

## Definitions

- **score**: 100 * weighted mean of eight 0/1 components, clipped to [0, 100]
- **request_count**: one request.security() per benchmark; 8-component Python universe has no platform limit
- **bearish_mirror**: 100 - bullish confluence score
- **component_contributions**: textual list of the eight 0/1 components and their weights
- **valid_components**: count of components with usable inputs in the current bar
- **data_gap**: flag set when one or more component inputs are missing
- **rank_streak**: consecutive bars with the same descriptive rank state

## Pine dashboard labels

- **Components**: `component_contributions`
- **validComponents**: `valid_components`
- **dataGap**: `data_gap`
- **rankStreak**: `rank_streak`

## Explainability: v2 additions

- component contribution string
- valid component count and data-gap flag
- rank streak

## Pine / Python parity

- Shared definitions: `score`, `bearish_mirror`
- Pine-only descriptors: `component_contributions`, `valid_components`, `data_gap`, `rank_streak`
- Python-only calculations: `large-universe ranking`, `unlimited symbol sets`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `validComponents`
- `dataGap`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `CONFLICT`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Only scales the displayed score by 0.8 / 1.0 / 1.2; component weights are unchanged.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p05_ranker
rows = p05_ranker.rank_universe({'SYM1': bars_a, 'SYM2': bars_b})
```

## Limitations and data provenance

- A Pine script cannot scan an arbitrary unlimited universe.
- The score is a ranking convenience, not a predictive model.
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
