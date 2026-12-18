# CO₂ Emission Predictor

A machine learning web app that predicts **vehicle CO₂ emissions** using **Simple Linear Regression**, trained on the FuelConsumptionCo2 dataset.

**Stack:** Python (Flask) · HTML · CSS · JavaScript · scikit-learn

## Project Description

An end-to-end ML pipeline, from training to a live web app:

- **Data:** `FuelConsumptionCo2.csv`, 1,067 Canadian vehicle records (2014)
- **Model:** `sklearn.linear_model.LinearRegression`
- **Input feature:** `ENGINESIZE` (litres)
- **Target:** `CO2EMISSIONS` (grams per km)

The frontend sends the input to a Flask REST API, which runs the trained model and shows the predicted CO₂ value in the browser.

## Folder Structure

```
co2-predictor/
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── backend/
│   └── app.py
├── dataset/
│   └── FuelConsumptionCo2.csv
├── models/
│   └── model.pkl
└── README.md
```

## How to Run

```bash
pip install flask scikit-learn numpy
python backend/app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Model Performance

| Metric | Value |
|---|---|
| MAE | 24.10 |
| MSE | 985.94 |
| RMSE | 31.40 |
| R² Score | 0.76 |
| Coefficient | ≈ 38.99 |
| Intercept | ≈ 126.29 |

## Dataset

Government of Canada Open Data Portal:
https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64

| Column | Description | Range |
|---|---|---|
| `ENGINESIZE` | Engine displacement (L) | 1.0 – 8.4 |
| `CO2EMISSIONS` | CO₂ emitted (g/km) | 108 – 488 |

## Technologies Used

Python, Flask, scikit-learn, NumPy, pandas, HTML5, CSS3, JavaScript

*Built as a beginner ML portfolio project.*
