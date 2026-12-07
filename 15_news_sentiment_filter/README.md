# 15 — News / Sentiment Filter

> **Webhook-driven news bias gate for long/short signals.**

- Validation: **Tested with limitations**
- Data status: **simulated-by-default**
- Plan / feed: All plans; external webhook required
- API endpoints: `/api/v1/news`, `/api/v1/events?kind=news`

## Files

- `indicators/15_news_sentiment_filter/15_news_sentiment_filter.pine`
- `python/research/p15_news.py`
- `tests/` suites covering this product

## What it does

Sentiment is model-generated. Keep data_status aligned with the real provider and use the script only as a risk filter.

## Definitions

- **sentiment_score**: mean of -1/0/+1 model labels for mapped symbols
- **importance_score**: 0.6 * provider importance + 0.4 * model confidence
- **gate**: blocks longs on high-confidence negative news and shorts on high-confidence positive news
- **gate_state**: LONG BLOCKED / SHORT BLOCKED / NO BIAS GATE from sentiment, confidence and importance
- **model_confidence**: heuristic model confidence, not a calibrated probability
- **evidence**: n of supplied snapshots; n < 30 is insufficient evidence
- **headline_list**: latest mapped headlines supplied to the filter
- **source_list**: distinct source names represented in the current headline window
- **minutes_ago**: age of the newest mapped headline in minutes
- **half_life**: decay half-life used for importance weighting
- **reliability**: source reliability weight, supplied rather than inferred
- **dispersion**: standard deviation of the mapped sentiment labels
- **blackout_window**: time window in which the news gate is enforced
- **gate_reason_code**: canonical reason code explaining the current gate state
- **calibration_note**: Python-only calibration report note; no accuracy claim is made
- **effective_importance**: importance multiplied by decay weight, source reliability and one minus dispersion

## Pine dashboard labels

- **Headline list**: `headline_list`
- **Source list**: `source_list`
- **Minutes ago**: `minutes_ago`
- **Half-life**: `half_life`
- **Reliability**: `reliability`
- **Dispersion**: `dispersion`
- **Effective importance**: `effective_importance`
- **Blackout window**: `blackout_window`
- **Gate reason**: `gate_reason_code`

## Explainability: v2 additions

- headline/source lists and minutes ago
- half-life, reliability and dispersion
- blackout window and gate reason code
- Python-only calibration note

## Pine / Python parity

- Shared definitions: `sentiment_score`, `importance_score`, `gate`, `gate_state`, `model_confidence`
- Pine-only descriptors: `headline_list`, `source_list`, `minutes_ago`, `blackout_window`, `gate_reason_code`
- Python-only calculations: `calibration report`, `source reliability audit`, `dedupe validation`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `headlineCount`
- `sourceCount`
- `blackoutActive`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `STALE`, `INSUFFICIENT_EVIDENCE`, `SIGNAL_BULL`, `SIGNAL_BEAR`, `BLOCKED`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: Only changes confidence gate 0.80 / 0.65 / 0.50 and importance gate 0.60 / 0.40 / 0.20.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p15_news
result = p15_news.analyze(items)
```

## Limitations and data provenance

- Sentiment is model-generated and is not objective market truth.
- Confidence is a heuristic, not a calibrated probability.
- Dedupe key is normalized (source, title, timestamp minute).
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
