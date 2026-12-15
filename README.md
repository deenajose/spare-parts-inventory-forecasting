# Spare-Parts Demand Forecasting & Just-In-Time Inventory Optimisation

**Project:** PR-0027 · **Client:** NewX Services · **Author:** Deena Jose

Service centres tie up a lot of cash in spare parts and still run out of the parts customers need. This project forecasts weekly spare-parts demand from raw service invoices and turns the forecasts into per-part stock targets (safety stock, reorder point, order-up-to level) for just-in-time inventory.

## Dataset
The `service_data` table: about 28,500 service invoices (mid-2017 to early 2019) with 7 columns: Invoice Date, Job Card Date, Business Partner Name, Vehicle No., Vehicle Model, Current KM Reading and the free-text `INVOICE LINE TEXT`.

There are no part or quantity columns, so parts are extracted from the invoice text. The data belongs to the client and is **not included** in this repository.

## Approach
1. **Parse** the invoice text with regex: separate labour from parts, map lines to standard part names (including common misspellings), and audit the coverage.
2. **Build weekly demand** for the 25 highest-volume parts over 82 weeks; analyse trend, seasonality and demand patterns (smooth, intermittent, lumpy).
3. **Forecast** 1 to 8 weeks ahead with a direct multi-horizon design and leakage-free **rolling-origin backtesting** (models retrained at 4 successive cut-offs, tested only on later weeks).
4. **Convert forecasts into JIT actions:** safety stock, reorder point and order-up-to level per part at a 95% service level.
5. **Simulate** the policies (stock-on-hand vs fill rate) against a typical rule-of-thumb policy.

## Models compared
Moving averages (13-week, 4-week and a 4w/13w blend), seasonal naive, Croston-SBA, damped exponential smoothing (ETS), gradient boosting (Poisson loss), Random Forest (both trained on demand scaled to each part's recent level), an ensemble of the two ML models, and an unscaled Random Forest to show the effect of the scaling.

## Results
| Model | WAPE | Bias |
|---|---|---|
| **MA blend 4w/13w (production)** | **36.4%** | -10.5% |
| Moving avg 4w | 37.0% | -7.9% |
| Moving avg 13w | 37.3% | -13.2% |
| ETS (damped) | 38.3% | -14.2% |
| Random Forest (level-scaled) | 39.5% | -10.2% |
| Croston-SBA | 39.9% | -21.8% |
| Random Forest (unscaled) | 40.9% | -23.5% |
| Ensemble (HGB+RF) | 41.7% | -8.2% |
| HGB Poisson | 45.3% | -6.2% |
| Seasonal naive | 54.8% | -39.2% |

## Key findings
- Weekly demand of the modelled parts grew about 87% over the period (143 to 268 units a week).
- On this short history, a simple 4w/13w moving-average blend was the most accurate; the machine-learning models did not beat it.
- Scaling the target to each part's recent level cut the Random Forest's under-forecasting bias from -23.5% to about -10%.
- The production policy reaches a **95.0% simulated fill rate at the 95% target**. At equal fill rate it holds about the same stock as the rule of thumb (+2%, within simulation noise), so **no inventory saving is claimed**.

## Limitations
- Only about 82 weeks of history: too short to learn annual seasonality or for ML models to clearly beat simple rules.
- Demand is the number of invoice lines per part per week (no quantity column).
- The "rule of thumb" is a proxy for current practice, since the data has no record of the real replenishment policy.
- Lead time (7 days) and review period (1 week) are configuration inputs, and no unit costs are available.

## How to run
1. Install: `pandas numpy scikit-learn scipy matplotlib seaborn statsmodels` (statsmodels is optional, used for the ETS benchmark).
2. Put your `service_data.csv` export somewhere on your machine and set `CONFIG["file_path"]` in the setup cell.
3. Open `PR-0027_Spare_Parts_Inventory_Forecasting_DEENAJOSE.ipynb` and choose **Kernel → Restart & Run All** (about 2 minutes). Results are reproducible (fixed random seed).

## Files
- `PR-0027_Spare_Parts_Inventory_Forecasting_DEENAJOSE.ipynb`: the full project notebook, with outputs and charts.
