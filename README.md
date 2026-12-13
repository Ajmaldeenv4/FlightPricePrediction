# ✈️ Flight Fare Prediction

Flight ticket prices change from day to day and are hard to guess. This project analyses **10,683 domestic Indian flights (March–June 2019)** and builds a machine-learning model that predicts the ticket price from the airline, route, date, timings, duration and number of stops. It helps **travellers** plan when and with whom to fly, and shows **airlines** what drives the fares customers pay.

> **Production model:** tuned **LightGBM**, with a cross-validated R² of **0.909**, test R² of **0.912** and mean absolute error of **₹656**. About **76 %** of test flights are priced within ±10 % of the true fare. On a stricter **future-date test** (train on March–May, predict June) it reaches **R² 0.82, MAE ₹1,129**.

Everything is in one Jupyter notebook: **[FlightPricePrediction.ipynb](FlightPricePrediction.ipynb)**. There is also a pre-rendered HTML copy, [FlightPricePrediction.html](FlightPricePrediction.html).

---

## Table of contents
1. [Project tasks](#project-tasks)
2. [Dataset](#dataset)
3. [Approach](#approach)
4. [Key findings from the data analysis](#key-findings-from-the-data-analysis)
5. [Model comparison](#model-comparison)
6. [Production model](#production-model)
7. [Future-date test (train Mar–May → predict June)](#future-date-test-train-marmay--predict-june)
8. [Challenges faced](#challenges-faced)
9. [Repository structure](#repository-structure)
10. [How to run](#how-to-run)
11. [Limitations and next steps](#limitations-and-next-steps)

---

## Project tasks

| Deliverable | Notebook section |
|---|---|
| **Task 1:** complete data analysis report | §2 – §5 |
| **Task 2:** predictive model for future flight prices | §6 – §9, including the §9.4 future-date test |
| **Model comparison report** and the best model for production | §8 – §9.3 |
| **Report on challenges faced** | §10 |

## Dataset

`flight-fare.zip` contains `Flight_Fare.xlsx`, which has 10,683 rows and 11 columns. The notebook reads it straight from the zip.

| Column | Description |
|---|---|
| `Airline` | Carrier: IndiGo, Jet Airways, Air India, SpiceJet, Vistara and others |
| `Date_of_Journey` | Travel date (`DD/MM/YYYY`) |
| `Source` / `Destination` | Departure and arrival cities |
| `Route` | Airports on the way, e.g. `DEL → BOM → COK` |
| `Dep_Time` / `Arrival_Time` | Departure and arrival clock times. Arrival sometimes has a date attached for next-day arrivals |
| `Duration` | Total journey time as text, e.g. `2h 50m` |
| `Total_Stops` | `non-stop`, `1 stop` … `4 stops` |
| `Additional_Info` | Meal or baggage notes, business class, layovers |
| `Price` | **Target:** fare in ₹ |

## Approach

```
Raw Excel ─► Cleaning ─► Feature engineering ─► EDA ─► 11 models + 5-fold CV ─► Tuning ─► Production model
```

1. **Cleaning.** Dropped 1 row with missing values, 220 exact duplicates and 1 impossible record (a 5-minute flight with 2 stops). Merged *New Delhi* into *Delhi* and *No Info* into *No info*. That leaves 10,461 rows.
2. **Feature engineering.** Built these features:
   - journey day, month and weekday
   - departure and arrival hour and minute
   - a next-day-arrival flag
   - duration in minutes
   - stops as a number from 0 to 4

   Dropped `Route`, which repeats Source, Destination and Stops.
3. **EDA.** Looked at price against every feature, with a written insight under each chart.
4. **Modelling.** Split the data 80/20 for training and testing. Every model runs inside a scikit-learn `Pipeline` so nothing from the test set leaks into training. Categories are one-hot encoded, with rare ones pooled together. Scaling is applied only to the models that need it.
5. **Evaluation.** Each model is scored on test R², MAE, RMSE and MAPE, plus 5-fold cross-validated R² mean ± std. Train and test R² are compared to check for over-fitting, and fit and predict times are recorded. A separate **future-date test** trains on March–May and tests on June.
6. **Tuning.** `RandomizedSearchCV` was run on the two strongest boosting models. The final pick is based on **cross-validated R²**, not a single test split.

## Key findings from the data analysis

| Price distribution | Price by airline |
|---|---|
| ![Price distribution](images/price_distribution.png) | ![Price by airline](images/price_by_airline.png) |

- **Price is right-skewed** (skewness 1.86). The very high fares, up to ₹79,512, are real *Jet Airways Business* tickets, so they were kept.
- **Airline is the biggest driver.** Full-service carriers cost about twice as much as low-cost ones. Median fares: Jet Airways ≈ ₹11,134, Air India ≈ ₹9,292, IndiGo ≈ ₹5,000, SpiceJet ≈ ₹3,873.

| Stops and duration | Time effects |
|---|---|
| ![Stops and duration](images/stops_duration.png) | ![Time effects](images/time_effects.png) |

- **More stops cost more.** Median fares: non-stop ≈ ₹4,667, 1 stop ≈ ₹10,262, 2 stops ≈ ₹12,723. Stops (Spearman 0.72) and duration (0.69) are the numeric features most closely linked to price.
- **The journey date matters.** April is the cheapest month (median ≈ ₹5,073) and early March the dearest (≈ ₹9,748). Prices fall towards the end of each month. This fits the data having been collected in early March, so flights departing soon afterwards were bought at short notice.
- **Weekday and departure hour hardly change the price.**
- **Routes.** Delhi → Cochin (≈ ₹10,262) and Kolkata → Banglore (≈ ₹9,345) are the most expensive; Mumbai → Hyderabad (≈ ₹3,276) is the cheapest. There are only 5 city pairs in the data.
- **`Additional_Info` is mostly "No info" (78 %),** but its rare values say a lot. *Business class* has a median of about ₹59,818, while *No check-in baggage included* has a median of about ₹3,841.

| Additional info | Correlations |
|---|---|
| ![Additional info](images/additional_info.png) | ![Correlation](images/correlation.png) |

## Model comparison

![Model comparison](images/model_comparison.png)

| Model | Train R² | Test R² | CV R² (mean ± std) | MAE (₹) | RMSE (₹) | MAPE |
|---|---|---|---|---|---|---|
| **LightGBM (tuned)** ✅ | – | **0.912** | **0.909** | **656** | **1,348** | **7.8 %** |
| XGBoost (tuned) | – | 0.911 | 0.905 | 673 | 1,355 | 8.0 % |
| XGBoost (log y) | 0.985 | 0.918 | 0.895 ± 0.017 | 643 | 1,301 | 7.2 % |
| LightGBM (log y) | 0.964 | 0.917 | 0.880 ± 0.029 | 667 | 1,313 | 7.5 % |
| XGBoost | 0.988 | 0.908 | 0.902 ± 0.017 | 685 | 1,382 | 8.1 % |
| LightGBM | 0.976 | 0.902 | 0.887 ± 0.028 | 730 | 1,424 | 8.7 % |
| Random Forest | 0.981 | 0.895 | 0.878 ± 0.025 | 668 | 1,471 | 7.8 % |
| Decision Tree | 0.996 | 0.831 | 0.834 ± 0.041 | 771 | 1,871 | 8.9 % |
| Gradient Boosting (sklearn default) | 0.837 | 0.813 | 0.803 ± 0.026 | 1,260 | 1,967 | 15.1 % |
| KNN (k = 5) | 0.867 | 0.795 | 0.776 ± 0.034 | 1,165 | 2,060 | 14.2 % |
| Linear Regression | 0.664 | 0.661 | 0.645 ± 0.025 | 1,784 | 2,649 | 22.3 % |
| Ridge Regression | 0.664 | 0.661 | 0.647 ± 0.026 | 1,786 | 2,649 | 22.3 % |
| Linear Reg. (log y) | 0.642 | 0.631 | 0.628 ± 0.036 | 1,756 | 2,762 | 19.9 % |

**What the comparison shows**
- **Linear models under-fit** at R² ≈ 0.66, because fares depend on non-linear interactions between airline, route and date.
- **A single decision tree over-fits.** Its train R² is 0.996 but its test R² is only 0.831.
- **Tree ensembles do best,** and gradient boosting (XGBoost and LightGBM) comes out on top.
- **The log-price versions of XGBoost and LightGBM look best on the one test split,** but score lower in cross-validation. The production model was therefore chosen on CV, to avoid picking a model that just got lucky on one split.

## Production model

| Actual vs predicted | What drives the prediction |
|---|---|
| ![Actual vs predicted](images/actual_vs_predicted.png) | ![Feature importance](images/feature_importance.png) |

**Tuned LightGBM** was chosen for these reasons:
- It has the **highest cross-validated R² (0.909)** of all models.
- It also has the best tuned test scores: R² 0.912, MAE ₹656 and MAPE 7.8 %.
- It trains in seconds and predicts in well under 1 ms per flight.
- It copes with outliers, and with rare or unseen categories through the encoder.

The main drivers, measured by permutation importance, are **airline**, then **duration**, then **journey month and day**, then `Additional_Info` and the number of stops.

The model is saved with its preprocessing in `models/flight_price_model.joblib`. In the notebook, the `predict_price()` helper turns a plain description of a trip into a fare estimate:

```python
predict_price("IndiGo", "Delhi", "Cochin", "15/06/2019", "09:00", "16:30", stops=1)
# ≈ ₹7,985   (Jet Airways on the same trip ≈ ₹14,044; the same IndiGo flight on 06/03/2019 ≈ ₹11,650)
```

## Future-date test (train Mar–May → predict June)

The random 80/20 split tests on flights from the same months as the training data. To check how the model does on **future** travel dates, notebook §9.4 retrains every model on **March–May** flights only and tests on **June** flights it has never seen. Each model keeps its hyper-parameters; only the training data changes.

![Future-date test](images/future_june_test.png)

| Model | R² (June) | MAE (June) | MAPE | Within ±10 % | R² on random split |
|---|---|---|---|---|---|
| **LightGBM (tuned)**, production | **0.819** | **₹1,129** | 13.7 % | **52 %** | 0.912 |
| Random Forest | 0.820 | ₹1,152 | 12.9 % | 50 % | 0.895 |
| XGBoost (tuned) | 0.770 | ₹1,246 | 15.1 % | 50 % | 0.911 |
| Linear Regression | 0.718 | ₹1,545 | 20.0 % | 34 % | 0.661 |
| Naive baseline (median fare for same airline + source + stops) | 0.702 | ₹1,538 | 17.3 % | 36 % | – |
| Decision Tree | 0.665 | ₹1,349 | 14.7 % | 50 % | 0.831 |

- **Accuracy drops on unseen future dates, as expected.** R² falls from 0.91 to 0.82 and MAE rises from ₹656 to ₹1,129. The random split was optimistic, so this is the more honest estimate for travellers planning ahead.
- **The model still clearly beats the naive baseline and linear regression,** and it tracks the day-to-day changes in June fares closely.
- **It over-predicts June fares by about ₹537 on average.** The training months, especially March, were dearer, and without a booking date the model can't tell that June flights were booked further ahead.
- **LightGBM stays the production choice.** It ties with Random Forest on future data and has the best cross-validated score. XGBoost and the single decision tree lose more accuracy on future dates.
- **Takeaway:** retrain regularly on the most recent data.

## Challenges faced

The notebook (§10) explains all 15 challenges, with the technique used and the reason for each. The main ones:

| Challenge | What was done | Why |
|---|---|---|
| 220 duplicates, 1 missing row, 1 impossible 5-minute flight | Removed them, **before** the train/test split | Stops duplicates from leaking between training and test data |
| Delhi / New Delhi, No info / No Info | Merged each pair into one label | Each pair is the same real value |
| Dates, times, duration and stops all stored as text, in mixed formats | Parsed them into numeric features. Stops kept as ordinal 0–4 | Models need numbers, and stops have a natural order |
| `Arrival_Time` sometimes has a date attached | Kept only the clock time, plus a next-day flag | Keeps the useful signal and drops the inconsistent part |
| Rare categories (Trujet has 1 row) | One-hot encoding that pools categories with fewer than 10 rows | Too little data to learn from; also stops crashes on categories never seen in training |
| Skewed target with genuine outliers | Kept the outliers; tried log-price models; used robust tree ensembles | Removing them would make premium fares impossible to predict |
| Multicollinearity (stops, duration, next-day flag) | Chose tree models | Trees are not affected by correlated inputs |
| Over-fitting (decision tree) | Used ensembles and 5-fold CV, reported the train–test gap, picked on CV | So the chosen model generalises |
| No booking date (days before departure) | Used the journey date as a proxy | It's the best signal available. Collecting booking dates is the top improvement |
| A random split is optimistic for forecasting | Added a time-based hold-out: train Mar–May, test June | Gives an honest accuracy figure for future travel dates |

## Repository structure

```
FlightPricePrediction/
├── FlightPricePrediction.ipynb     # complete project (all tasks)
├── FlightPricePrediction.html      # executed notebook, read-only view
├── flight-fare.zip                 # dataset (Flight_Fare.xlsx)
├── models/
│   └── flight_price_model.joblib   # production model (tuned LightGBM + preprocessing)
├── images/                         # charts used in this README
├── requirements.txt
└── README.md
```

## How to run

You need Python 3.10 or newer.

```bash
git clone https://github.com/Ajmaldeenv4/FlightPricePrediction.git
cd FlightPricePrediction
python -m venv .venv

# Windows
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\jupyter notebook FlightPricePrediction.ipynb

# macOS / Linux
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter notebook FlightPricePrediction.ipynb
```

A full run, including cross-validation and tuning, takes a few minutes on a laptop. Results are reproducible because `RANDOM_STATE = 42`.

To use the saved model without re-training:

```python
import joblib, pandas as pd
bundle = joblib.load("models/flight_price_model.joblib")
model, features = bundle["model"], bundle["features"]
# build a DataFrame with the columns in `features` (see predict_price() in the notebook) and call model.predict(df)
```

## Limitations and next steps

- **No booking date.** "Days before departure" is usually the strongest real-world fare driver, and it isn't in the data.
- **Narrow window.** The data covers 4 months of 2019 and 5 routes, so predictions for other seasons, routes or years are extrapolation. Jet Airways, for example, stopped flying in April 2019.
- **Future accuracy is lower than the headline figure.** On the time-based test, R² is 0.82 rather than 0.91, and the model over-predicts by about ₹537 when it has to extrapolate to a later month.
- **Next steps:**
  - collect booking dates and more recent data
  - add more routes
  - retrain on a schedule and track the error per airline and route
  - serve `predict_price()` behind a small API or web form

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · XGBoost · LightGBM · Jupyter
