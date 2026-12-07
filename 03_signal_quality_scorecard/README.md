# 03 — Signal Quality Scorecard

> **Universal-indicator-compatible, closed-trade scorecard with gross/net R metrics, Wilson intervals and explicit simulated lifecycle.**

- Validation: **Tested with limitations**
- Data status: **historical-hypothetical**
- Plan / feed: All plans
- API endpoints: `/api/v1/signals`, `/api/v1/risk`

## Files

- `indicators/03_signal_quality_scorecard/03_signal_quality_scorecard.pine`
- `python/research/p03_scorecard.py`
- `tests/` suites covering this product

## What it does

The Pine pane is an integration companion only. Full cost-aware scorecards are produced by the Python backend. It reads a user-selected `input.source()` plot (custom/external indicator or standard OHLCV) and interprets it as directional signal events according to a configurable mode, then evaluates those events with a simulated, confirmed-bar lifecycle.

## Definitions

- **win_rate**: wins / completed trades, where wins are completed trades with net R > 0
- **wins**: count of completed trades with net R > 0
- **losses**: count of completed trades with net R < 0
- **breakevens**: count of completed trades with net R == 0; breakevens do not increment the loss streak
- **completed_trades**: number of simulated evaluations closed with a valid outcome (stop, target or timeout)
- **signals_received**: count of confirmed-bar directional BUY/SELL signal events received from the interpreted source
- **signals_accepted**: count of received signals that opened a simulated evaluation (no open position and valid ATR)
- **signals_ignored_open**: count of received signals ignored because an evaluation was already open (not counted as missing data)
- **signals_missing_data**: count of received signals not accepted due to missing/unusable data required for evaluation (e.g. invalid ATR or unavailable close) while no evaluation was open
- **open_evaluations**: current number of open simulated evaluations (0 or 1)
- **expectancy_r_gross**: mean gross R per completed trade, before the labelled cost approximation
- **expectancy_r_net**: mean net R per completed trade; equals gross R when costAware is off (no costs included)
- **profit_factor_gross**: gross winning R / gross absolute losing R, classified by gross R sign; undefined when there are no gross losses
- **profit_factor_net**: net winning R / net absolute losing R, classified by net R sign; undefined when there are no net losses
- **payoff_ratio_gross**: mean gross winning R / mean gross absolute losing R; undefined without both gross wins and gross losses
- **payoff_ratio_net**: mean net winning R / mean net absolute losing R; undefined without both net wins and net losses
- **max_consecutive_losses**: longest consecutive run of completed losses (net R < 0); breakevens do not increment the streak
- **wilson95**: Wilson 95% confidence interval for win_rate on completed trades; descriptive, not a forecast
- **rolling_scorecard**: rolling window (last N completed trades) reporting win rate, expectancy gross/net, profit factor gross/net, payoff gross/net and max consecutive losses
- **cost_aware_toggle**: labelled Pine fee/slippage approximation (ticks per side) applied to net metrics only; Python uses modelled costs
- **simulated_lifecycle**: simulated evaluation: ATR/stop/target stored at open on confirmed bars, conservative same-bar stop-first rule, gap-aware exit fill, timeout close; not observed execution
- **open_evaluations_excluded**: registered/open evaluations with no completed trade are excluded from scorecard metrics
- **interpretation_mode**: selected conversion mode for the source plot (Direct Signal, Zero Cross, or Threshold with configured thresholds/signal mode)
- **source_state**: usability state of the selected/interpreted source on the current context (usable, unavailable/na, or invalid configuration)
- **source_compatibility**: compatibility note: reads selectable published plots only; cannot read internal non-exposed variables; generic numeric plots are not automatically BUY/SELL and conversion must respect source semantics

## Pine dashboard labels

- **Data**: `data_status`
- **Validation**: `validation_label`
- **Reason**: `reason_code`
- **Data quality**: `n + missing + ignoredOpen + freshness + open + costAware`
- **Source**: selected `input.source()` plot (public/selectable required)
- **Interpretation**: `interpretation_mode`
- **Source state**: `source_state`
- **Components**: descriptive component summary (wins/losses/breakevens, PF gross/net, loss streak)
- **Signals received**: `signals_received`
- **Signals accepted**: `signals_accepted`
- **Ignored (open pos)**: `signals_ignored_open` (ignored because an evaluation is already open; not missing data)
- **Open evaluations**: `open_evaluations`
- **Completed trades**: `completed_trades`
- **Wins / Losses / BE**: `wins + losses + breakevens`
- **Win rate**: `win_rate`
- **Wilson 95% CI**: `wilson95`
- **Expectancy R (gross)**: `expectancy_r_gross`
- **Expectancy R (net)**: `expectancy_r_net` (equals gross when `costAware` is off)
- **Profit factor G / N**: `profit_factor_gross + profit_factor_net`
- **Payoff ratio G / N**: `payoff_ratio_gross + payoff_ratio_net`
- **Max consec. losses**: `max_consecutive_losses`
- **Rolling n / win**: `rolling_scorecard` window size and rolling win rate
- **Rolling exp G / N**: `rolling_scorecard` expectancy gross/net over the same completed-trades window
- **Rolling PF G / N**: `rolling_scorecard` profit factor gross/net over the same completed-trades window
- **Rolling payoff G/N**: `rolling_scorecard` payoff gross/net and rolling loss streak over the same completed-trades window
- **Freshness**: bars since last completed trade
- **completedTrades / openEvaluations / n/Bars**: lifecycle counters and bars seen
- **State**: descriptive summary state
- **Preset**: display-only confidence gate (no trade gating/selection effect)
- **Cost model**: `cost_aware_toggle` (Pine labelled approximation; off = net equals gross, no costs included)
- **Compatibility**: `source_compatibility`
- **Lifecycle**: `simulated_lifecycle`
- **No guarantee**: descriptive-only disclaimer (n<30 insufficient evidence)
- **Definitions**: header note (gross/net R, W/L/BE by net R, breakevens excluded from loss streak)

## Explainability: v2 additions

- universal source selection via `input.source()` with Direct Signal, Zero Cross and Threshold interpretation modes
- gross and net expectancy, profit factor and payoff ratio with explicit cost-aware labelling
- win/loss/breakeven classification by net R; breakevens excluded from the loss streak
- signal lifecycle counters: received, accepted, ignored-open, open evaluations, completed trades
- simulated lifecycle stores ATR/stop/target at open with conservative same-bar and gap-aware exits
- rolling scorecard with gross/net metrics over the last N completed trades
- display-only preset confidence gate stated explicitly; expectancy shown with and without cost-aware

## Pine / Python parity

- Shared definitions: `win_rate`, `wins`, `losses`, `breakevens`, `completed_trades`, `expectancy_r_gross`, `expectancy_r_net`, `profit_factor_gross`, `profit_factor_net`, `payoff_ratio_gross`, `payoff_ratio_net`, `max_consecutive_losses`, `wilson95`, `rolling_scorecard`
- Pine-only descriptors: `signals_received`, `signals_accepted`, `signals_ignored_open`, `open_evaluations`, `cost_aware_toggle`, `simulated_lifecycle`, `open_evaluations_excluded`, `interpretation_mode`, `source_state`, `source_compatibility`
- Python-only calculations: `backtest engine execution with modelled costs/slippage`, `train/test split`, `calibration report`, `cost-aware R approximation helper per trade`
- Scope note: Pine and Python share documented definitions for gross/net metrics, W/L/BE classification (breakevens do not increment the loss streak), rolling windows and Wilson intervals. Pine uses a labelled tick-based cost approximation and a simulated chart-source lifecycle; Python applies modelled backtest costs and different execution mechanics. Equivalence is verified only where covered by tests; TradingView runtime is not verified (static analysis only).

## Data-quality fields

- `n`
- `missing` (signals not accepted due to missing/unusable data required for evaluation; distinct from ignored-open)
- `ignoredOpen` (signals received but ignored because an evaluation was already open)
- `freshness`
- `completedTrades`
- `openEvaluations`
- `costAware`
- `signalsReceived`
- `signalsAccepted`
- `signalsIgnoredOpen`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `INSUFFICIENT_EVIDENCE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `CONFLICT`, `BLOCKED`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Changes only the displayed confidence gate (0.80 / 0.65 / 0.50). The gate is display-only and does not alter signal selection or trade acceptance.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Select a published/selectable source plot and choose the interpretation mode that matches its semantics (Direct Signal, Zero Cross, or Threshold).
3. Add it to a chart and read the on-chart status table (source, interpretation, source state, counters, metrics).
4. Configure alerts from the documented alert conditions and reason codes.
5. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p03_scorecard
store = p03_scorecard.SignalStore()
store.register_many(signals)
card = p03_scorecard.build_scorecard(bars, store)
```

## Limitations and data provenance

- Universal compatibility is limited to published/selectable plots exposed via `input.source()` (custom indicators, external indicators, or standard OHLCV); P03 cannot read internal non-exposed variables.
- A generic numeric plot is not automatically a BUY/SELL signal. Interpretation modes convert values/crosses according to configured semantics and must match the source's meaning; no signals are invented when the source is `na`.
- Direct Signal expects `+1 = BUY`, `-1 = SELL`, `0 = NONE` (edge-triggered). Zero Cross uses upward/downward crosses of zero. Threshold mode requires valid thresholds and uses the configured threshold signal generation mode.
- Some indicators may require an external adapter or a dedicated plot to produce a source compatible with the selected interpretation mode.
- Simulated lifecycle only: ATR, stop and target are stored at open; exits use a conservative same-bar stop-first rule and gap-aware fills, but real fills/slippage/gaps can differ.
- Pine cost-aware is a labelled fee/slippage tick approximation, not the Python cost model; when costAware is off, net metrics equal gross metrics and include no costs.
- Open evaluations are excluded from completed-trade metrics; n < 30 is labelled insufficient evidence.
- Preset confidence gate is display-only and does not alter signal selection.
- Static analysis only for Pine; no TradingView compilation, chart rendering, realtime or alert delivery verified.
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
