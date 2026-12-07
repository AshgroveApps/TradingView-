# 14 — Funding / OI / Liquidations Heatmap

> **Normalized crypto derivative events with dedupe and explicit gaps.**

- Validation: **Tested with limitations**
- Data status: **simulated-by-default**
- Plan / feed: All plans; external data required
- API endpoints: `/api/v1/derivatives`, `/api/v1/events?kind=derivatives`

## Files

- `indicators/14_funding_oi_liquidations/14_funding_oi_liquidations.pine`
- `python/research/p14_derivatives.py`
- `tests/` suites covering this product

## What it does

Pine cannot read exchange funding/OI/liquidations. Missing liquidation data must remain UNAVAILABLE, not zero.

## Definitions

- **OI_change**: current OI - previous OI for the same exchange/symbol
- **funding_regime**: crowded_longs / crowded_shorts / balanced by mean funding sign and threshold
- **liquidation_cluster**: sum of reported notional by symbol and date; unavailable when source omits it
- **funding_rate**: placeholder periodic funding rate supplied by the user or provider
- **gap_rule**: missing liquidation notional is UNAVAILABLE, never zero
- **evidence**: n of supplied snapshots; n < 30 is insufficient evidence
- **funding_annualized**: periodic funding rate scaled by the declared funding interval
- **oi_notional_usd**: open interest multiplied by price and contract multiplier in USD
- **funding_oi_quadrant**: descriptive quadrant from funding sign and OI change direction
- **liquidation_heatmap**: price/time bins of reported liquidation notional
- **last_update_age**: age of the newest supplied derivative snapshot
- **dedupe_count**: number of duplicate events removed by the source/symbol/event_id key
- **liquidation_imbalance_ratio**: long liquidation notional divided by short liquidation notional
- **cross_exchange_basis**: difference in mark or funding between two supplied exchanges
- **funding_interval**: declared funding interval in hours used to annualize the periodic funding rate

## Pine dashboard labels

- **Annualized funding**: `funding_annualized`
- **Funding interval**: `funding_interval`
- **OI notional USD**: `oi_notional_usd`
- **Funding/OI quadrant**: `funding_oi_quadrant`
- **Liquidation heatmap**: `liquidation_heatmap`
- **Liq imbalance ratio**: `liquidation_imbalance_ratio`
- **Last update age**: `last_update_age`
- **Dedupe count**: `dedupe_count`
- **Cross-exchange basis**: `cross_exchange_basis`

## Explainability: v2 additions

- annualized funding and OI notional
- funding/OI quadrant and liquidation heatmap
- last-update age and dedupe count
- liquidation imbalance and cross-exchange basis

## Pine / Python parity

- Shared definitions: `OI_change`, `funding_regime`, `liquidation_cluster`, `funding_rate`, `gap_rule`
- Pine-only descriptors: `funding_annualized`, `oi_notional_usd`, `funding_oi_quadrant`, `last_update_age`, `dedupe_count`
- Python-only calculations: `dedupe audit`, `cross-exchange basis validation`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `lastUpdateAge`
- `dedupeCount`
- `notionalAvailable`

## Alert reason codes

- Literal codes: `OK`, `STALE`, `INSUFFICIENT_EVIDENCE`, `UNAVAILABLE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `STATE_CHANGE`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Only changes the funding crowding threshold.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p14_derivatives
result = p14_derivatives.heatmap(events)
```

## Limitations and data provenance

- Missing liquidations are reported as unavailable, never zero.
- Event dedupe key is (source, symbol, event_id).
- Public endpoints have rate limits and vary by exchange.
- simulated by default · no credentials required for mocks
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
