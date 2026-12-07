# 12 — Cross-Symbol Relative Strength Matrix

> **Fixed-universe RS with correlation matrix in Python.**

- Validation: **Verified**
- Data status: **synthetic-fixtures**
- Plan / feed: All plans; ≤ 8 Pine requests
- API endpoints: none

## Files

- `indicators/12_relative_strength_matrix/12_relative_strength_matrix.pine`
- `python/research/p12_rs.py`
- `tests/` suites covering this product

## What it does

The Pine edition uses a fixed universe of up to eight symbols and one benchmark request per symbol.

## Definitions

- **relative_strength**: chart symbol cumulative return minus the mean cumulative return of the fixed universe over the lookback
- **correlation**: Pearson correlation of aligned per-period returns
- **own_return**: chart symbol cumulative return over the lookback
- **universe_best_worst**: maximum and minimum cumulative return of the fixed universe
- **rank**: descriptive label from STRONGEST/WEAKEST/ABOVE AVG/BELOW AVG/INLINE using the preset threshold
- **preset_threshold**: absolute RS difference for ABOVE/BELOW labels: 0.05 / 0.02 / 0.01
- **rank_persistence**: consecutive bars with the same descriptive RS rank
- **rs_momentum**: change in relative strength over the short momentum window
- **rs_volatility**: standard deviation of the relative-strength series
- **rs_zscore**: relative strength minus its mean divided by its standard deviation
- **valid_universe**: count of universe symbols with aligned, usable data
- **optional_benchmark**: optional user symbol replacing the eighth fixed slot
- **correlation_matrix**: Pearson correlation matrix of aligned returns, Python/UI only

## Pine dashboard labels

- **Rank persistence**: `rank_persistence`
- **RS momentum**: `rs_momentum`
- **RS volatility**: `rs_volatility`
- **RS z-score**: `rs_zscore`
- **validUniverse**: `valid_universe`
- **Slot 8 source**: `optional_benchmark`

## Explainability: v2 additions

- rank persistence and RS momentum
- RS volatility and z-score
- valid universe count
- optional benchmark replacing slot 8

## Pine / Python parity

- Shared definitions: `relative_strength`, `own_return`, `universe_best_worst`, `rank`
- Pine-only descriptors: `rank_persistence`, `rs_momentum`, `rs_volatility`, `rs_zscore`, `valid_universe`
- Python-only calculations: `correlation_matrix`, `unlimited universe`, `aligned-return audit`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `validUniverse`
- `benchmarkAvailable`
- `alignedBars`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `UNAVAILABLE`, `SIGNAL_BULL`, `SIGNAL_BEAR`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Only changes the 'above/below average' threshold: 0.05 / 0.02 / 0.01.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p12_rs
matrix = p12_rs.relative_strength_matrix({'AAA': bars_a, 'BBB': bars_b})
```

## Limitations and data provenance

- Price returns only; no dividends or total-return adjustment.
- Pine universe is capped at 8 symbols to respect request limits.
- Pine rank n is therefore always below 30 and is labelled insufficient evidence.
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
