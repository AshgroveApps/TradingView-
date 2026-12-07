# 07 — Volatility-Adaptive Session Zones

> **ATR-scaled session zones with expansion/contraction states.**

- Validation: **Verified**
- Data status: **synthetic-fixtures**
- Plan / feed: All plans
- API endpoints: none

## Files

- `indicators/07_volatility_adaptive_session_zones/07_volatility_adaptive_session_zones.pine`
- `python/research/p07_sessions.py`
- `tests/` suites covering this product

## What it does

Sessions are UTC by default. Change the session inputs if your exchange uses DST-sensitive local hours.

## Definitions

- **zone_width**: k * ATR, where k depends on the ATR regime
- **expansion**: session range > 2 * zone width
- **contraction**: session range < zone width
- **atr_regime**: HIGH/LOW/NORMAL from ATR(14) versus its SMA(100)
- **zone_multiplier_k**: ATR multiple selected by regime and scaled by the preset
- **session_range**: confirmed session high minus low
- **upper_lower_zone**: session midpoint +/- zone_width
- **atr_percentile**: percentile rank of current ATR within the configured lookback
- **timezone_label**: display-only timezone label with an explicit DST caveat
- **prior_session_high**: confirmed prior session high read with a [1] offset
- **prior_session_low**: confirmed prior session low read with a [1] offset
- **prior_session_close**: confirmed prior session close read with a [1] offset
- **session_gap**: current session open minus confirmed prior session close
- **zone_persistence**: consecutive confirmed bars whose close remains inside the active zone
- **london_ny_overlap**: flag for the configured London/New York overlap window
- **zone_box**: zone box with an explicit bar-count expiry
- **follow_through**: descriptive close direction for one bar after a zone breakout; not a forecast

## Pine dashboard labels

- **Timezone**: `timezone_label`
- **ATR percentile**: `atr_percentile`
- **Prior session H/L**: `prior_session_high + prior_session_low`
- **Prior close / gap**: `prior_session_close + session_gap`
- **Zone persistence**: `zone_persistence`
- **London/NY overlap**: `london_ny_overlap`
- **Follow-through**: `follow_through`
- **Box expiry**: `zone_box`

## Explainability: v2 additions

- ATR percentile and timezone label
- prior session H/L/close with [1] offsets
- zone persistence and overlap
- expiring zone boxes

## Pine / Python parity

- Shared definitions: `zone_width`, `atr_regime`, `session_range`, `upper_lower_zone`
- Pine-only descriptors: `atr_percentile`, `prior_session_high`, `prior_session_low`, `prior_session_close`, `zone_persistence`
- Python-only calculations: `session statistics`, `DST-aware dataset handling`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `priorSessionAvailable`
- `atrLookback`
- `timezone`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `STATE_CHANGE`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Scales the ATR multiplier by 1.3 / 1.0 / 0.8 only.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p07_sessions
from python.common import SESSIONS
zones = p07_sessions.build_zones(bars, SESSIONS[1])
```

## Limitations and data provenance

- Default sessions are UTC; DST-sensitive exchange sessions require custom input strings.
- Session ranges use the chart's visible history.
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
