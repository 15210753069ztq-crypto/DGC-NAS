# DGC-NAS Datasets

Carbon-price datasets used in the paper "Decomposition-aware Dual-genome Co-evolutionary Neural
Architecture Search for Carbon Price Forecasting" (DGC-NAS).

## Files

- `guangdong_carbon.csv`, `beijing_carbon.csv`, `shanghai_carbon.csv`: daily carbon allowance prices
  and 16 candidate external variables for the Guangdong, Beijing and Shanghai carbon markets
  (3,872 calendar-day observations each, 2014-03-11 to 2024-10-15).
- `EUA_carbon.csv`: daily EU Allowance (EUA) carbon price and 12 candidate external variables.

## Preprocessing status

These files contain the chronologically aligned, standardized-format datasets used in the paper
(missing-value imputation already applied: historical moving average for non-trading days and
linear interpolation, within each forecasting origin's available history, for missing trading-day
records). The code for reproducing this preprocessing from the original data sources will be
released together with the source code upon paper acceptance.
