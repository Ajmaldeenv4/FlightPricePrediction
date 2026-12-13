# Flight Fare Prediction

Capstone project: analyse domestic Indian flight fares (Mar–Jun 2019, 10,683 flights) and build a model that predicts ticket prices.

## Contents

| File | What it is |
|---|---|
| `FlightPricePrediction.ipynb` | The full project in one notebook: data analysis report, cleaning and feature engineering, 11-model comparison, tuning, production model, challenges report |
| `FlightPricePrediction.html` | Executed notebook as a read-only page |
| `flight-fare.zip` | Dataset (`Flight_Fare.xlsx`), read directly by the notebook |
| `models/flight_price_model.joblib` | Saved production model (preprocessing included) |
| `requirements.txt` | Python dependencies |

## Results

| Model | CV R² | Test R² | MAE |
|---|---|---|---|
| Linear Regression | 0.65 | 0.66 | ₹1,784 |
| Random Forest | 0.88 | 0.90 | ₹668 |
| XGBoost (tuned) | 0.905 | 0.911 | ₹673 |
| **LightGBM (tuned) — production** | **0.909** | **0.912** | **₹656** |

About 76 % of test flights are priced within ±10 % of the true fare. Airline, duration and journey date are the main price drivers.

## Run it

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt   # Windows; use .venv/bin/pip on macOS/Linux
.venv/Scripts/jupyter notebook FlightPricePrediction.ipynb
```
