# NHS-AE-Performance-Prediction
MSc project: NHS A&amp;E 4-hour performance analysis and machine learning prediction

## Project Overview
This project analyses historical NHS England Accident and Emergency (A&E) data to investigate whether provider-level four-hour performance can be predicted using historical information.

## Research Objectives
- Integrate and clean monthly NHS England datasets.
- Explore historical A&E performance trends.
- Develop next-month forecasting models.
- Compare machine-learning models against a persistence baseline.
- Interpret Random Forest predictions using SHAP.

## Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- SHAP
- Jupyter Notebook

## Machine Learning Models
1. Persistence Baseline
2. Linear Regression
3. Random Forest Regression

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Repository Structure
- `data/raw/` – Monthly NHS England CSV datasets
- `notebooks/` – Jupyter Notebook containing the research workflow
- `nhs_ae_results/` – Analysis outputs, evaluation results and SHAP plots

## Data Source
https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/
NHS England A&E Attendances and Emergency Admissions monthly statistics.

## Disclaimer
This is an academic research project and is not a clinical decision-support system.
