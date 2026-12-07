# 11 — Monte Carlo / Expected Shortfall Risk Engine

> **Historical VaR/ES in Pine; reproducible bootstrap and MC in Python.**

- Validation: **Verified**
- Data status: **synthetic-fixtures**
- Plan / feed: All plans
- API endpoints: `/api/v1/risk`

## Files

- `indicators/11_monte_carlo_risk_engine/11_monte_carlo_risk_engine.pine`
- `python/research/p11_risk.py`
- `tests/` suites covering this product

## What it does

Pine shows historical VaR/ES from visible returns. Seeded Monte Carlo, bootstrap CIs and risk of ruin belong to the Python module.

## Definitions

- **historical_VaR**: loss percentile at the configured confidence level
- **expected_shortfall**: mean loss beyond the VaR threshold
- **risk_of_ruin**: fraction of seeded bootstrap paths ending at or below 1 - ruin_fraction
- **drawdown_distribution**: percentiles of max drawdown across simulated paths
- **worst_return**: minimum return in the sampled confirmed-return window
- **sample_max_drawdown**: largest peak-to-trough decline of the compounded sampled return path
- **ewma_volatility**: exponentially weighted volatility of confirmed returns
- **parametric_var**: normal-theory VaR at the configured confidence level, shown only as a comparison
- **horizon_var**: configured horizon-scaled VaR descriptor
- **exception_count**: count of returns worse than the computed VaR threshold
- **stress_scenario**: labelled deterministic stress scenario string
- **ci_es**: NOT IMPLEMENTED: no bootstrap CI for expected shortfall is computed; bootstrap_mean_ci covers the sample mean only (key retained for compatibility)
- **drawdown_duration**: longest peak-to-trough duration in bars, Python-only
- **recovery_bars**: bars required to recover to the prior peak, Python-only
- **confidence_input**: user-selected VaR confidence level; this product has no preset
- **sample_size_input**: return window sample size used by the Pine pane

## Pine dashboard labels

- **EWMA volatility**: `ewma_volatility`
- **Parametric VaR**: `parametric_var`
- **Horizon VaR**: `horizon_var`
- **Exceptions observed / expected**: `exception_count`
- **Stress scenario**: `stress_scenario`

## Explainability: v2 additions

- EWMA volatility and parametric VaR comparison
- horizon VaR and exception count
- stress scenario string
- Python-only bootstrap mean CI, drawdown duration and recovery (ES CI not implemented)

## Pine / Python parity

- Shared definitions: `historical_VaR`, `expected_shortfall`, `worst_return`, `sample_max_drawdown`
- Pine-only descriptors: `ewma_volatility`, `parametric_var`, `horizon_var`, `exception_count`, `stress_scenario`
- Python-only calculations: `bootstrap mean CI (mean only; ES CI not implemented)`, `seeded Monte Carlo`, `risk_of_ruin`, `drawdown_distribution`
- Scope note: Pine and Python use the same documented definitions where both expose a metric. Python-only metrics are not shown in the Pine pane; Pine-only descriptors are not promoted to statistics.

## Data-quality fields

- `n`
- `missing`
- `freshness`
- `confidence`
- `sampleSize`
- `returnWindow`

## Alert reason codes

- Literal codes: `OK`, `NO_DATA`, `INSUFFICIENT_EVIDENCE`, `APPROXIMATION`, `STATE_CHANGE`
- Full definitions: `docs/ALERT_REGISTRY.md`
- `alertcondition()` messages are const strings; dynamic `alert()` messages include `reason=` and the literal reason code.

## Inputs and presets

Presets change technical sensitivity only. No preset implies a different return profile or performance guarantee.
Sensitivity detail: No preset; this product exposes confidence and sample size instead.

## Usage

1. Open the Pine file in the TradingView Pine Editor.
2. Add it to a chart and read the on-chart status table.
3. Configure alerts from the documented alert conditions and reason codes.
4. For reproducible analysis, run the Python reference module with deterministic fixtures.

```python
from python.data_processing.generators import generate_bars
bars = generate_bars(400, seed=42, regime='mixed')
from python.research import p11_risk
report = p11_risk.risk_report(returns, seed=42, n_paths=2000)
```

## Limitations and data provenance

- Monte Carlo assumes i.i.d. empirical returns.
- No tail extrapolation, regime switching, gap or liquidity modelling.
- Model output is not a forecast.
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
