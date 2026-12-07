# 08 — Bid/Ask Spread Microstructure

> **Native 1T spread statistics with explicit availability guard.**

- Validation: **Tested with limitations**
- Data status: **native-1t-or-unavailable**
- Plan / feed: 1-minute chart with a feed supplying bid/ask
- API endpoints: none

## Files

- `indicators/08_bid_ask_microstructure/08_bid_ask_microstructure.pine`
- `python/research/p08_microstructure.py`
- `tests/` suites covering this product

## What it does

Switch to a 1-minute chart with a feed that supplies bid/ask. If either value is na, the dashboard says UNAVAILABLE and plots nothing.

## Definitions

- **spread**: ask - bid
- **z_score**: (spread - rolling mean) / rolling stdev
- **market_quality**: STRESSED on expansion, LIQUID on contraction, NORMAL otherwise, UNAVAILABLE without data
- **mean_spread**: rolling SMA of native spread over the lookback
- **spread_stdev**: rolling standard deviation of native spread over the lookback
- **median_spread**: median of native bid/ask spreads over the lookback
- **p90_spread**: 90th percentile of native bid/ask spreads over the lookback
- **spread_ticks**: native spread divided by syminfo.mintick
- **relative_spread**: native spread divided by the native quote midpoint
- **spread_velocity**: change in median spread over the configured velocity window
- **missing_quotes**: count of bars where bid or ask is unavailable
- **stale_bars**: count of bars where native quotes did not refresh
- **stressed_streak**: consecutive bars classified as STRESSED
- **session_bucket**: labelled session bucket used to group spread statistics

## Pine dashboard labels

- **Spread ticks**: `spread_ticks`
- **Relative spread (bps)**: `relative_spread`
- **Median spread**: `median_spread`
- **p90 spread**: `p90_spread`
- **Spread velocity**: `spread_velocity`
- **Missing quotes**: `missing_quotes`
- **Stale bars**: `stale_bars`
- **Stressed streak**: `stressed_streak`
- **Session bucket**: `session_bucket`

## Explainability: v2 additions

- median, p90 and tick-normalized spread
- relative spread and spread velocity
- missing quotes, stale bars and session bucket
- strict UNAVAILABLE guard with no estimate

## Pine / Python parity

- Shared definitions: `spread`, `z_score`, `market_quality`, `mean_spread`, `spread_stdev`
- Pine-only descriptors: `spread_ticks`, `relative_spread`, `spread_velocity`, `missing_quotes`, `stale_bars`
- Python-only calculations: `quote-fixture validation`, `session-bucket aggregation`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `bid`
- `ask`
- `quoteStale`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `UNAVAILABLE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `BLOCKED`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Conservative raises the expansion multiple by 25%; Aggressive lowers it by 15%.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p08_microstructure
stats = p08_microstructure.spread_stats(quotes, timeframe='1T')
quality = p08_microstructure.market_quality(stats)
```

## Limitations and data provenance

- No spread is estimated when bid/ask are na.
- Pine cannot access full order-book depth or tick-by-tick event streams.
- Simulated quote fixtures are labelled and are not exchange quotes.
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
