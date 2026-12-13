# Gurgaon University Distance-Learning Cell: Q1 2027 Demand Forecasting

A 13-week time-series demand forecasting, rolling-origin backtesting, hierarchical reconciliation, and mentor capacity planning pipeline built on 400,000 learner enrolment, attendance, and assessment records across 8 distance-learning programmes.

## Key Results

- **Data Hygiene (400,000 Records → 832 Weekly Segment Rows):**
  - Canonicalized pre-October 2025 renamed courses (`MBA_Gen` → `MBA_Online`, `MCA_Old` → `MCA_Cloud_AI`, `BBA_Dist` → `BBA_Digital`, `BCom_Acc` → `BCom_FinTech`).
  - Normalized mixed 50-point and 100-point assessment scores to percentages.
  - Isolated structural missing attendance on recorded sessions (~35% share) via `recorded_share` rather than zero-imputation.
  - Interpolated 2 missing-week gaps and winsorized 35 outliers (>3.5 rolling MAD).
- **Per-Segment Rolling-Origin Backtest (3 Expanding Folds × 13 Weeks):**
  - Beats the Seasonal Naive baseline on **8/8 segments (100.0%)** (target: ≥ 70%).
  - Achieves **5.24% overall hold-out MAPE** (target: < 15%), selecting **SARIMAX** on 6 segments and **Prophet** on `BBA_Digital` and `BCom_FinTech` over `LightGBM_Lag` and `Seasonal_Naive`.
- **Q1 2027 Reconciled Forecast & Promo Scenario (13 Weeks):**
  - **Base Reconciled Total:** `64,145` enrolments (peak `5,306/week`).
  - **15% Admission Fee-Discount Scenario (Weeks 5–9):** `68,905` enrolments (`+4,760` learners; peak `6,262/week`), identifying mentor capacity gaps of **+1 to +3 mentors** across `BBA_Digital`, `BCom_FinTech`, `PGDM_Analytics`, `MCA_Cloud_AI`, `MSc_DataSci`, and `MBA_Online`.
- **Least Reliable Segments:** `MSc_DataSci` (7.80% hold-out MAPE) and `MCA_Cloud_AI` (6.71% hold-out MAPE) exhibit higher relative variance due to steep growth on smaller base volumes, while Weeks 5–9 admission spikes carry wider 95% prediction intervals given two years of historical festival/admission cycles.

## Repository Contents

| File | Description |
| :--- | :--- |
| `edtech_demand_forecasting.ipynb` | Executable notebook covering simulation, cleaning, STL decomposition, backtesting, reconciliation, and promo scenario |
| `edtech_forecast_13w.csv` | 13-week point forecasts, 80%/95% prediction intervals, reconciled totals, promo scenario, and mentor support flags |
| `edtech_two_page_planning_memo.docx` | Two-page executive planning memo with backtest summary, mentor capacity table, and reliability analysis |
| `edtech_backtest_mape.png` | Rolling-origin hold-out MAPE comparison across all 8 segments and 4 candidate models |
| `edtech_forecast_intervals.png` | 13-week reconciled forecast with 80%/95% prediction intervals and 15% promo scenario |

## Quickstart

Open and run `edtech_demand_forecasting.ipynb` in Jupyter or Google Colab (requires `numpy`, `pandas`, `statsmodels`, `prophet`, `lightgbm`, and `matplotlib`) to regenerate `edtech_forecast_13w.csv` and all backtest/forecast figures.
