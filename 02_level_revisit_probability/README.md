# 02 — Level Revisit Probability Engine

> **First-touch frequencies for prior-day/week/month and swing levels.**

- Validation: **Tested with limitations**
- Data status: **historical-hypothetical**
- Plan / feed: All plans (HTF requests used with [1] offsets)
- API endpoints: `/api/v1/signals`

## Files

- `indicators/02_level_revisit_probability/02_level_revisit_probability.pine`
- `python/research/p02_revisit.py`
- `tests/` suites covering this product

## What it does

The Pine pane shows cumulative historical first-touch frequencies. The Python module enforces horizon censoring and reports Wilson intervals.

## Definitions

- **revisit**: first later bar whose high >= level and low <= level within the horizon
- **censored**: no touch before the horizon or end of data; kept in the denominator
- **probability**: revisits / observations, shown with Wilson 95% CI and n
- **atr_distance**: |close - level| / ATR at anchor
- **horizon**: maximum bars after an anchor counted as an observation; later touches are censored
- **level_counters**: separate first-touch counters for PDH, PDL, PWH, PWL, PMH, PML and custom levels
- **mean_lag**: mean number of bars from an anchor to its first touch among uncensored observations
- **level_strength**: descriptive strength from observed touches and recency; not a probability forecast
- **wilson_lower_bound**: lower bound of the Wilson 95% interval used to rank level classes
- **level_rank**: descriptive ordering of level classes by Wilson lower bound with n displayed

## Pine dashboard labels

- **Per-level counters**: `level_counters`
- **meanLag**: `mean_lag`
- **levelStrength**: `level_strength`
- **Wilson LB rank**: `wilson_lower_bound`

## Explainability: v2 additions

- per-level counters for seven level classes
- mean lag to first touch
- descriptive level strength
- Wilson lower-bound ranking

## Pine / Python parity

- Shared definitions: `revisit`, `censored`, `probability`, `atr_distance`
- Pine-only descriptors: `level_counters`, `mean_lag`, `level_strength`
- Python-only calculations: `Wilson interval arithmetic`, `train/test separation`, `large level universes`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `anchors`
- `censored`
- `meanLag`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `STATE_CHANGE`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Changes only the ATR proximity alert threshold: 0.15 / 0.25 / 0.50.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p02_revisit
levels = p02_revisit.identify_levels(bars)
outcomes = p02_revisit.compute_outcomes(bars, levels)
summary = p02_revisit.probability_summary(outcomes)
```

## Limitations and data provenance

- Frequency is descriptive, not a forecast.
- n < 30 is labelled insufficient evidence.
- Nested/overlapping levels are not independent observations.
- TradingView compilation was not executed in this environment; Pine validation is **Static analysis only**.

## Validation label

**Tested with limitations** — Python logic executed against deterministic simulated fixtures. Pine source checked with static analysis and cross-referenced to official documentation. No profitability, accuracy or execution guarantee is made.

## Related documentation

- `docs/PRODUCT_CATALOG.md`
- `docs/METRIC_REGISTRY.md`
- `docs/ALERT_REGISTRY.md`
- `docs/TECHNICAL_RESEARCH.md`
- `docs/TESTING_REPORT.md`
- `docs/LIMITATIONS.md`
