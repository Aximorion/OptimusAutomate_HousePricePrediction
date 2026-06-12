# OptimusAutomate_HousePricePrediction

## Project Overview
This project is part of the Machine Learning Virtual Internship at Optimus Automate. The objective was to build a regression model to predict housing prices using a structured dataset.

## Dataset
- **Dataset Used:** California Housing Dataset (fetched via `scikit-learn`).
- **Target Variable:** House Price.

## Steps Performed
- **Data Loading:** Fetched housing data and structured it into a pandas DataFrame.
- **Data Preprocessing:** Handled features to prepare for model training.
- **Model Training:** Implemented and compared two regression models:
  - **Linear Regression:** Used as a baseline model.
  - **Random Forest Regressor:** Used to capture non-linear relationships.
- **Evaluation:** Compared models using the **R-squared (R2) Score**.

## Results
- **Linear Regression R2 Score:** 0.58
- **Random Forest R2 Score:** 0.80

## Technologies Used
- Python
- Pandas, Matplotlib, Scikit-Learn
- Google Colab
