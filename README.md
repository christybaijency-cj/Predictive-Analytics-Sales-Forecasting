# Predictive Analytics Using Historical Data

## Project Overview
This project focuses on analyzing historical sales data and developing a machine learning model to forecast future sales trends. The project uses Python and Random Forest Regression to identify patterns in historical sales and predict future daily sales.

## Objectives
- Analyze historical sales data.
- Clean and preprocess the dataset.
- Perform exploratory data analysis.
- Develop a machine learning regression model.
- Evaluate model performance using MAE, RMSE and R².
- Forecast future sales for the next 30 days.
- Visualize historical and predicted sales trends.

## Dataset
**Dataset:** Store Sales – Time Series Forecasting

**Source:** Kaggle  
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

The dataset contains historical sales information, including dates, store numbers, product families and sales values.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Methodology

1. Dataset collection and loading.
2. Data cleaning and preprocessing.
3. Daily sales aggregation.
4. Exploratory data analysis and visualization.
5. Feature engineering using date, lag and rolling mean features.
6. Chronological training and testing split (80:20).
7. Random Forest Regression model training.
8. Prediction and model evaluation.
9. Recursive 30-day future sales forecasting.
10. Exporting results and saving the trained model.

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| MAE | 76019.22 |
| RMSE | 123654.66 |
| R² Score | 0.5548 |

The model explains approximately 55.48% of the variation in the test dataset.

## Project Outputs

- `30_day_sales_forecast.csv` – 30-day future sales predictions.
- `model_evaluation_metrics.csv` – Model evaluation results.
- `actual_vs_predicted_sales.csv` – Actual and predicted sales comparison.
- `processed_sales_data.csv` – Processed historical sales dataset.
- `random_forest_sales_model.pkl` – Saved trained machine learning model.

## Project Structure

```text
Predictive_Analytics/
│
├── data/
├── notebooks/
│   └── predictive_analytics.ipynb
│
├── outputs/
│   ├── 30_day_sales_forecast.csv
│   ├── model_evaluation_metrics.csv
│   ├── actual_vs_predicted_sales.csv
│   ├── processed_sales_data.csv
│   └── random_forest_sales_model.pkl
│
└── README.md
```

## Conclusion

This project demonstrates how historical sales data can be analyzed using machine learning techniques to identify sales patterns and forecast future trends. The Random Forest Regression model provides a baseline for daily sales prediction, and the 30-day forecast demonstrates the application of predictive analytics for future planning.

**Note:** Forecasts are estimates based on historical patterns and should not be treated as guaranteed future sales.