# 01 — Delta Divergence + Absorption Engine

> **Detects price/delta divergence and absorption at bar extremes.**

- Validation: **Tested with limitations**
- Data status: **native-or-approximation**
- Plan / feed: Premium/Ultimate for native footprint; approximation otherwise
- API endpoints: `/api/v1/signals`

## Files

- `indicators/01_delta_divergence_absorption/01_delta_divergence_absorption.pine`
- `indicators/01_delta_divergence_absorption/01_delta_divergence_strategy.pine`
- `indicators/01_delta_divergence_absorption/01_delta_divergence_absorption_approximation.pine`
- `indicators/01_delta_divergence_absorption/01_delta_divergence_strategy_approximation.pine`
- `python/research/p01_delta.py`
- `tests/` suites covering this product

## What it does

Native footprint values appear only when TradingView supplies them. Otherwise the dashboard states APPROXIMATION (volume) and the fallback uses close location.

## Definitions

- **delta**: buy_volume - sell_volume on a confirmed bar; na instead of zero when either input is missing
- **cumulative_delta**: running sum of valid delta on confirmed bars only
- **score_normalization**: score = raw / 110 * 100, clamped to 0-100; raw caps are 30 + 30 + 20 + 20 + 10 = 110; gates 68.2 / 59.1 / 50 preserve the old 75 / 65 / 55 sensitivity
- **absorption_score**: descriptive 0-100 heuristic; raw = shared volume cap 30 + directional wick cap 30 + directional delta cap 20 + directional row-imbalance cap 20 + directional alignment cap 10
- **bull_bear_scores**: bullScore and bearScore are computed separately; each uses only the wick, delta and imbalance rows aligned with its direction; an opposite wick or opposite delta contributes 0 to that score; neither is a probability
- **delta_efficiency**: clamp(abs(delta) / max(volume, 1), 0, 1), a bounded descriptive descriptor; n/a when delta or volume is missing
- **volume_component**: shared, direction-agnostic volume-spike contribution, raw maximum 30 points
- **wick_component**: directional rejection-wick contribution: lower wick for bullScore, upper wick for bearScore, raw maximum 30 points
- **delta_component**: directional delta contribution: deltaEff * 400 capped at 20 raw points, applied only when the delta sign matches the evaluated direction
- **row_imbalance_component**: native buy-imbalance rows for bullScore and sell-imbalance rows for bearScore, raw maximum 20 points; reported n/a and contributes 0 in close-location approximation
- **alignment_component**: raw 10 points when delta sign and rejection wick agree with the evaluated direction, else 0
- **divergence_valid_window**: price extreme compared with strictly prior confirmed bars whose volume and delta are both valid; delta extreme uses the same valid window; no nz() substitution and no future pivot
- **evidence_ready**: confirmed bar with valid volume, valid delta, 50-bar volume average, complete lookback and at least minValidObs valid observations
- **poc_midpoint**: POC is the midpoint of up_price() and down_price() of the highest-volume row; VAH/VAL use the value-area row upper/lower bounds; na is shown as n/a
- **order_lifecycle**: signal -> strategy.entry -> fill on next tick -> position observed -> stop/limit and time-stop from the actual open -> close/reversal; entryBar is never set at signal time
- **follow_through**: descriptive next-bar direction after a signal; not a forecast or execution result
- **approximation_guard**: native bar data wins; the close-location bar fallback is used only when the request exists but this bar lacks native data; native-required mode reports UNAVAILABLE; the autonomous approximation variants make no native request
- **strategy_risk_inputs**: signal-bar close is the single documented reference for ATR stop and target; time-stop counts from the reported position open; costs are broker-emulator parameters

## Pine dashboard labels

- **deltaEff**: `delta_efficiency`
- **Components bull**: `volume_component + wick_component + delta_component + row_imbalance_component + alignment_component`
- **Components bear**: `volume_component + wick_component + delta_component + row_imbalance_component + alignment_component`
- **Evidence ready**: `evidence_ready`
- **Score used**: `bull_bear_scores`
- **POC / VAH / VAL**: `poc_midpoint`
- **Follow-through**: `follow_through`
- **allowApproximation**: `approximation_guard`
- **Entry basis**: `order_lifecycle`
- **Risk controls**: `strategy_risk_inputs`

## Explainability: v2 additions

- normalized 0-100 score with converted preset gates
- separate bullScore and bearScore with directional wick/delta/imbalance/alignment
- explicit evidenceReady gate with 50-bar average, lookback and valid-observation guards
- valid-observation divergence window with no nz() substitution
- POC midpoint and na-aware VAH/VAL handling
- documented order lifecycle with actual-open entryBar and time-stop
- autonomous native-free approximation variants for indicator and strategy
- descriptive next-bar follow-through and n/a rendering for absent values

## Pine / Python parity

- Shared definitions: `delta`, `cumulative_delta`, `score_normalization`, `absorption_score`, `bull_bear_scores`, `delta_efficiency`, `divergence_valid_window`, `evidence_ready`
- Pine-only descriptors: `approximation_guard`, `follow_through`, `row_imbalance_component`, `poc_midpoint`, `order_lifecycle`
- Python-only calculations: `synthetic footprint row generator (never labelled native)`, `deterministic order-lifecycle reference model`, `backtested trade outcomes`, `cost-aware scorecard`, `walk-forward splits`
- Scope note: Pine and Python share the score formula, normalization, directional components, bounded deltaEff, valid-window divergence and evidence guards. Python simulates clearly labelled synthetic rows and never claims native bid/ask; Pine-only descriptors are not promoted to statistics. Static analysis only: no TradingView compilation is verified.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `footprintNative`
- `volume`
- `allowApproximation`
- `evidenceReady`
- `avgVolumeReady`
- `lookbackReady`
- `validObservations`

## Alert reason codes

- Literal codes: `OK`, `INSUFFICIENT_EVIDENCE`, `MISSING_DATA`, `UNAVAILABLE`, `APPROXIMATION`, `SIGNAL_BULL`, `SIGNAL_BEAR`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Changes only the normalized absorption-score gate: Conservative 68.2, Balanced 59.1, Aggressive 50 (old 75/65/55 on the clipped raw score).

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p01_delta
result = p01_delta.analyze(bars)
signals = p01_delta.build_signals(bars)
```

## Limitations and data provenance

- Native footprint requires an eligible TradingView plan; the labelled bar fallback is not guaranteed on plans without the request.
- The fallback allocates total volume by close location; it is not bid/ask data and never supplies row imbalance.
- Scores are descriptive heuristics, not calibrated probabilities, fill predictions or profitability claims.
- ATR stop/target distances are measured from the signal-bar close, not from the actual fill price.
- Commission and slippage are simplified broker-emulator parameters, not a complete live execution model.
- Pine sources are static-analysed only; TradingView compilation, chart tests, realtime and alert delivery are NOT VERIFIED.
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
