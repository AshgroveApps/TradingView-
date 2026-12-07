# 06 — Unfinished Auction / Imbalance Cluster

> **Stacked and diagonal footprint imbalances with unfinished-zone detection.**

- Validation: **Tested with limitations**
- Data status: **native-only**
- Plan / feed: Premium/Ultimate required
- API endpoints: none

## Files

- `indicators/06_unfinished_auction_imbalance/06_unfinished_auction_imbalance.pine`
- `python/research/p06_imbalance.py`
- `tests/` suites covering this product

## What it does

This product deliberately has no volume fallback: without native footprint data it displays UNAVAILABLE.

## Definitions

- **stacked_imbalance**: N consecutive rows with the same native imbalance flag
- **diagonal_imbalance**: adjacent buy/sell or sell/buy imbalance rows
- **unfinished_auction**: cluster traded through but bar closed back inside the zone
- **buy_sell_stacks**: counts of consecutive native imbalance rows by side
- **diagonal_flips**: count of adjacent buy/sell or sell/buy imbalance flag changes
- **cluster_present**: at least one stack or diagonal flag on the bar
- **cluster_zone**: high/low price span of the qualifying imbalance rows
- **cluster_lifecycle**: NEW, OPEN, MITIGATED or EXPIRED state of a tracked imbalance cluster
- **zone_age_bars**: confirmed bars elapsed since a cluster zone was created
- **zone_distance_atr**: distance from close to the nearest cluster zone boundary divided by ATR
- **volume_weighted_stack_score**: stack score weighted by native footprint row volume
- **transition_matrix**: counts of buy-to-buy, buy-to-sell, sell-to-buy and sell-to-sell native imbalance transitions
- **mitigation_alert**: dynamic alert emitted when a tracked zone changes to MITIGATED

## Pine dashboard labels

- **Lifecycle**: `cluster_lifecycle`
- **Cluster age**: `zone_age_bars`
- **Zone distance**: `zone_distance_atr`
- **Stack score**: `volume_weighted_stack_score`
- **Transition matrix**: `transition_matrix`
- **Mitigated / expired**: `mitigation_alert`

## Explainability: v2 additions

- cluster lifecycle and zone age
- volume-weighted stack score
- buy/sell transition matrix
- zone distance and mitigation alert

## Pine / Python parity

- Shared definitions: `stacked_imbalance`, `diagonal_imbalance`, `unfinished_auction`, `cluster_zone`
- Pine-only descriptors: `cluster_lifecycle`, `zone_age_bars`, `transition_matrix`, `mitigation_alert`
- Python-only calculations: `native-row validation tests`, `lifecycle statistics`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `footprintNative`
- `rowsAvailable`
- `zoneAge`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `UNAVAILABLE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `MITIGATED`, `EXPIRED`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Conservative raises minimum stacked rows to 3; others use the input value (2).

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p06_imbalance
result = p06_imbalance.analyze(bars)
signals = p06_imbalance.build_signals(bars)
```

## Limitations and data provenance

- No volume approximation is offered; the dashboard shows UNAVAILABLE without native data.
- Imbalance flags depend on the user's imbalance_percent input.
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
