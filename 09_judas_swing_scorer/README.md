# 09 — Judas Swing / Power of Three Scorer

> **Objective sweep, displacement and reversal-confirmation scoring.**

- Validation: **Verified**
- Data status: **synthetic-fixtures**
- Plan / feed: All plans
- API endpoints: none

## Files

- `indicators/09_judas_swing_scorer/09_judas_swing_scorer.pine`
- `python/research/p09_judas.py`
- `tests/` suites covering this product

## What it does

The score measures sweep, displacement and confirmation. Any 'manipulation' narrative is a discretionary interpretation.

## Definitions

- **sweep**: high > prior high + tick and close back inside, or symmetric low event
- **displacement**: bar range >= k * ATR and body >= 0.6 * range
- **objective_score**: 30 base + 40 displacement + 30 next-bar reversal confirmation
- **reversal_confirmation**: next-bar close beyond the sweep bar extreme
- **occurrence_rate**: sweeps / confirmed bars, descriptive only
- **bull_score**: 0-100 descriptive bullish pattern score from sweep, displacement and confirmation components
- **bear_score**: 0-100 descriptive bearish pattern score from symmetric components
- **sweep_quality**: descriptor combining ATR distance, wick/body ratio and equal high/low count
- **follow_through_1**: next-bar confirmation of the sweep direction
- **follow_through_3**: three-bar confirmation of the sweep direction
- **follow_through_5**: five-bar confirmation of the sweep direction
- **failure_flag**: flag set when later closes invalidate the sweep direction
- **component_table**: 30/40/30 contribution table for sweep, displacement and confirmation

## Pine dashboard labels

- **Sweep quality**: `sweep_quality`
- **ATR distance**: `sweep_quality`
- **Wick / body**: `sweep_quality`
- **Equal H / L count**: `sweep_quality`
- **Bull score**: `bull_score`
- **Bear score**: `bear_score`
- **Follow-through +1**: `follow_through_1`
- **Follow-through +3**: `follow_through_3`
- **Follow-through +5**: `follow_through_5`
- **Failure flag**: `failure_flag`
- **Components**: `component_table`

## Explainability: v2 additions

- separate bull/bear scores
- sweep quality descriptor
- +1/+3/+5 follow-through and failure flag
- 30/40/30 component table

## Pine / Python parity

- Shared definitions: `sweep`, `displacement`, `objective_score`, `reversal_confirmation`
- Pine-only descriptors: `bull_score`, `bear_score`, `sweep_quality`, `failure_flag`, `component_table`
- Python-only calculations: `pattern-frequency tests`, `label calibration`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `priorHighLowAvailable`
- `atr`
- `followThroughBars`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `CONFLICT`, `BLOCKED`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Only changes the minimum score gate: Conservative 80, Balanced 70, Aggressive 60.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p09_judas
result = p09_judas.score_patterns(bars)
signals = p09_judas.build_signals(bars)
```

## Limitations and data provenance

- Narrative intent is explicitly discretionary and is not evidence.
- Occurrence rate is descriptive only.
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
