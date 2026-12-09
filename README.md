# Spare Parts Inventory Forecasting (NewX Services)

Forecasting spare parts demand for a vehicle service business so that service centres can hold the right stock and move towards **Just-In-Time (JIT)** inventory standards.

> Project PR-0027 | DataMites | Author: Deena Jose

## Problem Statement

NewX Services runs vehicle service centres. Overstocking ties up capital, while understocking delays repairs and hurts customer satisfaction. The goal is to predict future spare part demand from historical service records so that inventory can be planned accurately.

## Dataset

`service_data` (~28,500 records, 7 columns):

| Column                | Description                                    |
| --------------------- | ---------------------------------------------- |
| Invoice Date          | Date the invoice was raised                    |
| Job Card Date         | Date the service job was opened                |
| Business Partner Name | Customer / service partner                     |
| Vehicle No.           | Vehicle registration identifier                |
| Vehicle Model         | Model of the vehicle serviced                  |
| Current KM Reading    | Odometer reading at service                    |
| INVOICE LINE TEXT     | Free-text description of parts / labour billed |

> The data is client-confidential and is **not included** in this repository.

## Approach

1. **Data cleaning**: handled missing values, duplicates, date parsing and inconsistent text.
2. **Text processing**: extracted spare part names from `INVOICE LINE TEXT`.
3. **EDA**: demand trends, seasonality, and the most frequently replaced parts by vehicle model and mileage.
4. **Feature engineering**: time-based features, lag features, and KM-based service patterns.
5. **Forecasting**: built and compared models for part-level demand.
6. **Inventory planning**: translated forecasts into stock recommendations in line with JIT.

_(Edit this list to match exactly what your notebook does.)_

## Results

- Best model: `<model name>`
- Metrics: MAE `<x>`, RMSE `<x>`, MAPE `<x>%`
- Key insights: `<2-3 bullet points, e.g. top parts driving demand, seasonal peaks>`

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Statsmodels, Jupyter Notebook, SQL

## How to Run

```bash
git clone https://github.com/deenajose/spare-parts-inventory-forecasting.git
cd spare-parts-inventory-forecasting
pip install -r requirements.txt
jupyter notebook PR-0027_Spare_Parts_Inventory_Forecasting_final.ipynb
```

Place your own `service_data` file in a `data/` folder and update the path in the first cells.

## Repository Structure

```
├── PR-0027_Spare_Parts_Inventory_Forecasting_final.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Author

**Deena Jose** | AI/ML & Data Science
[LinkedIn](https://www.linkedin.com/in/deenajose) | [GitHub](https://github.com/deenajose)
