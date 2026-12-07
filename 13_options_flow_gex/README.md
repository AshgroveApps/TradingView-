# 13 — Options Flow / GEX Intelligence

> **PCR, estimated GEX and high-OI strikes from manually supplied placeholder inputs.**

- Validation: **Tested with limitations**
- Data status: **manual-only**
- Source: **manual placeholders only; no automatic source architecture in V6**
- Plan / feed: All plans; external data required
- API endpoints: `/api/v1/options`, `/api/v1/events?kind=options`

## Files

- `indicators/13_options_flow_gex/13_options_flow_gex.pine`
- `python/research/p13_options.py`
- `tests/` suites covering this product

## What it does

Pine cannot read options chains. Set the external inputs from /api/v1/options or a webhook and keep the data-status input truthful.

## Definitions

- **PCR_volume**: sum(put volume) / sum(call volume)
- **PCR_OI**: sum(put open interest) / sum(call open interest)
- **GEX_estimate**: sum(dealer_gamma_estimate * OI * multiplier * spot^2)
- **max_pain**: external max-pain strike supplied as a placeholder; zero means off
- **pcr_regime**: joint PCR regime DEFENSIVE/SUPPORTIVE/MIXED from PCR volume and PCR OI classification plus GEX sign; GEX zero is unavailable and missing PCR/GEX lead to MIXED without inventing a regime
- **evidence**: n of supplied snapshots; n < 30 is insufficient evidence
- **call_wall**: strike with the largest supplied call open interest
- **put_wall**: strike with the largest supplied put open interest
- **gex_flip**: spot level where supplied dealer gamma changes sign
- **iv_rank**: percentile rank of supplied IV within its declared range
- **unusual_activity**: flag for supplied volume/open-interest ratios above the configured threshold
- **freshness**: manual age supplied via the `lastUpdateMinutesAgo` input, in minutes
- **max_pain_distance**: absolute distance from spot to the supplied max-pain strike divided by spot
- **pcr_conflict**: flag when PCR volume and PCR open-interest regimes disagree

## Pine dashboard labels

- **Call wall**: `call_wall`
- **Put wall**: `put_wall`
- **GEX flip**: `gex_flip`
- **IV rank**: `iv_rank`
- **Unusual activity**: `unusual_activity`
- **Freshness**: `freshness`
- **Max-pain distance**: `max_pain_distance`
- **PCR conflict**: `pcr_conflict`

## Explainability: v2 additions

- call/put walls and GEX flip
- IV rank and unusual activity
- freshness and max-pain distance
- PCR conflict flag

## Pine / Python parity

- Shared definitions: `PCR_volume`, `PCR_OI`, `GEX_estimate`, `max_pain`, `pcr_regime`
- Pine-only descriptors: `call_wall`, `put_wall`, `gex_flip`, `iv_rank`, `freshness`
- Python-only calculations: `provider validation`, `chain completeness tests`, `calibration note`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `snapshotAge`
- `chainCompleteness`
- `provider`

## Alert reason codes

- Literal codes: `OK`, `STALE`, `INSUFFICIENT_EVIDENCE`, `UNAVAILABLE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `STATE_CHANGE`, `CONFLICT`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Only changes PCR interpretation thresholds.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p13_options
result = p13_options.analyze(chain, spot=100.0)
```

## Limitations and data provenance

- GEX is an estimate, never observed dealer positioning.
- No free real-time full options chain is assumed available.
- Mock provider is active until a live adapter and credentials are supplied.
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
