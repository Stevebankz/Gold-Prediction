# Gold-Prediction

Predicting the next day's gold closing price from daily price and volume data, using Random Forest and Gradient Boosting.

## Data

`goldstock.csv` has daily gold prices from January 2014 to January 2024. The file is stored newest first, so the notebook sorts it by date before building the next-day target.

## Results

Trained on the first 80% of days and tested on the most recent 20% (January 2022 to January 2024):

| Model | RMSE (USD) |
|---|---|
| Baseline (tomorrow = today) | 17.37 |
| Random Forest | 24.61 |
| Gradient Boosting | 25.63 |

Neither model beats the simple baseline, so they are not useful forecasters yet. The notebook also covers price trends, volatility and seasonality.

## Run it

Open `Gold_Prediction_Analysis.ipynb` in the same folder as `goldstock.csv`. It needs pandas, numpy, matplotlib, scikit-learn and statsmodels.

## License

GPL-3.0. See [LICENSE](LICENSE).
