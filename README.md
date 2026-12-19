# Sales Forecasting Using Time Series Analysis

A time-series forecasting project predicting historical retail weekly revenue with Prophet and a seasonal naive benchmark.

## Results

- 3,861 raw records, nine stores, three products
- 143 weekly revenue observations (2010-02-05 to 2012-10-26)
- Chronological holdout: 114 training weeks, 29 test weeks

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Seasonal Naive | 4,786.04 | 7,231.89 | 9.09% |
| Prophet | 3,524.30 | 5,287.82 | 6.10% |

Prophet reduced holdout MAPE by about 32.93% relative to the benchmark.
The final model uses all 143 observations and forecasts 12 historical future weeks.

## Methodology

Data preprocessing, weekly revenue and discount-rate feature engineering, EDA, seasonal decomposition, ADF test, chronological split, seasonal naive baseline, Prophet, MAE/RMSE/MAPE, future forecasting and model serialization.

The model uses date and aggregated revenue, not price, discount or holiday regressors.

## Run the notebook

1. Download the [source CSV](https://raw.githubusercontent.com/susanli2016/Machine-Learning-with-Python/master/data/Sales_Product_Price_by_Store.csv). Save as `Sales_Product_Price_by_Store.csv` or `Sales_Product_Price.txt` beside the notebook. Only one is needed. The raw dataset is not bundled.
2. Install requirements: `python -m pip install -r requirements.txt`.
3. Open the English notebook and run all cells in order.
4. In Kaggle, attach the same source data file using Add Input. The notebook discovers the file in /kaggle/input.

The notebook exports the final model as JSON and the historical weekly revenue series as CSV.

## Limitations

Educational historical dataset, not current sales. No actual future observations are available for validating the 12-week forecast. Metrics refer to the 29-week chronological holdout, not the final retrained model.

## References

- [Time Series Forecasting — Aman Kharwal](https://amanxai.com/2020/07/11/time-series-forecasting/)
- [Source dataset](https://github.com/susanli2016/Machine-Learning-with-Python/blob/master/data/Sales_Product_Price_by_Store.csv)
